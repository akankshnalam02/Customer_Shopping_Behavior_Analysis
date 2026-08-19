<div align="center">

# 🛒 Customer Shopping Behavior Analysis

### *An end-to-end data analytics project uncovering spending patterns, customer segments,*
### *product preferences, and revenue trends from 3,900 purchase records*

<br/>

![Python](https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white)
![Pandas](https://img.shields.io/badge/Pandas-150458?style=for-the-badge&logo=pandas&logoColor=white)
![NumPy](https://img.shields.io/badge/NumPy-013243?style=for-the-badge&logo=numpy&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-316192?style=for-the-badge&logo=postgresql&logoColor=white)
![Power BI](https://img.shields.io/badge/Power_BI-F2C811?style=for-the-badge&logo=powerbi&logoColor=black)
![Jupyter](https://img.shields.io/badge/Jupyter-F37626?style=for-the-badge&logo=jupyter&logoColor=white)
![SQLAlchemy](https://img.shields.io/badge/SQLAlchemy-CC2927?style=for-the-badge&logo=sqlalchemy&logoColor=white)

<br/>

![Records](https://img.shields.io/badge/📦_Records-3%2C900-4A90D9?style=flat-square)
![Columns](https://img.shields.io/badge/📋_Columns-18-27AE60?style=flat-square)
![SQL Queries](https://img.shields.io/badge/🗄️_SQL_Queries-30%2B-E67E22?style=flat-square)
![Status](https://img.shields.io/badge/✅_Status-Completed-2ECC71?style=flat-square)

</div>

---

## 📌 Table of Contents

| # | Section |
|---|---------|
| 1 | [📊 Dashboard Preview](#-dashboard-preview) |
| 2 | [🔍 Project Overview](#-project-overview) |
| 3 | [📈 Key Metrics at a Glance](#-key-metrics-at-a-glance) |
| 4 | [🔄 Project Workflow](#-project-workflow) |
| 5 | [🗂️ Dataset](#️-dataset) |
| 6 | [🧹 Data Preparation](#-data-preparation) |
| 7 | [🗄️ SQL Analysis](#️-sql-analysis) |
| 8 | [📊 Power BI Dashboard](#-power-bi-dashboard) |
| 9 | [💡 Key Insights](#-key-insights) |
| 10 | [🛠️ Tech Stack](#️-tech-stack) |
| 11 | [📁 Project Structure](#-project-structure) |
| 12 | [🚀 Getting Started](#-getting-started) |

---

## 📊 Dashboard Preview

<div align="center">

<img src="images/dashboard_main.png" alt="Customer Behavior Dashboard — Full View" width="100%"/>

*Customer Behavior Dashboard — built in Power BI with interactive slicers*

</div>

---

## 🔍 Project Overview

This project performs a **full-cycle data analysis** on 3,900 retail customer transactions. Starting from raw CSV data, the pipeline covers Python-based cleaning and feature engineering, structured SQL querying in PostgreSQL, and an interactive Power BI dashboard — delivering actionable insights into customer behavior, spending, and segmentation.

> **Goal:** Turn raw transactional data into business-ready insights that guide decisions on subscriptions, discounts, product placement, and targeted marketing.

---

## 📈 Key Metrics at a Glance

<div align="center">

| Metric | Value |
|:---|:---:|
| 👥 Total Customers Analyzed | **3,900** |
| 💵 Average Purchase Amount | **$59.76** |
| ⭐ Average Review Rating | **3.75 / 5** |
| 📦 Product Categories | **4** (Clothing, Accessories, Footwear, Outerwear) |
| 🏆 Top Revenue Category | **Clothing (~$100K)** |
| 👶 Top Revenue Age Group | **Young Adults ($62,143)** |
| 🔔 Subscription Rate | **27% Subscribed · 73% Non-Subscribed** |
| 🏅 Largest Customer Segment | **Loyal (3,116 customers)** |
| 🚚 Avg Spend — Express Shipping | **$60.48** |
| 🚚 Avg Spend — Standard Shipping | **$58.46** |

</div>

---

## 🔄 Project Workflow

```mermaid
flowchart LR
    A[🗂️ Raw CSV Dataset\n3,900 Records · 18 Columns]:::data
    B[🐍 Python · Pandas\nCleaning & Feature Engineering]:::python
    C[🗄️ PostgreSQL\nLoaded via SQLAlchemy]:::sql
    D[📝 SQL Queries\n30+ Business Analyses]:::sql
    E[📊 Power BI\nInteractive Dashboard]:::bi

    A --> B --> C --> D --> E

    classDef data fill:#2C3E50,color:#fff,stroke:#1A252F
    classDef python fill:#3776AB,color:#fff,stroke:#2C5F8A
    classDef sql fill:#316192,color:#fff,stroke:#1A3A5C
    classDef bi fill:#F2C811,color:#1A1A1A,stroke:#C9A800
```

---

## 🗂️ Dataset

| Property | Detail |
|:---|:---|
| **Source File** | `customer_shopping_trend.csv` |
| **Total Records** | 3,900 rows |
| **Total Features** | 18 columns |
| **Missing Values** | 37 (in `Review Rating` column only) |

### Feature Groups

| Group | Columns |
|:---|:---|
| **Customer Demographics** | Customer ID, Age, Gender, Location |
| **Purchase Details** | Item Purchased, Category, Purchase Amount (USD), Season, Size, Color |
| **Shopping Behavior** | Frequency of Purchases, Previous Purchases, Discount Applied, Promo Code Used |
| **Feedback & Shipping** | Review Rating, Subscription Status, Shipping Type, Payment Method |

---

## 🧹 Data Preparation

All cleaning and feature engineering was performed in **Python using Pandas** inside a Jupyter Notebook.

### Steps

**1. Data Loading**
```python
import pandas as pd
df = pd.read_csv('data/customer_shopping_trend.csv')
```

**2. Initial Exploration**
```python
df.head()
df.info()
df.describe(include='all')
```

**3. Missing Value Treatment**
```python
# 37 nulls in Review Rating → imputed with category-wise median
df['Review Rating'] = df.groupby('Category')['Review Rating'] \
                        .transform(lambda x: x.fillna(x.median()))
```

**4. Column Standardization**
```python
df.columns = df.columns.str.lower().str.replace(' ', '_')
df.rename(columns={'purchase_amount_(usd)': 'purchase_amount'}, inplace=True)
```

**5. Feature Engineering — Age Group**
```python
df['age_group'] = pd.qcut(
    df['age'], q=4,
    labels=['Young Adult', 'Adult', 'Middle-aged', 'Senior']
)
```

**6. Feature Engineering — Purchase Frequency Days**
```python
frequency_mapping = {
    'Weekly': 7, 'Fortnightly': 14, 'Bi-Weekly': 14,
    'Monthly': 30, 'Quarterly': 90, 'Every 3 Months': 90, 'Annually': 365
}
df['purchase_frequency_days'] = df['frequency_of_purchases'].map(frequency_mapping)
```

**7. Data Consistency Check**
```python
# discount_applied and promo_code_used were 100% identical → drop redundant column
assert (df['discount_applied'] == df['promo_code_used']).all()
df.drop(columns=['promo_code_used'], inplace=True)
```

**8. PostgreSQL Integration**
```python
from sqlalchemy import create_engine
engine = create_engine('postgresql+psycopg2://postgres:password@localhost:5433/customer_behavior')
df.to_sql('customer', engine, if_exists='replace', index=False)
```

---

## 🗄️ SQL Analysis

The cleaned dataset was loaded into **PostgreSQL** and analyzed with **30+ business-focused SQL queries**.

<details>
<summary><b>📋 Click to expand — Full list of SQL analyses</b></summary>

<br/>

| # | Analysis | Technique |
|---|---|---|
| 1 | Revenue by Gender | `GROUP BY`, `SUM` |
| 2 | High-Spending Discount Users | Subquery, `AVG` |
| 3 | Top 5 Products by Rating | `GROUP BY`, `ORDER BY`, `LIMIT` |
| 4 | Shipping Type vs Avg Spend | `GROUP BY`, `ROUND`, `AVG` |
| 5 | Subscribers vs Non-Subscribers | `GROUP BY`, `COUNT`, `SUM` |
| 6 | Discount-Dependent Products | `GROUP BY`, `ROUND`, `CAST` |
| 7 | Customer Segmentation (New/Returning/Loyal) | `CASE WHEN` |
| 8 | Top 3 Products per Category | `RANK()`, Window Functions, CTE |
| 9 | Repeat Buyers & Subscription Correlation | `HAVING`, Subquery |
| 10 | Revenue by Age Group | `GROUP BY`, Feature Column |
| 11 | Revenue & Sales by Category | Aggregation, `ORDER BY` |
| 12–30+ | Extended cross-segment analyses | CTEs, `HAVING`, casting |

</details>

### SQL Techniques Used

```
✅ Aggregations (SUM, COUNT, AVG, ROUND)
✅ GROUP BY · HAVING
✅ CASE WHEN (Customer Segmentation)
✅ Subqueries
✅ CTEs (WITH clause)
✅ Window Functions (RANK() OVER PARTITION BY)
✅ PostgreSQL Casting (::NUMERIC, ::BIGINT)
✅ LIMIT · ORDER BY
```

### Sample Queries

<details>
<summary><b>🔍 Customer Segmentation using CASE WHEN</b></summary>

```sql
SELECT
    CASE
        WHEN previous_purchases = 0 THEN 'New'
        WHEN previous_purchases BETWEEN 1 AND 10 THEN 'Returning'
        ELSE 'Loyal'
    END AS customer_segment,
    COUNT(*) AS "Number of Customers"
FROM customer
GROUP BY customer_segment
ORDER BY "Number of Customers" DESC;
```

| Customer Segment | Number of Customers |
|:---:|:---:|
| Loyal | 3,116 |
| Returning | 701 |
| New | 83 |

</details>

<details>
<summary><b>🔍 Top 3 Products per Category using Window Function</b></summary>

```sql
WITH ranked AS (
    SELECT
        category,
        item_purchased,
        COUNT(*) AS total_orders,
        RANK() OVER (PARTITION BY category ORDER BY COUNT(*) DESC) AS item_rank
    FROM customer
    GROUP BY category, item_purchased
)
SELECT item_rank, category, item_purchased, total_orders
FROM ranked
WHERE item_rank <= 3
ORDER BY category, item_rank;
```

| Rank | Category | Item | Orders |
|:---:|:---|:---|:---:|
| 1 | Accessories | Jewelry | 171 |
| 1 | Clothing | Blouse | 171 |
| 1 | Footwear | Sandals | 160 |
| 1 | Outerwear | Jacket | 163 |

</details>

<details>
<summary><b>🔍 Revenue by Gender</b></summary>

```sql
SELECT gender, SUM(purchase_amount) AS revenue
FROM customer
GROUP BY gender
ORDER BY revenue DESC;
```

| Gender | Revenue (USD) |
|:---:|:---:|
| Male | 157,890 |
| Female | 75,191 |

</details>

---

## 📊 Power BI Dashboard

An **interactive dashboard** was built in Power BI with dynamic cross-filtering slicers for:
`Subscription Status` · `Gender` · `Category` · `Shipping Type`

### Figure 1 — Main Dashboard (All Categories)

<div align="center">
<img src="images/dashboard_main.png" alt="Main Dashboard" width="100%"/>
</div>

> 3.9K customers · $59.76 avg purchase · 3.75 avg rating | Clothing leads in revenue and sales volume

---

### Figure 2 — Filtered: Accessories Category

<div align="center">
<img src="images/dashboard_accessories.png" alt="Accessories Dashboard" width="100%"/>
</div>

> 1.24K customers · $59.84 avg purchase · 3.77 avg rating | Young Adults generate the highest revenue in this segment

---

### Figure 3 — Filtered: Footwear + Free Shipping

<div align="center">
<img src="images/dashboard_filtered.png" alt="Footwear Filtered Dashboard" width="100%"/>
</div>

> 122 customers · $59.70 avg purchase · 3.72 avg rating | Middle-aged customers lead revenue in this narrow segment

---

## 💡 Key Insights

<div align="center">

| # | Insight |
|:---:|:---|
| 📌 | **73%** of customers are **non-subscribers** — major growth opportunity |
| 📌 | **Clothing** generates the highest category revenue (~$100K) |
| 📌 | **Young Adults** contribute the highest revenue at **$62,143** |
| 📌 | **Loyal customers** (3,116) form 80% of the customer base |
| 📌 | **Hat** has the highest discount rate at **50%** — margin risk |
| 📌 | **Express shipping** users spend **$2 more** per transaction than Standard |
| 📌 | **839 discount users** still spent above the average purchase amount |
| 📌 | **Gloves** rank as the top-rated product at **3.86 / 5** |

</div>

### Business Recommendations

```
💼  Boost Subscriptions    → Promote exclusive perks to the 73% non-subscriber base
🎁  Loyalty Programs       → Reward Returning (701) customers to move them to Loyal
🏷️  Discount Policy        → Cap high discount rates (Hat 50%, Sneakers 49.66%)
📢  Product Positioning    → Feature top-rated & best-selling items in campaigns
🎯  Targeted Marketing     → Prioritize Young Adults and Middle-aged by spend data
🚀  Express Shipping Upsell → Promote faster shipping to lift average order values
```

---

## 🛠️ Tech Stack

<div align="center">

| Tool | Purpose |
|:---:|:---|
| ![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white) | Data cleaning, feature engineering, DB integration |
| ![Pandas](https://img.shields.io/badge/Pandas-150458?style=flat-square&logo=pandas&logoColor=white) | DataFrame operations, imputation, transformations |
| ![NumPy](https://img.shields.io/badge/NumPy-013243?style=flat-square&logo=numpy&logoColor=white) | Numerical support |
| ![PostgreSQL](https://img.shields.io/badge/PostgreSQL-316192?style=flat-square&logo=postgresql&logoColor=white) | Database storage and SQL analysis (30+ queries) |
| ![SQLAlchemy](https://img.shields.io/badge/SQLAlchemy-CC2927?style=flat-square&logo=sqlalchemy&logoColor=white) | Python-PostgreSQL ORM connection |
| ![Power BI](https://img.shields.io/badge/Power_BI-F2C811?style=flat-square&logo=powerbi&logoColor=black) | Interactive dashboard with slicers and KPIs |
| ![Jupyter](https://img.shields.io/badge/Jupyter-F37626?style=flat-square&logo=jupyter&logoColor=white) | Notebook environment for analysis |

</div>

---

## 📁 Project Structure

```text
Customer_Data_Analysis/
│
├── 📂 data/
│   └── customer_shopping_trend.csv          ← Raw dataset (3,900 rows)
│
├── 📂 docs/
│   ├── Business_Problem_Document.pdf        ← Problem statement
│   ├── Customer_Shopping_Behavior_Analysis.docx
│   └── Customer_Shopping_Behavior_Analysis.pdf
│
├── 📂 images/
│   ├── dashboard_main.png                   ← Full dashboard screenshot
│   ├── dashboard_accessories.png            ← Accessories filter view
│   └── dashboard_filtered.png              ← Footwear + Free Shipping view
│
├── 📂 notebooks/
│   └── Customer_Shopping_Behavior_Analysis.ipynb   ← Full EDA + cleaning + DB integration
│
├── 📂 powerbi/
│   └── customer_behavior_dashboard.pbix    ← Power BI dashboard file
│
├── 📂 sql/
│   └── customer_behavior_queries.sql       ← All 30+ SQL queries
│
└── README.md
```

---

## 🚀 Getting Started

### Prerequisites
```bash
pip install pandas numpy sqlalchemy psycopg2-binary jupyter
```

### Clone the Repository
```bash
git clone https://github.com/your-username/customer-shopping-behavior-analysis.git
cd customer-shopping-behavior-analysis
```

### Run the Notebook
```bash
jupyter notebook notebooks/Customer_Shopping_Behavior_Analysis.ipynb
```

### PostgreSQL Setup
```bash
# Create the database
psql -U postgres -c "CREATE DATABASE customer_behavior;"

# The notebook handles table creation via df.to_sql()
# Run all notebook cells — data loads automatically
```

### Run SQL Queries
```bash
psql -U postgres -d customer_behavior -f sql/customer_behavior_queries.sql
```

---

<div align="center">

---

### ⭐ If you found this project useful, give it a star!

*Built with 💙 using Python · PostgreSQL · Power BI*

</div>
