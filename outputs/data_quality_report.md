# Data Quality Report

## Overview

This report evaluates the quality of the datasets used for the Customer Churn Intelligence project. The objective is to identify data issues that may affect downstream analytics, customer segmentation, and churn prediction.

Datasets evaluated:

* customers.csv
* orders.csv
* support_tickets.csv
* campaigns.csv
* churn_labels.csv

---

## Data Quality Checks Performed

### Missing Values

The following checks were performed:

* Null value counts per column
* Percentage of missing values
* Impact assessment on business analysis

Recommendation:

* Numerical fields: impute where appropriate or flag missingness
* Categorical fields: assign "Unknown" category if business-appropriate

---

### Duplicate Records

Checks performed:

* Exact duplicate rows
* Duplicate customer IDs
* Duplicate order IDs
* Duplicate ticket IDs

Recommendation:

* Remove exact duplicates
* Investigate duplicate business keys before deletion

---

### Data Type Validation

Validated:

* Date columns
* Numeric fields
* Customer identifiers
* Boolean campaign indicators

Recommendation:

* Convert all date fields to datetime format before analysis

---

### Outlier Detection

Evaluated:

* Order amount
* Customer spending
* Ticket volume
* Customer activity levels

Recommendation:

* Review extreme values before model training
* Apply business rules rather than blindly removing outliers

---

### Join Integrity Checks

Relationships validated:

* Customers ↔ Orders
* Customers ↔ Support Tickets
* Customers ↔ Campaigns
* Customers ↔ Churn Labels

Recommendation:

* Investigate orphan records that do not match customer IDs

---

## Key Observations

1. Customer records form the master entity table.
2. Order transactions contain the primary behavioral signals.
3. Support interactions provide service-quality indicators.
4. Campaign engagement provides marketing-response indicators.
5. Churn labels provide supervised learning targets.

---

## Recommended Actions

1. Standardize data types.
2. Resolve duplicate business keys.
3. Validate join consistency.
4. Monitor missing-value patterns.
5. Document all cleaning decisions before modeling.

---

## Conclusion

The datasets provide sufficient information for customer segmentation, churn-risk identification, and predictive modeling. Data quality checks should be completed before feature engineering and model development.
