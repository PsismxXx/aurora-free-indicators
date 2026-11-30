# Aurora Free Indicators | 极光免费指标

Free, open-source TradingView indicators by **Mu Dingx (木丁西)** — AuroraQuant Lab.

免费开源 TradingView 指标合集，作者木丁西（Mu Dingx），极光量化实验室。

- Lab / 实验室：https://aqlab.667188.xyz/
- Indicators overview / 指标总览：https://aqlab.667188.xyz/indicators/overview/
- OpenMarket: https://openmarket.xyz/chart/user/Mu_Dingx
- Telegram: https://t.me/Mu_Dingx
- Email: PrismPioneer@proton.me

> Research only. Not investment advice. 仅供研究，不构成投资建议。
> Commercial indicators are **not** in this repo. 商业指标不在本仓库，见实验室指标总览。

## Indicators / 指标一览

| Indicator | Version | Platform | License | Status |
|---|---|---|---|---|
| [Aurora GETS · Gravity-Edge Tracking System](indicators/aurora-gets/) — 极光·引力边界追踪系统 | v2.1 | TradingView | MPL-2.0 | Free, open source — released |
| [Aurora Alpha · Multi-Dimensional Trend Decision System](indicators/aurora-alpha/) — 极光Alpha·多维趋势决策系统 | v1.4 (2026-11-09) | TradingView | MPL-2.0 | Free, open source — released |
| [Aurora Session Hunter · Global Institutional Session & Liquidity-Sweep Engine](indicators/aurora-session-hunter/) — 极光·全球机构时段猎手 Pro | v2.0 (2026-11-30) | TradingView | MPL-2.0 | Free, open source — released |
| [Aurora Institutional Liquidity Engine](indicators/aurora-institutional-liquidity-engine/) — 极光 · 机构流动性结构引擎 | v1.4 | TradingView | MPL-2.0 | Free, open source, non-repaint |

## How to use / 使用方法

1. Open the indicator folder, copy the `.pine` file.
2. In TradingView, open **Pine Editor → New**, paste the code, click **Add to chart**.
3. Or publish it yourself as **Public + Open** on TradingView — see [docs/HOW-TO-USE.md](docs/HOW-TO-USE.md).

No download, no plugin, no account needed to read the code. 代码直接可读，不用下载插件。

## Repo structure / 仓库结构

```
aurora-free-indicators/
  README.md
  LICENSE                  # MPL-2.0
  CONTRIBUTING.md
  indicators/
    aurora-gets/
      aurora-gets.pine
      README.md
      CHANGELOG.md
      USAGE.md
      USAGE.en.md
      screenshot-channel.png
      screenshot-dashboard.png
    aurora-alpha/
      aurora-alpha.pine
      README.md
      CHANGELOG.md
      USAGE.md
      USAGE.en.md
      screenshot.png
    aurora-session-hunter/
      aurora-session-hunter.pine
      README.md
      CHANGELOG.md
      USAGE.md
      USAGE.en.md
      screenshot.png
    aurora-institutional-liquidity-engine/
      aurora-institutional-liquidity-engine.pine
      README.md
      CHANGELOG.md
  docs/
    HOW-TO-USE.md          # TradingView install + publish steps
    ADD-NEW-INDICATOR.md   # How to add the 3rd free indicator
```

One repo for all free indicators. Each indicator is one folder, with its own README and CHANGELOG, and its own version tag — e.g. `aurora-alpha-v1.4.0`.

一个仓库放全部免费指标。一个指标一个文件夹，各自有 README / CHANGELOG / 版本 Tag。

## Adding a new indicator / 新增指标

See [docs/ADD-NEW-INDICATOR.md](docs/ADD-NEW-INDICATOR.md). Copy one indicator folder, rename it, update its README / CHANGELOG, add one row to the table above, and tag it `name-vX.Y.Z`.

## License / 许可

Mozilla Public License 2.0 — see [LICENSE](LICENSE).

## Disclaimer / 免责声明

Indicators are tools for research and education. They do not guarantee profit. Trading leveraged crypto / futures is high-risk. Past signals do not predict future results.

指标仅为研究与教育工具，不保证盈利。杠杆交易高风险，过往信号不代表未来表现。
