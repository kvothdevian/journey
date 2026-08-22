# Adding a project page — the contract

Every new case study on this site follows the same theme and format. This file is
the contract; `templates/project-page.template.json` (repo root `docs/templates/`)
is the copy-paste skeleton. Follow it and the page builds itself.

## Steps to add a project

1. **Copy the template** → `src/data/projects/<slug>.json` (slug = short lowercase name).
2. **Fill every field** per the schema below.
3. **Renumber order:** the newest project gets `"order": 1`; increment every other
   project's `order` by one.
4. **Write the detailed build log** → `docs/project-logs/<slug>.md`
   (internal only — never rendered; website keeps major points only).
5. **Build locally** (`npm run build`) — it fails if any JSON is malformed.
6. Ship via branch → PR → merge → watch CI → verify live.

The page, its tile on the home page, and its row on /projects all generate
automatically from the JSON. No code edits required.

## Schema reference

| Field | Required | Notes |
|---|---|---|
| `slug` | yes | lowercase, no spaces; used in URL + route plate |
| `name` | yes | display name |
| `order` | yes | integer, 1 = newest. Renumber existing projects when adding |
| `status` | yes | one of: `live`, `working-prototype`, `archived`, `locked` |
| `period` | yes | e.g. "2026" or "2026 — ongoing" |
| `tagline` | yes | one sentence |
| `repo` / `live` | if exists | URLs |
| `stack` | yes | array of strings |
| `skills` | yes | skills this project demonstrated → feeds home page chip cloud |
| `problem` | yes | 1–3 sentences, first person ("I wanted…") |
| `flow` | yes | see flow schema below — renders the How-it-works chart |
| `decisions` | yes | 3–6 major decisions, each with the why |
| `learned.tried` | yes | experiments worth remembering — first person |
| `learned.broke` | yes | failures that changed how I work — first person |
| `outcome` | yes | current state, honest |

## Flow schema (design.md §5 grammar)

```json
{
  "title": "what the diagram shows",
  "lanes": [
    { "label": "Stage name",
      "steps": [
        "plain step",
        { "t": "Box title", "sub": "small descriptor" }
      ]}
  ],
  "middles": [ { "afterLane": 0, "t": "Saffron pivot label" } ]
}
```

Rules: steps contain their own text (never floats outside boxes) · one pivot
per stage boundary maximum · no numbers on steps · 3–7 steps per lane ·
subtitles are optional descriptors, not full sentences.

## Voice rules for learned sections

- First person about MY process ("I shipped X before checking Y")
- Major points only — the detailed narrative lives in `docs/project-logs/`
- Every broke item names the consequence and the behavior change
