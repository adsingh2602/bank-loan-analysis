📊 Bank Loan Data Analysis
📌 Project Overview

This project performs Exploratory Data Analysis (EDA) on a bank loan dataset to uncover patterns related to loan defaults, income, loan amounts, and borrower characteristics.
The analysis helps in understanding risk factors and provides business insights that can be useful for financial institutions.

⚙️ Tech Stack

Python (pandas, numpy, matplotlib, seaborn)

Jupyter Notebook for analysis

Power BI for dashboard visualization

📂 Repository Structure
📁 Bank-Loan-Analysis
│── 📄 Bank Loan Data Analysis.ipynb    # Jupyter Notebook with full EDA  
│── 📄 Bank_loan_dashboard.pbix         # Power BI Dashboard  
│── 📄 bank_loan_data.csv               # Dataset (not uploaded if confidential)  
│── 📄 README.md                        # Project documentation  

🔍 Steps Performed
1. Data Preprocessing

Removed duplicates

Handled missing values (median for numerical, mode for categorical)

Feature Engineering:

Default_Flag: Binary flag (1 = Default, 0 = Non-Default)

DTI (Debt-to-Income Ratio) = loan_amnt / annual_inc

2. Exploratory Data Analysis (EDA)

Loan Amount Distribution

Interest Rate Distribution

Default Rate by Loan Grade

Default Rate by Loan Purpose

Income vs Loan Amount (Default vs Non-Default)

Default Rate by Loan Term

3. Business Insights

Loan defaults are highest in lower grades (subprime borrowers).

Small business loans have the highest default rates.

Borrowers with longer terms (60 months) default more than 36-month borrowers.

Lower income borrowers with high loan amounts tend to default more.

📊 Power BI Dashboard

Loan Portfolio Overview

Default Rate by Loan Grade & Purpose

Loan Amount vs Income Analysis

Interactive Filters for Term, Purpose, and Grade

🚀 How to Run
🔹 Jupyter Notebook

Clone the repository

Install dependencies

pip install pandas numpy matplotlib seaborn


Run the notebook

jupyter notebook "Bank Loan Data Analysis.ipynb"

🔹 Power BI

Open Bank_loan_dashboard.pbix in Power BI Desktop

Explore the dashboard using interactive filters

📈 Future Scope

Add Machine Learning models to predict loan default probability

Deploy interactive dashboard using Streamlit/Power BI Service

Perform time-series analysis on loan performance over years

