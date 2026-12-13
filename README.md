# Customer Shopping Behavior Analysis
 
An end-to-end analytics project that examines 3,900 retail purchases to uncover spending patterns, customer segments, product preferences, and subscription behavior. The project combines Python for data preparation, PostgreSQL for structured business analysis, and Power BI for interactive reporting.
 
## Business Problem
 
Management wants to understand how customers shop in order to improve sales, customer satisfaction, and long-term loyalty. The core question is:
 
> How can the company leverage consumer shopping data to identify trends, improve customer engagement, and optimize marketing and product strategies?
 
Specifically, the analysis looks at which factors, such as discounts, reviews, seasons, and payment preferences, influence purchase decisions and repeat buying.
 
## Project Structure
 
```
customer-shopping-behavior-analysis/
├── Business Problem Document.pdf                 # Business problem statement and deliverables
├── Customer Shopping Behavior Analysis.pdf       # Project report
├── Customer-Shopping-Behavior-Analysis.pptx      # Presentation
├── Customer_Shopping_Behavior_Analysis.ipynb     # Python data cleaning and feature engineering
├── customer_behavior_dashboard.pbix              # Power BI dashboard
├── customer_behavior_sql_queries.sql             # 10 business queries
├── customer_shopping_behavior.csv                # Raw dataset (3,900 rows, 18 columns)
└── README.md
```
 
## Dataset
 
| Attribute | Details |
|---|---|
| Records | 3,900 purchases |
| Columns | 18 |
| Demographics | Age, gender, location, subscription status |
| Purchase details | Item purchased, category, purchase amount, season, size, color |
| Shopping behavior | Discount applied, previous purchases, purchase frequency, review rating, shipping type, payment method |
 
Missing values were found in the Review Rating column (37 records).
 
## Methodology
 
### 1. Data Preparation (Python)
 
- Loaded the dataset with pandas and reviewed structure and summary statistics (`df.info()`, `.describe()`).
- Handled missing Review Rating values by imputing the median rating of each product category.
- Standardized column names to snake_case.
- Engineered features: `age_group` (binned customer ages) and `purchase_frequency_days`.
- Checked `discount_applied` and `promo_code_used` for redundancy and dropped `promo_code_used`.
- Loaded the cleaned data into PostgreSQL for SQL analysis.
 
### 2. Analysis (SQL)
 
Ten business questions were answered with PostgreSQL queries:
 
| # | Question | Technique |
|---|---|---|
| 1 | Total revenue by gender | `GROUP BY` aggregation |
| 2 | Customers who used a discount but spent above average | Subquery with `AVG` |
| 3 | Top 5 products by average review rating | `GROUP BY`, `ORDER BY`, `LIMIT` |
| 4 | Average purchase amount: Standard vs. Express shipping | Filtered aggregation |
| 5 | Subscribers vs. non-subscribers: average spend and total revenue | Aggregation |
| 6 | Top 5 products by share of discounted purchases | Conditional aggregation |
| 7 | Customer segmentation: New, Returning, Loyal | CTE with `CASE` |
| 8 | Top 3 products per category | Window function (`ROW_NUMBER`) |
| 9 | Do repeat buyers (more than 5 purchases) subscribe? | Filtered aggregation |
| 10 | Revenue contribution by age group | Aggregation |
 
### 3. Visualization (Power BI)
 
An interactive dashboard with filters for subscription status, gender, category, and shipping type. It displays:
 
- KPI cards for number of customers, average purchase amount, and average review rating
- Subscription status split
- Revenue and sales by category
- Revenue and sales by age group
 
## Key Findings
 
- **Gender:** Male customers generated about $157.9K in revenue versus about $75.2K from female customers.
- **Subscriptions:** Subscribers make up roughly 27% of customers. Average spend is nearly identical for subscribers ($59.49) and non-subscribers ($59.87).
- **Shipping:** Express shipping has a slightly higher average purchase amount ($60.48) than Standard ($58.46).
- **Age groups:** Young Adults contribute the highest revenue ($62.1K), followed by Middle-aged ($59.2K), Adult ($56.0K), and Senior ($55.8K).
- **Discounts:** Hat, Sneakers, and Coat have the highest share of discounted purchases (about 49–50%).
- **Ratings:** Gloves, Sandals, and Boots have the highest average review ratings (about 3.8–3.9 out of 5).
- **Segments:** Loyal customers are the largest group (3,116), followed by Returning (701) and New (83).
 
## Recommendations
 
1. **Grow subscriptions:** Offer exclusive benefits to subscribers, since current subscribers spend about the same as non-subscribers.
2. **Build loyalty:** Reward repeat buyers to move Returning customers into the Loyal segment.
3. **Review discount policy:** Discounts are concentrated on a few products; balance sales lift against margin.
4. **Promote top-rated products:** Feature highly rated items such as Gloves and Sandals in marketing campaigns.
5. **Target high-value segments:** Focus on high-revenue age groups and Express shipping users.
 
## Tech Stack
 
- **Python:** pandas, NumPy, Jupyter Notebook
- **Database:** PostgreSQL
- **SQL:** PostgreSQL (CTEs, window functions, subqueries)
- **Visualization:** Power BI
- **Version control:** Git and GitHub
 
## How to Run
 
1. Clone the repository:
   ```bash
   git clone https://github.com/a4ushsingh-code/customer-shopping-behavior-analysis.git
   cd customer-shopping-behavior-analysis
   ```
2. Install the Python dependencies:
   ```bash
   pip install pandas numpy sqlalchemy psycopg2-binary jupyter
   ```
3. Run `Customer_Shopping_Behavior_Analysis.ipynb` to clean the data and load it into PostgreSQL. Update the database connection settings to match your environment.
4. Run the queries in `customer_behavior_sql_queries.sql` against the `customer` table in PostgreSQL.
5. Open `customer_behavior_dashboard.pbix` in Power BI Desktop.
 
## Author
 
**Ayush Ranjan Singh**
B.Tech Computer Science Engineering, IEC College of Engineering & Technology
LinkedIn: [linkedin.com/in/ayush-ranjan-singh-87a3862b4](https://linkedin.com/in/ayush-ranjan-singh-87a3862b4)
GitHub: [github.com/a4ushsingh-code](https://github.com/a4ushsingh-code)
 
