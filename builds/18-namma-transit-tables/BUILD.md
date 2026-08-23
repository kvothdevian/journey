# BUILD.md — Namma Transit Tables

## 0. Agent kickoff prompt

```text
You are the build agent for namma-transit-tables. Read
C:\Users\Aman\Projects\journey\builds\18-namma-transit-tables\BUILD.md fully
first. Aman specs and reviews; you write all code.

Rules: milestone-by-milestone with review gates; review packets for a non-coder;
stack decisions yours at M1 among listed options (record pick + rationale); STOP
and log in section 17 if any GATE fails; free-tier ledger row before any new
service; follow AGENTS.md and design.md. M1 IS A KILL-GATE: if no verifiable open
GTFS feed exists for the chosen city, stop and report alternatives instead of
building on invented schedules. Timetable facts must match the agency's published
timetables exactly, with feed version/date shown on every page.
```

---

## 1. Identity

| Field | Value |
|---|---|
| Name | Namma Transit Tables |
| Slug | `namma-transit-tables` |
| Catalog ref | `docs/project-ideas.html#i18` |
| Complexity tag | WEEKEND (post-gate) |
| Honest time | 2–4 days after M1 passes |
| Status | NOT STARTED |

Pitch: Fast, ad-free timetable browser for ONE Indian city — first/last bus, headways, stop-to-stop times — from open GTFS data. The site you open when Google Maps is overkill.

## 2. Goal & success criteria

**Problem.** Commuters want timetables (last airport bus, 9pm frequency of route 500D) not point-to-point routing. Agency PDFs unreadable, city apps bloated.

**Target user.** Daily commuters in one chosen city (candidate: Bengaluru BMTC / Kochi / Mysore — whichever has verifiable open GTFS).

**Success criteria:**
- [ ] All routes + stops from the verified feed rendered
- [ ] First/last service times match official timetable on 3 audited routes
- [ ] ≥200 visits from city subreddit/WhatsApp seeding month one
- [ ] ₹0 spend

## 3. Acceptance gates (GATE)

- [ ] M1 feed gate passed (see §4)
- [ ] $0 verified
- [ ] License/attribution compliance visible site-wide
- [ ] Fits WEEKEND after gate

## 4. Data source spec

### Primary source
| Field | Value |
|---|---|
| Source name | Open GTFS feed via Mobility Database registry |
| Exact location | `https://database.mobilitydatabase.org` — search Indian agencies (candidates: Kochi Water Metro, Mysore, BMTC/metro efforts). Record exact feed URL + version at M1 |
| Access method | One-time GTFS zip download → build-time parse → static JSON committed |
| Auth setup | None |
| License | Per-feed license recorded (usually open); attribution mandatory |
| Volume | Typical city feed: 1–5k trips, few hundred stops |

### Fallback source
Agency-published PDF timetables hand-digitized for top-20 routes only. Tradeoff: tiny coverage, high effort — acceptable only as pilot.

### Kill-gate condition (GATE — this is M1 itself)
No current, downloadable, licensed GTFS feed verifiable for ANY target city ⇒ STOP. Report findings + alternative cities checked + recommendation (shelve or pivot). Do NOT fabricate schedules or scrape proprietary apps.

### Ingestion contract
- Build-time parse: GTFS zip → `routes.json` + `stops.json`
- Idempotency: deterministic ordering by route/stop ids
- Validation: referential integrity (trip→route, stop_time→stop); calendar-service date ranges cover "today" or feed flagged stale
- Freshness: weekly Actions check — feed URL still resolves; version bump → rebuild reminder issue

## 5. Tech stack (agent decides at M1)

| Layer | Options (tradeoffs) | Decision + why |
|---|---|---|
| Framework/render | (a) Astro SSG /route/[id] + /stop/[id] | |
| Data prep | (a) build-time Node script converting GTFS CSV → JSON | |
| Hosting | (a) Cloudflare Pages (b) GitHub Pages | |

Constraints: zero backend; whole dataset ≤5MB; works offline after load (commuter basements!).

## 6. System design

### Architecture sketch
```
[GTFS zip] --scripts/gtfs-parse.mjs--> 
  routes.json {route_id,name,type,trips:[{dep,arr,days[]}]}
  stops.json  {stop_id,name,routes[],departures_by_hour{weekday,sat,sun}}
Astro SSG: /route/[id] (stop sequence + trip times table),
           /stop/[id] (departure board by clock-hour)
Client: day-type filter; search across names
Weekly Actions: feed URL alive? version changed? -> issue
```

### Components
- `gtfs-parse.mjs`: calendar/calendar_dates aware trip expansion
- `RoutePage`: sequence, first/last, headway-by-period chart (mono bars)
- `StopPage`: hourly departure counts + next-departures table by day-type
- `SearchBox`: fuzzy route/stop finder

### Data model
See JSON sketches above; derived headway stats computed at build.

### API surface
None.

### Traffic vs limits
Static; commuter bookmark traffic trivially free.

## 7. Frontend spec

### Route map
| Route | Purpose | SEO target |
|---|---|---|
| `/` | Search + city intro + data-freshness chip | "[city] bus timetable", "[city] bus routes list" |
| `/route/[id]` ×N | Timetable | "route 500d timings" style long-tail |
| `/stop/[id]` ×M | Departure board | "[stop] bus timings" |

### UI states
- **Empty:** stops with no Sunday service show honest "no Sunday service"
- **Loading:** instant static
- **Error:** search no-match suggestions
- **Degraded:** stale-feed banner (>35 days since version bump)

### Design system compliance
design.md tokens; departure boards in JetBrains Mono tabular figures; day-type tabs with shape+label; route-type icons distinct shapes (bus/tram/metro).

## 8. Free-tier ledger

Single-row: static hosting only.

## 9. Repo layout & conventions

Standard Astro; `raw/gtfs/` zip kept for provenance; `scripts/gtfs-parse.mjs`. PR/milestone; README carries feed attribution + license + freshness statement.

## 10. Agent build plan

### M1 — FEED VERIFICATION KILL-GATE
- Scope: identify candidate city feeds via Mobility Database; download; verify current + licensed
- Done when: feed parses with reference GTFS reader; license recorded; "current" justified (feed_end_date ≥ now)
- Aman verifies: agent presents candidates table + chosen feed + license screenshot
- Abort path: none viable ⇒ STOP, document, recommend shelve/pivot (do not proceed on PDF digitization beyond pilot scope without explicit Aman approval)
### M2 — Parse + build JSONs
- Aman verifies: 3 routes' first/last times vs official published timetable — exact
### M3 — Route + stop pages
- Aman verifies: his own commute appears correctly; Sunday schedule differs correctly where applicable
### M4 — Search + polish + ship
- Scope: fuzzy search, freshness chip, subreddit-ready cheat-sheet graphics ("last bus" poster)
- Aman verifies: gates ticked; poster legible

## 11. Edge cases & failure modes

- calendar_dates exceptions (holiday schedules): handled in expansion; holiday notice on stop boards
- Time >24:00 (GTFS hours past midnight): rendered as next-day clock times with marker
- Stops served by multiple routes: aggregated board deduped by (route, direction, dep)
- Feed uses frequencies.txt (headway-only) instead of full stop_times: derive representative departures, labeled "approximate headway-based"
- Direction confusion (to/from): explicit destination headers everywhere

## 12. Known pitfalls

- Stale schedules silently destroying trust — freshness chip + weekly checks core
- Journey-planner feature creep (Google owns that) — timetable-only discipline
- Multi-city ambition before winning one city
- Ignoring feed license variations

## 13. Security & compliance

- Disclaimers: "Timetables parsed from [agency]'s open GTFS feed (version X, retrieved DATE). Confirm critical journeys with the agency."
- Attribution: feed license page linked site-wide
- Never do: live-GPS claims, third-party app scraping, monetized reranking

## 14. Testing plan

Manual: 3-route audit; holiday-schedule spot check; offline reload; commuter walkthrough on phone.
Automated: GTFS referential-integrity assertions; golden-parse fixtures; Lighthouse budget.

## 15. Launch & distribution playbook

- Timing: any time; seasonal pushes (New Year late-night services, exam seasons)
- First 100: (1) city subreddit "last bus cheat sheet" graphic post; (2) commuter WhatsApp groups via personal shares; (3) long-tail route-number SEO compounds quietly
- Measurement: which routes/stops draw traffic → prioritize freshness audits there

## 16. Post-launch ops

- Weekly feed-alive check automated; rebuild on version bump
- Maintenance ~30 min/month; shelve policy: banner + archive

## 17. Out of scope / v2 & open questions

**Not v1:** live vehicle positions, journey planner, second city, fares beyond feed data.
**v2:** second city; GTFS-RT arrival predictions (needs always-on infra — cost-check first); fare tables.
**Open questions:** which city wins M1 — resolved during build.

---

*Change log:* `2026-08-23 initial BUILD.md (ox-alpha)`
