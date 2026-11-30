# Architecture & Security Design

This document details the infrastructure, network segmentation, port layout, log pipeline, and security design decisions behind the honeypot lab.

---

## Design Goals

1. **Attract realistic internet attack traffic** on standard SSH (`22`) and Telnet (`23`) ports using Cowrie.
2. **Centralize and analyze logs in Wazuh SIEM** with custom alerting rules and visualizations.
3. **Isolate the SIEM from the public internet** so that only the operator can access the Wazuh dashboard, and sensor-to-manager telemetry travels exclusively over a private VPC.
4. **Follow least-privilege hardening** on every host (non-root admin users, key-only SSH on a non-standard port, unprivileged `cowrie` service account).

---

## Network Topology & Trust Boundaries

Both cloud virtual machines (Droplets) were provisioned in **DigitalOcean** (`default-nyc1` project VPC, subnet `10.116.0.0/20`) running **Ubuntu 24.04 LTS x64**.

```mermaid
flowchart LR
    ATK["Internet Scanners & Botnets"]
    OPS["Operator Machine"]

    subgraph DO["DigitalOcean Cloud (VPC: default-nyc1 / 10.116.0.0/20)"]
        subgraph SENSOR["cowrie-sensor (142.93.112.14 / 10.116.0.2)"]
            UFW_S["UFW NAT PREROUTING<br/>22 -> 2223 | 23 -> 2224"]
            COW["Cowrie Honeypot (user: cowrie)<br/>SSH: 2223 | Telnet: 2224"]
            LOG["cowrie.json"]
            AGT["Wazuh Agent v4.9.2-1"]
            UFW_S --> COW --> LOG --> AGT
        end

        subgraph MANAGER["wazuh-manager (Private: 10.116.0.3)"]
            UFW_M["UFW (VPC-only 1514, 1515)"]
            WM["Wazuh Manager + analysisd<br/>(Custom Rules 100100-100106)"]
            FB["Filebeat (archives: true)"]
            OS["Wazuh Indexer (OpenSearch)"]
            WD["Wazuh Dashboard (127.0.0.1:443)"]
            UFW_M --> WM --> FB --> OS --> WD
        end

        AGT -- "Encrypted Agent Channel<br/>TCP 1514 & 1515 (VPC Only)" --> UFW_M
    end

    ATK -- "Public TCP 22 (SSH) & 23 (Telnet)" --> UFW_S
    OPS -- "Admin SSH (TCP 2222, Key-Only)" --> SENSOR
    OPS -- "SSH Tunnel: -L 8443:localhost:443<br/>over TCP 2222" --> WD
```

---

## Log & Telemetry Pipeline

Every interaction inside Cowrie flows through the following stages before appearing in the dashboard:

```mermaid
flowchart TD
    A["Attacker connects to 142.93.112.14:22 or :23"] --> B["UFW before.rules *nat REDIRECT -> :2223 / :2224"]
    B --> C["Cowrie logs JSON event to /home/cowrie/honeypot/var/log/cowrie/cowrie.json"]
    C --> D["Wazuh Agent (<localfile> log_format: json) tails cowrie.json"]
    D --> E["Forwarded over VPC 10.116.0.0/20 (TCP 1514) to wazuh-manager"]
    E --> F["wazuh-analysisd decodes JSON flat (sensor, eventid, src_ip, input)"]
    F --> G1["Matched Rules 100100-100106 -> alerts.json -> wazuh-alerts-*"]
    F --> G2["logall_json=yes -> archives.json -> Filebeat -> wazuh-archives-*"]
    G1 --> H["Wazuh Dashboard (https://localhost:8443 via SSH tunnel)"]
    G2 --> H
```

> [!NOTE]
> **Why both `alerts.json` and `archives.json`?**
> Initially, Cowrie events arrived at the manager without matching any custom rules, so nothing appeared in `alerts.json`. Enabling `<logall_json>yes</logall_json>` and `archives.enabled: true` in Filebeat guaranteed that *every* raw Cowrie event was indexed under `wazuh-archives-*` for inspection and dashboarding—and also let us extract real events to debug `local_rules.xml`.

---

## Droplet Specifications

| Attribute | `cowrie-sensor` | `wazuh-manager` |
|---|---|---|
| **Role** | Internet-facing SSH/Telnet Honeypot | Centralized SIEM, Indexer & Dashboard |
| **OS** | Ubuntu 24.04 LTS x64 | Ubuntu 24.04 LTS x64 |
| **Plan / Size** | Basic Shared CPU — 1 GB RAM / 1 vCPU / 25 GB SSD | Basic Shared CPU — 4 GB RAM / 2 vCPU |
| **Public Exposure** | Ports `22`, `23` (honeypot), `2222` (admin SSH) | Port `2222` (admin SSH only — no public SIEM ports) |
| **Private VPC IP** | `10.116.0.2` (`default-nyc1`, `10.116.0.0/20`) | `10.116.0.3` (`default-nyc1`, `10.116.0.0/20`) |
| **Admin User** | Non-root `sudo` user (`martymcfly` in original lab) | Non-root `sudo` user (`martymcfly2` in original lab) |
| **Service User** | Unprivileged `cowrie` (no `sudo`) | `wazuh` / `wazuh-indexer` / `wazuh-dashboard` |

---

## Port Mapping Matrix

### `cowrie-sensor` (`10.116.0.2`)

| Port | Protocol | Exposure | Purpose |
|---|---|---|---|
| `22` | TCP | Public (`ufw allow 22/tcp`) | Public SSH trap — redirected via UFW `*nat` to `2223` |
| `23` | TCP | Public (`ufw allow 23/tcp`) | Public Telnet trap — redirected via UFW `*nat` to `2224` |
| `2222` | TCP | Public (`ufw allow 2222/tcp`) | Real administrative SSH (key-only, `PermitRootLogin no`) |
| `2223` | TCP | Local/Redirect target | Cowrie SSH listener (`tcp:2223:interface=0.0.0.0`) |
| `2224` | TCP | Local/Redirect target | Cowrie Telnet listener (`tcp:2224:interface=0.0.0.0`) |

### `wazuh-manager` (`10.116.0.3`)

| Port | Protocol | Exposure | Purpose |
|---|---|---|---|
| `2222` | TCP | Public (`ufw allow 2222/tcp`) | Real administrative SSH + SSH tunnel entry point |
| `1514` | TCP | **VPC Only** (`10.116.0.0/20`) | Wazuh agent event telemetry ingestion |
| `1515` | TCP | **VPC Only** (`10.116.0.0/20`) | Wazuh agent enrollment / registration |
| `443` | TCP | **Localhost Only** (`SSH -L 8443:localhost:443`) | Wazuh Dashboard HTTPS interface (never exposed in UFW) |

---

## Key Security & Engineering Decisions

### 1. Separating Sensor and SIEM Across Two Hosts
A honeypot is intentionally exposed to untrusted internet scanners. Keeping Wazuh on a separate Droplet ensures that even if a sensor compromise occurred, attacker traffic cannot directly reach or tamper with historical logs, alert rules, or the OpenSearch database.

### 2. Zero Public SIEM Exposure (SSH Tunnel Access)
Rather than opening port `443` on `wazuh-manager` to the internet—which would expose the Wazuh login portal to scanners—the dashboard is accessed exclusively over an encrypted SSH tunnel from the operator's workstation:

```bash
ssh -i ~/.ssh/cowrie_vps -p 2222 -L 8443:localhost:443 <admin-user>@<wazuh-manager-ip>
```

Once connected, browsing to `https://localhost:8443` reaches the dashboard securely without adding any public firewall attack surface.

### 3. Moving Admin SSH to Port `2222`
Because Cowrie needs to impersonate a real SSH server on port `22`, real administrative SSH was moved to `2222` on both hosts with `PermitRootLogin no`, `PasswordAuthentication no`, and `PubkeyAuthentication yes`. On Ubuntu 24.04, `sshd` uses systemd socket activation (`ssh.socket`), requiring a `systemctl daemon-reload && systemctl restart ssh.socket` before closing port `22` in UFW.

### 4. Unprivileged Honeypot Execution + UFW `*nat` Redirect
Running Cowrie as `cowrie` (non-sudo) prevents it from binding directly to privileged ports `< 1024`. Instead of granting broad capabilities or running as `root`, Cowrie binds to `2223` and `2224` while `/etc/ufw/before.rules` performs `PREROUTING REDIRECT` from `22 → 2223` and `23 → 2224`. Keeping the NAT rules inside UFW avoids conflicts with `iptables-persistent` (which removes UFW when installed).

### 5. Version-Pinning the Wazuh Agent
Installing `wazuh-agent` without pinning pulled a newer package version than the `4.9.2` manager, blocking communication. Pinning `wazuh-agent=4.9.2-1` and applying `apt-mark hold wazuh-agent` kept the agent/manager protocol aligned.

---

## Cost Summary

- Running both DigitalOcean Droplets continuously cost roughly **$1.00 USD/day** combined (DigitalOcean bills hourly regardless of whether a Droplet is powered on or off while resources are allocated).
- The entire multi-day collection and analysis run was covered using **$5 in free DigitalOcean credits**, resulting in **$0 out-of-pocket cost**.
