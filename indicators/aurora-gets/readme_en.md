# Aurora GETS — Gravity-Edge Tracking System · User Guide (English)

**Version** V2.1 ｜ **Author** =Mu= (Mu Dingx) ｜ **License** MPL-2.0 ｜ **Engine** TradingView Pine Script v6
**Telegram** Mu_Dingx ｜ **Email** PrismPioneer@proton.me ｜ **Lab** https://aqlab.667188.xyz/

> Research tool only. Not investment advice. Crypto and derivatives carry extreme volatility risk; you are solely responsible for position size, leverage, and any P&L.

---

## 1. What it is

Aurora GETS (Gravity-Edge Tracking System) is a commercial-grade trading-assist indicator built for high-volatility markets — **crypto, traditional futures, and equity indices**. It drops the visual fatigue of classic red/green tools and instead uses an **aurora aesthetic** (deep-space blue / aurora purple / mint green) with a **holographic glass UI**.

The compute core pairs a **multi-dimensional liquidity-distribution algorithm** with **dynamic spatial-profile inference**: it quantifies the buy/sell game momentum hidden inside each bar (Intrabar) and automatically captures the true **absolute zones (support/resistance)** and **gravity boundaries (trend channels)**.

One line: it is a **"battlefield radar"** — it does not feed you dumb arrows. It lays out the long/short balance, key levels, and break-risk in one glance so *you* decide.

## 2. Reading the chart (UI quick guide)

The UI = **main chart** + a **corner glass dashboard**. Goal: read the long/short balance in ~1 second.

### Main-chart elements
| Element | Color | Meaning |
|---|---|---|
| Static gravity zone (Resistance, R) | aurora-pink / neon-pink block | the "iron wall" where capital piles up |
| Static gravity zone (Support, S) | aurora-cyan / mint-green block | the "iron floor" |
| Dynamic trend channels (pivot-span / 5-point) | pink/purple upper, cyan/green lower, with dashed forward extension | elastic price edges; touches usually mark momentum extremes / gravity exhaustion |
| Compact right-side labels | R / S / POC / pivot / channel | auto anti-overlap, only core prices — great for screenshot review |

### Dashboard (default: top-right)
- **State & signal block**: gives the S-state (static) × D-state (dynamic) directly, e.g. "Top gravity exhaustion (overbought extreme)", with a bias (strongly bullish / bearish …) and confidence (%).
- **Key-threshold panel**: current static R/S ranges + live dynamic-channel prices, for order placement.
- **5×5 visual matrix**: columns D1–D5 (dynamic), rows S1–S5 (static). `⬤` = live state. Toward the top-left (S1/D1) = extreme bullish / overbought; toward the bottom-right (S5/D5) = extreme bearish / oversold; dead-center (S3/D3) = no-trend range.
- **Volume profile + POC**: bottom bar chart — aurora-cyan `█` = aggressive buying, aurora-purple `░` = aggressive selling; the yellow **POC** (point of control) is the most-traded price of the window. Price above POC = longs in control, below POC = shorts in control.

## 3. Parameter tuning (by market)

Different instruments have different volatility and capital habits — tune per the tables below. Full input defaults: see [README → Inputs](README.md#inputs).

### Crypto (BTC/ETH & alts; 7×24, prone to wicks)
| Scenario | Suggestion |
|---|---|
| Short-term futures 1m–15m | Core inference = **Intrabar precise**, micro timeframe 15S or 1M; gravity-boundary sensitivity 0.20–0.25; extreme-flip stability ≥0.60 to filter false breaks |
| Swing spot 1H–4H | Global liquidity period 30–50 for a longer chip-distribution view |

### FX & commodities (gold / crude / EURUSD; coherent trends, respect technicals)
| Scenario | Suggestion |
|---|---|
| Common 15m–1H | Use **K-line profile inference** (cheaper on resources); trend-tracking period up to 120–150 (gold has strong trend inertia); time-decay factor 1.5 so recent news-driven moves weigh more |

### Equity index futures (NQ/ES; session-driven, intraday mean reversion, violent breaks)
| Scenario | Suggestion |
|---|---|
| Intraday 3m–5m | Gravity-boundary sensitivity 0.10–0.15 (tight channels); pivot left/right confirmation period down to 2 for faster intraday turning points; watch POC closely (a strong intraday mean-reversion magnet) |

## 4. Using the signals in practice

GETS is a radar, not an auto-trade button. Combine it with these strategies:

1. **Trend breakout**
   - Trigger: dashboard shows "Trend-resonance breakout (up/down)" — **S1/D3** or **S5/D3**.
   - Action: price has already broken the static defense zone with the dynamic trend agreeing. **Do not chase** — wait for the "smart gravity retrace" (**S1/D4**) to settle back on the old resistance (now support) with shrinking volume, then enter.

2. **Extreme gravity reversal (mean reversion)**
   - Trigger: "Strong compression cutoff (double resistance)" or "Absolute field (double support)", e.g. **S2/D2**, **S4/D4**.
   - Action: a high reward:risk left-side / semi-left-side setup. When price presses both the aurora-purple static resistance and the dynamic channel's upper edge, look for a candle reversal (long upper wick, engulfing) and trade the reversal.

3. **Stop-loss / take-profit (SL & TP)**
   - SL: for longs, place it 1–1.5×ATR below the **bottom of the static support zone**; for shorts, mirror it above the static resistance.
   - TP: scale out. Target 1 = **POC** (point of control); target 2 = the opposite edge of the dynamic channel.

4. **No-trade zone (skip signals)**
   - Matrix centered and the panel reads "no-trend range (liquidity vacuum)" (**S3/D3**): long/short momentum is balanced, any break is likely a false break. Stay flat or only scalp.

## 5. Install notes

- **Load**: copy `aurora-gets.pine` into TradingView's **Pine Editor** → **Add to chart**. Set the chart background to **dark (Solid Dark)** for the best glass/aurora look.
- **Data latency**: the Intrabar-precise mode calls very-small-timeframe (e.g. 15s) volume and is gated by your TradingView plan; free accounts may see slight lag. **Use Intrabar on Pro+; on a free account stick with the default "K-line profile inference".**
- **Publish**: you can publish your own Public + Open copy — see [../../docs/HOW-TO-USE.md](../../docs/HOW-TO-USE.md).

## 6. Disclaimer

This guide and the Aurora GETS indicator are for technical-analysis reference only. Crypto and derivatives markets are extremely risky; past liquidity behavior does not predict future results. Manage your own position and leverage; the developer is not responsible for any trading losses.
