# End-to-End Pipeline Workflow Walkthrough

This document outlines the step-by-step process of how data flows through the AWS Serverless Data Analytics Pipeline.

```
+------------------+     +------------------+     +-------------------+     +------------------+     +-----------------+
| 1. DynamoDB Scan | --> |  2. S3 Export    | --> | 3. Glue Crawl     | --> | 4. Athena SQL    | --> | 5. CSV Export   |
+------------------+     +------------------+     +-------------------+     +------------------+     +-----------------+
```

## Step 1: NoSQL Ingestion (DynamoDB)
- Tasks are created in DynamoDB table `MyTaskTable1`.
- A table scan shows 10 tasks in various states (e.g. Completed, Pending) across categories (Work, Health, Social, Family, etc.).
- Embedded screenshot of table explorer:
  ![DynamoDB Items](images/03_dynamodb_items_explorer.png)

## Step 2: Full Table Export to S3
- To query data, we export the table to S3.
- Under **Exports to S3**, we initiate a new export.
- Point-in-time recovery (PITR) must be enabled on the table first.
- Embedded screenshot of Export details:
  ![DynamoDB Export S3](images/05_dynamodb_export_s3.png)

## Step 3: Schema Discovery & Cataloging (AWS Glue)
- Once exported, the data is stored in S3 as JSON-like key-value structures under partition directories.
- An AWS Glue Crawler is set up to target the S3 export path.
- The Crawler runs, detects the JSON schema, and creates a metadata table inside the Glue Data Catalog.
- Embedded screenshot of S3 objects and Glue Database structure:
  ![S3 Bucket Objects](images/06_s3_bucket_root.png)
  ![Glue Database Tables](images/10_glue_tables_list.png)

## Step 4: Serverless Queries (Amazon Athena)
- In the Athena Query Editor, we select the catalog database.
- We run standard SQL queries to extract the nested `item` map details.
- Embedded screenshot of Athena Query Editor and results:
  ![Athena Query Results](images/12_athena_query_results.png)

## Step 5: Exporting SQL Results to local CSV
- Athena automatically saves query output files in S3.
- We download the query result CSV file, renaming it locally to `tasks_dataset.csv`.

---
*For details on Python data processing and cleaning, see [Data_Flow.md](file:///C:/Users/Nitish%20Mathur/.gemini/antigravity/scratch/aws-serverless-data-analytics-pipeline/docs/Data_Flow.md).*
