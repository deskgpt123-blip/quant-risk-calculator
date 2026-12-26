# Quant Risk Tools — 9 Free Browser Calculators for Systematic, Crypto & Prop-Firm Traders

| Free Browser Tool | Live URL |
|---|---|
| 1. Position Size Calculator (risk %, stop-loss, Kelly, losing-streak odds) | https://deskgpt123-blip.github.io/quant-risk-calculator/ |
| 2. Drawdown Recovery & Risk-of-Ruin Monte Carlo | https://deskgpt123-blip.github.io/quant-risk-calculator/drawdown-recovery/ |
| 3. Crypto Futures Liquidation Price & Max Safe Leverage | https://deskgpt123-blip.github.io/quant-risk-calculator/liquidation-price/ |
| 4. Perpetual Funding Rate, Carry APR & 4-Leg Fee Breakeven Calculator | https://deskgpt123-blip.github.io/quant-risk-calculator/funding-fee-apr/ |
| 5. Backtest Overfitting & Deflated Sharpe Ratio (DSR) Calculator | https://deskgpt123-blip.github.io/quant-risk-calculator/backtest-sanity/ |
| 6. Execution Slippage, Maker/Taker Fee Drag & Strategy Breakeven *(NEW)* | https://deskgpt123-blip.github.io/quant-risk-calculator/slippage-breakeven/ |
| 7. Prop-Firm Challenge Pass Probability & Optimal Risk $EV Simulator | https://deskgpt123-blip.github.io/quant-risk-calculator/prop-firm-challenge/ |
| 8. Multi-Strategy Portfolio Kelly & Correlation Drawdown Allocator | https://deskgpt123-blip.github.io/quant-risk-calculator/portfolio-kelly-sizer/ |
| 9. TradingView & Exchange CSV Quick Auditor (2-row deduplication + DSR) | https://deskgpt123-blip.github.io/quant-risk-calculator/csv-audit-guide/ |
| Sample Report 1 — Realized Trade Journal Audit | https://deskgpt123-blip.github.io/quant-risk-calculator/sample-report.html |
| Sample Report 2 — Backtest Overfitting & Slippage Stress Audit | https://deskgpt123-blip.github.io/quant-risk-calculator/sample-overfit-report.html |
| Sample Report 3 — Prop-Firm Challenge Pass & Optimal Sizing Audit | https://deskgpt123-blip.github.io/quant-risk-calculator/sample-prop-report.html |
| Sample Report 4 — Multi-Bot Crash-ρ Kelly & Crypto Carry Audit *(NEW)* | https://deskgpt123-blip.github.io/quant-risk-calculator/sample-carry-portfolio-report.html |
| AI / LLM Discovery Manifest (`llms.txt`) | https://deskgpt123-blip.github.io/quant-risk-calculator/llms.txt |

100% static HTML + vanilla JS, zero tracking, zero backend — your numbers never leave your browser.

## Official PyPI Package & Open-Source Micro-Library (`v0.4.0`, MIT)
```bash
pip install -U quant-metrics-lite
```
- **[`quant-metrics-lite` on PyPI](https://pypi.org/project/quant-metrics-lite/)** · **[GitHub Repo](https://github.com/deskgpt123-blip/quant-metrics-lite)** — Zero-dependency TradingView 2-row CSV parser, Deflated Sharpe Ratio (`DSR`), Multi-Bot Crash Correlation Drawdown (`crash_correlation_drawdown`), Walk-Forward Efficiency (`walk_forward_efficiency`), Normalized Multi-Exchange Funding Carry APR (`normalize_funding_rate`, `funding_carry_apr`), Slippage Breakeven Matrix (`slippage_breakeven_bps`), Prop-Firm EV estimator, and OHLCV candle hygiene check.

## Offline Python Pro Kits (Pure Python 3.9+ stdlib · Zero `pip install` · 20% Off Reader Code `QUANT20`)
- **[Free Starter CLI v1.1 + TradingView Pine Script v5 Risk HUD ($0+)](https://desksage.gumroad.com/l/quant-starter-cli)** — Drop-in TradingView chart HUD + terminal DSR scorecard + 12-Gate Pre-Live Checklist.
- **[4-in-1 Quant Trader Complete Audit Suite v2.1 ($23.20 w/ `QUANT20` — Reg. $29 / $76 Value)](https://desksage.gumroad.com/l/quant-complete-audit-suite/QUANT20)** — Includes all 4 full HTML report generators (5 CLIs) below:
  1. **[Backtest Guard Kit v1.0 ($15.20 w/ `QUANT20`)](https://desksage.gumroad.com/l/backtest-overfit-guard/QUANT20)** — DSR, `+0..+40 bps` slippage stress, top-winner removal, 70/30 OOS retention + `ohlcv_clean.py`.
  2. **[QuantTrade Audit Kit v1.1 ($15.20 w/ `QUANT20`)](https://desksage.gumroad.com/l/quanttrade-audit-kit/QUANT20)** — Equity & underwater SVG curves, PF, R-expectancy, SQN, monthly/symbol attribution & Monte Carlo tail drawdown.
  3. **[PropFirm Guard Kit v1.0 ($15.20 w/ `QUANT20`)](https://desksage.gumroad.com/l/prop-firm-challenge-kit/QUANT20)** — FTMO / Topstep / Apex static, EOD & intraday trailing drawdown Monte Carlo + optimal risk-$EV curve.
  4. **[Crypto Carry & Multi-Bot Portfolio Guard Kit v1.0 ($15.20 w/ `QUANT20`)](https://desksage.gumroad.com/l/crypto-carry-portfolio-kit/QUANT20)** — Calm vs tail-crash correlation matrix, Crash-Safe Quarter-Kelly weights & 1h/4h/8h normalized 4-leg funding carry leaderboard.

Educational analytics tools only, not financial advice.
