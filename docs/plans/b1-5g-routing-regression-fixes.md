# B1.5g — 修 B1.5f 暴露的路由回归（`C12`/`C16`/`C17`）与中文 seed 缺口（`C05`/`C18`）（**✅ 已实施 / 审查通过 / 待提交，r8**）

> **r6：已实施 / 审查通过 / 待提交（2026-12-10）。** 单一 worker 只改 `scripts/eval/tool_eval.py`（+249/−20）；三路 review 无阻塞，主 agent 采纳 F1–F10，同一 worker 修复后全套回归重跑通过。**全部证据为 seen 回归，不是门槛结果**；实际结果、偏离与限制见 **§15**，报告 `docs/ai/reports/b1-5g-routing-regression-fixes.md`。提交 / PR：**待提交 / PR 待建**。
>
> **r5：GitHub issue [#84](https://github.com/PNZ-z/ai-powered-Fabflix/issues/84) 已创建（2026-12-10T23:36:25Z，OPEN，milestone #3，无 labels），工作分支 `codex/b1-5g-routing-regression-fixes`（自 `origin/main` @ `470dd95`）；状态 = ✅ 已批准 / issue #84 已建 / 实施中（待 worker）。** **r4：本计划已由用户批准（2026-12-10，用户原话「批准并建 issue」），状态 = ✅ 已批准（用户，2026-12-10）/ 未实施。** 用户同时裁定 `U-4` = 接受 `RK-g14` 已知限制（保留 `跟 X 相似` 抽取，`D-4` 不变），并授权创建 GitHub issue。本文 r3 正文即获批版本，r4 仅更新状态与 `U-4` 记录（§4 `D-19`、§13）。以下为 r3 说明（保留）：本文是候选方案（r3）。 r3 = oracle 对 r2 的复审意见（主 agent 2026-12-10 全部采纳）落实：`D-16` 定为方案 (b)、`跟 <Name> 相似` 记为已知限制并新增用户待决 `U-4`、issue 正文三处陈旧句修正（§14）。以下为 r2 说明（保留）： r1 经 oracle 只读评审（`.pi/artifacts/oracle-b1-5g-review.md`，结论 "needs re-review after adjustments"）提出 **A1–A5（阻塞）+ B1–B9（调整）+ OQ 建议**；主 agent 于 2026-12-10 **全部采纳**，OQ 建议转为主 agent 裁定 `D-8`…`D-15`（§4）。因 A1/A2/A5 改变了 `G-2`/`G-3` 机制与验收集合，r2 需 oracle 复审。B1.5g **不声称任何门槛结果**：全部证据都是 **seen 回归**；门槛重测属于**单独的后继工作流 B1.5h（全新盲集）**，本文只列其依赖与输入（§12），不规划其细节。
>
> | 元数据 | 值 |
> | --- | --- |
> | 文档类型 | 计划 / 方案（r4 = 用户批准版；r3：oracle 复审意见回写 + 主 agent 裁定 + 测试计划 + 验收 + 风险） |
> | `last_updated` | 2026-12-10（r6，实施 + review 修复回填） |
> | 状态 | **✅ 已实施 / 审查通过 / 待提交**（#84 OPEN；分支 `codex/b1-5g-routing-regression-fixes`；工作区改动 = `scripts/eval/tool_eval.py` + `demo/**`（LAN 演示页，已 `curl` 验证）+ `docs/**`；**未提交、PR 未建**） |
> | 前置事实 | B1.5f 已合并（PR **#82** merge `b406fad`；文档收尾 PR **#83** merge `470dd95`）：新盲集 `C01`–`C30` 上 **`G1-T` 冷 24/30 = 80.0% < 27/30 → FAIL**；`G1` 23/30（失败 `C01`/`C05`/`C11`/`C12`/`C16`/`C17`/`C18`）。B1.5f 数字**冻结**；报告 `docs/ai/reports/b1-5f-new-blind-holdout.md`，计划 `docs/plans/b1-5f-new-blind-holdout.md` §11 |
> | GitHub 状态（主 agent 2026-12-10 经 `gh` 核实） | **#74 OPEN**、**#72 OPEN**、**#81 CLOSED**；PR #82/#83 已合并；`main` CI success；milestone **#3 `Phase 3 — AI-powered platform`**；既往 B1.5 issue **无 labels**、正文 `Refs #74`、**无 closing keyword** |
> | 关联 issue | **GitHub [#84](https://github.com/PNZ-z/ai-powered-Fabflix/issues/84)**（`OPEN`，milestone #3，无 labels，无 assignees，创建 2026-12-10T23:36:25Z；远端 title/body 与规范记录 GitHub 区逐字节一致）；规范记录 `docs/issues/issue-84-b1-5g-routing-regression-fixes.md`（由 `proposed-…` 改名）。**#74 OPEN 未被触碰** |
> | 工作分支 | `codex/b1-5g-routing-regression-fixes`（自 `origin/main` @ `470dd95`） |
> | 命名 | 沿用 B1.5 系列 `b1-5x-<slug>`（同 `b1-5e`/`b1-5f`） |
> | 证据 | `.pi/artifacts/scout-b1-5g.md`（scout，`main` @ `470dd95`，行号指 `scripts/eval/tool_eval.py`）；`.pi/artifacts/oracle-b1-5g-review.md`（oracle r1 评审及 r2 复审，含内存原型：r1 的 `G-1`+`G-2` 原型在 170 条 fixture 文本、`N01`–`N05` 与 41 条自测样本上只改变 `C05`/`C12`/`C16`/`C17` 的路由；**按 r2 方案（含 `G-3`）的原型变化集合 = `{C05, C12, C16, C17, C18}`**）；B1.5f 报告 §4/§5.2/§7、计划 §11；`.pi/artifacts/b1-5f-eval/blind-G1*.json`、`.pi/artifacts/b1-5f-freeze.json`；docs-writer 只读核对 `tool_eval.py:1085-1092`（director pattern）、`:1128-1151`（last-resort）、`:291-292`（`SIMILAR_MARKERS`）、`:101`/`:1621-1626`/`:2888-2893`（独立性检查及其标签）；`.pi/artifacts/b1-5f-eval/resolver-cache.json` **存在**（1,603 B，2026-11-20 15:55） |
> | 本文验收口径 | **全部 AC 都是 seen 回归证据，不是门槛**。B1.5g 结束后不得出现"已达标 / 已泛化 / B-① 可开始"任何表述 |

---

## 1. 目标与非目标

**目标（一句话）**：在**纯文本、零模型调用**的评测路由层（`scripts/eval/tool_eval.py`）里，修掉 B1.5f 暴露的 **3 条 B1.5e 回归**（`C12`/`C16` 的 last-resort 首词类型守卫、`C17` 的 seed 片名位于 marker 之前）与 **2 条中文 seed 抽取缺口**（`C05` 的 `喜欢 <Latin title>`、`C18` 的 `跟 <Latin title> 相似`），同时**任何 fixture/自测文本的路由产物在预声明集合之外零变化**（`B15g-14`）、**不让 `Q12` 例外扩散**，为后继 B1.5h 的新盲集重测准备"规则未被 B1.5h 样本调过参"的代码基线。

| 不做（非目标） | 理由 |
| --- | --- |
| **不修 `C01`**（中文译名幻觉）——`D-1` 选项 A | 用户裁定：记为已知缺口；`title-aliases.json` 保持 `entries: []`（`C10`）；不改 resolver prompt / 缓存版本；不新增模型调用。选项 B/C 仅为延后备选 |
| **不声称门槛结果**；不把 `C01`–`C30` 的诊断数字写成"修复率" | `C01`–`C30` 自 B1.5f 起已 seen；门槛只能由 B1.5h 的一次冷跑回答（`D-6`） |
| **不规划 B1.5h 细节**；B1.5g 不生成、不冻结、不运行 B1.5h；代码与文档不引用不存在的 B1.5h 文件 | 与 B1.5e 对 B1.5f 的边界同形 |
| **不改阈值（27/30）、分母、任何冻结 fixture、契约 `b1.5-tools/v3`、`schema_hash 712c0e34…474a`、别名文件、resolver prompt/cache 版本** | 不变式（§2） |
| **不改现有 5 个 checker**（byte-identical） | `D-7` 只改 `tool_eval.py` 内的 `check_self_test_independence`，**不** import/修改 `check_blind_holdout*` |
| **不改 last-resort marker 搜索（`:1130-1150`）的"只搜 marker 之后"行为**（oracle A3，主 agent 采纳） | 专用 `喜欢` 触发在 last-resort 之前即可修 `C17`；改它需 worker 证明必要并上报 |
| **不修 P-4 / `Q12` 语义**；不改 `R-2` ③b2 闸门 | `D-4` |
| **不扩到 `和`/`与` + 拉丁片名**（`D-12`/B3） | 需另行上报 |
| **不改生产代码**：`src/main/**`、`pom.xml`、CI、前端、DB 写入、迁移；**不改 `scripts/demo/serve.sh`** | 同 B1.5a–B1.5f 边界；`D-9`（OQ-g3） |
| **不修 `H01`/`H16`/`B01`/`B14`/`Q21`/`Q22`/`Q23`/`Q57`** | 既有失败，只作回归基线 |
| **不关闭 #74**；不声称 B1.5c–B1.5f 任一达标；不声称 B-① 可开始 | 同 B1.5e/B1.5f |

---

## 2. 继承契约与不变式（本文不重开）

| # | 契约 / 不变式 | 来源 |
| --- | --- | --- |
| `IC-1` | 主门槛 = **新盲集上 `G1-T` 冷跑 ≥ 27/30（`/30` 全分母）**；B1.5g 不测门槛 | B1.5c §4.5 / B1.5d §3.1 / B1.5f |
| `IC-2` | 执行半段不得读标注（`annotation_guard`）；路由器是**纯文本**，**不得新增 DB 访问**（`D-2`） | B1.5c §6.1；scout §6-2 |
| `IC-3` | 盲测纪律 `BL-1`…`BL-7`：seen 集只作回归记录 | B1.5d §2、B1.5f 报告 §0-5 |
| `IC-4` | `R-1` 同族（召回扩大）；`R-2` = **③b2**；`Q12` = 唯一获批 similar 回归，**第二条 similar 回归 = 停止并上报**（`B15e-7b`） | B1.5e 计划 §4 `F-5`、§10 |
| `IC-5` | `title-aliases.json` 在 4 个 checker 中必须保持 `entries: []`（B1.5c 决策 `C10`） | scout §4 |
| `INV-1` | 契约 `b1.5-tools/v3`、`schema_hash 712c0e34…474a` 不变 | scout §4 |
| `INV-2` | `RESOLVER_PROMPT` / `b1-5c-title-resolver/v1` / `RESOLVER_CACHE_VERSION`（`:267`）不变（否则 `prompt_sha256` 变、旧缓存回放失败 `:1811-1826`——这也是 `T-g11` 回放可行的前提） | scout §4 |
| `INV-3` | 别名文件、全部冻结 fixture、5 个 checker、`scripts/demo/serve.sh` **byte-identical** | 用户/主 agent 2026-12-10 |
| `INV-4` | 源码层**只改 `scripts/eval/tool_eval.py`**（另有 worker 产出的 `demo/**`） | 同上 |

---

## 3. 根因表（含 scout 对 B1.5f 报告的纠偏）

| 用例 | 查询（B1.5f，seen） | 真实根因（`tool_eval.py`） | B1.5f 报告原表述 | B1.5g 处理 |
| --- | --- | --- | --- | --- |
| `C01`（`P-8`） | `我想看《飞越疯人院》，帮我找一下` | resolver → LLM 候选 `Fly Away High` → 目录校验拒绝 → clarify；别名表空、step-4 未实现 | 一致 | **不修**（`D-1`） |
| `C05` | `喜欢 Jumanji 这种奇幻片，1993 到 1995 年的` | 无 pattern / 无 last-resort marker → `extract_title = None`；`这种` 已触发 similar 但无 title → `filter_movies{Fantasy,1993–1995}` | 一致 | `G-2` |
| `C12` | `查一下 Western Union 这部电影` | **⚠️ 纠偏**：不是 `GENRE_TITLE_WORDS`/`opens_clause`（只作用于 verb 捕获，`:1123`）；实际走 **last-resort 分支**（marker `查`），被 `first_token not in aliases`（约 `:1147-1148`）拒绝。该首词测试由 **B1.5e（`8cabb2d`）新增**；pre-B1.5e 返回 `'Western Union'` | 归因于 verb 捕获守卫 → **位置表述错误** | `G-1` |
| `C16`（`P-6`） | `找一些像 War Games 那样的冒险片，1983 到 1984 年的` | 同 `C12`（marker `找`，首词 `war`）→ `{War,Adventure,1983–1984}` = 0 行 | 同上 | `G-1` |
| `C17` | `喜欢 Willow，想看 1986 到 1988 年的奇幻片` | **⚠️ 纠偏：也是 B1.5e 回归**——B1.5e 起 last-resort 只在 marker 之后搜，而 `想看` 在 "Willow" 之后；且句中无 `SIMILAR_MARKERS` 命中 | 归因为"中文喜欢未触发"（不完整） | `G-2`（专用 `喜欢` 触发，不改 last-resort，A3） |
| `C18`（`P-4`） | `跟 That Hamilton Woman 相似的电影` | 无触发 → clarify。若抽到 seed `AK90`（2 类型、无 director、无约束）→ ③b2 派生 → **按 `Q12` 语义失败** | 一致 | `G-3`（设计性失败，`D-4`） |

**结论**：6 条失败中 **3 条是 B1.5e 回归**（不是 2 条）。B1.5f 报告的错误表述由 `D-5` 的**四处**带日期勘误在实施后追加（§4）。

---

## 4. 决策

### 4.1 用户 / 主 agent 已裁定（r1）

| ID | 决策 | 裁定来源 | 落点 |
| --- | --- | --- | --- |
| `D-1` | **`C01` = 选项 A：B1.5g 不修**，记为已知缺口。`title-aliases.json` 保持空；不改 resolver prompt/cache；不新增模型调用。**延后备选**：B = 重试 / v2 prompt（版本 bump、额外调用、旧缓存失效）；C = step-4 embedding fallback（b1-5c 计划 §4.3，未实现）。token/prefix 模糊匹配救不了 `Fly Away High`，不列为备选 | **用户**（2026-12-10） | §1、`RK-g6` |
| `D-2` | **`C12`/`C16`**：**双向**修正 last-resort 首词类型守卫，**纯文本**：类型词开头的 Title-Case 多词 run 可以是片名（`Western Union`、`War Games`），类型词 + 通用名词 run（`Comedy films`、`Fantasy movies …`）仍拒绝；大小写在**原始文本**上判定 | **用户批准方向** | `G-1`（操作定义见 `D-14`） |
| `D-3` | **`C05`/`C17`**：中文 **`喜欢 <Latin title>`** 作为 seed 触发，且 `喜欢` 作为 similar 信号；`C17` 的 seed 在 marker 之前须能被找到；**不得把导演名变成 seed** | **用户批准方向** | `G-2`（机制细化见 `D-16`…`D-18`） |
| `D-4` | **`跟 <Latin title> 相似`** 纳入抽取；抽取后按 `Q12` 语义（③b2）**仍失败**是设计后果，不是 P-4 修复；`Q12` 例外不得回退 | **用户批准方向** | `G-3` |
| `D-5` | 实施后对 B1.5f 报告与计划 §11 **追加带日期勘误**（原数字/判定不动）：① `C12`/`C16` 由 last-resort 首词守卫拒绝，不是 `opens_clause`；② `C17` 亦为 B1.5e 回归（**3** 条，不是 2 条）；③ `Western Union` 目录年份 **1941**（`FL23`），非 1950；④（r2 新增，oracle B7）报告 §7.1（约 `:259`）把 B1.5e 守卫描述为"只在 verb-pattern 捕获上"，遗漏了 last-resort 首词守卫 | 主 agent（仅文档）；④ 主 agent 裁定（采纳 oracle 建议） | §6 |
| `D-6` | **B1.5g 不声称门槛结果**。证据只有 seen 回归：`--self-test` + 确定性 `G1`（in-sample 75、held-out 30、B1.5d 30）+ 诊断用 `C01`–`C30`（标 **"seen / diagnostic, not evidence"**）+ `D-13` 的 0 调用回放。门槛重测 = **B1.5h** | 主 agent | §7、§8、§12 |

### 4.2 主 agent 裁定（采纳 oracle 建议，2026-12-10）

| ID | 决策 | 来源 | 落点 |
| --- | --- | --- | --- |
| `D-7` | **批准**（原为提案）：`check_self_test_independence`（`:1621-1626`）比对 **`H` ∪ `B` ∪ `C`** 查询文本（**不含** Q/T/N：例如 `1960 年代的犯罪片` 与某条 Q 文本相同——existing overlap with a Q text）。B1.5d/B1.5f 查询路径**在 `tool_eval.py` 内本地定义**，**不** import `check_blind_holdout*`（其 docstring 要求解耦；held-out 路径现经 `:101` 从 `check_heldout` 导入，维持不变）；更新 `:2891` 的标签 "vs the held-out queries" 使其反映三集合。oracle 核对：当前自测样本与 B/C 文本零重合 | 主 agent 裁定（采纳 oracle 建议，OQ-g1） | `G-4`、`B15g-2` |
| `D-8` | 自测新句子**不得复用 C 种子片名**（`Western Union`、`War Games`、`Jumanji`、`Willow`、`That Hamilton Woman`）；改用**同形态的其它目录片名**（由 worker 从目录选取并在报告中列出） | 主 agent 裁定（采纳 oracle 建议，OQ-g2） | `G-4` |
| `D-9` | LAN 演示：先在 Git Bash 运行 `scripts/demo/serve.sh`；若 `python3`/`ruby` 不可用，改用 `python -m http.server 4173 --bind 0.0.0.0 --directory demo` 并**记为偏离**；`serve.sh` 不改 | 主 agent 裁定（采纳 oracle 建议，OQ-g3） | §11 |
| `D-10` | 演示页由 **worker** 产出 | 主 agent 裁定（采纳 oracle 建议，OQ-g4） | §6 |
| `D-11` | 写一份**简短独立报告** `docs/ai/reports/b1-5g-routing-regression-fixes.md`，顶部横幅 **"seen-regression only / not a gate result"**（实施后交付） | 主 agent 裁定（采纳 oracle 建议，OQ-g5） | §6 |
| `D-12` | `G-3` 只覆盖 **`跟` + 拉丁 run + `相似|类似`**（`一样` 可选）；`和`/`与` 不纳入，需上报 | 主 agent 裁定（采纳 oracle 建议，B3） | `G-3` |
| `D-13` | 加一次 **0 调用 `G1-T` 回放**，`C01`–`C30`，`--resolver-cache .pi/artifacts/b1-5f-eval/resolver-cache.json`（显式传参；seen/diagnostic）：`model_calls = 0`、无 replay-miss、路由变化 ⊆ `B15g-14` 集合。缓存文件已核实存在（1,603 B） | 主 agent 裁定（采纳 oracle 建议，OQ-g6/B4） | `T-g11`、`B15g-15` |
| `D-14` | `G-1` 操作定义：run **≥ 2 token**、**第 2 token 大写起始**，且**不是"类型词 + {movie, movies, film, films}"**（最小通用名词检查）；超出部分 = 已知限制（如 `War of the Worlds` 型第 2 token 小写的片名仍被拒；英文尾巴不裁剪） | 主 agent 裁定（采纳 oracle 建议，OQ-g7/B1） | `G-1`、`RK-g2` |
| `D-15` | 原始运行产物放 `.pi/artifacts/b1-5g/`；报告附录给逐例摘要 + 各产物 SHA-256，置于 seen/diagnostic 横幅下 | 主 agent 裁定（采纳 oracle 建议，OQ-g8） | §6、§7 |
| `D-16` | **新导演/演员名守卫**（A1）：`喜欢`/`跟` 触发不经过 `:1175` 的 director==title 守卫能识别的路径（`:1089` 的 director trigger 只有 `推荐|想看|找`；主 agent 已核实 `extract_director("喜欢 Hitchcock 的片") = None`，而目录里有片名 "Hitchcock"）。**r3 定为方案 (b) 唯一**：拉丁 run 后紧跟 `的(片|电影|作品)`/`拍`/`演` 时拒绝作为 seed。**已否决的备选 (a)**（把 `喜欢` 加入 `:1089` director trigger）——oracle r2 复审原型证据：(a) 不能通过演员负例（`喜欢 Tom Hanks 演的电影`）与 `拍` 负例，且误挡合法片名（`喜欢 Rear Window 的那种感觉` → clarify）；(b) 通过 director-`的片`/`拍`/`演` 负例并保留 `Rear Window 的那种感觉` | 主 agent 裁定（采纳 oracle A1；r3 采纳 oracle 复审，定 (b)） | `G-2`、`G-3`、`B15g-5` |
| `D-17` | **新触发词大小写敏感**（A2）：若加入 `TITLE_PATTERNS` 会在 IGNORECASE 下运行（`:1112`）→ `喜欢 horror 片` 抽出 `horror`。新触发必须大小写敏感（或复用首词类型/停用词测试）；**不得**复用 `opens_clause`（`that` 在 `FUNCTION_WORDS` 中，会拒掉 "That Hamilton Woman" 型片名） | 主 agent 裁定（采纳 oracle A2） | `G-2`、`G-3`、`RK-g11` |
| `D-18` | **`喜欢` 作为 similar 信号只在 `喜欢` 触发产出 title 时生效**（B2），不做全局 `SIMILAR_MARKERS` 改动；加 `不喜欢` 否定（`(?<!不)喜欢`）及自测负例 | 主 agent 裁定（采纳 oracle B2） | `G-2`、`RK-g3` |
| `D-19` | **`U-4` = 接受已知限制**：保留 `跟 <Latin title> 相似|类似` 抽取（`D-4` 不变）；`跟 <Name> 相似` 中人名会成为 seed 记为已知限制 `RK-g14`（可选自测记录当前行为、标 limitation）。同时**批准计划 r3** 并**授权创建 GitHub issue** | **用户**（2026-12-10，原话「批准并建 issue」，回复主 agent 的 U-4 建议） | `G-3`、`RK-g14`、§13 |

### 4.3 未决 → 已决（r1 `OQ-g*` 的处置）

| r1 OQ | 处置 |
| --- | --- |
| `OQ-g1` 独立性检查扩展 | → `D-7` 批准（H ∪ B ∪ C） |
| `OQ-g2` 复用 C 片名 | → `D-8` 不复用 |
| `OQ-g3` Windows LAN 服务 | → `D-9` |
| `OQ-g4` demo 由谁产出 | → `D-10` worker |
| `OQ-g5` 独立报告 | → `D-11` 简短独立报告 |
| `OQ-g6` `G1-T` 回放 | → `D-13` 一次 0 调用回放 |
| `OQ-g7` Title-Case 类型短语 | → `D-14` 最小通用名词检查 + 已知限制 |
| `OQ-g8` 诊断产物位置 | → `D-15` |

---

## 5. 方案（逐项最小改动，均在 `scripts/eval/tool_eval.py`）

### `G-1` last-resort 首词类型守卫改为双向判据（`C12`/`C16`；`D-2`/`D-14`）

- **位置**：`extract_title` last-resort 分支（`:1128-1151`）中 `first_token not in aliases` 条件；`normalized(value) not in aliases` 保持；marker 搜索范围不变。
- **操作定义（`D-14`）**：首 token 为类型别名时，仅当 run 在**原始文本**上满足 **≥ 2 token、第 2 token 大写起始、且不是"类型词 + {movie, movies, film, films}"** 时接受为片名；否则仍拒绝。worker 可在此定义内微调（例如后续 token 允许 `FUNCTION_WORDS` 小写词、排除全数字 token——oracle 原型做法），偏离须上报。
- **判别性负例（A4，新写文本，必须到达该守卫）**：
  - 中文 marker + 大写类型词 + 小写名词（形如 `查一下 <Genre> films …`）→ `None`；
  - 英文 marker + 同形（形如 `find <Genre> movies …`）→ `None`；
  - 既有 `Find Comedy films from 1985 to 1986`（`:1595`）→ `None`（唯一**已有的**判别性样本）。
- **非判别性回归（只证明不变，标注为 non-discriminating）**：`Show me drama films from 1985 to 1986`（`:1594`）、`H23`（小写类型词，不进入该守卫）；`H22`/`H24`（无 marker）；`I enjoyed comedy films from the 1990s`（`:1597`）。
- **正例**：新写的"marker + 类型词开头的 Title-Case 多词目录片名"（片名不得为 C 片名，`D-8`）→ 返回片名。`C12`/`C16` 只在诊断运行中观察。
- `B26` 掩码（`The Addams Family`）行为不变。不改 `GENRE_TITLE_WORDS`/`opens_clause`。

### `G-2` 中文 `喜欢 <Latin title>` 专用 seed 触发（`C05`/`C17`；`D-3`/`D-16`/`D-17`/`D-18`）

- **(a) 专用触发**：位置 = **`TITLE_PATTERNS` 循环之后、last-resort 分支之前**，新增大小写敏感的 `(?<!不)喜欢\s*<EN_TITLE_RUN>` 抽取（`D-17`、`D-18`）；对 run 复用首词类型/停用词测试（与 `G-1` 一致）。这一条同时修 `C17`（`喜欢 Willow，想看 …`），**无需**改 last-resort 的 marker 之后搜索（oracle A3；见 §1 非目标）；若 worker 证明仍需改 `:1130-1150`，**先上报**。
- **(b) similar 信号**：仅当 title 由 `喜欢` 触发产出时，路由视为 similar（`D-18`）；不改全局 `SIMILAR_MARKERS`（`:291-292`）。路由器通过**单独的 helper / wrapper** 得知 title 由哪个触发产出；`extract_title` **保持 `str | None` 返回类型**（自测在 `:2526-2559` 直接调用它）。oracle 核对：即便全局加入也不改变今天任何 fixture，但限定作用域可降低对未来偏好句的影响。
- **(c) 导演/演员守卫（`D-16`，方案 (b)）**：拉丁 run 后紧跟 `的(片|电影|作品)`/`拍`/`演` 时拒绝作为 seed；方案 (a) 已否决（证据见 `D-16`）。
- **新增自测负例**（新文本，`D-8`）：`喜欢 <director> 的片`、`喜欢 <director> 拍的…`、`喜欢 <actor> 演的电影`、`喜欢 <lowercase genre> 片`、`不喜欢 <Title> …` → 均不产生 seed title。
- **必须不变**：`Q13`/`Q15`/`Q16`/`Q34`/`Q37`/`B05`（`喜欢《…》`）；`Q17`/`Q40`/`T15`/`H06`/`B06`/`H18`/`B18`。
- **残余风险**：方案 (b) 下，片名后**合法地**紧跟 `的片`/`的电影`/`拍`/`演` 的句式会被拒（`RK-g13`、`U-3`）；`喜欢 <Title> 的那种感觉` 类句式保留。

### `G-3` `跟 <Latin title> 相似|类似` 抽取（`C18` 形态；`D-4`/`D-12`/`D-16`/`D-17`）

- 只覆盖 **`跟` + 大小写敏感拉丁 run + `相似|类似`**（`一样` 可选）；不扩 `和`/`与`。
- 同样套用 `D-16` 守卫（方案 (b)）与 `D-17` 大小写规则；不复用 `opens_clause`。**不要求** `跟 <director> 相似` 负例：`跟 <Name> 相似` 中的人名会成为 seed，纯文本路由（`IC-2`，无 DB）无法区分——记为已知限制 `RK-g14`；可选加一条自测**记录当前行为**并标为 limitation。用户已裁定接受此限制（`U-4` → `D-19`）。
- **正例样本须为功能词开头的片名**（形如 `跟 The <…> 相似`），以证明不被 `FUNCTION_WORDS` 误拒（A2 → `B15g-6`）。
- **预期**：诊断运行中 `C18` 由 `clarify` 变为 search + similar，③b2 派生后按同导演标注**仍失败**——如实写"`C18` 现在真正行使了 `Q12` 语义并按设计失败"。
- **必须不变**：`Q12` 路由产物；`H04`/`H16`/`B14`（`跟《…》类似`）。

### `G-4` 自测断言 + 独立性扩展（`D-7`/`D-8`）

- 新增样本覆盖 `G-1` 正/判别性负例、`G-2` (a)(b)(c) 与全部负例、`G-3` 正/负例。全部新写；不复用 C 种子片名；不得与 `H`/`B`/`C` 文本归一化相同（由扩展后的独立性检查**代码断言**）。
- 检查数不得减少：基线 = `main` 上 `--self-test` 实测数（scout 2026-12-09 记 **61 checks / 0 problems**）；worker 实施前须在本机重跑记录。
- `D-7`：本地定义 B1.5d/B1.5f 查询路径；标签 `:2891` 更新。

### `G-5` 不实施项（记录）

`C01`（`D-1`）、`P-4`/`Q12` 语义（`D-4`）、`和`/`与`（`D-12`）、last-resort marker 搜索范围（A3）、既有失败、resolver step-4、别名预置、`serve.sh`。

---

## 6. 拟修改文件

| 文件 | 改动 | 阶段 |
| --- | --- | --- |
| `scripts/eval/tool_eval.py` | `G-1`/`G-2`/`G-3` 路由修正；`G-4` 自测样本/断言；`D-7` 独立性扩展与标签 | worker |
| `demo/iterations/b1-5g/index.html`（新）+ `demo/index.html`（指向最新） | AGENTS.md §10 局域网变更页：只展示本次改动、seen 回归 before/after、验证数字、边界与未做项；声明"不是完整应用、不是门槛结果" | **worker**（`D-10`） |
| `docs/plans/b1-5g-routing-regression-fixes.md`（本文） | r3 = 实施回填 | docs-writer |
| `docs/issues/issue-84-b1-5g-routing-regression-fixes.md`（原 `proposed-…`） | #84 规范记录；实施后回填 | docs-writer |
| `docs/ai/reports/b1-5g-routing-regression-fixes.md`（新） | 简短独立报告，横幅 "seen-regression only / not a gate result"；前后对照、自测、checker、诊断 C 运行与回放、附录逐例摘要 + 产物 SHA-256（`D-11`/`D-15`） | 实施后（docs-writer，依据 worker 产物） |
| `docs/ai/reports/b1-5f-new-blind-holdout.md` | **实施后**追加带日期勘误节（`D-5` 四处），原数字/判定不改 | docs-writer |
| `docs/plans/b1-5f-new-blind-holdout.md` §11 | **实施后**追加带日期勘误（`D-5`） | docs-writer |
| `docs/ai/README.md` | 追加 B1.5g 索引行 + 修订记录行 | docs-writer（实施后） |
| `docs/plans/ai-roadmap-overview.md` | 追加第 17 条 | docs-writer（实施后） |
| `docs/logs/YYYY-MM-DD-issue-84-b1-5g-routing-regression-fixes.md` | 工作流日志（两大类总结） | docs-writer（实施后） |
| `.pi/artifacts/b1-5g/`（不入库） | 原始运行产物（`D-15`） | worker |

**不得改动**：`src/**`、`frontend/**`、`pom.xml`、CI、`docs/ai/golden/**`、`docs/ai/aliases/**`、`docs/ai/tool-schema.b1-5.json`、`docs/ai/golden-set.schema.json`、`scripts/eval/check_*.py`、`scripts/demo/serve.sh`、`AGENTS.md`、`.pi/agents/**`。

---

## 7. 测试计划（全部为 seen 回归，**不作门槛**）

| # | 内容 | 期望 | 备注 |
| --- | --- | --- | --- |
| `T-g1` | `--self-test`（需 DB）实施前/后 | 0 problem；检查数 ≥ 基线；新增 label 全绿；独立性检查覆盖 H ∪ B ∪ C | 产物存 `.pi/artifacts/b1-5g/` |
| `T-g2` | in-sample `G1`（75）前/后 | 当前通过的 70 条零回归；`Q12`/`Q21`/`Q22`/`Q23`/`Q57` 逐条列出 | |
| `T-g3` | `B15e-7b` similar 闸门 | `Q16`/`Q35`/`Q36`/`Q55`/`Q56`、`Q34`/`Q53`/`Q54` 保持 ✅；第二条 similar 回归 = 停止 | 硬闸门 |
| `T-g4` | held-out `G1` 前/后 | 失败 ⊆ `{H01,H16}` | seen |
| `T-g5` | B1.5d `G1` 前/后 | 失败 ⊆ `{B01,B14}` | seen |
| `T-g6` | **诊断** `G1`（`C01`–`C30`）一次 | 标 **"seen / diagnostic, not evidence"**；预期（非承诺）：`C05`/`C12`/`C16`/`C17` 路由改变、`C18` 走 similar 但仍失败、`C01`/`C11` 不变 | 不与 24/30 比较 |
| `T-g7` | 5 个 checker | 全部 exit 0；文件 byte-identical | |
| `T-g8` | **全量路由产物 diff**（Q/T/H/B/C/N 文本 + `SELF_TEST_SAMPLES` 既有样本；比较 `tool_calls`、`seed_title`、`result_constraints`） | 变化集合 ⊆ 预声明 `{C05,C12,C16,C17,C18}`；其它任何 diff = **停止并上报** | 即 `B15g-14` |
| `T-g9` | 零改动证明 | `git diff --stat` 只含 `tool_eval.py` + `demo/**` + `docs/**`；`schema_hash`、别名 SHA、`prompt_sha256` 不变 | |
| `T-g10` | `mvn`/前端 | **不运行**（未触及），如实记录 | |
| `T-g11` | **0 调用 `G1-T` 回放**（`C01`–`C30`，显式 `--resolver-cache .pi/artifacts/b1-5f-eval/resolver-cache.json`） | `model_calls = 0`；无 replay-miss；路由变化 ⊆ `B15g-14` 集合；标 seen/diagnostic | `D-13` |

**不运行**：任何冷/热 `G1-T`（会发模型调用）、`G0`/`G2`/`G3`、B1.5h 任何内容。

---

## 8. 验收条件（**seen 回归证据，不作门槛**）

| ID | 条件 | 验证方式 |
| --- | --- | --- |
| `B15g-1` | 源码只改 `scripts/eval/tool_eval.py`（+ `demo/**`、`docs/**`）；5 个 checker、fixture、别名、契约、`schema_hash`、resolver prompt/cache、`serve.sh` byte-identical | `git diff --stat` + SHA |
| `B15g-2` | `--self-test` 0 problem，检查数 ≥ 基线；独立性检查（`D-7`）对 H ∪ B ∪ C 断言零重合且标签已更新；新样本不含 C 种子片名（`D-8`） | 自测输出 + 代码审查 |
| `B15g-3` | `G-1`：新正例返回片名；**判别性负例**（中文 marker + 大写类型词 + 小写名词；英文 marker + 同形；`Find Comedy films from 1985 to 1986`）返回 `None`；非判别性回归（`Show me drama films …`、`H22`/`H23`/`H24`、`I enjoyed comedy films …`）不变且被标注为 non-discriminating | 自测 + `T-g8` |
| `B15g-4` | `G-2`：新 `喜欢 <Latin title>` 样本（含 title 在后续 marker 之前的形态）走 seed search + similar；`喜欢 <lowercase genre> 片`、`不喜欢 <Title> …` 不产生 seed；`Q13`/`Q15`/`Q16`/`Q34`/`Q37`/`B05` 不变 | 自测 + `T-g8` |
| `B15g-5` | 导演/演员守卫（`D-16` 方案 (b)）：新负例 `喜欢 <director> 的片`、`喜欢 <director> 拍的…`、`喜欢 <actor> 演的电影` 不产生 seed title；`跟 <Name> 相似` 不作要求（`RK-g14`/`D-19`）；`Q17`/`Q40`/`T15`/`H06`/`B06`/`H18`/`B18` 不变；worker 说明所选机制 (a)/(b) 及理由 | 自测 + `T-g8` + 报告 |
| `B15g-6` | `G-3`：新 `跟 <The …> 相似` 样本（功能词开头片名）抽到 seed；`Q12` 路由产物不变且仍为唯一获批 similar 回归；`H04`/`H16`/`B14` 不变；`和`/`与` 未扩展 | 自测 + `T-g3` |
| `B15g-7` | in-sample `G1`：失败集 ⊆ `{Q12,Q21,Q22,Q23,Q57}` | `T-g2` |
| `B15g-8` | held-out 失败 ⊆ `{H01,H16}`；B1.5d 失败 ⊆ `{B01,B14}` | `T-g4`/`T-g5` |
| `B15g-9` | `B15e-7b` similar 闸门成立 | `T-g3` |
| `B15g-10` | 诊断 C 运行与回放在所有文档中均标 "seen / diagnostic, not evidence"，不出现"修复率/达标/泛化"；`C01` 记为已知缺口；`C18` 记为按 `Q12` 语义设计性失败 | 措辞检查 |
| `B15g-11` | 实施后 B1.5f 报告与计划 §11 已追加 `D-5` 四处带日期勘误，原数字/判定未改 | `git diff` 只见追加 |
| `B15g-12` | issue 正文 `Refs #74`、无 closing keyword、milestone #3、无 labels；#74 保持 OPEN | issue 文档 + `gh issue view` |
| `B15g-13` | 局域网变更页存在、`demo/index.html` 指向它、从开发机局域网 IP `:4173` 经 `curl` 可达、声明"不是完整应用 / 不是门槛结果"；服务方式按 `D-9`（偏离如实记录） | demo 文件 + `curl` |
| `B15g-14` | **全量路由 diff**：所有 Q/T/H/B/C/N fixture 文本与既有 `SELF_TEST_SAMPLES` 的路由产物（`tool_calls`、`seed_title`、`result_constraints`）前后 byte-identical，**除预声明集合 ⊆ `{C05,C12,C16,C17,C18}`**；任何其它 diff = 停止并上报 | `T-g8` |
| `B15g-15` | 0 调用 `G1-T` 回放：`model_calls = 0`、无 replay-miss、路由变化 ⊆ `B15g-14` 集合 | `T-g11` |

---

## 9. 风险与回退

| # | 风险 | 影响 | 缓解 |
| --- | --- | --- | --- |
| `RK-g1` | `G-1` 放宽后"类型词 + 通用名词"句子被当片名（`H23` 型复发） | 掩码吞掉 genres/years | `D-14` 操作定义 + 判别性负例（A4）+ `B15g-14` 全量 diff |
| `RK-g2` | `G-1` 已知限制：全 Title-Case 类型短语（`Comedy Films`）若第 2 token 不在 {movie(s), film(s)} 可能被当片名；`War of the Worlds` 型（第 2 token 小写）片名仍被拒；英文尾巴不裁剪 | 少量误抽/漏抽 | `D-14` 接受为已知限制；不加 DB 校验（`IC-2`） |
| `RK-g3` | `喜欢` 作为 similar 信号误伤非相似意图（含 `不喜欢`） | 误路由 | `D-18` 只在 `喜欢` 触发产出 title 时生效 + `(?<!不)` + 负例 |
| `RK-g4` | 导演名被当 seed（`喜欢 Hitchcock 的片`；目录有片名 "Hitchcock"） | 错 seed | `D-16` 新守卫 + `B15g-5` 负例；既有 `:1175` 守卫对 `喜欢` 无效（已核实） |
| `RK-g5` | `跟 X 相似` 抽取让 `Q12` 不可满足形态在 B1.5h 真实出现 | 占 B1.5h 容错 | `D-4` 已接受；属 B1.5h 标注约定（§12） |
| `RK-g6` | `C01` 型幻觉在 B1.5h 重现 | 占容错 | `D-1` 已接受 |
| `RK-g7` | 自测样本复刻 seen 文本 | 证据可信度 | `D-7` 代码断言 + `D-8` |
| `RK-g8` | seen 集上"看起来变好"被误读为门槛进展 | 误导决策 | `D-6` + `B15g-10` |
| `RK-g9` | Windows + 恢复的 dump 与 B1.5f 环境不同 | 前后不可比 | 快照 hash 已核验一致（§10）；前/后基线均在本机重跑 |
| `RK-g10` | 第二条 similar 回归 | 违反 `B15e-7b` | **硬停止** |
| `RK-g11` | 新触发词在 IGNORECASE 下运行（`:1112`），`喜欢 horror 片` 抽出 `horror` | 误抽 seed | `D-17` 大小写敏感 + 负例 |
| `RK-g12` | 演员名被当 seed（`喜欢 Tom Hanks 演的电影`） | 错 seed | `D-16` 中 `演`/`拍` 负例；未被模式覆盖的演员句式 = 已知限制 |
| `RK-g13` | 名字守卫误挡合法片名：两个方案都有此风险，(a) 更严重（原型中挡掉 `喜欢 Rear Window 的那种感觉`）；采用 (b) 后残余风险 = 片名后合法地紧跟 `的片`/`的电影`/`拍`/`演` 的句式 | 漏抽 seed | 采用 (b)；残余情形若在实施或 review 中出现，取舍交主 agent/用户（`U-3`） |
| `RK-g14` | **已知限制**：`跟 <Name> 相似` 中的人名（导演/演员）会被抽为 seed；纯文本路由（`IC-2`，无 DB）无法区分人名与片名 | 错 seed | 可选自测记录当前行为（标 limitation）；**用户已接受**（`U-4` → `D-19`，2026-12-10） |

**回退**：`G-1`/`G-2`/`G-3`/`G-4` 是 `tool_eval.py` 内彼此独立的小改动，可单独 revert；`D-7` 独立可撤。无数据/契约改动，回退无迁移成本。

---

## 10. 本地环境事实（主 agent 2026-12-10 提供，docs-writer 未独立复核，除注明外）

- 开发已迁移到 **Windows** 机器。
- 评测 DB 由 dump 恢复到 Docker **`fabflix-mysql`**（`127.0.0.1:3307`），快照 hash = **`8b16c047…f925`**（21,087 部），与 B1.5f 一致。
- `main` 上 5 个 checker 与 `--self-test` 均通过。
- 本地 Ollama `qwen2.5:7b` digest **`845dbda0…`**（与 B1.5f 相同）；B1.5g **不发模型调用**（`T-g11` 回放为 0 调用）。
- `scripts/demo/serve.sh`（docs-writer 只读核对）：bash 脚本，优先 `ruby -run -e httpd`，否则 `python3 -m http.server $PORT --bind 0.0.0.0 --directory demo`。Windows 上的处理见 `D-9`。
- `.pi/artifacts/b1-5f-eval/resolver-cache.json` 存在（docs-writer 本轮 `ls` 核实，1,603 B）；其内容与回放兼容性**未核实**，由 `T-g11` 实测。

---

## 11. 流程与发布

- 工作分支：`codex/b1-5g-routing-regression-fixes`（已创建，自 `origin/main` @ `470dd95`）。
- issue：**#84 已创建**（https://github.com/PNZ-z/ai-powered-Fabflix/issues/84，2026-12-10T23:36:25Z）；规范记录 `docs/issues/issue-84-b1-5g-routing-regression-fixes.md`；milestone #3；无 labels；`Refs #74`；无 closing keyword。
- 单一 worker 实现（含 demo 页）→ 三路只读 review → 同一 worker 修复 → docs-writer 实施回填 → 主 agent 提交/推送 → `github-operator` 建 PR。
- 局域网变更页按 `D-9` 服务；Windows 防火墙对 4173 的入站规则由**用户**操作或明确同意（§13）。

---

## 12. 后继依赖：B1.5h（不在本文范围，只列输入）

- 门槛重测 = **B1.5h**：另立工作流/issue、**全新盲集**、`G1-T` 冷跑 ≥ 27/30；B1.5g 合并后才可开始。B1.5g 不生成/冻结/运行 B1.5h，不引用不存在的 B1.5h 文件。
- **B1.5h 需要的输入（oracle B6，由 B1.5h 计划裁定）**：
  1. 排除基线 = 135 条计分用例 + `C01`–`C30` = **165**——这是**新的、有依据的 165**，须与 B1.5f 计划中已撤回的交办稿"165"笔误明确区分；
  2. 排除集另加 C 种子片名，以及 **B1.5g 自测样本的文本与所用片名**；
  3. B1.5h 必须披露：标注者知道 B1.5g 修复的形态（`喜欢`/`跟` 触发、类型词开头片名）；
  4. `跟 X 相似` 同形用例的标注约定须在 B1.5h 计划里明确（`RK-g5`）。

---

## 13. 用户决定事项（不由 docs-writer / 主 agent 代决）

| # | 事项 | 决定者 |
| --- | --- | --- |
| `U-1` | Windows 防火墙对端口 4173 的入站规则（用户自行操作或明确同意） | 用户 |
| `U-2` | 发布 GitHub issue —— **✅ 已授权**（用户 2026-12-10「批准并建 issue」） | 用户 |
| `U-3` | 条件项：名字守卫误挡合法片名的风险对两个方案都存在、对 (a) 更强；已选 (b)，残余情形 = 片名后合法地紧跟 `的片`/`的电影`/`拍`/`演`。若实施中出现此类情形，如何取舍 | 主 agent / 用户 |
| `U-4` | **✅ 已裁定（用户，2026-12-10）：接受 `RK-g14` 已知限制**，保留 `跟` 抽取，`D-4` 不变（记为 `D-19`）。原选项：接受限制，或放弃 `跟` 抽取（重开 `D-4`） | **用户** |

> 仍开放：`U-1`（防火墙，实施/演示阶段由用户操作或同意）、`U-3`（条件项，仅在实施中出现误挡时触发）。已决：`U-2`、`U-4`。

---

## 15. 执行结果回填（r6，2026-12-10）

> 依据（docs-writer 实读）：`git diff -- scripts/eval/tool_eval.py`（`--stat` = +249/−20；改后 SHA-256 `2b1c040e…946e2`，HEAD `991db086…af04`）；`.pi/artifacts/b1-5g/`（`SHA256SUMS.txt`、`before-*`、`after-*`（r1）、`after-r2-*`、`routes-before.json`、`routes-after-r2.json`、`route-diff-after-r2.txt`、`after-r2-G1T-replay-C-diagnostic.*`、`run_suite.sh`、`review-adjudication.md`）。主 agent 独立复核：自测 75 checks / 0 problem；`route_diff` 以允许集 `C05,C12,C16,C17,C18` 退出 0；只改 `tool_eval.py`；LF。**以下全部为 seen 回归，不是门槛结果。**

### 15.1 计划 vs 实际

| 项 | 计划 | 实际 | 一致？ |
| --- | --- | --- | --- |
| `G-1` | `D-14`：≥ 2 token、第 2 token 大写、非类型词 + {movie(s), film(s)} | `latin_run_is_title` + `genre_led_title`（同上，另要求第 3 个起 token 大写或属 `FUNCTION_WORDS`）；`GENRE_TARGET_WORDS` 派生 `GENRE_TITLE_WORDS`（F7） | ✅（后续 token 规则更严，`D-14` 允许的调整） |
| `G-2` | 大小写敏感 `(?<!不)喜欢` 触发，位于 `TITLE_PATTERNS` 之后、last-resort 之前；similar 仅由该触发产出；名字守卫 (b) | `PREFERENCE_TITLE_PATTERN`（无 IGNORECASE）+ `PREFERENCE_NEGATION = 不.{0,2}$` + `PERSON_WORK_TAIL`；`extract_title_with_source` 返回 source，仅 `preference` 改变路由；`extract_title` 保持 `str \| None`；触发路径额外拒绝整段类型词/别名键（F4） | ✅（否定范围 F3、F4 为已批准偏离） |
| `G-3` | 只 `跟` + run + `相似\|类似` | `LIKENESS_TITLE_PATTERN`；名字尾巴在此路径不可达（R2-5，保留统一守卫） | ✅ |
| `G-4` / `D-7` / `D-8` | 新样本、不复用 C 片名；独立性 H ∪ B ∪ C、本地路径、标签更新 | 25 条新样本 / 14 条新断言；独立性 72 utterances / 0 problem；路径本地定义；标签已更新 | ✅ |
| last-resort marker 搜索（A3） | 不改 | 搜索范围未改（只换判据函数） | ✅ |
| 源码范围 | 只 `tool_eval.py` | 只 `tool_eval.py`；checker / fixture / 别名 / 契约 / `serve.sh` 未改 | ✅ |
| demo 页（`D-10`） | worker 产出 | worker 已产出 `demo/iterations/b1-5g/index.html` + 更新 `demo/index.html`；按 `D-9` 预案用 `python -m http.server` 服务 | ✅（服务方式为 `D-9` 内已批准偏离） |

### 15.2 验收对照（`B15g-*`）

| AC | 结果 | 证据 |
| --- | --- | --- |
| `B15g-1` | ✅ | `git diff --stat` 源码只有 `tool_eval.py`（另有 `demo/**` 演示页与 `docs/**`）；`schema_hash 712c0e34…474a`、resolver `prompt_sha256 8d6d9e4f…f041` 未变 |
| `B15g-2` | ✅ | 自测 61 → 68（r1）→ **75** checks / 0 problem；独立性 47 → 62 → **72** utterances / 0 problem（H ∪ B ∪ C） |
| `B15g-3` | ✅ | 断言 "a genre word may open a Title-Case title"（`Mystery Train`、`Horror Express`）、"a capitalised genre phrase after a marker is not a title"（中/英 marker 判别性负例 + `Find Comedy films …`）、"a genre word plus a generic noun is not a title"（F1） |
| `B15g-4` | ✅ | `Tootsie`/`Gattaca`（片名在 marker 之前）/`The Third Man` seed + similar；`喜欢 thriller 片`、`不喜欢 Titanic …`、`不太喜欢`/`不是很喜欢` 无 seed；F5 断言 `喜欢` 单独不产生 similar |
| `B15g-5` | ✅ | `喜欢 Fellini 的片`、`喜欢 Spielberg 拍的冒险片`、`喜欢 Meryl Streep 演的电影` 无 seed；in-sample/held-out/B1.5d 路由与 JSON 不变 |
| `B15g-6` | ✅ | `跟 The Lost Weekend 类似的片子有哪些` → seed；`和 The Great Escape 类似的电影` 不触发；`Q12` 运行结果不变 |
| `B15g-7`/`8`/`9` | ✅ | 三套 `G1` 运行 JSON 改前改后**逐字节相同**：70/75（`Q12`/`Q21`/`Q22`/`Q23`/`Q57`）、28/30（`H01`/`H16`）、28/30（`B01`/`B14`） |
| `B15g-10` | ✅ | 报告与本节均标 "seen / diagnostic, not evidence" |
| `B15g-11` | ✅ | B1.5f 报告与计划 §11 已追加 2026-12-10 勘误（四处），原数字/判定未改 |
| `B15g-12` | ✅ | #84：`Refs #74`、无 closing keyword、milestone #3、无 labels；#74 OPEN |
| `B15g-13` | ✅（含 `U-1` 保留） | `demo/iterations/b1-5g/index.html`（新，15,798 B，SHA-256 `9e3dff56…4a2d`）+ `demo/index.html`（meta refresh → `iterations/b1-5g/`，B1.5f/B1.5e 保留为历史；+7/−5，SHA-256 `aadcd722…c03c0d`），worker 产出；主 agent 检查页面不含 DB/Ollama/IP/密码/密钥，唯一外链 = issue #84。服务：`python -m http.server 4173 --bind 0.0.0.0 --directory demo`——**`D-9` 预案内的已批准偏离**（`scripts/demo/serve.sh` 未用：本机无 ruby，`python3` 为 Microsoft Store 占位；`serve.sh` 未改）。主 agent 2026-12-10 从开发机局域网 IP `curl`：`http://192.168.87.59:4173/` → 200（2,309 B）；`http://192.168.87.59:4173/iterations/b1-5g/` → 200（15,798 B，标题 "B1.5g · 路由回归修复 · Fabflix"）。**未验证**：其它设备访问（Windows 防火墙 4173 入站规则 = 用户事项 `U-1`，agent 未操作）。页面是静态变更说明，**不是完整应用、不是门槛结果** |
| `B15g-14` | ✅ | 路由条目 214 → 239（+25 自测样本），变化集合 = `{C05, C12, C16, C17, C18}`，`outside_allowed = []` |
| `B15g-15` | ✅ | `G1-T` 回放 28/30（失败 `C01`/`C18`）、`model_calls = 0`、无 replay-miss、`cache_hits = 2`；缓存 SHA `14c1a9cb…48d5` 与 B1.5f 记录一致；默认缓存未被写入（主 agent 核实）；传参偏离已批准（§15.4） |

### 15.3 诊断（**seen / diagnostic, not evidence**）

- `G1` `C01`–`C30`：23/30 → 27/30（失败 `C01`、`C11`、`C18`）。
- `G1-T` 回放（B1.5f 缓存，`--replay-resolver`）：B1.5f 的 24/30 → 28/30（失败 `C01`、`C18`）。改前基线已解决（主 agent 2026-12-10 接受）：以冻结的 B1.5f 回放 24/30 作为"改前"，因为 `scripts/eval/tool_eval.py` 在 `8cabb2d`（B1.5e）与改前 HEAD 之间未变——docs-writer 实测 `git log --oneline 8cabb2d..HEAD -- scripts/eval/tool_eval.py` **输出为空**。
- `C18`：seed `AK90`（`{Biography, Romance}`，1941），③b2 派生 `{Biography, Romance} × 1940–1949` → `candidate_pool = 0`、`EMPTY_RESULT`——**首次实测到 2 类型种子的空派生池**（B1.5e `A12`/`RK-5` 的缺口），行为符合 `OD-1`（不回退），未改。

### 15.4 已批准偏离

| # | 内容 | 批准 |
| --- | --- | --- |
| F3 | 否定 = `喜欢` 前 0–2 字内有 `不`（替代 `D-18` 字面 `(?<!不)`） | 主 agent（review 裁定） |
| F4 | 触发词路径额外拒绝整段类型词/别名键（`Film Noir`），last-resort 不变 | 主 agent（review 裁定） |
| `genre_led_title` | 第 3 个起 token 须大写或属 `FUNCTION_WORDS`（严于 `D-14` 最低要求） | `D-14` 允许的调整（review 要求如实报告） |
| 回放传参（**已解决**） | 已解决（主 agent 2026-12-10 裁定：**批准的轻微偏离，仅传参方式，对结果无影响**）：回放实际命令用 `--replay-resolver .pi/artifacts/b1-5f-eval/resolver-cache.json`（只读回放），而非 `D-13` 字面的 `--resolver-cache`。主 agent 核实：默认缓存 `.pi/artifacts/b1-5c-resolver-cache.json` **未被写入**（mtime 2026-11-19 22:03:44 -08:00，SHA-256 `7f88929aaa032aa7b5bb472280c4a33e00590d5ede9ed8db3d00e021585084a2`）；B1.5f 缓存 SHA 不变 `14c1a9cb…48d5`；`model_calls = 0`、无 replay-miss。回放命令记录在 worker 报告与本计划/报告中，未写入 `run_suite.sh`（可接受） | 主 agent 裁定（2026-12-10） |

### 15.5 已知行为与限制（未改）

R1-3（只试第一个触发匹配）、R1-4（`喜欢` 触发先于 last-resort）、R1-5（`主演`、`喜欢 <person>，推荐…`、`喜欢 X 的片子` 被拒、`喜欢《X》` 不在范围）、R2-5（`跟` 路径名字尾巴不可达）、R3 N-2（未用的 source 标签作文档保留）；`D-14` 限制（`War of the Worlds` 型被拒；`Find Horror Express from 1972` 这类带英文尾巴 → `None`）；`RK-g13` 残余；`RK-g14`（用户接受，`D-19`，自测记录当前行为）；`C01`（`D-1`）。详见报告 §4。

### 15.6 未运行

`G1-T` 冷跑/热跑、`G0`、`G2`、`G3`、MCP、任何 Ollama 调用、`mvn`、前端（均未触及或不需要）。环境：需先启动 Docker Desktop，此外无偏离。

### 15.7 下一步

1. ~~worker 制作 LAN 演示页~~ → **已完成**（§15.2 `B15g-13`）；跨设备访问取决于用户 `U-1`（防火墙）。
2. 主 agent 提交、推送；`github-operator` 建 PR（`Refs #84`/`#74` 关联方式由主 agent 定）。
3. **B1.5h**：全新盲集 + 一次 `G1-T` 冷跑（§12 输入）。#74 保持 OPEN；B-① 未开始。

---

## 14. 修订记录

| 版本 | 日期 | 内容 |
| --- | --- | --- |
| r1 | 2026-12-10 | 初稿（docs-writer，oracle 审查前）：根因表含 scout 纠偏；`D-1`…`D-6` 与提案 `D-7`；`G-1`…`G-4`；`T-g1`…`T-g10`；`B15g-1`…`B15g-13`；`RK-g1`…`RK-g10`；`OQ-g1`…`OQ-g8` |
| r2 | 2026-12-10 | 按 `.pi/artifacts/oracle-b1-5g-review.md` 与主 agent 裁定（A1–A5、B1–B9 全部采纳）修订：`D-7` 改为已批准（H ∪ B ∪ C、本地路径、`:2891` 标签）；新增 `D-8`…`D-18`（OQ-g1…g8 转裁定，§4.3 处置表；A1 导演/演员守卫 `D-16`；A2 大小写敏感 `D-17`；B2 `喜欢` 限定 + `不喜欢` `D-18`；B3 `G-3` 只 `跟` `D-12`；B4 回放 `D-13`；B1 `G-1` 操作定义 `D-14`）；`G-2`(c) 改为专用 `喜欢` 触发、last-resort 搜索不改（A3）；`G-1` 新增判别性负例并标注非判别样本（A4）；新增 `B15g-14` 全量路由 diff（A5）与 `B15g-15` 回放；`D-5` 增第④处勘误（B7）；§12 写入 B1.5h 输入（B6）；新增 `RK-g11`…`RK-g13`（B8）；新增 §13 用户待决项；核实 `resolver-cache.json` 存在。**状态：待 oracle 复审 / 未批准** |
| r3 | 2026-12-10 | 按 oracle 对 r2 的复审（主 agent 全部采纳）：`D-16` 定为方案 (b)，(a) 记为已否决备选并附原型证据；`U-3`/`RK-g13` 改写（两方案皆有误挡风险，(a) 更强；(b) 残余 = 片名后合法紧跟 `的片`/`的电影`/`拍`/`演`）；删除 `跟 <director> 相似` 必需负例（`G-3`、`B15g-5`），新增 `RK-g14` 已知限制与 **`U-4`（待用户裁定）**；头部证据改为 r2 原型变化集合 `{C05, C12, C16, C17, C18}`；`D-7` 措辞改为 "existing overlap with a Q text"；`G-2`(a) 位置定为 `TITLE_PATTERNS` 循环之后、last-resort 之前，`G-2`(b) 增 helper/wrapper 且 `extract_title` 保持 `str \| None`；issue 正文三处陈旧句修正。**状态：待用户批准（oracle 复审意见已落实；U-4 待用户裁定）** |
| r4 | 2026-12-10 | **用户批准计划 r3 并授权创建 issue**（原话「批准并建 issue」）；`U-4` = 接受 `RK-g14` 已知限制、保留 `跟` 抽取（新增 `D-19`；§13 `U-2`/`U-4` 标为已决）；状态 → ✅ 已批准（用户，2026-12-10）/ 未实施。方案正文未改 |
| r5 | 2026-12-10 | GitHub **#84** 已创建（2026-12-10T23:36:25Z，OPEN，milestone #3，无 labels；远端 title/body 与草稿 GitHub 区逐字节一致，主 agent `gh` 核实）；issue 文档改名为 `docs/issues/issue-84-b1-5g-routing-regression-fixes.md`；工作分支 `codex/b1-5g-routing-regression-fixes`；状态 → ✅ 已批准 / issue #84 已建 / 实施中（待 worker）。方案正文未改 |
| r6 | 2026-12-10 | 实施 + 三路 review（F1–F10 采纳）+ 修复后回填：新增 §15 执行结果（计划 vs 实际、`B15g-*` 对照、诊断、已批准偏离 F3/F4/`genre_led_title`、未确认的回放传参、已知限制、未运行项、下一步）；状态 → ✅ 已实施 / 审查通过 / 待提交；`B15g-13`（LAN 演示页）待制作；提交 / PR 待定 |
| r7 | 2026-12-10 | 主 agent 裁定回填：§15.4 回放传参（`--replay-resolver`）由"未确认"改为**已批准的轻微偏离**（默认缓存未写入、SHA 证据）；§15.3 改前基线（B1.5f 回放 24/30）**已接受**，依据 `git log --oneline 8cabb2d..HEAD -- scripts/eval/tool_eval.py` 为空。提交 / PR / LAN 演示页仍待定 |
| r8 | 2026-12-10 | LAN 演示页回填：`B15g-13` → ✅（worker 产出 `demo/iterations/b1-5g/` + `demo/index.html`；`python -m http.server` 服务为 `D-9` 内已批准偏离；主 agent 局域网 IP `curl` 两个 URL 均 200；跨设备访问未验证，`U-1`）；§15.1 demo 行、`B15g-1` 证据、§15.7、头部状态同步。提交 / PR 仍待定 |
