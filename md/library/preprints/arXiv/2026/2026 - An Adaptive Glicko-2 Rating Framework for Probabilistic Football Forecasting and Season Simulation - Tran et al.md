<!-- source: library/preprints/arXiv/2026/2026 - An Adaptive Glicko-2 Rating Framework for Probabilistic Football Forecasting and Season Simulation - Tran et al.pdf -->
<!-- item: https://arxiv.org/abs/2607.01722 -->
<!-- authors: Nam Anh Tran, Bich Van Nguyen -->
<!-- machine conversion from the stored PDF via pdftotext, 2026-12-26; equations, tables and figures are NOT preserved - consult the PDF for those -->

# An Adaptive Glicko-2 Rating Framework for Probabilistic Football Forecasting and Season Simulation

                                                  An Adaptive Glicko-2 Rating Framework for
                                                  Probabilistic Football Forecasting and Season
                                                                   Simulation


                                                                                  December 22, 2026
arXiv:2607.01722v3 [stat.AP] 20 Dec 2026




                                                                     Nam Anh Tran1 and Bich Van Nguyen1,∗

                                           1 Institute for Artificial Intelligence, University of Engineering and Technology, Vietnam Na-

                                           tional University, 144 Xuan Thuy Street, Hanoi, Vietnam.
                                           ∗ Corresponding author: Bich Van Nguyen, nbvan@vnu.edu.vn.


                                                                                        Abstract
                                                    Does a football rating learn more from a result when it also accounts for the winning
                                                margin and the balance of shots? We weight completed matches in the Glicko-2 update
                                                and convert the pre-match rating contrast to probabilities of home win, draw and away
                                                win. We select the update using earlier English Premier League seasons and evaluate it on
                                                1,140 subsequent matches from 2013/14 to 2015/16. Its three-class Brier score was 0.5891,
                                                compared with 0.5928 for a result-only update (paired difference −0.0037, 95% block interval
                                                [−0.0058, −0.0018]), 0.5909 for a Kalman rating model and 0.5800 for Bet365. The weighted
                                                model underpredicted away wins by 4.61 percentage points. With team strengths fixed
                                                at halfway, season simulations identified three, four and four of the eventual top four in
                                                successive seasons. Weighting improved the pooled score in this historical cohort. The
                                                remaining bias for away wins and the lower losses of the bookmaker limit the forecasting
                                                claims supported by these results.

                                           Keywords     Glicko-2, football forecasting, ordered logit, probabilistic calibration, season sim-
                                           ulation.


                                           1    Introduction
                                           A rating estimated on Saturday can inform the forecast for a team’s next fixture. A season
                                           forecast made on Saturday faces a different constraint: every remaining result is still unknown.
                                           To use the same rating system for both tasks, one must specify when the rating changes, how a
                                           rating difference translates into a draw probability, and which information is available at each
                                           forecast origin.
                                              Glicko-2 provides a starting point. It carries forward a team rating, an estimate of its un-
                                           certainty and a volatility parameter that governs changes in that uncertainty (Glickman 1999,
                                           2022). A football scoreline also contains evidence beyond the match result. A 1–0 win and a
                                           4–0 win earn the same league points, but their margins can support different revisions to team
                                           strength. Shots provide another measure of how the result was achieved. Neither the scoreline

                                                                                             1

nor the shot counts are known before kick-off. Treating them only as evidence for later forecasts
allows their value to be tested against a result-only update.
   Our modification gives each completed fixture an observation weight. Goal margin sets its
magnitude and shot balance indicates whether play supported the result. The same weight
enters both the residual that moves team strength and the information term that updates its
uncertainty. We test these choices separately and together, using the same ordinal probability
link and match dates for each rating variant. The original thesis examined these seasons using
a different margin rule and two distinct forecasting targets. The appendix documents that
analysis, and the new comparison tests the original margin rule separately. We address two
research questions.

RQ1. How do the football-specific updates change the accuracy and calibration of one-match-
     ahead probabilities relative to a result-only Glicko-2 update, and how do those probabil-
     ities compare with a recent dynamic rating model and the betting market on the same
     fixtures?

RQ2. How closely do simulations from different points in a season recover final points, ranks
     and top-four membership in each of the three test seasons?


2    Related work
Hvattum and Arntzen (2010) used Elo rating differences in an ordered logit and examined
the information in goal margins. Shelopugin and Sirotkin (2023) adapted Glicko-2 to football
by including draw propensity, home advantage and transitions between leagues. Their work
also increased rating deviation at season boundaries. Those mechanisms therefore have direct
precedents. A distinct approach estimates offensive and defensive strengths to generate scorelines
and then obtains the result probabilities by summation (Dixon and Coles 1997; Macrì-Demartino
et al. 2026). Table 1 identifies which comparisons the published results support.
   These studies establish approaches to both match forecasts and probabilistic standings. They
leave open a narrower comparison: whether post-match evidence improves the next forecast
when the baseline, extensions and market are scored on identical fixtures. A difference in
proper scores alone also leaves open which event probabilities are systematically too high or too
low. Following work on forecast diagnostics (Dimitriadis et al. 2024), we compare the forecast
probabilities of each outcome with its observed frequency.
   In the terminology of stream learning, models can adapt their estimated parameters and can
also evolve the structure of the predictor (Leite et al. 2020). Here dynamic describes time-varying
team strengths, adaptive describes the update of estimated strengths and uncertainties when
evidence arrives, and evolving refers to the team population and competitive environment. The
model structure and tuned coefficients are fixed during testing. A season boundary is observable
in advance and allows a specified rise in uncertainty without requiring the algorithm to infer the
timing or cause of a transfer or coaching change.


3    Rating and forecasting method
For each team the state is its rating, rating deviation (RD) and volatility. Table 2 defines the
symbols. The state carries across fixtures and seasons, including a returning team’s spell outside
the league. A team entering the archive receives the same prior as every other new team. Each
match date is one information cutoff. Both opponents’ updates use their pre-match states, and
forecasts for the entire date are issued before any results from that date enter the model. No
team plays twice on the same date in these data.


                                                2

Table 1: Selected football forecasting studies and the limits of comparison with an English Premier
League (EPL) replay. RPS denotes the ranked probability score.

Ref.          Dataset used            Models used           Findings                     Limitations
no.
1             European and            Modified Glicko-2, Modified Glicko-2               Their pooled test spans
              South American          goal-based boosting reduced the authors’ test      many leagues and uses
              club fixtures                                loss relative to their        a different draw model.
                                                           original Glicko-2.
2             EPL and North           Simplified Kalman In the EPL, a simpler            Their comparison uses
              American sports         filters, including a gradient update had           match results and does
                                      Davidson model for predictive loss close to        not test shot-based
                                      draws                that of the                   updates.
                                                           variance-tracking filter.
3             2023 Soccer             Nearest neighbours, Market RPS was 0.2063,        The prospective
              Prediction              neural networks,     nearest-neighbour RPS        challenge covered 43
              Challenge, 714          ordinal forests      0.2117.                      leagues over a short
              evaluated fixtures                                                        calendar interval.
4             EPL, Bundesliga         Bayesian dynamic      The best weighted model The published scores
              and La Liga,            goal models           had EPL RPS 0.177 and refer to later seasons
              2020/21–2024/25                               0.204 in the last halves of and specific forecast
                                                            2023/24 and 2024/25,        horizons.
                                                            respectively.
5             Five European           Bivariate Poisson     A model fitted within the The forecasts concern
              leagues,                season simulation     season gave rank            hypothetical
              2016/17–2018/19                               forecasts comparable to     interruptions and use a
                                                            more data-intensive         scoreline model.
                                                            alternatives.
Study references. 1 Shelopugin and Sirotkin (2023). 2 Szczecinski and Tihon (2023). 3 Berrar et al. (2024).
4 Macrì-Demartino et al. (2026). 5 Van Eetvelde et al. (2023).




                                   Table 2: Notation for forecasting and updating.

    Symbol                          Meaning and scale
    Ri , RDi , σi                   Team i’s rating, uncertainty in rating points, and internal-scale volatility.
    C, µi , ϕi                      Scale 173.7178, internal rating (Ri − 1500)/C, internal deviation RDi /C.
    H, Ei , si                      Global home offset in rating points, directional expected score, observed
                                    score (win 1, draw 1/2, loss 0).
    m, D, w                         Home goal margin, signed shot dominance in [−1, 1], and post-match up-
                                    date weight.
    α, κ, q                         Margin weight coefficient, dominance coefficient, and scheduled RD incre-
                                    ment in rating points.
    vi , Ui , ∆i , τ                Information variance, weighted residual, estimated improvement, and
                                    volatility constraint.
    x, z, b, θ1 , θ2                Home expected-score logit, ordered-logit predictor, slope and ordered cut-
                                    points.
    pA , pD , pH                    Probabilities of away win, draw and home win.




                                                           3

3.1   Pre-match rating contrast and the three outcomes
Let h host a, L(x) = (1 + e−x )−1 and g(ϕ) = (1 + 3ϕ2 /π 2 )−1/2 . The adjusted difference in rating
points is d = Rh + H − Ra . The expected scores for the two directional Glicko updates are

                          Eh = L{g(ϕa )d/C},                Ea = L{−g(ϕh )d/C}.                             (1)

A home offset of 55 raises the home rating by 55 points for this calculation only. The two expec-
tations can differ from exact complements because each uses its opponent’s RD. For forecasting
we consistently take the home perspective, x = log[Eh /(1 − Eh )] and z = bx. For ordered
outcomes away win, draw and home win,

             pA = L(θ1 − z),        pD = L(θ2 − z) − L(θ1 − z),              pH = 1 − L(θ2 − z).            (2)

The positive slope and ordered cutpoints make pH increase with the contrast and keep pD
nonnegative. The cutpoints allow a home tendency even when H = 0. Eh is a rating predictor.
The fitted outcome distribution has its own expected score pH + pD /2, which can differ from
Eh . The link is estimated from historical forecast–outcome pairs and its calibration is evaluated
on later matches.

3.2   Evidence from a completed fixture
Write m = Gh − Ga for the observed goal difference. For a pair of home and away shot counts
define ds (u, v) = (u − v)/(u + v), taking zero if either count is missing or their total is zero.
With shots (Sh , Sa ) and shots on target (Th , Ta ), set

                                   D = 21 [ds (Sh , Sa ) + ds (Th , Ta )],                                  (3)
                                  wm = 1 + α log{1 + max(0, |m| − 1)},                                      (4)
                                   w = wm max{0.1, 1 + κ sign(m)D}.                                         (5)

This rule leaves the observed score categorical and changes how much evidence the fixture
contributes. For a one-goal home win wm = 1. For a three-goal win with α = 0.5, wm =
1 + 0.5 log 3 ≃ 1.549. When the combined shot index favours the losing team, the dominance
multiplier is below one for κ > 0. Drawn fixtures have w = 1 whatever their shot counts. Both
shot variables become available after the match and first affect predictions on a subsequent date.
   For each team i and opponent j, we multiply the information and residual terms of the
single-fixture Glicko-2 update (Glickman 2022) by the same observation weight,

         vi−1 = w g(ϕj )2 Ei (1 − Ei ),             Ui = w g(ϕj )(si − Ei ),                 ∆i = vi Ui .   (6)

Here sa = 1 − sh . Compute σi′ = exp(u/2) by finding the root of the standard Glicko-2 volatility
equation with ai = log σi2 ,

                                       eu (∆2i − ϕ2i − vi − eu ) u − ai
                                  0=                            −       .                                   (7)
                                           2(ϕ2i + vi + eu )2      τ2

We use Glickman’s bracketed iteration (tolerance 10−6 ), τ = 0.5, and then update
                             [︂                             ]︂−1
                    (ϕ′i )2 = (ϕ2i + (σi′ )2 )−1 + vi−1            ,   µ′i = µi + (ϕ′i )2 Ui .              (8)

Setting w = 1 recovers the ordinary single-opponent update. The baseline uses this update at
each team appearance, an adaptation of the usual multi-game rating-period convention.



                                                        4

Scheduled changes in uncertainty. The first appearance in the archive starts at
(R, RD, σ) = (1500, 350, 0.06). An established team’s first appearance of a new season
and its first match on or after 1 February of that season each trigger RD ← min(350, RD + q)
before prediction. These calendar markers proxy a summer and a mid-season transition. They
make no assumptions about which players transferred. The increments in rating and volatility
at those markers are both zero. A larger RD permits a larger update from subsequent evidence
and can attenuate an opponent’s pre-match contrast through g. Ordinary inactive days carry
the state forward; elapsed days alone add no variance. The variance increment (σi′ )2 enters once
per played fixture.

      1. At the start of a match date. Carry ratings forward, initialize entrants and apply any
      scheduled RD increment. Save the resulting team states.
      2. Issue forecasts. For every fixture that day, compute d, Eh , z and the three probabilities
      from the saved states. Record all forecasts before reading the day’s results.
      3. After the date’s matches. Read goals and shots, compute w and update both opponents
      from their respective pre-match states. Update the points table.
      4. At a season cutoff. Copy the post-date states and points table, forecast the remaining
      pairings from this copy and sample final standings. Resume the match-level analysis at the
      next date.

 Fig. 1 Daily match forecasting, rating updates and the season simulation at a completed-date cutoff

   Fig. 1 shows the information available at each step. The match forecast uses team states
learned from earlier results and, when enabled, earlier shots, together with the home and away
identities. Starting from the points at the cutoff, the season simulator samples each remaining
fixture from its three frozen outcome probabilities. The supplementary fixture file also records
the eventual goals for auditing. We use the realized results to score the completed season
forecasts.


4     Data and evaluation design
4.1    Data and chronological split
Table 3 gives the split by season. The eight English Premier League seasons from 2008/09 to
2015/16 contribute 380 fixtures each (20 clubs playing every other club home and away). We
retain this historical window to examine the same competition and period as the original analysis
and to use a consistent set of results, shot fields and pre-match bookmaker prices. It does not
sample recent playing conditions. We use the Football-Data English top-division (E0) season
files (Football-Data n.d.). Fixtures are identified by season, date and teams. Full-time home
and away goals determine the target. The match-statistics fields are HS, AS, HST and AST. We
checked the uniqueness of home–away pairings and agreement between goals and the recorded
result in every season.

Table 3: Chronological roles of the 3,040 fixtures. The last two development stages together supply
1,520 matches for the final ordered-logit refit.

          Stage              Seasons             Matches    Use in Glicko forecasts
          Warm-up            2008/09                  380   Initialize and update team states
          Estimation         2009/10–2010/11          760   Fit the link for each candidate
          Validation         2011/12–2012/13          760   Select the configuration
          Final evaluation   2013/14–2015/16        1,140   Score locked models by date




                                                   5

4.2   Selection, comparators and market information
The grid is the Cartesian product of H ∈ {0, 55}, α, κ ∈ {0, 0.5} and q ∈ {0, 50}. Each of the 16
candidates generates its own historical rating trajectory. We fit its ordinal slope b and cutpoints
θ1 = c − u, θ2 = c + u on the estimation seasons by minimizing mean three-outcome negative log
likelihood. The bounded L-BFGS-B fit starts from (b, c, u) = (1, −0.2, 0.5) with bounds [0.05, 5],
[−5, 5] and [0.05, 4], respectively. Each candidate’s link then stays fixed as its ratings advance
through validation. We select the lowest mean validation RPS, breaking an exact tie by the first
grid entry in ascending lexicographic order (H, α, κ, q). This finite search measures the effect of
these settings and offers no claim of global optimality.
   For final scoring we refit the link of the selected configuration, baseline and four single-
component variants on 2009/10–2012/13 with their own chronological predictors. We lock all
coefficients before 2013/14. Results from a test date update only the states used at later dates.
The 2013/14–2015/16 outcomes enter neither the new grid selection nor coefficient fitting. These
seasons had been examined in the earlier manuscript, so this is a retrospective reanalysis, not
a prospectively untouched validation sample. The baseline has (H, α, κ, q) = (0, 0, 0, 0) with
the same probability link and rating clock. Single-component variants turn on exactly one grid
coordinate.
   The contemporary rating comparator is our implementation of the diagonal-variance simpli-
fied Kalman filter with a Davidson draw model (vSKF–Davidson) (Szczecinski and Tihon 2023).
It assigns relative weights (ez , λ, e−z ) to home, draw and away, where z is the home-minus-away
skill difference plus a home offset. Outcome counts in the first three seasons give the offset
1                                                       √
2 log(nH /nA ) = 0.3137 and draw weight λ = nD / nH nA = 0.7634. New clubs start at zero
skill. The prior variance and additive variance growth per calendar day minimize validation log
loss over {0.04, 0.16, 0.64, 2.56} × {0, 0.0001, 0.0004, 0.0016}, selecting (0.04, 0.0001) in natural-
exponent units. Daily forecasts precede the simultaneous updates. This comparator uses only
historical results and the venue. Its tuning criterion is likelihood, whereas the Glicko grid is
selected by RPS.
   The market comparator uses Bet365 decimal odds oH , oD , oA (B365H, B365D, B365A). The
archive identifies these historical columns as pre-closing snapshots. Their timestamps and the
                                                                                          −1 ∑︁ −1
first prices offered are unavailable. We remove the overround proportionally, pM    k = ok /    j oj .
This benchmark represents one bookmaker. Its prices can incorporate information arriving
after our daily rating snapshot. Odds are used solely to score this comparator. They enter no
candidate features, tuning criterion, link fit or simulation. All comparisons use the same dated
fixtures.

4.3   Scoring, paired uncertainty and calibration
For one match let (A, D, H) be the ordered categories, yk their one-hot observations, and Fj , Yj
the forecast and observed cumulative sums through category j. The mean of each match loss
over the stated test set gives

                     ∑︂                                                   2
                                                                         ∑︂
              BS =       (pk − yk )2 ,   LL = − log pobs ,    RPS = 12        (Fj − Yj )2 .       (9)
                     k                                                   j=1

The bar averages over fixtures only. BS is the sum over all three classes (range 0 to 2), LL uses
natural logs, and RPS divides by the two cumulative thresholds. These proper scoring rules
reward accurate probability distributions in expectation (Gneiting and Raftery 2007). All three
evaluate the same forecast vectors, with smaller losses preferred. The historical appendix defines
the separate scalar expected-score error.
  For paired uncertainty we subtract each comparator’s loss from the selected model’s loss on
the same fixture. The comparators for these intervals are the baseline, vSKF–Davidson and

                                                  6

Bet365. Within each test season we form Monday-based calendar weeks and draw circular
blocks of four consecutive weeks, with replacement, until we have the original number of weeks
(truncating the last block). We pool the matched losses of the sampled fixtures and repeat 2,000
times with seed 19102026, using the same blocks for all comparisons. Percentiles 2.5 and 97.5
give pointwise 95% intervals conditional on the fitted models and these seasons. Within-block
clustering captures part of the schedule dependence. Variation from changing the development
sample or league is outside the scope of these intervals.
   For each outcome separately, we compare its mean probability with its empirical frequency.
We also group predicted probabilities into five fixed bins of width 0.2 and compute ECEk =
  j (nj /N )|p̄kj − ȳkj | over nonempty bins. The supplement reports bin counts, means and fre-
∑︁

quencies. Sparse bins, particularly for draws, limit resolution. These diagnostics can reveal
errors that cancel in a pooled proper score.

Computational implementation. All numerical estimates in the reanalysis were calculated
by the supplied programs from the archived match records.

4.4   Forecasting the unfinished season
For each test season we stop at the last complete calendar date with at most 100, 190 or 280
completed fixtures, corresponding approximately to rounds 10, 19 and 28. For example, if the
next date would take the count from 276 to 283, the last eligible origin has 276 matches. The
counts accommodate postponements and games in hand. At each cutoff we copy the points and
team states. The known double round robin specifies every remaining home–away pairing. Its
order has no effect under the fixed-state assumption.
   For each remaining fixture the frozen states give one probability vector from Eq. (2). We
independently sample each fixture within each of 20,000 simulated season completions per origin
and allocate 3/1/0 league points. The simulation holds ratings, deviations and volatilities fixed
throughout each path. Future goals, shot counts and model parameters are not sampled. Exact
conditional mean final points equal current points plus the sum of 3pwin + pD over the remaining
fixtures. We use this analytic mean for point errors, avoiding Monte Carlo noise in that summary.
   Within each simulated standings table, order teams by points and select a uniformly random
order within every equal-points group. This approximation matters near qualification boundaries
because the model generates no goal differences. We rank the forecasts by increasing mean
simulated rank across paths, with alphabetical order as a deterministic fallback for exact ties in
the means. Observed ranks use actual points, goal difference and goals scored, which together
distinguish all clubs in every test season. We cross-checked the resulting 60 team–season point
totals and positions against the Premier League’s historical tables (Premier League 2025). For
top-four recovery we intersect the first four clubs in the forecast ranking with the first four of
the actual table and divide by four. The supplement also gives each club’s pathwise
                                                                               √       probability
of finishing in the top four. Its simulation standard error is at most 1/(2 20000) ≃ 0.0036
conditional on the fitted probabilities. This bound measures Monte Carlo error only.
   A simple standings benchmark projects each club’s current points per game to 38 games and
ranks this pace, breaking ties by goal difference and goals scored per game, then club name.
Against the final table, we compute mean absolute error (MAE) and root mean squared error
(RMSE) of points across 20 clubs, MAE of the 20 forecast positions, Spearman rank correlation
ρ, and the number of top-four clubs recovered. Current points contribute to both methods, so
the benchmark helps distinguish information already in the table from information added by
the rating forecasts.




                                                7

5     Results and discussion
5.1   RQ1. Match forecasts on identical fixtures
The lowest validation RPS was 0.200752, compared with 0.202635 for the result-only baseline. It
selected (H, α, κ, q) = (0, 0.5, 0.5, 0), combining margin and dominance weights. After refitting,
its probability link had b = 0.757192, θ1 = −1.187371 and θ2 = 0.126389. For two equally
rated teams this gives approximately pH = 0.468, pD = 0.298 and pA = 0.234. The asymmetric
cutpoints capture an average venue effect despite the zero explicit offset.
Table 4: Pooled three-outcome losses on the same 1,140 test matches. Single-component variants differ
from the baseline only by the switch shown and their refitted link.

                      Model                                  BS         LL        RPS
                      Result-only Glicko-2            0.592791     0.998291   0.205528
                      Home offset only                0.592679     0.997928   0.205450
                      Goal margin only                0.590603     0.995133   0.204549
                      Shot dominance only             0.590818     0.995596   0.204579
                      Scheduled RD increase only      0.597238     1.004418   0.207589
                      Selected weighted update        0.589120     0.993091   0.203819
                      vSKF–Davidson                   0.590934     0.996645   0.204681
                      Bet365                          0.580006     0.978959   0.199523

   The combined update lowered Brier score by 0.003671, or 0.62% relative to the baseline
(Table 4). Among the single-component variants, margin yielded RPS 0.204549 and dominance
0.204579. The difference of 0.000029 gives little basis for ranking the two mechanisms. The
scheduled 50-point RD increase raised pooled RPS to 0.207589. Although this operation makes
ratings more responsive, these calendar markers do not identify which clubs actually changed.
The home shift made little difference once the cutpoints were fitted.
Table 5: Season-specific match forecasts, 380 fixtures per season. Differences and paired 95% block
intervals in the final column use selected minus baseline BS.

             Season      Model         BS       LL         RPS     ∆BS [95% interval]
             2013/14     Baseline   0.5631   0.9581       0.1999
                         Selected   0.5571   0.9494       0.1970   −0.0060 [−0.0084, −0.0034]
             2014/15     Baseline   0.5893   0.9935       0.2035
                         Selected   0.5867   0.9902       0.2024   −0.0025 [−0.0073, 0.0009]
             2015/16     Baseline   0.6260   1.0433       0.2132
                         Selected   0.6236   1.0397       0.2121   −0.0024 [−0.0064, 0.0014]

   The Brier difference favoured the selected update in all three seasons (Table 5). Only
the first season’s interval excluded zero. The pooled paired differences were −0.003671
[−0.005831, −0.001757] for BS, −0.005200 [−0.008358, −0.002309] for LL and −0.001709
[−0.002674, −0.000779] for RPS. The paired differences for each season and metric are supplied
as supplementary data.
   The selected model and vSKF–Davidson were close on these fixtures. Their pooled RPS differ-
ence (selected minus vSKF) was −0.000863, with a paired 95% interval of [−0.002598, 0.000833].
The interval spans gains for either model, and vSKF had a lower Brier score in 2013/14 (0.555729
versus 0.557059). Bet365 had the lowest pooled value for all three losses. The selected-minus-
market RPS difference was 0.004295 [0.001851, 0.006728], in the market’s favour. These inter-
vals condition on the fitted models, the three test seasons and the information available to each
forecast. The recent studies in Table 1 use different matches and horizons, which precludes
interpreting their published scores as paired differences.

                                                      8

Sensitivity to the original margin rule. To isolate a design choice, we replaced the base-
line’s observed home score by the thesis’s surprise-adjusted score (Anonymous 2026). For a draw
it is 1/2. For a decisive game it is

                                                      s˜︁h = E0 + tanh(0.5|m|/2)(sh − E0 ),                         s˜︁a = 1 − s˜︁h ,                  (10)

where E0 is the home team’s expected score at a neutral venue. We changed only the observed
score in the baseline update. The information and residual terms still used the directional
Glicko expectation. The update weight was one, H = q = 0, and the date batches, priors and
refitting procedure were those of the result-only baseline. Across the 1,140 test fixtures the
historical margin rule alone yielded BS 0.591671, LL 0.996500 and RPS 0.204839. It improved
all three baseline scores. Its RPS lay between the baseline’s 0.205528 and the new margin
weight’s 0.204549. This isolates the margin rule without reconstructing other undocumented
implementation choices of the original combined model.

5.2                        Where the probabilities miss

Table 6: Classwise calibration across test seasons. Entries are percentages. ECE is the five-bin expected
calibration error, in percentage points.

                                                                             Mean forecast                               ECE
                                          Outcome             Observed     Selected              Market    Baseline     Selected           Market
                                          Home win                 44.56         47.06            44.81        2.57            2.78          1.89
                                          Draw                     24.39         26.50            25.26        2.08            2.11          0.87
                                          Away win                 31.05         26.44            29.93        4.64            4.61          2.15

  Fig. 2 shows the direction of the errors within each probability range.

                                            Home win                                              Draw                                     Away win
                            1                                               1                                              1
      Observed frequency




                                                              40
                                                        263                                                                                       30
                                                                                                                                            186
                           0.5                  404                        0.5                                           0.5
                                          344                                                                                        467
                                                                                           964
                                     89                                                                                        457
                                                                                     176

                            0                                               0                                              0
                                 0                0.5                1           0                   0.5        1              0              0.5      1
                                                                                 Mean predicted probability

Fig. 2 Classwise reliability of the selected update across 1,140 test fixtures. Each marker represents one
nonempty bin of width 0.2, with the number of fixtures beside it. The dashed diagonal indicates equality
of the mean forecast and the observed frequency. Points above it indicate underprediction

   The selected model assigned away wins 26.44% on average, but away teams won 31.05% of
the fixtures. For away probabilities between 0.4 and 0.6, the mean forecast was 0.485 and the
observed frequency 0.565 across 186 matches. The cutpoints in Eq. (2) impose a ceiling on
the draw probability. Its maximum occurs at z = (θ1 + θ2 )/2 and equals tanh[(θ2 − θ1 )/4] =
0.3171 with the fitted values. This explains the empty draw bins above 0.4. Of the 1,140 draw
probabilities, 964 fell in the 0.2–0.4 bin. Table 6 shows that improvements in pooled scores
coexisted with persistent classwise errors.


                                                                                                 9

5.3   RQ2. Final points and league positions

Table 7: Frozen-rating season forecasts from each origin. The date is the last included match date. The
last column reports points MAE for the points-per-game pace benchmark.

           Season    Origin date   Played      Points         Rank        ρ   Top 4    Pace
                                             MAE RMSE         MAE               hits   MAE
           2013/14   2013-11-03       100     7.87     9.82     3.2   0.737     3/4    10.20
           2013/14   2013-12-29       190     5.54     6.48     2.7   0.832     3/4     5.60
           2013/14   2014-03-02       276     3.34     4.07     1.5   0.935     4/4     3.64
           2014/15   2014-11-03       100     5.41     6.29     2.1   0.895     3/4     9.33
           2014/15   2014-12-29       190     4.71     5.91     2.0   0.895     4/4     6.55
           2014/15   2015-03-07       279     3.53     4.63     1.5   0.931     3/4     4.46
           2015/16   2015-10-25       100     7.53     9.27     2.4   0.848     3/4     8.85
           2015/16   2015-12-30       190     6.07     7.46     2.1   0.866     4/4     6.75
           2015/16   2016-03-02       278     3.76     4.45     1.0   0.970     4/4     3.76

   At 190 matches, mean absolute point errors ranged from 4.71 to 6.07 per club and rank
correlations from 0.832 to 0.895 (Table 7). Top-four recovery at this origin was 3/4, 4/4 and
4/4, respectively. In 2013/14 the forecast placed Manchester United fourth and Liverpool sixth.
They finished seventh and second. Thus an apparently high top-four overlap can coexist with
substantial errors for an individual club. Frozen ratings had lower points MAE than the pace
projection at all nine origins, but the two were nearly tied late in 2015/16 (3.760 versus 3.765).
At the late 2014/15 cutoff the pace benchmark recovered all four qualifiers while the rating
forecast recovered three. The nine origins overlap within three seasons and cannot support an
independent nine-season uncertainty estimate.


6     Limitations and conclusion
Weighting a completed match by its goal margin and shot balance improved pooled forecast
scores over the result-only Glicko-2 update on these three historical Premier League seasons. The
size of the difference was small, both methods underpredicted away wins, and a single bookmaker
had lower losses. The schedule-based increase in uncertainty had little support in this window.
In the weighted update, RD measures the model’s internal uncertainty about strength. Because
the weight depends on the observed margin and shot balance, the interpretation of an RD-based
interval for true team strength would require a separate coverage study.
    The season forecasts condition on known points, a fixed schedule of pairings and frozen team
strengths. They omit injuries, lineups, dependence across future fixtures and the uncertainty in
fitted parameters. Random tie resolution can misstate qualification chances near equal points,
and the accumulated starting points help explain stronger rank correlations late in a season.
A scoreline model could reproduce the goal-difference rule. More recent seasons, other leagues
and forecasts logged before kickoff are needed to assess transportability. The retrospective
comparison supports the specified weighting rule in this cohort and leaves those external and
prospective tests open.

Code and data availability. The eight English Premier League season files and their field
definitions are publicly accessible from Football-Data (Football-Data n.d.). Online Resource 1
(avaiable at ESM_1) gives the source URLs and checksums and the commands to regenerate
the new match forecasts and season projections. The historical season summaries can also be
checked from the rounded club records. The original match-level forecast ledger and simulation
paths were unavailable.


                                                  10

Online Resource 1. Python code and data retrieval instructions, fixture probabilities, vali-
dation scores, paired comparison intervals, calibration bins, club-level season forecasts and the
archived gameweek-19 club summaries.


Appendix. Historical specification and reported results
The original study (Anonymous 2026) combined the English Premier League records in Math-
ien’s European Soccer Database with match statistics from Football-Data (thesis, Sects. 3.3–3.4).
The first season, 2008/09, supplied 380 warm-up fixtures. Four seasons, 2009/10–2012/13, sup-
plied 1,520 fixtures for configuration selection. The documented protocol reserved the next three
seasons, 2013/14–2015/16, for final testing (1,140 scheduled fixtures; Sects. 4.1.1 and 4.3.2). The
thesis archive provides neither the executable pipeline nor individual match predictions. The
figures below are transcribed historical results. The paired comparisons, uncertainty intervals
and calibration assessments in the main text use independently computed forecasts.

Two scoring tasks. The thesis (Sect. 2.11.1) defines the quantity it calls the Brier score as
MSEE = N −1 i (Ehome,i − Shome,i )2 , where the observed score is 1, 1/2 or 0 for a home win,
               ∑︁

draw or away win. This scalar forecast can be evaluated before fitting a draw model. Two
distributions assigning different probabilities to a draw can yield the same expected home score.
The separate three-outcome task selected configurations by RPS, breaking ties by log loss and
accuracy (thesis Sects. 4.1.4–4.1.5). For a probability vector the implied home score is pH +pD /2.
The ordered logit takes the rating’s expected score as input and estimates its own slope and
cutpoints. This fit does not impose equality between the input and the implied home score of
the output vector. For example, both (pH , pD , pA ) = (0.5, 0, 0.5) and (0, 1, 0) give an expected
home score of 1/2. On a drawn fixture their scalar errors are both zero, but their three-class
Brier losses are 1.5 and 0, respectively. The historical MSEE averages therefore cannot yield
three-outcome Brier scores.

Expectations in the historical update. The thesis describes two distinct expectations
(Sects. 3.6 and 3.13). For decisive results the neutral-venue expectation E0 anchors the margin-
adjusted observed score s˜︁h in Eq. (10). The integrated rating algorithm then uses Eij in both
the residual s˜︁ij − Eij and the information term Eij (1 − Eij ). With the draw model active, it
specifies Eij = pwin +pD /2 from the team’s perspective. With both stacking and the draw model
disabled, it uses the base Glicko expectation. The original fixture-level values are unavailable.
In the reanalysis the ordered logit supplies probabilities for forecasting, and each rating update
uses the directional Glicko expectation defined in Sect. 3.1.

Configuration selection. The historical search first compared rating cores, FIFA-based ini-
tialisation and global home advantage. It then tuned each extension and evaluated all subsets of
the retained extension settings. Later stages compared ridge and elastic-net logistic regressions
and boosted trees, added feature groups by forward selection, fitted an ordered logit and revis-
ited the stacking choices using RPS (thesis Sects. 4.3.3–4.3.4). The reported P ∗ used Glicko-2
with τ = 0.9, a logistic link, a 90-point home shift, surprise-adjusted margin of victory (λ = 0.5),
dominance weighting (κ = 0.5), seasonal rating retention of 0.95, an additive 15-point increase
in rating deviation and an ordered logit with at least 200 historical matches and L2 penalty
0.01 (thesis Sect. 5.3.1). The historical draw model clipped the input E to [10−12 , 1 − 10−12 ]
before taking log odds. At the start of a rating period it used only earlier periods to refit the
slope and cutpoints when the historical sample met the minimum size and contained all three
outcomes (Sect. 3.8). Stacking, team-specific home advantage and form were explicitly disabled.
The final configuration table omits the status of the FIFA prior. The original component grids


                                                11

included H ∈ {0, 20, 40, 60, 80, 90}, λ ∈ {0.3, 0.5, 0.7, 1, 1.5} and κ ∈ {0.1, 0.3, 0.5}. The isolated
shock grid paired retention {0.7, 0.8, 0.9} with RD boosts {15, 30, 50}. The final table records
retention 0.95. The extension from the isolated grid to that value is undocumented (Sects. 4.1.3
and 5.3.1).

Post-match evidence and transition dates. The original dominance index used the home
shares of possession, shots, shots on target and corners. For available channels c, it formed
D = c wc (sc − 1/2) and W = c wc . The winner’s share was 1/2 + sgn(S − 1/2)D/W . The
      ∑︁                           ∑︁

update weight was 1 inside [0.48, 0.52], and max(0.1, 1 + κ sgn(S −1/2)D) outside it. The second
expression uses the unnormalised D, so the individual channel weights matter even when their
ratios agree. Their values and the fallback for W = 0 are unavailable (thesis Sect. 3.12). The
shock rule shrank the rating toward the common centre of 1500, increased rating deviation
up to a cap and reset volatility to its initial value. The selected configuration omits that
initial value. The methods describe season starts and the mid-season transfer window, but the
selected configuration lists only seasonal parameters. A distinct winter trigger date and settings
cannot√︁be recovered (Sects. 3.7 and 5.3.1). Separately, the thesis gives an inactivity adjustment
ϕ∗ = ϕ2 + ∆t σ 2 before a rating period (Sect. 3.13). It describes a common snapshot for
forecasts within a period and a batch update at its end (Sect. 3.2).

Other historical variants. The FIFA prior set the first rating to 1500+γ(F̄i −73), where F̄i is
the mean FIFA overall rating of the club’s first starting lineup. The grid used γ ∈ {5, 15, 20} with
initial RD 300 or 350. The best isolated FIFA prior on the development set√︁had γ = 15 and initial
RD 300 (thesis Sect. 5.1.6). For form, the thesis defined r = (Sh − Eh )/ Eh (1 − Eh ) from the
base expectation before form adjustment. It updated fh′ = ρfh + (1 − ρ)r and fa′ = ρfa − (1 − ρ)r
and applied βR (fh − fa ) to the next pre-match rating gap. The grids were ρ ∈ {0.7, 0.8, 0.9}
and βR ∈ {20, 50, 80}. A cap is mentioned without its value. Both club-specific home variants
used the grid αH ∈ {0.05, 0.15, 0.25} and kR ∈ {15, 30, 50}. Writing hi for the deviation from
the league’s home offset, the random-walk variant added αH kR (Sh − Eh ) to hi . The regularized
variant first multiplied hi by 1 − αH and then added the same adjustment. Both reset hi to zero
at the season boundary (thesis Sects. 3.5, 3.10–3.11 and 4.1.3).
   The historical stackers fitted a scalar expected score using earlier rating periods. Inputs
included the base-score logit and rating deviations. Additional candidate groups described team
form, home advantage, squad, tactics and recent match statistics. The market branch added
the odds-implied expected score and its difference from the base score and used ridge or elastic-
net logistic regression. The branch without odds also tested gradient-boosted regression trees.
Before the minimum training history was reached, the stacker returned the base expected score.
During a rating period its coefficients stayed fixed (thesis Sect. 3.9).
   Table 8 gives the reported test losses for the earlier baseline, selected model and market
benchmark.
Table 8: Historical match forecasts on the 2013/14–2015/16 test seasons, transcribed from the thesis
(Anonymous 2026) (Sects. 4.2, 4.4 and 5.3.1). The MSE column evaluates a scalar home score. The other
two columns evaluate three-outcome probabilities.

              Historical forecast   Expected-score MSE    Three-class log loss      RPS
              Baseline                        0.165376               0.998488    0.206041
              P∗                              0.158688               0.992780    0.204079
              Market                          0.154339               0.979541    0.199623


  The baseline rating task used the Glicko-2 expected score. Its three-class values came from
the baseline coupled to the ordered logit (thesis Sects. 4.1.2, 4.2 and 4.4). The reported 4.04%


                                                  12

improvement is the relative reduction in expected-score MSE, from 0.165376 to 0.158688. Among
the independently tuned extensions, dominance gave the smallest three-class RPS, 0.205580,
compared with 0.206041 for the baseline. The aggregate records alone cannot establish sampling
uncertainty around those historical differences.
   The historical records included bookmaker odds. The thesis does not identify the bookmaker
series, market-quote time or margin-removal method used for its market benchmark. The re-
ported P ∗ forecast used no stacking or betting input. The documented selection exercise included
odds-assisted alternatives. The Bet365 fields and odds conversion specified for the new analysis
apply to that analysis alone.

Original dynamic season simulation. The thesis describes 10,000 trajectories per season
from gameweek 19, with ratings updated after each simulated round. It samples win/draw/loss
outcomes and does not fully specify the simulated goals, shot statistics or within-path tie pro-
cedure. Table 9 gives the reported summaries. Online Resource 1 includes the thesis’s rounded
forecasts and final outcomes for all 60 club–seasons in archive/round19_club_summaries.csv.
From these records we recovered all three seasons’ point MAE, point RMSE, rank MAE and
Spearman correlations at the published precision. The original observed tables give tied posi-
tions to teams equal on points (e.g., both Manchester clubs are listed as 4.5 in 2015/16). We also
identified the four clubs with the highest reported top-four probabilities each season and counted
their appearances in the official top four. The individual simulated paths are unavailable. For
rank MAE the historical calculation compares each club’s mean simulated rank directly with
its observed midrank. The new calculation orders clubs by their mean simulated ranks and
compares those integer positions with official final positions. The two rank errors therefore
summarize different quantities.

Table 9: Historical dynamic simulation at gameweek 19, as reported in the thesis (Anonymous 2026).
The final column is reconstructed from the four highest reported top-four probabilities and official top-
four membership.

           Season     Point MAE     Point RMSE      Rank MAE      Reported ρ    Top-four hits
           2013/14           5.74            6.54          2.30        0.8206             3/4
           2014/15           4.54            5.58          2.05        0.8826             4/4
           2015/16           6.20            7.37          2.01        0.8453             4/4




References
Nam Anh Tran (2026). Undergraduate thesis.

Berrar, D., Lopes, P., & Dubitzky, W. (2024). A data- and knowledge-driven framework for
  developing machine learning models to predict soccer match outcomes. Machine Learning,
  113, 8165–8204. https://doi.org/10.1007/s10994-024-06625-9.

Dimitriadis, T., Gneiting, T., Jordan, A. I., & Vogel, P. (2024). Evaluating probabilistic classi-
  fiers: The triptych. International Journal of Forecasting, 40, 1101–1122. https://doi.org/
  10.1016/j.ijforecast.2023.09.007.

Dixon, M. J., & Coles, S. G. (1997). Modelling association football scores and inefficiencies in the
  football betting market. Journal of the Royal Statistical Society: Series C (Applied Statistics),
  46, 265–280. https://doi.org/10.1111/1467-9876.00065.

Football-Data (n.d.). English football results, match statistics and odds, season files 2008/09–
  2015/16. Data archive, https://football-data.co.uk/englandm.php. Historical odds de-

                                                    13

  scriptions, https://football-data.co.uk/downloadm.php. Field definitions, https://
  football-data.co.uk/notes.txt.

Glickman, M. E. (1999). Parameter estimation in large dynamic paired comparison experiments.
  Journal of the Royal Statistical Society: Series C (Applied Statistics), 48, 377–394. https:
  //doi.org/10.1111/1467-9876.00159.

Glickman, M. E. (2022). Example of the Glicko-2 system. Technical note, March 22. https:
  //www.glicko.net/glicko/glicko2.pdf.

Gneiting, T., & Raftery, A. E. (2007). Strictly proper scoring rules, prediction, and estimation.
 Journal of the American Statistical Association, 102, 359–378. https://doi.org/10.1198/
 016214506000001437.

Hvattum, L. M., & Arntzen, H. (2010). Using ELO ratings for match result prediction in as-
  sociation football. International Journal of Forecasting, 26, 460–470. https://doi.org/10.
  1016/j.ijforecast.2009.10.002.

Leite, D., Škrjanc, I., & Gomide, F. (2020). An overview on evolving systems and
  learning from stream data. Evolving Systems, 11, 181–198. https://doi.org/10.1007/
  s12530-020-09334-5.

Macrì-Demartino, R., Egidi, L., & Torelli, N. (2026). Bayesian weighted discrete-time dynamic
 models for association football prediction. Journal of the Royal Statistical Society Series C:
 Applied Statistics, qlag032. https://doi.org/10.1093/jrsssc/qlag032.

Premier League (2025). Premier League Handbook 2025/26, historical Premier League tables,
  seasons 2013/14–2015/16. Official handbook, historical season tables.

Shelopugin, A., & Sirotkin, A. (2023). Ratings of European and South American football leagues
  based on Glicko-2 with modifications. arXiv preprint, 2310.11459. https://doi.org/10.
  48550/arXiv.2310.11459.

Szczecinski, L., & Tihon, R. (2023). Simplified Kalman filter for on-line rating: one-fits-all
  approach. Journal of Quantitative Analysis in Sports, 19, 295–315. https://doi.org/10.
  1515/jqas-2021-0061.

Van Eetvelde, H., Hvattum, L. M., & Ley, C. (2023). The Probabilistic Final Standing Calcu-
  lator: a fair stochastic tool to handle abruptly stopped football seasons. AStA Advances in
  Statistical Analysis, 107, 251–269. https://doi.org/10.1007/s10182-021-00416-6.




                                               14


