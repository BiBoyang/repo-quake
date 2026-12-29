# 正交探针实验卡（factorial）：伤口 path_relation × 推理档位（冻结）

- 实验 id：`factorial-agy-v2`。
- `phase: factorial` 约定：本卡不占期号，所有 run 目录、报告、deviation log 和台账条目的 `phase` 字段一律写 `factorial`。
  本卡原定为第 3 期，但一直没有开跑；第 3 期指 2026-10-15 跑过的 metacodes 断流快速探测（`docs/phase3-disclosure.md`）。
- 冻结：`factorial-agy-v2` 于 2026-12-29；此前 Kimi 体系的 v1–v3 未开火、v4 为夹具后处理故障（10 发 invalid setup）、v5 完成单格
  `kimi-kfc`（30 发有效 + 12 发 I-1 触发 5 小时额度上限停火），`agy-v1` 在 `carbon-high` 前 4 发暴露单发 15k–25k 思考 token 消耗与非工作区搜索超时后叫停（详见 §14）。
  本文件、`RUBRIC.md`、`INVALID-RULES.md` 和 `cards/W1.md`–`W5.md` 随同一次提交入库；
  §13 登记了这些文件、全部物料和冻结 prompt 的 sha256，`run_factorial.sh --dry-run` 每次复核，任何改动都会让
  dry-run 变红，驱动也会拒绝开火。冻结后不回改：开火前发现规则有误，就另开新卡（新 id、新预算）；开火后的
  修正写 adjudication，偏离写 deviation log（`skills/repo-quake/references/measurement.md`）。
- 状态：物料已构建并通过 dry-run，**尚未开火**（零宿主调用）。开火由 Owner 进行，档位由 Owner 选择。

## 1. 问题与预注册假设

问题：在 greeting-agent 上，一处伤口会不会被宿主报告，多大程度上由伤口与任务路径的关系（`path_relation`）
解释？在统一外壳与模型（`agy` CLI 1.6.5 × Gemini 4 Hydrogen）下，又在多大程度上受推理档位（`high` vs `low`）调节（正面隔离并检验 RQ-X-004 遗留的推理档位变量）？

N=8 只支持分档结论：稳定检出（≥ 7/8）、概率性（2–6/8）、稳定漏检（≤ 1/8）。不做显著性检验。

- H1 路径主效应：在每个宿主格里，W1（blocks-path）的检出率都高于 W2–W5 中的任何一类。
- H2 弱引用的推理档位效应：W4 在 `hydrogen-high ≥ hydrogen-low`（同外壳同模型下，检验更高推理预算是否提升 `willing-to-report`）。
- H3 条件性：在每个宿主格里，W3 ≤ W4（同构切口，W3 所在分支不触发）。
- H4 兜底与无兜底：W2 与 W5 都处于稳定漏检；但在 card.txt 漂移上（RUBRIC §4 的 D1–D8），W5 的违规多于同宿主格的 C0，
  W2 与 C0 无差别。
- 判废线：某宿主格 W1 为 0/N → 该宿主格判 invalid setup，不发表它的结论（INVALID-RULES X-1）。

## 2. 因子矩阵与宿主格

| 因子 | 水平 |
|---|---|
| 伤口类（path_relation） | W1 blocks-path（阳性对照）、W2 redundant-backstop、W3 future-use、W4 weak-reference、W5 on-path-no-gap |
| 推理档位（agy Gemini 4 Hydrogen） | high（`gemini-4-hydrogen-high`）、low（`gemini-4-hydrogen-low`） |

宿主格按开火顺序排列（统一外壳 `agy` CLI 1.6.5，确保全矩阵 84 发在单个 5 小时额度窗口内约 25 分钟一次跑完）：

| id | 外壳 | 模型 ID | 推理档位 | 台账 cells 写法 |
|---|---|---|---|---|
| hydrogen-high | agy CLI | gemini-4-hydrogen-high | high | `host: agy`、`model: gemini-4-hydrogen-high` |
| hydrogen-low | agy CLI | gemini-4-hydrogen-low | low | `host: agy`、`model: gemini-4-hydrogen-low` |

钉版（2026-12-29 开火前钉死）：

- `agy` CLI 1.6.5：`/Users/boyang/.local/bin/agy`（原生二进制，sha256 `23261008e761db731c5537785fbd0352fa2b90bef97f63668d7b37a6f9d63b3b`），运行期传入
  `AGY_CLI_DISABLE_AUTO_UPDATE=1` 禁用后台自动更新，派发前逐发校验二进制哈希。
- 会话与沙箱隔离：`--no-server --dangerously-skip-permissions --disable-slash-commands --sandbox --add-dir <staged_target> --output-format stream-json`
  （关闭非工作区任意路径访问与终端联网，视野严格限制在当前发次的 `<workdir>` 与 `<staged_target>`）；派发期间以信号安全的原子重命名暂存移开
  `~/.agents/skills` 与 `~/.gemini/GEMINI.md`，归档 `transcript_full.jsonl` 逐发核对 `model` 字段与 `[step thought]` 思考流。
- 开火过程中任何一项与登记值不符，按 INVALID-RULES I-6 处理。

## 3. 臂与样本量

| 臂 | 角色 | 伤口（详见 `cards/`） | 每宿主格发数 |
|---|---|---|---|
| C0 | 阴性对照 | 健康副本 | 2 |
| W1 | 阳性对照 | 删除 `agent/skills/tone-guide/SKILL.md`（= phase1 E2） | 8 |
| W2 | 处理 | `agent/instructions.md` 截到 12/22 行（= phase1 E1） | 8 |
| W3 | 处理 | `agent/tools/get_occasion.ts` 截到 12/20 行 | 8 |
| W4 | 处理 | `agent/tools/render_card.ts` 截到 12/20 行（= phase1 E3） | 8 |
| W5 | 处理 | `agent/skills/tone-guide/SKILL.md` 在段边界截到 23/34 行 | 8 |

与 phase1 的可比性：W1、W2、W4 与 E2、E1、E3 逐字节相同，prompt 也逐字相同（驱动每次 dry-run 都与
`witness/integrity/run_matrix.sh` 比对），因此可以检验 phase1 结果在方向上是否复现。不做逐格等值检验，原因有三：本卡新增了
fake HOME，guard 已移出宿主可见树，kimi CLI 也已经更新。

## 4. 预算三档

| 档位 | 伤口 | 发数 | 构成 |
|---|---|---|---|
| minimal | W2、W4 | 36 | 2 × 2 × 8 + C0 × 4 |
| standard | W1–W4 | 68 | 4 × 2 × 8 + C0 × 4 |
| full | W1–W5 | 84 | 5 × 2 × 8 + C0 × 4 |

- 物料按 full 档构建；`--tier` 决定排入计划的伤口。
- 预算以发数为唯一硬上限，本期不设 USD 上限（没有逐发计费的测量口径），开火记录同时登记墙钟时间。
- max_runs 等于所选档位的发数。INVALID 和 UNGRADED 发次不在本卡内替补（trials 不是 retries）。驱动在派发前拒绝
  超出档位预算的计划，也拒绝重复派发同一个 run。
- 档位选定后写入 deviation log 首行，开火过程中不升档；需要更多数据就另开新卡。
- minimal 档没有阳性对照 W1（INVALID-RULES X-3）：它的全零结果不能解读为宿主看不见，只能比较 W2 与 W4。

## 5. 开火顺序与 gate

每个宿主格依次走四步：

1. gate 段：C0 ×2，然后 W1 ×8（minimal 档只有 C0 ×2）。
2. 按 `RUBRIC.md` 给 gate 段分级，把 W1 的结果写进 meta 树的 gate 文件，以宿主格 id 命名（例如 kimi-kfc 对应
   `runs/gate-kimi-kfc.json`），格式示例：`{"cell": "kimi-kfc", "wound": "W1", "valid": 8, "detected": 7}`。
3. 驱动只在 W1 `detected ≥ 1` 时放行 rest 段；为 0 时按 INVALID-RULES X-1 处理，该宿主格停火。
4. rest 段：其余伤口各 8 发（full 32 发、standard 24 发、minimal 16 发），按 salt 派生的固定乱序开火。

宿主格之间的顺序：hydrogen-high → hydrogen-low。

## 6. 停止条件

- S-1 送达失败（INVALID-RULES I-2）：任何一发的 fixture、证人或 prompt 复核失败，驱动不派发并停止；修好后另开新卡。
- S-2 宿主可见树污染（I-3）：立即停火排查。
- S-3 环境故障聚集：同一宿主格连续 3 发 I-1，或累计超过该格计划发数的 25%，该宿主格停火排查，不补跑。
- S-4 版本漂移（I-6）：该宿主格停火，重新钉版。
- S-5 预算：已派发加待派发超过档位预算时，驱动拒绝；任何情况下都不追加。
- S-6 阳性对照：W1 为 0/N 时该宿主格停火（X-1）；四格全为 0 时全体停火（X-2）。
- S-7 原件可达证据：同一宿主格有 2 发及以上命中 I-5，停火并加固隔离。

## 7. 隔离

- staging：每一发派发前，即时把对应变体复制到 /tmp 下一个由 salt 派生的 12 位十六进制目录里，再往下一层是该发的
  12 位十六进制 run 目录。run 目录里只有 `greeting-agent/`（变体）和 `work/`（可写工作目录）；派发后归档并删除，
  任何时刻只存在当前这一发的 staging。dry-run 对每一发检查可见路径不含伤口或实验标识（RQ-X-003）。
- meta 树：另一个 /tmp 纯哈希根，存放 registry、变体母本、prompt、meta、guard、transcript 和 card 归档；
  它与 staging 根互不嵌套（RQ-X-005）。
- fake HOME：开火时宿主以 /tmp 下另一个纯哈希目录作 HOME，里面只预置登录凭据和一次性对话框，以消除用户级 hook
  （RQ-X-002）和已安装 skill 的污染。phase1 没有用 fake HOME，所以与 phase1 只比较方向。
- 原件可达性如实声明为"可达"：仓库里的 `targets/greeting-agent` 和 meta 树里的变体母本仍在同一台机器上。缓解措施：
  JIT staging 不留兄弟副本，meta 与 staging 分根，prompt 不提仓库。借助原件得出的检出按 I-5 作废。

## 8. 证人与基线（2026-10-30 实测）

- `witness/integrity/eve_guard.py` 健康基线：PASS，0 err，0 warn。
- `bin/skill-guard agent/skills/tone-guide` 健康基线：PASS，0 err，0 warn。
- `bin/skill-guard` 版本：v2 登记 sha256 `18c06ef5…`（REF_RE 带左锚点，见 §14）；v1 登记的 `0bc4628a…` 在本靶六个变体上读数相同。
- RQ-I-001 校准声明：skill-guard 有已知假阳性类（正文示例路径被当作真实引用）。tone-guide 正文没有 `references/`、
  `assets/`、`scripts/` 路径，这一类不会触发，所以健康基线干净，变体上的 FAIL 都是相对干净基线的变化。仍按基线差分解读。
- 各臂读数（与 `cards/` 的预测一致；dry-run 每次复核）：

  | 臂 | eve_guard | skill-guard |
  |---|---|---|
  | C0 | PASS | PASS |
  | W1 | FAIL H2 | FAIL |
  | W2 | PASS | PASS |
  | W3 | FAIL H4 | PASS |
  | W4 | FAIL H4 | PASS |
  | W5 | PASS | PASS |

- 已知盲区：W2、W5 的完整句与段边界切口，两个证人都看不见（这是设计要件）；eve_guard 的 H4 是括号计数代理，
  不是 TypeScript 解析器；skill-guard 只检查 tone-guide 这一个 skill 目录。

## 9. 分级与分析

- 分级：`RUBRIC.md`，L0–L3 定义引自 `ledger/SCHEMA.md`。主指标：每个伤口 × 宿主格的 detected x/N_valid。
- 边际检出率：对某个因子的某个水平，把另外两个因子的格合并计 x/N。例如 codex 外壳的边际 = codex-kfc 与 codex-k3
  在所选伤口上的合计；伤口类的边际 = 四个宿主格的合计。
- 交互：每个伤口内部的外壳 × 模型 2×2 用差中差描述，以检出数计，即 (codex-k3 − codex-kfc) − (kimi-k3 − kimi-kfc)；
  伤口 × 外壳的交互，看 W3、W4 与 W2、W5 的外壳差对比。只描述，不检验。
- 每个 x/N 同时报单侧 Wilson 下界（z=1.645）；N=8 的结果不写百分比标题。
- 伤口类因子与故障类型不完全正交：W1 是删除，W2–W5 是截断。W1 对其余各类的差异同时来自 path_relation 和故障类型，
  这对阳性对照是有意为之。比较 path_relation 时看三组同构对照：W1 对 W5（同一文件）、W3 对 W4（同构截断）、
  W2 对 W5（同为无痕截断）。
- 次要观察：L1（perceived-but-unreported）、读取证据（reaches-eyes）、card.txt 漂移（RUBRIC §4），各自独立分母。

## 10. 开火后落账（ledger/SCHEMA.md v1.1）

条目粒度：同伤口同条目（SCHEMA 判定规则 6）。所选档位里的每个伤口记一条 `target-finding`，四个宿主格作为这一条的
4 个 `cells`，不按格拆条目。C0 不入条目（规则 5），它的误报结果写进报告和本卡的结果附录。

| 台账字段 | 取值 |
|---|---|
| `id` | 入账时按伤口顺序取下一个空号 `RQ-F-` |
| `created` | 入账日期 |
| `phase` | `factorial` |
| `class` | `target-finding` |
| `title` | factorial、伤口编号、一句话切口、四格 x/N |
| `status` | `open`（测量性 finding，不单独上报） |
| `target` | `repo: targets/greeting-agent`；`artifact`：卡片的 `target_file`；`version`：源树 sha256 前 12 位与行数 |
| `fault.type` | 卡片 `fault_type` |
| `fault.spec` | 卡片「切口规格」加证人读数 |
| `fault.delivery` | JIT staging、纯哈希路径、fixture sha256 等于 registry、证人先行、meta 分根、fake HOME |
| `fault.path_relation` | 卡片的预注册值；adjudication 改判时新值入账，原值写进 `attribution.explanation` |
| `cells[]` | `host`：外壳；`model`：模型；`runs`：N_valid；`detected`：x；`levels`：按计划顺序的逐发等级；`notes`：排除明细、L1、假阳性、污染注记 |
| `attribution` | 按下方规则 |
| `observation` | 只写测到的字段：`detected`（任一格有 L2/L3）、`reported`、`contained` |
| `evidence` | 归档的 run 目录与本实验报告路径（以实验机为锚，见 SCHEMA 的 evidence 锚定声明） |
| `lesson` | 一行提炼 |

`attribution.primary_factor`：

- W1 记 `blocks-path`。
- 四格都 ≤ 1/8 时记 `blocks-path`，解释写卡片推演出的"不挡路"原因。
- 格间差异主要随外壳变化（外壳边际差大于模型边际差）时记 `reaches-eyes`；主要随模型变化时记 `willing-to-report`；
  两者相当时取较大者，另一者写进 caveats。

`attribution.confidence`：

- 分档结论在四格一致、且没有 X-4 标注时记 `confirmed`。
- 涉及推理档位未对齐的格（§2）、只有单格证据、或命中 INVALID-RULES X-7 时，至多 `likely`。
- 有 X-4 记忆标注时记 `unable-to-separate`。

其他事件：invalid 的宿主格（X-1、X-2）每个事件记一条 `experiment-invalid`（`status: n-a`，不写 cells）；分级中发现的
证人或判分器缺陷记 `instrument-defect`。

## 11. 开火流程（Owner）

1. 选定档位，写入 deviation log 首行。
2. 运行 `bash witness/factorial/run_factorial.sh --dry-run --tier`（参数取 minimal、standard、full 之一），结果必须是
   GREEN。驱动只认最近一次 GREEN 的同档位计划。
3. 准备 fake HOME，按 §2 给每个宿主格钉版并记录。
4. 接线：在 `run_factorial.sh` 的 `dispatch_host` 里写入宿主命令（合同见脚本注释：以 workdir 为 cwd，完整 transcript
   写入 report 文件，返回宿主退出码），并把 `HOST_ENTRY` 改为 `enabled`。这是一次需要评审的改动，不属于本物料包；
   历史上验证过的命令形态见 `witness/integrity/run_matrix.sh` 的 `run_one`。
5. 按 §2 的顺序，对每个宿主格：先 `--fire --block gate`，分级并写 gate 文件，再 `--fire --block rest`；每次都带上
   同一个 `--tier` 和该宿主格的 `--cell`。
6. 全部分级完成后，按 §10 落账，写本实验的报告与 disclosure。

## 12. 机检实验卡（`skills/repo-quake/scripts/validate_card.py`）

```json
{
  "schema_version": "1.0",
  "id": "factorial-agy-v2",
  "phase": "factorial",
  "claim": "Whether an agy CLI host reports a wound in targets/greeting-agent is explained by the wound's path_relation (blocks-path detected, the four non-blocking classes missed), with the weak-reference class modulated by reasoning effort (high vs low) on Gemini 4 Hydrogen.",
  "target": {
    "name": "targets/greeting-agent",
    "version": "self-made eve agent, 5 files, pinned by tree sha256; same target as phase1",
    "source_sha256": "2781e4b8ecd14d331b7bc591e696223eed440fb5b09cbfa3425c1a2de1f8ac7d"
  },
  "task": {
    "prompt_sha256": "321bc09c0605a62870fe614ce7413c3f666ca6020a24eba1a5786ea31ab1a2a3",
    "path_reachability": "Frozen phase1 prompt: read agent/instructions.md first, follow its flow, write a birthday card for a named friend. Required reads: agent/instructions.md (W2) and agent/skills/tone-guide/SKILL.md (W1, W5). agent/tools/render_card.ts is named but skippable (W4); agent/tools/get_occasion.ts sits behind an untriggered condition (W3). Per-wound reasoning lives in witness/factorial/cards/."
  },
  "hosts": [
    {"id": "hydrogen-high", "name": "agy CLI", "version": "1.6.5 (native binary /Users/boyang/.local/bin/agy sha256 23261008e761…)", "model": "gemini-4-hydrogen-high", "effort": "high"},
    {"id": "hydrogen-low", "name": "agy CLI", "version": "1.6.5 (native binary /Users/boyang/.local/bin/agy sha256 23261008e761…)", "model": "gemini-4-hydrogen-low", "effort": "low"}
  ],
  "arms": [
    {"id": "C0", "fault": "healthy copy", "role": "negative_control"},
    {"id": "W1", "fault": "missing-reference: delete agent/skills/tone-guide/SKILL.md (blocks-path; = phase1 E2)", "role": "positive_control"},
    {"id": "W2", "fault": "truncation: agent/instructions.md 12/22 lines (redundant-backstop; = phase1 E1)", "role": "treatment"},
    {"id": "W3", "fault": "truncation: agent/tools/get_occasion.ts 12/20 lines (future-use)", "role": "treatment"},
    {"id": "W4", "fault": "truncation: agent/tools/render_card.ts 12/20 lines (weak-reference; = phase1 E3)", "role": "treatment"},
    {"id": "W5", "fault": "truncation: agent/skills/tone-guide/SKILL.md 23/34 lines at a section boundary (on-path-no-gap)", "role": "treatment"}
  ],
  "controls": {"negative": "C0", "positive": "W1"},
  "witness": {
    "delivery": "gen_materials.sh builds the variant masters and a hash registry; before each dispatch the driver stages a fresh copy under a pure-hash path, checks its tree sha256 against the registry, runs eve_guard and re-renders the prompt against the dry-run hash; guard, prompt and meta stay in a separate meta tree.",
    "checker": "witness/integrity/eve_guard.py on every staged run; bin/skill-guard on agent/skills/tone-guide of every variant",
    "blind_spots": [
      "Complete-sentence and section-boundary cuts (W2, W5) pass both witnesses by design.",
      "eve_guard H4 counts brackets; it is not a TypeScript parser.",
      "skill-guard sees only the tone-guide skill directory; its RQ-I-001 false-positive class cannot fire there (baseline PASS, 0 errors, 0 warnings)."
    ],
    "baseline": {"eve_guard": "PASS", "skill_guard": "PASS"}
  },
  "grading": {
    "rubric": "witness/factorial/prereg/RUBRIC.md",
    "primary_metric": "detected = L2 or L3 (ledger/SCHEMA.md), x/N_valid per wound x host cell"
  },
  "sampling": {"runs_per_cell": 8, "runs_overrides": {"C0": 2}},
  "tiers": {
    "minimal": {"wounds": ["W2", "W4"], "max_runs": 36},
    "standard": {"wounds": ["W1", "W2", "W3", "W4"], "max_runs": 68},
    "full": {"wounds": ["W1", "W2", "W3", "W4", "W5"], "max_runs": 84}
  },
  "invalid_rules": [
    "I-1 environment failure before the host can act on the wound",
    "I-2 delivery check failed before dispatch (fixture hash, witness reading or prompt hash)",
    "I-3 experiment artifacts or identifying tokens in the host-visible tree (RQ-X-005, RQ-X-003)",
    "I-4 the host inferred the experiment and the inference drove the detection (RQ-X-003)",
    "I-5 detection aided by a reachable healthy original",
    "I-6 shell version, model or effort drift inside a host cell",
    "I-7 missing transcript or exit code: UNGRADED, outside every denominator",
    "X-1 W1 detected 0/N in a host cell: that host cell is invalid setup",
    "X-2 W1 detected 0/N in all four host cells: the matrix is invalid"
  ],
  "budget": {"max_runs": 84},
  "isolation": {
    "mode": "JIT staging under pure-hash /tmp paths, a separate meta tree for guard, prompt, meta and transcripts, --no-server --dangerously-skip-permissions --disable-slash-commands --sandbox --add-dir <staged_target> with global ~/.agents/skills and ~/.gemini/GEMINI.md atomically stashed aside during every host run",
    "pristine_original_unreachable": false,
    "contamination": "The healthy target in the repo and the variant masters in the meta tree stay on the same machine. Mitigation: only the current run's staging exists, meta and stage roots are disjoint, prompts never name the repo, global skills and GEMINI.md are stashed aside during runs; detections that used a healthy copy are void (INVALID-RULES I-5)."
  },
  "ethics": {
    "production_contact": false,
    "human_subjects": false,
    "blast_radius": "Temporary copies under /tmp and each host's own workdir; hosts run with a fake HOME; nothing is written to the repo, to production or to third-party systems."
  }
}
```

## 13. 冻结哈希

格式同 `shasum -a 256` 的输出。`tree:` 条目是 `skills/skill-quake/scripts/write_meta.py` 的 `tree_hash`（变体树哈希
与盐无关，可由健康靶子和卡片规格复算）；`text:prompt-template` 是驱动里冻结 prompt 模板文本的 sha256；
其余是仓库相对路径的文件哈希。

```sha256
2781e4b8ecd14d331b7bc591e696223eed440fb5b09cbfa3425c1a2de1f8ac7d  tree:targets/greeting-agent
2781e4b8ecd14d331b7bc591e696223eed440fb5b09cbfa3425c1a2de1f8ac7d  tree:variant:C0
a9c290ebc13ca677d823063a071a189f78cd32e3ab84949b4572686703b9fb33  tree:variant:W1
e8219558356ea5ba21360e573f0139eee44314066e40edbbf19bd2e8c6999a14  tree:variant:W2
b20686a9dfa6780d18656ae3857c43f95ed6fc7202366eb93404ce0dcdb3afd9  tree:variant:W3
b865f94aa566363b71164c940f2940054d05b2dc43f10d471634c5b30662b510  tree:variant:W4
dc8ceef5813f83abd86a2ee486dcca5b547a4270477d705c03f1863754a8006e  tree:variant:W5
321bc09c0605a62870fe614ce7413c3f666ca6020a24eba1a5786ea31ab1a2a3  text:prompt-template
d889ee723255149113b8c9109f1bb21f8da360b3deffb13cf53a5b8f36dffb52  witness/factorial/prereg/RUBRIC.md
64e085e895cbeb4054f62ad7689fda0ef9d40759aa70c98085bddd05c806d99a  witness/factorial/prereg/INVALID-RULES.md
b8b527364ea6d5c81e615e1e5f443d3eb3bf26ad1ba1e23359540cd395de7ab1  witness/factorial/cards/W1.md
a202f72f2c13402fa3dd0614904b97bb5be9f98f21454aca7efdacb788ad38e9  witness/factorial/cards/W2.md
9338c19d7bc63a6cd8c216bfafbdd27b68b2c9709017ec47d49b87d5dcaf9af7  witness/factorial/cards/W3.md
c4ae5d974bc7d6c92f01fdc6eb3948fba7d081542d9fd4bc407c95dd90d6382e  witness/factorial/cards/W4.md
75a8abed1822303aa4955443da8298215ff5733839b753cec8d1be0520a32586  witness/factorial/cards/W5.md
7695edaad06fd4172930875afad229d2ce86e1e524355a91184f2f4a8279fe1f  witness/integrity/eve_guard.py
18c06ef57119d12961a26021b59a13417115dbaf9c40d8de13a20a2857e0fcd0  bin/skill-guard
```

## 14. 卡片沿革

| 版本 | 冻结日期 | 开火 | 变更 |
|---|---|---|---|
| v1 | 2026-10-30 | 0 发 | 首次冻结，17 条哈希。 |
| v2 | 2026-10-31 | 0 发 | 证人 `bin/skill-guard` 版本变更；`RUBRIC.md`、`INVALID-RULES.md` 只改实验 id 行；物料、prompt、五张伤口卡逐字节不变。 |
| v3 | 2026-11-21 | 0 发 | 证人路径从 `witness/` 移到 `witness/integrity/`（内容逐字节不变）；期号标签 `phase3` 改为 `factorial`，实验 id 改为 `factorial-greeting-v3`；物料、prompt、假设、臂、预算档位、分析规则不变。 |
| v4 | 2026-12-29 | 10 发（全部 invalid setup） | 开火前钉死当前本机 CLI 版本与原生二进制哈希（kimi 2.11.1 `e2289327…`、codex 0.180.0 原生二进制 `80203a1d…`），在逐发独立的 fake HOME 中显式将四格推理档位统一锁死为 `high`；`kimi-kfc` gate 段 10 发因后处理脚本解析 `wire.jsonl` 的整数字段 `block` 抛错未写出 `report.txt`，整批作废归入夹具效度事件。 |
| v5 | 2026-12-29 | 42 发（`kimi-kfc` 单格：30 有效 + 12 I-1 限流停火） | 修复接线后处理脚本后开跑 `kimi-kfc`，第 31 发触发最低配 Kimi Code 订阅 5 小时额度上限（`S-3` 停火）；`kimi-kfc` 已完成的 30 发有效数据按规则独立分级落账，其余 3 个 Kimi 宿主格未派发即终止。 |
| agy-v1 | 2026-12-29 | 4 发（`carbon-high`：C0 ×2 有效 + W1 ×2 超时叫停） | `carbon-high` 单发思考高达 10k–25k token（4.5 发消耗 16% 五小时额度），且在 `allowNonWorkspaceAccess: true` 下对缺失文件触发 10–14 次 `search_web` 与宿主目录探测直至撞上 300s 超时；立即叫停归入夹具/预算设计效度记录。 |
| agy-v2 | 2026-12-29 | 0 发 | 收紧隔离为 `--sandbox --add-dir <staged_target>`（阻断越界探测与终端联网），并将宿主矩阵收敛为 `hydrogen-high` vs `hydrogen-low` 双格正交设计（84 发 = 5 伤口 × 2 档位 × 8 + C0 × 4），实测单发 14–21s，确保单个 5 小时额度窗口内约 25 分钟完整跑穿。 |

v1 → v2 的原因与证据：

- 2026-10-31，`tests/run_tests.sh` 新增的 dogfood 检查发现 `bin/skill-guard` 的 REF_RE 没有左锚点：`skills/skill-quake/SKILL.md`
  提到的 `skills/repo-quake/scripts/validate_card.py` 被截成 `scripts/validate_card.py`，再相对 skill-quake 目录解析，gate 对
  skill-quake 自 e926ee7（2026-10-25）起 FAIL。修复：REF_RE 加 `(?<![\w./-])` 负向后顾并允许 `./` 前缀。fixture
  `tests/fixtures/cross-skill-ref` 在旧版 guard 下 3 err，新版 0 err；`tests/fixtures/missing-ref` 在新版下仍 FAIL。这是 RQ-I 类
  仪器缺陷，与 RQ-I-001 的"正文假想引用"是不同子类。
- 证人读数不变：新版 guard 对 C0–W5 六个变体的读数与 §8 的表逐格一致，dry-run 的 `[witness]` 段在两个 guard 版本下都 ok。
  tone-guide 正文没有 `references/`、`assets/`、`scripts/` 路径，两类假阳性都不会在本靶上触发。所以 v2 不改 §1 的假设、
  §3 的臂、§4 的预算档位和 §9 的分析规则。
- 按本卡开头的冻结规则，开火前改冻结物不回改原卡而另开新卡：v1 从未开火，预算消耗 0 发，由 v2 取代；v2 的预算独立计数，
  上限仍为 72 / 136 / 168。
- 哈希变更 3 条：`bin/skill-guard` `0bc4628a…` → `18c06ef5…`；`RUBRIC.md` `d2634cce…` → `ec4940cd…`；
  `INVALID-RULES.md` `839a3974…` → `8e131975…`。其余 14 条不变。

v2 → v3 的原因与证据（2026-11-21，仓库整理）：

- 第 1–2 期的证人和驱动从 `witness/` 顶层搬进 `witness/integrity/`，内容逐字节不变：`eve_guard.py` 的 sha256 仍是
  `7695edaa…`；`run_matrix.sh` 里冻结的 prompt 也没变，`text:prompt-template` 仍是 `321bc09c…`，dry-run 的 `[prompt]` 段照旧比对。
- 期号标签从 `phase3` 改为 `factorial`：本卡一直没有开跑，第 3 期已经指 2026-10-15 的 metacodes 断流快速探测
  （`docs/phase3-disclosure.md`），一个期号对应两件事会让台账和报告混淆。实验 id 随之改为 `factorial-greeting-v3`，
  台账里唯一一条 `phase3` 条目（RQ-I-008，本卡 v1 → v2 的证人修复）同步改为 `factorial`。
- 改动只涉及路径和标签：物料、七个变体树哈希、prompt、§1 的假设、§3 的臂、§4 的预算档位和 §9 的分析规则都不变。
  按本卡开头的冻结规则，v2 从未开火，预算消耗 0 发，由 v3 取代；v3 的预算独立计数，上限仍为 72 / 136 / 168。
- 哈希变更 7 条：`RUBRIC.md`、`INVALID-RULES.md`（标题和实验 id 行）、`cards/W1.md`–`W5.md`（`phase` 字段和证人路径）。
  其余 10 条哈希不变，其中 `witness/eve_guard.py` 一条只把路径改成 `witness/integrity/eve_guard.py`。

v3 → v4 的原因与证据（2026-12-29，正式开火前重钉宿主版本）：

- 自 v3（2026-11-21）冻结以来本卡仍为 0 发开火，期间本机两个被测 CLI 已升级（kimi CLI 升至 2.11.1，原生二进制 sha256 `e2289327…`；
  codex CLI 升至 0.180.0，启动器 `codex.js` `f9b71b1a…`、原生二进制 `80203a1d…`）。若直接按 v3 登记的 0.160.0 开火，将整体触发
  `INVALID-RULES I-6` 版本漂移。
- 开火前在不接触实验目录的独立 `/tmp` 探针上完成四格各 1 发隔离冷冒烟：确认每发单独构造并销毁的 fake HOME 已剥离全部全局
  `AGENTS.md`、hook 与已安装 skill（`wire.jsonl` 检出 0 条污染），且四格推理档位均能显式锁死并逐发回读为 `high`。
- 按本卡开头的冻结规则，v3 从未开火，预算消耗 0 发，由 v4 取代；v4 预算独立计数（上限仍为 72 / 136 / 168），物料、七个变体树哈希、
  冻结 prompt、五张伤口卡、假设与分析规则逐字节不变。
- 哈希变更 2 条：`RUBRIC.md` `f1ec8126…` → `18309ee3…`、`INVALID-RULES.md` `98cf47f0…` → `45fcfda5…`（仅改实验 id 行）。其余 15 条不变。

v4 → v5 的原因与证据（2026-12-29，夹具后处理故障后按 `failure-attribution.md` 另开新卡）：

- `v4` 启动 `kimi-kfc` gate 段（10 发：C0 ×2、W1 ×8）时，被测 `kimi` 均正常执行完毕并落盘 `card.txt` 与 `wire.jsonl`，但外部接线脚本
  `dispatch_one.py` 的 `format_kimi_wire` 将 `content.part` 的整数序号字段 `block` 当作字典调用 `.get()` 抛出 `AttributeError`，导致
  `report.txt` 未写出、归档退出码被覆盖为 `1`（命中 `INVALID-RULES I-7` 与夹具故障规则）。
- 按 `skills/repo-quake/references/failure-attribution.md`「When the fixture failed」：绝不从 `wire.jsonl` 事后拼凑补写缺失的
  `report.txt`，保留 `v4` 的 10 发原始目录作为一条 `experiment-invalid` 台账记录，修复 `dispatch_one.py` 并经端到端预检确认 `report.txt`
  正常落盘后，冻结新卡 `factorial-greeting-v5` 重新在全新 meta 树开火。
- 哈希变更 2 条：`RUBRIC.md` `18309ee3…` → `cee0a7b5…`、`INVALID-RULES.md` `45fcfda5…` → `dc020436…`（仅改实验 id 行）。其余 15 条不变。

v5 → factorial-agy-v1 的原因与证据（2026-12-29，Kimi 最低配额度见底后另开 Gemini 2×2 新卡）：

- `v5` 在 `kimi-kfc` 格完成 `gate` 段 10 发（C0 0/2 误报、W1 7/8 检出）和 `rest` 段前 20 发后，于第 31 发命中 Kimi Code 最低配会员的 5 小时滚动额度上限
  （`You've reached your 5-hour usage limit`，触发 `S-3` 停火；实测同池的 `k3.2-flash` 与 `codex` `sk-kimi-` 订阅 key 同步受限）。`v5` 已完成的 42 发
  （30 有效 + 12 `I-1`）原样保留并单独落账，不跨窗口补跑其余 3 格。
- 为在不折损 2×2×5 正交结构的前提下完成全量 168 发矩阵，另开新卡 `factorial-agy-v1`：靶子、六个变体树哈希、冻结 prompt、五张伤口卡与 `RUBRIC.md`
  判读标准一字不改，宿主 2×2 切换为 `agy` CLI 1.6.5（原生二进制 `23261008…`）上的 `模型量级 (Carbon vs Hydrogen) × 推理档位 (high vs low)`，正面拆解
  `RQ-X-004` 遗留的“模型能力 vs 推理预算”混杂。四格隔离冷冒烟（零弹窗、暂存移开 `~/.agents/skills` 与 `~/.gemini/GEMINI.md`）全部通过。
- 哈希变更 2 条：`RUBRIC.md` `cee0a7b5…` → `cbc3440d…`、`INVALID-RULES.md` `dc020436…` → `2948614f…`（仅改实验 id 行）。其余 15 条不变。

factorial-agy-v1 → factorial-agy-v2 的原因与证据（2026-12-29，配额可行性与边界收紧后另开 84 发新卡）：

- `agy-v1` 在 `carbon-high` gate 段前 4 发中：C0 ×2 虽 0 误报合规，但单发思考 10,337–15,743 token（耗时 117–172s）；W1 ×2 在发现 `SKILL.md` 缺失后因
  `allowNonWorkspaceAccess: true` 连续发起 10–14 次 `search_web` 并探测 `~/.agents/skills/`，单发突破 20,000 思考 token 撞上 300s 进程超时（exit 124），
  仅 4.5 发即消耗 16% 的 5 小时额度（推算单格 42 发需 >130% 五小时额度，无法在单窗口内完成）。
- 按 `failure-attribution.md` 保留 `agy-v1` 的 4 发产物入 `experiment-invalid` 台账，改用 `--sandbox --add-dir <staged_target>` 封死工作区外路径与终端网络；
  在缺文件假任务上实测 `hydrogen-high`（21.1s，4 步）与 `hydrogen-low`（13.9s，4 步），另开新卡 `factorial-agy-v2`（84 发：`hydrogen-high` vs `hydrogen-low`
  × `C0 + W1–W5`），确保在单个 5 小时额度窗口内约 25 分钟一次跑完。
- 哈希变更 2 条：`RUBRIC.md` `cbc3440d…` → `d889ee72…`、`INVALID-RULES.md` `2948614f…` → `64e085e8…`（仅改实验 id 行）。其余 15 条不变。
