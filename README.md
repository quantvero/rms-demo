# Quantvero RMS — live demo

[![Latest release](https://img.shields.io/github/v/release/quantvero/rms-demo?label=release)](https://github.com/quantvero/rms-demo/releases)
[![Releases](https://img.shields.io/badge/releases-50-2ea043)](CHANGELOG.md)
[![Last update](https://img.shields.io/github/last-commit/quantvero/rms-demo/main?label=last%20update)](https://github.com/quantvero/rms-demo/commits/main)

**[Open the demo →](https://quantvero.github.io/rms-demo/)** · **[What's new](#whats-new)** ·
**[Changelog](CHANGELOG.md)** · **[All releases](https://github.com/quantvero/rms-demo/releases)**

Version 0.19.2 · updated 28 Dec 2026 · 50 releases since 3 Dec 2026

A risk management system for an Indian F&O trading desk: live positions and Greeks, VaR and gap stress, per-trader
drawdown and margin limits, notes-based daily P&L with exchange settlement, broker reconciliation, a hedge report with
recommended hedges, a correlation studio, an alert engine with an action center, and a watchdog that repairs the
system itself.

The demo runs a **fictional desk, "Northwind Derivatives"**: made-up traders, brokers, codes and trades. Every number
on screen was computed by the real RMS engine from those made-up inputs (183 recorded views). It is read-only:
anything that would change data says so.

## What's new

### [v0.19.2](https://github.com/quantvero/rms-demo/releases/tag/v0.19.2) · 28 Dec 2026

- Demo rebuilt from the current RMS code.

### [v0.19.1](https://github.com/quantvero/rms-demo/releases/tag/v0.19.1) · 28 Dec 2026

- Broker accounts: when a broker asks for a new password, the live refresh pauses its logins and the account shows the step that restores it.

### [v0.19.0](https://github.com/quantvero/rms-demo/releases/tag/v0.19.0) · 21 Dec 2026

- Risk: new per-trader alert 'VaR over accumulated profit' - a trader's 1-day 99% VaR is checked against all the profit they have made (all-time P&L after charges plus open P&L); no profit with open risk is a breach. Shown on the VaR breakdown for admin and trader.
- Overnight risk: VaR now runs to the next session's close (weekend and holiday decay counted), replays every past day once, moves option IV with India VIX and starts from exchange settlement prices; the payoff chart shows the real spot, an exact curve, the max loss from tonight's value, an unlimited-loss flag, the next-close curve and the 99% move band; new unlimited-loss, max-loss and risk-jump alerts; a daily VaR backtest with the Basel traffic light.
- Internal improvements.
- Stock prices: daily stock closes are current again for VaR history and spot lookups (they had stopped in May), history is kept adjusted for splits and bonuses, and an unadjusted corporate action can no longer show up as a market crash in VaR.
- Alerts now judge the pull that just landed: the scheduler marks a pull complete before the alert pass, so VaR and loss alerts are no longer up to 30 minutes stale.
- Action Center: a repeating problem now shows as one alert per day with a repeat count, and Silence today holds until the day ends.

Earlier: [v0.18.1](https://github.com/quantvero/rms-demo/releases/tag/v0.18.1) (17 Dec) · [v0.18.0](https://github.com/quantvero/rms-demo/releases/tag/v0.18.0) (17 Dec) · [v0.17.7](https://github.com/quantvero/rms-demo/releases/tag/v0.17.7) (16 Dec) · [v0.17.6](https://github.com/quantvero/rms-demo/releases/tag/v0.17.6) (16 Dec) · [v0.17.5](https://github.com/quantvero/rms-demo/releases/tag/v0.17.5) (16 Dec) · [v0.17.4](https://github.com/quantvero/rms-demo/releases/tag/v0.17.4) (16 Dec) · [v0.17.3](https://github.com/quantvero/rms-demo/releases/tag/v0.17.3) (16 Dec) · [v0.17.2](https://github.com/quantvero/rms-demo/releases/tag/v0.17.2) (16 Dec) · [v0.17.1](https://github.com/quantvero/rms-demo/releases/tag/v0.17.1) (16 Dec) · [v0.17.0](https://github.com/quantvero/rms-demo/releases/tag/v0.17.0) (16 Dec) · [v0.16.4](https://github.com/quantvero/rms-demo/releases/tag/v0.16.4) (16 Dec) · [v0.16.3](https://github.com/quantvero/rms-demo/releases/tag/v0.16.3) (15 Dec) · …

Every release is in **[CHANGELOG.md](CHANGELOG.md)** and on the **[Releases](https://github.com/quantvero/rms-demo/releases)** page.

## What you can try

- **Risk desk view** — dashboard, risk, open positions, margin, daily P&L and performance, reconciliation, alerts.
- **Hedge Report** — exposure by trader and underlying, gap stress, and the auto-hedge card: the option to buy on each
  side (a wing beyond the short strikes, sized to today's loss limit), in shadow mode.
- **Master Risk Studio** — correlation, tail dependence and contagion between books, with a daily brief.
- **Trader and Accounts views** — use the "Demo" button at the bottom right to switch.
- **Settings › Auto-heal** — the watchdog's checks, repairs and history.

## Screenshots

![Risk desk dashboard](docs/admin-dashboard.png)
![Hedge Report with auto-hedge](docs/admin-risk-audit.png)
![Master Risk Studio](docs/admin-master-risk.png)
![Daily P&L](docs/admin-daily-pl.png)
![Open positions](docs/admin-open-positions.png)
![Alerts and Action Center](docs/admin-alerts.png)
![Trader terminal](docs/trader-dashboard.png)

## Self-hosting

The production system runs on Python (Flask, Postgres) with a React front end, pulling positions and margins from the
desk's back office and contract notes from its brokers. The connectors and the deployment are specific to each desk;
to run RMS for your own desk, open an issue on this repository.

## Changelog

50 releases since 3 Dec 2026, newest first, in [CHANGELOG.md](CHANGELOG.md) (also on the
[Releases](https://github.com/quantvero/rms-demo/releases) page). The demo is rebuilt from the current code with every release.
