# Sales-Analysis-SQL-
Sales Analysis (SQL)

# SQL Project Title: Sales-Analysis-SQL-

Brief 1–2-sentence summary of the business problem or dataset you analyzed.

## Visual Output

![](Github_Code_1.png)	


## Visual Output

![](Github_Code_1_Output.png)	

## Tools Used
* SQL (replace with your dialect: PostgreSQL / MySQL / SQL Server / DuckDB)
* GitHub

## SQL Code
```sql
-- Paste your SQL code here
-- List of all current Sales Representatives in the European territory. the following fields: 
-- Include Full employee First_Name, Last_Name, Employee Title, Currency Name and total sales amount. 
-- sorted by Employee First_Name and Sales Amount.

----
-- 1. KPI Cards
SELECT CAST(SUM(SalesAmount) AS DECIMAL(18, 2)) AS TotalRevenue
FROM FactInternetSales;

SELECT CAST(SUM(TotalProductCost) AS DECIMAL(18, 2)) AS TotalProductionCost
FROM FactInternetSales;

SELECT CAST(SUM(SalesAmount) - SUM(TotalProductCost) AS DECIMAL(18, 2)) AS TotalProfit
FROM FactInternetSales;

SELECT SUM(OrderQuantity) AS TotalOrderQuantity
FROM FactInternetSales;

-- 2. Revenue Trend Over the Month (Line Chart)
SELECT
    dt.CalendarYear,
    dt.MonthNumberOfYear,
    dt.EnglishMonthName,
    CAST(SUM(fs.SalesAmount) AS DECIMAL(18, 2)) AS TotalRevenue
FROM FactInternetSales AS fs
JOIN DimDate AS dt
    ON fs.OrderDateKey = dt.DateKey
GROUP BY
    dt.CalendarYear,
    dt.MonthNumberOfYear,
    dt.EnglishMonthName
ORDER BY
    dt.CalendarYear ASC,
    dt.MonthNumberOfYear ASC;

-- 3. Total Sales Order Quantity by Category (Bar Chart)
SELECT
    pc.EnglishProductCategoryName AS ProductCategory,
    SUM(fs.OrderQuantity) AS TotalOrderQuantity
FROM FactInternetSales AS fs
JOIN DimProduct AS pr
    ON fs.ProductKey = pr.ProductKey
JOIN DimProductSubcategory AS sb
    ON pr.ProductSubcategoryKey = sb.ProductSubcategoryKey
JOIN DimProductCategory AS pc
    ON sb.ProductCategoryKey = pc.ProductCategoryKey
GROUP BY pc.EnglishProductCategoryName
ORDER BY TotalOrderQuantity DESC;

-- 4. Revenue by Product Category
SELECT
    pc.EnglishProductCategoryName AS ProductCategory,
    CAST(SUM(fs.SalesAmount) AS DECIMAL(18, 2)) AS TotalRevenue
FROM FactInternetSales AS fs
JOIN DimProduct AS pr
    ON fs.ProductKey = pr.ProductKey
JOIN DimProductSubcategory AS sb
    ON pr.ProductSubcategoryKey = sb.ProductSubcategoryKey
JOIN DimProductCategory AS pc
    ON sb.ProductCategoryKey = pc.ProductCategoryKey
GROUP BY pc.EnglishProductCategoryName
ORDER BY TotalRevenue DESC;

-- 5. Top 10 Products by Sales Order Quantity (with Revenue, Profit & Margin %)
WITH ProductMetrics AS (
    SELECT
        pr.ProductKey,
        pr.EnglishProductName AS Product,
        SUM(fs.OrderQuantity) AS TotalOrderQuantity,
        SUM(fs.SalesAmount) AS TotalRevenue,
        SUM(fs.SalesAmount) - SUM(fs.TotalProductCost) AS Profit
    FROM FactInternetSales AS fs
    JOIN DimProduct AS pr
        ON fs.ProductKey = pr.ProductKey
    GROUP BY
        pr.ProductKey,
        pr.EnglishProductName
)
SELECT TOP (10)
    Product,
    TotalOrderQuantity,
    CAST(TotalRevenue AS DECIMAL(18, 2)) AS TotalRevenue,
    CAST(Profit AS DECIMAL(18, 2)) AS Profit,
    CAST((Profit * 100.0) / NULLIF(TotalRevenue, 0) AS DECIMAL(5, 2)) AS ProfitMarginPct
FROM ProductMetrics
ORDER BY TotalOrderQuantity DESC;

-- 6. Revenue by Sub-Category (Top 20)
SELECT TOP (20)
    sb.EnglishProductSubcategoryName AS ProductSubcategory,
    pc.EnglishProductCategoryName AS ProductCategory,
    CAST(SUM(fs.SalesAmount) AS DECIMAL(18, 2)) AS TotalRevenue
FROM FactInternetSales AS fs
JOIN DimProduct AS pr
    ON fs.ProductKey = pr.ProductKey
JOIN DimProductSubcategory AS sb
    ON pr.ProductSubcategoryKey = sb.ProductSubcategoryKey
JOIN DimProductCategory AS pc
    ON sb.ProductCategoryKey = pc.ProductCategoryKey
GROUP BY
    sb.EnglishProductSubcategoryName,
    pc.EnglishProductCategoryName
ORDER BY TotalRevenue DESC;

-- 7. Top Customer by Revenue
SELECT TOP (1) WITH TIES
    CONCAT_WS(' ', cs.FirstName, cs.LastName) AS CustomerName,
    CAST(SUM(fs.SalesAmount) AS DECIMAL(18, 2)) AS TotalRevenue
FROM FactInternetSales AS fs
JOIN DimCustomer AS cs
    ON fs.CustomerKey = cs.CustomerKey
GROUP BY
    cs.CustomerKey,
    cs.FirstName,
    cs.LastName
ORDER BY TotalRevenue DESC;

-- 8. Top Customer by Sales Order Quantity
SELECT TOP (1) WITH TIES
    CONCAT_WS(' ', cs.FirstName, cs.LastName) AS CustomerName,
    SUM(fs.OrderQuantity) AS TotalOrderQuantity
FROM FactInternetSales AS fs
JOIN DimCustomer AS cs
    ON fs.CustomerKey = cs.CustomerKey
GROUP BY
    cs.CustomerKey,
    cs.FirstName,
    cs.LastName
ORDER BY TotalOrderQuantity DESC;
## Visual Output

![](Github_Code_1_Output.png)	
## Visual Output

![](Github_Code_1_Output.png)	

## Tools Used
* SQL (replace with your dialect: PostgreSQL / MySQL / SQL Server / DuckDB)
* GitHub

## SQL Code
```sql
-- Paste your SQL code here
SELECT *
FROM your_table
LIMIT 10;
