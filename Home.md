欢迎使用 **Xray 轻量化一键管理脚本（`xr` / `xrayctl`）** 官方文档库 👋

如果你想在自己的 Linux VPS 上快速、省心、干净地搭一套能长期稳定使用的 Xray 代理节点——**不想折腾笨重的 Web 面板，不想被一堆看不懂的英文配置选项劝退，也不想装完出问题后无从下手**，那你找对地方了。

> [!TIP]
> **新手 30 秒极速上手**
>
> 只需要一台海外 64 位 Linux 服务器（Debian / Ubuntu / Rocky Linux / AlmaLinux 等），登录 `root` 后粘贴这一行，**一路回车**，1 分钟内就能拿到可直接扫码或导入的 **VLESS + Vision + REALITY** 节点：
> ```bash
> bash <(curl -fsSL https://raw.githubusercontent.com/xyz690/xray/main/install.sh)
> ```
> AWS、Oracle（甲骨文）、GCP 或 Ubuntu 云服务器默认一般不是 `root` 登录，先执行 `sudo -i` 切到 `root`，再跑上面的命令就行。

---

## 为什么选择 `xr`（`xrayctl`）？

市面上 Xray 的脚本和面板已经不少了，我们在设计 `xr` 时，重点解决的都是新手和运维平时最容易踩的几个坑：

- **开箱即用，默认就是目前最省心的方案**：默认部署 `VLESS + XTLS-Vision + REALITY`（监听 443 端口），**不需要域名，也不用折腾 SSL 证书**，装完直接吐出中文参数表、分享链接和终端二维码。
- **不装多余面板，极度省内存**：纯原生 `Xray-core` 加上官方目录结构（`/usr/local/bin/xray`、`/usr/local/etc/xray`），512MB 甚至 256MB 的小内存 VPS 都能稳稳跑起来。
- **原生单进程 Hysteria2 + 按需安装 Caddy**：跑 Hysteria2 不需要再多装一套服务端；只有当你真的需要带域名过 CDN 的 `VLESS + XHTTP + TLS` 时，才会按需装上 Caddy 帮你自动申请和续期证书。
- **改配置不怕改炸**：每个节点独立存放在 `conf.d/` 下，每次改动前都会先跑 `xray run -test` 校验，没通过就自动回滚，不会把正在用的节点搞断线。
- **内置中文排错助手**：连不上时不用满世界翻日志，直接敲 `xr doctor` 做一次全身体检，再跑 `xr ping` 看端口有没有被墙，问题出在哪一目了然。

---

## 按你的需求直接挑一篇看

### 🔰 我是第一次搭，想最快用上

1. **[VLESS + Vision + REALITY 一键搭建教程（免域名）](VLESS-Vision-REALITY-一键搭建教程)**<br>
   从零开始，包含 `root` 切换、一路回车安装、无人值守 `--auto` 用法，以及装完后怎么看节点信息。

2. **[客户端导入教程：v2rayN / v2rayNG / Shadowrocket / Karing](客户端导入教程-v2rayN-v2rayNG-Shadowrocket-Karing)**<br>
   拿到链接或二维码之后，电脑（Windows / macOS）和手机（Android / iOS）怎么 3 步导入并连上网。

### 🤔 我想先搞清楚选哪种协议更好

- **[Xray 协议选型指南：REALITY / XHTTP / Hysteria2 / SS2022 怎么选](Xray协议选型指南-REALITY-XHTTP-Hysteria2-SS2022对比)**<br>
  抛开晦涩难懂的原理，直接按你的 VPS 线路情况、有没有域名、晚高峰卡不卡、需不需要中转，给出最简单的搭配方案。

### ⚡ 我想加装高速协议、套 CDN 或做中转落地

- **[Xray 原生 Hysteria2 搭建与 UDP 端口跳跃教程](Xray-原生-Hysteria2-搭建与UDP端口跳跃教程)**<br>
  晚高峰丢包、TCP 拉不动速度？用 Xray 原生 Hysteria2 跑满 QUIC/UDP，并自动配置 `nftables/iptables` 端口跳跃，避免运营商 QoS 限速。

- **[VLESS + XHTTP + TLS 搭建与过 Cloudflare CDN 教程](VLESS-XHTTP-TLS-搭建与过Cloudflare-CDN教程)**<br>
  手里有域名、想隐藏服务器真实 IP，或者 IP 被封想靠 Cloudflare 套一层 CDN 救活？看这篇手把手配置。

- **[中转与落地指南：Shadowsocks-2022 / SOCKS5 / Dokodemo 端口转发](中转与落地指南-Shadowsocks2022-SOCKS5与Dokodemo端口转发)**<br>
  玩专线落地、国内中转机流量转发，或者给本机工具开带认证的 SOCKS5/HTTP 代理？看这篇划清安全边界。

### 🩺 遇到问题了？照着排错 2 分钟定位

- **[Xray 搭建完连不上怎么办？排查与端口被墙检测指南](Xray搭建完连不上怎么办-排查与端口被墙检测指南)**<br>
  用 `xr doctor` + `xr ping` 四象限法，30 秒分清是「云安全组没放行」「端口被墙」还是「客户端漏了配置」。

- **[云服务器安全组与防火墙放行教程（AWS / Oracle / 阿里云 / 腾讯云 / GCP）](云服务器安全组与防火墙放行教程-AWS-Oracle-阿里云-腾讯云)**<br>
  一步步图文级指引，帮你在各大云厂商网页后台准确放行 TCP / UDP 端口。

- **[REALITY 伪装目标域名（SNI）怎么选？避坑清单与实测方法](REALITY伪装目标域名SNI怎么选-避坑清单与实测方法)**<br>
  为什么不选 `apple` / `microsoft`，以及怎么用 `xray tls ping` 实测挑出同机房低延迟的黄金域名。

### ⚙️ 进阶运维与多人共享

- **[单节点多用户管理、共享 443 端口与实时流量监控](单节点多用户管理-共享443端口与实时流量监控)**<br>
  给家人或多设备分开建账号、随时单独取消权限、用 `xr export` 批量导出，以及像 `top` 一样实时看网速。

- **[纯 IPv6 VPS、双栈服务器与中转域名部署指南](纯IPv6-VPS双栈服务器与中转域名部署指南)**<br>
  解决纯 IPv6 拉不动 GitHub、双栈强行走 IPv6，以及用 `xr host` 自动替换中转域名 / DDNS。

- **[路由安全与性能优化：防内网 SSRF、屏蔽 BT 与开启 BBR](路由安全与性能优化-防内网SSRF-屏蔽BT与开启BBR)**<br>
  一键屏蔽 BT 防 DMCA 版权封机、防 SSRF 原理解析，以及开启内核原生的 TCP BBR 加速。

- **[配置备份迁移、内核更新与彻底卸载指南](配置备份迁移-内核更新与彻底卸载指南)**<br>
  到期换机 3 步无痛迁移、按组件升级 `Xray-core` / Geo / Caddy，以及零残留卸载。

- **[CLI 命令速查与架构设计（全量命令参数手册）](CLI命令速查与架构设计-xr全量命令参数手册)**<br>
  所有 `xr` 子命令、别名、`--auto` 参数与官方 `/usr/local/etc/xray/conf.d` 目录结构全览。

---

## 常用命令速查（记住 `xr` 就够了）

装好之后平时其实不用背命令，在服务器终端敲一个 **`xr`** 就能呼出中文交互菜单，按数字选功能就行。如果你更习惯直接敲命令行，平时最常用的就是下面这几个：

```bash
xr                  # 打开中文交互菜单（最省心）
xr list             # 看看当前机器上都装了哪些节点
xr info             # 重新查看节点参数、分享链接和二维码
xr export           # 一次性导出所有节点链接（换手机/电脑批量粘贴超方便）
xr add              # 添加新节点（比如再加一个 Hysteria2 或 XHTTP-TLS）
xr edit             # 修改端口、SNI、UUID，或给节点增删多用户
xr user             # 共享同一个端口，给亲友或多设备分配独立账号
xr doctor           # 装完连不上？先跑它做一键中文体检
xr ping             # 检测端口外网通不通，并生成国内三网测墙链接
xr update           # 一键升级 Xray 内核、Geo 规则、脚本或 Caddy
```

---

## 环境要求一览

| 项目 | 要求说明 |
|---|---|
| **操作系统** | Debian 11+ / Ubuntu 20.04+ / Rocky Linux 8+ / AlmaLinux 8+ / CentOS Stream 8+ / Fedora（需支持 `systemd`） |
| **CPU 架构** | 64 位 Linux（`x86_64` / `arm64`，甲骨文 ARM 免费机完全支持） |
| **账号权限** | 需要 `root` 权限（非 root 用户请先执行 `sudo -i`） |
| **内存建议** | 最低 256MB 即可流畅运行，推荐 512MB 及以上 |

---

## 还没买 VPS？按需求 10 秒挑一台

| 你的需求 | 推荐方案 | 说明与教程直达 |
|---|---|---|
| **学习练手 / 临时验证** | **Vultr** | 按小时计费、用完随手删除更省钱 → [Vultr 注册教程](https://www.itblogcn.com/article/registervultr.html) |
| **长期稳定、低延迟主力** | **搬瓦工 CN2 GIA** | 三网优质直连不拥堵 → [注册教程（附优惠券）](https://www.itblogcn.com/article/bwg-register.html) · [在售列表](https://www.itblogcn.com/bwg/products.html) |
| **嫌自建麻烦 / 怕被墙** | **搬瓦工官方 JMS** | 官方免维护、被墙自动免费换 IP → [JMS 官方线路介绍](https://www.itblogcn.com/article/1012.html) |

> 更多线路对比和选机建议，详见：[VPS 选购与线路指南](VPS选购与线路指南-搬瓦工CN2-GIA-Vultr按小时计费与免折腾JMS)。

---

> 遇到文档没写明白的地方，欢迎直接去 [GitHub Issues](https://github.com/xyz690/xray/issues) 提问。提问时建议顺手贴一下 `xr doctor` 的输出结果（注意把自己的服务器 IP 和域名打码）。
