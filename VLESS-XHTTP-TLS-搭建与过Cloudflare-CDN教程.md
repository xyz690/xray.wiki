> **太长不看**：**XHTTP** 是 Xray 官方力推的新一代 HTTP 传输协议（全面取代旧版 WebSocket 和 gRPC）。只要你手里有自己的域名，运行 `xr add vless-xhttp-tls` 就能**自动安装 Caddy、自动申请并续期 HTTPS 证书、自动配置伪装站点**，而且原生支持套 **Cloudflare CDN**（隐藏真实 IP，甚至能把被墙 IP 的 VPS 救活）。

---

## 一、什么时候需要搭 VLESS + XHTTP + TLS？

跟免域名的 REALITY 相比，这套带域名 + Caddy 的方案主要解决 3 类实际问题：

1. **想通过 Cloudflare CDN 隐藏服务器真实 IP**，或者配合优选 IP 改善直连慢的线路。
2. **VPS 的 IP 不幸被封（国外通、国内不通）**：套上 Cloudflare CDN 后，流量经由 Cloudflare 边缘节点回源到你的 VPS，被封的机器也能马上“起死回生”。
3. **需要用标准 HTTPS / HTTP/2 流量穿过严格的企业或校园内网防火墙**。

> [!NOTE]
> **架构干净，按需安装**
>
> `xr` 平时不会往系统里塞 Web 服务器。只有当你添加 `VLESS-XHTTP-TLS` 时，脚本才会按需装上轻量级的 **Caddy**，由 Caddy 独占 80/443 端口自动搞定 HTTPS 证书和伪装站，再通过本机回环 `h2c://127.0.0.1:<随机内部端口>` 把代理路径反代给 Xray。删掉这个节点后，如果没有其他 TLS 站点，Caddy 会自动停止并释放资源。

---

## 二、开始前准备（别漏掉这 2 步）

1. **准备一个域名**（任意二级域名都行，比如 `node.example.com`）。
2. **先做好 DNS 解析，首次签发证书时建议先关掉 CDN 小云朵（灰云）**：
   - 登录你的域名托管商（比如 Cloudflare DNS 面板），加一条 **`A` 记录**（IPv4 VPS）或 **`AAAA` 记录**（纯 IPv6 VPS），把 `node.example.com` 指向你的 VPS 公网 IP。
   - **强烈建议**：在运行脚本申请证书之前，先把 Cloudflare 代理开关切到 **「仅 DNS / 灰云」**。等脚本自动签好证书、直连测试没问题，再打开橙色小云朵套 CDN，成功率接近 100%。
3. **放行 `80/tcp` 和 `443/tcp`**：
   Caddy 自动向 Let's Encrypt / ZeroSSL 申请证书要用到 80 和 443 端口。如果你的云服务器带网页安全组（AWS / Oracle / 阿里云 / 腾讯云），别忘了把 **TCP 80** 和 **TCP 443** 都放行。

---

## 三、一步步部署 VLESS + XHTTP + TLS

在服务器 `root` 终端里运行：

```bash
xr add vless-xhttp-tls
```
（也可以直接敲简写 `xr add xhttp`，或者在 `xr` 交互菜单里选「添加节点 → 3. VLESS + XHTTP + TLS」。）

### 交互过程中的关键提示

1. **输入已解析到本机的域名**：
   比如输入 `node.example.com`，脚本会顺手帮你查一下这个域名的 DNS 解析是否已经生效。

2. **遇到 443 端口冲突怎么办？（脚本会帮你自动挪走！）**：
   如果你之前装过默认的 `VLESS + Vision + REALITY`（它占着 443 端口），脚本会主动提示：
   > 检测到现有 Xray 节点已占用 443 端口，而 Caddy 自动申请 HTTPS 证书必须独占 443/tcp。是否自动将冲突节点迁移至高位空闲端口？

   直接回车选 **`y`**。脚本会自动把原来的 REALITY 节点无痛迁到一个随机高位端口、刷新防火墙并重启，把 443 端口干净地让给 Caddy。

   > [!TIP]
   > 迁移完记得同步改一下客户端里原来那个 REALITY 节点的端口号（或者跑 `xr info` 重新复制一遍链接）；如果云厂商有安全组，也顺手把那个新高位端口放行。

3. **XHTTP 路径（Path）**：
   脚本默认会生成一个 10 位随机路径（比如 `/a8k3m9p2q1`），直接回车就行，别用 `/ray`、`/v2ray` 这种一眼就能看出来的路径。

4. **伪装反代目标网站（Masquerade）**：
   - **直接回车留空**：别人用浏览器打开 `https://node.example.com` 时，会看到一个干净的内置静态页（`Service Online`）。
   - **填一个真实网址**（比如 `https://www.bing.com` 或某个静态演示站）：别人访问你域名根路径时，Caddy 会反向代理这个站点，伪装度更高。

等几秒钟，脚本装好并配置完 Caddy、跑完 `caddy validate` 语法校验并签下证书后，就会直接吐出 `vless://...` 链接和二维码。

> 老手也可以用命令行一条搞定（需确保 443 空闲）：
> ```bash
> xr add xhttp --domain node.example.com --path /mysecretpath --auto
> ```

---

## 四、如何套 Cloudflare CDN（隐藏 IP / 救活被墙 VPS）

上面第 3 步跑完后，先用浏览器打开 `https://node.example.com` 确认小绿锁（HTTPS 证书）已经生效，客户端直连也能正常上网。接着按下面 3 步打开 Cloudflare CDN：

### 第 1 步：打开 Cloudflare 代理（橙云）
进入 Cloudflare 后台 → **DNS → 记录**，找到 `node.example.com`，把代理状态从 **仅 DNS（灰云）** 改成 **已代理（橙云 / Proxied）** 并保存。

### 第 2 步：检查 SSL/TLS 加密模式（最容易踩的坑！）
进入 Cloudflare 后台 → **SSL/TLS → 概述**：
- 把加密模式设为 **「完全（严格）/ Full (strict)」**（因为 Caddy 已经给源站签好了受信任的正规证书）。
- **千万别选「灵活 / Flexible」**，不然会出现无限重定向或者 521/525 报错。

### 第 3 步：确认网络选项开启
进入 Cloudflare 后台 → **网络（Network）**：
- 确认 **HTTP/2** 和 **HTTP/2 到源服务器（HTTP/2 to Origin）** 都是开启状态（Caddy 和 XHTTP 依赖 HTTP/2 回源才能跑出最佳性能）。

全部保存后等 1~2 分钟让 DNS 缓存刷新，直接用刚才导入客户端的同一个节点连接就行。这时你查到的连接 IP 已经变成 Cloudflare 的边缘节点 IP，服务器真实 IP 已经藏住了。

> [!TIP]
> **进阶玩法：配合 Cloudflare 优选 IP**
>
> 套上 CDN 后如果想进一步提速，在客户端里把节点的 **「地址 (Address)」** 改成优选域名或优选 IP，**保持「伪装域名 (Host)」和「SNI」依然填你自己的 `node.example.com` 不变**，就能既走优选高速线路，又正确回源到你的 VPS。

---

## 五、常见疑问 Q&A

### 1. Caddy 一直签发不了证书怎么办？
先跑 `xr doctor` 和 `journalctl -u caddy -n 30 --no-pager` 看报错原因，一般就这 3 种情况：
1. **80 或 443 端口没在云厂商安全组里放行**（最常见）。
2. **域名刚解析完还没在全球生效**，或者 VPS IP 填错了。
3. **证书还没签下来就提前开了 Cloudflare 橙云**，而且 Cloudflare SSL 模式设成了 Flexible 导致校验失败。先切回灰云，执行 `systemctl restart caddy`，等 10 秒证书签好后再开橙云。

### 2. 套了 Cloudflare 之后客户端连不上，或者一会儿就断流？
1. 检查客户端版本是否支持 **XHTTP**（旧版客户端只认 `splithttp` 或者压根不认 `xhttp`，一定要升级到最新版 v2rayN / v2rayNG / Shadowrocket / Karing）。
2. 检查节点配置里的 `Mode`：脚本默认写的是 `auto`，绝大多数场景都能自动协商走通 CDN；如果个别网络环境下遇到 CDN 缓冲异常，可以在客户端里把 XHTTP 的 `mode` 手动改成 **`packet-up`** 试一下。

### 3. 以后证书过期了需要我手动续期吗？
不需要。Caddy 内置全自动 ACME 续期机制，证书到期前会自动续签并无缝加载，长期挂机完全不用管。

---

### 下一步推荐阅读
- 📱 [客户端导入教程：v2rayN / v2rayNG / Shadowrocket / Karing](客户端导入教程-v2rayN-v2rayNG-Shadowrocket-Karing)
- 🧭 [协议选型指南：REALITY / XHTTP / Hysteria2 / SS2022 怎么选](Xray协议选型指南-REALITY-XHTTP-Hysteria2-SS2022对比)
- ✨ [免域名更简单？看看 VLESS + Vision + REALITY 一键搭建教程](VLESS-Vision-REALITY-一键搭建教程)
