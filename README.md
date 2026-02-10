# Project 2: API to Spark (Databricks) – Big Data Processing

## Overview
This project demonstrates how to ingest data from a public REST API, process it using **Apache Spark** in **Databricks**, apply transformations, and perform analytics using Spark DataFrames and Spark SQL.

The goal of this project is to move beyond basic DataFrame creation and show a **realistic data engineering workflow**:
- External data source (API)
- JSON handling
- Schema understanding
- Transformations
- Analytics-ready dataset

---

## Tech Stack
- **Apache Spark (PySpark)**
- **Databricks Community Edition**
- **Python**
- **REST API (FakeStore API)**

---

## Data Source
We use the public FakeStore API:
```
https://fakestoreapi.com/products
```

### Sample Fields from API
- `id`
- `title`
- `price`
- `category`
- `description`
- `rating.rate`
- `rating.count`

---

## Project Workflow

### 1. Fetch Data from API
- Use Python `requests` library
- Handle HTTP errors (403, 404, etc.)
- Convert JSON response into Python objects

### 2. Create Spark DataFrame
- Convert API JSON (list of dictionaries) into Spark DataFrame
- Infer schema automatically

### 3. Transformations
- Select only required columns
- Flatten nested JSON (`rating.rate`, `rating.count`)
- Rename columns for analytics

### 4. Analytics using Spark SQL
- Register DataFrame as temporary view
- Run SQL queries such as:
  - Average price per category
  - Highest rated products
  - Product count per category

---

## Code Walkthrough

### Import Libraries
```python
import requests
from pyspark.sql import SparkSession
from pyspark.sql.functions import col
```

---

### Fetch Data from API
```python
url = "https://fakestoreapi.com/products"
response = requests.get(url)
response.raise_for_status()
data = response.json()
```

**Why this matters:**
- `raise_for_status()` ensures failures are caught early
- `response.json()` converts JSON → Python list of dictionaries

---

### Create Spark Session (Databricks handles cluster automatically)
```python
spark = SparkSession.builder.appName("API_to_Spark").getOrCreate()
```

---

### Create Spark DataFrame
```python
df = spark.createDataFrame(data)
```

Spark automatically infers schema from JSON structure.

---

### Transform Data
```python
transformed_df = df.select(
    col("id"),
    col("title"),
    col("price"),
    col("category"),
    col("rating.rate").alias("rating_rate"),
    col("rating.count").alias("rating_count")
)
```

**Why this step is important:**
- Flattens nested JSON
- Keeps dataset clean and analytics-ready

---

### Spark SQL Analytics
```python
transformed_df.createOrReplaceTempView("products")

spark.sql("""
SELECT category, AVG(price) AS avg_price
FROM products
GROUP BY category
""").show()
```

---

## Output
- Transformed Spark DataFrame
- SQL-based aggregations
- Ready for downstream storage (Delta / Parquet in real production)

---

## How to Run
1. Open Databricks Community Edition
2. Create a new notebook (Python)
3. Paste the code sections in order
4. Run each cell sequentially

---

## Key Learnings
- API ingestion in Spark pipelines
- JSON → Spark DataFrame conversion
- Nested JSON handling
- Spark SQL for analytics
- Real-world data engineering flow

---

## Next Enhancements
- Write data to **Delta Lake**
- Add incremental ingestion
- Schedule pipeline
- Add data quality checks

---

## Author
Veena

