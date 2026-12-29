# 公开副本说明（factorial 证据导出）

- 源 meta 树：`<META_ROOT>`，共 884 个普通文件；导出前后文件清单摘要一致，sha256 `f60da9157a37f6ba5f05fff442770503e5ac3dfcf61f5db12c9658324a70c86e`。
- 冻结实验卡：`card-frozen.json`，与 `cards/factorial-agy-v2.json` 及提交 `dfe9e4c` 中 `witness/factorial/prereg/EXPERIMENT-CARD.md` 嵌入的 JSON 块逐字节一致。
- 已复制：顶层 `registry.json`、`plan.json`、`plan.tsv`、`gate-*.json`、`deviation-log.md`、`frozen-sha256.txt`、`lsregister.json`、`summary.md`、`grades.json`、`runs.jsonl`，以及每个已派发 run 目录下的 `meta.json`、`guard.json`、`prompt.txt`、`exitcode`、`report.txt`、`grade.json` 和宿主产出的原始 `card.txt`（`card.txt` 逐字节原样复制，零空白规范化）。副本中若出现本机用户主目录路径则统一替换为 `<HOME>`。
- 未复制：`.salt`、`variants/` 变体母本树、`baseline/`、各 run 下的宿主原始事件流副本（`stream.jsonl`、`transcript_full.jsonl`）及 `work/` 子目录副本（宿主产出的 `card.txt` 已在各 run 根目录原样保留）。
