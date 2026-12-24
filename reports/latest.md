# Lynch Growth Quant 成长投资十派模拟盘

- Updated (UTC): 2026-12-24T15:34:18+00:00 | Runs: 12 | Inception: 2026-12-21T18:36:51.322102+00:00
- 18 strategies paper (long/short $5,000, options $2,000). Leader by return: **4 米勒维尼 Minervini SEPA代理 $5,111.65**

| # | Strategy | Equity | P&L | Return | MaxDD | Fees paid | Gross | Cash | Positions | Trades this run |
|---|---|---|---|---|---|---|---|---|---|---|
| 1 | 4 米勒维尼 Minervini SEPA代理 | $5,111.65 | $+111.65 | +2.23% | -0.31% | $3.15 | 90% | $496.85 | AMZN +30%, META +30%, LLY +30% | 0 |
| 2 | 5 魏因斯坦 Weinstein 阶段分析 | $5,105.43 | $+105.43 | +2.11% | -0.29% | $2.97 | 85% | $747.53 | AMZN +28%, META +28%, LLY +28% | 0 |
| 3 | 2 费雪 Fisher 优质成长 | $5,093.64 | $+93.64 | +1.87% | -0.09% | $3.15 | 90% | $496.85 | AMZN +18%, META +18%, AVGO +18%, COST +18%, LLY +18% | 0 |
| 4 | 3 欧奈尔 O'Neil CANSLIM代理 | $5,082.06 | $+82.06 | +1.64% | -0.64% | $8.98 | 95% | $251.15 | AMZN +32%, META +32%, AVGO +32% | 0 |
| 5 | 9 威科夫 Wyckoff 吸筹代理 | $5,064.51 | $+64.51 | +1.29% | -1.28% | $6.80 | 85% | $749.58 | AMZN +28%, META +28%, AVGO +28% | 0 |
| 6 | 8 埃尔德 Elder 三重滤网代理 | $5,063.74 | $+63.74 | +1.27% | -0.69% | $19.04 | 70% | $1,517.39 | QQQ +35%, AMZN +35% | 4 |
| 7 | 1 彼得·林奇 Lynch GARP代理 | $5,058.78 | $+58.78 | +1.18% | -1.28% | $8.95 | 95% | $251.14 | AMZN +32%, META +32%, AVGO +32% | 3 |
| 8 | 15 期权卖Put价差 Short Put Spread $2,000 | $2,010.57 | $+10.57 | +0.53% | -0.06% | $1.25 | 0% | $2,035.17 | S0.40xput638, L0.40xput604 | 0 |
| 9 | 10 德鲁肯米勒 Druckenmiller 成长动量 | $5,024.47 | $+24.47 | +0.49% | -1.61% | $16.58 | 95% | $215.11 | AMZN +32%, META +32%, AVGO +32% | 2 |
| 10 | 13 期权买Call趋势 Options Long Call $2,000 | $2,008.27 | $+8.27 | +0.41% | -0.37% | $9.10 | 0% | $1,857.90 | L0.39xcall677 | 0 |
| 11 | 11 做空动量多空 成长股 Short Momentum L/S | $5,002.54 | $+2.54 | +0.05% | -0.12% | $4.21 | 90% | $5,001.78 | AMZN +15%, META +15%, GOOGL -15%, AVGO +15%, COST -15%, LLY -15% | 2 |
| 12 | 14 期权买Put做空方向 Options Long Put $2,000 | $2,000.00 | $+0.00 | +0.00% | 0.00% | $0.00 | 0% | $2,000.00 | cash | 0 |
| 13 | 17 期权铁鹰卖方 Iron Condor $2,000 | $1,998.99 | $-1.01 | -0.05% | -0.16% | $2.56 | 0% | $2,073.41 | S0.40xput638, L0.40xput604, S0.40xcall705, L0.40xcall738 | 0 |
| 14 | 6 达瓦斯 Darvas 箱体 | $4,987.77 | $-12.23 | -0.24% | -1.11% | $12.21 | 70% | $1,491.29 | AMZN +35%, META +35% | 1 |
| 15 | 18 期权买跨式 Long Straddle $2,000 | $1,994.18 | $-5.82 | -0.29% | -0.41% | $4.28 | 0% | $1,800.39 | L0.29xcall671, L0.29xput671 | 0 |
| 16 | 7 利弗莫尔 Livermore 突破 | $4,976.05 | $-23.95 | -0.48% | -1.54% | $8.50 | 35% | $3,230.69 | AMZN +35% | 0 |
| 17 | 16 期权卖Call价差做空 Short Call Spread $2,000 | $1,988.42 | $-11.58 | -0.58% | -0.58% | $1.31 | 0% | $2,038.24 | S0.40xcall705, L0.40xcall738 | 0 |
| 18 | 12 做空趋势多空 成长股 Short Trend L/S | $4,966.46 | $-33.54 | -0.67% | -0.67% | $3.78 | 90% | $4,995.87 | QQQ -9%, NVDA -9%, MSFT -9%, AMZN +9%, META +9%, GOOGL -9%, AVGO +9%, COST +9%, NFLX -9%, LLY +9% | 0 |

Prices: QQQ 682.7000, NVDA 142.5150, MSFT 464.0800, AMZN 274.0400, META 738.5800, GOOGL 292.1640, AVGO 399.6500, COST 1,050.4250, NFLX 65.2600, LLY 1,346.1530

MaxDD = max drawdown from peak (incl. start); Fees paid = cumulative simulated costs; Gross = target gross exposure. Risk detail: python3 analytics.py. Pure paper simulation. No real orders, no API key. Shorts capped, 1%/yr borrow proxy; options are synthetic Black-Scholes (realized vol, fractional contracts, defined-risk short spreads only, no naked short options). Live shorting gate remains IBKR margin equity >= $2,000 + explicit authorization. Costs deducted. Price-based proxies of public ideas, not the named investors' formulas, no endorsement. Not investment advice.
