# B2B SaaS Marketing Funnel Analysis

A portfolio project analyzing a synthetic 12-month B2B SaaS marketing dataset with Power BI to evaluate lead generation, funnel progression, channel performance, campaign effectiveness, and marketing investment.

## Executive Summary

This project analyzes a 12-month B2B SaaS marketing funnel to evaluate lead generation, funnel progression, channel performance, campaign effectiveness, and marketing investment efficiency.

Using Power BI, the dashboard tracks the customer journey from lead acquisition through qualification, sales progression, opportunity creation, and customer conversion. It helps identify funnel bottlenecks, compare channel performance, and evaluate whether marketing investments translate into customer acquisition.

The analysis reveals that Paid Search generated the highest number of customers, while LinkedIn received the highest marketing investment. At the campaign level, Brand Search generated the highest number of customers (4), while LinkedIn Lead Gen recorded substantial marketing spend without acquiring customers.

The project demonstrates how marketing data can be translated into actionable insights to support campaign optimization, budget allocation, funnel improvement, and performance reporting.

> **Dataset note:** The dataset is synthetic and intended for portfolio and practice purposes. It does not represent the performance of a real company.

## Business Questions

- How many leads were generated and how many became customers?
- What percentage of leads progress through each funnel stage?
- Where are the largest drop-offs in the funnel?
- Which channels generate the most customers?
- How does marketing investment compare with customer acquisition?
- Which campaigns are promising, and which require further investigation?

## Dashboard Pages

### 1. Marketing Overview
High-level view of funnel volume, channel performance, monthly lead trends, and marketing spend distribution.

### 2. Funnel Analysis
Funnel stage volumes, conversion rates, drop-off analysis, and monthly funnel trends.

### 3. Channel & Campaign Performance
Channel comparison, marketing spend vs. customers by channel, campaign-level metrics, and campaign performance evaluation.

The report includes interactive **Channel** and **Campaign** slicers synchronized across report pages.

## Funnel Snapshot

| Funnel Stage | Count | Conversion from Previous Stage |
|---|---:|---:|
| Leads | 1,000 | — |
| MQLs | 467 | 46.70% |
| SQLs | 191 | 40.90% |
| Opportunities | 101 | 52.88% |
| Customers | 33 | 32.67% |

**Lead-to-customer conversion:** 3.30% (33 customers from 1,000 leads).

## Key Findings

- **Channel performance:** Paid Search generated the highest number of customers among channels.
- **Marketing investment:** LinkedIn received the highest marketing spend, but did not generate the highest customer volume.
- **Campaign performance:** Brand Search generated the highest number of customers (4).
- **Funnel bottleneck:** The largest absolute drop-off occurred between Leads and MQLs: 533 leads did not progress to MQL.
- **Campaign requiring review:** LinkedIn Lead Gen recorded marketing spend of 1,978,896, zero customers, and CPL of 38,055.

## Business Recommendations

1. **Optimize channel investment:** Evaluate channel budgets using customer outcomes, conversion rates, CPL, and CAC—not spend volume alone.
2. **Improve lead qualification:** Investigate the 533 leads that did not progress to MQL to identify potential targeting, qualification, or lead-quality improvements.
3. **Audit underperforming campaigns:** Review LinkedIn Lead Gen targeting, audience quality, messaging, and lead-nurture process before investing further.
4. **Scale cautiously:** Investigate Brand Search and campaigns with promising conversion efficiency before increasing budgets.
5. **Improve downstream conversion:** Review the Opportunity-to-Customer transition (32.67%) to understand potential sales follow-up or conversion barriers.

## KPIs Tracked

| KPI | Definition |
|---|---|
| Leads | Total leads generated |
| MQLs | Marketing-qualified leads |
| SQLs | Sales-qualified leads |
| Lead-to-MQL Rate | MQLs / Total Leads |
| MQL-to-SQL Rate | SQLs / MQLs |
| SQL-to-Opportunity Rate | Opportunities / SQLs |
| Opportunity-to-Customer Rate | Customers / Opportunities |
| Lead-to-Customer Rate | Customers / Total Leads |
| CPL | Marketing spend / Leads |
| Cost per MQL | Marketing spend / MQLs |
| CAC | Marketing spend / Customers acquired |

**Metric caveat:** CAC is undefined for a campaign/channel with zero customers; it should not be interpreted as zero cost. Campaign and channel comparisons also depend on spend and customer attribution being correctly aligned.

## Tools & Skills

- **Power BI:** data modeling, DAX measures, KPI cards, funnel visuals, charts, slicers, cross-page filtering, dashboard formatting
- **Marketing analytics:** funnel analysis, lead lifecycle metrics, campaign performance, channel comparison, conversion rates, CPL, cost per MQL, CAC, budget evaluation
- **Analytical communication:** translating metrics into findings and business recommendations

## Data Files

The dataset is organized into CSV files for lead records, marketing spend, website traffic, and campaign attributes. If included in this repository, files should be placed in a `data/` folder.

Suggested structure:

```text
Funnel-Analysis/
├── README.md
├── data/
│   ├── leads.csv
│   ├── marketing_spend.csv
│   ├── website_traffic.csv
│   └── campaign_dimension.csv
├── dashboard/
│   └── Marketing_Funnel_Dashboard.pbix
└── screenshots/
    ├── marketing_overview.png
    ├── funnel_analysis.png
    └── campaign_performance.png
```

## Limitations

- The data is synthetic and not real business data.
- Findings are limited to the dataset and its attribution assumptions.
- Campaigns with zero customers have no meaningful CAC.
- Monthly stage trends may reflect lead-creation cohorts rather than the actual date each lead reached a stage, depending on the date field used in the visual. Interpret these trends accordingly.

## Conclusion

This project illustrates how a marketing funnel dashboard can help evaluate acquisition performance, identify funnel bottlenecks, surface campaign inefficiencies, and guide budget optimization. Connecting marketing investment to lead progression and customer outcomes supports more informed, data-driven decisions.

The work demonstrates practical analytical skills relevant to Marketing Operations, Growth Operations, GTM Analytics, and Performance Marketing.

---

*Portfolio project built using synthetic data for learning and demonstration.*
