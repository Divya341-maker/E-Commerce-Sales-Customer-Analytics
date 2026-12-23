# 📊 E-Commerce Sales Analytics | End-to-End Data Analyst Project

## 📌 Project Overview

E-Commerce Sales Analytics is an end-to-end data analytics project developed to analyze online sales data and generate meaningful business insights using SQL, Python, and Power BI.

This project covers the complete data analytics lifecycle, including data inspection, data cleaning, SQL-based analysis, Python-based exploratory data analysis (EDA), and interactive dashboard development using Power BI.

The main objective is to understand sales trends, customer purchasing behavior, product performance, and business profitability to support data-driven decision-making.

## 🎯 Business Objectives

The project focuses on answering the following business questions:

- What are the total revenue, profit, and number of orders?
- Which product categories and brands generate the highest revenue?
- What are the monthly and seasonal sales trends?
- Which customer segments contribute the most to revenue?
- Which payment methods and marketing channels perform best?
- How does membership status influence customer purchasing behavior?
- Which products contribute the most to overall sales?

## 🛠️ Tools & Technologies

| Technology | Purpose |
|---|---|
| Microsoft Excel | Data inspection and initial validation |
| MySQL | SQL queries, data cleaning and analysis |
| Python | Data processing and analysis |
| Pandas | Data manipulation and cleaning |
| Matplotlib | Data visualization |
| Seaborn | Statistical visualization |
| Power BI | Interactive dashboards and reporting |

## 📂 Dataset Information

The project uses an e-commerce dataset containing approximately 30,000 transaction records.

The dataset includes:

- Customer information
- Product information
- Sales transactions
- Shipping details
- Payment information
- Membership information
- Marketing channels

### Important Columns

- Order_ID
- Customer_ID
- Order_Date
- Customer_Age
- Customer_Gender
- Country
- City
- Customer_Segment
- Membership_Status
- Product_Category
- Product_Subcategory
- Brand
- Quantity
- Order_Amount
- Profit_Amount
- Discount_Percent
- Shipping_Cost
- Payment_Method
- Traffic_Source
- Season
- Order_Status

## 🚀 Project Workflow

The project was completed through the following stages:

1. Raw Dataset Collection
2. Data Inspection and Validation using Excel
3. Data Cleaning and Analysis using MySQL
4. Data Processing and Feature Engineering using Python
5. Exploratory Data Analysis (EDA)
6. Data Modeling and DAX Calculations in Power BI
7. Interactive Dashboard Development
8. Business Insights and Reporting

## 🗄️ SQL Data Analysis

MySQL was used to import, validate, clean, and analyze the e-commerce dataset.

### Data Validation and Cleaning

- Imported the raw dataset into MySQL.
- Checked and handled duplicate records.
- Identified missing and NULL values.
- Verified data types and column formats.
- Converted order dates into DATE format.
- Checked numeric values and data consistency.

### Business Analysis

**Sales Analysis**
- Total Revenue
- Total Profit
- Total Orders
- Monthly Revenue
- Monthly Profit
- Yearly Revenue
- Seasonal Sales Performance

**Customer Analysis**
- Total Customers
- New and Returning Customers
- Customer Segmentation
- Membership Analysis
- Customer Demographics

**Product Analysis**
- Revenue by Product Category
- Profit by Product Category
- Top-Selling Products
- Brand Performance
- Quantity Sold
- Subcategory Analysis

**Payment and Shipping Analysis**
- Payment Method Performance
- Shipping Method Analysis
- Delivery Performance
- Order Status Distribution

## 📚 SQL Concepts Applied

- SELECT, WHERE and ORDER BY
- GROUP BY and HAVING
- Aggregate Functions
- CASE WHEN Statements
- Subqueries
- Window Functions
- Views
- Data Cleaning and Validation

## 🐍 Python Data Cleaning and Analysis

Python was used to process the cleaned dataset and perform further analysis.

To run the notebook against MySQL, set `ECOMMERCE_DB_PASSWORD` in your environment. The connection defaults to user `root`, host `localhost`, and database `ecommerce_db`; override these with `ECOMMERCE_DB_USER`, `ECOMMERCE_DB_HOST`, and `ECOMMERCE_DB_NAME` if needed.

### Tasks Performed

- Imported data using Pandas and SQLAlchemy.
- Checked and handled missing values.
- Removed duplicate records.
- Converted columns into appropriate data types.
- Performed data validation.
- Created age groups using feature engineering.
- Extracted month and year from order dates.
- Calculated profit margins.
- Prepared data for exploratory analysis.

## 📈 Exploratory Data Analysis (EDA)

Performed exploratory data analysis using Python libraries such as Matplotlib and Seaborn.

### Visualizations Created

- Customer Age Distribution
- Customer Gender Distribution
- Country and City Distribution
- Product Category Distribution
- Revenue by Product Category
- Profit by Product Category
- Monthly Revenue Trends
- Monthly Profit Trends
- Order Amount vs. Profit
- Correlation Heatmap
- Box Plots
- Scatter Plots

## 📊 Power BI Dashboard Development

Power BI was used to create an interactive dashboard to understand business performance through KPIs, charts, and filters.

### Data Modeling and DAX

- Imported the cleaned dataset into Power BI.
- Validated data types and column formats.
- Created calculated measures using DAX.
- Developed business KPIs.
- Organized data for interactive reporting.

### DAX Measures Created

**Sales Metrics**
- Total Revenue
- Total Profit
- Total Orders
- Total Quantity Sold
- Average Order Value
- Average Profit per Order

**Customer Metrics**
- Total Customers
- New Customers
- Returning Customers
- Platinum Members
- Average Customer Age
- Average Customer Lifetime Value

**Product Metrics**
- Total Products
- Total Categories
- Total Brands
- Average Product Rating
- Average Discount Percentage

### Power BI Features Used

- DAX Measures
- Calculated Columns
- KPI Cards
- Slicers and Filters
- Line Charts
- Bar Charts
- Column Charts
- Donut Charts
- Matrix and Table Visuals
- Navigation Buttons
- Reset Filter Button
- Custom Dashboard Formatting

## 📑 Dashboard Pages

The Power BI dashboard consists of four interactive pages.

### 1. Executive Summary
Provides an overview of business performance using key metrics such as revenue, profit, orders, and sales trends.

### 2. Sales Analysis
Analyzes sales performance across different time periods, product categories, brands, payment methods, and traffic sources.

### 3. Customer Analysis
Explores customer demographics, purchasing behavior, membership levels, and customer segmentation.

### 4. Product Analysis
Evaluates product performance based on revenue, profit, quantity sold, brands, and product subcategories.

## 💡 Key Business Insights

Based on the project analysis:

- Total revenue exceeded 11 million.
- Electronics was the highest-performing product category.
- Fashion contributed the highest quantity of products sold.
- Summer generated the highest seasonal revenue.
- Returning customers represented the largest customer segment.
- Standard membership had the highest customer count.
- Social Media was the top-performing traffic source.
- Laptops were the best-performing product subcategory.

## 📸 Dashboard Preview

### Executive Summary
![Executive Summary](Dashboard_Images/executive_summary.jpg)

### Sales Analysis
![Sales Analysis](Dashboard_Images/sales_analysis.jpg)

### Customer Analysis
![Customer Analysis](Dashboard_Images/customer_analysis.jpg)

### Product Analysis
![Product Analysis](Dashboard_Images/product_analysis.jpg)

## 🎥 Project Demonstration

[Click here to watch the Project Demonstration](https://github.com/user-attachments/assets/181e5c29-cb02-4a8f-bf6a-79eeec645327)

## 📁 Project Structure

```text
Ecommerce-Sales-Analytics/
│
├── Dataset/
│   ├── ecommerce_orders_raw_dataset.csv
│   └── Ecommerce_DB_Cleaned.csv
│
├── SQL/
│   └── ecommerce_db.sql
│
├── Python/
│   └── Ecommerce_DA.ipynb
│
├── Power BI/
│   ├── Ecommerce_Analysis.pbix
│   └── Ecommerce_Analysis.pdf
│
├── Dashboard_Images/
│   ├── executive_summary.jpg
│   ├── sales_analysis.jpg
│   ├── customer_analysis.jpg
│   └── product_analysis.jpg
│
├── README.md
└── requirements.txt
```

## 🎯 Skills Demonstrated

**SQL**
- SQL Queries
- Data Cleaning and Validation
- Business Analysis
- Aggregate Functions
- Window Functions
- Views and Subqueries

**Python**
- Python Programming
- Pandas
- Data Manipulation
- Data Cleaning
- Feature Engineering
- Exploratory Data Analysis

**Power BI**
- Data Modeling
- DAX Calculations
- Power Query
- Interactive Dashboards
- KPI Development
- Data Visualization
- Business Reporting

**Analytical Skills**
- Data Interpretation
- Identifying Business Trends
- Problem Solving
- Data-Driven Decision Making

## 🚀 Future Enhancements

- Sales Forecasting
- Customer Churn Analysis
- RFM Customer Segmentation
- Inventory Optimization
- Advanced Time Intelligence
- Drill-Through Reports

## 👩‍💻 Author

**Divya K S**

Electronics and Communication Engineering Graduate | Aspiring Data Analyst

Interested in transforming raw data into meaningful insights using SQL, Python, Excel, and Power BI.

---

⭐ If you find this project useful, don't forget to star the repository!