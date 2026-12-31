# Lynch Growth Quant 成长投资十派模拟盘

- Updated (UTC): 2026-12-31T19:03:28+00:00 | Runs: 40 | Inception: 2026-12-21T18:36:51.322102+00:00
- 18 strategies paper (long/short $5,000, options $2,000). Leader by return: **14 期权买Put做空方向 Options Long Put $2,000 $2,028.20**

| # | Strategy | Equity | P&L | Return | MaxDD | Fees paid | Gross | Cash | Positions | Trades this run |
|---|---|---|---|---|---|---|---|---|---|---|
| 1 | 14 期权买Put做空方向 Options Long Put $2,000 | $2,028.20 | $+28.20 | +1.41% | -0.18% | $2.58 | 0% | $1,881.65 | L0.40xput670 | 0 |
| 2 | 16 期权卖Call价差做空 Short Call Spread $2,000 | $2,019.41 | $+19.41 | +0.97% | -0.58% | $1.31 | 0% | $2,038.24 | S0.40xcall705, L0.40xcall738 | 0 |
| 3 | 17 期权铁鹰卖方 Iron Condor $2,000 | $2,017.39 | $+17.39 | +0.87% | -0.16% | $2.56 | 0% | $2,073.41 | S0.40xput638, L0.40xput604, S0.40xcall705, L0.40xcall738 | 0 |
| 4 | 12 做空趋势多空 成长股 Short Trend L/S | $5,004.75 | $+4.75 | +0.09% | -0.73% | $3.78 | 90% | $4,995.43 | QQQ -9%, NVDA -9%, MSFT -9%, AMZN +9%, META +9%, GOOGL -9%, AVGO +9%, COST +9%, NFLX -9%, LLY +9% | 0 |
| 5 | 15 期权卖Put价差 Short Put Spread $2,000 | $1,997.99 | $-2.01 | -0.10% | -0.77% | $1.25 | 0% | $2,035.17 | S0.40xput638, L0.40xput604 | 0 |
| 6 | 2 费雪 Fisher 优质成长 | $4,982.45 | $-17.55 | -0.35% | -2.20% | $5.66 | 90% | $497.12 | AMZN +18%, META +18%, AVGO +18%, COST +18%, LLY +18% | 5 |
| 7 | 5 魏因斯坦 Weinstein 阶段分析 | $4,972.24 | $-27.76 | -0.56% | -2.64% | $2.97 | 85% | $747.53 | AMZN +28%, META +28%, LLY +28% | 0 |
| 8 | 4 米勒维尼 Minervini SEPA代理 | $4,970.61 | $-29.39 | -0.59% | -2.79% | $3.15 | 90% | $496.85 | AMZN +30%, META +30%, LLY +30% | 0 |
| 9 | 7 利弗莫尔 Livermore 突破 | $4,963.11 | $-36.89 | -0.74% | -1.54% | $12.15 | 0% | $4,963.11 | cash | 0 |
| 10 | 11 做空动量多空 成长股 Short Momentum L/S | $4,939.65 | $-60.35 | -1.21% | -1.38% | $14.68 | 90% | $4,955.29 | META +15%, GOOGL -15%, AVGO +15%, COST -15%, NFLX +15%, LLY -15% | 2 |
| 11 | 6 达瓦斯 Darvas 箱体 | $4,937.28 | $-62.72 | -1.25% | -1.55% | $19.49 | 0% | $4,937.28 | cash | 0 |
| 12 | 9 威科夫 Wyckoff 吸筹代理 | $4,936.55 | $-63.45 | -1.27% | -2.53% | $11.20 | 70% | $1,504.92 | AMZN +35%, AVGO +35% | 0 |
| 13 | 1 彼得·林奇 Lynch GARP代理 | $4,905.35 | $-94.65 | -1.89% | -3.03% | $19.87 | 70% | $1,490.94 | AMZN +35%, AVGO +35% | 0 |
| 14 | 18 期权买跨式 Long Straddle $2,000 | $1,956.77 | $-43.23 | -2.16% | -2.36% | $4.28 | 0% | $1,800.39 | L0.29xcall671, L0.29xput671 | 0 |
| 15 | 3 欧奈尔 O'Neil CANSLIM代理 | $4,890.60 | $-109.40 | -2.19% | -3.77% | $15.65 | 95% | $246.53 | AMZN +32%, META +32%, AVGO +32% | 0 |
| 16 | 8 埃尔德 Elder 三重滤网代理 | $4,884.49 | $-115.51 | -2.31% | -3.54% | $32.42 | 70% | $1,464.35 | META +35%, NFLX +35% | 3 |
| 17 | 13 期权买Call趋势 Options Long Call $2,000 | $1,944.41 | $-55.59 | -2.78% | -3.18% | $11.12 | 0% | $1,944.41 | cash | 0 |
| 18 | 10 德鲁肯米勒 Druckenmiller 成长动量 | $4,843.65 | $-156.35 | -3.13% | -3.60% | $23.19 | 95% | $234.22 | META +32%, AVGO +32%, NFLX +32% | 2 |

Prices: QQQ 659.6200, NVDA 134.2700, MSFT 455.1400, AMZN 268.5900, META 696.6050, GOOGL 279.1070, AVGO 386.9700, COST 1,048.5000, NFLX 61.8600, LLY 1,325.7000

MaxDD = max drawdown from peak (incl. start); Fees paid = cumulative simulated costs; Gross = target gross exposure. Risk detail: python3 analytics.py. Pure paper simulation. No real orders, no API key. Shorts capped, 1%/yr borrow proxy; options are synthetic Black-Scholes (realized vol, fractional contracts, defined-risk short spreads only, no naked short options). Live shorting gate remains IBKR margin equity >= $2,000 + explicit authorization. Costs deducted. Price-based proxies of public ideas, not the named investors' formulas, no endorsement. Not investment advice.
