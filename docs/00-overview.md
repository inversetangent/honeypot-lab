# Plain-English Overview: What Is This Project?

If you are new to cybersecurity, networking, or Linux servers, start here. This page explains everything built in this project using plain English—no commands, no XML, and no terminal jargon.

---

## The Big Picture in One Paragraph

This project sets up a **decoy server** on the public internet that pretends to be a normal Linux computer open for remote login. When automated bots or curious attackers try to break in, the decoy lets them inside a **fake, isolated shell** and secretly records every keystroke, password guess, and command they run. Those recordings are sent over a **private, hidden network** to a separate **security monitoring server**, which organizes the raw logs into alerts and visual dashboards.

---

## Key Concepts Explained Simply

### 1. What Is a Honeypot?
Think of a **honeypot** like a realistic-looking safe left in a storefront window with a camera hidden inside it. There is nothing valuable inside, and it is completely separate from the real cash register. Its only job is to attract thieves so you can watch how they try to break in and what tools they bring with them.

In cybersecurity, a honeypot is a decoy computer or service designed to look vulnerable so attackers interact with it while defenders log everything they do.

### 2. What Are SSH and Telnet?
- **SSH (Secure Shell, Port 22)** is the standard, encrypted way administrators log into remote Linux servers to run commands.
- **Telnet (Port 23)** is an older, unencrypted version of remote login still found on many routers, cameras, and Internet of Things (IoT) devices.

Because millions of servers and smart devices leave SSH or Telnet open with weak passwords, internet worms and botnets scan ports `22` and `23` nonstop, 24 hours a day.

### 3. What Is Cowrie?
**Cowrie** is the open-source honeypot software used in this project. Instead of running a real Linux operating system that an attacker could actually take over, Cowrie **fakes** one:
- It answers connections on SSH and Telnet.
- It pretends to accept logins (after recording the username and password the attacker tried).
- It presents a convincing fake Linux terminal (`root@ubuntu-app03:~#`) with fake files.
- Every single event—connections, logins, commands, and attempted malware downloads—is written to a structured log file (`cowrie.json`).

### 4. What Is a SIEM (and Wazuh)?
Reading tens of thousands of raw log lines by hand is exhausting. A **SIEM (Security Information and Event Management)** system acts like a security operations center in a box: it collects logs from servers, checks them against detection rules, raises alerts when important things happen, and draws charts so you can spot patterns quickly.

**Wazuh** is the open-source SIEM platform used here. It has two main pieces:
- **Wazuh Agent**: A lightweight helper installed on the honeypot server that watches Cowrie's log file and forwards new lines as soon as they appear.
- **Wazuh Manager, Indexer & Dashboard**: The central brain that receives those logs, runs custom alert rules against them, stores them for fast searching, and displays charts in a web browser.

### 5. Why Use Two Separate Servers and a VPC?
A honeypot's entire job is to be attacked. Putting your security monitoring dashboard on the same machine as the decoy would be risky—and exposing the Wazuh login page to the public internet would make your monitoring server a target too.

Instead, this lab uses **two separate cloud servers (DigitalOcean Droplets)**:
1. **`cowrie-sensor`** sits on the public internet where attackers can hit ports `22` and `23`.
2. **`wazuh-manager`** never exposes its web dashboard or log-collection ports to the public internet.

The two servers talk to each other across a **VPC (Virtual Private Cloud)**—think of it like a private back hallway connecting two rooms inside a building, invisible from the street outside. When *you* want to view the Wazuh dashboard from your laptop, you open an encrypted **SSH tunnel**, which acts like a private VPN pipe straight into the monitoring server.

### 6. Why Redirect Ports with a Firewall?
On Linux, normal unprivileged users are not allowed to open low-numbered network ports like `22` and `23` (only `root` can). Running a honeypot as `root` is bad practice—if a bug existed in the honeypot, you wouldn't want an attacker gaining `root` control.

So instead:
- Cowrie runs safely as a restricted user (`cowrie`) listening on high ports **`2223`** (SSH) and **`2224`** (Telnet).
- The server's firewall (**UFW / iptables NAT**) silently redirects any incoming internet traffic from port **`22` → `2223`** and port **`23` → `2224`**.
- Meanwhile, *real* administrative SSH access for managing the server was moved to port **`2222`** and locked down to SSH keys only (no passwords, no `root` login).

To an attacker scanning from the outside, it looks like normal ports `22` and `23` are open. Behind the scenes, they land in Cowrie's trap while real admin access stays tucked safely away on port `2222`.

---

## How a Single Attack Flows Through the System

```
1. Attacker Bot scans public IP 142.93.112.14 on port 22 or 23
        │
        ▼
2. UFW Firewall forwards traffic internally to Cowrie (2223 / 2224)
        │
        ▼
3. Cowrie fakes a shell, logs attacker commands to cowrie.json
        │
        ▼
4. Wazuh Agent reads cowrie.json and sends logs over the private VPC (10.116.0.0/20)
        │
        ▼
5. Wazuh Manager matches custom rules (100100–100106) and updates the Dashboard
```

---

## What Did We Learn?

Over roughly three days online (**September 13–16, 2026**), the honeypot recorded **101,192 events** across **11,986 connection sessions** from **683 unique IP addresses**.

The biggest takeaway: **almost none of this traffic was a human typing at a keyboard.** Instead, automated botnets scanned the internet continuously, logged in, and blasted identical pre-programmed command sequences within milliseconds—trying router/IoT shell prompts (`enable`, `system`, `shell`, `sh`, `linuxshell`), checking system architecture (`uname`), and profiling CPU/GPU hardware to see if the machine was worth infecting.

---

## Where to Go Next

- Want to see the exact network design and port layout? Read [01-architecture.md](01-architecture.md).
- Want to build this lab yourself step by step? Start with [02-cowrie-setup.md](02-cowrie-setup.md).
- Want to read what the attackers actually did? Jump to [06-findings.md](06-findings.md).
