\# Whale Flagger

n8n workflow that flags high-CPA and low-conversion Google Ads campaigns
and logs results to Google Sheets

\-\--

\## Overview

\*\*Whale Flagger\*\* is an automated n8n workflow that monitors Google
Ads campaigns across a manager account (MCC).

It detects high-CPA or low-conversion performance trends across 1-, 4-,
7-, and 15-day windows and logs flagged campaigns to Google Sheets.

The system also audits recently paused campaigns to show \*who paused
them, when, and via which platform.\*

This project was modified to be a \*\*portfolio demo\*\* to illustrate
scalable ad-monitoring automation built with n8n and the Google Ads API.

\-\--

\## Key Features

\- \*\*Automated campaign health checks\*\* --- runs daily to detect
high CPA, no-conversion, or low-conversion campaigns

\- \*\*Multi-window analysis\*\* --- aggregates Google Ads metrics over
1, 4, 7, and 15 days for trend detection

\- \*\*Pause audits\*\* --- logs who paused a campaign, the method
(e.g., UI, API), and the timestamp

\- \*\*Sheets integration\*\* --- outputs structured logs to Google
Sheets for review and filtering

\- \*\*Safe operation\*\* --- read-only calls to the Google Ads API;
never alters campaign status

\- \*\*Configurable rules\*\* --- thresholds (CPA, spend, conversion
count) can be easily adjusted in the Code nodes

\-\--

\## Architecture Summary

Whale Flagger runs as a scheduled n8n workflow and performs four main
tasks:

1\. \*\*Account discovery\*\* -- Lists all active sub-accounts in the
MCC.

2\. \*\*Campaign mapping\*\* -- Pulls all active and paused campaigns
for each account.

3\. \*\*Metric collection\*\* -- Queries the Google Ads API for 1-, 4-,
7-, and 15-day metrics, then merges them by campaign.

4\. \*\*Issue detection\*\* -- Applies logic for CPA, spend, and
conversion thresholds.

5\. \*\*Logging\*\* -- Writes results to Google Sheets for reporting and
to a separate tab for pause events.

\-\--

\## Output Sheets

\| Sheet Name \| Purpose \|

\|\-\-\-\-\-\-\-\-\-\-\-\--\|\-\-\-\-\-\-\-\-\--\|

\| \*\*Google Report\*\* \| Consolidated performance and flag details
per campaign. \|

\| \*\*PAUSED\*\* \| List of campaigns paused in the last 30 days,
including user email and platform. \|

All columns are auto-mapped from the workflow.

Each flagged row includes metrics such as impressions, clicks,
conversions, cost, and \`issue\` text.

\-\--

\## Visuals

\### Workflow Overview

!\[Workflow Overview\](./assets/workflow-overview.png)

\### Google Report (mock)

!\[Mock Google Report\](./assets/mock-google-report.png)

\### Paused Campaigns Log (mock)

!\[Mock Paused Log\](./assets/mock-paused-log.png)

\-\--

\## Business Impact

In production, \*\*Whale Flagger\*\* monitors roughly \*\*200 Google Ads
accounts\*\* daily.

By automating campaign health checks and pause audits, it replaces what
was previously a manual, repetitive task.

\### Quantitative Results

\| Metric \| Estimate \|

\|\-\-\-\-\-\-\--\|\-\-\-\-\-\-\-\-\-\--\|

\| \*\*Accounts Monitored\*\* \| \~200 \|

\| \*\*Manual Check Time (Before)\*\* \| 5--10 minutes per account per
day \|

\| \*\*Automated Review Time (After)\*\* \| 30--60 minutes total per day
\|

\| \*\*Time Saved\*\* \| \~22 hours per day (≈490 hours per month) \|

\| \*\*Estimated Cost Savings\*\* \| \$20K--\$40K per month (based on
\$40--\$80/hr analyst cost) \|

\### Operational Benefits

\- \*\*Full daily coverage\*\* across all client accounts instead of
sampling

\- \*\*Same-day visibility\*\* into high-CPA or low-conversion trends

\- \*\*Automated pause tracking\*\* eliminates guesswork around campaign
status changes

\- \*\*Centralized reporting\*\* enables faster triage and
accountability

\- \*\*Scalable\*\* --- one workflow replaces several hours of manual
monitoring work per day

\-\--

\*Estimates based on average manual check times and typical analyst
rates.

Actual results vary by account mix and rule configuration.\*

\-\--

\## Setup Guide

\### Requirements

\- n8n v1.113 or newer

\- Google Ads API access (OAuth2)

\- Google Sheets API credentials

\- Optional: Slack webhook for alerting (future integration)

\### Configuration

Add these environment variables in n8n:

\`\`\`bash

N8N_GOOGLE_ADS_DEVELOPER_TOKEN=your_token

N8N_GOOGLE_ADS_LOGIN_CUSTOMER_ID=your_mcc_id

N8N_GOOGLE_SHEETS_DOC_ID=your_sheet_id

### **Sheet Setup**

Create a Google Sheet with:

-   Tab 1: Google Report

-   Tab 2: PAUSED

Ensure column headers exist before first run.

### **Import**

1.  Open **n8n → Import Workflow**.

2.  Select the scrubbed JSON export.

3.  Add credentials for Google Ads OAuth2 API and Google Sheets OAuth2
    > API.

4.  Schedule the trigger (default 07:00 daily).

## **Configuration Summary**

  -----------------------------------------------------------------------
  **Parameter**           **Description**
  ----------------------- -----------------------------------------------
  **CPA threshold**       Default 50 USD (configurable)

  **Spend rules**         Evaluates cost & conversions over 1/4/7/15 days

  **Paused audit window** 30 days

  **Ignored statuses**    Deleted or removed campaigns
  -----------------------------------------------------------------------

## **Version & Metadata**

  -----------------------------------------------------------------------
  **Field**                  **Value**
  -------------------------- --------------------------------------------
  **Version**                1.0.0

  **Last Updated**           2025-10-04

  **Compatible With**        n8n 1.113+, Google Sheets API

  **Author**                 Davis Kalil

  **License**                MIT
  -----------------------------------------------------------------------

## **Notes**

-   This workflow uses only **read-only** Google Ads queries and safe
    > sheet writes.

-   Replace all placeholder IDs and tokens with your own environment
    > variables.

-   Visual assets above are **mock examples**; no client data is
    > included.
