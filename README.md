# Ecommerce Sales Dashboard

## Project Overview

This project involves exploring and visualizing E-Commerce business data using Microsoft Power BI.

An interactive dashboard was created to monitor key business metrics and evaluate sales performance, category-wise profitability, product demand, payment preferences, and regional contributions.

It provides users with the flexibility to examine business trends through quarterly and state-level filters, making it easier to identify patterns and understand different aspects of business performance.

## Tools & Technologies

- Microsoft Power BI
- Power Query
- DAX (Data Analysis Expressions)
- Data Modelling
- Data Transformation
- Data Visualization

## Dataset Description

The project is based on two CSV files containing transaction-level and order-related information:

**1. Details.csv**

This dataset provides information about individual sales transactions, including:

- Order ID
- Amount
- Profit
- Quantity
- Category
- Sub-Category
- PaymentMode
- AVG

**2. Orders.csv**

This dataset contains additional details related to orders and customers, including:

- Order ID
- Order Date
- CustomerName
- State
- City

The datasets consist of 4,355 transaction records and 1,250 unique orders, with data covering the period from January to December 2023.

## Data Modelling

A relationship was established between the two datasets using the common `Order ID` coiumn.

- Orders table: One side
- Details table: Many side
- Relationship type: One-to-Many

This data model connects order information with individual sales transactions, enabling analysis across dates, customers, and geographical locations.

## Dashboard Features

The dashboard provides an overview of business performance through the following KPIs and visualizations:

1. Total Number of Records
2. Total Quantity Sold
3. Total Sales Amount
4. Overall Profit
5. Sum of AVG
6. Category-wise Profit Comparison
7. Percentage Contribution of Profit by Category
8. Sub-Category Profit Analysis
9. Category-wise Quantity Analysis
10. Customer Payment Mode Distribution
11. Month-wise Profit Trends
12. Quarterly Selection (Qtr 1, Qtr 2, Qtr 3, Qtr 4)
13. State-wise Data Filtering

## Key Objectives

- Evaluate the overall financial performance of the E-Commerce business.
- Determine which product categories generate the highest profits.
- Examine profitability at the sub-category level.
- Study the distribution of product sales across categories.
- Understand the usage of different customer payment methods.
- Track changes in profitability throughout the year.
- Compare business performance across different quarters and states.
- Convert transactional data into meaningful and understandable visual insights.

## Project Files

The repository is structured as follows:
# E-Commerce Sales Analysis Dashboard

## Project Overview

This project involves exploring and visualizing E-Commerce business data using Microsoft Power BI.

An interactive dashboard was created to monitor key business metrics and evaluate sales performance, category-wise profitability, product demand, payment preferences, and regional contributions.

It provides users with the flexibility to examine business trends through quarterly and state-level filters, making it easier to identify patterns and understand different aspects of business performance.

## Tools & Technologies

- Microsoft Power BI
- Power Query
- DAX (Data Analysis Expressions)
- Data Modelling
- Data Transformation
- Data Visualization

## Dataset Description

The project is based on two CSV files containing transaction-level and order-related information:

**1. Details.csv**

This dataset provides information about individual sales transactions, including:

- Order ID
- Amount
- Profit
- Quantity
- Category
- Sub-Category
- PaymentMode
- AVG

**2. Orders.csv**

This dataset contains additional details related to orders and customers, including:

- Order ID
- Order Date
- CustomerName
- State
- City

The datasets consist of 4,355 transaction records and 1,250 unique orders, with data covering the period from January to December 2023.

## Data Modelling

A relationship was established between the two datasets using the shared Order ID field.

- Orders table: One side
- Details table: Many side
- Relationship type: One-to-Many

This data model connects order information with individual sales transactions, enabling analysis across dates, customers, and geographical locations.

## Dashboard Features

The dashboard provides an overview of business performance through the following KPIs and visualizations:

1. Total Number of Records
2. Total Quantity Sold
3. Total Sales Amount
4. Overall Profit
5. Sum of AVG
6. Category-wise Profit Comparison
7. Percentage Contribution of Profit by Category
8. Sub-Category Profit Analysis
9. Category-wise Quantity Analysis
10. Customer Payment Mode Distribution
11. Month-wise Profit Trends
12. Quarterly Selection (Qtr 1, Qtr 2, Qtr 3, Qtr 4)
13. State-wise Data Filtering

## Key Objectives

- Evaluate the overall financial performance of the E-Commerce business.
- Determine which product categories generate the highest profits.
- Examine profitability at the sub-category level.
- Study the distribution of product sales across categories.
- Understand the usage of different customer payment methods.
- Track changes in profitability throughout the year.
- Compare business performance across different quarters and states.
- Convert transactional data into meaningful and understandable visual insights.

## Project Files

The repository is structured as follows:

```
├── Background Image/
│   └── Gradient.jpg
│
├── Datasets/
│   ├── Details.csv
│   └── Orders.csv
│
├── Screenshots/
│   ├── screenshot1.PNG
│   ├── screenshot10.PNG
│   ├── screenshot2.PNG
│   ├── screenshot3.PNG
│   ├── screenshot4.PNG
│   ├── screenshot5.PNG
│   ├── screenshot6.PNG
│   ├── screenshot7.PNG
│   ├── screenshot8.PNG
│   └── screenshot9.PNG
│
├── Ecommerce Sales Dashboard.pbix
│
└── README.md
```

## Learning Outcomes

While developing this dashboard, I gained hands-on experience in:

- Integrating multiple CSV files into a single Power BI project.
- Establishing relationships between datasets.
- Performing data preparation and transformation using Power Query.
- Developing DAX measures for calculating business metrics.
- Building interactive visual reports and dashboards.
- Using slicers to analyse data dynamically.
- Evaluating category-wise, monthly, and geographical business performance.
- Communicating analytical findings through effective data visualization.

## Conclusion

Developing this dashboard provided an opportunity to apply Power BI concepts to an E-Commerce business scenario. It demonstrates how data modelling, DAX calculations, and interactive visualizations can be combined to examine business performance and uncover useful trends.

Through this project, I further developed my skills in Data Analytics and Business Intelligence and gained practical experience in presenting data in a structured and meaningful way.
