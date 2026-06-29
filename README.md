# Data Analytics Projects Portfolio

Welcome to my portfolio! Here you will find end-to-end data analytics projects showing data cleaning, exploratory analysis, machine learning modeling, and business intelligence (BI) dashboard reporting.

## 👋 About Me
I'm **Prathamesh**, a Data Analyst focused on turning raw data into interactive, insightful reports using **Python, SQL, and Power BI/Tableau**.

*   **Languages:** Python (Pandas, NumPy, Matplotlib, Seaborn, Scikit-learn), SQL
*   **BI Tools:** Power BI, Tableau, Excel
*   **Databases:** PostgreSQL, MySQL

---

## 🗂️ Project Repository Structure

*   `customer-shopping-behavior/` - **[Completed]** Customer demographic & behavior analysis (Python, Pandas, Jupyter)
*   `credit-risk-loan-default/` - **[Upcoming]** Classification models to predict credit risk (Scikit-learn, XGBoost)
*   `rest-api-etl-powerbi/` - **[Upcoming]** ETL pipeline automation & dashboard (APIs, Power BI)
*   `sql-business-intelligence/` - **[Upcoming]** SQL query analysis & BI dashboards (SQL, CTEs, Window Functions)

---

## 📊 Projects Portfolio

### 1. Customer Shopping Behavior Analysis (Completed)
*   **Business Goal:** Analyze 3,900 customer shopping records to uncover trends, seasonal preferences, and shopping demographics.
*   **Dataset:** 3,900 records, 18 features (Age, Location, Category, Review Rating, frequency, etc.)
*   **Key Work Done:**
    *   **Data Cleaning:** Imputed 37 missing ratings using category-wise median values.
    *   **Normalization:** Standardized all columns to `snake_case`.
    *   **Feature Engineering:** Created `age_group` (Young Adult, Adult, Middle-aged, Senior) and converted frequency strings to numeric days (`purchase_frequency_days`).
    *   **Key Insights:** 68% male shoppers; average purchase amount of $59.76; Clothing is the top category (44.5%).
*   **Folder:** [`customer-shopping-behavior/`](./customer-shopping-behavior/)

### 2. Credit Risk & Loan Default Model (Upcoming)
*   **Goal:** Build a binary classification model (Logistic Regression, Random Forest, XGBoost) to identify high-risk loan borrowers.
*   **Key Work:** Feature engineering (Debt-to-Income, Credit Utilization) and model evaluation (ROC-AUC, Precision, Recall).
*   **Folder:** [`credit-risk-loan-default/`](./credit-risk-loan-default/)

### 3. REST API ETL Pipeline & Power BI Dashboard (Upcoming)
*   **Goal:** Automated pipeline extracting live API data, transforming/cleaning it in Python, and updating Power BI dashboards.
*   **Folder:** [`rest-api-etl-powerbi/`](./rest-api-etl-powerbi/)

### 4. SQL Business Intelligence Reporting (Upcoming)
*   **Goal:** Build advanced SQL queries (CTEs, Window Functions, Stored Procedures) on a relational schema, connected to Power BI/Tableau for live business reporting.
*   **Folder:** [`sql-business-intelligence/`](./sql-business-intelligence/)

---

## 🚀 Getting Started

```bash
# 1. Clone this repository
git clone https://github.com/parth3567/Data_Analytics_projects.git
cd Data_Analytics_projects

# 2. Install dependencies
pip install pandas numpy matplotlib seaborn scikit-learn jupyter requests

# 3. Open notebook
cd customer-shopping-behavior
jupyter notebook customer_shopping_analysis.ipynb
```
