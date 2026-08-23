# BUILD.md — State Budget Compare

## 0. Agent kickoff prompt

```text
You are the build agent for state-budget-compare. Read
C:\Users\Aman\Projects\journey\builds\11-state-budget-compare\BUILD.md fully
first. Aman specs and reviews; you write all code.

Rules: milestone-by-milestone with review gates; review packets for a non-coder;
stack decisions yours at M1 among listed options (record pick + rationale); STOP
and log in section 17 if any GATE fails; free-tier ledger row before any new
service; follow AGENTS.md and design.md. Comparative data only — no ranking
tables, no "worst state" framing anywhere.
```

---

## 1. Identity

| Field | Value |
|---|---|
| Name | State Budget Compare |
| Slug | `state-budget-compare` |
| Catalog ref | `docs/project-ideas.html#i11` |
| Complexity tag | WEEKEND |
| Honest time | 3–4 days part-time |
| Status | NOT STARTED |

Pitch: Pick any two states, see per-person spending on health, education and pensions over a decade. State pride meets data.

## 2. Goal & success criteria

**Problem.** "Kerala model vs Gujarat model" debates run on vibes; state budget data is published (OpenBudgets India) but comparison needs spreadsheet skill.

**Target user.** The politically-arguing internet, policy students, journalists.

**Success criteria:**
- [ ] 15 major states × 4 functions × FY2015→latest loaded and validated
- [ ] Top-20 rivalry pair pages prerendered and indexed
- [ ] One per-capita calculation hand-verified by Aman
- [ ] ₹0 spend

## 3. Acceptance gates (GATE)

- [ ] $0 verified
- [ ] No landmines: comparative-only framing, no shame-lists
- [ ] 3 pilot states cross-checked against state budget-at-a-glance PDFs
- [ ] Fits WEEKEND

## 4. Data source spec

### Primary source
| Field | Value |
|---|---|
| Source name | OpenBudgets India state budgets |
| Exact location | `openbudgetsindia.org` — state budget datasets (CSV) |
| Access method | Build-time fetch → normalized `spend.json` |
| License | Open data; cite original state budget docs alongside |
| Volume | ~600 rows (15×10×4) |

Population base: MoHFW/NCP decadal projections (documented methodology).

### Fallback source
State finance-department budget-at-a-glance PDFs hand-checked for pilot states. Tradeoff: 15× parsing burden if OBI fails.

### Kill-gate condition (GATE)
If a function-series for a state can't be sourced from either, that state-function pair ships as "data unavailable" — never zero-filled or estimated.

### Ingestion contract
- Annual build refresh post state-budget season
- Idempotency: (state, fy, function) keys
- Validation: no negatives; YoY swings >100% flagged for human review; totals sanity vs state's own topline where published

## 5. Tech stack (agent decides at M1)

| Layer | Options (tradeoffs) | Decision + why |
|---|---|---|
| Framework/render | (a) Astro SSG + client picker hybrid | |
| Charting | vendored | |
| Hosting | (a) Cloudflare Pages (b) GitHub Pages | |

Constraints: three normalization toggles (absolute ₹ cr / per-capita / % of budget) each clearly labeled; prerendered top-rivalry pairs for SEO.

## 6. System design

### Architecture sketch
```
[OBI CSVs][population projections] --build--> spend.json
/compare/[a]-vs-[b] ×20 prerendered rivalries + client picker
Charts: trend lines (10y) + single-year paired bars
Share card: canvas export of current comparison view
```

### Components
- `build-spend.mjs`: normalize + validate
- `CompareView`: A/B selectors, toggle group, dual chart modes
- `MethodologyNote`: population series + function definitions always visible
- `ShareCard`: canvas snapshot

### Data model
```jsonc
{ "states": [...], "functions": ["health","education","pensions","infrastructure"],
  "rows": [{"state":"","fy":"","function":"","amount_cr":0}],
  "population": {"<state>":{"2015":0,...}} }
```

### API surface
None.

### Traffic vs limits
Static; free unlimited.

## 7. Frontend spec

### Route map
| Route | Purpose | SEO target |
|---|---|---|
| `/` | Picker + explainer | "compare state budgets india" |
| `/compare/[pair]` ×20 | Prerendered rivalries | "kerala vs gujarat health spending" etc. |

### UI states
- **Empty:** defaults preloaded (KA vs TN)
- **Loading:** instant
- **Error:** same-state selection blocked with hint
- **Degraded:** missing-year gaps hatched visually with note, never zeros

### Design system compliance
design.md tokens; state A/B fixed to saffron/jade WITH legend labels; hatched gap patterns grayscale-legible.

## 8. Free-tier ledger

Single-row: static hosting only.

## 9. Repo layout & conventions

Standard Astro; `scripts/build-spend.mjs`; `raw/obi/`. PR/milestone; README attribution.

## 10. Agent build plan

### M1 — Pilot normalization (GATE)
- Scope: 3 states' health+edu series normalized
- Done when: cross-check vs budget-at-a-glance PDFs passes
- Aman verifies: picks one known figure from news coverage of his state's budget — matches
### M2 — Full matrix + validation pass
- Aman verifies: outlier-flag review session (agent presents flagged swings)
### M3 — Compare UI + toggles
- Aman verifies: hand-checks one per-capita computation end-to-end
### M4 — Rivalry prerenders + share cards + ship
- Aman verifies: 5 rivalry pages read fairly (both states get equal treatment)

## 11. Edge cases & failure modes

- Function-name variance across states ("Medical & Public Health" vs "Health"): mapping table committed with review notes
- Mid-year RE revisions differ by state: label BE vs RE explicitly per year where distinguishable
- Population projection vintage mismatch: single vintage used, documented
- New FY partial data: excluded until state publishes final documents

## 12. Known pitfalls

- Ranking tables = flame bait without analytical value — structurally avoided
- Per-capita vs absolute confusion drives most bad takes — default view choice matters (default absolute, prominent toggle)
- Cherry-picked years in share cards undermine credibility — cards show full windows
- Stale FY data during budget season — annual refresh cron reminder

## 13. Security & compliance

- Disclaimers: "Figures from official state budget documents via OpenBudgets India. Contextual tool — not a ranking."
- Attribution: OBI + original state docs on every chart
- Never do: rankings, editorial commentary on governance quality

## 14. Testing plan

Manual: per-milestone scripts; fairness read-through of 5 rivalries.
Automated: validation assertions; golden fixtures; Lighthouse budget.

## 15. Launch & distribution playbook

- Timing: ship before any state budget presentation week; evergreen otherwise
- First 100: (1) drop comparisons into live state-pride threads (Kerala-vs-UP etc.) as the factual anchor; (2) policy-student communities; (3) pitch 3 journalism/politics professors as teaching resource
- Measurement: which rivalries draw traffic → expand those prerendered pairs

## 16. Post-launch ops

- Annual refresh post-budget season (~2 hrs)
- Maintenance minimal; archive policy standard

## 17. Out of scope / v2 & open questions

**Not v1:** all-line-item explorer, district data, budget-vs-actuals analysis, more functions.
**v2:** actuals comparison; more states/functions; embeddable charts.
**Open questions:** *(none yet)*

---

*Change log:* `2026-08-23 initial BUILD.md (ox-alpha)`
