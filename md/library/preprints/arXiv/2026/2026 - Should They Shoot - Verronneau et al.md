<!-- source: library/preprints/arXiv/2026/2026 - Should They Shoot - Verronneau et al.pdf -->
<!-- item: https://arxiv.org/abs/2611.41124 -->
<!-- authors: Remi Verronneau, Matías Ortiz-Angel, Vianney Perchet -->
<!-- machine conversion from the stored PDF via pdftotext, 2026-12-01; equations, tables and figures are NOT preserved - consult the PDF for those -->

# Should They Shoot?

                                                                      Should They Shoot?
                                               Behavioral regularization for decision-focused causal
                                                     learning in football under low overlap

                                                  Rémi Verronneau1,2 , Matías Ortiz-Angel3 , and Vianney Perchet2
                                                             1
                                                                 Footovision remi.verronneau@footovision.com
arXiv:2611.41124v1 [stat.AP] 30 Nov 2026




                                                                     2
                                                                       CREST, ENSAE, & Inria FairPlay
                                                                            3
                                                                              Universidad de Chile



                                                  Abstract. We study the shooting decision in football from observational
                                                  data. The goal is not only to predict a well-calibrated goal probability, but
                                                  to learn a causal decision rule for when a player should shoot. Here, policy
                                                  learning based on the Conditional Average Treatment Effect (CATE) is
                                                  unstable: shooting is beneficial on average, yet rarely observed in many
                                                  states, especially where the propensity to shoot is low. We propose a
                                                  decision-focused behavioral regularization term that uses observed expert
                                                  actions as a directional signal to stabilize the sign of the treatment-effect
                                                  score in low-overlap regions, the exact regime where standard causal
                                                  estimators fail and where the policy decision matters most. We give a
                                                  population-level analysis of the term (its minimizer is proportional to the
                                                  log-odds of the behavior policy), a controlled evaluation on simulated
                                                  data where the true CATE is known, and an application on recent real
                                                  data using spatio-temporal graphs encoded by a graph neural network.
                                                  Empirically, behavioral regularization is the only variant that achieves
                                                  both factual quality comparable to DragonNet and a realistic, actionable
                                                  policy (shot rate and agreement with expert behavior close to human
                                                  decisions), where the others achieve only one.

                                                  Keywords: causal inference · policy learning · low overlap · graph neural
                                                  networks · football analytics.


                                           1    Introduction

                                           Why doesn’t he shoot? In professional football, deciding whether to shoot or keep
                                           the ball is a repeated, high-stakes decision, especially in the dangerous areas of
                                           the pitch. These decisions directly affect match outcomes and sit at the heart of
                                           tactical analysis. Existing tools such as expected goals (xG) or models that assign
                                           value to actions and possessions (VAEP, EPV) [1,2] give useful descriptions, but
                                           they do not answer a causal question: given the positions, velocities, and defensive
                                           context of the current frame, would the team be better off if the player shot? In
                                           short: given the current game state, should the player shoot?
                                               This question is naturally framed in terms of conditional treatment effects.
                                           Let T = 1 be the action shoot and T = 0 do not shoot. For a game state x, the
2       R. Verronneau et al.

conditional average treatment effect (CATE) is τ (x) = E[Y (1) − Y (0) | X = x],
where Y (1), Y (0) are the potential outcomes (a goal within a fixed horizon),
and the matching decision rule is π̂(x) = 1{τ̂ (x) > 0}. A problem shows up
right away: although the average effect of shooting is often positive, shooting
is conditionally rare in many states. This low-overlap regime [3] makes local
comparisons between actions unreliable. A standard CATE estimator can then
assign positive scores almost everywhere and produce an unrealistic “always shoot”
policy, which is exactly the failure mode we want to avoid in decision support.
    Our proposal is the following: we augment a standard causal objective (Drag-
onNet) [4] with a behavioral regularization term built from the observed action.
The regularizer does not replace the causal objective: it adds a directional learn-
ing signal. In professional football, players do not shoot at random: on average,
they shoot more often in states where shooting is beneficial. This means that
the observed action carries weak but useful information about the sign of the
treatment effect, which we exploit as a directional signal to stabilize the policy
in low-overlap regions.

Contributions. (C1) We frame the shooting decision as a low-overlap policy-
learning problem from observational data. (C2) We propose a behavioral-
regularized DragonNet on game graphs that uses the observed action as a
directional regularizer of the CATE score. (C3) We characterize, at the popu-
lation level, the minimizer of the behavioral term, which is proportional to the
log-odds of the behavior policy. (C4) We validate the mechanism on simulated
data (true CATE known) and then on real multi-league data, showing that
behavioral regularization gives the best trade-off between factual quality and
decision quality.


2    Setup and problem

We observe i.i.d. triples (Xi , Ti , Yi )ni=1 , with X ∈ X the game state, T ∈ {0, 1}
the observed action, and Y ∈ {0, 1} the outcome. Let Y (1), Y (0) be the potential
outcomes and e(x) := P(T = 1 | X = x) the propensity. We assume consistency
(Y = T Y (1) + (1 − T )Y (0)) and positivity (0 < e(x) < 1 for all x ∈ X ). In
practice, however, shooting is a conditionally rare action: far from goal or under
heavy defensive pressure, players almost never shoot (e(x) ≈ 0), while in clear
one-on-one situations they almost always do (e(x) ≈ 1). This is precisely the
low-overlap regime motivated in Section 1 and the central challenge this work
addresses.
    Unlike most causal inference methods, we do not assume conditional ig-
norability (Y (0), Y (1) ⊥ T | X). In practice, unobserved factors (field vi-
sion, instantaneous perceptual information, communication between teammates,
or the player’s intent) can affect both the decision to shoot and the chance
of success. We therefore separate three levels. (i) The ideal causal quantity
τ (x) = E[Y (1) − Y (0) | X = x] defines the optimal policy π ⋆ (x) = 1{τ (x) > 0};
we do not assume it is identifiable. (ii) The estimated observational quantity
                  Should They Shoot? Behavioral-regularized causal learning                 3

τ̃ (x):= µ1 (x) − µ0 (x), where µt (x) := E[Y | T =t, X=x] are the conditional out-
come means, is what the network actually learns, producing an estimate τ̃ˆ(x).
In general, τ̃ (x) = τ (x) + B(x), where B(x) is the selection bias concentrated
in the low-overlap region (characterized empirically in Sec. 5); note that under
conditional ignorability B(x) = 0 and τ̃ = τ , but we do not assume this holds
here. (iii) The ultimate target is sign(τ (x)); since τ is not identifiable, the real
objective is the sign of τ̃ˆ, which agrees with sign(τ (x)) whenever B(x) does not
flip it: behavioral regularization aims to fix sign(τ̃ˆ) where B(x) flips it, without
claiming to recover τ (x). The lack of conditional ignorability is not a limitation
of our approach: our goal is not to identify τ (x) exactly, but to learn a decision
rule with the correct sign.
     The practical difficulty is not the marginal shot rate but conditional rarity:
there are large regions where e(x) ≈ 0. Estimating µ1 (x) there is hard, because
few comparable shots are observed. This is exactly where a policy based on a naive
CATE becomes unstable; the proposed regularization is a methodological fix for
this regime. On our real data, 25% of states have ê(x) ∈ / [0.05, 0.95] (median 0.21,
5th percentile 0.01): the low-overlap regime is documented empirically (Fig. 1).

                                8                                         T = 1 (shots)
                                                                          T = 0 (no shot)
                                6
                      density




                                4
                                2
                                0
                                    0.0   0.2         0.4      0.6        0.8         1.0
                                                estimated propensity e(x)


Fig. 1. Low overlap (real data): distribution of ê(x) by action. A large mass near 0/1
documents the hard regime, where causal supervision for one arm is rare.


3    Related work
Causal effect estimation and policy learning. The potential-outcomes framework
goes back to Rubin [5] and Rosenbaum–Rubin [6], who introduced the propensity
score as the key balancing quantity in observational studies. A large family of
CATE estimators followed: meta-learners that split the problem into nuisance
regressions (S-, T-, and X-learners) and tree-based methods such as causal
forests, alongside neural estimators like TARNet and DragonNet that learn a
shared representation with outcome and propensity heads and add a targeted
correction [7,4]. Policy learning from observational data [8,9] then turns such
an estimate into a decision rule. All of these methods aim at recovering τ (x)
accurately, which presupposes identifiability; when an unobserved confounder is
present, they all learn the same biased τ̃ = τ + B and offer no mechanism to
correct its sign. They are therefore not the right comparison for our question,
namely decision stability under hidden confounding, but variants of the naive
estimator we set out to fix.
4       R. Verronneau et al.

Low overlap and decision-making. Limited overlap is a classic difficulty [3]: in
these regions one treatment arm is rarely observed given X, inverse-propensity
weights blow up, and outcome models extrapolate. Balancing methods such
as MMD-based representation learning or matching rely on sufficient common
support between treated and control groups [10,11,12,13,14]. Under weak overlap,
they can only extrapolate or discard the low-propensity states that are central
to our decision problem. A recent line of work argues that CATE accuracy and
decision quality are distinct objectives: a policy only depends on the sign of the
effect near the decision boundary, whereas standard CATE losses also spend
capacity on regions where additional precision does not change the action [15,16].
We follow this view and target decision stability rather than exact recovery of
τ (x).

Decision support in football. Recent football analytics has moved from valuing
observed actions toward recommending alternative decisions. Rahimian et al. [17]
use tracking data and deep reinforcement learning to compare a team’s observed
behavior with an optimized policy over ball destinations. Their question is close
in spirit to ours: given a game state, which action would have improved the team’s
expected outcome? Van Roy et al. [18] propose a broader Markov framework for
learning and reasoning about team strategies from event data; one of their use
cases analyzes counterfactual changes to long-distance shot policies, including
whether to shoot immediately or move the ball to seek a better chance. Our
work shares this decision-support motivation, but differs in its causal formulation:
we isolate the shoot/don’t-shoot decision and study policy learning under low
overlap and hidden confounding.

Behavior regularization and football analytics. In offline reinforcement learning,
the learned policy is often pulled toward the behavior policy to curb extrapolation
error [19,20]; our regularizer shares this intuition but applies it to the sign of a
treatment-effect score rather than to action values. On the football side, xG and
possession-value models [21,22,1,2] are widely used to describe and value play,
but they are predictive rather than causal estimators of the shooting decision.
We encode game states as graphs with a graph neural network [23,24,25].


4     Method
4.1   Graph representation of the game state
Each decision is a game frame with 22 players and the ball, represented as a
graph G = (V, E) whose nodes are the players. Each player carries 23 attributes
(position, velocity, acceleration, distance and angle to goal, distance to the nearest
defender, defenders in the shooting cone, team and role flags, ball-carrier and
shooting-cone indicators), with sin / cos encoding for angles. Edges encode three
relations (within-team, carrier-to-everyone, and the k = 3 nearest opponents),
each with a normalized distance, a direction, and a type. To capture dynamics,
an observation is a sequence of three consecutive frames [gt−2 , gt−1 , gt ], where t
                  Should They Shoot? Behavioral-regularized causal learning       5

indexes the decision frame and gt−1 , gt−2 are the two preceding frames. A graph
encoder is a natural fit: players have no canonical ordering (the representation
must be permutation-invariant) and what drives a shot (defender pressure,
support, lanes to goal) is relational rather than a fixed-length vector.
    The shared encoder Φθ applies two GINEConv layers [24,23] with sum aggre-
gation, which preserves neighborhood counts (nearby opponents, defenders in the
cone). A four-part readout (ball carrier, attacker mean, defender mean, global
mean) and a temporal concatenation give a permutation-invariant representation
Φθ (x) ∈ Rd . Three MLP heads (h0 , h1 for outcomes, g for propensity) then
compute, with σ the sigmoid,
                                               
                        µ̂t (x) = σ ht (Φθ (x)) , t ∈ {0, 1};
                                              
                          ê(x) = σ g(Φθ (x)) ;
                        τ̂ (x) = µ̂1 (x) − µ̂0 (x).

The action T is never an input to Φθ , only a label.
    DragonNet [4] adds a targeted regularization inspired by TMLE [26]. Under
standard causal assumptions, this update is motivated by doubly robust estima-
tion. Since we do not assume ignorability, we use it here as a regularized learning
objective rather than as a guarantee of consistent causal estimation.

4.2   Behavioral regularization
Let the observed sign variable be S := 2T − 1 ∈ {−1, +1} (+1 if shot, −1
otherwise), and ϕβ (u) := log(1 + e−βu ) for a temperature β > 0. The Drag-
onNet base loss combines the factual outcome, the propensity, and the targeted
regularization:
                h           2                                        2 i
  Lbase (θ) := E Y − µ̂T (X) + λprop BCE T, ê(X) + λtreg Y − µ̂ϵT (X) .
                                                 


Here BCE denotes the binary cross-entropy of the propensity head and the last
term is the targeted (TMLE) regularization on the perturbed outcome µ̂ϵT [26].
The behavioral term and the full objective are

  Lbehav (θ) := E ϕβ S τ̂ θ (X) ,
                              
                                   Lλ (θ) := Lbase (θ) + λ Lbehav (θ), λ ≥ 0. (1)

The loss penalizes disagreements between the observed action and the sign of
the estimated CATE; it vanishes when sign(S) = sign(τ̂ ). At the sample level, it
uses only T , never the true e(x).
     To understand what the behavioral term optimizes at the population level,
note that for a fixed score v at state x, the expected loss is ℓbehav (v | x) =
e(x)ϕβ (v) + (1 − e(x))ϕβ (−v), which penalizes v > 0 with weight 1 − e(x) and
v < 0 with weight e(x). This function is strictly convex and has a unique minimizer
v ⋆ (x) = β1 logit(e(x)), whose sign agrees with e(x) − 12 (see Appendix 7). This is
precisely the correction the model needs: in low-overlap regions where e(x) ≈ 0,
the naive causal estimator tends to assign τ̃ˆ(x) > 0 due to the selection bias
6         R. Verronneau et al.

B(x) > 0, recommending shooting almost everywhere. The minimizer v ⋆ (x) is
strongly negative there, so the regularizer pushes τ̃ˆ(x) toward negative values,
counteracting the bias. Conversely, where e(x) > 1/2 it reinforces shooting.
The correction is achieved using only the observed actions T , without requiring
knowledge of τ (x) or e(x). On its own, the regularizer pushes the score toward
the sign of e(x) − 12 : the threshold 12 is not imposed at the sample level, it emerges
from the population average over the random action T | X. Under low overlap,
where causal supervision is weak or noisy, it injects a directional signal coming
from behavior: λ=0 gives the unregularized causal model, too large a λ drifts
toward imitating behavior, and an intermediate λ stabilizes the policy while
keeping the causal supervision. This is a deliberate bias–variance trade-off, to be
selected empirically in a decision-focused way.


5      Controlled validation on simulated data
On real data, τ (x) is unknown. We therefore build a data-generating process
(DGP) where the true CATE is known and which reproduces the confounding
structure of football: an unobserved variable U raises both the propensity to
shoot and the probability of scoring, so that B(x) > 0 in low-overlap regions.
    The covariates X ∈ R5 are drawn from a mixture 0.75 N (0, I5 )+0.25 N (µb , I5 )
with µb = (2, 1.5, 1, 0.5, 0)⊤ (n=8000). The confounder U ∼ Exp(1) − 1 (zero
mean, right-skewed) is independent of X and unobserved at estimation time. The
propensity is T | X=x, U =u ∼ Bern(σ(f (x)/α + γu)), γ=1, with

    f (x) = −1.8+0.3 x1 +0.2 x2 −0.15 x3 +0.5 x1 x2 +0.3 |x3 −x4 |−0.4 (x2 −1)+ , (2)

and the overlap parameter α ∈ {0.10, . . . , 1.00} rescales f : smaller α concentrates
e(x, u) near 0 and 1. The potential outcomes are Y (t) ∼ Bern(σ(ℓt + ε)), ε ∼
N (0, 1.5), with ℓ0 =y0 (x), ℓ1 =y0 (x) + τX (x) + δU , δ=2.5, and

y0 (x) = 0.4 x1 +0.25 sin(2x2 )+0.15 x4 −3.9,      τX (x) = 2 tanh(x1 −0.3)+x2 −4.5.

The confounder enters Y (1) but not Y (0): a high U simultaneously makes shooting
more likely (via the propensity) and more successful (via ℓ1 ). The true effect
τ (x) = EU [σ(y0 + τX + δU )] − σ(y0 ) is computed by Monte Carlo (104 draws);
the expectation cannot be taken inside σ (Jensen’s inequality). In low-overlap
regions (e<0.1), the selection bias is B(x) ≈ +1.94 while τ (x) ≈ −0.01: the
observational difference τ̃ = τ + B is positive where the true effect is negative,
which is the exact source of the ’always’ shoot failure. The DGP is designed
so that the proposed regularization is tested in this regime: when B(x)>0 and
overlap is low, it should correct the sign of τ̃ˆ, and this is what the simulation
verifies.

Mechanism. In a low-e(x) region, observing T =1 requires a high U , so E[U |
T =1, X] > 0; the term δU then positively biases the observed µ1 . Outcome
models learn τ̃ (x) = τ (x) + B(x) with B(x) > 0 concentrated at low e: the
                                               Should They Shoot? Behavioral-regularized causal learning                                                                                            7


                           1.0                                       S-learner                                    0.6                                                           80
                                                                     T-learner
                                                                     DragonNet
policy regret (% points)




                                                                                       policy regret (% points)
                           0.8                                                                                    0.5




                                                                                                                                                                                 oracle agreement (%)
                                                                     DragonNet+Behav
                                                                                                                                                                                70
                           0.6                                                                                    0.4
                                                                                                                                                                                60
                                                                                                                  0.3
                           0.4
                                                                                                                  0.2                                                           50
                           0.2
                                                                                                                  0.1
                                                                                                                                                                                40
                                   0.2   0.3   0.4       0.5   0.6      0.7     0.8                                      0.0   0.005   0.01   0.02   0.05     0.1   0.2   0.4
                                                     overlap                                                                              behavioral weight

                                     (a) regret vs overlap                                                              (b) ablation of λ (overlap=0.2)

Fig. 2. Simulation (true CATE known). (a) Policy regret vs overlap (mean ± σ):
DragonNet+Behav dominates, and the gap grows as overlap drops. (b) Ablation of λ:
U-shaped regret (green) and oracle agreement (purple); an intermediate λ minimizes
regret, while λ=0 falls back to “always shoot”.
apparent CATE turns positive where the true one is negative, which is the exact
cause of the “always shoot” policy. The gradient of (1) on τ̂ is −βs σ(−βsτ̂ ): at
low e (s < 0 on average) it pushes τ̂ down (a correction), at mid e it switches
off (s ≈ 0), and at high e it reinforces τ̂ > 0. The sign-error rate in the e < 0.1
region thus drops from 87% (DragonNet) to 63% (DragonNet+Behav), while the
true fraction with τ > 0 there is only 5%.

Results. Varying the overlap parameter (12 repetitions), we compare the S-
learner (a single outcome model with T as a feature), T-learner (separate models
µ0 and µ1 per arm), DragonNet, and DragonNet+Behav. Fig. 2a shows that
DragonNet+Behav reaches the lowest policy regret R(π) = V (π ⋆ ) − V (π) at every
overlap level (e.g. 0.19 pp at overlap=0.15, against 0.39 for DragonNet and
0.85 for the T-learner), with a growing advantage as overlap shrinks, confirming
that the correction acts exactly where the selection bias is largest. The CATE
RMSE is also the lowest, with no extra hyperparameter. This experiment shows
that the mechanism is not football-specific: it applies to any regime with an
unobserved confounder and low overlap. At fixed overlap (overlap=0.2, Fig. 2b),
the regret follows a clear U-shape: λ=0 (DragonNet) shoots in 99% of states
(regret 0.46 pp), an intermediate λ (≈ 0.01–0.02) minimizes regret (0.13 pp, oracle
agreement ≈ 80%, shot rate ≈ 30%), and too large a λ slowly drifts toward
imitating behavior.


6                                Application on real data
Data and protocol. The model is trained and validated (hyperparameters) on
several leagues (Jupiler Pro League, Ligue 1, Bundesliga, La Liga, Championship,
and Premier League) using synchronized event and tracking data from the 2024–
2025 season and the first half of 2025–2026. The data come from Footovision
(https://www.footovision.com/). We test on the same leagues, on matches played
between the 2025 mid-season break and early April 2026. Each instance is a
decision in the finishing zone (a fixed rectangle where about 99% of shots occur),
8       R. Verronneau et al.

with the graph state X (Sec. 4.1), the action T (shot vs. no shot), and Y = 1 if a
goal is scored within 12 s. The holdout set has n = 22,507 decisions, a player shot
rate of 31.4%, and a goal rate of 6.2%. We compare four variants that share the
same architecture: TARNet (λprop =λtreg =λ=0), DragonNet, Behav only (λ>0
without propensity/targeting), and DragonNet+Behav (λ=0.08, β=10, from
cross-validation) ; the holdout set was used only once for final evaluation.

Implementation details. The shared encoder stacks two GINEConv layers (hidden
dimension 64), a four-part readout, and a three-graph window; the three heads
are MLPs (128 units), about 80k parameters in total. Training: RAdam (η=10−3 ,
weight decay 10−3 ), batch 512, up to 70 epochs with early stopping (patience
15) on the validation AUC; the train/validation split is done by match to avoid
leakage. In the simulation, the encoder is an MLP (2×64) and the meta-learners
are gradient-boosted forests. The code and evaluation scripts are available online.4

Metrics. We separate factual quality from decision quality. Factual quality
is measured by AUC and Brier score of the outcome and propensity heads.
Decision quality is measured by: (i) the recommended shot rate P(π̂=1), compared
to the players’ 31.4%; (ii) agreement with the observed action; (iii) missed
chances (τ̂ >0, T =0) and ill-advised shots (τ̂ <0, T =1). We also report the doubly
robust (DR) and inverse-propensity-weighting (IPS) off-policy estimators [27]
as secondary references; both approximate the expected outcome of a policy
from observational data, without access to counterfactuals. The DR estimator
combines an outcome model with an inverse-propensity correction:

             V̂ DR (π) = n1         µ̂π (Xi ) + 1{TP(T
                                                    i =π(Xi )}
                              P                                              
                               i                       i |Xi )
                                                               Yi − µ̂Ti (Xi ) ,   (3)

where µ̂π (x)=π µ̂1 (x)+(1−π)µ̂0 (x) and P(T | X) is estimated by the propensity
head ê (clipped to [0.01, 0.99]); IPS is obtained by dropping the regression term
µ̂. However, under low overlap these estimators are unreliable as a selection
criterion: in low-propensity regions (e(x) ≈ 0), shots are rare and µ̂1 is inflated
by B(x) (Sec. 5), so policies that shoot more receive disproportionately large
weights and are over-rewarded. Furthermore, without conditional ignorability,
DR and IPS do not identify the causal policy value even asymptotically. We
therefore report them for reference only.

The factual / decision trade-off. Tab. 1 sums up the central result. DragonNet
reaches the best factual quality (AUCY 0.804, Brier 0.0483) but a pathological
policy: it recommends shooting 81.8% of the time, with only 28.9% agreement
with the players. Conversely, Behav only gives a reasonable policy (shot 44.4%,
agreement 67.7%) but degrades the factual side (AUCY 0.771, no calibrated
propensity head). DragonNet+Behav is the only variant, among those we
consider, that gets both: factual quality nearly identical to DragonNet (AUCY
0.802, Brier 0.0488; 95% CI [0.790, 0.814] overlapping DragonNet’s [0.792, 0.817],
4
    https://github.com/remfootovision/ShouldTheyShoot
                                                                             Should They Shoot? Behavioral-regularized causal learning                                                            9



Decision quality (agreement with players, %)
                                                                                   DragonNet+Behav
                                               70               Behav only                                                             0.08
                                                                                        best trade-off
                                               60                                                                                      0.06




                                                                                                                    mean (x) per bin
                                                                                                                                       0.04
                                               50
                                                                                                                                       0.02
                                                                                                                                                                                TARNet
                                               40                                                                                      0.00                                     DragonNet
                                                                                                                                                                                DragonNet+Behav
                                                                                                                                                                                Behav only
                                               30        TARNet                                                                               0.0    0.2        0.4       0.6        0.8
                                                                                                      better
                                                                                               DragonNet                                                estimated propensity e(x)
                                                0.76     0.77         0.78       0.79        0.80         0.81
                                                                   Factual quality (AUCY)
                                                                                                                               (b) observational score vs propensity
                                                    (a) factual vs decision quality

Fig. 3. (a) Factual quality (AUCY ) vs decision quality (agreement with the players)
on the holdout, one point per model (numbers from Tab. 1): DragonNet sits bottom-
right (good factual, poor decision), Behav only top-left, and only DragonNet+Behav
(star) reaches the top-right corner. (b) Mean estimated observational treatment-effect
score per propensity bin ê(x): behavioral regularization (green) brings τ̂ back to a
monotone dependence on ê and reduces the positive scores in the low-e region (where
TARNet/DragonNet remain positive).

Table 1. Factual and decision quality on the holdout (n=22,507). Player shot rate:
31.4%. Factual metrics ± bootstrap standard error (1000 resamples). Missed chances:
τ̂ >0 but T =0; ill-advised shots: τ̂ <0 but T =1; lift = E[Y | πmod ] − E[Y | πplayer ],
estimated by substituting µ̂ for unobserved outcomes. DragonNet+Behav combines
DragonNet’s factual quality with a realistic policy.

                         Model                                                 AUCY ↑               BrierY ↓     AUCe ↑ shot % agree %↑ missed % ill-adv. %                                lift
                         TARNet                                               0.766 ±.007      0.0508 ±.0013       –                      88.6      32.3       62.5           5.2       +0.019
                         DragonNet                                            0.804 ±.007      0.0483 ±.0012     0.902                    81.8      28.9       60.7          10.4       +0.036
                         Behav only                                           0.771 ±.007      0.0501 ±.0012       –                      44.4      67.7       22.6           9.7       +0.008
                         DragonNet+Behav                                      0.802 ±.006      0.0488 ±.0012     0.904                    39.4      70.3       18.9          10.8       +0.008


a non-significant gap) and a realistic policy (shot 39.4%, close to the players’
31.4%; agreement 70.3%). This is exactly the best trade-off: the other models
have only one of the two properties. Tab. 1 also confirms the large drop in missed
chances (62.5% → 18.9% between TARNet and DragonNet+Behav) without a
blow-up in ill-advised shots, and Fig. 3b shows that behavioral regularization
brings the τ̂ profile back to a monotone dependence on ê(x). Fig. 3a summarizes
the trade-off in a single view: among the variants we consider, DragonNet+Behav
is the only one in the top-right corner, combining high factual quality and a
decision policy close to the players. We note that the model lift (Tab. 1) is not a
reliable criterion here: it is computed by substituting µ̂ for unobserved outcomes,
precisely in the low-propensity region where µ̂1 is inflated by B(x) (Sec. 5). A
policy that shoots more there will appear to gain lift by construction, not because
shooting is genuinely better.

Off-policy evaluation under low overlap. Tab. 2 shows a limitation of off-policy
evaluation itself under low overlap: DR and IPS favor “always shoot” (DR 0.084)
10      R. Verronneau et al.

Table 2. Off-policy evaluation (DR, IPS; 95% bootstrap CIs). Under low overlap, these
estimators over-reward “always shoot”: they should not be the sole selection criterion.

     Policy                 shot rate         DR value              IPS value
     DragonNet+Behav           0.39      0.076 [0.061, 0.091]   0.070 [0.054, 0.086]
     DragonNet (λ=0)           0.82      0.084 [0.069, 0.099]   0.074 [0.061, 0.089]
     Always shoot              1.00      0.084 [0.074, 0.096]   0.074 [0.064, 0.086]
     Never shoot               0.00      0.051 [0.046, 0.056]   0.055 [0.048, 0.062]

over DragonNet+Behav (0.076), because shots in low-propensity states (e(x) ≈ 0)
receive disproportionately large inverse-propensity weights and µ̂1 is inflated
there by B(x), so policies that shoot more are over-rewarded. Tab. 2 documents
this limitation of OPE in our setting, not a ranking of policy quality. This is one
more reason to use a decision-focused selection (realistic shot rate, agreement,
factual calibration) rather than a biased OPE estimator, in line with work that
separates estimation from decision-making [15,16].


Behavioral consistency. The Spearman correlation between ê(x) and τ̂ (x) is 0.70
(p < 10−3 ): players shoot more where the estimated observational treatment-
effect score is higher, confirming that the behavioral relationship generalizes to
unseen matches. This is consistent with the assumption underlying (1) and with
the description of the problem in Sec. 2: expert players carry weak but useful
information about the sign of the treatment effect, and this positive correlation
is exactly the signal that behavioral regularization exploits.




Fig. 4. Decision-support application. Left: the context frame; right: the decision frame
(carrier as a star, attackers/defenders, graph edges). Top: µ̂1 (outcome score if shot),
µ̂0 (outcome score if possession continues), shot probability ê, and decision score
τ̂ = µ̂1 − µ̂0 with the recommendation. Ousmane Dembélé’s goal against Bayern Munich
in the second leg of the 2026 Champions League semifinal. Recommendation: shoot. xG:
53%, NonShotXg: 35%.
                  Should They Shoot? Behavioral-regularized causal learning       11

Interactive application. The model is served in an interactive application (Fig. 4)
that, for each decision, shows both model-implied outcome scores, the shot
probability, and the decision score τ̂ = µ̂1 − µ̂0 with a shoot/don’t-shoot recom-
mendation. It makes the decision transparent: it separates states where shooting
adds goal probability from those where keeping the ball is better, where xG alone
stays silent. Fig. 4 illustrates the tool on Ousmane Dembélé’s chance against
Bayern Munich in the 2026 Champions League semifinal: the model estimates
µ̂1 =53% and µ̂0 =35% and recommends shooting (τ̂ = + 0.18). Because condi-
tional ignorability is not assumed, µ̂1 and µ̂0 are observational model outputs,
not identified counterfactual probabilities.


7    Discussion and conclusion

We presented a behavioral-regularized causal-inference method for the shooting
decision in football, where the observed expert action serves as a directional signal
to stabilize the sign of a treatment-effect score under low overlap. The method
targets decision-focused stability, not the exact calibration of τ (x): it introduces
a deliberate bias (too large a λ makes the score behavior-dependent), so model
selection must be empirical and policy-focused. Its practical value is that policy
learning often fails not because the base estimator is wrong, but because it is
unstable where an action is rarely observed; behavioral regularization targets
exactly this regime. The output is simple to deploy and easy for an analyst to
read, and supports derived player metrics and rankings.
    The mechanism is not football-specific. Early prison release is a canonical
analogue: judges release sooner the inmates with good behavior, who already
have a lower propensity to reoffend, which confounds the inmate’s profile with the
effect of release. Under low overlap, the few low-release-probability inmates who
are nonetheless released form an atypical group whose unobserved traits inflate
the apparent effect, exactly the bias B(x) of Sec. 5; behavioral regularization
stabilizes the decision rule without claiming to identify the exact causal effect.
    The code reproduces Fig. 2; the simulation is fully self-contained, tracking and
event data come from Footovision under license, and all nuisances are estimated
by cross-validation. One limitation deserves mention: the behavioral assumption
that expert actions carry useful information about the sign of the treatment
effect is plausible but untestable from observational data alone; if the sign of
B(x) were reversed in some regions, the regularizer would reinforce rather than
correct the bias. Future work includes extending the approach to other decisions
(passing, dribbling), off-policy evaluation robust to low overlap, and empirical
tests of the sign of B(x) using data closer to randomization.

Acknowledgements M.O. was partially funded by ANID BECAS/DOCTORADO
NACIONAL 21252789
12      R. Verronneau et al.

References
 1. Decroos, T., Bransen, L., Van Haaren, J., Davis, J.: Actions speak louder than
    goals: valuing player actions in soccer. In: KDD (2019)
 2. Fernández, J., Bornn, L., Cervone, D.: A framework for the fine-grained evaluation
    of the instantaneous expected value of soccer possessions. Mach. Learn. 110(6),
    1389–1427 (2021)
 3. Crump, R.K., Hotz, V.J., Imbens, G.W., Mitnik, O.A.: Dealing with limited overlap
    in estimation of average treatment effects. Biometrika 96(1), 187–199 (2009)
 4. Shi, C., Blei, D.M., Veitch, V.: Adapting neural networks for the estimation of
    treatment effects. In: NeurIPS (2019)
 5. Rubin, D.B.: Estimating causal effects of treatments in randomized and nonran-
    domized studies. J. Educ. Psychol. 66(5), 688–701 (1974)
 6. Rosenbaum, P.R., Rubin, D.B.: The central role of the propensity score in observa-
    tional studies for causal effects. Biometrika 70(1), 41–55 (1983)
 7. Shalit, U., Johansson, F.D., Sontag, D.: Estimating individual treatment effect:
    generalization bounds and algorithms. In: ICML (2017)
 8. Athey, S., Wager, S.: Policy learning with observational data. Econometrica 89(1),
    133–161 (2021)
 9. Zhao, Y., Zeng, D., Rush, A.J., Kosorok, M.R.: Estimating individualized treatment
    rules using outcome weighted learning. JASA 107(499), 1106–1118 (2012)
10. Gretton, A., Borgwardt, K.M., Rasch, M.J., Schölkopf, B., Smola, A.: A kernel
    two-sample test. J. Mach. Learn. Res. 13(25), 723–773 (2012)
11. Johansson, F.D., Shalit, U., Sontag, D.: Learning representations for counterfactual
    inference. In: ICML, PMLR 48, 3020–3029 (2016)
12. Abadie, A., Imbens, G.W.: Large sample properties of matching estimators for
    average treatment effects. Econometrica 74(1), 235–267 (2006)
13. Stuart, E.A.: Matching methods for causal inference: A review and a look forward.
    Statist. Sci. 25(1), 1–21 (2010)
14. Ho, D.E., Imai, K., King, G., Stuart, E.A.: Matching as nonparametric preprocessing
    for reducing model dependence in parametric causal inference. Political Analysis
    15(3), 199–236 (2007)
15. Frauen, D., et al.: Treatment effect estimation for optimal decision-making.
    arXiv:2505.13092 (2025)
16. Sverdrup, E., et al.: Policy-aligned estimation of conditional average treatment
    effects. arXiv:2512.13400 (2025)
17. Rahimian, P., Van Haaren, J., Abzhanova, T., Toka, L.: Beyond action valuation:
    A deep reinforcement learning framework for optimizing player decisions in soccer.
    In: MIT Sloan Sports Analytics Conference (2022)
18. Van Roy, M., Robberechts, P., Yang, W.-C., De Raedt, L., Davis, J.: A Markov
    framework for learning and reasoning about strategies in professional soccer. J.
    Artif. Intell. Res. 77, 517–562 (2023)
19. Fujimoto, S., Meger, D., Precup, D.: Off-policy deep reinforcement learning without
    exploration. In: ICML (2019)
20. Kumar, A., Zhou, A., Tucker, G., Levine, S.: Conservative Q-learning for offline
    reinforcement learning. In: NeurIPS (2020)
21. Anzer, G., Bauer, P.: A goal scoring probability model for shots based on synchro-
    nized positional and event data in professional football. Front. Sports Act. Living
    3, 624475 (2021)
                  Should They Shoot? Behavioral-regularized causal learning        13

22. Fernández, J., Bornn, L., Cervone, D.: Decomposing the immeasurable sport: a
    deep learning expected possession value framework for soccer. In: MIT Sloan Sports
    Analytics Conf. (2019)
23. Xu, K., Hu, W., Leskovec, J., Jegelka, S.: How powerful are graph neural networks?
    In: ICLR (2019)
24. Hu, W., et al.: Strategies for pre-training graph neural networks. In: ICLR (2020)
25. Fey, M., Lenssen, J.E.: Fast graph representation learning with PyTorch Geometric.
    In: ICLR Workshop on Representation Learning on Graphs and Manifolds (2019)
26. van der Laan, M.J., Rubin, D.: Targeted maximum likelihood learning. Int. J.
    Biostat. 2(1) (2006)
27. Dudík, M., Langford, J., Li, L.: Doubly robust policy evaluation and learning. In:
    ICML (2011)


Appendix
Proposition 1 (Pointwise minimizer). For x with e(x) ∈ (0, 1) and β > 0,
the function v 7→ ℓbehav (v | x) = e(x)ϕβ (v) + (1 − e(x))ϕβ (−v) is strictly convex
                                                                e(x)
and has the unique minimizer v ⋆ (x) = β1 logit(e(x)) = β1 log 1−e(x) .

Proof. The second derivative of ϕβ is

                                    β 2 e−βu
                     ϕ′′β (u) =                > 0 for all u ∈ R,
                                  (1 + e−βu )2

so ϕβ is strictly convex. Since ℓbehav (· | x) is a positive linear combination of
strictly convex functions, it is strictly convex and therefore has a unique minimizer.
Taking the derivative with respect to v:
             ∂
                ℓbehav (v | x) = −β e(x) σ(−βv) + β (1 − e(x)) σ(βv),
             ∂v
where σ(u) = 1/(1 + e−u ) is the sigmoid. Setting this to zero and using σ(−βv) =
1 − σ(βv):

                             e(x) σ(−βv) = (1 − e(x)) σ(βv)
                        e(x) (1 − σ(βv)) = (1 − e(x)) σ(βv)
                                       e(x) = σ(βv).

   Applying σ −1 to both sides:

                                  1              1      e(x)
                     v ⋆ (x) =      logit(e(x)) = log          .
                                  β              β    1 − e(x)
Since ℓbehav (· | x) is strictly convex, this critical point is the unique global
minimizer.
