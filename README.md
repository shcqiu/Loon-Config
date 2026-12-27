successfully downloaded text file (SHA: 4028539dfea2c64a8c7dbb051f97a9426cd42ca7)
# Loon-Config

自用 Loon 配置：策略组用 [dqzboy/Loon_Surge_Rule](https://github.com/dqzboy/Loon_Surge_Rule) 的 Loon 配置，其他部分用 [eulac-dev/Proxy](https://github.com/eulac-dev/Proxy) 的 `Loon/config/loon.lcf`。

## 导入

在 Loon 里通过 URL 导入配置：

```
https://raw.githubusercontent.com/shcqiu/Loon-Config/main/Loon.conf
```

导入前先备份当前配置。订阅和 MITM 证书不在仓库里：导入后在 App 里重新添加订阅，并把原 `ca-p12` / `ca-passphrase` 填回 `[Mitm]`，或重新生成证书。

> 不要把订阅链接和证书提交到这个仓库。

## 内容说明

- `[Remote Filter]` + `[Proxy Group]`：dqzboy 的策略组原样保留（策略选择、全部节点、各服务组、各地区时延优选，共 38 组）。
- `[General]` / `[Rule]` / `[Remote Rule]` / `[Plugin]` / `[Mitm]` 等其他部分原样用 loon.lcf（kelee 规则集 + 可莉去广告插件等）。
- loon.lcf 里指向旧策略组的规则已改指向 dqzboy 策略组：Google/GitHub/Telegram/YouTube/Twitter/AI 分别指向同名服务组（AI → 人工智能），TikTok 保留原指向改走新加坡时延优选，Instagram/Global/Mosavi/FINAL 原指向故障转移改走策略选择。
- AI 原固定新加坡，现在走人工智能组（默认跟随策略选择）；想固定新加坡就在 App 里把人工智能组切到新加坡时延优选。
- 2026-12-27 晚追加：PCDN 拦截 + Unbreak 规则修正；Netflix/Disney+/Spotify/Facebook/PayPal/Reddit/Discord/微软/哔哩哔哩/新浪微博 服务规则（blackmatrix7）补齐策略组指向，Apple 改走苹果服务组；`[General]` 加 `hijack-dns = *:53`；`[Plugin]` 加 Sub-Store、Script-Hub 两个工具插件。国外媒体/国内媒体/游戏平台三组仍无规则指向（dqzboy 原配置里综合媒体规则也是注释禁用的）。
- 工具插件补充（2026-12-27）：莫离 Resources 的节点检测工具（Loon 官方 MediaCheck，policy=策略选择）、京东比价、Safari 超级搜索。
