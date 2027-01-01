# Changelog

All notable changes to Quantvero RMS, newest first. Versions follow semver.

## 0.26.0 — 2027-01-01

- Trader Analysis: a second AI model re-checks every number in each assessment and the page shows what it found.
- Trader Analysis: when the main AI model is unavailable, a second model writes the assessment and the page names which one did.

## 0.25.0 — 2027-01-01

- Internal improvements.

## 0.24.2 — 2026-12-29

- Portfolio Lab: every What-if and Optimiser tile, pod row, candidate field and button now explains itself on hover, with the tile's own before-to-after reading.

## 0.24.1 — 2026-12-29

- Portfolio Lab: one tab bar with shared filters; What-if and Optimiser merged into one tab with per-pod sliders, an efficient frontier and a before/after impact view; Firm VaR adds a contribution waterfall and a pod correlation heatmap; Greeks adds an exposure matrix and a payoff curve; Liquidity adds an exit ladder and status per leg; Scenarios add severity cards and a pods-by-events table.

## 0.24.0 — 2026-12-29

- Portfolio Lab: hover or tap any column header or tile for a plain-words explanation of the figure.

## 0.23.0 — 2026-12-29

- Portfolio Lab: pod statistics, firm and rest-of-day VaR, Greeks, liquidity, vol surface, stress scenarios, research against backtests, what-if and a suggested margin split.
- Trader view: a Risk depth tab with the trader's own Greeks by strike and expiry, liquidity, named shocks and rest-of-day VaR.
- Demo: open positions roll to a live contract month, and a fictional market history now feeds VaR, Greeks, the vol surface and the Research page.

## 0.22.0 — 2026-12-29

- Internal improvements.

## 0.21.0 — 2026-12-28

- Internal improvements.

## 0.20.3 — 2026-12-28

- Internal improvements.

## 0.20.2 — 2026-12-28

- Internal improvements.

## 0.20.1 — 2026-12-28

- Internal improvements.
- Reconciliation: a contract note uploaded before a weekend or holiday is found on the first check, and the note-missing alert waits for the full folder search.

## 0.20.0 — 2026-12-28

- A firm-wide VaR alert watches every open position together against firm capital, with warning and critical levels in Settings.
- P&L & Performance has a period picker (financial year, calendar year, since start), a by-year table, margin used with return on margin used, and a per-trade win rate.
- Internal improvements.

## 0.19.3 — 2026-12-28

- Demo rebuilt from the current RMS code.

## 0.19.2 — 2026-12-28

- Demo rebuilt from the current RMS code.

## 0.19.1 — 2026-12-28

- Broker accounts: when a broker asks for a new password, the live refresh pauses its logins and the account shows the step that restores it.

## 0.19.0 — 2026-12-21

- Risk: new per-trader alert 'VaR over accumulated profit' - a trader's 1-day 99% VaR is checked against all the profit they have made (all-time P&L after charges plus open P&L); no profit with open risk is a breach. Shown on the VaR breakdown for admin and trader.
- Overnight risk: VaR now runs to the next session's close (weekend and holiday decay counted), replays every past day once, moves option IV with India VIX and starts from exchange settlement prices; the payoff chart shows the real spot, an exact curve, the max loss from tonight's value, an unlimited-loss flag, the next-close curve and the 99% move band; new unlimited-loss, max-loss and risk-jump alerts; a daily VaR backtest with the Basel traffic light.
- Internal improvements.
- Stock prices: daily stock closes are current again for VaR history and spot lookups (they had stopped in May), history is kept adjusted for splits and bonuses, and an unadjusted corporate action can no longer show up as a market crash in VaR.
- Alerts now judge the pull that just landed: the scheduler marks a pull complete before the alert pass, so VaR and loss alerts are no longer up to 30 minutes stale.
- Action Center: a repeating problem now shows as one alert per day with a repeat count, and Silence today holds until the day ends.

## 0.18.1 — 2026-12-17

- Internal improvements.

## 0.18.0 — 2026-12-17

- Internal improvements.

## 0.17.7 — 2026-12-16

- Demo rebuilt from the current RMS code.

## 0.17.6 — 2026-12-16

- Internal improvements.

## 0.17.5 — 2026-12-16

- Internal improvements.

## 0.17.4 — 2026-12-16

- Demo rebuilt from the current RMS code.

## 0.17.3 — 2026-12-16

- Updated Risk desk and trader screens.

## 0.17.2 — 2026-12-16

- Internal improvements.

## 0.17.1 — 2026-12-16

- Internal improvements.

## 0.17.0 — 2026-12-16

- Internal improvements.

## 0.16.4 — 2026-12-16

- Demo rebuilt from the current RMS code.

## 0.16.3 — 2026-12-15

- Updated Risk desk and trader screens.

## 0.16.2 — 2026-12-15

- Demo rebuilt from the current RMS code.

## 0.16.1 — 2026-12-15

- Demo rebuilt from the current RMS code.

## 0.16.0 — 2026-12-15

- Internal improvements.
- A broker price sent in paise no longer creates false losses or gains in day P&L, drawdown, giveback or option-leg checks, before the open or when the broker's totals drift a little from its legs.

## 0.15.0 — 2026-12-15

- Improve RMS tab in the Action Center: alert families of the last 30 days ranked by how often they needed a person, with the main cause, the permanent fix, what the desk did when closing them, and a status and note per family.
- Every alert now reads as four plain lines (Issue, Cause, Action, Owner) with a Copy button to paste it to whoever has to act; the full original text stays under Full detail, and Slack posts use the same short form.

## 0.14.1 — 2026-12-15

- Demo rebuilt from the current RMS code.

## 0.14.0 — 2026-12-14

- Strategy Flowchart: a Download PDF button saves the page as a PDF, with every section, page numbers, clickable section links and the build time in the footer.

## 0.13.1 — 2026-12-14

- Updated Risk desk screens.

## 0.13.0 — 2026-12-14

- Daily P&L holds a contract note that arrives more than a week after its trade date and adds trades to a day that is already booked, and raises an alert naming its trades, until someone releases it.

## 0.12.3 — 2026-12-12

- Database maintenance can no longer freeze the portals: live-price reads wait at most 5 seconds for a table lock, then show the last pulled prices.

## 0.12.2 — 2026-12-12

- The weekly full P&L rebuild now runs on Saturdays the server is on, in its own process; a missed Saturday carries forward to the next, so trading days never carry its load.

## 0.12.1 — 2026-12-11

- The weekly full P&L rebuild finishes in one evening: contract-note text is cached and new notes are read by three worker processes.

## 0.12.0 — 2026-12-11

- Auto-heal checks that every portal answers within 10 seconds and is not stalled on memory, and that the weekly rebuild is current; before any restart it saves a thread dump and names the code the process was stuck in.
- Admin console no longer freezes during the weekly full-history P&L rebuild: the rebuild runs in its own process after market hours, with its own memory budget, and waits for any running daily build.

## 0.11.0 — 2026-12-11

- Portfolio VaR also shows as a % of the trader's assigned margin.

## 0.10.4 — 2026-12-11

- Updated Risk desk and trader screens.

## 0.10.3 — 2026-12-10

- Expired option legs carry no VaR after the close, and after-hours risk uses the index's last real price.

## 0.10.2 — 2026-12-10

- Updated Risk desk screens.

## 0.10.1 — 2026-12-10

- Demo rebuilt from the current RMS code.

## 0.10.0 — 2026-12-10

- Portfolio VaR shows its formula and, per trader, the working (spot, past days, move at VaR, Expected Shortfall, biggest legs).
- Trader risk summary has a ₹ Full / Cr·L switch so amounts read as ₹70 Cr.
- Portfolio VaR is each trader's own 1-day 99% VaR: legs add up to it, and indices move together in every scenario.

## 0.9.3 — 2026-12-10

- Updated Risk desk and trader screens.
- Updated Risk desk screens.

## 0.9.2 — 2026-12-10

- Delta Neutral: a trader's second broker account (web-login book) now counts in net delta and the hedge; an older snapshot is used as the start-of-day book with expired contracts dropped and its time shown.

## 0.9.1 — 2026-12-10

- Risk > SPAN Wings: the contents list stays in view while the page scrolls, a clicked entry stays marked, and a desk without the web-login account shows no line for it.

## 0.9.0 — 2026-12-10

- Risk > SPAN Wings: an account the back office does not carry is read from the broker's own web login and gets its own card; every card is titled trader and broker account, with where its positions came from and when; a contents list beside the cards jumps to each one.

## 0.8.2 — 2026-12-10

- Risk > SPAN Wings: an account the back office reports under two codes (an old and a new code of the same broker) is one card, its legs together and its margin counted once, with both codes in the header; no book is left out by default.

## 0.8.1 — 2026-12-09

- The Firm button on P&L & Performance is the admin's only; Role Settings no longer lists the merged Performance Analytics tab as a separate row.
- The Risk Manager's Overview loads from its own data, so unticking Traders no longer blanks it; the trader picker follows the Trader Terminal tick and the header index ticker shows on the risk desk.

## 0.8.0 — 2026-12-09

- Risk managers have their own portal with a sign-in page of their own; the admin desk now signs in admins only.
- The Firm view on P&L & Performance now follows Role Settings: a role without Firm Performance sees no Firm button and the firm numbers are refused.

## 0.7.0 — 2026-12-09

- Access Control shows where each login signs in (a short link per role), and the one-time credentials box includes that link.
- Expiry-day options: when the exchange file puts the index's final settlement level in an expiring option's settlement field and its underlying field differs by a few rupees, the option is now valued at its intrinsic value (₹0 out of the money) instead of at the index level. The max-drawdown carried figure is now recomputed from the current booked P&L, so a corrected past day clears it the same day.

## 0.6.0 — 2026-12-08

- Trading > Trade Analytics: each trader's daily P&L split by greek (delta, gamma, vega, theta, vanna, vomma, basis) plus same-day trades, with a verdict, the loss-pattern checks (adding to a losing position, left tail, pair hedge vs beta, short calls in a trend, overnight gap, size in drawdown), risk and payoff curves at the close, a day view of 30-minute positioning with timed fills, and a desk watch that flags the pattern early. Tooltips on every figure.

## 0.5.2 — 2026-12-08

- P&L match > code map: columns now run CP code, broker, trader code per exchange (NSE, BSE; MCX when present), then RMS trader; each code is placed by the trades it actually carries, shows whether the back-office file and RMS each report it (hover for the detail), and a per-broker code legend fills itself as new codes appear.

## 0.5.1 — 2026-12-08

- Risk > SPAN Wings: hover tips on every figure, column and tag, a sidebar tip for the tab, and a 'How to read & decide' panel (which pick to take when, expiry-day wings, file price vs live, gap to the broker's margin).

## 0.5.0 — 2026-12-08

- Risk > SPAN Wings: each account's open index book is margined on the exchange's SPAN file, with the long wings the desk could add (2%, 4% or 6% beyond every unprotected short), their cost, the margin they free and the exact contracts to buy; a trader sees only their own account.

## 0.4.0 — 2026-12-08

- P&L & Performance opens with a banner listing days whose contract note is short or not yet received, and each trader's row is marked with their provisional days.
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

