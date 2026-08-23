# BUILD.md — GitHub Wrapped Any Year

## 0. Agent kickoff prompt

```text
You are the build agent for github-wrapped-any-year. Read
C:\Users\Aman\Projects\journey\builds\19-github-wrapped-any-year\BUILD.md fully
first. Aman specs and reviews; you write all code.

Rules: milestone-by-milestone with review gates; review packets for a non-coder;
stack decisions yours at M1 among listed options (record pick + rationale); STOP
and log in section 17 if any GATE fails; free-tier ledger row before any new
service; follow AGENTS.md and design.md. Public API data only — never private-repo
anything. The card design is the product: no code ships past M3 until Aman
approves the visuals explicitly.
```

---

## 1. Identity

| Field | Value |
|---|---|
| Name | GitHub Wrapped Any Year |
| Slug | `github-wrapped-any-year` |
| Catalog ref | `docs/project-ideas.html#i19` |
| Complexity tag | TWO-WEEK |
| Honest time | ~2 wks |
| Status | NOT STARTED |

Pitch: Spotify-Wrapped for any GitHub account, any year, any time — personality cards from public data: night-owl %, streaks, top languages, review karma. Shareable OG-image cards built in.

## 2. Goal & success criteria

**Problem.** GitHub's own recap is annual, own-account only, then gone. People want to peek at anyone's open-source story year-round.

**Target user.** Devs flexing on Twitter/X; OSS maintainers doing retrospectives; tech YouTubers; recruiters.

**Success criteria:**
- [ ] Wrap generated for any public username × any year 2011→now within 10s (cache hit ≤1s)
- [ ] Survives a 5k-lookup Reddit spike inside free limits (load-test documented)
- [ ] ≥50 organic card shares in launch fortnight
- [ ] ₹0 spend

## 3. Acceptance gates (GATE)

- [ ] $0 verified incl. KV/cache math at spike scale
- [ ] No landmines: public data only, GitHub trademark respected (naming!), attribution present
- [ ] Visual approval gate passed (M3)
- [ ] Fits TWO-WEEK

## 4. Data source spec

### Primary source
| Field | Value |
|---|---|
| Source name | GitHub REST/GraphQL public APIs |
| Exact location | `api.github.com` (users, events, repos, contributions via GraphQL) |
| Access method | Server function fetches on miss → compute metrics → cache JSON |
| Auth setup | Phase a: unauthenticated 60 req/hr/IP. Phase b (traffic-driven): GitHub OAuth app (free) → 5k/hr per user session |
| License | Public API terms; attribute GitHub; no trademark-implying naming ("GitHub" referentially) |
| Volume | Per wrap: ~5–15 API calls |

### Fallback source
None needed (API is the platform); degraded mode = queue + "try again" if rate-limited.

### Kill-gate condition (GATE)
If rate-limit economics prove unsustainable pre-OAuth (spike simulation breaches limits without cache hit-rate >95%), OAuth phase becomes mandatory before launch rather than optional.

### Ingestion contract
- On-demand compute + KV cache (24h TTL), key `wrap:{user}:{year}`
- Idempotency: same key deterministic output
- Validation: username exists (404 → friendly not-found state); events pagination capped; metrics bounded sanity checks
- Drift detection: GitHub API deprecations monitored via changelog; scheduled smoke test weekly

## 5. Tech stack (agent decides at M1)

| Layer | Options (tradeoffs) | Decision + why |
|---|---|---|
| Framework/render | (a) Astro SSG shell + CF Pages Functions API | |
| Cache/compute edge | (a) Cloudflare Workers KV — 100k reads/day free (b) Supabase cache table | default (a) |
| Auth (phase b) | (a) raw GitHub OAuth app — thematically perfect (b) Clerk | |
| Card render | (a) client canvas → PNG + Web Share (b) server-rendered OG images per URL (better previews, more compute) | likely both: client download + server OG meta image |
| Hosting | (a) Cloudflare Pages+Functions (b) Vercel hobby (cliff irony noted) | |

Constraints: JS payload lean (share-speed matters); every wrap URL gets proper OG tags so link previews ARE the marketing.

## 6. System design

### Architecture sketch
```
Client -> /api/wrap?user=&year= (Pages Function)
   -> KV hit? return : GitHub API calls (events/repos/profile/contribs)
      -> metrics engine -> snapshot JSON -> KV set 24h
Client renders personality cards -> canvas PNG download/share
OG: /og/[user]/[year] server-generated preview image
```

### Components
- `metrics.ts`: night-owl %, weekend-warrior %, longest streak, busiest month, top languages by repo stars-weighted, PRs opened/merged, reviews authored, issues closed, "polyglot score"
- `CardDeck`: 4–6 slide-style cards (Spotify-wrap grammar)
- `WrapAPI`: orchestration + caching + rate-guard
- `NotFound`/`Private` states

### Data model
KV value:
```jsonc
{ "user":"", "year":2025, "computed_at":"ISO",
  "metrics": { "night_owl_pct":0,"weekend_pct":0,"longest_streak":0,
    "top_languages":[], "prs_merged":0,"reviews":0, ... } }
```

### API surface
| Endpoint | Method | Notes |
|---|---|---|
| `/api/wrap` | GET | user+year; 404 unknown user; 429 with retry-after |
| `/og/[user]/[year]` | GET | PNG for link previews |

### Traffic vs limits
| Metric | Estimate | Limit | Headroom |
|---|---|---|---|
| KV reads/day | spike 100k | 100k/day free | cap-at-limit guardrail page |
| KV writes/day | ≤1k unique wraps | 1k/day | OK; overflow = polite queue |
| GitHub calls | cache-first <5% uncached | 60/hr/IP per-function egress pool | design target >95% hit-rate |

## 7. Frontend spec

### Route map
| Route | Purpose | SEO target |
|---|---|---|
| `/` | Input form + gallery of featured wraps | "github wrapped", "github year review" |
| `/w/[user]/[year]` | Card deck view | long-tail "[dev] github 2024" |

### UI states
- **Empty:** form prefilled with example; featured gallery below
- **Loading:** computing animation (this pause is part of the reveal ritual — make it fun, ≤10s hard cap)
- **Error:** private/suspended/nonexistent user states each worded distinctly; 429 shows countdown + sign-in-with-GitHub upsell
- **Degraded:** cached-stale (>24h) fine silently; KV-down → compute-through with slower path

### Design system compliance
design.md tokens as BASE but this product earns a bolder deck aesthetic within them (paper cards, ink type, saffron/jade/plum rotation); NO blue; watermark bottom corner every card.

## 8. Free-tier ledger

| Service | Plan | Hard limit | Expected usage | Headroom | Cliff risk | Notes |
|---|---|---|---|---|---|---|
| CF Pages+Functions | Free | 100k fn req/day | spike-bound | OK w/ cache-first | MED | load test mandatory |
| Workers KV | Free | 100k read / 1k write per day | see §6 | guarded | MED | write-overflow queue |
| GitHub API | Free | 60/hr/IP unauth; 5k OAuth | cache-first tiny | design-gated | LOW | |
| GitHub OAuth app | Free | — | phase b | — | LOW | |

## 9. Repo layout & conventions

```
github-wrapped/
├── functions/api/wrap.ts, og/[user]/[year].ts
├── src/{pages/index.astro, pages/w/[user]/[year].astro,
│        lib/metrics.ts, components/CardDeck.astro}
├── docs/loadtest-report.md
└── README.md
```

PR/milestone; conventional commits.

## 10. Agent build plan

### M1 — Metrics engine
- Scope: compute all metrics for one hardcoded user/year from live API
- Done when: numbers pass Aman eyeball-check vs profile activity
- Aman verifies: picks torvalds or another known account; sanity-passes each metric
### M2 — API route + KV caching + guards
- Aman verifies: hammer-refresh test documented; quota survives; 429 UX shows countdown
### M3 — CARD DESIGN (VISUAL APPROVAL GATE)
- Scope: full deck aesthetics to production quality
- Done when: Aman approves explicitly, iterating until yes — no wiring before approval
- Aman verifies: cards look genuinely shareable vs his Twitter feed standard
### M4 — Deck page + OG images + share flows
- Aman verifies: link-preview in WhatsApp/Twitter shows OG card; Web Share works mobile
### M5 — Load test + ship
- Scope: simulated 5k lookups; document hit-rate + limit behavior
- Aman verifies: report shows free-tier survival; launch Tuesday (not Friday)

## 11. Edge cases & failure modes

- New users with sparse years: graceful "quiet year" cards that don't mock
- Events API 90-day window limitation for current year: combine sources (contributions GraphQL for counts, events for timing) — document methodology
- Suspended/renamed users mid-cache: TTL bounds staleness
- Timezone assumptions (UTC vs local): label methodology; consistency over false precision
- Impersonation concern: facts-only framing; no editorial captions about persons

## 12. Known pitfalls

- Shipping ugly-but-working: visual gate exists because mediocre cards don't get shared and sharing IS distribution
- Rate-limit death during first viral moment — load test is non-negotiable
- Trademark carelessness ("Official GitHub Recap") invites C&D — naming reviewed
- December myopia: any-year angle is the moat; market it in March too

## 13. Security & compliance

- Disclaimers/attribution: "Built on GitHub's public API. Not affiliated with GitHub, Inc."
- PII: none stored beyond cached public-data snapshots (24h)
- Never do: private-repo data, comparison leaderboards mocking low activity, paid placements

## 14. Testing plan

Manual: per-milestone scripts; multi-user spot audits (5 accounts); mobile share flow.
Automated: metrics unit tests against fixture event sets; API contract tests; cache-behavior tests; Lighthouse budget.

## 15. Launch & distribution playbook

- Timing: soft-launch anytime (any-year moat); December surge bonus; seed by wrapping notable maintainers
- First 100: (1) tweet 20 wrapped cards AT the devs (they retweet); (2) Show HN; (3) r/programming share thread
- Measurement: shared-card referrer loop; wrap-completion funnel

## 16. Post-launch ops

- Weekly smoke test vs API changes; monthly KV usage review
- Maintenance ~2 hrs/month; December on-call posture for spikes
- Archive policy n/a (evergreen utility)

## 17. Out of scope / v2 & open questions

**Not v1:** org/team wraps, private-repo support, video export, leaderboards, other platforms (GitLab).
**v2:** org wraps; GitHub OAuth generous path; story-video export; embeddable badge.
**Open questions:** *(none yet)*

---

*Change log:* `2026-08-23 initial BUILD.md (ox-alpha)`
