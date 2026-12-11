# Task 9 Report — 串联管线并接上 CLI

commit: 847c387

## 完成情况

5 个 Step 按顺序全部完成，无回归，测试从 58 → 63 passed。

## 代码决策

### 1. zip 临时目录清理（坑 1）

brief 的实现：`files = walk_source(source)` 在 zip 路径内部创建 tmpdir，无任何清理保证。

解决方案：在 `run()` 里区分 zip/目录，zip 路径通过 `contextlib.ExitStack` + `tempfile.TemporaryDirectory` 管理：

```python
with contextlib.ExitStack() as stack:
    if source.is_file() and source.suffix.lower() == ".zip":
        tmp_dir = Path(stack.enter_context(
            tempfile.TemporaryDirectory(prefix="kb-init-")))
        base = safe_extract(source, tmp_dir)
        files = walk_source(base)
    else:
        base = source
        files = walk_source(source)
    # ... pipeline 在 with 内执行完，ExitStack 退出时清理 tmp_dir
    return summarize(docs)
```

`return` 在 `with` 块内，ExitStack.__exit__ 在 return 前被调用，保证清理。

### 2. `_common_root` 单文件 bug（坑 3）

**问题**：brief 用 `f.parts`（含文件名）做前缀计算。单文件 zip 场景：
- `walk_source` 提取后得到 `/tmp/kb-init-xxx/notes.md`
- `_common_root([Path('/tmp/kb-init-xxx/notes.md')])` → 所有 parts 唯一 → common 包含 `notes.md`
- 返回 `/tmp/kb-init-xxx/notes.md`（文件本身，不是目录）
- `parse_file(path, base)` 中 `path.relative_to(base)` = `Path('.')` → `source_relpath = '.'` → doc_id 错误

**修复**：改用 `f.parent.parts`：
- 单文件：`('/'. 'tmp', 'kb-init-xxx')` → 返回 `/tmp/kb-init-xxx` ✓
- 同级多文件：`a.md`/`b.md` 的 parent 相同 → 返回同一目录 ✓
- 跨目录：zip groups 在 filename 层截断，不影响 ✓

注：新的 ExitStack 实现中 `_common_root` 不在主调用路径（zip 用 `base = safe_extract(...)` 直接拿到目录），但仍保留修复版本作为文档和备用工具。

### 3. cli.py `try/except SystemExit` 结构保留（坑 2）

未改动 `build_parser()` 和 `try/except SystemExit` 包装，只替换 `return 0` 占位分支。

## 测试结果

```
63 passed in 0.25s
```

新增 5 个 e2e 测试，全部通过，无回归。
