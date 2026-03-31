# 📊 Business Performance & Growth Analysis

 🚀 Project Overview

This project delivers a complete **end-to-end business analytics pipeline** using the Kaggle Superstore dataset.

It transforms raw transactional data into **actionable insights** that help businesses improve **profitability, customer retention, and strategic decision-making**.


🎯 Business Objectives

* Analyze **sales vs profit performance**
* Identify **high-revenue but low-profit areas**
* Evaluate **discount impact on margins**
* Understand **customer behavior patterns**
* Perform **RFM-based customer segmentation**
* Support **data-driven growth strategies**


🧱 Project Structure
Business-Performance-Analysis/
│
├── data/
│   |── processed/
│   |    ├── cleaned_sales.csv
│   |    ├── feature_engineered_sales.csv
│   |    ├── rfm_customer_segments.csv
│   |    └── sales_with_rfm.csv
│   ├── raw/
│   │   └── supers_sales.csv
│   
│
├── notebooks/
│   ├── 01_data_cleaning.ipynb
│   ├── 02_feature_engineering.ipynb
│   ├── 03_rfm_analysis.ipynb
│   ├── 04_business_analysis.ipynb
│   └── 05_auto_report.ipynb  
│
|
│
├── reports/
│   └── auto_generated_report.md  
├── README.md
└── requirements.txt
|
|---dashboards/
│   └── powerbi_dashboard.pbix
|


🛠️ Tools & Technologies

* Python (Pandas, NumPy)
* Data Visualization (Matplotlib, Seaborn)
* Power BI (Dashboarding)
* Jupyter Notebook
* RFM Analysis

🔄 Workflow

1. Data Cleaning

* Standardized column names and formats
* Handled missing/inconsistent data

2. Feature Engineering

* Created KPIs: Profit Margin, AOV, Delivery Time
* Extracted time-based features

3. RFM Segmentation

* Classified customers into:

  * High Value
  * Loyal
  * At-Risk
  * Lost

4. Business Analysis

* Sales vs Profit trends
* Category & regional performance
* Discount impact analysis


📊 Key Insights (Data-Driven)

* High discount levels (>30%) significantly reduce average profit
* Certain categories generate **high revenue but low profitability**
* Top customer segments contribute the majority of revenue
* Some regions show strong sales but weak profit margins


🤖 Automated Reporting

A Python-based system automatically generates business reports:

📄 Output: `reports/auto_generated_report.md`

This ensures:

* Reproducibility
* Consistency
* Real-time insight generation


📈 Dashboard

Power BI dashboard includes:

* KPI tracking (Sales, Profit, Margin)
* Trend analysis
* Regional & category breakdown
* Customer segmentation


💡 Recommendations

* Reduce excessive discounting
* Focus on high-margin products
* Retain high-value customers
* Improve logistics in weak regions


📌 Conclusion

This project demonstrates how data analytics can move beyond reporting to enable **strategic business decisions**.


👤 Author

**Pallavi Nishikanta Mohapatra**
CSE (AI & ML)
