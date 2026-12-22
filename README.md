# Customer Churn Analysis & Retention Dashboard

## Business Problem
In this telecom dataset, **26.5% of customers (1,869 of 7,043) have churned**: nearly
1 in 4. These customers paid **$139,130.85 a month**, which is about **$1,669,570 a year**
if annualised. This is the annualised revenue of customers who have already left, not
revenue still at risk. The project looks at which customer groups churn most and how
large the revenue impact is, as a starting point for retention work.

## Key Findings

- **Contract type shows the largest churn gap among the factors examined.**
  Month-to-month customers churn at **42.7%**, one-year at **11.3%** and two-year at
  **2.8%**, about 15 times lower than month-to-month.
- **Electronic check customers churn most.** **45.3%** churn, against 15–19% for the other
  payment methods. This holds inside every contract type (month-to-month: 53.7% for
  electronic check vs 31.6–34.1% for the rest), so payment method is not just a stand-in
  for contract length. Electronic check is also much more common among month-to-month
  customers (48%) than among two-year customers (10%).
- **Churners leave early.** Churned customers had an average tenure of **18 months**
  (median 10), against **37.6 months** (median 38) for retained customers.
- **Churned customers pay more per month.** Average monthly charges are **$74.44** for
  churned customers and **$61.27** for retained ones. Fiber-optic customers pay more and
  churn at 41.9% (DSL 19.0%, no internet service 7.4%), which may explain part of this gap.
  The data alone does not show why they leave.

## Dashboard

![Churn Dashboard](images/Dashboard%20image%27.png)

The dashboard shows customer count (7,043), churn rate (26.54%), the monthly charges of
churned customers (the card labelled "Revenue at Risk", 139.13K a month), churn rate by
contract and by payment method, and average tenure for churned vs retained customers.

## Tools & Methods

| Tool | Purpose |
|---|---|
| **Python (pandas)** | Data cleaning, exploratory analysis, dtype correction |
| **SQL (SQLite)** | Churn rate by contract and payment method; monthly and annualised churned revenue |
| **Power BI (DAX)** | Interactive dashboard with live-recalculating measures |

## Data Cleaning Notes

- `TotalCharges` was stored as text because of 11 blank values. These are customers with
  0 months of tenure, so they were converted to numeric and set to 0, which keeps all
  7,043 customers.
- The 18 categorical columns were checked with `.unique()`; no other data quality issues
  were found. There are no duplicate rows or duplicate customer IDs.

## Limitations

- This is a single snapshot, so the findings show association, not cause.
- Only contract type, payment method, internet service, tenure and monthly charges were
  compared. Other columns (such as tech support and online security) were not analysed.
- The annual revenue figure is churned customers' current monthly charges times 12. It
  is an estimate, not realised or forecast revenue.

## Project Structure
```
data/           Raw and cleaned datasets
notebooks/      Python analysis scripts
sql/            SQLite database and finalized queries
powerbi/        Power BI dashboard file (.pbix)
images/         Dashboard screenshots
```

## Dataset
[IBM Telco Customer Churn](https://www.kaggle.com/datasets/blastchar/telco-customer-churn)
(Kaggle): 7,043 customers, 21 features.
