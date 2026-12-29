# Beverage Sales Performance Analysis
### Table of Contents
- [Project Overview](#Project-Overview)
- [Problem Statement](#problem-statement)
- [Project Objective](#Project-Objective)
- [The Data](#the-data)
- [Tools](#tools)
- [Data Preparation](#data-preparation)
- [Exploratory Data Analysis](#exploratory-data-analysis)
- [Insights](#insights)
- [Dashboard](#dashboard)
- [Recommendations](#recommendations)




### Project Overview
This project presents an analysis of Month-to-Date (MTD) Beverage (Lucozade & Ribenna) Sales Performance, focusing on evaluating sales results, monitoring target achievement, and assessing the productivity of the sales team.
The analysis examines sales value and volume, account-level contributions, target performance, and individual sales representative productivity to provide a clear understanding of business performance within the reporting period.
Through data cleaning, transformation, analysis, and interactive dashboard development, the project converts raw sales data into structured and reliable information, making it easier to track performance, identify gaps, and understand the factors influencing sales outcomes.
The dashboard serves as a performance monitoring and reporting tool, providing relevant insights to support management reviews, improve sales execution, and inform business decisions.

### Problem Statement
Monitoring sales performance across beverage accounts requires accurate and timely information to understand business progress and identify areas that need attention.
However, without a structured reporting process, it can be challenging to:
- Monitor sales performance against assigned targets.
- Identify high-performing and underperforming sales representatives.
- Track sales value and volume across accounts.
- Understand the level of sales team productivity.
- Identify gaps between expected and actual performance.
- Provide management with timely insights for decision-making.
This project addresses these challenges by developing a structured approach to sales performance analysis and visual reporting.

### Project Objective
The project aims to:
- Evaluate Month-to-Date (MTD) sales performance across beverage accounts.
- Measure sales achievement against assigned targets and assess overall target attainment.
- Analyse sales value and volume to understand sales contributions and performance trends.
- Assess individual sales representative performance and overall team productivity.
- Examine account-level performance to identify variations in sales contribution and areas requiring attention.
- Identify performance gaps and opportunities to improve sales execution.
- To develop an interactive dashboard that supports performance monitoring, reporting, and informed business decision-making.

### The Data
The project uses structured sales and performance data extracted from a Sales Force Automation (SFA) platform. The dataset contains information relating to beverage account activities, sales dispatches, outlet creation, sales rep information, sales manager information, distributors information, as well as SKU providing the foundation for analysing sales trends, target achievement, account contributions, and sales team productivity.

### Tools
The following tools were used throughout the project to support data preparation, analysis, and visualisation:

  - Microsoft Excel: Used for initial data inspection, cleaning, and preprocessing.
  - Power Query: Applied for advanced data cleaning, transformation, and preparation.
  - Pivot Tables: To summarize data, aggregate key metrics, and analyze sales performance across different categories.
  - Microsoft Power BI: This is utilized to develop interactive visualizations and dashboards for monitoring sales performance and presenting key insights.

### Data Preparation
The process began with extracting the needed dataset from the Sales Force Automation (SFA) platform, which serves as the primary system used by field sales representatives to record and manage their daily sales activities. The extracted data provided the foundation for assessing beverage sales performance, target achievement, account contributions, and sales team productivity. These 3 distinct dataset were generated Activity dump, Sales dump, and Retailer dump.
After downloading these dataset, it was then opened in Excel, and various steps were taken to be sure it was ready for analysis.

  - Completeness: Missing records, blank fields and null values were properly checked to ensure that important fields or information are not missing.
  - Accuracy check: Sales values, quantities and representative details are checked to ensure they are accurate for proper reporting.
  - Consistency: To check for standardization of names, dates, SKUs and classifications.
  - Validity: Making sure the reporting dates, data types and acceptable field values are valid.
    
Furthermore, i proceeded by turning each of these dataset into a pivot table for summarizing the important columns, and for aggregating key metrics. For example, i make use of the pivot table to summarize the number of calls made by each reps by getting the sales rep-id, by the distinct count of customer br-id using the Activity dataset. This gives the number of calls made by each reps on a daily basis and this also lead to getting their effective coverage.

After converting the three dataset (Activity Dump, Dispatch Dump, and Retailer Dump) for summarization into pivot table, then i proceeded to use formula to bring in result from the summarized pivot table into my prepared automated tracker which shows the tracking KPIs for sales reps, ZSM (Zonal Sales Manager), and ASM (Area Sales Manager). It shows the result that the total KPI result for each sales rep must also be the same for the rep's ASM information, and ZSM information as well. The process is fullDy automated to ensure consistency across the Reps, ASM, and ZSM tabs of the tracker, with all reported results aligned across the three levels.

<img width="1833" height="576" alt="image" src="https://github.com/user-attachments/assets/b4e8fb22-0850-4498-bdf3-2507476d69f3" />

### Key FMCG Terminologies and KPI Definitions
- SKU (Stock Keeping Unit): A unique identifier used to distinguish a particular product or product variant.
- Call Made: A sales representative's visit or recorded engagement with a customer or outlet.
- Productive Call: The proportion of qualifying calls made that result in a productive outcome, that is visit that transformed into sales.
- FTIC (First Time In Call): This refers to the first recorded check-in made by a sales representative at an assigned outlet during the day. It is used to monitor the representative's first field activity and adherence to the expected reporting time, which is typically before 9:00 a.m.
- CFT (Customer Facing Time): Customer facing time is the expected daily working hours a sales representative is required to spend in the field, engaging with customers and carrying out assigned sales activities.
- Universe Target: This means the assigned total outlets each of the sales representative are expected to have in their routes.
- Universe Actual: Universe Actual or Total Universe is the total number of outlets each sales representative is currently managing within their designated routes.
- Effective Coverage: Effective Coverage means total unique outlet visit by sales representative within a reporting period, such as Month to Date (MTD).
- Productive Coverage: Productive coverage is the unique outlet sold into by sales representative within a reporting period, such as Month to Date (MTD).
- Value Target: This refer to the predetermined monetary sales goal assigned to a sales representative unit within a specified period.
- Sales Value: This is the total monetary worth of products sold within a specified period, usually calculated by multiplying the quantity of products sold by their respective selling prices.
