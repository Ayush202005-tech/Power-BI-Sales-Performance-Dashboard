# Power-BI-Sales-Performance-Dashboard
An interactive Power BI dashboard designed to analyze business performance through sales, profit, product, customer, and promotion insights. This project uses data modeling, DAX calculations, interactive filters, and visualizations to evaluate top and bottom-performing products, total sales, units sold, profitability, and business trends over time. Developed using Microsoft Power BI to support data-driven business decision-making.

# Sales and Business Performance Dashboard | Power BI

### Dashboard Link : [https://app.powerbi.com/groups/me/reports/384d017e-e935-44dc-9e7d-1626c1a36de1/ReportSection](https://app.powerbi.com/links/7GveHd9Xd0?ctid=56c1d497-700b-49cf-8f8d-3dd6b20d522f&pbi_source=linkShare)

## Problem Statement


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

# Snapshot of Dashboard (Power BI Service)

![dashboard_snapo]([https://user-images.githubusercontent.com/102996550/174096257-11f1aae5-203d-44fc-bfca-25d37faf3237.jpg](https://github.com/Ayush202005-tech/Power-BI-Sales-Performance-Dashboard/blob/main/Screenshot%202026-12-20%20161648.png?raw=true))

 
 # Report Snapshot (Power BI DESKTOP)

 
(https://user-images.githubusercontent.com/102996550/174074051-4f08287a-0568-4fdf-8ac9-6762e0d8fa94.jpg)

# Insights

A single page report was created on Power BI Desktop & it was then published to Power BI Service.

Following inferences can be drawn from the dashboard;

### [1] Total Number of Customers = 129880

   Number of satisfied Customers (Male) = 28159 (21.68 %)

   Number of satisfied Customers (Female) = 28269 (21.76 %)

   Number of neutral/unsatisfied customers (Male) = 35822 (27.58 %)

   Number of neutral/unsatisfied customers (Female) = 37630 (28.97 %)


           thus, higher number of customers are neutral/unsatisfied.
           
### [2] Average Ratings

    a) Baggage Handling - 3.63/5
    b) Check-in Service - 3.31/5
    c) Cleanliness - 3.29/5
    d) Ease of online booking - 2.88/5
    e) Food & Drink - 3.21/5
    f) In-flight Entertainment - 3.36/5
    g) In-flight service - 3.64/5
    h) In-flight Wifi service - 2.81/5
    i) Leg room service - 3.37/5
    j) On-board service - 3.38/5
    k) Online boarding - 3.33/5
    l) Seat comfort - 3.44/5
    m) Departure & arrival convenience - 3.22/5
  
  while calculating average rating, null values have been ignored as they were not relevant for some customers. 
  
  These ratings will change if different visual filters will be applied.  
  
  ### [3] Average Delay 
  
      a) Average delay in arrival(minutes) - 15.09
      b) Average delay in departure(minutes) - 14.71
Average delay will change if different visual filters will be applied.

 ### [4] Some other insights
 
 ### Class
 
 1.1) 47.87 % customers travelled by Business class.
 
 1.2) 44.89 % customers travelled by Economy class.
 
 1.3) 7.25 % customers travelled by Economy plus class.
 
         thus, maximum customers travelled by Business class.
 
 ### Age Group
 
 2.1)  21.69 % customers belong to '0-25' age group.
 
 2.2)  52.44 % customers belong to '25-50' age group.
 
 2.3)  25.57 % customers belong to '50-75' age group.
 
 2.4)  0.31 % customers belong to '75-100' age group.
 
         thus, maximum customers belong to '25-50' age group.
         
### Customer Type

3.1) 18.31 % customers have customer type 'First time'.

3.2) 81.69 % customers have customer type 'returning'.
       
       thus, more customers have customer type 'returning'.

### Type of travel

4.1) 69.06 % customers have travel type 'Business'.

4.2) 30.94 % customers have travel type 'Personal'.

        thus, more customers have travel type 'Business'.

