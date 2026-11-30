# Aurora · Global Institutional Session Hunter Pro v2.0 — User Guide (EN)

**Aurora Institutional Session Pro v2.0** · Pine Script v6 · MPL-2.0 (attribution required)
Author: Mu Dingx (=Mu=) · Telegram: Mu_Dingx

---

## 0. What This Is

An **institutional sessions × liquidity-hunt × multi-dimensional resonance × risk-management** system for the 7×24 crypto market and global intraday sessions. It fuses the time-space structure of classic SMC/ICT institutional order flow with crypto-native traits (high-leverage wicks, low-liquidity weekends, UTC daily pricing) and turns scattered candles into a clear global liquidity battle map.

One system, four intraday pain points solved:

| Pain point | How this system solves it |
|---|---|
| **When to trade** | Auto-locks the core kill zones & volatility windows of London/NY; one-switch weekend junk filter |
| **Where to wait** | Auto-marks Asia/London/NY prior highs & lows, 50% EQ midline, and the UTC 00:00 daily open |
| **Real vs. fake breakouts** | Catches wick-through-then-close-back-inside (sweep/fakeout), auto-graded normal or "⚡strong" via MTF trend + volume |
| **Vague risk control** | Every signal ships with reference SL and staged TP1 / TP2; the dashboard shows R:R live |

**Core markets**: crypto perpetuals & spot (BTC / ETH / SOL majors); compatible with FX, gold and US index futures.
**Recommended timeframes**: 15m or 1H as the main battlefield; 5m for scalping. On daily+ charts the session engine auto-dorms (dashboard shows a friendly hint).

---

## 1. Install (3 steps)

1. Copy the full content of `aurora-session-hunter.pine` in this folder;
2. TradingView → **Pine Editor → New** → paste → **Save** → **Add to chart**;
3. Use a **dark theme** (pure black / dark blue-gray) for best aurora-neon contrast and glass-dashboard depth.

Small screens: adjust text via settings →【02. Aurora visual & anti-overlap】and【04. Status dashboard】(5 font sizes).

---

## 2. Quick Start (defaults are ready to run)

For BTC / ETH / SOL: **keep every factory default** (base timezone America/New_York, weekend filter on, UTC 00:00 open line on, BOLL 12/2.0, EMA 200 on).
Open 15m or 1H, let one institutional session complete, and watch the session box, prior-session levels and sweep signals form.

---

## 3. Per-Market Parameter Tuning

| Target market | Fit | TF | Weekend filter | UTC open line | BOLL | Key tweaks |
|---|---|---|---|---|---|---|
| BTC / ETH / SOL | ★★★★★ native | 15m / 1H | on | on | 12 / 2.0 | All defaults; 15m pairs with MTF=60 |
| High-vol alts | ★★★★☆ | 15m / 30m | on | on | 12 / 2.2 | Strict mode on; SL buffer 0.7~0.8; volume mult 1.6~1.8 |
| Gold / EUR-USD FX | ★★★★☆ | 5m / 15m | either | off | 20 / 2.0 | Volume mult 1.2~1.3; focus on EU/US kill zones |
| NQ / ES futures | ★★★☆☆ trim | 5m / 15m | on | off | 20 / 2.0 | Focus on NY session & NY kill zone (08:30–11:30 ET) |
| A-shares / CN futures | ★☆☆☆☆ not advised | — | — | — | — | Non-24h global-pricing markets; do not force-fit |

**Notes**

- **High-vol alts (DOGE / PEPE / SUI …)**: bigger wicks → raise dynamic SL buffer (ATR×) 0.5 → 0.7–0.8, raise volume multiplier 1.4 → 1.6–1.8, and enable **strict filter mode** to cut noise.
- **FX / gold**: keep base timezone America/New_York; the weekend switch is moot (FX weekends are closed anyway); **turn the UTC 00:00 open line off** (FX desks key off New York 00:00); calm FX/gold vol → BOLL period back to 20.
- **US equities (non-24h electronic sessions)**: big pre/post-market gaps, no continuous Asia/London candles → keep only "NY session + EMA/BOLL", disable Asia & London to avoid a messy picture.
- **A-shares / CN index & commodity futures**: discontinuous ~4h trading days, no 24h Asia–Europe–US relay; forcing the logic causes session misalignment and dead signals. If you only want EMA200 + BOLL for reference, manually disable all three sessions and the sweep module.

---

## 4. Chart Visual Decoding

| Visual | Element | Trading meaning & use |
|---|---|---|
| Electric-cyan solid / light-cyan box | Asia session | Usually the accumulation phase; its high/low are the prime hunt targets for EU/US |
| Neon-purple solid / light-purple box | London session | The London kill zone (dashed purple box) often produces the day's first fakeout or real launch |
| Neon-pink solid / light-pink box | New York session | The NY kill zone has the largest range and sets the day's final direction |
| Dimmed line + ✓ | Swept liquidity level | That prior high/low was wick-cleared; stop clusters released, reference weight auto-downgrades |
| Same-color dotted 50% EQ | Prior-session balance midline | Premium/discount divider and the first take-profit (TP1) of reversal trades; don't chase longs at extreme premium / shorts at extreme discount |
| Gold dotted line (UTC 00:00) | Crypto daily bull/bear line | Above = long bias, below = short bias; pullbacks to it often find intraday S/R |
| Bold gold solid (EMA 200) | Medium/long-term bull-bear divide | Price above a rising EMA200 → with-trend longs win far more often than counter-trend tops; inverse otherwise |
| Cyan / purple / pink 3 curves | BTC aurora BOLL | Upper = overbought pressure, middle = short-term strength, lower = oversold support; extreme squeeze = big move ahead |
| Red dashed / green dotted / cyan dashed | Latest signal SL/TP | Red = reference stop, green = TP1 (midline), cyan = TP2 (opposite side); drawn for the most recent sweep only |

---

## 5. Hover Diagnostics (Tooltip Easter Eggs)

Hold the mouse on key text for 1 s:

- **Session open/close labels** → session high/low, range vs. historical average, "compressed / normal / over-consumed" state, and a next-session forecast;
- **Prior high / prior low / UTC open labels** → exact pool price, % distance to current price, whether it's still an un-swept "strong magnet";
- **Sweep / ⚡Strong sweep labels** → full battle report: target, grade, MTF alignment, volume multiple, and exact SL / TP1 / TP2 with R:R;
- **Dashboard bottom yellow line** → combined trend backdrop, magnet list, and the next action.

---

## 6. Reading the Frosted-Glass Dashboard

| Row | Zone | How to read it |
|---|---|---|
| 1 | MTF trend & UTC deviation | Direction at a glance. "Bullish ADX:26 + UTC dev +1.2%" = higher-TF and day bias resonate long — buy dips first |
| 2 | Single-bar ATR vol & relative volume | Position size & activity. Bigger single-bar vol → lower futures leverage; 🔥 = institutional volume arriving |
| 3 | Upper magnet & lower magnet | The most useful radar on the board: the nearest un-swept institutional high/low and its % distance; price is magnetized toward the un-swept side |
| 4–7 | Per-session status | Live "⚡kill zone" flags, range vs. historical average, and "intact / swept" for each session's prior high/low |
| 8 | Bottom diagnosis line | One-line action callout (e.g. "⚡ kill zone active — watch sweep reversals"); hover for the full forecast |

---

## 7. Standardized Trade Checklists

### Long (buy) criteria

1. **Direction resonance**: MTF trend "bullish" or "range", and price above EMA 200 (or just finished a deep-oversold sweep below it);
2. **Trigger**: candle wicks below a prior-session low (Asia/London prior low), **closes back above it**, green "⚡strong sweep XX low" label appears;
3. **Bonus**: the sweep candle touches/breaks the aurora BOLL lower band and closes a long lower shadow, and the dashboard "upper magnet" leaves enough room (TP1 R:R ≥ 1.2, TP2 ≥ 2.0);
4. **Risk execution**: enter on bar-close confirmation, stop at the red line (Ref SL); at TP1 (midline) close 50% and roll the rest's stop to breakeven; ride TP2 to the opposite prior high.

### Short (sell) criteria

1. **Direction resonance**: MTF "bearish" or "range", and price capped under EMA 200 or the UTC 00:00 open;
2. **Trigger**: candle spikes above a prior-session high (Asia/London prior high), **closes back below it**, red "⚡strong sweep XX high" label appears;
3. **Bonus**: spike breaks the BOLL upper band with a long upper shadow, volume shows distribution, and the dashboard "lower magnet" is intact;
4. **Risk execution**: enter on bar-close confirmation, stop above the red line; TP1 midline → halve and breakeven; TP2 targets the opposite prior low.

### Three "never open a position" red lines

1. **Never front-run an unconfirmed bar**: sweep signals finalize only at bar close; an intraday fake wick can turn into a real breakout — no counter-trend limit orders before the countdown ends;
2. **Never catch a knife against a strong one-way tape**: when MTF ADX is very high (>35) and price grinds along an outer BOLL band, do not top/pick on a plain "sweep" signal alone;
3. **Never chase on weekends or at the "⚠high-consumption" tail**: weekend liquidity drought whipsaws stops; "⚠high-consumption" means the move is largely spent — breakout chasing has terrible R:R.

---

## 8. Four High-Probability Strategies

**Strategy 1 — Asia accumulation → EU/US kill-zone "sweep-the-Asia" reversal (the house card)**
The highest-repetition, steadiest-R:R script in crypto (Judas swing / Power of Three):
① Observe compression: hover the Asia close label, confirm Asia's range is below its historical average ("low-vol accumulation") — the main player accumulates inside a tight box, stop-clusters pile up at the Asia high/low;
② Wait for the hunt: inside the London or NY kill zone, price fakes out one side first, wicking through the Asia prior high or low;
③ Confirm entry: that candle closes back inside the Asia box and fires "⚡strong sweep Asia high/low" — execute with the system's SL / TP1 / TP2, targeting the opposite side of the Asia box.

**Strategy 2 — With-trend pullback + EMA200 / BOLL channel resonance**
For one-way trends when you're afraid to chase: confirm MTF "bullish" and price holding above EMA 200 → wait for a sharp EU/US flush that sweeps the prior low while price stabilizes at the BOLL lower band or EMA 200 → "trend direction + institutional liquidity flush + BOLL support" triple resonance = high-win-rate with-trend entry.

**Strategy 3 — Mean reversion after "⚠high-consumption" (eat the midline)**
When a session blows up on news (CPI, NFP, liquidation cascades) and the box flags "⚠high-consumption": never chase the emotional extreme; on the next session, if price pokes the new prior high/low again without follow-through and triggers a sweep, take a light position toward the 50% EQ mean reversion — bank TP1, don't greedy-hold to TP2.

**Strategy 4 — UTC 00:00 open bull/bear watershed filter**
In a range-bound day with no clear bias, use the gold UTC 00:00 open line as the watershed:
- Price above the line (UTC deviation positive) → trade **only downward "sweep-prior-low" longs**; filter out all shorts;
- Price below the line (UTC deviation negative) → trade **only upward "sweep-prior-high" shorts**; filter out all longs.

---

## 9. Alerts & Webhook / Telegram Setup

TradingView top bar →【Alerts (bell icon)】. Two modes:

- **Mode A: pop-up / app alert** — condition = this indicator → pick "bullish liquidity sweep" / "bearish liquidity sweep" / "strong-resonance sweep" → trigger frequency must be **Once Per Bar Close**;
- **Mode B: Telegram / quant Webhook** — condition = this indicator → pick **Any alert() function call** → enable the Webhook URL field and paste your bot's endpoint. On bar close the system POSTs standard JSON: symbol, timeframe, side (LONG/SHORT), grade (STRONG/NORMAL), target pool, price and SL / TP1 / TP2.

---

## 10. FAQ

| Q | A |
|---|---|
| No boxes on daily (1D)? | Institutional sessions & kill zones are intraday micro-structure (1m–4H only); on daily+ the engine auto-dorms and the dashboard hints so |
| Do sweep signals repaint / disappear? | No. Every sweep finalizes at bar close; while the candle is unfinished, don't trade ahead of it |
| No boxes far back in history? | TradingView caps one script's historical drawing objects at 500; the system keeps roughly the last 2–3 weeks of full boxes and the platform recycles older ones — no impact on live data |
| Dashboard covers candles on mobile? | Set the dashboard font to "tiny", or temporarily untick "show frosted-glass status dashboard" |
| Will 1m timeframes error out? | No. v2.0 ships a historical-buffer safe-lookback guard plus last-bar rendering acceleration; 1m across weekends opens stably |

---

## 11. Copyright & Risk Notice

- The code architecture, visual system and documentation of this indicator are original works by **Mu Dingx (=Mu=)**, released under **MPL-2.0 (attribution required)**. Removing the author credit, re-obfuscating for resale, or impersonating the author for paid signal-selling is strictly prohibited.
- All liquidity levels, sweep signals, SL/TP references and diagnostics provided by this system are **for quantitative research and chart-assistance only and do not constitute investment advice or any profit promise**. Crypto, FX and derivatives leverage trading is extremely high-risk; decide independently within your risk tolerance and bear your own P&L.
- Official channel: Telegram: Mu_Dingx · Email: PrismPioneer@proton.me
