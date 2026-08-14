# Multi-Symbol Trend Pullback EA (MT4)

Fully automated MetaTrader 4 Expert Advisor that scans multiple symbols from one chart, confirms trend on **H1**, and enters on **M15 pullbacks** with equity-based risk sizing and hard daily/drawdown safety locks.

Designed for consistency-focused trading — **no martingale, no grid**.

> **Related project in this client folder:** `2nd Order/` contains a separate **Multi-Pair RSI Alert Scanner** (alerts only). See `2nd Order/GITHUB_README.md`.

---

## What This EA Is For

Use this EA when you want to:

- Run one MT4 bot across several pairs (e.g. XAUUSD, EURUSD, GBPUSD, USDJPY)
- Trade only with higher-timeframe trend confirmation
- Enter after a pullback with candle confirmation
- Keep risk small and stop trading after daily loss or max drawdown
- Avoid recovery grids and lot doubling

---

## How It Works

```text
Scan symbol list from one chart
        ↓
H1 EMA trend + ADX quality check
        ↓
M15 pullback to EMA + confirmation candle
        ↓
Open market trade with ATR/swing SL and RR TP
        ↓
Safety locks can block trading / close EA trades
```

1. Parses the configurable symbol list and selects market-watch symbols.
2. On each new M15 bar, checks H1 EMA50/EMA200 trend, slope, and ADX.
3. Looks for pullback-to-EMA plus confirmation candle on M15.
4. Sizes lots from equity risk % and stop distance.
5. Places market order with SL/TP; daily loss and equity high-water DD locks protect the account.

---

## Key Features

- H1 trend + M15 pullback confirmation
- Multi-symbol scanning from a single chart
- Risk-percent lot sizing from account equity
- ATR + swing stop distance with fixed RR take profit
- Max one position per symbol
- Spread filter, cooldown bars, weekday/session filters
- Daily loss lock and equity drawdown lock
- Optional close-all on safety trigger
- No martingale / no grid

---

## Technologies Used

- MetaTrader 4 / MQL4
- EMA, ATR, ADX

## Supported Platforms

- MetaTrader 4

---

## Configuration Highlights

| Area | Typical defaults |
|---|---|
| Symbols | XAUUSD, EURUSD, GBPUSD, USDJPY |
| Risk | ~0.30% equity per trade |
| RR | ~1.30 |
| Daily loss lock | 4% |
| Max drawdown lock | configurable (tighten for prop rules) |

---

## Important Notes

- For prop-firm style accounts, tighten overall drawdown below challenge limits.
- No profitability claims.

## Limitations

- MT4 only in this build.
- No built-in news filter.
- Core version uses fixed SL/TP (no trailing/breakeven module).

---

## Contact

**WhatsApp:** +923147121270

**Email:** [kaleemullahkhan.contact@gmail.com](mailto:kaleemullahkhan.contact@gmail.com)
