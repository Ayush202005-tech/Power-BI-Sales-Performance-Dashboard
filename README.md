# Power-BI-Sales-Performance-Dashboard
An interactive Power BI dashboard designed to analyze business performance through sales, profit, product, customer, and promotion insights. This project uses data modeling, DAX calculations, interactive filters, and visualizations to evaluate top and bottom-performing products, total sales, units sold, profitability, and business trends over time. Developed using Microsoft Power BI to support data-driven business decision-making.

[Click Here to View Power BI Sales Performance Dashboard](https://app.powerbi.com/links/7GveHd9Xd0?ctid=56c1d497-700b-49cf-8f8d-3dd6b20d522f&pbi_source=linkShare)



## Project Overview
The Power BI Sales Performance Dashboard is an interactive business intelligence project developed using Microsoft Power BI to analyze and monitor overall business performance. It provides comprehensive insights into sales, profit, net sales, units sold, customer behavior, product performance, and promotional activities through interactive visualizations, KPI cards, charts, and geographical maps. The project uses data cleaning, data modeling, DAX calculations, and interactive slicers to transform raw business data into meaningful insights.

The dashboard includes multiple analytical views, such as sales trend analysis, top and bottom 5 product analysis, promotion and discount analysis, geographical sales distribution, period-wise performance comparison, and detailed order-level analysis. It helps identify business trends, evaluate product profitability, understand customer purchasing patterns, and compare performance across different time periods, ultimately supporting effective, data-driven business decision-making.


## Problem Statement

The objective of this project is to develop an interactive Sales and Business Performance Dashboard using Microsoft Power BI to analyze business data and generate meaningful insights that support data-driven decision-making.

The dashboard focuses on analyzing the top and bottom five performing products based on Sales, Profit, and Quantity Sold. It provides insights into sales trends across daily, monthly, quarterly, and yearly periods, helping identify changes in business performance over time. It also visualizes the relationship between Sales and Profit to understand profitability and enables users to compare Sales, Profit, and Quantity Sold between two selected time periods.

Furthermore, the dashboard analyzes the average discount offered across different discount categories and displays the total number of orders to evaluate overall business activity. It also provides a detailed order-level view containing important information such as Sales, Profit, Discount, Net Sales, Product, Customer ID, Order Date, and Promotion Categories. Users can interact with the dashboard using different filters to explore specific business requirements.

Additionally, the dashboard includes geographical sales analysis to visualize sales performance across different cities. This helps identify geographical sales patterns and understand the distribution of business performance across locations.

Overall, the project aims to transform raw business data into meaningful visual insights, helping users evaluate sales performance, monitor profitability, analyze product and customer behavior, and make informed business decisions.


## Steps Followed

- **Step 1: Load Data into Power BI Desktop**

  Imported the business dataset into Microsoft Power BI Desktop to begin the data analysis and dashboard development process.

- **Step 2: Data Cleaning and Transformation**

  Opened Power Query Editor to inspect the imported data, check column quality, identify missing or inconsistent values, and prepare the dataset for analysis.

- **Step 3: Data Modeling**

  Organized the data into multiple tables, including:
  - Fact Table
  - Dim Customers
  - Dim Product
  - Dim Promotion
  - Date Table 1
  - Date Table 2

  Established relationships between the tables to support accurate analysis and interactive filtering.

- **Step 4: Date Table Configuration**

  Used date tables to support time-based analysis, including daily, monthly, quarterly, and yearly sales trends and period comparisons.

- **Step 5: Creating DAX Calculations**

  Used DAX (Data Analysis Expressions) to perform calculations and support business analysis, including sales, net sales, profit, units sold, discounts, and order-related metrics.

- **Step 6: Designing the Overview Dashboard**

  Created an Overview page to present important business performance information through interactive charts, cards, and geographical visualizations.

- **Step 7: Sales Trend Analysis**

  Added a line chart to analyze sales trends over time. The visualization helps understand changes in sales performance across different dates.

- **Step 8: Relationship Between Sales and Profit**

  Used a scatter chart to visualize the relationship between sales and profit and understand how profitability varies with sales performance.

- **Step 9: Geographical Sales Analysis**

  Added map visualizations to represent sales across different cities and understand geographical sales distribution.

- **Step 10: Top and Bottom 5 Product Analysis**

  Created the Top/Bottom 5 Analysis page using bar charts to identify the highest and lowest performing products based on:
  - Net Sales
  - Profit
  - Units Sold

- **Step 11: Promotion Analysis**

  Developed a Promotion Analysis page to examine promotional performance and compare discount values across different promotion categories.

- **Step 12: Period Comparison Analysis**

  Created interactive date filters and comparative visualizations to analyze Sales, Profit, and Quantity Sold across two user-selected periods.

- **Step 13: Detailed Order Analysis**

  Created a detailed data view to display order-level information, including customer details, product information, dates, discounts, net sales, and profit.

- **Step 14: Adding Interactive Slicers and Filters**

  Added slicers to allow users to filter dashboard information based on different business dimensions, including:
  - Date
  - Customer
  - Product
  - Promotion

  These filters help users explore the data according to their analysis requirements.

- **Step 15: Dashboard Formatting and Visualization**

  Applied suitable formatting, chart titles, labels, colors, and visual arrangements to improve dashboard readability and presentation.

- **Step 16: Publishing the Report**

  Published the completed Power BI report to Microsoft Power BI Service to make the dashboard accessible online, subject to sharing permissions.

 
 - Step 18 : The report was then published to Power BI Service.
 
 
([<img width="635" height="391" alt="Screenshot 2026-12-20 005650" src="https://github.com/user-attachments/assets/066eb42c-9bf9-414d-9773-41fd356b424f" />](https://github.com/Ayush202005-tech/Power-BI-Sales-Performance-Dashboard/blob/main/Screenshot%202026-12-20%20005650.png?raw=true))

# Power BI Dashboard (Power BI Service)

![[Power BI Desktop Report](Screenshot%202026-12-20%20005650.png)](https://github.com/Ayush202005-tech/Power-BI-Sales-Performance-Dashboard/blob/main/Screenshot%202026-12-20%20161648.png?raw=true)

### All 6 pages Snapshots
![[(https://github.com/Ayush202005-tech/Power-BI-Sales-Performance-Dashboard/blob/main/powerbi_collage.png?raw=true)](https://github.com/Ayush202005-tech/Power-BI-Sales-Performance-Dashboard/blob/main/powerbi_collage.png?raw=true)](https://github.com/Ayush202005-tech/Power-BI-Sales-Performance-Dashboard/blob/main/powerbi_collage.png?raw=true)


 
# Insights

A Sales Analytics Dashboard was created using Power BI Desktop. The dashboard contains different visualizations to analyse sales performance, profit, products, customers, promotions and business trends.

The following inferences can be drawn from the dashboard:

### [1] Sales and Order Analysis

1. The total number of orders is represented using the Order ID field.
2. Total Net Sales are analysed to understand the overall sales performance of the business.
3. Sales trends are analysed over different time periods using date-wise visualizations.
4. The dashboard helps identify changes in sales performance over time.

### [2] Product-wise Analysis

1. Product-wise Net Sales are analysed to identify the products generating higher revenue.
2. Units Sold are compared across different products to understand customer purchasing patterns.
3. Product-wise Profit is analysed to identify the most profitable products.
4. The analysis helps identify products with better sales and profit performance.

### [3] Customer Analysis

1. Customer-wise sales performance is analysed using customer information.
2. City-wise Total Sales are represented using map visualizations.
3. The geographical analysis helps identify cities contributing to business revenue.
4. Customer-level transaction details are available in the detailed table.

### [4] Promotion and Discount Analysis

1. Different promotions are analysed based on their discount values.
2. Promotion-wise discount analysis helps identify the discounts offered under different promotional campaigns.
3. Discount Percentages and Discount Values are included in the detailed transaction table.
4. This analysis helps understand the use of promotional offers in sales transactions.

### [5] Sales and Profit Analysis

1. Total Net Sales and Profit are analysed using different visualizations.
2. Product-wise sales and profit comparisons help identify better-performing products.
3. The relationship between Net Sales and Profit is analysed using a scatter chart.
4. The analysis helps understand the profitability of the business.

### [6] Date-wise Analysis

1. Net Sales are analysed according to different years.
2. Profit is also analysed using date-based visualizations.
3. Date slicers are provided to filter the report according to the selected time period.
4. This helps users understand sales and profit trends for different periods.

### [7] Other Insights

1. Product Name, Customer Name, Promotion Name and Date filters are provided for interactive analysis.
2. Users can select different filters to analyse specific products, customers, promotions and time periods.
3. A detailed transaction table provides information such as Customer ID, Order ID, Date, Product ID, Net Sales, Profit and Discount Values.
4. The dashboard provides an overall view of business performance and supports data-driven decision-making.

**Conclusion:**

The Sales Analytics Dashboard provides a comprehensive analysis of sales, profit, products, customers and promotional activities. It helps identify business trends, understand product performance and analyse revenue and profitability using interactive Power BI visualizations.
