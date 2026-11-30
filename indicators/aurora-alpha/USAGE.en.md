# Aurora Alpha · Multi-Dimensional Trend Decision System — User Guide (English)

**Version** V1.4 ｜ **Author** =Mu= (Mu Dingx) ｜ **License** MPL-2.0 ｜ **Platform** TradingView (Pine Script v5)
**Telegram** Mu_Dingx ｜ **Lab** https://aqlab.667188.xyz/

> Research tool only. Not investment advice. Crypto and derivatives carry extreme volatility risk; you are solely responsible for position size, leverage, and any P&L.

---

## 1. What it is

Aurora Alpha is a multi-dimensional trend-tracking and decision system built for advanced traders. The core trend engine pairs **weighted-smoothed pivot points** with an **adaptive ATR** orbit, and it layers on **anti-wick de-noising**, **multi-dimensional resonance verification**, and a **dynamic reward-ratio target network**.

On the chart it renders a distinctive **glowing-aurora** look: it hugs the trend when a burst is happening (let profits run) and stands aside during disorderly chop (avoid the grinder). **Offense and defense in one.**

## 2. Reading the chart (visual legend)

| Visual element | Meaning |
|---|---|
| Aurora-cyan orbit + ★BUY | Uptrend confirmed; the orbit is the **trailing stop** |
| Aurora-magenta orbit + ★SELL | Downtrend confirmed; the orbit is the **short trailing stop** |
| Grey chart background | ADX chop filter tripped (no-trend squeeze) — **stand down, skip this zone** |
| TP1 / TP2 dashed crosses | entry risk ×1 (1R) and ×1.5 (1.5R) take-profit targets |
| 🔄 flip warning | underlying trend just flipped but has NOT passed all filters — a warning, not a trade |

## 3. Parameter tuning (by market)

Volatility and liquidity differ a lot across markets — tune per the tables below. Full input defaults: [README → Inputs](README.md#inputs).

### 3.1 Crypto (7×24, high leverage, wick-prone)
| Item | Suggestion |
|---|---|
| Timeframes | 15m / 1H |
| ATR period / factor | Pd=10, Factor=3.0 |
| Use close for pivots | **on** |
| Spike filter | **on** (tolerance 3.0) |
| Logic | filter short-term noise; **must use close-based pivots** or a single long wick will stop you out |

### 3.2 Index futures (NQ / ES / HSI; session hours, gap-prone, coherent trends)
| Scenario | Suggestion |
|---|---|
| Swing 4H / daily | Pd=14, Factor=3.5; dynamic multiplier **on**; volume filter **on** — stronger higher-TF trend, give it room; volume check stops low-liquidity false breaks |
| Intraday 5m | Pd=10, Factor=2.5; higher-TF resonance **on (1H)**; close-pivots **off** — fast reaction, trade only with the big trend |
| Swing 1H | Pd=10, Factor=3.0; higher-TF resonance **on (daily)** — use the outer aurora glow as a solid trailing-stop wall |

### 3.3 Commodity futures (gold / crude / copper; data-driven, ranges alternate with trends)
| Item | Suggestion |
|---|---|
| Timeframes | 30m / 4H |
| ATR period / factor | Pd=14, Factor=3.0 |
| Dynamic multiplier | **on** |
| Chop background | rely on it hard — quiet data weeks bring long ranges; **grey background = keep your hands off** until it clears |

## 4. Trade discipline (the 4-step loop)

Aurora Alpha is a complete decision loop. Follow it strictly:

**Step 1 — Filter & wait (when NOT to trade)**
- Grey background (the chop grinder): **do not enter even if a BUY/SELL label appears.**
- A signal against the higher-timeframe trend (e.g. a 15m BUY inside a clear weekly downtrend): reduce size or skip.

**Step 2 — Precise entry**
- Enter only after the **candle closes** with a clear BUY/SELL label and the bottom-right alert fires. **Do not front-run an unfinished bar** — a last-second dump often cancels the signal.

**Step 3 — Risk & stop-loss**
- On entry, place the hard stop **unconditionally** at the matching aurora orbit.
- As price develops, the orbit ratchets forward (never back); walk your exchange stop along it for a trailing stop.

**Step 4 — Scaling out (take-profit)**
- At **TP1 (1R)**: close 30%–50%, move the rest's stop to breakeven.
- At **TP2 (1.5R)**: close some more.
- Keep a **20% runner** open, unmanaged, until the aurora color flips — the potential trend jackpot.

**💡 Pyramiding**: while the trend runs, a pullback to the aurora orbit that holds + a stabilizing solid body is a strong add point (buy dips / sell rallies in the trend).

## 5. Money management (the real moat)

No indicator survives destructive sizing. Use a **fixed-risk-per-trade**:

- Max loss per trade ≤ **1%–2%** of total equity.
- Position formula: `size = (equity × 2%) ÷ (entry − aurora-orbit stop)`.
- Wide stop → small size; tight stop → larger size.

## 6. License & disclaimer

This system is original, independently-architected work, published under **MPL-2.0** with **attribution required**. Financial markets are extremely uncertain; every visual signal, level, and statistic here is for strategy review, research, and chart-reading aid only, and is **not financial or investment advice**. Any live trading is at your own risk.
