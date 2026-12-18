> **太长不看**：要是你的 VPS 晚高峰丢包严重、普通 TCP 节点怎么都跑不起速度，**Hysteria2** 就是最好用的“加速器”。`xr` 直接基于 **Xray-core 原生 Hysteria2 入站**实现，**不用装第二套程序**，还自带自签名证书、`pinSHA256` 指纹固定、伪装站和 **UDP 端口跳跃**（防运营商限速）。

---

## 一、什么时候应该加装 Hysteria2？

不少人手里已经搭好了 VLESS + REALITY 节点，平时很稳，但一到晚上 8 点～11 点看 4K 视频还是会转圈。这往往不是协议本身不行，而是**跨国普通线路晚高峰丢包率太高**，TCP 协议一旦遇到丢包就会主动降速。

Hysteria2 基于 **QUIC（UDP）** 协议，搭配更激进的拥塞控制机制：
- **抗丢包能力极强**：就算链路上存在 5%~15% 的丢包，照样能把带宽拉满，刷视频秒开。
- **非常适合作为「主力 REALITY + 备用 Hysteria2」黄金组合**：平时走 TCP 的 REALITY（最稳、不容易被 UDP 限速），晚高峰看高清视频或者下载大文件时再切到 Hysteria2 飙速度。

> [!TIP]
> **协议优化 vs 线路本身**：Hysteria2 虽然能大幅缓解普通线路的晚高峰丢包，但如果你想从根源上获得全天候低延迟、不丢包的体验，直接换一条三网优质直连线路（比如 **搬瓦工 CN2 GIA**，见 [注册教程（附优惠券）](https://www.itblogcn.com/article/bwg-register.html) / [在售列表](https://www.itblogcn.com/bwg/products.html)）配合默认 REALITY，才是最省心的长期解法。

> [!NOTE]
> **`xr` 的原生单进程优势**
>
> 传统脚本部署 Hysteria2 往往要额外下载一个 `hysteria` 二进制文件，再单独配一套 `systemd` 服务。`xr` 直接调用 **Xray-core 原生 `hysteria` v2 协议**，所有节点统一跑在同一个 `xray` 进程里，更省内存，也能统一纳入 `xr list`、`xr user`、`xr traffic` 和 `xr backup` 管理。

---

## 二、一键添加 Hysteria2 节点

如果你还没安装 `xr`，请先按 [首页安装命令](Home) 完成基础安装。装好 `xr` 后，只需运行：

```bash
xr add hysteria2
```
（也可以偷懒敲简写 `xr add hy2`，或在 `xr` 主菜单里选「添加节点 → 4. Hysteria2」。）

### 交互向导每一步怎么填？（新手一路回车就行）

1. **Hysteria2 UDP 监听端口**：
   默认会自动随机挑一个 `10000-40000` 之间的空闲 UDP 端口，直接回车就行。
2. **认证密码**：
   脚本会自动生成 20 位高强度随机密码，直接回车用它最省事。
3. **伪装反代站点 URL**：
   默认反代 `https://news.ycombinator.com`（万一有人用浏览器或探测工具直接访问你的 Hysteria2 端口，就会返回这个正常网站的内容打掩护），直接回车或者换成你喜欢的站点都行。
4. **证书模式（二选一）**：
   - **`1. 自动生成自签名证书 + pinSHA256`（推荐新手，完全不用域名）**：
     脚本会用 `xray tls cert` 自动签一张有效期 10 年的 ECDSA 证书，再用 `xray tls hash` 算出它的 `pinSHA256` 指纹直接写进分享链接里。伪装 SNI 默认是 `bing.com`，直接回车即可。
   - **`2. 使用已有域名证书文件`**：
     如果自己已经用 acme.sh / Certbot 签好了域名证书，选 `2` 并填入域名、`.crt/.pem` 和 `.key` 路径就行，这样客户端也就不需要 `insecure` 了。
5. **是否启用 UDP 端口跳跃（Port Hopping）**：
   - **它有什么用？** 有些地方的运营商会对长时间大流量的单个 UDP 端口做 QoS 限速（典型表现是刚连上很快，10 秒后突然掉到几百 KB）。开启端口跳跃后，客户端会在一个大范围内（默认 `20000-50000`）每隔几秒自动换一个 UDP 端口发包，服务器在内核层把这些端口的 UDP 流量无缝转给 Hysteria2，有效避开单端口限速。
   - **选 `y` 还是 `n`？**
     - 如果你用的是 **搬瓦工、DMIT、Vultr、RackNerd 等默认全放行端口的 VPS**：直接回车选 **`y`**（范围保持默认 `20000-50000`），一步到位。
     - 如果你用的是 **AWS、Oracle（甲骨文）、阿里云、腾讯云、GCP**：选 `y` 之后**必须去云厂商网页控制台的安全组里放行 `UDP 20000-50000`**；如果暂时懒得折腾安全组，也可以先选 **`n`**，以后想开随时再加。

---

## 三、命令行一条龙玩法（适合老手）

不想走交互问答的话，所有参数都支持命令行直接传入：

```bash
# 全自动创建自签名 Hysteria2（不含端口跳跃）
xr add hy2 --auto

# 自定义监听端口 + 开启 20000-50000 端口跳跃 + 自定义 SNI
xr add hy2 --port 34567 --hop 20000-50000 --sni bing.com --auto

# 使用自有域名证书
xr add hy2 --port 34567 --domain hy2.example.com --cert /path/to/fullchain.pem --key /path/to/privkey.key --hop 20000-50000 --auto
```

---

## 四、端口跳跃背后的实现（重启会不会丢？）

放心，不会丢。`xr` 做了完整、无侵入的持久化处理：

- **优先使用 `nftables`**：自动创建独立的 `table inet xray_porthop`，把 `20000-50000/udp` 重定向到你的 Hysteria2 监听端口，完全不碰你原来的防火墙规则。
- **兼容老系统 `iptables`**：系统里没有 `nft` 时，自动切到独立的 `XRAY_PORTHOP` NAT 自定义链。
- **开机自动恢复**：脚本会自动安装并启用 `xray-porthop` 系统服务，VPS 重启后端口跳跃规则会自动恢复生效。
- **删除节点自动清理**：以后要是用 `xr del <节点名>` 删掉这个 Hysteria2 节点，对应的端口跳跃规则和本机防火墙放行规则都会自动清理回收，不留垃圾。

---

## 五、客户端导入注意事项

运行 `xr info` 拿到 `hysteria2://...` 链接或二维码后，直接导入 **v2rayN / v2rayNG / Shadowrocket / Karing** 就行。

> [!IMPORTANT]
> **关于自签名证书、`pinSHA256` 与 `insecure=1`**
> - 如果选的是「自签名证书模式」，脚本生成的链接里会同时带上 `pinSHA256=...`（证书指纹锁定，防中间人攻击）和 `insecure=1`（兼容不支持指纹校验的老客户端）。
> - 主流新客户端（比如最新版 Shadowrocket、v2rayN、v2rayNG、Karing）导入时会自动识别 `mport=20000-50000` 端口跳跃参数；万一你的客户端里「端口跳跃 / Port Hopping」字段没自动填上，照着 `xr info` 卡片里的范围手动填进去就行。

---

## 六、常见疑问 Q&A

### 1. Hysteria2 节点测延迟不通或完全连不上？

按下面顺序一步步排查，1 分钟就能定位原因：

1. **先检查云厂商安全组放行的是不是 `UDP`！**<br>
   很多人习惯性只放行了 `TCP`，但 Hysteria2 走的是 **`UDP`**。如果开了端口跳跃，安全组必须同时放行 **监听端口/UDP** 以及 **跳跃端口段（如 `20000-50000/UDP`）**。

2. **确认客户端测速方式**：部分客户端的普通 TCP Ping 测不出 UDP 节点，请改用「真连接延迟测试（URL Test）」来测。

3. **本机排查**：运行 `xr doctor` 检查 `xray` 服务状态和 `xray-porthop` 规则是否生效；运行 `xr firewall status` 查看具体需要放行的完整端口清单。

### 2. 我所在地区的宽带把 UDP 全部限死/封禁了怎么办？
极少数校园网、公司内网或部分地区宽带确实会彻底封禁外部 UDP，这种环境下 Hysteria2 没法建立连接，建议改用 TCP 方案：
- 无域名直连：👉 [VLESS + Vision + REALITY 一键搭建教程](VLESS-Vision-REALITY-一键搭建教程)
- 有域名 / 走 CDN：👉 [VLESS + XHTTP + TLS 与过 Cloudflare CDN 教程](VLESS-XHTTP-TLS-搭建与过Cloudflare-CDN教程)

### 3. Hysteria2 支持多用户共享同一个端口吗？
支持！运行 `xr user` 选中你的 Hysteria2 节点，就能给更多设备或亲友新增独立的认证密码与分享链接，共享同一个 UDP 端口和端口跳跃范围。

---

### 下一步推荐阅读
- 📱 [客户端导入教程：v2rayN / v2rayNG / Shadowrocket / Karing](客户端导入教程-v2rayN-v2rayNG-Shadowrocket-Karing)
- 🧭 [协议选型指南：REALITY / XHTTP / Hysteria2 / SS2022 怎么选](Xray协议选型指南-REALITY-XHTTP-Hysteria2-SS2022对比)
- ☁️ [VLESS + XHTTP + TLS 搭建与过 Cloudflare CDN 教程](VLESS-XHTTP-TLS-搭建与过Cloudflare-CDN教程)
