# Customer Churn Analysis

## Project Overview
This project analyzes customer churn patterns using the Telco Customer Churn dataset (7,043 customer records).  
The notebook performs data cleaning, exploratory data analysis (EDA), and visual analysis to identify the major reasons customers leave.

## Files
- `churn_analysis.ipynb` - Jupyter notebook containing cleaning + EDA
- `README.md` - Project documentation
- `BUSINESS_SUMMARY.md` - Executive summary with findings and recommendations

## Dataset Columns
Typical fields used in the analysis:
- Customer demographics: gender, senior citizen, partner, dependents
- Account info: tenure, contract, payment method
- Services: phone, internet, streaming, tech support, security, backup
- Charges: monthly charges, total charges
- Target: churn

## Data Preparation Steps
1. Standardized column names to lowercase
2. Converted `TotalCharges` to numeric
3. Replaced blank charge values with 0
4. Checked duplicate customer IDs
5. Rounded numeric charge values

## Analysis Performed
The notebook visualizes churn across:
- Overall churn rate
- Gender
- Senior citizens
- Tenure
- Contract type
- Payment method
- Add-on services (security, backup, tech support, streaming, etc.)

## Main Insights
- Month-to-month contracts show the highest churn.
- New customers / low-tenure customers churn more often.
- Customers without security or tech support churn more.
- Electronic check users often show higher churn risk.
- Gender has limited effect on churn.

## Business Value
This project helps telecom businesses reduce churn through targeted retention campaigns, pricing optimization, and service bundling.

## Tools Used
- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Jupyter Notebook
