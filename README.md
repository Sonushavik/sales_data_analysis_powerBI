# Retail Sales Performance Analysis Dashboard | Power BI

## Project Overview

This project is an interactive Sales Data Analysis Dashboard developed using Power BI to analyze and visualize retail sales performance. The dashboard provides meaningful business insights by tracking key metrics such as Sales, Profit, Quantity Sold, Discount, and Net Sales across different products, customers, cities, and promotional categories.

The main objective of this project is to help businesses monitor performance, identify sales trends, compare results between different time periods, and make data-driven decisions. The dashboard includes dynamic filters, KPI cards, trend analysis, and comparative visualizations to improve reporting and business analysis.

The project also demonstrates practical implementation of data cleaning, data modeling, relationship creation, Power Query transformations, DAX measures, and interactive dashboard design in Power BI.

![Dashboard overview](dashboard_preview.png)

## Business Problems Solved

This Power BI dashboard analyzes sales performance and solves the following business problems:

1) Top/Bottom 5 product by Sales/Profit/Quantity Sold.
2) How do sales trends vary over time (daily, monthly, quarterly, annually) ?
3) Show relationship between sales & profit.
4) Compare sales/profit/quantity sold between any two periods selected by the user.
5) Average discount offered in each discount category.
6) Total number of orders.
7) Show Sales/Profit/Discount/Net Sales/All remaining fields for each order that could be filtered using visual filters. (Product/Date/Customer ID/Promotion Categories)
8) Show sales by different cities.

[View Report](sales_data_analysis.pdf)

## Tools and Technologies

        Excel
        Power Query
        Power BI
        Dax
        Data Modelling

## Dataset Information

The Dataset Contains 4 tables

        i.      Dim Customers (Customer ID	Customer Name	City	State	Pincode	EmailID	Phone Number)

        ii. Dim Product ProductID	Product Name	Product Line	Price (INR))

        iii. Dim Promotion PromotionID	Promotion Name	Ad Type	Coupon Code	Price Reduction Type)

        iv. Fact Table 
        (Date (dd/mm/yyyy)	CustomerID	PromotionID	Product ID	Units Sold	Price Per Unit	Total Sales	Discount Percentage	Discount Value	Net Sales)

## View Dataset

[View Dataset](Store+Data.xlsx)

## Data Model
 
![View Data Model](data_model.png)

## Functions, formula and concept used in this project

        i.  Data Profiling 
        ii. Data Cleaning
        iii. Table Join
        iv. Relationship Creation 
        v. Filter Behaviour (Unidirection, Bidirection)
        vi. Custom Column
        vii. New Date Table
        
        function - 
        Date table1 = CALENDARAUTO()

        Measures - 
        ```DAX
         Sum of Net Sales = CALCULATE(SUM('Fact Table'[Net Sales]),ALL('Date table1'[Date]),USERELATIONSHIP('Date Table2'[Date],'Fact Table'[Date (dd/mm/yyyy)]))
         ```

        ```DAX
        Sum of Profit = CALCULATE(sum('Fact Table'[Profit]),ALL('Date table1'[Date]),USERELATIONSHIP('Date Table2'[Date],'Fact Table'[Date (dd/mm/yyyy)]))
        ```
        ```DAX
        Sum of Unit Solds = CALCULATE(sum('Fact Table'[Units Sold]),all('Date table1'[Date]),USERELATIONSHIP('Date Table2'[Date],'Fact Table'[Date (dd/mm/yyyy)]))
        ```
        ```DAX
        Sum DIm = SUM('Fact Table'[Net Sales])
        ````

## Project file

[Download pbix File](sales_data_analysis.pbix)

## Author

Sonu
