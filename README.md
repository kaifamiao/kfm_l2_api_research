# A 股 Level-2 深度行情接口获取路径调研

核查日期：**2026-12-30** ｜ 完整报告：[docs/level2_api_research.md](docs/level2_api_research.md)

> 数据来源：通达信官网 / 财富趋势公开资料、上证所信息网络、深证信、各券商与服务商公开文档。
> **所有结论均不构成投资建议**，费率与权限以最新正式公告为准。

## 一句话结论

Level-2 是交易所版权数据，合规链为「交易所 → 上证所信息网络/深证信 → 持牌信息商/券商 → 终端或 API」；**通达信官方不向个人直售 L2 API**，个人要拿到程序可读 L2，走「券商 QMT/PTrade 策略版 L2」或「平价第三方 TCP/HTTP 分发服务」。

## 五条路径速查

| 路径 | 可程序读取 | 成本量级 | 适合 |
|---|---|---|---|
| 券商 QMT / PTrade 策略版 L2 | ✅ 官方合规 | 10–50 万资产档，行情费视券商 | 实盘量化，首选 |
| StockApi / a.l2api.cn | ✅ TCP + HTTP | 1400 / 2200 / 3800 / 5500 元四档 | 个人研究、历史回补 |
| 超股社 chaogushe.com | ✅ 实时 + 按标的下载 | 2488 / 2700 元/年 | 低成本试错 |
| 持牌数据商（Choice / iFinD / Wind / 米筐） | ✅ | 万元～数十万元/年 | 机构投研 |
| 交易所非展示许可 + LDDS 接口 | ✅ 源头 | 约 24 万元/机房/年 + 网关专线 | 机构自用 / 合规转发 |

**注意**：券商 APP 与通达信商城里几十到几百元的 L2 属于**展示许可**，仅可终端看盘，不能用于程序化取数或再分发。

## 关键接口与口径

- **QMT**：`xtdata.get_l2_quote` / `get_l2_order` / `get_l2_transaction`；`get_market_data_ex(period='l2order'/'l2quote'/'l2orderqueue'/'l2transaction')`
- **PTrade**：`get_individualEntrust` / `get_individual_transaction`（单次 ≤200 条、仅当日、回测不可用）、`get_snapshot`
- **StockApi**：全推 TCP 28100 / 28103 / 28105；按需 18100 / 18103 / 18105；盘中下载 `http://down.l2api.cn:9090`
- **撤单口径**：沪市在逐笔委托（`Type == 10`），深市在逐笔成交（`价格 == 0` 且序号 ≠ 0）；沪市集合竞价委托 9:25 一次性推送，市价单只出现在逐笔成交

## 官方核验入口

- 上交所非展示许可经营名单：<https://bsp.sseinfo.com/license?definitionId=450640772484570501&type=1>
- 上交所展示许可申请公示：<https://bsp.sseinfo.com/license?definitionId=434267633970319941&type=0>
- 上证所信息网络行情服务与价目表：<https://www.sseinfo.com/services/assortment/market/>
- 深证信行情许可公示：<https://www.cninfo.com.cn/fwsq/hq/sqdw.htm>

## 2026 合规提醒

- 《程序化交易管理实施细则》第 32 条：达标的程序化交易使用 L2 增值行情，交易所可提高行情信息使用费并由投资者承担；高频口径为 ≥300 笔/秒或 ≥20000 笔/日。
- 2026-09 交易所《增强行情非展示技术管理规范》：自用须在指定机房、禁止接口外传与绕道转发、强制 MAC 绑定。
- 2026-07-31 机房交易与行情接入由局域网改广域网，主要影响托管机构。

详见 [完整报告](docs/level2_api_research.md)。
