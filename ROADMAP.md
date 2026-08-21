# ROADMAP.md — Master Learning Roadmap

> **Note to every future AI session:** This roadmap is the source of truth for what
> Aman is working toward. Apply the Critical Teacher persona from AGENTS.md at all
> times: teach, offer options with tradeoffs, challenge weak reasoning, quiz at
> milestones. Track progress in `src/data/roadmap.json` (rendered on /roadmap).

**Builder profile:** Aman — beginner-to-intermediate, AI-assisted builds only
(specs + review, no hand-writing code). Goal: builder-product-person shipping his
own products. Existing base: Kpop aggregator (RSS → LLM → Next.js → Vercel),
Podcastmaker (Python TTS pipeline), FMCG scripts.

---

## Phase 0 — Agent Workflow Mastery ✅ IN PROGRESS
Learn to direct coding agents like a senior engineer directs juniors.
- [x] GitHub CLI authenticated, skills installed
- [x] `journey` repo created with AGENTS.md governance
- [ ] Journey site live on GitHub Pages with CI/CD  ← current milestone
- [ ] First full branch → PR → code-review skill → merge cycle completed
- [ ] Can explain every part of the deploy workflow

## Phase 1 — Systems Literacy (read, don't write)
- [ ] HTTP/REST/JSON fluency — can trace a request through Kpop's stack
- [ ] Data modeling basics — entities, relations, why schema-first
- [ ] Auth concepts — sessions vs JWT vs OAuth
- [ ] Debug one production bug purely from logs
- [ ] Checkpoint: draw own project's architecture from memory

## Phase 2 — Full Product Stack
One real multi-user product skeleton (the layer no existing project has).
- [ ] Postgres via Supabase/Neon — schema design first
- [ ] Auth (Clerk or NextAuth)
- [ ] Stripe test-mode checkout
- [ ] Analytics (PostHog free tier)
- [ ] Checkpoint: deployed app where 5 real people sign up and use core flows

## Phase 3 — Agentic Engineering
From "call an LLM" to real agents. Vehicle: rebuild FMCG as autonomous analyst.
- [ ] Tool/function calling, structured outputs
- [ ] RAG: embeddings + vector DB
- [ ] MCP server exposure
- [ ] Orchestration (LangGraph or OpenAI Agents SDK)
- [ ] Evals — measurable output quality improving over ≥3 iterations
- [ ] Checkpoint: defend why each pipeline step should/shouldn't be an agent

## Phase 4 — Product Practice (parallel track, ongoing)
- [ ] 5+ user interviews on a shipped thing
- [ ] One full PRD that drove a shipped feature
- [ ] Weekly build-in-public post habit
- [ ] Metrics-driven pivot decision, articulated in writing

## Phase 5 — Capstone: Ship & Monetize
- [ ] Real users → waitlist → launch
- [ ] Stripe live payments
- [ ] Checkpoint: first paying customer OR 100 signups

---

## Continuous habits (every phase)
- Every project public with proper README; archive dead forks
- Session journal updated in `docs/journal.md`
- Skill tree updated when projects ship
