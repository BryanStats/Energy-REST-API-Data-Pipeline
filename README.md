# Renewable Energy REST API Data Pipeline

## Overview
A data engineering and analytics pipeline built to extract, transform, and load (ETL) live climate and direct solar radiation data. This project demonstrates API integration and unstructured data handling for decision science and energy analytics.

## Tech Stack
* **Language:** Python
* **Libraries:** `requests`, `pandas`, `json`
* **Concepts:** REST APIs, NoSQL Document Structures (JSON), Time-Series Data, ETL Processes

## Methodology
1. **Extraction:** Executes a GET request to a public weather REST API (Open-Meteo) to pull live hourly climate and solar data for San Jose, CA.
2. **Transformation:** Parses the JSON payload and transforms the nested arrays into a structured Pandas DataFrame for downstream exploratory data analysis (EDA).
3. **Load:** Exports the raw, unstructured payload into a NoSQL-compatible `.json` document to simulate document-based database loading (e.g., MongoDB).
