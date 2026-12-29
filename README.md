# 🛍️ Customer Shopping Behavior Analysis

An end-to-end Data Analytics project that analyzes 3,900 customer purchase records to identify shopping patterns, spending trends, customer segments, and product preferences using Python, PostgreSQL, SQL, Excel, and Power BI.

![Customer Shopping Behavior Dashboard](Customer_shopping_behavior_analysis.png)

## 📌 Project Overview

The objective of this project is to understand customer shopping behavior and generate actionable business insights that can help retail businesses improve customer engagement, optimize marketing strategies, and strengthen customer loyalty.

The project follows an end-to-end data analytics workflow, starting with data cleaning and transformation, followed by SQL-based business analysis and interactive dashboard development in Power BI.

## 🎯 Business Objectives

- Understand customer purchasing and spending patterns.
- Analyze revenue across customer demographics and product categories.
- Identify loyal, returning, and new customers.
- Evaluate the impact of discounts and subscriptions on purchasing behavior.
- Identify top-performing and highly rated products.
- Provide data-driven business recommendations.

## 🛠️ Tools & Technologies

| Tool | Purpose |
|---|---|
| Python | Data cleaning and feature engineering |
| Pandas & NumPy | Data manipulation and transformation |
| PostgreSQL | Database management |
| SQL | Business analysis and querying |
| Microsoft Excel | Data inspection and transformation |
| Power BI | Interactive dashboard development |
| pgAdmin 4 | SQL query execution and database management |

## 📂 Dataset Overview

- **Total Records:** 3,900
- **Total Columns:** 18
- **Domain:** Retail / E-commerce

The dataset contains:

- Customer demographics: Age, Gender, Location and Subscription Status.
- Purchase information: Product, Category, Purchase Amount and Season.
- Shopping behavior: Discounts, Previous Purchases and Purchase Frequency.
- Customer feedback: Review Ratings.
- Order information: Shipping Type and Payment Method.

## 🔄 Project Workflow

### 1. Data Cleaning & Preparation (Python)

- Imported the dataset using Pandas.
- Explored the dataset using `info()`, `describe()` and other statistical methods.
- Identified and handled 37 missing values in the Review Rating column using category-wise median imputation.
- Standardized column names using snake_case.
- Created additional features:
  - `age_group`
  - `purchase_frequency_days`
- Checked data consistency and removed redundant columns.

### 2. Database Integration (PostgreSQL)

- Connected Python with PostgreSQL.
- Loaded the cleaned dataset into a PostgreSQL database.
- Prepared structured data for business-focused SQL analysis.

### 3. Business Analysis Using SQL

Performed 10 SQL analyses to answer important business questions:

1. Revenue comparison between male and female customers.
2. Identification of high-spending customers using discounts.
3. Top 5 products based on average customer ratings.
4. Average purchase amount comparison by shipping type.
5. Spending and revenue comparison between subscribers and non-subscribers.
6. Products with the highest percentage of discounted purchases.
7. Customer segmentation into New, Returning and Loyal customers.
8. Top 3 most purchased products within each category.
9. Subscription behavior among repeat buyers.
10. Revenue contribution by age group.

**SQL Concepts Used:**
- GROUP BY and ORDER BY
- Aggregate Functions
- CASE WHEN
- Subqueries
- Common Table Expressions (CTEs)
- Window Functions
- Filtering and Data Aggregation

### 4. Power BI Dashboard

Developed an interactive Customer Behavior Dashboard to visualize important business metrics and customer trends.

**Key Performance Indicators:**
- Total Customers: 3.9K
- Average Purchase Amount: $59.76
- Average Review Rating: 3.75

**Dashboard Visualizations:**
- Customer distribution by subscription status.
- Revenue by product category.
- Sales by product category.
- Revenue by age group.
- Sales by age group.

**Interactive Features:**
- Subscription Status Slicer.
- Gender Slicer.
- Category Slicer.
- Shipping Type Slicer.

## 📊 Key Business Findings

- Identified 3,116 loyal customers, 701 returning customers and 83 new customers based on purchase history.
- Found that non-subscribers contributed higher total revenue than subscribers in the analyzed dataset.
- Identified Gloves, Sandals and Boots among the five highest-rated products.
- Found that Express Shipping had a higher average purchase amount than Standard Shipping.
- Identified products with high discount usage, including Hats and Sneakers.
- Analyzed revenue contributions across four customer age groups.

## 💡 Business Recommendations

- Introduce exclusive subscription benefits to encourage more customers to subscribe.
- Develop customer loyalty programs to retain repeat buyers.
- Review discount strategies to balance sales and profitability.
- Promote highly rated and frequently purchased products.
- Use customer segmentation for more targeted marketing campaigns.


## 🚀 Project Outcome

This project demonstrates an end-to-end data analytics workflow, including data cleaning, feature engineering, database integration, SQL-based business analysis, and interactive Power BI dashboard development.

It highlights how raw customer shopping data can be transformed into meaningful insights to support business decision-making.
