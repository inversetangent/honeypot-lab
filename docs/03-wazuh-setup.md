# Wazuh SIEM Setup (`wazuh-manager` + Agent Pipeline)

This guide covers building the private **Wazuh SIEM** Droplet, securing dashboard access behind an SSH tunnel, deploying a version-pinned Wazuh agent onto `cowrie-sensor`, and enabling archive indexing so every Cowrie event appears in Wazuh Discover.

> **Before You Begin:** Replace placeholders like `<admin-user>`, `<wazuh-public-ip>`, and `<wazuh-private-ip>` with your Droplet details. In the original lab, `wazuh-manager` used private VPC IP `10.116.0.3` and admin user `martymcfly2`.

---

## Phase 1: Provision & Harden `wazuh-manager`

Create a second DigitalOcean Droplet in the **same project and VPC** (`default-nyc1`, `10.116.0.0/20`) as `cowrie-sensor`:

| Setting | Value |
|---|---|
| **OS** | Ubuntu 24.04 (LTS) x64 |
| **Plan** | Basic Shared CPU — **4 GB RAM / 2 vCPU** (Wazuh Indexer needs >= 4 GB) |
| **SSH Key** | Same `~/.ssh/cowrie_vps.pub` key |
| **VPC Network** | Same VPC as `cowrie-sensor` |
| **Hostname** | `wazuh-manager` |

Harden SSH and UFW identically to `cowrie-sensor` (non-root `sudo` user, key-only SSH on port `2222`, `PermitRootLogin no`):

```bash
ssh -i ~/.ssh/cowrie_vps root@<wazuh-public-ip>
adduser <admin-user>
usermod -aG sudo <admin-user>
rsync --archive --chown=<admin-user>:<admin-user> ~/.ssh /home/<admin-user>
```

Log in as `<admin-user>`, update the OS, and configure `/etc/ssh/sshd_config` ([configs/sshd_config.snippet](../configs/sshd_config.snippet)):

```bash
sudo apt update && sudo apt upgrade -y
sudo vim /etc/ssh/sshd_config
# Port 2222
# PermitRootLogin no
# PasswordAuthentication no
# PubkeyAuthentication yes

sudo systemctl daemon-reload
sudo systemctl restart ssh.socket
sudo reboot
```

Reconnect on port `2222`, enable UFW (only `2222/tcp` open for now), and verify private VPC connectivity to `cowrie-sensor`:

```bash
sudo ufw default deny incoming
sudo ufw default allow outgoing
sudo ufw allow 2222/tcp
sudo ufw enable
sudo ufw status verbose

# Confirm private VPC communication with cowrie-sensor (e.g., 10.116.0.2)
ping -c 4 <cowrie-private-ip>
ip addr show eth1   # note wazuh-manager's private VPC IP (e.g., 10.116.0.3)
```

![Wazuh manager UFW configuration and private VPC ping test](../screenshots/setup/06-wazuh-manager-ufw-and-vpc-ping.png)

---

## Phase 2: Install Wazuh All-in-One (`v4.9.2`)

Run the official Wazuh installation assistant on `wazuh-manager`:

```bash
curl -sO https://packages.wazuh.com/4.9/wazuh-install.sh
sudo bash ./wazuh-install.sh -a
```

> [!IMPORTANT]
> Save the generated `admin` password printed at the end of `wazuh-install.sh` in a secure password manager—you will need it to log into the Wazuh web dashboard.

Verify all three core Wazuh services are active and running:

```bash
sudo systemctl status wazuh-manager wazuh-indexer wazuh-dashboard --no-pager
```

![Wazuh manager, indexer, and dashboard active status](../screenshots/setup/07-wazuh-services-active-status.png)

> **What just happened?** You installed the full Wazuh stack (Manager, Filebeat, OpenSearch Indexer, and Dashboard) on an isolated Droplet with zero public web ports open.

---

## Phase 3: Access the Dashboard via SSH Tunnel

Because port `443` is blocked by UFW from the public internet, open an encrypted SSH port-forward tunnel from your **local machine**:

```bash
ssh -i ~/.ssh/cowrie_vps -p 2222 -L 8443:localhost:443 <admin-user>@<wazuh-public-ip>
```

Keep that terminal open and navigate in your local browser to:

```text
https://localhost:8443
```

Accept the self-signed certificate warning and sign in with `admin` and the generated password from Phase 2. At first, **Agents Summary** will show `No results` because the agent hasn't been deployed yet.

![SSH tunnel connection to wazuh-manager](../screenshots/setup/19-wazuh-manager-ssh-tunnel-login.png)

![Initial Wazuh Dashboard overview prior to agent registration](../screenshots/setup/08-wazuh-dashboard-overview-no-agents.png)

---

## Phase 4: Connect the `cowrie-sensor` Agent Over the VPC

### 1. Allow Agent Ports (`1514`, `1515`) from the VPC Subnet Only

On **`wazuh-manager`**, allow incoming TCP `1514` (agent telemetry) and `1515` (agent registration) strictly from your private VPC CIDR (`10.116.0.0/20`):

```bash
sudo ufw allow from 10.116.0.0/20 to any port 1515 proto tcp
sudo ufw allow from 10.116.0.0/20 to any port 1514 proto tcp
sudo ufw status verbose
```

### 2. Install & Pin `wazuh-agent` on `cowrie-sensor`

Switch to **`cowrie-sensor`** and add the Wazuh APT repository:

```bash
curl -s https://packages.wazuh.com/key/GPG-KEY-WAZUH | sudo gpg --no-default-keyring \
  --keyring gnupg-ring:/usr/share/keyrings/wazuh.gpg --import
sudo chmod 644 /usr/share/keyrings/wazuh.gpg
echo "deb [signed-by=/usr/share/keyrings/wazuh.gpg] https://packages.wazuh.com/4.x/apt/ stable main" | \
  sudo tee /etc/apt/sources.list.d/wazuh.list
sudo apt update
```

> [!WARNING]
> **Pin the agent version to match the manager (`4.9.2-1`):** Running `apt-get install wazuh-agent` without a version installs the newest release in `4.x`, causing a manager/agent version mismatch that blocks connection. Check available versions with `apt-cache madison wazuh-agent` and pin it:

```bash
sudo WAZUH_MANAGER='<wazuh-private-ip>' apt-get install wazuh-agent=4.9.2-1 -y
sudo apt-mark hold wazuh-agent

sudo systemctl daemon-reload
sudo systemctl enable wazuh-agent
sudo systemctl start wazuh-agent
```

Confirm the agent connected cleanly:

```bash
sudo tail -f /var/ossec/logs/ossec.log
# Look for: "Connected to the server (<wazuh-private-ip>:1514/tcp)"
```

Refresh the Wazuh Dashboard → **Endpoints Summary**. You should now see `cowrie-sensor` (`ID: 001`, IP `10.116.0.2`, `v4.9.2`) listed as **Active**.

![Wazuh Endpoints Summary showing cowrie-sensor agent active](../screenshots/setup/09-wazuh-endpoints-cowrie-agent-connected.png)

> **What just happened?** Your honeypot is now securely streaming telemetry to the SIEM across the private VPC on ports `1514`/`1515`, with package updates held to prevent version drift.

---

## Phase 5: Configure Cowrie JSON Log Collection

On **`cowrie-sensor`**, tell the Wazuh agent to tail Cowrie's JSON log file by editing `/var/ossec/etc/ossec.conf` (reference: [configs/ossec-agent-localfile.xml](../configs/ossec-agent-localfile.xml)):

```bash
sudo vim /var/ossec/etc/ossec.conf
```

Add this block inside `<ossec_config>`:

```xml
<localfile>
  <log_format>json</log_format>
  <location>/home/cowrie/honeypot/var/log/cowrie/cowrie.json</location>
</localfile>
```

![Viewing agent ossec.conf on cowrie-sensor](../screenshots/setup/10-cowrie-sensor-wazuh-agent-ossec-conf.png)

Restart the agent and trigger a test event against Cowrie to verify JSON logs are written:

```bash
sudo systemctl restart wazuh-agent
# From local machine (or localhost): ssh -p 2223 test@localhost
sudo tail -n 5 /home/cowrie/honeypot/var/log/cowrie/cowrie.json
```

At this stage, **Wazuh Discover** (`wazuh-alerts-*`) shows standard OS alerts (like `sudo` / PAM logins on `cowrie-sensor`), while Cowrie events are not alerting yet because Wazuh has no built-in Cowrie rules.

![Wazuh Discover showing initial OS alerts for cowrie-sensor](../screenshots/setup/12-wazuh-discover-filter-cowrie-sensor.png)

---

## Phase 6: Enable Archives (`logall_json` + Filebeat)

To inspect *all* raw Cowrie events in OpenSearch—even before custom alert rules exist—enable archive logging on **`wazuh-manager`**.

### 1. Enable `<logall>` and `<logall_json>` in `ossec.conf`

Edit `/var/ossec/etc/ossec.conf` (reference: [configs/ossec-manager-logall.xml](../configs/ossec-manager-logall.xml)) inside `<global>`:

```xml
<global>
  <logall>yes</logall>
  <logall_json>yes</logall_json>
</global>
```

Restart the manager and verify Cowrie events appear in `archives.json`:

```bash
sudo systemctl restart wazuh-manager
sudo systemctl status wazuh-manager --no-pager
sudo ls -la /var/ossec/logs/archives/
sudo grep -c "cowrie" /var/ossec/logs/archives/archives.json
```

### 2. Enable Archives Shipping in Filebeat

Edit `/etc/filebeat/filebeat.yml` (reference: [configs/filebeat-archives.yml](../configs/filebeat-archives.yml)) and change `archives.enabled` from `false` to `true`:

```yaml
filebeat.modules:
  - module: wazuh
    alerts:
      enabled: true
    archives:
      enabled: true
```

Restart Filebeat:

```bash
sudo systemctl restart filebeat
sudo systemctl status filebeat --no-pager
```

### 3. Create the `wazuh-archives-*` Index Pattern

In the Wazuh Dashboard, open **Menu → Stack Management (Dashboards Management) → Index Patterns → Create index pattern**, enter `wazuh-archives-*`, and select `@timestamp` as the time field.

![Creating the wazuh-archives-* index pattern in Dashboards Management](../screenshots/setup/15-wazuh-create-archives-index-pattern.png)

Open **Discover**, switch the index pattern to `wazuh-archives-*`, and search `data.eventid: cowrie*` to see live honeypot events flowing in real time.

![Wazuh Discover querying wazuh-archives-* for Cowrie events](../screenshots/setup/16-wazuh-discover-archives-cowrie-events.png)

> **What just happened?** Every single Cowrie JSON event is now shipped over the VPC, archived by `wazuh-manager`, indexed by Filebeat/OpenSearch, and searchable in the Wazuh UI.

Next step: [04-custom-rules.md](04-custom-rules.md) — write custom detection rules (`100100`–`100106`) so Cowrie events generate real alerts and severities.
