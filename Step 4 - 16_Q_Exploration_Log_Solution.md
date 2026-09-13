# NovaTech Q Exploration Log

**Student Name: Liba Maknojia**
**Date: 11 September 2026**

## Q Exploration Questions

For each question, record Q's answer and cross-check against your dashboard.

| # | Question Asked | Q's Answer (summarize) | Dashboard Visual Used to Cross-Check | Dashboard Shows | Match? | Notes |
|---|---------------|----------------------|--------------------------------------|-----------------|--------|-------|
| 1 | Which campaign channel has the highest conversion rate? |Direct Mail leads the way with the highest average is_closed_won_lead of 0.49, significantly outperforming the overall average.| Marketing Funnel — Funnel Stage by Channel |Direct Mail = 49.0%; Partner Referral = 31.1%; Organic Search = 0.89|yes|Q correctly calculated closed won leads/ total leads per channel|
| 2 | What is the average deal size by company size? |Enterprise: $2,515.14; Small: $2,229.73; Large: $2,042.20; Medium: $2,006.62 (for won deals).| Sales Pipeline — Revenue by Company Size |Enterprise = $2.52K; Small = $2.23K; Large = $2.04K; Medium = $2.01K|yes|Matches dashboard when filtered to won deals (deal_stage = 'Won')|
| 3 | What is the average resolution time for critical vs. low-priority tickets? |Critical: 56.60 hours (2.36 days); Low: 59.42 hours (2.48 days).| Customer Health — Resolution Time by Priority |Critical = 56.6 hrs; Low = 59.4 hrs |yes|Confirms SLA inversion: critical issues take nearly as long to resolve as low-severity tickets.|
| 4 | What are the top 10 accounts by support ticket volume, and what is their total deal revenue? |Confirms SLA inversion: critical issues take nearly as long to resolve as low-severity tickets.| Customer Health — At-Risk Accounts table |op 10 account ticket sum = 1,514; combined won deal revenue = $154,709.00|yes|Successfully correlates support load with CRM commercial value across datasets.|
| 5 | Are there any campaigns where we spent more than we earned back? |es, all six campaigns spent more than they earned back directly (overall spend $12.36M vs. $1.13M revenue attributed, net ROI of -90.88%). NovaPulse Launch had the highest return ($394.2K), while NovaEdge Awareness had the lowest ($34.3K). | Marketing Funnel — Spend vs. Revenue combo chart |Total spend exceeds revenue across all 6 campaigns; individual campaign ROIs range from -83.7% to -97.7%|yes |Demonstrates negative direct touchpoint return across paid campaigns. |

## Reflection (include in written summary)

- Where did Q agree with the dashboard?
Q agreed on categorical rankings and numeric aggregations once explicit Topic definitions were applied. It identified Direct Mail (48.99%) and Partner Referral (31.10%) as the top converting channels, calculated the support resolution times (56.60 hrs critical vs. 59.42 hrs low), and identified the top support accounts led by YieldMax Software (334 tickets).
- Where did Q disagree or struggle? Why?
  - Handling Nulls and Stage Filters: When asked for "average deal size" without stage qualifications, Q included lost deals ($0 values), returning an         uncalibrated $1,417.24 instead of the true $2,245.08 won deal average
  - Multi-Table Row Expansion (Fan-Out): Prior to configuring the Topic, Q executed raw sums across the joined table, multiplying revenue numbers (such as showing Spain at £12.25M instead of the actual $595K marketing attributed revenue). It required defining semantic roles and single-domain mappings to eliminate fan-out distortions.
  - Entity Ambiguity: Q initially mapped "Top accounts" to technical keys (account_id) rather than human-readable business names (company_name) until explicit synonyms (Account, Customer, Client) were indexed.
- When would you use Q vs. the dashboard to answer a business question?
  - Use the Interactive Dashboard: For routine weekly operational cadences, cross-visual interactive filtering (e.g., slicing pipeline metrics by manager and region simultaneously), tracking fixed high-level KPIs, and monitoring multi-metric relationship layouts.
  - Use Quick Chat (Q): For rapid ad-hoc investigations, exploratory cross-domain queries during live meetings (e.g., "Which product area generates the most negative sentiment among Enterprise accounts?"), and quick factual lookups without requiring a BI analyst to build a dedicated visual.