# Qualitative (Non-Price) Trading Indicators: The Evidence-Ranked Top 10

*Research note 03 — Deep Research series. Compiled 2026-08-20.*

---

## 1. Methodology

**What qualifies.** "Qualitative" here means signals whose raw input is *not* the price/volume series of the traded asset itself: fundamentals (financial-statement quality, accruals, issuance), behavioral/positioning data (insider filings, short interest, fund flows, survey sentiment), information-flow signals (earnings surprises, analyst revisions, news/NLP tone), and derivative-market information used as a sentiment proxy (VIX term structure, options flow). To make the list, a signal must have been **quantified and backtested** — i.e., turned into a systematic rule with published portfolio returns, alphas, or spreads.

**Evidence standards.** Ranking weighs, in order:

1. **Peer-reviewed evidence** (Journal of Finance, JFE, RFS, Journal of Accounting Research, Management Science) with concrete long-short spreads or alphas.
2. **Out-of-sample and post-publication replication** — the acid test after McLean & Pontiff (2016), who show anomaly returns fall ~26% out-of-sample and ~58% post-publication on average.
3. **International/asset-class robustness.**
4. **Practical tradeability today**: capacity, data cost/access, turnover, shorting frictions.

Evidence grades used in the summary table: **A** = multiple peer-reviewed studies + out-of-sample survival; **B** = strong original evidence but material post-publication decay or implementation friction; **C** = evidence mixed, conditional, or largely vendor-reported.

**A note on vendor backtests** (Zacks, RavenPack, Stockopedia, etc.): reported numbers are typically gross of costs, frequently rebalanced, and self-selected; they are cited here as corroboration, never as primary evidence.

---

## 2. The Top 10

### #1. Earnings momentum: SUE (PEAD) + analyst estimate revisions

**Signal & measurement.** Standardized Unexpected Earnings (SUE = actual EPS minus expectation, scaled by the standard deviation of surprises), abnormal return around the announcement, and the direction/magnitude of analyst forecast revisions (e.g., % change in consensus FY1 EPS over 1–3 months). These three related measures — surprise, announcement reaction, revisions — form the "earnings momentum" complex.

**Published evidence.**
- Bernard & Thomas (1989): top-minus-bottom SUE decile spread of ~4.2% over the 60 trading days after announcement (~18% annualized) — the canonical post-earnings-announcement drift (PEAD).
- Chan, Jegadeesh & Lakonishok (1996, JF): earnings momentum measured by SUE, announcement returns, and revisions each predicts 6–12 month returns and largely explains price momentum.
- Gleason & Lee (2003) document "post-forecast revision drift": prices adjust to analyst revisions only gradually over months.
- Zacks (vendor, corroborating): Rank #1 (strongest revisions) stocks +23.9% annualized 1988–2025 vs. +11.3% for the S&P 500 — hypothetical, gross of costs, monthly rebalanced.
- Recent work: raw SUE deciles have compressed (spread fell from ~5% in the 1980s–90s to ≤3% by the late 2010s; near zero in large caps after ~2006), but multi-quarter SUE composites (elastic-net weighting of trailing surprises) roughly double Sharpe ratios with alphas that remain significant — strongest in large caps.

**Tradeability today.** Data is cheap and public (earnings, consensus estimates via IBES/Refinitiv, Zacks, even free APIs). The naive one-quarter SUE sort is heavily arbitraged in large caps; the revisions component and multi-quarter composites retain measurable edge. High capacity, moderate turnover.

**Best horizon.** 1 week to 2 quarters after the information event; most drift accrues before the next earnings report.

**Caveats.** Crowded; magnitude decayed materially; concentrated around announcement dates (event risk); small-cap implementations face costs that consume much of the raw spread.

**Citations.** [Bernard–Thomas PEAD review (ScienceDirect)](https://www.sciencedirect.com/science/article/pii/S2214635020303750) · [PEAD, Wikipedia summary of magnitudes](https://en.wikipedia.org/wiki/Post%E2%80%93earnings-announcement_drift) · [Gleason & Lee, SSRN](https://papers.ssrn.com/sol3/papers.cfm?abstract_id=303980) · [Chan–Jegadeesh–Lakonishok discussion (Alpha Architect)](https://alphaarchitect.com/quantitative-momentum-research-price-and-earnings-momentum/) · [Quantpedia: Post-Earnings Announcement Effect](https://quantpedia.com/strategies/post-earnings-announcement-effect) · [Zacks Rank performance disclosure](https://www.zacks.com/performance_disclosure/)

---

### #2. Insider buying — especially "opportunistic" (non-routine) purchases

**Signal & measurement.** SEC Form 4 open-market purchases by officers/directors, aggregated per firm (net purchase ratio over 3–12 months). Cohen–Malloy–Pomorski refinement: discard "routine" insiders (those who trade in the same calendar month every year); keep only "opportunistic" trades.

**Published evidence.**
- Lakonishok & Lee (2001, RFS; NYSE/AMEX/Nasdaq 1975–1995): stocks with insider buying earn ~4.8% excess return; predictive content comes almost entirely from purchases, not sales.
- Jeng, Metrick & Zeckhauser (2003, REStat): insider *purchases* earn >6% annual abnormal returns; insider sales earn no significant abnormal return.
- Cohen, Malloy & Pomorski (2012, JF): opportunistic buys-minus-sells portfolio earns **82 bps/month value-weighted (~9.8%/yr) and 180 bps/month equal-weighted (~21.6%/yr)** abnormal returns; routine-trade portfolios earn ~zero.

**Tradeability today.** Form 4 data is free (EDGAR) and near-real-time (2-business-day filing deadline). The signal survives out-of-sample better than most because it is grounded in genuine information asymmetry, but strongest returns sit in smaller, less liquid names. Long-side only, modest capacity.

**Best horizon.** 1–12 months; most abnormal return accrues within 6 months of the filing cluster.

**Caveats.** Sales are uninformative (liquidity/diversification motives) — do not short on insider selling. Value-weighted edge is much smaller than equal-weighted (small-cap tilt). 10b5-1 pre-planned trades must be filtered out (they are the "routine" noise).

**Citations.** [Lakonishok & Lee, SSRN](https://papers.ssrn.com/sol3/papers.cfm?abstract_id=119828) · [Lakonishok & Lee PDF (LSV Asset)](https://www.lsvasset.com/pdf/research-papers/Insider-Trades-Informative.pdf) · [Cohen–Malloy–Pomorski, SSRN](https://papers.ssrn.com/sol3/papers.cfm?abstract_id=1692517) · [NBER w16454](https://www.nber.org/system/files/working_papers/w16454/w16454.pdf)

---

### #3. Fundamental quality: Piotroski F-Score, gross profitability, Quality-Minus-Junk

**Signal & measurement.** Financial-statement quality composites: Piotroski's 9-point F-Score (profitability, leverage/liquidity, operating-efficiency checks) applied within cheap stocks; Novy-Marx gross profitability ((revenue − COGS)/assets); AQR's QMJ (profitability + growth + safety + payout composite, long top 30% / short bottom 30%).

**Published evidence.**
- Piotroski (2000, JAR; 1976–1996): high-minus-low F-Score within the value universe returned **~23%/yr long-short**; buying high-F-Score value stocks beat the average value strategy by ≥7.5%/yr. Replication on 2003–2015 US data: high-F-Score market-adjusted return 18.3%/yr vs. 4% for low-F-Score.
- Novy-Marx (2013, JFE; 1962–2010): gross profitability predicts returns about as strongly as book-to-market and is negatively correlated with value — the combination is far stronger than either alone. Adopted into the Fama-French five-factor model (2014).
- Asness, Frazzini & Pedersen (2019, Review of Accounting Studies): QMJ earns significant risk-adjusted returns in the US and in **23 of 24 countries**; positive alpha with negative market/size/value exposures; returns are *high* during market downturns (quality is defensive).

**Tradeability today.** Excellent: fundamentals are cheap (Compustat, Sharadar, even free filings), turnover is low, capacity is large (QMJ works in large caps). Post-publication decay exists but the quality family is among the best out-of-sample survivors, partly because much of the premium looks like mispricing that is expensive to arbitrage and partly behavioral (lottery preference for junk).

**Best horizon.** 6–24 months; annual rebalancing suffices.

**Caveats.** F-Score's headline 23% is 1976–1996, small-value-heavy, gross of costs — expect a fraction of that today. Quality long-short underperforms strongly in junk rallies (2003, 2009, 2020–21). Definition sprawl ("quality" has dozens of variants) creates data-mining risk.

**Citations.** [Piotroski replication and numbers (Quant Investing)](https://www.quant-investing.com/blog/piotroski-f-score-backtest) · [Piotroski strategy backtest (QuantifiedStrategies)](https://www.quantifiedstrategies.com/piotroski-f-score-strategy/) · [Novy-Marx 2013 JFE](https://www.sciencedirect.com/science/article/abs/pii/S0304405X13000044) · [QMJ paper (Yale copy)](http://www.econ.yale.edu/~shiller/behfin/2013_04-10/asness-frazzini-pedersen.pdf) · [QMJ, Springer](https://link.springer.com/article/10.1007/s11142-018-9470-2) · [AQR QMJ data set](https://www.aqr.com/Insights/Datasets/Quality-Minus-Junk-Factors-Monthly)

---

### #4. Net share issuance / buybacks (corporate-action signal)

**Signal & measurement.** Change in split-adjusted shares outstanding over 12 months (negative = net repurchaser, positive = diluter); or event-based: open-market repurchase announcements, especially by value stocks.

**Published evidence.**
- Ikenberry, Lakonishok & Vermaelen (1995, JFE): average abnormal 4-year buy-and-hold return after repurchase announcements **+12.1%; +45.3% for value stocks**.
- Pontiff & Woodgate (2008, JF) and Fama & French (2008): net issuance is one of the strongest and most pervasive negative predictors in the cross-section, robust in all size groups — a rarity among anomalies.
- International replication (McLean, Pontiff & Watanabe 2009, JFE) confirms the effect outside the US.
- Notably, studies of the "buyback anomaly" find it **does not decline in recent decades**, unlike most published anomalies.

**Tradeability today.** Shares outstanding and buyback announcements are free, low-frequency data. Low turnover, high capacity, works value-weighted. The short side (heavy diluters: secondary offerings, SPACs, serial issuers) has historically carried much of the spread but requires borrow.

**Best horizon.** 6 months–4 years; a slow, compounding signal.

**Caveats.** Announcement ≠ execution (many authorized buybacks are never completed — condition on actual share-count shrinkage). Diluter short side clusters in expensive-to-short small caps. Regime risk: buyback taxes/regulation could alter behavior.

**Citations.** [Ikenberry–Lakonishok–Vermaelen (ScienceDirect)](https://www.sciencedirect.com/science/article/abs/pii/0304405X9500826Z) · [Pontiff & Woodgate (Semantic Scholar)](https://www.semanticscholar.org/paper/Share-Issuance-and-Cross%E2%80%90sectional-Returns-Pontiff-Woodgate/a49487518f8adde358fc15f79aefc2329b2cc02e) · [International evidence (JFE)](https://www.sciencedirect.com/science/article/abs/pii/S0304405X09001007) · [Volatility and the buyback anomaly (persistence)](https://www.sciencedirect.com/science/article/abs/pii/S0929119917307022) · [Fama–French "Dissecting Anomalies"](https://www.ivey.uwo.ca/media/3775531/dissecting_anomalies.pdf)

---

### #5. Short interest and shorting cost (informed-bears signal)

**Signal & measurement.** Two versions. **Cross-sectional:** short interest ratio / days-to-cover / stock-borrow fee per stock; avoid or short the most heavily shorted / most-expensive-to-borrow names. **Aggregate:** detrended total US short interest as a market-timing variable.

**Published evidence.**
- Rapach, Ringgenberg & Zhou (2016, JFE): aggregate short interest is "arguably the strongest known predictor of aggregate stock returns," in/out-of-sample annual **R² of ~12.9%/13.2%**, worth **>300 bps/yr of utility gain** to a mean-variance investor.
- Drechsler & Drechsler (2014/2016, "The Shorting Premium"): cheap-minus-expensive-to-short portfolio earns **1.43%/month gross, 0.91%/month net (~11%/yr net)**; lowest-fee decile beats highest-fee decile by 1.43%/month; most classic anomalies live almost entirely inside the 20% of stocks with high borrow fees.
- Boehmer, Jones & Zhang and Hong et al. (days-to-cover) corroborate that heavily shorted stocks reliably underperform.

**Tradeability today.** Exchange short interest is free but bi-monthly and lagged; borrow-fee data (Markit/S3) is expensive. The "avoidance" use — never be long high-fee, high-short-interest names, and use the aggregate series as a risk dial — is free alpha in the sense of loss avoidance. Directly harvesting the short side pays away much of the spread in borrow fees by construction.

**Best horizon.** Cross-sectional: 1–6 months. Aggregate: 3–12 months.

**Caveats.** Squeeze risk (GME 2021) makes naked shorts of crowded names dangerous. Aggregate predictability does not replicate well outside the US. Fee data cost is a real barrier for retail.

**Citations.** [Rapach–Ringgenberg–Zhou, SSRN](https://papers.ssrn.com/sol3/papers.cfm?abstract_id=2474930) · [JFE version](https://www.sciencedirect.com/science/article/abs/pii/S0304405X16300320) · [Drechsler & Drechsler, SSRN](https://papers.ssrn.com/sol3/papers.cfm?abstract_id=2387099) · [NBER w20282](https://www.nber.org/system/files/working_papers/w20282/w20282.pdf) · [Hong et al., Days to Cover, NBER w21166](https://www.nber.org/system/files/working_papers/w21166/w21166.pdf)

---

### #6. News/NLP sentiment (media tone, RavenPack-class signals)

**Signal & measurement.** Machine-scored tone of news articles, press releases, filings, and earnings calls using finance-specific dictionaries (Loughran–McDonald) or ML models; aggregated per firm per day (e.g., 90-day sentiment average, event-sentiment scores).

**Published evidence.**
- Tetlock (2007, JF): high media pessimism (WSJ column word counts) predicts downward pressure on prices followed by reversion; Tetlock, Saar-Tsechansky & Macskassy (2008) extend to firm-level news and cash flows.
- Loughran & McDonald (2011, JF): finance-specific word lists in 10-Ks predict returns, volatility, and fraud better than generic dictionaries.
- RavenPack (vendor, 2007–2018 global backtests): news-sentiment long-shorts positive in 13 of 15 developed/EM markets (large/mid cap) and 14 of 16 (small cap); low correlation to price momentum. >70% of top quant funds reportedly subscribe — the strongest practical validation is commercial adoption, not the marketing decks.

**Tradeability today.** This is the highest-turnover, fastest-decaying signal on the list: firm-level news alpha has a half-life of days. Institutional data (RavenPack, Bloomberg news sentiment) costs five to six figures annually; retail-grade alternatives (free news APIs + LLM scoring) are viable but unproven at scale. High capacity at short horizons for those with execution infrastructure.

**Best horizon.** Intraday to ~2 weeks (firm level); 1–3 months for slow-moving tone aggregates (10-K/earnings-call tone changes).

**Caveats.** Most published vendor numbers are gross, pre-cost, and survivorship-curated. The edge is an execution race — by the time free data reflects the news, HFT/quant desks have traded it. Academic effect sizes at daily horizons are small per event; profitability depends on breadth.

**Citations.** [Tetlock 2007, JF](https://onlinelibrary.wiley.com/doi/abs/10.1111/j.1540-6261.2007.01232.x) · [RavenPack global equities study](https://www.ravenpack.com/research/news-sentiment-everywhere/) · [RavenPack + insider data study](https://www.ravenpack.com/research/insider-trading-news-sentiment-data/)

---

### #7. Baker–Wurgler composite sentiment index (conditional/regime signal)

**Signal & measurement.** First principal component of six proxies: closed-end fund discount, NYSE turnover, IPO count, IPO first-day returns, equity share in new issues, dividend premium. Used to *condition* other bets rather than as a standalone trade.

**Published evidence.**
- Baker & Wurgler (2006, JF; 1963–2002): when sentiment is **high**, subsequent returns are low for hard-to-value/hard-to-arbitrage stocks (small, young, unprofitable, non-dividend, high-volatility, extreme-growth); when sentiment is low, the same stocks earn relatively high returns. Effects confirmed in replications and extended samples (e.g., Leong 2026 replication in Economic Inquiry).
- Stambaugh, Yu & Yuan (2012) build on this: **anomaly long-short profits are concentrated after high-sentiment periods**, driven by the short leg — making sentiment a practical overlay for when to run anomaly shorts.

**Tradeability today.** The index (and monthly updates) is free on Wurgler's NYU page. It is slow, low-capacity in signal terms (a handful of regime switches per decade), and best used to scale exposure: tilt away from speculative junk when sentiment is elevated, lean into it after washouts.

**Best horizon.** 6 months–3 years; regime-level.

**Caveats.** Weak unconditional market-timing power; some proxies (closed-end fund discount, IPO activity) have structurally changed since 2002; look-ahead concerns in the original PCA construction addressed only in later vintages.

**Citations.** [Baker & Wurgler 2006, JF](https://onlinelibrary.wiley.com/doi/10.1111/j.1540-6261.2006.00885.x) · [Replication/extension, Economic Inquiry](https://onlinelibrary.wiley.com/doi/10.1111/ecin.13290?af=R) · [Alpha Architect summary](https://alphaarchitect.com/predicting-stock-returns-with-investor-sentiment/)

---

### #8. VIX term structure / volatility risk premium (fear-pricing signal)

**Signal & measurement.** Slope of the VIX futures curve (contango vs. backwardation), or VIX futures basis vs. spot; short volatility when the curve is in steep contango (~84% of the time), long or flat when inverted. Qualifies as "qualitative" in that it prices *aggregate fear*, not the underlying's own price history.

**Published evidence.**
- Simon & Campasano (2014, Journal of Derivatives; 2007–2012): the VIX futures basis does not forecast spot VIX but **does** forecast VIX futures returns; shorting futures in contango (hedged with short S&P futures) was highly profitable.
- The volatility risk premium literature (Cheng 2019 and others) documents a persistent premium earned by volatility sellers.
- Cautionary out-of-sample evidence: Quantpedia's tracked implementation shows deteriorating alpha out-of-sample, and Feb 2018 ("Volmageddon") destroyed the naive short-vol products (XIV -96% in a day).

**Tradeability today.** Data is free (CBOE term structure), instruments are liquid (VIX futures, options, SVIX/UVXY structures). The premium persists because it is genuine compensation for crash risk — which means it cannot be arbitraged away, but also cannot be safely harvested unhedged.

**Best horizon.** Days to weeks per position; a permanent-harvest program with strict risk overlays.

**Caveats.** Extreme negative skew; position sizing is everything; contango signal is common knowledge and the easy roll-yield edge has compressed since ~2012. Use defined-risk structures, never naked short vol.

**Citations.** [Simon & Campasano, SSRN](https://papers.ssrn.com/sol3/papers.cfm?abstract_id=2094510) · [Journal of Derivatives version](https://jod.pm-research.com/content/21/3/54.abstract) · [Quantpedia: exploiting the VIX term structure (with OOS decay note)](https://quantpedia.com/strategies/exploiting-term-structure-of-vix-futures)

---

### #9. Mutual fund flows — the "dumb money" effect

**Signal & measurement.** Flow-implied retail sentiment per stock: aggregate mutual-fund inflows mapped through fund holdings to compute each stock's exposure to retail money movement. High flow-exposure = crowded retail favorite.

**Published evidence.**
- Frazzini & Lamont (2008, JFE): stocks favored by mutual-fund inflows earn **low subsequent returns over 6-month to 3-year horizons**; retail reallocation across funds measurably reduces investor wealth. The effect overlaps with, but is distinct from, the value effect; high flow sentiment coincides with heavy corporate issuance (linking to signal #4).
- Related: fund-flow pressure literature (Coval & Stafford 2007) shows forced flow-driven trading creates predictable price pressure and reversal — a tradable variant around fund distress.

**Tradeability today.** Fund holdings and flow data are public (N-PORT filings, ICI) but assembling the mapping is laborious; commercial versions exist (EPFR, Morningstar). Long horizon, low turnover, decent capacity. Best used as a contrarian overlay: fade what retail flows have just piled into.

**Best horizon.** 6 months–3 years.

**Caveats.** Slow signal, long drawdowns when retail favorites keep running (2020–21). Structural shift from active funds to index ETFs weakens the original stock-level mapping; modern implementations use ETF flows instead, where the evidence is younger.

**Citations.** [Frazzini & Lamont, SSRN](https://papers.ssrn.com/sol3/papers.cfm?abstract_id=776014) · [JFE version](https://www.sciencedirect.com/science/article/abs/pii/S0304405X08000184) · [NBER w11526](https://www.nber.org/system/files/working_papers/w11526/w11526.pdf)

---

### #10. Accruals anomaly (earnings-quality signal) — historically great, now the cautionary tale

**Signal & measurement.** Sloan (1996): total accruals = (earnings − cash flow from operations), scaled by assets. Long low-accrual (cash-backed earnings), short high-accrual (paper earnings) deciles.

**Published evidence.**
- Sloan (1996, The Accounting Review; 1962–1991): hedge portfolio earned **10.4% abnormal return** in the first year after formation; worked consistently for four decades.
- Green, Hand & Soliman (2011, Management Science): US hedge returns have **decayed to the point of no longer being reliably positive**, with the demise traced directly to hedge-fund capital deployed against it — the cleanest documented case of arbitrage killing an anomaly.
- Residual life: earnings-quality composites (accruals + cash-flow persistence) still add value inside broader quality models and in less-arbitraged markets.

**Tradeability today.** As a standalone US strategy: largely dead. As a component of multi-signal quality scores and as a *screen* (avoid extreme high-accrual firms — they remain disproportionately represented among blowups and restatements): still useful and free.

**Best horizon.** 12 months (annual rebalance) historically.

**Caveats.** Included at #10 deliberately: it is the best-documented example of what happens to a published fundamental anomaly under institutional crowding, and calibrates expectations for everything above it.

**Citations.** [Sloan-era evidence summary (Quantpedia)](https://quantpedia.com/strategies/accrual-anomaly) · [Green–Hand–Soliman, SSRN](https://papers.ssrn.com/sol3/papers.cfm?abstract_id=1501020) · [Management Science version](https://pubsonline.informs.org/doi/abs/10.1287/mnsc.1110.1320)

---

## 3. Honorable mentions (why they missed the cut)

- **Options flow / put-call ratio (Pan & Poteshman 2006, RFS):** low buy-to-open put/call stocks beat high ones at daily horizons — strong academic evidence, but the signal requires *signed, buy-to-open* CBOE volume that is not publicly available; the public total put/call ratio carries little of the alpha. [SSRN-era summary via CXO](https://www.cxoadvisory.com/sentiment-indicators/the-predictive-power-of-the-put-call-ratio-for-individual-stocks/)
- **AAII sentiment survey:** usable only at ≥2σ extremes as a mild contrarian tilt over 6–12 months; AAII itself concedes it "does not predict future market direction" in normal ranges. Grade C. [AAII analysis](https://www.aaii.com/journal/article/is-the-aaii-sentiment-survey-a-contrarian-indicator) · [QuantifiedStrategies backtests](https://www.quantifiedstrategies.com/aaii-and-market-sentiment-indicators/)
- **COT positioning:** mixed peer-reviewed evidence; some backtests show Sharpe improvement at positioning extremes, others find popular position-based indices produce no significant returns; 3-day reporting lag. Grade C. [Evidence review](https://www.quantifiedstrategies.com/commitments-of-traders/)
- **Social media sentiment (Twitter/StockTwits):** headline results (Bollen et al. 2011) have replicated poorly; effects that survive are small, short-lived, and noise-dominated. Grade C. [CFA Digest on StockTwits/Twitter evidence](https://rpc.cfainstitute.org/research/cfa-digest/2019/06/dig-v49-n6-4)
- **Margin debt / fear-greed composites:** popular dashboards, but no peer-reviewed long-short evidence of standalone alpha.

---

## 4. Summary table

| # | Signal | Documented edge (original evidence) | Best horizon | Decay status today | Evidence |
|---|--------|-------------------------------------|--------------|--------------------|:--:|
| 1 | SUE/PEAD + analyst revisions | ~4.2%/60 days SUE decile spread (~18% ann.); revisions drift over months | 1 wk–2 qtrs | Heavily decayed in naive form; composites still alpha-positive, esp. large caps | A |
| 2 | Insider buying (opportunistic) | 9.8%/yr VW, 21.6%/yr EW abnormal (CMP 2012); 6%+/yr purchases (JMZ 2003) | 1–12 mo | Moderate decay; purchase signal persists | A |
| 3 | Quality (F-Score / gross profit / QMJ) | 23%/yr L-S (Piotroski, 1976–96); QMJ significant in 23/24 countries | 6–24 mo | Among best survivors; premia compressed but alive | A |
| 4 | Net issuance / buybacks | +12.1% 4-yr abnormal (+45.3% value) post-buyback; issuance robust in all size groups | 6 mo–4 yr | Little documented decay — unusual | A |
| 5 | Short interest / borrow fee | ~11%/yr net CME spread; aggregate SI R²≈13% for market returns | 1–12 mo | Persists (fee = risk compensation); fee data costly | A |
| 6 | News/NLP sentiment | Positive L-S in 13–14 of ~16 markets (RavenPack 2007–18); Tetlock media-tone effects | Intraday–2 wk | Fast decay; execution race; institutional edge | B |
| 7 | Baker–Wurgler sentiment index | Conditional: speculative stocks underperform after high sentiment (1963–2002 + OOS) | 6 mo–3 yr | Replicates OOS; regime tool, not a trade | B |
| 8 | VIX term structure / vol premium | Highly profitable contango-short rules 2007–12 (Simon–Campasano) | Days–weeks | Premium persists as crash-risk pay; naive versions blew up (2018) | B |
| 9 | Fund flows (dumb money) | Retail-favored stocks underperform over 6 mo–3 yr (Frazzini–Lamont) | 6 mo–3 yr | Weakened by shift to indexing; ETF-flow variants younger | B |
| 10 | Accruals (Sloan) | 10.4%/yr hedge return 1962–1991 | 12 mo | Effectively arbitraged away in US (GHS 2011) | B (historic A) |

---

## 5. Cross-cutting caveats

1. **Post-publication decay is the base case.** McLean & Pontiff (2016, JF), across 97 published predictors: returns are **26% lower out-of-sample and 58% lower post-publication**; the ~32-point difference is investors trading on the published research. Every headline number above should be mentally haircut by at least half. [Paper (SSRN)](https://papers.ssrn.com/sol3/papers.cfm?abstract_id=2156623) · [JF version](https://onlinelibrary.wiley.com/doi/10.1111/jofi.12365)
2. **Decay is not uniform.** Signals compensating real risk (shorting premium, volatility premium) or facing arbitrage limits (borrow constraints, small-cap costs, career risk of shorting quality junk) decay least — which is exactly why net issuance, insider buying, quality, and the shorting premium top the table, while accruals and naive SUE died.
3. **Gross vs. net.** Nearly all academic spreads are gross of transaction costs, borrow fees, and market impact. High-turnover signals (news sentiment, daily options flow) can lose the entire paper edge to costs; low-turnover signals (issuance, quality) keep most of it.
4. **Data cost is the modern moat.** Free: EDGAR insider filings, shares outstanding, fundamentals, exchange short interest, VIX curve, Baker–Wurgler index. Expensive: borrow fees (Markit), tick-level news sentiment (RavenPack), signed options flow (CBOE Open-Close), estimate details (IBES). The freely available signals are more crowded but also more definitively validated.
5. **Crowding and regime risk.** Green–Hand–Soliman showed hedge-fund AUM directly killed accruals; Volmageddon 2018 and the 2021 short squeezes show the tail risk of harvesting well-known premia in size. Prefer diversified multi-signal composites (e.g., quality + issuance + insider + revisions) over any single anomaly, sized for the post-publication, net-of-cost estimate — not the headline number.

---

*Prepared for the deep-research series; not investment advice. All performance figures are as reported in the cited studies and are gross of costs unless noted.*
