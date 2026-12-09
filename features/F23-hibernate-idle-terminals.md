---
id: F23
epic: F — In-app terminals
title: Hibernate idle agent terminals (tab stays, click wakes the same conversation)
size: M
requires: [F14, H08, I01, J03]
novel: true
---

## What
An agent terminal that has sat idle for hours still holds a full Claude Code
process — plus every MCP server that session started (a browser driver, a database
client, …). With dozens of tabs open that is gigabytes of RAM and swap for
conversations nobody is looking at.

**Hibernation** exits the idle agent but keeps everything the user sees: the tab
stays in the strip (with a 💤 marker), the tmux session and its scrollback stay,
and the shell stays in the conversation's directory. The conversation id is
recorded first. When the user next **views** the tab, the app types
`claude --resume <id>` into it and the same conversation comes back.

Three ways in:
- **Automatic** — a periodic sweep hibernates every terminal that is idle past a
  threshold (default 3 h) and is safe to stop (see criteria).
- **Manual** — a tab's right-click menu has "💤 Sleep"; the tab bar shows
  "🤖 N · 💤 M" (live agents, sleeping tabs), and clicking it sleeps every safe
  terminal that has been quiet for ~15 minutes.
- **Restore asleep** — the F14 reboot restore recreates every terminal *asleep*
  (plain shell in the conversation's directory, conversation id recorded) instead
  of starting dozens of agents at once; each one wakes on first view.

## Why it exists
On a 32 GB machine, 67 restored-but-untouched agent sessions (~16 GB RSS, swap
13 of 14 GB, load average 400) made the whole computer unusable; 49 of them hadn't
been touched in over a day. Killing the sessions would lose the tabs and the
user's place; hibernating frees the memory and keeps both.

> *"Компьютер тормозит, когда открыто много терминалов. Нужно, чтобы простаивающие
> терминалы почти не занимали память, но вкладки оставались: клик по вкладке →
> сессия возвращается."*

## Acceptance criteria (EARS)
- The system shall consider a terminal **safe to hibernate** only while all hold:
  its foreground process is Claude; its agent status is absent, `done`, or
  `attention` (never `working`, `waiting` or `approval`); the agent's conversation
  id is known; the agent's input box is visible and holds no typed text (a dimmed
  auto-suggestion does not count as text); and the agent shows no running
  background task.
- The system shall consider a terminal **idle** when neither its pane output nor
  the user's viewing of it has happened within the threshold.
- While a terminal's agent waits for the user (`attention`), the system shall
  require the longer attention threshold (default 24 hours) instead, and shall
  keep the question with the record so the tab shows 💤⚠️ and its hover text
  repeats the question. *(The user: an unanswered question loses nothing on
  resume — the conversation still holds it.)*
- While automatic hibernation is enabled, the system shall periodically hibernate
  every terminal that is safe and idle past the configured threshold (default
  3 hours), one at a time.
- The system shall never hibernate the terminal the user is currently viewing.
- When the system hibernates a terminal, it shall record the conversation id,
  directory and time **before** exiting the agent, then exit it the same way a
  user would (`/exit`), keeping the tmux session, scrollback and tab.
- If the agent has not exited within 15 seconds, the system shall drop the record
  and leave the terminal as it was.
- If the agent answers the `/exit` with a confirmation dialog instead of exiting
  (Claude Code's "Background work is running — Exit and stop / Move to
  background / Stay"), then the system shall choose **Stay** at once, drop the
  record and leave the agent at its input prompt — never leave its own dialog
  open. *(Amended 2026-12-09, I877: an overnight sweep `/exit`-ed a long-lived
  cron terminal that had a background shell; the dialog sat open for 17 hours,
  every hourly L03 delivery queued unread behind it and nothing ran.)*
- The system shall treat a shell command still running under the agent process
  as running background work (not safe), in addition to what the agent's footer
  shows — the footer can be crowded out (e.g. by an update notice), the process
  tree cannot.
- While a terminal is hibernated, the system shall show 💤 on its tab instead of
  the agent-status icon, and say "asleep — view to wake" in its hover text.
- When the user views a hibernated terminal (tab click, task-panel terminal, or a
  focus by autorun / the control API), the system shall type
  `claude --resume <id>` into it and clear the record.
- If a hibernated terminal's agent is started by other means (the user typed
  `claude`), the system shall drop its record rather than start a second agent.
- When the user picks "💤 Sleep" on a tab, the system shall hibernate that
  terminal if it is safe, ignoring the idle threshold, and otherwise say why not.
- The system shall show "🤖 N · 💤 M" — live agent terminals and hibernated
  terminals — in the tab bar; when clicked, it shall hibernate every safe,
  non-viewed terminal idle for at least 15 minutes.
- When the user restores terminals after a reboot (F14), the system shall create
  each one hibernated in its conversation's directory, with no agent started,
  and wake each on first view.
- When a terminal is closed (killed), the system shall drop its record.
- The system shall record in the F14 snapshot each terminal's **own**
  conversation — its hibernation record, else its status entry — and fall back
  to the task's newest conversation only for a terminal that never reported one.
  *(Amended 2026-11-05: the per-task fallback alone resumed all 19 terminals of
  one task into the same conversation after a reboot.)*
- The system shall keep hibernation records and settings machine-local (never
  synced): `enabled`, `idleHours` and `attentionHours`, defaulting to on, 3
  and 24.
- When the settings file changes — new values, or only its modification time
  (`touch`) — the system shall run a sweep with the new settings within a few
  seconds instead of waiting for the next periodic sweep, so a changed threshold
  applies at once and an agent or script can request a sweep without the
  control API's approval gate. A change that lands while a sweep runs shall
  cause one more sweep after it; a burst of changes shall cause one sweep.
  *(Amended 2026-11-18: the only ways to sweep now were the tab-bar button and
  waiting up to 10 minutes, and a monitor-triggered agent could do neither.)*
- The system shall type the wake (`<agent CLI> --resume <id>`) with the agent
  CLI's absolute path, not the bare command name. *(Amended 2026-11-23: shells
  restored long ago may lack the CLI's directory on PATH; the bare command
  printed "command not found" and every L03 wake of such a terminal timed out.)*
- The system shall not hibernate a terminal while an L03 delivery into it is in
  flight. *(Amended 2026-11-23: a sweep put an alert-driven task's terminal to
  sleep between L03's readiness check and its helper's peer lookup, so the
  delivery found no peer — repeatedly.)*

## Build notes
- **Background shells by process.** Claude Code runs each Bash command as a child
  of the agent process — `<shell> -c source <configDir>/shell-snapshots/snapshot-… && eval …`.
  While the agent is idle (`done` / `attention`), any such child is a background
  shell. Other children (MCP servers, `caffeinate`) don't count.
- **The exit dialog** renders numbered options, one of them `N. Stay`; pressing
  that digit selects it (Escape if it didn't take), then check the input box came
  back. Recognise it by its wording *and* a line that is exactly `N. Stay`, and
  only while the input box is gone — conversation text that merely quotes the
  dialog must not count. Its selection cursor (`❯ 1. Exit and stop tasks`) uses
  the same `❯` as the input box, so a `❯ <digit>.` line is a menu, never the box.
  Press keys only while the agent is still the pane's process — never into a shell.
- **Idle signal:** tmux's `#{session_activity}` (epoch seconds of the last pane
  output) — an idle Claude at its prompt prints nothing. Combine with a
  renderer-reported "last viewed" time per session (the renderer pings on every
  view, which also serves as the wake trigger).
- **Conversation id:** Claude Code keeps a per-process record
  `<configDir>/sessions/<pid>.json` (`sessionId`, `cwd`) from the moment it starts;
  prefer it, then the status hook's id, then a `--resume <id>` in the process's
  arguments (older builds wrote no record). The hook alone misses every terminal
  restored after a reboot and not touched since — in practice most of them.
- **Empty input box:** `capture-pane -e -p`, find the last line starting with `❯`
  and the lines up to the box's bottom border; any visible character outside a
  dim (SGR 2) span is a draft → not safe. No `❯` line (a dialog, a permission
  prompt) → not safe.
- The SessionEnd hook clears the status entry when the agent exits, which is why
  the id must be written to the hibernation record first.
- The shell stays where the agent was launched, so `claude --resume <id>` finds
  the transcript (Claude keys history by cwd) and the terminal's account env
  (J02/J03) is unchanged.
- MCP servers are children of the agent process, so they exit with it — that is
  most of the saving.
- Records: `.hibernated.json` `{ "<session>": { sessionId, cwd, at } }`;
  settings: `.hibernate.json` `{ enabled, idleHours, attentionHours }`. Prune records whose session
  is gone at startup.
