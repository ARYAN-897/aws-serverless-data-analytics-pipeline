# Pipeline Architecture Description

The architecture of the **AWS Serverless Data Analytics Pipeline** is designed to process semi-structured NoSQL datasets using cost-effective, auto-scaling, and managed services.

## Architectural Layers

```
+-------------------------------------------------------------------------------------------------------------------------------+
|                                                    AWS Cloud Environment                                                      |
+---------------------+      +-------------------+      +--------------------+      +-------------------+      +----------------+
|  Amazon DynamoDB    | ---> |     Amazon S3     | ---> | AWS Glue Crawler   | ---> | Glue Data Catalog | ---> | Amazon Athena  |
| (NoSQL Tasks Table) |      | (JSON Data Store) |      | (Schema Discovery) |      |   (Metadata DB)   |      |  (SQL Queries) |
+---------------------+      +-------------------+      +--------------------+      +-------------------+      +----------------+
                                                                                                                        |
+-----------------------------------------------------------------------------------------------------------------------+-------+
|                                                    local Environment                                                          |
|                                                                                                                       v
|                        +-----------------------+      +--------------------+      +-------------------+      +----------------+
|                        |   Matplotlib Plots    | <--- |   Pandas Cleaning  | <--- |  tasks_dataset.csv| <--- |   CSV Export   |
|                        | (Visualization Charts)|      |  (Regex Extraction)|      | (Cleaned Export)  |      |   (Query Out)  |
|                        +-----------------------+      +--------------------+      +-------------------+      +----------------+
+-------------------------------------------------------------------------------------------------------------------------------+
```

### 1. Data Store Layer (Amazon DynamoDB)
- The table `MyTaskTable1` holds NoSQL items.
- Partition key: `TaskID (String)`
- Sort key: `Category (String)`
- This layout ensures highly efficient lookups by Task and Category.

### 2. Export Layer (Amazon S3)
- DynamoDB's native "Export to S3" utility is used.
- This creates an asynchronous job that scans the table and outputs compressed files in DynamoDB JSON format.
- Output Bucket: `s3://amen-athena-spill-location/dynamodb-export/`

### 3. Schema Discovery Layer (AWS Glue Crawler)
- A crawler scans the exported JSON files in S3.
- It detects the JSON structures, handles nesting, and automatically registers the database schema.

### 4. Catalog Metadata Layer (AWS Glue Data Catalog)
- The Catalog acts as a central metadata repository.
- It registers a table with fields representing the DynamoDB attributes.

### 5. SQL Query Layer (Amazon Athena)
- Athena runs serverless SQL queries directly against S3 using the Glue schema.
- Because the DynamoDB export has nested structures (e.g., `item` Map containing `category`, `taskname`, etc.), the Athena table reflects these nested maps.
- A query is executed to fetch the items, and the result is exported to a local CSV file.

### 6. Analytics & Visualization Layer (Python / Pandas / Matplotlib)
- A Jupyter notebook reads the local CSV file.
- Using Python's regular expressions, it extracts the values from DynamoDB's custom Map format (e.g., `{s=Work}` -> `Work`, `{bool=true}` -> `True`).
- It generates visualizations on task distribution and completion rates.

---
*For service specific configurations, see [AWS_Services.md](file:///C:/Users/Nitish%20Mathur/.gemini/antigravity/scratch/aws-serverless-data-analytics-pipeline/docs/AWS_Services.md).*
