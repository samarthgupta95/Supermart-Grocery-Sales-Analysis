# Supermart Grocery Sales Analysis

An Excel-based data analysis project focused on evaluating overall sales performance, product and category performance, the relationship between discount and profit, and geographic performance for a grocery retail business.

## Repository Structure

    Supermart-Grocery-Sales-Analysis/
    │
    ├── README.md
    │
    ├── analysis & dashboard/
    │   └── analysis & dashboard.xlsx
    │
    ├── data/
    │   └── dataset.csv
    │
    └── images/
        ├── db1.png
        ├── db2.png
        ├── db3.png
        └── db4.png

## Project Overview

The objective of this project is to develop an interactive Excel dashboard that helps the Supermart management team understand sales, profit, products, discounts, and geographic performance in one place. The dashboard is designed to help management answer important business questions without going through the complete dataset.

The analysis is structured around four key business objectives. Screenshots of the final dashboard are included in the Dashboard Preview section below.

## Business Objectives

### 1. Understand Overall Sales Performance
- Analyze total sales and total profit.
- Identify the product categories contributing the largest share of total sales.
- Examine how sales change over time.
- Identify the regions generating the highest sales.

### 2. Understand Product Performance
- Identify the categories and sub-categories generating the highest sales.
- Identify products with high sales but comparatively low profit.

### 3. Understand Profit and Discount
- Identify the categories and regions generating the highest profit.
- Examine the relationship between discount and profit.

### 4. Understand Geographic Performance
- Identify the states and cities generating the highest sales.
- Identify locations with high sales but comparatively low profit.

## Dashboard Preview

The dashboard is built with PivotTables, PivotCharts, and slicers (Order Year, Region, Category, Sub Category, and City), so every chart can be filtered interactively in the Excel workbook. The screenshots below show the main views.

### Overview: KPIs, Category Share, and Sales Trend
Headline KPI cards (total sales, total profit, profit margin, most profitable city, and most profitable product), sales share by category, and the sales trend from 2015 to 2018.

![Dashboard overview with KPIs, sales by category, and sales over time](images/db1.png)

### Regional Sales and Discount vs Profit
Sales by region alongside a scatter plot showing the relationship between discount and profit.

![Sales by region and the relationship between discount and profit](images/db2.png)

### Category & Sub-Category Performance
Sales by product category and sub-category, and profit by category and region.

![Sales and profit by product category, sub-category, and region](images/db3.png)

### City-wise Sales
Sales across all cities, used to identify top-performing locations.

![City-wise sales](images/db4.png)

## Tools & Technologies

- Microsoft Excel
- PivotTables and PivotCharts
- Slicers and interactive filtering
- Excel formulas and KPI calculations
- Data visualization and business analysis

## Key Findings & Recommendations

### Key Findings

- **Overall Performance:** Generated approximately ₹14.96 million in sales and ₹3.75 million in profit, with an overall profit margin of 25.05%.
- **Category Performance:** Eggs, Meat & Fish led category sales at ₹2.27 million, followed closely by Snacks at ₹2.24 million. Snacks generated the highest category profit (approximately ₹568,179).
- **Sales Trend:** Annual sales grew from ₹2.98 million in 2015 to ₹4.98 million in 2018, indicating consistent growth.
- **Regional Performance:** The West region generated the highest sales (₹4.80 million, about 32.08% of total revenue) and the highest absolute profit (approximately ₹1.19 million).
- **Product Performance:** Health Drinks was the top sub-category by sales (₹1.05 million), while Noodles was the most profitable product on the dashboard. High sales do not necessarily translate into the highest profit.
- **Discount vs Profit:** The correlation between discount and profit was approximately zero, indicating no meaningful linear relationship.
- **Geographic Performance:** Kanyakumari recorded the highest city-level sales (approximately ₹706,764), while Karur was the most profitable city.

### Recommendations

- **Monitor Key Metrics:** Track sales, absolute profit, and profit margin together when evaluating performance.
- **Improve Margins:** Investigate low-margin sub-categories to improve pricing, procurement costs, and product mix.
- **Review Discounting:** Evaluate the impact of discounts on profitability and incremental sales.
- **Replicate Success:** Assess whether the drivers behind top categories and regions can be replicated elsewhere.
- **Strengthen Data:** Improve data validation and add inventory, procurement cost, and customer-level data for deeper future analysis.

*Note: All transactions originate from Tamil Nadu and cover 2015 to 2018, so the findings reflect historical performance in a single state and should not be generalized to other markets.*

## Project Files

| File | Location | Description |
|---|---|---|
| `analysis & dashboard.xlsx` | [`analysis & dashboard/`](analysis%20%26%20dashboard/) | Excel workbook containing the analysis, interactive dashboard, and insights. |
| `dataset.csv` | [`data/`](data/) | Dataset used for the analysis. |
| `db1.png` to `db4.png` | [`images/`](images/) | Dashboard screenshots used in the Dashboard Preview section. |

## Business Value

This project demonstrates how Excel-based data analysis and visualization can transform raw sales data into actionable business insights.

The dashboard enables management to monitor sales and profit, identify top-performing categories and regions, understand the relationship between discount and profit, and compare city-level performance in one place.

## Conclusion

The project brings key sales, profit, discount, and geographic metrics into a single Excel-based dashboard. The findings highlight the importance of tracking profit margin alongside sales, reviewing low-margin sub-categories and discounting strategies, and improving data quality to support better business decisions.
