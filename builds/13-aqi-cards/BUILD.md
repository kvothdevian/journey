# BUILD.md — AQI Cards

## 0. Agent kickoff prompt

```text
You are the build agent for aqi-cards. Read
C:\Users\Aman\Projects\journey\builds\13-aqi-cards\BUILD.md fully first.
Aman specs and reviews; you write all code.

Rules: milestone-by-milestone with review gates; review packets for a non-coder;
stack decisions yours at M1 among listed options (record pick + rationale); STOP
and log in section 17 if any GATE fails; free-tier ledger row before any new
service; follow AGENTS.md and design.md. Health language stays inside CPCB's own
official band descriptors — never personal medical advice. Ship deadline is
September: this product's entire year is Oct–Feb.
```

---

## 1. Identity

| Field | Value |
|---|---|
| Name | AQI Cards |
| Slug | `aqi-cards` |
| Catalog ref | `docs/project-ideas.html#i13` |
| Complexity tag | WEEKEND |
| Honest time | 2–4 days part-time |
| Status | NOT STARTED |

Pitch: Beautiful WhatsApp-status-ready air quality cards for every major Indian city. The AQI share that doesn't look like a spreadsheet.

## 2. Goal & success criteria

**Problem.** Every winter North India shares ugly screenshots of utilitarian AQI dashboards. The share artifact itself is the product gap.

**Target user.** Delhi/NCR/Mumbai/Kolkata residents posting about air; parents; the Delhi-vs-Mumbai argument crowd.

**Success criteria:**
- [ ] 50 city pages live with fresh data through winter
- [ ] ≥100 organic card shares tracked via watermark referrers in launch season
- [ ] Values match CPCB official bulletins on audit days
- [ ] ₹0 spend

## 3. Acceptance gates (GATE)

- [ ] $0 verified incl. API quota headroom
- [ ] No landmines: CPCB band descriptors only, attributed
- [ ] Fallback chain proven (CPCB→OpenAQ) under simulated primary outage
- [ ] Shipped by September 30

## 4. Data source spec

### Primary source
| Field | Value |
|---|---|
| Source name | CPCB real-time AQI via data.gov.in |
| Exact location | data.gov.in real-time Air Quality Index dataset/API (free registered key); station list filtered to ~50 cities |
| Access method | GitHub Actions fetch every 30 min → normalized `aqi.json` commit-on-diff |
| Auth setup | Register at data.gov.in → API key → repo secret `DATAGOVIN_KEY` |
| License | Government Open Data License — attribute CPCB |
| Volume | ~50 cities × few pollutants ≈ small JSON |

### Fallback source
OpenAQ free API (aggregated measurements; some Indian gaps). Switch trigger: 3 consecutive CPCB fetch failures.

### Kill-gate condition (GATE)
If both sources fail >48h, site serves last data with prominent stale banner ("as of [timestamp]") — never fabricate current readings.

### Ingestion contract
- Cron: 30-min interval Oct–Feb, hourly Mar–Sep
- Idempotency: timestamp-keyed snapshots; site reads latest only
- Validation: AQI bounds 0–500; pollutant plausibility checks; reject station rows with null AQI
- Drift detection: parser asserts expected field names; layout change → failure email

## 5. Tech stack (agent decides at M1)

| Layer | Options (tradeoffs) | Decision + why |
|---|---|---|
| Framework/render | (a) Astro SSG city pages + client JSON read | |
| Card renderer | (a) canvas API → PNG download/Web Share | fixed |
| Jobs | (a) GitHub Actions cron | |
| Hosting | (a) GitHub Pages (cron already there) (b) Cloudflare Pages | |

Constraints: zero runtime third-party calls; card legible at WhatsApp-thumbnail size; band colors EXACTLY match CPCB categories.

## 6. System design

### Architecture sketch
```
Actions (30min) --> data.gov.in CPCB feed --> normalize/validate
  --> diff? commit aqi.json --> rebuild Pages
/city/[slug]: current AQI + 24h sparkline + dominant pollutant
Card generator: canvas -> share/download (watermark URL bottom-right)
/winter strip page: season-so-far severity-day counts per city
Embeddable badge: iframe-free <img> served from repo
```

### Components
- `fetch-aqi.mjs`: source chain CPCB→OpenAQ
- `CityPage`: reading, trend, descriptor, updated-at
- `CardStudio`: typography-first canvas render
- `SeasonStrip`: cumulative days-per-band bar

### Data model
```jsonc
{ "updated":"ISO", "cities": { "delhi": {"aqi":0,"band":"","pm25":0,"pm10":0,"dominant":"",
    "history24h":[aqi,...], "src":"cpcb|openaq"} } }
```

### API surface
None runtime; badge endpoint = static file.

### Traffic vs limits
| Metric | Estimate | Limit | Headroom |
|---|---|---|---|
| data.gov.in calls/day | ≤48 (+fallback probes) | daily quota per key | safe margin |
| Visits (smog spike) | 100k+/day possible | Pages static | unlimited |

## 7. Frontend spec

### Route map
| Route | Purpose | SEO target |
|---|---|---|
| `/` | City grid, worst-first | "delhi aqi today" cluster |
| `/city/[slug]` ×50 | City detail + card studio | "[city] air quality today" |
| `/winter` | Season-so-far context | "delhi pollution level comparison" |

### UI states
- **Empty:** n/a (data precedes ship)
- **Loading:** skeleton tiles
- **Error:** stale-data banner per kill-gate wording
- **Degraded:** fallback-source chip when OpenAQ serving ("source: OpenAQ")

### Design system compliance
design.md tokens BUT CPCB band colors are semantic data (allowed exception, labeled); card design gets its own mini-styleguide section in repo; watermark subtle ink-on-paper mark.

## 8. Free-tier ledger

| Service | Plan | Hard limit | Expected usage | Headroom | Cliff risk | Notes |
|---|---|---|---|---|---|---|
| data.gov.in API key | Free | daily quota per key | ≤48/day | safe | MED — verify quota at M1; record number here | quota unknown until registration |
| OpenAQ | Free | generous non-bulk | fallback only | huge | LOW | |
| GitHub Pages + Actions | Free | soft limits | 48 runs/day × 1min = fine | OK | LOW | public repo minutes |

## 9. Repo layout & conventions

Standard Astro; `scripts/fetch-aqi.mjs`; `.github/workflows/aqi.yml` (schedule + manual dispatch for drills); `src/data/aqi.json`.

## 10. Agent build plan

### M1 — Feed integration (GATE)
- Scope: register key; fetch 3 cities live; validate fields
- Done when: values match SAMEER app/CPCB bulletin same-day; quota documented in §8
- Aman verifies: cross-checks today's Delhi AQI vs official bulletin
### M2 — Cron pipeline + resilience drill
- Aman verifies: simulated CPCB failure flips to OpenAQ chip automatically; stale banner shows when both cut
### M3 — City pages
- Aman verifies: trend shape plausible vs aqi.in; dominant pollutant matches bulletin
### M4 — Card studio (design gate)
- Aman approves card visual BEFORE wiring share actions; tests thumbnail legibility
### M5 — Season strip + badges + ship by Sep 30
- Aman verifies: embed badge works on a test blog; acceptance gates ticked

## 11. Edge cases & failure modes

- Station dropout mid-city: city value from remaining stations or last-good + timestamp
- Diwali/new-year spikes: traffic surge handled statically; expect 10× normal
- Clock/timezone: IST everywhere; "as of" precise to minute
- Pollutant unit confusion (µg/m³ vs index): display index only, footnote methodology
- Watermark removal via crop: acceptable loss; keep mark within core composition

## 12. Known pitfalls

- Custom rainbow palettes break trust with AQI-literate users — official bands only
- Medical advice creep ("wear N95") — banned; CPCB descriptors only
- Shipping late = whole year wasted; September deadline enforced by gates
- Over-fetching the govt API — politeness protects the key everyone shares the platform with

## 13. Security & compliance

- Disclaimers: "Air quality data from CPCB (via data.gov.in). Band descriptions are CPCB's official categories. Not medical advice."
- Attribution: CPCB + OpenAQ chips per reading
- PII: none; no cookies
- Never do: forecasts, purifier/mask affiliate links, alarmist copy beyond data

## 14. Testing plan

Manual: bulletin cross-checks; thumbnail legibility; drill scenarios M2; mobile share flow end-to-end.
Automated: validation assertions in pipeline; golden fixtures; Lighthouse budget; link checker.

## 15. Launch & distribution playbook

- Timing: SHIP BY SEP 30; seed at first-smog-day moment (late Oct typically)
- First 100: (1) r/delhi first-haze thread reply with card; (2) Twitter quote-posts of news smog stories with city cards; (3) school/parent WhatsApp groups via embed badge pitch
- Growth loop: every shared card carries watermark URL — measure referrer growth daily Nov–Jan
- Measurement: card-share referrer count; city-page distribution

## 16. Post-launch ops

- Seasonal cron intensity schedule automated; summer = hourly
- Maintenance: ~15 min/month off-season
- Archive policy: keep history, reduce frequency

## 17. Out of scope / v2 & open questions

**Not v1:** station-level maps, forecasts, accounts/alerts, more cities.
**v2:** email/telegram alerts when city crosses threshold; historical winter comparisons; more cities.
**Open questions:** *(none yet)*

---

*Change log:* `2026-08-23 initial BUILD.md (ox-alpha)`
