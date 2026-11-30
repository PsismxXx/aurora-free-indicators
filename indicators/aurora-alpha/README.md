# Aurora Alpha · Multi-Dimensional Trend Decision System | 极光Alpha·多维趋势决策系统

**Version:** v1.4 (2026-11-09)
**Platform:** TradingView (Pine Script v5)
**License:** MPL-2.0
**Price:** Free, open source
**Markets:** crypto · index futures (NQ/ES/HSI) · commodity futures (gold / crude / copper)

> Weighted-smoothed pivot points + adaptive ATR trend engine, wrapped in an aurora-glow UI.
> 加权平滑枢轴点 + 自适应 ATR 核心趋势引擎，极光发光视觉呈现。
> Catches the trend burst (let profits run) and steps aside in chop (avoid the grinder).
> 趋势爆发时紧咬利润，无序震荡时规避绞肉机。

## Screenshot

![Aurora Alpha](screenshot.png)

## What it does

- **Aurora trailing stop** — cyan (long) / magenta (short) glowing orbit that only ratchets forward. 多头青 / 空头品红发光轨道，移动止损只前进不后退。
- **Anti-wick & de-noise core** — pivot computed from close (optional) + spike filter caps single-bar ATR blow-up. 收盘价枢轴（可选）+ 单 K 异常波动过滤，防插针防爆仓。
- **Multi-dimensional resonance** — volume-breakout + higher-timeframe EMA200 filters gate the strong signals. 成交量异动 + 大级别 EMA200 共振过滤强买卖信号。
- **Dynamic TP1 / TP2** — 1R / 1.5R reward lines auto-plotted from the entry risk. 按入场风险自动生成 1R/1.5R 分批止盈线。
- **Chop warning** — ADX<20 paints a grey background to tell you to stand down. ADX<20 灰色背景提示震荡观望。
- **Fixed-risk sizing formula** included in the guide. 附固定风险仓位公式。

## Install

1. Copy `aurora-alpha.pine` (full source, MPL-2.0 header included).
2. TradingView → **Pine Editor → New** → paste → **Add to chart**.
3. Set chart background to **dark (Solid Dark)** for the best aurora-glow look.
   Per-market parameter tuning + trade discipline: [USAGE.md](USAGE.md) · [English: USAGE.en.md](USAGE.en.md).

## Inputs

Defaults extracted directly from the source. Tuning rationale per market is in [USAGE.md](USAGE.md).

### Base settings
| Input | Default | Notes |
|---|---|---|
| Pivot period | `2` | 1–50. Pivot left/right confirmation bars |
| ATR factor | `3.0` | ≥1.0, step 0.1. SuperTrend-style multiplier |
| ATR period | `10` | ≥1 |

### Anti-wick / de-noise
| Input | Default | Notes |
|---|---|---|
| Compute pivots from close | `off` | on = ignore long-wick spikes |
| Spike filter (single-bar) | `on` | caps one-bar TR at a multiple of its SMA |
| Single-bar tolerance cap (×mean) | `3.0` | ≥1.0 |
| Dynamic ATR factor | `off` | auto-tighten/loosen the multiplier with volatility |

### Signal filters
| Input | Default | Notes |
|---|---|---|
| Volume-breakout verification | `off` | require volume > N× the 20-bar mean |
| Breakout volume multiple | `1.5` | ≥1.0 |
| Higher-timeframe trend resonance | `off` | gate signals against a higher-TF EMA200 |
| Higher-timeframe | `240` (4H) | e.g. `D`, `144`, `60` |

### Visuals & risk
| Input | Default | Notes |
|---|---|---|
| Show chop background (ADX<20) | `on` | grey = stand down |
| Show dynamic TP lines (1R/1.5R) | `on` | |
| Show pivot H/L markers | `off` | |
| Show pivot midline | `off` | |
| Show S/R dots | `off` | |

### Colors & appearance
| Input | Default | Notes |
|---|---|---|
| Uptrend / buy color | `#00FFFF` | aurora cyan |
| Downtrend / sell color | `#FF00FF` | aurora magenta |
| TP1 target line | `lime` | 1:1 reward |
| TP2 target line | `yellow` | 1.5:1 reward |
| Chop background color | `gray (85% trans)` | |
| Copyright panel font size | `Normal` | `Tiny / Small / Normal / Large` |

## Alerts

Three built-in `alertcondition`s (enable in the alert settings, fire at bar close):

| Alert | Meaning |
|---|---|
| ★ Strong Buy (filtered) | Long entry confirmed (volume / higher-TF / anti-spike all agree) |
| ★ Strong Sell (filtered) | Short entry confirmed |
| Underlying trend flip | The orbit just changed color — a warning, not a guaranteed trade |

Set alerts on the **strong** buy/sell conditions for entries; use the trend-flip one as a watch.

## License & disclaimer

Mozilla Public License 2.0 — see [LICENSE](../../LICENSE). Attribution required.
Research and education only. Not investment advice. Crypto / futures leverage trading is high-risk; past signals do not predict future results. 仅供研究与教育，不构成投资建议。
