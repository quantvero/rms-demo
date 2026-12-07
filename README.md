# Quantvero RMS — live demo

**[Open the demo →](https://quantvero.github.io/rms-demo/)** · version 0.2.0 · updated 2026-12-07

A risk management system for an Indian F&O trading desk: live positions and Greeks, VaR and gap stress, per-trader
drawdown and margin limits, notes-based daily P&L with exchange settlement, broker reconciliation, a hedge report with
recommended hedges, a correlation studio, an alert engine with an action center, and a watchdog that repairs the
system itself.

The demo runs a **fictional desk, "Northwind Derivatives"**: made-up traders, brokers, codes and trades. Every number
on screen was computed by the real RMS engine from those made-up inputs (126 recorded views). It is read-only:
anything that would change data says so.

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

See [CHANGELOG.md](CHANGELOG.md). The demo is rebuilt from the current code with every release.
