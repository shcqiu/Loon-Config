# Loon-Config

自用 Loon 配置：策略组用 [dqzboy/Loon_Surge_Rule](https://github.com/dqzboy/Loon_Surge_Rule) 的 Loon 配置，其他部分移植自 [eulac-dev/Proxy](https://github.com/eulac-dev/Proxy) 的 QuantumultX 配置。

## 导入

在 Loon 里通过 URL 导入配置：

```
https://raw.githubusercontent.com/shcqiu/Loon-Config/main/Loon.conf
```

导入前先备份当前配置。订阅和 MITM 证书不在仓库里：导入后在 App 里重新添加订阅，并把原 `ca-p12` / `ca-passphrase` 填回 `[Mitm]`，或重新生成证书。

> 不要把订阅链接和证书提交到这个仓库。

## 内容说明

- `[Remote Filter]` + `[Proxy Group]`：dqzboy 的策略组原样保留（策略选择、全部节点、各服务组、各地区时延优选，共 38 组）。
- QX 的 `[rewrite_remote]` 是 QuantumultX 语法，不能直接用于 Loon；去广告改用 fmz200 的 `blockAds.plugin`。
- QX 的 PanVod 网盘直连、本地分流（苹果更新拦截、wogg、Mosavi 等）、指定域名 DNS、MITM 排除主机名已转换进 `[Rule]` / `[Host]` / `[Mitm]`；PanVod 为 2026-12-26 快照，不自动更新。
- QX 里 AI / TikTok 固定走新加坡；本配置按 dqzboy 策略走「人工智能」组 /「策略选择」，想固定新加坡就在 App 里把对应组切到「新加坡时延优选」。
- 新增 PCDN 拦截，并排在规则修正（Unbreak）之前，避免 bilivideo 直连覆盖 PCDN 拦截。
