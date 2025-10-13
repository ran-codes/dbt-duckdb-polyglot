# Getting Started with dbt-duckdb Adapter Development

Welcome! Here's a comprehensive guide to help you get started making changes to the dbt-duckdb adapter.

## Project Overview

- **Core adapter code**: 25 Python files in `dbt/adapters/duckdb/`
- **Test files**: 59 test files in `tests/`
- **Main components**:
  - `impl.py` - Core adapter implementation
  - `credentials.py` - Connection credentials
  - `connections.py` - Database connections
  - `plugins/` - Plugin system

## Setup: Getting Your Development Environment Ready

### 1. Install Development Dependencies

```bash
pip install -e .
pip install -r dev-requirements.txt
```

This installs the adapter in "editable" mode, meaning your code changes take effect immediately.

### 2. Verify Installation

```bash
python -c "import dbt.adapters.duckdb; print('Success!')"
```

## Making Changes: The Development Workflow

### 1. **Make Your Code Changes**
   - Edit files in `dbt/adapters/duckdb/`
   - Most changes will be in:
     - `impl.py` - Adapter methods
     - `credentials.py` - Profile configuration
     - `plugins/` - Plugin features

### 2. **Run Type Checking** (Optional but recommended)
```bash
mypy dbt/adapters/duckdb
```

### 3. **Run Linting** (Optional)
```bash
ruff check dbt/adapters/duckdb
```

## Testing: How to Test Your Changes

### Interactive Testing (Quick & Easy!)

The adapter includes a built-in **interactive shell** for rapid testing:

```bash
python -m dbt.adapters.duckdb.cli
```

This launches an interactive environment where you can:
- Run dbt commands (`run`, `test`, `build`, etc.)
- Test your changes immediately
- See results in the auto-launched DuckDB UI
- No need to set up a full dbt project!

You can specify a profile:
```bash
python -m dbt.adapters.duckdb.cli --profile my_profile
```

### Manual Testing with a Test Project

Create a simple test project:

```bash
mkdir my_test_project
cd my_test_project
dbt init
```

Configure `profiles.yml` (usually at `~/.dbt/profiles.yml`):
```yaml
default:
  outputs:
    dev:
      type: duckdb
      path: test.duckdb  # or omit for in-memory
  target: dev
```

Then test your changes:
```bash
dbt debug    # Test connection
dbt run      # Run models
dbt test     # Run tests
```

### Running Automated Tests

The project uses **pytest** for testing:

#### Run ALL tests:
```bash
pytest
```

#### Run specific test files:
```bash
pytest tests/unit/test_credentials.py
pytest tests/functional/adapter/test_basic.py
```

#### Run tests matching a pattern:
```bash
pytest -k "test_attach"
```

#### Run with different profiles:
```bash
# In-memory (default)
pytest --profile memory

# File-based
pytest --profile file

# MotherDuck (requires token)
pytest --profile md
```

#### Run tests in parallel (faster!):
```bash
pytest -n auto  # Use all CPU cores
```

### Understanding Test Structure

- **Unit tests** (`tests/unit/`): Test individual functions/classes
- **Functional tests** (`tests/functional/`): Test full adapter behavior with real dbt projects

Example test locations:
- Credentials: `tests/unit/test_credentials.py`
- Basic adapter: `tests/functional/adapter/test_basic.py`
- External files: `tests/functional/adapter/test_external.py`
- Plugins: `tests/functional/plugins/`

## Common Development Tasks

### 1. Adding a New Feature
- Add implementation in `dbt/adapters/duckdb/`
- Add tests in `tests/unit/` or `tests/functional/`
- Test interactively with the CLI shell
- Run automated tests

### 2. Fixing a Bug
- Find the relevant code (use grep or the tests as a guide)
- Make the fix
- Add a test that would have caught the bug
- Run the test suite

### 3. Adding a Plugin
- Look at existing plugins in `dbt/adapters/duckdb/plugins/`
- Create your plugin class inheriting from `BasePlugin`
- Add tests in `tests/functional/plugins/`

## Debugging Tips

1. **Use the interactive shell** - Best for quick iteration
2. **Add print statements** - Simple but effective
3. **Use pytest with `-s` flag** - See print output: `pytest -s`
4. **Use `ipdb`** (included in dev requirements):
   ```python
   import ipdb; ipdb.set_trace()
   ```
5. **Run single tests** - Faster feedback: `pytest tests/unit/test_file.py::test_function`

## Key Files to Know

| File | Purpose |
|------|---------|
| `impl.py` | Core adapter methods (execute queries, create tables, etc.) |
| `credentials.py` | Profile configuration & validation |
| `connections.py` | Database connection management |
| `relation.py` | Table/view relation handling |
| `cli.py` | Interactive shell |

## Project Structure

```
dbt-duckdb/
├── dbt/adapters/duckdb/          # Core adapter code
│   ├── __init__.py
│   ├── impl.py                   # Main adapter implementation
│   ├── credentials.py            # Profile configuration
│   ├── connections.py            # Connection management
│   ├── relation.py               # Relation (table/view) handling
│   ├── column.py                 # Column type handling
│   ├── cli.py                    # Interactive shell
│   ├── plugins/                  # Plugin system
│   │   ├── __init__.py
│   │   ├── excel.py
│   │   ├── gsheet.py
│   │   ├── iceberg.py
│   │   └── ...
│   └── environments/             # Environment-specific code
├── tests/
│   ├── unit/                     # Unit tests
│   │   ├── test_credentials.py
│   │   ├── test_duckdb_adapter.py
│   │   └── ...
│   ├── functional/               # Integration tests
│   │   ├── adapter/
│   │   │   ├── test_basic.py
│   │   │   ├── test_external.py
│   │   │   ├── test_attach.py
│   │   │   └── ...
│   │   └── plugins/
│   │       ├── test_excel.py
│   │       ├── test_iceberg.py
│   │       └── ...
│   └── conftest.py               # Pytest configuration
├── setup.py                      # Package setup
├── setup.cfg                     # Package configuration
├── dev-requirements.txt          # Development dependencies
└── README.md                     # Project documentation
```

## Git Workflow

This is a GitHub project. Standard workflow:
1. Create a branch: `git checkout -b my-feature`
2. Make changes & commit: `git commit -m "Description"`
3. Push: `git push origin my-feature`
4. Create a Pull Request on GitHub

## Getting Help

- Check the `README.md` for feature documentation
- Look at existing tests for examples
- Check the `tests/` directory for how features are tested
- Review existing plugins for patterns

## Quick Reference Commands

```bash
# Install in dev mode
pip install -e . -r dev-requirements.txt

# Interactive testing (recommended!)
python -m dbt.adapters.duckdb.cli

# Run all tests
pytest

# Run specific test file
pytest tests/unit/test_credentials.py

# Run tests with keyword match
pytest -k "attach"

# Run tests in parallel
pytest -n auto

# Type checking
mypy dbt/adapters/duckdb

# Linting
ruff check dbt/adapters/duckdb

# Format code
ruff format dbt/adapters/duckdb
```

## Development Best Practices

### 1. Write Tests First (TDD)
- Write a failing test that describes what you want
- Implement the feature to make the test pass
- Refactor as needed

### 2. Run Tests Frequently
- Run unit tests after small changes
- Run full test suite before pushing
- Use `pytest -x` to stop at first failure

### 3. Check Code Quality
```bash
# Run all checks
mypy dbt/adapters/duckdb
ruff check dbt/adapters/duckdb
pytest
```

### 4. Use the Interactive Shell for Experimentation
The interactive shell is perfect for:
- Testing new features quickly
- Debugging issues
- Understanding how the adapter works
- Validating changes before writing tests

## Common Patterns

### Adding a New Profile Configuration Option

1. Edit `credentials.py`:
```python
@dataclass
class DuckDBCredentials(Credentials):
    # Add your new field
    my_new_option: Optional[str] = None
```

2. Add validation logic if needed
3. Use the option in `connections.py` or `impl.py`
4. Add tests in `tests/unit/test_credentials.py`

### Adding a New Adapter Method

1. Edit `impl.py`:
```python
@available
def my_new_method(self, arg1: str) -> str:
    """Documentation for the method."""
    # Implementation
    return result
```

2. Add tests in `tests/functional/adapter/`

### Creating a New Plugin

1. Create `dbt/adapters/duckdb/plugins/myplugin.py`:
```python
from dbt.adapters.duckdb.plugins import BasePlugin

class Plugin(BasePlugin):
    def initialize(self, config: dict):
        # Setup code
        pass

    def configure_connection(self, conn):
        # Configure the DuckDB connection
        pass
```

2. Add tests in `tests/functional/plugins/test_myplugin.py`

## Troubleshooting

### Tests Failing with "Too many open files"
The project increases file limits in `conftest.py`, but you may need to increase system limits:
```bash
ulimit -n 4096  # macOS/Linux
```

### Import Errors
Make sure you installed in editable mode:
```bash
pip install -e .
```

### DuckDB Version Issues
The adapter targets DuckDB 1.1.x. Check your version:
```bash
python -c "import duckdb; print(duckdb.__version__)"
```

## Resources

- [dbt Adapter Development Guide](https://docs.getdbt.com/docs/contributing/adapter-development)
- [DuckDB Python API](https://duckdb.org/docs/api/python/overview)
- [dbt-duckdb README](../README.md)
- [dbt-tests-adapter Documentation](https://github.com/dbt-labs/dbt-adapters)

---

**Pro tip**: Start with the **interactive shell** (`python -m dbt.adapters.duckdb.cli`) - it's the fastest way to test your changes without setting up a full dbt project!

Happy coding!
