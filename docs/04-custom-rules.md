# Custom Wazuh Rules & Debugging (`100100`–`100106`)

Out of the box, Wazuh does not ship with detection rules for Cowrie JSON logs. Events arrive in `archives.json`, but without custom rules they will never generate alerts in `alerts.json` or trigger severity-based visualizations.

This document covers the custom ruleset added to `/var/ossec/etc/rules/local_rules.xml` and walks through the real-world debugging session that uncovered a subtle JSON field-path bug.

---

## How Wazuh Evaluates Logs (Plain English)

Wazuh processes incoming logs in two stages inside `wazuh-analysisd`:
1. **Decoding (Phase 2):** A decoder parses the raw log line into structured key/value fields (for Cowrie, Wazuh's built-in `json` decoder parses each JSON line automatically).
2. **Rule Matching (Phase 3):** Rules inspect those decoded fields. If a parent rule matches, Wazuh evaluates child rules chained with `<if_sid>` and assigns an alert level (`0`–`15`). Only events matching a rule with level `>= 3` (the default `log_alert_level`) are written to `alerts.json`.

---

## Custom Rule Design (`100100`–`100106`)

Rule `100100` acts as the **parent rule** identifying any event from `cowrie-sensor`. Child rules `100101`–`100106` classify specific attacker actions with escalating severity:

| Rule ID | Level | Parent (`if_sid`) | Field Match (`eventid`) | Why This Severity? |
|---|---|---|---|---|
| `100100` | **3** | *(none — base)* | `sensor = cowrie-sensor` | Baseline catch-all for any Cowrie JSON event |
| `100101` | **5** | `100100` | `cowrie.session.connect` | New inbound connection (noisy internet scans) |
| `100102` | **10** | `100100` | `cowrie.login.success` | Attacker entered the decoy shell — high interest |
| `100103` | **5** | `100100` | `cowrie.login.failed` | Failed brute-force login attempt |
| `100104` | **12** | `100100` | `cowrie.command.input` | **Highest severity** — attacker executed a shell command |
| `100105` | **7** | `100100` | `cowrie.session.file_download` | Attacker attempted to fetch a remote payload (`wget`/`curl`) |
| `100106` | **3** | `100100` | `cowrie.session.closed` | Session disconnected (informational) |

---

## Annotated `local_rules.xml`

Place the Cowrie ruleset inside `/var/ossec/etc/rules/local_rules.xml` on `wazuh-manager` (reference: [configs/local_rules.xml](../configs/local_rules.xml)):

```xml
<group name="local,syslog,sshd,">

  <!-- Base parent rule: matches any JSON event tagged with sensor="cowrie-sensor" -->
  <rule id="100100" level="3">
    <decoded_as>json</decoded_as>
    <field name="sensor">cowrie-sensor</field>
    <description>Cowrie honeypot event</description>
  </rule>

  <!-- Child rules classifying specific Cowrie event types -->
  <rule id="100101" level="5">
    <if_sid>100100</if_sid>
    <field name="eventid">cowrie.session.connect</field>
    <description>Cowrie: New connection from $(src_ip)</description>
  </rule>

  <rule id="100102" level="10">
    <if_sid>100100</if_sid>
    <field name="eventid">cowrie.login.success</field>
    <description>Cowrie: Successful honeypot login from $(src_ip)</description>
  </rule>

  <rule id="100103" level="5">
    <if_sid>100100</if_sid>
    <field name="eventid">cowrie.login.failed</field>
    <description>Cowrie: Failed login attempt from $(src_ip)</description>
  </rule>

  <rule id="100104" level="12">
    <if_sid>100100</if_sid>
    <field name="eventid">cowrie.command.input</field>
    <description>Cowrie: Command executed by attacker: $(input)</description>
  </rule>

  <rule id="100105" level="7">
    <if_sid>100100</if_sid>
    <field name="eventid">cowrie.session.file_download</field>
    <description>Cowrie: File download attempt from $(src_ip)</description>
  </rule>

  <rule id="100106" level="3">
    <if_sid>100100</if_sid>
    <field name="eventid">cowrie.session.closed</field>
    <description>Cowrie: Session closed for $(src_ip)</description>
  </rule>

</group>
```

> **Note:** [configs/local_rules.xml](../configs/local_rules.xml) also contains Wazuh's default boilerplate example rule (`100001` for IP `1.1.1.1`) above rule `100100`. You can safely remove `100001` in your own setup or leave it as-is.

---

## Case Study: Debugging the `data.` Prefix Bug

When these rules were first written, they passed `wazuh-analysisd -t` with zero errors—yet **not a single Cowrie alert appeared in `alerts.json`** even after restarting `wazuh-manager`.

![Initial local_rules.xml draft in Vim using data. prefix](../screenshots/setup/18-wazuh-custom-cowrie-local-rules.png)

### Step 1: Systematically Ruling Out 5 Obvious Causes

1. **Stale rules from a missed restart?** Checked `ls -la --time-style=full-iso /var/ossec/etc/rules/local_rules.xml` vs. the `"Started"` timestamp in `/var/ossec/logs/ossec.log`. The edit (`00:50:09`) clearly happened before the restart (`00:50:36`). **Ruled out.**
2. **XML syntax error rejecting the rule file?** Ran `sudo /var/ossec/bin/wazuh-analysisd -t` and checked `ossec.log` for rule-load errors. Clean pass. **Ruled out.**
3. **Rule file not included in `ossec.conf`?** Checked `grep -n "rules" /var/ossec/etc/ossec.conf`. `<rule_dir>etc/rules</rule_dir>` was present and active. **Ruled out.**
4. **Alerts pipeline broken overall?** Checked `sudo tail -n 20 /var/ossec/logs/alerts/alerts.json`. Manager's own PAM/sudo alerts (`5501`, `5502`, `5402`) were firing normally. **Ruled out.**
5. **Agent not forwarding Cowrie logs?** Checked `sudo grep -c '"sensor":"cowrie' /var/ossec/logs/archives/archives.json` → **15,988** Cowrie events were already in the archive. **Ruled out.**

### Step 2: Finding the Root Cause with `wazuh-logtest`

We pulled a real live Cowrie event from `archives.json` and pasted it directly into `wazuh-logtest`:

```bash
sudo grep '"sensor":"cowrie' /var/ossec/logs/archives/archives.json | tail -n 1
sudo /var/ossec/bin/wazuh-logtest
```

Input event:

```json
{"session":"d89b7e48c235","protocol":"telnet","src_ip":"198.46.134.48","src_port":59428,"dst_ip":"142.93.112.14","dst_port":2224,"eventid":"cowrie.session.connect","sensor":"cowrie-sensor","uuid":"23fa9f9c-afb8-11f1-b322-4667efc95ef2","timestamp":"2026-09-14T16:19:59.222531Z","message":"New connection: 198.46.134.48:59428 (142.93.112.14:2224) [session: d89b7e48c235]"}
```

**Phase 2 decoding output** revealed the mismatch immediately:

```text
**Phase 2: Completed decoding.
  name: 'json'
  dst_ip: '142.93.112.14'
  eventid: 'cowrie.session.connect'
  sensor: 'cowrie-sensor'
```

And there was **no Phase 3 output at all**!

**Why?** In OpenSearch/Wazuh Dashboards (`Discover`), Wazuh stores decoded JSON fields nested under `data.*` (e.g., `data.eventid`, `data.sensor`, `data.src_ip`). Seeing `data.eventid` in the UI, the first draft of `local_rules.xml` used `<field name="data.sensor">` and `<field name="data.eventid">`. However, inside `wazuh-analysisd` **during rule evaluation**, the JSON decoder exposes fields **flat** (`sensor`, `eventid`, `src_ip`, `input`)—the `data.` wrapper is only added *afterward* when Wazuh serializes alerts/archives to JSON!

Because parent rule `100100` looked for `data.sensor`, it never matched, so none of its `<if_sid>100100</if_sid>` children were ever evaluated.

### Step 3: Applying and Confirming the Fix

Remove the `data.` prefix in `local_rules.xml`, validate configuration, and restart:

```bash
sudo sed -i 's/data\.sensor/sensor/g; s/data\.eventid/eventid/g; s/data\.src_ip/src_ip/g; s/data\.input/input/g' \
  /var/ossec/etc/rules/local_rules.xml

sudo /var/ossec/bin/wazuh-analysisd -t
sudo systemctl restart wazuh-manager
```

Re-testing the exact same event in `wazuh-logtest` now produced Phase 3 output:

```text
**Phase 3: Completed filtering (rules).
  id: '100101'
  level: '5'
  description: 'Cowrie: New connection from 198.46.134.48'
  groups: ['local', 'syslog', 'sshd']
  firedtimes: '1'
  **Alert to be generated.
```

Finally, watching `alerts.json` live confirmed rules `100100`–`100106` firing immediately on real attacker traffic:

```bash
sudo tail -f /var/ossec/logs/alerts/alerts.json | grep -E '"id":"1001(0[0-9]|1[0-9])"'
```

![wazuh-logtest Phase 2/3 validation and live alerts.json tail](../screenshots/attacks/04-cowrie-telnet-attack-alerts-tail.png)

Filtering Discover for `rule.id >= 100100 and rule.id <= 100106` confirmed the alerts appeared cleanly inside the Wazuh UI:

![Wazuh Discover filtered to custom Cowrie rule IDs 100100-100106](../screenshots/attacks/05-wazuh-discover-cowrie-rules-filtered.png)

> [!TIP]
> **Key Takeaway:** `wazuh-analysisd -t` only validates XML syntax and rule wiring—it does **not** check whether your `<field name="...">` paths match the actual decoded fields. Always paste a real raw log into `wazuh-logtest` and compare Phase 2's field names against your rules.

---

## What Just Happened?

Wazuh now classifies every Cowrie event in real time into meaningful security alerts—separating routine port scans (`level 3–5`) from successful decoy logins (`level 10`) and actual attacker shell commands (`level 12`).

Next step: [05-dashboard.md](05-dashboard.md) — turn those alerts and fields into a 4-panel Wazuh Dashboard.
