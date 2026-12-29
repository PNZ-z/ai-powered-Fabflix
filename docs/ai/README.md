# `docs/ai/` — B1.5 评测契约产物（A/B 共用）

> **状态：🟡 草案（2026-11-09，**r2 增量修订**），待 oracle 复核 / 用户批准。**
> 本目录存放**机器可读的评测契约**（不是评测结果、不是生产配置）。评测脚本本身放在 `scripts/eval/`（stdlib-only，用户已批准 D-4），**CI 不依赖**这些文件，也不依赖本机或局域网端点。
>
> | 元数据 | 值 |
> | --- | --- |
> | `last_updated` | **2026-12-10**（**r13：B1.5g 路由回归修复已实施（seen 回归，不是门槛结果）**——issue #84；只改 `scripts/eval/tool_eval.py`；自测 61 → 75 checks / 0 problem；`G1` in-sample 70/75、held-out 28/30、B1.5d 28/30 运行 JSON 改前改后逐字节相同；路由 diff 只在 `C05`/`C12`/`C16`/`C17`/`C18`；`C01`–`C30` 诊断（seen / diagnostic, not evidence）`G1` 23 → 27/30、`G1-T` 回放 24 → 28/30（0 调用）；`schema_hash`、别名、fixture、checker 未改；B1.5f 报告追加 2026-12-10 勘误（数字不改）；**门槛待 B1.5h**；#74 保持 OPEN。**r12：B1.5f 新盲集已执行并 FAIL**——blind 30 条（`C01`–`C30`，`b1-5f-blind/v1`）冻结 `2026-11-20T23:52:22Z`、首次运行 `23:54:53Z`；**主门槛 `G1-T`（冷）24/30 = 80.0%（Wilson [62.7%, 90.5%]）< 27/30 → FAIL**；`G1` baseline **23/30 = 76.7%**；`/28` 非CJK **23/28**、`/28` 去 `P-1`/`P-2` **22/28**、`/27` **22/27**（**均不得宣 PASS**）；**6 条失败** `C01`/`C05`/`C12`/`C16`/`C17`/`C18`（其中 `C12`/`C16` = B1.5e `F-2` title guard 回归，`C05`/`C17` = 中文“喜欢”未触发 seed 抽取，`C01` = 译名幻觉，`C18` = 预声明失败但未真正行使 `Q12` 语义）；**未改任何规则/别名/契约/阈值/分母/用例**（`tool_eval.py` 对 `7915fcd` 空 diff、`schema_hash` 未变、`check_blind_holdout.py` byte-identical `8259cc8d…7caf`）；**B1.5f 数字自此冻结，不得改规则后重跑同一集**；#74 保持 OPEN、#81 **报告完成 / PR 待建**、下一步 **B1.5g + 新盲集 B1.5h**；B1.5e/B1.5d 行与历史结论均不改。r11：B1.5e 评测层缺口修复 + `R-1`/`R-2` 落码已实现（未提交）**——in-sample `G1` **67/75 → 70/75**（routing 73 → 74/75）、唯一回归 **`Q12`（主 agent 批准）**、自测 **43 → 61** checks / 75 sentinels、held-out B1.5c `G1` **28/30**（`H01`/`H16`）、B1.5d `G1` **28/30**（`B01`/`B14`，均为 seen，仅记录、非门槛）；别名文件 `b1-5c-aliases/v2`（`ab8e07dd…c104`）、`schema_hash` 未变；**B1.5f 未生成/未冻结/未运行**、不声称泛化；#74 保持 OPEN、**#78 实现完成 / 待 PR**；本文件新增别名 v2 行与本报告索引行）。r10：B1.5d blind holdout 已执行并 FAIL**——blind 30 条（`B01`–`B30`，冻结 `2026-11-20T08:47:04Z`，首次运行 `08:52:34Z`）上 **`G1-T`（冷）25/30 = 83.3%（Wilson [66.4%, 92.7%]）< 27/30 → FAIL**、`G1` baseline **23/30 = 76.7%**；`/28` 去 CJK **23/28**、`/28` 去探针 **25/28（均不得宣 PASS）**；**结论：B1.5c 的 `G1-T` 30/30 是 post-fix regression on a seen fixture，未泛化**（r9 的更正依然成立，故该行历史结论不改，仅追加链接）；`G0`/`G2`/`G3` 未测、MCP 未实现；**#74 保持 OPEN**、**#76 报告完成（PR 待建）**、下一步 **B1.5e（须另一套新盲集）**；新增报告索引见 §1）。r9：B1.5c 结果状态更正为 provisional / 非盲测**——held-out 30 条在 stage 1c 中可见并用于补路由词与消歧（H18 的查询文本被改为“惊悚片”；H06/H12/H18/H24/H28/H16 的通用 pattern / 年份消歧是在**看过这些 held-out 用例之后**补的），因此 `G1-T` **30/30 = 100% 是 post-fix regression on a seen fixture，不是独立盲测、也不是泛化估计**（Wilson 下界 88.6% < 90%）；要声称“泛化 ≥90%”必须另建**未参与任何规则修复的 blind holdout（B1.5d，未做）**并重跑；**issue #74 保持 OPEN**，本文件**不声称**已泛化或已交付。r8：B1.5c held-out 首次全量实测回填——`reports/b1-5c-tool-routing-fixes.md` 生成并标为**实测完成**：**主门槛 held-out `G1-T` 30/30 = 100%（≥27/30 → **provisional PASS**；post-fix、非盲测）**、held-out `G1` baseline **28/30 = 93.3%**、`G0`/`G2` **14/30 = 46.7%**、in-sample `G1` 对照 **62/75 → 67/75**、**`G3`/MCP 未测/未实现**；aliases ×3 与 held-out ×2 fixture 标为**已创建、冻结并被 B1.5c 使用**（附 sha256）；**所有 fixture 与 `schema_hash` 未改动**。r6：B1.5b 判分缺陷修复后重跑——`scripts/eval/tool_eval.py` 的 query 分支曾把 `acceptable_movie_ids` 写死为空列表，导致 60 条 query 从不检查 golden 可接受集合；修复后 B1.5b 报告改为 **G1 任务级 62/75 = 82.7%（< 90% 门槛，FAIL）**、G0 **52.0%**、G2 **50.7%**、**G3 未测**，上一版 92.0%/PASS 作废；**queries 等 fixture 未改动，`schema_hash` 与各 fixture sha256 不变**。r5：按 B1.5b 实测回填——`reports/b1-5b-tool-routing.md` 生成并标为**实测完成**（G1 **92.0%（旧值，已作废 — 实际 62/75 = 82.7%，见 r6）**、G0 52.0%、G2 50.7%、**G3 未测**）、`golden/tool-cases.b1-5.json` 与 `golden/query-routing.b1-5.json` 标为**已创建、冻结并被 B1.5b 使用**。r4：按 B1.5a 实测回填——修正 `golden/queries.b1-5.json` 的 sha256（原误写 `0c2f4c5e…eacf`，实际 **`0c2f4c5e…be079`**）、把 queries/negative/report 标为已完成、记录报告 D8 FAIL 结论；r2 增量修订：修 `db_snapshot_hash` 的 stars 子查询——原 SQL 引用了不存在的 `stars_in_movies.star_movie_count`；补记 `filter_movies`/`recommend_movies` 的 `anyOf` 语义） |
> | 审批依据 | 用户 2026-11-09 批准 D-4（提交 golden set + schema + 脚本）、D-7（`AC-B-12` 改写为两条路线）、B-4（60 + 15 样本）、B-5（schema fixture）、B-6（fingerprint） |
> | 关联计划 | `docs/plans/b1-5-movie-retrieval-eval.md`（umbrella）、`docs/plans/b1-5a-movie-card-embeddings.md`、`docs/plans/b1-5b-tool-routing.md`、`docs/plans/b1-5c-tool-routing-fixes.md`、`docs/plans/b1-5d-blind-holdout.md`（已执行 / FAIL）、`docs/plans/b1-5e-routing-gap-fixes.md`（实现完成 / PR #79 已合）、**`docs/plans/b1-5f-new-blind-holdout.md`**（r3：已执行 / **FAIL** / 报告完成）、**`docs/plans/b1-5g-routing-regression-fixes.md`**（r6：已实施 / 审查通过 / 待提交；seen 回归） |
> | 关联规范 | `docs/architecture/ai-user-workflows.md`、`docs/architecture/movie-cards.md` |

---

## 1. 目录内容与状态

| 文件 | 用途 | 状态 |
| --- | --- | --- |
| `tool-schema.b1-5.json` | **B1.5b 的唯一机器可读工具 schema 契约**（G0–G3 共用同一份，含 `enum` / `required` / `additionalProperties:false` / `minimum` / `maximum` 与 `schema_hash`；`filter_movies`/`recommend_movies` 用对象级 `anyOf` 表达“至少一个筛选/偏好条件”，见 §2.3） | ✅ 已创建（草案） |
| `golden-set.schema.json` | 金标准集与工具用例的 JSON Schema（`queries` 60 条 / `tool_cases` 15 条两种根形状） | ✅ 已创建（草案） |
| `golden/queries.b1-5.json` | 60 条金标准查询（**B1.5a 与 B1.5b 共享**：20 zh→zh / 20 zh→en / 20 en→en） | ✅ **已创建、冻结并被 B1.5a 使用**（`b1-5-golden/v1`，sha256 **`0c2f4c5e2eed33333b804487ddb9473f9fb25362c4271cb7ba5c1d3ac22be079`**；主 agent 已审核批准为**候选集**：单人标注、n=60 方向性） |
| `golden/tool-cases.b1-5.json` | 15 条工具用例（拒绝 6 / 澄清 4 / 多槽位 5） | ✅ **已创建、冻结并被 B1.5b 使用**（sha256 **`86fb98ba126176991ff32c4f6ef57d60426ecad53fd117b5933133d94677b6a3`**） |
| `golden/query-routing.b1-5.json` | 60 条查询的 **B1.5b 路由标注**（`intent` / `expected_tools[]` / `required_slots{}` / `accept_alternative_slots[]` / `result_constraints{}`）。**additive**：不修改 `queries.b1-5.json`，A/B 仍按 `query_id` 可配对 | ✅ **已创建、冻结并被 B1.5b 使用**（`b1-5-routing/v1`，sha256 **`bd862e967015c01d8d2dd8ccd0f51369b51eaff990f36fcb474b616f695253e5`**） |
| `golden/negative.b1-5.json` | 5 条反例（边界证明，不计入分母） | ✅ 已创建、冻结并被 B1.5a 引用（`b1-5-negative/v1`，sha256 **`09725672a2b8fb6ba330613f61533594ed7919b933a55d435c73f043d5fc75fd`**） |
| `aliases/genre-aliases.json` | 类型别名（词形 → canonical key）+ `canonical_groups` + `unsupported`；替掉脚本内硬编码常量 | ✅ **已创建、冻结并被 B1.5c 使用**（`b1-5c-aliases/v1`，sha256 **`f7126f022e69b2748a1a33407505bd22f62e366d2edf916e752c4ba642ecc203`**；66 词形 → 22 目标 / 22 canonical key / 33 `unsupported`） |
| `aliases/genre-aliases.json`（**B1.5e 修订**） | 同上；新增 `documentaries` 词形（→ `Documentary`）与 `["Music","Musical"]` canonical group（`R-1`） | ✅ **B1.5e 已修订**（`b1-5c-aliases/v2`，sha256 **`ab8e07ddd773ad5e413eab9b6f4447e7442225f1399bb75f8feddb9870afc104`**；67 词形 → 22 目标 / 22 canonical key / 2 canonical group / 33 `unsupported`；`R-1` 是**召回扩大**（619 + 139）而非等价替换；报告 `docs/ai/reports/b1-5e-routing-gap-fixes.md`） |
| `aliases/person-normalization.json` | 导演名归一规则（`~`→空格、casefold、`X.Lastname`↔`First Last` 仅限姓同+首字母一致；禁止纯姓氏扩展） | ✅ **已创建、冻结并被 B1.5c 使用**（`b1-5c-person-normalization/v1`，sha256 **`06316859130167c644a4993fe6a869e21fcd5a4a88e92addb8aa91ef35e2dd98`**） |
| `aliases/title-aliases.json` | 中文片名 → `movie_id`（**冻结时为空**，C10）；条目只来自运行期目录校验通过的解析结果 | ✅ **已创建、冻结并被 B1.5c 使用**（`b1-5c-title-aliases/v1`，`entries: []`，sha256 **`98bfca9b6f17e112d25318212ad6aa3c886534f4e9be3617a228a198650bcbe4`**；B1.5c 实测 `alias_hits = 0`） |
| `golden/queries-heldout.b1-5c.json` | 30 条 held-out 查询（`H01`–`H30`；10 zh_zh / 10 zh_en / 10 en_en；含 2 条中文译名用例） | ✅ **已创建、冻结并被 B1.5c 使用**（`b1-5c-heldout/v1`，sha256 **`d471c57a3b27d93f499003573ad690b08580691e911fe5127e35b76cd191abe4`**；**第 1 次全量运行**） |
| `golden/query-routing-heldout.b1-5c.json` | 30 条 held-out 路由标注，`annotates.sha256` 绑定 held-out queries（不绑冻结的 `queries.b1-5.json`） | ✅ **已创建、冻结并被 B1.5c 使用**（`b1-5c-routing/v1`，sha256 **`5608dd4c774f09d5b8e9d1f0dd7bf99602539aac0474dc170b1648b393f34aba`**） |
| `reports/b1-5a-embedding-eval.md` | A 路线评测报告（实测数字） | ✅ **已完成（2026-11-09 实测，4 组合 × 21,087 卡 × 60 条）**；**D8 `recall@5` ≥ 80% 未达标（FAIL）**：`bge-m3` **0.4833（29/60）** / `qwen3-embedding:0.6b` **0.4167（25/60）** |
| `reports/b1-5b-tool-routing.md` | B 路线评测报告（实测数字） | ✅ **已完成（2026-11-19 实测 + 判分缺陷修复后重跑，75 例 × G0/G1/G2）**：G1 任务级 **62/75 = 82.7%**（**未达 ≥90% 门槛 → FAIL**，**且为同集开发结果，非 held-out 泛化估计**）、G0 **39/75 = 52.0%**、G2 **38/75 = 50.7%**（replay G0 + 服务端校验，`model_calls = 0`）、**G3 未测**；接地 75/75；相似/推荐执行器为评测 stand-in；不接受为 B-① 已交付的依据 |
| `reports/b1-5c-tool-routing-fixes.md` | B1.5c 评测层修复 + `G1-T` 查询时片名解析 + **held-out 30 条**重测报告（实测数字；**该 fixture 事后可见 → 非盲测**） | ✅ **已完成（2026-11-19，held-out 首次全量运行；结果性质 = provisional）**：**主门槛 held-out `G1-T` 30/30 = 100%（Wilson [88.6%, 100.0%]）≥ 27/30 → provisional PASS（post-fix regression on a seen fixture，非盲测；该 PASS 不作泛化证据）**；held-out `G1` baseline **28/30 = 93.3%**（不含中文解析，2 条中文用例必败）；held-out `G0` **14/30 = 46.7%**、`G2`（回放）**14/30 = 46.7%**；in-sample `G1` 前后对照 **62/75 → 67/75 = 89.3%**（**非门槛**）；解析 `triggered 2 / parse 2/2 / wrong_movie 0`（**n=2，非估计**）、冷跑 p50 156.1 ms / p95 488.3 ms、热跑 `model_calls = 0`；**`G3`/MCP 未测/未实现**；执行器与解析器均为 stand-in；**⚠️ held-out 在 stage 1c 可见并用于修规则（H18 改词、H06/H12/H18/H24/H28/H16 的 pattern/年份消歧）→ 30/30 不是独立盲测，不能作为“泛化 ≥90%”的证据；blind holdout（B1.5d）未做；issue #74 保持 OPEN**〔**2026-11-20 追加：B1.5d 已执行并证伪泛化（见下行），本行历史结论不改**〕 |
| `golden/queries-blind.b1-5d.json` | **B1.5d blind holdout**（30 条，`B01`–`B30`，`b1-5d-blind/v1`；含 2 条预声明已知缺口探针 `R-1`/`R-2`） | ✅ **已创建、冻结并被 B1.5d 使用**（sha256 **`21522516b57c8d514b233b45a71329c6e7cef335371ce7805e121058de41c694`**；冻结 `2026-11-20T08:47:04Z`，早于首次运行 `08:52:34Z`） |
| `golden/query-routing-blind.b1-5d.json` | 30 条 blind 路由标注，`annotates.sha256` 绑定上式（不绑 `queries.b1-5.json`） | ✅ **已创建、冻结并被 B1.5d 使用**（`b1-5d-blind-routing/v1`，sha256 **`556761b415c2f947e1aa96df75636a78d22f45b411a89dfdeaa96e82a0d43dbe`**） |
| `reports/b1-5d-blind-holdout.md` | B1.5d blind holdout 验证 `G1-T` 泛化（实测数字；**盲测，冻结先于首次运行**） | 🔴 **已完成（2026-11-20）**：**主门槛 `G1-T`（冷）25/30 = 83.3%（Wilson [66.4%, 92.7%]）< 27/30 → FAIL**；`G1` baseline **23/30 = 76.7%**；`/28` 去 CJK 23/28、`/28` 去探针 25/28（**均不得宣 PASS**）；路由 26/30；冷 `model_calls 2` / 热·回放 0；**5 条失败**：`B10` 越界未拒、`B22`=`R-1`、`B23`=`R-2`+抽取、`B26` similar 约束求交空集、`B27` `Documentary` 未抽取；**G0/G2/G3 未测、MCP 未实现**；**结论：B1.5c 的 30/30（非盲测）未泛化；#74 保持 OPEN，下一步 B1.5e（另一套新盲集）** |
| `reports/b1-5e-routing-gap-fixes.md` | B1.5e 评测层五个缺口修复 + `R-1`/`R-2` 落码报告（**in-sample / seen 回归证据，不是门槛**） | ✅ **已完成（2026-11-21，实现完成 / 待 PR）**：in-sample `G1` **67/75 → 70/75**（routing 73 → 74/75；similar 11/15 → 13/15、filter 19/20 → 20/20）；变绿 `Q34`/`Q48`/`Q53`/`Q54`、**唯一回归 `Q12`（主 agent 批准的例外：与 `Q34` 路由产物逐字节相同而标注相反）**、`Q16`/`Q35`/`Q36`/`Q55`/`Q56` 保持 ✅、`Q57` 仍 ❌（`OPEN-C3`）；`R-2` 最终规则 = **③b2**（恰好 2 类型才派生）；自测 **43 → 61** checks / 75 sentinels / 47 independence / 0 problem；4 个 checker 全绿；held-out B1.5c `G1` **28/30**（`H01`/`H16`）、B1.5d `G1` **28/30**（`B01`/`B14`）——**两者均仅作 seen 回归记录，不作门槛**；`schema_hash` 未变、无生产代码改动；**B1.5f 未生成/未冻结/未运行，不声称泛化**（*r12 补注：B1.5f 已于 2026-11-20 执行并 FAIL，见下行*） |
| `golden/queries-blind.b1-5f.json` | **B1.5f 新 blind holdout**（30 条，`C01`–`C30`，`b1-5f-blind/v1`；8 组预声明探针 `P-1`…`P-8` 覆盖 10/30 条；`P-1` 为 `R-1` union 口径 1980–1982 = 13 行） | ✅ **已创建、冻结并被 B1.5f 使用**（sha256 **`2e36bbf5ce03cba9a5e3eee297115ebfa99c9add1bee14bdcd8113941b6e121a`**，33,952 B；冻结 `2026-11-20T23:52:22Z`，早于首次运行 `23:54:53Z`） |
| `golden/query-routing-blind.b1-5f.json` | 30 条 blind 路由标注，`annotates.sha256` 绑定上式 | ✅ **已创建、冻结并被 B1.5f 使用**（`b1-5f-blind-routing/v1`，sha256 **`a74e383bbaf80e46d91469c426a7577662f4194e96059f441ee8f3b38363fb40`**，20,479 B） |
| `reports/b1-5f-new-blind-holdout.md` | B1.5f 新盲集验证 `G1-T` 泛化（实测数字；**先冻结后首跑 + 零规则改动**） | 🔴 **已完成（2026-11-20）——FAIL**：**主门槛 `G1-T`（冷）24/30 = 80.0%（Wilson [62.7%, 90.5%]）< 27/30 → FAIL**；`G1` baseline **23/30 = 76.7%**；`/28` 非CJK **23/28**、`/28` 去 `P-1`/`P-2` **22/28**、`/27` **22/27**（**均不得宣 PASS**）；路由 24/30；冷 `model_calls 2`（`C11` 成功、`C01` 候选 `Fly Away High` 被目录拒绝）/ 热·回放 0 且逐例一致；`wrong_movie 0`、p50 208.4 ms / p95 210.1 ms（n=2）；**6 条失败**：`C01` 译名幻觉、`C05`/`C17` 中文“喜欢”未触发 seed 抽取、`C12`/`C16` **B1.5e `F-2` title guard 回归**、`C18` 预声明失败但未真正行使 `Q12` 语义；`R-1` union 13 行实测（top-5 含 `RMY15`）、`R-2` ③b2 边界成立；**零规则/别名/契约/阈值改动**、`check_blind_holdout.py` byte-identical；**结论：B1.5e 未泛化；B1.5f 数字冻结；下一步 B1.5g + 新盲集 B1.5h；#74 保持 OPEN、#81 报告完成/PR 待建；B-① 未开始**（*r13 补注：2026-12-10 已追加根因勘误——`C12`/`C16` 拒绝点为 last-resort 首词守卫、`C17` 亦为 B1.5e 回归（共 3 条）、`Western Union` 为 1941；数字/判定不改*） |
| `reports/b1-5g-routing-regression-fixes.md` | B1.5g 路由回归（`C12`/`C16`/`C17`）与中文 seed 缺口（`C05`/`C18`）修复报告（**seen-regression only / not a gate result**） | ✅ **已完成（2026-12-10，已实施 / 审查通过 / 待提交）**：只改 `tool_eval.py`（+249/−20，`2b1c040e…946e2`）；自测 **61 → 75** checks / 0 problem、独立性 H ∪ B ∪ C **72** utterances / 0；5 checker 日志逐字节相同；`G1` in-sample **70/75**、held-out **28/30**、B1.5d **28/30**（JSON 改前改后逐字节相同）；路由 diff 214 → 239 条目、变化仅 `C05`/`C12`/`C16`/`C17`/`C18`；诊断（seen / diagnostic, not evidence）`G1` C 23 → 27/30、`G1-T` 回放 24 → 28/30（0 调用）；`C01` 未修（已知缺口）、`C18` 按 `Q12` 语义设计性失败（首个 2 类型空派生池）；**不声称门槛，门槛待 B1.5h**；issue #84 |

> **本目录不存放**：开发文档语料、`docs/**` 的任何切分/索引、密钥、端点地址。**开发文档不是用户语料**（用户已批准 D-1/D-5）。

---

## 2. 三个 fingerprint 的算法（B-6）

任何进入决策的数字都必须带下列 fingerprint。**算法在此固定，实现脚本必须逐字照做**；改变算法即等于改变口径 → 必须 bump 对应版本号并在报告中说明"与历史数字不可比"。

### 2.1 `template_hash`（卡片模板）

```
template_hash = sha256( utf8( card_version + "|" + template_id + "|" + template_literal + "|" + field_order + "|" + null_placeholder ) )
```

| 参数 | 取值来源 | 例 |
| --- | --- | --- |
| `card_version` | `movie-cards.md` §2 的版本号 | `movie-card/v1` |
| `template_id` | 模板 ID | `zh-full` / `en-short` / `pipe-full` |
| `template_literal` | §2.1 的**字面模板串**（保留 `{placeholder}` 原样，不做任何变量替换） | `电影《{title}》（{year}）导演 {director}；…` |
| `field_order` | 占位符**出现顺序**，逗号连接 | `title,year,director,genres,stars,rating` |
| `null_placeholder` | 缺失评分时的字面替代 token | `评分 暂无`（zh）/ `Rating: N/A`（en） |

- 一个模板一个 `template_hash`；报告按 `(template_id, template_hash)` 成对记录。
- 卡片**文本内容**不入 hash（那是 `db_snapshot_hash` 的职责）；本 hash 只锁"模板定义"。

### 2.2 `db_snapshot_hash`（数据快照）

规范化导出（**导出 SQL 与规范化规则冻结为 `snapshot_export_version = 1`**，脚本必须内含该 SQL）：

```sql
SELECT m.id, m.title, m.year, m.director,
       (SELECT GROUP_CONCAT(DISTINCT g.name ORDER BY g.name)
          FROM genres_in_movies gm JOIN genres g ON g.id = gm.genre_id
         WHERE gm.movie_id = m.id) AS genres_sorted,
       (SELECT GROUP_CONCAT(s.name ORDER BY s.name)
          FROM (SELECT st.name
                  FROM stars_in_movies sm
                  JOIN stars st ON st.id = sm.star_id
                 WHERE sm.movie_id = m.id
                 ORDER BY st.name
                 LIMIT 3) s) AS stars3_sorted,
       r.rating
  FROM movies m LEFT JOIN ratings r ON r.movie_id = m.id
 ORDER BY m.id;
```

- **SQL 有效性已实测（2026-11-09，3307）**：整条导出 SQL 可执行；样例行 `AA1`（`genres_sorted` = `NULL`、`stars3_sorted` = `NULL`、`rating` = `NULL`）、`AA13`（`Comedy` / `David Tree,Esme Percy,Everley Gregg` / `NULL`）、`tt0094859`（`Comedy` / `Allan Arbus,Allen Garfield,Ed Lauter` / `7.9`）。
- **必须使用本版的子查询**：`stars_in_movies` 只有 `(star_id, movie_id)` 两列，**没有**出演数字段；旧草案里的 `ORDER BY sm.star_movie_count DESC` 会直接报 `ERROR 1054 Unknown column`。

逐行规范化（`\u001f` = U+001F）：

```
row = id \u001f title \u001f year \u001f director \u001f genres_sorted \u001f stars3_sorted \u001f rating
rating: 缺失写 NULL；存在则保留一位小数（如 7.9）
row_hash = sha256(utf8(row)).hexdigest()
db_snapshot_hash = sha256(utf8(join(sorted(row_hash), "\n"))).hexdigest()
```

同时记录（可读、便于人核对）：`row_count`、`year_min`、`year_max`、`genre_rows`、`genre_distinct_names`、`movies_without_rating`、`ratings_covered_from_year`。

- 说明：`stars3_sorted` 取的是**按 `name` 字典序最小的 3 位主演**（内层 `ORDER BY st.name LIMIT 3`，外层再 `ORDER BY s.name` 保证输出稳定），**不**复刻业务侧“按出演数排序取前 3”的语义（那是卡片内容口径，见 `movie-cards.md` §1.1）；hash 只需要**稳定且可复现**，不需要与业务排序一致。若团队希望 hash 反映真实 top-3（业务口径），必须 bump `snapshot_export_version = 2` 并重算历史。
- `genres_sorted` 保留 `DISTINCT` + `ORDER BY g.name`；`rating` 缺失写 `NULL`、存在则保留一位小数——这两条与上面的 SQL/规范化规则**逐字对应**，实现脚本不得另行改写。
- **本快照的关键性质**（会影响结论解释）：21,087 部 / 196–2024 / `genres` 61 行 56 distinct / 13,082 部无评分 / **评分行只覆盖 2001 年及以后**（实测定界：`MIN(year)` among rated rows = **2001**；2000 年的 58 部与 196–2000 的 **11,975** 部**全部**无评分；8,005 部有评分）。

### 2.3 `schema_hash`（工具契约）

```
schema_hash = sha256( utf8( json.dumps(tools, sort_keys=True, separators=(",", ":"), ensure_ascii=False) ) )
```

- `tools` = `tool-schema.b1-5.json` 顶层的 `tools` 数组（不含 `$comment` / `db_snapshot` / `error_contract` 等元数据）。
- 当前记录值（**2026-11-19 计算，`contract_version = b1.5-tools/v3`**；v3 只把 `year` 类参数的 `maximum: 2024` 去掉、保留 `type: integer` + `minimum: 0`，见 §4 r7 行与 B1.5c 计划 §5.2）：

| 项 | 值 |
| --- | --- |
| `schema_hash` | `712c0e34c37b6de140c13fcc7d3de15e67ac1f131f2bb6e8751a4f5e4df3474a` |
| 整文件 `file_sha256` | `0ba15269de06172963f4513cc11a308c3684a5e10808d2ceb3289d525e9b1169` |
| 文件字节数 | 15,137 |
| 工具数 | 5（`search_movies_by_title` / `filter_movies` / `find_similar_movies` / `recommend_movies` / `get_movie_card`） |
| genre `enum` | **56 值，v3 未改动**（与 `SELECT DISTINCT name FROM genres` 一致） |

- **v3 的 year 形态**：`search_movies_by_title.year`、`filter_movies.year_from/year_to`、`recommend_movies.year_range.{from,to}` 均为 **`type: integer` + `minimum: 0`、无 `maximum`**。因此 **schema 边界 ≠ 覆盖边界**：schema 只查形状（非负整数），196–2024 的覆盖由服务端判定并返回 `OUT_OF_RANGE`（`INVALID_ARGUMENT` / `OUT_OF_RANGE` / `EMPTY_RESULT` 三态互斥且可达）。`db_snapshot.year_min/year_max` 仍是覆盖值 **196/2024**，`scripts/eval/check_schema.py` 同时断言这两个边界。
- **历史值（v2，B1.5b 使用）**：`schema_hash = 8e72f74120e43c5f4a40b1f8815d952d0bf029338a94e328047c60907fd8a567`、`file_sha256 = b54b0f28c4a086b01c64ff634dfbde87caa34688a975b3e74c1256f29b19f2c5`、14,225 B。v2 与 v3 **不可逐构比较**：`docs/ai/golden/query-routing.b1-5.json` 仍绑定 v2 的 `schema_contract`（冻结，不得改动），B1.5c 的新 routing 文件绑定 v3。

- **`required` / `anyOf` 的实际形态（2026-11-09 r2 复核，逐项验证）**：

| 工具 | `required` | 对象级 `anyOf` |
| --- | --- | --- |
| `search_movies_by_title` | `["query"]` | 无 |
| `filter_movies` | **空（故意不用 `required`）** | ✅ `genres` / `year_from` / `year_to` / `min_rating` **至少一个**（`tool-schema.b1-5.json` L80–101） |
| `find_similar_movies` | `["movie_id"]` | 无 |
| `recommend_movies` | **空（故意不用 `required`）** | ✅ `preferred_genres` / `year_range` / `min_rating` / `director` / `seed_movie_ids` **至少一个**（L246–272） |
| `get_movie_card` | `["movie_id"]` | 无 |

- 即：“至少一个筛选/偏好条件”由 **`anyOf`** 表达，而不是把 `required` 写成互斥项（写成 `required` 会强迫模型每次都填全部字段）。因此“**`required` / `anyOf` 显式**”是 B15b-1 的验收口径，**不是**“所有工具 `required` 非空”。
- **r2 未修改 `tool-schema.b1-5.json`**（`anyOf` 已在文件中）；当时的 `schema_hash` 是**复算确认**而非变更。
- **r3（2026-11-09，数据事实修正）改了 fixture 内两处描述性文本**（`db_snapshot.notes` 与 `filter_movies.min_rating.description` 的 2000→2001）→ `schema_hash` **由 `8eea424b…44cd` 变为 `8e72f741…a567`**（`tools[]` 的文本参与 hash；`db_snapshot.ratings_covered_from_year` 本身不影响 hash）。按 §3 规则 1 已 **bump `contract_version` v1 → v2**；没有任何评测/报告使用过 v1 的 hash，故“与上一版不可比”无实际影响，但**报告引用时必须用 v2 的 hash**。

- **A 路线（B1.5a）不使用工具** → 其报告必须写 `schema_hash = N/A`（显式写 N/A，不得留空）。
- **B1.5a 已完成（2026-11-09）**：报告 = `reports/b1-5a-embedding-eval.md`；`schema_hash = N/A` 已按本节要求显式写出；其余 fingerprint 实测值见 `docs/architecture/movie-cards.md` §6（`template_hash` `c5990dc4…`/`bc3bcce6…`、`db_snapshot_hash` `8b16c047…`）与本文件 §2.2。**D8 判定：两个候选均 FAIL**（0.4833 / 0.4167，阈值未调整、分母未更换）。
- 生产实现后以 `@Tool`/`@ToolParam` 生成的 schema 为真值；必须加一致性测试断言"注解生成的 schema ≡ 本 fixture 的语义"，不一致时以代码为准并同步修订本文件 + bump `contract_version`。

---

## 3. 维护规则

1. 改 `tool-schema.b1-5.json` → bump `contract_version`、重算 `schema_hash` 与 `file_sha256`、更新本文件 §2.3 表、在报告注明"与上一版不可比"。
2. 改金标准集内容 → bump `golden_version` 并重算文件 SHA-256（写入报告）。
3. 改导出 SQL 或规范化规则 → bump `snapshot_export_version` 并说明历史数字不可比。
4. 本目录**不得**加入第三方依赖、端点地址、密钥或开发文档内容。

---

## 4. 修订记录

| 日期 | 版本 | 变更 | 是否改变 `schema_hash` |
| --- | --- | --- | --- |
| 2026-11-09 | r1 | 创建：三个 fingerprint 算法、工具 schema fixture、当前 hash 值 | 初版 |
| 2026-11-09 | **r2** | ① `db_snapshot_hash` 的 `stars3_sorted` 子查询改为**可执行版**（原 `sm.star_movie_count` 列不存在，实跑报 `ERROR 1054`），并在 3307 上实测整条 SQL（样例 `AA1`/`AA13`/`tt0094859`）；② 明确 `stars3_sorted` = 按 `name` 字典序前 3（不复刻业务 top-3），`genres_sorted` 仍为 `DISTINCT`+`ORDER BY`，`rating` 缺失 `NULL`/一位小数，`snapshot_export_version` 仍为 `1`；③ §2.3 增加 `required` / `anyOf` 逐工具表（`filter_movies`/`recommend_movies` 的“至少一个条件”由 `anyOf` 表达） | **否**（`anyOf` 本已在 fixture 中，复算 `schema_hash` 与 `file_sha256` 均与记录一致） |
| 2026-11-09 | **r3** | 数据事实修正：评分覆盖起点 **2000 → 2001**（实测 `MIN(year)` among rated = 2001；2000 年 58 部全无评分）。改动 `tool-schema.b1-5.json` 的 `db_snapshot.ratings_covered_from_year` 与两处描述文本；bump `contract_version` **v1 → v2**；重算 hash | **是**（`8eea424b…44cd` → `8e72f741…a567`；`file_sha256` → `b54b0f28…f2c5`，14,225 B） |
| 2026-11-09 | **r4** | 按 B1.5a 实测报告回填：① 修正金标准集 sha256 误写（`0c2f4c5e…eacf` → 实际 `0c2f4c5e2eed33333b804487ddb9473f9fb25362c4271cb7ba5c1d3ac22be079`）；② §1 状态表把 `golden/queries`、`golden/negative`、`reports/b1-5a-embedding-eval.md` 标为**已完成/已使用**；③ 记录报告结论 **D8 FAIL**（`bge-m3` 0.4833 / `qwen3` 0.4167）与 `schema_hash=N/A` 已显式写出 | **否**（未改 `tool-schema.b1-5.json`） |
| 2026-12-10 | **r13** | **B1.5g 实施回填 + 报告索引**：§1 新增 `reports/b1-5g-routing-regression-fixes.md` 行（seen-regression only / not a gate result）；b1-5f 报告行追加 r13 勘误补注；关联计划增 B1.5g；`last_updated` 增 r13。**未改任何 fixture / 别名 / 契约 / checker** | **否**（`schema_hash` 仍为 `712c0e34…474a`） |
| 2026-11-20 | **r12** | **B1.5f 新盲集实测回填 + 报告索引**：§1 新增 `golden/queries-blind.b1-5f.json`、`golden/query-routing-blind.b1-5f.json` 与 `reports/b1-5f-new-blind-holdout.md` 三行；**主门槛 `G1-T`（冷）24/30 = 80.0%（Wilson [62.7%, 90.5%]）< 27/30 → FAIL**，`G1` **23/30 = 76.7%**，`/28` 非CJK 23/28、`/28` 去 `P-1`/`P-2` 22/28、`/27` 22/27（均不得宣 PASS），热/回放 24/30 且逐例一致；**6 条失败** `C01`/`C05`/`C12`/`C16`/`C17`/`C18`（含 **B1.5e title guard 回归** `C12`/`C16`、中文“喜欢”未触发 seed 抽取 `C05`/`C17`）；冻结 `23:52:22Z` < 首次运行 `23:54:53Z`；**未改任何规则/别名/契约/阈值/分母/fixture**（`tool_eval.py` 对 `7915fcd` 空 diff、`schema_hash 712c0e34…474a` 未变、`check_blind_holdout.py` = `8259cc8d…7caf`）；**B1.5e / B1.5d 历史结论不改**；#74 保持 OPEN、#81 报告完成 / PR 待建；下一步 **B1.5g + 新盲集 B1.5h** | **否**（未改 `tool-schema.b1-5.json`，`schema_hash` 仍为 `712c0e34…474a`） |
| 2026-11-20 | **r10** | **B1.5d blind holdout 实测回填 + 报告索引**：新增 `reports/b1-5d-blind-holdout.md`（**FAIL**）与两个 blind fixture 索引行；**主门槛 `G1-T`（冷）25/30 = 83.3%（Wilson [66.4%, 92.7%]）< 27/30 → FAIL**，`G1` baseline **23/30 = 76.7%**，`/28` 去 CJK 23/28、`/28` 去探针 25/28（均不得宣 PASS），路由 26/30、冷 `model_calls 2` / 热·回放 0；冻结 `08:47:04Z` < 首次运行 `08:52:34Z`；**结论 = B1.5c 的 30/30 是 seen fixture，未泛化**（B1.5c 行仅追加链接，历史结论不改）；**#74 保持 OPEN**，下一步 **B1.5e**（修复 + 另一套新盲集）；**未改任何 fixture / 别名 / 契约 / 阈值 / `schema_hash`** | **否**（未改 `tool-schema.b1-5.json`，`schema_hash` 仍为 `712c0e34…474a`） |
| 2026-11-19 | **r9** | **B1.5c 结果状态更正：`PASS` → `provisional PASS`（非盲测）**：held-out 30 条在 stage 1c 中**可见并被用于修规则**（H18 查询文本改为“惊悚片”；H06/H12/H18/H24/H28/H16 的通用 pattern / 年份消歧在看过该 fixture 后补），故 `G1-T` **30/30 = 100%** 是 **post-fix regression on a seen fixture**，**不是独立盲测、不是泛化估计**（Wilson 下界 88.6% < 90%；`G1` baseline 28/30 = 93.3% 同样受影响；`G1-T` 净增量只有 2 条中文用例，n=2 不能估计中文解析能力）。同轮数字：`G0` **14/30 = 46.7%**、`G2`（回放）**14/30 = 46.7%**、in-sample `G1` **62/75 → 67/75 = 89.3%**（路由 73/75 = 97.3%，**非门槛**）、`G3`/MCP 未测/未实现、执行器与解析器均为 **stand-in**。**要声称泛化 ≥90% 必须另建 blind holdout（B1.5d，未做）并重跑**；**issue #74 保持 OPEN**，不声称已泛化/已交付 | **否**（未改 `tool-schema.b1-5.json`，`schema_hash` 仍为 `712c0e34…474a`） |
| 2026-11-19 | **r8** | **B1.5c held-out 首次全量实测回填**：新增 `reports/b1-5c-tool-routing-fixes.md`（实测完成）并记录 **held-out `G1-T` 30/30（r9 更正为 provisional PASS：post-fix、非盲测）**、`G1` baseline 28/30、`G0`/`G2` 14/30、in-sample `G1` 62/75 → 67/75、解析指标 n=2；aliases ×3 与 held-out ×2 fixture 由“待主 agent 审核”改为**已创建、冻结并被 B1.5c 使用**（附 sha256）；未改任何 fixture / `schema_hash` / 阈值 / 分母 | **否**（未改 `tool-schema.b1-5.json`，`schema_hash` 仍为 `712c0e34…474a`） |
| 2026-11-19 | **r7** | **B1.5c 契约修正（year 边界）**：`search_movies_by_title.year`、`filter_movies.year_from/year_to`、`recommend_movies.year_range.{from,to}` 删除 `maximum: 2024`，保留 `type: integer` + `minimum: 0`（schema 只查形状，196–2024 覆盖由服务端返回 `OUT_OF_RANGE`）；bump `contract_version` **v2 → v3**；重算 `schema_hash` 与 `file_sha256`；**genre enum 56 值未改**；新增 `docs/ai/aliases/*.json`（类型/人名/空的中文片名表）与 held-out fixture 绑定 v3 | **是**（`8e72f741…a567` → `712c0e34…474a`；`file_sha256` → `0ba15269…1169`，15,137 B） |
| 2026-11-19 | **r6** | B1.5b **判分缺陷修复 + 重跑**：`scripts/eval/tool_eval.py` 的 `build_cases()` query 分支原将 `acceptable_movie_ids` 写死为 `[]`（60 条 query 的 `acceptable_hit` 恒为 `None`，任务级判定从不检查 golden 可接受集合）；改为按 `query_id` 读取并缺集合即报错，重跑 G0/G1/G2 → **G1 62/75 = 82.7% FAIL**（原 92.0% PASS 作废）、G0 52.0%、G2 50.7%；三条 fixture 与 `schema_hash` 未变；报告补齐 stand-in、结果约束判分循环、澄清仅验形态三项披露 | **否**（未改 `tool-schema.b1-5.json`，`schema_hash` 仍为 `8e72f741…a567`） |
| 2026-11-19 | **r5** | 按 B1.5b 实测报告回填：① §1 状态表把 `golden/tool-cases.b1-5.json`、`golden/query-routing.b1-5.json` 标为**已创建、冻结并被 B1.5b 使用**（附 sha256），`reports/b1-5b-tool-routing.md` 标为**实测完成**并记录 G1 ~~**92.0%**~~ **（旧值，已作废：实际 62/75 = 82.7% FAIL，见 r6）** / G0 52.0% / G2 50.7%、G3 未测；② 明确 G1 是**同集开发结果**（同一 75 条 fixture 上调优），不可作为 held-out 泛化估计或“B-① 已交付”的依据 | **否**（未改 `tool-schema.b1-5.json`，`schema_hash` 仍为 `8e72f741…a567`） |
