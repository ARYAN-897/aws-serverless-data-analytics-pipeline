# Learning Outcomes & Engineering Insights

This document summarizes the technical knowledge and engineering principles learned from implementing this serverless analytics pipeline.

## 1. NoSQL Schema-On-Read vs Schema-On-Write
- DynamoDB relies on **schema-on-write** validation (with loose formatting constraints on attributes).
- AWS Glue Crawler and Amazon Athena enable **schema-on-read**, where structure is overlayed on top of raw S3 exports during query compilation.
- This decoupling allows developers to ingest data quickly without enforcing rigid database migration constraints.

## 2. Serverless Data Pipeline Orchestration
- Experienced the power of fully managed, pay-per-request serverless layers:
  - DynamoDB export runs in the background.
  - Glue Crawler runs only when needed to detect schema shifts.
  - Athena scans S3 data directly, avoiding the need to run 24/7 relational server instances.

## 3. Dealing with Custom DynamoDB Serialization
- DynamoDB exports have a custom serialization format (e.g. `{s=value}` for strings, `{bool=true}` for booleans).
- Athena queries must query nested JSON attributes or flatten them.
- In cases where SQL queries are output in raw map format, python regex wrangling serves as a highly efficient post-processing solution to restructure the raw export data.

## 4. Time-series Data Analytics
- Converting string dates (`2026-07-19T10:00:00Z`) into datetime objects is crucial for plotting accurate line charts and timeline trends.

---
*For cost implications, see [Cost_Analysis.md](file:///C:/Users/Nitish%20Mathur/.gemini/antigravity/scratch/aws-serverless-data-analytics-pipeline/docs/Cost_Analysis.md).*
