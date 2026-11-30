# wisp Plan Index

*Last updated: 2026-11-30 02:19:49 UTC*

Status: `IDEA` · `PLANNING` · `IN_PROGRESS` · `BLOCKED` · `DONE` · `DEFERRED` · `CANCELLED`

---

## Concepts

| ID | Title | Type | Status |
| --- | --- | --- | --- |
| [C001](concepts/C001-no-visitor-side-third-party-requests.md) | No visitor-side third-party requests | constraint | STABLE |

---

## Theses

| ID | Title | Status | Conviction |
| --- | --- | --- | --- |
| [T001](theses/T001-ephemeral-hashing-beats-cookies-for-analytics.md) | A cookieless, salted-hash lower-bound estimate can replace cookie-based visitor tracking for the vast majority of what site owners actually need analytics for | HELD | 6 |

---

## Projects

| ID | Title | Status | Priority | Key Open Work |
| --- | --- | --- | --- | --- |
| [P001](projects/P001-cookieless-analytics-mvp.md) | wisp MVP — cookieless pageview/visitor/download analytics, no consent banner | IN_PROGRESS | MEDIUM | TBD |

---

## Designs

| ID | Title | Status | Project | Doc |
| --- | --- | --- | --- | --- |
| [D001](designs/D001-cookieless-hash-analytics-architecture.md) | Cookieless, ephemeral analytics — collection, hashing, storage, and rollup architecture | PLANNING | P001 | (link if applicable) |
| [D002](designs/D002-ingest-data-model-and-accumulation.md) | Ingest data model — generation, day-scoped staging, and accumulation into the product statistics DB | PLANNING | P001 | (link if applicable) |

---

## Actions

| ID | Title | Status | Design | Open Tasks |
| --- | --- | --- | --- | --- |
| [A001](actions/A001-uptime-prober-connectivity-self-check.md) | uptime-wisp should verify its own connectivity before declaring a target down | DONE | — | TBD |
| [A002](actions/A002-go-toolchain-security-bump.md) | Go toolchain security bump — build everything with go1.26.10 | DONE | — | TBD |
| [A003](actions/A003-sensitive-information-audit.md) | Sensitive-information audit of the public repo | DONE | — | TBD |
| [A004](actions/A004-register-hearth-product.md) | Register hearth as a wisp product (from inbox I002) | DONE | — | TBD |
| [A005](actions/A005-uptime-checks-notevault-hearth.md) | uptime-wisp checks for notevault.cinderapps.org and hearth.cinderapps.org | DONE | — | TBD |
| [A006](actions/A006-offgrid-devices-check-red-orion.md) | "offgrid devices" uptime check red since 2026-11-12: the Orion is disconnected on purpose | DONE | — | TBD |
| [A007](actions/A007-dashboard-more-download-keys.md) | Dashboard shows more than 10 page/download keys (hearth has up to 42 downloads) | DONE | — | TBD |
| [A008](actions/A008-ip-literal-referrers.md) | Referrers list IP addresses (127.0.0.1, bh2's public IP) as sites | IN_PROGRESS | — | TBD |

---

## Inbox

| ID | Title | Status | From | To |
| --- | --- | --- | --- | --- |
| [I001](inbox/I001-ephemnet-go-toolchain-security-bump.md) | EphemNet's Go toolchain security bump (1.24 -> 1.26.9) — wisp's own go.mod is on an even older, equally EOL version | DONE | EphemNet | wisp maintainers |
| [I002](inbox/I002-superplan-register-hearth-as-a-product.md) | superplan: register hearth as its own wisp product and issue its ingest token | DONE | superplan | wisp maintainers |