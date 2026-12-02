---
id: J04
epic: J — Claude account usage
title: Claude usage history per account + weekly trend in the widget
size: M
requires: [J02]
novel: true
---

## What
J01/J02 show each account's usage as it is *now*, and remember nothing. J04
keeps a history and shows a trend:

- **Record every usage read.** Each time the app reads an account's usage, for
  any reason (the widget's refresh, J03's failover check, F15's over-budget
  check), it appends one line per account to a local history file. The line
  holds the 5-hour %, the weekly %, every per-model weekly cap, and each
  window's reset time. Recording adds **no** usage calls of its own.
- **Weekly sparkline.** Under each account's weekly row, the widget draws the
  weekly used % across the current weekly window, with a dashed "on pace"
  diagonal (used = elapsed). Faint bars below show the peak of every 5-hour
  window inside it, so "weekly climbs while each 5h window stays low" is
  visible at a glance.
- **Burn line.** "+18%/day (24h) · out in 20h · reset in 6h40m": the weekly
  burn rate over the last 24 hours, and when the account would run out at that
  rate. It turns red when that comes before the reset.
- **Hover details.** Per-model weekly %, the number of readings, and the
  measured cost of the 5-hour window in weekly points ("a full 5h ≈ 15%
  weekly").

## Why it exists
The usage endpoint only answers "how much is used right now". When an account
hits its weekly limit early, the user wants to know *when* the quota went and
how fast it is going — and the only way to answer later is to have kept the
readings. In practice one 5-hour window turned out to cost ~14–17% of the
week, so ~6–7 full windows exhaust a week that holds ~34 of them: the 5h limit
caps the rate, not the weekly spend, and only a trend makes that visible before
the week runs out.

## Acceptance criteria (EARS)
- When the system reads an account's usage successfully, the system shall
  append one history line for that account with the read time, the account id,
  the 5-hour and weekly used percentages, every per-model weekly percentage,
  and each window's reset time (null when the window has not started).
- If a usage read fails, then the system shall not append a history line for
  it.
- The system shall not make any usage request for the purpose of recording
  history.
- While an account's readings and reset times are unchanged since its last
  history line, the system shall skip appending until 30 minutes have passed
  since that line.
- When the app starts, the system shall drop history lines older than 60 days.
- The history file shall be machine-local and excluded from sync, like the
  account config.
- While an account has an active weekly window with two or more readings in
  it, the widget shall show a sparkline of weekly used % over that window,
  a dashed on-pace line from 0% at the window's start to 100% at its reset,
  and the peak of each 5-hour window within it.
- While an account has readings spanning at least one hour in the last 24
  hours, the widget shall show the weekly burn rate in percentage points per
  day over that span, and the projected time until 100%.
- If the projected time until 100% is before the weekly reset, then the widget
  shall show the burn line in the warning colour.
- When the user hovers over the sparkline, the widget shall show the per-model
  weekly percentages, the number of readings in the window, and, where it can
  be measured, the weekly points one full 5-hour window costs.
- While an account has fewer than two readings in its weekly window, the widget
  shall show no sparkline and no burn line, and shall otherwise look as before.

## Build notes
- **Hook point:** record inside the single function that performs the usage
  request (J01's fetch), so every caller is covered and no caller can forget.
  Do the append asynchronously and swallow its errors — history must never
  delay or break a usage read.
- **File:** `.claude-usage-history.jsonl` at the data root, gitignored. One
  JSON object per line, appended; the app is the only writer, so the startup
  prune may rewrite it (write to a temp file, then rename). Example:
  `{"at":"2026-12-01T20:31:00Z","acct":"a1","h5":37,"h5Reset":"…","wk":85,"wkReset":"…","scoped":{"Fable":12},"scopedReset":{"Fable":null}}`
  Percentages are on the API's 0–100 scale, unrounded.
- **Per-model caps:** parse every `limits[]` entry of kind `weekly_scoped`,
  keyed by the model's display name — not just the one model J01 shows.
- **Renderer** reads history through one IPC call that returns the current
  weekly window's lines per account; re-read it whenever the widget's usage
  refreshes. Draw the sparkline as inline SVG (~140×28), no chart library.
- **Burn rate:** (latest weekly % − weekly % at the earliest reading in the
  last 24h) ÷ elapsed days, within the same weekly window (a reset in between
  restarts the span). Projection = (100 − latest) ÷ rate.
- **5h cost:** for consecutive readings inside the same 5-hour *and* weekly
  window, sum Δweekly and Δ5h; ratio × 100 = weekly points per full 5-hour
  window. Show it only once Δ5h totals ≥ 20 points, otherwise it is noise.
- Readings are activity-driven (J01 refreshes only while the user is active),
  so gaps are expected; within a window used % only rises, so a line across a
  gap is honest.
