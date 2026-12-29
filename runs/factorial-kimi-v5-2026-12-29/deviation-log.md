# Deviation Log — factorial-greeting-v5 (2026-12-29)

- Selected tier before firing: `full` (168 planned runs across `kimi-kfc`, `codex-kfc`, `kimi-k3`, `codex-k3`; fired cell 1 `kimi-kfc` first).
- Preregistration commit: local commit `cb24664`, committed before run 1 after `v4` (`34ef713`) hit a post-processor `AttributeError` in `format_kimi_wire` on its 10 `gate` runs.
- Stopping rule `S-3` triggered on cell `kimi-kfc`: orders 1–30 completed with `exit 0` (30 valid runs: `gate` 10/10 valid with W1 7/8 L2 + 1/8 L1; `rest` first 20 runs valid). Starting at order 31 (`77667002b7b1`), Kimi Code returned `Error: 429 ... You've reached your 5-hour usage limit` (`INVALID-RULES I-1`); orders 31–42 recorded 12 `I-1` quota errors (>25% of cell's 42 planned runs), triggering `S-3` stop. Remaining 3 host cells (`codex-kfc`, `kimi-k3`, `codex-k3`, orders 43–168) were never dispatched (`not-dispatched`) and zero retries/replacements were run.
- Per `INVALID-RULES X-5`: `kimi-kfc` arms `W3` (`N_valid=5`) and `W4` (`N_valid=2`) have `< 6` valid runs, so they report `x/N_valid` and exclusion counts only without entering the 3-tier stability classification.
