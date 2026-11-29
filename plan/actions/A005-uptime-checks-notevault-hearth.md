---
id: A005
title: uptime-wisp checks for notevault.cinderapps.org and hearth.cinderapps.org
status: DONE
project: P001
created: 2026-11-29
updated: 2026-11-29
---

## Context

The user asked for uptime-wisp to watch the two new public cinder
sites: notevault's page and hearth's catalog (both on bh3, behind
cinder's nginx; hearth is also a wisp product since A004).

## Tasks

- [x] Both URLs answer 200 from the dev machine
- [x] Back up lanhost's `/opt/uptime-wisp/config/config.json`
      (`config.json.bak-20261129T150729Z`), insert two `http` checks
      after `vigil`, validate the JSON, swap in atomically
- [x] SIGHUP reload: "19 checks (2 added, 0 removed, 0 changed)"
- [x] Status page: both up, 200; certs valid 87–88 days
- [x] Mirror both in `deploy/uptime/config.example.json`

## Log

2026-11-29 — Created and done in one pass. The host config had already
gone from 16 to 17 checks since the last session (a hand edit on
2026-11-29, left as is); now 19.
