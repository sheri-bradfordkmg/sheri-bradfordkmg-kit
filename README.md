# sheri-bradfordkmg-kit

Summarize numeric CSV columns (n / min / max / mean).

Small, dependency-free Python utility package generated for day-to-day file chores.
Standard library only — no third-party imports.

## Install

```bash
pip install -e .
```

## Usage

```bash
python -m sheri_bradfordkmg_kit.cli --help
```

```python
from sheri_bradfordkmg_kit.core import SheriBradfordkmgTool

tool = SheriBradfordkmgTool()
print(tool)
```

## Layout

```
sheri_bradfordkmg_kit/
  __init__.py
  core.py
  cli.py
tests/
  test_core.py
```

## License

MIT © 2026 sheri-bradfordkmg
