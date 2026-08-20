# Synthesis: Top 3 Trading Strategies per Horizon, with Game-Theoretic Analysis

*File 05 of the deep-research series — 2026-08-20. Synthesizes reports 01–04.*

---

## 1. How this synthesis was built

The four evidence reports converge on a small number of durable facts:

1. **Only two technical effects have A-grade evidence** (report 01): medium/long-term
   trend & momentum, and short-term equity mean reversion. Everything else is a
   re-parameterization of these or noise.
2. **Every winning combination is the same template** (report 02): *one slow regime
   filter + one fast entry/selection signal + one volatility-based risk rule.*
3. **The qualitative signals that survive publication** (report 03) are those that
   compensate real risk or face arbitrage limits: quality, net issuance/buybacks,
   opportunistic insider buying, the shorting/vol premium. Naive versions of everything
   else (accruals, one-quarter SUE) were arbitraged to death.
4. **Macro works as a conditioning filter, not a switch** (report 04): the credible
   backtests (Growth-Trend Timing, NFCI, inflation-regime tilts) layer macro on price
   trend; standalone macro switches fail (yield curve as equity exit ≈ random).

Each strategy below therefore stacks: **price-based core** (report 01/02) **+
qualitative overlay** (report 03) **+ macro conditioner** (report 04), and each is
subjected to a game-theoretic stress test: *who is on the other side of this trade, why
do they keep paying you, and what happens when too many players adopt your strategy?*

### The game-theoretic lens in one page

Markets are a repeated, multi-player, adverse-selection game. A backtested edge is only
believable going forward if it maps to one of four stable equilibria:

| Equilibrium type | Why the payoff persists | Strategies built on it |
|---|---|---|
| **Risk-transfer premium** | The counterparty *rationally pays* to shed a risk (crash insurance, liquidity in panics). Payment is compensation, not exploitation — it cannot be arbitraged away, only competed down. | Mean-reversion liquidity provision, volatility premium |
| **Constrained-player game** | The losers are structurally unable to change strategy (benchmarked funds can't sell junk they're indexed to; insiders can't trade freely; institutions can't hold micro-caps). | Quality/junk, insider-following, net issuance |
| **Slow-information / herding equilibrium** | Information diffuses gradually and players anchor (under-reaction), then herd (over-extension). Being early to the middle of the move is positive-sum against both the anchored and the late herd. | Trend following, momentum, PEAD |
| **Coordination-game fragility** | Everyone knows the trade, and everyone knows everyone knows — the edge decays or inverts once crowded (naive SUE, accruals, RSI(2) post-2010, yield-curve inversion 2022–24). | The failure list — what these strategies must avoid |

The last row is the discipline: any strategy whose profit depends purely on *other
people not knowing about it* is a melting ice cube (McLean & Pontiff: −26% out-of-sample,
−58% post-publication). The nine strategies below are chosen because their core engine
sits in one of the first three rows.

---

## 2. SHORT-TERM (intraday to ~2 weeks): Top 3

### 🥇 S1. Regime-Filtered Mean Reversion ("Paid Liquidity Provider")

**Core engine:** RSI(2) < 10 (or IBS < 0.2, or 7-day low) on SPY/QQQ/liquid large caps,
**only when price > 200-day SMA**; exit on RSI(2) > 65–70 or close > 5-day SMA.
Position size inversely to ATR; optional Sahm-rule/NFCI veto (no dip-buying while
unemployment trends up AND financial conditions tighten).

**Evidence base:** 73–75% win rate, ~0.9%/trade, max DD ~31% at only 18% exposure
(SPY 1993–2024); Alvarez RSI2<15 variant ~doubled CAGR and halved drawdown; IBS variants
74–78% win rate, ~15% CAGR at 36% exposure (reports 01 §4–6, 02 §1.1).

**Game theory — why the counterparty keeps paying:** A 2-day oversold close is, mechanically,
a moment when someone *must* sell — margin calls, risk-limit stops, fund redemptions,
retail capitulation. These are **constrained players**: their utility function at that
moment is "get flat now," not "get a good price." Buying from them is classic liquidity
provision — a risk-transfer premium, not an informational edge. That is why the signal has
paid for 30 years in public view. The 200-day filter is the game-theoretic keystone: below
the 200-day, the seller across from you may be *informed* (2008-style cascades), and the
game flips from liquidity provision to adverse selection. The filter keeps you playing only
the game you win.

**Crowding/failure analysis:** The edge has visibly compressed post-2010 (more liquidity
providers competing for the same panicked sellers), and the strategy's tail risk is
correlated — every liquidity provider withdraws in the same crash. Expect roughly half
the historical per-trade edge; never trade it without the regime filter; size for the
occasional −5σ loser that the 75% win rate conceals.

### 🥈 S2. Opening Range Breakout on "Stocks in Play" (Attention Auction)

**Core engine:** Each morning, screen the top ~20 stocks by relative volume (news-driven
attention); trade the direction of the first 5-minute bar on a break of the opening range;
stop at the opposite range extreme; ATR-scaled fixed-fractional sizing; flat by close.

**Evidence base:** Zarattini, Barbon & Aziz (2024): Sharpe 2.81, ~36% annualized alpha,
>1,600% net 2016–2023; independent QuantConnect replication Sharpe 2.4, beta ≈ 0
(report 02 §1.2–1.3).

**Game theory — the morning coordination game:** A stock gapping on real news is a
one-day coordination game with no established equilibrium price. The opening auction
seeds a focal point (Schelling point); the first 5-minute range is the visible battle
between yesterday's anchored holders and today's news-driven entrants. Breaking the range
reveals which side has exhausted its ammunition — trading *with* the break is siding with
the players who still have orders to work (institutions scaling in over hours, shorts
forced to cover). The relative-volume screen is what makes it work: it selects only games
where genuinely new information forces re-coordination, filtering out ranges that break on
noise. The 10R-asymmetric variants show the same engine with a lottery-payoff overlay
(~25% win rate, huge winners) — expectancy from convexity, not accuracy.

**Crowding/failure analysis:** The binding constraint is microstructure, not discovery:
replication shows net PnL crosses zero at ~2.2¢/share slippage. This is a **capacity-limited
race** — the edge survives publication because it cannot absorb institutional size, but that
same fact means retail execution quality decides everything. Paper-trade the slippage before
believing the backtest; assume post-publication decay is real but not yet measured.

### 🥉 S3. Event-Drift Rider: PEAD + Revisions with Sentiment Timing

**Core engine:** After earnings, buy large-cap stocks with top-decile multi-quarter SUE
composites AND upward analyst-revision momentum; hold 1–8 weeks into the drift. Condition
aggressiveness on the news-sentiment tape; use the put/call & VIX regime to avoid initiating
during vol spikes. Long-biased; the short leg only via avoiding/underweighting negative-drift
names (borrow costs eat the short side).

**Evidence base:** Bernard-Thomas ~4.2%/60-day decile spread historically; naive form
decayed but multi-quarter composites still alpha-positive, strongest in large caps;
Gleason & Lee post-forecast-revision drift; Chan-Jegadeesh-Lakonishok earnings momentum
(report 03 §1, 06).

**Game theory — under-reaction as anchoring equilibrium:** PEAD exists because the
marginal holder anchors on pre-announcement expectations and updates slowly (limited
attention is a *structural* constraint of human and mandate-bound players — a fund that
must wait for its committee meeting cannot reprice in an hour). The drift is the visible
trace of sequential belief-updating. The game-theoretic catch: this is the row-4 danger
zone — naive SUE was crowded to near-zero in large caps by the 2000s. The residual
equilibrium is in the *composite* signals (multi-quarter surprise patterns, revision
paths) that are more expensive to compute and slower to crowd — you are now playing
against the anchored, ahead of the slow, and *alongside* sophisticated quants, which is
why this ranks third and deserves the smallest allocation.

**Crowding/failure analysis:** Event risk is concentrated (the next earnings print can
erase the drift); the strategy dies in indiscriminate risk-off tapes where all
idiosyncratic signals are overwhelmed by factor flows — hence the vol-regime conditioner.

---

## 3. MEDIUM-TERM (weeks to months): Top 3

### 🥇 M1. Regime-Filtered Momentum Portfolio (Clenow chassis + quality/issuance screens)

**Core engine:** Rank liquid stocks by volatility-adjusted momentum (90-day regression
slope × R²); hold the top decile ONLY while the index > 200-day SMA and each stock > its
100-day MA; equal-risk ATR sizing; rebalance twice monthly. Overlay from report 03:
exclude heavy share-diluters, high-borrow-fee names, and bottom-quality (F-Score ≤ 3)
stocks from the buy list; treat clustered opportunistic insider buying as a tie-breaker.

**Evidence base:** Clenow book ~12% CAGR 1999–2014 through two bears; replications ~9%
CAGR, max DD ~11%, Sharpe ~1.07; underlying 12-1 momentum factor: ~1%/month for 30 years
out-of-sample (reports 01 §2, 02 §2.1); screens: net issuance robust in all size groups
with no documented decay, shorting-fee avoidance ≈ free loss-avoidance (report 03 §4–5).

**Game theory — herding with an exit plan:** Momentum profits come from two sequential
crowds: early under-reaction (anchored players, as in PEAD) and late herding (trend
chasers extrapolating). The momentum trader's game is to join the herd *after* the
information laggards and *before* the euphoric top — profiting from both the slow and the
late. The known catastrophic failure mode is the **momentum crash**: when the herd
stampedes out simultaneously (1932: −91%; 2009: −73%, report 01 §2), momentum holders
discover they were all playing the same strategy — a coordination-game collapse. The
200-day index filter and ATR sizing are precisely the devices that de-correlate you from
the crowd at the crash point: Barroso & Santa-Clara showed vol-scaling alone lifts Sharpe
0.53 → 0.97 and nearly eliminates the crash left tail. The quality/issuance screens add a
constrained-player edge: you refuse to buy the junk that benchmarked funds and lottery-
seeking retail *must* or *will* hold.

**Crowding/failure analysis:** Momentum is the most-published anomaly on earth and still
pays — the accepted game-theoretic explanation is that its drawdowns are career-ending for
professionals (limits to arbitrage: no CIO survives −73%), so the capacity to hold it
through crashes is itself the scarce resource you are compensated for. It will underperform
raw indices in relentless bull markets; that is the premium's price, not a malfunction.

### 🥈 M2. Growth-Trend Timing (macro-gated trend following)

**Core engine:** Hold 100% equities while unemployment ≤ its 12-month MA (macro benign),
*regardless of price*. When unemployment > 12-month MA (macro warning), switch on a
10-month SMA trend filter: equities above, T-bills/short duration below. Optional
refinements from report 04: NFCI rising + HY OAS above its 12-month MA and widening =
tighten the trigger; re-steepening yield curve after inversion = raise alert level.

**Evidence base:** Allocate Smartly independent backtest: 9.8% vs 8.5% CAGR vs 60/40
(1981–2019, net of frictions) with materially reduced drawdown, in cash <15% of the time;
confirmed back to 1930 (report 04 §3); Sahm-rule recession detection 11/11 since 1950;
NFCI-timed SPY 11.8% vs 10.4% CAGR (report 04 §4).

**Game theory — playing trend-following only when it's positive-sum:** Unconditional
trend-following on one equity index is roughly zero-sum against whipsaw costs — the
counterparty who pays trend-followers (the panicked seller in a genuine bear market) only
shows up in recessions. GTT is a **game-selection strategy**: the unemployment trend tells
you whether the recession game (where trend wins) or the chop game (where trend loses) is
being played, and you only sit at the table when the fish are there. This dodges the
coordination-fragility of pure macro switches: the 2022–24 episode broke the yield curve,
LEI, and Sahm rule *as standalone signals* simultaneously (report 04, caveat 2), but GTT
stayed invested through 2022–24 because it demands macro *and* price confirmation — a
two-key launch protocol against false macro alarms.

**Crowding/failure analysis:** Fails on fast exogenous crashes (COVID: signal confirmed
near the bottom) — it insures against recessions, not meteors. Sample is ~12 recessions;
treat the CAGR edge as noise and the drawdown reduction as the real product. Low turnover
and macro-data breadth make it nearly crowding-proof: its capacity is the entire equity
market, and its "cost" (tracking error against buy-and-hold in melt-ups) is exactly what
most professionals cannot afford to pay — a constrained-player moat.

### 🥉 M3. Vol-Premium Harvest with Regime Brakes

**Core engine:** Systematically short volatility (VIX futures in contango / defined-risk
option structures) ONLY while: VIX curve in contango, NFCI benign, and no macro warning
(M2's gate). Flat or long vol when the curve inverts. Strict convexity limits: defined-risk
structures only, sized so a 2018-style event costs a planned, bounded amount. Contrarian
add-on from report 04: scale into equities when VIX > 30 with a normalizing curve
(70–83% positive 6-month forward, avg +12.4%).

**Evidence base:** Simon & Campasano contango-shorting highly profitable 2007–2012;
volatility risk premium persistent across the literature; VIX-conditioned allocation
14.1% net CAGR vs 9.9% benchmark out-of-sample 2017–2026 (reports 03 §8, 04 §10).

**Game theory — selling insurance in an insurance-buyer's market:** The VRP is the
cleanest risk-transfer equilibrium in finance: institutions with convex liabilities
(pensions, structured-product desks, mandate-bound hedgers) are *contractually required*
to buy crash protection, and someone must warehouse that risk. The premium persists in
full public view because it is payment for a risk nobody wants, not an informational
edge — it cannot be arbitraged away, only competed down (post-2012 compression is
documented). The catastrophic counter-case is Volmageddon (Feb 2018, XIV −96% in a day):
naive short-vol players discovered they were in a **crowded coordination game** where
everyone's stop-loss was everyone else's sell order. The regime brakes (curve inversion =
stand down) and defined-risk structures are what separate harvesting the premium from
being the premium.

**Crowding/failure analysis:** Ranked third because the return distribution is maximally
hostile to human psychology and sizing errors: years of small wins punctuated by instant
large losses. The edge is real and persistent; most players who attempt it are not.

---

## 4. LONG-TERM (months to years): Top 3

### 🥇 L1. Dual Momentum Across Asset Classes (GEM chassis + inflation-regime awareness)

**Core engine:** Monthly: if global equities' 12-month excess return > T-bills (absolute
momentum), hold the stronger of US vs international equities (relative momentum); else
rotate to aggregate bonds. Report-04 refinement: in confirmed inflationary regimes (CPI
accelerating above ~4–5%), the defensive asset switches from nominal bonds to a
commodities/trend/TIPS sleeve — the 2022 fix, when stocks *and* bonds fell together.

**Evidence base:** 17.4% CAGR, Sharpe 0.87, max DD −22.7% (1974–2013) vs ACWI 8.9%/−60%;
independent 40-year test 12.3% CAGR, Sharpe 0.98; the combination dominates either
component alone (absolute only: 12.7%/−24%; relative only: 14.4%/−53%) — the cleanest
published proof of signal orthogonality (report 02 §3.1). Inflation regime evidence:
equities −7%/yr real, commodities +14%, trend +25% in inflationary regimes over 95 years
(report 04 §8).

**Game theory — two different games, one referee:** Relative momentum plays the herding
equilibrium *across* asset classes (capital migrates slowly between regions — institutional
reallocation takes quarters, and you front-run its middle). Absolute momentum plays the
recession risk-transfer game (M2's logic at the asset-class level). The genius of the
pairing is game-theoretic complementarity: each component's losing regime is the other's
winning regime, so no single counterparty class can bleed you. Its known post-publication
softness (lagged 60/40 in 2014–2024's US mega-bull) is the standard price of insurance in
a decade with no fire — and the moat is again behavioral: the strategy demands holding a
single "wrong-looking" asset for quarters, a tracking-error pain that benchmarked
professionals cannot take. You are paid for tolerating what institutions are forbidden to.

**Crowding/failure analysis:** Whipsaw in V-shaped crashes (monthly signal missed the
2020 round trip); concentrated holdings; post-2013 US-only dominance flattered buy-and-hold
comparisons. Capacity is effectively unlimited; decay risk is low but the 17% CAGR headline
is a 1974–2013 artifact — plan on high single digits with ~half the market's drawdown.

### 🥈 L2. Trend-Filtered Global Multi-Asset (Faber GTAA chassis)

**Core engine:** Five sleeves at 20% (US equities, international equities, 10-year bonds,
REITs, commodities); monthly, hold each sleeve if above its 10-month SMA, else that sleeve
sits in T-bills. Each sleeve decides independently. Optional aggressive tilt: within the
universe, overweight the top-3 by blended 1/3/6/12-month momentum (Faber's GTAA-Aggressive,
converging with L1).

**Evidence base:** 10.5% CAGR vs 9.9% buy-and-hold with max DD −9.4% vs −46% (1973–2012);
S&P-only leg validated 1901–2012; true out-of-sample 2006–2025: Sharpe 0.68, max DD −11.7%
through GFC, COVID, and 2022 — the drawdown-control claim survived 20 years of live data
(report 02 §3.2).

**Game theory — de-correlated exits from a correlated crowd:** Diversification's classic
failure is that in crises all assets fall together — because every diversified holder faces
the same margin clerk (a correlated forced-seller game). Per-sleeve trend filters break the
correlation *of your exits*: each asset leaves the portfolio on its own schedule, months
before the panic-liquidation phase where everyone else's correlation goes to 1. You
effectively pre-play the crowd's forced move. The cost — whipsaw in sideways years (2011,
2015–16) — is a small repeated premium paid for crash re-insurance; the counterparties are
the buy-and-hold masses whose mandate or inattention forbids exiting. With 137 years of
evidence that trend has paid in every decade (report 02 §3.3), this is the row-3 equilibrium
harvested with row-1 insurance economics.

**Crowding/failure analysis:** Nearly crowding-immune (monthly, param-light, capacity ≈
global markets). Its realistic promise is Faber's own: equity-like returns with bond-like
drawdowns — *not* outperformance in bull markets. Taxable investors pay for the turnover.

### 🥉 L3. Quality-Value Compounder with Valuation-Set Expectations

**Core engine:** Long-only, annually rebalanced portfolio of stocks passing a
constrained-player gauntlet: high Piotroski F-Score / gross profitability (quality), net
share *shrinkers* (buybacks without dilution), no high-borrow-fee/high-short-interest
names, insider-buying clusters as an entry accelerant. Position-level valuation from value
composites; portfolio-level expectations (and contribution/glidepath decisions) set by
Excess CAPE Yield; country tilts toward low-CAPE markets. Baker-Wurgler sentiment as a
regime dial: lean defensive when speculative sentiment is frothy, add aggressively after
washouts.

**Evidence base:** Piotroski 23%/yr L-S 1976–96, 18.3%/yr market-adjusted in 2003–2015
replication; QMJ significant in 23/24 countries and defensive in downturns; buyback
anomaly +12.1% 4-year abnormal (+45.3% in value) with **no documented post-publication
decay**; opportunistic insider buying 9.8–21.6%/yr abnormal; CAPE R² up to ~0.8 for
10-year returns, monotonic across deciles (reports 03 §2–4, 7; 04 §7).

**Game theory — the arbitrage-limits fortress:** Every component exploits a counterparty
who *cannot* switch strategies. Junk stocks stay overpriced because lottery-preference
retail wants them and shorting them is costly and career-risky (QMJ's short leg).
Buyback/issuance signals work because managements exploit their own information asymmetry
*against the investing public* — following them is joining the informed side of a legally
sanctioned asymmetric game, and it hasn't decayed because the counterparty (firms issuing
overpriced shares to inattentive buyers) regenerates every cycle. Insider purchases are the
same asymmetry read directly from Form 4. CAPE sets expectations because at 10-year
horizons the game stops being adversarial at all — returns converge to arithmetic
(valuation + growth + payout), a game against no one. This is the lowest-decay, highest-
capacity strategy in the entire study; it is ranked third for *trading* purposes only
because its edge needs 5–15 years and tolerates multi-year stretches of looking wrong
(2020–21 junk rallies).

**Crowding/failure analysis:** Quality long-short bleeds in speculative melt-ups;
valuation signals have been "wrong" on the US for a decade (CAPE mean itself drifted);
definition sprawl in "quality" invites data-mining. Mitigation: multi-signal composite,
long-only implementation, decade-long evaluation windows.

---

## 5. The meta-game: portfolio of strategies

The nine strategies are deliberately drawn from different equilibrium rows, so their
failure states anti-correlate:

| | Bull grind | Panic crash | Choppy range | Inflation shock |
|---|---|---|---|---|
| S1 Mean reversion | pays | **fails** (filtered out) | pays best | neutral |
| S2 ORB | pays | pays (vol = opportunity) | neutral | neutral |
| M1 Momentum | pays best | **fails** (vol-scaled) | bleeds | pays |
| M2 GTT | pays | **saves you** | small bleed | neutral |
| M3 Vol premium | pays | **fails** (braked) | pays | neutral |
| L1 Dual momentum | pays | saves you | bleeds | pays (with fix) |
| L2 GTAA | pays | **saves you best** | bleeds | pays (commodity sleeve) |
| L3 Quality-value | lags | relative saves | pays | mixed |

Game-theoretically this is the final move: an opponent (the market regime) that can defect
against any single strategy cannot defect against a mixed strategy spanning liquidity
provision, insurance selling, insurance buying, herding, and arbitrage-limit harvesting
simultaneously. The mixed strategy is the equilibrium response to regime uncertainty —
which is why every credible multi-decade track record (AQR's 137-year trend study, the
GTAA out-of-sample decades) is a *portfolio* of modest edges, not one great signal.

## 6. Standing caveats (apply to every number above)

1. **Haircut everything ~50%**: McLean & Pontiff decay (−26% OOS, −58% post-publication)
   is the base case; the numbers cited are historical description, not forecast.
2. **The macro sample is ~12 recessions**; 2022–24 broke three celebrated indicators at
   once. Macro belongs in the conditioning layer only.
3. **Costs, slippage and borrow fees** are excluded from most cited academic spreads;
   the short-term strategies are the most cost-fragile (S2's edge dies at ~2.2¢/share).
4. **Hit rate is a design choice, not an edge** — expectancy and drawdown are the only
   metrics that matter; the 75%+ win-rate strategies carry the fattest left tails.
5. **This is research, not investment advice.**

---

*End of series. Files 01–04 contain the per-question top-10 evidence tables and full citations.*
