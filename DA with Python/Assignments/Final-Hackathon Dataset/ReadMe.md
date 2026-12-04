# Final Hackaton Project

---

## Institute Details

* **Institute:** SMIT
* **Faculty:** Sir Ayan Hussain
* **Course:** Data Analytics with Python (DAP)

## Student Details

* **Name:** Muhammad Sarosh Faheem
* **STID:** 887187

---

## Olist E-Commerce Executive & Operational Dashboard

### Project Overview

This project presents an interactive Business Intelligence dashboard built in Microsoft Power BI using the Brazilian Olist E-Commerce dataset. The objective is to consolidate multi-table transactional, logistics, product, and customer feedback records into a single executive view that tracks commercial performance, regional delivery efficiency, and customer satisfaction.

---

### Business Objectives & Scope

The dashboard is designed to answer key operational and commercial questions across the marketplace:

* **Revenue & Order Performance:** Track overall sales volume, order counts, and average order value across time.
* **Product Category Insights:** Identify top-performing product categories driving marketplace revenue.
* **Regional Logistics & Delivery Efficiency:** Evaluate shipping speeds by state and city to uncover regional bottlenecks.
* **Customer Experience:** Analyze the distribution of customer review scores and understand how delivery delays impact satisfaction.

---

### Data Preparation & Modeling Strategy

To ensure accurate reporting without double-counting across different transaction levels, the raw dataset was structured into a clean analytical model:

* **Data Cleaning:** Standardized city and state naming conventions, resolved missing product category translations, calculated actual delivery durations in days, and established a continuous calendar table for time-based analysis.
* **Relational Architecture:** Organized descriptive attributes (Customers, Products, Sellers, Geolocation, and Dates) as dimension tables filtering core transactional fact tables (Orders, Order Items, Payments, and Reviews) through single-direction one-to-many relationships.

---

### Core Key Performance Indicators (KPIs)

The top summary row provides an immediate snapshot of marketplace health:

* **Total Sales:** Cumulative product revenue generated across selected filters.
* **Total Orders:** Distinct count of customer orders placed.
* **Average Order Value (AOV):** Average revenue generated per order.
* **Average Delivery Days:** Mean transit time in days from order purchase to customer delivery.
* **Average Review Score:** Overall customer satisfaction rating on a five-star scale.

---

### Dashboard Visual Architecture & Interactivity

The report layout is organized into intuitive analytical zones supported by dynamic user controls:

* **Global Slicers:** Interactive dropdown filters allow users to slice the entire dashboard by Year/Quarter/Month, Customer State, and Product Category.
* **Sales Trend Analysis:** A time-series line visual tracks monthly revenue momentum and seasonal spikes, equipped with drill-down capabilities across Year, Quarter, and Month.
* **Top Product Categories:** A horizontal bar chart ranks leading product categories by total sales to highlight core revenue drivers.
* **Regional Sales & Delivery Breakdown:** State-level column charts compare total revenue concentration alongside average delivery times, highlighting the contrast between high-volume metropolitan hubs and remote regions.
* **Customer Review Distribution:** A breakdown of one-to-five-star ratings illustrates overall sentiment and cross-filters with delivery performance.
* **Conditional Formatting:** Visual color cues emphasize high-performing states and flag slower delivery regions for rapid operational review.

---

### Key Analytical Takeaways

* **Geographic Concentration:** Sales volume is heavily concentrated in southeastern states such as São Paulo, which also benefits from the fastest average delivery times.
* **Logistics Impact on Satisfaction:** States with extended transit times consistently experience lower average review scores, demonstrating a direct link between shipping speed and customer retention.
* **Seasonal Growth:** Marketplace order volume and revenue exhibit strong upward growth throughout the observed period, marked by pronounced seasonal peaks.

---

## Institute Information

* **Institute:** SMIT
* **Faculty:** Sir Ayan Hussain
* **Course:** Data Analytics with Python (DAP)

## Student Information

* **Name:** Muhammad Sarosh Faheem
* **STID:** 887187

---
