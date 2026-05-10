# MVA — Minimum Viable Agent

A personal project to systematically track investment recommendations
from selected sources (starting with the Pivot podcast), compute
returns on those recommendations, and produce calibration data for
evaluating pundit signal quality.

## Why this exists

The owner makes long-horizon value-style investing decisions for a
discretionary stock-picking bucket. Sources of investment ideas
include the Pivot podcast, Prof G Pod, Odd Lots, Acquired, and
related newsletters. These sources surface candidates that institutional
money does not systematically track, creating a potential edge for a
patient retail investor.

The problem: no systematic record of what these sources have
recommended over time, or whether their recommendations have
produced returns. Acting on individual mentions without calibration
data is following pundits on faith.

The MVA addresses this by ingesting historical and ongoing podcast
content, extracting investment recommendations with context, computing
subsequent returns, and producing a calibration dataset that lets the
owner evaluate which sources have actual signal and which are noise.

## What this is not

- Not a trading system. Output is research data, not trade signals.
- Not a hedge fund tool. Optimized for one retail investor with a
  small bucket and multi-year horizon.
- Not a real-time alert system. Weekly updates are sufficient given
  the strategy's time horizon.
- Not a public service. Output is for the owner's use only.

## Success criteria

The MVA succeeds if, after running for 90 days post-backfill:

1. The owner has used MVA output to inform at least one investing
   decision (act on, skip, or size differently).
2. The calibration data reveals at least one non-obvious finding
   about source quality (a sector where Galloway is strong/weak, a
   conviction-level threshold below which his calls don't outperform,
   etc.).
3. The weekly pipeline runs reliably without manual intervention.

If after 90 days none of these are true, the MVA either needs
significant redesign or should be archived.

## Scope (MVA = minimum viable agent)

**In scope for MVA:**

- Single source: Pivot podcast
- Backfill window: 18 months of historical episodes
- Extraction of investment recommendations with structured metadata
- Return computation against SPY at multiple horizons
- Weekly ingestion of new episodes after backfill
- CSV-based data storage
- Jupyter notebook for analysis
- Markdown summary reports

**Out of scope for MVA (deferred to future phases):**

- Additional podcast sources (Prof G Pod, Odd Lots, Acquired, etc.)
- Newsletter / Substack ingestion
- Cross-source pattern matching
- Drift detection on held positions
- Real-time alerts
- Dashboard UI beyond markdown reports
- Multi-agent orchestration

The MVA is designed so adding sources later is a configuration change,
not a re-architecture. But the first version covers Pivot only.

## Technical architecture

**Compute infrastructure: Lambda Labs cloud GPU instances.**

Chosen because:
- The owner's primary work environment uses Lambda Labs internally
- Linux server skills transfer broadly to systems engineering work
- Per-hour pricing is straightforward and predictable
- The environment matches likely production deployment patterns

**Components:**

- **Audio source:** Pivot podcast RSS feed
- **Transcription:** OpenAI Whisper (large model) + pyannote.audio
  for speaker diarization, running on Lambda Labs GPU instance
- **Extraction:** Claude API (Sonnet 4) with structured output
- **Price data:** yfinance Python library
- **Storage:** CSV files committed to the repo (SQLite if scale
  requires)
- **Orchestration:** Local laptop or GitHub Actions for non-GPU steps
- **Scheduling:** GitHub Actions for weekly runs after backfill
- **Local development:** WSL Ubuntu on Windows, VSCode connected to
  WSL

**Why not alternative choices:**

- *AssemblyAI hosted transcription:* easier and includes diarization,
  but learning value of local Whisper deployment on Lambda is part of
  the project's purpose. Cost roughly equivalent over time.
- *Modal serverless:* more modern pattern but doesn't match the
  owner's company's Lambda Labs use. Defer Modal experience to a
  future project.
- *Local Whisper on laptop:* the owner's laptop has Intel Iris Xe
  integrated graphics (no usable GPU for ML inference). Local
  transcription would take weeks of CPU runtime.

## Extraction schema

For each investment-related mention identified in transcripts, the
extraction step produces a record with these fields:

| Field | Type | Description |
|-------|------|-------------|
| episode_date | date | Date episode aired |
| episode_title | string | Episode title |
| episode_url | string | Source URL for the episode |
| mention_timestamp | string | HH:MM:SS where mention occurs (for spot-checking) |
| speaker | string | Galloway / Swisher / guest name |
| ticker | string or null | Stock ticker if stated |
| company_name | string | Company name as mentioned |
| sector | string | Industry sector (Financials, Tech, Industrials, etc.) |
| theme | string | Underlying thesis (AI, GLP-1, electrification, etc.) |
| recommendation_score | float | -3.0 to +3.0, signed strength (-3=strongest negative, 0=neutral, +3=strongest positive). Intermediate values like +1.5 allowed. |
| time_horizon | enum | short_term / multi_year / unspecified |
| reasoning_summary | string | Brief paraphrase of why |
| caveats | string | Disclaimers or hedges added |
| is_disclosed_position | boolean | Did speaker disclose owning it |

## Recommendation threshold and scoring

Not every company mention is a recommendation. The extraction prompt
filters to mentions where the speaker expresses a *directional view*
on the company's future value, not merely descriptions of company
actions or current state.

Mentions that pass the threshold receive a recommendation_score
between -3.0 and +3.0:

- **+3.0** = unambiguously highest-conviction positive ("this is
  one of the best investments of the decade")
- **+2.0** = clear positive view with explicit reasoning ("quality
  company, good price, I'm bullish")
- **+1.0** = mild positive mention, hedged or limited ("interesting,
  worth watching")
- **0.0** = neutral or descriptive only (typically filtered out
  before reaching this stage)
- **-1.0** = mild negative ("I'd be cautious")
- **-2.0** = clear negative view ("this is a value trap")
- **-3.0** = strongest negative ("avoid at all costs")

Intermediate values (+1.5, +2.5, etc.) are allowed when the
expressed strength falls between anchor points. The LLM is
instructed to use 0.5 increments or finer.

Examples that pass the threshold:
- "I'd buy X" / "I own X" → positive score
- "X is a quality company at a great price" → positive score
- "X is a terrible business" → negative score
- "I'd avoid X" → negative score

Examples that do not pass:
- "X reported earnings this quarter" → descriptive, not a recommendation
- "Look at companies like Hermès" as an example → ambiguous, not specific to Hermès

Edge cases are extracted with caveats noted in the caveats field
and reviewed during spot-checking.

## Return computation

For each extracted recommendation with a valid ticker:

- Pull historical close prices from mention date forward
- Compute simple price return at 3, 6, 12, 24 months and current
- Compute SPY return over same windows
- Compute relative return (recommendation - SPY)

Total return including dividends and sector-specific benchmarks
deferred to future phases. Price return vs. SPY is sufficient for
MVA calibration.

## Output formats

Three levels of output:

1. **Raw data: CSV files** in repo `data/` directory
   - `extractions.csv`: every extracted mention with metadata
   - `returns.csv`: returns for each mention at multiple horizons

2. **Analysis: Jupyter notebook** in repo `notebooks/` directory
   - Hit rates by sector, conviction level, speaker, theme
   - Performance distribution charts
   - Filterable exploration of the dataset

3. **Reports: weekly markdown files** in repo `reports/` directory
   - Latest week's new mentions
   - Performance update on prior recommendations
   - Trends and observations
   - Generated automatically each week

## Phased build sequence

**Phase 0: Planning (this document).**
Status: in progress. Output: committed PLAN.md.

**Phase 0.5: Development environment setup.**
Install WSL Ubuntu on owner's Windows laptop. Configure VSCode WSL
extension. Install Python, git, Lambda Labs CLI tools. Clone MVA repo
inside WSL.

**Phase 1: Single-episode pipeline.**
Sign up for Lambda Labs. Spin up first GPU instance. Install Whisper
+ pyannote on instance. Manually transcribe one recent Pivot episode.
Manually call Claude API to extract mentions from the transcript.
Goal: prove every component works end-to-end on one episode before
automating.

**Phase 2: Pipeline plumbing.**
Write Python code to:
- Parse Pivot RSS feed for episode list
- Download audio files
- Submit transcription jobs to Lambda instance
- Call Claude API with structured output prompt
- Write results to CSV
Run end-to-end on one episode via the code. Goal: working automation
of Phase 1's manual workflow.

**Phase 3: Small batch validation.**
Run pipeline on 10 most recent Pivot episodes. Spot-check 15-20
extracted mentions by listening to the timestamped audio. Refine the
extraction prompt if quality is below acceptable threshold. Goal:
validate extraction quality before scaling.

**Phase 4: Full backfill.**
Run pipeline on 18 months of Pivot archive (~150 episodes,
~175 hours). Monitor for failures. Re-run failed episodes. Goal:
complete extraction dataset.

**Phase 5: Return computation.**
Build the price-data pipeline using yfinance. Compute returns for
every extracted mention at multiple horizons. Output to returns.csv.
Goal: complete calibration dataset.

**Phase 6: Analysis and reporting.**
Build Jupyter notebook with standard analyses. Build markdown report
generator. Generate first weekly report. Goal: usable output.

**Phase 7: Weekly automation.**
Configure GitHub Actions to run weekly: check RSS for new episodes,
spin up Lambda instance, run pipeline, shut down Lambda, commit new
data and reports to repo. Goal: ongoing system without manual
intervention.

Each phase has clear "done" criteria. Phases 1-3 are the highest-risk
portions because they involve component integration. Phases 4-7 are
mostly mechanical once 1-3 work.

## Cost estimate

**One-time backfill:**
- Lambda Labs GPU time for transcription: ~$20-30
- Claude API for extraction: ~$30-50
- Total: ~$50-80

**Ongoing weekly:**
- Lambda Labs (brief spin-up per week): ~$2-3
- Claude API: ~$1-2
- Other infrastructure: $0 (GitHub Actions free tier, yfinance free)
- Total: ~$3-5 per week = ~$150-260 per year

**First-year total: ~$200-340**

Hobby-project budget. Significant value if the calibration data
informs even one good investment decision; clear loss otherwise.
That's the bet.

## Repository layout (planned)