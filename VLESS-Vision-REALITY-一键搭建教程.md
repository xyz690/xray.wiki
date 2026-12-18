> **太长不看**：如果你手里只有一台海外 Linux VPS、**没有域名**，只想用最快、最稳的方式把科学上网节点搭起来，选 **VLESS + XTLS-Vision + REALITY** 就对了。用 `xr` 脚本全程不到 1 分钟，装完直接给分享链接和二维码。

---

## 一、为什么推荐先搭 VLESS + Vision + REALITY？

说白了，以前的代理协议大多要你先买域名、再配证书、还得搭伪装网站；而 **REALITY** 的巧妙之处就在于——它直接“借用”一个正规大厂网站的真实 TLS 1.3 证书来做伪装。

- **省钱省事**：不用买域名，也不用折腾 SSL 证书续期。
- **抗主动探测**：如果有审查设备主动来探你的 443 端口，服务器会把请求直接转发给真实的伪装网站，外面看起来就像一个正经合规的 HTTPS 站点。
- **速度和延迟都很优秀**：搭配 `XTLS-Vision` 流控和 `uTLS` 浏览器指纹，没有多余的二层加密损耗，直连看 4K 视频、日常办公都很稳。

---

## 二、开始前的 30 秒准备

1. **一台海外 64 位 Linux VPS**（支持 Debian 11+、Ubuntu 20.04+、Rocky Linux / AlmaLinux 8+、Fedora 等带 `systemd` 的系统，支持 `x86_64` 和 `arm64`）。

   > [!TIP]
   > **还没准备 VPS？按需挑最划算**：
   > - **只想先搭一遍练手 / 临时验证脚本**：推荐按小时计费的 **Vultr**，用完随手删机只花几毛钱 → [Vultr 注册教程](https://www.itblogcn.com/article/registervultr.html)
   > - **打算长期稳定自建、晚高峰低延迟**：推荐 **搬瓦工 CN2 GIA** 优质直连线路 → [注册教程（附优惠券）](https://www.itblogcn.com/article/bwg-register.html) · [在售列表](https://www.itblogcn.com/bwg/products.html)
   > - **嫌自建服务器麻烦 / 怕 IP 被墙不想折腾**：可以直接用搬瓦工官方免维护线路 **JMS** → [JMS 详细介绍](https://www.itblogcn.com/article/1012.html)
2. **用 SSH 连上服务器，并切换到 `root` 用户**：
   - 如果你用的是 **AWS、Oracle（甲骨文）、GCP、阿里云/腾讯云或 Ubuntu 官方镜像**，默认登录用户名一般是 `ubuntu`、`admin` 或 `opc`，**记得先执行下面这句切成 `root`**：
     ```bash
     sudo -i
     ```
   - 看到终端提示符从 `$` 变成 `#`（比如 `root@vps:~#`），就说明切成功了。

---

## 三、一键安装（两种方式任选）

### 方式 A：中文交互向导安装（推荐新手，一路回车即可）

复制下面整行命令粘贴到终端里运行：

```bash
bash <(curl -fsSL https://raw.githubusercontent.com/xyz690/xray/main/install.sh)
```

脚本会自动搞定这些步骤：检测系统架构 → 安装基础依赖（比如 `jq`、`qrencode`）→ 开启系统时间自动同步（防止时间偏差导致连不上）→ 把最新版 `Xray-core` 装到官方标准目录 → 引导你配好第一个主力节点。

过程中跟着提示敲几次回车就行：

1. **监听端口（默认 `443`）**：
   直接回车选 `443` 最像正常 HTTPS 流量；如果 443 已经被 Nginx / Apache / Caddy 之类占用了，脚本会自动提醒并推荐一个高位空闲端口。

2. **REALITY 伪装目标域名（SNI）**：
   脚本会自动从 `www.amazon.com`、`www.samsung.com`、`www.oracle.com`、`www.cisco.com`、`www.amd.com`、`www.sony.com` 里，用 `xray tls ping` 实测挑出在这台 VPS 上延迟最低、且支持 TLS 1.3 的域名。**直接回车用它测出来的就行**。

   > [!NOTE]
   > 为什么默认不选以前大家常用的 `apple.com` 或 `microsoft.com`？因为 Xray-core v26+ 内核已经明确提示这类过度扎堆的域名容易被特征化，脚本特意避开了这些“网红域名”。

3. **是否顺便开启 TCP BBR 拥塞控制加速**：
   直接回车选 `y`。BBR 是 Linux 内核自带的官方拥塞控制算法，对晚高峰跨国传输的提速效果很明显。

### 方式 B：全自动无人值守安装（适合老手 / 批量建机）

如果你连回车都不想按，加上 `--auto` 就能全自动跑完：

```bash
bash <(curl -fsSL https://raw.githubusercontent.com/xyz690/xray/main/install.sh) --auto
```

你也可以在安装时直接指定自定义端口、SNI 或下载代理（纯 IPv6 或访问 GitHub 慢的机器特别好用）：

```bash
# 自定义端口与伪装域名
bash <(curl -fsSL https://raw.githubusercontent.com/xyz690/xray/main/install.sh) --auto --port 8443 --sni www.cisco.com

# 通过已有代理拉取安装包（纯 IPv6 或受限网络）
bash <(curl -fsSL https://raw.githubusercontent.com/xyz690/xray/main/install.sh) --proxy http://127.0.0.1:7890
```

---

## 四、拿到节点信息，导入客户端

装完之后，终端会直接打印出 3 样东西：

1. **中英文对照参数卡片**：方便你手动核对或排错（包含地址、端口、UUID、流控 `xtls-rprx-vision`、公钥 `PublicKey`、ShortId、SNI 和指纹 `chrome`）。
2. **`vless://...` 分享链接**：整行复制，粘贴到客户端就能导入。
3. **终端二维码**：手机客户端可以直接扫。

> [!TIP]
> **二维码扫不出来别硬扫！**
>
> 不同 SSH 软件的字体行距不一样，终端里的二维码偶尔会被拉扁导致手机扫不出来。**直接复制上面那串 `vless://...` 链接**发给手机，或者按 `Ctrl+V` 粘贴到 v2rayN 里，100% 稳。

以后关掉终端窗口了，想重新看节点信息，随时运行：

```bash
xr info          # 查看完整参数卡片 + 分享链接 + 二维码
xr url           # 只打印纯分享链接（方便复制）
xr export        # 一次性导出机器上全部节点的链接
```

下一步怎么把链接导入 Windows / macOS / Android / iOS 客户端，直接看这篇：

👉 **[客户端导入教程：v2rayN / v2rayNG / Shadowrocket / Karing](客户端导入教程-v2rayN-v2rayNG-Shadowrocket-Karing)**

---

## 五、日常高频操作（随时增改，不怕改坏）

- **换端口 / 换伪装域名（SNI） / 换 UUID**：
  运行 `xr edit`，跟着提示改就行。每次修改前都会跑 `xray run -test` 校验，改错自动回滚。

- **把同一个 443 端口共享给家人或自己的多台设备**：
  运行 `xr user`，可以在同一个节点下新增多个独立用户（每人独立 UUID 和专属链接），互不影响，还能配合 `xr traffic on` 分别看每个人的流量。

- **在同一台 VPS 上再加一个备用节点（比如 Hysteria2）**：
  直接运行 `xr add`，不会覆盖你现有的 REALITY 节点。

---

## 六、常见疑问 Q&A

### 1. 装完之后客户端连不上怎么办？
别着急重装，先在 VPS 终端运行体检命令：
```bash
xr doctor
```
90% 的连不上都跑不出这 3 个原因：
1. **云厂商安全组没放行端口**：脚本虽然已经自动配好了系统防火墙（UFW / Firewalld / nftables），但 **AWS、Oracle（甲骨文）、GCP、阿里云、腾讯云** 的网页控制台里还有一层「安全组 / 云防火墙」，需要手动把 TCP `443`（或你的自定义端口）放行。搬瓦工、DMIT、Vultr 这类默认全放行的 VPS 可以跳过这一步。
2. **服务器 IP 或端口被国内封锁**：运行 `xr ping` 测一下外网通不通，再点开输出的 `tcp.ping.pe` 链接对照国内外结果。如果国外全绿、国内三网全红，说明端口或 IP 受限了，可以先用 `xr edit` 换个端口复测。
3. **客户端版本太老**：更新到最新版 v2rayN / v2rayNG / Shadowrocket / Karing。

### 2. 我能不能再手动新增第二个 REALITY 节点？
可以，运行交互向导 `xr add`，选择 `1. VLESS + Vision + REALITY`，或者直接一条命令创建：
```bash
xr add vless-reality --port 2053 --sni www.oracle.com
```

### 3. 默认开启了哪些安全保护？
- **默认禁止通过代理访问私有/内网 IP**（防 SSRF 扫描风险，避免收到 VPS 商家的滥用警告）；如果你有访问内网设备的特殊需求，可以跑 `xr routing private off` 关掉。
- **默认关闭 `access.log` 访问日志**，防止小硬盘 VPS 跑几个月被日志撑爆磁盘；排查问题时可以临时运行 `xr log on` 打开，看完再 `xr log off`。

---

### 下一步推荐阅读
- 📱 [客户端导入教程：v2rayN / v2rayNG / Shadowrocket / Karing](客户端导入教程-v2rayN-v2rayNG-Shadowrocket-Karing)
- ⚡ [晚高峰丢包、速度慢？加装 Xray 原生 Hysteria2 与 UDP 端口跳跃](Xray-原生-Hysteria2-搭建与UDP端口跳跃教程)
- 🧭 [协议选型指南：REALITY / XHTTP / Hysteria2 / SS2022 怎么选](Xray协议选型指南-REALITY-XHTTP-Hysteria2-SS2022对比)
