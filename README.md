# Customer Churn & Revenue Loss Analysis — Power BI

An interactive two-page **Power BI** report analyzing customer churn in the telecom sector, focusing on **Tenure**, **Contract** structure, **Tech Support** / service adoption, **Churned Customers**, and **Lost Monthly Revenue**.

## Key Metrics & Findings
- **Dataset Scope:** 7,043 telecom customers.
- **Overall Churn:** **26.5%** churn rate (**1,869** churned customers), representing **$139.1K** in **Lost Monthly Revenue**.
- **Contract Impact:** **Month-to-month** contracts account for **88.6%** of churned customers (42.7% churn rate within the segment vs. 2.8% for 2-year contracts).
- **Tenure Pattern:** Churned customers average **18 months** tenure vs. **37.6 months** for retained customers, with early drop-off concentrated in the first 6 months.
- **Service Impact:** Lack of **Tech Support** and **Fiber optic** service correlate with higher churn (41.6% without Tech Support vs. 15.2% with it).

## DAX Logic (`Churn Risk Level`)
Implemented a calculated column using `SWITCH(TRUE(), ...)` to segment customers into **High Risk**, **Medium Risk**, and **Low Risk** based on `Contract`, `Tenure`, and service attributes (`TechSupport`, `InternetService`).

## Business Recommendations
1. **First 6 Months Onboarding:** Offer introductory **Tech Support** on new **Fiber optic** plans to reduce early churn.
2. **Contract Conversion:** Provide incentives for **Month-to-month** subscribers to move to annual contracts.
3. **Proactive Retention:** Target **High Risk** customers ahead of monthly billing renewals.

## Dashboard Preview

### Page 1: Executive Overview
![Overview Page](images/Screenshot 2026-12-16 152223.png)

### Page 2: Churn Risk & Drivers
![Churn Risk & Drivers](images/Screenshot 2026-12-16 152224.png)
