# Task 7 Report — 落盘与路径冻结

## 做了什么

创建 `src/kb_init/emit.py` 与 `tests/test_emit.py`。

`emit()` 的核心行为：
- 只写 `status == "kept"` 的文档到 `out_dir/knowledge/`
- 落盘前用 `tmp.replace(target)` 原子写入，路径在此处冻结（`doc.out_relpath` 写入后不可变）
- `knowledge/` 目录存在且非空时抛 `FileExistsError`（拒绝覆盖）
- 路径拍平：无论源文件多深，输出都是 `knowledge/<slug>.md`（count("/") == 1）
- 同名冲突：第二篇追加 `doc_id[:6]` 后缀避免覆盖
- 默认把 `[[wikilink]]` 转为 `[label](target.md)`；`wikilinks=True` 保留原方言
- 文件头注入 YAML frontmatter，含 `doc_id`、`source`、`created`、`date_source`

## 测试命令与输出

```
uv run pytest tests/test_emit.py -v
8 passed in 0.01s
```

## 发现的问题

无。8 条测试一次全绿，没有调试轮。

## 自查发现

- `_slugify` 的正则 `[^\w一-鿿\- ]+` 在 Python 3 下 `\w` 包含 Unicode 字母数字，对英文/数字/下划线均保留；中文通过 `一-鿿` 区间覆盖 CJK 基本多文种平面。边角情况：纯符号标题会 fallback 到 `doc_id`，符合预期。
- `wikilinks=False` 时对 body 做全文正则替换，不修改 frontmatter，符合设计。
- 原子落盘用 `Path.replace()`（POSIX rename，非 Windows 原子），可接受（目标平台 macOS）。

---

## 修复轮 — commit ceb87a8

### 三条问题与修复

**1. 锚点式 wikilink 无法转换（规格 ❌）**

根因：`_WIKILINK` 正则 group 1 的排除字符集含 `#`，导致 `[[目标#小节]]` 整体不匹配、原样输出。
修复：把 `[^\]\|#]+?` 改为 `[^\]\|]+?`（允许 `#` 进入 target group）；`_convert_links` 的 `repl` 函数检测 `#` 并拆成 `target_file` + `anchor`：
- `[[目标#小节]]` → `[目标#小节](目标.md#小节)`
- `[[目标#小节|显示]]` → `[显示](目标.md#小节)`
新增测试：`test_anchor_wikilink_converts_to_standard_markdown`、`test_alias_plus_anchor_wikilink_converts_correctly`。

**2. 三篇以上同名文档静默覆盖（Important 1）**

根因：去重逻辑只有一层 `if name in used`，第三篇同名时算出的 `slug-docid[:6].md` 已在 `used` 中，仍继续写入，覆盖第二篇磁盘文件但不更新其 `out_relpath`。
修复：改为 `while name in used` 的计数器循环（`slug-1.md`、`slug-2.md`…），保证 O(n) 内找到未用名。
新增测试：`test_three_same_title_docs_get_unique_paths_and_content`（三篇、断言路径集合大小为 3、各文件含自己的 doc_id）。

**3. `_convert_links` 破坏代码块内字面量（Important 2）**

根因：`_WIKILINK.sub(repl, body)` 全文替换，不区分代码块内外。
修复：添加 `_CODE_FENCE = re.compile(r"(```[\s\S]*?```|`[^`\n]+`)")`，用 `_CODE_FENCE.split(body)` 将 body 分段；奇数索引为代码块（原样保留），偶数索引为普通文本（调用 `_WIKILINK.sub`）。
新增测试：`test_wikilinks_in_fenced_code_block_are_not_converted`、`test_wikilinks_in_inline_code_are_not_converted`。

### 测试命令与输出

```
uv run pytest tests/test_emit.py -v
13 passed in 0.02s
```

### 自查发现

- `_CODE_FENCE` 的围栏分支用 `[\s\S]*?`（非贪婪），正确匹配多行代码块且止于最近的关闭围栏。
- 若文档只有一个 ` ``` ` 开围栏无收尾，regex 不会匹配，body 全段当普通文本处理——属于容错降级，不引入新错误。
- 别名+锚点组合 `[[目标#小节|显示]]` 的 `repl` 逻辑：`target_full = "目标#小节"`，`label = "显示"`（来自 group 2）；split 结果 `target_file = "目标"`, `anchor = "小节"` → 输出 `[显示](目标.md#小节)`，符合标准 Markdown。

---

## 修复轮 2 — commit b9a92f6

### 问题与修复

**`[[#小节]]` 同文件锚点回归（F1 修复引入）**

根因：F1 将 `#` 纳入 group 1 的允许字符后，`[[#小节]]` 可以匹配，但 `repl` 对 `target_full = "#小节"` 做 `split("#", 1)` 得到 `target_file = ""`、`anchor = "小节"`，输出 `[#小节](.md#小节)`——产生字面文件名为 `.md` 的无效 URL，比修复前（原样保留）更坏。

修复：在 `target_file, anchor = target_full.split("#", 1)` 之后加空字符串守卫：
```python
if target_file:
    return f"[{label}]({target_file}.md#{anchor})"
return f"[{label}](#{anchor})"  # [[#小节]] 同文件锚点
```

`[[#小节]]` → `[#小节](#小节)`；`[[#小节|显示]]` → `[显示](#小节)`。这是标准 Markdown 的同文件锚点写法，在所有渲染器中合法。

新增测试：`test_same_file_anchor_wikilink_converts_correctly`（含 `.md#` 反向断言）、`test_same_file_anchor_with_alias_converts_correctly`。

### 测试命令与输出

```
uv run pytest tests/test_emit.py -v
15 passed in 0.02s
```

### 自查发现

无新引入风险。三种锚点形态现已全覆盖：`[[目标#小节]]`、`[[目标#小节|显示]]`、`[[#小节]]`、`[[#小节|显示]]`。`wikilinks=True` 路径不调用 `_convert_links`，不受影响。
