# Telecom Customer Data Cleaning & Structural Validation

![Python](https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white)
![Pandas](https://img.shields.io/badge/Pandas-150458?style=for-the-badge&logo=pandas&logoColor=white)
![NumPy](https://img.shields.io/badge/NumPy-013243?style=for-the-badge&logo=numpy&logoColor=white)
![Jupyter](https://img.shields.io/badge/Jupyter-F37626?style=for-the-badge&logo=jupyter&logoColor=white)

## Project Overview

This project focuses on cleaning, transforming, and
structurally validating a telecom customer dataset to
prepare reliable data for business intelligence,
customer analytics, and further analysis.

The project was completed as part of the Data Analytics
Internship at Workora Labs using a synthetic telecom
customer dataset.

## Project Objectives

- Identify and remove duplicate customer records.
- Standardise inconsistent data formats and categories.
- Handle missing values using evidence-based techniques.
- Detect and correct invalid numerical values.
- Validate customer billing and tenure consistency.
- Prepare a structured and analysis-ready dataset.
- Maintain transparency through data quality flags.

## Tools & Technologies

- Python
- Pandas
- NumPy
- Jupyter Notebook
- Microsoft Word
- CSV

## Dataset Overview

| Parameter | Details |
|---|---|
| Industry | Telecommunications |
| Dataset | ZephyrLink Customer Data |
| Dataset Type | Synthetic practice data |
| Original Records | 4,038 |
| Original Columns | 18 |
| Cleaned Records | 4,000 |
| Final Columns | 24 |
| Unique Customers | 4,000 |

## Data Cleaning Methodology

### 1. Data Profiling
- Inspected dataset structure and data types.
- Identified missing values and inconsistent categories.
- Examined numerical distributions and invalid values.

### 2. Data Standardisation
- Standardised column names.
- Removed unnecessary whitespace.
- Normalised city and state names.
- Standardised contract and payment categories.
- Converted dates into a consistent format.
- Removed currency prefixes from numerical fields.

### 3. Duplicate Resolution
- Removed 30 exact duplicate records.
- Resolved 8 conflicting customer records.
- Used pricing evidence to evaluate conflicting values.
- Retained the first occurrence where evidence was insufficient.

### 4. Missing Value Treatment
- Recovered 25 missing monthly charges.
- Recovered 291 missing total charges.
- Preserved unsupported missing demographic and support data.
- Flagged missing churn dates and recovered values.

### 5. Structural Validation
- Validated numerical ranges.
- Corrected 5 invalid tenure values.
- Corrected 4 abnormally scaled monthly charges.
- Flagged 3 invalid data usage values.
- Verified billing consistency and date relationships.

## Key Results

| Metric | Result |
|---|---:|
| Original Customer Records | 4,038 |
| Final Customer Records | 4,000 |
| Duplicate Records Removed | 38 |
| Remaining Duplicate IDs | 0 |
| Missing Monthly Charges Recovered | 25 |
| Missing Total Charges Recovered | 291 |
| Invalid Tenure Values Recovered | 5 |
| Abnormal Monthly Charges Corrected | 4 |
| Invalid Data Usage Values Flagged | 3 |
| Missing Churn Dates Flagged | 2 |
| Billing Ratio Inconsistencies | 0 |
| Pricing Estimation Accuracy | 99.67% |
| Data Quality Flag Columns | 6 |

The pricing estimation method achieved 99.67% accuracy
when tested against 3,679 known customer records.

## Data Quality Flags

| Flag | Purpose |
|---|---|
| TenureRecovered | Identifies recovered tenure values |
| MonthlyChargeCorrected | Identifies corrected billing errors |
| MonthlyChargeRecovered | Identifies estimated monthly charges |
| TotalChargeRecovered | Identifies recovered total charges |
| DataUsageInvalid | Identifies invalid data usage records |
| ChurnDateMissing | Identifies missing churn date exceptions |

## Business Insights

### Customer Churn — 21.63%

865 out of 4,000 customers have churned, highlighting
the importance of customer retention strategies.

### Streaming Adoption — 46.63%

1,865 customers have subscribed to streaming add-on
services, indicating substantial demand for additional
digital services.

### Customer Support — 52.90%

2,095 out of 3,960 customers with available support
data raised at least one support ticket within the
last 90 days.

## Repository Structure

    Telecom-Customer-Data-Cleaning/
    |
    |-- 4-cleaning-starter.ipynb
    |-- zephyrlink_customers_raw.csv
    |-- zephyrlink_customers_clean.csv
    |-- Niharika_Negi_Cleaning_Log.pdf
    |-- README.md
    |-- .gitignore

## Project Deliverables

- [Data Cleaning Notebook](4-cleaning-starter.ipynb)
- [Raw Dataset](zephyrlink_customers_raw.csv)
- [Cleaned Dataset](zephyrlink_customers_clean.csv)
- [Cleaning and Validation Report](Niharika_Negi_Cleaning_Log.pdf)

## How to Run

1. Clone or download this repository.
2. Install the required Python libraries:

       pip install pandas numpy jupyter

3. Open the Jupyter Notebook.
4. Restart the kernel and run all cells.
5. The cleaned dataset will be generated automatically.

## Limitations

- Recovered billing values are estimates rather than
  independently confirmed amounts.
- Two churned customers have missing churn dates.
- Missing demographic and support ticket values were
  retained to avoid unsupported assumptions.
- Unresolved duplicate conflicts were handled using
  a consistent first-occurrence rule.
- The dataset is synthetic and intended for educational
  and analytical practice.

## Skills Demonstrated

- Data Cleaning and Preprocessing
- Exploratory Data Analysis
- Data Transformation
- Missing Value Treatment
- Duplicate Resolution
- Data Quality Management
- Rule-Based Validation
- Business Insight Generation
- Technical Documentation

## Conclusion

This project demonstrates a structured and reproducible
data cleaning workflow that transforms inconsistent
raw telecom customer data into a validated dataset
suitable for business intelligence, reporting, and
future analytical applications.

## Author

**Niharika Negi**

MCA — Artificial Intelligence & Machine Learning

Data Analytics | Machine Learning | Python | SQL | Power BI
