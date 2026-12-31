<!-- source: library/preprints/arXiv/2026/2026 - Beyond Elo Game-theoretic chess rating systems with skill-dependent draw propensity - Boattini.pdf -->
<!-- item: https://arxiv.org/abs/2612.21702 -->
<!-- authors: Emanuele Boattini -->
<!-- machine conversion from the stored PDF via pdftotext, 2026-12-31; equations, tables and figures are NOT preserved - consult the PDF for those -->

# Beyond Elo: Game-theoretic chess rating systems with skill-dependent draw propensity

                                                                  Beyond Elo: Game-theoretic chess rating systems with
                                                                            skill-dependent draw propensity
                                                                                                        E. Boattini∗
arXiv:2612.21702v5 [cond-mat.stat-mech] 29 Dec 2026




                                                                                                   December 30, 2026



                                                                                                          Abstract
                                                                    Paired-comparison rating systems are widely used to infer latent competitor strength
                                                                from head-to-head outcomes across games, sports, and online matchmaking platforms. Most
                                                                implemented systems reduce ternary results to a scalar expected score, treating a draw as
                                                                half a win and half a loss regardless of absolute player strength. In chess, however, draw fre-
                                                                quencies vary non-monotonically with skill, dipping at intermediate proficiency before rising
                                                                steadily as play approaches optimality. In this article, we derive a closed-form, two-regime
                                                                parameterization of skill-dependent draw propensity from quantal response equilibrium and
                                                                boundary conditions of zero-sum play, embedding it within both the Rao–Kupper and David-
                                                                son paired-comparison frameworks. The resulting formulation captures both high-skill blun-
                                                                der avoidance and low-skill conversion failure, recovers log-linear strength-dependent David-
                                                                son models as an asymptotic limit, and yields online gradient rating updates with regime-
                                                                dependent draw adjustments. Using over two million rated online games, we demonstrate
                                                                that the proposed models reproduce the empirical U-shaped draw profile across different
                                                                time controls and improve out-of-sample outcome calibration relative to constant-tie and
                                                                log-linear baselines.


                                                      1        Introduction
                                                      Quantitative rating systems are foundational to modern competitive games, sports, and online
                                                      matchmaking platforms. By inferring latent player strength from sequential match results, these
                                                      systems enable balanced pairing, tournament seeding, qualification standards, match-outcome
                                                      forecasting, and competitive performance tracking. Competitive chess has long served as the
                                                      primary testing ground for paired-comparison rating methodologies, spanning from the adoption
                                                      of the Elo system [7] to modern dynamic Bayesian frameworks such as Glicko [8] and TrueSkill
                                                      [11].
                                                          Despite their practical success, classical Elo-type systems share a fundamental structural lim-
                                                      itation: they reduce ternary match outcomes (win, draw, and loss) to a single scalar expected
                                                      score. While this simplification makes rating updates computationally straightforward, it dis-
                                                      cards critical information about how games actually end. In particular, standard expected-score
                                                      models cannot separate the probability of a draw from the probabilities of decisive victories, nor
                                                      can they account for the fact that draw frequencies vary substantially with absolute player skill.
                                                      Empirical records across online and over-the-board chess demonstrate that draw rates follow
                                                      a pronounced non-monotonic pattern: draws are relatively elevated among beginners due to
                                                      mutual failures to execute basic checkmates, decline at intermediate ratings as players master
                                                      elementary conversion techniques, and rise steadily toward unity among grandmasters and top
                                                      computer engines. This high-skill convergence reflects the existence of a definite game-theoretic
                                                      value guaranteed by Zermelo’s theorem [20] and formalized in early computer chess literature
                                                          ∗
                                                              Electronic mail: emanuele.boattini@gmail.com


                                                                                                              1

[1, 19]. Specifically, it supports the longstanding conjecture that chess, much like checkers [18],
should be a theoretical draw under perfect play.
     In this article, we develop a family of ternary paired-comparison rating systems that di-
rectly model win, draw, and loss probabilities while grounding draw propensity in behavioral
game theory. Rather than choosing a skill-dependent draw parameter heuristically, we derive
its functional form from first principles using quantal response equilibrium (QRE) [14], se-
quential endgame conversion dynamics, and asymptotic boundary conditions of zero-sum play,
showing that the exact same game-theoretic mechanism extends both the cumulative logistic
model of Rao and Kupper [15] and the multinomial geometric-mean model of Davidson [5]. In
both frameworks, our formulation captures high-skill blunder avoidance and low-skill conversion
failure within a single closed-form expression, recovers the phenomenological log-linear tie spec-
ification of Glickman [9] as an explicit asymptotic limit, and yields exact gradient-based online
rating updates whose behavior adapts naturally across skill regimes. Tested across two mil-
lion rated online games, both game-theoretic extensions capture the empirical U-shaped draw
trajectory and significantly outperform constant-tie and monotonic log-linear baselines out of
sample across both low- and high-skill regimes.
     The remainder of this article is organized as follows. Section 2 formalizes the mathematical
limitations of classical Elo-type rating systems, and Section 3 reviews prior statistical models
for paired comparisons with ties. In Section 4, we introduce the generalized Rao–Kupper
and Davidson outcome formulations, establish boundary conditions for drawn zero-sum games,
derive the unified two-regime draw propensity from quantal response equilibrium and endgame
conversion, and compare the structural properties of the two resulting models. In Section 5,
we obtain the corresponding stochastic gradient update rules, discuss their scale-anchoring
dynamics across skill tiers, and show how Glickman’s log-linear Davidson specification emerges
in the high-conversion, small-mismatch regime. Finally, Section 6 validates the framework
empirically on online games (first across stratified equal-rating pairings under Rapid and Blitz
time controls, and then via out-of-sample probability calibration on unconstrained pairings),
and Section 7 concludes with directions for future work.


2       Limitations of classical Elo-type systems
Classical Elo rating systems [7] are grounded in the Bradley–Terry paired-comparison model
[4]. Let ri , rj ∈ R denote the latent ratings of players i and j in natural logit units1 . Scoring
a win as 1, a draw as 0.5, and a loss as 0, the expected score of player i against player j is
modeled solely as a logistic function of their rating difference:
                                                                   1
                                  E(Oij ) = σ(ri − rj ) =                      .                           (1)
                                                             1 + e−(ri −rj )
Following an observed game outcome Oij ∈ {1, 0.5, 0}, ratings are updated linearly in proportion
to the prediction error:
                                  ∂ ln E
                       ∆ri = K           = K Oij − E(Oij ) ,            ∆rj = −∆ri ,                       (2)
                                            (︁            )︁
                                   ∂ri
where K > 0 is a step-size constant controlling rating volatility. While Eqs. (1) and (2) offer
an elegant estimator of relative rank order, collapsing ternary outcomes into a single expected
score creates three structural deficiencies in draw-rich games:

    • Non-identifiability of ternary outcome probabilities: Because Eq. (1) specifies only the
      first moment E(Oij ) of the outcome distribution, infinitely many distributions map to
    1
    Related to the traditional 400-point Elo scale via RElo = R0 + ln400
                                                                       10
                                                                          r, where R0 is an arbitrary reference
anchor (typically 1500).


                                                      2

      the same expected score. For two equally rated players, i.e. for ri = rj , the Elo system
      predicts E(Oij ) = 0.5, leaving it impossible to distinguish a sharp, decisive pairing with
      P (1) = P (0) = 0.5 from a near-certain draw with P (0.5) ≈ 1.

    • Translation-invariance of draw updates: For any fixed rating gap ∆r = ri − rj , both
      E(Oij ) in Eq. (1) and the draw rating adjustment ∆ri = K(0.5−σ(∆r)) in Eq. (2) depend
      exclusively on ∆r and are invariant under uniform shifts of the rating scale (rk ↦→ rk + C).
      Implicitly, a draw between two novices rated 800 and 900 produces the exact same rating
      transfer (and therefore is assumed to carry the exact same statistical surprise) as a draw
      between two grandmasters rated 2600 and 2700.

    • Inconsistency with empirical draw dynamics and optimal play: In real chess populations,
      draw probability is neither constant nor monotonic in rating. At very low skill levels,
      frequent failures to convert winning material advantages (through e.g. mutual material
      depletion, accidental stalemates, or threefold repetitions) elevate draw rates above those
      observed among intermediate players. Conversely, as skill increases toward master and
      computer-engine levels, declining blunder rates cause draw frequencies to rise steadily,
      reflecting convergence toward the conjectured draw under optimal play [19]. Any rating
      system that ignores absolute rating levels fails to capture both the low-skill conversion-
      failure regime and the high-skill asymptotic draw limit.

    Addressing these three limitations requires moving from a scalar expected-score model to
an explicit ternary probability model whose draw mechanism depends directly on the absolute
ratings of both competitors.


3     Related work
The statistical modeling of paired comparisons with ties traces back to two classical extensions
of the Bradley–Terry model [4]. Rao and Kupper [15] introduced a constant cumulative-link
threshold parameter d > 0 around the latent performance difference, defining win, tie, and
loss probabilities via shifted logistic cumulative distribution functions. Davidson [5] proposed
an alternative axiomatic formulation in which the probability of a tie is proportional to the
geometric mean of the win and loss probabilities. More recently, Baker and Scarf [3] derived
tie-accommodating paired-comparison models from discrete order-statistic distributions, while
Ameli et al. [2] generalized pairwise tie thresholds to heterogeneous competitor-specific param-
eters in large-scale evaluation benchmarks.
    In competitive sports and games, dynamic Bayesian extensions such as Glicko [8] and
TrueSkill [11] track time-varying skill uncertainty, with TrueSkill incorporating a fixed Gaussian
cumulative draw margin. However, standard implementations of both Rao–Kupper and David-
son models treat the tie parameter as a global constant across all skill levels. Very recently,
Glickman [9, 10] relaxed this assumption in chess by extending the Davidson framework so that
log-tie propensity (alongside white/black order effects) varies linearly with the players’ aver-
age strength, embedding this specification within a dynamic Bayesian rating system to capture
rising draw rates in tournament and correspondence play. While Glickman’s approach models
monotonic tie growth phenomenologically as a linear function of mean rating, our contribution
bridges statistical paired-comparison theory and behavioral game theory: by linking latent rat-
ings to QRE precision parameters [14] and sequential endgame conversion dynamics, we obtain
an analytically grounded, two-regime tie propensity that applies equally to the Rao–Kupper and
Davidson families and captures non-monotonic draw dynamics across the full skill spectrum.
    A complementary line of research bypasses match outcomes altogether to estimate playing
strength directly from move-level decision quality. By benchmarking human moves against
computer-engine evaluations, move-quality models [6, 16] treat players as stochastic agents

                                                3

whose likelihood of choosing a suboptimal move decays with its evaluation loss. The resulting
“Intrinsic Performance Ratings” (IPRs) map move-error sensitivity onto the Elo rating scale,
providing an absolute benchmark to test for rating drift across eras and isolated player pools [17].
While IPR frameworks require computationally intensive move-by-move engine analysis, our
QRE derivation leverages the same underlying link between rating and move-selection precision
to recover an intrinsic skill anchor directly from ternary match results.


4         Theoretical framework
In this section, we construct our game-theoretic ternary rating framework across both classical
paired-comparison families. We begin in Sec. 4.1 by formulating the generalized Rao–Kupper
and Davidson outcome probabilities and establishing their shared asymptotic boundary condi-
tions. We then derive the high-skill blunder-avoidance propensity via quantal response equilib-
rium in Sec. 4.2, extend it to low-skill conversion failures in Sec. 4.3, and compare the structural
properties of the two resulting models in Sec. 4.4.

4.1        Paired-comparison formulations and boundary conditions
Let ri , rj ∈ R denote the latent ratings of players i and j expressed in natural logit units,
and let ∆r = ri − rj and r̄ = (ri + rj )/2 denote their rating difference and arithmetic mean,
respectively. We consider two distinct generalizations of the Bradley–Terry model for discrete
ternary outcomes Oij ∈ {1, 0.5, 0}, denoting the symmetric skill-dependent draw propensity by
d(ri , rj ) in both frameworks.
    First, following Rao and Kupper [15], the cumulative-link ordinal logistic formulation treats
d(ri , rj ) > 0 as a rating-dependent draw threshold:
                                  ⎧ (︁
                                  ⎨σ (︁∆r − d(ri , rj ))︁                                 if Oij = 1,
                                                       )︁
                                  ⎪
                                  ⎪
                      PRK (Oij ) = σ ∆r + d(ri , rj ) − σ ∆r − d(ri , rj )                if Oij = 0.5,   (3)
                                                            (︁             )︁
                                  ⎪
                                  ⎩1 − σ (︁∆r + d(r , r ))︁
                                  ⎪
                                                                                          if Oij = 0,
                                                             i   j

Because σ(x) = (1 + e−x )−1 is strictly increasing, Eq. (3) defines a valid probability simplex
whenever d(ri , rj ) > 0.
   Second, following Davidson
                          √       [5], the multinomial geometric-mean formulation sets the tie
weight proportional to e e = er̄ , treating d(ri , rj ) ∈ R as a symmetric log-tie propensity2 :
                            ri rj


                                                          ⎧
                                                            r
                                                          ⎪e i
                                                          ⎪               if Oij = 1,
                                                    1     ⎨
                                       PD (Oij ) =       er̄+d(ri ,rj )   if Oij = 0.5,                   (4)
                                                   Zij ⎪
                                                       ⎩erj               if Oij = 0,
                                                       ⎪


where Zij = eri + erj + er̄+d(ri ,rj ) is the partition function. Unlike Eq. (3), Eq. (4) defines a
strictly positive probability simplex for any unconstrained real-valued function d(ri , rj ) ∈ R,
with negative values d(ri , rj ) < 0 simply corresponding to equal-rating draw probabilities below
1/3. Note that white’s first-move advantage can be incorporated directly into either Eq. (3)
or Eq. (4) by replacing ∆r with ∆r + w, where player i plays white and w > 0 quantifies
white’s advantage. In the following, we neglect this color offset to keep the structural analysis
transparent.
    Along the equal-rating slice ri = rj = r (∆r = 0), the draw probabilities in Eqs. (3) and (4)
    2
        Corresponding to tie multiplier ν(ri , rj ) = ed(ri ,rj ) > 0




                                                                 4

simplify respectively to

                                                        d(r, r)
                                                                   (︃         )︃
                      PRK (Oij = 0.5 | r, r) = tanh                ,
                                                          2
                                                                                                      (5)
                                                ed(r,r)
                      PD (Oij = 0.5 | r, r) =              = σ d(r, r) − ln 2 .
                                                                (︁           )︁
                                              2+e  d(r,r)


Importantly, in the high-draw regime (d ≫ 1), the probability of a decisive outcome exhibits
the exact same leading-order exponential tail in both frameworks:

                            d             2                                    ed       2
                           (︃ )︃
               1 − tanh            =          ≈ 2e−d ,                  1−          = d   ≈ 2e−d .    (6)
                            2          ed + 1                                2 + ed  e +2

More generally, holding d fixed for unequal ratings (∆r ̸= 0), both models reproduce the familiar
empirical decay of draw frequency with increasing skill mismatch: P (Oij = 0.5) is symmetric
in ∆r, has its maximum at ∆r = 0, and decreases monotonically toward zero as |∆r| grows.
   Assuming that the game under optimal play is a draw, any valid symmetric draw-propensity
function d(ri , rj ) (whether acting as the cumulative threshold in Rao–Kupper or the log-tie
propensity in Davidson) must satisfy three asymptotic boundary conditions:

  (i) Asymptotic Optimal Draw: As two equally skilled players approach optimal play (ri =
      rj = r → +∞), the game converges to a draw with certainty, i.e.

                                                lim P (Oij = 0.5 | r, r) = 1,                         (7)
                                           r→+∞

     which in both models implies
                                                    lim d(r, r) = +∞.                                 (8)
                                                   r→+∞

 (ii) Dominance Under Extreme Skill Mismatch: If player i approaches optimal play (ri →
      +∞) against an opponent of fixed finite skill rj , player i wins with certainty, i.e.

                                                   lim P (Oij = 1) = 1.                               (9)
                                                 ri →+∞

     Inspecting Eqs. (3) and (4) shows that this requires

                                   lim         ri − d(ri , rj ) = +∞ (Rao–Kupper),
                                          (︁                  )︁
                                ri →+∞
                                          (︃
                                               ri
                                                                   )︃                                (10)
                                   lim            − d(ri , rj ) = +∞ (Davidson).
                                ri →+∞         2

(iii) Non-Degeneracy at Low Skill: As player ratings decrease (ri , rj → −∞), draw probabilities
      must remain strictly positive and well-defined. This implies that, in Rao–Kupper, d(ri , rj )
      must remain strictly positive and bounded away from zero, while in Davidson, d(ri , rj )
      must remain bounded from below so that ed(ri ,rj ) does not vanish.

     Notice that a naive linear function of the arithmetic mean, i.e. d0 + αr̄, violates condition
(ii) whenever α ≥ 2 in the Rao–Kupper model and whenever α ≥ 1 in the Davidson model,
erroneously predicting that an arbitrarily strong engine playing a fixed amateur would fail to
win with certainty.




                                                          5

4.2   Quantal response equilibrium derivation
Since Eqs. (3) and (4) share the identical high-precision decisive-game tail in Eq. (6), we can de-
rive a unified game-theoretic functional form for d(ri , rj ) across both paired-comparison families
directly from behavioral game theory.
    Let us model move selection via a logit quantal response equilibrium (QRE) [14]. In a
position with game-theoretic value V = 0.5, suppose optimal drawing moves yield expected
payoff V = 0.5 while decisive blunders yield V = 0. A player with QRE precision parameter
λi ≥ 0 in a given position s selects a specific move m with probability
                                                                   eλi V (m)
                                         p(m | s) = ∑︁                  λi V (m′ )
                                                                                   ,                         (11)
                                                                   m′ e
where the sum in the denominator runs over all legal moves m′ available at position s. Hence,
the probability that player i commits a game-losing blunder on a given move can be expressed
as
                                       ϵ(λi ) ≈ c e−λi ∆V ,                              (12)
where c > 0 reflects the local ratio of losing moves to drawing moves, and ∆V = 0.5 is the
difference in value between an optimal drawing move and a decisive blunder.
    Over a match of L critical moves per side, a draw occurs when neither player blunders.
Hence, we can express the draw probability as
                                       )︁L (︁                )︁L            (︂                    )︁)︂
             P (draw) ≈ 1 − ϵ(λi )              1 − ϵ(λj )         ≈ exp − Lc e−λi ∆V + e−λj ∆V              (13)
                         (︁                                                            (︁
                                                                                                         .

In (︁the high-precision)︁ regime, i.e. λi , λj ≫ 1, the decisive-game probability is 1 − P (draw) ≈
Lc e−λi ∆V + e−λj ∆V . Matching this expression with the shared asymptotic decisive tail 2e−d
from Eq. (6) and identifying QRE log-precision linearly with rating (λ∆V = αr), we obtain
                                       2e−d = Lc e−αri + e−αrj .                                             (14)
                                                        (︁                        )︁

Solving for d yields the high-precision draw-propensity function for both paired-comparison
families:
                                                         e−αri + e−αrj
                                                      (︄               )︄
                           dhigh (ri , rj ) = d0 − ln                     ,            (15)
                                                               2
where d0 = − ln(Lc/2). Eq. (15) is a smooth soft-minimum of αri and αrj , formalizing the
intuition that a draw requires both players to avoid decisive errors. Because
                               lim dhigh (ri , rj ) = d0 + ln 2 + αrj < ∞,                                   (16)
                              ri →+∞

any α > 0 satisfies both high-skill boundary conditions (i) and (ii) in Eqs. (8)–(10) across both
models.
    The two paired-comparison families differ only in the theoretical upper bound placed on
the slope α under idealized single-blunder QRE dynamics, where the first-blunder win-to-loss
             ϵ(λ )
ratio equals ϵ(λji ) = eα(ri −rj ) . In the Rao–Kupper model, taking the asymptotic high-d limit
(d ≫ |∆r|) gives the win-to-loss odds ratio
                                 PRK (Oij = 1)    e∆r−d
                                               ≈ −(∆r+d) = e2∆r ,                                            (17)
                                 PRK (Oij = 0)  e
yielding an upper bound of α = 2. In the Davidson model, by contrast, the win-to-loss odds
ratio satisfies
                                   PD (Oij = 1)
                                                = e∆r                                 (18)
                                   PD (Oij = 0)
identically for all d(ri , rj ), yielding an upper bound of α = 1. In practice, imperfect conversion
of opponent errors and finite-clock time pressure should attenuate α into the intervals α ∈ (0, 2)
for Rao–Kupper and α ∈ (0, 1) for Davidson.

                                                              6

4.3    Two-regime extension for low-skill conversion failure
The high-skill propensity in Eq. (15) rests on the assumption that any losing blunder by one
player is reliably converted into a victory by the opponent. At very low ratings, however,
players frequently fail to execute elementary checkmating patterns or manage pawn endgames,
resulting in draws via accidental stalemate, threefold repetition, insufficient mating material, or
the 50-move rule. Indeed, under uniformly random legal move selection (λ = 0), chess games
terminate in draws roughly 85% of the time, mostly due to mutual material depletion and the
50-move rule [12].
    To capture this second regime analytically, we model each player’s capacity to convert a
winning advantage as growing exponentially with rating, C(r) = eηr , where η > 0 measures the
rate at which players acquire basic endgame technique. Notice the structural duality between
the two regimes:

   • High-skill blunder avoidance (soft-minimum): Avoiding a decisive game requires both
     players to avoid blundering. Total match error propensity is therefore proportional to the
     sum of individual error rates, 12 (e−αri + e−αrj ), which is dominated by the weaker player.

   • Low-skill conversion capacity (soft-maximum): Avoiding a conversion-failure draw requires
     only that at least one player possesses sufficient technique to force checkmate when ahead.
     Total match conversion capacity is therefore governed by the arithmetic mean of individual
     capacities,
                                                         eηri + eηrj
                                      Cconv (ri , rj ) =             ,                      (19)
                                                              2
     which is dominated by the stronger player.

    To link conversion capacity to draw propensity from first principles, we observe that a
decisive outcome requires two sequential events: a decisive blunder must occur with probability
Pblunder , and the advantaged player must successfully convert that advantage into a win with
conditional probability Pconvert , yielding 1 − P (draw) = Pblunder · Pconvert . Modeling endgame
conversion via a Luce choice ratio between match conversion capacity Cconv (ri , rj ) and unit
baseline endgame resistance gives

                                           Cconv (ri , rj )             1
                            Pconvert =                        =                        .                       (20)
                                         1 + Cconv (ri , rj )   1 + Cconv (ri , rj )−1

Substituting Pblunder ≈ Lc(e−αri + e−αrj ) and Pconvert into the shared leading-order tail rela-
tion 1 − P (draw) ≈ 2e−d and taking negative logarithms yields the additive two-regime draw
propensity:
                                           e−αri + e−αrj                2
                                        (︄               )︄     (︃             )︃
                  d(ri , rj ) = d0 − ln                     + ln 1 + ηr           .        (21)
                                                 2                  e i + eηrj
Embedding Eq. (21) into Eq. (3) defines the QRE–Rao–Kupper rating model, while embedding
it into Eq. (4) defines the QRE–Davidson rating model3 . Importantly, because Cconv (ri , rj ) acts
as a soft-maximum, if a highly skilled player (ri → +∞) faces a novice (rj finite), Cconv (ri , rj ) →
+∞ and the conversion-failure term vanishes, preserving boundary condition (ii) in Eq. (10)
for both models without predicting accidental draws in heavily mismatched games.
     Along the equal-rating diagonal ri = rj = r, Eq. (21) reduces to

                                      d(r, r) = d0 + αr + ln(1 + e−ηr ),                                       (22)
   3
     Note that while both models share the identical functional form for d(ri , rj ) and identical high-draw asymp-
totics, the calibrated parameter values (d0 , α, η) at low-to-moderate draw rates are specific to each link function.




                                                         7

and in the low-skill limit (r → −∞), we have

                                          d(r, r) ≈ d0 − (η − α)r.                                (23)

Hence, for draw propensity to increase as player skill decreases toward random play, we require
η > α > 0. Intuitively, this inequality reflects the hierarchy of chess skills: mastering elementary
checkmating patterns requires substantially less search precision than playing an entire multi-
phase game without a single tactical blunder. Consequently, conversion failures decay faster
with rating (η) than full-game tactical blunders (α), producing a distinct draw minimum at
intermediate skill.
    For any η > α > 0, d(r, r) in Eq. (22) is strictly convex and attains a unique global minimum
at
                          1   η
                                 (︃          )︃
                        ∗
                       r = ln   −1 ,
                          η   α
                                                                                                  (24)
                                              α   η           η
                                                           (︃      )︃        (︃   )︃
                                  ∗      ∗
                       dmin = d(r , r ) = d0 + ln   − 1 + ln     .
                                              η   α          η−α
In the QRE–Davidson model, any dmin ∈ R satisfies all three boundary conditions in Sec. 4.1 au-
tomatically, while in the QRE–Rao–Kupper model, all three boundary conditions hold provided
dmin > 0.

4.4   Structural comparison of the two models
Although both models share the exact same draw-propensity function d(ri , rj ) and identical
high-draw behavior, their underlying probability links behave quite differently when draw rates
are low or when players are unevenly matched. Four practical differences stand out:

1. Decisive games. Suppose we restrict attention solely to games that end in a win or a loss
(Oij ̸= 0.5). In QRE–Davidson, the conditional probability that player i wins is simply

                                 PD (Oij = 1 | Oij ̸= 0.5) = σ(∆r),                               (25)

which depends only on the skill difference ∆r and is completely independent of the draw propen-
sity d(ri , rj ). Intuitively, if a decisive game is triggered by the first fatal blunder, who blunders
first depends strictly on the relative error rates of the two players. In QRE–Rao–Kupper, by
contrast, the draw threshold alters the decisive odds: the conditional win probability shifts from
σ(∆r) when d → 0 to σ(2∆r) when d → ∞, effectively doubling the decisive log-odds slope in
draw-heavy regimes.

2. Relative probabilities of draws and weaker-player wins under large skill mis-
matches. Consider a strong player facing a much weaker opponent (∆r ≫ 1 with rj fixed).
In real chess, holding a much stronger opponent to a draw is difficult, but winning the game is
even harder. QRE–Davidson captures this hierarchy naturally: as ∆r increases, the draw prob-
ability decays as e−∆r/2 whereas the probability of a win by the lower-rated player (Oij = 0)
decays faster as e−∆r . Their ratio,

                                      PD (Oij = 0.5)
                                                     = ed(ri ,rj ) e∆r/2 ,                        (26)
                                       PD (Oij = 0)

grows exponentially with the skill gap, ensuring that draws become increasingly likely relative
to wins by the weaker player as mismatches widen. In QRE–Rao–Kupper, both the draw




                                                       8

probability and the weaker-player win probability decay at the exact same exponential rate
e−∆r , locking their limiting ratio to a constant:

                                     PRK (Oij = 0.5)
                                 lim                 = e2d∞ (rj ) − 1,                               (27)
                               ri →+∞ PRK (Oij = 0)


where d∞ (rj ) = limri →+∞ d(ri , rj ) = d0 + ln 2 + αrj . Whenever d∞ (rj ) < 12 ln 2 ≈ 0.347
(corresponding to equal-rating draw rates below ≈ 17%), Rao–Kupper makes the unrealistic
prediction that a heavily outmatched opponent is more likely to defeat a grandmaster than to
secure a draw.

3. Positivity constraints and equal-rating curvature. Because in the Davidson model
d(ri , rj ) enters through the exponential weight ed(ri ,rj ) , it yields valid probabilities for any real
value d ∈ (−∞, +∞). Moreover, its equal-rating draw curve σ(d − ln 2) is S-shaped (convex
below 0.5 and concave above 0.5), matching the S-shaped geometry of the unapproximated
QRE survival curve PQRE (r) = exp(−2Lce−αr ) in Eq. (13). By contrast, Rao–Kupper’s equal-
rating curve tanh(d/2) is strictly concave for all d > 0 and requires d(ri , rj ) > 0 across every
possible pairing. While requiring dmin > 0 suffices along the equal-rating diagonal, in extreme
mismatches between a strong player (ri ≫ 0) and a beginner (rj ≪ 0), the raw formula in
Eq. (21) approaches d0 + ln 2 + αrj , which eventually turns negative for sufficiently low rj
unless d is passed through a positivity-preserving transformation (such as the softplus mapping
introduced in Sec. 6.2).

4. Latent-performance interpretation and Elo continuity. An appealing conceptual
feature of the QRE–Rao–Kupper model is its direct interpretation as a latent performance-
margin model. Because Eq. (3) represents the probability that two noisy single-game perfor-
mances Yi and Yj fall within a draw margin |Yi − Yj | ≤ d(ri , rj ), replacing the logistic distribu-
tion with a Gaussian distribution yields a direct skill-dependent generalization of TrueSkill [11].
Moreover, letting p0 = P (Oij = 0.5 | r, r) denote the equal-rating draw probability, the slope
                                                  1−p2
of the expected score E(Oij ) at ∆r = 0 is 4 0 in Rao–Kupper compared to 1−p   4
                                                                                 0
                                                                                   in Davidson.
For moderate draw rates (e.g. p0 = 0.10), Rao–Kupper reduces the classical Elo slope (1/4) by
only 1% rather than 10%, keeping expected scores slightly closer to traditional Elo scaling.


5    Online rating update dynamics
Given either QRE–Rao–Kupper (Eqs. (3) and (21)) or QRE–Davidson (Eqs. (4) and (21)), we
can update player ratings online after each observed outcome Oij ∈ {1, 0.5, 0} via a single step
of stochastic gradient ascent on the single-game log-likelihood L(ri , rj ) = ln P (Oij | ri , rj ) with
step-size parameter K > 0:
                                                ∂L                         ∂L
                               ri ← ri + K          ,        rj ← rj + K       .                     (28)
                                                ∂ri                        ∂rj
               ∂d(r ,r )            ∂d(r ,r )
    Let di ≡ ∂rii j and dj ≡ ∂rij j denote the partial derivatives of the two-regime draw
propensity in Eq. (21). Differentiating Eq. (21) yields the shared closed-form propensity gradi-
ent:
                                e−αri                   2            eηri
                                              (︃                )︃
                    di = α −αr           −  η                                ,              (29)
                           e i + e−αrj           2 + eηri + eηrj eηri + eηrj
with dj obtained analogously by swapping indices i and j.




                                                         9

   In the QRE–Rao–Kupper model, defining z± = ∆r ± d(ri , rj ) and p± = σ(z± ) and applying
the chain rule to Eq. (3) yields the piecewise gradient updates for player i,
                                ⎧
                                ⎨(1 − p− )(1 − di ),            if Oij = 1,
                                ⎪
                       ∆riRK
                                ⎪
                             = (1 − p+ − p− ) + di Φ(z+ , z− ), if Oij = 0.5,                  (30)
                        K     ⎪
                              ⎩−p (1 + d ),                     if Oij = 0,
                              ⎪
                                  +      i

and for player j,
                               ⎧
                      ∆rjRK    ⎨−(1 − p− )(1 + dj ),                   if Oij = 1,
                               ⎪
                               ⎪
                            = −(1 − p+ − p− ) + dj Φ(z+ , z− ),        if Oij = 0.5,           (31)
                       K     ⎪
                             ⎩p (1 − d ),                              if Oij = 0,
                             ⎪
                               +      j

where the draw-propensity factor Φ(z+ , z− ) is strictly positive:

                                             p+ (1 − p+ ) + p− (1 − p− )
                             Φ(z+ , z− ) =                               > 0.                  (32)
                                                      p+ − p−

   In the QRE–Davidson model, differentiating the log-partition function yields
                                ∂ ln Zij
                                         = ED (Oij ) + di PD (Oij = 0.5),                      (33)
                                  ∂ri
where
                                                       1
                             ED (Oij ) = PD (Oij = 1) + PD (Oij = 0.5)                   (34)
                                                       2
is player i’s expected score. Across all three outcomes Oij ∈ {1, 0.5, 0}, the three branches
collapse into a single unified update rule:

                    ∆riD (︁
                         = Oij − ED (Oij ) + di I(Oij = 0.5) − PD (Oij = 0.5) ,
                                          )︁    (︁                           )︁
                     K                                                                         (35)
                    ∆rjD
                         = − Oij − ED (Oij ) + dj I(Oij = 0.5) − PD (Oij = 0.5) ,
                            (︁               )︁    (︁                           )︁
                     K
where I(·) denotes the indicator function.

5.1     Behavioral interpretation of draw updates
In both models, the rating update following a draw (Oij = 0.5) decomposes cleanly into two
interpretable components. The first term, given by (1 − p+ − p− ) = 2(0.5 − ERK (Oij )) in
Eq. (30) and by (0.5 − ED (Oij )) in Eq. (35), represents the zero-sum skill correction. Whenever
ri ̸= rj , this term rewards the lower-rated player for holding a draw and penalizes the higher-
rated favorite. The second term, given by di Φ(z+ , z− ) in Rao–Kupper and by di (1 − PD (Oij =
0.5)) in Davidson, represents the non-zero-sum, regime-dependent draw adjustment. Because
both Φ(z+ , z− ) and (1 − PD (Oij = 0.5)) are strictly positive, the sign of this adjustment is
governed entirely by di in Eq. (29). Above the critical rating r∗ , di is positive for equally rated
players, so a draw slightly increases both ratings, reflecting statistical evidence of low-blunder
play. Conversely, below r∗ , di becomes negative, so a draw between novices slightly decreases
both ratings, penalizing mutual conversion failure. Moreover, Eq. (35) makes transparent that
decisive games carry the complementary draw-surprise adjustment −di PD (Oij = 0.5), slightly
moderating rating changes when an unexpectedly decisive game occurs in a draw-heavy elite
pairing.



                                                    10

5.2   Scale anchoring and resistance to rating drift
Neither the ratings updates in Eqs. (30)–(31) nor those in Eq. (35) are zero-sum, i.e. ∆ri +
∆rj ̸= 0. A notable structural consequence of these non-zero-sum dynamics is the breaking
of translation (shift) invariance. In classical Elo-type systems, outcome expectations depend
exclusively on rating differences ri − rj , rendering the model invariant under any global shift
rk ↦→ rk + C. Consequently, standard rating scales require an arbitrary initialization anchor and
cannot distinguish a population whose true playing strength is rising from one that is stagnant.
    In both of our game-theoretic formulations, once the structural parameters (d0 , α, η) are
calibrated, shifting all ratings by a constant changes the predicted draw frequencies and violates
the empirical mapping between rating and draw propensity. Each player’s rating ri therefore
acquires an intrinsic physical interpretation anchored to their equal-opponent draw rate in
Eq. (5) and their position relative to the universal draw minimum r∗ .
    Within a stationary competitive environment, this coupling provides natural resistance to
artificial rating inflation and deflation. If the overall player pool genuinely improves over time
(for instance, due to wider access to training tools), blunder rates decline and equal-rating
draw frequencies rise. The positive draw-propensity adjustments (di > 0 above r∗ ) then shift
the population rating distribution upward to reflect true skill gains rather than masking them
behind a fixed mean. Conversely, when large cohorts of beginners enter a rating pool, their
elevated conversion-failure rates (di < 0 below r∗ ) anchor their ratings in the low-skill regime
without artificially deflating the ratings of established players.
    Importantly, this scale-anchoring mechanism is not confounded by the skill dispersion of
the player pool. In live competitions, aggregate draw frequencies depend not only on absolute
playing strength, but also on matchmaking variance: a tightly clustered pool (|ri − rj | ≈ 0)
exhibits a higher overall draw rate than a widely dispersed pool with frequent skill mismatches,
even at the same mean rating. Because Eqs. (30)–(31) and Eq. (35) are exact stochastic gradients
of their respective single-game conditional log-likelihoods, the expected rating update evaluated
at the true ratings vanishes identically for every pairing (ri , rj ), irrespective of the rating gap
|ri − rj |. When a widely dispersed pool produces fewer overall draws due to wider rating
differences, Eqs. (3) and (4) already anticipate reduced draw probabilities for those mismatched
pairings, leaving the equilibrium rating anchor unaffected by fluctuations in pool dispersion.

5.3   Asymptotic reduction to log-linear Davidson models
Extending our derivation to the Davidson framework reveals an exact analytical link between
behavioral game theory and the strength-dependent paired-comparison models recently pro-
posed by Glickman [9, 10]. Neglecting color effects to match Eq. (4), Glickman [9] specifies
multinomial Davidson probabilities of the form
                                                    ⎧
                                                      r
                                                    ⎪e i ,
                                                    ⎪             if Oij = 1,
                                            1       ⎨
                                P (Oij ) =       eβ0 +(1+β1 )r̄ , if Oij = 0.5,                              (36)
                                           Zij ⎪
                                               ⎩erj ,             if Oij = 0,
                                               ⎪


which corresponds precisely to Eq. (4) with a log-linear mean tie propensity dlin (ri , rj ) = β0 +
β1 r̄.
     To see how Eq. (36) emerges from our QRE–Davidson model, let us write ri = r̄ + ∆r/2
and rj = r̄ − ∆r/2. Using the hyperbolic identities 21 (e−αri + e−αrj ) = e−αr̄ cosh(α∆r/2) and
2 (e   + eηrj ) = eηr̄ cosh(η∆r/2), the two-regime log-tie propensity d(ri , rj ) in Eq. (21) admits
1 ηri

the exact decomposition
                                                                                 (︄                    )︄
                                                            α∆r                          e−ηr̄
                                                             (︃    )︃
           d(ri , rj ) =     d0 + αr̄        −      ln cosh                 + ln 1 +             .           (37)
                             ⏞ ⏟⏟ ⏞                          2                       cosh(η∆r/2)
                           Log-linear mean          ⏞        ⏟⏟     ⏞        ⏞            ⏟⏟            ⏞
                                                 Mismatch blunder penalty    Conversion-failure correction


                                                             11

Eq. (37) shows that Glickman’s phenomenological specification (β0 = d0 , β1 = α) is the exact
asymptotic limit of QRE–Davidson under two joint conditions: (i) reliable endgame conver-
sion (ηr̄ ≫ 1), under which the third term decays exponentially as O(e−ηr̄ ), and (ii) tightly
matched pairings (|α∆r| ≪ 1), under which ln cosh(α∆r/2) = 81 α2 (∆r)2 + O(∆r4 ) ≈ 0. Be-
cause Glickman [9, 10] calibrated Eq. (36) primarily on top over-the-board tournaments and
correspondence player pools (where players sit well above r∗ and pairings are relatively close)
both approximations are well satisfied in that domain.
    Across wider skill distributions and unrestricted matchmaking pools, however, retaining
the full two-regime structure in Eq. (37) resolves two structural limitations of the log-linear
approximation. First, under extreme skill mismatches (ri → +∞ at fixed rj ), dropping the
                                                                                  1+β1
mismatch blunder penalty causes the draw weight in Eq. (36) to grow as e 2 ri , violating
mismatch dominance (boundary condition (ii)) whenever β1 ≥ 1. Retaining the term cancels
the divergent 12 αri growth and ensures limri →+∞ d(ri , rj ) = d0 + ln 2 + αrj < ∞, preserving
win dominance for all η > α > 0 (while single-blunder QRE dynamics independently bound the
intrinsic slope to α ≤ 1). Second, in the low-skill regime (r → −∞), dlin (r, r) = β0 + β1 r drives
equal-rating draw probabilities monotonically to zero when β1 > 0, causing equal-rating draws
to shift both players’ ratings upward at every skill tier. Retaining the conversion-failure term in
Eq. (37) restores the full U-shaped draw profile and reverses the sign of draw updates below r∗ ,
preventing beginner conversion failures from artificially inflating novice ratings. At the same
time, Glickman [9, 10] incorporates strength-dependent color effects and a dynamic Bayesian
state-space filter for time-varying rating uncertainty, making a synthesis of our QRE–Davidson
likelihood with dynamic Bayesian filtering a natural direction for future work.


6    Empirical validation on online chess games
To test whether real competitive play exhibits the two-regime draw dynamics predicted by our
game-theoretic framework, we analyze a large corpus of rated chess games played on Lichess.org.
Lichess is a free, open-source online chess platform hosting nearly 100 million rated games per
month, with over 9 billion cumulative games publicly archived in its monthly open database
[13].
    Across each time-control category (such as Rapid or Blitz), Lichess tracks player strength
using the Glicko-2 rating system, which is a dynamic Bayesian extension of Glicko [8] that
maintains a point rating R, a rating deviation measuring current uncertainty, and a volatility
parameter. Every newly registered account is initialized at the platform’s nominal anchor of
R0 = 1500. To map observed platform ratings Rk (expressed on the traditional 400-point logistic
scale) onto the latent natural-logit coordinates of Sec. 4, we center ratings at this 1500-point
initialization anchor and define standardized platform logits as
                                            ln 10 (︁
                                     xk =            Rk − 1500 .                              (38)
                                                              )︁
                                             400
Centering at 1500 places the reference origin xk = 0 near the middle of the active human
rating distribution. Along the equal-rating diagonal (RW ≈ RB , so xW − xB ≈ 0), any global
scale factor between dynamic Glicko-2 ratings and static paired-comparison logits is absorbed
directly into the effective slopes (α, η) in Eq. (22), allowing us to set rk = xk without loss of
generality. Across unconstrained pairings (RW ̸= RB ), by contrast, decisive win-versus-loss
frequencies separately identify the latent rating scale, which we capture via a model-specific
multiplier rk = γxk (γ > 0).
    Before turning to the data, it is also important to note that online chess is predominantly
played under faster time controls than classical over-the-board tournaments. Because Eq. (21)
models move selection and endgame conversion without an explicit clock-depletion variable, the
theoretical U-shaped draw profile characterizes play under ample thinking time. Under tight

                                                 12

zero-increment clocks, time acts as an exogenous upper bound on game duration that converts
protracted games into decisive time forfeits, reducing overall draw rates and truncating the two
skill regimes asymmetrically. In particular, low-skill conversion-failure draws (such as drifting
into the 50-move rule, mutual material depletion, or accidental late-game stalemates) typically
unfold over long games. Under very fast clocks, novices frequently exhaust their time while
opposing mating material remains on the board, converting potential draws into losses on time.
Consequently, while a pronounced U-shaped draw profile should emerge in slower formats,
progressively tighter clocks should attenuate both tails and flatten the low-skill left branch
most strongly.
    We organize our empirical evaluation in two complementary stages. First, in Sec. 6.1,
we isolate stratified equal-rating pairings across Rapid and Blitz formats to test the diagonal
U-shaped draw trajectory and its deformation under increasing clock pressure. Second, in
Sec. 6.2, we evaluate out-of-sample ternary probability calibration across nearly two million
unconstrained pairings spanning arbitrary skill mismatches.

6.1   Equal-rating draw dynamics across time controls
To test both the baseline U-shaped prediction and its systematic deformation under tighter
clocks, we extract games from the November 2026 Lichess standard rated archive [13] across
three zero-increment time controls spanning decreasing thinking budgets: Rapid (10 + 0, ten
minutes per side) and two Blitz formats (5 + 0 and 3 + 0, five and three minutes per side,
respectively). To eliminate non-competitive artifacts, we discard games involving bot accounts,
aborted games, and games terminated by player disconnection.
    For each time control, we partition the Lichess rating spectrum from 700 to 2400 into
17 contiguous bins of width 100 rating points: [700, 800), [800, 900), . . . , [2300, 2400). Because
binning unrestricted pairings solely by their arithmetic mean rating R̄ = (RW + RB )/2 would
confound absolute skill with pairing dispersion (artificially reducing observed draw frequencies
whenever |RW − RB | is large), we isolate the one-dimensional equal-rating slice ri = rj = r
directly by admitting a game into bin k if and only if both white and black hold ratings within
that same 100-point interval. This ensures |RW − RB | < 100 in all cases (and typically much
smaller). Within every rating bin and time control, we draw a uniform random sample of
N = 5,000 games (85,000 games per format), providing uniform       statistical precision across the
entire rating span with binomial standard error SE(p̂k ) = p̂k (1 − p̂k )/N for the observed draw
                                                            √︁

frequency p̂k = ndraw,k /N .
    As shown in Figure 1, empirical draw frequencies depart markedly from the constant-rate
assumption implicit in classical Elo-type systems and confirm the predicted interplay between
skill regimes and thinking time. In the ten-minute Rapid format (10 + 0, Figure 1a), where
players have sufficient time to reach natural board terminations, draw frequencies follow a
clear U-shaped trajectory, dropping from ≈ 6.2% in the 700–800 bin to an interior minimum
of ≈ 3.4% around 1200–1300 rating points before climbing convexly to ≈ 9.2% in the 2300–
2400 tier. Moving to tighter clocks progressively compresses this profile in accordance with
clock truncation. On the low-skill left branch, reducing the thinking budget to five minutes
(5 + 0, Figure 1b) lowers the 700–800 draw rate to ≈ 4.5%, while three-minute Blitz (3 + 0,
Figure 1c) flattens the novice uptick almost completely (≈ 3.3% at 700–800, matching the
≈ 3.2%–3.5% plateau across 800–1600). On the high-skill right branch, faster move execution
allows the upward blunder-avoidance trend to persist across all three formats, though time-
scramble blunders and endgame flaggings moderate the 2300–2400 draw rate from ≈ 9.2%
(10 + 0) to ≈ 8.5% (5 + 0) and ≈ 7.2% (3 + 0).
    Mapping each bin midpoint Rk to rk = xk via Eq. (38) and fitting the equal-rating draw
probability curves in Eq. (5) coupled with Eq. (22) via nonlinear least squares over (d0 , α, η)
confirms that both game-theoretic models closely track the empirical distributions within their
95% confidence intervals across all three formats (Figure 1). Along this equal-rating slice, the

                                                13

Figure 1: Observed equal-bin draw frequencies with 95% binomial confidence intervals alongside
the fitted QRE–Rao–Kupper (solid black) and QRE–Davidson (dashed orange) analytical curves
derived from Eqs. (5) and (21) across decreasing time controls: (a) Rapid (10 + 0), (b) Blitz
(5 + 0), and (c) Blitz (3 + 0).




                                             14

two models produce nearly identical curves, differing only slightly: QRE–Rao–Kupper reaches
a slightly lower minimum around 1200–1400 in Rapid play, whereas QRE–Davidson rises a bit
more steeply at the 2200–2400 tier and remains flatter at low ratings in fast Blitz.

6.2   Out-of-sample calibration on unconstrained pairings
While the stratified equal-rating analysis in Sec. 6.1 isolates the diagonal ri = rj without
parametric confounding, live matchmaking pools span unconstrained skill differences (∆r ̸=
0). To evaluate ternary probability calibration across the full two-dimensional rating space
(rW , rB ) and compare our two-regime formulations against constant-tie baselines and the log-
linear Davidson model of Glickman [9], we analyze an unrestricted sample of 2 million rated
Lichess games played during November 2026 in the Rapid (10 + 0) format. Removing aborted
games and uncalibrated accounts sitting at the exact R0 = 1500 initialization anchor yields
1,961,580 valid games, which we split chronologically into an initial 50% training set and a
held-out 50% test set.
    Rather than jointly re-estimating hundreds of thousands of sparse player parameters on a
static sample, we condition on pre-game platform ratings via rk = γxk (k ∈ {W, B}), fitting
the scale multiplier γ > 0 alongside the structural tie parameters via maximum likelihood on
the training set. Calibrating γ per model accounts both for dispersion differences between
dynamic Glicko-2 ratings and static paired-comparison logits, and for the distinct decisive log-
odds scaling of the Rao–Kupper and Davidson families discussed in Sec. 4.4. Furthermore,
while QRE–Davidson embeds d(rW , rB ) from Eq. (21) directly into Eq. (4) without domain
restrictions, on unconstrained pairings the raw additive propensity d(rW , rB ) in Eq. (21) can
become negative in heavily mismatched games between a high-rated player (ri ≫ 0, where
conversion failure vanishes) and a novice (rj ≪ 0). To ensure strict global positivity in Eq. (3)
across all (rW , rB ) ∈ R2 while preserving the exact high-precision asymptotic relation d+ ≈ d
for d ≫ 1, we map the Rao–Kupper threshold through a smooth softplus link, d+ (rW , rB ) =
ln(1 + ed(rW ,rB ) ) > 0, for both constant and QRE Rao–Kupper specifications.

Table 1: Maximum-likelihood structural parameters trained on Ntrain = 980,790 unconstrained
games, expressed on each model’s native latent scale rk = γ̂xk , alongside the implied equal-
rating draw minimum RElo
                       ∗ .

            Model                         γ̂          dˆ0      β̂1 or α̂     η̂          ∗
                                                                                        RElo
            Constant Rao–Kupper         0.5359    −2.3513          –          –          –
            Constant Davidson           0.5663    −2.3600          –          –          –
            Glickman (Log-Linear D)     0.5663    −2.3540       0.0616        –          –
            QRE–Rao–Kupper              0.5351    −3.1671       0.5695     0.9581      1370.5
            QRE–Davidson                0.5636    −3.1750       0.5396     0.9070      1369.4



Table 2: Out-of-sample negative log-likelihood (NLL), ternary Brier score, and paired per-
game NLL differences relative to Glickman’s log-linear Davidson model (∆NLL = NLLmodel −
NLLGlickman , with paired standard errors and z-scores) on the held-out test set.
  Model                      Test NLL     Brier Score       ∆NLL (×10−4 )         SE (×10−4 )   z-score
  Constant Rao–Kupper         0.83331      0.53083             +1.42                 0.20        +7.15
  Constant Davidson           0.83326      0.53080             +0.97                 0.17        +5.88
  Glickman (Log-Linear D)     0.83316      0.53079              0.00                   –           –
  QRE–Rao–Kupper              0.83261      0.53072             −5.59                 0.39       −14.23
  QRE–Davidson                0.83256      0.53073             −6.08                 0.35       −17.21

   Tables 1 and 2 report the fitted structural parameters and out-of-sample predictive metrics

                                                 15

across all five models. As shown in Table 1, both two-regime game-theoretic formulations re-
cover physically consistent estimates satisfying η̂ > α̂ > 0, with high-skill blunder-avoidance
slopes lying inside their theoretical QRE bounds, and locating the interior draw minimum
at RElo
     ∗ ≈ 1370. On the held-out test set (Table 2), Glickman’s log-linear Davidson model im-

proves significantly over both constant-tie baselines, confirming the value of strength-dependent
tie modeling. Incorporating the two-regime QRE mechanism, however, yields a far larger
improvement over Glickman for both QRE–Rao–Kupper (z = −14.23) and QRE–Davidson
(z = −17.21), with QRE–Davidson achieving the best overall calibration and outperforming
QRE–Rao–Kupper in a direct paired test (z = −4.41, p = 1.0 × 10−5 ) without requiring an
auxiliary positivity mapping.
    Panels (a) and (b) of Figure 2 together with Table 3 explain why the two-regime formula-
tion outperforms a monotonic log-linear mean across both tails of the skill distribution. When
a single linear slope β1 r̄ is fitted across an online pool spanning beginners and masters, elevated
conversion-failure draws below 1200 rating points pull the global slope down to β̂1 = 0.0616,
which is nearly an order of magnitude shallower than the high-skill QRE slope α̂ ≈ 0.54 (Fig-
ure 2a). As detailed in Table 3, this single-slope compromise degrades calibration at both
extremes: in the low-skill regime (R̄ < 1200), Glickman’s positive slope underpredicts beginner
draws and performs worse than constant-tie baselines, while in the high-skill regime (R̄ ≥ 2000),
the flattened linear trend severely underpredicts master-level draw rates. By decoupling low-skill
conversion capacity (η) from high-skill blunder avoidance (α), QRE–Davidson and QRE–Rao–
Kupper match Glickman across intermediate ratings (1200–1800) while achieving pronounced
calibration gains across both the low-skill left branch and the high-skill right branch (Figure 2b).

Table 3: Regime-sliced out-of-sample negative log-likelihood across diagnostic subsets of the
held-out test set, partitioned by mean rating R̄ = (RW + RB )/2 and absolute rating gap
|∆R| = |RW − RB |.
  Test Subset                  Ngames   Const. RK    Const. D   Glickman    QRE–RK       QRE–D
  All test games              980,790     0.83331    0.83326     0.83316     0.83261    0.83256
  Low skill (R̄ < 1200)       249,226     0.83360    0.83353     0.83406     0.83301    0.83293
  High skill (R̄ ≥ 2000)      55,134      0.87900    0.87880     0.87592     0.87222    0.87227
  Mismatched (|∆R| ≥ 200)      37,449     0.67152    0.67092     0.67112     0.67277    0.67138

    Finally, Figure 2c and the mismatched pairing slice (|∆R| ≥ 200) in Table 3 directly probe
the off-diagonal structural differences derived in Sec. 4.4. Across close and moderately mis-
matched pairings up to |∆R| ≈ 225, both QRE models steadily outperform Glickman’s log-
linear specification, with their calibration gain increasing as the rating gap grows from 0 to 200
points (Figure 2c). Beyond |∆R| ≈ 250, however, the two link families diverge sharply: QRE–
Rao–Kupper shows a clear NLL penalty due to its overly steep e−∆r draw decay under wide
skill mismatches. By contrast, QRE–Davidson remains statistically aligned with Glickman’s
baseline even at gaps of 250–400 Elo points, confirming that Davidson’s geometric-mean e−∆r/2
scaling yields more realistic probabilities for draws relative to weaker-player wins. The slight re-
maining edge of Constant Davidson and Glickman over QRE–Davidson on extreme mismatches
(|∆R| ≥ 200) likely reflects the higher prevalence of volatile or provisionally calibrated ac-
counts in unusually wide online pairings, for whom the soft-minimum penalty − ln cosh(α∆r/2)
marginally underpredicts residual draw frequency. We also emphasize that conditioning on
pre-game Glicko-2 ratings evaluates static conditional outcome calibration rather than end-to-
end rating trajectories. Assessing how non-zero-sum draw updates dynamically anchor latent
ratings over sequential match histories remains an avenue for future work.




                                                16

Figure 2: Out-of-sample evaluation across Ntest = 980,790 unconstrained rated games. (a)
Observed draw frequencies with 95% binomial confidence intervals versus mean predicted draw
probabilities across 100-point mean-rating bins R̄ = (RW + RB )/2 for Glickman’s log-linear
Davidson model, QRE–Rao–Kupper, and QRE–Davidson. (b) Paired per-game negative log-
likelihood difference ∆NLL = NLLmodel − NLLGlickman (95% confidence bands) as a function of
mean rating R̄. (c) Paired ∆NLL (95% confidence bands) across 50-point bins of the absolute
rating gap |∆R| = |RW − RB |. Negative values in (b) and (c) indicate superior out-of-sample
probability calibration relative to Glickman.



                                            17

7    Conclusion
Classical Elo-type rating systems achieve simplicity by compressing ternary match results into
a scalar expected score, leaving win, draw, and loss probabilities unidentifiable and enforcing
rating-invariant draw adjustments across all skill tiers. In this article, we addressed these limi-
tations by coupling classical paired-comparison models with behavioral game theory. Starting
from asymptotic boundary conditions for zero-sum games that are drawn under optimal play,
we derived a unified, closed-form, two-regime draw-propensity function d(ri , rj ) from quantal
response equilibrium and sequential endgame conversion dynamics, showing that it extends both
the cumulative logistic framework of Rao and Kupper [15] and the multinomial geometric-mean
framework of Davidson [5]. The resulting expression captures the structural duality between
high-skill mutual blunder avoidance (governed by a smooth soft-minimum of player ratings)
and low-skill conversion capacity (governed by a smooth soft-maximum), producing a U-shaped
equal-rating draw profile with a unique interior minimum at r∗ and recovering the log-linear
strength-dependent Davidson model of Glickman [9] in the high-conversion, small-mismatch
limit.
    Comparing the two resulting rating systems and their exact gradient-based updates high-
lighted both shared strengths and distinct off-diagonal behaviors. Both models break the trans-
lation invariance of classical Bradley–Terry and Elo models, providing an intrinsic physical
rating anchor that resists artificial pool-wide inflation and deflation, and both naturally reverse
the sign of equal-rating draw adjustments across r∗ . Between the two families, QRE–Rao–
Kupper retains a direct performance-margin interpretation that extends naturally to Gaussian
systems like TrueSkill, whereas QRE–Davidson operates natively over d(ri , rj ) ∈ R without pos-
itivity constraints, collapses online rating updates into a single unified score-plus-draw-surprise
rule, keeps conditional decisive win probabilities invariant to draw propensity, and maintains
realistic probabilities for draws relative to weaker-player wins under wide skill mismatches.
    Our two-stage empirical evaluation on online Lichess games confirmed these theoretical
predictions. Across stratified equal-rating pairings in Rapid and Blitz formats, both models
accurately reproduced the U-shaped draw trajectory as well as the asymmetric clock-truncation
effect that flattens the low-skill conversion-failure branch under tighter time controls. In out-
of-sample evaluation across nearly two million unconstrained Rapid pairings, both two-regime
formulations significantly outperformed constant-tie baselines and Glickman’s log-linear David-
son specification. Crucially, decoupling low-skill conversion capacity (η) from high-skill blun-
der avoidance (α) prevents elevated beginner draw rates from flattening the global high-skill
slope, yielding substantial calibration gains across both tails of the rating spectrum. Moreover,
QRE–Davidson achieved the best overall out-of-sample likelihood and outperformed QRE–Rao–
Kupper both overall and on heavily mismatched pairings without requiring an auxiliary softplus
positivity mapping.
    Several natural extensions merit further investigation. First, while our online update rules
operate as point-estimate stochastic gradients with a fixed step size K, embedding the models’
likelihoods within a dynamic Bayesian state-space filter (analogous to Glicko [8], TrueSkill [11],
or Glickman [10]) would track time-varying rating uncertainty and adaptive step sizes along-
side skill-dependent draw probabilities. Second, while our unconstrained benchmark evaluated
static conditional probability calibration using pre-game Glicko-2 platform ratings as covari-
ates, running end-to-end sequential rating replay from raw match histories will test how the
non-zero-sum gradient updates in Eqs. (30)–(35) dynamically anchor population rating drift
and reshape individual rating trajectories over time. Third, because the intercept d0 reflects
the effective number of critical non-book decisions while α and η capture time-constrained
search and conversion precision, fitting (d0 , α, η) systematically across finer time controls and
randomized-opening variants (such as Chess960) offers a structural basis for calibrating cross-
format rating pools. Finally, because our asymptotic boundary conditions rest on convergence


                                                18

to a game-theoretic draw, the same two-regime framework extends naturally beyond chess to
other zero-sum games that are either proven or strongly believed to be drawn under optimal
play, such as checkers.


Data availability
All games analyzed in this study are publicly available from the Lichess Open Database [13].
Analysis scripts and extracted summary subsets are available from the author upon reasonable
request.


Acknowledgments
The author thanks Jeff Sonas and Mark E. Glickman for helpful correspondence and insightful
comments on an earlier version of this manuscript.


References
 [1] L. Victor Allis. Searching for Solutions in Games and Artificial Intelligence. PhD thesis,
     University of Limburg, Maastricht, The Netherlands, 1994.
 [2] Siavash Ameli, Siyuan Zhuang, Ion Stoica, and Michael W. Mahoney. A statistical frame-
     work for ranking LLM-based chatbots. The Thirteenth International Conference on Learn-
     ing Representations, 2024. doi: 10.48550/arxiv.2412.18407.
 [3] Rose Baker and Philip Scarf. Modifying Bradley–Terry and other ranking models to allow
     ties. IMA Journal of Management Mathematics, 32:451–463, 2020. doi: 10.1093/imaman/
     dpaa027.
 [4] Ralph Allan Bradley and Milton E. Terry. Rank analysis of incomplete block designs: I. the
     method of paired comparisons. Biometrika, 39(3/4):324–345, 1952. doi: 10.2307/2334029.
 [5] Roger R. Davidson. On extending the Bradley-Terry model to accommodate ties in paired
     comparison experiments. Journal of the American Statistical Association, 65(329):317–328,
     1970. doi: 10.1080/01621459.1970.10481082.
 [6] Giuseppe Di Fatta, Guy McC. Haworth, and Kenneth W. Regan. Skill rating by Bayesian
     inference. In 2009 IEEE Symposium on Computational Intelligence and Data Mining, pages
     89–94. IEEE, 2009. doi: 10.1109/cidm.2009.4938634.
 [7] Arpad E. Elo. The Rating of Chessplayers, Past and Present. Arco Publishing, New York,
     1978. ISBN 9780668047210.
 [8] Mark E. Glickman. Parameter estimation in large dynamic paired comparison experiments.
     Journal of the Royal Statistical Society Series C: Applied Statistics, 48(3):377–394, 1999.
     doi: 10.1111/1467-9876.00159.
 [9] Mark E Glickman. Paired comparison models with strength-dependent ties and order
     effects. Statistical Modelling, 26(5):476–499, 2026.
[10] Mark E. Glickman. Rating competitors in games with strength-dependent tie probabilities.
     Journal of Data Science, 24(4):646–665, 2026. ISSN 1680-743X. doi: 10.6339/25-JDS1209.
[11] Ralf Herbrich, Tom Minka, and Thore Graepel. TrueSkill™: A Bayesian skill rating system.
     In B. Schölkopf, J. Platt, and T. Hoffman, editors, Advances in Neural Information Pro-
     cessing Systems 19, pages 569–576. MIT Press, 2007. doi: 10.7551/mitpress/7503.003.0076.

                                              19

[12] François Labelle. Statistics on random chess games. https://wismuth.com/chess/
     random-games.html, 2016. Monte Carlo analysis of 2.928 × 1010 uniformly random le-
     gal chess games.

[13] Lichess. Lichess open database. https://database.lichess.org, 2026. Standard rated
     chess games archive, November 2026.

[14] Richard D. McKelvey and Thomas R. Palfrey. Quantal response equilibria for normal form
     games. Games and Economic Behavior, 10(1):6–38, 1995. doi: 10.1006/game.1995.1023.

[15] P. V. Rao and L. L. Kupper. Ties in paired-comparison experiments: A generalization of
     the Bradley-Terry model. Journal of the American Statistical Association, 62(317):194–204,
     1967. doi: 10.1080/01621459.1967.10482901.

[16] Kenneth Regan and Guy Haworth. Intrinsic chess ratings. In Proceedings of the AAAI
     Conference on Artificial Intelligence, volume 25, pages 834–839, 2011. doi: 10.1609/aaai.
     v25i1.7951.

[17] Kenneth W. Regan, Bartlomiej Macieja, and Guy McC. Haworth. Understanding dis-
     tributions of chess performances. In Lecture Notes in Computer Science, pages 230–243.
     Springer Berlin Heidelberg, 2012. doi: 10.1007/978-3-642-31866-5_20.

[18] Jonathan Schaeffer, Neil Burch, Yngvi Björnsson, Akihiro Kishimoto, Martin Müller,
     Robert Lake, Paul Lu, and Steve Sutphen. Checkers is solved. Science, 317(5844):1518–
     1522, 2007. doi: 10.1126/science.1144079.

[19] Claude E. Shannon. Programming a computer for playing chess. The London, Edinburgh,
     and Dublin Philosophical Magazine and Journal of Science, 41(314):256–275, 1950. doi:
     10.1080/14786445008521796.

[20] Ernst Zermelo. Über eine anwendung der mengenlehre auf die theorie des schachspiels.
     In Proceedings of the Fifth International Congress of Mathematicians, volume 2, pages
     501–504. Cambridge University Press, 1913.




                                              20
