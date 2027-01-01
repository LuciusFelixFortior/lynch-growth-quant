# Lynch Growth Quant 成长投资十派模拟盘

- Updated (UTC): 2027-01-01T22:16:52+00:00 | Runs: 44 | Inception: 2026-12-21T18:36:51.322102+00:00
- 18 strategies paper (long/short $5,000, options $2,000). Leader by return: **17 期权铁鹰卖方 Iron Condor $2,000 $2,021.66**

| # | Strategy | Equity | P&L | Return | MaxDD | Fees paid | Gross | Cash | Positions | Trades this run |
|---|---|---|---|---|---|---|---|---|---|---|
| 1 | 17 期权铁鹰卖方 Iron Condor $2,000 | $2,021.66 | $+21.66 | +1.08% | -0.16% | $2.56 | 0% | $2,073.41 | S0.40xput638, L0.40xput604, S0.40xcall705, L0.40xcall738 | 0 |
| 2 | 16 期权卖Call价差做空 Short Call Spread $2,000 | $2,018.69 | $+18.69 | +0.93% | -0.58% | $1.31 | 0% | $2,038.24 | S0.40xcall705, L0.40xcall738 | 0 |
| 3 | 14 期权买Put做空方向 Options Long Put $2,000 | $2,015.73 | $+15.73 | +0.79% | -0.61% | $2.58 | 0% | $1,881.65 | L0.40xput670 | 0 |
| 4 | 15 期权卖Put价差 Short Put Spread $2,000 | $2,002.97 | $+2.97 | +0.15% | -0.77% | $1.25 | 0% | $2,035.17 | S0.40xput638, L0.40xput604 | 0 |
| 5 | 12 做空趋势多空 成长股 Short Trend L/S | $4,999.80 | $-0.20 | -0.00% | -0.73% | $3.78 | 90% | $4,995.36 | QQQ -9%, NVDA -9%, MSFT -9%, AMZN +9%, META +9%, GOOGL -9%, AVGO +9%, COST +9%, NFLX -9%, LLY +9% | 0 |
| 6 | 2 费雪 Fisher 优质成长 | $4,998.51 | $-1.49 | -0.03% | -2.20% | $5.66 | 90% | $497.12 | AMZN +18%, META +18%, AVGO +18%, COST +18%, LLY +18% | 0 |
| 7 | 5 魏因斯坦 Weinstein 阶段分析 | $4,993.69 | $-6.31 | -0.13% | -2.64% | $2.97 | 85% | $747.53 | AMZN +28%, META +28%, LLY +28% | 0 |
| 8 | 4 米勒维尼 Minervini SEPA代理 | $4,993.32 | $-6.68 | -0.13% | -2.79% | $3.15 | 90% | $496.85 | AMZN +30%, META +30%, LLY +30% | 0 |
| 9 | 7 利弗莫尔 Livermore 突破 | $4,963.11 | $-36.89 | -0.74% | -1.54% | $12.15 | 0% | $4,963.11 | cash | 0 |
| 10 | 9 威科夫 Wyckoff 吸筹代理 | $4,945.19 | $-54.81 | -1.10% | -2.53% | $11.20 | 70% | $1,504.92 | AMZN +35%, AVGO +35% | 0 |
| 11 | 11 做空动量多空 成长股 Short Momentum L/S | $4,943.68 | $-56.32 | -1.13% | -1.38% | $14.68 | 90% | $4,955.22 | META +15%, GOOGL -15%, AVGO +15%, COST -15%, NFLX +15%, LLY -15% | 0 |
| 12 | 6 达瓦斯 Darvas 箱体 | $4,937.28 | $-62.72 | -1.25% | -1.55% | $19.49 | 0% | $4,937.28 | cash | 0 |
| 13 | 1 彼得·林奇 Lynch GARP代理 | $4,913.94 | $-86.06 | -1.72% | -3.03% | $19.87 | 70% | $1,490.94 | AMZN +35%, AVGO +35% | 0 |
| 14 | 8 埃尔德 Elder 三重滤网代理 | $4,913.78 | $-86.22 | -1.72% | -3.54% | $32.42 | 70% | $1,464.35 | META +35%, NFLX +35% | 0 |
| 15 | 3 欧奈尔 O'Neil CANSLIM代理 | $4,912.93 | $-87.07 | -1.74% | -3.77% | $15.65 | 95% | $246.53 | AMZN +32%, META +32%, AVGO +32% | 0 |
| 16 | 18 期权买跨式 Long Straddle $2,000 | $1,949.94 | $-50.06 | -2.50% | -2.50% | $4.28 | 0% | $1,800.39 | L0.29xcall671, L0.29xput671 | 0 |
| 17 | 10 德鲁肯米勒 Druckenmiller 成长动量 | $4,869.35 | $-130.65 | -2.61% | -3.60% | $23.19 | 95% | $234.22 | META +32%, AVGO +32%, NFLX +32% | 0 |
| 18 | 13 期权买Call趋势 Options Long Call $2,000 | $1,944.41 | $-55.59 | -2.78% | -3.18% | $11.12 | 0% | $1,944.41 | cash | 0 |

Prices: QQQ 662.5200, NVDA 134.8500, MSFT 457.3100, AMZN 270.0200, META 703.1300, GOOGL 281.2500, AVGO 386.8500, COST 1,051.3700, NFLX 62.3400, LLY 1,326.7300

MaxDD = max drawdown from peak (incl. start); Fees paid = cumulative simulated costs; Gross = target gross exposure. Risk detail: python3 analytics.py. Pure paper simulation. No real orders, no API key. Shorts capped, 1%/yr borrow proxy; options are synthetic Black-Scholes (realized vol, fractional contracts, defined-risk short spreads only, no naked short options). Live shorting gate remains IBKR margin equity >= $2,000 + explicit authorization. Costs deducted. Price-based proxies of public ideas, not the named investors' formulas, no endorsement. Not investment advice.
