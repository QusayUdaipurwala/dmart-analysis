# D-Mart Retail Business Dashboard | Excel Sales Analysis

## 📌 Project Overview

This project focuses on analyzing D-Mart's retail sales performance using Microsoft Excel. An interactive business dashboard was developed to provide insights into sales, net revenue, profitability, regional performance, product categories, customer payment preferences, and monthly sales trends.

The project uses PivotTables, calculated columns, charts, and an interactive city slicer to transform raw transactional data into meaningful business insights.

The dashboard enables users to explore business performance across different cities and understand how sales and profitability vary across regions, categories, and time periods.

## 🎯 Project Objectives

The primary objectives of this project are:

- Analyze overall sales, net revenue, and profit performance.
- Understand sales contribution across different regions.
- Compare sales performance across product categories.
- Analyze monthly sales trends for 2023 and 2024.
- Identify city-wise profitability.
- Understand customer preferences across different payment modes.
- Build an interactive dashboard that allows users to filter and explore data by city.

## 📂 Dataset Description

The dataset consists of **15 columns**, containing transactional information about orders, sales, discounts, delivery dates, customer types, payment methods, and geographical locations.

### Dataset Columns

| Column Name | Description |
|---|---|
| `order_id` | Unique identification number assigned to each order. |
| `region` | Geographical region where the order was placed. |
| `category` | Product category associated with the order. |
| `sales` | Total sales amount generated from the order. |
| `discount` | Discount amount applied to the order. |
| `Net_Revenue` | Derived column calculated using sales and discount values. |
| `quantity` | Number of products purchased in the order. |
| `order_date` | Date on which the order was placed. |
| `delivery_date` | Date on which the order was delivered. |
| `Order_Month` | Derived column representing the month of the order. |
| `Order_Year` | Derived column representing the year of the order. |
| `customer_type` | Classification of the customer. |
| `payment_mode` | Payment method used for the transaction. |
| `profit` | Profit generated from the order. |
| `city` | City associated with the order. |

## 🛠️ Data Preparation & Calculated Columns

Before creating the dashboard, the dataset was prepared by introducing three additional calculated columns to support the analysis.

**1. Net Revenue**

A calculated column named `Net_Revenue` was created using the existing `sales` and `discount` columns to determine revenue after discounts.

**2. Order Month**

The `Order_Month` column was derived from the `order_date` column using Excel's `TEXT` function.

Formula:
```excel
=TEXT([@order_date],"mmmm")
```

This extracts the month name from the original order date.

**3. Order Year**

The `Order_Year` column was also derived from the `order_date` column using the `TEXT` function.

Formula:
```excel
=TEXT([@order_date],"yyyy")
```

This extracts the year from the original order date and allows the analysis to be performed across different years.

## 📊 PivotTable Analysis

A total of **5 PivotTables** were created to summarize the dataset and provide the foundation for the dashboard visualizations.

| No. | PivotTable | Analysis |
|---|---|---|
| 1 | Region Wise Sales | Analyzes total sales generated across different geographical regions. |
| 2 | Category Wise Sales | Compares sales performance across different product categories. |
| 3 | Month and Year Wise Sales | Analyzes monthly sales trends and compares performance between 2023 and 2024. |
| 4 | City Wise Profit | Examines profit generated across different cities. |
| 5 | Payment Mode Wise Sales | Analyzes sales contribution across different payment methods. |

**Month and Year Wise Sales Analysis:**

For this PivotTable, the `Order_Month` column was placed in the Rows area, while the `Order_Year` column was placed in the Columns area.

This arrangement allows monthly sales to be compared between 2023 and 2024 using a single PivotTable.

## 📈 Dashboard Overview

The main dashboard brings together key performance indicators (KPIs), five visualizations, and an interactive slicer to provide a consolidated view of business performance.

### 1. Key Performance Indicators (KPIs)

Three KPI cards were created to highlight the most important financial metrics.

| KPI | Value |
|---|---:|
| Total Sales | 39,262,878 |
| Net Revenue | 39,259,035 |
| Total Profit | 6,872,140 |

These KPIs provide an overview of the overall financial performance of the business.

### 2. Dashboard Visualizations

Five different charts were created using the PivotTables to represent business performance from different perspectives.

**A. Region-Wise Sales – Pie Chart**

Displays the percentage contribution of each geographical region to total sales.

This visualization helps identify how sales are distributed across different regions.

📷 **Screenshot: Region-Wise Sales**

<!-- Add your Region Wise Sales Pie Chart screenshot below -->
![Region Wise Sales](Screenshots/region-wise-sales.png)

**B. Category-Wise Sales – Column Chart**

Compares total sales generated by different product categories.

This chart makes it easier to identify categories with higher and lower sales performance.

📷 **Screenshot: Category-Wise Sales**

<!-- Add your Category Wise Sales Column Chart screenshot below -->
![Category Wise Sales](Screenshots/category-wise-sales.png)

**C. City-Wise Profit – Bar Chart**

Represents the profit generated across different cities.

The horizontal bar chart makes it easier to compare profitability and identify cities contributing more towards overall profit.

📷 **Screenshot: City-Wise Profit**

<!-- Add your City Wise Profit Bar Chart screenshot below -->
![City Wise Profit](Screenshots/city-wise-profit.png)

**D. Payment Mode Analysis – Doughnut Chart**

Illustrates the distribution of sales across different payment methods, namely Card, Cash, and UPI.

This visualization provides an overview of customer payment preferences.

📷 **Screenshot: Payment Mode Analysis**

<!-- Add your Payment Mode Doughnut Chart screenshot below -->
![Payment Mode Analysis](Screenshots/payment-mode-analysis.png)

**E. Monthly Sales Trend – Line Chart**

Displays monthly sales performance across two years, 2023 and 2024.

The line chart helps compare sales trends between the two years and identify variations in monthly performance.

📷 **Screenshot: Monthly Sales Trend**

<!-- Add your Monthly Sales Trend Line Chart screenshot below -->
![Monthly Sales Trend](Screenshots/monthly-sales-trend.png)

## 🎛️ Interactive Dashboard – City Slicer

An interactive slicer connected to all five PivotCharts was added to the dashboard.

The slicer allows users to filter the entire dashboard based on the selected city.

The available cities are:

- Bangalore
- Chennai
- Delhi
- Hyderabad
- Mumbai
- Pune

Whenever a city is selected, the connected PivotTables and charts automatically update to display the corresponding data.

This functionality makes the dashboard interactive and allows users to analyze business performance at an individual city level without manually filtering each chart.

## 🖥️ Main Dashboard Preview

The following screenshot showcases the completed D-Mart Retail Business Dashboard, including the KPI cards, five visualizations, and the interactive city slicer.

<!-- Add your complete dashboard screenshot below -->
![D-Mart Retail Business Dashboard](Screenshots/dmart-dashboard.png)

## 💡 Key Insights

The dashboard provides a consolidated view of retail business performance and allows users to explore several aspects of the business, including:

- Regional sales contribution and geographical sales distribution.
- Performance comparison across different product categories.
- Monthly sales trends and year-wise comparisons.
- City-level profitability analysis.
- Customer payment preferences across Card, Cash, and UPI.
- Changes in business performance when different cities are selected through the slicer.

The interactive dashboard makes it easier to identify patterns, compare performance, and explore business data from multiple perspectives.

## 🧰 Tools & Technologies Used

| Tool / Feature | Purpose |
|---|---|
| Microsoft Excel | Data analysis and dashboard development |
| Excel Formulas | Creation of calculated columns |
| PivotTables | Data summarization and analysis |
| PivotCharts | Visual representation of business metrics |
| Slicers | Interactive filtering of dashboard data |
| TEXT Function | Extraction of month and year from order dates |

## 📚 Skills Demonstrated

Through this project, I applied and demonstrated the following skills:

- Data Preparation and Transformation
- Exploratory Data Analysis (EDA)
- Excel Formulas and Functions
- PivotTable Creation and Analysis
- Data Visualization
- Interactive Dashboard Development
- Business and Sales Analysis
- KPI Development
- Data Interpretation

## 🚀 Conclusion

This project demonstrates how Microsoft Excel can be used to transform raw retail transaction data into an interactive business intelligence dashboard.

By combining calculated columns, PivotTables, PivotCharts, KPI cards, and slicers, I developed a dashboard that provides a comprehensive overview of sales and profitability while allowing users to explore performance across different cities.

The project helped strengthen my practical understanding of Excel-based data analysis, data visualization, and dashboard development.

---

**Project:** D-Mart Retail Business Dashboard  
**Tool:** Microsoft Excel  
**Domain:** Retail Sales Analysis  
**Author:** Qusay Udaipurwala
