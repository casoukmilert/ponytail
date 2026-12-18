<p align="center">
  <a href="https://casoukmilert.github.io/stock-market-crash/">
    <img src="docs/assets/banner.svg" alt="Stock Market Crash" width="840">
  </a>
</p>

<a href="https://casoukmilert.github.io/stock-market-crash/">⬆️ Open the Stock Market Crash website</a>

<h1 align="center">Stock Market Crash</h1>

<p align="center"><em>Stock market crash monitor: drawdown alerts, crash-risk score and historical drawdown stats from bundled daily data.</em></p>

---

## What it does

- Drawdown from peak + alert thresholds
- Crash-risk score (VIX + drawdown + breadth)
- Historical crash replay on bundled data

## Quick start

```bash
git clone https://github.com/casoukmilert/stock-market-crash
cd stock-market-crash
pip install -r requirements.txt
python -m stock_market_crash monitor
```

## Sample output

```text
Risk score 24/100 (calm) | SPX drawdown -1.8% | VIX 15.8 | breadth 61%
```

## Markets & indices

Monitors the S&P 500, Nasdaq Composite and Dow Jones Industrial Average for drawdowns, and compares historical crash episodes (2008, 2020) with Hang Seng Index and Nikkei 225 data.

## FAQ

**How is the crash-risk score built?** — Transparent formula: drawdown, VIX level and breadth — no hidden model.
**Is this a prediction tool?** — No — it is a risk monitor on bundled historical data.
**Is this investment advice?** — No. Educational use only.

## Citation

```bibtex
@software{stock_market_crash,
  title = {Stock Market Crash},
  author = {casoukmilert},
  year = {2026},
  url = {https://github.com/casoukmilert/stock-market-crash}
}
```

Code: https://github.com/casoukmilert/stock-market-crash

## Disclaimer

Educational and informational use only. Not investment advice.
