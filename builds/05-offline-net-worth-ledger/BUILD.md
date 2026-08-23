# BUILD.md — Offline Net-Worth Ledger

## 0. Agent kickoff prompt

```text
You are the build agent for offline-net-worth-ledger. Read
C:\Users\Aman\Projects\journey\builds\05-offline-net-worth-ledger\BUILD.md fully
first. Aman specs and reviews; you write all code.

Rules: milestone-by-milestone with review gates; review packets for a non-coder;
stack decisions yours at M1 among listed options (record pick + rationale); STOP
and log in section 17 if any GATE fails; free-tier ledger row before any service;
follow AGENTS.md and design.md. THE product invariant: after first load the app
makes ZERO network requests — ever. Every milestone re-proves this invariant.
```

---

## 1. Identity

| Field | Value |
|---|---|
| Name | Offline Net-Worth Ledger |
| Slug | `offline-net-worth-ledger` |
| Catalog ref | `docs/project-ideas.html#i05` |
| Complexity tag | TWO-WEEK |
| Honest time | 2–3 wks part-time |
| Status | NOT STARTED |

Pitch: Track accounts and net worth by importing bank statement CSVs — parsed entirely in your browser. Nothing uploaded, no account linking, works offline. The finance tool that can prove it can't see your data.

## 2. Goal & success criteria

**Problem.** Indian tracking apps demand SMS permissions or bank-aggregation consent; privacy-conscious users retreat to Excel. No polished zero-trust alternative exists.

**Target user.** Privacy-aware salaried Indians (r/IndiaInvestments demographic), Excel-sheet refugees, secondary: global local-first community (HN).

**Success criteria:**
- [ ] Show HN front page OR ≥500 visits in launch week
- [ ] ≥25 users complete import→dashboard flow (opt-in local telemetry impossible — measure via GitHub stars/feedback thread instead)
- [ ] Zero-network invariant passes audit on production build
- [ ] ₹0 spend

## 3. Acceptance gates (GATE)

- [ ] $0 verified
- [ ] No landmines: no bank connections ever, clear "not linked to any account" messaging
- [ ] Import pipeline correct on all 4 pilot bank formats incl. reconciliation check
- [ ] PWA offline verification passed
- [ ] Fits TWO-WEEK

## 4. "Data source" spec (user-owned files)

| Field | Value |
|---|---|
| Input | User-exported statement CSVs: HDFC, ICICI, SBI, Axis savings formats + generic mapper |
| Exact spec | Column maps per bank in `/formats/*.json` (date/amount/narrative/balance/ref), built from anonymized samples; formats documented in-app with export instructions per bank |
| License | n/a (user's own data) |
| Volume | Years of txns: thousands of rows — IndexedDB sized for it |

### Fallback
Generic CSV mapper: user visually maps columns once, saved as custom format. Tradeoff: friction, but universal coverage.

### Kill-gate condition (GATE)
If a bank's export format proves ambiguous to map reliably (ambiguous debit/credit encoding), mark that bank "beta" in-app rather than guess silently.

### Ingestion contract
- Client-side Papa Parse → normalize (date ISO-8601, signed amounts, NFC narratives)
- Idempotency: natural key = (account, date, ref, amount); duplicates skipped with count reported
- Validation: computed running balance vs statement balance column must reconcile within ±0.01 per statement; mismatch → row-level error report, nothing partially imported without user confirmation

## 5. Tech stack (agent decides at M1)

| Layer | Options (tradeoffs) | Decision + why |
|---|---|---|
| App shell | (a) Vite + vanilla TS PWA — lean (b) React PWA — ecosystem | |
| Storage | (a) IndexedDB via `idb` helper — effectively unlimited (b) localStorage — 5–10MB cap | |
| CSV parsing | (a) Papa Parse vendored (~50KB, battle-tested quirks) (b) hand-rolled parser | |
| Charts | (a) Chart.js vendored (b) inline SVG net-worth line | |
| Hosting | (a) Cloudflare Pages (b) GitHub Pages — both serve SW over HTTPS | |

Constraints: total vendored bundle ≤250KB gz; service worker precache app shell; NO analytics even cookieless (invariant).

## 6. System design

### Architecture sketch
```
[CSV file] -> Papa Parse -> format mapper -> normalize -> validate/reconcile
    -> IndexedDB {accounts, txns, rules, assets, settings}
Views: Dashboard(net-worth series, category breakdown) / TxnTable /
       RulesEditor / Assets / BackupExport
Service Worker: precache shell -> installable, offline-first
```

### Components
- `db.ts`: typed IndexedDB wrapper + migrations
- `importPipeline`: parse→map→normalize→dedupe→reconcile→confirm dialog
- `rulesEngine`: keyword/category rules applied on import + retroactive reapply
- `netWorthSeries`: joins account balances + manual asset valuations into timeline
- `backup.ts`: full JSON export/import roundtrip

### Data model
```ts
accounts(id, name, type: 'bank'|'wallet'|'manual', opening_balance)
txns(id, acct_id, date, amount /*signed*/, narrative, ref, category_id?, imported_batch)
rules(id, pattern, category_id, priority)
assets(id, label, kind, values: [{date, value}])
categories(id, name, color_slot)
settings(key, value)  // e.g., active formats
```

### API surface
None. The absence IS the feature.

### Traffic vs limits
First load only (~250KB). After SW install: zero requests, airplane-proof.

## 7. Frontend spec

### Route map (SPA views)
| View | Purpose | Notes |
|---|---|---|
| Dashboard | net-worth chart, monthly category donut, recent txns | default landing |
| Accounts | list, balances, import entry per account | |
| Transactions | filterable table, inline categorize | virtualized list for 10k+ rows |
| Rules | CRUD keyword→category rules, "reapply all" | |
| Assets | manual entries (FD/MF/gold) with dated valuations | |
| Settings | backup export/import, format manager, danger zone (wipe) | |

### UI states
- **Empty:** guided first-run: "Import your first statement" wizard with per-bank export instructions
- **Loading:** skeleton rows during IndexedDB reads
- **Error:** import reconciliation failure = row-level report modal listing problems + "import valid rows only" option
- **Degraded/offline:** everything works offline by definition; SW update banner when new version available

### Design system compliance
design.md tokens; jade accents for positive balances, coral for negative — paired with +/- glyphs (shape rule); dense data tables use JetBrains Mono numerals.

## 8. Free-tier ledger

| Service | Plan | Hard limit | Expected usage | Headroom | Cliff risk | Notes |
|---|---|---|---|---|---|---|
| Cloudflare Pages | Free | unlimited req | first-load only | huge | LOW | |
| Device IndexedDB | n/a | browser quota (GBs) | MBs | huge | LOW | eviction possible — mitigate with export reminders |

## 9. Repo layout & conventions

```
offline-net-worth-ledger/
├── public/{sw.js,manifest.webmanifest,icons/}
├── formats/{hdfc,icici,sbi,axis}.json     # column maps + sample rows (anonymized)
├── src/
│   ├── db/{schema,migrations}.ts
│   ├── lib/{parse,normalize,reconcile,rules,backup}.ts
│   └── views/{Dashboard,Accounts,Transactions,Rules,Assets,Settings}.ts
└── README.md   # privacy proof: network-audit instructions included
```

PRs per milestone; conventional commits; README leads with the zero-network claim + how to verify it.

## 10. Agent build plan

### M1 — Format definitions + parser core
- Scope: 4 bank format JSONs from anonymized samples; parse+normalize engine with unit tests
- Done when: sample statements parse to expected txn arrays exactly
- Aman verifies: imports his own real statement (redaction optional); reviews 20 rows vs original CSV side-by-side
### M2 — Reconciliation gate
- Scope: running-balance reconciliation + duplicate skip + confirm dialog
- Done when: mismatched statements blocked with clear report
- Aman verifies: deliberately edited row (wrong amount) is caught and reported precisely
### M3 — Rules engine + categories
- Aman verifies: creates 10 rules, reapplies, spot-checks recategorization
### M4 — Dashboard + assets
- Scope: net-worth timeline joining accounts + manual assets; monthly category breakdown
- Aman verifies: adds an FD asset with 2 valuations; sees it reflected in net-worth line correctly
### M5 — PWA + offline proof
- Scope: manifest, service worker precache, update flow
- Aman verifies: installs to Android home screen; AIRPLANE MODE full walkthrough (import→dashboard→rules)
### M6 — Backup/restore + network audit
- Aman verifies: export JSON → wipe → import → identical dashboard; DevTools Network tab shows zero requests during entire session
### M7 — Ship (Show HN kit)
- Aman verifies: §3 gates ticked; launch post drafted with network-audit GIF

## 11. Edge cases & failure modes

- Indian bank CSV quirks: DD/MM/YYYY dates, comma decimal variants, narration encoding (cp1252 mojibake) — normalize with detection heuristics + preview-before-commit
- Negative-balance opening handling; salary vs credit ambiguity left to rules not guesses
- IndexedDB eviction (rare): export-reminder banner if last backup >30 days
- Multi-account same-bank imports: account disambiguation during mapping
- Duplicate detection across overlapping statements: natural-key dedupe + overlap report

## 12. Known pitfalls

- Any accidental network call (font, CDN, update ping) destroys the core claim — CI-level assertion: built bundle contains no absolute http(s) URLs outside comments
- Scope creep toward budgets/reminders (v2 bait)
- Underestimating bank-format zoo: 4 banks max v1
- Trust copy that overpromises ("hack-proof") instead of demonstrable claims

## 13. Security & compliance

- Messaging: "Your data never leaves this device. Verify: open DevTools → Network."
- PII: none collected; data lives in user's browser storage
- Never do: analytics, crash reporting, account system v1, cloud sync without E2E encryption (v2 consideration)

## 14. Testing plan

Manual: per-milestone scripts above; cross-browser matrix (Chrome/Firefox/Safari mobile).
Automated: unit tests for parse/normalize/reconcile with fixture CSVs per bank; bundle-scan CI asserting no external URLs; Lighthouse PWA installable.

## 15. Launch & distribution playbook

- Timing: evergreen; HN Show HN Tuesday–Wednesday IST evening (US morning)
- First 100: (1) Show HN "I built a finance tracker that physically cannot phone home"; (2) r/IndiaInvestments + r/privacy cross-post; (3) r/selfhosted adjacent angle
- Seed-post draft: lead with the DevTools-network-tab proof GIF
- Measurement: GitHub stars, HN points, feedback issue threads

## 16. Post-launch ops

- Monitoring: GitHub issues; scheduled CI runs
- Maintenance: bank-format updates as users report drift (~1 hr/mo)
- Decommission: open-source persistence means community fork path; archive gracefully

## 17. Out of scope / v2 & open questions

**Not v1:** PDF statements, budgets/reminders, cloud sync, more banks, mobile apps.
**v2:** opt-in E2E-encrypted sync (Supabase); more bank formats via community PRs; UPI-lite manual entry quick-add.
**Open questions:** *(none yet)*

---

*Change log:* `2026-08-23 initial BUILD.md (ox-alpha)`
