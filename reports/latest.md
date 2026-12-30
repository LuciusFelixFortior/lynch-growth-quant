# Lynch Growth Quant 成长投资十派模拟盘

- Updated (UTC): 2026-12-30T17:34:40+00:00 | Runs: 36 | Inception: 2026-12-21T18:36:51.322102+00:00
- 18 strategies paper (long/short $5,000, options $2,000). Leader by return: **17 期权铁鹰卖方 Iron Condor $2,000 $2,018.93**

| # | Strategy | Equity | P&L | Return | MaxDD | Fees paid | Gross | Cash | Positions | Trades this run |
|---|---|---|---|---|---|---|---|---|---|---|
| 1 | 17 期权铁鹰卖方 Iron Condor $2,000 | $2,018.93 | $+18.93 | +0.95% | -0.16% | $2.56 | 0% | $2,073.41 | S0.40xput638, L0.40xput604, S0.40xcall705, L0.40xcall738 | 0 |
| 2 | 4 米勒维尼 Minervini SEPA代理 | $5,035.61 | $+35.61 | +0.71% | -1.52% | $3.15 | 90% | $496.85 | AMZN +30%, META +30%, LLY +30% | 0 |
| 3 | 2 费雪 Fisher 优质成长 | $5,033.75 | $+33.75 | +0.68% | -1.19% | $4.41 | 90% | $506.51 | AMZN +22%, META +22%, COST +22%, LLY +22% | 0 |
| 4 | 5 魏因斯坦 Weinstein 阶段分析 | $5,033.63 | $+33.63 | +0.67% | -1.44% | $2.97 | 85% | $747.53 | AMZN +28%, META +28%, LLY +28% | 0 |
| 5 | 15 期权卖Put价差 Short Put Spread $2,000 | $2,009.88 | $+9.88 | +0.49% | -0.18% | $1.25 | 0% | $2,035.17 | S0.40xput638, L0.40xput604 | 0 |
| 6 | 16 期权卖Call价差做空 Short Call Spread $2,000 | $2,009.05 | $+9.05 | +0.45% | -0.58% | $1.31 | 0% | $2,038.24 | S0.40xcall705, L0.40xcall738 | 0 |
| 7 | 9 威科夫 Wyckoff 吸筹代理 | $5,004.39 | $+4.39 | +0.09% | -1.28% | $11.20 | 70% | $1,504.92 | AMZN +35%, AVGO +35% | 0 |
| 8 | 14 期权买Put做空方向 Options Long Put $2,000 | $2,000.00 | $+0.00 | +0.00% | 0.00% | $0.00 | 0% | $2,000.00 | cash | 0 |
| 9 | 12 做空趋势多空 成长股 Short Trend L/S | $4,999.18 | $-0.82 | -0.02% | -0.73% | $3.78 | 90% | $4,995.49 | QQQ -9%, NVDA -9%, MSFT -9%, AMZN +9%, META +9%, GOOGL -9%, AVGO +9%, COST +9%, NFLX -9%, LLY +9% | 0 |
| 10 | 1 彼得·林奇 Lynch GARP代理 | $4,972.87 | $-27.13 | -0.54% | -1.70% | $19.87 | 70% | $1,490.94 | AMZN +35%, AVGO +35% | 3 |
| 11 | 3 欧奈尔 O'Neil CANSLIM代理 | $4,971.97 | $-28.03 | -0.56% | -2.17% | $15.65 | 95% | $246.53 | AMZN +32%, META +32%, AVGO +32% | 4 |
| 12 | 7 利弗莫尔 Livermore 突破 | $4,963.11 | $-36.89 | -0.74% | -1.54% | $12.15 | 0% | $4,963.11 | cash | 0 |
| 13 | 11 做空动量多空 成长股 Short Momentum L/S | $4,960.52 | $-39.48 | -0.79% | -0.96% | $13.65 | 90% | $4,964.23 | AMZN +15%, META +15%, GOOGL -15%, AVGO +15%, COST -15%, LLY -15% | 2 |
| 14 | 8 埃尔德 Elder 三重滤网代理 | $4,946.51 | $-53.49 | -1.07% | -2.32% | $29.51 | 85% | $748.61 | QQQ +21%, AMZN +21%, META +21%, NFLX +21% | 0 |
| 15 | 6 达瓦斯 Darvas 箱体 | $4,937.28 | $-62.72 | -1.25% | -1.55% | $19.49 | 0% | $4,937.28 | cash | 0 |
| 16 | 10 德鲁肯米勒 Druckenmiller 成长动量 | $4,927.14 | $-72.86 | -1.46% | -1.94% | $21.03 | 95% | $215.52 | AMZN +32%, META +32%, AVGO +32% | 0 |
| 17 | 18 期权买跨式 Long Straddle $2,000 | $1,955.14 | $-44.86 | -2.24% | -2.24% | $4.28 | 0% | $1,800.39 | L0.29xcall671, L0.29xput671 | 0 |
| 18 | 13 期权买Call趋势 Options Long Call $2,000 | $1,950.88 | $-49.12 | -2.46% | -2.86% | $9.10 | 0% | $1,857.90 | L0.39xcall677 | 0 |

Prices: QQQ 671.1800, NVDA 137.0190, MSFT 462.9400, AMZN 273.1950, META 705.6950, GOOGL 282.0950, AVGO 395.6450, COST 1,049.8750, NFLX 62.7350, LLY 1,343.4070

MaxDD = max drawdown from peak (incl. start); Fees paid = cumulative simulated costs; Gross = target gross exposure. Risk detail: python3 analytics.py. Pure paper simulation. No real orders, no API key. Shorts capped, 1%/yr borrow proxy; options are synthetic Black-Scholes (realized vol, fractional contracts, defined-risk short spreads only, no naked short options). Live shorting gate remains IBKR margin equity >= $2,000 + explicit authorization. Costs deducted. Price-based proxies of public ideas, not the named investors' formulas, no endorsement. Not investment advice.
