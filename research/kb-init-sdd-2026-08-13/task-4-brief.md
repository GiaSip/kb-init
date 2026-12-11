### Task 4: Markdown 与 frontmatter 解析

**Files:**
- Create: `src/kb_init/parse.py`
- Test: `tests/test_parse.py`

**Interfaces:**
- Consumes: `kb_init.model.Document`、`compute_doc_id`、`compute_content_hash`
- Produces: `kb_init.parse.parse_file(path: Path, root: Path) -> Document` — 读盘并构造 Document，`created` 与 `date_source` 此时留空（`None` / `"unresolved"`），由 Task 5 填充

- [ ] **Step 1: 写失败的测试**

```python
# tests/test_parse.py
from pathlib import Path

from kb_init.parse import parse_file


def test_parses_frontmatter_and_body(tmp_path):
    f = tmp_path / "note.md"
    f.write_text("---\ntitle: 我的笔记\ntags: [a, b]\n---\n\n正文内容\n", encoding="utf-8")
    doc = parse_file(f, tmp_path)
    assert doc.frontmatter["title"] == "我的笔记"
    assert doc.frontmatter["tags"] == ["a", "b"]
    assert doc.body.strip() == "正文内容"


def test_title_falls_back_to_h1_then_filename(tmp_path):
    with_h1 = tmp_path / "x.md"
    with_h1.write_text("# 标题在正文\n\n内容", encoding="utf-8")
    assert parse_file(with_h1, tmp_path).title == "标题在正文"

    bare = tmp_path / "只有文件名.md"
    bare.write_text("没有标题", encoding="utf-8")
    assert parse_file(bare, tmp_path).title == "只有文件名"


def test_malformed_frontmatter_does_not_crash(tmp_path):
    f = tmp_path / "bad.md"
    f.write_text("---\n: : : not yaml : :\n---\n正文", encoding="utf-8")
    doc = parse_file(f, tmp_path)
    assert doc.frontmatter == {}
    assert "正文" in doc.body


def test_relpath_and_ids_are_set(tmp_path):
    sub = tmp_path / "a"
    sub.mkdir()
    f = sub / "b.md"
    f.write_text("hi", encoding="utf-8")
    doc = parse_file(f, tmp_path)
    assert doc.source_relpath == "a/b.md"
    assert len(doc.doc_id) == 16
    assert len(doc.content_hash) == 16
    assert doc.date_source == "unresolved"
```

- [ ] **Step 2: 运行测试确认失败**

Run: `uv run pytest tests/test_parse.py -v`
Expected: FAIL —— `ModuleNotFoundError: No module named 'kb_init.parse'`

- [ ] **Step 3: 写最小实现**

```python
# src/kb_init/parse.py
"""Markdown 文本 → Document 结构。只负责解析，不做任何判定或写盘。"""
from __future__ import annotations

import re
from pathlib import Path

import yaml

from kb_init.model import Document, compute_content_hash, compute_doc_id

_FRONTMATTER = re.compile(r"\A---\r?\n(.*?)\r?\n---\r?\n?", re.S)
_H1 = re.compile(r"^#\s+(.+?)\s*$", re.M)


def _split_frontmatter(text: str) -> tuple[dict, str]:
    match = _FRONTMATTER.match(text)
    if not match:
        return {}, text
    body = text[match.end():]
    try:
        data = yaml.safe_load(match.group(1))
    except yaml.YAMLError:
        return {}, body
    return (data if isinstance(data, dict) else {}), body


def _pick_title(frontmatter: dict, body: str, path: Path) -> str:
    fm_title = frontmatter.get("title")
    if isinstance(fm_title, str) and fm_title.strip():
        return fm_title.strip()
    h1 = _H1.search(body)
    if h1:
        return h1.group(1).strip()
    return path.stem


def parse_file(path: Path, root: Path) -> Document:
    path = Path(path)
    raw = path.read_bytes()
    text = raw.decode("utf-8", errors="replace")
    frontmatter, body = _split_frontmatter(text)
    relpath = path.relative_to(root).as_posix()
    return Document(
        doc_id=compute_doc_id(relpath),
        source_relpath=relpath,
        content_hash=compute_content_hash(raw),
        title=_pick_title(frontmatter, body, path),
        body=body,
        frontmatter=frontmatter,
        created=None,
        date_source="unresolved",
    )
```

- [ ] **Step 4: 运行测试确认通过**

Run: `uv run pytest tests/test_parse.py -v`
Expected: PASS（4 passed）

- [ ] **Step 5: 提交**

```bash
git add src/kb_init/parse.py tests/test_parse.py
git commit -m "feat: Markdown 与 frontmatter 解析"
```

---

