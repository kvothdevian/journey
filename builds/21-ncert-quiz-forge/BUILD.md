# BUILD.md — NCERT Quiz Forge

## 0. Agent kickoff prompt

```text
You are the build agent for ncert-quiz-forge. Read
C:\Users\Aman\Projects\journey\builds\21-ncert-quiz-forge\BUILD.md fully first.
Aman specs and reviews; you write all code.

Rules: milestone-by-milestone with review gates; review packets for a non-coder;
stack decisions yours at M1 among listed options (record pick + rationale); STOP
and log in section 17 if any GATE fails; free-tier ledger row before any new
service; follow AGENTS.md and design.md. Content integrity is the product: agents
DRAFT questions, Aman reviews quality at every batch gate — never ship unreviewed
batches. Original questions about the material only; no verbatim chapter
reproduction. Free forever: zero ads, zero premium nagging, structurally.
```

---

## 1. Identity

| Field | Value |
|---|---|
| Name | NCERT Quiz Forge |
| Slug | `ncert-quiz-forge` |
| Catalog ref | `docs/project-ideas.html#i21` |
| Complexity tag | TWO-WEEK |
| Honest time | 2–3 wks (content QA dominates) |
| Status | NOT STARTED |

Pitch: Chapter-wise quizzes and spaced-repetition flashcards for NCERT textbooks — free forever, no coaching upsell, offline-capable for low-bandwidth India.

## 2. Goal & success criteria

**Problem.** Every CBSE student and UPSC-foundation aspirant studies NCERTs; quiz apps wrap them in paywalls and ads. Chapter-aligned free practice doesn't exist cleanly.

**Target user.** Class 9–12 students; parents hunting practice material; UPSC beginners; teacher Telegram groups.

**Success criteria:**
- [ ] Class 9–10 Science fully covered (~26 chapters × ~25 MCQs + flashcards)
- [ ] Aman's audit: ≥95% factual accuracy on sampled batches
- [ ] Offline mode passes airplane test on visited chapters
- [ ] ₹0 spend

## 3. Acceptance gates (GATE)

- [ ] $0 verified
- [ ] No landmines: copyright posture clean (original questions, attribution, official-source links)
- [ ] Content QA gates passed per batch (M3 protocol)
- [ ] Fits TWO-WEEK incl. review time

## 4. Data source spec

### Primary source
| Field | Value |
|---|---|
| Source name | NCERT textbooks (free PDFs) |
| Exact location | `ncert.nic.in/textbook.php` — Class 9–10 Science PDFs |
| Access method | Agents read chapter PDFs → draft MCQs + key-term cards → structured JSON → human review |
| License | NCERT permits educational use of its materials; our questions are ORIGINAL works ABOUT the material (facts not copyrightable). Verify current policy at M1; attribute + link official chapters always |
| Volume | ~650 MCQs + ~400 cards v1 |

### Fallback source
Teacher/community submissions post-launch (v2 pipeline).

### Kill-gate condition (GATE)
If NCERT's current terms prohibit derivative educational tools or PDFs move behind restrictions, pause and re-evaluate posture before continuing.

### Ingestion contract
- Drafting pipeline: chapter PDF → agent drafts JSON → validation lint → review queue (Aman) → committed
- Idempotency: chapter-slug keyed files
- Validation lint: exactly one correct option; distractors plausible-but-wrong (no "all/none of above" crutches); explanation references section; difficulty tag present
- Drift detection: curriculum-revision watch (NCERT periodically revises) — annual check issue

## 5. Tech stack (agent decides at M1)

| Layer | Options (tradeoffs) | Decision + why |
|---|---|---|
| Framework/render | (a) Astro SSG /quiz/[cls]/[subj]/[ch] | |
| Quiz engine | client-side TS over static JSON | fixed |
| Spaced repetition | (a) SM-2-lite scheduler in localStorage | fixed v1 |
| PWA | service worker precaching visited chapters | fixed |
| Hosting | (a) Cloudflare Pages (b) GitHub Pages | |

Constraints: zero backend/accounts v1; progress export/import JSON; total JS lean for low-end phones.

## 6. System design

### Architecture sketch
```
[chapter PDF] --agent draft--> content/{cls}/{subj}/{ch}.json
   --lint--> --Aman review--> committed
Astro SSG quiz pages; client: quiz flow -> instant feedback ->
explanation w/ textbook-section ref; SRS scheduler over localStorage
SW precache on visit -> offline replay
```

### Components
- `QuizView`: question stepper, answer reveal, explanation panel
- `SRS`: due-card queue across chapters; daily review view
- `ProgressIO`: export/import all local state
- `Lint` (CI): content validation gates

### Data model
```jsonc
// content/10/science/ch01.json
{ "ch":"1","title":"","pdf_url":"official",
  "mcqs":[{"id":"","q":"","options":["","","",""],"answer":0,
           "explain_ref":"section 1.2","difficulty":1}],
  "cards":[{"term":"","def":""}] }
// localStorage: progress{card_id:{ease,interval,due}}, scores{}
```

### API surface
None.

### Traffic vs limits
Static; exam-season spikes free.

## 7. Frontend spec

### Route map
| Route | Purpose | SEO target |
|---|---|---|
| `/` | Class/subject/chapter browser | "ncert quiz class 10 science" |
| `/quiz/[cls]/[subj]/[ch]` ×26 | Chapter quizzes | "class 10 science chapter 1 mcq" long tail |
| `/review` | Daily SRS due-cards | — |

### UI states
- **Empty:** fresh user sees chapter grid with completion rings at 0
- **Loading:** instant static; SW caching indicator subtle
- **Error:** corrupted-progress detected → offer reset/export-first dialog
- **Degraded:** offline badge when SW serving cached content

### Design system compliance
design.md tokens; correct/incorrect feedback uses jade/coral WITH ✓/✕ glyphs; large touch targets (students on phones); reading font sizes generous.

## 8. Free-tier ledger

Single-row: static hosting only.

## 9. Repo layout & conventions

Standard Astro; `content/**.json`; `scripts/lint-content.mjs` CI-enforced; `docs/drafting-recipe.md` (the refined prompt pipeline from M2). PR/milestone.

## 10. Agent build plan

### M1 — Pilot chapter end-to-end (GATE)
- Scope: Ch-1 drafted → linted → reviewed
- Done when: Aman approves ≥90% of items as-shippable
- Aman verifies: reads EVERY item against the actual textbook; logs each flaw type (factual/wrong-answer/ambiguous/plausible-distractor-fail)
- Abort: if flaw pattern is systematic, revise drafting recipe here — never scale a broken recipe
### M2 — Recipe refinement
- Scope: iterate prompts/pipeline until draft acceptance ≥80% first-pass
- Done when: second pilot chapter hits threshold; recipe documented in `docs/drafting-recipe.md`
- Aman verifies: same audit protocol on chapter 2
### M3 — Batch scaling (both books)
- Batches of ~4 chapters; Aman samples 20% per batch, batch fails → whole batch redrafted
### M4 — Quiz UI + explanations
- Aman verifies: plays 3 full chapters himself; explanation refs resolve to real sections
### M5 — SRS scheduler
- Aman verifies: due-math verified on paper against SM-2-lite spec
### M6 — PWA offline + progress IO + ship pre-exams
- Aman verifies: airplane-mode replay of visited chapters; export→wipe→import roundtrip identical

## 11. Edge cases & failure modes

- Diagram-based questions (science): v1 avoids image-dependent items unless alt-text self-contained — lint enforces
- Multi-correct ambiguity: lint bans "both A and B"-style options; single-answer discipline
- Progress loss (cleared browser): export reminders + honest storage disclaimer
- Curriculum revisions: version-tagged content; annual review issue
- Exam-pressure typos in Hindi-medium terms: romanization consistent table for technical terms

## 12. Known pitfalls

- Unreviewed AI content shipped to students = brand death on r/CBSE within days — batch gates sacred
- Verbatim passage copying = copyright exposure — original-question discipline enforced by lint+review
- Paywall creep temptation post-traction — structurally impossible (no accounts/payments infra)
- SEO doorway chapters without real value underperform — each chapter page IS the product

## 13. Security & compliance

- Disclaimers: "Practice material created independently. NCERT textbooks are available free at ncert.nic.in. Not affiliated with NCERT/CBSE."
- Attribution: official chapter links on every quiz page
- PII: zero (device-local progress only)
- Never do: ads, premium tiers, lead-gen to coaching institutes — written into repo charter

## 14. Testing plan

Manual: per-milestone audits; low-end Android walkthrough; parent-lens readability pass.
Automated: content lint CI; SRS unit tests; SW precache verification; Lighthouse budget (JS ≤80KB gz).

## 15. Launch & distribution playbook

- Timing: ship before finals (Feb–Mar) or mid-term windows; evergreen after
- First 100: (1) parent/teacher Telegram study groups — share chapter links genuinely; (2) r/CBSE + r/upsc threads asking for free practice; (3) pitch 5 study-influencer Instagram pages collab; (4) long-tail per-chapter SEO compounds hardest
- Measurement: which chapters draw traffic; repeat-visit proxy via SRS usage mentions in feedback

## 16. Post-launch ops

- Annual curriculum-revision sweep (~4 hrs)
- Community corrections via issues (teacher goodwill pipeline)
- Maintenance ~1 hr/month in season

## 17. Out of scope / v2 & open questions

**Not v1:** other subjects/classes, accounts/cloud sync, notes/video, teacher dashboards, Hindi medium.
**v2:** more subjects; teacher submission pipeline with credit; cloud sync (Supabase) opt-in; mock-test timed mode.
**Open questions:** *(none yet)*

---

*Change log:* `2026-08-23 initial BUILD.md (ox-alpha)`
