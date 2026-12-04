# Banking Analytics & Member Segmentation

An end-to-end data analytics project that transforms raw banking transaction records into validated datasets, spending insights, and member activity segments using Python and SQL.

## Project overview

The pipeline simulates 500 banking members and 10,000 purchase transactions, introduces common data quality issues, and processes the resulting records for analysis.

| Metric | Result |
| --- | ---: |
| Members | 500 |
| Raw transaction records | 10,100 |
| Invalid or duplicate records excluded | 200 |
| Validated transactions | 9,900 |
| Records retained | 98.02% |

## Workflow

**Raw CSV data → Data cleaning and validation → SQLite database → SQL analysis → Visualizations**

- **Data preparation:** Generate reproducible synthetic data and identify missing values, duplicates, invalid member IDs, negative purchase amounts, and inconsistent formatting.
- **Data engineering:** Build an ETL pipeline with automated validation and relational database constraints. Store monetary amounts as integer cents.
- **Analytics:** Use SQL aggregations, joins, and conditional logic to calculate transaction metrics and classify member activity.

## Results

### Spending by category

Compare total spending across transaction categories.

![Total spending by category](images/spending_by_category.png)

### Member segmentation

Group members into three illustrative spending tiers for the January–October 2026 period.

| Activity tier | Total spending (CAD) |
| --- | ---: |
| Gold | $3,000 or more |
| Silver | $1,500–$2,999.99 |
| Bronze | Below $1,500 |

![Member segmentation](images/member_segmentation.png)

### Member spending distribution

Visualize the distribution of member spending alongside the segmentation thresholds.

![Member spending distribution](images/spending_distribution.png)

## Technologies

Python · Pandas · NumPy · SQL (SQLite) · Matplotlib · Jupyter Notebook

## Run locally

1. Clone this repository and open it in VS Code with the Python and Jupyter extensions installed.
2. Install the dependencies:

   ```bash
   python -m pip install -r requirements.txt
   ```

3. Open `banking_analytics.ipynb`, select your Python environment, and run all cells in order.

The notebook generates the synthetic CSV files and local SQLite database. A full run rebuilds the database tables; use only the project's local synthetic database.

## Scope

All records are synthetic. The segmentation thresholds are illustrative, not measures of member value. The project demonstrates a reproducible analytics workflow rather than conclusions about real banking customers. 

## Power BI Dashboard

![Power BI Dashboard](images/powerbi-dashboard.png)

[Download the Power BI Report](powerbi/Banking%20Analytics%20V2.pbix)

