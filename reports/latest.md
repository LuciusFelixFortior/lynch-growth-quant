# Lynch Growth Quant 成长投资十派模拟盘

- Updated (UTC): 2026-12-23T16:00:35+00:00 | Runs: 8 | Inception: 2026-12-21T18:36:51.322102+00:00
- 18 strategies paper (long/short $5,000, options $2,000). Leader by return: **4 米勒维尼 Minervini SEPA代理 $5,047.44**

| # | Strategy | Equity | P&L | Return | MaxDD | Fees paid | Gross | Cash | Positions | Trades this run |
|---|---|---|---|---|---|---|---|---|---|---|
| 1 | 4 米勒维尼 Minervini SEPA代理 | $5,047.44 | $+47.44 | +0.95% | -0.31% | $3.15 | 90% | $496.85 | AMZN +30%, META +30%, LLY +30% | 0 |
| 2 | 5 魏因斯坦 Weinstein 阶段分析 | $5,044.80 | $+44.80 | +0.90% | -0.29% | $2.97 | 85% | $747.53 | AMZN +28%, META +28%, LLY +28% | 0 |
| 3 | 2 费雪 Fisher 优质成长 | $5,041.82 | $+41.82 | +0.84% | -0.09% | $3.15 | 90% | $496.85 | AMZN +18%, META +18%, AVGO +18%, COST +18%, LLY +18% | 0 |
| 4 | 8 埃尔德 Elder 三重滤网代理 | $5,018.11 | $+18.11 | +0.36% | -0.69% | $12.05 | 85% | $751.70 | AMZN +21%, META +21%, AVGO +21%, NFLX +21% | 5 |
| 5 | 3 欧奈尔 O'Neil CANSLIM代理 | $5,014.85 | $+14.85 | +0.30% | -0.64% | $6.25 | 95% | $248.96 | AMZN +32%, META +32%, AVGO +32% | 3 |
| 6 | 1 彼得·林奇 Lynch GARP代理 | $5,008.00 | $+8.00 | +0.16% | -1.28% | $6.14 | 95% | $100.69 | AMZN +32%, META +32%, AVGO +32% | 2 |
| 7 | 9 威科夫 Wyckoff 吸筹代理 | $5,002.16 | $+2.16 | +0.04% | -1.28% | $6.80 | 85% | $749.58 | AMZN +28%, META +28%, AVGO +28% | 3 |
| 8 | 13 期权买Call趋势 Options Long Call $2,000 | $2,000.00 | $+0.00 | +0.00% | 0.00% | $0.00 | 0% | $2,000.00 | cash | 0 |
| 9 | 14 期权买Put做空方向 Options Long Put $2,000 | $2,000.00 | $+0.00 | +0.00% | 0.00% | $0.00 | 0% | $2,000.00 | cash | 0 |
| 10 | 15 期权卖Put价差 Short Put Spread $2,000 | $1,998.75 | $-1.25 | -0.06% | -0.06% | $1.25 | 0% | $2,035.17 | S0.40xput638, L0.40xput604 | 2 |
| 11 | 12 做空趋势多空 成长股 Short Trend L/S | $4,996.85 | $-3.15 | -0.06% | -0.06% | $3.15 | 90% | $5,896.85 | QQQ -9%, NVDA -9%, MSFT -9%, AMZN +9%, META -9%, GOOGL -9%, AVGO +9%, COST +9%, NFLX -9%, LLY +9% | 10 |
| 12 | 11 做空动量多空 成长股 Short Momentum L/S | $4,996.85 | $-3.15 | -0.06% | -0.06% | $3.15 | 90% | $4,996.85 | META +15%, GOOGL -15%, AVGO +15%, COST -15%, NFLX +15%, LLY -15% | 6 |
| 13 | 16 期权卖Call价差做空 Short Call Spread $2,000 | $1,998.69 | $-1.31 | -0.07% | -0.07% | $1.31 | 0% | $2,038.24 | S0.40xcall705, L0.40xcall738 | 2 |
| 14 | 17 期权铁鹰卖方 Iron Condor $2,000 | $1,997.44 | $-2.56 | -0.13% | -0.13% | $2.56 | 0% | $2,073.41 | S0.40xput638, L0.40xput604, S0.40xcall705, L0.40xcall738 | 4 |
| 15 | 18 期权买跨式 Long Straddle $2,000 | $1,995.72 | $-4.28 | -0.21% | -0.21% | $4.28 | 0% | $1,800.39 | L0.29xcall671, L0.29xput671 | 2 |
| 16 | 6 达瓦斯 Darvas 箱体 | $4,976.21 | $-23.79 | -0.48% | -1.11% | $8.53 | 35% | $3,221.05 | META +35% | 1 |
| 17 | 7 利弗莫尔 Livermore 突破 | $4,972.17 | $-27.83 | -0.56% | -1.54% | $7.28 | 0% | $4,972.17 | cash | 1 |
| 18 | 10 德鲁肯米勒 Druckenmiller 成长动量 | $4,964.99 | $-35.01 | -0.70% | -1.61% | $14.35 | 95% | $222.36 | META +32%, AVGO +32%, NFLX +32% | 2 |

Prices: QQQ 671.1050, NVDA 135.6800, MSFT 455.7500, AMZN 270.3150, META 726.0300, GOOGL 287.3500, AVGO 394.5520, COST 1,048.5000, NFLX 64.6920, LLY 1,331.0850

MaxDD = max drawdown from peak (incl. start); Fees paid = cumulative simulated costs; Gross = target gross exposure. Risk detail: python3 analytics.py. Pure paper simulation. No real orders, no API key. Shorts capped, 1%/yr borrow proxy; options are synthetic Black-Scholes (realized vol, fractional contracts, defined-risk short spreads only, no naked short options). Live shorting gate remains IBKR margin equity >= $2,000 + explicit authorization. Costs deducted. Price-based proxies of public ideas, not the named investors' formulas, no endorsement. Not investment advice.
