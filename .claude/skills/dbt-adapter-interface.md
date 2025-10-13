
# dbt Adapter Interface Quickstart

## Core Files

**`impl.py`** - Main adapter class
- Inherits from `SQLAdapter`
- Overrides SQL generation methods
- Handles dbt operations (compile, execute)

**`connections.py`** - Connection management
- `DuckDBConnectionManager` handles DB connections
- `DuckDBCredentials` stores config from profiles.yml
- Opens/closes connections

**`environments/`** - Execution contexts
- `python.py` - Python model execution
- Handles `dbt.ref()`, `dbt.source()`
- Materializes results

## Python Model Flow

1. dbt loads Python model file
2. Calls `model(dbt, session)` function
3. `dbt.ref()` returns DuckDB relation
4. Model returns dataframe/relation
5. Adapter materializes to table

## Key Methods to Override

**`impl.py`:**
- `execute()` - Run queries
- `quote()` - Identifier quoting
- Python model handling

**`connections.py`:**
- `open()` - Establish connection
- `execute()` - Run SQL

Start by reading `environments/python.py` - that's where R support would plug in.