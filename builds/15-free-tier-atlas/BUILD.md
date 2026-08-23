# BUILD.md — Free-Tier Atlas

## 0. Agent kickoff prompt

```text
You are the build agent for free-tier-atlas. Read
C:\Users\Aman\Projects\journey\builds\15-free-tier-atlas\BUILD.md fully first.
Aman specs and reviews; you write all code.

Rules: milestone-by-milestone with review gates; review packets for a non-coder;
stack decisions yours at M1 among listed options (record pick + rationale); STOP
and log in section 17 if any GATE fails; free-tier ledger row before any new
service; follow AGENTS.md and design.md. This is the flagship multi-user build #2:
directory + change-tracking + watchlists + community submissions. Trust is the
product: no affiliate links, no sponsored placements, diffs stay factual forever.
The site itself runs entirely on free tiers and documents that publicly — eat your
own dog food.
```

---

## 1. Identity

| Field | Value |
|---|---|
| Name | Free-Tier Atlas |
| Slug | `free-tier-atlas` |
| Catalog ref | `docs/project-ideas.html#i15` |
| Complexity tag | SIX-WEEK |
| Honest time | 4–6 wks part-time |
| Status | NOT STARTED |

Pitch: The IMDb of free tiers — every dev service's $0 limits with cliff warnings ("free until your app succeeds"), plus a public changelog catching quiet pricing changes in the act.

## 2. Goal & success criteria

**Problem.** Indie hackers get burned by silent free-tier changes (pauses, cliffs, invoice surprises). Info lives in unversioned pricing pages. Existing directories are static lists without change tracking.

**Target user.** Indie hackers, students, startups choosing stacks; HN/Reddit "is X still free?" askers.

**Success criteria (Line 2–3 roadmap alignment):**
- [ ] 100 services live with structured tier data, Aman audits 20%
- [ ] Nightly diff job catches a seeded fake change end-to-end within 24h
- [ ] Watchlist email arrives for a real detected change
- [ ] PostHog search-term telemetry informs service backlog
- [ ] ₹0 spend at launch scale

## 3. Acceptance gates (GATE)

- [ ] $0 verified incl. diff-job compute
- [ ] No landmines: factual diffs only, no editorializing in database, no affiliates
- [ ] Auth + submission moderation flow proven (junk gets rejected)
- [ ] Fits SIX-WEEK

## 4. Data source spec

### Primary source
| Field | Value |
|---|---|
| Source name | Vendor pricing pages (per-service URLs in YAML seed) |
| Exact location | e.g., supabase.com/pricing, clerk.com/pricing… recorded per service |
| Access method | Nightly Actions job: fetch → normalize text → hash → diff vs stored |
| Auth setup | None (public pages); polite UA + rate spacing |
| License | Factual limits quoted with link + retrieval date; not wholesale copying |

### Fallback source
Community submissions (moderated queue) when automated extraction fails for a service. Tradeoff: latency, human cost.

### Kill-gate condition (GATE)
If a vendor blocks fetching (403/bot-wall), that service switches to manual-quarterly mode flagged in its record — never bypass bot protections.

### Ingestion contract
- Cron nightly; per-service: GET → strip layout → hash → compare
- Idempotency: content-hash keyed snapshots; identical hash = no-op
- Drift detection: hash change → store diff snapshot → open changelog entry → notify watchers
- Validation: normalized text non-trivial; diff rendered as line-pairs for human confirm before publishing to public changelog (auto-publish allowed for trivial numeric diffs? DECIDE at M3 — default: auto-publish numeric, hold structural)

## 5. Tech stack (agent decides at M1)

| Layer | Options (tradeoffs) | Decision + why |
|---|---|---|
| Framework/render | (a) Astro hybrid SSG+server endpoints | |
| Database | (a) start git-based (services YAML + git history IS the changelog) → migrate Supabase at submission stage (b) Supabase from day one | default lean-start |
| Auth | (a) Supabase Auth (watchlists/submissions) (b) Clerk | |
| Email | Brevo (change alerts, digest) | |
| Jobs | GitHub Actions nightly | |
| Hosting | (a) Cloudflare Pages+Workers — dogfooding story (b) Vercel (ironic cliff risk) | |
| Analytics | PostHog (search terms → backlog) | |

Constraints: public service pages crawlable; JSON API deferred to v2.

## 6. System design

### Architecture sketch
```
Actions nightly:
  for service: fetch pricing URL -> normalize -> hash
    changed? -> snapshot + computed diff -> changelog entry
      -> email watchers (Brevo) -> commit/rebuild
Public:
  /[service] page: tier table, cliff-score badge, history timeline,
    last-verified date
  /changes: chronological feed + RSS
  /submit: moderated intake (auth'd)
```

### Components
- `diff.mjs`: fetch/normalize/hash pipeline + notifier
- `CliffScore`: rubric scoring (pause behavior, overage billing vs shutdown, card-required) — rubric versioned, displayed with score
- `ServicePage`: structured tiers, history timeline, submit-correction link
- `ModerationQueue`: auth'd reviewer UI (Aman role)

### Data model (Supabase stage)
```sql
services(slug pk, name, category, pricing_url, fetch_mode);
snapshots(service fk, hash, content_md, fetched_at);
changes(id, service fk, diff_html, detected_at, status: auto|confirmed);
users(id, email, role);
watchers(user_id, service_id);
submissions(id, user_id, payload jsonb, status: pending|approved|rejected, reason);
```
Pre-Supabase: `data/services/*.yaml` + git history serves snapshots/changes.

### API surface
| Endpoint | Method | Notes |
|---|---|---|
| `/api/services` | GET | directory JSON |
| `/api/watch` | POST | auth'd toggle |
| `/api/submit` | POST | auth'd; rate-limited |

### Traffic vs limits
| Metric | Estimate | Limit | Headroom |
|---|---|---|---|
| Fetches/night | 100 | polite pacing | fine |
| Visits/mo | 10–50k target | CF Pages | huge |
| DB | small | 500MB | huge |
| Emails/day | spike-driven | Brevo 300/day | cap watchers/service=500 |

## 7. Frontend spec

### Route map
| Route | Purpose | SEO target |
|---|---|---|
| `/` | Search + category browse + recent changes | "free tier" head terms |
| `/[service]` ×100 | Service detail | "[service] free tier limits" long tail |
| `/changes` + `/changes/feed.xml` | Changelog + RSS | "free tier changed" discourse |
| `/submit`, `/account` | Community flows | — |

### UI states
- **Empty:** new service pre-first-fetch shows "first check scheduled"
- **Loading:** skeletons on dynamic bits
- **Error:** fetch-failed services show last-good + checked-at honestly
- **Degraded:** manual-mode services labeled "verified quarterly"

### Design system compliance
design.md tokens; cliff-score badges use shape+label (■ low ▲ med ◆ high risk) with rose only for HIGH; diff rendering in mono with +/- glyphs (not color alone).

## 8. Free-tier ledger

| Service | Plan | Hard limit | Expected usage | Headroom | Cliff risk | Notes |
|---|---|---|---|---|---|---|
| Cloudflare Pages/Workers | Free | 100k req/day workers | light | huge | LOW | dogfood documentation page |
| Supabase | Free | 500MB / 50k MAU / pause-after-idle | weekly keep-alive | OK | MED | runbook |
| Brevo | Free | 300/day | alert spikes capped | OK | MED | watcher caps |
| GitHub Actions | Free | fair use | nightly ~30min | fine | LOW | |
| PostHog | Free | 1M events | <20k | huge | LOW | |

Meta-note: this project must publish ITS OWN ledger page — the dogfood proof.

## 9. Repo layout & conventions

```
free-tier-atlas/
├── data/services/*.yaml          # seed records (pre-DB era stays auditable)
├── jobs/diff.mjs
├── supabase/{migrations/,seed/}  # added at submission milestone
├── src/pages/{index,[service],changes,submit,account}.astro
├── src/lib/{normalize,cliffscore,diff-render}.ts
├── docs/dogfood-ledger.md        # our own free-tier usage, public
└── README.md
```

PR/milestone; migrations reviewed; moderation actions logged in-app.

## 10. Agent build plan

### M1 — Schema + 25 hand-verified seeds (GATE)
- Scope: YAML schema + 25 services extracted and confirmed
- Done when: Aman audits all 25 against live pricing pages — zero errors tolerated
- Aman verifies: full 25 audit (this is the quality bar for future automation)
### M2 — Service page template + cliff score
- Aman verifies: challenges scores on 5 known-tricky services (e.g., ones that pause projects); rubric holds up or gets revised HERE
### M3 — Nightly diff pipeline
- Scope: fetch/normalize/hash/diff + changelog entries
- Aman verifies: plants a fake price change on a test fixture URL — detected, diffed, logged within one nightly run
### M4 — Auth + watchlists + alert emails
- Aman verifies: subscribes to a service; seeded change produces a real email with correct diff
### M5 — Scale to 100 services
- Agents extract in batches; Aman samples 20% audit per batch
### M6 — Submissions + moderation queue
- Aman verifies: submits junk (rejected with reason), submits valid correction (approves, appears)
### M7 — Dogfood ledger page + PostHog + Show HN launch kit

## 11. Edge cases & failure modes

- JS-rendered pricing pages invisible to plain fetch: escalate per-service to render-mode only if unavoidable (documented, still polite); else manual mode
- A/B testing on vendor pages causes false-positive churn: require change persistence across 2 consecutive nights before publishing
- Regional price variants: pin region (record which) in fetch config
- Vendor trademark usage: referential use only, names + facts
- Watcher email storms on popular services: digest-batch alerts per service per day max

## 12. Known pitfalls

- Editorializing diffs ("murdered their free tier") breaks trust-neutrality — database stays factual, opinions live in blog posts elsewhere
- Stale directory rot kills value — last-verified UX + failing-loudly pipelines core
- Affiliate creep is existential — refused in writing here
- Building API before data earns trust — deferred v2 deliberately

## 13. Security & compliance

- Disclaimers/attribution: "Limits compiled from vendors' public pricing pages with retrieval dates. Always confirm with the vendor."
- PII: emails (double opt-in), private watchlists
- Rate limiting on submit/auth endpoints; moderation audit trail
- Never do: affiliates, sponsored placements, scraping behind logins, vendoring others' copyrighted page text wholesale (facts + short quotes + links only)

## 14. Testing plan

Manual: per-milestone audits above; RSS reader validation; mobile browse pass.
Automated: normalize golden tests; hash stability tests; diff-render unit tests; endpoint auth tests; Lighthouse budget.

## 15. Launch & distribution playbook

- Timing: launch with a juicy real changelog finding if available ("9 free tiers changed this month")
- First 100: (1) Show HN; (2) r/SideProject + r/webdev + r/LocalLLaMA (AI-provider tiers hot topic); (3) SEO long-tail "[service] free tier" compounds (validated demand exists); (4) newsletters covering dev tools pitched the changelog feed
- Measurement: PostHog search terms → which services users want next; watcher conversion rate

## 16. Post-launch ops

- Nightly job zero-touch; monthly: moderate submissions, review failed fetches
- Maintenance: ~3 hrs/month; decommission = archive + data dump offer (community asset)

## 17. Out of scope / v2 & open questions

**Not v1:** credits/trial programs, public JSON API, sponsored anything, browser extension.
**v2:** API access; per-limit watch granularity; community editing with reputation.
**Open questions:** *(none yet)*

---

*Change log:* `2026-08-23 initial BUILD.md (ox-alpha)`
