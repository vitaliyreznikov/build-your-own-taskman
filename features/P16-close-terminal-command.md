---
id: P16
epic: P — Agent-facing control API
title: "`close-terminal` command — an agent asks to close its own (or a named) terminal after a delay, approved and logged"
size: M
requires: [P01, P06, P13, F14, F22, F23, H08]
novel: true
---

## What
A control-API verb with which an agent asks TaskMan to **close a terminal** — by
default its own — **a few minutes from now**. Like every P01 verb it is an
approval-gated request (Approve/Deny banner + desktop notification), so a P13
rule can whitelist it, and every step is written to the audit log.

CLI shape:

```
taskman close-terminal [--term <sessionName>] [--after <dur>] [--reason <text>]
taskman close-terminal --cancel [--term <sessionName>]
```

- `action = "close-terminal"`, `params = { termId, after?, reason?, cancel? }`.
- `termId` defaults to the caller's own terminal (`TASKS_TERM_ID`, P06); the CLI
  always puts it in `params` so the app can validate it synchronously and a P13
  rule can match on it.
- `after` is a delay — `0`, `30s`, `5m`, `1h`, `1h30m` (a bare number is
  seconds), at most `24h`; **default `5m`**. The CLI always sends it, so a P13 rule
  can pin it (`{"after":"5m"}`).
- **The delay counts from the request (the API call), not from the approval.**
  Approving later than `requestedAt + after` closes the terminal at once.
- `reason` (≤ 200 chars) goes into the approval sentence and the log.
- `--cancel` drops that terminal's pending close.

Approval sentence: *"Session in `<source.taskId>` wants to close its terminal
(`<termId>`) in 5 min — `<reason>`"* (*"terminal `<termId>`"* when it names
another terminal; *"…wants to cancel the scheduled close of…"* for `--cancel`).

While a close is pending, the tab shows a small **"⏻ Nm"** countdown, its hover
text says when and why it closes, and the tab's right-click menu (F22) offers
**"⏻ Cancel scheduled close"**.

## Why it exists
A worker that has finished — PR opened, report handed back — leaves its terminal
open forever unless the human closes it, so the strip fills with done tabs. The
agent knows best when it is finished, but closing a terminal kills a session, so
it must not happen silently: the owner wants it **in the log**, **behind a
permission**, and **delayed** so the last answer can still be read and a mistake
cancelled. Counting the delay from the call keeps the agent's intent ("close me
in 5 minutes") true even when the approval arrives late.

## Acceptance criteria (EARS)
- The system shall register a `close-terminal` action taking `termId`, optional
  `after`, optional `reason` and optional `cancel`, and shall reject (4xx, no
  request) a `termId` that names no terminal session the app manages, an `after`
  that does not parse or exceeds 24 h, and a `reason` longer than 200 characters.
- When `termId` is omitted on the CLI, the system shall use the caller's
  `TASKS_TERM_ID`; when neither is present, the CLI shall refuse.
- The request shall go through the normal approval gate (P01) and P13 auto-approve
  rules, and shall be audited in `.api-requests.jsonl` like every verb.
- When the request is approved, the system shall schedule the close at
  `requestedAt + after`, where `requestedAt` is the request's creation time; if
  that moment has already passed, the system shall close at once.
- When a close is scheduled, replaced, cancelled, performed or skipped, the system
  shall append a line to the audit log carrying the event, `termId`, `requestId`,
  `requestedAt`, `closeAt` and `reason` (and why, for a skip or cancel).
- When a new close request for the same terminal is approved, the system shall
  replace the pending close (logged as replaced) — only the newest one fires.
- When the timer fires and the terminal's agent status (H08) is `working`, the
  system shall skip the close and log it as skipped; it shall not retry.
- When the timer fires and the session no longer exists, the system shall skip and
  log it.
- Otherwise the system shall close the terminal through the same path as the
  user's tab close — tmux session destroyed, account mapping, hibernation record
  (F23) and reboot snapshot entry (F14) dropped, tab removed.
- While a close is pending, the tab shall show a countdown indicator, and its
  right-click menu shall offer "Cancel scheduled close", which drops it (logged).
- A `--cancel` request, once approved, shall drop the pending close and resolve
  `done` with `{ termId, cancelled: true|false }`.
- Pending closes are held in memory only: when the app quits or restarts, they
  are dropped and nothing fires.

## Build notes
- Keep the scheduler pure (injectable `now`/`setTimer`/`exists`/`isWorking`/
  `kill`/`log`) so the delay, replace, cancel and skip rules are unit-tested with a
  fake clock.
- A stale timer (replaced or cancelled close) must be a no-op: key pending closes
  by `termId` and compare the `requestId` at fire time.
- A hibernated terminal has no attached pty, so the tab's normal "pty exited →
  remove tab" signal won't fire; send the removal explicitly after the kill.
- Skip-when-working means `--after 0` from inside a still-running agent turn will
  usually be skipped — the default 5 min is what an agent closing itself wants.
- Example P13 rule (hand-written by the owner):
  `{"action":"close-terminal","params":{"after":"5m"},"note":"agents may close themselves after 5m"}`.
