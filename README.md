# AWS Serverless Data Analytics Pipeline

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)
[![AWS Serverless](https://img.shields.io/badge/AWS-Serverless-orange.svg)](docs/AWS_Services.md)
[![Python Data Science](https://img.shields.io/badge/Python-Pandas%20%7C%20Matplotlib-blue.svg)](docs/Data_Flow.md)
[![Glue Data Catalog](https://img.shields.io/badge/AWS-Glue%20Catalog-red.svg)](docs/Workflow.md)
[![Athena SQL Queries](https://img.shields.io/badge/Amazon-Athena-yellow.svg)](docs/Workflow.md)

An end-to-end, production-grade cloud data engineering and serverless analytics pipeline. This repository demonstrates how semi-structured NoSQL table data stored inside Amazon DynamoDB can be exported, cataloged, and queried using SQL, before being analyzed locally using Pandas and Matplotlib.

---

## 🏗️ Pipeline Architecture

The workflow leverages AWS-managed serverless services for the ingestion, storage, cataloging, and querying phases, followed by a Python analytics layer.

![AWS Serverless Pipeline Architecture](docs/architecture/architecture.svg)

### Data Lifecycle Workflow
1. **Amazon DynamoDB**: Task and completion records are stored in a NoSQL table `MyTaskTable1`.
2. **Amazon S3**: A full backup export is written as partitioned DynamoDB JSON files to `s3://amen-athena-spill-location/dynamodb-export/`.
3. **AWS Glue Crawler**: Scans the partitioned JSON files in S3 to automatically discover schema and datatypes.
4. **Glue Data Catalog**: Registers a schema metadata database table.
5. **Amazon Athena**: Queries the cataloged table using standard ANSI SQL to extract task elements.
6. **local CSV Export**: Query results are exported to a local file `data/tasks_dataset.csv`.
7. **Jupyter Notebook**: Cleans and normalizes stringified DynamoDB Maps using regex pattern matching and plots exploratory charts using Pandas and Matplotlib.

---

## 📂 Project Structure

The project follows a standard production-quality repository layout:

```
aws-serverless-data-analytics-pipeline/
├── .gitignore
├── CHANGELOG.md
├── CODE_OF_CONDUCT.md
├── CONTRIBUTING.md
├── LICENSE
├── README.md
├── requirements.txt
├── SECURITY.md
├── data/
│   └── tasks_dataset.csv
├── docs/
│   ├── index.md
│   ├── _config.yml
│   ├── Project_Report.md
│   ├── Architecture.md
│   ├── AWS_Services.md
│   ├── Workflow.md
│   ├── Data_Flow.md
│   ├── Learning_Outcomes.md
│   ├── Cost_Analysis.md
│   ├── Cleanup_Guide.md
│   ├── architecture/
│   │   ├── architecture.drawio
│   │   ├── architecture.svg
│   │   └── architecture.png
│   └── images/
│       ├── 01_dynamodb_tables_list.png
│       ├── 02_dynamodb_table_details.png
│       ├── 03_dynamodb_items_explorer.png
│       ├── 04_dynamodb_pitr_backup.png
│       ├── 05_dynamodb_export_s3.png
│       ├── 06_s3_bucket_objects.png
│       ├── 07_glue_crawler_details.png
│       ├── 08_glue_database_tables.png
│       ├── 09_athena_query_editor.png
│       ├── 10_athena_query_results.png
│       ├── 11_notebook_environment.png
│       └── 12_matplotlib_chart_output.png
└── notebook/
    └── aws_serverless_data_analytics_pipeline.ipynb
```

---

## 🛠️ AWS Services & Configurations

Detailed explanations of configurations and setup choices:

| AWS Service | Resource Name / Path | Key Configuration | Purpose |
| --- | --- | --- | --- |
| **Amazon DynamoDB** | `MyTaskTable1` | Partition: `TaskID` (S), Sort: `Category` (S), PITR Enabled | Core NoSQL Table |
| **Amazon S3** | `s3://amen-athena-spill-location/dynamodb-export/` | Standard Bucket | Raw Export Storage |
| **AWS Glue Crawler** | `MyGlueCrawler` | Target: S3 Export Path | Auto-detect JSON schema |
| **Glue Data Catalog** | `default` Database | Table registered from Crawler | Central Metadata Database |
| **Amazon Athena** | Query Editor | SQL Workgroup | Serverless SQL Queries |

---

## 💻 local Data Processing & Cleaning

The Athena query results are exported to a local CSV with a single column containing DynamoDB-specific JSON maps. In Python, we define a regular expression function to extract values and clean fields:

```python
import re

def parse_item(item):
    data = {}
    # Extract string fields like category, taskname, etc.
    strings = re.findall(r'(\w+)=\{s=(.*?)\}', item)
    for key, value in strings:
        data[key] = value
        
    # Extract boolean completion statuses
    bools = re.findall(r'(\w+)=\{bool=(.*?)\}', item)
    for key, value in bools:
        data[key] = value == "true"
        
    # Handle null completion dates
    if "completiondate=null" in item:
        data["completiondate"] = None
        
    return data
```

---

## 📊 Analytics Visualizations

The Python script generates exploratory analysis charts:

### Completed vs Pending Tasks by Category
Stacked bar chart representing task completion status ratios across categories.
![Tasks Completed vs Pending Chart](docs/images/22_matplotlib_chart_output.png)

*To see the notebook and execution, open [aws_serverless_data_analytics_pipeline.ipynb](notebook/aws_serverless_data_analytics_pipeline.ipynb).*

---

## 💰 AWS Cost Analysis Summary

Estimated monthly costs for running this serverless analytics pipeline (Pay-As-You-Go):

| Service | Demonstration Cost (10 items) | Production Cost (10M items, 10GB Data Lake) |
| --- | --- | --- |
| **DynamoDB** | $0.00 | $32.50 / month |
| **S3 Storage** | $0.00 | $0.28 / month |
| **Glue Crawler** | $0.07 | $4.50 / month |
| **Athena Queries** | $0.00 | $150.00 / month |
| **Total** | **$0.07** | **$187.28 / month** |

*For resources cleanup instructions, see [Cleanup_Guide.md](docs/Cleanup_Guide.md).*

---


## 💼 Career & Interview Preparation

To help you present this project to recruiters and prepare for interviews, we have created a dedicated resource file:
👉 **[Portfolio & Interview Preparation Guide](docs/Portfolio_Prep.md)**

It contains:
* **ATS Resume Bullets** tailored for Cloud Architect, Data Engineer, or DevOps resumes.
* **LinkedIn Project Description** ready for posting.
* **Interview Talking Points** explaining key architecture decisions and cloud engineering trade-offs.

---

## 📋 License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.
