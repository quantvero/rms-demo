# Quantvero RMS — live demo

[![Latest release](https://img.shields.io/github/v/release/quantvero/rms-demo?label=release)](https://github.com/quantvero/rms-demo/releases)
[![Releases](https://img.shields.io/badge/releases-60-2ea043)](CHANGELOG.md)
[![Last update](https://img.shields.io/github/last-commit/quantvero/rms-demo/main?label=last%20update)](https://github.com/quantvero/rms-demo/commits/main)

**[Open the demo →](https://quantvero.github.io/rms-demo/)** · **[What's new](#whats-new)** ·
**[Changelog](CHANGELOG.md)** · **[All releases](https://github.com/quantvero/rms-demo/releases)**

Version 0.24.1 · updated 29 Dec 2026 · 60 releases since 3 Dec 2026

A risk management system for an Indian F&O trading desk: live positions and Greeks, VaR and gap stress, per-trader
drawdown and margin limits, notes-based daily P&L with exchange settlement, broker reconciliation, a hedge report with
recommended hedges, a correlation studio, an alert engine with an action center, and a watchdog that repairs the
system itself.

The demo runs a **fictional desk, "Northwind Derivatives"**: made-up traders, brokers, codes and trades. Every number
on screen was computed by the real RMS engine from those made-up inputs (243 recorded views). It is read-only:
anything that would change data says so.

## What's new

### [v0.24.1](https://github.com/quantvero/rms-demo/releases/tag/v0.24.1) · 29 Dec 2026

- Portfolio Lab: one tab bar with shared filters; What-if and Optimiser merged into one tab with per-pod sliders, an efficient frontier and a before/after impact view; Firm VaR adds a contribution waterfall and a pod correlation heatmap; Greeks adds an exposure matrix and a payoff curve; Liquidity adds an exit ladder and status per leg; Scenarios add severity cards and a pods-by-events table.

### [v0.24.0](https://github.com/quantvero/rms-demo/releases/tag/v0.24.0) · 29 Dec 2026

- Portfolio Lab: hover or tap any column header or tile for a plain-words explanation of the figure.

### [v0.23.0](https://github.com/quantvero/rms-demo/releases/tag/v0.23.0) · 29 Dec 2026

- Portfolio Lab: pod statistics, firm and rest-of-day VaR, Greeks, liquidity, vol surface, stress scenarios, research against backtests, what-if and a suggested margin split.
- Trader view: a Risk depth tab with the trader's own Greeks by strike and expiry, liquidity, named shocks and rest-of-day VaR.
- Demo: open positions roll to a live contract month, and a fictional market history now feeds VaR, Greeks, the vol surface and the Research page.

Earlier: [v0.22.0](https://github.com/quantvero/rms-demo/releases/tag/v0.22.0) (29 Dec) · [v0.21.0](https://github.com/quantvero/rms-demo/releases/tag/v0.21.0) (28 Dec) · [v0.20.3](https://github.com/quantvero/rms-demo/releases/tag/v0.20.3) (28 Dec) · [v0.20.2](https://github.com/quantvero/rms-demo/releases/tag/v0.20.2) (28 Dec) · [v0.20.1](https://github.com/quantvero/rms-demo/releases/tag/v0.20.1) (28 Dec) · [v0.20.0](https://github.com/quantvero/rms-demo/releases/tag/v0.20.0) (28 Dec) · [v0.19.3](https://github.com/quantvero/rms-demo/releases/tag/v0.19.3) (28 Dec) · [v0.19.2](https://github.com/quantvero/rms-demo/releases/tag/v0.19.2) (28 Dec) · [v0.19.1](https://github.com/quantvero/rms-demo/releases/tag/v0.19.1) (28 Dec) · [v0.19.0](https://github.com/quantvero/rms-demo/releases/tag/v0.19.0) (21 Dec) · [v0.18.1](https://github.com/quantvero/rms-demo/releases/tag/v0.18.1) (17 Dec) · [v0.18.0](https://github.com/quantvero/rms-demo/releases/tag/v0.18.0) (17 Dec) · …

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

60 releases since 3 Dec 2026, newest first, in [CHANGELOG.md](CHANGELOG.md) (also on the
[Releases](https://github.com/quantvero/rms-demo/releases) page). The demo is rebuilt from the current code with every release.
