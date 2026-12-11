# Task 4 Report: Markdown 与 frontmatter 解析

## 做了什么

创建了两个文件：

- `src/kb_init/parse.py`：`parse_file(path, root) -> Document`，包含私有辅助函数 `_split_frontmatter`（正则匹配 + yaml.safe_load）和 `_pick_title`（frontmatter → H1 → 文件名三级降级）
- `tests/test_parse.py`：4 个测试，按 brief 逐字照抄

## 测试命令与输出

**Step 2（确认失败）：**
```
uv run pytest tests/test_parse.py -v
ERROR: ModuleNotFoundError: No module named 'kb_init.parse'
exit code 2 — 符合预期
```

**Step 4（确认通过）：**
```
uv run pytest tests/test_parse.py -v
4 passed in 0.42s
```

**全量回归（两个任务完成后）：**
```
uv run pytest -v
22 passed in 0.04s（含 Task 1/2 的旧测试，全量无回归）
```

## 发现的问题

无。4 个测试全部一次通过，无需调整实现。

## 自查发现

- `_FRONTMATTER` 正则用 `\A` 而非 `^` 确保只匹配文件开头，`re.S` 让 `.` 跨行匹配 YAML 内容——边界条件处理正确
- `malformed_frontmatter` 测试：畸形 YAML（`: : : not yaml : :`）由 `yaml.YAMLError` 捕获后返回 `{}` 且 body 保留 frontmatter 分隔符之后的正文——测试验证了 `"正文" in doc.body`，实现符合
- `created=None`、`date_source="unresolved"` 显式传入，不依赖 Document 的 dataclass 默认值，为 Task 5 降级链预留清晰接口
- `path.relative_to(root).as_posix()` 在 macOS 上产生 POSIX 格式路径（如 `a/b.md`），跨平台一致

---

## Review 修复（Important）

### 改了什么

**`src/kb_init/parse.py` 第 40 行**：`raw.decode("utf-8", errors="replace")` → `raw.decode("utf-8-sig", errors="replace")`

`utf-8-sig` 在解码时自动剥离 BOM（`\xef\xbb\xbf`）。原先带 BOM 的文件解码后开头是 `﻿---`，`\A---` 正则无法匹配，frontmatter 完全静默丢失。

### 覆盖测试

新增两个测试（**`tests/test_parse.py`**）：

- `test_utf8_bom_frontmatter_is_parsed`：用 `b"\xef\xbb\xbf" + "---\ntitle: BOM 笔记\n---\n\n正文\n".encode("utf-8")` 写入真实 BOM 字节，断言 `doc.frontmatter["title"] == "BOM 笔记"` 且 `doc.title == "BOM 笔记"`
- `test_frontmatter_title_wins_over_h1`：文件同时有 frontmatter `title` 和正文 `# H1 标题`，断言 `doc.title == "frontmatter 标题"`（覆盖 reviewer 指出的缺口：原测试只覆盖"无 frontmatter title 时 H1 生效"这一半）

### 实际命令与输出

```
uv run pytest tests/test_parse.py -v

tests/test_parse.py::test_parses_frontmatter_and_body PASSED             [ 16%]
tests/test_parse.py::test_title_falls_back_to_h1_then_filename PASSED    [ 33%]
tests/test_parse.py::test_malformed_frontmatter_does_not_crash PASSED    [ 50%]
tests/test_parse.py::test_utf8_bom_frontmatter_is_parsed PASSED          [ 66%]
tests/test_parse.py::test_frontmatter_title_wins_over_h1 PASSED          [ 83%]
tests/test_parse.py::test_relpath_and_ids_are_set PASSED                 [100%]

6 passed in 0.03s
```

### 一个小插曲

初版 BOM 测试写了 `b"\xef\xbb\xbf---\ntitle: BOM 笔记\n---\n\n正文\n"`，Python 3 bytes 字面量不允许非 ASCII 字符，pytest 收集时 SyntaxError。改为 `b"\xef\xbb\xbf" + "...".encode("utf-8")` 后通过。
