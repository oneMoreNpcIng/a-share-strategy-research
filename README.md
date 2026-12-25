# A-Share Strategy Research

Mechanism-derived short-term strategy hypotheses for China A-shares.
No textbook indicators. Every idea must state: who pays, why they are forced to lose, why it is not arbitraged away, an encodable signal spec, and a falsification standard.

Research only. No trading advice, no order execution, no private data in this repo.
Validation is done offline by the owner on private local historical data; results are not published here.

See 任务书.md for the full research brief.

## Repository layout
- `任务书.md` — full research brief for the idea-generation agent (OpenHands / LLM).
- `SPEC_TEMPLATE.md` — required format for each full strategy spec (7 sections + machine-readable JSON block).
- `DATA_CAPABILITY.md` — summary of what local historical data the verifier actually has (types & coverage ranges only), so proposed ideas are verifiable offline.
- `docs/RESEARCH_BOUNDARIES.md` — publicly shareable lessons on strategy families and anti-patterns to avoid re-proposing.
- `specs/` — batches of candidate ideas and full specs submitted by the research agent, pulled locally via `git pull` for offline backtesting.

## Collaboration loop
1. Idea-generation agent proposes candidates & full specs in `specs/batch_XXX/` (Markdown only; no backtest code or data in this repo).
2. Owner pulls locally (`git pull`) and runs independent offline backtests on private local datasets.
3. Only high-level mechanism-direction feedback is used to brief the next batch. Backtest results, trade lists, and market data are never committed to this public repository.
