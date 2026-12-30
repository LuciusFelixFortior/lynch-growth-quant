# Lynch Growth Quant 成长投资十派模拟盘

- Updated (UTC): 2026-12-30T02:43:14+00:00 | Runs: 34 | Inception: 2026-12-21T18:36:51.322102+00:00
- 18 strategies paper (long/short $5,000, options $2,000). Leader by return: **4 米勒维尼 Minervini SEPA代理 $5,082.04**

| # | Strategy | Equity | P&L | Return | MaxDD | Fees paid | Gross | Cash | Positions | Trades this run |
|---|---|---|---|---|---|---|---|---|---|---|
| 1 | 4 米勒维尼 Minervini SEPA代理 | $5,082.04 | $+82.04 | +1.64% | -0.79% | $3.15 | 90% | $496.85 | AMZN +30%, META +30%, LLY +30% | 0 |
| 2 | 5 魏因斯坦 Weinstein 阶段分析 | $5,077.47 | $+77.47 | +1.55% | -0.75% | $2.97 | 85% | $747.53 | AMZN +28%, META +28%, LLY +28% | 0 |
| 3 | 2 费雪 Fisher 优质成长 | $5,076.40 | $+76.40 | +1.53% | -0.39% | $4.41 | 90% | $506.51 | AMZN +22%, META +22%, COST +22%, LLY +22% | 0 |
| 4 | 17 期权铁鹰卖方 Iron Condor $2,000 | $2,015.08 | $+15.08 | +0.75% | -0.16% | $2.56 | 0% | $2,073.41 | S0.40xput638, L0.40xput604, S0.40xcall705, L0.40xcall738 | 0 |
| 5 | 15 期权卖Put价差 Short Put Spread $2,000 | $2,011.28 | $+11.28 | +0.56% | -0.15% | $1.25 | 0% | $2,035.17 | S0.40xput638, L0.40xput604 | 0 |
| 6 | 9 威科夫 Wyckoff 吸筹代理 | $5,019.80 | $+19.80 | +0.40% | -1.28% | $11.20 | 70% | $1,504.92 | AMZN +35%, AVGO +35% | 0 |
| 7 | 3 欧奈尔 O'Neil CANSLIM代理 | $5,018.98 | $+18.98 | +0.38% | -1.24% | $13.99 | 95% | $249.36 | AMZN +24%, META +24%, AVGO +24%, COST +24% | 0 |
| 8 | 16 期权卖Call价差做空 Short Call Spread $2,000 | $2,003.80 | $+3.80 | +0.19% | -0.58% | $1.31 | 0% | $2,038.24 | S0.40xcall705, L0.40xcall738 | 0 |
| 9 | 14 期权买Put做空方向 Options Long Put $2,000 | $2,000.00 | $+0.00 | +0.00% | 0.00% | $0.00 | 0% | $2,000.00 | cash | 0 |
| 10 | 12 做空趋势多空 成长股 Short Trend L/S | $4,999.59 | $-0.41 | -0.01% | -0.73% | $3.78 | 90% | $4,995.53 | QQQ -9%, NVDA -9%, MSFT -9%, AMZN +9%, META +9%, GOOGL -9%, AVGO +9%, COST +9%, NFLX -9%, LLY +9% | 0 |
| 11 | 1 彼得·林奇 Lynch GARP代理 | $4,998.58 | $-1.42 | -0.03% | -1.28% | $18.55 | 95% | $234.08 | AMZN +32%, AVGO +32%, COST +32% | 0 |
| 12 | 8 埃尔德 Elder 三重滤网代理 | $4,984.14 | $-15.86 | -0.32% | -1.57% | $29.51 | 85% | $748.61 | QQQ +21%, AMZN +21%, META +21%, NFLX +21% | 0 |
| 13 | 10 德鲁肯米勒 Druckenmiller 成长动量 | $4,976.92 | $-23.08 | -0.46% | -1.61% | $21.03 | 95% | $215.52 | AMZN +32%, META +32%, AVGO +32% | 0 |
| 14 | 11 做空动量多空 成长股 Short Momentum L/S | $4,974.03 | $-25.97 | -0.52% | -0.80% | $12.60 | 90% | $4,969.12 | MSFT -15%, AMZN +15%, META +15%, GOOGL -15%, AVGO +15%, LLY -15% | 0 |
| 15 | 7 利弗莫尔 Livermore 突破 | $4,963.11 | $-36.89 | -0.74% | -1.54% | $12.15 | 0% | $4,963.11 | cash | 0 |
| 16 | 6 达瓦斯 Darvas 箱体 | $4,937.28 | $-62.72 | -1.25% | -1.55% | $19.49 | 0% | $4,937.28 | cash | 0 |
| 17 | 13 期权买Call趋势 Options Long Call $2,000 | $1,964.81 | $-35.19 | -1.76% | -2.16% | $9.10 | 0% | $1,857.90 | L0.39xcall677 | 0 |
| 18 | 18 期权买跨式 Long Straddle $2,000 | $1,962.12 | $-37.88 | -1.89% | -1.89% | $4.28 | 0% | $1,800.39 | L0.29xcall671, L0.29xput671 | 0 |

Prices: QQQ 674.7200, NVDA 140.1100, MSFT 461.8400, AMZN 273.9900, META 722.0700, GOOGL 285.5500, AVGO 397.9800, COST 1,056.8300, NFLX 63.0300, LLY 1,350.3900

MaxDD = max drawdown from peak (incl. start); Fees paid = cumulative simulated costs; Gross = target gross exposure. Risk detail: python3 analytics.py. Pure paper simulation. No real orders, no API key. Shorts capped, 1%/yr borrow proxy; options are synthetic Black-Scholes (realized vol, fractional contracts, defined-risk short spreads only, no naked short options). Live shorting gate remains IBKR margin equity >= $2,000 + explicit authorization. Costs deducted. Price-based proxies of public ideas, not the named investors' formulas, no endorsement. Not investment advice.
