# 小火箭分流规则

Shadowrocket（小火箭）分流配置：广告拦截、AI、流媒体、游戏加速、Apple、国内直连、国外代理、兜底代理。规则用 blackmatrix7 在线规则集，每天自动更新，不用手动维护。

## 导入

小火箭 → 配置 → 右上角 + → 粘贴链接：

```
https://raw.githubusercontent.com/lxffuq/shadowrocket-rules/main/shadowrocket.conf
```

下载后选中该配置，再把自己的订阅加进来。节点名带香港/HK、日本/JP、狮城/SG、美国/US 字样的会自动归到对应地区分组。

## 分组说明

- 🎯 节点选择：总开关，默认跟随首页选的节点（PROXY），可手动切地区组或直连
- 🧠 AI服务：ChatGPT / Claude / Gemini / Copilot，默认跟随首页节点，可切美国等地区组
- 🎬 流媒体：YouTube / Netflix / Disney+ / Spotify / HBO / Prime Video / Hulu / Twitch / Apple TV+ 等，默认跟随首页节点，可切地区组
- 🕹️ 游戏加速：王者荣耀国际服单独绑定 🇸🇬 狮城节点；国内游戏（王者国服、原神国服、和平精英、微信QQ）直连；国际服/国外游戏（原神国际服、Steam / Epic / 拳头 / 暴雪等）走游戏加速，可切换地区
- 🔐 DNS代理：境外域名经代理加密解析（Cloudflare DoH 主、Quad9 备），DNS 组为 fallback 自动兜底（狮城→香港→日本→美国），首页节点故障不影响解析；国内域名走阿里/DNSPod DoH，禁止回退系统 DNS，明文 53 端口一律拒绝；详见 [DNS优化说明.md](DNS优化说明.md)
- 🍎 Apple服务：默认直连（下载快），可切代理
- 🛑 广告拦截：默认拒绝
- 🐟 漏网之鱼：兜底，默认走代理

## 更新

规则集每天自动更新；配置带 update-url 自更新：小火箭里点该配置的 (i) → 更新即可（首次需导入带自更新的链接版本）。

规则源：[blackmatrix7/ios_rule_script](https://github.com/blackmatrix7/ios_rule_script)

## Clash / Mihomo 版

`clash.yaml` 是与小火箭版分流逻辑一致的 Clash（Mihomo）配置：国内直连、国外代理、国际游戏走游戏加速（默认狮城）、DNS 防泄漏（fake-ip + 境外 DoH 经代理 + 国内域名国内 DoH）。

使用前把 `proxy-providers` 里 `sub1`、`sub2` 的 url 换成自己的订阅链接（只有一个订阅就删掉另一个，并去掉各地区组 `use` 里的它）。Clash 没有「首页选节点」概念，🎯 节点选择组默认狮城节点，在客户端里手动切换；地区组按节点名自动归类，节点名需带地区关键词。

导入链接：https://raw.githubusercontent.com/lxffuq/shadowrocket-rules/main/clash.yaml
