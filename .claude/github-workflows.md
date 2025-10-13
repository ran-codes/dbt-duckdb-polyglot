# dbt-duckdb GitHub Workflows

## Triggers

**`main.yml`** (CI Tests)
- Runs on: Push to `main` + all PRs
- Tests across Python versions, OS (Ubuntu/macOS/Windows)
- Runs pytest + dbt integration tests

**`integration.yml`** (Cross-version Tests)
- Runs on: PRs + scheduled (nightly/weekly)
- Tests against multiple dbt versions

**`pre-commit.yml`** (Code Quality)
- Runs on: Every push/PR
- Linting, formatting checks

**`release.yml`** (PyPI Publishing)
- Runs on: New release tag only
- Builds package, uploads to PyPI via `twine`

## For Development Fork

**Recommendation:** Disable workflows initially (slows development, may fail on WIP code). Re-enable when stable and ready for contributors.