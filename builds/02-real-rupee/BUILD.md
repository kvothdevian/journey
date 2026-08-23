# BUILD.md — Real Rupee

## 0. Agent kickoff prompt

> Copy-paste into a fresh agent session to start or resume.

```text
You are the build agent for real-rupee. Read
C:\Users\Aman\Projects\journey\builds\02-real-rupee\BUILD.md in full before writing
anything. Aman specs and reviews; you write all code.

Rules of engagement:
- Work milestone by milestone. Never start Mn+1 before Mn passes its review gate.
- At each gate stop and produce a review packet: what changed, files touched, how to
  verify by hand, known risks. Aman is a non-coder; write for that audience.
- Stack decisions in section 5 are yours at M1 among listed options; record pick +
  rationale there before coding.
- If any GATE fails, STOP, log it in section 17, propose alternatives. Never
  improvise past a gate.
- $0 means $0. Any new service needs a free-tier ledger row (section 8) first.
- Follow journey/AGENTS.md and design.md tokens for UI work.
```

---

## 1. Identity

| Field | Value |
|---|---|
| Name | Real Rupee |
| Slug | `real-rupee` |
| Catalog ref | `docs/project-ideas.html#i02` |
| Complexity tag | WEEKEND |
| Honest time | 2–3 days part-time |
| Status | NOT STARTED |
| Repo / Live URL | created at M1 |

One-line pitch: What is ₹10,000 from 1995 worth today — shown not just as an inflated number but in gold grams, milk and movie tickets. Inflation made tangible.

## 2. Goal & success criteria

**Problem.** Indians constantly reason across decades ("papaji bought a house for ₹2 lakh in 1988") with no tool that makes CPI-adjusted value *feel* real. Existing calculators emit one meaningless multiplier.

**Target user.** Anyone arguing about "those days"; personal-finance bloggers needing real-return math; students. Evergreen search demand: "value of ₹10000 in 1990 today".

**Success criteria:**
- [ ] Indexed by Google with ≥3 decade landing pages ranking within 60 days
- [ ] ≥50 calculator completions in first month (client-side counter heuristic or CF Analytics)
- [ ] One hand-verifiable calculation matches published CPI math exactly
- [ ] ₹0 total spend verified month one

## 3. Acceptance gates (GATE)

- [ ] $0 verified via §8 ledger; zero runtime third-party calls
- [ ] No regulatory landmines; educational framing + disclaimer live
- [ ] CPI series fetched, anchored against RBI Handbook values
- [ ] Distribution playbook §15 ready (decade pages + blogger outreach)
- [ ] Fits WEEKEND tag (≤3 part-time days)
- [ ] README + this doc current at ship

## 4. Data source spec

### Primary source
| Field | Value |
|---|---|
| Source name | World Bank CPI inflation API (India) |
| Exact location | `https://api.worldbank.org/v2/country/IND/indicator/FPCPI.TOTL?format=json` (CPI, 1960→) |
| Access method | Build-time HTTP fetch → normalized `cpi.json` committed to repo |
| Auth setup | None |
| License | CC BY 4.0 (attribute World Bank) |
| Update cadence | Annual |
| Volume | ~65 rows |

Depth supplement: RBI *Handbook of Statistics on the Indian Economy* (pre-1960/general index) — free XLSX at `rbi.org.in`; use only if extending below 1960.

### Fallback source
RBI Handbook CPI-IW/CPI-combined tables parsed from XLSX. Tradeoff: parsing burden, but authoritative and finer-grained.

### Kill-gate condition (GATE)
If both WB API and RBI XLSX are unavailable/unparseable at M1, pause. Do NOT substitute ad-hoc inflation tables scraped from blog posts.

### Ingestion contract
- Refresh: build-time script `scripts/fetch-cpi.mjs`, run manually annually
- Idempotency: wholesale regeneration, deterministic year-keyed output
- Drift detection: script warns if any historical year's value changes >0.1pp vs committed
- Validation: monotonic index sanity, no null years in range, anchor values pinned in test fixture

## 5. Tech stack (agent decides at M1)

| Layer | Options (tradeoffs) | Decision + why |
|---|---|---|
| Framework/render | (a) Astro SSG (b) single static HTML+JS page | |
| Charting | (a) Chart.js vendored (b) inline SVG line drawn by script | |
| Goods price source | (a) curated static `goods.json` (gold via WB Pink Sheet annual avg; others hand-researched) (b) live retail APIs (none free/reliable — rejected) | |
| Hosting | (a) Cloudflare Pages (b) GitHub Pages | |
| Analytics | (a) none (b) Cloudflare Web Analytics | |

Constraints: everything vendored; works offline after load; Indian digit grouping (lakh/crore) everywhere amounts render.

## 6. System design

### Architecture sketch
```
[WB CPI API] --build--> cpi.json {year:index}
[curated research] ------> goods.json {item:[{year,price}]}
Client: pick amount + two years -> ratio -> result card
  -> "in real things" table -> purchasing-power chart -> share PNG
```

### Component responsibilities
- `fetch-cpi.mjs`: API → validated cpi.json
- `Calculator`: amount + year sliders → equivalent value; handles missing-year edges (nearest-year interpolation documented)
- `GoodsPanel`: renders what-that-bought rows (gold grams, milk/litre, petrol/litre, movie ticket)
- `PowerChart`: purchasing-power decline line, hoverable

### Data model
```jsonc
// cpi.json
{ "source":"...", "updated":"ISO", "index": { "1960": 1.7, ..., "2025": 214.5 } }
// goods.json
{ "gold_10g": {"1960":111,"1990":3200,...}, "milk_litre": {...}, "petrol_litre": {...}, "movie_ticket": {...} }
```

### API surface
None — static site.

### Traffic model vs limits
| Metric | Estimate | Limit source | Headroom |
|---|---|---|---|
| Visits/mo | 5k–50k evergreen | Pages serving | unlimited at $0 |
| Runtime API calls | 0 | n/a | n/a |

## 7. Frontend spec

### Route map
| Route | Purpose | Render strategy | SEO target |
|---|---|---|---|
| `/` | Calculator + goods panel + chart | prerendered + client JS | "rupee value calculator" |
| `/rupee-[decade]` ×5 | Pre-rendered decade explainers (1970/80/90/2000/2010) | SSG | "value of rupee in 1990" etc. |

### Page-by-page content spec
- `/`: H1 "What did the rupee used to buy?", amount input + from/to year selects, big result figure, goods table, chart, methodology link, share button
- Decade pages: narrative explainer (~600 words), embedded pre-computed examples, CTA linking to `/` calculator with prefilled query params

### UI states
- **Empty:** defaults prefilled (₹10,000 · 1995 → today) so page never looks empty
- **Loading:** instant (local JSON)
- **Error:** year range inverted → swap automatically with notice; non-numeric input blocked at field level
- **Degraded/offline:** fully functional offline post-load

### Design system compliance
design.md tokens; saffron accent for the headline figure; mono plates for year labels; NO blue; grayscale-legible.

## 8. Free-tier ledger

| Service | Plan | Hard limit | Expected usage | Headroom | Cliff risk | Notes |
|---|---|---|---|---|---|---|
| Cloudflare Pages | Free | unlimited static req | trivial | huge | LOW | |
| World Bank API | Free | generous, build-time only | 1 call/yr | huge | LOW | attribution required |

Nothing else without a row here.

## 9. Repo layout & conventions

```
real-rupee/
├── scripts/fetch-cpi.mjs
├── src/data/{cpi,goods}.json
├── src/pages/{index,rupee-[decade]s}.astro
├── src/components/{Calculator,GoodsPanel,PowerChart,ShareCard}.astro
├── raw/                      # fetched responses kept for provenance
└── README.md
```

Conventional commits; PR per milestone; README with pitch, screenshots, WB/RBI attribution, local-dev steps.

## 10. Agent build plan

### M1 — CPI pipeline (GATE)
- Scope: fetch WB series → cpi.json with anchors
- Files: `scripts/fetch-cpi.mjs`, `src/data/cpi.json`, `raw/`
- Done when: script exits clean; 3 anchor years match RBI Handbook values exactly
- Aman verifies:
  1. Agent shows the 3 anchors side-by-side with RBI handbook screenshots/values
  2. `cpi.json` opens and covers 1960→latest without gaps
- Rollback/abort note: mismatch → investigate base-year differences (CPI vs IIP) before proceeding; document resolution

### M2 — Calculator core
- Scope: amount + dual-year picker → computed equivalents
- Done when: ₹10,000/1995 case matches hand-computed CPI ratio exactly; edge years clamp gracefully
- Aman verifies: one full hand calculation from printed formula vs displayed figure

### M3 — Goods panel
- Scope: curate `goods.json` (10 items × ~6 decades) with source notes per row
- Done when: table renders; every row has a source footnote
- Aman verifies: 3 spot-checks against his own memory/public archives; flags anything implausible

### M4 — Chart + share card + decade pages
- Scope: purchasing-power chart; canvas share card; 5 SSG decade pages with OG meta
- Done when: Lighthouse mobile ≥90; decade pages carry unique titles/descriptions
- Aman verifies: WhatsApp OG preview correct; decade page copy reads naturally (no AI-stiffness)

### M5 — Ship + submit sitemap + blogger outreach kit
- Done when: §3 gates ticked; status SHIPPED
- Aman verifies: production URL live; sitemap submitted; 3 draft outreach DMs ready in README-contribution notes

## 11. Edge cases & failure modes

- Base-year rebasing (2010 vs 2012 series) changes ratios — pin one series, document which
- Missing current year mid-cycle: default "latest available", label it visibly
- Gold prices pre-1963 unreliable — goods table starts where data exists; never interpolate silently
- Devanagari-free copy v1 but Indian numbering (₹1,00,000) mandatory
- Year slider granularity on mobile: use selects, not drag-sliders (thumb precision)

## 12. Known pitfalls

- Mixing CPI series (IW vs combined vs rural) produces indefensible numbers — pick one, name it
- Goods nostalgia bait without sourcing invites quote-tweet debunking
- SEO decade pages that are thin doorways get ignored — give each real narrative content
- Silent interpolation between sparse data points reads as precision that doesn't exist

## 13. Security & compliance

- Disclaimers: "Approximate educational estimates from public indices. Not financial advice."
- Attribution: World Bank CC-BY credit + RBI citation on methodology section
- PII: none collected
- Never do: gold/investment recommendations; "buy gold before…" style copy

## 14. Testing plan

Manual: hand-compute 3 cases across different decades; mobile walkthrough; offline reload; share-card thumbnail legibility.
Automated: anchor-value fixtures in CI; JSON schema check; link checker; Lighthouse budget (JS ≤ 40KB gz).

## 15. Launch & distribution playbook

- Timing: evergreen; ship anytime, but December/January (financial-resolution season) preferred
- First 100 visitors: (1) r/india nostalgia thread replies with calculator link where genuinely relevant; (2) Twitter poll "Guess what ₹100 bought in 1970" linking result; (3) pitch 5 personal-finance bloggers as a free embeddable calculator; (4) decade pages target long-tail queries via sitemap
- Seed-post draft included in repo `docs/launch.md`
- Measurement: CF Web Analytics referrers; decade-page traffic split tells which SEO bets work

## 16. Post-launch ops

- Annual: re-run CPI fetch (Jan), append goods year if researched
- Monitoring: scheduled build failure email via Actions
- Maintenance: ~1 hr/year; decommission after 2 dormant years with redirect note

## 17. Out of scope / v2 & open questions

**Not v1:** city-level CPI; salary deflators; saved scenarios/accounts; vernacular UI.
**v2:** embeddable widget; "salary in 1990" converter; state-level series.
**Open questions:** *(none yet)*

---

*Change log:* `2026-08-23 initial BUILD.md (ox-alpha)`
