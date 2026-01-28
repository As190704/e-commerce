📦 E-Commerce Sales Analysis
📌 Project Overview

This project analyzes an online retail dataset containing over 800,000 cleaned e-commerce transactions to uncover sales trends, customer behavior patterns, and revenue optimization opportunities.
The analysis applies industry-standard analytics techniques to generate actionable business insights.

🎯 Objectives

Analyze monthly and seasonal sales trends

Understand customer purchasing behavior

Segment customers using RFM analysis

Calculate Customer Lifetime Value (CLV)

Perform cohort-based retention analysis

Provide data-driven business recommendations

📂 Dataset

Source: Online Retail Dataset (UCI Machine Learning Repository / Kaggle)

Records: 1,067,371 raw transactions

Cleaned Records: 805,549 transactions

Features: Invoice details, products, quantities, prices, customers, and dates

🛠️ Tools & Technologies

Python: Pandas, NumPy

Visualization: Matplotlib, Seaborn

Dashboarding: Tableau / Power BI

Storage: Pickle files for processed data

Environment: Jupyter Notebook

🧪 Project Workflow
1️⃣ Data Cleaning & Preparation

Removed cancelled orders and invalid transactions

Handled missing customer identifiers

Converted data types and engineered revenue features

2️⃣ Exploratory Data Analysis (EDA)

Business KPIs (Revenue, Customers, Orders, AOV)

Monthly and seasonal revenue trends

Revenue concentration analysis (80/20 rule)

3️⃣ Product Performance Analysis

Identified top-selling and top-revenue products

Analyzed product-level revenue contribution

4️⃣ Customer Segmentation (RFM)

Segmented customers based on Recency, Frequency, and Monetary value

Identified high-value and at-risk customer segments

5️⃣ Customer Lifetime Value (CLV)

Calculated long-term customer value

Combined CLV with RFM segments to prioritize customers

6️⃣ Cohort Analysis

Analyzed customer retention over time

Identified early churn patterns and loyal cohorts

📊 Key Insights

Total revenue generated: £17.7M

Strong seasonality observed, with November as the highest-performing month

Top 20% of customers contribute ~77% of total revenue

1,738 Champion customers generate nearly 9× higher CLV than other segments

Customers returning after the first month show high long-term retention

💡 Business Recommendations

Prioritize retention strategies for Champion and Loyal customers

Launch re-engagement campaigns for At-Risk customers

Plan inventory and marketing around seasonal peaks (especially November)

Bundle low-performing products with best sellers to increase AOV

📁 Project Structure
ecommerce-sales-analysis/
│
├── data/
│   ├── raw/
│   └── processed/
│       ├── df_clean.pkl
│       ├── rfm_clv.pkl
│       └── cohort_retention.pkl
│
├── notebooks/
│   └── 01_data_cleaning.ipynb
│
├── dashboards/
│   └── ecommerce_dashboard.pbix / tableau.twb
│
├── reports/
│   └── executive_summary.pdf
│
└── README.md

🚀 How to Run

Clone the repository

Install required Python libraries

Open Jupyter Notebook

Load processed pickle files for fast analysis

📌 Author

Ashutosh Jha
B.Tech CSE | Data Analytics & Python
📍 Delhi, India

✅ Status

✔ Completed – Portfolio Ready

🔥 This README alone makes your GitHub look serious and professional.
