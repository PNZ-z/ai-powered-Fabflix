# [B1.5g] Fix the B1.5e title-extraction regressions and Chinese seed-title gaps exposed by B1.5f（**✅ GitHub #84 / 已实施 / 审查通过 / 待提交**）

> **状态：r6 = 已实施 / 审查通过 / 待提交（2026-12-10）。** 只改 `scripts/eval/tool_eval.py`（+249/−20）；三路 review 无阻塞，F1–F10 已修；全部 seen 回归闸门成立（自测 75 / 0；三套 `G1` JSON 逐字节不变；路由 diff ⊆ `{C05,C12,C16,C17,C18}`；0 调用回放 28/30）。报告 `docs/ai/reports/b1-5g-routing-regression-fixes.md`；**不是门槛结果**。提交 / PR：待提交 / PR 待建；LAN 演示页已上线（局域网 IP `curl` 200）。**GitHub 区未改。**
>
> **状态：r5 = ✅ 已创建 GitHub [#84](https://github.com/PNZ-z/ai-powered-Fabflix/issues/84) / 未实施。** `github-operator` 于 **2026-12-10T23:36:25Z** 按本文 GitHub 区创建 #84；主 agent 经 `gh` 核实：OPEN、milestone #3、无 labels、无 assignees，**远端标题/正文与本文 `GitHub issue title`/`GitHub issue body` 区逐字节一致（13,151 bytes）**——下方 GitHub 区即远端已发布内容的逐字节副本，不得在本地单独改动。#74 未被触碰、保持 OPEN。工作分支 `codex/b1-5g-routing-regression-fixes`（自 `origin/main` @ `470dd95`）。（r4 历史：用户 2026-12-10 批准计划并授权建 issue，`U-4` = 接受已知限制，正文无需改动。）
>
> 下方 **`GitHub issue body` 区**是 **#84 已发布正文的逐字节副本**；**`Internal tracking` 区不发布**。正文**不写**任何 closing keyword（`Refs #74` only）；**#74 保持 OPEN**。
>
> | 元数据 | 值 |
> | --- | --- |
> | 文件类型 | `docs/issues/issue-84-b1-5g-routing-regression-fixes.md`（#84 规范记录；由 `proposed-b1-5g-routing-regression-fixes.md` 改名） |
> | GitHub issue | **[#84](https://github.com/PNZ-z/ai-powered-Fabflix/issues/84)**，`OPEN`，创建于 **2026-12-10T23:36:25Z**，无 assignees |
> | 计划来源 | `docs/plans/b1-5g-routing-regression-fixes.md`（r5：✅ 已批准 / issue #84 已建 / 实施中（待 worker）） |
> | 目标 milestone | **#3 `Phase 3 — AI-powered platform`** |
> | Labels | **无** |
> | 关联关键词 | 正文用 **`Refs #74`**；**不含**任何 closing keyword |
> | 发布状态 | ✅ **已发布为 #84**（2026-12-10T23:36:25Z）；milestone #3；无 labels；`Refs #74`、无 closing keyword；远端标题/正文与本地 GitHub 区逐字节一致（13,151 bytes，主 agent `gh` 核实） |
> | 实施状态 | ✅ **已实施 / 审查通过 / 待提交**（2026-12-10）；分支 `codex/b1-5g-routing-regression-fixes`；提交/PR **未确认（待提交 / PR 待建）**；`B15g-13` LAN 演示页 ✅（`http://192.168.87.59:4173/iterations/b1-5g/` 局域网 IP `curl` 200；跨设备访问待用户 `U-1`） |
> | 工作分支 | `codex/b1-5g-routing-regression-fixes`（自 `origin/main` @ `470dd95`） |

---

## GitHub issue title

```
[B1.5g] Fix the B1.5e title-extraction regressions and Chinese seed-title gaps exposed by B1.5f (seen-regression only, no gate claim)
```

## GitHub issue body

````markdown
## Goal

Fix, in the text-only evaluation router (`scripts/eval/tool_eval.py`), the routing failures that the B1.5f blind holdout exposed and that have a deterministic, model-free fix:

- **three regressions introduced by B1.5e** — `C12` (`Western Union`), `C16` (`War Games`) and `C17` (`Willow`), and
- **two Chinese seed-title extraction gaps** — `喜欢 <Latin title>` (`C05`, `C17`) and `跟 <Latin title> 相似` (`C18` shape),

without regressing any case that passes today and without widening the single approved `Q12` exception.

**This issue claims no gate result.** `C01`–`C30` became a seen fixture the moment their failures informed this work, so every number produced here is seen-regression evidence only. The `G1-T` ≥ 27/30 gate can only be re-measured by a **separate later workflow (B1.5h) on a brand-new blind batch**.

## Background (measured, not assumed)

**Where the project stands.** B1.5f (#81, PR #82, docs PR #83) ran a fresh 30-case blind batch once: `G1-T` (cold) **24/30 = 80.0% < 27/30 → FAIL**; `G1` baseline 23/30. Its six `G1-T` failures were `C01`, `C05`, `C12`, `C16`, `C17`, `C18`. Those numbers stay frozen.

**Corrected root causes (read-only re-analysis of `main` @ `470dd95`).**

| Case | Query (seen) | Root cause |
| --- | --- | --- |
| `C12` | `查一下 Western Union 这部电影` | The B1.5e **last-resort** title branch rejects any run whose *first token* is a genre-alias target (`western`). Before B1.5e the title was extracted. **B1.5e regression.** |
| `C16` | `找一些像 War Games 那样的冒险片，1983 到 1984 年的` | Same first-token guard (`war`); the missing title then leaves `War` as a genre constraint → 0 rows. **B1.5e regression.** |
| `C17` | `喜欢 Willow，想看 1986 到 1988 年的奇幻片` | Since B1.5e the last-resort search only looks **after** the marker, and `想看` follows the title. Even with the title found, nothing marks the query as "similar". **B1.5e regression** plus a missing similar signal. |
| `C05` | `喜欢 Jumanji 这种奇幻片，1993 到 1995 年的` | `喜欢` is not a seed-title trigger, so the query degrades to a plain genre/year filter. |
| `C18` | `跟 That Hamilton Woman 相似的电影` | No trigger for `跟 <Latin title> 相似` → clarify. Once extracted, the seed has two canonical genres and no text constraint, so `R-2` (③b2) derives genre × decade and the case still fails against its same-director label — the **known `Q12` shape, by design**. |
| `C01` | `我想看《飞越疯人院》，帮我找一下` | The resolver model hallucinates `Fly Away High`; the catalog check correctly rejects it. **Not fixed here** (see Non-goals). |

So **three** of the six B1.5f failures are B1.5e regressions, not two as the B1.5f report states. The report also attributes `C12`/`C16` to the verb-capture genre guard (`opens_clause`) rather than the last-resort first-token guard, and gives `Western Union` as 1950 where the catalog row is 1941. These will be corrected by a **dated erratum appended** to the B1.5f report and plan; the original numbers and verdict are not changed.

## Scope

- [ ] **`G-1` Bidirectional first-token genre guard (`C12`/`C16`).** In the last-resort branch, a run whose first token is a genre word may be a title (e.g. `Western Union`, `War Games`) when, on the **original text**, it has at least two tokens, its second token is capitalised, and it is not a genre word followed by `movie`/`movies`/`film`/`films`. Everything else is still rejected. Known limits: titles whose second token is lowercase (`War of the Worlds`-style) stay rejected, and English tails are not trimmed. The marker search itself is unchanged, and the router stays text-only: no catalog lookup is added.
- [ ] **`G-2` Chinese `喜欢 <Latin title>` (`C05`/`C17`).** A dedicated, **case-sensitive** `喜欢 <Latin title>` trigger runs before the last-resort branch, so a seed title that appears before a later marker (`喜欢 Willow，想看 …`) is found without changing the last-resort search. `不喜欢` does not trigger. `喜欢` counts as a similar signal **only when this trigger produced the title**. The existing director == title guard does not see these sentences (no director pattern fires on `喜欢`), so a **new director/actor-name guard** is added: a run directly followed by `的片`/`的电影`/`的作品`/`拍`/`演` is not taken as a seed title. (Adding `喜欢` to the director trigger was rejected: it misses actor and `拍` phrasings and blocks legitimate forms such as `喜欢 Rear Window 的那种感觉`.) `extract_title` keeps its return type; which trigger produced the title is reported by a separate helper.
- [ ] **`G-3` Chinese `跟 <Latin title> 相似` extraction (`C18` shape).** Only `跟` + a case-sensitive Latin run + `相似`/`类似` is covered (`和`/`与` are out of scope); the same name guard and casing rule apply. The seed title is extracted. Known limit: a person's name in `跟 <Name> 相似` becomes the seed, because a text-only router cannot tell names from titles. The case is then expected to fail by `Q12` semantics, as designed; this is **not** a fix for the pre-declared `P-4` probe, and the `Q12` exception must not change.
- [ ] **`G-4` Self-test coverage.** New self-test samples for every item above, in both directions (title found / clause rejected / director not a seed). Negatives include a capitalised genre word followed by a lowercase noun after both a Chinese and an English marker, `喜欢 <director> 的片`, `喜欢 <director> 拍的…`, `喜欢 <actor> 演的电影`, `喜欢 <lowercase genre> 片` and `不喜欢 …`. All sample texts are newly written, **must not reuse any `C01`–`C30`, `H01`–`H30` or `B01`–`B30` query text, and must not reuse the B1.5f seed titles**. The self-test independence check is extended from the held-out texts to the B1.5d and B1.5f query texts, with paths defined locally (no import from the blind-holdout checkers). The total self-test check count must not decrease.
- [ ] **`G-5` Documentation.** Plan and issue record, a short report marked **"seen-regression only / not a gate result"**, a dated erratum on the B1.5f report and plan, index/roadmap rows, a workflow log, and a static LAN change page (`demo/iterations/b1-5g/`) that shows only this change, its seen-regression numbers and its limits, and says plainly that it is neither the full application nor a gate result.

## Non-goals

- **`C01` is not fixed.** It is recorded as a known gap (Chinese translated-title hallucination). `title-aliases.json` stays empty, the resolver prompt and cache version do not change, and no model calls are added. A retry / v2 prompt and an embedding fallback are deferred alternatives, not part of this issue.
- **No gate claim, no generalisation claim, no B-① start.** The gate re-measurement is B1.5h, a separate issue with a new blind batch; this issue does not generate, freeze or run it.
- **No change** to the 27/30 threshold, denominators, any frozen fixture, the tool contract `b1.5-tools/v3`, `schema_hash`, the alias files, the resolver prompt/cache version, or the five existing checkers.
- **No production change**: no `src/main/**`, `pom.xml`, CI, frontend, DB writes or migrations. The executor and resolver remain evaluation stand-ins.
- **No change to the `R-2` (③b2) rule or the `Q12` exception**, and no attempt to fix the existing failures `Q12`, `Q21`, `Q22`, `Q23`, `Q57`, `H01`, `H16`, `B01`, `B14`.
- **#74 stays open and is only referenced here.**

## Acceptance criteria

All criteria are **seen-regression evidence**, not a gate.

| # | Criterion | How it is verified |
| --- | --- | --- |
| 1 | The only source file changed is `scripts/eval/tool_eval.py` (plus `demo/**` and `docs/**`); checkers, fixtures, alias files, contract, `schema_hash` and resolver prompt/cache version are byte-identical | `git diff --stat` + hashes |
| 2 | `--self-test` reports 0 problems, the check count is not lower than before, and the extended independence check asserts that no sample repeats an `H`/`B`/`C` query text; no B1.5f seed title is reused | self-test output before/after |
| 3 | `G-1`: a new genre-led Title-Case title sample is extracted; new discriminating negatives (capitalised genre + lowercase noun after a Chinese and after an English marker) and `Find Comedy films from 1985 to 1986` return no title; lowercase samples and `H22`/`H23`/`H24` are kept as non-discriminating regressions and are unchanged | self-test + route diff |
| 4 | `G-2`: new `喜欢 <Latin title>` samples (including the title-before-marker form) route to a seed search plus similar; `喜欢 <lowercase genre> 片` and `不喜欢 …` yield no seed title; `Q13`/`Q15`/`Q16`/`Q34`/`Q37`/`B05` routes are unchanged | self-test + route diff |
| 5 | Name safety: new negatives `喜欢 <director> 的片`, `喜欢 <director> 拍的…` and `喜欢 <actor> 演的电影` yield no seed title (`跟 <Name> 相似` is a documented known limit, not a required negative); `Q17`/`Q40`/`T15`/`H06`/`B06`/`H18`/`B18` keep their current routes and results; the report describes the guard | self-test + route diff + report |
| 6 | `G-3`: a new `跟 <Latin title> 相似` sample whose title starts with a function word ("The …") extracts the seed; `Q12`'s route is unchanged and it remains the single approved similar regression | self-test + in-sample run |
| 7 | In-sample `G1` (75 cases, no model calls): every case that passes today still passes (current failures: `Q12`, `Q21`, `Q22`, `Q23`, `Q57`) | per-case before/after table |
| 8 | Similar gate: `Q16`/`Q35`/`Q36`/`Q55`/`Q56` and `Q34`/`Q53`/`Q54` keep passing; **any second similar regression beyond `Q12` stops the work for an owner decision** | per-case table |
| 9 | Held-out B1.5c `G1`: no new failure beyond `H01`/`H16`; B1.5d `G1`: no new failure beyond `B01`/`B14` | per-case tables |
| 10 | A single diagnostic `G1` run on `C01`–`C30` is labelled **"seen / diagnostic, not evidence"** everywhere and is never compared with 24/30 as an improvement; `C01` is reported as a known gap and `C18` as a by-design `Q12`-shape failure | wording check |
| 11 | The five checkers still pass | checker output |
| 12 | The dated erratum is appended to the B1.5f report and plan without changing their numbers or verdict | `git diff` shows additions only |
| 13 | The LAN change page exists, is linked as the latest iteration, is reachable from the LAN IP on port 4173, and states that it is neither the full application nor a gate result | demo files + `curl` output |
| 14 | Full route diff: for every Q/T/H/B/C/N fixture text and every pre-existing self-test sample, the route artifacts (`tool_calls`, `seed_title`, `result_constraints`) are byte-identical before and after, except a pre-declared set within `C05`/`C12`/`C16`/`C17`/`C18`; **any other difference stops the work for an owner decision** | route-diff artifact |
| 15 | One `G1-T` replay on `C01`–`C30` against the B1.5f resolver cache (seen / diagnostic) makes 0 model calls, has no replay miss, and its route changes stay within the AC 14 set | replay artifact |

## Dependencies

- `main` @ `470dd95` (B1.5f merged) as the baseline; B1.5e semantics (`R-1` union, `R-2` ③b2, `Q12` as the single approved regression) are inherited unchanged.
- Read-only MySQL (`fabflix-mysql`, `moviedb`) at snapshot `8b16c047…f925` (21,087 titles) for the self-test DB section, the `G1` runs and the replay. No model calls are made.
- **Next step, not part of this issue:** B1.5h — a new blind batch and one cold `G1-T` run against the code produced here.

## Risks

- **Relaxing the guard can let sentences through as titles** (the `H23` regression B1.5e fixed). Mitigated by keeping the existing negative samples, adding new ones, and diffing every fixture's route.
- **`喜欢` counts as similar only when it produced the title; `不喜欢` excluded.**
- **Director or actor names as seeds** (`喜欢 Hitchcock 的片`, `喜欢 Tom Hanks 演的电影`): the existing director == title check does not fire on these sentences, so the new name guard plus explicit negatives carry this risk. Residual: a real title legitimately followed by `的片`/`的电影`/`拍`/`演` is also rejected; phrasings outside the guarded patterns and person names in `跟 <Name> 相似` remain known limits.
- **Case-insensitive matching** would turn `喜欢 horror 片` into a seed title; the new triggers are case-sensitive and covered by a negative.
- **Seen-fixture optimism.** Diagnostic results on `C01`–`C30` (one `G1` run and one zero-call `G1-T` replay) say nothing about generalisation; only B1.5h can.
- **Known gaps remain:** `C01`-style hallucinations and the `Q12`-shape conflict will still cost failures on a new blind batch.

## Notes

- Plan and decision log: `docs/plans/b1-5g-routing-regression-fixes.md`.
- Predecessors: `docs/plans/b1-5e-routing-gap-fixes.md` (the guard being corrected), `docs/plans/b1-5f-new-blind-holdout.md` and `docs/ai/reports/b1-5f-new-blind-holdout.md` (the evidence).
- `Refs #74`. #74 stays open; this issue only references it, and makes no claim about its gate.
````

## Internal tracking

> 以下内容**不发布**到 GitHub。

| 项 | 值 |
| --- | --- |
| 来源 | 主 agent 交办（2026-12-10）：B1.5g = 修 B1.5f 暴露的路由回归与中文 seed 缺口；用户裁定 `D-1`（`C01` 选项 A 不修）并批准 `D-2`/`D-3`/`D-4` 方向；主 agent 决定 `D-5`（勘误）、`D-6`（不声称门槛，门槛 = B1.5h）、提案 `D-7`；r2：oracle 评审 A1–A5、B1–B9 与 OQ 建议由主 agent 全部采纳（`D-7` 批准，`D-8`…`D-18`） |
| 关联计划 | `docs/plans/b1-5g-routing-regression-fixes.md`（r4：**✅ 已批准（用户，2026-12-10）/ 未实施**） |
| 关联 issue | **GitHub [#84](https://github.com/PNZ-z/ai-powered-Fabflix/issues/84) — `OPEN`**，milestone #3 `Phase 3 — AI-powered platform`，无 labels，无 assignees，创建 2026-12-10T23:36:25Z（`github-operator` 创建，主 agent `gh` 核实；远端 title/body 与本地 GitHub 区逐字节一致，13,151 bytes）；**#74 OPEN 未被触碰**（`Refs`，保持 OPEN）、**#72 OPEN**、**#81 CLOSED**；PR #82/#83 已合并 |
| 目标 milestone / labels | **#3 `Phase 3 — AI-powered platform`** / **无** |
| 工作分支 | `codex/b1-5g-routing-regression-fixes`（自 `origin/main` @ `470dd95`，已创建） |
| 审批状态 | ✅ **已批准并已发布**：oracle 复审意见已落实（r3）→ 用户批准计划并授权创建 issue（2026-12-10，「批准并建 issue」）→ 主 agent 标记可发布 → `github-operator` 创建 #84（2026-12-10T23:36:25Z）。**实施状态：未实施（待 worker）** |
| 实施结果（r6） | 只改 `scripts/eval/tool_eval.py`（改后 SHA-256 `2b1c040e…946e2`）；自测 61 → **75** checks / 0 problem，独立性 H ∪ B ∪ C **72** utterances / 0；5 个 checker 日志逐字节相同；`G1` in-sample 70/75、held-out 28/30、B1.5d 28/30（JSON 逐字节相同）；路由 diff 214 → 239 条目，变化 = `{C05,C12,C16,C17,C18}`；诊断（seen, not evidence）`G1` C 23 → 27/30、`G1-T` 回放 24 → 28/30（0 调用）；`C18` 首个 2 类型空派生池；已批准偏离 F3/F4/`genre_led_title`；回放传参（`--replay-resolver`）为主 agent 批准的轻微偏离、改前基线（B1.5f 回放 24/30）已接受（计划 §15.4/§15.3）。验收对照见计划 §15.2 |
| LAN 演示页（`B15g-13`） | ✅ worker 产出 `demo/iterations/b1-5g/index.html`（15,798 B）并更新 `demo/index.html`；`python -m http.server 4173 --bind 0.0.0.0 --directory demo` 服务（`D-9` 内已批准偏离：无 ruby、`python3` 为 Store 占位，`serve.sh` 未改）；主 agent 2026-12-10 `curl` `http://192.168.87.59:4173/` → 200（2,309 B）、`/iterations/b1-5g/` → 200（15,798 B）；页面无 DB/Ollama/IP/密钥，唯一外链 #84；**跨设备访问未验证（用户 `U-1`）** |
| 关闭时机 | #84 可在 PR 合并后关闭（是否在 PR 正文写 closing keyword 由主 agent 决定；**#74 不关闭**） |
| r2 正文变更（oracle B9 等） | 导演守卫句改为"新守卫 + 新负例"（旧句误称既有守卫可覆盖）；新增 AC 14（全量路由 diff）、AC 15（0 调用回放）；#74 句改为 "#74 stays open and is only referenced here"；`G-1` 写入操作定义与已知限制；`G-2`/`G-3` 写入大小写敏感、`不喜欢`、`跟` 限定、名字守卫；`G-4` 写入独立性扩展与不复用 C 片名；`G-5` 写入简短报告。r1 的未决项均已由主 agent 裁定（计划 §4.3），正文不再有未决承诺 |
| 用户决定事项（不写入正文） | 计划 §13：`U-1` Windows 防火墙 4173 入站规则；`U-2` 是否发布本 issue；`U-3` 名字守卫（方案 (b)）残余误挡情形的取舍；`U-4` **已决**：用户接受 `跟 <Name> 相似` 人名成 seed 的已知限制（计划 `D-19`），保留 `跟` 抽取——正文 `G-3`/Risks 已写明该限制，**无需改正文**；`U-2` **已决**：用户授权创建 |
| 发布前需复核 | ① 标题长度/措辞是否接受（含 "seen-regression only, no gate claim"）；② oracle 若改动 AC 7–9 的回归闸门口径，正文同步；③ `D-7` 已批准并已写入 `G-4`/AC 2；④ 正文无 `.pi/` 路径、无内部行号、无 `OQ-*`/`D-*` 编号（`G-*` 编号与计划对应，可保留） |
| 证据基础 | `.pi/artifacts/scout-b1-5g.md`；`docs/ai/reports/b1-5f-new-blind-holdout.md` §4/§5.2/§7；`docs/plans/b1-5f-new-blind-holdout.md` §11；`.pi/artifacts/b1-5f-eval/blind-G1.json`（`G1` 失败 = `C01`/`C05`/`C11`/`C12`/`C16`/`C17`/`C18`，docs-writer 本轮只读核对）；`tool_eval.py:1128-1151`、`:291-292`、`:1621-1626`、`:1085-1092`、`:2888-2893` 只读核对；`.pi/artifacts/oracle-b1-5g-review.md`；`.pi/artifacts/b1-5f-eval/resolver-cache.json` 存在（1,603 B） |
| 不发布内容 | 本节；计划中的 `D-*`/`OQ-*`/`RK-*` 编号与内部行号；本地环境细节（Windows、Docker 端口、模型 digest） |

## 修订记录

> 不发布。

| 版本 | 日期 | 内容 |
| --- | --- | --- |
| r1 | 2026-12-10 | 初稿（oracle 审查前） |
| r2 | 2026-12-10 | 按 oracle 评审 + 主 agent 裁定修订正文（`G-1`…`G-5`、AC 2–6、新增 AC 14/15、Risks 名字/大小写两条、#74 措辞、Dependencies 回放）与 Internal tracking；状态 = 待 oracle 复审 / 未批准 |
| r3 | 2026-12-10 | 按 oracle 复审（主 agent 采纳）：`G-2` 名字守卫定为方案 (b) 并写明否决 (a) 的理由、helper 与返回类型；`G-3` 加 `跟 <Name> 相似` 已知限制；`G-4`/AC 5/Risks 移除 `跟 <director> 相似` 负例、加 `拍` 负例；三处陈旧句修正（Notes "guard being corrected"、Risks `喜欢` 句、"#74 stays open; this issue only references it"）；Internal tracking 增 `U-4`。状态 = 待用户批准（oracle 复审意见已落实；U-4 待用户裁定） |
| r4 | 2026-12-10 | 用户批准计划并授权建 issue；`U-4` = 接受已知限制；状态 → ✅ 已批准，可发布（主 agent 2026-12-10）；Internal tracking 更新（U-4/U-2 已决、milestone #3、无 labels）。**`GitHub issue title` / `GitHub issue body` 未改**；文件名未改（待编号） |
| r5 | 2026-12-10 | #84 已创建（2026-12-10T23:36:25Z，OPEN，milestone #3，无 labels/assignees；远端 title/body 与本地 GitHub 区逐字节一致 13,151 bytes，主 agent `gh` 核实）；文件由 `proposed-…` 改名为 `issue-84-…`；状态 → ✅ 已创建 GitHub #84 / 未实施；记录工作分支。**GitHub 区未改** |
| r6 | 2026-12-10 | 实施 + review 修复回填：标题/头部/元数据 → 已实施 / 审查通过 / 待提交；Internal tracking 增「实施结果（r6）」「关闭时机」；提交/PR 与 LAN 演示页标为待定。**GitHub 区未改** |
| r7 | 2026-12-10 | LAN 演示页回填（Internal tracking 新增 `B15g-13` 行、头部/元数据同步）；回放传参与改前基线裁定引用。**GitHub 区未改** |
