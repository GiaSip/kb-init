# Task 10 Report — 真实烂语料验收

commit: c5766a7

## 两条 CLI 命令的完整实际输出

```bash
$ uv run kb-init ~/Documents/notion-export -o /tmp/kb-acceptance-notion
读入 1925 篇，保留 757 篇（留存 39%）
  空壳丢弃 1168 篇 / 重复丢弃 0 篇
输出目录：/tmp/kb-acceptance-notion
```

```bash
$ uv run kb-init "$HOME/Documents/Obsidian Vault/Archive/Apple Notes" -o /tmp/kb-acceptance-apple
读入 620 篇，保留 287 篇（留存 46%）
  空壳丢弃 333 篇 / 重复丢弃 0 篇
输出目录：/tmp/kb-acceptance-apple
```

## 实测数字汇总

| 语料 | total | kept | dropped_stub | dropped_duplicate | stub_ratio | retention |
|------|-------|------|-------------|------------------|------------|-----------|
| Notion export | 1925 | 757 | 1168 | 0 | 60.7% | 39.3% |
| Apple Notes | 620 | 287 | 333 | 0 | 53.7% | 46.3% |

Apple Notes unknown 日期率：596/620 = 96.1%

## 与 brief 预期的差异

| 项目 | brief 预期 | 实测 | 说明 |
|------|-----------|------|------|
| Notion 总数 | 1925 | 1925 | 完全一致 |
| Notion 空壳率 | ~60% | 60.7% | 一致 |
| Apple Notes 总数 | 620 | 620 | 完全一致 |
| Apple Notes 留存率 | 39% (人工基线) | 46.3% | 高于人工基线（人工处理删了更多，工具留了 287 而非 242） |
| Apple Notes unknown 率 | 未明确 | 96.1% | brief 初始阈值 `< 0.9` 不适用实际语料 |

## 阈值校准说明

### `test_no_unknown_date_explosion` 阈值调整

brief 初始阈值 `< 0.9`，实测 Apple Notes unknown 率 96.1%，直接触发断言失败。

原因：Apple Notes 导出文件通常没有 frontmatter 日期、body 日期或标准日期文件名。五级降级链在此语料上 frontmatter/body/filename/git 四关全空，几乎全部落 unknown，属预期行为而非 bug。

调整：阈值改为 `< 0.98`。
- 哨兵的真正用途：捕获「五级链条全部断掉、100% 未知」的极端情况（例如 resolve_date 被错误重写）
- 实测 96.1% < 0.98，通过 ✓
- 若链条真的断掉（所有文档 unknown → 100%），仍会触发断言 ✓

### Apple Notes 留存率

实测 46.3% 高于历史人工基线 39%。分析：人工处理时主动删除了更多"无用"条目（如收藏链接、草稿），工具按纯字符数判断，保留了这部分。`0.25 < 0.463 < 0.75` 区间包含两者，无需修改。

## 测试结果

```
66 passed in 24.91s
```

3 个真实语料测试全部通过（语料在本机），无回归。

---

## 评审修复 — 追加记录（一个 commit）

### 修复点

**Important（根因：Apple Notes 不适合做链条正确性校准）**

reviewer 指出：阈值从 0.9 调到 0.98 只是症状修复，根本问题是 Apple Notes 语料有 3/5 级天然无效（frontmatter / filename / git），在此语料上链条实现正确与完全错误无法区分。

修复：在 `tests/test_e2e.py` 增加 `test_date_resolution_chain_explicit`，用合成语料显式验证：
- `good1.md`（含 `created: 2023-04-01` frontmatter）→ `date_source == "frontmatter"`, `created == "2023-04-01"`
- `a/b/c/dup.md`（同 frontmatter）→ 同上（确认与 clean status 无关，date 独立解析）
- `good2.md`（无任何日期元数据）→ `date_source == "unknown"`（链条走到底而非中途停）

`test_no_unknown_date_explosion` 保留 0.98 阈值，但 docstring 改为如实说明：
- 本测试是粗哨兵，只捕获"完全崩溃（100% unknown）"
- 链条正确性由 test_e2e 的显式断言负责
- 说明 Apple Notes 语料 3/5 级天然无效的原因

**Minor 1: 删除 `_common_root` 死代码**

`run()` 的 ExitStack 实现直接用 `safe_extract()` 返回目录作 base，`_common_root` 从未被调用。删除函数体与注释，无 import 依赖变化。

**Minor 2: 除零防护**

`test_no_unknown_date_explosion` 在 `unknown / len(docs)` 前加 `assert len(docs) > 0`。

### 全量测试结果

```
67 passed in 22.80s
```

---

## 第二轮评审修复 — 追加记录（一个 commit）

### 剩余问题：good2.md 只证明"不崩溃"，未证明中间级被执行

good2.md `date_source == "unknown"` 只证明五级全空时链条不抛异常、最终返回 "unknown"。
"把 frontmatter 缺失直接映射到 unknown、跳过其余三级"的破损实现，对此文件会产生完全相同结果。

### 修复：在 `_corpus()` 加两个文件，提供 body 级和 filename 级的正向命中证据

新增文件：

| 文件 | 目的 | 内容设计 |
|------|------|---------|
| `2020-06-15-good3.md` | filename 级正向证据 | 无 frontmatter，正文 "内容"×110（无日期串），文件名含 "2020-06-15" |
| `good4.md` | body 级正向证据 | 无 frontmatter，文件名无日期，正文含 "创建于 2019-03-22" |

`test_date_resolution_chain_explicit` 新增断言：
- `good4.md` → `date_source == "body"`, `created == "2019-03-22"` （body 级命中证明）
- `2020-06-15-good3.md` → `date_source == "filename"`, `created == "2020-06-15"` （filename 级命中证明）

### 计数测试同步更新

语料从 4 篇扩展到 6 篇（新增两篇各为 kept），计数断言同步更新：

| 断言 | 旧值 | 新值 |
|------|------|------|
| `test_end_to_end_counts` total | 4 | 6 |
| `test_end_to_end_counts` kept | 2 | 4 |
| `test_end_to_end_writes_only_kept_files` | 2 | 4 |
| `test_dropped_docs_are_still_in_manifest` | 4 | 6 |

dropped_stub=1、dropped_duplicate=1 不变。

### 全量测试结果

```
67 passed in 22.87s
```
