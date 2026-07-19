# AWS Cost Analysis Report

A key advantage of this pipeline is its serverless, pay-as-you-go cost model. This report outlines the estimated cost structure for both our small-scale demonstration and a hypothetical large-scale production dataset.

## AWS Cost Breakdown

### 1. Amazon DynamoDB
- **Pricing Model**:
  - Write Requests: $1.25 per million write requests.
  - Read Requests: $0.25 per million read requests.
  - S3 Data Export: $0.10 per GB.
- **Demonstration Scale (10 items)**: $0.00
- **Production Scale (10 Million items, ~10 GB)**:
  - Monthly storage (~10 GB): $2.50
  - Table Export to S3 (once daily): $1.00 per day = $30.00 / month.

### 2. Amazon S3
- **Pricing Model**:
  - Storage: $0.023 per GB (Standard storage).
  - PUT/GET requests: $0.005 per 1,000 PUT requests, $0.0004 per 1,000 GET requests.
- **Demonstration Scale**: $0.00
- **Production Scale (10 GB data lake)**:
  - Monthly storage: $0.23
  - Daily write/read API requests: $0.05 / month.

### 3. AWS Glue Data Catalog & Crawler
- **Pricing Model**:
  - Data Catalog Storage: First 1 million objects free, then $1.00 per 100,000 objects.
  - Crawler Run: $0.44 per DPU-Hour (10-minute minimum).
- **Demonstration Scale**: $0.07 (crawler run for 10 min using 2 DPUs).
- **Production Scale (Daily Crawler run)**:
  - 1 daily run = 2 DPUs * 10 minutes * $0.44 = $0.15 per day = $4.50 / month.

### 4. Amazon Athena
- **Pricing Model**:
  - $5.00 per TB data scanned (10 MB minimum per query).
- **Demonstration Scale**: $0.00 (minimal data scanned).
- **Production Scale (100 queries/day scanning 10 GB each)**:
  - 1 TB scanned per day = $5.00 per day = $150.00 / month.

## Summary Cost Estimate Table

| Service | Demonstration Cost | Production Cost (10M Items, 10GB Data Lake) |
| --- | --- | --- |
| DynamoDB | $0.00 | $32.50 / month |
| S3 Storage | $0.00 | $0.28 / month |
| Glue Crawler | $0.07 | $4.50 / month |
| Athena Queries | $0.00 | $150.00 / month |
| **Total** | **$0.07** | **$187.28 / month** |

---
*For instructions on how to clean up resources to avoid billing, see [Cleanup_Guide.md](file:///C:/Users/Nitish%20Mathur/.gemini/antigravity/scratch/aws-serverless-data-analytics-pipeline/docs/Cleanup_Guide.md).*
