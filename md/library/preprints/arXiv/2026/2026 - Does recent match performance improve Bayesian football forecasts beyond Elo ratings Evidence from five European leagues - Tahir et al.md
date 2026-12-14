<!-- source: library/preprints/arXiv/2026/2026 - Does recent match performance improve Bayesian football forecasts beyond Elo ratings Evidence from five European leagues - Tahir et al.pdf -->
<!-- item: https://arxiv.org/abs/2612.16804 -->
<!-- authors: Sheikh Badar Ud Din Tahir, Roberto Macrì-Demartino, Leonardo Egidi, Nicola Torelli -->
<!-- machine conversion from the stored PDF via pdftotext, 2026-12-14; equations, tables and figures are NOT preserved - consult the PDF for those -->

# Does recent match performance improve Bayesian football forecasts beyond Elo ratings? Evidence from five European leagues

                                              Does recent match performance improve Bayesian
                                            football forecasts beyond Elo ratings? Evidence from
                                                             five European leagues
                                                    Sheikh Badar Ud Din Tahira,∗, Roberto Macrì-Demartinoa , Leonardo
arXiv:2612.16804v1 [stat.AP] 10 Dec 2026




                                                                         Egidia , Nicola Torellia
                                            a
                                                Department of Economics, Business, Mathematics and Statistics “Bruno de Finetti”,
                                                University of Trieste, Via Valerio 4/1, Trieste, 34127, Friuli-Venezia Giulia, Italy




                                           Abstract
                                           Measures of recent match performance are typically expected to improve


                                                                                        I N T
                                           football forecasts, even in models that already include team ratings. We test
                                           this expectation by comparing Bayesian goal models that add recent-form

                                                                                      PR
                                           measures, Elo ratings, or both, to standard team-strength models. Recent-
                                           form measures, such as goal, shot, and corner differentials, are smoothed with

                                                                      R E
                                           exponentially weighted moving averages and adjusted for Elo differences.

                                                                     P
                                           Using 12,533 matches from five major European leagues (2018/19-2024/25),
                                           we evaluate out-of-sample forecasts over four target seasons and horizons
                                           from half a season to one round, using only information available before each
                                           forecast origin. Elo ratings generally improve forecasts, but the further gain
                                           from recent performance is limited in most leagues. These findings suggest
                                           that the value of recent-form measures depends on the league and forecasting
                                           window, and should be assessed relative to rating-based forecasts rather than
                                           assumed.
                                           Keywords: Forecasting, Goal-based models, Probabilistic models,
                                           Probabilistic prediction, Rating, Team rankings


                                                ∗
                                              Corresponding author
                                              Email address: sheikhbadaruddin.tahir@phd.units.it (Sheikh Badar Ud Din
                                           Tahir)




                                                                    Author preprint · December 2026
                                                             This manuscript is shared in advance of peer review.
1. Introduction
    Forecasting football match outcomes has long been a central challenge
in sports analytics, attracting substantial attention from statisticians, data
scientists, and practitioners (Schauberger and Groll, 2018; D’Urso et al.,
2023; Egidi et al., 2025). These predictive models are relevant across many
sports including basketball (Manner, 2016), handball (Felice and Ley, 2025),
volleyball (Gabrio, 2021; Egidi and Ntzoufras, 2020), tennis (Ingram, 2019),
and several key applications such as performance evaluation, and betting
market analysis (Dmochowski, 2023). Since goals are relatively rare and
occur as discrete events in football, researchers have traditionally focused on
modelling match scorelines directly.
    Football forecasting models can be broadly divided into result-based and
goal-based models (Egidi and Torelli, 2021). Result-based models specify the
match outcome directly, On ∈ {H, D, A}, where H, D, and A denote a home
win, draw, and away win, respectively. These models are useful for three-
way prediction but do not describe the scoreline itself. Goal-based models,
instead, treat home and away goals as count variables, denoted by Xn and
Yn , respectively. The resulting score distribution provides probabilities for
individual scorelines, from which the probabilities of home wins, draws, and
away wins can be obtained.
    Within the goal-based framework, Poisson models provide a standard
foundation for modelling football scores (Egidi et al., 2025; Penn and Don-
nelly, 2022). Specifically, Maher (1982) proposed the double Poisson (DP)
model, in which the home and away goals are conditionally independent
Poisson counts whose scoring intensities depend on team-specific attack and
defence effects. Dixon and Coles (1997) extended this framework with the
Dixon-Coles (DC) model, which introduces a correction for low-scoring out-
comes, while Karlis and Ntzoufras (2003) considered the bivariate Poisson
(BVP) and diagonally inflated bivariate Poisson (DIBP) models to accommo-
date score dependence and draw frequencies. Alongside these extensions to
the score distribution, dynamic models allow latent attacking and defensive
abilities to evolve over time, reflecting changes in team strength within and
across seasons (Owen, 2011; Koopman and Lit, 2015, 2019; Macrì-Demartino
et al., 2026).
    Recent information can also be incorporated by assigning less weight to
older matches during estimation (Dixon and Coles, 1997; Ley et al., 2019) or
by updating team ratings sequentially from match results and score margins

                                      2
(Hvattum and Arntzen, 2010; Constantinou and Fenton, 2013; Szczecinski,
2022; Szczecinski and Roatis, 2022). Other Bayesian football models have
included match and passing-network information as explanatory variables
(Ievoli et al., 2023). These approaches motivate an assessment of how much
recent match-performance indicators add when a model already accounts
for team strength through latent attack and defence effects and Elo rat-
ings. Since ratings are themselves updated from past results, the predictive
contribution of recent form needs to be assessed relative to a rating-based
specification. We examine this contribution across leagues and forecasting
windows.
    The aim of this study is to provide a comparative assessment of Bayesian
goal-based models incorporating recent-performance indicators, Elo ratings,
or both. We consider a baseline attack-defence model without additional
covariates, a performance-only specification, an Elo-only specification, and a
combined specification. Comparing these four specifications allows us to as-
sess the contribution of each source of information and, in particular, whether
recent performance improves forecasts beyond those obtained using Elo rat-
ings. The comparison with the Elo-only specification is central to this as-
sessment, since an improvement over the baseline alone does not establish an
additional benefit from recent-performance indicators.
    To represent recent form, we construct lagged measures from match-
performance indicators, including goal, shot, and corner differentials, using
exponentially weighted moving averages (EWMAs), with decay parameters
selected using the training data. In the combined specification, the resulting
home-away differentials are regressed on the pre-match Elo-rating difference
using the training sample only. The residual measures are then included
alongside the rating difference, reflecting recent performance relative to its
estimated linear relationship with rating-based team strength. Latent attack
and defence effects are estimated from the available training data at each
forecast origin.
    The empirical study uses 12,533 matches from five major European leagues,
namely the English Premier League (EPL), the German Bundesliga, the
Spanish La Liga, the Italian Serie A, and the French Ligue 1, over seven
seasons, from 2018/19 to 2024/25. The first three seasons provide the ini-
tial training period, and the subsequent four seasons (2021/22-2024/25) are
used for out-of-sample evaluation. We compare the baseline, Elo-only, and
combined specifications under forecasting scenarios covering the second half
of the season, the final three rounds, and the final round, with the training

                                      3
sample expanding across forecast origins. Forecasts are assessed using the
Brier score (Brier, 1950) and the ranked probability score (Epstein, 1969).
We also examine whether the relative predictive performance of the speci-
fications changes under alternative goal-based models. Posterior predictive
checks and comparisons of latent team effects support the interpretation of
the results, while league-table simulations illustrate the season-level implica-
tions of the forecasts.
    The remainder of the paper proceeds as follows. Section 2 reviews foot-
ball score models and rating systems. Section 3 presents the construction of
the rating-informed performance covariates. Section 4 specifies the Bayesian
goal models, prior distributions, and posterior prediction procedure. It then
describes the evaluation design and reports the model-assumption checks,
predictive results, and league-table simulations. Section 5 discusses the find-
ings, limitations, and directions for future research.

2. Modelling approaches for football prediction
    The growing availability of detailed match data has increased interest
in football outcome models (Wheatcroft, 2021). Goal-based count mod-
els provide an interpretable link between team strength, scoring intensity,
and match outcomes. This section reviews goal-based count models, their
Bayesian hierarchical extensions, and the rating systems used to summarise
pre-match team strength.

2.1. Poisson and related count models
    Poisson-based approaches provide the foundation for many goal-based
football models (Egidi et al., 2025). Early studies established that football
scores can be represented using count distributions and that match outcomes
contain a predictable structure (Moroney, 1956; Hill, 1974). This provided
the basis for later models incorporating team strength, home advantage, score
dependence, and additional performance information. For example, Maher
(1982) modelled home and away goals as conditionally independent Poisson
random variables associated with team strengths.
    Let Xn and Yn denote the home and away goal counts in match n, where
hn and an denote the corresponding teams. Under the DP model, we have
that
Xn | λ1,n ∼ Poisson(λ1,n ),     Yn | λ2,n ∼ Poisson(λ2,n ),    Xn ⊥⊥ Yn | λ1,n , λ2,n ,
                                                                           (1)

                                       4
where λ1,n and λ2,n are the expected numbers of goals scored by the home and
away teams, respectively. These scoring intensities are linked to team-specific
characteristics through a log-linear specification, in which the expected scor-
ing rate of each team depends on its attacking strength and on the defensive
weakness of its opponent, that is
                        log(λ1,n ) = β0 + δ + βhatt + βadef ,
                                                 n       n
                                                                              (2)
                        log(λ2,n ) = β0 + βaatt
                                             n
                                                + βhdef
                                                     n
                                                        ,
where β0 denotes a baseline scoring level, δ captures the home-field advan-
tage, βjatt represents the attacking effect of team j, and βjdef represents the
defensive-weakness effect of team j. Consequently, larger values of βjdef cor-
respond to weaker defensive performance.
    Dixon and Coles (1997) refined the DP model with a dependence cor-
rection for low-scoring outcomes. They observed that the independence as-
sumption fits the 0-0, 1-0, 0-1, and 1-1 scorelines poorly and, in particular,
underestimates the frequency of low-scoring draws. Their approach retains
the Poisson marginal distributions but adjusts the probabilities of these four
scorelines. The adjusted probability is

           P (Xn = x, Yn = y) = τλ1,n ,λ2,n (x, y) p(x; λ1,n ) p(y; λ2,n ),

where p(· ; λ) denotes the Poisson probability mass function with mean λ,
and the correction factor is
                                 ⎧
                                 ⎪
                                 ⎪ 1 − λ1 λ2 ψ, x = y = 0,
                                 ⎪
                                 ⎨1 + λ1 ψ,     x = 0, y = 1,
                                 ⎪
                                 ⎪
                                 ⎪
                 τλ1 ,λ2 (x, y) = 1 + λ2 ψ,     x = 1, y = 0,
                                 ⎪
                                   1 − ψ,       x = y = 1,
                                 ⎪
                                 ⎪
                                 ⎪
                                 ⎪
                                                otherwise.
                                 ⎪
                                 ⎩1,

The parameter ψ controls the dependence between low scores. When ψ =
0, the model reduces to the DP model, while negative values increase the
probabilities of the 0-0 and 1-1 scorelines and decrease those of 1-0 and 0-1.
    Karlis and Ntzoufras (2003) also questioned the independence assumption
of the DP model, since the scores of competing teams can be dependent. To
allow for positive correlation between the goal counts, they introduced the
BVP model, which preserves Poisson marginal distributions. In this frame-
work, the goals scored by the home and away teams are modelled jointly,

                                          5
which allows a direct representation of their dependence structure. The pair
of goal counts (Xn , Yn ) is then modelled using a BVP distribution with pa-
rameters λ1,n , λ2,n , and λ3,n . The first two parameters follow the log-linear
specification in Equation (2), while λ3,n is the covariance between the home
and away goal counts and induces dependence between the two scores. The
marginal distributions remain Poisson, with means λ1,n + λ3,n and λ2,n + λ3,n .
Consequently, under the BVP model, λ1,n and λ2,n no longer represent the
expected numbers of goals, which also depend on the shared component λ3,n .
The joint probability mass function can be expressed as:
                       min(x,y)
                        ∑︂          λx−w
                                     1,n     λy−w
                                              2,n  λw
                                                    3,n
P (Xn = x, Yn = y) =                                    exp[−(λ1,n + λ2,n + λ3,n )] .
                        w=0
                                  (x − w)! (y − w)! w!
                                                                               (3)

2.1.1. Diagonal inflation for draw modelling
    A common limitation of Poisson-based models is their tendency to un-
derestimate the frequency of draw outcomes when modelling the number of
goals scored by competing teams. To address this, Karlis and Ntzoufras
(2003) proposed the DIBP model, which adds probability mass to identical
scorelines through an additional inflation component. The probability mass
function is
                           ⎧
                           ⎨(1 − ω) BVP(xn , yn ; λn ),            xn ̸= yn ,
 P (Xn = xn , Yn = yn ) =
                           ⎩(1 − ω) BVP(x , y ; λ ) + ω D(x ; ξ), x = y ,
                                            n n    n           n     n     n
                                                                           (4)
where BVP(xn , yn ; λn ) denotes the BVP probability mass function in (3),
ω ∈ [0, 1] controls the degree of inflation assigned to drawn scorelines, and
D(xn ; ξ) is a discrete distribution over the diagonal scorelines.

2.2. Bayesian hierarchical models
    The models above are typically estimated by maximum likelihood, with
separate attack and defence parameters for each team. Baio and Blangia-
rdo (2010) proposed a Bayesian hierarchical version of the double Poisson
model, in which the attack and defence effects are exchangeable draws from
common distributions whose scales are estimated from the data. The hier-
archical structure produces partial pooling, so that the effects of teams with
limited information are shrunk towards the league average. However, the

                                           6
same mechanism can shrink the effects of very strong or very weak teams
too strongly. Baio and Blangiardo (2010) addressed this with a mixture of
three Student-t components for the team effects, corresponding to bottom,
mid-table and top teams.
    Subsequent Bayesian models have extended this framework in several di-
rections. Dynamic specifications allow the team effects to evolve over time
(Owen, 2011; Macrì-Demartino et al., 2026), while other studies incorpo-
rate additional information, such as passing-network indicators (Ievoli et al.,
2023) or player abilities (Whitaker et al., 2021). The same hierarchical con-
struction has also been applied in other sports, including volleyball (Egidi
and Ntzoufras, 2020; Gabrio, 2021). The specifications compared in this
paper retain the hierarchical attack and defence effects of Baio and Blangia-
rdo (2010) and add the rating and performance covariates to the log-linear
predictor.

2.3. Team ratings and recent performance
    Football forecasting models generally incorporate information that en-
capsulates the relative strength of the competing teams. Rating systems
translate previous match results into numerical measures of team strength
that are updated as new matches are played. Elo ratings are particularly
useful because each update depends on both the observed result and its pre-
match expectation (Hvattum and Arntzen, 2010). Unexpected results pro-
duce larger rating changes than results that were already considered likely.
Consequently, Elo ratings have been widely used as predictors of football
match outcomes.
    For match n, the pre-match Elo-rating difference is defined as
                        EloDiff n = Elopre        pre
                                       hn ,n − Eloan ,n ,                  (5)
where hn and an denote the home and away teams, respectively. A positive
value indicates that the home team has the higher pre-match rating, while
negative values indicate a rating advantage for the away team. Only ratings
available before match n are used.
    Although Elo ratings deal with the broader differences in team strength,
a single rating may not represent specific dimensions of recent match per-
formance. For example, a team may retain a relatively high rating while
experiencing a recent decline in shooting activity, goal balance, or first-half
performance. This motivates considering recent match information alongside
the pre-match rating difference.

                                       7
    The importance of recent observations has previously been recognised in
football forecasting. Dixon and Coles (1997) assigned greater weight to re-
cent matches when estimating Poisson score models, while Ley et al. (2019)
used time depreciation when estimating current team-strength rankings. Re-
lated studies have incorporated the margin of victory into rating systems.
Szczecinski (2022) included margin of victory in an Elo-type rating proce-
dure, while Szczecinski and Roatis (2022) examined goal-difference weighting
within the FIFA rating framework.
    These approaches incorporate recent information through observation
weights or updates to an overall measure of team strength. Here, we analyze
whether separate, lagged performance indicators provide additional predic-
tive information alongside Elo ratings, and whether their contribution varies
across leagues and forecasting windows.
    Building on this literature, the present study applies EWMA smoothing
to multiple team-level performance indicators. The resulting lagged home-
away differentials are adjusted for their training-estimated relationships with
the pre-match Elo-rating difference. Recency is thus incorporated through
the construction of the covariates rather than through weights in the score-
model likelihood. The residual measures express recent performance relative
to the relationship with Elo-rating differences estimated in the training sam-
ple. The complete construction is presented in Section 3.2.

3. Methods
    In this section, we construct lagged measures of recent form from six
match-performance indicators and express them as home-away differentials.
Training-sample regressions on the Elo-rating difference then give their rating-
adjusted versions. Specifically, the construction is repeated at each forecast
origin, and the decay parameters, rating-adjustment coefficients, and stan-
dardisation terms are estimated from the corresponding training sample only.
Team ratings and covariates remain fixed throughout the held-out period,
and at each subsequent origin the training sample expands to include all
matches completed before it.

3.1. Match-performance indicators
    For each completed match, the data are arranged as a team-level panel
                                                                      (m)
with one record for the home team and one for the away team. Let zj,t


                                       8
denote the observed value of performance indicator m for team j in the t-
th match of its ordered match history. Each indicator is defined from the
perspective of the team represented by that record and is oriented so that a
larger value indicates more favourable performance.
    The selected indicators represent different aspects of team performance:
goal difference, total-shots, shots-on-target, corner difference, half-time goal
difference, and disciplinary record. The first five indicators are calculated as
the team’s statistic minus its opponent’s statistic. The disciplinary indicator
instead uses the team’s own weighted card count, with its sign reversed. The
match-performance indicators are defined below. Each definition refers to the
statistic observed in one completed match. In other words, when forecasting
a fixture, only values from the teams’ earlier matches are used.

   • Goal difference (GD). Goals scored by the team minus goals scored by
     its opponent in a completed match. It represents the team’s match-level
     goal margin.

   • Shot difference (ShotDiff). Shots attempted by the team minus shots
     attempted by its opponent. It represents the balance of shooting ac-
     tivity between the two teams.

   • Shots-on-target difference (TargetDiff). Shots on target recorded by the
     team minus those recorded by its opponent. It represents the balance
     of on-target shooting activity.

   • Corner difference (CornerDiff). Corners won by the team minus corners
     won by its opponent. It represents the team’s relative corner-winning
     activity.

   • Half-time goal difference (HTGD). Goals scored by the team before
     half-time minus goals conceded before half-time. It represents the
     team’s match-level goal margin at half-time.

   • Discipline. The disciplinary indicator combines the yellow and red
     cards received by the team, with red cards assigned three times the
     weight of yellow cards. Its sign is reversed so that a larger value in-
     dicates a lower disciplinary burden (UEFA, 2015). The weighting is
     adopted as a conventional disciplinary index rather than estimated to
     optimise predictive performance.


                                       9
3.2. Construction of rating-informed covariates
    Let c denote a forecast origin, with training set Tc and held-out set Hc .
The observed performance indicators cannot be used to predict the same
match because they become available only after it has been completed. Pre-
vious football forecasting studies have given greater weight to recent matches
when estimating team strength (Dixon and Coles, 1997; Ley et al., 2019).
Here, we incorporate recency weighting through the construction of perfor-
mance covariates rather than when fitting the goal models. We combine
observations from earlier matches into lagged recent-performance measures
using an EWMA (Hunter, 1986; Boshnakov et al., 2017; Holmes and McHale,
2024).
    More closely related to the present construction, Wheatcroft (2020) in-
troduces the GAP rating system, which recursively updates ratings using
match statistics such as shots and corners. In another paper, Wheatcroft
(2021) selected the update parameters based on how accurately the ratings
predicted the corresponding match statistics.
    After team j’s t-th completed match, the EWMA for indicator m is up-
dated as
                        (m)         (m)           (m)
                      Fj,t (ρ) = ρzj,t + (1 − ρ)Fj,t−1 (ρ),                (6)
where ρ ∈ (0, 1) is the weight assigned to the most recently completed match.
                                                     (m)    (m)
The first observed value initialises the recursion, Fj,1 = zj,1 . A larger value
of ρ produces a more responsive form measure, while a smaller value retains
                                                               (m)
more of the accumulated match history. Only the state Fj,t−1 (ρ), available
before the team’s t-th match, is used to predict that match.
    For each indicator m and forecast origin c, the decay weight is selected
using only the training data available at that origin. We consider the grid

                          R = {0.05, 0.10, . . . , 0.95}.

   This grid spans values from 0.05 to 0.95. Values near zero produce a slowly
changing recent-performance measure, while values near one place almost all
the weight on the most recently completed match. The limits represent long-
and short-memory behaviour while excluding the boundary cases of zero and
one. The increment of 0.05 provides a regular comparison without implying
unnecessary precision.
   Let Ic denote the eligible team-match records in the training sample for
which both the lagged form measure and the goal difference in the corre-
sponding match are available. Goal difference is used as the selection target

                                        10
because it provides a common directional measure of match performance
and is directly related to the two goal counts modelled subsequently. Pear-
son correlation provides a scale-independent criterion that can be applied
consistently to all six indicators. For each candidate value ρ, it is calculated
as                                         [︂                 ]︂
                                              (m)        (GD)
                     rm,c (ρ) = Cor(j,t)∈Ic Fj,t−1 (ρ), zj,t     .
Because all indicators are orientated so that larger values represent more
favourable performance, the signed correlation is maximised:

                            ρ∗m,c = arg max rm,c (ρ).
                                      ρ∈R


For example, when selecting the decay weight for shot difference at forecast
origin c, an EWMA series is recalculated for each value of ρ in the grid.
For each value, the measures available before the training matches are corre-
lated with the goal differences subsequently observed in those matches. The
value of ρ producing the largest signed correlation is selected. These steps
are repeated for each indicator at every forecast origin. Once selected, the
decay weight remains fixed throughout the corresponding held-out window.
Held-out outcomes and forecast scoring rules are not used in the selection.
Selecting the decay weights independently of the goal-based model ensures
that the same covariates are used under the DP, DC, BVP, and DIBP models,
thereby preserving a like-for-like comparison.
    Across the five leagues scenarios, the six indicators and 12 forecast origins
per league produced 360 decay-weight selections. The selected weights were
generally small such as the ρ = 0.05 was selected 112 times, ρ = 0.10 234
times and ρ = 0.15 13 times. The only exception was the Ligue 1 discipline
indicator at the 2021/22 second-half origin, for which ρ = 0.95 provided
the least negative training correlation. For match n, let hn and an denote
the home and away teams, respectively, and let tj (n) denote the position of
match n in the ordered match history of team j ∈ {hn , an }. For a training
match, the lagged form of team j is
                               (m)     (m)
                            F˜︁j,n = Fj,tj (n)−1 ρ∗m,c .
                                                (︁    )︁


For a held-out fixture, it is the state after the last match of team j completed
                                (m)      (m)
before the forecast origin, F˜︁j,n = Fj,Tj,c (ρ∗m,c ), where Tj,c is the number of
matches of team j completed before c. The two team-level measures are


                                       11
combined into the home-away differential
                                        (m)
                             Dn(m) = F˜︁hn ,n − F˜︁a(m)
                                                     n ,n
                                                          .

A positive value indicates more favourable recent form for the home team,
while a negative value favours the away team.
    For established teams, the EWMA state is carried across season bound-
aries to preserve the available performance history. When either team has
no previous recorded match from which to construct a lagged form mea-
sure, the complete home-away differential is assigned the neutral value zero.
These observations are retained in the training-sample rating regression. Af-
ter the team’s first completed match, its observed indicator value initialises
the EWMA and becomes available for its next match.
    Under the fixed-origin forecasting design (Tashman, 2000), the team-form
states and ratings available at forecast origin c remain fixed throughout Hc .
For each held-out fixture, the differential is constructed by pairing the frozen
states of the home and away teams. Consequently, it can vary across fixtures
even though the underlying team states are not updated.
    The form differentials may still reflect persistent differences in team qual-
ity. For each indicator m, the following rating regression is therefore esti-
mated using the training set:
                            (m)      (m)
                  Dn(m) = κ0,c + κ1,c Rn + u(m)
                                            n ,               n ∈ Tc ,         (7)
         (m)                                                             (m)
where Dn is the home-away differential for indicator m, κ0,c is the re-
                          (m)
gression intercept, and κ1,c is the slope relating the form differential to the
Elo-rating difference. The variable Rn denotes the home-away Elo-rating
difference. For training matches, it uses ratings available before the corre-
sponding match. For held-out fixtures, it uses ratings frozen at forecast origin
               (m)
c. The term un is the regression residual. The regression is estimated sep-
arately for each indicator and forecast origin using matches n ∈ Tc . The
corresponding residual covariate is
                                      (︂                 )︂
                                           (m)     (m)
                      Zn(m) = Dn(m) − κ  ˆ︁0,c + κ
                                                 ˆ︁1,c Rn .                  (8)

     For held-out matches, Equation (8) uses the coefficients estimated from
Tc . In the second-half scenario, this provides a common training-based ref-
erence for interpreting performance differences across the remaining fixtures,

                                           12
without using held-out outcomes. This interpretation assumes that the rela-
tionship between performance differentials and Elo-rating differences remains
approximately stable over the forecasting window. Because the adjustment
is fixed at the forecast origin, it does not capture subsequent changes in this
relationship.
     A positive residual indicates that the home team’s recent-performance ad-
vantage is greater than expected from the rating difference, while a negative
residual indicates less favourable performance than the ratings suggest.
     The residual covariates are orthogonal to the Elo-rating difference within
the training sample used to estimate the regression. This property need
not hold in the held-out sample, where the residuals represent departures
from the relationship between recent performance and Elo-rated strength
estimated from the training data.
     Before standardisation, the six residual covariates and the Elo-rating dif-
ference form
             qn = ZnGD , ZnShot , ZnTarget , ZnCorner , ZnHTGD , ZnDisc , Rn .
                    (︁                                                      )︁

Each component ℓ = 1, . . . , 7 is standardised using its training-sample mean
and standard deviation,
                                qn,ℓ − q ℓ,c
                      xn,ℓ =                 ,      ℓ = 1, . . . , 7,       (9)
                                    sℓ,c
where q ℓ,c and sℓ,c are calculated from Tc and applied unchanged to Hc . The
resulting standardised covariate vector for match n is
                               xn = (xn,1 , . . . , xn,7 )⊤ .
It contains the six rating-adjusted performance covariates and the pre-match
Elo-rating difference. Collectively, these variables form the covariate vector
of the full specification used in the goal model.
    For the forecasting comparison, we consider four specifications. The
vanilla model includes no covariates. The performance-only specification
uses the six lagged home-away performance differentials without the Elo-
rating difference, and the Elo-only specification uses the Elo-rating differ-
ence alone. The full Elo-based covariate model (FECM) combines the six
rating-adjusted performance covariates with the Elo-rating difference. In ev-
ery specification containing covariates, the means and standard deviations
used for standardisation are calculated from the training sample and applied
unchanged to the held-out sample.

                                            13
Algorithm 1: Construction of rating-informed match-performance
covariates
 Input: Chronologically ordered training matches and their observed
         statistics; held-out fixture ids; forecast origin c; dated ratings; grid
         R = {0.05, 0.10, . . . , 0.95}
 Output: Standardised covariate vectors xn for n ∈ Tc ∪ Hc
 Stage 1: Team-match indicators;
 Create one record per team and completed training match;
                                (m)
 Calculate the six indicators zj,t , oriented so that larger values represent
  more favourable performance;
 Stage 2: Training-only weight selection;
 for each indicator m do
     for each ρ ∈ R do
         Compute each team’s EWMA chronologically using matches
          completed before forecast origin c;
         Calculate the signed Pearson correlation rm,c (ρ) between the
                         (m)                                (GD)
          lagged value Fj,t−1 (ρ) and the goal difference zj,t , using records
          where both are available;
     Select ρ∗m,c = arg max rm,c (ρ), choosing the smallest grid value if
                       ρ∈R
      correlations are tied;
 Stage 3: Match-level differences;
 Construct training performance differences using each team’s lagged
  EWMA with the selected weight;
 Construct training Elo differences using ratings dated before each match
  date;
 At origin c, store each team’s EWMA after its last completed training
  match and its latest Elo rating dated strictly before the forecast-origin
  date;
 For each held-out fixture, join these frozen states by home and away team
  identity and calculate the corresponding performance and Elo differences;
 In either set, if either team has no previous performance record available
                                (m)
  at the relevant cutoff, set Dn = 0 for all six indicators;
 Stop if a required Elo rating is missing or ambiguous;
 Stage 4: Rating adjustment;
 for each indicator m do
                 (m)
     Regress Dn on Rn , including an intercept, using Tc only;
                 (m)
     Calculate Zn as the observed differential minus its fitted
      rating-based value, applying the same coefficients to both sets;
 Stage 5: Standardised covariates;
 Combine the six residual covariates 14
                                     with Rn to form qn ;
 Calculate component-wise means and standard deviations using Tc only;
 Apply these quantities unchanged to both sets to obtain xn ;
 return xn for every training and held-out match;
4. Application
    Our analysis uses 12,533 matches from the EPL, the Bundesliga, La Liga,
Serie A, and Ligue 1. The data cover seven seasons, from 2018/19 to 2024/25,
and include the match scores and the performance indicators described in Sec-
tion 3.1. We compare four Bayesian hierarchical goal-model specifications.
First, we consider the vanilla specification (Baio and Blangiardo, 2010), which
includes a common scoring baseline, home advantage, and hierarchical attack
and defence effects. We also include the Elo-only specification, which adds
the pre-match Elo-rating difference, and the performance-only specification,
which includes only the six lagged home-away performance differentials. Fi-
nally, FECM combines the Elo-rating difference with the six rating-adjusted
performance covariates as described in Section 3.2. The comparison between
FECM and the Elo-only specification measures the additional contribution of
recent performance, while the comparison with the vanilla model measures
the joint contribution of ratings and performance. The performance-only
specification is considered in the ablation and model-sensitivity analyses for
the 2024/25 forecasting scenarios.
    We use the DP model as the reference for the main comparison. For the
2024/25 target season, the same specifications are also fitted under the DC,
BVP, and DIBP models of Section 2.1. For all goal-based models and for
match n, with home team hn and away team an , the log-linear specification
in Equation (2) is extended by adding the covariate effect x⊤  n γ to the home
log-intensity and subtracting it from the away log-intensity, that is
                    log λ1,n = β0 + δ + βhatt + βadef + x⊤
                                                         n γ,
                                           n       n
                                                                             (10)
                    log λ2,n = β0 + βaatt
                                       n
                                          + βhdef
                                               n
                                                  − x⊤
                                                     n γ,

where xn contains the covariates of the corresponding specification, standard-
ised as in Equation (9), and γ contains their effects. Because each element of
xn is a home-minus-away comparison, a positive value of x⊤      n γ increases the
home scoring intensity and decreases the away scoring intensity. The vanilla
model sets x⊤n γ = 0, and the other specifications differ only in the covariates
included in xn .
    At each forecast origin, FECM admits the same linear predictors as a
specification that includes the six unadjusted performance differentials and
the Elo-rating difference Rn . This equivalence follows because Rn is retained
in both specifications, the rating adjustment and standardisation in Equa-
tions (8) and (9) are affine transformations fixed at that origin, and the result-

                                       15
ing constant, which enters the two log-intensities with opposite signs, is ab-
sorbed by β0 and δ. Assigning the same prior distributions to the coefficients
in each parametrisation can nevertheless yield different posterior predictions.
We use the adjusted parametrisation because, under this parametrisation, a
one-unit increase in a standardised performance covariate corresponds to an
increase of one residual standard deviation in recent form relative to the
level expected from the Elo-rating difference. Consequently, the comparison
with the Elo-only specification assesses whether these departures from the
rating-based expectation improve prediction.
    To ensure identifiability, a sum-to-zero constraint (Baio and Blangiardo,
2010; Owen, 2011) is imposed on the team effects at each forecast origin
                        ∑︂                ∑︂
                             βjatt = 0,       βjdef = 0,                   (11)
                           j∈Jc                  j∈Jc


where Jc denotes the set of teams represented in the training sample at
forecast origin c.
    The models are implemented in the probabilistic programming language
Stan (Carpenter et al., 2017) and estimated with the No-U-Turn Sampler
via the R package cmdstanr (Gabry et al., 2024). For posterior sampling,
we run four independent chains, each consisting of 4,000 iterations, with
the initial 2,000 iterations discarded as warm-up. The Bayesian specifica-
tion is completed using weakly informative priors (Gelman, 2006; Gelman
et al., 2008). The attack and defence parameters are assigned zero-location
Student-t priors, that is

       βjatt | σatt ∼ t4 (0, σatt ),     βjdef | σdef ∼ t4 (0, σdef ),   j ∈ Jc ,

where tν (0, s) denotes the Student-t distribution with ν degrees of freedom,
location 0, and scale s. The hierarchical scales are modelled as

                                  σatt , σdef ∼ t+
                                                 3 (0, 1),

where t+
       ν (0, s) denotes the corresponding half Student-t distribution. Finally,
the common log-scoring baseline, the home-advantage effect, and each ele-
ment γℓ of the covariate coefficient vector γ are assigned

                                  β0 , δ, γℓ ∼ N(0, 12 ).



                                            16
4.1. Assessment of model assumptions
    Before presenting the predictive results, we examine the empirical proper-
ties of the data that are relevant to the goal-based models considered, across
the five leagues and the four target seasons. Figure 1A displays the mean
home-minus-away goal difference, which is positive in every league and season
but varies in magnitude over time. Figure 1B presents posterior predictive
checks of the draw frequency in the 2024/25 season. For this check, FECM
under the DP model is fitted to all matches up to the end of the 2024/25 sea-
son, and draws are simulated for the same 2024/25 matches. The discrepancy
is summarised by the upper-tail posterior predictive p-value (PPP), that is
the proportion of posterior predictive simulations whose draw frequency is
at least as large as the observed one. The observed draw frequency is re-
produced most closely in La Liga, where the PPP is 0.43. In Serie A, the
Bundesliga, and the EPL, the model underpredicts draws, most clearly in
Serie A and to a lesser extent in the other two leagues, with PPPs of 0.02,
0.06, and 0.16, respectively. Conversely, in Ligue 1 it overpredicts draws,
with a PPP of 0.93.
    Figure 1C shows that the Pearson correlations between home and away
goals vary in magnitude across leagues and seasons and are predominantly
negative, particularly in the Bundesliga and the EPL.




                                     17
 (a)




 (b)




 (c)




Figure 1: Cross-league goal diagnostics for 2021/22-2024/25. (a) Mean home-minus-away
goal difference. (b) Observed draw proportions in 2024/25 (diamonds), with posterior
predictive means (circles) and 95% posterior predictive intervals from FECM under the
double-Poisson model. (c) Pearson correlations between home and away goals.




                                         18
4.2. Predictive performance
    Out-of-sample performance is evaluated over four target seasons, from
2021/22 to 2024/25, using the expanding-window and fixed-origin design
described in Section 3. For each target season, forecasts are produced for
three held-out windows, namely the second half of the season, the final three
rounds, and the final round. At each forecast origin c, every model is esti-
mated on the training set Tc , which contains all matches played before c.
    Forecasts are obtained from the posterior predictive distribution, which
accounts for the uncertainty in both the model parameters and the future
scoreline. For a held-out match n ∈ Hc , the posterior predictive distribution
of the home and away goals is
             (︂                     )︂ ∫︂ (︂                   )︂
           p X  ˜︁n , Y˜︁n | Tc , xn = p X   ˜︁n , Y˜︁n | θ, xn p (θ | Tc ) dθ,

where θ is the vector of model parameters, xn is the covariate vector of match
n available at the forecast origin, and X
                                        ˜︁n and Y˜︁n denote the predicted home
and away goal counts.
   For each retained posterior draw, we compute the probabilities of a home
win, a draw, and an away win under the fitted model and then average them
across draws
                            S
                         1 ∑︂ (︂ (s)    )︂
                pˆ︁k,n =       pk θ , xn ,      k ∈ {H, D, A},             (12)
                         S s=1

where pˆ︁k,n denotes the predicted probability of outcome k for match n, with
k ∈ {H, D, A} corresponding to a home win, a draw, and an away win,
pk (θ (s) , xn ) is the probability of outcome k at posterior draw s, and S is the
number of retained draws. Since the three probabilities sum to one at every
draw, their averages do as well, and each held-out match receives a predictive
probability distribution over the three outcomes.

4.2.1. Out-of-sample metrics
    Forecasts are evaluated primarily with the Brier score (Brier, 1950), de-
fined as
                               N
                           1 ∑︂ ∑︂
                     BS =                  pk,n − ok,n )2 ,
                                          (ˆ︁                            (13)
                           N n=1
                                   k∈{H,D,A}

where pˆ︁k,n is the predicted probability of outcome k for the n-th held-out
match, obtained from Equation (12), ok,n = 1(On = k) indicates whether

                                       19
outcome k occurred, and N is the number of held-out matches in the eval-
uation set. The Brier score ranges from 0, indicating perfect prediction ac-
curacy, to a maximum of 2 when predictions consistently assign probability
one to incorrect outcomes, and lower values indicate better predictive per-
formance.
    To compare each specification with the vanilla model, we use the Brier
Skill Score of specification M ,
                                     (︃         )︃
                                           BSM
                           BSSM = 100 1 −          ,                    (14)
                                            BS0
where BSM and BS0 are the Brier scores of specification M and of the vanilla
specification, computed on the same held-out matches. Positive values in-
dicate an improvement over the vanilla specification, and negative values
indicate a deterioration.
    The ranked probability score (RPS) (Epstein, 1969), which also accounts
for the ordering of the three outcomes, is used as a secondary metric, and
its definition and results are reported in Section S4 of the Supplementary
Material.

4.2.2. Results across temporal prediction windows
    Table 1 presents the main out-of-sample Brier score results under the
DP model. For each league and forecasting window, match-level scores are
combined across the four target seasons, from 2021/22 to 2024/25. Every
fixture that remained unplayed at the timestamp-specific forecast origin is
included in the evaluation set.
    Relative to the vanilla model, FECM achieves a lower pooled Brier score
in 14 of the 15 league-window comparisons. The Brier Skill Score ranges
from 0.1 in La Liga to 3.3 in the EPL in the second-half scenarios, and from
1.4 in Serie A to 4.2 in the EPL in the final-three-round scenarios. In the
second-half scenarios, however, most of this gain is already obtained by the
Elo-only specification, so the comparison with the vanilla model does not by
itself measure the contribution of the performance covariates.
    Consequently, the comparison of central interest is between FECM and
the Elo-only specification. Over the second half of the season, adding the
performance covariates to the Elo-rating difference lowers the pooled Brier
score in the EPL, the Bundesliga, and Ligue 1, by at most 0.005, and leaves
it unchanged in La Liga and Serie A. Over the final three rounds, the Brier
score decreases in four leagues, by up to 0.009 in Ligue 1, and is unchanged

                                    20
in the EPL. In the final round, it decreases by 0.018 in the EPL but increases
in La Liga and Serie A. These pooled results do not imply an improvement
in every target season. Because each final-round comparison contains only
36-40 matches per league across the four seasons, we interpret these results
descriptively. The 2024/25 season results for all leagues are reported in
Section S4 of the Supplementary Material.
Table 1: Brier scores under the DP model, pooled across the four target seasons (2021/22-
2024/25).

                                                        Brier score
                                                  Performance- Elo-
  Forecast window League               Vanilla                      FECM
                                                      only     only
                         EPL             0.579          0.561        0.565     0.560
                         Bundesliga      0.623          0.619        0.620     0.618
  Second half            La Liga         0.588          0.588        0.588     0.588
                         Serie A         0.612          0.609        0.611     0.611
                         Ligue 1         0.604          0.597        0.597     0.596
                         EPL             0.556          0.537        0.533     0.533
                         Bundesliga      0.645          0.630        0.640     0.632
  Final three rounds     La Liga         0.629          0.624        0.619     0.617
                         Serie A         0.623          0.613        0.617     0.614
                         Ligue 1         0.594          0.579        0.589     0.580
                         EPL             0.507          0.473        0.494     0.476
                         Bundesliga      0.581          0.564        0.578     0.565
  Final round            La Liga         0.680          0.674        0.663     0.665
                         Serie A         0.594          0.617        0.607     0.613
                         Ligue 1         0.608          0.597        0.603     0.595

    As an external benchmark, the forecasts of FECM are also compared with
the probabilities implied by bookmaker closing odds. Over the second half
of the season, the market consensus records a lower Brier score in all league-
season comparisons, while over the shorter windows, the comparison varies
across seasons. The construction of the market consensus and the complete
results are reported in Section S5 of the Supplementary Material.
    To assess sensitivity to the model, we repeat the pooled comparison under
the Dixon–Coles model as well. Table 2 reports the results using the same

                                           21
forecast origins and held-out fixtures as the DP comparison in Table 1. For
each league, forecast window, and specification, we pool scores across the
four target seasons by assigning equal weight to each held-out match. We
rank the specifications using the unrounded pooled scores and report the
scores to three decimal places.
Table 2: Brier scores under the Dixon–Coles (DC) model, pooled across the four target
seasons (2021/22–2024/25).

                                                     Brier score
                                                Performance- Elo-
  Forecast window League              Vanilla                     FECM
                                                    only     only
                        EPL            0.579         0.561        0.565    0.560
                        Bundesliga     0.620         0.615        0.617    0.614
  Second half           La Liga        0.588         0.588        0.589    0.588
                        Serie A        0.610         0.607        0.609    0.609
                        Ligue 1        0.605         0.598        0.598    0.597
                        EPL            0.556         0.538        0.534    0.533
                        Bundesliga     0.640         0.625        0.635    0.626
  Final three rounds    La Liga        0.629         0.624        0.618    0.616
                        Serie A        0.624         0.613        0.617    0.615
                        Ligue 1        0.596         0.580        0.591    0.581
                        EPL            0.509         0.474        0.495    0.477
                        Bundesliga     0.584         0.568        0.580    0.568
  Final round           La Liga        0.677         0.671        0.661    0.662
                        Serie A        0.598         0.622        0.611    0.617
                        Ligue 1        0.610         0.599        0.605    0.597

    Based on the unrounded Brier scores, the ranking of the four specifications
is identical under DP and DC across all 15 league-window comparisons. For
the second-half window, FECM achieves the lowest pooled Brier score in four
of the five leagues, with the performance-only specification ranking first in
Serie A. Over the final three rounds, FECM ranks first in the EPL and La
Liga, while the performance-only specification achieves the lowest score in
the Bundesliga, Serie A and Ligue 1.
    The final-round results are more variable. Performance-only performs
best in the EPL and Bundesliga, Elo-only in La Liga, vanilla in Serie A

                                         22
and FECM in Ligue 1. These comparisons contain only 36–40 matches per
league across four seasons and are interpreted descriptively. Overall, the
pooled findings are consistent across DP and DC, although the differences
between specifications are generally modest. The pooled results do not imply
improvement in every individual target season.

4.2.3. Ablation and sensitivity to model choice
    We examine the 2024/25 second-half experiments separately to compare
the vanilla, performance-only, Elo-only and FECM specifications under the
DP and DC models. Within each league, the specifications use the same
training sample, forecast origin and held-out fixtures. Alongside the Brier
score, we evaluate outcome and scoreline log predictive densities within the
leave-future-out framework of Bürkner et al. (2020). For origin c, we estimate
the outcome and scoreline leave-future-out expected log predictive densities
as:
                                   ∑︂
                 LFO-ELPDoutc   =     log p(On | Tc , xn ) ,
                                    n∈Hc
                                     ∑︂
                  LFO-ELPDsc
                          c =              log p(Xn , Yn | Tc , xn ) ,
                                    n∈Hc

where Tc and Hc denote the training and future held-out samples, respec-
tively, and p(On | Tc , xn ) = pˆ︁On ,n as in Equation (12). Each held-out block is
evaluated from its fixed forecast origin, without updating the model between
held-out matches. Comparisons are made within each league using the same
fixtures. We report LFOICc = −2 LFO-ELPDc for both quantities, which
places them on the deviance scale, where lower values indicate better predic-
tive performance. Tables 3 and 4 report outcome and scoreline LFOIC for
the four specifications under DP and DC, respectively.




                                        23
Table 3: Outcome and scoreline LFOIC of the four specifications under the double-Poisson
model for the 2024/25 second-half forecasting scenarios. Outcome LFOIC evaluates the
observed match result, and scoreline LFOIC the observed home and away goal counts.

                                                        LFOIC
              League        Specification        Outcome Scoreline
                            Vanilla                  390.31      1150.65
                            Performance-only         373.36      1127.10
              EPL
                            Elo-only                 370.36      1120.73
                            FECM                     369.59      1121.77
                         Vanilla                     332.30       933.48
                         Performance-only            332.39       934.08
              Bundesliga
                         Elo-only                    331.69       932.83
                         FECM                        332.11       934.04
                            Vanilla                  377.81      1069.50
                            Performance-only         377.26      1068.92
              La Liga
                            Elo-only                 377.97      1070.05
                            FECM                     379.90      1072.99
                            Vanilla                  372.89      1029.55
                            Performance-only         374.29      1029.10
              Serie A
                            Elo-only                 376.93      1031.99
                            FECM                     376.17      1031.35
                            Vanilla                  300.57       928.20
                            Performance-only         299.20       923.49
              Ligue 1
                            Elo-only                 294.44       920.42
                            FECM                     298.27       924.40




                                          24
Table 4: Outcome and scoreline LFOIC of the four specifications under the Dixon–Coles
model for the 2024/25 second-half forecasting scenarios. Outcome LFOIC evaluates the
observed match result, and scoreline LFOIC the observed home and away goal counts.

                                                      LFOIC
              League       Specification       Outcome Scoreline
                           Vanilla                 390.44     1151.12
                           Performance-only        373.47     1127.73
              EPL
                           Elo-only                370.38     1121.17
                           FECM                    369.52     1122.19
                         Vanilla                   329.63      932.20
                         Performance-only          329.72      932.97
              Bundesliga
                         Elo-only                  328.89      931.51
                         FECM                      329.42      932.90
                           Vanilla                 377.92     1070.54
                           Performance-only        377.31     1069.80
              La Liga
                           Elo-only                378.06     1071.10
                           FECM                    380.04     1073.99
                           Vanilla                 371.85     1029.73
                           Performance-only        373.18     1029.52
              Serie A
                           Elo-only                375.89     1032.51
                           FECM                    375.01     1031.74
                           Vanilla                 301.81      928.23
                           Performance-only        300.53      923.72
              Ligue 1
                           Elo-only                295.55      920.53
                           FECM                    299.51      924.56


    The preferred specifications are the same under DP and DC in the 2024/25
second-half experiments. Outcome LFOIC favours FECM in the EPL, Elo-
only in the Bundesliga and Ligue 1, performance-only in La Liga, and vanilla
in Serie A. Scoreline LFOIC agrees with these selections in three leagues, but
favours Elo-only in the EPL and performance-only in Serie A. Thus, the pre-
ferred specification depends on the league and the predictive quantity being
evaluated, while these selections remain unchanged between the two models.
    To assess sensitivity to the decay weights selected in Section 3.2, we repeat
the 2024/25 EPL second-half experiment under the DP model using the


                                         25
common value ρ = 0.10 for all six indicators. This was the most frequently
selected weight across the EPL indicator-origin combinations and is used as
a representative choice rather than an optimal value for every indicator. The
absolute differences in Brier score and outcome LFOIC were 0.0005 and 0.10,
respectively.

4.3. League-table simulations
    We compare predicted final points and league positions under the vanilla,
performance-only, Elo-only, and FECM specifications of the DP model across
five leagues. The analysis uses the 2024/25 second-half fixed-origin scenario.
For each specification, 8,000 posterior predictive league tables are constructed
by retaining results known at the forecast origin and simulating the remaining
fixtures. Teams receive three points for a win, one for a draw, and zero for a
loss. Positions are determined using league-specific score-based rules.
    Figure 2 compares observed final points with posterior predictive means
and central 50% and 95% predictive intervals. The corresponding compar-
ison of ranking positions is presented in Figure S2 in Section S3.1 of the
Supplementary Material.
    The specifications produce similar predictions for many teams, but no-
table discrepancies remain. For example, all four overpredict Tottenham’s
and Girona’s final points and underpredict Roma’s.




                                      26
                                                    EPL                                                  La Liga                                    Serie A
                        Liverpool                                          Barcelona                                             Napoli
                          Arsenal                                         Real Madrid                                              Inter
                        Man City                                           Ath Madrid                                          Atalanta
                         Chelsea                                           Ath Bilbao                                         Juventus
                       Newcastle                                             Villarreal                                           Roma
                      Aston Villa                                                Betis                                        Fiorentina
                    Nottm Forest                                                Celta                                             Lazio
                         Brighton                                           Vallecano                                             Milan
                    Bournemouth                                             Osasuna                                            Bologna
                        Brentford                                            Mallorca                                             Como
                          Fulham                                            Sociedad                                             Torino
                   Crystal Palace                                            Valencia                                          Udinese
                         Everton                                               Getafe                                            Genoa
                       West Ham                                              Espanol                                            Verona
                      Man United                                               Alaves                                           Cagliari
                          Wolves                                               Girona                                            Parma
                      Tottenham                                                Sevilla                                           Lecce
                        Leicester                                            Leganes                                             Empoli
                          Ipswich                                         Las Palmas                                           Venezia
                    Southampton                                             Valladolid                                           Monza
                                     0   20    40         60   80   100                   0     20      40    60   80   100                0   20   40     60   80     100

                                              Bundesliga                                                 Ligue 1
                   Bayern Munich                                             Paris SG
                     Leverkusen                                              Marseille
                    Ein Frankfurt                                            Monaco




27
                       Dortmund                                                  Nice
                         Freiburg                                                 Lille
                           Mainz                                                 Lyon
                      RB Leipzig                                           Strasbourg                                                               Observed
                  Werder Bremen                                                  Lens
                                                                                                                                                    Vanilla
                         Stuttgart                                               Brest
                      MGladbach                                             Toulouse                                                                Performance-only
                       Wolfsburg                                              Auxerre
                       Augsburg                                               Rennes                                                                Elo-only
                     Union Berlin                                             Nantes
                                                                                                                                                    FECM
                         St Pauli                                             Angers
                      Hoffenheim                                            Le Havre
                     Heidenheim                                                Reims
                     Holstein Kiel                                         St Etienne
                         Bochum                                            Montpellier




                                     0   20    40         60   80   100                   0     20      40    60   80   100
                                                                                              Final points


     Figure 2: Posterior predictive final points for the 2024/25 second-half forecasting scenario across five leagues under the DP
     model. Coloured symbols indicate posterior predictive means for the vanilla attack-defence, performance-only, Elo-only and
     FECM specifications. Thick and thin bars show 50% and 95% posterior predictive intervals, respectively. Black ticks indicate
     observed final points. Teams are ordered by observed final position.
5. Discussion
    This study investigated the predictive value of lagged performance indica-
tors when combined with team ratings across five leagues and three forecast-
ing windows. Under both DP and DC, FECM achieves lower pooled Brier
scores than vanilla in 14 of the 15 league-window comparisons and than Elo-
only in 13. However, the improvements are generally modest, and FECM is
not always the best-performing specification. Lower pooled Brier scores do
not necessarily translate into improvements in every individual target season.
Overall, the benefits of incorporating recent performance information vary
with the forecasting setting.
    The 2024/25 second-half ablation further highlights differences in the pre-
dictive value of covariates across leagues. Under DP, FECM achieves lower
Brier scores than Elo only in the EPL and, to a lesser extent, in Serie A, but
higher scores in the remaining three leagues. FECM performs best in the
EPL, Elo-only in Ligue 1, performance-only in La Liga, and vanilla in Serie A.
In the Bundesliga, the differences between specifications are small. These re-
sults suggest that combining team ratings with recent-performance indicators
does not necessarily improve forecasts relative to using either source alone.
    In the 2024/25 EPL second-half scenario, both standalone specifications
produce smaller hierarchical scales than the vanilla specification, with Elo
producing the greater reduction, and the latent team effects move towards
zero under FECM in the EPL, La Liga, and Ligue 1 (Section S2 of the
Supplementary Material). Whitaker et al. (2021) observed a comparable
effect after accounting for player-level abilities, whereas our indicators use
only matches completed before the forecast origin. Smaller scales indicate
less residual between-team heterogeneity conditional on the covariates, but,
because hierarchical football models may shrink extreme team effects too
strongly towards the league average (Section 2.2), they should not be inter-
preted in isolation. In the EPL, the reductions are accompanied by better
predictive scores, with FECM lowering the Brier score from 0.620 to 0.581
and the RPS from 0.224 to 0.205 relative to the vanilla specification.
    The pooled ordering of the four specifications is unchanged between DP
and DC in all 15 league-window comparisons (Tables 1 and 2). The 2024/25
second-half LFOIC comparisons also identify the same preferred specifica-
tions under both likelihoods (Tables 3 and 4), although outcome and score-
line LFOIC favour different specifications in the EPL and Serie A. Posterior
predictive checks describe features of the outcome distribution that average

                                      28
predictive scores may not capture (Gelman et al., 1996; Gabry et al., 2019).
In the full-season out-of-sample check for 2024/25, the draw frequency is
reproduced closely in La Liga, underpredicted most clearly in Serie A, and
overpredicted in Ligue 1 (Figure 1c). Table S1 of the Supplementary Material
reports rank-normalised R  ˆ︁ and bulk and tail effective sample sizes (Vehtari
et al., 2021) for the 2024/25 vanilla and FECM double-Poisson fits. The re-
ported diagnostics indicate satisfactory convergence and sampling efficiency
for these parameter groups (Section S1 of the Supplementary Material).
    In the league-table simulations (Figure 2 and Figure S2 of the Supple-
mentary Material), the four specifications give similar final points for many
teams, and adding covariates does not consistently bring predictions closer
to the observed totals. All four overpredict the final points of Tottenham
and Girona and underpredict those of Roma. Such discrepancies may reflect
changes during the held-out period that predictors frozen at the forecast
origin cannot capture. Player availability and commitments in other compe-
titions are not modelled, although their contribution to these errors has not
been tested. The comparison with bookmaker closing probabilities Table S4
of the Supplementary Material) does not use identical information sets, since
closing odds may incorporate information arriving after the model’s forecast
origin.
    Several limitations qualify these conclusions. First, the analysis covers
five major European leagues, so the findings may not apply to lower divisions
or other competitions. Newly promoted teams also have limited top-flight
history, which lower-division data could help to address. Second, the results
do not establish that all six indicators are necessary, and a smaller covari-
ate set may perform comparably. Third, the EWMA weights maximise the
training-sample correlation with goal difference rather than the scoring rules
used for evaluation, their uncertainty is not propagated into the Bayesian
analysis, and the common-weight sensitivity check covers only the 2024/25
EPL second-half scenario. Fourth, under the fixed-origin design, form mea-
sures and ratings cannot capture changes during the held-out window, par-
ticularly over longer windows. An opportunity for future research could be a
rolling-origin evaluation that updates forecasts after each completed match,
together with expected goals, shot-level information, or player availability
when such data become available.
    Taken together, the results suggest that recent-performance measures can
complement Elo ratings, although their predictive value varies across leagues


                                      29
and forecasting windows. The pooled gains are generally modest, and sim-
pler specifications remain competitive in several settings. Similar conclusions
under DP and DC suggest that these findings are not specific to one model.
The value of additional performance information should therefore be evalu-
ated for the forecasting setting of interest rather than assumed.
    Finally, the historical training period includes seasons affected by COVID-
19 interruptions and changes in playing conditions, including the early termi-
nation of Ligue 1 in 2019/20 (Premier League, 2020; Conseil d’État, 2020).
Such changes may limit comparability across seasons, but their effects on
forecast accuracy are not separately assessed in this study.

Supplementary material
   Additional tables, figures, and model diagnostics are available as a sepa-
rate PDF on the arXiv page for this article.

References
Baio, G., & Blangiardo, M. (2010). Bayesian hierarchical model for the pre-
  diction of football results. Journal of Applied Statistics, 37(2), 253–264.

Boshnakov, G., Kharrat, T., & McHale, I. G. (2017). A bivariate Weibull
  count model for forecasting association football scores. International Jour-
  nal of Forecasting, 33(2), 458–466. https://doi.org/10.1016/j.ijfore
  cast.2016.11.006

Brier, G. W. (1950). Verification of forecasts expressed in terms of probability.
  Monthly Weather Review, 78(1), 1–3.

Bürkner, P.-C., Gabry, J., & Vehtari, A. (2020). Approximate leave-future-
  out cross-validation for Bayesian time series models. Journal of Statistical
  Computation and Simulation, 90(14), 2499–2523. https://doi.org/10.1
  080/00949655.2020.1783262

Carpenter, B., Gelman, A., Hoffman, M. D., Lee, D., Goodrich, B., Betan-
  court, M., Brubaker, M., Guo, J., Li, P., & Riddell, A. (2017). Stan: A
  probabilistic programming language. Journal of Statistical Software, 76(1),
  1-32. https://doi.org/10.18637/jss.v076.i01



                                       30
Constantinou, A. C., & Fenton, N. E. (2013). Determining the level of ability
  of football teams by dynamic ratings based on the relative discrepancies
  in scores between adversaries. Journal of Quantitative Analysis in Sports,
  9(1), 37-50.

Dixon, M. J., & Coles, S. G. (1997). Modelling association football scores and
  inefficiencies in the football betting market. Journal of the Royal Statistical
  Society: Series C (Applied Statistics), 46(2), 265-280.

Dmochowski, J. P. (2023). A statistical theory of optimal decision-making in
 sports betting. PLOS ONE, 18(6), e0287601.

D’Urso, P., De Giovanni, L., & Swartz, T. (2023). Big data and data science
  in sport. Annals of Operations Research, 325(1), 1–7.

Egidi, L., & Ntzoufras, I. (2020). A Bayesian quest for finding a unified model
  for predicting volleyball games. Journal of the Royal Statistical Society:
  Series C (Applied Statistics), 69(5), 1307–1336.

Egidi, L., & Torelli, N. (2021). Comparing goal-based and result-based
  approaches in modelling football outcomes. Social Indicators Research,
  156(2–3), 801–813.

Egidi, L., Karlis, D., & Ntzoufras, I. (2025). Predictive Modelling for Football
  Analytics. CRC Press.

Epstein, E. S. (1969). A scoring system for probability forecasts of ranked
  categories. Journal of Applied Meteorology, 8(6), 985–987. https://doi.
  org/10.1175/1520-0450(1969)008<0985:ASSFPF>2.0.CO;2

Felice, F., & Ley, C. (2025). Predicting handball matches with machine learn-
  ing and statistically estimated team strengths. Journal of Sports Analytics,
  11, 22150218251313937.

Gabrio, A. (2021). Bayesian hierarchical models for the prediction of volley-
 ball results. Journal of Applied Statistics, 48(2), 301–321.

Gabry, J., Simpson, D., Vehtari, A., Betancourt, M., & Gelman, A. (2019).
 Visualization in Bayesian workflow. Journal of the Royal Statistical Soci-
 ety: Series A, 182(2), 389–402.


                                       31
Gabry, J., Češnovar, R., Johnson, A., & Bronder, S. (2024). cmdstanr: R
 interface to CmdStan. https://mc-stan.org/cmdstanr/

Gelman, A. (2006). Prior distributions for variance parameters in hierarchical
 models (comment on article by Browne and Draper). Bayesian Analysis,
 1(3), 515–534. https://doi.org/10.1214/06-BA117A

Gelman, A., Meng, X.-L., & Stern, H. (1996). Posterior predictive assessment
 of model fitness via realized discrepancies. Statistica Sinica, 6(4), 733–760.

Gelman, A., Jakulin, A., Pittau, M. G., & Su, Y.-S. (2008). A weakly infor-
 mative default prior distribution for logistic and other regression models.
 The Annals of Applied Statistics, 2(4), 1360–1383.

Hill, I. D. (1974). Association football and statistical inference. Journal of
  the Royal Statistical Society: Series C (Applied Statistics), 23(2), 203–208.

Holmes, B., & McHale, I. G. (2024). Forecasting football match results using
  a player rating based model. International Journal of Forecasting, 40(1),
  302–312. https://doi.org/10.1016/j.ijforecast.2023.03.002

Hunter, J. S. (1986). The exponentially weighted moving average. Journal of
 Quality Technology, 18(4), 203–210. https://doi.org/10.1080/002240
 65.1986.11979014

Hvattum, L. M., & Arntzen, H. (2010). Using ELO ratings for match re-
  sult prediction in association football. International Journal of Forecasting,
  26(3), 460–470.

Ievoli, R., Gardini, A., & Palazzo, L. (2023). The role of passing network
  indicators in modeling football outcomes: An application using Bayesian
  hierarchical models. AStA Advances in Statistical Analysis, 107, 153-175.
  https://doi.org/10.1007/s10182-021-00411-x

Ingram, M. (2019). A point-based Bayesian hierarchical model to predict the
  outcome of tennis matches. Journal of Quantitative Analysis in Sports,
  15(4), 313–325.

Karlis, D., & Ntzoufras, I. (2003). Analysis of sports data by using bivariate
 Poisson models. Journal of the Royal Statistical Society: Series D (The
 Statistician), 52(3), 381-393.

                                      32
Koopman, S. J., & Lit, R. (2015). A dynamic bivariate Poisson model for
 analysing and forecasting match results in the English Premier League.
 Journal of the Royal Statistical Society Series A: Statistics in Society,
 178(1), 167-186.

Koopman, S. J., & Lit, R. (2019). Forecasting football match results in na-
 tional league competitions using score-driven time series models. Interna-
 tional Journal of Forecasting, 35(2), 797–809.

Ley, C., Van de Wiele, T., & Van Eetvelde, H. (2019). Ranking soccer teams
  on the basis of their current strength: A comparison of maximum likelihood
  approaches. Statistical Modelling, 19(1), 55–73. https://doi.org/10.1
  177/1471082X18817650

Macrì-Demartino, R., Egidi, L., & Torelli, N. (2026). Bayesian weighted
 discrete-time dynamic models for association football karlis2003. Journal
 of the Royal Statistical Society Series C: Applied Statistics, qlag032.

Maher, M. J. (1982). Modelling association football scores. Statistica Neer-
 landica, 36(3), 109-118.

Manner, H. (2016). Modeling and forecasting the outcomes of NBA basketball
 games. Journal of Quantitative Analysis in Sports, 12(1), 31–41.

Moroney, M. J. (1956). Facts from Figures. Penguin Books.

Owen, A. (2011). Dynamic Bayesian forecasting models of football match
 outcomes with estimation of the evolution variance parameter. IMA Jour-
 nal of Management Mathematics, 22(2), 99–113.

Penn, M. J., & Donnelly, C. A. (2022). Analysis of a double Poisson model
  for predicting football results in Euro 2020. PLOS ONE, 17(5), e0268511.

Premier League (2020). How has the COVID-19 pandemic affected Premier
  League matches? https://www.premierleague.com/en/news/1682374.
  Accessed 26 November 2026.

Conseil d’État (2020). Décision no. 440809 du 9 juin 2020. https://www.
  conseil-etat.fr/fr/arianeweb/CE/decision/2020-06-09/440809.
  Accessed 26 November 2026.


                                    33
Schauberger, G., & Groll, A. (2018). Predicting matches in international
  football tournaments with random forests. Statistical Modelling, 18(5–6),
  460–482. https://doi.org/10.1177/1471082X18799934

Szczecinski, L. (2022). G-Elo: Generalization of the Elo algorithm by model-
  ing the discretized margin of victory. Journal of Quantitative Analysis in
  Sports, 18(1), 1–14. https://doi.org/10.1515/jqas-2020-0115

Szczecinski, L., & Roatis, I. I. (2022). FIFA ranking: Evaluation and path
  forward. Journal of Sports Analytics, 8(4), 231–250.

Tashman, L. J. (2000). Out-of-sample tests of forecasting accuracy: An anal-
  ysis and review. International Journal of Forecasting, 16(4), 437–450.

Union of European Football Associations (UEFA) (2015). UEFA Fair Play
 Regulations. https://documents.uefa.com/r/Dwpz5lAvlFBUOPAhQgvUB
 g/FabomTUYXassVtnAzPYIsQ (accessed 7 April 2026).

Vehtari, A., Gelman, A., Simpson, D., Carpenter, B., & Bürkner, P.-C.
  (2021). Rank-normalization, folding, and localization: An improved R
                                                                     ˆ︁ for
  assessing convergence of MCMC. Bayesian Analysis, 16(2), 667–718.

Wheatcroft, E. (2020). A profitable model for predicting the over/under
 market in football. International Journal of Forecasting, 36(3), 916–932.
 https://doi.org/10.1016/j.ijforecast.2019.11.001

Wheatcroft, E. (2021). Forecasting football matches by predicting match
 statistics. Journal of Sports Analytics, 7(2), 77–97.

Whitaker, G. A., Silva, R., Edwards, D., & Kosmidis, I. (2021). A Bayesian
 approach for determining player abilities in football. Journal of the Royal
 Statistical Society: Series C (Applied Statistics), 70(1), 174–201.




                                    34
