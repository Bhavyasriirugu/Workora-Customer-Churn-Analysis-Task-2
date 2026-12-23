# Customer Churn Analysis – Workora Task 2

## Project Overview
This project analyses customer churn for ZephyrLink, a telecom service provider. The objective is to identify customer churn patterns, understand revenue impact, and generate insights that can help improve customer retention.

## Tools & Technologies
- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Jupyter Notebook

## Dataset
- 5,000 customer records
- 20 columns
- Includes customer demographics, subscription details, payment methods, charges, tenure, and churn information.

## Analysis Performed
1. Data quality checks and validation.
2. Overall customer churn analysis.
3. Churn analysis by paperless billing.
4. Monthly churn rate and revenue loss analysis.
5. MRR, ARPU, and Customer Lifetime Value (CLV) calculations.
6. Churn analysis by contract type, tenure, and payment method.
7. Box plot comparing tenure of churned and retained customers.
8. Heatmap showing churn rates by contract type and payment method.

## Key Business Insights
- Overall customer churn: **21.1%**
- Month-to-month contracts have the highest churn rate: **30.5%**
- Two-year contracts have the lowest churn rate: **6.0%**
- Customers with 0–6 months of tenure have the highest churn rate: **31.3%**
- Cash-at-store customers have the highest payment-method churn rate: **26.9%**
- Monthly Recurring Revenue (MRR): **₹37,59,785**
- Average Revenue Per User (ARPU): **₹953.53**
- Estimated Customer Lifetime Value (CLV): **₹31,733.20**

## Data Quality Observation
TotalChargesINR was compared with MonthlyChargeINR × TenureMonths. A difference greater than ₹1 was found in 4,618 records. These differences were retained and flagged for further investigation rather than automatically corrected.

## Project Files
- `Workora_Task_2_Customer_Churn_Analysis.ipynb` – Jupyter Notebook containing the analysis and visualisations.
- `README.md` – Project documentation.

## Conclusion
The analysis indicates that churn is particularly high among month-to-month subscribers and newer customers. Targeted retention strategies, especially during the first six months, may help reduce customer loss and protect recurring revenue.
