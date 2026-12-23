# Lynch Growth Quant 成长投资十派模拟盘

- Updated (UTC): 2026-12-23T21:21:33+00:00 | Runs: 9 | Inception: 2026-12-21T18:36:51.322102+00:00
- 18 strategies paper (long/short $5,000, options $2,000). Leader by return: **4 米勒维尼 Minervini SEPA代理 $5,070.36**

| # | Strategy | Equity | P&L | Return | MaxDD | Fees paid | Gross | Cash | Positions | Trades this run |
|---|---|---|---|---|---|---|---|---|---|---|
| 1 | 4 米勒维尼 Minervini SEPA代理 | $5,070.36 | $+70.36 | +1.41% | -0.31% | $3.15 | 90% | $496.85 | AMZN +30%, META +30%, LLY +30% | 0 |
| 2 | 5 魏因斯坦 Weinstein 阶段分析 | $5,066.45 | $+66.45 | +1.33% | -0.29% | $2.97 | 85% | $747.53 | AMZN +28%, META +28%, LLY +28% | 0 |
| 3 | 2 费雪 Fisher 优质成长 | $5,065.50 | $+65.50 | +1.31% | -0.09% | $3.15 | 90% | $496.85 | AMZN +18%, META +18%, AVGO +18%, COST +18%, LLY +18% | 0 |
| 4 | 3 欧奈尔 O'Neil CANSLIM代理 | $5,061.74 | $+61.74 | +1.23% | -0.64% | $6.25 | 95% | $248.96 | AMZN +32%, META +32%, AVGO +32% | 0 |
| 5 | 1 彼得·林奇 Lynch GARP代理 | $5,056.31 | $+56.31 | +1.13% | -1.28% | $6.24 | 95% | $252.45 | AMZN +32%, META +32%, AVGO +32% | 1 |
| 6 | 8 埃尔德 Elder 三重滤网代理 | $5,049.04 | $+49.04 | +0.98% | -0.69% | $13.56 | 85% | $757.34 | QQQ +21%, AMZN +21%, META +21%, NFLX +21% | 2 |
| 7 | 9 威科夫 Wyckoff 吸筹代理 | $5,043.99 | $+43.99 | +0.88% | -1.28% | $6.80 | 85% | $749.58 | AMZN +28%, META +28%, AVGO +28% | 0 |
| 8 | 15 期权卖Put价差 Short Put Spread $2,000 | $2,004.77 | $+4.77 | +0.24% | -0.06% | $1.25 | 0% | $2,035.17 | S0.40xput638, L0.40xput604 | 0 |
| 9 | 11 做空动量多空 成长股 Short Momentum L/S | $5,008.55 | $+8.55 | +0.17% | -0.06% | $3.15 | 90% | $4,996.84 | META +15%, GOOGL -15%, AVGO +15%, COST -15%, NFLX +15%, LLY -15% | 0 |
| 10 | 14 期权买Put做空方向 Options Long Put $2,000 | $2,000.00 | $+0.00 | +0.00% | 0.00% | $0.00 | 0% | $2,000.00 | cash | 0 |
| 11 | 10 德鲁肯米勒 Druckenmiller 成长动量 | $4,996.00 | $-4.00 | -0.08% | -1.61% | $14.35 | 95% | $222.36 | META +32%, AVGO +32%, NFLX +32% | 0 |
| 12 | 17 期权铁鹰卖方 Iron Condor $2,000 | $1,997.82 | $-2.18 | -0.11% | -0.13% | $2.56 | 0% | $2,073.41 | S0.40xput638, L0.40xput604, S0.40xcall705, L0.40xcall738 | 0 |
| 13 | 13 期权买Call趋势 Options Long Call $2,000 | $1,996.94 | $-3.06 | -0.15% | -0.15% | $3.06 | 0% | $1,857.01 | L0.40xcall677 | 1 |
| 14 | 18 期权买跨式 Long Straddle $2,000 | $1,995.92 | $-4.08 | -0.20% | -0.21% | $4.28 | 0% | $1,800.39 | L0.29xcall671, L0.29xput671 | 0 |
| 15 | 6 达瓦斯 Darvas 箱体 | $4,985.12 | $-14.88 | -0.30% | -1.11% | $9.75 | 70% | $1,474.61 | AMZN +35%, META +35% | 1 |
| 16 | 16 期权卖Call价差做空 Short Call Spread $2,000 | $1,993.05 | $-6.95 | -0.35% | -0.35% | $1.31 | 0% | $2,038.24 | S0.40xcall705, L0.40xcall738 | 0 |
| 17 | 12 做空趋势多空 成长股 Short Trend L/S | $4,974.27 | $-25.73 | -0.51% | -0.51% | $3.15 | 90% | $5,896.83 | QQQ -9%, NVDA -9%, MSFT -9%, AMZN +9%, META -9%, GOOGL -9%, AVGO +9%, COST +9%, NFLX -9%, LLY +9% | 0 |
| 18 | 7 利弗莫尔 Livermore 突破 | $4,970.95 | $-29.05 | -0.58% | -1.54% | $8.50 | 35% | $3,230.69 | AMZN +35% | 1 |

Prices: QQQ 677.2600, NVDA 140.8100, MSFT 460.2100, AMZN 273.2400, META 730.2200, GOOGL 289.4200, AVGO 399.6500, COST 1,046.5700, NFLX 64.7500, LLY 1,329.2300

MaxDD = max drawdown from peak (incl. start); Fees paid = cumulative simulated costs; Gross = target gross exposure. Risk detail: python3 analytics.py. Pure paper simulation. No real orders, no API key. Shorts capped, 1%/yr borrow proxy; options are synthetic Black-Scholes (realized vol, fractional contracts, defined-risk short spreads only, no naked short options). Live shorting gate remains IBKR margin equity >= $2,000 + explicit authorization. Costs deducted. Price-based proxies of public ideas, not the named investors' formulas, no endorsement. Not investment advice.
