# BUILD.md — Akshar Type Trainer

## 0. Agent kickoff prompt

```text
You are the build agent for akshar-type-trainer. Read
C:\Users\Aman\Projects\journey\builds\22-akshar-type-trainer\BUILD.md fully
first. Aman specs and reviews; you write all code.

Rules: milestone-by-milestone with review gates; review packets for a non-coder;
stack decisions yours at M1 among listed options (record pick + rationale); STOP
and log in section 17 if any GATE fails; free-tier ledger row before any new
service; follow AGENTS.md and design.md. THE core invariant: Unicode correctness.
Every comparison is NFC-normalized on both sides; conjuncts and matras must score
exactly right across OS keyboard paths. If character scoring is ever wrong, nothing
else matters — fix that first, always.
```

---

## 1. Identity

| Field | Value |
|---|---|
| Name | Akshar Type Trainer |
| Slug | `akshar-type-trainer` |
| Catalog ref | `docs/project-ideas.html#i22` |
| Complexity tag | WEEKEND |
| Honest time | 2–4 days part-time |
| Status | NOT STARTED |

Pitch: Monkeytype, but for Hindi, Marathi, Tamil and Bengali — proper InScript typing practice with real WPM/accuracy stats most Indic tutors never get right.

## 2. Goal & success criteria

**Problem.** Government-job qualifying typing tests (SSC, courts) drive millions to practice vernacular typing; existing tutors are Win98-era software or ad-farms with broken Indic scoring.

**Target user.** Exam candidates needing qualifying speeds; anyone typing to family in their mother tongue.

**Success criteria:**
- [ ] Aman types a full Hindi paragraph: zero mis-scored characters (conjuncts, matras)
- [ ] WPM math matches manual count on a 60s run
- [ ] Renders correctly on Windows Chrome AND Android (font shaping differs)
- [ ] ₹0 spend

## 3. Acceptance gates (GATE)

- [ ] $0 verified
- [ ] No landmines: pure skill tool, no "exam approved" claims
- [ ] Unicode scoring invariance proven across the four languages
- [ ] Cross-platform font-shaping check passed
- [ ] Fits WEEKEND

## 4. Data source spec

### Primary "source" = curated wordlists
| Field | Value |
|---|---|
| What | Per-language common-word lists (~1–2k words each): Hindi/Devanagari, Marathi/Devanagari, Tamil, Bengali |
| Origin | Open frequency corpora (e.g., Leipzig Corpora Collection free downloads) → cleaned by agents → Aman native-speaker sanity pass |
| License | Corpus license recorded (Leipzig: CC BY); cleaned lists committed with provenance notes |
| Volume | ~6k words total |

Keyboard layouts: static SVG InScript layout maps per language (hand-authored reference).

### Fallback source
Hand-typed wordlists from newspaper-style seed text frequency counts. Tradeoff: slower, but controllable quality.

### Kill-gate condition (GATE)
If a language's wordlist can't be cleaned to ≥95% junk-free (agent review + Aman sample), drop that language from v1 rather than ship noise.

### Ingestion contract
- Build-time cleaning script: dedupe, strip non-letter tokens, length filter, NFC normalize, frequency rank
- Validation: NFC-form enforcement; no ASCII leakage into Indic lists; per-language char-set assertions

## 5. Tech stack (agent decides at M1)

| Layer | Options (tradeoffs) | Decision + why |
|---|---|---|
| App shell | (a) Vite vanilla TS — no framework needed (b) Astro island | |
| Comparison engine | (a) NFC-normalized string compare with per-grapheme diff display | fixed invariant |
| Key hints | (a) static SVG InScript layouts per language | |
| Hosting | (a) GitHub Pages (b) Cloudflare Pages | |

Constraints: no accounts; history in localStorage; works offline after load.

## 6. System design

### Architecture sketch
```
lists/{hi,mr,ta,bn}.json --build validation--> shipped
Drill session: pick lang+duration -> word stream -> keydown capture
  -> NFC compare vs target -> char states (ok/wrong/pending)
Stats module: WPM (correct chars/minute / standard factor),
  accuracy %, per-key error heatmap -> localStorage history
KbdHint: SVG InScript layout highlights expected key
```

### Components
- `drill.ts`: session state machine (word queue, caret logic, grapheme-aware advance)
- `compare.ts`: NFC normalization + grapheme segmentation (Intl.Segmenter) for fair per-character judgment
- `stats.ts`: WPM/accuracy/heatmap computations
- `kbd.ts`: layout data + highlight renderer

### Data model
```jsonc
// lists/hi.json: ["word1","word2",...] frequency-ranked
// localStorage: history[{date,lang,duration_s,wpm,acc,key_errors:{}}]
```

### API surface
None.

### Traffic vs limits
Static KB-scale files; unlimited free.

## 7. Frontend spec

### Route map (SPA)
| View | Purpose |
|---|---|
| `/` | Language picker + drill screen (default) + stats drawer |

Single view app; settings (duration 15/30/60s, hint-keyboard toggle) inline.

### Page-by-page content spec (drill screen)
- Top bar: language selector, timer, live WPM/acc (mono)
- Center: current line large (≥28px), next-words ghosted
- Bottom: optional InScript SVG keyboard with expected-key highlight
- End-of-run summary: WPM, accuracy, error heatmap, retry/new buttons

### UI states
- **Empty:** first-run shows one-line instructions + language cards
- **Loading:** instant
- **Error:** n/a client-only
- **Degraded:** offline-complete post-load

### Design system compliance
design.md tokens; correct=ink, wrong=coral+underline glyph, pending=muted; heatmap intensity grayscale-safe with count labels.

## 8. Free-tier ledger

Single-row: static hosting only.

## 9. Repo layout & conventions

```
akshar-type/
├── public/lists/{hi,mr,ta,bn}.json
├── scripts/clean-corpus.mjs
├── src/{drill.ts,compare.ts,stats.ts,kbd.ts,main.ts,index.html}
└── README.md   # includes corpus provenance + licenses
```

PR/milestone; conventional commits.

## 10. Agent build plan

### M1 — Devanagari drill engine (GATE)
- Scope: capture→normalize→grapheme-compare loop for Hindi
- Done when: Aman's full paragraph scores zero wrong judgments (incl. क्ष त्र conjuncts, ि vs ी matras)
- Aman verifies: deliberately types near-miss characters; every intended mistake caught, every correct char passed
- Abort: if IME/platform quirks produce unfixable mismatches, document platform matrix before proceeding
### M2 — Stats verification
- Aman verifies: manual count of a 60s run matches WPM/accuracy exactly
### M3 — Tamil + Bengali engines
- Aman verifies: native-speaker friend validates one session per language
### M4 — Heatmap + history + polish
- Aman verifies: his weak keys surface plausibly; cross-platform font shaping check (Windows+Android screenshots compared)
### M5 — Ship + exam-community seeding kit

## 11. Edge cases & failure modes

- IME composition events (users typing via phonetic IMEs): accept composed text but recommend InScript; document behavior
- ZWJ/ZWNJ invisible chars: normalized handling + visible placeholder in wrong-state display
- Backspace mid-grapheme: caret moves by grapheme not codepoint
- Tab-switch pausing: auto-pause timer on blur
- Different physical keyboards (ANSI variants): InScript mapping assumes standard; note for compact keyboards

## 12. Known pitfalls

- Codepoint-level comparison breaking on conjuncts = instant product death with target audience
- Ad-farm aesthetics of competitors is the opportunity — keep zero-ad charter visible
- Claiming government-exam alignment without basis — banned phrasing
- Font rendering differences silently changing what users see — cross-platform screenshot gate

## 13. Security & compliance

- Disclaimers: "Independent practice tool. Not affiliated with any examination authority."
- PII: zero; history device-local
- Never do: ads, certificates claiming official recognition, paid tiers

## 14. Testing plan

Manual: conjunct/matra gauntlet checklist (M1 script); manual WPM count; two-platform render audit; native-speaker sessions.
Automated: compare-engine unit tests over tricky-string fixtures (conjuncts, matras, ZWJ); corpus lint CI; Lighthouse budget.

## 15. Launch & distribution playbook

- Timing: evergreen; spike around SSC/exam notification cycles
- First 100: (1) exam-prep YouTube channels + Telegram groups pitched as modern alternative; (2) r/india vernacular-typing threads; (3) SEO "hindi typing practice online", "inscript typing test"
- Measurement: returning-visitor rate (bookmark utility behavior); language usage split

## 16. Post-launch ops

- Wordlist refresh annual (optional)
- Maintenance ~15 min/month; archive policy standard

## 17. Out of scope / v2 & open questions

**Not v1:** phonetic/transliteration modes, more languages, accounts/cloud history, exam-simulation mode, mobile virtual InScript keyboard.
**v2:** Gujarati/Kannada/Telugu; custom-text mode; teachers' classroom mode.
**Open questions:** *(none yet)*

---

*Change log:* `2026-08-23 initial BUILD.md (ox-alpha)`
