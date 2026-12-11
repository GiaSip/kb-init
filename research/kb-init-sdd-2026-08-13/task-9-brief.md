### Task 9: 串联管线并接上 CLI

**Files:**
- Create: `src/kb_init/pipeline.py`
- Modify: `src/kb_init/cli.py`（替换 `main` 中 `return 0` 的占位分支）
- Test: `tests/test_e2e.py`

**Interfaces:**
- Consumes: 前八个任务的全部产出
- Produces: `kb_init.pipeline.run(source: Path, out_dir: Path, wikilinks: bool = False, run_id: str | None = None) -> dict` — 返回 manifest 的 `counts` 字典

- [ ] **Step 1: 写失败的测试**

```python
# tests/test_e2e.py
import json
from pathlib import Path

from kb_init.pipeline import run


def _corpus(root: Path) -> Path:
    root.mkdir(parents=True, exist_ok=True)
    (root / "good1.md").write_text(
        "---\ntitle: 好文章\ncreated: 2023-04-01\n---\n\n" + "内容" * 200,
        encoding="utf-8",
    )
    (root / "good2.md").write_text("# 另一篇\n\n" + "别的内容" * 200, encoding="utf-8")
    (root / "stub.md").write_text("短", encoding="utf-8")
    deep = root / "a" / "b" / "c"
    deep.mkdir(parents=True)
    (deep / "dup.md").write_text(
        "---\ntitle: 好文章\ncreated: 2023-04-01\n---\n\n" + "内容" * 200,
        encoding="utf-8",
    )
    return root


def test_end_to_end_counts(tmp_path):
    src = _corpus(tmp_path / "src")
    counts = run(src, tmp_path / "out", run_id="r1")
    assert counts["total"] == 4
    assert counts["kept"] == 2
    assert counts["dropped_stub"] == 1
    assert counts["dropped_duplicate"] == 1


def test_end_to_end_writes_only_kept_files(tmp_path):
    src = _corpus(tmp_path / "src")
    run(src, tmp_path / "out", run_id="r1")
    assert len(list((tmp_path / "out" / "knowledge").glob("*.md"))) == 2


def test_every_kept_doc_has_resolvable_out_path(tmp_path):
    """守卫测试：证据链接必须全部可解析——这是原设计顺序 bug 的回归测试。"""
    src = _corpus(tmp_path / "src")
    out = tmp_path / "out"
    run(src, out, run_id="r1")
    manifest = json.loads((out / "manifest.json").read_text(encoding="utf-8"))
    kept = [d for d in manifest["documents"] if d["status"] == "kept"]
    assert kept
    for entry in kept:
        assert entry["out_relpath"] is not None
        assert (out / entry["out_relpath"]).exists()


def test_dropped_docs_are_still_in_manifest(tmp_path):
    src = _corpus(tmp_path / "src")
    out = tmp_path / "out"
    run(src, out, run_id="r1")
    manifest = json.loads((out / "manifest.json").read_text(encoding="utf-8"))
    assert len(manifest["documents"]) == 4


def test_rerun_same_corpus_yields_same_corpus_hash(tmp_path):
    src = _corpus(tmp_path / "src")
    run(src, tmp_path / "out1", run_id="r1")
    run(src, tmp_path / "out2", run_id="r2")
    h1 = json.loads((tmp_path / "out1" / "manifest.json").read_text())["corpus_hash"]
    h2 = json.loads((tmp_path / "out2" / "manifest.json").read_text())["corpus_hash"]
    assert h1 == h2
```

- [ ] **Step 2: 运行测试确认失败**

Run: `uv run pytest tests/test_e2e.py -v`
Expected: FAIL —— `ModuleNotFoundError: No module named 'kb_init.pipeline'`

- [ ] **Step 3: 写最小实现**

```python
# src/kb_init/pipeline.py
"""把七个阶段串成一条管线。

顺序不可调换：落盘（冻结路径）必须发生在任何证据引用生成之前。
"""
from __future__ import annotations

import uuid
from pathlib import Path

from kb_init.clean import mark, summarize
from kb_init.dates import resolve_date
from kb_init.emit import emit
from kb_init.extract import walk_source
from kb_init.manifest import write_manifest
from kb_init.parse import parse_file


def run(
    source: Path,
    out_dir: Path,
    wikilinks: bool = False,
    run_id: str | None = None,
) -> dict:
    source = Path(source)
    out_dir = Path(out_dir)
    run_id = run_id or uuid.uuid4().hex[:12]

    files = walk_source(source)
    # source 是 zip 时，files 已被解压到临时目录，相对路径基准要从文件本身推
    base = source if source.is_dir() else _common_root(files)

    docs = []
    for path in files:
        doc = parse_file(path, base)
        doc.created, doc.date_source = resolve_date(doc, path)
        docs.append(doc)

    mark(docs)
    emit(docs, out_dir, wikilinks=wikilinks)
    write_manifest(docs, out_dir, run_id=run_id, source=str(source))
    return summarize(docs)


def _common_root(files: list[Path]) -> Path:
    if not files:
        return Path(".")
    parts = [f.parts for f in files]
    common = []
    for group in zip(*parts):
        if len(set(group)) == 1:
            common.append(group[0])
        else:
            break
    return Path(*common) if common else Path("/")
```

在 `src/kb_init/cli.py` 中，把 `main` 里的 `return 0` 替换为：

```python
    from kb_init.pipeline import run

    try:
        counts = run(args.source, args.out, wikilinks=args.wikilinks)
    except FileExistsError as exc:
        print(f"错误：{exc}", file=sys.stderr)
        return 1
    kept = counts["kept"]
    total = counts["total"]
    print(f"读入 {total} 篇，保留 {kept} 篇（留存 {kept / total:.0%}）" if total else "未找到 .md 文件")
    print(f"  空壳丢弃 {counts['dropped_stub']} 篇 / 重复丢弃 {counts['dropped_duplicate']} 篇")
    print(f"输出目录：{args.out}")
    return 0
```

同时在 `cli.py` 顶部保留已有 import，无需新增。

- [ ] **Step 4: 运行测试确认通过**

Run: `uv run pytest tests/ -v`
Expected: PASS（全部通过，41 passed）

- [ ] **Step 5: 提交**

```bash
git add src/kb_init/pipeline.py src/kb_init/cli.py tests/test_e2e.py
git commit -m "feat: 串联核心管线并接上 CLI"
```

---

