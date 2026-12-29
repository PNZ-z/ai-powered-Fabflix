# B1.5g — 路由回归与中文 seed 缺口修复（**seen-regression only / not a gate result**）

> **⚠️ seen-regression only / not a gate result.** 本报告中的所有数字都是 **seen 回归证据**：in-sample、held-out B1.5c、B1.5d 都早已 seen；B1.5f 的 `C01`–`C30` 自其失败用于本次改规则起也已 seen，因此对它的运行一律标为 **"seen / diagnostic, not evidence"**。**本报告不测量、不声称 `G1-T` ≥ 27/30 门槛**，不声称泛化、生产可用或 B-① 可开始。门槛只能由后继工作流 **B1.5h（全新盲集、一次冷跑）** 回答。
>
> | 元数据 | 值 |
> | --- | --- |
> | 所属 | issue [#84](https://github.com/PNZ-z/ai-powered-Fabflix/issues/84)（`Refs #74`；**#74 保持 OPEN**）；计划 `docs/plans/b1-5g-routing-regression-fixes.md`（r6） |
> | `last_updated` | 2026-12-10（首版；实施 + 三路 review + 修复之后） |
> | 分支 / 提交 / PR | `codex/b1-5g-routing-regression-fixes`（自 `origin/main` @ `470dd95`）；**提交：待提交；PR：待建**（未确认） |
> | 文档版本 | r3（2026-12-10：r2 = 回放传参与改前基线裁定，§5；r3 = LAN 演示页回填，§7） |
> | 唯一源码改动 | `scripts/eval/tool_eval.py`：`git diff --stat` = **+249 / −20**；改前 SHA-256 `991db086…af04`（HEAD），改后 `2b1c040e8d7804cc9e4553bb4c1c7f87d2e32764be013f7df2386f75308946e2`；LF |
> | 环境 | Windows 开发机；Docker `fabflix-mysql`（`127.0.0.1:3307`，`moviedb`，快照 `8b16c047…f925`，21,087 部；需先启动 Docker Desktop，此外无环境偏离）；**零模型调用**（所有运行 `model_calls = 0`） |
> | 契约 / 指纹 | `schema_hash 712c0e34…474a`（所有运行产物一致）；resolver `prompt_id b1-5c-title-resolver/v1`、`prompt_sha256 8d6d9e4f…f041`（未变）；别名表 `alias_entries = 0` |
> | 产物 | `.pi/artifacts/b1-5g/`（不入库）；SHA-256 清单 `SHA256SUMS.txt`，见附录 B |

---

## 0. 结论（全部为 seen 回归）

1. **B1.5f 暴露的 3 条 B1.5e 回归（`C12`/`C16`/`C17`）与 `C05` 的中文 seed 缺口已在路由层修复**：诊断运行中这 4 条由失败变为通过（seen / diagnostic, not evidence）。
2. **`C18` 现在真正行使 `Q12` 语义并按设计失败**：抽到 seed `AK90`（`That Hamilton Woman`，`{Biography, Romance}`，1941），③b2 派生 `{Biography, Romance} × 1940–1949` → **候选池为空（`EMPTY_RESULT`）**。这是**首次观测到"恰好 2 类型种子的派生池为空"**——即 B1.5e 计划里一直缺实测的 `A12` / `RK-5` 形态（"空池不回退"首次有了实测记录；行为符合 `OD-1`，未改）。
3. **`C01` 未修**（`D-1` 选项 A，已知缺口：中文译名幻觉）。
4. **回归闸门全部成立**：in-sample / held-out / B1.5d 三套 `G1` 的运行 JSON **改前改后逐字节相同**；5 个 checker 日志逐字节相同；全量路由 diff 只在预声明集合 `{C05, C12, C16, C17, C18}` 内变化。
5. **自测 61 → 75 checks / 0 problem**；独立性检查扩展到 H ∪ B ∪ C，72 条 utterance / 0 problem。

---

## 1. 改了什么（`scripts/eval/tool_eval.py`）

| 项 | 实际实现 | 计划对应 |
| --- | --- | --- |
| `G-1` 双向首词类型守卫 | last-resort 分支改用 `latin_run_is_title`：整段是类型名 → 拒；首词是请求词（`TITLE_STOPWORDS`）→ 拒；首词是类型名时只有 `genre_led_title` 为真才接受——≥ 2 token、第 2 token 大写起始、第 2 token 不在 `GENERIC_TITLE_NOUNS = {movie, movies, film, films}`，且**其后 token 必须大写起始或属 `FUNCTION_WORDS`**。新增 `GENRE_TARGET_WORDS`（canonical 类型名），`GENRE_TITLE_WORDS` 由其派生（行为不变，F7） | `D-2`/`D-14`；后续 token 规则**严于** `D-14` 最低要求（允许的调整，见 §5） |
| `G-2` `喜欢 <Latin title>` | `PREFERENCE_TITLE_PATTERN = 喜欢\s*EN_TITLE_RUN`，**无 IGNORECASE**；位置 = `TITLE_PATTERNS` 循环之后、last-resort 之前；否定 = `PREFERENCE_NEGATION = 不.{0,2}$`（`喜欢` 前 0–2 字内出现 `不` 即否定，F3） | `D-3`/`D-16`/`D-17`/`D-18`；否定式偏离 `D-18` 字面（已批准，§5） |
| 名字守卫 | `PERSON_WORK_TAIL = \s*(?:的\s*(?:片|电影|作品)|拍|演)`：run 后紧跟即拒（`D-16` 方案 (b)） | `D-16` |
| 触发词的类型守卫 | `triggered_title` 额外拒绝 `normalized(value) ∈ GENRE_TITLE_WORDS`（含别名键，如 `Film Noir`）；**只作用于触发词路径**，last-resort 不受影响（F4） | review 新增（已批准，§5） |
| `G-3` `跟 <Latin title> 相似|类似` | `LIKENESS_TITLE_PATTERN = 跟\s*EN_TITLE_RUN\s*(?:相似|类似)`；不含 `和`/`与`；名字尾巴检查在此路径上不可达（模式要求 run 后紧跟 `相似|类似`），为统一守卫而保留 | `D-4`/`D-12`；R2-5 |
| similar 信号限定 | `extract_title_with_source` 返回 `(title, source)`，`source ∈ {pattern, preference, likeness, last_resort}`；只有 `preference` 改变路由（`similar = SIMILAR_MARKERS 命中 or source == "preference"`）；`extract_title` 保持 `str | None` | `D-18`；r3 advisory |
| 独立性检查 | `check_self_test_independence` 比对 H（B1.5c held-out）∪ B（B1.5d）∪ C（B1.5f）；B/C 路径在 `tool_eval.py` 本地定义（`BLIND_B15D_QUERIES_PATH`、`BLIND_B15F_QUERIES_PATH`），不 import `check_blind_holdout*`；输出标签改为 "vs the held-out B1.5c, blind B1.5d and blind B1.5f queries" | `D-7` |
| 自测 | 新增 **25** 条样本（r1 15 + review 修复 10）与 **14** 条 semantics 断言；不复用 C 种子片名（使用 Mystery Train、Horror Express、Tootsie、Gattaca、The Third Man、The Lost Weekend、Amadeus、Ladyhawke、The Great Escape 等目录片名） | `G-4`/`D-8` |

---

## 2. 回归证据（改前 vs 改后，全部 0 模型调用）

### 2.1 自测与 checker

| 项 | 改前（`main`） | r1 | **改后（r2，最终）** |
| --- | --- | --- | --- |
| `--self-test` semantics | 61 checks / 0 problem | 68 / 0 | **75 / 0** |
| 独立性 utterances | 47（只比 H） | 62（H ∪ B ∪ C） | **72（H ∪ B ∪ C）/ 0 problem** |
| annotation sentinel | 75 / 0 | 75 / 0 | 75 / 0 |
| resolver pipeline | 0 problem | 0 problem | 0 problem |
| `check_schema` / `check_golden` / `check_heldout` / `check_blind_holdout` / `check_blind_holdout_b15f` | exit 0 | 日志逐字节相同 | **日志逐字节相同**（SHA 见附录 B） |

### 2.2 `G1`（确定性路由，seen 回归）

| 集合 | 改前 | 改后 | 失败集 | 运行 JSON |
| --- | --- | --- | --- | --- |
| in-sample（75） | 70/75 | **70/75** | `Q12`、`Q21`、`Q22`、`Q23`、`Q57`（不变） | **逐字节相同**（`9c250dd7…7117`） |
| held-out B1.5c（30） | 28/30 | **28/30** | `H01`、`H16`（不变） | **逐字节相同**（`7329cd37…149f`） |
| B1.5d（30） | 28/30 | **28/30** | `B01`、`B14`（不变） | **逐字节相同**（`6a9d57d9…ab90`） |

`B15e-7b` similar 闸门：in-sample 运行 JSON 逐字节相同 ⇒ `Q16`/`Q35`/`Q36`/`Q55`/`Q56`、`Q34`/`Q53`/`Q54` 保持 ✅，`Q12` 仍为唯一获批回归，**无第二条 similar 回归**。

### 2.3 全量路由 diff（`B15g-14`）

- 范围：Q/T/H/B/C/N 共 170 条 fixture 文本 + 全部 `SELF_TEST_SAMPLES`；比较 `action`、`tool_calls`、`follow_up`、`seed_title`、`result_constraints`。
- 条目数 **214 → 239**（+25 = 新增自测样本，均为新增项，无缺失）。
- **变化集合 = `{C05, C12, C16, C17, C18}`**，`outside_allowed = []`；`route_diff.py routes-before.json routes-after-r2.json C05,C12,C16,C17,C18` 退出码 0（主 agent 独立复核）。

| 用例 | 改前路由 | 改后路由 |
| --- | --- | --- |
| `C05` | `filter_movies{Fantasy, 1993–1995}` | `search_movies_by_title("Jumanji")` → `find_similar_movies`，约束 `{Fantasy, 1993–1995}` |
| `C12` | `filter_movies{Western}` | `search_movies_by_title("Western Union")` |
| `C16` | `filter_movies{War, Adventure, 1983–1984}` | `search_movies_by_title("War Games")` → `find_similar_movies`，约束 `{Adventure, 1983–1984}` |
| `C17` | `filter_movies{Fantasy, 1986–1988}` | `search_movies_by_title("Willow")` → `find_similar_movies`，约束 `{Fantasy, 1986–1988}` |
| `C18` | `clarify` | `search_movies_by_title("That Hamilton Woman")` → `find_similar_movies`，约束 `{}`（③b2 再派生） |

---

## 3. `C01`–`C30` 诊断（**seen / diagnostic, not evidence**）

> **seen / diagnostic, not evidence.** 这 30 条的失败直接驱动了本次改动，下列数字**不是**修复率，**不得**与 B1.5f 的 24/30 作"提升"比较，也**不得**用于任何门槛表述。

| 运行 | 改前 | 改后 | 改后失败 | 模型调用 |
| --- | --- | --- | --- | --- |
| `G1`（无 resolver） | 23/30（`C01`、`C05`、`C11`、`C12`、`C16`、`C17`、`C18`） | 27/30 | `C01`、`C11`（`G1` 无中文解析）、`C18` | 0 |
| `G1-T` 回放（B1.5f 缓存） | 24/30（冻结的 B1.5f 回放；作为改前基线已获主 agent 接受：`git log --oneline 8cabb2d..HEAD -- scripts/eval/tool_eval.py` 为空） | 28/30 | `C01`、`C18` | **0**；无 replay-miss；`cache_hits = 2` |

- 回放缓存 `.pi/artifacts/b1-5f-eval/resolver-cache.json` SHA-256 = `14c1a9cb…48d5`，与 B1.5f 报告附录 B 记录一致（未被改写）。回放产物记录 `replay_resolver = .pi/artifacts/b1-5f-eval/resolver-cache.json`、`cache_state_at_load = replay`、`cache_path = .pi/artifacts/b1-5c-resolver-cache.json`（工具默认值）。
- 逐例摘要见附录 A。

---

## 4. 已知行为与限制（未改，如实记录）

| # | 行为 / 限制 | 来源 |
| --- | --- | --- |
| L-1 | `G-1`：第 2 token 小写的类型开头片名仍被拒（`War of the Worlds` 型） | `D-14` |
| L-2 | `G-1`：类型开头片名后跟英文尾巴不裁剪 → 整段不满足 Title-Case 规则而返回 `None`（如 `Find Horror Express from 1972`） | `D-14` |
| L-3 | 只尝试第一个 `喜欢`/`跟` 触发匹配：`喜欢 Fellini 的片，也喜欢 Gattaca` → `None` | R1-3 |
| L-4 | `喜欢` 触发在 last-resort 之前：`查一下 Gattaca，我喜欢 Tootsie` 以 Tootsie 为 seed（按批准的位置） | R1-4 |
| L-5 | `主演` 不被 `演` 尾巴覆盖的形态、`喜欢 <person>，推荐…` 会以人名为 seed；`喜欢 X 的片子` 被拒（`RK-g13` 残余）；`喜欢《X》` 是普通片名查询（不在本次范围） | R1-5 |
| L-6 | `跟` 路径上的名字尾巴检查不可达（模式要求 run 后紧跟 `相似|类似`），为统一守卫保留 | R2-5 |
| L-7 | `extract_title_with_source` 的部分 source 标签（`pattern`、`likeness`、`last_resort`）目前不影响路由，作为文档保留 | R3 N-2 |
| L-8 | **`RK-g14`（用户接受，`D-19`）**：`跟 <Name> 相似` 中人名会成为 seed（自测 `limitation RK-g14` 记录当前行为：`跟 Billy Wilder 相似的作品` → seed `Billy Wilder`） | `D-19` |
| L-9 | `RK-g13` 残余：片名后合法地紧跟 `的片`/`的电影`/`拍`/`演` 的句式被拒 | `D-16` |
| L-10 | `C01` 型中文译名幻觉无回退路径 | `D-1` |
| L-11 | `C18`/`Q12` 形态（同导演标注 + 2 类型种子 + 零文本约束）按设计失败；`C18` 的派生池为空（首个空池实测） | `D-4`、B1.5e `OD-1` |

---

## 5. 与计划的偏离（均已批准）

| 偏离 | 计划 | 实际 | 批准 |
| --- | --- | --- | --- |
| F3 否定范围 | `D-18` 字面 `(?<!不)喜欢` | `不` 出现在 `喜欢` 前 0–2 字内即否定（覆盖 `不太喜欢`、`不是很喜欢`；`说不出原因，但很喜欢 Ladyhawke` 仍为 seed） | 主 agent（review 裁定 F3） |
| F4 触发词类型守卫 | 未计划 | 触发词路径额外拒绝整段为类型词/别名键（`喜欢 Film Noir 片`、`喜欢 Horror 片`）；last-resort 不变 | 主 agent（review 裁定 F4） |
| `genre_led_title` 后续 token 规则 | `D-14` 最低：≥ 2 token、第 2 token 大写、非通用名词 | 另要求第 3 个起的 token 大写或属 `FUNCTION_WORDS`（更严） | `D-14` 允许的调整（review 裁定要求如实报告） |
| `D-13` 回放传参 | 计划写"显式 `--resolver-cache`" | 实际 `--replay-resolver .pi/artifacts/b1-5f-eval/resolver-cache.json`（只读回放；产物 `replay_resolver` 字段，`cache_path` 显示工具默认值） | **已解决：主 agent 2026-12-10 批准为轻微偏离（仅传参方式，对结果无影响）**。证据：默认缓存 `.pi/artifacts/b1-5c-resolver-cache.json` 未被写入（mtime 2026-11-19 22:03:44 -08:00，SHA-256 `7f88929a…84a2`）；B1.5f 缓存 SHA 不变；0 调用、无 miss。命令记录于 worker 报告与计划，未写入 `run_suite.sh`（可接受） |

---

## 6. 未运行 / 不声称

- **未运行**：`G1-T` 冷跑与热跑、`G0`、`G2`、`G3`、MCP、任何 Ollama 调用、`mvn`、前端构建/测试（均未触及或不需要）。
- **不声称**：门槛结果、泛化、生产可用、B-① 可开始、#74 可关闭；不声称 `C01`–`C30` 的诊断数字有证据意义。
- **下一步**：B1.5h——全新盲集 + 一次 `G1-T` 冷跑（排除基线需并入 `C01`–`C30`、C 种子片名与 B1.5g 自测文本/片名；标注者知道 B1.5g 的修复形态须披露）。

---

## 7. 局域网变更演示页（`B15g-13`）

- `demo/iterations/b1-5g/index.html`（新，15,798 B，SHA-256 `9e3dff56…4a2d`）+ `demo/index.html`（meta refresh → `iterations/b1-5g/`，B1.5f/B1.5e 保留为历史；+7/−5，SHA-256 `aadcd722…c03c0d`），worker 产出；主 agent 检查页面不含 DB/Ollama/IP/密码/密钥，唯一外链 = issue #84。
- 服务：`python -m http.server 4173 --bind 0.0.0.0 --directory demo`——**`D-9` 预案内的已批准偏离**（`scripts/demo/serve.sh` 未用：本机无 ruby，`python3` 为 Microsoft Store 占位；`serve.sh` 未改）。
- 主 agent 2026-12-10 从开发机局域网 IP `curl`：`http://192.168.87.59:4173/` → 200（2,309 B）；`http://192.168.87.59:4173/iterations/b1-5g/` → 200（15,798 B，标题 "B1.5g · 路由回归修复 · Fabflix"）。
- **未验证**：其它设备访问（Windows 防火墙 4173 入站规则 = 用户事项 `U-1`，agent 未操作）。页面是静态变更说明，**不是完整应用、不是门槛结果**。

---

## 附录 A — `C01`–`C30` 逐例摘要（**seen / diagnostic, not evidence**）

只列有变化或失败的用例；其余 23 条（`C02`–`C04`、`C06`–`C10`、`C13`–`C15`、`C19`–`C30`）改前改后均通过，路由未变（`B15g-14`）。

| 用例 | `G1` 改前 → 改后 | `G1-T` 回放 B1.5f → 本次 | 说明 |
| --- | --- | --- | --- |
| `C01` | ❌ → ❌ | ❌ → ❌ | 回放候选 `Fly Away High` 被目录拒绝 → clarify（`D-1` 已知缺口） |
| `C05` | ❌ → ✅ | ❌ → ✅ | `喜欢` 触发 → seed `Jumanji` + similar，5 行 |
| `C11` | ❌ → ❌ | ✅ → ✅ | `G1` 无中文解析；回放 `公民凯恩 → Citizen Kane`（`OW1`） |
| `C12` | ❌ → ✅ | ❌ → ✅ | `G-1` → `search_movies_by_title("Western Union")`，1 行 |
| `C16` | ❌ → ✅ | ❌ → ✅ | `G-1` → seed `War Games`，约束 `{Adventure, 1983–1984}`，5 行 |
| `C17` | ❌ → ✅ | ❌ → ✅ | `喜欢` 触发（marker `想看` 在片名之后）→ seed `Willow`，5 行 |
| `C18` | ❌ → ❌ | ❌ → ❌ | 由 `clarify` 变为 search + similar；seed `AK90`，③b2 派生 `{Biography, Romance} × 1940–1949` → `candidate_pool = 0`、`EMPTY_RESULT` |

## 附录 B — 产物 SHA-256（**seen / diagnostic, not evidence**；取自 `.pi/artifacts/b1-5g/SHA256SUMS.txt`）

| 产物 | SHA-256 |
| --- | --- |
| `scripts/eval/tool_eval.py`（改后） | `2b1c040e8d7804cc9e4553bb4c1c7f87d2e32764be013f7df2386f75308946e2` |
| `before-self-test.json` / `after-r2-self-test.json` | `bed351ee…5d72` / `7a8e737a5b419763217ddff09286d0d30bf1ff15c0a650a71c831f8f4e7aa4e4` |
| `{before,after-r2}-G1-insample.json`（相同） | `9c250dd77f947da5f22b8e89e453a8c994c300f226e91365f3b4517556475117` |
| `{before,after-r2}-G1-heldout.json`（相同） | `7329cd3755108b1c55a8bca4c5490bb7f61f954c4d1c006991621d8ae748149f` |
| `{before,after-r2}-G1-blind-b15d.json`（相同） | `6a9d57d9c9e80a27cbeab7effac050b6f855e25269f86e8247cea128f52dab90` |
| `before-G1-blind-b15f-C-diagnostic.json` | `272e4046f49d9fe0dced098fa1a800d533f418895d60dea46b74f14727f4f98c` |
| `after-r2-G1-blind-b15f-C-diagnostic.json` | `c1777f9be088ac17b7b2e1f2ee13c7a3d44c09b66c5f2c5085a685d797f42af0` |
| `after-r2-G1T-replay-C-diagnostic.json` | `769c86f915829d591e1dcc9e01e4f554fde9049af312a318d4ec2edb74635c07` |
| `{before,after-r2}-check_schema.log`（相同） | `30bfcc56fa448c806a353b438708fa85bd2be8f9ad7e6123a59038235ebbbc77` |
| `{before,after-r2}-check_golden.log`（相同） | `a1ffb97636f519bcc52a703b5bea2808cafa370598c61b622a4dfd4db782e1d9` |
| `{before,after-r2}-check_heldout.log`（相同） | `5eae410c82f7d1c10bb6ac35047a4a3f0696b374012e4d4f5bb0146aaa7401fa` |
| `{before,after-r2}-check_blind_holdout.log`（相同） | `3c93d5363fcddbbf9b8c06f42aae57ca1a9bd68e0cc98a47b9745e8b00e973fa` |
| `{before,after-r2}-check_blind_holdout_b15f.log`（相同） | `890a4fde33403551b338a2d459ed9c272067c666e948054aeb27ffdeedd49379` |
| `routes-before.json` / `routes-after-r2.json` | `fb7cecf8bbd46383c3231206cb933ab5eb5a2313c6cb79a370dac2a5d43fe38e` / `05cc97720e99990960916bd96140aacdeebf704ec937be5446415be93fa6032e` |
| `route-diff-after-r2.txt` | `90e3d21a11104e5f264e218cffa8ffd3506104807bf7c8ad6ef29d5007f7fef5` |
| `review-adjudication.md` | `579ac807d6532e012e0268d8086be557a3950342c63954fc97ee1385cb9d56e3` |
| `run_suite.sh` | `a3bf942345a55b4ce8ac68472c12a299dc627aeaa55d109985c2eab0d92fdcb1` |
| `.pi/artifacts/b1-5f-eval/resolver-cache.json`（回放缓存，未改） | `14c1a9cb05d1281462192d299186cee0ed3d4e3a26767a05ea606314ed2d48d5` |

复现：`bash .pi/artifacts/b1-5g/run_suite.sh <tag>`（自测、5 个 checker、4 套 `G1`、路由快照与 `B15g-14` diff；均 0 模型调用）。`G1-T` 回放命令（`--replay-resolver .pi/artifacts/b1-5f-eval/resolver-cache.json`）记录于 worker 报告与计划 §15，未写入该脚本（主 agent 认可，§5）。
