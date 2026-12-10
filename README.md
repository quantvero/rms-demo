# Quantvero RMS — live demo

[![Latest release](https://img.shields.io/github/v/release/quantvero/rms-demo?label=release)](https://github.com/quantvero/rms-demo/releases)
[![Releases](https://img.shields.io/badge/releases-14-2ea043)](CHANGELOG.md)
[![Last update](https://img.shields.io/github/last-commit/quantvero/rms-demo/main?label=last%20update)](https://github.com/quantvero/rms-demo/commits/main)

**[Open the demo →](https://quantvero.github.io/rms-demo/)** · **[What's new](#whats-new)** ·
**[Changelog](CHANGELOG.md)** · **[All releases](https://github.com/quantvero/rms-demo/releases)**

Version 0.9.0 · updated 10 Dec 2026 · 14 releases since 3 Dec 2026

A risk management system for an Indian F&O trading desk: live positions and Greeks, VaR and gap stress, per-trader
drawdown and margin limits, notes-based daily P&L with exchange settlement, broker reconciliation, a hedge report with
recommended hedges, a correlation studio, an alert engine with an action center, and a watchdog that repairs the
system itself.

The demo runs a **fictional desk, "Northwind Derivatives"**: made-up traders, brokers, codes and trades. Every number
on screen was computed by the real RMS engine from those made-up inputs (183 recorded views). It is read-only:
anything that would change data says so.

## What's new

### [v0.9.0](https://github.com/quantvero/rms-demo/releases/tag/v0.9.0) · 10 Dec 2026

- Risk > SPAN Wings: an account the back office does not carry is read from the broker's own web login and gets its own card; every card is titled trader and broker account, with where its positions came from and when; a contents list beside the cards jumps to each one.

### [v0.8.2](https://github.com/quantvero/rms-demo/releases/tag/v0.8.2) · 10 Dec 2026

- Risk > SPAN Wings: an account the back office reports under two codes (an old and a new code of the same broker) is one card, its legs together and its margin counted once, with both codes in the header; no book is left out by default.

### [v0.8.1](https://github.com/quantvero/rms-demo/releases/tag/v0.8.1) · 9 Dec 2026

- The Firm button on P&L & Performance is the admin's only; Role Settings no longer lists the merged Performance Analytics tab as a separate row.
- The Risk Manager's Overview loads from its own data, so unticking Traders no longer blanks it; the trader picker follows the Trader Terminal tick and the header index ticker shows on the risk desk.

Earlier: [v0.8.0](https://github.com/quantvero/rms-demo/releases/tag/v0.8.0) (9 Dec) · [v0.7.0](https://github.com/quantvero/rms-demo/releases/tag/v0.7.0) (9 Dec) · [v0.6.0](https://github.com/quantvero/rms-demo/releases/tag/v0.6.0) (8 Dec) · [v0.5.2](https://github.com/quantvero/rms-demo/releases/tag/v0.5.2) (8 Dec) · [v0.5.1](https://github.com/quantvero/rms-demo/releases/tag/v0.5.1) (8 Dec) · [v0.5.0](https://github.com/quantvero/rms-demo/releases/tag/v0.5.0) (8 Dec) · [v0.4.0](https://github.com/quantvero/rms-demo/releases/tag/v0.4.0) (8 Dec) · [v0.3.1](https://github.com/quantvero/rms-demo/releases/tag/v0.3.1) (7 Dec) · [v0.3.0](https://github.com/quantvero/rms-demo/releases/tag/v0.3.0) (7 Dec) · [v0.2.0](https://github.com/quantvero/rms-demo/releases/tag/v0.2.0) (7 Dec) · [v0.1.0](https://github.com/quantvero/rms-demo/releases/tag/v0.1.0) (3 Dec)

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

14 releases since 3 Dec 2026, newest first, in [CHANGELOG.md](CHANGELOG.md) (also on the
[Releases](https://github.com/quantvero/rms-demo/releases) page). The demo is rebuilt from the current code with every release.
