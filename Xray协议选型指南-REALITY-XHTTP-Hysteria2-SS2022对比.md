> **太长不看（10 秒选型结论）**：
> - **90% 的新手直接选**：`VLESS + Vision + REALITY`（不用域名，最稳最省心）。
> - **晚高峰丢包、速度拉不满**：再加一个 `Hysteria2`（UDP 高速，和 REALITY 互补）。
> - **有域名 / 想过 Cloudflare CDN / IP 被墙想抢救**：选 `VLESS + XHTTP + TLS`。
> - **有国内中转机 / 专线落地**：选 `Shadowsocks-2022` 或 `Dokodemo-door`（别直接拿去公网裸连过墙）。

`xr` 一共内置了 **9 种协议**，但刻意分成了 **「抗封锁公网协议」** 和 **「内网 / 中转 / 兼容协议」** 两大阵营，就是怕新手一不小心选到早已被精准识别的老协议。下面直接用大白话帮你分清楚。

---

## 一、四大抗封锁公网协议对比（推荐日常翻墙使用）

| 协议代号 | 协议方案 | 传输层 | 要不要域名 | 能不能过 CDN | 一句话特点 |
|---|---|---|---|---|---|
| `vless-reality` | **VLESS + Vision + REALITY** | TCP (raw) | ❌ 不需要 | ❌ 不能 | **主力首选**。直听 443，借用大厂真证书伪装，稳、快、省事 |
| `vless-xhttp-reality` | **VLESS + XHTTP + REALITY** | TCP (XHTTP) | ❌ 不需要 | ❌ 不能 | **无域名备选**。具备 HTTP 拟态特性，适合想尝鲜 XHTTP 又不想买域名的人 |
| `vless-xhttp-tls` | **VLESS + XHTTP + TLS** | TCP (XHTTP+TLS) | ✅ 需要 | ✅ 支持 | **CDN 与抢救利器**。自动装 Caddy 签证书，可过 Cloudflare 隐藏真实 IP |
| `hysteria2` | **Hysteria2（Xray 原生）** | UDP (QUIC) | ⭕ 可选 | ❌ 不能 | **晚高峰提速神器**。高丢包线路照样跑满带宽，支持 UDP 端口跳跃 |

---

## 二、最常被问到的 3 个对比问题

### 1. `VLESS + Vision + REALITY` 和 `Hysteria2` 哪个更好？
它们不是谁替代谁的关系，而是互补的绝配：

- **REALITY 走 TCP**：抗封锁隐蔽性最强，在公司网、校园网、酒店 Wi-Fi 这类复杂网络环境下几乎都能 100% 连通，很适合当**全天候主力**。缺点是普通 VPS 晚高峰回国内丢包严重时，TCP 会主动降速。
- **Hysteria2 走 UDP/QUIC**：天生不怕丢包，普通廉价 VPS 晚高峰也能轻松跑满、4K 秒开。缺点是部分地区运营商或内网会对 UDP 限速甚至封禁（开启端口跳跃能缓解大部分限速，但通用性还是比不上 TCP）。

> [!TIP]
> **老手标配的“双保险”搭法**
>
> 一台 VPS 上同时开 `vless-reality`（TCP 443）+ `hysteria2`（随机 UDP 端口 + 端口跳跃）。平时挂 REALITY 稳如老狗，晚上看高码率视频卡顿了就秒切 Hysteria2 飙车。两者跑在同一个 `xray` 进程里，几乎不额外占内存。

### 2. `VLESS + Vision + REALITY` 和 `VLESS + XHTTP + REALITY` 怎么选？
- **优先选 `VLESS + Vision + REALITY`**：最成熟，几乎所有主流新老客户端都兼容，性能开销也最小。
- **什么时候选 `VLESS + XHTTP + REALITY`**：如果你那边的网络对普通流式 TCP 特征比较敏感，或者想试试 Xray 新一代 XHTTP 传输协议但手头还没域名，可以用它当无域名备选。

### 3. 为什么 `xr` 用 XHTTP 而不是以前常见的 WebSocket (WS) / gRPC？
XHTTP 是 Xray-core 官方推出的新一代统一传输层协议，吸收并取代了旧版 WebSocket 和 gRPC 的长处：既能像普通 HTTP 请求一样稳稳穿过 Cloudflare 这类 CDN，又能根据网络环境自动切换模式（`mode: auto`），抗特征识别和吞吐表现都比老旧 WS/gRPC 强不少。

---

## 三、另外 5 种协议是干嘛的？（⚠️ 请勿直接公网裸连过墙）

`xr` 也内置了 5 种经典工具型协议，但**它们不具备现代抗封锁能力**，只适用于特定场景：

| 协议代号 | 协议方案 | 正确使用姿势 | 为什么不建议公网直连翻墙？ |
|---|---|---|---|
| `ss2022` | **Shadowsocks-2022** | 国内中转机 → 海外落地机、IPLC/IEPL 专线落地 | 加密极快、几乎零延迟，但无 TLS 伪装，公网裸奔容易被主动探测或封端口 |
| `socks5` | **SOCKS5（带认证）** | 本机回环（`127.0.0.1`）链式代理、爬虫/终端工具代理 | 明文协议，无抗封锁特征；强烈建议仅监听本机或在私有内网使用 |
| `http` | **HTTP 代理（带认证）** | 开发工具（Git/Docker/curl）临时代理、内网分发 | 同上，仅用于可信内网或本机环境 |
| `vmess-tcp` | **VMess-TCP** | 家里老旧路由器/电视盒子等不支持 VLESS 的远古客户端 | 历史兼容方案，缺少现代抗探测机制 |
| `dokodemo` | **Dokodemo-door** | 轻量 TCP/UDP 端口转发中转（如把中转机流量转发到落地机） | 本质是流量转发器，不产生客户端分享链接 |

---

## 四、按你的 VPS 情况对号入座

| 你的实际情况 | 推荐部署方案 | 对应教程 |
|---|---|---|
| **刚买第一台海外 VPS，没域名，求省心** | `vless-reality`（装完默认就是它） | [VLESS + Vision + REALITY 一键搭建教程](VLESS-Vision-REALITY-一键搭建教程) |
| **廉价普通线路 VPS，晚高峰丢包卡顿** | `vless-reality` + `hysteria2`（开端口跳跃） | [Xray 原生 Hysteria2 与 UDP 端口跳跃教程](Xray-原生-Hysteria2-搭建与UDP端口跳跃教程) |
| **手头有域名，想藏真实 IP 或套 Cloudflare 优选** | `vless-xhttp-tls` + Cloudflare CDN | [VLESS + XHTTP + TLS 与过 Cloudflare CDN 教程](VLESS-XHTTP-TLS-搭建与过Cloudflare-CDN教程) |
| **VPS 的 IP 被墙了（国外通、国内不通）** | `vless-xhttp-tls` 套 Cloudflare 橙云抢救 | [VLESS + XHTTP + TLS 与过 Cloudflare CDN 教程](VLESS-XHTTP-TLS-搭建与过Cloudflare-CDN教程) |
| **甲骨文/AWS/搬瓦工单机给家人朋友共用** | 任意抗封锁协议 + `xr user` 单端口多用户 | 先装好节点，再运行 `xr user` 新增用户 |
| **还没买 VPS / 嫌自建维护太麻烦** | 练手用 Vultr 按小时计费；主力用搬瓦工 CN2 GIA；免维护直接用官方 JMS | [VPS 选购与线路指南](VPS选购与线路指南-搬瓦工CN2-GIA-Vultr按小时计费与免折腾JMS) |

---

### 下一步推荐阅读
- ✨ [VLESS + Vision + REALITY 一键搭建教程（免域名）](VLESS-Vision-REALITY-一键搭建教程)
- ⚡ [Xray 原生 Hysteria2 搭建与 UDP 端口跳跃教程](Xray-原生-Hysteria2-搭建与UDP端口跳跃教程)
- ☁️ [VLESS + XHTTP + TLS 搭建与过 Cloudflare CDN 教程](VLESS-XHTTP-TLS-搭建与过Cloudflare-CDN教程)
- 📱 [客户端导入教程：v2rayN / v2rayNG / Shadowrocket / Karing](客户端导入教程-v2rayN-v2rayNG-Shadowrocket-Karing)
