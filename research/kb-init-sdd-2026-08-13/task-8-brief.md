### Task 8: Manifest 与 corpus_hash

**Files:**
- Create: `src/kb_init/manifest.py`
- Test: `tests/test_manifest.py`

**Interfaces:**
- Consumes: `kb_init.model.Document`、`kb_init.clean.summarize`
- Produces:
  - `kb_init.manifest.SCHEMA_VERSION: int = 1`
  - `kb_init.manifest.compute_corpus_hash(docs: list[Document]) -> str` — 16 位 hex，仅依赖 doc_id 与 content_hash 的集合，与顺序无关
  - `kb_init.manifest.write_manifest(docs: list[Document], out_dir: Path, run_id: str, source: str) -> Path`
  - `kb_init.manifest.read_manifest(out_dir: Path) -> dict`

**背景**：R11（版本与证据链漂移）的落地点。后续 `compile` 会拿 manifest 里的 `corpus_hash` + `run_id` 做跨 run 编译的 fail-closed 判据。

- [ ] **Step 1: 写失败的测试**

```python
# tests/test_manifest.py
from kb_init.manifest import (
    SCHEMA_VERSION, compute_corpus_hash, read_manifest, write_manifest,
)
from kb_init.model import Document


def _doc(doc_id: str, status: str = "kept") -> Document:
    return Document(
        doc_id=doc_id.ljust(16, "0"),
        source_relpath=f"{doc_id}.md",
        content_hash=doc_id.ljust(16, "f"),
        title="t",
        body="x" * 300,
        frontmatter={},
        status=status,
        out_relpath=f"knowledge/{doc_id}.md" if status == "kept" else None,
    )


def test_corpus_hash_is_order_independent():
    a, b = _doc("a"), _doc("b")
    assert compute_corpus_hash([a, b]) == compute_corpus_hash([b, a])


def test_corpus_hash_changes_with_content():
    a = _doc("a")
    modified = _doc("a")
    modified.content_hash = "9" * 16
    assert compute_corpus_hash([a]) != compute_corpus_hash([modified])


def test_manifest_roundtrip(tmp_path):
    docs = [_doc("a"), _doc("b", status="dropped")]
    docs[1].drop_reason = "stub"
    write_manifest(docs, tmp_path, run_id="run-1", source="/x/export")
    data = read_manifest(tmp_path)
    assert data["schema_version"] == SCHEMA_VERSION
    assert data["run_id"] == "run-1"
    assert data["source"] == "/x/export"
    assert data["counts"]["total"] == 2
    assert data["counts"]["kept"] == 1
    assert len(data["documents"]) == 2


def test_dropped_documents_are_recorded_with_reason(tmp_path):
    dropped = _doc("b", status="dropped")
    dropped.drop_reason = "stub"
    write_manifest([dropped], tmp_path, run_id="r", source="s")
    entry = read_manifest(tmp_path)["documents"][0]
    assert entry["status"] == "dropped"
    assert entry["drop_reason"] == "stub"
    assert entry["out_relpath"] is None
```

- [ ] **Step 2: 运行测试确认失败**

Run: `uv run pytest tests/test_manifest.py -v`
Expected: FAIL —— `ModuleNotFoundError: No module named 'kb_init.manifest'`

- [ ] **Step 3: 写最小实现**

```python
# src/kb_init/manifest.py
"""可复现性台账。

记录 run_id / corpus_hash / schema_version 与每篇文档的完整状态，
让后续阶段能判断"这份 checklist 属不属于这次 run"，避免跨 run 编译。
"""
from __future__ import annotations

import hashlib
import json
from pathlib import Path

from kb_init import __version__
from kb_init.clean import summarize
from kb_init.model import Document

SCHEMA_VERSION = 1
MANIFEST_NAME = "manifest.json"


def compute_corpus_hash(docs: list[Document]) -> str:
    parts = sorted(f"{d.doc_id}:{d.content_hash}" for d in docs)
    joined = "\n".join(parts).encode("utf-8")
    return hashlib.sha256(joined).hexdigest()[:16]


def write_manifest(
    docs: list[Document], out_dir: Path, run_id: str, source: str
) -> Path:
    out_dir = Path(out_dir)
    out_dir.mkdir(parents=True, exist_ok=True)
    payload = {
        "schema_version": SCHEMA_VERSION,
        "tool_version": __version__,
        "run_id": run_id,
        "source": source,
        "corpus_hash": compute_corpus_hash(docs),
        "counts": summarize(docs),
        "documents": [
            {
                "doc_id": d.doc_id,
                "source_relpath": d.source_relpath,
                "content_hash": d.content_hash,
                "title": d.title,
                "created": d.created,
                "date_source": d.date_source,
                "status": d.status,
                "drop_reason": d.drop_reason,
                "out_relpath": d.out_relpath,
            }
            for d in docs
        ],
    }
    target = out_dir / MANIFEST_NAME
    tmp = target.with_suffix(".json.tmp")
    tmp.write_text(json.dumps(payload, ensure_ascii=False, indent=2), encoding="utf-8")
    tmp.replace(target)
    return target


def read_manifest(out_dir: Path) -> dict:
    return json.loads((Path(out_dir) / MANIFEST_NAME).read_text(encoding="utf-8"))
```

- [ ] **Step 4: 运行测试确认通过**

Run: `uv run pytest tests/test_manifest.py -v`
Expected: PASS（4 passed）

- [ ] **Step 5: 提交**

```bash
git add src/kb_init/manifest.py tests/test_manifest.py
git commit -m "feat: manifest 与 corpus_hash，为跨 run 校验打底"
```

---

