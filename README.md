## Retail Analytics PySpark

### Project Overview
Retail Analytics PySpark is an end-to-end data engineering project built using PySpark and Medallion Architecture principles. The project processes 1 million retail transaction records from raw CSV files and transforms them into business-ready datasets for analytics and reporting.

The pipeline is designed to simulate a real-world retail analytics workflow where raw transactional data is ingested, cleaned, transformed, and finally visualized through Power BI dashboards.

## Architecture Used

The project follows the Medallion Architecture:

- Bronze Layer → Raw ingested data with defined schema
- Silver Layer → Cleaned and validated data
- Gold Layer → Business-ready aggregated datasets

## Architecture Diagram

<p align="center">
  <img src="architecture/retail-architecture.png" width="1000"/>
</p>

## Tech Stack

- Python
- PySpark
- Spark SQL
- Power BI
- CSV Data Source
- Medallion Architecture
- Docker (optional for Spark setup)

## Data Pipeline Flow

### 1. Bronze Layer
- Read 1 million retail transaction records from raw CSV files
- Applied predefined schema for structured ingestion
- Stored raw standardized data into Bronze layer
### 2. Silver Layer
- Read data from Bronze layer
- Performed data cleaning and validation
- Handled null values and inconsistent records
- Generated cleaned datasets for downstream processing
### 3. Gold Layer
- Read cleaned data from Silver layer
- Created business-ready aggregated datasets
- Prepared analytical tables for reporting and KPIs


*Generated Gold Layer datasets:*

- city_revenue_metrics
- daily_sales_metrics
- product_category_performance

## Dashboard & Analytics
Power BI dashboards were created using Gold layer datasets to visualize:

- Revenue trends
- Daily sales performance
- Product category insights
- City-wise revenue metrics
- Key business KPIs

## Key Features
- Processed 1 million+ retail transaction records using PySpark
- Implemented scalable Medallion Architecture pipeline
- Built layered ETL workflow for raw, cleaned, and business-ready data
- Created analytical datasets for reporting and visualization
- Integrated Power BI dashboards for business insights

## Steps to setup:

Up docker containers
```shell
docker compose up -d
```

Create spark session
```shell
docker exec -it spark-worker-1 /opt/spark/bin/pyspark --master spark://spark-master:7077
```

## BI Dashboard
<p align="center">
  <img src="dashboards/dashboard.png" width="1000"/>
</p>