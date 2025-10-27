\# Architecture

Monitors Google Ads campaigns across an MCC on a daily schedule,
aggregates performance for 1/4/7/15-day windows, flags issues (high CPA,
low/no conversions, spend patterns), and writes results to Google
Sheets.

In parallel, audits recent pause events (who/when/via) and logs them for
review.

The workflow is fully read-only to Google Ads; it only writes to Sheets.

\-\--

\## 1. Purpose & Scope

\- \*\*Scope:\*\* MCC-wide daily monitoring (\~200 accounts) with
centralized logging to Google Sheets.

\- \*\*Out of scope:\*\* Enforcement actions (no auto-pausing or bid
changes).

\- \*\*Data sources/sinks:\*\* Google Ads API (read-only) and Google
Sheets (write).

\-\--

\## 2. High-Level Flow

\[Schedule 07:00\]

\|

v

\[Account Discovery\] \--\> \[Campaign Selection\] \--\> \[Time Vars\]

\| \| \|

\| v \|

\| \[GAQL Metrics 1/4/7/15d\] \<\-\-\--+

\| \|

\| \[Flatten + Merge\]

\| \|

\| \[Issue Builder\]

\| \|

\| \[Google Report tab\]

\|

+\--\> \[Paused Audit (30d)\] -\> \[Flatten + Merge\] -\> \[PAUSED tab\]

\_No overlapping text is used; diagrams are plain text for
readability.\_

\-\--

\## 3. Node Groups & Responsibilities

\### Scheduler

Triggers the workflow daily at 07:00.

\*\*Node:\*\* \`Schedule Trigger\`

\### Account Discovery

GAQL call to enumerate non-manager, enabled customers under the MCC →
list of account IDs.

\*\*Nodes:\*\* \`All Accounts\` → \`List Customer IDs\`

\### Campaign Selection (+ LP Keys Cross-Reference)

Pulls campaigns (ENABLED/PAUSED). Optionally cross-references "LP KEYS"
from a sheet to match relevant campaigns.

\*\*Nodes:\*\* \`Lp Keys\` → \`All Accounts\` → \`All Campaigns\` →
\`All Campaigns of LP Keys\`

\### Time Context

Computes \`yesterday\`, \`last 4/7/15 days\` boundaries for GAQL
queries.

\*\*Node:\*\* \`Time Variables\`

\### Metrics Collection (1/4/7/15-Day Windows)

GAQL \`searchStream\` for each window; returns customer/campaign +
metrics.

\*\*Nodes:\*\* \`Yesterday\`, \`Last 4 Days\`, \`Last 7 Days\`, \`Last
15 Days\`

\### Flatteners & Field Sets

Normalize per-window rows, compute totals/CPA, and map fields for
merging.

\*\*Nodes:\*\* \`Flatten 1d Metrics\`, \`Flatten 4d Metrics\`, \`Flatten
7d Metrics\`, \`Flatten 15d Metrics\`,

and corresponding \`1d/4d/7d/15d Fields\`

\### Period Merge

Join all windows into a single per-campaign record with fields like

\`impr_1/4/7/15\`, \`clicks\_\*\`, \`conv\_\*\`, \`cost\_\*\`,
\`cpa\_\*\`.

\*\*Nodes:\*\* \`Merge (1d→15d)\` → \`Combine All Periods\`

\### Issue Builder & Finalize

Expand merged campaigns into per-period rows and compute \`issue\` text
via configurable rules.

\*\*Nodes:\*\* \`Build Issues & Flags\` → \`Finalize Google Report
Rows\`

\### Sheets (Report)

Clears and writes consolidated rows to the report tab.

\*\*Nodes:\*\* \`Clear sheet\` → \`Append or update row in sheet\`

\*\*Target tab:\*\* \`Google Report\`

\### Paused Audit (Parallel Branch)

Pulls Change History for the last 30 days, extracts ENABLED→PAUSED
events,

flattens user email and client type, merges, and writes to sheet.

\*\*Nodes:\*\*

\`Flatten Paused Audit (Date)\` → \`Paused Date\` / \`Paused Email\` →

\`Paused Date Flattener\` / \`Paused Email Flattener\` →

\`Merge Paused Campaigns\` → \`Clear Paused sheet\` → \`Append row in
sheet\`

\*\*Target tab:\*\* \`PAUSED\`

\-\--

\## 4. Data Contracts

\### 4.1 Inputs (Normalized Internal Shape)

\| Field \| Type \| Notes \|

\|\-\-\-\-\-\--\|\-\-\-\-\--\|\-\-\-\-\-\--\|

\| \`accountId\` / \`customerId\` \| string \| From Account Discovery /
GAQL results \|

\| \`campaignId\` \| string \| Campaign identifier \|

\| \`campaignName\` \| string \| Used for filtering & reporting \|

\| \`period\` \| number \| One of 1, 4, 7, or 15 \|

\| \`impressions\`, \`clicks\`, \`conversions\` \| number \| Window
totals \|

\| \`costMicros\` / \`cost\` \| number \| Micros normalized to units \|

\| \`cpa\` \| number \| Derived as \`cost / conversions\` (0 if none) \|

\### 4.2 Merged Campaign Record

\| Field \| Type \| Example \|

\|\-\-\-\-\-\--\|\-\-\-\-\--\|\-\-\-\-\-\-\-\--\|

\| \`customerId\`, \`campaignId\`, \`campaignName\` \| string \| e.g.
1234567890 / 987654321 / "PMAX -- City A" \|

\| \`impr_1/4/7/15\`, \`clicks\_\*\`, \`conv\_\*\`, \`cost\_\*\`,
\`cpa\_\*\` \| number \| Aggregated per window \|

\### 4.3 Report Rows (Per Period)

\| Field \| Type \| Notes \|

\|\-\-\-\-\-\--\|\-\-\-\-\--\|\-\-\-\-\-\--\|

\| \`customerId\`, \`campaignId\`, \`campaignName\` \| string \| \|

\| \`period\` \| string \| "1 Day" / "4 Days" / "7 Days" / "15 Days" \|

\| \`impressions\`, \`clicks\`, \`conversions\` \| number \| \|

\| \`cost\`, \`costPerConversion\` \| string \| Formatted "\$0.00" \|

\| \`issue\` \| string \| e.g. "High CPA; No conv (1d)" \|

\### 4.4 Paused Audit Rows

\| Field \| Type \| Notes \|

\|\-\-\-\-\-\--\|\-\-\-\-\--\|\-\-\-\-\-\--\|

\| \`customerId\`, \`campaignId\` \| string \| \|

\| \`lastPausedDate\` \| string \| ISO date-time from Change History \|

\| \`pausedByEmail\` \| string or null \| Actor email if available \|

\| \`pausedVia\` \| string or null \| Client type (UI, API, etc.) \|

\| \`status\` \| string \| "paused_within_30d" or
"paused_over_30d_or_unknown" \|

\*\*Filters Applied:\*\*

\- Metrics branch uses \*\*ENABLED\*\* campaigns.

\- Paused branch includes \*\*PAUSED\*\*, skips \*\*REMOVED\*\* and
"deleted" names.

\-\--

\## 5. Flagging Logic (Configurable Summary)

Rules implemented in Code nodes; summarized below:

\- \*\*High CPA\*\* when conversions \> 0 and CPA exceeds threshold.

\- \*\*Low or no conversions\*\* under various spend and impression
conditions across all time windows.

\- \*\*1-day no-conversion check\*\* for early detection of wasted
spend.

Thresholds are \*\*configurable\*\*; no fixed numbers documented here.

\-\--

\## 6. Performance & Scaling

\- Designed for \*\*\~200 accounts\*\* checked daily under one MCC.

\- Uses \`searchStream\` for batch efficiency; windows run in parallel.

\- Period merge produces one record per campaign → per-period expansion
for analysts.

\- \*\*Sheets throughput:\*\* writes are batched; if scaling beyond
\~500 accounts, split sheets or migrate to BigQuery.

\-\--

\## 7. Configuration & Secrets

Use environment variables and OAuth credentials---no hard-coded values.

\| Variable \| Description \|

\|\-\-\-\-\-\-\-\-\-\--\|\-\-\-\-\-\-\-\-\-\-\-\--\|

\| \`N8N_GOOGLE_ADS_DEVELOPER_TOKEN\` \| Developer token for Ads API \|

\| \`N8N_GOOGLE_ADS_LOGIN_CUSTOMER_ID\` \| Manager (MCC) ID \|

\| \`N8N_GOOGLE_SHEETS_DOC_ID\` \| Target Sheet ID \|

\*\*Security Principles:\*\*

\- Least-privilege OAuth scopes

\- Separate credentials per integration

\- Public workflow export uses placeholders only

\-\--

\## 8. Failure Modes & Resilience

\- \*\*API errors:\*\* Logged and skipped; other branches continue.

\- \*\*Writes:\*\* Idempotent; tabs cleared and rewritten each run.

\- \*\*Missing fields:\*\* Defaults applied (0 or null) to maintain
schema consistency.

\- \*\*Paused checks:\*\* Writes a neutral "unknown" status if no events
found.

\-\--

\## 9. Node Map Summary

Schedule Trigger

├─ Lp Keys

│ └─ All Accounts

│ └─ List Customer IDs

│ └─ All Campaigns

│ └─ All Campaigns of LP Keys

│ └─ Time Variables

│ ├─ Yesterday → Flatten 1d Metrics → 1d Fields

│ ├─ Last 4 Days → Flatten 4d Metrics → 4d Fields

│ ├─ Last 7 Days → Flatten 7d Metrics → 7d Fields

│ └─ Last 15 Days → Flatten 15d Metrics → 15d Fields

│ └─ Merge (1d→15d)

│ └─ Combine All Periods

│ └─ Build Issues & Flags

│ └─ Finalize Google Report Rows

│ └─ Clear sheet

│ └─ Append or update row in sheet

│

└─ Flatten Paused Audit (Date)

├─ Paused Date / Paused Email

│ ├─ Paused Date Flattener / Paused Email Flattener

│ └─ Merge Paused Campaigns

│ └─ Clear Paused sheet

│ └─ Append row in sheet
