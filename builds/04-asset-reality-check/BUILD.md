# BUILD.md — Asset Reality Check

## 0. Agent kickoff prompt

```text
You are the build agent for asset-reality-check. Read
C:\Users\Aman\Projects\journey\builds\04-asset-reality-check\BUILD.md fully first.
Aman specs and reviews; you write all code.

Rules: milestone-by-milestone with review gates; review packets written for a
non-coder; stack decisions yours at M1 among listed options (record pick +
rationale in section 5); STOP and log in section 17 if any GATE fails; new services
need a free-tier ledger row before use; follow AGENTS.md and design.md. This is a
financial-data education tool: the disclaimer and no-advice rules in section 13 are
non-negotiable.
```

---

## 1. Identity

| Field | Value |
|---|---|
| Name | Asset Reality Check |
| Slug | `asset-reality-check` |
| Catalog ref | `docs/project-ideas.html#i04` |
| Complexity tag | WEEKEND |
| Honest time | 3–4 days part-time |
| Status | NOT STARTED |

Pitch: ₹1 lakh into FD vs gold vs silver vs Nifty in 2005 — what each is worth today, in today's money. No advice, just receipts.

## 2. Goal & success criteria

**Problem.** Family debates ("gold never disappoints" vs "FD is a scam") run on cherry-picked nominal numbers. Nobody shows real, inflation-adjusted long-run India asset outcomes side by side.

**Target user.** r/IndiaInvestments regulars, finance Twitter, bloggers needing a citable calculator.

**Success criteria:**
- [ ] 100 visitors within 30 days; ≥10 outbound embeds/links from forums or blogs
- [ ] One end-to-end calculation hand-verified by Aman against public price histories
- [ ] ₹0 spend

## 3. Acceptance gates (GATE)

- [ ] $0 verified; zero runtime third-party calls
- [ ] Disclaimer + no-advice framing reviewed and live
- [ ] All four asset series anchored to verifiable public data points
- [ ] Playbook seeded (pre-made comparison images)
- [ ] Fits WEEKEND

## 4. Data source spec

### Primary sources (per asset)
| Asset | Source | Location |
|---|---|---|
| Gold, silver (USD) | World Bank Commodity Markets "Pink Sheet" XLSX | `worldbank.org/en/research/commodity-markets` monthly file |
| USD→INR | World Bank FX series (`PA.NUS.FCRF`) via API | `api.worldbank.org/v2/country/IND/indicator/PA.NUS.FCRF` |
| Nifty 50 TRI | niftyindices.com historical reports CSV (official free download) | `niftyindices.com/Report/Display%20Daily%20reports` — fallback stooq `^NSEI` CSV clearly labeled unofficial |
| Bank FD rates | RBI DBR series: average 1-year deposit rate of scheduled commercial banks | `rbi.org.in` DBR publications |
| CPI deflator | WB CPI API (same as idea #02 pipeline) | reuse |

### Fallback sources
Gold/silver: RBI bulletin annual tables. Nifty: S&P BSE SENSEX as labeled substitute if TRI unavailable pre-1999.

### Kill-gate condition (GATE)
If any series cannot be anchored (≥3 verifiable historical points cross-checked against independent quotes), drop that asset from v1 rather than approximate.

### Ingestion contract
- Build-time script merges all series to monthly grid → `assets.json`
- Idempotency: date-keyed rows, deterministic merge order
- Validation: anchor fixtures (e.g., gold Dec-2011 ≈ $1,650/oz ±2%) asserted in CI; missing months forward-fill only within 1 month, else gap
- FD model: simple annual compounding at published avg rate, stated openly on-page

## 5. Tech stack (agent decides at M1)

| Layer | Options (tradeoffs) | Decision + why |
|---|---|---|
| Framework/render | (a) Astro SSG (b) static HTML+JS | |
| Charting | (a) Chart.js vendored (b) inline SVG multi-line | |
| Hosting | (a) GitHub Pages (b) Cloudflare Pages | |
| Share-card render | (a) client canvas (b) build-time OG images per preset comparison | |

Constraints: all computation client-side; Indian grouping; real-vs-nominal toggle must be visually obvious (not a buried checkbox).

## 6. System design

### Architecture sketch
```
[Pink Sheet][FX][niftyindices][RBI DBR][CPI] --build--> assets.json
   {date, fd_idx, gold_inr_idx, silver_inr_idx, nifty_idx, cpi}
Client: amount + start/end pickers -> multiply indexes -> outcome table
   + line chart + CAGR column -> share card PNG
```

### Components
- `build-assets.mjs`: per-source parsers → normalized monthly indexes in INR + real terms
- `WindowPicker`: validated date range + amount input
- `OutcomeTable`: nominal end value, real end value, CAGR per asset
- `RealityChart`: indexed lines (start=100), log-scale toggle
- `ShareCard`: canvas export of table snapshot

### Data model
```jsonc
{ "meta": {"sources":{...},"updated":"ISO"},
  "rows": [ {"ym":"2005-01","fd":100.0,"gold":100.0,"silver":100.0,"nifty":100.0,"cpi":100.0} ] }
```

### API surface
None.

### Traffic vs limits
Static only; unlimited free serving.

## 7. Frontend spec

### Route map
| Route | Purpose | SEO target |
|---|---|---|
| `/` | Calculator + presets | "gold returns last 20 years india", "fd vs equity historical india" |

Single route; preset chips (2004-born, 2011-gold-peak, 2020-covid) deep-link with query params.

### Page-by-page content spec
- Hero: amount + start year + end year controls; big "Reality check" button
- Outcome table: per-asset nominal value, real value, CAGR — sorted by real value, with explicit "this ordering is history, not advice" caption
- Chart: all four indexed lines; hover crosshair; asset legend toggles
- Methodology accordion: every assumption written out (FD compounding model, TRI proxy note, FX conversion point)

### UI states
- **Empty:** sensible defaults loaded (₹1,00,000 · Jan-2005 → latest)
- **Loading:** instant local
- **Error:** inverted ranges auto-swapped with notice; dates before earliest common month clamped with notice
- **Degraded:** offline-capable post-load

### Design system compliance
design.md tokens; each asset gets fixed shape+color pairing from route palette (no blue); mono plates for CAGR figures.

## 8. Free-tier ledger

| Service | Plan | Hard limit | Expected usage | Headroom | Cliff risk | Notes |
|---|---|---|---|---|---|---|
| GitHub Pages | Free | 100GB/mo soft | <2GB | huge | LOW | |
| WB APIs/XLSX | Free | build-time only | 1 fetch/build | huge | LOW | CC BY attribution |

## 9. Repo layout & conventions

Standard Astro layout as #01–03; add `raw/{pink-sheet,nifty,rbi}/` provenance folder and `scripts/parsers/*.mjs` per source. Conventional commits, PR/milestone, README with attributions + methodology summary.

## 10. Agent build plan

### M1 — Series normalization (GATE)
- Scope: parse each source → monthly INR index; anchor fixtures pass
- Done when: ≥3 anchors per asset verified (gold/silver vs Pink Sheet itself + one external quote; Nifty vs official closing values; FD vs RBI table)
- Aman verifies:
  1. Agent presents anchor table: our value vs public quote for 12 random (asset, date) pairs
  2. Any mismatch >2% explained in writing before proceeding
- Abort: unanchorable asset gets dropped from v1 (documented)

### M2 — Merge + deflate to assets.json
- Scope: unified monthly grid + CPI-deflated columns
- Aman verifies: known narrative appears correctly (gold beat FD 2000–2011; Nifty beats all since 2004 ex-crash windows)
### M3 — Calculator + outcome table
- Aman verifies: one full hand calculation (₹1L gold Jan-2005→Dec-2024) matches site within rounding
### M4 — Chart + presets + share card
- Aman verifies: preset links produce correct pre-filled results; card legible as tweet thumbnail
### M5 — Ship + disclaimer review + outreach images
- Aman verifies: disclaimer unmissable on every view; 10 preset images exported for seeding

## 11. Edge cases & failure modes

- Silver's 1980 Hunt-brothers spike makes long-window charts unreadable — offer log scale + start-date guardrail hint
- FD rate series is annual → monthly steps are flat between revisions; document stair-step appearance
- Nifty TRI begins later than price index — state which proxy used where
- Currency conversion timing (annual avg vs month-end) changes gold-INR materially — pin one convention, label it
- Users picking future/inverted ranges — handled at input layer

## 12. Known pitfalls

- Cherry-picked window accusations: presets must span both flattering and humiliating windows for every asset
- Real-vs-nominal confusion: always show both, default REAL, label loudly
- Advice creep: ordering table implies recommendation — caption defends it
- Data-source link rot: keep raw files committed

## 13. Security & compliance

- Disclaimer exact wording: "Historical educational data. Past performance ≠ future results. Not investment advice."
- Attribution: WB (CC BY), NSE indices via niftyindices.com terms, RBI DBR credit
- Never do: rankings framed as recommendations; affiliate broker links; return projections

## 14. Testing plan

Manual: full hand-check of one window per asset class; mobile walkthrough; share-card thumbnail test.
Automated: anchor fixture tests; schema validation; Lighthouse budget (JS ≤ 70KB gz).

## 15. Launch & distribution playbook

- Timing: evergreen; avoid major market-panic weeks (tone-deaf risk)
- First 100: (1) post 3 spicy-but-fair comparisons as images on r/IndiaInvestments + Twitter ("₹1L in silver since 2011: down 40% real"); (2) reply to recurring "FD vs gold" debate threads; (3) pitch finance bloggers/newsletter writers as embeddable tool
- Measurement: referrer split forum vs twitter; preset usage mix

## 16. Post-launch ops

- Monthly build refresh when new Pink Sheet lands (Actions scheduled, commit-on-diff)
- Maintenance ~30 min/month; archive policy after 2 dormant quarters

## 17. Out of scope / v2 & open questions

**Not v1:** real estate (no clean free series), crypto (optics), tax/reinvestment modeling, SIP-mode cashflows.
**v2:** SIP/lumpsum mode; additional assets (PPF series); embeddable widget.
**Open questions:** *(none yet)*

---

*Change log:* `2026-08-23 initial BUILD.md (ox-alpha)`
