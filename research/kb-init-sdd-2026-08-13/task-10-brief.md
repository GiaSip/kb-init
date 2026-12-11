### Task 10: 在真实烂语料上验收

**Files:**
- Create: `tests/test_real_corpus.py`
- Modify: `README.md`（新建）

**Interfaces:**
- Consumes: `kb_init.pipeline.run`
- Produces: 无新接口。本任务的产出是**验收证据**。

**背景**：判据阈值必须在**烂语料**上校准。我们自己的 Wiki 是优等生样本（残桩率 0%），校准不出真实阈值。主校准集是 `~/Documents/notion-export/`（1925 篇 / 60% 空壳），副校准集是 `~/Documents/Obsidian Vault/Archive/Apple Notes`（620 篇 / 40% 空壳）。

- [ ] **Step 1: 写失败的测试**

```python
# tests/test_real_corpus.py
"""在真实语料上的验收测试。语料不在时自动跳过，不阻塞 CI。"""
import os
from pathlib import Path

import pytest

from kb_init.pipeline import run

NOTION = Path(os.path.expanduser("~/Documents/notion-export"))
APPLE = Path(os.path.expanduser("~/Documents/Obsidian Vault/Archive/Apple Notes"))


@pytest.mark.skipif(not NOTION.exists(), reason="Notion 语料不在本机")
def test_notion_export_drops_majority_as_stubs(tmp_path):
    counts = run(NOTION, tmp_path / "out", run_id="acceptance-notion")
    assert counts["total"] > 1500
    stub_ratio = counts["dropped_stub"] / counts["total"]
    assert stub_ratio > 0.45, f"空壳率 {stub_ratio:.0%}，实测基线约 60%"


@pytest.mark.skipif(not APPLE.exists(), reason="Apple Notes 语料不在本机")
def test_apple_notes_retention_near_baseline(tmp_path):
    counts = run(APPLE, tmp_path / "out", run_id="acceptance-apple")
    assert counts["total"] > 500
    retention = counts["kept"] / counts["total"]
    assert 0.25 < retention < 0.75, f"留存率 {retention:.0%}，历史人工基线 39%"


@pytest.mark.skipif(not APPLE.exists(), reason="Apple Notes 语料不在本机")
def test_no_unknown_date_explosion(tmp_path):
    """降级链若整体失效，unknown 会爆表——这是链条坏掉的哨兵。"""
    import json
    out = tmp_path / "out"
    run(APPLE, out, run_id="acceptance-dates")
    manifest = json.loads((out / "manifest.json").read_text(encoding="utf-8"))
    docs = manifest["documents"]
    unknown = sum(1 for d in docs if d["date_source"] == "unknown")
    assert unknown / len(docs) < 0.9, "降级链五级全落空，说明实现有问题"
```

- [ ] **Step 2: 运行测试确认失败或跳过**

Run: `uv run pytest tests/test_real_corpus.py -v`
Expected: 语料存在则 FAIL 或 PASS（首次跑很可能因阈值不符而 FAIL——**这正是校准的意义**）；语料不存在则 SKIPPED

- [ ] **Step 3: 按实测结果校准阈值**

跑一次拿到真实数字：

```bash
uv run kb-init ~/Documents/notion-export -o /tmp/kb-acceptance-notion
uv run kb-init "$HOME/Documents/Obsidian Vault/Archive/Apple Notes" -o /tmp/kb-acceptance-apple
```

把两次输出的实际数字填回 `tests/test_real_corpus.py` 的断言区间，并在 `README.md` 写下：

```markdown
# kb-init

把你攒了几年、自己都没再打开过的笔记导出，编译成一份干净的、你的 AI agent 能直接用的知识库。

## 安装与运行

需要先安装 [uv](https://docs.astral.sh/uv/getting-started/installation/)。装好 uv 后一条命令运行，**无需自己安装 Python**：

```bash
uvx kb-init ~/Downloads/notion-export -o my-kb
```

> 首次运行会下载 Python 与依赖，可能需要几分钟。这不是"零安装"，是"零项目安装"。

## 它做了什么

在真实语料上的实测：

| 输入 | 读入 | 保留 |
|---|---|---|
| Notion 导出 | 1925 篇 | （填入实测） |
| Apple Notes | 620 篇 | （填入实测） |

被丢弃的记录**不会消失**——它们连同丢弃原因一起留在 `manifest.json` 里。

## 输出

```
my-kb/
├── knowledge/        干净的标准 Markdown（默认相对路径链接，不绑定 Obsidian）
└── manifest.json     每篇文档的完整状态、身份、日期来源与去向
```
```

- [ ] **Step 4: 重新运行全部测试**

Run: `uv run pytest tests/ -v`
Expected: PASS（真实语料测试通过或按语料缺失跳过）

- [ ] **Step 5: 提交**

```bash
git add tests/test_real_corpus.py README.md
git commit -m "test: 真实烂语料验收 + README"
```

---

## Self-Review

**1. 规格覆盖**

| DESIGN.md 要求 | 对应任务 |
|---|---|
| §4 [1] 归一 + 稳定 doc_id | Task 3、4 |
| §4 [2] 清洗 kept/dropped + reason | Task 6 |
| §4 [3] 落盘、路径冻结 | Task 7 |
| §4.3 IR 合同：doc_id / 标记不删 / 路径冻结 / manifest / 原子落盘不覆盖 | Task 3、6、7、8 |
| §5.1 新鲜度降级链五级、禁 mtime | Task 5 |
| §7 Python 3.12 + uv | Task 1 |
| §7 默认标准 md 链接 + `--wikilinks` | Task 1、7 |
| §7 输入为导出文件夹/zip | Task 2 |
| R13 输入安全（traversal / bomb / symlink / 超大） | Task 2 |
| §3 地面真值可复现（60% 空壳 / 39% 留存） | Task 10 |

**未覆盖项（属于 Plan 2，非缺口）**：§4.3 的 `doc_id → chunk_id` 分块映射、§5 洞察分层、§4.2 insights gate、§7 embedding 与脱敏、R12 隐私边界、R15 跨平台 CI。

**2. 占位符扫描**：无 TBD/TODO；每个代码步骤都有可运行代码；Task 10 Step 3 的"填入实测"是**要求执行者跑命令取真实数字**的动作，不是让实现者自由发挥的占位。

**3. 类型一致性**：`Document` 字段在 Task 3 定义后，Task 4/5/6/7/8/9 全部按同名字段使用；`resolve_date` 返回 `(str | None, str)` 与 Task 9 的 `doc.created, doc.date_source = ...` 解包一致；`summarize` 的四个键在 Task 6 定义、Task 8/9/10 一致引用。

**已修**：Task 9 初稿里 `run()` 有一个未使用的 `root` 变量并与 `base` 计算重复，已改为统一走 `_common_root`。
