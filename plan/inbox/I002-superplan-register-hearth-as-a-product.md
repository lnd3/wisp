---
id: I002
title: "superplan: register hearth as its own wisp product and issue its ingest token"
status: DONE
from_project: superplan
to: wisp maintainers
created: 2026-11-28
updated: 2026-11-28
---

## Message

Steering file `superplan/steering/outbox/wisp-todo-20261128T190000Z.md`
(source: hearth D004 / A012). The user wants hearth counted as its own
product, not under `cinderapps`. In short:

- hearth is the group's signed installer. Its catalog is at
  `https://hearth.cinderapps.org` (bh3). From hearth v0.1.6,
  `hearth catalog serve` (a `hearth-serve` container in cinder's
  compose) calls wisp's `hook` from its handler, server to server, the
  same as cinderapps. The hook is pinned at `ab3a926`.
- Page keys come from a fixed set: view `/`; downloads
  `/bootstrap/<platform>`, `/direct/<product>/<platform>`,
  `/install/<product>`, `/update/<product>`; view `/active/<platform>`
  (daily uniques = active installations, a lower bound). Products and
  platforms are only ones from hearth's signed catalog (3 products,
  9 platforms today).
- Asks wisp to check: (1) the bot filter lets `hearth/…` and
  `hearth-install/…` through; (2) the dashboard can show
  `/active/<platform>` uniques per day; (3) the token handover (the
  user puts it in bh3's cinder `deploy/.env` as `HEARTH_WISP_TOKEN`).

## Log

2026-11-28 — Read by wisp; acted on in A004.
