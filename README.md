# E-commerce Data Pipeline

[![GitHub Repo](https://img.shields.io/badge/GitHub-Repository-blue?logo=github)](https://github.com/Amangaur31/E-Commerce-Data-Pipeline)

## Overview
This project demonstrates the design and implementation of an **E-commerce Data Pipeline** using Microsoft Azure services. The pipeline automates data ingestion, transformation, enrichment, and querying across multiple layers (**bronze, silver, gold**) in a **data lakehouse architecture**.

## Key Features
- **ADF Orchestration**: Automated ingestion from **HTTP/SQL** sources with parameterization, ForEach, and Lookup. Landed raw data into **Azure Data Lake Storage Gen2 (Bronze Layer)**.  
- **Data Transformation**: Leveraged **Azure Databricks (PySpark)** to clean, rename, filter, and join datasets. Enriched the data using **MongoDB** and stored curated datasets in the **Silver Layer**.  
- **Query & Analytics**: Queried the curated data in **Azure Synapse Analytics (serverless)** using **OPENROWSET**. Built views and materialized the **Gold Layer** with **CETAS → Parquet** for downstream analytics and reporting.  

## Tools & Technologies
- **Azure Data Factory (ADF)** – Orchestration & ETL  
- **ADLS Gen2** – Data Lake Storage  
- **Azure Databricks (PySpark)** – Data Processing & Transformation  
- **MongoDB** – Data Enrichment  
- **Azure Synapse Analytics** – Querying, Views, CETAS
  

## Architecture
       ┌─────────────┐
       │   Sources   │ (HTTP / SQL)
       └─────┬───────┘
             │
      ┌──────▼───────┐
      │     ADF      │ (ETL Orchestration)
      └──────┬───────┘
             │
    ┌───────▼───────┐
    │   ADLS Gen2   │ (Bronze → Silver → Gold)
    └───────┬───────┘
             │
    ┌────────▼────────┐
    │  Databricks     │ (PySpark Transformations + MongoDB Enrichment)
    └────────┬────────┘
             │
    ┌────────▼────────┐
    │   Synapse       │ (OPENROWSET, CETAS, Views)
    └─────────────────┘


## Data Flow
1. **Ingestion**: Raw data ingested into **Bronze Layer** (ADLS Gen2) using ADF.  
2. **Transformation**: Databricks cleans, transforms, and enriches the data → stored in **Silver Layer**.  
3. **Consumption**: Synapse queries curated data, creates views, and materializes **Gold Layer** for analytics.  

## How to Use
1. Clone the repository:
   ```bash
   git clone https://github.com/Amangaur31/E-Commerce-Data-Pipeline.git
2. Explore pipeline definitions and notebooks for ADF and Databricks.

3. Deploy pipelines in your Azure environment.

## Use Cases
- Building scalable ETL/ELT pipelines.

- Implementing a data lakehouse architecture.

- Enabling real-time analytics for e-commerce platforms.
