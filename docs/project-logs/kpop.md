# Kpop — detailed build log (internal, not rendered on site)

> Detailed companion to the website case study. Major points only appear on the site.

## Timeline
- Built May 2026. Active automation via GitHub Actions daily at 08:00 IST.

## Architecture
- backend/aggregator.py: fetch RSS (Soompi, Koreaboo, Pannchoa) → dedupe → Qwen summarize/categorize → write JSON
- frontend: Next.js static page reading generated JSON
- .github/workflows/daily_run.yml: cron trigger, QWEN_API_KEY from repo secrets

## Decisions log
- RSS over scraping: reliability at zero maintenance cost.
- Qwen via OpenRouter: cheap summarization tier; structured prompts for categories.
- Dedupe pass before LLM call: saves tokens, cleaner output.

## Incidents & fixes (running)
- (initial build) Retries added after silent feed failures during first week.
- Secrets moved to repo secrets after early commit-risk review.

## Open items
- No monitoring/alerting when the cron stops producing — known gap, deliberate for now.
- No archive of past days beyond current snapshot.
