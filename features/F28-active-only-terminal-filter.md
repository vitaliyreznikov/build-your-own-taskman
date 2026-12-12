---
id: F28
epic: F — In-app terminals
title: Mode chips in the sidebar Terminals section (+★ starred, −💤 asleep)
size: S
requires: [F20, F22, F23]
novel: false
---

## What
The sidebar's **Terminals** section has two kinds of filter. The category
checkboxes (F20) pick *which categories* the strip shows. Two **mode chips** sit
above them, on one line, and *change* that list:

- **`+N ★`** — the F22 "★ Starred" mode: also show starred terminals from
  categories that are unchecked. `N` is how many tabs it adds right now, so it
  counts only starred terminals the categories don't already show (and, with
  `−💤` pressed, only awake ones).
- **`−N 💤`** — "active only": hide hibernated (💤, F23) terminals. `N` is how many
  of the tabs shown by the categories and `+★` are asleep, i.e. how many it removes.

Each chip is a toggle button (pressed / not pressed). The numbers are recomputed
from the current filters on every change, so a chip always says what clicking it
does (or, pressed, what it is doing). The labels are icons only, because the
sidebar is narrow; the hover tooltip spells it out ("Add 4 starred terminals from
hidden categories", "Hide 18 asleep terminals"). The section header shows
`shown / total`.

While `−💤` is pressed, the category counts count only awake terminals, and a
category whose terminals all sleep stays listed with 0.

Hiding is view-only: nothing is woken, closed or put to sleep. A hidden terminal
comes back the moment it wakes or the chip is released.

## Why it exists
F23 keeps a sleeping terminal's tab so its conversation stays one click away; a
day's worth of hibernated workers turns the strip into 30 tabs of which 5 are doing
anything. The user wants to see just the live ones without closing the rest.

A first cut put "Active only" as one more checkbox under "★ Starred", which read as
another category. Neither "Starred" nor "Active only" is a category: they add to or
remove from what the categories select, so they look different and say by how much.

> *"+3 star, −25 inactive — buttons pressed or not, to tune it in detail."*

## Acceptance criteria (EARS)
- While at least one terminal is open, the system shall show the `+★` and `−💤`
  chips on one line above the category checkboxes, in place of a "★ Starred"
  checkbox row.
- The system shall show on `+★` the number of starred open terminals that the
  category filter hides and, while `−💤` is pressed, that are awake.
- The system shall show on `−💤` the number of hibernated terminals that the
  category filter and `+★` would show.
- When the user clicks a chip, the system shall toggle its mode and show it pressed
  or not pressed.
- While a chip is not pressed and its number is 0, the system shall show it dimmed
  and disabled; a pressed chip shall stay clickable whatever its number.
- While `−💤` is pressed, the system shall not show a hibernated terminal's tab,
  whatever its category or star.
- While `−💤` is not pressed, the system shall show the strip exactly as F20/F22
  define it.
- While `−💤` is pressed, the system shall count only awake terminals in the
  category counts, and shall keep listing a category whose open terminals are all
  asleep, with a count of 0.
- The system shall show `shown / total` open terminals in the section header.
- The system shall give each chip a tooltip saying in words what it adds or hides
  and how many.
- When a shown terminal goes to sleep while `−💤` is pressed, the system shall drop
  its tab and move the active tab to another shown terminal, as when a category is
  unchecked; when a hidden one wakes, it shall show it again.
- The system shall apply the same visibility to the strip, the attention cycle and
  the active-tab re-homing (one predicate).
- If every terminal the other filters show is asleep, then the system shall say so
  in the empty strip and point at the `−💤` chip, instead of a blank pane.
- The system shall persist both modes locally across app restarts.
- Toggling a chip shall not wake, close or hibernate any terminal and shall not
  change any tmux session.

## Build notes
- Extend the strip-visibility predicate (F22's `terminalVisible`) with
  `activeOnly` and the set of asleep session names; the asleep check comes first
  and beats the ★ override.
- Chip numbers come from the same predicate: `+★` = starred terminals with
  `!categoryVisible(t)` (and awake if `−💤`); `−💤` = asleep terminals that
  `terminalVisible(t, {…, activeOnly: false})` shows.
- The asleep set is the F23 hibernation records the main process already pushes to
  the renderer. Don't read `.hibernated.json` again.
- Sidebar is 200px wide (172px of content): two chips with words don't fit on one
  line, which is why the labels are icons plus a tooltip.
- An F14 restore brings every terminal back asleep, so with `−💤` pressed the strip
  is empty right after a reboot restore; the empty-state message covers that.
- Both modes are plain `localStorage` booleans (F22's key and one more).
