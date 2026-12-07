# Indian-Banking-Transaction-Analysis-Dashboard

# 🏦 Indian Banking Transactions Analysis

##  Project Overview

The **Indian Banking Transactions Analysis** project focuses on analyzing banking transaction data to understand customer transaction behaviour, identify financial trends, evaluate transaction performance, and investigate potential fraudulent activities.

The project uses Python for data cleaning and Exploratory Data Analysis (EDA), MySQL for SQL-based business analysis, and Power BI for interactive data visualization.

The primary goal is to transform raw banking transaction data into meaningful business insights that can support data-driven decision-making.

## Project Objectives

- Analyze banking transaction patterns and trends.
- Understand customer banking behaviour.
- Identify the most frequently used transaction methods.
- Perform state-wise transaction analysis.
- Evaluate successful, failed, pending, and reversed transactions.
- Analyze debit and credit transaction patterns.
- Investigate fraudulent transaction patterns.
- Develop interactive dashboards for business reporting.

## Dataset Information

**Dataset:** Indian Banking Transactions

- Total Records: 550,000
- Total Columns: 20
- Unique Customers: 79,916
- Transaction Period: January 2019 – January 2024

### Dataset Features

| Column | Description |
|---|---|
| transaction_id | Unique transaction identifier |
| customer_id | Customer identifier |
| transaction_date | Date of transaction |
| transaction_time | Time of transaction |
| account_type | Customer account category |
| transaction_type | Type of banking transaction |
| transaction_amount | Amount transferred |
| transaction_direction | Debit or credit |
| account_balance | Available account balance |
| merchant_category | Merchant classification |
| state | Customer's state |
| credit_score | Customer credit score |
| has_loan | Loan availability indicator |
| loan_type | Type of loan |
| emi_amount | EMI amount |
| transaction_status | Transaction processing status |
| channel | Banking transaction channel |
| kyc_status | KYC verification status |
| is_fraud | Fraud indicator |
| transaction_hour | Hour of transaction |

##  Technologies Used

| Technology | Purpose |
|---|---|
| Python | Data analysis and preprocessing |
| Pandas | Data manipulation |
| NumPy | Numerical operations |
| Matplotlib | Data visualization |
| Seaborn | Statistical visualization |
| MySQL | Database management and SQL analysis |
| Power BI | Interactive dashboards |
| Git & GitHub | Version control and project documentation |

##  Project Workflow

### 1. Data Understanding
- Loaded the banking transaction dataset.
- Inspected dataset dimensions and column names.
- Analyzed data types and statistical summaries.
- Identified numerical and categorical variables.

### 2. Data Cleaning Using Python
- Checked missing values and duplicate records.
- Investigated missing values in the `loan_type` column.
- Applied conditional imputation:
  - `Not Applicable` for customers without loans.
  - `Unknown` for customers with loans but missing loan information.
- Converted date columns into appropriate formats.
- Validated numerical and categorical columns.
- Exported the cleaned dataset into CSV format.

### 3. Exploratory Data Analysis (EDA)

Performed analysis to identify:

- Transaction type distribution.
- Debit vs. credit transaction patterns.
- State-wise transaction values.
- Average transaction amounts.
- Transaction status distribution.
- Customer account type distribution.
- Banking channel preferences.
- Fraud vs. non-fraud transaction patterns.
- Transaction amount distribution.

### 4. SQL Business Analysis Using MySQL

- Created a MySQL database.
- Designed the banking transactions table.
- Imported the cleaned CSV dataset.
- Verified imported records and column structures.
- Checked missing values and duplicate transaction IDs.
- Performed business analysis using SQL queries.

**SQL concepts covered:**
- SELECT and WHERE
- ORDER BY and LIMIT
- GROUP BY and HAVING
- Aggregate functions (SUM, AVG, COUNT)
- CASE statements
- Subqueries
- Common Table Expressions (CTEs)
- Window functions

### 5. Power BI Dashboard Development

Planned dashboard sections:

**Dashboard 1 – Banking Transaction Overview**
- Total transaction value
- Total transaction count
- Average transaction amount
- Transaction status analysis
- Monthly transaction trends
- Debit vs. credit analysis

**Dashboard 2 – Customer and Geographical Analysis**
- Customer account distribution
- State-wise transaction analysis
- Merchant category analysis
- Banking channel preferences

**Dashboard 3 – Fraud Detection Analysis**
- Total fraud-labelled transactions
- Fraud percentage
- Fraud by transaction type
- Fraud by state
- Fraud by banking channel
- Fraud by transaction hour

##  Key Business Questions

1. Which states contribute the highest transaction value?
2. Which transaction types are most frequently used?
3. What is the average transaction amount?
4. Which banking channels are most popular?
5. What percentage of transactions are successful?
6. Which account types are most common?
7. Which states have the highest fraud rates?
8. What patterns can be observed in fraudulent transactions?
9. How does transaction activity change over time?
10. Which transaction methods have higher failure rates?

##  Machine Learning – Future Enhancement

As an advanced extension, this project can include a fraud detection classification model.

**Target Variable:** `is_fraud`

Potential algorithms:
- Logistic Regression
- Decision Tree Classifier
- Random Forest Classifier
- K-Nearest Neighbors (KNN)
- XGBoost

Model evaluation metrics:
- Accuracy
- Precision
- Recall
- F1-score
- Confusion Matrix
- ROC-AUC

Since fraud-labelled transactions are relatively rare, special attention will be given to class imbalance and fraud recall.
