### Task 5 Report — 新鲜度降级链

**做了什么**

创建 `src/kb_init/dates.py` 和 `tests/test_dates.py`，实现五级降级链：
frontmatter（`created` 优先于 `date`）→ body 正则 → filename → git log --diff-filter=A → unknown。
整个模块无任何 `st_mtime` 读取。

**测试命令与输出**

Step 2（确认失败）：
```
$ uv run pytest tests/test_dates.py -v
ERROR: ModuleNotFoundError: No module named 'kb_init.dates'
```

Step 4（确认通过）：
```
$ uv run pytest tests/test_dates.py -v
7 passed in 0.08s
```

**守卫测试真能红吗（验证结果）**

在实现末尾故意加 `_ = path.stat().st_mtime`，重跑单测：
```
FAILED tests/test_dates.py::test_never_reads_mtime
AssertionError: 实现读取了不可信的 st_mtime
```
确认能红。删除探针行后恢复 7 passed。

**发现的问题**

- `test_level4_git_first_commit` 依赖 `GIT_COMMITTER_DATE` 环境变量和 `--date` flag。
  原始 env dict 仅包含 `PATH=/usr/bin:/bin`，在 macOS 上 `/usr/bin/git` 存在，测试通过。
  若 git 安装在非标路径则需调整 PATH——当前环境无此问题。

**自查发现**

- `date_source` 两个字面量边界清晰：`parse_file` 产出 `"unresolved"`（未经降级链），
  `Document` 默认值 `"unknown"`（降级链跑完无结果）。本模块 `resolve_date` 是纯函数，
  不依赖 `date_source` 字段，无门控逻辑，故两个字面量不会混用。
- `_normalize` 做了范围校验（year 1900-2100 / month 1-12 / day 1-31），防止正则误匹配版本号等。

---

### Code Review 修复 — Important 1 & 2（2026-08-13）

**Important 1 修复：非法历法日期**

`_normalize` 原用 `day <= 31` 粗校验，`2024-02-30` / `2023-04-31` 等伪日期能通过。
修复：换用 `datetime.date(year, month, day)` 构造，捕获 `ValueError`，不可能的日期返回 `None`。

新增测试 2 条（`tests/test_dates.py`）：
- `test_invalid_date_feb30_returns_unknown` — body 含 "2024-02-30" → `(None, "unknown")`
- `test_invalid_date_apr31_returns_unknown` — body 含 "2023-04-31" → `(None, "unknown")`

**Important 2 修复：守卫覆盖不完整**

原守卫只 patch 了 `Path.stat`。扩展为覆盖五条路径：

| 探针写法 | 守卫能拦 | 报错信息 |
|---|---|---|
| `path.stat().st_mtime` | ✅ | `实现读取了不可信的 st_mtime` |
| `path.lstat().st_mtime` | ✅ | `实现读取了不可信的 st_mtime` |
| `os.stat(path).st_mtime` | ✅ | `实现读取了不可信的 st_mtime` |
| `os.path.getmtime(path)` | ✅ | `实现读取了不可信的 st_mtime via os.path.getmtime` |
| `os.path.getctime(path)` | ✅ | `实现读取了不可信的 st_ctime via os.path.getctime` |

每条均实证验证：在 `resolve_date` 末插入对应探针行 → `test_never_reads_mtime` 报 FAILED → 删除探针后恢复。

同时删除 `test_dates.py` 中的草稿残留 `real_stat = os.stat_result`（无引用）。

**最终测试结论**

```
$ uv run pytest tests/test_dates.py -v
9 passed in 0.11s
```
