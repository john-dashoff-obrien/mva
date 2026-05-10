# CLAUDE.md

Project context for Claude (and any other LLM) working in this
repository. Read this first before responding to any request in
this project. Then check PLAN.md for the full scope and phased
build sequence.

## What this project is

A personal system for systematically tracking investment
recommendations from podcasts (initially Pivot), computing returns
on those recommendations, and producing calibration data for
evaluating which sources have signal vs. noise.

The intended user is the project owner, a systems engineer who
maintains a small discretionary investing bucket (see sister
repository `investing-watchlist` for the human-curated investment
records). MVA produces the data; investment decisions remain human.

## What this project is NOT

- Not a trading system. Output is research data only.
- Not real-time. Weekly cadence is appropriate.
- Not a hedge fund tool. Optimized for one retail investor.
- Not public. Personal project, output is for the owner only.

## Owner profile (relevant context)

- Systems engineer with Linux experience (Linux VDI at work)
- Hobbyist programmer comfortable with Python
- Lambda Labs user (work environment uses it; chosen for MVA partly
  for career applicability)
- Has not previously deployed cloud GPU workloads end-to-end
- Investing approach is long-horizon, value-style; sources are
  operator-perspective podcasts not institutional research
- Uses Windows + WSL Ubuntu for local development

## Architecture

**Compute:**
- Lambda Labs GPU instances for transcription
- Local laptop (WSL Ubuntu) for orchestration and lightweight work
- GitHub Actions for weekly scheduling (after backfill)

**Pipeline (Phase 2+):**
1. RSS parsing → list new Pivot episodes
2. Audio download → local cache
3. Transcription with diarization → text + timestamps + speakers
4. Extraction with Claude API → structured CSV records
5. Return computation with yfinance → returns CSV
6. Analysis notebook + markdown reports → human-readable output

**Storage:**
- CSV files in `data/` (committed for results, gitignored for raw transcripts/audio)
- Possibly SQLite later if CSV becomes unwieldy
- No databases, no servers, no real-time infrastructure

## Conventions

**File locations:**
- Source code in `src/`, organized by pipeline stage
- Data outputs in `data/`
- Jupyter notebooks in `notebooks/`
- Weekly reports in `reports/YYYY-MM-DD_weekly.md`

**Code style:**
- Standard Python conventions (PEP 8, type hints encouraged)
- Function-level docstrings on non-trivial functions
- Configuration in YAML or environment variables, not hardcoded
- Secrets in `.env` (gitignored), loaded via `python-dotenv` or similar

**Data schema:**
See PLAN.md for the canonical extraction schema. Key fields:
`episode_date`, `mention_timestamp`, `speaker`, `ticker`,
`company_name`, `sector`, `theme`, `recommendation_score` (float
-3.0 to +3.0), `time_horizon`, `reasoning_summary`, `caveats`,
`is_disclosed_position`.

## When asked to write code for this project

- Use Python 3.11+ unless there's reason to choose otherwise
- Prefer standard, well-maintained libraries (yfinance, requests,
  pandas, anthropic, openai-whisper) over exotic choices
- Write code that runs on Linux (WSL or Lambda Labs) — file paths
  use forward slashes, no Windows-specific assumptions
- Include error handling for network calls, API rate limits,
  and missing data
- Make code testable in isolation (functions take inputs and
  return outputs; don't read global state)

## When asked to debug or modify existing code

- Read the existing code first; understand the structure
- Match the existing style and conventions
- Avoid speculative refactoring unrelated to the request
- Note any concerns about technical debt without rewriting unprompted

## When asked about infrastructure or deployment

- Defer to Lambda Labs documentation for cloud GPU specifics
- Defer to GitHub Actions documentation for scheduling specifics
- Don't suggest infrastructure changes (different cloud, different
  deployment model) without explicit prompting
- Cost-consciousness matters: this is a hobby project budget,
  not enterprise

## When asked about the extraction prompt

The extraction prompt is the most important piece of the system.
Changes to it should be deliberate, version-controlled, and ideally
A/B compared against a held-out test set. Don't tweak the prompt
casually mid-session.

Current prompt design principles:
- Few-shot examples improve consistency
- Explicit exclusion criteria (what NOT to extract) reduce noise
- Structured output format (JSON, schema-enforced) is required
- Speaker context (from diarization) lets the prompt distinguish
  recommendations by speaker

## When asked about analysis

The analysis is downstream of extraction quality. Bad extractions
produce misleading analysis. Always know how the data was extracted
before drawing conclusions from it.

Standard analyses to support:
- Hit rate by speaker, sector, theme, conviction strength
- Performance distribution (not just averages — tails matter)
- Time-to-payoff (do calls work in 3 months, or do they need 24?)
- Comparison to SPY baseline
- Identification of structurally strong vs. weak call types

## Privacy

- Owner is privacy-conscious; don't suggest making this repo public
- Don't reference this project's content in unrelated conversations
- Treat any specific tickers, prices, or trading activity as
  not-for-sharing
- The connection to the owner's `investing-watchlist` repo and
  personal trading is private context

## Related repositories

`investing-watchlist` (sister repo): human-curated diligence files,
trade memos, portfolio state. MVA output feeds into decisions made
there. The two repos do not share code; they communicate through
the human.