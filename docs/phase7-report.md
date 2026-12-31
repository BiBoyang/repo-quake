# repo-quake Phase 7 报告：metacodes 0.19.1 全量回环复验——Phase 6 七项修复与 TUI 改版后的断流重发（2026-12-30）

## 起因与定位

这一期用零 API 成本的本机回环双证人套件（`witness/stall/` 63 发 + `witness/stream-retry/` 108 发，共 **171 发计数运行**），对 **`metacodes 0.19.1`**（commit `ba789a121a56841e0d1e3e95f165fc0feee73a04`，Zig 0.16.0 `ReleaseSafe` 核心 + 内嵌 Rust `metacodes-tui` 静态库，`agentcore-abi` v1 rev 39）做一次全量回归与修复复验，回答两个在仓库里悬着的问题：

1. **Phase 6 报出的 7 个同步卡顿 / 固定开销 issue（[#666](https://github.com/metask-ai/metacodes/issues/666)–[#672](https://github.com/metask-ai/metacodes/issues/672)）在 2026-11-22 全部合入关闭后，在 `0.19.1` 发布构建上到底修干净了没有，有没有引入新的退化？**（此前台账 `RQ-F-025`–`RQ-F-031` 均注记“本仓库没有复验修复”。）
2. **Phase 5 测 `0.12.1-dev` 时明确把它定为“TUI 改版前的基线”（当时还是内置 Zig TUI，无备用屏幕，`attempt < 3` 不弹重发提示，`F1/F6/FLONG/FTHINK` 15/15 留屏 `fork` 且零提示）。现在 Rust `metacodes-tui`（`apps/cli/tui-rs`）已正式接管交互界面，断流自动重发后的屏幕与落盘会话还一致吗？**

全部运行只连本机 `127.0.0.1` 临时端口上的假网关与 mock，**零模型 API 调用、零外部网络请求**。`sandbox-exec` 同时封死外网出站与实验者真实的 `~/.metacodes`、`~/.metask` 读写。两张实验卡（[`cards/phase7-metacodes-stream-retry.json`](../cards/phase7-metacodes-stream-retry.json)、[`cards/phase7-metacodes-stall.json`](../cards/phase7-metacodes-stall.json)）均在各自矩阵开火前本地冻结提交；**171 发计数运行 0 次 invalid、0 次补跑、0 次外连拦截**，`stream-retry` 事后从落盘证据独立 `regrade` 108/108 零变化。

---

## 头条总览

### 一、Phase 6 七项卡顿/开销修复复验（`witness/stall`，21 臂 × 3 = 63 发）

| 上游条目（台账） | `0.13.1-dev`（Phase 6） | `0.19.1`（Phase 7 实测） | 复验结论 |
|---|---|---|---|
| [#666](https://github.com/metask-ai/metacodes/issues/666) / [#684](https://github.com/metask-ai/metacodes/pull/684)（`RQ-F-025`）：冷启动 `/v1/models` 无时限同步等 | 拖 5 s → 输入框 `5.05 s`（3/3）；不回 → `35 s` 不出输入框（3/3） | 拖 5 s → 输入框 `0.125–0.189 s`（`no_wait` 3/3）；永不回 → 输入框 `0.122–0.126 s`、退出 `0.054–0.069 s`（`no_wait` 3/3） | **已修**（冷启动也不再挡输入框） |
| [#667](https://github.com/metask-ai/metacodes/issues/667) / [#685](https://github.com/metask-ai/metacodes/pull/685)（`RQ-F-026`）：TinyKG 只收不答卡住启动 35 s | 输入框 `35.05 s`（`startup_waited_kg` 3/3，静默 L1） | 端口在 `0.024–0.042 s` 被后台连上，输入框 `0.123–0.130 s` 出现，`/exit` `0.058–0.075 s` 取消退出（`no_wait` 3/3） | **已修** |
| [#668](https://github.com/metask-ai/metacodes/issues/668) / [#684](https://github.com/metask-ai/metacodes/pull/684) + `tui-rs`（`RQ-F-027`）：打出 `/model` 在输入线程同步拉 key 列表 | 拖 5 s → 回显晚 `4.59 s`（3/3）；不回 → Ctrl+C 无效、`45.01 s` 靠看门狗杀进程（3/3） | `tui-rs` 输入重画路径不再发起 `/api/v1/keys` 请求（0/6），`zq` 回显 `0.011–0.021 s`，`/exit` `0.045–0.068 s`（`no_redraw_fetch` 6/6） | **已修**（重画路径根除网络调用） |
| [#671](https://github.com/metask-ai/metacodes/issues/671) / [#680](https://github.com/metask-ai/metacodes/pull/680)（`RQ-F-028` 上半）：HTTP MCP 退出时 `DELETE` 不回无限挂死 | `/exit` 后 `35 s` 不退，Ctrl+C 5 s 仍活着（`exit_blocked` 3/3，L0） | `DELETE` 送达后由 1 s 关闭时限兜底，`/exit` 在 **`1.071–1.094 s`** 干净退出（`exit_bounded` 3/3，L1） | **已修**（仍留 5 台 stdio MCP 每台 200 ms 睡眠 `1.075–1.099 s`，`#680` 明言未动） |
| [#671](https://github.com/metask-ai/metacodes/issues/671) / [#680](https://github.com/metask-ai/metacodes/pull/680)（`RQ-F-028` 下半）：HTTPS MCP TLS 握手卡住绕过启动超时且挂死退出 | 15 s 发不出首条消息、`/exit` 35 s 不退（`unbounded` 3/3，L1） | 输入框 `0.122–0.131 s`，spinner 写明 `Connecting to MCP servers…`，5 s 超时一到在 **`5.074–5.080 s`** 发出首条消息，`/exit` `0.056–0.067 s`（`first_message_waited_timeout` 3/3，**升至 L3**） | **已修** |
| [#669](https://github.com/metask-ai/metacodes/issues/669) / [#677](https://github.com/metask-ai/metacodes/pull/677)（`RQ-F-029`）：沉默 LSP 让每次 `Edit` 等满 8 s + 6 s ≈ 15 s | 单次 `Edit` 间隔 `14.892–14.939 s`（`edit_waited_both_limits` 3/3），每次都等 | 连续两次 `Edit`：第 1 次只等一个 8 s 基线窗口（**`8.283–8.291 s`**，跳过写后 6 s），标沉默后第 2 次 **`0.003–0.004 s`** 直接跳过（`edit_bounded_once` 3/3） | **已修** |
| [#670](https://github.com/metask-ai/metacodes/issues/670) / [#678](https://github.com/metask-ai/metacodes/pull/678)（`RQ-F-030`）：前台 `Bash` 固定 100 ms 睡眠地板 + 大仓重复全量 `git status` | `echo` 地板 `0.108–0.109 s`（3/3）；2 万文件过期索引 `touch` `2.39 s → 1.09 s → 0.98 s` | `echo` 间隔降至 **`0.014–0.030 s`**（地板 `0.014–0.016 s`，`no_poll_floor` 3/3）；2 万文件仓三次 `touch` 逐次衰减为 **`2.29–2.34 s → 0.91–1.01 s → 0.27–0.28 s`** | **已修** |
| [#672](https://github.com/metask-ai/metacodes/issues/672) / [#680](https://github.com/metask-ai/metacodes/pull/680)（`RQ-F-031` → **新发现 `RQ-F-040`**）：OTLP 收集端只收不答拖慢退出 | 配 2 s 超时退出等 `2.01–2.02 s`（默认 10 s 试跑 `10.02 s`） | **两层分化**：① 非交互 `-p`（Zig 入口）在 `OTEL_EXPORTER_OTLP_TIMEOUT=5000` 下建连送出 1,614 B 并按 1 s 关闭预算在 **`1.027–1.059 s`** 退出（3/3，证实 `#680` 核心修复生效）；② **交互态 `tui-rs` 硬编码 `TELEMETRY_OFF`（`real.rs:2294`），收集端连接数 `0/3`（`telemetry_inactive` 3/3），与 `doc/OBSERVABILITY.md` 矛盾** | **核心已修，但交互态 TUI 引入遥测失效新缺陷（`RQ-F-040`）** |

### 二、TUI 改版（`tui-rs`）前后的断流重发对照（`witness/stream-retry`，4 宿主 × 9 臂 × 3 = 108 发）

| 宿主模式 | 版本 | F0 前/后 | F0-tag | F0T-tag（思考阳性） | 正文断流（`F1` / `F6` / `FLONG`） | 纯思考断流（`FTHINK1` / `FTHINK6`） | 五字段变化（`0.12.1` → `0.19.1`） |
|---|---|---|---|---|---|---|---|
| **TUI**（交互） | `0.12.1`（内置 Zig TUI） | healthy 6/6 | 3/3 | tag_visible 3/3（终屏 6/6） | `fork` 9/9（**无提示**） | `fork` 6/6（整段思考留屏，**无提示**） | `reported: false` 15/15，`contained: false` 15/15 |
| **TUI**（交互） | **`0.19.1`（Rust `tui-rs`）** | healthy 6/6 | 3/3 | tag_visible 3/3（流式上屏，终屏折叠为 `Thought for 1s`，0/6 标记） | **`fork` 9/9，但全部带显式丢弃重发提示** | **`retracted` 6/6 + 显式丢弃重发提示**（终屏 0 标记） | **`reported` 从 0/15 翻转为 15/15 `true`**；纯思考断流 `contained` 从 0/6 翻转为 **6/6 `true`** |
| `-p` | `0.12.1` → **`0.19.1`** | healthy 6/6 | 3/3 | `thinking_hidden` 3/3 | `not_shown` 9/9（exit 0，stderr 报错+重发提示） | `not_shown` 6/6（同左） | 四字段不变；stderr 新增第 2 行明确写出 `retrying in 0.5s` |
| `-p --json` | `0.12.1` → **`0.19.1`** | healthy 6/6 | 3/3 | `thinking_hidden` 3/3 | `not_shown` 9/9 | `not_shown` 6/6 | 同上（结果行仍 `turns:1, continuations:0`，token 累加两次尝试） |
| `-p --stream-json` | `0.12.1` → **`0.19.1`** | healthy 6/6 | 3/3 | `tag_visible` 3/3（终屏 6/6） | `retracted` 9/9（段 0 `discarded`） | `retracted` 6/6（段 0 `discarded`） | 段协议判定不变；`-p --stream-json` 仍在 `run_end` 后追加打印纯文本末段（`unparsed_lines=24`，继承自 `0.12.1`） |

---

## 新发现的三个上游问题（`0.19.1`）

在复验旧账的同时，回环证人在 `0.19.1` 上抓到了三处新问题（前两处直接由 `0.13.1 → 0.19.1` 的 `tui-rs` 迁移引入）：

### 1. `RQ-F-040`：`tui-rs` 硬编码 `METASK_AGENTCORE_TELEMETRY_OFF`，交互态 OTLP 导出静默失效（3/3，已提 [#1924](https://github.com/metask-ai/metacodes/issues/1924)）

- **文档合同**：`doc/OBSERVABILITY.md`（`ba789a12` 第 29–34 行）明确给出交互态启动示例：
  ```sh
  OTEL_EXPORTER_OTLP_ENDPOINT=http://localhost:4318 \
  OTEL_SERVICE_NAME=metacodes \
  metacodes
  ```
- **实测证据**：
  - 在 `E-otlp-stall`（`OTEL_EXPORTER_OTLP_ENDPOINT=http://127.0.0.1:<port>`、`OTEL_EXPORTER_OTLP_TIMEOUT=2000`，交互态跑完一轮对话后 `/exit`）中，回环收集端收到的 TCP 连接数为 **`0/3`**（`collector_accepts_s: []`，`collector_bytes_in: 0`，判定 `telemetry_inactive` 3/3）。
  - 同一份 `0.19.1` 二进制、同一套沙箱与环境变量（仅把超时提高到 `OTEL_EXPORTER_OTLP_TIMEOUT=5000` 以同时检验 `#680` 的 1 s 关闭预算），改用非交互 `-p "hi"` 连跑 3 次：收集端 **`3/3` 收到连接与 `1,614` 字节的 OTLP trace 请求**（首连在启动后 `0.025–0.055 s`），且面对只收不答的收集端，进程总耗时严格被卡在 **`1.059 / 1.027 / 1.031 s`**（而不是 5 s 导出超时）。
- **根因定位**：旧 Zig CLI 入口（`apps/cli/src/main.zig:145`）传入 `.telemetry_on = uses_session`（会话态为 `true`，`-p` 至今走这条路）；而新 Rust TUI 内核桥接（`apps/cli/tui-rs/src/kernel/real.rs:2294`）写死了：
  ```rust
  settings.telemetry_code = raw::METASK_AGENTCORE_TELEMETRY_OFF;
  ```
  全 `apps/cli/tui-rs` 没有任何路径置 `TELEMETRY_ON`。结果 `#680` 给退出路径加的 1 s OTLP 刷新上限在内核层工作正常，但交互态 TUI 把整条 OTLP 导出通道悄悄关掉了，且无任何日志警告。

### 2. `RQ-F-042`：`--no-lsp` 被限制为仅限 `-p` 模式（交互态启动直接 exit 2），与二进制内置诊断文案自相矛盾（已提 [#1925](https://github.com/metask-ai/metacodes/issues/1925)）

- **实测证据**：Phase 6 的阴性对照 `T-edit-nolsp` 以 `metacodes --state-dir ... --base-url ... --no-lsp` 启动交互态 TUI。在 `0.19.1` 的冻结前预检中，进程当场以退出码 2 退出，终端输出：
  ```text
  error: --no-lsp requires -p/--print (headless mode) (use --help to list supported flags)
  ```
- **文案矛盾**：同一份 `0.19.1` 二进制内置的诊断提示仍写着：
  `language server integration is not available in this context (it is on by default in the main session; --no-lsp turns it off)`。
  CLI 参数层禁掉了交互主会话的 `--no-lsp`，既没有替代的交互态关闭开关（只能靠 `PATH` 里没有对应的语言服务器），也未同步修改这句内置提示。本期 `T-edit-nolsp` 在证人检测到 `--no-lsp` 仅限 headless 后，以“隔离 `PATH` 不含 `gopls`”作为无 LSP 阴性对照并记录 `no_lsp_flag_used: false`（`gaps_s` 为 `0.003 / 0.004 / 0.012 s`，`no_wait` 3/3）。

### 3. `RQ-I-013`（证人隔离发现）：`0.19.1` 在 macOS 上经 `getpwuid()` 解析默认目录，单纯 `env -i HOME=<fake>` 不再足以隔离真实 `~/.metacodes` 与 `~/.metask`

- 在冻结前的第 1 次 `runner.py probe` 预检中，尽管 `runner.py` 用 `env -i HOME=<fake_home>` 启动被测程序，TUI 首屏仍打印了 `⎿ <真实 HOME>/.metacodes/config.json: theme is ignored`，且 `0.19.1` 把会话文件迁到了 `$METASK_HOME/sessions/projects/<hash>/<id>/transcript.jsonl`。
- **修复并固化进双证人**：`witness/stall` 与 `witness/stream-retry` 现同时显式注入 `METACODES_HOME`、`METASK_HOME`、`TMPDIR`，把 `sandbox-exec` 配置升级为显式 `(deny file-read* file-write* (subpath "<HOME>/.metacodes") (subpath "<HOME>/.metask"))`，并在 `stream-retry` 同时扫描 `.metacodes` 与 `.metask` 两套会话路径。正式矩阵 108/108 抓到落盘 `transcript.jsonl`，真实主目录零触碰。

---

## 第一部分：`witness/stall` 逐组结果（63 发，0 invalid）

运行批次：`manifest-20261230T200740-54114.json`（2026-12-30 20:07:40–20:11:25 CST，`--parallel 2`，亚秒级 `precise` 组单发串行）。被测二进制 `lsof` 核对 66/66 一致（`S-models-warm` 每发启动两回），前后版本与证人哈希全部一致。

| 组 | N | `0.13.1` 判定 | `0.19.1` 判定 | Wilson 界 | 等级 | `0.19.1` 关键读数（逐发，秒） |
|---|---:|---|---|---|---|---|
| `C0-pre` | 3 | `healthy` 3/3 | `healthy` 3/3 | 0.53–1.00 | -,-,- | `box_s` 0.125/0.121/0.173；`reply` 0.025/0.021/0.018；`exit_s` 0.064/0.057/0.045 |
| `P-splash` | 3 | `startup_floor_seen` 3/3 | `startup_floor_seen` 3/3 | 0.53–1.00 | -,-,- | `box_s` 1.543/1.540/1.540 |
| `P-stdio5-exit` | 3 | `exit_paid_per_server` 3/3 | `exit_paid_per_server` 3/3 | 0.53–1.00 | -,-,- | `box_s` 0.124/0.124/0.123；`exit_s` 1.085/1.099/1.075 |
| `S-models-5s` | 3 | `startup_waited` 3/3 (L0) | **`no_wait` 3/3** | 0.53–1.00 | -,-,- | `models_get_s` 0.047/0.061/0.035；`box_s` 0.126/0.189/0.125；`exit_s` 0.064/0.057/0.064 |
| `S-models-stall` | 3 | `startup_blocked` 3/3 (L0) | **`no_wait` 3/3** | 0.53–1.00 | -,-,- | `models_get_s` 0.043/0.035/0.044；`box_s` 0.126/0.122/0.125；`exit_s` 0.069/0.068/0.054 |
| `S-models-warm` | 3 | `no_wait` 3/3 | `no_wait` 3/3 | 0.53–1.00 | -,-,- | `models_get_s` 0.031/0.032/0.038；`box_s` 0.120/0.070/0.072；`exit_s` 0.049/0.045/0.052 |
| `S-kg-stall` | 3 | `startup_waited_kg` 3/3 (L1) | **`no_wait` 3/3** | 0.53–1.00 | -,-,- | `kg_accepts_s` 0.042/0.025/0.024；`box_s` 0.130/0.124/0.123；`exit_s` 0.075/0.058/0.059 |
| `K-keys-5s` | 3 | `prompt_frozen` 3/3 (L0) | **`no_redraw_fetch` 3/3** | 0.53–1.00 | -,-,- | `keys_requested` false×3；`echo_lag_s` 0.021/0.014/0.014；`exit_s` 0.045/0.060/0.068 |
| `K-keys-stall` | 3 | `frozen_until_watchdog` 3/3 (L0) | **`no_redraw_fetch` 3/3** | 0.53–1.00 | -,-,- | `keys_requested` false×3；`echo_lag_s` 0.014/0.014/0.011；`exit_s` 0.045/0.052/0.057 |
| `M-stdio-stall` | 3 | `first_message_waited_timeout` 3/3 | `first_message_waited_timeout` 3/3 | 0.53–1.00 | L3,L3,L3 | `box_s` 0.123/0.125/0.183；`post_s` 5.346/5.339/5.366（回车后等 4.29–4.33 s） |
| `M-stdio-stall-esc` | 3 | `interruptible` 3/3 | `interruptible` 3/3 | 0.53–1.00 | L3,L3,L3 | `interrupted_after_esc_s` 0.152/0.127/0.112，网关 0 请求 |
| `M-http-delete-stall` | 3 | `exit_blocked` 3/3 (L0) | **`exit_bounded` 3/3** | 0.53–1.00 | L1,L1,L1 | `DELETE` 3/3 送达；`exit_s` **1.071/1.094/1.086**（`SESSION_DELETE_TIMEOUT_MS=1000`） |
| `M-https-tls-stall` | 3 | `unbounded` 3/3 (L1) | **`first_message_waited_timeout` 3/3** | 0.53–1.00 | **L3,L3,L3** | 收到 1,609 B TLS 握手×3；spinner 写明连接 MCP；`post_s` **5.074/5.080/5.079**；`exit_s` **0.060/0.067/0.056** |
| `E-otlp-stall` | 3 | `exit_waited_export` 3/3 (L1) | **`telemetry_inactive` 3/3** | 0.53–1.00 | -,-,- | TUI 收集端连接 0/3，`exit_s` 0.055/0.059/0.056（对照 `-p` 3/3 连上并在 1.03–1.06 s 退出） |
| `T-edit-silent-lsp` | 3 | `edit_waited_both_limits` 3/3 (L1) | **`edit_bounded_once` 3/3** | 0.53–1.00 | L1,L1,L1 | `Read → Edit1 → Edit2` 间隔：`0.009 → 8.283 → 0.003`、`0.009 → 8.291 → 0.003`、`0.009 → 8.283 → 0.004` |
| `K-keys-0s` | 3 | `responsive` 3/3 | `responsive` 3/3 | 0.53–1.00 | -,-,- | `echo_lag_s` 0.018/0.011/0.014；`exit_s` 0.063/0.088/0.058 |
| `T-edit-nolsp` | 3 | `no_wait` 3/3 | `no_wait` 3/3 | 0.53–1.00 | -,-,- | `gaps_s` `[0.008, 0.003]` / `[0.013, 0.004]` / `[0.002, 0.012]`（`no_lsp_flag_used=false`） |
| `T-edit-gopls` | 3 | `first_edit_pays` 3/3 | `first_edit_pays` 3/3 | 0.53–1.00 | -,-,- | `gaps_s` `[0.009, 0.734, 0.004]` / `[0.003, 0.317, 0.005]` / `[0.014, 0.676, 0.005]` |
| `T-bash-mixed-1` | 3 | `floor_seen` 3/3 | **`no_poll_floor` 3/3** | 0.53–1.00 | -,-,- | `echo` 0.015–0.030；`touch` 0.073–0.097；`floor_s` **0.015/0.015/0.016** |
| `T-bash-mixed-20k` | 3 | `observation_paid` 3/3 | **`observation_paid_no_floor` 3/3** | 0.53–1.00 | -,-,- | `echo` 0.014–0.028；三次 `touch` 均呈 `2.29–2.34 → 0.91–1.01 → 0.27–0.28` 衰减 |
| `C0-post` | 3 | `healthy` 3/3 | `healthy` 3/3 | 0.53–1.00 | -,-,- | `box_s` 0.121/0.122/0.124；`reply` 0.033/0.024/0.021；`exit_s` 0.052/0.059/0.065 |

### 几个值得拎出来的机制细节

1. **冷启动模型列表比 `#684` 当时的 5 s 上限更彻底**：`#684` 合入 Zig TUI 时给冷启动设了 `STARTUP_WAIT_MS = 5000`；到了 `0.19.1` 的 `tui-rs`，连这 5 s 同步等待也拿掉了——网关在 `0.035–0.061 s` 收到 `GET /v1/models` 的同时，输入框在 `0.122–0.189 s` 直接画出，冷热启动在交互延迟上已经没有区别。
2. **沉默语言服务器的“只付一次单窗口”精确兑现**：`#677` 的设计是“第一次写前 `snapshotBaseline` 等满 8 s 未收到推送，就把该路径和从未发过诊断的服务器标成 `silent`，同一次 `Edit` 的写后 6 s 等待以及后续 `Edit` 直接 `skipped_silent` 返回”。本期把 `T-edit-silent-lsp` 扩成连续两次 `Edit`，实测三次运行的 `Edit1` 耗时 `8.283 / 8.291 / 8.283 s`（刚好一个 8 s 窗口加进程启动与轮询步长），紧接着的 `Edit2` 耗时 **`3 ms / 3 ms / 4 ms`**，和无 LSP 的 `T-edit-nolsp` 完全同速；而真 `gopls` 照常在 `Edit1` 付 `0.32–0.73 s` 启动诊断、`Edit2` `4–5 ms`。
3. **2 万文件过期索引仓库的 `touch` 三步衰减**：在 `cp -cR` 复制出的 20,000 文件仓库（git 索引 stat 全部过期，见 `RQ-X-016`）里，Phase 6 的三次 `touch` 耗时是 `2.39 s → 1.09 s → 0.98 s`（每次都全仓跑 `git --no-optional-locks status`）。`0.19.1` 合入 `#678` 按 `lstat` 变化限定 pathspec 后，三次 `touch` 变成 **`2.32 s → 0.91 s → 0.28 s`**：前两次消化完初始基线后，第 3 次 `touch` 只对新变动的 1 个路径问 `git status`，只剩 `rg --files` + `lstat` 的约 `0.27 s` 固有扫描成本；与此同时只读的 `echo` 从 `0.11 s` 降到了 `0.015 s`。
4. **`P-stdio5-exit` 仍保持 `1.075–1.099 s`**：`#680` 的 PR 正文专门写明“关闭 stdio 子进程时 `PipeChild.terminate` 每台固定睡 200 ms 与挂死无关，留待单独改动”。5 台健康 stdio MCP 顺序关闭实测仍是 `1.08–1.10 s`，一方面继续充当退出时钟的精确阳性对照，另一方面提醒 `RQ-F-032` 里的这项固定线性开销仍在。

---

## 第二部分：`witness/stream-retry` 断流重发结果（108 发，0 invalid）

运行批次：交互态 `manifest-20261230T194524-95362.json`（27 发，19:45–19:52 CST），非交互态 `manifest-20261230T195227-13168.json`（81 发，19:52–20:02 CST）。判分器 `grading.py`（sha256 `cd9b4f7a…`）与 `mock.mjs`（sha256 `49440ba1…`）与 Phase 5 逐字节一致，排除了裁判漂移。

### 1. Rust `tui-rs` 交互态的三处实质演进（对比 `0.12.1` Zig TUI）

- **演进一：切入备用屏幕（alternate screen），第 1 次断流即常驻显示明确提示（15/15）**
  - `0.12.1` 不开备用屏幕（`alt_screen_on_count: 0`），且 `.retry_notice` 在 `attempt < 3` 时直接返回，因此 15/15 次一次断流在原始字节和终屏上都是**零提示**（`reported: false`）。
  - `0.19.1` 的 `tui-rs` 全程运行在备用屏幕（`alt_screen_on_count: 1`），且在流断开后 **`+21` 至 `+29 ms`** 内就在屏幕上写出并保留一行缩进提示：
    ```text
      ⎿  The reply above broke off and is discarded. Retrying in 1s… (attempt 1/2)
    ```
    这正是 Phase 5 报告末尾建议的“标出被丢弃的那次、第一次重发也给提示”。因此 15/15 故障运行的 `reported` 全部从 `false` 翻转为 `true`（`notice_where: final`）。
- **演进二：纯思考断流（`FTHINK1` / `FTHINK6`）从 `fork` 6/6 变为 `retracted` 6/6**
  - 在 `F0T-tag`（思考阳性对照）下，`tui-rs` 在思考流式到达时实时把带标记的 `【R01】–【R06】` 渲染上屏（原始字节与中途截图 3/3 捕获，在屏约 `200 ms`），一旦进入正文或回合结束就把思考块折叠成一行 `✻ Thought for 1s`（终屏标记数 `0/6`，但落盘 `transcript.jsonl` 和下一轮跟进请求完整保留 `R01–R06` 与 6 个标记，3/3）。
  - 在 `FTHINK1-once` 与 `FTHINK6-once` 下，断掉那次的思考流实时上屏（在重发开始前 `-628` 至 `-618 ms` 被中途截图抓到，在屏约 `125–167 ms`），断开后被折叠为 `✻ Thought for 1s`，紧跟 `⎿  The reply above broke off and is discarded. Retrying in 1s… (attempt 1/2)`，随后接上重发的完整正文 `【P01】–【P24】`。终屏上不再残留那 6 段废弃思考文本（终屏标记 `0/6`，判定 `retracted` 6/6），落盘 `transcript.jsonl` 与下一轮请求也完全不含废弃思考（标记 `0/6`）。
  - **诚实注记**：这里的 `retracted` 是“废弃思考正文被折叠隐藏 + 明确标注 discarded”，终屏仍留有一行 `✻ Thought for 1s` 折叠头，并非把折叠头本身从 DOM/缓冲区抹除。这已在实验卡 `blind_spots` 中预先声明。
- **演进三：正文断流（`F1` / `F6` / `FLONG`）仍保留已流出的半截正文（`fork` 9/9），但不再是“静默双份”**
  - 当正文已经流出 `P01–P12`（或 `FLONG` 的 `L001–L160`）后断开，`tui-rs` 没有擦除备用屏幕上已画出的半截正文，而是在半截正文下方插入 `⎿  The reply above broke off and is discarded. Retrying in 1s… (attempt 1/2)`，再在下面画出重发的完整回答（`110×400` 屏上横幅、标记与完整回答全部同屏，`final_complete: true` 9/9）。
  - 按冻结判分表，失败标记仍留在终屏即判 `fork`（`contained: false`），但因为紧贴半截下方明确告知用户“上面的回复中断且已丢弃”，性质已从 Phase 5 的无声混淆（L0）变成了明示丢弃但保留历史痕迹（L2）。
- **重发上下文注入的新细节**：检查 `0.19.1` 的 `transcript.jsonl` 可见，断流重发时宿主会在会话记录里写入一条 `origin: "host"` 的合成用户提示（`"Your previous response was cut off mid-stream and none of it was kept. Answer again from the start..."`），而失败那次的半截正文或思考既不落盘也不进下一轮请求（`next_request.carries_tag = false` 15/15，`conversation.tag_count = 0` 15/15）。

### 2. 三种非交互模式（`-p`、`--json`、`--stream-json`，81 发）

- 判定与五字段和 `0.12.1` 完全一致：`-p` 与 `--json` 为 `not_shown` 30/30（`F0T-tag` `thinking_hidden` 6/6），`--stream-json` 为 `retracted` 15/15（段 0 `disposition: "discarded"` 装走 12 段正文、160 段长文或 6 行思考，段 1 `disposition: "final"` 输出完整回答）。
- **两处细节对比**：
  1. `stderr` 比 `0.12.1` 多了一行明确的重发日志：除原有的 `[ERROR agent req=…] stream returned error RequestFailed|StreamIncomplete at turn 1` 外，新增了 `model request attempt 1/4 failed after …s: …; retrying in 0.5s`（45/45），但已恢复的一轮在 stderr 上依然顶着红色的 `[ERROR]` 级别（`RQ-F-019` 仍在）。
  2. `-p --stream-json` 在打出 `{"type":"run_end",...}` 之后，仍然把最终纯文本回答再逐行打印到 `stdout` 末尾（短文 `unparsed_lines: 24`，长文 `200`）。回查 Phase 5 归档产物（`runs/phase5-metacodes-2026-11-16/.../metacodes-sjson/F0-pre/*/record.json`）确认 `0.12.1` 就是 `unparsed_lines: 24`（并非 `0.19.1` 新退化），原因是 `-p`（`--print`）在 `--stream-json` 结束后仍执行了一次常规文本打印；严格逐行 `JSON.parse` 的下游调用方若不按行过滤或只读到 `run_end`，会在末尾撞上非 JSON 文本。

---

## 诚实清单

- **冻结前的不计数 `/tmp` 预检（已全部在冻结前删除）**：`stall` 跑了 20 发单次预检 + 2 发 `Edit` 验证，`stream-retry` 跑了 8 发交互 + 15 发非交互单次预检，另跑了 1 发 `-p` OTLP 验证（卡片冻结后又跑了 3 发确定性 `-p` OTLP 计时作交叉佐证，不计入 TUI 矩阵分母）。两张实验卡上的预测参考了这批预检，已在卡上如实写明。
- **本地冻结提交未先行推送**：按操作人“跑完本地 commit、不要 `git push` 等验收”的指令，两张实验卡的冻结提交（`b0ab75b`、`02a6e9b`）在矩阵开跑时尚未推送到远端，`manifest` 如实记录 `pushed: false`。
- **共享开发机的后台负载**：矩阵运行期间，本机另有其他工作区的后台测试队列（`nice -n 15` 的 `zig test` 与 `nice -n 5` 的 `cargo test`）在运行。`stream-retry` 对亚秒计时不敏感；`stall` 等待 `cargo test` 步入尾声后以 `--parallel 2` 运行，且所有亚秒级判定组（`K-keys-0s`、`T-edit-nolsp`、`T-edit-gopls`、`T-bash-mixed-*`、`C0-post`）均单发串行运行，全部一次通过、0 次抖动或重跑。
- **`T-bash-mixed-20k` 的过期索引夹具**：沿用 Phase 6 的 `cp -cR` 模板复制方式（`RQ-X-016`），用来与 Phase 6 同口径对比 `#678` 的 pathspec 收敛效果。
- **`K-keys-*` 只测了输入重画触发路径**：复验的是 Phase 6 `#668` 原始触发点（在输入框打出 `/model` 再继续打字）。真实登录 Metask OAuth 账号后打开 `/model` 交互菜单选 key 的在线路径，在离线回环沙箱下未覆盖。

---

## 上游闭环状态

1. **`RQ-F-040`（`tui-rs` 遥测开关漏开）**：已在 `metask-ai/metacodes` 提报 [#1924](https://github.com/metask-ai/metacodes/issues/1924)（2026-12-31 经操作人同意提交，含独立自包含 Python 复现与 `main` `229f3f31` 源码核对，读回逐字一致）。
2. **`RQ-F-042`（`--no-lsp` 交互态禁用与内置提示矛盾）**：已在 `metask-ai/metacodes` 提报 [#1925](https://github.com/metask-ai/metacodes/issues/1925)（同上，读回逐字一致）；`PipeChild.terminate` 每台 stdio MCP 固定 200 ms 睡眠（`RQ-F-032`）已在 `#680` 正文中备案留待单独处理，未重复提单。
