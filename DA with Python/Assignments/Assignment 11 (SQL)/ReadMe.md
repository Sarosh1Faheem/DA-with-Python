# Assignment 11 — Window Functions

## Conceptual Learning Summary & Revision Notes

---

### Institute Information

**Prepared for:** SMIT — Data Analytics with Python (DAP)  
**Faculty:** Sir Ayan Hussain  
**Assignment:** 11 — Window Functions  
**Database:** BikeStores  
**SQL Platform:** Microsoft SQL Server

### Student Information

- **Name:** Muhammad Sarosh Faheem
- **STID:** 887167
- **Course Name:** Data Analytics with Python

---

## 1. Assignment Overview

This assignment focuses on SQL window functions and how they are used to analyze data. Window functions allow calculations to be performed across related records while keeping the individual records visible in the result.

This is different from ordinary grouped summaries, where several records are combined into fewer summary records.

### Main topics covered

- Understanding window functions and their purpose.
- Calculating overall averages and comparing individual values against them.
- Dividing calculations into groups using partitions.
- Numbering and ranking records.
- Finding the top records within each group.
- Comparing ranking methods and understanding how they handle ties.
- Calculating customer revenue and ranking customers.
- Comparing current-period results with previous-period results.
- Finding the next transaction or event for a customer.
- Calculating cumulative totals.
- Preparing monthly sales reports.
- Understanding how SQL query results can be used in Python for further analysis.

---

## 2. Understanding Window Functions

A window function performs a calculation using a set of records related to the current record. The calculation is added to each relevant record, rather than replacing the detailed records with a single summary.

The window definition determines which records are considered and, where necessary, the order in which they are processed.

### Important elements

**OVER clause:** Defines the group of records used for the calculation. It is the central part of a window function.

**PARTITION BY:** Divides the data into separate groups. A calculation is performed independently within each group. For example, product prices can be analyzed separately for every product category.

**ORDER BY within a window:** Determines the sequence of records for operations such as ranking, running totals, and retrieving previous or next records.

### Window functions compared with GROUP BY

A grouped aggregate generally combines records into a smaller number of summary rows. A window function generally keeps the original detail rows and adds a calculated value to each one.

For example, a grouped calculation can produce one average price for a product category. A window calculation can show every product together with the average price of its category.

**Key learning:** Use grouped aggregation when the required result is a summary. Use a window function when the detailed records must remain visible alongside an analytical calculation.

---

## 3. Question-by-Question Conceptual Explanation

### Question 1 — Aggregate Calculations as Window Functions

**Objective:** Understand how an overall average can be displayed alongside every product and how each product can be compared with that average.

The first question uses the average product list price as a benchmark. The overall average is calculated across all products and displayed alongside each product record.

The next step is to compare each product's price with the overall average.

- A positive difference means the product price is higher than the average.
- A negative difference means the product price is lower than the average.
- A difference of zero means the product price is equal to the average.

The important concept is that the average is repeated alongside the individual product records. The query does not reduce the product list to one average row.

**What this teaches:** Window-based aggregate calculations are useful when an analyst needs to compare individual records against an overall business benchmark.

**Business example:** A retail analyst can identify products priced above or below the average catalogue price without losing the individual product information.

---

### Question 2 — PARTITION BY

**Objective:** Perform calculations separately within categories, brands, or orders while retaining the individual records.

This question demonstrates that a window calculation does not always need to use the complete dataset. The data can be divided into logical groups.

The assignment applies this idea in three ways:

#### A. Average price by product category**

Each product is compared with the average price of products belonging to the same category. The average is recalculated independently for each category.

#### B. Maximum price by brand**

Each product is displayed with the highest list price recorded for its brand. Products from one brand do not affect the maximum calculated for another brand.

#### C. Total quantity by order**

Each order item remains visible, but the total quantity of all items belonging to the same order is also shown. The calculation restarts for every order.

**What this teaches:** Partitioning creates independent calculation groups without collapsing the records into one row per group.

**Business example:** A business can compare products within their own categories, identify the highest-priced item in each brand, or review the total quantity included in each customer order.

---

### Question 3 — ROW_NUMBER

**Objective:** Assign sequential numbers to records across a dataset or separately within individual groups.

Row numbering is useful when records need to be placed in a defined sequence.

The assignment explores three situations:

#### A. Numbering all customers**

Every customer receives a sequential row number based on the selected name order.

#### B. Restarting numbering for each city**

Customers are grouped by city. Numbering begins again when the next city group starts.

#### C. Numbering products within each category**

Products are arranged from the highest list price to the lowest within their category. Each category receives its own numbering sequence.

A key feature of row numbering is that every record receives a different number, even when two records have the same value in the ordering column. If a consistent order is important, an additional unique field can be used to resolve ties.

**What this teaches:** Row numbering is useful for sequencing records, identifying the first record in a group, and selecting a limited number of records from each group.

**Business example:** A company can number customers within each city, or identify the three highest-priced products in every category.

---

### Question 4 — Top N Records per Group

**Objective:** Retrieve a limited number of records from every group and identify the most recent order for each customer.

This question applies row numbering to practical selection tasks.

#### A. Three most expensive products in each category**

Products are ranked separately within each category, with the highest-priced product appearing first. The first three records from every category are then selected.

The important point is that the selection is performed separately for each category. It is not simply the three most expensive products in the entire product catalogue.

#### B. Most recent order for each customer**

Orders are arranged from newest to oldest separately for every customer. The first order in each customer's sequence is selected as that customer's latest order.

When multiple orders have the same date, an additional ordering field can be used to make the selection consistent.

**Why an intermediate query step is useful:** The row number is calculated first. A following query step then filters the numbered results to retain the required records.

**What this teaches:** Ranking records within groups is a common method for solving top-N and latest-record reporting requirements.

**Business example:** Retailers can identify the three most expensive products in each category, while customer service teams can retrieve each customer's latest order.

---

### Question 5 — RANK and DENSE_RANK

**Objective:** Understand how ranking functions assign positions and how they handle records with equal values.

The assignment ranks products according to their list prices. It also demonstrates ranking products separately within each brand.

The important difference appears when two or more records have the same ranking value.

Consider this example:

| Product | Price | RANK position | DENSE_RANK position |
| --- |--- :|---:| ---:|
| Product A | 500 | 1 | 1 |
| Product B | 400 | 2 | 2 |
| Product C | 400 | 2 | 2 |
| Product D | 300 | 4 | 3 |

**RANK:** Records with equal values receive the same rank. The next rank leaves a gap based on the number of tied records.

**DENSE_RANK:** Records with equal values also receive the same rank, but the next distinct value receives the immediately following rank. No gap is left.

**What this teaches:** Both functions recognize ties, but they produce different ranking sequences after a tie.

**Business example:** Ranking products by price, employees by performance, customers by spending, or stores by sales performance.

---

### Question 6 — Customer Revenue and Ranking

**Objective:** Calculate the total revenue generated by each customer and rank customers from the highest spender to the lowest.

This question combines transaction-level calculations, aggregation, and ranking.

The analysis follows these conceptual stages:

1. Orders are connected with their corresponding order items.
2. The value of each order item is determined using its quantity, list price, and discount.
3. Item values are added together for each customer.
4. Each customer is left with one total-spending value.
5. Customers are ranked according to their total spending, from highest to lowest.

The calculation takes discounts into account, so the revenue represents the value after the item discount rather than the undiscounted list-price total.

**Why the steps are separated:** Customer revenue must first be calculated at customer level. Ranking is then performed on the resulting customer totals.

**What this teaches:** Analytical reports often require more than one stage. Transaction data may need to be aggregated before ranking or comparison can take place.

**Business example:** Customer revenue ranking can help identify high-value customers, support customer segmentation, and guide loyalty or retention strategies.

---

### Question 7 — LAG and Month-to-Month Sales Comparison

**Objective:** Calculate monthly net sales for the Electra brand during 2018 and compare each month's sales with the previous month's sales.

This question introduces the concept of looking backward through an ordered result.

The analysis includes the following stages:

1. Orders are connected with order items.
2. Order items are connected with products and their brands.
3. The records are restricted to the Electra brand and the 2018 calendar year.
4. Net sales are calculated for each month.
5. The previous available monthly sales value is retrieved.
6. The percentage change between the current and previous values is calculated.

### Understanding percentage change

The percentage change compares the difference between the current period and the previous period with the previous period's value.

- A positive percentage indicates an increase.
- A negative percentage indicates a decrease.
- Zero indicates no change.

The calculation cannot produce a meaningful percentage when there is no previous value or when the previous value is zero. In those cases, the report returns a missing value rather than attempting an invalid division.

### Important interpretation

The assignment's monthly result includes months in which Electra sales exist. If a month has no sales and is absent from the result, the previous-row comparison may refer to an earlier available month rather than the immediately preceding calendar month.

**What this teaches:** LAG is used to retrieve a value from a preceding row in an ordered result. It does not automatically identify the previous calendar period if that period is missing from the data.

**Business example:** Monthly sales comparisons help managers monitor growth, identify declining periods, and evaluate sales trends.

---

### Question 8 — LEAD and Customer Purchase Intervals

**Objective:** Find each customer's next order date and calculate the number of days between consecutive orders.

LEAD performs the opposite directional task to LAG. Instead of retrieving a value from an earlier row, it retrieves a value from a following row.

The assignment applies this to customer orders:

1. Orders are grouped by customer.
2. Each customer's orders are arranged chronologically.
3. The date of the following order is retrieved.
4. The number of days between the current order and the next order is calculated.

If a customer has no later order, there is no next order date available. The days-to-next-order result is therefore also unavailable.

The assignment also demonstrates the use of a default date for records that do not have a following order. This replaces the missing next-date result with a specified placeholder date. Such a placeholder should be understood as a reporting value, not as an actual customer order date.

**What this teaches:** LEAD is useful for examining future events relative to the current record. LAG looks backward, while LEAD looks forward.

**Business example:** A retailer can study how frequently customers reorder, identify long gaps between purchases, and support customer retention campaigns.

---

### Question 9 — Running Totals

**Objective:** Calculate order values and cumulative sales totals, first across all orders and then separately for each store.

A running total is a cumulative calculation. It adds the current record's value to the values of all preceding records in the defined sequence.

The assignment has two parts.

#### A. Overall running total**

The value of each order is calculated by adding the discounted values of its order items. Orders are then arranged chronologically, and a cumulative total is calculated as the sequence progresses.

#### B. Running total by store**

The same concept is applied separately to each store. The cumulative total restarts when the next store's records begin.

### Understanding the calculation frame

A running total normally begins with the first record in the relevant group and continues through the current record.

The ordering sequence is important. In this assignment, order date determines the chronological sequence, while the order identifier can help distinguish orders placed on the same date.

**What this teaches:** Windowed sums can calculate cumulative values while keeping each order visible in the report.

**Business example:** Running totals are useful for tracking cumulative revenue, store performance, sales targets, and financial progress over time.

---

### Question 10 — Monthly Sales Report for 2017

**Objective:** Prepare a monthly report for 2017 showing total sales, previous-month sales, percentage change, and monthly sales ranking.

This final question combines several concepts from the assignment into one analytical report.

The report is designed to contain all twelve months of the year, including months with no recorded sales.

### Stages of the analysis

#### A. Create a complete list of months**

A calendar sequence containing January through December is prepared. This provides a complete reporting structure even if some months have no transactions.

#### B. Calculate monthly sales**

Orders and their order items are used to calculate total sales for each month of 2017.

#### C. Include months without sales**

The complete month list is connected with the monthly sales results. Months without a matching sales record are retained and assigned a sales value of zero.

#### D. Retrieve previous-month sales**

The previous month's sales value is added to each month's result. Because the report contains all twelve months, the comparison follows the calendar-month sequence.

#### E. Calculate percentage change**

Each month's sales are compared with the previous month's sales. The percentage is unavailable when there is no previous month in the report or when the previous month's sales are zero.

#### F. Rank the months

Months are ranked from highest sales to lowest sales. If two months have equal sales, they receive the same rank. The ranking method used can leave a gap after tied positions.

### Why this question is important

This question demonstrates how several SQL analytical techniques can be combined to produce a structured management report. It also highlights the importance of a complete calendar sequence when comparing monthly performance.

**What this teaches:** A reliable time-based report must account for missing periods. Otherwise, a comparison with the previous available record may not represent a comparison with the previous calendar month.

**Business example:** Monthly sales reports help management identify the strongest and weakest months, measure month-to-month changes, and evaluate business performance throughout the year.

---

## 4. Important SQL Concepts — Quick Revision

| Concept | Meaning | Where it is used |
| --- | --- | --- |
| Window function | Performs a calculation across related records while retaining detail rows | Analytical calculations |
| OVER | Defines the records considered by a window calculation | Overall averages and rankings |
| PARTITION BY | Separates records into independent calculation groups | Category, brand, customer, and store analysis |
| Window ORDER BY | Defines the sequence of records within a window | Ranking, previous/next values, and running totals |
| ROW_NUMBER | Gives each record a unique sequential number | Selecting the first or top records |
| RANK | Assigns ranks and leaves gaps after ties | Product and sales ranking |
| DENSE_RANK | Assigns ranks without gaps after ties | Customer and product ranking |
| LAG | Retrieves a value from a preceding row | Previous-period comparisons |
| LEAD | Retrieves a value from a following row | Next-order analysis |
| Windowed SUM | Calculates sums across a defined window | Order quantities and cumulative totals |
| Windowed AVG | Calculates averages across a defined window | Overall and category averages |
| Windowed MAX | Finds a maximum within a defined window | Maximum product price by brand |
| CTE | A named intermediate query result used by a following query | Multi-stage analytical tasks |
| DATEDIFF | Calculates the number of date boundaries between two dates | Days between customer orders |
| ROUND | Rounds a numerical result to a specified precision | Displaying averages |
| COALESCE | Uses an alternative value when a result is missing | Showing zero for months without sales |
| CASE | Applies conditional logic to a result | Handling missing values and zero denominators |

---

## 5. Key Differences to Remember

### GROUP BY vs. Window Functions

| GROUP BY | Window Function |
| --- | --- |
| Produces grouped summary results | Retains individual records and adds calculations |
| Commonly used to calculate one result per group | Can show group-level calculations beside detailed records |
| Useful for summary reports | Useful for detailed analytical reports |

### PARTITION BY vs. ORDER BY

- PARTITION BY determines which records belong to the same calculation group.
- ORDER BY determines the sequence in which records are considered within the window.

### ROW_NUMBER vs. RANK vs. DENSE_RANK

| Function | How ties are handled | Result after a tie |
| --- | --- | --- |
| ROW_NUMBER | Every record receives a different number | Continues sequentially |
| RANK | Tied records share the same rank | Leaves a gap |
| DENSE_RANK | Tied records share the same rank | Does not leave a gap |

### LAG vs. LEAD

| Function | Direction | Typical use |
| --- | --- | --- |
| LAG | Looks at a preceding row | Previous month's sales |
| LEAD | Looks at a following row | Next customer order |

### CTE vs. Subquery

A Common Table Expression is a named intermediate result that makes a complex query easier to organize into stages. A subquery can perform many similar tasks. In this assignment, intermediate query stages help separate calculations such as aggregation, ranking, and period comparison.

---

## 6. Common Mistakes and Important Points

1. **Confusing GROUP BY with window functions:** Grouped aggregation usually reduces the number of records, while window functions generally preserve the detailed records.
2. **Forgetting to partition the data:** Without the correct grouping, a ranking or calculation may run across the entire dataset instead of restarting for each category, customer, or store.
3. **Using the wrong sort direction:** Highest prices, largest sales, or latest dates generally need descending order.
4. **Assuming LAG means the previous calendar month:** LAG retrieves the previous row in the ordered result. Missing months can change which period is compared.
5. **Ignoring ties:** ROW_NUMBER, RANK, and DENSE_RANK have different behaviours when records share the same value.
6. **Dividing by zero:** Percentage-change calculations need special handling when the previous value is zero.
7. **Ranking before aggregation:** If the requirement is to rank customers by total revenue, revenue must first be calculated for each customer.
8. **Ignoring equal dates:** A secondary ordering field can make the sequence more consistent when multiple records share the same date.
9. **Confusing quantity with revenue:** Total quantity measures units. Revenue measures the monetary value of those units after applicable discounts.
10. **Ignoring missing reporting periods:** A monthly report may need a complete calendar sequence so that months without transactions are still represented.

---

## 7. Practical Business and Data Analytics Applications

| SQL concept | Practical application |
| --- | --- |
| Overall average | Compare each product's price with the average catalogue price |
| PARTITION BY | Compare products within their own category or brand |
| ROW_NUMBER | Identify the latest transaction or top records within a group |
| RANK and DENSE_RANK | Rank products, customers, stores, or reporting periods |
| LAG | Compare current sales with a previous period |
| LEAD | Analyze the time between customer purchases |
| Running total | Monitor cumulative sales or revenue |
| CTE with window functions | Organize multi-stage reports for business analysis |
| Complete monthly calendar | Ensure monthly reports include periods with no transactions |

These techniques are useful in retail analytics, sales reporting, customer analysis, inventory reporting, and operational dashboards.

---

## 8. Connection with Python and Data Analytics

Although the assignment's queries are written for Microsoft SQL Server, Python can be used to work with the results.

The general workflow is:

1. Establish a connection between Python and the SQL Server database.
2. Send a SQL query to the database.
3. Retrieve the query result.
4. Load the returned records into a Pandas DataFrame.
5. Inspect, filter, summarize, visualize, or export the data using Python tools.

### Role of SQL

SQL performs the database-side work, such as joining tables, filtering records, calculating aggregates, ranking data, and producing analytical results.

### Role of Python

Python can take the results further through data cleaning, exploratory data analysis, visualization, statistical analysis, and reporting.

**Important setup note:** Executing these queries through Python requires an accessible SQL Server instance, the BikeStores database, a suitable SQL Server ODBC driver, and valid connection details. Python does not remove the requirement for the database server to be available.

---

## 9. Assignment Learning Outcomes

After completing this assignment, you should be able to:

- Explain the purpose of SQL window functions.
- Describe how the OVER clause defines a calculation window.
- Calculate overall and group-level averages without removing detail records.
- Explain how PARTITION BY creates independent calculation groups.
- Assign sequential numbers to records.
- Select top records from each category or group.
- Explain the difference between ROW_NUMBER, RANK, and DENSE_RANK.
- Calculate customer revenue and rank customers by spending.
- Compare current and previous periods using LAG.
- Retrieve a following record's value using LEAD.
- Calculate the time between consecutive customer orders.
- Explain how cumulative running totals work.
- Calculate running totals across all stores or separately for each store.
- Understand why complete calendar periods matter in monthly reports.
- Explain how SQL query results can be analyzed further with Python and Pandas.

---

## 10. Final Revision Checklist

Use these questions to check your understanding:

- Why can a window function display an average beside every product without reducing the product records?
- What is the purpose of the OVER clause?
- How does PARTITION BY change a calculation?
- What is the difference between PARTITION BY and ORDER BY?
- How does row numbering restart for each group?
- Why is an intermediate query step useful when selecting the top records in each category?
- What is the difference between RANK and DENSE_RANK when values are tied?
- Why should customer revenue be calculated before customers are ranked?
- What type of information does LAG retrieve?
- What type of information does LEAD retrieve?
- Why might LAG not represent the previous calendar month?
- How can the number of days between customer orders be analyzed?
- What is a running total?
- Why does a running total need a defined order?
- How does a store-specific running total differ from an overall running total?
- Why should a monthly report include months with no sales?
- Why must percentage-change calculations handle missing or zero previous values?
- How can Python and Pandas be used after SQL has produced the analytical results?

---

### Course Information

**Prepared for:** SMIT — Data Analytics with Python (DAP)  
**Faculty:** Sir Ayan Hussain  
**Assignment:** 11 — Window Functions  
**Database:** BikeStores  
**SQL Platform:** Microsoft SQL Server

### Student Details

- **Name:** Muhammad Sarosh Faheem
- **STID:** 887167
- **Course Name:** Data Analytics with Python

---
