# 🛠️ Usage Guide

This document explains how to extend the ETL pipeline by adding new DAGs, supporting new data sources, and resolving common errors.

---

## ➕ How to Add New DAGs

1. Create a new Python file inside the `dags/` directory. For example: `dags/new_pipeline.py`.
2. Import the necessary ETL functions from the `src/etl_modules/` directory.
3. Define your tasks using Airflow operators (e.g., `PythonOperator`).
4. Use the `@dag` decorator to define your DAG and its scheduling parameters.

### Example:

```python
from airflow.decorators import dag, task
from airflow.operators.python import PythonOperator
from datetime import datetime
from src.etl_modules.extract import extract_sales_data

@dag(schedule_interval="@daily", start_date=datetime(2024, 1, 1), catchup=False, tags=["example"])
def new_pipeline():
    extract = PythonOperator(
        task_id="extract_sales",
        python_callable=extract_sales_data
    )
    extract

new_pipeline()
```

---

## 🧩 How to Support New Data Sources
You can extend the ETL modules by adding new data extractors, enrichers, or exporters under src/etl_modules/.

### Example: Add a new API extractor

```import pandas as pd
import requests

def extract_from_api() -> pd.DataFrame:
    response = requests.get("https://example.com/api/data")
    data = response.json()
    return pd.DataFrame(data)
```
Once added, use this function as part of a DAG just like other extractors.

---

## 🐛 Common Errors and Troubleshooting

Error | Likely Cause | Solution
-- | -- | --
psycopg2.OperationalError | Wrong PostgreSQL credentials or connection string | Check your .env file
google.auth.exceptions.DefaultCredentialsError | Missing or invalid Google service account key | Make sure GOOGLE_APPLICATION_CREDENTIALS points to a valid JSON key
DAG not appearing in Airflow UI | File not in the dags/ folder or syntax error | Ensure your DAG script is inside dags/ and imports correctly
ModuleNotFoundError | Incorrect imports in DAG or ETL modules | Use relative imports from the src/ folder correctly and update PYTHONPATH if needed