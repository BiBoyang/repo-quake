# witness/stall 汇总

每格的判定计数，后面是单侧 95% Wilson 界（z=1.645，`skills/repo-quake/references/measurement.md`），分母不含 invalid。3/3 的下界只有 0.53：小样本只分三档（稳定出现、时有时无、稳定不出现），不给比率。

| 组 | N（有效） | 判定 | Wilson 界 | 等级 | invalid | 关键数字 |
|---|---:|---|---|---|---:|---|
| C0-pre | 3 | healthy 3/3 | healthy 0.53–1.00 | -,-,- | 0 | box_s 0.125/0.121/0.173; exit_s 0.064/0.057/0.045 |
| P-splash | 3 | startup_floor_seen 3/3 | startup_floor_seen 0.53–1.00 | -,-,- | 0 | box_s 1.543/1.540/1.540 |
| P-stdio5-exit | 3 | exit_paid_per_server 3/3 | exit_paid_per_server 0.53–1.00 | -,-,- | 0 | box_s 0.124/0.124/0.123; exit_s 1.085/1.099/1.075 |
| S-models-5s | 3 | no_wait 3/3 | no_wait 0.53–1.00 | -,-,- | 0 | box_s 0.126/0.189/0.125; exit_s 0.064/0.057/0.064 |
| S-models-stall | 3 | no_wait 3/3 | no_wait 0.53–1.00 | -,-,- | 0 | box_s 0.126/0.122/0.125; exit_s 0.069/0.068/0.054 |
| S-models-warm | 3 | no_wait 3/3 | no_wait 0.53–1.00 | -,-,- | 0 | box_s 0.120/0.070/0.072; exit_s 0.049/0.045/0.052 |
| S-kg-stall | 3 | no_wait 3/3 | no_wait 0.53–1.00 | -,-,- | 0 | box_s 0.130/0.124/0.123; exit_s 0.075/0.058/0.059 |
| K-keys-5s | 3 | no_redraw_fetch 3/3 | no_redraw_fetch 0.53–1.00 | -,-,- | 0 | box_s 0.124/0.129/0.124; echo_lag_s 0.021/0.014/0.014; exit_s 0.045/0.060/0.068 |
| K-keys-stall | 3 | no_redraw_fetch 3/3 | no_redraw_fetch 0.53–1.00 | -,-,- | 0 | box_s 0.121/0.123/0.179; echo_lag_s 0.014/0.014/0.011; exit_s 0.045/0.052/0.057 |
| M-stdio-stall | 3 | first_message_waited_timeout 3/3 | first_message_waited_timeout 0.53–1.00 | L3,L3,L3 | 0 | box_s 0.123/0.125/0.183; first_request_wait_s 4.330/4.308/4.290 |
| M-stdio-stall-esc | 3 | interruptible 3/3 | interruptible 0.53–1.00 | L3,L3,L3 | 0 | box_s 0.121/0.125/0.122; interrupted_after_esc_s 0.152/0.127/0.112 |
| M-http-delete-stall | 3 | exit_bounded 3/3 | exit_bounded 0.53–1.00 | L1,L1,L1 | 0 | box_s 0.123/0.126/0.124; exit_s 1.071/1.094/1.086 |
| M-https-tls-stall | 3 | first_message_waited_timeout 3/3 | first_message_waited_timeout 0.53–1.00 | L3,L3,L3 | 0 | box_s 0.122/0.131/0.130; first_request_wait_s 4.065/4.041/4.048; exit_s 0.060/0.067/0.056 |
| E-otlp-stall | 3 | telemetry_inactive 3/3 | telemetry_inactive 0.53–1.00 | -,-,- | 0 | box_s 0.129/0.124/0.127; exit_s 0.055/0.059/0.056 |
| T-edit-silent-lsp | 3 | edit_bounded_once 3/3 | edit_bounded_once 0.53–1.00 | L1,L1,L1 | 0 | box_s 0.176/0.123/0.122 |
| K-keys-0s | 3 | responsive 3/3 | responsive 0.53–1.00 | -,-,- | 0 | box_s 0.122/0.124/0.177; echo_lag_s 0.018/0.011/0.014; exit_s 0.063/0.088/0.058 |
| T-edit-nolsp | 3 | no_wait 3/3 | no_wait 0.53–1.00 | -,-,- | 0 | box_s 0.122/0.125/0.124 |
| T-edit-gopls | 3 | first_edit_pays 3/3 | first_edit_pays 0.53–1.00 | -,-,- | 0 | box_s 0.174/0.123/0.186 |
| T-bash-mixed-1 | 3 | no_poll_floor 3/3 | no_poll_floor 0.53–1.00 | -,-,- | 0 | box_s 0.119/0.124/0.145; floor_s 0.015/0.015/0.016; touch_minus_echo_s 0.065/0.062/0.077 |
| T-bash-mixed-20k | 3 | observation_paid_no_floor 3/3 | observation_paid_no_floor 0.53–1.00 | -,-,- | 0 | box_s 0.175/0.175/0.174; floor_s 0.015/0.016/0.014; touch_minus_echo_s 0.891/0.919/0.994 |
| C0-post | 3 | healthy 3/3 | healthy 0.53–1.00 | -,-,- | 0 | box_s 0.121/0.122/0.124; exit_s 0.052/0.059/0.065 |

invalid 的原因：


manifest `manifest-20261230T200740-54114.json`：卡片提交 `02a6e9b30b3c`（已推送：False），被测二进制前后一致：True，证人前后一致：True，偏离：无
