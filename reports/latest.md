# Lynch Growth Quant 成长投资十派模拟盘

- Updated (UTC): 2026-12-29T00:43:59+00:00 | Runs: 30 | Inception: 2026-12-21T18:36:51.322102+00:00
- 18 strategies paper (long/short $5,000, options $2,000). Leader by return: **2 费雪 Fisher 优质成长 $5,094.43**

| # | Strategy | Equity | P&L | Return | MaxDD | Fees paid | Gross | Cash | Positions | Trades this run |
|---|---|---|---|---|---|---|---|---|---|---|
| 1 | 2 费雪 Fisher 优质成长 | $5,094.43 | $+94.43 | +1.89% | -0.39% | $3.15 | 90% | $496.85 | AMZN +18%, META +18%, AVGO +18%, COST +18%, LLY +18% | 0 |
| 2 | 4 米勒维尼 Minervini SEPA代理 | $5,092.13 | $+92.13 | +1.84% | -0.61% | $3.15 | 90% | $496.85 | AMZN +30%, META +30%, LLY +30% | 0 |
| 3 | 5 魏因斯坦 Weinstein 阶段分析 | $5,087.00 | $+87.00 | +1.74% | -0.58% | $2.97 | 85% | $747.53 | AMZN +28%, META +28%, LLY +28% | 0 |
| 4 | 3 欧奈尔 O'Neil CANSLIM代理 | $5,060.78 | $+60.78 | +1.22% | -1.01% | $12.32 | 95% | $250.95 | AMZN +32%, META +32%, AVGO +32% | 4 |
| 5 | 9 威科夫 Wyckoff 吸筹代理 | $5,057.14 | $+57.14 | +1.14% | -1.28% | $9.73 | 85% | $757.81 | AMZN +28%, META +28%, AVGO +28% | 3 |
| 6 | 1 彼得·林奇 Lynch GARP代理 | $5,033.88 | $+33.88 | +0.68% | -1.28% | $16.09 | 95% | $218.44 | AMZN +32%, META +32%, AVGO +32% | 2 |
| 7 | 15 期权卖Put价差 Short Put Spread $2,000 | $2,013.33 | $+13.33 | +0.67% | -0.15% | $1.25 | 0% | $2,035.17 | S0.40xput638, L0.40xput604 | 0 |
| 8 | 17 期权铁鹰卖方 Iron Condor $2,000 | $2,011.64 | $+11.64 | +0.58% | -0.16% | $2.56 | 0% | $2,073.41 | S0.40xput638, L0.40xput604, S0.40xcall705, L0.40xcall738 | 0 |
| 9 | 8 埃尔德 Elder 三重滤网代理 | $5,026.84 | $+26.84 | +0.54% | -1.11% | $29.51 | 85% | $748.61 | QQQ +21%, AMZN +21%, META +21%, NFLX +21% | 0 |
| 10 | 10 德鲁肯米勒 Druckenmiller 成长动量 | $5,017.22 | $+17.22 | +0.34% | -1.61% | $21.03 | 95% | $215.52 | AMZN +32%, META +32%, AVGO +32% | 0 |
| 11 | 14 期权买Put做空方向 Options Long Put $2,000 | $2,000.00 | $+0.00 | +0.00% | 0.00% | $0.00 | 0% | $2,000.00 | cash | 0 |
| 12 | 16 期权卖Call价差做空 Short Call Spread $2,000 | $1,998.31 | $-1.69 | -0.08% | -0.58% | $1.31 | 0% | $2,038.24 | S0.40xcall705, L0.40xcall738 | 0 |
| 13 | 11 做空动量多空 成长股 Short Momentum L/S | $4,987.31 | $-12.69 | -0.25% | -0.80% | $11.55 | 90% | $4,974.89 | AMZN +15%, META +15%, GOOGL -15%, AVGO +15%, COST -15%, LLY -15% | 2 |
| 14 | 12 做空趋势多空 成长股 Short Trend L/S | $4,979.62 | $-20.38 | -0.41% | -0.73% | $3.78 | 90% | $4,995.60 | QQQ -9%, NVDA -9%, MSFT -9%, AMZN +9%, META +9%, GOOGL -9%, AVGO +9%, COST +9%, NFLX -9%, LLY +9% | 0 |
| 15 | 7 利弗莫尔 Livermore 突破 | $4,967.59 | $-32.41 | -0.65% | -1.54% | $10.94 | 35% | $3,228.51 | AVGO +35% | 1 |
| 16 | 13 期权买Call趋势 Options Long Call $2,000 | $1,979.63 | $-20.37 | -1.02% | -1.97% | $9.10 | 0% | $1,857.90 | L0.39xcall677 | 0 |
| 17 | 6 达瓦斯 Darvas 箱体 | $4,941.75 | $-58.25 | -1.17% | -1.46% | $18.28 | 35% | $3,211.71 | AVGO +35% | 1 |
| 18 | 18 期权买跨式 Long Straddle $2,000 | $1,968.70 | $-31.30 | -1.56% | -1.57% | $4.28 | 0% | $1,800.39 | L0.29xcall671, L0.29xput671 | 0 |

Prices: QQQ 678.6700, NVDA 141.8500, MSFT 463.7300, AMZN 274.0400, META 729.1100, GOOGL 290.1600, AVGO 404.1200, COST 1,053.0800, NFLX 64.6000, LLY 1,346.2400

MaxDD = max drawdown from peak (incl. start); Fees paid = cumulative simulated costs; Gross = target gross exposure. Risk detail: python3 analytics.py. Pure paper simulation. No real orders, no API key. Shorts capped, 1%/yr borrow proxy; options are synthetic Black-Scholes (realized vol, fractional contracts, defined-risk short spreads only, no naked short options). Live shorting gate remains IBKR margin equity >= $2,000 + explicit authorization. Costs deducted. Price-based proxies of public ideas, not the named investors' formulas, no endorsement. Not investment advice.
