# FMCG — detailed build log (internal, not rendered on site)

> Detailed companion to the website case study. Phase 3 rebuild target.

## Current state
- Single Python script: pulls FMCG sources, formats insights email, sends daily.

## Why archived
- Hardcoded source list: each addition = code edit + redeploy.
- No evaluation of output quality — can't tell good summaries from noise.
- Superseded strategically: becomes the Phase 3 agentic rebuild vehicle
  (tool-calling + RAG + evals per ROADMAP.md).

## Rebuild sketch (for Phase 3)
- Sources as data/config, agents select and prioritize
- RAG over accumulated industry docs
- Eval suite scoring insight usefulness; iterate ≥3 times measurably
- Same email delivery interface (the one thing that worked well)
