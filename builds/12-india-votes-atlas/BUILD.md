# BUILD.md — India Votes Atlas

## 0. Agent kickoff prompt

```text
You are the build agent for india-votes-atlas. Read
C:\Users\Aman\Projects\journey\builds\12-india-votes-atlas\BUILD.md fully first.
Aman specs and reviews; you write all code.

Rules: milestone-by-milestone with review gates; review packets for a non-coder;
stack decisions yours at M1 among listed options (record pick + rationale); STOP
and log in section 17 if any GATE fails; free-tier ledger row before any new
service; follow AGENTS.md and design.md. Election data = facts only: TCPD license
terms (academic/non-commercial) bind this project — keep it non-monetized, attribute
visibly, and document boundary-era caveats wherever delimitation matters.
```

---

## 1. Identity

| Field | Value |
|---|---|
| Name | India Votes Atlas |
| Slug | `india-votes-atlas` |
| Catalog ref | `docs/project-ideas.html#i12` |
| Complexity tag | TWO-WEEK |
| Honest time | 2–3 wks |
| Status | NOT STARTED |

Pitch: Your constituency's full electoral history since 1952 — every election, margin, turnout, party flip — one clean timeline per seat.

## 2. Goal & success criteria

**Problem.** The world's richest freely-published election dataset lives in ECI PDFs and Wikipedia tables. No constituency-centric browsing exists.

**Target user.** Politically curious Indians, quiz-setters, journalists doing retrospectives, students.

**Success criteria:**
- [ ] 543 constituency pages live covering all LS elections 1951→2024
- [ ] 2019 winner+margin exact-match vs ECI official PDFs for 10 sampled seats
- [ ] ≥300 visitors launch month; election-cycle spike readiness
- [ ] ₹0 spend, non-monetized

## 3. Acceptance gates (GATE)

- [ ] $0 verified
- [ ] TCPD attribution + non-commercial posture documented and visible
- [ ] Boundary-era caveat system working
- [ ] Famous-sweep sanity checks render correctly (1977, 1984)
- [ ] Fits TWO-WEEK

## 4. Data source spec

### Primary source
| Field | Value |
|---|---|
| Source name | TCPD Lok Dhaba (Trivedi Centre for Political Data, Ashoka University) |
| Exact location | `lokdhaba.ashoka.edu.in` — Lok Sabha dataset CSV download |
| Access method | One-time download at M1; committed normalized JSON |
| Auth setup | Site registration possibly required for download |
| License | Academic/non-commercial use — REQUIRES attribution; keep site ad-free |
| Volume | ~80k candidate rows across ~18 elections |

Cross-check source: ECI official statistical reports (`eci.gov.in`) per election.

### Fallback source
ECI official stats reports parsed directly. Tradeoff: format chaos per election year.

### Kill-gate condition (GATE)
If Lok Dhaba download unavailable AND license terms can't be confirmed, project pauses — do not scrape third election aggregators of unclear provenance.

### Ingestion contract
- Build-time normalize script: CSV → constituency-keyed JSON
- Idempotency: (pc_id, year) keys
- Validation: total votes per seat ≤ electors; winner rank 1; party-name normalization table committed
- Era mapping: delimitation changes (1952/57/63/67/76/2008) encoded as era bounds per pc_id

## 5. Tech stack (agent decides at M1)

| Layer | Options (tradeoffs) | Decision + why |
|---|---|---|
| Framework/render | (a) Astro SSG ~543 seat pages + client search hybrid | |
| Maps | (a) build-time SVG choropleths (offline-safe, fast) (b) Leaflet+GeoJSON interactive | |
| Search | (a) client-side fuzzy index over names (~10k entries) | |
| Hosting | (a) GitHub Pages | |

Constraints: maps must be legible grayscale; party colors avoided entirely — use winning-party glyph shapes + labels (design.md shape-over-color).

## 6. System design

### Architecture sketch
```
[Lok Dhaba CSV] --normalize--> constituencies.json {pc_id, name,
  state, eras:[{from,to}], elections:[{yr,winner,party,margin,votes,turnout}]}
Astro SSG /pc/[slug] ×543; /year/[yr] SVG map + summary
Trivia generator: deterministic seed -> shareable card PNG
```

### Components
- `SeatTimeline`: vertical election history with flip markers
- `YearMap`: choropleth by winning alliance/party-group with pattern fallbacks
- `NameSearch`: fuzzy constituency/state lookup
- `TriviaCard`: seeded random fact → canvas PNG

### Data model
```jsonc
{ "pcs": [{"id":"","name":"","state":"","era_bounds":[[1951,2008],[2008,9999]]}],
  "results": {"<pc_id>":[{"year":1957,"winner":"","party":"","margin":0,"electors":0,"votes":0,"turnout_pct":0.0}]}}
```

### API surface
None.

### Traffic vs limits
~600 static pages; few MB total; unlimited free serving.

## 7. Frontend spec

### Route map
| Route | Purpose | SEO target |
|---|---|---|
| `/` | Search + year explorer | "lok sabha results history" |
| `/pc/[slug]` ×543 | Seat timelines | "[constituency] lok sabha results history" |
| `/year/[yr]` ×18 | National snapshots | "[year] lok sabha results" |

### UI states
- **Empty:** seats with missing early years show coverage start honestly
- **Loading:** static instant
- **Error:** search no-result suggests nearby spellings
- **Degraded:** n/a offline-capable

### Design system compliance
design.md tokens; timeline uses jade (retained) / coral (flip) WITH arrow glyphs; turnout sparkbars mono-labeled; era-change notices as dashed-border callouts.

## 8. Free-tier ledger

| Service | Plan | Hard limit | Expected usage | Headroom | Cliff risk | Notes |
|---|---|---|---|---|---|---|
| GitHub Pages | Free | 100GB/mo soft | <5GB | huge | LOW | |

## 9. Repo layout & conventions

Standard Astro; `raw/tcpd/`; `scripts/normalize-lokdhaba.mjs` + `party-aliases.json`; `src/data/*.json`. PR/milestone; README leads with TCPD attribution + license note.

## 10. Agent build plan

### M1 — Latest-election parse (GATE)
- Scope: clean parse of 2024
- Done when: 10 sampled seats match ECI official PDFs exactly (winner, margin, votes)
- Aman verifies: his own constituency among the 10
### M2 — Full backfill + era mapping
- Done when: all elections loaded; era boundaries documented; famous sweeps visually obvious
- Aman verifies: 1977 + 1984 maps render as unmistakable landslides
### M3 — Seat pages
- Aman verifies: his seat's full timeline reads correctly across decades incl. era notice
### M4 — Year maps + search
- Aman verifies: grayscale-legible map; fuzzy search finds his seat with typo
### M5 — Trivia cards + ship
- Aman verifies: generated cards shareable + attributed; license page live

## 11. Edge cases & failure modes

- Delimitation: same-name seats in different eras are different entities — disambiguation notices mandatory
- Independents/fractional parties: alias normalization table + "others" rollup
- By-elections excluded v1 (general elections only) — stated in methodology
- Uncontested seats (historical): show as walkover honestly
- Turnout denominator changes (service voters rules): cite TCPD as-is

## 12. Known pitfalls

- Party-color rainbow maps are unreadable + imply alliances wrongly — shapes+labels instead
- Present-day boundaries projected backward silently = historical error — era system prevents
- Monetization temptation breaks TCPD license — hard rule
- Quiz-bait without attribution = plagiarism accusations from psephology community

## 13. Security & compliance

- Disclaimers/attribution: "Data: TCPD Lok Dhaba, Trivedi Centre for Political Data. For informational use." License page linked site-wide
- PII: none (public election records)
- Never do: predictions, ads, affiliate anything, candidate defamation content

## 14. Testing plan

Manual: 10-seat ECI audit; era-notice walkthrough; grayscale map check; mobile timeline usability.
Automated: validation assertions (votes≤electors etc.); golden-file parser tests; Lighthouse budget.

## 15. Launch & distribution playbook

- Timing: ship OFF peak season (avoid rushing); evergreen SEO compounds toward next cycle
- First 100: (1) quiz-format posts ("guess your seat's history") on Twitter/r/india; (2) psephologist Twitter community; (3) journalists' retrospective pieces link seat URLs
- Measurement: seat-page long-tail growth pre-election

## 16. Post-launch ops

- Post-election: ingest next general election when TCPD updates
- Maintenance: ~2 hrs/election cycle; archive policy standard

## 17. Out of scope / v2 & open questions

**Not v1:** Assembly elections, by-elections, candidate finances (ADR's turf), predictions.
**v2:** Assembly coverage; swing explorer between two years; coalition toggle.
**Open questions:** *(none yet)*

---

*Change log:* `2026-08-23 initial BUILD.md (ox-alpha)`
