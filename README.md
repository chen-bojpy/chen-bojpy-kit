# chen-bojpy-kit

Count lines, words and characters, with totals.

Small, dependency-free Python utility package generated for day-to-day file chores.
Standard library only — no third-party imports.

## Install

```bash
pip install -e .
```

## Usage

```bash
python -m chen_bojpy_kit.cli --help
```

```python
from chen_bojpy_kit.core import ChenBojpyTool

tool = ChenBojpyTool()
print(tool)
```

## Layout

```
chen_bojpy_kit/
  __init__.py
  core.py
  cli.py
tests/
  test_core.py
```

## License

MIT © 2026 chen-bojpy
