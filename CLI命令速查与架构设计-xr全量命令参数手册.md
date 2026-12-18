> **太长不看**：平时敲个 `xr` 回车进中文菜单就够用了；如果你习惯在终端里一条命令搞定，或者想把 `xr` 接进自己的自动化脚本，下面就是完整的 **CLI 命令速查表 + 底层目录与架构说明**。

---

## 一、`xr` 全量命令速查表

> 说明：管理命令完整名称是 `xrayctl`，短命令是 **`xr`**（两者完全等价）。我们刻意不占用官方原生的 `xray` 命令，所以你随时都能直接调用原生的 `xray version`、`xray tls ping`、`xray x25519` 等工具。

### 1. 节点管理与导出
| 命令 | 简写别名 | 作用说明 |
|---|---|---|
| `xr` | `xr menu` | 打开中文交互式管理主菜单 |
| `xr list` | `xr ls` | 表格列出全部已配置节点（名称、协议、端口、用户数等） |
| `xr info [tag] [用户]` | `xr i` | 查看节点中英文对照参数卡片、分享链接与终端二维码 |
| `xr url [tag] [用户]` | `xr link`, `xr l` | 仅输出纯分享链接（方便复制或脚本管道调用） |
| `xr qr [tag] [用户]` | `xr q` | 仅输出节点终端二维码 |
| `xr export [--base64]` | `xr exp` | 批量导出全部节点与多用户分享链接（支持 `--base64` 订阅格式） |
| `xr add [协议] [选项...]` | `xr a` | 添加新节点（不带参数进入分组中文向导） |
| `xr edit [tag]` | `xr c`, `xr change` | 修改节点端口、UUID/密码、SNI、指纹或进入多用户管理 |
| `xr user [动作] [tag] [用户]` | `xr usr` | 单节点多用户管理（动作支持 `list` / `add` / `del` / `info` / `url` / `qr`） |
| `xr del [tag] [--yes]` | `xr rm`, `xr d` | 删除节点并自动回收端口、端口跳跃规则、证书与 Caddy 站点 |

### 2. 排错、运维与安全
| 命令 | 简写别名 | 作用说明 |
|---|---|---|
| `xr doctor` | `xr diag`, `xr check` | 一键体检与新手中文排错报告（含外网连通性检测） |
| `xr ping [tag\|all\|端口\|IP:端口]` | `xr probe` | 检测节点或任意端口的外网连通性（Check-Host）并生成 `tcp.ping.pe` 被墙对照链接 |
| `xr status\|start\|stop\|restart` | `xr s` (status) | 控制 `xray.service` 启停与状态查看 |
| `xr test` | `xr t` | 调用 `xray run -test` 校验全量配置语法 |
| `xr log [status\|on\|off]` | — | 查看访问日志或切换开关（默认关闭防占满磁盘） |
| `xr logerr` | — | 查看最近 50 行错误日志 |
| `xr traffic [动作]` | `xr stats`, `xr stat` | 实时流量监控（动作支持 `show` / `on` / `off` / `reset` / `watch [秒]` / `status`） |
| `xr host [模式或地址]` | — | 设置对外连接地址（`status` / `auto` / `ipv4` / `ipv6` / `<自定义域名或IP>`） |
| `xr firewall [status\|sync]` | `xr fw` | 查看本机防火墙状态、需放行端口或重新同步放行规则 |
| `xr routing [项] [on\|off]` | `xr route` | 切换基础安全路由规则（`status` / `private` / `bt` / `ad`） |
| `xr bbr` | — | 一键开启内核 TCP BBR 拥塞控制加速 |
| `xr backup [输出路径]` | — | 一键打包备份全部配置、证书、状态与 Caddy 站点（`.tar.gz`） |
| `xr restore <归档> [--yes]` | — | 从备份归档恢复配置（内建 `xray run -test` 预校验回滚） |
| `xr update [组件] [版本]` | `xr u` | 更新组件（`core` / `geo` / `script` / `caddy`） |
| `xr uninstall [--yes] [--keep-caddy]` | `xr un` | 彻底卸载并回收所有规则与残留 |
| `xr version` | `-v`, `--version` | 显示 `xr` 脚本版本与 `Xray-core` 内核版本（无需 root） |
| `xr help` | `-h`, `--help` | 打印完整命令行帮助文档（无需 root） |

---

## 二、`xr add` 与 `install.sh` 自动化参数速查

### 1. `install.sh` 安装参数
```bash
bash <(curl -fsSL https://raw.githubusercontent.com/xyz690/xray/main/install.sh) [选项]
```
- `--auto`：全自动静默安装（默认部署 443 端口 `vless-reality`）
- `--port <端口>`：指定初始节点监听端口
- `--sni <域名>`：指定初始节点的 REALITY 伪装目标域名
- `--version <版本>`：安装指定版本的 Xray-core（如 `v26.11.9`）
- `--proxy <URL>`：通过代理下载脚本、内核和 Geo 数据（如 `http://127.0.0.1:7890`）
- `--skip-node`：只装 Xray 内核和 `xr` 命令，不自动创建初始节点（适合换机恢复前预装）
- `--branch <分支>`：指定拉取脚本的分支（默认 `main`）

### 2. `xr add` 支持的协议代号与常用选项
- **抗封锁公网协议**：`vless-reality`（别名 `reality` / `vr`）、`vless-xhttp-reality`（`xhttp-reality` / `vxr`）、`vless-xhttp-tls`（`xhttp-tls` / `xhttp`）、`hysteria2`（`hy2` / `hy`）
- **内网与中转协议**：`ss2022`（`ss`）、`socks5`（`socks`）、`http`、`vmess-tcp`（`vmess`）、`dokodemo`（`forward`）
- **常用参数**：`--tag <名>`、`--port <端口>`、`--sni <域名>`、`--fp <指纹>`、`--domain <域名>`、`--path <路径>`、`--masq <伪装URL>`、`--hop <起-止>`、`--cert <文件> --key <文件>`、`--method <算法>`、`--user <用户> --pass <密码>`、`--listen <地址>`、`--target <主机:端口>`、`--network <tcp,udp>`、`--auto`、`--no-qr`、`--no-check`

---

## 三、官方标准目录布局（为什么敢说干净好维护？）

`xr` 严格遵循 Xray-core 官方推荐路径，不会往 `/etc` 或 `/root` 下乱塞私有文件，哪怕以后脱离脚本自己手动维护也一目了然：

```text
/usr/local/bin/xray                    # Xray-core 官方二进制（保留原生命令不抢占）
/usr/local/bin/xr -> xrayctl           # 管理脚本短命令软链
/usr/local/share/xray/                 # geoip.dat 与 geosite.dat 路由规则库
/usr/local/share/xrayctl/              # xr 管理脚本本体与模块化 src/*.sh

/usr/local/etc/xray/
├─ config.json                         # 基础配置（log / routing / outbounds / 可选 stats API）
├─ conf.d/                             # 核心设计：每个节点一个独立 JSON 文件（-confdir 加载）
│  ├─ vless-reality-443.json
│  └─ hysteria2-34567.json
├─ certs/                              # Hysteria2 自签名证书与私钥
└─ state/                              # 脚本状态持久化（防火墙端口、端口跳跃、路由、节点元数据等）

/var/log/xray/                         # error.log 与按需开启的 access.log
/etc/caddy/Caddyfile & conf.d/         # 仅在部署 VLESS-XHTTP-TLS 时按需安装生成
/etc/systemd/system/xray.service       # systemd 服务单元（配置 StartLimitIntervalSec=0 保障自愈）
```

---

## 四、`xr` 的四大核心工程设计原则

1. **单节点独立文件 + 原子校验回滚**：
   所有配置都用 `jq` 生成标准 JSON（杜绝 `sed` / `awk` 拼文本把语法搞坏）。每次新增、修改节点或切换路由前，先写进临时文件跑一遍 `xray run -test -config ... -confdir ...` 预校验，**校验不通过就直接丢弃变更、保留原配置**，绝不会把正在跑的生产节点改挂。

2. **原生单进程、按需组件、超低内存**：
   没有 Web 后台、没有数据库、没有多余的守护进程，Hysteria2 直接走 Xray-core 原生入站，Caddy 也只在添加 `VLESS-XHTTP-TLS` 时才按需下载。常规单机内存占用极低，256MB～512MB 的小内存 VPS 长期跑着也很稳。

3. **跨防火墙零暴力干预**：
   自动识别 `firewalld` / `ufw` / `nftables` / `iptables`，只按需精准放行和回收端口；Hysteria2 的端口跳跃用独立的 `inet xray_porthop` 表或 `XRAY_PORTHOP` 链实现，不碰用户原有的规则。

4. **面向 Xray-core v26+ 与多发行版现代 Linux 设计**：
   内置兼容新旧 `xray x25519` 输出格式、v26+ `freedom` 出站的 `firewall` / `finalRules` 私有 IP 规则以及 RHEL 9 `curl-minimal` 等环境差异，支持 Debian / Ubuntu / Rocky / AlmaLinux / CentOS Stream / Fedora 的 `x86_64` 与 `arm64` 架构。

---

### 返回与延伸阅读
- 🏠 [返回 Wiki 首页导航](Home)
- ✨ [VLESS + Vision + REALITY 一键搭建教程](VLESS-Vision-REALITY-一键搭建教程)
- 🩺 [Xray 搭建完连不上怎么办？排查与端口被墙检测指南](Xray搭建完连不上怎么办-排查与端口被墙检测指南)
- 📦 [配置备份迁移、内核更新与彻底卸载指南](配置备份迁移-内核更新与彻底卸载指南)
