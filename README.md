# 极光免费指标集（Aurora Free Indicators）

**木丁西（Mu Dingx）** 的免费开源 TradingView 指标合集 —— 极光量化实验室（AuroraQuant Lab）。

- 实验室 / Lab：https://aqlab.667188.xyz/
- 指标总览：https://aqlab.667188.xyz/indicators/overview/
- OpenMarket：https://openmarket.xyz/chart/user/Mu_Dingx
- Telegram：https://t.me/Mu_Dingx
- 邮箱：PrismPioneer@proton.me

> 仅供研究参考，不构成投资建议。
> 商业指标不在本仓库，详见实验室指标总览。

## 指标一览

| 指标 | 版本 | 平台 | 协议 | 状态 |
|---|---|---|---|---|
| [极光·引力边界追踪系统（Aurora GETS）](indicators/aurora-gets/) | v2.1 | TradingView | MPL-2.0 | 免费开源 — 已发布 |
| [极光Alpha·多维趋势决策系统](indicators/aurora-alpha/) | v1.4（2026-11-09） | TradingView | MPL-2.0 | 免费开源 — 已发布 |
| [极光·全球机构时段猎手 Pro（Aurora Session Hunter）](indicators/aurora-session-hunter/) | v2.0（2026-11-30） | TradingView | MPL-2.0 | 免费开源 — 已发布 |

每个指标一个文件夹，内含：指标源码（`.pine`）、`README.md`（中文说明页）、`readme_cn.md`（中文使用说明）、`readme_en.md`（英文使用说明）、`CHANGELOG.md` 与截图。

## 使用方法

1. 打开对应指标文件夹，复制 `.pine` 文件全部内容；
2. 在 TradingView 打开 **Pine 编辑器 → 新建**，粘贴代码，点击 **添加到图表**；
3. 也可以自行发布为 **Public + Open** —— 步骤见 [docs/HOW-TO-USE.md](docs/HOW-TO-USE.md)。

代码直接可读，无需下载插件、无需账号。详细使用与调参说明见各指标文件夹内的 `readme_cn.md` / `readme_en.md`。

## 仓库结构

```
aurora-free-indicators/
  README.md
  LICENSE                  # MPL-2.0
  CONTRIBUTING.md
  indicators/
    aurora-gets/
      aurora-gets.pine
      README.md            # 中文说明页
      CHANGELOG.md
      readme_cn.md         # 中文使用说明
      readme_en.md         # 英文使用说明
      screenshot-channel.png
      screenshot-dashboard.png
    aurora-alpha/
      aurora-alpha.pine
      README.md
      CHANGELOG.md
      readme_cn.md
      readme_en.md
      screenshot.png
    aurora-session-hunter/
      aurora-session-hunter.pine
      README.md
      CHANGELOG.md
      readme_cn.md
      readme_en.md
      screenshot.png
  docs/
    HOW-TO-USE.md          # TradingView 安装 + 发布步骤
    ADD-NEW-INDICATOR.md   # 如何新增一个免费指标
```

一个仓库放全部免费指标。一个指标一个文件夹，各自有 README / CHANGELOG / 版本 Tag（如 `aurora-alpha-v1.4.0`）。

## 新增指标

见 [docs/ADD-NEW-INDICATOR.md](docs/ADD-NEW-INDICATOR.md)：复制一个指标文件夹并改名，补齐 README（中文）/ readme_cn / readme_en / CHANGELOG，在上表加一行，并打 Tag `名称-vX.Y.Z`。

## 许可证

Mozilla 公共许可协议 2.0（MPL-2.0，保留署名）—— 见 [LICENSE](LICENSE)。

## 免责声明

本仓库指标仅为研究与教育工具，不保证盈利。加密货币 / 期货杠杆交易风险极高，过往信号不代表未来表现。所有点位与信号仅供参考，不构成投资建议，盈亏自负。
