# Sales-Customer-Insights-Analysis
Sales and customer data analysis project using SQL and Power BI. Built a multi-table data model combining customers, orders, products, and sales to generate insights on revenue trends, customer behavior, and product performance. Developed a 3-page interactive dashboard for decision-making.


🟪 Sales & Customer Insights Analysis
📌 Project Overview

This project focuses on analyzing sales and customer data to generate actionable business insights. It simulates a real-world business scenario by working with a structured multi-table dataset.

The goal was to move beyond single-table analysis by building a relational data model and developing an interactive dashboard to support decision-making.


📊 Dataset Description

The dataset consists of four related tables:

🧑 Customers
Customer_ID
Customer_Name
Region
📦 Orders
Order_ID
Customer_ID
Product_ID
Order_Date
🛍 Products
Product_ID
Product_Name
Category
Price
💰 Sales
Order_ID
Quantity
Revenue
🔗 Relationships
Customers → Orders (Customer_ID)
Products → Orders (Product_ID)
Orders → Sales (Order_ID)
🛠 Tools Used
SQL
Joined multiple tables to create a unified dataset
Performed aggregations and business analysis
Extracted key metrics (revenue, trends, top performers)
Power BI
Built a multi-page interactive dashboard
Created relationships between tables
Designed visuals for business insights
Implemented slicers for interactivity


📈 Key Insights
Electronics emerged as the top revenue-generating category
Phones were the highest-performing product
Revenue distribution was balanced across all regions
Customer spending was spread across multiple individuals, reducing dependency risk
Sales peaked in April and declined in May, indicating possible seasonal trends


📊 Dashboard Structure

The Power BI dashboard consists of three pages:

🟪 Overview
Total Revenue, Orders, Quantity
Revenue by Category
Monthly Revenue Trend
Top Products
🟦 Customer Insights
Revenue by Region
Top Customers
Customer Segmentation
Customer-level table
🟩 Product Performance
Top Products by Revenue
Revenue by Category
Quantity vs Revenue (Scatter Plot)
Product-level table


🖼 Dashboard Preview

<img width="1277" height="716" alt="Product Performance" src="https://github.com/user-attachments/assets/359ea2a7-8765-4311-ac93-2d7598b902a7" />
<img width="1278" height="717" alt="Customer Insight" src="https://github.com/user-attachments/assets/a6175ffd-940d-4b13-8486-7d46ed28dec0" />
<img width="1267" height="713" alt="Overview" src="https://github.com/user-attachments/assets/8e135ca2-1984-47f6-9df4-2c4c0073357b" />


👤 Author

Oluwadamilola Oni
Data Analyst | Physiotherapist transitioning into Data Science
