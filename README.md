# Data Warehouse & Business Intelligence Project

## Overview

This project implements an end-to-end Data Warehouse and Business Intelligence solution for a retail business environment.

The goal was to transform raw operational data from multiple sources into a structured analytical system that enables business reporting, performance analysis, and data-driven decision making.

The solution follows a Medallion Architecture approach with three layers:

- **Bronze Layer:** Raw data ingestion from CSV sources
- **Silver Layer:** Data cleaning, transformation, and standardization
- **Gold Layer:** Analytical data model optimized for BI reporting using a Star Schema

The final data warehouse supports interactive Power BI dashboards for analyzing sales performance, inventory optimization, store performance, customer behavior, and business KPIs.

---

# Business Problem

Retail organizations often collect data from different operational systems such as sales transactions, inventory, customers, products, and stores. However, without proper integration and modeling, this data is difficult to analyze.

This project solves this problem by:

- Integrating data from multiple sources
- Improving data quality through ETL processes
- Creating an analytical data model
- Providing dashboards to support business decisions

---

# Data Warehouse Architecture

The project follows a Medallion Architecture:

## Bronze Layer

The Bronze layer stores raw data extracted from CSV files without transformations.

Features:
- Full data ingestion using BULK INSERT
- Raw tables maintaining source structure
- Batch loading process
- Load monitoring and execution logging

---

## Silver Layer

The Silver layer prepares data for analysis through cleansing and transformation.

Data processing includes:

- Handling missing values
- Removing duplicates
- Standardizing text fields
- Improving data types
- Removing unnecessary attributes
- Adding data warehouse metadata columns

---

## Gold Layer

The Gold layer contains the final analytical model designed using a Star Schema.

### Dimension Tables:
- Date Dimension
- Product Dimension
- Store Dimension
- Customer Dimension
- Employee Dimension
- Promotion Dimension

### Fact Tables:
- Store Sales Fact
- Inventory Fact

The model was optimized for analytical queries and Power BI reporting.

---

# ETL Process

The ETL pipeline includes:

1. Extracting data from CSV source files
2. Loading raw data into the Bronze layer
3. Cleaning and transforming data in the Silver layer
4. Creating analytical structures in the Gold layer
5. Loading dimensional and fact tables using stored procedures

Stored procedures were developed for automated loading:

- `bronze.load_bronze`
- `silver.load_silver`
- `gold.load_gold`

---

# Technologies Used

- Microsoft SQL Server
- SQL
- ETL Pipelines
- Data Warehouse Design
- Medallion Architecture
- Star Schema Modeling
- Stored Procedures
- Power BI
- Data Visualization

---

# Business Intelligence Dashboards

Three Power BI dashboards were created to support different business users:

## 1. Store Sales & Inventory Performance Dashboard

Designed for store managers and executives.

Provides insights into:

- Total sales performance
- Inventory status
- Customer value analysis
- Geographic sales distribution


## 2. Sales Performance Dashboard

Designed for sales analysts and executives.

Analyzes:

- Revenue trends
- Top-performing stores
- Sales by department
- Customer loyalty performance
- Time-based sales comparisons


## 3. Inventory Performance Dashboard

Designed for supply chain teams.

Analyzes:

- Inventory levels
- Product availability
- Department stock distribution
- Store-level inventory performance

---

# Dashboard Preview

<img width="848" height="491" alt="image" src="https://github.com/user-attachments/assets/0a2fda07-3261-4a3f-88f3-99a8316f1c6e" />
<img width="916" height="470" alt="image" src="https://github.com/user-attachments/assets/5410472b-6003-46ad-9d3c-f04d42383736" />
<img width="881" height="432" alt="image" src="https://github.com/user-attachments/assets/faa17ed4-5aee-4440-a582-e00184189c08" />


---

# Key Skills Demonstrated

- Designing scalable data warehouse architectures
- Building ETL workflows
- Data cleaning and transformation
- SQL development
- Dimensional modeling
- Business intelligence reporting
- Translating business questions into analytical solutions

---

# Project Documentation

Detailed technical documentation, SQL scripts, and implementation details are available in the project report.
