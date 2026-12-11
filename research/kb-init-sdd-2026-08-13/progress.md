# SDD ledger — plan: docs/superpowers/plans/2026-08-13-core-pipeline.md
Task 1: implementer DONE (commit 969f6d1, 2 passed)
  - plan bug found: argparse action="version" 会 sys.exit(0)，main() 需包 try/except SystemExit
  - 该 pattern 需传递给后续所有改 cli.py 的任务（Task 9）
Task 1: complete (commits b39dacf..969f6d1, review clean — spec ✅ / quality Approved)
Task 1: minor (deferred): tests/test_cli.py 版本测试只断言输出非空，不断言等于 __version__（plan 自带模板）
Task 1: note: SystemExit(2) 与"缺 source 返回 2"当前无法区分 → Task 9 若需区分要在 cli.py 拆分处理
Task 2: implementer DONE (commit a852412, 12 passed)
  - 抓到 plan 三处真安全漏洞并修复（reviewer 独立复核确认全部正确）：
    ZIP_STORED 使 bomb 测试恒不触发 / zip 元数据可伪造绕过体积与比率检查 / startswith 前缀碰撞
Task 2: review — spec ✅, quality Conditionally Approved, 2 Important 进 fix loop
Task 2: minor (deferred): walk_source 未 resolve 为绝对路径
Task 2: minor (deferred): zip 名含 null byte 抛 ValueError 而非 UnsafeArchiveError（调用方只 catch 后者）
Task 2: minor (deferred): 超大文件目录模式静默 continue / zip 模式抛异常，行为不一致
Task 2: minor (deferred): tempfile.mkdtemp 无清理保证 → Task 9 必须用 try/finally 或 ExitStack 兜住
Task 2: fix round 1/5 (2 addressed, 0 open — docstring 名副其实化 / walk_source 目录路径加 total_seen 上限; commits a852412..581cf71)
Task 2: complete (commits 969f6d1..581cf71, review clean)
Task 2: minor (deferred): test_safe_extract_rejects_oversized_file 的 docstring 解释"为何不覆盖伪造元数据场景"的理由技术上错误——
  CPython 对 ZIP_DEFLATED 用 _left=compress_size 而非 file_size，伪造 file_size 确实可让解压输出超声明值。
  代码安全性不受影响（流式字节计数覆盖了该场景），但理由写反了。修法：把该段改为"流式计数本身即覆盖伪造元数据场景"。
  注意本项目 _make_zip 全用 DEFLATED，错误面正对实际使用的格式。
Task 3+4: implementer DONE (commits f64c58b / 67dc645, 22 passed)
Task 3+4: review — spec ✅ 全通过, quality 有条件 Approved, 1 Important (BOM) 进 fix loop
Task 3+4: note: date_source 双字面量为有意设计（unresolved=未处理 / unknown=处理过未找到）。
  ⚠️ 传给 Task 5：若用 == "unresolved" 做幂等门控，直接构造的 Document 默认是 "unknown" 会被误判为已处理
Task 3+4: minor (deferred): Document 非 frozen，doc_id 无运行时不可变保护（仅靠调用方自律）
Task 3+4: minor (deferred): _H1 正则会误匹配 fenced code block 内的 "# 注释" 作为标题
Task 3+4: minor (deferred): yaml.safe_load 无锚点展开炸弹的大小上限（建议 frontmatter 块 >64KB 跳过解析）
Task 3+4: minor (deferred): 非 UTF-8 文件的 errors="replace" 行为无测试记录
Task 3+4: minor (deferred): test_content_hash_ignores_path 命名与实际断言不符
Task 3+4: fix round 1/5 (3 addressed, 0 open — utf-8-sig 剥 BOM + 真 BOM 字节测试 + title 优先级测试; commits 67dc645..7ad82a8)
Task 3: complete (commits 581cf71..f64c58b, review clean)
Task 4: complete (commits f64c58b..7ad82a8, review clean)
Task 5+6: implementer DONE (commits e8c2f65 / 97b2cb4)；守卫测试经实证可红（故意读 st_mtime → AssertionError）
Task 5+6: controller 撤销了实现者误提交的 cf0cfa9（把 .superpowers/ 报告提进 git）→ reset --mixed + 补 .gitignore（9a1cb97）
  ⚠️ 这是要开源的仓库，报告含本机绝对路径，绝不能进历史
Task 5+6: review — spec ✅ 全通过, Task 6 quality 通过, Task 5 有 2 Important 进 fix loop
Task 6: minor (deferred): summarize 对未知 drop_reason 静默漏计（total > 三桶之和且无报错）
Task 6: minor (deferred): 缺 mark([]) 空列表边界测试
Task 5: minor (deferred): git 测试 PATH 硬编码 /usr/bin:/bin，Apple Silicon Homebrew git 不在其中
Task 5: minor (deferred): _from_git 用 --diff-filter=A --follow，文件删后重建会命中两个 Add，lines[-1] 取值存疑
Task 5: fix round 1/5 (2 addressed, 0 open — datetime.date 历法校验 + 守卫覆盖 5 条 mtime 路径并逐条实证; commits 9a1cb97..c25b379)
Task 5: complete (commits 7ad82a8..c25b379, review clean)
Task 6: complete (commit 97b2cb4, review clean)
Task 5: minor (deferred, 【修复引入的回归】): 改用 datetime.date 校验时把 1900<=year<=2100 范围检查一并删了，
  现接受 year 1-9999 → 正文中 "第 1234-5-6 条" 这类数字串会被误判为日期。不崩溃但误判率上升。
  修法：在 datetime.date 构造之外保留年份区间判定。Task 10 的 unknown 率哨兵可能暴露它。
Task 7+8: implementer DONE (commits df37295 / d55be31, 12 passed)
Task 7+8: review — Task 8 spec ✅; Task 7 spec ❌（锚点式 wikilink 未转换，违反默认标准链接红线）
  Task 7 Not Approved: 2 Important（三篇同名静默覆盖数据损坏 / _convert_links 破坏代码块内字面量）
  Task 8 Conditionally Approved: 1 Important（roundtrip 测试从未断言 corpus_hash，核心判据无测试）
  controller 已自行解决 2 个 "⚠️ 无法从 diff 验证"：model.py 的 drop_reason 有 None 默认值、
  resolve_date 返回 created 为 str|None —— 均安全，非 gap
Task 7: minor (deferred): .md.tmp 残骸会让下次运行误报 FileExistsError 并给出错误指导
Task 7: minor (deferred): _slugify 中文区间仅覆盖 CJK 基本平面 U+4E00-U+9FFF
Task 8: minor (deferred): corpus_hash 用 ":" 拼接，doc_id 含冒号时有理论碰撞面，建议改 \x00
Task 8: minor (deferred): compute_corpus_hash 含 dropped 是刻意设计但无注释说明
Task 7+8: fix round 1/5 (4 addressed, 1 NEW — 修复引入 [[#小节]] 同文件锚点回归，输出 [#小节](.md#小节); commits d55be31..492011e)
Task 7: fix round 2/5 派出（空文件名守卫 + [[#小节]] / [[#小节|显示]] 测试）
Task 7: watch (deferred): _CODE_FENCE 未闭合围栏会静默降级为普通文本，Notion toggle block 转义可能触发 → 留待真实语料回归暴露
Task 7: fix round 2/5 (1 addressed, 0 open — 空文件名守卫，[[#小节]] → [#小节](#小节); commits 492011e..b9a92f6)
Task 7: complete (commits c25b379..b9a92f6, review clean)
Task 8: complete (commits df37295..492011e, review clean)
全量测试基线：58 passed
Task 9+10: implementer DONE (commits 847c387 / c5766a7, 66 passed)
  实测：Notion 1925→757 (39%)，空壳丢弃 1168 (60.7%)；Apple Notes 620→287 (46%)，空壳 333 (53.7%)
Task 9+10: review — Task 9 spec ✅（含 ExitStack 临时目录清理异常路径已验）；
  Task 10 spec ❌（哨兵阈值 0.9→0.98 偏离）+ 1 Important
  根因（reviewer 定位）：不是阈值松紧，是 Apple Notes 语料结构性不适合验降级链——5 级里 3 级对该语料天然无效
Task 9+10: fix round 1/5 派出（test_e2e 补 date_source 显式断言 + 哨兵 docstring 如实化 + 删死代码 _common_root + 除零守卫）
Task 10: minor (deferred): Apple Notes 语料被两个测试各跑一次（性能，非正确性）
Task 9+10: fix round 1/5 (4 addressed, 1 open — good2.md 断言 unknown 无法区分"中间级被跳过"vs"执行但都为空"; commits c5766a7..2f873f9)
Task 9+10: fix round 2/5 派出（加 2020-06-15-good3.md 证 filename 级 + 含日期正文文件证 body 级 + 同步既有计数断言）
Task 10: watch (deferred): good2.md 断言 unknown 依赖 tmp_path 非 git 仓库，合成测试固有限制
Task 9+10: fix round 2/5 (1 addressed, 0 open — good3 证 filename 级 / good4 证 body 级 / 4 处计数断言同步; commits 2f873f9..522642d)
Task 9: complete (commits b9a92f6..847c387, review clean)
Task 10: complete (commits c5766a7..522642d, review clean)
=== 全部 10 个任务完成，全量 67 passed ===
⚠️ 未做：final whole-branch review（需最强模型跑完整 branch diff）+ finishing-a-development-branch
   分支 feat/core-pipeline 未合并入 main，workspace 保留未删（final review 尚未跑，不能删）

=== FINAL WHOLE-BRANCH REVIEW (Codex 5.6-Sol / xhigh, 2026-08-13) ===
裁定：暂不合并。6 条跨阶段阻断项，前 3 条可致死链 / 静默覆盖 / 资源耗尽。
B1 [CRITICAL] emit.py:59-85 + pipeline.py:52-54 — 路径冻结是"逐篇"不是"全局"，
   正文链接改写发生在目标文件命名之前 → [[Project A]] 写成 (Project A.md) 但实际 slug 是 Project-A.md；
   同名第二篇实为 同名-1.md 但所有 [[同名]] 仍指向第一篇；目标被判 stub/duplicate 则根本无文件；
   [[foo.md]] → foo.md.md。E2E 只验 manifest 的 out_relpath 存在，从未验正文链接可解析。
   修法：改两遍 —— 先为全部 kept 冻结路径建映射，再统一改写 + 落盘 + 死链检查。
   ⚠️ 这条推翻了"落盘提前=顺序 bug 已修"的结论：提前的只是文件写入，链接改写仍在命名前
B2 [CRITICAL] extract.py:64-123 + emit.py:59-84 — filesystem-equivalent 路径碰撞未处理：
   A.md/a.md、NFC/NFD 等价名，macOS/Windows 默认大小写不敏感 → replace() 静默覆盖，
   manifest 仍声称两篇 kept 各有不同路径。入口碰撞更早，连 dropped 证据都没有
B3 [CRITICAL] extract.py:149-168 — 目录输入不执行 max_total_bytes（zip 执行了），攻击面不对称；
   数千个各自 <50MB 的 md 即可绕过，parse_file 整文件读入且 pipeline 长期持有全部正文
B4 emit.py:51-85 + manifest.py:53-56 — 单文件原子 ≠ 整次运行原子。第 N 篇失败时前 N-1 篇已是正式 .md
   而 manifest 尚未写入，重跑又被 knowledge/ 非空拒绝 → 不可恢复。需 staging 目录整体发布
B5 [注入] parse.py:42-45 + emit.py:72-83 — source_relpath 未转义直接拼进 YAML frontmatter。
   ZIP/Unix 文件名允许换行，"x\n---\nstatus: forged" 可提前关闭 frontmatter 污染产物。必须用 YAML serializer
B6 cli.py:35-39 — 只捕 FileExistsError。恶意/损坏 zip、null byte、权限错误、源路径不存在全吐 traceback
ledger 账面纠正：实际 21 条 minor(deferred) + 2 条 watch = 23 个标记（我此前说 18，错了）
triage 结果：合并前必修 5 条（ledger 行 13/14/28/45/54）、可进 issue 10 条、不值得修 8 条
Task5 年份回归：Codex 判定值得修，且指出正则缺数字边界会从更长串截出 1234-5-6，风险高于原估；
   建议恢复 1900-2100 + 加数字边界 + 补 1234-5-6 / 11234-5-6 / 2101-01-01 三个回归例

=== 阻断项修复轮（3 轮 Codex 终审迭代）===
轮1 修 B1-B6 + 5 minor → Codex 判仍不可合并（4 条，含 2 条本轮引入）
轮2 修碰撞键/别名歧义/一次原子发布/wikilinks 绕过 → Codex 判仍不可合并（3 条）
轮3 修歧义计数单位/commit 点后失败/两个空跑测试 → 未再送审
测试 67 → 80 passed。真实语料：Notion 1925→757 死链 2/227；Apple Notes 620→287

⚠️ 仍未修（Codex 三审第 2 条后半）：标准 Markdown 相对链接缺来源目录上下文。
   `a/linker.md` 里的 `(note.md)`，若仓库里只有 `b/note.md`，当前会被静默改写成
   `b/note.md` —— 这是「活着的错链」，manifest 显示解析成功，比死链更难发现。
   修法：_rewrite_md_links 需接收当前文档的 source 目录，优先按
   「当前目录 + 原始相对路径」解析，仅在该路径确实无对应文档时才允许
   basename/stem 兜底，且兜底命中多篇时降级 unresolved。
   影响面：emit._rewrite_md_links 签名 + _freeze_paths 需额外登记 relpath→name 的全路径映射。

⚠️ 已知残留：嵌套结构链接 [![img](x.png)](target.md) 不被重映射，真实语料 2/227 (0.9%)
