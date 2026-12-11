### Task 6 Report — 清洗标记

**做了什么**

创建 `src/kb_init/clean.py` 和 `tests/test_clean.py`，实现：
- `CleanConfig(frozen=True)`：`min_body_chars=200`
- `mark(docs, config)` — 原地写 `status`/`drop_reason`，返回原列表（长度不变）
- `summarize(docs)` — 计数四键 dict

标记顺序：先判 stub（body.strip() 长度 < 阈值），再判 duplicate（content_hash 重复取首次 doc_id）。

**测试命令与输出**

Step 2（确认失败）：
```
$ uv run pytest tests/test_clean.py -v
ERROR: ModuleNotFoundError: No module named 'kb_init.clean'
```

Step 4（确认通过）：
```
$ uv run pytest tests/test_clean.py -v
6 passed in 0.01s
```

**发现的问题**

- `Document` 默认 `status="kept"`，`mark()` 会覆盖任何已有状态——对首次调用正确，
  对幂等重跑需注意：第二次调用时 `seen` dict 从空重建，所有文档重新判断，
  不会因上次结果残留而误判。
- `drop_reason` 在 stub 分支设为 `"stub"` 而非 `None`，`summarize` 用 `drop_reason=="stub"` 
  区分两种 dropped，逻辑一致。

**自查发现**

- 核心不变量 `len(mark(inputs)) == len(inputs)` 已有专项测试（`test_list_length_never_shrinks`）覆盖。
- `summarize` 中 dropped_duplicate 的判断用 `startswith("duplicate:")` 而非 `== "duplicate"`，
  与 `mark()` 写入格式 `"duplicate:{first}"` 完全对应。
