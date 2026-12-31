# Lynch Growth Quant 成长投资十派模拟盘

- Updated (UTC): 2026-12-31T03:36:40+00:00 | Runs: 38 | Inception: 2026-12-21T18:36:51.322102+00:00
- 18 strategies paper (long/short $5,000, options $2,000). Leader by return: **17 期权铁鹰卖方 Iron Condor $2,000 $2,019.62**

| # | Strategy | Equity | P&L | Return | MaxDD | Fees paid | Gross | Cash | Positions | Trades this run |
|---|---|---|---|---|---|---|---|---|---|---|
| 1 | 17 期权铁鹰卖方 Iron Condor $2,000 | $2,019.62 | $+19.62 | +0.98% | -0.16% | $2.56 | 0% | $2,073.41 | S0.40xput638, L0.40xput604, S0.40xcall705, L0.40xcall738 | 0 |
| 2 | 2 费雪 Fisher 优质成长 | $5,028.06 | $+28.06 | +0.56% | -1.30% | $4.41 | 90% | $506.51 | AMZN +22%, META +22%, COST +22%, LLY +22% | 0 |
| 3 | 16 期权卖Call价差做空 Short Call Spread $2,000 | $2,010.89 | $+10.89 | +0.54% | -0.58% | $1.31 | 0% | $2,038.24 | S0.40xcall705, L0.40xcall738 | 0 |
| 4 | 4 米勒维尼 Minervini SEPA代理 | $5,022.19 | $+22.19 | +0.44% | -1.78% | $3.15 | 90% | $496.85 | AMZN +30%, META +30%, LLY +30% | 0 |
| 5 | 15 期权卖Put价差 Short Put Spread $2,000 | $2,008.74 | $+8.74 | +0.44% | -0.25% | $1.25 | 0% | $2,035.17 | S0.40xput638, L0.40xput604 | 0 |
| 6 | 5 魏因斯坦 Weinstein 阶段分析 | $5,020.96 | $+20.96 | +0.42% | -1.68% | $2.97 | 85% | $747.53 | AMZN +28%, META +28%, LLY +28% | 0 |
| 7 | 12 做空趋势多空 成长股 Short Trend L/S | $5,000.85 | $+0.85 | +0.02% | -0.73% | $3.78 | 90% | $4,995.46 | QQQ -9%, NVDA -9%, MSFT -9%, AMZN +9%, META +9%, GOOGL -9%, AVGO +9%, COST +9%, NFLX -9%, LLY +9% | 0 |
| 8 | 14 期权买Put做空方向 Options Long Put $2,000 | $1,997.07 | $-2.93 | -0.15% | -0.15% | $2.58 | 0% | $1,881.65 | L0.40xput670 | 0 |
| 9 | 9 威科夫 Wyckoff 吸筹代理 | $4,987.07 | $-12.93 | -0.26% | -1.53% | $11.20 | 70% | $1,504.92 | AMZN +35%, AVGO +35% | 0 |
| 10 | 7 利弗莫尔 Livermore 突破 | $4,963.11 | $-36.89 | -0.74% | -1.54% | $12.15 | 0% | $4,963.11 | cash | 0 |
| 11 | 1 彼得·林奇 Lynch GARP代理 | $4,955.64 | $-44.36 | -0.89% | -2.04% | $19.87 | 70% | $1,490.94 | AMZN +35%, AVGO +35% | 0 |
| 12 | 3 欧奈尔 O'Neil CANSLIM代理 | $4,955.25 | $-44.75 | -0.89% | -2.50% | $15.65 | 95% | $246.53 | AMZN +32%, META +32%, AVGO +32% | 0 |
| 13 | 11 做空动量多空 成长股 Short Momentum L/S | $4,952.21 | $-47.79 | -0.96% | -1.12% | $13.65 | 90% | $4,964.20 | AMZN +15%, META +15%, GOOGL -15%, AVGO +15%, COST -15%, LLY -15% | 0 |
| 14 | 6 达瓦斯 Darvas 箱体 | $4,937.28 | $-62.72 | -1.25% | -1.55% | $19.49 | 0% | $4,937.28 | cash | 0 |
| 15 | 8 埃尔德 Elder 三重滤网代理 | $4,929.04 | $-70.96 | -1.42% | -2.66% | $31.00 | 85% | $738.59 | AMZN +28%, META +28%, NFLX +28% | 0 |
| 16 | 10 德鲁肯米勒 Druckenmiller 成长动量 | $4,910.35 | $-89.65 | -1.79% | -2.27% | $21.03 | 95% | $215.52 | AMZN +32%, META +32%, AVGO +32% | 0 |
| 17 | 18 期权买跨式 Long Straddle $2,000 | $1,953.84 | $-46.16 | -2.31% | -2.31% | $4.28 | 0% | $1,800.39 | L0.29xcall671, L0.29xput671 | 0 |
| 18 | 13 期权买Call趋势 Options Long Call $2,000 | $1,944.41 | $-55.59 | -2.78% | -3.18% | $11.12 | 0% | $1,944.41 | cash | 0 |

Prices: QQQ 669.6300, NVDA 136.6700, MSFT 462.1700, AMZN 271.8400, META 705.1900, GOOGL 282.0500, AVGO 393.6900, COST 1,053.8300, NFLX 62.2800, LLY 1,339.2500

MaxDD = max drawdown from peak (incl. start); Fees paid = cumulative simulated costs; Gross = target gross exposure. Risk detail: python3 analytics.py. Pure paper simulation. No real orders, no API key. Shorts capped, 1%/yr borrow proxy; options are synthetic Black-Scholes (realized vol, fractional contracts, defined-risk short spreads only, no naked short options). Live shorting gate remains IBKR margin equity >= $2,000 + explicit authorization. Costs deducted. Price-based proxies of public ideas, not the named investors' formulas, no endorsement. Not investment advice.
