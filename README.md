# Sales Stocks Analysis 
## Table of Contents

Update README.md
* [Project Overview](#project-overview)
* [Tools & Technologies](#tools--technologies)
* [Dataset Overview](#dataset-overview)
* [Data Cleaning Process](#data-cleaning-process)
* [Exploratory Analysis](#exploratory-analysis)
* [Power BI Dashboard](#power-bi-dashboard)
* [Key Insights](#key-insights)
* [Recommendations](#recommendations)
9 months ago

Update README.md
9 months ago

Create README.md
### Project Overview
This project analyzes retail stock sales data to uncover trends in revenue, product performance, regional sales, and profitability.
Using SQL for data exploration, Excel for transformation, and Power BI for visualization, the project turns raw transaction records into actionable business insights.
### Tools & Technologies
1. SQL (PostgreSQL / MySQL / SQLite)
2. Excel
3. Power BI
4. Jupyter Notebook or DBeaver for SQL querying
### Dataset Overview
Columns:
Date, Product_ID, Product_Name, Category, Region, Units_Sold, Unit_Price, Total_Sales, Cost_Price, Profit
Sample Preview
| Date|	Product_Name  |	Region	|Units_Sold |	Unit_Price |	Total_Sales	Profit |
|----|--------------|---------|---------|---------|---------|
| 2023-01-05 |	Phone A	| East	| 320	| 199.99 |	63,997	| 11,500 |
| 2023-02-10	| Laptop B	|West |	102	|799.99	| 81,598	| 15,200 |
### Data Cleaning Process
- Converted Date to proper datetime format
- Removed missing or invalid values
- Created new calculated fields:
- Revenue = Units_Sold * Unit_Price
- Profit_Margin = Profit / Revenue
### Exploratory Analysis 
1. Monthly Revenue Trend
```sql
SELECT 
    DATE_TRUNC('month', Date) AS Month, 
    SUM(Units_Sold * Unit_Price) AS Total_Revenue
FROM stock_sales
GROUP BY Month
ORDER BY Month;
```
2. Top 5 Products by Total Sales
```sql
SELECT 
    Product_Name, 
    SUM(Total_Sales) AS Revenue
FROM stock_sales
GROUP BY Product_Name
ORDER BY Revenue DESC
LIMIT 5;
```
3. Revenue by Region
```sql
SELECT 
    Region, 
    SUM(Total_Sales) AS Revenue
FROM stock_sales
GROUP BY Region
ORDER BY Revenue DESC;
```
4. Profitability by Category
```sql
SELECT 
    Category, 
    SUM(Profit) AS Total_Profit, 
    ROUND(SUM(Profit) / SUM(Units_Sold * Unit_Price), 2) AS Profit_Margin
FROM stock_sales
GROUP BY Category;
```
### Power BI Dashboard
The Power BI dashboard includes the following visuals:
- Revenue and profit over time
- Regional sales performance
- Best and worst-performing products
- Monthly and quarterly growth trends
- Profit margins by category
- Interactive filters for product and region comparison
  
<  />
### Key Insights
1. The West region consistently generated the highest revenue.
> US had the highest revenue in the west
2. Phones sold in large quantities but had lower profit margins.
3. Profitability peaked during the fourth quarter due to seasonal sales.
4. Some products with high units sold contributed less to total profit.
### Recommendations
* Shift focus to high-margin categories such as laptops and accessories.
* Revisit pricing strategies for low-margin but high-volume items.
* Apply successful regional strategies from the West to other underperforming areas.
* Plan inventory and promotions ahead of the fourth quarter to maximize seasonal gains.
Dataset Source

