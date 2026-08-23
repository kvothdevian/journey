# BUILD.md — Small Savings Yield Board

## 0. Agent kickoff prompt

```text
You are the build agent for small-savings-yield-board. Read
C:\Users\Aman\Projects\journey\builds\07-small-savings-yield-board\BUILD.md fully
first. Aman specs and reviews; you write all code.

Rules: milestone-by-milestone with review gates; review packets for a non-coder;
stack decisions yours at M1 among listed options (record pick + rationale); STOP
and log in section 17 if any GATE fails; free-tier ledger row before any new
service; follow AGENTS.md and design.md. Rates are facts: every published rate
carries quarter + source link. No advice language anywhere.
```

---

## 1. Identity

| Field | Value |
|---|---|
| Name | Small Savings Yield Board |
| Slug | `small-savings-yield-board` |
| Catalog ref | `docs/project-ideas.html#i07` |
| Complexity tag | TWO-WEEK |
| Honest time | 1.5–2 wks |
| Status | NOT STARTED |

Pitch: PPF, SSY, NSC, SCSS, KVP and post-office rates vs top bank FDs vs inflation — one always-current board with 15 years of history and real-yield math nobody else computes.

## 2. Goal & success criteria

**Problem.** Small-savings rates revise quarterly via MoF press note; media echoes them (often wrongly) within days and goes stale. Savers need one canonical current board with history.

**Target user.** Salaried savers, retirees (SCSS), SSY parents; r/IndiaInvestments wiki-linkers.

**Success criteria:**
- [ ] Current-quarter board correct against PIB release on 3 consecutive quarterly revisions
- [ ] Email digest double-opt-in flow works end-to-end (Aman subscribes himself)
- [ ] 100 visits in first revision-week push
- [ ] ₹0 spend

## 3. Acceptance gates (GATE)

- [ ] $0 verified
- [ ] No landmines: pure data, no recommendations; consent-based email only
- [ ] Historical backfill anchored to PIB archive
- [ ] Digest pipeline proven with simulated rate change
- [ ] Fits TWO-WEEK

## 4. Data source spec

### Primary sources
| Data | Source | Location |
|---|---|---|
| Small-savings rates | MoF quarterly press notes | `pib.gov.in` release search "small savings rates" (authoritative XLSX/PDF annexes) |
| Bank FD reference series | RBI DBR: term-deposit rates of SCBs | `rbi.org.in` DBR publications |
| CPI | WB CPI API (reuse idea #02 pipeline) | `api.worldbank.org` |

### Fallback source
NSI (National Savings Institute) website tables; manual YAML entry with `verified_on`. Tradeoff: slower, human-dependent.

### Kill-gate condition (GATE)
If PIB parsing proves unreliable for a quarter's release, ingest manually via YAML within 48h — the cron alerts, humans confirm; never publish unparsed guesses.

### Ingestion contract
- Jobs: (a) quarterly PIB fetch around revision dates (Apr 1 / Jul 1 / Oct 1 / Jan 1 windows, checked daily in-window) (b) weekly RBI DBR + CPI fetch
- Idempotency: (instrument, quarter) natural key upsert
- Drift detection: unexpected rate jump (>200bps) requires explicit confirmation flag in commit message
- Validation: instrument enum; rate bounds (0–10%); quarter format

## 5. Tech stack (agent decides at M1)

| Layer | Options (tradeoffs) | Decision + why |
|---|---|---|
| Framework/render | (a) Astro SSG + client interactivity | |
| Data store | (a) Supabase Postgres free (rates + subscribers) (b) static JSON + Buttondown-style external list manager | |
| Email | (a) Brevo 300/day free (b) Resend free tier | |
| Jobs | (a) GitHub Actions | |
| Hosting | (a) Cloudflare Pages (b) GitHub Pages | |

Constraints: digest assembly server-side via scheduled job reading DB; unsubscribe one-click mandatory.

## 6. System design

### Architecture sketch
```
Actions cron:
  daily-in-window: fetch PIB search/results -> parse rates -> diff
    -> changed? commit rates.json + mark digest-dirty
  weekly: RBI DBR + CPI -> fd.json/cpi.json
Build: SSG board reads JSONs; real yield = rate - cpi(yoy)
Digest job (on dirty): assemble email -> Brevo send -> clear flag
Supabase: subscribers(email, confirmed_at, unsub_token)
```

### Components
- Rate ingestion + history chart per instrument (since 2010)
- Board table: instrument / current rate / real yield / QoQ delta / source link
- Instrument detail sections: historical chart + FAQ schema
- Subscribe flow: double opt-in, tokenized unsubscribe

### Data model
```sql
rates(instrument text, quarter text, rate numeric, source_url, verified_on, primary key(instrument,quarter));
subscribers(id uuid pk, email unique, confirmed_at, unsub_token, created_at);
digest_log(id, quarter, sent_at, count)
```

### API surface
| Endpoint | Method | Notes |
|---|---|---|
| `/subscribe` (form action / function) | POST | email → confirmation mail |
| `/confirm?t=` | GET | sets confirmed_at |
| `/unsub?t=` | GET | deletes row |

### Traffic vs limits
| Metric | Estimate | Limit | Headroom |
|---|---|---|---|
| Visits/revision-week | 2k | static | unlimited |
| Emails/quarter | <500 | Brevo 300/day | fine |
| Supabase DB | <10MB | 500MB | huge |

## 7. Frontend spec

### Route map
| Route | Purpose | SEO target |
|---|---|---|
| `/` | The board | "ppf interest rate", "small savings rates [quarter]" |
| `/[instrument]` ×8 | History + details | "scss interest rate history" etc. |
| `/methodology` | Real-yield math explained | — |

### UI states
- **Empty:** n/a static
- **Loading:** instant
- **Error:** subscribe form inline validation + provider-error fallback message
- **Degraded:** stale banner if current quarter missing >7 days past revision window

### Design system compliance
design.md tokens; delta arrows ▲▼ with color+glyph; real-yield column highlighted saffron when negative (warning shape ◆ prefix).

## 8. Free-tier ledger

| Service | Plan | Hard limit | Expected usage | Headroom | Cliff risk | Notes |
|---|---|---|---|---|---|---|
| Supabase | Free | 500MB DB, 50k MAU, projects PAUSE after 1wk inactivity | <10MB; weekly cron keeps active | OK | MED — pause risk mitigated by weekly jobs touching DB | monitor |
| Brevo | Free | 300 emails/day | <500/quarter | huge | LOW | |
| Cloudflare Pages | Free | 500 builds/mo | ~40 | huge | LOW | |

Cliff note: Supabase free-tier pausing after inactivity — weekly cron doubles as keep-alive; document recovery-from-pause runbook.

## 9. Repo layout & conventions

Standard Astro + `supabase/migrations/`, `jobs/{pib,fdb,cpi,digest}.mjs`, `src/data/*.json`, `docs/runbook-supabase-pause.md`.

## 10. Agent build plan

### M1 — Historical backfill (GATE)
- Scope: rates 2010→now per instrument from PIB archive
- Done when: last 4 quarters match news-reported rates exactly
- Aman verifies: 3 random (instrument, quarter) pairs vs archived press notes
### M2 — Board + real-yield math
- Aman verifies: hand-computes one real-yield cell (rate − CPI YoY)
### M3 — Instrument pages + FAQ schema
### M4 — Supabase + subscribe flow
- Aman verifies: subscribes own email → confirmation → confirmed row; unsubscribe removes
### M5 — Digest pipeline + simulated change
- Scope: force fake rate change end-to-end → digest received
- Aman verifies: email renders, links correct, one-click unsub works from the email itself
### M6 — Ship timed to next revision week

## 11. Edge cases & failure modes

- Mid-quarter special revisions (historically happened): parser treats any in-quarter change as new event + changelog entry
- Instruments renamed/discontinued: status field, charts stop at discontinuation honestly
- CPI lag: real-yield column shows "as of [month]" explicitly
- Supabase paused project: runbook doc; weekly keep-alive job
- Duplicate subscriber emails: unique constraint + friendly merge message

## 12. Known pitfalls

- News sites misreport rates yearly — being right beats being first; cite PIB always
- Advice creep ("PPF is best for…") — banned
- Email list without double opt-in = deliverability death
- Revision-date drift (announcements slip days) — window scanning handles it

## 13. Security & compliance

- Disclaimers: "Rates as notified by Ministry of Finance. Not investment advice."
- PII: email only, double opt-in, one-click unsubscribe, no sharing ever
- Never do: recommendations, affiliate FD leads, selling the list

## 14. Testing plan

Manual: per-milestone verifications; digest render in Gmail/Outlook/proton.
Automated: rate bounds + enum validation; parser golden fixtures; link checker; Supabase migration tests.

## 15. Launch & distribution playbook

- Timing: HARD dependency — ship the week BEFORE next quarterly revision
- First 100: (1) reply to finance Twitter's revision-day threads with board link; (2) r/IndiaInvestments monthly rates discussion; (3) ask wiki maintainers to link as canonical reference
- Measurement: revision-week traffic spikes; subscriber growth per cycle

## 16. Post-launch ops

- Quarterly: confirm auto-update worked; annual parser review
- Monitoring: cron failure emails; stale-banner telemetry via build logs
- Maintenance: ~30 min/quarter

## 17. Out of scope / v2 & open questions

**Not v1:** calculators beyond rate display, state co-op rates, accounts/preferences, WhatsApp/SMS alerts.
**v2:** scraped top-bank FD pages for freshness; per-subscriber instrument selection.
**Open questions:** *(none yet)*

---

*Change log:* `2026-08-23 initial BUILD.md (ox-alpha)`
