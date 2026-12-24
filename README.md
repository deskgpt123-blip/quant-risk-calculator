# Quant Risk Tools — 7 Free Browser Calculators for Systematic, Crypto & Prop-Firm Traders

| Free Browser Tool | Live URL |
|---|---|
| 1. Position Size Calculator (risk %, stop-loss, Kelly, losing-streak odds) | https://deskgpt123-blip.github.io/quant-risk-calculator/ |
| 2. Drawdown Recovery & Risk-of-Ruin Monte Carlo | https://deskgpt123-blip.github.io/quant-risk-calculator/drawdown-recovery/ |
| 3. Crypto Futures Liquidation Price & Max Safe Leverage | https://deskgpt123-blip.github.io/quant-risk-calculator/liquidation-price/ |
| 4. Perpetual Funding Rate, Carry APR & Fee Breakeven Calculator | https://deskgpt123-blip.github.io/quant-risk-calculator/funding-fee-apr/ |
| 5. Backtest Overfitting & Deflated Sharpe Ratio (DSR) Calculator | https://deskgpt123-blip.github.io/quant-risk-calculator/backtest-sanity/ |
| 6. Prop-Firm Challenge Pass Probability & Optimal Risk $EV Simulator | https://deskgpt123-blip.github.io/quant-risk-calculator/prop-firm-challenge/ |
| 7. TradingView & Exchange CSV Quick Auditor (2-row deduplication + DSR) | https://deskgpt123-blip.github.io/quant-risk-calculator/csv-audit-guide/ |
| Sample Report 1 — Realized Trade Journal Audit | https://deskgpt123-blip.github.io/quant-risk-calculator/sample-report.html |
| Sample Report 2 — Backtest Overfitting & Slippage Stress Audit | https://deskgpt123-blip.github.io/quant-risk-calculator/sample-overfit-report.html |
| Sample Report 3 — Prop-Firm Challenge Pass & Optimal Sizing Audit | https://deskgpt123-blip.github.io/quant-risk-calculator/sample-prop-report.html |

100% static HTML + vanilla JS, zero tracking, zero backend — your numbers never leave your browser.

## Official PyPI Package & Open-Source Micro-Library (MIT)
```bash
pip install quant-metrics-lite
```
- **[`quant-metrics-lite` on PyPI](https://pypi.org/project/quant-metrics-lite/)** · **[GitHub Repo](https://github.com/deskgpt123-blip/quant-metrics-lite)** — Zero-dependency TradingView Strategy Tester 2-row CSV parser, Deflated Sharpe Ratio (`DSR`), Prop-Firm EV estimator, OHLCV candle hygiene check, Half-Kelly, and exact Markov losing-streak odds in pure Python stdlib.

## Offline Python Pro Kits (Pure Python 3.9+ stdlib · Zero `pip install`)
- **[Free Starter CLI + Quant Formula Cheat Sheet ($0+)](https://desksage.gumroad.com/l/quant-starter-cli)** — Quick terminal scorecard for TradingView / broker CSVs.
- **[3-in-1 Quant Trader Complete Audit Suite ($29 — Save $28)](https://desksage.gumroad.com/l/quant-complete-audit-suite)** — Includes all 3 full HTML report generators below:
  1. **[Backtest Guard Kit v1.0 ($19)](https://desksage.gumroad.com/l/backtest-overfit-guard)** — DSR, `+0..+40 bps` slippage stress, top-winner removal, 70/30 OOS retention + `ohlcv_clean.py` historical candle repair.
  2. **[QuantTrade Audit Kit v1.1 ($19)](https://desksage.gumroad.com/l/quanttrade-audit-kit)** — Equity & underwater SVG curves, PF, R-expectancy, SQN, monthly/symbol attribution & Monte Carlo tail drawdown.
  3. **[PropFirm Guard Kit v1.0 ($19)](https://desksage.gumroad.com/l/prop-firm-challenge-kit)** — FTMO / Topstep / Apex static, EOD & intraday trailing drawdown Monte Carlo + optimal risk-$EV curve & Consistency Rule check.

Educational analytics tools only, not financial advice.
