<!-- source: library/preprints/arXiv/2026/2026 - Model-estimation error and the reliability of model-derived player metrics evidence from soccer and basketball - Guan et al.pdf -->
<!-- item: https://arxiv.org/abs/2612.33974 -->
<!-- authors: Tianyu Guan, Yang Zhou, Haixu Wang -->
<!-- machine conversion from the stored PDF via pdftotext, 2026-12-22; equations, tables and figures are NOT preserved - consult the PDF for those -->

# Model-estimation error and the reliability of model-derived player metrics: evidence from soccer and basketball

                                               Model-estimation error and the reliability of
                                           model-derived player metrics: evidence from soccer and
                                                                 basketball
                                                                           Tianyu Guan∗
arXiv:2612.33974v1 [stat.AP] 21 Dec 2026




                                                      Department of Mathematics and Statistics, York University,
                                                       Toronto, Canada, and TY Sports Analytics Inc., Canada
                                                                                  Yang Zhou
                                                                        TY Sports Analytics Inc., Canada
                                                                       and Haixu Wang
                                                  Department of Mathematics and Statistics, University of Calgary,
                                                                       Calgary, Canada



                                                                                          Abstract

                                                     When a player metric is evaluated on the same games used to fit its model, hold-

                                                  ing the model fixed can distort estimates of both reliability and uncertainty. In a

                                                  Gaussian random-effects model, when a player’s fitted parameter enters the metric

                                                  positively, as in value metrics with player parameters, fitting once overstates reliabil-

                                                  ity and fixed-model intervals are too narrow; when it enters negatively, as in above-

                                                  expected metrics with player offsets, reliability is understated, possibly sign-reversed.

                                                  In general pipelines the direction also depends on a covariance condition and how fit-

                                                  ting changes the metric’s spread across players. In pre-registered analyses, fitting once

                                                  gives a basketball possession-value metric reliability 0.70 where refitting gives 0.49, and

                                                  shots above expectation with shooter offsets 0.12 where refitting gives 0.28; in a pre-

                                                  registered replication it reports −0.75 for passes completed above expectation where

                                                  refitting gives 0.69. In exploratory analyses, placebo players without true differences
                                            ∗
                                                Corresponding author. Email: tguan@yorku.ca.



                                                                                               1
      get 0.44 from fitting once and 0.02 from refitting (possession value), and fitting once

      favors published style features in an action-value model (0.34 to 0.59) that refitting

      does not support (0.33 to 0.20). Half-season pipeline reliability should be estimated by

      refitting in each half, and standard errors checked on refitted, never fit-once, metrics.


Keywords: split-half reliability; empirical Bayes; bootstrap intervals; cross-fitting;
pre-registration



1     Introduction

Player metrics used to scout, sign and select players are increasingly functions of fitted
models. A possession-value metric credits a basketball player with the change in the expected
value of a possession that a fitted model attributes to the player’s actions (Cervone et al.,
2016); action-value metrics in soccer do the same with fitted classifiers (Decroos et al., 2019);
and metrics “above expectation” subtract what a fitted model would have expected. The
model is fitted to the same data on which the players are evaluated. The reliability of such
metrics is commonly checked with a split-half correlation (Davis et al., 2024, Sec. 5.5), and
their precision with a bootstrap over games (Franks et al., 2016); when the model is fitted on
the same season and held fixed, both treat the fitted model as known. How often published
metrics are evaluated in this way we cannot say; we show what happens when they are.
    We show that ignoring the model’s estimation error misstates both. In a Gaussian
random-effects model the direction of the error is set by how the player’s own fitted effect
enters the metric, the sign of leakage, which can usually be read from the metric’s construc-
tion; in more general pipelines it also depends on how the player’s observations move the
fitted model and on how fitting changes the spread of the metric across players (Section 4).
Figure 1 shows the consequence. For metrics from models with only league-level parameters
of fixed dimension, the split-half reliability is approximately the same whether the model is
fitted once on the season or refitted in each half. For metrics with a player component the


                                                  2
two separate, in opposite directions: in these cases fit-once gives value-type metrics a higher
reliability and metrics above an expectation that contains the player’s own offset a lower
one.
   The negative case has a simple explanation. Suppose the expectation contains a player
offset estimated on the whole season that absorbs the player’s mean outcome, so that it is
approximately the average of the two halves. The metric of half A is then approximately
ȳA − (ȳA + ȳB )/2 = (ȳA − ȳB )/2 and that of half B its negative, and their correlation across
players is −1, whatever the players’ true differences. Real data come close: in the replication
of Section 8, passes completed above expectation with passer offsets have a fit-once split-half
of −0.753, while refitting the model in each half gives 0.689. In the positive case both halves
share the estimation error of the player’s own full-season estimate, and the correlation counts
it as signal. The same sign governs intervals: a bootstrap that holds the model fixed gives
intervals that are too narrow under positive leakage and too wide under negative leakage,
where refitting absorbs part of the player’s own luck.
   That reusing data to estimate individual parameters biases second moments is known
(Section 2). To our knowledge, what has not been given is a sign criterion for model-derived
performance metrics, together with its consequences for intervals, quantified across sports
and tested in pre-registered analyses. Our contributions are three:

(1) one pipeline, errors in opposite directions: a sign criterion, exact in a Gaussian random-
       effects model and at first order under stated conditions in general pipelines, under which
       fitting once overstates the reliability of metrics whose player component enters positively
       and understates, possibly reversing, that of metrics above an expectation containing the
       player’s own offset (Sections 3–5);

(2) one source for reliability and interval errors, and a self-check that hides both: for each
       player the variance that a fixed-model bootstrap misses has the sign of the leakage, and
       the half-versus-half check of standard errors, on fit-once metrics with fixed-model stan-
       dard errors, passes whatever the leakage in the Gaussian random-effects model, because

                                                 3
    the two errors cancel (Proposition 2), and in the case studies looks well calibrated for
    a metric whose reliability is overstated by 0.21; resampling with refitting has failure
    modes of its own (Supplement Proposition S4);

(3) evidence and limits of use: pre-registered analyses in soccer and basketball, a pre-
    registered replication on independent tracking data, placebo players with no true differ-
    ences, and the choice among candidate metrics that an analyst would make with and
    without refitting (Sections 7, 8).

What we identify are risk conditions: a fitted component that can identify the player enters
the metric, and reliability is assessed on the data used to fit it. Such components arise
when an expectation is adjusted for the player or a flexible model uses features that identify
players (Section 2). The cases with the largest effects (VAEP with player style, passes
above expectation with passer offsets, a reconstructed possession-value metric) demonstrate
the mechanism, and the replication uses player features published on its data; whether a
published metric meets these conditions has to be checked metric by metric. Proofs, designs
and further results are in the Supplementary Material (S1–S5).



2     Related work

Leakage, circular analysis and quadratic forms. Katahira et al. (2024) show for com-
putational models of behavior that a hierarchical model fitted jointly to two sessions raises
the test–retest correlation of the point estimates, and that the model-derived correlation can
be underestimated, for reasons left open; the mechanism there is a shared prior, not the sign
with which a player’s own parameter enters a metric. Using the same data to select and
to estimate is the circular analysis, or “double dipping”, of Kriegeskorte et al. (2009); in
statistics the same problem is met by selective inference and by data splitting or fission (Gao
et al., 2024; Leiner et al., 2025). A split-half covariance of fitted metrics is a quadratic form
in estimated parameters, whose plug-in bias, tr(A Var[β̂]) for β̂ ⊤ Aβ̂, can be of either sign

                                               4
Figure 1: Split-half reliability against the number of games per half for eight model-derived
player metrics, under fit-once (triangles) and refit per half (circles), with 95% Fisher z
bands. Top row: models with league-level parameters only (xT, VAEP and passes above
expectation, xPass, in soccer, EPL 2015/16; shots above expectation with a league model in
basketball, NBA 2015–16). Bottom row: models with player components, value-type (VAEP
with player-style features; EPVA) and above-expected with player offsets (xPass with passer
offsets; shots with shooter offsets). The 100% points of xT, the two shot metrics and EPVA
are the registered analyses of Section 7, and those of the two VAEP panels the corrective
rerun with corrected features (Section 7.1; Table 3); the xPass metrics and all subsets are
exploratory (Supplement S3.5): nested random subsets of each half’s games, thresholds
scaled, both estimators on the same players. The curves coincide or nearly coincide in
the top row (VAEP: within 0.05) and separate in the bottom row. Public data only; the
replication is in Figure 2.

because A need not be positive semi-definite (Kline et al., 2020); shared estimation error
making a plug-in correlation negative is the limited-mobility bias of Andrews et al. (2008)
(see also Bonhomme et al., 2023), and an error that enters two quantities with opposite signs
produces the spurious negative correlation known as division bias (Borjas, 1980). Our sign
criterion is a special case of this algebra (Supplement Corollary S1); it adds a reading of
the sign from the construction of a metric and the consequences for reliability ratios and
intervals.



                                             5
Sports metrics. Franks et al. (2016) introduced meta-metrics for sports statistics; they
resample each team’s games and recompute end-of-season metrics, and applied to a model-
derived metric with the fitted model held fixed, this is our fixed-model baseline. Split-
half and season-to-season correlations are common checks of a sports indicator’s reliability
(Davis et al., 2024, Sec. 5.5), without attention to whether the model is refitted. Baron
et al. (2024) report split-half correlations of goals above expectation close to zero with a
data provider’s expected-goals model, without an expectation that absorbs the player’s own
offset. Van Roy et al. (2020) report split-half correlations for xT and VAEP with models
fitted on another season, the reliability of a fixed instrument rather than of the pipeline.
The mechanism closest to negative leakage in sports is described by Davis and Robberechts
(2024): an expected-goals model trained on elite finishers’ shots absorbs part of their finishing
ability, a statement about the level of the metric rather than its reliability. Metrics in which
the player’s own estimate enters positively are common, from regularized adjusted plus-
minus (Sill, 2010) to player effects estimated on the data for which they are reported in
baseball, American football, soccer and ice hockey (Deshpande and Wyner, 2017; Yurko
et al., 2019; Kharrat et al., 2020; Gramacy et al., 2013). The opposite construction is less
common, but a player-adjusted expected-goals model absorbs part of a shooter’s finishing
ability (Scholtes and Karakuş, 2024), so that a goals-above-expectation metric built on it
would load negatively on the player’s own estimate. To our knowledge, negative leakage has
not been treated as a problem of reliability, and the observation that fixed-model intervals
of such metrics are too wide has not been made.



3     Setup

3.1    Data and the paired half-season design

Consider one season with P players of interest. The games are split into two halves, k ∈
{1, 2}, by the parity of their position in date order (or of the round), and every observation


                                               6
belongs to its game’s half. A model-derived metric for player i in half k is obtained by fitting
a model with parameter θ on a set of games S and computing a per-player summary of the
half’s data under the fitted model,

                                            (︂          )︂
                                    Mik = gi θ̂(DS ), Dk ,                                  (1)


as for action values summed over a player’s actions (xT, VAEP), expected-possession-value
added (EPVA) or a player’s outcomes above a fitted expectation. The split-half reliability
is the Pearson correlation of Mi1 and Mi2 across players, all estimators of one metric being
compared on the same players; the player is the unit of analysis and the game the unit of
resampling.


3.2    What is estimated

Three reliabilities can be meant. Instrument reliability (T1) is that of a model fitted else-
where, on another season say, and used as a fixed measuring tool; scoring both halves with
that model estimates it. Pipeline reliability (T2), our target, is the correlation of the met-
ric between two independent halves with the whole pipeline, model fitting included, rerun
on each (T 2half ); it is what matters to an analyst who fits the model on the season’s own
data, and refit per half estimates it. Skill reliability (T3) is that of the players’ true skill
under an ideal model and can be computed only in simulation. The fit-once split-half esti-
mates none of the three (Supplement S1.1). The full-season pipeline reliability T 2full that
a user of a season-long metric would want cannot be observed from one season, and with
shrinkage Spearman–Brown extrapolation from T 2half need not recover it; it is not estimated
here. A high pipeline reliability does not mean that the metric keeps useful differences in
ability: an above-expected metric whose values are nearly zero can still be highly reliable
(Supplement S3.9).




                                               7
3.3    Three ways to fit the model

 • Fit-once. One model is fitted on both halves, θ̂(D1 ∪ D2 ), and both halves are scored
   with it: the metric is computed from the season’s model and the season is then split to
   assess it.

 • Refit per half. A separate model is fitted on each half, Mik = gi (θ̂(Dk ), Dk ). This is the
   primary estimator.

 • Cross-fit. Each half is scored with the whole model, player-specific components included,
   fitted on the other half, Mi1 = gi (θ̂(D2 ), D1 ) and conversely.


Each fit re-estimates every estimated component, style features included, from only the
games the scheme specifies; structural choices and prespecified pseudo-counts are held fixed,
and data-estimated hyperparameters are re-estimated whenever the pipeline is refitted. The
refit bootstrap repeats the fit in each draw; the fixed-model bootstrap keeps the original fit
and resamples games only for scoring. Refit per half yields independent estimation errors in
the two halves if games are independent given the players’ states, those states are stable over
the season, and no data-driven component is shared between the halves; in the registered
analyses every data-driven choice, early stopping included, is made within each half.


3.4    The sign of leakage

In the Gaussian random-effects model of Section 4 a half-season metric is


                                   Mik = β θ̂i + γ ȳik + wik ,                             (2)


with θ̂i a player-specific fitted parameter, ȳik the player’s raw outcome mean in half k and
wik idiosyncratic noise. Plug-in (value-type) metrics have β = 1, γ = 0: the fitted model
is evaluated on the half’s situations, as in EPVA, or in xT and VAEP, whose parameters
are league-level. Above-expected metrics have β = −B ≤ 0, γ = 1: the player’s outcome

                                                8
Table 1: Three types of model-derived metric by the sign with which the player’s own fitted
parameter enters the metric, and the typical direction of the two errors studied: exact in
the Gaussian random-effects model, and at first order in general pipelines conditional on the
covariance condition of Proposition 6, Ai ≷ − 12 Hi , which a positive entry does not guarantee
there; across players the scale term of Corollary 2 also matters. “Too narrow” and “too wide”
are in the sense of the half-versus-half diagnostic of Section 3.5.
Construction           Sign            Fit-once reliability    Fixed-model inter-   Examples
                                                               vals
Value-type metric      positive        overstated              too narrow           EPVA; VAEP with
with         player-                                                                player style
specific   parame-
ters, or a model
whose       features
identify the player
Above-expected         negative        understated, possi-     too wide, if the     pass    completion
metric whose ex-                       bly with reversed       player’s own data    and shots above
pectation contains                     sign, if the player’s   dominate             expectation with
the player’s own                       own data dominate                            player offsets
offset, or uses fea-
tures that identify
the player
League-level model     ≈ 0, O(1/P )    approximately un-       depends   on   the   xT, VAEP, league-
that cannot iden-                      affected                model                level pass and shot
tify players                                                                        models


minus a fitted expectation, with B > 0 when the expectation contains a player component,
an explicit offset or features that identify the player. α-type metrics (β = α, γ = 1 − α) are
used only to illustrate the dose–response.
   What matters for the errors studied here is the sign with which the player’s own fitted
parameter enters the metric, the sign of leakage 1 (Table 1). In the Gaussian random-effects
model the directions in the table follow exactly. In general pipelines, Proposition 6 gives
a first-order sign condition for the change in a player’s between-half covariance and the
variance omitted by a fixed-model bootstrap; for the correlation across players, the change
in the spread of expected scores also matters (Corollary 2).
   1
     Leakage here is the dependence between the two halves that a shared fit creates, not data leakage in
machine learning, where target information enters training or evaluation (Kapoor and Narayanan, 2023);
deviation 8 (Supplement S4) is an instance of the latter.



                                                    9
3.5    Intervals and the half-versus-half z test

Per-player uncertainty is assessed by resampling games: the fixed-model bootstrap, the game
bootstrap of Franks et al. (2016) applied with the model held fixed, keeps the model fitted
on the original games; the refit bootstrap refits it on each resample; half-sampling draws
half of the games without replacement and rescales the variance, which avoids duplicated
games. The target of an interval is the pipeline expectation E[Mik | θ], what the metric
would be without sampling and estimation error; it can be a shrunken quantity and is not
the player’s true ability (Supplement Proposition S2). Standard errors are checked with the
half-versus-half z diagnostic,
                                            Mi1 − Mi2
                                     zi = √︁ 2             ,                                 (3)
                                            SE i1 + SE 2i2

on refit-per-half metrics. If the standard errors are correct, skill is stable between halves
and the errors are independent across players, Var(z) ≈ 1 across players; Var(z) > 1 then
indicates standard errors that are small, and Var(z) < 1 standard errors that are large,
relative to the variation of the half-season difference. The statistic diagnoses the consistency
of the standard errors of half-season differences; it is not a check of coverage. Because it is a
variance across players within one split, it cannot reliably detect a model error U common
to all players: centering removes it completely when the standard errors are equal and leaves
only U (d−1
         i  − d−1 ) otherwise, di being the denominator of zi ; differences in exposure or
shrinkage between halves can shift it. We therefore also estimated the common component
directly; it is 0.2 to 1.7% of the per-player resampling variance in our data (Supplement S3).
Split-half correlations carry Fisher z intervals and Var(z) χ2 intervals, with players treated
as independent; a team-cluster sensitivity analysis is reported in Section 7.


3.6    The leakage weight and a sensitivity diagnostic

The leakage weight λ is the share of one half’s metric that is determined by the other half’s
data through the fitted model: 0 for refit per half, α/2 for an α-type metric without shrinkage


                                               10
and 1/2 for a plug-in metric under fit-once in the linear model. The registered case studies
also use a resampling statistic λ̂, registered as an estimate of λ; we call it the cross-half
sensitivity diagnostic, because it measures how much the other half’s data move a half’s
metric, not the amount of leakage (Supplement S1).


3.7    Registered and exploratory analyses

The case studies were pre-registered (osf.io/r5hbw, 1 October 2026) before any split-half
correlation, bootstrap interval, λ̂ or z statistic had been computed on real data, and an
independent dataset was analyzed under an addendum registration (osf.io/xd3gf, 11 October
2026). Registered hypotheses are decided on point estimates by the registered rules, which
are not by themselves statistical tests; every other result is labeled exploratory and does not
support or overturn a registered hypothesis.



4     Theory

This section works out what ignoring model-estimation error does to a split-half correlation,
to a bootstrap interval and to the half-versus-half z diagnostic. Its organizing result is a sign
criterion at two levels: exact in a Gaussian random-effects model with a metric linear in the
fitted parameter (Sections 4.1–4.3), and at first order, under conditions, for general pipelines
(Section 4.4). Proofs, the remaining propositions and the assumptions are in Supplement S1.


4.1    A Gaussian random-effects model, the leakage weight and the

       split-half correlation

Players i = 1, . . . , P have true skills θi ∼ N (µ, τ 2 ), the normal random-effects model of
parametric empirical Bayes (Morris, 1983), so that τ 2 is the between-player variance. In half
k ∈ {1, 2} the player’s outcome mean is ȳik = θi + eik with eik ∼ N (0, v), where v = σ 2 /m
is the sampling variance of a half-season mean of m observations; the idiosyncratic noise is

                                               11
wik ∼ N (0, ω 2 ). The three sources are independent of each other and across players. The
metric is (2), Mik = β θ̂i +γ ȳik +wik , where the fitted player parameter is the empirical-Bayes
posterior mean

                                   (︂                   )︂
                                        ȳi1 +ȳi2
          fit-once: θ̂i = µ + Bf             2
                                                   −µ        ,        refit per half: θ̂ik = µ + Bh (ȳik − µ),   (4)


with shrinkage factors Bf = τ 2 /(τ 2 + v/2) and Bh = τ 2 /(τ 2 + v) (Bf = Bh = 1 without
shrinkage). The hyperparameters µ and τ 2 are treated as known; the effect of estimating
them is taken up in Section 4.3. We drop the index i and set µ = 0 where no confusion
arises.

Lemma 1 (unified representation). Under either fitting scheme the two half metrics can be
written as


          M1 = aθ + p e1 + q e2 + w1 ,                  M2 = aθ + q e1 + p e2 + w2 ,              a = p + q,      (5)


with p = βBf /2 + γ and q = βBf /2 for fit-once, and p = βBh + γ, q = 0 for refit per half.

Definition 1 (leakage weight). λ = q/a, defined for a ̸= 0, is the share of a half’s metric
that comes from the other half’s data. Refit per half has λ = 0; under fit-once an α-type
metric has λ = α/2 (without shrinkage) and a plug-in metric λ = 1/2. For β ≥ 0 and γ ≥ 0,
λ ∈ [0, 1/2]; an above-expected metric with β < 0 < γ and a > 0 has λ < 0 (Section 4.3).

Proposition 1 (split-half correlation). With κ = 2λ(1 − λ), for a ̸= 0 and a metric whose
variance across players is non-zero,

                                  a2 τ 2 + 2pq v                  τ2 + κ v
                      r=                                =                           .                             (6)
                           a2 τ 2 + (p2 + q 2 ) v + ω 2   τ 2 + (1 − κ) v + ω 2 /a2

   The design enters only through λ and the scale a: shrinkage, the mixing of raw and fitted
components and the fitting scheme act on the leakage through λ, and on the correlation
otherwise only through the idiosyncratic term ω 2 /a2 . Four consequences follow directly.

                                                                 12
Corollary 1.       (i) Refit per half recovers the target. With λ = 0, the population split-half
      correlation is rrefit = τ 2 /(τ 2 + v + ω 2 /a2 ), the true half-season reliability of the metric
      (true-score variance over total variance), that is, T 2half ; the sample Pearson correlation
      estimates it consistently, though not exactly without bias in finite samples.

(ii) Fit-once overstates under positive leakage. In this model, whenever β > 0, γ ≥ 0
      (so that 0 < λ ≤ 1/2), v > 0 and Bf ≥ Bh , as under empirical-Bayes shrinkage,
      and Bf > 0 (a player component shrunk away entirely makes fit-once and refit per
      half coincide), ronce > rrefit , and for fixed a the overstatement increases with λ; more
      generally, for fixed a the sign of ronce −rrefit is that of κ, positive if and only if 0 < λ < 1.
      When λ < 0 the direction is reversed (Section 4.3).

(iii) Reliability without skill. If τ 2 = 0 and the shrinkage factors are held at Bf = Bh = 1
                                    (︁                 )︁
      (no shrinkage), ronce = κ v/ (1 − κ) v + ω 2 /a2 : with ω 2 = 0, an α-type metric with
      α = 0.5 has split-half 0.6, and with α = 1 it has 1, although the metric contains no
      player signal at all; a metric equal to the fitted parameter itself (Mik = θ̂i ) has ronce = 1
      in every realization in which the fitted parameters vary across players, with or without
      shrinkage.

(iv) Plug-in metrics. ronce = (τ 2 +v/2)/(τ 2 +v/2+ω 2 /Bf2 ), which is (τ 2 +v/2)/(τ 2 +v/2+ω 2 )
      without shrinkage: fit-once treats only the idiosyncratic noise as noise and counts the
      estimation noise v/2 as signal. The overstatement is largest when idiosyncratic noise
      is small relative to estimation noise (Supplement Figure S2, left).

   With ω 2 = 0 the fit-once correlation rises from the true reliability at λ = 0 to 1 at
λ = 1/2, whatever the signal (Supplement Figure S1).


4.2     Intervals and the half-versus-half z test

A fixed-model bootstrap holds θ̂ fixed, as two-step estimation with generated regressors
does when it ignores the first step (Supplement S1.11); the omitted contribution includes

                                                  13
a covariance term and can therefore have either sign, depending on how model estimation
error enters the metric; in the linear model it misses (a2f − γ 2 ) v/2 of the full-season variance
((a2h −γ 2 ) v for a half-season metric), and its coverage is given in closed form in Supplement S1.
   Whether a set of standard errors is consistent with the variation of the half-season dif-
ference can be checked without knowing the truth, by comparing the two halves of a season
                                 √︁
(Section 3.5): zi = (Mi1 − Mi2 )/ SE 2i1 + SE 2i2 should then have variance about 1 across
players. Even Var(z) ≈ 1 does not guarantee that each player’s standard error, or the
coverage of the intervals, is correct. The check also has a trap.

Proposition 2 (the half-versus-half z diagnostic). Let the two half metrics be obtained as in
the following table, and let each standard error in the denominator of z equal the sampling
standard deviation that its bootstrap estimates, strictly positive in each row (for the first row
a2h v + ω 2 > 0, for the second and third γ 2 v + ω 2 > 0). Then, across players,

                 Half metrics     Standard errors                   Var(z)

                 refit per half   refit bootstrap                      1
                 refit per half   fixed-model bootstrap   (a2h v + ω 2 )/(γ 2 v + ω 2 )
                 fit-once         fixed-model bootstrap                1

   The second line exceeds 1 when a2h > γ 2 , that is, when βBh (βBh + 2γ) > 0, as for plug-in
and α-type metrics; for an above-expected metric with a player component (β < 0 < γ,
|β|Bh < 2γ) it is below 1, and the fixed-model intervals are too wide. The third line is the
trap. Under fit-once the two halves share θ̂, so the difference M1 − M2 = (p − q)(e1 − e2 ) +
(w1 − w2 ) contains no estimation noise at all (p − q = γ), and a fixed-model standard error
misses exactly the same noise: the two errors cancel and Var(z) = 1. The diagnostic passes
under either sign of leakage, with overstated reliability and narrow intervals or understated
reliability and wide ones. At first order the trap extends to general pipelines whose two
halves have the same gradients and curvatures, and the cancellation is partial otherwise
(Supplement S1.10). Standard errors estimated from the data add noise of their own: for a

                                                    14
mean of m Gaussian observations per half with a common variance, Var(z) = m/(m − 2) for
m > 2 in the limit of infinitely many bootstrap draws (Supplement S1.11); the cancellation
in the third line is unaffected. The z test is informative only on refit-per-half metrics, and
that is how it is run in Section 7.


4.3    League-level parameters, cross-fitting and negative leakage

League-level parameters. If league-level hyperparameters are estimated from all P play-
ers, a player’s own data enter them with weight O(1/P ), and so does the leakage. A flexible
league model, such as a gradient-boosted classifier, has no explicit player parameter but can
identify players through their features, and its leakage then need not be O(1/P ).


Negative leakage. An above-expected metric Mik = ȳik − p̂ik subtracts a fitted expecta-
tion. If the expectation contains a player component B θ̂i with 0 < B < 1, whether through
an explicit player offset or through features that let a league-level model identify the player
(Section 5), then in (2) β = −B and γ = 1, and under fit-once (without shrinkage) Lemma 1
gives p = 1 − B/2, q = −B/2, a = 1 − B and

                           q        B
                      λ=     =−          < 0,          κ = 2λ(1 − λ) < 0,                  (7)
                           a    2(1 − B)

so that ronce < rrefit by Proposition 1: the reliability is understated. In the limit where
the expectation absorbs the player’s whole mean and shrinkage vanishes, that is, where the
effective weight BBf tends to 1 (B = 1 and, under shrinkage, τ 2 /v → ∞ with ω 2 /v fixed),
p → 1/2 and q → −1/2, and the (p, q) form of Proposition 1 gives

                                                     v
                                      ronce → −            ,                               (8)
                                                  v + 2ω 2

whatever τ 2 (the λ form is undefined when a = 0). Without idiosyncratic noise the fit-once
split-half tends to −1, while the refit-per-half correlation is unaffected as long as B < 1


                                              15
(without shrinkage; BBh < 1 with it), so that the refitted metric still varies across players
(otherwise it is identically zero and its correlation undefined); real data stop short of −1
(Supplement S3.5). With shrinkage B becomes BBf or BBh , and the direction is unchanged
because 0 < af ≤ ah makes the idiosyncratic term no smaller under fit-once.


When cross-fitting is enough. Cross-fitting scores half 1 with the model fitted on half
2, M1 = β θ̂(2) + γ ȳ1 + w1 with θ̂(2) = Bh ȳ2 , so that the player part of each half’s metric
comes from the other half: p = γ, q = βBh , a = ah , and

                                                    βBh
                                        λcross =           .                                   (9)
                                                   βBh + γ

Proposition 3 (cross-fitting). For ah ̸= 0 the cross-fit split-half correlation is given by (6)
with κ = 2λcross (1 − λcross ). With Bh > 0 and v > 0, it equals the true reliability rrefit if and
only if λcross ∈ {0, 1}, that is, if the model has no player component (β = 0) or the metric is
of plug-in type (γ = 0); with Bh = 0 it equals rrefit for every β and γ. When β and γ have the
same sign (α-type metrics), cross-fitting overstates the reliability; when β < 0 < γ (above-
expected metrics with a player component), it understates it, and the cross-fit correlation can
be negative (Supplement S1.11).

   In general pipelines, at first order and with symmetric halves, cross-fitting gives the refit-
per-half correlation if and only if a centred covariance Āc between the players’ gradients and
their own data vanishes, provided the two estimators have the same conditional means; this
holds for a league-level model of fixed dimension (Āc = O(1/P )) and can fail when players
are identified (Supplement S1.10). Refit per half is the default estimator; cross-fitting is
reported as a comparison.




                                                   16
4.4    First-order theory for general pipelines

Let θ̂(DS ) be the estimator on game set S, of any dimension (a gradient-boosted classifier,
a grid model, a Markov chain), and suppose that it is asymptotically linear with the same
first-order terms in the half-season and full-season fits, θ̂(Dk )−θ∗ ≈ ϕk and θ̂(D1 ∪D2 )−θ∗ ≈
1
2
  (ϕ1 + ϕ2 ), with ϕk a mean-zero sum of influence functions of half k with variance Vk ; and
that the metric is differentiable, Mik = mik + G⊤
                                                ik ϕ + Rik with ϕ the first-order term of the

fit used, where mik is the metric scored with the true model, Gik the deterministic limit
of its expected gradient, and the total remainder, which collects the estimator’s remainder
in the direction of the gradient, the randomness of the gradient and the curvature, satisfies
        2
supi E[Rik ] = o(1/n), on the scale of the player’s own data when each player has a parameter
(Supplement Assumptions S1 and S2). The results below then hold at first order (for adaptive
trees and early stopping, asymptotic linearity is an assumption); shrinkage whose strength
depends on the sample size adds a scale term to moments taken across players (Corollary 2).

Proposition 4 (leakage covariance). For each player, and given the players’ parameters,
fit-once adds to the covariance of the two half metrics, relative to refit per half,


               ci = 21 G⊤                   1  ⊤                   1  ⊤
                        i2 Cov(ϕ1 , mi1 ) + 2 Gi1 Cov(ϕ2 , mi2 ) + 4 Gi1 (V1 + V2 ) Gi2 ,   (10)


and subtracts from the variance of each half metric dik = 43 G⊤            ⊤
                                                              ik Vk Gik + Gik Cov(ϕk , mik ) −

1 ⊤
 G V ′ Gik ,
4 ik k
               k ′ ̸= k. When the halves are symmetric (V1 = V2 = V , Gi1 = Gi2 = Gi ,
                                                                     1 ⊤
Cov(ϕk , mik ) the same in both halves), dik = ci = G⊤
                                                     i Cov(ϕ, mi ) + 2 Gi V Gi . Across players

both moments also contain a scale term, and d ̸= c in general (Corollary 2; Supplement S2.6).


The sign criterion. The first two terms of (10) carry the player’s own data into the other
half’s metric; under refit per half all terms vanish. Centering across players removes model
error common to all players from the split-half correlation, though not from the players’ in-
tervals. Leakage is of the order of the sampling noise when the gradient falls on parameters


                                                  17
estimated mainly from the player’s own data, and of order 1/P for a league-level model of
fixed dimension, under non-degeneracy and concentration conditions (Supplement Proposi-
tion S3); these are orders of magnitude, since a gradient can vanish or terms cancel. For a
value-type metric, or a model whose features identify the player, good outcomes typically
raise the fitted parameter and the parameter raises the metric, so the leakage is typically
positive. For an above-expected metric the player component enters with the opposite sign,
and the leakage is negative only if, in addition, the player’s own data dominate the esti-
mation error of that component, because shared estimation noise adds a non-negative term
(Proposition 6). The algebra is that of plug-in quadratic-form biases, which can have either
sign (Andrews et al., 2008; Kline et al., 2020) (Supplement Corollary S1).

Proposition 5 (the variance a fixed-model bootstrap misses). Holding θ̂ fixed and resam-
pling the observations of half k gives a bootstrap variance of approximately Var(mik ). The
variance of the refit-per-half metric is


                       refit
                  Var(Mik    ) ≈ Var(mik ) + G⊤              ⊤
                                              ik Vk Gik + 2 Gik Cov(ϕk , mik ),              (11)


so that the fixed-model bootstrap misses δik = G⊤              ⊤
                                                ik Vk Gik + 2 Gik Cov(ϕk , mik ), which is not

centered over players and includes model error common to all of them. In the half-versus-half
z diagnostic, Var(z) ≈ 1 + (δi1 + δi2 )/(Var(mi1 ) + Var(mi2 )), averaged over players, if players
are independent and the component common to all players is negligible (Section 3.5).

Proposition 6 (covariance dominance, given the players’ parameters). With symmetric
halves, and given the players’ parameters, write Ai = G⊤
                                                       i Cov(ϕk , mik ), the covariance

through which the player’s own data return to the player’s metric, and Hi = G⊤
                                                                             i V Gi ≥ 0,

the whole estimation variance in the direction of the metric. Then, by a covariance decom-
position, ci = Ai + 12 Hi and δik = 2Ai + Hi = 2ci . Hence fit-once raises the covariance of the
two halves and fixed-model intervals are too narrow if Ai > − 21 Hi , and fit-once lowers it and
fixed-model intervals are too wide if Ai < − 12 Hi : for each player, one condition governs both

                                               18
the conditional leakage and the missing variance. In the Gaussian random-effects model,
where the player component is estimated from the player’s own data only, an above-expected
metric has, at first order, A ≈ −BBh v, H ≈ B 2 Bh2 v and c ≈ −BBh v(1 − BBh /2) < 0; in
finite samples δ = 2c holds exactly only when Bf = Bh (Supplement S1.10).

Corollary 2 (direction of the split-half correlation). With symmetric halves, let C and V be
the expected within-sample covariance and variance across players (each half ’s metrics cen-
tered at their mean over players in every realization, divisor P ), given the players’ parame-
                                                                                          ¯
ters. The fit-once and refit-per-half values differ by ∆C = c̄+s and ∆V = Vrefit −Vonce = d−s,
where c̄ and d¯ are the player averages of the conditional covariance increment and variance
decrease of the centered metrics (given at first order by Proposition 4 with centered gradi-
ents), and s = Vari (µfull         half
                      i ) − Vari (µi ) is the change, from a half-season to a full-season fit,

in the spread of the players’ expected metric values. Hence, with r = Crefit /Vrefit a ratio of
expected moments (not the expected sample correlation),

                               Conce      c̄ + r d¯ + (1 − r) s
                                     −r =                       .
                               Vonce               Vonce

                                        ¯ In the Gaussian random-effects model, with
The numerator equals (1 − r)∆C + r(c̄ + d).
a common shrinkage factor, d¯ = c̄ − (a2f − a2h )v and s = (a2f − a2h )τ 2 (up to 1 − 1/P ), so
c̄ + d¯ is the missing variance δ̄ of Proposition 5, and for the metric types of Table 1 both
terms, and the direction, have the sign of the leakage. Having both terms share the sign of
the leakage is sufficient but not necessary; otherwise the direction is set by their weighted
sum; with heterogeneous exposure or shrinkage, early stopping or adaptive trees, s has no
general sign and has to be checked.

   A positive Ai is sufficient for positive conditional leakage and a negative Ai necessary
for negative leakage; the sign with which the parameter enters is neither (Supplement S1.10
gives counterexamples in both directions).



                                              19
5     Simulations

Three generators of increasing realism test the theory (Supplement S2 gives designs, seeds
and full results). In each, the truth is the pipeline reliability T 2half : the correlation between
two independent reruns of the whole pipeline on fresh data for the same players.
    Layer 1 is the Gaussian random-effects model of Section 4 with heterogeneous exposure
and data-estimated empirical-Bayes shrinkage (eight designs, 100 replications): refit per half
is within 0.011 of T 2half in every design and fit-once is inflated as Proposition 1 predicts (for
example from 0.310 to 0.563 for an α-type metric).
    Layer 2 replaces the model by a league-level gradient-boosting classifier fitted on context
features, optionally with a player signature: three fixed player-specific features that carry
no information about outcomes but let the model identify the player (300 players, about
150 binary outcomes per player and half, 30 replications). Supplement Figure S4 shows the
sign criterion at work without any player parameter. With context features only, fit-once,
refit per half and cross-fit agree with each other and with the truth. With the signature,
the value-type metric is inflated from 0.501 to 0.826 (to 0.232 when there is no skill at all),
while the above-expected metric is deflated from 0.531 to 0.210, because the model absorbs
part of the player’s skill into the expectation; refit per half gives 0.540.
    Layer 3, a mini possession-value model with fixed pseudo-counts (five designs, 60 repli-
cations), gives fit-once values of 0.998 to 1.000 in every design, including one whose true
reliability is 0.002, while refit per half and cross-fit are within 0.010 of the truth; the plug-in
formula of Corollary 1(iv) predicts the fit-once value to within 0.001.
    Intervals under tuning. In an exploratory simulation with early-stopped boosting (Sup-
plement S2.7), fixed-model intervals fail in both directions (coverage 0.75 to 0.86 for a value-
type and 0.99 to 1.00 for an above-expected metric), and a validation set with copies of
training rows makes value-type intervals too wide, as in our initial VAEP runs. Wherever
Var(z) departs from 1 by more than its Monte Carlo error, coverage departs from 0.95 in
the matching direction.

                                                20
6      Recommended practice

Table 2 summarizes what the theory, the simulations and the case studies imply; Supple-
ment S3 gives the detailed discussion.



7      Case studies

7.1     Data, metrics and registered design

Soccer. StatsBomb Open Data for the Premier League 2015/16, 380 matches converted to
SPADL actions and split by the parity of their position in date order (190 per half). Three
metrics are sums of action values per 90 minutes: xT, from a 16 × 12 expected-threat grid


Table 2: Recommended practice. Leakage diagnostics: Supplement S3.8; full-season reliabil-
ity is not estimated here.
Task              Recommendation                                  Basis
Reliability       Refit the model in each half (two fits). Re-    Recovers T 2half if errors are independent
                  port fit-once beside it as a discrepancy, not   across halves (Proposition 1); fit-once is
                  as the size of the leakage; placebo players     typically biased in the direction of the
                  can reveal leakage, but a null placebo does     leakage (Table 1; Corollary 2).
                  not rule it out.
Cross-fitting     Equivalent to refit at first order if, after    Proposition 3 and Section 4.3; player iden-
                  centering and averaging across players, the     tification can break it (Layer 2 above-
                  evaluation half’s own data are orthogonal       expected metric; replication M5; VAEP
                  to that half’s estimation error (Āc = 0)       + style) but need not (Layer 2 value-type
                  and the conditional means agree to first        metric).
                  order; approximately so for a league-level
                  model of fixed dimension (Āc = O(1/P )).
Intervals         Refit resampling, with data-dependent           The fixed-model bootstrap omits model
                  tuning implemented correctly in each re-        variance (Proposition 5); both the boot-
                  sample and stated as re-selected or held        strap and half-sampling can fail under
                  fixed (holding it fixed is an option, not       shrinkage (Supplement Propositions S4
                  a validated conditional interval), checked      and S5).
                  metric by metric with the z test on refit-
                  per-half metrics for consistency with the
                  half-season variation, which does not by
                  itself establish coverage.
z diagnostic of   Never on fit-once metrics with fixed-model      In the linear model the two errors cancel
standard errors   standard errors.                                exactly in the variance the standard er-
                                                                  rors estimate (Proposition 2), and often
                                                                  approximately on real data.


                                                   21
fitted at league level; VAEP (Decroos et al., 2019), from two gradient-boosted classifiers for
scoring and conceding within the next 10 actions, with early stopping on a seeded validation
fraction; and VAEP + player style, the same with a player-identifying signature added to the
features (the player’s shares of action types and mean start location on the fitting games).
The 408 players with at least 100 actions in each half are included; matches are bootstrapped
(B = 500 for xT, 200 for the VAEP variants).


Basketball. Public SportVU tracking data for the 2015–16 NBA season, 631 games to 23
January 2016 (316 and 315 per half), half-court possessions. Shots above expectation use an
L2-regularized logistic shot-make model with shot zone, distance, angle, defender distances,
dribbles and catch-and-shoot, either league-level or with empirical-Bayes shooter-by-zone
offsets (250 shooters with at least 50 attempts per half). EPVA (Cervone et al., 2016), per
100 touches, is computed from a Markov chain with handler-specific hazards, make offsets
and free-throw rates shrunk by empirical Bayes, against a replacement chain with league-
average rows (305 players). Every estimated component is refitted in every estimator and
every refit draw. Basketball uses half-sampling (200 draws per half), because the shrinkage
changes when games are duplicated. Supplement S3 gives the full specification and the fixed
components.


Plan, initial execution and corrected analysis. The registration fixed, for each metric
and on point estimates, the direction of the gap fit-once − refit per half (H1a: positive
for VAEP + style and EPVA; H1b: negative for the shooter offsets; no direction for the
league-level metrics), a positive rank correlation of the gap with λ̂ over five metrics (H2),
Var(z) > 1.25 with fixed-model and 0.8 ≤ Var(z) ≤ 1.25 with refit standard errors (H3),
and a threshold of 0.3 for reporting player-level EPVA (H4).
   The initial execution had two implementation errors in the VAEP pipeline: away-team
states were mirrored twice (deviation 7), and in the refit bootstrap copies of a repeated
game entered both the training rows and the early-stopping validation set (deviation 8). Its

                                             22
results, the initial (registered) run, are kept as the audit record, on which H2 and H3 are
decided; redeciding them on a run chosen after seeing results would itself depart from the
registration. The VAEP results used below come from a corrected rerun with the same draws:
corrected features and a frequency-weighted bootstrap, which fits a game drawn k times once,
with weight k; it equals the original pipeline when no game repeats, but is not the same fit
as duplicating games. Supplement S4 documents both errors, the minor deviations and two
registered analyses that were not done.


7.2       Split-half reliability and leakage

Table 3: Split-half correlations (Pearson) under the three estimators, the gap fit-once − refit
per half, and Var(z) of the half-versus-half z diagnostic with fixed-model and refit standard
errors, both on refit-per-half metrics (unlike the fit-once values of Section 7.5). Team 95%:
interval of the gap over 2,000 resamples of teams, given the registered split and the fitted
models; random splits: range of the gap over ten random balanced splits of the season (both
exploratory; Supplement Table S31). † Corrected run; the initial-run values, on which H2
and H3 are decided, Fisher and χ2 intervals and λ̂ are in Supplement Tables S12 and S14.
                                  split-half                                                     Var(z)
 Metric                  n fit-once   refit cross-fit        gap team 95%     random splits     fixed refit
 Soccer, Premier League 2015/16
 xT                   408 0.634 0.630          0.631 +0.004 [−0.006, 0.015]   [−0.002, 0.007]   1.60 1.19
 VAEP†                408 0.251 0.201          0.239 +0.049 [0.015, 0.080]    [−0.021, 0.047]   1.38 0.98
 VAEP + style†        408 0.475 0.202          0.319 +0.273 [0.193, 0.341]    [0.141, 0.292]    3.35 0.86
 Basketball, NBA 2015–16
 shots, league model 250      0.293 0.288      0.294 +0.005 [−0.002, 0.012] [−0.005, 0.004]   0.91 0.91
 shots, shooter offsets 250   0.117 0.281      0.133 −0.164 [−0.185, −0.142] [−0.173, −0.154] 0.77 0.83
 EPVA                   305   0.696 0.486      0.482 +0.209 [0.151, 0.274]   [0.160, 0.267]   1.67 1.29




Leakage (H1a, H1b). H1a holds under both runs: fit-once exceeds refit per half by 0.273
for VAEP + style (0.475 against 0.202; initial run 0.175) and by 0.209 for EPVA (0.696
against 0.486). H1b holds: with shooter offsets fit-once gives 0.117 against 0.281, a gap of
−0.164, negative leakage on real data. These gaps are discrepancies between two pipelines;
Section 7.5 separates shared fitting from the difference in training size. The placebo analysis
shows that fit-once can produce reliability where none exists (exploratory; Supplement S3.6):

                                                        23
for pseudo-players whose true split-half correlation is 0 by construction, fit-once gives 0.435
for EPVA and 0.348 for VAEP + style, against 0.024 and 0.005 under refit per half (0.496
against 0.013 for the replication’s M6b, Section 8). The league-level gaps are small; that
of the corrected VAEP, +0.049, cannot be distinguished from 0 across random splits of the
season (Section 7.5). Cross-fitting closely matches refit per half for the plug-in EPVA (0.482
against 0.486), as Proposition 3 predicts, but not for the two metrics whose models identify
the player (Supplement S3.3). The reporting threshold of H4 is met (0.486 ≥ 0.3). H2 holds
by its rule (Spearman correlation +0.5 over five metrics) but carries little information: five
points, three gaps within noise of zero, and a diagnostic of cross-half sensitivity rather than
of leakage (Supplement S3.3).


7.3    Choosing among candidate metrics

A common use of split-half reliability is to decide whether a metric, or which of several
candidates, is stable enough to use. Table 4 shows four such decisions, with the retention of
the top 20 players between halves as a direct measure of what an analyst sees. With fit-once,
an analyst would add the published style features to VAEP in the replication, which raise
its reliability from 0.337 to 0.589; trust a top-20 list by EPVA, 13 of whose players stay in
the other half’s top 20; discard the passer-offset metric, none of whose top 20 is retained;
and prefer the league shot model to the shooter offsets. With refitting, the style features
lower the reliability of VAEP, from 0.333 to 0.199, so the choice reverses. Over the ten
random balanced splits (exploratory) the features raise the fit-once correlation by 0.21 to
0.30 in every split, while the refit change ranges from −0.155 to +0.027 (mean −0.051); the
registered split shows a larger drop than most. The Premier League style signature behaves
alike (gain +0.22 under fit-once, +0.001 under refitting, on average) and adds no predictive
accuracy (scoring AUC 0.801 against 0.803; Supplement Table S35): predictive validation
cannot detect the shared estimation error that fit-once reliability counts as signal. Only 5
of the EPVA top 20 are retained, against 1.3 expected by chance. The passer-offset metric


                                              24
keeps 11 of its top 20, but its between-player spread is about a quarter of the league version’s
and it ranks players almost as that version does (Spearman correlation 0.97 and 0.98 in the
two halves; 0.89 and 0.90 in the Premier League; exploratory, Supplement S3.15): refitted, it
is close to a rescaled league metric. The two shot metrics are about equally reliable and rank
players almost identically (0.99). Reliability is necessary for a useful metric, not sufficient:
whether a refitted metric measures ability is a question of validity that this paper does not
address.

Table 4: Choosing among candidate metrics. Split-half correlation and the number of the
top 20 players of one half who are in the top 20 of the other (chance in parentheses), under
fit-once and refit per half. SD: between-player standard deviation of the refitted metric in
the two halves, in the metric’s units (points per 100 touches; completions per 100 passes and
crosses; made shots per 100 attempts, above expectation; not computed for M6a and M6b).
Action-value and pass metrics: the replication’s M6a, M6b, M1 and M2 (Section 8). Top-20
retention and SD are exploratory.
                          split-half     top 20 kept                               suggested decision
  Candidate             fit-once refit fit-once    refit    SD (refit) fit-once             refit
  Action value, replication
  VAEP (M6a)               0.337 0.333   6           7    —
  VAEP + style (M6b) 0.589 0.199         10       5 (1.2) —            add style            keep VAEP
  Possession value, NBA
  EPVA                     0.696 0.486   13       5 (1.3) 2.48, 2.39 top 20 looks stable top 20 partly kept
  Pass completion, replication
  league model             0.744 0.745   10          10    4.94, 4.60
  passer offsets          −0.753 0.689   0        11 (1.5) 1.14, 1.18 discard offsets       small spread
  Shot making, NBA
  league model             0.293 0.288    4          4    5.52, 5.50
  shooter offsets          0.117 0.281    1       3 (1.6) 4.98, 5.15 prefer league          about equal




7.4    The half-versus-half z diagnostic

The fixed-model standard errors are small relative to the variation of the half-season dif-
ference for the metrics with positive leakage (fixed-model Var(z) of 3.35 for VAEP + style
and 1.67 for EPVA) and, if anything, large for the shooter offsets (0.77), where refitting a
shooter’s offset absorbs part of the shooter’s own luck (Proposition 5). H3 predicted values
above 1.25 for every metric, without regard to the sign of leakage, so its failure for the two


                                                       25
shot metrics is in the direction the theory gives; the record of H3, decided on the initial run,
is in Supplement Table S14. Refit standard errors give values between 0.83 and 1.29, except
in the initial VAEP runs (0.64, 0.66), whose refit bootstrap had the second implementation
error (0.98 and 0.86 under the frequency-weighted bootstrap). Two features of the data
move Var(z) away from 1 even when the standard errors target the right variance: estimated
standard errors add noise of their own (Proposition 2), and errors positively correlated across
the halves lower it, to 1 − ρ when the two halves’ standard errors are equal and correct; the
parity split places adjacent games, and so short-term form, in different halves. Splitting the
season in time leaves Var(z) nearly unchanged for xT and the two shot metrics but raises it
for the passer offsets (bootstrap, 100 draws per half: 0.59 under the parity split, 0.87 under
a time split and 0.82 with two rounds on each side of the boundary left out; exploratory,
Supplement S3.15), consistent with such a correlation but not proof of it, since a time split
also lets changes in form enter the difference. Team-cluster intervals and tail measures leave
these directions unchanged except for xT, whose excess over 1 comes from heavy tails among
low-exposure players (Supplement Table S15).


7.5    Robustness and consequences

The following checks were added after the registered analyses, without predictions (Supple-
ment S3). Resampling players by team, given the fitted results, makes the split-half intervals
0.84 to 1.46 times as wide as under independence in the Premier League and the NBA (1.66
with the replication). Every gap larger than 0.05 in absolute value keeps its sign in all team-
cluster draws and all ten random balanced splits; the corrected VAEP gap, +0.049 on the
registered split, has a mean of +0.014 over the random splits (range −0.021 to +0.047) and
cannot be distinguished from 0, a variation of the size that the randomness of the fitting al-
gorithm alone produces (up to 0.04; Supplement S5). The counter-example of Proposition 2
listed in the registration appears on real data: fit-once metrics with fixed-model standard
errors give Var(z) = 0.98 for EPVA, although its reliability is overstated by 0.21, and 0.91 for


                                              26
the shooter offsets, but 1.49 for the corrected VAEP + style: the two errors cancel exactly
in the Gaussian random-effects model and in real pipelines only in part (Supplement S3.6).
The diagnostic checks consistency with the half-season differences, not coverage, which rests
on the simulations.


Shared fitting or training size? The gap fit-once − refit per half also contains the effect
of fitting on twice as many games (the scale term of Corollary 2). To isolate shared fitting,
each season was split at random into four groups of games A–D, and the split-half correlation
between A and B computed with one model fitted on A+B and with models fitted on A+C
and on B+D: every model uses half a season and the scored quarter makes up half of its data,
so the two differ only in whether the scored quarters share a fit (ten splits, five for EPVA;
exploratory, Supplement S3.15). Sharing the fit moves the correlation in the direction of the
leakage in every split for the four metrics with a player component, and leaves VAEP and
the league-level models unchanged (Table 5). These are quarter-season correlations, whose
sizes do not carry over to Table 3.

Table 5: Shared against independent fitting at equal training size (exploratory): mean split-
half correlation between quarter seasons A and B over ten random splits (five for EPVA),
with the range of shared − independent and the number of splits with its sign. Shared: one
model on A+B; independent: models on A+C and B+D; quarter: models on A and on B,
which differ from independent fitting in both training size and the share of the scored data
(for orientation only). Full table: Supplement Table S33.
 Metric                            shared independent quarter shared − independent      same sign
 passer offsets (EPL)              −0.725       0.093   0.629 −0.817 [−0.933, −0.709]      10/10
 shooter offsets (NBA)              0.064       0.146   0.160 −0.081 [−0.108, −0.065]      10/10
 VAEP + style (EPL)                 0.372       0.152   0.103 +0.220 [+0.168, +0.274]      10/10
 EPVA (NBA)                         0.478       0.334   0.309 +0.144 [+0.114, +0.171]        5/5
 VAEP; league pass and shot models                            mean within ±0.01



   With the early-stopping validation set of VAEP drawn by game rather than by action (a
single run; exploratory), the classifiers’ accuracy is unchanged and the VAEP + style gap
falls from +0.273 to +0.176, below its team-cluster interval, mainly because refit per half
rises (0.274 against 0.202): the sign holds, the size depends on this choice.

                                              27
    Applied unchanged to La Liga, Serie A and Ligue 1 (2015/16; exploratory, predictions
written in advance), the soccer pipelines reproduce the pattern: VAEP + style is inflated and
the passer-offset metric reverses sign in every league, while the league-level gaps lie between
−0.010 and +0.025 (Supplement S3.7).



8     A pre-registered replication on independent event

      and tracking data

The registered soccer metric with a player component, VAEP with player style, was con-
structed by us, and the sign reversal for passer offsets was found after the first registration.
To test these findings as predictions, we registered an addendum (osf.io/xd3gf, 11 October
2026) for a different league, data provider and season, before computing any reliability quan-
tity on those data. The sign reversal was also observed in this pre-registered replication; the
other conclusions do not rest on it, because the data cannot be made public.


8.1    Data and design

The data are the 2019 Chinese Super League, provided by Stats Perform: 10 Hz optical track-
ing and event data for 237 matches, split by the parity of the round (118 and 119 matches).
The data are not publicly available; we report aggregate results only, without player names
or rankings. They have been used before to study playing styles (Guan et al., 2024), ac-
celeration and age (Guan and Swartz, 2024), defensive team shape (Guan et al., 2023) and
defensive anticipation (Wu and Swartz, 2023). Eleven metrics (Supplement Table S36) in-
clude pass completion above expectation with a league model or passer offsets, from event or
tracking features (M1–M4); a pass model (M5) and VAEP (M6b) with the 30 style features
that Guan et al. (2024) published on these data, and VAEP without them (M6a); xT fitted
here (M7a) and a published grid (Shaw, 2020) (M7b); the defensive-anticipation metric of
Wu and Swartz (2023) (M8); and a flexible pass model on all players’ positions, without

                                              28
identity (M9). Predictions C1–C10 are decided on point estimates, with “about 0” meaning
within ±0.05; intervals are checked under half-sampling. Several predictions cover more than
one metric (C2 five metrics, C4 six checks), and a prediction holds in full when every part
holds.


8.2      Results

Of the ten predictions, seven hold in full, one holds in part (C4, except for M6a) and two
do not hold (C7, C10); Supplement Table S37 gives the record, and Figure 2 the split-half
results. C8, no visible leakage for the flexible model M9, holds on the registered split (gap
+0.027), but the gap is negative in all ten random balanced splits (mean −0.038; exploratory;
Supplement S5).


Negative leakage (C1). As predicted by C1, fit-once gave a lower correlation than re-
fitting for passer offsets, and the difference was large enough to reproduce the sign reversal
observed in the Premier League: −0.753 against 0.689, almost the Premier League values
(−0.740 and 0.716); the tracking-based version also reverses (−0.650 against 0.560); for the
league-level controls fit-once and refit per half agree to within 0.004 (C2). Ranking players
by completions above the passer-adjusted expectation per 100 passes (exploratory), the two
halves shared none of their top 20 under fit-once and 11 under refit per half (Supplement
Table S43). Its refitted spread is small, as in the Premier League (Table 4).


Leakage through published player features (C3, C6, C9). Fit-once raises the re-
liability of VAEP with the published style vector (M6b) from 0.199 under refit per half to
0.589, a gap of +0.390; on placebo players fit-once gives 0.496 against 0.013; its fixed-model
standard errors are far too small (Var(z) = 3.79); and the fit-once split-half at half the
season, extrapolated by Spearman–Brown, gives 0.638 against 0.205 observed under refit per
half. The style features were published before this study (Guan et al., 2024); the VAEP
+ style metric and its evaluation are constructed here. For the pass model with the same

                                             29
Figure 2: Replication (registered). (a) Split-half correlations of the eleven metrics (M1–M9,
Supplement Table S36) by estimator, grouped by the registered expectation; bars: approx-
imate Fisher z 95% intervals assuming independent players. Fit-once − refit and decision:
M1 −0.001, M3 −0.003, M6a +0.004, M7a −0.002, M7b 0.000 (C2 holds); M9 +0.027 (C8
holds); M2 −1.442 (C1 holds); M4 −1.210 (C7 fails); M5 −0.026 (C3 holds); M8 +0.001
(C10 fails); M6b +0.390 (C3 holds); C4 fails for M6a. (b) Placebo players: mean ± SD over
20 scramblings; shaded band: the registered ±0.05. 268 players for the pass metrics, 321 for
VAEP and xT, 152 for M8; aggregates only.

features (M5) the direction agrees, but the gap, −0.026, is within the noise (team-cluster
interval [−0.067, 0.015]; exploratory).


Standard errors (C4, C5). As predicted, the fixed-model standard errors are large rel-
ative to the variation of the half-season difference for the offset metrics and M5 (M5 only
under half-sampling) and small for M6b, and the bootstrap inflates the moment-estimated
prior variance of the offsets by 0.82 to 1.06 times 1/I (C5). The refit standard errors of the
league-level VAEP are large (Var(z) = 0.720 with the frequency-weighted bootstrap, against
0.980 in the Premier League); the cause has not been established; errors correlated across
the interleaved halves are one candidate, not tested for M6a (Section 7.4).




                                             30
Two predictions that failed. C7 expected the tracking features to bring the fit-once bias
of the offsets closer to its limit; both comparisons go the other way. C10 expected negative
leakage for the published defensive metric (M8), whose covariates include the player’s own
movement 0.5 s earlier; all three estimators give about 0.92, either because the noise is too
small for leakage to show or because the features identify the player only in part, neither of
which is tested.



9     Discussion

The sign of leakage. Whether ignoring model-estimation error overstates or understates
a metric’s reliability, and whether fixed-model intervals are too narrow or too wide, is set in
a Gaussian random-effects model by the sign with which the player’s own fitted effect enters
the metric; in general pipelines it also depends on the covariance condition of Proposition 6
and, across players, on how fitting changes the spread of the metric (Corollary 2), so the type
of metric is a guide, not a guarantee. The same evaluation can thus err in either direction,
change which metric an analyst adopts, and pass the usual check of its standard errors.
The evidence is strongest where the gaps are large, where placebo players and fits of equal
size isolate shared fitting, and where the registered replication reproduced them; two of its
predictions failed and H2 has weak support.


What to do. Same-season pipeline reliability should be estimated by refitting the model
in each half, with fit-once reported beside it as a discrepancy; intervals should come from refit
resampling with tuning implemented correctly in each resample, checked metric by metric
with the half-versus-half test on refit-per-half metrics only (Table 2).


Limitations. The interval problem is not solved: there is no general correction, and the
half-versus-half diagnostic checks standard errors, not coverage, assuming independent play-
ers and halves. The reliability studied is the half-season pipeline reliability; the full-season


                                               31
reliability of a published metric is not estimated. Further limitations are in Supplement S3.



10     Reproducibility

The case studies were registered at osf.io/r5hbw (1 October 2026) and the replication at
osf.io/xd3gf (11 October 2026); every deviation is listed in Supplement S4. The code,
configurations and aggregate results behind every table and figure are provided as sup-
plementary material (reproducibility materials.zip). It includes the code frozen at the
two registrations (commits ecd3adc and 883cefe; registration snapshots/), with only
comments and docstrings edited (syntax trees identical), also tags registration-1, -2 of
github.com/yangzhou-tysportsanalytics/EPV2. The StatsBomb open data are not re-
distributed. The public 2015–16 NBA SportVU data are processed with a data package and
a shot-quality model included at the pinned commits (nbacore data-v1.6, commit bfe7662;
ghost-defense xfg-v1.0, commit 15ded21; repositories nbacore and ghosting defence of
the same account); the full rebuild of the NBA data layer additionally uses the data package’s
repository, and only derived data are released. Tables and figures regenerate byte-identically
from the committed results, and a re-estimation reproduced all 60 split-half checks. The
Chinese Super League data were provided by Stats Perform and are neither public nor re-
distributed; we provide the replication’s full code and aggregate results.


Disclosure statement. The authors report there are no competing interests to declare.
Funding. No funding was received for this work.



References

Andrews, M. J., Gill, L., Schank, T., and Upward, R. (2008). High wage workers and low
  wage firms: Negative assortative matching or limited mobility bias? Journal of the Royal
  Statistical Society Series A: Statistics in Society, 171(3):673–697.


                                              32
Baron, E., Sandholtz, N., Pleuler, D., and Chan, T. C. Y. (2024). Miss it like Messi:
  Extracting value from off-target shots in soccer. Journal of Quantitative Analysis in
  Sports, 20(1):37–50.

Bonhomme, S., Holzheu, K., Lamadon, T., Manresa, E., Mogstad, M., and Setzler, B. (2023).
  How much should we trust estimates of firm effects and worker sorting? Journal of Labor
  Economics, 41(2):291–322.

Borjas, G. J. (1980). The relationship between wages and weekly hours of work: The role of
  division bias. Journal of Human Resources, 15(3):409–423.

Cervone, D., D’Amour, A., Bornn, L., and Goldsberry, K. (2016). A multiresolution stochas-
  tic process model for predicting basketball possession outcomes. Journal of the American
  Statistical Association, 111(514):585–599.

Davis, J., Bransen, L., Devos, L., Jaspers, A., Meert, W., Robberechts, P., Van Haaren, J.,
  and Van Roy, M. (2024). Methodology and evaluation in sports analytics: Challenges,
  approaches, and lessons learned. Machine Learning, 113(9):6977–7010.

Davis, J. and Robberechts, P. (2024). Biases in expected goals models confound finishing
  ability. arXiv:2401.09940v2, 28 Aug 2026.

Decroos, T., Bransen, L., Van Haaren, J., and Davis, J. (2019). Actions speak louder
  than goals: valuing player actions in soccer. In Proceedings of the 25th ACM SIGKDD
  International Conference on Knowledge Discovery & Data Mining (KDD).

Deshpande, S. K. and Wyner, A. (2017). A hierarchical Bayesian model of pitch framing.
  Journal of Quantitative Analysis in Sports, 13(3):95–112.

Franks, A. M., D’Amour, A., Cervone, D., and Bornn, L. (2016). Meta-analytics: tools for
  understanding the statistical properties of sports metrics. Journal of Quantitative Analysis
  in Sports, 12(4). arXiv:1609.09830.


                                               33
Gao, L. L., Bien, J., and Witten, D. (2024). Selective inference for hierarchical clustering.
  Journal of the American Statistical Association, 119(545):332–342.

Gramacy, R. B., Jensen, S. T., and Taddy, M. (2013). Estimating player contribution in
  hockey with regularized logistic regression. Journal of Quantitative Analysis in Sports,
  9(1):97–111.

Guan, T., Cao, J., and Swartz, T. B. (2023). Parking the bus. Journal of Quantitative
  Analysis in Sports, 19(4):263–272.

Guan, T., Sarkar, S., and Swartz, T. B. (2024). Comparison of individual playing styles in
  football. Journal of Quantitative Analysis in Sports, 20(4):351–364.

Guan, T. and Swartz, T. B. (2024). Acceleration and age in soccer. International Journal
  of Sports Science & Coaching, 19(3):1035–1041.

Kapoor, S. and Narayanan, A. (2023). Leakage and the reproducibility crisis in machine-
  learning-based science. Patterns, 4(9):100804.

Katahira, K., Oba, T., and Toyama, A. (2024). Does the reliability of computational mod-
  els truly improve with hierarchical modeling? Some recommendations and considera-
  tions for the assessment of model parameter reliability. Psychonomic Bulletin & Review,
  31(6):2465–2486.

Kharrat, T., McHale, I. G., and López Peña, J. (2020). Plus–minus player ratings for soccer.
  European Journal of Operational Research, 283(2):726–736.

Kline, P., Saggio, R., and Sølvsten, M. (2020). Leave-out estimation of variance components.
  Econometrica, 88(5):1859–1898.

Kriegeskorte, N., Simmons, W. K., Bellgowan, P. S. F., and Baker, C. I. (2009). Circular
  analysis in systems neuroscience: the dangers of double dipping. Nature Neuroscience,
  12(5):535–540.

                                             34
Leiner, J., Duan, B., Wasserman, L., and Ramdas, A. (2025). Data fission: Splitting a single
  data point. Journal of the American Statistical Association, 120(549):135–146.

Morris, C. N. (1983). Parametric empirical Bayes inference: Theory and applications. Jour-
  nal of the American Statistical Association, 78(381):47–55.

Scholtes, A. and Karakuş, O. (2024). Bayes-xG: player and position correction on expected
  goals (xG) using Bayesian hierarchical approach. Frontiers in Sports and Active Living,
  6:1348983.

Shaw, L. (2020). LaurieOnTracking: code for working with Metrica tracking and event
  data. GitHub repository, Friends-of-Tracking-Data-FoTD. Includes the expected posses-
  sion value grid EPV grid.csv (added June 2020).

Sill, J. (2010). Improved NBA adjusted +/- using regularization and out-of-sample testing.
  In MIT Sloan Sports Analytics Conference.

Van Roy, M., Robberechts, P., Decroos, T., and Davis, J. (2020). Valuing on-the-ball actions
  in soccer: a critical comparison of xT and VAEP. In Proceedings of the AAAI-20 Workshop
  on Artificial Intelligence in Team Sports. https://tomdecroos.github.io/reports/x
  t_vs_vaep.pdf.

Wu, L. and Swartz, T. (2023). Evaluation of off-the-ball actions in soccer. Statistica Applicata
  – Italian Journal of Applied Statistics, 35(2).

Yurko, R., Ventura, S., and Horowitz, M. (2019). nflWAR: a reproducible method for offen-
  sive player evaluation in football. Journal of Quantitative Analysis in Sports, 15(3):163–
  183.




                                              35
   Supplementary Material for “Model-estimation error
    and the reliability of model-derived player metrics:
          evidence from soccer and basketball”
                               Tianyu Guan*
          Department of Mathematics and Statistics, York University,
           Toronto, Canada, and TY Sports Analytics Inc., Canada
                                    Yang Zhou
                          TY Sports Analytics Inc., Canada
                            and Haixu Wang
       Department of Mathematics and Statistics, University of Calgary,
                            Calgary, Canada


Numbers with the prefix S (sections, equations, results, figures, tables) refer to this Supple-
ment; numbers without it refer to the main text.



S1      Further theory and proofs

S1.1     Three reliability estimands

“Reliability” of a model-derived metric can mean three different things, and the estimator
that is correct for one is not correct for the others (Table S1).
   The fit-once split-half corresponds to none of the three. It differs from T2 in the direction
of the leakage, above it when estimation error shared by the two halves is counted as signal
and below it under negative leakage, and it is not T1 because the model was fitted on
the evaluation data. Under T1 the two halves still share one set of fitted parameters; the
  * Corresponding author. Email: tguan@yorku.ca.




                                               S1
                Table S1: Three reliability estimands for a model-derived metric.
      Estimand                         Question                          Correct estimation
T1    Instrument reliability           The model is fitted outside       Score both halves with the
                                       the evaluation data (another      fixed model; there is no
                                       season, say) and treated as a     within-sample leakage (λ =
                                       fixed measurement tool. How       0).
                                       consistent is the tool across
                                       two halves?
T2    Pipeline reliability (primary)   The model is fitted on the sea-   Refit per half (or cross-fit,
                                       son’s own data and the met-       under the condition of Sec-
                                       ric computed from it, as a        tion 4.3) for the half-season
                                       practitioner does. How much       version; the model-based re-
                                       of the players’ ordering would    run estimator (Section S1.6)
                                       repeat if the whole pipeline      for the full-season version.
                                       were rerun on an independent
                                       season?
T3    Skill reliability                Reliability of true skill under   Computable only in a gener-
                                       an ideal model without esti-      ative model (simulation); real
                                       mation error.                     data give bounds.


consequences of that sharing are a matter of validity (a systematically wrong instrument),
not of reliability, and should be reported as such.
     Two versions of T2 are distinguished by sample size. The half-season pipeline reliability,
T 2half , is the correlation of the metric between two independent half-seasons; it is what a
split-half correlation of refit-per-half metrics estimates. The full-season pipeline reliability,
T 2full , is the correlation between two independent full seasons with the whole pipeline rerun
on each; it is the quantity a user of the published metric cares about, and it cannot be ob-
served from one season. Section S1.4 shows when the Spearman–Brown formula extrapolates
correctly from T 2half to T 2full , and Section S1.6 gives an estimator that does not rely on that
extrapolation.


S1.2      Estimators of the leakage weight

The quantity that organizes the theory is the leakage weight λ: the share of one half’s
metric that is determined by the other half’s data through the fitted model. In the Gaussian


                                                  S2
random-effects model it has a closed form (Section 4.1): λ = 0 for refit per half, λ = α/2 for
an α-type metric under fit-once without shrinkage, and λ = 1/2 for a plug-in metric under
fit-once. For an arbitrary pipeline it is estimated in one of three ways.

  The perturbation estimate adds a small perturbation to a player’s half-2 outcomes, refits

   the fit-once model and records the change in the player’s half-1 metric, and conversely, so
   that it needs two fits for every perturbed player; it recovers λ exactly only in the linear
   model with the hyperparameters and shrinkage weights held fixed (Supplement S2.8);
   our implementation re-estimates them, so it measures the full-pipeline sensitivity, and
   we use it only in the simulations.

  The resampling estimate λ̂, the registered estimator of the case studies, which we call

   the cross-half sensitivity diagnostic, resamples only the games of half 2, refits the fit-once
   model, and records the variance across draws of each player’s half-1 metric, Viother ; it then
   resamples only the games of half 1, refits, and records the variance of the half-1 metric
   computed on the resampled half 1, Viown . The estimate is

                                               p
                                                 Viother
                                     λ̂i = p        p       ,                               (S1)
                                            Viown + Viother

   summarized by the median over the included players. It is non-negative by construction
   and measures the sensitivity of a player’s metric to the other half’s data. Supplement S2.5
   shows by simulation that this sensitivity is not the same thing as the covariance that
   biases a split-half correlation: λ̂ has a floor above zero even when nothing leaks, and it
   carries no sign.

  The covariance leakage diagnostic (Supplement S3.8; exploratory) uses the same draws to

   estimate the signed covariance between a player’s two half metrics that fit-once induces.
   Computed together with λ̂ it needs no further fits; both require 2D fits for D draws, 40
   for the registered D = 20, in addition to the full-season fit, against two fits for refit per
   half.

                                              S3
S1.3     Shrinkage and the scope of the extreme cases

Shrinkage. Shrinking the player parameter toward a constant lowers the weight of θ̂ in
                                
the metric, λ = βBf / 2(βBf + γ) . Shrinkage therefore reduces leakage when γ > 0, but
does not change the λ of a plug-in metric, which is 1/2 whatever Bf ; with idiosyncratic
noise the scale still affects the correlation. It also puts the half-season and the full-season
metric on different scales, ah = βBh + γ and af = βBf + γ, with ah < af for β > 0 and the
reverse for an above-expected metric (β < 0), which matters for extrapolation (Section S1.4).
Shrinkage toward similar players, as under a conditional autoregressive prior, makes the prior
mean itself a function of other players’ data and introduces a component common to several
players; that case is outside the present model.

Remark S1 (scope of the extreme cases). Statements (iii) and (iv) of Corollary 1 take the
shrinkage factors as given. If the shrinkage strength is itself estimated from the data, as
in empirical Bayes, a season without true player differences gives τ̂ 2 ≈ 0, the fitted player
parameters collapse to the common mean, and the leakage disappears with them. The
overstatement is therefore bounded by how much sampling noise the fitted parameters retain,
which depends on whether the shrinkage strength is fixed, absent, or estimated; Section 5
exhibits both regimes.



S1.4     Shrinkage and full-season extrapolation

A split-half correlation is a half-season quantity. The reliability a user cares about is that
of the published, full-season metric, T 2full , and the usual route from one to the other is the
Spearman–Brown formula SB(r) = 2r/(1 + r).

Proposition S1 (Spearman–Brown under shrinkage). Let af = βBf + γ and ah = βBh + γ.
The true reliability of the full-season metric, the correlation between two independent full
seasons of the same players, and the Spearman–Brown extrapolation of the refit-per-half



                                              S4
Figure S1: Fit-once split-half correlation as a function of the leakage weight λ: closed form
(6) with ω 2 = 0 and v = 1, for τ 2 /v ∈ {0, 0.25, 1, 4}. Dotted lines mark the true half-season
reliability τ 2 /(τ 2 + v), recovered at λ = 0 (refit per half). With no true signal (τ 2 = 0)
the fit-once correlation still reaches 1 at λ = 1/2. An α-type metric has λ = α/2, a plug-in
metric λ = 1/2. Source: reports/r0/fig r0 inflation vs leakage.

split-half are

                                     τ2                                            τ2
                 Rfull =                            ,    SB(rrefit ) =                            .   (S2)
                           τ 2 + v/2 + ω 2 /(2a2f )                      τ 2 + v/2 + ω 2 /(2a2h )

Without shrinkage (ah = af ) or without idiosyncratic noise (ω 2 = 0) the extrapolation is
exact. With β > 0, γ ≥ 0, shrinkage (so that Bh < Bf ) and ω 2 > 0, 0 < ah < af and
SB(rrefit ) < Rfull : the extrapolation is conservative.

   The two expressions differ only in the idiosyncratic term, which is scaled by the half-
season and the full-season scale of the metric respectively. The direction depends on the
sign of β. For an above-expected metric with a player component (β < 0, γ = 1), a =
γ + βB decreases with the shrinkage factor, so ah > af and, when ω 2 > 0, the extrapolation
is optimistic instead. In the example of Supplement S2.9 (plug-in metric with shrinkage,
ω 2 = v/4, τ 2 = v/2) the extrapolation gives 0.235 against a true full-season reliability of

                                                        S5
0.333. The remedy is not to extrapolate but to estimate the full-season reliability directly
(Section S1.6). Applied to the fit-once correlation, Spearman–Brown inherits its bias, so
that under positive leakage “stabilization points”, the sample sizes at which a metric is said
to reach a target reliability, come out too small, and under negative leakage too large or
undefined.


S1.5      Coverage of the fixed-model bootstrap

Consider the full-season metric Mfull = β θ̂ + γ ȳ + w̄, with θ̂ fitted on the whole season,
and an interval for its expectation given the player’s skill, E[Mfull | θ] = af θ. This is the
epistemic target of Section 3.5: the interval is meant to cover what the metric would be
without sampling and estimation error, a pipeline expectation that can be shrunken and is
not the true skill θ, nor the realized value of a future season.

Proposition S2 (what a fixed-model bootstrap misses). Given θ, the sampling variance of
the full-season metric under resampling of the season with refitting is


                                Var(Mfull | θ) = a2f v/2 + ω 2 /2.                        (S3)


A fixed-model bootstrap, which holds θ̂ fixed and resamples only the observations, has limiting
variance γ 2 v/2 + ω 2 /2. Under a normal approximation the actual coverage of its nominal
1 − α0 interval is                             s                 !
                                                   γ 2v + ω2
                                2 Φ z1−α0 /2                         − 1.                 (S4)
                                                   a2f v + ω 2

     For a plug-in metric (β = 1, γ = 0, so af = Bf ) the coverage of a nominal 95% interval
is
                                       q                   
                               2 Φ 1.96 ω 2 /(Bf2 v + ω 2 ) − 1,

                                            p
and without shrinkage (Bf = 1) it is 2Φ(1.96 ω 2 /(v + ω 2 ))−1, which does not depend on τ 2 :
about 0.62 when ω 2 = v/4 and 0.83 when ω 2 = v (Figure S2, right). With shrinkage Bf < 1


                                               S6
Figure S2: Plug-in metric (β = 1, γ = 0, λ = 1/2), closed forms without shrink-
age (Bf = Bh = 1). Left: fit-once and refit-per-half split-half correlations against the
ratio of idiosyncratic to estimation noise, ω 2 /v, for τ 2 /v ∈ {0.25, 1}; fit-once counts
the estimation noise as signal, and the gap to refit is largest when idiosyncratic noise
is small.p Right: actual coverage of a nominal 95% fixed-model bootstrap interval,
2Φ(1.96 ω 2 /(v + ω 2 )) − 1, independent of τ 2 ; the dotted line is the nominal level. Source:
reports/r0/fig r0 plugin reliability and coverage.

the coverage is higher, and it depends on τ 2 through Bf . At the other extreme, a metric that
is the fitted parameter (α = 1, ω 2 = 0) has a fixed-model interval of zero width and coverage
zero. A refit bootstrap, which refits θ̂ on each resample with the hyperparameters held fixed,
captures the full variance (if they are re-estimated by moments in each draw, Proposition S4
applies) a2f v/2+ω 2 /2; its Monte Carlo coverage in Supplement S2.9 is 0.94–0.95, the shortfall
coming from the finite number of observations behind each standard error.
   Two further habits deserve a warning. Checking whether the two halves’ 95% intervals
overlap is not a test: when the true values are equal and the standard errors are equal and
                                                           √
correct, the two intervals overlap with probability 2Φ(1.96 2) − 1 = 0.994, a test at level
about 0.6%. And with few observations per half the bootstrap standard errors are themselves
noisy, which pushes the Monte Carlo Var(z) a few per cent above 1 even when everything is
done correctly (Supplement S2.9).




                                              S7
S1.6     Full-season reliability: the model-based rerun estimator

T 2full , the correlation of the published metric between two independent seasons with the
whole pipeline rerun on each, is the quantity of interest and cannot be observed from one
season. Three estimators are candidates.

(1) Spearman–Brown applied to the refit-per-half split-half: exact only when the half and
     the full metric are on the same scale or there is no idiosyncratic noise (ω 2 = 0); con-
     servative under shrinkage for β > 0 with idiosyncratic noise, optimistic for β < 0
     (Proposition S1).

(2) Discrimination in the sense of Franks et al. (2016), 1 − Varboot / Var(M ), one minus
     the average bootstrap variance of the metric over its variance across players: with a
     fixed-model bootstrap it overstates in the same way as fit-once; with a refit bootstrap it
     is close but slightly optimistic, and unstable when the true signal is near zero, because
     resampling perturbs the estimated shrinkage hyperparameters (Supplement S2.4).

(3) Model-based rerun. Estimate the generative model from the observed season: the league-
     level parameters, and the between-player spread of the player parameters de-shrunk,
     that is, the variance of the per-player maximum-likelihood estimates minus their mean
     sampling variance. Draw a new set of players from that spread, simulate two indepen-
     dent full seasons with the observed exposures, run the whole pipeline on each, correlate,
     and average over a few simulations (Supplement S2.8).

The third estimator requires the generative model to be correctly specified, the exposure
structure to be reproduced, and the player spread to be de-shrunk, since the spread of the
shrunk estimates understates it. Where the metric’s own model is generative, as a possession-
value model is, the rerun uses that model directly. Its behavior under misspecification is
not covered by the theory and remains to be studied; in the case studies it is a registered
exploratory analysis.


                                              S8
S1.7     First-order theory: assumptions, the size of leakage and the

         diagnostics

Let the two halves D1 , D2 be independent given the true parameter θ∗ , and let θ̂(DS ) be the
estimator of θ, of any dimension and possibly including player-specific components, fitted on
the game set S. The metric of player i in half k is Mik = gi (θ̂, Dk ).

Assumption S1 (asymptotic linearity with matching first-order terms). θ̂(Dk ) − θ∗ = ϕk +
Rk and θ̂(D1 ∪ D2 ) − θ∗ = 12 (ϕ1 + ϕ2 ) + R12 , where ϕk depends only on half k (a sum of
influence functions), has mean zero and variance Vk , and the remainders Rk and R12 are of
order o(n−1/2 ) in L2 in the directions of the metric gradients, through the total remainder
of Assumption S2. Convergence in probability would not suffice for the moment expansions:
                                           √
Rn = 1{U < 1/n} with U uniform satisfies n Rn →p 0, but E[Rn2 ] = 1/n. The same ϕk
enter the half-season and the full-season fits. Shrinkage whose strength depends on the sample
size (empirical Bayes, fixed pseudo-counts) does not violate the assumption: its conditional
bias bS , of order 1/nS and varying with the players’ parameters, is part of the remainder. For
adaptive trees and early stopping no such analytical result is available, and the assumption
is an assumption. The conditional bias is, however, of the same order as the leakage in
second moments across players and contributes to the scale term of Section S1.10, whose
exact decomposition does not need Assumption S1.

Assumption S2 (differentiable metric). Mik = mik + G⊤
                                                    ik ϕ(S) + Rik , where ϕ(S) is the first-

order term of the fit used (ϕk for a fit on half k, 21 (ϕ1 + ϕ2 ) for the full season), mik =
gi (θ∗ , Dk ) is the metric scored with the true model, which contains only true differences
and the half ’s sampling noise, and Gik = lim E[∇θ gi (θ∗ , Dk )] is a deterministic limiting
gradient. The total remainder Rik collects the estimator’s remainder in the direction of
the gradient, G⊤                                                                     ∗
               ik RS , the deviation of the random gradient from its limit, (∇θ gi (θ , Dk ) −

Gik )⊤ (θ̂ − θ∗ ), and the curvature terms, and satisfies supi E[Rik
                                                                  2
                                                                     ] = o(1/n); when each player
                                                                                         2
has a parameter, the bound is required on the scale of the player’s own data, supi ni E[Rik ]→

                                               S9
                                                           2
0. By the Cauchy–Schwarz inequality, | Cov(Rik , X)| ≤ (E[Rik ] Var X)1/2 = o(1/n) for
X ∈ {mik′ , G⊤
             ik′ ϕ}, whose variances are O(1/n), so the remainder contributes o(1/n) to

every covariance in (10) and Proposition 5, an order below the leakage.

                               refit
   Under the two assumptions, Mik    ≈ mik + G⊤          once
                                              ik ϕk and Mik   ≈ mik + 21 G⊤
                                                                          ik (ϕ1 + ϕ2 ).

   The first two terms of (10) are the influence of the player’s own data: the player’s half-
1 observations move θ̂, and θ̂ enters the player’s half-2 metric. The third is the shared
estimation noise. Under refit per half each half has its own ϕk and all three vanish. For
a correlation across players, centering removes the error component common to all players
(Assumption C of Supplement S1.11 states the cross-player approximation); equal ci for all
players still produce leakage unless they come from a common error: writing G̃ik = Gik − Ḡk
for the gradient centered at the player average, the increase in the split-half covariance is
     P
P −1 i c̃i , with c̃i obtained from (10) by replacing G with G̃. Model error that moves all
players in the same direction does not enter the split-half correlation, but it does enter every
player’s interval (Proposition 5). In the model of Section 4.1 without shrinkage, ϕk = ek ,
G = β and ci = βγv + 12 β 2 v = 2pq v, the covariance increment of Proposition 1.

Proposition S3 (when leakage is negligible). Let there be P players with n observations per
player and half. (1) If the model has only league-level parameters of fixed dimension, each
player is a share 1/P of the data, Cov(ϕk , mik ) and Vk are O(1/(P n)), and c̃i = O(v/P ). If,
in addition, (a) the refit metrics are non-degenerate across players, Vrefit ≥ v0 for some v0 > 0
that does not depend on P (a positive lower bound on the players’ signal variance or on their
conditional variance), and (b) the sample moments across players concentrate around their
expectations, for which it suffices that, given the estimation error of the common parameters,
the players’ errors are weakly dependent, for example correlated only within teams with the
number of teams growing with P , then the fit-once and refit-per-half sample correlations differ
by op (1) as P → ∞, provided the scale term s and the contributions of the total remainder of
Assumption S2 to the moments across players vanish, as they do under asymptotic linearity
in the P n observations of a half. If, in addition, s and these contributions are O(1/(P n)), for

                                              S10
example when the conditional bias of the estimator is of order 1/(P n), the ratios of expected
moments differ by O(1/(P n))/v0 . (2) If the model has player-specific parameters, or is
flexible enough to identify players from their features, Gik lies in directions whose estimation
error comes mainly from the player’s own data, both quantities are O(1/n) = O(v) in those
directions, and the leakage is of the same order as the sampling noise.

   Both conditions are needed: with a single league coefficient whose true value is zero,
covariance and variance both vanish at rate 1/(P n) and the fit-once correlation stays at one
(proof in Supplement S1.11). The rate needs more than asymptotic linearity: an extra bias
of order (P n)−3/4 , which leaves the estimator asymptotically linear, gives a scale term, and a
difference of the correlations, of that order; and the remainder condition of Assumption S2,
stated on the per-player scale 1/n, must hold on the scale 1/(P n) of the league-level moments
for the rate to follow.


The sign criterion. In words, leakage is of the order of the sampling noise when the
metric’s gradient falls on parameters that are estimated mainly from the player’s own data,
and negligible for a league-level model of fixed dimension; Proposition S3 gives orders of
magnitude, not an equivalence, and leakage can still be small in the first case if the gradient
vanishes or the terms of (10) cancel. Its sign is governed by Proposition 6: for a value-type
metric, or a model whose features identify the player, good outcomes of the player typically
raise the fitted parameter and the parameter raises the metric, so Ai ≥ 0 (zero for a pure
plug-in metric, γ = 0, whose leakage is the shared term 21 Hi ) and ci = Ai + 12 Hi > 0 (a
metric built from differences of predicted values or against a replacement baseline need not
have a positive gradient everywhere, and its sign has to be checked); for an above-expected
metric the player component of θ̂ enters the metric with the opposite sign (Gi < 0) while the
player’s own outcomes enter mik positively, so Ai < 0, and the negative leakage of Section 4.3
is recovered if Ai < − 12 Hi , that is, if the player’s own data dominate the estimation error
of that component. For each player, given the players’ parameters, the same condition fixes


                                              S11
the direction of both errors, because the variance missed by a fixed-model bootstrap is twice
the conditional fit-once covariance increment; across players, the direction of the correlation
also depends on the scale term (Corollary 2). The algebra is not new. A split-half covariance
computed from fitted metrics is a quadratic form in estimated parameters, and the bias of
such plug-in quadratic forms, tr(A Var[β̂]) for a form β̂ ⊤ Aβ̂, can be positive or negative
because A need not be positive semi-definite (Kline et al., 2020); shared estimation error
depressing a plug-in correlation, even below zero, is the limited-mobility bias of Andrews
et al. (2008). In a pipeline that is linear in the observations, the noise part of the fit-
once increment of the split-half covariance is exactly such a plug-in bias, tr(QΣ); when the
shrinkage changes between the half-season and the full-season fit, the mean part adds the
scale term s of Corollary 2. The noise part is a sum over games of the direct loadings of a
player’s observations on one half metric and their loadings, through the shared estimate, on
the other, weighted by the within-game covariance (Corollary S1 in Supplement S1.11). The
sign criterion is the special case of this general result for model-derived player metrics; what
it adds is the closed-form consequence for the reliability, which is a ratio of two such forms;
a criterion that can usually be anticipated from the construction of a metric, provided the
player’s own data dominate the estimation error of the component that enters it; and the
consequences for intervals and for the self-check of Section 4.2.
   Three consequences follow. First, δik is not centered over players, so model error common
to all players enters every player’s interval even though it cancels in a correlation across
players; a league-level metric can therefore have no leakage in its split-half correlation and
still have fixed-model intervals that are too narrow, if G⊤ V G is not small relative to Var(m).
Section S2.6 finds, however, that a league-level gradient-boosting model fitted on context
features alone produces no such narrowing in simulation, and the mechanism behind the
excess of the fixed-model Var(z) over one for xT and VAEP in Section 7 (1.60 and 1.38; 1.33
in the registered VAEP run) (in the point estimates; for xT the excess is not robust to team
clustering and heavy tails, Section 7.4) is not settled; candidates are a multiplicative change


                                              S12
of scale common to all players, such as a rescaling of the xT value grid, which enters each
player’s variance without changing the correlation, and noise in a high-dimensional league
model that affects only players in particular positions. Second, for a low-dimensional model
fitted on many observations the first term of δ is small and its sign is decided by the second:
when the metric loads negatively on a player-specific parameter, as an above-expected metric
does on a shooter offset, G⊤ Cov(ϕ, m) < 0, because refitting the offset absorbs part of the
player’s own luck, and the fixed-model variance is, if anything, too large. Whether fixed-
model intervals are too narrow therefore depends on the effective dimension of the model
relative to the data and on how the metric loads on player-specific parameters; Proposition 5
gives the missing variance, and in the Gaussian random-effects model δ = (a2h − γ 2 ) v, which
is β 2 v + 2βγv without shrinkage, the half-season version of the gap of Proposition S2. Third,
under the usual conditions for the cluster bootstrap (Field and Welsh, 2007) (independent
games, a growing number of games, and a pipeline that is asymptotically linear in the
game contributions, as smooth M-estimators are), the refit bootstrap captures the missing
variance, in the spirit of work on uncertainty after model selection, where Efron (2014)
bootstraps the whole procedure and smooths the estimator by bagging, noting that the
ordinary bootstrap can be unreliable for intervals after selection; in sports, Brill et al. (2025)
refit their models in every bootstrap draw; pipelines with data-dependent tuning such as
early stopping fall outside these conditions. Such tuning must at least be implemented
correctly in each resample: a validation set drawn from a bootstrap sample must not contain
copies of the training rows (deviation 8, Supplement S4). Under the frequency-weighted
bootstrap that replaces it, the refit standard errors of the Premier League VAEP metrics
give Var(z) of 0.98 and 0.86, while those of the replication’s league-level VAEP remain large
relative to the half-season variation (Supplement S5); in simulation, holding the tuning fixed
came closest to nominal coverage, but the design could not tell the pipeline target from the
target conditional on the tuning, and freezing a data-chosen hyperparameter does not by
itself give valid inference conditional on the selection (Supplement S2.7). These bootstrap


                                               S13
conditions are cited, not proved here.
   The two diagnostics of Section 3.6 can be placed in this framework. Under Assump-
tions S1 and S2, the bootstrap conditions above and a growing number of draws, the covari-
                                                                     ¯ Its reconstruction of
ance leakage diagnostic estimates the first-order leakage covariance c̃.
the refit correlation additionally relies on the symmetric identity of Proposition 4 (variance
loss equals covariance gain), which fails across players under shrinkage or boosting, because
of the scale term of Section S1.10 and because the conditional terms differ when the estima-
tion variance is not proportional to 1/n (Section S2.6). We therefore report the covariance
increment and its share of the between-half covariance as the diagnostic’s output, and the
reconstructed gap only for reference. The cross-half sensitivity diagnostic λ̂ measures a sen-
sitivity of the form G⊤ Vk′ G, uncentred and without the covariance term with m; that is
why it has a floor without leakage and carries no sign. Because it is a ratio of standard
deviations, league-level estimation noise of variance O(1/(P n)) alone gives it a floor of order
                   √
P −1/2 (about 1/(2 P ) for a metric that subtracts a fitted league mean, 0.03 for P = 300),
while the leakage in the split-half correlation is then O(1/P ), or zero after centering.


S1.8     Resampling under a data-estimated prior variance

Bootstrapping an empirical-Bayes model in order to carry the uncertainty of its estimated
hyperparameters into the intervals goes back to Laird and Louis (1987), and Carlin and
Gelfand (1990) show that empirical-Bayes intervals that ignore it are too short. The point
here is different: resampling games with replacement also biases the moment estimate of the
hyperparameter itself.


The bootstrap and a data-estimated prior variance. Let the between-player vari-
ance be estimated by moments, σ̂ 2 = Vari (δ̂i ) − 1/Ii , where δ̂i is player i’s one-step offset
and 1/Ii its nominal sampling variance. In a bootstrap sample game g appears kg times, ap-
                                                             P
proximately Poisson(1). A player’s information is counted as g kg Ig , but the residuals are


                                              S14
                           P              P      2                  2
duplicated as well, Var(    g kg rg ) =       g kg Var(rg ), and E[k ]/E[k] = 2: the actual sampling

variance of δ̂i is about twice its nominal value, and the moment estimator counts the excess,
about 1/I, as between-player variance.

Proposition S4 (bootstrap inflation of a moment-estimated prior variance). If the prior
variance of player offsets is estimated by moments, the game bootstrap with replacement
                                                                                2
inflates it by about 1/I, the mean over players of the inverse information: E[σ̂boot ] ≈ σ 2 +1/I.
The inflation grows with 1/I relative to σ 2 , that is, with fewer events per player and smaller
true differences.

   A mechanism, not part of the proposition: a larger σ̂ 2∗ gives a larger shrinkage factor,
the offsets absorb more of the residual, and an above-expected metric M ∗ = (1 − B ∗ )R∗
then tends to vary less across draws, so that its refit-bootstrap standard errors tend to be
too small; whether they are depends also on the variability of B ∗ and its covariance with
R∗ . In the pre-registered replication of Section 8 the increase of the prior variance under
the bootstrap was 0.82 to 1.06 times 1/I for the four offset fits, as predicted (C5), but the
refit-bootstrap Var(z) of the two offset metrics was 0.711 and 1.062, so the consequence
for the standard errors was not uniform (Supplement S5). Half-sampling avoids duplicated
games but, when the shrinkage strength depends on the sample size, is biased in a direction
set by the sign of β (Supplement Proposition S5); neither scheme is calibrated by default.


S1.9     Resampling when the shrinkage strength depends on the

         sample size

Under empirical-Bayes shrinkage, whether the pseudo-counts are fixed or the prior variance
is estimated from the data, the shrinkage factor depends on the sample size, and this has
consequences for the two resampling schemes used to compute refit standard errors. This
subsection gives first-order arguments in the linear model of Section 4.1; both results hold at
first order under assumptions stated with their proofs in Supplement S1.11. Write Bn for the


                                                   S15
shrinkage factor of a fit on n games, increasing in n, and an = βBn + γ for the corresponding
scale of the metric.


Half-sampling. Half-sampling draws n/2 of a half’s n games without replacement; for a
                                            S        2
mean, the variance of the half-sample mean, n/2 (1 − 12 ) = S 2 /n, already equals that of the
mean of n games, so the finite-population factor needed to rescale the draw-to-draw variance
is 1. For a raw mean the rescaling is exact, but each draw is refitted, with shrinkage factor
Bn/2 rather than Bn and scale an/2 . The true sampling variance of the half-season metric is
a2n v + ω 2 , half-sampling estimates about a2n/2 v + ω 2 , and

                                                    a2n v + ω 2
                                        Var(z) ≈                 ,                        (S5)
                                                   a2n/2 v + ω 2

which lies between 1 and a2n /a2n/2 .

Proposition S5 (half-sampling under sample-size-dependent shrinkage). If the shrinkage
factor increases with the sample size, then (i) for plug-in and value-type metrics (β >
0), an/2 < an , half-sampling underestimates the variance and its intervals are too narrow
(Var(z) > 1); (ii) for above-expected metrics with a player component (β < 0, γ = 1),
an = 1 − |β|Bn , positive for |β|Bn < 1, decreases with n, half-sampling overestimates the
variance and its intervals are too wide (Var(z) < 1); (iii) the bias vanishes without shrinkage
or when ω 2 is large relative to v.

   Two checks against results of Sections 7 and S3.6. For EPVA, halving the training data
reduces the spread of the fitted player make offsets from 0.093 to 0.079–0.081 and that of
the free-throw percentages from 0.070 to 0.061 (Supplement S3.10). These comparisons are
qualitatively consistent with stronger shrinkage on smaller samples. They do not identify
the shrinkage-factor ratio relevant to quarter-season against half-season fits and therefore
do not provide a numerical bound for the half-sampling diagnostic. The observed value of
1.29 is consistent with the direction predicted by Proposition S5, but is not a quantitative


                                                 S16
validation of that proposition. For the soccer passer offsets (σ̂ 2 = 0.144 in the half-season
fit, mean information about 37 per player), Bn ≈ 0.84 and Bn/2 ≈ 0.73, and the prediction is
a value between 0.34 and 1; the observed 0.15 has the predicted direction but lies below the
lower bound, so the linear model understates the size of the bias there (the prior variance
is re-estimated in every draw, the information varies widely across players, and the link is
logistic; none of these has been examined).
   For the soccer shooter offsets (an exploratory, post-hoc check; 50 draws per half), 1/I =
0.832 and 0.914 in the two halves and the half-season moment estimate of σ 2 is at its
lower bound of 0 (−0.054 before truncation), so the bootstrap estimate should be about
−0.054 + 0.832 = 0.78; the bootstrap gives a mean of 0.71 (range 0.22–2.05), an increase
of 0.92 and 0.85 times 1/I in the two halves, while half-sampling gives 0.04 and 0.05, no
increase. The refit-bootstrap Var(z) of 4.67 falls to 1.03 under half-sampling, which has no
duplicates. For the passer offsets, 1/I = 0.027, the moment estimates are 0.144 and 0.164,
and the bootstrap gives 0.187 and 0.191 (half-sampling 0.143 and 0.142); with so small an
1/I the ratio is noisy (1.60 and 1.00), and the effect on Var(z) is correspondingly small.
Sections 8 and S5 test both propositions on independent data with predictions registered in
advance (C5).
   Two corrections suggest themselves: in the bootstrap, computing the nominal sampling
                                     P           P
variance with the duplication counts, g kg2 Ig /( g kg Ig )2 , or holding the prior variance at its
original estimate; and in half-sampling, computing the shrinkage factor from the full-sample
information. The second bootstrap correction brings Var(z) to about one in simulation, but
on real data it brought Var(z) close to one for one of four metrics only (Supplement S3.14);
the others have not been tested on real data. The practical advice of Section 6 does not
depend on them: the standard errors of refit resampling should be checked pipeline by
pipeline, and Propositions S5 and S4 say in which direction to expect a failure.




                                               S17
S1.10      Covariance dominance, the scale term, cross-fitting and the

           z test in general pipelines

Throughout, the halves are symmetric: V1 = V2 = V , Gi1 = Gi2 = Gi , and Cov(ϕk , mik ) is
the same in both halves. Write Ai = G⊤                          ⊤
                                     i Cov(ϕk , mik ) and Hi = Gi V Gi ≥ 0.



The sign of Ai and the sign of entry. When players’ data are independent, Ai contains
only the part of the estimation error that comes from the player’s own data, while Hi
contains all of it; with shocks shared within a game, other players’ data also enter Ai ,
with unknown sign. A positive Ai is therefore sufficient for positive conditional leakage
and a negative Ai necessary for negative leakage; the sign of entry is neither necessary nor
sufficient (Supplement S1.10: an all-linear example in which fit-once gives 3/7 against a true
1/9 although the parameter enters negatively, Remark S2, and an estimator with positive
conditional leakage and a lower fit-once correlation, Remark S5). Because δik is not centered,
a league-level metric can show no leakage in its split-half correlation and still have too narrow
fixed-model intervals if its effective dimension is high relative to the data.


Finite samples in the Gaussian random-effects model. The conditional fit-once co-
variance involves the full-season shrinkage factor Bf and the missing variance the half-season
factor Bh , so that δ = 2c holds exactly only when Bf = Bh ; the same difference produces
the scale term s of Corollary 2 and makes d¯ ̸= c̄ there.


Proposition 6. With symmetric halves, (10) becomes ci = 12 Ai + 12 Ai + 14 G⊤
                                                                            i (2V )Gi =

Ai + 12 Hi , and the missing variance of Proposition 5 is δik = Hi +2Ai = 2ci ; the two directions
follow. Split the first-order error into the part that comes from the player’s own data and
the rest, ϕk = ϕown
                k   + ϕother
                       k     . Then Ai = G⊤      own
                                          i Cov(ϕk   + ϕother
                                                        k     , mik ), while Hi contains the
variance of both parts. The second covariance is 0 only if the players’ data are independent,
as in the Gaussian random-effects model; that mik uses only the player’s own records does
not make it independent of the others’, because team-mates and opponents share the shocks

                                               S18
of a game (score state, opposition, tempo), and with game-level dependence ϕother
                                                                            k     enters Ai
with unknown sign. In the Gaussian random-effects model without other sources, ϕk = Bh ek ,
and an above-expected metric has G = β = −B, mik = (1 − B)θi + eik + wik , so A = −BBh v,
H = B 2 Bh2 v and c = −BBh v(1 − BBh /2), negative because BBh < 2.

Remark S2 (a negative entry without negative leakage). Let ȳk = θ + ek , θ̂k = ȳk + uk and
Mk = ȳk − 12 θ̂, with θ, e1 , e2 , u1 , u2 independent with variances 1, 1, 1, 7, 7, and the full-season
estimate the average of the two half estimates. Under refit per half Mk = 12 (θ + ek − uk )
and rrefit = (1/4)/(9/4) = 1/9. Under fit-once M1 = 21 θ + 34 e1 − 41 e2 − 14 (u1 + u2 ), so
Cov(M1 , M2 ) = 41 − 38 + 78 = 34 , Var(Mk ) = 74 and ronce = 3/7. The parameter enters
negatively, A = − 12 , but most of its estimation noise (uk ) does not come from the player’s
data, H = 14 · 8 = 2, and c = − 21 + 1 = 12 > 0.

Remark S3 (a positive entry without positive leakage). A positive entry does not guarantee
Ai ≥ 0 in a general pipeline. Let G = 1, Var(ϕ) = 1 and m = t − ϕ + ε with ε independent:
the parameter enters positively, but A = −1, H = 1 and c = − 12 . The Gaussian random-
effects model, with independent idiosyncratic noise, excludes such a construction; a general
pipeline does not, and the condition Ai > − 12 Hi of Proposition 6 is needed for either sign of
entry.


Corollary 2: an exact decomposition. Fix the players and the true parameters, and
let µSi = E[Mik
             S
                | true parameters], with S the half-season fit for refit per half and the
full-season fit for fit-once (symmetric halves). The split-half correlation is computed within
                                                               P
each realization across the P players: with M̄k = P −1 i Mik and the centered metrics
                                                            P
M̃ik = Mik − M̄k , the sample covariance is Ĉ = P −1 i M̃i1 M̃i2 and the sample variance
           P
V̂k = P −1 i M̃ik 2
                    . Write C S = E[Ĉ S | ·] and V S = E[V̂kS | ·]. Then

                          1 X                                                  1 X
     C S = Vari (µS ) +       Cov(M̃i1S , M̃i2S | ·),     V S = Vari (µS ) +             S
                                                                                   Var(M̃ik | ·),
                          P i                                                  P i




                                                  S19
with Vari the variance across players with divisor P ; equivalently, the conditional term is
    P
P −1 i Cov(Mi1S , Mi2S | ·) − Cov(M̄1S , M̄2S | ·), and likewise for the variance. Under refit per
half the centered metrics of the two halves depend on different data and are conditionally
independent if the data of the two halves are, so the conditional term of C refit is 0. With
         P                                         P
c̄ = P −1 i Cov(M̃i1once , M̃i2once | ·), d¯ = P −1 i [Var(M̃ik
                                                             refit              once
                                                                   | ·) − Var(M̃ik   | ·)] and s =
Vari (µfull ) − Vari (µhalf ), without any expansion,


                 ∆C = C once − C refit = c̄ + s,         ∆V = V refit − V once = d¯ − s,


and, writing r = C refit /V refit , C once /V once − r = (C refit + c̄ + s − rV refit + rd¯ − rs)/V once =
     ¯
(c̄+rd+(1−r)s)/V once
                      . Here r and C once /V once are ratios of expected moments; with a finite
number of players the expected sample Pearson correlation differs from them in general. At
first order with symmetric halves c̄ ≈ d¯ ≈ Ai + 12 Hi with G replaced by its centered version
G̃ (Assumption C), and the numerator becomes (1 + r)c̄ + (1 − r)s. The conditional terms
are the leakage of Propositions 4 and 6; s is not leakage but the change, with the sample
size, of the spread of the players’ expected outputs.
                           refit
   Centering matters. Let Mik                         once
                                 = ti + Uk + eik and Mik   = ti + 12 (U1 + U2 ) + eik , with
U1 , U2 independent model errors common to all players. The two procedures differ in each
half only by a constant common to all players, so the two sample correlations are equal in
every realization. Without centering, the conditional covariance and variance terms would
be c̄ = d¯ = Var(U )/2 with s = 0, and the formula would wrongly predict an increase; with
centering, U drops out and c̄ = d¯ = 0.
   With a shrinkage factor common to all players, µSi = aS θi up to a constant and s =
(a2f − a2h ) Vari (θ) = Vari (θ) β(Bf − Bh ){β(Bf + Bh ) + 2γ}. Because the shrinkage weakens
as the sample grows (Bf > Bh ), s > 0 for a value-type metric (β > 0), and for an above-
expected metric (β < 0) s < 0 if and only if γ > 12 |β|(Bf + Bh ), which holds for instance
when γ ≥ |β|Bf ; in these cases s has the sign of c̄ and the direction is reinforced. Since



                                                   S20
the exact conditional fit-once covariance is c = βBf γv + 12 β 2 Bf2 v, negative for β < 0 if and
only if γ > 21 |β|Bf , only in the narrow range 12 |β|Bf < γ < 21 |β|(Bf + Bh ), in which the
expectation subtracts more than the player’s own data, do the two signs differ, and there
Proposition 1 gives the direction exactly. With heterogeneous shrinkage the guarantee is
lost: with exposure independent of skill (Layer 1 of Supplement Table S5) s has the sign of
c̄ in every design, but it can be reversed when exposure is correlated with skill (Remark S4).
For early stopping and complexity that changes with the sample size s has no general sign;
its direction has to be checked, as in Supplement Table S5.

Remark S4 (heterogeneous shrinkage). Let two equally weighted groups of players have true
parameters 1 and 2, shrunk towards 0 with prior variance 1, and half-season noise variances
vh = (1/9, 4), so that Bh = (0.9, 0.2) and Bf = (18/19, 1/3). For the plug-in metric M = θ̂,
which enters positively, µhalf = (0.9, 0.4) and µfull = (0.9474, 0.6667): each group’s expected
output is closer to its true value in the full-season fit, yet the variance across groups falls
from 0.0625 to 0.0197, and s = −0.0428 < 0. Here exposure is correlated with skill: the
group with the larger true value has less data and is shrunk more. That shrinkage weakens
for every player does not guarantee the sign of s across players.


Sources of the scale term. At first order

                                                                   
           µSi − Mi (θ∗ ) = G⊤      1     2                       ⊤
                             i bS + 2 tr ∇θ Mi VS + E (Gik − Ḡi ) ϕS + o(1/nS ),




the bias of the estimator, the curvature of the metric, and the covariance between a gradient
that depends on the half’s data (its situations or exposure) and the estimation error. Hence
s is zero when the conditional mean of the metric given the players’ parameters is the same
under half-season and full-season fits; it arises from any conditional bias of the estimator
that varies with the players’ parameters (shrinkage, or the small-sample bias of a maximum-
likelihood offset) and from the curvature of the metric. The remainder is negligible if, across
players, Vari (rS ) = o(1/nS ) and Covi (ti , rS ) = o(1/nS ), with ti the signal common to both

                                              S21
halves; the first-order approximation c̄ ≈ d¯ needs in addition that third-order terms be
o(1/nS ). For an interpolation-type empirical-Bayes metric with prior variance and single-
observation variance 1, bhalf = −vθ and bfull = − v2 θ to first order, so s = v and c̄ = d¯ = v/2:
∆C = 32 v and ∆V = − 21 v. Proposition 1 contains the shrinkage exactly through Bf and Bh ,
and its split-half results are unaffected. The fit-once minus refit discrepancy is therefore not
leakage alone: it also contains the change of shrinkage strength and model complexity with
the sample size. The direct evidence of leakage is the placebo analysis of Supplement S3.6,
where the true reliability is 0 and a non-zero fit-once correlation can only come from the
shared estimation.

Remark S5 (positive leakage, lower correlation). Let θ̂n = (1 + 2/n) ȳn , an estimator that
inflates small-sample estimates by a factor that decreases with the sample size, M = θ̂ + w,
Var θ = Var w = 1, half-seasons of n = 100 with Var(ȳ | θ) = 0.01. Then µhalf = 1.02 θ,
µfull = 1.01 θ and s = 1.0201 − 1.0404 = −0.0203; c̄ = 1.0201 × 0.005 = 0.0051 and
d¯ = 0.0104 − 0.0051 = 0.0053. The numerator is 0.0051 + 0.507 × 0.0053 − 0.493 × 0.0203 =
−0.0022, and ronce − rrefit = −0.0011 (0.506222 against 0.507313): the conditional leakage is
positive, yet the fit-once correlation is lower.

Remark S6 (curvature). Let M = θ̂3 with θ̂ = θ + e, E[e] = E[e3 ] = 0 (for example, e
symmetric) and Var(e) = vS . Then bS = 0, but µS = θ3 + 3θvS : the curvature term 3θvS
differs between the half-season and the full-season fit by 3θ(vh − vf ), varies across players,
and enters s.


Cross-fitting. Under cross-fitting M1 ≈ m1 + G⊤ ϕ2 and M2 ≈ m2 + G⊤ ϕ1 , while under
refit per half Mk ≈ mk + G⊤ ϕk . Since the halves are independent, the covariance of the
two half metrics is Cov(m1 , m2 ) + 2Ai under cross-fitting and Cov(m1 , m2 ) under refit per
half, and each half’s variance is Var(mk ) + Hi against Var(mk ) + Hi + 2Ai . Relative to
refit per half, cross-fitting changes a player’s conditional covariance by 2Ai and each vari-
ance by −2Ai , with no H term. For the correlation across players the centered version


                                               S22
                            P
counts: with Āc = P −1         i (Gi − Ḡ)
                                              ⊤
                                                  Cov(ϕk , mik − m̄k | θ), the expected moments sat-
isfy Ccross − Crefit ≈ 2Āc and Vcross − Vrefit ≈ −2Āc , so that, for ratios of expected moments,
rcross −rrefit = (Crefit +2Āc )/(Vrefit −2Āc )−rrefit ≈ 2(1+rrefit )Āc /Vcross . Under a common first-
order linearization, and when the difference between the conditional means of cross-fitting
and refit per half contributes negligibly to the cross-player second moments, cross-fitting
gives the refit-per-half correlation if and only if Āc = 0, and its bias has the sign of Āc . As
in double/debiased machine learning, where cross-fitting is paired with Neyman-orthogonal
scores (Chernozhukov et al., 2018), cross-fitting needs a condition; here it is a covariance
condition for comparing reliabilities rather than a property of a score. This proviso excludes
score functions whose gradient or curvature depends on the scoring half’s data in a way
correlated with that half’s estimation error: half-season fits make the conditional biases of
the two estimators equal, but not the conditional means of the metric, because the estima-
tion error also enters the metric’s conditional mean through a data-dependent gradient or
curvature of the score, which under refit per half is correlated with the scoring half’s own
data and under cross-fitting is not. In general, with scross = Vari (µcross ) − Vari (µrefit ), the
moments change by ∆C = 2Āc + scross and ∆V = −2Āc + scross , and

                                             2(1 + rrefit )Āc + (1 − rrefit ) scross
                         rcross − rrefit ≈                                            .
                                                              Vcross

In the Gaussian random-effects model the gradient is constant and the curvature zero, so
scross = 0. A random gradient acts on the cross-fit comparison through the conditional means,
that is through scross ; the remainder condition of Assumption S2 controls covariances, does
not bound this term and cannot replace a check of it; for a league-level model of fixed
dimension the player-dependent part of scross is O(1/P ); in the linear model, where the
parameter vector has one component per player and Gi is β in the ith component, centering
gives Āc = (1 − 1/P ) βγBh v (and the centered H term carries the same factor), which is
Proposition 3 up to the finite-P factor. The per-player condition Ai = 0 is not the right



                                                      S23
one: with mik = ti + Uk + eik , Gi = 1 and ϕk = Uk , a model error common to all players,
refit per half gives ti + 2Uk + eik and cross-fitting ti + U1 + U2 + eik ; the two differ in each
half by a constant common to all players, so their sample correlations are equal in every
realization, although Ai = Var(U ) > 0 for every player, while Āc = 0. There is no general
order between cross-fitting and fit-once, which also depends on Hi and s: for the shooter
offsets cross-fitting gives 0.133, fit-once 0.117 and refit per half 0.281; for the Premier League
passer offsets cross-fitting gives −0.856 and fit-once −0.740.


The z test with fit-once metrics. In general,


Mi1once − Mi2once ≈ mi1 − mi2 + (Gi1 − Gi2 )⊤ (θ̂full − θ∗ ) + (difference of the curvature terms).


Only when the two halves’ gradients and curvatures agree does the shared model error cancel,
so that Var(M1 −M2 ) = Var(m1 −m2 ); a fixed-model bootstrap estimates Var(mk ). The z test
on fit-once metrics with fixed-model standard errors therefore gives exactly 1 in the Gaussian
random-effects model with population standard errors, and 1 at first order in general when
the two halves’ gradients agree and the fixed-model bootstrap estimates Var(m) correctly.
The values of 1.44 to 1.79 for the Premier League soccer metrics (Supplement S3.6) show
that the ideal cancellation does not hold in those pipelines; its source (an underestimated
Var(m), asymmetric gradients between the halves, or non-linear remainders) has not been
separated.


Cross-fitting in general pipelines. In a general pipeline, at first order and with sym-
metric halves, cross-fitting changes each player’s conditional covariance by 2Ai and each
variance by −2Ai relative to refit per half (Ai as in Proposition 6 below). Across players,
with the metrics centered in every realization, the expected moments change by ±2Āc , with
          P
Āc = P −1 i (Gi − Ḡ)⊤ Cov(ϕk , mik − m̄k ); provided the two estimators have the same con-
ditional means to first order, cross-fitting gives the refit-per-half correlation if and only if


                                               S24
Āc = 0 (this subsection gives the scale term that enters otherwise and the analogy with
double/debiased machine learning). In the linear model Āc = (1 − 1/P ) βγBh v, and for a
league-level model of fixed dimension Āc = O(1/P ). Identifying players can break the con-
dition but need not: a metric that only reports the fitted player component (γ = 0) satisfies
it in the linear model, and the value-type metrics here did so empirically (Layer 2 value-type
metric with the signature, 0.514 against 0.515; EPVA, 0.482 against 0.486), whereas when
the half’s own data enter the metric and shape the player component fitted on that half, the
covariance can be non-zero (VAEP with player style, 0.319 against 0.202; Section 7).


S1.11      Proofs

Throughout, the notation of Section 4.1 is used, the player index is dropped and µ = 0. The
three noise sources θ, ek and wk are independent.


Lemma 1. Substitute (4) into Mk = β θ̂ + γ ȳk + wk with ȳk = θ + ek and collect the
                                                                            
coefficients of θ, e1 , e2 and wk . Under fit-once, θ̂ = Bf θ + (e1 + e2 )/2 , so M1 = (βBf +
γ) θ + (βBf /2 + γ) e1 + (βBf /2) e2 + w1 and M2 is obtained by exchanging e1 and e2 . Under
refit per half, θ̂1 = Bh (θ + e1 ) and the coefficient of e2 in M1 is zero.


Proposition 1. From (5), Cov(M1 , M2 ) = a2 τ 2 + 2pq v and Var(Mk ) = a2 τ 2 + (p2 + q 2 ) v +
ω 2 . Writing p = a(1 − λ) and q = aλ gives 2pq = a2 κ and p2 + q 2 = a2 (1 − κ) with
κ = 2λ(1 − λ); divide numerator and denominator by a2 .


Corollary 1. (i) Set λ = 0. (ii) In (6), for fixed a, the numerator increases and the denom-
inator decreases in κ, and κ increases in λ on [0, 1/2]. With shrinkage the two estimators also
differ in scale: for β > 0, γ ≥ 0 and Bf ≥ Bh , af ≥ ah > 0, so the idiosyncratic term ω 2 /a2
is no larger under fit-once and the direction is reinforced; for fixed a, ronce − rrefit has the
sign of κ, that is, of pq. (iii) Set τ 2 = 0 and, for the α-type metric without shrinkage, ω 2 = 0
and λ = α/2: r = κ/(1 − κ), which is 0.6 at α = 0.5 (κ = 3/8) and 1 at α = 1 (κ = 1/2); a

                                                S25
metric equal to θ̂i gives two identical half metrics under fit-once. (iv) Set λ = 1/2, κ = 1/2
and a = af = Bf , which gives the term ω 2 /Bf2 ; without shrinkage a = 1.


Proposition S1. Over a full season, ȳ = θ + ē with ē = (e1 + e2 )/2 ∼ N (0, v/2), θ̂ =
Bf ȳ, and the idiosyncratic noise averages to w̄ ∼ N (0, ω 2 /2), so Mfull = af (θ + ē) + w̄.
Two independent full seasons share θ and have independent noise: Cov = a2f τ 2 and Var =
a2f (τ 2 + v/2) + ω 2 /2, whose ratio is Rfull . Under refit per half, Proposition 1 with q = 0 and
p = ah gives rrefit = τ 2 /(τ 2 + v + ω 2 /a2h ), and 2r/(1 + r) has numerator 2τ 2 and denominator
2τ 2 + v + ω 2 /a2h . The two expressions in (S2) differ only in the term ω 2 /a2 ; Bh < Bf and
β > 0 give ah < af .


Proposition S2. By the previous proof, Mfull −af θ = af ē+ w̄, with variance a2f v/2+ω 2 /2.
In a fixed-model bootstrap θ̂ does not change, so only γ ȳ + w̄ varies with the resampled
observations; the bootstrap variances of ē and w̄ converge to v/2 and ω 2 /2, and the bootstrap
variance of the metric to γ 2 v/2 + ω 2 /2. The interval Mfull ± z σ̂boot covers af θ if and only if
|af ē + w̄| ≤ z σ̂boot ; standardizing the left-hand side gives (S4).


Proposition 2. Under refit per half, M1 − M2 = ah (e1 − e2 ) + (w1 − w2 ) has variance
2(a2h v + ω 2 ); the squared standard error of one half is a2h v + ω 2 under a refit bootstrap and
γ 2 v + ω 2 under a fixed-model bootstrap, which gives the first two lines of the table. Under
fit-once, M1 −M2 = (p−q)(e1 −e2 )+(w1 −w2 ) with p−q = γ, so Var(M1 −M2 ) = 2(γ 2 v+ω 2 ),
exactly twice the squared fixed-model standard error. Here a standard error is the sampling
standard deviation that its bootstrap estimates. Standard errors estimated from the data
change these values by a finite-sample factor: for the mean of m independent Gaussian
                                                                                  √
observations per half with a common variance, and the plug-in standard error σ̂k / m (divisor
                                                                         p
m) to which the bootstrap converges as the number of draws grows, z = m/(m − 1) t2m−2
and Var(z) = m/(m − 2) for m > 2.




                                                S26
Negative leakage (Section 4.3). With β = −B, γ = 1 and no shrinkage, Lemma 1 gives
p = 1 − B/2, q = −B/2 and a = 1 − B. Without shrinkage fit-once and refit per half have
the same a; relative to refit, the numerator of (6) changes by 2pq v < 0 and the denominator
by −2pq v > 0, so ronce < rrefit . With shrinkage, B becomes BBf or BBh and the signs are
unchanged: Bf ≥ Bh gives 0 < af ≤ ah , so the idiosyncratic term ω 2 /a2 is no smaller under
fit-once.


Proposition 3. Cross-fitting gives M1 = ah θ + γe1 + βBh e2 + w1 and, symmetrically, M2 :
this is (5) with p = γ and q = βBh , and Proposition 1 applies. Relative to refit per half
(p = ah , q = 0) the numerator gains 2pq v and the denominator has p2 + q 2 = a2h − 2pq,
so the difference has the sign of pq = γβBh and vanishes if and only if γβ = 0. With
τ 2 = ω 2 = 0, γ = 1 and β < 0, write β ′ = |β| Bh : p = 1, q = −β ′ and rcross = 2pq/(p2 + q 2 ) =
−2β ′ /(1 + β ′2 ).


Covariance leakage diagnostic (Sections 3.6 and 4.4). In (5) with the same scale
a for fit-once and refit per half (no shrinkage, or fixed shrinkage with Bf = Bh ), let C
and s1 , s2 be the cross-player covariance and standard deviations of the two fit-once half
metrics, and c̄ = 2pq v the covariance induced by the shared estimation noise. Fit-once has
C = a2 τ 2 + 2pq v and s2k = a2 τ 2 + (p2 + q 2 ) v + ω 2 ; refit per half, with the same a and q = 0,
has covariance a2 τ 2 = C − c̄ and variance a2 τ 2 + a2 v + ω 2 = s2k + c̄, because a2 = p2 + q 2 + 2pq.
Hence, with symmetric halves,
                                                      C − c̄
                                          rrefit =              .                                  (S6)
                                                     s1 s2 + c̄

Resampling only the games of half 2 and refitting the fit-once model changes M1 by q e∗2
and the resampled M2∗ by p e∗2 , whose covariance across draws converges to pq v; the same
operation on half 1 gives the other half of c̄. With shrinkage, af ̸= ah and the reconstruction
returns τ 2 /(τ 2 + v + ω 2 /a2f ) in place of τ 2 /(τ 2 + v + ω 2 /a2h ); the error is confined to the
idiosyncratic term and vanishes when ω 2 = 0.



                                                 S27
Setting and assumptions for Propositions 4–5. The two halves D1 , D2 are indepen-
dent given the true parameter; θ∗ is the probability limit of the estimator θ̂(·); Mik =
gi (θ̂, Dk ). Assumption S1 (asymptotic linearity with matching first-order terms) and As-
sumption S2 (differentiable metric) are stated in the subsection on first-order theory of this
Supplement. Assumption S1 does not exclude estimators whose bias changes with the sam-
ple size: if the strength of regularization or shrinkage depends on the sample size (as for
empirical-Bayes shrinkage with fixed pseudo-counts, where Bf ̸= Bh ), the estimator remains
asymptotically linear, and the half-season and full-season fits differ by a conditional bias of
order 1/n that is part of the remainder. Because it varies with the players’ parameters, this
bias adds a scale term to moments across players (Section S1.10; in the Gaussian random-
effects model a term of the form (a2f − a2h )τ 2 , which Proposition 1 handles exactly). We
add:
   Assumption C (cross-player quantities). The split-half covariance and variances are com-
puted within each realization from the metrics centered over players, and their expectations
are approximated by the variance of the players’ expected values plus the player average of
the conditional (given the true parameters) moments of the centered metrics (Corollary 2);
components common to all players drop out with the centering, and components independent
across players average to constants.
                           refit
   Under the assumptions, Mik    ≈ mik + G⊤          once
                                          ik ϕk and Mik   ≈ mik + 12 G⊤
                                                                      ik (ϕ1 + ϕ2 ).



Proposition 4. The half-1 noise (mi1 and ϕ1 ) is independent of the half-2 noise. Under
fit-once,


  Cov(Mi1once , Mi2once ) = Cov(mi1 , mi2 ) + 21 G⊤
                                                  i2 Cov(ϕ1 , mi1 )


                                                        + 12 G⊤                   1 ⊤
                                                              i1 Cov(ϕ2 , mi2 ) + 4 Gi1 (V1 + V2 )Gi2 ,




where the second and third terms arise because the half-1 data appear both in mi1 and in
1 ⊤
 G ϕ (and symmetrically), and the fourth because both halves share 12 (ϕ1 + ϕ2 ).
2 i2 1
                                                                                                  Under

                                                  S28
refit per half, Mi1 contains only half-1 noise and Mi2 only half-2 noise, so the covariance is
Cov(mi1 , mi2 ) alone (the true differences); subtracting gives (10). For the variances,


                   once
              Var(Mik   ) = Var(mik ) + 41 G⊤                    ⊤
                                            ik (Vk + Vk′ )Gik + Gik Cov(ϕk , mik ),

                    refit
               Var(Mik    ) = Var(mik ) + G⊤              ⊤
                                           ik Vk Gik + 2 Gik Cov(ϕk , mik ),




whose difference is dik ; the symmetric conditions give dik = ci . Across players, the covariance
equals the average conditional covariance plus the covariance of the conditional means; the
part of the shared term that moves all players in the same direction is a random shift common
to every i, which the cross-player covariance removes, leaving the G̃ part (Assumption C).
   Check in the Gaussian random-effects model. In the model of Section 4.1 without shrink-
age, ϕk = ek , mik = (β + γ)θi + γeik + wik and G = β, so ci = βγv + 21 β 2 v = 2pq v with
p = γ + β/2, q = β/2, the covariance increment of Proposition 1, and d = c. With shrink-
age the conditional bias (B − 1)θ changes with the sample size and adds the scale term of
Section S1.10; Proposition 1 remains exact and Proposition 4 is its part conditional on the
players’ parameters.
   Numerical check (Section S2.6). Statement (1), the existence and sign of the covariance
increment, is supported in gradient-boosting and shrinkage pipelines; the symmetric identity
d = c is not, with dV /dC between 0.17 and 1.82, and −0.38 under strong shrinkage, because
across players the moments contain the scale term s and the conditional terms c̄ and d¯ differ
when the estimation variance is not proportional to 1/n (Section S1.10 and Supplement
Table S5).


Proposition S3. Let each half have P players with n observations each, v = O(1/n). (1)
With league-level parameters only, of fixed dimension and with bounded per-observation in-
                               P
fluence functions, ϕk = (P n)−1 j ψ(zj ) with ψ bounded and mean zero, so Vk = O(1/(P n));
                                                                       P                  
player i contributes n of the terms, so Cov(ϕk , mik ) = (P n)−1 Cov      j∈i ψ(zj ), mik   =
                    
O (P n)−1 · n · n−1 ; both are O(1/(P n)) = O(v/P ) and ci = O(v/P ) vanishes as P → ∞

                                               S29
with n fixed. For the correlation, Corollary 2 gives Conce /Vonce − r = (c̄ + rd¯+ (1 − r)s)/Vonce
with |r| ≤ 1. Here c̄ and d¯ are O(1/(P n)), and s and the remainder terms vanish by as-
                                    ¯ − |s| ≥ v0 /2 for P large, so the difference of the ratios
sumption; by (a), Vonce ≥ Vrefit − |d|
                                 ¯ + |s|)/v0 = o(1), and O(1/(P n))/v0 under the addi-
of expected moments is O(|c̄| + |d|
tional rate condition. That condition is not implied by asymptotic linearity: with θ = 1,
θ̂ = 1 + ϕ + N −3/4 for a fit on N observations, Var(ϕ) = 1/N , and Mik = xi θ̂ + wik with
xi = ±1 in equal numbers and independent wik of unit variance, the gradient is determinis-
tic, the metric has no Taylor remainder and Vrefit is bounded below, but with N = P n for a
half, s = [1 + (2N )−3/4 ]2 − [1 + N −3/4 ]2 = Θ(N −3/4 ). The total remainder of Assumption S2
is nevertheless non-zero: it consists of the estimator’s deterministic bias multiplied by the
player-specific coefficient, xi N −3/4 , and this term satisfies the mean-square condition of As-
sumption S2. A sample correlation is a continuous function of the sample covariance and
the two sample variances, uniformly continuous where the variances are at least v0 /2; by
(b) each estimator’s sample moments differ from their expectations by op (1), hence so do its
sample correlations, and the claim follows by subtraction. Without (a) it fails: let xi = ±1
in equal numbers, Mik = xi θ̂ with true coefficient zero, and half estimates θ̂1 , θ̂2 independent
N (0, σ 2 ) with σ 2 = 1/(P n). Fit-once scores both halves with 21 (θ̂1 + θ̂2 ), so the two centered
vectors are identical and the sample correlation is 1; refit per half gives sign(θ̂1 θ̂2 ), with
expectation 0; all expected moments are O(1/(P n)). (2) With a player-specific parameter θi
estimated mainly from the player’s own n observations (or a flexible model whose features
identify the player, so that the fit contains a player component in effect), the estimation error
in the direction of θi has variance O(1/n) and covariance O(1/n) with mik , so ci = O(v),
the order of the sampling noise, and does not vanish with P . (3) The sign of ci = Ai + 12 Hi
is set by the direction in which the player’s own data push the parameter and by the sign
of the metric’s loading on it. For a pure plug-in metric, whose mik does not contain the
half’s own outcomes, Ai = 0 in the linear model and the leakage is the shared term 12 Hi > 0;
for a value-type metric that also contains them, Ai ≥ 0. For an above-expected metric mik


                                                S30
contains the player’s own outcomes and G < 0, so Ai < 0, the dominant term when the
player’s own data dominate.
   Remark. “League-level” does not by itself mean negligible leakage: if the effective di-
mension of a league model grows with the data and the model can distinguish individual
players, as a tree ensemble can through combinations of context features, case (2) applies.


Proposition 5. Holding θ̂ fixed is the generated-regressor problem of two-step estimation
(Pagan, 1984; Murphy and Topel, 1985). The omitted contribution δik includes a covariance
term and can therefore have either sign, depending on how model estimation error enters
the metric; what this paper adds is a reading of that sign from the construction of a player
metric and its consequences for split-half reliability and intervals. The half-versus-half z
test of Section 3.5 is a consistency check of two independent estimates, of the kind reviewed
by Pernot (2022). With θ̂ held fixed, resampling the observations of half k changes only
the dependence of gi (θ̂, Dk∗ ) on the data, and under Assumption S2 its bootstrap variance
converges to Var(mik ) (plus higher-order terms from θ̂ − θ∗ ). The variance of the refit
metric is the expression in the proof of Proposition 4, Var(mik ) + δik with δik = G⊤
                                                                                    ik Vk Gik +

2 G⊤
   ik Cov(ϕk , mik ). The numerator of z has variance equal to the sum of the two refit

variances and the denominator to the sum of the two fixed-model variances; averaging over
players gives the stated approximation for Var(z). Three remarks: δ is not centered, so
model error common to all players enters every player’s interval even when the split-half
correlation shows no leakage (Proposition S3, case 1), provided G⊤ V G is not small relative
to Var(m), which depends on the effective dimension of the model relative to the data; δ is
negative when G⊤ Cov(ϕ, m) < − 21 G⊤ V G, as for an above-expected metric whose refitted
player parameter absorbs part of the player’s own luck; and in the Gaussian random-effects
model δ = (a2h − γ 2 )v, which is β 2 v + 2βγv without shrinkage, the half-season version of the
gap of Proposition S2.
   Numerical check (Section S2.6). The scaling of Proposition S3 and the two sign predic-



                                              S31
tions of Proposition 5 are supported in simulation; a league-level model fitted on context
features alone shows no interval narrowing there, so the excess of the fixed-model Var(z)
over one for xT and VAEP in Section 7 (in the point estimates; for xT the excess is not
robust to team clustering and heavy tails, Section 7.4) is not explained by these results.


Proposition S5. Consider one player and one half of n games, with half-season mean
ȳ = θ + e, Var(e) = v = s2 /n (s2 the per-game variance), and an empirical-Bayes offset with
known prior (µ, σ 2 ), θ̂n = µ + Bn (ȳ − µ), Bn = σ 2 /(σ 2 + s2 /n), increasing in n. The metric
is M = β θ̂n + γ ȳ + w with Var(w) = ω 2 , w independent of e; write an = βBn + γ. Assume
(H1) the prior is fixed, or estimated with error O(1/P ); (H2) the idiosyncratic noise scales
under half-sampling with the same finite-population factor as ȳ; (H3) games are independent
given the player’s state, and n is large enough that the finite-population-corrected variance
of the half-sample mean matches v. Refitted on the n games, M = an (θ + e) + w up to
a constant, so Var(M | θ) = a2n v + ω 2 . A half-sample draws n/2 of the n games without
replacement and refits, with shrinkage factor Bn/2 , so M ∗ = an/2 ȳ ∗ + w∗ + const. Given
                          s2
                                     
the data, Var∗ (ȳ ∗ ) = n/2 1 − n/2
                                  n
                                       = s2 /n, so with a finite-population factor of 1 the raw
mean contributes v (H3), and the idiosyncratic term ω 2 (H2). The half-sampling variance is
therefore about a2n/2 v + ω 2 , and for the z test on refit metrics with half-sampling standard
errors Var(z) ≈ (a2n v + ω 2 )/(a2n/2 v + ω 2 ), between 1 and a2n /a2n/2 . Since Bn > Bn/2 : with
β > 0 and γ ≥ 0, an > an/2 > 0 and Var(z) > 1; with β < 0, γ = 1 and |β|Bn < 1,
0 < an < an/2 and Var(z) < 1; without shrinkage (B ≡ 1) or with ω 2 ≫ v the ratio tends to
1.
     Not covered. If each half-sample re-estimates σ 2 , as the pipelines of this paper do, Bn/2
also varies from draw to draw, which can increase or decrease the half-sampling variance
further, depending on the sampling distribution of σ̂ 2 ; this may be one reason why the
soccer passer offsets fall below the bound implied above. The proposition gives direction
and order of magnitude only.



                                               S32
Proposition S4. Player i has games g, each giving a score residual rig (mean zero at the
                                                                                        P
true offset) and information Iig , with Var(rig ) ≈ Iig . The one-step estimate is δ̂i = g rig /Ii ,
      P
Ii = g Iig , with nominal variance 1/Ii , and the prior variance is estimated by moments
across the included players, σ̂ 2 = Vari (δ̂i ) − 1/Ii . Assume (K1) in the game bootstrap
the counts kg are approximately independent Poisson(1), so Ek = 1, Var k = 1; (K2)
                                                               P          P
each player has enough games for a first-order delta method for g kg rig / g kg Iig ; (K3)
the number of players is large enough that the sampling error of the cross-player variance
can be ignored; (K4) on the original data the moment estimate is approximately unbiased,
                                                      P          P
Vari (δ̂i ) ≈ σ 2 + 1/I. In a bootstrap sample, δ̂i∗ = g kg rig / g kg Iig , and given the data, by
(K1)–(K2),
                                                            P                            2
                                                              g Var(kg ) (rig − δ̂i Iig )   1
                  E∗ [δ̂i∗ ] ≈ δ̂i ,       Var∗ (δ̂i∗ ) ≈                 2
                                                                                           ≈ ,
                                                                        Ii                  Ii
                                       P
while the nominal variance 1/              g kg Iig remains about 1/Ii to first order. By (K3), the cross-

player variance in a bootstrap sample is the original one plus the resampling noise, while the
nominal term is unchanged:


                        E∗ [Vari (δ̂i∗ )] ≈ Vari (δ̂i ) + 1/I,         E∗ [1/I ∗ ] ≈ 1/I,


so that E∗ [σ̂ 2∗ ] ≈ Vari (δ̂i ) = σ̂ 2 + 1/I: relative to the untruncated moment estimate on the
original data the bootstrap raises the prior variance by about 1/I, and by (K4) E[σ̂ 2∗ ] ≈
σ 2 + 1/I. Half-sampling draws without replacement, has no duplicated games, and after
the finite-population factor its nominal and actual variances agree, so it does not inflate the
moment estimate (only the effect of Proposition S5 remains).
   Scope. (K4) holds only approximately when the original moment estimate is near its
lower bound (truncation), and when the numbers of events per game vary strongly between
players, the duplication acts in proportion to information and the ratio of the increase to
1/I departs from 1. Numerical checks: Premier League xG shooter offsets 0.92 and 0.85
(exploratory, 50 draws per half), passer offsets 1.60 and 1.00 (with 1/I = 0.027, noisy);


                                                            S33
Chinese Super League, registered as C5(a), 1.01, 1.06, 0.82 and 1.04.


The sign criterion as a plug-in quadratic-form bias. Stack the observations of both
halves in a vector y with E[y] = µy and Var(y) = Σ; given the players’ states the halves are
independent, so Σ is block diagonal between halves. Let the vector of half-k metrics be linear
in the observations, Mk = Lk y; this holds in the Gaussian random-effects model, for one-step
estimates and for empirical Bayes with fixed shrinkage factors, and at first order for a general
pipeline, with Lk the Jacobian (the gradients G and influence functions of Section 4.4). The
split-half covariance across the P players is a quadratic form, S = P −1 M1⊤ CM2 = y ⊤ Qy with
Q = (2P )−1 (L⊤       ⊤                                                   ⊤
              1 CL2 +L2 CL1 ) and C the centering matrix, so that E[S] = µy Q µy +tr(QΣ),

the starting point of Kline et al. (2020).

Corollary S1 (split-half covariance as a plug-in quadratic form). Under refit per half, Lk
is non-zero only on the observations of half k, so tr(QΣ) = 0 and the expected covariance
contains only the signal µ⊤
                          y Q µy . Under fit-once, Lk loads on the observations of both halves

through the shared estimate, and

                           1 XX                             1 XX ⊤
                tr(QΣ) =            ℓ̃1,i,o Σoo′ ℓ̃2,i,o′ =       ℓ̃    Σg ℓ̃2,i,g ,
                           P i o,o′                         P i g 1,i,g


where o, o′ run over observations, ℓ̃k,i,o is the centered loading of player i’s half-k metric on
observation o, and the second form, with ℓ̃k,i,g the loadings on the observations of game g
and Σg their covariance, holds when games are independent. Observations of the same game
(a player’s actions, his team-mates’ and opponents’) are correlated, and the leakage is a sum
of such game blocks. Only when the within-game covariance is diagonal, or the loadings are
constant within a game, does its sign reduce to that of a single product: for the player’s own
half-1 observations ℓ̃1 is the direct loading p and ℓ̃2 the loading q transmitted through the
shared estimate, so the sign is that of p q: positive for value-type metrics (p, q > 0), negative
for above-expected metrics whose expectation contains the player’s own offset (p > 0 > q),


                                               S34
and negligible for league-level parameters, for which q = O(1/P ). Under the symmetric-half
conditions of Proposition 6, observations that enter both half metrics only through θ̂ (other
players’ data) have ℓ̃1 = ℓ̃2 and contribute ℓ̃⊤ Σg ℓ̃ ≥ 0, part of the shared estimation term
1
  H of Proposition 6, which also contains the estimation error from the player’s own data;
2 i

without equal loadings the contribution ℓ̃⊤
                                          1 Σg ℓ̃2 need not be non-negative. In the Gaussian

random-effects model this is the increment 2pq v of Proposition 1; for a general pipeline it is
ci of Proposition 4. Relative to refit per half, the expected covariance also changes through
the signal part, µ⊤
                  y (Qonce − Qrefit )µy , which is the scale term s of Corollary 2; it vanishes

whenever the two fits give the same cross-player variance of expected metric values, for which
identical loadings on the means, as without shrinkage, are sufficient.

   The reliability is a ratio of two such forms, since the variances in its denominator are
biased under fit-once as well (the variance loss dik of Proposition 4); the closed forms of
Proposition 1 give the ratio, which a single quadratic form does not. The leave-out estimators
of Kline et al. (2020) correct such a form in linear pipelines with known error structure and
would be an alternative to refitting per half for linear empirical-Bayes pipelines; we have not
tested them.



S2      Simulations: designs and full results

The theory for the Gaussian random-effects model is exact in that model and first-order else-
where. This section tests its predictions in three generators of increasing realism (Table S2),
checks the estimators of full-season reliability, examines what the two leakage diagnostics
measure, and verifies the first-order results of Section 4.4. In every layer the truth is the
pipeline reliability of Section S1.1: the correlation of the metric between two independent re-
runs of the whole pipeline on fresh data for the same players, half-season (T 2half ) or full-season
(T 2full ). Generator specifications, seeds and configuration hashes are in Supplement S2.8;
entries below are means over replications with Monte Carlo standard errors in the source


                                                S35
reports.

                             Table S2: The three simulation layers.
Layer    Generator                       Fitted model and metric         Question
L1       Gaussian     random-effects     Hierarchical normal model       Do the closed forms survive
         model of Section 4.1 with       with empirical-Bayes shrink-    heterogeneity and hyperpa-
         heterogeneous exposure and      age; α-type and plug-in met-    rameter estimation?
         estimated hyperparameters       rics
L2       Binary outcomes from a non-     League-level gradient boost-    How large is leakage through
         linear context function plus    ing on context features, with   memorization? Cross-fitting
         a player effect                 or without player-identifying   against fit-once; negative
                                         features;    above-expected     leakage
                                         and value-type metrics
L3       Markov chain over three         Parametric model of the         Does the plug-in prediction
         court zones with player-        same family with shrinkage      λ ≈ 1/2 hold for a non-linear
         specific shooting and finish-   to league rates; an EPVA-       value function?
         ing                             like plug-in metric




S2.1       Layer 1: the Gaussian random-effects model with heteroge-

           neous exposure

Players have lognormal numbers of observations per half (median 60, σlog = 0.8, at least 5),
outcomes y ∼ N (θi , 1), and τ 2 /v ∈ {0, 0.5, 2} with v the half-season sampling variance at the
median exposure; P = 450 players, or 150 in two designs. The α-type design has β = γ = 0.5
and no idiosyncratic noise; the plug-in design has β = 1, γ = 0 and idiosyncratic variance
0.25 per observation. The pipeline estimates µ and τ 2 by moments and shrinks by empirical
Bayes; eight designs, 100 replications each.
     Refit per half is within 0.011 of T 2half in every design. Two cross-fits are computed. The
cross-fit of Section 3.3, which scores each half with the whole model fitted on the other half,
player parameters included, agrees with the truth for the plug-in metric (0.149 against 0.139
and 0.549 against 0.545) and overstates the reliability of the α-type metric by more than fit-
once does (0.658 against a truth of 0.310 and a fit-once value of 0.563; 0.948 against 0.633 and
0.844; 0.635 against 0.303 with P = 150), as Proposition 3 predicts: with γ > 0 the player

                                                 S36
parameters estimated on the other half and the half’s own raw data are correlated across the
two halves. In a homogeneous design with β = γ = 0.5, τ 2 = 0.5, v = 1 and ω 2 = 0 (Bh =
1/3), the closed forms 1/3 (refit per half), 7/9 (cross-fit) and 0.636 (fit-once) are reproduced
by Monte Carlo (0.335, 0.778 and 0.637; 2,000 players, 200 replications). A second variant,
which takes only the hyperparameters µ and τ 2 from the other half and estimates the player
parameters within the half, coincides with refit per half up to O(1/P ) in every design. Fit-
once is inflated as Proposition 1 predicts: from 0.310 to 0.563 and from 0.633 to 0.844 in the
α-type designs with τ 2 /v = 0.5 and 2, and from 0.139 to 0.430 and from 0.545 to 0.821 in the
plug-in designs. The perturbation estimate of the leakage weight agrees with the theoretical
value (0.167 against 0.162 in the α-type design; 0.170 against 0.161 with P = 150; exactly
0.500 for the plug-in metric), and Figure S3 shows the fit-once bias growing with it, the
bias of the whole-model cross-fit large for the α-type and zero for the plug-in metric, and
that of the hyperparameter-only variant at zero. Two further points. With heterogeneous
exposure the cross-player correlation is approximated by pooling the variance components
across players before taking the ratio, r ≈ (a2i τ 2 + 2pi qi vi )/(a2i τ 2 + (p2i + qi2 )vi + ωi2 ), which
reproduces the simulated values within 0.013 (Supplement S2.8). And when there is no
true player variance, the empirical-Bayes estimate τ̂ 2 is close to zero, the fitted parameters
collapse to the mean, and the fit-once inflation almost disappears (0.024 and 0.019 against
truths of −0.009 and 0.006): this is the scope condition of Remark S1, and it is the reason
the extreme values of Corollary 1(iii) appear in Layer 3, where the shrinkage is fixed, and
not here.


S2.2        Layer 2: design and table

Outcomes are Bernoulli with probability expit(f (x) + θi ), where f is a non-linear function
of four context features and θi ∼ N (0, 0.252 ) (zero in the “no skill” designs); 300 players
with about 150 observations per half. The league model is a histogram gradient-boosting
classifier (200 iterations, 31 leaves, at least 20 observations per leaf, no early stopping)


                                                   S37
Figure S3: Layer 1: bias of the fit-once and the two cross-fit split-half correlations relative
to the pipeline reliability T 2half (filled squares: whole-model cross-fit of Section 3.3; open
squares: hyperparameters only), against the perturbation estimate of the leakage weight; one
point per design (eight designs, 100 replications each; bars: Monte Carlo standard errors).
Source: reports/r1/fig r1 l1 bias vs lambda.




Figure S4: Layer 2: half-season split-half correlation of the above-expected metric (left) and
the value-type metric (right) under fit-once, refit per half and cross-fit, with the pipeline
reliability T 2half (first bar of each group), for the five designs; bars: 1.96 Monte Carlo
standard errors. Source: reports/r1/fig r1 l2 leakage sign.

fitted either on the context features alone or with a player signature: three fixed, player-
specific features drawn independently of skill, which carry no information about outcomes
but allow the model to identify the player. A “small leaves” variant (at least 5 observations
per leaf, 63 leaves) makes the model more flexible. Two metrics are computed from the


                                             S38
Table S3: Layer 2: half-season split-half correlations of the above-expected and the value-
type metric under the three estimators, against the pipeline reliability T 2half (30 replications
per design; Monte Carlo standard errors are 0.005–0.015). The last column is the correlation
of the refit-per-half metric with the true skill.
 Metric           Design                      T 2half fit-once refit per half cross-fit corr. with skill
 above expected   context only                  0.612  0.594          0.593     0.594             0.775
 above expected   with signature                0.531  0.210          0.540    −0.024             0.677
 above expected   with signature, small leaves  0.549  0.165          0.541    −0.060             0.681
 above expected   context only, no skill        0.023 −0.004         −0.003    −0.004                —
 above expected   with signature, no skill     −0.012 −0.111          0.014    −0.294                —
 value            context only                  0.032  0.000          0.013    −0.004             0.125
 value            with signature                0.501  0.826          0.515     0.514             0.628
 value            with signature, small leaves  0.537  0.837          0.532     0.533             0.662
 value            context only, no skill       −0.010 −0.025         −0.024    −0.021                —
 value            with signature, no skill      0.010  0.232          0.011     0.020                —


fitted probabilities: the above-expected metric y − p̂ and the value-type metric p̂ − ȳleague ;
five designs, 30 replications each.
   Table S3 and Figure S4 show three things. When the model cannot identify players,
there is no visible leakage: with context features only, fit-once, refit per half and cross-fit
agree with each other and with the truth for both metrics, so memorization of individual
observations by a flexible league model does not, by itself, bias a split-half correlation.
When the model can identify players, the direction of the leakage depends on the type of
metric, as Proposition S3 states: the value-type metric is inflated from 0.501 to 0.826, and
shows a split-half correlation of 0.232 when there is no skill at all, while the above-expected
metric is deflated from 0.531 to 0.210, because the model absorbs part of the player’s skill
into the expectation. No player parameter is needed for this: a league-level model whose
features identify the player produces negative leakage in an above-expected metric just as
an explicit player offset does. And cross-fitting is not a general remedy: for the value-type
metric it coincides with refit per half, but for the above-expected metric it is worse than
fit-once (−0.024, and −0.294 without skill), the value that Proposition 3 gives for β ′ = 0.15,
because the model fitted on the other half still carries the player’s component. Refit per half
matches the truth in every design. Letting the model identify players also costs validity: the



                                                S39
correlation of the above-expected metric with true skill falls from 0.775 to 0.677.


S2.3     Layer 3: a mini possession-value model

Thirty teams of five players play possessions on a court with three zones; at each touch the
handler shoots, passes or turns the ball over with league probabilities that depend on the
zone, and a shot is made with a league probability, both modified by player-specific shifts (a
multiplicative shift of the shooting probability with σ = 0.35 and a logit shift of the make
probability with σ = 0.25, both zero in the “no player signal” design). Each team plays 1,200
possessions per half (500 in the small-sample design, 3,000 in the large-sample design), giving
about 590 touches per player and half in the base design. The pipeline estimates league rates
by frequencies, shrinks player rates to them with fixed Dirichlet and Beta pseudo-counts (20
and 30; 5 in the weak-shrinkage design), solves the value function of the chain, and computes
an EPVA-like metric: the average over a player’s touches of the team’s value with the player’s
rates minus the value with the player replaced by league rates; five designs, 60 replications
each.
   The fit-once split-half correlation is 0.998–1.000 in every design, including the design
without any player differences, whose true reliability is 0.002 (Figure S5). Refit per half and
cross-fit are within 0.010 of the truth (0.753 against 0.757 in the base design, −0.001 against
0.002 without signal). The plug-in formula of Corollary 1(iv), evaluated with the variance
components estimated from the half differences, predicts the fit-once value to within 0.001,
so the linear theory carries over to this non-linear value function; the reason the inflation
is so extreme is that the idiosyncratic component is tiny here (the estimated ω 2 /v is 0.001–
0.006), the opposite of the real EPVA in Section 7. Because the shrinkage strength is fixed,
the collapse of the leakage seen in Layer 1 under estimated shrinkage does not occur.




                                             S40
Figure S5: Layer 3: half-season split-half correlation of the EPVA-like metric under
fit-once and refit per half, the pipeline reliability T 2half , and the fit-once value pre-
dicted by the plug-in formula of Corollary 1(iv) from estimated variance components;
five designs, 60 replications each; bars: 1.96 Monte Carlo standard errors. Source:
reports/r1/fig r1 l3 epva fit once.

S2.4     Full-season reliability

Figure S6 compares the candidate estimators of T 2full in Layer 1 and in a full-season version
of Layer 3 (five designs, 30 replications, three simulated season pairs per replication). The
model-based rerun estimator lies on the diagonal: within 0.013 of the truth in every Layer 1
design with signal (for instance 0.332 against 0.332 and 0.716 against 0.718 for the plug-
in designs, 0.467 against 0.464 for an α-type design) and within 0.008 in Layer 3 (0.856
against 0.856; 0.705 against 0.713 in the small-sample design), with the de-shrunk player
spreads recovered (0.351 and 0.257 against generating values of 0.35 and 0.25); without
signal it returns 0.025 against truths of −0.006 (Layer 1, α-type) and −0.002 (Layer 3),
and 0.006 against −0.007 in the Layer 1 plug-in design. Spearman–Brown applied to the
refit-per-half correlation is conservative under estimated shrinkage with idiosyncratic noise,
as Proposition S1 predicts (0.254 against 0.332 in the Layer 1 plug-in design), and close to
unbiased in Layer 3 (0.859 against 0.856), where the shrinkage is fixed and the idiosyncratic



                                             S41
Figure S6: Estimates of full-season pipeline reliability against its true value, one point per
design (Layer 1 and the full-season Layer 3); the diagonal marks an unbiased estimator.
Source: reports/r1/fig r1 full season estimators.

noise small. Discrimination with a fixed-model bootstrap is inflated in the same way as
Spearman–Brown applied to fit-once (0.601 against 0.332); with a refit bootstrap it is slightly
optimistic (0.007–0.063 too high) and unstable near zero signal (−0.445 and −0.231), because
resampling perturbs the estimated shrinkage hyperparameters. Spearman–Brown applied to
fit-once is about 1 in every Layer 3 design.


S2.5     What the cross-half sensitivity diagnostic measures

The resampling estimate λ̂ and the covariance leakage diagnostic were examined in a game-
level version of Layer 2, with observations assigned to 150 games per half and the estimators
of the case studies applied unchanged; four designs with four replications each (Table S4,
Figure S7). In the two context-only designs the gap between fit-once and refit per half is
0.005 and 0.004, yet λ̂ is 0.165 and 0.172: the resampling estimate has a floor unrelated
to leakage. Centering each draw across players does not remove it (0.157, 0.165), so the
floor is not a common shift of all players; λ̂ measures how much the other half’s data move


                                               S42
Table S4: Game-level Layer 2 (four replications per design, 20 draws per replication): gap
between fit-once and refit per half, the gap reconstructed by the covariance leakage diagnostic,
and the cross-half sensitivity diagnostic λ̂ (registered estimator and a variant with each draw
centered across players). Means with Monte Carlo standard errors.
 Design                                         gap     reconstructed gap              λ̂     λ̂, centered
 context only                          0.005 ± 0.012      −0.002 ± 0.001    0.165 ± 0.003   0.157 ± 0.002
 context only, player situation mix    0.004 ± 0.002       0.002 ± 0.000    0.172 ± 0.002   0.165 ± 0.002
 with signature, value                 0.295 ± 0.012       0.328 ± 0.003    0.351 ± 0.004   0.351 ± 0.004
 with signature, above expected       −0.316 ± 0.015      −0.187 ± 0.009    0.256 ± 0.009   0.255 ± 0.010




Figure S7: Game-level Layer 2 (exploratory diagnostic). (a) Actual gap between fit-once
and refit per half and the gap reconstructed by the covariance leakage diagnostic. (b)
The cross-half sensitivity diagnostic λ̂ in the same designs; the dotted line marks its value
in the two designs without leakage. Bars: 1.96 Monte Carlo standard errors. Source:
reports/paper/fig r1 l2 diagnostics.

a player’s metric, a sensitivity, whereas a split-half correlation is biased only by the part
of that movement that is shared with the player’s other-half metric, a covariance. With
negative leakage (the signature design with the above-expected metric, gap −0.316) λ̂ is still
positive, 0.256. The covariance diagnostic has no floor and carries a sign: its reconstructed
gaps are −0.002 and 0.002 in the context-only designs, 0.328 against an actual 0.295 for the
value-type metric, and −0.187 against −0.316 for the above-expected metric, the right sign
at about 60% of the size. Section S2.6 traces the size errors to the symmetric identity of
Proposition 4.


                                                  S43
S2.6     Numerical checks of the first-order theory

Three checks of Propositions 4–5 were run in Layers 2 and 3 (20 replications, 5 for the check
of the missing variance; seed 20261005; Supplement S2.8).
   The covariance increment and the symmetric identity. Writing dC for the increase in the
between-half covariance across players under fit-once relative to refit per half, and dV for
the decrease in the half variances, Proposition 4 predicts dC > 0 for value-type and dC < 0
for above-expected metrics with a player component, and, for the conditional moments with
symmetric halves, dV = dC; across players both also contain the scale term s of Supple-
ment S1.10, dC = c̄ + s and dV = d¯ − s. The sign prediction holds in every design. The
identity does not: dV /dC is 0.17 for the value-type and 0.47 for the above-expected metric
in the signature designs of Layer 2, 1.82 in the no-skill value design, and in Layer 3 it is 0.36
under weak shrinkage and −0.38 under the base shrinkage (Table S5), with the departure
growing with the shrinkage strength. The departure has two sources: the scale term s, and
                                                  ¯ because the estimation variance is not
a difference between the conditional terms c̄ and d,
proportional to 1/n under shrinkage or a model complexity that changes with the sample
size. A direct decomposition (Table S5; exploratory, fixed true parameters, 40 pairs of inde-
pendent half-seasons per replication, 4 replications; module metrel.simulate.l13 decomp,
configuration hash b194d337ba, seed 20261020; three Layer 1 designs added) shows both.
                                                  ¯ lies between 0.51 and 1.81 in Layers 2
The decomposition holds within Monte Carlo error; d/c̄
and 3 and is about 0.1 in the Layer 1 interpolation designs, where s is large; without player
differences s = 0 and the whole departure comes from d¯ ̸= c̄; and in every design, including
heterogeneous exposure independent of skill (Layer 1), c̄, d¯ and s share a sign where they
are not zero. This is why the reconstruction of the covariance diagnostic, which uses the
identity, misstates the size of the leakage while getting its sign right, and why we report the
covariance increment rather than the reconstructed gap.
   Scaling with the number of players. For the value-type metric with context features only,
dC relative to the refit variance is −0.092, −0.018 and +0.001 for P = 100, 300 and 900,


                                              S44
Table S5: Exact decomposition of the fit-once minus refit-per-half moments across players,
dC = c̄ + s and dV = d¯ − s (Corollary 2), estimated directly with fixed true parameters;
units 10−4 , means over 4 replications of 40 pairs of independent half-seasons (Monte Carlo
standard errors at most 1.69 in Layer 1 and 0.29 in Layers 2 and 3). c̄ and d¯ are computed
on the metric centered over players within each realization, with moments dividing by P ;
the residuals of the decomposition, |dC − (c̄ + s)| and |dV − (d¯− s)|, are at most 0.08 ± 0.07,
within Monte Carlo error; centering changes the conditional terms by at most 0.3 × 10−4
in these designs. In Layer 1 exposure is heterogeneous and independent of skill, and the
shrinkage is estimated from the data. Exploratory. Source: reports/r1/l13 decomp.md.
   Design                                   Metric            dC       c̄     s     dV       d¯
   Layer 1, interpolation type, EB          value-type      +63.93 +34.74 +29.21 −25.74 +3.50
   Layer 1, above expected, EB              above-expected −105.16 −83.58 −21.50 −23.90 −45.32
   Layer 1, interpolation, wider exposure   value-type      +53.49 +29.91 +23.57 −21.21 +2.35
   Layer 2, signature                       value-type       +3.31 +2.32 +0.99 +0.57 +1.56
   Layer 2, signature                       above-expected   −5.12 −4.02 −1.10 −2.42 −3.52
   Layer 2, signature, no skill             value-type       +0.58 +0.58    0.00 +1.05 +1.04
   Layer 2, signature, no skill             above-expected   −1.67 −1.68    0.00 −2.79 −2.79
   Layer 3, base                            value-type      +10.14 +4.19 +5.95 −3.81 +2.14
   Layer 3, weak shrinkage                  value-type       +7.47 +5.44 +2.03 +2.72 +4.75
   Layer 3, no player differences           value-type       +4.14 +4.16    0.00 +2.15 +2.16


vanishing as Proposition S3 states for league-level parameters; with the signature it is 0.19,
0.29 and 0.36 and does not vanish.
   The variance a fixed-model bootstrap misses. The Var(z) predicted for refit-per-half met-
rics with fixed-model standard errors is 0.98 and 1.00 for the two metrics with context
features only, 2.73 for the value-type metric with the signature (too narrow) and 0.53 for
the above-expected metric with the signature (too wide, δ < 0). Both sign predictions of
Proposition 5 hold, and the second matches the shooter-offset metric of Section 7 (0.77).
The league-level model fitted on context features alone, however, shows no narrowing: the
model error common to all players accounts for about 0.1% of the true variance. The excess
of the fixed-model Var(z) over one for xT and VAEP in Section 7 (in the point estimates;
for xT the excess is not robust to team clustering and heavy tails, Section 7.4) is therefore
not reproduced by this generator, and its mechanism remains open (Section 4.4).




                                                     S45
S2.7     Coverage, length and Var(z) under tuning (exploratory)

This simulation was added after the registered analyses; its design was fixed before it was
run, and it had no predictions (module metrel.simulate.tuning sim, configuration hash
688ce82b5c, seed 20261019). There are 300 players and 190 games per half. Player offsets
are fitted by regularized stagewise boosting (learning rate 0.05, L2 penalty 20, at most 500
rounds) with early stopping on a row-level validation set of 10%, which imitates the early-
stopping tuning of the gradient-boosting pipelines. Exposure is heterogeneous, in a high-
exposure and a low-exposure design (mean event rates 0.6 and 0.15 per game, log standard
deviation 0.6; prior variance 0.02), with 40 replications per design and 100 resamples per
replication; the targets and the true standard deviation of each player’s metric are computed
from 200 fresh halves. Two targets are used: the pipeline expectation ED [Mi (D, t̂(D))], with
the tuning re-selected on every fresh half, and the fixed-tuning expectation ED [Mi (D, t0 )],
with t0 the tuning chosen on the observed half and every fresh half fitted with t0 (separate
random streams; the pipeline-target columns are reproduced to all digits). Both a value-
type and an above-expected metric are computed. Coverage is the share of players whose
interval M ± 1.96 SE covers the pipeline expectation (nominal 0.95); length is the mean
standard error divided by the true standard deviation (1 is the right length); Var(z) is
that of the half-versus-half test (1 means consistent half-difference standard errors). Five
schemes are compared: fixed-model standard errors; the bootstrap with duplicated rows
in the validation set (the defect of deviation 8, Supplement S4); the frequency-weighted
bootstrap of deviation 8 (each drawn game fitted once, with its multiplicity as weight; unlike
in VAEP, the validation set is not stratified by label) with the tuning re-selected in each
resample; the frequency-weighted bootstrap with the tuning held at the original choice; and
half-sampling.
   Table S6 gives the results. Fixed-model intervals are too narrow for the value-type and
too wide for the above-expected metric, as the theory predicts. The defect makes value-type
intervals too wide and above-expected intervals too narrow; the first is the direction seen in


                                             S46
the registered VAEP runs. With the frequency-weighted bootstrap and re-selected tuning,
value-type intervals are slightly narrow and above-expected intervals too wide, and half-
sampling behaves alike. Holding the tuning at the original choice comes closest to nominal
(coverage 0.94 to 0.96 against the pipeline target, 0.937 to 0.969 against the fixed-tuning
target; Var(z) 0.87 to 1.07). Coverage differs by at most 0.008 between the two targets in
every cell: in these designs the chosen tuning varies little between halves, so the two targets
cannot be told apart here. Fixing the tuning at its original value came closest to nominal
under both; freezing a data-chosen hyperparameter does not by itself give valid inference
conditional on the selection. Wherever Var(z) departs from 1 by more than its Monte Carlo
error, coverage departs from 0.95 in the matching direction; in two cells Var(z) is within
Monte Carlo error of 1 while coverage is 0.940 and 0.936.

Table S6: Exploratory simulation: coverage of M ± 1.96 SE and length (mean SE / true SD)
against two targets, the pipeline expectation ED [Mi (D, t̂(D))] with the tuning re-selected on
every fresh half, and the fixed-tuning expectation ED [Mi (D, t0 )] with t0 the tuning chosen
on the observed half (“fixed t”), and Var(z), by scheme, metric type and exposure design;
means over 40 replications (Monte Carlo standard errors at most 0.012 for coverage, 0.049
for length and 0.078 for Var(z)). Source: reports/r1/tuning sim.md.
                                                         high exposure                         low exposure
                                            pipeline            fixed t               pipeline        fixed t
Scheme                                    cov. length        cov. length   Var(z)   cov. length    cov. length       Var(z)
Value-type metric
fixed model                               0.745   0.57      0.753   0.61    3.08    0.857   0.76   0.860      0.79    1.79
bootstrap, duplicated rows                0.961   1.08      0.967   1.14    0.86    0.983   1.25   0.983      1.30    0.64
bootstrap, weighted, tuning re-selected   0.922   0.90      0.927   0.95    1.23    0.923   0.92   0.923      0.96    1.16
bootstrap, weighted, tuning fixed         0.940   0.97      0.945   1.02    1.00    0.936   0.96   0.937      0.98    1.07
half-sampling                             0.922   0.89      0.927   0.95    1.24    0.932   0.95   0.934      0.98    1.10
Above-expected metric
fixed model                               1.000   2.26      1.000   2.31    0.21    0.985   1.42   0.987      1.50    0.50
bootstrap, duplicated rows                0.920   0.90      0.927   0.92    1.24    0.839   0.71   0.842      0.75    1.85
bootstrap, weighted, tuning re-selected   0.991   1.36      0.990   1.39    0.55    0.970   1.15   0.971      1.22    0.72
bootstrap, weighted, tuning fixed         0.962   1.11      0.969   1.12    0.87    0.936   0.98   0.938      1.00    1.00
half-sampling                             0.992   1.39      0.992   1.42    0.53    0.977   1.22   0.978      1.29    0.64




S2.8        Simulation details

Module names refer to the analysis code; configurations and seeds are those of the reports
cited in Section 5.

                                                             S47
Estimators of the leakage weight

Perturbation estimate (module perturbation lambda; Layer 1). For player i: add
δ = 1 to each of the player’s outcomes in half 2, refit with fit-once and record the change
in the player’s half-1 metric, dother = ∆Mi1 /δ; do the same in half 1 to obtain down ; then
λi = dother /(down + dother ). With the hyperparameters and shrinkage weights held fixed the
map is linear and the perturbation estimate equals q/a of Lemma 1 exactly (with empirical-
Bayes weights, βBi /2 over βBi +γ). Our implementation re-estimates µ, τ 2 and the shrinkage
weights after each perturbation (a finite difference with δ = 1), so it measures the sensitivity
of the full pipeline; the difference is O(1/P ) (0.167 against 0.162 in Layer 1). Each perturbed
player needs two fits. In Layer 1, 20 randomly chosen players per replication are perturbed
and their mean is the replication’s estimate.


Resampling estimate (module lambda resampling; registered stage B, Supplement S4).
For each draw d = 1, . . . , D (D = 20): resample the games of half 2 (the bootstrap with
replacement in soccer, half-sampling in basketball), fit once on half 1 plus the resampled half
                                           other
2 and compute each player’s half-1 metric Mi,d   ; then resample half 1, fit on the resampled
                                                                         own
half 1 plus half 2 and compute the half-1 metric on the resampled half, Mi,d . With one
random stream per metric, Viother and Viown are the variances across draws (times the finite-
population factor under half-sampling), λi is given by (S1), and λ̂ is the median over players
included in both halves. The estimate needs 2D fits besides the full-season fit.


Covariance leakage diagnostic (module leakage covariance). The same draws, with
                                                                   ∗
two further metrics recorded: the metric on the resampled half 2, Mi2,d , and that on the
original half 2 when half 1 is resampled, Mi2,d . After centering each draw over the included
         (2)         other    ∗           (1)        own
players, ci = Covd (Mi1,d  , Mi2,d ) and ci = Covd (Mi1,d , Mi2,d ), and c̄ is the player average
   (1)    (2)
of ci + ci . With the fit-once between-half covariance C and standard deviations s1 , s2 ,
the reconstructed refit correlation is (C − c̄)/(s1 s2 + c̄); it is not reported when the implied



                                                S48
variance ratio (s1 s2 + c̄)/(s1 s2 ) is below 0.25.


The model-based rerun estimator of full-season reliability

Layer 1 (simulate.l1.model based t2 full). On the full season, estimate µ̂ (the mean
of player means), the pooled within-player variance σ̂ 2 and the de-shrunk between-player
variance τ̂ 2 = max{Var(ȳi ) − σ̂ 2 /ni , 10−8 }, and, with idiosyncratic noise, its pooled variance.
                            (s)
Then, four times: draw θi ∼ N (0, τ̂ 2 ); keep the observed exposures; simulate two indepen-
dent full seasons; run the whole pipeline on each; and correlate the two full-season metrics
across players. The estimate is the mean of the four correlations.


Layer 3 (simulate.l3 full). Estimate the league action distributions and make prob-
abilities by zone; estimate the de-shrunk between-player spread of shooting and making
separately by a per-player logit-shift maximum-likelihood fit (25 Newton steps, shifts trun-
cated at ±5, variance one over the information, players with at least 20 observations),

                                         q
                                   b =
                                   sd        max{Var(b̂i ) − v̂i , 0}.

                                                                                  2
                                                                   b ), keep the team
Three times: draw new players from the league parameters and N (0, sd
structure and the possessions per team and half, simulate two independent full seasons, run
the whole pipeline on each and correlate; report the mean.


Generators

Layer 1 (simulate.l1; 100 replications, seed 20260926). P = 450 players (150 in two
designs); observations per half lognormal with median 60, σlog = 0.8, at least 5, equal
in both halves; outcomes y ∼ N (θi , 1); τ 2 = (τ 2 /v)/60 with τ 2 /v ∈ {0, 0.5, 2}; α-type
designs with β = γ = 0.5 and no idiosyncratic noise, plug-in designs with β = 1, γ = 0
and idiosyncratic variance 0.25 per observation; empirical-Bayes shrinkage with µ and τ 2
estimated by moments. Two cross-fits are reported: the whole model of Section 3.3, with

                                                  S49
player parameters taken from the other half, and a variant with only µ and τ 2 from the other
half; the report also compares Proposition 3 with Monte Carlo.


Layer 2, observation level (simulate.l2; 30 replications, seed 20260929). 300 players;
observations per half lognormal with median 150, σlog = 0.6, at least 20; four context features
x ∼ N (0, I); outcomes Bernoulli with probability expit(f (x) + θi ), f (x) = −0.4 + 0.8 sin x1 +
0.5x2 x3 −0.3x24 , θi ∼ N (0, 0.252 ) (0 in the no-skill designs). The player signature is three fixed
N (0, 1) features per player, independent of skill, attached to each of the player’s observations.
Histogram gradient boosting with 200 iterations, 31 leaves, at least 20 observations per leaf
and no early stopping (small-leaves variant: 5 and 63); metrics y − p̂ and p̂ − ȳleague .


Layer 2, game level (simulate.l2 lambda; 4 replications, 20 draws, seed 20261002). The
same generator, with observations assigned at random to 150 games per half; a player’s own
situation mix (standard deviation 0 or 0.7 per context feature); inclusion at 10 observations in
each half; the estimators of the case studies applied unchanged, and the covariance diagnostic
on the same random streams.


Layer 3, mini possession-value model (simulate.l3; 60 replications, seed 20260927).
30 teams of 5 players; three zones (at the rim, mid-range, three-point; 2, 2 and 3 points;
reception distribution 0.35, 0.30, 0.35); league probabilities of shooting, passing and turning
over by zone (0.45, 0.47, 0.08), (0.25, 0.68, 0.07), (0.28, 0.66, 0.06); league make rates 0.62,
0.40, 0.36. Player differences: shooting propensity multiplied by esi and renormalized, si ∼
N (0, 0.352 ); make logit shifted by N (0, 0.252 ). 1,200 possessions per team and half (500 and
3,000 in the small and large designs); the first handler drawn uniformly, passes uniformly to
the four teammates, at most 20 touches per possession (about 589 touches per player and
half in the base design). The league is fitted by zone frequencies, the players by Dirichlet
and Beta pseudo-counts of 20 and 30 towards the league (5 and 5 under weak shrinkage);
the metric is the mean over a player’s touches of the team value minus the value with the


                                                 S50
player replaced by the league, from a 15-state linear system. Designs: base, small and large
samples, weak shrinkage, no player signal.


Common error and the z test (simulate.zdiag sim; 300 players in 20 teams, 2,000
replications, seed 20261016). Mik = ti + Uk + Vteam(i),k + eik with ti ∼ N (0, 1), V ∼ N (0, 0.1),
eik ∼ N (0, σi2 ), σi2 ∼ U (0.5, 2), and Uk ∼ N (0, σU2 ) with σU2 set so that the common share
σU2 /SE 2 is 0, 0.01, 0.05, 0.1 or 0.3. Complete standard errors SE 2 = σU2 + 0.1 + σi2 ; standard
errors without the common part SE 2 = 0.1 + σi2 . Reported: the coverage of Mi1 ± 1.96 SE
for ti , the demeaned Var(z) and the uncentred mean of z 2 (Table S32).


S2.9     Additional tables

Closed forms against Monte Carlo. Observation-level Monte Carlo of the Gaussian
random-effects model with m = 40 observations per half and per-observation variance 40,
so v = 1 (2,000 players and 10 replications for correlations; 3,000 players and 200 bootstrap
draws for intervals; 4,000 players for the z test). Monte Carlo entries are means with their
standard errors. Bootstrap variances are compared with the closed form times (n − 1)/n.
Standard errors estimated from 40 observations are noisy, which pushes the Monte Carlo
Var(z) a few per cent above the closed form and the coverage of the refit interval slightly
below 0.95. Source: reports/r0/verification.


Layer 1. Means over 100 replications (Monte Carlo standard errors at most 0.019; in the
report). Truth: pipeline reliability from two independent reruns on fresh data with the same
players. Source: reports/r1/l1 report.
   The Monte Carlo check of Proposition 3 in a homogeneous design (β = γ = 0.5, τ 2 = 0.5,
v = 1, ω 2 = 0, Bh = 1/3; 2,000 players, 200 replications) gives 0.335 (closed form 1/3) for
refit per half, 0.778 (7/9) for the whole-model cross-fit and 0.637 (0.636) for fit-once. The
Layer 2 tables are Table S3 and Table S4; the remaining layers are reported in reports/r1
(l1b, l3, l3 full, l13 validation).

                                               S51
Table S7: Split-half correlation: closed forms (Proposition 1) against Monte Carlo. “Plug-in
+ shrink” uses empirical-Bayes shrinkage; the others have none.
                                                           fit-once               refit per half
Design                                            λ closed MC              closed MC                 SB(refit) full rel.
             2
α = 0.25, τ = 0                         0.125 0.280        0.276 (0.005) 0.000      −0.005 (0.006) 0.000            0.000
α = 0.5, τ 2 = 0                        0.250 0.600        0.604 (0.004) 0.000      0.007 (0.007) 0.000             0.000
α = 1, τ 2 = 0                          0.500 1.000        1.000 (0.000) 0.000      −0.011 (0.006) 0.000            0.000
plug-in, ω 2 = 0.25, τ 2 = 0            0.500 0.667        0.672 (0.005) 0.000      0.019 (0.005) 0.000             0.000
plug-in, ω 2 = 1, τ 2 = 0               0.500 0.333        0.329 (0.006) 0.000      0.000 (0.009) 0.000             0.000
α = 0.25, τ 2 = 0.5                     0.125 0.561        0.553 (0.003) 0.333      0.324 (0.004) 0.500             0.500
α = 0.5, τ 2 = 0.5                      0.250 0.778        0.773 (0.003) 0.333      0.322 (0.008) 0.500             0.500
α = 1, τ 2 = 0.5                        0.500 1.000        1.000 (0.000) 0.333      0.331 (0.005) 0.500             0.500
plug-in, ω 2 = 0.25, τ 2 = 0.5          0.500 0.800        0.799 (0.002) 0.286      0.282 (0.008) 0.444             0.444
plug-in, ω 2 = 1, τ 2 = 0.5             0.500 0.500        0.504 (0.005) 0.200      0.201 (0.006) 0.333             0.333
plug-in + shrink, ω 2 = 0.25, τ 2 = 0.5 0.500 0.500        0.499 (0.006) 0.133      0.130 (0.008) 0.235             0.333




Table S8: Bootstrap variance of the full-season metric and coverage of nominal 95% intervals
(Proposition S2): closed forms against Monte Carlo. Hyperparameters are held at their true
values in every draw (resampling within player).
                                           variance, fixed model variance, refit coverage, fixed model coverage, refit
Design                                     closed MC              closed MC        closed MC                MC
         2
α = 1, τ = 0                            0.000     0.000           0.494   0.495    0.000   0.000            0.939
plug-in, ω 2 = 0.25, τ 2 = 0            0.123     0.123           0.617   0.617    0.619   0.622            0.944
plug-in, ω 2 = 1, τ 2 = 0               0.494     0.494           0.988   0.990    0.834   0.828            0.951
α = 1, τ 2 = 0.5                        0.000     0.000           0.494   0.496    0.000   0.000            0.946
plug-in, ω 2 = 0.25, τ 2 = 0.5          0.123     0.123           0.617   0.623    0.619   0.605            0.949
plug-in, ω 2 = 1, τ 2 = 0.5             0.494     0.491           0.988   0.989    0.834   0.836            0.951
plug-in + shrink, ω 2 = 0.25, τ 2 = 0.5 0.123     0.123           0.247   0.248    0.834   0.818            0.942




Table S9: Half-versus-half z test (Proposition 2): Var(z), closed form against Monte Carlo,
for refit-per-half metrics with refit or fixed-model standard errors and for fit-once metrics
with fixed-model standard errors.
                 Design                                     halves / standard errors       closed   MC
                           2           2
                 plug-in, ω = 0.25, τ = 0                   refit / refit                  1.000    1.045
                                                            refit / fixed model            5.000    5.219
                                                            fit-once / fixed model         1.000    1.009
                 plug-in, ω 2 = 0.25, τ 2 = 0.5             refit / refit                  1.000    1.029
                                                            refit / fixed model            5.000    5.138
                                                            fit-once / fixed model         1.000    1.030
                 plug-in + shrink, ω 2 = 0.25, τ 2 = 0.5    refit / refit                  1.000    1.025
                                                            refit / fixed model            1.444    1.473
                                                            fit-once / fixed model         1.000    1.057



                                                           S52
Table S10: Layer 1, half-season split-half correlations against T 2half : theoretical and pertur-
bation estimates of λ; fit-once, refit per half and the two cross-fits (hyperparameters only;
whole model as in Section 3.3).
   Design                        λ      λpert T 2half    fit-once refit   cross-fit, hyper. cross-fit, whole
   α, τ 2 /v = 0                  0.000 0.034 −0.009 0.024        0.002 0.002               0.060
   α, τ 2 /v = 0.5                0.162 0.167 0.310 0.563         0.305 0.305               0.658
   α, τ 2 /v = 2                  0.216 0.217 0.633 0.844         0.630 0.630               0.948
   plug-in, τ 2 /v = 0            —     0.500 0.006 0.019         0.008 0.009               0.008
   plug-in, τ 2 /v = 0.5          0.500 0.500 0.139 0.430         0.149 0.149               0.149
   plug-in, τ 2 /v = 2            0.500 0.500 0.545 0.821         0.548 0.548               0.549
   α, τ 2 /v = 0.5, P = 150       0.161 0.170 0.303 0.552         0.298 0.298               0.635
   plug-in, τ 2 /v = 0.5, P = 150 0.500 0.500 0.127 0.423         0.132 0.133               0.129


Table S11: Layer 1, full-season reliability: candidate estimators against T 2full . Discrimina-
tion is 1 − Varboot / Var(M ) with the fixed-model or the refit bootstrap.
Design                       T 2full   SB(fit-once) SB(refit) discr., fixed discr., refit model-based rerun
     2
α, τ /v = 0                    −0.006 0.035         −0.004      0.036         −0.445       0.025
α, τ 2 /v = 0.5                0.464 0.719          0.466       0.723         0.499        0.467
α, τ 2 /v = 2                  0.772 0.915          0.772       0.916         0.806        0.766
plug-in, τ 2 /v = 0            −0.007 0.029         0.008       0.028         −0.231       0.006
plug-in, τ 2 /v = 0.5          0.332 0.598          0.254       0.601         0.378        0.332
plug-in, τ 2 /v = 2            0.718 0.902          0.707       0.902         0.781        0.716
α, τ 2 /v = 0.5, P = 150       0.462 0.707          0.453       0.708         0.469        0.451
plug-in, τ 2 /v = 0.5, P = 150 0.325 0.585          0.220       0.585         0.351        0.312


S3       Premier League and NBA: data, further results and

         robustness

S3.1     Data, metrics and fixed components

Soccer. The data are the StatsBomb Open Data for the Premier League 2015/16, all 380
matches, converted to SPADL actions with the socceraction package. The matches are
split by the parity of their position in (date, match id) order, 190 in each half. Three metrics
are sums of action values per 90 minutes played.

  xT : a 16×12 expected-threat grid fitted at league level; a successful pass, cross or dribble

   is worth xT(end cell) − xT(start cell) and other actions are worth 0. Expected leakage
   about 0.


                                                   S53
  VAEP (Decroos et al., 2019): two gradient-boosted classifiers estimate the probabilities

   of scoring and of conceding within the next 10 actions from the standard socceraction
   features of the current and the two previous actions (learning rate 0.05, at most 500
   iterations, 15 leaves, at least 200 samples per leaf, L2 penalty 1.0, early stopping on a
   seeded 10% validation fraction with patience 20); the value of an action is the change
   in the scoring probability minus the change in the conceding probability. League level;
   small expected leakage, through possible memorization.

  VAEP + player style: as VAEP, with a player-identifying signature added to the features

   (the player’s shares of action types and mean start location, computed on the games used
   for fitting). Positive expected leakage; this is the high-leakage variant constructed within
   the sport.

Players with at least 100 SPADL actions in each half are included: 408 players, the same set
for every metric and estimator. Bootstraps resample matches with replacement, B = 500
for xT and B = 200 for the two VAEP variants.


Basketball. The data are the publicly available SportVU player-tracking data for the
2015–16 NBA season with play-by-play, 631 usable games from 27 October 2015 to 23 Jan-
uary 2016, processed by a data pipeline whose version was frozen before registration; the
halves have 316 and 315 games. The analysis covers half-court possessions: transition posses-
sions (a shot or possession end within 4 s of the ball crossing half court), possessions starting
with a jump ball, possessions with technical, flagrant or clear-path fouls and possessions with
tracking gaps are excluded. Three metrics are compared.
                                                 P
  Shots above expected, league model : 100 ×     (made − p̂)/FGA over a player’s field-goal
   attempts, in made shots per 100 attempts, where p̂ comes from an L2-regularized logistic
   shot-make model with shot zone (rim, paint, mid-range, corner three, above-the-break
   three), distance, angle, nearest-defender and frontal-defender distance, dribble count and
   catch-and-shoot as features. Expected leakage about 0.

                                              S54
  Shots above expected, shooter offsets: the same model with empirical-Bayes shooter-by-

   zone offsets added. Negative expected leakage.

  EPVA: expected-possession-value added (Cervone et al., 2016), per 100 touches. The

   possession model is a Markov chain over coarse states (ball handler × 7 court regions
   × whether the nearest defender is within 5 ft, with separate “just arrived” states near
   the basket, × 8 shot-clock bins) with pass, rebound, free-throw and inbound states.
   Handler-specific transition rates (discrete-time competing-risk hazards with empirical-
   Bayes player multipliers), make-probability offsets, free-throw percentages and pass-
   receiver distributions are estimated for players with at least 3 tracked ball-handling frames
   per game in the fitted game set; other players share one pooled row. A touch is a run
   of consecutive frames in which the same player holds the ball. For each touch by player
   ℓ, EPVA = Ak (ℓ, s1 ) − Vr(ℓ) (s0 ), where Ak (ℓ, s1 ) is the chain value after the event k
   that ended the touch (shot, pass, turnover, shooting foul or non-shooting foul) from the
   touch’s last state s1 , with shots valued at their expected rather than realized outcome,
   and Vr(ℓ) (s0 ) is the value at the touch’s first state s0 of a chain in which ℓ’s rows are re-
   placed by league-average rows, teammates unchanged; replacement values are computed
   to first order, re-solving only ℓ’s own states. Positive expected leakage (about 1/2 in a
   linear approximation).

Whenever the EPVA pipeline is refitted, all its estimated components are re-estimated on the
games the estimator prescribes: the transition hazards with their covariate standardization,
player multipliers and empirical-Bayes strength, the transition counts of the chain, the make
probabilities and player offsets, the free-throw, and-one and rebound-phase constants, the
set of players with their own rows, and the replacement-player chain values. The shot-make
model of the two shot metrics is likewise refitted on the prescribed games. Fixed in advance
are structural choices and prior strengths: the 7 regions, the 5 ft defended threshold (entered
at 4.5 ft and left at 5.5 ft), the 0.6 s “just arrived” state, the 8 shot-clock bins, the empirical-
Bayes pseudo-counts (150 for makes, 30 for free throws, 10 for ball movement), the hazard

                                                S55
covariates and ridge penalty, the 3-frames-per-game threshold for a player’s own rows, and
the modeling scope and event detection, which are data processing rather than estimation.
These were chosen before registration on predictive criteria, as disclosed in the registration.
   Shooters with at least 50 field-goal attempts in each half are included in the shot metrics
(250 players); EPVA includes players with at least 100 touches in each half who have their
own rows in every fit used (305 players; 339, 335 and 341 players have their own rows in
the full-season and the two half-season fits). Because the number of scored touches depends
on the fitted model, all EPVA comparisons use the players included under every estimator.
Basketball uses half-sampling, 200 draws per half and bootstrap type, because the empirical-
Bayes shrinkage changes when games are duplicated; λ̂ uses 20 draws in both sports.


S3.2     Registered hypotheses, foreknowledge and deviations

Registered hypotheses. H1a: for VAEP + player style and for EPVA, the fit-once split-
half correlation exceeds the refit-per-half correlation. H1b: for shots above expectation with
shooter offsets, fit-once is lower than refit per half. For the three league-level metrics a small
difference was predicted and no direction stated. H2: across the five metrics other than
shots with shooter offsets, the gap (fit-once minus refit per half) increases with λ̂, i.e. the
Spearman correlation across the five metrics is positive; the registration states that only
the direction and effect size are reported. H3: in the half-versus-half z test on refit-per-half
metrics, Var(z) > 1.25 with fixed-model standard errors and 0.8 ≤ Var(z) ≤ 1.25 with refit-
bootstrap standard errors. H4: player-level EPVA results are reported if the refit-per-half
split-half correlation of EPVA is at least 0.3, and only EPVA components and team-level
results otherwise. Each hypothesis is decided for each metric on the point estimate.


Foreknowledge and deviations. Before registration the VAEP classifiers had been
checked for predictive quality on a date split (test AUC 0.76 for scoring and 0.79 for
conceding, with the feature error described below; a first, unregularized conceding model


                                               S56
was worse than a constant prediction and was replaced before any reliability analysis), the
basketball model had been developed on a date split for accuracy and calibration, and EPVA
had been computed once on the full season to choose the first-order replacement values
(player-level correlation 0.996 with an exact re-solve). No split-half correlation, bootstrap
interval, λ̂ or z statistic had been computed. Eight deviations from the registration occurred
after it; Supplement S4 states each in full. Four concern how the analyses were run and
leave every registered result unchanged: soccer stages interrupted by a memory guard were
resumed under later commits that only added per-metric random streams and per-draw
checkpoints; the basketball runner was written after the code freeze, implementing the
registered specification with estimator functions from the frozen commit; the basketball
analyses were run earlier than the registration anticipated; and an optional argument
was added to the scope function for the registered 6 s sensitivity analysis. One concerns
reporting: Monte Carlo errors were added after the first runs. One changed registered values
slightly: the median defining λ̂ was first taken over players meeting the inclusion threshold
in half A only (443 players) rather than in both halves (408), and recomputing it on the
same draws changed the values from 0.1135, 0.2025 and 0.3323 to 0.1135, 0.1991 and 0.3324
for xT, VAEP and VAEP + style; the paper uses the registered-rule values. The last is an
implementation error that affects both VAEP metrics. The cached SPADL actions already
have every team attacking towards the same end, and the VAEP feature code flipped the
game states of away-team actions a second time, so the VAEP classifiers saw away-team
states mirrored (in three checked matches the mean start of away shots moved from 89–93 m
to 12–16 m from the own goal line) with no home/away feature to tell them apart. xT, the
xPass and xG metrics, all basketball results, the theory and the simulations do not use this
code and are unaffected. We report the corrected run, with the second flip removed and the
same random streams, so that the draws are identical and the comparison paired, as the
primary VAEP result; it is a corrective analysis made after the implementation error was
found, not part of the registered analysis. The registered values are shown beside it in the


                                             S57
Figure S8: Split-half correlations by estimator. Left: soccer, 408 players; VAEP and VAEP
+ style with the corrected features (main markers) and the registered run (offset markers to
the left); gaps +0.004 (xT), +0.049 (VAEP; registered −0.006) and +0.273 (VAEP + style;
registered +0.175). Right: basketball, 250 shooters for the shot metrics and 305 players for
EPVA. Filled markers: Pearson with 95% Fisher z intervals; open markers: Spearman. The
annotated gap is fit-once minus refit per half. Sources: reports/paper/fig r2 split half,
fig nba split half.

same tables. A second implementation error, in the early stopping of the refit bootstrap,
was found later and is handled in the same way (deviation 8). H1a is decided the same way
under both runs; H2 and H3 are decided on the registered values. Corrected classifiers are
better (scoring AUC 0.762 to 0.803, conceding 0.790 to 0.794). The exploratory analyses
built on VAEP are reported only for the corrected run.


S3.3     Split-half results: further detail

Figure S8 shows the registered split-half correlations of Table 3 by estimator.


Cross-fitting. Cross-fit equals refit per half for EPVA (0.482 against 0.486), as Proposi-
tion 3 predicts for a plug-in metric (λcross = 1), and nearly so for xT and the league shot
model; for the corrected VAEP it lies between the other two (0.239 against 0.201 and 0.251).
For the shooter-offset metric it lies well below refit per half (0.133), again as Proposition 3
predicts for an above-expected metric with a player component: the model fitted on the other


                                             S58
Table S12: Split-half correlations (Pearson, with 95% Fisher z intervals), the gap between fit-
once and refit per half, and the cross-half sensitivity diagnostic λ̂ (median over the included
players, 20 draws). n = number of included players. Soccer: EPL 2015/16, 190 matches
per half; basketball: NBA 2015–16, 316 and 315 games per half. † Corrected VAEP features
(deviation 7, Supplement S4): a corrective analysis after an implementation error was found,
with the same draws and random streams as the registered run; reported as the primary
VAEP result. ∗ Registered run, with the feature error. H1a holds under both runs; H2 is
decided on the registered values. Spearman correlations (fit-once / refit per half): xT 0.688 /
0.678, VAEP 0.261 / 0.245 (registered 0.364 / 0.350), VAEP + style 0.435 / 0.192 (registered
0.742 / 0.567), shots with the league model 0.278 / 0.270, shots with shooter offsets 0.119
/ 0.274, EPVA 0.685 / 0.445. The two correlations of a metric are computed on the same
players, so their separate Fisher intervals do not give the uncertainty of the gap; team-cluster
intervals and random splits for the gap are in the robustness subsection of this Supplement.
Metric                 n fit-once                 refit per half         cross-fit                gap       λ̂
Soccer
xT                   408   0.634 [0.572, 0.688]   0.630 [0.567, 0.685]   0.631 [0.568, 0.686]   +0.004   0.114
VAEP†                408   0.251 [0.157, 0.339]   0.201 [0.106, 0.293]   0.239 [0.145, 0.328]   +0.049   0.205
  registered ∗       408   0.378 [0.291, 0.458]   0.384 [0.298, 0.464]   0.381 [0.295, 0.461]   −0.006   0.199
VAEP + style†        408   0.475 [0.396, 0.547]   0.202 [0.107, 0.293]   0.319 [0.229, 0.404]   +0.273   0.322
  registered ∗       408   0.702 [0.649, 0.748]   0.527 [0.453, 0.594]   0.617 [0.553, 0.674]   +0.175   0.332
Basketball
shots, league model 250 0.293 [0.175, 0.402]     0.288 [0.170, 0.398] 0.294 [0.176, 0.403] +0.005 0.030
shots, shooter offsets 250 0.117 [−0.007, 0.238] 0.281 [0.163, 0.391] 0.133 [0.009, 0.253] −0.164 0.069
EPVA                   305 0.696 [0.633, 0.749]  0.486 [0.396, 0.568] 0.482 [0.391, 0.564] +0.209 0.214


half still carries the player’s offset. For VAEP + style it lies between the other two estima-
tors (0.319; 0.617 in the registered run). The first-order condition of Section 4.3 accounts for
this: at first order, and when the conditional means of the two estimators agree, cross-fitting
gives the refit-per-half correlation if and only if the centered, player-averaged covariance Āc
is 0. The style signature is computed on the games the model is fitted on and stored with it
(Table S13), so in cross-fitting half B is scored with half A’s signature. The discrepancy is
consistent with a non-zero Āc , a difference in conditional means, or both; these contributions
have not been separately identified. One possible mechanism for Āc > 0 is that the value
of an action is computed from the state after it, which contains the action’s own outcome
and end location: these are data of the evaluation half, correlated with the labels used to fit
the model on that half (a goal scored or conceded within the next 10 actions), and the style
signature computed from the same half’s actions lets the model attribute them to the player

                                                  S59
Table S13: Data used by each VAEP procedure for one half: the training data of the
classifiers, the player-style signature used in training and in scoring, and the scoring data.
The signature belongs to the model: it is computed on the model’s fitting games, stored
with the model and used for scoring. A multiset counts a game drawn k times k times. xT
has no signature; its other columns are as here.
Procedure                 Classifier training    Signature in train-   Signature in scor-     Scoring data
                          data                   ing                   ing
fit-once                  full season            full season           full season (with      this half
                                                                       the model)
refit per half            this half              this half             this half (with the    this half
                                                                       model)
cross-fit                 other half             other half            other half (with       this half
                                                                       the model)
refit bootstrap           multiset of drawn      multiset,   copies    as in training (with   multiset,   copies
                          games;        regis-   counted k times       the model)             counted k times
                          tered: each copy
                          fitted; frequency-
                          weighted      boot-
                          strap: each game
                          once with weight k
fixed-model       boot-   original games of      original games of     as in training (with   multiset,   copies
strap                     this half (no refit)   this half             the model)             counted k times


(not tested separately). In the Layer 2 value-type metric, by contrast, the player’s metric is
the average of the model’s predictions over his observations, minus a league base rate that
cancels across players, so the evaluation half’s outcomes do not enter the differences between
players (γ = 0), and cross-fitting equals refit per half. In theory and simulation, refit per half
is the only estimator that returns the true reliability in every case, and it is the estimator
on which the remaining hypotheses are decided.


The size of the EPVA inflation. The fit-once correlation of EPVA is 0.70, not close
to 1 as in the mini-EPV simulation of Section 5. In the plug-in formula of Corollary 1(iv)
the gap to refit shrinks as the idiosyncratic variance ω 2 grows; real EPVA has a much larger
idiosyncratic component than the simulation, since the states in which a player’s touches
occur vary from half to half, and ω 2 is no longer negligible.


H2. Figure S9 plots the gap against λ̂. Over the five registered metrics other than shots
with shooter offsets, the Spearman correlation between the gap and λ̂ is +0.5, so H2 holds

                                                       S60
by the registered rule. The support is weak, and three qualifications are part of the result.
There are only five points; the three league-level gaps are within noise of zero, so their
ordering carries no information. The resampling λ̂ has a floor unrelated to leakage (about
0.17 for context-only models in the simulations of Supplement S2.5, and 0.11–0.20 for the
league-level soccer metrics here), so it cannot be read as a measure of the size of the leakage.
And it carries no sign: the shooter-offset metric has λ̂ = 0.069 and a gap of −0.164, which
is why the registration excluded it from H2. In the corrected VAEP run (deviations 7 and
8), λ̂ hardly changes (0.205 and 0.322, against 0.199 and 0.332 registered, with the same
random streams), but the gaps of VAEP and VAEP + style do (+0.049 and +0.273). With
the corrected values the Spearman correlation over the same five metrics is +0.9; the only
discordant pair is xT and shots with the league model, whose gaps differ by 0.0006. We
report this as a post-hoc description, not as a decision: H2 is decided on the registered
values, and the qualifications above apply equally to it.


H4. The refit-per-half split-half correlation of EPVA per 100 touches is 0.486, above the
registered threshold of 0.3, so player-level EPVA results will be reported, in a companion
paper on the possession-value model; the present paper reports only the reliability analysis.
(Per game rather than per 100 touches, the correlations are 0.763 under fit-once, 0.524
under refit per half and 0.512 under cross-fitting; the per-game metric includes the number
of touches, which is itself highly repeatable.)


S3.4     The half-versus-half z diagnostic: further detail

Table S14 and Figure S10 give the half-versus-half z test on the refit-per-half metrics with
the two kinds of standard error, again with the corrected VAEP run first.


Fixed-model standard errors. The fixed-model part of H3 holds for four metrics: xT
(1.60), VAEP (registered 1.33; corrected 1.38), VAEP + player style (registered 3.25; cor-
rected 3.35) and EPVA (1.67). The standard errors are small relative to the variation of

                                              S61
Figure S9: Gap between the fit-once and the refit-per-half split-half correlation against the
cross-half sensitivity diagnostic λ̂, for the six registered metrics, with the corrected VAEP
values as main points and the registered VAEP values as small open circles (filled circles:
soccer; open squares: basketball) and, as small labeled circles with error bars, the four designs
of the game-level simulation of Supplement S2.5 (bars: 1.96 Monte Carlo standard errors).
H2 is decided on the registered values of the five metrics other than shots with shooter offsets
(Spearman +0.5); with the corrected VAEP values the Spearman correlation is +0.9, a post-
hoc description. The registered analysis gives no interval for the gaps; team-cluster intervals
and random splits are in Supplement S3.14. Source: reports/paper/fig gap vs lambda.

the half-season difference, most severely for the player-identifying model, where only 78% of
the players fall within ±1.96 (76% in the registered run), and clearly for EPVA; for xT the
excess is not robust (below). It fails for both shot metrics: with the league model Var(z)
is 0.91, consistent with 1, and with shooter offsets it is 0.77 with an interval entirely below
1, so that the fixed-model standard errors are, if anything, large. This is the pattern of
Proposition 5: the shot-make model is a low-dimensional logistic regression fitted on tens
of thousands of shots per half, so the model-noise term is small next to the binomial noise
of a single player’s makes, and with shooter offsets the own-data term is negative, because


                                              S62
Table S14: Half-versus-half z test on refit-per-half metrics: Var(z) across players with 95%
χ2 intervals and, in parentheses, the share of players with |z| < 1.96. Soccer: bootstrap over
matches (B = 500 for xT, 200 for the VAEP variants); basketball: half-sampling, 200 draws.
The fixed-model part of H3 holds if Var(z) > 1.25; the refit part holds if 0.8 ≤ Var(z) ≤ 1.25.
†
  Corrected VAEP features (deviation 7) and frequency-weighted bootstrap (deviation 8),
same draws, no draw discarded; primary VAEP result. ∗ Registered run, with both errors;
H3 is decided on it. Entries in parentheses in the H3 column of the corrected run are not
decisions.
   Metric                fixed-model resampling        H3        refit resampling              H3
   Soccer
   xT                    1.597 [1.398, 1.841] (0.93)   holds     1.193 [1.045, 1.376] (0.94)   holds
   VAEP†                 1.382 [1.210, 1.593] (0.92)   (holds)   0.980 [0.858, 1.130] (0.95)   (holds)
     registered ∗        1.330 [1.165, 1.533] (0.94)   holds     0.644 [0.564, 0.742] (0.98)   fails (< 0.8)
   VAEP + style†         3.345 [2.929, 3.857] (0.78)   (holds)   0.863 [0.756, 0.995] (0.98)   (holds)
     registered ∗        3.247 [2.843, 3.744] (0.76)   holds     0.664 [0.581, 0.765] (0.99)   fails (< 0.8)
   Basketball
   shots, league model 0.913 [0.772, 1.097] (0.96) fails         0.908 [0.768, 1.092] (0.96) holds
   shots, shooter offsets 0.767 [0.648, 0.922] (0.97) fails      0.833 [0.704, 1.001] (0.96) holds
   EPVA                   1.671 [1.434, 1.972] (0.87) holds      1.287 [1.105, 1.519] (0.92) fails, narrowly


refitting the offset absorbs part of the player’s own luck. Whether fixed-model standard
errors are too small is therefore not a general fact about model-derived metrics; it depends
on the effective dimension of the model relative to the data and on how the metric loads
on player-specific parameters. The mechanism behind the excess for the league-level VAEP,
and for xT in its low-exposure tail, is not settled (Section 4.4).


Refit standard errors. The refit part of H3 holds for xT (1.19) and for both shot metrics
(0.91 and 0.83). It fails for the two VAEP variants in the registered run, whose refit stan-
dard errors are large relative to the half-season variation (0.64 and 0.66; about 20 to 25%
larger than consistent with it), and it fails narrowly for EPVA (1.29, with an interval that
includes 1.25), whose refit half-sampling standard errors are slightly small. The VAEP fail-
ure is consistent with the implementation error of deviation 8: under the frequency-weighted
bootstrap the refit values are 0.980 and 0.863, within the registered range; an eight-draw
sensitivity comparison with the duplicated-games bootstrap is consistent with this but does
not validate per-player standard errors (Supplement S4); H3 is decided on the registered


                                                   S63
Figure S10: Registered half-versus-half z diagnostic: Var(z) of the half-versus-half z test on
refit-per-half metrics, with fixed-model and refit-resampling standard errors (match boot-
strap for soccer, half-sampling for basketball), on a logarithmic scale with 95% χ2 intervals;
labels give the share of players with |z| < 1.96. The shaded band is the registered range
for refit resampling and the dashed line the registered threshold for fixed-model resampling.
Left: soccer. Right: basketball. Sources: reports/paper/fig r2 var z, fig nba var z.
Soccer VAEP entries: corrected run (corrected features and frequency-weighted bootstrap)
as main markers, registered run as offset markers to the left; H3 is decided on the registered
run.

run. Errors common to all players do not account for these departures: their share of the
per-player resampling variance is 0.2 to 1.7% for every metric, half and scheme, and the un-
centred mean of z 2 and centering the standard errors change no decision (Supplement S3.14).
The exploratory check with fixed numbers of boosting iterations (Section S3.6) is explained
by the same error: without early stopping no validation set is used. For EPVA the result is
consistent with the half-season models of Supplement S3.10: with fixed pseudo-counts, fits
on less data shrink the player rows more (the spread of player make offsets falls from 0.093
to 0.079–0.081 when the training games are halved), so a half-sampling fit, which uses a
quarter of the season, compresses player differences further and the draw-to-draw variability
understates the half-season variance, a consequence of a conditional bias that changes with
the sample size. This is supporting evidence, not a test: the comparison there is between
half and full seasons, not quarter and half seasons, and Var(z) was not examined directly.



                                             S64
Table S15: Half-versus-half z diagnostic with team-cluster intervals, tail measures and expo-
sure groups (exploratory; computed from the saved per-player z, without refitting). Team-
cluster intervals: percentiles over 2,000 resamples of whole teams (soccer 20, basketball 30).
Robust variance: from the interquartile range. Exposure: actions (soccer) or touches (bas-
ketball) over both halves, in terciles. VAEP rows: frequency-weighted bootstrap; basketball
refit rows: half-sampling. Source: reports/zdiag/zdiag cluster.md, configuration hash
ec94325415; reproduction steps in docs/REPRODUCE.md.
                                                 95% interval         excess   robust Var(z) by exposure
                                              2
  Metric                 SE      Var(z)      χ         team cluster kurtosis variance low middle    high
  xT                     refit     1.19 [1.04, 1.38]   [0.91, 1.60]    10.5      0.96 1.82   0.90   0.87
                         fixed     1.60 [1.40, 1.84]   [0.99, 2.54]    33.4      1.03 2.87   0.96   0.97
  VAEP                   refit     0.98 [0.86, 1.13]   [0.86, 1.10]    −0.1      1.11 1.01   0.99   0.88
                         fixed     1.38 [1.21, 1.59]   [1.16, 1.61]     2.1      1.43 1.59   1.27   1.23
  VAEP + style           refit     0.86 [0.76, 1.00]   [0.76, 0.96]    −0.4      0.96 0.89   0.89   0.81
                         fixed     3.35 [2.93, 3.86]   [2.60, 4.18]     4.5      2.49 3.61   3.13   3.29
  shots, league model    refit     0.91 [0.77, 1.09]   [0.75, 1.07]    −0.1      0.89 0.96   0.94   0.81
                         fixed     0.91 [0.77, 1.10]   [0.75, 1.07]     0.1      0.81 0.98   0.93   0.81
  shots, shooter offsets refit     0.83 [0.70, 1.00]   [0.68, 0.98]     0.1      0.86 0.92   0.85   0.73
                         fixed     0.77 [0.65, 0.92]   [0.63, 0.90]     0.2      0.80 0.86   0.77   0.66
  EPVA                   refit     1.29 [1.10, 1.52]   [1.04, 1.55]     0.7      1.03 1.38   1.33   1.16
                         fixed     1.67 [1.43, 1.97]   [1.35, 2.04]     1.0      1.20 1.40   1.82   1.81


The refit bootstrap gives standard errors far more consistent with the half-season variation
wherever the fixed-model ones are small, but its behavior depends on the stability of the
fitting procedure and, under half-sampling, on whether the shrinkage strength changes with
the sample size; it is not valid automatically, and Section S3.6 adds a case in which the
bootstrap itself distorts a data-estimated hyperparameter.


Team clusters, tails and exposure (exploratory). Table S15 treats teams rather than
players as independent and adds tail measures; it was computed from the saved per-player z
after the registered analyses. Every direction stated above is unchanged under team-cluster
intervals except for xT: both xT values are consistent with one under team-cluster intervals,
and their excess comes from heavy tails among low-exposure players (excess kurtosis 10.5 and
33.4; Var(z) of 1.82 and 2.87 in the lowest exposure tercile against 0.87 to 0.97 in the other
two; robust variances 0.96 and 1.03). The registered H3 decision for xT stays as recorded.
For EPVA the refit value of 1.29 also comes partly from the tails (robust variance 1.03);


                                                       S65
Table S16: Exploratory: split-half correlations (Pearson, 95% Fisher z intervals) of the soccer
above-expected metrics, EPL 2015/16, game-parity halves. Design fixed before computing;
not registered.
Metric                   n    fit-once                  refit per half           cross-fit
xPass, league model     343   0.865 [0.836, 0.890]      0.866 [0.837, 0.890]     0.864 [0.834, 0.889]
xPass, passer offsets   343   −0.740 [−0.784, −0.687]   0.716 [0.660, 0.764]     −0.856 [−0.882, −0.824]
xG, league model        142   −0.111 [−0.271, 0.055]    −0.104 [−0.264, 0.062]   −0.117 [−0.276, 0.049]
xG, shooter offsets     142   −0.153 [−0.310, 0.012]    −0.104 [−0.264, 0.062]   −0.117 [−0.276, 0.049]


the shrinkage explanation above is unchanged. For both shot metrics Var(z) is lower in the
highest exposure tercile (0.66 to 0.81).


S3.5      Passes and goals above expectation in soccer

The only soccer metric with a player component in the registration, VAEP + player style,
is one we constructed. To have a widely used soccer metric, passes completed above ex-
pectation, in a player-offset variant of our construction with the structure of the basketball
shooter-offset metric, we added two above-expected metrics after the registered analyses
were complete, with the design fixed before any split-half correlation was computed: passes
completed above expectation (xPass, the primary metric) and goals above expected goals
(xG, secondary). The data and the parity split are those of the registered soccer analysis.
xPass uses open-play passes and crosses, with completion as the outcome; xG uses non-
penalty shots, with a goal as the outcome. Each has a league model, an L2-regularized
logistic regression (for xPass on start and end location, length, direction and forward dis-
tance, with squares and header and cross indicators; for xG on distance, log distance, the
angle subtended by the goal, header, free kick and a preceding cross), and a player-offset
version: a one-step estimate of each player’s offset on the logit scale, shrunk by empirical
Bayes with the between-player variance estimated from the data by moments, as for the
basketball shooter offsets. The metric is the sum of outcome minus expectation per 100
passes or shots. Players need at least 100 open-play passes (343 players) or 10 non-penalty
shots (142 players) in each half.


                                                  S66
   Table S16 gives the results. With passer offsets, fit-once reverses the sign of the reliability:
the correct estimate, refit per half, is 0.716, and fit-once reports −0.740. This is the above-
expected case of Section 4.3 close to the limit (8). A regular passer has several hundred
passes in a season, so the shrinkage is weak and the full-season offset absorbs nearly all of
the player’s season residual; what is left in each half is roughly half the difference between
the two halves’ residuals, with opposite signs in the two halves. The correlation stops short
of −1 because the effective weight is below 1, there is idiosyncratic noise, and players’ passes
are not split evenly between the halves. Cross-fitting fails as well (−0.856), as Proposition 3
predicts for an above-expected metric with a player component. The mechanism is the one
behind the basketball shooter-offset metric (−0.164, Section 7.2); the size is much larger
because the samples are larger and the shrinkage weaker. With the league model, the
three estimators agree, as predicted. Neither xG metric shows repeatable player differences
within a half-season (all correlations near −0.1 with intervals that include 0): in this sample,
with these metrics and at this time scale, none was detected; in the half-season fits the
estimated between-shooter variance is at its lower bound, the offsets are zero, and the two
xG versions coincide under refit per half. Full results, including the interval checks, are in
Supplement S3.11.


Reliability against sample size. Figure 1 (the reliability curves, registered as an ex-
ploratory analysis and here extended to the two xPass metrics) repeats the fit-once and
refit-per-half split-half correlations on nested random subsets of 25, 50, 75 and 100% of each
half’s games, with the inclusion threshold scaled in proportion and both estimators evaluated
on the same players at each size; the two VAEP panels of Figure 1 use the corrected features
(deviation 7), with the corrected stage A as their 100% point; for the other registered metrics
the 100% points reproduce the registered values. Whether leakage appears, and in which
direction, depends here on whether the model has a player component. For xT and the
league models for shots and pass completion the two curves coincide at every size; for the



                                               S67
corrected VAEP fit-once lies slightly above refit per half from 50% on (by 0.03 to 0.05). For
the two value-type metrics with player components fit-once lies above refit per half at every
size (gaps 0.11–0.21 for EPVA and 0.15–0.37 for VAEP + style); for the two above-expected
metrics with player offsets it lies below, and the gap widens with the amount of data: from
−0.05 to −0.16 for the shooter offsets and from −0.88 to −1.46 for the passer offsets, whose
fit-once correlation falls from −0.49 to −0.74 while the refit correlation rises from 0.39 to
0.72. More data do not guarantee that the problem disappears; within the range studied, the
gap of the two offset metrics widened with the amount of data. A practitioner who reads the
number of games needed for a target reliability off a fit-once curve would be too optimistic
for the value-type metrics and too pessimistic for the above-expected ones. The intervals of
single points are wide, so the curves support statements about direction at every size rather
than about any single value; most curves do not reach 0.7 within the range of the data, and
we do not extrapolate beyond it. The values are tabulated in Supplement S3.13.


S3.6     The registered counter-example and other exploratory anal-

         yses

Placebo players (exploratory; designed before computing, after the registered
analyses). To see what fit-once does when there is nothing to find, we replaced the players
by pseudo-players while keeping everything else real. In every game, each real player’s records
were handed as a block to a pseudo-player drawn at random from a pool the size of the
registered player set, independently across games, so that a pseudo-player’s two halves come
from two independent random mixtures of real players and the true split-half correlation is
0 by construction; matches, events, outcomes, the whole fitting pipeline and the inclusion
rules are real (20 scramblings per metric, 10 for EPVA). Figure S11 shows the result. For
EPVA, fit-once reports a substantial reliability for pseudo-players with no skill differences
at all, 0.435 (all 10 scramblings above 0.36), while refit per half stays near 0 (0.024); for
VAEP + style the values are 0.348 (all 20 scramblings between 0.24 and 0.48) and 0.005;

                                             S68
for the league-level metrics, including VAEP, both stay near 0. For the basketball shooter
offsets fit-once also stays near 0 (0.000): their prior variance is estimated from the data,
and without real differences the offsets are shrunk to about zero. We had predicted the
same for the passer offsets in soccer. That prediction failed : fit-once gives −0.462 (all 20
scramblings below −0.39; refit per half 0.005). A pseudo-player is a mixture of real players,
and real players differ greatly in passing ability, so within one fit the pseudo-players do differ,
the estimated prior variance is not zero, and the offsets absorb those differences; they are
simply not repeatable, because the two halves are independent mixtures. Shrinkage with
a data-estimated prior therefore does not guarantee that leakage vanishes when there is
no repeatable signal; it vanishes only if there are no differences of any kind in the fitted
data. The placebo shows that fit-once can manufacture reliability from nothing; it does not
measure how much of the fit-once value in the real analysis is manufactured, because pseudo-
players, being averages of many players, are more alike than real players. The sizes in the
real analysis are the registered gaps (+0.209 for EPVA; +0.175 for VAEP + style, +0.273
in the corrected run). The xG shooter offsets lie between these cases (fit-once −0.093, SD
0.086). Full results, including the two xG metrics, are in Supplement S3.13.


The z-test trap on real data. Proposition 2 says that half metrics from fit-once combined
with fixed-model standard errors give Var(z) = 1 in the linear model, however large the
leakage. The registration listed this combination as a counter-example (not a hypothesis); it
was computed with an exploratory module on the draws, resampling scheme and players of
the registered interval analysis (Figure S12). For EPVA it gives Var(z) = 0.98 [0.84, 1.16]:
the self-check gives a value close to one, although fit-once overstates the reliability (0.696
against 0.486) and the fixed-model standard errors of the correct metric are small relative
to the half-season variation (1.67); the two errors cancel in the difference of the halves, as
the proposition predicts. For the shooter offsets it gives 0.91 [0.77, 1.09] (league shot model,
without leakage: 0.90 [0.76, 1.08]; reports/ztrap/), again close to one although fit-once



                                               S69
Figure S11: Exploratory: split-half correlations for placebo pseudo-players, whose true split-
half correlation is 0 by construction, under fit-once and refit per half; points are scramblings
(20 per metric, 10 for EPVA), bars their means. Soccer VAEP metrics use the corrected
features (deviation 7). Source: reports/paper/fig placebo.

understates the reliability (0.117 against 0.281), and in the replication (Supplement S5) the
passer-offset metric gives 0.85 although fit-once reverses the sign of its reliability, and VAEP
with published style features gives 0.92 although fit-once nearly triples its reliability. The
cancellation is not guaranteed outside the linear model. In the registered VAEP + style run
the trap gave 1.15 [1.01, 1.33], close to 1; with the corrected features (deviation 7) it gives
1.49, and the two errors no longer offset. Without leakage there is nothing to cancel: for
xT the trap gives 1.79 [1.57, 2.06], about as narrow as refit with fixed-model errors (1.60),
and corrected VAEP gives 1.44. The cancellation therefore requires that the leakage and
the variance missing from the fixed-model errors come from the same source, the estimation
noise of player-specific parameters, and even then it can be partial. Var(z) above 1 with
about 93% of players inside ±1.96, as for xT, indicates a heavy-tailed z, so both numbers
should be reported.




                                              S70
Figure S12: Counter-example listed in the registration (not a hypothesis), computed with an
exploratory module: Var(z) of the half-versus-half z test for the trap combination (fit-once
half metrics with fixed-model standard errors) and the two registered combinations, soccer;
bars: 95% χ2 intervals; shaded band: registered range. The soccer VAEP entries are from
the registered run; with the corrected features (deviation 7) the trap gives 1.44 for VAEP
and 1.49 for VAEP + style. Source: reports/paper/fig z trap.

Stabilization points (exploratory, after the registered analyses). The registration
listed a comparison of full-season reliability with Spearman–Brown extrapolation as ex-
ploratory. Two independent full seasons are not observable in one season, so we ran the
in-range version, with the design fixed before computing: on the nested subsets of the relia-
bility curves, restricted to players included at every size under both estimators, the split-half
at 50% of each half’s games was extrapolated by Spearman–Brown to 100% and compared
with the refit-per-half value observed there, with paired player-bootstrap intervals (Supple-
ment S3.12). The robust result concerns the common practice of fitting once, splitting and
extrapolating. For the two value-type metrics with player components, extrapolating the
fit-once split-half overstates the reliability actually reached by 0.372 [0.247, 0.490] for VAEP
+ style and 0.140 [0.016, 0.250] for EPVA (from 50%; for VAEP + style 0.21 to 0.37 across
starting sizes), while for the league-level VAEP it does not (−0.01 to 0.05); stabilization
points obtained this way are too optimistic. For Proposition S1 the support is directional
only. We predicted that extrapolating the refit split-half of EPVA, whose shrinkage uses


                                              S71
fixed pseudo-counts, would be conservative; from 50% the observed value does exceed the
prediction (+0.094 [−0.038, 0.257]), but the interval includes 0, and from 25% the difference
has the opposite sign. For the shooter-offset metric, for which no direction had been pre-
dicted, extrapolating the refit split-half is conservative (observed minus prediction +0.206
[0.017, 0.475] from 50%; +0.400 [0.022, 1.282] from 25%). For an above-expected metric with
a player component the linear model of Section S1.4 predicts the opposite, an optimistic ex-
trapolation, so this departure is not explained by that model; the moment-estimated prior
variance, the zone-specific offsets and the logit link lie outside it. The evidence is weak, two
comparisons (from 50% and from 25%) with lower limits near 0, and we do not offer a cause.
The players in this analysis are a more stable subset than in the registered analysis, so its
split-half values are not comparable with Table 3.


Resampling with a data-estimated prior (exploratory; the prior-variance check
was made after the bootstrap z-test results). For the soccer above-expected metrics
the z test was run as for the registered soccer metrics, with the match bootstrap; a half-
sampling version was added afterwards as a diagnostic, not part of the design fixed in advance
(Supplement S3.11). Two findings matter for practice. The fixed-model standard errors of
the passer-offset metric are about five times too large (Var(z) = 0.035): the refit metric is
what remains after the offset has absorbed the player’s own residual, while the fixed-model
error keeps all of the passing noise, the extreme case of a negative δ in Proposition 5, of which
the basketball shooter offsets (0.77) are a milder instance. And the refit standard errors of
the xG shooter-offset metric are far too small for the half-season variation (4.67): duplicated
matches inflate the moment estimate of the between-shooter variance (zero in the half-season
fit, a mean of 0.71 over 50 bootstrap draws, about 0.04 under half-sampling), so that the
offsets absorb residual they should not; with half-sampling Var(z) is 1.03. This is a concrete
instance of why the basketball analyses were registered with half-sampling. Half-sampling is
not generally right either: for the passer offsets it is more conservative than the bootstrap



                                              S72
(0.15 against 0.54), because each half-sample is a quarter of the season and the shrinkage
is stronger, and because in our comparisons half-sampling gave larger standard errors than
the bootstrap even without refitting (Supplement S3.8). Together with EPVA (1.29 under
half-sampling), this is the pattern of Proposition S5, and the duplicated-match effect is that
of Proposition S4; Section 6 draws the practical conclusion.


Consequences for rankings (exploratory, after the registered analyses). Trans-
lated into rankings (one split, aggregate figures only; Supplement S3.13), of the 20 players
ranked highest by EPVA in one half, 13 are also in the top 20 of the other half under fit-once
but 5 under refit per half (1.3 expected by chance); for VAEP + style the counts are 6 and
3. For the shooter-offset metric the direction is reversed (1 and 3), and for the league-level
metrics the two estimators agree. These are single splits without intervals and serve as
illustration only.


Published split-half values, the covariance diagnostic and early stopping. The
comparison with published values was registered as a secondary check. Van Roy et al.
(2020) report split-half correlations of 0.89 for xT and 0.25 for VAEP, with models fitted on
the Premier League 2017/18 and scored on 2018/19 and the season divided into two random
disjoint subsets; the unit of the split and the inclusion threshold are not stated. Their models
were fitted on another season, so their values carry no within-sample leakage (instrument
reliability, T1), and the comparison is limited to magnitudes and to the ordering. Under our
registered inclusion rule xT gives 0.634; requiring in addition at least 450 minutes in each
half raises it to 0.830 and 0.829 (fit-once and refit per half). Under the minutes rule the unit
of the split matters little (0.82–0.83), but under the registered rule random halves of matches
give 0.699 against 0.634 for the parity split, so both the inclusion threshold and the split move
these values. For VAEP, with the corrected features (deviation 7), the parity split gives 0.251
and 0.201 (fit-once and refit per half) under the registered inclusion rule and 0.289 and 0.291
with the minutes requirement, and random halves of actions give 0.31 (range over five seeds

                                              S73
0.28–0.35) and 0.30 (0.23–0.37) under the two rules; these values lie between 0.20 and 0.31
(single random splits from 0.23 to 0.37), so the published magnitude of 0.25 is reproduced
(the features with the error gave 0.38 to 0.53). The covariance leakage diagnostic attributes
a share of 0.001 of the between-half covariance of xT to shared estimation noise; with the
corrected VAEP features, the frequency-weighted bootstrap and the random streams of the
registered stage B (which give λ̂ of 0.114, 0.205 and 0.322), the share is 0.012 for VAEP
and 0.525 for VAEP + style, and the reconstructed gaps are +0.001, +0.004 and +0.294
for xT, VAEP and VAEP + style against actual gaps of +0.004, +0.049 and +0.273. The
diagnostic separates the metric with substantial leakage from the others and gives the right
sign; its size is close for VAEP + style (implied refit-per-half reliability 0.18 against an
observed 0.20) and too small for VAEP, whose gap cannot be distinguished from zero across
random splits. The values computed with the uncorrected features, and with the corrected
features before the repair of deviation 8 (+0.011 and +0.405), are withdrawn. Why the
refit standard errors of VAEP were large was examined in a post-hoc, exploratory check,
designed after the registered interval analysis had shown Var(z) below the registered range,
with the corrected features, 100 draws per half paired with the registered ones and the 408
registered players (Table S30). With the numbers of boosting iterations fixed at the full-
season early-stopping choices (224 for scoring, 124 for conceding), the refit bootstrap gives
Var(z) = 1.021 [0.894, 1.177], against 0.678 under the bootstrap with early stopping before
the repair of deviation 8, while the fixed-model bootstrap gives 1.629 [1.427, 1.879]; half-
sampling gives 0.897 [0.785, 1.034] and 1.105 [0.967, 1.274]. The improvement is explained
by the implementation error of deviation 8: in the bootstrap the early-stopping validation
set contained copies of training rows, so the bootstrap fits did not stop early, and fixing the
iterations, which uses no validation set, bypassed the error. With the frequency-weighted
bootstrap, early stopping gives 0.980 [0.858, 1.130], and the fixed-model value is unchanged.
In the replication the refit standard errors of the league-level VAEP remain large under
the frequency-weighted bootstrap (0.720) and under half-sampling, which the error does not


                                             S74
affect (Supplement S5). None of these findings changes the registered decision on H3.


S3.7     Three further leagues (exploratory)

We applied the soccer pipelines unchanged to the 2015/16 seasons of La Liga, Serie A
and Ligue 1 in the StatsBomb open data, with the same thresholds and parity rule. Six
predictions per league were written down before any computation: a gap below 0.05 in
absolute value for xT, VAEP and the league models for pass completion and goals, a positive
gap for VAEP + style, and a negative gap for pass completion with passer offsets. The
analyses are exploratory: they were done after the Premier League results, and Serie A and
Ligue 1 also after La Liga; only the predictions were fixed in advance. As predicted, VAEP
+ style is inflated in every league (+0.299, +0.285, +0.256), the passer-offset metric reverses
sign in every league, and the league-level gaps lie between −0.010 and +0.025 (Supplement
Table S17). Goals above expectation with shooter offsets, which had no prediction, are
discussed below.
   The open data for the 2015/16 Bundesliga contain a single team and were not used. For
goals above expectation with shooter offsets, for which no prediction was made, in La Liga
the moment estimate of the between-shooter variance is at its lower bound in both halves
and the full season, so the metric equals its league version; in the Premier League it is at
its bound only in the half-season fits. In Serie A and Ligue 1 the gap is negative (−0.232
and −0.406). There the full-season prior variance is above its lower bound while that of one
half is at or near it, so that the fit-once offsets absorb part of the shooters’ skill while the
refitted halves shrink almost to the league version. The direction is the one expected for this
construction, but the gap partly reflects the different amount of shrinkage in the two fits
and cannot be attributed to leakage alone; we report it as an observation in the expected
direction.




                                              S75
Table S17: Three further leagues, 2015/16 (exploratory; predictions written before comput-
ing): split-half correlations (Pearson) under the three estimators and the gap fit-once − refit
per half with a 95% interval from 2,000 team resamples. Prediction: ≈ 0 means |gap| < 0.05.
VAEP metrics use the corrected features. Goals above expectation with shooter offsets had
no prediction; in La Liga its row equals the league row because the moment estimate of
the prior variance is at its floor in both halves and the full season, so the offsets are 0;
in the Premier League it is at its floor only in the half-season fits (fit-once −0.153 against
−0.111), as in Serie A and Ligue 1. La Liga and Serie A have 380 matches and Ligue 1 has
377 (three are missing from the open data), split 190/190, 190/190 and 189/188. Sources:
reports/r2 laliga, r2 seriea, r2 ligue1.
       Metric                      n fit-once refit      cross-fit gap [team cluster]       prediction
       La Liga
       xT                         429   0.701    0.699   0.699    +0.002 [−0.006, +0.009]   ≈ 0, holds
       VAEP                       429   0.383    0.358   0.372    +0.025 [−0.004, +0.053]   ≈ 0, holds
       VAEP + style               429   0.613    0.314   0.439    +0.299 [+0.241, +0.358]   > 0, holds
       pass completion, league    367   0.805    0.805   0.804    −0.000 [−0.001, +0.001]   ≈ 0, holds
       pass completion, offsets   367   −0.802   0.715   −0.883   −1.517 [−1.580, −1.456]   < 0, holds
       goals, league              118   0.126    0.126   0.120    −0.001 [−0.005, +0.004]   ≈ 0, holds
       goals, offsets             118   0.126    0.126   0.120    −0.001 [−0.005, +0.004]   none
       Serie A
       xT                         438   0.584    0.582   0.572    +0.002 [−0.016, +0.020]   ≈ 0, holds
       VAEP                       438   0.285    0.269   0.282    +0.016 [−0.023, +0.062]   ≈ 0, holds
       VAEP + style               438   0.486    0.201   0.400    +0.285 [+0.181, +0.382]   > 0, holds
       pass completion, league    364   0.786    0.788   0.782    −0.002 [−0.004, −0.001]   ≈ 0, holds
       pass completion, offsets   364   −0.753   0.646   −0.874   −1.399 [−1.505, −1.299]   < 0, holds
       goals, league              131   0.134    0.144   0.115    −0.010 [−0.035, +0.014]   ≈ 0, holds
       goals, offsets             131   −0.088   0.144   0.103    −0.232 [−0.275, −0.186]   none
       Ligue 1
       xT                         435   0.670    0.663   0.669    +0.007 [−0.005, +0.020]   ≈ 0, holds
       VAEP                       435   0.177    0.186   0.159    −0.009 [−0.040, +0.021]   ≈ 0, holds
       VAEP + style               435   0.449    0.193   0.302    +0.256 [+0.160, +0.325]   > 0, holds
       pass completion, league    360   0.801    0.802   0.796    −0.001 [−0.005, +0.003]   ≈ 0, holds
       pass completion, offsets   360   −0.768   0.702   −0.850   −1.470 [−1.576, −1.352]   < 0, holds
       goals, league              113   0.083    0.084   0.081    −0.001 [−0.012, +0.006]   ≈ 0, holds
       goals, offsets             113   −0.329   0.077   −0.051   −0.406 [−0.495, −0.345]   none


S3.8      Diagnostics and practice: further detail

Diagnosing leakage. The leakage weight has a perturbation estimate that is exact in
the linear model with the hyperparameters held fixed (Supplement S2.8), but for a general
pipeline the registered resampling estimate λ̂, the cross-half sensitivity diagnostic, is a mea-
sure of sensitivity, not of the covariance that biases a correlation: it has a floor without
leakage (about 0.17 for context-only models in Supplement S2.5, 0.11–0.20 for the league-


                                                      S76
level soccer metrics of Section 7) and no sign. It cannot serve on its own as a quantitative
scale of leakage, and the weak support for H2 in Section 7 should be read in that light.
The covariance leakage diagnostic, which uses the same draws, does separate leakage from
no leakage and gives its direction. Neither is a cheap substitute for refitting: with the reg-
istered 20 draws they need about 40 fits, computed together, whereas refit per half needs
two (a single run of the diagnostic in the Premier League with the frequency-weighted boot-
strap took about 2 minutes for xT and about 40 and 60 minutes for VAEP and VAEP +
style). The value of the covariance diagnostic is explanatory: it decomposes the fit-once
between-half covariance and shows how much of a fit-once reliability is due to leakage, and
in which direction. We recommend reporting its primary output, the estimated covariance
increment and its share of the between-half covariance, and treating the reconstructed gap
as a rough guide only, since the reconstruction relies on an identity that fails across players
under shrinkage and boosting, because of the scale term and because the conditional terms
differ (Sections S2.6 and S1.10). The diagnostic has been checked in simulation and applied
to the three soccer metrics of the first registration as an exploratory analysis (Section S3.6);
it was not part of the registered analyses. There it identified whether leakage was present
and its sign, and its size for the metric with substantial leakage: the reconstructed gaps were
+0.001, +0.004 and +0.294 for xT, VAEP and VAEP + style against actual gaps of +0.004,
+0.049 and +0.273, so that for VAEP + style it implied a refit-per-half reliability of 0.18
where refitting gives 0.20; for VAEP it was too small, but that gap cannot be distinguished
from zero across random splits. Its estimated share of the fit-once between-half covariance
that comes from shared estimation error was 0.001, 0.012 and 0.525. It is an optional, ex-
planatory check for the presence and direction of leakage, not a step of the recommended
procedure and not a correction: the reliability itself is obtained, at lower cost, by refitting
per half. When the question is simply whether a published split-half correlation is inflated,
the answer is to refit per half.




                                              S77
Intervals. Resampling with refitting captures the model-estimation variance that the
fixed-model bootstrap omits, and its standard errors were far more consistent with the
half-season variation wherever the fixed-model ones were not; but it is not valid by default,
and the case studies give three ways in which refitting can go wrong. First, data-dependent
tuning must be implemented correctly in each resample. In our registered VAEP runs the
early-stopping validation set drawn from a bootstrap sample contained copies of training
rows, so the bootstrap fits did not stop early and the standard errors were large (deviation 8);
under the frequency-weighted bootstrap the Premier League VAEP metrics give 0.980 and
0.863, values that an eight-draw comparison with the duplicated-games bootstrap is consis-
tent with but does not validate player by player. Fixing the numbers of boosting iterations
had moved the value from 0.68 to 1.02 by avoiding the error (exploratory; Section S3.6).
In the replication the refit standard errors of the league-level VAEP remain large under
the frequency-weighted bootstrap (0.720) and under half-sampling, which the error does
not affect and on which the registered decision rests (0.654; 0.675 with fixed iterations), for
reasons not yet found (Supplement S5). Whether the tuning is re-selected in each resample
or held fixed also changes the target: if the object of inference is the output of the complete
pipeline, the variability of the tuning step belongs to it, and fixing the tuning changes
the target towards the uncertainty given the selected hyperparameters, although freezing
a data-chosen hyperparameter does not by itself give valid inference conditional on the
selection; choosing them on the full season, moreover, lets the two halves share a data-driven
choice. That shared choice is a single league-level quantity, with leakage of order 1/P , and
in a post-hoc check it moved the refit-per-half split-half by about 0.02 in either direction
(0.201 to 0.184 for VAEP in the Premier League, 0.333 to 0.349 in the replication), the
size of the variation from the randomness of the gradient-boosting fit. The runs with fixed
iterations reported above are analyses with fixed tuning. How the tuning is treated should
be stated; in simulation, holding the tuning fixed came closest to nominal coverage, but the
design could not tell the two targets apart, and freezing a data-chosen hyperparameter does


                                              S78
not by itself give valid inference conditional on the selection (Supplement S2.7). Second, a
hyperparameter estimated from the data, such as the between-player variance behind player
offsets, is distorted by the bootstrap itself: duplicated games inflate its moment estimate by
about 1/I (Proposition S4), for which the registered prediction of the replication held with
ratios of 0.82 to 1.06 (C5, Section S5), and for shooter offsets in soccer the refit bootstrap
standard errors were far too small (Var(z) of 4.67), returning to 1.03 under half-sampling
(Section S3.6). This is a specific mechanism, not a general verdict on the bootstrap: the in-
flated prior variance does not by itself show that the variance of the final metric is estimated
worse, and in the replication the refit bootstrap was closer to Var(z) = 1 than half-sampling
for both offset metrics (0.711 against 0.165 and 1.062 against 0.216). Holding the prior
variance at its half-season estimate in every bootstrap draw removes this mechanism and
brings Var(z) to about one in simulation, but on real data it brought Var(z) close to one
for one of four metrics only: the low-information xG shooter offsets (4.67 to 1.22), whereas
the intervals of the high-information pass-completion offsets became wider still (0.54 to 0.46
in the Premier League, 0.711 to 0.510 and 1.062 to 0.670 in the replication), so their large
standard errors have another cause, not yet identified (exploratory; Supplement S3.14).
Third, half-sampling fits on a quarter of the season, so that a shrinkage whose strength
depends on the sample size is stronger in every draw; Proposition S5 predicts that this
makes value-type standard errors too small and above-expected ones too large, as observed
for EPVA (1.29), for passer offsets in soccer (0.15) and in the replication (0.165 and 0.216,
C5). Part of the difference between the schemes has nothing to do with refitting: for per-90
and per-action ratios, half-sampling gave larger standard errors than the bootstrap even
with the model held fixed (fixed-model Var(z) 0.73 to 0.80 times the bootstrap value in
all eleven comparable cases), so the difference between the schemes is not entirely due to
refitting. Finite-sample effects in ratio statistics are a possible explanation: half-samples
of about m/2 of a player’s m games inflate the second-order term of a ratio; for a statistic
linear in the game sums the two schemes agree (ratio 0.999; the per-90 count of actions,


                                              S79
without any model, gives 0.79; exploratory, reports/zdiag/hs vs boot.md, configuration
hash 7d4a8ae785). These comparisons do not establish that half-sampling is conservative
in general, since the bootstrap is not guaranteed to be calibrated here; the difference may
contribute to the replication’s refit value of 0.654 for M6a, but has not been separated
or tested there. Both resampling schemes can therefore fail when the pipeline shrinks or
estimates hyperparameters from the data, in directions that the propositions anticipate but
by amounts they do not, and the scheme has to be checked for each metric. The practical
rule is to run the half-versus-half z test on refit-per-half metrics, with each resampling
scheme that is under consideration, and never on fit-once metrics with fixed-model standard
errors, where the two errors can cancel and make the check pass (Proposition 2; for EPVA
Var(z) = 0.98, Section S3.6, and 0.83 to 0.95 for the seven replication metrics tested,
including passer offsets with 0.85, Section S5). Fixed-model standard errors should not be
the default even where Var(z) happens to be close to one: whether they are too small or
too large is set by the sign of leakage for metrics with a player component (Table 1) and by
the effective dimension of the model for league-level metrics, and for passer offsets in soccer
the fixed-model standard errors were about five times larger than the half-season variation
implies (Var(z) of 0.035).


Reporting. The estimand should be stated: instrument reliability (a model fitted else-
where), pipeline reliability (the model refitted on the data at hand), or skill reliability (a
simulation quantity). Split-half correlations should come with the sample sizes behind them,
since inclusion thresholds move them substantially (xT from 0.63 to 0.83 in Section S3.6),
and the number of games needed to reach a target reliability should be read from refit-per-
half curves and not extrapolated beyond the range of the data. Extrapolating a fit-once
split-half by Spearman–Brown, the usual route to a “stabilization point”, overstated the
reliability actually reached at twice the sample by 0.37 for VAEP + style and 0.14 for EPVA
(Section S3.6); stabilization points obtained in this way are too optimistic for metrics with



                                             S80
player components. Analyses that were planned before the data were seen should be distin-
guished from those that were not.


S3.9     Discussion: further detail

Beyond sports. Teacher value-added (Chetty et al., 2014), observed-to-expected ratios
of healthcare providers and person parameters in psychometric models share this structure;
we make no claim about practice there.


Consequences of negative leakage. Negative leakage is the less familiar side and, in
our data, the more severe. A metric whose reliability is about 0.7 can appear to have a
strongly negative one; in the replication, the share of the top 20 passers of one half that
are also in the top 20 of the other was 0.00 under fit-once against 0.55 under refit per half
(exploratory). The same metrics have fixed-model standard errors far larger than the half-
season variation implies (Var(z) of 0.048 for passer offsets in the replication and 0.035 in
the Premier League), so an analyst would conclude that the players’ values do not repeat,
when refitting shows that they do. Both errors misdescribe the repeatability of the pipeline
in the same direction. Whether the refitted metric carries useful information about ability
is a separate question that a reliability analysis does not answer: scaling a metric’s signal
and noise by the same factor leaves its correlation unchanged, so an above-expected metric
whose values are nearly zero can still have a high split-half correlation. In soccer the refitted
metric with passer offsets (completions above the passer-adjusted expectation per 100 passes)
spreads across players by only about a sixth to a third as much as the league-level version
(between-player standard deviations 0.81–0.86 against 5.36–5.60 completions per 100 passes
in the Premier League, 1.14–1.18 against 4.60–4.94 and 1.24–1.30 against 3.43–3.64 in the
replication), so “repeatable” does not mean “large”; the basketball shot metric with shooter
offsets is only about 10% less dispersed than its league version. Fit-once does not simply
compress signal and noise: its metric is more dispersed than the refitted one (1.53–1.56 in


                                              S81
the Premier League) and negatively correlated between halves, because it places one half’s
noise, with the opposite sign, in the other.


Limitations. The half-versus-half z statistic diagnoses the consistency of standard errors
of half-season differences; it is not a measure of coverage, and it cannot reliably detect a model
error common to all players (Section 3.5); we estimated that common component directly
and found it small (0.2 to 1.7%), and direct coverage has been checked only in simulations.
The intervals and the z test treat players as independent, although teammates share games
and are not; resampling teams instead of players gives split-half intervals 0.84 to 1.66 times
as wide as those assuming independence, but every gap larger than 0.05 in absolute value
keeps its sign in all team-cluster draws (Supplement S3.14). The basketball possession-value
model is a reconstruction simplified so that it can be refitted many times, not a reproduction
of the original model (Supplement S3.10). Each dataset covers a single season, and the
basketball data cover only part of one. The cross-half sensitivity diagnostic λ̂, registered as
an estimate of the leakage weight, measures a sensitivity, not the magnitude of leakage; it
has a floor without leakage and carries no sign, and the registered dose–response hypothesis
H2 is supported only weakly (five metrics, Spearman correlation 0.5). Gradient-boosting
fits depend on the order of the rows through their internal validation split, which moves
split-half correlations by up to 0.04 (Supplement S5.3); the decisions rest on the registered
runs. The registered VAEP analyses contained two implementation errors; the corrected
run is reported as the primary VAEP result, with the registered values beside it; H1a is
decided the same way under both, and H2 and H3 on the registered values (deviations 7 and
8, Supplement S4). Propositions S5 and S4 are first-order results under stated assumptions
(Supplement S1.11), supported by the replication, and in the first-order theory of Section 4.4
the moments across players contain the scale term, and the conditional terms differ when the
estimation variance is not proportional to 1/n (Section S2.6); for adaptive trees and early
stopping asymptotic linearity is an assumption.



                                               S82
S3.10        The possession-value model: specification and validation

This section documents the possession-value model behind EPVA. It is a model-validation
section and involves no registered hypothesis. The argument of the paper does not require
this model to be the best available predictor of possession outcomes; it requires a real pipeline
with player components that has to be refitted. The limitations listed at the end bear on
EPVA as an evaluation of players, which is the subject of a companion paper.


S3.10.1      Model

The model keeps the multiresolution structure of Cervone et al. (2016): a coarsened Markov
chain yields expected points, and frame-level information enters through macro-transition
hazards. Table S18 lists the differences.

         Table S18: The possession-value model compared with Cervone et al. (2016).
Aspect                          Cervone et al. (2016)                This paper
Data                            Private SportVU, 2013–14             Public SportVU, 2015–16, 631
                                                                     games
Fouls and free throws           Possessions with fouls excluded      Included: shooting fouls, and-ones,
                                                                     bonus free throws, fouls in the re-
                                                                     bound phase; free-throw states with
                                                                     player free-throw percentages
Macro-transition hazards (M2)   Bayesian hierarchical model fitted   Discrete-time Poisson competing-
                                with R-INLA                          risk GLM, ridge-penalized IRLS,
                                                                     empirical-Bayes player multipliers;
                                                                     one M2 fit about 5 minutes (290 s)
                                                                     on a CPU
Shot clock                      Not used                             8 shot-clock bins in the coarse state;
                                                                     time-inhomogeneous value function
Micro-movement (M1)             Player-level parametric     model,   League-level micro-transition rates
                                Monte Carlo                          between coarse states; frame haz-
                                                                     ards held until the end of the touch;
                                                                     closed form
Ball-handler identity           In M2 and M3                         Part of the coarse state (player ×
                                                                     region × defended × shot clock)
Shot value                      Make model                           Chain: state make probability with
                                                                     an empirical-Bayes player logit off-
                                                                     set (a frozen external make model is
                                                                     used only in a frame-level variant,
                                                                     not in EPVA)
Intervals                       Not reported                         Refit bootstrap and half-sampling
                                                                     (this paper)




                                                 S83
States. A ball-handling state is (p, s, b). p is the handler: players with at least 3 tracked
handling frames per game in the training games have their own rows, all others share a
generic row. s is one of 18 coarse states: the 7 regions of the original model (behind the
backboard, restricted area, rest of the paint, inside the arc, corner three, above-the-break
three, other) crossed with whether the nearest defender is within 5 ft (entered at 4.5 ft and
left at 5.5 ft to avoid flicker), plus “just arrived” states (< 0.6 s) in the restricted area and
the paint. b is one of 8 shot-clock bins (boundaries 2, 4, 6, 8, 12, 16 and 20 s). Transitional
states cover passes, receptions, rebounds, free throws and inbounds, and terminal states
made twos and threes, defensive rebounds, turnovers and the end of a period. A full-season
fit has about 157,000 states and 4.3 million transitions.


Macro-transitions (M2). Five kinds: shot, pass, turnover, shooting foul and non-
shooting foul, as a discrete-time (ε = 0.2 s) Poisson competing-risk model with covariates:
whether the handler is defended, log(1 + d) of the nearest-defender distance, whether the
handler has dribbled, touch duration and distance moved in the previous second (each with
a missing indicator), shot-clock steps (< 4, 8, 12, 16 and 20 s), a final-two-minutes indicator,
entry type (offensive rebound, inbound, continuation) and region (6 indicators). The shot
clock enters as steps, not as a spline, and the spatial basis functions, teammate distance
ranks and receiver openness of the original model are not used. Player multipliers are shrunk
by empirical Bayes separately for each kind, with the strength κ estimated from the data
(on the training games: shot 8.9, pass 9.7, turnover 17.4, shooting foul 5.6, non-shooting
foul 9.5). Macro-transition rates enter the chain as Rao–Blackwellized expected counts
(Cervone et al., 2016, their eq. 11).


Other parts of the chain. League-level, counted on the training games: micro-transition
rates between coarse states, pass outcomes and reception states, state make probabilities,
offensive-rebound and putback probabilities, and-one rates, numbers of free throws and the
distribution of starting states. Player-specific: the M2 multipliers; make-probability logit

                                              S84
offsets (empirical Bayes with 150 pseudo-shots); free-throw percentages (30 pseudo-attempts,
shrunk to the league mean); and distributions of pass receivers and of the handler after
offensive rebounds and inbounds (10 pseudo-counts).


Value and EPVA. Two chains, according to whether the defense is in the bonus, are
solved by fixed-point iteration on sparse matrices in about 5 s. EPVA is defined in Section 7.1.
Frame-level information is carried only until the end of the current touch; after that the coarse
state takes over. The original model carries it along simulated paths with M1; we do not, so
that the pipeline can be refitted repeatedly on a CPU.


What is re-estimated, and computation. Every fit in the reliability analyses calls the
whole pipeline on the prescribed games and re-estimates M2 with its covariate standardiza-
tion, player multipliers and κ; all counts of the chain; state make probabilities and player
offsets; free-throw constants and player free-throw percentages; the set of players with their
own rows; and the replacement-player chain values. Fixed in advance are the state definitions,
the pseudo-counts (150, 30, 10), the M2 covariates and ridge penalty, the 3-frames-per-game
threshold, the modeling scope and the event detection of the data pipeline. One full fit on
all 631 games takes about 455 s on a CPU (frame scan 154 s, M2 290 s, the two chains
11 s), first-order replacement values 9 s, and full-season EPVA about 3 minutes, with peak
memory of about 2–4 GB. A rerun with the current code reproduced the validation results
below to all reported digits.


S3.10.2    Validation on held-out games

The test set is the last 126 games in date order; the model is trained on the first 505.
Calibration uses the 628,706 test frames in each possession’s first live window before its first
shot, with the possession’s points as the target.




                                              S85
Table S19: Out-of-sample multinomial negative log-likelihood of M2 per 0.2 s frame (five
macro-transition kinds or no event), nested layers; 689,344 test frames. Only the structure
is comparable with Table 1 of Cervone et al. (2016), which used private 2013–14 data and a
random 10% hold-out of games; the values are not.
                      Layer                             NLL per frame     change
                      L0 constant                              0.3266
                      L1 + covariates                          0.3107    −4.86%
                      L2 + regions                             0.2979    −4.13%
                      L3 + player (empirical Bayes)            0.2947    −1.06%


Table S20: Possession accounting on 15,197 test possessions: actual counts per possession
and the counts implied by the chain from each possession’s first usable state.
          Per possession        actual   player chain   league chain    player chain vs actual
          points                1.026          1.032           1.028                   +0.6%
          field-goal attempts   0.881          0.878           0.876                   −0.4%
          free-throw attempts   0.198          0.216           0.216                   +9.1%
          offensive rebounds    0.132          0.129           0.129                   −2.3%
          turnovers             0.153          0.153           0.155                    0.0%


Calibration. The frame-level value has mean 1.021 against 1.019 points; by deciles it runs
from 0.940 against 0.942 to 1.107 against 1.151, with a calibration slope of 1.32, that is, it
is under-dispersed (high values too low, low values too high); its correlation with points is
0.056 and its mean squared error 1.2789 against 1.2827 for a constant. The player-chain
value used by EPVA has slope 1.24 and correlation 0.049. At the start of possessions the
value is 1.028 against 1.026 points (SE 0.009). Across the 30 teams the correlation between
mean value and points is 0.41; the standard deviation of team means is 0.019 for the model
and 0.066 for points, of which sampling error accounts for about 0.051, leaving a team signal
of about 0.042, of which the model accounts for a little under half; the residual team signal is
0.032 (Figure S13). By region (Table S21) the cells with many frames are within ±0.02; the
largest gaps are open restricted-area frames (1.371 against 1.578, 313 frames) and defended
corner threes (1.021 against 0.883, 2,771 frames).


Martingale diagnostic. Vt+h is the value at the first frame at or after t + h in the same
possession, or the possession’s points if it has ended; a martingale has drift 0 and slope 1


                                                S86
Figure S13: Calibration of the possession-value model on held-out games:                        (a) by
deciles of the frame-level value; (b) the 30 teams at the start of possessions.                 Source:
reports/paper/supp fig e2 calibration.

Table S21: Calibration by region and defender status, test calibration frames sorted by count.
Frames within a possession are correlated, so the counts overstate the information in small
cells.
       Region                  defender   frames    mean value   mean points   points − value
       other                   open       259,615        1.025         1.017          −0.008
       inside the arc          defended   124,783        0.988         0.995           0.007
       above-the-break three   open        58,822        1.046         1.042          −0.003
       inside the arc          open        53,723        1.016         1.034           0.018
       other                   defended    52,172        1.011         0.999          −0.012
       above-the-break three   defended    33,198        1.018         1.011          −0.007
       paint                   defended    22,893        1.047         1.080           0.033
       corner three            open         7,847        1.116         1.125           0.009
       behind the backboard    defended     4,815        0.984         0.925          −0.059
       restricted area         defended     4,349        1.208         1.207          −0.001
       corner three            defended     2,771        1.021         0.883          −0.138
       paint                   open         2,360        1.110         1.186           0.075
       behind the backboard    open         1,045        1.012         1.081           0.070
       restricted area         open           313        1.371         1.578           0.208


(Table S22). The drift at 1 s is statistically different from 0 but about 0.3% of a point; the
slopes above 1 match the under-dispersion. The value function is internally consistent and
computable; the diagnostic does not imply that its paths are smooth.




                                                S87
Table S22: Martingale diagnostic on 628,706 test calibration frames; standard errors clus-
tered by possession.
                     Value                h     drift      SE    slope     share ended
                     frame-level value    1s   0.0034   0.0010   1.03              0.10
                                          3s   0.0028   0.0027   1.07              0.28
                                          5s   0.0037   0.0045   1.10              0.46
                     player-chain value   1s   0.0022   0.0010   1.08              0.10
                                          3s   0.0023   0.0027   1.13              0.28
                                          5s   0.0019   0.0045   1.18              0.46


S3.10.3     Half-season models

Refit per half uses models fitted on half a season. If those models were much worse, the lower
refit reliability could reflect model quality rather than shared estimation error. Table S23
refits the model on each game-parity half of the training games (253 and 252 games; each
half of the reliability analysis has 316) and evaluates it on the same test games.

Table S23: Models fitted on all training games and on each game-parity half of them, eval-
uated on the same 126 test games.
          Quantity                                        all (505)      half 0 (253)   half 1 (252)
          NLL, layer L3                                     0.2947            0.2949         0.2949
          frame-level value: calibration slope                1.32              1.28           1.34
          frame-level value: correlation with points         0.056             0.055          0.053
          possession-start value (actual 1.026)              1.029             1.027          1.028
          points per possession, chain                       1.032             1.030          1.032
          martingale slope, 5 s                               1.10              1.04           1.15
          players with own rows                                337               335            341
          SD of player make offsets (logit)                  0.093             0.079          0.081
          SD of player free-throw percentages                0.070             0.061          0.061
          team mean value: correlation with team points       0.41              0.31           0.33



   The half-season models predict and calibrate almost as well as the full model (the NLL
differs by 0.0002, and the calibration slopes of the two half models differ more from each
other than from the full model), but similar overall predictive quality cannot exclude changes
in the player-level estimates. Player differences are compressed by about 14% (the spreads of
make offsets and free-throw percentages), and team-level discrimination falls (0.41 to 0.31–
0.33): with fixed pseudo-counts, each player’s estimates are pulled further toward the league
when the data are halved. The lower refit-per-half reliability of EPVA may therefore come in

                                                  S88
part from estimation on less data, not only from the absence of leakage: the conditional bias
of the pipeline changes with the sample size and adds the scale term of Supplement S1.10
to the fit-once minus refit discrepancy. This is also consistent with the slightly narrow refit
half-sampling intervals of EPVA (Section 7.4).


S3.10.4    Limitations

These are limitations of the model as a predictor of possession outcomes.

 1. Under-dispersion: calibration slopes 1.32 (frame-level value) and 1.24 (player-chain
    value); the top decile is under-predicted (1.107 against 1.151), most of all open restricted-
    area frames (1.371 against 1.578).

 2. About half of the team differences are captured: team standard deviation 0.019 against
    a team signal of about 0.042 after sampling error; there are no defensive effects, and
    micro-transitions and pass destinations are league-level.

 3. Free throws are over-predicted by 9%: the chain produces more foul events per possession
    than are labeled; the labeled fouls agree with the recorded free throws, so the excess
    comes from the chain’s dynamics.

 4. The Markov approximation keeps possessions near the basket for too long (about 20%
    more time there on the training games than observed), whereas drives in the data end
    quickly in a shot; the “just arrived” states did not visibly help.

 5. Frame information is carried only to the end of the current touch, so the frame-level
    value discriminates little (correlation 0.056 with points).

 6. The shot clock enters M2 as steps rather than a smooth function.

 7. The martingale drift at 1 s is small (+0.0034, SE 0.0010) but not zero.

 8. The data cover only the first part of one season (631 games, 27 October 2015 to 23
    January 2016), and the test set is the last 126 games in time.

                                              S89
None of these affects the argument of the paper, which needs a real, refitted pipeline with
player components rather than the best possible possession model. Limitations 1 and 2 do
affect what EPVA means as an evaluation of players, which belongs to the companion paper.


S3.11      Soccer above-expected metrics: full results

Design: Section S3.5; fixed before computing (exploratory, not registered). The half-versus-
half z test used 200 draws per half and kind with the match bootstrap; the half-sampling
version (half of each half’s matches without replacement, with a finite-population factor)
was added afterwards as a diagnostic.

Table S24: Soccer above-expected metrics: Var(z) of the half-versus-half z test on refit-per-
half metrics, with 95% χ2 intervals and, in parentheses, the share of players with |z| < 1.96.
       Metric, standard errors              match bootstrap               half-sampling (diagnostic)
       xPass, league, refit                 0.845 [0.731, 0.987] (0.95)   0.665 [0.575, 0.777] (0.98)
       xPass, league, fixed-model           0.862 [0.746, 1.007] (0.95)   0.684 [0.592, 0.799] (0.97)
       xPass, passer offsets, refit         0.536 [0.464, 0.626] (0.99)   0.151 [0.131, 0.176] (1.00)
       xPass, passer offsets, fixed-model   0.035 [0.031, 0.041] (1.00)   0.026 [0.022, 0.030] (1.00)
       xG, league, refit                    1.273 [1.021, 1.631] (0.93)   0.986 [0.791, 1.263] (0.94)
       xG, league, fixed-model              1.273 [1.021, 1.631] (0.91)   0.989 [0.794, 1.268] (0.94)
       xG, shooter offsets, refit           4.671 [3.747, 5.986] (0.65)   1.029 [0.825, 1.318] (0.94)
       xG, shooter offsets, fixed-model     1.243 [0.997, 1.593] (0.92)   0.975 [0.782, 1.250] (0.95)



   The between-player variance of the offsets is estimated by moments. In a post-hoc check
with 50 draws per half and scheme: for xG it is at its lower bound in both half-season fits
(−0.054 before truncation), with 1/I = 0.832 and 0.914; the bootstrap gives means of 0.714
and 0.723 (ranges 0.22–2.05 and 0.29–1.72), increases of 0.92 and 0.85 times 1/I, and half-
sampling 0.038 and 0.051 (ranges 0–0.28 and 0–0.32). For xPass the half-season estimates
are 0.144 and 0.164, with 1/I = 0.027; the bootstrap gives 0.187 and 0.191 (1.60 and 1.00
times 1/I) and half-sampling 0.143 and 0.142. This check replaces an earlier five-draw check
without a fixed seed whose results were not saved. Reliability curves (fit-once / refit per half
at 25, 50, 75 and 100% of each half’s matches): xPass, league model 0.554/0.551, 0.766/0.766,
0.826/0.826, 0.865/0.866; xPass, passer offsets −0.488/0.390, −0.660/0.605, −0.689/0.707,


                                                   S90
Figure S14: Soccer above-expected metrics: Var(z) under the match bootstrap (filled) and
half-sampling (open), logarithmic scale; bars: 95% χ2 intervals; shaded band: the registered
range. Source: reports/paper/fig soccer ae var z.

−0.740/0.716; xG, league model 0.084/0.086, −0.157/ − 0.155, −0.013/ − 0.002, −0.111/ −
0.104; xG, shooter offsets −0.103/−0.104, −0.187/−0.177, −0.280/−0.273, −0.153/−0.104.


S3.12     Spearman–Brown extrapolation within the range of the

          data

Design (fixed before computing): nested subsets of the reliability curves; players included at
every size under both estimators; the split-half at a smaller size extrapolated by Spearman–
Brown to 100% of each half’s games and compared with the refit-per-half value observed
there; 95% intervals from a paired player bootstrap (2,000 draws). Positive differences mean
that the extrapolation is too low.




                                             S91
Table S25: Observed refit-per-half split-half at 100% minus the Spearman–Brown prediction
from 50% or 25% of the games, extrapolating from refit per half or from fit-once; n = players
common to all sizes. Rows for VAEP and VAEP + style use the corrected VAEP features
(deviation 7, Supplement S4).
                                   from 50%                                   from 25%
Metric          n refit per half       fit-once              refit per half      fit-once
xT             326 +0.005 [−0.08, 0.09] −0.002 [−0.08, 0.08] −0.007 [−0.11, 0.10] −0.027 [−0.13, 0.08]
VAEP           313 −0.034 [−0.16, 0.16] −0.041 [−0.17, 0.18] −0.080 [−0.31, 0.33] −0.020 [−0.28, 0.48]
VAEP + style 315 −0.029 [−0.19, 0.16] −0.372 [−0.49, −0.25] −0.055 [−0.25, 0.21] −0.308 [−0.49, −0.09]
shots, league 187 −0.046 [−0.18, 0.13] −0.047 [−0.18, 0.13] −0.107 [−0.32, 0.23] −0.102 [−0.31, 0.24]
shots, offsets 195 +0.206 [0.02, 0.47] +0.379 [0.16, 0.71]    +0.400 [0.02, 1.28] +0.691 [0.17, 2.27]
EPVA           244 +0.094 [−0.04, 0.26] −0.140 [−0.25, −0.02] −0.028 [−0.21, 0.26] −0.181 [−0.33, 0.01]




Figure S15: Spearman–Brown extrapolation from 50% to 100% of each half’s games, from
refit per half and from fit-once, against the observed refit-per-half value; bars: paired player-
bootstrap 95% intervals. VAEP and VAEP + style: corrected features (deviation 7). Source:
reports/paper/fig sb check.

S3.13      Further exploratory results

This subsection collects the tables and figures of the exploratory analyses of Section S3.6;
all were done after the registered analyses, with the timing and foreknowledge stated there.




                                                  S92
Table S26: Placebo pseudo-players (true split-half 0 by construction): mean (SD) over
scramblings, 20 per metric and 10 for EPVA. Rows for VAEP and VAEP + style use the
corrected VAEP features (deviation 7, Supplement S4).
                         Metric                   fit-once         refit per half
                         xT                       0.001 (0.046)    0.002 (0.044)
                         VAEP                     −0.006 (0.039)   −0.009 (0.036)
                         VAEP + style             0.348 (0.067)    0.005 (0.054)
                         xPass, league model      −0.020 (0.053)   −0.020 (0.053)
                         xPass, passer offsets    −0.462 (0.040)   0.005 (0.050)
                         xG, league model         −0.017 (0.082)   −0.019 (0.082)
                         xG, shooter offsets      −0.093 (0.086)   0.016 (0.101)
                         shots, league model      0.023 (0.052)    0.023 (0.052)
                         shots, shooter offsets   0.000 (0.080)    0.017 (0.082)
                         EPVA                     0.435 (0.035)    0.024 (0.051)


Table S27: Consequences for rankings (one game-parity split, players of the registered analy-
sis, aggregate figures only): top-20 retention between halves (chance in parentheses), top-10%
retention, and the share of the top fifth in one half that falls to the bottom half of the other
(mean of both directions; chance 0.5). Fit-once / refit per half. Rows for VAEP and VAEP
+ style use the corrected VAEP features (deviation 7, Supplement S4).
          Metric                    n    top 20         top 10%          top fifth to bottom half
          xT                       408   10 / 9         22/41 / 22/41    0.07 / 0.09
          VAEP                     408   3/2            10/41 / 11/41    0.34 / 0.35
          VAEP + style             408   6 / 3 (1.0)    19/41 / 10/41    0.24 / 0.36
          shots, league model      250   4/4            6/25 / 6/25      0.36 / 0.35
          shots, shooter offsets   250   1 / 3 (1.6)    4/25 / 7/25      0.44 / 0.32
          EPVA                     305   13 / 5 (1.3)   17/31 / 12/31    0.11 / 0.26




Figure S16: Consequences for rankings: top-10% retention between halves and the share of
the top fifth falling to the bottom half, fit-once against refit per half; dotted lines: chance.
Source: reports/paper/fig rank consequences.

                                                    S93
Table S28: Reliability curves of the registered metrics: split-half correlations (Pearson, fit-
once / refit per half) on nested subsets of each half’s games, inclusion threshold scaled
with the fraction, both estimators on the same players. Rows for VAEP and VAEP +
style use the corrected VAEP features (deviation 7, Supplement S4); their 100% column is
the corrected stage A (the same computation). The soccer above-expected metrics are in
Supplement S3.11.
        Metric                   25%                50%                  75%                  100%
        xT                       0.434 / 0.407      0.492 / 0.483        0.569 / 0.563        0.634 / 0.630
        VAEP                     0.129 / 0.147      0.172 / 0.137        0.245 / 0.211        0.251 / 0.201
        VAEP + style             0.234 / 0.084      0.529 / 0.164        0.522 / 0.312        0.475 / 0.202
        shots, league model      0.101 / 0.098      0.208 / 0.208        0.282 / 0.278        0.293 / 0.288
        shots, shooter offsets   −0.030 / 0.024     −0.020 / 0.059       0.071 / 0.196        0.117 / 0.281
        EPVA                     0.337 / 0.229      0.435 / 0.240        0.563 / 0.372        0.696 / 0.486




Table S29: The z-test trap on the soccer metrics: Var(z) with 95% χ2 intervals and the share
of players with |z| < 1.96, for fit-once half metrics with fixed-model standard errors, next to
the two registered combinations; draws, resampling and players as in the registered interval
analysis. The counter-example was registered (not as a hypothesis) and computed with an
exploratory module on the draws, resampling scheme and players of stage C (Supplement S4),
so the table and Figure S12 show the registered VAEP runs. With the corrected VAEP
features (deviation 7) the fit-once + fixed-model values are 1.44 [1.26, 1.66] (share 0.934) for
VAEP and 1.49 [1.31, 1.72] (share 0.926) for VAEP + style, so the two errors no longer offset
for VAEP + style; the corrected refit + fixed-model and refit + refit values are in Table S14.
              Metric             fit-once + fixed-model        refit + fixed-model     refit + refit
              xT                 1.79 [1.57, 2.06] (0.931)     1.60                    1.19
              VAEP               1.62 [1.41, 1.86] (0.941)     1.33                    0.64
              VAEP + style       1.15 [1.01, 1.33] (0.936)     3.25                    0.66




Table S30: Exploratory: Var(z) for VAEP with the corrected features (95% χ2 intervals),
refit and fixed-model standard errors, under the bootstrap with early stopping before and
after the repair of deviation 8 (corrected stage C, 200 draws per half), under half-sampling,
and under the bootstrap with the numbers of boosting iterations fixed at the full-season
early-stopping choices (224 scoring, 124 conceding); 100 draws per half for the last two,
paired with the registered draws; 408 players. Earlier values of this check computed with
the uncorrected features are withdrawn.
         Procedure                                           refit                   fixed-model
         bootstrap, early stopping, before the repair        0.678 [0.59, 0.78]      1.382 [1.21, 1.59]
         bootstrap, early stopping, weighted                 0.980 [0.86, 1.13]      1.382 [1.21, 1.59]
         half-sampling                                       0.897 [0.785, 1.034]    1.105 [0.967, 1.274]
         bootstrap, fixed iterations                         1.021 [0.894, 1.177]    1.629 [1.427, 1.879]



                                                     S94
Figure S17: Soccer split-half correlations under the registered inclusion rule and with an
additional requirement of at least 450 minutes in each half, for the parity split, random
halves of matches (xT only; mean over five seeds; bars: range) and random halves of actions
(fit-once); numbers are included players. The VAEP panel uses the corrected VAEP features
(deviation 7); all its values lie between 0.20 and 0.31, against 0.38 to 0.53 with the uncorrected
features. xT is not affected by deviation 7. Dashed lines: the values of Van Roy et al. (2020),
whose models were fitted on the Premier League 2017/18 and scored on 2018/19. Source:
reports/paper/fig r2 vanroy check.

S3.14      Robustness of the gaps and of the interval diagnostic

All analyses in this section were done after the registered analyses and are exploratory;
except for the remedy for the bootstrap at the end, which had a prediction written in
advance, they had no predictions. Sources: the record of analyses not in the registra-
tion (Supplement S4) and reports/cluster/, reports/random splits/, reports/zdiag/,
reports/r1/zdiag sim, reports/r1/remedy sim; the figures for the replication are aggre-
gate results from its records.


Team clusters. The intervals of the split-half correlations and of Var(z) assume inde-
pendent players, but teammates share games and tactics. Without refitting any model, the
saved player tables were resampled by team with replacement (a cluster bootstrap; Field and

                                               S95
Welsh, 2007) (2,000 draws), each player assigned to the team for which he played most. This
gives the uncertainty given the fitted results, from resampling players by team; it is not the
repeated-sampling uncertainty of the whole pipeline, which the random splits below reflect
in part. The team-cluster intervals of the split-half correlations are 0.84 to 1.46 times as
wide as the Fisher intervals in the Premier League (20 teams) and the NBA (30 teams), and
0.92 to 1.66 times in the replication (16 teams). Eight of the sixteen Premier League and
NBA ratios are below 1 (one of them 0.9999): the refit correlations of VAEP + style (0.84
registered, 0.88 corrected), the registered fit-once correlations of VAEP (0.96) and VAEP +
style (1.00), and the four ratios of the shot metrics (0.97–0.98). For the gap between fit-once
and refit per half, for which the registered analysis gives no interval, Table S31 gives the
team-cluster interval.


Random balanced splits. The registered analysis uses one split of each season. To see
how much a gap depends on that split, each metric was recomputed on ten random splits,
balanced by round in soccer and by swapping games to balance the number of games per
team in basketball (largest imbalance 3 games).
   Every gap larger than 0.05 in absolute value keeps its sign in all 2,000 team-cluster draws
and in all ten random splits. The corrected VAEP gap has a team-cluster interval that
excludes 0 on the registered split, but over random splits its mean is +0.014 and its range
includes 0; the value on the registered split is larger than in any of the ten random splits,
as is that of M6b in the replication. The interval and the random splits answer different
questions: the first holds the split fixed and varies the players, the second varies the split.
M9 is negative in every random split although its registered value is positive; C8 is decided
on the registered split. A paired resampling of games, with both halves refitted in every
draw, was not done: it is computationally heavy (both halves are refitted in every draw;
about 30 hours for 200 draws of EPVA, longer for VAEP), and the random splits already
vary which games fall in which half.



                                             S96
Table S31: Robustness of the gap fit-once − refit per half. Team cluster: 95% interval over
2,000 team resamples of the registered split, and the share of draws with the sign of the esti-
mate. Random splits: mean (minimum, maximum) over ten balanced random splits, and the
number of splits with the sign of that mean. “—”: not computed. Replication team-cluster
shares from reports/csl/cluster sensitivity.json (configuration hash 6c19d2bda6).
†
  Corrected VAEP features; ∗ registered run.
                                           team cluster                    random splits
   Metric                      gap 95% interval         same sign mean (min, max)          same sign
   Premier League 2015/16
   xT                       +0.004 [−0.006, +0.015]         0.78 +0.002 (−0.002, +0.007)       6/10
   VAEP†                    +0.049 [+0.015, +0.080]         1.00 +0.014 (−0.021, +0.047)       7/10
   VAEP∗                    −0.006 [−0.039, +0.021]         0.68 +0.019 (−0.008, +0.055)       8/10
   VAEP + style†            +0.273 [+0.193, +0.341]         1.00 +0.235 (+0.141, +0.292)      10/10
   VAEP + style∗            +0.175 [+0.134, +0.211]         1.00 +0.204 (+0.116, +0.270)      10/10
   NBA 2015–16
   shots, league model      +0.005 [−0.002, +0.012]         0.90 −0.000 (−0.005, +0.004)       5/10
   shots, shooter offsets   −0.164 [−0.185, −0.142]         1.00 −0.162 (−0.173, −0.154)      10/10
   EPVA                     +0.209 [+0.151, +0.274]         1.00 +0.226 (+0.160, +0.267)      10/10
   Replication (Chinese Super League 2019)
   M2                          −1.442 [−1.499, −1.377]      1.00 −1.432 (−1.491, −1.395)      10/10
   M4                          −1.210 [−1.271, −1.138]      1.00 −1.217 (−1.248, −1.197)      10/10
   M5                          −0.026 [−0.067, +0.015]      0.88 −0.024 (−0.051, +0.022)       8/10
   M6a                         +0.004 —                     0.61 +0.023 (−0.036, +0.056)       8/10
   M6b                         +0.390 [+0.282, +0.487]      1.00 +0.331 (+0.215, +0.380)      10/10
   M9                          +0.027 —                     0.92 −0.038 (−0.085, −0.003)      10/10
   M1, M3, M7a, M8       | · | ≤ 0.003 —               0.54–0.92 all within ±0.02                —


Errors common to all players. The registered interval runs (stage C) of the Premier
League (corrected VAEP features) and of the NBA were repeated with the same draws, and
the replication’s were rebuilt from its checkpoints, to compute, besides Var(z), the mean of
z, the uncentred mean of z 2 , quantiles of z and the common-mode share: the variance across
draws of the change in the metric averaged over players, divided by the mean over players
of each player’s variance across draws. The common-mode share is 0.2 to 1.7% for every
metric, half and resampling scheme (0.2 to 1.2% in the replication), largest for xT under the
refit bootstrap. For xT and the NBA these reruns used 100 draws per half (500 for xT and
200 for the NBA metrics, half-sampling, in the registered runs), so their values differ slightly
from the registered ones; for the two VAEP metrics they are the weighted-bootstrap runs of
deviation 8, with 200 draws per half, whose common-mode share is 0.7 to 0.9% for VAEP and


                                                  S97
0.5 to 0.6% for VAEP + style. With refit standard errors, the uncentred mean of z 2 is within
0.02 of Var(z) and centering the standard errors on each half’s mean change alters Var(z)
only in the third decimal (for EPVA, 1.287 to 1.291). With fixed-model standard errors both
differ more where the mean of z is not 0: for the corrected VAEP the uncentred mean of
z 2 is 1.419 against Var(z) = 1.382 (mean z 0.20), centering moves the fixed-model values by
up to 0.08 (VAEP + style 3.345 to 3.263, VAEP 1.382 to 1.334, xT 1.597 to 1.564), and the
differences are larger for the two VAEP metrics of the replication (Supplement S5.3). No
decision category changes. Table S32 shows what a common error would do. Errors common
to all players are therefore too small to explain the large registered VAEP standard errors
(0.64 and 0.66), which the error of deviation 8 explains, or the small EPVA standard errors
(1.29).


Table S32: Simulation of a common error (Supplement S2.8): Mik = ti + Uk + Vteam(i),k + eik
with 300 players in 20 teams, 2,000 replications. Coverage of the per-player interval Mi1 ±
1.96 SE for ti , the demeaned Var(z) (SD over replications in parentheses) and the uncentred
mean of z 2 , with standard errors that include the common error (complete) or leave it out.
Source: reports/r1/zdiag sim.
                             complete standard errors                    common error left out
                                                             2
          Common share   coverage   Var(z)          mean z       coverage     Var(z)          mean z 2
          0.00           0.950      0.995 (0.085)   0.999        0.950        0.995 (0.085)   0.999
          0.01           0.950      0.988 (0.085)   1.002        0.949        0.999 (0.086)   1.014
          0.05           0.950      0.942 (0.080)   0.999        0.943        0.998 (0.085)   1.059
          0.10           0.951      0.892 (0.076)   0.996        0.936        1.000 (0.085)   1.118
          0.30           0.949      0.684 (0.059)   0.998        0.891        1.011 (0.089)   1.482




A remedy for the bootstrap under a data-estimated prior. Proposition S4 at-
tributes part of the failure of the refit bootstrap to the inflation of a moment-estimated prior
variance. Holding the prior variance at its half-season estimate in every draw removes this
mechanism. In a simulation it brings Var(z) to 1.01–1.13 for both metric types in xG-like and
xPass-like designs and to 1.05–1.15 in a design with a weak prior (reports/r1/remedy sim).
The remedy was designed after the Premier League bootstrap had failed for the offset metrics
(4.67 and 0.54) and after the simulation; the prediction (Var(z) in [0.8, 1.25]) was written

                                                    S98
down before it was applied to real data. The prediction held for one of four metrics: the
Premier League xG shooter offsets, 4.67 to 1.22. For the Premier League passer offsets the
value went from 0.54 to 0.46, and for the replication’s M2 and M4 from 0.711 to 0.510 [0.43,
0.61] and from 1.062 to 0.670 [0.57, 0.80], all wider. The remedy addresses the mechanism
of Proposition S4, which dominates for the low-information xG offsets (1/I of 0.83–0.91);
the large standard errors of the high-information pass offsets (1/I about 0.03) have another
cause, not yet identified. It is therefore not a general remedy.


S3.15     Shared fitting against training size, validation by game, and

          splitting the season in time (exploratory)

The three checks in this subsection were added after all other analyses, without registra-
tion or predictions. Sources: reports/shared vs indep/, reports/vaep val by game/ and
reports/time split z/.


Shared fitting at equal training size. Each season was split at random into four groups
of games A, B, C and D: in the Premier League 36 of the 38 rounds, nine per group, so that
every team plays nine games in each group; in the NBA by game, with games swapped
until the teams’ numbers of games differ by at most three between any two groups. The
split-half correlation between A and B is computed on the same players (those above half
the registered half-season threshold in both A and B) in three ways: shared, one model fitted
on A+B scores both; independent, the model fitted on A+C scores A and that fitted on
B+D scores B; and quarter, the model fitted on A alone scores A and that fitted on B alone
scores B. Shared and independent fitting use the same amount of data per model, and in
both the scored quarter makes up half of its model’s data, so their difference isolates shared
fitting. Independent against quarter changes both the training size and the share of the
scored quarter in its own fit, so it isolates neither. VAEP uses the corrected pipeline with
the validation set drawn by action, as in Section 7. Ten splits (five for EPVA) with fixed


                                             S99
seeds; configuration hash d40b620173.

Table S33: Shared against independent fitting at equal training size (exploratory): mean
[minimum, maximum] over the splits of the split-half correlation between groups A and B;
same sign: splits in which shared − independent has the sign of its mean.
Metric                         splits shared                 independent          quarter             shared − independent       same sign
xPass, passer offsets (EPL)      10 −0.725 [−0.775, −0.683] 0.093 [−0.015, 0.216] 0.629 [0.538, 0.704] −0.817 [−0.933, −0.709]      10/10
xPass, league model (EPL)        10 0.702                   0.702                 0.702                −0.001 [−0.009, 0.005]        6/10
shots, shooter offsets (NBA)     10 0.064 [−0.038, 0.126]   0.146 [0.065, 0.203] 0.160 [0.086, 0.216] −0.081 [−0.108, −0.065]       10/10
shots, league model (NBA)        10 0.163                   0.164                 0.163                −0.001 [−0.005, 0.006]        8/10
VAEP + style (EPL)               10 0.372 [0.248, 0.444]    0.152 [0.024, 0.242] 0.103 [0.012, 0.181] 0.220 [0.168, 0.274]          10/10
VAEP (EPL)                       10 0.115 [−0.015, 0.200]   0.125 [0.013, 0.224] 0.129 [0.068, 0.233] −0.009 [−0.031, 0.017]         7/10
EPVA (NBA)                        5 0.478 [0.366, 0.531]    0.334 [0.226, 0.417] 0.309 [0.199, 0.384] 0.144 [0.114, 0.171]            5/5




     Shared fitting moves the correlation in the direction of the leakage in every split for
the four metrics with a player component, and leaves the league-level models and VAEP
unchanged. The between-player standard deviations under shared and independent fitting
are close (passer offsets 2.51 and 2.47 against 2.39 and 2.43; EPVA 2.83 and 2.82 against
2.78 and 2.86), so the difference in correlation is not a difference in spread. The contrast
independent − quarter is small except for the passer offsets (−0.536). For an offset metric
it is not an effect of training size alone: in the Gaussian random-effects model without
shrinkage, a fit on A+C scales the player’s signal in quarter A by 1 − B but the noise of
quarter A only by 1−B/2, whereas a fit on A alone scales both by 1−B (standard deviations
under quarter fitting 1.66 and 1.67). The correlations are between quarter seasons, so their
sizes are not those of the half-season analyses.


Early-stopping validation set drawn by game. The corrected VAEP pipeline draws
its 10% early-stopping validation set by action, so adjacent, correlated actions can fall on
both sides. Drawing it instead as 10% of the games (all their actions), with everything
else unchanged (configuration hash f0ef741b55), leaves the classifiers’ quality essentially
unchanged (AUC within 0.006, log loss within 0.0001 of Supplement Table S35). The split-
half correlations (fit-once / refit per half / cross-fit) become 0.245 / 0.215 / 0.240 for VAEP
(gap +0.030, against +0.049) and 0.450 / 0.274 / 0.373 for VAEP + style (gap +0.176,
against +0.273). The direction is unchanged; the size of the VAEP + style gap falls by

                                                                 S100
about a third, mainly through refit per half. This is a single run without resampling.


Splitting the season in time. The refit-per-half Var(z) was recomputed under three
splits with 100 draws per half (configuration hash 9577ca1bab): the registered parity split;
first half of the season against second half; and the same with the two rounds (NBA: seven
days) on each side of the boundary left out. Players are selected by the registered threshold
in each split.

Table S34: Refit-per-half Var(z) under three splits of the season (exploratory), with χ2 95%
intervals and the number of players. Registered values (parity split, 200 draws per half) for
comparison.
Metric                   resampling      registered   parity                     time                       time with gap
xT                       bootstrap           1.193    1.228 [1.08, 1.42] (408)   1.137 [0.98, 1.33] (342)   1.168 [1.01, 1.37] (333)
shots, league model      half-sampling       0.908    0.930 [0.79, 1.12] (250)   1.019 [0.86, 1.23] (241)   0.998 [0.83, 1.22] (206)
shots, shooter offsets   half-sampling       0.833    0.830 [0.70, 1.00] (250)   0.872 [0.74, 1.05] (241)   0.835 [0.69, 1.02] (206)
xPass, passer offsets    bootstrap           0.536    0.585 [0.51, 0.68] (343)   0.870 [0.75, 1.03] (300)   0.822 [0.70, 0.97] (290)
xPass, passer offsets    half-sampling       0.151    0.154 [0.13, 0.18] (343)   0.267 [0.23, 0.32] (300)   0.221 [0.19, 0.26] (290)



    For xT and the two shot metrics the three splits agree within their intervals. For the
passer offsets a time split raises Var(z) beyond the parity interval under both resampling
schemes. This is consistent with errors positively correlated across interleaved halves, but it
does not establish them: a time split also lets changes in form within the season enter the
difference, leaving out the boundary rounds does not raise Var(z) further, and the players
differ between splits. The half-sampling values stay far below 1 under every split, a second-
order effect for ratio metrics rather than an effect of the split. The replication’s M6a and
the Premier League VAEP were not rechecked.


Offset metrics against their league versions. For the refitted metrics, the correlation
across players within a half between the offset version and the league version (registered
players common to both; configuration hash cde3a2888a) is, in the two halves, Pearson 0.816
and 0.799, Spearman 0.899 and 0.885 for the Premier League passer offsets (343 players);
Pearson 0.910 and 0.939, Spearman 0.971 and 0.982 for the replication’s M2 against M1 (268
players), and 0.938 and 0.953, 0.981 and 0.983 for M4 against M3; and Pearson 0.991 and

                                                               S101
0.995, Spearman 0.990 and 0.993 for the NBA shooter offsets (250 players). The ratios of
their between-player standard deviations are 0.15 (Premier League), 0.23 to 0.38 (replication)
and 0.90 to 0.94 (NBA): the passer offsets rank players much as the league versions do on
a much smaller scale, and the shooter offsets, shrunk strongly, barely differ from the league
shot metric. Single realizations, without intervals.


Adding style features, split by split. For each of the ten random balanced splits of
Supplement Table S31, the change in split-half correlation from adding the style features was
computed under each estimator on the same players (configuration hash 8277d37d88; players
are selected in each split, 302 to 316 in the replication and 407 to 422 in the Premier League).
In the replication (M6b − M6a) the change is +0.253 under fit-once and −0.134 under refit
per half on the registered split, and over the random splits +0.257 [+0.206, +0.298] under
fit-once, positive in all ten, and −0.051 [−0.155, +0.027] under refit per half, negative in
eight (one of them −0.0004). In the Premier League (VAEP + style − VAEP, corrected
features) it is +0.224 and +0.001 on the registered split, and +0.222 [+0.196, +0.267] and
+0.001 [−0.029, +0.077] over the random splits. Under fit-once the gain is stable; under
refitting it is at most +0.027 in the replication, where it is usually a small loss, smaller
than on the registered split, and at most +0.077 in the Premier League. Single realizations,
without resampling intervals.



S4      Registrations and deviations

The registered analyses are organized in three stages: stage A, the split-half correlations un-
der the three estimators (Section 7.2); stage B, the resampling leakage weight λ̂ (in this paper
the cross-half sensitivity diagnostic); and stage C, the half-versus-half z test (Section 7.4).
They were registered at osf.io/r5hbw on 1 October 2026; the registration froze the analysis
code at commit ecd3adc. Revisions made before submission of the registration (data version;
H1 split into H1a and H1b; H2 restricted to five metrics; the fixed-model threshold of 1.25

                                             S102
in H3; full-season reliability made exploratory; Fisher z and χ2 intervals; half-sampling for
basketball; the shot-metric threshold and unit; the soccer threshold counted in SPADL ac-
tions) are disclosed in the registration itself and are not deviations. The following deviations
occurred after registration.

 1. Resumed runs used post-freeze code. Soccer stage A ran on the frozen code. Stages
    B and C were stopped by a memory guard and resumed with commits 299bb8b (one
    random stream per metric instead of one stream shared by the three soccer metrics) and
    5c9d8e1 (per-draw checkpoints; all draws generated first and then fitted, which gives
    the same draws as generating while fitting). Estimators, inclusion rules, numbers of
    draws and splits are unchanged; resumed and uninterrupted runs give identical results
    in a unit test, and λ̂ of xT is the same under the old and the new stream (0.113).

 2. Inclusion set for λ̂. The first soccer stage B took the median over players with at least
    100 actions in half A only (443) rather than over the registered players with at least 100
    in each half (408). It was recomputed on the same draws; the values for xT, VAEP and
    VAEP + style changed from 0.1135, 0.2025 and 0.3323 to 0.1135, 0.1991 and 0.3324.
    H2 is decided on the registered rule.

 3. Basketball runner written after registration. The runner for the basketball analyses and
    the shots-above-expected pipelines did not exist at the frozen commit. They implement
    the registered specification and call estimator functions present in the frozen commit
    (split-half correlations with Fisher intervals, half-sampling with the finite-population
    factor, the χ2 interval for Var(z)); an optional player restriction applies the registered
    EPVA inclusion rule. The EPVA model, the EPVA metric and the gate script are
    unchanged since the frozen commit; the shot pipelines refit the frozen shot-make model
    with its own fitting function on the prescribed games.

 4. Timeline. The registration expected the basketball analyses by mid-2027; they were
    run on 4–5 October 2026. No basketball split-half quantity had been computed before

                                             S103
    registration.

 5. Monte Carlo error not reported with the first runs. For λ̂ it was added by rerunning
    stage B with the registered random streams and draws (identical λ̂) and resampling the
    draws. For Var(z) it is given analytically: with B draws per half each squared standard
                                                 p
    error has relative standard deviation about 2/(B − 1), which inflates Var(z) by about
    2/(B − 1), i.e. about 1% for B = 200 and 0.4% for B = 500.

 6. Scope option added to the EPV code for the registered 6 s sensitivity analysis. With the
    default 4 s window the code uses the data layer’s transition flag exactly as before, so
    every registered result is unchanged.

 7. Implementation error in the VAEP features. Found on 10 October 2026 (the correction
    was committed the same evening); the handling was fixed before the corrected run.
    Described below.

 8. Implementation error in the early stopping of the VAEP refit bootstrap. Found on 19
    October 2026; the repair and the handling were fixed before the weighted-bootstrap
    runs. Described below.


Deviation 7: orientation of the VAEP features

What went wrong. The SPADL actions are cached with every team attacking towards
x = 105. The VAEP feature code applied the standard left-to-right transformation to the
game states a second time, which mirrored the states of every action by the away team. The
VAEP classifiers therefore saw away-team states as if the away team attacked the other goal,
and the features contain no home/away indicator that would let the model separate the two.
In three checked matches the mean start x of away-team shots was 92.9, 90.8 and 88.7 m
before the second transformation and 12.1, 14.2 and 16.3 m after it; home-team states were
unchanged. The labels and the value formula of VAEP were not affected.


                                            S104
What it affects. Both VAEP metrics in registered stages A, B and C, and the exploratory
analyses computed on them. Not affected: xT, the xPass and xG metrics (which read the
cached actions directly), all basketball results, the theory and the simulations. Within the
registered run the three estimators use the same model specification and feature construction
and differ only in the data on which the model is fitted, so all three carry the same orientation
error and the comparisons among them are internally consistent; but the specification itself
was worse, and the absolute VAEP reliabilities and the size of the VAEP + style gap rest
on it.


How it is handled. A corrected run, with the second transformation removed and the
same random streams, so that every draw is identical to the registered run, is reported as the
primary VAEP result: a corrective analysis made after the implementation error was found,
not part of the registration. Table 3 reports the corrected VAEP results; Tables S12 and S14
report the initial and corrected results side by side. H1a is decided the same way under
both runs; H2 and H3 are decided on the registered values (under the frequency-weighted
bootstrap of deviation 8 the refit values of both VAEP variants lie in the registered range),
and the Spearman correlation with the corrected values is given as a post-hoc description
only. Exploratory analyses that used VAEP are reported only for the corrected run.

Table S35: VAEP classifier quality on the date split used before registration (304 training
and 76 test matches), test set; registered features → corrected features.
         Model          scoring AUC     conceding AUC   scoring log loss   conceding log loss
         VAEP           0.762 → 0.803   0.790 → 0.794   0.0547 → 0.0527    0.0146 → 0.0144
         VAEP + style   0.761 → 0.801   0.784 → 0.797   0.0545 → 0.0529    0.0147 → 0.0144




Results of the corrected run. Stage A (408 players; fit-once / refit per half / cross-fit):
VAEP 0.251 / 0.201 / 0.239, gap +0.049 (registered 0.378 / 0.384 / 0.381, gap −0.006);
VAEP + style 0.475 / 0.202 / 0.319, gap +0.273 (registered 0.702 / 0.527 / 0.617, gap
+0.175). H1a holds under both runs. Stage C (200 bootstrap draws per half, no draw


                                               S105
discarded; registered values in parentheses): VAEP fixed-model 1.382 [1.210, 1.593] (1.330),
refit with the frequency-weighted bootstrap of deviation 8 0.980 [0.858, 1.130] (0.644); VAEP
+ style fixed-model 3.345 [2.929, 3.857] (3.247), refit 0.863 [0.756, 0.995] (0.664). With the
corrected features but before the repair the refit values were 0.678 [0.594, 0.782] and 0.642
[0.563, 0.741]; these are superseded. The fixed-model part of H3 holds under both runs; the
refit part fails in the registered run; under the frequency-weighted bootstrap the refit values
lie in the registered range. Stage B (λ̂, 20 draws, the registered random streams, frequency-
weighted bootstrap): VAEP 0.205, VAEP + style 0.322 (registered 0.199 and 0.332; with the
corrected features before the repair 0.202 and 0.336, Monte Carlo standard errors 0.004 and
0.006). λ̂ hardly changes, but the gaps do (VAEP −0.006 to +0.049, VAEP + style +0.175
to +0.273), so the positions of the two VAEP metrics among the five H2 metrics change on
the gap axis: with the corrected values the Spearman correlation is +0.9 (registered +0.5).
H2 is decided on the registered values; the corrected correlation is a post-hoc description,
not a decision.


Exploratory analyses. The exploratory analyses built on VAEP (reliability curves,
placebo, in-range Spearman–Brown comparison, rankings) are reported only for the cor-
rected features.   The z-test counter-example was registered (not as a hypothesis) and
computed with an exploratory module on the draws, resampling scheme and players of stage
C; it is shown for the registered run, with the corrected values beside it (1.44 for VAEP, 1.49
for VAEP + style; Table S29); after the correction the two errors no longer offset for VAEP
+ style. The comparison with published split-half values has been rerun with the corrected
features: the VAEP values now lie between 0.20 and 0.31, against 0.38 to 0.53 before, and
agree with the published 0.25 (Section S3.6). The bootstrap with fixed numbers of boosting
iterations and half-sampling have been rerun with the corrected features, 100 draws per
half paired with the original runs (refit Var(z) 1.021 and 0.897; Table S30); the values
with the uncorrected features (0.876 and 0.788) are withdrawn. The covariance leakage



                                             S106
diagnostic has been rerun with the corrected features, the frequency-weighted bootstrap
and the random streams of stage B (reconstructed gaps +0.004 and +0.294 for VAEP and
VAEP + style; Section S3.6); the values with the uncorrected features (+0.007 and +0.326)
and those with the corrected features before the repair (+0.011 and +0.405) are withdrawn.


Deviation 8: copies of training rows in the early-stopping validation

set

What went wrong. This is data leakage in the sense of machine learning: copies of
training rows in the validation set (Kaufman et al., 2012; Kapoor and Narayanan, 2023),
the same overlap of bootstrap samples with training points that makes naive bootstrap error
estimates optimistic (Efron and Tibshirani, 1997). The VAEP classifiers stop early on a
random 10% of the rows used as a validation set. In the game bootstrap, a game drawn k
times entered the design matrix k times, so copies of training actions sat in the validation set
and early stopping did not trigger. On the first half of the Premier League season (corrected
features) the original fits stop after 106 and 154 rounds (scoring and conceding); in each of
four diagnostic bootstrap draws both models ran to the maximum of 500 rounds, and the
same draws refitted without the duplicated copies and without weights stopped after 50 to
171 rounds; the rounds after the repair are given below.


What it affects. Every refit with resampling with replacement and early-stopped gra-
dient boosting: the refit-bootstrap columns of stage C for VAEP and VAEP + style (the
refit part of H3), λ̂ of stage B (bootstrap draws), the covariance leakage diagnostic and the
exploratory comparison with fixed numbers of boosting iterations in the Premier League,
and the bootstrap columns of M6a and M6b in the replication. Not affected: every split-half
correlation, the random splits, the placebo analysis, half-sampling (basketball; the replica-
tion’s C4, decided under half-sampling), every fixed-model bootstrap, xT, and the pass and
shot models, which do not stop early.


                                             S107
How it is handled. The repair, the frequency-weighted bootstrap, fits a game drawn k
times once, with weight k; without duplicated games the fit is identical to the registered
one (the same numbers of rounds and a difference of 0 in every player metric), so no split-
half result changes. That identity does not show equivalence when a draw repeats games:
weighting is not the same fit as duplication, the duplicated-games bootstrap. (In the code and
result files the frequency-weighted bootstrap is called weighted and the fixed-model bootstrap
fixed-formula.) In the version used (HistGradientBoostingClassifier, scikit-learn 1.9.1)
the bin thresholds use the weights, through a weighted subsample of 200,000 rows (each
half has about 310,000), but the minimum leaf size of the classifiers (200) counts rows, not
weights, and the validation split differs. Three exploratory checks compare the frequency-
weighted bootstrap with the duplicated-games bootstrap without the leak (duplicated games
kept, validation set drawn by action so that all copies of an action fall on the same side),
on the same draws. The first, on eight draws of the first half, gives single-draw player-level
differences of 0.4 to 0.7 between-draw standard deviations and correlations across players of
0.90 to 0.98, so the two are not the same fit; early stopping triggers under both (after 50
to 149 rounds with the frequency-weighted and 50 to 191 in the duplicated-games bootstrap
for VAEP, 44 to 267 and 85 to 336 for VAEP + style; original fits 106 / 154 and 237 /
223). The second, on eight new draws of each half with the values of every draw saved
(reports/vaep boot repair/dedup both.md, configuration hash bbab8036f0; the 385 and
391 of the 408 registered players with a value in every draw of the first and the second
half; the others had no game drawn in some draw), gives the ratio of the player-averaged
between-draw variances, weighted over literal, with 95% intervals from 2,000 resamples of
whole draws, which keep the dependence between players within a draw: for VAEP 1.03 [0.97,
1.09] in the first half, 1.00 [0.92, 1.08] in the second and 1.01 [0.95, 1.07] for the denominator
of z, the sum of the two halves’ variances; for VAEP + style 1.12 [0.96, 1.41], 1.11 [1.00,
1.26] and 1.12 [1.00, 1.32]. This is a sensitivity check at the level of the average variance.
             p
Since zℓ,i =    Di /Li zw,i , with Di and Li the two halves’ summed variances under the


                                              S108
frequency-weighted and the duplicated-games bootstrap, applying the average ratio to Var(z)
is a common-factor approximation; the per-player, re-centered computation of the third
check below does not need it. A third check (reports/vaep boot repair/dedup hetero.md,
configuration hash 9a980bd994; all 408 players, each player’s variance from the draws in
which he appears; no refitting) works player by player. For player i, Di and Li are the sums
over the two halves of his between-draw variances under the frequency-weighted and under
the duplicated-games bootstrap, and ri = Di /Li . The pooled ratio

                                      P        P
                                        i Di      Li ri
                                   R= P      = Pi       ,
                                        i Li     i Li



an Li -weighted mean of the ri , is 1.00 for VAEP and 1.10 for VAEP + style. It differs in
                                               P
general from the unweighted mean r̄ = P −1 i ri , through the Monte Carlo noise of the
eight-draw ratios and through heterogeneity between players. The common-factor approx-
imation, which multiplies the weighted-bootstrap Var(z) of 0.980 and 0.863 by R, gives,
as an approximate statement about the duplicated-games bootstrap, 0.98 [0.93, 1.03] and
0.95 [0.84, 1.12] for the duplicated-games bootstrap. The per-player computation replaces
                                                                     2
it: the ri are heterogeneous across players (their correlation with zw,i is −0.05 [−0.09, 0.04]
for VAEP and −0.06 [−0.07, 0.04] for VAEP + style), and the variance over players of
                                            √
the converted statistic, re-centered, Vari ( ri zw,i ), is 1.03 and 0.97. Its draw-resampling
interval is not reported, because resampling the eight draws itself changes the noise in the
ratios. As an additional sensitivity analysis, with the ratios rescaled to r̃i = ri R/r̄, so
                                                                   √
that their unweighted mean equals R (r̄ = 1.076 and 1.167), Vari ( r̃i zw,i ) is 0.958 [0.90,
1.02] and 0.916 [0.81, 1.12]. Since the rescaling multiplies every ri by the same constant,
      √                          √
Vari ( r̃i zw,i ) = (R/r̄) Vari ( ri zw,i ) exactly, and the difference between the two versions
is the gap between r̄ and R, which is sensitive to the Monte Carlo noise in the estimated
ratios but may also reflect heterogeneity between players; we treat neither version as bias-
corrected. All values lie inside the registered range. The intervals, from resampling whole



                                             S109
draws, carry only the uncertainty of the variance ratios estimated from eight draws, not
that of the duplicated-games bootstrap’s Var(z) itself. The checks are therefore a sensitivity
comparison: they are consistent with the weighted-bootstrap results but do not validate
per-player standard errors, and beyond these approximations they make no claim about the
duplicated-games bootstrap; the first check’s ratios (first half only: 0.98 and 1.05) lie within
the intervals above. The frequency-weighted version remains the primary result, and the
duplicated-games bootstrap was not rerun in full. With the same draws, random streams
and the corrected features of deviation 7, the affected results were rerun. As for deviation
7, the registered results stay as registered and decide the hypotheses, and the weighted-
bootstrap results are reported beside them as the primary VAEP results, as a corrective
analysis made after the error was found. Stage C refit Var(z): VAEP 0.678 [0.59, 0.78]
before and 0.980 [0.86, 1.13] after the repair (share of |z| < 1.96: 0.951), VAEP + style
0.642 [0.56, 0.74] and 0.863 [0.76, 1.00] (0.980); fixed-model values unchanged (1.382, 3.345).
Stage B: λ̂ 0.202 → 0.205 and 0.336 → 0.322 (Monte Carlo error about 0.005, computed for
the same design before the repair); the Spearman correlation of H2 with the corrected values
is unchanged (+0.9). Covariance diagnostic: reconstructed gaps +0.004 (actual +0.049) and
+0.294 (actual +0.273), shares 0.012 and 0.525. The improvement of the bootstrap with
fixed numbers of iterations (0.678 → 1.021) is explained: fixing the iterations bypassed the
error. In the replication the frequency-weighted bootstrap gives 0.720 [0.62, 0.85] for M6a
(before the repair 0.504) and 0.786 [0.68, 0.92] for M6b (before the repair 0.712), both still
below the registered range; shares of |z| < 1.96: 0.975 for M6a, 0.969 for M6b. The registered
C4 decision for M6a (half-sampling, 0.654) is unaffected.


Registered analyses reported only here, and registered analyses not

done

Six-second transition window (registered sensitivity analysis). Possessions in
which a shot or the end of the possession follows within 6 s, rather than 4 s, of the ball

                                             S110
crossing half court were excluded as transition possessions. With the threshold set to 4 s,
the implementation reproduces the original transition flag on all 118,956 possessions with a
front-court entry. Increasing the threshold to 6 s reduces the modeled scope from 84,560 to
70,338 possessions. Split-half correlations (fit-once / refit per half / cross-fit; registered 4 s
values in parentheses): shots with the league model 0.282 / 0.279 / 0.281, 214 players (0.293
/ 0.288 / 0.294, 250 players); shots with shooter offsets 0.115 / 0.263 / 0.133 (0.117 / 0.281
/ 0.133); EPVA 0.672 / 0.464 / 0.470, 295 players (0.696 / 0.486 / 0.482, 305 players). No
conclusion changes.


Registered analyses not done. Two analyses listed in the registration were not car-
ried out as specified. (1) Full-season reliability, registered as exploratory: the reliability
of the full-season metric is the correlation between two independent seasons and cannot
be observed from one season; only the comparison within the range of the data was made
(Supplement S3.12), and the model-based rerun estimator was validated in simulation but
not applied to the real data. (2) The reliability of the components of EPVA is left to the
companion analysis of EPVA, in which those components are defined and reported.


The addendum registration (Chinese Super League 2019)

The replication of Section 8 was registered as an addendum in the same OSF project
(osf.io/xd3gf, 11 October 2026; embargoed), with the analysis code frozen at commit
883cefe. Before registration the data had been inspected only for structure and counts (file
formats, clock alignment, coordinate directions, event sequences, missing matches), and the
pass tracking features and defensive instances had been built; no reliability quantity had
been computed. The registration discloses prior published uses of these data. Corrections
made before submission of the addendum are part of the registered text. Three deviations
occurred after it, and one analysis outside the registration was added (see the end of this
subsection):


                                              S111
 1. Order of computation. The registration lists M2, M5 and M6 before M3, M4, M1 and
     M7. To use the machine while the corrected VAEP stage C of the first registration ran,
     the light metrics (M1–M5, M7) were run first; M6 ran after M7. Metric definitions,
     draws and decision rules are unchanged, and no result was seen before the order was
     changed.

 2. Code edited after the freeze, outside the replication’s runner. Exploratory modules of
     the first analysis were edited for the reruns of deviation 7. The replication’s runner uses
     one function from them (the placebo mapping), which is unchanged; the pipelines, the
     above-expected code, the estimators and all modules of the replication are as frozen.

 3. Implementation error in the early stopping of the bootstrap. The error of deviation 8 of
     the first registration also affects the bootstrap columns of M6a and M6b. They were
     rerun with the frequency-weighted bootstrap and the same draws (M6a refit 0.504 →
     0.720; M6b 0.712 → 0.786); the registered values decide, and C4 is decided under half-
     sampling, which is unaffected.

   Post-hoc check outside the registration. After the registered analyses were complete, the
refit intervals of M6a, for which C4 failed, were recomputed with the numbers of boosting
iterations fixed at the full-season choices, under half-sampling with the first 100 draws per
half of the registered random streams. The same check under the bootstrap was added after
the half-sampling result had been seen, to match the design of the corresponding Premier
League check. Both are exploratory and do not change the decision on C4 (Supplement S5.3).



S5      The replication: design details and further results

S5.1     Design details

Matches are split by the parity of the round, 118 matches in one half and 119 in the other,
so that every team has 14 or 15 matches in each half. The first registration split by the

                                             S112
parity of the position in date order, which in this league would give some teams 8 matches
in one half and 22 in the other; the change was made before registration. The estimators
are those of Section 3.3, with refit per half as the primary estimator, and every estimated
component (including data-estimated prior variances, player style vectors and the xT grid) is
re-estimated on the prescribed matches. Intervals are checked with the half-versus-half z test,
with 200 draws per half for each combination of resampling scheme (half-sampling; bootstrap
with replacement) and standard error (fixed-model; refit). The registered z diagnostic rule
is applied under half-sampling, because Proposition S4 predicts that the bootstrap inflates
a data-estimated prior variance; the bootstrap results serve to test that prediction. Placebo
players are built as in Section S3.6, with 20 league-wide scramblings. Every prediction is
decided on the point estimate by its registered rule; Fisher z and χ2 intervals are reported
and do not change a decision. “About 0” means within ±0.05, a band fixed before any result
on these data, and before the corrected Premier League VAEP gap (+0.049) was computed,
and chosen from the first registration’s results (league-level differences of at most 0.006,
differences with a player component of at least 0.16).
    Table S36 lists the eleven metrics; full definitions are in the registration. Above-expected
metrics are completions above expectation per 100 open-play passes and crosses, action-value
metrics are sums per 90 minutes, and players need at least 100 passes in each half for the
pass metrics (268 players) and 100 actions for the action-value metrics (321 for xT). The
style vector of M5 and M6b consists of the 30 per-match style features defined by Guan et al.
(2024) on these data, averaged over the matches used for fitting; it carries no player identity
but partly identifies the player, as style vectors computed from event data are known to
do (Decroos and Davis, 2020). M8 is the defensive-anticipation metric of Wu and Swartz
(2023), computed on these data with fixed gradient-boosting settings. M7b uses a published,
fixed pitch-value grid (Shaw, 2020),1 so it has no estimated component. The VAEP of M6
   1
     The two published analyses of these data cite the repository that contains the grid as Shaw (2019), and
so does the registration; according to the repository’s history it was created in 2020 and the grid added in
June 2020. The data on which the grid was estimated are not documented, but they are not these data.



                                                   S113
uses the corrected features (deviation 7, Supplement S4).

Table S36: Metrics of the replication and the direction of leakage expected under the regis-
tration.
Code        Metric                                                                 Expected leakage
M1 / M2     xPass, league model / with passer offsets (event features)             ≈ 0 / negative
M3 / M4     as M1 / M2, adding five defensive-pressure features from track-        ≈ 0 / negative
            ing
M5          xPass with the published style vector of the passer                    negative
M6a / M6b   VAEP / VAEP with the published style vector                            ≈ 0 / positive
M7a / M7b   xT fitted on these data / published fixed grid                         ≈ 0 / none by construction
M8          published defensive-anticipation metric (gradient boosting)            negative
M9          flexible league xPass: positions and velocities of all players, gra-   ≈ 0 (memorization test)
            dient boosting, no identity




S5.2      Results: further detail

Negative leakage (C1, C2). As predicted by C1, fit-once gives a lower correlation than
refitting for passes completed above expectation with passer offsets, and the difference is
large enough to reproduce the sign reversal observed in the Premier League: fit-once reports
−0.753 [−0.80, −0.70] where refit per half reports 0.689 [0.62, 0.75], almost the values found
for the Premier League (−0.740 and 0.716, Section S3.5). The tracking-based version shows
the same reversal (−0.650 against 0.560), and for the league-level controls, including VAEP
(M6a), fit-once and refit per half agree to within 0.004 (C2), cross-fit to within 0.015. For
the pass metric with the published style vector (M5), the fit-once value is below the refit
value as predicted, by a small margin (0.565 against 0.591): the direction agrees with the
prediction, but the size is within the noise of a team-cluster resampling ([−0.067, +0.015])
and of random splits (mean −0.024, range −0.051 to +0.022, eight of ten negative; both
exploratory, after the registered analyses), so the evidence for the predicted direction is
weak; its cross-fit value is far lower (0.389), which we note as an exploratory observation:
for this metric cross-fitting lies below refit per half. The discrepancy is consistent with a
non-zero covariance Āc of Section 4.3, a difference in conditional means, or both; one possible
mechanism is that the style features partly identify the player.

                                                   S114
Table S37: Registered predictions of the replication and their decisions (audit record; moved
from the main text). Decisions are on point estimates; “about 0” is ±0.05. Var(z) values
are from half-sampling; the C5(a) ratios are from the bootstrap, as registered. Seven hold
in full, one holds in part and two do not hold.
      Prediction                       Result                            Decision
C1    M2: fit-once below refit per     −0.753 against 0.689              holds
      half
C2    |fit-once − refit| < 0.05 for    0.001, 0.003, 0.004, 0.002;       holds
      M1, M3, M6a, M7a; M7b            M7b identical
      identical
C3    M5: fit-once below refit;        M5: 0.565 against 0.591 (gap      holds
      M6b: fit-once above refit        within ±0.05); M6b: 0.589
                                       against 0.199
C4    fixed-model Var(z) < 1 for       0.048, 0.103, 0.722; M6b          holds except M6a (refit Var(z) < 0.8)
      M2, M4, M5 and > 1.25            3.794; M3 0.850; M6a 0.654
      for M6b; refit Var(z) in
      [0.8, 1.25] for M3, M6a
C5    (a) bootstrap increase of the    (a) 1.01, 1.06, 0.82, 1.04; (b)   holds
      prior variance over 1/I in       0.165, 0.216
      [0.5, 2] for M2, M4; (b) refit
      Var(z) < 1 for M2, M4
C6    placebo fit-once < −0.05         −0.382, −0.229, −0.159;           holds
      for M2, M4, M5, > 0.05           M6b 0.496; M3 0.008, M6a
      for M6b, within ±0.05 for        −0.012, M9 0.012; refit
      M3, M6a, M9; placebo refit       −0.005 to 0.013
      within ±0.05 for all
C7    gap and placebo fit-once         gaps −1.210 against −1.442;       does not hold
      lower for M4 (tracking) than     placebo    −0.229   against
      for M2 (events)                  −0.382
C8    M9: |gap| and |placebo fit-      0.027; 0.012                      holds
      once| < 0.05
C9    M6b: fit-once at 50% extrap-     0.638 against 0.205               holds
      olated by Spearman–Brown
      above refit at 100%
C10   M8: fit-once below refit         0.921 against 0.920 (differ-      does not hold
                                       ence +0.001)


Leakage through published player features (C3, C4, C6, C9). Apart from C1, the
strongest result concerns VAEP with the published style vector (M6b). Fit-once raises its
split-half from 0.199 [0.09, 0.30] under refit per half to 0.589 [0.51, 0.66], a gap of +0.390
(C3). On placebo players, whose true split-half is 0, fit-once gives 0.496 on average against
0.013 under refit per half (C6). Its fixed-model standard errors are far smaller than the half-
season variation, Var(z) = 3.794 [3.27, 4.46] (C4). And the usual extrapolation overstates the
reliability: the fit-once split-half at 50% of the matches, extrapolated by Spearman–Brown,


                                                    S115
Table S38: Split-half correlations in the replication (Pearson, 95% Fisher z intervals); gap
= fit-once − refit per half. M7b has no estimated component, and the three estimators give
values identical to all digits.
             Metric    n    fit-once                refit per half       cross-fit     gap
             M1       268   0.744 [0.69, 0.79]      0.745 [0.69, 0.79]   0.742       −0.001
             M2       268   −0.753 [−0.80, −0.70]   0.689 [0.62, 0.75]   −0.781      −1.442
             M3       268   0.613 [0.53, 0.68]      0.616 [0.54, 0.69]   0.609       −0.003
             M4       268   −0.650 [−0.71, −0.58]   0.560 [0.47, 0.64]   −0.682      −1.210
             M5       268   0.565 [0.48, 0.64]      0.591 [0.51, 0.66]   0.389       −0.026
             M6a      321   0.337 [0.24, 0.43]      0.333 [0.23, 0.43]   0.342       +0.004
             M6b      321   0.589 [0.51, 0.66]      0.199 [0.09, 0.30]   0.321       +0.390
             M7a      321   0.708 [0.65, 0.76]      0.710 [0.65, 0.76]   0.695       −0.002
             M7b      321   0.745                   0.745                0.745            0
             M8       152   0.921 [0.89, 0.94]      0.920 [0.89, 0.94]   0.919       +0.001
             M9       268   0.196 [0.08, 0.31]      0.168 [0.05, 0.28]   0.172       +0.027


gives 0.638, against 0.205 observed under refit per half at 100% (C9). This is the pattern of
VAEP with player style in the Premier League (Section 7), but the style features here were
defined and published on these data before this study (Guan et al., 2024), so the leakage
does not depend on features designed for it, although the VAEP + style metric itself is
constructed here. In the exploratory analyses (Supplement S5.3) fit-once lies above refit per
half by 0.36 to 0.49 at every sample size, the top-20 retention between halves is 0.50 under
fit-once against 0.25 under refit per half (chance 0.06), and the Spearman–Brown point at
which the split-half would reach 0.7 is about 27 rounds per half from fit-once against about
136 from refit per half, about five times more; both lie beyond the 15 rounds per half of a
season and are extrapolations.


Resampling with a data-estimated prior (C5). Proposition S4 predicts that the boot-
strap raises the moment estimate of the prior variance of the passer offsets by about 1/I.
Over 50 bootstrap draws per half, the increase divided by 1/I is 1.01 and 1.06 for the event-
based offsets and 0.82 and 1.04 for the tracking-based offsets, all within the registered range
of 0.5 to 2. Proposition S5 predicts that half-sampling makes the refit standard errors of
these above-expected metrics too large; the refit Var(z) is 0.165 and 0.216. Both predictions,
registered before the data were analyzed, hold on independent data; this supports the two


                                               S116
first-order propositions on independent data. The registered counter-example of Proposi-
tion 2 (fit-once metrics with fixed-model standard errors) gives Var(z) between 0.83 and
0.95 for every one of the seven metrics tested (Figure S18), so the self-check gives values
close to one even where fit-once reverses the sign of the reliability (M2, 0.85 [0.72, 1.01]) or
nearly triples it (M6b, 0.92 [0.79, 1.08]).


Refit standard errors of VAEP (C4, M6a). The refit standard errors of the league-
level VAEP are large relative to the half-season variation, Var(z) = 0.654 [0.56, 0.77], so
C4 fails for M6a. Unlike the Premier League VAEP metrics, whose refit Var(z) under the
frequency-weighted bootstrap is 0.980 and 0.863 (Section 7), M6a stays below the registered
range both under half-sampling, which the error does not affect, and under the frequency-
weighted bootstrap (0.720 [0.62, 0.85]; registered 0.504). The cause has not been established.
In a post-hoc check that was not registered, fixing the numbers of boosting iterations at the
full-season choices left the half-sampling value, on which C4 is decided, essentially unchanged
(0.654 to 0.675 [0.58, 0.79]) and moved the bootstrap towards 1 (0.504 to 0.766 [0.66, 0.90]),
still below the registered range; the bootstrap part was added after the half-sampling result
had been seen, to match the design of the Premier League check (Supplement S5.3).


A prediction that failed (C7). The registration reasoned that tracking features reduce
the idiosyncratic noise, so that the fit-once bias of the tracking-based offsets should come
closer to its limit of −1 than that of the event-based offsets. Both registered comparisons
go the other way: the gap is −1.210 for the tracking version against −1.442 for the event
version, and the mean placebo fit-once value is −0.229 against −0.382. The tracking versions
also have lower refit-per-half reliability (0.616 against 0.745 for the league models, 0.560
against 0.689 with offsets). One possible explanation, which we have not tested, is that the
tracking features absorb part of the variation that the event model attributes to players,
leaving less for the offsets to absorb; the registered reasoning considered only the reduction
of idiosyncratic noise.

                                              S117
A second prediction that failed (C10). The registration expected negative leakage for
the published defensive-anticipation metric (M8), because its covariates include the player’s
own movement 0.5 s earlier, which partly identifies the player. Fit-once gives 0.921 [0.89,
0.94], refit per half 0.920 [0.89, 0.94] and cross-fit 0.919, so the prediction fails by 0.001,
and no leakage is visible in either direction. Every player has at least 10,000 instances in
each half, about 7.4 million in all, and the reliability is high. A possible explanation, which
we have not tested, is that both the sampling noise of a player’s metric and the estimation
noise of the model are small relative to the differences between players, so that any leakage
is too small to see. The intervals of M8 (half-sampling only, 50 draws per half, as registered)
give Var(z) = 0.873 [0.71, 1.11] under refit and 0.920 [0.74, 1.17] with fixed-model standard
errors; no prediction was registered for them. In an exploratory check, the construction of
the original paper, with the model fitted on one half and the metric computed on both, also
gives 0.921 whichever half is used for fitting, so for this published metric that construction
does not change the conclusion about its reliability.


A flexible league-level model (C8). The flexible pass model (M9) shows no visible
memorization leakage on the registered split (gap +0.027, placebo fit-once 0.012; Supple-
ment S5.3). The gap is not stable across splits: in all ten random balanced splits, an
exploratory check added after the registered analyses, it is negative (mean −0.038, range
−0.085 to −0.003; beyond ±0.05 in three of the ten), while M6a, part of C2, exceeds 0.05 in
one of the ten (+0.056; mean +0.023). C8 is decided on the registered split and holds, but
the result is sensitive to how the season is split; one possible explanation of the instability,
which we have not tested, is that the positions of the other players partly identify the passer,
which for an above-expected metric would produce negative leakage (Section 5).


Deviations. Three are recorded (Supplement S4). The bootstrap columns of M6a and
M6b are affected by the early-stopping error of deviation 8 of the first registration and were
rerun with the frequency-weighted bootstrap (M6a refit 0.504 → 0.720; M6b 0.712 → 0.786

                                             S118
[0.68, 0.92]; both still below the registered range); C4 is decided under half-sampling and
is unaffected. The light metrics were run before M6, which the registration listed earlier,
to use the machine while another analysis ran; only the order of computation changed, and
no result was seen before the change. And code outside the replication’s runner was edited
after the freeze for the reruns of deviation 7; the replication uses one function from those
modules, which is unchanged. The gradient-boosting metrics also depend on the order of
the rows through their internal validation split; this is outside the scope of the registration
and changes no decision (Supplement S5.3).


S5.3      Pre-registered replication: further results

Source: the records of the replication’s registered and exploratory analyses (Section 8);
aggregate results only, without player names or rankings.

Table S39: Replication: Var(z) of the half-versus-half z test on refit-per-half metrics, 95%
χ2 intervals, 200 draws per half (M8: half-sampling only, 50 draws per half, as registered);
no draw discarded. C4 is judged under half-sampling. The last column is the registered
counter-example (fit-once metrics with fixed-model standard errors, half-sampling), for which
no prediction was registered. Registered values; the bootstrap refit values of M6a and M6b
are affected by the early-stopping error of deviation 8 (Supplement S4), and under the
frequency-weighted bootstrap they are 0.720 [0.62, 0.85] for M6a and 0.786 [0.68, 0.92] for
M6b; fixed-model values are unaffected.
                      half-sampling                           bootstrap                counter-example
    Metric refit              fixed-model        refit              fixed-model        fit-once + fixed
    M2     0.165 [0.14, 0.20] 0.048 [0.04, 0.06] 0.711 [0.60, 0.85] 0.064 [0.05, 0.08] 0.847 [0.72, 1.01]
    M3     0.850 [0.72, 1.02] 0.849 [0.72, 1.01] 1.118 [0.95, 1.33] 1.103 [0.94, 1.32] 0.889 [0.76, 1.06]
    M4     0.216 [0.18, 0.26] 0.103 [0.09, 0.12] 1.062 [0.90, 1.27] 0.141 [0.12, 0.17] 0.904 [0.77, 1.08]
    M5     0.726 [0.62, 0.87] 0.722 [0.61, 0.86] 0.944 [0.80, 1.13] 0.992 [0.84, 1.18] 0.826 [0.70, 0.99]
    M6a    0.654 [0.56, 0.77] 0.989 [0.85, 1.16] 0.504 [0.43, 0.59] 1.254 [1.08, 1.47] 0.889 [0.77, 1.04]
    M6b    0.684 [0.59, 0.80] 3.794 [3.27, 4.46] 0.712 [0.61, 0.84] 4.817 [4.15, 5.66] 0.920 [0.79, 1.08]
    M8     0.873 [0.71, 1.11] 0.920 [0.74, 1.17] —                  —                  0.947 [0.77, 1.20]


   The refit bootstrap gives Var(z) = 1.06 for M4, which is close to one although C5(a)
shows that it inflates the prior variance: two biases combine there, and this does not make the
bootstrap usable for such pipelines. For the two VAEP metrics the halves differ in level (mean
z between 0.09 and 0.47), so the uncentred mean of z 2 exceeds Var(z) by 0.01 to 0.21 (largest

                                                   S119
Figure S18: Replication (registered): Var(z) of the half-versus-half z statistic (log scale)
under half-sampling and the bootstrap, with refit and fixed-model standard errors, and the
counter-example (fit-once metrics with fixed-model standard errors); bars: 95% χ2 inter-
vals; band: the registered range [0.8, 1.25]. Near 1 means standard errors consistent with
the half-difference variation; below 1, larger and above 1, smaller than it. 200 draws per
half (M8: half-sampling only, 50 draws). C4 is judged under half-sampling, because the
bootstrap inflates a data-estimated prior variance (Proposition S4, tested as C5). Source:
reports/paper/fig csl var z.

for M6b with fixed-model errors, 5.03 against 4.82); no decision changes. Resampling teams
rather than players (exploratory, after the registered analyses) gives intervals for Var(z) 0.74
to 1.42 times as wide as the χ2 intervals, without changing any conclusion; for M6a the
team-cluster interval of the refit half-sampling value is [0.56, 0.75], still below 0.8.
   Spearman–Brown values for M2, reported without a prediction because the formula is
not meaningful for negative correlations: on nested subsets of 25, 50, 75 and 100% of each
half’s matches, fit-once gives −0.215, −0.439, −0.672 and −0.753, and refit per half 0.501,
0.589, 0.669 and 0.689.


The flexible league-level model (C8). M9 uses the positions and velocities of the other
21 players relative to the passer, fitted by gradient boosting, and no player identity. Its gap

                                              S120
Table S40: Replication: placebo pseudo-players (true split-half 0), mean (SD) over 20 scram-
blings.
                               Metric      fit-once          refit per half
                               M2          −0.382 (0.053)    0.002 (0.056)
                               M3          0.008 (0.063)     0.008 (0.063)
                               M4          −0.229 (0.055)    0.012 (0.050)
                               M5          −0.159 (0.056)    0.005 (0.058)
                               M6a         −0.012 (0.069)    −0.005 (0.071)
                               M6b         0.496 (0.076)     0.013 (0.063)
                               M9          0.012 (0.076)     0.008 (0.068)


Table S41: Replication, C5(a): moment estimate of the prior variance of the passer offsets
in the half fit and its mean over 50 refit bootstrap draws, against 1/I over included players.
             Metric   Half   σ̂ 2 (half fit)   mean σ̂ 2 (bootstrap)      1/I   increase / 1/I
             M2       A            0.1245                    0.1599    0.0350             1.01
             M2       B            0.1024                    0.1390    0.0346             1.06
             M4       A            0.0811                    0.1157    0.0423             0.82
             M4       B            0.0652                    0.1092    0.0423             1.04


is +0.027 and its placebo fit-once value 0.012 (SD 0.076), both within the registered ±0.05.
Its reliability is low (0.196 under fit-once, 0.168 under refit per half), so it behaves like the
simple league-level models in leakage but not in reliability.


Post-hoc check of M6a without early stopping (not registered). With the numbers
of boosting iterations fixed at the full-season early-stopping choices, the refit Var(z) of M6a is
0.675 [0.58, 0.79] under half-sampling (registered run 0.654) and 0.766 [0.66, 0.90] under the
bootstrap (registered run 0.504); the fixed-model values are 0.933 (half-sampling; registered
0.989) and 1.198 (bootstrap; registered 1.254). The half-sampling check used the first 100
draws per half of the registered random streams; the bootstrap check was added after the
half-sampling result had been seen. Fixing the iterations moves the bootstrap towards 1
without reaching it and leaves half-sampling unchanged. Much of the bootstrap’s movement
is explained by the early-stopping error of deviation 8: with the frequency-weighted bootstrap
and early stopping the value is 0.720 [0.62, 0.85].




                                                      S121
Exploratory analyses registered as such

These analyses were registered as exploratory; they cannot support or overturn C1–C10.

Table S42: Replication, exploratory: reliability curves, split-half correlations (Pearson, fit-
once / refit per half) on nested random subsets of each half’s matches (about 30, 59, 89 and
118 matches), inclusion thresholds scaled with the fraction, both estimators on the same
players. M2 and M6b equal the registered computation used for C9 (the Spearman–Brown
prediction) to all digits. M8 has 82, 118, 145 and 152 players at the four fractions.
                    Metric   25%               50%            75%            100%
                    M1       0.46 / 0.47       0.62 / 0.63    0.72 / 0.73    0.74 / 0.75
                    M2       −0.22 / 0.50      −0.44 / 0.59   −0.67 / 0.67   −0.75 / 0.69
                    M3       0.25 / 0.26       0.43 / 0.43    0.55 / 0.55    0.61 / 0.62
                    M4       −0.17 / 0.30      −0.48 / 0.37   −0.61 / 0.46   −0.65 / 0.56
                    M5       0.27 / 0.34       0.40 / 0.48    0.50 / 0.52    0.57 / 0.59
                    M6a      0.16 / 0.17       0.30 / 0.26    0.32 / 0.32    0.36 / 0.34
                    M6b      0.48 / 0.06       0.47 / 0.05    0.58 / 0.10    0.57 / 0.21
                    M7a      0.47 / 0.44       0.55 / 0.55    0.61 / 0.61    0.71 / 0.71
                    M7b      0.52 / 0.52       0.64 / 0.64    0.70 / 0.70    0.74 / 0.74
                    M8       0.79 / 0.79       0.90 / 0.90    0.89 / 0.89    0.92 / 0.92
                    M9       0.16 / 0.18       0.11 / 0.09    0.21 / 0.23    0.18 / 0.21




Table S43: Replication, exploratory: consequences for rankings (full season, round-parity
halves; fit-once / refit per half; aggregates only): share of the top 20 in one half that is also
in the top 20 of the other (chance in parentheses), median change in percentile rank between
halves, and share of the top fifth in one half that falls to the bottom half of the other.
           Metric      n     top 20 retained      median rank change    top fifth to bottom half
           M1         268    0.50 / 0.50 (0.07)   0.131 / 0.131         0.08 / 0.08
           M2         268    0.00 / 0.55 (0.07)   0.453 / 0.108         0.91 / 0.09
           M3         268    0.55 / 0.50 (0.07)   0.175 / 0.179         0.22 / 0.23
           M4         268    0.00 / 0.55 (0.07)   0.455 / 0.160         0.87 / 0.27
           M5         268    0.50 / 0.40 (0.07)   0.198 / 0.196         0.20 / 0.18
           M6a        321    0.30 / 0.35 (0.06)   0.159 / 0.162         0.34 / 0.31
           M6b        321    0.50 / 0.25 (0.06)   0.125 / 0.227         0.17 / 0.30
           M7a        321    0.45 / 0.50 (0.06)   0.121 / 0.121         0.09 / 0.10
           M7b        321    0.35 / 0.35 (0.06)   0.109 / 0.109         0.09 / 0.09
           M8         152    0.55 / 0.60 (0.13)   0.069 / 0.059         0.00 / 0.00
           M9         268    0.25 / 0.25 (0.07)   0.239 / 0.246         0.36 / 0.39




Stabilization. With 15 rounds per half, the refit-per-half split-half reaches 0.7 within the
data for M1 (10.3 rounds per half), M7a (14.6) and M7b (11.5), and for M8 already at the
smallest subset (3.75 rounds, where it is 0.79); it does not reach 0.7 within the data for

                                                     S122
Figure S19: Replication, exploratory: reliability against the number of matches per half,
fit-once (triangles) and refit per half (circles); bands: Fisher z 95% intervals computed from
the correlation and the number of players. Fit-once lies above refit per half at every size for
M6b (by 0.36 to 0.49), below it for the offset metrics M2 and M4 at every size, and on it for
the league-level models and M8. Source: reports/paper/fig csl curves.

M2–M6 and M9. Spearman–Brown points for 0.7 (fit-once / refit per half, in rounds per
half; values above 15 are extrapolations beyond the data): M1 12.0 / 12.0, M3 22.1 / 21.8,
M5 26.9 / 24.2, M6a 63.4 / 68.8, M6b 27.0 / 135.6, M7a 14.4 / 14.3, M7b 12.0 / 12.0, M8
3.0 / 3.1, M9 159.2 / 134.5; M2 and M4 have no fit-once point (negative split-half), and refit
per half gives 15.8 and 27.5.


M8 as constructed in the original paper. With the model fitted on one half and the
metric computed on both halves, the split-half is 0.921 [0.89, 0.94] when the model is fitted
on the even rounds and 0.921 [0.89, 0.94] when it is fitted on the odd rounds (152 players),

                                             S123
equal to fit-once and refit per half to the second decimal.


Randomness of the fitting algorithm. Gradient boosting holds out an internal valida-
tion set that depends on the order of the rows. The registered reliability-curve stage, which
orders the matches of each half at random with a fixed seed but uses the same matches and
players as the main stage, gives at 100% split-half correlations of the four gradient-boosting
metrics that differ by up to 0.04 (M6a 0.356 / 0.337 against 0.337 / 0.333 in the registered
stage, fit-once / refit per half; M6b 0.565 / 0.205 against 0.589 / 0.199; M8 0.922 / 0.918
against 0.921 / 0.920; M9 0.180 / 0.207 against 0.196 / 0.168). For M9 the sign of the gap
differs (+0.027 in the registered stage, −0.027 in the recomputation), but both lie inside the
±0.05 of C8, so C8 holds either way. This source of variation was outside the scope of the
first registration as well. C9 is decided on the reliability-curve stage, as registered (its 50%
and 100% values, 0.469 extrapolated to 0.638, and 0.205), and the other predictions on the
main stage.



References

Andrews, M. J., Gill, L., Schank, T., and Upward, R. (2008). High wage workers and low
  wage firms: Negative assortative matching or limited mobility bias? Journal of the Royal
  Statistical Society Series A: Statistics in Society, 171(3):673–697.

Brill, R. S., Yurko, R., and Wyner, A. J. (2025). Analytics, have some humility: A statistical
  view of fourth-down decision making. The American Statistician, 79(3):393–409.

Carlin, B. P. and Gelfand, A. E. (1990). Approaches for empirical Bayes confidence intervals.
  Journal of the American Statistical Association, 85(409):105–114.

Cervone, D., D’Amour, A., Bornn, L., and Goldsberry, K. (2016). A multiresolution stochas-
  tic process model for predicting basketball possession outcomes. Journal of the American
  Statistical Association, 111(514):585–599.

                                             S124
Chernozhukov, V., Chetverikov, D., Demirer, M., Duflo, E., Hansen, C., Newey, W., and
  Robins, J. (2018). Double/debiased machine learning for treatment and structural param-
  eters. The Econometrics Journal, 21(1):C1–C68.

Chetty, R., Friedman, J. N., and Rockoff, J. E. (2014). Measuring the impacts of teach-
  ers I: Evaluating bias in teacher value-added estimates. American Economic Review,
  104(9):2593–2632.

Decroos, T., Bransen, L., Van Haaren, J., and Davis, J. (2019). Actions speak louder
  than goals: valuing player actions in soccer. In Proceedings of the 25th ACM SIGKDD
  International Conference on Knowledge Discovery & Data Mining (KDD).

Decroos, T. and Davis, J. (2020). Player vectors: Characterizing soccer players’ playing style
  from match event streams. In Machine Learning and Knowledge Discovery in Databases
  (ECML PKDD 2019), pages 569–584. Springer.

Efron, B. (2014). Estimation and accuracy after model selection. Journal of the American
  Statistical Association, 109(507):991–1007.

Efron, B. and Tibshirani, R. (1997). Improvements on cross-validation: The .632+ bootstrap
  method. Journal of the American Statistical Association, 92(438):548–560.

Field, C. A. and Welsh, A. H. (2007). Bootstrapping clustered data. Journal of the Royal
  Statistical Society Series B: Statistical Methodology, 69(3):369–390.

Franks, A. M., D’Amour, A., Cervone, D., and Bornn, L. (2016). Meta-analytics: tools for
  understanding the statistical properties of sports metrics. Journal of Quantitative Analysis
  in Sports, 12(4). arXiv:1609.09830.

Guan, T., Sarkar, S., and Swartz, T. B. (2024). Comparison of individual playing styles in
  football. Journal of Quantitative Analysis in Sports, 20(4):351–364.




                                            S125
Kapoor, S. and Narayanan, A. (2023). Leakage and the reproducibility crisis in machine-
  learning-based science. Patterns, 4(9):100804.

Kaufman, S., Rosset, S., Perlich, C., and Stitelman, O. (2012). Leakage in data mining:
  Formulation, detection, and avoidance. ACM Transactions on Knowledge Discovery from
  Data, 6(4):1–21.

Kline, P., Saggio, R., and Sølvsten, M. (2020). Leave-out estimation of variance components.
  Econometrica, 88(5):1859–1898.

Laird, N. M. and Louis, T. A. (1987). Empirical Bayes confidence intervals based on boot-
  strap samples. Journal of the American Statistical Association, 82(399):739–750.

Murphy, K. M. and Topel, R. H. (1985). Estimation and inference in two-step econometric
  models. Journal of Business & Economic Statistics, 3(4):370–379.

Pagan, A. (1984). Econometric issues in the analysis of regressions with generated regressors.
  International Economic Review, 25(1):221–247.

Pernot, P. (2022). Prediction uncertainty validation for computational chemists. The Journal
  of Chemical Physics, 157(14):144103.

Shaw, L. (2020). LaurieOnTracking: code for working with Metrica tracking and event
  data. GitHub repository, Friends-of-Tracking-Data-FoTD. Includes the expected posses-
  sion value grid EPV grid.csv (added June 2020).

Van Roy, M., Robberechts, P., Decroos, T., and Davis, J. (2020). Valuing on-the-ball actions
  in soccer: a critical comparison of xT and VAEP. In Proceedings of the AAAI-20 Workshop
  on Artificial Intelligence in Team Sports. https://tomdecroos.github.io/reports/x
  t_vs_vaep.pdf.

Wu, L. and Swartz, T. (2023). Evaluation of off-the-ball actions in soccer. Statistica Applicata
  – Italian Journal of Applied Statistics, 35(2).

                                             S126
