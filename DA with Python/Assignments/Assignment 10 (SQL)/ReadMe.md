# Assignment 10 – GROUP BY & Subqueries

## Institute & Student Information

| Particulars      | Details                               |
| ---------------- | ------------------------------------- |
| **Institute**    | SMIT (Saylani Mass IT Training)       |
| **Faculty**      | Sir Ayan Hussain                      |
| **Course**       | Data Analytics with Python (DAP)      |
| **Student Name** | Muhammad Sarosh Faheem                |
| **Assignment**   | Assignment 10 – GROUP BY & Subqueries |
| **Database**     | BikeStores                            |
| **Technology**   | MySQL                                 |

---

## 1. Introduction

In this assignment, we explored two important SQL concepts: **GROUP BY and Subqueries**.

These concepts are essential in database management and data analytics because they allow us to organize, summarize, filter, and analyze large amounts of structured data.

Throughout this assignment, we worked with the BikeStores database and explored how aggregate functions, grouping techniques, joins, and nested queries can be used to retrieve meaningful business information.

The primary objective was to understand how SQL can transform raw database records into meaningful analytical insights.

## 2. Learning Objectives

By completing this assignment, we learned how to:

* Perform calculations using SQL Aggregate Functions.
* Understand the difference between COUNT(*) and COUNT(column).
* Group records using the GROUP BY clause.
* Combine multiple tables using JOINs and aggregate functions.
* Filter grouped records using the HAVING clause.
* Understand the differences between WHERE and HAVING.
* Write subqueries using IN and NOT IN.
* Implement scalar subqueries for dynamic comparisons.
* Use derived tables through subqueries in the FROM clause.
* Implement correlated subqueries in the SELECT clause.
* Combine multiple SQL concepts to solve complex analytical problems.

---

## 3. Aggregate Functions

Aggregate functions perform calculations on multiple records and return a single summarized value.

They are particularly useful when analyzing sales, inventory, customers, orders, and financial transactions.

### Common Aggregate Functions

| Function    | Description                                                |
| ----------- | ---------------------------------------------------------- |
| **COUNT()** | Counts rows or non-NULL values, depending on its usage.    |
| **SUM()**   | Calculates the total of non-NULL numeric values.           |
| **AVG()**   | Calculates the average of non-NULL numeric values.         |
| **MIN()**   | Returns the minimum non-NULL value from a dataset.         |
| **MAX()**   | Returns the maximum non-NULL value from a dataset.         |

Except for COUNT(*), these aggregate functions ignore NULL values. If there are no non-NULL values to aggregate, SUM(), AVG(), MIN(), and MAX() return NULL.

### GROUP BY with JOINs: What We Learned

* Aggregate functions help summarize large datasets.
* They reduce multiple records into meaningful numerical information.
* They are commonly used in business reporting and data analytics.
* They help calculate sales quantities, average prices, minimum values, maximum values, and total transactions.

---

## 4. COUNT(*) vs COUNT(column)

Both COUNT(*) and COUNT(column) are used to count records, but they behave differently when dealing with NULL values.

### COUNT(*)

Counts every row, even when one or more columns in that row contain NULL.

### COUNT(column)

Counts only those records where the specified column contains a non-NULL value.

### Understanding NULL Values

NULL represents missing or unavailable information in a database.

SQL provides two important conditions for identifying NULL values:

* **IS NULL:** Identifies records where a particular column contains NULL.
* **IS NOT NULL:** Identifies records where a particular column contains an actual value.

### What We Learned

* COUNT(*) counts all records.
* COUNT(column) ignores NULL values.
* NULL values must be handled carefully during data analysis.
* Understanding missing data is important for maintaining database accuracy and data quality.

---

## 5. GROUP BY Clause

The GROUP BY clause organizes records into groups based on one or more specified columns.

It is commonly used with aggregate functions to generate summarized reports.

### GROUP BY Key Concepts

* Groups records that share the same column values.
* Supports grouping by one or multiple columns.
* Commonly works with aggregate functions.
* Allows summarized information to be sorted using ORDER BY.
* Helps generate analytical reports from large datasets.

### GROUP BY: What We Learned

GROUP BY is particularly useful when we need summarized information instead of individual database records.

It helps analyze product sales, customer distribution, order statistics, and employee performance.

---

## 6. GROUP BY with JOINs

In this assignment, we learned how to combine multiple database tables using JOINs and perform aggregate calculations on the resulting records.

Business information is often distributed across multiple related tables. Therefore, combining tables is necessary to generate comprehensive analytical reports.

### Scalar Subquery Key Concepts

* **INNER JOIN:** Returns records that have matching values in both related tables.

* **LEFT JOIN:** Returns all records from the left table and matching records from the right table. If no matching record exists, the right-side columns contain NULL values.

* **COUNT(DISTINCT):** Counts unique non-NULL values while ignoring duplicates.

This is particularly important when multiple records are associated with the same transaction.

* **COALESCE():** Returns the first non-NULL value from a list of expressions. It is useful when handling missing numerical values and replacing NULL with an alternative value.

### What We Learned About GROUP BY with JOINs

* JOINs allow us to combine information from multiple related tables.
* GROUP BY helps summarize the combined information.
* DISTINCT prevents duplicate values from affecting calculations.
* LEFT JOIN helps retain records even when related information is unavailable.
* COALESCE helps maintain meaningful numerical results when NULL values occur.

These concepts are particularly useful for customer analytics, sales reporting, financial analysis, and operational reporting.

---

## 7. HAVING Clause

The HAVING clause is used to filter grouped records based on aggregate conditions.

Unlike WHERE, which filters individual records before grouping, HAVING filters groups after aggregation.

### HAVING Clause Key Concepts

* HAVING works with GROUP BY.
* It filters aggregated results.
* It supports aggregate functions such as COUNT(), SUM(), AVG(), MIN(), and MAX().
* It helps identify groups that satisfy specific numerical conditions.

### WHERE vs HAVING

| WHERE                                     | HAVING                                   |
| ----------------------------------------- | ---------------------------------------- |
| Filters individual records.               | Filters grouped records.                 |
| Applied before GROUP BY.                  | Applied after GROUP BY.                  |
| Commonly filters regular column values.   | Commonly filters aggregate calculations. |
| Cannot directly filter aggregate results. | Can filter aggregate results.            |

### What We Learned About Derived Tables

WHERE and HAVING perform different filtering operations.

WHERE filters records before grouping, whereas HAVING filters the resulting groups after aggregate calculations.

This distinction is important when working with large datasets and analytical conditions.

---

## 8. WHERE + GROUP BY + HAVING Together

We also learned how to combine WHERE, GROUP BY, and HAVING to perform advanced analytical operations.

Each clause has a different responsibility within the query execution process.

### Understanding the Execution Logic

1. **FROM and JOIN:** Identify the required tables and combine related rows.
2. **WHERE:** Filters individual rows before grouping.
3. **GROUP BY:** Organizes the filtered rows into groups.
4. **HAVING:** Filters groups based on aggregate conditions.
5. **SELECT:** Calculates and returns the requested expressions.
6. **DISTINCT:** Removes duplicate result rows when specified.
7. **ORDER BY:** Sorts the result rows.
8. **LIMIT:** Restricts the number of rows returned when specified.

This is the logical processing order, which can differ from the order in which clauses are written in a SQL statement.

## 9. Introduction to Subqueries

A subquery is a SQL query nested inside another SQL query.

The inner query retrieves information that the outer query uses to filter, calculate, or retrieve additional information.

Subqueries are useful when a problem requires information from one table to determine which records should be selected from another table.

### Common Types of Subqueries

| Type                    | Description                                                 |
| ----------------------- | ----------------------------------------------------------- |
| **Subquery in WHERE**   | Filters records using results retrieved from another query. |
| **Scalar Subquery**     | Returns one column from at most one row as a scalar value.  |
| **Subquery in FROM**    | Defines a derived table for the outer query.                |
| **Subquery in SELECT**  | Calculates additional information as part of the output.    |
| **Correlated Subquery** | References columns from the outer query.                    |

## 10. Subqueries in WHERE Using IN

The IN operator checks whether a value exists within a list of values returned by a subquery.

It is particularly useful when the inner query returns multiple records.

### IN Key Concepts

* IN checks whether a value matches any value returned by the subquery.
* The inner query retrieves the required filtering values.
* The outer query uses those values to retrieve matching records.
* It can be used across related database tables.

## 11. Scalar Subqueries

A scalar subquery returns a single value.

It is commonly used when comparing individual records against an overall calculated value.

### Key Concepts

* A scalar subquery returns one column from at most one row.
* It can calculate averages, minimums, maximums, and other aggregate results.
* Its result can be used in comparison conditions.
* It eliminates the need to manually calculate and hardcode values.

If a scalar subquery returns more than one row, MySQL raises an error. If it returns no rows, its value is NULL.

## 12. NOT IN and NULL Handling

The NOT IN operator retrieves records whose values do not exist in the result returned by a subquery.

It is particularly useful for identifying records that do not have corresponding relationships in another table.

### NOT IN Key Concepts

* NOT IN excludes matching values.
* It can identify customers without orders.
* It can identify products that have never been ordered.
* NULL values must be handled carefully inside the subquery.

### Importance of NULL Handling

When a subquery used with NOT IN returns a NULL value, a comparison that finds no match evaluates to UNKNOWN rather than TRUE. As a result, the outer query may return no rows.

Therefore, filtering out NULL values inside the subquery is important to ensure the expected results.

## 13. Subqueries in FROM (Derived Tables)

A derived table is a temporary result set created by placing a subquery inside the FROM clause.

It behaves like a table within the outer query and allows further calculations to be performed on previously summarized information.

### Derived Table Key Concepts

* A derived table is generated through an inner query.
* It provides summarized or filtered information to the outer query.
* The outer query can perform additional aggregate calculations.
* Every derived table must have an alias.
* It helps simplify complex analytical operations.

## 14. Subqueries in SELECT

Subqueries can also be placed inside the SELECT clause to calculate additional information for individual records.

They allow us to retrieve original table information alongside dynamically calculated values.

### SELECT Subquery Key Concepts

* Subqueries in SELECT can generate calculated columns.
* They can retrieve additional information related to each record.
* They can perform aggregate calculations.
* They are useful for detailed analytical reports.

### What We Learned About Subqueries in SELECT

Subqueries in SELECT help enrich query results without requiring every calculation to be performed through separate queries.

They are useful for product sales analysis, order statistics, and price comparisons.

---

## 15. Correlated Subqueries

A correlated subquery is a subquery that references a column from the outer query.

Unlike an independent subquery, it depends on the current row being processed by the outer query.

### Correlated Subquery Key Concepts

* A correlated subquery references columns from the outer query.
* Its result depends on the current outer record.
* It is commonly used to calculate related information for individual records.
* It can be used in SELECT and WHERE clauses.

### What We Learned About Correlated Subqueries

Correlated subqueries allow us to perform record-level calculations based on related data.

However, they may become computationally expensive when working with large datasets. In some situations, JOINs and derived tables can provide better performance.

---

## 16. Advanced SQL: GROUP BY + HAVING + Scalar Subquery

The final challenge combined multiple SQL concepts to identify customers whose total spending was higher than the average spending of all customers.

This required integrating several database operations into a single analytical query.

## Concepts Applied

* JOINs to combine customer, order, and order item information.
* Aggregate functions to calculate total customer spending.
* GROUP BY to summarize spending for each customer.
* Derived tables to calculate the average spending across all customers.
* Scalar subqueries to retrieve the calculated average.
* HAVING to filter customers based on their total spending.
* ORDER BY to sort customers according to their spending.

### What This Challenge Demonstrated

This challenge demonstrated how different SQL concepts can work together to solve complex business problems.

It also highlighted the importance of considering customers with zero spending when calculating the average across the entire customer population.

---

## 17. Important SQL Concepts Reference

| SQL Concept             | Purpose                                      |
| ----------------------- | -------------------------------------------- |
| **COUNT()**             | Counts records or non-NULL values.           |
| **SUM()**               | Calculates total numerical values.           |
| **AVG()**               | Calculates average values.                   |
| **MIN()**               | Identifies minimum values.                   |
| **MAX()**               | Identifies maximum values.                   |
| **GROUP BY**            | Groups records based on specified columns.   |
| **HAVING**              | Filters grouped results.                     |
| **WHERE**               | Filters individual records.                  |
| **ORDER BY**            | Sorts query results.                         |
| **DISTINCT**            | Eliminates duplicate values.                 |
| **IN**                  | Matches values against a list or subquery.   |
| **NOT IN**              | Excludes values found in a list or subquery. |
| **IS NULL**             | Identifies NULL values.                      |
| **IS NOT NULL**         | Identifies non-NULL values.                  |
| **COALESCE()**          | Returns the first non-NULL value.            |
| **ROUND()**             | Rounds numerical values.                     |
| **YEAR()**              | Extracts the year from a date.               |
| **LEFT JOIN**           | Returns all records from the left table.     |
| **INNER JOIN**          | Returns matching records from both tables.   |
| **Scalar Subquery**     | Returns a single value.                      |
| **Derived Table**       | Creates a temporary table from a subquery.   |
| **Correlated Subquery** | References the outer query.                  |

---

## 18. Practical Applications in Business & Data Analytics

The concepts covered in this assignment have several real-world applications.

### Sales Analytics

* Calculate total sales revenue.
* Identify best-selling products.
* Compare product performance.
* Calculate average order values.
* Identify high-value customers.

### Inventory Management

* Calculate total units sold per product.
* Identify products that have never been ordered.
* Monitor inventory movement.
* Analyze product sales performance.

### Customer Analytics

* Identify customers with multiple orders.
* Find customers who have never purchased anything.
* Calculate customer spending.
* Identify customers spending above the average.

### Operational Analytics

* Monitor staff performance.
* Calculate orders handled by each staff member.
* Compare store revenue.
* Generate operational performance reports.

### Financial Analytics

* Calculate total revenue after discounts.
* Compare average product prices.
* Analyze customer spending patterns.
* Identify high-revenue customers.

---

## 19. Key Takeaways

After completing Assignment 10, we developed a better understanding of how SQL can be used for data aggregation, filtering, and analytical reporting.

The most important lessons include:

1. Aggregate functions help summarize large datasets into meaningful information.
2. COUNT(*) and COUNT(column) behave differently when NULL values are present.
3. GROUP BY organizes records into logical groups for analysis.
4. JOINs allow us to combine information from multiple related tables.
5. HAVING filters aggregated results, whereas WHERE filters individual records.
6. Subqueries allow us to retrieve dynamic filtering criteria from other tables.
7. Scalar subqueries help perform comparisons against calculated values.
8. NOT IN can identify records without corresponding relationships, provided NULL values are handled correctly.
9. Derived tables allow us to perform additional calculations on summarized results.
10. Correlated subqueries calculate values based on the current row of the outer query.
11. Combining GROUP BY, HAVING, JOINs, and subqueries allows us to solve advanced business analytics problems.

---

## 20. Conclusion

Assignment 10 provided practical learning opportunities in GROUP BY, aggregate functions, HAVING, and different types of SQL subqueries.

We moved beyond basic data retrieval and developed a deeper understanding of how SQL can be used to perform advanced database operations and extract meaningful information from structured datasets.

By studying these concepts through the BikeStores database, we developed the ability to understand customer behavior, product sales, store revenue, staff performance, and inventory-related information.

These SQL skills are fundamental for anyone pursuing Data Analytics, Business Intelligence, Database Management, or Data Engineering.

**The key learning from this assignment is that SQL is not just about retrieving data; it is about transforming raw data into meaningful business insights.**

---

## Submission Information

| Particulars      | Details                               |
| ---------------- | ------------------------------------- |
| **Institute**    | SMIT (Saylani Mass IT Training)       |
| **Faculty**      | Sir Ayan Hussain                      |
| **Course**       | Data Analytics with Python (DAP)      |
| **Student Name** | Muhammad Sarosh Faheem                |
| **STID**         | 887167                                |
