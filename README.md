# Honeypot Lab — Cowrie SSH/Telnet Honeypot + Wazuh SIEM

An internet-facing **Cowrie** SSH/Telnet honeypot feeding structured JSON telemetry over a private DigitalOcean VPC into an isolated **Wazuh SIEM**, complete with custom detection rules, a 4-panel dashboard, and reproducible step-by-step guides.

> **Built With AI & Human-Reviewed (Academic Integrity & Honesty) — For Other Students:** In the interest of honesty and academic integrity, **AI was used extensively throughout this entire project** via **Antigravity (`agy` CLI)** (student subscription). Rather than only assisting with documentation afterward, AI helped me set up the environment, configure Cowrie, Wazuh, and firewall/SSH settings, troubleshoot and fix issues whenever something broke, and write and organize the guides. **Crucially, all documentation and anything generated or modified by AI or agents was carefully reviewed by me—a human—and verified on the live servers**, because it is very important never to blindly trust generated commands, security configurations, or explanations without human verification. The goal of sharing this repository openly is to **help other students** learn how to build and debug a real-world honeypot and SIEM pipeline from scratch, while modeling an honest, human-verified AI workflow.

---

## What Is This? (Plain English)

A **honeypot** is a decoy server designed to look like an ordinary Linux computer open for remote login. Instead of running real services, it traps automated bots and scanners inside a fake shell and logs every password guess, shell command, and malware download attempt.

To analyze those logs safely, the decoy (`cowrie-sensor`) sends its data over a private cloud network (VPC) to a separate monitoring server running **Wazuh SIEM** (`wazuh-manager`). The SIEM never exposes its web dashboard to the public internet—it is accessible only through an encrypted SSH tunnel from the operator's workstation.

New to honeypots or SIEMs? Start with the zero-jargon conceptual guide: **[docs/00-overview.md](docs/00-overview.md)**.

---

## Architecture

```mermaid
flowchart LR
    ATK["Internet Scanners & Botnets"]
    OPS["Operator Workstation"]

    subgraph VPC["DigitalOcean VPC: default-nyc1 (10.116.0.0/20)"]
        subgraph SENSOR["cowrie-sensor (142.93.112.14 | VPC 10.116.0.2)"]
            NAT["UFW *nat Redirect<br/>22->2223 | 23->2224"]
            COW["Cowrie Honeypot<br/>(unprivileged user)"]
            AGT["Wazuh Agent v4.9.2-1"]
            NAT --> COW --> AGT
        end

        subgraph SIEM["wazuh-manager (VPC 10.116.0.3 | No Public SIEM Ports)"]
            MGR["Wazuh Manager<br/>Rules 100100-100106"]
            IDX["Filebeat + OpenSearch"]
            UI["Wazuh Dashboard<br/>(127.0.0.1:443)"]
            MGR --> IDX --> UI
        end

        AGT -- "TCP 1514 / 1515 (VPC Only)" --> MGR
    end

    ATK -- "Public TCP 22 & 23" --> NAT
    OPS -- "SSH Key-Only (TCP 2222)" --> SENSOR
    OPS -- "SSH Tunnel: -L 8443:localhost:443 (TCP 2222)" --> UI
```

---

## Key Findings Snapshot (Sept 13–16, 2026)

| Metric | Result |
|---|---|
| **Live Collection Window** | Sept 13 – Sept 16, 2026 (~3 days) |
| **Total Cowrie Events Logged** | **101,192** (`853` Sep 13 · `21,720` Sep 14 · `38,249` Sep 15 · `40,370` Sep 16) |
| **Total Connection Sessions** | **11,986** (`9,075` SSH **75.7%** / `2,911` Telnet **24.3%**) |
| **Unique Attacker IPs** | **683** across full 4-day capture (**217** on Sept 16 alone) |
| **Executed Commands / Downloads** | **18,708** command inputs · **162** file-download attempts |
| **Infrastructure Cost** | ~$1/day combined ($0 out-of-pocket using $5 DigitalOcean credit) |

### Top Attacker IPs & Observed Patterns

| Source IP | Raw Events | Primary Observed Activity |
|---|---:|---|
| `132.148.73.100` | 15,899 | Mirai/Gafgyt IoT shell sequence (`enable`, `system`, `shell`, `sh`, `linuxshell`) |
| `109.160.32.110` / `.73` / `.100` / `.81` / `.64` | 11,480 each | Coordinated `/24` scanner fleet running `uname -s -v -n -r -m` |
| `166.62.41.96` | 4,961 | Automated Mirai/Gafgyt IoT shell sequence |
| `157.245.253.169` | 2,177 | Automated Mirai/Gafgyt IoT shell sequence |
| `198.46.134.48` | 1,965 | Telnet/SSH botnet probe (`enable → system → shell → sh → linuxshell → /bin/busybox UNSTABLE`) |

Other captured behaviors include `echo -e "\x47\x41\x59\x46\x47\x54"` (`GAYFGT` Bashlite/Gafgyt marker, 537 hits), a multi-line CPU/NVIDIA-GPU profiler script from `195.178.110.227`, and `.ssh/authorized_keys` persistence attempts.

![Cowrie Honeypot Dashboard showing Last 5 days overview](screenshots/dashboard/18-dashboard-full-sep16-last-5d.png)

---

## Project Goals

- **Help Other Students Learn:** Provide an approachable, honest, end-to-end reference (including raw configs, real troubleshooting fixes, plain-English guides, transparent AI attribution, and human-reviewed documentation) so other students can reproduce the lab, see how issues were resolved, and remember why human review of AI-generated work matters.
- **Infrastructure Hardening:** Non-root `sudo` admins, key-only SSH relocated to port `2222`, unprivileged `cowrie` execution, and UFW default-deny policies.
- **Network Segmentation:** Two-host separation with VPC-only (`10.116.0.0/20`) SIEM ingestion and SSH-tunneled dashboard access.
- **End-to-End Log Pipeline:** Cowrie JSON → Wazuh Agent → Wazuh Manager archives & custom rules (`100100`–`100106`) → OpenSearch Dashboard.
- **Threat Analysis:** Capture, classify, and export real-world automated botnet behavior into reproducible datasets.

---

## Documentation Index

| Guide | Description |
|---|---|
| [00-overview.md](docs/00-overview.md) | Plain-English explanation of honeypots, Cowrie, Wazuh SIEM, VPCs, and SSH tunnels |
| [01-architecture.md](docs/01-architecture.md) | Network & telemetry diagrams, Droplet specs, port matrix, and security rationale |
| [02-cowrie-setup.md](docs/02-cowrie-setup.md) | Step-by-step guide to provisioning, hardening, and running Cowrie on Ubuntu 24.04 |
| [03-wazuh-setup.md](docs/03-wazuh-setup.md) | Setting up Wazuh Manager, SSH tunnel, pinned agent, `logall_json`, and Filebeat archives |
| [04-custom-rules.md](docs/04-custom-rules.md) | Custom rules `100100`–`100106` and debugging the `data.` JSON field-path mismatch |
| [05-dashboard.md](docs/05-dashboard.md) | Building the 4-panel Cowrie Honeypot Dashboard and exporting CSV snapshots |
| [06-findings.md](docs/06-findings.md) | Deep dive into captured stats, botnet TTPs, credential guesses, and recon scripts |
| [07-configs-reference.md](docs/07-configs-reference.md) | Student reference mapping every file in `configs/` to its server path and overrides |
| [troubleshooting.md](docs/troubleshooting.md) | Symptom → Cause → Fix guide for all 8 real issues hit during the build |
| [report/summary.md](report/summary.md) | Standalone portfolio lab report summarizing methodology, findings, and lessons learned |

---

## Repository Structure

```text
honeypot-lab/
├── README.md                  # Project landing page & quick navigation
├── report/
│   └── summary.md             # Formal portfolio lab report
├── docs/                      # Complete conceptual, build, rule, dashboard & findings docs
├── configs/                   # Reference server configs (Cowrie, UFW, SSH, Wazuh, Filebeat)
├── data/
│   ├── raw/                   # Raw Cowrie JSON logs & Wazuh alerts/archives JSON
│   └── exports/               # Dashboard CSV exports (IPs, events, attacker commands)
├── notes/                     # Original raw build & debugging session notes
└── screenshots/               # Chronological setup, live attack, and dashboard captures
```
