# BUILD.md — Agent Cost Compass

## 0. Agent kickoff prompt

```text
You are the build agent for agent-cost-compass. Read
C:\Users\Aman\Projects\journey\builds\24-agent-cost-compass\BUILD.md fully first.
Aman specs and reviews; you write all code.

Rules: milestone-by-milestone with review gates; review packets for a non-coder;
stack decisions yours at M1 among listed options (record pick + rationale); STOP
and log in section 17 if any GATE fails; free-tier ledger row before any new
service; follow AGENTS.md and design.md. Accuracy is the whole product: every
price row carries last-updated date and source link; the weekly diff job opens PRs
that Aman approves — nothing auto-publishes unreviewed.
```

---

## 1. Identity

| Field | Value |
|---|---|
| Name | Agent Cost Compass |
| Slug | `agent-cost-compass` |
| Catalog ref | `docs/project-ideas.html#i24` |
| Complexity tag | WEEKEND |
| Honest time | 2–4 days part-time |
| Status | NOT STARTED |

Pitch: Paste your agent's token pattern, see what it costs per run across ~20 LLM providers — plus a public changelog catching every quiet price change. Built for people exactly like Aman.

## 2. Goal & success criteria

**Problem.** Agent builders juggle per-million-token pricing across providers that changes monthly; no workload-shaped calculator exists ("what would this loop cost on Flash vs Haiku?").

**Target user.** Agentic-workload builders (r/AI_Agents, r/LocalLLaMA, HN), indie SaaS devs budgeting inference costs.

**Success criteria:**
- [ ] ~20 models live, each rate verified against official page same-day
- [ ] Weekly diff workflow proven via planted fake change → PR opened
- [ ] ≥300 visits launch fortnight from builder communities
- [ ] ₹0 spend

## 3. Acceptance gates (GATE)

- [ ] $0 verified
- [ ] No landmines: published list prices only, attributed; capability tags sourced from providers' own claims
- [ ] Calculator math hand-verified by Aman on 3 cases
- [ ] Fits WEEKEND

## 4. Data source spec

### Primary source
| Field | Value |
|---|---|
| Source name | Provider pricing pages |
| Exact location | Per-model URLs recorded in `data/prices.json` (openai.com/pricing, anthropic.com/pricing, ai.google.dev/pricing, together.ai, groq, mistral, deepseek, openrouter…) |
| Access method | Weekly Actions job: fetch pages → normalize → hash → changed? open PR with rendered diff → Aman approves → prices.json commit |
| Auth setup | None; polite UA + spacing |
| License | Factual price points with links; not wholesale copying |
| Volume | ~20 rows |

### Fallback source
Manual monthly curation session (Aman pastes current rates into YAML). Tradeoff: slower cycle, guaranteed accuracy.

### Kill-gate condition (GATE)
If automated fetching proves too flaky (>50% of sources failing weekly), downgrade permanently to manual-monthly mode rather than publish stale "automated" data.

### Ingestion contract
- Cron weekly (Monday); PR-based human gate before publish
- Idempotency: model-id keyed rows; hash-diff detection
- Validation: rates >0; context windows plausible; provider enum; effective-date noted when visible
- Changelog: git history IS the public changelog source of truth

## 5. Tech stack (agent decides at M1)

| Layer | Options (tradeoffs) | Decision + why |
|---|---|---|
| Framework/render | (a) Astro SSG (b) static HTML+JS | |
| Calculator | client-side TS over prices.json | fixed |
| Diff pipeline | GitHub Actions + PR flow | fixed by design |
| Hosting | (a) GitHub Pages (cron already there) | |
| RSS | build-generated feed for changelog | |

Constraints: zero runtime APIs; calculator instant offline; table sortable/filterable client-side.

## 6. System design

### Architecture sketch
```
Actions Mon: fetch ~12 pricing pages -> normalize -> hash vs stored
  -> changed? -> render diff -> open PR "pricing: <provider> update"
Aman merges -> prices.json updated -> rebuild -> changelog page + RSS
Client calculator: {tokens_in, tokens_out, runs_per_day} x rates
  -> cost/run + cost/month per model -> sortable table + bar viz
```

### Components
- `diff.mjs`: fetch/normalize/hash/PR orchestration
- `PriceTable`: filters (capability tier, context bucket, provider), sort by blended cost at user's ratio
- `Calculator`: inputs → per-run/per-month columns; blended-rate assumption shown inline
- `Changelog`: git-derived diffs with dates

### Data model
```jsonc
{ "models": [{"id":"","provider":"","model_name":"","ctx":128000,
  "tin_per_m":0.15,"tout_per_m":0.60,"tags":["flagship","cheap","vision"],
  "source_url":"","updated":"2026-08-23"}] }
```

### API surface
None runtime.

### Traffic vs limits
Static; builder-community spikes trivially free.

## 7. Frontend spec

### Route map
| Route | Purpose | SEO target |
|---|---|---|
| `/` | Calculator + full table | "llm api price comparison", "claude vs gpt cost" |
| `/changelog` + `/feed.xml` | Change history | "llm price change" discourse moments |

### UI states
- **Empty:** defaults prefilled (100k in / 10k out / 100 runs/day — typical agent shape)
- **Loading:** instant
- **Error:** invalid numeric input inline-blocked
- **Degraded:** stale-row tinting when updated >45 days old ("verify pending" chip)

### Design system compliance
design.md tokens; cheapest-column highlight saffron WITH rank glyph (①②③) not color alone; diff rendering mono +/- glyphs.

## 8. Free-tier ledger

Single-row: static hosting + Actions fair use (~12 fetches/week).

## 9. Repo layout & conventions

```
agent-cost-compass/
├── .github/workflows/diff.yml
├── scripts/{normalize,diff}.mjs
├── data/prices.json            # committed source of truth
├── src/pages/{index,changelog}.astro
└── README.md
```

PR/milestone; pricing PRs use template checklist (sources checked, dates noted).

## 10. Agent build plan

### M1 — Seed 10 models (GATE)
- Scope: extract + verify 10 flagship/cheap-tier models
- Done when: all 10 match official pages today
- Aman verifies: audits ALL 10 himself (sets extraction quality bar)
### M2 — Calculator core
- Aman verifies: hand-computes 3 cases (incl. asymmetric in/out pricing) matching site exactly
### M3 — Remaining models + filters
- Aman verifies: 100% audit again (small dataset — full coverage feasible)
### M4 — Weekly diff workflow
- Scope: planted-change drill → PR appears with clean diff
- Aman verifies: reviews + merges the planted PR end-to-end
### M5 — Changelog page + RSS + ship to builder communities

## 11. Edge cases & failure modes

- Providers with token-pack/commitment pricing obscuring list rates: record list tier only, footnote exclusions
- Currency non-USD providers: convert at pinned monthly FX, note convention
- Cache-busting A/B tests on vendor pages: persistence check across 2 fetches before flagging change (same as idea #15)
- Model renames/deprecations: status field, old rows retained in changelog history
- Free-tier-only providers (Gemini free tier): included with $0 flagged + quota footnote

## 12. Known pitfalls

- Stale prices = instant credibility loss in the most price-aware community online — staleness UX + review gates sacred
- Auto-publishing without human gate risks shipping scraper noise as fact
- Benchmark/scope creep (quality comparisons) — ArtificialAnalysis owns that lane; stay cost-only
- Affiliate referral temptation — refuse; trust is the moat

## 13. Security & compliance

- Disclaimers/attribution: "Published list prices from provider pages, retrieved [date]. Always confirm with the provider."
- PII: none
- Never do: affiliate links, sponsored rankings, invented benchmark scores

## 14. Testing plan

Manual: per-milestone audits; RSS reader validation; mobile calculator pass.
Automated: schema/rate-bound CI; golden normalize fixtures; link checker; Lighthouse budget.

## 15. Launch & distribution playbook

- Timing: evergreen; price-change events are recurring content moments
- First 100: (1) Show HN; (2) r/AI_Agents + r/LocalLLaMA posts with a spicy real comparison; (3) reply-to-threads where token costs are argued; (4) AI newsletters pitched the changelog RSS
- Measurement: which models filtered most (demand signal); changelog-day traffic bumps

## 16. Post-launch ops

- Weekly: merge/reject diff PRs (~10 min); monthly: deprecation sweep
- Maintenance ~30 min/month; manual-mode fallback documented

## 17. Out of scope / v2 & open questions

**Not v1:** quality/benchmarks, self-host GPU math, image/audio model pricing, API access to data.
**v2:** image/audio pricing tabs; historical price charts per model; embeddable widget.
**Open questions:** *(none yet)*

---

*Change log:* `2026-08-23 initial BUILD.md (ox-alpha)`
