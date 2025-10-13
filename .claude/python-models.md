# Python Models in dbt-duckdb

## Overview

dbt-duckdb allows you to write data transformation models in Python instead of SQL. Python models run **in-process** alongside your SQL models, with zero-copy data transfer via Apache Arrow. This makes Python models incredibly fast and memory-efficient.

## Quick Start

### Basic Python Model

Create a file `models/my_python_model.py`:

```python
def model(dbt, con):
    # Configure the model
    dbt.config(
        materialized='table'
    )

    # Reference upstream models
    df = dbt.ref("upstream_model")

    # Apply transformations
    df = df.filter("revenue > 1000")
    df = df.limit(100)

    # Return the result
    return df
```

Run it like any other dbt model:
```bash
dbt run --select my_python_model
```

---

## Model Function Signature

Every Python model must define a `model()` function:

```python
def model(dbt, con):
    # Your code here
    return result
```

### Parameters

- **`dbt`**: Object for accessing dbt functionality
  - `dbt.ref("model_name")` - Reference another dbt model
  - `dbt.source("source_name", "table_name")` - Reference a source
  - `dbt.config(key=value)` - Configure model properties
  - `dbt.is_incremental` - Check if running in incremental mode

- **`con`**: DuckDB connection/cursor object
  - `con.execute("SQL query")` - Execute SQL
  - `con.query("SELECT * FROM table")` - Execute SQL and return DuckDBPyRelation
  - `con.register("name", dataframe)` - Register a DataFrame as a table
  - Full DuckDB Python API available

---

## Return Types

Python models can return multiple data types. DuckDB handles all conversions automatically via Apache Arrow:

### 1. DuckDB Relations (Recommended)

```python
def model(dbt, con):
    # Most efficient - lazy evaluation
    df = dbt.ref("sales")
    return df.filter("amount > 100")
```

**Benefits:**
- Lazy evaluation (no data loaded until needed)
- Zero-copy performance
- Full DuckDB SQL optimization

### 2. Pandas DataFrames

```python
def model(dbt, con):
    import pandas as pd

    df = dbt.ref("sales").df()  # Convert to Pandas

    # Use Pandas operations
    df['profit'] = df['revenue'] - df['cost']
    df = df[df['profit'] > 0]

    return df
```

### 3. Polars DataFrames

```python
def model(dbt, con):
    import polars as pl

    df = dbt.ref("sales").pl()  # Convert to Polars

    # Use Polars operations
    df = df.with_columns(
        (pl.col('revenue') - pl.col('cost')).alias('profit')
    )

    return df
```

### 4. PyArrow Tables

```python
def model(dbt, con):
    import pyarrow as pa
    import pyarrow.compute as pc

    df = dbt.ref("sales").arrow()  # Convert to Arrow

    # Use Arrow operations
    df = pc.filter(df, pc.greater(df['amount'], 100))

    return df
```

### 5. PyArrow RecordBatchReader (for large datasets)

```python
def model(dbt, con):
    import pyarrow as pa

    # For larger-than-memory datasets
    batch_reader = dbt.ref("big_sales").record_batch(100_000)

    return batch_reader
```

---

## Common Patterns

### Pattern 1: Joining Multiple Models

```python
def model(dbt, con):
    dbt.config(materialized='table')

    # Get multiple upstream models
    customers = dbt.ref("customers")
    orders = dbt.ref("orders")

    # Join them with SQL
    result = con.query("""
        SELECT
            c.customer_id,
            c.name,
            COUNT(o.order_id) as order_count,
            SUM(o.amount) as total_spent
        FROM customers c
        LEFT JOIN orders o ON c.customer_id = o.customer_id
        GROUP BY c.customer_id, c.name
    """)

    return result
```

### Pattern 2: Using Sources

```python
def model(dbt, con):
    # Reference external data sources
    raw_data = dbt.source("raw_database", "transactions")

    # Clean and transform
    clean_data = raw_data.filter("transaction_date >= '2024-01-01'")

    return clean_data
```

### Pattern 3: Machine Learning

```python
def model(dbt, con):
    import pandas as pd
    from sklearn.ensemble import RandomForestClassifier

    dbt.config(materialized='table')

    # Get training data
    df = dbt.ref("training_data").df()

    # Train model
    X = df[['feature1', 'feature2', 'feature3']]
    y = df['target']

    model = RandomForestClassifier()
    model.fit(X, y)

    # Get prediction data
    pred_data = dbt.ref("prediction_data").df()

    # Make predictions
    pred_data['prediction'] = model.predict(pred_data[['feature1', 'feature2', 'feature3']])

    return pred_data
```

### Pattern 4: Complex Data Cleaning

```python
def model(dbt, con):
    import pandas as pd
    import re

    df = dbt.ref("raw_customer_data").df()

    # Complex text cleaning
    df['email'] = df['email'].str.lower().str.strip()
    df['phone'] = df['phone'].apply(lambda x: re.sub(r'\D', '', str(x)))

    # Handle nulls
    df['last_purchase_date'] = df['last_purchase_date'].fillna(pd.Timestamp('1900-01-01'))

    # Type conversions
    df['customer_since'] = pd.to_datetime(df['customer_since'])

    return df
```

### Pattern 5: Working with APIs

```python
def model(dbt, con):
    import pandas as pd
    import requests

    dbt.config(materialized='table')

    # Get customer list
    customers = dbt.ref("customers").df()

    # Enrich with API data
    enriched_data = []
    for _, customer in customers.iterrows():
        response = requests.get(f"https://api.example.com/enrich/{customer['id']}")
        if response.ok:
            data = response.json()
            enriched_data.append({
                'customer_id': customer['id'],
                'enrichment_score': data.get('score'),
                'category': data.get('category')
            })

    # Combine with original data
    enrichment_df = pd.DataFrame(enriched_data)
    result = customers.merge(enrichment_df, left_on='id', right_on='customer_id', how='left')

    return result
```

---

## Model Configuration

Configure your Python models using `dbt.config()`:

```python
def model(dbt, con):
    dbt.config(
        materialized='table',        # 'table', 'view', 'incremental', 'external'
        schema='analytics',           # Custom schema
        alias='my_custom_name',       # Custom table name
        tags=['daily', 'important'],  # Tags for selection
        meta={'owner': 'data-team'}   # Metadata
    )

    return dbt.ref("source_data")
```

### Materialization Options

- **`table`** (default): Creates a physical table
- **`view`**: Creates a view
- **`incremental`**: Supports incremental updates
- **`external`**: Writes to external file (Parquet/CSV/JSON)

---

## Incremental Models

Incremental Python models process only new/changed data:

```python
def model(dbt, con):
    dbt.config(
        materialized='incremental',
        unique_key='id'
    )

    # Get upstream data
    df = dbt.ref("source_table")

    if dbt.is_incremental:
        # On incremental runs, only process new records
        max_date = con.execute("SELECT MAX(updated_at) FROM {{ this }}").fetchone()[0]
        df = df.filter(f"updated_at > '{max_date}'")

    return df
```

### Incremental Strategies

```python
def model(dbt, con):
    dbt.config(
        materialized='incremental',
        unique_key='id',
        incremental_strategy='delete+insert'  # or 'append'
    )

    # Your transformation logic
    return dbt.ref("source_data")
```

---

## Batch Processing (Large Datasets)

For datasets larger than memory, use batch processing:

```python
import pyarrow as pa

def batcher(batch_reader: pa.RecordBatchReader):
    """Process data in chunks"""
    for batch in batch_reader:
        # Convert to Pandas for processing
        df = batch.to_pandas()

        # Apply transformations
        df['new_column'] = df['old_column'] * 2
        df = df[df['amount'] > 0]

        # Yield back as Arrow batch
        yield pa.RecordBatch.from_pandas(df)

def model(dbt, con):
    # Get data as streaming batches (100k rows at a time)
    big_model = dbt.ref("huge_dataset")
    batch_reader = big_model.record_batch(100_000)

    # Process in batches
    batch_iter = batcher(batch_reader)

    # Return streaming result
    return pa.RecordBatchReader.from_batches(batch_reader.schema, batch_iter)
```

---

## Working with DuckDB Relations

DuckDB Relations are lazy and chainable:

```python
def model(dbt, con):
    df = dbt.ref("sales")

    # Chain operations (all lazy)
    df = df.filter("year = 2024")
    df = df.aggregate("customer_id, SUM(amount) as total")
    df = df.order("total DESC")
    df = df.limit(100)

    # Convert to other formats if needed
    pandas_df = df.df()       # To Pandas
    polars_df = df.pl()       # To Polars
    arrow_table = df.arrow()  # To PyArrow

    return df  # Return lazy relation for best performance
```

### DuckDB Relation Methods

```python
# Filtering
df.filter("amount > 1000")
df.filter("status = 'active' AND year >= 2020")

# Aggregation
df.aggregate("category, COUNT(*) as count, SUM(amount) as total")

# Ordering
df.order("amount DESC")

# Limiting
df.limit(100)

# Projection
df.project("customer_id, name, total_spent")

# Joining (use SQL instead)
result = con.query("""
    SELECT * FROM df1
    JOIN df2 ON df1.id = df2.id
""")
```

---

## Mixing SQL and Python

Execute SQL directly within Python models:

```python
def model(dbt, con):
    # Create temporary tables
    con.execute("""
        CREATE TEMP TABLE temp_summary AS
        SELECT
            customer_id,
            SUM(amount) as total_spent,
            COUNT(*) as order_count
        FROM {{ ref('orders') }}
        GROUP BY customer_id
    """)

    # Query the temp table
    df = con.query("SELECT * FROM temp_summary WHERE total_spent > 1000")

    # Continue with Python
    pandas_df = df.df()
    pandas_df['avg_order'] = pandas_df['total_spent'] / pandas_df['order_count']

    return pandas_df
```

---

## Testing Python Models

### Schema Tests

Test Python models like SQL models in `schema.yml`:

```yaml
models:
  - name: my_python_model
    columns:
      - name: customer_id
        tests:
          - unique
          - not_null
      - name: total_spent
        tests:
          - not_null
          - dbt_utils.accepted_range:
              min_value: 0
```

### Unit Tests

```python
# tests/test_my_model.py
def test_model_logic():
    import pandas as pd

    # Create test data
    test_df = pd.DataFrame({
        'revenue': [100, 200, 300],
        'cost': [60, 120, 180]
    })

    # Simulate model logic
    test_df['profit'] = test_df['revenue'] - test_df['cost']

    assert test_df['profit'].min() >= 0
    assert len(test_df) == 3
```

---

## Performance Tips

### 1. Use DuckDB Relations When Possible

```python
# ✅ GOOD - Lazy evaluation, zero-copy
def model(dbt, con):
    return dbt.ref("sales").filter("amount > 100")

# ❌ SLOWER - Loads data into memory
def model(dbt, con):
    df = dbt.ref("sales").df()
    return df[df['amount'] > 100]
```

### 2. Push Filters Down

```python
# ✅ GOOD - Filter before converting to Pandas
def model(dbt, con):
    df = dbt.ref("huge_table").filter("year = 2024").df()
    # Now work with smaller dataset in Pandas
    return df

# ❌ SLOWER - Loads everything first
def model(dbt, con):
    df = dbt.ref("huge_table").df()
    return df[df['year'] == 2024]
```

### 3. Use Batch Processing for Large Data

```python
# ✅ GOOD - Processes in chunks
def model(dbt, con):
    batch_reader = dbt.ref("huge_table").record_batch(100_000)
    return batch_reader

# ❌ OUT OF MEMORY - Tries to load everything
def model(dbt, con):
    return dbt.ref("huge_table").df()
```

### 4. Let DuckDB Do SQL Operations

```python
# ✅ GOOD - DuckDB handles SQL efficiently
def model(dbt, con):
    return con.query("""
        SELECT customer_id, SUM(amount) as total
        FROM {{ ref('orders') }}
        GROUP BY customer_id
    """)

# ❌ SLOWER - Pulls data to Pandas for aggregation
def model(dbt, con):
    df = dbt.ref("orders").df()
    return df.groupby('customer_id')['amount'].sum()
```

---

## Debugging

### Print Statements

```python
def model(dbt, con):
    df = dbt.ref("sales")

    # Debug: Print row count
    count = con.query("SELECT COUNT(*) FROM df").fetchone()[0]
    print(f"Processing {count} rows")

    # Debug: Print sample data
    sample = df.limit(5).df()
    print(sample.head())

    return df
```

### Error Handling

```python
def model(dbt, con):
    try:
        df = dbt.ref("sales")
        result = df.filter("amount > 0")
        return result
    except Exception as e:
        print(f"Error processing model: {e}")
        # Return empty result or re-raise
        raise
```

---

## Common Pitfalls

### 1. Modifying Data In-Place

```python
# ❌ BAD - Modifies original data
def model(dbt, con):
    df = dbt.ref("sales").df()
    df['amount'] = df['amount'] * 1.1  # In-place modification
    return df

# ✅ GOOD - Creates new column
def model(dbt, con):
    df = dbt.ref("sales").df()
    df = df.copy()
    df['amount'] = df['amount'] * 1.1
    return df
```

### 2. Not Handling Empty Results

```python
# ❌ BAD - May fail on empty data
def model(dbt, con):
    df = dbt.ref("sales").df()
    max_date = df['date'].max()  # Fails if empty
    return df[df['date'] == max_date]

# ✅ GOOD - Checks for empty data
def model(dbt, con):
    df = dbt.ref("sales")
    if con.query("SELECT COUNT(*) FROM df").fetchone()[0] == 0:
        return df  # Return empty relation

    df = df.df()
    max_date = df['date'].max()
    return df[df['date'] == max_date]
```

### 3. Memory Leaks with Large Data

```python
# ❌ BAD - Accumulates data in memory
def model(dbt, con):
    results = []
    for i in range(1000):
        df = con.query(f"SELECT * FROM big_table WHERE id = {i}").df()
        results.append(df)
    return pd.concat(results)  # May run out of memory

# ✅ GOOD - Process in batches
def model(dbt, con):
    return con.query("""
        SELECT * FROM big_table
        WHERE id BETWEEN 0 AND 999
    """)
```

---

## Advanced: Custom UDFs

Register Python functions for use in SQL:

```python
def model(dbt, con):
    # Define Python function
    def calculate_discount(amount, customer_type):
        if customer_type == 'premium':
            return amount * 0.20
        elif customer_type == 'regular':
            return amount * 0.10
        return 0

    # Register as UDF
    con.create_function('calculate_discount', calculate_discount)

    # Use in SQL
    result = con.query("""
        SELECT
            order_id,
            amount,
            customer_type,
            calculate_discount(amount, customer_type) as discount
        FROM {{ ref('orders') }}
    """)

    return result
```

---

## Best Practices

1. **Start with DuckDB Relations** - Only convert to Pandas/Polars when you need specific library features
2. **Use SQL for Set Operations** - Joins, aggregations, filtering are faster in SQL
3. **Use Python for Complex Logic** - Machine learning, API calls, complex transformations
4. **Process in Batches** - For datasets larger than memory
5. **Test Incrementally** - Start with `LIMIT` during development
6. **Document Your Code** - Python models can be complex, add comments
7. **Handle Edge Cases** - Empty data, nulls, type mismatches
8. **Profile Performance** - Use `dbt run --profiles-dir` with timing enabled

---

## Resources

- [dbt Python models documentation](https://docs.getdbt.com/docs/build/python-models)
- [DuckDB Python API](https://duckdb.org/docs/api/python/overview)
- [Apache Arrow documentation](https://arrow.apache.org/docs/python/)
- [dbt-duckdb GitHub](https://github.com/jwills/dbt-duckdb)

---

## Need Help?

- Check [dbt-duckdb issues](https://github.com/jwills/dbt-duckdb/issues)
- Join [dbt Slack](https://www.getdbt.com/community/join-the-community/) #db-duckdb channel
- Review [example projects](https://github.com/jwills/dbt-duckdb/tree/master/tests/functional/adapter)
