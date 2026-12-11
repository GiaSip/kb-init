### Task 5: 新鲜度降级链（mtime 不可信）

**Files:**
- Create: `src/kb_init/dates.py`
- Test: `tests/test_dates.py`

**Interfaces:**
- Consumes: `kb_init.model.Document`
- Produces: `kb_init.dates.resolve_date(doc: Document, path: Path) -> tuple[str | None, str]` — 返回 `(ISO 日期或 None, 来源标签)`，来源标签取值：`frontmatter` / `body` / `filename` / `git` / `unknown`

**背景**：实测证明 `mtime` 完全不可信——已维护 vault 的"陈旧率 >180 天"算出 0%，原因是 Obsidian sync / git / 批量操作会刷新 mtime。**本模块任何分支都不得读取 `st_mtime`。**

- [ ] **Step 1: 写失败的测试**

```python
# tests/test_dates.py
import subprocess
from pathlib import Path

from kb_init.dates import resolve_date
from kb_init.model import Document


def _doc(**kwargs) -> Document:
    base = dict(
        doc_id="0" * 16,
        source_relpath="a.md",
        content_hash="1" * 16,
        title="A",
        body="",
        frontmatter={},
    )
    base.update(kwargs)
    return Document(**base)


def test_level1_frontmatter_created_wins(tmp_path):
    f = tmp_path / "a.md"
    f.write_text("x")
    doc = _doc(frontmatter={"created": "2023-05-01", "date": "2024-01-01"},
               body="写于 2022-03-03")
    assert resolve_date(doc, f) == ("2023-05-01", "frontmatter")


def test_level1_accepts_date_key_too(tmp_path):
    f = tmp_path / "a.md"
    f.write_text("x")
    doc = _doc(frontmatter={"date": "2024-01-02"})
    assert resolve_date(doc, f) == ("2024-01-02", "frontmatter")


def test_level2_body_date(tmp_path):
    f = tmp_path / "a.md"
    f.write_text("x")
    doc = _doc(body="随手记于 2022/03/03 的想法")
    assert resolve_date(doc, f) == ("2022-03-03", "body")


def test_level3_filename_date(tmp_path):
    f = tmp_path / "2021-07-09-会议.md"
    f.write_text("x")
    doc = _doc(source_relpath="2021-07-09-会议.md", body="无日期")
    assert resolve_date(doc, f) == ("2021-07-09", "filename")


def test_level4_git_first_commit(tmp_path):
    subprocess.run(["git", "init", "-q"], cwd=tmp_path, check=True)
    subprocess.run(["git", "config", "user.email", "t@t"], cwd=tmp_path, check=True)
    subprocess.run(["git", "config", "user.name", "t"], cwd=tmp_path, check=True)
    f = tmp_path / "a.md"
    f.write_text("x")
    subprocess.run(["git", "add", "a.md"], cwd=tmp_path, check=True)
    subprocess.run(
        ["git", "commit", "-q", "-m", "x", "--date", "2020-02-02T00:00:00"],
        cwd=tmp_path, check=True,
        env={"GIT_COMMITTER_DATE": "2020-02-02T00:00:00", "PATH": "/usr/bin:/bin"},
    )
    doc = _doc(body="无日期")
    assert resolve_date(doc, f) == ("2020-02-02", "git")


def test_level5_unknown_when_nothing_available(tmp_path):
    f = tmp_path / "a.md"
    f.write_text("x")
    doc = _doc(body="完全没有日期")
    assert resolve_date(doc, f) == (None, "unknown")


def test_never_reads_mtime(tmp_path, monkeypatch):
    """守卫测试：任何分支都不得读取 mtime。

    把 st_mtime 变成会爆炸的属性——只要实现里有任何一处回退到 mtime，
    这个测试就会红。仅断言"返回 unknown"是不够的：那种写法在实现
    偷偷用了 mtime 时依然会通过。
    """
    import os

    f = tmp_path / "a.md"
    f.write_text("x")

    real_stat = os.stat_result

    class ExplodingStat:
        def __init__(self, wrapped):
            self._wrapped = wrapped

        def __getattr__(self, name):
            if name in ("st_mtime", "st_mtime_ns", "st_ctime", "st_ctime_ns"):
                raise AssertionError(f"实现读取了不可信的 {name}")
            return getattr(self._wrapped, name)

    original = Path.stat

    def guarded(self, *args, **kwargs):
        return ExplodingStat(original(self, *args, **kwargs))

    monkeypatch.setattr(Path, "stat", guarded)

    doc = _doc(body="没有日期")
    result, source = resolve_date(doc, f)
    assert result is None and source == "unknown"
```

- [ ] **Step 2: 运行测试确认失败**

Run: `uv run pytest tests/test_dates.py -v`
Expected: FAIL —— `ModuleNotFoundError: No module named 'kb_init.dates'`

- [ ] **Step 3: 写最小实现**

```python
# src/kb_init/dates.py
"""新鲜度降级链。

⚠️ 绝不使用 st_mtime。实测：已维护 vault 的"陈旧率 >180 天"算出 0%，
因为 Obsidian sync / git / 批量操作都会刷新 mtime。所有人第一反应会用的
新鲜度代理是坏的——宁可返回 unknown 也不猜。
"""
from __future__ import annotations

import re
import subprocess
from pathlib import Path

from kb_init.model import Document

_DATE_PATTERN = re.compile(r"(\d{4})[-/年](\d{1,2})[-/月](\d{1,2})")


def _normalize(y: str, m: str, d: str) -> str | None:
    try:
        year, month, day = int(y), int(m), int(d)
    except ValueError:
        return None
    if not (1900 <= year <= 2100 and 1 <= month <= 12 and 1 <= day <= 31):
        return None
    return f"{year:04d}-{month:02d}-{day:02d}"


def _from_text(text: str) -> str | None:
    match = _DATE_PATTERN.search(text)
    if not match:
        return None
    return _normalize(*match.groups())


def _from_git(path: Path) -> str | None:
    try:
        result = subprocess.run(
            ["git", "log", "--follow", "--diff-filter=A",
             "--format=%ad", "--date=short", "--", path.name],
            cwd=path.parent, capture_output=True, text=True, timeout=10,
        )
    except (OSError, subprocess.SubprocessError):
        return None
    if result.returncode != 0:
        return None
    lines = [line.strip() for line in result.stdout.splitlines() if line.strip()]
    return lines[-1] if lines else None


def resolve_date(doc: Document, path: Path) -> tuple[str | None, str]:
    for key in ("created", "date"):
        value = doc.frontmatter.get(key)
        if value is not None:
            resolved = _from_text(str(value))
            if resolved:
                return resolved, "frontmatter"

    resolved = _from_text(doc.body)
    if resolved:
        return resolved, "body"

    resolved = _from_text(Path(doc.source_relpath).name)
    if resolved:
        return resolved, "filename"

    resolved = _from_git(Path(path))
    if resolved:
        return resolved, "git"

    return None, "unknown"
```

- [ ] **Step 4: 运行测试确认通过**

Run: `uv run pytest tests/test_dates.py -v`
Expected: PASS（7 passed）

- [ ] **Step 5: 提交**

```bash
git add src/kb_init/dates.py tests/test_dates.py
git commit -m "feat: 新鲜度降级链，禁用不可信的 mtime"
```

---

