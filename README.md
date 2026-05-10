# MVA — Minimum Viable Agent

A personal system for tracking investment recommendations from
selected sources (starting with the Pivot podcast), computing
returns on those recommendations, and producing calibration data
for evaluating signal quality.

## What this does

Ingests podcast episodes, transcribes them, uses an LLM to extract
investment recommendations with structured metadata (ticker, sector,
theme, recommendation strength, time horizon), then computes returns
on each recommendation against SPY at multiple time horizons.

Output is a calibration dataset answering questions like "what is
Scott Galloway's actual hit rate on financials calls over 12-month
windows?" — questions for which no public dataset exists.

## Why this exists

See PLAN.md for the full rationale. Briefly: a patient retail
investor following operator-perspective podcasts (Pivot, Prof G,
Acquired, Odd Lots) has a structural edge that institutional money
ignores. But acting on individual mentions without calibration data
is following pundits on faith. This system replaces faith with
measurement.

## Status

Phase 0 (planning) complete. See PLAN.md.

Next: Phase 0.5 (development environment setup) and Phase 1
(single-episode pipeline validation).

## Architecture summary

- **Compute:** Lambda Labs GPU instances for transcription
- **Transcription:** Whisper (large) + pyannote.audio for diarization
- **Extraction:** Claude API with structured output
- **Price data:** yfinance
- **Storage:** CSV in repo
- **Scheduling:** GitHub Actions (after backfill)
- **Local development:** WSL Ubuntu + VSCode

## Repository layout

mva/
├── PLAN.md              # Full scoping document — read this first
├── README.md            # This file
├── CLAUDE.md            # Project context for Claude Code
├── requirements.txt     # Python dependencies
├── src/                 # Source code (created in Phase 2)
├── data/                # Generated data
├── notebooks/           # Jupyter analysis
└── reports/             # Weekly markdown reports

## Related project

The sister repository [investing-watchlist](../investing-watchlist)
holds human-curated diligence files, trade memos, and portfolio state.
MVA produces data that informs decisions made there. The two systems
communicate through the human reading MVA output and updating
investing-watchlist accordingly.

## Cost

Estimated first-year cost: ~$200-340 (Lambda Labs compute + Claude
API + minimal infrastructure).

## License / sharing

Private. Output is for the owner's use only. Not financial advice.