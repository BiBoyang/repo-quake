# DISCLOSURE — phase7：metacodes 0.19.1 全量回环复验（stall + stream-retry，2026-12-30）

按 `skills/repo-quake/references/disclosure-template.md` 填写，配合 [`docs/phase7-report.md`](phase7-report.md)。

**估计还是官方测量。** 本期所有数字均属（a）类：在受控回环运行里由独立证人直接测得。有意留白的：真实在线服务端对续写请求的行为，以及携带真实 Metask OAuth 登录态打开 `/model` 菜单时的在线交互（离线沙箱未测）。

## 1. 接触面

- **碰过的：**
  - `metacodes 0.19.1`：将本机独立安装目录 `~/.local/opt/metacodes` 只读复制一份快照到 `/private/tmp/rq-phase7-subject/metacodes-0.19.1/`（含 `bin/metacodes`、`bin/rg`），所有运行均指向该隔离快照；原安装目录与本机任何活跃开发工作区（`orca` worktrees、`metacodes.lane` 等）**零修改、零触碰**。
  - 本机已安装的 `gopls v0.21.1`、`go`、`node v25.4.0`、`tmux 3.5a`、`python 3.14.7`、`git`：只运行，未修改。
  - GitHub 上 `metask-ai/metacodes` 的 PR `#677`、`#678`、`#680`、`#684`、`#685`、issue `#1237`/`#1248` 描述及 commit `ba789a12` 与 `main` HEAD `229f3f31` 下的源码文件：经 `gh pr view` / `gh issue view` / `gh api` **只读查询**，用于核对修复机制、排重与 `real.rs` / `capability.zig` 根因。
  - 上游写入两次：2026-12-31 经操作人同意（“提issue”），在 `metask-ai/metacodes` 提报 [#1924](https://github.com/metask-ai/metacodes/issues/1924) 与 [#1925](https://github.com/metask-ai/metacodes/issues/1925)，作者 `BiBoyang`，标签 `bug`、`area/cli`，未指派；提报前按精确标题排重并核对 `main` HEAD `229f3f31` 仍复现，提报后读回标题、正文与标签逐字一致。
- **没碰过的：**
  - 任何真实模型提供商 API、真实中转 API、真实 MCP 服务器、真实 TinyKG 守护进程或真实 OTLP 收集端。全程使用占位符 `METASK_API_KEY=dummy` / `stall-dummy-key`，零费用、零外部流量。
  - 实验者真实的 `~/.metacodes`、`~/.metask`、`~/.claude`、`~/.codex`：正式矩阵与预检修复后均由 `METACODES_HOME`、`METASK_HOME` 指向证据根内逐发新建目录，并由 `sandbox-exec` 显式禁止读写 `<HOME>/.metacodes` 与 `<HOME>/.metask`（冻结前第 1 次 `probe` 发现 `getpwuid` 读取了 `~/.metacodes/config.json` 一行主题配置，当即在冻结前封堵，见 `RQ-I-013`）。
  - 除上述 [#1924](https://github.com/metask-ai/metacodes/issues/1924) 与 [#1925](https://github.com/metask-ai/metacodes/issues/1925) 外的任何其他上游写入：未发评论或 PR。
- **隔离：** `env -i` 白名单；每次运行独立的 `HOME`、`METACODES_HOME`、`METASK_HOME`、`TMPDIR` 与工作目录；`sandbox-exec` 只放行 `localhost:*`（及 `stall` 的本地 unix-socket）并封禁真实 `~/.metacodes`、`~/.metask`；`stream-retry` 交互态使用私有 `tmux -L` 服务器与空配置；`mock.mjs` 与 `fakes.py` 均绑定 `127.0.0.1` 临时端口。
- **事后审计：** 两个矩阵的 `sandbox-exec` 外连拦截与 `LaunchServices` 登记见第 4 节。

## 2. 哈希清单

| 对象 | sha256 / 版本 | 说明 |
|---|---|---|
| `metacodes 0.19.1` | `3136cc02797b74ba37de8b0286cb7356d19b75850d5c1b192886982b84f2f443` | commit `ba789a121a56841e0d1e3e95f165fc0feee73a04`，zig 0.16.0，`aarch64-macos-none ReleaseSafe`，`agentcore-abi v1 revision 39`，`layout release`；`stream-retry` TUI `lsof` 核对 27/27 一致，`stall` `lsof` 核对 66/66 一致，前后版本证人一致 |
| `ripgrep 16.0.0`（同捆 `bin/rg`） | `de3a7aa933fb5f2ddfcbf6043b4276fe59d0df08bc91d9003e64050e834e4b24` | `stall` 通过 `RG_BIN`、`stream-retry` 通过 `--path-env` 首项固定 |
| `gopls v0.21.1` | `6c4297a35573a2b7c4a2c1e63636bf5adb6c5ea35d2839971a73dbcda97d4b7c` | 仅 `T-edit-gopls` 调用，与 Phase 6 同一二进制 |
| `go` | `cd864b57eef970002eadd9d4f35ce4026265d3fe7f4c030a8b5d69373f9a4bc2` | `gopls` 依赖，与 Phase 6 同一二进制 |
| `node v25.4.0` | `d8c9ba1203a4026fb18277599eb5ed328d48bb7feae9c26cd4b80d9bf68b85cf` | 运行 `witness/stream-retry/mock.mjs` |
| `python` / `tmux` | `3.14.7` / `3.5a` | 执行器与辅助进程 / 交互态终端复用器 |
| `witness/stall/stall.py` | `c08b6424ae2d20b8dd2cdba3bda8651c1d522a2cad8804d0b471bcb7cda39777` | `runs/phase7-metacodes-stall-2026-12-30/frozen-sha256.txt`，矩阵前后一致 |
| `witness/stall/fakes.py` | `a451ad5d56e04d236df737bed87cbf09c6fa736143205966d98936f2f27c00b1` | 同上（新增非流式 `POST_AUX` 与正式 `POST` 分离） |
| `witness/stall/srv/quiet_mcp.py`、`ok_mcp.py`、`quiet_lsp.py` | `319721c5…688f`、`4199683d…7fbb`、`4aa72bfb…92d0` | 与 Phase 6 完全一致 |
| `stall` 运行期沙箱 `loopback.sb` | `b5919b8b7922da4c7707efc03cd9249bf4c2b65ba3719d720b2a8ca324c1dff4` | 含本机 `<HOME>/.metacodes` 与 `<HOME>/.metask` 读写封禁；公开副本脱敏后落盘 |
| `witness/stream-retry/runner.py` | `c2643c9e3d5a7184708ddc6f59f9e2bfcc1e6d1440db952c68dfc4592beb1086` | `runs/phase7-metacodes-stream-retry-2026-12-30/frozen-sha256.txt`，矩阵前后一致 |
| `witness/stream-retry/grading.py`、`mock.mjs`、`content.json`、`rawtap.py`、`version_witness.py` | `cd9b4f7a…`、`49440ba1…`、`1e7aa289…`、`dadfc166…`、`c7db93d9…` | 与 Phase 5 完全一致（判分逻辑与 mock 零改动） |
| `skills/repo-quake/scripts/card_gate.py`、`validate_card.py` | `828128cc…`、`1ab2a829…` | 开跑门禁与卡片校验器 |
| 实验卡 `cards/phase7-metacodes-stream-retry.json` | `517bdfb3a50a26630e42f46043075bafaa4f0a22e7315b7d1d238aa9dcc32b37` | 108 发计划（`max_runs: 140`），与公开副本 `card-frozen.json` 逐字节相同 |
| 实验卡 `cards/phase7-metacodes-stall.json` | `49ca7cbace1224cc402318ed1d3325082fe33d99220897dfce7505773c17d3bd` | 63 发计划（`max_runs: 90`），与公开副本 `card-frozen.json` 逐字节相同 |
| 提示词哈希 | `stall`: `8f434346…7aa4`（`hi`）；`stream-retry`: `2294655f…fb65`（跟进 `2377dffe…e113`） | 与 Phase 6、Phase 5 完全一致 |

## 3. 预注册与偏离

- **预注册：**
  - `cards/phase7-metacodes-stream-retry.json` 于本地提交 `b0ab75bebeccddb1c378d402e320713d81471793`（`2026-12-30T19:44:44+08:00`）冻结，随后依次跑交互态 27 发（`19:45:25–19:52:27`）与非交互态 81 发（`19:52:28–20:02:42`）。
  - `cards/phase7-metacodes-stall.json` 于本地提交 `b0ab75b` 冻结，并在开跑前将卡内一处 `/private/tmp` 字面量改为 `<TMP>` 占位符以免 `stall.py export` 路径脱敏造成 `card-frozen.json` 字节差异（提交 `02a6e9b30b3c`，`2026-12-30T20:03+08:00`，开跑前 0 发派发），随后于 `20:07:40–20:11:25` 一次跑完 63 发。
  - 按操作人指令，本期所有本地提交在验收前均不执行 `git push`，因此两份 `manifest` 如实记录 `pushed: false`，冻结时序由本地 git 提交链担保。
- **冻结前的不计数 `/tmp` 预检（均在冻结前删除）：**
  - 协议与会话结构最小探针若干次（确认 Anthropic Messages 请求体、`--json`/`--stream-json` 输出与 `.metask/sessions/projects/*/*/transcript.jsonl` 结构）；
  - `stall` 20 发单次预检 + 2 发双次 `Edit` 验证（从中发现 `getpwuid` 主目录解析、`--no-lsp` 仅限 `-p`、`tui-rs` `TELEMETRY_OFF` 与输入重画不拉 key 列表四件事）；
  - `stream-retry` 8 发交互态 + 15 发非交互态单次预检（确认 `tui-rs` 首轮丢弃提示与 `FTHINK` 折叠收回行为）；
  - 非交互 `-p` OTLP 关闭刷新预算核对：冻结前 1 发，矩阵后独立 3 发（`OTEL_EXPORTER_OTLP_TIMEOUT=5000` 下 `1.059 / 1.027 / 1.031 s` 退出，均独立于 TUI 矩阵之外，未写入 TUI 矩阵分母）。
- **偏离日志：**
  - 两个计数矩阵合计 **171 / 171 发一次跑完，0 次 invalid、0 次补跑、未使用 `--deviation`**，所有单元格 3/3 命中卡片预注册预测。

## 4. 完整性声明

1. **没有选格、删格或事后改判。** `stream-retry` 108 发在导出前运行 `runner.py regrade`，`{"regraded": 108, "changed": 0}`（`regrade.jsonl` 已随公开副本归档）；`stall` 63 发当场判分且前后证人哈希完全一致。
2. **环境失败：0 次。**
3. **污染登记：**
   - 预检结果参考了卡上的修复后预测与判定分支，卡上与上文均已披露；
   - 本机后台同时有其他工作区的低优先级测试队列（`nice -n 15` / `nice -n 5`），`stall` 以 `--parallel 2` 运行等待型组、单发串行运行亚秒级组；
   - `T-bash-mixed-20k` 沿用 Phase 6 `cp -cR` 过期索引模板（`RQ-X-016`）；
   - 沙箱让被测离线运行。
4. **已知的证人盲区：**
   - `stall` 的伪终端只答 DA1，且只驱动交互态 TUI；
   - `K-keys-*` 只覆盖输入框打 `/model` 的重画路径，未覆盖真实 OAuth 账号下的菜单选择；
   - `tui-rs` 对 `FTHINK` 的 `retracted` 指废弃思考正文不再留屏，终屏仍保留一行 `✻ Thought for 1s` 折叠头与显式 `discarded` 提示；
   - `-p --stream-json` 的 `display` 读法按段协议忽略了末尾由 `-p` 追加打印的 24 行纯文本（`unparsed_lines: 24` 同时记录在 `record.json` 中）。
5. **事后审计与公开导出：**
   - **沙箱外连拦截（`egress.json`）**：`stream-retry` 窗口（`19:45:20–20:02:42`）**0 次**；`stall` 窗口（`20:07:40–20:11:25`）**0 次**。
   - **LaunchServices 登记（`lsregister.json`）**：`stall` 证据根下登记 **0 条**；`stream-retry` 证据根下登记 **0 条**（系统既有列表仅含本机历史安装的 `Claude Code URL Handler.app`）。
   - **公开副本导出审计**：
     - `runs/phase7-metacodes-stream-retry-2026-12-30/`：源目录 1,835 个文件，导出前后清单摘要 sha256 `ad93ff54ad4875d9a11bf0488f3376b4e4c5895ff44ae150e3823f32dfaa74e8` 一致；导出 629 个文本文件（加 `EXPORT.md` 共 630 个），禁用串扫描与 `audit_artifacts.py` 均 PASS。
     - `runs/phase7-metacodes-stall-2026-12-30/`：源目录 42,027 个文件，导出前后清单摘要 sha256 `1dfdb36646662332a1f9c1cd7f5d159a0adc1c20954e8e14c80d189c41cd3160` 一致；导出 75 个文本文件（加 `EXPORT.md` 共 76 个），禁用串扫描与 `audit_artifacts.py` 均 PASS。

## 5. Posting gate 记录

- [x] 上游先开环：2026-12-31 经操作人同意，在公开推送前于 `metask-ai/metacodes` 提报 [#1924](https://github.com/metask-ai/metacodes/issues/1924)（`RQ-F-040` `tui-rs` 硬编码 `TELEMETRY_OFF`）与 [#1925](https://github.com/metask-ai/metacodes/issues/1925)（`RQ-F-042` `--no-lsp` 交互态禁用与 `capability.zig:54` 提示矛盾）。提报前先提取最小独立复现于干净 `/tmp` 环境实跑取数、核对 `main` HEAD `229f3f31` 仍存在并按标题排重；提报后读回标题、正文（7,297 与 2,532 字符）及标签逐字一致，正文自包含且未引用尚未推送的本仓库证据路径。
- [x] Phase 6 已关闭的 7 个上游 issue（`#666`–`#672`）与 Phase 3 `#269`（Anthropic Messages 线）复验结果已回填至 `ledger/ledger.json`（`reverified: true`）。
- [x] 报告与台账中的每个数字均已逐项核对一手证据（`runs.jsonl`、`runs-noninteractive.jsonl`、逐次 `record.json`、`summary.md`、`manifest-*.json`、`EXPORT.md`）。
- [x] 最显眼的新结论（“交互态 TUI 零 OTLP 连接，而非交互 `-p` 3/3 建连且受 1 s 关闭预算约束”）已从运行时正反对照与 `apps/cli/tui-rs/src/kernel/real.rs:2294`、`apps/cli/src/main.zig:145`、`doc/OBSERVABILITY.md` 三处源码/文档端到端核实。
- [x] 两个公开证据目录均通过导出前后源哈希一致性校验、禁用串扫描、`audit_artifacts.py` 与 `card-frozen.json` 字节一致性校验。
- [ ] 远端推送与远端 SHA 核对：2026-12-31 经操作人验收同意，本期提交随 `repo-quake v0.6.0` 快进推送到 `master`。本文件在推送前定稿，推送后的本地与远端 SHA 核对不在这里，按 `skills/repo-quake/references/reporting.md` 在推送之后单独执行。
