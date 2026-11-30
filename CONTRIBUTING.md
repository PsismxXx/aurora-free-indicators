# Contributing

## Rules

1. **Free indicators only.** Do not add commercial / invite-only code to this public repo.
2. **One indicator = one folder** under `indicators/`, named in lowercase with hyphens, e.g. `aurora-alpha/`.
3. Every indicator folder must have:
   - `<name>.pine` — the full source, with the MPL-2.0 header at the top
   - `README.md` — what it does, markets, inputs, how to install
   - `CHANGELOG.md` — version history, newest first
4. **English first.** Indicator names, inputs, tooltips and README headings in English. Chinese explanation may follow below.
5. **No repaint / no future function** for free indicators, unless the README says otherwise and explains why.
6. **No secrets.** No API keys, no TradingView usernames/passwords, no private links.

## Versioning

Tag per indicator, not per repo:

```
aurora-alpha-v1.4.0
aurora-institutional-liquidity-engine-v1.4.0
```

Bump the version in the `.pine` header, the folder README, and the folder CHANGELOG in the same commit.

## Pull requests

- One PR per indicator / per change.
- Describe what changed on the chart, which market / timeframe you tested, and attach a screenshot if the visuals changed.
- Keep the diff small. Do not reformat the whole file in the same PR as a logic change.
