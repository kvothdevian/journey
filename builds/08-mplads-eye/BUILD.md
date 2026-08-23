# BUILD.md — MPLADS Eye

## 0. Agent kickoff prompt

```text
You are the build agent for mplads-eye. Read
C:\Users\Aman\Projects\journey\builds\08-mplads-eye\BUILD.md fully first.
Aman specs and reviews; you write all code.

Rules: milestone-by-milestone with review gates; review packets for a non-coder;
stack decisions yours at M1 among listed options (record pick + rationale); STOP
and log in section 17 if any GATE fails; free-tier ledger row before any new
service; follow AGENTS.md and design.md. Neutrality is law here: publish
government arithmetic only, never editorialize about MPs. Numbers + sources,
nothing else.
```

---

## 1. Identity

| Field | Value |
|---|---|
| Name | MPLADS Eye |
| Slug | `mplads-eye` |
| Catalog ref | `docs/project-ideas.html#i08` |
| Complexity tag | TWO-WEEK |
| Honest time | 2–3 wks |
| Status | NOT STARTED |

Pitch: Search your MP, get their MPLADS report card — funds allotted vs spent, works completed, sector split — straight from government's own exports.

## 2. Goal & success criteria

**Problem.** Every MP directs ₹5 cr/year of development funds; mplads.gov.in publishes everything but in state-wise report mazes voters can't traverse.

**Target user.** Voters pre-election, district journalists, political Twitter; secondary: MPs' own social teams (self-serving shares welcome).

**Success criteria:**
- [ ] All 543 LS MPs have scorecard pages with figures matching portal totals ±0
- [ ] ≥500 visits during first election-window push
- [ ] Aman's own MP numbers match manual portal lookup exactly
- [ ] ₹0 spend

## 3. Acceptance gates (GATE)

- [ ] $0 verified
- [ ] Neutral tone audit passed (no shaming language anywhere)
- [ ] Totals reconciliation against national dashboard passed
- [ ] Fits TWO-WEEK

## 4. Data source spec

### Primary sources
| Data | Source | Location |
|---|---|---|
| Works + funds reports | MPLADS portal downloads | `mplads.gov.in` — state-wise report exports (XLSX/PDF) |
| Structured subset | data.gov.in MPLADS datasets | `data.gov.in` search "MPLADS" |

### Fallback source
data.gov.in API-able subsets when portal exports lag. Tradeoff: narrower fields.

### Kill-gate condition (GATE)
If portal restructures exports such that parsing fails and data.gov.in mirror is stale >2 quarters, freeze site at last good data with prominent "data as of [date]" banner — never estimate.

### Ingestion contract
- Monthly Actions job: download exports → parse → diff vs committed dataset → commit-on-change
- Idempotency: (mp_id, fy, work_ref) natural keys
- Validation: per-state sums reconcile to portal's national dashboard exactly before accept
- Provenance: raw exports committed under `raw/`

## 5. Tech stack (agent decides at M1)

| Layer | Options (tradeoffs) | Decision + why |
|---|---|---|
| Framework/render | (a) Astro SSG — 543 static scorecards (b) SPA search over JSON | likely hybrid |
| Data store | (a) build-time JSON (b) Supabase (defer to v2 work-level search) | |
| Charting | vendored | |
| Hosting | (a) GitHub Pages | |

Constraints: share-card generation client-side canvas; constituency-name rendering tested for Indic characters.

## 6. System design

### Architecture sketch
```
[mplads exports] --monthly Actions--> parse --> validate/reconcile
  --> commit mps.json + works aggregates --> rebuild SSG
/mp/[slug] ×543: utilization %, released vs used, works by sector/status
/state/[slug]: leaderboards; / : national view + MP search
```

### Components
- `mplads-parser.mjs`: multi-format export reader
- `Scorecard`: utilization donut, fund timeline, sector bars, status counts (sanctioned/completed)
- `Leaderboards`: state tables sorted by utilization — labeled neutrally
- `MpSearch`: fuzzy name/constituency lookup client-side

### Data model
```jsonc
{ "mps": [{"id":"","name":"","constituency":"","state":"","party":""}],
  "funds": {"<mp_id>": {"fy": {"released_cr":0,"utilized_cr":0}}},
  "works": {"<mp_id>": {"fy": {"sectors":{"roads":{"n":0,"cost_cr":0}},"status":{"completed":0,"sanctioned":0}}}} }
```

### API surface
None v1.

### Traffic vs limits
Static; election-spike proof at $0.

## 7. Frontend spec

### Route map
| Route | Purpose | SEO target |
|---|---|---|
| `/` | Search + national summary | "mplads", "my mp funds" |
| `/mp/[slug]` ×543 | Scorecards | "[mp name] mplads", "[constituency] mp fund" |
| `/state/[slug]` ×35 | State leaderboards | "[state] mplads utilization" |

### UI states
- **Empty:** MP with zero works shows honest zeros, not blank
- **Loading:** instant static
- **Error:** search no-match suggests spelling variants
- **Degraded:** frozen-data banner per §4 kill-gate wording

### Design system compliance
design.md tokens; utilization gauge uses jade→coral scale WITH numeric % label always (shape+label rule); party shown as text chip, never party colors (neutrality).

## 8. Free-tier ledger

| Service | Plan | Hard limit | Expected usage | Headroom | Cliff risk | Notes |
|---|---|---|---|---|---|---|
| GitHub Pages + Actions | Free | soft bandwidth; fair-use minutes | spike-proof; monthly job | huge | LOW | |

## 9. Repo layout & conventions

Standard Astro; `raw/mplads/` provenance; `scripts/mplads-parser.mjs`; `src/data/*.json`. PR/milestone; README neutrality statement + attribution.

## 10. Agent build plan

### M1 — Single-state pipeline (GATE)
- Scope: parse one state end-to-end
- Done when: 5 MPs cross-checked manually against portal UI match exactly
- Aman verifies: picks his state; agent demos side-by-side lookup
### M2 — National backfill
- Scope: all states, current LS term
- Done when: national totals reconcile to dashboard ±0
- Aman verifies: national dashboard number vs computed sum screenshot
### M3 — Scorecard template
- Aman verifies: reviews 10 random MPs incl. his own; tone audit (no adjectives beyond factual)
### M4 — Leaderboards + share cards
- Aman verifies: card renders Indic constituency names correctly; neutral title language
### M5 — Refresh cron + ship pre-election window

## 11. Edge cases & failure modes

- Vacant seats / mid-term changes: seat status surfaced, not silently dropped
- Multi-term MPs (term selector): default current term, prior terms accessible
- Export format differs by state office: parser handles known variants; unknown variant fails loudly
- Utilization >100% anomalies (carry-over): display as-is with footnote, never clamp
- Duplicate work refs across exports: dedupe by reference key

## 12. Known pitfalls

- Any editorial adjective invites both legal heat and bias accusations — template enforces nouns+numbers
- Election-code-of-conduct periods restrict campaign-adjacent comms — schedule pushes accordingly
- Party-color instinct breaks neutrality — fixed palette regardless of party
- Stale data during peak interest — monthly cron + visible as-of dates

## 13. Security & compliance

- Disclaimers: "Computed from Government of India MPLADS public disclosures. Not affiliated with any government body or party."
- Attribution: mplads.gov.in on every page
- PII: none (public officials' public roles)
- Never do: ratings/scores ("worst MP"), campaign tie-ins, paid placements

## 14. Testing plan

Manual: reconciliation screenshots; tone audit checklist (adjective scan); Indic rendering checks.
Automated: totals assertions; parser golden fixtures; link checker.

## 15. Launch & distribution playbook

- Timing: peak value 6–3 months before elections; also budget-session news cycles
- First 100: (1) tag politically-active accounts with THEIR MPs' cards; (2) district subreddits; (3) pitch data journalists covering MPLADS misuse stories
- Measurement: which constituencies get shared (organic demand map)

## 16. Post-launch ops

- Monthly cron zero-touch; annual review
- Maintenance ~30 min/month; freeze policy documented

## 17. Out of scope / v2 & open questions

**Not v1:** MLA funds, work-photo galleries, ratings, Assembly coverage.
**v2:** work-level search (Supabase), photo links, MLAs per state schemes.
**Open questions:** *(none yet)*

---

*Change log:* `2026-08-23 initial BUILD.md (ox-alpha)`
