# 2026-12-10 · B1.5g（issue #84）— 路由回归与中文 seed 缺口修复（**seen 回归，不是门槛结果**）

| 项 | 值 |
| --- | --- |
| 工作流 | B1.5g：修 B1.5f 暴露的 3 条 B1.5e 回归（`C12`/`C16`/`C17`）与中文 seed 缺口（`C05`、`C18` 形态）；`C01` 按用户决定不修 |
| issue | [#84](https://github.com/PNZ-z/ai-powered-Fabflix/issues/84)（OPEN，milestone #3，无 labels，正文 `Refs #74`、无 closing keyword）；**#74 保持 OPEN** |
| 计划 / issue 文档 / 报告 | `docs/plans/b1-5g-routing-regression-fixes.md`（r6，§15 执行结果）、`docs/issues/issue-84-b1-5g-routing-regression-fixes.md`（r6）、`docs/ai/reports/b1-5g-routing-regression-fixes.md`（新建） |
| 流程 | scout → docs-writer r1 → oracle 评审（A1–A5、B1–B9）→ r2 → oracle 复审 → r3 → 用户批准并授权建 issue（r4，`U-4` 接受已知限制）→ #84 创建（r5）→ 单一 worker 实现 → 三路 review（无阻塞，F1–F10 采纳）→ 同一 worker 修复 → 全套回归重跑 → 本次文档回填（r6） |
| 分支 / 提交 | 分支 `codex/b1-5g-routing-regression-fixes`（自 `origin/main` @ `470dd95`）；**提交：待提交（未确认）** |
| PR | **PR 待建（未确认）** |
| LAN 演示页 | ✅ `http://192.168.87.59:4173/iterations/b1-5g/`（主 agent 2026-12-10 从开发机局域网 IP `curl` → 200，15,798 B；根 `/` → 200，2,309 B）；服务 = `python -m http.server 4173 --bind 0.0.0.0 --directory demo`（`D-9` 内已批准偏离）；**其它设备访问未验证**（防火墙 = 用户 `U-1`）；**演示站不是完整应用** |
| 实际验证（全部 0 模型调用） | `--self-test` **75 checks / 0 problem**（改前 61）；独立性 H ∪ B ∪ C **72** utterances / 0；5 个 checker 日志改前改后逐字节相同；`G1` in-sample 70/75、held-out 28/30、B1.5d 28/30（运行 JSON 逐字节相同）；全量路由 diff 变化仅 `{C05,C12,C16,C17,C18}`；诊断（seen / diagnostic, not evidence）`G1` C 23 → 27/30、`G1-T` 回放 24 → 28/30。证据 `.pi/artifacts/b1-5g/`（`SHA256SUMS.txt`）；主 agent 独立复核自测与路由 diff |
| 未运行 | `G1-T` 冷/热、`G0`、`G2`、`G3`、MCP、Ollama、`mvn`、前端 |

> 本文只记录实际发生的事；数字来自 `.pi/artifacts/b1-5g/` 产物与 `git diff`（docs-writer 实读）。

---

## 一、修改了哪些文件及潜在问题

### 1.1 源码（worker）

| 文件 | 实际改动 | 目的 |
| --- | --- | --- |
| `scripts/eval/tool_eval.py`（+249/−20；SHA-256 `991db086…af04` → `2b1c040e…946e2`） | 新增 `GENRE_TARGET_WORDS`（派生 `GENRE_TITLE_WORDS`）、`GENERIC_TITLE_NOUNS`、`PREFERENCE_TITLE_PATTERN`/`PREFERENCE_NEGATION`/`LIKENESS_TITLE_PATTERN`/`PERSON_WORK_TAIL`；新函数 `genre_led_title`、`latin_run_is_title`、`triggered_title`、`extract_title_with_source`（`extract_title` 包装它、签名不变）；`route_deterministically` 仅当 `喜欢` 触发产出 title 时视为 similar；`check_self_test_independence` 比对 H ∪ B ∪ C（路径本地定义）、标签更新；新增 25 条自测样本与 14 条断言 | `G-1`…`G-4`、`D-7`、review F1–F10 |

### 1.1b 演示页（worker）

| 文件 | 实际改动 | 目的 |
| --- | --- | --- |
| `demo/iterations/b1-5g/index.html`（新，15,798 B，SHA-256 `9e3dff56…4a2d`） | 静态变更页：本次改动、seen 回归 before/after、验证数字、边界与未做项；唯一外链 = issue #84；不含 DB/Ollama/IP/密钥（主 agent 检查） | AGENTS.md §10 / `B15g-13` |
| `demo/index.html`（+7/−5） | meta refresh 指向 `iterations/b1-5g/`；B1.5f/B1.5e 保留为历史 | 最新一版入口 |

### 1.2 文档（docs-writer）

| 文件 | 实际改动 | 目的 |
| --- | --- | --- |
| `docs/plans/b1-5g-routing-regression-fixes.md` | 新建（r1–r6）；r6 新增 §15 执行结果、状态 → 已实施 / 审查通过 / 待提交 | 计划与实施记录 |
| `docs/issues/issue-84-b1-5g-routing-regression-fixes.md` | 新建（由 `proposed-…` 改名）；r6 实施状态回填，GitHub 区未改（与远端逐字节一致） | #84 规范记录 |
| `docs/ai/reports/b1-5g-routing-regression-fixes.md` | 新建：seen-regression 横幅、改前改后表、路由 diff、C 诊断、已知限制、偏离、附录逐例摘要 + SHA-256 | `D-11`/`D-15` |
| `docs/ai/reports/b1-5f-new-blind-holdout.md` | 末尾追加 2026-12-10 勘误（四处），原数字/判定不改 | `D-5` |
| `docs/plans/b1-5f-new-blind-holdout.md` | 追加 §11.8 勘误 | `D-5` |
| `docs/ai/README.md` | 新增 B1.5g 报告索引行、b1-5f 报告行 r13 补注、关联计划、`last_updated` r13、修订记录 r13 | 索引 |
| `docs/plans/ai-roadmap-overview.md` | 新增第 17 条 | 路线图状态 |
| `docs/logs/2026-12-10-issue-84-b1-5g-routing-regression-fixes.md` | 本文件 | 工作流日志 |

### 1.3 未改动（证据）

`git diff --stat` 只含 `scripts/eval/tool_eval.py`、`demo/**` 与 `docs/**`：5 个 checker、全部 golden fixture、别名文件（`alias_entries = 0`）、`tool-schema.b1-5.json`（`schema_hash 712c0e34…474a`）、resolver prompt（`prompt_sha256 8d6d9e4f…f041`）、`scripts/demo/serve.sh`、`src/**`、`pom.xml`、CI、前端均未改。

### 1.4 潜在问题、限制与后续事项

- **证据强度**：全部为 seen 回归；`C01`–`C30` 诊断不是证据，不得与 B1.5f 24/30 作提升比较。**门槛未测**，须 B1.5h。
- **已批准偏离**：F3（`不` 在 `喜欢` 前 0–2 字内即否定，替代 `(?<!不)`）、F4（触发路径拒绝整段类型词/别名键）、`genre_led_title` 后续 token 规则严于 `D-14` 最低要求。
- **已解决（主 agent 2026-12-10 裁定）**：① 回放用 `--replay-resolver .pi/artifacts/b1-5f-eval/resolver-cache.json` 而非 `D-13` 字面的 `--resolver-cache` → **批准的轻微偏离**（仅传参，对结果无影响；默认缓存 `.pi/artifacts/b1-5c-resolver-cache.json` 未被写入，mtime 2026-11-19 22:03:44 -08:00、SHA-256 `7f88929a…84a2`；B1.5f 缓存 SHA 不变；0 调用、无 miss；命令记录于 worker 报告与计划，未写入 `run_suite.sh`，可接受）。② 改前回放基线用冻结的 B1.5f 24/30 → **接受**：`git log --oneline 8cabb2d..HEAD -- scripts/eval/tool_eval.py` 实测为空。
- **已知限制**：`War of the Worlds` 型片名被拒；带英文尾巴的类型开头片名（`Find Horror Express from 1972`）→ `None`；只试第一个触发匹配；`喜欢` 触发先于 last-resort（`查一下 Gattaca，我喜欢 Tootsie` 以 Tootsie 为 seed）；`主演`、`喜欢 <person>，推荐…` 不被守卫覆盖；`喜欢 X 的片子` 被拒（`RK-g13`）；`跟 <人名> 相似` 以人名为 seed（`RK-g14`，用户接受）；`C01` 译名幻觉无回退。
- **新观测**：`C18` 首次实测到 2 类型种子的空派生池（`{Biography, Romance} × 1940–1949` → 0 行），按 `OD-1` 不回退；B1.5h 若含同形用例会占容错。
- **环境**：Windows 开发机需先启动 Docker Desktop；此外无偏离。
- **演示页**：已上线并经局域网 IP `curl` 验证（200）；`scripts/demo/serve.sh` 在本机不可用（无 ruby，`python3` 为 Microsoft Store 占位），改用 `python -m http.server`（`D-9` 已批准偏离，`serve.sh` 未改）；其它设备访问未验证，需用户处理防火墙（`U-1`）。
- **后续**：提交 / 推送 / PR 待主 agent 与 `github-operator`；B1.5h 排除基线需并入 `C01`–`C30`、C 种子片名与 B1.5g 自测文本/片名，并披露标注者知道 B1.5g 修复形态。

---

## 二、新增知识点 / 重点学习对象

| 分类 | 知识点 | 位置 | 含义与学习价值 |
| --- | --- | --- | --- |
| Python / 正则 | 大小写敏感与 `re.IGNORECASE` 的作用域 | `tool_eval.py` `PREFERENCE_TITLE_PATTERN`/`LIKENESS_TITLE_PATTERN`（`re.search` 不带 flag）vs `TITLE_PATTERNS`（带 IGNORECASE） | `EN_TITLE_RUN` 用 `[A-Z]` 表示"大写起始"，一旦在 IGNORECASE 下运行，`喜欢 horror 片` 也会匹配。大小写本身就是信号时，flag 必须按调用点区分 |
| Python / 正则 | 用"前文切片 + 锚定正则"代替定长后行断言 | `PREFERENCE_NEGATION = 不.{0,2}$` 作用于 `text[:match.start()]` | Python 的 `(?<!…)` 只支持定长；要表达"前面 0–2 个字内有 `不`"，先切出匹配之前的文本，再用 `$` 锚定的正则检查，更灵活也更易读 |
| 设计 | 保持旧签名的包装函数 | `extract_title` → `extract_title_with_source` | 新增"title 由哪个触发产出"的信息而不破坏既有调用方（自测直接调用 `extract_title`）：新函数返回元组，旧函数取 `[0]` |
| 评测方法 | 全量路由快照 diff + 预声明允许集 | `.pi/artifacts/b1-5g/route_snapshot.py`、`route_diff.py`、`B15g-14` | 不只看汇总分数，而是对每条文本的路由产物做前后 diff，并在实施前声明允许变化的用例；任何额外变化即停止。比"通过率不降"更能发现静默扩散 |
| 评测方法 | 运行产物逐字节比对作为回归证明 | `{before,after-r2}-G1-*.json` SHA 相同 | 确定性评测的 JSON 改前改后 SHA 相同，是比"数字相同"更强的不回归证据 |
| 评测方法 | seen vs blind 的证据分级 | 报告横幅、`D-6` | 一套样本一旦用于改规则就只能作回归，不能再作泛化证据；诊断运行要显式标注，门槛必须留给全新盲集 |
| 文本启发式 | 纯文本路由的固有边界 | `RK-g14`、`D-14` 限制 | 不查库时无法区分人名与片名、类型短语与片名；用最小规则 + 显式已知限制，比引入隐性词表或 DB 依赖更可审计 |
