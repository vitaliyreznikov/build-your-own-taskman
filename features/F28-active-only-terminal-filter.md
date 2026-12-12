---
id: F28
epic: F — In-app terminals
title: Additive terminal filter — state chips in the tally (+N), a +★ chip, a stats popup
size: M
requires: [F11, F20, F22, F23]
novel: false
---

## What
Every filter button for the terminal strip **only adds**. A terminal is shown when

- its category is checked (F20) **or** `+★` is pressed and it is starred (F22), **and**
- at least one of its **state tags** is pressed.

A terminal's state tags: its agent state (⚠️ attention, 🔐 approval, ⏳ waiting,
🤖 working, ✅ done, or 🔌 awake with no status); a hibernated terminal (F23) has 🌙
instead. **A sleeping terminal is never shown while 🌙 is released** — not through
⚠️, not through ★: 🌙 is its only way into the strip. The status it went to sleep
with (e.g. ⚠️ a question waiting) still counts in the tally totals and the popup's
overlaps, so you can see that 12 of the sleepers have a question.

**State chips live in the F11 tally** under the search box (the "234 term ⚠️ 33 …"
block): each chip is now a toggle button, and the tally gains a 🌙 chip and the ★
chip. Pressed = filled with one accent colour, the same for every chip (the state's colour stays in its icon), so every chip changes the same way; released = hollow,
dashed, faded, with a grey icon — the two must be told apart at a glance.

Every chip shows **`+N`**, computed live from the current filters:

- released: how many terminals pressing it would add (they pass the category/★
  part, carry this tag, and are hidden now);
- pressed: how many are visible only through it — the number that would disappear
  if it were released.

A terminal reachable through two pressed tags is in neither number, so nothing is
counted twice.

The ★ chip sits in the same tally, after the state chips: `★ +N`, the starred
terminals it adds (starred, category unchecked, a pressed state tag). The
**Terminals** section keeps only the category checkboxes, whose counts count
terminals that pass the state filter.

The tally's total reads `shown/total term` (just `total term` when nothing is
hidden) and is a button: it opens a **stats popup** with the full numbers — each
state with a bar and its overlaps ("⚠️ 33 · 12 🌙"), a per-category table (all, ⚠️,
⏳, 🤖, 🌙), task / subgoal / intake terminals, starred and orchestrator (F25)
counts. The state rows in the popup toggle the same filter.

Filtering is view-only: nothing is woken, closed or put to sleep.

## Why it exists
F23 keeps a sleeping terminal's tab; a day of hibernated workers turns the strip
into 30 tabs of which 5 matter. The user also wants to drop the terminals that don't
need them right now — agents that are working, or waiting on CI — and see only what
waits for them.

Two earlier cuts subtracted ("Active only", then `−N 🌙`). Mixed with the additive
★ and category filters, a subtracting button made the numbers hard to read, and
because a terminal can be both asleep and waiting for an answer, one subtraction
hid things the user still wanted. With every button adding, a pressed chip always
means "show these", and `+N` always means "this many more (or fewer) tabs".

> *"All buttons must only give a plus — but one terminal can be in several groups."*

## Acceptance criteria (EARS)
- The system shall show a terminal in the strip if and only if (its category is
  checked, or `+★` is pressed and it is starred) and at least one of its state tags
  is pressed.
- The system shall give an awake terminal exactly one state tag (its agent state, or
  🔌 when it has none) and a hibernated terminal only the 🌙 tag for visibility.
- While 🌙 is released, the system shall not show any hibernated terminal, whatever
  other chips, categories or ★ are pressed.
- The system shall count a hibernated terminal's recorded status (e.g. ⚠️) in that
  state's tally total and as an overlap in the stats popup.
- The system shall show the state chips, including 🌙, in the terminal tally, each
  as a toggle button showing pressed or released.
- The system shall show a chip for every tag that at least one open terminal
  carries, and for every released tag.
- While a chip is released, the system shall show on it `+N`, where N is the number
  of hidden terminals that pass the category/★ part and carry its tag.
- While a chip is pressed, the system shall show on it `+N`, where N is the number
  of visible terminals none of whose other tags is pressed.
- The system shall show `★ +N` in the terminal tally after the state chips, N being
  the starred terminals whose category is unchecked and that have a pressed state
  tag; while it is released and N is 0 the chip shall be hidden.
- The system shall draw every pressed chip in the same accent fill and a released
  chip hollow, dashed and faded with a grey icon.
- The system shall count, next to each category, its terminals that have a pressed
  state tag, and shall keep listing a category whose count is 0.
- The system shall show `shown/total term` in the tally while any terminal is
  hidden, and `total term` otherwise.
- When the user clicks the tally's total, the system shall open the stats popup;
  when the user clicks outside it or presses Escape, the system shall close it.
- The stats popup shall show per-state counts with overlaps, a per-category table,
  task / subgoal / intake counts, and starred and orchestrator counts; clicking a
  state row shall toggle that state chip.
- The system shall give every chip a tooltip that says in words what it adds or
  holds and how many.
- The system shall apply the same visibility to the strip, the attention cycle and
  the active-tab re-homing (one predicate).
- If every open terminal is hidden by the filters, then the system shall say in the
  empty strip which filter hides them, instead of a blank pane.
- The system shall persist the released state tags and `+★` locally across app
  restarts; a previously saved "Active only" setting shall start with 🌙 released.
- Toggling any chip shall not wake, close or hibernate any terminal and shall not
  change any tmux session.

## Build notes
- Icons: 🌙 asleep (was 💤, too faint on a dark sidebar); 🔌 "no agent running" —
  the terminal is awake but no agent reports a state (it exited, hasn't started, or
  something else runs there). It is not a question; that is ⚠️.
- One pure helper gives a terminal's tags (hibernation record first, else the agent
  status, else 🔌); the strip predicate (F22's `terminalVisible`), the chip numbers,
  the category counts and the popup all use it.
- Store the *released* tags (`Set`), so a state that appears later is shown by
  default.
- The asleep set is the F23 hibernation records the main process already pushes.
- The sidebar is 200px wide (172px of content): chips are icon + number, words go in
  the tooltip.
- An F14 restore brings every terminal back asleep; with 🌙 released the strip is
  empty and the empty-state message says so.
