# NovaTech Data Verification Log

**Student Name: Liba Makanojia**  
**Date:9 september 2026**

## Instructions

Query each pre-indexed knowledge base using Quick Chat. For each question, record the expected answer (from the data dictionary), Q's actual response, and whether they match. Minimum 6 entries (2 per data knowledge base).

## Verification Log

| # | Knowledge Base | Question Asked | Expected Answer | Q's Actual Answer | Match? | Notes |
|---|----------------|---------------|-----------------|-------------------|--------|-------|
| 1 | NovaTech CRM Deals |What are the total deal counts by stage?|Won: 315, Lost: 184 (Total: 499 deals) |Won: 315 Lost: 184 |yes|Confirms all CRM opportunities are accounted for.|
| 2 | NovaTech CRM Deals |What is the total revenue from closed-won deals?|$707,201.00 USD across 315 won opportunities|The total revenue from closed-won deals is $707,201 across 315 won deals.|yes|Verified lost deals carry $0.00 deal value.|
| 3 | NovaTech Marketing Campaigns |How many total leads and orphan account IDs exist?|2,240 total leads; 15 distinct orphan account IDs (ACCT-101 through ACCT-115) spanning 150 orphan rows (6.7%).|2,240 leads; 15 orphan account IDs |yes|Q reports the 15 distinct orphan IDs (ACCT-101 to ACCT-115). These 15 accounts account for 150 total lead rows in the file.|
| 4 | NovaTech Marketing Campaigns|What is the total marketing spend and attributed revenue?|Spend: $12,359,497.34; Attributed Revenue: $1,127,223.09.|Total Campaign Spend: $12,359,497.34, Total Revenue Attributed: $1,127,223.09. |yes|Directly matches aggregate campaign financial columns.|
| 5 | NovaTech Support Tickets |What is the distribution of ticket priorities and unresolved count?|Low: 1,500, Medium: 1,050, High: 400, Critical: 50; 59 unresolved.|Low: 1,500, Medium: 1,050, High: 400, Critical: 50; 59 unresolved.|yes|The 59 unresolved tickets reflect null resolved timestamps.|
| 6 | NovaTech Support Tickets |How many total support tickets exist and what are the product areas?|3,000 tickets across 6 areas: Notifications, Analytics, Auth, Mobile, Billing, Data Pipeline.|Total Support Tickets: 3,000 across 6 product areas.|yes|Captures the entire support ticket history.|
| 7 | NovaTech Reference Documents |What are NovaTech's product lines and list price range?|NovaPulse (core) and NovaEdge (secondary); prices range from $55 to $26,768.|NovaTech offers 7 products across 2 product lines: NovaPulse and NovaEdge, The overall list price range spans from $55 (NovaEdge Lite) to $26,768 (NovaPulse Ultimate)|yes|Pulled directly from Company Background documentation.|

## Cross-Check

Pick one fact from above and confirm it independently in the QuickSight dataset preview.

- **Fact verified: Total count of closed deals and stage outcome distribution in novatech_crm_deals.csv.**
- **Chat said: 499 total deals, with 315 Won and 184 Lost.**
- **QuickSight shows: In the Dataset Preview screen for novatech_crm_deals, the total record count is 499. Applying a group-by count on deal_stage displays 315 rows for Won and 184 rows for Lost.**
- **Consistent? Yes. The QuickSight data preview confirms the figures returned by Quick Chat.**
