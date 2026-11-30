# Troubleshooting Guide

Every real issue encountered while building and debugging this honeypot + SIEM pipeline is documented below in **Symptom → Root Cause → Fix → How to Verify** format.

---

## 1. DigitalOcean Browser "Web Console" Stopped Working
- **Symptom:** After hardening SSH, launching the DigitalOcean Web Console in the browser hangs or fails to authenticate.
- **Root Cause:** Setting `PermitRootLogin no` and disabling password auth in `/etc/ssh/sshd_config` blocks the console flow if it relies on `root` login.
- **Fix:** This is expected behavior from hardening—manage both Droplets exclusively via your key-based SSH terminal on port `2222`:
  ```bash
  ssh -i ~/.ssh/cowrie_vps -p 2222 <admin-user>@<droplet-ip>
  ```
- **How to Verify:** Confirm port `2222` key-based login succeeds before closing any active SSH session.

---

## 2. SSH Still Listening on Port 22 After Editing `sshd_config`
- **Symptom:** You updated `Port 2222` in `/etc/ssh/sshd_config` and restarted `ssh`, but `sshd` still listens on port `22` (or refuses connections on `2222`).
- **Root Cause:** Ubuntu 24.04 uses systemd **socket activation** (`ssh.socket`) for OpenSSH rather than reading the port purely from the traditional `ssh.service` startup.
- **Fix:** Reload systemd and restart `ssh.socket`:
  ```bash
  sudo systemctl daemon-reload
  sudo systemctl restart ssh.socket
  ```
- **How to Verify:**
  ```bash
  sudo ss -tlnp | grep ssh
  # Should show *:2222 (or 0.0.0.0:2222 / [::]:2222)
  ```

---

## 3. `iptables-persistent` Uninstalled UFW
- **Symptom:** After installing `iptables-persistent` to save the `22→2223` and `23→2224` NAT redirects, `ufw` stopped working / was removed by APT.
- **Root Cause:** On Ubuntu, `iptables-persistent` / `netfilter-persistent` conflicts with the `ufw` package and removes it.
- **Fix:** Remove `iptables-persistent` and `netfilter-persistent`, reinstall `ufw`, re-apply your firewall rules, and place the `*nat` `PREROUTING` block directly at the top of `/etc/ufw/before.rules` ([configs/ufw-before.rules.snippet](../configs/ufw-before.rules.snippet)):
  ```bash
  sudo apt remove --purge -y iptables-persistent netfilter-persistent
  sudo apt install -y ufw
  sudo ufw disable && sudo ufw enable
  ```
- **How to Verify:**
  ```bash
  sudo ufw status verbose
  sudo iptables -t nat -L PREROUTING -n --line-numbers
  ```

---

## 4. Wazuh Agent Connection Blocked by Manager Firewall (Ports `1514`/`1515`)
- **Symptom:** `/var/ossec/logs/ossec.log` on `cowrie-sensor` shows connection timeouts trying to reach `wazuh-manager` on ports `1514` or `1515`.
- **Root Cause:** `wazuh-manager`'s UFW policy defaults to `deny incoming` and only had port `2222` open.
- **Fix:** Allow `1514/tcp` and `1515/tcp` on `wazuh-manager`, restricted strictly to the private VPC subnet (`10.116.0.0/20`):
  ```bash
  sudo ufw allow from 10.116.0.0/20 to any port 1515 proto tcp
  sudo ufw allow from 10.116.0.0/20 to any port 1514 proto tcp
  ```
- **How to Verify:** Confirm `sudo ufw status verbose` lists both rules for `10.116.0.0/20` and check `ossec.log` on the agent.

---

## 5. Wazuh Agent Version Mismatch
- **Symptom:** Even with ports `1514`/`1515` open, `cowrie-sensor` fails to stay connected to the `4.9.2` manager (`ossec.log` reports protocol/version mismatch).
- **Root Cause:** `apt-get install wazuh-agent` installed a newer release from the `4.x` repo than the `4.9.2` manager.
- **Fix:** Purge the mismatched agent, check exact available versions with `apt-cache madison wazuh-agent`, install `4.9.2-1`, and hold the package:
  ```bash
  sudo systemctl stop wazuh-agent
  sudo apt remove --purge wazuh-agent -y
  sudo apt update
  sudo WAZUH_MANAGER='<wazuh-private-ip>' apt-get install wazuh-agent=4.9.2-1 -y
  sudo apt-mark hold wazuh-agent
  sudo systemctl enable --now wazuh-agent
  ```
- **How to Verify:**
  ```bash
  sudo tail -f /var/ossec/logs/ossec.log
  # Look for: Connected to the server (<wazuh-private-ip>:1514/tcp)
  ```

---

## 6. Cowrie Logs Not Appearing in Wazuh Discover / `archives.json`
- **Symptom:** The agent is active and `cowrie.json` has traffic, but searching `cowrie` in Wazuh Discover returns nothing (and `/var/ossec/logs/archives/archives.json` is missing or not in OpenSearch).
- **Root Cause:** Two defaults in Wazuh: (1) `wazuh-manager` does not write unalerted events to `archives.json` unless `<logall_json>yes</logall_json>` is enabled, and (2) Filebeat does not ship archives to OpenSearch unless `archives.enabled: true` is set.
- **Fix:**
  1. Add `<logall>yes</logall>` and `<logall_json>yes</logall_json>` to `/var/ossec/etc/ossec.conf` on `wazuh-manager` and restart `wazuh-manager`.
  2. Set `archives: enabled: true` in `/etc/filebeat/filebeat.yml` and restart `filebeat`.
  3. Create the `wazuh-archives-*` index pattern in Stack Management.
- **How to Verify:**
  ```bash
  sudo grep -c "cowrie" /var/ossec/logs/archives/archives.json
  ```

---

## 7. Custom Rules (`100100`–`100106`) Validated Cleanly but Never Fired
- **Symptom:** `sudo /var/ossec/bin/wazuh-analysisd -t` passed with no errors and `archives.json` contained ~16,000 Cowrie events, yet `alerts.json` showed zero `100100`–`100106` alerts.
- **Root Cause:** Rules were written using `data.sensor` and `data.eventid` (matching how fields appear in Wazuh Dashboards). However, `wazuh-logtest` Phase 2 showed that Wazuh's `json` decoder exposes fields **flat** (`sensor`, `eventid`) during rule evaluation. Because parent rule `100100` never matched `data.sensor`, none of its `<if_sid>100100</if_sid>` children ran.
- **Fix:** Strip the `data.` prefix from `<field name="...">` in `/var/ossec/etc/rules/local_rules.xml`, revalidate, and restart:
  ```bash
  sudo sed -i 's/data\.sensor/sensor/g; s/data\.eventid/eventid/g' /var/ossec/etc/rules/local_rules.xml
  sudo /var/ossec/bin/wazuh-analysisd -t
  sudo systemctl restart wazuh-manager
  ```
- **How to Verify:** Run a real Cowrie JSON line through `sudo /var/ossec/bin/wazuh-logtest` and verify Phase 3 outputs an alert (`**Alert to be generated.`), then watch live alerts:
  ```bash
  sudo tail -f /var/ossec/logs/alerts/alerts.json | grep -E '"id":"1001(0[0-9]|1[0-9])"'
  ```

---

## 8. Custom Fields Missing in Dashboard Visualize Dropdowns
- **Symptom:** Alerts are firing and visible in Discover, but fields like `data.input`, `data.src_ip`, or `data.protocol` do not appear as selectable options when building a Visualize table or pie chart.
- **Root Cause:** OpenSearch Dashboards caches the index pattern's field mapping until refreshed manually.
- **Fix:** Go to **Menu → Stack Management (Dashboards Management) → Index Patterns**, select `wazuh-alerts-*` (or `wazuh-archives-*`), and click the **Refresh field list** icon.
- **How to Verify:** Re-open **Visualize**, create a Data Table on `wazuh-alerts-*`, and confirm `data.src_ip` and `data.input` appear in the Terms field selector.
