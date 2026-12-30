# mtg · WS-Proxy 三位一体部署指南 / Trinitary Deployment Guide

> 一份文档覆盖整条链路的三个角色，对应三个独立仓库：
> One document covering all three roles, mapped to three repositories:
>
> | 角色 Role | 仓库 Repository | 说明 Notes |
> |---|---|---|
> | 服务端 Server | https://github.com/taiyangjike/WS-Proxy-Server | Cloudflare Workers：WebSocket → TCP 转发器 |
> | 路由器程序 Router | https://github.com/taiyangjike/mtg | OpenWrt / 通用：MTProto 代理 + wss 出站（本链路由端） |
> | 客户端 Client | https://github.com/taiyangjike/WS-Proxy-Client | 通用 SOCKS5-over-WS 客户端（Windows / Linux / 其它平台） |
>
> 中文在前，English 在后，逐节对应。/ Chinese first, English mirror follows.

---

## 目录 / Table of Contents

1. [架构总览 Architecture](#1-架构总览-architecture)
2. [组件一 · 服务端 WS-Proxy-Server（Cloudflare Worker）](#2-组件一--服务端-ws-proxy-servercloudflare-worker)
3. [组件二 · 路由器程序 mtg（OpenWrt）](#3-组件二--路由器程序-mtgopenwrt)
4. [组件三 · 客户端 WS-Proxy-Client（Windows / Linux / 其它）](#4-组件三--客户端-ws-proxy-clientwindows--linux--其它)
5. [命令详细 Command Reference](#5-命令详细-command-reference)
6. [端到端快速开始 End-to-end Quick Start](#6-端到端快速开始-end-to-end-quick-start)
7. [安全强化 Security Hardening](#7-安全强化-security-hardening)
8. [持久化、打包与编译 Persistence, Packaging & Build](#8-持久化打包与编译-persistence-packaging--build)
9. [排错 Troubleshooting](#9-排错-troubleshooting)
10. [实战附录 Field Notes](#10-实战附录-field-notes)

---

## 1. 架构总览 / Architecture

```
┌──────────────┐   MTProto    ┌─────────────────┐   wss (ALPN=http/1.1, X25519MLKEM768)   ┌──────────────────┐   TCP    ┌────────┐
│ Telegram App │ ───────────▶ │  mtg (OpenWrt)  │ ──────────────────────────────────────▶ │ Cloudflare Edge  │ ──────▶ │ Target │
│   (Client)   │              │     (Router)    │                                         │  + Worker(Server)│         │  Host  │
└──────────────┘              └─────────────────┘                                         └──────────────────┘         └────────┘

替代入站 / alternative inbound:
┌──────────────┐   SOCKS5     ┌─────────────────┐ ──────────────── 同一条 wss 隧道 same wss tunnel ───────────────▶  (同上)
│ 任意 TCP 程序 │ ───────────▶ │ WS-Proxy-Client │
│ (Client)     │              │     (Client)    │
└──────────────┘              └─────────────────┘
```

| 层 Layer | 角色 Role | 仓库 Repo | 入站 Inbound | 出站 Outbound |
|---|---|---|---|---|
| 客户端 Client | Telegram App | — | — | MTProto → mtg |
| 客户端 Client | WS-Proxy-Client | taiyangjike/WS-Proxy-Client | SOCKS5（默认 1090） | wss |
| 路由器 Router | mtg（本 fork） | taiyangjike/mtg | MTProto | wss |
| 边缘 + 服务端 Edge + Server | Cloudflare + Worker | taiyangjike/WS-Proxy-Server | wss / TLS 1.3 | TCP → 目标 |

> **一句话**：mtg 把 Telegram 的 MTProto 流量装进一条伪装成浏览器的 wss 隧道；Cloudflare Worker 在另一端拆出来转给真实目标。WS-Proxy-Client 是同一条隧道的通用 SOCKS5 入口，用于非 Telegram 场景或调试。
> **In one line**: mtg packs MTProto into a browser-like wss tunnel; the Worker unwraps it and relays to the real target. WS-Proxy-Client is a generic SOCKS5 front-end for the same tunnel, for non-Telegram use or debugging.

---

## 2. 组件一 · 服务端 WS-Proxy-Server（Cloudflare Worker）

把 Cloudflare Workers 当作 WebSocket → TCP 的转发器。TG 客户端只看到 MTProto / SOCKS5 流，看不到 WebSocket 层；认证、握手、失败处理都在客户端/路由器完成。

Use Cloudflare Workers as a WebSocket → TCP relay. The client only sees the MTProto / SOCKS5 stream; auth, handshake and failure handling live on the client/router side.

### 2.1 部署 Deploy

```bash
npm create cloudflare@latest -- my-ws-proxy
cd my-ws-proxy
# 用仓库 src/index.js 替换 / replace src/index.js with the repo version
npx wrangler secret put PASSWORD     # 密码只从 Secret 读取 / password from Secret only
npx wrangler deploy
# Worker 设置 → 触发器 → 自定义域名 → host.example.com
```

> 未配置 `PASSWORD` 时，所有请求返回 404 伪装页。/ Without `PASSWORD`, every request returns a 404 decoy page.

### 2.2 协议 Protocol

客户端需发送两个请求头 / the client sends two headers:

| 请求头 Header | 值 Value | 说明 Notes |
|---|---|---|
| `X-Password` | 你的密码 / your password | 与 Secret `PASSWORD` 一致 / must match |
| `X-Target` | `目标:端口` / `target:port` | 见下方格式 / see formats below |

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
> **Why 101 first**: the client only expects 101; failures are expressed via close, avoiding client-lib crashes on the abnormal upgrade path.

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
- **消息顺序**：所有类型共用一条 Promise 链 `chain = chain.then(...)`，防止 `Blob` 异步转换造成乱序（MTProto 有状态，乱序即失效）。
- **背压**：`ByteLengthQueuingStrategy({ highWaterMark })`，超过 `WS_BACKLOG_MAX` 主动断开而非丢数据（丢字节会废掉整条连接）。
- **常量时间密码比较**：固定 `PASSWORD_MAX_LEN` 次循环，防时序侧信道。
- **拒绝路径不打日志**，避免扫描器刷屏。

### 2.6 已知限制 Limitations

| 限制 Limitation | 说明 Notes |
|---|---|
| 无法连 Cloudflare 自有 IP | `1.1.1.1` / `1.0.0.1` 的 `connect()` 会失败 / platform restriction |
| `ws.send()` 无背压 | TCP→WS 方向无法限速 / no send backpressure |
| 128MB 内存上限 | 注意 `WS_BACKLOG_MAX`，2 条积压即可能触顶 / isolate memory cap |
| 免费版每日 10 万请求 | 超出 Error 1027，UTC 0 点重置 / free-tier quota |
| 无单 IP 并发限制 | 依赖密码保护 / relies on password |

---

## 3. 组件二 · 路由器程序 mtg（OpenWrt）

mtg 是一个「主见很强、去肥留瘦」的 MTPROTO 代理（Highly opinionated MTPROTO proxy），运行在路由器上。本 fork 增加 **wss 出站**，把流量送进上面的 Worker。

mtg is an opinionated, debloated MTPROTO proxy that runs on your router. This fork adds a **wss outbound** feeding the Worker above.

仓库：https://github.com/taiyangjike/mtg

> 上游设计理念 / upstream philosophy：资源高效、易部署、单一 secret、无 adtag、无 WebUI；支持 SOCKS5 链式代理；原生 blocklist；可作为 Go 库嵌入。代理应「小而私密」，在家庭/小圈子内使用。

### 3.1 生成密钥 / Generate secret

以 Windows 为例，其它平台把可执行文件名换成对应版本（如 OpenWrt 上的 `mtg`）：

```bat
mtg-windows-amd64.exe generate-secret example.com
```

hex 形式 / hex form：

```bat
mtg-windows-amd64.exe generate-secret --hex example.com
```

输出示例（secret = hex + 主机名）/ output is `<hex><hostname>`:

```
ee473ce5d4958eb5f968c87680a23854a0676f6f676c652e636f6d
```

> secret 是代理的「钥匙」，务必保密。建议选一个与托管 IP 有关的域名（如 VPS 厂商域名），而非 example.com。
> The secret is the key — keep it safe. Prefer a hostname related to your host IP.

### 3.2 运行代理 / Run proxy

```bat
mtg-windows-amd64.exe run config.toml
```

最小 `config.toml` / minimal config:

```toml
secret = "ee473ce5d4958eb5f968c87680a23854a0676f6f676c652e636f6d"
bind-to = "0.0.0.0:443"
```

生成接入链接 / generate access links:

```bash
mtg access /etc/mtg/config.toml      # 输出 tg_url / tme_url / qrcode
```

### 3.3 OpenWrt 安装 & 配置 / OpenWrt install & configure

```sh
# 1) 安装 ipk 文件 / install the ipk
opkg install <ipk 文件>

# 2) 配置文件路径 / config path
/etc/mtg/config.toml

# 3) 启动代理服务 / start service
/etc/init.d/mtg start

# 4) 设置开机启动 / enable autostart
/etc/init.d/mtg enable
```

> **固件代际差异 / firmware generation note**：OpenWrt / ImmortalWrt **25.12 及以后已用 apk 取代 opkg**，此时改用
> Since 25.12 opkg is retired in favour of apk; use:
> ```sh
> apk add --allow-untrusted --no-network /tmp/mtg_*.apk
> ```
> 24.10 及更早仍用 `opkg install`。/ 24.10 and older still use `opkg install`.

### 3.4 出站 TLS 要点（本 fork 核心） Outbound TLS

| 要点 Point | 说明 Notes |
|---|---|
| ALPN 强制 `http/1.1` | WebSocket 握手依赖 HTTP/1.1 Upgrade；HTTP/2 禁用 101，协商成 h2 会报错 |
| 指纹伪装 | 用 uTLS `HelloChrome_Auto`，ClientHello 更像真实浏览器 |
| 后量子密钥协商 | 现代预设已带 `X25519MLKEM768`（见 §10） |
| 优雅关闭 | 发 Close frame 再关连接，避免对端读到 RST |
| IPv6 | 全链路 dual-stack，`X-Target` 支持 `[IPv6]:port` |

---

## 4. 组件三 · 客户端 WS-Proxy-Client（Windows / Linux / 其它）

通用的 **SOCKS5-over-WS** 客户端，与 mtg 共用同一条 wss 隧道，用于非 Telegram 的通用 TCP 代理、调试与 PQ 验证。

A generic **SOCKS5-over-WS** client sharing the same wss tunnel as mtg, for non-Telegram TCP proxying, debugging and PQ verification.

仓库：https://github.com/taiyangjike/WS-Proxy-Client

### 4.1 命令参数 / Flags（源码原样保留）

```go
port    = flag.Int("port", 1090, "SOCKS5 代理端口")
passwd  = flag.String("pwd", "password", "密码")
wssHost = flag.String("wss", "", "websocket地址,[域名]:[端口](非443)")
ckSize  = flag.Int("chunk", 64, "websocket每一帧的数据大小(KB),可选值:1-1024")
debug   = flag.Bool("debug", false, "是否输出调试信息")
```

| 参数 Flag | 默认 Default | 说明 Notes |
|---|---|---|
| `-port` | `1090` | SOCKS5 代理端口 / SOCKS5 listen port |
| `-pwd` | `password` | 密码，与 Worker Secret `PASSWORD` 一致 / must match Worker secret |
| `-wss` | `""`（必填 / required） | websocket 地址，`[域名]:[端口]` / websocket host:port |
| `-chunk` | `64` | 每帧数据大小 KB，可选值 1–1024 / per-frame size in KB |
| `-debug` | `false` | 是否输出调试信息 / verbose debug output |

### 4.2 运行示例 / Example

Windows / 其它平台同理：

```bat
.\proxy.exe -chunk 64 -wss host.example.com:443 -pwd "password"
```

Linux / OpenWrt (x86_64)：

```sh
./proxy -chunk 64 -wss host.example.com:443 -pwd "password"
```

后台运行（可选）/ run in background:

```sh
nohup ./proxy -port 1090 -wss host.example.com:443 -pwd "password" >/var/log/proxy.log 2>&1 &
```

> 参数帮助文本写作「(非443)」，实际传 `:443` 也能通过校验；确认 Worker 侧域名在 443 上确实接 wss 即可。
> The help text says "(非443)", but `:443` passes validation; just make sure the Worker domain accepts wss on 443.

### 4.3 Telegram 客户端接入（不走 mtg 时）

把 Telegram 的代理设置为 SOCKS5 `127.0.0.1:1090`（无用户名，密码任意或按本地实现），流量即经 WS-Proxy-Client → wss → Worker 出去。更推荐的 Telegram 用法仍是直接用 §3 的 mtg secret 链接。

Point Telegram's proxy settings to SOCKS5 `127.0.0.1:1090`. For Telegram, using the mtg secret link (§3) is recommended.

---

## 5. 命令详细 / Command Reference

一页速查，三端并列。/ one-page cheat sheet, all three roles.

### 5.1 Server（WS-Proxy-Server）

```bash
npm create cloudflare@latest -- my-ws-proxy && cd my-ws-proxy
npx wrangler secret put PASSWORD
npx wrangler deploy
```

### 5.2 Router（mtg）

| 场景 Task | 命令 Command |
|---|---|
| 生成密钥 generate secret (Windows) | `mtg-windows-amd64.exe generate-secret example.com` |
| 生成密钥 hex | `mtg-windows-amd64.exe generate-secret --hex example.com` |
| 运行 run | `mtg-windows-amd64.exe run config.toml` |
| OpenWrt 安装 install | `opkg install <ipk 文件>`（25.12+：`apk add --allow-untrusted --no-network <apk>`） |
| 配置文件 config | `/etc/mtg/config.toml` |
| 启动 start | `/etc/init.d/mtg start` |
| 开机启动 enable | `/etc/init.d/mtg enable` |
| 重启 restart | `/etc/init.d/mtg restart` |
| 生成接入链接 links | `mtg access /etc/mtg/config.toml` |
| 简单模式 simple-run | `mtg simple-run -n 1.1.1.1 -t 30s -a 512kib 127.0.0.1:3128 <secret>` |

### 5.3 Client（WS-Proxy-Client）

```bat
.\proxy.exe -chunk 64 -wss host.example.com:443 -pwd "password"
```

```sh
./proxy -port 1090 -chunk 64 -wss host.example.com:443 -pwd "password" -debug
```

### 5.4 编译 Build（Go）

```bash
# mtg / proxy 通用 / either binary
CGO_ENABLED=0 GOOS=linux GOARCH=amd64 \
  go build -trimpath -ldflags="-s -w" -o mtg .
# Windows:
GOOS=windows GOARCH=amd64 go build -trimpath -ldflags="-s -w" -o proxy.exe .
# mipsle 无 FPU / mipsle soft-float:
GOOS=linux GOARCH=mipsle GOMIPS=softfloat go build -trimpath -ldflags="-s -w" -o mtg .
```

---

## 6. 端到端快速开始 / End-to-end Quick Start

```text
① 部署 WS-Proxy-Server（Worker）+ 设 PASSWORD + 绑自定义域名 host.example.com
② 路由器：opkg/apk 安装 mtg，编辑 /etc/mtg/config.toml（secret 与 wss 地址指向该域名）
③ /etc/init.d/mtg enable && /etc/init.d/mtg start
④ 生成 secret 与 tg 链接，导入 Telegram
⑤（可选）Cloudflare WAF 加 require-pq-tls 规则
```

```text
① Deploy WS-Proxy-Server (Worker) + set PASSWORD + bind host.example.com
② Router: install mtg via opkg/apk, edit /etc/mtg/config.toml (secret + wss endpoint)
③ /etc/init.d/mtg enable && /etc/init.d/mtg start
④ Generate secret + tg link, import into Telegram
⑤ (optional) add a require-pq-tls WAF rule on Cloudflare
```

调试链路可先用 WS-Proxy-Client 验证隧道本身：

Debug the tunnel alone with WS-Proxy-Client first:

```bat
.\proxy.exe -chunk 64 -wss host.example.com:443 -pwd "password"
```

---

## 7. 安全强化 / Security Hardening

| 措施 Measure | 说明 Notes |
|---|---|
| 密码只放 Secret | Worker 代码无明文；定期更换 / no plaintext; rotate periodically |
| WAF `require-pq-tls` | `http.host eq "host.example.com" and not cf.tls_client_key_exchange_group in {"X25519MLKEM768"}` → 阻止。只放行后量子协商的客户端，挡掉老栈/大多数爬虫 |
| WAF `ban DNS` | 拦截 `X-Target` 指向 `1.1.1.1` 等 DoH 的请求 |
| SOCKS5 不入公网 | WS-Proxy-Client 无本地认证，1090 只绑 LAN / keep 1090 on LAN |
| conffiles 保护 | 升级不覆盖 `/etc/mtg/config.toml` |

> `require-pq-tls` 是正面收益：它把 TLS 握手阶段的密码学能力变成准入条件，既挡扫描，也为「先收集、后解密」提前设防。

---

## 8. 持久化、打包与编译 / Persistence, Packaging & Build

### 8.1 procd 自启（OpenWrt）

`/etc/init.d/mtg` 核心片段：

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

### 8.2 包格式 / Package formats

| 系统 OS | 包格式 Package | 安装 Install |
|---|---|---|
| OpenWrt ≤ 24.10 | `.ipk`（opkg） | `opkg install mtg*.ipk` |
| ImmortalWrt / OpenWrt ≥ 25.12 | `.apk`（opkg 已退役） | `apk add --allow-untrusted --no-network /tmp/mtg_*.apk` |

手工解包兜底 / manual fallback:

```sh
mkdir -p /tmp/m && cd /tmp/m
tar -xzf mtg_*.ipk && tar -xzf data.tar.gz
cp ./usr/bin/mtg /usr/bin/ && chmod 0755 /usr/bin/mtg
cp -r ./etc/mtg /etc/ && chmod 0600 /etc/mtg/config.toml
cp ./etc/init.d/mtg /etc/init.d/ && chmod 0755 /etc/init.d/mtg
/etc/init.d/mtg enable && /etc/init.d/mtg restart
```

> **CI 提示**：Ubuntu 25.10+ 默认 coreutils 为 Rust 版 uutils，`install --version` 不含 `GNU`，会让旧 OpenWrt SDK 的 prereq 失败。可直接用 `tar` 构造 ipk，绕开 SDK。

---

## 9. 排错 / Troubleshooting

### 9.1 Server（Worker）

| 现象 Symptom | 原因 Cause |
|---|---|
| 返回 404 | 密码错误 / `X-Target` 非法 / 未设 PASSWORD / 被 WAF 拦 |
| 101 后立刻断开 | 目标 TCP 连不上 / 超时 |
| 握手成功无流量 | `binaryType` 未生效 / 消息类型未识别 / 乱序 |
| 日志「积压超限」 | 调大 `WS_BACKLOG_MAX` 或目标读得慢 |
| 日志「1102」 | isolate 内存超限，调小 backlog |
| 请求量异常 | 有客户端把 DNS/DoH 也走了代理 |

### 9.2 Router / Client

| 现象 Symptom | 原因 Cause |
|---|---|
| `proxy: not found` | ash 不搜当前目录，用 `./proxy` 或绝对路径（Windows 习惯差异） |
| `not found`（文件存在） | 动态链接缺 glibc 加载器 → 用 `CGO_ENABLED=0` 静态编译 |
| `malformed HTTP response "\x00\x00\x12..."` | ALPN 协商成了 h2，需强制 http/1.1 |
| 几秒后自动重连 | 未发 Close frame，对端读到 RST（本 fork 已修） |
| CPD / `setting CPD result No internet` | 与 mtg 无关，是 ttdl/luci 的连通性检测，忽略即可 |
| `apk add` 显示 `Downgrading` | 包库状态与落盘不一致，卸载后重装一次 |

---

## 10. 实战附录 / Field Notes

以下是把链路从「能连」推到「无人值守 + 抗 HNDL」过程中踩过的结论。

Hard-won notes from getting this from "connects" to "unattended + HNDL-resistant".

### 10.1 ALPN 为什么必须 http/1.1

WebSocket 握手依赖 HTTP/1.1 `Upgrade: websocket` + `101 Switching Protocols`。HTTP/2 明令禁止 101 与逐跳头；协商成 h2 时服务端回 SETTINGS 帧，客户端还在等 101，于是 `malformed HTTP response`。Upgrade 成功后已无 HTTP 请求，多路复用也无收益，故强制 `http/1.1` 不损失性能，反而更贴近真实浏览器的 WS 特征。

### 10.2 后量子密钥协商 X25519MLKEM768

- 旧预设 `Hello360_7_5` 只有 P-256/P-384/P-521，无 TLS 1.3 PQ 组 → CF 侧观察到 `P-384`。
- 改用 uTLS `HelloChrome_Auto`（= Chrome 133），其 `SupportedCurves` / `KeyShare` 已含 `X25519MLKEM768`（IANA 4588 / 0x11EC）。
- 校验：CF WAF `require-pq-tls`；或读 Logpush 字段 `cf.tls_client_key_exchange_group` / `ClientTLSKeyExchangeGroup`。
- 背景：NSA / CISA / NIST 推动 ML-KEM（FIPS 203）；X25519MLKEM768 是产业界落地的事实标准。

### 10.3 验证 PQ 的「拦截法」

```text
规则: (http.host eq "host.example.com")
      and not cf.tls_client_key_exchange_group in {"X25519MLKEM768"}
动作: 阻止 (Block)
判读: 能通 = 非 PQ；被拦 = 这条就是 PQ。
```

把可观测字段变成执行判据，二分无中间态。验证完可转为常态防线（见 §7）。

### 10.4 IPv6

全链路 dual-stack：Go `net.Listen` 默认双栈；`X-Target` 支持 `[IPv6]:port`；`net.JoinHostPort` 自动加方括号；出栈由系统按 RFC 6724 选源。

### 10.5 本 fork 关键修复

| # | 内容 |
|---|---|
| 1 | ALPN 强制 http/1.1 + 握手后校验 NegotiatedProtocol |
| 2 | 优雅关闭：发 Close frame + 宽限/硬关兜底；转发 TextMessage |
| 3 | 日志分级，`[ERROR]` 只留真异常 |
| 4 | 出站 uTLS `HelloChrome_Auto`，获得 X25519MLKEM768 混合 PQ |
| 5 | CI 去 SDK，直接 `tar` 构造 ipk；适配 apk-only 的新固件 |

---

## License

MIT（上游 mtg / WS-Proxy 各自许可见原仓库）。

---

<!--
=============================== ENGLISH MIRROR ================================
Same structure, concise. All commands and flag names are identical to Chinese.
================================================================================
-->

# Trinitary Deployment Guide (English)

## Repos
- Server: https://github.com/taiyangjike/WS-Proxy-Server (Cloudflare Workers, WebSocket → TCP)
- Router: https://github.com/taiyangjike/mtg (OpenWrt, MTPROTO proxy, wss outbound)
- Client: https://github.com/taiyangjike/WS-Proxy-Client (generic SOCKS5-over-WS)

## 1 Architecture
`Telegram App --MTProto--> mtg (router) --wss(ALPN=http/1.1, X25519MLKEM768)--> Cloudflare Edge + Worker --TCP--> Target`.
Alternative inbound: any TCP app --SOCKS5--> WS-Proxy-Client --(same wss tunnel)--> Worker.

## 2 Server — WS-Proxy-Server
Deploy: `npm create cloudflare@latest -- my-ws-proxy && cd my-ws-proxy`, replace `src/index.js`, `npx wrangler secret put PASSWORD`, `npx wrangler deploy`, bind custom domain `host.example.com`. Without PASSWORD everything returns a 404 decoy page.
Client sends headers `X-Password` and `X-Target` (`domain:port` / IPv4 / `[IPv6]:port` / bare IPv6). Response: 404 on failure, `101` before TCP connect, `ws.close(1011)` on TCP failure/timeout. 101 is returned first on purpose so client libraries don't crash on the abnormal upgrade path.
Key implementation: `ws.binaryType="arraybuffer"` (accept ArrayBuffer/string/Blob), serialize all message types on one Promise chain (Blob→ArrayBuffer is async, reordering kills MTProto), `ByteLengthQueuingStrategy` backpressure with force-close past `WS_BACKLOG_MAX`, constant-time password compare, no logging on rejection paths.
Limits: cannot connect Cloudflare-owned IPs; no send backpressure; 128MB isolate memory; 100k req/day free tier; no per-IP concurrency limit.

## 3 Router — mtg (OpenWrt)
Generate secret (Windows):
```
mtg-windows-amd64.exe generate-secret example.com
mtg-windows-amd64.exe generate-secret --hex example.com
```
Run:
```
mtg-windows-amd64.exe run config.toml
```
Minimal `config.toml`: `secret = "<hex><hostname>"`, `bind-to = "0.0.0.0:443"`.
OpenWrt:
```
opkg install <ipk file>            # 25.12+: apk add --allow-untrusted --no-network <apk>
# config: /etc/mtg/config.toml
/etc/init.d/mtg start
/etc/init.d/mtg enable
```
Outbound TLS: force ALPN `http/1.1` (WS requires HTTP/1.1 Upgrade); uTLS `HelloChrome_Auto` fingerprint; PQ `X25519MLKEM768` keyshare; graceful Close frame; full dual-stack IPv6.

## 4 Client — WS-Proxy-Client
Flags (verbatim from source):
```
port    = flag.Int("port", 1090, "SOCKS5 代理端口")
passwd  = flag.String("pwd", "password", "密码")
wssHost = flag.String("wss", "", "websocket地址,[域名]:[端口](非443)")
ckSize  = flag.Int("chunk", 64, "websocket每一帧的数据大小(KB),可选值:1-1024")
debug   = flag.Bool("debug", false, "是否输出调试信息")
```
Run (Windows):
```
.\proxy.exe -chunk 64 -wss host.example.com:443 -pwd "password"
```
Run (Linux / OpenWrt):
```
./proxy -chunk 64 -wss host.example.com:443 -pwd "password"
```
Then point any SOCKS5-aware app (or Telegram proxy settings) to `127.0.0.1:1090`. For Telegram, the mtg secret link is preferred.

## 5 Quick Start
① Deploy Worker + PASSWORD + domain. ② Install mtg on the router, edit `/etc/mtg/config.toml`. ③ enable + start. ④ Import the tg link. ⑤ optional PQ WAF rule. Use WS-Proxy-Client first to validate the tunnel alone.

## 6 Security
Secret-only password; `require-pq-tls` WAF rule (PQ-only admission); `ban DNS` rule; keep SOCKS5 1090 on LAN; conffiles protect config on upgrade.

## 7 Persistence & Build
procd init with `respawn 3600 5 0`, `enable`, `start`; self-heal test via `kill -9 $(pidof mtg); sleep 8; pidof mtg`. ipk via opkg (≤24.10), apk (≥25.12). Cross-compile with `CGO_ENABLED=0 GOOS=linux GOARCH=amd64 -trimpath -ldflags="-s -w"`; mipsle-no-FPU needs `GOMIPS=softfloat`. CI: Ubuntu 25.10+ ships uutils coreutils (`install --version` lacks `GNU`), which breaks old OpenWrt SDK prereq — build the ipk with `tar` directly.

## 8 Troubleshooting
Worker: 404 (bad password/target/WAF), 101-then-close (TCP fail), no traffic (binaryType/reorder), backlog/1102 (memory), request spike (DNS/DoH via proxy). Router/Client: `not found` (invoke `./proxy`, or static-build for musl), malformed response (ALPN h2 → force http/1.1), auto-reconnect (missing Close frame), CPD "No internet" (unrelated), apk "Downgrading" (reinstall once).

## License
MIT (see upstream repos).
