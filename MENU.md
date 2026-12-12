# MENU — pick your features

Tick what you want, then run [`prompts/00-resolve.md`](prompts/00-resolve.md) to
pull in prerequisites and get an ordered build plan. `size`: S(mall) / M(edium) /
L(arge). ⭐ = one of the two novel ideas. Each row links its feature spec.

> New here? Don't build the menu by hand — grab a ready-made bundle from
> [`PROFILES.md`](PROFILES.md).

---

## Epic A — Markdown data model (AI-first)  · foundation, required by everything

- [ ] **A01** ⭐ Task as a Markdown file (`I<N>.md`) — S — [spec](features/A01-task-as-markdown.md)
- [ ] **A02** Central task index/table (`tasks.md`) — S — [spec](features/A02-tasks-index.md)
- [ ] **A03** Global ordering file (`order.md`) — S — requires A02
- [ ] **A04** Column definitions (`columns.md`: NEXT/IN PROGRESS/BLOCKED/DONE/CLOSED) — S — requires A02
- [ ] **A05** Tags dimension (`boards.md`; renamed to categories by A14) — S — requires A02
- [ ] **A06** Atomic file writes (temp-then-rename) — S
- [ ] **A07** Stable ID allocation — S — requires A02
- [ ] **A08** Per-task detail directory (`I<N>/`) — S — requires A01
- [ ] **A09** Git sync engine (debounced background commits) — M — requires A01
- [ ] **A10** External mirror sync (e.g. Obsidian vault) — M — requires A09
- [ ] **A11** Sync status indicator + manual "sync now" — S — requires A09
- [ ] **A12** Reuse a recently-freed id (bounded window, terminal-guarded) — S — requires A07, F02, F14 — [spec](features/A12-recent-id-reuse.md)
- [ ] **A13** Default board for new tasks (`personal`, not list-order) — S — requires A05, A07 — [spec](features/A13-default-board-for-new-tasks.md)
- [ ] **A14** Category dimension (rename `boards.md` tags → `categories.md`, one per task) — M — requires A05, A13 — [spec](features/A14-category-dimension.md)

## Epic B — Kanban board UI  · foundation

- [ ] **B01** Kanban board render (columns of cards) — M — requires A02, A04
- [ ] **B02** Task card (title, priority, project, NextAction, badges) — S — requires B01
- [ ] **B03** Drag-and-drop move between columns — M — requires B01, A03
- [ ] **B04** Quick new-task bar — S — requires A02
- [ ] **B05** Task delete / update fields — S — requires A02
- [ ] **B06** Note detail panel (render/edit the task's Markdown) — M — requires A01
- [ ] **B07** Open note in external editor — S — requires B06
- [ ] **B08** External-link allowlist — S — requires B06
- [ ] **B09** Note search across tasks — S — requires A01
- [ ] **B10** NextAction time model ("back on radar" pointer, sorts rows; renamed Start by Q01) — S — requires A02
- [ ] **B11** File watcher + "changed on disk" update banner — M — requires A01
- [ ] **B12** Full-page single-task view (level switcher) — M — requires B01, B06
- [ ] **B13** OS window title follows active view — S — requires B12
- [ ] **B14** Light / dark theme with a manual toggle (System / Light / Dark) — M — requires B01, F01 — [spec](features/B14-light-dark-theme-toggle.md)
- [ ] **B15** In-app terminal follows the colour theme (light xterm + chrome in Light mode) — M — requires B14, F01 — [spec](features/B15-terminal-follows-theme.md)
- [ ] **B16** Sidebar follows the colour theme (light sidebar in Light mode) — S — requires B14 — [spec](features/B16-sidebar-follows-theme.md)
- [ ] **B17** Board picker modal on new-task "+" (choose job/personal/brootto/…) — S — requires B04, A05, A13 — [spec](features/B17-board-picker-on-new-task.md)
- [ ] **B18** Board picker on the terminal-strip "+" (same modal as B17; fixes silent create onto a F20-hidden board) — S — requires B17, F13, F20 — [spec](features/B18-board-picker-on-terminal-plus.md)
- [ ] **B19** Search as its own page (sidebar box → full-width results page; click opens the task from any view) — S — requires B09, B12 — [spec](features/B19-search-page.md)
- [ ] **B20** Compact task panel — essentials on top, rarely-used controls below the content — S — requires B06, B05, O06 — [spec](features/B20-compact-task-panel.md)

## Epic C — Boards / views / filters

- [ ] **C01** Multi-board support (`views.md` + `views/`) — M — requires A02, B01
- [ ] **C02** Main board auto-membership (parent-less tasks show automatically) — S — requires C01
- [ ] **C03** Per-task board (auto-shows its children) — M — requires C01
- [ ] **C04** Add-to-board / remove-from-board controls — M — requires C01, B06
- [ ] **C05** Per-board persisted filters (`filters.json`) — M — requires C01

## Epic D — Task relations

- [ ] **D01** Typed relations table (`relations.md`, e.g. `blocks`, `spawned`) — M — requires A02
- [ ] **D02** "Blocked by" editing in the note panel — M — requires D01, B06
- [ ] **D03** Task typeahead picker for linking — S — requires D01
- [ ] **D04** Extensible relation types — S — requires D01

## Epic E — Native notifications

- [ ] **E01** P0 NextAction desktop notification — M — requires B10
- [ ] **E02** Notification auto-clear (on DONE/CLOSED / priority drop / reschedule) — S — requires E01
- [ ] **E03** Long-delay timer handling (>24-day NextAction) — S — requires E01
- [ ] **E04** In-app notification panel (right sidebar, opened from a sidebar row that shows only while there are notifications; ★ terminal needs you → jump, Today row is due → auto-clears; × dismiss) — M — requires E01, F22, H08, H09, Q02, Q05, Q08 — [spec](features/E04-in-app-notification-panel.md)

## Epic F — In-app terminals  · the pivotal enabler

- [ ] **F01** ⭐ Embedded tmux-backed terminal per task (xterm.js) — L — requires B12
- [ ] **F02** Task-linked session (exports `TASKS_TASK_ID`) — S — requires F01
- [ ] **F03** Content/terminal switcher on a task — S — requires F01
- [ ] **F04** Multiple terminals per task — M — requires F01
- [ ] **F05** Per-terminal ID export (`TASKS_TERM_ID`) — S — requires F04
- [ ] **F06** Terminal tabs — M — requires F04
- [ ] **F07** Drag-and-drop reorder tabs (+ menu: move to first / last) — S — requires F06 — [spec](features/F07-drag-and-drop-reorder-tabs.md)
- [ ] **F08** High-contrast active tab — S — requires F06
- [ ] **F09** Auto-move task to IN PROGRESS on terminal open — S — requires F01, A04
- [ ] **F10** Single-instance lock + guard closing a tab while an agent runs — M — requires F04
- [ ] **F11** Terminal-state tally in sidebar — S — requires F04, H*
- [ ] **F12** Auto-start Claude with the work-on-task prompt — M — requires F02 — [spec](features/F12-auto-start-claude-with-prompt.md)
- [ ] **F13** "+" reserves a task id and spawns an agent to fill+solve it — M — requires F06, F12, F09, A07 — [spec](features/F13-new-terminal-creates-task.md)
- [ ] **F14** ⭐ Terminal set survives a reboot — auto-saved snapshot + one-click restore — M — requires F06, F07, F09, I02 — [spec](features/F14-terminal-set-survives-reboot.md)
- [ ] **F15** ⭐ Agent choice (Claude vs Devin) when over weekly budget — M — requires F12, J01 — [spec](features/F15-agent-choice-over-budget.md)
- [ ] **F16** Movable tab dividers (view-only separators, drag like tabs) — S — requires F06, F07 — [spec](features/F16-movable-tab-dividers.md)
- [ ] **F17** Model-tier dropdown in the Claude/Devin chooser (cross-mapped, one axis) — S — requires F15 — [spec](features/F17-model-tier-in-agent-chooser.md)
- [ ] **F19** Agent chooser for programmatic opens (API wait + scheduled 30s countdown) — M — requires F15, F17, P02, K01, L01 — [spec](features/F19-agent-chooser-for-programmatic-opens.md)
- [ ] **F20** Filter terminal tabs by board (sidebar checkboxes hide a board's terminals) — S — requires F06, A05 — [spec](features/F20-terminal-board-filter.md)
- [ ] **F21** Persistent default terminal provider (Claude or Codex) — M — requires F12 — [spec](features/F21-default-terminal-provider.md)
- [ ] **F22** Starred terminals (right-click star; sidebar "★ Starred" shows them across categories) — S — requires F20 — [spec](features/F22-starred-terminals.md)
- [ ] **F23** ⭐ Hibernate idle agent terminals (🌙 tab stays; view wakes the same conversation; reboot restore comes back asleep) — M — requires F14, H08, I01, J03 — [spec](features/F23-hibernate-idle-terminals.md)
- [ ] **F24** "Started by" terminal filter (PR-review auto-launched terminals vs the rest; 🔁 tab mark) — S — requires F20, F22, L01 — [spec](features/F24-started-by-terminal-filter.md)
- [ ] **F25** Orchestrator tab mark (right-click toggle; purple tab + 📡 on the tab and in the window title; view only) — S — requires F22, J03 — [spec](features/F25-orchestrator-tab-mark.md)
- [ ] **F26** ⭐ "+" opens a short-lived intake session (per-category prompt files, memory of the last 10 intakes, hands off via `taskman run [--new]`, tab on the left, closes itself 15 min after a hand-off; supersedes F13 on "+") — M — requires F13, B18, P02, P03, F06 — [spec](features/F26-intake-session-on-plus.md)
- [ ] **F27** One shared tab order every strip shows (main, filtered, task panel, subgoal list) — reorders land everywhere — S — requires F07, F14 — [spec](features/F27-one-shared-tab-order.md)
- [ ] **F28** Additive terminal filter — state chips in the F11 tally (`+N`, a terminal shows if any of its tags is pressed; 🌙 is a tag), a `+N ★` chip, a stats popup from the tally total — M — requires F11, F20, F22, F23 — [spec](features/F28-active-only-terminal-filter.md)

## Epic G — Prompt-parts library

- [ ] **G01** Reusable prompt snippets (`prompts.md`) + browse UI — M — requires A01
- [ ] **G02** Fast terminal insert (⌘K) — M — requires G01, F01

## Epic H — LLM / agent status via Claude hooks  · the supervision cockpit

- [ ] **H01** Live status icons on cards (🤖/⏳/⚠️/✅ + hover message) — M — requires B02
- [ ] **H02** Transient, gitignored status file (`.llm-status.json`) — S — requires H01
- [ ] **H03** Deterministic status via Claude Code lifecycle hooks — L — requires F02, H02
- [ ] **H04** Status markers in answer text (`🤖 working:` … last-match-wins) — M — requires H03
- [ ] **H05** Marker fallbacks (last narration → mechanical tool label) — S — requires H04
- [ ] **H06** Permission-prompt → attention (auto) — S — requires H03
- [ ] **H07** attention/done desktop notifications — S — requires H03, E01
- [ ] **H08** Per-terminal status keying + icon on tab — M — requires F05, H03
- [ ] **H09** Jump to next terminal needing attention — M — requires H08
- [ ] **H10** waiting-vs-attention semantics ("never waiting on me") — S — requires H04
- [ ] **H11** Agent-agnostic status via Devin CLI hooks and exports — L — requires H03, H04, H05, H06, H08, F15 — [spec](features/H11-agent-agnostic-status-via-devin-hooks.md)
- [ ] **H12** Dedicated permission-approval status icon — S — requires H06, H08, H11 — [spec](features/H12-permission-approval-status.md)
- [ ] **H13** Devin waiting-state (approval/input) via TUI pane-scraping (hooks can't see it) — M — requires H11, H12, F15 — [spec](features/H13-devin-waiting-state-via-pane-scraping.md)
- [ ] **H14** ⭐ Break nudge when no agent needs you (external focus timer state file → focus chip in the tab strip; when the 5 leftmost shown agents are all working/waiting, a per-minute-updated break recommendation + the timer's own prompt; nudge log) — M — requires H08, H10, F23, F25, F27, E01 — [spec](features/H14-break-nudge-when-agents-are-busy.md)

## Epic I — Claude session history & resume

- [ ] **I01** Per-task Claude session history (`.claude-sessions.json`) — M — requires F02, H03
- [ ] **I02** Resume a past session in a new terminal — M — requires I01

## Epic J — Claude account usage

- [ ] **J01** Claude usage-limit widget (5h + weekly, pace-relative) — M — requires B01 — [spec](features/J01-claude-usage-limit-widget.md)
- [ ] **J02** ⭐ Two Claude accounts — per-category default, per-terminal override, both limits shown — M — requires J01, A14, F12, F14, I02 — [spec](features/J02-two-claude-accounts.md)
- [ ] **J03** Live account per terminal (window-title tag + hover details), move between accounts, quota failover at launch — M — requires J02, H03, F22 — [spec](features/J03-terminal-account-visibility-and-failover.md)
- [ ] **J04** Claude usage history per account + weekly trend (sparkline, burn rate, 5h→weekly cost) — M — requires J02 — [spec](features/J04-claude-usage-history-and-trend.md)

## Epic K — Scheduled autorun

- [ ] **K01** ⭐ Scheduled autorun (once + cron) of a task's Claude terminal — L — requires E01, E03, F09, F12 — [spec](features/K01-scheduled-autorun.md)
- [ ] **K02** Scheduled autorun (once + cron) of a single subgoal's Claude terminal — M — requires K01, O03, O09 — [spec](features/K02-subgoal-autorun.md)

## Epic L — PR-review blocking

- [ ] **L01** ⭐ Block a task on PR review, watch for reviews, auto-resume the agent — L — requires F12, E01, H07 — [spec](features/L01-pr-review-blocking.md)
- [ ] **L02** Run a task when a monitor (by ID) fires — `runs-on-alert` relation, Prometheus/vmalert `ALERTS` or Grafana rule UID, each check covers the gap since the last successful one, own Monitors view, K01 autorun queue — M — requires L01, K01, D04, L03 — [spec](features/L02-run-task-when-monitor-fires.md)
- [ ] **L03** ⭐ Deliver a trigger into the task's live agent session — PR reaction, monitor fire or scheduled autorun (headless helper agent sends it by peer-messaging, on the terminal's account; an asleep or shell-only terminal is woken — resume, else a fresh agent — first; notification only as fallback) — M — requires L01, J03, H08, K01, F23 — [spec](features/L03-deliver-to-live-agent-session.md)
- [ ] **L04** Local `command` checks as a monitor source — shell check per reference (exit 0 = firing, 1 = ok), own `intervalSec`, ok→firing = one incident (e.g. run a disk-cleanup task when free space < 20 GB) — S — requires L02 — [spec](features/L04-local-command-monitor-source.md)
- [ ] **L05** Arm a task on every alert of a source — wildcard `runs-on-alert` reference (`vm:*{env="production"}`, `dd:*`), every new alert instance appended to the task's daily `alerts-YYYY-MM-DD.jsonl`, one short notice per check naming the lines, handled-incident set, Datadog via the events API — M — requires L02, L03 — [spec](features/L05-arm-on-every-alert-of-a-source.md)

## Epic O — Structured task documents (v2)

- [ ] **O01** ⭐ v2 structured task document (`I<N>.json`) — L — requires A01, A02, A06 — [spec](features/O01-v2-structured-task-document.md)
- [ ] **O02** Per-task document type + v1/v2 coexistence — M — requires O01, A02 — [spec](features/O02-per-task-document-type.md)
- [ ] **O03** ⭐ Nested subgoals with blockers (blocked is derived) — M — requires O01 — [spec](features/O03-nested-subgoals-with-blockers.md)
- [ ] **O04** Task KB as JSONL (`I<N>/kb.jsonl`) — S — requires O01 — [spec](features/O04-task-kb-jsonl.md)
- [ ] **O05** Explicit task timeline as JSONL (`I<N>/timeline.jsonl`) — S — requires O01 — [spec](features/O05-explicit-task-timeline.md)
- [ ] **O06** Read-only structured task view — M — requires O01, O03, B06 — [spec](features/O06-structured-task-view.md)
- [ ] **O07** Document index cache + blockers discovered from documents — M — requires O01, O03, O04, L01, O09 — [spec](features/O07-document-index-and-blockers.md)
- [ ] **O08** Agent-driven v1→v2 conversion — S — requires O01, O02, O04, O05, F12 — [spec](features/O08-agent-driven-v1-to-v2-conversion.md)
- [ ] **O09** ⭐ Per-subgoal terminals — M — requires O03, O06, F02, F04, F12 — [spec](features/O09-per-subgoal-terminals.md)
- [ ] **O10** Open-only subgoal filter — S — requires O03, O06 — [spec](features/O10-open-only-subgoal-filter.md)
- [ ] **O11** Subgoal in the window title — S — requires B13, O09 — [spec](features/O11-subgoal-in-window-title.md)
- [ ] **O12** ⭐ Subgoal-to-subgoal dependency blockers — M — requires O03, O06 — [spec](features/O12-subgoal-dependency-blockers.md)
- [ ] **O13** Subgoal title vs description (the row is the title) — S — requires O03, O06 — [spec](features/O13-subgoal-title-and-description.md)
- [ ] **O14** ⭐ PR blocker carries live state + merge order (`after`) — M — requires O03, O06, O07, L01 — [spec](features/O14-pr-state-and-merge-order.md)
- [ ] **O15** Subgoal dates in the tree + sort by date — S — requires O10, K02 — [spec](features/O15-subgoal-dates-and-sort.md)

## Epic P — Agent-facing control API  · a first-class way for agents to act on the board

- [ ] **P01** ⭐ Control API core (loopback HTTP + command registry + approval gate + `taskman` CLI) — L — requires A02, E01, F09 — [spec](features/P01-agent-control-api-core.md)
- [ ] **P02** `open-terminal` command (agent asks to open a task/subgoal terminal) — M — requires P01, F12, F09, O09 — [spec](features/P02-open-terminal-command.md)
- [ ] **P03** `create-task` command (agent files a new task; title+body only, rest via file edits) — S — requires P01, A02, A07 — [spec](features/P03-create-task-command.md)
- [ ] **P04** `run` verb + "task worker" vs "subagent" naming (so "run I396" reaches the API, not a subagent) — S — requires P02 — [spec](features/P04-run-task-worker-naming.md)
- [ ] **P05** `rebind-terminal` command (a worker re-labels its tab onto a different existing task; overlay, not rename) — M — requires P01, P02, H08, F09 — [spec](features/P05-rebind-terminal-command.md)
- [ ] **P06** Control CLI always reachable (`taskman` on PATH in app terminals + unconditional, zero-install invocation) — S — requires P01, P02 — [spec](features/P06-control-cli-always-reachable.md)
- [ ] **P07** Local web reports (script-backed HTML pages on the app's loopback server, recomputed on every F5) — M — requires P01 — [spec](features/P07-local-web-reports.md)
- [ ] **P08** Report → terminal links (click a task/subgoal in a web report to focus its terminal or start it, and move its tab to first) — S — requires P07, P02, F07 — [spec](features/P08-report-open-terminal-links.md)
- [ ] **P09** Report actions (buttons in a web report run the report's declared action script, then refresh) — S — requires P07, P08 — [spec](features/P09-report-actions.md)
- [ ] **P10** `create-task --run` + worker brief (file a task and start its worker in one approved call; `run --prompt` briefs an existing worker) — M — requires P02, P03, P04, L03, J02, O02 — [spec](features/P10-create-and-run-with-brief.md)
- [ ] **P11** Report cache max-age (per-report `maxAgeSec`: opening a report whose last result is fresh serves the cache without running the script; Reload forces a run) — S — requires P07, P09 — [spec](features/P11-report-cache-max-age.md)
- [ ] **P12** Script run notifications (`taskman show status-bar|popup`: a closable status bar at the bottom while a script runs, a centered popup with its result that stays until closed; not approval-gated) — M — requires P01, P06, E01 — [spec](features/P12-script-run-notifications.md)
- [ ] **P13** Auto-approve rules (a machine-local `.taskman-autoapprove.json` allowlist: a request matching a rule — e.g. open-terminal I9 — runs without Approve/Deny, still audited) — S — requires P01, P02 — [spec](features/P13-auto-approve-rules.md)
- [ ] **P14** External notifications (`taskman notify`: a script adds a notification to the E04 panel; the same `--id` replaces the old one, `--clear --id` takes it back; Open task / terminal / link action; not approval-gated) — S — requires P01, P06, P12, E04 — [spec](features/P14-notify-command.md)
- [ ] **P15** Embeddable reports (`embedFrom` in reports.json: a report may be framed by named origins — e.g. a tab of your own web app — with P08/P09 buttons still working; `frame-ancestors` everywhere else stays `'self'`) — S — requires P07, P08, P09 — [spec](features/P15-embeddable-reports.md)
- [ ] **P16** `close-terminal` command (an agent asks to close its own or a named terminal after a delay counted from the call — default 5m; approval-gated, every step logged; tab shows ⏻ countdown + right-click cancel; skipped if the agent is working again) — M — requires P01, P06, P13, F14, F22, F23, H08 — [spec](features/P16-close-terminal-command.md)

## Epic Q — Time-bound tasks  · Start / Due, the Today view, repeating chores

- [ ] **Q01** Start and Due times (rename NextAction → Start, add Due; Start ≤ Due) — M — requires A02, B02, B10 — [spec](features/Q01-start-and-due-times.md)
- [ ] **Q02** Today view (every task with a Due, grouped by time; Done / Snooze / Skip) — M — requires Q01, B06 — [spec](features/Q02-today-view.md)
- [ ] **Q03** Repeating time-bound tasks (`Repeat` cron, ✓/✕ step one occurrence at a time, no auto-missed, `due-log.jsonl`, `each` autorun per occurrence) — M — requires Q01, Q02 — [spec](features/Q03-repeating-tasks.md)
- [ ] **Q04** Due notifications (on overdue / no-window repeat "Now", any priority, none while the Due is ahead; Done / Snooze actions) — S — requires Q01, Q02, E01, E03 — [spec](features/Q04-due-notifications.md)
- [ ] **Q05** Subgoal Due (v2 subgoals with a deadline in Today; ✓ / snooze, badge, overdue notification) — M — requires Q02, Q04, O03, O15 — [spec](features/Q05-subgoal-due.md)
- [ ] **Q06** Today ★ marker (a row whose task/subgoal has a starred open terminal shows ★ = in progress) — S — requires Q02, Q05, F22, O09 — [spec](features/Q06-today-starred-marker.md)
- [ ] **Q07** `each` autorun catch-up (a stale occurrence of an `each` task is auto-skipped when the next one starts, so the agent keeps launching) — S — requires Q03, K01 — [spec](features/Q07-each-autorun-catch-up.md)
- [ ] **Q08** Today priority filter (P0 / ≤P1 / ≤P2 / All, remembered in `today.json`; badge + Due notifications follow it; change priority from the row) — M — requires Q02, Q04, Q05, B05, C05 — [spec](features/Q08-today-priority-filter.md)
- [ ] **Q09** Calendar date-time picker (month-grid popup + HH:mm for card/panel Start, Due and subgoal autorun time; OK writes, Esc cancels) — S — requires Q01, O15, K02 — [spec](features/Q09-calendar-date-picker.md)
