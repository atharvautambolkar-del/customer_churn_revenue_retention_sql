# 📊 Customer Churn & Revenue Retention Intelligence

## 🎯 Executive Summary
Analyzed **1M+ transactions** from a UK-based online retailer spanning 24 months (2009-2011) to build a complete customer retention analytics engine. Using RFM segmentation, cohort retention analysis, and revenue impact modeling, identified **£2.1M in annual revenue at risk** from churning customers and proposed a targeted winback strategy projected to recover **£315K annually**.

## 💡 Key Findings
- **Revenue Concentration:** Top 8% of customers ("Champions") generate 42% of total revenue — losing even one is costly
- **Critical Drop-off:** Only 32% of new customers make a second purchase. Month-1 retention is the single biggest lever.
- **At-Risk Revenue:** 1,847 customers classified as "At Risk" or "Can't Lose Them" represent £2.1M in historically generated revenue
- **Seasonal Patterns:** Revenue peaks in November (holiday season) with a 3.4x multiplier over the annual average
- **International Opportunity:** While UK dominates volume, German and French customers show 28% higher repeat purchase rates

## 🛠️ SQL Techniques Demonstrated
- **Star Schema Design:** Normalized raw transaction log into dimensional model
- **RFM Segmentation:** `NTILE()` window function for customer scoring across 11 segments
- **Cohort Retention Matrix:** `DATE_FORMAT`, `TIMESTAMPDIFF`, `CTE`s for monthly retention tracking
- **Revenue Waterfall:** Running totals, MoM growth calculations, Pareto analysis using `CUME_DIST()`
- **Customer Lifetime Value:** Aggregated LTV with segment-level breakdowns
- **Data Cleaning Pipeline:** Handling returns, NULL customers, test records, duplicates

## 📊 Customer Segments (RFM)
| Segment | Customers | % of Revenue | Recommended Action |
|:--------|:---------:|:------------:|:-------------------|
| Champions | 468 | 42% | VIP loyalty program |
| Loyal | 823 | 24% | Upsell & referral program |
| At Risk | 1,205 | 18% | Winback email campaign |
| Hibernating | 1,942 | 8% | Sunset or reactivation offer |
| New/Promising | 1,442 | 8% | Onboarding nurture sequence |

## 🗂️ Repository Structure
```text
customer-churn-revenue-retention-sql/
│
├── .gitignore
├── README.md                           <- Project overview and instructions
├── docs/
│   └── executive_summary.md            <- 1-page business impact summary
├── data/
│   └── raw/
│       └── README.md                   <- Dataset download instructions
└── sql/
    ├── 00_schema_creation.sql          <- DDL for Staging and Star Schema
    ├── 01_data_loading.sql             <- ETL processes and Date Spine logic
    ├── 02_data_cleaning.sql            <- Data quality checks and clean view
    ├── 03_rfm_segmentation.sql         <- Recency, Frequency, Monetary scoring
    ├── 04_cohort_retention.sql         <- Monthly cohort retention matrix
    ├── 05_revenue_impact.sql           <- LTV, NRR, and Pareto analysis
    └── 06_business_recommendations.sql <- Queries backing business strategy
```

## 📈 Methodology
1. **Schema Normalization** — Transformed raw transaction log into star schema
2. **Data Quality Audit** — Cleaned 1M+ records (removed test entries, handled returns, fixed nulls)
3. **RFM Segmentation** — Scored customers on Recency, Frequency, Monetary value
4. **Cohort Retention** — Built monthly retention matrix across 13 cohorts
5. **Revenue Impact** — Quantified churn cost, LTV, NRR, and recovery potential
6. **Strategic Recommendations** — Translated data into 5 actionable business strategies

## 🗄️ Database & Tools
- **Database:** MySQL 8.0
- **IDE:** MySQL Workbench / DBeaver
- **Visualization:** Tableau Public
- **Dataset:** [UCI - Online Retail II](https://archive.ics.uci.edu/dataset/502/online+retail+ii)

## 🚀 How to Run
1. Clone this repository
2. Download the dataset (link above), export to CSV
3. Place CSV files in `data/raw/`
4. Run SQL scripts in numerical order: `00` → `01` → `02` → ... → `06`
5. Each script includes verification queries to ensure accuracy at every step.

## 🔮 Future Enhancements
- Predictive churn model using Python (logistic regression / random forest)
- Automated monthly retention reporting via stored procedures
- Integration with email marketing platform for automated winback triggers
- Product recommendation engine based on co-purchase analysis
