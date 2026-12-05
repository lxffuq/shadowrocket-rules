# Shadowrocket DNS 防泄漏与分流优化说明

日期：2026-12-05
配置：https://raw.githubusercontent.com/lxffuq/shadowrocket-rules/main/shadowrocket.conf

## 1. 完整配置文件

见同目录 `shadowrocket.conf`，可直接导入小火箭。原有分流逻辑（广告拦截、AI、流媒体、社交通讯、Apple、国内直连、国外代理、兜底）全部保留，未删除任何原有规则集。

## 2. DNS 配置前后对比

| 配置项 | 修改前 | 修改后 | 说明 |
|---|---|---|---|
| dns-server | Google DoH 经代理（单个） | Google DoH + Cloudflare DoH 并行，均经 `🚀 节点选择` 代理转发 | 境外解析双通道并行取快，单点故障不中断 |
| fallback-dns-server | 阿里 DoH | 阿里 DoH（`#no-h3`） | 明确直连加密备用；仅代理 DoH 全失败时启用，永不回退系统/运营商 DNS |
| direct-dns-server | 阿里 DoH | 阿里 DoH（`#no-h3`） | 国内直连域名本地加密解析，不经境外代理 |
| proxy-dns-server | 阿里 DoH | 阿里 DoH（`#no-h3`） | 节点域名解析；手册注明不设此项时 DNS-over-proxy 模式会回退系统 DNS 解析节点域名，必须保留 |
| dns-direct-system | false | false（不变） | 直连域名不用系统 DNS |
| dns-fallback-system | false | false（不变） | 禁止回退系统 DNS |
| dns-direct-fallback-proxy | true | true（不变） | 直连解析失败改走代理解析，仍加密 |
| always-ip-address | 未设置 | false | 不强制本地解析，代理域名交节点端解析 |
| private-ip-answer | 未设置 | true | 解析返回私有 IP 时不误判劫持，国内 CDN 正常直连 |
| hijack-dns | 13 个常见 DNS | 不变 | 硬编码明文 DNS 查询被接管改走加密解析 |
| bypass-system | false | false（不变） | 系统流量进隧道受管控（代价：推送可能略有延迟） |
| tun-included-routes | 未设置 | `0.0.0.0/0, ::/0` | 全流量进 TUN，防 Wi-Fi/IPv6 绕过 |
| tun-excluded-routes | 未设置 | 仅回环/链路本地/文档地址/组播 | 局域网进 TUN 由规则直连，路由器 DNS 也被 53 端口规则管住 |
| udp-policy-not-supported-behaviour | 未设置 | REJECT | UDP 命中不支持 UDP 的节点时拒绝，防 UDP 直连泄漏；节点支持 UDP 时不触发 |
| ipv6 | false | false（不变） | 无完整 IPv6 代理能力时不开 IPv6 直连 |

## 3. 规则前后对比

保留不变：广告拦截、AI 服务、流媒体、社交通讯、Apple 服务、常用国外服务、国内直连（China 规则集 + GEOIP,CN）、国外代理（Global 规则集）、兜底 FINAL、局域网直连、首条 `DST-PORT,53,REJECT`。

游戏分流按需求重构：

| 项目 | 修改前 | 修改后 |
|---|---|---|
| 王者荣耀国际服 | 无显式规则，靠兜底走节点选择 | 显式域名（honorofkings / levelinfinite / intlgame / hok）→ 游戏加速，默认新加坡节点 |
| 游戏加速默认 | 自动选择（最快） | 🇸🇬 狮城节点（可手动切地区） |
| 国内游戏 | 仅微信、腾讯规则集直连 | 微信、腾讯、网易、B站规则集 + mihoyo.com、yuanshen.com 直连 |
| 米哈游国服域名 mihoyo.com | 走游戏加速 | 改直连（国服）；hoyoverse.com、hoyolab.com 仍走游戏加速（国际服） |
| 国际服/国外游戏 | Steam、Epic、暴雪规则集 + 若干显式域名 | 新增 Game、Riot、EA、Ubisoft、Nintendo、PlayStation、Xbox、HoYoverse 规则集，原显式域名保留 |

规则顺序：王者荣耀国际服显式规则在国内游戏直连之前，国内游戏直连在国际游戏规则集之前，域名规则优先于 IP 规则，避免误判。

## 4. DNS 防泄漏实现说明

- 境外域名：命中代理规则后保留域名交节点端解析；本地需解析时（GEOIP 判断等）走 Google/Cloudflare DoH 经代理转发，运营商只能看到加密隧道。
- 国内直连域名：走阿里 DoH 直连加密解析，运营商看不到明文，国内 CDN 就近调度不受影响。
- 节点域名：走 proxy-dns-server（阿里 DoH 直连），避免建连前依赖代理本身形成循环，也避免回退系统 DNS。
- 硬编码 DNS：App 写死 8.8.8.8 等明文 DNS 时，hijack-dns 接管后改走上述加密解析。
- 明文 53 端口：`DST-PORT,53,REJECT` 同时覆盖 UDP 53 与 TCP 53，未被劫持接管的明文 DNS 一律拒绝，系统/App 无法绕过配置直连运营商 DNS。
- 失败回退链：代理 DoH（双通道并行）→ 阿里 DoH 加密备用 → 直连解析失败改走代理。任何一环都不回退系统/运营商明文 DNS；备用 DNS 明确写死，不存在「清空等于 system」的隐患。
- IPv6：ipv6 = false 且 IPv6 路由被 TUN 捕获，IPv6 流量不绕过代理直连。
- DoH/DoT 正常连接：53 端口规则不影响 443（DoH）与 853（DoT），配置自身的 DoH 通道不受拦截。

## 5. 游戏分流检查结果

- 王者荣耀国际服：5 个显式域名全部指向游戏加速分组，分组默认 🇸🇬 狮城节点。已核实腾讯规则集不包含 intlgame 等国际服域名，且显式规则排在国内直连之前，不会被误判直连。
- 国内游戏：王者国服、和平精英（腾讯规则集）、原神国服（mihoyo.com / yuanshen.com）、网易、B站游戏全部 DIRECT。
- UDP：配置无全量 UDP 拒绝；仅 53 端口被拒。游戏 UDP 经节点转发；`udp-policy-not-supported-behaviour = REJECT` 仅在节点不支持 UDP 转发时触发，防止 UDP 悄悄直连泄漏。若游戏语音/对战连不上，说明当前节点不支持 UDP，换支持 UDP 的节点即可。
- 游戏登录：登录相关域名已按国际服/国内服分别路由，DNS 加密解析不改变登录路径。
- 以上为配置逻辑检查；真机登录、延迟、语音需在手机上实测（见第 7 节清单）。

## 6. Shadowrocket 兼容性检查

- 全部 DNS 配置项已对照 Shadowrocket 使用手册（LOWERTOP 维护版）核对：dns-server 的 DoH 与 `#proxy=` 转发、direct-dns-server、proxy-dns-server、fallback-dns-server、dns-direct-system、dns-direct-fallback-proxy、hijack-dns、always-ip-address、private-ip-answer、tun-included-routes、udp-policy-not-supported-behaviour 均为手册记载的真实参数，未照搬其他客户端语法。
- `#proxy=🚀 节点选择` 分组写法已于 2026-12-05 17:03 在用户手机（最新版小火箭）实测生效：dnsleaktest 解析器全部为节点端新加坡，无运营商 DNS。
- 新增 10 个游戏规则集链接已逐个验证可达（HTTP 200）：Game、Riot、EA、Ubisoft、Nintendo、PlayStation、Xbox、HoYoverse、NetEase、BiliBili。
- 配置已推送并验证线上 raw 链接返回新版内容。

## 7. 可能存在的 DNS 泄漏风险与真机验收清单

残余风险（如实说明）：

- App 内置 DoH/DoT（如部分浏览器、App 自带加密 DNS）可绕过配置 DNS：按需求未拦截 853 等端口以免误伤正常连接；这类查询走加密通道到其自选解析商，不经运营商明文，但解析商能看到查询。
- 阿里 DNS 能看到国内直连域名的查询（国内域名本就由国内解析）；代理 DoH 全部失败时，境外域名会短暂由阿里 DoH 解析（加密，运营商不可见）。
- 节点运营方能看到经其转发的 DNS 查询与目标域名，这是代理模式的固有属性。
- bypass-system = false 可能让推送通知略有延迟。

真机验收清单（需在手机上逐项确认，本文不预设结果）：

- [ ] dnsleaktest.com 复测：无运营商 DNS（中国移动等），解析器为节点所在地
- [ ] 国内网站/App（微信、淘宝、抖音、B站）正常直连打开
- [ ] 国外网站（Google、YouTube、ChatGPT）正常代理打开
- [ ] 王者荣耀国际服登录进游戏，延迟正常，游戏加速分组显示新加坡节点
- [ ] 王者国服/国内游戏直连正常
- [ ] 游戏语音/组队 UDP 正常
- [ ] Wi-Fi 与 5G 下各测一次 DNS
