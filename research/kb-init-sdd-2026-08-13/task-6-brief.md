### Task 6: 清洗标记（标记不删除）

**Files:**
- Create: `src/kb_init/clean.py`
- Test: `tests/test_clean.py`

**Interfaces:**
- Consumes: `kb_init.model.Document`
- Produces:
  - `kb_init.clean.CleanConfig` — dataclass，字段 `min_body_chars: int = 200`
  - `kb_init.clean.mark(docs: list[Document], config: CleanConfig = CleanConfig()) -> list[Document]` — **原地改 status/drop_reason 并返回同一列表，长度永不变化**
  - `kb_init.clean.summarize(docs: list[Document]) -> dict[str, int]` — 返回 `{"total": n, "kept": n, "dropped_stub": n, "dropped_duplicate": n}`

**背景**：实测 Notion 导出 1925 篇里 1149 篇 <200 字节（60% 空壳）、Apple Notes 620 篇里 249 篇空壳（40%）。"扔掉了多少"本身就是产品最有说服力的数字，**所以绝不能真删——删了这个数字就没了**。

- [ ] **Step 1: 写失败的测试**

```python
# tests/test_clean.py
from kb_init.clean import CleanConfig, mark, summarize
from kb_init.model import Document


def _doc(doc_id: str, body: str, content_hash: str = None) -> Document:
    return Document(
        doc_id=doc_id,
        source_relpath=f"{doc_id}.md",
        content_hash=content_hash or doc_id.ljust(16, "0"),
        title="t",
        body=body,
        frontmatter={},
    )


def test_short_body_marked_as_stub():
    docs = mark([_doc("a", "太短")])
    assert docs[0].status == "dropped"
    assert docs[0].drop_reason == "stub"


def test_long_body_is_kept():
    docs = mark([_doc("a", "x" * 500)])
    assert docs[0].status == "kept"
    assert docs[0].drop_reason is None


def test_duplicate_marked_with_first_doc_id():
    docs = mark([
        _doc("aaa", "x" * 500, content_hash="H" * 16),
        _doc("bbb", "x" * 500, content_hash="H" * 16),
    ])
    assert docs[0].status == "kept"
    assert docs[1].status == "dropped"
    assert docs[1].drop_reason == "duplicate:aaa"


def test_list_length_never_shrinks():
    """核心不变量：清洗是标记不是删除。"""
    inputs = [_doc(str(i), "短") for i in range(10)]
    assert len(mark(inputs)) == 10


def test_summarize_counts_by_reason():
    docs = mark([
        _doc("a", "x" * 500, content_hash="H" * 16),
        _doc("b", "x" * 500, content_hash="H" * 16),
        _doc("c", "短"),
    ])
    assert summarize(docs) == {
        "total": 3, "kept": 1, "dropped_stub": 1, "dropped_duplicate": 1,
    }


def test_threshold_is_configurable():
    docs = mark([_doc("a", "x" * 100)], CleanConfig(min_body_chars=50))
    assert docs[0].status == "kept"
```

- [ ] **Step 2: 运行测试确认失败**

Run: `uv run pytest tests/test_clean.py -v`
Expected: FAIL —— `ModuleNotFoundError: No module named 'kb_init.clean'`

- [ ] **Step 3: 写最小实现**

```python
# src/kb_init/clean.py
"""清洗判定。只标记，绝不删除记录。

"620 → 242" 这样的留存数字是产品最有说服力的证明；真删记录就再也算不出来了，
证据追踪也会断。
"""
from __future__ import annotations

from dataclasses import dataclass

from kb_init.model import Document


@dataclass(frozen=True)
class CleanConfig:
    min_body_chars: int = 200


def mark(docs: list[Document], config: CleanConfig = CleanConfig()) -> list[Document]:
    seen: dict[str, str] = {}
    for doc in docs:
        if len(doc.body.strip()) < config.min_body_chars:
            doc.status = "dropped"
            doc.drop_reason = "stub"
            continue
        first = seen.get(doc.content_hash)
        if first is not None:
            doc.status = "dropped"
            doc.drop_reason = f"duplicate:{first}"
            continue
        seen[doc.content_hash] = doc.doc_id
        doc.status = "kept"
        doc.drop_reason = None
    return docs


def summarize(docs: list[Document]) -> dict[str, int]:
    counts = {"total": len(docs), "kept": 0, "dropped_stub": 0, "dropped_duplicate": 0}
    for doc in docs:
        if doc.status == "kept":
            counts["kept"] += 1
        elif doc.drop_reason == "stub":
            counts["dropped_stub"] += 1
        elif doc.drop_reason and doc.drop_reason.startswith("duplicate:"):
            counts["dropped_duplicate"] += 1
    return counts
```

- [ ] **Step 4: 运行测试确认通过**

Run: `uv run pytest tests/test_clean.py -v`
Expected: PASS（6 passed）

- [ ] **Step 5: 提交**

```bash
git add src/kb_init/clean.py tests/test_clean.py
git commit -m "feat: 清洗标记，保留 dropped 记录与 reason"
```

---

