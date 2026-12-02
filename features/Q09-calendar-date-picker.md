---
id: Q09
epic: Q — Time-bound tasks
title: Calendar date-time picker — a month-grid popup for every Start / Due / subgoal date
size: S
requires: [Q01, O15, K02]
novel: false
---

## What
Every place that sets a task or subgoal time — the card's Start, the task
panel's **Start** and **Due**, and a v2 subgoal's autorun `once` time — uses one
shared **calendar picker** instead of the browser's native date-time input. The
field shows the current value (`2026-12-02 09:00`, or `—` when empty); clicking it
opens a popup next to the field with:

- a header `‹  December 2026  ›` to step months, and a **month grid** with weeks
  starting on **Monday**; today and the selected day are marked, days of the
  neighbouring months are shown dimmed and still selectable;
- a **time field** `HH:mm`, where ↑ / ↓ move the time by 15 minutes;
- quick buttons **Today**, **Tomorrow 09:00**, **+1 week**, and **Clear**;
- **OK** / **Cancel**.

The value is written only on OK (or Enter); Esc, Cancel or a click outside closes
the popup without changing anything. The stored format is unchanged:
`YYYY-MM-DD HH:mm`, local time.

## Why it exists
The native `datetime-local` control shows a cramped, platform-dependent calendar
and makes typing the main path; setting a date a few weeks ahead meant fiddling
with digit segments. A visible month makes "the Thursday after next" one click.

> *"при выборе дат в задаче нужен календарный вид"*

## Acceptance criteria (EARS)
- The system shall use the same picker for the card Start, task-panel Start,
  task-panel Due, and subgoal autorun `once` time.
- When the user clicks the picker field, the system shall open a popup showing
  the month of the current value, or of today when the value is empty.
- The month grid shall start weeks on Monday and mark today and the selected day.
- When the user clicks a day, the system shall select it and keep the chosen time
  (09:00 when there was no value).
- When the user presses ↑ / ↓ in the time field, the system shall move the time
  by 15 minutes; a typed time that is not a valid `HH:mm` shall not be committed.
- When the user presses OK or Enter, the system shall write the selected
  `YYYY-MM-DD HH:mm` through the field's existing commit path (so the Q01
  Start ≤ Due check still applies) and close the popup.
- When the user presses Clear, the system shall write an empty value.
- When the user presses Esc, Cancel, or clicks outside the popup, the system shall
  close it without writing.
- While the popup is open, the arrow keys on the grid shall move the selected day
  (±1 day, ±1 week) and PageUp / PageDown the month.
- The popup shall stay fully inside the window and above scrolling containers
  (rendered at the document root, flipped above the field when there is no room
  below).
- The existing quick buttons next to each field (now, tmrw, +1d, +1h, ✓, ×) shall
  keep working unchanged.

## Build notes
- One component, `DateTimeField({value, onCommit})`, no date library; month math
  with `new Date(y, m, d)`.
- Portal the popup to `document.body` with `position: fixed`, computed from the
  field's bounding rect; a click on a card must not reach the card's own
  handlers (stop propagation inside the popup).
