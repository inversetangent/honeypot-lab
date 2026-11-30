# Configuration Reference Guide

If you are a student or builder recreating this lab, this page maps every configuration file in [configs/](../configs/) to the exact server and path where it belongs, and tells you **what to change** versus **what to leave alone**.

---

## Configuration Map

| Repo File | Target Server | Destination Path on Server | Purpose |
|---|---|---|---|
| [sshd_config.snippet](../configs/sshd_config.snippet) | **Both** (`cowrie-sensor` & `wazuh-manager`) | `/etc/ssh/sshd_config` | Moves admin SSH to port `2222`, disables root & password logins |
| [cowrie.cfg](../configs/cowrie.cfg) | `cowrie-sensor` | `/home/cowrie/honeypot/etc/cowrie.cfg.dist` | Full upstream Cowrie reference template |
| [cowrie.cfg.overrides](../configs/cowrie.cfg.overrides) | `cowrie-sensor` | `/home/cowrie/honeypot/etc/cowrie.cfg` | The 5 live overrides used in this lab |
| [cowrie.service](../configs/cowrie.service) | `cowrie-sensor` | `/etc/systemd/system/cowrie.service` | Runs Cowrie automatically on boot as `cowrie` user |
| [ufw-before.rules.snippet](../configs/ufw-before.rules.snippet) | `cowrie-sensor` | `/etc/ufw/before.rules` | Redirects public ports `22→2223` and `23→2224` inside UFW |
| [ossec-agent-localfile.xml](../configs/ossec-agent-localfile.xml) | `cowrie-sensor` | `/var/ossec/etc/ossec.conf` | Tells Wazuh agent to tail `cowrie.json` |
| [ossec-manager-logall.xml](../configs/ossec-manager-logall.xml) | `wazuh-manager` | `/var/ossec/etc/ossec.conf` | Enables writing all received events to `archives.json` |
| [filebeat-archives.yml](../configs/filebeat-archives.yml) | `wazuh-manager` | `/etc/filebeat/filebeat.yml` | Ships `archives.json` into OpenSearch (`wazuh-archives-*`) |
| [local_rules.xml](../configs/local_rules.xml) | `wazuh-manager` | `/var/ossec/etc/rules/local_rules.xml` | Custom Cowrie alert rules (`100100`–`100106`) |

---

## Detailed File-by-File Guide

### 1. `sshd_config.snippet` (Both Droplets)
- **What it does:** Secures real administrative SSH access and frees port `22` on `cowrie-sensor` so Cowrie can use it.
- **Where it goes:** `/etc/ssh/sshd_config` (either edit those lines directly or put them in `/etc/ssh/sshd_config.d/99-hardening.conf`).
- **What to change:** Nothing, unless you prefer an admin port other than `2222`.
- **Remember:** On Ubuntu 24.04, run `sudo systemctl daemon-reload && sudo systemctl restart ssh.socket` and test logging in on port `2222` in a second terminal *before* closing port `22` in UFW.

---

### 2. `cowrie.cfg` & `cowrie.cfg.overrides` (`cowrie-sensor`)
- **What they do:** Configure Cowrie's fake hostname, sensor tag, and listening ports.
- **Important note:** [configs/cowrie.cfg](../configs/cowrie.cfg) is Cowrie's full default upstream template (`cowrie.cfg.dist`). On the live sensor, you should **only override what you need** in `/home/cowrie/honeypot/etc/cowrie.cfg`, shown cleanly in [configs/cowrie.cfg.overrides](../configs/cowrie.cfg.overrides):
  ```ini
  [honeypot]
  sensor_name = cowrie-sensor
  hostname = ubuntu-app03

  [ssh]
  listen_endpoints = tcp:2223:interface=0.0.0.0

  [telnet]
  enabled = true
  listen_endpoints = tcp:2224:interface=0.0.0.0
  ```
- **What to customize for your lab:**
  - `sensor_name`: If you change `cowrie-sensor` to something else (e.g., `my-honeypot`), you **must** also update `<field name="sensor">` in `local_rules.xml`.
  - `hostname`: Pick any convincing decoy server name (`ubuntu-app03`, `db-backup-01`, etc.).
- **What to leave alone:** Keep SSH on `2223` and Telnet on `2224` so they match `ufw-before.rules.snippet`.

---

### 3. `cowrie.service` (`cowrie-sensor`)
- **What it does:** Registers Cowrie as a `systemd` service so it starts automatically after a Droplet reboot and restarts on crash (`Restart=on-failure`).
- **Where it goes:** `/etc/systemd/system/cowrie.service`
- **What to change:** If you created a different service username or cloned Cowrie somewhere other than `/home/cowrie/honeypot`, update `User`, `Group`, `WorkingDirectory`, `Environment=PATH=...`, `ExecStart`, `ExecStop`, and `PIDFile`.

---

### 4. `ufw-before.rules.snippet` (`cowrie-sensor`)
- **What it does:** Uses Linux netfilter `*nat` `PREROUTING` rules inside UFW to forward incoming internet traffic on ports `22` and `23` to Cowrie's unprivileged ports `2223` and `2224`.
- **Where it goes:** Paste at the **very top** of `/etc/ufw/before.rules`, above the existing `*filter` block.
- **Why not `iptables-persistent`?** Installing `iptables-persistent` removes UFW on Ubuntu. Placing the `*nat` block inside `/etc/ufw/before.rules` keeps everything managed cleanly by UFW.
- **What to change:** Leave as-is (requires `ufw allow 22/tcp`, `23/tcp`, `2223/tcp`, `2224/tcp`).

---

### 5. `ossec-agent-localfile.xml` (`cowrie-sensor`)
- **What it does:** Instructs the Wazuh agent to watch Cowrie's JSON log and forward every new line to `wazuh-manager`.
- **Where it goes:** Inside `<ossec_config>` in `/var/ossec/etc/ossec.conf` on `cowrie-sensor`.
- **What to change:** Only change `<location>` if your Cowrie directory is not `/home/cowrie/honeypot`. Keep `<log_format>json</log_format>`.

---

### 6. `ossec-manager-logall.xml` (`wazuh-manager`)
- **What it does:** Tells `wazuh-manager` to write **every** received log—even events that don't trigger an alert—to `/var/ossec/logs/archives/archives.json`.
- **Where it goes:** Merge `<logall>yes</logall>` and `<logall_json>yes</logall_json>` into the existing `<global>` block in `/var/ossec/etc/ossec.conf` on `wazuh-manager` (do not create a duplicate `<global>` block).
- **What to change:** Leave as-is.

---

### 7. `filebeat-archives.yml` (`wazuh-manager`)
- **What it does:** Tells Filebeat to ship `archives.json` into OpenSearch so you can search raw events under `wazuh-archives-*`.
- **Where it goes:** Edit the existing `filebeat.modules` section in `/etc/filebeat/filebeat.yml` on `wazuh-manager`—**do not overwrite the whole file**, only change `archives: enabled: false` to `true`.
- **What to change:** Leave `alerts.enabled: true` and set `archives.enabled: true`.

---

### 8. `local_rules.xml` (`wazuh-manager`)
- **What it does:** Defines custom Wazuh rules `100100`–`100106` that classify Cowrie connections, logins, commands, and file downloads into severity levels `3`–`12`.
- **Where it goes:** `/var/ossec/etc/rules/local_rules.xml` on `wazuh-manager`.
- **What to change:**
  - Change `<field name="sensor">cowrie-sensor</field>` in rule `100100` if you changed `sensor_name` in `cowrie.cfg`.
  - Optionally delete Wazuh's boilerplate example rule `100001` (`1.1.1.1`) at the top of the file.
- **What NOT to change:** Do **not** add `data.` in front of `sensor` or `eventid`. Wazuh's JSON decoder exposes fields flat during rule matching (`sensor`, `eventid`), even though Dashboards displays them under `data.*`.
