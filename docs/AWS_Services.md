# AWS Services Selection Rationale

This document describes the AWS services chosen for the data analytics pipeline, explaining why they were selected and how they are configured.

## 1. Amazon DynamoDB

### Selection Rationale
- **NoSQL Requirements**: DynamoDB is a fully managed NoSQL database providing low-latency lookups. Our tasks dataset requires flexible, nested attributes (e.g. `completiondate` can be null or a string timestamp).
- **Serverless Integration**: DynamoDB exports table data directly to S3 without impacting table read throughput.

### Configuration
- **Table Name**: `MyTaskTable1`
- **Partition Key**: `TaskID (String)`
- **Sort Key**: `Category (String)`
- **Capacity Mode**: On-demand (scales automatically, pay-per-request).
- **PITR (Point-in-time recovery)**: Enabled (required for table exports).

## 2. Amazon S3

### Selection Rationale
- **Data Lake Core**: S3 serves as the cost-effective data lake storage layer for raw DynamoDB exports, intermediate queries, and Athena metadata.

### Configuration
- **Export Prefix**: `s3://amen-athena-spill-location/dynamodb-export/`

## 3. AWS Glue Crawler & Glue Data Catalog

### Selection Rationale
- **Schema Discovery**: Raw exports in S3 are nested JSON structures. The Glue Crawler automates schema discovery without requiring manual database mapping.
- **Unified Catalog**: Glue Catalog provides a Hive-compatible metadata database that can be queried seamlessly by Athena.

### Configuration
- **Crawler Target**: S3 export folder path.
- **Database**: Default schema database.
- **Table Type**: S3 external table.

## 4. Amazon Athena

### Selection Rationale
- **Serverless Queries**: Athena allows running SQL queries directly on S3 using Hive-compatible schemas. You only pay for data scanned ($5 per TB).
- **Map/Struct Support**: Athena can query nested maps (like those output by DynamoDB exports).

---
*For a detailed walkthrough of the workflow, see [Workflow.md](file:///C:/Users/Nitish%20Mathur/.gemini/antigravity/scratch/aws-serverless-data-analytics-pipeline/docs/Workflow.md).*
