# Podcastmaker — detailed build log (internal, not rendered on site)

> Detailed companion to the website case study.

## Pipeline stages
1. script_generator.py — episode script from topic input
2. audio_generator.py — TTS per segment (voices.txt config)
3. mixer.py — combine speech, music beds (assets/music), interjections (assets/active_listening)
4. metadata_generator.py — titles/description output
5. usage_tracker.py — API consumption accounting
6. test_pronunciation.py — pre-flight TTS checks on tricky words

## Lessons in detail
- Stage isolation came late: originally one flow; failures were hard to localize. Splitting files made reruns cheap.
- Audio levels: first full mixes had music overpowering speech; introduced level normalization step conceptually after listening tests.
- Word-count analysis used to size segments against target runtime.

## Open items
- Per-stage smoke tests not automated yet.
- Voice consistency across long episodes unverified.
