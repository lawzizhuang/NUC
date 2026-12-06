# 设备侧 DNS 泄漏检查清单

配套模板：`ACL4SSR_pro.yaml`（Clash Party / Clash Verge / FlClash 等 mihomo 系客户端）、`ACL4SSR_n1.yaml`（OpenClash / N1）。

模板里的 `dns` 段（`respect-rules` + 境外 DoH + `nameserver-policy` + fake-ip）只解决**内核侧**的问题。下面这些都在**客户端/系统侧**，任何一项不满足，内核配置就等于没写。

---

## 0. 判据（先记住这三条）

| 信号 | 含义 |
| --- | --- |
| `198.18.x.x` / `fdfe:dcba:9876::x` | ✅ 查询已经进了内核（fake-ip v4 / v6） |
| 测试站出现大陆解析器（`223.5.5.5`、`119.29.29.29`、电信/联通/阿里/腾讯）或**你自己的公网 ISP 解析器** | ❌ 该设备还在漏 |
| 测试站出现出口节点所在地的解析器（如 Cloudflare/Google/机房的 Tencent Cloud） | ✅ 正常，不是泄漏 |

三个测试站（任选，建议都跑一次）：

- <https://ipleak.net>（看 DNS Addresses + WebRTC）
- <https://browserleaks.com/dns>
- <https://www.dnsleaktest.com>（点 Extended test）

> `dig` / `nslookup` 的读数不可靠：macOS 上它们读的是 `/etc/resolv.conf`，不一定等于系统真实解析器。以 `scutil --dns` / `Get-DnsClientServerAddress` + 测试站为准。

---

## 1. 五条硬性前提（缺一条就等于没改）

| # | 前提 | 为什么 | 怎么查 |
| --- | --- | --- | --- |
| 1 | 客户端处于 **TUN / 增强模式** | 系统代理（HTTP/SOCKS）模式下 DNS 根本不经过内核 | 客户端设置里 TUN 开关；`ifconfig` / `ip link` 能看到 utun/tun 设备 |
| 2 | 客户端的 **DNS 覆写必须关闭** | Clash Party 的 `controlDns`/`useNameserverPolicy`、Clash Verge 的「DNS 覆写」、OpenClash 的「自定义上游 DNS」都会盖掉模板的 `dns` 段 | 打开客户端运行配置，确认 `dns.respect-rules: true` 与 `nameserver: https://1.1.1.1/dns-query` 还在 |
| 3 | 内核支持 `respect-rules` / `nameserver-policy` / `fake-ip-range6` | **Clash premium / Clash for Windows / ClashX** 会静默忽略这些字段，配置看着对、实际照旧泄漏 | `mihomo -v`；必须是 mihomo 内核（建议 ≥ 1.18）。不支持就换客户端 |
| 4 | IPv6 要么被 TUN 接管，要么在设备上关掉 | 有公网 IPv6 的设备会 AAAA 直连绕过隧道（Windows 尤其严重） | `dig AAAA www.google.com` → `fdfe:dcba:9876::x` = 已接管；真实 `2xxx:` = 在漏 |
| 5 | 浏览器/系统自带加密 DNS 关闭 | Chrome/Edge「安全 DNS」、Firefox TRR、iOS iCloud 私密转发、Android 私人 DNS、Win11 DoH 都会绕过内核 | 见下方各平台 |

顶层 `ipv6:` 与 `tun:` **不要**写进这两个 YAML——客户端会追加同名字段，重复键会让内核拒绝加载
（`mapping key "ipv6" already defined`）。IPv6 接管在客户端开关里开，内核会自动补
`tun.inet6-address: fdfe:dcba:9876::1/126`。

---

## 2. macOS（mini / studio）

整段复制到终端执行：

```bash
echo "== 1) 系统 DNS（不能是路由器/运营商地址）"
networksetup -listallnetworkservices | tail -n +2 | sed 's/^\*//' | while read -r s; do
  [ -n "$s" ] && printf '%-12s %s\n' "$s" "$(networksetup -getdnsservers "$s" 2>/dev/null | tr '\n' ' ')"
done
echo "== 2) 解析器顺序（第一顺位才是真正在用的）"
scutil --dns | grep -m4 -E 'nameserver\[0\]|resolver #'

echo "== 3) 隧道 DNS 是否生效（期望 198.18.x.x）"
dig +short @$(networksetup -getdnsservers Ethernet | head -1) example.com | head -2

echo "== 4) IPv6 是否被接管（期望 fdfe:dcba:9876::x）"
dig +short @$(networksetup -getdnsservers Ethernet | head -1) AAAA www.google.com | head -2

echo "== 5) TUN 接口是否有 IPv6 地址（期望 fdfe:dcba:9876::1）"
for i in $(ifconfig -l | tr ' ' '\n' | grep '^utun'); do
  ifconfig "$i" 2>/dev/null | grep -q 'fdfe:dcba:9876' && ifconfig "$i" | grep -E 'inet |inet6 fdfe'
done

echo "== 6) Chrome/Edge 安全 DNS 状态（期望 mode: off）"
python3 - <<'PY'
import json, os
for name in ("Google/Chrome", "Microsoft Edge"):
    p = os.path.expanduser(f"~/Library/Application Support/{name}/Local State")
    try:
        d = json.load(open(p))
        print(f"{name}: {d.get('dns_over_https')}")
    except Exception as e:
        print(f"{name}: 未安装/无配置")
PY
```

判读与处理：

| 检查项 | 不合格表现 | 处理 |
| --- | --- | --- |
| 3) | 返回真实 IP（不是 `198.18.x`） | 系统 DNS 指向了路由器：`sudo networksetup -setdnsservers Ethernet 223.5.5.5 119.29.29.29` |
| 4) / 5) | AAAA 返回真实 `2xxx:`，且没有 `fdfe:dcba:9876::1` | 客户端里打开 IPv6 开关（Clash Party：受控配置 `~/Library/Application Support/mihomo-party/mihomo.yaml` 的 `ipv6: true`）。注意需要内核重启生效 |
| 6) | `mode: secure` | `chrome://settings/security` → 「使用安全 DNS」关闭（改完重启浏览器） |

---

## 3. Windows

PowerShell（管理员或普通均可）：

```powershell
Write-Host "== 1) 各网卡 DNS（不能是路由器/运营商地址）"
Get-DnsClientServerAddress -AddressFamily IPv4 |
  Where-Object { $_.ServerAddresses } |
  Format-Table InterfaceAlias, ServerAddresses -AutoSize

$ns = (Get-DnsClientServerAddress -AddressFamily IPv4 |
  Where-Object { $_.ServerAddresses } | Select-Object -First 1).ServerAddresses[0]
Write-Host "== 2) 用系统 DNS 查 A（期望 198.18.x.x），服务器: $ns"
Resolve-DnsName example.com -Type A -Server $ns -ErrorAction SilentlyContinue |
  Select-Object Name, IPAddress

Write-Host "== 3) AAAA（期望 fdfe:dcba:9876::x；返回真实 2xxx: 需排查 IPv6）"
Resolve-DnsName www.google.com -Type AAAA -ErrorAction SilentlyContinue |
  Select-Object Name, IPAddress

Write-Host "== 4) 是否还有公网 IPv6（有且内核未接管 = 泄漏）"
Get-NetIPAddress -AddressFamily IPv6 |
  Where-Object { $_.PrefixOrigin -eq 'RouterAdvertisement' } |
  Format-Table InterfaceAlias, IPAddress -AutoSize

Write-Host "== 5) Windows 11 DoH 设置（Off/空 = 合格）"
Get-ItemProperty 'HKLM:\SYSTEM\CurrentControlSet\Services\Dnscache\Parameters' -ErrorAction SilentlyContinue |
  Select-Object EnableAutoDoh, DohFlags
```

手工检查项：

1. 设置 → 网络和 Internet → 以太网/Wi-Fi → 硬件属性 → **DNS 服务器分配**：应为「自动」且由客户端 TUN 接管；若手动填了运营商/路由器地址，改成 `223.5.5.5` 或交给内核。
2. **DNS over HTTPS = 关闭**（或「自动」但未指定提供程序）。
3. 客户端里 TUN 开、IPv6 开；确认 `Resolve-DnsName ... -Type AAAA` 返回 `fdfe:dcba:9876::x`。
4. 若设备有公网 IPv6 而内核不支持接管，直接关 IPv6（网络适配器 → IPv6 取消勾选，或在路由器上停 RA）。

---

## 4. iPhone / iPad / Android

**iOS / iPadOS**

1. 设置 → Apple 账户 → iCloud → **私密代理（私密转发）= 关闭**（否则 DNS 走 Apple/Cloudflare，可能报怪异结果）。
2. 设置 → 通用 → VPN 与设备管理 → 确认代理 App 处于「按需连接」，且**没有**额外安装 DNS 配置描述文件（通用 → VPN 与设备管理 → 配置描述文件里若有 DNS 项，删掉）。
3. 代理 App 内确认是 TUN/虚拟网卡模式（Clash 类默认如此），并打开 IPv6。
4. Safari 打开 `ipleak.net`，看 DNS Addresses 是否只剩出口地区解析器。

**Android**

1. 设置 → 网络和互联网 → 私人 DNS：**关闭**（或「自动」，绝不能手动填 DoT 主机名）。
2. 代理 App（Clash Meta for Android / FlClash / Mihomo）确认 VPN 模式 + IPv6 开启。
3. 用 Chrome 打开 `ipleak.net` 复核；原版 Chrome 的「安全 DNS」在 Android 上跟随系统，不需要单独关。

---

## 5. OpenClash（路由器，如 N1）

路由器是**全屋设备的出口**，优先级最高；而且 OpenClash 会在启动时重写配置，手改错文件等于白改。

### 5.1 两个文件别搞混

| 路径 | 作用 | 能不能手改 |
| --- | --- | --- |
| `/etc/openclash/config/<名称>.yaml` | **订阅落盘**（从订阅地址下载的原样内容） | ✅ 更新订阅即改它 |
| `/etc/openclash/sub.yaml` | 启动时由上面的文件**生成**的运行配置（会注入 `listen: 0.0.0.0:7874`、端口、sniffer、`rule-set:oc-cn-domain`） | ❌ 改了会被下次启动覆盖 |

### 5.2 必查项

```sh
# 1) respect-rules 开关（关键！OpenClash 默认 0，会把 dns.respect-rules 强制写回 false）
uci get openclash.config.enable_respect_rules        # 期望 1
# 不对就执行：
# uci set openclash.config.enable_respect_rules='1' && uci commit openclash && /etc/init.d/openclash restart

# 2) 运行配置里的 DNS（启动后核对，别只看订阅）
grep -nE "respect-rules|nameserver:|1\.1\.1\.1|listen:" /etc/openclash/sub.yaml | head

# 3) IPv6 是否被内核处理（关掉更安全：LAN 无公网 v6 时无泄漏路径）
uci get openclash.config.ipv6_dns                    # 0 = 不解析 AAAA
uci get openclash.config.ipv6_enable                 # 0 = OpenClash 不接管 v6

# 4) LAN 侧 DNS 是否被强制劫持（这两个是防"设备手填 114.114.114.114"的关键）
grep -hE "^no-resolv|^server=" /tmp/etc/dnsmasq.conf.* | sort -u
#   期望：no-resolv / server=127.0.0.1#7874
iptables -t nat -S | grep "dport 53" | head -3
#   期望：PREROUTING ... REDIRECT --to-ports 53

# 5) 内核版本（必须支持 respect-rules）
/etc/openclash/core/clash_meta -v

# 6) 订阅自动更新是否开启（0 = 手动更新，需自己去点"更新"）
uci get openclash.config.config_auto_update_mode
```

### 5.3 更新订阅的正确姿势

```sh
# 备份 → 拉取订阅 → 覆盖存储配置 → 重启（生成新的 sub.yaml）
cp -a /etc/openclash/config/sub.yaml /etc/openclash/config/sub.yaml.bak_$(date +%Y%m%d-%H%M%S)
curl -s '<订阅地址>' -o /etc/openclash/config/sub.yaml
/etc/init.d/openclash restart
```

启动后必须复核 `/etc/openclash/sub.yaml` 里 `dns.respect-rules: true`、`nameserver` 是 `https://1.1.1.1/dns-query`。

### 5.4 已知告警（可忽略）

- `The global-client-fingerprint configuration is removed` —— 模板顶层遗留项，内核已忽略，不影响运行。
- `path is not subpath of home directory or SAFE_PATHS: /usr/share/openclash/ui` —— 仅 `-t` 校验时的 external-ui 路径检查。
- 启动日志里的 `Auto Set Proxy-server-nameserver` 提示 —— OpenClash 自动补节点域名解析器，正常。

---

### 5.5 旁路由模式：IPv6 DNS 会绕过 53 劫持（症状：部分域名打不开、其它站点正常）

旁路由（旁路网关）部署时，`PREROUTING --dport 53` 只能劫持**经过本机路由**的流量。如果客户端的 DNS 列表里混入了主路由 RA 下发的 IPv6 DNS，查询会二层直连主路由，完全不经过旁路由——结果拿到被污染的真实 IPv4 和真实 IPv6 地址。

同一条 `www.google.com`，两条解析路径的差别：

| 解析来源 | A 记录 | AAAA 记录 | 结果 |
| --- | --- | --- | --- |
| 主路由 / 运营商 | `31.13.92.37`（Facebook 的 IP，典型投毒） | 真实 `2001:4860:...` | TLS 打不通；IPv6 直连被墙 |
| 旁路由（正确） | `198.18.x.x`（fake-ip） | 空（`ipv6_dns=0` 时内核过滤 AAAA） | 进代理，正常 |

判据（在旁路由上执行，`<secret>` 换成 external-controller 的密钥）：

```sh
curl -s -H "Authorization: Bearer <secret>" http://127.0.0.1:9090/connections \
  | grep -o '"dnsMode":"[^"]*"' | sort | uniq -c
# 期望 fake-ip；出现大量 normal，说明该设备的 DNS 没走旁路由
```

修法：

1. **客户端侧（最直接）**：Wi-Fi → 「配置 DNS」改为手动，**只保留旁路由的 IPv4 地址**，删掉 RA 下发的 IPv6 DNS。改完 `AAAA` 会变成空，这是预期行为。
2. **全家侧**：主路由 DHCP 下发的 DNS 指向旁路由，同时关闭 IPv6 DNS 下发 / IPv6 RA（多数家用固件没有独立开关，只能关整个 IPv6）。
3. **不推荐**让旁路由接管 IPv6：需要它成为 IPv6 网关或主路由把 v6 路由指过来，改动大、回滚困难。

> 补充：旁路由的 dnsmasq 通常也会在 ULA/IPv6 上监听 53（`netstat -lnu | grep :53` 可见）。如果客户端的 IPv6 DNS 恰好指向旁路由的 ULA 地址，则不会出问题；问题只出现在 IPv6 DNS 指向**主路由**时。

## 6. 常见误判（别被这些吓到）

1. **`dig` 读到真实 IP**：macOS 的 `dig` 读 `/etc/resolv.conf`（可能残留旧 DNS 或 Tailscale 的 `100.100.100.100`），不代表系统解析器在漏。用 `scutil --dns` 或带 `@<系统DNS>` 显式查询。
2. **Tailscale MagicDNS**：`dig @100.100.100.100` 可能被转发到路由器（`AAAA` 返回 `2001::1` 这类屏蔽值）。只影响读 `resolv.conf` 的工具；浏览器走系统解析器不受影响。要彻底堵可 `sudo tailscale set --accept-dns=false`（代价：本机不再解析 `*.ts.net` 名字，其他设备解析本机不受影响）。
3. **dnsleaktest 显示多家解析器**（Cloudflare + Google + 机房自家 resolver）：`nameserver` 写了多个 DoH、以及代理节点自己也会解析域名，属正常；关键看**是否出现大陆解析器**。
4. **WebRTC 显示公网 IP**：显示的是出口 IP 就正常；本地地址被浏览器 mDNS 隐藏（`Local address hidden by browser`）也是正常。
5. **`AAAA` 返回空**：`dns.ipv6: false` 或 `ipv6_dns=0` 时内核会过滤 AAAA，这是预期的，不是故障。

---

## 7. 排障速查

| 现象 | 可能原因 | 处理 |
| --- | --- | --- |
| 测试站全是大陆解析器 | 客户端没开 TUN（走系统代理） | 开 TUN / 增强模式 |
| 测试站解析器是路由器 | 系统 DNS 指向路由器，且 TUN 没劫持 LAN 网段 | 系统 DNS 改 `223.5.5.5`，或用路由器接管（OpenClash） |
| 境外站点解析失败 / 超时 | 内核不支持 `respect-rules`，境外 DoH 变成直连 | 换 mihomo 内核 ≥1.18 |
| 只有 AAAA 走漏 | IPv6 没被接管 | 客户端开 IPv6，或设备关 IPv6 |
| 只有浏览器在漏 | 浏览器自带 DoH / iCloud 私密转发 | 关掉（见第 1 节第 5 条） |
| 改完配置没变化 | 客户端有 DNS 覆写 / 编辑的是生成文件 | 关 DNS 覆写；改订阅存储文件而不是运行生成文件 |

---

## 8. 变更记录

- 2026-12-06 `9d02bcc`：`ACL4SSR_pro.yaml` / `ACL4SSR_n1.yaml` 的 `dns` 段改造（`respect-rules: true`、境外 DoH 经代理、`nameserver-policy` 分流、`default-nameserver`、`fake-ip-range(6)`、删除冗余 `fallback`、`fake-ip-filter` 补 `geosite:private`/`*.lan`/`*.local`）。
- 2026-12-06 N1（OpenClash 0.48.002 + mihomo alpha）：`uci set openclash.config.enable_respect_rules='1'`；更新 `/etc/openclash/config/sub.yaml` 并重启，运行配置确认 `dns.respect-rules: true`。

回滚：

```sh
# 模板
git revert <commit>
# N1
uci set openclash.config.enable_respect_rules='0' && uci commit openclash && /etc/init.d/openclash restart
cp -a /etc/openclash/config/sub.yaml.bak_<时间戳> /etc/openclash/config/sub.yaml && /etc/init.d/openclash restart
```
