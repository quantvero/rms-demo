# Changelog

All notable changes to Quantvero RMS, newest first. Versions follow semver.

## 0.5.2 — 2026-12-08

- P&L match > code map: columns now run CP code, broker, trader code per exchange (NSE, BSE; MCX when present), then RMS trader; each code is placed by the trades it actually carries, shows whether the back-office file and RMS each report it (hover for the detail), and a per-broker code legend fills itself as new codes appear.

## 0.5.1 — 2026-12-08

- Risk > SPAN Wings: hover tips on every figure, column and tag, a sidebar tip for the tab, and a 'How to read & decide' panel (which pick to take when, expiry-day wings, file price vs live, gap to the broker's margin).

## 0.5.0 — 2026-12-08

- Risk > SPAN Wings: each account's open index book is margined on the exchange's SPAN file, with the long wings the desk could add (2%, 4% or 6% beyond every unprotected short), their cost, the margin they free and the exact contracts to buy; a trader sees only their own account.

## 0.4.0 — 2026-12-08

- P&L & Performance opens with a banner listing days whose contract note is short or not yet received, and each trader's row is marked with his provisional days.
- Alerts are tiered: live risk alerts are raised only after the condition has held for a few minutes and close only after it has been clear for 15 minutes (one alert per episode, not one every few minutes); a giveback is critical only on a real loss; monthly reconciliation problems must persist 24 hours before they alert; a failed back-office sync retries itself and alerts only after a full day of failures, as a warning.
- Action Center: one Slack post per problem (no escalation for an alert already posted, 'fixed itself' only for alerts that reached Slack); a successful auto-heal repair no longer raises an alert; rows nobody can act on close by themselves; the header shows the share of alerts handled automatically over the last 7 days.
- A broker account that changed hands is marked provisional only for the trader who held it on that date.

## 0.3.1 — 2026-12-07

- Demo rebuilt from the current RMS code.

## 0.3.0 — 2026-12-07

- Role Settings has a Risk Manager role, and that login opens a risk console for trades, risk and trader follow-up.

## 0.2.0 — 2026-12-07

- P&L Match lists each back-office client code and trader code, with the trader it maps to.
- Expiry-day settlement is counted once in Daily P&L.
- Trade-basis P&L Match puts the back-office sheet gap back so the desk figure matches the sheet.

## 0.1.0 — 2026-12-03

- First public demo of Quantvero RMS.

