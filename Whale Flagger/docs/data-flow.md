\# Data Flow

Describes how data moves through Whale Flagger --- from Google Ads API
calls, through transformation and merge logic, to final writes in Google
Sheets.

The system contains two independent branches:

1\. \*\*Performance Metrics Branch\*\* -- analyzes campaign metrics
(1/4/7/15-day windows)

2\. \*\*Paused Audit Branch\*\* -- inspects Change History for pause
events

Both branches operate independently but write to a shared Google Sheet
with separate tabs.

\-\--

\## 1. Overview

Each run begins with a scheduled trigger at 07:00, executes parallel
GAQL queries to Google Ads for active accounts, flattens the resulting
envelopes, merges the data by campaign, applies configurable flag logic,
and writes the outputs to Sheets.

The entire process is read-only to Google Ads and idempotent on the
Sheets side.

\-\--

\## 2. Data Journey

┌────────────────────────────┐

│ Schedule Trigger (07:00) │

└─────────────┬──────────────┘

│

┌─────────────▼──────────────┐

│ Account Discovery (MCC) │

└─────────────┬──────────────┘

│

┌────────────────────┼──────────────────────┐

│ │

┌────────▼─────────┐ ┌──────────▼──────────┐\
│ Metrics Branch │ │ Paused Audit Branch │\
│ (ENABLED) │ │ (PAUSED) │\
└────────┬─────────┘ └──────────┬──────────┘\
│ │\
▼ ▼\
\[GAQL SearchStreams\] \[Change History\]\
│ │\
\[Flatten + Merge 1/4/7/15d\] \[Flatten + Merge 30d\]\
│ │\
\[Issue Builder + Flag Logic\] \[Audit Flattener\]\
│ │\
\[Google Report Tab\] \[PAUSED Tab\]

\-\--

\## 3. Stage-by-Stage Breakdown

\### 3.1 Parser

\- Reads raw \`searchStream\` envelopes from the Google Ads API.

\- Extracts relevant campaign metrics: impressions, clicks, conversions,
costMicros.

\- Normalizes \`costMicros\` to full currency units (\`/ 1e6\`).

\- Filters only \*\*ENABLED\*\* campaigns to ensure reporting
consistency.

\*\*Example (simplified):\*\*

\`\`\`json

// Raw Ads API response snippet

{

\"results\": \[{

\"customer\": { \"id\": \"1234567890\" },

\"campaign\": { \"id\": \"987654321\", \"name\": \"PMAX - Austin\",
\"status\": \"ENABLED\" },

\"metrics\": { \"impressions\": 2000, \"clicks\": 120, \"conversions\":
3, \"cost_micros\": 65000000 }

}\]

}

// Flattened Output

{

\"customerId\": \"1234567890\",

\"campaignId\": \"987654321\",

\"campaignName\": \"PMAX - Austin\",

\"impressions\": 2000,

\"clicks\": 120,

\"conversions\": 3,

\"cost\": 65.00

}

### **3.2 Formatter**

-   Rounds numeric fields to two decimals for readability.

-   Adds derived metrics:

    -   **CPA** = cost / conversions (defaults to 0 if no conversions).

-   Assigns a periodDays label for the time window (1, 4, 7, or 15
    > days).

### **3.3 Joiner**

-   Combines 1-, 4-, 7-, and 15-day windows into a unified
    > campaign-level record.

-   Merge key: **customerId + campaignId\
    > **

-   Deduplication key: **customerId + campaignId + \'\|\' + period\
    > **

-   Produces one consolidated record per campaign before expansion to
    > period rows.

**Example merged structure:**

{

\"customerId\": \"1234567890\",

\"campaignId\": \"987654321\",

\"campaignName\": \"PMAX - Austin\",

\"impr_1\": 400, \"clicks_1\": 40, \"conv_1\": 0, \"cost_1\": 20.00,

\"impr_4\": 1500, \"clicks_4\": 130, \"conv_4\": 2, \"cost_4\": 80.00,

\"impr_7\": 2400, \"clicks_7\": 200, \"conv_7\": 4, \"cost_7\": 140.00,

\"impr_15\": 4000, \"clicks_15\": 370, \"conv_15\": 7, \"cost_15\":
230.00

}

### 

### 

### 

### 

### 

### 

### 

### 

### **3.4 Flagger**

-   Converts merged rows into one row per time window for easier triage.

-   Evaluates configurable conditions (e.g., high CPA, low conversions,
    > no conversions).

-   Populates an issue text column summarizing triggered rules.

*Output example:*

  -----------------------------------------------------------------------------------------
  **customerId**   **campaignName**   **period**   **cost**   **conversions**   **issue**
  ---------------- ------------------ ------------ ---------- ----------------- -----------
  1234567890       PMAX - Austin      7 Days       \$140.00   4                 

  1234567890       PMAX - Austin      1 Day        \$20.00    0                 No conv
                                                                                (1d)
  -----------------------------------------------------------------------------------------

### **3.5 Writer**

-   Clears and repopulates the **Google Report** tab each run.

-   Automatically maps all fields (customerId, campaignName, period,
    > impressions, clicks, conversions, cost, costPerConversion, issue).

-   Writes append/update operations atomically using Google Sheets API
    > v4 via n8n.

## **4. Paused Audit Data Path**

The parallel branch inspects Change History to determine who paused a
campaign and when.

**Flow Summary:**

1.  GAQL change_event query filters to change_resource_type =
    > \'CAMPAIGN\'.

2.  Detects ENABLED → PAUSED transitions.

3.  Extracts: change_date_time, user_email, client_type.

4.  Flags if paused within 30 days (paused_within_30d), else
    > paused_over_30d_or_unknown.

5.  Writes rows to the **PAUSED** tab.

**Output Example:**

![](media/image3.png){width="6.0in" height="1.09375in"}

### **3.5 Writer**

-   Clears and repopulates the **Google Report** tab each run.

-   Automatically maps all fields (customerId, campaignName, period,
    > impressions, clicks, conversions, cost, costPerConversion, issue).

-   Writes append/update operations atomically using Google Sheets API
    > v4 via n8n.

## **4. Paused Audit Data Path**

The parallel branch inspects Change History to determine who paused a
campaign and when.

**Flow Summary:**

1.  GAQL change_event query filters to change_resource_type =
    > \'CAMPAIGN\'.

2.  Detects ENABLED → PAUSED transitions.

3.  Extracts: change_date_time, user_email, client_type.

4.  Flags if paused within 30 days (paused_within_30d), else
    > paused_over_30d_or_unknown.

5.  Writes rows to the **PAUSED** tab.

**Output Example:**

![](media/image2.png){width="6.5in" height="0.6388888888888888in"}

## **5. Multi-Window Alignment**

Each metrics window shares the same date reference (yesterday as end
date) and calculates the start dynamically:

-   1 day → yesterday to yesterday

-   4 days → last 4 days to yesterday

-   7 days → last 7 days to yesterday

-   15 days → last 15 days to yesterday

This ensures all windows align to the same daily cutoff, allowing
consistent CPA comparisons over time.

## **6. Cross-Branch Integration**

Both branches output to a **single spreadsheet** with independent tabs:

![](media/image1.png){width="4.96875in" height="0.7395833333333334in"}

Each run refreshes both tabs sequentially; neither depends on the
other's completion.

## **7. Data Hygiene & Defaults**

-   **Numeric normalization:** any null or non-numeric metric defaults
    > to 0.

-   **Campaign filters:** excludes REMOVED or deleted names to prevent
    > legacy data pollution.

-   **Formatting:** monetary values formatted as \"\$0.00\" strings for
    > readability.

-   **Missing campaigns:** if no metrics are returned for a window, the
    > system skips gracefully and merges zeros.

## **8. Idempotence & Re-Run Behavior**

Whale Flagger overwrites each tab per run instead of appending
indefinitely.\
This ensures:

-   No duplicate rows between runs

-   Deterministic data state for daily audits

-   Consistent flag outputs (same campaign won't appear twice per day)

If the workflow re-executes within the same day, output simply replaces
prior data.
