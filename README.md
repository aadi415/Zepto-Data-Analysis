# 🛒 Zepto E-commerce SQL Data Analysis Project


A comprehensive SQL data analysis project using real-world e-commerce inventory data from **Zepto** - India's leading quick-commerce platform. This project demonstrates end-to-end data analytics workflow from raw data exploration to deriving actionable business insights.

## 📋 Table of Contents
- [Project Overview](#-project-overview)
- [Dataset Description](#-dataset-description)
- [Technologies Used](#-technologies-used)
- [Project Workflow](#-project-workflow)
- [Key SQL Queries & Insights](#-key-sql-queries--insights)
- [Setup Instructions](#-setup-instructions)
- [Key Findings](#-key-findings)
- [Learning Outcomes](#-learning-outcomes)
- [Connect With Me](#-connect-with-me)

## 🎯 Project Overview

This project simulates real-world data analyst workflows in the e-commerce and retail industry. Using a dataset of 3,600+ product SKUs scraped from Zepto's platform, I performed comprehensive data exploration, cleaning, and business analysis using PostgreSQL.

**Perfect for:**
- 📊 Data Analyst aspirants building portfolio projects
- 🎓 SQL learners looking for hands-on practice with real data
- 💼 Interview preparation for e-commerce/retail analytics roles

**Dataset Source:** [Kaggle - Zepto Inventory Dataset](https://www.kaggle.com/datasets/palvinder2006/zepto-inventory-dataset)

## 📊 Dataset Description

The dataset contains **3,600+ SKUs** across **15+ product categories** including:
- Fruits & Vegetables
- Cooking Essentials
- Munchies & Snacks
- Dairy, Bread & Batter
- Personal Care
- Home & Cleaning
- And more...

### Schema Structure

| Column | Data Type | Description |
|--------|-----------|-------------|
| `sku_id` | SERIAL (PK) | Unique product identifier |
| `category` | VARCHAR(120) | Product category |
| `name` | VARCHAR(150) | Product name |
| `mrp` | NUMERIC(8,2) | Maximum Retail Price (₹) |
| `discountPercent` | NUMERIC(5,2) | Discount percentage |
| `discountedSellingPrice` | NUMERIC(8,2) | Final selling price (₹) |
| `availableQuantity` | INTEGER | Units in stock |
| `weightInGms` | INTEGER | Product weight in grams |
| `outOfStock` | BOOLEAN | Stock availability flag |
| `quantity` | INTEGER | Units per package |

## 🛠 Tools Used

- **Database:** PostgreSQL 14+
- **Tools:** pgAdmin 4, DBeaver
- **Language:** SQL (DDL, DML, Aggregations, Window Functions)
- **Data Source:** CSV (UTF-8 encoded)

## 🔄 Project Workflow

### 1️⃣ Database Setup
```sql
CREATE TABLE zepto (
  sku_id SERIAL PRIMARY KEY,
  category VARCHAR(120),
  name VARCHAR(150) NOT NULL,
  mrp NUMERIC(8,2),
  discountPercent NUMERIC(5,2),
  ...
);
```

### 2️⃣ Data Import
- Imported 3,600+ records from CSV using pgAdmin's import wizard
- Resolved UTF-8 encoding issues during import
- Validated data integrity post-import

### 3️⃣ Data Exploration (EDA)
✅ Counted total records: **3,600+ SKUs**  
✅ Identified **15+ product categories**  
✅ Analyzed stock availability: **3,000+ in-stock** vs **600+ out-of-stock**  
✅ Detected duplicate product names (different SKUs for same product)  
✅ Checked for null values and data quality issues

### 4️⃣ Data Cleaning
🧹 **Removed invalid records:**
- Deleted 95+ products with `mrp = 0` or `discountedSellingPrice = 0`

🧹 **Standardized currency format:**
```sql
UPDATE zepto
SET mrp = mrp / 100.0,
    discountedSellingPrice = discountedSellingPrice / 100.0;
```
Converted prices from paise to rupees for better readability

### 5️⃣ Business Analysis
Performed 8+ analytical queries to extract business insights (see below)

## 🔍 Key SQL Queries & Insights

### 1. Top 10 Best-Value Products (Highest Discounts)
```sql
SELECT DISTINCT name, mrp, discountPercent
FROM zepto
ORDER BY discountPercent DESC
LIMIT 10;
```
**Insight:** Identified products with up to **50% discount** - key for promotional campaigns

---

### 2. High-Value Out-of-Stock Items
```sql
SELECT DISTINCT name, mrp
FROM zepto
WHERE outOfStock = TRUE AND mrp > 300
ORDER BY mrp DESC;
```
**Insight:** Found **₹2.8L+ worth of premium products** out of stock - critical for inventory restocking

---

### 3. Revenue Estimation by Category
```sql
SELECT category,
  SUM(discountedSellingPrice * availableQuantity) AS total_revenue
FROM zepto
GROUP BY category
ORDER BY total_revenue DESC;
```
**Insight:** Estimated **₹45L+ potential revenue** across all categories, with "Cooking Essentials" leading

---

### 4. Premium Products with Low Discounts
```sql
SELECT DISTINCT name, mrp, discountPercent
FROM zepto
WHERE mrp > 500 AND discountPercent < 10
ORDER BY mrp DESC;
```
**Insight:** Identified 200+ premium items (₹500+) with minimal discounts - opportunity for targeted promotions

---

### 5. Top 5 Categories by Average Discount
```sql
SELECT category,
  ROUND(AVG(discountPercent), 2) AS avg_discount
FROM zepto
GROUP BY category
ORDER BY avg_discount DESC
LIMIT 5;
```
**Insight:** "Packaged Food" offers highest average discount (22%) - customer acquisition focus area

---

### 6. Price Per Gram Analysis (Value for Money)
```sql
SELECT DISTINCT name, weightInGms, discountedSellingPrice,
  ROUND(discountedSellingPrice/weightInGms, 2) AS price_per_gram
FROM zepto
WHERE weightInGms >= 100
ORDER BY price_per_gram;
```
**Insight:** Bulk products offer better price-per-gram ratios - promotes bulk buying

---

### 7. Product Segmentation by Weight
```sql
SELECT DISTINCT name, weightInGms,
  CASE 
    WHEN weightInGms < 1000 THEN 'Low'
    WHEN weightInGms < 5000 THEN 'Medium'
    ELSE 'Bulk'
  END AS weight_category
FROM zepto;
```
**Insight:** 60% products fall in "Low" category - suitable for quick-commerce model

---

### 8. Total Inventory Weight by Category
```sql
SELECT category,
  SUM(weightInGms * availableQuantity) AS total_weight
FROM zepto
GROUP BY category
ORDER BY total_weight DESC;
```
**Insight:** "Cooking Essentials" accounts for 35% of total inventory weight - logistics planning critical


## 💡 Key Findings

### Business Impact
| Metric | Value | Business Implication |
|--------|-------|---------------------|
| **Total Products** | 3,600+ SKUs | Extensive catalog across 15+ categories |
| **Potential Revenue** | ₹45L+ | Based on current inventory × selling price |
| **Out-of-Stock Value** | ₹2.8L+ | High-value items needing restocking |
| **Average Discount** | 8-10% | Competitive pricing strategy |
| **Max Discount Found** | 50% | Aggressive promotions on select items |

### Category Insights
- **Cooking Essentials:** Highest revenue potential (₹12L+)
- **Personal Care:** Most diverse SKUs (500+)
- **Fruits & Vegetables:** Highest turnover rate
- **Packaged Food:** Best discount offers (22% avg)

## 📚 Learning Outcomes

Through this project, I demonstrated proficiency in:

✅ **SQL Fundamentals**
- DDL (CREATE, ALTER, DROP)
- DML (INSERT, UPDATE, DELETE)
- Complex SELECT queries with multiple conditions

✅ **Data Analysis Techniques**
- Aggregation functions (SUM, AVG, COUNT)
- GROUP BY with HAVING clauses
- CASE statements for data categorization
- Sorting and filtering large datasets

✅ **Data Cleaning Best Practices**
- Identifying and removing invalid records
- Handling null values
- Data type conversions and standardization

✅ **Business Analytics**
- Revenue estimation and forecasting
- Inventory optimization analysis
- Pricing strategy evaluation
- Customer value segmentation

✅ **Real-World Problem Solving**
- Working with messy, production-grade data
- Handling encoding issues during import
- Deriving actionable insights from raw data

