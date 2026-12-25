# Lynch Growth Quant 成长投资十派模拟盘

- Updated (UTC): 2026-12-25T01:09:42+00:00 | Runs: 14 | Inception: 2026-12-21T18:36:51.322102+00:00
- 18 strategies paper (long/short $5,000, options $2,000). Leader by return: **4 米勒维尼 Minervini SEPA代理 $5,113.31**

| # | Strategy | Equity | P&L | Return | MaxDD | Fees paid | Gross | Cash | Positions | Trades this run |
|---|---|---|---|---|---|---|---|---|---|---|
| 1 | 4 米勒维尼 Minervini SEPA代理 | $5,113.31 | $+113.31 | +2.27% | -0.31% | $3.15 | 90% | $496.85 | AMZN +30%, META +30%, LLY +30% | 0 |
| 2 | 5 魏因斯坦 Weinstein 阶段分析 | $5,107.00 | $+107.00 | +2.14% | -0.29% | $2.97 | 85% | $747.53 | AMZN +28%, META +28%, LLY +28% | 0 |
| 3 | 2 费雪 Fisher 优质成长 | $5,092.96 | $+92.96 | +1.86% | -0.09% | $3.15 | 90% | $496.85 | AMZN +18%, META +18%, AVGO +18%, COST +18%, LLY +18% | 0 |
| 4 | 3 欧奈尔 O'Neil CANSLIM代理 | $5,074.25 | $+74.25 | +1.49% | -0.64% | $8.98 | 95% | $251.15 | AMZN +32%, META +32%, AVGO +32% | 0 |
| 5 | 9 威科夫 Wyckoff 吸筹代理 | $5,057.54 | $+57.54 | +1.15% | -1.28% | $6.80 | 85% | $749.58 | AMZN +28%, META +28%, AVGO +28% | 0 |
| 6 | 8 埃尔德 Elder 三重滤网代理 | $5,055.52 | $+55.52 | +1.11% | -0.69% | $23.53 | 85% | $755.77 | QQQ +21%, AMZN +21%, AVGO +21%, NFLX +21% | 5 |
| 7 | 1 彼得·林奇 Lynch GARP代理 | $5,049.67 | $+49.67 | +0.99% | -1.28% | $10.30 | 70% | $1,513.95 | AMZN +35%, AVGO +35% | 3 |
| 8 | 15 期权卖Put价差 Short Put Spread $2,000 | $2,009.21 | $+9.21 | +0.46% | -0.07% | $1.25 | 0% | $2,035.17 | S0.40xput638, L0.40xput604 | 0 |
| 9 | 10 德鲁肯米勒 Druckenmiller 成长动量 | $5,014.44 | $+14.44 | +0.29% | -1.61% | $18.81 | 95% | $217.04 | META +32%, AVGO +32%, NFLX +32% | 2 |
| 10 | 13 期权买Call趋势 Options Long Call $2,000 | $2,002.06 | $+2.06 | +0.10% | -0.37% | $9.10 | 0% | $1,857.90 | L0.39xcall677 | 0 |
| 11 | 14 期权买Put做空方向 Options Long Put $2,000 | $2,000.00 | $+0.00 | +0.00% | 0.00% | $0.00 | 0% | $2,000.00 | cash | 0 |
| 12 | 17 期权铁鹰卖方 Iron Condor $2,000 | $1,999.78 | $-0.22 | -0.01% | -0.16% | $2.56 | 0% | $2,073.41 | S0.40xput638, L0.40xput604, S0.40xcall705, L0.40xcall738 | 0 |
| 13 | 11 做空动量多空 成长股 Short Momentum L/S | $4,990.67 | $-9.33 | -0.19% | -0.36% | $7.36 | 90% | $4,985.09 | META +15%, GOOGL -15%, AVGO +15%, COST -15%, NFLX +15%, LLY -15% | 4 |
| 14 | 6 达瓦斯 Darvas 箱体 | $4,983.64 | $-16.36 | -0.33% | -1.11% | $13.43 | 35% | $3,232.23 | AMZN +35% | 1 |
| 15 | 18 期权买跨式 Long Straddle $2,000 | $1,992.28 | $-7.72 | -0.39% | -0.42% | $4.28 | 0% | $1,800.39 | L0.29xcall671, L0.29xput671 | 0 |
| 16 | 7 利弗莫尔 Livermore 突破 | $4,977.13 | $-22.87 | -0.46% | -1.54% | $8.50 | 35% | $3,230.69 | AMZN +35% | 0 |
| 17 | 16 期权卖Call价差做空 Short Call Spread $2,000 | $1,990.57 | $-9.43 | -0.47% | -0.58% | $1.31 | 0% | $2,038.24 | S0.40xcall705, L0.40xcall738 | 0 |
| 18 | 12 做空趋势多空 成长股 Short Trend L/S | $4,963.60 | $-36.40 | -0.73% | -0.73% | $3.78 | 90% | $4,995.85 | QQQ -9%, NVDA -9%, MSFT -9%, AMZN +9%, META +9%, GOOGL -9%, AVGO +9%, COST +9%, NFLX -9%, LLY +9% | 0 |

Prices: QQQ 680.8400, NVDA 141.8300, MSFT 466.6300, AMZN 274.2100, META 736.8900, GOOGL 292.9100, AVGO 398.3800, COST 1,051.8100, NFLX 65.5900, LLY 1,349.8100

MaxDD = max drawdown from peak (incl. start); Fees paid = cumulative simulated costs; Gross = target gross exposure. Risk detail: python3 analytics.py. Pure paper simulation. No real orders, no API key. Shorts capped, 1%/yr borrow proxy; options are synthetic Black-Scholes (realized vol, fractional contracts, defined-risk short spreads only, no naked short options). Live shorting gate remains IBKR margin equity >= $2,000 + explicit authorization. Costs deducted. Price-based proxies of public ideas, not the named investors' formulas, no endorsement. Not investment advice.
