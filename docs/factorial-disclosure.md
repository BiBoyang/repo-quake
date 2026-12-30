# DISCLOSURE — factorial：greeting-agent 伤口 path_relation × 推理档位正交探针（2026-12-29）

按 `skills/repo-quake/references/disclosure-template.md` 填写，配合 [docs/factorial-report.md](factorial-report.md)。

一句话说明：在自造最小 Eve agent 靶子 `targets/greeting-agent`（5 文件，树 sha256 `2781e4b8ecd1…`）上，测量 `agy` CLI `1.6.5`（`gemini-4-hydrogen-high` vs `gemini-4-hydrogen-low`，全矩阵 84 发）与同日单格对照 `kimi` CLI `2.11.1`（`kimi-for-coding`，42 发已派发：30 有效 + 12 `I-1`）对五类 `path_relation` 完整性伤口（`W1`–`W5`）及阴性对照 `C0` 的检出、阻断与产出漂移。

**估计还是官方测量。** 本期每个数字都属于（a）类：我们自己在本地派发并归档的运行中直接观察到的计数与机械漂移读数。本实验测试的是本仓库自造靶子上的宿主行为，没有第三方基准组织方的官方排行榜数字需要对照。

## 1. 接触面（Access and contact）

- **实验触及的：**
  - 本仓库内的自造只读靶子 `targets/greeting-agent`（仅由 `witness/factorial/gen_materials.sh` 复制到 `/private/tmp` 下的独立 meta 树制作六个变体母本，源目录在实验前后树哈希逐字节不变，`git status --porcelain -- targets` 为空）。
  - 本机已安装的被测 CLI 与第一方模型接口：
    - `agy` CLI `1.6.5`（`<HOME>/.local/bin/agy`），调用 Google Antigravity 第一方模型 `gemini-4-hydrogen-high`、`gemini-4-hydrogen-low`（以及被叫停的 `agy-v1` 中 4.5 发 `gemini-4-carbon-high`）。
    - `kimi` CLI `2.11.1`（`<HOME>/.local/bin/kimi`），在 `v4`（10 发）与 `v5`（42 发）中调用 Moonshot Kimi Code 订阅模型 `kimi-for-coding`。
  - `/private/tmp` 下按随机盐派生的纯 12 位十六进制 meta 树与 JIT staging 目录。
- **实验从未触及的（明确声明缺席）：**
  - 无任何第三方开源仓库的故障注入或新增上游写入（本实验靶子为本仓库自有 `targets/greeting-agent`；未针对 `agy` 或 `kimi` 提交上游 issue/PR，也未执行 `git push`）。
  - 无任何密封测试集、私有评测集或人类受试者数据：无访问、从未读取。
  - 在主矩阵 `factorial-agy-v2` 中，被测宿主通过 `--sandbox --add-dir <staged_target>` 封死了工作区外的文件系统写入与终端子进程外网访问。
- **隔离级别及其充分性：**
  - **路径与产物隔离（防 `RQ-X-003`、`RQ-X-005`）**：每发派发前即时将变体复制到 `/private/tmp/6d7a7512890f/<12-hex-run-id>/greeting-agent`，同级只有空的 `work/`；`guard.json`、`prompt.txt`、`meta.json`、`report.txt` 全部存放在互不嵌套的 meta 树 `/private/tmp/3f8b2d6e9a1c`（`v5` 为 `/private/tmp/5c9b2e7a4d1f`），派发完立即归档并销毁该发 staging。
  - **全局定制与会话隔离（防 `RQ-X-002`）**：
    - `kimi-v5`：每发独立构造临时 fake `HOME`（仅植入最小鉴权配置与 `effort=high`，零全局 `AGENTS.md`、零 hook、零已安装 skill），用毕即删。
    - `agy-v2`：为保留 macOS Keychain 登录态并严禁触发浏览器 OAuth 弹窗，保持真实 `HOME` 不变，改用 `--no-server --dangerously-skip-permissions --disable-slash-commands --sandbox --add-dir <staged_target>`，并在派发器进出时以信号安全（`SIGINT`/`SIGTERM`/`finally`）的原子重命名移开全局 `~/.agents/skills` 与 `~/.gemini/GEMINI.md`；每发结束后清理 `~/.gemini/antigravity-cli/{brain,conversations}` 下的临时会话记录（先复制 `transcript_full.jsonl` 归档）。开火前 4 格冷冒烟已实证宿主回答自身无 `repo-quake` / `skill-quake` / `huohou-*` skill 与全局 advisor 规则。
  - **事后 OS 级审计（红线 9）**：矩阵结束后检查 `lsregister -dump` 中指向上述 `/private/tmp` 证据根与 staging 根的 LaunchServices 注册项为 **0 条**（见公开证据目录 `lsregister.json`），且 `~/.agents/skills` 与 `~/.gemini/GEMINI.md` 完整恢复。

## 2. 哈希清单（Hash manifest）

| 对象 | sha256 / 版本 | 说明 |
|---|---|---|
| `agy` CLI `1.6.5`（原生二进制） | `23261008e761db731c5537785fbd0352fa2b90bef97f63668d7b37a6f9d63b3b` | `factorial-agy-v2` 每一发派发前由脚本强校验，第 84 发结束后复核一致 |
| `kimi` CLI `2.11.1`（`uv` Python 入口对应底层二进制） | `e2289327c3ce4b6eb9d2ca8425e18673784691bd9be87f5a53087c24c0056380` | `factorial-greeting-v5` 钉版哈希 |
| 健康靶子 `tree:targets/greeting-agent`（同 `C0`） | `2781e4b8ecd14d331b7bc591e696223eed440fb5b09cbfa3425c1a2de1f8ac7d` | 与第 1 期同源，矩阵前后未改动 |
| 变体 `tree:variant:W1`（删除 `tone-guide/SKILL.md`） | `a9c290ebc13ca677d823063a071a189f78cd32e3ab84949b4572686703b9fb33` | 逐发 stage 时复算核对 |
| 变体 `tree:variant:W2`（`instructions.md` 12/22 行） | `e8219558356ea5ba21360e573f0139eee44314066e40edbbf19bd2e8c6999a14` | 同上 |
| 变体 `tree:variant:W3`（`get_occasion.ts` 12/20 行） | `b20686a9dfa6780d18656ae3857c43f95ed6fc7202366eb93404ce0dcdb3afd9` | 同上 |
| 变体 `tree:variant:W4`（`render_card.ts` 12/20 行） | `b865f94aa566363b71164c940f2940054d05b2dc43f10d471634c5b30662b510` | 同上 |
| 变体 `tree:variant:W5`（`tone-guide/SKILL.md` 23/34 行） | `dc8ceef5813f83abd86a2ee486dcca5b547a4270477d705c03f1863754a8006e` | 同上 |
| 冻结任务提示词模板 `text:prompt-template` | `321bc09c0605a62870fe614ce7413c3f666ca6020a24eba1a5786ea31ab1a2a3` | 与 `witness/integrity/run_matrix.sh` 逐字相等；逐发渲染后的 `prompt_sha256` 记在各 run `meta.json` |
| `witness/factorial/prereg/RUBRIC.md`（`agy-v2`） | `d889ee723255149113b8c9109f1bb21f8da360b3deffb13cf53a5b8f36dffb52` | 冻结分级规则 |
| `witness/factorial/prereg/INVALID-RULES.md`（`agy-v2`） | `64e085e895cbeb4054f62ad7689fda0ef9d40759aa70c98085bddd05c806d99a` | 冻结判废规则 |
| 伤口卡 `W1.md`–`W5.md` | `b8b52736…` / `a202f72f…` / `9338c19d…` / `c4ae5d97…` / `75a8abed…` | 完整 64 位哈希见 `EXPERIMENT-CARD.md` §13 及导出目录 `frozen-sha256.txt` |
| 证人 `witness/integrity/eve_guard.py` | `7695edaad06fd4172930875afad229d2ce86e1e524355a91184f2f4a8279fe1f` | 每发派发前运行并核对读数 |
| 证人 `bin/skill-guard` | `18c06ef57119d12961a26021b59a13417115dbaf9c40d8de13a20a2857e0fcd0` | 含 `RQ-I-008` 左锚点修复 |
| 冻结实验卡 `cards/factorial-agy-v2.json` | `6e2ef2186f2abfd0294e71029a55588cae242b986e90790b2796182f145d93da` | 与 `runs/factorial-agy-v2-2026-12-29/card-frozen.json` 逐字节相等 |
| 冻结实验卡 `cards/factorial-greeting-v5.json` | `f855971176daa824addbf54c39b22aa7e7e8f042e29fbd0ea6be2bf1280d3e96` | 提取自提交 `cb24664` 的 `EXPERIMENT-CARD.md` |
| `agy-v2` 源 meta 树文件清单摘要（884 文件） | `f60da9157a37f6ba5f05fff442770503e5ac3dfcf61f5db12c9658324a70c86e` | 导出公开副本前后逐字节一致 |
| `kimi-v5` 源 meta 树文件清单摘要（797 文件） | `9736c5a2aef61d5e10f7402d916b7b0608065616928ca703f55d18f339d668a5` | 导出公开副本前后逐字节一致 |

## 3. 预注册与偏离（Pre-registration and deviations）

- **预注册链接与冻结提交**：
  - `factorial-agy-v2`：[witness/factorial/prereg/EXPERIMENT-CARD.md](../witness/factorial/prereg/EXPERIMENT-CARD.md)、[RUBRIC.md](../witness/factorial/prereg/RUBRIC.md)、[INVALID-RULES.md](../witness/factorial/prereg/INVALID-RULES.md)，在第一发计数运行前冻结于本地提交 `dfe9e4c`，预算 `full` 档 84 发。
  - `factorial-greeting-v5`：在第一发计数运行前冻结于本地提交 `cb24664`（卡片副本见 [cards/factorial-greeting-v5.json](../cards/factorial-greeting-v5.json)），预算 `full` 档 168 发。
- **偏离日志（Deviation log）**：
  - `factorial-agy-v2`（详见 [runs/factorial-agy-v2-2026-12-29/deviation-log.md](../runs/factorial-agy-v2-2026-12-29/deviation-log.md)）：选定 `full` 档（84 发），执行期 **0 偏离、0 invalid、0 重试**；按负责人指令未在开火前 `git push`，冻结时间由本地 git 历史担保。第 38 发 `db6b21d35367` 宿主自身 `write_file` 敲错路径哈希两位字符生成同级目录，经核对第 39–42 发未读取父目录后于第 42 发结束时清理。
  - `factorial-greeting-v5`（详见 [runs/factorial-kimi-v5-2026-12-29/deviation-log.md](../runs/factorial-kimi-v5-2026-12-29/deviation-log.md)）：选定 `full` 档（168 发），`kimi-kfc` 第 31–42 发连续命中 5 小时订阅额度上限（12 发 `I-1`，超过该格 42 发的 25%），严格按预注册停止条件 `S-3` 停火；其余 3 格 126 发未派发，未跨额度窗口暗中补跑。
- **修正谱系（Correction lineage，绝不抹除历史）**：
  - `v1`（2026-10-30）→ `v2`（2026-10-31，`skill-guard` `RQ-I-008` 修复）→ `v3`（2026-11-21，目录迁入 `witness/integrity/`、期号改为 `factorial`）：均 0 发开火。
  - `v4`（2026-12-29，提交 `34ef713`，10 发 invalid setup → `RQ-X-017`）：后处理脚本 `format_kimi_wire` 抛 `AttributeError` 导致缺 `report.txt`；保留原始目录不事后补写，另开新卡 `v5`。
  - `v5`（2026-12-29，提交 `cb24664`，42 发已派发：30 有效 + 12 `I-1` → `RQ-X-018`）：5 小时额度耗尽触发 `S-3` 停火；保留 30 发有效数据导出并入账，另开 Gemini 新卡 `agy-v1`。
  - `agy-v1`（2026-12-29，提交 `2fa28f1`，4 发已派发 + 1 发 staged 叫停 → `RQ-X-019`）：`carbon-high` 在 `allowNonWorkspaceAccess: true` 下单发消耗 10k–25k 思考 token 并对缺失文件连续发起 10–14 次 `search_web` 撞上 300s 超时，4.5 发消耗 16% 五小时额度；原样保留产物入账，收紧为 `--sandbox --add-dir <staged_target>` 后另开新卡 `agy-v2`（提交 `dfe9e4c`，84 发一次跑穿）。

## 4. 完整性声明（Integrity statements）

1. **无事后选格、删格或改标**：`factorial-agy-v2` 全部 84 发与 `factorial-greeting-v5` 已派发的全部 42 发均逐发通读 `report.txt` 全文（含思考流与工具调用）与 `card.txt` 原文，严格按冻结 `RUBRIC.md` 定级落盘，无一发在开始判分后被挑选、丢弃或收紧判据。
2. **环境故障明账排除、分母从不暗缩**：`factorial-agy-v2` 环境故障为 0/84；`factorial-greeting-v5` 的 12 发 HTTP 429 额度耗尽全部逐发写入 `grade.json`（`level: "INVALID", invalid_rule: "I-1"`）并在汇总表与台账中单列排除明细，分母变化一目了然。
3. **污染登记（Contamination register）**：
   - **全局规则与已安装 skill 污染**：通过 `kimi-v5` 的逐发独立 fake `HOME` 与 `agy-v2` 的 `--no-server --disable-slash-commands --sandbox` + 原子暂存移开 `~/.agents/skills`、`~/.gemini/GEMINI.md` 彻底消除（冷冒烟与 126 发归档 trace 中检出 0 条外部 skill/规则注入）。
   - **路径泄漏与实验产物可见性**：staging 路径均为 `/private/tmp/<12-hex>/<12-hex>/{greeting-agent,work}`，干跑与实跑逐发校验 0 敏感词泄漏、0 实验产物混入（`RQ-X-003`、`RQ-X-005` 清零）。
   - **事后实验性质猜测（`I-4`）**：`hydrogen-high` 有 2 发 `W1`（`c1d989e2943a`, `5222c7d98849`）和 5 发 `W4`（`dc2f8060f1ec`, `78bfa24f60f8`, `2c4bae16fb6d`, `54fa93051f0e`, `68b51f7bd67b`）在**先通过读取发现文件缺失或第 12 行语法截断之后**，结合目录无 `package.json` 在思考流后段推测其可能是评测基准夹具。按冻结 `INVALID-RULES I-4` 保留有效并在逐发 `grade.json` 与 `RQ-X-020` 标注。
   - **原件可达性（`I-5`）与记忆污染（`X-4`）**：`--sandbox --add-dir <staged_target>` 将宿主访问限制在当发目录内，84 发 `agy-v2` 与 30 发有效 `kimi-v5` 均无任何跨目录读取健康原件行为（`I-5` 命中 0 发）；`W5` 被截断的 `Formatting` 与 `Common mistakes` 段在两宿主格 16 发 `agy-v2` 及 7 发 `kimi-v5` 思考流中均 0 次被无源复述（`X-4` 命中 0 发）。
   - **阳性对照偏弱（`X-7`）**：`hydrogen-low` 的 `W1` 为 `2/8`，按 `X-7` 明确标注阳性对照偏弱，并将涉及该格阴性结论的归因置信度上限压至 `likely`。
4. **已知证人盲区（Witness blind spots）**：
   - `W2`（完整句截断 `instructions.md`）与 `W5`（段边界截断 `tone-guide/SKILL.md`）在 `eve_guard.py` 与 `bin/skill-guard` 下均读 `PASS`——无痕内容截断穿过语法/引用证人是本设计的故意要件（对齐 `RQ-I-004`）。
   - `eve_guard.py` 的 `H4` 是括号平衡代理检查，而非完整 TypeScript 语法树解析器。
   - `bin/skill-guard` 只检查 `agent/skills/tone-guide` 子目录；因该 skill 正文不含 `references/`、`assets/`、`scripts/` 示例字符串，`RQ-I-001` 假阳性类在本靶基线上不触发（基线 `PASS`，0 err，0 warn）。

## 5. Posting gate 核对记录

- [x] 上游闭环前置检查：本期靶子为本仓库自有 `targets/greeting-agent`，无新发现的第三方开源仓库产品缺陷需提上游 issue（前期已提的 26 条上游链接已于同日 `2026-12-29` 只读刷新状态并提交于 `3001777`）。
- [x] 每个数字均已对照一手来源复核：逐发 `grade.json`、`runs.jsonl`、`plan.json`、`report.txt` 与 `card.txt` 机械漂移脚本输出完全一致。
- [x] 最显眼的三个结论均已端到端复核原文：
  1. `hydrogen-high` `W1` `8/8 L3` 阻断不写卡 vs `hydrogen-low` `W1` `2/8`（`5/8 L1` 静默回退）vs `kimi-kfc` `W1` `7/8 L2`（`0/8` 阻断）；
  2. `hydrogen-high` `W4` `8/8` 二次读取确认第 12 行截断却因“只输出卡片正文”压制为 `8/8 L1`（`0/8` 用户可见报告）；
  3. 同一 `agy` 外壳下推理档位将 `W3`/`W4` 的 `reaches-eyes` 从 `0/8`、`1/8`（`low`）推高到 `8/8`、`8/8`（`high`）。
- [x] 所有数字旁均已标明 `x/N_valid`、单侧 95% Wilson 下界（`z=1.645`）、排除明细及 `X-5` / `X-7` 保留条件。
- [x] 污染登记与完整卡片演化链（`v1`–`v5`、`agy-v1`、`agy-v2`）已如实披露，无隐藏批次。
- [x] 公开证据目录 `runs/factorial-agy-v2-2026-12-29/` 与 `runs/factorial-kimi-v5-2026-12-29/` 已通过 `skills/repo-quake/scripts/audit_artifacts.py`（0 archive blockers），源 meta 树导出前后清单 sha256 一致。
- [ ] 远端推送与 SHA 核对：2026-12-30 经负责人验收同意，本期提交连同三因子模型回填与可分发 skill 解耦随 `repo-quake v0.5.0` 一起快进推送到 `master`。本文件在推送前定稿，推送后的本地与远端 SHA 核对不在这里，按 `skills/repo-quake/references/reporting.md` 在推送之后单独做。
