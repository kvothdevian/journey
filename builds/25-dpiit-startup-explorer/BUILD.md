# BUILD.md — DPIIT Startup Explorer

## 0. Agent kickoff prompt

```text
You are the build agent for dpiit-startup-explorer. Read
C:\Users\Aman\Projects\journey\builds\25-dpiit-startup-explorer\BUILD.md fully
first. Aman specs and reviews; you write all code.

Rules: milestone-by-milestone with review gates; review packets for a non-coder;
stack decisions yours at M1 among listed options (record pick + rationale); STOP
and log in section 17 if any GATE fails; free-tier ledger row before any new
service; follow AGENTS.md and design.md. M1 IS A KILL-GATE: if no public
recognition dataset is verifiably available, stop and report instead of scraping
behind login walls. Company-level public facts only — no founder PII, clear
non-affiliation disclaimer everywhere.
```

---

## 1. Identity

| Field | Value |
|---|---|
| Name | DPIIT Startup Explorer |
| Slug | `dpiit-startup-explorer` |
| Catalog ref | `docs/project-ideas.html#i25` |
| Complexity tag | TWO-WEEK |
| Honest time | ~2 wks after M1 gate |
| Status | NOT STARTED |

Pitch: Browse India's DPIIT-recognized startups by city, sector and year — the "who's building what in Indore?" lookup founders, recruiters and journalists keep improvising in spreadsheets.

## 2. Goal & success criteria

**Problem.** 150k+ recognized startups exist; ecosystem views cover only the top 5%. Official directory is search-hostile; Tracxn/Crunchbase are paid and global-first.

**Target user.** Founders scouting competitors/communities, recruiters, journalists, policy students, E-cell colleges.

**Success criteria:**
- [ ] Cleaned dataset browsable across ~80 city pages + ~30 sector pages
- [ ] Aman audits 30 random records against source lists — clean pass
- [ ] ≥8 pilot-city ecosystem cards shared by local communities month one
- [ ] ₹0 spend

## 3. Acceptance gates (GATE)

- [ ] M1 dataset gate passed (see §4)
- [ ] $0 verified
- [ ] Non-affiliation disclaimer + privacy posture live site-wide
- [ ] Fits TWO-WEEK post-gate

## 4. Data source spec

### Primary source
| Field | Value |
|---|---|
| Source name | Startup India / DPIIT recognition data |
| Exact location | Candidates checked at M1: startupindia.gov.in public directories/downloads; data.gov.in "Startup India" datasets; field-verified state lists |
| Access method | One-time download → cleaning pipeline → committed normalized JSON |
| Auth setup | None for public downloads; anything behind login = out of bounds |
| License | Government open data norms; attribute DPIIT/Startup India; referential name use |
| Volume | Up to ~150k slim rows + precomputed aggregates |

### Fallback source
Curated pilot (10 cities hand-assembled from public lists). Tradeoff: partial coverage, full quality control.

### Kill-gate condition (GATE)
M1: if no verifiable public machine-readable source exists, present findings + recommend either curated-pilot fallback or shelve. Never scrape login-gated portals.

### Ingestion contract
- Build-time cleaning script `scripts/clean.mjs`
- Idempotency: deterministic entity keys (name-normalized + city)
- Validation: sector/city normalization tables versioned in repo; dedupe report reviewed; recognition-date sanity bounds (2016→now)
- Drift detection: annual re-pull when government updates lists

## 5. Tech stack (agent decides at M1)

| Layer | Options (tradeoffs) | Decision + why |
|---|---|---|
| Framework/render | (a) Astro SSG city+sector pages + client search over top-cities index | |
| Data store | (a) static JSON aggregates + downloadable zipped full set (transparency page) (b) Supabase (defer unless search demands) | |
| Charting | vendored | |
| Hosting | (a) Cloudflare Pages (b) GitHub Pages | |

Constraints: zero backend v1; shareable ecosystem stat cards via canvas.

## 6. System design

### Architecture sketch
```
[recognition lists] --clean.mjs--> startups.json (slim) 
  + aggregates {city:{by_year,by_sector}, sector:{by_state}}
Astro SSG: /city/[slug] ×~80, /sector/[slug] ×~30
Search: client fuzzy over names (top cities first)
/data page: methodology + full-dataset download (zip)
```

### Components
- `clean.mjs`: normalization (city spellings, sector taxonomy mapping), dedupe engine with conflict report
- `CityPage`: growth-by-year chart, top sectors, notable names list, share card CTA
- `SectorPage`: geography spread visualization
- `EcosystemCard`: canvas stat-card generator per city

### Data model
```jsonc
{ "startups": [{"name":"","sector_std":"","city_std":"","state":"","recognized_on":""}],
  "agg_city": {"<slug>":{"total":0,"by_year":{},"top_sectors":[],"notable":[]}},
  "agg_sector": {"<slug>":{"by_state":{}}} }
```

### API surface
None.

### Traffic vs limits
Static aggregates; founder-Twitter spikes free.

## 7. Frontend spec

### Route map
| Route | Purpose | SEO target |
|---|---|---|
| `/` | City grid + search + explainer | "startups in india list", "dpiit recognized startups" |
| `/city/[slug]` ×80 | Ecosystem pages | "startups in pune", "[city] startup list" long tail |
| `/sector/[slug]` ×30 | Sector geography | "fintech startups india by city" |
| `/data` | Methodology + downloads | trust |

### UI states
- **Empty:** low-data cities show honest counts + "know more? submit correction" path
- **Loading:** instant static
- **Error:** search no-match suggests nearby cities
- **Degraded:** data-vintage chip ("as of [pull date]")

### Design system compliance
design.md tokens; growth charts jade with printed totals; sector chips neutral ink; NO funding-baity colors; cards legible as LinkedIn thumbnails.

## 8. Free-tier ledger

Single-row: static hosting only.

## 9. Repo layout & conventions

Standard Astro; `raw/dpiit/` provenance; `scripts/clean.mjs` + `taxonomy/{cities,sectors}.json`; `src/data/*.json`. PR/milestone; README non-affiliation statement + attribution.

## 10. Agent build plan

### M1 — DATASET VERIFICATION KILL-GATE
- Scope: locate + download candidate public sources; assess quality/licensing
- Done when: a viable source confirmed OR fallback decision taken with Aman
- Aman verifies: agent presents candidates table (URL, fields, coverage, license) and recommendation
- Abort path: nothing viable ⇒ curated-pilot pivot or shelve — documented decision
### M2 — Cleaning pipeline
- Scope: normalize + dedupe full dataset
- Done when: dedupe/conflict reports reviewed; 30-record audit passes
- Aman verifies: his own city's recognizable names present; obvious dupes absent
### M3 — Pilot city pages (8)
- Aman verifies: counts pass smell-test vs news claims ("Pune has N startups")
### M4 — Scale pages + sector pages + search
### M5 — Share cards + data page + ship into funding-news cycle

## 11. Edge cases & failure modes

- Entity names in mixed scripts/case variants: normalization table + conservative merge (only merge on strong match; near-matches flagged not auto-merged)
- Recognition date missing for some rows: exclude from time-series but keep in totals, disclosed
- Sector taxonomy chaos (free-text sectors): mapping to ~30 canonical buckets with visible unmapped bucket
- City granularity variance (locality vs district): normalize to metro/district level, documented
- Defunct companies still listed: unavoidable; vintage chip + methodology note handle it

## 12. Known pitfalls

- Founder-PII creep (emails, phones from other sources) — hard fence: registration facts only
- Implying DPIIT endorsement — disclaimer mandatory
- Tier-1 bias (media only cares about Bangalore) — tier-2 pages are the actual moat; seed there first
- Stale data during fast-moving ecosystem — annual pull cadence + vintage chip

## 13. Security & compliance

- Disclaimers: "Independent view of publicly disclosed DPIIT recognition data. Not affiliated with DPIIT/Startup India."
- Attribution: source + pull-date on every aggregate
- PII: company-level facts only; zero founder personal data
- Never do: lead-gen selling founder contacts, ranking startups, paid placements/inclusions

## 14. Testing plan

Manual: 30-record audit; pilot-count smell tests; card thumbnail check; mobile pass.
Automated: normalization lint CI; dedupe-report assertions; link checker; Lighthouse budget.

## 15. Launch & distribution playbook

- Timing: ship into a funding-news cycle or #StartupIndia trending moment
- First 100: (1) post each pilot city's ecosystem card in its subreddit/LinkedIn groups — local pride shares reliably; (2) E-cell college communities pitched as free resource; (3) journalists covering regional ecosystems get citable numbers; (4) SEO "[city] startups list" nearly uncontested
- Measurement: which city pages draw organic traction → deepen those (more prerendered slices)

## 16. Post-launch ops

- Annual data re-pull (~4 hrs); correction issues triaged monthly
- Maintenance ~1 hr/month; archive policy standard

## 17. Out of scope / v2 & open questions

**Not v1:** funding data, founder profiles, state-scheme cross-links, API, more granular taxonomies.
**v2:** funding overlays (if free source emerges), state-policy pages, comparison embeds.
**Open questions:** resolved at M1 gate.

---

*Change log:* `2026-08-23 initial BUILD.md (ox-alpha)`
