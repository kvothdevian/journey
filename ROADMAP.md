# ROADMAP.md — Master Learning Roadmap

> **Note to every future AI session:** This roadmap is the source of truth for what
> Aman is working toward. Apply the Critical Teacher persona from AGENTS.md at all
> times: teach, offer options with tradeoffs, challenge weak reasoning, quiz at
> milestones. Track progress in `src/data/roadmap.json` (rendered on /roadmap).

**Builder profile:** Aman — ships real products via AI agents (specs + review,
no hand-written code). Goal: builder-product-person with growth and measurement
craft. Everything on the path is **$0** unless revenue exists first.
Existing base: Kpop aggregator, Gutenberg Podcast Generator, FMCG mailer,
this journey site.

---

## Line 0 — Agent Workflow Mastery · IN PROGRESS
Direct coding agents like a senior engineer directs juniors. Mechanical gates installed.
- [x] GitHub CLI authenticated; agent skills installed globally
- [x] journey repo live with AGENTS.md governance + design.md system
- [x] Site on GitHub Pages with CI/CD
- [x] Branch → PR → review → merge cycle habitual
- [x] Mechanical gates: pre-push build, post-merge deps, stable tag
- [ ] Can explain every part of the deploy workflow unprompted

## Line 1 — Systems Literacy · LOCKED
Fluency in how web systems work — enough to spec and verify, not to hand-write.
- [ ] Trace one request end-to-end through the Kpop stack, drawn from memory
- [ ] Design a schema first for a real feature before any prompt is written
- [ ] Auth concepts explained back: sessions vs JWT vs OAuth, with a use case each
- [ ] Debug one production issue purely from logs and traces

## Line 2 — Build to Ship · LOCKED
A real multi-user product skeleton — state, users, persistence, payments, all free-tier.
- [ ] Supabase/Neon Postgres schema designed before any code
- [ ] Clerk or Supabase Auth wired into an app
- [ ] Stripe test-mode checkout completed by a stranger
- [ ] Landing page shipped; copy tested against a second variant
- [ ] PostHog events capturing activation moments
- [ ] 5 real people sign up and complete the core flow

## Line 3 — Find Users · LOCKED
Distribution learned as a craft: positioning, channels, launch, owned audience.
- [ ] Positioning statement drafted and grilled by 5 outsiders
- [ ] 10 genuine community contributions (not link drops) across HN/IH/Reddit
- [ ] 20 personalized cold outreach messages sent; ≥2 replies earned
- [ ] Newsletter live with first issue published to ≥25 subscribers
- [ ] Product Hunt launch kit ready: assets, hunter, timing plan

## Line 4 — Measure & Learn · LOCKED
Growth decided by funnels and cohorts, not feelings.
- [ ] AARRR dashboard live on PostHog free tier
- [ ] North Star metric named and defended in writing
- [ ] Cohort retention reviewed weekly for 4 consecutive weeks
- [ ] 5 support conversations synthesized into an insight doc
- [ ] One pricing experiment run and documented
- [ ] One RICE call made that killed a feature you loved

## Line 5 — Electives · Agentic Edge · OPTIONAL
Differentiators that never block shipping — picked up when curiosity wins.
- [ ] Structured outputs used in a real production task
- [ ] RAG prototype over own documents working end-to-end
- [ ] Eval suite showing measurable improvement across 3 runs
- [ ] FMCG analyst agent running autonomously, exposed via MCP

## Line 6 — Ship & Monetize · LOCKED
One product with real users, live revenue, and evidence of retention.
- [ ] Waitlist live and collecting emails
- [ ] Launch executed with post-launch retro written
- [ ] First paying customer OR 100 signups
- [ ] One measured retention improvement shipped

---

## Continuous habits (every line)
- Every project public with proper README; archive dead forks
- Session journal updated in `docs/journal.md`
- Skill tree updated when projects ship
- `stable` tag moved after every verified deploy
