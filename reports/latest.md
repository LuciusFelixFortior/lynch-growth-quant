# Lynch Growth Quant 成长投资十派模拟盘

- Updated (UTC): 2026-12-28T16:16:38+00:00 | Runs: 29 | Inception: 2026-12-21T18:36:51.322102+00:00
- 18 strategies paper (long/short $5,000, options $2,000). Leader by return: **4 米勒维尼 Minervini SEPA代理 $5,082.13**

| # | Strategy | Equity | P&L | Return | MaxDD | Fees paid | Gross | Cash | Positions | Trades this run |
|---|---|---|---|---|---|---|---|---|---|---|
| 1 | 4 米勒维尼 Minervini SEPA代理 | $5,082.13 | $+82.13 | +1.64% | -0.61% | $3.15 | 90% | $496.85 | AMZN +30%, META +30%, LLY +30% | 0 |
| 2 | 5 魏因斯坦 Weinstein 阶段分析 | $5,077.56 | $+77.56 | +1.55% | -0.58% | $2.97 | 85% | $747.53 | AMZN +28%, META +28%, LLY +28% | 0 |
| 3 | 2 费雪 Fisher 优质成长 | $5,073.85 | $+73.85 | +1.48% | -0.39% | $3.15 | 90% | $496.85 | AMZN +18%, META +18%, AVGO +18%, COST +18%, LLY +18% | 0 |
| 4 | 3 欧奈尔 O'Neil CANSLIM代理 | $5,030.92 | $+30.92 | +0.62% | -1.01% | $10.65 | 95% | $249.96 | AMZN +24%, META +24%, AVGO +24%, COST +24% | 4 |
| 5 | 17 期权铁鹰卖方 Iron Condor $2,000 | $2,011.47 | $+11.47 | +0.57% | -0.16% | $2.56 | 0% | $2,073.41 | S0.40xput638, L0.40xput604, S0.40xcall705, L0.40xcall738 | 0 |
| 6 | 15 期权卖Put价差 Short Put Spread $2,000 | $2,009.21 | $+9.21 | +0.46% | -0.15% | $1.25 | 0% | $2,035.17 | S0.40xput638, L0.40xput604 | 0 |
| 7 | 9 威科夫 Wyckoff 吸筹代理 | $5,018.95 | $+18.95 | +0.38% | -1.28% | $8.25 | 70% | $1,504.67 | AMZN +35%, AVGO +35% | 3 |
| 8 | 8 埃尔德 Elder 三重滤网代理 | $5,007.58 | $+7.58 | +0.15% | -1.11% | $29.51 | 85% | $748.61 | QQQ +21%, AMZN +21%, META +21%, NFLX +21% | 5 |
| 9 | 16 期权卖Call价差做空 Short Call Spread $2,000 | $2,002.25 | $+2.25 | +0.11% | -0.58% | $1.31 | 0% | $2,038.24 | S0.40xcall705, L0.40xcall738 | 0 |
| 10 | 1 彼得·林奇 Lynch GARP代理 | $5,004.78 | $+4.78 | +0.10% | -1.28% | $13.87 | 95% | $234.50 | AMZN +32%, AVGO +32%, COST +32% | 2 |
| 11 | 14 期权买Put做空方向 Options Long Put $2,000 | $2,000.00 | $+0.00 | +0.00% | 0.00% | $0.00 | 0% | $2,000.00 | cash | 0 |
| 12 | 12 做空趋势多空 成长股 Short Trend L/S | $4,982.17 | $-17.83 | -0.36% | -0.73% | $3.78 | 90% | $4,995.62 | QQQ -9%, NVDA -9%, MSFT -9%, AMZN +9%, META +9%, GOOGL -9%, AVGO +9%, COST +9%, NFLX -9%, LLY +9% | 0 |
| 13 | 10 德鲁肯米勒 Druckenmiller 成长动量 | $4,970.73 | $-29.27 | -0.59% | -1.61% | $21.03 | 95% | $215.52 | AMZN +32%, META +32%, AVGO +32% | 0 |
| 14 | 7 利弗莫尔 Livermore 突破 | $4,968.81 | $-31.19 | -0.62% | -1.54% | $9.72 | 0% | $4,968.81 | cash | 1 |
| 15 | 11 做空动量多空 成长股 Short Momentum L/S | $4,968.29 | $-31.71 | -0.63% | -0.80% | $10.51 | 90% | $4,971.65 | MSFT -15%, AMZN +15%, META +15%, GOOGL -15%, AVGO +15%, LLY -15% | 2 |
| 16 | 6 达瓦斯 Darvas 箱体 | $4,942.96 | $-57.04 | -1.14% | -1.44% | $17.07 | 0% | $4,942.96 | cash | 2 |
| 17 | 13 期权买Call趋势 Options Long Call $2,000 | $1,968.72 | $-31.28 | -1.56% | -1.97% | $9.10 | 0% | $1,857.90 | L0.39xcall677 | 0 |
| 18 | 18 期权买跨式 Long Straddle $2,000 | $1,968.60 | $-31.40 | -1.57% | -1.57% | $4.28 | 0% | $1,800.39 | L0.29xcall671, L0.29xput671 | 0 |

Prices: QQQ 674.4500, NVDA 139.8900, MSFT 463.9400, AMZN 273.0950, META 724.2500, GOOGL 288.2700, AVGO 396.5400, COST 1,056.1520, NFLX 64.4930, LLY 1,350.9000

MaxDD = max drawdown from peak (incl. start); Fees paid = cumulative simulated costs; Gross = target gross exposure. Risk detail: python3 analytics.py. Pure paper simulation. No real orders, no API key. Shorts capped, 1%/yr borrow proxy; options are synthetic Black-Scholes (realized vol, fractional contracts, defined-risk short spreads only, no naked short options). Live shorting gate remains IBKR margin equity >= $2,000 + explicit authorization. Costs deducted. Price-based proxies of public ideas, not the named investors' formulas, no endorsement. Not investment advice.
