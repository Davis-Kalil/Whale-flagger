# Case Study: Whale Flagger  
*Automated cross-account campaign flagging and pause auditing for Google Ads at Voolt Technologies*  

---

## 1. Context  
At **Voolt Technologies**, managing hundreds of client Google Ads accounts required daily manual reviews to identify underperforming campaigns.  
Analysts spent hours each morning checking conversion efficiency, CPA levels, and paused campaigns across large MCC portfolios.  

This process was **time-consuming**, **error-prone**, and **inconsistent**.  
The goal was clear: **automate high-CPA and low-conversion detection** across all accounts in a way that was **fast, reliable, and transparent** — without risking any changes to live ads.

---

## 2. Solution: Whale Flagger  
**Whale Flagger** was developed by **Davis Kalil** as a fully automated **n8n Cloud workflow** integrated with the **Google Ads API** and **Google Sheets**.  
It scans every active sub-account under the MCC each day, identifies potential performance issues, and logs results to a central reporting sheet.

Although built by a single developer, the tool is now being adopted internally by the Voolt team to save time, standardize QA checks, and ensure faster response to underperforming campaigns.

### Core Capabilities  
- Cross-account monitoring (~200 accounts)  
- Detects high CPA, low conversions, or no conversions across multiple time windows (1, 4, 7, 15 days)  
- Audits recently paused campaigns via the Change History API (who, when, and via what method)  
- Logs all results in Google Sheets for easy filtering and follow-up  
- Designed for read-only operation — no changes are ever made to campaigns  

---

## 3. Architecture Overview  
Whale Flagger operates through two synchronized branches:

1. **Performance Branch** – Pulls campaign metrics via Google Ads GAQL and evaluates efficiency over 1, 4, 7, and 15 days.  
2. **Audit Branch** – Retrieves Change History data for all paused campaigns in the last 30 days, recording who paused them and how.  

Each branch runs in parallel and writes to separate tabs in a shared Google Sheet:  
- **Google Report** → metrics and issues  
- **PAUSED** → audit tracking  

---

## 4. Business Impact  
Whale Flagger replaced a manual review process that required multiple analysts to check over 200 accounts daily.  
With automation in place, monitoring is now **consistent**, **faster**, and **more accurate**.

| Metric | Estimate | Notes |
|---------|-----------|-------|
| Accounts Monitored | ~200 | Sub-accounts under main MCC |
| Manual Check Time (Before) | 5–10 min/account | Manual metric and pause review |
| Automated Review Time (After) | 30–60 min total | Analysts only review flagged items |
| Time Saved | ~22 hours/day (≈490 hours/month) | Midpoint estimate |
| Estimated Cost Savings | ~$29.5K/month | Based on $60/hr analyst rate |

**Calculation Breakdown**  
```
Daily hours saved = (Accounts × Manual minutes per account ÷ 60) − Review hours per day  
Monthly hours saved = Daily hours saved × 22 workdays  
Monthly cost savings = Monthly hours saved × Hourly rate  
Example: (200 × 7 ÷ 60) − 1.0 = 22.3 hours/day  
22.3 × 22 = 491 hours/month  
491 × $60 = $29,460/month
```

---

## 5. Technical Highlights  
- Idempotent daily writes — Sheets are cleared and rewritten every run  
- Configurable thresholds for CPA and conversion logic  
- MCC-level scalability for large portfolios  
- Separate, independent branches for metrics and Change History  
- Built in **n8n Cloud** using secure environment variables  

---

## 6. Visuals  

| Visual | Description |
|--------|-------------|
| ![Workflow Overview](/assets/workflow-overview.png) | Whale Flagger workflow diagram |
| ![Mock Google Report](/assets/mock-google-report.png) | Example Google Report tab |
| ![Mock Paused Log](/assets/mock-paused-log.png) | Example Paused tab output |

---

## 7. Results Summary  

| Category | Before Automation | After Automation |
|-----------|-------------------|------------------|
| Analyst time per day | 15–30 hours total | ~1 hour centralized review |
| Data consistency | Manual, variable | Automated, standardized |
| Detection latency | 1–2 days | Same-day |
| Campaign audit accuracy | Limited | Full 100% coverage |

---

## 8. Next Steps  
Planned enhancements include:
- Slack alerting for newly flagged high-CPA campaigns  
- Retry logic for temporary Ads API errors  
- Long-term trend tracking for performance over time  

---

## 9. Takeaways  
**Whale Flagger** demonstrates how one well-designed automation can transform campaign management at scale.  
Developed by **Davis Kalil** and deployed at **Voolt Technologies**, it now serves as a **daily monitoring backbone** for hundreds of active Google Ads accounts — reducing manual workload, improving visibility, and strengthening operational reliability.
