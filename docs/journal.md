# Session Journal

> Updated at the end of every session. Newest first.
> Format: date · what was done · why · what was learned · what's next.

---

## 2026-08-23 · Gauntlet loop: atlas fits every screen (builder vs critic)

**Done:**
- Ran a gauntlet loop with roadmap.sh/frontend as the bar.
- Builder round 1: root cause was `repeat(7, minmax(196px,1fr))` needing 1474px
  inside a site capped at 1060px - desktop ALWAYS overflowed. Replaced with
  auto-fit wrap (4+3 columns), deleted snap-pan entirely, compacted chrome.
- Critic round 1: FAIL - needs-footnotes at 9.9px and progress counts at
  10.2px below the 12px legibility floor while carrying real information.
- Builder round 2: bumped both to 0.75rem, roundel to 0.78rem.
- Critic round 2: PASS (width math verified at 1440/1024/768/390; no panning;
  no regressions).

**Learned:**
- The bug was arithmetic, not aesthetics: min column width x 7 > container.
  One line of math beats an hour of visual tweaking.
- A harsh separate critic caught a real defect (tiny load-bearing text) that
  the builder - and I - considered done.

---

## 2026-08-23 · Skill Map v4: Columnar Atlas replaces the constellation

**Done:**
- Researched what makes learning maps approachable: roadmap.sh (364k stars)
  puts TEXT INSIDE boxes in a vertical flow; game skill-tree guides say
  clarity beats cleverness; progress-tracker UX says labels beat numbers.
- Rebuilt /skill-tree/ as the Columnar Atlas: 7 phase columns of named pills,
  left-rail dotted spine, progress counts per phase, prereq footnote chips.
- No canvas, no scaling math, no zoom buttons - responsive via grid
  (>1200px), snap pan (700-1199), stack (<700). Zero JS.

**Learned:**
- The third redesign of this page finally followed the research instead of my
  aesthetic instinct. Radial graphs are for relationships between everything;
  a learning journey is mostly sequential - show it as territory columns.
- Approachable = native-size text you can read without interacting.

---

## 2026-08-23 · The REAL bug: skill-tree shipped without its Layout wrapper

**Done:**
- Live-fetched /skill-tree/ and read the actual document - it started with
  <!DOCTYPE html><div class="web"> ... no <html>, no <head>, NO STYLESHEET.
- Root cause: when I rewrote the page in v2, my new .astro file never imported
  or wrapped content in Layout.astro, so Astro emitted a bare fragment.
- Fix: import + wrap in <Layout title="Skill Tree ...">. Build now emits full
  document with nav + stylesheet link.
- Lesson logged: every prior "verified live" check was substring-based and
  could pass on a headless fragment. New rule: always assert document skeleton
  (<html>, stylesheet href) before feature checks.

**Learned:**
- A page can contain every correct piece and still be broken if it ships
  without its container. Verify structure first, features second.

---

## 2026-08-22 · Skill web v3: numbered nodes + external key

**Done:**
- Deleted all 44 floating labels and the collision-resolution pass entirely.
- Nodes now carry numbers inside them (r15 ink dot + status ring + mono number);
  hover tooltip shows name + status.
- Station Index below the map lists every numbered skill per phase at full size -
  readable at any zoom, screen-reader friendly.
- design.md contract updated: floating graph labels forbidden; numbered-node +
  external-key is the pattern for dense graphs.

**Learned:**
- Third strike on this page taught the real lesson: dense graphs stay readable
  by moving text OUT of the canvas, not by fighting collisions inside it.
- Audit what a user SEES (rendered size, contrast), not just that elements exist.

---

## 2026-08-22 · Follow-up: constellation label collisions resolved

**Done:**
- Live-page audit script measured 4 overlapping label pairs among 44.
- Added deterministic collision-resolution pass: labels push downward until
  every 148x36 box clears; clamped to canvas.
- Simplified rendering to uniform below-node labels; removed above/below
  alternation that caused the collisions in the first place.

**Learned:**
- String-surgery on code needs its surrounding braces verified - one swallowed
  closing brace broke the build; reading the damaged region before re-fixing
  found it in seconds.

---

## 2026-08-22 · Fix: radial web clipping (audit repair)

**Done:**
- Audited /skill-tree after Aman flagged it. Confirmed breakage with measured
  evidence: node coordinates spanned -140..1681 x, -140..1711 y against a
  hardcoded 1400x1300 canvas - a third of the web was clipped.
- Repair: geometry now computes in unit space around origin, measures its own
  bounding box (incl. root roundel + label margins), and derives canvas W/H from
  that. Script auto-fits scale to frame width on load and resize.

**Learned:**
- Never declare canvas sizes from constants when layout math is dynamic -
  derive extents from the data. And audit rendered output ranges, not just
  element counts; my earlier string checks passed while the page was broken.

---

## 2026-08-22 · Content v2 (researched) + radial skill web + kanban roadmap

**Done:**
- Researched PM roadmaps (roadmap.sh/Coursera/course-careers), indie-hacker
  stacks (IH/Ahrefs/whatpeopleuse), growth frameworks (AARRR/Bullseye) before
  touching files.
- skills.json v2: 7 lines - Find Users and Measure & Learn added as full phases;
  agentic compressed to a 3-node electives line per Aman; SQL basics added;
  every node names its $0 resource/tool.
- roadmap.json v2 + ROADMAP.md: measurable checkpoints ("20 personalized outreach
  messages; >=2 replies earned", "AARRR dashboard live on PostHog").
- Skill tree rebuilt as radial constellation: root at center, spiral arms per
  phase, cross-phase prereq chords, zoom controls, accessible details key.
- Roadmap page rebuilt as status kanban (Done / In Transit / Not Yet Built)
  with sequence ribbon so order survives the board.
- design.md identity refreshed: dropped train branding, kept palette/typography/
  grammar; constellation + kanban contracts documented.

**Learned:**
- Aman's instinct was right: the metro map optimized for MY aesthetic instead of
  his readability. Radial web + kanban serve comprehension first, style second -
  and still look like the same site because tokens never changed.

---

## 2026-08-22 · Project-page contract: future-proofing the format

**Done:**
- docs/project-pages.md: the contract for adding any future project page
  (schema reference, flow grammar rules, order renumbering, voice rules,
  detailed-log requirement).
- docs/templates/project-page.template.json: copy-fill-rename skeleton.
- Glob guards on all three pages - underscore-prefixed JSON files never render.
- Defensive [slug].astro: missing flow/learned/decisions render gracefully
  instead of crashing the build.

**Learned:**
- Consistency is a system property, not a habit: contract doc + template +
  guards make the format survive future sessions better than any reminder.

---

## 2026-08-22 · Flowchart v4: faithful rebuild of the original chart grammar

**Done:**
- Replaced metro-route diagram with Aman's PDF grammar: tinted stage containers,
  boxed steps (title + subtitle), plain arrows, saffron pivot nodes at stage
  boundaries ("Git Commit & Push", "Process Script Turns"). All four projects
  migrated; via/number/curve decorations deleted.

**Learned:**
- When someone shows you a reference, replicate its GRAMMAR first and theme it
  second - I had it inverted twice. Simple boxes-and-arrows beat clever
  stations-on-rails because everyone already knows how to read them.

---

## 2026-08-22 · Git gates + stable pointer (B+D)

**Done:**
- .githooks/pre-push: production build gates every push - red builds cannot
  reach GitHub. Live-fired on its first push and passed.
- .githooks/post-merge: npm ci after every pull - lockfile drift class of bugs
  eliminated. Also live-fired on first pull.
- Repo-local config: pull.rebase, fetch.prune, push.autoSetupRemote,
  core.hooksPath=.githooks.
- stable tag created at last verified deploy and moved forward after this
  session's deploy verified green. Rollback recipe documented in AGENTS.md.

**Learned:**
- Gates beat discipline: rules written down get skipped by the very agent who
  wrote them; hooks that exit 1 cannot be skipped at all.
- A moved marker (stable tag) turns rollback from archaeology into one command.

---

## 2026-08-22 · design.md system + infographic flows + unified ordering

**Done:**
- Authored `design.md` per Google's DESIGN.md pattern: identity/principles,
  full token tables, component contracts, do/don'ts, diagram rules (§5),
  and a review log (§6). AGENTS.md now binds all UI work to it.
- Applied §6 quick wins: muted text darkened to #5F5648 (AA contrast).
- Installed `diagram-design` skill; rebuilt FlowDiagram as an infographic:
  descriptive title, stated reading convention, lane markers (○◇▢ shapes pair
  with color for grayscale safety), numbered nodes on a spine rail, SVG arrow
  hand-offs with verb labels (`via` fields), legend footer.
- Unified project ordering: explicit `order` field (journey 1 → fmcg 4); home
  and /projects now sort identically; hardcoded This-Site card removed.

**Learned:**
- My own edit duplicated `routeColors` across frontmatter blocks — esbuild caught
  it instantly. Symbol errors are the cheap kind; silent glob failures are the expensive kind.

**Next:** Aman reviews infographics vs PDF charts; then Phase 0 quiz.

---

## 2026-08-22 · Case studies v2 — PDF-driven depth + /projects fix

**Done:**
- Extracted both uploaded PDFs with pypdf after installing it (model can't ingest
  PDFs natively). Discovered Podcastmaker = "Vibe Project 2: Gutenberg Essay
  Podcast Generator"; Kpop = "Vibe Project 1" with full pivot story.
- Fixed the empty /projects page: my v3 rewrite used "../data/..." from
  src/pages/projects/ — one level short. Vite's glob returns {} silently on
  no-match instead of erroring, so nothing rendered. Correct path + retitled.
- New data-driven FlowDiagram component (lanes → numbered steps ↓ arrows) styled
  to theme; every project now has a flow field replicating the PDF charts.
- Case study layout restructured: Stack → Problem → How it works (diagram) →
  Decisions → What I learned → Outcome.
- Enriched Kpop + Podcastmaker with PDF detail: mirror fallbacks, pronunciation
  map, round-robin LLM rotation, interruption-overlap mixing, pivot story,
  API-key loss lesson. FMCG: archived status, Phase 3 refs removed.

**Learned:**
- Vite import.meta.glob fails SILENTLY on bad paths — an empty object, not an
  error. Silent-failure tools demand explicit output verification.
- pypdf + sys.stdout.reconfigure(encoding="utf-8") beats Windows cp1252 crashes;
  same encoding discipline as PS Get-Content earlier.

**Next:** Aman reviews case studies vs original PDFs (esp. flowchart fidelity).

---

---

## 2026-08-22 · Mobile pass + copy fixes

**Done:**
- Learnings tab removed from nav; /learnings page dropped (data file kept for later)
- Wordmark weight mismatch fixed: Noto Devanagari 900 + .deva span (1.08em optical
  compensation) — अ now holds its own against bold Archivo
- Hero rewritten: "I'm Aman — exploring how this AI thing works and whether it can
  cure my boredom..." + LinkedIn button beside GitHub
- Railway jargon removed from home copy (View projects / Projects / Currently
  learning / Milestones); visuals unchanged
- Mobile pass: 38px nav tap targets, board-strip wraps, CTAs flex-fill under 640px,
  hover-lift suppressed on touch devices, map pan affordance hint +
  overscroll-behavior-x containment, grid minmax(300px→100%) guard for ≤360px

**Learned:**
- CSS minifiers rewrite max-width queries into range syntax (width<=640px) —
  don't string-match built CSS too literally when verifying.

**Next:** more design iteration per Aman's review; then Phase 0 quiz.

---

## 2026-08-22 · Post-mortem + Transit Map redesign (v3)

**Done:**
- Diagnosed v2's broken home page: absolutely-positioned hero glyph painted OVER
  static content (CSS paint order), color-mix() browser risk, raw badge slugs.
- Full redesign to "Transit Map": paper theme, metro-map skill tree
  (trunks + stations + interchanges + terminus roundel), project route cards,
  ticket-style learnings, Archivo display type. Zero blue, zero dark-default.
- Rewrote every project's lessons as structured major points (tried / broke),
  first-person about MY process; detailed logs moved to docs/project-logs/.
- Hardening: .nvmrc + engines.node=24, Pipeline Ritual section in AGENTS.md,
  color-mix eliminated, glyph layering fixed at the root.

**Why:** v2 failed three user tests: looked broken, lessons read like generic
engineering tips instead of my learning, and the design was an AI cliché
(dark bg + one accent). This version is grounded in a transit-map concept
instead of portfolio-template conventions.

**Learned:**
- Positioned elements paint above static content regardless of DOM order —
  decorative absolute elements need explicit z-index layering.
- Screenshot-verifying one viewport is not verification; check paint order
  assumptions and multiple widths before calling UI done.

**Next:** verify live deploy; then Phase 0 checkpoint quiz closes out.

---

## 2026-08-22 · Skills wiring fix + "Ink & Saffron" redesign (superseded by v3)

**Done:**
- Fixed skill discovery permanently: created global `~/.config/opencode/opencode.json`
  pointing `skills.paths` at `~/.agents/skills`; documented everything in `docs/skills.md`.
  Root cause of "skills not visible": opencode reads config only at startup — skills
  installed mid-session need a restart.
- Full redesign ("Ink & Saffron"): warm espresso palette (zero blue), Bricolage
  Grotesque display + Instrument Sans body + JetBrains Mono data type,
  Noto Sans Devanagari so the wordmark renders as one unified style.
- Home rebuilt portfolio-first: hero with giant outlined अ watermark, one-line stat
  strip, Selected Work cards, learning chips, dateless numbered milestones.
- Skill tree rewritten as a real tree: root glyph node → 30 curved SVG branches
  into phase columns; solid = learned, glowing = active, dashed+dim = locked.

**Learned:**
- PowerShell `$home` is a reserved automatic variable — can't assign to it.
- PS 5.1's Get-Content defaults to legacy encoding: always read UTF-8 files
  explicitly or Devanagari looks like mojibake in tests that are actually fine.

**Next:** quiz answers from previous session still pending; Phase 0 checkpoint
"explain every part of the deploy workflow" closes next session.

---

**Done:**
- Built all 5 pages from JSON data: home/timeline, projects (+4 case studies),
  skill tree (6 phases, ~30 nodes), roadmap (6 phase checklists), learnings
- Wired CI/CD: `.github/workflows/deploy.yml` → GitHub Actions → Pages
- Created public repo https://github.com/kvothdevian/journey, pushed, site LIVE:
  **https://kvothdevian.github.io/journey/**
- Debugged a real production failure end-to-end (see learnings)

**Why:** Phase 0 checkpoint "journey site live on GitHub Pages" — now complete.

**Learned (the debugging story):**
1. First deploy failed: build job ✅, deploy job ❌ with zero steps executed.
2. Deployment status showed `waiting` → `failure` with no description.
3. Root cause chain: created repo → pushed branch `master` → renamed to `main`
   → Pages environment had auto-created a *custom branch policy* allowing only
   `master`, so deployments from `main` were rejected before any step ran.
4. Fix: added `main` via the deployment-branch-policies API → rerun → success.

**Next:** First branch → PR → code-review skill → merge cycle (next feature).
Quiz on how the deploy pipeline works (per Critical Teacher persona).

---

## 2026-08-21 · Repo birth & governance setup

**Done:**
- Installed 8 skills globally for opencode: `teach`, `grill-me`, `to-spec`,
  `code-review`, `systematic-debugging`, `tdd`, `using-git-worktrees`, `frontend-design`
  (via `npx skills add <repo> --skill <name> --agent opencode --global`)
- Created workspace root `C:\Users\Aman\Projects\` — all future project repos live here
- Initialized this repo, scaffolded Astro (minimal template), installed deps
- Wrote governance docs: AGENTS.md (Critical Teacher persona + workflow rules),
  ROADMAP.md (master plan), README.md

**Why:** The site must be both portfolio and revision material; governance files make
every future AI session follow the same teaching/discipline rules without re-explaining.

**Learned:**
- skills.sh CLI syntax and that mattpocock's `to-prd` skill was renamed to `to-spec`
- Skills install to `C:\Users\Aman\.agents\skills\` and are picked up by OpenCode globally
- `gh auth status` fails with stale PATH after fresh install — use full path or restart shell

**Next:** Build data schemas + pages, wire up GitHub Actions deploy, push, go live.
