# TradeFlow Nigeria – Retail Sales Performance Analysis & Dashboard
## Project Overview
The TradeFlow Nigeria Retail Sales Performance Analysis is an end-to-end business intelligence and data analytics project developed using Microsoft Power BI. The project focuses on analyzing the sales operations of TradeFlow Nigeria, a fictional Fast-Moving Consumer Goods (FMCG) distribution company operating across five major Nigerian cities: Lagos, Abuja, Port Harcourt, Kano, and Ibadan.

The primary goal of this project is to transform raw sales data into meaningful business insights through data cleaning, data transformation, data modelling, DAX calculations, exploratory data analysis, and interactive data visualization.

The project brings together sales transactions, product information, customer details, sales representatives, and sales targets to provide a comprehensive view of the company's overall business performance.

Rather than simply presenting numbers and charts, the dashboard is designed to help business managers understand what is happening across the business, identify areas of strong and weak performance, monitor progress against sales targets, and make informed decisions.

## Table of Contents

1. [Project Overview](#project-overview)
2. [Project Objectives](#project-objectives)
3. [Dataset Description](#dataset-description)
4. [Tools and Technologies](#tools-and-technologies)
5. [Project Methodology](#project-methodology)
   - [Data Import](#data-import)
   - [Data Cleaning and Transformation](#data-cleaning-and-transformation)
   - [Data Modelling](#data-modelling)
   - [DAX Calculations](#dax-calculations)
   - [Exploratory Data Analysis](#exploratory-data-analysis)
   - [Dashboard Development](#dashboard-development)
   - [Publishing and Presentation](#publishing-and-presentation)
6. [Dashboard Structure](#dashboard-structure)
   - [Executive Summary](#executive-summary)
   - [Regional and Customer Analysis](#regional-and-customer-analysis)
   - [Product Performance](#product-performance)
   - [Sales Team and Time Intelligence](#sales-team-and-time-intelligence)
   - [EDA and Trend Analysis](#eda-and-trend-analysis)
7. [Key Business Insights](#key-business-insights)
8. [Dashboard Preview](#dashboard-preview)
9. [Project Limitations](#project-limitations)
10. [Conclusion](#conclusion)

## Project Objectives
The primary objective of this project is to develop an interactive Power BI dashboard that provides meaningful insights into TradeFlow Nigeria's retail sales performance. The specific objectives are to:
1. Analyze Overall Sales Performance: Evaluate revenue, total orders, gross profit, and other key performance indicators to understand the company's overall business performance.
2. Evaluate Regional Performance: Analyze sales contributions across different geographical regions and identify high-performing and underperforming areas.
3. Assess Product Performance: Identify top-performing products and product categories based on revenue, sales volume, and profitability.
4. Understand Customer Behaviour: Examine customer segments, purchasing patterns, and their contributions to overall sales.
5. Evaluate Sales Team Performance: Assess individual sales representatives' performance and monitor their contributions towards achieving sales targets.
6. Analyze Sales Trends: Examine monthly and yearly revenue patterns using time intelligence calculations to understand business growth and performance changes.
7. Perform Exploratory Data Analysis: Investigate data distributions, identify trends, detect unusual observations, and explore factors associated with sales performance.
8. Develop an Interactive Dashboard: Create a five-page Power BI report that presents business performance through meaningful visualizations and interactive filters.

## 3. Dataset Description

The project uses a simulated but realistic dataset designed to represent the sales operations of an FMCG distribution company.The dataset consists of five CSV files containing information about sales transactions, products, customers, sales representatives, and monthly sales targets.

### Dataset Files

| Dataset | Description |
|---|---|
| Sales.csv | Contains sales transaction records, including Order ID, Date, Product ID, Customer ID, Rep ID, Region, Units Sold, Unit Price, and Discount %. |
| Products.csv | Contains product information, including Product ID, Product Name, Category, Sub-Category, and Cost Price (NGN). |
| Customers.csv | Contains customer information, including Customer ID, Customer Name, Segment, City, State, and Region. |
| SalesReps.csv | Contains sales representative information, including Rep ID, Name, Team, Manager, Join Date, and Region. |
| Targets.csv | Contains monthly sales targets for different geographical regions. |

### Dataset Characteristics

- **Data Format:** CSV
- **Number of Source Files:** 5
- **Industry:** Fast-Moving Consumer Goods (FMCG)
- **Company:** TradeFlow Nigeria (Fictional Case Study)
- **Business Locations:** Lagos, Abuja, Port Harcourt, Kano, and Ibadan.
- **Data Type:** Simulated business dataset.
- **Additional Table:** Date Dimension table created using DAX.

The five datasets are integrated to provide a complete view of the company's sales activities and support different dimensions of business performance analysis. The raw datasets contain intentional data quality issues, including missing values, incorrect data types, duplicate records, inconsistent spellings, and unnecessary whitespace. These issues make data cleaning and preparation an important part of the project.

**Dataset Source:** [TradeFlow Nigeria Power BI Capstone Dataset](https://github.com/aica-datatrack/powerbi-capstone)

## 4. Tools and Technologies

The following tools and technologies were used throughout the project:

| Tool | Purpose |
|---|---|
| Microsoft Power BI | Used for data analysis, data modelling, dashboard development, and interactive visualizations. |
| Power Query Editor | Used for importing, cleaning, transforming, and preparing the raw datasets. |
| DAX (Data Analysis Expressions) | Used to create calculated measures, business KPIs, and time intelligence calculations. |
| Power BI Data Model | Used to establish relationships between fact and dimension tables using the Star Schema approach. |
| Power BI Service | Used for publishing, deploying, and sharing the completed Power BI report. |

## 5. Project Methodology

The project follows a structured data analytics workflow, covering data extraction, cleaning, transformation, modelling, analysis, and visualization.

### Data Import

The five CSV datasets were imported into Power BI through Power Query Editor.

The datasets include:

- Sales.csv
- Products.csv
- Customers.csv
- SalesReps.csv
- Targets.csv

Each dataset was imported separately to ensure proper inspection, transformation, and preparation before being loaded into the data model.

### Data Cleaning and Transformation

Data cleaning and transformation were performed using Power Query Editor to improve data quality, consistency, and reliability.

The following activities were addressed:

- **Handling Missing Values:** Identified null and missing values and assessed the appropriate treatment based on the affected columns.
- **Removing Duplicates:** Identified duplicate records and removed inappropriate duplicates to maintain data integrity.
- **Correcting Data Types:** Ensured that columns had appropriate data types, including text, dates, whole numbers, and decimal numbers.
- **Standardizing Text Values:** Corrected inconsistent spellings and text formatting to ensure uniformity.
- **Removing Extra Whitespace:** Applied text-cleaning transformations to eliminate unnecessary spaces.
- **Promoting Headers:** Ensured that the first row of each dataset was correctly recognized as column headers.
- **Renaming Columns:** Applied clear and consistent column names for easier identification and analysis.
- **Removing Irrelevant Columns:** Eliminated unnecessary columns that were not required for the analysis.
- **Unpivoting the Targets Table:** Converted the monthly target columns from a wide format into a structured long format, with one row for each month-region combination.

These transformations helped prepare the datasets for accurate data modelling and analysis.

### Data Modelling

A Star Schema data model was developed to organize the datasets and establish appropriate relationships between the different tables.

The Sales table serves as the central fact table, while the Products, Customers, SalesReps, Targets, and Date tables provide supporting information for analysis.

The following activities were performed:

- Identified the fact and dimension/reference tables.
- Established relationships between the relevant tables.
- Applied appropriate one-to-many relationship cardinality.
- Configured filter directions to support accurate data filtering.
- Reviewed relationships to identify potential ambiguous filter paths.
- Created a dedicated Date Dimension table using DAX.
- Added Year, Month Number, Month Name, Quarter, and Week Number columns to the Date table.
- Organized calculations in a dedicated `_Measures` table.

The resulting data model provides a structured foundation for performing accurate calculations and analyzing business performance across different dimensions.

### DAX Calculations

Data Analysis Expressions (DAX) was used to create calculated measures that support the evaluation of the company's sales performance.

A dedicated `_Measures` table was created to organize all measures in one location.

The following 12 key measures were developed:

| Measure | Description |
|---|---|
| Total Revenue | Calculates total sales revenue after applicable discounts. |
| Total Cost | Calculates the total cost of products sold. |
| Gross Profit | Calculates revenue remaining after deducting total cost. |
| Gross Profit % | Measures the percentage of revenue retained as gross profit. |
| Total Orders | Calculates the number of unique sales orders. |
| Average Order Value | Calculates the average revenue generated per order. |
| YTD Revenue | Calculates revenue generated from the beginning of the year to the selected date. |
| Revenue LY | Calculates revenue for the corresponding period in the previous year. |
| YoY Growth % | Measures the percentage increase or decrease in revenue compared with the previous year. |
| Target Achievement % | Measures the percentage of the assigned sales target achieved. |
| Revenue excl. Region Filter | Calculates revenue while removing the selected regional filter context. |
| Region Revenue Share % | Calculates the contribution of a region to overall revenue. |

The DAX calculations incorporate functions and concepts such as SUMX, RELATED, DIVIDE, DISTINCTCOUNT, CALCULATE, TOTALYTD, SAMEPERIODLASTYEAR, ALL, and filter context.

These measures provide the foundation for the dashboard's KPIs, comparisons, and business performance analysis.

### Exploratory Data Analysis

Exploratory Data Analysis (EDA) was incorporated to investigate the characteristics of the sales data, identify patterns, and uncover meaningful relationships.

The analysis focuses on:

- Examining the distribution of order values.
- Identifying potential outliers and unusual variations in sales.
- Comparing revenue distributions across geographical regions.
- Analyzing monthly and yearly sales trends.
- Investigating factors associated with higher gross profit percentages.
- Examining factors associated with higher order volumes.
- Identifying patterns and relationships that may influence business performance.

Statistical visualizations, including histograms and box-and-whisker plots, were incorporated alongside Power BI's AI-driven Key Influencers visual to support deeper analysis.

### Dashboard Development

An interactive Power BI report consisting of exactly five pages was developed to present the company's sales performance from different business perspectives.

The dashboard incorporates:

- KPI Cards
- Line Charts
- Bar Charts
- Clustered Bar Charts
- Treemaps
- Scatter Plots
- Matrix Visuals
- Maps
- Decomposition Trees
- Key Influencers
- Histograms
- Box-and-Whisker Plots
- Interactive Slicers

The report was designed to make business information easy to understand, explore, and interpret.

### Publishing and Presentation

The final stage involves preparing the completed Power BI report for presentation and deployment.

The deliverables include:

- The completed Power BI report file (.pbix).
- Screenshots of the dashboard pages.
- A recorded presentation explaining the dashboard, analytical findings, and business implications.
- An optional written summary documenting key findings, methodology, data quality issues, and limitations.

The presentation focuses on communicating insights and explaining their potential implications for business decision-making.

## 6. Dashboard Structure

The Power BI report consists of five interactive pages, each designed to address specific business questions and provide insights into different areas of the company's operations.

### Executive Summary

This page provides a high-level overview of TradeFlow Nigeria's overall sales performance.

**Key Visualizations:**

- KPI Cards displaying Total Revenue, Total Orders, Gross Profit %, YoY Growth %, and Target Achievement %.
- Line Chart showing Monthly Revenue Trends with a YTD Revenue overlay.
- Bar Chart displaying the Top 5 Products by Revenue.
- Map Visual showing Revenue Distribution by State.
- Interactive slicers for Year, Quarter, Region, and Product Category.

**Business Focus:**

To provide management with a quick overview of financial performance, revenue trends, product contributions, and progress towards sales targets.

### Regional and Customer Analysis

This page examines sales performance across different geographical regions and customer segments.

**Key Visualizations:**

- Matrix showing Revenue and Gross Profit % by Region and Customer Segment.
- Scatter Plot comparing Revenue and Total Orders per Customer, with bubble size representing Gross Profit %.
- Decomposition Tree breaking down Revenue by Region, Category, and Product.
- Clustered Bar Chart comparing Revenue against Sales Targets by Region.
- KPI Card displaying Region Revenue Share %.

**Business Focus:**

To identify high-performing regions, understand customer purchasing patterns, compare regional contributions, and uncover opportunities for improving sales performance.

### Product Performance

This page focuses on evaluating the performance of individual products and product categories.

**Key Visualizations:**

- Treemap displaying Revenue Contribution by Product Category.
- Product Performance Table showing Revenue, Cost, Gross Profit, Gross Profit %, and Units Sold.
- Line Chart showing Monthly Sales Trends by Product Category.
- Key Influencers Visual investigating factors associated with higher Gross Profit %.

**Business Focus:**

To identify top-performing products, evaluate product profitability, understand category contributions, and investigate factors influencing gross profit performance.

### Sales Team and Time Intelligence

This page evaluates sales representatives' performance and examines changes in revenue over time.

**Key Visualizations:**

- Bar Chart showing Revenue by Sales Representative, with a constant line representing the average target.
- Table displaying Rep-level KPIs, including Revenue, Orders, Average Deal Size, YTD Revenue, and YoY Growth %.
- Dynamic Card identifying the Best Performing Sales Representative within the current filter context.
- Line Chart comparing Previous-Year Revenue against Current-Year Revenue.
- Interactive slicers for Sales Representative, Manager, and Team.

**Business Focus:**

To evaluate individual sales performance, identify top-performing representatives, monitor sales productivity, and understand revenue changes over time.

### EDA and Trend Analysis

This page focuses on statistical exploration and identifying patterns, trends, and variations within the sales data.

**Key Visualizations:**

- Histogram showing the Distribution of Order Values.
- Box-and-Whisker Plot comparing Revenue Distribution across Regions.
- Time Series Line Chart showing 12-Month Rolling Revenue with a Trend Line.
- Key Influencers Visual investigating factors associated with higher Total Orders.
- Narrative Text Box presenting interpretations of the EDA findings.

**Business Focus:**

To understand sales distributions, identify unusual observations, examine trends, and investigate factors that may influence order volumes and business performance.

## 7. Key Business Insights

This section presents the major findings and discoveries from the analysis of TradeFlow Nigeria's sales data.

The insights are intended to highlight important patterns, performance differences, and opportunities identified through the dashboard.

The analysis focuses on the following areas:

- **Overall Sales Performance:** Findings relating to total revenue, profitability, order volume, and sales target achievement.
- **Regional Performance:** Identification of regions with the highest and lowest sales contributions.
- **Product Performance:** Identification of products and categories generating the highest revenue and gross profit.
- **Customer Analysis:** Insights into customer segments and their contributions to overall sales.
- **Sales Team Performance:** Identification of high-performing sales representatives and differences in individual performance.
- **Sales Trends:** Findings relating to monthly revenue patterns, year-over-year growth, and changes in business performance.
- **Exploratory Data Analysis:** Observations relating to order value distributions, outliers, regional variations, and factors associated with higher order volumes and profitability.

**Key Findings:**

•	Trade-Flow Nigeria generated total revenue of ₦214.45 million from 4,500 orders, with a Gross Profit of ₦74.26 million and a Gross Profit Margin of 34.63%, indicating healthy profitability.
•	The company achieved only 18.76% of its sales target, suggesting a significant gap between actual performance and planned revenue.
•	Year-over-Year (YoY) Revenue Growth was 47.20%, showing strong improvement compared to the previous year despite missing the sales target.
•	Beverages was the highest-performing product category, contributing approximately ₦85 million in revenue, while Health & Wellness recorded the lowest sales.
•	Chivita 100% Orange 1L emerged as the top-selling product by revenue (about ₦15.3 million).
•	Lagos generated the highest regional revenue (approximately ₦44.69 million), while Ibadan recorded the lowest among the five regions.
•	Sule Maikano was identified as the best-performing sales representative based on total revenue generated.
•	Exploratory Data Analysis (EDA) showed that most order values are concentrated at the lower end of the distribution, with a few high-value transactions acting as outliers. The rolling 12-month revenue trend remained relatively stable with slight upward movement over time.

These findings will provide management with a clearer understanding of business performance and areas that may require attention or improvement.

## 8. Dashboard Preview

The following section showcases the five pages of the completed TradeFlow Nigeria Retail Sales Performance Dashboard.

Each dashboard page provides a different perspective on the company's sales operations, allowing users to explore business performance through interactive visualizations.

### Page 1: Executive Summary

[<img width="873" height="494" alt="AICA 3" src="https://github.com/user-attachments/assets/7dff7ac9-12d7-4627-af03-f3dee0971e17" />]

### Page 2: Regional and Customer Analysis

[<img width="878" height="492" alt="AICA 2" src="https://github.com/user-attachments/assets/add7ea42-f513-4305-8b4c-bcd0815b35d8" />]

### Page 3: Product Performance

[<img width="880" height="491" alt="AICA 4" src="https://github.com/user-attachments/assets/b612e8d6-bdfa-4b94-9e64-dbb99a05ebc0" />
]

### Page 4: Sales Team and Time Intelligence

[<img width="878" height="497" alt="AICA 1" src="https://github.com/user-attachments/assets/f673f91f-85c1-4905-9592-73b27accdd98" />
]

### Page 5: EDA and Trend Analysis

[<img width="879" height="497" alt="image" src="https://github.com/user-attachments/assets/f89f0ae5-3a2c-4019-8da6-4edae25f9f97" />
]

## 9. Project Limitations

Although this project provides a comprehensive analysis of TradeFlow Nigeria's sales performance, certain limitations should be considered when interpreting the findings.
1. **Historical Data Analysis:** The analysis is based only on historical sales data and does not account for external factors such as inflation, competitor actions, seasonal events, or supply chain disruptions.
2.	Sales targets appear significantly higher than actual revenue, resulting in a low Target Achievement percentage; this may reflect the structure of the sample dataset rather than actual business performance.
3.	Forecasting and trend analysis are limited by the available time period and should be interpreted as indicative rather than predictive.
4. **Simulated Dataset:** The analysis is based on simulated business data rather than actual sales records from a real FMCG company. Therefore, the findings represent the dataset's characteristics and should not be interpreted as actual company performance.
5. **Limited Data Sources:** The analysis is restricted to the five datasets provided: Sales, Products, Customers, Sales_Reps, and Targets. Additional information, such as inventory levels, operating expenses, marketing activities, and supply chain costs, could provide a broader understanding of business performance.
6. **Data Quality Considerations:** The original datasets contain intentional data quality issues. Although data cleaning and transformation techniques are applied, the treatment of missing or inconsistent information may influence certain analytical results.
7. **Limited Business Context:** Since TradeFlow Nigeria is a fictional company, some business decisions and operational circumstances cannot be fully validated against real-world company information.

These limitations are important when interpreting the results and considering how the analysis could be expanded in a real business environment.

## 10. Conclusion

The TradeFlow Nigeria Retail Sales Performance Analysis project demonstrates how raw business data can be transformed into meaningful insights using Microsoft Power BI.

Through data cleaning, transformation, modelling, DAX calculations, Exploratory Data Analysis, and interactive visualization, the project provides a structured approach to understanding different aspects of the company's sales operations.

The five-page dashboard brings together important business performance indicators, enabling the exploration of revenue trends, product profitability, regional contributions, customer segments, and sales team performance.

Beyond the technical development of the dashboard, the project highlights the importance of using data to answer business questions, identify performance gaps, uncover opportunities, and support informed decision-making.

Ultimately, this project demonstrates the practical application of data analytics and business intelligence in transforming complex datasets into clear, understandable, and actionable business information.

---

**Project Information**

- **Project Name:** TradeFlow Nigeria – Retail Sales Performance Analysis & Dashboard
- **Project Category:** Business Intelligence and Data Analytics
- **Industry:** Fast-Moving Consumer Goods (FMCG)
- **Organization:** TradeFlow Nigeria (Fictional Case Study)
- **Primary Tool:** Microsoft Power BI
- **Project Type:** Individual Capstone Project
- **Program:** AI Community Africa – Data Analysis Track

Thank you
