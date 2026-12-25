# Enterprise Payment Intelligence Platform

An end-to-end payment data engineering project using **Google FraudFinder, BigQuery, SQL and Python** and cloud data pipeline concepts to build batch ingestion, data quality validation and fraud analytics.

**Career track:** Data Engineer

> This repository holds the design/documentation side of the Enterprise Payment project. The main project repository is [Enterprise Payment Data Engineering & Fraud Analytics Platform](https://github.com/mathiha-amreen-mu-data/Enterprise-Payment-Data-Engineering-Fraud-Analytics-Platform).

## What this project does

Designs a payment data platform that ingests transaction data in batches, validates its quality, and supports fraud analytics on trusted, analysis-ready data.

## Tools used

- **Google FraudFinder** — fraud-detection dataset/concepts
- **Google BigQuery** — cloud warehouse and SQL analysis
- **SQL** — profiling, validation and analytics queries
- **Python** — pipeline and processing logic

## How it works

1. **Batch ingestion** of payment transaction data into the warehouse.
2. **Data profiling** — volume, missing values, duplicates, amounts, timestamps and relationships.
3. **Data quality validation** — completeness, uniqueness and fraud-label checks.
4. **Fraud analytics** — analysis of fraudulent transaction patterns on validated data.

## How to run

Run the SQL profiling/validation queries in the BigQuery console against your project/dataset; Python steps run in a standard Python or Google Colab environment. Project documentation is in the `docs/` folder.

## Key learnings

- Cloud warehouse design for payment data, and why validation must come before analytics.
- Documenting pipeline design and assumptions clearly for reviewers.

## Author

**Mathiha Amreen M U** — Data Engineer | Data Analyst · [LinkedIn](https://www.linkedin.com/in/mathiha-amreen-mu-data/)
