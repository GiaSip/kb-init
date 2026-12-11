### Task 7: 落盘与路径冻结

**Files:**
- Create: `src/kb_init/emit.py`
- Test: `tests/test_emit.py`

**Interfaces:**
- Consumes: `kb_init.model.Document`
- Produces: `kb_init.emit.emit(docs: list[Document], out_dir: Path, wikilinks: bool = False) -> list[Document]` — 只写 `status == "kept"` 的文档到 `out_dir/knowledge/`，**为每篇设置 `out_relpath` 并返回**；`out_dir` 已存在且非空时抛 `FileExistsError`

**背景**：这是设计中被 Codex 抓到的顺序 bug 的修复点——**输出路径必须在生成任何证据引用之前冻结**。原设计把落盘放在渲染之后，导致报告里的证据链接指向尚未命名的文件。

- [ ] **Step 1: 写失败的测试**

```python
# tests/test_emit.py
import pytest

from kb_init.emit import emit
from kb_init.model import Document


def _doc(doc_id: str, title: str, status: str = "kept") -> Document:
    return Document(
        doc_id=doc_id.ljust(16, "0"),
        source_relpath=f"deep/nested/{doc_id}.md",
        content_hash="c" * 16,
        title=title,
        body="正文" * 200,
        frontmatter={},
        created="2024-01-01",
        date_source="frontmatter",
        status=status,
    )


def test_only_kept_docs_are_written(tmp_path):
    docs = emit([_doc("a", "保留"), _doc("b", "丢弃", status="dropped")], tmp_path)
    written = list((tmp_path / "knowledge").glob("*.md"))
    assert len(written) == 1
    assert docs[0].out_relpath is not None
    assert docs[1].out_relpath is None


def test_out_relpath_is_frozen_and_file_exists(tmp_path):
    docs = emit([_doc("a", "标题")], tmp_path)
    target = tmp_path / docs[0].out_relpath
    assert target.exists()
    assert docs[0].out_relpath.startswith("knowledge/")


def test_paths_are_flattened_not_nested(tmp_path):
    """Notion 导出深达 11-15 层，必须拍平。"""
    docs = emit([_doc("a", "标题")], tmp_path)
    assert docs[0].out_relpath.count("/") == 1


def test_title_collision_gets_unique_path(tmp_path):
    docs = emit([_doc("a", "同名"), _doc("b", "同名")], tmp_path)
    assert docs[0].out_relpath != docs[1].out_relpath


def test_refuses_to_overwrite_existing_output(tmp_path):
    (tmp_path / "knowledge").mkdir(parents=True)
    (tmp_path / "knowledge" / "x.md").write_text("已有内容")
    with pytest.raises(FileExistsError):
        emit([_doc("a", "标题")], tmp_path)


def test_default_uses_standard_markdown_links(tmp_path):
    doc = _doc("a", "标题")
    doc.body = "见 [[另一篇]] 的说明"
    emit([doc], tmp_path)
    written = (tmp_path / doc.out_relpath).read_text(encoding="utf-8")
    assert "[[另一篇]]" not in written
    assert "[另一篇](另一篇.md)" in written


def test_wikilinks_flag_preserves_dialect(tmp_path):
    doc = _doc("a", "标题")
    doc.body = "见 [[另一篇]] 的说明"
    emit([doc], tmp_path, wikilinks=True)
    written = (tmp_path / doc.out_relpath).read_text(encoding="utf-8")
    assert "[[另一篇]]" in written


def test_frontmatter_carries_doc_id(tmp_path):
    docs = emit([_doc("a", "标题")], tmp_path)
    written = (tmp_path / docs[0].out_relpath).read_text(encoding="utf-8")
    assert docs[0].doc_id in written
```

- [ ] **Step 2: 运行测试确认失败**

Run: `uv run pytest tests/test_emit.py -v`
Expected: FAIL —— `ModuleNotFoundError: No module named 'kb_init.emit'`

- [ ] **Step 3: 写最小实现**

```python
# src/kb_init/emit.py
"""唯一写产物的模块。

路径在此冻结：out_relpath 一旦设定，后续所有证据引用都指向它。
默认输出标准相对路径链接——[[wikilink]] 是 Obsidian/Roam 方言，
默认使用它等于隐性绑定 Obsidian，在 VS Code 里全是死链。
"""
from __future__ import annotations

import re
from pathlib import Path

from kb_init.model import Document

_UNSAFE = re.compile(r"[^\w一-鿿\- ]+")
_WIKILINK = re.compile(r"\[\[([^\]\|#]+?)(?:\|([^\]]+?))?\]\]")


def _slugify(title: str, fallback: str) -> str:
    cleaned = _UNSAFE.sub("", title).strip().replace(" ", "-")
    return cleaned[:60] if cleaned else fallback


def _convert_links(body: str) -> str:
    def repl(match: re.Match) -> str:
        target = match.group(1).strip()
        label = (match.group(2) or target).strip()
        return f"[{label}]({target}.md)"
    return _WIKILINK.sub(repl, body)


def emit(
    docs: list[Document], out_dir: Path, wikilinks: bool = False
) -> list[Document]:
    out_dir = Path(out_dir)
    knowledge = out_dir / "knowledge"
    if knowledge.exists() and any(knowledge.iterdir()):
        raise FileExistsError(
            f"输出目录已存在内容，拒绝覆盖：{knowledge}。请换一个 --out 目录。"
        )
    knowledge.mkdir(parents=True, exist_ok=True)

    used: set[str] = set()
    for doc in docs:
        if doc.status != "kept":
            continue
        slug = _slugify(doc.title, doc.doc_id)
        name = f"{slug}.md"
        if name in used:
            name = f"{slug}-{doc.doc_id[:6]}.md"
        used.add(name)

        body = doc.body if wikilinks else _convert_links(doc.body)
        header = [
            "---",
            f"doc_id: {doc.doc_id}",
            f"source: {doc.source_relpath}",
            f"created: {doc.created or 'unknown'}",
            f"date_source: {doc.date_source}",
            "---",
            "",
        ]
        target = knowledge / name
        tmp = target.with_suffix(".md.tmp")
        tmp.write_text("\n".join(header) + body.lstrip("\n"), encoding="utf-8")
        tmp.replace(target)          # 原子落盘
        doc.out_relpath = f"knowledge/{name}"
    return docs
```

- [ ] **Step 4: 运行测试确认通过**

Run: `uv run pytest tests/test_emit.py -v`
Expected: PASS（8 passed）

- [ ] **Step 5: 提交**

```bash
git add src/kb_init/emit.py tests/test_emit.py
git commit -m "feat: 落盘与路径冻结，默认标准 md 链接"
```

---

