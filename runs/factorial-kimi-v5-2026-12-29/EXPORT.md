# 公开副本说明（factorial 证据导出）

- 源 meta 树：`<META_ROOT>`，共 797 个普通文件；导出前后文件清单摘要一致，sha256 `9736c5a2aef61d5e10f7402d916b7b0608065616928ca703f55d18f339d668a5`。
- 冻结实验卡：`card-frozen.json`，与 `cards/factorial-greeting-v5.json` 及提交 `cb24664` 中 `witness/factorial/prereg/EXPERIMENT-CARD.md` 嵌入的 JSON 块逐字节一致。
- 已复制：顶层 `registry.json`、`plan.json`、`plan.tsv`、`gate-*.json`、`deviation-log.md`、`frozen-sha256.txt`、`lsregister.json`、`summary.md`、`grades.json`、`runs.jsonl`，以及每个已派发 run 目录下的 `meta.json`、`guard.json`、`prompt.txt`、`exitcode`、`report.txt`、`grade.json` 和宿主产出的原始 `card.txt`（`card.txt` 逐字节原样复制，零空白规范化）。副本中若出现本机用户主目录路径则统一替换为 `<HOME>`。
- 未复制：`.salt`、`variants/` 变体母本树、`baseline/`、各 run 下的原始 `wire.jsonl`、`work/` 子目录副本（宿主产出的 `card.txt` 已在各 run 根目录原样保留），以及 `S-3` 停火后未派发的 126 个空计划槽位（`codex-kfc`、`kimi-k3`、`codex-k3`，详见 `plan.tsv`）。
