<!-- source: library/preprints/arXiv/2026/2026 - Stated, Realized, and Optimal Aiming Strategies for the Tennis Serve Experimental Evidence from Collegiate Athletes - Sandholtz et al.pdf -->
<!-- item: https://arxiv.org/abs/2607.28500 -->
<!-- authors: Nathan Sandholtz, Ryan Hanson, Ronald L. Hager, Stephanie Kovalchik, Gilbert W. Fellingham -->
<!-- machine conversion from the stored PDF via pdftotext, 2026-12-26; equations, tables and figures are NOT preserved - consult the PDF for those -->

# Stated, Realized, and Optimal Aiming Strategies for the Tennis Serve: Experimental Evidence from Collegiate Athletes

                                               Stated, Realized, and Optimal Aiming Strategies for the Tennis
                                                   Serve: Experimental Evidence from Collegiate Athletes
                                                    Nathan Sandholtz∗                        Ryan Hanson                        Ronald L. Hager
                                                    Department of Statistics,                                               Department of Exercise Sciences,
                                                    Brigham Young University                                                  Brigham Young University
arXiv:2607.28500v2 [stat.AP] 30 Sep 2026




                                                                     Stephanie Kovalchik                 Gilbert W. Fellingham
                                                                     Teamworks Innovations, Inc.            Department of Statistics,
                                                                                                            Brigham Young University




                                                                                                 Abstract
                                                         We study how a player’s execution error affects the optimal location at which to aim a serve
                                                     in tennis. Aiming near the service-box boundaries makes a serve harder to return but increases
                                                     the probability of a fault, creating a trade-off that depends on the player’s execution error.
                                                     Match-play data provide limited information about execution error because players’ intended
                                                     targets are unobserved. We conducted an experiment with Brigham Young University men’s
                                                     tennis players in which players explicitly identified targets they believed to be optimal for their
                                                     serves. Players then served repeatedly toward their chosen targets, and we recorded the bounce
                                                     locations.
                                                         Using these data, we estimate player-specific execution error via a Bayesian hierarchical
                                                     model that accounts for serves censored by net contact. These distributions define the transition
                                                     dynamics of a two-period Markov decision process (MDP) representing a point in tennis, where
                                                     the decision variables are the first- and second-serve aim locations. We solve the MDP for each
                                                     posterior draw of the execution error distributions, yielding a posterior distribution over each
                                                     player’s optimal aim location. We find that players’ stated targets are generally more aggressive
                                                     than optimal, whereas their realized serve centers are more conservative and markedly closer to
                                                     the optima.


                                           1        Introduction
                                           Every point in tennis is initiated by a serve, in which the serving player hits the ball to the returner
                                           on the opposite side of the court. For a serve to be valid, or in, it must land in the diagonally
                                           opposite service box (see Figure 1) without hitting the net. If the serve lands outside the service
                                           box, including instances where it hits the net and fails to cross over, it is called a fault. The server
                                           is then allowed one additional attempt. Failing to land the second serve in bounds results in a
                                           double fault, and the returner wins the point.
                                               The serve is the most consequential shot in tennis, as it initiates every point and strongly
                                           influences point outcomes [Mecheri et al., 2016, Montagna et al., 2021, O’Donoghue and Brown,
                                           2008]. It is also the only shot entirely under the player’s control, since there is no incoming ball to
                                           react to. The decision of where to aim the serve is therefore a key component of a player’s strategy.
                                               As illustrated in Figure 1 for a Deuce court serve, there are three serve-placement strategies
                                           in tennis: aiming “out wide” (Wide), which entails serving toward the singles-boundary side of
                                               ∗
                                                   Contact email: nsandholtz@stat.byu.edu


                                                                                                     1

                                  Doubles sideline


                                  Singles sideline
                                                                                        Wide

                                                                                                   Body
           Ad court


                                                                                               T

                                                     Center service line




                                                                                Ad court
                                                                               service box
           Deuce court




        Deuce court service box


        Censored by net


Figure 1: Illustration of the serving decision for a Deuce court serve. The center service line divides each
side of the net into the Deuce court, the half to a player’s right as they face the net, and the Ad court, the
half to their left. Serves are struck diagonally, so a Deuce court serve is hit from the server’s Deuce half into
the returner’s Deuce service box. Hypothetical targets for the server’s Deuce court Wide and T serves are
shown by dots, and the ellipse surrounding each target represents the server’s execution error. The dotted
line traces a hypothetical body-serve trajectory toward the returner. Diagonal strokes denote the approximate
region for which serves will be censored (i.e., hit the net).


the service box; aiming “up the T” (T), in which the server aims toward the center service line
boundary of the service box; and aiming into the returner’s body (Body), attempting to jam the
returner between their forehand and backhand to force an awkward return.
    In the cases of the Wide and T strategies, the server seeks to direct the ball away from the
returner’s position on either their forehand or backhand side. Because the returner must guard
against both strategies, neither one dominates and the server benefits from mixing between them.
This gives rise to a natural game-theoretic problem that has been studied extensively in the tennis
analytics literature [Walker and Wooders, 2001, Hsu et al., 2007, Gauriot et al., 2023, Anderson
et al., 2025].
    The within-region aiming decision, by contrast, has received comparatively little attention.
Once a player has selected a serve strategy (Wide, Body, or T), the player must choose a specific
aim location within the selected region. For both Wide and T serves, the ideal locations for the ball
to land lie along the horizontal boundaries of the service box, where the returner must travel the
greatest distance to reach the serve. However, as illustrated by the dashed ellipses in Figure 1, serves
are subject to execution error which induces variability around the intended targets. This creates
a trade-off for the server: aiming closer to the service-box boundaries shifts the serve distribution
toward locations that are harder to return, but it also increases the risk of a fault. Conversely,
hedging inward from the boundaries reduces the probability of faulting, but generally yields less
favorable serve locations when the ball lands in play. While less pronounced, a similar tradeoff
exists in how deep or shallow to aim the serve. This paper addresses the resulting spatial decision
of precisely where within a selected region a player should aim. We restrict our focus to the Wide


                                                                           2

and T strategies; since a Body serve aims to jam the returner rather than to exploit proximity to
a boundary, its aiming problem is comparatively insensitive to execution error.
    How far a player should hedge in from a service-box boundary depends on the magnitude of their
execution error. Execution error, however, can be estimated only imperfectly from ordinary match-
play data because it is defined relative to the player’s intended targets, which are unobserved.
To address this limitation, we conducted an experiment with members of the Brigham Young
University men’s tennis team in which the serve targets were known. Prior to serving, each player
explicitly identified the targets they believed to be optimal for their Wide and T serves from both
the Ad and Deuce courts. These targets were marked on the court and were visible while they
served. Throughout the paper, we refer to these locations as the players’ stated targets, denoted by
m. Players then served repeatedly toward each target and the bounce locations were recorded.
    Using these data, we estimate player-specific execution error distributions using a Bayesian
hierarchical model that accounts for serves censored by net contact. Combining the estimated
execution error distributions with a model for the value of landing a serve at a given location, we
can determine where a player should optimally aim. We cast this as a two-period Markov decision
process (MDP), where the decision variables are the first- and second-serve aim locations. We
solve the MDP for each posterior draw of the execution error distributions, yielding a posterior
distribution over each player’s optimal aim location, which we denote by m∗ .
    In running this experiment, we discovered an unexpected phenomenon. Despite explicitly iden-
tifying their targets and having them visibly marked on the court, players’ serves often did not
center around the locations they specified. This introduced a third quantity of interest beyond
the stated and optimal targets: the realized centers of the players’ serve distributions, denoted by
m.
 e Eliciting players’ intended targets therefore did not eliminate the need to estimate the centers
of their serve distributions. It did, however, allow us to compare players’ stated targets to their
realized centers, which would not have been possible from observational match-play data alone.
    Comparing m, m,  e and m∗ sheds light on three related questions:
  1. Stated–realized gap (m vs. m):
                                e   do players’ stated targets match where they actually aim
     when serving?

  2. Stated–optimal gap (m vs. m∗ ): do players’ stated targets align with the player-specific optima
     we estimate?
                           e vs. m∗ ): do players’ realized centers align with the estimated op-
  3. Realized–optimal gap (m
     tima?
Figure 2 illustrates these quantities and relationships.




                                              stated−realized gap
                                                                                      Stated Target m
                                                                                                      ~
                                                                                      Realized Center m
                                                                    stated−optimal
                                                                                      Optimal Target m*
                                               realized−optimal          gap
                                                      gap




                                        e and m∗ , and their pairwise relationships, for the Deuce court
Figure 2: Conceptual illustration of m, m,
Wide serve from Figure 1. The serve distribution and net-censored region are as in Figure 1.


                                                    3

    We find strong evidence of a systematic gap between players’ stated targets and realized serve
centers (i.e., stated-realized gap). In 57 of 64 player–serve period–region combinations, players’
stated targets were more aggressive (i.e., closer to the service-box boundaries) than the realized
centers. This gap was largest for second serves.
    Interestingly, the realized centers were themselves systematically more aggressive than the esti-
mated optima (in 44 of 64 combinations). However, they were substantially closer to the estimated
optima than the stated targets were. Players thus articulate riskier targets than they play, and
their observed behavior is more optimal than their stated targets.

Data and Code All of the experiment data is publicly available at https://github.com/
nsandholtz/byu_tennis_serves. This repository also includes STAN code of the serve execu-
tion model and R code to reproduce the primary results in the paper. Output from Kovalchik
et al. [2020], which models a serve’s expected point value conditional on its landing location, is also
included, which is necessary to estimate optimal targets (see Section 6.1).


2    Related Work
The optimal aiming of a tennis serve is an instance of the general motor-planning problem studied
by Trommershauser et al. [2003], who show through simple laboratory aiming tasks that the optimal
place to aim depends on both the task payoff structure and the decision maker’s motor variability.
Within sport, this framework has been developed most extensively in darts. Tibshirani et al.
[2011] use data from darts aimed at the bullseye to fit a Gaussian model of execution error, then
combine this model with the dartboard’s reward surface to identify the aim point that maximizes the
expected score from a single throw. Subsequent work has extended this analysis to different data
settings [Miller and Archibald, 2021], alternative execution-error models [Archibald and Nieves-
Rivera, 2024], the computation of optimal strategy within the larger game [Haugh and Wang,
2022, 2024], and handicapping [Chan et al., 2023].
    Similar aiming problems have been studied in soccer and baseball. In soccer, Hunter et al.
[2018, 2022] conducted penalty-kick experiments in which players aimed at known targets and the
resulting ball locations on the plane of the goal were recorded. They used these data to estimate
bivariate Gaussian execution-error models of execution error, which they combined with a model
of goalkeeper coverage to identify aim locations that maximize scoring probability. Baron et al.
[2024] addressed the inverse problem, recovering information about a player’s intended targets
from their off-target shots in soccer matches. In baseball, Melville [2023] embedded a model of
pitcher accuracy within a game-theoretic model of pitch sequencing to recommend pitch locations
that account for each pitcher’s execution distribution. Ludwig et al. [2025] use mixture models
to estimate a pitcher’s deviations from individualized target zones, which could be incorporated
within a framework like that of Melville [2023].
    In tennis, the serving decision has been studied predominantly as a game-theoretic problem over
a discrete action space (e.g., Wide vs. T). In this framework, Walker and Wooders [2001] found that
professional players’ serve-direction choices are broadly consistent with minimax play. More recent
work by Anderson et al. [2025], however, reaches the opposite conclusion. Testing the minimax
condition across the entire service game rather than point by point, they posit that many elite
professionals could significantly raise their win rates by adopting the best-response serve strategies
they compute via dynamic programming.
    A related tennis literature studies risk-taking across the two serves, modeling the “aggressive-
ness” of a serve by either the serve’s speed or probability of landing in. George [1973] and Gerchak


                                                  4

and Kilgour [2017] mathematically show that the option value of the second serve should make
the optimal first serve riskier than the second. Using data from Wimbledon, Klaassen and Magnus
[2009] estimate optimal fault probabilities for first and second serves. They find that professionals
take more risk on first serves than on second serves, but could increase their probability of winning
the point by serving more aggressively on second serves. Ely et al. [2017] use “let” serves as a
natural experiment, finding that players’ risk allocation between first and second serves is generally
consistent with optimality.1
    The work most closely related to ours is that of Chan et al. [2022]. Using a coarse partition of the
opponent’s half court as their action space, they develop a Markov process model to recover optimal
aiming strategy for an arbitrary shot in a tennis rally under execution error. Their approach,
however, has an important limitation: in the absence of both experimental and observational shot
location data, the execution-error distributions they construct are largely governed by the geometry
of the action space partition rather than by observed serve behavior. The method is also limited
in that it does not account for net censoring.
    We build directly on this work. Restricting our focus to the serve, we run an experiment
that elicits players’ intended targets and collect the precise bounce locations of the resulting serves.
These data allow us to accurately estimate execution-error distributions while accounting for serves
censored by net contact. By solving the MDP across posterior draws of the execution-error distri-
butions, we also quantify uncertainty in each player’s optimal aim locations.


3       Experiment Design and Data Collection
We conducted an experiment with eight players on the Brigham Young University Men’s Tennis
Team, an NCAA Division I athletic program, to investigate player execution error on serves.2
Players were first asked to identify what they believed to be their optimal aiming locations (i.e.,
their stated targets m) for four serve regions of interest: Ad Wide, Ad T, Deuce Wide, and Deuce
T. As the player identified each target location, a student assistant marked the spot on the court
with silver duct tape in the shape of an “X”, clearly visible from where they would be serving. All
players stated that their aiming locations would remain unchanged between serve periods. Some
players were present during others’ target selection, which may have influenced their responses.
     After warming up, the players iteratively hit serves to randomly assigned service courts (Ad
or Deuce) under randomly assigned strategies (Wide or T). Each serving sequence began with a
first serve where the player served to a returner who was unaware of the assigned strategy. They
were instructed to aim at their chosen target for the assigned region and serve as if in a match-play
setting. No restrictions were placed on where players stood along the baseline or on the type of
serve they used (e.g., flat or kick). The returner attempted to return each serve, but the server
did not continue the rally after the return attempt. The experiment was therefore designed to
measure serve execution rather than complete point outcomes.3 If the first serve was a fault, the
player delivered a second serve, for which the court side remained the same but the strategy was
randomly reselected. This process continued until each player had attempted approximately 70
serves. These sessions broadly resembled the players’ usual serving practice.

    1
      A serve that contacts the net but still lands in the service box is a let, in which case no point is awarded and
the serve is replayed.
    2
      This study was reviewed by the Brigham Young University Institutional Review Board (IRB# 2025-487), which
determined that it does not meet the regulatory definition of human subjects research under 45 CFR 46.102(e)(1)
and therefore was not subject to IRB oversight.
    3
      We estimate a serve’s expected value conditional on its landing location by a separate model (see Section 6).


                                                          5

    To measure the bounce location of each serve, a research assistant lightly misted the ball with
water before each serve, so that it left a visible but temporary mark where it landed. All players
agreed that the lightly misted balls did not interfere with the serve quality. Serve speeds were
measured using a Stalker® Solo 2 digital sports radar gun positioned directly behind the server.4
For serves that crossed the net, a research assistant placed a numbered sticker at the bounce mark
corresponding to the serve index. No spatial coordinates were recorded for serves that went into
the net.
    After each session, bounce locations were recorded in polar coordinates using the net post on
the left-hand side of the court as the reference anchor (see Figure 3). A soft tape measure was used
to record the distance r of each sticker to the post. The angle θ was measured using a laser digital
angle finder, referenced to the line extending upward from the post and parallel to the left service
line. We subsequently converted these measurements to Cartesian coordinates, placing the origin
at the intersection of the center service line and the net, via

                                                             x = r cos θ + xpost ,
                                                              y = ypost − r sin θ,

where (xpost , ypost ) = (0.076, 6.390) denotes the position in meters of the reference post in the
Cartesian frame. Figure 3 displays the experiment data for Player 2, where the polar measurement
geometry is illustrated on a representative serve in each panel. Observed data for all eight players
are shown in Figure C.1 in Appendix C.

                                             1st Serve                                      2nd Serve

                      Net post                                       Net post
                                                                                                                 Censoring
                  6              θ                                              θ
                                     r                                              r                                Censored

                                                                                                                     Observed
                  3
 y (meters)




                                                                                                                 Target Region

                  0                                                                                                  Deuce Wide

                                                                                                                     Deuce T

              −3                                                                                                     Ad T

                                                                                                                     Ad Wide


              −6
                      0                  3       6       9    12     0                  3       6       9   12
                                                             x (meters)


Figure 3: Observed data for Player 2 from the experiment. X’s denote the player’s stated target locations,
filled circles show observed bounce locations, and unfilled circles represent serves that hit the net (plotted
along the net with vertical jitter for visibility). In each panel, the polar measurement geometry is illustrated
on a single representative serve.

   We collected 567 serves in total, for an average of 71 per player. Table C.1 in Appendix C
reports the number of serve attempts for each player, serve period, target region combination.
              4
    This stationary Doppler radar gun has a speed range of 5–600 MPH and an accuracy of ±3% of the reading.
The reported speeds reflect the scalar magnitude of the serve velocity vector at impact.


                                                                          6

Figure C.2 in Appendix C shows histograms of serve speeds for all eight players, stratified by first
vs second serve. All players showed slower average speeds on second serves, which is consistent
with match-play behavior. Finally, we note that all players were right-handed, except for Player 8.


4        Modeling Serve Execution
In this section we develop a hierarchical Bayesian model of player execution error. We first specify
a model of serve landing locations that accounts for censoring by the net, and then an interpolation
scheme that extends the fitted model from the stated targets to arbitrary aiming locations. The
resulting distributions supply the transition dynamics for the MDP developed in Section 5.

4.1       Serve Execution Model
For a given player p, let Zpijk = (Zx,ijk   p      p
                                                , Zy,ijk )⊤ denote the landing location of serve attempt
k = 1, . . . , Nijp in serve period i ∈ {1, 2}, aimed within region j ∈ {1, 2, 3, 4} (Deuce Wide, Deuce
T, Ad T, and Ad Wide, respectively).5 We model Zpijk as a bivariate Gaussian distribution,
                                                                     
                                              Zpijk ∼ N2 me pij , Σpij ,

where me pij ∈ R2 is the unknown realized center of the serve distribution and Σpij is its covariance
matrix. Importantly, m  e pij is not constrained to equal the stated target mpij .

4.1.1       Censoring
We model the data using a Tobit-style censored normal model [Tobin, 1958], in which net contact
acts as a censoring mechanism on the marginal distribution of Zx . Specifically, we assume there
                                             p
exists an unknown threshold parameter αij      in the horizontal (x) dimension such that serves with
  p         p
Zx,ijk ≤ αij  contact the net and do not produce an observable bounce location. We accordingly
                                     p
define the net-clearance indicator Cijk  := 1{Zx,ijk
                                                 p       p
                                                     > αij                                    p
                                                           }. For serves that clear the net (Cijk = 1),
the full two-dimensional landing location Zpijk is observed; for serves that do not cross the net
    p                        p        p
(Cijk  = 0), only the event Zx,ijk ≤ αij is known.

4.1.2       Covariance structure
We parameterize the covariance matrix Σpij in terms of marginal standard deviations and a corre-
lation coefficient:
                                p
                                                1 ρpij
                                                      p           
                           p    τx,ij  0                 τx,ij   0
                        Σij =          p                                ,                  (4.1)
                                 0    τy,ij    ρpij 1      0     p
                                                                τy,ij
         p         p
where τx,ij and τy,ij denote the marginal standard deviations in the horizontal and vertical direc-
tions, respectively, and ρpij governs the correlation between dimensions.




    5                                 p
        The number of serve attempts Nij per player, period, and region is reported in Table C.1 in Appendix C.


                                                           7

4.1.3    Likelihood
       p       p
Let Cij   and Hij denote the index sets of net-clearing and net-hitting serves, respectively, for player
p in serve period i aimed within region j. The likelihood contribution for the serves from a given
(p, i, j) combination is
                                                                      
                   Lpij =      ϕ2 zpijk ; m
                                          e pij , Σpij ×          p
                          Y                              Y
                                                            Pr Cijk  =0
                             p                                          p
                          k∈Cij                                      k∈Hij
                                                                h                     iHijp
                                                                                    p 2
                                  ϕ2 zpijk ; m
                                             e pij , Σpij             p     p
                           Y
                      =                                         × Φ αij ; m
                                                                          e x,ij , τx,ij        ,     (4.2)
                             p
                          k∈Cij


where Hijp = |Hij
               p
                  |, ϕ2 (· ; µ, Σ) denotes the bivariate Gaussian density, and Φ(· ; µ, σ 2 ) denotes the
univariate Gaussian CDF. The full likelihood is the product of these contributions over all (p, i, j):
                                                       8 Y
                                                         2 Y
                                                           4
                                                                          Lpij .
                                                       Y
                                               L =
                                                       p=1 i=1 j=1


4.2     Prior Specification
We estimate all model parameters in a Bayesian framework. With the exception of the location
parameters m,e we use hierarchical priors to share information across players, serve periods, or
target regions.

4.2.1    Location (m)
                   e
Since the players were instructed to aim at their stated targets, we center each realized center prior
at its corresponding stated target mpj , using an isotropic bivariate Gaussian distribution with global
scale σµ :
                                          me pij ∼ N2 (mpj , σµ2 I).

4.2.2    Scale (τ )
We expect that player-level characteristics are the main source of variation in execution-error
magnitude, with greater differences across players than across cells within a player. We therefore
shrink the cell-specific scales (τ pij ) toward player-level scales (τ p ):
                               p                                         p
                          log τx,ij ∼ N (log τxp , στ2 ),           log τy,ij ∼ N (log τyp , στ2 ).

We assign lognormal priors to the player-level scales such that the prior medians correspond to
1.5m and 1.0m in the horizontal and vertical directions, respectively:

            τxp ∼ LogNormal log(1.5), 0.752 ,       τyp ∼ LogNormal log(1.0), 0.52 .
                                                                                 


These values were chosen to reflect plausible magnitudes of serve execution error, with greater
expected spread in the serve depths (x) than laterally (y).




                                                                8

4.2.3    Correlation (ρ)
The orientation of the error ellipse is primarily governed by the angle between the impact location
and the target. We therefore shrink ρpij toward a region-level correlation. We model these on the
Fisher-z scale, which maps the constrained interval (-1,1) to the real line, permitting a Gaussian
hierarchical specification:
                                  p
                                 ζij ∼ N (ζj , σζ2 ), ζj ∼ N (0, 0.52 ),
       p
where ζij := atanh(ρpij ) and ζj := atanh(ρj ).

4.2.4    Censoring (α)
Net clearance depends on the arc of the serve, which is largely determined by its spin and speed.
These features differ systematically by serve period because players typically hit flatter, faster
first serves and use more topspin on second serves. We therefore shrink the cell-specific censoring
parameters toward period-level means:
                                 p
                                αij ∼ N (αi , σα2 ) truncated to (0, apij ),

where the upper bound apij is the minimum observed bounce depth (x-value) among player p’s serves
in period i and region j. This reflects that the censoring threshold cannot exceed the shallowest
serve actually observed. The lower bound of 0 ensures that the threshold lies beyond the net. We
assign the period-level parameters αi an informative prior,

                                             αi ∼ N (4, 12 ),

reflecting prior knowledge that the minimum landing depth for serves clearing the net is around 4
meters beyond the net [Brody et al., 2004].
    Finally, we use weakly informative exponential priors for all global scale parameters:

                                   σµ , σα , στ , σζ ∼ Exponential(5).

4.3     Model Validation and Fit
We tested the model described above against several alternative hierarchical structures using cross-
validation. Our baseline was a nonhierarchical model in which each cell-level parameter was assigned
an independent prior. Hierarchical pooling substantially improved predictive performance, which
was expected given the relatively small number of serve attempts within each player–period–region
combination (see Table C.1 in Appendix C). Pooling the execution-error scale parameters produced
the largest gain in out-of-sample predictive performance. Full details of the cross-validation study
are provided in Appendix A.
    We fit the model via MCMC in Stan [Carpenter et al., 2017]. We ran four parallel chains
with 24,500 iterations each, discarding the first 2,500 iterations of each chain as warmup. We set
the chain length using the Raftery–Lewis diagnostic [Raftery and Lewis, 1992], which assesses the
precision of posterior quantiles rather than the posterior mean. We applied this criterion to the
0.025 and 0.975 quantiles, requiring sufficient Monte Carlo precision that, with 95% probability,
the estimated mass in each corresponding tail was within 0.005 of the nominal value of 0.025.
Convergence diagnostics indicated stable sampling, with the Gelman–Rubin diagnostic R̂ < 1.001
for all parameters and both bulk and tail effective sample sizes exceeding 12,000 for all parameters.
Figure 4 illustrates the fit for Player 2.


                                                     9

                              1st Serve                             2nd Serve
                                                                                                   Symbol
               6
                                                                                                    Observed

                                                                                                    Censored
               3
                                                                                                    Stated target
 y (meters)




               0
                                                                                                Target Region

                                                                                                    Deuce Wide

              −3                                                                                    Deuce T

                                                                                                    Ad T


              −6                                                                                    Ad Wide
                    0     3        6      9    12     0         3       6       9       12
                                              x (meters)

Figure 4: The fitted serve execution model for Player 2. Shaded regions are 90% contours of the fitted
execution distribution N2 (me pij , Σpij ), evaluated at posterior means. The hatched part of each contour shows
                                                                                         p
the portion of the distribution below the posterior mean of the censoring threshold αij    .

    We assessed the model fit through posterior predictive checks on the frequency of net (censored)
serves and the distribution of serve landing locations. To assess the model’s fit of net serve fre-
quency for each player-period-region combination, we computed 95% posterior predictive intervals
for the number of censored serves conditional on the total number of serve attempts in that cell.
The observed counts were consistent with these intervals in all cases, as shown in Figure C.3 in
Appendix C.
    To assess the model’s fit to observed serve locations, for each uncensored serve we generated
a corresponding serve from its posterior predictive distribution using that serve’s player, period,
and region parameters. Within each period–region combination, we then compared a range of
quantiles of the simulated and observed landing locations in both the x (depth) and y (lateral)
dimensions. We repeated this procedure 1,000 times to obtain posterior predictive intervals for
each model-implied quantile. The resulting quantile-quantile plots are shown in Figure C.4 in
Appendix C.
    In general, the observed quantiles fall within the model-implied 95% intervals. The lateral
dimension is well fit, with the exception of a minor departure from the Gaussian model for Ad
Wide second serves. For second serves in the depth dimension, the observed quantiles tend to
lie below the model-implied quantiles beyond the first quartile. This pattern suggests mild right
skewness in serve depth that the Gaussian model cannot capture for these serves.

4.4                Interpolation
Solving the optimal aiming problem (Section 6) requires estimates of the serve execution distri-
butions not only at the stated targets m, but at all candidate aiming locations considered in the
optimization. We obtain these by linearly interpolating each player’s covariance and censoring pa-
rameters between their T and Wide realized centers according to the angular position of the aiming
location. We carry out this interpolation separately for each player, serve period, service court but
we suppress these indices below for readability.
    Let a denote an arbitrary aiming location whose polar angle (measured from the serve impact
location) lies between those of the player’s T and Wide realized centers for either a Deuce or Ad


                                                           10

court serve. We linearly interpolate the covariance parameters (τx , τy , and ρ) and the censoring
parameter (α) via:

                     τx (a) = (1 − w) τx,T + w τx,W ,             τy (a) = (1 − w) τy,T + w τy,W ,
                      ρ(a) = (1 − w) ρT + w ρW ,                  α(a) = (1 − w) αT + w αW ,

where w ∈ [0, 1] represents the relative angular position of a between the player’s T and Wide
realized centers (m
                  e T and m
                          e W ), and the subscripts T and W denote the corresponding indices for
the player’s T and Wide distributions, respectively. Specifically,

                                                      θ(a) − θ(me T)
                                               w=                     ,
                                                       e W ) − θ(m
                                                     θ(m         e T)

where θ(a) := atan2(ay − y0 , ax − x0 ) and where (x0 , y0 ) denotes the serve impact location, which
we approximate by the center of the server’s baseline. If a lies outside the angular range spanned
by the realized centers, we assign it the serve execution covariance parameters of the nearest target
(Wide or T). Figure C.5 in Appendix C illustrates how the resulting execution-error ellipse morphs
as the aiming location sweeps from the T anchor to the Wide anchor for a Deuce court serve.


5        The Tennis Serve as a Markov Decision Process
We now model a point in tennis as a two-period Markov decision process (MDP) in order to solve
for optimal aiming locations. For notational simplicity, we suppress player indexing throughout
this section.
    An MDP is defined by a five-component tuple ⟨S, A, r, p, γ⟩, consisting of a state space S, action
space A, reward function r, transition function p, and discount factor γ ∈ [0, 1], governing how the
values of future rewards diminish over time. The objective of the decision maker is to identify a
policy π : S → A that maximizes the expected total discounted reward over the horizon T :
                                           " T                   #
                                             X
                                   max Eπ       γ t−1 r(St , At ) ,
                                            π∈Π
                                                       t=1

where St ∈ S and At ∈ A are the state and action at time t, respectively.
    In order to treat the tennis serve as an MDP rather than a two-player game, we hold the
returner’s positioning fixed and absorb it into the reward function. In our application, T = 2,
corresponding to the first- and second-serve periods of a point. The serve period is the only
quantity that evolves within a point, so it is our sole state variable. We denote the state space
as S = {first serve, second serve}, with states indexed by i ∈ {1, 2}. Features of a point that
influence the serving decision but remain fixed within an episode are conditioned on rather than
modeled as state variables (e.g., identity of the returner or the court surface). We collect these in a
context vector x, which in our experiment is simply the service court, Deuce or Ad, since all other
contextual features were held fixed by design.
    The only possible state transition is from the first-serve state to the second, which occurs if and
only if the first serve is a fault.6 The transition dynamics are therefore entirely determined by the
execution error model described in Section 4. Also, since winning a point on the second serve is
just as valuable as winning on the first, we set γ = 1. The remaining components of the MDP are
described below.
    6
        Because a let serve leaves the state of the point unchanged, we do not model it as a separate outcome.


                                                             11

5.1    Actions
The decision variables in our formulation of the MDP are the spatial aiming locations of the first-
and second-serve, which we denote by ai ∈ A for serve period i ∈ {1, 2}. The corresponding action
space is A = R2 .
    While the action space is unrestricted in R2 , the Wide and T strategies correspond to distinct
regions of the court, and it will be useful to explicitly define them. We draw two rays from the
approximate serve impact location (the center of the server’s baseline) through points located 0.5
meters laterally to either side of the approximate returner position.7 Beyond the net, these rays
define three regions: the wedge between them is the Body region, while locations on the outward
side of the Wide ray and the inward side of the T ray form the Wide and T regions, which we denote
by AW (x) and AT (x), respectively. We write BDeuce and BAd for the Deuce and Ad service boxes,
respectively, and more generally B(x) for the service box corresponding to context x. Figure C.6 in
Appendix C illustrates the intersections of the strategy regions AW (x) and AT (x) with the service
boxes B(x).
    We note that while we only varied the aim location in the experiment, other variables could be
treated as decision variables as well, including serve speed and spin. Optimizing with respect to
these variables is a promising direction of future work.

5.2    Rewards
The full reward structure in tennis is hierarchical, governing progression through points, games,
sets, and matches. To simplify the analysis, we restrict attention to a single point episode. We
define Ri = 1 if the server wins the point during serve period i, Ri = −1 if the server loses the
point during serve period i, and Ri = 0 otherwise. For the first serve, R1 = 0 corresponds to a
fault; for the second serve, R2 = 0 corresponds to a point that was already decided on the first
serve (i.e., no fault on first serve). Since the point is decided in exactly one serve period, the total
reward R1 + R2 ∈ {−1, 1} encodes the point outcome.

5.3    The Optimal Aiming Problem
Figure 5 provides a graphical summary of the MDP. The process begins in the 1st serve state,
where the server selects aiming location a1 ∈ A. On the second serve, the server selects a (possibly
different) aiming location a2 ∈ A. In either period, the serve may result in an observed bounce
location or a fault. A fault on the second serve results in an immediate loss of the point. In either
period, conditional on the serve landing in play, the ensuing rally ends with the server winning or
losing the point with probabilities Pr(Ri = 1 | x, zi ) and Pr(Ri = −1 | x, zi ), respectively.
    Given this structure, the basic formulation of the serving decision is the problem of choosing
targets on first and second serve to maximize expected total reward over the episode:

                                        max        E[R1 + R2 | x, a1 , a2 ].                              (5.1)
                                       a1 ,a2 ∈A

This formulation prescribes a single aiming location per serve period. However, as discussed in
Section 1, effective serving requires mixing between the Wide and T strategies. A server therefore
needs a target for whichever strategy they choose on a given point, not only for the strategy
that is better on average. We therefore take as our object of interest not the maximizer of the
expected-reward surface but its modes.
   7
    Returner locations were not recorded in our experiment. Instead, we approximated these locations using model
output from Kovalchik et al. [2020].


                                                         12

                             1st Period                                                 2nd Period


                                                                             R1 = 0
                              1st serve                                                     2nd serve

                                              C1 = 0



                                 a1                                                            a2
                                                                                                              C2 = 0
                                           z1 ∈
                                              / B(x)



                                 Z1                                                            Z2       z2 ∈
                                                                                                           / B(x)


                                                                                                                 Lose
                                                                                                                 point

                                Rally                                                         Rally
       Pr(R1 = 1 | x, z1 )                Pr(R1 = −1 | x, z1 )        Pr(R2 = 1 | x, z2 )                Pr(R2 = −1 | x, z2 )


            Win                                   Lose                     Win                                   Lose
            point                                 point                    point                                 point


Figure 5: Illustration of a tennis point as a two-period MDP. Square nodes represent serve states (first and
second serve). Unfilled circular nodes represent the server’s aiming locations and realized bounce locations.
Filled circular nodes represent stochastic events (rallies), and diamond nodes represent terminal outcomes.
Net faults (labeled Ci = 0) result in censoring of the bounce location.


    Let Qi denote the value of the point from the start of serve period i as a function of the aiming
location ai in that period. Specifically,

                              Q2 (a2 | x) := E[R2 | x, a2 , R1 = 0],                                                            (5.2)
                       Q1 (a1 | x, a2 ) := E[R1 + R2 | x, a1 , a2 ]
                                            = E[R1 | x, a1 ] + Pr(R1 = 0 | x, a1 ) Q2 (a2 | x),                                 (5.3)

The second equality in (5.3) relies on the fact that R2 = 0 unless the first serve is a fault, and
our assumption that execution error in one period does not depend on the aiming decision on the
other period. Consequently, a2 enters Q1 only through Q2 (a2 | x), allowing (5.1) to be solved by
backward induction.
   Next, for an arbitrary function h : A → R, let

          M(h) := a ∈ A : ∃ ε > 0 such that h(a) > h(a′ ) whenever 0 < ∥a′ − a∥ < ε
                   
                                                                                              (5.4)

denote the set of strict local maxima, or modes, of h. We can then define the optimal target for
strategy s ∈ {W, T} as the mode of the objective Qi within that strategy’s region:

                                 m∗2 (s | x) := M Q2 (· | x) ∩ As (x),
                                                             
                                                                                           (5.5)
                               ∗                                     s
                                                                 
                             m1 (s | x, a2 ) := M Q1 (· | x, a2 ) ∩ A (x).                 (5.6)


                                                                 13

6     Solving the Optimal Aiming Problem
Solving for the modes given by (5.5) and (5.6) requires estimates of two quantities: the serve
execution distribution, and the value of a serve given its landing location. Writing the objectives
(i.e., (5.2) and (5.3)) as integrals over the bounce location z makes this dependence clear:
                                            ZZ
                             Q2 (a2 | x) =       f2 (z | x, a2 ) V2 (z | x, a2 ) dz,          (6.1)
                                              R2
                                            ZZ
                         Q1 (a1 | x, a2 ) =      f1 (z | x, a1 ) V1 (z | x, a1 , a2 ) dz,     (6.2)
                                                R2

where fi is the execution error density of Section 4, and Vi is the value of a serve landing at z on
the ith serve, which depends on whether the serve is in play or faults. Specifically,
                                    (
                                     2 Pr(R2 = 1 | x, z) − 1, z ∈ B(x) ∩ zx > α2 (a2 ),
                  V2 (z | x, a2 ) =                                                             (6.3)
                                     −1,                      otherwise,
                                       (
                                        2 Pr(R1 = 1 | x, z) − 1,   z ∈ B(x) ∩ zx > α1 (a1 ),
              V1 (z | x, a1 , a2 ) =                                                               (6.4)
                                        Q2 (a2 | x),               otherwise.

A serve is in play only if it clears the net and lands in the service box, which is reflected in the
first case of both (6.3) and (6.4) above (recall that αi (ai ) is the interpolated censoring threshold
defined in Section 4.4). A fault on second serve is worth −1. A fault on first serve advances play
to the second period, so it is worth the second serve objective itself, Q2 (a2 | x).
     While fi is estimated by the execution model of Section 4, our experiment cannot inform
Pr(Ri = 1 | x, z), since the athletes did not play out the points they served. We describe how we
estimate these win probabilities next.

6.1   Estimating Point-Win Probability
Using ball-tracking data from multiple Australian Opens, Kovalchik et al. [2020] developed a gener-
ative model for the spatial trajectories of shots in a tennis rally, along with corresponding shot-level
win probabilities. These models estimate the probability that an individual shot ends the point,
but they can be used recursively to estimate the overall probability that the server wins the point
conditional on a serve landing at location z. Following Chan et al. [2022], we approximate these
point-level win probabilities via Monte Carlo simulation of rallies, conditioning on each player’s
average first- and second-serve speeds. The procedure is explained in greater detail in Appendix B.
The resulting surfaces for Player 2 are shown in Figure 6.
    We acknowledge that this outcome model was estimated from professionals rather than college
athletes. In the absence of collegiate tracking data, however, it provides a principled, data-driven
approximation to the underlying reward surface. Since the framework is modular, if collegiate ball-
tracking data were available, the corresponding player-specific surfaces could be estimated directly
and substituted without otherwise modifying our method.
    Figure 6 also depicts the portion of the service box that is censored by the net for each period-
region combination. Diagonal gray strokes indicate the net-censored areas, defined using the pos-
                  p                                             p
terior mean of αij  for Player 2. The full posterior of each αij   is shown by a miniature density plot
centered within each region. Note that the net-contact threshold is shallower on second serve than
on first serve in each region for Player 2. The same pattern holds across players. Averaged over
                        p
players and regions, αij   sits 0.67 meters closer to the net on second serve, and it is shallower in

                                                       14

                             1st Serve                                          2nd Serve
              6


                                                                                                          Overall Point Win
                                                                                                           Probability | Z
                                                                                                                    1.0
              3

                                                                                                                   0.9
y (meters)




                                                                                                                   0.8
              0



                                                                                                                   0.7


             −3
                                                                                                                   0.6



                                                                                                                   0.5

             −6
                  0     3        6       9             12     0           3            6    9       12
                                                      x (meters)


Figure 6: Estimated win probability surfaces for Player 2, conditioned on his average first- and second-
                                                                                                       p
serve speeds. Gray-lined regions indicate the net-censored areas, defined using the posterior mean of αij for
                                                                              p
Player 2. The shaded density within each region shows the full posterior of αij .


31 of the 32 player-region combinations. This is expected, since second serves are generally slower
and carry heavier topspin than first serves.

6.2               Estimating the Objective Surfaces
To estimate the objective surfaces Qi (ai | x), we substitute posterior draws of the execution error
parameters to the execution error densities fi (z | x, ai ) and the fixed point-win probabilities Pr(Ri =
1 | x, z) described above into (6.1) and (6.2). We then approximate the integrals numerically on a
0.1 meter grid over the relevant service court, evaluating Vi as defined in (6.3) and (6.4), with all
remaining probability mass assigned the corresponding fault value. This fault value is −1 on second
serve. On first serve it is the continuation value Q2 (a2 | x), which depends on the second-serve
policy a2 . We assume the server selects the best available second-serve target, that is
                                             a∗2 :=     arg max         Q2 (a2 | x),                                (6.5)
                                                      a2 ∈M(Q2 (·|x))

and substitute Q2 (a∗2 | x) for the first-serve fault value in (6.4).
    Figure 7 shows these estimated surfaces for Player 2, based on the posterior means of            the
                                                                                                  ∗
              model. The figure also displays 1000 posterior draws of M Q1 (· | x, a2 ) and
serve execution
M Q2 (· | x) , the modes of the corresponding objectives for Player 2. These dots represent our
uncertainty about Player 2’s optimal aiming locations for each strategy. Equivalent plots for all
players are shown in Figures C.7 and C.8 in Appendix C.
    To approximate the posteriors of the first- and second-serve within-strategy optimal targets for
a given strategy s (i.e., m∗1 (s | x, a∗2 ) and m∗2 (s | x) from (5.5) and (5.6)), we simply subset the
posterior draws of M Q1 (· | x, a∗2 ) and M Q2 (· | x) to those in As (x). We write m        b ∗ij for the
                                                              
                    ∗
point estimate of mij , taken as the mean of the posterior draws of the mode that falls within region
j on serve period i.8
     With the second-serve strategy fixed at a∗2 , the solutions to (5.5) and (5.6) form a family indexed by serve period
              8

i ∈ {1, 2} and region j ∈ {1, 2, 3, 4}, corresponding respectively to Deuce Wide, Deuce T, Ad T, and Ad Wide.


                                                                   15

                            1st Serve                                    2nd Serve                                          1st Serve                                    2nd Serve

              4                                                                                                 0


              3                                                                                                −1
 y (meters)




                                                                                                  y (meters)
              2                                                                                                −2


              1                                                                                                −3


              0                                                                                                −4


                  3     4       5       6        7         3         4          5    6   7                          3   4       5       6        7         3         4          5    6   7
                                               x (meters)                                                                                      x (meters)

                                    ^                                                                                               ^
                                    Qi (Expected aiming value)                                                                      Qi (Expected aiming value)

                                −1.0    −0.5         0.0       0.5        1.0                                                   −1.0    −0.5         0.0       0.5        1.0



                                    (a) Deuce court.                                                                                (b) Ad court.

Figure 7: Estimated objective functions Q1 (a1 | x, a∗2 ) and Q2 (a2 | x) for Player 2. Black dots denote
posterior draws of the corresponding modes, M Q1 (· | x, a∗2 ) and M Q2 (· | x) , for 1000 draws. Dashed
                                                                                 

gray lines separate the Wide, Body, and T regions.


6.3               Properties of the Estimated Optima
6.3.1                 Mode existence
Two modes, one in the Wide region and one in the T region,     do not arise for every posterior draw
of the mode sets M Q1 (· | x, a∗2 ) and M Q2 (· | x) . Where a region contains no mode, the
                                                         

objective climbs out of it toward the other strategy, so no aim within that region is locally optimal.
Table C.2 in Appendix C reports the proportion of posterior draws in which a mode existed for
each player-period-region combination.
    On first serves, a mode is present in nearly every posterior draw for the Deuce Wide, Ad Wide,
and Ad T regions, with no player’s proportion falling below 0.97. A mode in the first-serve Deuce T
region is similarly prevalent, but is less common for Player 1 (9%) and Player 7 (83%). On second
serves, the absence of a mode becomes more common, particularly in the T regions. For example,
six of the eight players were more likely to have no mode than to have one in the Deuce T region,
and Player 6 had a mode in only 2% of posterior draws.

6.3.2                 Relative value of Wide and T optima
The mode existence results suggest that the Wide and T modes may not be equally valuable in all
cases. To examine this, Table C.3 in Appendix C reports the value of the objective at each strategy’s
mode, Qi (m∗i (s | x) | x) for s ∈ {W, T }, along with their difference (Wide − T), averaged over
draws in which both modes exist. A positive difference indicates that the Wide strategy has greater
value.
     On the Deuce court, the Wide mode is more valuable than the T mode for every player on both
first and second serves. The average difference is 0.13 on first serves and 0.03 on second serves.
On the Ad court, the average difference is 0.03 on first serves, with the T mode more valuable for
one player. On second serves, the average difference is approximately zero, with the T mode more
valuable for four of the eight players.


                                                                                             16

    These results help explain why we find fewer modes in the T region than in the Wide region.
When the Wide strategy is sufficiently more valuable, the T region may no longer contain a distinct
local mode. However, as discussed previously, both strategies remain strategically relevant even
when one is weaker, since the value of serving Wide depends on the returner also needing to defend
the T serve, and vice versa. The difference between the values of Qi at m∗i (W | x) and m∗i (T | x)
therefore has implications for how a server should mix between the two strategies, which is beyond
the scope of this paper.

6.3.3    Optima can exist outside the service box
Because of serve execution error, the service-box boundary does not create a discontinuity in the
aiming objective surface (see Figure 7). On second serve, Q2 decays smoothly toward −1, the value
of a double fault, as the aiming location moves outside the service box. On first serve, Q1 instead
decays toward the continuation value of the second serve, Q2 (a∗2 | x).
    This smoothness creates a rare but interesting phenomenon on first serve. The optimal tar-
get can fall outside the service box. Depending on the serve execution parameters and the win-
probability surfaces, the continuation value can exceed the value of a poorly placed first serve by
enough to pull the optimal target across the service-box boundary. In our posterior samples, this
occurs exclusively in the Deuce T region on first serve. The optimal target crosses the center service
line in 3.3% of draws for Player 6, 2.5% for Player 5, and 1.8% for Player 4. These effects are visible
in the posterior draws of M Q1 (· | x, a∗2 ) for these players in Figure C.7 of Appendix C.

6.3.4    Second-serve optima are more conservative
Without exception, the estimated second-serve modes lie further inside the service box from the
relevant fault line (the singles sideline for the Wide strategy and the center service line for the
T strategy) than the corresponding first-serve modes. Table 1 reports the distance from each
estimated mode to the relevant boundary, averaged across the eight players.

         Serve period       Deuce Wide             Deuce T               Ad T              Ad Wide
         First             0.52 (0.41, 0.72)   0.60 (0.40, 1.09)   0.69 (0.57, 0.93)   0.54 (0.44, 0.73)
         Second            0.98 (0.82, 1.15)   1.26 (0.99, 1.44)   1.14 (0.98, 1.36)   0.99 (0.83, 1.18)

Table 1: Average distance in meters from the strategy’s estimated mode m b ∗i (s | x) to the relevant lateral fault
line: the singles sideline for the Wide strategy and the center service line for the T strategy. Parentheses
give the range across the eight players. Larger values indicate a more conservative target.

   Across all four regions, the second-serve target lies about twice as far inside the relevant bound-
ary as the first-serve target. This pattern is consistent with Gerchak and Kilgour [2017], who show
theoretically that the second serve should have a strictly lower fault probability than the first serve
and therefore be more conservative.


7    Comparing Stated, Realized, and Optimal Targets
With posterior distributions for both the realized centers (Section 4) and the optimal aiming lo-
cations (Section 6), we can compare all three pairings of the stated targets (mij ), realized centers
 e ij ), and optimal targets (m∗ij ). Figure 8 depicts these comparisons for Player 2 in the context of
(m
the uncertainty on both m e ij and m∗ij . The following subsections examine each comparison in turn.

                                                        17

                                        1st Serve                        2nd Serve

                                4




                                2

                                                                                                Stated target mij
                                                                                                                  ~
                                                                                                Posterior mean of m ij
                                                                                                Posterior mean of m*ij
                  y (meters)




                                0
                                                                                           Region
                                                                                                Deuce Wide
                                                                                                Deuce T
                                                                                                Ad T
                                                                                                Ad Wide
                               −2




                               −4

                                    4     5         6   7            4     5     6   7
                                                        x (meters)

Figure 8: Depiction of the three aim comparisons for Player 2 on first serves (left panel) and second serves
(right panel). Lightly shaded regions show the 95% highest-density region (HDR) of the posterior of m   e ij ;
darker shaded regions show the 95% HDR of the posterior of m∗ij .


7.1      Stated–Realized Gap
The stated–realized gap is the difference between where a player said they were aiming (mij ) and
where their serves actually centered (m    e ij ). In Figure 8, these gaps are the edges joining the
Xs to filled circles. In all eight of Player 2’s region–period combinations, the estimated realized
center of his serves lies inward of his stated target, that is, farther from the strategy’s lateral fault
line (the singles sideline for Wide serves and the center service line for T serves). In six of the
combinations, the stated target falls outside the 95% highest-density region of m   e ij , indicating that
the displacement is credibly nonzero.
    This pattern is not unique to Player 2. Figure 9 shows the stated–realized gap for all player–
period–region combinations in the Deuce court. The Ad-court comparisons are shown in Figure C.9
in Appendix C. In 56 of the 64 player–period–region combinations (88%) the realized center hedges
inward (i.e., away from the relevant strategy’s lateral boundary) from the stated target.9 Of these
56, the stated target falls outside the 95% highest-density region of the posterior of m  e ij in 32 (57%).
The inward hedge is larger on second serve in the Deuce T, Ad T, and Ad Wide regions (in the Deuce
Wide region it is the same in both periods). Averaging over the inward-hedged combinations, the
mean lateral displacement grows from 0.37 meters on first serve (29 combinations) to 0.56 meters
on second (27 combinations). This is notable given that players uniformly stated their aiming
locations would not change between serve periods.
   9
       The counts we reference throughout this section are totaled over both service courts and are hence out of 64.


                                                               18

                                  1st serve                   2nd serve



                                                                                    Deuce
                                                                                    Wide          Stated target

                      0.5 m                                                                       Realized center

                                                                                                  Gap credibly
                                                                                                  nonzero (95% HDR)
                                                                                                  Gap not credibly
                                                                                    Deuce         nonzero
                                                                                      T




            Player    1       2         3      4       5         6     7       8



Figure 9: Stated–realized gap for all eight players on the Deuce court, shown in court space. For each player,
a segment joins the stated target mij (X) to the posterior mean of the realized serve-distribution center me ij
(filled circle). Solid segments mark gaps that are credibly nonzero at the 95% level, meaning the stated target
lies outside the 95% highest-density region of the posterior of m
                                                                e ij ; dashed segments mark those that are not.
The test is on the two-dimensional displacement.

    Players’ realized aims were also systematically shallower than their stated targets. In 51 of 64
combinations (80%), the posterior mean of the realized center lies closer to the net than the stated
target (i.e., m
              e x < mx ). The shallowness is concentrated in the T regions, where 31 of the 32 T
combinations are shallower, by an average of 0.59 meters, versus 20 of the 32 Wide combinations
by an average of 0.46 meters. Unlike the lateral hedge, the depth bias does not grow between
serve periods, averaging 0.54 meters on first serve and 0.54 meters on second, over the 26 and 25
shallower combinations, respectively.
    We note that in both the case of the shallowness gap and the conservative lateral gap, our
estimates are conservative due to our choice of priors on the location means of serve execution
model. Recall that we centered the prior for each realized center m    e ij at the stated target mij ,
which shrinks the estimated realized center toward the stated target and thus biases against finding
a stated–realized gap. The systematic gaps we recover therefore emerge despite a prior that pulls
toward zero gap.
    One possible explanation for this phenomenon is impression management, which refers to the
conscious or subconscious process in which people attempt to influence the other’s perceptions by
regulating and controlling information in social interaction [Sanaria, 2016, Goffman et al., 1978].10
In our study, players selected their targets in the presence of an assistant coach and, in some
cases, one or two of their teammates. It is plausible that they set more ambitious targets (perhaps
subconsciously) to influence their coach’s and peers’ perceptions of them.

7.2      Stated–Optimal Gap
The stated–optimal gap is the displacement between a player’s stated target mij and their optimal
target m∗ij , shown by the edges joining Xs to asterisks in Figure 8. Figure 10 compares all players’
stated targets to their estimated optimal targets for Deuce court. Ad-court comparisons are shown
in Figure C.10 in Appendix C.

  10
       for empirical examples of this effect, see Ferris and Porac [1984] and Brandts et al. [2021].


                                                            19

                                  1st serve            2nd serve




                                                                          Deuce
                                                                          Wide

                                                                                      Stated target

                      0.5 m                                                           Optimal target

                                                                                       Gap credibly
                                                                                       nonzero (95% HDR)
                                                                                       Gap not credibly
                                                                                       nonzero

                                                                          Deuce
                                                                            T




         Player   1           2         3     4   5        6   7      8



Figure 10: Stated–optimal gap for all eight players on the Deuce court. Segments join each stated target
mij (X) to the estimated optimal aiming location m∗ij (asterisk), and are solid where the stated target lies
outside the 95% highest-density region of the posterior of m∗ij over draws with an interior optimum, dashed
otherwise.

    The estimated optima lie inward (more conservative) of the stated targets in 61 of the 64
player–period–region combinations, 56 of which fall outside the 95% highest-density region of the
posterior of m∗ij . The gap widens sharply between serve periods. Averaging over the combinations
whose optimum lies inward, the lateral displacement grows from 0.40 meters on first serve (29
combinations) to 0.85 meters on second (32). On first serve this nearly matches the realized inward
hedge of 0.37 meters, but on second serve it is well beyond the realized hedge of 0.56 meters.
    The optima are also shallower than the stated targets in 52 of the 64 combinations (81%).
As with the stated–realized gap, the shallowness concentrates in the T regions, where all 32 T
combinations are shallower, by an average of 0.86 meters. For Wide combinations, 20 of the 32
are shallower, by an average of 0.48 meters. In this case, the depth gap does grow between serve
periods, from 0.52 meters on first serve to 0.91 meters on second.
    Both the stated–realized and stated–optimal gaps therefore point in the same direction: players’
stated targets are more aggressive than their realized serve centers and, to an even greater extent,
their estimated optimal locations. Both gaps are largest on second serves, where the realized centers
lie an average of 0.56 meters inward of the stated targets and the estimated optima lie 0.85 meters
inward.

7.3    Realized–Optimal Gap
The realized–optimal gap is the displacement between the center of a player’s realized serve distri-
bution (m e ij ) and their estimated optimal aiming location (m∗ij ), shown by the edges joining filled
circles to asterisks in Figure 8. Figure 11 shows these comparisons for all players’ Deuce court
regions. The corresponding Ad-court comparisons are shown in Figure C.11 in Appendix C.

                                                      20

                                1st serve                  2nd serve




                                                                               Deuce
                                                                               Wide
                                                                                             Realized center

                    0.5 m                                                                    Optimal target

                                                                                             Gap credibly
                                                                                             nonzero (95% HDR)
                                                                                             Gap not credibly
                                                                                             nonzero
                                                                               Deuce
                                                                                 T




         Player    1        2         3     4      5         6     7       8



Figure 11: Realized–optimal gap for all eight players on the Deuce court. Segments join each realized center
me ij (filled circle) to the estimated optimal aiming location m∗ij (asterisk). A segment is solid where the origin
falls outside the 95% highest-density region of the posterior of the draw-paired displacement m∗ij − m e ij , dashed
otherwise.

    The realized–optimal displacements are smaller than the other gaps on average. The optimum
lies inward of the realized center in 44 of the 64 player–period–region combinations, but the dis-
placement is credibly nonzero in only 17 of 64. Because both endpoints of this comparison are
estimated, credibility is assessed on the displacement itself: pairing m∗ij and me ij by posterior draw,
we form the posterior of m∗ij − me ij and test whether the origin falls outside its 95% highest-density
region.
    Together, these results indicate that although players’ stated targets were credibly more ag-
gressive than optimal in most cells, their realized aiming behavior is not credibly different from
optimal in the large majority of cells. This may partly reflect differences between explicit and
implicit decision-making [Keysers et al., 2008, Raab, 2003, Engel and Singer, 2008]. Experienced
players may rely on intuitive, implicitly learned processes when selecting targets during play, and
these processes may be imperfectly captured when players are asked to explicitly report an intended
aim location. In the serving task, those familiar processes may have shifted their realized serve
distributions toward more conservative and more optimal locations.


8     Conclusion
This paper set out to answer a deceptively simple question—where should a tennis player aim
their serve?—and, in doing so, to assess how well players’ beliefs and behavior align with what is
optimal for them. Using experimental data with known intended targets, we estimated each player’s
execution error, embedded the serving decision in a two-period MDP, and solved for player-specific
optimal aiming locations while propagating posterior uncertainty throughout.
    We found that players’ stated targets were systematically more aggressive than optimal, but
that their realized serve centers tended to lie inward of those targets, substantially narrowing the
gap with the estimated optima. Thus, players articulated aggressive targets that they did not fully
pursue, and their actual aiming behavior was much closer to optimal.


                                                        21

    A natural extension is to incorporate spatial targeting into a fuller game-theoretic model of
server–returner interaction, including optimal mixing across serve strategies. Such a model would
require spatial data on returner positioning. Finally, in ongoing work, we are applying these
methods to observational data from professional tennis players to test whether realized–optimal
gaps appear in professional match-play settings.


Acknowledgments
We thank the members of the BYU men’s tennis team for their participation and collaboration. We
are grateful to Evan Miller, Tyler Duke, Xela Marchant, and Spencer Young for their assistance with
data collection, and to Brett Pedersen, Chris Archibald, and Matt Heaton for helpful discussions
and comments on the analysis and manuscript.


References
Axel Anderson, Jeremy Rosen, John Rust, and Kin-Ping Wong. Disequilibrium play in tennis.
 Journal of Political Economy, 133(1):190–251, 2025.

Christopher Archibald and Delma Nieves-Rivera. Estimating agent skill in continuous action do-
 mains. Journal of Artificial Intelligence Research, 80:27–86, 2024.

Ethan Baron, Nathan Sandholtz, Devin Pleuler, and Timothy CY Chan. Miss it like messi: Ex-
  tracting value from off-target shots in soccer. Journal of Quantitative Analysis in Sports, 20(1):
  37–50, 2024.

Jordi Brandts, Sabrine El Baroudi, Stefanie J. Huber, and Christina Rott. Gender differences in
  private and public goal setting. Journal of Economic Behavior & Organization, 192:222–247,
  2021. doi: 10.1016/j.jebo.2021.09.012.

Howard Brody, Rod Cross, and Crawford Lindsey. The Physics and Technology of Tennis. USRSA,
  2004.

Bob Carpenter, Andrew Gelman, Matthew D Hoffman, Daniel Lee, Ben Goodrich, Michael Be-
  tancourt, Marcus Brubaker, Jiqiang Guo, Peter Li, and Allen Riddell. Stan: A probabilistic
  programming language. Journal of statistical software, 76:1–32, 2017.

TCY Chan, C Fernandes, and R Walker. No more throwing darts at the wall: developing fair
 handicaps for darts using a markov decision process. ., 2023.

Timothy CY Chan, Douglas S Fearing, Craig Fernandes, and Stephanie Kovalchik. A markov
  process approach to untangling intention versus execution in tennis. Journal of Quantitative
  Analysis in Sports, 18(2):127–145, 2022.

Jeffrey C. Ely, Romain Gauriot, and Lionel Page. Do agents maximise? risk taking on first and
  second serves in tennis. Journal of Economic Psychology, 63:135–142, 2017. doi: 10.1016/j.joep.
  2017.02.006.

Christoph Engel and Wolf Singer. Better than conscious?: decision making, the human mind, and
 implications for institutions. MIT Press, 2008.



                                                22

Gerald R. Ferris and Joseph F. Porac. Goal setting as impression management. The Journal of
 Psychology, 117(1):33–36, 1984. doi: 10.1080/00223980.1984.9923655.

Romain Gauriot, Lionel Page, and John Wooders. Expertise, gender, and equilibrium play. Quan-
  titative Economics, 14(3):981–1020, 2023.

S. L. George. Optimal strategy in tennis: A simple probabilistic model. Journal of the Royal
  Statistical Society: Series C (Applied Statistics), 22(1):97–104, 1973. doi: 10.2307/2346309.

Yigal Gerchak and D. Marc Kilgour. Serving strategy in tennis: Accuracy versus power. Mathe-
  matics Magazine, 90(3):188–196, 2017. doi: 10.4169/math.mag.90.3.188.

Erving Goffman et al. The presentation of self in everyday life. Harmondsworth London, 1978.

Martin B Haugh and Chun Wang. Play like the pros? solving the game of darts as a dynamic
 zero-sum game. INFORMS journal on computing, 34(5):2540–2551, 2022.

Martin B Haugh and Chun Wang. An empirical bayes approach for estimating skill models for
 professional darts players. Journal of Quantitative Analysis in Sports, 20(4):385–404, 2024.

Shih-Hsun Hsu, Chen-Ying Huang, and Cheng-Tao Tang. Minimax play at wimbledon: Comment.
  American Economic Review, 97(1):517–523, 2007.

Andrew H Hunter, Michael J Angilletta Jr, Theodore Pavlic, Glen Lichtwark, and Robbie S Wilson.
 Modeling the two-dimensional accuracy of soccer kicks. Journal of biomechanics, 72:159–166,
 2018.

Andrew H Hunter, Theodore P Pavlic, Michael J Angilletta, and Robbie S Wilson. Identifying
 the best strategy for soccer penalty success: A predictive model for optimising behavioural and
 biomechanical trade-offs. Journal of Biomechanics, 141:111208, 2022.

Christian Keysers, Robert Boyd, Jonathan Cohen, Merlin Donald, Werner Güth, Eric Johnson,
 Robert Kurzban, Lael J Schooler, Jonathan Schooler, Elizabeth Spelke, et al. Explicit and
 implicit strategies in decision making. 2008.

Franc J. G. M. Klaassen and Jan R. Magnus. The efficiency of top agents: An analysis through
  service strategy in tennis. Journal of Econometrics, 148(1):72–85, 2009. doi: 10.1016/j.jeconom.
  2008.09.036.

Stephanie Kovalchik, Martin Ingram, Kokum Weeratunga, and Cagatay Goncu. Space-time von
  cramm: Evaluating decision-making in tennis with variational generation of complete resolution
  arcs via mixture modeling. arXiv preprint arXiv:2005.12853, 2020.

Matt Ludwig, Ryan S. Brill, and Abraham J. Wyner. Separating intent from execution: A proba-
 bilistic approach to pitch location accuracy. arXiv preprint arXiv:2508.19184, 2025.

Sami Mecheri, François Rioult, Bruno Mantel, François Kauffmann, and Nicolas Benguigui. The
  serve impact in tennis: First large-scale study of big hawk-eye data. Statistical Analysis and
  Data Mining: The ASA Data Science Journal, 9(5):310–325, 2016.

William Melville. A game theoretical approach to optimal pitch sequencing. Master’s thesis,
 Brigham Young University, 2023.



                                               23

Thomas Miller and Christopher Archibald. Monte carlo skill estimation for darts. In 2021 IEEE
 symposium series on computational intelligence (SSCI), pages 1–8. IEEE, 2021.

Silvia Montagna, Vanessa Orani, and Raffaele Argiento. Bayesian isotonic logistic regression via
   constrained splines: an application to estimating the serve advantage in professional tennis.
   Statistical Methods & Applications, 30(2):573–604, 2021.

G Peter O’Donoghue and Emily Brown. The importance of service in grand slam singles tennis.
  International Journal of Performance Analysis in Sport, 8(3):70–78, 2008.

Markus Raab. Decision making in sports: Influence of complexity on implicit and explicit learning.
 International Journal of Sport and Exercise Psychology, 1(4):406–433, 2003.

Adrian E Raftery and Steven M Lewis. [practical markov chain monte carlo]: comment: one long
 run with diagnostics: implementation strategies for markov chain monte carlo. Statistical science,
 7(4):493–497, 1992.

Apurva D Sanaria. A conceptual framework for understanding the impression management strate-
 gies used by women in indian organizations. South Asian Journal of Human Resources Manage-
 ment, 3(1):25–39, 2016.

Ryan J Tibshirani, Andrew Price, and Jonathan Taylor. A statistician plays darts. Journal of the
  Royal Statistical Society: Series A (Statistics in Society), 174(1):213–226, 2011.

James Tobin. Estimation of relationships for limited dependent variables. Econometrica: journal
  of the Econometric Society, pages 24–36, 1958.

Julia Trommershauser, Laurence T. Maloney, and Michael S. Landy. Statistical decision theory
  and the selection of rapid, goal-directed movements. Journal of the Optical Society of America
  A, 20(7):1419–1433, 2003. doi: 10.1364/JOSAA.20.001419.

Mark Walker and John Wooders. Minimax play at wimbledon. American Economic Review, 91(5):
 1521–1538, 2001.




                                                24

A     Serve Execution Model Validation
To evaluate and select among alternative serve-execution models, we compared eight candidate
specifications using cross-validation. The candidates only differed in their hierarchical priors for
the scales τ pij , (Fisher-transformed) correlations ζij
                                                      p                              p
                                                         , and censoring thresholds αij . We did not vary
                                       p
the prior for the realized centers m e ij because each player’s serve center is naturally expected to lie
near the corresponding stated target, as reflected by the prior in Section 4.2.1. We describe the
eight candidate models below. Unless otherwise specified, each parameter retains the prior defined
in Section 4.2.

Baseline Model
The baseline model does not pool the scales, correlations, or censoring thresholds across cells.
Instead, it assigns an independent prior to each cell-specific parameter:
                                       p
                                            ∼ N log 1.5, 0.752 ,
                                                               
                                 log τx,ij                                                (A.1)
                                       p
                                            ∼ N log 1.0, 0.52 ,
                                                             
                                  log τy,ij
                                         p
                                            ∼ N 0, 0.52 ,
                                                       
                                       ζij                                                (A.2)
                                         p
                                            ∼ N 4, 12 on (0, apij ),
                                                     
                                       αij                                                (A.3)
       p
where ζij := atanh(ρpij ) and apij is the upper bound defined in Section 4.2.4.

Candidate Models
The remaining seven models replace one or more of the independent priors defined above with the
hierarchical priors in Table A.1.

                      Parameter      Anchor                 Hierarchical prior
                      τ pij          τ p (player)                p
                                                            log τx,ij ∼ N (log τxp , στ2 )
                                                                 p
                                                            log τy,ij ∼ N (log τyp , στ2 )
                       p                                     p
                      ζij            ζj (region)            ζij ∼ N (ζj , σζ2 )
                        p                                     p
                      αij            αi (serve period)      αij ∼ N (αi , σα2 )

                      Table A.1: Candidate hierarchical priors for τ pij , ζij
                                                                            p         p
                                                                               , and αij .

    When a hierarchical prior is applied, the anchor takes on the corresponding independent prior de-
fined in (A.1)-(A.3) (e.g., when the hierarchical prior is applied on the correlations, ζj ∼ N (0, 0.52 )).
                                p
We retain the truncation of αij    to (0, apij ) throughout. The remaining seven models represent all
possible combinations in which hierarchical pooling is applied to at least one of the three parameter
groups.

Cross-Validation Results
We evaluated the eight models by ten-fold cross-validation. Folds were stratified by player, serve
period, region, and censoring status, so that each fold held out a small number of serves from a
broad cross-section of cells. We used the same folds for all models and computed standard errors
from the per-serve differences in predictive performance. The upper bound apij was recomputed
from the training rows of each fold. Figure A.1 displays the results.

                                                      25

    τp + ζj + αi                                                                                   −1202.8


         τp + ζj                                                                                   −1203.4


        τp + αi                                                                                    −1208.0


             τp                                                                                    −1209.3


              ζj                                                                                   −1255.9


         ζj + αi                                                                                   −1256.1


    no pooling                                                                                     −1263.0


             αi                                                                                    −1264.1


                                  0.0                          0.1                         0.2
                             Gain in log predictive density per held−out serve, vs. no pooling

Figure A.1: Gain in log predictive density per held-out serve relative to the baseline for the eight candidate
models. Rows are labeled by which parameters receive hierarchical priors. Each point marks the mean gain
across the ten folds, the thick segment spans ±1 standard error of that mean, and the thin gray segment
denotes the range of fold-specific gains. The total log predictive density, summed over all held-out serves, is
shown at the right of each row.

    The four models that place a hierarchical prior on τ pij substantially improve on the baseline, the
gains ranging between 53.7 and 60.2 in cross-validated log predictive density (elpd). This places
them between 6.7 and 7.9 standard errors above 0 in paired per-serve differences. The gains from
                               p        p
adding hierarchical priors on ζij  and αij once the τ pij are pooled are much more modest. Specifically,
                 p               p
relative to the τ model, the τ + ζj + αi model gains 6.5 in elpd (standard error 4.9). We adopt
the τ p + ζj + αi model, which has the highest elpd of all the candidate models, while noting that
the four models that pool the scales are within noise.


B      Approximating the Reward Surface
To approximate Pr(Ri = 1 | x, zi ), we leverage model output from Kovalchik et al. [2020] to
recursively combine shot-level win probabilities as follows. Let wt (z | x) denote the probability
that the server wins the point on the tth shot of the rally, conditional on the rally reaching that
shot and on game context x (e.g., deuce/ad court, opponent handedness). Conditional on a serve
landing at z, the shot-level model provides an estimate of w1 (z | x), the probability of an immediate
winning outcome. With probability 1 − w1 (z | x) the rally continues. In that case, we condition
the trajectory generation model on the serve landing location and the implied player positions to
obtain the location of the next shot in the rally. At that new location we evaluate w2 (z | x), update
the player positions, and proceed recursively.




                                                      26

    The overall point-level win probability can then be computed as
                                                              
                                          X∞   t−1
                                               Y
                       p(Ri = 1 | x, z) =     (1 − wj (z | x)) wt (z | x).                                              (B.1)
                                                   t=1   j=1

We approximate this infinite sum via Monte Carlo simulation of shot sequences and truncate the
recursion once the continuation probability becomes negligible.


C     Additional Figures and Tables

                                 1st Serve                                                   2nd Serve
      Player D. Wide     D. T       Ad T      Ad Wide       Total      D. Wide D. T          Ad T Ad Wide       Total
      1        19 (5)   24 (1)      24 (4)     20 (3)       87 (13)      3 (1)       4 (1)   5 (0)    6 (1)     18 (3)
      2        17 (6)   16 (5)      14 (7)     19 (7)       66 (25)      6 (1)       7 (0)   5 (0)   13 (2)     31 (3)
      3         3 (0)    7 (1)      8 (1)      11 (4)        29 (6)      3 (0)       6 (0)   2 (0)    5 (0)     16 (0)
      4        12 (3)   12 (6)      16 (4)      9 (3)       49 (16)      6 (0)       6 (0)   5 (0)    9 (0)     26 (0)
      5        10 (3)   12 (2)      11 (2)     14 (1)        47 (8)      1 (0)       5 (1)   2 (0)    5 (2)     13 (3)
      6        12 (4)    7 (0)      10 (1)      6 (0)        35 (5)      4 (0)       5 (1)   1 (0)    5 (1)     15 (2)
      7         5 (1)   11 (3)      11 (4)      9 (2)       36 (10)      7 (1)       4 (0)   6 (0)    7 (4)     24 (5)
      8        13 (3)   15 (5)      14 (1)     10 (2)       52 (11)      4 (0)      10 (1)   6 (0)   3 (0)      23 (1)
      Total   91 (25) 104 (23) 108 (24)       98 (22)    401 (94)       34 (3)      47 (4) 32 (0)    53 (10)   166 (17)

Table C.1: Serve attempts by player, serve period, and target region. Each entry reports the total number of
attempts, including serves censored by net contact; the number of net-censored serves is shown in parentheses.
The bottom row reports column totals in the same format.



                                                Deuce                             Ad
                                       1st Serve     2nd Serve        1st Serve     2nd Serve
                           Player     Wide     T     Wide      T      Wide    T     Wide      T
                           1           1.00   0.09   0.71     0.30    1.00   0.97   0.58     0.47
                           2           1.00   1.00   0.93     0.82    1.00   1.00   1.00     0.80
                           3           1.00   0.99   0.84     0.46    1.00   1.00   0.90     0.46
                           4           1.00   0.97   0.98     0.11    1.00   1.00   0.96     0.66
                           5           1.00   0.96   0.95     0.17    1.00   1.00   0.81     0.81
                           6           1.00   0.98   1.00     0.02    1.00   1.00   0.97     0.59
                           7           1.00   0.83   0.65     0.49    0.98   0.99   0.43     0.89
                           8           1.00   1.00   0.99     0.55    1.00   1.00   0.96     0.89
                           Average 1.00 0.85 0.88 0.36 1.00 1.00 0.83 0.70

Table C.2: Proportion of the 1000 posterior draws of M Q1 (· | x, a∗2 ) and M Q2 (· | x) in which a mode
                                                                                          

existed within each strategy, stratified by player, service court, and serve period. The bottom row gives the
average across players.




                                                             27

                                       Deuce                                 Ad
                          1st Serve            2nd Serve        1st Serve           2nd Serve
              Player   Wide    T     Diff. Wide    T   Diff. Wide    T   Diff. Wide       T    Diff.
              1        0.20   0.10   0.10 -0.21 -0.22 0.01   0.15   0.10 0.05    -0.17   -0.14 -0.03
              2        0.37   0.19   0.18 -0.03 -0.04 0.01   0.25   0.22 0.03    -0.02   -0.05 0.03
              3        0.38   0.26   0.12 0.04 0.03 0.01     0.25   0.20 0.05     0.00   -0.03 0.03
              4        0.33   0.22   0.11 0.03 0.02 0.01     0.22   0.22 0.00     0.03   0.00 0.03
              5        0.40   0.22   0.18 0.03 0.01 0.02     0.26   0.22 0.04    -0.06   0.01 -0.07
              6        0.43   0.24   0.19 0.15 0.06 0.09     0.25   0.20 0.05     0.03   -0.01 0.04
              7        0.14   0.04   0.10 -0.16 -0.16 0.00   0.05   0.06 -0.01   -0.28   -0.23 -0.05
              8        0.34   0.27   0.07 0.05 -0.05 0.10    0.36   0.34 0.02     0.03   0.05 -0.02
              Average 0.32 0.19 0.13 -0.01 -0.05 0.04        0.22 0.19 0.03 -0.06 -0.05 -0.01

Table C.3: Value of the objective at each strategy’s mode, Qi (m∗i (s | x) | x) for s ∈ {W, T }, and their
difference, averaged over draws in which both modes exist, stratified by service court and period.




                                                       28

                 Player 1                            Player 2                         Player 3                          Player 4
                                                                                                                                              6



                                                                                                                                              3


 1st
                                                                                                                                              0
Serve
                                                                                                                                             −3




                                                                                                                                                  y (meters)
                                                                                                                                             −6
                                                                                                                                              6



                                                                                                                                              3


 2nd
                                                                                                                                              0
Serve
                                                                                                                                             −3



                                                                                                                                             −6
        0    3       6       9      12   0       3      6       9     12    0     3      6       9      12    0     3      6        9   12
                                                                    x (meters)
                 Player 5                            Player 6                         Player 7                          Player 8
                                                                                                                                              6



                                                                                                                                              3


 1st
                                                                                                                                              0
Serve
                                                                                                                                             −3




                                                                                                                                                   y (meters)
                                                                                                                                             −6
                                                                                                                                              6



                                                                                                                                              3


 2nd
                                                                                                                                              0
Serve
                                                                                                                                             −3



                                                                                                                                             −6
        0    3      6        9      12   0       3      6       9     12    0     3      6       9      12     0    3       6       9   12
                                                                    x (meters)

                             Censoring                                                  Target Region

                         Censored            Observed                Deuce Wide          Deuce T             Ad T         Ad Wide



Figure C.1: Observed serve data for all eight players in the experiment, stratified by player (columns) and
serve period (rows). X’s denote the players’ stated target locations, filled circles show observed bounce loca-
tions, and unfilled circles represent serves that hit the net (censored), plotted along the net with vertical jitter
added for visual clarity.




                                                                       29

               Player 1                      Player 2                      Player 3                      Player 4
                                                                                                                                  16
                                                                                                                                  14
                                                                                                                                  12
                                                                                                                                  10
 1st
                                                                                                                                  8
Serve                                                                                                                             6
                                                                                                                                  4
                                                                                                                                  2




                                                                                                                                       Count
                                                                                                                                  0


                                                                                                                                  8

                                                                                                                                  6
 2nd
Serve                                                                                                                             4

                                                                                                                                  2

                                                                                                                                  0
                   0


                             5


                                    0




                                                 0


                                                           5


                                                                  0




                                                                               0


                                                                                         5


                                                                                                0




                                                                                                             0


                                                                                                                       5


                                                                                                                              0
          75




                                        75




                                                                      75




                                                                                                    75
                10


                          12


                                 15




                                              10


                                                        12


                                                               15




                                                                            10


                                                                                      12


                                                                                             15




                                                                                                          10


                                                                                                                    12


                                                                                                                           15
               Player 5                      Player 6                      Player 7                      Player 8

                                                                                                                                  12
                                                                                                                                  10
                                                                                                                                  8
 1st
                                                                                                                                  6
Serve
                                                                                                                                  4
                                                                                                                                  2




                                                                                                                                       Count
                                                                                                                                  0


                                                                                                                                  12
                                                                                                                                  10
                                                                                                                                  8
 2nd
                                                                                                                                  6
Serve
                                                                                                                                  4
                                                                                                                                  2
                                                                                                                                  0
                 0


                           5


                                  0




                                               0


                                                         5


                                                                0




                                                                             0


                                                                                       5


                                                                                              0




                                                                                                           0


                                                                                                                     5


                                                                                                                            0
          75




                                        75




                                                                      75




                                                                                                    75
                10


                          12


                                 15




                                              10


                                                        12


                                                               15




                                                                            10


                                                                                      12


                                                                                             15




                                                                                                          10


                                                                                                                    12


                                                                                                                           15
                                                   Serve Speed (MPH)

Figure C.2: Observed serve speeds for all eight players in the experiment, stratified by player (columns) and
serve period (rows). In each panel, the dashed vertical line indicates the average speed for the serves within
that panel.




                                                                 30

                                       Deuce Wide                                                Deuce T                                          Ad T                                        Ad Wide

             8                               (13)                                                          (15)                                 (14)                                            (10)

             7                     (5)                                                              (11)                                               (11)                               (9)

             6                               (12)                          (7)                                                          (10)                                    (6)

             5                                 (10)                                                 (12)                                    (11)                                               (14)                    1st
             4                                        (12)                                                 (12)                                          (16)                                     (9)                 Serve
             3             (3)                                                         (7)                                                (8)                                                          (11)

             2                                               (17)                                             (16)                                              (14)                                           (19)
 Player ID




             1                                               (19)                                   (24)                                                      (24)                                      (20)


             8       (4)                                                                     (10)                                 (6)                                         (3)

             7                     (7)                                           (4)                                                (6)                                                   (7)

             6         (4)                                                         (5)                                      (1)                                                 (5)

             5       (1)                                                           (5)                                      (2)                                                       (5)                              2nd
             4                   (6)                                             (6)                                        (5)                                                 (9)                                   Serve
             3             (3)                                                   (6)                                        (2)                                                 (5)

             2                         (6)                                             (7)                                        (5)                                                              (13)

             1             (3)                                                   (4)                                              (5)                                               (6)

                 0                     5              10            15 0                     5             10        15 0                  5                  10       15 0               5               10     15
                                                                                                    Number of Censored Serves

Figure C.3: Posterior predictive checks for net serve (censored) counts under the serve execution model.
Horizontal bars show 95% posterior predictive intervals for the number of net serves, and white-filled points
indicate observed counts. The total number of attempts for each player, serve period, region combination are
shown in parentheses.




                                                                                                                      31

                                                                             x (depth)
                     Deuce Wide                              Deuce T                              Ad T                                 Ad Wide


                                                                                                                                                                8


                                                                                                                                                                7




                                                                                                                                                                    Observed quantile (meters)
   1st
  Serve                                                                                                                                                         6


                                                                                                                                                                5


                                                                                                                                                                4

                                                                                                                                                                9

                                                                                                                                                                8

                                                                                                                                                                7
   2nd
                                                                                                                                                                6
  Serve
                                                                                                                                                                5

                                                                                                                                                                4


          4          5         6         7       4      5        6       7      8          5        6          7           4       5             6         7
                                                             Model−implied quantile (meters)


                                                        y (lateral, centered within cell)
                     Deuce Wide                              Deuce T                              Ad T                                 Ad Wide


                                                                                                                                                                1




                                                                                                                                                                    Observed quantile (meters)
   1st
                                                                                                                                                                0
  Serve


                                                                                                                                                               −1




                                                                                                                                                                1


   2nd
                                                                                                                                                                0
  Serve

                                                                                                                                                               −1



              −0.5       0.0       0.5   1.0   −1.0   −0.5     0.0     0.5    1.0   −1.0   −0.5    0.0   0.5       1.0   −1.0   −0.5      0.0        0.5
                                                             Model−implied quantile (meters)

Figure C.4: Quantile-quantile posterior predictive checks for serve landing depth (x, top) and lateral position
(y, bottom), stratified by serve period and region. Each panel plots the 5th through 95th percentiles in steps
of five. For each of 1,000 posterior draws we simulated one serve per observed serve, using that serve’s own
player, period, and region parameters, so that every replicate has the same cell composition and the same
sample size as the data. Within each replicate, we then computed those percentiles for the serves in each of
these eight period-region combinations. The horizontal position of each point is the median of the resulting
1,000 values, while the gray ribbon is the 95% interval. The vertical position is the corresponding observed
percentile. Lateral position is shifted by a fixed per-cell constant, subtracted identically from the observed and
the simulated serves, so that the four regions share a common scale.




                                                                               32

                           6




                           3
             y (meters)




                               serve impact                                                                                           ~
                                                                                                                             T anchor m T
                           0
                                                                                                                                         ~
                                                                                                                             Wide anchor m W




                          −3




                          −6
                           −12                −9        −6        −3        0            3         6            9   12
                                                                       x (meters)



Figure C.5: Schematic illustration of the angular interpolation of the serve execution distribution for a Deuce
court serve. The black and gold ellipses are 95% execution-error contours at the Wide and T anchors (m     eW
and me T ). The ellipses between these two anchors are interpolated according to the angular interpolation
process described in Section 4.4. Dashed rays mark the angular span between the two anchors.


                     6



                                                                                             AW
                                                                                              Deuce ∩ BDeuce
                     3
                                                                                                                                       Approx.
                                                                                                                                       returner
y (meters)




                                                                                                                                   location (Deuce)
                                                                                             ATDeuce ∩ BDeuce
                     0
                                                                                               ATAd ∩ BAd



             −3                                                                                AW
                                                                                                Ad ∩ BAd

                                                                                                                                      Approx.
                                                                                                                                      returner
                                                                                                                                   location (Ad)
             −6
                                 −12               −9        −6        −3            0             3            6        9       12
                                                                                    x (meters)
Figure C.6: Geometry of the strategy regions on the tennis court. The dashed rays define the Wide, Body,
and T aiming regions for each service court. Shaded regions show the intersections of the Wide and T regions
with the service boxes.




                                                                                     33

Figure C.7: Estimated objective functions Q1 (a1 | x, a∗2 ) and Q2 (a2 | x) for all eight players on the Deuce
court. Black dots denote posterior draws of the corresponding modes, M Q1 (· | x, a∗2 ) and M Q2 (· | x) ,
                                                                                                           

for 1000 draws. Dashed gray lines separate the Wide, Body, and T regions.




                                                     34

Figure C.8: Estimated objective functions Q1 (a1 | x, a∗2 ) and Q2 (a2 | x) for all eight players on the Ad court.
Black dots denote posterior draws of the corresponding modes, M Q1 (· | x, a∗2 ) and M Q2 (· | x) , for 1000
draws. Dashed gray lines separate the Wide, Body, and T regions.




                                                        35

                                          1st serve                              2nd serve




                                                                                                      Deuce
                                                                                                      Wide


                             0.5 m




                                                                                                      Deuce
                                                                                                        T




                                                                                                      Ad
                                                                                                       T




                                                                                                       Ad
                                                                                                      Wide




                             Stated target       Realized center


                             Gap credibly nonzero (95% HDR)        Gap not credibly nonzero


              Player     1            2          3           4       5           6            7   8


Figure C.9: Stated–realized gap for all eight players in the four target regions, displayed as in Figure 9 of
the main text.




                                                            36

                                              1st serve                             2nd serve




                                                                                                         Deuce
                                                                                                         Wide


                                  0.5 m




                                                                                                         Deuce
                                                                                                           T




                                                                                                         Ad
                                                                                                          T




                                                                                                          Ad
                                                                                                         Wide




                                 Stated target       Optimal target


                                 Gap credibly nonzero (95% HDR)       Gap not credibly nonzero


                   Player    1            2          3           4      5           6            7   8



Figure C.10: Stated–optimal gap for all eight players in the four target regions, displayed as in Figure 10 of
the main text.




                                                                 37

                                         1st serve                                  2nd serve




                                                                                                         Deuce
                                                                                                         Wide


                             0.5 m




                                                                                                         Deuce
                                                                                                           T




                                                                                                         Ad
                                                                                                          T




                                                                                                          Ad
                                                                                                         Wide




                             Realized center         Optimal target


                             Gap credibly nonzero (95% HDR)           Gap not credibly nonzero


              Player     1           2          3             4         5           6            7   8


Figure C.11: Realized–optimal gap for all eight players in the four target regions, displayed as in Figure 11
of the main text.




                                                              38


