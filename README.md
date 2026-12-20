# zepto-sql-project
End-to-end SQL data analytics project using PostgreSQL showcasing data exploration, data cleaning and data analysis on zepto dataset 

# Zepto Product & Inventory Data Analysis using SQL

## 1. Overview

This project focuses on analyzing Zepto's product and inventory dataset using **PostgreSQL**. The objective is to explore product details, clean raw data, and perform business-oriented analysis to extract meaningful insights.

The project involves writing SQL queries to understand product pricing, discount patterns, stock availability, estimated revenue, and inventory distribution across different product categories.

The analysis was documented in a PowerPoint presentation created using **Gamma**.

## 2. Dataset

The project uses a Zepto product dataset containing information about products, pricing, discounts, quantities, and inventory.

**Key Columns:**
- `sku_id` – Unique product identifier.
- `category` – Product category.
- `name` – Product name.
- `mrp` – Maximum Retail Price.
- `discountPercent` – Discount percentage.
- `availableQuantity` – Available stock quantity.
- `discountedSellingPrice` – Selling price after discount.
- `weightInGms` – Product weight in grams.
- `outOfStock` – Indicates product stock availability.
- `quantity` – Product quantity.

## 3. Tools & Technologies

- **PostgreSQL:** Database management and SQL query execution.
- **SQL:** Data exploration, cleaning, aggregation, and analysis.
- **Gamma:** Creating a PowerPoint presentation to communicate findings.

## 4. Project Steps

### Step 1: Data Exploration
- Examined the dataset structure and sample records.
- Counted total records.
- Identified missing or NULL values.
- Explored distinct product categories.
- Compared in-stock and out-of-stock products.
- Identified duplicate product names and multiple SKUs.

### Step 2: Data Cleaning
- Identified products with zero MRP or selling prices.
- Removed records with zero MRP.
- Converted product prices from paise to Indian Rupees.
- Verified updated pricing values.

### Step 3: Data Analysis
Performed SQL analysis to answer business-related questions:

1. Identified the top 10 products offering the highest discounts.
2. Found high-priced products that were out of stock.
3. Estimated revenue for each product category using selling price and available quantity.
4. Identified products with MRP above ₹500 and discounts below 10%.
5. Found the top 5 categories with the highest average discounts.
6. Calculated price per gram to identify value-for-money products weighing more than 100 grams.
7. Classified products into Low, Medium, and Bulk weight categories.
8. Calculated total inventory weight for each product category.

### Step 4: Presentation
- Organized the analysis and key findings.
- Created a PowerPoint presentation using Gamma.
- Presented the project workflow and business insights in a clear, structured format.

## 5. Results & Key Learnings

The project demonstrates how SQL can be used to transform raw product data into meaningful business insights.

Key outcomes include:
- Better understanding of product pricing and discount strategies.
- Identification of high-priced products that are unavailable in stock.
- Category-wise estimated revenue analysis.
- Identification of categories offering higher average discounts.
- Product value comparison using price-per-gram calculations.
- Analysis of inventory weight and stock distribution.

**Key SQL concepts demonstrated:**
- SELECT, WHERE, ORDER BY
- DISTINCT, GROUP BY, HAVING
- Aggregate Functions (COUNT, SUM, AVG)
- CASE Statements
- UPDATE and DELETE
- NULL value handling
- Data type handling and numeric calculations

## 6. How to Run

Follow these steps to run the project on your local system:

**Step 1: Install PostgreSQL**

Download and install PostgreSQL from:
https://www.postgresql.org/download/

**Step 2: Create a Database**

Open pgAdmin or PostgreSQL and create a new database.

**Step 3: Create the Table**

Execute the `CREATE TABLE` query provided in the SQL file to create the `zepto` table.

**Step 4: Import the Dataset**

Import the Zepto dataset into the `zepto` table, ensuring that the column names and data types match the table structure.

**Step 5: Execute SQL Queries**

Run the SQL queries in the following order:
1. Data Exploration
2. Data Cleaning
3. Data Analysis

**Step 6: Review the Results**

Execute individual queries to explore product-level and category-level insights.

## 7. Project Files

- `postgreSQL_queries_on_zepto_dataset.sql` – Contains table creation, data exploration, data cleaning, and analysis queries.
- `README.md` – Project documentation.
- `Presentation` – PowerPoint presentation created using Gamma.

## 8. Conclusion

This project provided practical experience in working with PostgreSQL and applying SQL to real-world business analysis scenarios. It strengthened my understanding of data exploration, data cleaning, aggregation, and extracting actionable insights from structured datasets.

