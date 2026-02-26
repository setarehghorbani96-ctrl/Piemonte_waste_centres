# Piemonte_waste_centres
End-to-end data pipeline, cloud database, and Power BI dashboard for waste management centers in Piedmont, Italy.

Overview
This project is an end-to-end data engineering and business intelligence pipeline. It automates the extraction of public waste management data across the Piedmont region (Italy), stores it securely in a cloud database, and visualizes the distribution and coverage of waste centers through an interactive Power BI dashboard.

Architecture & Tech Stack
Data Extraction & Automation (ETL): n8n

Cloud Database: PostgreSQL (Neon)

Data Visualization & Analytics: Power BI

Workflow Process
Automated ETL: Built an n8n workflow to send HTTP requests to the public municipal portal, retrieve the latest dataset, extract the CSV files, and parse the data into structured JSON format.

Cloud Storage Integration: Provisioned a cloud-based PostgreSQL database using Neon. Automated the data insertion process from n8n directly into the database schema.

Data Modeling & Geocoding: Connected Power BI directly to the live PostgreSQL server. Cleaned and transformed the data using DAX to dynamically generate full geographic addresses for accurate mapping.

Interactive Dashboard: Designed a BI dashboard featuring dynamic filtering, geospatial mapping, and proportional analysis of waste centers by managing companies and municipalities.
