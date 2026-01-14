# Foodpanda-data-warehouse-etl
This project implements an automated ETL pipeline that processes Foodpanda customer, restaurant, and order data from CSV and JSON sources. The data is cleaned, standardized, and integrated into a centralized master dataset and loaded into a structured SQLite data warehouse to enable efficient SQL-based analytics and business insights.

## Project Overview
This repository contains an end-to-end ETL pipeline built using Python. It extracts raw data from CSV and JSON sources, applies data cleaning and transformation logic, and loads the processed data into a SQLite database designed for analytical querying.

## Technologies Used
- Python
- Pandas
- SQLite
- SQL
- CSV & JSON

## Project Structure
data_raw/          → Raw input datasets  
data_processed/   → Cleaned and standardized data  
data_warehouse/   → SQLite database and master dataset  
outputs/          → SQL analytical results  
scripts/          → ETL automation scripts

## How to Run
1. Place raw datasets in the data_raw folder
2. Navigate to the scripts directory
3. Run main.py to execute the full ETL pipeline
4. Processed data and SQLite database will be generated automatically
