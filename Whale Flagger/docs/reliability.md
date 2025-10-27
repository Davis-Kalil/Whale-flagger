\# Reliability

Whale Flagger is designed for consistent, daily operation across large
Google Ads portfolios.

Its reliability model focuses on three key principles: \*\*graceful
degradation\*\*, \*\*idempotent writes\*\*, and \*\*transparent error
reporting\*\*.

\-\--

\## 1. Purpose

This document explains how Whale Flagger ensures continuity, accuracy,
and safe operation across daily runs.

It details the workflow's error taxonomy, fallback behaviors, and
validation logic used to maintain data quality even during partial
failures.

\-\--

\## 2. Error Taxonomy

Whale Flagger classifies recoverable and non-recoverable errors into
clear categories.

These codes are logged internally and can be extended into a Debug Logs
tab if desired.

\| Code \| Description \| Typical Cause \| Handling \|

\|\-\-\-\-\-\-\-\--\|\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\--\|\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\--\|\-\-\-\-\-\-\-\-\-\-\-\--\|

\| \*\*NO_OUTPUT\*\* \| GAQL call completed but returned no usable
results \| No campaigns matched the query window \| Logs "no data"
state; workflow continues \|

\| \*\*NO_JSON_BLOCK\*\* \| Missing or malformed \`results\[\]\` array
\| Ads API partial failure or unexpected payload \| Branch continues
with empty dataset \|

\| \*\*PARSE_ERROR\*\* \| Code node unable to extract metrics or IDs \|
Corrupt response or structural mismatch \| Skipped record; error logged
\|

\| \*\*BAD_CONTENT\*\* \| Invalid numeric fields (negative or NaN
values) \| Incomplete or broken Ads data \| Record ignored; defaulted to
zero values \|

\### Optional Extensions

The following additional categories can be added if extended error
tracking is enabled:

\| Code \| Description \|

\|\-\-\-\-\-\-\-\--\|\-\-\-\-\-\-\-\-\-\-\-\-\-\-\--\|

\| \*\*API_TIMEOUT\*\* \| Ads API did not respond within set timeframe
\|

\| \*\*AUTH_ERROR\*\* \| Expired or invalid OAuth credentials \|

\| \*\*SHEET_WRITE_FAILED\*\* \| Google Sheets API append/update
operation failed \|

\-\--

\## 3. Error Detection & Logging

Each branch includes safety checks before data transformation:

\- \*\*Null/undefined guards\*\* on all JSON extractions.

\- \*\*Numeric type enforcement\*\* on cost and conversion fields.

\- \*\*Branch isolation:\*\* metrics and paused audits run
independently; a failure in one does not halt the other.

\### Optional Debug Logs Tab

An optional \`Debug Logs\` tab can be added to capture malformed or
missing records for QA review.

Example schema:

\| timestamp \| branch \| errorType \| customerId \| campaignId \|
context \|

\|\-\-\-\-\-\-\-\-\-\-\--\|\-\-\-\-\-\-\-\--\|\-\-\-\-\-\-\-\-\-\-\--\|\-\-\-\-\-\-\-\-\-\-\-\--\|\-\-\-\-\-\-\-\-\-\-\-\--\|\-\-\-\-\-\-\-\-\--\|

\| 2025-10-12T07:05Z \| Metrics \| NO_OUTPUT \| 1234567890 \| 987654321
\| Empty GAQL response \|

\-\--

\## 4. Fallback Behavior

When missing or partial data is encountered:

\- The system writes \*\*"no data"\*\* placeholders rather than failing
the run.

\- Each branch continues independently and completes its downstream
writes.

\- Rows missing metrics or conversions default to zero values.

\- If the paused-audit query returns no ENABLED→PAUSED events, the
workflow logs a neutral entry marked \`paused_over_30d_or_unknown\`.

This ensures full data continuity even when some accounts or campaigns
have incomplete data.

\-\--

\## 5. Idempotence & Safe Writes

Whale Flagger overwrites its output tabs on each execution.

This guarantees deterministic, duplicate-free data and reliable daily
reporting.

\| Mechanism \| Purpose \|

\|\-\-\-\-\-\-\-\-\-\-\--\|\-\-\-\-\-\-\-\-\--\|

\| \*\*Clear + Append pattern\*\* \| Prevents duplication across days \|

\| \*\*One-run-one-write model\*\* \| Ensures a single consistent
snapshot per day \|

\| \*\*Sheet scripting\*\* \| Downstream Google Sheet scripts track
state changes (e.g., re-enabled campaigns) \|

The workflow is optimized for daily operation but can safely re-run
within the same day without producing duplicate entries.

\-\--

\## 6. Retry & Alerting (Planned Improvements)

Future iterations will extend reliability through:

\- \*\*Automatic retry\*\* on transient Ads API or Sheets API failures.

\- \*\*Slack or email alerts\*\* for persistent error states (e.g.,
repeated NO_OUTPUT or AUTH_ERROR).

\- \*\*Execution metrics\*\* pushed to a monitoring tab for uptime
tracking.

\-\--

\## 7. Data Validation Rules

Before merging and writing, the workflow applies a set of lightweight
validations:

\| Field \| Validation \| Default on Failure \|

\|\-\-\-\-\-\-\--\|\-\-\-\-\-\-\-\-\-\-\-\--\|\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\--\|

\| \`customerId\` \| Must be present and numeric \| Record skipped \|

\| \`campaignId\` \| Must be present \| Record skipped \|

\| \`impressions\`, \`clicks\`, \`conversions\` \| Must be numeric \| 0
\|

\| \`cost\` \| Must be numeric \| 0 \|

\| \`campaign.status\` \| Must not be "REMOVED" \| Skipped \|

\| \`campaign.name\` \| Must not include "deleted" \| Skipped \|

These checks enforce consistent schema output while allowing flexible
handling of incomplete API responses.

\-\--

\## 8. Resilience Model Summary

\| Reliability Layer \| Mechanism \| Outcome \|

\|\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\--\|\-\-\-\-\-\-\-\-\-\--\|\-\-\-\-\-\-\-\-\--\|

\| \*\*Branch Isolation\*\* \| Metrics & Paused branches run
independently \| Prevents global failures \|

\| \*\*Error Handling\*\* \| Code node guards + error taxonomy \|
Controlled degradation \|

\| \*\*Idempotent Writes\*\* \| Clear + append per tab \| Duplicate
prevention \|

\| \*\*Graceful Skips\*\* \| Default values for missing fields \| No
execution halt \|

\| \*\*Debug Visibility\*\* \| Optional logging tab \| QA transparency
\|

\-\--

\## 9. Operational Context

\- Workflow runs \*\*once per day\*\* at 07:00 local time.

\- Designed for portfolios of \*\*\~200 accounts\*\* under one MCC.

\- Expected runtime: \*\*5--8 minutes\*\* depending on API latency and
account count.

\- Internal sheet scripts extend reliability by tracking daily deltas in
campaign status (e.g., paused → enabled transitions).

\-\--

\## 10. Summary

Whale Flagger prioritizes \*\*data consistency over completeness\*\*.

If upstream APIs degrade or return partial results, the workflow still
produces a stable dataset each day.

This resilience allows analysts to monitor performance confidently
without manual retries or data repair.

\-\--
