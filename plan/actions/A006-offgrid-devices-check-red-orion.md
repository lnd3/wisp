---
id: A006
title: "\"offgrid devices\" uptime check red since 2026-11-12: the Orion is disconnected on purpose"
status: DONE
project: P001
created: 2026-11-29
updated: 2026-11-29
---

## Context

uptime-wisp's "offgrid devices" check
(`http://192.168.1.102:27181/api/health`) has been down for 17 days.
The URL is right, and the check works: offgrid answers 503 because one
registered device has gone quiet, the Orion Smart 24V/12V-20A DC-DC
charger. Its last reading (2026-11-12 15:00) says "off, no input
power". The user disconnected it on purpose. The other devices (the
MPPT, b1, b2, the Zigbee sensor) report fine.

The user wants the Orion **disabled, not removed**. offgrid has no such
feature, so it's asked for in offgrid's `plan/inbox/I006` (offgrid
commit c22fc8c). The check stays as it is: it's the only alert for the
batteries and the solar charger.

## Tasks

- [x] Trace the 503 to its cause (offgrid's quiet-device list)
- [x] Ask offgrid for a per-device disable flag (offgrid I006)
- [x] offgrid ships it; the Orion is disabled on lanhost (offgrid 35c3b51)
- [x] Check goes green on uptime-wisp's status page

## Log

2026-11-29 — Created. Blocked on offgrid I006.
2026-11-29 — Done. offgrid shipped the disable flag (35c3b51) and disabled
the Orion. `/api/health` answers `{"OK":true,"Quiet":[]}` (200), and
uptime-wisp shows "offgrid devices" up.
