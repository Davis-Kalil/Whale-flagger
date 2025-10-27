\# CHANGELOG

All notable changes to \*\*Whale Flagger\*\* will be documented in this
file.

This project follows a simple semantic versioning format:
\*\*MAJOR.MINOR.PATCH\*\*.

\-\--

\## Version 1.0.0 --- Initial Portfolio Release

\*\*Date:\*\* 2025-10-04

\*\*Author:\*\* Davis Kalil

\*\*Status:\*\* Portfolio demo (actively used in production at Voolt
Technologies)

\### Added

\- Full \*\*n8n Cloud workflow\*\* for automated Google Ads campaign
monitoring

\- Dual-branch architecture:

\- \*\*Metrics Branch:\*\* 1/4/7/15-day performance analysis

\- \*\*Audit Branch:\*\* 30-day paused campaign tracking via Change
History

\- \*\*Google Sheets integration\*\* with automatic tab creation:

\- \`Google Report\` (daily flags)

\- \`PAUSED\` (audit logs)

\- Environment variable configuration:

\- \`N8N_GOOGLE_ADS_DEVELOPER_TOKEN\`

\- \`N8N_GOOGLE_ADS_LOGIN_CUSTOMER_ID\`

\- \`N8N_GOOGLE_SHEETS_DOC_ID\`

\- MCC-level scalability (tested with \~200 sub-accounts)

\- Read-only API operation for maximum safety

\- Configurable threshold logic for CPA and conversion triggers

\- Clean data formatting (auto-clears tabs on each run)

\- Comprehensive documentation set:

\- \`README.md\`

\- \`/docs/architecture.md\`

\- \`/docs/data-flow.md\`

\- \`/docs/reliability.md\`

\- \`/docs/deployment.md\`

\- \`/case-study/v1-case-study.md\`

\-\--

\## Planned for Version 1.1.0 --- Reliability & Alerts Update

\### Planned Additions

\- Retry-on-error logic for temporary Ads API or Sheets API failures

\- Slack alert integration for newly flagged high-CPA campaigns

\- "Analytics" tab for historical trend tracking

\- Optional \`Debug Logs\` tab for error transparency

\- Automated version tagging within workflow metadata

\-\--

\## Versioning Guidelines

\- \*\*MAJOR\*\* --- Introduces breaking changes to workflow structure
or logic

\- \*\*MINOR\*\* --- Adds new functionality (e.g., Slack alerts, trend
tracking)

\- \*\*PATCH\*\* --- Small fixes or documentation updates

\-\--

\## Project Metadata

\| Field \| Value \|

\|\-\-\-\-\-\-\--\|\-\-\-\-\-\-\--\|

\| Project Name \| Whale Flagger \|

\| Version \| 1.0.0 \|

\| Last Updated \| 2025-10-04 \|

\| Compatible With \| n8n v1.113+, Google Sheets API \|

\| Author \| Davis Kalil \|

\| Organization \| Voolt Technologies \|

\-\--
