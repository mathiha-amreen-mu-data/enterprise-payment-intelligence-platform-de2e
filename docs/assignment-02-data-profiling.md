# Assignment 02 – SQL Data Profiling

## Project
Enterprise Payment Data Engineering & Real-Time Fraud Intelligence Platform

## Objective
Performed SQL-based profiling of the Google FraudFinder dataset using Google BigQuery to understand data volume, completeness, uniqueness, transaction values, timestamps, fraud labels and relationships between tables.

## Source Tables
- `cymbal-fraudfinder.tx.tx`
- `cymbal-fraudfinder.tx.txlabels`
- `cymbal-fraudfinder.demographics.customers`
- `cymbal-fraudfinder.demographics.terminals`

## Profiling Results

| Validation | Result |
|---|---:|
| Total transactions | 111,033,227 |
| Missing transaction IDs | 0 |
| Missing timestamps | 0 |
| Missing customer IDs | 0 |
| Missing terminal IDs | 0 |
| Missing transaction amounts | 0 |
| Duplicate transaction IDs | 0 |
| Unique transaction IDs | 111,033,227 |
| Minimum transaction amount | 0 |
| Maximum transaction amount | 1,025.92 |
| Average transaction amount | 54.9710 |
| Total transaction value | 6,103,611,340.44 |
| Unmatched customer records | 0 |
| Unmatched terminal records | 0 |
| Unmatched fraud label IDs | 0 |

## Timestamp Coverage
- Start: 2024-01-01 00:00:00 UTC
- End: 2026-12-31 23:59:59 UTC

## Fraud Label Analysis

| Label | Records |
|---|---:|
| Fraud (1) | 2,228,521 |
| Normal (0) | 108,804,706 |
| Total | 111,033,227 |

Fraud records represent approximately 2.007% of the dataset, indicating an imbalanced classification distribution.

## Key Observations
1. The transaction table contains over 111 million records.
2. No missing values were found in the five profiled transaction columns.
3. No duplicate transaction IDs were identified.
4. All transaction records matched customer and terminal records in the profiling joins.
5. All fraud label records matched transaction IDs.
6. Fraud records form a small proportion of the overall dataset.
7. Zero-value transactions require further investigation before deciding whether they are valid.

## Conclusion
Completed initial SQL data profiling and relationship checks. The results provide a baseline for the next stage: historical batch ingestion, data transformation and data quality validation.

## Tools Used
- Google BigQuery
- Standard SQL
- Google Cloud Platform
