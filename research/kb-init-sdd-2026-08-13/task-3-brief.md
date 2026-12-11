### Task 3: Document 模型与稳定 doc_id

**Files:**
- Create: `src/kb_init/model.py`
- Test: `tests/test_model.py`

**Interfaces:**
- Consumes: 无
- Produces:
  - `kb_init.model.Document` — dataclass，字段：`doc_id: str`、`source_relpath: str`、`content_hash: str`、`title: str`、`body: str`、`frontmatter: dict`、`created: str | None`、`date_source: str`、`status: str = "kept"`、`drop_reason: str | None = None`、`out_relpath: str | None = None`
  - `kb_init.model.compute_doc_id(source_relpath: str) -> str` — 16 位 hex，仅依赖路径，跨 run 稳定
  - `kb_init.model.compute_content_hash(raw: bytes) -> str` — 16 位 hex，用于去重

- [ ] **Step 1: 写失败的测试**

```python
# tests/test_model.py
from kb_init.model import Document, compute_content_hash, compute_doc_id


def test_doc_id_is_stable_across_calls():
    assert compute_doc_id("a/b.md") == compute_doc_id("a/b.md")


def test_doc_id_differs_by_path():
    assert compute_doc_id("a/b.md") != compute_doc_id("a/c.md")


def test_doc_id_is_16_hex_chars():
    value = compute_doc_id("a/b.md")
    assert len(value) == 16
    assert all(c in "0123456789abcdef" for c in value)


def test_content_hash_ignores_path():
    assert compute_content_hash(b"same") == compute_content_hash(b"same")
    assert compute_content_hash(b"a") != compute_content_hash(b"b")


def test_document_defaults_to_kept():
    doc = Document(
        doc_id="0" * 16,
        source_relpath="a.md",
        content_hash="1" * 16,
        title="A",
        body="body",
        frontmatter={},
        created=None,
        date_source="unknown",
    )
    assert doc.status == "kept"
    assert doc.drop_reason is None
    assert doc.out_relpath is None
```

- [ ] **Step 2: 运行测试确认失败**

Run: `uv run pytest tests/test_model.py -v`
Expected: FAIL —— `ModuleNotFoundError: No module named 'kb_init.model'`

- [ ] **Step 3: 写最小实现**

```python
# src/kb_init/model.py
"""中间表示（IR）的核心数据结构。

doc_id 在管线第一步分配且此后永不改变——清洗、拍平、重命名都只改状态，
不改身份。这是证据链接能跨阶段保持有效的前提。
"""
from __future__ import annotations

import hashlib
from dataclasses import dataclass, field


def compute_doc_id(source_relpath: str) -> str:
    """基于原始相对路径的稳定身份。同一份语料重跑必然得到同一个 id。"""
    return hashlib.sha256(source_relpath.encode("utf-8")).hexdigest()[:16]


def compute_content_hash(raw: bytes) -> str:
    """基于原始字节的内容指纹，用于去重。"""
    return hashlib.sha256(raw).hexdigest()[:16]


@dataclass
class Document:
    doc_id: str
    source_relpath: str
    content_hash: str
    title: str
    body: str
    frontmatter: dict = field(default_factory=dict)
    created: str | None = None
    date_source: str = "unknown"
    status: str = "kept"          # kept | dropped
    drop_reason: str | None = None
    out_relpath: str | None = None
```

- [ ] **Step 4: 运行测试确认通过**

Run: `uv run pytest tests/test_model.py -v`
Expected: PASS（5 passed）

- [ ] **Step 5: 提交**

```bash
git add src/kb_init/model.py tests/test_model.py
git commit -m "feat: Document IR 模型与稳定 doc_id"
```

---

