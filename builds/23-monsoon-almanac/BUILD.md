# BUILD.md — Monsoon Almanac

## 0. Agent kickoff prompt

```text
You are the build agent for monsoon-almanac. Read
C:\Users\Aman\Projects\journey\builds\23-monsoon-almanac\BUILD.md fully first.
Aman specs and reviews; you write all code.

Rules: milestone-by-milestone with review gates; review packets for a non-coder;
stack decisions yours at M1 among listed options (record pick + rationale); STOP
and log in section 17 if any GATE fails; free-tier ledger row before any new
service; follow AGENTS.md and design.md. Data honesty rules: onset dates are
ESTIMATES from gridded data — labeled as such everywhere, validated against IMD's
official Kerala onset anchor. No forecasts ever, no crop advice ever.
```

---

## 1. Identity

| Field | Value |
|---|---|
| Name | Monsoon Almanac |
| Slug | `monsoon-almanac` |
| Catalog ref | `docs/project-ideas.html#i23` |
| Complexity tag | WEEKEND |
| Honest time | 3–4 days part-time |
| Status | NOT STARTED |

Pitch: Historical weather normals for any Indian district — when the rain actually arrived each year, how late it was, what a "normal" June really looks like. Climate change made local.

## 2. Goal & success criteria

**Problem.** Every monsoon the news says "30% deficient" with no local context. Farmers, gardeners, planners reason from memory; gridded historical data exists but sits behind meteorologist tools.

**Target user.** District-level curious public: farmers, gardeners, wedding/event planners, climate-interested readers.

**Success criteria:**
- [ ] 150 districts loaded, 10-year onset/withdrawal series each
- [ ] Onset estimates within a few days of IMD's official announcements on the Kerala anchor series
- [ ] ≥300 visits during June onset window
- [ ] ₹0 spend

## 3. Acceptance gates (GATE)

- [ ] $0 verified incl. API quota math
- [ ] No landmines: estimates labeled, no forecast/advice language anywhere
- [ ] Kerala-onset validation passed
- [ ] Fits WEEKEND

## 4. Data source spec

### Primary source
| Field | Value |
|---|---|
| Source name | Open-Meteo Historical Weather API (ERA5 reanalysis) |
| Exact location | `https://archive-api.open-meteo.com/v1/archive` — daily precipitation per district centroid, 2015→now |
| Access method | Build-time script `scripts/fetch-weather.mjs`: 150 requests (one per district, multi-year payload) |
| Auth setup | None (free non-commercial tier) |
| License | Open-Meteo CC BY / terms — non-commercial OK, attribute |
| Volume | ~550k daily rows processed → ~1.5k derived rows shipped |

Cross-check source: IMD Pune data portal (`imdlib`-accessible gridded data; also IMD's public onset announcements as validation anchor).

### Fallback source
IMD gridded rainfall datasets directly (.GRIB parsing burden higher) or data.gov.in district rainfall datasets (coarser). Tradeoffs documented.

### Kill-gate condition (GATE)
If onset algorithm can't reproduce IMD's official Kerala onset dates within ±4 days across available years at M2, STOP and revisit algorithm/definition before scaling to districts.

### Ingestion contract
- Annual refresh post-monsoon (October) via Actions; commit-on-diff
- Idempotency: (district, year) keyed derived records
- Validation: precipitation bounds ≥0; impossible onset sequences (withdrawal before onset) rejected; outlier scan report reviewed by Aman
- Onset definition (documented on-site): first 3-day spell with cumulative rain ≥25mm after May 20; withdrawal = last day before 5mm accumulated over trailing 7 days post-Sept 15 — simplified, labeled estimate

## 5. Tech stack (agent decides at M1)

| Layer | Options (tradeoffs) | Decision + why |
|---|---|---|
| Framework/render | (a) Astro SSG /district/[slug] ×150 | |
| Charting | vendored | |
| Hosting | (a) Cloudflare Pages (b) GitHub Pages | |

Constraints: zero runtime API calls; charts readable grayscale; district search handles transliterations.

## 6. System design

### Architecture sketch
```
[Open-Meteo archive] --build--> normals.json {district, years:[{onset,
  withdrawal, jun_sep_total}], normal_curve[122]}
Astro SSG /district/[slug]: year-strip viz + cumulative chart vs normal
Actions annual refresh (Oct): append year -> rebuild
```

### Components
- `fetch-weather.mjs`: pull + cache raw responses in `raw/`
- `onset.ts`: definition implementation + unit tests against synthetic series
- `DistrictPage`: onset calendar-strip (each year a colored cell + date), cumulative-rain chart overlaying "normal" band
- `SearchBox`: transliteration-tolerant district finder

### Data model
```jsonc
{ "districts": [{"slug":"","name":"","state":"","lat":0,"lon":0}],
  "series": {"<slug>": {"years":[{"y":2016,"onset":"06-08","withdrawal":"09-28","jun_sep_mm":1200}],
              "normal_curve":[0.0,...] }} }
```

### API surface
None.

### Traffic vs limits
Build-time calls: ~150/year — far inside free quotas. Serving static unlimited.

## 7. Frontend spec

### Route map
| Route | Purpose | SEO target |
|---|---|---|
| `/` | Map/list of districts + explainer | "monsoon onset date india", "[state] rainfall history" |
| `/district/[slug]` ×150 | The almanac page | "[district] rainfall history", "monsoon [district]" long tail |

### UI states
- **Empty:** n/a static
- **Loading:** instant
- **Error:** n/a
- **Degraded:** data-vintage chip ("through monsoon 2025") always visible

### Design system compliance
design.md tokens; year-strip uses jade intensity ramp WITH printed dates (shape+label); deficit years coral+▲ glyph; grayscale-legible mandatory.

## 8. Free-tier ledger

| Service | Plan | Hard limit | Expected usage | Headroom | Cliff risk | Notes |
|---|---|---|---|---|---|---|
| Open-Meteo archive API | Free non-commercial | fair-use rate limits | 150 req/year build-time | huge | LOW | commercial use would need paid tier — keep non-commercial |
| Cloudflare Pages | Free | unlimited static | trivial | huge | LOW | |

## 9. Repo layout & conventions

Standard Astro; `raw/open-meteo/{district}.json` provenance; `scripts/fetch-weather.mjs`; `src/data/normals.json`. PR/milestone; README methodology summary + attribution.

## 10. Agent build plan

### M1 — Single-district pipeline (GATE-lite)
- Scope: one district's 10-year daily series → derived records
- Done when: known flood/drought years appear plausibly (cross-checked vs news memory)
- Aman verifies: agent presents his home district's wettest/driest years vs his recollection + news
### M2 — Onset algorithm + Kerala anchor (HARD GATE)
- Scope: implement definition; validate vs IMD's officially announced Kerala onset dates (public record)
- Done when: all available years within ±4 days
- Aman verifies: side-by-side table our estimate vs IMD announcement
- Abort: miss ⇒ revise definition (spell threshold/window) before ANY district scaling
### M3 — Scale 150 districts + outlier scan
- Aman verifies: reviews outlier-flag report; approves or excludes flagged districts
### M4 — District pages + search
- Aman verifies: his district's story reads true; estimate-labels unmissable
### M5 — Methodology page + refresh cron + ship pre-June

## 11. Edge cases & failure modes

- ERA5 gridded ≠ station reality (coastal/orographic variance): stated limitation prominently
- Bimodal rainfall regions (TN northeast monsoon): onset logic misfits — either exclude or add NE-monsoon variant note; default exclude with explanation
- Missing recent months (reanalysis lag): vintage chip honest
- Duplicate district names across states: state-qualified slugs
- Leap years/day-count drift in normal curve: normalized to Jun 1–Sep 30 window

## 12. Known pitfalls

- False precision (onset to exact day from gridded data) — label ±window honestly
- Forecast temptation every June — banned forever (IMD owns forecasts)
- Crop-advice creep ("best sowing time") — advisory territory, banned
- News-media misuse without context — methodology page written quotable

## 13. Security & compliance

- Disclaimers: "Estimates from ERA5 gridded reanalysis via Open-Meteo. Not an IMD product and not a forecast. For context, not operational decisions."
- Attribution: Open-Meteo/ERA5 + IMD anchor citations on methodology
- Never do: forecasts, agricultural recommendations, disaster-scare framing

## 14. Testing plan

Manual: anchor table audit; district narrative spot-checks; grayscale chart legibility; mobile pass.
Automated: onset unit tests on synthetic series; validation assertions; Lighthouse budget.

## 15. Launch & distribution playbook

- Timing: HARD dependency — live by mid-May, publish onset-map thread when Kerala onset lands (June)
- First 100: (1) Twitter onset-map thread timed to first rains; (2) farming YouTube comment sections; (3) r/india monsoon threads; (4) long-tail district SEO compounds annually
- Measurement: June-window traffic spike shape; district-page distribution

## 16. Post-launch ops

- Annual October refresh (~1 hr); vintage chip automation
- Maintenance ~1 hr/year; archive policy standard

## 17. Out of scope / v2 & open questions

**Not v1:** forecasts, crop advice, all 780 districts, temperature normals, NE-monsoon regions.
**v2:** full-district coverage; temperature almanac; "your district's climate shift" decade-compare view.
**Open questions:** *(none yet)*

---

*Change log:* `2026-08-23 initial BUILD.md (ox-alpha)`
