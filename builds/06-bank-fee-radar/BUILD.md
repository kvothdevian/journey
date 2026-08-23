# BUILD.md — Bank Fee Radar

## 0. Agent kickoff prompt

```text
You are the build agent for bank-fee-radar. Read
C:\Users\Aman\Projects\journey\builds\06-bank-fee-radar\BUILD.md fully first.
Aman specs and reviews; you write all code.

Rules: milestone-by-milestone with review gates; review packets for a non-coder;
stack decisions yours at M1 among listed options (record pick + rationale); STOP
and log in section 17 if any GATE fails; free-tier ledger row before any new
service; follow AGENTS.md and design.md. Every published fee must cite the exact
official PDF page it came from and carry a last-verified date. No affiliate links,
ever — this is a trust product.
```

---

## 1. Identity

| Field | Value |
|---|---|
| Name | Bank Fee Radar |
| Slug | `bank-fee-radar` |
| Catalog ref | `docs/project-ideas.html#i06` |
| Complexity tag | TWO-WEEK |
| Honest time | 2–3 wks (extraction is the long pole) |
| Status | NOT STARTED |

Pitch: The comparison site for what banks hide in Schedule-of-Charges PDFs — min-balance penalties, IMPS fees, card charges. Fee-first, not interest-rate-first.

## 2. Goal & success criteria

**Problem.** Banks advertise savings rates then charge thousands yearly in penalties buried in 40-page PDFs. Comparison sites compare headline rates (they sell loan leads), not fees.

**Target user.** Anyone choosing a salary account; anyone hit by a mystery deduction searching "[bank] minimum balance penalty".

**Success criteria:**
- [ ] 12 banks × 15 fee types live, each with working source citation
- [ ] Aman's 20% random sample audit passes with zero wrong values
- [ ] ≥100 visits in first month via fee-thread seeding
- [ ] ₹0 spend

## 3. Acceptance gates (GATE)

- [ ] $0 verified
- [ ] No landmines: informational only, zero affiliate/lead-gen
- [ ] Citation integrity: every fee links its official SoC location
- [ ] Freshness system: verification dates + quarterly re-check cron live
- [ ] Fits TWO-WEEK

## 4. Data source spec

### Primary source
| Field | Value |
|---|---|
| Source name | Banks' official Schedule of Charges (SoC) PDFs |
| Exact location | Per-bank URLs recorded in `src/data/banks.json` (e.g., HDFC/ICICI/SBI/Axis/Kotak/PNB/BoB/Canara/Union/IDFC/AU/IndusInd savings SoC pages) |
| Access method | Agents read each PDF → extract structured fees → human (Aman) samples for audit |
| Auth setup | None |
| License | Public bank disclosures; quote facts only, link originals |
| Volume | ~180 fee records v1 |

### Fallback source
RBI's comparative deposit/charge publications where available; else mark cell "unverified" rather than omit silently.

### Kill-gate condition (GATE)
If any bank's current SoC can't be located on its official domain, that bank ships with "SoC not publicly locatable as of [date]" status — never fill from third-party aggregators.

### Ingestion contract
- Build-time extraction into `fees.json`; no scraping runtime
- Idempotency: (bank, account_type, fee_type) natural key
- Drift detection: quarterly Actions job re-fetches SoC URLs, flags HTTP changes/broken links as GitHub issues
- Validation: amount-or-rule field must parse (₹ value OR rule string); every record requires source_url + verified_on

## 5. Tech stack (agent decides at M1)

| Layer | Options (tradeoffs) | Decision + why |
|---|---|---|
| Framework/render | (a) Astro SSG per-bank pages — SEO win (b) SPA | |
| Data store | (a) static JSON at build (b) Supabase (only if v2 crowdsourcing) | |
| Estimator logic | client-side TS over JSON | |
| Hosting | (a) Cloudflare Pages (b) GitHub Pages | |

Constraints: FAQ schema markup per bank page; zero external requests at runtime.

## 6. System design

### Architecture sketch
```
[bank SoC PDFs] --agent extraction--> fees.json {bank, acct_type,
  fee_type, amount_or_rule, conditions, source_url, verified_on}
Astro SSG --> /banks/[slug] ×12 + /compare + estimator widget
Quarterly cron --> link check + change flag -> GitHub issue checklist
```

### Components
- `FeeTable`: sortable/filterable comparison across selected banks
- `FeeEstimator`: usage profile (avg balance band, txn mix) → estimated annual cost per bank, assumptions displayed
- `Citation`: inline source chip linking PDF anchor/page note

### Data model
```jsonc
{ "banks": [{"slug":"hdfc","name":"HDFC","soc_url":"..."}],
  "fees": [{"bank":"hdfc","acct":"savings_regular","fee_type":"amb_penalty",
            "amount_or_rule":{"kind":"tiered","tiers":[...]}, "conditions":"...",
            "source_url":"...","verified_on":"2026-08-23"}] }
```

### API surface
None.

### Traffic vs limits
Static; SEO long-tail traffic scales free.

## 7. Frontend spec

### Route map
| Route | Purpose | SEO target |
|---|---|---|
| `/` | Hero comparison table + estimator CTA | "savings account charges comparison india" |
| `/banks/[slug]` ×12 | Full fee sheet + FAQ schema | "[bank] minimum balance penalty" etc. |
| `/methodology` | How data is collected/verified | trust |

### UI states
- **Empty:** n/a static
- **Loading:** instant
- **Error:** n/a; broken citation flagged visually ("link under review") by build check
- **Degraded:** stale cells (>180d) tinted with "verify pending" chip

### Design system compliance
design.md tokens; tiered-penalty rows expandable; amounts in JetBrains Mono; warning chips use rose+▲ glyph.

## 8. Free-tier ledger

| Service | Plan | Hard limit | Expected usage | Headroom | Cliff risk | Notes |
|---|---|---|---|---|---|---|
| Cloudflare Pages | Free | unlimited req | trivial | huge | LOW | |

## 9. Repo layout & conventions

Standard Astro; `src/data/{banks,fees}.json`; `scripts/check-citations.mjs` (CI: every fee has reachable source_url). Conventional commits; PR per milestone.

## 10. Agent build plan

### M1 — Taxonomy + pilot banks (GATE)
- Scope: finalize 15 fee-type definitions; extract HDFC/ICICI/SBI
- Done when: all three banks complete with citations
- Aman verifies:
  1. Opens 10 random citation links; every fee matches its official PDF
  2. Taxonomy definitions read naturally (no jargon)
- Abort: taxonomy confusion here means redefine before scaling, never after
### M2 — Remaining 9 banks
- Aman verifies: 20% random sample audit (18 records) — target zero errors
### M3 — Comparison UI + estimator
- Aman verifies: enters his own usage profile; annual-cost ranking passes smell test vs his actual statement
### M4 — Bank SEO pages + FAQ schema
### M5 — Verification cron + ship
- Aman verifies: forced dead-link produces GitHub issue with clear checklist

## 11. Edge cases & failure modes

- Tiered/conditional fees (AMB slabs by metro/urban): encode as structured tiers, render expandable — flattening loses meaning
- Fee changes mid-quarter: verified_on exposes staleness honestly
- PDF-only anchors without page numbers: cite section heading text too
- Bank renames products: keep slug stable, alias display name
- Two account variants same name across banks: normalize `acct_type` enum strictly

## 12. Known pitfalls

- Stale data destroys the entire value prop — freshness UX is core, not garnish
- Affiliate temptation post-launch kills trust permanently — refuse in writing here
- Extracting from outdated PDF revisions (banks keep old versions indexed) — always confirm "effective from" date
- Estimator assumptions hidden = accusations of rigging; show math inline

## 13. Security & compliance

- Disclaimers: "Compiled from banks' public Schedule of Charges. Verify with your bank before acting."
- Attribution: per-record citations; trademark names used referentially
- Never do: affiliate links, lead-gen forms, sponsored rankings

## 14. Testing plan

Manual: citation audit protocol above; estimator hand-check; mobile table usability.
Automated: citation-reachability CI; JSON schema validation; Lighthouse budget.

## 15. Launch & distribution playbook

- Timing: evergreen; seed during salary-account season (April joiners)
- First 100: (1) answer r/india fee-rage threads with exact comparison slice; (2) personal-finance YouTubers pitched as video resource; (3) long-tail SEO compounds
- Measurement: which bank pages pull traffic → prioritize freshness there

## 16. Post-launch ops

- Quarterly: work through cron-generated verification checklist (~2 hrs)
- Monitoring: citation CI + issue alerts
- Maintenance: ~30 min/month average

## 17. Out of scope / v2 & open questions

**Not v1:** current/business accounts, loans/cards comparisons, crowdsourced fee reports, more than 12 banks.
**v2:** crowd reports as "unverified flags"; current-account coverage; Hindi.
**Open questions:** *(none yet)*

---

*Change log:* `2026-08-23 initial BUILD.md (ox-alpha)`
