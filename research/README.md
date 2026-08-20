# Deep Research: Trading Indicators & Strategies

Research-only branch. Nothing here touches the application code — this directory contains
a multi-agent deep-research deliverable on backtested trading indicators and strategies.

**Date:** 2026-08-20
**Method:** Four parallel research agents (web research over academic papers, Quantpedia,
QuantifiedStrategies, SSRN, and practitioner backtests), followed by a synthesis pass that
combines the findings into ranked strategies using a game-theoretic lens.

## Contents

| File | Question answered |
|------|-------------------|
| [01-technical-indicators.md](01-technical-indicators.md) | Top 10 technical indicators with the highest documented ROI and hit rate (proven / backtested) |
| [02-indicator-combinations.md](02-indicator-combinations.md) | Top 10 indicator combinations for short-, medium-, and long-term trading |
| [03-qualitative-indicators.md](03-qualitative-indicators.md) | Top 10 qualitative (sentiment / fundamental / behavioral) indicators, proven and backtested |
| [04-macro-indicators.md](04-macro-indicators.md) | Top 10 macro indicators, proven and backtested |
| [05-top-strategies-synthesis.md](05-top-strategies-synthesis.md) | Synthesis: top 3 strategies each for short, medium, and long term, with game-theory analysis |

## Evidence standard

Every ranked item is required to cite published backtests or peer-reviewed/academic
evidence with concrete numbers (hit rate, CAGR, Sharpe, drawdown, sample period) where
available, with an A/B/C evidence-strength rating and explicit caveats (overfitting,
factor decay, transaction costs, regime dependence).

**This is research, not financial advice.** Historical backtests do not guarantee future
performance; most published edges decay after publication (McLean & Pontiff, 2016).
