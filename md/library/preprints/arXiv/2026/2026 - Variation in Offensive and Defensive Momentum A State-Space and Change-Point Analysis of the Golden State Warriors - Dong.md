<!-- source: library/preprints/arXiv/2026/2026 - Variation in Offensive and Defensive Momentum A State-Space and Change-Point Analysis of the Golden State Warriors - Dong.pdf -->
<!-- item: https://arxiv.org/abs/2612.37023 -->
<!-- authors: Zhejun Dong -->
<!-- machine conversion from the stored PDF via pdftotext, 2026-12-25; equations, tables and figures are NOT preserved - consult the PDF for those -->

# Variation in Offensive and Defensive Momentum: A State-Space and Change-Point Analysis of the Golden State Warriors

                                           Variation in Offensive and Defensive Momentum: A State-Space
                                              and Change-Point Analysis of the Golden State Warriors
                                                                                          Zhejun Dong
                                                                             Department of Statistics and Data Science
                                                                              School of Management, Fudan University

                                                                                       December 23, 2026
arXiv:2612.37023v1 [stat.AP] 26 Nov 2026




                                                                                              Abstract
                                                     This study investigates variation across games in the persistence of latent team performance, con-
                                                sidering offensive and defensive dynamics separately and jointly. Using shot-attempt data from 411
                                                Golden State Warriors games over the 2015/16–2018/19 NBA seasons, we fit game-specific offensive,
                                                defensive, and combined state-space models. The resulting persistence estimates are analyzed using
                                                univariate and multivariate change-point detection, with controlled comparisons based on 324 games
                                                with recorded estimates from all three models. Single-game estimates are imprecise, and the num-
                                                ber of detected boundaries depends strongly on the segmentation specification. Nevertheless, joint
                                                examination provides a useful description of component-specific variation: in late 2018, offensive
                                                and defensive estimates moved in opposite directions while the combined estimate changed relatively
                                                little. A concentrated candidate change in December 2017 occurred shortly after Stephen Curry’s
                                                ankle injury. However, exploratory change-point reference comparisons did not remain significant
                                                after multiple-testing adjustment, and injury windows showed heterogeneous changes. Competition-
                                                stage comparisons likewise provided no consistent evidence of a shift upon entering the playoffs or
                                                Finals. These findings suggest possible localized variation in estimated persistence and illustrate
                                                the descriptive value of examining offensive and defensive components together. Conclusions remain
                                                limited by estimation uncertainty, incomplete convergence diagnostics, and specification sensitivity.
                                                The framework offers a basis for further investigation across NBA teams and other team sports.

                                           Keywords: Basketball analytics; Hot-hand effect; State-space models; Change-point detection; Offen-
                                           sive and defensive dynamics; Temporal persistence.


                                           1    Introduction
                                               Basketball players, coaches, and commentators frequently describe a player as being “on fire” or
                                           “in the zone” after a sequence of successful shots. Such descriptions reflect a belief in the hot hand:
                                           a temporary elevation in a player’s probability of success beyond what would otherwise be expected.
                                           Whether observed streaks reflect persistent changes in performance or simply random variation has long
                                           been debated. In a seminal study, Gilovich et al. (1985) examined NBA field-goal and free-throw records,
                                           together with a controlled shooting experiment, and found no evidence of positive dependence between
                                           successive shot outcomes. They interpreted belief in the hot hand as a misperception of randomness. This
                                           interpretation was subsequently challenged by Miller and Sanjurjo (2018), who identified a downward
                                           selection bias in commonly used estimates of success probabilities following streaks of successes. After
                                           correcting for this bias, their reanalysis of the original experimental data provided evidence in favor of
                                           the hot hand. These contrasting findings highlight the importance of statistical design when evaluating
                                           performance persistence.
                                               A related issue concerns the distinction between dependence in observed outcomes and dependence
                                           in underlying success probabilities. Stone (2012) showed that the autocorrelation of binary shot out-
                                           comes can substantially understate the autocorrelation of the probabilities generating those outcomes.
                                           Consequently, weak dependence in observed shooting results does not necessarily imply an absence of
                                           persistence in a player’s underlying form. This distinction motivates models that represent form as a
                                           latent process rather than infer it directly from sequences of successes and failures. For example, Mews
                                           and Ötting (2023) analyzed 110,513 NBA free throws using a continuous-time state-space model, with an


                                                                                                  1

Ornstein–Uhlenbeck process describing fluctuations in latent form. Their formulation accounts for un-
equal time intervals between attempts and provides evidence of a hot-hand effect, although the estimated
changes in success probabilities are small.
    At the team level, the broader notion of momentum concerns persistence in collective performance,
potentially involving both offensive and defensive possessions. Individual hot-hand effects and team-
level momentum are related but distinct: persistence in team performance need not arise solely from
the shooting form of individual players. The time scale also matters. Within-game dependence between
possessions differs from dependence between the outcomes of successive games. Accordingly, evidence
of a winning streak cannot, by itself, establish the presence of within-game momentum, and the two
phenomena require separate definitions and analyses.
    One strand of team-level research examines whether timeouts interrupt scoring runs. Using a causal
inference framework, Gibbs et al. (2022) found that calling a timeout during an opponent’s run was,
on average, slightly disadvantageous for the team calling it, with effects varying across franchises. In
contrast, Weimer et al. (2023) exploited television timeouts as a source of interruptions less directly tied
to coaches’ strategic decisions. Comparing interrupted scoring runs with matched uninterrupted runs,
they found a decline in subsequent scoring by the team on the run and interpreted this as evidence of
team-level momentum. These findings concern different interventions and research designs, and should
not be treated as directly contradictory tests of an identical hypothesis. Together, they illustrate the
difficulties of separating performance persistence from strategic responses and the circumstances in which
interruptions occur.
    A complementary approach models offensive and defensive performance jointly. Winkelmann and
Michels (2026) analyzed play-by-play data from games involving the Golden State Warriors over the
2015/16–2018/19 NBA seasons. Within a state-space framework, they considered separate offensive and
defensive models alongside a combined model. Neither separate model provided evidence of momen-
tum, whereas the combined model identified a weak momentum effect. Their results indicate that joint
modeling of offense and defense can reveal dependence that is not detected when the two components
are analyzed separately. This framework provides a basis for investigating persistence in a team’s latent
form while accounting for both sides of its performance.
    Building on this framework, the present study asks whether the persistence of a team’s latent form
varies across games. This question concerns variation in within-game dynamics across a sequence of
games, rather than the continuation of latent form from one game to the next. We estimate the state-
space models separately for each game and arrange the resulting estimates of the persistence parameter,
φ, in chronological order. We then apply change-point detection to identify candidate shifts in this
parameter sequence and examine relevant contextual events, such as player injuries, roster changes,
and transitions between competition stages, as possible interpretations. Because the sequence consists
of estimated parameters, its variation may reflect both changes in the underlying dynamics and game-
specific estimation uncertainty. We therefore treat detected shifts as exploratory evidence and contextual
correspondences as associations rather than established causal effects. The aim is to characterize the
stability of performance persistence across games; a larger persistence parameter is not assumed to imply
better performance, since both favorable and unfavorable latent states may persist.


2     Data
2.1    Data source and sample
    We use the processed play-by-play dataset underlying the analysis of Winkelmann and Michels (2026),
which covers Golden State Warriors (GSW) games from the 2015/16 through 2018/19 NBA seasons.
According to the original study, the underlying play-by-play records were obtained from Kaggle and
include both regular-season and playoff games. Restricting attention to one team provides a consistent
perspective from which to examine variation in within-game performance persistence across successive
games.
    The supplied dataset contains 79,813 shot-attempt records from 411 games against 29 opponents. Of
these records, 39,544 correspond to GSW attempts and 40,269 to opponent attempts. The observations
include field-goal attempts and free throws; thus, the unit of observation is an individual attempt rather
than an offensive possession. The game identifiers span 27 October 2015 to 10 June 2019. The four
seasons contain 106, 99, 103, and 103 games, respectively. Each game contains between 158 and 243
recorded attempts, with an average of approximately 194.2.



                                                     2

    The analysis file provides game identifiers, period labels, shot distance, home-court status, an indi-
cator for attempts following an opponent turnover, the identity of the team attempting the shot, the
opponent, the shot outcome, a free-throw indicator, and eight player indicators. None of these supplied
columns contains missing values. Records are grouped by game, retaining their order within each period.
The chronological interpretation of this order relies on the ordering inherited from the processed dataset,
because the supplied file does not include an explicit event timestamp.

2.2    Response variable and covariates
   Let Rg,q,t denote the recorded outcome of attempt t in period q of game g, with a value of one for a
made shot and zero otherwise. Let Ig,q,t equal one if GSW takes the attempt and zero if its opponent
does. To express offensive and defensive outcomes from the same perspective, we define

                                Yg,q,t = Ig,q,t Rg,q,t + (1 − Ig,q,t )(1 − Rg,q,t ).
    Consequently, Y = 1 represents a made GSW shot or a missed opponent shot. An opponent miss
is used as an observable proxy for a favorable defensive outcome; it does not directly measure defensive
effort or isolate the contribution of GSW’s defense. The model concerns the success probability of an
attempt and does not weight made shots by their point value. Events without a shot attempt are not
included as separate response observations.
    Following the original modeling framework, the observation model accounts for differences in shot
characteristics and baseline performance. Shot-related covariates include distance to the basket in feet,
a free-throw indicator, and an indicator for an attempt following an opponent turnover. The latter
follows the original study’s operational proxy for fast-break opportunities. The relationship between
field-goal distance and the log odds of a favorable outcome is modeled using separate linear components
for distances of at most four feet and distances greater than four feet.
    Home-court status and player indicators are also provided. The eight player columns represent the
player coding inherited from the source dataset, with an all-zero pattern serving as the reference category
for GSW attempts. The supplied file does not identify the names corresponding to these columns. Their
use in game-specific estimation requires attention to the number of attempts available for each player
and to linear dependencies among covariates.


3     Modeling
3.1    A joint offensive–defensive state-space model
   We adapt the continuous-valued state-space model of Winkelmann and Michels (2026) to estimate
performance persistence separately for each game. The framework combines an observed sequence of
binary shot outcomes with an unobserved process describing GSW’s performance state relative to its
opponent. Linking offensive and defensive outcomes through a common latent state allows favorable or
unfavorable performance to persist across both types of attempt.
   Conditional on the latent state and observed covariates, we assume

                                       Yg,q,t | sg,q,t ∼ Bernoulli(πg,q,t ),
   with conditional independence of the observations given the complete state sequence. For the com-
bined model,
                                                     off                   def
                            logit(πg,q,t ) = Ig,q,t νg,q,t + (1 − Ig,q,t )νg,q,t + sg,q,t .
    Both baselines are defined for a favorable GSW outcome. A positive latent state therefore increases
the probability of a made GSW shot and of a missed opponent shot. The shared-state structure captures
statistical dependence between offensive and defensive performance; it does not, by itself, identify the
causal direction of their relationship.
    To express the shot-distance specification compactly, define

                                           Dg,q,t = 1{Distg,q,t ≤ 4},

               r
                     = (1 − FTg,q,t ) Dg,q,t br1,g Distg,q,t +(1 − Dg,q,t )(br2,g + br3,g Distg,q,t ) ,
                                     [︁                                                              ]︁
              Fg,q,t


                                                          3

   where r ∈ {off, def}. An identifiable representation of the game-specific baseline predictors is
                                                                                               8
                                                                                              ∑︂
                      off
                     νg,q,t = aoff  off      off           off
                               g + Fg,q,t + b5,g FTg,q,t +b6,g FBg,q,t +                            ζp,g zg,q,t,p ,
                                                                                              p=1

                            def
                                  = − aopp    def
                                                    + bdef           def
                                     [︁                                         ]︁
                           νg,q,t       g  + Fg,q,t    5,g FTg,q,t +b6,g FBg,q,t .

   The intercepts absorb the opponent intercept and the constant home-court contribution in each game.
The minus sign in the defensive predictor converts the opponent’s scoring baseline to the probability of
an opponent miss. Player terms apply to GSW attempts only. Further rank reduction may be necessary
when players or shot categories are absent within a game.
   HERE ADD SOME HINT ON THE VARIABLES

3.2    Game-specific latent-state dynamics
   Within each period, the latent state follows a stationary first-order autoregressive process:
                                                                                        iid
                             sg,q,t = ϕg sg,q,t−1 + σg εg,q,t ,                  εg,q,t ∼ N (0, 1),
   where |ϕg | < 1 and σg > 0. At the start of each period,
                                                  (︄          )︄
                                                         σg2
                                       sg,q,1 ∼ N 0,             ,
                                                      1 − ϕ2g
    where the second argument denotes variance. State sequences are assumed independent across peri-
ods, while their parameters are shared within each game. Consequently, dependence is not carried across
period breaks.
    The parameter ϕg measures persistence in the latent performance state. Positive values indicate
that both favorable and unfavorable deviations tend to persist across successive observed attempts; zero
indicates the absence of AR(1) persistence; and negative values indicate alternating deviations. The
parameter is distinct from the state level sg,q,t : a larger positive ϕg does not necessarily indicate better
performance or a stronger positive scoring run. Interpretation also depends on σg , because persistence
is weakly identified when latent-state variation is negligible.
    Unlike the pooled specification in the original study, we fit each game separately. We also fit offense-
only and defense-only versions, using GSW attempts and opponent attempts, respectively. In these
marginal models, the state advances between successive attempts of the relevant type. In the combined
model it advances between all recorded attempts. Thus, the three persistence parameters operate on
different event-time scales and should not be interpreted as directly interchangeable measures over a
fixed duration of clock time.

3.3    Likelihood evaluation and parameter estimation
   For a period with Tg,q observations, the likelihood integrates over the unobserved state sequence:
                                  ∫︂                          Tg,q
                                                              ∏︂
                   Lg,q (θg ) =        fg (s1 )f (y1 | s1 )          fg (st | st−1 )f (yt | st ) ds1 · · · dsTg,q .
                                                              t=2

    The game likelihood is the product of these period-specific likelihoods. We approximate the contin-
uous state space by 95 equally spaced intervals over [−3, 3], evaluating state-dependent probabilities at
interval midpoints. The approximate likelihood is evaluated by a scaled forward recursion, with normal-
ization at each observation to reduce numerical underflow. The supplied implementation row-normalizes
the discretized transition weights and approximates initial-state weights by stationary Gaussian density
values multiplied by interval width.
    The negative approximate log likelihood is minimized using BFGS. The constraints on the state
parameters are enforced through transformations,

                                        ϕg = tanh(θϕ,g /2),                σg = exp(θσ,g ).
   The algorithm initializes ϕg = 0.1 and σg = 0.8 and re-estimates both state parameters and the
observation-model coefficients for each game. Its preliminary uncertainty intervals are obtained by


                                                                     4

forming a normal interval for θϕ,g , using the corresponding diagonal element of the BFGS inverse-Hessian
approximation, and transforming the interval endpoints to the ϕ scale.

3.4      Change-point detection across games
    Game-specific persistence estimates are arranged in chronological order to form three sequences, cor-
responding to the combined, offense-only, and defense-only models. This creates a second time scale: the
latent-state dynamics describe dependence within a game, whereas the change-point analysis examines
variation in that dependence across games.
    The code applies the pruned exact linear time (PELT) algorithm with several cost specifications.
For each univariate sequence, it uses the squared-error cost to identify changes in the mean persistence
estimate. For segment (a, b], this cost is
                                                           b
                                                          ∑︂
                                          CL2 (a, b) =          (ϕˆ︁g − ϕa:b )2 .
                                                         g=a+1

    The segmentation minimizes the sum of segment costs plus a penalty for additional breaks. The
current exploratory penalty is 1.0 for all three univariate analyses. Candidate boundaries are evaluated at
every index (jump=1). The code does not explicitly set a minimum segment length; the PELT constructor
default in the documented implementation is two observations.
    For multivariate analyses, estimates are aligned by common game identifier to construct either a
two-dimensional vector containing offense and defense estimates or a three-dimensional vector that addi-
tionally contains the combined estimate. PELT is then applied using a radial-basis-function kernel cost,
with current exploratory penalties of 1.0 and 0.5, respectively. The kernel cost targets shifts in the mean
of a feature-space embedding and can capture distributional changes beyond shifts in the original-space
mean. These are different cost configurations of PELT, rather than multiple distinct search algorithms.
    A detected boundary b separates observations b and b + 1 under one-based game indexing. Both
adjacent game identifiers and dates should be recorded. The terminal endpoint returned by the software
represents the end of the sequence and is not an internal change point. For joint analyses, estimates must
be joined by game identifier and sorted before constructing the signal, rather than relying on independent
arrays or unordered sets.
    Because the inputs are estimated parameters with unequal precision, detected breaks are treated as
exploratory candidates. The current procedure does not propagate first-stage estimation uncertainty or
automatically correct for serial dependence across games. Penalty sensitivity, minimum segment length,
estimation stability, and season boundaries need to be examined before interpreting the segmentation as
evidence of structural change. The current index measures successive retained games rather than equally
spaced calendar time; exclusions and off-season gaps should therefore remain visible in the reporting.


4      Results
4.1      Sample coverage and estimation uncertainty
    The fitting logs covered 411 Golden State Warriors games between October 27, 2015, and June 10,
2019. The offense, defense, and combined models yielded recorded estimates for 363, 383, and 382 games,
respectively (Table 1). The offense–defense intersection contained 337 games, and 324 games had point
estimates from all three models. Controlled comparisons used these 324 games to avoid attributing
differences in sample coverage to differences between the signals.


                   Table 1: Coverage and uncertainty of the recorded per-game estimates.
                              Recorded                                              Invalid               Median
    Model                     estimates                  Exceptions                   CIs                 CI width

    Offense                      363                           48                     2                     1.218
    Defense                      383                           28                     4                     1.191
    Combined                     382                           29                     1                     1.036

    Each model was attempted on 411 games. Recorded estimates were produced without a raised exception; this does
    not establish optimizer convergence. CI denotes the original nominal 95% confidence interval. Invalid intervals
    contained a non-finite endpoint.


                                                           5

    Single-game estimates were imprecise: median interval widths exceeded one unit on the parameter
range (−1, 1). Estimates with |φ|
                                ˆ︁ > 0.99 occurred in 15 offense, 24 defense, and 12 combined fits. Of the
324 common games, 317 had valid intervals in all three models, and 281 had no near-boundary estimate
in any model. These restrictions were considered separately in sensitivity analyses. The original fitting
procedure did not record complete convergence diagnostics, and the coverage of its BFGS inverse-Hessian
intervals has not been validated. The results below therefore condition on the recorded estimates and
are exploratory.
    Throughout, φ describes persistence or alternation in latent form rather than performance qual-
ity. Moreover, adjacent observations in the combined and separate models occur at different transition
intervals, so their parameter levels should not be ranked as directly comparable effect sizes.

4.2                         Change-point detection and sensitivity to the specification
   After excluding the terminal index returned by the segmentation routine, the original univariate
L2 analyses with penalty 1 identified 20 internal boundaries for offense, 28 for defense, and 23 for the
combined model. June 10, 2019, is the sample endpoint, not a shared change point. Joint signals were
reconstructed by joining on game identifiers and sorting chronologically, correcting an inconsistent date
mapping in the exported two-dimensional analysis.
   The original three-dimensional RBF specification, with penalty 0.5 and minimum segment length 2,
produced 105 internal boundaries in the 324-game sample. Its 106 segments had a median length of
three games; 49 segments contained only two games. Such fragmentation was sensitive to the settings
and should not be interpreted as 105 established changes.
   Figure 1 compares specifications on the same 324 games. With an RBF cost and minimum segment
length 8, increasing the penalty from 1 to 2 sharply reduced the number of boundaries (Table 2). Equal
numerical penalties do not guarantee equal statistical power across dimensions or kernel bandwidths;
these comparisons characterize sensitivity rather than model superiority. Additional analyses fitted each
season separately to avoid conflating offseason gaps with changes during a season.

                                            Sensitivity on identical 324-game sample (same settings do not equalize statistical power)
                                       RBF cost; min. segment = 8 games                                      L2 cost; min. segment = 8 games
                      30                                                                                                                                             Offense           O+D
                                                                                                                     30                                              Defense           O+D+C
                                                                                                                                                                     Combined
                      25
                                                                                                                     25
Internal boundaries




                                                                                               Internal boundaries




                      20
                                                                                                                     20
                      15                                                                                             15
                      10                                                                                             10

                      5                                                                                              5

                      0                                                                                              0
                           0.5   1.0      1.5       2.0        2.5       3.0      3.5    4.0                              0.5        1.0   1.5       2.0        2.5       3.0   3.5        4.0
                                          Penalty (not a significance level)                                                               Penalty (not a significance level)



Figure 1: Sensitivity of the number of internal boundaries on the identical 324-game sample. All curves
use a minimum segment length of 8 games. The RBF and L2 costs are shown separately. The penalty
is not a significance level.



                                           Table 2: Internal boundaries under controlled RBF specifications.
                      Penalty                 Offense                          Defense                                    Combined                     O+D                      O+D+C

                      1                           18                             14                                             18                        12                          11
                      2                            0                              3                                              3                         0                           0

                      All specifications use the same 324 games and minimum segment length 8. O, D, and C denote offense, defense,
                      and combined, respectively.




                                                                                               6

4.3                   Differences among the persistence sequences
   On the common sample, the Pearson correlation between offense and defense estimates was 0.0003.
The combined estimates were correlated at 0.1201 with offense and 0.2817 with defense (Figure 2). These
correlations describe noisy fitted sequences; they do not establish independence or causal coupling of the
underlying processes.

                                              Estimated persistence captures different aspects; correlations do not measure structural coupling
                                  Pearson r = 0.000                                      Pearson r = 0.120                                      Pearson r = 0.282
              1.00                                                              1.00                                                             1.00
              0.75                                                              0.75                                                             0.75
              0.50                                                              0.50                                                             0.50
              0.25                                                              0.25                                                             0.25

                                                                 Combined phi




                                                                                                                                  Combined phi
Defense phi




              0.00                                                              0.00                                                             0.00
              0.25                                                              0.25                                                             0.25
              0.50                                                              0.50                                                             0.50
              0.75                                                              0.75                                                             0.75
              1.00                                                              1.00                                                             1.00
                     1.00 0.75 0.50 0.25 0.00 0.25 0.50 0.75 1.00                      1.00 0.75 0.50 0.25 0.00 0.25 0.50 0.75 1.00                     1.00 0.75 0.50 0.25 0.00 0.25 0.50 0.75 1.00
                                      Offense phi                                                       Offense phi                                                      Defense phi




Figure 2: Relationships among per-game persistence estimates on the common 324-game sample. Weak
linear synchronization of estimated parameters does not establish independence of the underlying dy-
namics.

   A useful example of multidimensional variation occurred in late 2018 (Figure 3). Under the within-
season three-dimensional RBF segmentation with penalty 1 and minimum length 8, the transition from
the first to the second segment in Table 3 involved an increase in the offense mean and a decrease in
the defense mean, while the combined mean changed relatively little. Examining the components jointly
therefore revealed divergent changes that were less apparent in the combined sequence alone. These
are descriptive means within data-selected segments, not independently tested effects. The boundaries
were not retained under every sensitivity specification, so the example does not demonstrate universally
superior joint detection.


                                              Table 3: Descriptive segment means in the 2018–19 season.
                                                                                                                O                                          D                             C
              Retained-game dates                                                      n                       mean                                       mean                          mean

              Oct. 16–Nov. 15, 2018                                                    14                     −0.345                                     0.102                         −0.110
              Nov. 17–Dec. 1, 2018                                                     8                      0.121                                     −0.526                         −0.056
              Dec. 3, 2018–Jan. 26, 2019                                               21                     −0.178                                    0.206                           0.177

              Segments are selected by within-season three-dimensional RBF segmentation with penalty 1 and minimum length
              8. Means summarize fitted φ, not offensive or defensive efficiency.



4.4                   Candidate changes near injury events
   The most concentrated candidate change was located between December 8 and December 11, 2017.
Within the 2017–18 season, the maximum single-boundary kernel scan selected this interval for defense,
combined, and the three-dimensional signal. The boundary remained in the within-season RBF analyses
over penalties 0.75–2 and minimum lengths 8 and 12, although its retention in the concatenated four-
season analysis depended on the penalty.
   Using 999 permutations of five-game blocks as an exploratory reference, the uncorrected p-values for
defense, combined, and the three-dimensional signal were 0.018, 0.048, and 0.018. After Holm adjustment
across five signals and four seasons, the corresponding values were 0.360, 0.864, and 0.360. None met
the 0.05 family-wise threshold.
   The timing was close to Curry’s right ankle injury on December 4, 2017; he returned on December 30
(Golden State Warriors, 2017; NBA, 2017a). In windows of eight common-sample games on either side,
excluding the injury game, the combined mean decreased from 0.521 to −0.203 and the defense mean


                                                                                                        7

                                        Joint exploratory segments: shared boundaries do not require all components to move together
                                                                                      2015-16
             1.0

             0.5
Fitted phi




             0.0    offense   defense         combined

             0.5

             1.0
                   Oct 27                   Dec 08                      Jan 27                     Mar 12                      Apr 21   Jun 19
                                                                                     2016-17
             1.0

             0.5
Fitted phi




             0.0

             0.5

             1.0
                   Oct 25                   Dec 01                      Jan 02                     Feb 13                      Apr 02   Jun 09
                                                                                     2017-18
             1.0

             0.5
Fitted phi




             0.0

             0.5

             1.0
                   Oct 17                   Dec 06                     Jan 17                       Mar 02                     Apr 10   Jun 06
                                                                                     2018-19
             1.0

             0.5
Fitted phi




             0.0

             0.5

             1.0
                   Oct 16                    Nov 18                     Dec 27                     Feb 08                     Apr 02    Jun 10


Figure 3: Exploratory within-season segmentation of the three-dimensional signal using an RBF cost,
penalty 1, and minimum length 8. Points are per-game estimates; horizontal lines are segment means;
dashed lines are candidate boundaries. Shared boundaries do not require the three components to move
in the same direction.




                                                                                     8

from 0.106 to −0.157. The combined change remained negative using five- and twelve-game windows,
whereas the offense change depended on window length.
    Other event windows showed heterogeneous changes (Table 4 and Figure 4). Curry’s March 23, 2018
knee injury was followed by a larger decrease in the offense estimate than in defense, while his November
8 injury was associated with an increase in offense and a decrease in defense (Golden State Warriors,
2018; NBA, 2018). The window around Durant’s February 28, 2017 injury also did not show a uniform
decline (NBA, 2017b). Thus, the estimates do not support a general rule that a key player’s injury is
followed by a decrease in every persistence parameter.


                   Table 4: Changes in mean fitted persistence around selected injuries.
  Injury date and player                           ∆O                             ∆D                             ∆C

  Feb. 28, 2017: Durant                          −0.196                         +0.236                         +0.395
  Dec. 4, 2017: Curry                            −0.142                         −0.263                         −0.724
  Mar. 23, 2018: Curry                           −0.495                         −0.032                         −0.278
  Nov. 8, 2018: Curry                            +0.257                         −0.395                         +0.062

  Differences are post-event minus pre-event means of eight retained common-sample games, excluding the event day.
  Windows are not eight calendar days and may extend beyond an absence spell. These post-hoc descriptions are not
  causal estimates or independent significance tests.




4.5    Competition stages and variation across seasons
    Competition stages were assigned using the Warriors’ historical playoff schedule (Golden State War-
riors, 2023). The common samples contained 89, 80, 78, and 77 games across the four seasons, with
only 6, 4, 3, and 3 retained Finals games. Stage means varied across seasons (Figure 5). For example,
the combined mean decreased from 0.060 in the regular season to −0.363 in the Finals in 2016–17, but
increased from 0.086 to 0.119 in 2015–16. The 2018–19 pre-Finals playoff defense mean was −0.471,
based on only 11 common-sample games.
    The season-balanced pre-Finals playoff differences relative to the regular season were −0.045, −0.018,
and −0.001 for offense, defense, and combined, respectively (Table 5). The combined Finals–regular-
season contrast was −0.163. Although its conditional block-bootstrap interval excluded zero, a within-
season circular-shift reference comparison gave p = 0.299, and none of the six stage comparisons survived
Holm adjustment. The procedures use different reference assumptions and neither propagates first-stage
estimation uncertainty. The evidence therefore does not establish a general increase or decrease in
persistence upon entering the playoffs or Finals.

             Table 5: Season-balanced stage contrasts and exploratory reference comparisons.
                                                                   Mean
  Contrast                              Model                    difference               Shift p              Holm p

  Playoffs minus regular                Offense                   −0.045                  0.643                 1.000
  Playoffs minus regular                Defense                   −0.018                  0.849                 1.000
  Playoffs minus regular                Combined                  −0.001                  0.982                 1.000
  Finals minus regular                  Offense                    0.083                  0.561                 1.000
  Finals minus regular                  Defense                    0.033                  0.814                 1.000
  Finals minus regular                  Combined                  −0.163                  0.299                 1.000

  Playoffs excludes Finals. Contrasts give equal weight to the four seasons. Shift p uses 999 within-season circular
  shifts. Holm adjustment covers the six stage comparisons. These comparisons condition on fitted parameters.



4.6    Summary of the exploratory evidence
   The available estimates suggest localized, component-specific variation, including divergent compo-
nent changes in late 2018 and a concentrated candidate boundary in December 2017. However, the overall
segmentation is sensitive to the specification, and neither the injury comparisons nor stage contrasts es-
tablish a uniform effect. The principal finding is heterogeneity in the estimated dynamics, rather than a


                                                            9

                                                                              Event-aligned estimates: temporal correspondence is not a causal injury effect
                                                  Curry right ankle injury                                   Curry left MCL injury                                                                Curry groin injury
                                                       2017-12-04                                                 2018-03-23                                                                        2018-11-08
                         1.0

                         0.5
         Offense phi




                         0.0

                         0.5

                         1.0
                                        Nov 14            Dec 05             Dec 26                                    Feb 20   Mar 13       Apr 03   Apr 24            Oct 16                    Nov 06                Nov 27
                         1.0

                         0.5
         Defense phi




                         0.0

                         0.5

                         1.0
                                         Nov 14            Dec 05            Dec 26                                    Feb 20   Mar 13       Apr 03   Apr 24                             Oct 23        Nov 13               Dec 04
                         1.0

                         0.5
         Combined phi




                         0.0

                         0.5

                         1.0
                                        Nov 14            Dec 05             Dec 26                                    Feb 20   Mar 13       Apr 03   Apr 24            Oct 16                    Nov 06                Nov 27


Figure 4: Per-game estimates and original nominal intervals near Curry’s December 2017 ankle injury,
March 2018 knee injury, and November 2018 injury. Red dashed lines mark the injury dates. Temporal
correspondence does not identify a causal injury effect.

                                                                    Stage associations vary by season; identical complete-case sample, no universal direction
                                                        Offense                                                  Defense                                                                                   Combined
                        0.4
                                                                                                                                                                                                                                     2015-16
                                                                                                                                                                                                                                     2016-17
                                                                                                                                                                                                                                     2017-18
                        0.2                                                                                                                                                                                                          2018-19
Mean fitted phi




                                                                                           Mean fitted phi




                                                                                                                                                                    Mean fitted phi




                        0.0


                        0.2


                        0.4

                              Regular                   Playoffs                      Finals                 Regular                  Playoffs                 Finals                 Regular               Playoffs                    Finals
                                                       pre-Finals                                                                    pre-Finals                                                            pre-Finals




Figure 5: Mean fitted persistence in the regular season, pre-Finals playoffs, and Finals for each season.
Lines connect stage means, not a continuous-time trajectory. All models use the same complete-case
sample.




                                                                                                                                   10

confirmed causal mechanism or a stable collection of season-wide changes. Unverified convergence, po-
tentially redundant single-game parameters, and limited interval precision remain material constraints.
Revising the first-stage fits would require repeating the downstream analyses.


5    Discussion
    This study examined whether within-game performance persistence varies across games and whether
the estimated changes correspond to injuries or competition stages. The results suggest possible localized,
component-specific variation, including divergent offensive and defensive changes in late 2018 and a
concentrated candidate boundary in December 2017. However, segmentation was sensitive to the penalty
and minimum segment length, and the exploratory reference comparisons did not provide evidence
after multiple-testing adjustment. The findings therefore offer a descriptive account of variation in
the estimated dynamics, with substantial uncertainty about which candidate changes reflect underlying
structural shifts. The distinction between the two time scales is central: the analysis concerns changes
across games in within-game persistence, without modeling the continuation of latent form from one
game to the next.
    The study builds on the latent-state interpretation of momentum. As discussed by Stone (2012),
dependence in observed binary outcomes can provide an incomplete representation of dependence in
the underlying success probabilities. The state-space framework of Winkelmann and Michels (2026)
addresses this issue by linking shot outcomes to an unobserved performance process. Estimating this
framework game by game introduces a complementary question concerning the stability of its persistence
parameter over time. A pooled estimate summarizes dynamics across the sample, whereas game-specific
estimation allows possible heterogeneity to be examined. This added flexibility comes at the cost of
substantially less information for each fit, which is important when interpreting differences between the
present findings and those of the original pooled analysis.
    One useful finding concerns the complementary information supplied by the offensive, defensive, and
combined estimates. In the late-2018 example, the offensive segment mean increased while the defensive
mean decreased, and the combined mean changed relatively little. Examining the components together
made this divergence more visible. Two forms of joint analysis should nevertheless be distinguished.
The combined state-space model links offensive and defensive observations through a shared latent state
within each game. Multivariate change-point detection subsequently examines several estimated persis-
tence sequences together across games. Including the combined estimate in this second step adds another
model-based description of the same underlying data; it does not provide an independent replication.
Similarly, weak correlations between the fitted sequences do not establish independence of the underlying
processes, particularly when estimation error is substantial.
    The substantive interpretation of these patterns also depends on the meaning of persistence. A
positive φ indicates that favorable and unfavorable latent deviations both tend to continue, while a
negative value indicates alternation. An increase in φ therefore cannot be interpreted directly as an
improvement in offensive or defensive performance. Furthermore, the combined and separate models
advance over different sequences of attempts, so their parameter levels do not measure persistence over
an identical duration. The value of comparing the signals lies primarily in describing their temporal
patterns, rather than ranking their raw parameter values as measures of momentum strength.
    The December 2017 candidate change provides a possible contextual connection with player avail-
ability. Its proximity to Curry’s ankle injury motivates the hypothesis that changes in personnel may
be associated with changes in the team’s estimated dynamics. Possible mechanisms include changes in
rotations, offensive responsibilities, or tactical organization, but these mechanisms were not measured
in the present analysis. The event comparisons were selected retrospectively and did not control for
opponents, other absences, or schedule conditions. Their windows could also extend beyond the player’s
absence. Moreover, the heterogeneous changes around the other injuries provide little support for a uni-
form directional relationship. An injury could affect average performance, latent-state variability, and
persistence differently; a decline in competitive performance would not necessarily imply a decline in φ.
    Competition-stage comparisons likewise suggest that a simple season-wide interpretation would be
premature. The direction of the regular-season–Finals contrast varied across seasons, and the season-
balanced comparisons did not establish a general shift. The small number of retained Finals games
limits precision and makes individual games influential. Differences in opponents and player availability
further complicate attribution to competition stage itself. For the combined Finals contrast, the con-
ditional bootstrap interval and circular-shift reference comparison yielded different assessments. These
procedures rely on different reference assumptions, and their disagreement reinforces the need to consider


                                                    11

sensitivity when interpreting the result. The available evidence remains compatible with both limited
stage differences and effects that this sample cannot estimate reliably.
    Several limitations arise at the estimation stage. Each game provides a relatively short binary se-
quence for estimating latent-state parameters alongside observation-model coefficients. Median nominal
interval widths exceeded one unit on the parameter range (−1, 1), and some estimates were close to its
boundaries. Persistence may also be weakly identified when latent-state variation is small. A recorded
estimate only indicates that fitting completed without a raised exception; complete optimizer diagnostics
were unavailable, and the coverage of the inverse-Hessian intervals was not validated. Constant or re-
dundant covariates within individual games create additional identification concerns. These issues limit
confidence in individual estimates and in downstream patterns constructed from them.
    The second-stage analysis introduces further uncertainty. Change-point detection treated the fitted
parameters as observed inputs, without propagating their unequal estimation uncertainty. Missing fits
reduced the common sample to 324 games, and the retained games may differ systematically from those
excluded. Successive retained games also represent unequal calendar intervals. The sensitivity analyses
show that segmentation choices can materially alter the apparent number and location of changes. In
addition, the exploratory reference comparisons depend on assumptions about temporal dependence
that cannot be fully assessed with four seasons. These constraints make the detected boundaries useful
candidates for investigation while limiting claims about their statistical reliability. Revisions to the
first-stage estimates would require repeating the subsequent analyses.
    A natural next step is to apply the same modeling framework to other NBA teams. The present
sample concerns one franchise over four seasons, so it cannot establish whether the observed patterns
are common across the league or specific to this team and period. Replication across teams would allow
examination of whether offensive and defensive persistence frequently diverge, whether joint analysis
consistently provides additional descriptive information, and whether changes associated with player
availability recur in other settings. Comparable estimation procedures and sensitivity analyses would be
needed to distinguish differences between teams from differences introduced by the analysis itself.
    A further extension would apply the modeling approach to other team sports, such as American
football. The general idea of representing performance through latent offensive and defensive states could
provide a starting point, followed by an examination of how their persistence varies across matches. Such
an extension would require sport-specific definitions of observations and favorable outcomes, together
with an appropriate treatment of the timing and dependence between events. Comparing results across
sports could then help assess which patterns are broadly shared and which depend on the structure of a
particular game.
    Overall, this study provides an exploratory framework for examining the stability of within-game
performance persistence across games. Its main contribution is to show how separate and joint descrip-
tions can reveal different aspects of the estimated dynamics, while making the uncertainty surrounding
those descriptions explicit.




                                                   12

References
Gilovich, T., Vallone, R., and Tversky, A. (1985). The hot hand in basketball: On the misperception of
  random sequences. Cognitive Psychology, 17(3), 295–314. https://doi.org/10.1016/0010-0285(85
  )90010-6.
Miller, J. B., and Sanjurjo, A. (2018). Surprised by the hot hand fallacy? A truth in the law of small
 numbers. Econometrica, 86(6), 2019–2047. https://doi.org/10.3982/ECTA14943.
Stone, D. F. (2012). Measurement error and the hot hand. The American Statistician, 66(1), 61–66.
  https://doi.org/10.1080/00031305.2012.676467.
Mews, S., and Ötting, M. (2023). Continuous-time state-space modelling of the hot hand in basketball.
 AStA Advances in Statistical Analysis, 107, 313–326. https://doi.org/10.1007/s10182-021-004
 10-y.
Gibbs, C. P., Elmore, R., and Fosdick, B. K. (2022). The causal effect of a timeout at stopping an
  opposing run in the NBA. The Annals of Applied Statistics, 16(3), 1359–1379. https://doi.org/10
  .1214/21-AOAS1545.
Weimer, L., Steinert-Threlkeld, Z. C., and Coltin, K. (2023). A causal approach for detecting team-level
 momentum in NBA games. Journal of Sports Analytics, 9, 117–132. https://doi.org/10.3233/JS
 A-220592.
Winkelmann, D., and Michels, R. (2026). Momentum effects in team sports: Analyzing the interplay
 between offense and defense in the NBA. The American Statistician, 80(3), 432–442. https://doi.
 org/10.1080/00031305.2025.2595980.
Golden State Warriors (2017). Stephen Curry Injury Update. December 5. https://www.nba.com/warr
 iors/news/curry-injury-update-20171205.
NBA (2017a). Stephen Curry returns to find Golden State Warriors’ defense much improved. December
 30. https://www.nba.com/news/golden-state-warriors-stephen-curry-returns-team-impro
 ved-defense.
Golden State Warriors (2018). Stephen Curry Injury Update. March 24. https://www.nba.com/warrio
 rs/news/curry-injury-update-20180324.
NBA (2018). Curry exits game with left adductor strain. November. https://www.nba.com/news/ste
 phen-curry-exits-game-left-adductor-strain.
NBA (2017b). Kevin Durant out indefinitely with MCL sprain, bone bruise. March 1. https://www.nb
 a.com/news/warriors-kevin-durant-diagnosed-mcl-sprain-tibial-bone-bruise.
NBA (n.d.). Timeline: How Warriors returned to the NBA Finals. https://www.nba.com/news/timel
 ine-how-warriors-returned-to-the-nba-finals.
Golden State Warriors (2023). 2023–24 Media Guide. Yearly Playoff Results. https://cdn.nba.com/te
 ams/uploads/sites/1610612744/2023/12/2324-gsw-media-guide.pdf.



Software documentation consulted
   • SciPy, minimize: https://docs.scipy.org/doc/scipy/reference/generated/scipy.optimiz
     e.minimize.html
   • ruptures, PELT: https://centre-borelli.github.io/ruptures-docs/code-reference/det
     ection/pelt-reference/
   • ruptures, basic usage: https://centre-borelli.github.io/ruptures-docs/examples/basic
     -usage/
   • ruptures, L2 cost: https://centre-borelli.github.io/ruptures-docs/user-guide/costs
     /costl2/


                                                  13

• ruptures, RBF cost: https://centre-borelli.github.io/ruptures-docs/user-guide/cos
  ts/costrbf/




                                       14

