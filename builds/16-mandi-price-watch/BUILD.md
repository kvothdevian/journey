# BUILD.md — Mandi Price Watch

## 0. Agent kickoff prompt

```text
You are the build agent for mandi-price-watch. Read
C:\Users\Aman\Projects\journey\builds\16-mandi-price-watch\BUILD.md fully first.
Aman specs and reviews; you write all code.

Rules: milestone-by-milestone with review gates; review packets for a non-coder;
stack decisions yours at M1 among listed options (record pick + rationale); STOP
and log in section 17 if any GATE fails; free-tier ledger row before any new
service; follow AGENTS.md and design.md. Price information service only: never
price predictions, never brokerage, never "should I sell" framing. Data comes from
the government's own feed — cite it everywhere.
```

---

## 1. Identity

| Field | Value |
|---|---|
| Name | Mandi Price Watch |
| Slug | `mandi-price-watch` |
| Catalog ref | `docs/project-ideas.html#i16` |
| Complexity tag | TWO-WEEK |
| Honest time | 2–3 wks |
| Status | NOT STARTED |

Pitch: Daily wholesale mandi prices for any commodity × market, with watchlists and email alerts. Web-first, no app install, built on the government's own AGMARKNET feed.

## 2. Goal & success criteria

**Problem.** AGMARKNET publishes daily prices from 3,000+ mandis; the portal is hostile (ASP.NET postbacks) and agri apps are install-heavy ad-funnels.

**Target user.** Small traders, FPOs, food processors, smartphone farmers, commodity watchers. Searches: "onion price lasalgaon today".

**Success criteria:**
- [ ] Top-20 commodities syncing daily; values match official portal same-day on audits
- [ ] Watchlist → threshold alert delivered end-to-end for a seeded crossing
- [ ] ≥500 organic visits during a commodity news spike or SEO indexing within 60 days
- [ ] ₹0 spend

## 3. Acceptance gates (GATE)

- [ ] $0 verified incl. API quota headroom documented
- [ ] No landmines: information service, no predictions/brokerage
- [ ] Sync idempotency proven (double-run = zero dupes)
- [ ] Alert idempotency proven (one email per crossing)
- [ ] Fits TWO-WEEK

## 4. Data source spec

### Primary source
| Field | Value |
|---|---|
| Source name | AGMARKNET via data.gov.in OGD API |
| Exact location | `https://api.data.gov.in/resource/9ef84268-d588-465a-a308-a864a43d0070` — "Current Daily Price of Various Commodities from Various Markets (Mandi)" (verified live Aug 2026) |
| Access method | GitHub Actions daily 06:00 IST: paginated fetch filtered to top-20 commodities → upsert Supabase |
| Auth setup | Register data.gov.in (free) → API key → repo secret `DATAGOVIN_KEY` |
| License | Government Open Data License — attribute DMI/MoA + data.gov.in |
| Volume | ~500 rows/day ingested (~180k/yr) |

### Fallback source
Community keyless mirror `mandi-api.onrender.com` (5 states) as emergency read-path; manual CSV import from agmarknet.gov.in exports. Tradeoffs: coverage/latency.

### Kill-gate condition (GATE)
If the data.gov.in resource is deprecated/403 AND fallbacks fail >7 days, site freezes with last-updated banner; do not scrape the ASP.NET portal.

### Ingestion contract
- Cron daily; pagination loop respecting API limits; single polite pass/day
- Idempotency: natural key (date, market_code, commodity_code); upsert
- Validation: price bounds (min≤modal≤max; all >0), arrivals ≥0; schema field assertions
- Drift detection: field-name change → alert email; no partial writes

## 5. Tech stack (agent decides at M1)

| Layer | Options (tradeoffs) | Decision + why |
|---|---|---|
| Framework/render | (a) Astro SSG commodity pages + CF Pages Functions for series API | |
| Database | (a) Supabase Postgres free (b) Neon | default (a) |
| Auth | (a) Clerk free 50k MAU — fast UI (b) Supabase Auth single-vendor | |
| Email | Brevo 300/day | |
| Jobs | GitHub Actions cron | |
| Hosting | (a) Cloudflare Pages+Functions (b) Vercel hobby | |

Constraints: sparklines inline SVG (no chart lib needed v1); MSP reference line where published (data.gov.in MSP dataset).

## 6. System design

### Architecture sketch
```
Actions 06:00 IST --> api.data.gov.in (paginated) --> validate
  --> upsert Supabase prices
Pages Functions: /api/series?commodity=&market= -> JSON window
Astro SSG: /commodity/[slug] ×20 (+ market pages later)
Alert job daily: watches vs latest prices -> threshold crossed?
  -> one email per watch-crossing (Brevo) -> alert_log row
Clerk: accounts -> watchlists CRUD
```

### Components
- `sync.mjs`: ingest pipeline w/ validation
- `SeriesAPI`: date-window query endpoint (90d default)
- `CommodityPage`: today's modal/min/max by top markets + sparkline per major market + trend note-free
- `Watchlists`: auth'd CRUD + threshold config (max price trigger)
- `AlertJob`: evaluation + dedupe via alert_log natural key (watch_id, date, direction)

### Data model
```sql
markets(code pk, name, district, state);
commodities(code pk, name, slug unique);
prices(price_date, market_code fk, commodity_code fk,
       min_p, max_p, modal_p, arrivals, primary key(date,market_code,commodity_code));
users_ref(clerk_id pk, email);
watches(id pk, user_id fk, commodity_code fk, market_code fk null /*any*/,
        max_price_trigger numeric, active bool);
alert_log(watch_id, price_date, primary key(watch_id, price_date));
```

### API surface
| Endpoint | Method | Notes |
|---|---|---|
| `/api/series` | GET | params commodity, market?, days? ≤365; cached 30min |
| `/api/watches` | POST/DELETE | auth'd Clerk |
| `/health` | GET | sync freshness probe |

### Traffic vs limits
| Metric | Estimate | Limit | Headroom |
|---|---|---|---|
| data.gov.in calls/day | ~25 paginated calls | per-key daily quota (record number at M1) | safe at 1 pass/day |
| DB growth | ~180k rows/yr ≈ <50MB | 500MB | years |
| Emails/day | <100 typical | 300 | OK |
| Visits spike | 50k/day crisis | static + light API cache | fine |

## 7. Frontend spec

### Route map
| Route | Purpose | SEO target |
|---|---|---|
| `/` | Commodity grid + search | "mandi prices today" |
| `/commodity/[slug]` ×20 | Per-commodity explorer | "onion price today", "[commodity] rate [city] mandi" |
| `/account/watches` | Watchlist manager | — |

### UI states
- **Empty:** market with no data today shows last-reported date honestly
- **Loading:** skeletons on async series
- **Error:** API failure inline retry; stale-data banner if sync >48h old
- **Degraded:** fallback-source chip when serving mirror data

### Design system compliance
design.md tokens; price deltas ▲▼ glyph+color; sparkline mono-stroke; ₹ figures JetBrains Mono; no red/green-only distinctions.

## 8. Free-tier ledger

| Service | Plan | Hard limit | Expected usage | Headroom | Cliff risk | Notes |
|---|---|---|---|---|---|---|
| data.gov.in API | Free key | daily quota (document at M1) | ~25 calls/day | safe | MED — quota unknown until registration | 1 pass/day policy |
| Supabase | Free | 500MB / pause-after-idle | weekly keep-alive job | OK | MED | runbook |
| Clerk | Free | 50k MAU | tiny | huge | LOW | |
| Brevo | Free | 300/day | <100 typical | OK | LOW | |
| Cloudflare Pages/Functions | Free | 100k fn req/day | <10k even viral | huge | LOW | |
| GitHub Actions | Free | fair use | 30 runs/mo | huge | LOW | |

## 9. Repo layout & conventions

```
mandi-price-watch/
├── .github/workflows/sync.yml, alerts.yml
├── jobs/{sync,alerts}.mjs
├── functions/api/{series,watches}.ts
├── supabase/migrations/*
├── src/pages/commodity/[slug].astro, index.astro
├── docs/runbook-{supabase-pause,datagov-quota}.md
└── README.md
```

PR/milestone; secrets via env; README attribution block.

## 10. Agent build plan

### M1 — Feed integration (GATE)
- Scope: onion×Maharashtra pull end-to-end into Supabase
- Done when: same-day values match agmarknet.gov.in portal exactly for 5 markets; quota documented in §8
- Aman verifies: side-by-side portal vs our DB for his district's market
### M2 — Full daily sync + idempotency drill
- Aman verifies: agent runs sync twice back-to-back; row count unchanged
### M3 — Series API + commodity pages
- Aman verifies: 30-day chart shape matches portal's own graph; last-updated honest
### M4 — Clerk + watchlists
- Aman verifies: creates 3 watches incl. any-market variant; survives logout/login
### M5 — Alerts pipeline
- Scope: threshold eval + Brevo send + dedupe log
- Aman verifies: seeds a guaranteed crossing → receives exactly ONE email; unsub link works
### M6 — Ship before peak marketing season (Oct–Nov)

## 11. Edge cases & failure modes

- Missing market reports on given day: show last-reported + date (farmers punish silence less than wrongness)
- Arrivals=0 rows (holiday): still valid price records — don't drop
- Commodity/market renames in feed: code-keyed, alias display names
- Feed lag after weekends: banner "government feed updates by [time]" expectation-setting
- Duplicate watch triggers across days: alert_log key prevents spam

## 12. Known pitfalls

- Prediction temptation ("prices will rise") — banned permanently; one prediction ruins the trust moat
- App-install envy: web-first IS the differentiator; resist PWA-push complexity v1
- Quota surprise killing sync silently — failure alerts mandatory
- Crisis traffic without caching = Functions limits breach — cache headers set day one

## 13. Security & compliance

- Disclaimers: "Wholesale prices from AGMARKNET (DMI, Ministry of Agriculture) via data.gov.in. Informational only."
- Attribution: every page footer + API responses include source metadata
- PII: email via auth provider; watchlists private
- Never do: predictions, brokerage/referrals, selling farmer contact data, ads from produce buyers v1

## 14. Testing plan

Manual: portal cross-checks (M1/M3); double-sync drill; alert fire + dedupe check; mobile low-bandwidth pass.
Automated: validation assertions; golden fixtures for parser; alert-dedupe unit test; Lighthouse budget.

## 15. Launch & distribution playbook

- Timing: ship pre-Oct–Nov marketing season; crisis spikes (onion/tomato) are guaranteed future windfalls
- First 100: (1) seed FPO/agri WhatsApp groups via personal outreach; (2) r/IndianStockMarket during commodity news; (3) long-tail SEO per commodity+market compounds fastest
- Measurement: search-console query report; alert-subscriber growth

## 16. Post-launch ops

- Daily sync zero-touch; weekly glance at freshness probe
- Maintenance ~1 hr/month; runbooks for pause/quota events

## 17. Out of scope / v2 & open questions

**Not v1:** retail prices, SMS/WhatsApp alerts, forecasting, full 3000-mandi coverage (top markets per commodity v1).
**v2:** regional-language UI; more commodities/markets; WhatsApp alert tier via approved APIs (cost-checked first).
**Open questions:** *(none yet)*

---

*Change log:* `2026-08-23 initial BUILD.md (ox-alpha)`
