# TAIEX Futures & Options Positioning Metrics（台指期貨與選擇權籌碼指標）

Daily end-of-day positioning metrics for TAIEX futures (TX, MTX, TMF) and TAIEX options (TXO), compiled by [Triple F](https://finnfinfusion.com/daily).
台指期貨與選擇權的每日盤後籌碼指標，涵蓋 2025-10-22 至 2026-12-29。

- Website / 網站：https://finnfinfusion.com（每日盤後整理 https://finnfinfusion.com/daily）
- MCP server for AI assistants / AI 查詢介面：https://finnfinfusion.com/developers

## Files / 檔案

### daily_metrics.csv

One row per trading day. 每個交易日一列。 288 rows, 2025-10-22 to 2026-12-29.

| Column | Type | Description | Coverage |
|---|---|---|---|
| date | date | Trading date (Asia/Taipei). 交易日 | key |
| taiex_close | number | TAIEX closing index, points. 加權指數收盤（點） | 2026-09-15 – 2026-12-29 (70) |
| taiex_change | number | TAIEX daily change, points. 加權指數漲跌（點） | 2026-09-15 – 2026-12-29 (70) |
| taiex_change_pct | number | TAIEX daily change, percent. 加權指數漲跌幅（%） | 2026-09-15 – 2026-12-29 (70) |
| foreign_tx_net_oi | integer | TX futures net open interest of foreign investors, contracts (long - short). 外資台指期未平倉淨額（口） | 2026-07-17 – 2026-12-29 (112) |
| foreign_tx_net_oi_change | integer | Change in foreign_tx_net_oi from the previous trading day, contracts. 較前一交易日增減（口） | 2026-07-20 – 2026-12-29 (111) |
| trust_tx_net_oi | integer | TX futures net open interest of investment trusts, contracts (long - short). 投信台指期未平倉淨額（口） | 2026-07-17 – 2026-12-29 (112) |
| trust_tx_net_oi_change | integer | Change in trust_tx_net_oi from the previous trading day, contracts. 較前一交易日增減（口） | 2026-07-20 – 2026-12-29 (111) |
| dealer_tx_net_oi | integer | TX futures net open interest of dealers, contracts (long - short). 自營商台指期未平倉淨額（口） | 2026-07-17 – 2026-12-29 (112) |
| dealer_tx_net_oi_change | integer | Change in dealer_tx_net_oi from the previous trading day, contracts. 較前一交易日增減（口） | 2026-07-20 – 2026-12-29 (111) |
| mtx_retail_net_oi | integer | MTX non-institutional net open interest, contracts. 小台散戶淨未平倉（口） | 2026-07-17 – 2026-12-29 (112) |
| mtx_retail_ratio_pct | number | MTX retail net OI / total market OI, percent. 小台散戶多空比（%） | 2026-07-17 – 2026-12-29 (112) |
| tmf_retail_net_oi | integer | TMF non-institutional net open interest, contracts. 微台散戶淨未平倉（口） | 2026-07-17 – 2026-12-29 (112) |
| tmf_retail_ratio_pct | number | TMF retail net OI / total market OI, percent. 微台散戶多空比（%） | 2026-07-17 – 2026-12-29 (112) |
| foreign_txo_call_net_oi | integer | TXO call net open interest of foreign investors, contracts (buy - sell). 外資台指選擇權買權未平倉淨額（口） | 2025-10-22 – 2026-12-29 (288) |
| foreign_txo_put_net_oi | integer | TXO put net open interest of foreign investors, contracts (buy - sell). 外資台指選擇權賣權未平倉淨額（口） | 2025-10-22 – 2026-12-29 (288) |
| trust_txo_call_net_oi | integer | TXO call net open interest of investment trusts, contracts (buy - sell). 投信台指選擇權買權未平倉淨額（口） | 2025-10-22 – 2026-12-29 (288) |
| trust_txo_put_net_oi | integer | TXO put net open interest of investment trusts, contracts (buy - sell). 投信台指選擇權賣權未平倉淨額（口） | 2025-10-22 – 2026-12-29 (288) |
| dealer_txo_call_net_oi | integer | TXO call net open interest of dealers, contracts (buy - sell). 自營商台指選擇權買權未平倉淨額（口） | 2025-10-22 – 2026-12-29 (288) |
| dealer_txo_put_net_oi | integer | TXO put net open interest of dealers, contracts (buy - sell). 自營商台指選擇權賣權未平倉淨額（口） | 2025-10-22 – 2026-12-29 (288) |

### txo_series_metrics.csv

One row per trading day and TXO expiry series (nearest weekly and monthly). 每個交易日、每個到期契約一列。 134 rows, 2026-09-17 to 2026-12-29.

| Column | Type | Description | Coverage |
|---|---|---|---|
| date | date | Trading date (Asia/Taipei). 交易日 | key |
| contract | string | TAIFEX expiry code, e.g. 202701, 202612W5, 202612F3. 到期月份（週別） | key |
| series | string | weekly or monthly. 週選或月選 | 2026-09-17 – 2026-12-29 (134) |
| nominal_expiry | date | Scheduled expiry, not adjusted for holidays. 名目到期日（未依休市順延） | 2026-09-17 – 2026-12-29 (134) |
| expired_on_date | boolean | True if the series expired on this date. 是否當日到期 | 2026-09-17 – 2026-12-29 (134) |
| max_pain | number | Strike minimising total intrinsic payout to option holders, points. 最大痛點（點） | 2026-09-17 – 2026-12-29 (134) |
| call_oi | integer | Total call open interest of the series, contracts. 買權未平倉（口） | 2026-09-17 – 2026-12-29 (134) |
| put_oi | integer | Total put open interest of the series, contracts. 賣權未平倉（口） | 2026-09-17 – 2026-12-29 (134) |
| oi_put_call_ratio | number | put_oi / call_oi for this series. 該契約未平倉 Put/Call Ratio | 2026-09-17 – 2026-12-29 (134) |
| largest_call_oi_strike | number | Strike with the largest call OI. 買權未平倉最多的履約價 | 2026-09-17 – 2026-12-29 (134) |
| largest_call_oi | integer | Call OI at that strike, contracts. 該履約價買權未平倉（口） | 2026-09-17 – 2026-12-29 (134) |
| largest_put_oi_strike | number | Strike with the largest put OI. 賣權未平倉最多的履約價 | 2026-09-17 – 2026-12-29 (134) |
| largest_put_oi | integer | Put OI at that strike, contracts. 該履約價賣權未平倉（口） | 2026-09-17 – 2026-12-29 (134) |

## Methodology / 計算方式

- Net open interest in futures = long OI − short OI, all expiries combined.
- Retail net OI = −(combined net OI of the three institutional groups). "Retail" therefore includes every other trader.
- Max Pain = the strike at which the summed intrinsic value of all open calls and puts in the series is smallest; ties go to the lower strike.
- oi_put_call_ratio is per expiry series and differs from the all-series ratio published by TAIFEX.

## Limitations / 限制

- Empty cells mean unavailable, never zero. Coverage differs by column because sources were collected from different start dates.
- The history is short; be careful drawing statistical conclusions.
- Older rows sometimes describe a series that expired on that date (expired_on_date = true); newer rows use the next unexpired series. Filter on this column before comparing across time.
- Contract counts ignore premium value, and institutional positions often hedge other holdings.
- Cash-market institutional flows and intraday quotes are not included.
- Values may be revised if upstream data is corrected.

## License and attribution / 授權與來源

The compilation and derived metrics are released by Triple F (FinnFinFusion) under the Creative Commons Attribution 4.0 International license (CC BY 4.0): https://creativecommons.org/licenses/by/4.0/
Please credit "Triple F (FinnFinFusion)" and link to https://finnfinfusion.com.

Upstream open data / 上游開放資料顯名聲明：

- 金融監督管理委員會證券期貨局 2025-2026 盤後資訊 > 每日市場成交資訊（臺灣證券交易所） https://data.gov.tw/dataset/11672
- 金融監督管理委員會證券期貨局 2025-2026 期貨市場三大法人-區分各期貨契約-依日期（臺灣期貨交易所） https://data.gov.tw/dataset/11596
- 金融監督管理委員會證券期貨局 2025-2026 期貨每日交易行情（臺灣期貨交易所） https://data.gov.tw/dataset/11319
- 金融監督管理委員會證券期貨局 2025-2026 期貨市場三大法人-選擇權買賣權分計-依日期（臺灣期貨交易所） https://data.gov.tw/dataset/11600
- 金融監督管理委員會證券期貨局 2025-2026 選擇權每日交易行情（臺灣期貨交易所） https://data.gov.tw/dataset/11320

此開放資料依政府資料開放授權條款 (Open Government Data License) 進行公眾釋出，使用者於遵守本條款各項規定之前提下，得利用之。
政府資料開放授權條款：https://data.gov.tw/license

由 Triple F 依上述資料計算、整理而成，非原始資料。 The Open Government Data License v1.0 is compatible with CC BY 4.0. No trademark rights are granted.

## Disclaimer / 免責聲明

For information only. Not investment advice. Triple F is independent and is not affiliated with or endorsed by TAIFEX, TWSE or any regulator.

資料依公開盤後數據自動整理，僅供資訊參考，不構成投資建議。Triple F 為獨立網站，與臺灣期貨交易所、臺灣證券交易所及主管機關無隸屬關係，亦不代表其背書。
