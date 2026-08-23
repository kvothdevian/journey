# BUILD.md — Gov Uptime Watch

## 0. Agent kickoff prompt

```text
You are the build agent for gov-uptime-watch. Read
C:\Users\Aman\Projects\journey\builds\20-gov-uptime-watch\BUILD.md fully first.
Aman specs and reviews; you write all code.

Rules: milestone-by-milestone with review gates; review packets for a non-coder;
stack decisions yours at M1 among listed options (record pick + rationale); STOP
and log in section 17 if any GATE fails; free-tier ledger row before any new
service; follow AGENTS.md and design.md. Politeness is a hard rule: single lightweight
GET per site per check, intervals >=15 min, honest UA, published methodology. You
are monitoring public services, not attacking them.
```

---

## 1. Identity

| Field | Value |
|---|---|
| Name | Gov Uptime Watch |
| Slug | `gov-uptime-watch` |
| Catalog ref | `docs/project-ideas.html#i20` |
| Complexity tag | TWO-WEEK |
| Honest time | 1.5–2 wks |
| Status | NOT STARTED |

Pitch: Independent public status pages for India's critical government portals — UIDAI, IRCTC, income tax, passport. When they fall mid-deadline, the receipts are already here.

## 2. Goal & success criteria

**Problem.** When gov portals die during deadline weeks, nobody can distinguish "down for everyone" from local issues, and no independent historical record exists.

**Target user.** Citizens racing deadlines; journalists covering digital-gov failures; developers integrating gov APIs.

**Success criteria:**
- [ ] ~30 portals checked on schedule for 30 consecutive days with <2% false-alarm rate after tuning
- [ ] One real outage documented publicly with timeline (it will happen)
- [ ] RSS + embeddable badge working in external reader/site
- [ ] ₹0 spend

## 3. Acceptance gates (GATE)

- [ ] $0 verified incl. Actions minutes math
- [ ] No landmines: methodology page live; politeness parameters documented
- [ ] False-positive tuning proven via retry logic drill
- [ ] Fits TWO-WEEK

## 4. Data source spec

### Primary "source" = our own synthetic checks
| Field | Value |
|---|---|
| What | HTTP HEAD/GET per watchlisted portal, 10s timeout, single attempt + 2 retries spaced 60s before flagging down |
| Where | Watchlist `data/sites.yaml`: UIDAI, incometax.gov.in, passportindia.gov.in, irctc.co.in, parivahan, state RTOs, etc. (~30, each with rationale note) |
| Runner | GitHub Actions matrix cron every 15 min (public repo) |
| Auth setup | None (public endpoints); UA: project contact URL |
| License | n/a — our observations; publish raw results openly |

### Fallback source
Cloudflare Worker cron as secondary runner if Actions scheduling degrades. Tradeoff: two vantage points also reduce false positives.

### Kill-gate condition (GATE)
If any portal's operators request desisting (contact), that portal is removed same-day and noted publicly — goodwill over content.

### Ingestion contract
- Each run appends result rows → commit JSON (`results/{site}/{date}.json`) → rebuild SSG
- Idempotency: timestamp-keyed appends within run-idempotent files (rewrite current hour block)
- Validation: status-code + latency recorded; DNS-failure vs HTTP-failure distinguished
- Drift detection: workflow failures alert via email

## 5. Tech stack (agent decides at M1)

| Layer | Options (tradeoffs) | Decision + why |
|---|---|---|
| Runner | (a) GitHub Actions primary (b) CF Workers cron fallback/secondary vantage | |
| History store | (a) committed JSON per check — git IS the audit log (b) Supabase/D1 (queryable but adds moving part) | default (a) |
| Framework/render | Astro SSG rebuilt post-run | |
| Hosting | (a) GitHub Pages (same-repo story) | |

Constraints: no deep transaction tests ever (no logins); check payload minimal.

## 6. System design

### Architecture sketch
```
Actions matrix (15-min): for each site -> check.mjs (GET, timeout,
  2 retries) -> append result JSON -> commit -> rebuild SSG
Status page /site/[slug]: 90-day bar strip (green/amber/red),
  uptime %, incident log (>=2 consecutive failures = incident window)
RSS feed generated at build; badge.png endpoint static-derived
```

### Components
- `check.mjs`: single-site checker (retries inside one run count as ONE decision)
- `IncidentBuilder`: groups consecutive failures into incident windows at build
- `Badge`: latest-status PNG/SVG generator
- `MethodologyPage`: what we measure, from where, limits of it

### Data model
```jsonc
// results/{site}/{date}.json
{ "checks": [ {"ts":"ISO","ok":true,"code":200,"ms":412,"attempt":1} ] }
// derived at build: uptime_90d_pct, incidents[{start,end,duration_min}]
```

### API surface
None runtime (static + RSS + badge files).

### Traffic vs limits
| Metric | Estimate | Limit | Headroom |
|---|---|---|---|
| Actions runs/day | 96 scheduled × matrix shards | fair-use public repo | OK; shard to keep runs <5 min |
| Checks/day/site | ≤96 (+retries rare) | politeness self-cap | by design |
| Outbound req/day total | ~3k | trivial | huge |
| Pages traffic | spike on outages | static | unlimited |

## 7. Frontend spec

### Route map
| Route | Purpose | SEO target |
|---|---|---|
| `/` | All-sites board, worst-first | "is uidai down", "[portal] status" |
| `/site/[slug]` ×30 | 90-day history + incidents | "[portal] downtime today" long-tail |
| `/methodology` | How checks work | trust/citable |

### UI states
- **Empty:** new sites show "collecting first 24h"
- **Loading:** instant static
- **Error:** runner-down banner distinct from site-down
- **Degraded:** partial-day data hatched until complete

### Design system compliance
design.md tokens; status colors jade/amber/rose ALWAYS paired with glyph (✓ ! ✕) and label; 90-day strip readable grayscale.

## 8. Free-tier ledger

| Service | Plan | Hard limit | Expected usage | Headroom | Cliff risk | Notes |
|---|---|---|---|---|---|---|
| GitHub Actions | Free public repo | fair-use minutes | ~96 short runs/day ≈ well under caps w/ sharding | OK | MED — monitor monthly minute report | shard design keeps per-run <5min |
| GitHub Pages | Free | 100GB/mo soft | small | huge | LOW | rebuild churn: commit only result diffs |

## 9. Repo layout & conventions

```
gov-uptime-watch/
├── .github/workflows/check.yml     # matrix schedule
├── scripts/{check,build-incidents}.mjs
├── data/sites.yaml                 # slug, url, criticality, rationale
├── results/{site}/*.json           # committed audit trail
├── src/pages/{index,site/[slug],methodology}.astro
└── README.md
```

PR/milestone; bot commits signed `monitor: [date]-[slot]`.

## 10. Agent build plan

### M1 — Checker + pilot sites (GATE)
- Scope: hourly checks on 5 pilots incl. deliberately-broken test target
- Done when: known-good reports green; broken target flags red after retries
- Aman verifies: watches a full day cycle; false-flag review together
### M2 — 90-day UI + incident grouping
- Aman verifies: bar strip matches raw JSON spot-checks; incident windows group correctly on forced data
### M3 — Full watchlist curation
- Aman approves the 30 list + rationale notes
### M4 — RSS + badge + methodology page
- Aman verifies: subscribes in a feed reader; badge embedded on a scratch page renders live status
### M5 — False-positive tuning + ship
- Scope: retry tuning against real flaky sites; document residual rate
- Aman verifies: 7-day sample shows <2% false alarms; gates ticked; ship

## 11. Edge cases & failure modes

- Geo-specific outages invisible from GitHub's runners: stated limitation on methodology ("single vantage point")
- Slow-but-up portals: latency tracked; amber band for >5s responses
- Maintenance windows (known nightly downtimes): annotate per-site schedule to suppress noise, disclosed
- Commit storms: batch commits hourly not per-check if churn too high (tunable)
- Portal structure changes breaking nothing (we only ping) — resilient by design

## 12. Known pitfalls

- Hammering govt servers gets the repo flagged — intervals + single GET discipline sacred
- False alarms destroy credibility faster than gaps — retry logic + amber nuance
- Deep testing temptation (form submissions) — legally and ethically fenced out forever
- Missing THE big outage due to runner failure — secondary vantage + failure alerts

## 13. Security & compliance

- Disclaimers/methodology: independent observation, single vantage, HTTP-level only, best-effort
- PII: zero
- Never do: authenticated probes, form automation, vulnerability scanning framing, aggressive intervals
- Takedown policy: comply same-day, note publicly

## 14. Testing plan

Manual: per-milestone drills; real-outage response rehearsal (twitter link ready).
Automated: checker unit tests (mock servers: timeout/5xx/slow); incident-grouping tests; workflow-lint.

## 15. Launch & distribution playbook

- Timing: evergreen; deadline seasons (ITR July, tax March) amplify relevance
- First 100: (1) be first reply when a big portal trends down — status URL link; (2) pitch journalists as citable record; (3) SEO captures "is X down" queries permanently
- Measurement: outage-moment referral spikes; RSS subscriber proxies

## 16. Post-launch ops

- Zero-touch daily ops; monthly minutes review
- Maintenance ~1 hr/month; takedown handling policy ready

## 17. Out of scope / v2 & open questions

**Not v1:** email alerts, multi-region vantages, API-level health, SSL-expiry tracking.
**v2:** subscriber alerts (Brevo), second vantage point, historical annual reports ("state of gov digital 2027").
**Open questions:** *(none yet)*

---

*Change log:* `2026-08-23 initial BUILD.md (ox-alpha)`
