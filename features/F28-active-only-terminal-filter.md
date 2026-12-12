---
id: F28
epic: F — In-app terminals
title: "Active only" terminal filter (hide hibernated tabs)
size: S
requires: [F20, F22, F23]
novel: false
---

## What
The sidebar's **Terminals** section (the F20 category checkboxes and the F22
"★ Starred" row) gets one more checkbox, **"Active only"**. While it is on, the
terminal strip hides every hibernated (💤, F23) tab, so only terminals with a live
agent (or a plain shell) are listed. It works on top of the other filters: a tab
is shown only if the category / ★ filter shows it **and**, with "Active only" on,
it is not asleep.

While "Active only" is on, the counts next to each category and next to
"★ Starred" count only the awake terminals, and the "Active only" row itself shows
how many asleep terminals it is hiding (`💤 7`).

Hiding is view-only, like F20: nothing is woken, closed or put to sleep. A hidden
terminal comes back the moment it wakes (by any path: an autorun or PR trigger, a
`taskman run`, a task panel open) or the box is unticked.

## Why it exists
F23 keeps a sleeping terminal's tab so its conversation stays one click away. With
a day's worth of hibernated workers that means a strip of 30 tabs of which 5 are
doing anything. The user wants to see just the live ones without closing the rest.

> *"A checkbox 'Active only' in TERMINALS that hides the sleeping terminals."*

## Acceptance criteria (EARS)
- While at least one terminal is open, the system shall show an "Active only"
  checkbox in the sidebar's Terminals section, together with the category and
  "★ Starred" rows.
- While "Active only" is on, the system shall not show a hibernated terminal's tab
  in the terminal strip, whatever its category or star.
- While "Active only" is on, the system shall show an awake terminal exactly when
  the category / "★ Starred" filters would show it with the box off.
- While "Active only" is off, the system shall show the strip exactly as before
  this feature.
- While "Active only" is on, the system shall count only awake terminals in the
  category and "★ Starred" counts, and shall show the number of open hibernated
  terminals on the "Active only" row.
- While "Active only" is on, the system shall keep listing a category whose open
  terminals are all asleep, with a count of 0, so its checkbox stays reachable.
- When a shown terminal goes to sleep while "Active only" is on, the system shall
  drop its tab and move the active tab to another shown terminal, the same way it
  does when a category is unchecked.
- When a hidden terminal wakes while "Active only" is on, the system shall show its
  tab again.
- The system shall apply the same visibility to the strip, the attention cycle and
  the active-tab re-homing (one predicate), so a hidden asleep terminal is not
  cycled to.
- If every open terminal is hidden because it is asleep, then the system shall say
  so in the empty strip and point at the "Active only" box, instead of a blank pane.
- The system shall persist "Active only" locally across app restarts.
- Toggling "Active only" shall not wake, close or hibernate any terminal and shall
  not change any tmux session.

## Build notes
- Extend the existing strip-visibility predicate (F22's `terminalVisible`) with
  `activeOnly` and the set of asleep session names; the asleep check comes first
  and also beats the ★ override, since ★ means "show starred across categories",
  not "show even when asleep".
- The asleep set is the F23 hibernation records the main process already pushes to
  the renderer (keyed by tmux session name). Don't read `.hibernated.json` again.
- An F14 restore brings every terminal back asleep, so with the box on the strip is
  empty right after a reboot restore; the empty-state message covers that.
- Keep it a plain `localStorage` boolean, next to F22's "★ Starred" mode key.
