# Weintern-Week-1-Assignment-Data-Science-Internship-

# E-Commerce Sales Analysis –

**Author:** Sayali Sawant

**Organization:** WeIntern Pvt Ltd  
**Environment:** Python, pandas, NumPy, Matplotlib, Seaborn, Google Colab / Jupyter Notebook

## Project Objective

The objective of this project is to perform data cleaning and exploratory data analysis on an e-commerce dataset. The project focuses on identifying data quality issues, calculating important sales KPIs, understanding customer purchasing patterns, and creating visualizations to present business insights.

## Dataset

The project uses four CSV files containing e-commerce data:

- `customers.csv` – Customer details such as customer ID, name, city, state, country, and signup date.
- `products.csv` – Product details including product ID, product name, category, and price.
- `orders.csv` – Order information including order ID, customer ID, order date, payment method, and order status.
- `order_items.csv` – Order item details including order ID, product ID, quantity, and unit price.

The dataset was obtained from the following source:

[ E-Commerce Dataset – GitHub ](https://github.com/Lucky5683/ecommerce-data-engineering/tree/master/data/raw)

The raw files are retained separately from the cleaned files to preserve the original data.

## Tasks Completed

### Task 1: Data Loading, Inspection and Cleaning

- Loaded all four CSV files using pandas.
- Inspected dataset dimensions, column information, data types, and summary statistics.
- Checked for missing values and duplicate records.
- Identified invalid quantity values and removed the affected records.
- Checked data consistency and relationships between customers, products, orders, and order items.
- Saved the cleaned datasets separately from the raw datasets.

### Task 2: Sales Analysis and Customer Insights

- Calculated total revenue, total completed orders, average order value, and total units sold.
- Identified the top-selling product category.
- Identified the top revenue-generating product.
- Analyzed monthly and yearly revenue trends.
- Examined top customers based on spending.
- Analyzed repeat customer activity and revenue contribution.
- Identified cities with the highest number of completed orders.

### Task 3: Data Visualization and Dashboard

Created the following visualizations:

- **Bar Chart:** Revenue by Product Category.
- **Line Chart:** Monthly Revenue Trend.
- **Pie Chart:** Order Status Distribution.
- **Dashboard:** Combined KPI summary and visualizations for a consolidated view of sales performance.

## Folder Structure

```text
ecommerce-sales-analysis/
├── data/
│   ├── raw/
│   │   ├── customers.csv
│   │   ├── products.csv
│   │   ├── orders.csv
│   │   └── order_items.csv
│   └── cleaned/
│       ├── customers.csv
│       ├── products.csv
│       ├── orders.csv
│       └── order_items.csv
├── notebooks/
│   └── ecommerce_analysis.ipynb
├── outputs/
│   ├── charts/
│   │   ├── revenue_by_category.png
│   │   ├── monthly_revenue_trend.png
│   │   └── order_status_distribution.png
│   └── dashboard/
│       └── ecommerce_sales_dashboard.png
├── reports/
│   ├── final_report.pdf
│   └── presentation.pptx
├── screenshots/
├── README.md
└── requirements.txt
```

## How to Run the Project

This project was developed and executed using **Google Colab**, an online Python notebook environment. No local Python installation is required.

1. Open [Google Colab](https://colab.research.google.com/).
2. Download the Jupyter Notebook file from this GitHub repository.
3. In Google Colab, select **File → Upload notebook** and upload the downloaded file.
4. Upload the four required CSV files (`customers.csv`, `products.csv`, `orders.csv`, and `order_items.csv`) when prompted or place them in the expected directory.
5. Run the notebook cells sequentially from top to bottom to reproduce the data cleaning, analysis, and visualizations.

### Required Libraries

The project uses the following Python libraries:

- pandas
- NumPy
- Matplotlib
- Seaborn

These libraries are imported in the notebook. Google Colab already provides them in its standard environment.

## Key Performance Indicators (KPIs)

The project calculates the following sales KPIs:

| KPI | Description |
|---|---|
| Total Revenue | Sum of revenue generated from completed order items. |
| Total Orders | Number of completed orders. |
| Average Order Value | Total revenue divided by the number of completed orders. |
| Total Units Sold | Total quantity of products sold in completed orders. |
| Top-Selling Category | Product category with the highest sales revenue. |
| Top Revenue-Generating Product | Product contributing the highest revenue. |

Revenue is calculated at the order-item level using:

`Total Amount = Quantity × Unit Price`

Sales analysis focuses on completed orders.

## Key Findings

- Electronics is the top revenue-generating product category.
- Ultra-Slim 14-inch Laptop is the top revenue-generating product.
- Repeat customers account for a significant share of total revenue.
- Monthly revenue varies over time, with the highest monthly revenue recorded in April 2025.
- Completed orders form the largest share of the overall order-status distribution.

Detailed observations and interpretations are included in the final project report.

## Limitations

- The analysis is based on the available dataset and may not represent the performance of a real business.
- Some records contain missing values and invalid entries.
- Invalid quantity records were removed during cleaning.
- Some order records contain customer IDs that do not match the customer dataset, and some order items contain product IDs that do not match the product dataset.
- Revenue calculations are based on available order-item records associated with completed orders.
- The findings should be interpreted within the limitations of the available data.

## Submission

This repository contains the notebook, raw and cleaned datasets, visualization outputs, and project documentation prepared for the WeIntern Week 1 Data Science Internship assignment.
