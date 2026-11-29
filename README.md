# Video Game Sales Analysis

## MADSC102 – Final Assessment
EU Business School Munich

## Project Objective
This project analyses historical video game sales to identify the best-performing gaming platforms, genres and geographical markets.

## Technologies Used
- Databricks Free Edition
- Python and PySpark
- SQL
- Delta Lake
- Databricks AI/BI Dashboard

## Dataset
Source: Kaggle – Video Game Sales
https://www.kaggle.com/gregorut/videogamesales

The dataset contains 16,598 records and 11 columns.

## Project Workflow
1. CSV data ingestion
2. Raw Delta table creation
3. Data quality assessment
4. Data cleaning and preparation
5. Cleaned Delta table creation
6. SQL analysis
7. Regional sales analysis using PySpark
8. Interactive dashboard creation

## Key Findings
- Total global sales: 8,920.44 million units.
- Action is the highest-selling genre.
- PlayStation 2 has the highest total sales among platforms.
- North America is the largest regional market in the dataset.

## Dashboard
The interactive dashboard includes KPI cards, charts, sales tables and filters for platform, genre and publisher. Dashboard construction was assisted by Databricks Genie.

## How to Run the Project
1. Download the CSV dataset from Kaggle.
2. Upload it to the Databricks volume workspace.default.game_data.
3. Import and run the notebook using serverless compute.
4. Import the dashboard JSON file into Databricks.

## Limitations
The dataset contains historical sales records and missing release years. Records represent releases across platforms rather than unique game titles. The original CSV is not redistributed because its license is unspecified.

## Conclusion
This project demonstrates an end-to-end big data analytics workflow, from raw data ingestion to meaningful business insights and interactive visualisation.
