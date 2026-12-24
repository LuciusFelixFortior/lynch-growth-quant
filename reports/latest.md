# Lynch Growth Quant 成长投资十派模拟盘

- Updated (UTC): 2026-12-24T07:55:55+00:00 | Runs: 11 | Inception: 2026-12-21T18:36:51.322102+00:00
- 18 strategies paper (long/short $5,000, options $2,000). Leader by return: **4 米勒维尼 Minervini SEPA代理 $5,070.36**

| # | Strategy | Equity | P&L | Return | MaxDD | Fees paid | Gross | Cash | Positions | Trades this run |
|---|---|---|---|---|---|---|---|---|---|---|
| 1 | 4 米勒维尼 Minervini SEPA代理 | $5,070.36 | $+70.36 | +1.41% | -0.31% | $3.15 | 90% | $496.85 | AMZN +30%, META +30%, LLY +30% | 0 |
| 2 | 5 魏因斯坦 Weinstein 阶段分析 | $5,066.45 | $+66.45 | +1.33% | -0.29% | $2.97 | 85% | $747.53 | AMZN +28%, META +28%, LLY +28% | 0 |
| 3 | 2 费雪 Fisher 优质成长 | $5,065.50 | $+65.50 | +1.31% | -0.09% | $3.15 | 90% | $496.85 | AMZN +18%, META +18%, AVGO +18%, COST +18%, LLY +18% | 0 |
| 4 | 3 欧奈尔 O'Neil CANSLIM代理 | $5,059.02 | $+59.02 | +1.18% | -0.64% | $8.98 | 95% | $251.15 | AMZN +32%, META +32%, AVGO +32% | 3 |
| 5 | 1 彼得·林奇 Lynch GARP代理 | $5,054.96 | $+54.96 | +1.10% | -1.28% | $7.59 | 70% | $1,515.54 | AMZN +35%, AVGO +35% | 3 |
| 6 | 8 埃尔德 Elder 三重滤网代理 | $5,046.03 | $+46.03 | +0.92% | -0.69% | $16.57 | 85% | $754.81 | QQQ +21%, AMZN +21%, AVGO +21%, NFLX +21% | 2 |
| 7 | 9 威科夫 Wyckoff 吸筹代理 | $5,043.99 | $+43.99 | +0.88% | -1.28% | $6.80 | 85% | $749.58 | AMZN +28%, META +28%, AVGO +28% | 0 |
| 8 | 15 期权卖Put价差 Short Put Spread $2,000 | $2,005.82 | $+5.82 | +0.29% | -0.06% | $1.25 | 0% | $2,035.17 | S0.40xput638, L0.40xput604 | 0 |
| 9 | 11 做空动量多空 成长股 Short Momentum L/S | $5,008.52 | $+8.52 | +0.17% | -0.06% | $3.15 | 90% | $4,996.81 | META +15%, GOOGL -15%, AVGO +15%, COST -15%, NFLX +15%, LLY -15% | 0 |
| 10 | 14 期权买Put做空方向 Options Long Put $2,000 | $2,000.00 | $+0.00 | +0.00% | 0.00% | $0.00 | 0% | $2,000.00 | cash | 0 |
| 11 | 17 期权铁鹰卖方 Iron Condor $2,000 | $1,999.75 | $-0.25 | -0.01% | -0.16% | $2.56 | 0% | $2,073.41 | S0.40xput638, L0.40xput604, S0.40xcall705, L0.40xcall738 | 0 |
| 12 | 10 德鲁肯米勒 Druckenmiller 成长动量 | $4,996.00 | $-4.00 | -0.08% | -1.61% | $14.35 | 95% | $222.36 | META +32%, AVGO +32%, NFLX +32% | 0 |
| 13 | 16 期权卖Call价差做空 Short Call Spread $2,000 | $1,993.92 | $-6.08 | -0.30% | -0.37% | $1.31 | 0% | $2,038.24 | S0.40xcall705, L0.40xcall738 | 0 |
| 14 | 6 达瓦斯 Darvas 箱体 | $4,983.88 | $-16.12 | -0.32% | -1.11% | $10.98 | 35% | $3,238.66 | AMZN +35% | 1 |
| 15 | 13 期权买Call趋势 Options Long Call $2,000 | $1,992.52 | $-7.48 | -0.37% | -0.37% | $9.10 | 0% | $1,857.90 | L0.39xcall677 | 1 |
| 16 | 18 期权买跨式 Long Straddle $2,000 | $1,991.84 | $-8.16 | -0.41% | -0.41% | $4.28 | 0% | $1,800.39 | L0.29xcall671, L0.29xput671 | 0 |
| 17 | 12 做空趋势多空 成长股 Short Trend L/S | $4,973.61 | $-26.39 | -0.53% | -0.53% | $3.78 | 90% | $4,995.89 | QQQ -9%, NVDA -9%, MSFT -9%, AMZN +9%, META +9%, GOOGL -9%, AVGO +9%, COST +9%, NFLX -9%, LLY +9% | 1 |
| 18 | 7 利弗莫尔 Livermore 突破 | $4,970.95 | $-29.05 | -0.58% | -1.54% | $8.50 | 35% | $3,230.69 | AMZN +35% | 0 |

Prices: QQQ 677.2600, NVDA 140.8100, MSFT 460.2100, AMZN 273.2400, META 730.2200, GOOGL 289.4200, AVGO 399.6500, COST 1,046.5700, NFLX 64.7500, LLY 1,329.2300

MaxDD = max drawdown from peak (incl. start); Fees paid = cumulative simulated costs; Gross = target gross exposure. Risk detail: python3 analytics.py. Pure paper simulation. No real orders, no API key. Shorts capped, 1%/yr borrow proxy; options are synthetic Black-Scholes (realized vol, fractional contracts, defined-risk short spreads only, no naked short options). Live shorting gate remains IBKR margin equity >= $2,000 + explicit authorization. Costs deducted. Price-based proxies of public ideas, not the named investors' formulas, no endorsement. Not investment advice.
