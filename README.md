# 🚲 Bike Sales Analysis | SQL Project

**A SQL-based analysis of bike customers, product sales, and profitability using MySQL.**

## 📌 Project Overview

The objective of this project is to analyze customer information and product sales data to understand customer characteristics, evaluate product performance, and identify profitable product categories.

Using SQL, I explored customer demographics, email information, annual income, product costs, sales, and profitability to answer 10 business-related questions.

## 🎯 Business Objectives

- Understand customer characteristics and demographics.
- Identify customer groups based on occupation and education.
- Extract useful information from customer email addresses.
- Calculate total product sales, costs, and gross profit.
- Compare profitability across product subcategories.
- Generate insights to support data-driven business decisions.

## 🗂️ Data Modeling

This project uses two tables:

### 1. Customers Table

Contains customer-related information.

Key columns:
- FirstName
- LastName
- EmailAddress
- Occupation
- EducationLevel
- AnnualIncome

### 2. Products Table

Contains product-related information.

Key columns:
- ProductSubcategoryKey
- ProductPrice
- ProductCost

**Note:** Each query uses a single table independently. No JOIN operations were required in this project.

## 🛠️ Tools & Technologies

- **MySQL** – SQL querying and data analysis
- **MySQL Workbench** – Query execution and result visualization

## 🔍 SQL Concepts Covered

| SQL Concept | Application |
|---|---|
| SELECT & WHERE | Retrieving and filtering records |
| LIKE | Pattern matching in customer names |
| AND / OR | Applying multiple conditions |
| LEFT / RIGHT | Extracting email usernames and domains |
| LOCATE / LENGTH | Finding character positions and string lengths |
| MIN | Finding minimum and second-lowest income |
| Subqueries | Comparing values against aggregated results |
| SUM | Calculating sales, cost and profit |
| CAST / ROUND | Formatting numerical results |
| GROUP BY | Summarizing product performance |
| COUNT | Counting customers |
| HAVING | Filtering aggregated results |
| AVG / ABS | Calculating average product profitability |

## 📊 Business Questions & Analysis

**Q1. Customer Name Pattern Matching**

Find customers whose first names contain the letters 'an'.

**Q2. Last Name Pattern Matching**

Find customers whose last names match the pattern A followed by any two characters and E.

**Q3. Customer Segmentation**

Identify customers who are professionals and have either a Bachelor's or Graduate Degree.

**Q4. Email Username Extraction**

Extract the username from customer email addresses using LEFT() and LOCATE().

**Q5. Email Domain Extraction**

Extract the domain name from customer email addresses using RIGHT(), LENGTH(), and LOCATE().

**Q6. Second-Lowest Annual Income**

Find the second-lowest annual income using a subquery.

**Q7. Overall Product Profitability**

Calculate total product price, total product cost, and gross profit.

**Q8. Product Subcategory Performance**

Calculate total sales, total profit, and total cost for each product subcategory.

**Q9. Customer Occupation Analysis**

Identify occupations with more than 100 customers holding a Bachelor's degree.

**Q10. Average Product Profitability**

Find product subcategories with average profit greater than 100, along with average product cost and price.

## 📈 Key Findings

Some important results from the analysis:

- **196** Professional customers have a Bachelor's degree.
- Total product price: **209,330.15**
- Total product cost: **121,202.68**
- Total gross profit: **88,127.47**
- Gross profit represents approximately **42%** of total product price.
- Product subcategory 2 generated total sales of **65,774.45** and total profit of **25,644.02**.

## 💡 Business Insights

1. Customer segmentation can help businesses understand their customer base and improve targeted marketing.
2. Email extraction helps organize customer information for further analysis.
3. Product profitability analysis helps identify product categories contributing to business revenue.
4. Aggregated sales and profit metrics provide useful information for business planning and decision-making.

## 📂 Project Presentation

The PowerPoint presentation includes all 10 business questions, SQL query screenshots, query explanations, and corresponding output screenshots.

**Project:** Bike Sales Analysis – SQL Project

## 👩‍💻 Author

**Bharti Saini**
LinkedIn: linkedin.com/in/bharti-saini-a318bb2b2
GitHub: github.com/BhartiSaini7


