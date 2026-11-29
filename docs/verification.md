# vUDS 验证记录

更新日期：2026-11-27

本记录汇总实际执行过的构建、自动化测试、稳定性压测与抓包核对结果。

## 构建与自动化回归

- Release CMake 构建与 Debug CMake 构建（`-fsanitize=address,undefined -fno-sanitize-recover=all`，`UBSAN_OPTIONS=halt_on_error=1:print_stacktrace=1`）均以 `-Wall -Wextra -Werror` 零警告通过。
- GitHub Actions CI（`ubuntu-latest` + `vcan0`）共收集 70 条 pytest 用例（含 C 协议 harness 与 SocketCAN 集成用例）：
  - Release 作业：`69 passed, 1 skipped`，随后在 `sudo` 特权模式下运行 FT-01 `test_interface_down_exits_cleanly_and_allows_restart`（`1 passed`），合计 70/70 通过。
  - Debug（ASan/UBSan）作业：`69 passed, 1 skipped`。
  - 在无 `CAP_NET_ADMIN` 权限的普通环境中，FT-01 按夹具自动跳过（`interface fault injection requires CAP_NET_ADMIN`）。
- 边界与回归覆盖范围包含：SocketCAN `IFF_UP` 检查与 `EFF/RTR` 内核过滤、`can_send` 按 `dlc` 拷贝、`0x27` 已解锁全 0 Seed、`isotp_init` 收发 ID 互斥检查、多帧收发期间 S3 暂停与恢复、`on_tx_done` 完成口径响应统计、`signalfd` 信号接入 `epoll`、瞬态发送拥塞日志降级与 CLI 参数校验。

## 稳定性与资源压测

- Release soak（`tests/test_soak.py`）：顺序完成 1000 个诊断请求耗时 0.339 秒，RSS `1640 -> 1640 KiB`，CPU `0 -> 11 ticks`。
- Debug soak：完成 1000 个诊断请求耗时 0.360 秒，RSS `8176 -> 9928 KiB`（ASan 进程开销不参与 Release 内存阈值判断）。
- Valgrind 3.22.0 长稳压测（`tests/valgrind_soak.py`）：持续运行 600.120 秒，完成 162,914 轮共 1,629,140 个请求，`FILE DESCRIPTORS: 3 open (3 std)`、`All heap blocks were freed -- no leaks are possible`、`ERROR SUMMARY: 0 errors`。

## can-utils 手工帧验证

以下为 `candump`/`cansend` 实测帧序列：

```text
SF:
7E0#021003AAAAAAAAAA -> 7E8#065003003201F4AA

FF/FC/CF:
7E0#1014010203040506
7E8#300000AAAAAAAAAA
7E0#210708090A0B0C0D
7E0#220E0F1011121314
```

手工观察方式：在一个终端运行 `candump -L vcan0`，另一个终端使用 `cansend` 注入上述帧，或启动 ECU 后发送：

```bash
cansend vcan0 7E0#021003AAAAAAAAAA
cansend vcan0 7E0#0322F190AAAAAAAA
```

注意不要在验证期间同时开启 `isotpsend`/`isotprecv`，避免引入竞争的内核 ISO-TP 流控端点。

## Wireshark 抓包证据

| 场景 | 自动化/帧结果 | Wireshark PNG |
|---|---|---|
| SF | `10 03 -> 50 03`，单帧格式已核对 | [`01-sf.png`](wireshark/01-sf.png) |
| FF/FC/CF | VIN 多帧响应与多帧接收重组已验证 | [`02-ff-fc-cf.png`](wireshark/02-ff-fc-cf.png) |
| BS/STmin | ISO-TP harness 与 pytest 流控用例已验证 | [`03-bs-stmin.png`](wireshark/03-bs-stmin.png) |
| N_Cr/N_Bs 超时复位 | ISO-TP harness 与 pytest 超时用例已验证 | [`04-timeouts.png`](wireshark/04-timeouts.png) |
| 完整 UDS 流程 | 70 条用例通过，含 SecurityAccess/DID/DTC | [`05-uds-flow.png`](wireshark/05-uds-flow.png) |

- 宿主环境使用 Wireshark/TShark 4.2.2 对 5 类过滤后的抓包文件做协议解析并保留窗口截图；总抓包片段经 TShark 复核共 32 个 CAN 数据帧，均为 `DLC=8`、ID 为 `0x7e0` 或 `0x7e8`。
- 原始 `.pcap` 文件仅用于本地复核，不纳入仓库版本控制；仓库保留 `docs/wireshark/01-sf.png` ~ `05-uds-flow.png` 五张截图。
