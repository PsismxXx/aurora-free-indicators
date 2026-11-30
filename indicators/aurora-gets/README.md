# Aurora GETS — Gravity-Edge Tracking System | 极光·引力边界追踪系统

**Version:** v2.1
**Platform:** TradingView (Pine Script v6)
**License:** MPL-2.0
**Price:** Free, open source
**Markets:** crypto · index futures · commodity futures · FX

> Multi-dimensional liquidity-distribution engine + dynamic spatial-profile inference.
> Renders the "absolute zones" (support/resistance) and "gravity boundaries" (trend channels)
> that hide behind price, in an aurora-aesthetic glass UI with a 5×5 state matrix and POC radar.
> 多维流动性分布算法 + 动态空间轮廓推演双核心，把隐藏在 K 线背后的"绝对场域（支撑/阻力）"
> 与"引力边界（趋势通道）"以极光美学全息 UI 呈现，配 5×5 状态矩阵与 POC 引力控制点雷达。

## Screenshots

| Channel + S/R + pivots | Full dashboard (5×5 matrix + POC + status) |
|---|---|
| ![Aurora GETS channel view](screenshot-channel.png) | ![Aurora GETS dashboard view](screenshot-dashboard.png) |

## What it does

- **Static gravity zones (R/S)** — opaque liquidity "iron walls / floors" from weighted volume distribution. 静态引力区（资金密集的铁壁/铁底）。
- **Dynamic gravity boundaries** — pivot-span + 5-point regression trend channels as elastic price edges. 动态引力边界（枢轴跨度 + 五点回归趋势通道）。
- **Glass dashboard** — S-state × D-state readout, key thresholds, system parameters, and a 5×5 visual matrix (⬤ = live state). 全息仪表盘：静态/动态状态、关键阈值、系统参数、5×5 视觉矩阵。
- **Volume profile + POC** — buy/sell momentum bars and the Point of Control gravity center. 流动性分布图 + 买/卖动能柱 + POC 引力控制点。
- **Smart alerts** — fire on high-confidence or specific state combinations. 极光智能预警（高置信度/特定组合触发）。

Aurora GETS is a "battlefield radar", not a dumb red/green arrow system — use it with the strategies in the usage guide. 它是一套"战场雷达"，不是无脑红绿箭头，请结合使用说明中的策略使用。

## Install

1. Copy `aurora-gets.pine` (the full source, MPL-2.0 header included).
2. TradingView → **Pine Editor → New** → paste → **Add to chart**.
3. For the best look set the chart background to **dark (Solid Dark)**.
   Detailed install + a per-market parameter-tuning guide: [USAGE.md](USAGE.md) · [English: USAGE.en.md](USAGE.en.md).

> Note: the "Intrabar precise" calc mode calls very-small-timeframe (e.g. 15s) volume data and is limited by your TradingView plan — free accounts should use the default **"K-line profile inference"** mode.
> 提示："K线内精确 (Intrabar)" 模式会调用极小周期成交量，受 TradingView 账户权限限制，免费账户建议使用默认的"K线轮廓推演"模式。

## Inputs

Defaults extracted directly from the source. The complete tuning rationale is in [USAGE.md](USAGE.md).

### Engine core
| Input | Default | Notes |
|---|---|---|
| Core inference mode | `K线轮廓推演` | `K线轮廓推演` or `K线内精确 (Intrabar)` |
| Gravity boundary sensitivity | `0.15` | 0.05–0.50. Lower = tighter, higher = smoother |
| Liquidity time-decay factor | `1.0` | 0–5. Recommended 1.0–2.0 |
| Extreme flip stability | `0.50` | 0–2.0. Higher = fewer flickers in ranges |
| Micro timeframe (Intrabar only) | `15S` | only used by the Intrabar mode |
| Trend tracking period | `100` | structural span of the dynamic trend lines |
| Global liquidity period | `25` | lookback window for matrix & volume profile |
| Global ray extension (bars) | `15` | dashed forward projection length, 0 = off |
| Matrix zone transparency | `85` | 0–100 |
| Extreme zone transparency | `85` | 0–100 |

### Strategy A — Matrix extremes
| Input | Default | Notes |
|---|---|---|
| Show matrix resistance zone | `on` | |
| Show matrix support zone | `on` | |
| Liquidity ranking cut | `1` | top-N liquidity zones to draw |
| Enable dashed extension (matrix) | `on` | |

### Strategy B — Absolute extremes
| Input | Default | Notes |
|---|---|---|
| Show absolute resistance zone | `on` | |
| Show absolute support zone | `on` | |
| Enable dashed extension (extremes) | `on` | |

### Structure 1 — Pivot span
| Input | Default | Notes |
|---|---|---|
| Enable pivot-span trend lines | `on` | |
| Enable dashed extension (pivot) | `on` | |
| Upper line color (aurora purple) | `#B518FF` | |
| Lower line color (aurora cyan) | `#00E5FF` | |
| Channel fill color (deep-space blue) | `#2962FF` | |
| Line width | `2` | |
| Line style | `虚线` | `实线 / 虚线 / 点划线` |
| Left confirmation period | `3` | pivot high/low left bars |
| Right confirmation period | `3` | pivot high/low right bars |
| Memory pivot count | `9` | rolling pivots kept |

### Structure 2 — 5-point channel
| Input | Default | Notes |
|---|---|---|
| Enable 5-point channel | `on` | |
| Enable dashed extension (5-point) | `on` | |
| Upper channel color (neon pink) | `#FF00D0` | |
| Lower channel color (mint green) | `#00C853` | |
| Channel line width | `3` | |
| Channel line style | `实线` | `实线 / 虚线 / 点划线` |

### Smart alerts
| Input | Default | Notes |
|---|---|---|
| Enable signal push | `off` | set `on` to allow alerts |
| Trigger mode | `所有高置信度` | `所有高置信度` or `特定组合` |
| Target static structure (1–5) | `1` | S-state for specific-combo mode |
| Target dynamic trend (1–5) | `3` | D-state for specific-combo mode |
| Min confidence threshold % | `70` | 50–90, step 5 |
| Fire only on state change | `on` | de-dup alerts per state |

### Logger
| Input | Default | Notes |
|---|---|---|
| Enable state-tracking panel | `off` | |
| Max log entries | `3` | 1–20 |

### Volume profile
| Input | Default | Notes |
|---|---|---|
| Enable distribution chart | `on` | |
| Distribution precision (levels) | `8` | 4–12 |
| Buy-side color (aurora cyan) | `#00E5FF` | |
| Sell-side color (aurora purple) | `#B518FF` | |
| Draw POC line | `on` | |
| Enable dashed extension (POC) | `on` | |
| POC line color (warning yellow) | `#FFEA00` | |
| POC line width | `2` | 1–5 |

### Glass UI
| Input | Default | Notes |
|---|---|---|
| Show data dashboard | `on` | |
| Show visual matrix map | `on` | |
| Show compact labels (price/threshold) | `on` | |
| Label font size | `10` | 6–50 |
| Enable label anti-overlap | `on` | merges/cascades nearby labels |
| Label merge distance (ATR×) | `0.03` | 0.01–0.10 |
| Label min spacing (ATR×) | `0.12` | 0.05–0.50 |
| Global theme | `深色极光 (Dark)` | `深色极光 (Dark)` / `浅色赛博 (Light)` |
| Panel position | `右上` | 9 positions |
| Panel font size | `10` | 6–50 |
| Timezone offset (Beijing +8) | `8.0` | hours, step 0.5 |

### Copyright panel
| Input | Default | Notes |
|---|---|---|
| Copyright panel font size | `Normal` | `Tiny / Small / Normal / Large` |

## Alerts

Enable **Smart alerts → Enable signal push**, then choose a trigger mode:

- **All high confidence** — fires whenever the interpreted state's confidence ≥ the threshold.
- **Specific combination** — fires only for the exact S-state × D-state you target (e.g. S1/D3 = upward trend-resonance breakout).

Set **Fire only on state change** to de-duplicate so you only get pinged when the state actually flips. Alerts use `alert.freq_once_per_bar_close` and the message includes the state title, confidence %, and signal text.

## License & disclaimer

Mozilla Public License 2.0 — see [LICENSE](../../LICENSE).
Research and education only. Not investment advice. Crypto / futures leverage trading is high-risk; past liquidity behavior does not predict future results. 仅供研究与教育，不构成投资建议。
