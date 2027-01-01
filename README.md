# FFFFAAAA

个人 Surge 分流规则仓库，由 Muse 维护更新（2027-01-01 起接管）。

## 结构

- `rule/Surge/<服务>/<服务>.list` — Surge RULE-SET 规则集
- `rule/Surge/<服务>/<服务>_Domain.list` — Surge DOMAIN-SET 域名集
- `rule/Surge/AdBlock/adrules-surge-1.conf … -8.conf` — 广告拦截规则（REJECT，因推送大小限制拆 8 片，Surge 引用 8 行）
- `rule/Surge/China/cn.list` — 国内直连补充
- `rule/Surge/Muse/Muse.list` — Meta Muse / Meta AI 域名
- `rule/Surge/Unbreak/Unbreak.list` — 自维护直连补充（原根目录 Unbreak.list 保留副本，Surge 已改引用新路径）
- 根目录旧文件 `FAPeizhi.conf`、`Iiiiiiii`、`Iiiimao.js`、`imaotai.js`、`Unbreak.list` 为历史文件，保留原地未删除。

## 来源

2027-01-01 自以下来源迁移，规则内容未改动，仅加注释头：

- blackmatrix7/ios_rule_script（已归档停更）：PayPal、Tencent、ChinaMedia、OpenAI、GitHub、Telegram、YouTube、Netflix、Disney、GlobalMedia、Google、Proxy、Apple、Microsoft
- Blankwonder/surge-list（停更）：China/cn.list
- Tartarus2014/Loon-Script：Muse/Muse.list
- adrules.top：AdBlock/adrules-surge-*.conf

## 维护方式

Muse 定期检查服务域名变化并更新本仓库；抓包发现的新域名经用户确认后加入对应规则集。Surge 配置以 raw URL 引用本仓库规则，自动拉取更新。
