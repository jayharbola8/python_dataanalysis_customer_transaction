# 📊 Customer Transaction Data Analysis

## 📌 Project Overview
This project analyzes customer transactions by merging three datasets:

- **Customer** – Demographic information of customers  
- **Transaction** – Transactional data of customers  
- **Product Hierarchy** – Product details (Category, Sub-category, etc.)  

The goal is to **merge, clean, and analyze** these datasets to generate insights about customer behavior, product performance, and store sales.

---

## 🔑 Problem Statements & Solutions

### 1️⃣ Data Consolidation
- Merged all datasets into a single dataset named **`Customer_Final`**  
- Kept only customers who performed transactions (appropriate join applied)  

---

### 2️⃣ Summary Report on `Customer_Final`
- Column names and their datatypes  
- Top & Bottom 20 observations  
- Total number of rows  
- Missing values in each column  
- “Five-Number Summary” for continuous variables *(Min, Q1, Median, Q3, Max)*  
- Frequency tables for categorical variables  

---

### 3️⃣ Transaction Analysis
- Time period of available transaction data  
- Count of transactions with **negative total amounts**  

---

### 4️⃣ Product & Customer Insights
- Popular product categories among **Male vs Female** customers  
- **City code** with the maximum customers and its percentage share  
- **Store type** selling maximum products (by value & quantity)  
- Total amount earned from:  
  - "Electronics" & "Clothing" in **Flagship stores**  
  - "Electronics" category from **Male customers**  

---

### 5️⃣ Customer Behavior Analysis
- Customers with **>10 unique transactions** (excluding negatives)  
- For customers aged **25–35**:  
  - Total spend in **Electronics** & **Books** categories  
  - Total spend between **1st Jan 2014 – 1st Mar 2014**  

---

## ⚙️ Tech Stack
- **Python** → pandas, numpy, matplotlib, seaborn  
- **Jupyter Notebook** → for implementation & reporting  
---

