# AWS Resources Cleanup Guide

To prevent unexpected billing on your AWS account after running or verifying this pipeline, follow the cleanup checklist below to delete resources.

## Cleanup Checklist

### 1. Amazon DynamoDB Table
- Open the [DynamoDB Console](https://console.aws.amazon.com/dynamodb/).
- Select **Tables** in the navigation panel.
- Select `MyTaskTable1` and click **Delete**.
- Confirm deletion (this deletes the active NoSQL table).

### 2. Amazon S3 Buckets & Exports
- Open the [S3 Console](https://console.aws.amazon.com/s3/).
- Locate the export bucket `amen-athena-spill-location`.
- Click **Empty** to delete all export partition files, schema metadata, and query results.
- Once empty, select the bucket and click **Delete**.

### 3. AWS Glue Catalog & Crawlers
- Open the [Glue Console](https://console.aws.amazon.com/glue/).
- Under **Data Catalog**, go to **Crawlers**.
- Select the crawler targeting your S3 export bucket and click **Delete**.
- Under **Databases** and **Tables**, select the database/tables created by the crawler and click **Delete**.

### 4. Amazon Athena Query History
- Open the [Athena Console](https://console.aws.amazon.com/athena/).
- Under **Workgroups**, ensure you empty any custom workgroup spill locations or delete custom workgroups. S3 query results are already deleted when emptying the S3 bucket in step 2.

---
*For the main project summary, return to [Project_Report.md](file:///C:/Users/Nitish%20Mathur/.gemini/antigravity/scratch/aws-serverless-data-analytics-pipeline/docs/Project_Report.md).*
