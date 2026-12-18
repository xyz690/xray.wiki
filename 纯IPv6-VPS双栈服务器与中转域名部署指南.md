> **太长不看**：手头是**纯 IPv6 的便宜小鸡**（连 GitHub 都拉不动）、**双栈 VPS 想强制走 IPv6**，或者前面挂了**国内中转机 / 自己的域名解析**？`xr` 原生内置了 `--proxy` 代理安装参数和 `xr host` 对外地址切换命令，不用手工逐个改分享链接。

---

## 一、场景 1：纯 IPv6 VPS 安装时访问不了 GitHub 怎么办？

GitHub 目前还没有原生开放 IPv6 访问，纯 IPv6 VPS 直接跑 `curl https://raw.githubusercontent.com/...` 大多会卡死或报错。解决办法有两种：

### 方式 A：使用 `--proxy` 通过代理安装（最干净）
如果本机或同机房有可用的 HTTP/SOCKS 代理（比如本机跑了临时代理、WARP 代理或 NAT64 出口代理），直接在安装命令后面加上 `--proxy` 就行：

```bash
bash <(curl -x http://127.0.0.1:7890 -fsSL https://raw.githubusercontent.com/xyz690/xray/main/install.sh) --proxy http://127.0.0.1:7890
```

脚本会自动把 `--proxy` 透传给 `git clone`、`curl` 以及后续下载 `Xray-core` 和 `GeoIP/GeoSite` 的全部流程。

### 方式 B：先配好 DNS64 / NAT64 再按正常流程安装
多数纯 IPv6 VPS 商家（或第三方公益 NAT64 DNS）支持临时把 `/etc/resolv.conf` 指向 DNS64/NAT64 解析器，让纯 IPv6 机器也能访问仅支持 IPv4 的 GitHub。网络配通后，直接跑正常安装命令即可：
```bash
bash <(curl -fsSL https://raw.githubusercontent.com/xyz690/xray/main/install.sh)
```

> [!IMPORTANT]
> **纯 IPv6 节点客户端直连前提**
>
> 你的手机（现在国内 4G/5G 流量基本全支持 IPv6）或家里宽带（需要在光猫/路由器开启 IPv6）必须有公网 IPv6 地址，才能直连纯 IPv6 VPS。如果你本地只有 IPv4，可以给域名套上 Cloudflare CDN 搭建 [VLESS + XHTTP + TLS](VLESS-XHTTP-TLS-搭建与过Cloudflare-CDN教程)，用 IPv4 通过 Cloudflare 中转连进纯 IPv6 小鸡。

---

## 二、场景 2：双栈 VPS（同时有 IPv4 和 IPv6）怎么强制走 IPv6？

`xr` 生成分享链接时默认使用 **`auto` 自动探测模式**：优先探测公网 IPv4，没有 IPv4 时才会自动回退到 IPv6。

如果你遇到下面这两种情况，可能会想让客户端改走 IPv6：
- 这台 VPS 的 **IPv4 晚高峰拥堵或不幸被封**，但 IPv6 线路很流畅。
- 家里宽带直连某些机房的 IPv6 延迟比 IPv4 低很多。

只要执行一行命令，全局对外地址就会立刻切换成公网 IPv6（并自动按 URL 规范加上 `[...]` 方括号）：

```bash
xr host ipv6
```

然后重新查看或导出节点链接即可：

```bash
xr info      # 或 xr export
```

想切回 IPv4 或默认自动探测，同样只需一行：

```bash
xr host ipv4    # 强制使用 IPv4
xr host auto    # 恢复默认自动探测（优先 IPv4，无 IPv4 时回退 IPv6）
```

---

## 三、场景 3：用了 DDNS 动态域名或前端中转机，怎么让链接自动填中转地址？

如果你有这些使用场景：
- **家宽 / 动态 IP 服务器**：绑了 DDNS 域名（比如 `ddns.example.com`），不想每次 IP 变化后都手工改节点地址。
- **国内中转机 / 隧道转发**：在中转机上把 `relay.example.com`（或中转机 IP）转发到了这台海外落地机，希望生成的二维码和 `xr export` 链接里直接显示**中转入口地址**，而不是落地机真实 IP。

直接用 `xr host` 设置自定义地址就行：

```bash
xr host relay.example.com
# 或者填中转机 IP：
xr host 203.0.113.10
```

也可以不带参数输入 `xr host` 进入中文交互菜单慢慢选：

```bash
xr host          # 打开对外地址交互设置菜单
xr host status   # 查看当前模式与生效地址
```

> [!NOTE]
> **哪些节点会受 `xr host` 影响？**
> - **受影响**：所有非域名型公网节点（`vless-reality`、`vless-xhttp-reality`、`hysteria2`、`ss2022`、`vmess-tcp` 等），`xr info / url / qr / export` 都会自动使用你设定的对外地址。
> - **不受影响**：带独立域名证书的 `vless-xhttp-tls` 会始终使用它自己绑定的域名；只监听 `127.0.0.1` 的本机代理也会一直显示 `127.0.0.1`，不会误暴露。

---

## 四、IPv6 连通性怎么测？

Check-Host 和 `tcp.ping.pe` 这类在线工具对裸 IPv6 地址的支持有限，所以对纯 IPv6 节点跑 `xr ping` 时，脚本会直接提示你在本地带 IPv6 的终端上执行实测命令：

```bash
nc -6 -zv <你的IPv6地址> 443
```
或者直接把 `xr info` 生成的 `[IPv6]` 链接导入手机（开 4G/5G 流量）测真连接延迟，最快最准。

---

### 下一步推荐阅读
- ☁️ [用 IPv4 救活纯 IPv6 小鸡：VLESS + XHTTP + TLS 过 Cloudflare CDN](VLESS-XHTTP-TLS-搭建与过Cloudflare-CDN教程)
- 🔁 [中转与落地指南：Shadowsocks-2022、SOCKS5 与 Dokodemo 端口转发](中转与落地指南-Shadowsocks2022-SOCKS5与Dokodemo端口转发)
- 🩺 [Xray 搭建完连不上怎么办？排查与端口被墙检测指南](Xray搭建完连不上怎么办-排查与端口被墙检测指南)
