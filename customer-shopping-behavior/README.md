# 🛒 Customer Shopping Behavior Analysis

> Exploratory Data Analysis on 3,900 customer shopping records to uncover purchasing trends, seasonal preferences, and customer segmentation insights.

---

## 📌 Project Overview

This project analyzes a customer shopping behavior dataset containing **3,900 records** across **18 features** covering demographics, purchase details, behavioral metrics, and payment patterns.

The goal is to clean and prepare the data, engineer meaningful features, and derive actionable insights that could help businesses understand their customer base better.

---

## 📊 Dataset Summary

| Attribute | Details |
|---|---|
| **Records** | 3,900 customers |
| **Features** | 18 columns |
| **Categories** | Clothing, Footwear, Accessories, Outerwear |
| **Locations** | 50 US states |
| **Purchase Range** | $20 – $100 |
| **Rating Range** | 2.5 – 5.0 |

### Key Columns

| Column | Type | Description |
|---|---|---|
| `Customer ID` | int | Unique customer identifier |
| `Age` | int | Customer age (18–70) |
| `Gender` | str | Male / Female |
| `Item Purchased` | str | 25 unique items |
| `Category` | str | 4 product categories |
| `Purchase Amount (USD)` | int | Transaction amount |
| `Location` | str | 50 US states |
| `Season` | str | Spring, Summer, Fall, Winter |
| `Review Rating` | float | Customer satisfaction (2.5–5.0) |
| `Subscription Status` | str | Yes / No |
| `Shipping Type` | str | 6 shipping methods |
| `Payment Method` | str | 6 payment types |
| `Frequency of Purchases` | str | 7 frequency levels |

---

## 🔧 Analysis Workflow

```
Raw CSV Data
    │
    ▼
Data Loading (pandas.read_csv)
    │
    ▼
Initial Exploration (head, info, describe)
    │
    ▼
Missing Value Analysis (37 nulls in Review Rating)
    │
    ▼
Imputation (category-wise median for Review Rating)
    │
    ▼
Column Standardization (snake_case renaming)
    │
    ▼
Feature Engineering
    ├── age_group (quartile-based segmentation)
    └── purchase_frequency_days (label → numeric mapping)
    │
    ▼
Exploratory Data Analysis
```

---

## 🛠️ Data Cleaning & Feature Engineering

### 1. Missing Value Treatment
- **37 null values** found in `Review Rating` column
- Imputed using **category-wise median** to preserve category-level distribution
  ```python
  df['Review Rating'] = df.groupby('Category')['Review Rating'].transform(
      lambda x: x.fillna(x.median())
  )
  ```

### 2. Column Standardization
- Converted all column names to **lowercase with underscores**
- Renamed `purchase_amount_(usd)` → `purchase_amount` for cleaner access

### 3. Feature: `age_group`
Segmented customers into 4 groups using **quartile binning** (`pd.qcut`):

| Age Group | Age Range |
|---|---|
| Young Adult | 18 – 31 |
| Adult | 31 – 44 |
| Middle-aged | 44 – 57 |
| Senior | 57 – 70 |

### 4. Feature: `purchase_frequency_days`
Mapped purchase frequency labels to numeric day values:

| Frequency Label | Days |
|---|---|
| Weekly | 7 |
| Fortnightly / Bi-Weekly | 14 |
| Monthly | 30 |
| Quarterly / Every 3 Months | 90 |
| Annually | 365 |

---

## 📁 Files in This Project

| File | Description |
|---|---|
| `customer_shopping_analysis.ipynb` | Jupyter Notebook with complete analysis |
| `customer_shopping_behavior.csv` | Raw dataset (3,900 records) |
| `README.md` | This documentation file |

---

## 🚀 How to Run

```bash
# Navigate to project folder
cd customer-shopping-behavior

# Launch Jupyter Notebook
jupyter notebook customer_shopping_analysis.ipynb
```

### Requirements
```bash
pip install pandas numpy jupyter
```

---

## 🔑 Key Statistics

| Metric | Value |
|---|---|
| **Avg. Age** | 44 years |
| **Avg. Purchase Amount** | $59.76 |
| **Avg. Review Rating** | 3.75 / 5.0 |
| **Avg. Previous Purchases** | 25.35 |
| **Top Category** | Clothing (1,737 records, 44.5%) |
| **Top Gender** | Male (2,652 records, 68%) |
| **Top Season** | Spring (999 records, 25.6%) |
| **Top Payment Method** | PayPal (677 records) |
| **Top Shipping** | Free Shipping (675 records) |

---

## 📌 Status

✅ **Completed** — Data cleaning, feature engineering, and initial EDA are done.

---

<p align="center">
  <b>Part of <a href="../README.md">Data Analytics Projects</a> by Prathamesh</b>
</p>
