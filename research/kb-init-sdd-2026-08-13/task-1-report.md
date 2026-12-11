# Task 1 Report: 项目骨架与 CLI 入口

## 做了什么

按 brief 五步完成：

1. 创建 `tests/test_cli.py`（两个测试：`--version` 返回 0、无参返回 2）
2. 创建 `pyproject.toml`（含 PyYAML 运行时依赖、pytest 开发依赖、hatchling 构建后端）并运行 `uv sync` 使 pytest 可用，确认 Step 2 失败
3. 创建 `src/kb_init/__init__.py`（`__version__ = "0.1.0"`）和 `src/kb_init/cli.py`（`build_parser` + `main` + `main_entry`）
4. 重新 `uv sync` 重装包，运行测试
5. 提交

## 每次测试运行的实际命令与输出

### Step 2：确认失败

```
$ uv run pytest tests/test_cli.py -v
============================= test session starts ==============================
platform darwin -- Python 3.12.13, pytest-9.1.1, pluggy-1.6.0 -- .venv/bin/python
collecting ... collected 0 items / 1 error

ImportError: No module named 'kb_init'
=============================== 1 error in 0.03s ===============================
```

预期 `ModuleNotFoundError: No module named 'kb_init'`，符合。

### Step 4（第一次，发现问题）

```
$ uv run pytest tests/test_cli.py -v
FAILED tests/test_cli.py::test_version_flag_prints_version - SystemExit: 0
PASSED tests/test_cli.py::test_no_args_returns_usage_error
1 failed, 1 passed in 0.05s
```

### Step 4（修复后）

```
$ uv run pytest tests/test_cli.py -v
PASSED tests/test_cli.py::test_version_flag_prints_version
PASSED tests/test_cli.py::test_no_args_returns_usage_error
2 passed in 0.00s
```

## 遇到的问题

**`argparse` version action 抛 SystemExit**

Brief 提供的 `main()` 实现直接调用 `parser.parse_args(argv)`，而 `argparse` 的 `action="version"` 会调用 `sys.exit(0)` 而不是返回。测试期待 `rc == 0`（return value），但 bare 实现会把 `SystemExit(0)` 传出 `main()`，导致测试失败。

修复方式：在 `main()` 里包裹 `try/except SystemExit as e: return int(e.code)`，把 argparse 的退出码翻译为返回值。这是标准的 argparse testability 模式，与 brief 的接口约定（`main() -> int`）完全一致，不改语义。

## 自查发现

- `uv.lock` 一并提交，保证 CI 环境可复现（brief 未说明，但属于 uv 项目的标准做法）
- `pyproject.toml` 内容与 brief 完全一致（逐字照抄）
- `[tool.hatch.build.targets.wheel] packages = ["src/kb_init"]` 已包含，后续任务新增模块无需改构建配置
- `main(argv)` 签名和返回码语义已按约定实现（无参数返回 2；version flag 返回 0）

## Commit

- `969f6d1` feat: 项目骨架与 CLI 入口
