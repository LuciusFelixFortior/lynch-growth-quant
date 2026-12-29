# Lynch Growth Quant 成长投资十派模拟盘

- Updated (UTC): 2026-12-29T15:59:38+00:00 | Runs: 32 | Inception: 2026-12-21T18:36:51.322102+00:00
- 18 strategies paper (long/short $5,000, options $2,000). Leader by return: **2 费雪 Fisher 优质成长 $5,081.27**

| # | Strategy | Equity | P&L | Return | MaxDD | Fees paid | Gross | Cash | Positions | Trades this run |
|---|---|---|---|---|---|---|---|---|---|---|
| 1 | 2 费雪 Fisher 优质成长 | $5,081.27 | $+81.27 | +1.63% | -0.39% | $3.15 | 90% | $496.85 | AMZN +18%, META +18%, AVGO +18%, COST +18%, LLY +18% | 0 |
| 2 | 4 米勒维尼 Minervini SEPA代理 | $5,073.01 | $+73.01 | +1.46% | -0.79% | $3.15 | 90% | $496.85 | AMZN +30%, META +30%, LLY +30% | 0 |
| 3 | 5 魏因斯坦 Weinstein 阶段分析 | $5,068.94 | $+68.94 | +1.38% | -0.75% | $2.97 | 85% | $747.53 | AMZN +28%, META +28%, LLY +28% | 0 |
| 4 | 3 欧奈尔 O'Neil CANSLIM代理 | $5,040.68 | $+40.68 | +0.81% | -1.01% | $12.32 | 95% | $250.95 | AMZN +32%, META +32%, AVGO +32% | 0 |
| 5 | 9 威科夫 Wyckoff 吸筹代理 | $5,039.17 | $+39.17 | +0.78% | -1.28% | $9.73 | 85% | $757.81 | AMZN +28%, META +28%, AVGO +28% | 0 |
| 6 | 17 期权铁鹰卖方 Iron Condor $2,000 | $2,013.67 | $+13.67 | +0.68% | -0.16% | $2.56 | 0% | $2,073.41 | S0.40xput638, L0.40xput604, S0.40xcall705, L0.40xcall738 | 0 |
| 7 | 15 期权卖Put价差 Short Put Spread $2,000 | $2,013.48 | $+13.48 | +0.67% | -0.15% | $1.25 | 0% | $2,035.17 | S0.40xput638, L0.40xput604 | 0 |
| 8 | 1 彼得·林奇 Lynch GARP代理 | $5,012.60 | $+12.60 | +0.25% | -1.28% | $17.32 | 70% | $1,638.54 | AMZN +35%, AVGO +35% | 2 |
| 9 | 16 期权卖Call价差做空 Short Call Spread $2,000 | $2,000.19 | $+0.19 | +0.01% | -0.58% | $1.31 | 0% | $2,038.24 | S0.40xcall705, L0.40xcall738 | 0 |
| 10 | 14 期权买Put做空方向 Options Long Put $2,000 | $2,000.00 | $+0.00 | +0.00% | 0.00% | $0.00 | 0% | $2,000.00 | cash | 0 |
| 11 | 8 埃尔德 Elder 三重滤网代理 | $4,999.06 | $-0.94 | -0.02% | -1.28% | $29.51 | 85% | $748.61 | QQQ +21%, AMZN +21%, META +21%, NFLX +21% | 0 |
| 12 | 10 德鲁肯米勒 Druckenmiller 成长动量 | $4,997.22 | $-2.78 | -0.06% | -1.61% | $21.03 | 95% | $215.52 | AMZN +32%, META +32%, AVGO +32% | 0 |
| 13 | 12 做空趋势多空 成长股 Short Trend L/S | $4,991.62 | $-8.38 | -0.17% | -0.73% | $3.78 | 90% | $4,995.56 | QQQ -9%, NVDA -9%, MSFT -9%, AMZN +9%, META +9%, GOOGL -9%, AVGO +9%, COST +9%, NFLX -9%, LLY +9% | 0 |
| 14 | 11 做空动量多空 成长股 Short Momentum L/S | $4,990.93 | $-9.07 | -0.18% | -0.80% | $11.55 | 90% | $4,974.85 | AMZN +15%, META +15%, GOOGL -15%, AVGO +15%, COST -15%, LLY -15% | 0 |
| 15 | 7 利弗莫尔 Livermore 突破 | $4,963.11 | $-36.89 | -0.74% | -1.54% | $12.15 | 0% | $4,963.11 | cash | 1 |
| 16 | 6 达瓦斯 Darvas 箱体 | $4,937.28 | $-62.72 | -1.25% | -1.55% | $19.49 | 0% | $4,937.28 | cash | 1 |
| 17 | 13 期权买Call趋势 Options Long Call $2,000 | $1,974.60 | $-25.40 | -1.27% | -1.97% | $9.10 | 0% | $1,857.90 | L0.39xcall677 | 0 |
| 18 | 18 期权买跨式 Long Straddle $2,000 | $1,964.91 | $-35.09 | -1.75% | -1.75% | $4.28 | 0% | $1,800.39 | L0.29xcall671, L0.29xput671 | 0 |

Prices: QQQ 677.7600, NVDA 141.2700, MSFT 461.0750, AMZN 272.6200, META 725.1200, GOOGL 285.6300, AVGO 403.3600, COST 1,053.1250, NFLX 63.6950, LLY 1,343.7200

MaxDD = max drawdown from peak (incl. start); Fees paid = cumulative simulated costs; Gross = target gross exposure. Risk detail: python3 analytics.py. Pure paper simulation. No real orders, no API key. Shorts capped, 1%/yr borrow proxy; options are synthetic Black-Scholes (realized vol, fractional contracts, defined-risk short spreads only, no naked short options). Live shorting gate remains IBKR margin equity >= $2,000 + explicit authorization. Costs deducted. Price-based proxies of public ideas, not the named investors' formulas, no endorsement. Not investment advice.
