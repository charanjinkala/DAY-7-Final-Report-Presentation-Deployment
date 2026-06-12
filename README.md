# Bluestock Mutual Fund Analytics Capstone

## Project Overview

This project is an end-to-end Mutual Fund Analytics and Data Engineering solution developed as part of the Bluestock Capstone Program.

The project collects, validates, processes, stores, analyzes, and visualizes mutual fund data using Python, SQL, and Business Intelligence tools.

The solution includes:

* Data Ingestion Pipeline
* Data Validation
* Data Cleaning & Transformation
* Exploratory Data Analysis (EDA)
* Performance Analytics
* SQLite Data Warehouse
* SQL Analytics
* Interactive Dashboard
* Final Business Report

---

## Tech Stack

* Python
* Pandas
* NumPy
* SQLite
* SQL
* Jupyter Notebook
* Power BI / Tableau
* Git & GitHub

---

## Project Structure
Bluestock Project
bluestock_mf_capstone/

Data/

* Raw source datasets
* Processed datasets

Scripts/

* Data ingestion
* clean_data.py
* live_nav_fetch.py
* Validation
* EDA
* load_to_sqlite
* Database loading
* schemes

SQL/

* Business queries
* data_dictionary
* queries.sql
* schema.sql

Notebooks/

* Exploratory analysis
* Performance analysis
* EDA_Analysis
  

Dashboards/

* Interactive dashboard
* bluestock_mf_capstone.pbix

Reports/

* Final report
requirement.txt

---

## ETL Workflow

1. Extract mutual fund data
2. Validate AMFI codes
3. Clean and transform datasets
4. Store processed data
5. Load data into SQLite warehouse
6. Run SQL analytics
7. Build dashboard

---

## How to Run

### Install Dependencies

pip install -r requirements.txt

### Data Ingestion

python Scripts/data_ingestion.py

### NAV Collection

python Scripts/live_nav_fetch.py

### Data Analysis

python Scripts/load_analyze_datasets.py

### EDA

python Scripts/eda_comprehensive.py

### Load Database

python Scripts/load_to_sqlite.py

---

## Database Tables

* dim_fund
* fact_nav
* fact_transactions
* fact_performance

---

## Dashboard

Open:

dashboard.pbix

or

dashboard.twbx

using Power BI Desktop or Tableau Desktop.

---

## Key Outcomes

* Mutual Fund Performance Analysis
* Risk Analytics
* NAV Trend Analysis
* Investor Behavior Analysis
* SIP Growth Analysis
* Fund House AUM Analysis

---

## Author

Charan Teja Jinkala

Bluestock Mutual Fund Analytics Capstone
