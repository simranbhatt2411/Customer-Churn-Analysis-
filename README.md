# Customer Churn Prediction & Retention Analysis
### Python EDA Project

## Overview
Analysis of 50K+ customer records from a telecom dataset to identify key churn 
drivers and provide actionable retention insights. The project covers data 
cleaning, exploratory data analysis, and visualization using Python.

## Tools & Technologies
Python | Pandas | NumPy | Seaborn | Matplotlib | Jupyter Notebook

## Dataset
- **Source:** Kaggle
- **Size:** 50,000+ records
- **Key Features:** CustomerID, Gender, SeniorCitizen, Tenure, 
  Contract Type, TotalCharges, Churn Status

## Data Cleaning
- Replaced blank TotalCharges entries and converted to float
- Removed duplicates using CustomerID
- Converted SeniorCitizen binary values to Yes/No labels

## Key Findings
- **26.54%** overall churn rate across all customers
- Senior citizens churn at **42–45%** vs 23–25% for younger customers
- Month-to-month contract customers churn at **40–45%**
- Customers with tenure under 2 months have the highest churn rate
- Gender has minimal impact on churn behavior
- Top 3 churn drivers: **contract type, tenure, and senior citizen status**

## Files Included
- `TCA.ipynb` — Jupyter Notebook with full analysis
- `Customer Churn.csv` — Dataset
- `README.md` — Project documentation

## How to Run
1. Clone the repo and navigate to the folder
2. Install dependencies: `pip install numpy pandas seaborn matplotlib`
3. Open and run `TCA.ipynb` in Jupyter Notebook

## Author
**Simran Bhatt**
Aspiring Data Analyst | SQL | Power BI | Python | Business Analytics
[LinkedIn](https://www.linkedin.com/in/simran-bhatt-a7b5b6239/) |
[Portfolio](https://simran024.netlify.app)
