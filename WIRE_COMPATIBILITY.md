# WIRE_COMPATIBILITY（T-010 / TLS-CTD-001 §18.5）

## 0.177.3 r2 alignment / 2026-12-12

在 `177.3.r9.pre` 之上完成 wire 对齐，验证结果：

```text
HTTP：22/22 头，头名序列逐位相同；body raw 60,550 B 与官方完全一致；
      顶层 11 键顺序一致；client_metadata 8 键，mcp_attribution 已删除。
WS：22/22 头，集合相同（HeaderMap 迭代序仍非官方序）。
body zstd：20,621 B vs 官方 20,616 B，5B 差仅来自 client_metadata 键序。
```

实现：

- Go 承载白名单加入 `x-codex-exclude-stream-fields`、`x-codex-exclude`；
  WS dialer 补 `CarriedHeaders`（含安装标识 scope）。
- Rust `CARRIED_HEADER_NAMES` / `V1_METADATA_HEADER_ORDER` 补同三项；
  `x-codex-installation-id` 不再删除，按官方位次发出。
- 删除 `mcp_attribution` 常量注入。
- `build_ws_headers` 注入 6 个承载头。
- `serde_json` 启用 `preserve_order`，body 顶层键序保持 Go 交付序。

证据：`upgrade-1212/parity/post-align.md`、`post-align-1773.json`、
`sidecar-1773-post/out/`、`sidecar-1773/out-ws/`。

## 0.177.3 recapture / 2026-12-12

官方 `rust-v0.177.3` 已重新采集 HTTP、TUI WS 和 TLS primary，并与 0.177.0 基线
逐项对比。采集二进制为 `codex-cli 0.177.3`，binary sha256
`09896056e5ecc23fa753f5bc300cdde6bf0226f5d09aa2fe9f3e7271bfc72d5e`。

```text
官方 HTTP：22 头，头名序列与 0.177.0 逐项相同；11 个稳定头值全部相同；
           body 顶层 11 键及顺序相同；client_metadata 8 键集合相同。
官方 body：60,550 B（0.177.0 为 56,921 B）；增量主要来自 developer message #2
           新增的 "# Escalation Requests" 指令段（约 3.6KB），另有 skills root 路径、
           cwd/date 的采集环境差异；不是新的 wire 字段。
官方 TLS primary：JA3 68fd8f328506b30f40de30a47e9e09f3，cipher 30 / ext 11，
           ALPN None；与 0.177.0 及 r9 sidecar 的生产出口完全一致。
sidecar HTTP：19 头 vs 官方 22，仍缺 x-codex-exclude-stream-fields、x-codex-exclude、
           x-codex-installation-id；共有头相对顺序一致；body 多 mcp_attribution（+42 B）。
sidecar WS：16 头 vs 官方 22，仍缺 6 个头；openai-beta 与 permessage-deflate 一致。
```

`originator` / `user-agent` 本次 HTTP 腿已随承载值透传为官方 `codex_exec` 形态；
WS 测试腿仍是 `codex_cli_rs`（test harness 身份），不是 release 差异。

未关闭项保持原口径：HTTP/2 SETTINGS 无法从 TLS 1.3 被动 pcap 提取；官方 WS
101 后的 close/control frame 未取得；official secondary 10/10 TLS profile 本轮
exec pcap 未出现；sidecar WS TLS 仍走明文 mock；HTTP/WS sidecar 腿是
`test-upstream` 构建而非 r9 release 本体。

```text
wire_status: partial
```

完整表格、机器摘要和证据路径见
`upgrade-1212/parity/compare-1773.md`、`http-summary-1773.json`、
`ws-summary-1773.json`、`tls-summary-1773.json`。

## 0.177 baseline / 2026-12-11

本节记录 **官方 `rust-v0.177.0`** 与 `codex-transportd` fork（1211 基线）的线级对照。
此前 0.144.1 / 0.163.0 的数据只作历史保留，**不能外推到 0.177**。

- 官方二进制：`codex-cli 0.177.0`，
  `codex-x86_64-unknown-linux-musl.tar.gz` sha256
  `dfa7530b8deba80d4e05dae057230be59b29ba04bc6a3771c4414744b286e2d7`；
  解包二进制 sha256
  `42b62f90ba13d5ab88e4211b61af5b3bb0c7b2949fa2d5407f60953621c130b9`。
- 官方 HTTP 采集：Linux x86_64，官方默认 provider / ChatGPT 凭据形态，
  exec 形态第一次 `POST /backend-api/codex/responses`；
  MITM 仅用于 HTTP 层，TLS 结论不取自该连接。
- 官方 TLS 采集：同一官方二进制，真实 ChatGPT 后端，`tcpdump` 被动抓包；
  不使用 `CODEX_CA_CERTIFICATE` / `SSL_CERT_FILE`。
- sidecar HTTP 采集：1211 fork source commit
  `ea0e2329cca092f5c8b34681115c4ebae3bfcef1` / tree
  `8d1657c49b65af054e4410f1a074fa5e12281766`，以 `--features test-upstream`
  构建后经 mock 上游采集；输入 fixture 为官方第一次 POST 的脱敏副本
  `upgrade-1211/parity/inbound-official-0177.json`。
- r8 生产 TLS 采集：`codex-transportd-ion3-r8` 经真实公网请求触发，
  `tcpdump` 被动抓包。
- WS 采集：官方 TUI 0.177.0 经 MITM 的 WS Upgrade（mock 401 前）；
  sidecar 经 `ctd2/ws_upstream2.py` mock 的 WS Upgrade（101）。

### 结论先写

```text
HTTP 主路径：形状接近，但不是逐字等价
TLS 主路径：官方 primary profile 与 r8 HTTP 出口 JA3/JA4/ALPN 完全一致
WS：sidecar 缺 6 个官方 0.177 头
Body：top-level 键集合相同；sidecar 多 mcp_attribution
wire_status: unverified
```

`unverified` 的原因不是 HTTP 主路径没采到，而是：

- HTTP/2 SETTINGS 未取得（TLS 1.3 被动 pcap 无 keylog，无法解密）；
- 官方 WS 的 close/control frame 未取得；sidecar 侧只观察到 mock 的 close；
- 官方第二个 TLS profile（10 cipher / 10 extension）与 sidecar WS TLS 的对应关系未测；
- HTTP/WS sidecar 腿使用同源 `test-upstream` 构建，不是 r8 release 镜像本体
  （release 图像身份由 r8 `/info` 和 nine pins 单独验证）。

## 1 · 测量环境

| 层 | 采集方式 | 结论可用性 |
|---|---|---|
| HTTP 头/顺序/值/body | 官方 CLI → MITM `chatgpt.com`；sidecar → mock 上游 | ✅ HTTP 层 |
| TLS ClientHello | 官方/r8 各自被动 `tcpdump`（无自定义 CA） | ✅ TLS 主路径 |
| HTTP/2 SETTINGS | 无法从 TLS 1.3 密文提取；无 keylog | ❌ 未测 |
| WS Upgrade | 官方 TUI MITM；sidecar WS mock | ✅ Upgrade 头/扩展；close 部分未测 |

## 2 · HTTP 请求

官方首次 POST 与 sidecar 同 fixture 结果：

| 项 | 官方 0.177 | sidecar v1 | 判定 |
|---|---|---|---|
| 方法/路径 | `POST /backend-api/codex/responses` | 同左 | 一致 |
| header 数 | 22 | 19 | 差 3 |
| 缺少的头 | — | `x-codex-exclude-stream-fields`、`x-codex-exclude`、`x-codex-installation-id` | **差异** |
| 多余的头 | — | 无 | 一致 |
| 头名相对顺序 | `version → exclude-stream-fields → exclude → beta → window → turn → lite → routing → installation-id → client-id → session → thread → accept → content-encoding → content-type → auth → account → originator → UA → accept-encoding → host → content-length` | 去掉上述 3 个缺失头后，相对顺序逐项相同 | 顺序一致，集合缺 3 |
| `originator` | `codex_exec` | `codex_cli_rs` | **差异**（Go 身份归一化） |
| `user-agent` | `codex_exec/0.177.0 (Debian 13.0.0; x86_64) unknown (codex_exec; 0.177.0)` | `codex_cli_rs/0.177.0 (Ubuntu 22.4.0; x86_64) xterm-256color` | 环境 + 身份差异 |
| `content-encoding` | `zstd` | `zstd` | 一致（不是差异） |
| zstd magic（原始字节） | `28b52ffd` | `28b52ffd` | 一致（真压缩） |
| `accept-encoding` | `zstd,gzip` | `zstd,gzip` | 一致 |
| `x-codex-routing-hint` | `model=gpt-5.6-sol` | `model=gpt-5.6-sol` | 一致 |
| `x-codex-beta-features` | `remote_compaction_v2` | `remote_compaction_v2` | 一致 |
| `content-length` | `19381` | `19491` | 随 body 差异（非判据） |

### 2.1 body

| 项 | 官方 0.177 | sidecar v1 | 判定 |
|---|---|---|---|
| 解压后 plain bytes | 56,921 | 56,963 | 差 42 B（含 mcp_attribution） |
| top-level key 集合 | 11 键 | 同 11 键 | 集合一致 |
| top-level key 顺序 | `model, stream, input, tool_choice, parallel_tool_calls, reasoning, store, include, prompt_cache_key, text, client_metadata` | `client_metadata, include, input, model, parallel_tool_calls, prompt_cache_key, reasoning, store, stream, text, tool_choice` | **顺序不同** |
| `instructions` | 不存在 | 不存在 | 一致（本 fixture；此前“r6 多 instructions”不适用于 0.177 主路径） |
| `client_metadata` 键 | 8 键：`session_id, thread_id, x-codex-window-id, x-codex-installation-id, root_turn_id, guardian_credits_requested, x-codex-turn-metadata, turn_id` | 9 键：同样的 8 键 + `mcp_attribution` | **sidecar 多 `mcp_attribution`** |
| `mcp_attribution` | 不存在 | `{"status":"none"}` | **差异**；官方 0.177 源码已移除该键 |
| `guardian_credits_requested` | `"true"` | `"true"` | 一致（本 fixture） |
| `client_metadata` 键顺序 | 官方顺序 | sidecar 顺序不同 | 不可比（HashMap/序列化顺序） |
| 动态身份值 | session/thread/window/turn/installation 各自不同 | 同左 | 不可比；不是差异 |

```text
zstd 差异结论：
  官方 0.177 的 Codex backend 路径本来就会发 zstd；
  这次同形态对照里两侧都是 content-encoding=zstd + 28b52ffd；
  “官方没有 zstd”只出现在 0.170 的自定义 provider 对照腿（uses_codex_backend=false），
  不能当作 0.177 的 fork 差异。
```

## 3 · TLS / JA4

同一官方二进制、真实后端、被动 pcap；sidecar r8 生产出口同样被动 pcap：

| 连接 | SNI | JA3 | JA4（FoxIO 算法） | ALPN | cipher/ext |
|---|---|---|---|---|---|
| 官方 0.177 primary | `chatgpt.com` | `68fd8f328506b30f40de30a47e9e09f3` | `t13d301100_1d37bd780c83_0b1abd459e5e` | `None` | 30 / 11 |
| r8 HTTP 出口 | `chatgpt.com` | `68fd8f328506b30f40de30a47e9e09f3` | `t13d301100_1d37bd780c83_0b1abd459e5e` | `None` | 30 / 11 |
| 官方 0.177 secondary | `chatgpt.com` | `63261642b7af1454dbb28cff951d3e28` | `t13d101000_61a7ad8aa9b6_6597eede5e56` | `None` | 10 / 10 |

**主路径结论：JA3、JA4、ALPN、cipher/extension 计数完全一致。**

说明：

- 官方 TUI pcap 还出现了 secondary profile（10/10）；其与 WebSocket/连接池的
  固定归属未在本轮机械确认，不能把它直接判成 sidecar 差异。
- sidecar WS 腿使用明文 mock（`test-upstream`），没有 TLS ClientHello；
  因此 **sidecar WS TLS profile = UNVERIFIED**。
- HTTP/2 SETTINGS 值/顺序、initial window、WINDOW_UPDATE 无法从 TLS 1.3
  被动 pcap 提取；本轮 **UNVERIFIED**。两侧代码都走同一 `reqwest`/`hyper`
  配置只能作为源码证据，不作为测量结论。

## 4 · WS Upgrade

官方 TUI 0.177 经 MITM 的 WS Upgrade（mock 401 前） vs sidecar WS mock：

| 项 | 官方 0.177 TUI | sidecar | 判定 |
|---|---|---|---|
| 头数 | 22 | 16 | 差 6 |
| 缺少的头 | — | `x-codex-installation-id`、`x-codex-exclude-stream-fields`、`x-codex-exclude`、`x-codex-beta-features`、`x-codex-turn-metadata`、`x-codex-routing-hint` | **差异** |
| `originator` | `codex-tui` | `codex_cli_rs`（test harness） | 身份差异 |
| `user-agent` | `codex-tui/0.177.0 (Debian ...)` | `codex_cli_rs/0.177.0 (Mac ...)` | 环境/身份差异 |
| `openai-beta` | `responses_websockets=2026-02-06` | 同左 | 一致 |
| `sec-websocket-extensions` | `permessage-deflate; client_max_window_bits` | 同左 | 一致 |
| WS close/control | 未取得（MITM mock 401，无 101 后帧） | mock 观察到 close opcode 8 / len 0 | **official close = UNVERIFIED** |

生产 r8 没有实际进入 WS 链路：sidecar 日志只有 `responses` /
`responses_compact`，没有一次 `responses_ws_v2`；gateway 也没有 WS dial/relay
记录。本轮的 101 只是 ingress 握手测试，客户端随后关闭，未发送业务 frame。
因此这 6 个 WS 头差异**不阻塞当前生产 HTTP 链路**，只有启用 WS 或追求
0.177 WS parity 时才需要补。

官方 WS 的 `x-codex-turn-metadata` 是 `request_kind=prewarm` 形态；sidecar WS
代码有意不注入 turn metadata/routing-hint/beta，这在 0.177 下已成为可见差异。

## 5 · 判定与未关闭项

| 维度 | 结果 |
|---|---|
| HTTP method/path | 一致 |
| HTTP header 集合/顺序 | 集合缺 3；顺序在共有项上一致 |
| zstd 声明/真实帧 | 一致（两侧 zstd + `28b52ffd`） |
| body top-level 键集合 | 一致 |
| body top-level 键顺序 | 不同 |
| `client_metadata` | sidecar 多 `mcp_attribution`；动态值不同 |
| `instructions` | 本 fixture 两侧都没有；不是 0.177 主路径差异 |
| `originator`/UA | 身份归一化，非逐字 |
| TLS primary JA3/JA4/ALPN | **一致** |
| TLS secondary profile | 归属未确认；sidecar WS TLS 未测 |
| HTTP/2 SETTINGS | **UNVERIFIED** |
| WS Upgrade 头 | sidecar 缺 6 头 |
| WS extension | 一致 |
| WS close/control | sidecar 有 close；官方未采到 |

```text
wire_status: unverified
```

关闭条件：

1. 取得 HTTP/2 SETTINGS（TLS keylog 或可观测 H2 端点）；
2. 取得官方 WS 101 后的 close/control frame 与 sidecar 同一 mock 语义的对照；
3. 确认 official secondary TLS profile 的归属，并采集 sidecar WS TLS；
4. 对 sidecar release 镜像（而非 test-upstream 构建）重复 HTTP/WS fixture；
5. 修复/明确接受 `x-codex-exclude*`、`x-codex-installation-id`、WS 6 头、
   `mcp_attribution` 差异。

## 6 · 证据路径

```text
upgrade-1211/parity/official-1770/
  flows-exec.jsonl                 官方 0.177 exec HTTP（18 POST）
  flows-exec.jsonl.bodies/         官方原始 zstd body
  flows-tui-0177.jsonl             官方 0.177 TUI WS upgrade
  official177.pcap                 官方 exec TLS 被动抓包
  official177-tui-real.pcap        官方 TUI 真实后端 TLS 被动抓包
  r8-177.pcap                      r8 生产 HTTP 出口 TLS
  r8-ws-177.pcap                   r8 公网 WS 入口 TLS（非 sidecar 上游）

upgrade-1211/parity/
  inbound-official-0177.json       官方第一次 POST 脱敏 fixture
  baseline-official-1770.json      0.177 官方基准投影
  http-summary-0177.json           头/body 机器可读摘要
  ws-summary-0177.json             WS 机器可读摘要
  out/ctd-wire-v1.jsonl            sidecar v1 mock 记录
  out/report.txt                   R-Go vs v1 渲染
  out/compare-3way.md              compare_official 报告

tools/ctd-parity/ctd2/out2/ws-wire.jsonl   sidecar WS mock 记录
```

## 历史状态（0.163.0）

> 旧版基线数据与未重跑声明保留在 git 历史；本文件顶部已改为 0.177 实测。
> 任何 rebuild 改变 source commit、lock 或 binary digest 后，本节的 wire 证据失效。

## gate metadata

```text
wire_source_commit: 58a34cdec07973026e933ce8ee6d436df11d22b9
wire_source_tree: 6d2ef2fbbd4b3e2f6b1e9281e1e2dc0a0447afd3
wire_ci_source_commit: 53a3cf35c0c16c2b782402e858959897da73059e
wire_status: partial
```
