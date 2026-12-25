# 🛒 Supermarket Sales Analysis & Visualization

**End-to-End Data Analytics Project using Python**

## 📌 Project Overview

This project focuses on analyzing supermarket sales data to understand sales performance, customer purchasing behavior, product categories, and revenue distribution.

It demonstrates an end-to-end Data Analytics workflow using Python, including data inspection, data cleaning, Exploratory Data Analysis (EDA), and data visualization.

The objective is to generate meaningful business insights that can help improve supermarket performance and decision-making.

## 🎯 Project Objectives

- Analyze overall supermarket sales and revenue.
- Identify the highest revenue-generating branch.
- Analyze sales performance across product categories.
- Understand customer purchasing behavior.
- Examine payment method preferences.

## 📂 Dataset Description

The dataset contains **1,000 records and 17 columns** of supermarket transactions.

| Column | Description |
|---|---|
| invoice_id | Unique invoice identification |
| branch | Supermarket branch |
| city | City location |
| customer_type | Member or Normal |
| gender_customer | Customer gender |
| product_line | Product category |
| unit_cost | Cost per unit |
| quantity | Number of products purchased |
| 5pct_markup | 5% markup amount |
| revenue | Total revenue |
| date | Transaction date |
| time | Transaction time |
| payment_method | Payment method |
| cogs | Cost of goods sold |
| gm_pct | Gross margin percentage |
| gross_income | Gross income |
| rating | Customer rating |

## 🛠️ Tools & Technologies

- **Python** – Programming language
- **Pandas** – Data manipulation and analysis
- **NumPy** – Numerical operations
- **Matplotlib** – Data visualization
- **Seaborn** – Statistical visualization
- **GitHub** – Project hosting and version control

## 🔍 Project Workflow

### 1. Data Loading and Inspection
- Imported the dataset using Pandas.
- Examined the first and last records.
- Checked dataset dimensions and column names.
- Reviewed data types and statistical summaries.

### 2. Data Cleaning and Preprocessing
- Checked missing values.
- Identified duplicate records.
- Converted date and time columns into appropriate data types.
- Checked unique values and potential outliers.

### 3. Exploratory Data Analysis (EDA)

Performed analysis on:

- Product Category Analysis
- Gender-wise Sales Analysis
- Customer Type Analysis
- Payment Method Analysis
- Daily Sales Trend Analysis
- Correlation Analysis
- Revenue Outlier Analysis

### 4. Data Visualization

Created visualizations using Matplotlib and Seaborn to identify sales patterns, compare revenue contributions, and understand customer behavior.

## 📊 Key Analysis & Findings

| Analysis | Key Finding |
|---|---|
| Branch Analysis | Branch C generated the highest revenue. |
| Product Analysis | Food and Beverages generated the highest revenue. |
| Gender Analysis | Female customers contributed more revenue than male customers. |
| Customer Type | Member customers contributed slightly more revenue. |
| Payment Analysis | E-wallet was the most frequently used payment method. |
| Daily Sales | 9 March 2019 recorded the highest daily revenue. |
| Customer Rating | Food and Beverages received the highest average rating. |
| Correlation | Quantity showed a strong positive correlation with revenue. |

## 💡 Business Insights

- Branch C demonstrates strong sales performance and can serve as a reference for other branches.
- Food and Beverages is the leading revenue-generating category.
- Customer purchasing patterns can help businesses develop targeted marketing strategies.
- Offering multiple payment options can improve customer convenience.
- Customer ratings can help identify opportunities to improve product and service quality.

## 📝 Final Conclusion

1. The analysis identifies Branch C and Food and Beverages as the highest revenue contributors, while E-wallet is the most popular payment method.

2. Customer purchasing patterns and sales trends provide useful insights that can help improve business strategies, increase revenue, and enhance customer satisfaction.

## 🚀 Future Scope

- Build an interactive sales dashboard using Power BI or Tableau.
- Perform advanced customer segmentation.
- Analyze monthly and seasonal sales patterns.
- Develop sales forecasting models.
- Generate automated business reports.

## ⚠️ Limitations

- The analysis is based on only 1,000 transactions from January to March 2019.
- External factors such as promotions, competition, and seasonal trends are not considered.

## 📌 Assumptions

- Each row represents one unique transaction, and the recorded data is assumed to be accurate.
- Customer ratings and payment details are assumed to reflect actual customer behavior.
