# Retail Customer Shopping Behaviour Analysis

## Project Overview
This project analyses retail customer shopping behaviour to understand purchasing patterns, customer preferences, and sales performance. It uses Python for data cleaning and exploratory data analysis (EDA), SQL for business-focused analysis, and Power BI for interactive visualisation.

## Business Objective
The objective is to explore customer shopping data and answer questions such as:
- How does purchase revenue vary across customer groups?
- Which product categories and items are popular?
- How do customers pay for their purchases?
- What patterns appear across age groups and genders?
- How are discounts, subscriptions, and shipping choices associated with shopping behaviour?

## Dataset
- **File:** `customer_shopping_behavior.csv`
- **Records:** 3,900
- **Columns:** 18

The dataset contains customer, purchase, product, payment, discount, subscription, shipping, and review information.

## Tools & Technologies
- **Python:** Pandas, NumPy, Matplotlib, Seaborn
- **SQL:** SQLite
- **Power BI:** DAX measures, interactive visuals
- **Environment:** Visual Studio Code and Jupyter Notebook

## Project Workflow

### 1. Data Cleaning and Exploratory Data Analysis (Python)
- Loaded and inspected the customer shopping dataset.
- Checked data types, missing values, and duplicate records.
- Explored customer and purchase patterns using summary statistics and visualisations.
- Prepared the dataset for SQL analysis.

Notebook: `notebook/Customer_Shopping_Behavior_Analysis.ipynb`

### 2. Business Analysis (SQL)
- Loaded the prepared dataset into an SQLite database.
- Created the `customer_shopping` table.
- Used SQL aggregation, grouping, sorting, and conditional logic to investigate business questions.
- Used `CASE WHEN` to derive age groups for revenue analysis.

SQL queries: `sql/customer_behavior_sql_queries.sql`

### 3. Interactive Dashboard (Power BI)
- Created DAX measures for key metrics.
- Built visuals to explore customer and purchase behaviour.
- Added filters/slicers to support interactive analysis.

Power BI file: `powerbi/Customer_Shopping_Dashboard.pbix`

## Key Analysis Areas
- Customer count and purchase revenue
- Average purchase amount and review rating
- Revenue by gender and age group
- Product and category analysis
- Payment method distribution
- Discount and subscription behaviour
- Shipping type analysis

## Repository Structure
```text
Customer_Shopping_Analysis/
├── data/
│   └── customer_shopping_behavior.csv
├── notebook/
│   └── Customer_Shopping_Behavior_Analysis.ipynb
├── sql/
│   └── customer_behavior_sql_queries.sql
├── powerbi/
│   └── Customer_Shopping_Dashboard.pbix
├── reports/
│   └── Dashboard_Screenshots/
└── README.md
```
Adjust filenames and folders above to match the actual files in your project.

## How to Run the Project
1. Clone or download this repository.
2. Open the notebook in Jupyter Notebook or VS Code.
3. Install the Python packages used in the notebook, if needed.
4. Run the notebook cells in order.
5. Open the SQL file and execute the queries against the SQLite database created by the notebook.
6. Open the `.pbix` file in Power BI Desktop to explore the dashboard.

## Key Findings
Add verified findings here after reviewing the final Python analysis, SQL query outputs, and Power BI dashboard. Include actual values and avoid assumptions.

## Future Improvements
- Add deeper customer segmentation.
- Explore additional trends and relationships in the data.
- Improve dashboard interactivity and storytelling.
- Add automated data validation and a repeatable analysis workflow.

## Author
**Khushboo Sharma**

---
*This project was created as a practical data analytics project using Python, SQL, and Power BI.*
