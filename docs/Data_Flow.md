# Data Flow & Local Analytics Processing

This document explains the data cleaning and local analysis flow executed in the Jupyter Notebook using Pandas and Matplotlib.

## 1. Raw Data Ingestion

The raw CSV file exported from Amazon Athena has a single column `"item"` containing DynamoDB serialization metadata.
Example raw row:
```csv
"{category={s=Work}, taskid={s=5}, taskname={s=Submit the  intership project report}, completionstatus={bool=false}, createddate={s=2026-07-19T10:00:00Z}, completiondate=null}"
```

## 2. Regular Expression Parsing

We apply regular expressions to parse and clean the attributes:
- **String Extraction**: Fields like `category`, `taskid`, `taskname`, and `createddate` are extracted using the pattern `(\w+)=\{s=(.*?)\}`.
- **Boolean Extraction**: `completionstatus` is extracted using `(\w+)=\{bool=(.*?)\}` and cast to python Boolean (`True`/`False`).
- **Null Handling**: If `completiondate` matches `completiondate=null`, we convert it to python `None` / Pandas `NaN`.

```python
import re

def parse_item(item):
    data = {}
    
    # Extract string fields
    strings = re.findall(r'(\w+)=\{s=(.*?)\}', item)
    for key, value in strings:
        data[key] = value
        
    # Extract boolean fields
    bools = re.findall(r'(\w+)=\{bool=(.*?)\}', item)
    for key, value in bools:
        data[key] = value == "true"
        
    # Handle null completion dates
    if "completiondate=null" in item:
        data["completiondate"] = None
        
    return data
```

## 3. Data Transformations

- **DataFrame Construction**: We apply the parsing function to the `item` column and expand the result into a clean multi-column DataFrame:
  ```python
  clean_df = df["item"].apply(parse_item).apply(pd.Series)
  ```
- **Datetime Casting**: The `createddate` field is cast to pandas Datetime objects to enable timeline tracking:
  ```python
  clean_df["createddate"] = pd.to_datetime(clean_df["createddate"])
  ```

## 4. Visualizations

The notebook generates several analytical charts using Matplotlib:
1. **Completion Status Bar Chart**: Stacked visual comparison of completed vs pending tasks across categories.
   ![Matplotlib Stacked Bar](images/22_matplotlib_chart_output.png)
2. **Timeline Line Chart**: Chronological overview of tasks created.
3. **Pie and Donut Charts**: Representation of category distributions.

---
*For key insights and learnings, see [Learning_Outcomes.md](file:///C:/Users/Nitish%20Mathur/.gemini/antigravity/scratch/aws-serverless-data-analytics-pipeline/docs/Learning_Outcomes.md).*
