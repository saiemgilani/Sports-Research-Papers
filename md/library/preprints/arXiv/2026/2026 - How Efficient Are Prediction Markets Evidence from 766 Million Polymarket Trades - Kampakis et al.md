<!-- source: library/preprints/arXiv/2026/2026 - How Efficient Are Prediction Markets Evidence from 766 Million Polymarket Trades - Kampakis et al.pdf -->
<!-- item: https://arxiv.org/abs/2612.15568 -->
<!-- authors: Stylianos Kampakis, Jiaqi Sun, Nikan Firoozye -->
<!-- machine conversion from the stored PDF via pdftotext, 2026-12-26; equations, tables and figures are NOT preserved - consult the PDF for those -->

# How Efficient Are Prediction Markets? Evidence from 766 Million Polymarket Trades

                                                             How Efficient Are Prediction Markets?
                                                                        Evidence from 766 Million Polymarket Trades

                                                                     Stylianos Kampakis∗1 , Jiaqi Sun2 , and Nikan Firoozye2
                                                                    1
                                                                     Tesseract Academy (https://tesseract.academy), London, UK
                                                             2
                                                                 Department of Computer Science, University College London, London, UK
arXiv:2612.15568v1 [q-fin.ST] 7 Sep 2026




                                                                                          December 11, 2026



                                                                                                 Abstract
                                                          Prediction-market prices are widely interpreted as implied probabilities of real-world events.
                                                     However, venue-wide statistical accuracy neither implies that prices are informationally
                                                     unbeatable nor that observed mispricings constitute tradable alpha. This paper presents an
                                                     empirical investigation of market efficiency on Polymarket from 2022 to 2026, evaluating a
                                                     frozen universe of 491,202 standard, cleanly resolved markets constructed from 766,412,707
                                                     on-chain trades and 1,233 historical order-book series. We establish a three-tier hierarchy of
                                                     efficiency claims: calibration, incremental prediction, and tradable execution.
                                                         We report four principal findings. First, while aggregate prices demonstrate substantial
                                                     forecasting skill (Brier Skill Score between 0.54 and 0.73), calibration errors are heavily
                                                     concentrated in thin contracts: at seven days before close, Expected Calibration Error
                                                     (ECE) in the lowest-volume quartile is triple that of the highest (> 3 pp vs. < 1 pp), with
                                                     86 % of this gap surviving quote-freshness controls. Second, the apparent improvement in
                                                     calibration near close is an artifact of administrative countdown clocks; re-anchoring to
                                                     outcome-independent information clocks shows flat or reversing calibration profiles. Third,
                                                     a prominent count-weighted reverse favourite–longshot bias (−12.3 pp gap in [0.90, 0.95]
                                                     favourites) completely reverses under volume weighting (+6.3 pp), revealing that the anomaly
                                                     is located in economically negligible markets (median sports favourite volume: $37). Fourth,
                                                     a leakage-safe gradient-boosting model fails to outperform raw market prices out-of-sample
                                                     (AUC 0.955,4 vs. 0.956,3), and candidate order-book taker strategies yield negative returns
                                                     (−14% to −53%) after fees and half-spreads, while passive maker profitability collapses above
                                                     a $15 capital cap. We conclude that Polymarket is highly efficient where capital is committed,
                                                     while apparent statistical anomalies reside precisely where credible execution is impossible.
                                                     Keywords: Prediction Markets, Market Microstructure, Polymarket, Calibration, Favourite–
                                                     Longshot Bias, Market Efficiency, Information Clocks.
                                                     JEL Classification: G14, D82, C53, C58.


                                           1        Introduction
                                           Prediction markets allow market participants to trade state-contingent claims that pay a fixed
                                           cash flow if a specified real-world event occurs and zero otherwise. Under risk neutrality and
                                           standard frictionless market conditions, the equilibrium price p ∈ [0, 1] of a binary contract can
                                           be directly interpreted as the market’s consensus probability of the event (Wolfers and Zitzewitz,
                                           2004; Manski, 2006). Because each contract has an unambiguous, observable terminal outcome
                                               ∗
                                                   Corresponding author: stelios@thetesseractacademy.com



                                                                                                     1

Figure 1: Daily live-market counts on Polymarket from metadata records (logarithmic scale). Thesis
tests commence with the continuous trade tape on 21 November 2022.


y ∈ {0, 1}, prediction markets provide an ideal empirical laboratory to test the informational
efficiency of financial markets (Fama, 1970).
     Historically, empirical studies focused on election markets such as the Iowa Electronic
Markets, concluding that prediction markets generally outperform polls and expert consensus
(Berg et al., 2008). Over the 2022–2026 period, however, the landscape of information aggregation
shifted dramatically with the emergence of decentralized, order-book-based prediction venues.
Polymarket, built on the Polygon blockchain, expanded from roughly 27 active markets per
day in 2020 to over 41,000 in 2026, capturing billions of dollars in volume across politics,
macroeconomics, geopolitics, sports, and science.
     Despite this explosive growth, evaluating whether modern prediction markets are “efficient”
presents profound econometric and microstructure challenges. First, aggregate catalogue growth
heavily inflates the listing count with thinly traded contracts: approximately 96 % of all markets
in our four-year sample were created in 2025–2026, creating a heavy long tail of illiquid listings.
Second, standard accuracy metrics (such as the Brier score) computed across an entire venue
can easily conflate informative, deep markets with stale, uninformative ones. Third, statistical
miscalibration does not automatically translate into tradable excess returns: bid–ask spreads,
exchange fees, adverse selection, and finite order-book depth can rapidly consume apparent
statistical anomalies.
     To address these challenges, this paper proposes a strict, layered hierarchy of efficiency
claims:

   1. Calibration Efficiency: Do quoted market prices match empirical outcome frequencies
      across the cross-section and across time horizons?

   2. Predictive Efficiency: Can an econometric or machine-learning model, restricted strictly
      to information available at the snapshot time, improve upon the market-implied probability
      out of sample?

   3. Execution Efficiency: Do candidate trading signals generated by statistical anomalies
      survive economic volume weighting, exchange fees, bid–ask spreads, slippage, and observable
      order-book capacity?

    Using a comprehensive dataset comprising 766,412,707 on-chain trade records and a frozen
universe of 491,202 standard, cleanly resolved markets, alongside 1,233 historical order-book
series, we conduct a systematic evaluation across this three-tier framework.


                                                2

   Our core finding is conditional: Polymarket is remarkably informationally efficient in liquid,
economically active markets, while its most prominent statistical biases reside in thin, stale
contracts where execution is impossible. Specifically:

    • Aggregate Skill and the Liquidity Gradient: Market prices exhibit substantial
      forecasting power over base-rate benchmarks across all horizons (BSS ∈ [0.54, 0.73]).
      However, calibration error is three times larger in the lowest-volume quartile than in the
      highest quartile. Over 86 % of this gap persists after enforcing a 48-hour trade-freshness
      filter, showing that low liquidity reflects structural informational frictions rather than
      simple timestamp staleness.

    • The Administrative Clock Illusion: Price discovery appears to accelerate near the
      official closing time under an administrative countdown clock (T − close). However, when
      re-anchored to outcome-independent information clocks (such as the moment quotes exit
      a neutral band or make their final material move), calibration is flat or deteriorating.
      Apparent near-close learning is largely a measurement artifact caused by administrative
      close times lagging the actual arrival of event information.

    • The Reverse Favourite–Longshot Illusion: In unweighted listings, Polymarket displays
      a pronounced reverse favourite–longshot bias: longshots (p ∈ [0.05, 0.10]) are underpriced
      (+3.4 pp) and favourites (p ∈ [0.90, 0.95]) are severely overpriced (−12.3 pp). However,
      weighting by pre-cutoff committed volume completely reverses the sign of the favourite
      gap (to +6.3 pp). In sports, where the count-weighted gap is largest (−6.9 pp), the median
      market had traded only $37 prior to the snapshot.

    • Failure of Alpha under Predictive and Execution Gates: A leakage-safe gradient-
      boosting model trained on pre-2026 data fails to outperform the contemporaneous market
      price on a 228,809-observation temporal holdout (AUC 0.955,4 vs. 0.956,3). In order-book
      execution backtests, all candidate taker strategies yield negative returns (−14% to −53%)
      after fees and spreads. Passive market making yields positive returns only under micro-scale
      assumptions (≤ $15/market) and plunges into deep losses at scale.


2     Data and Empirical Methodology
2.1    Data Lineage and Frozen Market Universe
The empirical analysis draws on two primary data sources:

    1. Broad Trade Tape & Metadata: The Hugging Face SII Polymarket dataset, contain-
       ing 766,412,707 reconstructed on-chain OrderFilled transactions and 1,019,069 market
       metadata records spanning 21 November 2022 to 4 May 2026.

    2. Historical Order-Book Archive: The Telonex microstructure export (26 June 2026),
       containing 1,233 markets with full Level-2/Level-3 quotes, book snapshots, and trade
       records.

    To prevent look-ahead bias and data snooping, we freeze the primary research universe prior
to testing. A market enters the universe if it: (i) is a standard event market (excluding mechanical,
short-horizon automated “Up/Down” series); (ii) resolves cleanly with a final terminal price
≥ 0.95 for one outcome; (iii) contains positive traded volume; (iv) possesses internally consistent
timestamps; and (v) was created between 21 November 2022 and 30 April 2026. This yields a
clean universe of N = 491,202 markets.




                                                 3

2.2   Known-at-Time Snapshots and Freshness
For each market m with administrative close tc,m , we construct fixed-horizon snapshots at seven
target rungs h ∈ {T −30d, T −14d, T −7d, T −72h, T −24h, T −6h, T −1h}. The snapshot price
pm,h is defined as the price of the final trade executed at or before tm,h = tc,m − h:

                      pm,h = price of last trade with timestamp τ ≤ tm,h .                                        (1)

This backward-join construction strictly prevents future trade leakage. We define the trade
                                  ⋆ . A snapshot is classified as fresh if s
age (staleness) as sm,h = tm,h − τm,h                                           m,h ≤ 48 hours.
Cumulative pre-cutoff volume Vm,h is aggregated strictly over τ ≤ tm,h . The resulting efficiency
atlas comprises 1,401,619 market–horizon observations.

2.3   Calibration Metrics and Scoring Rules
Let pm ∈ [0, 1] be the quoted price and ym ∈ {0, 1} be the binary outcome. For B discrete price
bins with nb markets per bin, Expected Calibration Error (ECE) is defined as:
                                                B
                                               ∑︂ nb
                                     ECE =               |ȳb − p̄b | .                                           (2)
                                                     N
                                               b=1

We report signed calibration gaps ∆b = ȳb − p̄b , where ∆ < 0 denotes overpricing and ∆ > 0
denotes underpricing.
    Overall probabilistic accuracy is measured via the Brier Score (BS) and decomposed into
reliability, resolution, and uncertainty components (Murphy, 1973):
             N                       B                                    B
       1 ∑︂                       1 ∑︂                                1 ∑︂
  BS =      (pm − ym )2 =              nb (p̄b − ȳb )2        −           nb (ȳb − ȳ)2        + ȳ(1 − ȳ) .   (3)
       N                         N                                   N                             ⏞ ⏟⏟ ⏞
            m=1
                                 ⏞ b=1 ⏟⏟             ⏞              ⏞ b=1 ⏟⏟           ⏞          Uncertainty
                              Reliability (Calibration Loss)       Resolution (Discrimination)

The Brier Skill Score relative to an unconditional marginal base rate ȳ is:
                                                          BS
                                         BSS = 1 −              .                                                 (4)
                                                         BSbase

2.4   Information Clocks vs. Administrative Clocks
To test whether price discovery reflects true learning or an administrative countdown artifact,
we evaluate calibration along four distinct clocks:

  1. Administrative Clock: Time elapsed prior to official listed market close tc,m .

  2. Winner-Crossing Clock: Time relative to the first point when the eventual winning
     outcome crosses p ≥ 0.80.

  3. Band-Exit Clock (Outcome-Independent): Time relative to when the market price
     first permanently exits the neutral uncertainty band [0.30, 0.70].

  4. Last-Material-Move Clock (Outcome-Independent): Time relative to the final
     absolute price move exceeding 15 pp.

We compare core ECE (excluding mechanically settled bins p ≥ 0.95) across a fixed sub-universe
of markets observed at all horizons.




                                                     4

3     Empirical Results
3.1   Aggregate Forecast Quality and the Liquidity Gradient
Polymarket prices exhibit substantial aggregate predictive power. Table 1 reports the Brier Skill
Score at the T −24h horizon across market duration buckets. The skill score is uniformly positive,
rising from 0.28 for ultra-short markets (≤ 2 days) to 0.91 for long-lived markets (> 30 days).

Table 1: Brier Skill Score at T −24h by market duration. Positive values denote improvement over an
unconditional base-rate forecast.

               Market Duration      Market Count (N )       Brier Skill Score (BSS)
               ≤ 2 days                    129,582                     0.28
               2–7 days                    142,819                     0.50
               7–30 days                   110,424                     0.69
               > 30 days                    46,359                     0.91

    The Brier decomposition (Figure 2) confirms that the aggregate reliability component is near
zero across all duration cohorts. Forecast variance is almost entirely driven by resolution—the
market’s ability to separate winners from losers—rather than systemic over- or under-confidence.




Figure 2: Brier score decomposition into reliability (calibration loss) and resolution components at
T −24h, grouped by market duration.

    However, aggregate accuracy conceals a severe liquidity gradient. Figure 3 displays ECE
stratified by known-at-time pre-cutoff volume quartiles across horizons. At T −7d, the least
liquid quartile suffers an ECE of over 3.0 pp, whereas the most liquid quartile achieves an ECE
below 1.0 pp. Restricting the sample to fresh trades (sm,h ≤ 48h) reduces the thin-minus-thick
gap only slightly, from 2.33 pp to 2.01 pp; thus, 86 % of the miscalibration in thin markets reflects
genuine market thinness rather than stale prices.

3.2   Price Discovery and Measurement Clocks
Under the conventional administrative clock, market calibration appears to improve monotonically
as close approaches (Table 2, Figure 4), with core ECE dropping from 1.11 pp at T −30d to
0.39 pp at T −1h on a fixed sub-universe of 20,725 markets.

                                                 5

  Figure 3: Expected Calibration Error by pre-cutoff volume quartile across observation horizons.




      Table 2: Core ECE ( pp) on a fixed sub-universe under alternative measurement clocks.

         Measurement Clock           T−30d     T−7d     T−1h      Observed Trajectory
         Administrative End Date       1.11      0.88     0.39    Monotonic improvement
         Winner-Crossing Clock         2.40      2.55     2.87    Flat / slight reversal
         Band-Exit Clock               2.45      2.51     2.82    Flat / slight reversal
         Last-Material-Move Clock      3.02      3.84     5.20    Substantial reversal




Figure 4: Core ECE under administrative vs. winner-crossing clocks for changing vs. fixed market
universes.



                                                6

    However, when time is measured relative to information arrival proxies, this learning curve
vanishes. Under the outcome-independent Band-Exit clock, ECE is 2.45 pp at T−30d and 2.82 pp
at T −1h. Under the Last-Material-Move clock, ECE widens to 5.20 pp. Because administrative
end dates often lag the actual moment an event’s outcome becomes certain, prices observed
near the administrative close reflect post-resolution states rather than real-time informational
learning.

3.3    The Reverse Favourite–Longshot Regularity
Table 3 details the reliability profile across the price distribution at T − 7d. In equal-count
weighting, Polymarket exhibits a persistent reverse favourite–longshot bias: longshots (p ∈
[0.05, 0.10]) are underpriced by +3.4 pp, while extreme favourites (p ∈ [0.90, 0.95]) are overpriced
by −12.3 pp (95% CI: [−14.6, −10.2] pp).
Table 3: Reliability curve points at T −7d. Signed gap is realised frequency minus mean price (ȳ − p̄).

  Price Band     Count-Weighted Gap          95 % Confidence Interval      Volume-Weighted Gap
  [0.05, 0.10]           +3.4 pp                   [+2.7, +4.2] pp                   +1.1 pp
  [0.70, 0.80]           −3.4 pp                   [−4.5, −2.3] pp                   +2.8 pp
  [0.80, 0.90]           −6.6 pp                   [−8.4, −5.0] pp                   +9.0 pp
  [0.90, 0.95]           −12.3 pp                 [−14.6, −10.2] pp                  +6.3 pp
  ≥ 0.95                 −1.3 pp                   [−1.9, −0.7] pp                   +0.2 pp




  Figure 5: Realised frequency minus price for T −7d favourites (p ∈ [0.80, 0.95)) across categories.

    Crucially, economic weighting fundamentally alters this conclusion. When weighted by
pre-cutoff volume, the gap in the [0.90, 0.95] favourite bucket shifts from −12.3 pp to +6.3 pp.
As shown in Figure 5, the count-weighted favourite anomaly is heavily driven by sports contracts
(gap of −6.90 pp), where the median market had accumulated only $37 of trading volume. Equal
weighting confers outsized influence onto thousands of micro-stakes sports markets; in deep,
liquid categories (politics, macroeconomics), favourites are well-calibrated.

3.4    Predictive Efficiency: Machine Learning Holdout Benchmark
To test predictive efficiency, we train a leakage-safe LightGBM model using only known-at-time
price dynamics, trade age, volume, and categorization features on data prior to 1 January 2026,

                                                   7

evaluating performance on a temporal holdout of 228,809 observations in 2026.




Figure 6: Out-of-sample predictive benchmark on 228,809 temporal holdout observations (2026). The
market price outperforms the fitted model on AUC and Brier Score.

    As shown in Figure 6, the predictive model achieves an out-of-sample AUC of 0.955,4 and
a Brier Score of 0.077,84, compared to an AUC of 0.956,3 and Brier Score of 0.077,10 for the
contemporaneous market price itself. Although the model achieves a marginally lower scalar
ECE (0.59 pp vs. 0.72 pp), it fails to generate incremental discriminative power over the raw
price.

3.5    Execution Efficiency: Taker Attrition and Maker Capacity
Finally, we subject candidate trading strategies to execution tests using historical Level-2/Level-3
order books. Strategy proxies that exploit the count-weighted reverse favourite–longshot bias
appear highly lucrative under equal-stake assumptions (+25.0% return on fade-favourite and
+20.6% on back-longshot in 2025–2026). However, weighting positions by pre-entry liquidity
causes returns to collapse to −50.7% and −25.5%, respectively.

  Table 4: Holdout performance of order-book strategy families after a 2 % fee and half-spread cost.

       Order-Book Depth       Signal Family             Sample (N )    Net Holdout Return
       25-Level Depth         Thin-Book Favourite                 30                   −50.2%
       25-Level Depth         Order-Book Imbalance               209                   −19.3%
       25-Level Depth         Wide-Spread Reversal               146                   −19.7%
       Full Book              Thin-Book Favourite                 32                   −53.4%
       Full Book              Order-Book Imbalance               203                   −14.6%
       Full Book              Wide-Spread Reversal               140                   −16.1%

    Table 4 reports the out-of-sample performance of microstructure taker signals evaluated on
Telonex order books. After deducting Polymarket’s 2 % fee and half-spread crossing costs, every
strategy family posts severe double-digit negative returns. The thin-book signal, which yielded
+100% in-sample, suffers a −53.4% out-of-sample collapse, illustrating severe data overfitting.
    The only qualified positive result arises in passive market making (Figure 7). Under an
assumed fill model with adverse-selection buffers, a passive liquidity-provision strategy earns
+11.93% net return when capped at $10 per market and +1.27% at $15. However, returns turn
negative at $20 (−4.94%) and plunge to −24.43% at $100. Because queue priority, unexecuted
cancellations, and adverse selection on toxic fills cannot be fully verified, this micro-capacity
edge cannot be interpreted as scalable alpha.




                                                  8

Figure 7: Passive market-maker return on deployed capital across capital caps per market under
conservative fill assumptions (with and without a 25 % rebate overlay).


4     Discussion and Implications
Our results provide empirical support for the Grossman–Stiglitz paradox in modern decentralized
markets (Grossman and Stiglitz, 1980): perfect informational efficiency is impossible because
market participants require compensation for costly information acquisition. In Polymarket,
prices are highly informative and efficient precisely where enough capital is at stake to incentivize
market makers and informed traders. Conversely, statistically significant mispricings persist
in thinly traded contracts because the costs of trading (wide bid–ask spreads, execution risk,
illiquidity, and fees) exceed the expected profit from correcting the price.
     Methodologically, our findings underscore three critical guidelines for prediction-market
econometrics:

    1. Equal vs. Volume Weighting: Equal-count averages weight the vast long tail of $10–$50
       contracts equally with multi-million-dollar markets, creating spurious behavioral anomalies
       that disappear under capital weighting.

    2. Measurement Clocks: Administrative countdowns confound information arrival with
       contract settlement delays. Future studies must employ event-anchored or information-
       driven clocks to evaluate price discovery.

    3. Execution Validation: A statistical departure from calibration must never be equated
       with tradable alpha without verifying order-book depth, fees, and capacity constraints.


5     Conclusion
This paper has evaluated the informational and execution efficiency of Polymarket across 766
million trades and nearly half a million resolved markets from 2022 to 2026. Across a three-tier
testing framework, we find that Polymarket is highly calibrated and predictive in aggregate, and
that external machine-learning models fail to outperform raw market prices. Prominent statistical
regularities—including reverse favourite–longshot bias and near-close learning curves—are shown
to be artifacts of equal weighting, illiquidity, and administrative timing. When subjected to
realistic execution costs and order-book depth constraints, candidate trading strategies fail
to generate scalable alpha. We conclude that modern decentralized prediction markets are


                                                 9

remarkably efficient aggregation engines where liquidity exists, while apparent inefficiencies
represent the unexploitable friction of market thinness.


References
Berg, Joyce, Robert Forsythe, Forrest Nelson, Thomas Rietz. 2008. Results from a dozen years
  of election futures markets research. Handbook of Experimental Economics Results, vol. 1.
  Elsevier, 742–751.

Fama, Eugene F. 1970. Efficient capital markets: A review of theory and empirical work. The
  Journal of Finance 25(2) 383–417.

Grossman, Sanford J., Joseph E. Stiglitz. 1980. On the impossibility of informationally efficient
  markets. The American Economic Review 70(3) 393–408.

Manski, Charles F. 2006. Interpreting the predictions of prediction markets. Economics Letters
 91(3) 425–429.

Murphy, Allan H. 1973. A new vector partition of the probability score. Journal of Applied
 Meteorology 12(4) 595–600.

Wolfers, Justin, Eric Zitzewitz. 2004. Prediction markets. Journal of Economic Perspectives
 18(2) 107–126.




                                               10


