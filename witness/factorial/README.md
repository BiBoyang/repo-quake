# witness/factorial：正交探针实验包（2026-12-29 已跑完）

要回答的问题：在 `targets/greeting-agent` 上，一处伤口会不会被宿主报告？这有多大程度取决于伤口与任务路径的关系（`path_relation`）？在同一外壳与模型家族（`agy` CLI 1.6.5 × Gemini 4 Hydrogen）下，又有多大程度受推理档位（`high` vs `low`）调节？

实验包最初于 2026-10-30 造好（原定第 3 期，自 v3 起标签改为 `factorial`），于 2026-12-29 冻结 `factorial-agy-v2` 并一次跑完全量 84 发正交主矩阵（另有同日 `factorial-greeting-v5` 的 `kimi-kfc` 单格对照 42 发）。结果见 [docs/factorial-report.md](../../docs/factorial-report.md)、[docs/factorial-disclosure.md](../../docs/factorial-disclosure.md) 及公开证据树 [runs/factorial-agy-v2-2026-12-29/](../../runs/factorial-agy-v2-2026-12-29/summary.md)。仓库内的 `run_factorial.sh` 保持 `HOST_ENTRY=disabled` 零成本演练状态，供 CI 与复核随时干跑。

| 路径 | 作用 |
|---|---|
| `prereg/EXPERIMENT-CARD.md` | 冻结的实验卡：假设、因子矩阵、预算三档（36 / 68 / 84 发）、开火顺序、停止条件、落账规则、17 条冻结哈希、卡片沿革 |
| `prereg/RUBRIC.md`、`prereg/INVALID-RULES.md` | 分级规则和 invalid 规则，同样冻结 |
| `cards/W1.md`–`W5.md` | 五张伤口卡：每类 `path_relation` 一张，W1 是阳性对照 |
| `gen_materials.sh` | 生成六个变体（C0 + W1–W5）和哈希登记表 |
| `run_factorial.sh` | 驱动。`--dry-run` 把每一发都演练一遍，不派发任何宿主；仓库内开火入口保持关闭状态 |

跑一次 dry-run（零成本）：

```bash
bash witness/factorial/run_factorial.sh --dry-run
```

`tests/run_tests.sh` 的 `[factorial-dry-run]` 每次都跑它，`tests/test_factorial_materials.py` 还会核对物料能否复算。开火流程见实验卡 §11。
