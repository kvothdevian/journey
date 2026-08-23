# design.md — अ Man Learns Things

> Single source of visual truth. Every AI session doing UI work in ANY project of
> mine should read this file first and conform. Structure follows Google's
> DESIGN.md pattern: identity → tokens → components → rules → review notes.

## 1. Identity

- **Concept:** Paper & Ink atlas — a learning constellation on warm paper:
  ink structure, saturated phase colors marking lines of growth,
  boxed flows for how things work.
- **Voice:** honest, first-person, progress-over-polish. Plain verbs. No hype.
- **Audience:** recruiters/collaborators (portfolio) + Aman (revision deck).

### Principles
1. **Paper first.** Light warm surfaces; ink carries structure, not fills.
2. **Color routes, never decorates.** Saturated colors mark *lines/phases*;
   they are information, not garnish.
3. **Shape + label over color alone** (~8% of men are colorblind; grayscale must work).
4. **Diagrams are diagrams:** boxes, arrows, containers and nodes carry meaning;
   thematic cosplay stays out. Playful vocabulary may live inside dedicated
   visualizations only — never in navigation or copy.
5. **Zero blue.** No blue hues anywhere in any state.

## 2. Tokens

### Surfaces
| Token | Value | Use |
|---|---|---|
| `--paper` | `#F6F1E7` | page background |
| `--paper-raised` | `#FFFDF7` | cards, tickets, station nodes |
| `--ink` | `#201B14` | text, borders, primary buttons |
| `--muted` | `#6F6455` | secondary text (≥4.5:1 on paper) |
| `--line` | `#E4DAC8` | hairline dividers |
| `--line-strong` | `#CBBFA9` | dashed rules, ghost borders |

### Route lines (phase palette)
| Token | Hex | Phase |
|---|---|---|
| `--l0` | `#E8890C` saffron | 0 Agent Workflow |
| `--l1` | `#D9573F` coral | 1 Systems Literacy |
| `--l2` | `#7A8C3F` olive | 2 Full Product Stack |
| `--l3` | `#1F9D6E` jade | 3 Agentic Engineering |
| `--l4` | `#8E5BA6` plum | 4 Product Practice |
| `--l5` | `#C2455A` rose | 5 Ship & Monetize |

Status colors reuse route colors: live/learned = `--l3`, learning/in-progress =
`--l0`, working-prototype/broke = `--l1`, archived/locked = `--muted`.
Never introduce new hues; never use red/green as the only distinction (pair with shape/label).

### Typography
| Role | Face | Weight/Notes |
|---|---|---|
| Display | Archivo Variable (`font-stretch: 110%`) | 800–900, tight tracking (-0.01em) |
| Devanagari glyph | Noto Sans Devanagari **900** via `.deva` span | `font-size: 1.08em` optical fix — ALWAYS wrap अ in `.deva` |
| Body | Instrument Sans Variable | 400–600 |
| Data/labels | JetBrains Mono | 400/700, lowercase nav, uppercase plates |

Scale: h1 clamp(2rem→2.9rem) · h2 1.35rem · h3 1.12rem · body 16.5px/1.65 ·
mono-small 0.72–0.85rem. Line-height ≥ 1.55 for body.

### Space & shape
- Radius scale: 999px (pills) · 12–14px (cards/shells) · 8–10px (buttons/steps)
- Spacing: 4px base rhythm; section gap `3rem` top; card padding ~1.15–1.4rem
- Elevation (offset-print shadows, ink at low alpha):
  - sm `3px 3px 0 var(--line-strong)` (buttons rest)
  - md `5px 5px 0 rgba(32,27,20,.9)` (cards hover)
  - lg `6px 6px 0 rgba(32,27,20,.12)` (large shells at rest)

## 3. Components (contracts)

- **work-card** — project tile. Top border 6px route-color OR left border variant;
  route-plate mono badge; hover lifts -3/-4px with md shadow. Don't stack two
  accent borders; don't put body text in route colors.
- **badge** — status pill, mono uppercase, 1.5px currentColor ring, dot prefix.
  Status→class map is fixed (live/learning/working-prototype/archived/locked).
- **chip** — neutral fact pill (skills, tags); ink border, paper-raised bg.
- **btn-primary / btn-ghost** — 2px ink border, radius 8px; hover = translate(-2,-2)+shadow.
  One primary per view.
- **FlowDiagram** — boxed-step pipeline chart. Rules below in §5.
- **Skill map (Columnar Atlas)** — seven phase columns L0→L6; every skill is a
  named DOM pill at native size (no canvas, no scaling, no zoom controls).
  Left-rail dotted spine per column; status = jade fill / saffron pulse / hollow.
  Cross-phase prerequisites are footnote chips (`needs: X`), never drawn chords.
  ≥1200px all columns · 700–1199 horizontal snap pan · <700 stacked.
- **Roadmap kanban** — Done / In Transit / Not Yet Built columns; cards carry L{n}
  plates so sequence survives; sequence ribbon above the board.
- **ticket** — learning entry: perforated left rail + अ mark; one lesson per ticket.
- **roundel** — logo lockup: ink ring + bar + white अ. Never recolor.

## 4. Do / Don't

DO: semantic HTML · visible `:focus-visible` outlines (3px ink) · tap targets ≥38px ·
`prefers-reduced-motion` kills transforms/transitions · mobile ≤640px single-column flows.

DON'T: blue anything · centered-text walls · more than one primary CTA per view ·
metaphor words outside the skill tree · decorative absolutely-positioned elements
without explicit z-index layering (v2 regression) · raw machine slugs in UI.

## 5. Diagram rules (from diagram-design skill)

Grammar: **tinted stage containers** (route color at ~8% alpha + matching border)
each holding a horizontal chain of **boxed steps** — bold title + optional mono
subtitle — connected by plain `→`. Stage label sits inside its container,
bottom-center. Stage boundaries connect through a single vertical arrow passing
a **saffron pivot node** that names the hand-off ("Git Commit & Push").
Numbers on steps are forbidden (order = position). One pivot per boundary.
Complementary text never repeats what nodes say. Mobile: chains stack vertically,
arrows rotate to ↓.

## 6. Review log (findings while auditing this theme)

| Finding | Severity | Action |
|---|---|---|
| Muted text 4.3:1 on paper — below AA at small sizes | High | darkened to `#6F6455`→`#5F5648`; re-check future grays |
| Ad-hoc spacing values across sections | Medium | adopt 4px rhythm for new work; legacy tolerated |
| Two competing shadow styles pre-dated tokens | Low | unified into elevation scale above |
| No per-component focus styles beyond global outline | Low | global 3px ink outline acceptable; revisit if custom controls added |
| Theme pivot: dropped train metaphor per Aman - kept palette/typography/grammar; added constellation + kanban contracts | Low | done this release |
| Constellation labels unreadable at fit-to-width zoom | High | replaced floating labels with numbered nodes + external key; floating graph labels now forbidden |
| Constellation cold and indirect even when geometrically clean | High | replaced with Columnar Atlas: named pills in 7 phase columns; research-backed (roadmap.sh pattern: text inside boxes, vertical flow) |
