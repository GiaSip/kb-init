# Task 3 Report: Document IR 模型与稳定 doc_id

## 做了什么

创建了两个文件：

- `src/kb_init/model.py`：`compute_doc_id`（SHA-256 路径取前 16 hex）、`compute_content_hash`（SHA-256 字节取前 16 hex）、`Document` dataclass，含所有规定字段与默认值
- `tests/test_model.py`：5 个测试，按 brief 逐字照抄

## 测试命令与输出

**Step 2（确认失败）：**
```
uv run pytest tests/test_model.py -v
ERROR: ModuleNotFoundError: No module named 'kb_init.model'
exit code 2 — 符合预期
```

**Step 4（确认通过）：**
```
uv run pytest tests/test_model.py -v
5 passed in 0.01s
```

## 发现的问题

无。实现与测试完全匹配 brief，无需调整。

## 自查发现

- `Document.frontmatter` 使用 `field(default_factory=dict)` 而非 `= {}` 以避免可变默认值共享问题——brief 代码已如此写，正确
- `doc_id` 只依赖 `source_relpath` 字符串，与文件内容完全解耦，符合"清洗/重命名不改身份"设计意图
- `date_source` 默认值为 `"unknown"`（brief 规定的 Document 默认），`parse_file` 将覆盖为 `"unresolved"`——两者不同，设计正确（model 层的 default 是通用回退，parse 层显式传值）
