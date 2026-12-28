# zepto-sql-data-analysis
SQL data cleaning and analysis of Zepto product data using PostgreSQL.
# Zepto SQL Data Analysis Project

## 📌 Project Overview

This project focuses on analyzing Zepto's e-commerce inventory data using PostgreSQL.

The objective is to simulate real-world data analyst activities, including database creation, data exploration, data cleaning, and business-driven analysis to understand product pricing, discounts, inventory, and stock availability.

## 📁 Dataset Overview

The dataset was sourced from Kaggle and contains product-level inventory information.

Each row represents a product SKU (Stock Keeping Unit).

### Dataset Columns

- `sku_id`: Unique product identifier.
- `name`: Product name.
- `category`: Product category.
- `mrp`: Maximum Retail Price.
- `discountPercent`: Discount percentage.
- `discountedSellingPrice`: Final selling price.
- `availableQuantity`: Available inventory quantity.
- `weightInGms`: Product weight in grams.
- `outOfStock`: Stock availability status.
- `quantity`: Number of units per package.

Dataset Source: [Kaggle – Zepto Inventory Dataset](https://www.kaggle.com/datasets/palvinder2006/zepto-inventory-dataset)

## 🛠️ Tools & Technologies

- PostgreSQL
- pgAdmin
- SQL
- CSV Dataset
- GitHub

## 🔄 Project Workflow

### 1. Database & Table Creation
- Created a PostgreSQL database table.
- Defined appropriate data types.
- Established SKU ID as the primary key.

### 2. Data Import
- Imported the CSV dataset into PostgreSQL using pgAdmin.

### 3. Exploratory Data Analysis (EDA)
- Counted total product records.
- Explored sample records.
- Checked missing values.
- Identified distinct product categories.
- Compared in-stock and out-of-stock products.
- Identified duplicate product names.

### 4. Data Cleaning
- Identified products with zero prices.
- Removed records with zero MRP.
- Converted prices from paise to rupees.

### 5. Business Analysis

Answered the following business questions:

1. What are the top 10 best-value products based on discount percentage?
2. Which high-MRP products are out of stock?
3. What is the estimated revenue for each category?
4. Which products have MRP greater than ₹500 and discounts below 10%?
5. Which five categories offer the highest average discounts?
6. What is the price per gram for products above 100 grams?
7. How can products be grouped into Low, Medium, and Bulk weight categories?
8. What is the total inventory weight per category?

## 💡 SQL Concepts Used

- SELECT and DISTINCT
- WHERE and ORDER BY
- GROUP BY and HAVING
- Aggregate Functions
- COUNT(), SUM(), AVG()
- CASE WHEN
- ROUND()
- DELETE and UPDATE
- LIMIT

## 📂 Repository Structure

```text
Zepto-SQL-Data-Analysis/
│
├── README.md
├── zepto_v22.csv
└── zepto_data_analaysis.sql
```

## ▶️ How to Run This Project

1. Download or clone this repository.
2. Create a database in PostgreSQL.
3. Create the `zepto` table using the SQL script.
4. Import `zepto_v22.csv` into the table.
5. Execute the SQL queries in pgAdmin or PostgreSQL.
6. Explore the results of the business analysis queries.

## 🎯 Conclusion

This project demonstrates practical SQL skills in data exploration, data cleaning, and business analysis using an e-commerce inventory dataset.
