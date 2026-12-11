### Task 2: 安全解压与安全遍历（R13）

**Files:**
- Create: `src/kb_init/extract.py`
- Test: `tests/test_extract.py`

**Interfaces:**
- Consumes: 无
- Produces:
  - `kb_init.extract.ExtractLimits` — dataclass，字段 `max_files: int = 50_000`、`max_total_bytes: int = 2_000_000_000`、`max_file_bytes: int = 50_000_000`、`max_ratio: float = 100.0`
  - `kb_init.extract.UnsafeArchiveError(Exception)`
  - `kb_init.extract.safe_extract(archive: Path, dest: Path, limits: ExtractLimits = ExtractLimits()) -> Path`
  - `kb_init.extract.walk_source(source: Path, limits: ExtractLimits = ExtractLimits()) -> list[Path]` — 返回 `.md` 文件绝对路径列表，**不跟随 symlink**

- [ ] **Step 1: 写失败的测试**

```python
# tests/test_extract.py
import zipfile
from pathlib import Path

import pytest

from kb_init.extract import ExtractLimits, UnsafeArchiveError, safe_extract, walk_source


def _make_zip(path: Path, entries: dict[str, bytes]) -> Path:
    with zipfile.ZipFile(path, "w") as zf:
        for name, data in entries.items():
            zf.writestr(name, data)
    return path


def test_path_traversal_is_rejected(tmp_path):
    archive = _make_zip(tmp_path / "evil.zip", {"../../pwned.md": b"x"})
    with pytest.raises(UnsafeArchiveError, match="traversal"):
        safe_extract(archive, tmp_path / "out")


def test_absolute_path_entry_is_rejected(tmp_path):
    archive = _make_zip(tmp_path / "abs.zip", {"/etc/pwned.md": b"x"})
    with pytest.raises(UnsafeArchiveError, match="absolute"):
        safe_extract(archive, tmp_path / "out")


def test_too_many_files_is_rejected(tmp_path):
    entries = {f"n{i}.md": b"x" for i in range(20)}
    archive = _make_zip(tmp_path / "many.zip", entries)
    limits = ExtractLimits(max_files=10)
    with pytest.raises(UnsafeArchiveError, match="file count"):
        safe_extract(archive, tmp_path / "out", limits)


def test_zip_bomb_ratio_is_rejected(tmp_path):
    archive = _make_zip(tmp_path / "bomb.zip", {"big.md": b"0" * 5_000_000})
    limits = ExtractLimits(max_ratio=2.0)
    with pytest.raises(UnsafeArchiveError, match="compression ratio"):
        safe_extract(archive, tmp_path / "out", limits)


def test_normal_zip_extracts(tmp_path):
    archive = _make_zip(tmp_path / "ok.zip", {"a/b.md": b"hello"})
    root = safe_extract(archive, tmp_path / "out")
    assert (root / "a" / "b.md").read_bytes() == b"hello"


def test_walk_source_skips_symlinks(tmp_path):
    src = tmp_path / "src"
    (src / "sub").mkdir(parents=True)
    (src / "real.md").write_text("real")
    (src / "sub" / "nested.md").write_text("nested")
    (src / "link.md").symlink_to(src / "real.md")
    found = {p.name for p in walk_source(src)}
    assert found == {"real.md", "nested.md"}


def test_walk_source_accepts_zip(tmp_path):
    archive = _make_zip(tmp_path / "z.zip", {"a.md": b"hi"})
    found = walk_source(archive)
    assert [p.name for p in found] == ["a.md"]
```

- [ ] **Step 2: 运行测试确认失败**

Run: `uv run pytest tests/test_extract.py -v`
Expected: FAIL —— `ModuleNotFoundError: No module named 'kb_init.extract'`

- [ ] **Step 3: 写最小实现**

```python
# src/kb_init/extract.py
"""把不可信输入（zip / 文件夹）安全地变成本地 .md 文件列表。

所有外部输入一律视为敌意输入：path traversal / zip bomb / symlink 循环 /
超大文件都必须在这一层挡掉，后续模块可以假定拿到的路径是安全的。
"""
from __future__ import annotations

import tempfile
import zipfile
from dataclasses import dataclass
from pathlib import Path


class UnsafeArchiveError(Exception):
    """归档包含不安全条目，或超出资源上限。"""


@dataclass(frozen=True)
class ExtractLimits:
    max_files: int = 50_000
    max_total_bytes: int = 2_000_000_000
    max_file_bytes: int = 50_000_000
    max_ratio: float = 100.0


def _check_entry_name(name: str) -> None:
    if name.startswith("/") or (len(name) > 1 and name[1] == ":"):
        raise UnsafeArchiveError(f"absolute path entry rejected: {name!r}")
    parts = Path(name).parts
    if ".." in parts:
        raise UnsafeArchiveError(f"path traversal entry rejected: {name!r}")


def safe_extract(
    archive: Path, dest: Path, limits: ExtractLimits = ExtractLimits()
) -> Path:
    """把 zip 安全解压到 dest，返回解压根目录。"""
    archive = Path(archive)
    dest = Path(dest)
    with zipfile.ZipFile(archive) as zf:
        infos = zf.infolist()
        if len(infos) > limits.max_files:
            raise UnsafeArchiveError(
                f"file count {len(infos)} exceeds limit {limits.max_files}"
            )
        total_uncompressed = 0
        total_compressed = 0
        for info in infos:
            _check_entry_name(info.filename)
            if info.file_size > limits.max_file_bytes:
                raise UnsafeArchiveError(
                    f"entry too large: {info.filename!r} ({info.file_size} bytes)"
                )
            total_uncompressed += info.file_size
            total_compressed += info.compress_size
        if total_uncompressed > limits.max_total_bytes:
            raise UnsafeArchiveError(
                f"total size {total_uncompressed} exceeds limit {limits.max_total_bytes}"
            )
        if total_compressed > 0:
            ratio = total_uncompressed / total_compressed
            if ratio > limits.max_ratio:
                raise UnsafeArchiveError(
                    f"compression ratio {ratio:.1f} exceeds limit {limits.max_ratio}"
                )
        dest.mkdir(parents=True, exist_ok=True)
        for info in infos:
            if info.is_dir():
                continue
            target = dest / info.filename
            resolved = target.resolve()
            if not str(resolved).startswith(str(dest.resolve())):
                raise UnsafeArchiveError(
                    f"path traversal after resolve: {info.filename!r}"
                )
            resolved.parent.mkdir(parents=True, exist_ok=True)
            with zf.open(info) as src, open(resolved, "wb") as out:
                out.write(src.read())
    return dest


def walk_source(
    source: Path, limits: ExtractLimits = ExtractLimits()
) -> list[Path]:
    """返回 source 下所有 .md 文件；source 是 zip 时先安全解压。

    绝不跟随 symlink——symlink 循环会让遍历永不终止。
    """
    source = Path(source)
    if source.is_file() and source.suffix.lower() == ".zip":
        tmp = Path(tempfile.mkdtemp(prefix="kb-init-"))
        source = safe_extract(source, tmp, limits)

    found: list[Path] = []
    stack = [source]
    while stack:
        current = stack.pop()
        for entry in sorted(current.iterdir()):
            if entry.is_symlink():
                continue
            if entry.is_dir():
                stack.append(entry)
            elif entry.suffix.lower() == ".md":
                if entry.stat().st_size > limits.max_file_bytes:
                    continue
                found.append(entry)
                if len(found) > limits.max_files:
                    raise UnsafeArchiveError(
                        f"file count exceeds limit {limits.max_files}"
                    )
    return sorted(found)
```

- [ ] **Step 4: 运行测试确认通过**

Run: `uv run pytest tests/test_extract.py -v`
Expected: PASS（7 passed）

- [ ] **Step 5: 提交**

```bash
git add src/kb_init/extract.py tests/test_extract.py
git commit -m "feat: 安全解压与安全遍历，挡 traversal/bomb/symlink"
```

---

