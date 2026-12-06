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

---

# 二次审查（2026-12-05 晚，基于 20261205e 版）

## 1. 本轮修改前后对比

| 项目 | 修改前（20261205e） | 修改后 |
|---|---|---|
| 国服游戏 .cn 域名 | Game/Blizzard/Riot/Nintendo/Xbox/EA/Steam 规则集中的 23 个 .cn 域名未被任何直连规则覆盖，会误走游戏加速 | 国内游戏直连段新增 22 条显式 DIRECT（wmsj.cn 一条覆盖 CS2/Dota2 国服），排在全部游戏规则集之前 |
| fallback-dns-server | 阿里 DoH 单个 | 阿里 DoH + 腾讯 DoH（doh.pub）双备用，均为加密直连 |
| IPv6 / private-ip-answer | 已设置 | 值不变，补充注释说明取舍（见下） |
| 其余 | — | 不变：AI、流媒体、Apple、广告拦截、国内直连、国际代理、兜底全部保留 |

## 2. 游戏规则优先级审查结论

审查方法：拉取 Game.list（612 条）与 Steam/Epic/Blizzard/Riot/EA/Ubisoft/Nintendo/PlayStation/Xbox/HoYoverse 规则集原文，与腾讯/网易/B站/China 规则集做域名覆盖交叉比对。

- 发现问题：23 个 .cn 国服域名（战网国服 battlenet.com.cn 等、英雄联盟国服 leagueoflegends.cn、CS2/Dota2 国服 *.wmsj.cn、国行 Switch nintendoswitch.cn 等、Xbox 国行 xboxlive.cn）只出现在游戏规则集里，直连规则集与 China 规则集均未覆盖，原顺序下会被 Game.list 抢先匹配走代理。已用显式 DIRECT 规则修复，位置在国内游戏直连段、全部游戏规则集之前。
- 交叉比对同时确认：Game.list 中被 China 规则集覆盖的域名，全部已被腾讯/网易/B站直连规则集先行覆盖，无其他误判。
- Game.list 的 58 条 IP-CIDR 已逐条核查归属（抽查可疑段）：均为韩国/台湾/新加坡/美国游戏服务器 IP，无中国大陆 IP；且全部带 no-resolve，只匹配 IP 直连的游戏连接，不影响域名分流。
- Game.list 的 DOMAIN-KEYWORD 仅 epicgames、steambroadcast、steamstore、steamuserimages 四条，均为境外平台，无过宽关键词。
- 第 120～122 行 nintendo.com、hoyoverse.com、hoyolab.com 为全球服域名，走游戏加速正确；与新增的 .cn 直连域名后缀不同，无冲突。
- 王者荣耀国际服：显式域名排在国内直连之前，游戏加速默认新加坡节点；国内王者走腾讯规则集 DIRECT。UDP 无全量拒绝，仅 53 端口被拒，游戏 UDP 正常转发。

## 3. DNS 备用与循环检查

- 备用启用条件（手册）：dns-server 查询失败或超过 2 秒自动回退 fallback-dns-server。主 DNS 为 Google + Cloudflare 双 DoH 并行经代理，双通道同时失败才落到备用。
- 备用为阿里 + 腾讯双 DoH 加密直连，明确写死；手册注明备用留空等于 system，本配置不留空，dns-fallback-system = false 双保险。任何情况下不回退运营商明文 DNS。
- 无循环：节点域名由 proxy-dns-server（阿里 DoH 直连）解析，不依赖代理；代理 DoH 连接经节点转发，节点端解析 DoH 域名；直连与备用 DoH 的连接目标（223.5.5.5 / 1.12.12.12）命中 GEOIP,CN 直连。链路无环。
- 出口不单一：境外解析经代理节点出口，国内解析经本地加密直连，节点引导经本地加密直连，三条路径独立。

## 4. IPv6 安全说明

`ipv6 = false` 与 `tun-included-routes = 0.0.0.0/0, ::/0` 不冲突、互补：

- ipv6 = false：Shadowrocket 不产生 AAAA 驱动的 IPv6 连接，App 默认走 IPv4。
- ::/0 捕获：残余 IPv6 流量（字面 IPv6、系统合成等）被 TUN 捕获后无路可走，不会绕过 VPN 从蜂窝/Wi-Fi 直连出去。
- iPhone 兼容性：iOS 在 IPv6 不可用时自动回退 IPv4（Happy Eyeballs），国内 App 与游戏不受影响；这是社区严格防泄漏配置的标准组合。

## 5. private-ip-answer 评估

保留 `private-ip-answer = true`，不关闭。原因：

- 手册定义：关闭时，域名解析返回私有 IP 会被判定为劫持并强制走代理。
- 影响面：局域网 DDNS（NAS、路由器域名解析到 192.168.x.x）、部分国内服务与 CDN 返回私有 IP 时会被误判强制代理，导致局域网访问异常、国内服务绕远路。
- 风险面：开启时，恶意解析返回私有 IP 不会被拦截。但本配置 DNS 全程走 Google/Cloudflare/阿里加密 DoH，解析结果被污染或劫持的概率极低，该防护的实际收益小于误伤成本。故保留开启。

## 6. 兼容性检查（逐项核对 Shadowrocket 手册）

| 参数 | Shadowrocket 支持 | 依据 |
|---|---|---|
| dns-server（含 #proxy= 转发） | 是 | 使用手册「DNS 覆写 / DNS-over-PROXY」 |
| fallback-dns-server | 是 | 使用手册「备用 DNS」 |
| proxy-dns-server | 是 | 使用手册隐藏参数：解析节点域名，不设时 DNS-over-proxy 回退系统 DNS |
| dns-direct-system | 是 | 使用手册隐藏参数 |
| dns-fallback-system | 是 | 社区维护配置普遍使用；即使个别版本忽略，显式非 system 的备用 DNS 已保证不回退系统 |
| dns-direct-fallback-proxy | 是 | 使用手册隐藏参数 |
| hijack-dns | 是 | 使用手册「DNS 劫持」 |
| udp-policy-not-supported-behaviour | 是 | 配置文档：UDP 命中不支持 UDP 的策略时的回退行为 |
| tun-included-routes / tun-excluded-routes | 是 | 使用手册「TUN 包含/旁路路由」 |
| policy-regex-filter | 是 | Shadowrocket 策略组参数（url-test 分组按节点名过滤） |

未使用任何 Clash/Mihomo 专属参数（如 fake-ip、nameserver-policy、sniffer 等均不存在）。`#proxy=🚀 节点选择` 分组写法已在用户最新版小火箭实测生效（2026-12-05 17:03，解析器全节点端）。

可能存在的兼容性问题（如实说明）：

- bypass-system = false 可能让推送通知略有延迟（手册注明）。
- udp-policy-not-supported-behaviour = REJECT：节点不支持 UDP 转发时，游戏 UDP 会被拒绝而非直连；表现为游戏语音/对战连不上，换支持 UDP 的节点即可。
- App 内置 DoH/DoT 可绕过配置 DNS（未拦截 853 以免误伤正常连接）；其查询走加密通道到自选解析商，不经运营商明文。
- 规则集内容由 blackmatrix7 上游维护并每日更新；若上游新增国服域名未被直连规则覆盖，可能短暂误走代理，可反馈后补显式规则。

## 7. 真机验收清单（需手机实测，本文不预设结果）

- [ ] dnsleaktest 复测：无运营商 DNS
- [ ] 王者荣耀国际服：新加坡节点登录、对战延迟与语音正常
- [ ] 王者国服 / 英雄联盟国服 / 战网国服直连正常
- [ ] 国内 App（微信、淘宝、抖音、B站）直连正常
- [ ] 国外网站代理正常
- [ ] Wi-Fi 下局域网设备（路由器/NAS）访问正常

---

# 最终修正（2026-12-05 晚，基于 20261205f 版）

## 逐项修改与原因

1. **新增独立 DNS 代理策略组 `🛡️ DNS代理`**：只含自动选择与狮城/香港/日本/美国节点组，不含 DIRECT。原因：原 dns-server 借用 `🚀 节点选择` 组，该组含 DIRECT 选项，用户若在总开关切到直连，境外 DNS 会随之直连；独立组从结构上杜绝此路径。
2. **Google 与 Cloudflare DoH 改用 DNS代理组**：`#proxy=` 指向新组，境外解析出口与日常流量出口解耦，互不影响。
3. **备用 DNS 出口明确**：阿里 + 腾讯 DoH，出口为本地加密直连（不经代理、不经系统）；仅当双代理 DoH 全部失败/超时时启用，`dns-fallback-system = false` 且备用写死不留空（手册：留空等于 system），不存在意外系统回退。
4. **bypass-system 有效性核对**：使用手册通用参数明确记载「旁路系统（bypass-system）」，为当前版本支持的有效参数（有 UI 开关），保持 false。
5. **组名 URL 编码核对**：手册要求 `#proxy=` 的名称需 URL 编码。`🛡️ DNS代理` 编码为 `%F0%9F%9B%A1%EF%B8%8F%20DNS%E4%BB%A3%E7%90%86`，配置中已按此填写（静态检查：编码由标准 percent-encoding 生成并逐字核对）。
6. **国内 DNS 加密直连保留**：direct-dns-server 与 proxy-dns-server 仍为阿里 DoH 直连。
7. **53 端口保护与 DNS 劫持保留**：`DST-PORT,53,REJECT`（UDP+TCP）与 hijack-dns 名单不变。
8. **国内游戏 DIRECT 保留**：含二次审查补的 22 条国服 .cn 直连规则。
9. **王者荣耀国际服新加坡优先保留**：显式域名 → 游戏加速，默认狮城节点。
10. **UDP 不支持时 REJECT 保留**：避免 UDP 意外直连；节点支持 UDP 时不触发。
11. **IPv6 绕过 TUN 检查**：静态分析三条路径——AAAA 驱动（ipv6=false 不产生）、字面/合成 IPv6（::/0 路由捕获后无出口）、链路本地 fe80::/10（不可路由到互联网）。tun-excluded-routes 仅含回环/链路本地/文档/组播，无单播 IPv6 排除。结论：静态层面无绕过路径；真机以 test-ipv6.com 复核（见下）。
12. **规则抢占全量检查**（静态，规则集原文交叉比对）：
    - China ∩ Global = 0，无冲突；
    - Game 域名误走代理 = 0（国服 .cn 已全部被直连块覆盖）；
    - Microsoft ∩ Xbox（Bethesda/Forza/Game Pass 等）：Xbox 规则在前 → 游戏加速，符合预期；
    - Google ∩ YouTube（youtubei.googleapis.com 等）：YouTube 规则在前 → 流媒体，符合预期；
    - Advertising ∩ Game = 0；广告规则在最前，命中即拒绝，符合预期；
    - DST-PORT,53 在局域网直连之前，路由器 DNS 被拒，符合预期；hijack-dns 在 DNS 模块层先于规则接管已知解析器，无冲突。

## 静态检查与真机测试的区分

已完成的静态检查（本文档作者执行，可复现）：

- 全部参数对照 Shadowrocket 使用手册核对为原生语法；
- 规则集原文拉取与域名覆盖交叉比对（抢占检查）；
- 组名 URL 编码生成与逐字核对；
- 推送后验证线上 raw 链接返回新版配置。

未执行、不得声称已验证的真机测试（需用户在 iPhone 上确认）：

- dnsleaktest 复测：预期解析器为 DNS代理组所选节点所在地，无运营商 DNS；若只显示阿里，说明编码形式在该版本未匹配到组、已落备用（仍加密），请反馈后改回未编码形式；
- test-ipv6.com：预期无 IPv6 地址；
- 王者荣耀国际服登录/延迟/语音、王者国服与战网国服直连、国内 App 直连、国外网站代理、Wi-Fi 局域网访问。

---

# 最终审查（2026-12-05 晚，基于 20261205g 版）

## 逐项核对与修正

1. **bypass-system 有效性**：使用手册通用参数明确记载「旁路系统（bypass-system）」，当前版本模板仍在用，未弃用。本配置的全局流量接管靠 `tun-included-routes = 0.0.0.0/0, ::/0`，不依赖 bypass-system；该项仅决定系统进程流量是否旁路 TUN 处理，保持 false 使系统流量同样受规则与 DNS 管控。
2. **备用 DNS 改代理优先（隐私/可用性取舍）**：备用链改为 Quad9 DoH 经 DNS代理组 → 阿里 DoH → 腾讯 DoH。
   - 隐私：主 DNS 失败时境外查询先落 Quad9（经代理），不先落国内解析商；仅当代理路径整体不可用时才落阿里/腾讯（仍为加密 DoH，运营商不可见明文）。
   - 可用性：代理整体故障时阿里/腾讯兜底保证解析不中断；代价是故障期间境外查询对国内解析商可见（加密通道，运营商不可见）。
   - 结论：采用「代理备用优先 + 国内加密兜底」，兼顾两者；任何情况下不回退系统/运营商明文 DNS。
3. **DoH/DoT/DoQ 绕过检查与封堵**：
   - DoT（TCP 853）与 DoQ（UDP 853）：新增 `DST-PORT,853,REJECT`，App 硬编码 DoT/DoQ 被拒后回落系统 DNS，由本配置加密解析接管。本配置自身只用 DoH（443），不受影响。
   - HTTPDNS：新增 BlockHttpDNS 规则集（63 条，已核查不含本配置的 Google/Cloudflare/Quad9/阿里/腾讯 DoH 端点），拒绝已知 HTTPDNS 端点，国内 App 改走系统 DNS。
   - 未知 DoH（443 端口、未收录域名）：端口层面无法与正常 HTTPS 区分，不做全量 443/UDP 封堵以免破坏 QUIC 与正常业务；此为残余风险（见下），不声称可完全杜绝。
4. **IPv6 与 TUN 兼容性**：`ipv6 = false` + `prefer-ipv6 = false`（新增显式项）+ `tun-included-routes` 含 `::/0`。静态分析：AAAA 驱动连接不产生；字面/合成 IPv6 被 TUN 捕获后无出口；tun-excluded-routes 无单播 IPv6 排除（仅 ff02::fb 组播）。iOS 自动回退 IPv4，兼容。真机以 test-ipv6.com 复核（待验证）。
5. **DNS 策略组 DIRECT 检查**：`🛡️ DNS代理` 组仅含自动选择与四地区节点组，无 DIRECT；dns-server 与 fallback 的 `#proxy=` 均只指向该组。`🚀 节点选择` 含 DIRECT 但已不被 DNS 引用。直连类 DNS（direct/proxy-dns-server）为阿里 DoH 直连，属国内/引导解析设计，非策略组问题。
6. **DNS 节点失效回退检查**：DNS代理组下为 url-test 地区组，本轮将测速间隔 600s 改为 300s 缩短失效切换窗口。失效链：组内自动切节点 → 主 DNS 双通道并行 → 备用 Quad9（经组）→ 阿里 → 腾讯。不会错误回退到系统/运营商 DNS；最坏情况为代理整体故障期间境外查询落国内加密解析（已在第 2 项明示取舍）。
7. **游戏不受影响**：本轮未改游戏规则；853 拒绝与 HTTPDNS 拒绝不涉及游戏域名（已核查 BlockHttpDNS 无王者/腾讯游戏域名，微信 HTTPDNS 被拒后回落系统 DNS，不影响登录）；UDP 不支持时 REJECT 保留。

## 静态检查与真机测试区分

静态检查（已执行）：手册参数核对、BlockHttpDNS 原文核查（端点与游戏域名）、规则交叉比对、推送后仓库文件核验。

待真机验证（未执行，不声称已验证，不声称绝对零泄漏）：

- [ ] dnsleaktest：预期解析器为节点所在地，无运营商 DNS
- [ ] test-ipv6.com：预期无 IPv6 地址
- [ ] 微信/网易云等 App 在 HTTPDNS 被拒后正常打开（回落系统 DNS）
- [ ] 王者荣耀国际服登录、延迟、语音；王者国服直连
- [ ] 设置 → 代理 → 代理类型建议核对为 None（纯 TUN 接管更彻底），全局路由为「配置」
- [ ] 节点失效演练：手动停用当前节点后 DNS 仍可解析（备用链生效）

---

# 最终版（2026-12-05 晚，基于 20261205g 结构）

按用户最终要求整理：恢复 20261205g 的独立 DNS 代理组与完整防泄漏结构，规则集采用 blackmatrix7 在线规则集。

本轮调整：

- 国内 DNS 统一为阿里 + 腾讯（DNSPod）DoH 直连并行：direct-dns-server、proxy-dns-server、fallback-dns-server 均为阿里 + 腾讯双通道（恢复 g 版备用结构）。
- 王者荣耀国际服 5 个显式域名由游戏加速组改为单独绑定 🇸🇬 狮城节点组，且排在腾讯直连规则之前（已核实 Tencent.list 不含国际服域名，双重防抢占）。
- 保留：独立 DNS代理组（不含 DIRECT）、Google/Cloudflare DoH 经组转发（组名 URL 编码）、禁止系统回退、53/853 端口保护、DNS 劫持、HTTPDNS 封堵、IPv6 关闭 + TUN 全捕获、国内游戏直连、UDP 不支持时 REJECT、全部原有分流规则。

静态检查（已执行）：参数手册核对、规则集交叉比对、仓库文件核验。真机测试待用户确认（dnsleaktest、test-ipv6、王者国际服/国服、国内 App），不声称绝对零泄漏。

---

# 20261205i 最终优化（小范围修改，未重写配置）

## 修改前后对比

| 项 | 修改前（20261205i） | 修改后 | 原因 |
|---|---|---|---|
| fallback-dns-server | 阿里 + 腾讯 DoH 直连 | Quad9 + Google DoH，均经 DNS代理组 | 境外备用解析不落国内解析商；代理整体故障时境外解析随代理一同不可用，国内域名仍由 direct-dns-server 解析 |
| 🎮 游戏加速组 | 含 DIRECT | 删除 DIRECT | 国际游戏不会意外直连 |
| 头部/IPv6 注释 | 旧表述 | 更新为阿里+腾讯、节点地址说明 | 注释与实际配置一致 |

未改动：Google/Cloudflare 主 DNS、独立 DNS代理组、阿里+腾讯直连解析（direct/proxy-dns-server）、禁止系统回退、53 保护与劫持、IPv6 双项、游戏规则顺序、UDP REJECT、全部保留项（AI/Apple/流媒体/广告/社交/国内外分流/自动测速组）。

## 逐项核对结论

- **并发查询出口**：dns-server 双通道（Google+Cloudflare）均经同一 DNS代理组，先返回者胜出但出口同为代理节点；备用链同组；国内解析独立直连通道。境外与国内解析不并发竞速，无非预期出口。
- **劫持与 53 规则**：hijack-dns 在 DNS 模块层先行改写已知硬编码解析器查询；DST-PORT,53,REJECT 拦截其余明文 DNS。两者分工不同、无冲突。
- **Tencent.list 抢占**：本轮重新拉取核查（25 条），不含 honorofkings/levelinfinite/intlgame/hok.com 等国际服域名；且国际服显式规则排在腾讯直连之前，双重防抢占。
- **IPv6 兼容**：ipv6=false + prefer-ipv6=false + ::/0 捕获，静态分析兼容；iPhone 正常网络不受影响（回退 IPv4）。关闭 IPv6 只管手机侧流量与 DNS 应答，不保证节点服务器连接不用 IPv6 地址（那是 Shadowrocket 内部连接，不影响隧道流量）。
- **bypass-system**：使用手册通用参数明确记载，当前版本有效；全局接管靠 tun-included-routes，不依赖本项。
- **private-ip-answer=true**：保留。本配置 DNS 全程加密可信，劫持风险低；关闭会误伤局域网 DDNS 与返回私有 IP 的国内服务。
- **DoT/DoQ 拒绝兼容性**：DST-PORT,853 为 Shadowrocket 原生语法（TCP+UDP）。被拒绝后 App 是否自动回退系统 DNS 取决于各 App 实现，不假设一定回退——列入真机验证；若某 App 异常，单独放行该 App 的 853 或移除该行即可。
- **BlockHttpDNS**：被拒的 HTTPDNS 是否回落系统 DNS 同样取决于 App 实现（主流 SDK 以系统 DNS 为兜底，但不假设全部如此）；列入真机验证（微信、网易云、B站、美团等首次打开速度与可用性）。

## 静态检查与真机测试区分

静态检查（已执行）：手册参数核对、Tencent.list 重新拉取核查、规则顺序与交叉比对、仓库文件核验。

待真机验证（未执行，不伪造结果）：dnsleaktest 解析器分布、test-ipv6.com、王者国际服登录/延迟/语音、王者国服与国内游戏直连、微信等 App 在 HTTPDNS/853 被拒后的可用性、节点失效时备用 DNS 切换。

---

# 20261205j 最终修正

## 修改前后差异

| 项 | 修改前 | 修改后 | 原因 |
|---|---|---|---|
| 🎮 游戏加速组 | 含 🚀 节点选择（该组含 DIRECT） | 仅狮城/自动/香港/日本/美国五个节点组 | 杜绝经嵌套组手动或误选 DIRECT 使国际游戏直连 |
| 853/HTTPDNS 注释 | 「被拒后回落系统 DNS」 | 「回退行为取决于 App 实现，需真机验证」 | 删除必然回退的错误表述 |

其余全部保留：主/备境外 DNS 经 DNS代理组、阿里+DNSPod 国内直连、禁止系统回退、53 保护、劫持、853 保护、HTTPDNS 规则、IPv6 双项、游戏规则与顺序、UDP REJECT、AI/Apple/广告/流媒体/国内外分流。

## DNS 出口说明

- 境外域名：Google + Cloudflare DoH 并行（先返回者胜出；两家解析商都会看到查询），经 🛡️ DNS代理组由节点端出口；备用 Quad9 + Google 同组。
- 国内直连域名：阿里 + DNSPod DoH 直连并行，本地出口。
- 节点域名：proxy-dns-server（阿里+DNSPod 直连）解析，不依赖代理 DNS 链，代理失效时节点域名仍可解析。
- 无循环：代理 DNS → 节点连接 → 节点域名经直连 DoH 解析 → DoH 端点由 [Host] 固定 IP 引导，链路不回环。
- 境外 DNS 永不回退国内明文：备用链同为境外 DoH 经代理；系统回退已禁用。

## 游戏分流说明

王者国际服 5 域名单独绑 🇸🇬 狮城节点；王者国服/腾讯/网易/B站/原神国服及国服 .cn 游戏域名 DIRECT；国际游戏走游戏加速（现仅节点组，无 DIRECT 路径）；Tencent.list 本轮重新核查仍不含国际服域名且顺序在后，不抢占；UDP 正常转发，不支持 UDP 时 REJECT。

## IPv6 风险说明

ipv6=false + prefer-ipv6=false + tun ::/0 捕获：手机侧不产生 AAAA 驱动连接，残余 IPv6 被 TUN 捕获无出口。节点域名是否有 AAAA 取决于用户订阅的节点主机名，本侧无法枚举；即使有，节点连接地址族由 Shadowrocket 内部决定（ipv6=false 时优先 IPv4），不影响隧道内流量走向，也不构成手机流量泄漏。关闭 IPv6 不保证节点服务器连接不用 IPv6 地址。

## 兼容性检查结果

- bypass-system：手册通用参数明确记载，当前版本有效，未弃用；全局接管靠 tun-included-routes。
- 全部参数为 Shadowrocket 原生语法（逐项对照手册），无 Clash/Mihomo 专属参数。
- 代理组名 URL 编码：程序化复核「🛡️ DNS代理」→ %F0%9F%9B%A1%EF%B8%8F%20DNS%E4%BB%A3%E7%90%86，与配置一致。
- DNS 无循环（见上）；规则优先级经交叉比对无抢占冲突。
- private-ip-answer=true 评估：局域网兼容性好（DDNS/局域网域名正常）；DNS Rebinding 风险为理论残余——需攻击者域名经可信加密解析商返回私有 IP 才可能触及局域网服务，Google/Cloudflare/阿里/腾讯均为可信解析商且部分做私有 IP 过滤，风险低；若用户不使用局域网 DDNS，可改 false 进一步收紧（代价是返回私有 IP 的域名被强制代理）。

## 静态检查与真机实测区分

静态检查（已执行）：手册核对、编码程序化复核、Tencent.list 重新核查、规则比对、仓库文件核验。真机待验证：dnsleaktest、test-ipv6、王者国际服/国服、各 App 在 853/HTTPDNS 被拒后的实际行为、节点失效切换。不伪造测试结果。

---

# 20261205k 完整优化版（任务书交付）

## B. 修改记录

| 原问题 | 修改 | 原因 | 影响 |
|---|---|---|---|
| 游戏加速组嵌套含 DIRECT 的节点选择组 | 已在 k 版删除（本轮复核确认） | 杜绝国际游戏间接直连 | 游戏加速仅五个节点组 |
| AI服务、流媒体组嵌套 🚀 节点选择 | 改为仅地区节点组 + 自动选择 | 强制代理组不得间接直连 | 两组无 DIRECT 路径 |
| 节点名匹配覆盖不足 | JP 加东京/大阪/名古屋/HND，US 加 USA/ORD/DFW/IAD/MIA/ATL，HK 加 Hong Kong | 兼容常见订阅命名，减少空组与误归 | 分组命中率提高（AUS 含 US 的极端命名仍可能误归美国组，属已知边界） |
| dns-direct-fallback-proxy 注释不完整 | 注明开启后直连失败域名转交代理 DNS、国内查询并非永远只经国内解析商 | 表述准确 | 无行为变化 |
| 853/HTTPDNS「必然回退」注释 | k 版已修正为取决于 App 实现 | REJECT 不保证回退 | 无行为变化 |

## 兼容性检查结果（静态，程序化执行）

- [General]/[Proxy Group]/[Rule]/[Host] 四段齐全（17 项设置 / 13 组 / 85 条规则 / 3 条 Host）。
- 13 个策略组无重名；规则引用的策略全部有定义；无重复 DOMAIN-SUFFIX；无循环引用。
- 38 个规则集 URL 全部实测 200（含 BlockHttpDNS，未失效）。
- 间接 DIRECT 审计：仅 🚀 节点选择、🍎 Apple服务、🛑 广告拦截、🐟 漏网之鱼 存在 DIRECT 路径（均为任务书允许的手动选择组）；🛡️ DNS代理、🎮 游戏加速、🤖 AI服务、📺 流媒体及各地区/自动组均无 DIRECT 路径。
- 无 Clash/Mihomo 专属语法；UDP/DNS/TUN 关键设置齐全；组名 URL 编码复核一致。
- 规则顺序符合任务书 16 级优先级。
- 无法静态确认：新加坡等地区组是否非空取决于用户订阅节点命名，本侧无法枚举——请在小火箭内确认 🇸🇬 狮城节点组有节点；若为空，王者国际服将无可用节点，需补充新加坡节点或调整匹配词。

## C. 风险说明

静态可确认：语法、引用完整性、URL 存活、DIRECT 路径、规则顺序、DNS 出口设计、劫持与 53 分工、IPv6 路由静态分析。
必须真机验证：各 App 在 853/HTTPDNS 被拒后的实际行为、游戏 UDP 实际延迟与稳定性（TCP 测速不等于 UDP 延迟）、节点失效切换、IPv6 实际出口、地区组非空。

## E. 最终版本说明

- 全部修改已完成；原有规则集全部保留（38 个在线规则集 + 显式规则）。
- 游戏加速组间接 DIRECT 已删除；DNS代理组完全无 DIRECT 路径（程序化审计）。
- UDP 游戏能力保留（节点支持 UDP 时正常转发，不支持时 REJECT，不全局封 UDP）。
- 尚未验证的兼容性风险：地区组非空（订阅依赖）、App 回退行为、真机 DNS/IPv6/UDP 实测。

---

# 20261205l 深度审计报告

## A. General 逐项审计（作用 / 是否正确 / 冲突 / 建议 / 副作用 / iPhone 验证）

| 字段 | 作用 | 结论 | 冲突 | 建议 | 副作用 | iPhone 验证 |
|---|---|---|---|---|---|---|
| bypass-system | 系统进程流量是否旁路 TUN | 原 false 有推送延迟风险（手册明示），本轮改 true | 无 | 改 true | 系统守护进程 DNS 走系统解析（仅 Apple 基础设施域名，App DNS 不受影响） | 锁屏等微信推送，看是否及时 |
| skip-proxy | 系统代理模式跳过地址 | 正确 | TUN 下由规则接管局域网，无冲突 | 保留，补注释 | 无 | 连需门户认证的 Wi-Fi，看登录页弹出 |
| tun-included-routes | TUN 接管范围 | 正确（全捕获） | 无 | 保留 | 无 | 看连接日志 App 流量均有记录 |
| tun-excluded-routes | TUN 排除范围 | 正确；239.255.255.250 与 224/4 冗余，本轮删除 | 无 | 删冗余项 | 无 | AirDrop/局域网投屏正常 |
| dns-server | 境外主 DNS | 正确（Google+CF 经 DNS代理组） | 无 | 保留 | 两家解析商都看到查询（并行） | dnsleaktest 看解析器归属 |
| fallback-dns-server | 主 DNS 失败/超时备用 | 正确（Quad9+Google 同组） | 无 | 保留 | 代理全故障时境外解析不可用 | 停用节点后看境外站解析行为 |
| direct-dns-server | 国内直连域名 DNS | 正确（阿里+腾讯直连） | 无 | 保留 | 国内解析商可见国内查询 | 国内 App 打开速度 |
| proxy-dns-server | 节点域名 DNS | 正确（直连 DoH，不依赖代理） | 无 | 保留 | 无 | 切换节点连接成功率 |
| dns-direct-system | 直连域名是否用系统 DNS | false 正确 | 无 | 保留 | 无 | dnsleaktest 无运营商解析器 |
| dns-fallback-system | 失败回退系统 DNS | false 正确（备用已写死） | 无 | 保留 | 无 | 同上 |
| dns-direct-fallback-proxy | 直连解析失败转代理 | true 合理 | 无 | 保留 | 部分国内域名可能经代理 DNS 解析 | 正常使用无感 |
| always-ip-address | 是否本地解析全部域名 | false 正确（代理域名节点端解析，CDN 更准） | GEOIP 匹配时本地解析未命中域名，正常 | 保留 | 无 | 境外站打开正常 |
| private-ip-answer | 私有 IP 应答 | true 保留 | 无 | 保留 | DNS Rebinding 理论残余（可信解析商下风险低） | 局域网 DDNS/路由器域名可达 |
| hijack-dns | 硬编码明文 DNS 改写 | 正确（13 个公共解析器，格式 IP:53） | 与 53 拒绝分工不同 | 保留 | 显式用路由器 DNS 的 App 查询被 53 规则拒绝后走系统 DNS | App 正常联网 |
| udp-policy-not-supported-behaviour | 节点不支持 UDP 时行为 | REJECT 正确（防直连泄漏） | 无 | 保留 | 节点无 UDP 时游戏 UDP 直接失败 | 游戏语音/对局 |
| ipv6 / prefer-ipv6 | IPv6 开关 | 双 false 正确，与 ::/0 互补 | 无 | 保留 | 无 | test-ipv6.com 无 IPv6 |

## B. 错误与原因

1. bypass-system=false 与「推送不受明显影响」目标冲突：手册注明禁用旁路可能导致推送延迟。修复：改 true（App 流量与 DNS 管控不受影响）。
2. tun-excluded-routes 含冗余项 239.255.255.250/32（已被 224.0.0.0/4 覆盖）。修复：删除。
3. 其余字段与结构经审计无错误：参数拼写全部通过白名单核对，规则类型均为 Shadowrocket 原生，引用完整，无循环，无重复冲突规则，38 个规则集 URL 全 200。

## C. 修改对照

| 项 | 修改前 | 修改后 |
|---|---|---|
| bypass-system | false | true（保推送） |
| tun-excluded-routes | 含 239.255.255.250/32 | 删除该冗余项 |
| skip-proxy / tun-excluded-routes 注释 | 无/简略 | 补中文说明 |

## DNS 规则与实际出口的区别

DNS 决定 App 拿到哪个 IP，规则决定连接走哪条路；加密 DNS 只保护查询内容不被运营商明文看到，不等于绝对防泄漏：解析商能看到查询、节点运营商能看到经代理的 DNS 与连接目标、直连流量的 SNI 对运营商可见、App 内置未知 DoH（443）无法端口封堵。节点域名解析走直连 DoH，与代理 DNS 链解耦，无循环。

## 游戏覆盖说明

五条国际服域名是已知主域名，不保证覆盖全部游戏服务器（可能有 IP 直连、CDN 或未列域名）。需在 Shadowrocket 连接日志中观察登录与对局期间的命中记录：若发现游戏相关域名/IP 命中 DIRECT 或漏网之鱼，把日志发回补充规则。国内游戏规则在国际规则之前，国际服规则在腾讯直连之前，双向不覆盖（已交叉比对）。

## F. iPhone 导入步骤

1. 复制导入链接 → 小火箭「配置」页右上角 + → 粘贴链接下载。
2. 点击该配置 → 使用配置；首页全局路由选「配置」。
3. 设置 → 代理 → 代理类型建议 None（纯 TUN）；确认订阅节点已添加，检查 🇸🇬 狮城节点组非空。
4. 打开开关，允许 VPN 配置添加。

## G. DNS 泄漏验证

1. 开代理打开 dnsleaktest.com → Extended test：解析器应为节点所在地（新加坡等），无中国移动/联通/电信字样。
2. 打开 test-ipv6.com：应无 IPv6 地址。
3. 停用当前节点再测一次：不应出现运营商解析器（境外解析可失败，但不能变明文）。

## H. 王者国际服测试

1. 确认 🇸🇬 狮城节点组有可用节点（分组页查看）。
2. 打开国际服登录进大厅，看小火箭连接日志：honorofkings/intlgame 等域名命中 🇸🇬 狮城节点。
3. 开一局人机，观察延迟与语音；日志中若有游戏域名命中 DIRECT/漏网之鱼，截图发回补充规则。

## I. 国内游戏直连测试

1. 打开王者国服登录，看日志：腾讯相关域名命中 DIRECT。
2. 原神国服、网易游戏同样看 DIRECT 命中；延迟应与不开代理接近。

## J. 微信与推送测试

1. 锁屏 5 分钟，让朋友发微信消息，看推送是否及时到达。
2. 微信发消息、语音通话 1 分钟，看是否稳定（HTTPDNS 被拒后微信应正常联网；若异常，删 BlockHttpDNS 行再测）。

## K. TikTok / YouTube 测试

1. YouTube 播放 4K 视频看缓冲；TikTok 刷 10 条视频看加载。
2. 日志确认命中流媒体/节点选择且为代理节点。

## L. UDP 测试

1. 王者国际服开局看实时操作延迟与语音（UDP 实际表现，TCP 测速不代表 UDP 延迟）。
2. 若语音无声/操作卡顿：检查所用节点是否支持 UDP（节点详情 UDP 标志）；不支持时换支持 UDP 的节点（Hysteria2/TUIC 天然支持），不要改 REJECT 策略。

## 验收结论

静态检查全部通过：配置段完整、引用存在、URL 有效、无重复冲突、无拼写错误、无不兼容语法、无国内游戏误走代理规则、无国际服误走直连规则。空节点组与真机行为无法静态确认，已标注真机验证，不虚构结果。

## 2026-12-06 更新记录（20261206a–f）

- a：新增抖音/汽水音乐直连（DouYin 规则集排在 TikTok 之前，snssdk.com 等字节共享域名改直连；douyin.com、qishui.com 显式直连）。
- b：新增 update-url 自更新。
- c：新增快手直连（KuaiShou 规则集 678 条）。
- d：新增国内常用 App 直连（小红书/京东/美团/支付宝/阿里/拼多多/微博/新浪/知乎/百度/滴滴/12306/饿了么/斗鱼/钉钉/UC 规则集，高德/携程/虎牙/喜马拉雅显式域名）；Steam 下载 CDN 直连；地区正则加国旗 emoji 匹配、两字母代码加边界（防 AUS 误归美国组）。
- e：.cn 与 .中国 兜底直连（排在王者国际服规则之后）；新增台湾/韩国节点组。
- f：境外 DoH 改单家（主 Cloudflare，备用 Quad9，原 Google+Cloudflare 并行、Quad9+Google 备用）；hijack-dns 由 13 个补至 21 个（新增 360、CNNIC、AdGuard、OpenDNS 备）。

- q：补国内视频/银行/运营商直连规则集（iQIYI、Youku、UnionPay、CMB、ICBC、CCB、ChinaMobile、ChinaUnicom、ChinaTelecom）与闲鱼/芒果TV/酷狗显式域名；流媒体组补 HBO、PrimeVideo、Hulu、Twitch、AppleTV、Peacock、BBC、AbemaTV（AppleTV 排在 Apple 规则前）。规则集由 56 个增至 73 个，Clash 版同步。

- r：补顺丰/金山直连规则集与 58同城/贝壳显式域名；流媒体补 DAZN、ParamountPlus、Crunchyroll；国外显式规则补 Discord/Slack/Notion/Reddit/Pinterest/LinkedIn/Wikipedia/GitLab/Docker 与 Zoom/Signal 域名；AI 补 Perplexity/Poe/Midjourney/HuggingFace/Runway/ElevenLabs 域名；广告拦截补 Hijacking（运营商劫持）规则集。DNS代理组改 fallback 自动兜底（狮城→香港→日本→美国，interval 60），不再跟随首页；王者 5 域名钉回狮城组直绑；地区组加 timeout=5（tolerance=50 原有）。规则集共 87 个，Clash 版同步（Clash DNS 经节点选择组默认狮城 + Quad9 备用，效果等价）。

- s：按用户要求，🔐 DNS代理由 fallback 自动兜底改回 select 默认 PROXY 跟随首页节点（可手动切地区组）；王者钉狮城与其余 r 版改动不变。Clash 版 DNS 本就经节点选择组，同步版本号。

- t：按用户要求删除全部地区节点组（香港/台湾/日本/韩国/狮城/美国），各代理组只剩 PROXY 跟随首页节点（节点选择保留手动 DIRECT）；王者 5 域名改走游戏加速（跟随首页，自建节点为新加坡时即走新加坡）。Clash 版同步：节点选择组 include-all 含全部节点，其余组跟随节点选择。

注：以上为静态配置变更，真机验证以用户连接日志与 DNS 泄漏测试为准。
