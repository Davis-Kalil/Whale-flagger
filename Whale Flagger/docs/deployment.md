\# Deployment

This guide explains how to deploy and configure Whale Flagger using
\*\*n8n Cloud\*\* and \*\*Google Sheets\*\*.

It covers credential setup, environment configuration, and best
practices for running the workflow reliably at scale.

\-\--

\## 1. Purpose

Whale Flagger is designed to run daily and automatically analyze
campaign performance across all Google Ads accounts under a manager
(MCC).

This document describes how to install the workflow, connect required
credentials, and prepare the target Google Sheet for output.

\-\--

\## 2. Prerequisites

\### Required Tools

\| Component \| Version / Access \| Purpose \|

\|\-\-\-\-\-\-\-\-\-\-\--\|\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\--\|\-\-\-\-\-\-\-\-\--\|

\| \*\*n8n Cloud\*\* \| v1.113 or newer \| Workflow automation
environment \|

\| \*\*Google Ads API\*\* \| OAuth2 credentials \| Read campaign and
change-event data \|

\| \*\*Google Sheets API\*\* \| OAuth2 credentials \| Write data and
logs to Sheets \|

\| \*\*Google Ads MCC\*\* \| Active access with read permissions \|
Source of all sub-account campaigns \|

\### Data Access

\- Read-only access is sufficient for Ads API queries.

\- The workflow requires the MCC-level \`login-customer-id\` to
aggregate all sub-account data.

\-\--

\## 3. Environment Variables

The workflow expects these values to be defined as \*\*n8n environment
variables\*\* or within the node credential configuration.

This allows the JSON workflow export to remain secure and portable.

\| Variable \| Description \|

\|\-\-\-\-\-\-\-\-\-\--\|\-\-\-\-\-\-\-\-\-\-\-\--\|

\| \`N8N_GOOGLE_ADS_DEVELOPER_TOKEN\` \| Google Ads developer token \|

\| \`N8N_GOOGLE_ADS_LOGIN_CUSTOMER_ID\` \| Manager (MCC) ID used for
queries \|

\| \`N8N_GOOGLE_SHEETS_DOC_ID\` \| Target Google Sheet document ID \|

\> These variables should be added under \*\*n8n Cloud → Settings →
Environment Variables\*\* before importing the workflow.

\-\--

\## 4. Installation Steps

1\. \*\*Log in to n8n Cloud\*\*.

2\. Navigate to \*\*Workflows → Import from File\*\*.

3\. Select the scrubbed JSON file (e.g.,
\`Agent_LP_Qualifier_ROAS.json\` or \`Whale Flagger.json\`).

4\. Assign credentials for:

\- \*\*Google Ads OAuth2 API\*\*

\- \*\*Google Sheets OAuth2 API\*\*

5\. Set the \*\*Schedule Trigger\*\* to run daily at 07:00 (default).

6\. Click \*\*Activate Workflow\*\* to enable automatic runs.

\### Credential Notes

\- Ads and Sheets credentials can be created once and reused across
workflows.

\- Ensure both have the minimal scopes required:

\- \*\*Google Ads\*\* → read-only API access

\- \*\*Google Sheets\*\* → \`spreadsheets\` scope for reading and
writing

\-\--

\## 5. Sheet Setup

\### Document Requirements

Create or select a Google Sheet and ensure it matches the structure
below.

\| Tab \| Purpose \| Auto-Populates \|

\|\-\-\-\-\--\|\-\-\-\-\-\-\-\-\--\|\-\-\-\-\-\-\-\-\-\-\-\-\-\-\--\|

\| \*\*Google Report\*\* \| Daily performance and issue log \| ✅ Yes \|

\| \*\*PAUSED\*\* \| Change History audit of campaign pauses \| ✅ Yes
\|

\| \*\*Debug Logs\*\* \| Optional tab for error tracking \| ✅ Yes (if
enabled) \|

\- The workflow automatically creates headers on first run.

\- No manual formatting or prefilled rows are required.

\- Each run clears existing rows before writing fresh data.

\-\--

\## 6. First Run Behavior

When the workflow runs for the first time:

1\. Both \`Google Report\` and \`PAUSED\` tabs are cleared.

2\. GAQL queries execute for all active sub-accounts under the MCC.

3\. Campaign metrics are collected for 1-, 4-, 7-, and 15-day windows.

4\. Paused campaign data (30 days) is retrieved and merged.

5\. Results are written to Sheets.

\### Expected Runtime

\| Accounts \| Approx. Runtime \| Notes \|

\|\-\-\-\-\-\-\-\-\-\--\|\-\-\-\-\-\-\-\-\-\-\-\-\-\-\--\|\-\-\-\-\-\-\--\|

\| \~50 \| 2--3 minutes \| Light portfolio \|

\| \~200 \| 5--8 minutes \| Standard production scale \|

\| \>300 \| 8--10 minutes \| Consider splitting into multiple workflows
\|

No campaign changes are ever made --- all Ads API calls are
\*\*read-only\*\*.

\-\--

\## 7. Maintenance & Updates

\| Task \| Frequency \| Notes \|

\|\-\-\-\-\-\--\|\-\-\-\-\-\-\-\-\-\-\--\|\-\-\-\-\-\--\|

\| \*\*Refresh Google OAuth tokens\*\* \| As needed \| n8n Cloud
automatically handles token refresh for linked credentials \|

\| \*\*Verify environment variables\*\* \| After MCC or Sheet changes \|
Update IDs or tokens if needed \|

\| \*\*Workflow edits\*\* \| Optional \| Adjust thresholds or timing as
desired \|

\| \*\*Duplicate for other MCCs\*\* \| Optional \| Simply change the MCC
ID environment variable \|

Whale Flagger's design allows safe re-import or duplication without
losing state.

\-\--

\## 8. Troubleshooting

\| Symptom \| Likely Cause \| Resolution \|

\|\-\-\-\-\-\-\-\-\--\|\-\-\-\-\-\-\-\-\-\-\-\-\-\--\|\-\-\-\-\-\-\-\-\-\-\--\|

\| No rows written to Sheets \| Ads API returned no active campaigns \|
Confirm campaigns exist and MCC ID is correct \|

\| Campaigns missing from report \| They are paused or removed \| Check
\`PAUSED\` tab and MCC filters \|

\| Workflow fails with \`INVALID_CUSTOMER_ID\` \| MCC ID mismatch or
missing login-customer-id \| Verify \`N8N_GOOGLE_ADS_LOGIN_CUSTOMER_ID\`
value \|

\| Sheets node error \| Expired OAuth token \| Reauthorize Google Sheets
credentials in n8n \|

\| Missing "Google Report" tab \| Sheet renamed or deleted \| Update tab
reference or re-run to auto-create \|

\-\--

\## 9. Update Process

When a new version of Whale Flagger is released:

1\. Export your existing workflow as a backup.

2\. Import the new JSON into n8n Cloud.

3\. Reconnect credentials if prompted.

4\. Confirm environment variables and schedule.

5\. Test one manual run before activating automation.

\-\--

\## 10. Summary

Whale Flagger deploys easily in n8n Cloud, requires only read-level
Google Ads and Sheets access, and manages its own data hygiene
automatically.

After setup, no manual maintenance is needed beyond credential refreshes
and optional parameter tuning.

\-\--
