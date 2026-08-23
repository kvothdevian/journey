# BUILD.md — RTI Copilot

## 0. Agent kickoff prompt

```text
You are the build agent for rti-copilot. Read
C:\Users\Aman\Projects\journey\builds\10-rti-copilot\BUILD.md fully first.
Aman specs and reviews; you write all code.

Rules: milestone-by-milestone with review gates; review packets for a non-coder;
stack decisions yours at M1 among listed options (record pick + rationale); STOP
and log in section 17 if any GATE fails; free-tier ledger row before any new
service; follow AGENTS.md and design.md. You are helping people exercise a legal
right — procedural help only, "not legal advice" framing everywhere, and every
state fee fact carries a source link + verified date.
```

---

## 1. Identity

| Field | Value |
|---|---|
| Name | RTI Copilot |
| Slug | `rti-copilot` |
| Catalog ref | `docs/project-ideas.html#i10` |
| Complexity tag | TWO-WEEK |
| Honest time | 2–3 wks (state matrix is tedious) |
| Status | NOT STARTED |

Pitch: Answer 6 questions, get a correctly-addressed, properly-fee'd RTI application ready to file — plus deadline calendar files. Free alternative to paid RTI services.

## 2. Goal & success criteria

**Problem.** RTI is powerful but arcane: format rules, fee modes, PIO addressing, appeal deadlines. Online filing covers central ministries only; paid services charge ₹200–500 per application.

**Target user.** Citizens chasing passport delays, IT refunds, pension files, land records, answer sheets; RTI activists on r/india.

**Success criteria:**
- [ ] 15 scenario templates live, each backed by a CIC decision citation or DoPT reference
- [ ] State fee matrix covers 28 states + 8 UTs with verified sources
- [ ] ≥100 visits month one via community seeding
- [ ] ₹0 spend

## 3. Acceptance gates (GATE)

- [ ] $0 verified; zero backend, zero PII stored
- [ ] Not-legal-advice framing reviewed by Aman
- [ ] Aman generates a real passport-delay application he'd confidently post
- [ ] Fits TWO-WEEK

## 4. Data source spec

### Primary sources
| Data | Source | Location |
|---|---|---|
| Template authority | CIC published decisions + DoPT RTI guides | `cic.gov.in` decisions search; `dopt.gov.in` RTI portal guides |
| Fee/mode rules | Central RTI Rules + state PIC websites | `rtionline.gov.in` (central); per-state Public Information Commission sites |
| PIO addressing conventions | Ministry/state RTI pages | curated per template |

### Fallback source
Community-maintained corrections via GitHub issues (reviewed before merge). Tradeoff: latency, but transparent.

### Kill-gate condition (GATE)
If a state's fee facts can't be verified from an official state source, that state shows "verification pending" — never publish unverified fee amounts.

### Ingestion contract
- Build-time curation into static JSON; no scraping runtime
- Idempotency: (scenario)/(state) keyed files
- Validation: every template requires ≥1 citation; every state fee row requires source_url + verified_on ≤1 year old at build time (CI-enforced)

## 5. Tech stack (agent decides at M1)

| Layer | Options (tradeoffs) | Decision + why |
|---|---|---|
| Framework/render | (a) Astro SSG — SEO pages per scenario | |
| Wizard engine | client-side TS over templates JSON | fixed |
| Deadline export | .ics generation client-side (RFC 5545) | fixed |
| Hosting | (a) Cloudflare Pages (b) GitHub Pages | |

Constraints: zero backend; wizard works offline after load; print stylesheet for the generated application.

## 6. System design

### Architecture sketch
```
templates.json {scenario, questions[], text_skeleton, fee_rules,
                cic_refs}   states.json {state, fee_mode, bpl_exempt,
                pic_url, verified_on}
Client wizard -> answers fill skeleton -> preview -> print/PDF
  + .ics (30-day response + first-appeal deadlines)
SSG /rti-for/[scenario] ×15 landing pages
```

### Components
- `Wizard`: step machine rendering questions from schema
- `Assembler`: fills skeleton, enforces Sec-6-safe phrasing ("please provide information…" not interrogatives)
- `FeeAdvisor`: central vs state mode, IPO/court-fee vs online, BPL exemption note
- `DeadlineExport`: computes 30-day + appeal dates → downloadable calendar events

### Data model
```jsonc
{ "scenarios": [{"slug":"passport-delay","questions":[{"id":"","label":"","type":"text|select"}],
    "skeleton":"...{{answer}}...", "authority":"RPO ...", "refs":["CIC/..."]}],
  "states": [{"name":"","fee_rs":10,"mode":"IPO|court-fee|online","bpl_exempt":true,
              "source_url":"","verified_on":""}] }
```

### API surface
None — fully static.

### Traffic vs limits
Static; unbounded free.

## 7. Frontend spec

### Route map
| Route | Purpose | SEO target |
|---|---|---|
| `/` | Scenario picker + explainer | "how to file RTI" |
| `/rti-for/[scenario]` ×15 | Wizard entry pages | "RTI for passport delay", "RTI income tax refund status" |

### UI states
- **Empty:** scenario cards visible immediately
- **Loading:** instant
- **Error:** required-question inline validation; no silent skips
- **Degraded:** offline-complete after load

### Design system compliance
design.md tokens; generated application preview styled like paper document (raised surface, ink text); steps as numbered mono plates.

## 8. Free-tier ledger

| Service | Plan | Hard limit | Expected usage | Headroom | Cliff risk | Notes |
|---|---|---|---|---|---|---|
| Cloudflare Pages | Free | unlimited req | trivial | huge | LOW | |

## 9. Repo layout & conventions

Standard Astro; `src/data/{templates,states}.json`; `src/lib/{wizard,assembler,ics}.ts`. PR/milestone; README includes not-legal-advice statement.

## 10. Agent build plan

### M1 — Pilot templates (GATE)
- Scope: 3 scenarios (passport-delay, it-refund, answer-sheet)
- Done when: each has question set + skeleton + citation
- Aman verifies:
  1. Reads each generated application — would he post it? Wording survives the "information sought" test
  2. Citations resolve to real CIC/DoPT documents
- Abort: if phrasing quality fails, refine skeletons here — never scale weak templates
### M2 — Wizard engine + assembler
- Aman verifies: completes wizard himself; output matches skeleton logic; print CSS clean
### M3 — State fee matrix (36 entries)
- Aman verifies: 6 random states checked against official PIC sites
### M4 — Remaining 12 templates + .ics
- Aman verifies: .ics imports into Google Calendar with correct dates (+30/+60)
### M5 — SEO pages + ship + community seeding kit

## 11. Edge cases & failure modes

- Multiple authorities ambiguity (passport = RPO under MEA): template asks city → addresses correct RPO
- BPL applicants: fee-exempt path surfaced conditionally with documentation note
- Life-and-liberty cases (48-hr rule): separate template variant
- Third-party info cases (Sec 11): excluded v1 — out of scope noted in-app
- User inputs contain PII: nothing transmitted/stored; page JS-only assembly (privacy line in footer)

## 12. Known pitfalls

- Templates that ask rhetorical/interrogative questions get rejected by PIOs — skeleton language discipline matters more than features
- State fee facts rot — verified_on UX is trust core
- Drifting into legal drafting (first appeals, second appeals) — scope fence visible in UI ("this tool helps with first applications")
- Implying government affiliation — disclaimer mandatory

## 13. Security & compliance

- Disclaimers: "Procedural help for filing RTIs. Not legal advice. Verify current fees with the relevant authority."
- Attribution: CIC/DoPT citations per template
- PII: zero collection; inputs never leave browser
- Never do: file on users' behalf, promise outcomes, charge money

## 14. Testing plan

Manual: full walkthrough of 3 scenarios incl. print + calendar import; 6-state audit; offline reload.
Automated: skeleton placeholder completeness check (no unfilled {{}}); CI staleness check on verified_on; link checker.

## 15. Launch & distribution playbook

- Timing: evergreen; spike around RTI-awareness week (Oct 5–12)
- First 100: (1) answer live r/india RTI questions with generator links (genuine help); (2) RTI activist Twitter communities; (3) long-tail SEO does compounding work
- Measurement: which scenario pages pull traffic → prioritize depth there

## 16. Post-launch ops

- Annual state-matrix re-verification sweep (cron issue checklist)
- Monitoring: staleness CI; GitHub issue flow for corrections
- Maintenance ~2 hrs/year

## 17. Out of scope / v2 & open questions

**Not v1:** filing/submission handling, first/second-appeal drafting, accounts, Hindi.
**v2:** appeal-stage templates; vernacular; correction-community workflow.
**Open questions:** *(none yet)*

---

*Change log:* `2026-08-23 initial BUILD.md (ox-alpha)`
