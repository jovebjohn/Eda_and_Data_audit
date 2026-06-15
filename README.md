# Customer Churn Intelligence - Part 1

## Data Audit, Exploratory Data Analysis (EDA) & Business Understanding

### Project Objective

The objective of this project is to understand customer behavior and identify potential churn-risk patterns before developing predictive models.

This analysis focuses on:

* Understanding customer demographics
* Analyzing order behavior
* Evaluating support ticket activity
* Reviewing campaign engagement
* Understanding churn distribution
* Identifying business risks and retention opportunities

---

## Datasets Used

The following datasets were analyzed:

* customers.csv
* orders.csv
* support_tickets.csv
* campaigns.csv
* web_events.csv
* churn_labels.csv

---

## Data Quality Audit

The following quality checks were performed:

### Missing Values

* Checked all datasets for null values.
* Identified columns requiring treatment before modeling.

### Duplicate Records

* Checked for duplicate rows.
* Verified unique identifiers.

### Data Type Validation

* Converted date columns to datetime format.
* Validated numerical and categorical fields.

### Outlier Detection

* Examined extreme values in customer spending and order amounts.
* Visualized distributions using boxplots and histograms.

### Join Validation

* Verified relationships between customer, order, support, campaign, and churn datasets.

---

## Exploratory Data Analysis

The following analyses were performed:

### Customer Analysis

* Age Distribution
* Membership Tier Distribution
* Top Customer Cities

### Order Analysis

* Order Amount Distribution
* Product Category Distribution
* Payment Method Analysis
* Orders Per Customer
* Customer Spending Distribution

### Support Ticket Analysis

* Issue Type Distribution
* Satisfaction Score Analysis

### Digital Activity Analysis

* Device Type Usage
* Event Type Distribution

### Churn Analysis

* Churn Distribution
* Churn by Membership Tier

### Correlation Analysis

* Correlation Matrix for numerical variables

---

## Churn-Risk Hypotheses

Based on exploratory analysis, the following hypotheses were identified:

### Hypothesis 1

Customers with low purchase frequency are more likely to churn.

### Hypothesis 2

Customers with high recency values have increased churn risk.

### Hypothesis 3

Customers with lower spending levels are more likely to become inactive.

### Hypothesis 4

Support-related issues may contribute to customer dissatisfaction and churn.

### Hypothesis 5

Customer engagement levels influence retention outcomes.

---

## Business Recommendations

1. Monitor customer inactivity using recency metrics.
2. Prioritize high-value customers showing churn signals.
3. Investigate recurring support issues.
4. Improve campaign targeting and personalization.
5. Develop retention strategies for at-risk customer segments.

---

## Repository Structure

```text
customer-churn-eda/
│
├── data/
│
├── notebooks/
│   └── eda_audit.ipynb
│
├── outputs/
│
├── data_quality_report.md
├── business_memo.md
├── requirements.txt
└── README.md
```

---

## How to Run

### Create Virtual Environment

```bash
python -m venv .venv
```

### Activate Environment

Windows:

```bash
.venv\Scripts\activate
```

### Install Dependencies

```bash
pip install -r requirements.txt
```

### Launch Jupyter Notebook

```bash
jupyter notebook
```

Open:

```text
notebooks/eda_audit.ipynb
```

and run all cells.

---

## Outputs Generated

The notebook generates:

* Data quality analysis
* Descriptive statistics
* Business insights
* Visualizations
* Cleaned datasets
* Churn-risk observations

---

## Conclusion

This analysis provides a comprehensive understanding of customer behavior and establishes a strong foundation for customer segmentation, churn prediction, and retention strategy development.
