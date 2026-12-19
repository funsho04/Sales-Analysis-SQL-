# Sales-Analysis-SQL-
Sales Analysis (SQL)

# SQL Project Title: Sales-Analysis-SQL-

Brief 1–2-sentence summary of the business problem or dataset you analyzed.

## Visual Output
![](Github_Code_1.png)	


## Visual Output

SELECT TOP(100) a.FirstName, a.LastName, a.Title, b.SalesTerritoryGroup, e.CurrencyName, CAST(SUM(SalesAmount) AS DECIMAL(10,2)) AS Total_Sales
    FROM DimEmployee a
        JOIN DimSalesTerritory b 
            ON a.SalesTerritoryKey = b.SalesTerritoryKey
        JOIN FactInternetSales c
            ON c.SalesTerritoryKey = a.SalesTerritoryKey
        JOIN DimCurrency e 
            ON c.CurrencyKey = e.CurrencyKey
WHERE a.Title = 'Sales Representative' AND b.SalesTerritoryGroup = 'Europe'
GROUP BY a.FirstName, b.SalesTerritoryGroup, a.Title, a.LastName, e.CurrencyName
ORDER BY 1 ASC, 6 DESC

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
SELECT TOP(100) a.FirstName, a.LastName, a.Title, b.SalesTerritoryGroup, e.CurrencyName, CAST(SUM(SalesAmount) AS DECIMAL(10,2)) AS Total_Sales
    FROM DimEmployee a
        JOIN DimSalesTerritory b 
            ON a.SalesTerritoryKey = b.SalesTerritoryKey
        JOIN FactInternetSales c
            ON c.SalesTerritoryKey = a.SalesTerritoryKey
        JOIN DimCurrency e 
            ON c.CurrencyKey = e.CurrencyKey
WHERE a.Title = 'Sales Representative' AND b.SalesTerritoryGroup = 'Europe'
GROUP BY a.FirstName, b.SalesTerritoryGroup, a.Title, a.LastName, e.CurrencyName
ORDER BY 1 ASC, 6 DESC
## Visual Output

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
