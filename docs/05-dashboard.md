# Building the Wazuh Honeypot Dashboard

Once custom rules (`100100`–`100106`) are firing into `alerts.json` and `archives.json` is flowing into OpenSearch, the final step is turning raw JSON into a 4-panel **Cowrie Honeypot Dashboard** inside Wazuh Dashboards.

---

## Step 1: Verify Index Patterns & Refresh Custom Fields

The dashboard visualizations rely on `wazuh-alerts-*` (for rule-triggered alerts like `rule.id: 100104` and `rule.description`), while **Discover** uses `wazuh-archives-*` when inspecting raw unalerted Cowrie events (`cowrie.client.kex`, `cowrie.session.params`, etc.).

> [!IMPORTANT]
> **The Field Refresh Gotcha:** After custom Cowrie fields (`data.src_ip`, `data.protocol`, `data.input`, `data.session`, `data.sensor`) begin indexing, OpenSearch Dashboards may not show them in the Visualize dropdowns immediately.
>
> **Fix:** Open **Menu → Stack Management (Dashboards Management) → Index Patterns**, select `wazuh-alerts-*` (and `wazuh-archives-*`), and click the **Refresh field list** icon (top right).

![Wazuh Index Management sidebar navigation](../screenshots/dashboard/02-wazuh-index-management-sidebar.png)

---

## Step 2: Create the 4 Visualizations

All four panels share the same base filter so non-honeypot OS logs from `wazuh-manager` are excluded:

```text
data.sensor: cowrie-sensor
```

### Panel 1 — `Cowrie - Top Attacker IPs` (Data Table)

Shows which external IP addresses generated the most honeypot alerts.

- **Visualization type:** Data Table (index: `wazuh-alerts-*`)
- **Filter:** `data.sensor is cowrie-sensor`
- **Metric:** `Count`
- **Bucket (Split rows):** `Terms` on field `data.src_ip` (Order by: `Count`, Descending)
- **Optional extra column:** `Top Hit` on `@timestamp` (Aggregate: `Concatenate`, Size: `1`) for `Last @timestamp`

![Building the Top Attacker IPs table visualization](../screenshots/dashboard/04-visualize-top-attacker-ips-setup.png)

### Panel 2 — `Cowrie - Protocol Split` (Pie Chart)

Shows the ratio of SSH vs. Telnet traffic hitting the honeypot.

- **Visualization type:** Pie (index: `wazuh-alerts-*`)
- **Filter:** `data.sensor is cowrie-sensor`
- **Slice size:** `Count`
- **Bucket (Split slices):** `Terms` on field `data.protocol`
- **Options tab:** Toggle **Donut** off (or keep on if preferred) and enable **Show labels** so percentages appear directly on the chart.

![Configuring Protocol Split pie chart options](../screenshots/dashboard/07-visualize-protocol-split-pie-options.png)

### Panel 3 — `Cowrie - Event Type Breakdown` (Data Table)

Summarizes which custom Cowrie rules (`100100`–`100106`) fired most frequently.

- **Visualization type:** Data Table (index: `wazuh-alerts-*`)
- **Filter:** `data.sensor is cowrie-sensor`
- **Metrics:** `Count`, plus `Top Hit` on `@timestamp` (`Last @timestamp`)
- **Bucket (Split rows):** `Terms` on field `rule.description`

![Saved Event Type Breakdown visualization](../screenshots/dashboard/05-visualize-event-type-breakdown-saved.png)

### Panel 4 — `Cowrie - Attacker Commands` (Data Table)

Captures the exact shell commands typed or pasted by attackers, paired with the source IP, Cowrie session ID, and timestamp.

- **Visualization type:** Data Table (index: `wazuh-alerts-*`)
- **Filters:**
  - `data.sensor is cowrie-sensor`
  - `rule.id is 100104` *(only command-input events)*
- **Metrics:** `Count`, plus `Top Hit` on `@timestamp` (Size: `1`) for `Last @timestamp`
- **Buckets (Split rows, in order):**
  1. `Terms` on `data.input`
  2. `Terms` on `data.src_ip`
  3. `Terms` on `data.session` *(added later to group multi-command botnet sessions cleanly)*

![Configuring the Attacker Commands visualization with rule.id 100104](../screenshots/dashboard/12-visualize-attacker-commands-table-setup.png)

---

## Step 3: Assemble & Save the Dashboard

1. Open **Dashboards → Create new dashboard**.
2. Click **Add** and insert all four saved visualizations (`Top Attacker IPs`, `Protocol Split`, `Event Type Breakdown`, `Attacker Commands`).
3. Resize and arrange them into a 2×2 grid.
4. Click **Save** as `Cowrie Honeypot Dashboard` — **leave "Store time with dashboard" unchecked** so you can freely switch between `Last 24 hours`, `Last 5 days`, or `Last 7 days` whenever you open it.

![Full 4-panel Cowrie Honeypot Dashboard on September 14](../screenshots/dashboard/13-dashboard-four-panels-sep14.png)

---

## Watching the Traffic Shift Over Time

One of the coolest parts of building the dashboard early on September 14 was watching the **Protocol Split** flip live as different internet scanners discovered the Droplet:

- **Sept 14, 18:43–18:52:** Early IoT Telnet botnets dominated (`83.33%–87.5%` Telnet vs. `12.5%–16.67%` SSH).
- **Sept 14, 19:13:** High-volume SSH scanners arrived and flipped the split to `63.95%` SSH / `36.05%` Telnet.
- **Sept 16, 14:35 (Last 5 days):** Over 37,264 indexed Cowrie events, `ssh` accounted for `66.58%` and `telnet` `33.42%`, led by `132.148.73.100` (`15,899`) and a coordinated `109.160.32.*` cluster (`~11,480` each).

![Full Cowrie Honeypot Dashboard on September 16 showing Last 5 days view](../screenshots/dashboard/18-dashboard-full-sep16-last-5d.png)

---

## Exporting Data to CSV

To analyze commands and IP counts offline (or store snapshots in [data/exports/](../data/exports/)), click the **Inspect** icon (`⋮ → Inspect`) on any panel, switch to **View: Data**, and click **Download CSV**. That workflow produced:
- [data/exports/top-attacker-ips.csv](../data/exports/top-attacker-ips.csv)
- [data/exports/event-type-breakdown.csv](../data/exports/event-type-breakdown.csv)
- [data/exports/attacker-commands.csv](../data/exports/attacker-commands.csv)

![Inspecting and exporting Attacker Commands panel data to CSV](../screenshots/dashboard/20-panel-attacker-commands-inspect-data.png)

---

## What Just Happened?

You turned tens of thousands of raw JSON log lines into a live security monitoring dashboard—and exported structured CSV datasets ready for threat analysis.

Next step: [06-findings.md](06-findings.md) — deep dive into what the attackers actually ran.
