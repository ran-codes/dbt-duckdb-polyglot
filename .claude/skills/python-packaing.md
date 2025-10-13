# Python Packaging Quickstart

## Structure
```
package/
├── setup.py          # Minimal: calls setup()
├── setup.cfg         # Main config: dependencies, metadata
├── pyproject.toml    # Modern alternative (uv uses this)
└── package_name/
    └── __init__.py
```

## Key Concepts

**Dependencies:**
```ini
[options]
install_requires =
    package>=1.0.0

[options.extras_require]
dev =
    pytest>=7.0.0
```

**Editable Install:**
```bash
pip install -e .        # Changes reflect immediately
```

**Publishing:**
```bash
python -m build         # Creates dist/
twine upload dist/*     # Uploads to PyPI
```

## uv Workflow
```bash
uv add package         # Auto-updates pyproject.toml
uv sync                # Install from uv.lock
uv lock                # Update lock file
```

