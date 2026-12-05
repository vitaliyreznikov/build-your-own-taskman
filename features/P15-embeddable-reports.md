---
id: P15
epic: P — Agent-facing control API
title: "Embeddable reports — a report may opt in to being shown in an iframe on named sites (e.g. your own web app), with its buttons still working"
size: S
requires: [P07, P08, P09]
novel: true
---

## What
A report entry in `reports.json` may list the sites allowed to embed it:

```json
{ "id": "issues", "title": "Пульт", "script": "…", "embedFrom": ["https://crm.example.org"] }
```

Such a report can then be loaded **inside an iframe** on a page of one of those
origins (e.g. a tab in your own web CRM that shows the local control page for the
record you are looking at). Everything inside the frame keeps working as on the
standalone page: the background refresh, terminal links (P08) and report actions
(P09), because the framed document's own origin is still the loopback server.

The embedding page and the framed report talk only through `window.postMessage`
(the report decides what to post, the embedder validates the sender's origin);
the app adds no API for that.

## Why it exists
P07 serves reports only to same-origin, top-level browser requests, which is the
right default (no other site may read or drive them). But a user who lives in
their own web app all day wants the local control surface *in context* — the
approve buttons for this customer's case on this customer's page — without
opening a second window and finding the row. An explicit per-report allowlist
keeps every other report and every other site exactly as locked down as before.

## Acceptance criteria (EARS)
- Where a report has a non-empty `embedFrom` list of origins (`scheme://host[:port]`,
  no path), the app shall serve `GET /reports/<id>` (and `?fresh=1`) to a
  cross-site request whose `Sec-Fetch-Dest` is `iframe` and whose `Referer`
  origin is in that list; it shall still require a loopback `Host`.
- The app shall answer every response of such a report with
  `Content-Security-Policy: frame-ancestors 'self' <the listed origins>`; a report
  without `embedFrom` shall get `frame-ancestors 'self'` (no third-party framing).
- If a cross-site request for a report is not an iframe navigation, has no
  `Referer`, or its `Referer` origin is not listed, then the app shall refuse it
  exactly as P07 does (403).
- The app shall not relax any state-changing route: P08 `/web/open`, P09
  `/web/action` and `/web/token` shall still require a same-origin request from a
  page the app served (inside the frame they are same-origin, so they work).
- The home page `/` and the reports index shall never be embeddable.
- `embedFrom` entries that are not valid origins shall be ignored and reported
  once in the app log.

## Build notes
- Browsers send `Sec-Fetch-Site: cross-site`, `Sec-Fetch-Dest: iframe` and a
  `Referer` of at least the embedder's origin (default referrer policy) on the
  frame navigation; compare `new URL(referer).origin`.
- Chromium may ask the user once to let a public site reach the local network
  ("Local Network Access"); that is a browser permission, not something the app
  can or should bypass.
- Third-party storage is partitioned inside the frame: per-viewer state in
  `sessionStorage` works but is separate from the standalone tab.
