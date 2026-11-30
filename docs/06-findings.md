# Findings & Attacker Behavior Analysis

This document analyzes the real internet traffic captured by `cowrie-sensor` between **September 13 and September 16, 2026**, combining raw Cowrie JSON logs (`data/raw/cowrie/`), Wazuh alerts (`data/raw/wazuh/`), and exported dashboard CSVs (`data/exports/`).

---

## Plain-English Summary: Who Attacked the Honeypot?

> **What does all this data mean?**
> Almost none of the activity came from a human sitting at a keyboard. Within hours of going live, automated botnets and internet-wide scanners found the server, logged in with common default passwords (like `123456` and `admin`), and fired pre-written command lists in fractions of a second—trying to figure out what kind of Linux device or IoT router they had landed on, whether they could drop malware, or whether the server had fast CPUs/GPUs worth hijacking.

---

## Summary Capture Metrics (Sept 13–16, 2026)

Measured directly across all four Cowrie JSON log files in [data/raw/cowrie/](../data/raw/cowrie/):

| Metric | Value | Notes |
|---|---|---|
| **Collection Window** | Sept 13 – Sept 16, 2026 | ~3 days live on `142.93.112.14` |
| **Total Cowrie Events** | **101,192** | `853` (Sep 13) + `21,720` (Sep 14) + `38,249` (Sep 15) + `40,370` (Sep 16) |
| **Total Connection Sessions** | **11,986** | `cowrie.session.connect` events |
| **Unique Attacker IPs (Full Run)** | **683** | Across all 4 daily logs (`217` unique IPs in `cowrie.json` on Sep 16 alone) |
| **Protocol Split (All Sessions)** | **75.7% SSH / 24.3% Telnet** | `9,075` SSH sessions vs. `2,911` Telnet sessions |
| **Executed Shell Commands** | **18,708** | `cowrie.command.input` events (`+ 7,116` failed/unrecognized commands) |
| **Successful Decoy Logins** | **10,323** | `cowrie.login.success` vs. `173` `cowrie.login.failed` |
| **File Download Attempts** | **162** | `cowrie.session.file_download` (`+ 143` failed download attempts) |

### Why Early Notes Mentioned 83–87% Telnet vs. 75.7% SSH Overall

In the earliest dashboard snapshots on **September 14 (18:43–18:52)**, Telnet botnets hit the sensor first and accounted for **83%–87.5%** of alerts (`14`–`15` hits vs. `2`–`3` SSH). Over the next 48 hours, massive SSH brute-force and recon waves arrived—especially **4,854 SSH connections on September 16**—shifting the final 4-day connection split to **75.7% SSH / 24.3% Telnet**:

| Date (UTC) | SSH Sessions | Telnet Sessions | Total Events Logged |
|---|---|---|---|
| `2026-09-13` | 38 | 71 | 853 |
| `2026-09-14` | 2,247 | 626 | 21,720 |
| `2026-09-15` | 1,936 | 1,810 | 38,249 |
| `2026-09-16` | 4,854 | 404 | 40,370 |
| **Total** | **9,075 (75.7%)** | **2,911 (24.3%)** | **101,192** |

---

## Top Attacker IP Addresses

From the full Cowrie capture (and mirrored in [data/exports/top-attacker-ips.csv](../data/exports/top-attacker-ips.csv)):

| Rank | Source IP | Total Raw Events | Observed Behavior |
|---|---|---|---|
| 1 | `132.148.73.100` | 15,899 | Repeated Mirai/Gafgyt IoT shell sequence (`enable`, `system`, `shell`, `sh`, `linuxshell`) |
| 2 | `109.160.32.110` | 11,480 | Coordinated SSH recon (`uname -s -v -n -r -m`) |
| 3 | `109.160.32.73` | 11,480 | Coordinated SSH recon (`uname -s -v -n -r -m`) |
| 4 | `109.160.32.100` | 11,480 | Coordinated SSH recon (`uname -s -v -n -r -m`) |
| 5 | `109.160.32.81` | 11,480 | Coordinated SSH recon (`uname -s -v -n -r -m`) |
| 6 | `109.160.32.64` | 11,480 | Coordinated SSH recon (`uname -s -v -n -r -m`) |
| 7 | `166.62.41.96` | 4,961 | Mirai/Gafgyt IoT shell sequence (`enable`, `system`, `shell`, `sh`, `linuxshell`) |
| 8 | `157.245.253.169` | 2,177 | Mirai/Gafgyt IoT shell sequence (`enable`, `system`, `shell`, `sh`, `linuxshell`) |
| 9 | `198.46.134.48` | 1,965 | Early Telnet/SSH botnet probe (`enable`, `system`, `shell`, `sh`, `linuxshell`, `/bin/busybox UNSTABLE`) |
| 10 | `109.160.32.34` | 1,622 | Same `109.160.32.0/24` cluster running `uname` fingerprinting |

![Top Attacker IPs panel maximized showing top 10 sources](../screenshots/dashboard/22-panel-top-attacker-ips-last-5d.png)

> **Coordinated `/24` Subnet Activity:** Seven of the top 12 IPs belong to **`109.160.32.0/24`** (`.34`, `.47`, `.64`, `.73`, `.81`, `.100`, `.110`). Five of them generated **exactly 11,480 events each** (1,437 sessions apiece in the Wazuh export), clearly indicating a distributed botnet or scanner fleet running identical automation scripts in lockstep.

---

## Attacker Tactics & Observed Command Patterns

### 1. Mirai / Gafgyt IoT Botnet Shell Probing
Multiple distinct IPs—including `132.148.73.100`, `166.62.41.96`, `157.245.253.169`, and `198.46.134.48`—executed the exact same rapid-fire sequence upon login:

```text
enable
system
shell
sh
linuxshell
/bin/busybox UNSTABLE
```

**Why attackers run this:** Different embedded routers and IoT devices drop authenticated users into restricted management CLIs (Cisco-like `enable`, Huawei/ZTE `system` or `linuxshell`, or standard `sh`). Automated Mirai/Gafgyt-family worms send all of them back-to-back so whichever prompt works unlocks a real POSIX shell, then invoke `/bin/busybox` to verify applet availability before downloading an architecture-specific binary.

![Live Wazuh alert stream capturing Telnet Mirai-style commands from 198.46.134.48](../screenshots/attacks/04-cowrie-telnet-attack-alerts-tail.png)

### 2. Hex-Encoded Bashlite / Gafgyt Marker (`GAYFGT`)
Executed **537 times** by hosts such as `168.121.220.66`, `182.114.136.185`, `112.36.74.46`, and `115.224.56.124`:

```bash
echo -e "\x47\x41\x59\x46\x47\x54"
```

The hex escapes `\x47\x41\x59\x46\x47\x54` decode directly to **`GAYFGT`**, a well-known signature used by **Bashlite / Gafgyt** botnets to confirm that interactive shell command execution (`echo -e`) works before staging malware.

### 3. Automated Kernel & Architecture Fingerprinting (`uname`)
The single most frequent command in the entire capture—**7,521 occurrences** (plus **200** `/bin/./uname -s -v -n -r -m` variants from `45.148.10.183` and `2.57.122.238`):

```bash
uname -s -v -n -r -m
```

Attackers check kernel version (`-r`), OS (`-s`), and CPU architecture (`-m`, e.g., `x86_64`, `arm`, `mips`) so their dropper fetches the matching compiled binary.

### 4. Multi-Line Hardware & GPU Profiler Script (`195.178.110.227`)
Executed **291 times** across repeated sessions, `195.178.110.227` pasted a large shell script ([data/exports/attacker-commands.csv](../data/exports/attacker-commands.csv), lines 330–423) that collects:
- `UNAME`, `ARCH`, `UPTIME`, `CPUS` (`nproc`), and `CPU_MODEL` (`/proc/cpuinfo`, `lscpu`)
- **`GPU` (`lspci | grep -i vga` / `nvidia`)** — strong indicator of **cryptomining / GPU-hijack reconnaissance** checking whether the cloud VM has valuable compute hardware
- `last` login history
- A `===SHELL_BEHAVIOR===` fingerprint creating and executing a temporary `./filter` script to verify `chmod +x` and script execution

### 5. SSH Backdoor Persistence & Payload Staging
Other notable commands observed in the raw logs include:
- **SSH Key Hijacking (`66`–`67` occurrences):**
  `cd ~; chattr -ia .ssh; lockr -ia .ssh` followed by `rm -rf .ssh && mkdir .ssh && echo "ssh-rsa AAAAB3Nza..." >> .ssh/authorized_keys` — attempting to wipe existing authorized keys and lock the attacker's backdoor key in place.
- **Writable Directory Staging (`28` occurrences each across `/tmp`, `/var`, `/var/tmp`):**
  `>/tmp/d && chmod 777 /tmp/d && /tmp/d` — testing where binaries can be written and executed.
- **Direct Malware Downloads (`162` attempts):**
  For example, `160.119.66.206` attempting to fetch `http://160.119.66.206/bins/kla.sh` and `http://160.119.66.206/bins/net.x86_64`.

---

## Most Attempted Credentials

Even though Cowrie was configured with default authentication behavior that allowed login (`10,323` successful decoy logins), logging the credential pairs revealed classic brute-force dictionaries:

| Top Usernames | Count | Top Passwords | Count |
|---|---:|---|---:|
| `root` | 4,428 | `123456` | 633 |
| `admin` | 742 | `admin` | 325 |
| `ubuntu` | 322 | `123` | 272 |
| `user` | 244 | `1234` | 260 |
| `deploy` | 177 | `password` | 203 |
| `test` | 151 | `root` | 173 |

---

## Wazuh Alert Rule Breakdown

Across the captured `data/raw/wazuh/alerts.json` (`40,796` total alerts, `40,396` Cowrie events):

| Rule ID | Description | Count |
|---|---|---:|
| `100100` | Cowrie honeypot event (base match) | 19,641 |
| `100104` | Command executed by attacker | 5,328 |
| `100101` | New connection | 5,262 |
| `100106` | Session closed | 5,262 |
| `100102` | Successful honeypot login | 4,783 |
| `100105` | File download attempt | 76 |
| `100103` | Failed login attempt | 42 |

![Event Type Breakdown panel showing alert rule distribution](../screenshots/dashboard/21-panel-event-type-breakdown-last-5d.png)

---

## Key Takeaways

1. **Public SSH/Telnet ports attract automated scanning almost immediately** — there is no "grace period" on cloud IP ranges.
2. **Credential hygiene matters** — `root` + `123456` / `admin` remain the top automated guesses, which is why moving admin SSH to port `2222` with `PermitRootLogin no` and Ed25519 keys completely eliminates that risk.
3. **Different botnet ecosystems overlap on the same target** — IoT Mirai/Bashlite worms probe `enable`/`system`/`linuxshell` and `GAYFGT`, while cloud-focused attackers fingerprint `lscpu`, NVIDIA GPUs, and `.ssh/authorized_keys`.
