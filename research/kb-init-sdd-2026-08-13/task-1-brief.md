### Task 1: 项目骨架与 CLI 入口

**Files:**
- Create: `pyproject.toml`
- Create: `src/kb_init/__init__.py`
- Create: `src/kb_init/cli.py`
- Test: `tests/test_cli.py`

**Interfaces:**
- Consumes: 无
- Produces: `kb_init.__version__: str`；`kb_init.cli.main(argv: list[str] | None = None) -> int`

- [ ] **Step 1: 写失败的测试**

```python
# tests/test_cli.py
import pytest
from kb_init.cli import main


def test_version_flag_prints_version(capsys):
    rc = main(["--version"])
    captured = capsys.readouterr()
    assert rc == 0
    assert captured.out.strip() != ""


def test_no_args_returns_usage_error():
    assert main([]) == 2
```

- [ ] **Step 2: 运行测试确认失败**

Run: `uv run pytest tests/test_cli.py -v`
Expected: FAIL —— `ModuleNotFoundError: No module named 'kb_init'`

- [ ] **Step 3: 写最小实现**

```toml
# pyproject.toml
[project]
name = "kb-init"
version = "0.1.0"
description = "Compile your old note exports into a knowledge base your AI agent can actually use"
requires-python = ">=3.12"
dependencies = ["PyYAML>=6.0"]

[project.scripts]
kb-init = "kb_init.cli:main_entry"

[build-system]
requires = ["hatchling"]
build-backend = "hatchling.build"

[tool.hatch.build.targets.wheel]
packages = ["src/kb_init"]

[dependency-groups]
dev = ["pytest>=8.0"]
```

```python
# src/kb_init/__init__.py
__version__ = "0.1.0"
```

```python
# src/kb_init/cli.py
import argparse
import sys

from kb_init import __version__


def build_parser() -> argparse.ArgumentParser:
    parser = argparse.ArgumentParser(
        prog="kb-init",
        description="把笔记导出编译成 AI 能用的知识库",
    )
    parser.add_argument("--version", action="version", version=__version__)
    parser.add_argument(
        "--wikilinks",
        action="store_true",
        help="输出 [[wikilink]] 方言（默认输出标准相对路径链接）",
    )
    parser.add_argument("source", nargs="?", help="导出文件夹或 zip 路径")
    parser.add_argument("-o", "--out", default="kb-out", help="输出目录（默认 kb-out）")
    return parser


def main(argv: list[str] | None = None) -> int:
    parser = build_parser()
    args = parser.parse_args(argv)
    if args.source is None:
        parser.print_usage(sys.stderr)
        return 2
    return 0


def main_entry() -> None:
    sys.exit(main())
```

- [ ] **Step 4: 运行测试确认通过**

Run: `uv run pytest tests/test_cli.py -v`
Expected: PASS（2 passed）

- [ ] **Step 5: 提交**

```bash
git add pyproject.toml src/kb_init/__init__.py src/kb_init/cli.py tests/test_cli.py
git commit -m "feat: 项目骨架与 CLI 入口"
```

---

