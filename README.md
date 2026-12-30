# mtg · WS-Proxy 三位一体部署指南 / Trinitary Deployment Guide

> 一份文档，覆盖整条链路的三个角色：**服务端（Cloudflare Worker）· 路由器程序（mtg / WS-Proxy-Client）· 客户端（Telegram App）**。
> One document for the whole chain: **Server (Cloudflare Worker) · Router (mtg / WS-Proxy-Client) · Client (Telegram App)**.
>
> 中文在前，English 在后，逐节对应。/ Chinese first, English follows, section by section.

---

## 目录 / Table of Contents

1. [架构总览 Architecture](#1-架构总览-architecture)
2. [组件一 · 服务端 Server（Cloudflare Worker）](#2-组件一--服务端-servercloudflare-worker)
3. [组件二 · 路由器程序 Router（mtg / WS-Proxy-Client）](#3-组件二--路由器程序-routermtg--ws-proxy-client)
4. [组件三 · 客户端 Client（Telegram App）](#4-组件三--客户端-clienttelegram-app)
5. [端到端快速开始 End-to-end Quick Start](#5-端到端快速开始-end-to-end-quick-start)
6. [安全强化 Security Hardening](#6-安全强化-security-hardening)
7. [持久化与打包 Persistence & Packaging](#7-持久化与打包-persistence--packaging)
8. [排错 Troubleshooting](#8-排错-troubleshooting)
9. [实战附录 Field Notes](#9-实战附录-field-notes)

---

## 1. 架构总览 / Architecture

```
TG 客户端 ──MTProto──▶ 路由器程序(mtg) ──wss(ALPN=http/1.1, X25519MLKEM768)──▶ Cloudflare 边缘 ──▶ Worker ──TCP──▶ 目标服务器
 (Client)               (Router / mtg fork)                                        (Server)                     (Telegram DC 等)
```

| 层 Layer | 组件 Component | 协议 Protocol | 关键职责 Key duty |
|---|---|---|---|
| 客户端 Client | Telegram App | MTProto | 持 secret 链接接入 / connect with secret link |
| 路由器 Router | mtg（本仓库 fork） | 入站 MTProto / SOCKS5，出站 wss | 指纹伪装、wss 隧道、抗重放 / fingerprint, wss tunnel, anti-replay |
| 边缘 Edge | Cloudflare | TLS 1.3 + PQ | `require-pq-tls` WAF 准入、前缀路由 / WAF gate & routing |
| 服务端 Server | Worker | WebSocket → TCP | 校验密码、转发、背压 / auth, relay, backpressure |

> **一句话**：mtg 把 Telegram 的 MTProto 流量装进一条伪装成浏览器的 wss 隧道，Cloudflare Worker 在另一端拆出来转给真实目标。三者缺一不可。
> **In one line**: mtg packs Telegram's MTProto into a browser-like wss tunnel; the Cloudflare Worker unwraps it on the other side and relays to the real target. All three are required.

---

## 2. 组件一 · 服务端 Server（Cloudflare Worker）

把 Cloudflare Workers 当作 WebSocket → TCP 的转发器。TG 客户端只看到 SOCKS5/MTProto 流，看不到 WebSocket 层；认证、握手、失败处理都在路由器程序完成。

Use Cloudflare Workers as a WebSocket → TCP relay. The TG client only sees the SOCKS5/MTProto stream, never the WebSocket layer; auth, handshake and failure handling live in the router program.

### 2.1 部署 Deploy

```bash
npm create cloudflare@latest -- my-ws-proxy
cd my-ws-proxy
# 用本仓库 src/index.js 替换 / replace src/index.js with the repo version
npx wrangler secret put PASSWORD     # 密码只从 Secret 读取 / password from Secret only
npx wrangler deploy
# Worker 设置 → 触发器 → 自定义域名 → mtg.example.com
```

> 未配置 `PASSWORD` 时，所有请求返回 404 伪装页。/ Without `PASSWORD`, every request returns a 404 decoy page.

### 2.2 协议 Protocol

客户端需发送两个请求头 / The client sends two headers:

| 请求头 Header | 值 Value | 说明 Notes |
|---|---|---|
| `X-Password` | 你的密码 / your password | 与 Secret `PASSWORD` 一致 / must match |
| `X-Target` | `目标:端口` / `target:port` | 见下方格式 / see below |

`X-Target` 支持格式 / supported formats:

```
example.com:443                   ✓ 域名 / domain
1.2.3.4:443                       ✓ IPv4
[2001:b28:f23f:f005::a]:443       ✓ IPv6（RFC 3986 方括号 / bracketed）
2001:b28:f23f:f005::a:443         ✓ IPv6（裸地址，按最后一个冒号拆分 / bare, split at last colon）
```

### 2.3 响应行为 Response behavior

| 场景 Scenario | 响应 Response |
|---|---|
| 密码错误 / 目标非法 / 非 WS / bad password, illegal target, non-WS | `404` 伪装页 / decoy page |
| 校验通过 / passed | `101`（**先于 TCP 连接返回** / returned before TCP connect） |
| TCP 成功 / TCP ok | 双向转发 / bidirectional relay |
| TCP 失败或超时 / TCP fail or timeout | `ws.close(1011, "tcp open failed: ...")` |

> **为什么 101 先返回**：WS 客户端预期的正常响应只有 101，失败用 close 表达，避免客户端库在升级异常路径崩溃。
> **Why 101 first**: the WS client only expects 101; failures are expressed via close, avoiding client-lib crashes on the abnormal upgrade path.

### 2.4 配置参数 Config（`src/index.js` 顶部）

| 常量 Constant | 默认 Default | 说明 Notes |
|---|---|---|
| `CONNECT_TIMEOUT_MS` | `7000` | TCP 连接超时 / TCP connect timeout |
| `WS_QUEUE_HWM` | `4MB` | 队列高水位 / queue high-water mark |
| `WS_BACKLOG_MAX` | `32MB` | 积压上限，超过主动断开 / backlog cap, force close |
| `DECOY_TTL_MS` | `10 分钟 / 10 min` | 伪装页正缓存 / decoy positive cache |
| `DECOY_FAIL_TTL_MS` | `30 秒 / 30 s` | 伪装页负缓存 / decoy negative cache |
| `DECOY_TIMEOUT_MS` | `2000` | 伪装页拉取超时 / decoy fetch timeout |
| `DECOY_MAX_BYTES` | `64KB` | 伪装页上限 / decoy body cap |
| `PASSWORD_MAX_LEN` | `256` | 密码长度上限 / password length cap |

可选环境变量 `DECOY_URL`：自定义伪装页，不配置时用内置静态页（零网络请求）。

### 2.5 关键实现要点 Implementation notes

- **消息类型**：`ws.binaryType = "arraybuffer"`，同时兼容 `ArrayBuffer` / `string` / `Blob`，否则「握手成功但无流量」。
  Set `ws.binaryType = "arraybuffer"`; handle `ArrayBuffer`/`string`/`Blob`, otherwise "handshake ok but no traffic".
- **消息顺序**：所有类型共用一条 Promise 链 `chain = chain.then(...)`，防止 `Blob` 异步转换造成乱序（MTProto 有状态，乱序即失效）。
  Serialize all message types on one Promise chain to avoid reordering (MTProto is stateful).
- **背压**：`ByteLengthQueuingStrategy({ highWaterMark })`，超过 `WS_BACKLOG_MAX` 主动断开而非丢数据（丢字节会废掉整条连接）。
  Backpressure via `ByteLengthQueuingStrategy`; force-close past cap instead of dropping bytes.
- **常量时间密码比较**：固定 `PASSWORD_MAX_LEN` 次循环，防时序侧信道。
  Constant-time comparison, fixed loop count, timing-sidechannel safe.
- **拒绝路径不打日志**，避免扫描器刷屏。
  Rejection paths log nothing, to avoid scanner log flooding.

### 2.6 已知限制 Limitations

| 限制 Limitation | 说明 Notes |
|---|---|
| 无法连 Cloudflare 自有 IP | `1.1.1.1` / `1.0.0.1` 的 `connect()` 会失败 / platform restriction |
| `ws.send()` 无背压 | TCP→WS 方向无法限速 / no send backpressure |
| 128MB 内存上限 | 注意 `WS_BACKLOG_MAX`，2 条积压即可能触顶 / isolate memory cap |
| 免费版每日 10 万请求 | 超出 Error 1027，UTC 0 点重置 / free-tier quota |
| 无单 IP 并发限制 | 依赖密码保护 / relies on password |

---

## 3. 组件二 · 路由器程序 Router（mtg / WS-Proxy-Client）

mtg 是一个「主见很强、去肥留瘦」的 MTPROTO 代理，运行在你的路由器上。本仓库 fork 增加了 **wss 出站**，把流量送进上面的 Worker。

mtg is an opinionated, debloated MTPROTO proxy that runs on your router. This fork adds a **wss outbound** that feeds the Worker above.

> 上游设计理念 / upstream philosophy：
> - 资源高效、易部署、单一 secret、无 adtag、无 WebUI。
> - 支持 SOCKS5 链式代理；原生 blocklist；可作为 Go 库嵌入。
> - 代理应「小而私密」，在家庭/小圈子内使用，被封即可换 IP 重生。
> - Resource-efficient, easily deployable, single secret, no adtag, no WebUI; SOCKS5 chaining; native blocklist; embeddable as a Go library.

### 3.1 入站模式对比 Inbound modes

| 程序 Binary | 入站 Inbound | 出站 Outbound | 配置方式 Config | 适用场景 Use case |
|---|---|---|---|---|
| **mtg**（本 fork） | MTProto | wss | `config.toml` | Telegram 直连 / Telegram direct |
| **ws-proxy-client** | SOCKS5 | wss | 命令行 flag / CLI flags | 通用 TCP 代理 / generic TCP proxy |

> 两者出站的 wss 隧道逻辑相同；区别在于入站协议与配置形态。
> Both share the same wss outbound; they differ only in inbound protocol and config style.

### 3.2 生成 secret（mtg） Generate secret

```bash
mtg generate-secret google.com
# 或 hex / or hex:
mtg generate-secret --hex google.com
# docker:
docker run --rm nineseconds/mtg:2 generate-secret google.com
```

> secret 是代理的「钥匙」，务必保密。建议选一个与托管 IP 有关的域名（如 VPS 厂商域名），而非 google.com。
> The secret is the key — keep it safe. Pick a hostname related to your host IP, not google.com.

### 3.3 运行 mtg Run mtg

最小配置 `config.toml` / minimal config:

```toml
secret = "ee473ce5d4958eb5f968c87680a23854a0676f6f676c652e636f6d"
bind-to = "0.0.0.0:443"
```

简单模式 / simple mode（无需配置文件）:

```bash
mtg simple-run -n 1.1.1.1 -t 30s -a 512kib 127.0.0.1:3128 <secret>
```

生成接入链接 / generate access links:

```bash
mtg access /etc/mtg.toml      # 输出 tg_url / tme_url / qrcode
```

### 3.4 运行 ws-proxy-client Run ws-proxy-client

```bash
# 参数 / flags:
#   -port    SOCKS5 端口      (默认 1090)
#   -pwd     密码             (与 Worker PASSWORD 一致)
#   -wss     websocket 地址    [域名]:[端口]
#   -chunk   每帧大小 KB      1-1024, 默认 64
#   -debug   调试输出

./proxy -chunk 64 -wss mtg.example.com:443 -pwd "your_password"
```

### 3.5 出站 TLS 要点（本 fork 核心） Outbound TLS (core of this fork)

| 要点 Point | 说明 Notes |
|---|---|
| ALPN 强制 `http/1.1` | WebSocket 握手依赖 HTTP/1.1 Upgrade；HTTP/2 禁用 101，协商成 h2 会报错 / WS needs HTTP/1.1 Upgrade |
| 指纹伪装 | 用 uTLS `HelloChrome_Auto`，ClientHello 更像真实浏览器 / uTLS fingerprint |
| 后量子密钥协商 | 现代预设已带 `X25519MLKEM768`（见附录）/ modern presets carry PQ keyshare |
| 优雅关闭 | 发 Close frame 再关连接，避免对端读到 RST / send Close frame before closing |
| IPv6 | 全链路 dual-stack，`X-Target` 支持 `[IPv6]:port` / full dual-stack, bracketed IPv6 |

---

## 4. 组件三 · 客户端 Client（Telegram App）

TG 客户端不需要任何额外配置，只需用 mtg 生成的 `tg://proxy` 或 `https://t.me/proxy` 链接导入即可。它只看到标准 MTProto 流，完全感知不到 wss / Cloudflare 的存在。

The TG client needs no extra setup — just import the `tg://proxy` / `https://t.me/proxy` link generated by mtg. It only sees a standard MTProto stream and is unaware of wss / Cloudflare.

- 移动端：点击 `tme_url` 一键添加代理。
- 桌面端：设置 → 高级 → 代理 → 粘贴链接。
- Tap `tme_url` on mobile; on desktop: Settings → Advanced → Proxy → paste link.

---

## 5. 端到端快速开始 End-to-end Quick Start

```text
① 部署 Worker + 设 PASSWORD + 绑域名 mtg.example.com
② 路由器编译/安装 mtg（fork），config.toml 指向该域名，填入同一密码
③ 开启 procd 自启（respawn 3600 5 0）
④ mtg access 生成链接，导入 Telegram
⑤（可选）Cloudflare WAF 加 require-pq-tls 规则
```

```text
① Deploy Worker + set PASSWORD + bind mtg.example.com
② Build/install the mtg fork on the router; point config.toml to that domain with the same password
③ Enable procd autostart (respawn 3600 5 0)
④ mtg access → import the link into Telegram
⑤ (optional) add a require-pq-tls WAF rule on Cloudflare
```

---

## 6. 安全强化 Security Hardening

| 措施 Measure | 说明 Notes |
|---|---|
| 密码只放 Secret / password in Secret only | 代码无明文；定期更换 / no plaintext; rotate periodically |
| WAF `require-pq-tls` | `http.host eq "mtg.example.com" and not cf.tls_client_key_exchange_group in {"X25519MLKEM768"}` → 阻止。只放行后量子协商的客户端，挡掉老栈/大多数爬虫 / gate to PQ-only clients |
| WAF `ban DNS` | 拦截 `X-Target` 指向 `1.1.1.1` 等 DoH 的请求 / block DoH targets |
| `ban DNS`（本例） | `主机名等于 mtg.example.com and 标头包含 1.1.1.1:4...` → 阻止 |
| SOCKS5 不入公网 | no-auth 分支无本地认证，1090 只绑 LAN / keep 1090 on LAN, no-auth has no local auth |
| conffiles 保护 | 升级不覆盖 `config.toml` / upgrades keep config |

> `require-pq-tls` 是正面收益：它把 TLS 握手阶段的密码学能力变成准入条件，既挡扫描，也为「先收集后解密」提前设防。
> `require-pq-tls` is a net positive: it turns the handshake's crypto capability into an admission gate — blocking scanners and pre-empting "harvest now, decrypt later".

---

## 7. 持久化与打包 Persistence & Packaging

### 7.1 procd 自启（OpenWrt / ImmortalWrt） Autostart

`/etc/init.d/mtg`（核心片段 / key snippet）：

```sh
#!/bin/sh /etc/rc.common
USE_PROCD=1
START=99
STOP=10
PROG=/usr/bin/mtg

start_service() {
    procd_open_instance
    procd_set_param command "$PROG" run /etc/mtg/config.toml
    procd_set_param respawn 3600 5 0    # 窗口 3600s / 等待 5s / retry=0 永不放弃
    procd_set_param stdout 1
    procd_set_param stderr 1
    procd_close_instance
}
```

```sh
chmod 0755 /etc/init.d/mtg
/etc/init.d/mtg enable
/etc/init.d/mtg start
# 验证自愈 / verify self-heal:
kill -9 $(pidof mtg); sleep 8; pidof mtg
```

### 7.2 打包格式 Packaging

| 系统 OS | 包格式 Package | 安装 Install |
|---|---|---|
| OpenWrt ≤ 24.10 | `.ipk`（opkg） | `opkg install mtg*.ipk` |
| ImmortalWrt ≥ 25.12 / OpenWrt ≥ 25.12 | `.apk`（apk-tools，opkg 已退役） | `apk add --allow-untrusted --no-network /tmp/mtg_*.apk` |

> **ipk → apk**：25.12 起只认 apk。可用在线转换，或手工解包安装：
> Since 25.12 only apk is supported. Convert online, or extract manually:
> ```sh
> mkdir -p /tmp/m && cd /tmp/m
> tar -xzf mtg_*.ipk && tar -xzf data.tar.gz
> cp ./usr/bin/mtg /usr/bin/ && chmod 0755 /usr/bin/mtg
> cp ./etc/init.d/mtg /etc/init.d/ && chmod 0755 /etc/init.d/mtg
> /etc/init.d/mtg enable && /etc/init.d/mtg restart
> ```

> **CI 提示**：Ubuntu 25.10+ 默认 coreutils 为 Rust 版 uutils，`install --version` 不含 `GNU`，会让旧 OpenWrt SDK 的 prereq 失败。可直接用 `tar` 构造 ipk，绕开 SDK。
> **CI tip**: Ubuntu 25.10+ ships uutils coreutils; `install --version` lacks `GNU`, breaking old SDK prereq. Build the ipk with `tar` directly to bypass the SDK.

### 7.3 交叉编译 Cross-compile

```bash
CGO_ENABLED=0 GOOS=linux GOARCH=amd64 \
  go build -trimpath -ldflags="-s -w" -o mtg .
# mipsle 无 FPU: 加 GOMIPS=softfloat
# -tags netgo 走纯 Go DNS
```

---

## 8. 排错 Troubleshooting

### 8.1 Worker 侧 Server

| 现象 Symptom | 原因 Cause |
|---|---|
| 返回 404 | 密码错误 / `X-Target` 非法 / 未设 PASSWORD / 被 WAF 拦 |
| 101 后立刻断开 | 目标 TCP 连不上 / 超时 |
| 握手成功无流量 | `binaryType` 未生效 / 消息类型未识别 / 乱序 |
| 日志「积压超限」 | 调大 `WS_BACKLOG_MAX` 或目标读得慢 |
| 日志「1102」 | isolate 内存超限，调小 backlog |
| 请求量异常 | 有客户端把 DNS/DoH 也走了代理 |

### 8.2 路由器侧 Router

| 现象 Symptom | 原因 Cause |
|---|---|
| `proxy: not found` | ash 不搜当前目录，用 `./proxy` 或绝对路径（Windows 习惯差异） |
| `not found`（有文件） | 动态链接缺 glibc 加载器 → 用 `CGO_ENABLED=0` 静态编译 |
| `malformed HTTP response "\x00\x00\x12..."` | ALPN 协商成了 h2，需强制 http/1.1 |
| 几秒后自动重连 | 未发 Close frame，对端读到 RST（本 fork 已修） |
| CPD / `setting CPD result No internet` | 与 mtg 无关，是 ttdl/luci 的连通性检测，忽略即可 |

---

## 9. 实战附录 Field Notes

以下是本仓库从「能连」到「无人值守 + 抗 HNDL」一路踩过的结论，供维护者参考。

The following is hard-won from getting this from "connects" to "unattended + HNDL-resistant". For maintainers.

### 9.1 ALPN 为什么必须 http/1.1

WebSocket 握手依赖 HTTP/1.1 `Upgrade: websocket` + `101 Switching Protocols`。HTTP/2 明令禁止 101 与逐跳头；协商成 h2 时服务端回 SETTINGS 帧，客户端还在等 101，于是 `malformed HTTP response`。Upgrade 成功后已无 HTTP 请求，多路复用也无收益，故强制 `http/1.1` 不损失性能，反而更贴近真实浏览器的 WS 特征。

### 9.2 后量子密钥协商 X25519MLKEM768

- 旧预设 `Hello360_7_5` 只有 P-256/P-384/P-521，无 TLS 1.3 PQ 组 → CF 侧观察到 `P-384`。
- 改用 uTLS `HelloChrome_Auto`（= Chrome 133），其 `SupportedCurves` / `KeyShare` 已含 `X25519MLKEM768`（IANA 4588 / 0x11EC）。
- 校验方式：CF WAF `require-pq-tls` 拦截非 PQ 流量；或读 Logpush 字段 `cf.tls_client_key_exchange_group` / `ClientTLSKeyExchangeGroup`。
- NSA / CISA / NIST 推动 ML-KEM（FIPS 203）；X25519MLKEM768 是产业界落地的事实标准。

### 9.3 验证 PQ 的「拦截法」

```text
规则: (http.host eq "mtg.example.com")
      and not cf.tls_client_key_exchange_group in {"X25519MLKEM768"}
动作: 阻止 (Block)
判读: 能通 = 非 PQ（被前提否定）；被拦 = 这条就是 PQ。
```

> 比抓包/翻日志干净：把可观测字段变成执行判据，二分无中间态。验证完可转为常态防线（见 §6）。

### 9.4 IPv6

全链路 dual-stack：Go `net.Listen` 默认双栈；`X-Target` 支持 `[IPv6]:port`；`net.JoinHostPort` 自动加方括号；出栈由系统按 RFC 6724 选源。日志中已验证 `[2408:...] → [2606:4700:...]` 端到端连通。

### 9.5 变更记录（本 fork 关键修复）

| # | 内容 |
|---|---|
| 1 | ALPN 强制 http/1.1 + 握手后校验 NegotiatedProtocol |
| 2 | 优雅关闭：发 Close frame + 宽限/硬关兜底；转发 TextMessage |
| 3 | 日志分级（双 logger），`[ERROR]` 只留真异常 |
| 4 | 出站 uTLS `HelloChrome_Auto`，获得 X25519MLKEM768 混合 PQ |
| 5 | CI 去 SDK，直接 `tar` 构造 ipk；适配 apk-only 的新固件 |

---

## License

MIT（上游 mtg / WS-Proxy 各自许可见原仓库）。

---

<!--
=========================== ENGLISH SECTION (full mirror) ===========================
The above is Chinese-first with inline English terms in tables. Below is a concise
English walkthrough mirroring every section for readers who prefer EN.
====================================================================================
-->

# mtg · WS-Proxy Trinitary Deployment Guide (English mirror)

## 1 Architecture
`TG Client --MTProto--> Router (mtg fork) --wss(ALPN=http/1.1, X25519MLKEM768)--> Cloudflare Edge --> Worker --TCP--> Target`.
Client = Telegram App; Router = mtg (this fork); Edge = Cloudflare (TLS 1.3 + PQ, `require-pq-tls` gate); Server = Worker (WS→TCP).

## 2 Server — Cloudflare Worker
Deploy: `npm create cloudflare@latest`, replace `src/index.js`, `wrangler secret put PASSWORD`, `wrangler deploy`, bind custom domain. No PASSWORD → 404 decoy for all requests.
Client sends headers `X-Password` and `X-Target` (`domain:port` / IPv4 / `[IPv6]:port` / bare IPv6). Response: 404 on failure, `101` before TCP connect, `ws.close(1011)` on TCP failure/timeout. Reply 101 first so client libs don't crash on the abnormal upgrade path.
Key impl: `ws.binaryType="arraybuffer"` (handle ArrayBuffer/string/Blob), serialize messages on one Promise chain (avoid Blob reordering), `ByteLengthQueuingStrategy` backpressure (force-close past `WS_BACKLOG_MAX`), constant-time password compare, no logs on reject paths.
Limits: cannot connect Cloudflare-owned IPs (1.1.1.1); no `ws.send()` backpressure; 128MB isolate memory; 100k req/day free tier; no per-IP concurrency limit.

## 3 Router — mtg / WS-Proxy-Client
mtg: opinionated MTPROTO proxy, single secret, no adtag/WebUI, SOCKS5 chaining, native blocklist, embeddable. This fork adds a wss outbound.
- mtg binary: MTProto inbound, wss outbound, configured via `config.toml`. `mtg generate-secret`, `mtg simple-run`, `mtg access`.
- ws-proxy-client binary: SOCKS5 inbound, wss outbound, CLI flags `-port -pwd -wss -chunk -debug`.
Outbound TLS: force ALPN `http/1.1` (WS needs HTTP/1.1 Upgrade); uTLS `HelloChrome_Auto` fingerprint; PQ `X25519MLKEM768`; graceful Close frame; full dual-stack IPv6.

## 4 Client — Telegram App
Import the `tg://proxy` / `tme` link from `mtg access`. No extra config; the client only sees MTProto.

## 5 End-to-end Quick Start
① Deploy Worker + PASSWORD + domain. ② Build/install mtg fork, point config to domain. ③ procd autostart respawn 3600 5 0. ④ `mtg access` → import link. ⑤ optional `require-pq-tls` WAF rule.

## 6 Security Hardening
Password in Secret only; `require-pq-tls` WAF gates PQ-only clients; `ban DNS` blocks DoH targets; keep SOCKS5 1090 on LAN (no-auth); conffiles protect config on upgrade.

## 7 Persistence & Packaging
procd init script with `respawn 3600 5 0`, `enable`+`start`, self-heal via `kill -9` test. ipk for OpenWrt ≤24.10; apk for ≥25.12 (`apk add --allow-untrusted --no-network`). Convert ipk→apk online or extract manually. Cross-compile with `CGO_ENABLED=0 GOOS=linux GOARCH=amd64 -trimpath -ldflags="-s -w"`.

## 8 Troubleshooting
Worker: 404 (bad password/target/WAF), 101-then-close (TCP fail), no traffic (binaryType/reorder), backlog/1102 (memory), request spike (DNS/DoH via proxy). Router: `not found` (use `./proxy`), dynamic-link missing glibc (static build), malformed HTTP response (ALPN h2 → force http/1.1), auto-reconnect (missing Close frame), CPD "No internet" (unrelated, ignore).

## 9 Field Notes
ALPN must be http/1.1; X25519MLKEM768 PQ via HelloChrome_Auto (old Hello360_7_5 gives P-384); verify PQ with `require-pq-tls` block rule or `ClientTLSKeyExchangeGroup` log field; full dual-stack IPv6; CI builds ipk via `tar` to bypass SDK on Ubuntu 25.10+ uutils coreutils.

## License
MIT (see upstream repos).
