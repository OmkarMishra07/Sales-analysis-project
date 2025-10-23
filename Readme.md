# 📊 Regional Sales Analysis Dashboard

This project presents a **comprehensive regional sales performance analysis** using **Power BI** for visualization and **Python (Pandas)** for data cleaning and preprocessing.  
The goal is to uncover key insights about regional performance, customer trends, and product profitability from a multi-sheet sales dataset.

---

## 🧩 Project Overview

This analysis combines multiple data sources — including **Sales Orders**, **Customers**, **Products**, **Regions**, and **Budgets** — into a unified analytical model.

- **Data Cleaning:** Performed in Python using `pandas` and `numpy`
- **Visualization:** Developed an interactive dashboard in **Power BI**
- **Insights:** Identified top-performing regions, high-revenue products, and customer trends across sales channels

---

## ⚙️ Tech Stack

| Tool | Purpose |
|------|----------|
| **Python (Pandas, NumPy)** | Data Cleaning and Merging |
| **Power BI** | Data Visualization and Dashboard Design |
| **Excel** | Source Dataset |
| **Matplotlib / Seaborn** | Exploratory Data Analysis |

---

## 🧹 Data Cleaning Steps

Python script: [`Data_cleaning.py`](/Data_cleaning/Data_cleaning.py)

Key operations performed:
1. Loaded multiple sheets from the Excel dataset using `pandas.read_excel()`
2. Merged datasets (`Sales Orders`, `Customers`, `Products`, `Regions`, `Budgets`)
3. Removed duplicate and redundant columns (`_x`, `_y` suffixes)
4. Renamed columns to standardized lowercase format
5. Dropped unnecessary columns for better readability
6. Exported cleaned dataset to `data.csv` for Power BI ingestion

Example snippet:
```python
df = df.merge(df_customers, how='left', left_on='Customer Name Index', right_on='Customer Index')
df = df.merge(df_products, how='left', left_on='Product Description Index', right_on='Index')
df = df.drop(columns=[col for col in df.columns if col.endswith('_y')])
df = df.rename(columns=lambda x: x[:-2] if x.endswith('_x') else x)

📈 Power BI Dashboard

The final Power BI report (Sales_analytics.pbix) includes:

Regional Sales Breakdown

Revenue vs Budget Performance

Top Customers & Products

Geographical Heat Map

Channel-wise Sales Comparison

Dashboard Preview

### Overview
![Dashboard Overview](images/dashboard.jpg)

### Regional Sales Map
![Regional Map](images/regional.jpg)

### Top Performing Products
![Top Products](images/product insight.jpg)

##Budget
![Budget](images/budget.jpg)



🚀 How to Run
1️⃣ Clean the Data
python Data_cleaning.py

2️⃣ Open Power BI Report

Launch Power BI Desktop

Open Sales_analytics.pbix

Verify that the cleaned data.csv is correctly linked as a data source

💡 Insights Derived

The North-East region contributed the highest sales volume.

Product Bundles showed 15–20% higher profit margins.

Seasonal patterns indicated spikes during Q2 and Q4.

Customer loyalty was stronger in regions with multi-channel availability.

🏆 Key Learnings

Efficient handling of messy multi-sheet Excel data using Pandas merge operations.

Designing intuitive and interactive dashboards using Power BI visuals.

Integrating Python preprocessing with Power BI workflows for scalable reporting.

📧 Contact

Author: Omkar Mishra
Email: omkar794mishra@gmail.com
LinkedIn: https://www.linkedin.com/in/omkar-mishra-aa5084296/