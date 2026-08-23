# BUILD.md — [PROJECT NAME]

> **How to use this template:** every `[...]` is a placeholder an author must fill.
> Sections marked **(GATE)** are binary pass/fail — the build does not proceed past
> a failed gate. Keep this file the single source of truth: update status fields in
> place as milestones complete, never fork a second plan doc.

---

## 0. Agent kickoff prompt

> Copy-paste this into a fresh agent session to start (or resume) the build.

```text
You are the build agent for [SLUG]. Read C:\Users\Aman\Projects\journey\builds\[NN-slug]\BUILD.md
in full before writing anything. Aman specs and reviews; you write all code.

Rules of engagement:
- Work milestone by milestone (M1, M2, ...). Never start Mn+1 before Mn passes its
  review gate.
- At each gate, stop and produce a short review packet: what changed, files touched,
  how to verify by hand, known risks. Aman is non-coder; write for that audience.
- Every decision in section 5 (stack) is yours to make at M1 among the listed
  options; record your pick + one-line rationale in section 5 before coding.
- If any GATE fails (data source dead, cost impossible, legal flag raised), STOP,
  document it in section 17 (open questions), propose alternatives. Do not improvise
  past a gate.
- $0 means $0. Any service introduced must appear in the free-tier ledger (section 8)
  before first use.
- Follow journey/AGENTS.md governance and design.md visual tokens for all UI work.
```

---

## 1. Identity

| Field | Value |
|---|---|
| Name | `[project name]` |
| Slug | `[kebab-slug]` |
| Catalog ref | `docs/project-ideas.html#i[NN]` |
| Complexity tag | `WEEKEND / TWO-WEEK / SIX-WEEK` |
| Honest time | `[X–Y days/weeks part-time]` |
| Status | `NOT STARTED / IN PROGRESS (M#) / GATED / SHIPPED / PAUSED` |
| Repo | `[URL or "to be created at M1"]` |
| Live URL | `[URL when shipped]` |

One-line pitch: `[...]`

## 2. Goal & success criteria

**Problem.** `[who hurts, how, evidence they search/suffer]`

**Target user.** `[specific person; where they already gather]`

**Success criteria (measurable, binary):**
- [ ] `[criterion 1, e.g., 100 unique visitors within 30 days of launch]`
- [ ] `[criterion 2, e.g., core flow completes in <30s on mobile]`
- [ ] `[criterion 3, e.g., total spend ₹0 verified over first month]`
- [ ] `[activation criterion, e.g., ≥10 users complete core action]`

## 3. Acceptance gates (GATE)

The build may not be called done until ALL are true:

- [ ] **$0 verified** — every service appears in §8 ledger with headroom math
- [ ] **No regulatory landmines** — §13 flags reviewed; disclaimers live
- [ ] **Data source named & reachable** — §4 primary source tested live; fallback documented
- [ ] **Visits-viable** — §15 playbook has concrete first-100 plan
- [ ] **Solo-buildable** — milestones sum within complexity tag's time estimate
- [ ] **Offline-readable artifact** — README + this file current at ship

## 4. Data source spec

### Primary source
| Field | Value |
|---|---|
| Source name | `[e.g., OpenBudgets India]` |
| Exact location | `[full URL / API endpoint / file path]` |
| Access method | `[direct download / REST (auth steps) / scheduled scrape]` |
| Auth setup | `[step-by-step key registration if any, incl. where key lives (.env name)]` |
| License | `[license name + what it permits/requires]` |
| Update cadence | `[how often source publishes]` |
| Volume | `[rows/size per refresh]` |

### Fallback source (required)
`[name + URL + tradeoff vs primary + switch trigger condition]`

### Kill-gate condition (GATE)
`[e.g., "If endpoint returns 404/auth changes and no mirror exists by M2, project pauses — do not scrape hostile UIs instead."]`

### Ingestion contract
- Refresh job: `[cron schedule, runner (Actions/Worker), expected duration]`
- Idempotency: `[how re-runs avoid duplicates — natural keys, upsert keys]`
- Drift detection: `[what happens when schema/format changes — alert path]`
- Validation rules: `[row counts, totals cross-checks, enum checks before accept]`

## 5. Tech stack (agent decides at M1)

For each layer: pick ONE option, record rationale in the Decision column. Changing a
decision after M3 requires a written note here.

| Layer | Options (tradeoffs) | Decision + why |
|---|---|---|
| Framework/render | `(a)... (b)... (c)...` | |
| Data store | `(a)... (b)... (none)` | |
| Auth (if any) | `(a) Clerk free 50k MAU (b) Supabase Auth (c) none` | |
| Charts/UI libs | `(a)... vendored inline only` | |
| Email (if any) | `(a) Brevo 300/day (b) Resend free (c) none` | |
| Jobs/cron | `(a) GitHub Actions (b) CF Workers cron (c) none` | |
| Hosting | `(a) GitHub Pages (b) Cloudflare Pages (+Functions)` | |

Hard constraints regardless of choice: no CDN/runtime dependencies in the shipped
artifact unless listed in §8; all client libs vendored; Indic text must render via
system font stacks (see §11 encoding pitfalls).

## 6. System design

### Architecture sketch
```
[ASCII or mermaid sketch: sources → ingestion → storage → serving → client]
```

### Component responsibilities
- `[Component A]:` `[single responsibility, inputs, outputs]`
- `[Component B]:` `[...]`

### Data model (schema-level)
```sql
-- DDL or JSON-schema equivalent for every persisted entity
```

### API surface (if any)
| Endpoint | Method | Request | Response | Errors |
|---|---|---|---|---|
| `/api/...` | GET | | | 400/404/429 shape |

### Traffic model vs limits
| Metric | Estimate | Limit source | Headroom |
|---|---|---|---|
| visits/mo | | | |
| API calls/day | | | |
| emails/day | | | |
| DB rows/yr | | | |

## 7. Frontend spec

### Route map
| Route | Purpose | Render strategy | SEO target |
|---|---|---|---|
| `/` | | SSG/prerendered | `[primary query]` |

### Page-by-page content spec
For EACH route above:
- Above-the-fold: `[exact elements, order]`
- Primary interaction: `[what user does, what happens]`
- Content requirements: `[data bindings, citation/attribution placement]`

### UI states (every route must define all four)
- **Empty:** `[what shows when no data yet]`
- **Loading:** `[skeleton/spinner policy]`
- **Error:** `[message + retry affordance; never blank screen]`
- **Degraded/offline:** `[stale-data banner wording, last-updated display]`

### Design system compliance
- Tokens: follow `journey/design.md` (paper #F6F1E7, ink #201B14, muted #5F5648,
  line #E4DAC8; NO blue hues; route palette only as semantic color).
- Typography: Archivo (display) / Instrument Sans (body) / JetBrains Mono (labels),
  system fallbacks, no webfont CDN.
- Accessibility: visible focus outlines (3px ink), tap targets ≥38px, contrast AA,
  `prefers-reduced-motion` respected, grayscale-legible status colors (shape+label).

## 8. Free-tier ledger

Every external service, added BEFORE first use. Cliff risk: LOW/MED/HIGH.

| Service | Plan | Hard limit | Expected usage | Headroom | Cliff risk | Notes |
|---|---|---|---|---|---|---|
| e.g., Cloudflare Pages | Free | unlimited static req | ~50k/mo | huge | LOW | builds capped 500/mo |
| | | | | | | |

**Ledger rule:** usage dashboards checked at every milestone review; any service
crossing 60% of limit triggers a mitigation note here.

## 9. Repo layout & conventions

```
[annotated tree of the repo this build creates]
```

Conventions:
- Branching: `main` protected; feature branches; PR per milestone.
- Commits: conventional (`feat:`, `fix:`, `chore:`), one milestone ≈ one PR.
- Every public repo gets README with: pitch, screenshot, data-source attribution,
  license note, local-dev instructions.
- No secrets in repo; `.env.example` documents required vars.

## 10. Agent build plan

Each milestone: scope → files → done-criteria → **Aman verification script**
(written for a non-coder: exact clicks/checks, expected outcomes).

### M1 — `[name]` `[GATE? yes/no]`
- Scope: `[narrow, verifiable outcome]`
- Files: `[expected paths]`
- Done when: `[binary check]`
- Aman verifies:
  1. `[do X, expect Y]`
  2. `[...]`
- Rollback/abort note: `[what to do if this fails]`

### M2 — `[name]`
`[same structure]`

`(continue through final milestone; final milestone always includes ship + launch-kit tasks from §15)`

## 11. Edge cases & failure modes

Project-specific traps. Each needs: symptom → cause → handling policy.

- `[Indic text rendering/conjugate-character comparison bugs — NFC normalize both sides]`
- `[Timezone traps — publish/source dates in IST vs UTC; store UTC, display IST]`
- `[Partial data days — show gap honestly, never zero-fill silently]`
- `[Rate-limit behavior — backoff policy, cached-stale fallback]`
- `[Duplicate/natural-key collisions on re-ingest]`
- `[Source format drift — validation gates + alert]`

## 12. Known pitfalls (this class of product)

`[3–6 bullets: what kills projects like this — e.g., stale data destroying trust;
scope creep into advice-giving; SEO pages without content depth; premature auth]`

## 13. Security & compliance

- Disclaimers required (exact wording): `["Educational/informational; not financial/legal/medical advice."]`
- Attribution obligations: `[license-mandated credits + where displayed]`
- PII policy: `[what is collected = ideally nothing; if emails: consent + unsubscribe]`
- Gray-area flags from catalog: `[copy from card; guidance]`
- Never do: `[explicit list — e.g., no affiliate links, no scraping behind login, no official-affiliation implication]`

## 14. Testing plan

Manual scripts (Aman-runnable):
1. `[scenario → steps → expected]`

Automated (agents implement):
- `[build-time validations: schema, totals cross-checks]`
- `[CI checks: link checker, HTML validity, Lighthouse budget]`

Performance budget: `[LCP < 2.5s on Moto G-class, JS payload ≤ N KB vendored]`

## 15. Launch & distribution playbook

- Timing window: `[event/season dependency, exact week]`
- First 100 visitors plan:
  1. `[community + exact post angle]`
  2. `[SEO pages indexed + sitemap submitted]`
  3. `[outreach targets]`
- Seed-post drafts: `[1–2 drafts included here]`
- Measurement: `[PostHog events if any; else simple: which links tagged]`

## 16. Post-launch ops

- Monitoring: `[uptime watch, cron-failure alerts → email]`
- Refresh cadence & owner checklist: `[weekly/monthly tasks]`
- Maintenance budget: `[honest hrs/month]`
- Decommission policy: `[when to archive; banner on stale data]`

## 17. Out of scope / v2 roadmap & open questions

**Explicitly NOT in v1:** `[list from catalog card, extended during build]`

**v2 candidates:** `[prioritized]`

**Open questions:** `[running log; each gate failure lands here]`

---

*Change log:* `| date | milestone/section | change | by |` — append rows as build progresses.
