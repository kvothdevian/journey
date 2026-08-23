# BUILD.md — BudgetLens India

## 0. Agent kickoff prompt

> Copy-paste this into a fresh agent session to start (or resume) the build.

```text
You are the build agent for budgetlens-india. Read
C:\Users\Aman\Projects\journey\builds\01-budgetlens-india\BUILD.md in full before
writing anything. Aman specs and reviews; you write all code.

Rules of engagement:
- Work milestone by milestone (M1, M2, ...). Never start Mn+1 before Mn passes its
  review gate.
- At each gate, stop and produce a short review packet: what changed, files touched,
  how to verify by hand, known risks. Aman is non-coder; write for that audience.
- Every decision in section 5 (stack) is yours to make at M1 among the listed
  options; record your pick + one-line rationale in section 5 before coding.
- If any GATE fails (data source dead, cost impossible, legal flag raised), STOP,
  document it in section 17, propose alternatives. Do not improvise past a gate.
- $0 means $0. Any service introduced must appear in the free-tier ledger (section 8)
  before first use.
- Follow journey/AGENTS.md governance and design.md visual tokens for all UI work.
```

---

## 1. Identity

| Field | Value |
|---|---|
| Name | BudgetLens India |
| Slug | `budgetlens-india` |
| Catalog ref | `docs/project-ideas.html#i01` |
| Complexity tag | WEEKEND |
| Honest time | 2–4 days part-time |
| Status | NOT STARTED |
| Repo | `github.com/<aman>/budgetlens-india` (create at M1) |
| Live URL | TBD |

One-line pitch: Enter your income tax paid, see exactly which ministries your money funded — the Union Budget as a personal receipt.

## 2. Goal & success criteria

**Problem.** Union Budget coverage speaks in ₹ lakh-crore abstractions. The salaried Indian who just saw ₹78,000 deducted on Form 26AS has no tool answering "what did MY tax buy?" Existing coverage is PDFs and news graphics — impersonal and unshareable.

**Target user.** Salaried urban Indian, 24–45, files ITR online, active on r/india / Twitter during the Feb 1 budget speech; secondary: journalists needing a quick personalized graphic.

**Success criteria (measurable, binary):**
- [ ] 100 unique visitors within 7 days of budget-day launch
- [ ] ≥25 receipt cards generated/downloaded in launch week
- [ ] Receipt math verified correct on 10 random inputs by Aman
- [ ] Total spend ₹0 verified over first month
- [ ] Lighthouse mobile ≥90 on home page

## 3. Acceptance gates (GATE)

- [ ] **$0 verified** — §8 ledger complete; zero runtime third-party calls
- [ ] **No regulatory landmines** — informational visualization only; disclaimer live
- [ ] **Data source named & reachable** — OpenBudgets India CSVs fetched and validated at M1
- [ ] **Visits-viable** — budget-day playbook (§15) drafted before ship
- [ ] **Solo-buildable** — milestones fit inside 4 part-time days
- [ ] **Docs current** — README + this file updated at ship

## 4. Data source spec

### Primary source
| Field | Value |
|---|---|
| Source name | OpenBudgets India |
| Exact location | `https://openbudgetsindia.org` — Union Budget datasets (CSV downloads); cross-check against Union Budget "Budget at a Glance" PDF at `https://www.indabudget.gov.in` |
| Access method | Direct CSV download at build time; committed to repo as normalized JSON |
| Auth setup | None required |
| License | Government open data / site terms — attribute source visibly on-page |
| Update cadence | Annual (Feb 1 budget); revisions possible mid-year |
| Volume | ~80–100 ministry/function rows per FY |

### Fallback source
Manual transcription from indabudget.gov.in "Budget at a Glance" + Detailed Demands for Grants (top-20 ministries only). Tradeoff: coarser granularity, but authoritative.

### Kill-gate condition (GATE)
If OpenBudgets India is unreachable AND current-FY figures can't be assembled from indabudget.gov.in PDFs within M1, pause project — do not scrape news articles as a data source.

### Ingestion contract
- Refresh job: manual/scripted build-time run (`scripts/build-budget.mjs`); no cron needed v1
- Idempotency: output JSON regenerated wholesale each run; deterministic ordering by ministry code
- Drift detection: script fails loudly if any FY total deviates >0.5% from previous committed totals without an explicit override flag
- Validation rules: sum of ministry allocations ≈ published total disbursement (±rounding); no negative values; all 3 FYs present

## 5. Tech stack (agent decides at M1)

| Layer | Options (tradeoffs) | Decision + why |
|---|---|---|
| Framework/render | (a) Astro SSG — fits journey fluency, component model (b) plain HTML/CSS/JS — fastest weekend, less structure | *(agent fills)* |
| Charting | (a) Chart.js vendored (~200KB, rich tooltips) (b) pure SVG/CSS bars (0KB, hand-rolled hover) | *(agent fills)* |
| Share-card image | (a) canvas API client-side (b) build-time OG images via SSG image pipeline | *(agent fills)* |
| Hosting | (a) GitHub Pages (existing Actions pipeline familiarity) (b) Cloudflare Pages (faster edge, 500 builds/mo cap) | *(agent fills)* |
| Analytics | (a) none v1 (b) Cloudflare Web Analytics free (cookieless) | *(agent fills)* |

Hard constraints: all JS vendored inline/bundled — zero CDN requests; system font stacks per design.md; site must fully work with JS disabled except calculator/card features which degrade to static charts.

## 6. System design

### Architecture sketch
```
[OpenBudgets India CSV] --build script--> budget.json (FY23/FY24/FY25)
                                            |
Astro SSG build ---------------------------+--> /index.html (charts)
User browser: tax input ----client JS----> receipt split view
                              |---------> canvas receipt PNG download/share
```

### Component responsibilities
- `build-budget.mjs`: fetch CSV → normalize ministry names → compute shares → emit `src/data/budget.json`; validates totals
- `AllocationChart`: renders ministry bars/treemap-ish breakdown for selected FY
- `ReceiptCalculator`: takes tax ₹ input → proportional split per ministry → renders table
- `ReceiptCard`: canvas renderer → PNG download + Web Share API where supported

### Data model (schema-level)
```jsonc
// src/data/budget.json
{
  "fy": ["2023-24","2024-25","2025-26"],
  "source_url": "...",
  "built_on": "ISO date",
  "ministries": [
    { "code":"0001", "name":"Ministry of ...", "allocation_cr": {"2023-24": 0, "2024-25": 0, "2025-26": 0} }
  ],
  "totals": { "2023-24": 0, "2024-25": 0, "2025-26": 0 }
}
```
No database. No backend. All computation client-side.

### API surface
None. Static hosting only.

### Traffic model vs limits
| Metric | Estimate | Limit source | Headroom |
|---|---|---|---|
| Visits/mo (launch spike) | 20k–100k budget week | Pages static serving | effectively unlimited |
| Build runs | ~10/mo | 500/mo (CF) or unlimited (GH) | fine |
| Third-party runtime calls | 0 | n/a | n/a |

## 7. Frontend spec

### Route map
| Route | Purpose | Render strategy | SEO target |
|---|---|---|---|
| `/` | Explorer: FY picker, allocation chart, receipt calculator, share card | prerendered shell + client interactivity | "where does my income tax go india", "union budget explained" |

Single-page build. No other routes v1.

### Page-by-page content spec (`/`)
- Above the fold: H1 ("Where did your tax go?"), one-line explainer, tax-input field with ₹ prefix, CTA button "Show my receipt"
- Primary interaction: enter amount → animated allocation list (top 15 ministries + "others" bucket), each row = ministry name, ₹ share, % bar; toggle between FY24 (actuals), FY25, FY26 (budgeted) with clear labels
- Content requirements: every figure carries footnote linking source dataset; "last updated" chip from `built_on`; methodology note (proportional split assumption)

### UI states
- **Empty:** input focused with placeholder "e.g., 78,000"; explainer visible
- **Loading:** chart skeleton bars while JSON parses (<100ms local; imperceptible)
- **Error:** invalid input (negative/non-numeric) → inline message "Enter a positive amount", input highlighted
- **Degraded/offline:** entire site is offline-capable after first load (no network calls); no stale-data concern beyond `built_on` chip

### Design system compliance
Per `journey/design.md`: paper `#F6F1E7`, raised `#FFFDF7`, ink borders 2px, offset-print shadows, Archivo/Instrument Sans/JetBrains Mono stacks, NO blue anywhere. Ministry bars use neutral ink fills with saffron highlight only for top recipient; never rainbow-category colors.

## 8. Free-tier ledger

| Service | Plan | Hard limit | Expected usage | Headroom | Cliff risk | Notes |
|---|---|---|---|---|---|---|
| GitHub Pages | Free | 100GB/mo soft bandwidth | <5GB even viral | huge | LOW | public repo |
| GitHub Actions | Free (public repo) | fair use | ~10 builds/mo | huge | LOW | existing pipeline |
| Cloudflare Web Analytics (if chosen) | Free | unlimited cookieless | trivial | huge | LOW | optional |

Ledger rule: nothing else may be added without a row here.

## 9. Repo layout & conventions

```
budgetlens-india/
├── .github/workflows/deploy.yml      # Pages deploy on main merge
├── scripts/build-budget.mjs          # CSV -> budget.json + validations
├── src/
│   ├── data/budget.json              # generated, committed
│   ├── components/{AllocationChart,ReceiptCalculator,ReceiptCard}.astro
│   ├── layouts/Base.astro
│   └── pages/index.astro
├── raw/                              # downloaded source CSVs (provenance)
├── README.md
└── package.json
```

Conventions: conventional commits; PR per milestone; README carries pitch, screenshot, source attribution, license note, local-dev (`npm i && npm run build && npm run preview`); `.env` not needed (no secrets).

## 10. Agent build plan

### M1 — Data pipeline (GATE)
- Scope: fetch latest OpenBudgets India union CSV, normalize to budget.json with validation pass
- Files: `scripts/build-budget.mjs`, `src/data/budget.json`, `raw/*.csv`
- Done when: script exits 0; totals match source within rounding; three FYs present
- Aman verifies:
  1. Open `raw/` — confirm the downloaded file matches what openbudgetsindia.org serves today
  2. Pick 3 ministries in budget.json; compare ₹ figures against indabudget.gov.in At-a-Glance PDF — must match exactly (₹ crore)
- Rollback/abort note: if figures disagree with official PDF, stop — record discrepancy in §17, do not fudge numbers

### M2 — Allocation chart page
- Scope: `/` renders FY-toggleable ministry allocation chart from budget.json
- Files: `index.astro`, `Base.astro`, `AllocationChart.astro`
- Done when: build passes; top-10 ministries visible with labels + values; FY switch works
- Aman verifies:
  1. Top recipient ministry matches news coverage of this budget
  2. Toggle years — values change and match M1's JSON
  3. Mobile 360px: labels legible, no horizontal scroll

### M3 — Receipt calculator
- Scope: tax input → proportional ministry split table + % bars
- Files: `ReceiptCalculator.astro`
- Done when: input validation works; splits sum exactly to input (integer paise handling documented)
- Aman verifies:
  1. Enter 78,000 → sums of shown rows equal 78,000 (allow "Others" bucket to absorb rounding)
  2. Enter -5 and "abc" → friendly errors, no crash
  3. Hand-check one share: defence% × 78,000 equals displayed defence ₹

### M4 — Share card + OG
- Scope: canvas-rendered receipt card (name-free, amount + top-8 rows + site mark), PNG download + Web Share; OG meta tags
- Files: `ReceiptCard.astro`, head meta in `Base.astro`
- Done when: card exports cleanly at 1080×1350 and looks right at thumbnail size
- Aman verifies:
  1. Download PNG on Android Chrome + desktop; share to WhatsApp; thumbnail text legible
  2. Paste URL into WhatsApp chat — OG preview shows title/description/image

### M5 — Ship + launch kit
- Scope: Lighthouse pass, README, sitemap + Search Console submission, launch posts per §15, status → SHIPPED here and in catalog card
- Files: README, meta, this doc's change log
- Done when: acceptance gates §3 all ticked
- Aman verifies:
  1. Lighthouse mobile ≥90 performance & accessibility on production URL
  2. Site loads airplane-mode after first visit
  3. Network tab shows zero third-party requests

## 11. Edge cases & failure modes

- **Rounding drift:** per-ministry shares computed with integer paise then largest-remainder assigned so displayed rows always sum to input — silent ±1₹ drift is a trust killer
- **Revised figures mid-year:** budget.json `built_on` chip + FY labels say "BE (Budget Estimate)" vs "RE (Revised)" explicitly when source distinguishes
- **Ministry renamed between FYs:** normalize by ministry code, not name; display current name
- **Very small/large inputs:** ₹1 → show honest "too small to split meaningfully" state; ₹10^12 → format with Indian digit grouping (lakh/crore commas) always
- **Canvas font differences mobile/desktop:** test Devanagari-free strings only v1; use system-ui fallback stack in canvas

## 12. Known pitfalls (this class of product)

- Shipping after budget week = missing the entire annual attention window; M5 deadline is hard
- Chart junk: treemaps look smart but bars communicate faster for 15 ministries
- Forgetting attribution → credibility + licensing exposure
- Adding "tax advice" copy accidentally — keep strictly descriptive
- Perfectionism on v1 scope: states/out-of-scope creep kills the weekend tag

## 13. Security & compliance

- Disclaimers: footer line "Figures from official Union Budget documents via OpenBudgets India. Informational only — not financial or tax advice."
- Attribution: link source dataset beside every chart; credit in README
- PII policy: nothing collected; no cookies; no accounts
- Gray-area flags: LOW — pure visualization of published government data
- Never do: affiliate links; partisan commentary; projections/"what should be spent"

## 14. Testing plan

Manual:
1. Calculator math audit: 3 inputs × hand-computed defence share — exact match
2. FY toggle consistency vs budget.json spot checks
3. Mobile walkthrough 360px: input → receipt → share, zero layout breaks
4. Offline reload: full experience intact

Automated:
- Build-time: schema validation of budget.json; totals-vs-source assertion; link checker on attributions
- CI: build must fail if validations fail; Lighthouse CI threshold ≥90 mobile perf/a11y

Performance budget: JS ≤ 60KB gzipped incl. vendored chart lib; LCP < 2.0s on Fast 3G profile.

## 15. Launch & distribution playbook

- Timing window: HARD dependency — live by Jan 25, launch post timed to Feb 1 speech morning
- First 100 visitors:
  1. r/india + r/IndiaInvestments post during/after speech: "Made a thing — paste your tax, see which ministry got it" (genuine Show-off tone, not link-drop)
  2. Twitter/X thread during speech with 3 pre-made receipt screenshots for salary bands (5L/12L/25L)
  3. Reply-to-journalists: budget-desk journalists tweeting allocations get the tool link as a helpful reply
- Seed-post draft (Reddit): "The budget says ₹X lakh crore like it means nothing. Enter what YOU paid and see your own receipt. Built it over a weekend, all data from official documents."
- Measurement: Cloudflare Web Analytics referrer breakdown (if chosen); else count card downloads via client-side event-less heuristic (download clicks logged nowhere — accept qualitative DMs/mentions as signal v1)

## 16. Post-launch ops

- Monitoring: GitHub Actions scheduled weekly build (catches source-site changes); uptime via existing Gov-independent means not needed (static)
- Refresh cadence: re-run M1 pipeline each Feb after new budget; revised-estimates update if published mid-year
- Maintenance budget: ~2 hrs/year
- Decommission policy: if untouched 2 cycles, archive repo with banner redirect note

## 17. Out of scope / v2 roadmap & open questions

**Explicitly NOT in v1:** state budgets (see idea #11); document search/archive; comments/accounts; Hindi localization; per-scheme drill-down.

**v2 candidates:** Hindi UI; comparison vs user's city/state per-capita; embeddable widget for journalists; multi-year "your tax since your first job" timeline.

**Open questions:** *(running log — none yet)*

---

*Change log:*
| Date | Section | Change | By |
|---|---|---|---|
| 2026-08-23 | all | initial BUILD.md created from catalog card #01 | ox-alpha |
