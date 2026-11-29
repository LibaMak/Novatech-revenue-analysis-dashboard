# NovaTech Revenue and Customer Intelligence Dashboard

An end-to-end business intelligence project built in **Amazon Quick Suite / Amazon QuickSight** to analyze NovaTech's CRM pipeline, marketing campaigns, and customer support operations.

**Author:** Liba Makanojia

**Project date:** September 2026

## Project Overview

The project combines three operational datasets and presents a unified view of NovaTech's:

- sales pipeline and closed-won revenue
- marketing campaign spend and lead conversion
- support workload, resolution performance, and account health

This repository contains dashboard exports, supporting screenshots, data-quality checks, semantic-Q documentation, and an executive report. The dashboard is a Quick Suite/QuickSight deliverable rather than a source-code application.

## Dashboard Preview

![Unified dashboard dataset](unified%20dataset%20used%20dashboard.png)

The 3-page dashboard is exported as [`Novatech Dashboard/novatech dashboard.pdf`](Novatech%20Dashboard/novatech%20dashboard.pdf), with individual sheet exports in the same folder:

- [Marketing Funnel](Novatech%20Dashboard/Marketing_funnel_2026-09-09T10_47_28.pdf)
- [Sales Pipeline](Novatech%20Dashboard/Sales_Pipeline_2026-09-10T09_17_57.pdf)
- [Customer Health](Novatech%20Dashboard/Customer_Health_2026-09-09T10_47_57.pdf)

## Key Results

- **499 opportunities** were analyzed; 315 were closed-won and 184 were lost.
- **$707,201** was attributed to closed-won deals, with an average won deal size of **$2,245**.
- **Direct Mail** had the strongest channel conversion at **48.99%**, followed by Partner Referral at **31.10%**.
- Marketing spend was **$12.36M** against **$1.13M** in attributed revenue.
- The support team handled **3,000 tickets** and identified **69 at-risk accounts**.
- Critical tickets averaged **56.60 hours** for resolution, compared with **59.42 hours** for low-priority tickets.

## What I Built

- Unified CRM, marketing, and support data through a shared `account_id`.
- Used dedicated single-domain views for dashboard visuals to prevent join fan-out from inflating totals.
- Built interactive dashboards for executive monitoring, filtering, and cross-sheet navigation.
- Defined QuickSight Q topics and business synonyms for conversational analysis.
- Configured currency, unique-ticket counts, account names, and won-deal rules to improve AI answers.
- Cross-checked natural-language responses against independent data previews and dashboard visuals.
- Documented findings and recommendations for revenue, sales, marketing, and support leaders.

## Data Methodology

The unified dataset is the cross-domain analytical model. For dashboard visuals, dedicated source tables were used where appropriate to avoid double-counting records that belong to a single business domain.

Key precautions included:

- excluding lost deals valued at $0 when calculating won-deal averages
- counting CRM opportunities and support cases uniquely
- avoiding flat joins that would multiply revenue across repeated account records
- mapping technical account identifiers to human-readable company names
- defining semantic rules for currencies and conversational synonyms

## Repository Files

| File or folder | Purpose |
| --- | --- |
| `Novatech Dashboard/` | PDF exports of the full dashboard and individual sheets |
| `unified dataset used dashboard.png` | Unified dataset preview |
| `Executive summary novatech.txt` | Concise three-sheet executive summary |
| `Report for VP Sarah Chen.docx` | Detailed executive report and recommendations |
| `Step 1 - 7a_verification_log_solution.md` | Dataset and knowledge-base verification |
| `Step 4 - 16_Q_Exploration_Log_Solution.md` | Quick Chat exploration and dashboard cross-check |
| `Confirmed dataset imported/` | Screenshots confirming dataset ingestion |
| `Data Transformation screenshots/` | Data preparation evidence |
| `topic screenshots/` | QuickSight Q topic configuration evidence |
| `Dashboard filtering and actions/` | Filtering and interactivity evidence |
| `Annotation screenshots/` | Dashboard annotation evidence |

## Recommended CV Description

> Built an interactive Amazon Quick Suite revenue intelligence dashboard integrating CRM, marketing, and customer support data for 499 opportunities, 3,000 support tickets, and 2,240 marketing leads. Created executive KPI views, cross-sheet filters, and a calibrated QuickSight Q topic to enable accurate conversational analysis and strategic recommendations.

## Skills Demonstrated

Amazon Quick Suite, Amazon QuickSight, QuickSight Q, BI dashboard design, data modeling, data transformation, semantic modeling, KPI analysis, data validation, executive reporting, and cross-functional analytics.

## Limitations

- The live Quick Suite dashboard is not publicly shared in this repository.
- PDF exports and screenshots preserve the delivered dashboard for review.
- Original source datasets are not included in this repository unless separately provided by the project owner.
