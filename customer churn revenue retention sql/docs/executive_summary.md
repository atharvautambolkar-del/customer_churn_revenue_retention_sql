# Executive Summary: Customer Churn & Revenue Retention

#  Business Context
A UK-based online retailer specializing in all-occasion gifts needs to reduce customer churn and maximize revenue retention. Despite a strong customer base of over 5,800 active users, there is a lack of visibility into retention metrics, at-risk revenue, and high-value customer segmentation.

#  Objective
To build a complete customer retention analytics engine that segments customers, tracks retention rates across cohorts, models revenue impact, and identifies specific recovery opportunities to drive top-line growth.

#  Methodology
1. **RFM Segmentation:** Scored customers on Recency, Frequency, and Monetary value to categorize them into actionable segments.
2. **Cohort Retention:** Tracked monthly returning user rates and net revenue retention (NRR).
3. **Revenue Impact Modeling:** Calculated Customer Lifetime Value (LTV) and historically at-risk revenue using a 90-day churn definition.

#  Key Findings
*   **Revenue is Highly Concentrated:** The "Champions" segment makes up only **8%** of the customer base but generates **42%** of the total revenue. Losing a Champion is disproportionately expensive.
*   **Month-1 is the Critical Drop-off Point:** Average month-1 cohort retention is just **32%**. This indicates that **68%** of new customers purchase once and never return.
*   **Massive At-Risk Revenue:** There are 1,847 customers classified as "At Risk", "Can't Lose Them", or "Hibernating". Historically, these segments represent **£2.1M** in generated revenue.
*   **Geographic Variances:** While UK customers dominate transaction volume, international markets like Germany and France show **2.3x higher LTV** on average per customer due to larger wholesale basket sizes.

#  Strategic Recommendations

1. **Launch a Targeted Winback Campaign (Immediate Impact)**
   *   *Action:* Deploy automated email sequences offering personalized discounts to the 'At Risk' and 'Can't Lose Them' segments.
   *   *Projected Impact:* Recovering just 15% of this segment represents an estimated **£315,000** in retained annual revenue.

2. **Implement a VIP Loyalty Program (Defensive Strategy)**
   *   *Action:* Roll out an exclusive VIP tier for 'Champions' providing early access to seasonal items and waived shipping fees.
   *   *Projected Impact:* Protects the 42% revenue baseline and encourages 'Loyal Customers' to increase order frequency to reach VIP status.

3. **Deploy Day-14 Engagement Interventions (Acquisition Strategy)**
   *   *Action:* Since 68% of customers churn before Month 1, automatically trigger a feedback request paired with a 10% second-purchase coupon 14 days after the first order.
   *   *Projected Impact:* Bumping Month-1 retention from 32% to 40% will drastically increase baseline Net Revenue Retention (NRR).

4. **Investigate International Wholesale Expansion (Growth Strategy)**
   *   *Action:* Allocate marketing budget to targeted B2B campaigns in France and Germany.
   *   *Projected Impact:* Capitalize on the naturally higher LTV demonstrated by these geographic segments.

---
*Tools used: MySQL 8.0 (CTEs, Window Functions, Dimensional Modeling), Tableau Public.*
