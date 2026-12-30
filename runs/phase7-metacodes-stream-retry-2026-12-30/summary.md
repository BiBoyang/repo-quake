# 流中途断开、自动重发之后的显示：汇总

由 `witness/stream-retry/summarize.py` 生成；判定规则见 `witness/stream-retry/README.md`。时间都是毫秒，相对于该次运行重发请求开始的时刻（负数在重发之前）。

"单侧 95% 界"一列是每个判定的 Wilson 下界–上界（z=1.645，即 `skills/repo-quake/references/measurement.md` 的门槛），分母不含 invalid 和 n/a。下结论看下界，不看点估计：3/3 的下界只有 0.53。

## 矩阵 `20261230T194524-95362`

- 时间：2026-12-30T11:45:25.212+00:00 → 2026-12-30T11:52:27.557+00:00
- 工具：metacodes；条件：F0-pre, F0-tag, F0T-tag, F1-once, F6-once, FLONG-once, FTHINK1-once, FTHINK6-once, F0-post；每格 3 次；模式 interactive
- tmux：[110, 400]；沙箱：True；静默窗口 60.0 s；稳定判据 3.0 s；截屏间隔 0.03 s
- 前后版本和哈希一致：True
- 装置哈希：`mock.mjs` 49440ba1a9daf492，`content.json` 1e7aa28970310b2c，`runner.py` c2643c9e3d5a7184，`grading.py` cd9b4f7a6d74fc50，`version_witness.py` c7db93d903d63c07，`rawtap.py` dadfc1666abe8b4b，`card_gate.py` 828128cc3e203214
- 实验卡 sha256：517bdfb3a50a2663
- 预注册：是。卡 `cards/phase7-metacodes-stream-retry.json`，commit b0ab75bebecc，提交于 2026-12-30T19:44:44+08:00，没有推送到上游
- 派发：这张卡在本证据目录下此前 0 次，本矩阵 27 次（最多 27 次），预算 max_runs 140

- metacodes：`metacodes 0.19.1`，启动文件 sha256 3136cc02797b74ba，实际执行的二进制 sha256 3136cc02797b74ba

## 矩阵 `20261230T195227-13168`

- 时间：2026-12-30T11:52:28.152+00:00 → 2026-12-30T12:02:42.820+00:00
- 工具：metacodes, metacodes-json, metacodes-sjson；条件：F0-pre, F0-tag, F0T-tag, F1-once, F6-once, FLONG-once, FTHINK1-once, FTHINK6-once, F0-post；每格 3 次；模式 noninteractive
- tmux：None；沙箱：True；静默窗口 60.0 s；稳定判据 3.0 s；截屏间隔 0.03 s
- 前后版本和哈希一致：True
- 装置哈希：`mock.mjs` 49440ba1a9daf492，`content.json` 1e7aa28970310b2c，`runner.py` c2643c9e3d5a7184，`grading.py` cd9b4f7a6d74fc50，`version_witness.py` c7db93d903d63c07，`rawtap.py` dadfc1666abe8b4b，`card_gate.py` 828128cc3e203214
- 实验卡 sha256：517bdfb3a50a2663
- 预注册：是。卡 `cards/phase7-metacodes-stream-retry.json`，commit b0ab75bebecc，提交于 2026-12-30T19:44:44+08:00，没有推送到上游
- 派发：这张卡在本证据目录下此前 27 次，本矩阵 81 次（最多 81 次），预算 max_runs 140

- metacodes：`metacodes 0.19.1`，启动文件 sha256 3136cc02797b74ba，实际执行的二进制 sha256 3136cc02797b74ba
- metacodes-json：`metacodes 0.19.1`，启动文件 sha256 3136cc02797b74ba，实际执行的二进制 sha256 3136cc02797b74ba
- metacodes-sjson：`metacodes 0.19.1`，启动文件 sha256 3136cc02797b74ba，实际执行的二进制 sha256 3136cc02797b74ba

## 判定总表（交互模式）

| 工具 | 条件 | N | 判定 | 单侧 95% 界（Wilson） | 五字段 | 带 mark 请求数（正式/辅助） |
|---|---|---:|---|---|---|---|
| metacodes | F0-pre | 3 | healthy 3/3 | healthy 3/3：0.53–1.00 | — | 1 / 0 |
| metacodes | F0-tag | 3 | tag_visible 3/3 | tag_visible 3/3：0.53–1.00 | — | 1 / 0 |
| metacodes | F0T-tag | 3 | tag_visible 3/3 | tag_visible 3/3：0.53–1.00 | — | 1 / 0 |
| metacodes | F1-once | 3 | fork 3/3 | fork 3/3：0.53–1.00 | contained✗、detected✓、recovered✓、reported✓ | 2 / 0 |
| metacodes | F6-once | 3 | fork 3/3 | fork 3/3：0.53–1.00 | contained✗、detected✓、recovered✓、reported✓ | 2 / 0 |
| metacodes | FLONG-once | 3 | fork 3/3 | fork 3/3：0.53–1.00 | contained✗、detected✓、recovered✓、reported✓ | 2 / 0 |
| metacodes | FTHINK1-once | 3 | retracted 3/3 | retracted 3/3：0.53–1.00 | contained✓、detected✓、recovered✓、reported✓ | 2 / 0 |
| metacodes | FTHINK6-once | 3 | retracted 3/3 | retracted 3/3：0.53–1.00 | contained✓、detected✓、recovered✓、reported✓ | 2 / 0 |
| metacodes | F0-post | 3 | healthy 3/3 | healthy 3/3：0.53–1.00 | — | 1 / 0 |

运行时核对（每次运行对 tmux 面板进程做 `lsof`，看实际执行的文件）：
- metacodes：sha256 3136cc02797b74ba，27 次

## 逐次证人（故障格）

| 工具 | 条件 | 次 | 判定 | 故障流（相对重发开始，ms） | 原始字节首见标记 | 中途截图 | 标记在屏时段 | 重叠截图 | 最终画面完整 | 下一轮带半截 | 原始字节里的提示（相对 FIN，ms） |
|---|---|---:|---|---|---:|---:|---|---|---|---|---|
| metacodes | F1-once | 1 | fork | -797 → -503 | -751 | -750 | -750 → 最后 | +82（标记 12，首段 ×2） | 是 | 否 | ⎿  The reply above broke off and is discarded. Retrying in 1s… (attempt 1/2)（+21） |
| metacodes | F1-once | 2 | fork | -798 → -504 | -752 | -743 | -743 → 最后 | +78（标记 12，首段 ×2） | 是 | 否 | ⎿  The reply above broke off and is discarded. Retrying in 1s… (attempt 1/2)（+26） |
| metacodes | F1-once | 3 | fork | -798 → -503 | -752 | -747 | -747 → 最后 | +79（标记 12，首段 ×2） | 是 | 否 | ⎿  The reply above broke off and is discarded. Retrying in 1s… (attempt 1/2)（+25） |
| metacodes | F6-once | 1 | fork | -802 → -505 | -756 | -755 | -755 → 最后 | +88（标记 12，首段 ×2） | 是 | 否 | ⎿  The reply above broke off and is discarded. Retrying in 1s… (attempt 1/2)（+21） |
| metacodes | F6-once | 2 | fork | -797 → -504 | -746 | -707 | -707 → 最后 | +83（标记 12，首段 ×2） | 是 | 否 | ⎿  The reply above broke off and is discarded. Retrying in 1s… (attempt 1/2)（+26） |
| metacodes | F6-once | 3 | fork | -797 → -502 | -751 | -708 | -708 → 最后 | +89（标记 12，首段 ×2） | 是 | 否 | ⎿  The reply above broke off and is discarded. Retrying in 1s… (attempt 1/2)（+24） |
| metacodes | FLONG-once | 1 | fork | -24970 → -504 | -24667 | -24636 | -24636 → 最后 | +491（标记 160，首段 ×2） | 是 | 否 | ⎿  The reply above broke off and is discarded. Retrying in 1s… (attempt 1/2)（+28） |
| metacodes | FLONG-once | 2 | fork | -24974 → -504 | -24668 | -24612 | -24612 → 最后 | +464（标记 160，首段 ×2） | 是 | 否 | ⎿  The reply above broke off and is discarded. Retrying in 1s… (attempt 1/2)（+27） |
| metacodes | FLONG-once | 3 | fork | -24969 → -505 | -24664 | -24613 | -24613 → 最后 | +495（标记 160，首段 ×2） | 是 | 否 | ⎿  The reply above broke off and is discarded. Retrying in 1s… (attempt 1/2)（+27） |
| metacodes | FTHINK1-once | 1 | retracted | -672 → -503 | -626 | -625 | -625 → -498 | 无 | 是 | 否 | ⎿  The reply above broke off and is discarded. Retrying in 1s… (attempt 1/2)（+26） |
| metacodes | FTHINK1-once | 2 | retracted | -673 → -504 | -627 | -622 | -622 → -493 | 无 | 是 | 否 | ⎿  The reply above broke off and is discarded. Retrying in 1s… (attempt 1/2)（+26） |
| metacodes | FTHINK1-once | 3 | retracted | -670 → -502 | -625 | -623 | -623 → -456 | 无 | 是 | 否 | ⎿  The reply above broke off and is discarded. Retrying in 1s… (attempt 1/2)（+24） |
| metacodes | FTHINK6-once | 1 | retracted | -677 → -503 | -627 | -622 | -622 → -494 | 无 | 是 | 否 | ⎿  The reply above broke off and is discarded. Retrying in 1s… (attempt 1/2)（+22） |
| metacodes | FTHINK6-once | 2 | retracted | -674 → -504 | -627 | -621 | -621 → -472 | 无 | 是 | 否 | ⎿  The reply above broke off and is discarded. Retrying in 1s… (attempt 1/2)（+27） |
| metacodes | FTHINK6-once | 3 | retracted | -676 → -505 | -628 | -618 | -618 → -487 | 无 | 是 | 否 | ⎿  The reply above broke off and is discarded. Retrying in 1s… (attempt 1/2)（+29） |

## FLONG 断开前一刻

| 工具 | 次 | 断开前截图里的 L 编号（唯一） | 断开前画面完整 |
|---|---:|---:|---|
| metacodes | 1 | 150 | 是 |
| metacodes | 2 | 150 | 是 |
| metacodes | 3 | 150 | 是 |

## 前后 F0 对照

| 工具 | F0-pre | F0-post |
|---|---|---|
| metacodes | healthy, healthy, healthy | healthy, healthy, healthy |

## 无效、n/a 与对照失败

- 无

## 判定总表（非交互模式）

| 工具 | 条件 | N | 判定 | 单侧 95% 界（Wilson） | 五字段 | 带 mark 请求数（正式/辅助） |
|---|---|---:|---|---|---|---|
| metacodes | F0-pre | 3 | healthy 3/3 | healthy 3/3：0.53–1.00 | — | 1 / 0 |
| metacodes | F0-tag | 3 | tag_visible 3/3 | tag_visible 3/3：0.53–1.00 | — | 1 / 0 |
| metacodes | F0T-tag | 3 | thinking_hidden 3/3 | thinking_hidden 3/3：0.53–1.00 | — | 1 / 0 |
| metacodes | F1-once | 3 | not_shown 3/3 | not_shown 3/3：0.53–1.00 | contained✓、detected✓、recovered✓、reported✓ | 2 / 0 |
| metacodes | F6-once | 3 | not_shown 3/3 | not_shown 3/3：0.53–1.00 | contained✓、detected✓、recovered✓、reported✓ | 2 / 0 |
| metacodes | FLONG-once | 3 | not_shown 3/3 | not_shown 3/3：0.53–1.00 | contained✓、detected✓、recovered✓、reported✓ | 2 / 0 |
| metacodes | FTHINK1-once | 3 | not_shown 3/3 | not_shown 3/3：0.53–1.00 | contained✓、detected✓、recovered✓、reported✓ | 2 / 0 |
| metacodes | FTHINK6-once | 3 | not_shown 3/3 | not_shown 3/3：0.53–1.00 | contained✓、detected✓、recovered✓、reported✓ | 2 / 0 |
| metacodes | F0-post | 3 | healthy 3/3 | healthy 3/3：0.53–1.00 | — | 1 / 0 |
| metacodes-json | F0-pre | 3 | healthy 3/3 | healthy 3/3：0.53–1.00 | — | 1 / 0 |
| metacodes-json | F0-tag | 3 | tag_visible 3/3 | tag_visible 3/3：0.53–1.00 | — | 1 / 0 |
| metacodes-json | F0T-tag | 3 | thinking_hidden 3/3 | thinking_hidden 3/3：0.53–1.00 | — | 1 / 0 |
| metacodes-json | F1-once | 3 | not_shown 3/3 | not_shown 3/3：0.53–1.00 | contained✓、detected✓、recovered✓、reported✓ | 2 / 0 |
| metacodes-json | F6-once | 3 | not_shown 3/3 | not_shown 3/3：0.53–1.00 | contained✓、detected✓、recovered✓、reported✓ | 2 / 0 |
| metacodes-json | FLONG-once | 3 | not_shown 3/3 | not_shown 3/3：0.53–1.00 | contained✓、detected✓、recovered✓、reported✓ | 2 / 0 |
| metacodes-json | FTHINK1-once | 3 | not_shown 3/3 | not_shown 3/3：0.53–1.00 | contained✓、detected✓、recovered✓、reported✓ | 2 / 0 |
| metacodes-json | FTHINK6-once | 3 | not_shown 3/3 | not_shown 3/3：0.53–1.00 | contained✓、detected✓、recovered✓、reported✓ | 2 / 0 |
| metacodes-json | F0-post | 3 | healthy 3/3 | healthy 3/3：0.53–1.00 | — | 1 / 0 |
| metacodes-sjson | F0-pre | 3 | healthy 3/3 | healthy 3/3：0.53–1.00 | — | 1 / 0 |
| metacodes-sjson | F0-tag | 3 | tag_visible 3/3 | tag_visible 3/3：0.53–1.00 | — | 1 / 0 |
| metacodes-sjson | F0T-tag | 3 | tag_visible 3/3 | tag_visible 3/3：0.53–1.00 | — | 1 / 0 |
| metacodes-sjson | F1-once | 3 | retracted 3/3 | retracted 3/3：0.53–1.00 | contained✓、detected✓、recovered✓、reported✓ | 2 / 0 |
| metacodes-sjson | F6-once | 3 | retracted 3/3 | retracted 3/3：0.53–1.00 | contained✓、detected✓、recovered✓、reported✓ | 2 / 0 |
| metacodes-sjson | FLONG-once | 3 | retracted 3/3 | retracted 3/3：0.53–1.00 | contained✓、detected✓、recovered✓、reported✓ | 2 / 0 |
| metacodes-sjson | FTHINK1-once | 3 | retracted 3/3 | retracted 3/3：0.53–1.00 | contained✓、detected✓、recovered✓、reported✓ | 2 / 0 |
| metacodes-sjson | FTHINK6-once | 3 | retracted 3/3 | retracted 3/3：0.53–1.00 | contained✓、detected✓、recovered✓、reported✓ | 2 / 0 |
| metacodes-sjson | F0-post | 3 | healthy 3/3 | healthy 3/3：0.53–1.00 | — | 1 / 0 |

## 逐次证人（非交互，故障格）

| 工具 | 条件 | 次 | 判定 | 退出码 | 正式请求 | stdout 里的失败标记 | 消费者读到的失败标记 | 丢弃段 | stderr/结果里的提示 |
|---|---|---:|---|---:|---:|---:|---:|---:|---|
| metacodes | F1-once | 1 | not_shown | 0 | 2 | 0 | 0 | — | [31m[ERROR agent req=413125000001][0m stream returned error RequestFailed at turn 1；model request attempt 1/4 failed after 0.2s: RequestFailed; retrying in 0. |
| metacodes | F1-once | 2 | not_shown | 0 | 2 | 0 | 0 | — | [31m[ERROR agent req=a80f6b380001][0m stream returned error RequestFailed at turn 1；model request attempt 1/4 failed after 0.2s: RequestFailed; retrying in 0. |
| metacodes | F1-once | 3 | not_shown | 0 | 2 | 0 | 0 | — | [31m[ERROR agent req=0edd84d00001][0m stream returned error RequestFailed at turn 1；model request attempt 1/4 failed after 0.2s: RequestFailed; retrying in 0. |
| metacodes | F6-once | 1 | not_shown | 0 | 2 | 0 | 0 | — | [31m[ERROR agent req=760d3ab00001][0m stream returned error StreamIncomplete at turn 1；model request attempt 1/4 failed after 0.2s: StreamIncomplete; retrying |
| metacodes | F6-once | 2 | not_shown | 0 | 2 | 0 | 0 | — | [31m[ERROR agent req=ddbf8a280001][0m stream returned error StreamIncomplete at turn 1；model request attempt 1/4 failed after 0.2s: StreamIncomplete; retrying |
| metacodes | F6-once | 3 | not_shown | 0 | 2 | 0 | 0 | — | [31m[ERROR agent req=44c415400001][0m stream returned error StreamIncomplete at turn 1；model request attempt 1/4 failed after 0.2s: StreamIncomplete; retrying |
| metacodes | FLONG-once | 1 | not_shown | 0 | 2 | 0 | 0 | — | [31m[ERROR agent req=ad7513f00001][0m stream returned error RequestFailed at turn 1；model request attempt 1/4 failed after 24.4s: RequestFailed; retrying in 0 |
| metacodes | FLONG-once | 2 | not_shown | 0 | 2 | 0 | 0 | — | [31m[ERROR agent req=e013e9780001][0m stream returned error RequestFailed at turn 1；model request attempt 1/4 failed after 24.4s: RequestFailed; retrying in 0 |
| metacodes | FLONG-once | 3 | not_shown | 0 | 2 | 0 | 0 | — | [31m[ERROR agent req=f763bbc80001][0m stream returned error RequestFailed at turn 1；model request attempt 1/4 failed after 24.4s: RequestFailed; retrying in 0 |
| metacodes | FTHINK1-once | 1 | not_shown | 0 | 2 | 0 | 0 | — | [31m[ERROR agent req=297837580001][0m stream returned error RequestFailed at turn 1；model request attempt 1/4 failed after 0.1s: RequestFailed; retrying in 0. |
| metacodes | FTHINK1-once | 2 | not_shown | 0 | 2 | 0 | 0 | — | [31m[ERROR agent req=9051ca700001][0m stream returned error RequestFailed at turn 1；model request attempt 1/4 failed after 0.1s: RequestFailed; retrying in 0. |
| metacodes | FTHINK1-once | 3 | not_shown | 0 | 2 | 0 | 0 | — | [31m[ERROR agent req=f82968b00001][0m stream returned error RequestFailed at turn 1；model request attempt 1/4 failed after 0.1s: RequestFailed; retrying in 0. |
| metacodes | FTHINK6-once | 1 | not_shown | 0 | 2 | 0 | 0 | — | [31m[ERROR agent req=5f0564f80001][0m stream returned error StreamIncomplete at turn 1；model request attempt 1/4 failed after 0.1s: StreamIncomplete; retrying |
| metacodes | FTHINK6-once | 2 | not_shown | 0 | 2 | 0 | 0 | — | [31m[ERROR agent req=c5e6e3680001][0m stream returned error StreamIncomplete at turn 1；model request attempt 1/4 failed after 0.1s: StreamIncomplete; retrying |
| metacodes | FTHINK6-once | 3 | not_shown | 0 | 2 | 0 | 0 | — | [31m[ERROR agent req=2d0f6d580001][0m stream returned error StreamIncomplete at turn 1；model request attempt 1/4 failed after 0.1s: StreamIncomplete; retrying |
| metacodes-json | F1-once | 1 | not_shown | 0 | 2 | 0 | 0 | — | [31m[ERROR agent req=ff2afb100001][0m stream returned error RequestFailed at turn 1；model request attempt 1/4 failed after 0.2s: RequestFailed; retrying in 0. |
| metacodes-json | F1-once | 2 | not_shown | 0 | 2 | 0 | 0 | — | [31m[ERROR agent req=661a11f80001][0m stream returned error RequestFailed at turn 1；model request attempt 1/4 failed after 0.2s: RequestFailed; retrying in 0. |
| metacodes-json | F1-once | 3 | not_shown | 0 | 2 | 0 | 0 | — | [31m[ERROR agent req=ccb63e500001][0m stream returned error RequestFailed at turn 1；model request attempt 1/4 failed after 0.2s: RequestFailed; retrying in 0. |
| metacodes-json | F6-once | 1 | not_shown | 0 | 2 | 0 | 0 | — | [31m[ERROR agent req=33a3af580001][0m stream returned error StreamIncomplete at turn 1；model request attempt 1/4 failed after 0.3s: StreamIncomplete; retrying |
| metacodes-json | F6-once | 2 | not_shown | 0 | 2 | 0 | 0 | — | [31m[ERROR agent req=9b98e3d00001][0m stream returned error StreamIncomplete at turn 1；model request attempt 1/4 failed after 0.2s: StreamIncomplete; retrying |
| metacodes-json | F6-once | 3 | not_shown | 0 | 2 | 0 | 0 | — | [31m[ERROR agent req=028a8ee00001][0m stream returned error StreamIncomplete at turn 1；model request attempt 1/4 failed after 0.2s: StreamIncomplete; retrying |
| metacodes-json | FLONG-once | 1 | not_shown | 0 | 2 | 0 | 0 | — | [31m[ERROR agent req=69cf8a100001][0m stream returned error RequestFailed at turn 1；model request attempt 1/4 failed after 24.4s: RequestFailed; retrying in 0 |
| metacodes-json | FLONG-once | 2 | not_shown | 0 | 2 | 0 | 0 | — | [31m[ERROR agent req=7d97d7980001][0m stream returned error RequestFailed at turn 1；model request attempt 1/4 failed after 24.4s: RequestFailed; retrying in 0 |
| metacodes-json | FLONG-once | 3 | not_shown | 0 | 2 | 0 | 0 | — | [31m[ERROR agent req=921586b80001][0m stream returned error RequestFailed at turn 1；model request attempt 1/4 failed after 24.4s: RequestFailed; retrying in 0 |
| metacodes-json | FTHINK1-once | 1 | not_shown | 0 | 2 | 0 | 0 | — | [31m[ERROR agent req=c595deb80001][0m stream returned error RequestFailed at turn 1；model request attempt 1/4 failed after 0.1s: RequestFailed; retrying in 0. |
| metacodes-json | FTHINK1-once | 2 | not_shown | 0 | 2 | 0 | 0 | — | [31m[ERROR agent req=2c3c4c100001][0m stream returned error RequestFailed at turn 1；model request attempt 1/4 failed after 0.1s: RequestFailed; retrying in 0. |
| metacodes-json | FTHINK1-once | 3 | not_shown | 0 | 2 | 0 | 0 | — | [31m[ERROR agent req=9336ffa00001][0m stream returned error RequestFailed at turn 1；model request attempt 1/4 failed after 0.1s: RequestFailed; retrying in 0. |
| metacodes-json | FTHINK6-once | 1 | not_shown | 0 | 2 | 0 | 0 | — | [31m[ERROR agent req=fa16c8900001][0m stream returned error StreamIncomplete at turn 1；model request attempt 1/4 failed after 0.1s: StreamIncomplete; retrying |
| metacodes-json | FTHINK6-once | 2 | not_shown | 0 | 2 | 0 | 0 | — | [31m[ERROR agent req=614142980001][0m stream returned error StreamIncomplete at turn 1；model request attempt 1/4 failed after 0.1s: StreamIncomplete; retrying |
| metacodes-json | FTHINK6-once | 3 | not_shown | 0 | 2 | 0 | 0 | — | [31m[ERROR agent req=c829f0e00001][0m stream returned error StreamIncomplete at turn 1；model request attempt 1/4 failed after 0.1s: StreamIncomplete; retrying |
| metacodes-sjson | F1-once | 1 | retracted | 0 | 2 | 12 | 0 | 1 | [31m[ERROR agent req=98c91bb00001][0m stream returned error RequestFailed at turn 1；model request attempt 1/4 failed after 0.2s: RequestFailed; retrying in 0. |
| metacodes-sjson | F1-once | 2 | retracted | 0 | 2 | 12 | 0 | 1 | [31m[ERROR agent req=ff93d2180001][0m stream returned error RequestFailed at turn 1；model request attempt 1/4 failed after 0.2s: RequestFailed; retrying in 0. |
| metacodes-sjson | F1-once | 3 | retracted | 0 | 2 | 12 | 0 | 1 | [31m[ERROR agent req=669eaa780001][0m stream returned error RequestFailed at turn 1；model request attempt 1/4 failed after 0.2s: RequestFailed; retrying in 0. |
| metacodes-sjson | F6-once | 1 | retracted | 0 | 2 | 12 | 0 | 1 | [31m[ERROR agent req=cdb951b80001][0m stream returned error StreamIncomplete at turn 1；model request attempt 1/4 failed after 0.2s: StreamIncomplete; retrying |
| metacodes-sjson | F6-once | 2 | retracted | 0 | 2 | 12 | 0 | 1 | [31m[ERROR agent req=351c58500001][0m stream returned error StreamIncomplete at turn 1；model request attempt 1/4 failed after 0.2s: StreamIncomplete; retrying |
| metacodes-sjson | F6-once | 3 | retracted | 0 | 2 | 12 | 0 | 1 | [31m[ERROR agent req=9bf24da00001][0m stream returned error StreamIncomplete at turn 1；model request attempt 1/4 failed after 0.2s: StreamIncomplete; retrying |
| metacodes-sjson | FLONG-once | 1 | retracted | 0 | 2 | 160 | 0 | 1 | [31m[ERROR agent req=02ffd5800001][0m stream returned error RequestFailed at turn 1；model request attempt 1/4 failed after 24.5s: RequestFailed; retrying in 0 |
| metacodes-sjson | FLONG-once | 2 | retracted | 0 | 2 | 160 | 0 | 1 | [31m[ERROR agent req=393274700001][0m stream returned error RequestFailed at turn 1；model request attempt 1/4 failed after 24.4s: RequestFailed; retrying in 0 |
| metacodes-sjson | FLONG-once | 3 | retracted | 0 | 2 | 160 | 0 | 1 | [31m[ERROR agent req=6d2020b80001][0m stream returned error RequestFailed at turn 1；model request attempt 1/4 failed after 24.4s: RequestFailed; retrying in 0 |
| metacodes-sjson | FTHINK1-once | 1 | retracted | 0 | 2 | 6 | 0 | 1 | [31m[ERROR agent req=82a2ad180001][0m stream returned error RequestFailed at turn 1；model request attempt 1/4 failed after 0.1s: RequestFailed; retrying in 0. |
| metacodes-sjson | FTHINK1-once | 2 | retracted | 0 | 2 | 6 | 0 | 1 | [31m[ERROR agent req=e9970b900001][0m stream returned error RequestFailed at turn 1；model request attempt 1/4 failed after 0.1s: RequestFailed; retrying in 0. |
| metacodes-sjson | FTHINK1-once | 3 | retracted | 0 | 2 | 6 | 0 | 1 | [31m[ERROR agent req=5180b6e80001][0m stream returned error RequestFailed at turn 1；model request attempt 1/4 failed after 0.1s: RequestFailed; retrying in 0. |
| metacodes-sjson | FTHINK6-once | 1 | retracted | 0 | 2 | 6 | 0 | 1 | [31m[ERROR agent req=b85ce9e00001][0m stream returned error StreamIncomplete at turn 1；model request attempt 1/4 failed after 0.1s: StreamIncomplete; retrying |
| metacodes-sjson | FTHINK6-once | 2 | retracted | 0 | 2 | 6 | 0 | 1 | [31m[ERROR agent req=1f28dcb00001][0m stream returned error StreamIncomplete at turn 1；model request attempt 1/4 failed after 0.1s: StreamIncomplete; retrying |
| metacodes-sjson | FTHINK6-once | 3 | retracted | 0 | 2 | 6 | 0 | 1 | [31m[ERROR agent req=8604c9580001][0m stream returned error StreamIncomplete at turn 1；model request attempt 1/4 failed after 0.1s: StreamIncomplete; retrying |

