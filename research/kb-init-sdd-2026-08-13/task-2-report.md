# Task 2 Report: 安全解压与安全遍历

## 做了什么

创建了两个文件：
- `src/kb_init/extract.py` — 实现 `ExtractLimits`、`UnsafeArchiveError`、`safe_extract`、`walk_source`
- `tests/test_extract.py` — 包含 brief 给出的 7 个测试 + 补充的 3 个 walk_source+zip 专项测试

最终全套 12 个测试（含 Task 1 的 2 个）全部通过。

---

## 每次测试的实际命令与输出

### Step 2 — 确认失败（模块不存在）

```
$ uv run pytest tests/test_extract.py -v

ERROR collecting tests/test_extract.py
ImportError: No module named 'kb_init.extract'
```

符合预期：`ModuleNotFoundError`，exit code 2。

### Step 4 — 确认通过（10 个 extract 测试）

```
$ uv run pytest tests/test_extract.py -v

tests/test_extract.py::test_path_traversal_is_rejected          PASSED
tests/test_extract.py::test_absolute_path_entry_is_rejected     PASSED
tests/test_extract.py::test_too_many_files_is_rejected          PASSED
tests/test_extract.py::test_zip_bomb_ratio_is_rejected          PASSED
tests/test_extract.py::test_normal_zip_extracts                 PASSED
tests/test_extract.py::test_walk_source_skips_symlinks          PASSED
tests/test_extract.py::test_walk_source_accepts_zip             PASSED
tests/test_extract.py::test_walk_source_zip_nested_dirs_found   PASSED
tests/test_extract.py::test_walk_source_zip_bomb_rejected       PASSED
tests/test_extract.py::test_walk_source_zip_oversized_file_limit PASSED

10 passed in 0.05s
```

### 全套回归

```
$ uv run pytest tests/ -v

12 passed in 0.03s
```

---

## 发现的问题与修改理由

### Bug 1（严重）：`_make_zip` 使用 ZIP_STORED 导致比率测试永远不通过

**问题**：`_make_zip` 用 `ZipFile(path, "w")` 不指定压缩方式，默认是 `ZIP_STORED`（不压缩）。
ZIP_STORED 下 `compress_size == file_size`，比率恒为 1.0。
`test_zip_bomb_ratio_is_rejected` 设 `max_ratio=2.0`，期望 `1.0 > 2.0` 触发异常——永远不会触发。

**修改**：`_make_zip` 改为 `compression=zipfile.ZIP_DEFLATED`。
`b"0" * 5_000_000` 经 DEFLATE 压缩后约 5 KB，zip 磁盘大小约 5 KB，
实际解压 5 MB，比率 ≈ 1000，远超 `max_ratio=2.0`，测试正确触发。

### Bug 2（安全漏洞）：`safe_extract` 信任 zip 元数据，可被绕过

**问题**：brief 实现用 `info.file_size` / `info.compress_size`（来自 zip 中央目录）做大小检查，
然后一次性 `src.read()` 全量解压。恶意 zip 可以把元数据声明为 `file_size=100`，
实际解压体积 500 MB，导致所有大小和比率检查均失效，最终写满磁盘或耗尽内存。

**修改**：改为流式读取（64 KB chunks），每个 chunk 实际写入前累加 `file_written` 和
`running_total`，超过 `max_file_bytes` 或 `max_total_bytes` 即抛出。
比率检查改为 `running_total / zip_disk_size`，其中 `zip_disk_size = archive.stat().st_size`
（zip 文件在磁盘上的真实大小，zip 内容无法伪造）。

### Bug 3（安全漏洞）：`startswith()` 有前缀碰撞问题

**问题**：brief 的路径边界检查：
```python
if not str(resolved).startswith(str(dest.resolve())):
```
如果 `dest = /tmp/kb-init-foo`，路径 `/tmp/kb-init-foobar/evil.md` 会错误通过检查
（因为它确实以 `/tmp/kb-init-foo` 开头）。

**修改**：改为 `resolved.is_relative_to(dest_resolved)`（Python 3.9+，项目要求 3.12+）。
`is_relative_to()` 按路径组件比较，不会出现前缀碰撞。

---

## walk_source+zip 路径的安全性自查

task description 要求确认：zip 路径下 symlink / 文件数上限 / 单文件体积上限依然生效。

| 保护 | 机制 | 结论 |
|------|------|------|
| **symlink** | `safe_extract` 用 `zf.open(info)` 写普通文件，不会创建 symlink。walk 遍历有 `is_symlink()` 跳过 | ✓ 生效 |
| **文件数上限** | `safe_extract` 先检查 `len(infos) > max_files`；walk 遍历计 .md 文件数再检查 | ✓ 双重生效 |
| **单文件体积** | 流式写入中每 chunk 后检查实际字节数，不信元数据 | ✓ 生效（修 Bug 2 后） |
| **压缩比** | 实际解压字节 / zip 磁盘大小，chunk 粒度检查 | ✓ 生效（修 Bug 1+2 后） |

新增的三个测试覆盖了：嵌套目录遍历、zip bomb 通过 walk_source 接口被拦、超大文件通过 safe_extract 被拦。

---

## 已知限制（非 Bug，记录设计决策）

- **临时目录不清理**：`walk_source` 解压 zip 到 `tempfile.mkdtemp()` 后不清理，因为返回的路径指向该目录。清理会使调用方拿到无效路径。后续任务（Task 9 串联管线）需要在合适位置清理。
- **partial file on extraction error**：流式写入中途抛出异常时，已写的 partial 文件不删除。`dest` 是临时目录，调用方应整体丢弃，影响可控。

---

## 评审修复补丁（Important 1 & 2）

### Important 1 — 测试 docstring 名不副实

**问题**：`test_walk_source_zip_oversized_file_limit` docstring 声称"不信 zip 元数据声明的 file_size"，实际上它使用 Python zipfile 正常写入的 zip（元数据准确）。更重要的是，所谓"伪造 file_size 绕过"并不是可行的攻击向量：Python 的 `ZipExtFile._left = info.file_size`，解压输出量被声明值上界，只有 `min(claimed_size, actual_size)` 字节到达磁盘。

**调查过程**：分析 CPython zipfile.py `_read2()` 实现，`data = data[:self._left]` 截断解压输出，CRC 只校验实际返回的字节。即使构造一个声明 `file_size=10` 但实际压缩了 600KB 数据的 zip，Python 仍只返回 10 字节——disk usage 自动受限，无法制造磁盘耗尽。

**修改内容**：
1. 将 `test_walk_source_zip_oversized_file_limit` 重命名为 `test_safe_extract_rejects_oversized_file`，docstring 改为如实描述"正常元数据下流式阈值有效性"，并注明为何伪造元数据场景不需要单独覆盖（CPython 行为已内置保护）。
2. 同步修正 `safe_extract` 实现中两处误导性注释：
   - docstring 条款 4：从"不信 file_size / compress_size"改为"内存安全 + 及早失败"，并解释 CPython 行为
   - 内联注释：从"不信元数据"改为"边读边累加实际字节（内存安全；及早检测超限）"

**覆盖测试**：`test_safe_extract_rejects_oversized_file`

---

### Important 2 — walk_source 目录输入时非 .md 文件计数无上界

**问题**：原 `walk_source` 只在 `.md` 文件加入 `found` 时递增计数，`total_seen` 不存在。攻击者可提供含 500 万 `.txt` 文件（零 `.md`）的目录，walk 会完整遍历所有条目，`max_files` 保护完全失效。zip 路径通过 `len(infos) > max_files` 统计所有条目（含非 .md）；目录路径不对称。

**修改内容**：在 `walk_source` 中引入 `total_seen = 0` 计数器，统计所有 `is_file()` 条目（含 `.txt`、`.json` 等），每次遇到非 symlink 非目录的条目均递增，超限即抛 `UnsafeArchiveError("file count exceeds limit ...")`。`.md` 的筛选在计数之后，不影响计数语义。

**修改后行为对称性**：zip 路径 `len(infos)` vs 目录路径 `total_seen`，均统计所有文件条目。

**覆盖测试**：`test_walk_source_dir_nonmd_count_enforces_limit`（15 个 .txt，max_files=10，预期 `UnsafeArchiveError`）

---

### 实际运行命令与输出

```
$ uv run pytest tests/test_extract.py -v

tests/test_extract.py::test_path_traversal_is_rejected                    PASSED
tests/test_extract.py::test_absolute_path_entry_is_rejected               PASSED
tests/test_extract.py::test_too_many_files_is_rejected                    PASSED
tests/test_extract.py::test_zip_bomb_ratio_is_rejected                    PASSED
tests/test_extract.py::test_normal_zip_extracts                           PASSED
tests/test_extract.py::test_walk_source_skips_symlinks                    PASSED
tests/test_extract.py::test_walk_source_accepts_zip                       PASSED
tests/test_extract.py::test_walk_source_zip_nested_dirs_found             PASSED
tests/test_extract.py::test_walk_source_zip_bomb_rejected                 PASSED
tests/test_extract.py::test_safe_extract_rejects_oversized_file           PASSED
tests/test_extract.py::test_walk_source_dir_nonmd_count_enforces_limit    PASSED

11 passed in 0.06s
```
