# VPS Radar
[English](#english) | 中文


帮中文用户核查 VPS 套餐的真实价格与库存，避开未证实的「隐藏套餐」说法，再决定买哪家。

👉 在线页面：[VPS 雷达](https://myy520.github.io/vps-radar/)

Telegram 频道：https://t.me/vpsradarcheck

---

## 搬瓦工阿姆斯特丹 $39 套餐是真的吗？我查了官网

最近在找欧洲节点的 VPS 时，我看到一篇更新于 12 月 17 日的评测，说搬瓦工（BandwagonHost）有一个 $39/年、无需邀请码的 “The Amsterdam Plan”，配置是 1 核、1GB 内存、20GB 硬盘、1TB 流量。这个价格确实很吸引人，所以我没有直接点评测里的链接下单，而是先去官网核查了一遍

**先说结论：截至 2026 年 12 月 18 日，我在搬瓦工官网公开目录和阿姆斯特丹套餐页面里，没有找到这个 $39/年的套餐，也没有找到与之对应的规格组合。** 这不等于断言它绝对不存在——如果它是隐藏套餐或邀请制套餐，公开页面本来就验证不了；但至少目前，这个说法无法在官网公开信息里得到证实。只凭一篇第三方评测就下单，我觉得不划算。

## 我核查了什么

我主要看了两个地方：一是搬瓦工官网的公开产品目录，二是官网阿姆斯特丹机房的套餐页面。核查时，页面上没有出现 “The Amsterdam Plan” 这个名称，没有 $39/年的价格，也没有 1 核 / 1GB / 20GB / 1TB 这一组合，更没有关于邀请码的说明。

所以如果你也看到了那篇评测，建议先别急着付款。更稳妥的做法是：要么等能拿到确切的官方入口或邀请方式，要么直接看官网现在公开在售的套餐，价格和配置都写得明明白白，下单前自己再确认一遍即可。

## 官网现在能确认的阿姆斯特丹套餐

下面是 2026 年 12 月 18 日核查时，官网公开页面上阿姆斯特丹机房能确认的最低档配置。

| 套餐 | 机房 | 最低价格 | 硬盘 | 内存 | CPU | 流量 | 备注 |
| --- | --- | --- | --- | --- | --- | --- | --- |
| Basic（EUNL_2） | 阿姆斯特丹 | $52.99 / 6 个月 | 40GB SSD | 2GB | 3 核 | 2TB/月 | 官网公开在售的入门档 |
| E-Commerce（EUNL_1） | 阿姆斯特丹 | $89.99 / 3 个月 | 40GB | 2GB | 3 核 | 2TB/月 | 标注 2.5Gbps |

两档放在一起看，差别主要在价格周期和产品线定位：Basic 折算下来每月成本更低，适合先买来试线路、跑轻量服务；E-Commerce 单价明显更高，如果你没有明确需要它的理由，入门更建议从 Basic 看起。需要提醒的是，这两档的最低配置都是 2GB 内存、40GB 硬盘，和传闻中 $39 套餐的 1GB / 20GB 不是一回事，不要把两者混为一谈。

如果你决定从官网入手，可以从这里进入搬瓦工官网，再在下单页核对机房、配置和总价：[搬瓦工官网入口（推广链接）](https://bandwagonhost.com/aff.php?aff=86747)

## 什么人适合，什么人不适合

适合考虑阿姆斯特丹节点的人，通常是需要欧洲出口、做跨境业务测试、或者想把服务放在欧洲机房的用户。Basic 的配置跑个人网站、轻量应用、开发测试环境基本够用，前提是你能接受自助管理——这类 VPS 本来就是给愿意自己折腾的人准备的。

不太适合的情况也有几种：如果你只看重最低价格、预算卡死在每年几十美元以内，那官网这两档可能都超出预期，不如继续观望或看看其他商家；如果你完全不想碰命令行、希望开箱即用，那自助型 VPS 也不是好的选择。另外，线路质量和实际速度受你本地网络影响很大，我没有做测速，这里也不下结论，建议先短期购买验证再决定是否长期续费。

## 另一个选择：DMIT

如果你需要的不是欧洲节点，而是更看重回国线路，DMIT 也是中文用户里常被提到的选择之一。我自己最近入手了它的一台洛杉矶机器，正在使用中。它的套餐、价格和库存变化较快，我不在这里罗列具体数字，以免过时误导，想了解的可以直接去官网看当前在售情况：[DMIT 官网入口（推广链接）](https://www.dmit.io/aff.php?aff=32996)


## 最新核查（2026-12-22）

- [RackNerd 1GB VPS 年付 $21.99 特价核查](racknerd-1gb-vps-2199.md)：1 vCPU / 1 GB RAM / 20 GB SSD / 3 TB 月流量，适合轻量建站与学习；非托管，需自行维护。
- [HostDare CN2 GIA CSSD1：$60.99/年，库存未核实](hostdare-cn2-gia-cssd1-6099.md)：洛杉矶 CN2 GIA 入门款核查时显示 0 可用；同系列 CSSD2 $115.99/年当时显示 3 可用。
- [Telegram 频道文案](telegram-copy.md)：@vpsradarcheck 的 RackNerd 与 HostDare 文案存档。

> **推广披露（AFF）：** 上述文章与文案包含推广链接。你通过推广链接购买时，我可能获得佣金；这不会增加你的购买价格。价格与库存以商家官网下单页为准。

- 2026-12-22：新增 RackNerd 与 HostDare 核查文章、Telegram 文案，并在 README 收录。
- 2026-12-26 纠错：删除 HostDare 错误月付价格；正确为 $60.99/年，库存未核实。

选 DMIT 还是搬瓦工，核心还是看你的使用场景：要欧洲机房选前者，要洛杉矶等线路看后者，先想清楚用途，再比价格，不要反过来。

## 总结

- $39/年 “The Amsterdam Plan” 目前无法在搬瓦工官网公开页面证实，不要仅凭第三方评测的链接下单。
- 官网阿姆斯特丹现在能确认的是 Basic（$52.99/6 个月起）和 E-Commerce（$89.99/3 个月起）两档，下单前请在官网复核价格与库存。
- 如果传闻中的套餐是隐藏或邀请制，拿到官方确切入口后再买也不迟。

后续我会继续盯官网公开目录的变化，如果阿姆斯特丹出现新的低价套餐或库存变动，再更新这个仓库。

## 价格与库存说明

本文的价格为核查时点官网公开页面的快照，**价格、库存、套餐规格与续费价格随时可能变化，一切以商家官网下单页显示为准**。本文不保证下单时仍有货，也不构成购买建议；是否购买请根据自己的实际需求决定。

## English

VPS Radar verifies real VPS prices and stock before you buy, and checks unconfirmed "hidden plan" claims against providers' official pages.

- Live page: https://myy520.github.io/vps-radar/
- Telegram: https://t.me/vpsradarcheck

## Stock check (checked Dec 25, 2026; corrected Dec 26, 2026)

- RackNerd: $21.99/yr
- HostDare: $60.99/yr, stock unverified (corrected 2026-12-26)
- DMIT CN2 GIA: $11.90/mo

> **Affiliate disclosure:** This README and the linked pages contain affiliate links. I may earn a commission if you buy through them, at no extra cost to you. Prices, stock, specs and renewal prices can change; always confirm on the provider's checkout page before ordering.

---


## 更新记录

- **2026-12-19**：首次发布。价格核查日期为 2026-12-18。
- **2026-12-19**：新增《[DMIT 和搬瓦工怎么选？先看你需要哪个机房](dmit-vs-bandwagonhost.md)》。
- **2026-12-19**：新增《[新手第一台 VPS 怎么买不踩坑：下单前先核对这 7 件事](beginner-guide.md)》。
- **2026-12-19**：新增《[国内云还是海外 VPS？先想清楚备案、机房和付款这三件事](domestic-vs-overseas-vps.md)》。
 - **2026-12-21**：新增《[搬瓦工阿姆斯特丹复查](amsterdam-recheck-2026-12-21.md)》。

---

**推广披露**：本文包含推广链接（文中已标注）。如果你通过这些链接购买，我可能会获得商家支付的佣金，你的购买价格不受影响。也欢迎你直接去官网下单。
