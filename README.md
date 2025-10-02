# Elevate-Labs-Internship-Task4_SQL_for_Data_Analysis

# Elevate Labs Data Analyst Internship - Task 4: SQL Analysis

This repository contains the solution for Task 4, demonstrating the extraction and analysis of e-commerce data using SQL in PostgreSQL.

## 1. Task Setup and Data Preparation

* [cite_start]**Tool Used:** PostgreSQL (via pgAdmin 4)[cite: 5].
* [cite_start]**Dataset:** E-commerce Sales Data (provided in CSV format)[cite: 15].
* [cite_start]**Database:** A database named `ecommerce_analysis` was created[cite: 47].
* [cite_start]**Data Import:** Successfully created a table named **`sales_data`** with **16 columns** [cite: 104] and imported the CSV data after correcting for data type mismatches (`INT` changed to `NUMERIC` for `aging` and `quantity`).

## 2. Key SQL Analysis Performed

The analysis queries were executed against the `sales_data` table, covering all requirements outlined in the task hints. Screenshots of the output are included in this repository.

### Queries and Concepts Implemented:

1.  [cite_start]**Overall Performance:** Used **Aggregate Functions** (`SUM`, `AVG`) to calculate total revenue, total profit, and average discount[cite: 125, 128, 130].
2.  [cite_start]**Top Products:** Identified the top 5 product categories by total profit using **`GROUP BY`** and **`ORDER BY`**[cite: 179, 185, 187].
3.  [cite_start]**Filtered Orders:** Used the **`WHERE`** clause with the **`OR`** operator to count orders paid by 'money\_order' or marked as 'Critical' priority[cite: 253, 259].
4.  [cite_start]**Customer Segmentation:** Used **`GROUP BY`** on multiple columns (`gender`, `device_type`) to segment and count the number of orders[cite: 313, 320].
5.  [cite_start]**High-Value Customers:** Identified customers whose total lifetime sales exceeded the overall average sales using a **Subquery** and the **`HAVING`** clause[cite: 378, 387, 392].
6.  [cite_start]**Data Reusability:** Created a **View** named `web_sales_analysis` to permanently store the query for filtering sales placed only by 'Web' users[cite: 456, 458].

## 3. Deliverables

* `Task4_Queries.sql`: The complete SQL script for database creation, import, and analysis.
* `ecommerce_sales.csv`: The clean dataset used for the import.
* `[Screenshots/...]`: Screenshots of the output for all key analysis queries.

---

**Next Step:** Upload this `README.md`, your `.sql` file, and your screenshots to a new GitHub repository and submit the link!
