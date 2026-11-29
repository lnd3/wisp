---
id: A007
title: Dashboard shows more than 10 page/download keys (hearth has up to 42 downloads)
status: DONE
project: P001
created: 2026-11-29
updated: 2026-11-29
---

## Context

Follow-up from A004. The dashboard ranks only the top 10 keys per list
(`topN`). hearth has up to 42 download keys (9 bootstrap + 27 direct +
3 install + 3 update), so most never showed. The user asked for more.

Choice: page and download lists load up to 50 keys (`listN`). The first
10 show as before, and the rest sit behind a "Show N more" toggle
(`<details>`, no script), so other products' cards don't get longer.
Bars stay scaled against the list's top entry. Referrers and agents are
unchanged.

## Tasks

- [x] `listN` for page/download lists, closed days and the live view
- [x] `barList` splits into the visible rows and `More`; template toggle
- [x] Tests; render check on desktop and mobile
- [x] Deploy to bh2; check hearth's card

## Log

2026-11-29 — Created at the user's request.
2026-11-29 — Built (14fef31): `listN = 50`, `barList.More`, a shared "bar"
template, `.more` toggle. New test `TestLongListsFoldExtraRows`; all
tests pass. Rendered in headless Chromium at 1280 and 390 px: 10 rows +
"Show 26 more", and the opened list keeps its bars scaled. Seen while
rendering: bar labels are cut from the end, so hearth's keys lose the
distinguishing part (`/direct/cindertun…`); the full key is in the
hover/tap tooltip. Left as it is. The deploy to bh2 waits for the user's
approval.
2026-11-29 — Done. The user deployed (footer f73dad1). Live: All products ·
90 days has 11 download keys → "Show 1 more". hearth itself has only
3–4 download keys so far, so its card shows no toggle yet.
