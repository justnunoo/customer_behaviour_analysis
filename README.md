# 📊 Customer Shopping Behavior – Data Analytics Project

## 📌 Overview

This project analyzes customer shopping behavior using transactional data to uncover insights about customer segments, spending patterns, product preferences, and subscription behavior.

The project demonstrates an end-to-end data analytics workflow, covering:

* Data exploration and cleaning in Python
* SQL analysis using relational databases
* Business intelligence reporting using Power BI
* Business reporting and presentation using Gamma

The goal is to support data-driven business decisions through clear analysis and visualization.

---

## 🗂️ Dataset

The dataset contains customer transaction records with information such as:

* Customer demographics (age, gender, location, subscription status)
* Purchase details (item, category, color, size, season, amount)
* Shopping behavior (discount usage, previous purchases, review ratings, shipping type)

**Dataset size**

* Rows: ~3,900
* Columns: 18

---

## 🛠️ Tools & Technologies

* **Python** (Pandas, NumPy, Matplotlib / Seaborn)
* **Jupyter Notebook**
* **PostgreSQL / MySQL / SQL Server**
* **Power BI**
* **Gamma** (presentation and reporting)
* **Git & GitHub**

---

## 🔍 Project Steps

### 1. Data Loading & Exploration (Python)

* Loaded the dataset using Pandas
* Performed initial inspection using:

  * `info()`
  * `describe()`
  * missing value checks
* Explored distributions and relationships between key variables

---

### 2. Data Cleaning & Feature Engineering

* Handled missing values in review ratings using category-based medians
* Standardized column names for readability
* Created new features such as:

  * age groups
  * customer purchase frequency segments
* Removed redundant or inconsistent columns
* Validated data consistency

---

### 3. Database Integration

* Loaded the cleaned dataset into a relational database
* Performed structured analysis using SQL in:

  * PostgreSQL
  * MySQL
  * SQL Server

---

### 4. SQL Analysis

Key business questions answered using SQL:

* Revenue comparison by gender
* Subscriber vs non-subscriber spending
* High-spending customers who still use discounts
* Top-rated products by category
* Most purchased products per category
* Shipping type comparison (standard vs express)
* Discount-dependent products
* Customer segmentation based on purchase history
* Repeat buyers and subscription relationship
* Revenue contribution by age group

---

## 📊 Power BI Dashboard

An interactive Power BI dashboard was created to visualize:

* Revenue and purchase trends
* Product and category performance
* Customer segments
* Subscription and discount behavior
* Age group and shipping preferences

The dashboard is designed for business users to quickly explore key KPIs and trends.

---

## 📈 Results & Insights

Some high-level insights from the analysis include:

* Certain age groups and customer segments contribute a higher share of revenue
* Subscribers show different spending behavior compared to non-subscribers
* A small group of products drives a large share of high ratings and repeat purchases
* Discount usage varies significantly by product category
* Repeat buyers are more likely to subscribe

---

## 📝 Business Report & Presentation

* A structured business report was created summarizing:

  * methodology
  * key findings
  * visual insights
  * recommendations
* A professional presentation was prepared using **Gamma** to communicate results to non-technical stakeholders.

---

## ▶️ How to Run the Project

### 1. Clone the repository

```bash
git clone <your-repository-url>
```

---

### 2. Create a Python environment and install dependencies

```bash
pip install pandas numpy matplotlib seaborn sqlalchemy psycopg2
```

---

### 3. Run the notebook

Open the Jupyter notebook and run:

```bash
Customer shopping behavior DEA.ipynb
```

This notebook performs:

* data loading
* cleaning
* feature engineering
* export of the cleaned dataset to the database

---

### 4. Set up the database

* Create a database in PostgreSQL, MySQL, or SQL Server
* Load the cleaned dataset into a table
* Run the provided SQL queries to reproduce the analysis

---

### 5. Open the Power BI file

* Connect Power BI to the database
* Refresh the data
* Explore the dashboard

---

## 👤 Author

**Justice Samuel Nunoo**
Data & Analytics / Computing & Applied Data Science
GitHub: [https://github.com/justnunoo](https://github.com/justnunoo)
Portfolio: [https://jsn-my-portfolio.vercel.app/](https://jsn-my-portfolio.vercel.app/)

---
