# BUILD.md — Scheme Finder

## 0. Agent kickoff prompt

```text
You are the build agent for scheme-finder. Read
C:\Users\Aman\Projects\journey\builds\14-scheme-finder\BUILD.md fully first.
Aman specs and reviews; you write all code.

Rules: milestone-by-milestone with review gates; review packets for a non-coder;
stack decisions yours at M1 among listed options (record pick + rationale); STOP
and log in section 17 if any GATE fails; free-tier ledger row before any new
service; follow AGENTS.md and design.md. This project walks a trust line: never
imply government affiliation, never charge users, never process applications.
Every eligibility rule cites its official source and carries a verified date.
```

---

## 1. Identity

| Field | Value |
|---|---|
| Name | Scheme Finder |
| Slug | `scheme-finder` |
| Catalog ref | `docs/project-ideas.html#i14` |
| Complexity tag | TWO-WEEK |
| Honest time | 2–3 wks (curation dominates) |
| Status | NOT STARTED |

Pitch: Answer 8 plain questions — age, income, state, occupation — get the schemes you may qualify for with document checklists, in plain language, Hindi included.

## 2. Goal & success criteria

**Problem.** Hundreds of welfare schemes; eligibility buried in circulars. myScheme.gov.in is exhaustive but cold and jargon-heavy. Families improvise via listicle blogs that are stale.

**Target user.** Students, farmers, women, elderly — and the helping relative googling "scheme for girl child education".

**Success criteria:**
- [ ] 120 schemes live with structured eligibility rules + citations
- [ ] Quiz returns correct results for 6 audited personas
- [ ] Hindi quiz + top pages shipped
- [ ] ₹0 spend

## 3. Acceptance gates (GATE)

- [ ] $0 verified
- [ ] No landmines: non-affiliation disclaimer, no application processing, no fees ever
- [ ] Aman audits 15% sample of rules against official scheme pages — zero wrong exclusions/inclusions found in audit batch
- [ ] Fits TWO-WEEK

## 4. Data source spec

### Primary source
| Field | Value |
|---|---|
| Source name | Curated from official scheme pages |
| Exact location | Per-scheme: ministry/scheme official page URL recorded per rule (myScheme.gov.in catalog used as index of what exists) |
| Access method | Agents read official pages → encode structured eligibility → Aman samples audits |
| License | Public information; facts cited with links |
| Volume | 120 schemes × ~5 eligibility rules avg |

### Fallback source
data.gov.in scheme datasets where structured; manual curation queue otherwise.

### Kill-gate condition (GATE)
Any scheme whose eligibility cannot be pinned to an official page gets dropped from v1 — stale blog-sourced facts are worse than absence.

### Ingestion contract
- Build-time curation into `src/data/schemes/*.json` (one file per ministry)
- Idempotency: scheme slug keyed
- Validation CI: every rule has op from fixed enum {age_min, age_max, income_max, gender, category, occupation, state, disability}; every scheme has apply_url (gov domain) + verified_on ≤1 quarter
- Drift detection: quarterly re-verification cron opens GitHub issue checklist

## 5. Tech stack (agent decides at M1)

| Layer | Options (tradeoffs) | Decision + why |
|---|---|---|
| Framework/render | (a) Astro SSG | |
| Rules engine | (a) simple client-side evaluator over JSON enum ops — auditable by design (b) rules library (rejected: opacity) | |
| i18n | (a) Hindi mirror for quiz + top 30 pages (b) full locale framework (premature) | |
| Hosting | (a) Cloudflare Pages | |

Constraints: results shareable via URL params only (no accounts); zero backend.

## 6. System design

### Architecture sketch
```
schemes/*.json --build--> prerendered /scheme/[slug] ×120 + search index
Client quiz -> evaluate rules -> ranked "may be eligible" list
  with confidence labels -> per-scheme doc checklists + apply links
/hi/ mirror for quiz + top pages
```

### Components
- `QuizEngine`: question flow → persona object
- `RuleEval`: strict-match scoring; output labeled "clearly eligible" vs "may be eligible — verify"
- `SchemePage`: plain-language who/benefit/documents/apply + citations
- `ShareCard`: WhatsApp-friendly result summary PNG

### Data model
```jsonc
{ "slug":"", "name":"", "ministry":"", "benefit":"",
  "eligibility":[{"op":"age_min","value":18,"cite":"official-url"}],
  "docs":["..."], "apply_url":"https://gov...", "verified_on":"2026-Q3",
  "hi": {"name":"","summary":""} }
```

### API surface
None.

### Traffic vs limits
Static; long-tail SEO scales free.

## 7. Frontend spec

### Route map
| Route | Purpose | SEO target |
|---|---|---|
| `/` + `/quiz` | Picker + wizard | "which government scheme am i eligible for" |
| `/scheme/[slug]` ×120 | Detail pages | "[scheme name] eligibility documents" long tail |
| `/hi/*` | Hindi mirror subset | vernacular queries |

### UI states
- **Empty:** n/a static
- **Loading:** instant
- **Error:** no-match result still shows nearest-partial matches honestly labeled
- **Degraded:** offline-capable post-load

### Design system compliance
design.md tokens; confidence levels distinguished by glyph+label (● confirmed / ◐ maybe), not color alone; plain-language reading level targeted (short sentences, no legalese).

## 8. Free-tier ledger

| Service | Plan | Hard limit | Expected usage | Headroom | Cliff risk | Notes |
|---|---|---|---|---|---|---|
| Cloudflare Pages | Free | unlimited req | trivial | huge | LOW | |

## 9. Repo layout & conventions

Standard Astro; `src/data/schemes/{ministry}.json`; `scripts/validate-schemes.mjs` (CI gate). PR/milestone; README carries non-affiliation statement prominently.

## 10. Agent build plan

### M1 — Schema + 10 pilot schemes (GATE)
- Scope: schema freeze + pilot curation across 3 ministries
- Done when: validation passes; citations complete
- Aman verifies:
  1. Picks a scheme he knows well (e.g., SSY); checks every encoded rule against the official page himself
  2. Any wrong/missing rule = pipeline recipe revised before scaling
- Abort: if rule extraction quality <80% acceptable, stop and redesign encoding
### M2 — Quiz engine
- Aman verifies: 6 personas (farmer/student/senior/woman entrepreneur/etc.) audited result-by-result
### M3 — Scale to 60 then 120
- Aman verifies: 15% sample audit per batch of 20
### M4 — Detail pages + checklists + share cards
### M5 — Hindi pass
- Aman verifies: 10 translated strings spot-checked
### M6 — Quarterly verification cron + ship

## 11. Edge cases & failure modes

- Overlapping/conflicting rules between central+state versions: v1 covers central only; state variants marked as future
- Income definitions differ (annual household vs individual): encode exactly what the source says; ambiguity → "may be eligible" bucket automatically
- Renamed/discontinued schemes: status field + honest banner
- Users over-trusting results: hedged labels + verify-with-official-source CTA on every card
- Transliteration search (PM-KISAN variants): alias table in search index

## 12. Known pitfalls

- Stale facts are fatal here (people act on them) — verified_on UX + quarterly sweeps non-negotiable
- Accidental "agent services" framing invites regulatory heat — refuse forever
- SEO doorway pages without depth underperform — each page needs real checklist value
- Hindi machine-translation stiffness destroys trust with target audience — human-pass required

## 13. Security & compliance

- Disclaimers: "Independent informational tool. Not affiliated with any government body. Always verify on the official scheme page before applying." Site-wide footer + per-page
- PII: zero collected; quiz answers stay client-side
- Never do: charge users, application-processing services, ads targeting beneficiaries, implying .gov affiliation

## 14. Testing plan

Manual: persona audits per M2; Hindi spot-checks; mobile low-literacy walkthrough (large text, few steps).
Automated: schema/rule-enum CI; staleness CI; link checker on apply_urls; Lighthouse budget.

## 15. Launch & distribution playbook

- Timing: ship before a major DBT announcement cycle if possible; else evergreen
- First 100: (1) YouTube scheme-explainer comment sections — helpful replies link exact pages; (2) parent/farmer Telegram groups; (3) long-tail SEO compounds hardest here
- Measurement: which scheme pages pull traffic; quiz completion rate via CF analytics events-free heuristic (URL-param shares)

## 16. Post-launch ops

- Quarterly: verification checklist sweep (~4 hrs)
- Monitoring: staleness CI; correction issues
- Maintenance: ~4 hrs/quarter

## 17. Out of scope / v2 & open questions

**Not v1:** state-specific schemes beyond central, application processing, accounts, all 3000 schemes, more languages.
**v2:** state scheme packs; more vernaculars; community correction workflow.
**Open questions:** *(none yet)*

---

*Change log:* `2026-08-23 initial BUILD.md (ox-alpha)`
