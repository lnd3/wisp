---
id: A004
title: Register hearth as a wisp product (from inbox I002)
status: DONE
project: P001
created: 2026-11-28
updated: 2026-11-28
---

## Context

Inbox I002 (superplan steering, hearth D004): register `hearth` as its
own product and hand its token to cinder's bh3 deploy. hearth reports
server to server through `hook`, like cinderapps, so C001/D002 are
satisfied. Nothing in wisp's ingest needs to change.

Checks against the code (2026-11-28):

1. **Bot filter:** `hearth/<v> (<platform>)` and `hearth-install/<v>`
   match none of `hook/agent.go`'s `botMarkers`, so they're counted.
2. **Active installations:** `daily_page` already stores uniques per
   page key per day. The single-day views ("Last day", "Last day so
   far") show each `/active/<platform>` row with its uniques, which is
   the number hearth needs. Across several days the same column is
   visitor-days (correctly labelled), and no chart shows one page key's
   uniques day by day.
3. **Handover:** generate the token, `ops.sh bh2 /opt/wisp live register
   hearth`, put the token in bh3's cinder `deploy/.env` as
   `HEARTH_WISP_TOKEN`.

Caveats for hearth/superplan:

- hearth's headline "Visitors" adds up people on `/` and hearth clients
  (installs, updates, active checks). Read the per-page rows, not the
  total.
- The dashboard lists the top 10 keys per kind (`topN`). hearth's views
  fit exactly (`/` + 9 `/active/…`), but it has up to 42 download keys
  (9 + 27 + 3 + 3), so most won't show.
- Browser/OS breakdowns read mostly "other" for hearth clients. That's
  harmless.

## Tasks

### Registration (needs the user's go-ahead: shared bh2 state, wisp restart)
- [x] Generate the token where the user can hand it to cinder (never into a plan file)
- [x] `register hearth` via merge-only `deploy/ops.sh`; confirm with `registry`
- [x] User puts it in bh3's cinder `deploy/.env` as `HEARTH_WISP_TOKEN`
- [x] First hearth batch accepted (ingest status table)

### Dashboard (optional, user's call; deferred, not part of DONE)
- [ ] Show more than 10 download keys, or group them by prefix
- [ ] A per-day chart of one page key's uniques (for `/active/<platform>`)

### Reply
- [x] Report back to superplan's `plan/inbox/` (checks, caveats, done) — superplan I003

## Log

2026-11-28 — Created from I002. All three checks done against the code;
registration waits for the user's go-ahead.

2026-11-28 — User go-ahead. Token generated on the dev machine (0600 file
outside the repo, handed to the user); `register hearth` merged on bh2
(8 products now, backup `products-20261128T194405Z.json`), wisp restarted
and serving. Waiting on the token in bh3's cinder `.env` and a first batch.
2026-11-28 — Reply sent: superplan `plan/inbox/I003` (superplan commit 76ed18d).
2026-11-29 — Done. The token is in cinder's bh3 `.env`, and hearth reports:
the dashboard shows `/active/windows-*`, `/install/hearth`,
`/update/{hearth,notevault}`, last batch 15:40 UTC. The two dashboard
tasks stay open as an optional follow-up (FOCUS Next).
