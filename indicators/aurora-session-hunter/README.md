# Aurora Session Hunter — Global Institutional Session & Liquidity-Sweep Engine | 极光·全球机构时段猎手 Pro

**Version:** v2.0 (2026-11-30)
**Platform:** TradingView (Pine Script v6)
**License:** MPL-2.0
**Price:** Free, open source
**Markets:** crypto (native) · FX · gold · US index futures (see [USAGE.md](USAGE.md) §3)

> Institutional session windows × liquidity-pool targeting × sweep (fakeout) detection × dynamic risk-management references × real-time radar dashboard,
> built for the 7×24 crypto market with built-in weekend filtering and UTC 00:00 daily-open reference.
> 机构时段 × 流动性池定位 × 插针扫荡识别 × 动态风控参考 × 实时雷达看板，
> 面向 7×24 虚拟货币市场，内置周末过滤与 UTC 00:00 日线开盘基准。

## Screenshot

![Aurora Session Hunter Pro dashboard](screenshot.png)

## What it does

- **3 global institutional sessions** (Asia / London / New York) with live range-% boxes, kill zones (default: London + NY), and a "⚠high-consumption" over-extension warning. 三大机构时段箱体（亚/欧/美）+ 猎杀区 + 高耗预警。
- **Liquidity levels** — prior-session highs/lows, 50% EQ midline, current-session extremes, and the UTC 00:00 daily open as the crypto bull/bear line. 前时段高低点、50% 中轴、当前时段极值与 UTC 00:00 日线开盘基准线。
- **Liquidity-sweep (fakeout) engine** — a wick through a prior high/low that closes back inside is a valid sweep; signals are auto-graded normal or "⚡strong" using MTF trend (EMA + ADX) and relative volume. 流动性扫荡引擎：影线插针收回判定为有效扫荡，结合高周期趋势与量能自动分级（普通 / ⚡强共振）。
- **Dynamic risk references** — per signal: SL (ATR-buffered), TP1 (50% EQ) and TP2 (opposite side), with R:R shown in hover cards, kept for 60 bars. 动态风控参考位：SL / TP1（中轴）/ TP2（对侧），悬停卡显示盈亏比。
- **Frosted-glass dashboard** — MTF trend + ADX, UTC deviation, single-bar ATR vol, relative volume 🔥, nearest un-swept "magnets" above/below, per-session status, and a one-line action callout with deep hover forecast. 毛玻璃状态仪表盘：高周期趋势、UTC 偏离、波动率、量能、上下方未扫流动性磁铁、三大时段状态与综合诊断。
- **EMA ×5 + BTC-tuned BOLL** — 9/21/55/144/200 presets (default: 200 only) and a no-fill BOLL (12 / 2.0) tuned for BTC contracts. 5 轨 EMA（默认仅 200 牛熊线）+ BTC 高敏无底纹布林带（12 / 2.0）。
- **Smart alerts** — 3 alert conditions + JSON Webhook payload on bar-close only (symbol, tf, side, grade, SL/TP1/TP2), ideal for Telegram bot automation. 三种警报条件 + 收盘确认的 JSON Webhook 推送（可接 Telegram 机器人）。
- **Timezone engine with DST auto-adjust** and crypto-native weekend filter. 原生时区防错位引擎（自动冬夏令时）与币圈周末过滤。

Use it with the decision checklists and four classic strategies in [USAGE.md](USAGE.md) · [English: USAGE.en.md](USAGE.en.md).

## Install

1. Copy `aurora-session-hunter.pine` (the full source, MPL-2.0 header included).
2. TradingView → **Pine Editor → New** → paste → **Save** → **Add to chart**.
3. Best on a **dark theme** (pure black / dark blue-gray) with an intraday chart (15m or 1H recommended).

> Note: session boxes only make sense on intraday timeframes (1m–4H). On daily+ charts the engine auto-dorms and the dashboard shows a friendly hint. 时段箱体仅在日内周期（1m–4H）有效，日线及以上自动休眠。

## Inputs

131 inputs, extracted directly from the source, grouped exactly as in the settings panel. Full tuning rationale: [USAGE.md](USAGE.md) §3.

### 01 · Global & Crypto-Adapted Settings (12)

| Input | Default | Notes |
|---|---|---|
| 基准时区 | `America/New_York` | `NY / UTC / 上海 / 伦敦`，自动适配冬夏令时 |
| 手动时区微调（小时） | `0` | −12 to 12，内置取模防错位 |
| 过滤周末无效机构时段 | `on` | 币圈专属，屏蔽 UTC 周六/日 |
| 显示 UTC 00:00 日线开盘价基准线 | `on` | 虚拟货币核心多空分界线 |
| ↳ UTC 开盘线颜色 | `#FFD600` | 20% 透明 |
| 显示时段箱体区域 | `on` | |
| 显示开/收盘时间标签 | `on` | |
| 显示高低点与中轴水平线 | `on` | |
| 显示高低点文字标签 | `on` | |
| 在箱体顶部显示振幅%与波动预警 | `on` | 含 "⚠高耗" 预警 |
| ↳ 历史平均振幅统计天数 | `14` | 3–60 |
| 开收盘标签模式 | `开盘 + 收盘` | `仅开盘 / 仅收盘 / 开盘+收盘` |

### 02 · Aurora Visual & Anti-Overlap Layout (7)

| Input | Default | Notes |
|---|---|---|
| K线界面文字大小 | `正常` | `极小/小号/正常/大号/超大` |
| 前时段线型 | `实线` | `实线/虚线/点线` |
| 当前时段线型 | `虚线` | `实线/虚线/点线` |
| 前时段线宽 | `2` | 1–4 |
| 当前时段线宽 | `1` | 1–4 |
| 水平线标签向右偏移（K线数） | `10` | 2–50 |
| 标签离K线垂直安全距离（ATR 倍数） | `1.1` | 0.2–5.0，越大越不遮挡影线 |

### 03 · Liquidity Sweep & Multi-Dimensional Filters (12)

| Input | Default | Notes |
|---|---|---|
| 启用前时段流动性扫荡（Sweep）信号 | `on` | 核心信号引擎 |
| ↳ 严格过滤模式 | `off` | 仅保留 ⚡强共振信号 |
| ↳ 看涨扫低颜色（极光翡翠绿） | `#1BFF9E` | |
| 看跌扫高颜色（极光烈焰红） | `#FF1744` | |
| 高周期趋势过滤框架（MTF） | `60` | 默认 1H 框架 |
| ↳ MTF 快线 EMA | `21` | 5–100 |
| 慢线 EMA | `55` | 10–200 |
| ↳ ADX 趋势强度阈值 | `18` | 5–50 |
| ↳ 扫荡K线放量倍数（对比20均量） | `1.4` | 0.8–5.0 |
| 绘制最新扫荡信号的动态止损/止盈参考位 | `on` | 60 根K线内有效 |
| ↳ 动态止损缓冲（ATR 倍数） | `0.5` | 0.1–3.0 |
| 启用收盘确认 Webhook JSON 警报推送 | `on` | 仅收盘触发 |

### 04 · Aurora Status Dashboard (3)

| Input | Default | Notes |
|---|---|---|
| 显示毛玻璃状态仪表盘 | `on` | |
| 仪表盘位置 | `右上角` | 四角可选 |
| 仪表盘字体大小 | `正常` | 五档 |

### 05 · Asia Session (25)

| Input | Default | Notes |
|---|---|---|
| 启用亚洲时段 | `on` | 极光电青 |
| ↳ 显示底纹填充 | `on` | |
| 填充颜色 | `#00F5FF` | 95% 透明 |
| ↳ 显示边框 | `on` | |
| 边框颜色 | `#00F5FF` | 65% 透明 |
| 前高/前低极光线条颜色 | `#00F5FF` | |
| ↳ 开始时间（时） | `19` | 0–23，基准时区 |
| 开始时间（分） | `0` | 0–59 |
| ↳ 结束时间（时） | `5` | 0–23 |
| 结束时间（分） | `0` | 0–59 |
| 显示亚洲猎杀区（Kill Zone） | `off` | 亚盘 KZ 默认关 |
| ↳ KZ 底纹填充 | `on` | |
| KZ 填充颜色 | `#18F4FF` | 92% 透明 |
| ↳ KZ 边框 | `on` | |
| KZ 边框颜色 | `#18F4FF` | 55% 透明 |
| KZ 开始时间（时） | `19` | 0–23 |
| KZ 开始时间（分） | `0` | 0–59 |
| KZ 结束时间（时） | `22` | 0–23 |
| KZ 结束时间（分） | `0` | 0–59 |
| 显示亚洲时段关键流动性位 | `on` | |
| ↳ 显示前一时段 | `on` | |
| 显示当前时段 | `off` | |
| ↳ 显示高点 | `on` | |
| 显示低点 | `on` | |
| 显示 50% 中轴 | `on` | |

### 06 · London Session (25)

| Input | Default | Notes |
|---|---|---|
| 启用伦敦时段 | `on` | 极光霓虹紫 |
| ↳ 显示底纹填充 | `on` | |
| 填充颜色 | `#D946EF` | 95% 透明 |
| ↳ 显示边框 | `on` | |
| 边框颜色 | `#D946EF` | 65% 透明 |
| 前高/前低极光线条颜色 | `#E879F9` | |
| ↳ 开始时间（时） | `3` | 0–23，基准时区 |
| 开始时间（分） | `0` | 0–59 |
| ↳ 结束时间（时） | `12` | 0–23 |
| 结束时间（分） | `0` | 0–59 |
| 显示伦敦猎杀区（Kill Zone） | `on` | 默认开启 |
| ↳ KZ 底纹填充 | `on` | |
| KZ 填充颜色 | `#E879F9` | 92% 透明 |
| ↳ KZ 边框 | `on` | |
| KZ 边框颜色 | `#E879F9` | 55% 透明 |
| KZ 开始时间（时） | `2` | 0–23 |
| KZ 开始时间（分） | `0` | 0–59 |
| KZ 结束时间（时） | `5` | 0–23 |
| KZ 结束时间（分） | `0` | 0–59 |
| 显示伦敦时段关键流动性位 | `on` | |
| ↳ 显示前一时段 | `on` | |
| 显示当前时段 | `off` | |
| ↳ 显示高点 | `on` | |
| 显示低点 | `on` | |
| 显示 50% 中轴 | `off` | |

### 07 · New York Session (25)

| Input | Default | Notes |
|---|---|---|
| 启用纽约时段 | `on` | 极光霓虹粉 |
| ↳ 显示底纹填充 | `on` | |
| 填充颜色 | `#FF2E7E` | 95% 透明 |
| ↳ 显示边框 | `on` | |
| 边框颜色 | `#FF2E7E` | 65% 透明 |
| 前高/前低极光线条颜色 | `#FF2E93` | |
| ↳ 开始时间（时） | `8` | 0–23，基准时区 |
| 开始时间（分） | `0` | 0–59 |
| ↳ 结束时间（时） | `17` | 0–23 |
| 结束时间（分） | `0` | 0–59 |
| 显示纽约猎杀区（Kill Zone） | `on` | 默认开启 |
| ↳ KZ 底纹填充 | `on` | |
| KZ 填充颜色 | `#FF6BB5` | 92% 透明 |
| ↳ KZ 边框 | `on` | |
| KZ 边框颜色 | `#FF6BB5` | 55% 透明 |
| KZ 开始时间（时） | `7` | 0–23 |
| KZ 开始时间（分） | `0` | 0–59 |
| KZ 结束时间（时） | `10` | 0–23 |
| KZ 结束时间（分） | `0` | 0–59 |
| 显示纽约时段关键流动性位 | `on` | |
| ↳ 显示前一时段 | `on` | |
| 显示当前时段 | `off` | |
| ↳ 显示高点 | `on` | |
| 显示低点 | `on` | |
| 显示 50% 中轴 | `off` | |

### 08 · EMA & BOLL Modules (21)

| Input | Default | Notes |
|---|---|---|
| EMA 1 显示 | `off` | |
| ↳ EMA 1 周期 | `9` | 1–500 |
| ↳ EMA 1 颜色 | `#00F5FF` | |
| EMA 2 显示 | `off` | |
| ↳ EMA 2 周期 | `21` | 1–500 |
| ↳ EMA 2 颜色 | `#1BFF9E` | |
| EMA 3 显示 | `off` | |
| ↳ EMA 3 周期 | `55` | 1–500 |
| ↳ EMA 3 颜色 | `#B57BFF` | |
| EMA 4 显示 | `off` | |
| ↳ EMA 4 周期 | `144` | 1–500 |
| ↳ EMA 4 颜色 | `#FF6BB5` | |
| EMA 5 显示（默认牛熊线） | `on` | 加粗金色 |
| ↳ EMA 5 周期 | `200` | 1–1000 |
| ↳ EMA 5 颜色 | `#FFD600` | |
| 显示 BTC 适配极光布林带（无底纹） | `on` | |
| ↳ BOLL 周期 | `12` | 2–200，BTC 合约高敏 |
| 标准差倍数 | `2.0` | 0.5–5.0 |
| 上轨颜色 | `#00E5FF` | 20% 透明 |
| 中轨颜色 | `#B57BFF` | 35% 透明 |
| 下轨颜色 | `#FF2E7E` | 20% 透明 |

### Copyright Panel (1)

| Input | Default | Notes |
|---|---|---|
| 版权署名面板字号 | `Normal` | `Tiny/Small/Normal/Large`，MPL-2.0 · 保留署名 |

## Alerts

- **3 alert conditions**: 看涨流动性扫荡（扫前低收回）/ 看跌流动性扫荡（扫前高回落）/ 强共振扫荡（⚡）。Trigger frequency: **Once Per Bar Close**.
- **JSON Webhook** (for Telegram bots / quant automation): any `alert()` call fires a structured payload on bar close:

```json
{"indicator":"Aurora Session Pro v2.0","symbol":"BTCUSDT","tf":"60","side":"LONG","grade":"STRONG","target":"亚低","price":65000.0,"sl":64820.0,"tp1":64950.0,"tp2":64500.0}
```

- `side`: LONG (bull sweep) / SHORT (bear sweep); `grade`: STRONG / NORMAL; `target`: the swept liquidity pool.

## License & disclaimer

Mozilla Public License 2.0, **attribution required** — see [LICENSE](../../LICENSE).
Research and education only. Not investment advice. Crypto / futures leverage trading is high-risk; past liquidity behavior does not predict future results. 仅供量化研究与辅助看盘参考，不构成投资建议，盈亏自负。
