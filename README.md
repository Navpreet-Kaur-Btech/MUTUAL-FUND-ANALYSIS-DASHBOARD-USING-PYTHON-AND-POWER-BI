# MUTUAL-FUND-ANALYSIS-DASHBOARD-USING-PYTHON-AND-POWER-BI
# 📊 Mutual Fund Analysis Using Pandas, Python and Power BI

**Project By: Navpreet Kaur**

---
 http://127.0.0.1:8502
## 📌 Project Overview

The **Mutual Fund Analysis Project** is a data analytics project developed using Python, Pandas, Excel and Microsoft Power BI. The main objective of this project is to analyze mutual fund schemes, understand their performance, compare investment returns and identify funds based on risk and return parameters.

This project uses data cleaning, data preprocessing, statistical analysis and interactive visualization to convert raw mutual fund data into meaningful insights.

## 🎯 Project Objectives

- Analyze different mutual fund schemes.
- Clean and preprocess mutual fund datasets using Python.
- Calculate and compare investment returns.
- Analyze expense ratios and risk levels.
- Identify top-performing mutual fund schemes.
- Compare Equity, Debt and Hybrid funds.
- Analyze SIP and Lumpsum investment options.
- Create an interactive Power BI dashboard.
- Present meaningful financial insights through visualizations.

## 🛠️ Technologies Used

| Technology | Purpose |
|---|---|
| Python | Data analysis and processing |
| Pandas | Data cleaning and manipulation |
| NumPy | Numerical calculations |
| Matplotlib | Data visualization |
| Seaborn | Statistical visualization |
| Excel | Data organization and validation |
| Power BI | Interactive dashboard |
| Jupyter Notebook | Python development |

## 📂 Project Structure

```text
Mutual-Fund-Analysis/
│
├── Dataset/
│   └── mutual_fund_data.csv
│
├── Python/
│   └── mutual_fund_analysis.ipynb
│
├── PowerBI/
│   └── Mutual_Fund_Dashboard.pbix
│
├── Output/
│   ├── cleaned_data.csv
│   └── top_30_mutual_funds.xlsx
│
├── Images/
│   └── dashboard_preview.png
│
├── requirements.txt
│
└── README.md
```

## 🐍 Python Implementation

### 1. Import Libraries

```python
import pandas as pd
import numpy as np
import matplotlib.pyplot as plt
import seaborn as sns
```

### 2. Load Dataset

```python
df = pd.read_csv("Dataset/mutual_fund_data.csv")

print(df.head())
print(df.shape)
print(df.info())
```

### 3. Data Cleaning

```python
# Check missing values
print(df.isnull().sum())

# Remove duplicate records
df = df.drop_duplicates()

# Display dataset information
print(df.describe(include="all"))
```

### 4. Data Analysis

```python
# Calculate statistical information
print(df.describe())

# Check missing values
print(df.isnull().sum())

# Display column names
print(df.columns.tolist())
```

### 5. Top Performing Mutual Funds

The top-performing funds can be identified by comparing return percentages and expense ratios after preparing the dataset.

```python
# Replace these column names with the actual
# column names available in your dataset.

df["3Y_Return"] = pd.to_numeric(
    df["3Y_Return"], errors="coerce"
)

df["Expense_Ratio"] = pd.to_numeric(
    df["Expense_Ratio"], errors="coerce"
)

top_funds = df.sort_values(
    by="3Y_Return",
    ascending=False
).head(30)

print(top_funds)
```

## 📈 Power BI Dashboard

The Power BI dashboard provides an interactive view of mutual fund performance.

### Dashboard Features

- Total Assets Under Management (AUM)
- Mutual Fund Category Analysis
- Equity, Debt and Hybrid Fund Comparison
- One-Year and Three-Year Returns
- Expense Ratio Analysis
- Top Performing Mutual Fund Schemes
- AMC Performance Comparison
- SIP vs Lumpsum Analysis
- Risk and Return Comparison
- Interactive Filters and Slicers

## 📊 Expected Project Outcomes

1. Better understanding of mutual fund performance.
2. Identification of high-return mutual fund schemes.
3. Comparison of different investment categories.
4. Analysis of fund expenses and risk.
5. Improved financial data visualization.
6. Easy interpretation of investment-related information.

## ⚙️ Installation and Execution

### Step 1: Install Python Libraries

```bash
pip install pandas numpy matplotlib seaborn openpyxl jupyter
```

### Step 2: Open Jupyter Notebook

```bash
jupyter notebook
```

### Step 3: Load the Dataset

Place the mutual fund CSV dataset inside the Dataset folder.

### Step 4: Execute Python Code

Run the notebook cells in sequence to clean, process and analyze the dataset.

### Step 5: Create Power BI Dashboard

Import the processed dataset into Power BI Desktop and create interactive charts, KPIs and filters.

## 🔍 Conclusion

The Mutual Fund Analysis project demonstrates how Python, Pandas and Power BI can be used together to analyze financial data and generate useful insights.

Through data cleaning, statistical analysis and visualization, the project helps understand mutual fund performance, investment returns, expense ratios and risk factors.

This project provides practical knowledge of data analytics and business intelligence while demonstrating the importance of data-driven financial analysis.

**Note:** This project is developed for educational and analytical purposes only. The analysis does not guarantee future mutual fund returns and should not be considered financial investment advice.

---

## 👩‍💻 Author

**Navpreet Kaur**

**Project Title:** Mutual Fund Analysis Using Pandas, Python and Power BI


