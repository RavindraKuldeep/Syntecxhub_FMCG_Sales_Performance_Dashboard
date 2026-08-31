<p align="center">
  <img src="4_Images/FMCG_Sales_Performance_Cover.png"
       alt="FMCG Sales Performance Dashboard"
       width="100%">
</p>

<h1 align="center">FMCG Sales Performance Dashboard</h1>

<p align="center">
  Interactive FMCG Sales & Profitability Analysis using Power BI
</p>

📌 Project Overview

This project analyzes FMCG sales data for the period 2023–2025 using Microsoft Power BI.

The objective is to understand sales performance across different time periods, regions, product categories, customer types, sales channels, and products.

The dashboard converts transactional FMCG sales data into clear and interactive business insights covering revenue, profit, orders, units sold, margins, growth, and product performance.

📊 Dataset Summary

Data Source: Kaggle – FMCG Sales & Profit Dataset

Analysis Period: 2023–2025

Data Type: Transaction-level FMCG sales data

Dashboard Tool: Microsoft Power BI

Total Revenue: $14.45M

Total Profit: $3.31M

Total Orders: 18.24K

Total Units Sold: 4M

Profit Margin: 22.90%

Sales Growth: 53.17%

Main Dataset Fields

The dataset contains fields related to:

Order ID and Order Date

Year, Quarter, Month and Month Name

Region, Country and City

Sales Person

Customer Type

Sales Channel

Promotion Type

Product Category

Brand and Product Name

SKU

Units Sold

Unit Price

Discount

Gross Sales

Marketing Spend

COGS

Logistics Cost

Net Revenue

Profit

Profit Margin

🛠️ Tools & Technologies Used

Power BI – Data cleaning, transformation, data modeling, DAX calculations, dashboard development and visualization

Power Query – Data preparation and transformation within Power BI

DAX – KPI and analytical measure creation

This project was developed using Power BI only. Python and SQL were not used in the project workflow.

🔄 Project Workflow

1. Data Import

The FMCG sales dataset was imported into Power BI from the CSV source file.

Source dataset:

1_Data/
└── fmcg_sales_marketing_profitability_2023_2025.csv

2. Data Cleaning & Transformation

The dataset was prepared inside Power BI using Power Query.

Key preparation activities included:

Data type validation

Date field handling

Checking sales and profitability fields

Preparing categorical fields for analysis

Creating a clean structure for dashboard reporting

3. Data Modeling & DAX

Power BI was used to create analytical measures for sales, profitability, orders, units, margins, growth, and efficiency metrics.

Key measures include:

Total Revenue

Total Profit

Total Orders

Total Units Sold

Profit Margin %

Sales Growth %

Average Order Value

Average Profit per Order

Average Discount %

Average Profit Margin %

Revenue per Unit

Profit per Unit

4. Power BI Dashboard

The project contains two interactive Power BI dashboard pages.

Dashboard pages:

Executive Sales Overview

Detailed Sales & Profitability Analysis

🎯 Key Business Objectives

Analyze monthly, quarterly and yearly sales performance

Track revenue and profit trends

Identify top-selling products

Identify high-profit products

Compare regional sales and profitability

Compare product categories

Analyze customer types

Evaluate sales channels

Understand sales growth and profitability

Monitor discount and unit-level performance

📈 Key Metrics Used

Executive Overview KPIs

Total Revenue: $14.45M

Total Profit: $3.31M

Total Orders: 18.24K

Total Units Sold: 4M

Profit Margin: 22.90%

Sales Growth: 53.17%

Detailed Analysis KPIs

Average Order Value: $792.21

Average Profit per Order: $181.41

Average Discount: 12.94%

Average Profit Margin: 19.87%

Revenue per Unit: $3.72

Profit per Unit: $0.85

🖥️ Dashboard Screenshots

1. Executive Sales Overview

<p align="center">
  <img src="4_Images/FMCG_Sales_Performance_Dashboard-1.png"
       alt="FMCG Sales Performance Dashboard - Executive Sales Overview"
       width="100%">
</p>

The Executive Sales Overview provides a high-level view of business performance through:

Monthly Sales Trend

Sales by Customer Type

Sales by Sales Channel

Sales by Region

Sales by Product Category

Top 10 Selling Products

2. Detailed Sales & Profitability Analysis

<p align="center">
  <img src="4_Images/FMCG_Sales_Performance_Dashboard-2.png"
       alt="FMCG Sales Performance Dashboard - Detailed Sales and Profitability Analysis"
       width="100%">
</p>

The Detailed Analysis page focuses on profitability and operational performance through:

Profit by Product Category

Sales by Product Category

Revenue by Sales Channel

Profit by Region

Regional Performance

Top 10 Products by Profit

It also provides interactive filters for:

Year

Region

Product Category

Customer Segment

📄 Dashboard Pages Explanation

Executive Sales Overview

This page is designed for quick management-level monitoring of FMCG sales performance.

It highlights overall KPIs and provides comparisons across:

Time

Customer Type

Sales Channel

Region

Product Category

Top-selling Products

Detailed Sales & Profitability Analysis

This page provides a deeper analysis of revenue and profitability.

It helps evaluate:

Which product categories generate the highest profit

Which regions contribute the most profit

How revenue is distributed across sales channels

Which products generate the highest profit

Regional sales and profitability performance

🔍 Key Insights

Total revenue reached $14.45M with total profit of $3.31M, indicating strong overall sales performance.

Sales growth was 53.17%, highlighting substantial growth across the analyzed period.

B2C sales represented approximately 76% of sales in the customer-type analysis, while B2B contributed approximately 24%.

Wholesale was the largest sales channel, followed by Distributor, Modern Trade and Online.

Beverages generated the highest sales among the product categories, followed by Personal Care.

Europe recorded the highest regional sales and profit contribution among the regions shown in the dashboard.

Top-selling and top-profit products were different analytical views, helping distinguish sales volume leaders from profitability leaders.

📁 Folder Structure

Syntecxhub_FMCG_Sales_Performance_Dashboard/
│
├── 1_Data/
│   └── fmcg_sales_marketing_profitability_2023_2025.csv
│
├── 2_PowerBI/
│   ├── FMCG_Sales_Performance_Dashboard.pbix
│   └── FMCG_Sales_Performance_Dashboard.pdf
│
├── 3_Documentation/
│   └── Project_Documentation.pdf
│
├── 4_Images/
│   ├── FMCG_Sales_Performance_Cover.png
│   ├── FMCG_Sales_Performance_Dashboard-1.png
│   └── FMCG_Sales_Performance_Dashboard-2.png
│
└── README.md

▶️ How to Use This Project

Download or clone this repository.

Open the Power BI file:

2_PowerBI/FMCG_Sales_Performance_Dashboard.pbix

If Power BI asks for the source file location, update the CSV path to:

1_Data/fmcg_sales_marketing_profitability_2023_2025.csv

Use the dashboard filters to explore sales performance by year, region, product category, customer segment and other available dimensions.

The PDF version is available for quick dashboard preview:

2_PowerBI/FMCG_Sales_Performance_Dashboard.pdf

🎓 Internship Context

This project was developed as part of the Syntecxhub Data Analysis Internship.

The project follows the internship requirement for a Sales Performance Dashboard, including:

Sales trend analysis

Product performance analysis

Region-wise comparison

Category-wise comparison

KPI creation

Interactive Power BI dashboard development

📌 Project Outcome

This project demonstrates the ability to transform FMCG transactional sales data into an interactive business intelligence dashboard using Power BI.

The final dashboard provides a consolidated view of:

Sales performance

Revenue

Profitability

Growth

Product performance

Regional performance

Customer types

Sales channels

It can be used as a portfolio project to demonstrate practical Power BI, data visualization, business analysis, and dashboard storytelling skills.

👨‍💻 Author

Ravindra Deo Kuldeep
Aspiring Data Analyst
GitHub: @RavindraKuldeep

⚠️ Disclaimer

This project is created for data analytics learning, internship, and portfolio demonstration purposes only. The analysis and dashboard are intended to demonstrate business intelligence and visualization skills.
