# Project Report: AWS Serverless Data Analytics Pipeline

This project demonstrates a production-grade serverless data analytics pipeline on Amazon Web Services (AWS). It showcases how raw, semi-structured NoSQL table data exported from Amazon DynamoDB can be automatically scanned, Cataloged, and queried via SQL in Amazon Athena, before being analyzed locally using Pandas and Matplotlib.

## Executive Summary

- **Objective**: Automate NoSQL to relational query mapping and local analytics on top of AWS managed serverless services.
- **Workflow**: DynamoDB → S3 (JSON Export) → AWS Glue Crawler → Glue Data Catalog → Amazon Athena (SQL Query) → local CSV Export → Python/Pandas Data Processing → Matplotlib Visualizations.
- **Dataset**: A tasks database consisting of 10 complex records (categories: Work, Health, Education, Personal, Social, Home, Family) with dates, completion statuses, and descriptions.
- **Outcome**: Developed a functional end-to-end data pipeline, written clear documentation, and extracted clean visual charts showing task distributions, timeline metrics, and completion rates.

## System Architecture Overview

```mermaid
graph LR
    subgraph AWS Cloud
        DDB[Amazon DynamoDB] -->|Export Table| S3[Amazon S3 Bucket]
        S3 -->|Scan Exported Files| GC[AWS Glue Crawler]
        GC -->|Register Metadata| GDC[Glue Data Catalog]
        GDC -->|Query Schema| ATH[Amazon Athena]
    end
    subgraph local Environment
        ATH -->|CSV Export| CSV[tasks_dataset.csv]
        CSV -->|Read Data| PD[Python / Pandas]
        PD -->|Plot Charts| PLT[Matplotlib Charts]
    end
```

For a deeper dive into the system design, see [Architecture.md](file:///C:/Users/Nitish%20Mathur/.gemini/antigravity/scratch/aws-serverless-data-analytics-pipeline/docs/Architecture.md).

## Project Milestones

1. **DynamoDB Table Design**: Provisioned a NoSQL table `MyTaskTable1` with on-demand capacity and populated it with tasks data.
2. **S3 Backup & Export**: Enabled PITR (Point-in-time recovery) and executed a full DynamoDB table export to S3.
3. **Data Cataloging**: Set up an AWS Glue Crawler to scan the JSON-like partition files in S3 and cataloged the schema in the Glue Database.
4. **Athena SQL Ingestion**: Written and executed SQL queries to pull tasks directly from the catalog database.
5. **Pandas Data Cleaning**: Coded a Python regex parsing logic to flatten DynamoDB's native JSON format (`{s=...}`, `{bool=...}`) into standard rows.
6. **Data Visualization**: Generated 8 descriptive charts showing task distribution, timelines, and completion metrics.

---
*Author: Aryan Mathur*  
*License: MIT*  
