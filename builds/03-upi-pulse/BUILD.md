# BUILD.md — UPI Pulse

## 0. Agent kickoff prompt

```text
You are the build agent for upi-pulse. Read
C:\Users\Aman\Projects\journey\builds\03-upi-pulse\BUILD.md fully before writing
anything. Aman specs and reviews; you write all code.

Rules: milestone-by-milestone, never skip a review gate; review packets written for
a non-coder; stack decisions yours at M1 among listed options (record pick +
rationale in section 5); STOP and log in section 17 if any GATE fails; every new
service needs a free-tier ledger row before use; follow AGENTS.md and design.md.
```

---

## 1. Identity

| Field | Value |
|---|---|
| Name | UPI Pulse |
| Slug | `upi-pulse` |
| Catalog ref | `docs/project-ideas.html#i03` |
| Complexity tag | WEEKEND (+monthly zero-touch upkeep) |
| Honest time | 2–4 days |
| Status | NOT STARTED |

Pitch: Every NPCI UPI statistic charted the day it drops — volumes, bank market share, app duopoly shifts. The link fintech Twitter shares.

## 2. Goal & success criteria

**Problem.** On ~the 5th of each month NPCI publishes stats; fintech Twitter remakes Excel charts by hand. No canonical always-current explorer exists.

**Target user.** Fintech analysts, product managers, journalists; secondary: founders citing adoption in decks.

**Success criteria:**
- [ ] Site auto-updates within 24h of NPCI publication for 3 consecutive months without human touch
- [ ] ≥500 visitors across first two release cycles
- [ ] Numbers verified exact vs NPCI originals on 3 random months
- [ ] ₹0 spend

## 3. Acceptance gates (GATE)

- [ ] $0 verified (§8)
- [ ] No landmines: republished govt statistics with attribution only; no commentary presented as analysis
- [ ] Source reachable + scraper resilient (failure alerts, never silent corruption)
- [ ] Release-day playbook drafted
- [ ] Fits WEEKEND + upkeep budget

## 4. Data source spec

### Primary source
| Field | Value |
|---|---|
| Source name | NPCI published statistics |
| Exact location | `https://www.npci.org.cn/what-we-do/upi/daily-statistics` and monthly product-statistics pages |
| Access method | GitHub Action fetches pages daily 14:00 IST; parser extracts latest complete month's table(s) |
| Auth setup | None; polite UA string identifying the project |
| License | Public government-published statistics; attribute NPCI + link originals |
| Volume | ~30 rows/month cumulative (volume, value, bank-wise shares, app shares) |

### Fallback source
Manual monthly PR: Aman pastes figures from NPCI release into a YAML file; pipeline ingests identically. Tradeoff: manual, but identical downstream shape.

### Kill-gate condition (GATE)
If NPCI restructures pages such that parsing fails for 7 consecutive days AND manual fallback isn't maintained, site shows "last updated [date]" banner and project pauses scraping (never fabricate).

### Ingestion contract
- Cron: daily; parse → compare against `upi.json` → commit diff if new month detected
- Idempotency: month-keyed records; re-parse of same month must produce byte-identical values or fail loudly
- Drift detection: parser asserts expected column labels; unexpected layout → alert email (via Actions failure notification), no partial write
- Validation: volume/value within ±2% of prior month unless flagged; bank shares sum ≈100% ±rounding

## 5. Tech stack (agent decides at M1)

| Layer | Options (tradeoffs) | Decision + why |
|---|---|---|
| Framework/render | (a) Astro SSG (b) static HTML+JS | |
| Charting | (a) Chart.js vendored (b) ECharts vendored (heavier/prettier) | |
| Scraper runtime | (a) GitHub Actions cron (free public repo) (b) CF Worker cron (100k req/day) | |
| Hosting | (a) GitHub Pages (cron already there) (b) Cloudflare Pages | |

Constraints: ≤1 fetch/day to NPCI; UA includes contact URL; charts readable without color alone (shape/dash variety).

## 6. System design

### Architecture sketch
```
GitHub Actions (daily) --> fetch npci.org.in --> parse --> validate
   --> new month? --> commit upi.json --> rebuild SSG --> deploy
Site: /index.html reads upi.json client-side; charts render locally
```

### Components
- `npci-scraper.mjs`: fetch → parse → validate → diff → commit (git identity: bot)
- `HeadlineStrip`: current-month KPI tiles (volume, value, avg ticket size)
- `TrendCharts`: volume/value lines since 2016; YoY overlay toggle
- `ShareTables`: bank-wise remitter/beneficiary market-share trend; third-party app table

### Data model
```jsonc
// upi.json
{ "months": [ { "month":"2026-07", "volume_mn":0, "value_cr":0,
  "avg_ticket":0, "banks":[{"name":"","remitter_pct":0,"beneficiary_pct":0}],
  "apps":[{"name":"","pct":0}] } ] }
```

### API surface
None.

### Traffic model vs limits
Static; even 200k release-day visits cost $0 on Pages. Actions: ~30 runs/mo, minutes trivial.

## 7. Frontend spec

### Route map
| Route | Purpose | Render strategy | SEO target |
|---|---|---|---|
| `/` | Explorer (headline, trends, shares) | prerendered + client charts | "UPI transactions this month", "UPI market share" |

v1 single route. Anchor links (#trends, #banks, #apps) act as sub-navigation.

### Page-by-page content spec
- Headline strip: latest month KPIs + "released [date]" chip
- Trends: dual-axis volume/value line, log toggle optional; YoY comparison mode
- Banks: top-10 remitter share multi-line chart + sortable table; beneficiary twin
- Apps: PhonePe/GPay/others share table with month-over-month delta arrows
- Footer: NPCI attribution + link to official release PDF/page per month (hoverable per data point)

### UI states
- **Empty:** n/a (data committed before ship); if ingestion lags >45 days show stale banner
- **Loading:** chart skeletons
- **Error:** parse failure never reaches users (pipeline-side); site serves last good data
- **Degraded:** "Last updated [date]" banner when stale >40 days

### Design system compliance
design.md tokens; olive/jade accents permitted for trend lines with distinct dash patterns; mono uppercase plates for KPI tiles; no blue duopoly colors — assign neutral ink/saffron/jade palette consistently (PhonePe purple allowed? NO — stick to design palette, label shapes instead).

## 8. Free-tier ledger

| Service | Plan | Hard limit | Expected usage | Headroom | Cliff risk | Notes |
|---|---|---|---|---|---|---|
| GitHub Actions | Free public repo | fair-use minutes | ~35 min/mo | huge | LOW | |
| GitHub Pages | Free | 100GB/mo soft | <2GB | huge | LOW | |

## 9. Repo layout & conventions

```
upi-pulse/
├── .github/workflows/scrape.yml     # daily cron + failure notify
├── scripts/npci-scraper.mjs
├── src/data/upi.json                # committed dataset (auditable diffs)
├── src/components/{HeadlineStrip,TrendCharts,ShareTables}.astro
├── src/pages/index.astro
└── README.md
```

Conventional commits; scraper commits signed as bot with message `data: add YYYY-MM`.

## 10. Agent build plan

### M1 — Scraper + backfill (GATE)
- Scope: parser extracts latest month; backfill 2016→present from archived releases
- Files: `scripts/npci-scraper.mjs`, `src/data/upi.json`
- Done when: latest month matches NPCI's own published figures exactly; ≥100 months present
- Aman verifies:
  1. Three random months in upi.json vs NPCI site/PDF — numbers identical
  2. Bank list coverage sane (≥300 banks by end)
- Abort: if historical archives incomplete, ship partial with honest coverage note — never interpolate months

### M2 — Explorer page
- Scope: headline strip + trend charts
- Aman verifies: YoY mode toggles correctly; one month's avg-ticket = value/volume hand-checked
### M3 — Share tables
- Scope: bank + app share visuals and sortable tables
- Aman verifies: top-2 banks' shares match widely-reported figures; delta arrows correct direction
### M4 — Resilience drill
- Scope: forced parser failure proves alert fires and site stays on last-good data
- Aman verifies: receives Actions failure email; site unchanged during outage
### M5 — Ship + release-day playbook
- Scope: deploy, sitemap, draft release-day thread template stored in `docs/launch.md`
- Aman verifies: live URL; playbook reviewed

## 11. Edge cases & failure modes

- Mid-month revisions by NPCI: month records are overwrite-on-parse; keep git history as revision log
- Dual fiscal-year labeling (FY vs calendar): display FY alongside month consistently
- Bank mergers/name changes: alias table maps old→new; never drop history silently
- App-share data availability varies by month: nullable fields, chart skips gaps
- Timezone: publish dates in IST; cron at 14:00 IST catches same-day releases

## 12. Known pitfalls

- Rainbow bank charts unreadable at 350 banks — chart only top-10 + "others"
- Presenting shares as "market capture" commentary drifts editorially — label as raw percentages
- Silent scraper death: alerting (M4) is not optional
- Rebuilding on every run wastes builds — commit only on diff

## 13. Security & compliance

- Attribution: "Source: NPCI published statistics" + per-point links
- PII: none; no cookies (skip analytics or use cookieless CF)
- Never do: predictions, "which UPI app should you use" framing, paid placements from PSPs

## 14. Testing plan

Manual: 3-month spot audit vs originals; mobile chart legibility; offline reload.
Automated: parser golden-file tests (fixed HTML fixtures); validation assertions in pipeline; link checker.

## 15. Launch & distribution playbook

- Timing: soft-launch immediately; hard push next release day (~5th)
- First 100: (1) reply to fintech Twitter's first charts thread with live link; (2) r/IndiaInvestments monthly discussion post; (3) LinkedIn fintech circle share; journalists searching "UPI statistics" find via SEO over time
- Playbook: pre-drafted release-day tweet skeleton in `docs/launch.md`
- Measurement: referrer breakdown; recurring-release traffic growth cycle-over-cycle

## 16. Post-launch ops

- Monthly: glance at release-day auto-update (should be zero-touch); annual parser review
- Maintenance: ~15 min/month; decommission policy: banner + archive if abandoned 6 months

## 17. Out of scope / v2 & open questions

**Not v1:** other rails (RuPay, FASTag), daily granular data, forecasting, embeds.
**v2:** embeddable chart links for journalists; alert subscriptions on threshold events.
**Open questions:** *(none yet)*

---

*Change log:* `2026-08-23 initial BUILD.md (ox-alpha)`
