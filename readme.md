---

# Taxi Pipeline Homework

## Overview

This project uses **DLT** and **DuckDB** to extract, normalize, and load taxi trip data for analysis. The goal is to answer specific questions about the dataset, such as date ranges, payment types, and total tips.

The dataset contains taxi trip records including pickup/dropoff timestamps, trip distances, payment types, and tip amounts.

---

## Project Structure

* `taxi_pipeline_pipeline.py` – Main Python script defining the ETL pipeline.
* `taxi_pipeline.duckdb` – DuckDB database storing the processed taxi data.
* `README.md` – Project documentation.
* `data/` (optional) – Folder for raw or sample data files.

---

## Requirements

* Python 3.10+
* DLT library (`pip install "dlt[workspace]"`)
* DuckDB (`pip install duckdb`)

---

## Running the Pipeline

1. Install the required packages:

   ```bash
   pip install "dlt[workspace]" duckdb
   ```
2. Run the taxi pipeline:

   ```bash
   python taxi_pipeline_pipeline.py
   ```
3. Launch the DLT dashboard to inspect data:

   ```bash
   dlt pipeline taxi_pipeline show
   ```
4. Open the dashboard URL in your browser (e.g., `http://127.0.0.1:2718`) to explore datasets.

---

## Homework Questions & Answers

1. **What is the start date and end date of the dataset?**
   **Answer:** 2009-06-01 to 2009-06-30
   SQL query:

   ```sql
   SELECT MIN(trip_pickup_date_time), MAX(trip_pickup_date_time)
   FROM taxi_data.taxi_trips;
   ```

2. **What proportion of trips are paid with credit card?**
   **Answer:** 26.66%
   SQL query:

   ```sql
   SELECT 
       ROUND(100.0 * COUNT(*) / (SELECT COUNT(*) FROM taxi_data.taxi_trips), 2) AS credit_card_percentage
   FROM taxi_data.taxi_trips
   WHERE payment_type = 'Credit';
   ```

3. **What is the total amount of money generated in tips?**
   **Answer:** $6,063.41
   SQL query:

   ```sql
   SELECT SUM(tip_amt) AS total_tips
   FROM taxi_data.taxi_trips;
   ```

---

## Notes

* Some columns like `rate_code` and `mta_tax` may not have data and were ignored during type inference.
* The dashboard only loads a default sample of 1000 rows but SQL queries operate on the full dataset in DuckDB.
* Ensure column names match the ones in the normalized table (`trip_pickup_date_time`, `payment_type`, etc.) to avoid errors.

---

## Author

Joseph kaniki
Data Engineering Homework – Taxi Pipeline Project

---
