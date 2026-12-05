# 小火箭分流规则

Shadowrocket（小火箭）分流配置：国际服游戏与国外应用走代理，国内应用与国内 IP 直连，其余全部走代理。

## 导入

小火箭 → 配置 → 右上角 + → 粘贴链接：

```
https://raw.githubusercontent.com/lxffuq/shadowrocket-rules/main/shadowrocket.conf
```

下载后选中该配置，再把自己的订阅加进来。规则里的 PROXY 指你在小火箭首页选中的节点/分组；分组里有自动测速和狮城/香港/日本/美国地区组，节点名带地区字样的会自动归类。

## 分流说明

- 国际服游戏（王者荣耀国际服、Google Play 等）：代理
- 国际社交和视频（YouTube、TikTok、Telegram、X、ChatGPT 等）：代理
- 国内应用（微信、QQ、支付宝、淘宝、京东、抖音、B站、知乎、微博等）：直连
- 国内 IP：直连
- 其他全部：代理

## 更新

配置有改动时，在小火箭里对该配置点「重新下载」即可。
