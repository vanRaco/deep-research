# Best Technical Indicator Combinations by Trading Horizon — Evidence From Published Backtests

**Research date:** 2026-08-20
**Question:** What are the best *combinations* of technical indicators for short-term (intraday–~2 weeks), medium-term (weeks–months), and long-term (months–years) trading, as proven by published backtests?

---

## Methodology Note

- **Sources used:** Quantpedia, QuantifiedStrategies.com, Alvarez Quant Trading, Concretum Group / SSRN working papers (Zarattini, Barbon & Aziz), academic journals (Journal of Financial Economics, Journal of Finance), AQR research, Mebane Faber's SSRN paper and blog, Gary Antonacci's book/blog, independent replications (QuantConnect, GitHub, TuringTrader, Teddy Koker), and CXO Advisory reviews. Roughly 20 web searches plus targeted page reads were performed. Two key sites (quantifiedstrategies.com, alvarezquanttrading.com) could not be fetched directly from this environment (egress-blocked), so their numbers are taken from indexed search excerpts and secondary citations; they are flagged where precision matters.
- **Selection criteria:** a combination qualifies only if (a) at least one *published backtest with numbers* exists (win rate, CAGR, Sharpe, drawdown, or per-trade expectancy over a stated period/universe), and (b) the system genuinely combines ≥2 orthogonal signals (trend + oscillator, breakout + volatility, momentum + regime filter, price + volume).
- **Ranking logic:** ranked by strength of evidence first (sample length, out-of-sample confirmation, independent replication), then by risk-adjusted results. Entries with thin or conflicting evidence are explicitly marked **[WEAKER EVIDENCE]** or **[NEGATIVE EVIDENCE]**.
- **Standard caveats applying to everything below:** most published numbers are gross of realistic slippage unless stated; survivorship and data-mining bias are endemic in vendor backtests; several famous results (Connors mean reversion, Turtle breakouts, GEM) show visible out-of-sample decay after publication. Treat all numbers as historical description, not forward promises.

---

## SECTION 1 — SHORT-TERM (intraday to ~2 weeks)

The dominant evidence-backed pattern at this horizon is **long-term trend filter + short-term oversold oscillator (mean reversion)** on equity indices, and **breakout + volume/volatility filters** intraday.

### 1. RSI(2) + 200-day SMA trend filter (Connors/Alvarez) — best-documented short-term combo
- **Components & rules:** Buy S&P 500/SPY when close > 200-day SMA (trend/regime filter) AND 2-period RSI < 10 (some variants <5, <15, or cumulative RSI(2) over 2 days < 35). Exit when RSI(2) > 70, or close > 5-day SMA. Long-only.
- **Published numbers:**
  - QuantifiedStrategies (SPY, 1993/2000–2024): ~387 trades, **73–75% win rate**, avg gain/trade **0.90–0.95%**, max DD ~**31%** with the 200-day filter (vs 34% unfiltered), invested only **~18% of the time** (unfiltered: 9% annual return, 28% exposure).
  - Connors & Alvarez original research (mid-1990s–2010): win rates **70–85%** on broad indices.
  - Alvarez Quant Trading refinement (from 1995, with 100-day MA filter): loosening the entry from RSI2<10 to **RSI2<15 roughly doubled CAGR (low 10s → low 20s) and halved max drawdown**; a stock-portfolio variant showed **26.6% CAGR / −14.6% max DD** (41.9% CAGR / −32.8% DD without MA filter).
- **Why the components complement:** the 200-day SMA is a slow *regime* signal (avoids catching falling knives in bear markets — the environment where short-term dips keep dipping); RSI(2) is a fast *entry-timing* signal capturing 1–5-day overreaction. One indicator says *whether* to buy dips, the other says *when*.
- **Caveats:** low exposure means modest absolute CAGR on the index itself; edge has decayed since ~2010 on some tests (one 2024–2026 sample showed only ~30% win rate); mean-reversion tail risk (rare large losers offset many small winners).
- **Citations:** [QuantifiedStrategies RSI-2 guide](https://www.quantifiedstrategies.com/rsi-2-strategy/), [RSI2 on SPY backtest](https://www.quantifiedstrategies.com/rsi2-on-spy/), [Alvarez: double returns with a simple rule change](https://alvarezquanttrading.com/blog/rsi2-strategy-double-returns-with-a-simple-rule-change/), [StockCharts ChartSchool RSI(2)](https://chartschool.stockcharts.com/table-of-contents/trading-strategies-and-models/trading-strategies/rsi-2)

### 2. 5-min Opening Range Breakout + Relative Volume ("Stocks in Play") + ATR stops — best-documented intraday combo
- **Components & rules (Zarattini, Barbon & Aziz 2024):** each morning screen for "Stocks in Play" — top-20 stocks by **relative volume** (day's early volume vs 14-day average). Trade the direction of the first 5-minute bar's move on a break of the opening range; stop at the opposite side of the range (ATR-scaled risk, fixed fractional sizing); exit end of day.
- **Published numbers:** 2016–2023 US equities: **>1,600% total net return, Sharpe 2.81, annualized alpha ~36%**. Independent QuantConnect replication: **Sharpe 2.4, beta ≈ 0**; 17 of 25 parameter combinations beat benchmark Sharpe.
- **Why the components complement:** the opening range provides a *price-structure trigger*; relative volume is an orthogonal *attention/liquidity* signal identifying stocks with genuine news-driven order flow (breakouts on ordinary volume fail far more often); ATR sizing normalizes risk per trade across volatile names.
- **Caveats:** high turnover — extremely sensitive to commissions/slippage assumptions; shorting hard-to-borrow gappers may be infeasible; strategy capacity is limited; post-publication live decay unknown.
- **Citations:** [Concretum Group paper page](https://concretumgroup.com/a-profitable-day-trading-strategy-for-the-u-s-equity-market/), [QuantConnect replication](https://www.quantconnect.com/research/18444/opening-range-breakout-for-stocks-in-play/), [QuantifiedStrategies write-up](https://www.quantifiedstrategies.com/stocks-in-play-trading-strategy-day-trading/)

### 3. QQQ 5-minute ORB + 10R profit target + stop at range extreme (Zarattini & Aziz 2023)
- **Components & rules:** direction of first 5-min QQQ bar → enter at start of second bar; stop-loss at first-bar low (long) / high (short); profit target 10× risk; flat by close; max 4x leverage, $0.0005/share commission assumed.
- **Published numbers:** 2016–2023: **+1,484% vs +169% for buy-and-hold QQQ**. Low win rate (~25%) with occasional large winners — expectancy driven by the 10R asymmetric target.
- **Why the components complement:** opening range = intraday momentum/consensus signal; the range-based stop + 10R target impose a *volatility-scaled asymmetric payoff* — the "combination" is price trigger + risk architecture rather than two oscillators.
- **Caveats (serious):** independent replication (Brusco, GitHub) found **net PnL crosses zero at ~2.2¢/share slippage** vs QQQ's ~1¢ spread — thin margin; heavy leverage dependence; low win rate is psychologically hard.
- **Citations:** [SSRN 4416622 replication + stress test](https://github.com/giovannibrusco/zarattini-2023-orb-qqq), [CXO Advisory review](https://www.cxoadvisory.com/technical-trading/day-trading-with-an-opening-range-breakout-strategy/), [danfin.net ORB research summary](https://danfin.net/opening-range-breakout-research)

### 4. "Double Seven" — 200-day SMA + 7-day low entry / 7-day high exit (Connors & Alvarez)
- **Components & rules:** SPY above 200-day SMA; buy on a close at a 7-day low; sell on a close at a 7-day high. From *Short-Term Trading Strategies That Work* (2008).
- **Published numbers:** SPY since 1993: **154 trades, 82.5% win rate, avg +1.18%/trade** (one test); another longer test: 1,189 trades, avg **+0.63%/trade** (before costs). Smooth equity curve 1990–2024, but low trade frequency → total return below buy-and-hold.
- **Why the components complement:** N-day-low entry is a pure price-based oversold trigger (no oscillator parameters to overfit); the 200-day SMA again supplies regime context so weakness is bought only in uptrends.
- **Caveats:** doesn't beat buy-and-hold on absolute return; no stop-loss in original rules (open-ended downside while waiting for the 7-day high).
- **Citations:** [QuantifiedStrategies Double Seven backtest](https://www.quantifiedstrategies.com/larry-connors-double-seven-strategy-does-it-still-work/), [Murtazin independent backtest](https://ayratmurtazin.beehiiv.com/p/backtest-result-for-larry-connors-double-7-strategy), [TheRobustTrader review](https://therobusttrader.com/larry-connors-double-seven-strategy/)

### 5. MACD + RSI confluence (momentum + overbought/oversold confirmation)
- **Components & rules (QuantifiedStrategies variant):** MACD signal used with an RSI mean-reversion filter — enter when MACD momentum aligns with RSI oversold/overbought reversal; exit on opposite condition.
- **Published numbers:** **73% win rate over 235 trades, avg +0.88%/trade including commissions and slippage** (QuantifiedStrategies). Academic support: arXiv comparative study of MACD strategies on Dow/Nasdaq/S&P stocks 2015–2021 found **win rate improves when MACD is combined with RSI** vs MACD alone (MACD-only accuracy ~52% in a separate effectiveness study).
- **Why the components complement:** MACD is a smoothed *trend/momentum direction* signal (lagging); RSI adds a *stretch/timing* dimension (leading), filtering MACD's many whipsaw crossovers in ranges.
- **Caveats:** both are price-derived (correlated inputs — less orthogonal than trend+volume combos); parameters (12/26/9, RSI period) are heavily mined; academic accuracy studies use inconsistent definitions.
- **Citations:** [QuantifiedStrategies MACD+RSI (73% win rate)](https://www.quantifiedstrategies.com/macd-and-rsi-strategy/), [arXiv 2206.12282 comparative MACD study](https://arxiv.org/abs/2206.12282)

### 6. Internal Bar Strength (IBS) + RSI / Bollinger mean reversion
- **Components & rules:** IBS = (Close − Low)/(High − Low). Buy equity index ETFs when IBS < 0.2 (close near day's low) AND a second oversold condition (low RSI, or close below lower Bollinger Band); exit when IBS > 0.8 or band/RSI reverts.
- **Published numbers:** QuantifiedStrategies "enhanced RSI + IBS" style combo on QQQ: **CAGR 12.7% vs 9% buy-and-hold, only 14% market exposure, 232 trades, 75% win rate, profit factor 3.0, max DD 19.5%, Sharpe 2.85** (vendor-reported). Academic: arXiv 2306.12434 finds IBS-based mean reversion profitable across a 10-year basket of country ETFs. Kinlay and others report IBS "has worked remarkably well over the last 30 years on stocks and stock indices."
- **Why the components complement:** IBS measures *where in the daily range* the close landed (intraday positioning/overreaction), which is statistically distinct from multi-day oscillators like RSI — combining an intra-bar signal with an inter-bar signal is genuine orthogonality.
- **Caveats:** works on equity indices/ETFs, poorly on other asset classes; per-trade edges are small → cost-sensitive; the headline Sharpe 2.85 is a vendor number on low exposure and should be treated as optimistic.
- **Citations:** [QuantifiedStrategies IBS strategies](https://www.quantifiedstrategies.com/internal-bar-strength-ibs-indicator-strategy/), [arXiv 2306.12434 IBS for country ETFs](https://arxiv.org/abs/2306.12434), [Kinlay on IBS](https://jonathankinlay.com/2019/07/the-internal-bar-strength-indicator/), [RSI mean reversion QQQ backtest](https://www.quantifiedstrategies.com/rsi-mean-reversion-trading-strategy/)

### 7. VWAP 2σ band mean reversion + ADX/trend-day regime filter (intraday)
- **Components & rules:** intraday, fade extensions beyond the 2-standard-deviation VWAP band back toward VWAP (target 1σ band or VWAP); only when the day is *not* trending (ADX low / no strong internals trend); skip news names and open/close auctions.
- **Published numbers:** QuantConnect-style test on 100 liquid NASDAQ stocks (2022): shorting at upper 2σ VWAP band ≈ **63% win rate at ~1.5:1**; practitioner consensus: **55–65% win rate with regime filters vs ~45% without** — the filter is what makes it positive-expectancy.
- **Why the components complement:** VWAP bands give a volume-weighted *fair-value anchor + stretch measure*; ADX/trend filter supplies the *regime* dimension — reversion fails precisely on trend days, so the filter removes the fat left tail.
- **Caveats:** mostly practitioner/platform backtests, not peer-reviewed; results are microstructure- and cost-sensitive; trend-day identification in real time is harder than in hindsight. **[WEAKER EVIDENCE]**
- **Citations:** [QuantVPS VWAP backtest guide](https://www.quantvps.com/blog/backtest-vwap-trading-strategy-python), [crosstrade.io VWAP reversion](https://crosstrade.io/learn/trading-strategies/vwap-reversion), [ChartsWatcher VWAP strategies](https://chartswatcher.com/pages/blog/6-powerful-vwap-trading-strategies-for-2025)

### 8. MACD + Bollinger Bands
- **Components & rules (QuantifiedStrategies):** Bollinger Band touch/penetration defines the stretched-price entry zone; MACD confirms momentum turn before entry; exit at middle band or MACD cross.
- **Published numbers:** **78% win rate, avg +1.4%/trade after commissions and slippage** (QuantifiedStrategies, S&P-type universe; full period details behind paywall).
- **Why the components complement:** Bollinger Bands are a *volatility-normalized price-extension* measure; MACD adds momentum-turn *confirmation*, cutting entries into still-falling prices.
- **Caveats:** vendor backtest with limited public detail; both indicators derive from the same close series. **[WEAKER EVIDENCE]**
- **Citation:** [QuantifiedStrategies MACD + Bollinger (78%)](https://www.quantifiedstrategies.com/macd-and-bollinger-bands-strategy/)

### 9. Cumulative RSI(2) + trend filter (Connors "Cumulative RSI"; Quantitativo test)
- **Components & rules:** sum RSI(2) over the last 2 days; buy when cumulative RSI < 35 (stock above long MA); sell when it recovers. Tested on Nasdaq stocks/indices.
- **Published numbers:** Quantitativo: cumulative version **Sharpe ≈ 1.18, better risk-adjusted return and lower drawdown than vanilla RSI(2)** at similar annual return; but mean max DD across experiments ~42% (worst 74%) — high without further risk overlay. Volatility-adjusted (ATR-inverse) sizing lifted Sharpe ~1.1 → **~1.4** in a related test.
- **Why the components complement:** cumulative RSI requires *persistent* oversold pressure (multi-day), reducing one-bar noise; the MA filter adds regime; ATR sizing adds a volatility dimension to the same signal.
- **Caveats:** drawdowns still large; blog-grade research, though transparent.
- **Citations:** [Quantitativo: cumulative RSI](https://www.quantitativo.com/p/squeezing-more-profits-with-cumulative), [Quantitativo: trading the mean reversion curve](https://www.quantitativo.com/p/trading-the-mean-reversion-curve)

### 10. Bollinger Bands + RSI (classic textbook combo) — **[NEGATIVE/CONTESTED EVIDENCE — included as a warning]**
- **Components & rules:** buy when price closes below lower Bollinger Band AND RSI < 30; sell at middle band / RSI > 70.
- **Published numbers:** Trading Rush's 100-trade forward test: Bollinger ~**55%** win rate and RSI ~**49%** at 1.5:1 reward/risk — the *combined* version "doesn't give a profitable win rate you can make money with long-run": many consecutive losses once markets trend. It performed acceptably only in wide sideways ranges.
- **Lesson:** two mean-reversion indicators measuring the *same* stretch add confirmation lag, not orthogonal information — this combo ranks last precisely because it illustrates the redundancy failure mode. Adding a trend/regime filter (as in #1, #6) is what rescues band/oscillator reversion.
- **Citations:** [Trading Rush 100-trade test](https://tradingrush.net/bollinger-bands-rsi-trading-strategy-tested-100-times-will-this-make-profit-for-you/), [QuantifiedStrategies 12 Bollinger strategies](https://www.quantifiedstrategies.com/bollinger-bands-trading-strategy/)

---

## SECTION 2 — MEDIUM-TERM (weeks to months)

The evidence-backed pattern here is **momentum ranking + trend filter + volatility-based position sizing**, and **breakout + ATR risk (trend following)**.

### 1. Clenow "Stocks on the Move": regression momentum + dual MA filters + ATR sizing — best-documented medium-term multi-indicator system
- **Components & rules:** rank S&P 500 stocks by annualized 90-day exponential regression slope × R² (volatility-adjusted momentum); buy top-ranked only if (a) S&P 500 index > 200-day SMA (market regime filter), (b) stock > its 100-day MA, (c) no >15% gap in past 90 days; position size = AccountValue × 0.001 / ATR(20) (equal risk per position); sell when stock leaves top 20% or breaks its 100-day MA; rebalance twice monthly; holds 10–30 stocks.
- **Published numbers:** Book backtest (1999–2014): ~**12%+ CAGR with roughly half the market's drawdown** through two bear markets. Independent replications: Teddy Koker/QuantConnect era tests ≈ **9% CAGR, max DD ~11%, Sharpe ~1.07** (slightly below S&P CAGR in a strong bull decade but with far lower drawdown); TuringTrader maintains a live-tracked version.
- **Why the components complement:** four orthogonal layers — cross-sectional *momentum* (what to buy), index-level *regime* (whether to be in the market), stock-level *trend* (individual confirmation), and *ATR sizing* (volatility normalization). R²-weighting adds a smoothness/quality dimension that penalizes gap-driven momentum.
- **Caveats:** underperforms raw index in relentless bull markets (it's a risk-adjusted, not raw-return, winner); twice-monthly rebalancing has real turnover costs; regression-momentum parameters are one of many reasonable choices.
- **Citations:** [Teddy Koker replication](https://teddykoker.com/2019/05/momentum-strategy-from-stocks-on-the-move-in-python/), [TuringTrader tracked portfolio](https://www.turingtrader.com/portfolios/clenow-stocks-on-the-move/), [QuantConnect implementation](https://www.quantconnect.com/forum/discussion/10493/andreas-clenow-momentum-strategy-using-framework-from-stocks-on-the-move-book/), [Nifty 500 replication](https://utkaldesai.wordpress.com/2020/05/14/backtesting-andreas-clenows-stocks-on-the-move-on-nifty-500/)

### 2. Risk-managed momentum: 12-1 cross-sectional momentum + realized-volatility scaling (Barroso & Santa-Clara, JFE 2015)
- **Components & rules:** classic 12-month-minus-1-month winner-minus-loser momentum portfolio; scale exposure by the inverse of its own trailing 6-month realized variance to a 12% volatility target.
- **Published numbers (1927–2011, US equities, peer-reviewed):** Sharpe **0.53 → 0.97** (nearly doubled); excess kurtosis **18.24 → 2.68**; skewness **−2.47 → −0.42**; momentum crashes (1932, 2009) essentially eliminated.
- **Why the components complement:** momentum is the *return* signal; realized volatility is a *risk-state* signal that forecasts momentum crashes (which cluster in high-vol rebounds). Vol is statistically orthogonal to the ranking signal — a textbook case of combining a return predictor with a risk predictor.
- **Caveats:** long/short academic construction (shorting costs ignored); factor-level, not a retail "chart indicator" system — but ATR/vol-scaling is the practical retail translation.
- **Citations:** [SSRN — Momentum Has Its Moments](https://papers.ssrn.com/sol3/papers.cfm?abstract_id=2041429), [JFE 116(1) 111-120](https://www.sciencedirect.com/science/article/abs/pii/S0304405X14002566), [Alpha Architect review](https://alphaarchitect.com/risk-of-momentum-crashes/)

### 3. Golden Cross (50/200 SMA) on S&P 500 — the benchmark trend/regime crossover
- **Components & rules:** long when 50-day SMA > 200-day SMA; exit (or go defensive) on death cross. A crossover *is* a two-indicator combination (fast trend vs slow trend).
- **Published numbers (QuantifiedStrategies, S&P 500 1960–2026, 66 years):** 33 trades, **79% win rate (26/33)**, avg **+15.8%/trade**, CAGR **6.8% vs 7.2% buy-and-hold**, but invested only **~70% of the time** with max DD **33% vs 56%** — i.e., ~95% of the return at ~60% of the drawdown.
- **Why the components complement:** the 50-day captures cyclical swings, the 200-day the secular regime; requiring agreement suppresses noise at the cost of lag.
- **Caveats:** whipsaws in sideways markets; underperforms raw buy-and-hold on absolute return; signal lag means late entries after big rallies.
- **Citations:** [QuantifiedStrategies Golden Cross backtest](https://www.quantifiedstrategies.com/golden-cross-trading-strategy/), [substack version](https://quantifiedstrategies.substack.com/p/golden-cross-trading-strategy-guidebacktest-e37), [TOS Indicators 20-yr test](https://tosindicators.com/research/golden-cross-trading-strategy-20-year-backtest-results)

### 4. Turtle rules: Donchian channel breakout + ATR ("N") position sizing & stops
- **Components & rules:** enter on 20-day (System 1) or 55-day (System 2) Donchian channel breakout; initial stop 2×ATR(20) ("2N"); risk ~1% of equity per unit; pyramid up to 4 units at ½N intervals; exit on 10/20-day opposite breakout. Diversified futures.
- **Published numbers:** Original program (1983–88) famously compounded ~80%/yr (anecdotal, verified only via participant accounts). Modern published tests: a Donchian trend variant produced **29.4% CAGR** (and a time-exit variant 57.2%) on crypto data; typical equity-curve max drawdowns **20–30%** with 6–18-month underwater periods; most modern replications on futures show the *raw* 20-day system degraded post-1990s while the 55-day + ATR framework retains positive expectancy as generic trend following.
- **Why the components complement:** Donchian breakout = pure *price-trend trigger* with no parameters to smooth; ATR supplies the *volatility* dimension for both stop placement and sizing, making risk uniform across markets — the sizing rule, not the entry, is widely credited with the system's survival.
- **Caveats:** low win rate (~35–40%); profitability concentrated in a few big trends; anecdotal 1980s returns are not a modern backtest; crypto-based modern numbers don't transfer to equities.
- **Citations:** [QuantifiedStrategies Turtle position sizing](https://www.quantifiedstrategies.com/position-sizing-in-a-turtle-trading-system/), [Papers With Backtest — modernising Turtle](https://paperswithbacktest.com/strategies/turtle-trading-strategy), [Gate Research Turtle backtest](https://www.gate.com/learn/articles/gate-research-turtle-trading-rules-classic-system-with-annual-returns-up-to-62-71/10867)

### 5. Quantpedia Active Dual Momentum GTAA: 10-week + 25-week momentum ensemble
- **Components & rules:** diversified ETF universe; each week pick 3 ETFs by 10-week momentum and 3 by 25-week momentum; weight sub-strategies 50/50; weekly rebalance.
- **Published numbers:** Quantpedia backtest: **Sharpe and Calmar ratios ≈ 0.9**, lower drawdowns than the equal-weight benchmark.
- **Why the components complement:** two lookback horizons of the *same* signal class still diversify — fast momentum catches turns, slow momentum avoids noise; the ensemble smooths parameter risk (a mild but real form of orthogonality: timescale diversification).
- **Caveats:** Quantpedia's own construction (not peer-reviewed); weekly rebalancing costs matter.
- **Citation:** [Quantpedia Active Dual Momentum GTAA](https://quantpedia.com/active-dual-momentum-gtaa-strategy/)

### 6. 52-week-high proximity + momentum ranking (George & Hwang 2004)
- **Components & rules:** rank stocks by closeness of price to their trailing 52-week high; buy the top decile/quintile, short the bottom; monthly rebalance, 6-month holding.
- **Published numbers (peer-reviewed, Journal of Finance):** **+0.45%/month** US long-short return; international replication: **0.60–0.94%/month**, profitable in 18 of 20 markets (significant in 10); one public backtest Sharpe **≈ 0.41**; robust to Fama-French factors, no long-run reversal.
- **Why the components complement:** the 52-week high is an *anchoring/price-level* signal distinct from past-return momentum — the paper shows it *subsumes* return momentum, and combining the two ranking dimensions improves stability. Practitioners pair it with a market-regime filter to dodge momentum crashes.
- **Caveats:** long-short academic construct; crashes hard in regime reversals (2009) unless combined with a trend filter or vol scaling (see #2).
- **Citations:** [ScienceDirect international 52-wk-high study](https://www.sciencedirect.com/science/article/abs/pii/S0261560610001099), [Quantpedia 52-week high effect](https://quantpedia.com/strategies/52-weeks-high-effect-in-stocks), [Backtest of George-Hwang](https://www.backtestedstrategies.com/strategies/52-week-high-momentum-backtest/)

### 7. MA crossover + ADX trend-strength filter
- **Components & rules:** take moving-average crossover signals only when ADX(14) > 20–25 (trend strength confirmation); stand aside when ADX low.
- **Published numbers:** S&P 500 test 2000–2023: **win rate 64% vs 51%** for crossovers alone; ADX filter **eliminated ~38% of whipsaw losses**. BUT: a multi-asset EMA-crossover test found the ADX-filtered version *underperformed* unfiltered crossovers in most scenarios (over-restrictive), and forex results were poor (profit factors 0.67–0.89).
- **Why the components complement:** crossover = trend *direction*; ADX = trend *existence/strength* — direction signals are worthless in non-trending regimes, so ADX supplies the missing regime dimension.
- **Caveats:** evidence is genuinely mixed across asset classes and vendors; ADX lags badly at trend starts. **[WEAKER EVIDENCE — asset-class dependent]**
- **Citations:** [quant-signals ADX strategy test](https://quant-signals.com/adx-trading-strategy/), [ForexTester ADX+EMA study](https://forextester.com/blog/adx-14-ema-strategy/)

### 8. Breakout + relative volume confirmation (swing horizon)
- **Components & rules:** buy resistance/channel breakouts only when volume ≥1.5–2× average (RVOL filter); optionally OBV making new highs with price.
- **Published numbers:** 1,872-breakout study across 50 S&P 500 stocks (2024–2026): RVOL **1.5–2.0** bucket best — **58.8% three-day follow-through, +0.76% average 5-day return**; low-volume breakouts failed more often. QuantifiedStrategies OBV+RSI combos on SPY report "reasonable profit factors and decent win rates" (numbers gated).
- **Why the components complement:** price breakout = *what* is happening; volume = *who/how much conviction* — volume is the only commonly available non-price data series, making it the most orthogonal confirmation input available to a technical system.
- **Caveats:** short recent sample (2024–2026); effect size modest; OBV numbers not fully public. **[WEAKER EVIDENCE]**
- **Citations:** [ForexTester volume analysis](https://forextester.com/blog/volume-analysis-trading/), [QuantifiedStrategies OBV strategy](https://www.quantifiedstrategies.com/on-balance-volume-strategy/), [LuxAlgo volume-breakout research](https://www.luxalgo.com/blog/how-volume-confirms-breakouts-in-trading/)

### 9. Elder Triple Screen: weekly MACD-histogram trend + daily oscillator pullback + intraday breakout entry
- **Components & rules:** Screen 1 — weekly MACD histogram slope defines the "tide" (trade only in its direction); Screen 2 — daily oscillator (Force Index 2-day EMA, or Stochastic) signals a counter-trend pullback ("wave"); Screen 3 — trailing buy-stop above the prior day's high executes only if the trend resumes.
- **Published numbers:** essentially **none that are rigorous and public** — QuantifiedStrategies attempted a backtest and qualitative reviews note it tracked the 2020–2022 regimes correctly, but no CAGR/Sharpe/win-rate table is published. Included because it is the archetype of multi-timeframe trend+oscillator combination that the quantified systems above (e.g., #1 short-term, #1 medium-term) implement in testable form.
- **Caveats:** discretionary elements resist backtesting; treat as a framework, not a proven system. **[WEAKER EVIDENCE — framework only]**
- **Citations:** [QuantifiedStrategies triple screen backtest](https://www.quantifiedstrategies.com/alexander-elder-triple-screen-strategy/), [TradingStrategyGuides overview](https://tradingstrategyguides.com/alexander-elder-trading-strategy-the-triple-screen/)

### 10. Bollinger Band squeeze (volatility contraction) + breakout direction + volume
- **Components & rules:** identify BandWidth at multi-month lows (squeeze = volatility compression); trade the subsequent band breakout, confirmed by volume/RVOL; ATR stop.
- **Published numbers:** QuantifiedStrategies published a squeeze backtest with "performance insights" (full metrics gated); the volume-confirmation numbers from #8 apply to the breakout leg. Public evidence is thinner than the combo's popularity suggests. **[WEAKER EVIDENCE]**
- **Why the components complement:** volatility contraction (statistical) + price breakout (directional) + volume (participation) are three genuinely different measurement types.
- **Citations:** [QuantifiedStrategies Bollinger squeeze backtest](https://www.quantifiedstrategies.com/bollinger-band-squeeze-strategy/), [12 Bollinger strategies backtested](https://www.quantifiedstrategies.com/bollinger-bands-trading-strategy/)

---

## SECTION 3 — LONG-TERM (months to years)

The evidence-backed pattern is **absolute momentum / long MA regime filter + relative momentum selection + (optionally) volatility targeting**, applied monthly across asset classes. This horizon has the strongest evidence in the entire study — century-long samples and peer review.

### 1. Antonacci Dual Momentum / GEM: 12-month absolute momentum + relative momentum — best risk-adjusted documented combo
- **Components & rules:** monthly: if S&P 500 12-month excess return > T-bills (absolute momentum = trend filter), hold whichever of S&P 500 / ACWI ex-US has the higher 12-month return (relative momentum); else hold aggregate bonds.
- **Published numbers:**
  - Book backtest 1974–2013: **17.43% CAGR, Sharpe 0.87, max DD −22.7%** vs ACWI 8.85% CAGR, Sharpe 0.22, DD −60.2%. Relative momentum alone: 14.4% CAGR / DD −53.1%; absolute momentum alone: 12.7% / −23.8% — the *combination* beats both components.
  - Independent long-run test 1986–2026 (40.3 yrs): **12.3% CAGR, Sharpe 0.98, max DD −33.7%**.
  - Antonacci's extended backtest to 1950 confirms the pattern.
- **Why the components complement:** relative momentum picks the *strongest asset* (cross-sectional return signal); absolute momentum decides *whether to be in risk assets at all* (time-series regime signal). They answer different questions and fail at different times — the pairing is the cleanest published demonstration of signal orthogonality.
- **Caveats:** post-publication out-of-sample (2014–2024) lagged a 60/40 portfolio — the drawdown edge is "mostly a 2008 story"; monthly signal = whipsaw risk in V-shaped crashes (2020); concentrated single-asset holdings.
- **Citations:** [Antonacci extended backtest](https://www.optimalmomentum.com/extended-backtest-of-global-equities-momentum/), [CXO Advisory notes](https://www.cxoadvisory.com/momentum-investing/a-few-notes-on-dual-momentum-investing/), [Quant4Free out-of-sample audit](https://quant4free.com/analysis/dual-momentum/), [Newfound fragility study](https://blog.thinknewfound.com/2019/01/fragility-case-study-dual-momentum-gem/), [QuantifiedStrategies dual momentum backtest](https://www.quantifiedstrategies.com/dual-momentum-trading-strategy/)

### 2. Faber GTAA: 10-month SMA regime filter × 5-asset-class diversification
- **Components & rules:** five sleeves at 20% each (US stocks, foreign stocks, 10-yr bonds, REITs, commodities); monthly, hold each sleeve if price > 10-month SMA, else that sleeve to T-bills.
- **Published numbers (SSRN paper, one of the most-downloaded ever):**
  - 1973–2012: **10.5% CAGR vs 9.9% buy-and-hold, Sharpe ~0.6 (vs ~0.2s), max DD −9.4% vs −46%** — drawdown cut ~80%, only one losing year worse than −1%.
  - S&P-only timing leg: 1901–2012: 10.2% ann., Sharpe 0.55 vs buy-and-hold; 1972–2005 original: 11.7% CAGR, Sharpe 0.81.
  - Out-of-sample 2006–2025: Sharpe **0.68**, CAGR 6.05%, max DD −11.7% (through GFC, COVID, 2022) — drawdown control persisted even as raw CAGR fell.
- **Why the components complement:** the 10-month SMA is a per-asset *time-series trend* signal; the 5-way allocation adds *cross-asset diversification* that no single-asset indicator can provide. Trend filtering converts diversification's weakness (everything falls together in crises) into strength (each sleeve exits independently).
- **Caveats:** underperforms in strong bull runs and whipsaw years (2011, 2015-16); mostly a drawdown-reduction technology, not a return-enhancement one; taxes/turnover on monthly switches.
- **Citations:** [Faber SSRN paper](https://mebfaber.com/wp-content/uploads/2016/05/SSRN-id962461.pdf), [original whitepaper](https://www.trendfollowing.com/whitepaper/CMT-Simple.pdf), [Faber 2013 update](https://mebfaber.com/2013/06/08/qtaa-update-global-tactical-5/), [CXO Advisory long-sample review](https://www.cxoadvisory.com/technical-trading/long-term-outperformance-from-trends-defined-by-moving-averages/), [Concretum out-of-sample](https://concretumgroup.substack.com/p/global-tactical-asset-allocation)

### 3. Multi-horizon time-series momentum ensemble: 1-month + 3-month + 12-month trend, vol-weighted (AQR "A Century of Evidence")
- **Components & rules:** across 67 futures markets (equities, bonds, commodities, FX), go long/short each market by the sign of its 1-, 3-, and 12-month past return (equal-weighted ensemble), position-sized inversely to volatility.
- **Published numbers (1880–2016, 137 years):** positive average return in **every one of 67 markets**; average per-market Sharpe ≈ 0.4; the diversified portfolio delivered **positive returns in every decade since 1880**, with portfolio-level Sharpe ≈ 0.8 gross and still attractive **net of simulated costs and 2-and-20 fees**; low correlation to stocks/bonds, historically strong in equity bear markets ("crisis alpha").
- **Why the components complement:** three lookbacks = timescale diversification of the same trend signal; volatility weighting adds the risk dimension; 67 markets add cross-sectional diversification. No single component survives 137 years — the ensemble does.
- **Caveats:** requires futures/leverage infrastructure; Sharpe has compressed in recent decades; gross-vs-net gap matters at retail scale.
- **Citations:** [AQR paper page](https://www.aqr.com/Insights/Research/Journal-Article/A-Century-of-Evidence-on-Trend-Following-Investing), [PDF](https://www.trendfollowing.com/whitepaper/Century_Evidence_Trend_Following.pdf), [Moskowitz-Ooi-Pedersen Time Series Momentum, JFE 2012](https://www.sciencedirect.com/science/article/pii/S0304405X11002613)

### 4. 12-month time-series momentum + volatility scaling (Moskowitz/Ooi/Pedersen + Barroso-Santa-Clara overlay)
- **Components & rules:** long assets with positive trailing 12-month excess return, short negative; scale positions to constant ex-ante volatility (e.g., 12% target from trailing realized variance).
- **Published numbers:** TSMOM (JFE 2012): 12-month past return positively predicts returns in **all 58 futures contracts tested** over 25+ years; diversified TSMOM portfolio Sharpe > 1 gross before the 2010s. Vol-managed overlay evidence: Sharpe **0.53 → 0.97**, skew −2.47 → −0.42 (equity momentum, 1927–2011). Quantpedia's review: combining risk management with momentum timing "practically eliminates negative skewness and significantly reduces tail risk."
- **Why the components complement:** identical logic to medium-term #2, at the asset-class level: a return predictor (trend) plus a risk predictor (variance) that are nearly uncorrelated with each other.
- **Caveats:** academic constructions; recent-decade decay in TSMOM raw Sharpe; leverage needed for vol targeting.
- **Citations:** [Time Series Momentum (JFE 2012)](https://www.sciencedirect.com/science/article/pii/S0304405X11002613), [SSRN Momentum Has Its Moments](https://papers.ssrn.com/sol3/papers.cfm?abstract_id=2041429), [Quantpedia TSMOM entry](https://quantpedia.com/strategies/time-series-momentum-effect)

### 5. Golden Cross regime investing (50/200 SMA, hold-through-signal)
- Same system as medium-term #3 but held for months–years per signal (avg trade +15.8% over multi-month holds; 79% win rate; DD 33% vs 56% B&H over 1960–2026). At the long horizon it functions as a poor-man's absolute-momentum filter, and its numbers are directly comparable to (slightly worse than) the 10-month SMA rule.
- **Citations:** [QuantifiedStrategies Golden Cross](https://www.quantifiedstrategies.com/golden-cross-trading-strategy/)

### 6. TSMOM sign + moving-average trend agreement (Marshall et al.)
- **Components & rules:** take 12-month momentum (SIGN) positions only when a moving-average trend rule (TREND) agrees; academic literature ("Time series momentum and moving average trading rules") shows the two rule families generate largely overlapping but *not identical* signals — MA rules trigger earlier, sign-of-return rules whipsaw less.
- **Published numbers:** the combined/agreement approach improves risk-adjusted performance vs either alone in the studied futures sample; precise Sharpe deltas vary by market (paper gated — request-PDF only). **[WEAKER EVIDENCE — direction clear, magnitudes gated]**
- **Why the components complement:** two different *estimators of the same latent trend* — agreement filters estimation noise (like #5 in medium-term, timescale/estimator ensembling).
- **Citations:** [ResearchGate — TS momentum and MA trading rules](https://www.researchgate.net/publication/305482956_Time_series_momentum_and_moving_average_trading_rules), [CME improving-TSMOM paper](https://www.cmegroup.com/education/files/improving-time-series-momentum-strategies.pdf)

### 7. GTAA "Aggressive" — Faber trend filter + top-N momentum selection
- **Components & rules:** Faber's own extension: within the (expanded 13-asset) GTAA universe, hold only the top 3 assets by blended 1/3/6/12-month momentum, *and* only if above their 10-month SMA — i.e., dual momentum built on the GTAA chassis.
- **Published numbers:** Faber's 2013 update reports the aggressive top-3 version raising CAGR several points above GTAA-5 (roughly mid-to-high teens over 1973–2012 in his tables) at moderately higher drawdown. Precise table values were not independently verifiable from this environment. **[WEAKER EVIDENCE — author-reported, magnitudes not re-verified here]**
- **Why the components complement:** identical orthogonality story to GEM (#1): time-series filter (10-mo SMA) + cross-sectional selector (multi-horizon momentum) + multi-asset universe.
- **Citations:** [Faber QTAA update](https://mebfaber.com/2013/06/08/qtaa-update-global-tactical-5/), [7 Circles GTAA review](https://the7circles.uk/tactical-asset-allocation-meb-faber/)

*(Only 7 combinations at this horizon have publication-grade numbers; a top-10 would require padding with variants (e.g., 12-month ROC + 200-day filter on sector ETFs, Keller's VAA/PAA) whose public documentation was not directly verifiable in this session — omitted rather than fabricated.)*

---

## Cross-Horizon Comparison Table

| Horizon | Best-evidenced combo | Core orthogonal pairing | Headline published numbers | Evidence grade |
|---|---|---|---|---|
| **Short (intraday)** | 5-min ORB + relative volume + ATR stops (Zarattini et al. 2024) | Price trigger + volume/attention + volatility sizing | Sharpe **2.81**, ~36% ann. alpha, 2016–2023; replicated at Sharpe 2.4 | Working paper + independent replication; cost-sensitive |
| **Short (1–10 days)** | RSI(2) < 10 + 200-day SMA (Connors) | Fast overreaction oscillator + slow regime filter | **73–75% win rate**, ~0.9%/trade, DD 31%, 18% exposure (SPY 1993–2024) | Multiple vendors + 15 yrs of tests; decayed post-2010 |
| **Medium (weeks–months)** | Clenow regression momentum + 200d index / 100d stock MA + ATR sizing | Cross-sectional momentum + 2 regime filters + vol sizing | ~**12% CAGR** book (1999–2014); replication 9% CAGR / **DD 11%** / Sharpe 1.07 | Book + 3 independent replications |
| **Medium (factor-level)** | 12-1 momentum + realized-vol scaling (Barroso–Santa-Clara) | Return predictor + risk predictor | Sharpe **0.53 → 0.97**, skew −2.5 → −0.4 (1927–2011) | Peer-reviewed (JFE) — strongest medium-term evidence |
| **Long (months–years)** | GEM dual momentum: 12-mo absolute + relative momentum | Time-series trend + cross-sectional selection | **17.4% CAGR, Sharpe 0.87, DD −22.7%** (1974–2013); 12.3%/0.98/−33.7% over 1986–2026 | Book + long replications; weaker out-of-sample post-2014 |
| **Long (allocation)** | Faber 10-month SMA × 5 asset classes | Per-asset trend filter + cross-asset diversification | **10.5% CAGR, DD −9.4% vs −46%** (1973–2012); OOS Sharpe 0.68 (2006–2025) | SSRN paper + 1901–2012 and OOS confirmation |
| **Long (institutional)** | 1/3/12-mo TSMOM ensemble + vol weighting (AQR) | Timescale ensemble + vol sizing + 67-market diversification | Positive **every decade since 1880**; attractive net-of-fee Sharpe | 137-year study — best sample depth of all |

**Pattern across horizons:** the winning template is invariant — **one slow regime/trend signal + one fast entry/selection signal + one volatility-based risk rule.** Only the timescales change: (200-day SMA + RSI2 + fixed stops) → (200/100-day MA + momentum rank + ATR sizing) → (10/12-month trend + relative momentum + vol targeting).

---

## Key Principles: Why Combinations Beat Single Indicators

1. **Signal orthogonality is the entire game.** Combinations add value only when components measure *different things*: trend vs stretch (SMA + RSI2), price vs volume (ORB + RVOL), return vs risk (momentum + realized vol), time-series vs cross-section (absolute + relative momentum), inter-bar vs intra-bar (RSI + IBS). GEM's decomposition is the cleanest proof: absolute momentum alone 12.7% CAGR/−24% DD, relative alone 14.4%/−53% DD, combined 17.4%/−22.7% — the combination dominates both parents because each covers the other's failure mode.
2. **Regime filtering is the highest-value single addition.** Almost every documented improvement comes from adding a slow trend filter to a fast signal: the 200-day SMA turns RSI(2) dip-buying from bear-market poison into a 75%-win-rate system; the ADX filter lifted MA-crossover win rate 51% → 64%; VWAP fading goes from ~45% to 55–65% win rate with a trend-day screen; vol scaling erased momentum's −2.5 skew. Mean-reversion and momentum signals are *conditionally* profitable — the filter supplies the condition.
3. **Confirmation reduces false positives — at the cost of lag and fewer trades.** Volume confirmation (RVOL 1.5–2×) measurably raises breakout follow-through (58.8% vs lower buckets); MACD+RSI beats MACD alone on win rate. But over-restrictive confirmation destroys edge: the ADX+EMA multi-asset test *underperformed* unfiltered crossovers in most scenarios because it filtered out winners along with whipsaws.
4. **Redundant confirmation is a trap.** Bollinger+RSI — two oscillators reading the same price stretch — failed a 100-trade forward test outright. Stacking correlated indicators adds lag and complexity, not information. Ask of every added indicator: *what data dimension does it read that the others don't?* (Volume, volatility, breadth, and a different timescale are the legitimate answers; a second price oscillator usually is not.)
5. **Diminishing returns and curve-fitting beyond 2–3 components.** Every top-ranked system above uses two or three signal families plus a risk rule — none uses five. Each added parameterized indicator multiplies the search space and shrinks effective sample size; the documented decay of published systems (RSI2 win rate ~30% in one 2024–26 sample, GEM lagging 60/40 post-2014, original Turtle rules degraded) shows even honest 2-signal systems partially mean-revert to zero edge after publication. Prefer parameter-light components (N-day lows, sign of 12-month return, Donchian channels) and demand out-of-sample or replication evidence — the systems that survived (Faber 1901–2012 + OOS 2006–2025, AQR 1880–2016) are exactly the parameter-light ones.
6. **The risk rule is a "combination" too — often the most important one.** ATR/vol-based sizing is what made the Turtles, Clenow, and risk-managed momentum work; Barroso & Santa-Clara doubled Sharpe *without touching the entry signal*. If forced to add only one thing to a single-indicator system, published evidence says add volatility sizing or a trend regime filter before any second entry indicator.

---

## Source Index (primary URLs)

- QuantifiedStrategies: RSI-2 (https://www.quantifiedstrategies.com/rsi-2-strategy/), Double Seven (https://www.quantifiedstrategies.com/larry-connors-double-seven-strategy-does-it-still-work/), MACD+RSI (https://www.quantifiedstrategies.com/macd-and-rsi-strategy/), MACD+Bollinger (https://www.quantifiedstrategies.com/macd-and-bollinger-bands-strategy/), Golden Cross (https://www.quantifiedstrategies.com/golden-cross-trading-strategy/), IBS (https://www.quantifiedstrategies.com/internal-bar-strength-ibs-indicator-strategy/)
- Alvarez Quant Trading: RSI2 rule change (https://alvarezquanttrading.com/blog/rsi2-strategy-double-returns-with-a-simple-rule-change/), Simple mean reversion ideas (https://alvarezquanttrading.com/blog/simple-ideas-for-a-mean-reversion-strategy-with-good-results/)
- Zarattini & Aziz 2023 QQQ ORB: SSRN 4416622; replication https://github.com/giovannibrusco/zarattini-2023-orb-qqq; CXO review https://www.cxoadvisory.com/technical-trading/day-trading-with-an-opening-range-breakout-strategy/
- Zarattini, Barbon & Aziz 2024 Stocks in Play: https://concretumgroup.com/a-profitable-day-trading-strategy-for-the-u-s-equity-market/; QuantConnect replication https://www.quantconnect.com/research/18444/opening-range-breakout-for-stocks-in-play/
- Faber, "A Quantitative Approach to Tactical Asset Allocation": https://mebfaber.com/wp-content/uploads/2016/05/SSRN-id962461.pdf; update https://mebfaber.com/2013/06/08/qtaa-update-global-tactical-5/; CXO 1901–2012 https://www.cxoadvisory.com/technical-trading/long-term-outperformance-from-trends-defined-by-moving-averages/
- Antonacci GEM: https://www.optimalmomentum.com/extended-backtest-of-global-equities-momentum/; CXO https://www.cxoadvisory.com/momentum-investing/a-few-notes-on-dual-momentum-investing/; OOS audit https://quant4free.com/analysis/dual-momentum/
- Moskowitz, Ooi & Pedersen 2012 TSMOM: https://www.sciencedirect.com/science/article/pii/S0304405X11002613
- Hurst, Ooi & Pedersen, "A Century of Evidence on Trend-Following": https://www.aqr.com/Insights/Research/Journal-Article/A-Century-of-Evidence-on-Trend-Following-Investing
- Barroso & Santa-Clara, "Momentum Has Its Moments": https://papers.ssrn.com/sol3/papers.cfm?abstract_id=2041429
- George & Hwang 52-week high: https://quantpedia.com/strategies/52-weeks-high-effect-in-stocks; international study https://www.sciencedirect.com/science/article/abs/pii/S0261560610001099
- Clenow replications: https://teddykoker.com/2019/05/momentum-strategy-from-stocks-on-the-move-in-python/; https://www.turingtrader.com/portfolios/clenow-stocks-on-the-move/
- Quantpedia Active Dual Momentum GTAA: https://quantpedia.com/active-dual-momentum-gtaa-strategy/
- Quantitativo cumulative RSI: https://www.quantitativo.com/p/squeezing-more-profits-with-cumulative
- Trading Rush Bollinger+RSI 100-trade test: https://tradingrush.net/bollinger-bands-rsi-trading-strategy-tested-100-times-will-this-make-profit-for-you/
- arXiv MACD comparative study: https://arxiv.org/abs/2206.12282; IBS country ETFs: https://arxiv.org/abs/2306.12434
