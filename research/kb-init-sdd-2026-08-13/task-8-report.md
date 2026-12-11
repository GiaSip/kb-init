# Task 8 Report — Manifest 与 corpus_hash

## 做了什么

创建 `src/kb_init/manifest.py` 与 `tests/test_manifest.py`。

导出三个公开接口：
- `SCHEMA_VERSION = 1`：版本守卫，让 `compile` 阶段能做 schema 校验
- `compute_corpus_hash(docs)` → 16 位 hex，基于 `sorted(doc_id:content_hash)` 做 SHA-256，与文档顺序无关
- `write_manifest(docs, out_dir, run_id, source)` → 原子写 `manifest.json`，`counts` 字段直接复用 `clean.summarize()`
- `read_manifest(out_dir)` → 返回反序列化的 dict

`manifest.json` 结构：`schema_version` / `tool_version` / `run_id` / `source` / `corpus_hash` / `counts` / `documents`（含全部文档，dropped 也进列表并记 `drop_reason`）。

## 测试命令与输出

```
uv run pytest tests/test_manifest.py -v
4 passed in 0.01s
```

## 发现的问题

无。4 条测试一次全绿。

## 自查发现

- `compute_corpus_hash` 只用 `doc_id` 与 `content_hash`，不含 `title` / `body`。这符合设计意图：`content_hash` 已经是内容指纹，`title` 变更不应影响 corpus 身份。
- dropped 文档 `out_relpath=None` 正确序列化为 JSON `null`，roundtrip 后 `entry["out_relpath"] is None` 测试通过。
- `write_manifest` 用 `tmp.replace(target)` 原子写入，与 Task 7 一致。
- `counts` 的 `dropped_stub` / `dropped_duplicate` 分类由 `clean.summarize()` 负责，manifest 不重复实现，符合单一职责。

---

## 修复轮 — commit 492011e

### 问题与修复

**corpus_hash 核心判据未被测（Important）**

原 `test_manifest_roundtrip` 只检查结构字段（`schema_version` / `run_id` / `source` / `counts` / `len(documents)`），未断言 `corpus_hash` 值正确，也未断言 `tool_version` 存在。若 `write_manifest` 里的 hash 计算有 bug（如只包含 kept 文档），测试照样通过，但 compile 阶段的 fail-closed 判据会静默失效。

修复：在 `test_manifest_roundtrip` 末尾追加两行：
```python
assert data["corpus_hash"] == compute_corpus_hash(docs)
assert data["tool_version"]  # 存在且非空
```

`manifest.py` 本身无需改动——`write_manifest` 的实现本来就正确（含全部文档的 corpus_hash），只是测试没有覆盖到。

### 测试命令与输出

```
uv run pytest tests/test_manifest.py -v
4 passed in 0.01s
```

### 自查发现

- `compute_corpus_hash(docs)` 在 `test_manifest_roundtrip` 里接收的 `docs` 列表含一个 kept + 一个 dropped，确认 corpus_hash 覆盖全部文档（不只是 kept）与实现一致，断言有效。
- `data["tool_version"]` 用 truthy 检查（非空字符串）而非 `is not None`，更简洁且等价。
