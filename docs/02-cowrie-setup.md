# Cowrie Honeypot Setup (`cowrie-sensor`)

This guide walks through provisioning, hardening, and deploying **Cowrie** on an Ubuntu 24.04 DigitalOcean Droplet so that it captures live SSH (port `22`) and Telnet (port `23`) traffic safely as an unprivileged user.

> **Before You Begin:** Throughout this guide, replace placeholders like `<admin-user>`, `<droplet-public-ip>`, and `<your-passphrase>` with your own values. In the original lab, `<admin-user>` was `martymcfly` and `<droplet-public-ip>` was `142.93.112.14`.

---

## Prerequisites

Generate an Ed25519 SSH key pair on your local machine to access both cloud servers securely:

```bash
ssh-keygen -t ed25519 -C "cowrie-vps" -f ~/.ssh/cowrie_vps
# Enter a strong passphrase when prompted
cat ~/.ssh/cowrie_vps.pub
```

Copy the printed `.pub` key—you will paste it into DigitalOcean during Droplet creation.

---

## Phase 1: Provision the Droplet

Create a new Droplet in DigitalOcean with these settings:

| Setting | Value |
|---|---|
| **OS** | Ubuntu 24.04 (LTS) x64 |
| **Plan** | Basic Shared CPU — 1 vCPU, 1 GB RAM, 25 GB SSD (~$6/month) |
| **Authentication** | Paste your `~/.ssh/cowrie_vps.pub` SSH key |
| **VPC Network** | Default project VPC (e.g., `default-nyc1`, `10.116.0.0/20`) |
| **Networking** | Public IPv4 (and IPv6 if desired) |
| **Monitoring** | Improved metrics and monitoring (free) |
| **Hostname** | `cowrie-sensor` |

> **What just happened?** You spun up a minimal cloud Linux server on the same private VPC network where your Wazuh SIEM will live later.

---

## Phase 2: Server Hardening & Admin SSH Relocation

Because Cowrie needs to impersonate SSH on public port `22`, real administrative access must be moved to a different port (`2222`) and locked down before opening the honeypot.

### 1. Log in as `root` and Create a Non-Root Admin User

```bash
ssh -i ~/.ssh/cowrie_vps root@<droplet-public-ip>

apt update && apt upgrade -y
adduser <admin-user>
usermod -aG sudo <admin-user>

# Copy your SSH authorized_keys to the new admin user
rsync --archive --chown=<admin-user>:<admin-user> ~/.ssh /home/<admin-user>
```

> **Note:** If `apt upgrade` prompts about `/etc/ssh/sshd_config` modifications, keep your local version so you control the final config explicitly.

![OpenSSH server package upgrade prompt](../screenshots/setup/01-openssh-server-config-prompt.png)

Open a **second terminal** on your local machine and verify the new user works *before* disabling `root` login:

```bash
ssh -i ~/.ssh/cowrie_vps <admin-user>@<droplet-public-ip>
whoami       # should return <admin-user>
sudo whoami  # should return root
```

### 2. Move Admin SSH to Port `2222` & Disable Root/Password Logins

Edit `/etc/ssh/sshd_config` (reference: [configs/sshd_config.snippet](../configs/sshd_config.snippet)):

```bash
sudo vim /etc/ssh/sshd_config
```

Set or uncomment the following directives:

```text
Port 2222
PermitRootLogin no
PasswordAuthentication no
PubkeyAuthentication yes
```

![Editing /etc/ssh/sshd_config on cowrie-sensor](../screenshots/setup/02-cowrie-sensor-sshd-config.png)

### 3. Configure UFW & Restart Ubuntu 24.04 `ssh.socket`

Allow both `2222/tcp` and `22/tcp` temporarily so you don't lock yourself out while testing the port change:

```bash
sudo ufw allow 2222/tcp
sudo ufw allow 22/tcp
sudo ufw enable
sudo ufw status
```

On **Ubuntu 24.04**, OpenSSH uses systemd **socket activation** (`ssh.socket`). Restarting `ssh` alone may leave it on port `22`, so reload the daemon and restart `ssh.socket`:

```bash
sudo systemctl daemon-reload
sudo systemctl restart ssh.socket

# Confirm sshd is listening on port 2222
sudo ss -tlnp | grep ssh
```

![UFW status and SSH service verification](../screenshots/setup/03-cowrie-sensor-ufw-and-ssh-status.png)

Test logging in on port `2222` from a new local terminal, then clean up temporary port `22` access and reboot:

```bash
# On local machine:
ssh -i ~/.ssh/cowrie_vps -p 2222 <admin-user>@<droplet-public-ip>

# On cowrie-sensor:
sudo ufw delete allow 22/tcp
sudo ufw status   # should show only 2222/tcp
sudo reboot
```

> [!WARNING]
> Disabling `PermitRootLogin` will break DigitalOcean's browser-based "Web Console" if it relies on `root` login. Always keep your SSH key backed up and test new SSH rules in a second terminal before closing your active session.

> **What just happened?** Your server now rejects password brute-forcing and `root` SSH logins, only accepts your Ed25519 key on port `2222`, and has an active firewall blocking everything else.

---

## Phase 3: Install & Configure Cowrie

### 1. Create an Unprivileged `cowrie` User & Install Dependencies

Never run a honeypot as `root` or as a `sudo` user:

```bash
sudo adduser --disabled-password --gecos "" cowrie
id cowrie
groups cowrie   # verify cowrie is NOT in the sudo group

sudo apt update
sudo apt install -y git python3-venv python3-dev python3-pip \
  libssl-dev libffi-dev build-essential libpython3-dev python3-minimal authbind
python3 --version
```

### 2. Clone Cowrie into `/home/cowrie/honeypot`

Switch to the `cowrie` user and install Cowrie inside a Python virtual environment:

```bash
sudo su - cowrie
cd ~
git clone https://github.com/cowrie/cowrie honeypot
cd honeypot

python3 -m venv venv
source venv/bin/activate
pip install --upgrade pip
pip install --upgrade -r requirements.txt
pip install --upgrade -e .

# Verify installation & initialize default config/var directories
which cowrie
cowrie --help
cowrie init
ls etc/   # should contain cowrie.cfg / cowrie.cfg.dist
ls var/   # should contain lib/ log/ run/
```

### 3. Configure `etc/cowrie.cfg`

Edit `/home/cowrie/honeypot/etc/cowrie.cfg` (or create it with these overrides — see [configs/cowrie.cfg.overrides](../configs/cowrie.cfg.overrides) and the full reference template [configs/cowrie.cfg](../configs/cowrie.cfg)):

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

### 4. Start Cowrie & Test Locally

```bash
cowrie start
cowrie status
ss -tlnp | grep -E '2223|2224'
```

From another terminal on `cowrie-sensor`, connect to Cowrie's local SSH port (`2223`) using any dummy password (e.g., `test123`) to verify shell emulation and JSON logging:

```bash
ssh -p 2223 root@localhost
# Inside the fake shell (root@ubuntu-app03:~#):
whoami
ls
cat /etc/passwd
exit
```

![Testing local SSH login into Cowrie honeypot](../screenshots/setup/04-cowrie-local-ssh-honeypot-test.png)

Verify structured JSON events were written:

```bash
tail -20 /home/cowrie/honeypot/var/log/cowrie/cowrie.json
```

> **What just happened?** Cowrie is running safely as the non-privileged `cowrie` user on ports `2223` (SSH) and `2224` (Telnet), simulating an `ubuntu-app03` host and writing JSON logs to `cowrie.json`.

---

## Phase 4: Public Exposure, NAT Redirect & Systemd Persistence

Right now, Cowrie listens on `2223` and `2224`, but internet scanners target ports `22` and `23`. We bridge the gap using UFW NAT redirection and a `systemd` service.

### 1. Open Firewall Ports & Configure UFW NAT Redirects

> [!IMPORTANT]
> **Avoid `iptables-persistent` with UFW:** Installing `iptables-persistent` / `netfilter-persistent` on Ubuntu removes `ufw`. Instead, put the `*nat` redirect rules directly at the top of `/etc/ufw/before.rules` (reference: [configs/ufw-before.rules.snippet](../configs/ufw-before.rules.snippet)).

As your admin user (`<admin-user>`), configure UFW rules:

```bash
sudo ufw default deny incoming
sudo ufw default allow outgoing
sudo ufw allow 2222/tcp   # admin SSH
sudo ufw allow 22/tcp     # public SSH trap
sudo ufw allow 23/tcp     # public Telnet trap
sudo ufw allow 2223/tcp   # Cowrie SSH target
sudo ufw allow 2224/tcp   # Cowrie Telnet target
```

Edit `/etc/ufw/before.rules` and add this `*nat` block at the **very top** of the file, above the existing `*filter` section:

```text
*nat
:PREROUTING ACCEPT [0:0]
-A PREROUTING -p tcp --dport 22 -j REDIRECT --to-port 2223
-A PREROUTING -p tcp --dport 23 -j REDIRECT --to-port 2224
COMMIT
```

Reload UFW so the NAT rules take effect and verify them:

```bash
sudo ufw disable && sudo ufw enable
sudo ufw status verbose
sudo iptables -t nat -L PREROUTING -n --line-numbers
```

### 2. Test Public Honeypot Access

From your **local workstation**, try SSHing to the Droplet's standard port `22`:

```bash
ssh -p 22 root@<droplet-public-ip>
```

> **Tip:** Your local SSH client will warn that the host key changed/looks suspicious because Cowrie is answering on port `22` instead of real `sshd` (which is on `2222`). That's expected! If needed for testing, clear the temporary `known_hosts` entry (`ssh-keygen -f "$HOME/.ssh/known_hosts" -R "<droplet-public-ip>"`). Never type a real password into the honeypot.

### 3. Create the `systemd` Service for Auto-Start on Boot

Stop the manual Cowrie instance first, then create `/etc/systemd/system/cowrie.service` matching [configs/cowrie.service](../configs/cowrie.service):

```bash
sudo -u cowrie bash -c 'cd /home/cowrie/honeypot && venv/bin/cowrie stop'
sudo vim /etc/systemd/system/cowrie.service
```

Paste:

```ini
[Unit]
Description=Cowrie SSH/Telnet Honeypot
After=network.target

[Service]
Type=forking
User=cowrie
Group=cowrie
WorkingDirectory=/home/cowrie/honeypot
Environment=PATH=/home/cowrie/honeypot/venv/bin
ExecStart=/home/cowrie/honeypot/venv/bin/cowrie start
ExecStop=/home/cowrie/honeypot/venv/bin/cowrie stop
PIDFile=/home/cowrie/honeypot/var/run/cowrie.pid
Restart=on-failure
RestartSec=5

[Install]
WantedBy=multi-user.target
```

Enable, start, and reboot-test:

```bash
sudo systemctl daemon-reload
sudo systemctl enable cowrie
sudo systemctl start cowrie
sudo reboot
```

---

## Verification Checklist

Log back in via admin port `2222` after the reboot and run these checks:

```bash
sudo systemctl status cowrie --no-pager
sudo ufw status verbose
sudo iptables -t nat -L PREROUTING -n --line-numbers
ss -tlnp | grep -E '2222|2223|2224'
```

![Cowrie firewall, NAT rules, and systemd service active after setup](../screenshots/setup/05-cowrie-sensor-firewall-nat-and-service.png)

Expected result:
- `cowrie.service` is `active (running)`.
- `PREROUTING` shows `REDIRECT` rules for `tcp dpt:22 redir ports 2223` and `tcp dpt:23 redir ports 2224`.
- Real `sshd` is listening on `2222`, and Cowrie is listening on `2223` and `2224`.

Next step: [03-wazuh-setup.md](03-wazuh-setup.md) — build the private Wazuh SIEM and ship Cowrie logs into it.
