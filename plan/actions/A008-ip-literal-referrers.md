---
id: A008
title: Referrers list IP addresses (127.0.0.1, bh2's public IP) as sites
status: IDEA
project: P001
created: 2026-11-30
updated: 2026-11-30
---

## Context

The user saw `127.0.0.1` and `158.174.211.245` (bh2's public IP) in the
dashboard's Referrers ("visits arriving from another site").

Every row of this kind in `daily_ref` (read-only query, 2026-11-30):

| product | day | host | visits | uniques |
|---|---|---|---|---|
| cinderapps | 2026-10-02 | 188.114.96.3 | 1 | 1 |
| cinderapps | 2026-10-09 | 172.67.207.197 | 1 | 1 |
| eph-network | 2026-11-25 | 158.174.211.245 | 1 | 1 |
| cinderapps | 2026-11-26 | 127.0.0.1 | 3 | 2 |
| eph-network | 2026-11-26 | 158.174.211.245 | 1 | 1 |
| cinderapps | 2026-11-28 | 127.0.0.1 | 4 | 4 |
| persona | 2026-11-29 | 158.174.211.245 | 1 | 1 |

wisp works as built. A referrer is the host of the visitor's own
`Referer` header (`hook.externalReferrer`), kept when it differs from
the request's host. So these hosts are what the browsers sent:

- **`127.0.0.1` (cinderapps, Nov 26 and 28):** a page served locally
  (`http://127.0.0.1:<port>`) linking to cinderapps.org. Those were
  cinder's local browser-test and download-page days (cinder A155,
  A162), so it's most likely our own dev traffic. wisp keeps no logs to
  prove it, by design.
- **`158.174.211.245` (eph-network, persona):** bh2 serves no page at
  its bare IP. `http://` redirects to `https://`, and that fails without
  SNI. So no real page there links anywhere, and these are clients
  sending a made-up `Referer`, typically scanners that put the target's
  IP in it while using a browser User-Agent.
- **`188.114.96.3`, `172.67.207.197` (cinderapps, October):** Cloudflare
  edge addresses (cinderapps.org is behind Cloudflare). Same pattern.

None of these is a site anyone arrived from. There's also a privacy
angle: an IP-address referrer can be a person's own machine or home
server (a page they run, linking to a product). wisp would then store
that address, even though it isn't the visitor's request IP.

## Tasks

- [ ] User decides: drop IP-literal and localhost referrers, or count
      them under one label
- [ ] wisp ingest applies it (takes effect for every product at once,
      without waiting for products to update `hook`)
- [ ] `hook` applies it too (products pick it up on their next bump)
- [ ] Tests; deploy; decide what to do with the 7 existing rows

## Log

2026-11-30 — Created from the user's report; cause traced (see above).
