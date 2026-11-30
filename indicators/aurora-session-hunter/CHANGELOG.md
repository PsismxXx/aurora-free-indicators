# Changelog — Aurora · 全球机构时段猎手 Pro (Aurora Institutional Session Pro)

All notable changes to this indicator are documented here.

## v2.0 — 2026-11-30 (this release)

Initial open-source release of the v2.0 series (MPL-2.0, attribution required).
Pre-release v1.x builds were private and are not published in this repository.

### Six flagship features

- **Native timezone / DST engine** — session strings are built from the base
  timezone with automatic winter/summer-time adjustment; optional manual hour
  offset (±12) with safe modulo wrap. 原生时区防错位引擎，自动适配冬夏令时。
- **Crypto-native weekend filter** — blocks UTC Saturday/Sunday institutional
  session boxes while preserving the Monday Asia open. 币圈专属周末过滤。
- **Aurora anti-overlap visual system** — high-transparency neon palette,
  ATR-based label safe-distance, 5-level font sizes, all text auto-avoids
  candle wicks. 极光通透视觉 + 动态安全距排版。
- **Hover diagnostics & forecasting** — session open/close labels, prior
  highs/lows, sweep signals and the dashboard line all carry deep tooltips
  with range stats, R:R and next-session forecasts. 悬停智能诊断与后市推演。
- **EMA ×5 + BTC-tuned BOLL (new in v2.0)** — 9/21/55/144/200 presets,
  200 on by default; no-fill BOLL tuned for BTC contracts (12 / 2.0).
  新增 5 轨 EMA 组与 BTC 专属无底纹布林带。
- **Fast, no-timeout architecture** — last-bar-only rendering engine plus a
  1-minute-timeframe historical-buffer guard; stable across weekends on 1m charts.
  末根渲染加速 + 1 分钟周期安全回溯保护，全周期零卡顿。

### Core engine

- Three institutional session boxes (Asia / London / New York) with live
  range-% readout, historical average range (14-day rolling), and a
  "⚠high-consumption" over-extension warning.
- Kill zones: London 02:00–05:00 and NY 07:00–10:00 on by default
  (dashed neon boxes); Asia kill zone available but off by default.
- Liquidity levels: prior high/low (dimmed + ✓ once swept), 50% EQ midline,
  optional current-session highs/lows, and the UTC 00:00 daily open baseline.
- **Liquidity-sweep (fakeout) detection** — a wick beyond the prior
  high/low that closes back inside is a valid sweep. Each sweep is auto-graded
  *normal* or *⚡strong* using MTF EMA(21/55) direction + ADX(14) threshold
  and 20-bar relative volume (default 1.4×); optional strict mode shows
  only strong signals.
- **Dynamic risk references** — per latest sweep: ATR-buffered SL,
  TP1 at 50% EQ, TP2 at the opposite side, kept for 60 bars.
- **Frosted-glass dashboard** — MTF trend + ADX, UTC deviation %,
  single-bar ATR volatility, relative volume (🔥 spike flag), nearest
  un-swept liquidity magnets above/below, per-session status, range vs.
  historical average, and a one-line action callout with a full hover forecast.
- **Alerts** — 3 `alertcondition`s (bull sweep / bear sweep / strong sweep)
  plus a bar-close-confirmed JSON Webhook payload (indicator, symbol, tf,
  side, grade, target, price, sl, tp1, tp2) for Telegram bot automation.
