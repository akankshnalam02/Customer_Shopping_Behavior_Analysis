\# Customer Shopping Behavior Analysis



\## Overview



An end-to-end data analytics project analyzing 3,900 customer purchase records to uncover spending patterns, customer segments, product preferences, subscription behavior, discount usage, and revenue trends.



\## Project Workflow



Customer Dataset

→ Python Data Cleaning \& Feature Engineering

→ PostgreSQL

→ SQL Business Analysis

→ Power BI Dashboard



\## Dataset



\- 3,900 customer purchase records

\- 18 original columns

\- Customer demographics, purchase details, shopping behavior, ratings, discounts, subscriptions, and shipping information



\## Data Preparation



Python and Pandas were used for:



\- Data loading and exploratory analysis

\- Missing-value detection and treatment

\- Column standardization

\- Age-group feature engineering

\- Purchase-frequency conversion

\- Data consistency checks

\- PostgreSQL integration



37 missing review-rating values were identified and imputed using category-wise median ratings.



\## PostgreSQL \& SQL Analysis



The cleaned dataset was loaded into PostgreSQL and analyzed using 30+ business-focused SQL queries.



Analysis included:



\- Revenue by gender

\- High-spending discount users

\- Top-rated products

\- Shipping type comparison

\- Subscriber vs non-subscriber behavior

\- Discount rates by product

\- Customer segmentation

\- Top products within each category

\- Repeat buyers and subscriptions

\- Revenue by age group

\- Revenue and sales comparisons across categories



SQL techniques used:



\- Aggregations

\- GROUP BY

\- HAVING

\- CASE

\- Subqueries

\- CTEs

\- Window functions

\- PostgreSQL casting and functions



\## Power BI Dashboard



The interactive Power BI dashboard includes:



\- Customer count

\- Average purchase amount

\- Average review rating

\- Revenue by category

\- Sales by category

\- Revenue by age group

\- Sales by age group

\- Subscription analysis

\- Interactive slicers for:

&#x20; - Subscription Status

&#x20; - Gender

&#x20; - Category

&#x20; - Shipping Type



\## Key Insights



\- 3.9K customers were analyzed

\- Average purchase amount: $59.76

\- Average review rating: 3.75

\- 73% of customers were non-subscribers

\- Clothing generated the highest category revenue

\- Young Adults contributed the highest revenue among age groups

\- Loyal customers formed the largest customer segment



\## Dashboard Preview



\### Main Dashboard



!\[Customer Behavior Dashboard](images/dashboard\_main.png)



\### Accessories Filter



!\[Accessories Dashboard](images/dashboard\_accessories.png)



\### Filtered Dashboard



!\[Filtered Dashboard](images/dashboard\_filtered.png)



\## Technologies Used



\- Python

\- Pandas

\- NumPy

\- PostgreSQL

\- SQL

\- Power BI

\- Jupyter Notebook

\- SQLAlchemy

\- psycopg2



\## Project Structure



```text

Customer\_Data\_Analysis/

│

├── data/

│   └── customer\_shopping\_trend.csv

│

├── docs/

│   ├── Business Problem  Document.pdf

│   ├── Customer\_Shopping\_Behavior\_Analysis.docx

│   └── Customer\_Shopping\_Behavior\_Analysis.pdf

│

├── images/

│   ├── dashboard\_main.png

│   ├── dashboard\_accessories.png

│   └── dashboard\_filtered.png

│

├── notebooks/

│   └── Customer\_Shopping\_Behavior\_Analysis.ipynb

│

├── powerbi/

│   └── customer\_behavior\_dashboard.pbix

│

└── sql/

&#x20;   └── customer\_behavior\_queries.sql

