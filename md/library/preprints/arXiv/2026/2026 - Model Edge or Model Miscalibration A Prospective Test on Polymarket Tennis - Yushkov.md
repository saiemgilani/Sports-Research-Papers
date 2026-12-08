<!-- source: library/preprints/arXiv/2026/2026 - Model Edge or Model Miscalibration A Prospective Test on Polymarket Tennis - Yushkov.pdf -->
<!-- item: https://arxiv.org/abs/2612.08019 -->
<!-- authors: Dmitrii Yushkov -->
<!-- machine conversion from the stored PDF via pdftotext, 2026-12-08; equations, tables and figures are NOT preserved - consult the PDF for those -->

# Model Edge or Model Miscalibration? A Prospective Test on Polymarket Tennis

                                                                Model Edge or Model Miscalibration?
                                                                          A prospective test on Polymarket tennis

                                                                                          Dmitrii Yushkov
                                                           New Economic School and HSE University, Moscow · dyushkov@nes.ru


                                                                                               Abstract
                                                Claims that machine-learning models beat betting markets usually rest on the model’s edge, its disagree-
arXiv:2612.08019v1 [econ.GN] 2 Oct 2026




                                                ment with the price, mixing information the price lacks with the model’s own miscalibration. We separate
                                                the two on Polymarket tennis, logging live ensemble forecasts before resolution (April–June 2026; 5,498
                                                resolved observations). The market is calibrated before play; the live ensembles are not. A clean rebuild
                                                restores calibration, locating the defect in the pipeline, yet ranks worse than the market on 486 shared
                                                matches; recalibration fixes scale, not ranking. Controlling for the current price, the models anticipate
                                                the pre-start price a day ahead, mostly on markets whose order book has not formed, and add almost
                                                nothing from six hours out. The negative edge coeﬀicient a naive regression returns is omitted-variable
                                                bias. No taker strategy earns a gross return significantly above zero. An edge against a market price is
                                                not evidence that the price is wrong.

                                          Keywords: prediction markets; probability calibration; forecast evaluation; sport forecasting; market eﬀi-
                                          ciency; machine learning forecasting


                                          Highlights

                                          • Polymarket tennis prices are calibrated before play; live ML ensembles are not
                                          • A clean rebuild is calibrated yet ranks worse; recalibration cannot fix ranking
                                          • The models’ day-ahead edge sits on markets whose order book has not yet formed
                                          • The negative edge coeﬀicient of a naive regression is omitted-variable bias
                                          • No taker strategy earns a gross return significantly above zero


                                          1. Introduction

                                          A large applied literature reports that a machine-learning model can systematically beat a betting market, and
                                          the quantity these claims rest on is almost always the same: the signed disagreement between the model’s
                                          probability and the market’s current price, the model’s edge. Two questions are rarely asked of that quantity.
                                          The first is whether the market already contains whatever the model knows, in which case an edge measured
                                          against the present price carries no information about the future one. The second is whether the disagreement
                                          reflects an error in the price at all. A miscalibrated model disagrees with a correct price mechanically,
                                          in whatever direction its miscalibration points, and separating that from a genuine pricing error requires
                                          conditioning on the current price — which the raw edge does not. Genuine edge and model miscalibration
                                          produce the same observable object. This paper is built to tell them apart.
                                              The test case is tennis on Polymarket. On priors this is the easiest possible target for the genre: a young,
                                          retail-facing venue whose contracts settle on-chain, whose participants arrive through cryptocurrency rather
                                          than through the professional sports-betting industry, and whose matches are covered by a mature public


                                                                                                   1
statistical record that a purpose-built model can exploit. The venue is also structurally unlike the bookmaker
books on which most of the genre’s results were obtained — it is an order-driven central limit order book
carrying a per-trade taker fee rather than a quote-driven book with a spread the operator controls. Section
3.2 sets out the market and fee regime; Section 2 places both features in the literature.
     We ran the test prospectively rather than reconstructing it. Live gradient-boosted ensembles wrote their
probabilities to a shadow log before each match resolved, so the record is immune to look-ahead by construc-
tion rather than by a post-hoc split of a historical file. The result is negative, on both questions the genre leaves
unasked. The market’s own probabilities are calibrated: the ten-bin expected calibration error is 0.0088 over
N = 5,498 resolved observations, and a Spiegelhalter test does not reject calibration (Z = −0.27, p = 0.79).
The live ensembles are not; their calibration error runs several times its own sampling floor, in the specific
form of systematic extremization, where the market sits on that floor. That invites the obvious reply — that
we simply built a bad model — so we answered it with a control rather than an argument. A clean rebuild,
trained offline on causally replayed match state under strictly ordered temporal splits, recovers calibration on
held-out data, and does so through data hygiene rather than through a post-hoc calibrator. This locates the
miscalibration in the pipeline — leakage, dead features, a training regime — rather than in the model class,
since a clean rebuild of the same class calibrates. Recovering the ledger that identifies its matches lets us put
the rebuild beside the market on the 486 held-out matches the two have in common (§4.2), where it discrim-
inates worse than the price it is measured against. What the record does establish is that the live ensembles
lose to the market on the matched sample, and that their deficit, once the calibration scale is corrected, is one
of discrimination — a ranking the market achieves and the model does not, and one a recalibrator provably
cannot supply.
     Two diagnostics separate edge from miscalibration and locate what remains. The first is a horse race that
regresses the pre-start price on the model’s edge while conditioning on the market’s current mid, so that the
model is asked to add information to the price rather than to agree with it. It does, but only far out, briefly,
and mostly where there is not yet a price to add to: the incremental fit is confined to roughly a day before the
match and is under one percent of residual variance by six hours out, on a fixed set of matches observable at
every horizon as well as on the full sample — and the current mid itself carries a slope on its own near future
that is indistinguishable from one, the pre-start price, with unit slope at every horizon. The second diagnostic
is the sign of the coeﬀicient on the edge, and it corrects a trap the genre falls into. Controlling for the current
mid, that coeﬀicient is positive and decays toward the start, as a small genuine edge that the market absorbs
would. Omit the control — as a study regressing an outcome on “the edge” naturally would — and the
same coeﬀicient turns negative and appears to strengthen as the match approaches; but that sign is omitted-
variable bias, not a pricing error, because the edge contains the negative of the price it is regressed against.
Diagnosing it costs a clause: report which specification produced the edge number. Consistent with a small,
absorbed, untradable edge, none of the thirty cells of the horizon-by-edge-tercile grid returns a positive gross
return with a confidence interval clear of zero, before any fee is charged and before the executable spread is
paid; the single place a positive number survives is a maker idealization whose capacity cannot be resolved
without fill data, so we do not claim a tradable edge of any kind.
     We are not the first to report that a market outperforms tennis models — a bookmaker consensus already
beat the statistical and rating-based competitors in Kovalchik (2016), and the ordering is in that sense known.
What has not been shown is that it holds against a purpose-built model on a prediction market, on one matched
sample, under a protocol that cannot be contaminated by hindsight; that the miscalibration is a property of
the pipeline rather than the model class, established by a clean rebuild; and that the negative edge coeﬀicient
such a study would report against a market price is a specification artifact, cheaply diagnosable from the sign.
Section 2 develops this positioning against both literatures.


                                                         2
     Our contributions are the following.
     C1. A prospective shadow protocol. Predictions are written to a live log before the corresponding
match resolves, so look-ahead immunity is a property of the design rather than of a train/test split applied
after the fact. The record comprises live predictions logged for 2,039 (V2) and 2,042 (V3) markets, of which
1,921 and 1,925 match the resolved sample, against a market history of 6,458 markets from 27 April to 13
June 2026 and 5,498 resolved tracked-side observations (Sections 3.3 and 3.5, Table 1).
     C2. Market and model calibration measured on one sample, with a clean-rebuild control. The
comparison is made on matched observations rather than across studies. A rebuild whose only purpose is to
be a control shows that the model’s calibration error is a property of the pipeline and not of the model class,
because a clean rebuild of the same class recovers calibration (Sections 3.4 and 4.2). Recovering the ledger
that identifies its matches lets us take that control further than a control usually goes: on the 486 held-out
matches it shares with our market sample, the rebuilt model is calibrated and still discriminates worse than
the market. What that licenses is narrower than “a well-built model would not win”. V4 is a control, not
a serious attempt at a winning model: its training partition ends two and a half years before the evaluation
window, and asked twice about one match from feature rows assembled by two different feeds it returns
probabilities differing by a median of 0.18 (§6). The claim is that a calibrated model of the same class still
loses on ranking, and that we did not build one that wins — not that none can be built.
     C3. A horse race with a control for the current mid. Conditioning the pre-start price on the present
price turns “does the model have an edge” into the answerable question of whether the model adds anything
the price does not already contain, and yields both a timeline for how long it does and the finding that the
current mid carries unit slope on the pre-start price (Section 4.3).
     C4. The sign of the edge coeﬀicient is a specification artifact. Controlled for the current mid the
coeﬀicient is positive and decaying; uncontrolled it inverts, and the inversion is omitted-variable bias rather
than a pricing error against the model — a testable and cheap check for any study reporting edge against a
market price (Section 4.4).
     The rest of the paper is organized as follows. Section 2 reviews the two literatures this work joins. Section
3 fixes notation and describes the market, the data, the four model generations and the prospective protocol.
Section 4 reports results in the order above, and labels each as confirmatory [C] where it rests on a prospective
record or a temporal holdout fixed by design, exploratory [E] where it comes from secondary regressions
or grids subject to multiple comparisons, and replication [R] where it re-runs an established quantity; the
headline calibration result and the prospective model comparison are confirmatory, while the horse race and
the trading grid are exploratory, which for a negative finding is the conservative direction. Section 5 discusses
what the results imply for the beat-the-market genre and Section 6 states the limitations. The microstructural
mechanism behind the market’s accuracy — who trades, and how fast prices discover — is the subject of a
companion paper (Yushkov, in preparation) and enters here only where Section 4.5 requires it.




2. Related Work

This paper sits at the intersection of two literatures that have rarely been brought into direct contact: the
evaluation of prediction markets as probabilistic forecasters, and the machine-learning literature that seeks
to beat betting markets. Section 2.1 reviews what is known about the calibration and accuracy of prediction
markets, culminating in the recent Polymarket wave; Section 2.2 reviews the “beat-the-bookmaker” genre
and its methodological blind spots. In each case we identify the gap our design is built to close.


                                                        3
2.1 Prediction markets as probabilistic forecasts
A long tradition holds that markets aggregate dispersed information into well-calibrated probabilities
(Wolfers and Zitzewitz, 2004). The Iowa Electronic Markets established the empirical benchmark on
political events (Forsythe et al., 1992), with accuracy that rivals or exceeds polls over long horizons (Berg et
al., 2008). The bridge to sports was drawn by Spann and Skiera (2009), who compared prediction markets,
betting odds, and tipsters and found market-based forecasts competitive with the best alternatives.
     Polymarket has generated a rapid wave of empirical work. Closest to our setting, Reichenbach and
Walther (2025) study accuracy, skill, and bias across a large cross-section of Polymarket contracts and re-
port that prices closely track realized frequencies, exhibit no general longshot bias, and slightly outperform
bookmaker odds. Le (2026) decomposes calibration by domain and shows that forecast quality depends sys-
tematically on what is predicted—political markets exhibit persistent underconfidence, while other domains,
including sports, behave differently. Order-book and on-chain studies characterize Polymarket’s microstruc-
ture (Dubach, 2026; Tsang and Yang, 2026); we draw on these in Section 3.
     This optimistic reading is not unanimous. A skeptical strand argues that Polymarket’s headline accuracy
is overstated: Clinton and Huang (2025) analyze political contracts from the 2024 U.S. election cycle and
report that identical contracts diverge across venues, that daily price changes are weakly or negatively auto-
correlated, and that arbitrage opportunities peak in the final weeks before resolution—patterns they read as
noise trading rather than eﬀicient aggregation. Related work documents wash trading on Polymarket (Sirolly
et al., 2025) and questions the epistemic authority the platform projects (Rohanifar et al., 2026).
     We take this tension seriously rather than dismissing it, because it bears directly on our headline result
that the tennis market is well calibrated. The apparent conflict is largely one of domain and metric. The
skeptical evidence concerns political markets, where partisan cheerleading and event-level noise are most
severe, and it is framed in terms of directional accuracy and cross-venue eﬀiciency rather than calibration
per se—directional accuracy penalizes confident correct forecasts and is not the same object as reliability.
Le’s (2026) domain decomposition and Reichenbach and Walther’s (2025) sports-inclusive results both place
sports as a comparatively well-behaved domain, consistent with what we find for tennis.
     For tennis specifically, the relevant benchmark predates prediction markets. Kovalchik (2016) compares
eleven win-probability models and finds a bookmaker-consensus model outperforming every statistical and
rating-based competitor among them. The ordering “market beats models” is thus already documented for
tennis—on bookmaker prices. Two things are missing. First, this ordering has not been tested against a
purpose-built machine-learning model on a prediction market, on a single matched sample, under a prospec-
tive protocol that logs predictions before outcomes and is therefore immune to look-ahead by construction
(our C1). Second, no study has shown that the gap survives a clean model rebuild—that it reflects the mar-
ket’s advantage rather than a defect of any one model (our C2). Our results chain three links the literature has
kept separate: bookmaker consensus beats tennis models (Kovalchik, 2016), Polymarket beats bookmaker
odds (Reichenbach and Walther, 2025), and—we add—Polymarket beats a live, purpose-built ensemble on a
matched sample; a clean rebuild locates that ensemble’s miscalibration in the pipeline rather than the model
class, while the deficit that survives recalibration is one of discrimination rather than scale.

2.2 Beating the betting market with machine learning
A parallel literature asks whether a model can systematically beat the betting market. Following the model-
ing tradition of Dixon and Coles (1997), Kaunitz et al. (2017) report real-money profits by betting against
outlier bookmakers relative to a consensus closing line—though their strategy is ultimately throttled by ac-
count limits, not by the market correcting. Hubáček et al. (2019) train models with a loss that decorre-


                                                       4
lates predictions from bookmaker odds and report profits on NBA markets; Angelini and De Angelis (2019)
study eﬀiciency across bookmakers and leagues. For tennis, Wilkens (2021) surveys machine-learning ap-
proaches and concludes that accuracy plateaus near 70–75% and the market is not reliably beaten; a recent
graph-neural-network study revives the ineﬀiciency claim, reporting positive returns on high-intransitivity
matchups against Pinnacle Sports (Clegg and Cartlidge, 2025). Their result is carefully validated (walk-
forward, with reported calibration) but rests on realized returns over a selected subset, and our pre-start-price
horse race and specification diagnostic (Sections 4.3–4.4) provide precisely the tradability stress test that such
subset-level edges call for — separating information the market has not yet absorbed from disagreement that
merely reflects the model’s own scale.
     Two methodological blind spots recur across this genre. First, “edge” is measured against the current
mid or the closing line without controlling for whether the market already contains the same information—
there is no horse race pitting the model against the future price while conditioning on the present price.
Second, model miscalibration is rarely tested as an alternative explanation for apparent edge. Walsh and
Joshi (2024) come closest to our concern, arguing that model selection for betting should prioritize calibration
over accuracy; we extend this by showing directly where the necessary condition binds: recalibrating the live
ensembles corrects their scale but not their ranking — a Platt scaling leaves the AUC unchanged and the
models discriminate worse than even their own clean rating input — so on this market the missing ingredient
is discrimination, not calibration. Calibration is necessary but not suﬀicient, and the binding deficit is visible
without a repaired-model-versus-market comparison we cannot run.
     The sharpest theoretical counterpoint is Hubáček and Šír (2023), who prove that systematic profits are
attainable with a strictly inferior model by decorrelating its training objective from the market, exploiting
biases in the market maker’s pricing and the structural advantage of the taker. The result is correct on its
premises—but its premises are precisely what our setting removes. Polymarket is an order-driven CLOB
with a taker fee, not a quote-driven book with an exploitable maker: the taker advantage becomes a taker
cost, and the maker biases the strategy feeds on are absent once the market is calibrated. On such a market the
decorrelation signal the strategy feeds on, when it originates in the model’s own miscalibration rather than a
genuine pricing bias, does not survive the accounting: no cell of our trading grid clears zero on gross returns,
before the taker cost even applies. And the coeﬀicient a naive test would read as the signal — a negative ‘edge
versus mid’ that appears to strengthen toward the start — is a specification artifact (our C4): controlling for
the current price the coeﬀicient is positive and decays, and the negative sign is omitted-variable bias from
regressing an outcome on a quantity that contains the negative of the price itself. Complementing this, our
pre-start-price horse race (our C3) shows that whatever the model appears to add a day before the match
is concentrated on markets whose order book has not yet formed, and that once a book exists the current
mid transfers to the pre-start price nearly one for one. Together these results explain why profits reported
elsewhere in this genre need not survive on a calibrated, fee-bearing market, and they supply two cheap
diagnostics — the pre-start horse race and the specification of the edge regression — for separating genuine
edge from miscalibration.

3. Setting, Data, Model, and Protocol

3.1 Notation, specifications, and horizons
We index matches by i. Each match has a binary outcome yi ∈ {0, 1} (the tracked player wins), a model
probability p̂i , and market-implied probabilities read from the Polymarket order book as the mid of the tracked
side. The tracked side is the outcome token the collector subscribed to for that market, fixed at deployment
and independent of price or of any model quantity; the complementary side is its arithmetic complement.

                                                        5
     The model probability is a single value, not a series. p̂i is the ensemble probability from the live
scanner’s first logged pass over market i, written at a median of 20.2 hours before scheduled start (interquartile
range 15.6–34.6 hours). It is not re-estimated as the match approaches, and every quantity below compares a
forecast fixed once, well in advance, against a price that continues to move. Where a horizon is more distant
than the moment the forecast was written the comparison is not symmetric in time, and we condition on that
explicitly rather than assume it away (§4.4).
     Prices. We read the mid at pre-match horizons h ∈ H = {T-24h, T-12h, T-6h, T-2h, T-30m}, written
  (h)                                                                              pre
pi . The dependent variable in §4.3–§4.4 is the pre-start reference price pi : the last mid observed no
later than fifteen minutes before scheduled start (hours-to-start ≥ 0.25). We anchor short of the start rather
than at the last quote before in-play because scheduled start times in tennis are nominal — a match on an
outside court begins when the one before it ends — so the final minutes mix pre-match quotes with quotes
that already reflect a match in progress. Market calibration is insensitive to the choice over anchors of 0, 0.25
                         pre
and 0.5 hours (§4.1). pi is not a closing line in the betting-market sense and we do not use that term for it.
We call a two-sided quote a wrapper when it is so wide that the mid it implies carries no information about
the outcome — in practice a quote spanning most of the scale, posted before trading in a market has begun;
§4.2 measures the median such spread at 0.55 and the resulting AUC at 0.506. Separately we write T0 for
the pre-resolution anchor of the calibration sections — the last mid observed at hours-to-start ≥ 0, a quarter
of an hour later than ppre — which is the reading labelled T0 in §4.1, §4.2 and Tables 3 and 5.
     The model’s edge at horizon h is the signed disagreement with the market mid,
                                                 (h)            (h)
                                               ei      = p̂i − pi ,

the object the “beat-the-market” genre implicitly bets on.
    Four specifications. Per horizon we estimate

                (A) ppre = α + βmkt p(h) + ε,           (B) ppre = α + βmkt p(h) + βmodel p̂ + ε,

               (C) ppre = α + βedge e(h) + ε,          (D) ppre = α + βmid p(h) + βedge e(h) + ε.
A is the market-only baseline. B is the horse race. D is the specification a reader of this literature expects —
“edge, controlling for the current price” — and D is B: since e = p̂ − p(h) , the two regressor pairs span the
same plane, so the fits, the residuals and R2 coincide exactly, and the coeﬀicients map as
                                   D       B               D      B      B
                                  βedge = βmodel ,        βmid = βmkt + βmodel .

This is an algebraic identity, not an empirical result; we confirmed it numerically across all ten (version
× horizon) fits, where the two R2 agree bit for bit. The operative consequence is that the mid-controlled
                        B
coeﬀicient on edge is βmodel , and this is the quantity §4.4 reports.
   C is the same question asked without the control, and it is the specification that arises naturally when
one regresses an outcome on “the edge”. It is not a weaker version of D but a different estimand. Because e
contains −p(h) , omitted-variable algebra gives

                                                       Cov(p(h) , e)   Cov(p(h) , p̂) − Var(p(h) )
                C
               βedge    B
                     = βmodel    D
                              + βmid · δ,       δ=                   =                             .
                                                         Var(e)                 Var(e)

The identity holds always; the sign of δ does not. It is negative exactly when Cov(p(h) , p̂) < Var(p(h) ) —
that is, when the model’s covariance with the price falls short of the price’s own variance — a condition that


                                                          6
holds at every horizon on our data and that any study applying this check should verify rather than assume.
Where it holds, C carries a term that has nothing to do with the model. §4.4 reports both and quantifies the
second term.
     Fit measures. ∆R2 = RB   2 − R2 is the incremental fit of the model over the market alone. Because R2
                                     A                                                                     A
itself rises from roughly 0.77 at T-24h to 0.99 at T-30m as the price converges on its own near-future value,
∆R2 is mechanically compressed at short horizons and is not comparable across H. We therefore report the
partial r2 ,
                                               2          ∆R2
                                              rpartial =      2 ,
                                                         1 − RA
the share of the variance still available to explain that the model accounts for. Regressions are OLS, un-
weighted. Matches share players and tournaments, so the independence a homoskedastic interval assumes is
imperfect, and rather than flag that we measure it. Every positive coeﬀicient in §4.3–§4.4 is refit with three
further variance estimators: clustered on tournament, clustered on player — a match is dyadic, so by the two-
way form of Cameron, Gelbach and Miller (2011), V (A) + V (B) − V (pair) — and two-way on tournament
and player together. All four converge in all sixteen cells we report. Clustering on tournament inflates the
standard error by factors of 1.1 to 2.8, and of the fourteen coeﬀicients significant under the homoskedastic
estimator, thirteen remain significant under all three cluster forms; the exception is named where it arises
(§4.3). Tournament clusters are the binding dimension throughout — there are 15 to 55 of them against 76 to
728 players — and we quote the tournament-clustered figure wherever a coeﬀicient carries weight. For the
negative results the homoskedastic assumption was already conservative, since clustering widens intervals
that contain zero.
    Two horizon grids, deliberately different. H above governs the regressions. The tradability grid of
§4.5 is run on G = {T-30h, T-24h, T-12h, T-6h, T-2h}, the horizon set of the execution study it reruns. The
two sets overlap but are not the same, and we name the grid whenever a number from one is set beside a
number from the other.
    Calibration metrics. ECE10 partitions [0, 1] into ten equal-width bins and averages |pb − y b | weighted
by bin count. ECE is biased upward, and the bias grows as n falls, so an ECE is not interpretable on its own
and is never compared across samples of different size here; §4.1 reports each value against a parametric null
floor simulated at that sample’s own n. The Spiegelhalter (1986) Z standardizes the Brier score under the
null that a set of forecasts is calibrated,
                                         ∑
                                             (yi − pi )(1 − 2pi )       H0
                                 Z = √∑ i                              −−→ N (0, 1),
                                            i pi (1 − pi )(1 − 2pi )
                                                                     2


with Z > 0 indicating overconfidence. Both are applied in §4.1 and §4.2, to the market and to every model
curve alike.
    Accounting. Terminal throughout: a position is entered once and held to resolution, with no early exit,
hedge or sizing rule. Returns are reported gross as the primary quantity; the fee schedule of §3.2 enters as
an illustration, for reasons given there.




3.2 Market and fee regime
Polymarket is an order-driven central limit order book settled on-chain, not a quote-driven bookmaker’s
book (Dubach, 2026; Tsang and Yang, 2026). The distinction is not cosmetic: it removes the structural taker


                                                      7
advantage that “bad-model” profit arguments rely on (Hubáček and Šír, 2023). On a bookmaker’s book the
operator sets a spread and the informed taker is the beneficiary of a stale line; on a CLOB with a taker fee
the same trade pays for the privilege.
    The venue charges a sports taker fee proportional to p(1 − p) on the notional — largest near even money,
vanishing at the extremes — paid by the taker only, with makers charged nothing and rebated.1 The schedule
launched at a rate of 0.03 in March 2026 and was raised to 0.05 in July 2026. Our sample runs 27 April
to 13 June 2026 and lies entirely inside the 0.03 regime. The tradability grid was first computed at 0.05,
the rate current when the code was run, and we have since rerun it at the rate our sample actually bore. The
two are reported side by side in §4.5. Gross returns remain the primary quantity — what does not pay before
costs does not pay after them — but the reader no longer has to divide a fee-net figure by 1.67 in their head.
    We cannot construct a fee-free control. The schedule binds by deployment date rather than by trade date
— the new sports parameters were announced as applying only to markets debuting from the activation date2
— and tennis markets are deployed with the published draw, one to three days before play, so every match
in our sample was listed roughly four weeks after activation. We therefore treat all sample markets as fee-
bearing. The rule is documented; its application to our particular markets is an argument from deployment
cadence rather than a census, because the catalog we collect carries no fee field of any kind, so a market
grandfathered under an earlier rule would be invisible to us. The absence of a fee-free arm is a limitation,
recorded as such in §6.
    One convention needs stating because the two objects are easy to conflate. The mid is the object of
measurement everywhere the paper asks what the market believes — §3.1, §4.1, §4.3 and §4.4 — because
a calibration or forecast-quality claim is a claim about a probability statement, and the mid is the market’s.
Executable quotes — the ask on entry, the bid on exit — enter only in §4.5, where the question changes
from what the market believes to whether disagreeing with it can be turned into money. Results in the first
mode are not net of the spread and are not meant to be.




3.3 Data
The record combines four sources, and because three of them count “markets” under different membership
rules we name each population separately rather than quoting one number for all (Table 1).
    Order-book history. A pivoted book snapshot of 1.7M rows covering 6,458 markets observed by our
collector between 27 April and 13 June 2026. This is the population from which every price in the paper is
                            (h)                               pre
read — the horizon mids pi and the pre-start reference pi .
    Resolved catalog. 5,874 catalog records, one row per market, supplying outcomes yi . The catalog is a
current-state table maintained by the collector, not an append-only log; §3.5 explains why that distinction
matters and what it cost us. Its tour field is empty for 3,827 of the 5,874 records, which is why no ATP/WTA
split is reported anywhere in §4.
    Calibration sample. N = 5,498 resolved tracked-side observations with a valid mid, the population of
§4.1; N = 5,485 after removing walkovers and retirements.
    1
       Fee parameters, the taker-only incidence and the maker rebate are as published by the venue (Polymarket Help Center, “Trading
Fees” and “Maker Rebates Program”, help.polymarket.com, accessed July 2026). Rates are quoted per category and have been
revised during 2026; the values above are those in force for sports over our window and at the time the tradability grid was computed.
The venue’s separate US exchange operates a different, uniform schedule and is not the venue studied here.
     2
       The deployment-date rule was reported when the change was announced (M. Rybaltowski, iGaming Business, 27 March 2026:
the revised sports parameters would apply only to markets debuting from 30 March 2026). We rely on the rule itself, not on any
per-market fee field, which the public catalog does not expose.


                                                                  8
Table 1. Populations used in the paper. The three market-side counts follow different membership rules and are not
nested.

                           Population                           n   Note
                           order-book history              6,458    market-side (NOT nested)
                           resolved catalog                5,874    market-side (NOT nested)
                           calibration sample              5,498    market-side (NOT nested)
                           calibration (no W/O+RET)        5,485    subset of calibration
                           shadow log V1                   3,231    model-side
                           shadow log V2                   2,756    model-side
                           shadow log V3                   2,059    model-side
                           matched V2                      1,921    V2 shadow ∩ T0
                           matched V3                      1,925    V3 shadow ∩ T0
Matched rows are shadow_history ∩ resolved-at-T0, which is the base of the funnel of §3.3. The shadow-log counts above them
                               follow a different membership rule and are not that base.


    Shadow prediction logs. Probabilities written to a live log before each match resolved. signals_log
covers 3,231 markets for V1, one row per market. The V2 and V3 shadow_log files hold 2,756 and 2,059
entries over 2,749 and 2,054 distinct markets. The per-scan shadow_history is a separate population under
a different membership rule — 2,039 (V2) and 2,042 (V3) markets carry a logged prediction there — and it
is shadow_history, not the entry logs, that is the base of the matching funnel below. V1 enters the census
only.
    The two versions lose very different shares between the two logs, and the reason is a switch date rather
than a rule of selection. 710 of V2’s 2,749 markets never reach shadow_history, against 12 of V3’s 2,054.
V2 began writing to shadow_log on 16 April, seventeen days before the per-scan logger was turned on; that
logger’s first record carries the same timestamp for both versions to the microsecond, because it is the same
scan. All 710 markets present only in shadow_log have their first entry before the switch and none after it,
and shadow_history is a strict subset of shadow_log throughout. The matched samples the two versions
produce overlap on 1,918 of 1,921 and 1,925 markets, and their T-24h regression populations on 1,043 of
1,047 and 1,045, so the asymmetry is in the denominator and the versions are compared on very nearly the
same set of matches.
    The three market-side counts are not nested and we do not reconcile them to a common key; each analysis
states which population it runs on.
    The matched sample was reconstructed. Our earlier canonical figures, n = 1,631 (V2) and n = 1,643
(V3), came from an internal calibration path whose modules are no longer present in the tree, so they cannot
be recomputed from the archive. We therefore rebuilt the matched set from files alone: markets carrying a
shadow prediction, intersected with markets carrying a resolved tracked-side observation, giving n = 1,921
(V2) and n = 1,925 (V3). The funnel is short enough to state in full: of the 2,039 (V2) and 2,042 (V3)
markets with a logged prediction, 76 and 75 are unresolved, leaving 1,963 and 1,967; of those, forty-two in
each case carry no pre-start observation, leaving the matched 1,921 and 1,925. Membership does not depend
on which scan defines it: keying the base on the first logged scan rather than the last returns the identical
set at every step of that funnel. The reconstruction moves the model’s calibration error from the deprecated
0.144 (V2) and 0.126 (V3) to the first-scan values reported in §4.2, 0.1315 and 0.1219 — a shift of a little
over a point for V2 and under half a point for V3 — and changes no qualitative statement there; we carry the
reproducible path throughout and flag the discontinuity here rather than quietly retaining the older number.
    Two facts about the intersection deserve stating. Forty-two logged markets resolve but carry no pre-


                                                            9
start price observation to match (thirty-nine carry no order book in the pivot at all, three only post-start
ticks). In the other direction the shortfall is large: 3,577 resolved markets carry no model prediction, so
the model priced roughly a third of the resolved population, selected by its own criteria of modelability.
Every model-side result in §4.2–§4.5 is therefore conditional on a self-selected subset, while the market-side
result of §4.1 is not; §4.2 compares the two on the matched subset precisely so that the comparison is not
contaminated by this difference.
     Coverage gaps. The order-book history begins on 27 April, so 2–27 April is uncovered, and there is an
outage of roughly 29 hours on 13–14 May. Neither window enters the horizon analysis, and the calibration
sample is defined on resolved snapshots outside the outage.
     Sample sizes differ by design. Market calibration (§4.1) uses all 5,498 resolved observations. Model
calibration (§4.2) uses the matched 1,921 / 1,925. The horizon regressions (§4.3–§4.4) are fit per horizon
on 1,045–1,994 observations: they require a mid at the horizon and a model probability but not a resolved
outcome — the dependent variable is a price — which is why they run on more markets than the calibration
comparison. T-24h is the sparsest horizon and is also where the sample is least symmetric in time, treated
directly in §4.4. Following the source scripts, these regressions apply no walkover/retirement filter and no
liquidity threshold; where such filters matter we say so.
     Two further conventions. The model probability is the first non-missing logged scan (§3.1); for V3 this
is also the only pass free of out-of-range values, a live-pipeline defect documented in §6. And a word on the
bookmaker reference, because an earlier draft claimed one we do not have. Pinnacle closing odds are held
for the 2026 season, but the field that carries them stops being populated on 13–14 January, three months
before our window opens: the intersection with our sample is empty, and no other Pinnacle source survives
in our archive. What does exist in the window are the Bet365, market-best, cross-book average and Betfair
Exchange closing lines, on a small and structurally selected slice of our markets. §4.6 reports what they show
and bounds it.
     Analysis tooling. All analysis code, including the scripts that produced the figures and tables reported
here, was written with Claude (Anthropic; Claude Opus 4.6, 4.7 and 4.8, Claude Fable 5 and Claude Opus 5)
between April and September 2026, partly in chat sessions with code execution and partly through Claude
Code, which ran the batch computations on the author’s machine. The author specified the estimands, the
regression specifications, the samples and the tests, decided which results to retain or withdraw, and veri-
fied every number reported here against the artefacts recorded in the provenance record. The design of the
data collection and of the prospective shadow-logging protocol, and the interpretation of the results, are the
author’s own.




3.4 Models
V1–V3 are gradient-boosted (XGBoost) ensembles that ran live and wrote their probabilities to the shadow
log; they are the objects of the prospective protocol and inherit its look-ahead immunity by construction
(C1). V2 and V3 differ from V1 by feature and ensembling refinements; the calibration and horizon results
are reported for V2 and V3.
    V4 is a clean rebuild built as a control, not a live trader. It replaces the live pipeline with a causal
replay of match state, strict temporal splits and a CatBoost learner, trained on an independently assembled
match ledger rather than on the collector’s tables. Its purpose is narrow and we state the boundary of that
purpose here, because the boundary is a property of the data and not a hedge. V4 answers one objection:
that the calibration gap of §4.2 is an artifact of one badly built pipeline. Its prediction records identify a


                                                     10
match only by a row pointer into the training ledger, which is why an earlier version of this paper reported
no model-versus-market comparison for it. Recovering that ledger resolves the pointer for all 979 held-out
predictions and supplies player names and dates, which we match to Polymarket markets on player pair and
date; the procedure, its funnel and its audit are set out in §4.2, and the resulting sample is 486 matches, 345
of them under an exact-date, full-name rule. We evaluate two configurations, catboost_wide and a leaner
structural variant, on held-out eras; the market comparison of §4.2 uses catboost_wide, which is also
the configuration behind the calibration figure quoted above.
    The rebuild draws on the established families of tennis win-probability models, hierarchical point models
and Elo variants, compared in Kovalchik (2016); its contribution is not a new estimator but a clean-data
counterfactual for the calibration gap.




3.5 Prospective protocol and leakage control
The design principle is that predictions are recorded before outcomes are known, so the live results are
immune to look-ahead by construction rather than by a post-hoc split of a historical file (C1). For V1–V3
immunity is temporal: the shadow log timestamps each probability before the corresponding match resolves.
For V4, which is trained offline, immunity is enforced by non-overlapping temporal splits — train (≤ 2023-
12), validation (2024), lockbox-A (≤ 2026-04-22, the realized maximum match date in that partition; the
split policy’s design cutoff is 2026-04-26 and no match falls in the gap), and a PM-era lockbox-B (≥ 2026-
04-27) — with any probability calibrator fit only on the validation partition. We verify disjointness rather
than assume it: all six pairwise intersections are empty under a match-identity proxy and the date ranges are
strictly ordered.
     The value of that design became concrete when we found leakage in our own data. The collector’s
market_catalog stores one row per market and rewrites it on every scan, so a rating column read from
the catalog after a match has been overwritten with the post-match rating: the catalog value equals the final
scan in 94.9% of markets, and a market carries a median of six distinct rating values over its life. An as-of
audit confirms the contamination directly — the catalog column’s change between a player’s consecutive
appearances loads on the later match at roughly +25 rating points (p < 10−16 ) and not at all on the earlier
one, whereas the same column read at the first scan shows the causal pattern with the loadings exchanged.
     The structural point is that this leakage could not reach the prospective record. A retrospective table can
be overwritten; a timestamped log cannot. The live models read the feature at the moment they predicted
— a median of twenty hours before start — where its value was pre-match, and the log preserves what they
read. The lag inside that act is small and we measure it rather than assume it: re-reading the book as of each
market’s own first-scan timestamp puts the median gap between the quote a model saw and the probability it
wrote at 68 seconds (§4.2). We make no claim about timing below that resolution. The contamination was
confined to a table we consulted afterwards, for analysis, and none of the four scripts producing this paper’s
headline numbers loads it. What the episode cost us instead was an analysis-side false finding, reported in
§5.2 because it is more instructive than the leak itself.
     The chief remaining threats are therefore not leakage but the single-sport, single-season, single-venue
scope, the self-selected model coverage noted in §3.3, and the paper-trading nature of the tradability results,
all of which we return to in §6.




                                                      11
4. Results

4.1 The market is calibrated [C]
On resolved markets the tracked-side price is well calibrated. Reading the mid at resolution (hours-to-start
≥ 0), the ten-bin expected calibration error is 0.0088 over N = 5,498 observations, and the Spiegelhalter
test does not reject calibration, Z = −0.27 (p = 0.79). Figure 1 shows the reliability curve on the diagonal;
Table 2 gives the bin-level fit. The sign of Z is faintly negative — a trace of underconfidence if anything —
but statistically indistinguishable from perfect calibration.
     At earlier horizons the aggregate does not hold up, and we report the diagnostic rather than the
headline [E]. The anchor above is the last quote before play. Reading the same test a day out returns Z =
+3.00 on 1,611 markets (p = 0.0027) and thirty hours out Z = +2.41; by twelve hours the deviation is no
longer significant, and from six hours to the anchor it sits between +0.17 and −0.27 (Table 3). A positive
Z weights errors by 1 − 2p, so the sign would say early prices are too spread — favourites quoted too high,
long shots too low. That day-out statistic rests on one price bin. The 66 markets quoted between 0.10 and
0.20 at T-24h are 4.1% of the sample and supply 38.3% of the Spiegelhalter numerator, and the whole of
that contribution comes from the 32 of them falling in the second half of our window, since the 34 in the
first half contribute −0.33. Removing the bin leaves Z = +1.98 (p = 0.047); removing only its second-half
part leaves Z = +1.85 (p = 0.064). We therefore do not report a day-out deviation of the market as a
whole. Nor can we check those matches against an independent record: the outcome feed available to us has
a thirteen-day gap covering 37 of the 66, and the rule that selects the bin applies no walkover or retirement
filter, so we cannot exclude that some of the long-shot wins it counts were decided by withdrawal rather than
by play. Two further reasons not to lean on the aggregate. At T-24h the calibration error is 1.13 times its own
sampling floor — detectable rather than large. And the floor ratio and the Spiegelhalter statistic do not order
the horizons the same way: T-12h carries the highest ratio in Table 3 (1.33) on a statistic that does not reject
(p = 0.24). The two measure different things, an unsigned bin-level average against a signed weighted test,
and where they disagree we follow the test.
     What survives the diagnostic is narrower, and it is the only day-out claim we make [E]. Cutting T-24h
by tier, tour and surface gives sixteen groups, of which three deviate at the five per cent level: Challenger
(Z = +2.97, p = 0.0030, n = 444), ATP (+2.24, p = 0.025, n = 727) and hard courts (+2.23, p =
0.026, n = 101). The sixteen are three overlapping partitions of the same 1,611 markets rather than sixteen
independent tests, so a binomial count of expected false positives overstates the multiplicity here; but under
a Bonferroni correction at that count only Challenger survives, and only just — 0.0030 against a threshold
of 0.003125. The surface labels would not carry the weight in any case. The catalog’s tour, level and surface
fields are written by a single pipeline step that exits early on ITF, doubles and junior events, so all three are
empty for the same 65.2% of records; within the T-24h cut the surface is unknown for 47.4% of markets, and
the hard-court group rests on a field observed for half the sample. We name all three groups and carry one.
     The Challenger deviation is not book quality under another name, and that is the reason we report it.
Across the sixteen groups the correlation between the share of markets quoted inside a spread of 0.05 and
Z is −0.48: tier and book formation are confounded when the groups are compared with one another, and
no group with a nearly complete book deviates. Within Challenger the ordering runs the other way. The
deviation lives where the book is real — Z = +2.695 (p = 0.0070) on the 102 markets quoted inside 0.05,
against +1.649 (p = 0.099) on the 342 wider ones — which is the reverse of what a relabelled wrapper effect
would produce, and it survives removal of the 10–20% bin (Z = +2.48, p = 0.013), which the aggregate
does not. On the remaining 1,167 non-Challenger markets the statistic is +1.82 (p = 0.068), pointing the
same way without reaching significance, so the deviation is strongest on the lower tier rather than confined to


                                                       12
                                              1.0
                                                       ECE10 = 0.0088
                                                       N = 5,498
                                                       Spiegelhalter Z = −0.27 (p = 0.79)

                                              0.8
                         Observed frequency


                                              0.6



                                              0.4



                                              0.2



                                              0.0
                                                 0.0             0.2            0.4           0.6        0.8        1.0
                                                                             Market price at T0 (mid)

       Figure 1. Market calibration at the anchor, ten equal-width bins, N = 5,498; bin counts are in Table 2.




Table 2. Bin-level calibration of the tracked-side mid at the pre-resolution anchor (hours-to-start ≥ 0), ten equal-width
bins, N = 5,498.

                   Bin                                   n     Mean p        Observed       Obs.−pred.   95% CI on observed
                   0-10%                              213       0.0647          0.0610        -0.0037      [0.036, 0.102]
                   10-20%                             370       0.1521          0.1514        -0.0008      [0.118, 0.191]
                   20-30%                             515       0.2494          0.2524        +0.0030      [0.217, 0.292]
                   30-40%                             668       0.3537          0.3653        +0.0116      [0.330, 0.403]
                   40-50%                             782       0.4549          0.4693        +0.0144      [0.435, 0.504]
                   50-60%                           1,025       0.5389          0.5249        -0.0140      [0.494, 0.555]
                   60-70%                             698       0.6519          0.6547        +0.0029      [0.619, 0.689]
                   70-80%                             548       0.7488          0.7536        +0.0048      [0.716, 0.788]
                   80-90%                             420       0.8473          0.8500        +0.0027      [0.813, 0.881]
                   90-100%                            259       0.9330          0.9575        +0.0245      [0.926, 0.976]
                Weighted ECE10 = 0.0088. Wilson intervals on the observed frequency, not on the difference.




                                                                                      13
Table 3. Market calibration by horizon. The floor is the calibration error a perfectly calibrated forecaster incurs at that
sample size; the ratio is ECE10 divided by it. Z is the Spiegelhalter statistic, positive for prices that are too spread.

                             Horizon          n    ECE10        Floor    Ratio         Z           p
                             T-30h       1,425     0.0231     0.0265      0.87    +2.41       0.016
                             T-24h       1,611     0.0285     0.0253      1.13    +3.00      0.0027
                             T-12h       3,562     0.0229     0.0172      1.33    +1.17       0.243
                             T-6h        4,942     0.0106     0.0148      0.71    +0.17       0.864
                             T-2h        5,344     0.0060     0.0142      0.42    −0.10       0.919
                             T-30m       5,442     0.0090     0.0142      0.63    −0.02       0.987
                             T0          5,498     0.0088     0.0139      0.63    −0.27       0.791
 At T-24h the statistic is carried by one price bin: the 66 markets quoted between 0.10 and 0.20 supply 38.3% of its numerator on
            4.1% of the sample, and removing them leaves Z = +1.98 (p = 0.047). §4.1 reads the row accordingly.



it. The same cuts at the anchor produce no significant group at all — zero of sixteen against three at T-24h —
so the partition is not manufacturing significance. Time and tier are partly confounded, since the later half
of our window loses its Masters and WTA-1000 events; within Challenger the statistic is +1.92 and +2.43
in the two halves, the same direction in each without reaching significance in the first.
     One contrast an earlier draft drew is withdrawn. Roland Garros read as already calibrated a day out
(Z = +0.38 on 445 markets) while the tournaments running alongside it in the same fortnight did not
(+2.88 on 390), which we had presented as majors against the rest. The two groups differ simultaneously
in tier, in book quality — 69% quoted inside 0.05 against 28.5% — and in composition, and 107 of the 445
Roland Garros markets are doubles rather than singles. The contrast identifies nothing the tier and book cuts
above do not already carry, so we drop it. Whether any of this is collectable is taken up in §4.5, where the
answer turns on the same 66 markets.
     The anchor result survives the perturbations a calibration claim invites [E]. Refining the histogram from
ten to twenty equal-width bins moves ECE over 0.0095–0.0188 (0.0099–0.0183 under quantile binning); we
report the range because ECE is binning-sensitive and biased upward at fixed n. Varying the pre-resolution
anchor over hours-to-start of 0, 0.25 and 0.5 leaves ECE at 0.0088 / 0.0097 / 0.0090, which is also why §3.1
anchors the regressions short of the nominal start rather than at it. Removing walkovers and retirements —
matches whose outcome is decided by withdrawal or injury rather than by play, and which a scoring test
should arguably exclude — leaves N = 5,485 with ECE 0.0095 and Z = −0.42 (p = 0.67); neither metric
rejects on either sample.
     Because ECE is not interpretable on its own, we anchor it to a parametric null (§3.1): drawing outcomes
from the market’s own stated probabilities and recomputing ECE10 a thousand times gives the calibration
error a perfectly-calibrated forecaster would incur at this sample size. The market lands at 0.63 of that floor
— below its own null expectation, at the 6.8th percentile — so the observed error is if anything smaller than
sampling noise alone would produce. A perfectly calibrated forecaster lands on that floor on average rather
than in the bottom tenth of its distribution, so this is either luck — a one-in-fifteen draw is unremarkable in a
single realization — or a sign that the null is misspecified, since it draws outcomes independently while our
matches share players and tournaments. We report the ratio rather than lean on it. This ratio, not a raw ECE,
is the quantity we compare against the model in §4.2, since the raw error is inflated by n and the models are
measured on a smaller sample.
     The market also beats the naive baselines a forecaster is held to. A constant 0.5 forecast has log-loss 0.693
against the market’s 0.574. The rating-only baseline is more interesting and we treat it carefully, because our
first attempt at it produced a false result. A logistic model on the tournament Elo rating, read as the live system


                                                               14
read it — at the first scan, before the match — reaches AUC 0.675 on a common set of 1,540 matches, against
the market’s 0.734 on the same set. That set is smaller than the matched sample for a reason worth stating:
the rating columns are absent from the collector’s earlier tape schema, so the comparison silently drops the
first six days of the window. The market figure here is read at T0, and the paired difference is +0.059 (95%
CI [+0.040, +0.078], zero excluded), so the market out-discriminates the honest rating baseline significantly.
Had we instead read the rating from the resolved catalog, as a naive replay would, the same baseline reaches
AUC 0.784 and appears to beat the market — an artifact of the catalog overwriting the rating with its post-
match value (§3.5), which inflates the rating’s AUC by 0.11. The honest baseline sits where it should: below
the price. §5.2 develops this near-miss as a cheap check other studies can run.

4.2 Model calibration: the gap is a discrimination gap, not a bad model [C]/[E]
The model probability throughout is the first-scan ensemble value of §3.1, the same object read by the horse
race and the trading grid. It is measured on the reconstructed matched sample of §3.3, n = 1,921 (V2) and
n = 1,925 (V3).
     The live ensembles are miscalibrated, and the market on the same markets is not. First-scan ECE10
is 0.1315 (V2) and 0.1219 (V3), against the market’s 0.0230 and 0.0227 on each model’s matched set. Against
the parametric null of §4.1 the separation is unambiguous: each model sits at 5.1–5.6× its own noise floor
(percentile 100 in both cases), while the market sits on its floor (ratio 0.78). We give the ratio rather than
the earlier “an order of magnitude” because the raw ECEs are measured on different sample sizes and are
not directly comparable; the ratio to each curve’s own null is. The Spiegelhalter test, which did not reject
the market (Z = −0.27), rejects both models decisively — Z = 16.7 (V2) and Z = 15.2 (V3) — so the
formal test now runs on every curve, not only where the null holds. The rise in the market’s own matched
ECE, from 0.0088 on the full sample to 0.023 here, is a resolution-of-sample-size effect, not degradation:
the market is on its floor at both sizes.
     The error is a systematic extremization — favorites pushed up, under-dogs pushed down — but it is
concentrated in the tails rather than global. The largest bin deviations are +0.198 in the lowest decile (n = 89)
and −0.203 in the 70–80% bin (n = 245) for V2, with V3 similar (+0.191, n = 49; −0.194, n = 256); Figure
2 overlays the reliability curves. We do not describe the distortion as global, and we attach the bin counts,
because the effect lives where the model is most confident, not uniformly across the range.
     The miscalibration is a distortion of scale, not of order; the gap that survives recalibration is dis-
crimination. Fitting an in-sample Platt (1999) scaling to the first-scan probabilities — an oracle, since it is
fit on the same data, and so an upper bound on what a Platt scaling could achieve out of sample — collapses
the calibration error to market scale for both versions: slope 0.393 with ECE 0.0258 (V2) and slope 0.391
with ECE 0.0182 (V3), against a market matched ECE of 0.023. The slope well below one is the signature of
a systematically overconfident forecast, consistent with training on contaminated data. But the scaling does
not touch the ranking: AUC is unchanged to three decimals under Platt (a control the fit is required to pass),
because a monotone rescaling cannot reorder the forecasts. What remains after the scale is corrected is a
discrimination deficit, and it is large: the models’ first-scan AUC is 0.638 (V2) and 0.627 (V3) against the
market’s 0.738 / 0.739 on those same matched samples. Three market AUCs appear in this paper and none is
comparable to another: 0.734 on the 1,540 matches shared with the rating baseline (§4.1), 0.738/0.739 here
on 1,921/1,925, and 0.735 on the 486 of §4.2. Each is stated with its sample wherever it is used. The model
even ranks worse than its own clean rating input — the honest Elo baseline of §4.1 reaches AUC 0.675, and
on the 1,540 matches it shares with V3 the paired gap elo-minus-model is +0.048 (95% CI [+0.023, +0.073],
zero excluded). A calibrator restores the model’s scale; it cannot supply the ordering the model lacks, and
the market’s advantage is in the ordering.

                                                       15
                                                Matched-sample reliability: models vs market (first scan, n = 1,921 / 1,925)
                                              1.0      perfect calibration
                                                         Market @T0 (n=1,921/1,925, ECE 0.0230/0.0227)
                                                         V2 model (n=1,921, ECE 0.1315)
                                                         V3 model (n=1,925, ECE 0.1219)

                                              0.8                                                                        93    53

                                                                                                                         227
                     Observed win frequency                                                                        221
                                              0.6                                                    217
                                                                                                             245   256
                                                                          202     235         210   230    244
                                                                                   215
                                                                                          223
                                              0.4                 182
                                                                         230
                                                                 178
                                                          247
                                                    89     49

                                              0.2



                                              0.0
                                                 0.0          0.2          0.4            0.6        0.8          1.0
                                                   Predicted probability (model: first-scan E_mean; market: T0 mid)

           Figure 2. Live ensembles against the market on the matched samples, first-scan probabilities.


    The gap is not an artifact of when each quantity is read [E]. The model writes its probability a median
of twenty hours before start; the market’s T0 price is read minutes before it. A gap measured that way could
be a gap in observation time rather than in skill, so we re-read the market at each market’s own first-scan
timestamp (as-of backward, median lag 68 seconds). Where the book is tight at that moment — spread
≤ 0.02, n = 320 (V2) and 322 (V3) — the market’s AUC is 0.719 and 0.723, statistically indistinguishable
from its own T0 value: the difference is −0.009 with an interval covering zero, and the same holds out to a
spread of 0.10. The market’s advantage over the model is not an advantage of timing.
    What the exercise does reveal is that on two thirds of the matched sample there is no comparison to make.
At the moment the model writes, the median spread is 0.55 — a quote of roughly 0.03 against 0.97, spanning
almost the whole scale — and because such quotes are near-symmetric about the middle of the scale the mid
they imply sits near one half, for 689 of 1,297 markets in the widest bin. That mid carries no information
about the outcome (AUC 0.506). This is a measurement rather than a tie artifact: both sides are quoted for
every market in the sample, no bid or ask is missing, and only 5.5% of ranking pairs are tied. Pricing has not
begun. Table 4 gives the breakdown.
    Read within book quality, the comparison is consistent and unflattering to the model: the paired difference
model-minus-market is negative in all six cells with a real book and excludes zero in four of them. Where
the book is only a wrapper the model appears to win by +0.12, but the comparison there is against an
uninformative quote rather than against a price, and it is in that same bin that the market gains +0.24 of AUC
between the two readings. The aggregate first-scan figure of 0.593 is an average over two regimes and should
not be read as the market’s ability.
    A clean rebuild recovers the calibration, which locates the disease in the pipeline, not the model
class (C2). V4, trained offline on causally replayed state under strictly ordered splits (§3.4–§3.5), reaches


                                                                                         16
Table 4. Discrimination by book quality at the moment the model writes. The market is re-read at each market’s own
first-scan timestamp; bins are the spread of that quote.

         Spread at read        n    Market     Model     Market                  Paired difference
                                    @read      @read      @T0       model−market@read        market@T0−@read
         V2
         [0,0.02]            320      0.719     0.685     0.710     -0.034 [-0.083, +0.015]     -0.009 [-0.023, +0.004]
         (0.02,0.05]         130      0.726     0.629     0.741     -0.098 [-0.175, -0.020]     +0.014 [-0.003, +0.032]
         (0.05,0.10]         174      0.741     0.630     0.771     -0.110 [-0.183, -0.038]     +0.030 [-0.001, +0.061]
         (0.10,1.0]        1,297      0.506     0.627     0.742     +0.121 [+0.079, +0.163]     +0.236 [+0.195, +0.276]
         V3
         [0,0.02]            322      0.723     0.625     0.713     -0.097 [-0.147, -0.047]     -0.009 [-0.023, +0.004]
         (0.02,0.05]         130      0.726     0.654     0.741     -0.073 [-0.156, +0.010]     +0.014 [-0.003, +0.032]
         (0.05,0.10]         174      0.741     0.657     0.771     -0.084 [-0.167, -0.001]     +0.030 [-0.001, +0.061]
         (0.10,1.0]        1,299      0.504     0.619     0.743     +0.115 [+0.073, +0.157]     +0.239 [+0.199, +0.279]
 Both sides are quoted for every market; no bid or ask is missing at the read. In the widest bin the quote is a wrapper of roughly
                                         0.03 against 0.97 and its mid is uninformative.


ECE10 0.0277 on its PM-era diagnostic — lockbox-B, the held-out partition falling inside the Polymarket
window (§3.5) — at 0.84 of its own null floor, i.e. calibrated — where a beta calibrator (Kull et al., 2017)
applied to it moves the error only to 0.0228, so for V4 the cure is data hygiene rather than post-hoc scaling.
The formal test agrees: Z = 1.87 (p = 0.062) on the PM-era diagnostic and Z = 1.71 (p = 0.087) on
lockbox-A, not rejected at conventional levels, though both sit closer to the boundary than the market and
both are positive, a residual underconfidence we do not paper over. What this establishes and what it does not
are worth separating. It establishes that the 0.13 calibration error is not a property of gradient-boosted tennis
models as a class, since a model of that class calibrates on this task. It does not identify which change did
the work: V4 differs from the live ensembles in its learner, its training ledger, its split policy and its feature
construction all at once, and we ran no ablation over those. “A property of this pipeline” is the claim we can
support; “leakage rather than dead features rather than a training regime” is not.
     The clean model is calibrated on the market’s own matches and still ranks worse at the anchor
and six hours out [C]. The natural next objection is that a well-built model would have beaten the market
outright. We can put a control beside the market, which is less than answering the objection and is what the
data support. V4’s prediction records identify a match only by a pointer into its training ledger; recovering
that ledger lets us resolve the pointer for all 979 held-out matches — all 979 sit in the PM-era partition, none
in lockbox-A — and match them to markets by player pair and date. The funnel is short enough to give in full:
979 predictions resolve to 979 named pairs, of which 558 find a unique market; one of those disagrees with
the market’s own resolution on the winner and is dropped; a further 71 rows belong to 36 markets claimed
by two ledger rows each and are set aside (§6); 486 remain, 345 of them under an exact-date, full-name
rule. The winner check disagrees once in the 558 rows where it applies. We report that as a rate of outcome
disagreement rather than as a false-match rate, because it is the weaker quantity of the two: a join can attach
the wrong row with the winner still agreeing, and on the 72 rows where two ledger rows compete for one
market, 71 would pass the check. Nor does it test the orientation of the model’s probability, which it never
reads; orientation rests on the ledger’s own player-order convention, verified against the outcome field on all
152,204 prediction rows. Two caveats belong with the number. V4’s probabilities were computed offline
rather than written to a timestamped log, so the prospective immunity of C1 does not extend to them, and
the figure we use is the raw CatBoost output, the same one behind the 0.0277 above; a beta calibrator fitted
on the validation partition would have reached 0.0228, and we report the uncalibrated series because that is



                                                               17
what the earlier claim rests on.
     On this common sample the calibration comparison is a null and the discrimination comparison runs
against the model. Both series are calibrated: V4’s ECE10 of 0.0398 sits at 0.88 of its own noise floor and
the market’s 0.0590 at 1.27 of the floor on the same matches, but both lie inside their own null bands at this
sample size, and Spiegelhalter rejects neither (Z = +0.86, p = 0.39 for V4; Z = −0.12, p = 0.90 for the
market). The point estimate favours V4 and nothing else does: the paired difference in ECE10 is +0.019
with a bootstrap interval of [−0.024, +0.048], it reverses under twenty equal-width bins (0.073 for V4 against
0.066 for the market), and the ordering by floor ratio reverses at T-24h (Table 5). We therefore do not claim
that the rebuild is better calibrated than the market, only that it is calibrated on the same matches on which it
is compared — which is all the argument requires. It nonetheless discriminates worse. AUC is 0.670 against
the market’s 0.735, a paired difference of −0.065 with an interval of [−0.104, −0.027]; on the strict join
the gap widens to −0.082. The Brier score orders the same way, 0.229 against 0.209, and the result holds
when the market is read six hours out rather than at the anchor (−0.057, [−0.093, −0.020]). At the anchor
it is not an artifact of unformed books: 482 of 486 markets are quoted inside a spread of 0.05 there, so that
comparison is made against real prices. The T-24h row of Table 5 is a different matter and we do not read it
as one: of the 183 markets carrying a price a day out, only 103 are quoted inside 0.05 at that moment and 63
are quoted wider than 0.10, so the horizon at which the ordering favours V4 is also the horizon at which a
third of the sample has no formed book. Table 5 reports both series at three reading times and on both joins;
Figure 3 shows the two reliability curves.
     The advantage is not uniform across the sample, and the split is worth stating because it bounds the claim.
On the 183 markets already quoted a day before the match, the anchor AUCs are 0.694 for the market against
0.664 for V4, a paired difference of −0.029 whose interval covers zero; on the 303 that were not yet quoted
at that point they are 0.761 against 0.672, a difference of −0.089. V4 is flat across the two groups and the
market is not, so the pooled −0.065 averages a half where the two are not separated and a half where the
market is clearly ahead. We keep the pooled figure as the headline, since V4’s forecast carries no timestamp
and neither half is the principled one, but the ordering is established on the pooled sample rather than on the
early-quoted part of it.
     This is the sharp form of the calibration-over-accuracy point (Walsh and Joshi, 2024), and the clean
rebuild lets us state it on a calibrated model rather than by extrapolation: calibration is necessary but not
suﬀicient, and the binding constraint is discrimination — a deficit recalibration provably cannot repair, since
AUC is invariant under any monotone rescaling. A model can be as well calibrated as the market it trades
against and still be the worse forecaster of the two.
     One boundary survives. The joined sample is drawn from the lower tour — WTA 125 and Challenger
events dominate it — because those are the matches V4’s held-out era and Polymarket’s catalogue have in
common. It is, however, the more liquid part of our data rather than the less: median depth on the joined
sample is roughly three times that of the full T0 sample. Membership also requires that a Polymarket market
existed for the match at all, which is a condition on the venue’s catalogue rather than on the model, and it
selects the same way for both series being compared. The claim is therefore established on liquid lower-tour
markets and is not automatically a claim about the main tour.

4.3 The current mid carries unit slope on the pre-start price [E]
The dependent variable throughout this section is a price, not an outcome, so what is measured is anticipation
of where the market settles, not demonstrated skill at picking winners. We ask what the model adds to the
price by regressing the pre-start reference price on the current mid and the model probability (specification
B of §3.1) at each horizon h ∈ H.

                                                       18
                                                                 V4 vs market, matched sample (n = 486)
                                                1.0
                                                         V4:      ECE10 = 0.0398 (×0.88 floor), Z = +0.86
                                                         market: ECE10 = 0.0590 (×1.27 floor), Z = -0.12




                                                0.8
                           Observed frequency


                                                0.6



                                                0.4



                                                0.2

                                                                                                            market @T0
                                                                                                            V4
                                                0.0
                                                   0.0            0.2           0.4           0.6           0.8          1.0
                                                                          Predicted probability (side A)

                     Figure 3. The rebuilt model against the market on their 486 common matches.




Table 5. The rebuilt model against the market on their common matches. LOOSE is the full join, STRICT the exact-
date, full-name subset. Ratio is ECE10 over the null floor at that sample size; the paired AUC difference carries a
bootstrap interval.

                                                                  ECE10 (ratio)                       AUC
       Join         Read                          n                  V4             Market         V4      Market   ∆AUC [95% CI]
       LOOSE        T0                          486      0.0398 (0.88)      0.0590 (1.27)       0.670       0.735   −0.065 [-0.104, -0.027]
                    T-24h                       183      0.0543 (0.76)      0.0520 (0.69)       0.664       0.623   +0.042 [-0.028, +0.112]
                    T-6h                        483      0.0375 (0.81)      0.0458 (0.97)       0.669       0.725   −0.057 [-0.093, -0.020]
       STRICT       T0                          345      0.0510 (0.96)      0.0829 (1.47)       0.658       0.739   −0.082 [-0.131, -0.032]
                    T-24h                       129      0.0674 (0.81)      0.0719 (0.83)       0.655       0.626   +0.030 [-0.067, +0.127]
                    T-6h                        342      0.0534 (1.01)      0.0572 (1.04)       0.656       0.729   −0.073 [-0.121, -0.025]
  Both series lie inside their own null bands at these sample sizes and the calibration comparison does not separate them: at the
  anchor on LOOSE the paired ECE10 difference is +0.019 in V4’s favour with a bootstrap interval of [−0.024, +0.048]. The
          ordering reverses on AUC, and Brier scores order with AUC (0.229 against 0.209 at the anchor on LOOSE).




                                                                                    19
     The coeﬀicient on the current mid is flat at one across the entire horizon range — V2: 1.009, 1.010,
0.999, 0.998, 1.001; V3: 1.032, 1.009, 0.998, 0.997, 1.001, from T-24h to T-30m. This is a result in its
own right (C3): controlling for the model’s disagreement, the current mid predicts the pre-start price with
unit slope at every horizon. We report this as a slope statistically indistinguishable from one rather than as
unbiasedness, which would additionally require a zero intercept and a joint test we do not run; a unit slope
on its own does not exclude a level drift between a day out and the start. We note this replaces a claim in an
earlier draft that the mid “under-weights its own future mid”; that reading came from watching the coeﬀicient
on the mid in specification B rise from 0.88 to 0.99 across the horizon, but that rise is the algebraic mirror
of the model coeﬀicient’s decay (in specification D the two sum to βmid ≈ 1, §3.1), not an independent bias,
and reporting it as one would double-count.
     The model’s incremental contribution is small and confined to the day before the match. We report the
partial r2 (§3.1) rather than the raw ∆R2 , because the market-only R2 itself climbs from 0.77 at T-24h to
0.99 at T-30m and mechanically compresses any incremental fit at short horizons. Pooled over all markets,
the model accounts for 6.4% (V2) and 9.9% (V3) of the residual variance at T-24h, 2.1% and 0.8% at T-12h,
and under one percent at every horizon from T-6h on (Figure 4, Table 6). The profile is not a composition
artifact: refitting on the fixed set of matches present at every horizon reproduces the same shape, and at T-24h
— the sparsest horizon — the fixed set coincides with the full sample by construction.
     What the day-out peak is made of [E]. The natural reading of that profile is that the market absorbs what
the model knows. Stratifying by book quality shows it is mostly something else. The book forms between
T-24h and T-12h: among the markets entering these regressions, the share quoted inside a spread of 0.05
rises from 58% to 91% and reaches 97% by T-6h. Those shares describe the regression population, which
requires a model probability and is therefore already selected toward modelable markets; across all markets
carrying a price at the horizon the same shares are 49%, 69% and 80%. T-24h is on either reading the last
horizon at which a large minority of the sample — 42% of the regression population — is still quoted by
a wrapper rather than a price. Refitting the T-24h regression within strata splits the peak in two. Where
the book is already tight (n = 610 and 611), the model adds 0.13% for V2 (β = +0.0099, SE 0.0114,
t = 0.87, p = 0.38) and 1.7% for V3 (β = +0.0386, SE 0.0119, t = 3.26, p = 0.001); where it is still
a wrapper (n = 437 and 434), it adds 14.2% and 18.1%. The gap is not an artifact of the smaller residual
variance in the tight stratum: the coeﬀicient itself falls from +0.124 to +0.010 for V2 and from +0.160 to
+0.039 for V3, by factors of thirteen and four, independently of any divisor. Nor is it a property of the 0.05
cut. At a 0.02 threshold the tight-stratum contribution is 0.13% and 1.5%, at 0.10 it is 0.08% and 1.3%,
and a three-way split locates the effect more precisely still: the middle band, spreads between 0.02 and 0.10,
contributes 0.002% for V2 (p = 0.96) and 0.64% for V3 (p = 0.31), so what the wide stratum captures is
quotes wider than 0.10 rather than quotes wider than 0.05. Restricting to markets whose forecast predates
the horizon (§4.4) sharpens the same picture rather than softening it: V2’s tight-stratum contribution falls to
0.03% (p = 0.69, n = 485). One caution belongs with the cut itself. The spread at T-24h is not assigned,
it is an outcome of how much attention a market has drawn by then, and it correlates with tier and with
deployment date; the strata therefore separate market states rather than randomised conditions, and we read
the split as descriptive.
     The wrapper-stratum number is not the model’s, and a control settles that. Substituting the honest first-
scan Elo probability of §4.1 for the ensemble’s and refitting the same regression, the rating accounts for
36.3% of the residual variance in the wrapper stratum (β = +0.590, SE 0.038, n = 418) — twice V3’s
18.1% and two and a half times V2’s 14.2% — while in the tight stratum it accounts for 0.10% (β = +0.016,
SE 0.023, p = 0.48, n = 513), at or below both. A rating with no learned component and no market input
beats both ensembles exactly where the quote is a wrapper, and matches the weaker of them where the quote


                                                      20
                                                    Incremental model information over the market by horizon
                                                                                                                                    V2
                                       10                                                                                           V3
                                            9.90%
        Partial r2 of model term (%)



                                        8
                                            6.44%
                                        6

                                        4
                                                                 2.10%
                                        2
                                                                                      0.81%
                                                                                                           0.26%                   0.40%
                                        0                        0.79%
                                                                                      0.19%                                        0.19%
                                                                                                           0.03%
                                            T−24h               T−12h                T−6h                 T−2h                 T−30m
                                                                              Horizon before start

                                                      Figure 4. Incremental fit by horizon, pooled over book quality.




Table 6. Horizon regressions of the pre-start reference price. Specification-B coeﬀicients on the current mid (βmkt )
and on the model probability (βmodel ); the specification-D coeﬀicient on the mid is their sum (βmid , §3.1). Standard
errors are direct; partial r2 is t2 /(t2 + df).

                                            Horizon        n      βmkt      βmodel        SE     βmid    partial r2     R2 (mkt)
                                            V2
                                            T-24h      1,047    0.8847    +0.1244    0.0147    1.0092       6.44%         0.7673
                                            T-12h      1,837    0.9694    +0.0405    0.0065    1.0099       2.10%         0.9229
                                            T-6h       1,949    0.9814    +0.0180    0.0045    0.9994       0.81%         0.9612
                                            T-2h       1,978    0.9896    +0.0082    0.0036    0.9978       0.26%         0.9749
                                            T-30m      1,991    0.9936    +0.0070    0.0025    1.0005       0.40%         0.9882
                                            V3
                                            T-24h      1,045    0.8719    +0.1597    0.0149    1.0317       9.90%         0.7689
                                            T-12h      1,840    0.9826    +0.0268    0.0070    1.0094       0.79%         0.9192
                                            T-6h       1,952    0.9886    +0.0092    0.0047    0.9979       0.19%         0.9612
                                            T-2h       1,981    0.9940    +0.0028    0.0038    0.9969       0.03%         0.9752
                                            T-30m      1,994    0.9955    +0.0050    0.0026    1.0005       0.19%         0.9883
Both live ensembles, five horizons. The rebuild’s coeﬀicients are reported in the text of §4.3 rather than here, because V4 is fitted
                              on its own 183 markets and the two are not a like-for-like comparison.




                                                                                     21
is a price. What the wrapper stratum measures is therefore how far any external probability sits from a mid
pinned near one half, not how much information a model adds to a price; the 14.2% and 18.1% are reported
for completeness and we do not read them as the model’s incremental contribution.
     The corresponding market coeﬀicient tells the same story from the other side. On markets with a working
book at T-24h, βmkt is 0.992 and 0.972 — the price a day out already transfers to the pre-start price nearly
one for one, leaving little for anything to be absorbed into. What the pooled profile records is therefore not
primarily the market ingesting the model’s information over the following day. It is the model out-predicting
a quote that has not yet formed, in the shrinking share of markets where pricing has not begun. A residual
contribution survives in the tight stratum for V3 — 1.7% is real, not zero — but it is a sixth of the headline
figure, and for V2 nothing survives at all. Once there is a price, what these two ensembles add to it is very
small; the rebuild below is the qualification to that sentence.
     The rebuilt model splits the same way on its own sample and its own data source, with a larger residual.
Pooled over that sample the T-24h contribution is 14.6% (n = 183), above both live ensembles. Split by
book quality it is 24.1% where the book is still wide (n = 80, β = +0.609, SE 0.123, t = 4.94) and
5.6% where it is already tight (n = 103, β = +0.173); by T-12h the tight-stratum figure is 1.3%, and
by T-30m the coeﬀicient is negative and indistinguishable from zero (β = −0.017). Three things belong
with those numbers rather than after them. The tight-stratum figure is the one coeﬀicient in this paper that
does not survive clustering: significant under a homoskedastic error (p = 0.017), it reaches only p = 0.079
clustered on player, p = 0.110 on tournament and p = 0.109 two-way, on 15 tournament clusters. It is
also the figure that moved from 4.3% to 5.6% when the anchor was corrected. We therefore do not read
it as a residual contribution, and the tight stratum then contains exactly one coeﬀicient that survives every
variance estimator we tried: V3’s, at p = 0.025 clustered on tournament. Neither V2 nor the rating control
is distinguishable from zero there under any of them. And the T-30m column is near-tautological for any
model, since the regressor is read half an hour before start and the dependent variable a quarter of an hour
before it — fifteen minutes apart, with almost nothing left for a forecast to explain. That three independently
built models place the bulk of their day-out fit in the same stratum is consistent with the location being a
property of the market’s formation rather than of any one model. It is not a demonstration of mechanism:
the three share a sport and much of a feature space, and the rating control above is the sharper test.

4.4 The mid-controlled edge coeﬀicient is positive and decays; the negative “inversion” is a specification
artifact [E]
The coeﬀicient the “beat-the-market” genre cares about is the one on the edge while controlling for the current
                                                    B
price. By the identity of §3.1 that coeﬀicient is βmodel  , and it is positive at every horizon and decays toward
the start: V2 moves from +0.124 at T-24h to +0.007 at T-30m, V3 from +0.160 to +0.005. Far from the
match a model that disagrees with the mid is disagreeing in a direction weakly predictive of where the price
settles; the predictive content shrinks to near zero as the match approaches. This is the opposite, in both sign
and trend, of what an earlier draft reported, for a reason we now make explicit.
     The headline day-out coeﬀicient is not a timing artifact, and establishing that is a condition of reading
it at all, not an afterthought. The model’s forecast is written once, at a median of 20 hours before start
(§3.1) — later than the T-24h horizon — so on some markets the forecast is the newer of the two objects
and has already seen part of the intervening day, and the comparison is not symmetric in time, which could
manufacture a spurious edge in either direction. On the shadow sample as a whole the first scan postdates
the twenty-four-hour mark for 53% of markets; within the T-24h regression sample, which requires a mid
at that horizon and so selects markets deployed early, the share is 21% (221 of 1,047). Restricting to the
826 markets whose first scan precedes the horizon (no look-ahead in either direction) the coeﬀicient does

                                                       22
not collapse; it rises, to +0.184 (V3) and +0.127 (V2), with partial r2 of 11.9% and 6.0%. We read this as
evidence against contamination, with one caveat: the restriction also selects markets deployed early, which
are the larger, longer-traded tournaments, so selection is an alternative reading of the rise. The day-out
coeﬀicient therefore survives the timing check. What it establishes is that the model anticipates the pre-start
price beyond the current mid; it is not by itself evidence of skill at the outcome, for which the model’s own
AUC is the relevant and less flattering measure (§4.2).
     The negative coeﬀicient an earlier draft reported as a finding is what the naive specification returns, and
it is mechanical. Regressing the pre-start price on the edge without the mid control (specification C) gives a
coeﬀicient that is negative and strengthens toward the start — V3 moves from −0.077 at T-24h to −0.341 at
T-30m. This is omitted-variable bias, quantified: with e = p̂ − p(h) ,

                                                                    Cov(p(h) , e)
                              C
                             βedge    B
                                   = βmodel    D
                                            + βmid · δ,        δ=                 < 0,
                                                                      Var(e)

with δ negative whenever Cov(p(h) , p̂) < Var(p(h) ), which it is here at every horizon. Recovered from the
estimates, δ runs from −0.144 (V2, T-24h) and −0.230 (V3, T-24h) to −0.346 (V3, T-30m). Two channels
therefore drive the naive coeﬀicient down as the match approaches, not one: βmodel  B     decays and stops offsetting
the term, and δ itself grows more negative as the price variance rises. For V3 the two contribute roughly three
fifths and two fifths of the total move. This is why the naive coeﬀicient strengthens rather than weakens as
the match approaches. The decomposition is exact — at T-24h for V2, 0.124 + 1.009 · (−0.144) = −0.021,
matching the observed −0.021 (which is itself statistically indistinguishable from zero, p = 0.51, the point
where the decaying signal and the artifact happen to cancel). The asymptote does not reach the −1/2 of
the equal-spread null (§5.2) because the models are extremized and Var(p̂) ̸= Var(p(h) ). We report the
decomposition, not the constant.
     A separate cut corroborates the corrected coeﬀicient rather than the artifact. Sorting matches by edge
magnitude at T-6h in a standalone fit run on the native sample of that script — a different set of markets from
the horizon regression, not a subset of it — the model coeﬀicient within the high-edge tercile is +0.021 (V2)
and +0.008 (V3), matching the pooled T-6h values of +0.018 and +0.009 — small and positive, consistent
with the horse race. We are explicit that this is a different fit on a different sample from the horizon regression,
so it corroborates rather than measures. The model coeﬀicient is between fifty and a hundred times smaller
than the coeﬀicient on the market price, so even among the matches where the model disagrees most, the
disagreement buys almost no predictive content — but what little it buys is positive.
     This is the concrete content of C4. The mid-controlled coeﬀicient is the right object, and it says the model
adds a little a day out and essentially nothing by the start. The negative coeﬀicient belongs to the specification
that omits the current price, and it measures the omitted control, not a pricing bias against the model. Any
study reporting “edge against a market price” can check which specification produced its number, and the
check costs a clause.

4.5 Tradability: gross returns first [E]
We report gross returns as the primary quantity, for the reason set out in §3.2 — the fee-net figures were
computed at a tariff (0.05) one epoch beyond our sample’s (0.03), so gross is the internally consistent mea-
surement and the fee enters as a one-sided illustration. The grid is the horizon set G of §3.1 crossed with
edge terciles, thirty cells, terminal accounting at the executable ask and bid.
    The rule is executable rather than notional, and stating it precisely matters because the edge it sorts on is
not the raw disagreement with the mid:


                                                          23
                                      eA = p̂ − askA ,        eB = bidA − p̂,
     buy side A if eA > 0, side B if eB > 0, and otherwise do not trade — the spread itself is the threshold,
and quotes falling inside it produce no position. The purchased side is the one the model prices above its
offer, so a negative disagreement with the tracked side becomes a purchase of the complement at its own
quoted ask rather than a short. Entry is the ask of the side actually bought, the position is held to resolution,
and terciles are cut on the realized e within each version-by-horizon cell over executed trades only. Returns
                ∑                            ∑
are aggregate, (payoff−entry−fee)/ entry, not an average of per-trade ratios, with intervals from 1,000
bootstrap replications resampling (payoff, stake) pairs. Because e is measured against the offer, it is positive
for every executed trade by construction; the terciles therefore separate marginal executable edges from large
ones, not winners from losers. This is also why mean entry falls from 0.53 in the low tercile to 0.41 in the
high one: a large executable edge arises where the model backs a cheap side against the book.
     A timing caveat on the two earliest columns. The forecast is written a median of twenty hours before
start, so at T-30h and for part of T-24h it does not yet exist: sorting markets by edge at those horizons uses a
quantity a trader could not have held at that moment. Section 4.4 runs the corresponding restriction for the
regression — keeping only markets whose forecast predates the horizon — and the coeﬀicient rises rather
than falls, but we do not run it on the grid. The two earliest columns are therefore an upper bound on what
was available rather than a backtest. The conclusion does not rest on them: no cell clears zero at any horizon.
     Taker. No cell has a gross ROI with a lower confidence bound above zero (Figure 5, Table 7). The
best is +6.0% ([−1.1, +13.1], n = 557, V3 T-12h low tercile) — the largest positive point estimate, but its
interval includes zero. The worst is significantly negative before any fee: −10.0% ([−19.7, −0.5], V3 T-12h
high tercile). The bad-model profit route is therefore closed at zero cost, before the CLOB-fee argument of
§3.2 even applies; the fee only deepens it. One of thirty cells is significantly negative gross. Charging the
fee moves the picture in degree only, and we report both tariffs rather than one. At 0.05 — a rate one epoch
beyond our sample — eight cells are significantly negative and the ROI range is [−12.7, +4.2]; at 0.03, the
rate our markets actually bore, five are and the range is [−11.6, +4.9]. The three cells that drop out sat on
the boundary, with upper bounds of −1.03, −0.47 and −0.17. Under neither tariff does any cell carry a lower
bound above zero, and the median cost per cell falls from 2.06 to 1.24 points — the ratio of 1.667 that §3.2
quotes.
     The grid is underpowered, and our claim is non-detection, not absence. The ROI half-width is ≈7pp at
n ≈ 557 and ≈13pp at the sparsest cell (n ≈ 215), so the grid cannot separate a true +5% edge from zero.
The horse race, by contrast, is well powered — βmodel    B    has a standard error of 0.0025 at T-30m — but the
two answer different questions, and we should not borrow the power of one for the other. The regression
establishes that at short horizons the model adds almost nothing to the price; it says nothing about return.
Tradability at any horizon is tested only by the grid, at intervals of seven to thirteen points, so on returns our
claim is non-detection and nothing stronger.
     Paying the executable spread is not the same as accounting for costs. Settlement and gas on-chain, the
capital tied up between entry and resolution, and any slippage past the top of book are outside our accounting;
all three run against a strategy rather than for it, so a gross return that fails here fails by more than we measure.
     Three conventions of the grid are stated once here rather than repeated cell by cell. Thirty cells are
reported without a multiplicity correction, for the reason given in §6: uncorrected testing favours spurious
positives, and we report none. Entry is the quoted ask taken without reference to size, so every figure is a
per-unit quantity that assumes a fill at the top of book (§6). And we do not cut the grid by tier. The T-24h
tier result of §4.1 invites it, but thirty cells already carry half-widths of seven to thirteen points, and splitting
them further would leave cells of sixty to seventy trades in which even a thirty per cent return would not


                                                         24
                                                                       Gross ROI by horizon × edge tercile (95% bootstrap CI)

                                                                          V2                                                    V3
                                           15
gross ROI % (no fee, held-to-resolution)




                                           10
                                            5
                                            0
                                            5
                                           10
                                                edge tercile
                                           15          low
                                                       mid
                                                       high
                                           20
                                                T-30h          T-24h     T-12h      T-6h       T-2h      T-30h      T-24h      T-12h          T-6h   T-2h
                                                                        horizon                                               horizon

                                                          Figure 5. Tradability grid by horizon and executable-edge tercile, gross of fees.


separate from zero. A cut we could not read is not a robustness check.
    The gross ROI declines from the low- to the high-edge tercile in 9 of 10 horizon groups (the exception
is a sparse T-30h cell). We report this two-tercile direction, not strict low-mid-high monotonicity (which
holds in 5 of 10 and we do not claim), and we do not use the win-rate gradient, which is confounded by
price level — low-priced outcomes win less often even under perfect calibration. Part of the ROI gradient
is mechanical: high-edge trades enter at lower prices (mean entry ≈0.41 against ≈0.53 in the low tercile),
and terminal ROI divides by entry price, so the same absolute mispricing produces a roughly 30.6% larger
|ROI| in the high tercile independent of edge quality. The direction, however, is not the divisor’s doing —
recomputed on absolute profit per unit notional, payoff minus entry with no division, the gradient runs the
same way in 9 of 10 groups, and the exception is the same sparse T-30h cell. What the divisor inflates is the
magnitude, not the sign.
    Two limits on how far this carries. The ten groups are not ten independent tests: they are five horizons
over largely the same matches, for two ensembles whose forecasts are closely related, so the count describes
one pattern seen repeatedly rather than nine separate confirmations. And per-cell precision is weaker once
the divisor is removed, where only one of ten high-tercile cells excludes zero. We therefore read the gradient
as consistent with the extremization documented in §4.2 — the largest disagreements arise where the model’s
probabilities are most inflated, which is where its trades should fare worst — rather than as an independent
measurement of edge quality.
    One positive number appeared here, and it is withdrawn with its premise. An earlier draft closed
this section with a rule that faded the day-out deviation of §4.1 — buying the long shot in the 10–20% bin
at T-24h, entering at the ask, holding to resolution, with no spread filter and no walkover filter — which
returned +71.5% gross on 66 markets. The rule goes because its premise does. Those 66 markets are
the ones carrying 38% of the statistic the rule is supposed to be exploiting, and §4.1 declines to report a
deviation that rests on them; a return computed on the same markets is that statistic counted a second time,
not an independent test of it. The rule also fails the split it would have to pass. Applied to each half of the
window it gives −25.1% (n = 34, [−84.5, +44.9]) and +174.2% (n = 32, [+68.1, +285.2]), and in the first


                                                                                                 25
Table 7. Tradability grid, §4.5. Thirty cells, entry at the ask of the purchased side, held to resolution. Gross ROI
carries no fee. Terciles are cut on the executable edge within each version-by-horizon cell.

                                                       Gross ROI (%)                   Abs. profit
                 Horizon   Tercile    n    Entry      Est.    95% CI                Est.   95% CI
                 V2
                 T-30h     low       215   0.594    -3.71     [-13.9, 6.4]    -0.0221      [-0.082, 0.038]
                           mid       215   0.539    +0.10     [-11.5, 11.9]   +0.0005      [-0.068, 0.065]
                           high      215   0.457    -0.27     [-14.4, 14.2]   -0.0013      [-0.071, 0.061]
                 T-24h     low       253   0.570    -0.08     [-9.3, 9.0]     -0.0005      [-0.056, 0.050]
                           mid       252   0.536    -6.80     [-17.8, 4.0]    -0.0365      [-0.095, 0.023]
                           high      252   0.454    -2.96     [-15.6, 10.3]   -0.0135      [-0.070, 0.047]
                 T-12h     low       557   0.541    +1.63     [-4.9, 8.0]     +0.0088      [-0.027, 0.045]
                           mid       557   0.523    -6.65     [-14.5, 0.9]    -0.0348      [-0.074, 0.003]
                           high      557   0.423    -7.96     [-17.2, 0.8]    -0.0337      [-0.069, 0.006]
                 T-6h      low       607   0.530    +1.55     [-4.5, 8.0]     +0.0082      [-0.026, 0.046]
                           mid       606   0.523    -6.06     [-13.1, 1.1]    -0.0317      [-0.066, 0.005]
                           high      606   0.409    -5.54     [-15.1, 3.5]    -0.0226      [-0.058, 0.013]
                 T-2h      low       609   0.531    -0.53     [-6.5, 6.2]     -0.0028      [-0.037, 0.030]
                           mid       608   0.521    -1.76     [-9.2, 5.3]     -0.0092      [-0.045, 0.028]
                           high      608   0.405    -7.34     [-16.5, 2.3]    -0.0297      [-0.069, 0.006]
                 V3
                 T-30h     low       211   0.517     +0.88    [-11.2, 11.6]   +0.0045      [-0.060, 0.063]
                           mid       211   0.508     +3.50    [-7.6, 15.7]    +0.0178      [-0.041, 0.078]
                           high      211   0.414     -1.51    [-17.8, 14.2]   -0.0063      [-0.073, 0.060]
                 T-24h     low       246   0.532     +1.63    [-9.8, 12.7]    +0.0087      [-0.050, 0.068]
                           mid       246   0.511     +1.04    [-10.3, 12.0]   +0.0053      [-0.053, 0.064]
                           high      246   0.408     -3.48    [-18.1, 10.8]   -0.0142      [-0.072, 0.043]
                 T-12h     low       557   0.525     +6.02    [-1.1, 13.1]    +0.0316      [-0.007, 0.070]
                           mid       556   0.493     -6.28    [-14.2, 1.6]    -0.0310      [-0.069, 0.005]
                           high      556   0.400    -10.01    [-19.7, -0.5]   -0.0400      [-0.078, -0.003]
                 T-6h      low       604   0.514     +0.81    [-5.7, 7.7]     +0.0041      [-0.034, 0.038]
                           mid       603   0.487     -6.08    [-13.3, 1.9]    -0.0296      [-0.065, 0.007]
                           high      603   0.386     -6.35    [-16.2, 3.5]    -0.0245      [-0.059, 0.010]
                 T-2h      low       611   0.516     +0.21    [-6.6, 7.2]     +0.0011      [-0.035, 0.035]
                           mid       610   0.488     -5.54    [-12.7, 1.7]    -0.0270      [-0.065, 0.009]
                           high      610   0.381     -5.42    [-14.2, 4.1]    -0.0207      [-0.058, 0.015]
                                      No cell has a gross lower bound above zero.


half no bin deviates significantly at all, so the rule cannot be formed there — which makes the second-half
figure a statement about the window the bin was chosen in. We record the exercise rather than delete it,
because a reader running the same cut would find the same number, and because searching for a partition on
which it survives is the exercise §4.4 is built to catch, one level up.
    Maker. The only positive numbers come from a maker idealization — filling at the mid with the fee
at zero — which is deliberately generous. Two variants are reported: a flip-maker, which posts on one
side and closes the position at the mid rather than holding it, and a held-maker, which posts and holds to
resolution. The flip-maker returns +0.3% to +2.1% with a confidence interval above zero in 9 of 10 cells; the
held-maker has intervals crossing zero. Capacity is where the idealization breaks. A depth-notional bound
caps volume near $492k per month, but that assumes sweeping the entire visible book with guaranteed fills;
against a resting quote, adverse selection scales with the spread, so the zones where a resting quote fills most
readily are the zones where it is most likely to be filled by someone better informed. We do not quantify that
trade-off here and we do not have the data to: maker viability is unresolvable without fill and order-flow data,


                                                         26
and the idealization is positive but small and the realized-return prior is ≈0. We do not claim a tradable edge
on either branch, and the two are not one measurement: the taker result is computed at executable quotes,
the maker result idealizes a fill we never observe.

4.6 Where a bookmaker line exists, the mid is that line [E]
A reader of §2 will ask whether the market is aggregating at all or simply transmitting a bookmaker’s price,
and the question deserves an answer from our own data rather than a deferral. The answer we can give is
narrow, and its narrowness is the first thing to state. Closing lines from the public tennis-data record cover
only the main ATP and WTA tours, while our sample is Challenger- and ITF-heavy, so the intersection is
220 of the 5,498 calibration markets (4.0%), 201 of each matched sample and 30 of V4’s 486. The WTA file
stops on 1 March, so what remains in our window is main-tour ATP. Every number in this subsection lives
on that slice.
     On it, the mid is the line. Regressing the T0 mid on the de-vigged closing probability gives a Pearson
correlation of 0.991 to 0.995 and an R2 of 0.98 to 0.99; against the Betfair Exchange line — the least-
margined of the four and the closest in kind to a price — the slope is 0.997 ± 0.007, indistinguishable
from one, with an intercept indistinguishable from zero. We de-vig three ways, raw, proportional and Shin
(1993), and report all three because the choice moves the calibration error by more than the difference we
are measuring.
     Where the two do differ, the line is the better of them. In a horse race on the outcome with both probabil-
ities on the right-hand side, the book’s coeﬀicient is positive and significant (t from +2.38 to +2.76, partial
r2 of 2.5 to 3.7%) while the market’s is negative and not; and the market’s AUC sits below the book’s by
0.009 to 0.010, with a bootstrap interval excluding zero in all three comparisons we ran. Against the models
the ordering is the familiar one: the cross-book average out-ranks V2 by 0.058 and V3 by 0.036, neither
difference clearing zero at n = 201.
     Two boundaries and one consequence. The slice is 4% of our sample and entirely the segment where a
bookmaker’s book is thickest and the venue most liquid, so “the market is the line” does not transfer to the
Challenger and ITF markets where our main results live — and on those markets no closing line exists to
check against, so the converse is not testable either. The AUC deficit is 0.01 on 220 observations and we do
not lean on it. The consequence is for the chain of §2: we join Kovalchik (2016) to Reichenbach and Walther
(2025) to our own result, and the middle link holds that Polymarket slightly outperforms bookmaker odds.
On our slice it does not. That is 220 tennis matches against their cross-section and is no refutation, but it is
the direction our own data point, and reporting it is cheaper than having it found.



5. Discussion

5.1 An edge that moves the price but not the ledger
Two of our results point in opposite directions, and the tension between them is the main object of this section.
The model’s probability does carry information about where the price is going: with the contemporaneous
mid in the regression, its coeﬀicient is positive and significant a day before play, and the incremental fit it
buys over a market-only baseline is on the order of six to ten percent of the residual variance. By six hours
out that share has fallen below one percent. But §4.3 locates most of that day-out fit on markets whose book
has not yet formed, so the honest version of the sentence is narrower: where a price exists, the model has
almost nothing to add to it, and where it does not, the model is beating a placeholder rather than a market.

                                                       27
     And yet not one of the thirty horizon × edge-tercile cells earns a return whose interval excludes zero —
not after fees, and not at zero fees either. The best cell gross is a point estimate of six percent with an interval
that includes zero; the worst is significantly negative with the executable spread already paid and before any
fee is charged. The fee schedule is therefore not what binds, and the spread is not the whole story either:
something else stands between the information and the money.
     This is a dissociation between two quantities that the betting literature usually treats as near-substitutes.
The ability to predict where the price will settle is the standard practitioner proxy for a genuine edge, and it is
what the horse-race regression measures — here, whether the model anticipates the pre-start reference price
beyond what the current mid already implies. Realized return on positions held to resolution is the thing
anyone actually wants. Our model has the first and not the second, and the gap is not an accounting artifact:
the returns are computed at executable quotes over the same window.
     The mechanism is visible in the model’s own calibration. A one-parameter logistic rescaling of its prob-
abilities takes the calibration error from roughly 0.13 down to the market’s own noise floor, with a slope
well below one — the signature of a systematically overconfident forecast. Such a forecast produces large
disagreements with the market almost by construction. Part of that disagreement is real signal, and the price
partially follows it: hence the positive coeﬀicient. The rest is scale distortion, and outcomes do not follow it
at all: hence the losses. Rescaling shrinks the average disagreement by 21% for V2 and 16% for V3 — from
0.171 to 0.136 and from 0.170 to 0.143 — which is why recalibration alone would not convert the one into
the other. The model is not wrong about who is likely to win so much as wrong about how sure to be, and
the second error is enough.
     The consequence for the genre is direct. An edge measured against a market price is not, by itself,
evidence that the price is wrong, and the ability to predict where the price settles is not a suﬀicient warrant
for profitability. Both can be present in a model that loses money on every cut of the data we can construct.

5.2 Two cheap checks, both of which we needed ourselves
The stress test that subset-level claims call for does not require new data collection. Two checks would have
caught the two false findings that this project generated internally, and both cost a few lines of code.
    The first is a specification control. If the model’s disagreement with the price is regressed on the outcome
or the future price without the current price on the right-hand side, the regressor contains the negative of a
variable that dominates the dependent variable, and the coeﬀicient is mechanically biased downward — under
a null in which the model knows nothing and the two forecasts have equal spread, the slope is exactly minus
one half regardless of their correlation. In our data the naive specification returns coeﬀicients between −0.02
and −0.34, strengthening toward the start; the correctly specified version returns small positive coeﬀicients
that decay toward the start. Sign and trend both invert. The two specifications answer different questions,
and only one of them is the question anyone means to ask. Reporting which was estimated costs a clause.
    The second is an as-of audit of features. Ratings, form windows, and other running statistics are typically
stored in a table that is updated as new results arrive; if that table is read retrospectively, the row attached to a
match can already contain that match’s outcome. The test is two regressions: the change in a feature between
a player’s consecutive appearances, on the result of the earlier appearance and on the result of the later one.
A causal feature loads on the earlier; a contaminated one loads on the later. Applied to a rating column in our
own market catalog, the coeﬀicient on the later match was +25 rating points at p < 10−16 and the coeﬀicient
on the earlier match was indistinguishable from zero — the entire update had been attributed to the match
it was supposed to predict. Read at the timestamp the live system actually used, the same column passes
cleanly, with the loadings exchanged.
    That distinction matters because of what the contaminated column implied. Used naively, it produced a

                                                         28
simple Elo baseline that appeared to out-discriminate the market. It would have been a striking finding — a
public rating beating a liquid price — and it was an artifact of a storage convention. With the feature read as
of the moment of use, the ordering is the expected one: the market discriminates best, the rating next, our
model last. Nothing in the paper’s headline numbers depends on the contaminated column, but the near-miss
is instructive precisely because it was not obviously a modelling error. The pipeline was correct; the analysis
read the wrong snapshot of it.
     Neither check is novel as statistics. What is worth stating is that both failures are silent — they produce
plausible numbers with the wrong sign or the wrong magnitude, not error messages — and that a reader
cannot detect either one from what such studies typically report.

5.3 Why the market is this hard to beat
The negative result is a measurement, not an explanation; the mechanism belongs to a companion paper on
the in-play microstructure of the same venue, and we do not develop it here. But two strands of existing work
supply the frame, and both are consistent with what we observe.
    The first is the adverse-selection account of the spread. In the Glosten–Milgrom equilibrium the quoted
spread is compensation for the risk of trading against better-informed flow, so a market that is eﬀicient need
not be frictionless, and the residual ineﬀiciency in such a market tends to be about the size of the cost of
taking it. Our taker results are what that prediction looks like from the outside: information that is real, an
interval that includes zero, and a maker branch whose apparent advantage cannot be separated from adverse
selection without fill and order-flow data we do not have.
    The second is convergent evidence from an independent method on a different sport. Yang, Cheng and
Zou (2026) find that on Polymarket’s NBA markets the surviving arbitrage opportunities have a median life
of a few seconds and that executability — depth, not detection — is the binding constraint. Their object
is pure arbitrage and ours is a forecasting edge; the shared conclusion is that ineﬀiciency and collectability
are anti-correlated on this venue, which is a stronger statement for having been reached twice by unrelated
routes. Vedova (2026) reaches a related conclusion from trader-level profit and loss: what separates winners
from losers on prediction markets is execution rather than information. Our maker results are exactly the
case his framing predicts should be unresolvable from public data alone.

5.4 Scope
Three restrictions bound the claim, and we state them here rather than leaving them to be inferred.
     The result is one venue, one sport, one season. The venue is a central-limit-order-book exchange with a
taker fee and no market maker of last resort; the economics of a quote-driven sportsbook, where the oper-
ator sets prices and manages exposure, are different enough that nothing here transfers automatically. The
direction of the untested generalization is worth naming, though. If anything, this venue should have been
the easy case for the genre: a retail-facing crypto exchange, open barely two years, in a sport with mature
public statistics and a large body of published forecasting work. A model that cannot find a collectable edge
here is not obviously better placed against a book with a century of pricing infrastructure behind it.
     The result is also one model family. Our features are pre-match: ratings, form, surface, rest, and match
context. The horse-race establishes that these features are already in the price once a book exists; it says
nothing about a signal built on some other basis, and a study working from a genuinely different information
set is not answered by this paper.
     Finally, the negative conclusion rests on the confirmatory results — the calibration comparison on
matched markets, the horse-race coeﬀicients, and the return grid. The two specification checks in §5.2 are


                                                      29
diagnostics: they explain how a contrary finding can arise and they were validated on our own data, but they
are exploratory in status and we do not claim them as independently established methodology.

5.5 What we would ask of a reported edge
We do not conclude that published edges against market prices are wrong. We conclude something weaker
and, we think, more useful: that from what such studies typically report, a reader cannot tell whether the
edge survives the two checks above, and that in our own hands both checks were load-bearing.
    Three things would settle it, and none requires data beyond what such a study already has. First, the
coeﬀicient on the model’s probability with the contemporaneous market price included in the same regres-
sion, with its interval — not the coeﬀicient on the disagreement alone. Second, returns on positions held to
resolution at executable quotes rather than at the mid, reported gross as well as net, with intervals, and with
the power of the test stated: an interval that includes zero at ±7 points is not evidence of no edge. Third,
for any feature drawn from a running table, the as-of audit — or, failing that, an explicit statement of the
timestamp at which each feature was read.
    There is a class of results in this literature that reports an edge computed against a market price, from
a feature table assembled after the fact, without a price control, and evaluates it on a subset selected by the
size of that edge. We are not in a position to say which published numbers belong to that class, and we do
not attempt to; the reporting conventions do not permit it from the outside. We are in a position to say that
our own two near-misses both did, that each looked like a finding, and that the checks that caught them are
cheap enough that their absence from a report is itself informative.




6. Limitations

Scope. One sport, one season, one venue, as set out in §5.4. The market-history window runs from late
April to mid-June 2026, a single stretch of the tennis calendar covering one surface transition; seasonal and
tournament-tier effects cannot be separated from venue effects in a sample of this shape.
    Model family. The absorption result is about our feature space, not about pre-match forecasting in
general. A model exploiting information we do not encode — intransitivity structure, injury and travel
intelligence, or in-play state — is untested here and is not addressed by our conclusion.
    Fee regime. Every market in the sample is fee-bearing, so there is no within-sample control for the effect
of the fee itself. The venue’s fee applies only to markets deployed on or after its activation date; we argue
from the deployment schedule of tennis markets that no market in our window predates it, but the catalog
carries no per-market fee field with which to verify this directly. The venue revised the sports fee schedule
after our window closed; §4.5 reports the grid at both rates and the conclusion is the same under each, but
returns remain reported primarily gross, because gross is the quantity no tariff revision can move.
    Capacity is not modelled. The grid takes the quoted ask as executable without reference to size: depth
and order-size columns are not loaded by the accounting script at all. The depth-notional bound quoted for
the maker branch in §4.5 comes from a separate pass over the book, not from that script, and constrains
nothing in the grid. Every return in §4.5 is therefore a per-unit quantity that assumes a fill at the top of book,
and no statement about how much could have been traded follows from it.
    Paper trading. No capital was deployed. The return grid assumes fills at the quoted executable price
with no queue position, no partial fills, and no price impact. This bears most heavily on the maker branch,



                                                       30
where the entire apparent advantage lies in a fill that we assume rather than observe, and which cannot be
separated from adverse selection without order-flow data.
    Terminal accounting. Positions are held to resolution and sized flat. The grid therefore tests thirty
specific strategies of that form. Early exit, hedging, and any sizing rule responsive to edge or price are
untested, and a negative result for hold-to-resolution flat staking does not extend to them.
    Power. The interval half-widths in the return grid are roughly seven percentage points in the largest cells
and thirteen in the smallest. A true return of five percent — which would be a substantial edge — would not
be distinguishable from zero in most cells. The correct reading is that no profitable strategy was detected,
not that none exists. The regression evidence is better powered than the grid, and the negative conclusion
leans on it accordingly.
    Multiple comparisons. The grid reports thirty cells and the horse-race five horizons for each of two
model versions. We report the aggregate rather than selecting cells, and no multiplicity correction is applied.
The direction of the resulting bias is conservative for our purposes: uncorrected testing makes spurious
positive findings more likely, and we report none.
    The clean rebuild did not trade. V4 exists to answer the objection that the calibration gap reflects one
badly built model. It was evaluated offline on held-out eras, on 979 matches. Its training partition ends in
December 2023 while the evaluation sample is from 2026, so the comparison is between a market pricing
the current season and a model whose parameters are two and a half years stale; this is a property of the
split policy that buys the temporal separation, and it works against the rebuild. Its prediction records identify
a match only by a row pointer into the training ledger. Resolving that pointer against the recovered ledger
and matching on player pair and date yields the 486-match comparison of §4.2, on which the winner check
disagrees once in the 558 rows where it applies (§4.2), a rate of outcome disagreement rather than of false
matching. Three limits attach to it. Its predictions were computed offline rather than written to a timestamped
log, so the prospective immunity of C1 does not extend to them, and the horizon results treat the forecast as
available at every horizon — an assumption in the model’s favour. The joined sample is drawn from the lower
tour, so the comparison speaks to WTA 125 and Challenger markets rather than the main tour, though it is the
more liquid rather than the less liquid part of our data. And thirty-six markets are claimed by two ledger rows
each. These are not competing matches: on inspection thirty-four of the thirty-six pairs carry the same players
and the same winner, entered twice from different feeds with the name order transliterated differently and
the tournament named slightly differently, and the remaining two are the same on manual reading. Keeping
one row from each pair would raise the sample to 522. We keep the smaller sample because the choice of
row is not innocuous, for a reason that is itself a limitation of the rebuild: the two rows of a duplicated pair
carry V4 probabilities differing by a median of 0.18 and by as much as 0.70, so a model asked twice about
one match, from feature rows assembled by two sources, answers differently. That sensitivity is measured
without any market quantity and bounds how much weight the rebuild can carry as a control.
    A defect in the live pipeline. One ensemble’s later scans emit probabilities outside the unit interval: eight
V3 markets carry a last-scan ensemble value between 1.45 and 1.83. The quantity the analyses consume —
the first scan on each market — is unaffected. For those same eight markets the first-scan value lies between
0.45 and 0.93, and the reported calibration, tercile and regression samples contain no out-of-range values.
The defect is disclosed because it is a property of the live system whose forecasts this paper evaluates.
    Tier-level calibration. Tour labels are missing for roughly two thirds of the catalog, so a zonal cali-
bration comparison across ATP and WTA is not available from the prospective record and would require a
retrospective join we have deliberately avoided.
    Reproducibility of three upstream artifacts. The exact match-selection routine behind the originally
reported shadow sample, the training tables for the live ensembles, and V3’s own shadow_log file are not


                                                       31
preserved in the archive — the last is absent from the working tree, from version control and from both
archives, so its two counts in §3.3 are carried from a dated census rather than recomputed, while V2’s were
recovered from version control and match that census row for row; we therefore report model calibration on
the reconstruction that is reproducible from the retained files, and the pre-match construction of the training
features is established from source code rather than from a rerun. This is a limitation of the archive, not of
the prospective protocol: the shadow log itself, which is what makes the live results immune to look-ahead,
is intact.
     Prices and probabilities. Throughout we treat the tracked-side mid as the market’s probability. This
identification is standard in the calibration literature but is not innocuous in general; where market prices
reflect heterogeneous beliefs and trading frictions, the price need not equal any participant’s probability.3




Statements

Data and code availability. Market-side observations — order book, catalog and resolution outcomes —
were collected from Polymarket’s public Gamma and CLOB endpoints, and the shadow prediction logs are
our own measurements. The historical match record behind the ensembles derives from Jeff Sackmann’s open
tennis databases, supplemented by public ESPN result feeds, by TennisExplorer listings for Challenger and
qualifying events. Bookmaker closing lines from the public tennis-data record are used only in §4.6 and only
on the 4% of markets they cover. A replication package containing the analysis code, the derived tables behind
every figure and table reported here, and the provenance record listing each object’s source artefact, sample
size and checked assertion, together with the verification reports behind each revision pass, is available from
the author on request and will be deposited in a public repository on publication. Material redistributed
from the Sackmann databases is released under the same Creative Commons Attribution-NonCommercial-
ShareAlike 4.0 licence that governs the originals; for sources whose terms do not permit redistribution we
release the collection code rather than the collected pages.
    Declaration of competing interest. The author declares no competing financial interest. No position
was taken on any market analysed and no capital was deployed at any point during the study window: every
return reported here is counterfactual, computed from logged prices under the accounting rules of §4.5.
    Funding. This research received no specific grant from any funding agency in the public, commercial,
or not-for-profit sectors.
    Declaration of generative AI and AI-assisted technologies in the manuscript preparation process.
During the preparation of this work the author used Claude (Anthropic) — Claude Opus 4.6, 4.7 and 4.8,
Claude Fable 5 and Claude Opus 5, between April and September 2026 — in order to draft and edit the
English text, organize the manuscript, support the literature search, and produce critical reviews of successive
drafts. The research design, the choice of specifications and tests, the decisions on which findings to report
or withdraw, and the conclusions are the author’s own. After using this tool the author reviewed and edited
the content as needed and takes full responsibility for the content of the published article.

References

Angelini, G., & De Angelis, L. (2019). Eﬀiciency of online football betting markets. International Journal
of Forecasting, 35(2), 712–721.
   3
       Manski (2006).



                                                      32
    Berg, J. E., Nelson, F. D., & Rietz, T. A. (2008). Prediction market accuracy in the long run. International
Journal of Forecasting, 24(2), 285–300.
    Cameron, A. C., Gelbach, J. B., & Miller, D. L. (2011). Robust inference with multiway clustering.
Journal of Business & Economic Statistics, 29(2), 238–249.
    Clegg, L., & Cartlidge, J. (2025). Intransitive player dominance and market ineﬀiciency in tennis fore-
casting: A graph neural network approach. arXiv:2510.20454.
    Clinton, J. D., & Huang, T. (2025). Prediction Markets? The Accuracy and Eﬀiciency of $2.4 Billion in
the 2024 Presidential Election. SocArXiv d5yx2.
    Dixon, M. J., & Coles, S. G. (1997). Modelling association football scores and ineﬀiciencies in the
football betting market. Journal of the Royal Statistical Society: Series C, 46(2), 265–280.
    Dubach, P. D. (2026). The anatomy of a decentralized prediction market: Microstructure evidence from
the Polymarket order book. arXiv:2604.24366.
    Forsythe, R., Nelson, F., Neumann, G. R., & Wright, J. (1992). Anatomy of an experimental political
stock market. American Economic Review, 82(5), 1142–1161.
    Glosten, L. R., & Milgrom, P. R. (1985). Bid, ask, and transaction prices in a specialist market with
heterogeneously informed traders. Journal of Financial Economics, 14(1), 71–100.
    Hubáček, O., Šourek, G., & Železný, F. (2019). Exploiting sports-betting market using machine learning.
International Journal of Forecasting, 35(2), 783–796.
    Hubáček, O., & Šír, G. (2023). Beating the market with a bad predictive model. International Journal
of Forecasting, 39(2), 691–719.
    Kaunitz, L., Zhong, S., & Kreiner, J. (2017). Beating the bookies with their own numbers.
arXiv:1710.02824.
    Kovalchik, S. A. (2016). Searching for the GOAT of tennis win prediction. Journal of Quantitative
Analysis in Sports, 12(3), 127–138.
    Kull, M., Silva Filho, T., & Flach, P. (2017). Beta calibration: A well-founded and easily implemented
improvement on logistic calibration for binary classifiers. In Proceedings of the 20th International Confer-
ence on Artificial Intelligence and Statistics (PMLR 54, pp. 623–631).
    Le, N. A. (2026). Decomposing crowd wisdom: Domain-specific calibration dynamics in prediction
markets. arXiv:2602.19520.
    Manski, C. F. (2006). Interpreting the predictions of prediction markets. Economics Letters, 91(3),
425–429.
    Platt, J. C. (1999). Probabilistic outputs for support vector machines and comparisons to regularized
likelihood methods. In A. J. Smola, P. Bartlett, B. Schölkopf, & D. Schuurmans (Eds.), Advances in large
margin classifiers (pp. 61–74). MIT Press.
    Reichenbach, F., & Walther, M. (2025). Exploring decentralized prediction markets: Accuracy, skill,
and bias on Polymarket. SSRN Working Paper 5910522.
    Rohanifar, Y., Ahmed, S. I., & Sultana, S. (2026). Prediction laundering: The illusion of neutrality,
transparency, and governance in Polymarket. arXiv:2602.05181.
    Sackmann, J. (2026). Tennis databases: ATP and WTA results, rankings, and statistics [Data set].
GitHub. https://github.com/JeffSackmann. Licensed CC BY-NC-SA 4.0.
    Shin, H. S. (1993). Measuring the incidence of insider trading in a market for state-contingent claims.
The Economic Journal, 103(420), 1141–1153.
    Sirolly, A., Ma, H., Kanoria, Y., & Sethi, R. (2025). Network-based detection of wash trading. SSRN
Working Paper 5714122.




                                                      33
    Spann, M., & Skiera, B. (2009). Sports forecasting: a comparison of the forecast accuracy of prediction
markets, betting odds and tipsters. Journal of Forecasting, 28(1), 55–72.
    Spiegelhalter, D. J. (1986). Probabilistic prediction in patient management and clinical trials. Statistics
in Medicine, 5(5), 421–433.
    Tsang, K. P., & Yang, Z. (2026). The anatomy of a blockchain prediction market: Polymarket in the 2024
U.S. presidential election. arXiv:2603.03136.
    Vedova, J. (2026). Who profits from prediction markets? Execution, not information. SSRN Working
Paper 6191618.
    Walsh, C., & Joshi, A. (2024). Machine learning for sports betting: Should model selection be based on
accuracy or calibration? Machine Learning with Applications. arXiv:2303.06021.
    Wilkens, S. (2021). Sports prediction and betting models in the machine learning age: The case of tennis.
Journal of Sports Analytics, 7, 99–117.
    Wolfers, J., & Zitzewitz, E. (2004). Prediction markets. Journal of Economic Perspectives, 18(2), 107–
126.
    Yang, J., Cheng, G., & Zou, H. (2026). Arbitrage analysis in Polymarket NBA markets. arXiv:2605.00864.




                                                     34
