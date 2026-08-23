# BUILD.md — Sansad Watch

## 0. Agent kickoff prompt

```text
You are the build agent for sansad-watch. Read
C:\Users\Aman\Projects\journey\builds\09-sansad-watch\BUILD.md fully first.
Aman specs and reviews; you write all code.

Rules: milestone-by-milestone with review gates; review packets for a non-coder;
stack decisions yours at M1 among listed options (record pick + rationale); STOP
and log in section 17 if any GATE fails; free-tier ledger row before any new
service; follow AGENTS.md and design.md. This is the flagship six-week build:
multi-user product skeleton (auth, DB, background jobs, email, analytics). You are
a mirror of official records, never a judge — no ratings, no editorializing, equal
template energy for every party.
```

---

## 1. Identity

| Field | Value |
|---|---|
| Name | Sansad Watch |
| Slug | `sansad-watch` |
| Catalog ref | `docs/project-ideas.html#i09` |
| Complexity tag | SIX-WEEK |
| Honest time | 4–6 wks part-time |
| Status | NOT STARTED |

Pitch: Follow your MP — every parliamentary question asked, debate spoken in, attendance record — with weekly email digests during sessions. Your MP's actual work record, usable.

## 2. Goal & success criteria

**Problem.** MPs are judged every five years on vibes while their daily work record sits in digital-library PDFs. PRS is excellent but wonk-oriented with no personal follow feature.

**Target user.** Politically engaged citizens, journalists, civil-society researchers, NRIs tracking home states.

**Success criteria (Line 2–3 roadmap alignment):**
- [ ] Supabase schema designed BEFORE code (roadmap Line 2 item)
- [ ] Auth wired; 5 real people sign up and follow ≥1 MP (roadmap Line 2 literal goal)
- [ ] Digest delivered to Aman for one live session week, contents verified against source docs
- [ ] PostHog funnel capturing visit→follow→confirmed→digest-open
- [ ] ₹0 spend at launch scale

## 3. Acceptance gates (GATE)

- [ ] $0 verified incl. DB growth projection ≤500MB over 2 years
- [ ] No landmines: records-only product, neutrality audit passed, election-silence-period comms plan noted
- [ ] Ingestion accuracy: 10-record spot audit vs official PDFs per chamber
- [ ] Email deliverability proven (digest reaches Gmail primary, not spam — test)
- [ ] Fits SIX-WEEK

## 4. Data source spec

### Primary sources
| Data | Source | Location |
|---|---|---|
| Questions & answers | Lok Sabha + Rajya Sabha digital library / epar interfaces | `sansad.in`, `eparlib.nic.in`, RS member section |
| Bills status | Official bills pages | `sansad.in` bill tracker sections |
| Attendance (where published) | Session-wise official summaries + ADR reports | parliament bulletins; `adrindia.org` (attributed, dated) |

### Fallback source
Manual weekly curation into YAML during ingest outages — identical downstream shape, clearly flagged provenance ("manually curated").

### Kill-gate condition (GATE)
If official endpoints restructure and parsing fails >2 weeks AND manual fallback isn't sustainable, site freezes at last-good data with banner; ingestion resumes only with a working parser.

### Ingestion contract
- Jobs: daily during session periods (calendar-driven), weekly off-session sweep
- Idempotency: natural keys (question_number + house + date); upserts
- Validation: expected fields present; question text non-empty; member-name resolution via alias table to canonical MP ids
- Drift detection: schema assertions; failure → alert email; no partial commits
- Retention policy: full texts kept 2 years, then summaries only (DB size control)

## 5. Tech stack (agent decides at M1)

| Layer | Options (tradeoffs) | Decision + why |
|---|---|---|
| Framework/render | (a) Astro SSG public pages + server functions for dynamic (b) Next-style SSR app | |
| Database | (a) Supabase Postgres free — 500MB, keep-alive jobs needed (pause risk) (b) Neon free (c) Turso | default lean (a) |
| Auth | (a) Supabase Auth — single vendor (b) Clerk free 50k MAU | default (a) unless org features wanted |
| Email | (a) Brevo 300/day (b) Resend | |
| Jobs | (a) GitHub Actions calendar-aware cron (b) CF Workers cron | |
| Analytics | (a) PostHog free 1M events/mo | roadmap requirement |

Constraints: digest assembly deterministic; unsubscribe instant; DB access least-privilege (anon read via views only).

## 6. System design

### Architecture sketch
```
GitHub Actions (session-aware):
  ingest Q&A + bills --> validate --> upsert Supabase --> tag topics
Friday digest job: for each subscriber assemble their MPs' week
  --> Brevo send --> log digest_run
Public: SSG mp/[slug] ×~800 (LS+RS current), search page reads API view
PostHog JS SDK on public pages (cookieless config)
```

### Components
- `ingest.mjs`: fetchers per chamber + parser registry + validator
- `alias.ts`: member-name → canonical MP resolution (misses land in review queue)
- `topics.ts`: rule-based tagging (agriculture, defence, education…) — keyword lists committed, tunable
- `digest.mjs`: per-subscriber template assembly + Brevo send + log
- Public: `MPProfile` (questions count/list by topic, debate mentions, attendance where published), `Search` (full-text over questions via Postgres tsvector)

### Data model
```sql
mps(id pk, name, house, state, party, term_start, term_end);
questions(id pk, house, number, mp_id fk, qdate, subject, text, answer_text);
bills(id pk, title, intro_date, status, timeline jsonb);
users(id uuid pk, email unique, created_at);
follows(user_id fk, mp_id fk, primary key(user_id, mp_id));
topic_tags(question_id fk, topic text, primary key(question_id, topic));
digest_runs(id, week_of, sent_count, failures);
```

### API surface
| Endpoint | Method | Notes |
|---|---|---|
| `/api/search?q=` | GET | Postgres full-text, paginated |
| `/api/follow` | POST | auth'd; toggle follow |
| `/api/unsub?t=` | GET | tokenized, instant |
| `/api/mps` | GET | cached directory for SPA bits |

### Traffic vs limits
| Metric | Estimate | Limit | Headroom |
|---|---|---|---|
| Visits/session-week | 1–5k | static + light API | fine |
| DB rows/yr | ~200k questions w/ text | 500MB | prune policy keeps ≤40% |
| Emails/session-week | <2k | Brevo 300/day → spread sends or raise cadence plan | watch |
| PostHog events | <50k/mo | 1M | huge |

## 7. Frontend spec

### Route map
| Route | Purpose | SEO target |
|---|---|---|
| `/` | MP search + explainer | "what does my mp do", "lok sabha questions search" |
| `/mp/[slug]` ×~800 | Profiles | "[mp name] parliamentary questions" |
| `/search` | Full-text Q&A | long-tail topic queries |
| `/account` | Follows management (auth'd) | — |

### UI states
- **Empty:** new MP profile pre-first-ingest shows honest "records ingesting" state
- **Loading:** skeletons on search/profile hydration
- **Error:** API errors inline with retry; digest failures logged not user-facing
- **Degraded:** ingest-outage banner with last-updated date

### Design system compliance
design.md tokens; party displayed as text chip only (no party colors anywhere); house badges LS/RS distinct shapes; neutrality template lock: same layout metrics for all profiles.

## 8. Free-tier ledger

| Service | Plan | Hard limit | Expected usage | Headroom | Cliff risk | Notes |
|---|---|---|---|---|---|---|
| Supabase | Free | 500MB DB, 50k MAU, pause after 1wk inactivity | see §6; weekly keep-alive job | OK | MED | runbook for unpausing documented |
| Brevo | Free | 300/day | spikes on digest day — schedule batches Mon–Fri | OK | MED | cap follows/user=10 v1 |
| PostHog | Free | 1M events/mo | <50k | huge | LOW | cookieless mode |
| GitHub Actions | Free | fair use | session-aware runs | fine | LOW | |
| Cloudflare Pages | Free | unlimited req | trivial | huge | LOW | |

Mitigations: follows capped 10/user; digest send spread across weekday; DB retention pruning job quarterly.

## 9. Repo layout & conventions

```
sansad-watch/
├── supabase/{config,migrations/,seed/}
├── jobs/{ingest,digest,keepalive,prune}.mjs
├── src/
│   ├── pages/mp/[slug].astro, search.astro, account.astro
│   ├── lib/{alias,topics,digest-template}.ts
├── docs/runbook-{supabase-pause,email-deliverability}.md
└── README.md
```

PR/milestone; migrations reviewed before apply; secrets in repo env settings only.

## 10. Agent build plan

### M1 — Schema + single-chamber ingest (GATE)
- Scope: migrations applied; one session's LS questions ingested
- Done when: 10-record audit vs official PDFs exact
- Aman verifies: his MP's questions this session appear with correct numbers/dates/text
- Abort: source structure surprises get solved HERE before any UI exists
### M2 — MP profiles + alias resolution
- Scope: profile pages render ingested data; alias table resolves names
- Aman verifies: 20 random questions map to right MP; misses queued visibly
### M3 — Search + topics
- Aman verifies: topical searches return sensible sets; tag spot-check 20 questions
### M4 — Auth + follow flow
- Scope: Supabase Auth wired; follow CRUD
- Aman verifies: signs up, confirms email, follows 3 MPs, rows visible in DB dashboard
### M5 — Rajya Sabha ingest + RS profiles
### M6 — Digest pipeline
- Scope: Friday assembler + Brevo send + unsub
- Aman verifies: receives real digest during live session; every claim links source doc; unsub instant
### M7 — PostHog funnel + ship at session start
- Aman verifies: funnel events firing end-to-end; §3 gates ticked; 5-real-users goal begins

## 11. Edge cases & failure modes

- Duplicate questions (relisted): natural-key upserts
- Member resignation/death mid-term: term_end set, profile archived state
- Unparliamentary expungements: publish record as-is with source links (never edit)
- Digest send partial failure: retry queue + digest_runs logging; never double-send (send-key per user-week)
- DB nearing limits: prune job + ledger alert at 60%
- Election Model Code of Conduct: comms pause plan documented in runbook

## 12. Known pitfalls

- Ratings/productivity scores invite legal+bias wars — structurally impossible here (no score columns)
- Ingest fragility: golden-fixture tests per parser mandatory
- Email spam-foldering kills the loop — authenticate (SPF/DKIM via Brevo custom domain), warm slowly
- Six-week scope creep: committees/private bills excluded v1, fenced in UI copy too
- Party-color instincts — banned by design system

## 13. Security & compliance

- Disclaimers: "Records mirrored from official parliamentary sources. Not affiliated with Parliament of India. Records published as-is."
- Attribution: per-item source links (digital library URLs)
- PII: emails only (double opt-in), instant unsubscribe; follows data private
- Never do: scores, sentiment analysis, campaign partnerships, selling data

## 14. Testing plan

Manual: per-milestone scripts; digest rendering across Gmail/Outlook; neutrality walkthrough comparing 3 parties' profiles side-by-side.
Automated: parser golden fixtures; alias-resolution coverage report; migration tests; digest idempotency test (same week twice → one send).

## 15. Launch & distribution playbook

- Timing: HARD dependency — launch day = first day of a parliament session
- First 100: (1) journalist pitch: "your beat's MPs, followable"; (2) political Twitter: reply with profile links when MPs trend; (3) r/india session-start thread; (4) digest forwards inside political WhatsApp groups = organic loop
- Measurement: PostHog funnel conversion; digest open rate (Brevo stats)

## 16. Post-launch ops

- Session-cycle rhythm: ingest auto; monthly DB-size check; quarterly prune
- Runbooks: supabase unpause, email reputation recovery
- Maintenance: ~3 hrs/month; decommission = graceful archive + data export offer

## 17. Out of scope / v2 & open questions

**Not v1:** committee proceedings, private members' bills deep-tracking, ratings anything, vernacular UI, push notifications.
**v2:** topic subscriptions (not just MP), Hindi digests, debate speech mentions, open data API.
**Open questions:** *(none yet)*

---

*Change log:* `2026-08-23 initial BUILD.md (ox-alpha)`
