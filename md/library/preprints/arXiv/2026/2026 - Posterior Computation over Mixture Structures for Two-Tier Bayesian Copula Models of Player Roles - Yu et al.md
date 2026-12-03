<!-- source: library/preprints/arXiv/2026/2026 - Posterior Computation over Mixture Structures for Two-Tier Bayesian Copula Models of Player Roles - Yu et al.pdf -->
<!-- item: https://arxiv.org/abs/2612.03168 -->
<!-- authors: Yue Yu, Hou-Cheng Yang, Yujian Liu, Guanyu Hu -->
<!-- machine conversion from the stored PDF via pdftotext, 2026-12-03; equations, tables and figures are NOT preserved - consult the PDF for those -->

# Posterior Computation over Mixture Structures for Two-Tier Bayesian Copula Models of Player Roles

                                                  Posterior Computation over Mixture Structures for Two-Tier
                                                            Bayesian Copula Models of Player Roles
                                                          Yue Yu∗           Hou-Cheng Yang†              Yujian Liu‡          Guanyu Hu§
arXiv:2612.03168v1 [stat.ME] 2 Dec 2026




                                                                                              Abstract
                                                      Basketball analysts increasingly group players into roles inferred from statistics rather than
                                                  listed positions. Existing clusterings let size and career stage shape these roles: a seven-footer’s
                                                  rebounding or a rookie’s inefficiency can define one. We propose a two-tier Bayesian mixture that
                                                  separates size and career stage from roles. A player-season enters a branch with probabilities
                                                  depending on height and weight, then a role with probabilities depending on career stage. A
                                                  copula is essential to what a role means: the statistics have skewed, bounded margins that
                                                  shift with size and career stage, while playing style lies in their dependence, including trade-offs
                                                  such as three-point shooting against drawing fouls. A Gaussian copula models this dependence
                                                  separately from the margins, and each branch has a prior on its number of roles. Computation is
                                                  the main obstacle; our first contribution is three algorithms that make the posterior tractable. A
                                                  mode search that restarts from every grouping of roles into branches escapes the local optima of
                                                  128 k-means starts. To choose the number of roles, we compute marginal likelihoods by bridge
                                                  sampling, correcting for the prior’s constant and label switching, with a rule for which runs to
                                                  trust. Certified Hermite series exactly recover the dependence a fitted copula implies on the
                                                  reported scale. In simulations, the posterior recovers the true structure. Our second contribution
                                                  is the application: on 1,474 NBA player-seasons, the posterior concentrates on six roles in three
                                                  branches. The model predicts the held-out 2025–26 season better than listed positions, nine
                                                  published clusterings and a latent process mixture, which cannot represent negative dependence.
                                                  For scouting and player development, we match each young player with similar veterans, whose
                                                  roles forecast his later role better than his current one. Our algorithms apply to any mixture
                                                  with grouped components and any Gaussian copula with given margins.

                                          Keywords: Bayesian mixture models; Gaussian copula; bridge sampling; mixtures of finite mixtures;
                                          sports analytics


                                          1       Introduction
                                          In 2021–22 the NBA’s leader in assists per game among rotation players (at least 20 games and
                                          500 minutes) was Chris Paul, a six-foot point guard in his seventeenth season. Four seasons
                                          later the leader was Nikola Jokić, a 6-foot-11 center. Call the top 15% of each season’s rotation
                                          players by assist rate its playmakers. Between 2011–16 and 2021–26 their height gap to the league
                                          average halved, and their pass-first share (at least 0.45 assists per point) fell from 44% to 30%. So
                                              ∗
                                                Department of Statistics, Indiana University; email: yyu3@iu.edu
                                              †
                                                Department of Statistics, Florida State University; email: hy15e@my.fsu.edu
                                              ‡
                                                School of Economics and Management, Shanghai University of Sport; email: liuyujian02@sus.edu.cn
                                              §
                                                Department of Statistics and Probability, Michigan State University; email: huguanyu@msu.edu


                                                                                                   1
where did the pass-first point guard go? Listed positions cannot tell, since Jokić is a center while
Gilgeous-Alexander and Dončić, other high-usage playmakers, are listed as point guards.
    Answering such questions means clustering players into roles: what a player does on the floor,
compared with players who did it before him. Across the management sciences, mixture models are
the standard statistical tool for such grouping problems, most prominently in market segmentation
and customer heterogeneity (Punj and Stewart, 1983; Wedel and DeSarbo, 1995; Allenby and Rossi,
1998; Wedel and Kamakura, 2000; Rossi et al., 2005). A Bayesian mixture gives role probabilities
and, in principle, a posterior over model structures, provided that posterior can be computed.
Computation is the bottleneck when the mixture weights, the number of components and the
dependence structure are all unknown. This paper develops that computation and applies it to
NBA roles.
    Model-based clustering is well developed in statistics (Fraley and Raftery, 2002; McLachlan and
Peel, 2000), and basketball analysts have replaced positions with statistical clusters. Most studies
use k-means or its fuzzy variant (Piette et al., 2010; Gong and Chen, 2024; Penner, 2025; South,
2025), Gaussian mixtures (Lutz, 2012; Kalman and Bosch, 2020) and classes of height, weight and
experience (Zhang et al., 2018). Others group players by their shooting with Bayesian mixtures (Hu
et al., 2021; Wong-Toi et al., 2022; Hu et al., 2023). Closest to ours, Liu and Yu (2026) fitted a
Dirichlet-process mixture of t copulas with gamma margins to twelve advanced statistics and age.
These taxonomies cluster statistics that partly reflect a player’s size and career stage, absorbing a
seven-footer’s rebounding and a rookie’s inefficiency into the roles.
    To separate size and career stage from roles, we propose a two-tier Bayesian mixture whose
weights depend on covariates (Jacobs et al., 1991; Jordan and Jacobs, 1994; Gormley and Frühwirth-
Schnatter, 2019). A player-season’s prior branch probability depends on size, and its role probability
within that branch depends on starter share, contract status and experience. Both sets of covariates
also shift the expected statistics. What a role means then rests on the joint distribution of its
statistics, and three features of player data rule out standard choices. First, percentages, per-minute
rates and counts have skewed or bounded margins on different scales, so a Gaussian component
confuses marginal shape with dependence. Second, size and career stage shift the margins, and those
shifts must not distort the dependence defining a playing style. Third, dependence is not all positive:
within a role, players who take more three-point shots draw fewer free throws and block fewer
shots, which models with nonnegative dependence miss. A Gaussian copula separates non-Gaussian
margins shifting with size, career stage and minutes from a correlation matrix that captures both
positive and negative within-role dependence. Twelve box-score and advanced statistics follow this
copula within each role, and a second stage examines departures from it with vine copulas (Aas
et al., 2009). Each branch’s number of roles has a prior, as in mixtures of finite mixtures (Miller
and Harrison, 2018; Frühwirth-Schnatter et al., 2021).
    Our model relates to two other lines of work, and the contrast shows why we need the copula.
The first is latent class clustering of multiple outcomes, as fitted by the R package lcmm (Proust-Lima
et al., 2017). These models either treat the statistics as independent within a class, discarding
the dependence defining a playing style, or induce dependence via one latent variable, making
it nonnegative and of rank one (Section 4.2). A copula mixture instead estimates unrestricted
dependence within each role. The second is the NORTA method, which uses a Gaussian copula
to generate random vectors with given margins and correlations (Cario and Nelson, 1996; Chen,
2001). Here we estimate the copula rather than simulate from it, with parametric margins as in
Gaussian copula regression (Pitt et al., 2006) instead of rank-based semiparametric margins (Hoff,


                                                  2
2007; Liu et al., 2009). Estimation raises a problem absent in simulation: the dependence a fitted
copula implies among the reported statistics and season counts differs from its correlation matrix
and has no closed form on those scales (Section 4.1).
    Our first contribution is computational: three algorithms for problems that arise across Bayesian
mixture modeling (Section 3). First, the likelihood surface has many local modes, a long-recognized
obstacle to EM-based mixture fitting (Dempster et al., 1977; Biernacki et al., 2003). A mode search
restarting from every grouping of roles into branches escapes the local optima of k-means starts
(Algorithm 1). Second, the posterior over structures requires each structure’s marginal likelihood, a
classical problem in Bayesian computation (Gelfand and Dey, 1994; Chib, 1995; Chib and Jeliazkov,
2001). We combine the prior’s normalizing constant, the masses of each mode’s relabeled copies
(Stephens, 2000; Jasra et al., 2005) and bridge sampling (Meng and Wong, 1996) in its warp-III
form (Meng and Schilling, 2002) with a rule for which runs to trust (Algorithm 2). Third, certified
Hermite series give the exact dependence on the scales of the reported statistics and season counts,
with truncation errors below 10−12 (Proposition 4.1). Propositions in Section 4 also show what
latent class and latent process models cannot represent. In simulations, the posterior recovers the
true structure and each component matters where the data have the feature it models; the published
clusterings and a latent process mixture fit worse out of sample (Section 5.2).
    Our second contribution is the application, with role cards, veteran comparables and scouting
projections. On 1,474 player-seasons, the posterior over structures and WAIC both choose six roles
in three branches (Section 5). The roles are perimeter scorers and connectors among the guards;
floor spacers on the wings; and rim protectors, skilled bigs and a small role of star creators among the
tallest players (Section 6.1). The model describes a held-out season better than listed positions, nine
published clusterings refitted to our statistics and a latent process mixture (Section 6.4). Scouting
reports matching young players with veterans of earlier classes forecast a player’s later role better
than his current role does (Section 6.2). Finally, the roles answer our opening question: four in
five of today’s pass-first seasons belong to the connectors. Across 2011–16 and 2021–26 pass-first
seasons stayed with the guards, while the creators’ share of each season’s ten assist leaders rose
from 4% to 26% (Section 6.3).


2     A Two-Tier Copula Mixture of Player Roles
The model places each player-season in one branch and one role within that branch (Figure 1).
Size sets the prior probabilities of the branches, and career stage sets those of the roles. Both shift
the expected statistics, which follow a Gaussian copula with covariate-dependent margins within
each role. The number of roles Km in each branch is unknown and has a prior (Section 2.4). The
grouping of roles into branches is also unknown, as are the copula correlation matrices carrying
dependence among the statistics. Section 3 computes the posterior over all three.

2.1    Data and Notation
We pool the 2021–22 to 2025–26 NBA regular seasons, keeping player-seasons with at least 20 games
and 500 minutes. This gives 1,851 player-seasons of 638 players, with box-score totals and advanced
metrics from Basketball-Reference (Sports Reference LLC, 2026). We use the first four seasons
(1,474 player-seasons) for estimation and hold out 2025–26 (377). Each player-season has the twelve
statistics of Table 2 (Appendix A): seven per-36-minute rates, usage rate (USG%), true shooting


                                                   3
percentage (TS%), two shot-profile rates and box plus-minus (BPM). Each is mapped to the real
line by a monotone transformation and standardized on the estimation seasons. The size covariates
are listed height and weight for height (the standardized residual of weight on height; one standard
deviation of height is 3.2 in). The career covariates are starter share (games started over games
played, centered at 0.5), a contract-year indicator (29% of player-seasons; Appendix A) and years in
the league (0 for rookies) with its orthogonal square. The standardized log of minutes played scales
the spread of the statistics.
    For player-season i = 1, . . . , N , let vij be the reported value of statistic j = 1, . . . , d with d = 12
(Table 2), and let
                                                     Tj (vij ) − t̄j
                                               yij =                 ,
                                                           sj
where Tj is the increasing transformation of Table 2, and t̄j and sj are the mean and standard
deviation of Tj (vij ) over the estimation seasons. We collect the standardized statistics in yi =
(yi1 , . . . , yid )⊤ . The size covariates zi ∈ R2 , career covariates xi ∈ R4 and minutes covariate ei are
those described above. We write z        ei = (1, z⊤ )⊤ and xe i = (1, xi⊤ )⊤ . A structure has B branches with
                                               P i
Km roles in branch m, totaling K = m Km roles. Role k of branch m is indexed by ℓ = (m, k).
We name a structure by its branch sizes: the 3+2+1 structure has a branch of three roles, one of
two and one of a single role.


                                                             Twelve reported statistics
                                                                 vij = Tj−1(t̄ j + sjyij)
                                 Model components                              back to the reported scale


                                                          Mixture of Gaussian copulas
               Branches                                                                                                  Margin parameters
                                             p(yi | zi, xi, ei, θ) = Σm Σk πBim πRik|m φd(yi; ηiℓ, DiΣℓDi)
                 B=3                                                                                                      μ ℓ , σ ℓ , Λm , Γ m , αj
                                                          Σℓ = diag(σℓ) Rm diag(σℓ), ℓ = (m, k)


                                     copula of branch m                          margins of role ℓ

                                     Gaussian copula of branch m                  Covariate-dependent margins
           Branch correlations                                                                                             Minutes played
                                     CR(u) = ΦR{Φ−1(u1), …, Φ−1(ud)                    ηiℓ = μℓ + ΛmTzi + ΓmTxi
                  Rm                                                                                                             ei
                                       R = Rm, common to its roles                     yij | ℓ ∼ N(ηiℓj, σ2ℓj e−2αjei)



                                                                                                       role ℓ = (m, k)

                                       Branch weights from size                  Role weights from career stage
             Size covariates                                                                                              Career covariates
                                         P(Mi = m | zi) = πBim                     P(Si = k | Mi = m, xi) = πRik|m
                    zi                                                                                                            xi
                                          πBim ∝ exp(γmTz̃i)                           πRik|m ∝ exp(βmkTx̃i)




                                     Size coefficients             Coefficient prior               Career coefficients    Roles per branch
                                            γm                       N(0, 1.52I)                          βmk                    Km

                                                                                                                            Prior on roles
                Parameter                  Hyperparameter                          Observed or fixed input
                                                                                                                         Km − 1 ∼ BNB(1, 4, 3)



Figure 1: Hierarchical representation of the two-tier copula mixture. Blue arrows connect model components;
black arrows connect parameters and inputs to their components. Tan boxes are parameters, light blue boxes
hyperparameters, gray boxes observed or fixed quantities.




                                                                           4
2.2    The Hierarchical Model
Let Mi ∈ {1, . . . , B} be the branch of player-season i and Si ∈ {1, . . . , KMi } its role within that
branch. Given the covariates and parameters θ, player-seasons are independent, and
                                                                                                     exp(γm ⊤zei )
                                                   B             B                       B
                            Mi | zi ∼ Categorical πi1 , . . . , πiB ,                    πim = PB               ⊤ e )
                                                                                                                       ,
                                                                                                    m′ =1 exp(γm′ z i
                                                                                                                      (2.1)
                                                                                                  exp(βmk⊤ x
                                                                                                           ei)
                                                R               R                      R
                 Si | Mi = m, xi ∼ Categorical πi1|m , . . . , πiK m |m
                                                                        ,              πik|m = PKm         ⊤ e )
                                                                                                                  ,
                                                                                                k′ =1 exp(βmk′ xi
                                                                                                                 (2.2)
                                                                 
  yi | Mi = m, Si = k, zi , xi , ei ∼ Nd ηiℓ , Di Σℓ Di ,                                  ℓ = (m, k),               (2.3)
with γ1 = 0 and βm1 = 0 as reference categories. The conditional mean, minutes scaling and
covariance of role ℓ = (m, k) are
 ηiℓ = µℓ + Λ⊤       ⊤
                                    Di = diag e−α1 ei , . . . , e−αd ei ,
                                                                         
             m zi + Γm xi ,                                                          Σℓ = diag(σℓ ) Rm diag(σℓ ). (2.4)

Branch and role weights. The branch weights (2.1) are multinomial logits in size. The role
weights (2.2) are multinomial logits in career covariates, with branch-specific coefficients. The prior
                                         B πR .
probability of role ℓ = (m, k) is πiℓ = πim  ik|m


Statistics within a role. The mean of role ℓ combines its baseline µℓ with a size shift Λm ∈ R2×d
and a career shift Γm ∈ R4×d , both shared across roles in branch m. Career covariates therefore
enter twice: through the role weights they set which role a player is likely to hold, and through Γm
they shift expected statistics within that role. The spread of statistic j shrinks with minutes at a
rate αj common to all roles.
    Summing over branch and role, the density of player-season i is
                                                     Km
                                                   B X
                                                   X
                                                              B   R                             
                      p(yi | zi , xi , ei , θ) =             πim πik|m ϕd yi ; ηiℓ , Di Σℓ Di ,                      (2.5)
                                                   m=1 k=1

where ϕd is the d-variate normal density. The likelihood of the estimation data D is the product of
(2.5) over its N = 1,474 player-seasons.

A Gaussian copula with covariate-dependent margins. Because each Tj is increasing, (2.3)
specifies the reported statistics in copula form. Given role ℓ = (m, k), statistic j has distribution
function                                                  "                           #
                                                            {Tj (v) − t̄j }/sj − ηiℓj
                Fijℓ (v) = P(vij ≤ v | Mi = m, Si = k) = Φ                              ,        (2.6)
                                                                   σℓj e−αj ei
where Φ is the standard normal distribution function. The joint distribution function of the twelve
statistics is
                                                                             
              P(vi1 ≤ v1 , . . . , vid ≤ vd | Mi = m, Si = k) = CRm Fi1ℓ (v1 ), . . . , Fidℓ (vd ) ,                 (2.7)
where CR (u1 , . . . , ud ) = ΦR {Φ−1 (u1 ), . . . , Φ−1 (ud )} is the Gaussian copula with correlation matrix
R. The margins (2.6) carry everything that depends on the player: role, size, career stage and
minutes. The copula governs dependence among the statistics and depends only on the branch.

                                                             5
2.3   Priors and Posterior
We assign independent priors γm , βmk ∼ N (0, 1.52 I) to weight coefficients and µℓ ∼ Nd (0, 32 I) to
role means. The entries of Λm and Γm , the minutes exponents αj and the log standard deviations
log σℓj are independent N (0, 1). Each correlation matrix Rm has a proper prior built from normalized
Cholesky rows (Appendix A). With p(θ) the product of these priors, the posterior is
                    N                                K n                                                           N
                                                                                   −1
                                                                                                 o              1 X
                                                           |Σℓ |−1/2 e−0.05 tr(Σℓ ) π̄ℓa−1 ,
                    Y                                Y
  p(θ | D) ∝ p(θ)         p(yi | zi , xi , ei , θ)                                                      π̄ℓ =         πiℓ . (2.8)
                    i=1                              ℓ=1
                                                                                                                N i=1

The factor of inverse-Wishart form keeps each role’s covariance away from singularity. The factor
π̄ℓa−1 , with a = 2, is a Dirichlet term on the role weights averaged over player-seasons. It vanishes
as a role’s average weight goes to zero, keeping every role populated (Rousseau and Mengersen,
2011; Malsiner-Walli et al., 2016).

Memberships and labels.                Given θ, the posterior probability that player-season i holds role ℓ is

                                                         πiℓ ϕd (yi ; ηiℓ , Di Σℓ Di )
                                   wiℓ (θ) = PK                                              ,                              (2.9)
                                                      ℓ′ =1 πiℓ′ ϕd (yi ; ηiℓ′ , Di Σℓ′ Di )

and its average over posterior draws is the player-season’s posterior membership in the role. The
likelihood is invariant to permuting roles within a branch. It is also invariant to swapping two
branches with the same number of roles and re-expressing weight coefficients against the new
reference categories. The posterior therefore has one copy of each mode per relabeling. The masses
of these copies enter the marginal likelihood of a structure, and we summarize one copy with every
draw relabeled to the mode (Section 3).

2.4   The Number of Roles
As in mixtures of finite mixtures (MFM; Miller and Harrison, 2018; Frühwirth-Schnatter et al.,
2021), we place a prior on the number of roles in each branch, independently across branches:

                                  Km − 1 ∼ BNB(1, 4, 3),                    m = 1, . . . , B,                             (2.10)

the beta-negative-binomial prior of Frühwirth-Schnatter et al. (2021). It assigns one, two and three
roles prior probabilities 0.571, 0.214 and 0.095.
    Because branches are unordered, a structure s collects the prior mass of all its distinct orderings.
Its posterior probability is

                                                                               X             B
                                                                                             Y
                   p(s | D) ∝ p(s) p(D | s),                  p(s) =                                 p(Km ),
                                                                        (K1 ,...,KB )∈O(s) m=1                            (2.11)
                                   Z
                   p(D | s) =          p(D | θ, s) p(θ | s) dθ,

where O(s) is the set of distinct orderings of the branch sizes of s (three for 2+2+1, six for 3+2+1).




                                                                 6
3    Posterior Computation
The posterior of Section 2 raises the first two obstacles of the introduction: it has many local modes,
and comparing structures requires each structure’s marginal likelihood with the prior normalized
and every relabeled copy of a mode counted. To answer both, we present a mode search with
regrouping restarts (Algorithm 1), a posterior sampler with aligned role labels (Appendix B) and
the marginal likelihood of each structure (Algorithm 2), which gives the posterior over structures
(2.11).

Posterior mode. Algorithm 1 maximizes the log posterior (2.8) by L-BFGS with exact gradients
in JAX from 16 starts. From the best optimum, we restart once for every other grouping of its roles
into branches of the same sizes (the other 59 of the 60 groupings of a 3+2+1 structure). These
regrouping restarts matter because k-means pools player-seasons by statistics alone, so every start
can settle in a grouping that pairs roles by usage rather than size. The restarts improved on the
best k-means start for every candidate structure (Section 5).

Posterior sampling and relabeling. Starting at the mode, we sample the posterior with the
No-U-Turn sampler (NUTS; Hoffman and Gelman, 2014) in NumPyro (Phan et al., 2019), running
four chains of 1,000 warm-up and 1,000 retained iterations. Convergence is judged by split R    b and
effective sample sizes (Vehtari et al., 2021) of the log posterior and total log-likelihood, which do
not depend on labels. Each draw is relabeled to the mode (Stephens, 2000), as Appendix B details.

The marginal likelihood of a structure. Within one structure, sampling needs the posterior
(2.8) only up to its normalizing constant. The posterior over structures (2.11), however, requires
the marginal likelihood with the prior normalized:
                                1
                                     Z                                      Z
                   p(D | s) =            p(D | θ, s) pe(θ | s) dθ,   Zs =       pe(θ | s) dθ,     (3.1)
                                Zs
where pe(θ | s) is the product of the prior factors in (2.8) without their constants.


Algorithm 1 Posterior mode of a structure, with regrouping restarts
Input: branch sizes K1 , . . . , KB ; data D; R = 16 starts
 1: for r = 1, . . . , R do
 2:    cluster the player-seasons by k-means on the statistics into B groups, ordered by mean assists
       minus offensive rebounds; split group m by k-means into Km roles, ordered by mean usage
 3:    initialize every role from its members; θr ← L-BFGS maximizer of log p(θ | D) with exact
       gradients
 4: end for
 5: θb ← the best of θ1 , . . . , θR
 6: for every other grouping g of the roles of θb into branches of sizes K1 , . . . , KB do
 7:    initialize every role from the members of its role under θ,
                                                                 b in the branch that g gives it
 8:    θg ← L-BFGS maximizer from this start
 9: end for
10: return the best of θb and the θg



                                                        7
    Algorithm 2 computes (3.1) in three parts. Warp-III bridge sampling (Meng and Wong, 1996;
Meng and Schilling, 2002; Gronau et al., 2017) bridges posterior draws to a standard normal,
estimating the integral over the region of the sampled copy of the mode. The six splits of the four
chains (two for the center, two for the bridge) give six estimates; their mean is the estimate and
their range shows precision. The other copies of the mode (Section 2.3) then add their masses, each
estimated as a posterior mean of a density ratio. For 3+2+1, the twelve copies add 8.19 log units
instead of log 12 = 2.48, because the prior on weight coefficients, written against a reference role,
changes when roles in the three-role branch are relabeled. Finally, a run enters the posterior over
structures only when its chains converge, its six splits warp the draws alike and its roles meet the
size conditions of Algorithm 2 and of the selection rule of Section 5. A run that empties a role
is set aside: it has fewer filled roles than its structure (Frühwirth-Schnatter et al., 2021), and the
structure without that role is among the candidates.

Computational cost. Every computation in this section builds on one operation: evaluating
the log posterior and its gradient. For N player-seasons, K roles and d statistics, whitening every
player-season’s statistics under every role costs O(N Kd2 ), and the triangular factors add O(Kd3 ).
Reverse-mode differentiation returns the gradient at a small multiple of this cost. On the NBA data
(N = 1,474, K = 6, d = 12, P = 591 parameters), one evaluation takes about 1.2 ms. The time
grows linearly in N and K, from 0.64 ms for K = 3 to 1.99 ms for K = 9 (Table 1; Figure 8). The
mode search runs R + G(s) − 1 L-BFGS optimizations, where G(s) = K!/c(s) is the number of
                          Q       Q
groupings. Here c(s) = m Km ! r nr ! counts the relabelings that map the structure onto itself,
where nr is the number of branches with r roles. The K! role orderings fall into G(s) groupings of
c(s) relabelings each, giving 60 groupings for 3+2+1 and 105 for 3+2+2. A NUTS iteration with
maximum tree depth h = 8 takes at most 2h − 1 = 255 leapfrog steps of one gradient each. For an
exact correlation, an error below ε needs about log ε/ log |r| Hermite terms (at most 53 here), while
Monte Carlo with 107 draws per pair still errs by about 3 × 10−4 .

Table 1: Cost of the computations. The 3+2+1 structure on the estimation seasons (N = 1,474 player-
seasons, K = 6 roles, d = 12 statistics), on one core of a Linux server (T = 2,000 draws, c(s) = 12 relabeled
copies, M = 100,000 prior draws); multlcmm on two cores. Figure 8 shows how the costs grow.

Computation                 Cost                                                                       Time
Log posterior and           O(N Kd2 ) per evaluation; P = 591 parameters                              1.2 ms
gradient
Mode search                 R + G(s) − 1 L-BFGS runs: R = 16 starts, G(s) = 60 groupings             2.9 min
(Algorithm 1)
NUTS (Appendix B)           at most 2h − 1 = 255 gradients per iteration; 158 on average          6 min per
                                                                                                      chain
Marginal likelihood         a Hessian; 6 × 3T and 1,600 c(s) posterior evaluations; O(M N K)        3.4 min
(Algorithm 2)               for the Dirichlet constant
Exact dependence            about log ε/ log |r| Hermite terms per pair; 522 pairs                     0.7 s
(Proposition 4.1)
Latent process mixture      one to five classes, 200 random starts and class splits                2 s to 30
(multlcmm)                                                                                              min




                                                     8
Algorithm 2 Marginal likelihood of a structure s
Input: for every run of Algorithm 1 and of the sampler on s: its mode θb and four chains of draws;
    pe(θ | D), the posterior (2.8) without its constant
 1: for every run do
 2:    if split R
                b of the log posterior exceeds 1.05 then
 3:       set the run aside as not converged
 4:    end if
 5:    if some role holds less than 3% of the player-seasons on average, or less than 1% in more than
       5% of the draws then
 6:       set the run aside for the size of its roles
 7:    end if
 8:    H ← negative Hessian of log pe(θ | D) at θb
 9:    for each of the six splits of the chains into two pairs do
10:       θ̄ ← mean of the first pair; warp the draws of the second pair to η = H1/2 (θ − θ̄), with the
          warped density
                       R
                            symmetrized about θ̄
11:       estimate log pe(θ | D) dθ by bridge sampling between the warped draws and as many
          standard normal draws
12:    end for
13:    if the mean squared warped norms of the six splits differ by more than a factor of 1.5 then
14:       set the run aside as having chains in different modes
15:    end if
16:    log Ib ← the mean of the six estimates; repeat them with H rescaled to unit mean squared
       warped norm, asa check                
       log cb ← log π E   pe(πθ | D)/pe(θ | D) over the relabelings π of the roles, averaged over 1,600
                   P b
17:
       posterior draws
18: end for
19: average log Ib + log cb over runs that reach the same organization of the roles, and add the
    organizations
20: subtract the log normalizing constant of the prior: the normal part in closed form; the inverse-
    Wishart part by quadrature over the role spreads given each branch’s correlation matrix and by
    Monte Carlo over that matrix’s prior; and the Dirichlet part by Monte Carlo over the weight
    coefficients (100,000 draws each)
21: return log p(D | s)



4     Exact Dependence and Latent Process Clustering
The copula sets dependence on the normal scores, whereas interpreting the roles requires rank
orders, reported statistics and season counts. We compute the exact dependence the fitted mixture
implies on those scales. We also show what common alternatives cannot represent: a latent class
model or a mixture with one latent process per class, fitted by multlcmm (Proust-Lima et al., 2017).
Proofs are in Appendix C.

4.1   Dependence on Three Scales
We next establish the exact dependence on these scales and its mixture decomposition.

                                                  9
Proposition 4.1 (Exact dependence of the copula mixture). Fix a role ℓ of branch m, the covariates
and two statistics j ̸= j ′ with copula correlation r = (Rm )jj ′ . Let (Z1 , Z2 ) be standard normal with
correlation r, φ the standard normal density and Hen the nth probabilists’ Hermite polynomial.
(a) Kendall’s τ = π2 arcsin r and Spearman’s ρS = π6 arcsin 2r , for the transformed and the reported
     statistics alike, whatever the covariates and the minutes.
(b) Let the role’s margins map Z1 and Z2 to the reported statistics g(Z1√               ) and h(Z2 ), with
     standard deviations σg , σh and Hermite coefficients an = E{g(Z)Hen (Z)}/ n! and bn likewise.
     Their Pearson correlation is ρP (r) = n≥1 rn an bn /(σg σh ). It satisfies |ρP (r)| ≤ |r| and
                                                 P

     is nondecreasing in r, and stopping the sum after N terms errs by at most |r|N +1 {1 −
              2   2 1/2 {1 − P       2   2 1/2 .
        n≤N an /σg }            n≤N bn /σh }
     P

 (c) For a season count C√= ⌊exp(µ + sZ)⌋, part (b) holds with the exact coefficients an =
        q≥1 φ(cq )Hen−1 (cq )/ n!, where cq = (log q − µ)/s.
     P

(d) Over player-seasons, the covariance of the transformed statistics is W + B + X, with the within-
     role part W = Ei ℓ πiℓ Di Σℓ Di , the between-role part B = Ei ℓ πiℓ (ηiℓ − η̄i )(ηiℓ − η̄i )⊤ and
                         P                                                P
                                                      P
     the covariate part X = Covi (η̄i ), where η̄i = ℓ πiℓ ηiℓ .
    Parts (a) to (c) hold for any Gaussian copula with given margins, such as NORTA inputs, and
part (d) for any mixture. On the fit, every Pearson value carries a truncation bound below 10−12 .
Reported-scale correlations are each smaller in magnitude than their copula counterparts, by at
most 0.14 (Figure 2b).
    The decomposition of part (d) shows why within-role dependence matters (Figure 2a). The
model reproduces observed correlations of the transformed statistics to within 0.033, with 36% of
their off-diagonal structure within roles. For instance, steals and blocks move together within every
role except the bigs (within-role part +0.19), while size and career stage pull them apart (−0.18);
the observed correlation is 0.02. Checking the Gaussian form itself, a second stage with vine copulas
(Appendices A and D) finds clear departures in four of the six roles, strongest among rim protectors.

4.2    What Latent Process Clustering Can Represent
A latent class model assumes the statistics are independent given the class, whereas the latent
process mixture of multlcmm relaxes this with one latent process per class. Propositions 4.2 and 4.3
characterize what each can represent.
Proposition 4.2 (Local independence). Consider a finite mixture, with weights that may depend
on covariates x, in which the statistics are independent given the class and x. Within a class every
correlation is zero, on every scale. Given x, the covariance of the statistics is D(x) + B(x), with
D(x) diagonal, B(x) ⪰ 0 and rank B(x) at most the number of classes minus one. To reproduce
the covariance of a role with d = 12 statistics, such a mixture needs at least 9 classes, for every
covariance matrix outside a set of Lebesgue measure zero.
Proposition 4.3 (One latent process). Let the statistics within class g, given covariates x, be
Yj = Hj {cgj (x)+U +εj } for j = 1, . . . , d, with Hj strictly increasing, U ∼ N (0, 1) and εj ∼ N (0, σj2 )
independent, and cgj (x) = µg + x⊤ (β + γj ). This is the latent process mixture of multlcmm (Proust-
Lima et al., 2017) for one observation per player-season.
 (a) Within a class, the latent correlation of Yj and Yj ′ is αj αj ′ , with αj = (1 + σj2 )−1/2 ∈ [0, 1].
     Every within-class Kendall’s τ and Spearman’s ρS is therefore nonnegative, and so is the
     product of the latent correlations of any three statistics.

                                                    10
 a                            Points, usage                                                                                         b                    0.15

                       Turnovers, usage




                                                                                                                                    copula correlation
                                                                                                                                                         0.10




                                                                                                                                     Pearson minus
                       Assists, turnovers

                True shooting, BPM
                                                                                                                                                         0.05
                               Points, BPM

                              Steals, blocks                                                       Within roles                                          0.00
                                                                                                   Between roles
          Off. rebounds, steals
                                                                                                   Size, career and minutes
 Assists, def. rebounds                                                                            Observed                                              −0.05

                                                      −0.2         0.0         0.2        0.4        0.6            0.8       1.0                                  −0.5        0.0   0.5     1.0
                                                     Correlation of the transformed statistics, 2021–22 to 2024–25                                                    Copula correlation

 c                             Copula mixture, RMSE 0.067                       d      Latent process mixture, RMSE 0.152

                        0.8                                                      0.8                                                                             Role (b, c)
                                                                                                                                                                     Perimeter scorers
Observed Kendall's τ




                                                                                                                                                                     Connectors
                                                                                                                                                                     Floor spacers
                        0.4                                                      0.4                                                                                 Star creators
                                                                                                                                                                     Skilled bigs
                                                                                                                                                                     Rim protectors


                        0.0                                                      0.0
                                                                                                                                                                 Statistics (b)
                                                                                                                                                                     Reported statistics
                                                                                                                                                                     Season counts, 500 minutes
                       −0.4                                                     −0.4

                                −0.4           0.0           0.4         0.8           −0.4       0.0             0.4     0.8
                                         Implied Kendall's τ                                    Implied Kendall's τ


Figure 2: Exact dependence of the copula mixture and of a latent process mixture. (a) Correlations of the
transformed statistics over the estimation seasons (Proposition 4.1(d)). (b) The Pearson correlation of the
reported statistics and of the season counts at 500 minutes minus the copula correlation (Proposition 4.1(b,
c)). (c) Implied against observed Kendall’s τ for the 396 pairs of statistics within the copula mixture’s roles,
and (d) for the 132 pairs within the two classes of the latent process mixture.


(b) If µg > µh , each Yj is stochastically larger in class g than in class h at the same covariates.
(c) Given x, the statistics pooled over the classes are associated: Cov{f (Y), f ′ (Y)} ≥ 0 for all
    nondecreasing f and f ′ .

    By Proposition 4.3, given the covariates, a latent process mixture cannot reproduce negative
dependence, within its classes or pooled, for any links, covariate effects or number of classes. The
fitted copulas have 17, 12 and 9 negative pairs in the guard, wing and big branches (posterior
probability at least 0.975). For example, three-point and free-throw rates on the wings have
τ = −0.46.
    Fitting multlcmm bears this out: its root mean square error against observed τ is 0.152 within
its classes, versus 0.067 within the copula mixture’s roles (Figure 2c,d). With linear links over one
to five classes (Appendix F), BIC selects two classes (usage tiers of 77% and 23% of player-seasons).
Its implied within-class τ lies between 0 and 0.74, while 31 of the 132 observed within-class τ fall
below −0.05.




                                                                                                   11
5     Computational Study
We evaluate the three components on the NBA data (Section 5.1) and in a simulation study with
comparison methods and ablations (Section 5.2).

5.1   The Posterior over Structures
The candidate structures have three branches of one to three roles: 2+1+1, 2+2+1, 3+2+1, 2+2+2,
3+2+2 and 3+3+1. We run 3+2+1 in both branch orders, splitting either the guards or the bigs
into three roles. Regrouping restarts improve on the best k-means start by 94 units for the bigs-split
3+2+1 and by 5 to 95 for the other six runs. More starts do not close the gap: the best of 128
k-means starts still trails the regrouped mode by 5 to 84 units. Its partition agrees with the mode’s
at an adjusted Rand index (ARI; 1 for identical partitions, 0 for chance agreement) of only 0.28 to
0.55 (Appendix B).
    Only two of these runs enter the posterior over structures: the bigs-split 3+2+1 and 2+2+1.
The guards-split run converges, but its third guard role holds only 1.8% of player-seasons, below
the 3% that Algorithm 2 requires of every role. The chains of 2+2+2 converge (R      b 1.02) but sit in
different modes (Figure 3c). Those of 3+2+2, 2+1+1 and 3+3+1 do not converge (R         b of 1.16, 1.75
and 2.75).
    For the entering runs, the six split estimates lie within 1.7 log units for the bigs-split 3+2+1
and 0.5 for 2+2+1 (Figure 3b). In contrast, the guards-split estimates spread over 15. The prior
constant adds a Monte Carlo error of 0.8 to 1.0 log units.
    The posterior puts probability 0.9998 on 3+2+1, a log Bayes factor of 8.6 over 2+2+1 under the
BNB(1, 4, 3) prior of Section 2.4. A Poisson(1) prior on Km − 1 and a uniform prior over structures
give the same result; the priors of the two structures differ by at most 0.12 on the log scale. Neither
seven-role structure converges. Each part of Algorithm 2 moves this log Bayes factor (Appendix B).
Without the prior’s normalizing constant it would be 38.7 instead of 8.6. Counting relabeled copies
by number rather than mass gives 2.5, and the Laplace approximation yields 6.6.

Choosing the structure. Because a posterior over component counts can favor more components
under a misspecified component model (Cai et al., 2021), we also compare structures by the widely
applicable information criterion (WAIC; Watanabe, 2010; Vehtari et al., 2017). Among runs meeting
the same rule (converged chains, every role at least 3%, no emptied role; Appendix B), the bigs-split
3+2+1 predicts better than 2+2+1 by 58 (SE 26). Its smallest role holds 3.8% of player-seasons; no
candidate predicts better (Figure 3a).

The paper’s model. We adopt the bigs-split 3+2+1 as the paper’s model. It splits the interior
bigs of 2+2+1 into rim protectors (9.2% of player-seasons) and skilled bigs (10.6%), leaving the other
four roles essentially unchanged. With its two big roles merged, 90% of the 1,474 player-seasons
keep their most likely role (ARI 0.77 with the 2+2+1 roles).

5.2   Recovery, Comparison Methods and Ablations
Design. We simulate from the fitted 3+2+1 model, adding tails to its copulas between assists
and turnovers and between three-point and free-throw rates (Appendix E). Each of four scenarios
has 50 replicates, with 1,500 player-seasons for fitting and as many for testing. The scenarios are:


                                                  12
  a                                                                                  b                               c
      3+2+1, bigs split (the paper's model)                                                                              |
                                     2+2+1                                                                               |
                        3+2+1, guards split                                                                                  |
                                     2+2+2                                                                                       |         |
                                     3+2+2                                                                                       |         |
                                     3+3+1                                                                                                                |   |||| |
                                     2+1+1                                                                                           |||       ||


                                              −400 −300 −200 −100       0      100         −7.5 −5.0 −2.5      0.0       1 3 10                     100   1,000
                                               WAIC: expected log predictive          Log marginal likelihood Mean squared warped norm
                                                density minus the paper's            minus the paper's model's, per dimension, six splits
                                                     model's (±2 SE)                         six splits

                                              Run    estimated    role below 3%          chains in different modes   chains not converged

                                              Warp    Hessian at the mode      Hessian rescaled



Figure 3: The candidate structures. (a) Expected log predictive density by WAIC minus that of 3+2+1,
the paper’s model, with two standard errors over players. (b) For the runs that enter the posterior over
structures, the log marginal likelihood relative to 3+2+1. (c) Mean squared warped norm per dimension of
each split’s posterior draws, on a log scale; the dashed line marks 1, its value for a Gaussian posterior with
the Hessian at the mode.


as fitted; better-separated roles (every role’s spread multiplied by 0.6); size and career shifts in the
margins set to zero; and independent statistics within each role. We fit the comparison methods of
Section 6.4 and six ablations, each dropping one component. We score each method by held-out log
density at one fitted value, as in Section 6.4, and by the ARI of its classes with the true roles.

Comparison methods. The two-tier model describes held-out data better than every competitor
in all four scenarios (Figure 4a). As fitted, published clusterings trail by 1.05 to 2.08, listed positions
as fixed roles by 1.29 and the latent process mixture by 4.2. Our model also recovers the roles best,
reaching ARI 0.72 against 0.75 at the true parameters (Figure 4b). Published clusterings come
closest when the margins have no size and career shifts, where the mixture with height trails by 0.50
instead of 1.05. Because the clusterings miss these shifts, their classes absorb size. Listed positions
explain 71% of height variance, against 47% for the true roles and 47% to 48% for the model’s.
With well-separated roles, a Gaussian mixture reaches ARI 0.78 against 0.93 and trails by 2.39.

Ablations. Each model component matters where the data have the feature it represents. As-
suming independence within roles costs 3.3 to 3.7 and lowers the as-fitted ARI from 0.72 to 0.36;
estimating the copula when statistics are independent costs 0.09. With size and career covariates
in the role weights only, the fit drops by 0.72 as fitted and the roles absorb size (58% of height
variance). Without marginal shifts, that fit is 0.11 higher. Dropping those covariates altogether
costs 1.16 to 2.20, but only 0.22 without the shifts. With covariates in the margins only, the fit falls
by 0.31 to 0.39; one tier instead of two costs 0.21 to 0.27. A copula for every role instead of every
branch costs 0.17 to 0.24.

The computations. Without regrouping restarts, the best of 16 k-means starts ends in a worse
mode in 80% to 100% of replicates across the four scenarios. With 128 starts, those shares fall
only to 48% as fitted and 88% for separated roles (Appendix E). We also simulate from the paper’s


                                                                       13
3+2+1 model and the 2+2+1 fit (20 replicates each, four candidate structures). In every replicate,
the posterior over structures puts its mass on the true structure, as do WAIC, BIC and the Laplace
approximation (Appendix E). Recovery requires the role-size conditions: runs of overfitted structures
empty a role and their bridge estimates spread over hundreds of log units. Without these conditions,
the posterior would pick an overfitted structure in 39 of 40 replicates.


6       Scouting with the Model
6.1      Six Roles in Three Branches
The 3+2+1 structure has six roles across three branches (Figure 5). The guard branch (54% of
player-seasons) splits by load. Perimeter scorers (29%) use 23.6% of plays, whereas connectors
(24%) use 16.0% of plays with nearly as many assists and take half their shots from three. The wing
branch has one role, floor spacers (23%), who take more than half their shots from three and pass
little. The big branch (24%) holds three roles. Rim protectors (9.2%) block shots and rarely shoot
from three; skilled bigs (10.6%) score and pass more, taking a quarter of their shots from three. Star
creators (3.8%) have 30.5% usage, 27.4 points, 7.1 defensive rebounds per 36 minutes and a box
plus-minus of +6.5.
     Returning to the opening example, Nikola Jokić (2023–24) and Shai Gilgeous-Alexander (2024–
25) are both star creators with posterior membership 1.00. Yet size gives the big branch a prior
probability of 0.93 for Jokić and only 0.04 for Gilgeous-Alexander (Appendix J). Chris Paul (2022–23)
leans toward the connectors (0.60).


    a                                                                                                          b
                      Two-tier copula mixture
                Covariates in the weights only
               Covariates in the margins only
                 No size or career covariates
              One tier: one logit over six roles
                   Independence within roles
                       A copula for every role
                  Latent process mixture, BIC
                       Positions as fixed roles
    Mixture with height, BIC (Kalman & Bosch)
                 k-means, K = 5 (Piette et al.)
              t-copula mixture, BIC (Liu & Yu)

                                                   −6       −4      −2     −1     −0.25       0                  0.00     0.25    0.50    0.75     1.00
                                                      Held-out log density per player-season                            Adjusted Rand index
                                                   minus the two-tier model's (square-root scale)                        with the true roles

                                                        As fitted   Separated roles       No size or career shifts      Independent within roles



Figure 4: Simulation with the comparison methods and the ablations. Means over 50 replicates per scenario.
Standard errors are at most 0.02, smaller than the symbols, so error bars are omitted. (a) Held-out log
density per player-season minus the two-tier model’s. (b) Adjusted Rand index of each method’s classes with
the true roles. Table 9 lists every method.


                                                                         14
                                    Guards · 54% [50, 57]     Wings · 23% [20, 27]                  Bigs · 24% [21, 26]

                             Perimeter scorers Connectors      Floor spacers      Star creators      Skilled bigs         Rim protectors
Share [95% interval]         29% [26, 33]      24% [20, 28]    23% [20, 27]       3.8% [2.9, 4.3]    11% [9, 13]          9.2% [8.1, 10.3]
Most minutes                 A. Edwards        J. Hart         B. Lopez           D. DeRozan         M. Wagner            I. Zubac
                             D. Booker         D. White        G. Trent Jr.       K. Durant          J. Valančiūnas       R. Gobert
                             Z. LaVine         R. O'Neale      K. Caldwell-Pope   N. Jokić           D. Sabonis           J. Allen

Size
Height                         6'4.8"            6'4.6"           6'6.8"             6'9.4"            6'9.6"              6'10.5"
Scoring, per 36 minutes
Usage %                         23.6              16.0             16.3               30.5              19.2                 14.9
Points                          19.4              13.1             14.1               27.4              16.7                 13.8
True shooting %                 55.3              56.3             57.0               61.3              59.2                 64.3
Free-throw rate                  .24               .18              .20                .41               .31                  .38
Passing, per 36 minutes
Assists                          4.7               4.4              2.2                5.7               2.9                  2.4
Turnovers                        2.4               1.7              1.3                3.0               2.1                  1.8
Shot profile
3-point rate                     .42               .48              .53                .23               .27                  .03
Boards and defense, per 36
Off. rebounds                    1.0               1.2              1.3                1.7               3.0                  4.1
Def. rebounds                    4.3               4.2              4.2                7.1               6.8                  7.5
Blocks                           0.5               0.5              0.7                1.1               1.2                  1.7
Steals                           1.2               1.3              1.0                1.3               1.1                  1.0
Impact
Box plus-minus                  −0.5              −0.5             −1.5               +6.5              +0.1                 +0.4
Career
Games started                   60%               41%              47%                99%               44%                  54%
Years in the league              5.1               5.2              4.6                8.8               4.5                  5.5
Contract years                  22%               35%              33%                 8%               30%                  29%


Figure 5: Six roles in three branches. Each column is a role, with its posterior share of player-seasons (95%
interval). Each row gives the membership-weighted average of a reported statistic over the estimation seasons,
before any adjustment for size or career, as a value and as a dot on a track centered at the league average,
with ticks at one and two league standard deviations.


6.2       Scouting Young Players against Veterans
We scout the 127 young players of 2025–26 (42 rookies, 45 second-year and 40 third-year players)
against veterans in their fifth season or later, always from earlier classes. Each report uses 200
posterior draws and has four parts. A role card lists posterior role probabilities and 95% intervals;
playing against type compares the posterior with the role probabilities πiℓ from size and career stage
alone. Veteran comparables are ranked by the similarity of the two seasons’ whitened residuals
within the same role, and a projection shows where the ten closest veteran seasons play (Appendix H
defines both similarities).
    Figure 6 illustrates these reports for two rookies. Cooper Flagg’s size and career stage point
to a floor spacer, but his assists, usage and points make him most likely a perimeter scorer (0.47),
with chances of being a star creator (0.30) or a skilled big (0.18). His ten closest veterans play
mostly as perimeter scorers (0.59). Kon Knueppel is a hybrid of connector (0.65) and perimeter
scorer (0.34), yet his closest veterans split across perimeter scorers (0.36), skilled bigs (0.29) and
connectors (0.23). The report shows that his role may still move, and toward which roles.
    Young roles are less settled: 21.0% of young player-seasons are hybrids (runner-up role probability


                                                                   15
at least 0.3), against 15.4% of the others. Playing against type also persists. The further a season’s
role probabilities depart from those of size and career stage, the less likely a role change is next
season (Spearman correlation −0.18, p = 0.0005). Appendix H tests the projections for a young
player’s later role. Where the closest veterans play improves the expected log score over his current
role by 0.22 (SE 0.05) for the next season and 0.53 (SE 0.13) for his last observed season. These
gains slightly exceed those of early-career transition rates (0.20, 0.42). Top-role accuracy does not
improve; the gain lies in calibration.

6.3      Where Did the Pass-First Point Guard Go?
In 2021–26, 79% of the 144 pass-first seasons (at least 0.45 assists per point) belong to the connectors,
a low-usage guard role. Fitted to 2011–16 and 2021–26 together with the paper’s role organization
and an era indicator (Appendix I), the model keeps pass-first seasons with the guards in both eras
(95% and 92%). Star creators grew from 0.7% of player-seasons in 2011–16 to 3.3% in 2021–26,
rising from 4% to 26% of each season’s ten leaders in assists per game.

6.4      Roles, Positions and Published Clusterings
We compare our model with listed positions, nine published clusterings and the latent process
mixture (Section 4.2). The clusterings are k-means (Piette et al., 2010; Gong and Chen, 2024;


 Cooper Flagg, Dallas, rookie season 2025–26                                           Kon Knueppel, Charlotte, rookie season 2025–26
 Size and career alone predict floor spacers; plays against type with                  Size and career alone predict perimeter scorers; plays against type with
 assists +3.7, usage +2.6, points +2.2                                                 true shooting +2.9, 3-point rate +2.2, BPM +1.7

         Perimeter scorers                                                                     Perimeter scorers
               Connectors                                                                            Connectors
             Floor spacers                                                                         Floor spacers
              Star creators                                                                         Star creators
               Skilled bigs                                                                          Skilled bigs
           Rim protectors                                                                        Rim protectors

                              0                     .5                     1                                        0                      .5                      1
                                          Role probability                                                                      Role probability
 Veteran comparables, same role                                                        Veteran comparables, same role
                                                                     similarity                                                                              similarity
    De'Aaron Fox 2021–22                                             71                    Jrue Holiday 2023–24                                              70
      Kyrie Irving 2023–24                                           69                Payton Pritchard 2025–26                                              69
    Devin Booker 2021–22                                             66                    Mike Conley 2023–24                                               67
 Brandon Ingram 2023–24                                              66                      Max Strus 2024–25                                               63
 Dejounte Murray 2023–24                                             65                      Isaiah Joe 2025–26                                              63

                              0                .5                1                                                  0                .5                  1
                                  Probability among the ten closest                                                     Probability among the ten closest
 Where the ten closest veterans play                                                   Where the ten closest veterans play
                                         59%               18%       18%                                                  36%         23%       11%     29%


                                      Perimeter scorers      Connectors            Floor spacers        Star creators       Skilled bigs        Rim protectors


Figure 6: Two rookie reports of 2025–26. Top: posterior role probabilities (dots) with 95% intervals over 200
draws, against the probabilities from size and career stage alone (open diamonds). Middle: the five veteran
comparables, ranked by the probability of being among the ten closest veteran seasons across draws. Bottom:
the roles of the ten closest veteran seasons by the role-free similarity.


                                                                                  16
Penner, 2025), fuzzy c-means (South, 2025), archetypal analysis (Eugster, 2012), Gaussian mixtures
with and without height (Lutz, 2012; Kalman and Bosch, 2020), classes of height, weight and
experience (Zhang et al., 2018) and the t-copula mixture with gamma margins of Liu and Yu
(2026). We score each method by log predictive density on the 377 player-seasons of 2025–26; a
difference ∆ means the held-out density is on average e∆ times higher under one method than the
other (Appendix F). Every competitor describes 2025–26 worse than the two-tier model (Figure 7;
Table 13). Listed positions, used as fixed roles of our model, trail by 0.35 (SE 0.11). The best
published clustering, a Gaussian mixture with height, trails by 0.49 and the others by 0.77 to 1.53.
The latent process mixture trails by 3.56 (SE 0.15).
    Ablations show that the copula within roles and the size and career covariates matter most
(Appendix F). Independence within roles costs 2.79 per player-season. Dropping those covariates
costs 0.85, while keeping them in the role weights only costs 0.43 or in the margins only 0.18. One
tier instead of two costs 0.06 and a copula for every role 0.11, both within two standard errors.
Against listed positions, the edge lies mainly in points, usage and box plus-minus (BPM); refitted
without points and BPM, positions trail by only 0.03 (SE 0.10). The lead over the positions holds
in ten of eleven seasons from 2015–16 to 2025–26 and is 0.20 (SE 0.16; Appendix G) as a forecast
with the previous season’s covariates.


 Mixtures of this paper
    Two-tier mixture (reference)
    Flat mixture
 Latent process clustering
    Latent process mixture, BIC (Proust-Lima et al.)               −3.56 [−3.84, −3.27]
 Listed positions
    Positions as fixed roles
    One Gaussian per position
 Published clusterings, refitted
    Mixture with height, BIC (Kalman & Bosch)
    Mixture with height, their K = 9 (Kalman & Bosch)
    k-means, K = 7 (Gong & Chen)
    k-means, K = 5 (Piette et al.)
    k-means, K = 9 (Penner)
    t-copula mixture, BIC (Liu & Yu)
    Gaussian mixture, BIC (Lutz)
    Archetypal analysis, K = 4 (Eugster)
    Gaussian mixture, their K = 10 (Lutz)
    Body and experience classes (Zhang et al.)
    Fuzzy c-means, K = 11 (South)
 Reference rows
    k-means classes as fixed roles
    Mixture of statistics and covariates
    One population, no roles
    One Gaussian, no roles
                                                              −2       −1.5      −1       −0.5     0    0    .5     1 0     .5     1 0   .5   1
                                                          Held-out log score per player-season,     ARI with              Height     Split-half
                                                        minus the two-tier mixture's (95% interval) positions               η²         ARI

                                                            all 12 statistics     refitted without points and BPM



Figure 7: Held-out comparison. Left: held-out log predictive density per player-season minus the two-tier
model’s, for fits to all twelve statistics (filled) and to the ten other than points and BPM (open); the flat
mixture has three roles and one set of weights. Right: agreement of each method’s classes with the listed
positions (ARI), share of the variance of height they explain (η 2 ) and agreement between fits to the first two
and the last two estimation seasons (split-half ARI). Shaded rows use size, the career covariates and minutes,
as the two-tier model does.




                                                                       17
7    Conclusion
The computations developed here are not specific to basketball. The mode search with regrouping
restarts applies to any mixture with components grouped into branches. For any mixture posterior
known up to its constant, our marginal likelihoods combine the normalized prior, relabeling masses
and bridge sampling with a rule for which runs to trust. Certified Hermite series give the dependence
on three scales for any Gaussian copula with given margins, including NORTA inputs. In the NBA,
the roles predict held-out data better than published clusterings and positions. They show that
the pass-first point guard remains in a low-usage guard role while the assist lead moved to tall,
high-usage creators.
    Several limitations remain. The weights and level shifts describe associations, not effects.
Posterior intervals treat player-seasons as independent and condition on the 3+2+1 structure,
understating uncertainty for ambiguous roles. The taxonomy is less reproducible from half the data
than k-means classes (Figure 7), the price of estimating dependence and structure jointly. Without
season effects, the roles absorb league-wide changes in pace, style or rules. The Gaussian copula is a
working assumption, symmetric and without tail dependence; the departures the vine stage detects
would need another copula family. Roles may also reflect unmeasured drivers such as coaching,
teammates or injuries. Regrouping restarts enumerate all K!/c(s) role groupings, 105 for 3+2+2
but 5,775 for 4+4+4, so larger structures need a cheaper search.
    Future work could sample across structures in one run, for example with a telescoping sampler
(Frühwirth-Schnatter et al., 2021), and let a player’s role evolve as a hidden Markov chain driven by
career covariates. Another direction is learning how dependence is organized: copula correlation
matrices give its strength within each role, not which statistics relate directly or which relations
roles share. Graphical regression fits directed acyclic graphs (DAGs) varying with covariates (Ni
et al., 2019), and covariate-assisted graph learning ties graphs to a covariate-driven partition (Niu
et al., 2024; Ni et al., 2022). A role-specific DAG with a prior sharing edges across roles would
cluster roles and infer their dependency structure together. Our computations would carry over,
with regrouping restarts searching over graphs and Hermite series mapping a fitted graphical copula
to reported scales.
    Beyond methodology, a dynamic role model would support roster planning by projecting a
player’s likely roles over his contract. Role-specific DAGs would show coaches and front offices
which statistics drive a role’s performance. Fed into lineup optimization, player valuation, and draft
and free-agency models, both would connect role taxonomies to the prescriptive questions of sports
operations research and management science.

Data and code. All data are public: box scores, advanced metrics and listed heights and weights
come from Basketball-Reference; free-agent classes and options from Hoops Rumors; and extensions
from the NBA’s player-movement record. Code for the panel and every model will be made publicly
available.


References
Kjersti Aas, Claudia Czado, Arnoldo Frigessi, and Henrik Bakken. Pair-copula constructions
  of multiple dependence. Insurance: Mathematics and Economics, 44(2):182–198, 2009. doi:
 10.1016/j.insmatheco.2007.02.001.


                                                 18
J. Aitchison and C. H. Ho. The multivariate Poisson-log normal distribution. Biometrika, 76(4):
   643–653, 1989. doi: 10.1093/biomet/76.4.643.

Greg M. Allenby and Peter E. Rossi. Marketing models of consumer heterogeneity. Journal of
 Econometrics, 89(1–2):57–78, 1998.

Christophe Biernacki, Gilles Celeux, and Gérard Govaert. Choosing starting values for the EM algo-
  rithm for getting the highest likelihood in multivariate Gaussian mixture models. Computational
 Statistics & Data Analysis, 41(3–4):561–575, 2003.

Diana Cai, Trevor Campbell, and Tamara Broderick. Finite mixture models do not reliably learn
  the number of components. In Proceedings of the 38th International Conference on Machine
  Learning, volume 139 of Proceedings of Machine Learning Research, pages 1158–1169, 2021.

Marne C. Cario and Barry L. Nelson. Autoregressive to anything: Time-series input processes for
 simulation. Operations Research Letters, 19(2):51–58, 1996. doi: 10.1016/0167-6377(96)00017-X.

Huifen Chen. Initialization for NORTA: Generation of random vectors with specified marginals and
 correlations. INFORMS Journal on Computing, 13(4):312–331, 2001. doi: 10.1287/ijoc.13.4.312.
 9736.

Siddhartha Chib. Marginal likelihood from the Gibbs output. Journal of the American Statistical
  Association, 90(432):1313–1321, 1995.

Siddhartha Chib and Ivan Jeliazkov. Marginal likelihood from the Metropolis–Hastings output.
  Journal of the American Statistical Association, 96(453):270–281, 2001.

Adele Cutler and Leo Breiman. Archetypal analysis. Technometrics, 36(4):338–347, 1994. doi:
 10.1080/00401706.1994.10485840.

Arthur P. Dempster, Nan M. Laird, and Donald B. Rubin. Maximum likelihood from incomplete
  data via the EM algorithm. Journal of the Royal Statistical Society: Series B (Methodological),
  39(1):1–38, 1977.

J. Dißmann, E. C. Brechmann, C. Czado, and D. Kurowicka. Selecting and estimating regular vine
   copulae and application to financial returns. Computational Statistics & Data Analysis, 59:52–69,
   2013. doi: 10.1016/j.csda.2012.08.010.

J. D. Esary, F. Proschan, and D. W. Walkup. Association of random variables, with applications.
  The Annals of Mathematical Statistics, 38(5):1466–1474, 1967. doi: 10.1214/aoms/1177698701.

Manuel J. A. Eugster. Performance profiles based on archetypal athletes. International Journal of
 Performance Analysis in Sport, 12(1):166–187, 2012. doi: 10.1080/24748668.2012.11868592.

Chris Fraley and Adrian E. Raftery. Model-based clustering, discriminant analysis, and density
 estimation. Journal of the American Statistical Association, 97(458):611–631, 2002.

Sylvia Frühwirth-Schnatter, Gertraud Malsiner-Walli, and Bettina Grün. Generalized mixtures of
  finite mixtures and telescoping sampling. Bayesian Analysis, 16(4):1279–1307, 2021.



                                                19
Hans Gebelein. Das statistische Problem der Korrelation als Variations- und Eigenwertproblem und
  sein Zusammenhang mit der Ausgleichsrechnung. Zeitschrift für Angewandte Mathematik und
 Mechanik, 21(6):364–379, 1941. doi: 10.1002/zamm.19410210604.

Alan E. Gelfand and Dipak K. Dey. Bayesian model choice: Asymptotics and exact calculations.
  Journal of the Royal Statistical Society: Series B (Methodological), 56(3):501–514, 1994.

Matt Goldman and Justin M. Rao. Allocative and dynamic efficiency in NBA decision making. In
 Proceedings of the MIT Sloan Sports Analytics Conference, Boston, MA, 2011.

Hua Gong and Su Chen. Estimating positional plus-minus in the NBA. Journal of Quantitative
 Analysis in Sports, 20(3):193–217, 2024. doi: 10.1515/jqas-2022-0120.

Isobel Claire Gormley and Sylvia Frühwirth-Schnatter. Mixture of experts models. In Sylvia
  Frühwirth-Schnatter, Gilles Celeux, and Christian P. Robert, editors, Handbook of Mixture
  Analysis, chapter 12, pages 271–307. Chapman and Hall/CRC, Boca Raton, FL, 2019. doi:
  10.1201/9780429055911-12.

Quentin F. Gronau, Alexandra Sarafoglou, Dora Matzke, Alexander Ly, Udo Boehm, Maarten
 Marsman, David S. Leslie, Jonathan J. Forster, Eric-Jan Wagenmakers, and Helen Steingroever.
 A tutorial on bridge sampling. Journal of Mathematical Psychology, 81:80–97, 2017. doi:
 10.1016/j.jmp.2017.09.005.

Peter D. Hoff. Extending the rank likelihood for semiparametric copula estimation. The Annals of
  Applied Statistics, 1(1):265–283, 2007.

Matthew D. Hoffman and Andrew Gelman. The no-U-turn sampler: Adaptively setting path lengths
 in Hamiltonian Monte Carlo. Journal of Machine Learning Research, 15(47):1593–1623, 2014.
 URL https://jmlr.org/papers/v15/hoffman14a.html.

Hoops Rumors. NBA free agent tracker, free agent lists and option decisions, 2021–2026. https:
 //www.hoopsrumors.com/, 2026. Accessed November 2026.

Guanyu Hu, Hou-Cheng Yang, and Yishu Xue. Bayesian group learning for shot selection of
 professional basketball players. Stat, 10(1):e324, 2021.

Guanyu Hu, Hou-Cheng Yang, Yishu Xue, and Dipak K Dey. Zero-inflated poisson model with
 clustered regression coefficients: Application to heterogeneity learning of field goal attempts of
 professional basketball players. Canadian Journal of Statistics, 51(1):157–172, 2023.

Lawrence Hubert and Phipps Arabie. Comparing partitions. Journal of Classification, 2:193–218,
  1985.

Robert A. Jacobs, Michael I. Jordan, Steven J. Nowlan, and Geoffrey E. Hinton. Adaptive mixtures
  of local experts. Neural Computation, 3(1):79–87, 1991. doi: 10.1162/neco.1991.3.1.79.

Ajay Jasra, Chris C. Holmes, and David A. Stephens. Markov chain Monte Carlo methods and the
  label switching problem in Bayesian mixture modeling. Statistical Science, 20(1):50–67, 2005.

Harry Joe. Dependence Modeling with Copulas. CRC Press, 2014.


                                                20
Michael I. Jordan and Robert A. Jacobs. Hierarchical mixtures of experts and the EM algorithm.
 Neural Computation, 6(2):181–214, 1994. doi: 10.1162/neco.1994.6.2.181.

Samuel Kalman and Jonathan Bosch. NBA lineup analysis on clustered player tendencies: A new
  approach to the positions of basketball & modeling lineup efficiency of soft lineup aggregates. In
  MIT Sloan Sports Analytics Conference, Boston, MA, 2020. URL https://www.sloansportsc
  onference.com/research-papers/nba-lineup-analysis-on-clustered-player-tendencie
  s-a-new-approach-to-the-positions-of-basketball-modeling-lineup-efficiency.

Ioannis Kosmidis and Dimitris Karlis. Model-based clustering using copulas with applications.
  Statistics and Computing, 26(5):1079–1099, 2016. doi: 10.1007/s11222-015-9590-5.

William H. Kruskal. Ordinal measures of association. Journal of the American Statistical Association,
 53(284):814–861, 1958. doi: 10.1080/01621459.1958.10501481.

H. O. Lancaster. Some properties of the bivariate normal distribution considered in the form of a
  contingency table. Biometrika, 44(1/2):289–292, 1957. doi: 10.2307/2333274.

Walter Ledermann. On the rank of the reduced correlational matrix in multiple-factor analysis.
 Psychometrika, 2(2):85–93, 1937. doi: 10.1007/BF02288062.

David K. Li. NBA teams will start measuring the height of their players, for real. NBC News,
 September 27, 2019, https://www.nbcnews.com/news/us-news/nba-teams-will-start-mea
 suring-height-their-players-real-n1059631, 2019.

Han Liu, John D. Lafferty, and Larry A. Wasserman. The nonparanormal: Semiparametric estimation
  of high dimensional undirected graphs. Journal of Machine Learning Research, 10:2295–2328,
 2009.

Yujian Liu and Siyi Yu. Bayesian Dirichlet process copula mixtures for heterogeneous multi-cluster
  data: Methods and an NBA player stats application. Statistical Analysis and Data Mining: An
 ASA Data Science Journal, 19(3):e70074, 2026. doi: 10.1002/sam.70074.

Dwight Lutz. A cluster analysis of NBA players. In MIT Sloan Sports Analytics Conference, Boston,
 MA, 2012. URL https://www.sloansportsconference.com/research-papers/a-cluster-a
 nalysis-of-nba-players.

Gertraud Malsiner-Walli, Sylvia Frühwirth-Schnatter, and Bettina Grün. Model-based clustering
 based on sparse finite Gaussian mixtures. Statistics and Computing, 26(1–2):303–324, 2016. doi:
 10.1007/s11222-014-9500-2.

Geoffrey J. McLachlan and David Peel. Finite Mixture Models. Wiley, 2000.

Xiao-Li Meng and Stephen Schilling. Warp bridge sampling. Journal of Computational and Graphical
  Statistics, 11(3):552–586, 2002. doi: 10.1198/106186002457.

Xiao-Li Meng and Wing Hung Wong. Simulating ratios of normalizing constants via a simple
  identity: A theoretical exploration. Statistica Sinica, 6(4):831–860, 1996.

Jeffrey W Miller and Matthew T Harrison. Mixture models with a prior on the number of components.
  Journal of the American Statistical Association, 113(521):340–356, 2018.

                                                 21
Keefe Murphy and Thomas Brendan Murphy. Gaussian parsimonious clustering models with
 covariates and a noise component. Advances in Data Analysis and Classification, 14(2):293–325,
 2020. doi: 10.1007/s11634-019-00373-8.

Thomas Nagler and Thibault Vatter. pyvinecopulib, 2026. URL https://github.com/vinecopul
  ib/pyvinecopulib. Python library, version 0.7.6.

National Basketball Association. NBA player movement. https://www.nba.com/players/transa
  ctions, 2026. Accessed November 2026.

Yang Ni, Francesco C. Stingo, and Veerabhadran Baladandayuthapani. Bayesian graphical regression.
  Journal of the American Statistical Association, 114:184–197, 2019. doi: 10.1080/01621459.2017.
  1389739.

Yang Ni, Francesco C. Stingo, and Veerabhadran Baladandayuthapani. Bayesian covariate-dependent
  Gaussian graphical models with varying structure. Journal of Machine Learning Research, 23:
  1–29, 2022.

Yabo Niu, Yang Ni, Debdeep Pati, and Bani K. Mallick. Covariate-assisted Bayesian graph learning
  for heterogeneous data. Journal of the American Statistical Association, 119:1985–1999, 2024.
  doi: 10.1080/01621459.2023.2233744.

Dean Oliver. Basketball on Paper: Rules and Tools for Performance Analysis. Potomac Books,
 Washington, DC, 2004.

Fabian Pedregosa, Gaël Varoquaux, Alexandre Gramfort, Vincent Michel, Bertrand Thirion, Olivier
  Grisel, Mathieu Blondel, Peter Prettenhofer, Ron Weiss, Vincent Dubourg, Jake Vanderplas,
  Alexandre Passos, David Cournapeau, Matthieu Brucher, Matthieu Perrot, and Édouard Duch-
  esnay. Scikit-learn: Machine learning in Python. Journal of Machine Learning Research, 12:
  2825–2830, 2011.

Luke S. J. Penner. Player archetypes within basketball: Optimizing roster composition to create a
  championship team. Frontiers in Sports and Active Living, 7:1639431, 2025. doi: 10.3389/fspor.
  2025.1639431.

Du Phan, Neeraj Pradhan, and Martin Jankowiak. Composable effects for flexible and accelerated
 probabilistic programming in NumPyro. arXiv:1912.11554, 2019.

James Piette, Sathyanarayan Anand, and Kai Zhang. Scoring and shooting abilities of NBA players.
  Journal of Quantitative Analysis in Sports, 6(1):Article 1, 2010. doi: 10.2202/1559-0410.1194.

Michael Pitt, David Chan, and Robert Kohn. Efficient Bayesian inference for Gaussian copula
 regression models. Biometrika, 93(3):537–554, 2006.

R. L. Plackett. A reduction formula for normal multivariate integrals. Biometrika, 41(3/4):351–360,
  1954. doi: 10.2307/2332716.

Cécile Proust-Lima, Viviane Philipps, and Benoit Liquet. Estimation of extended mixed models
  using latent classes and latent processes: The R package lcmm. Journal of Statistical Software,
  78(2):1–56, 2017. doi: 10.18637/jss.v078.i02.

                                                22
Girish Punj and David W. Stewart. Cluster analysis in marketing research: Review and suggestions
  for application. Journal of Marketing Research, 20(2):134–148, 1983.

Peter E. Rossi, Greg M. Allenby, and Robert E. McCulloch. Bayesian Statistics and Marketing.
  Wiley, 2005.

Judith Rousseau and Kerrie Mengersen. Asymptotic behaviour of the posterior distribution
  in overfitted mixture models. Journal of the Royal Statistical Society: Series B (Statistical
  Methodology), 73(5):689–710, 2011. doi: 10.1111/j.1467-9868.2011.00781.x.

Özge Sahin and Claudia Czado. Vine copula mixture models and clustering for non-Gaussian data.
 Econometrics and Statistics, 22:136–158, 2022. doi: 10.1016/j.ecosta.2021.08.011.

Luca Scrucca, Michael Fop, T. Brendan Murphy, and Adrian E. Raftery. mclust 5: Clustering,
  classification and density estimation using Gaussian finite mixture models. The R Journal, 8(1):
  289–317, 2016. doi: 10.32614/RJ-2016-021.

Alexander Shapiro. Rank-reducibility of a symmetric matrix and sampling theory of minimum trace
  factor analysis. Psychometrika, 47(2):187–199, 1982. doi: 10.1007/BF02296274.

Masaaki Sibuya. Bivariate extreme statistics, I. Annals of the Institute of Statistical Mathematics,
 11(3):195–210, 1960. doi: 10.1007/BF01682329.

Brian Skinner. The price of anarchy in basketball. Journal of Quantitative Analysis in Sports, 6(1):
  Article 3, 2010. doi: 10.2202/1559-0410.1217.

Charles South. A basketball paradox: Exploring NBA team defensive efficiency in a positionless game.
 Journal of Quantitative Analysis in Sports, 21(4):345–359, 2025. doi: 10.1515/jqas-2024-0010.

Sports Reference LLC. Basketball-Reference.com: NBA season totals, per-minute and advanced
  statistics, 2011–12 to 2025–26. https://www.basketball-reference.com/leagues/, 2026.
  Accessed October 2026.

Matthew Stephens. Dealing with label switching in mixture models. Journal of the Royal Statistical
 Society: Series B (Statistical Methodology), 62(4):795–809, 2000.

Aki Vehtari, Andrew Gelman, and Jonah Gabry. Practical Bayesian model evaluation using leave-
 one-out cross-validation and WAIC. Statistics and Computing, 27(5):1413–1432, 2017. doi:
 10.1007/s11222-016-9696-4.

Aki Vehtari, Andrew Gelman, Daniel Simpson, Bob Carpenter, and Paul-Christian Bürkner. Rank-
 normalization, folding, and localization: An improved R b for assessing convergence of MCMC
 (with discussion). Bayesian Analysis, 16(2):667–718, 2021.

Sumio Watanabe. Asymptotic equivalence of Bayes cross validation and widely applicable information
  criterion in singular learning theory. Journal of Machine Learning Research, 11(116):3571–3594,
  2010. URL https://jmlr.org/papers/v11/watanabe10a.html.

Michel Wedel and Wayne S. DeSarbo. A mixture likelihood approach for generalized linear models.
 Journal of Classification, 12(1):21–55, 1995.


                                                23
Michel Wedel and Wagner A. Kamakura. Market Segmentation: Conceptual and Methodological
 Foundations. Springer, 2nd edition, 2000.

Eliot Wong-Toi, Hou-Cheng Yang, Weining Shen, and Guanyu Hu. A joint analysis for field goal
  attempts and percentages of professional basketball players: Bayesian nonparametric resource.
  Journal of Data Science, 21(1):68–86, 2022.

Shaoliang Zhang, Alberto Lorenzo, Miguel-Angel Gómez, Nuno Mateus, Bruno Gonçalves, and
  Jaime Sampaio. Clustering performances in the NBA according to players’ anthropometric
  attributes and playing experience. Journal of Sports Sciences, 36(22):2511–2520, 2018. doi:
  10.1080/02640414.2018.1466493.




                                              24
                                             Appendix

A      Details of the Data and the Model
Panel construction. We compute per-36 rates from season totals (36×stat/minutes). Players
traded within a season contribute their combined row, assigned to their last team. The Basketball-
Reference player index supplies listed heights and weights. Weight for height is the standardized
residual of weight regressed on height (5.5 lb per inch). In the fifteen-season panel, assist rate
(AST%) and usage come from the advanced tables.

Fifteen seasons. For the two-era comparison in Section 6.3 and earlier seasons in Appendix G,
we build the same panel without contract data for 2011–12 to 2025–26. That panel includes 1,725
player-seasons in 2011–12 to 2015–16 and 1,851 in 2021–22 to 2025–26. Appendix I describes the
two-era model and its fit.

Contract years. The season ending in year E is a contract year for players in the summer E
free-agent class (unrestricted or restricted, whatever followed) or holding an exercised or declined
next-season option. Qualifying options are player, early-termination or mutual options, or team
options outside a rookie-scale contract, since rookie-scale options are decided before the season. An
option settled by an in-season extension does not count, whereas an exercised option still counts even
if the player is later released from his contract (waived or bought out). Released players, however,
are not in the free-agent class. Free-agent classes and options come from Hoops Rumors’ tracker,
lists and option posts (Hoops Rumors, 2026), releases from Basketball-Reference’s transaction pages
(Sports Reference LLC, 2026) and in-season extensions from the NBA’s player-movement record
(National Basketball Association, 2026).

Parameterization. Each correlation matrix has the prior Rm = Lm L⊤        m . To form Lm , we take a
unit-diagonal lower-triangular matrix with independent N (0, 1) entries below the diagonal and scale

Table 2: The twelve statistics and their transformations. Counts are season totals; FGA, FTA and 3PA are
field-goal, free-throw and three-point attempts. Definitions follow Sports Reference LLC (2026).

Statistic           Definition                                           Transformation
Per-36 rates: PTS, points, assists, offensive and defensive rebounds,    log{36(count + 0.5)/minutes}
AST, ORB, DRB, steals, blocks and turnovers per 36 minutes
STL, BLK, TOV
USG%               usage rate: estimated share of the team’s plays       logit
                   used by the player while on the floor
TS%                true shooting percentage:                             logit
                   points/{2(FGA + 0.44 FTA)}
3PAr               three-point attempt rate: share of field-goal         log{(3PA+0.5)/(FGA−3PA+0.5)}
                   attempts taken from three
FTr                free-throw rate: free-throw attempts per field-goal   log{(FTA + 0.5)/(FGA + 0.5)}
                   attempt
BPM                box plus-minus: estimated points per 100              none
                   possessions above a league-average player


                                                   25
its rows to unit length. NUTS samples all parameters on an unconstrained scale, leaving weight
coefficients, role means, level shifts and minutes exponents untransformed. It samples role standard
deviations on the log scale and each correlation matrix Rm through the below-diagonal entries that
form Lm .

Calibration of the margins. The fitted margins are calibrated. We check them by the probability
integral transform (PIT) of each observed statistic under its posterior predictive margin, averaged
over 200 posterior draws. For every statistic, the central 90% predictive intervals hold 90% to 92%
of the estimation values and 89% to 92% of the held-out values. Within thirds of minutes and
of height, coverage is 89% to 94%. Within each role, with every estimation season weighted by
its posterior probability of the role, the role’s own margins give 90% intervals that hold at least
88% of the values. The one exception is the star creators, a role of about 55 membership-weighted
player-seasons, where coverage is 83% for assists and 82% for BPM.

Second stage. The Gaussian copula (2.7) cannot express tail dependence (Proposition C.1 in
Appendix C). Mixtures with copulas inside their components have been fitted for clustering (Kosmidis
and Karlis, 2016; Sahin and Czado, 2022). Here we examine within-role dependence in a second
stage, in the spirit of inference functions for margins (Joe, 2014). Each role’s pseudo-observations
are its standardized residuals at the posterior mode mapped by Φ. We choose pair copulas from
the Gaussian, Student t, Clayton, Gumbel, Frank, Joe and BB1 families and their rotations by
a Bayesian information criterion weighted by each player-season’s posterior membership. On the
six-role fit, an extended vine adds first-tree families that lower this criterion. It improves the
criterion over the Gaussian vine among rim protectors (44.4), connectors (19.3), star creators (18.9)
and skilled bigs (12.2). In contrast, the improvement is about 4 in perimeter scorers and floor
spacers. The largest tail coefficient (0.48, upper tail) joins assists and turnovers among skilled bigs.
Appendix D gives the selection rule, the copula correlations of each branch and the pair copulas of
three trade-offs in every role.

Software. We implement the model in Python with JAX, running NUTS in NumPyro (Phan
et al., 2019). Pair copulas and vines use pyvinecopulib (Nagler and Vatter, 2026). The comparison
methods in Appendix F use scikit-learn (Pedregosa et al., 2011) and SciPy.


B     Estimation and Model Choice
Regrouping restarts against more starts. Without regrouping restarts, Algorithm 1 ends
below the regrouped mode for every candidate structure in Section 5.1 (Table 3). The best of 16
starts agrees with that mode at an adjusted Rand index of only 0.23 to 0.55. The best of 128 starts
agrees at 0.28 to 0.55. On one core, 128 starts take 9 to 22 minutes, while 16 starts followed by
regrouping take 1.5 to 17 minutes.

Sampling and relabeling. Starting at the mode θb with a small jitter, the four chains of Section 3
adapt the step size and a diagonal mass matrix during warm-up (target acceptance 0.8, maximum tree
depth 8). We relabel each draw by matching its branches to those of θb with the Hungarian algorithm
on the role means and then its roles within each branch. We re-express weight coefficients against
the reference categories and average the memberships (2.9) over 400 thinned draws (Algorithm 3).

                                                  26
Table 3: Mode search on the NBA data: k-means starts against regrouping restarts. The best of the first 16,
30 and 128 anchored k-means starts of Algorithm 1, without the regrouping restarts: its log posterior below
the mode that Algorithm 1 reaches from the first 16 starts, and the adjusted Rand index (ARI) between the
classification of the best of 128 starts and that of the mode. Times on one core while other jobs ran on the
same server; Table 1 times the mode search on an idle server.

                                   Gap to the mode, best of         ARI with          Seconds
         Structure             16 starts   30 starts   128 starts   the mode   128 starts   Algorithm 1
         2+1+1                      5.3         5.3          5.3        0.55         515             89
         2+2+1                     23.2        23.2         23.2        0.42         818            181
         2+2+2                     45.4        45.4         45.4        0.40         986            242
         3+2+1, guards split       26.7        26.7         26.7        0.28         944            540
         3+2+1, bigs split         93.5        65.5         65.5        0.39         973            589
         3+2+2                     94.6        94.6         83.8        0.28       1,251          1,003
         3+3+1                     87.8        71.0         68.4        0.35       1,337            664



After relabeling, the chains of the paper’s model converge in all 591 parameters with no divergent
transitions (Table 4). Split R b is at most 1.02, while bulk and tail effective sample sizes are at
least 219 and 720. For the log posterior, split R
                                                b is 1.006 with effective sample size 1,191. In these
chains, 24% of transitions reach the maximum tree depth, whereas none do in the refits below with
maximum depth 10.

Choosing the structure. Section 5 compares structures by WAIC among runs meeting a selection
rule that pairs convergence checks with the role-size conditions of Algorithm 2. Convergence requires
Rb ≤ 1.05 and effective sample size at least 100 for the log posterior. Every role must have posterior
mean share at least 3% of player-seasons and fall below 1% in at most 5% of posterior draws.
Standard errors of WAIC differences sum pointwise differences over each player’s seasons, treating
the 569 players as independent. Table 5 lists every value. Share thresholds up to 3.7% select the

Algorithm 3 Posterior sampling and relabeling
Input: the mode θb of Algorithm 1
 1: for chains c = 1, . . . , 4, in parallel do
 2:    start at θb with a small jitter; run NUTS on the unconstrained parameters: 1,000 warm-
       up iterations that adapt the step size and a diagonal mass matrix (target acceptance 0.8,
       maximum tree depth 8), then 1,000 retained draws
 3: end for
 4: check convergence on quantities that do not depend on the labels: split R b and effective sample
    sizes of the log posterior and of the total log-likelihood
 5: for every draw θ (t) do
 6:    match its branches to those of θb by the Hungarian algorithm on the role means, then its roles
       within each branch; permute θ(t) accordingly, re-expressing the weight coefficients against the
       reference categories
 7: end for
 8: check the convergence of every parameter of the relabeled draws; average the memberships (2.9)
    over 400 thinned draws


                                                       27
Table 4: Convergence of the paper’s model. The 3+2+1 model’s 591 parameters after relabeling each draw
to the mode (four chains of 1,000 retained draws): largest split R
                                                                 b and smallest bulk and tail effective sample
sizes in each block of parameters (Vehtari et al., 2021). No transition diverged.

  Parameters                                Number      Largest R
                                                                b   Smallest bulk ESS     Smallest tail ESS
  Branch weights                                   6        1.008                  537                1,174
  Role weights                                    15        1.004                  900                1,707
  Role means                                      72        1.015                  255                  830
  Role spreads                                    72        1.022                  219                  720
  Copula correlations (Cholesky factors)         198        1.012                  294                  993
  Minutes exponents                               12        1.003                  728                1,827
  Size and career shifts                         216        1.013                  413                  946
  All                                            591        1.022                  219                  720


bigs-split 3+2+1, while only 3.8% and 3.9% select 2+2+1. A 5% threshold would exclude the star
role and select 2+2+2.

Where the covariates belong. By WAIC (Table 5), career covariates belong in both margins
and role weights (Murphy and Murphy, 2020). The fit trails the paper’s model by 206 (SE 35) with
them in the margins only and by 479 (59) without them. The run with career covariates in the
role weights only fails the selection rule because its chains do not converge (R b of 3.00) and one role
empties. With career covariates in the role weights, the fit also trails by 378 (68) without size in the
branch weights and by 656 (77) without it in the margins. Appendix F scores covariate placements
on the held-out season.

Prior on the average role weights. Refitting the paper’s model with concentrations 1.5 and
4 (full search and NUTS) does not change it. Role shares move by at most 0.3 percentage points,
and the star role stays among the bigs (3.7% and 3.8% of player-seasons). Expected log predictive
density changes by −2.2 and +2.0 units.

The parts of the marginal likelihood. Removing or replacing any part of Algorithm 2 shifts
the log Bayes factor of 3+2+1 over 2+2+1 from 8.6 (Table 6). It becomes 38.7 without the prior’s
normalizing constant, 2.5 with relabeled copies counted as log c(s) instead of by their masses and 6.6
with the Laplace approximation replacing bridge sampling. A warp built from the draws’ covariance
instead of the Hessian gives 19.9. It spreads the six split estimates over 14.4 and 17.3 log units in
the bigs-split and 2+2+1 runs, against 1.7 and 0.5 for the Hessian warp. BIC prefers 2+2+1 by 5.6.

Computational cost. Figure 8 shows how the costs of Table 1 scale. The time for one log-
posterior and gradient evaluation grows linearly in the number of player-seasons up to 8,000, beyond
which the arrays outgrow the processor’s cache. In the number of statistics, this time grows close to
quadratically above a fixed overhead of about 0.5 ms (0.53 ms for d = 2, 1.16 ms for d = 12). In
panel b, the Hermite series of Proposition 4.1 gives every reported-scale correlation within 10−12 in
0.20 s, while Monte Carlo needs 107 draws per pair and 62 s for an error of 3 × 10−4 .




                                                       28
Table 5: Posterior comparison of structures and covariate placements. Estimation seasons (N = 1,474). Top:
structures with size and the career covariates in the weights and the margins. Bottom: placements of the
covariates in the paper’s structure. ∆elpd: paired WAIC difference in expected log predictive density against
the paper’s model (standard error over players; higher is better); “Min. role”: smallest posterior mean share
of a role; “Empty”: share of draws in which some role holds less than 1% of player-seasons. The run with the
career covariates in the role weights only does not converge, so its WAIC is shown for completeness only.

                                        Size             Career
Model                            weights margins weights     margins    WAIC ∆elpd (SE)       R
                                                                                              b Min. role Empty
Structures
  3+2+1, bigs split (paper’s        ✓         ✓        ✓         ✓      27,795          — 1.006      3.8%    0%
    model)
  2+2+1                             ✓         ✓        ✓         ✓      27,911    −58 (26) 1.001     3.9%     0%
  3+2+1, guards split               ✓         ✓        ✓         ✓      27,837    −21 (50) 1.014     1.8%   0.5%
  3+2+2                             ✓         ✓        ✓         ✓      27,869    −37 (37) 1.161     3.9%    10%
  3+3+1                             ✓         ✓        ✓         ✓      27,902    −53 (35) 2.753     3.8%    67%
  2+2+2                             ✓         ✓        ✓         ✓      28,240   −223 (45) 1.023     7.0%     0%
  2+1+1                             ✓         ✓        ✓         ✓      28,403   −304 (67) 1.750     4.1%     0%
  Flat, K = 3                     one set of weights on size and career 28,768   −487 (68) 1.003    14.8%     0%
Covariate placement in the 3+2+1 structure
  Career in the margins only        ✓         ✓                  ✓      28,207   −206 (35) 1.004     3.1%    0%
  Career in role weights; size in             ✓        ✓                28,550   −378 (68) 1.002     5.0%    0%
    margins only
  Career in the role weights only   ✓         ✓        ✓                28,652   −429 (98) 2.996     0.2%   100%
  No career covariates              ✓         ✓                         28,753   −479 (59) 1.002     3.1%     0%
  Career in role weights; size in   ✓                  ✓                29,107   −656 (77) 1.003     5.9%     0%
    weights only




Table 6: The parts of the marginal likelihood. The bigs-split 3+2+1 run against 2+2+1 on the estimation
seasons, with one part of Algorithm 2 removed or replaced.

          Computation                                             Log Bayes factor of 3+2+1 over 2+2+1
          As in Algorithm 2                                                                         8.6
          Without the prior’s normalizing constant                                                 38.7
          Relabeled copies counted as log c(s)                                                      2.5
          Laplace approximation in place of bridge sampling                                         6.6
          Warp from the draws’ covariance, not the Hessian                                         19.9
          −BIC/2 in place of the log marginal likelihood                                           −5.6




                                                        29
 a                                                                                b
  Milliseconds per evaluation




                                                                                      Root mean squared error
                                100                                                                                                 3        4
                                                                                                                      0           10    10                       5
                                            3+2+1 (K = 6)                                                        10                                         10            6         7
                                 25                                                                                                                                      10        10
                                                                                                                      -3
                                                                                                                10
                                            3+3+3 (K = 9)
                                 5                                                                                    -6
                                                                                                                10                      Reported statistics (396 pairs)
                                                                                                                      -9
                                                                                                                                        Season counts at 500 minutes (126 pairs)
                                 1                                                                              10                                      -12
                                                                                                                           Hermite series, error below 10
                                                                                                                     -12
                                0.2                                                                             10
                                      250        1,000       4,000      16,000                                                  0.01             0.1                 1        10    100
                                                     Player-seasons N                                                                        Seconds for all pairs


Figure 8: Cost of the posterior computation. One core of the server. (a) Milliseconds per evaluation of the
log posterior with its gradient against the number of player-seasons, resampled from the estimation seasons,
for K = 6 and K = 9 roles; the dashed line has slope one. (b) Root mean squared error against seconds for
the Pearson correlations of all within-role pairs, by Monte Carlo with 103 to 107 draws per pair and by the
Hermite series of Proposition 4.1 (certified error below 10−12 ).




                                                                                 30
C     Proofs and Further Results
Proof of Proposition 4.1. (a) Kendall’s τ and Spearman’s ρS are invariant under increasing
maps of either coordinate, and for a bivariate normal pair with correlation r they equal π2 arcsin r
and π6 arcsin 2r (Kruskal, 1958).
   (b) Mehler’s expansion of the bivariate normal density in Hermite polynomials gives
                                                                      X
                                       Cov{g(Z1 ), h(Z2 )} =                rn an bn ,
                                                                     n≥1

and Parseval’s identity gives n≥1 a2n = σg2 and n≥1 b2n = σh2 . With αn = an /σg and βn = bn /σh ,
                                 P                        P

the Cauchy–Schwarz inequality gives |ρP (r)| = | n rn αn βn | ≤ |r| n |αn βn | ≤ |r|, the maximal-
                                                      P                  P

correlation property of the normal distribution (Gebelein, 1941; Lancaster, 1957). For increasing g
and h, ∂r E{g(Z1 )h(Z2 )} = E{g ′ (Z1 )h′ (Z2 )} ≥ 0 (Plackett, 1954), with distributional derivatives for
step functions, so ρP is nondecreasing. The same inequality applied to the tail of the series gives
the truncation bound
            X                          X           1/2  X         1/2          X                 X
                  rn αn βn ≤ |r|N +1          αn2              βn2          ,            αn2 = 1 −         a2n /σg2 .
            n>N                         n>N             n>N                       n>N                n≤N

    (c) C = q≥1 1{exp(µ + sZ) ≥ q} = q≥1 1{Z ≥ cq }, and c∞ Hen (z)φ(z) dz = φ(c)Hen−1 (c)
             P                                      P                               R

for n ≥ 1.
    (d) The law of total covariance, first over the roles given the player-season and then over
player-seasons.                                                                              □

Proof of Proposition 4.2. Within a class the statistics are independent, so every measure of
dependence between two of them is zero. Given x, the law of total covariance splits the covariance
into g wg (x)Dg (x), which is diagonal and positive semidefinite, and g wg (x)dg d⊤
     P                                                                   P
                                                                   P                  g , where dg is
the deviation of class g’s mean from the overall mean. Because g wg (x)dg = 0, the second part
has rank at most the number of classes with positive weight minus one. Let the minimum rank
mr(Σ) be the smallest rank of Σ − D over diagonal D ⪰ 0 with Σ − D ⪰ 0. Reproducing Σℓ
requires Σℓ = D + B in this form, so the number of classes is at least 1 + mr(Σℓ ). The smallest
rank of Σ − D over all real diagonal D is at most mr(Σ), and for almost every d × d covariance
matrix it is at least Ledermann’s bound ϕ(d) = {2d + 1 − (8d + 1)1/2 }/2 (Ledermann, 1937; Shapiro,
1982). For d = 12, ϕ(12) = 7.58, so mr ≥ 8 and at least 9 classes are needed. Scaling by the minutes
preserves the minimum rank: mr(Di ΣDi ) = mr(Σ).                                                   □

Proof of Proposition 4.3. (a) Within a class and given x, the latent pair (cgj +U +εj , cgj ′ +U +εj ′ )
is bivariate normal with covariance 1 and variances 1 + σj2 and 1 + σj2′ , so its correlation is αj αj ′ ;
a statistic that does not load (σj → ∞) has αj = 0, the boundary of the range. Kendall’s τ and
Spearman’s ρS are invariant under the increasing Hj , so they are those of a bivariate normal pair
with nonnegative correlation. The product over three statistics is αj2 αj2′ αj2′′ ≥ 0; in any one-factor
model with loadings lj of either sign it is lj2 lj2′ lj2′′ ≥ 0, so reversing the coding of a statistic does not
change it.
    (b) Yj = Hj {µg + x⊤ (β + γj ) + Vj } with Vj = U + εj ∼ N (0, 1 + σj2 ) in every class, and Hj is
increasing.


                                                          31
    (c) Given x, every Yj is a nondecreasing function of (µG , U, ε1 , . . . , εd ), where G is the class. These
variables are independent, because the class depends on x only through its probabilities. Independent
variables are associated, and nondecreasing functions of associated variables are associated (Esary
et al., 1967).                                                                                                □
                                                2
    With class-specific latent variances ωg (the option nwg = TRUE of multlcmm), part (a) holds with
latent correlations ωg2 {(ωg2 + σj2 )(ωg2 + σj2′ )}−1/2 , while parts (b) and (c) do not: normal distributions
with different variances are not stochastically ordered.

Tail dependence. The next result shows that a finite mixture has no tail dependence whenever
each statistic is a nondecreasing function of a Gaussian variable, with correlations below one.
Because the copula mixture has this form, the second stage of Appendix A examines the tails of
each role with pair copulas (Appendix D).
Proposition C.1 (Tails). Let each statistic be a nondecreasing function of its own coordinate
of a Gaussian vector, with the functions and the correlations allowed to differ by class and every
correlation below one. Then the upper and lower tail-dependence coefficients of every pair of
statistics are zero within each class and in every finite mixture of the classes.

Proof of Proposition C.1. Within a class this is the Gaussian case (Sibuya, 1960). For a finite
mixture with class weights πc , let Xk = hck (Zk ) in class c, with hck nondecreasing and corr(Z1 , Z2 ) =
ρc < 1. Let qk be the mixture’s u-quantile of Xk and pck = P(Xk > qk | c); because πc pck ≤ 1 − u,
pck → 0 as u → 1. The event {Xk > qk } is {Zk > ack } with Φ̄(ack ) = pck , where Φ̄ = 1 − Φ. On
the joint event, (Z1 + Z2 )/2 ∼ N {0, (1 + ρc )/2} exceeds xc = mink ack = Φ̄−1 (maxk pck ). With
κc = {2/(1 + ρc )}1/2 > 1 and πc Φ̄(xc ) ≤ 1 − u,
                                   P(X1 > q1 , X2 > q2 ) X Φ̄(κc xc )
                                                        ≤             .
                                         1−u              c Φ̄(xc )

Every xc → ∞, and Φ̄(κx)/Φ̄(x) → 0 for κ > 1, so the upper coefficient is zero; the same argument
for (−X1 , −X2 ) gives the lower one.                                                            □
    Both conditions are needed: an equal mixture of a comonotone and an independent normal
pair has upper coefficient 1/2, and a continuous scale mixture of normals such as the Student t has
positive coefficients.

Factor structures and Poisson log-normal layers. Propositions C.2 and C.3 cover two further
models that induce dependence through latent Gaussian variables.
Proposition C.2 (Factor structures). A within-class covariance ΛΛ⊤ + Ψ with q factors and
diagonal Ψ reproduces only a set of d × d correlation matrices of Lebesgue measure zero when
q < ϕ(d); for d = 12, every role needs q ≥ 8.
This dimension count underlies Proposition 4.2 (Ledermann, 1937; Shapiro, 1982), where ϕ(d) is
Ledermann’s bound from its proof.
Proposition C.3 (Poisson log-normal layers). If Yk | Λk ∼ Poisson(Λk ) with log Λ ∼ N (µ, Σ), the
correlation of Yj and Yk is (eσjk −1)mj mk /(vj vk )1/2 , with mk = eµk +σkk /2 and vk = mk +m2k (eσkk −1)
(Aitchison and Ho, 1989). It is smaller in magnitude than the latent correlation, is bounded below
by −e−s when both latent variances equal s, and changes with the means.

                                                      32
Covariate effects on the means of a Poisson log-normal layer therefore change its dependence, whereas
the copula mixture’s rank correlations do not depend on the covariates (Proposition 4.1(a)).


D      Dependence within Roles
Correlations of the fitted copulas. The three branches have distinct copula correlation matrices,
each shared by the roles in that branch (Figure 9). Points and usage correlate at 0.89 to 0.94 in
every branch. Assists and turnovers correlate at 0.69 among the guards, against 0.39 on the wings
and 0.51 among the bigs. Three-point and free-throw rates have correlation −0.66 on the wings,
compared with about −0.3 in the other two branches. Steals and blocks correlate at 0.40 among the
guards and 0.30 on the wings, but not among the bigs (0.01). Usage and true shooting are nearly
uncorrelated in every branch (−0.05 to 0.03).

Selection in the second stage. To examine departures from the Gaussian copula, the second
stage of Appendix A uses pseudo-observations from the posterior-mode role margins, weighted by
posterior memberships. For role ℓ, these are uiℓj = Φ(riℓj ), where riℓj = (yij − ηbiℓj )/(σbℓj e−α
                                                                                                  bj ei ) is
the standardized residual of statistic j under the role’s margin (2.6). For each role, we fit a copula
                                                                        P
density c(·; ϑ) by maximizing the membership-weighted log-likelihood i w   biℓ log c(uiℓ ; ϑ), where w   biℓ
is the posterior membership. We compare families using the weighted Bayesian information criterion
                                                                                N
                                                                                X                                                                N
                                                                                                                                                 X
                                                        BICℓ = −2                     w
                                                                                      biℓ log c(uiℓ ; ϑ)
                                                                                                      b + p log
                                                                                                           ϑ                                           w
                                                                                                                                                       biℓ ,                                                          (D.1)
                                                                                i=1                                                              i=1
                                                                                                                                                                                      P
where pϑ is the number of copula parameters. The effective sample size of a role is i w
                                                                                      biℓ . Counting
every player-season with positive weight would overstate the evidence and select heavy-tailed

                                     Guards                                                               Wings                                                                      Bigs
    USG% .9                                                                     .9                                                                     .9
                                                 perimeter scorers                                                              floor spacers                                                        star creators,
     TS% .4                                        and connectors               .3                                                                     .3                                          skilled bigs and
                                                                                                                                                                                                    rim protectors
      FTr .2 .3 .2                                                              .2    .2                                                                            .3
     AST .1 .3 −.2 .2                                                           .2    .2           .1                                                        .2
     TOV .3 .5 −.2 .3 .7                                                        .4    .5 −.1 .3          .4                                            .4    .5                 .5
     3PAr         −.2 .2 −.3 −.4 −.3                                            −.2 −.3            −.7         −.5                                                        −.3
     ORB −.1                                     −.4                            −.1 −.1            .2                −.4                                     −.2          .2 −.2 −.2 −.4
     DRB          .1                 .2    .2 −.2 .4                            .2    .2                       .2 −.1 .4                               .3    .3                       .3            .2
     BLK −.2                                            .3    .3                −.2                            .3 −.3 .4           .3                                           −.3 −.1 −.3 .3
     STL −.1             −.1         .2    .2 −.2 .3          .2    .4          −.2          −.2                                .2 −.1 .3                           −.1         .2    .2            .2
     BPM .5 .3 .6 .2 .3                                 .2    .3    .2    .3    .4    .2     .6          .1 −.2 .2                 .2    .2    .3      .5    .3     .5    .1    .4                        .3          .3
            PTS
                  USG%
                         TS%
                               FTr
                                     AST
                                           TOV
                                                 3PAr
                                                        ORB
                                                              DRB
                                                                    BLK
                                                                          STL


                                                                                PTS
                                                                                      USG%
                                                                                             TS%
                                                                                                   FTr
                                                                                                         AST
                                                                                                               TOV
                                                                                                                     3PAr
                                                                                                                            ORB
                                                                                                                                   DRB
                                                                                                                                         BLK
                                                                                                                                               STL


                                                                                                                                                       PTS
                                                                                                                                                             USG%
                                                                                                                                                                    TS%
                                                                                                                                                                          FTr
                                                                                                                                                                                AST
                                                                                                                                                                                      TOV
                                                                                                                                                                                            3PAr
                                                                                                                                                                                                    ORB
                                                                                                                                                                                                          DRB
                                                                                                                                                                                                                BLK
                                                                                                                                                                                                                      STL




                                                        Copula correlation
                                                                                −1                 −0.5                     0                 +0.5            +1


Figure 9: Copula correlations within each branch. Posterior mean correlation of each pair of transformed
statistics within a role of the branch, after the size and career shifts and the minutes scaling of the spreads
(the roles of a branch share one matrix), over 200 posterior draws. Values are printed where the 95% interval
excludes zero and |r| ≥ 0.1, and the other cells are faded toward grey; blue is positive and red negative.


                                                                                                         33
families for Gaussian data. We fit asymmetric families in the two rotations matching the sign of
the dependence. Closed-form tail   p coefficients are zero for the Gaussian and Frank copulas; for
the t copula they equal 2tν+1 {− (ν + 1)(1 − ρ)/(1 + ρ)} in both diagonal corners and the same
expression with −ρ in the off-diagonal corners. For the remaining families, they are 2−1/θ (lower)
for Clayton and 2 − 21/θ (upper) for Gumbel and Joe, while BB1 gives (2−1/(θδ) , 2 − 21/δ ), with
rotations moving the corners. Intervals for Kendall’s τ and the tail coefficients come from resampling
players over 200 bootstrap replicates, re-selecting the family each time. Support for a tail is the
share of resamples whose selected copula has a tail coefficient above 0.05 in that corner. For joint
dependence, the extended vine (Aas et al., 2009; Dißmann et al., 2013) starts from the Gaussian
vine and scans first-tree edges in order of their best family’s BIC gain. That family enters whenever,
with all parameters refitted, it lowers the BIC of the whole vine, so the Gaussian vine is a special
case.

Pair copulas. Of three within-role trade-offs, only assists and turnovers show a clear tail, among
skilled bigs and rim protectors; usage and true shooting are nearly unrelated, and three-point and
free-throw rates trade off (Table 7, Figure 10). These copulas describe variation across player-seasons
within a role, not within-player changes as usage varies. Reported tails are read against the spurious
tails that the selection produces in simulation, on 1% to 28% of Gaussian control edges (Appendix E).
Whether using more possessions lowers shooting efficiency is a long-standing question in basketball
analytics (Oliver, 2004; Skinner, 2010; Goldman and Rao, 2011). Usage and true shooting are
unrelated league-wide (Kendall’s τ = −0.03) and stay nearly so within every role once role, size,
career and minutes are accounted for (τ from −0.08 to 0.05). Perimeter scorers keep a slightly
positive relation (0.05 [0.02, 0.10]), and only among rim protectors does higher usage go with slightly
lower efficiency (−0.08 [−0.17, −0.01]). No role shows a tail where the highest-usage players keep
or lose efficiency. Assists and turnovers rise together in every role (τ = 0.23 to 0.48). Among skilled
bigs and rim protectors, Gumbel copulas place this dependence in the upper tail (tail coefficients
0.48 and 0.29, supported in 152 and 162 of 200 resamples). Their heaviest passers thus tend to be
their heaviest turnover makers as well. At the same τ (0.39), a Gaussian copula would understate
joint extremes. When a skilled big’s assists exceed the 0.99 quantile, his turnovers do too with
probability 0.48 under the fitted Gumbel copula and 0.17 under the Gaussian. Three-point and
free-throw rates trade off in every role (τ = −0.13 to −0.46, against −0.44 league-wide). Among
rim protectors, those who take the most threes may draw the fewest fouls, though the evidence for
this tail is weak (rotated Clayton copula, tail coefficient 0.09, supported in 108 of 200 resamples).

Joint copulas. Beyond individual pairs, joint dependence departs clearly from the Gaussian
copula in four of the six roles (Appendix A). Among rim protectors, the extended vine adds seven
first-tree families. Three capture upper tails: assists and turnovers (0.29), offensive and defensive
rebounds (0.39) and points and BPM (0.35). Four other edges take Frank copulas, which concentrate
dependence in the middle of the distribution. Among connectors, a single Frank copula between
free-throw and three-point rates improves the criterion by 19.3. Among star creators, the six added
families rest on about 55 membership-weighted player-seasons. Box-score accounting identities
explain much of the Gaussian core. Within every role, with player-seasons weighted by their
memberships, points and usage are almost exact linear functions of the other transformed statistics
(R2 between 0.98 and 0.99). This is because points equal twice the product of true shooting and
shooting possessions, and usage counts those possessions plus turnovers. BPM, a regression on the


                                                  34
Table 7: Pair copulas of three trade-offs. Kendall’s τ of the pair copula selected by weighted BIC (D.1),
with a 95% player-bootstrap interval, and the tail coefficient where the selected family has one above 0.05
(UU: both high; HL: first high, second low), with the number of the 200 bootstrap resamples that support a
tail in that corner, printed under the τ of the pair.

Role                USG% – TS%                    AST/36 – TOV/36              3PAr – FTr
Perimeter scorers   0.05 [0.02, 0.10]             0.48 [0.45, 0.50]            −0.22 [−0.26, −0.16]
Connectors          −0.04 [−0.10, 0.02]           0.47 [0.44, 0.51]            −0.26 [−0.33, −0.19]
Floor spacers       0.04 [−0.04, 0.09]            0.25 [0.20, 0.31]            −0.46 [−0.49, −0.43]
Star creators       −0.03 [−0.14, 0.14]           0.42 [0.31, 0.56]            −0.32 [−0.43, −0.20]
Skilled bigs        0.01 [−0.08, 0.08]            0.39 [0.34, 0.46]            −0.18 [−0.25, −0.10]
                                                  UU tail 0.48, 152/200
Rim protectors      −0.08 [−0.17, −0.01]          0.23 [0.12, 0.33]            −0.13 [−0.29, −0.06]
                                                  UU tail 0.29, 162/200        HL tail 0.09, 108/200


box score, follows the other statistics less closely (R2 0.73 to 0.95).




                                                    35
                        Perimeter scorers      Connectors        Floor spacers          Star creators        Skilled bigs        Rim protectors

                        Clayton 180°        Frank               Clayton               Clayton 270°        Clayton               Clayton 270°
                        τ = +0.05           τ = −0.04           τ = +0.04             τ = −0.03           τ = +0.01             τ = −0.08
 True shooting




                    2

                    0

                   −2

                                                                       Usage
                        Gaussian            Gaussian            Gaussian              Gaussian            Gumbel                Gumbel
                        τ = +0.48           τ = +0.47           τ = +0.25             τ = +0.42           τ = +0.39             τ = +0.23
                                                                                                          upper tail 0.48       upper tail 0.29

                    2
 Turnovers




                    0

                   −2

                                                                       Assists
                        Frank               Frank               Gaussian              Frank               Gaussian              Clayton 90°
                        τ = −0.22           τ = −0.26           τ = −0.46             τ = −0.32           τ = −0.18             τ = −0.13
                                                                                                                                high–low tail 0.09
 Free-throw rate




                    2

                    0

                   −2

                          −2        0   2     −2        0   2     −2        0    2      −2        0   2     −2        0     2     −2      0       2
                                                                   3-point rate



Figure 10: Pair copulas within roles. Dots are the members of each role (membership at least 0.5) on
the normal-score scale of the fitted margins, with the few beyond ±3 drawn at the edge; contours are the
density of the pair copula selected by weighted BIC, drawn at the boundaries of its highest-density regions of
probability 25%, 50%, 75% and 95% and labeled with its family, its rotation in degrees where it has one, and
Kendall’s τ . Where τ is near zero every family is close to independence, so the selected family matters little.


E                   Simulation Study
Design. Each replicate of the Section 5.2 simulation study resamples covariates (size, career,
minutes) from the panel for training and test sets of N = 1,500 player-seasons each. In the first
three scenarios, we write each role’s Gaussian copula as a Gaussian R-vine and replace two first-tree
edges, where they occur, preserving Kendall’s τ . The edge between assists and turnovers becomes a
Gumbel copula (upper tail, coefficient 0.33 to 0.58). The edge between three-point and free-throw
rate becomes a 90-degree rotated Clayton copula (off-diagonal corner tail, 0.30 to 0.66 in the four
roles where it occurs). We fit the comparison methods of Appendix F and the six ablations (using
Algorithm 1) to the training set and score them on the test set at one fitted value. In the first two
scenarios, every replicate also runs the full procedure: 16 penalized-likelihood starts with regrouping
restarts, mode alignment to the truth and two NUTS chains of 500 warm-up and 500 retained


                                                                                 36
iterations. It then obtains memberships from 100 draws and runs the second-stage copula analysis.

Results of the full procedure. In these two scenarios, the chains converge in every replicate
 b ≤ 1.05; Table 8). Classification with the true parameters gives an ARI of 0.75 as fitted and 0.94
(R
with separated roles. Estimated roles reach median ARIs of 0.72 and 0.93; branches reach 0.77 and
0.95. The 95% intervals for the weight and level-shift coefficients cover the truth in 87% to 97% of
replicates. The second stage detects tails on 80% to 88% of injected edges. Bias is at most 0.01 in
τ and 0.04 to 0.09 downward in the tail coefficient. The second stage also flags spurious tails on
1% to 28% of Gaussian control edges, most often between turnovers and usage. The extended vine
includes 62% to 83% of injected edges and at most 17% of control edges.

Every method. The reference rows of Table 9 show that roles carry the gain. One population
with the model’s covariates trails by 1.12 to 2.69 per player-season. Six k-means classes as fixed
roles of the within-role model trail by 0.53 to 0.87.

Regrouping restarts. Without regrouping restarts, k-means starts often end more than one unit
of log posterior below the Algorithm 1 mode. Across the four scenarios, the best of the first 16
starts falls short in 82%, 92%, 80% and 100% of replicates, by 28 to 518 units on average. The best

Table 8: Simulation study: the full procedure. Fifty replicates per scenario, each with 1,500 player-seasons,
from the paper’s model at its posterior mode (as fitted) and with every role’s spread multiplied by 0.6
(separated). ARI: adjusted Rand index between the estimated and the true classifications, as a median
with the 10th and 90th percentiles over replicates. Coverage: share of 95% posterior intervals that hold
the true coefficient. Tails: share of injected edges on which the second stage selects a family with a tail
coefficient above 0.05 in the injected corner, and the mean estimated coefficient against the true one; the
assists–turnovers edge is injected in all six roles and the three-point–free-throw edge in four. Spurious tails:
share of the edges of three Gaussian control pairs, over replicates and roles, with a tail in any corner (range
over the pairs). The last two rows give the share of edges that the extended vine takes in, for each injected
pair and as a range over the control pairs.

                                                                               As fitted           Separated
Converged replicates (R b ≤ 1.05)                                                 50/50               50/50
ARI, roles: estimated                                                       0.72 [0.70, 0.74]   0.93 [0.92, 0.95]
ARI, roles: true parameters                                                        0.75                0.94
ARI, branches: estimated / true parameters                                     0.77 / 0.81         0.95 / 0.95
Replicates with role ARI > 0.85                                                    0%                 100%
Coverage, branch weights (4 coefficients)                                         95.0%               96.5%
Coverage, role weights (12 coefficients)                                          87.0%               89.7%
Coverage, size and career level shifts (216 coefficients)                         94.6%               95.1%
Assists–turnovers tail (Gumbel): detected                                         79.7%               88.0%
  estimate vs truth                                                           0.37 vs 0.46        0.42 vs 0.46
Three-point–free-throw tail (Clayton): detected                                   80.0%               87.0%
  estimate vs truth                                                           0.30 vs 0.40        0.36 vs 0.40
Spurious tails on Gaussian control edges                                         1–21%               4–28%
Injected edges entering the extended vine                                      76%, 62%            83%, 66%
Control edges entering the extended vine                                          0–7%               0–17%




                                                       37
of 128 starts falls short in 48% and 88% of replicates as fitted and separated. Averaged over all
replicates, these searches describe test sets worse by 0.02 to 0.37 per player-season.

Recovery of the structure. We simulate twenty replicates from the paper’s 3+2+1 model and
twenty from the 2+2+1 fit (Section 5.1), both as fitted and with the same injected tails, each with
1,500 player-seasons. Each replicate runs Algorithms 1 and 2 with the Appendix B sampler (four
chains of 500 warm-up and 500 retained iterations) for 2+1+1, 2+2+1, 3+2+2 and 3+2+1 from
both orders of its branches. The posterior over structures picks the true structure in all 20 replicates
from either truth, with mean posterior probability 1.00 (Table 10). So do WAIC with the selection
rule, BIC at the modes and the three variants of Algorithm 2 in Section 5.1. Without the role-size
conditions, the posterior picks the true structure in 1 of 20 replicates from 3+2+1 and none of 20
from 2+2+1. Runs of overfitted structures empty a role in nearly every draw, so their six bridge
estimates spread over hundreds to thousands of log units. For the true structures, these estimates
lie within 0.4 log units of each other in nine replicates of ten.




                                                  38
Table 9: Simulation study: every method. Means over 50 replicates per scenario. ∆: held-out log density
per player-season minus the two-tier model’s; ARI: adjusted Rand index of the method’s classes with the
true roles on the training sets.

                                                         As fitted     Separated        No shifts     Independent
        Method                                               ∆ ARI        ∆ ARI           ∆ ARI          ∆    ARI
        Two-tier model
          Two-tier copula mixture                            — 0.72       — 0.93          — 0.65         —    0.78
        Ablations
          Covariates in the weights only                −0.72   0.56   −1.73    0.82    0.11   0.67   −0.79   0.38
          Covariates in the margins only                −0.33   0.61   −0.39    0.90   −0.31   0.49   −0.33   0.66
          No size or career covariates                  −1.16   0.62   −2.20    0.82   −0.22   0.57   −1.25   0.67
          One tier: one logit over six roles            −0.26   0.67   −0.21    0.93   −0.25   0.59   −0.27   0.74
          Independence within roles                     −3.49   0.36   −3.71    0.84   −3.35   0.27    0.09   0.79
          A copula for every role                       −0.17   0.68   −0.17    0.90   −0.24   0.56   −0.20   0.68
        Latent process clustering
          Latent process mixture, BIC                   −4.22 0.02 −6.11 0.35 −4.02 0.00 −1.35                0.25
        Listed positions
          Positions as fixed roles                      −1.29 0.09 −2.37 0.09 −1.11 0.09 −1.08                0.09
          One Gaussian per position                     −1.76 0.09 −3.29 0.09 −1.12 0.09 −1.58                0.09
        Published clusterings, refitted
          Mixture with height, BIC (Kalman & Bosch)     −1.05   0.24   −1.52    0.76   −0.50   0.28   −0.92   0.52
          Mixture with height, K = 9 (Kalman & Bosch)   −1.13   0.29   −2.08    0.55   −0.59   0.32   −0.90   0.44
          k-means, K = 7 (Gong & Chen)                  −1.51   0.29   −2.50    0.55   −0.60   0.26   −1.46   0.47
          k-means, K = 5 (Piette et al.)                −1.52   0.30   −2.68    0.46   −0.58   0.27   −1.47   0.42
          k-means, K = 9 (Penner)                       −1.54   0.26   −2.49    0.47   −0.64   0.23   −1.52   0.38
          t-copula mixture, BIC (Liu & Yu)              −1.91   0.19   −2.79    0.73   −0.91   0.14   −1.85   0.22
          Gaussian mixture, BIC (Lutz)                  −1.56   0.30   −2.39    0.78   −0.55   0.31   −1.40   0.58
          Archetypal analysis, K = 4 (Eugster)          −1.60   0.24   −2.78    0.43   −0.63   0.22   −1.55   0.32
          Gaussian mixture, K = 10 (Lutz)               −1.71   0.26   −2.90    0.51   −0.75   0.24   −1.35   0.43
          Body and experience classes (Zhang et al.)    −1.61   0.06   −3.13    0.06   −1.01   0.06   −1.46   0.06
          Fuzzy c-means, K = 11 (South)                 −2.08   0.28   −3.11    0.39   −1.33   0.18   −2.10   0.17
        Reference rows
          k-means classes as fixed roles                −0.75   0.31   −0.87    0.59   −0.53   0.27   −0.65   0.49
          Mixture of statistics and covariates          −1.15   0.09   −2.25    0.19   −0.92   0.09   −2.08   0.10
          One population, no roles                      −1.39   0.00   −2.69    0.00   −1.15   0.00   −1.12   0.00
          One Gaussian, no roles                        −2.34   0.00   −4.19    0.00   −1.37   0.00   −2.13   0.00




Table 10: Recovery of the structure. Twenty replicates per true structure, each with 1,500 player-seasons,
and five candidate runs per replicate (2+1+1, 2+2+1, 3+2+2 and 3+2+1 from both orders of its branches):
the share of replicates in which each criterion picks the true structure.

                                                                               True structure
                      Criterion                                                2+2+1     3+2+1
                      Posterior over structures (Algorithm 2)                   100%       100%
                        without the role-size conditions                          0%         5%
                        without the prior’s normalizing constant                100%       100%
                        with copies counted as log c(s)                         100%       100%
                        with the Laplace approximation                          100%       100%
                      WAIC with the selection rule                              100%       100%
                      BIC at the modes                                          100%       100%
                      Mean posterior probability of the true structure           1.00       1.00




                                                        39
F    The Held-Out Comparison
Comparison design. The comparison of Section 6.4 refits nine published clusterings to our twelve
statistics (Table 11). The k-means rows use the five, seven and nine classes of Piette et al. (2010),
Gong and Chen (2024) and Penner (2025). Fuzzy c-means uses the eleven archetypes of South
(2025), and archetypal analysis uses the four archetypes of Eugster (2012). The Gaussian mixtures
follow Lutz (2012) and, with height included, Kalman and Bosch (2020), choosing the component
count and covariance structure by BIC on our data. We also fit both at their published component
counts. Zhang et al. (2018) classify players by height, weight and experience alone. The model of
Liu and Yu (2026) is a mixture of t copulas with gamma margins. To fit the 1,474 player-seasons in
reasonable time, we estimate it by maximum likelihood rather than their Dirichlet-process sampler.
These rows test the published methods on new inputs, not the published taxonomies themselves.
Four reference rows complete the comparison. Two use the within-role model of (2.3), with either
the six k-means classes as fixed roles (matching our model’s count) or a single role. The other two
are a Gaussian mixture of the statistics and all covariates, and a single Gaussian without covariates
or minutes. The latent process mixture of Section 4.2 uses multlcmm with linear links and two
classes chosen by BIC. It places size and career covariates in both the latent process and class
probabilities and is scored given them.

Table 11: The published methods. Original inputs, method and number of classes as published, and the
reproduction on our twelve statistics.

Study            Original inputs                         Method, classes            Reproduction
Piette et al.    shot-distance distributions from        k-means, 5 (to match the k-means, K = 5
(2010)           play-by-play, 2004–05 to 2006–07        positions)
Gong and Chen    shares of 10 play types, 2015–16 to     fuzzy k-means with         k-means, K = 7
(2024)           2021–22                                 k-means++ starts, 7
                                                         offensive positions (elbow
                                                         and domain knowledge)
Penner (2025)    13 per-48 box-score statistics,         k-means, 9 (elbow)         k-means, K = 9
                 z-scored, 110 leagues, 2018–19
South (2025)     NBA, 2016–17 to 2018–19 (inputs        fuzzy k-means, 11           fuzzy c-means, K = 11
                 not given in the open abstract)        archetypes
Eugster (2012)   19 season totals, 2009–10              archetypal analysis, 4      archetypal analysis,
                                                        (residual elbow)            K=4
Lutz (2012)      14 z-scored rate and shot-zone         Gaussian mixture, 10        Gaussian mixture, BIC
                 statistics, 2010–11; no height         (BIC)                       (K = 3); and K = 10
Kalman and       23 scaled statistics including height, Gaussian mixture, 9         mixture with height,
Bosch (2020)     pooled seasons 2009 to 2018            (BIC, EEE)                  BIC (K = 3); and
                                                                                    K = 9, EEE
Zhang et al.     height, weight and experience,          two-step clustering, 5     mixture of height,
(2018)           2015–16                                 (BIC)                      weight, years, BIC
                                                                                    (K = 3)
Liu and Yu       12 advanced statistics and age,         Dirichlet-process t-copula finite t-copula mixture
(2026)           z-scored and shifted, 2021–22 to        mixture with gamma         by EM, BIC (K = 3)
                 2023–24                                 margins, posterior mode
                                                         K=4



                                                    40
Fitting the latent process mixture. The grid search of multlcmm (Proust-Lima et al., 2017)
stalls at boundary maxima. A one-class fit stopped after 500 iterations (51 minutes on 16 cores),
158 log-likelihood units below the maximum. We instead maximized the same likelihood with
L-BFGS-B from 200 random starts and from splits of each class in the best fit with one fewer class.
We confirmed every maximum with two iterations of multlcmm, which moved its parameters by less
than 10−6 .

Scoring. We score every method by its mean held-out log density of the standardized transformed
statistics yi of Section 2.1. All methods except the t-copula mixture operate on yi , which are closer
to normal than the reported statistics and so favor the Gaussian
                                                          √          methods. Paired score differences
over the held-out player-seasons have standard error sd / 377, where sd is the standard deviation of
the pointwise differences. Each method is scored at one fitted parameter value. We use maximum
likelihood or least squares for the published methods and latent process mixture, penalized likelihood
for the fixed-role models and the posterior mode for our two mixtures. Averaged over 1,000 posterior
draws, the posterior predictive densities of our two mixtures score 0.11 (SE 0.02) and 0.05 (0.02)
higher. For the open symbols of Figure 7, every method except the flat and t-copula mixtures is
refitted and scored on the ten statistics excluding PTS/36 and BPM. Because starter share and
minutes come from the same season, these scores evaluate a held-out conditional density of season
statistics given covariates rather than a forecast. The listed positions are scored given each player’s
position, which no clustering knows in advance. Appendix G reports every score.

Forecasts and other seasons. Two further comparisons score forecasts made with the previous
season’s covariates and fits to every four consecutive seasons of the fifteen-season panel scored on
the next (Appendix A). Appendix G gives their design and results.

Partitions without a density. To score partition methods that define no density, we use one
Gaussian per class or fixed roles. For k-means (20 starts) and archetypal analysis, each class enters
the mixture with its mean and covariance, weighted by its estimation-season share. Archetypal
analysis uses the alternating constrained least-squares algorithm of Cutler and Breiman (1994),
keeping the best of five starts. Fuzzy c-means (fuzzifier 2, started from k-means) weights each class’s
Gaussian mean and covariance by squared memberships. We reproduce Gong and Chen (2024) with
hard k-means, as in their open conference version. We keep fuzzy c-means for South (2025), whose
fuzzy memberships give each player a composition of archetypes.

Positions and fixed roles. We score listed positions with one Gaussian per position, evaluated
at each held-out player’s listed position, and also build fixed-role baselines from the within-role
model of (2.3). In those baselines, the positions or six k-means classes form a one-tier model with
size and career shifts, minutes-dependent spreads and a copula per role, fitted with every role fixed.
Positions are again scored at the listed position. Because a new player-season’s k-means class is
unknown, its held-out density mixes the roles by their estimation-season shares.

Gaussian mixtures. We fit Gaussian mixtures by EM for 1 to 15 components and four covariance
structures (unrestricted, common, diagonal and spherical; mclust models VVV, EEE, VVI and
VII), selecting by BIC (Scrucca et al., 2016). When height is an input, we score the conditional
density p(y | h) = p(y, h)/p(h) so the mixture uses height as the two-tier model uses its covariates.

                                                  41
Applying the same construction to all seven covariates gives the mixture of statistics and covariates
in the reference rows. For published component counts, we fix K and let BIC choose the structure
(Lutz) or use the common covariance (Kalman and Bosch, EEE). The classes of Zhang et al. (2018)
come from a mixture on standardized height, weight and years in the league, with K from 1 to 10
and the structure chosen by BIC. Each held-out player-season is then scored by mixing the class
Gaussians with the class probabilities given by its covariates.

The t-copula mixture with gamma margins. For the t-copula mixture of Liu and Yu (2026),
we z-score each reported statistic vij with estimation-season mean aj and standard deviation bj ,
then shift it to xij = (vij − aj )/bj − cj so its five-season minimum is 0.01. With a shift from
estimation seasons alone, three 2025–26 player-seasons would fall outside the gamma support. Each
component combines gamma margins with a t copula having its own correlation matrix and degrees
of freedom. In the EM M-step, we fit each component by inference functions for margins, using
weighted gamma maximum likelihood for each margin. We then update the copula correlation by
multivariate t EM iterations on the t scores of the probability integral transforms, with degrees of
freedom on the grid {2, 3, 4, 6, 8, 12, 20, 40, 100}. We evaluate 1 to 8 components, each from two
k-means starts, and BIC selects three. We carry the held-out density to the scale of yi via the
Jacobian of both transformations. Writing yij = {Tj (vij ) − t̄j }/sj , where Tj is the map of Table 2
and t̄j , sj standardize it, gives log p(yi ) = log p(xi ) + j {log sj − log bj − log Tj′ (vij )}.
                                                            P


Nine statistics. Column ∆9 of Table 13 scores every fitted density except the latent process
mixture on the nine statistics excluding PTS/36, USG% and BPM, marginalizing rather than
refitting. For Gaussian classes, Gaussian mixtures and the roles of our two mixtures, we drop the
omitted means and the corresponding rows and columns of each covariance matrix. Conditional
mixtures drop those coordinates from the joint density of the statistics and covariates. The t-copula
mixture keeps the gamma margins and sub-correlation of the nine statistics, because the margins of
a t copula are t copulas with the same degrees of freedom.

Ablations. We fit each ablation with Algorithm 1 and score it on 2025–26 like the comparison
methods (Table 12). The model loses 2.79 per player-season (SE 0.12) under within-role independence
and 0.85 (0.08) without size and career covariates. Keeping those covariates in the role weights only
costs 0.43 (0.07), and in the margins only costs 0.18 (0.07). Using one tier loses 0.06 (0.07), and
fitting a copula for every role loses 0.11 (0.06). The ablations also change the roles: their adjusted
Rand index with the two-tier model is 0.22 to 0.54, and their smallest roles hold 3.6% to 13.4% of
player-seasons.

Partition summaries. From each estimation player-season’s most likely class, we compute the
adjusted Rand index (ARI) (Hubert and Arabie, 1985) with the listed positions and the share of
height variance the classes explain. For split-half agreement, we refit each method, with the number
of components fixed at its full-data value, to 2021–22 and 2022–23, and to 2023–24 and 2024–25,
classify all player-seasons with both fits and report the ARI between the two classifications; the
half fits of the two-tier model use the full procedure. Persistence is the share of pairs of consecutive
seasons of the same player in which the most likely class is the same.




                                                  42
Table 12: Ablations of the two-tier model on the held-out season. Each ablation fitted to the estimation
seasons with Algorithm 1. ∆: held-out log density per 2025–26 player-season minus that of the two-tier
model (paired standard error); ARI: agreement of the most likely roles with the two-tier model’s on the
estimation seasons.

              Ablation                                 ∆ (SE)     ARI with the roles   Smallest role
              Covariates in the weights only       −0.43 (0.07)                 0.30          6.2%
              Covariates in the margins only       −0.18 (0.07)                 0.25          9.3%
              No size or career covariates         −0.85 (0.08)                 0.32          7.2%
              One tier: one logit over six roles   −0.06 (0.07)                 0.36          7.8%
              Independence within roles            −2.79 (0.12)                 0.22         13.4%
              A copula for every role              −0.11 (0.06)                 0.54          3.6%



G     Results of the Held-Out Comparison
Held-out prediction. The two-tier model scores higher than each competitor on 54% to 85% of
the held-out player-seasons (Table 13 lists the values plotted in Figure 7). With one Gaussian per
position, the listed positions trail by 0.79. Both Gaussian mixtures score lower at their published
component counts than at the counts BIC selects on our data. The t-copula mixture chooses three
components with 40 to 100 degrees of freedom, so its copulas stay close to Gaussian and it predicts
like a Gaussian mixture. Classes of height, weight and experience alone trail by 1.42, so size and
experience do not reproduce the roles. A Gaussian mixture of the statistics and all covariates, scored
given the covariates, needs 12 components and still trails by 0.63. The latent process mixture trails
by 3.56, below the single Gaussian. Within each class, the statistics share one latent process, so
given the covariates their covariance has one common factor plus independent errors. That structure
describes the twelve statistics worse than an unrestricted covariance without covariates.

Where the gain comes from. Roles and margins adjusted for size, career and minutes each
contribute about one log unit per player-season. Without roles, adjusting the margins adds 0.98,
moving from one Gaussian to one population. With plain margins, Gaussian-mixture roles add 1.03
over no roles, and with adjusted margins the two-tier roles add 1.11 over one population. With
both included, jointly estimating roles, weights and shifts adds 0.19 (SE 0.07) over the six k-means
classes as fixed roles and 0.35 (0.11) over the listed positions. The roles improve on the positions by
separating high-scoring, high-impact players from role players at the same position. That advantage
concentrates in points, usage and BPM, which the other statistics largely determine within a role
(Appendix D). Scored on the nine other statistics, the lead over the listed positions shrinks to 0.08
(0.09), within sampling noise. The remaining 0.27 (0.06) of the 0.35 lead lies in points, usage and
BPM given the nine. On those nine statistics, the advantage over every published clustering holds
(0.35 to 1.23), and the lead over the k-means classes as fixed roles grows to 0.33 (0.06).

Statistic by statistic. Table 14 decomposes the twelve-statistic score of the fixed-role comparisons
by statistic. We evaluate each statistic’s conditional log density log p(yj | y−j ) = log p(y)−log p(y−j )
given the other eleven, and its marginal log density log p(yj ), from the fitted densities at the held-out
covariates. Given the other eleven statistics, the estimated roles predict three-point rate, BPM,
points, true shooting and usage better than the positions, by 0.09 to 0.23. On the margins, the
known position predicts assists better by 0.10, defensive rebounds and turnovers by 0.05 and blocks


                                                        43
Table 13: Held-out comparison with every method. The two-tier model against the latent process mixture,
the listed positions and published clusterings, fitted on 2021–22 to 2024–25 and scored on 2025–26 (377
player-seasons). Uses: information besides the twelve statistics (P listed position, S size, C career covariates,
M minutes, H height, W weight, E experience). ∆: mean difference in held-out log predictive density per
player-season against the two-tier model, every method at one fitted parameter value (the posterior mode for
our two mixtures), with paired standard error; ∆9 : the same on the nine statistics other than PTS/36, USG%
and BPM, from the marginal of each fitted density; ∆10 : every method but the flat and t-copula mixtures
refitted to the ten statistics other than PTS/36 and BPM and scored on them (K is that of the twelve-statistic
fit). ARI: adjusted Rand index with the listed positions; η 2 : share of the variance of height explained by the
classes, both on the estimation seasons. Split: ARI between the classifications of all player-seasons by fits to
the first two and to the last two estimation seasons at the same K. Persist.: share of consecutive seasons of a
player spent in the same class. “Their K”: the number of classes of the original study. The latent process
mixture is scored on the twelve statistics only and has no half fits.

Method                          Uses        K        ∆ (SE)      ∆9 (SE)      ∆10 (SE) ARI     η 2 Split Persist.
Mixtures of this paper
 Two-tier mixture               S, C, M     6           —            —            —     0.14 0.47 0.23      75%
 Flat mixture                   S, C, M     3 −0.23 (0.07) −0.15 (0.05)                 0.10 0.27 0.73      88%
Latent process clustering
 Latent process mixture, BIC S, C           2 −3.56 (0.15)                              0.01 0.01           88%
    (Proust-Lima et al., 2017)
Listed positions
 Positions as fixed roles       P, S, C, M 5 −0.35 (0.11) −0.08 (0.09) −0.03 (0.10)     1.00 0.72    —      86%
 One Gaussian per position      P           5 −0.79 (0.11) −0.41 (0.09) −0.47 (0.10)    1.00 0.72    —      86%
Published clusterings, refitted
 Mixture with height, BIC       H           3 −0.49 (0.08) −0.35 (0.06) −0.48 (0.08)    0.12 0.30 0.55      83%
    (Kalman and Bosch, 2020)
 Mixture with height, their K H             9 −0.77 (0.10) −0.47 (0.06) −0.48 (0.08)    0.18 0.66 0.34      71%
    (Kalman and Bosch, 2020)
 k-means (Gong and Chen,        —           7 −0.93 (0.09) −0.92 (0.07) −0.95 (0.07)    0.15 0.49 0.53      69%
    2024)
 k-means (Piette et al., 2010) —            5 −0.95 (0.09) −0.91 (0.07) −0.95 (0.08)    0.17 0.43 0.72      74%
 k-means (Penner, 2025)         —           9 −0.97 (0.09) −0.96 (0.07) −1.01 (0.08)    0.14 0.50 0.49      65%
 t-copula mixture, BIC (Liu     —           3 −1.03 (0.10) −0.97 (0.08)                 0.10 0.20 0.21      82%
    and Yu, 2026)
 Gaussian mixture, BIC (Lutz, —             3 −1.06 (0.09) −0.93 (0.07) −1.08 (0.08)    0.09 0.24 0.63      83%
    2012)
 Archetypal analysis (Eugster, —            4 −1.10 (0.09) −1.04 (0.07) −1.05 (0.08)    0.14 0.31 0.77      77%
    2012)
 Gaussian mixture, their K      —          10 −1.32 (0.11) −1.06 (0.08) −1.10 (0.08)    0.15 0.53 0.23      65%
    (Lutz, 2012)
 Body and experience classes H, W, E        3 −1.42 (0.10) −1.03 (0.07) −1.09 (0.08)    0.09 0.35 0.83      90%
    (Zhang et al., 2018)
 Fuzzy c-means (South, 2025) —             11 −1.53 (0.09) −1.23 (0.07) −1.29 (0.08)    0.12 0.27 0.42      76%
Reference rows
 k-means classes as fixed roles S, C, M     6 −0.19 (0.07) −0.33 (0.06) −0.32 (0.07)    0.16 0.46 0.41      73%
 Mixture of statistics and      S, C, M    12 −0.63 (0.11) −0.43 (0.08) −0.37 (0.09)    0.03 0.17 0.17      57%
    covariates
 One population, no roles       S, C, M     1 −1.11 (0.12) −0.74 (0.08) −0.75 (0.09)      —    —     —        —
 One Gaussian, no roles         —           1 −2.09 (0.13) −1.59 (0.09) −1.70 (0.10)      —    —     —        —




                                                       44
by 0.04.

Ten statistics, refitted. We refit every method except the flat and t-copula mixtures to the
ten statistics other than PTS/36 and BPM using the same procedures. Column ∆10 of Table 13
reports scores on those ten (open symbols in Figure 7). We keep the paper’s 3+2+1 structure for
the two-tier model, refitted by the full search. On these ten statistics, BIC would prefer 2+2+1
(32,109 against 32,179 for 3+2+1 and 32,227 for 2+2+2). The two-tier model leads every published
clustering by 0.48 to 1.29, the six k-means classes as fixed roles by 0.32 (0.07) and the positions as
fixed roles by 0.03 (0.10), within one standard error. Its roles agree with the twelve-statistic roles
at an ARI of 0.37, and its two half fits agree at 0.22. Its star role, among the bigs, holds 3.8% of
player-seasons at 30.6% usage and 6 ft 9.4 in average height, including 96% of the twelve-statistic
star-creator seasons.

Covariates known before the season. To score a forecast, we fit on the 866 player-seasons
of 2022–23 to 2024–25 whose previous season is in the panel and score on the 286 such seasons of
2025–26. The previous season’s starter share and log minutes replace current values in the weights,
margins and spreads. Height, weight for height, years in the league and the contract year are
known before the season and stay unchanged. We fit each model twice on these seasons, once with
previous-season covariates and once with current-season covariates. The two-tier model uses the
full search, while the fixed-role models follow Appendix F. With previous-season covariates, the
two-tier model leads the positions as fixed roles by 0.20 (SE 0.16) and the six k-means classes by

Table 14: The held-out comparison statistic by statistic. Difference in held-out log density per player-season
(2025–26) of the listed positions and of the six k-means classes, each used as fixed roles of the within-role
model, against the two-tier model, with paired standard errors; negative values favor the two-tier model.
“Given the others”: the density of the statistic given the other eleven; “Margin”: its density alone. Bottom:
the twelve-statistic score and its split into the nine statistics other than PTS/36, USG% and BPM and those
three given the nine.

                                                   Given the others                    Margin
    Statistic                                    Positions       k-means        Positions       k-means
    PTS/36                                   −0.11 (0.04)    +0.05 (0.03)    0.00 (0.02)    −0.06 (0.02)
    AST/36                                    0.00 (0.03)    +0.05 (0.03)   +0.10 (0.03)    −0.11 (0.02)
    ORB/36                                   −0.04 (0.03)    +0.01 (0.03)    0.00 (0.03)    −0.12 (0.02)
    DRB/36                                   +0.04 (0.02)    −0.02 (0.02)   +0.05 (0.02)    −0.07 (0.02)
    STL/36                                   −0.03 (0.02)    +0.03 (0.02)    0.00 (0.01)    +0.01 (0.01)
    BLK/36                                    0.00 (0.02)    +0.01 (0.02)   +0.04 (0.02)    −0.11 (0.02)
    TOV/36                                   −0.02 (0.02)    +0.06 (0.02)   +0.05 (0.02)    −0.09 (0.02)
    USG%                                     −0.09 (0.04)    +0.05 (0.02)   +0.01 (0.02)    −0.08 (0.02)
    TS%                                      −0.10 (0.04)    +0.04 (0.02)   +0.03 (0.02)    −0.05 (0.02)
    3PAr                                     −0.23 (0.06)    −0.06 (0.04)   −0.09 (0.05)    −0.13 (0.02)
    FTr                                      −0.05 (0.03)    −0.03 (0.03)    0.00 (0.02)    −0.03 (0.02)
    BPM                                      −0.12 (0.04)    +0.08 (0.03)   −0.01 (0.02)    −0.09 (0.02)
    All twelve, jointly                      −0.35 (0.11)    −0.19 (0.07)
    Nine without PTS/36, USG%, BPM           −0.08 (0.09)    −0.33 (0.06)
    PTS/36, USG%, BPM given the nine         −0.27 (0.06)    +0.14 (0.05)


                                                     45
0.06 (0.10). With current-season covariates on the same seasons, those leads are 0.36 and 0.18. The
current season’s starts and minutes are worth 0.20 per player-season to the two-tier model.

Other seasons. A single held-out season can favor one method by chance, so we repeat the
comparison on the fifteen-season panel of Appendix A, which lacks contract data. We fit on every
four consecutive seasons, standardizing statistics on those four, and score on the next season, 2015–16
to 2025–26. We compare the 3+2+1 two-tier model (full search, scored at the posterior mode), the
within-role model with listed positions or six k-means classes as fixed roles and the one-population
model. Figure 11 shows the eleven seasons (337 to 377 player-seasons each; 3,968 across 948 players
in all). The two-tier model scores higher than the k-means classes and one population in all eleven
seasons and higher than positions in ten, by two standard errors in five. The eleventh, 2016–17, is
a tie (+0.004). Over the eleven seasons it leads positions by 0.19 per player-season (SE 0.04 over
players), k-means classes by 0.34 (0.03) and one population by 1.03 (0.05). Standard errors of these
averages sum each player’s differences over his held-out seasons. The 2025–26 season, scored by fits
to the paper’s estimation seasons, gives the largest lead over positions. Without the contract year,
the model leads the positions by 0.44 and one population by 1.20, against 0.35 and 1.11 with it
(Figure 7).

Roles and listed positions. Listed positions spread across the roles (ARI 0.14; Figure 12). Point
guards split between perimeter scorers (52%) and connectors (44%), while shooting guards span
perimeter scorers, connectors and floor spacers. Small and power forwards are most often floor
spacers (44% and 35%). Of center seasons, 43% belong to rim protectors and 33% to skilled bigs.
Another 10% are floor spacers, Brook Lopez’s among them, and four of the nine perimeter-scorer
center seasons are Nikola Vučević’s. Dončić and Gilgeous-Alexander (point guards), Antetokounmpo
(power forward) and Jokić and Embiid (centers) are all star creators. So is LeBron James, listed as a
center, a power forward and a small forward in different seasons. Curry, Brunson and Haliburton, all


                Positions as fixed roles (mean −0.19)            k-means classes as fixed roles (mean −0.34)       One population, no roles (mean −1.03)

                                                                                                                                                        main
                                                                                                                                                     comparison
player-season, minus two-tier




                                   0
    Held-out log score per




                                −0.25

                                 −0.5

                                −0.75

                                  −1

                                −1.25

                                 −1.5
                                        2015–16   2016–17   2017–18   2018–19    2019–20     2020–21     2021–22    2022–23    2023–24     2024–25     2025–26
                                                                Held-out season, scored by fits to the four seasons before it

Figure 11: One season ahead, 2015–16 to 2025–26. Difference in held-out log predictive density per
player-season against the two-tier model (negative values favor it), with 95% intervals from paired standard
errors, for each season scored by models fitted to the four seasons before it on the fifteen-season panel, without
contract data; the legend gives the mean per player-season over all eleven seasons. The shaded season is that
of the main comparison (Figure 7), here refitted without the contract year.


                                                                                        46
listed point guards, are perimeter scorers in their highest-usage seasons. Height sorts the branches
without deciding them. One standard deviation of height multiplies the odds of the big over the
guard branch by e3.13 = 23. The guard branch holds 98% of player-seasons listed at 6 ft 2 in or
shorter. Because membership also depends on the statistics, it includes 47% of those at 6 ft 7 in or
6 ft 8 in and half of listed small forwards’ seasons. The big branch holds 5.5% of those at 6 ft 5 in or
6 ft 6 in, among them DeMar DeRozan, Jimmy Butler, Gilgeous-Alexander and Zion Williamson.

The roles on four statistics. Figure 13 places the roles on four familiar statistics. On usage and
assists (panel a), the two guard roles differ in load rather than passing (medians 23.5% and 15.6%
usage at 4.4 and 4.2 assists per 36 minutes). Star creators sit above both (30.4% and 5.6). Floor
spacers and rim protectors coincide at low usage and about two assists. Three-point attempt rate
and rebounding (panel b) separate them. Floor spacers have medians of 0.53 three-point attempts
per field-goal attempt and 5.2 rebounds per 36 minutes, against 0.01 and 11.7 for rim protectors.
Skilled bigs (0.24 and 9.8) and star creators (0.19 and 8.6) fall between them. Single seasons can
sit far from their role’s cross: Wembanyama’s 2024–25 star-creator season pairs a floor spacer’s
three-point rate with a big’s rebounding.

What the clusterings group together. Clusterings of the statistics alone sort by size and load.
With nine k-means classes, Jokić, Dončić, Gilgeous-Alexander, Antetokounmpo and James share a
class of 5% to 6% of each season with Curry and Haliburton. The Gaussian mixtures and t-copula
mixture put all of them, with Brunson, DeRozan, Sabonis and Edwards, into a class of about 30%
of the season. Because the two-tier model removes size from the statistics before forming roles, it
separates star creators (with a big’s rebounding and free-throw rate) from high-usage guards, who
are perimeter scorers. Height still sorts the branches, by design: the guard branch averages 6 ft
4.7 in and holds half of listed small forwards’ seasons (Figure 12). The six roles explain 47% of the
variance of height, within the range of the k-means classes (43% to 50%) and less than the positions
(72%). That share exceeds the flat mixture (27%) and six of the published rows (20% to 35%).


        Guards     perimeter scorers   connectors   Wings       floor spacers       Bigs      star creators     skilled bigs     rim protectors


                                                                                           7 star-creator seasons: Dončić,
   PG                   52%                          44%                        n = 271
                                                                                           Gilgeous-Alexander


   SG                  45%                  29%                 26%             n = 361    no star-creator seasons


   SF            30%             19%                44%                         n = 283    7 star-creator seasons


                                                                                           20 star-creator seasons: Antetokounmpo;
   PF      20%           17%            35%                     19%             n = 278
                                                                                           connectors: Draymond Green

                                                                                           19 star-creator seasons: Jokić, Embiid;
    C       10%                  33%                      43%                   n = 281    floor spacers: Brook Lopez;
                                                                                           perimeter scorers: Vučević


Figure 12: Listed positions by most likely role. Each bar divides one listed position’s player-seasons in
the estimation seasons by most likely role, in the legend’s order; shares of at least 5% are labeled, except
those of the star creators, whose counts are given on the right. Right of each bar: the position’s number of
player-seasons, its number of star-creator seasons, and players named in the less expected cells, each listed at
that position in at least half of his estimation seasons.


                                                                47
                                      Perimeter scorers           Floor spacers          Skilled bigs

                                      Connectors                  Star creators          Rim protectors

  a                                                                                             b
                                                                                                                              16
                             12              Haliburton 23–24

                                                                                                                              14         Gobert 23–24
                                                   Paul 22–23
                             10                                                 Dončić 23–24




                                                                                                    Rebounds per 36 minutes
                                                                                                                                                   Jokić 23–24
    Assists per 36 minutes




                                                             Jokić 23–24                                                      12                                           Wembanyama 24–25
                                      Green 22–23
                             8
                                                                      Curry 22–23                                             10

                             6
                                                                                                                              8
                                                                                                                                                             Green 22–23
                                                                                                                                                                              Lopez 23–24
                             4                                                                                                6
                                                                                Embiid 22–23

                             2                                                                                                4                                          Thompson 22–23
                                                                                                                                             Gilgeous-Alexander 24–25
                                                                                                                              2
                             0
                                  5   10      15        20       25        30      35     40                                       0.0             0.2             0.4             0.6        0.8
                                                          Usage %                                                                                       Three-point attempt rate


Figure 13: The roles on four statistics. (a) Usage and assists; (b) three-point attempt rate and rebounds.
Each cross is centered at a role’s medians, and its bars span the middle half (25th to 75th percentiles) of the
role’s player-seasons on each axis, with every player-season given its most likely role (1,474 player-seasons,
2021–22 to 2024–25). Ringed markers are named player-seasons; color gives the most likely role and marker
shape its branch. Assists and rebounds (offensive plus defensive) are per 36 minutes.


Reproducibility from half the data. The roles are less reproducible from half the data than
the k-means classes. Fitted separately to the first two and last two estimation seasons, the two-tier
model agrees with itself at an ARI of 0.23. That agreement is close to the t-copula mixture’s (0.21)
and below that of k-means (0.49 to 0.72). Both half fits choose the same branch sizes (one, two and
three roles) and keep three roles among the bigs. They differ in where the highest-usage role goes.
The 2021–23 fit gives it its own branch (8.5% of player-seasons, 29% usage, 6 ft 5.8 in on average).
The 2023–25 fit places it among the bigs, as the four seasons do (5.3% of player-seasons, 29% usage,
6 ft 9.8 in). The flat mixture, with three roles in a single tier, trails the two-tier model by only
0.23 (0.15 on the nine statistics) yet is far more reproducible (0.73, persistence 88%). The two-tier
model buys its finer roles (the star creators and the splits of the guards and the bigs) at the cost of
reproducibility.


H                            The Scouting Reports: Similarities and Back-Test
Similarities. The reports of Section 6.2 use two similarities between a young player’s season i and
a veteran season j. Let pik denote posterior role probabilities and δijk the mean squared difference of
the two seasons’ whitened residuals under role k. We rank veteran comparables by how often, across
draws, they are among the ten closest under the same-role similarity 100 k pik pjk e−δijk /2 / k p2ik .
                                                                             P                  P

Projections instead record the roles of the ten closest veteran seasons under the role-free similarity
100e−δ̄ij /2 , with δ̄ij = k pik δijk .
                          P




                                                                                               48
Back-test. The projections of Section 6.2 all improve expected log score over a young player’s
current role probabilities. We score them against his posterior role probabilities next season (380
player-seasons of 227 players, 2021–22 to 2024–25) and in his last observed season at least two
seasons later (253 of 155). With paired standard errors in parentheses, early-career transition rates
gain 0.20 (0.05) next season and 0.42 (0.17) in the last. The closest veterans’ roles gain 0.22 (0.05)
and 0.53 (0.13). Weighting the current role and the veterans equally gains 0.26 (0.04) and 0.53
(0.11). The current role predicts 66.3% of top roles next season, versus 66.6% to 68.9% for the three
projections. For the last season, it predicts 60.5% versus 49.0% to 58.9% (Table 15).




Table 15: Projections of young players’ later roles. Projections of a young player’s later role, made with the
veterans’ seasons up to his own season and scored against his posterior role probabilities in the next season
(380 player-seasons of 227 players, 2021–22 to 2024–25) and in his last observed season at least two seasons
later (253 of 155): gain in expected log score over his current role probabilities (paired standard error) and
share of top roles predicted.

                                                          Next season         Last observed season
         Projection                                  Gain (SE)     Top role   Gain (SE)     Top role
         Current role                                               66.3%                    60.5%
         Early-career transitions                    0.20 (0.05)    68.9%     0.42 (0.17)    49.0%
         Where the closest veterans play             0.22 (0.05)    66.6%     0.53 (0.13)    56.5%
         Current role and veterans, equal weights    0.26 (0.04)    67.9%     0.53 (0.11)    58.9%


                                                     49
I            The Pass-First Question in More Detail
Fifteen seasons of playmakers. Figure 14 tracks the league’s playmakers over fifteen seasons:
they grew taller relative to the league, used more of their teams’ plays and were less often pass-first.
Each season’s playmakers are its top 15% of rotation players by assist rate (51 to 57 players). From
2011–16 to 2021–26, their height gap to the league average halved, from −4.3 to −2.2 in, while
the league average stayed flat (78.8 and 78.4 in). The share listed at 6 ft 6 in or taller rose from
14% to 31%. Their average usage climbed from 0.76 to 1.01 league standard deviations above the
mean, and their pass-first share fell from 44% to 30%. Across all rotation players, pass-first seasons
dropped from 9.8% to 7.8% of player-seasons. They fell from 8.2% to 5.0% among young players
(aged 24 or younger) but rose from 16.2% to 19.3% among the oldest (aged 33 or older). Ages are
as Basketball-Reference reports them, on February 1 of the season.

Today’s pass-first seasons. Under our model (Section 6.3), connectors hold 79% of the 144
pass-first seasons in 2021–26, perimeter scorers hold 17% and the big roles take the rest. Thresholds
of 0.40 and 0.50 assists per point, instead of 0.45, yield connectors’ shares of 70% and 84%. Posterior
mean memberships, rather than the most likely role, give 76%. Pass-first seasons score little by
definition, so their place in a low-usage role is expected. What the model adds is who shares that


    a                                                                                                           b
                                                                                                                           Share of playmakers
             pass-first        other playmakers        season's leader in assists per game
                                         Rondo            James        Harden             Jokić                               44%                      30%
                                                                                                                              14%                      31%
                                  Paul             Westbrook         Paul          Young
                                                                                                                                       pass-first
                       Rondo                 Harden            Westbrook     Haliburton                             40%
              7'0"
                                                                                                                    20%
             6'10"
                                                                                                                                      6'6" or taller
              6'8"                                                                                league
                                                                                                                     0%
                                                                                                  average
                                                                                                                       2011–12         2018–19           2025–26
    Height




              6'6"
                                                                                                                c
              6'4"                                                                                playmakers'              Playmakers' usage (league SDs)
                                                                                                  average                     0.76                     1.01
              6'2"

              6'0"                                                                                                  1.00

             5'10"
                                                                                                                    0.75
              5'8"
                          2011–16 era                                       2021–26 era                             0.50

                     2011–12             2015–16      2018–19      2021–22            2025–26                          2011–12         2018–19           2025–26


Figure 14: Fifteen seasons of playmakers. (a) Every playmaker of each season (top 15% of rotation players
by assist rate) by height, blue if pass-first (at least 0.45 assists per point) and orange otherwise; the ring
marks the season’s leader in assists per game among all rotation players, named above (bracketed names
led in consecutive seasons). Lines: average height of the playmakers (solid) and of the league (dashed). (b)
Shares of playmakers who are pass-first and who are 6 ft 6 in or taller. (c) Playmakers’ average usage in
league standard deviations. In (b) and (c), solid lines give each season and dashed lines the averages over the
two shaded eras compared in Section 6.3, printed above them. The figure uses no model.



                                                                                    50
role with them. Chris Paul, Tyus Jones, T.J. McConnell, Kyle Lowry and Tre Jones are connectors
in every season, as is Mike Conley from 2022–23. Alongside them are passing forwards and centers
such as Draymond Green and Al Horford. Tyrese Haliburton is a perimeter scorer in his two seasons
of highest usage (24% and 25%) and a connector otherwise.

The two-era model. To compare eras, the model of Section 6.3 adds an era indicator ci : − 21 for
2011–16 and + 12 for 2021–26. The indicator enters both sets of weights, through z ei = (1, z⊤       ⊤
                                                                                             i , ci ) in
                     ⊤       ⊤
          e i = (1, xi , ci ) in (2.2), and shifts the role means through a coefficient shared within
(2.1) and x
each branch,
                              ηiℓ = µℓ + Λ⊤        ⊤
                                          m zi + Γm xi + ci δm ,   δm ∈ Rd ,
where xi omits the contract-year indicator. Across both eras, each role retains one mean vector
µℓ and one set of spreads σℓ , and each branch retains one correlation matrix Rm . Statistics are
standardized on the pooled seasons, while covariates use the standardization of the fifteen-season
panel. The fit keeps the paper’s organization: two roles in the guard branch, one in the wing branch
and three in the big branch. We select the best regrouping restart with this organization, 38.4 units
of log posterior density below the best overall (one guard role and three wing roles). All four chains
converge (log-posterior split Rb of 1.002, effective sample size 1,394, no divergent transitions and
none at the maximum tree depth).

One set of roles for both eras. Table 16 gives the shares by role in each era. In the guard
branch, playmaking guards average 6 ft 3.9 in and 5.5 assists per 36 minutes. They are pass-first in
45% of their seasons and use 17.4% of their team’s plays, versus 22.8% for scoring guards. Star
creators average 6 ft 10.0 in and start 96% of their games. They use 30.3% of plays, scoring 26.8
points and giving 6.0 assists per 36 minutes. Kevin Durant and LeBron James hold this role
in every 2011–16 season, joined by Kevin Love in 2013–14. In 2021–26, Durant, James, Jokić,
Antetokounmpo, Dončić, Embiid, Sabonis and Wembanyama hold it in every season they played.
The wing role (16.8% usage, 6 ft 7.0 in) takes 46% of its shots from three. The two big roles (20.8%
and 14.8% usage) take 8% and 2%.

Two moves among the assist leaders. The two moves among the assist leaders have different
sources. The star creators rose because their role grew from 11 to 58 most likely seasons, while the
share of the role’s seasons among the leaders changed little (18% and 22%). Playmaking guards
kept roughly their size (176 and 149 most likely seasons), while fewer of their seasons ranked among
the leaders (11%, then 5%). Simple tabulations show the same broad shift without a model. Among
the assist leaders, the share with at least 25% usage rose from 42% to 70%, and the share listed
at 6 ft 8 in or taller climbed from 4% to 28%. In contrast, 70% and 83% of the pass-first seasons
had usage below 20%. The model places these shifts in roles defined on size- and career-adjusted
statistics, separating role growth from changes in what role members do. Height also separates the
branches less sharply today: the share of height variance between the most likely branches falls from
61% to 48%. Basketball-Reference lists one height per player, and barefoot measurements became
mandatory only in 2019 (Li, 2019). Players who retired before 2019–20 keep shoe-on listings, about
an inch taller, which may account for part of this fall.




                                                  51
Table 16: One set of roles for both eras. The paper’s model with era terms in the weights and the
margins, fitted to 2011–16 and 2021–26 together in the paper’s organization of the roles. Shares of each era’s
player-seasons, of the places among each season’s ten leaders in assists per game and of the pass-first seasons
(at least 0.45 assists per point), and the share of the variance of height between the most likely branches;
shares of player-seasons from the posterior mean memberships and the other shares by the most likely role
under them, with 95% intervals over posterior draws.

                                                                 2011–16           2021–26
                   Player-seasons
                     Scoring guards                         28% [25, 32]       32% [29, 34]
                     Playmaking guards                      12% [10, 14]        10% [7, 12]
                     Wings                                  26% [24, 29]       41% [38, 44]
                     Star creators                        0.7% [0.6, 1.3]    3.3% [2.7, 4.7]
                     Scoring bigs                           19% [16, 22]          6% [4, 8]
                     Low-usage bigs                         14% [10, 16]          8% [6, 9]
                   Places among each season’s ten assist leaders
                     Scoring guards                         56% [48, 66]       60% [56, 66]
                     Playmaking guards                      40% [30, 48]        14% [8, 18]
                     Star creators                             4% [2, 4]       26% [26, 26]
                   Pass-first seasons
                     Guard branch                           95% [93, 95]       92% [83, 94]
                       of which playmaking guards           54% [44, 63]       59% [47, 67]
                     Wing and big branches                           5%                 8%
                   Variance of height between branches       61% [58, 63]      48% [45, 51]


J     Size and Career Stage in the Fitted Model
Table 17 reports the branch and role weight coefficients, and Table 18 gives the average change
in role probabilities for each career contrast across players in a branch. Figure 15 shows how the
statistics shift within each branch. All three describe associations across player-seasons, not effects.

Size and the branches. Height separates the three branches. One standard deviation of height
multiplies the odds of the big over the guard branch by e3.13 = 23 and those of the wing branch by
e1.12 = 3.1. Averaged across players, it goes with a guard-branch probability 26.5 percentage points
lower and a big-branch probability 28.0 points higher, leaving the wings nearly unchanged (−1.5).
Weight for height adds 5.2 points per standard deviation to the big branch.

Starting and experience. Within the two multi-role branches, starting goes with the higher-
usage role. Among guards, a full-time starter is 28.0 percentage points [14.3, 41.2] more likely than
a reserve to be a perimeter scorer. Among bigs, a starter is 26.7 points [17.6, 35.4] more likely to be
a star creator, mostly at the expense of skilled bigs (−24.9). Experience also goes with the star role
among bigs. From the fifth to the twelfth season, star-creator probability rises by 15.7 points [8.5,
24.2], again at the expense of skilled bigs (−15.4). Averaged across bigs, that probability is 9.5% in
a rookie season, 10.7% in the fifth and 26.4% in the twelfth. By contrast, experience moves the split
between the two guard roles by less than six points.




                                                      52
Table 17: Coefficients of the branch and role weights. Log-odds of each branch or role against the reference
named after “vs” (posterior mean, 95% interval and the posterior probability of the sign). Height and weight
for height per standard deviation (height 3.2 in); starter share per unit, from never to always starting; contract
year as an indicator; years in the league per standard deviation (4.1 seasons), with an orthogonal square.
The wing branch has a single role.

          Weights                              Covariate            Mean       95% interval    P(sign)
          Wings vs guards                      height               +1.12    [+0.85, +1.41]       1.00
                                               weight for height    +0.03    [−0.16, +0.22]       0.60
          Bigs vs guards                       height               +3.13    [+2.73, +3.55]       1.00
                                               weight for height    +0.56    [+0.34, +0.80]       1.00
          Connectors vs perimeter scorers      starter share        −1.20    [−1.80, −0.60]       1.00
                                               contract year        +0.39    [−0.11, +0.90]       0.94
                                               years                +0.11    [−0.10, +0.33]       0.82
                                               years2               +0.17    [−0.05, +0.38]       0.94
          Skilled bigs vs star creators        starter share        −3.99    [−5.39, −2.60]       1.00
                                               contract year        +1.35    [+0.21, +2.61]       0.99
                                               years                −0.92    [−1.41, −0.49]       1.00
                                               years2               −0.26    [−0.71, +0.15]       0.89
          Rim protectors vs star creators      starter share        −3.40    [−4.77, −2.04]       1.00
                                               contract year        +1.28    [+0.12, +2.53]       0.99
                                               years                −0.64    [−1.08, −0.25]       1.00
                                               years2               −0.34    [−0.76, +0.03]       0.96

Table 18: Average changes of the role probabilities. Average change of the role probabilities within a branch,
in percentage points (95% intervals), when one covariate changes and the others keep their observed values;
players weighted by their posterior membership in the branch.

Branch Role                       Contract year    Starter, not reserve 1st to 5th season     5th to 12th season
Guards Perimeter scorers −9.0 [−20.7, 2.6]     +28.0 [14.3, 41.2] +4.8 [−6.3, 15.7] −5.3 [−14.1, 2.4]
       Connectors         +9.0 [−2.6, 20.7] −28.0 [−41.2, −14.3] −4.8 [−15.7, 6.3]  +5.3 [−2.4, 14.1]
Bigs   Star creators    −9.9 [−16.2, −2.0]     +26.7 [17.6, 35.4] +1.2 [−5.9, 6.3]   +15.7 [8.5, 24.2]
       Skilled bigs       +5.7 [−8.9, 19.6] −24.9 [−41.9, −6.5] −9.5 [−24.1, 7.2] −15.4 [−28.2, −3.5]
       Rim protectors    +4.1 [−10.7, 19.4]   −1.8 [−19.4, 15.1] +8.3 [−6.8, 21.7] −0.3 [−12.5, 12.1]


Contract years. A contract year goes with a lower star-creator probability among bigs, by 9.9
percentage points [2.0, 16.2], while among guards the interval of the shift includes zero. The shift
among bigs rests on few seasons: contract years make up 7.6% of star creators’ membership-weighted
seasons, against 22.5% to 34.9% in the other roles. They account for 4 of the 53 most likely
star-creator seasons. Within a branch, contract years also shift few statistics: the 95% interval
excludes zero for 4 of the 36 shifts (Figure 15).

Shifts of the statistics. Within each branch, size and career stage shift expected statistics
through the coefficient matrices Λm and Γm of (2.4) (Figure 15). In every branch, taller players
rebound and block more and steal less. A full-time starter scores 0.50 to 0.80 standard deviations
more per minute than a reserve in the same branch. Starters also have higher BPM (0.38 to 0.90)
and usage (0.36 to 0.75). Starting guards pass more and shoot better, while starting bigs pass more


                                                       53
and take fewer threes. Each standard deviation of experience goes with 0.25 standard deviations
more BPM among guards, through passing and true shooting. The negative square of experience
bends every branch’s BPM back down late in a career.




                                              54
                                                    True Free-throw               Turn-      3-point    Off.     Def.                         Box plus-
                                Points   Usage    shooting  rate    Assists       overs       rate   rebounds rebounds      Blocks   Steals    minus
          Height (per 3.2 in)            −0.10     +0.08     +0.09      −0.49      −0.18     −0.06      +0.48       +0.62   +0.38    −0.23

           Weight for height                                            −0.12                −0.04      +0.17       +0.17   +0.09    −0.09
Guards




         Starter, not reserve   +0.80    +0.75     +0.43     +0.48      +0.66      +0.62     −0.15      −0.23                        −0.21     +0.90

              Contract year     −0.16    −0.15

             Years (per 4.1)                       +0.13                +0.11                +0.03                  +0.07                      +0.25

             Years, squared     −0.16    −0.10     −0.13                           +0.06                +0.05                                  −0.16


          Height (per 3.2 in)   +0.19    +0.17               +0.34      −0.17      +0.20     −0.14      +0.60       +0.86   +0.68    −0.40     +0.20

           Weight for height                       +0.20     +0.24                           −0.07      +0.27       +0.15   +0.18    −0.13     +0.15
Wings




         Starter, not reserve   +0.50    +0.36     +0.37                                     −0.27                  −0.32            +0.50     +0.38

              Contract year                                                                             +0.20                        +0.25

             Years (per 4.1)                                                                 +0.09      −0.37       −0.18            −0.20

             Years, squared                                                                                         −0.18            −0.15     −0.13


          Height (per 3.2 in)                      +0.27                           +0.35                +0.24       +0.50   +0.43    −0.39     +0.19

           Weight for height                                            +0.11      +0.19     −0.17      +0.18       +0.14

         Starter, not reserve   +0.53    +0.53                          +0.74      +0.32     −0.43      −0.23       +0.32   −0.33              +0.67
Bigs




              Contract year
             Years (per 4.1)                                                                            −0.10               −0.12

             Years, squared                        −0.12     −0.13                                      −0.07                                  −0.16



                                           −1.2            −0.6              0              +0.6            +1.2
                                           Shift in standard deviations of the statistic (blue higher, red lower)

Figure 15: Shifts of the statistics within each branch. Posterior mean shift of each transformed, standardized
statistic (columns) within the roles of a branch, in standard deviations of the statistic: per 3.2 in of height, per
standard deviation of weight for height, from never to always starting, into a contract year, per 4.1 seasons in
the league (one standard deviation) and per standard deviation of the orthogonal square of years. Values are
printed where the 95% interval excludes zero, and the other cells are faded toward grey; blue is higher and
red lower.




                                                                            55
