# Technical Indicators with the Highest ROI and Hit Rate: What Published Backtests Actually Show

**Research date:** 2026-08-20
**Research question:** Which technical indicators have the highest ROI and hit rate, as proven by published backtests?

---

## 1. Methodology note

**What counts as "proven/backtested" here.** An indicator only made this list if at least one of the following exists:

1. A **peer-reviewed academic paper** (Journal of Finance, JFE, Journal of Economic Surveys, etc.) or widely-cited SSRN working paper reporting statistically tested results over a long sample; or
2. A **practitioner backtest with fully disclosed rules and concrete statistics** (number of trades, win rate, average gain per trade, CAGR, drawdown, sample period) from sources that publish reproducible tests — primarily QuantifiedStrategies.com, Alvarez Quant Trading, Quantpedia, StockCharts ChartSchool, and Meb Faber's published papers.

**What was excluded:** marketing claims without trade counts or sample periods, TradingView script claims, and "94% accurate indicator" style content. Claims are labeled by evidence strength: **A** = peer-reviewed + replicated out-of-sample; **B** = credible practitioner backtests with full stats, some independent replication; **C** = mixed or thin evidence.

**Two distinct kinds of "edge" appear below — do not conflate them:**

- **High hit rate, small edge per trade** (short-term mean reversion: RSI(2), IBS, Williams %R): win rates of 70–85%, average gains of 0.5–1.5% per trade, but occasional large losers.
- **Low hit rate, large winners** (trend following: Donchian breakouts, moving averages, momentum): win rates often 35–50%, but risk-adjusted returns that hold up over a century of data.

A high hit rate is *not* the same as a high ROI. The most robust evidence in the entire literature belongs to a *low*-hit-rate family (momentum/trend following).

---

## 2. TOP 10 ranked list (by strength of published evidence)

### #1. Time-series momentum / 12-month rate-of-change (trend following)

- **What it is:** Go long an asset if its trailing 12-month excess return is positive, short (or flat) if negative. This is the academic formalization of the simplest ROC/momentum indicator. Standard parameters: 12-month lookback, monthly rebalance, volatility-scaled positions.
- **Best-documented results:**
  - Moskowitz, Ooi & Pedersen (2012), *"Time Series Momentum"* (Journal of Financial Economics): across **58 futures/forward markets, 1985–2009**, the diversified strategy earned a **Sharpe ratio of ~1.28 (gross)** vs. **0.38 for passive long exposure** to the same universe. The past 12-month return positively predicted the next ~12 months in nearly every instrument.
  - Hurst, Ooi & Pedersen (2017), *"A Century of Evidence on Trend-Following Investing"*: back to **1880 across 67 markets**, positive average returns in **every decade since 1880**, average **net Sharpe ~0.4** after estimated transaction costs and fees, and profits in 8 of the 10 largest equity crisis periods ("crisis alpha").
- **Where it works:** Futures/forwards across equities, bonds, currencies, commodities; monthly-to-weekly timeframes. Best deployed diversified across many markets, not on one asset.
- **Failure modes:** Sharp V-shaped reversals (e.g., 2009, 2020) whipsaw the signal; net-of-cost Sharpe in the modern crowded era (~post-2010 managed-futures industry) is well below the 1985–2009 gross figure; single-market application is far weaker than the diversified portfolio.
- **Sources:** [Moskowitz, Ooi & Pedersen 2012 (NYU Stern PDF)](https://w4.stern.nyu.edu/facdir/lpederse/papers/TimeSeriesMomentum.pdf) · [SSRN](https://papers.ssrn.com/sol3/papers.cfm?abstract_id=2089463) · [Hurst, Ooi & Pedersen, A Century of Evidence (SSRN)](https://papers.ssrn.com/sol3/papers.cfm?abstract_id=2993026) · [Quantpedia: Time Series Momentum Effect](https://quantpedia.com/strategies/time-series-momentum-effect)
- **Evidence strength: A**

### #2. Cross-sectional 12-1 momentum (relative strength)

- **What it is:** Rank stocks by trailing 12-month return **excluding the most recent month** (months t-12 to t-2); buy the top decile, (short the bottom decile), hold 1–3 months. The "12-1" skip-month convention exists because the most recent month mean-reverts.
- **Best-documented results:**
  - Jegadeesh & Titman (1993, Journal of Finance): winner-minus-loser decile portfolios earned **~1% per month risk-adjusted, 1965–1989**; the 12-month formation / 3-month holding variant averaged **~1.31%/month**. All 16 formation/holding combinations tested (3/6/9/12 months) were positive.
  - Out-of-sample: the effect has persisted ~30 years after publication across the US and most international markets (Alpha Architect's 30-year out-of-sample review; the 2022 Springer survey "Momentum: what do we know 30 years after Jegadeesh and Titman").
- **Where it works:** Individual equities (US and international), equity country indices, commodities; monthly rebalancing. It is a *portfolio/relative* signal, not a single-chart entry trigger.
- **Failure modes:** **Momentum crashes** — Daniel & Moskowitz (JFE 2016) document the momentum portfolio losing **~91% in Jun–Aug 1932** and **~73% in three months of 2009**, with strong negative skew; crashes cluster in panic states after market declines when volatility is high. High turnover makes the paper edge sensitive to transaction costs.
- **Sources:** [Foxholm summary of Jegadeesh & Titman 1993](https://foxholm.com/q/research/jegadeesh-titman-momentum/) · [Springer 2022 survey: 30 years after J&T](https://link.springer.com/article/10.1007/s11408-022-00417-8) · [Alpha Architect: 30 years out of sample](https://alphaarchitect.com/momentum-factor-investing-30-years-of-out-of-sample-data/) · [Daniel & Moskowitz, Momentum Crashes (JFE 2016)](https://www.kentdaniel.net/papers/published/jfe_16.pdf)
- **Evidence strength: A**

### #3. Long-term moving average trend filter (200-day SMA / 10-month SMA)

- **What it is:** Long the asset when price closes above its 200-day (≈10-month) simple moving average; in cash/T-bills when below. Parameters: 200-day daily or 10-month monthly SMA, checked at month-end in Faber's version.
- **Best-documented results:**
  - Faber (2007, Journal of Wealth Management), *"A Quantitative Approach to Tactical Asset Allocation"*: on the S&P 500 **1901–2012 update**: timing CAGR **10.18% vs. 9.32% buy-and-hold**, volatility **12.0% vs. 17.9%**, max drawdown **~-50% vs. -83.5%**. Risk reduced *in every asset class tested* (US/foreign equities, bonds, commodities, REITs) on every measure — "equity-like returns with bond-like volatility."
  - Brock, Lakonishok & LeBaron (1992, Journal of Finance): on the Dow **1897–1986**, buy signals from MA rules produced significantly higher returns than sell signals; results inconsistent with random walk, AR(1), GARCH-M and EGARCH nulls (bootstrap-tested). The seminal academic validation of MA rules.
- **Where it works:** Broad equity indices, asset-class ETFs, commodities; daily-to-monthly timeframes. Its main proven benefit is **drawdown reduction**, not return enhancement.
- **Failure modes:** Sullivan, Timmermann & White (1999) showed the best BLL-era rule **did not outperform in the subsequent 10-year out-of-sample period** once data-snooping was accounted for. Zakamulin's comprehensive re-tests found no statistically significant outperformance in the second half of long samples and attributed some reported results to look-ahead bias; MA rules generate many false signals and mainly add value in bear states. Whipsaw costs in sideways markets (e.g., 2015–2016) are real.
- **Sources:** [Faber 2007/2013 paper (SSRN id962461)](https://mebfaber.com/wp-content/uploads/2016/05/SSRN-id962461.pdf) · [Faber QTAA update post](https://mebfaber.com/2013/06/07/qtaa-paper-update-manage-your-risk-4/) · [Brock, Lakonishok & LeBaron 1992 (PDF)](https://finance.martinsewell.com/stylized-facts/dependence/BrockLakonishokLeBaron1992.pdf) · [Sullivan, Timmermann & White 1999 (PDF)](https://www.kevinsheppard.com/files/teaching/mfe/advanced-econometrics/Sullivan_Timmermann_White.pdf) · [Zakamulin, Real-Life Performance of Market Timing (SSRN)](https://www.ssrn.com/abstract=2242795)
- **Evidence strength: A for risk reduction; B for return enhancement**

### #4. RSI(2) — short-term mean-reversion RSI (Connors variant)

- **What it is:** Wilder's Relative Strength Index with a 2-day lookback (instead of the standard 14). Classic Connors rules: price above 200-day SMA, buy when RSI(2) < 10 (or < 5), exit when RSI(2) > 65–80 or on close above a short MA. The highest-hit-rate single-indicator setup with published stats.
- **Best-documented results:**
  - Connors & Alvarez (analysis of **~8 million daily stock trades, 1995–2007**): stocks with RSI(2) < 10 outperformed the benchmark by +0.07% (1 day), +0.21% (2 days), +0.49% (1 week); the lower the RSI(2), the larger the subsequent gain. On **77,068 signals (1995–2008)**, ~**69% of trades were profitable** exiting above RSI(2) 65.
  - QuantifiedStrategies backtest on SPY (1993–present): basic RSI(2)<10/sell>80 gave **~76% win rate, ~0.9% average gain per trade, ~9% CAGR while invested only ~28% of the time**, max drawdown 34%. With a 200-day MA filter: 0.95%/trade, drawdown 31%, CAGR 6.8% (18% exposure). Tighter exits cut drawdown to 15% at ~0.5%/trade.
- **Where it works:** US equity indices and ETFs (SPY, QQQ), liquid large-cap stocks; daily bars, 2–10 day holds. Works notably **poorly on trending assets** (commodities, many FX pairs, crypto).
- **Failure modes:** Strongest performance was front-loaded (late-1990s); measurable decay post-2010 as the edge became widely known. Win rate drops below 60% in crash regimes (2008, March 2020) when "buy the dip" fails repeatedly — high hit rate with occasional multi-sigma losers means positive skew of *ruin*, not returns. Short holding periods make results cost-sensitive for small accounts.
- **Sources:** [StockCharts ChartSchool: RSI(2)](https://chartschool.stockcharts.com/table-of-contents/trading-strategies-and-models/trading-strategies/rsi-2) · [QuantifiedStrategies: RSI 2 Strategy guide](https://www.quantifiedstrategies.com/rsi-2-strategy/) · [QuantifiedStrategies: RSI(2) on SPY backtest](https://www.quantifiedstrategies.com/rsi2-on-spy/) · [Alvarez Quant Trading: RSI2 rule-change study (CAR from ~low-10s to low-20s%)](https://alvarezquanttrading.com/blog/rsi2-strategy-double-returns-with-a-simple-rule-change/)
- **Evidence strength: B+** (huge trade samples, multiple independent testers, but practitioner-published, US-equity-specific, decaying)

### #5. IBS — Internal Bar Strength

- **What it is:** IBS = (Close − Low) / (High − Low), ranging 0–1. Buy when the close is near the day's low (IBS < 0.1–0.2), sell when near the high (IBS > 0.8–0.9). No parameters to optimize — a major robustness advantage.
- **Best-documented results:**
  - Pagonidis, *"The IBS Effect: Mean Reversion in Equity ETFs"* (NAAIM paper): sorting days into IBS quintiles, next-day returns average **+0.35% after IBS < 0.20 vs. −0.13% after IBS > 0.80**; an IBS filter improved total returns by ~10 percentage points while cutting market exposure ~45%; a simple IBS strategy generated **~30%+ annualized alpha before transaction costs** across equity index ETFs.
  - QuantifiedStrategies backtests: SPY simple IBS strategy **~0.8% average gain/trade, 78% win rate**; QQQ **~1.33%/trade, 75% win rate**; a documented variant produced **583 trades, 74% win rate, 15.3% CAGR while invested only 36% of the time** (avg win 1.67%, avg loss 1.75%, avg hold 5.8 days).
- **Where it works:** Equity index ETFs (SPY, QQQ, country ETFs) on daily bars, 1–6 day holds. Weak on individual small caps and on assets that trend intraday-to-close (crypto, some futures). An arXiv paper extends it to country ETFs with positive results.
- **Failure modes:** Per-trade edge (0.3–0.8%) shrinks materially after realistic costs; the effect is concentrated in the modern era of late-day liquidity and can be arbitraged; like all short-term mean reversion, it takes repeated hits in persistent sell-offs. Some of the pre-cost "30% alpha" is not capturable.
- **Sources:** [Pagonidis, The IBS Effect (NAAIM PDF)](https://www.naaim.org/wp-content/uploads/2014/04/00V_Alexander_Pagonidis_The-IBS-Effect-Mean-Reversion-in-Equity-ETFs-1.pdf) · [QuantifiedStrategies: IBS strategies & backtests](https://www.quantifiedstrategies.com/ibs-internal-bar-strength-indicator-strategies/) · [Alvarez Quant Trading: IBS for mean reversion](https://alvarezquanttrading.com/blog/internal-bar-strength-for-mean-reversion/) · [Using IBS for country ETFs (arXiv)](https://arxiv.org/pdf/2306.12434)
- **Evidence strength: B** (one formal paper + several independent practitioner replications with full stats)

### #6. Williams %R (short lookback)

- **What it is:** %R = (Highest High − Close)/(Highest High − Lowest Low) × −100 over N days. Same math family as stochastics/IBS. Best-tested variant uses a **2-day lookback** (not the default 14): buy when %R < −90 (oversold), exit on strength.
- **Best-documented results:**
  - QuantifiedStrategies SPY backtest (1993–present): **251 trades, 78% winners, CAGR 13.4% vs. 9.9% buy-and-hold while invested only ~14% of the time**; profit factor 3.2; max drawdown 20.5%; avg winner 2.3% vs. avg loser 2.1%. Returned **+98.9% in 2008** and **+43.3% in 2020** (mean-reversion feasts on panic volatility). A QQQ variant: 72% win rate at 21% exposure. Their comparison found Williams %R(2) beat RSI(14)-style baselines (12.4% vs. 6.23% CAGR) and all lookbacks 2–25 days had profit factors ≥ 1.9.
- **Where it works:** US equity indices/ETFs, daily bars, short holds. Effectively an alternative parameterization of the same short-term equity mean-reversion effect as RSI(2)/IBS.
- **Failure modes:** Same regime risk as all equity mean reversion; the eye-catching 2008/2020 numbers involve catching falling knives with no stop — the same approach in a 1930s-style bear would compound losses. Evidence base is essentially one publisher (less independent replication than RSI(2)); the "81% win rate" headline variants are the optimized ones.
- **Sources:** [QuantifiedStrategies: Williams %R strategy backtest](https://www.quantifiedstrategies.com/williams-r-trading-strategy/) · [Substack version with stats](https://quantifiedstrategies.substack.com/p/williams-r-trading-strategy-81-win-54a) · [Independent test on 50 largest S&P 500 stocks (InsiderFinance)](https://wire.insiderfinance.io/i-tested-an-williams-r-strategy-on-the-50-largest-s-p-500-companies-here-are-the-result-0bb09604aa88)
- **Evidence strength: B−** (strong published stats, limited source diversity)

### #7. Donchian channels / N-day breakouts (Turtle rules)

- **What it is:** Buy when price exceeds the highest high of the last N days (classically 20 or 55); exit on a 10- or 20-day opposite breakout. The Donchian channel is the indicator; the Turtle system is the famous implementation with volatility (ATR-based "N") position sizing.
- **Best-documented results:**
  - Curtis Faith (*Way of the Turtle*) reported tested trend-following variants on liquid US futures **1996–2006 with CAGRs of ~29% to ~58%** (standard Donchian trend: 29.4% CAGR; time-exit version 57.2%). The real Turtles reportedly compounded ~80%/yr in the 1980s (anecdotal, not audited).
  - Brock, Lakonishok & LeBaron (1992) independently validated the **trading-range breakout** rule class on 90 years of Dow data — breakout buys had significantly positive abnormal returns.
  - Later replications: performance **dropped sharply post-2007**; one 2007–2016 simulation of the classic rules showed low single-digit annual returns with long flat stretches.
- **Where it works:** Diversified futures portfolios (commodities, FX, bonds, index futures), daily bars, multi-week to multi-month holds. Typical hit rate is only **~35–45%** — the ROI comes from a few huge winners.
- **Failure modes:** Severe regime dependence — classic parameters are substantially arbitraged in liquid markets; long drawdowns (30–40% common) and multi-year flat periods; low win rate is psychologically brutal; single-market breakout trading has little remaining edge, diversification is doing much of the work (converges with #1).
- **Sources:** [QuantifiedStrategies: Turtle trading strategy backtest](https://www.quantifiedstrategies.com/turtle-trading-strategy/) · [Brock, Lakonishok & LeBaron 1992 (PDF)](https://finance.martinsewell.com/stylized-facts/dependence/BrockLakonishokLeBaron1992.pdf) · [TrendSpider: Donchian channel strategies](https://trendspider.com/learning-center/donchian-channel-trading-strategies/)
- **Evidence strength: B** (historical evidence strong, clear decay documented)

### #8. Golden cross (50-day / 200-day SMA crossover)

- **What it is:** Buy when the 50-day SMA crosses above the 200-day SMA ("golden cross"); sell/flatten when it crosses below ("death cross"). Standard parameters 50/200 daily.
- **Best-documented results:**
  - S&P 500 backtests since 1960 (QuantifiedStrategies and replications): roughly **~80% win rate** on a small number of trades (≈15 trades over 30 years on SPY), **~9.8% annualized on invested capital**, **max drawdown ~33% vs. ~56% for buy-and-hold**, in cash ~30% of the time. Headline CAGR is typically slightly *below* buy-and-hold (6.8% vs. 7.2% in one 10-year test) but **risk-adjusted return flips in its favor** (9.6 vs. 6.9 in the same test's risk-adjusted terms).
- **Where it works:** Broad equity indices, daily/weekly charts, multi-month to multi-year holds. Essentially a slower, lower-turnover cousin of the 200-day filter (#3).
- **Failure modes:** Tiny trade count (statistical significance is weak — ~15–35 signals in 60 years); lags badly at V-bottoms (the 2020 golden cross fired months after the low); on individual stocks and in FX the rule tests much worse; most of the "edge" is bear-market avoidance, identical to #3.
- **Sources:** [QuantifiedStrategies: Golden cross backtest](https://www.quantifiedstrategies.com/golden-cross-trading-strategy/) · [The Trade Risk: Is trading the golden cross profitable?](https://www.thetraderisk.com/is-trading-the-golden-cross-profitable/) · [Chat·Backtest 10-year test](https://chatbacktest.com/blog/does-the-golden-cross-work)
- **Evidence strength: B−** (consistent results, but few trades and redundant with #3)

### #9. Bollinger Bands (mean-reversion use on stocks)

- **What it is:** Bands at a 20-day SMA ± 2 standard deviations (John Bollinger's defaults). Mean-reversion use: buy at/below the lower band, exit at the middle/upper band. Breakout use: buy strength through the upper band.
- **Best-documented results:**
  - On **individual S&P 500 stocks**, a 20-year test (StockSoft/Liberated Stock Trader replications): lower-band mean-reversion returned **~766% total vs. 555% buy-and-hold** across 51,414 trades with **~55% winning days**; a SMA10/2σ daily configuration also showed ~55% success and index outperformance.
  - On the **S&P 500 index itself**, results are poor: a 25-year sweep found **no Bollinger configuration beat buy-and-hold** (best: 3.12% CAGR vs. 7.84%); a 1960–present Bollinger breakout test produced 5.7% CAGR ex-dividends. An SSRN paper (Jashnani, 2010–2024) finds significance only when band signals are combined with Ornstein-Uhlenbeck mean-reversion screening of individual equities.
- **Where it works:** Mean reversion on individual liquid stocks and on high-vol instruments; daily bars. As a **volatility measure** (band width / squeeze) it has descriptive value; as a standalone index-timing signal it fails.
- **Failure modes:** Highly parameter-sensitive (20/2 is convention, not optimum); band touches in strong trends generate serial losses ("riding the bands"); documented underperformance on indices; large trade samples with ~55% hit rate and ~1:1 payoffs leave a thin edge that costs can erase.
- **Sources:** [QuantifiedStrategies: 12 Bollinger Bands strategies backtested](https://www.quantifiedstrategies.com/bollinger-bands-trading-strategy/) · [Rational Growth: Why Bollinger mean reversion fails on the S&P 500](https://rational-growth.com/bollinger-band-mean-reversion-sp500/) · [StockSoft Research: Backtesting Bollinger Bands](https://stocksoftresearch.com/backtesting-bollinger-bands/) · [Jashnani, SSRN 5713082](https://papers.ssrn.com/sol3/papers.cfm?abstract_id=5713082)
- **Evidence strength: C+** (large samples but contradictory across assets; strong evidence it *doesn't* work on indices)

### #10. MACD (12, 26, 9) — only with filters

- **What it is:** MACD line = EMA(12) − EMA(26); signal line = EMA(9) of MACD. Classic entries on line/signal crossovers or zero-line crosses.
- **Best-documented results:**
  - QuantifiedStrategies S&P 500 tests: basic MACD strategy **CAGR 4.79%, 0.95% avg gain/trade, profit factor 4.22, max drawdown 16%** (underperforms buy-and-hold on CAGR but with low exposure). MACD + RSI(2) filter: CAGR 6.36%, 0.76%/trade. MACD + RSI combo variant: **73% win rate over 235 trades, 0.88%/trade after commissions/slippage**; MACD + Bollinger combo: **78% win rate, 1.4%/trade, 15% drawdown**. Single-asset standouts (AAPL 15% CAGR at 51% exposure; Bitcoin 77% CAGR) are cherry-picked trending assets.
  - Academic support for MACD *as such* is weak: crossover rules tested in the data-snooping literature (Sullivan et al. 1999 universe) show no robust net edge on equities.
- **Where it works:** As a momentum/regime *filter* combined with mean-reversion entries, on daily equity index data; on strongly trending single assets. Standalone crossover trading has no demonstrated durable edge.
- **Failure modes:** Lag causes late entries/exits; whipsaws in ranges; most published "MACD works" results are actually results for the *combined* system; heavy parameter and asset cherry-picking risk in the practitioner literature.
- **Sources:** [QuantifiedStrategies: MACD strategy statistics & backtests](https://www.quantifiedstrategies.com/macd-trading-strategy/) · [MACD + RSI (73% win rate)](https://www.quantifiedstrategies.com/macd-and-rsi-strategy/) · [MACD + Bollinger (78% win rate)](https://www.quantifiedstrategies.com/macd-and-bollinger-bands-strategy/)
- **Evidence strength: C** (numbers exist but are filter-dependent and single-source)

---

### Candidates that did NOT make the top 10 (and why)

| Indicator | Verdict | Evidence |
|---|---|---|
| **ADX (14)** | Useful as a *trend-strength filter*, weak standalone. DI-crossover tests: profit factor ~1.54 at ~44% win rate (daily); a QQQ-filtered variant improved avg trade from 0.54% to 0.73% (12.5% CAGR), but FX tests showed ~25% win rates. No academic validation as an entry signal. | [QuantifiedStrategies ADX backtests](https://www.quantifiedstrategies.com/adx-trading-strategy/), [quant-signals ADX filter test](https://quant-signals.com/adx-trading-strategy/) — **C** |
| **VWAP** | Institutionally important as an *execution benchmark*, but published directional backtests are thin: one strategy test showed profit factor 1.19, ~36% win rate, 7.5% annualized. QuantifiedStrategies' own SPY tests were "not overwhelmingly positive." | [QuantifiedStrategies VWAP backtest](https://www.quantifiedstrategies.com/volume-weighted-average-price/) — **C** |
| **Stochastic oscillator (14,3,3)** | Multi-timeframe tests on DJ30 stocks over 12 years found it unprofitable in most timeframe/chart combinations; isolated stock wins exist but no robust aggregate edge. Its profitable short-lookback use collapses into the %R/IBS family already listed. | [Liberated Stock Trader stochastic tests](https://www.liberatedstocktrader.com/stochastic-oscillator-indicator/) — **C** |
| **OBV (on-balance volume)** | Almost no published backtests with full statistics; claims are qualitative ("works better in trends"). No academic literature validates OBV as a standalone signal. | [QuantifiedStrategies OBV page](https://www.quantifiedstrategies.com/on-balance-volume-strategy/) — **C−** |

---

## 3. Summary comparison table

| # | Indicator | Typical hit rate | Typical edge (published) | Best asset / timeframe | Evidence |
|---|---|---|---|---|---|
| 1 | Time-series momentum (12-mo ROC) | ~50–60% of months | Sharpe ~1.28 gross (1985–2009, 58 mkts); ~0.4 net over 137 yrs | Diversified futures, monthly | **A** |
| 2 | 12-1 cross-sectional momentum | n/a (portfolio) | ~1.0–1.3%/month L/S decile spread, 1965–1989; persists OOS | Equities, monthly rebalance | **A** |
| 3 | 200-day / 10-month SMA filter | ~30–45% of signals (few big saves) | CAGR ≈ buy-and-hold (10.2% vs 9.3%, 1901–2012) with ~⅓ the drawdown | Index ETFs, daily–monthly | **A/B** |
| 4 | RSI(2) mean reversion | 69–76% (up to ~90% optimized) | ~0.5–1.0%/trade; 6–9% CAGR at 18–28% exposure | US index ETFs, daily, 2–10d holds | **B+** |
| 5 | IBS | 74–78% | 0.35%/day conditional edge; 0.8–1.3%/trade; ~15% CAGR at 36% exposure | Equity index ETFs, daily | **B** |
| 6 | Williams %R (2-day) | 72–81% | 13.4% CAGR vs 9.9% B&H at 14% exposure; PF 3.2 | US index ETFs, daily | **B−** |
| 7 | Donchian breakout (20/55d) | ~35–45% | 29–57% CAGR 1996–2006 (futures); low single digits post-2007 | Diversified futures, weeks–months | **B** |
| 8 | Golden cross (50/200) | ~75–80% (tiny N) | ~B&H CAGR with ~33% vs ~56% drawdown | Index ETFs, months–years | **B−** |
| 9 | Bollinger Bands (mean rev.) | ~55% | Beats B&H on stock portfolios (766% vs 555%/20y); fails on indices | Individual stocks, daily | **C+** |
| 10 | MACD (12,26,9) + filters | 73–78% (with filters) | 0.76–1.4%/trade combined systems; standalone CAGR < B&H | Index ETFs, daily | **C** |

**Reading the table:** ranks 1–3 are the only entries with peer-reviewed, out-of-sample-replicated evidence; ranks 4–6 are one family (short-term equity mean reversion) measured three ways; ranks 7–8 are the trend family measured two more ways. In effect the entire credible literature reduces to **two anomalies — medium-term trend/momentum and short-term equity mean reversion** — plus many indicator-shaped ways of expressing them.

---

## 4. Honest caveats

1. **Data snooping is the central problem.** Sullivan, Timmermann & White (1999) re-tested the Brock et al. universe of trading rules on 100 years of Dow data with White's Reality Check: the best in-sample rule survived the snooping adjustment *in-sample*, but **failed in the following 10-year out-of-sample period**, and no rule beat the S&P 500 futures after snooping adjustment. Any "top 10 indicators" list — including this one — is conditioned on rules that survived publication.
2. **Survivorship and publication bias.** Park & Irwin's (2007) survey of 95 modern studies found 56 positive, 20 negative, 19 mixed — but noted most positive studies suffer testing problems (costs ignored, in-sample optimization, no OOS validation), and that profits documented through the early 1990s largely faded afterward. Blogs publish their winners; failed backtests rarely get a post.
3. **Transaction costs and slippage flip thin edges.** Short-term mean-reversion edges of 0.3–1.0% per trade over 1–6 day holds are highly sensitive to spread, slippage, and commissions; the IBS paper's "30% annual alpha" is explicitly *before* costs. Momentum's paper returns shrink materially at institutional scale (turnover ~100%+/yr).
4. **Regime dependence cuts both ways.** Mean-reversion indicators (RSI(2), IBS, %R) earn most of their return in high-volatility panics and bleed in persistent trends; trend indicators (MA, Donchian, momentum) earn in sustained moves and bleed in choppy ranges — and momentum specifically suffers rare catastrophic crashes (−91% in 1932, −73% in 2009).
5. **Edges decay after publication.** RSI(2)'s best years were the late 1990s; Turtle-style breakouts degraded sharply post-2007; Zakamulin finds MA timing insignificant in the second halves of long samples. McLean & Pontiff-style post-publication decay applies to technical signals too.
6. **Hit rate is a design choice, not an edge.** Any strategy can raise its win rate by taking profits early and letting losses ride. The 80–91% win-rate headlines in practitioner content pair high hit rates with occasional large losers; expectancy and risk-adjusted return are the only meaningful metrics.
7. **Most single indicators have no standalone edge.** The honest reading of 60+ years of literature: a handful of *effects* (trend, momentum, short-term equity mean reversion, and MA-based bear-market avoidance) are real and documented; the indicators are interchangeable lenses on those effects, and everything else (MACD crossovers, stochastics, OBV, ADX entries, VWAP direction) lacks robust published evidence.

---

## 5. Full source list

**Academic / peer-reviewed:**
- Brock, Lakonishok & LeBaron (1992), Journal of Finance — [PDF](https://finance.martinsewell.com/stylized-facts/dependence/BrockLakonishokLeBaron1992.pdf), [Wiley](https://onlinelibrary.wiley.com/doi/abs/10.1111/j.1540-6261.1992.tb04681.x)
- Sullivan, Timmermann & White (1999), Journal of Finance — [PDF](https://www.kevinsheppard.com/files/teaching/mfe/advanced-econometrics/Sullivan_Timmermann_White.pdf)
- Park & Irwin (2007), Journal of Economic Surveys — [Wiley](https://onlinelibrary.wiley.com/doi/abs/10.1111/j.1467-6419.2007.00519.x), [SSRN review version](https://papers.ssrn.com/sol3/papers.cfm?abstract_id=603481)
- Jegadeesh & Titman (1993), Journal of Finance — [summary](https://foxholm.com/q/research/jegadeesh-titman-momentum/); 30-year retrospective — [Springer](https://link.springer.com/article/10.1007/s11408-022-00417-8)
- Moskowitz, Ooi & Pedersen (2012), JFE — [PDF](https://w4.stern.nyu.edu/facdir/lpederse/papers/TimeSeriesMomentum.pdf)
- Hurst, Ooi & Pedersen (2017) — [SSRN](https://papers.ssrn.com/sol3/papers.cfm?abstract_id=2993026)
- Daniel & Moskowitz (2016), JFE, "Momentum Crashes" — [PDF](https://www.kentdaniel.net/papers/published/jfe_16.pdf)
- Faber (2007/2013), Journal of Wealth Management — [PDF](https://mebfaber.com/wp-content/uploads/2016/05/SSRN-id962461.pdf)
- Zakamulin — [Real-Life Performance of Market Timing, SSRN](https://www.ssrn.com/abstract=2242795), [Comprehensive Look at MA Strategies, SSRN](https://papers.ssrn.com/sol3/papers.cfm?abstract_id=2677212)
- Pagonidis, "The IBS Effect" — [NAAIM PDF](https://www.naaim.org/wp-content/uploads/2014/04/00V_Alexander_Pagonidis_The-IBS-Effect-Mean-Reversion-in-Equity-ETFs-1.pdf)

**Practitioner backtests with published statistics:**
- QuantifiedStrategies.com — [RSI(2) on SPY](https://www.quantifiedstrategies.com/rsi2-on-spy/), [RSI 2 guide](https://www.quantifiedstrategies.com/rsi-2-strategy/), [Williams %R](https://www.quantifiedstrategies.com/williams-r-trading-strategy/), [IBS](https://www.quantifiedstrategies.com/ibs-internal-bar-strength-indicator-strategies/), [Golden cross](https://www.quantifiedstrategies.com/golden-cross-trading-strategy/), [MACD](https://www.quantifiedstrategies.com/macd-trading-strategy/), [Turtle](https://www.quantifiedstrategies.com/turtle-trading-strategy/), [Bollinger](https://www.quantifiedstrategies.com/bollinger-bands-trading-strategy/), [ADX](https://www.quantifiedstrategies.com/adx-trading-strategy/), [VWAP](https://www.quantifiedstrategies.com/volume-weighted-average-price/)
- Alvarez Quant Trading — [RSI2 rule change](https://alvarezquanttrading.com/blog/rsi2-strategy-double-returns-with-a-simple-rule-change/), [IBS for mean reversion](https://alvarezquanttrading.com/blog/internal-bar-strength-for-mean-reversion/), [ConnorsRSI analysis](https://alvarezquanttrading.com/blog/connorsrsi-analysis/)
- Quantpedia — [Time Series Momentum Effect](https://quantpedia.com/strategies/time-series-momentum-effect)
- StockCharts ChartSchool — [RSI(2)](https://chartschool.stockcharts.com/table-of-contents/trading-strategies-and-models/trading-strategies/rsi-2)
- Alpha Architect — [Momentum: 30 years out of sample](https://alphaarchitect.com/momentum-factor-investing-30-years-of-out-of-sample-data/), [Zakamulin review](https://alphaarchitect.com/the-moving-average-research-king-valeriy-zakamulin/)
- The Trade Risk — [Golden cross profitability](https://www.thetraderisk.com/is-trading-the-golden-cross-profitable/)
- Rational Growth — [Bollinger mean reversion on S&P 500](https://rational-growth.com/bollinger-band-mean-reversion-sp500/)
- StockSoft Research — [Bollinger backtests](https://stocksoftresearch.com/backtesting-bollinger-bands/), [RSI 2 on US stocks](https://stocksoftresearch.com/rsi-2-trading-strategy/)

*Note on access: quantifiedstrategies.com and alvarezquanttrading.com were unreachable through this session's network proxy; their statistics above were captured via search-result extracts of those pages and cross-checked across multiple mirrors (Substack, LinkedIn, Scribd reposts). Numbers should be re-verified against the live pages before being relied upon.*
