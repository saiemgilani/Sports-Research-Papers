<!-- source: library/preprints/arXiv/2026/2026 - When should one stop the most exciting game Sequential Inference for win-martingales - Campbell et al.pdf -->
<!-- item: https://arxiv.org/abs/2608.12291 -->
<!-- authors: Steven Campbell, Karl Kristian Engelund -->
<!-- machine conversion from the stored PDF via pdftotext, 2026-12-27; equations, tables and figures are NOT preserved - consult the PDF for those -->

# When should one stop the most exciting game? Sequential Inference for win-martingales

                                                      WHEN SHOULD ONE STOP THE MOST EXCITING GAME?
                                                                       SEQUENTIAL INFERENCE FOR WIN-MARTINGALES



                                                                    STEVEN CAMPBELLa AND KARL KRISTIAN ENGELUNDb


                                                   Abstract. Prediction markets have become a prominent way of aggregating beliefs about binary
                                                   future events, and their price processes are often interpreted as evolving win probabilities, or “win-
                                                   martingales.” Motivated by this perspective and recent work on Aldous’ “most exciting game,” we
                                                   study when a decision maker should stop observing a win-martingale and make a decision about
                                                   the outcome. In particular, we allow the true outcome to be revealed at a fixed finite horizon, as
                                                   in a sports game or election. Under a general terminal loss and running cost, we reduce the Bayes
                                                   risk to an optimal stopping problem for the win probability process. When the win-martingale is a
                                                   diffusion and its volatility separates into a deterministic time factor and a state-dependent factor, a
                                                   deterministic time change transforms the problem into one for a time-homogeneous diffusion with
arXiv:2608.12291v1 [math.PR] 12 Aug 2026




                                                   a generally time-inhomogeneous running cost.
                                                       Under explicit structural assumptions, we obtain a complete free-boundary characterization of
                                                   the solution to the stopping problem in both finite and infinite horizons without discounting. We
                                                   prove smooth-fit and C 1 regularity of the value function, C 1 regularity of the optimal stopping
                                                   boundaries before the horizon, and derive a nonlinear integral equation that characterizes the
                                                   boundaries uniquely. Taken together, these results yield a common decision-theoretic framework
                                                   and solution theory for a broad class of posterior dynamics that includes the Aldous, Bass, and
                                                   binary sequential-inference martingales as special cases. Our analysis requires no temporal mono-
                                                   tonicity of the running cost and therefore accommodates highly nonmonotone stopping boundaries.
                                                   In particular, we exhibit an example in which the optimal boundary has no limit as the calendar-
                                                   time horizon is approached.

                                           Keywords: sequential inference; win-martingales; prediction markets; optimal stopping; free-boundary prob-
                                           lems; nonlinear integral equations
                                           AMS 2020 Subject Classification: 60G40, 62L15, 62L10, 60G35, 35R35

                                                                                           1. Introduction
                                              Many high-stakes decisions reduce to a single question: when should one stop observing and
                                           commit to an action? Examples range from calling a default, distinguishing noise from informed
                                           trading, halting an A/B test, and closing a position, to any setting in which information arrives
                                           sequentially and delaying a decision is costly. In each case the decision maker must balance the
                                           value of additional information against the cost of waiting.
                                              This paper studies this question in a binary setting. There is an unknown outcome, denoted by
                                           θ ∈ {0, 1}, and the decision maker observes information over time. The natural state variable is the
                                           posterior probability that the outcome equals one. Since this posterior is a conditional expectation,
                                           it evolves as a bounded martingale taking values in the unit interval. We refer to such processes as
                                           posterior win-martingales.
                                              A useful motivation comes from prediction markets. In a prediction market for a binary event,
                                           the quoted price changes as information arrives. Abstracting from market frictions, strategic effects,
                                           and risk premia, one may, as argued by Wolfers and Zitzewitz [33], view this price process as a
                                             a
                                              Dept. of Statistics, Columbia University, New York, NY, USA.
                                             b
                                              Dept. of Mathematical Sciences, University of Copenhagen, Copenhagen, Denmark.
                                             E-mail address: kken@math.ku.dk.
                                             Date: August 13, 2026.
                                             SC gratefully acknowledges support from an NSERC Postdoctoral Fellowship (PDF-599675-2025) and a Columbia
                                           University CDFT Research Grant.
                                                                                                     1

2                       WHEN SHOULD ONE STOP THE MOST EXCITING GAME?


dynamically updated belief about the terminal outcome. This perspective separates two questions.
First, how should one model the dynamics of an evolving win probability in a way that captures
persistent uncertainty? Second, once such a martingale has been chosen, when should a decision
maker stop observing it and act?
   The first question is closely connected to Aldous’ problem of finding the “most exciting game” [1].
In Aldous’ formulation, one observes a game with a binary terminal outcome, and its excitement
is encoded by the evolution of the win probability. A game is exciting when this probability
continues to fluctuate and does not quickly settle near zero or one. Recent work on specific distances
between continuous-time martingales has given this idea a precise variational formulation. Specific
relative entropy, introduced by Gantert in [16], and more recent Wasserstein-type variants provide
ways of comparing continuous-time martingales even when their path laws are mutually singular;
see, for example, [3, 4, 6, 20]. Within this framework, variational problems over martingale laws
select canonical win-martingales, including the Aldous martingale, Bass-type martingales, and the
classical binary sequential-inference posterior.
   This paper addresses the second question. We take posterior win-martingales as models for
evolving beliefs and study the decision-theoretic problem of when to declare a winner, subject to a
running cost and a terminal loss associated with the declaration. For fixed running cost, terminal
loss, and initial belief, the value function is the minimal Bayes risk and gives a decision-theoretic
measure of how costly the game is to call optimally. The difference between the loss from stopping
immediately and the optimal value measures the benefit of continued observation. In this sense, it
provides a decision-dependent way to compare how difficult different posterior win-martingales are
to call, and can be viewed as a complementary decision-theoretic notion of “excitement.”
   The classical version of this problem appears in Bayesian sequential testing [32]. There, a decision
maker observes a signal about an unknown binary state and chooses when to stop and make a
terminal decision; see also [9, 15, 17, 18, 19]. In the Gaussian case, the posterior probability
process is a sufficient statistic for the optimal decision rule, and the associated stopping problem
has been studied extensively. Our motivation leads us to take a different approach: we take the win-
martingale as given and allow for general running costs and terminal penalties arising from different
terminal decision rules. The problem of embedding a given win-martingale as the Bayesian posterior
of an explicit sequential experiment is studied in our companion work [8]. A related Bernoulli–Doob
representation of bounded martingale diffusions is developed in [7]. The class of win-martingales we
study naturally accommodates sequential decision problems in which the posterior reveals the true
binary state at a prescribed finite horizon, as in a sports game or election. A specific model with
this feature was studied by Lisovskii [26], who considered Bayesian sequential testing between two
possible pinning points of a Brownian bridge. To the best of our knowledge, our analysis provides
the first general free-boundary and regularity theory for Bayesian sequential decision problems in
which the true state is revealed at a fixed finite time.
   We focus on developing the theory for posterior win-martingales whose volatility separates into a
product of deterministic time and state-dependent factors. The deterministic time factor describes
the rate at which information arrives, and the state-dependent factor describes how the posterior
fluctuates at a given belief level. This covers the canonical examples arising from the “most exciting
game” and martingale-distance literature, while remaining broad enough to cover more general
posterior dynamics.
   The decision problem is solved by first reducing it to an associated optimal stopping problem
for the win-martingale. A deterministic time change then removes the time-dependent factor from
the posterior dynamics and transfers it to the running cost. The original calendar-time cost is
thereby converted into an “operational time” cost for observing a time-homogeneous martingale.
Consequently, even monotone costs in the original time scale can lead to nonmonotone transformed
costs and highly nonmonotone optimal stopping boundaries.

                        WHEN SHOULD ONE STOP THE MOST EXCITING GAME?                                 3


   The optimal rule is characterized by a free boundary. While the posterior remains sufficiently
uncertain, the decision maker continues observing. Once the posterior becomes sufficiently close
to certainty, stopping and making the terminal declaration becomes optimal. We study three set-
tings. In the homogeneous infinite-horizon problem, the transformed running cost is constant and
the continuation region is an interval with two constant boundaries. We then analyze the time-
inhomogeneous problem on finite and infinite horizons without introducing discounting. Under
smoothness, symmetry, and shape assumptions on the problem inputs, the time slices of the con-
tinuation region are intervals of the form (1 − bT (t), bT (t)) for a free boundary bT . We prove that
the value function is C 1 globally and C 1,2 away from the boundary. We also prove that bT is C 1
before the terminal horizon and derive a nonlinear integral equation that characterizes it uniquely.
   The time-inhomogeneous analysis does not assume that the running cost is monotone. This allows
for shrinking, expanding, and nonmonotone continuation regions. It also permits the treatment of
an oscillatory example in which the calendar-time boundary has no limit as the terminal time is
reached. The finite-horizon regularity analysis builds on the probabilistic methods of De Angelis
and Stabile [12] and De Angelis and Peskir [11]. After establishing local Lipschitz regularity and
smooth fit in the present two-sided boundary setting, we verify the conditions of De Angelis and
Lamberton [10] to lift the boundary regularity to C 1 . Estimates formed uniformly in the horizon
then allow us to pass to the infinite-horizon problem. We also obtain probabilistic representations
of the derivatives. For the temporal derivative on finite horizons, we use a technique similar to that
of Jaillet, Lamberton, and Lapeyre [22].
   The contributions of this paper are threefold. First, it places a large class of win-martingales,
including those selected by recent martingale-distance problems, into a common sequential decision
framework. For fixed running and terminal costs, this provides a decision-theoretic comparison of
how difficult the corresponding games are to call. Second, it builds on modern regularity theory to
develop a free-boundary theory for two-sided optimal stopping problems with nonmonotone time-
inhomogeneous running costs. The analysis covers finite and infinite horizons without discounting
and yields both boundary regularity and a unique nonlinear integral-equation characterization.
Third, we extend related results in Bayesian sequential testing. Relative to Ekström and Vaice-
navicius [14], we allow a broader class of smooth terminal decision costs, while relative to Campbell
and Zhang [9], we allow more general posterior martingales. In both cases, our framework permits
time-inhomogeneous running costs without monotonicity assumptions.
   The remainder of the paper is organized as follows. Section 2 introduces the motivating games,
reduces the decision-theoretic problem to optimal stopping of the posterior, and performs the de-
terministic time change. Section 3 states the transformed problem and its assumptions, introduces
useful transformations, and provides a preliminary analysis. Section 4 presents the main struc-
tural and regularity results whose proofs are developed in the subsequent sections. Sections 5 and
6 treat the homogeneous and inhomogeneous problems. Section 7 derives the integral-equation
characterization. Section 8 presents examples and extensions, and Section 9 concludes.

                                2. A class of motivating games
  We begin with a broad class of sequential prediction problems on a time horizon S ∈ (0, ∞).
Consider a filtered probability space (Ω, F, (Gs )s∈[0,S] , P) satisfying the usual conditions. A game
produces a GS –measurable binary outcome θ ∈ {0, 1}, where θ = 1 indicates a win and θ = 0 a loss.
As the game unfolds, the decision maker observes information over time and updates their belief
about the eventual outcome. The resulting posterior process
                                 Πs := P(θ = 1 | Gs ),    s ∈ [0, S],
will be referred to as the win-martingale. Thus Πs represents the conditional win probability at
time s, given the information available up to that time, as encoded in the filtration (Gs )s∈[0,S] .

4                           WHEN SHOULD ONE STOP THE MOST EXCITING GAME?


   Our objective is to decide when to stop observing the game and what prediction to make at that
time. This leads naturally to a sequential decision problem with two components: a stopping rule
and a terminal declaration. Formally, a decision rule is a pair (ν, d), where ν ≤ S is a (Gs )s∈[0,S] –
stopping time and d is a D-valued Gν –measurable declaration, where the declaration set is a compact
set D ⊆ [0, 1]. This includes both hard classification, D = {0, 1}, and possibly soft classification,
where one reports a probability level, e.g. D = [0, 1].
   To quantify performance, let f : R+ → (0, ∞) denote the measurable running cost of observation,
and let
                                       ℓ : {0, 1} × D → [0, ∞]
be a measurable loss function penalizing the final declaration. The associated Bayes risk of a
decision rule (ν, d) is                 Z ν                    
                                      E       f (s) ds + ℓ(θ, d) .                              (2.1)
                                                0
The aim is to minimize (2.1) over all admissible decision rules for which the expectation is finite to
obtain the Bayes rule.
  The posterior structure allows the terminal decision to be reduced to a function of the current
belief alone. Indeed, if ν is fixed and d is Gν –measurable, then the tower property yields
                                           E[ℓ(θ, d)] = E[h(Πν , d)] ,
where
                               h(π, d) := π ℓ(1, d) + (1 − π) ℓ(0, d),                         (2.2)
using the convention 0 · ∞ = 0. For each posterior level π ∈ [0, 1], the quantity h(π, d) is the
conditional expected loss of declaring d. If d 7→ h(π, d) is lower semicontinuous, then, since π 7→
h(π, d) is lower semicontinuous by (2.2), and hence, in particular, measurable, one may select a
measurable (see e.g. [31, Theorem 14.37]) optimal declaration
                                       j(π) ∈ arg min(h(π, d) + δD (d)),
                                                    d
and a measurable optimal terminal cost
                                g(π) := inf (h(π, d) + δD (d)) = h(π, j(π)),
                                           d
where δD (d) = 0 if d ∈ D and ∞ otherwise. Consequently, the original sequential decision problem
reduces to the optimal stopping problem
                           Z ν                           Z ν                  
                     inf E      f (s) ds + ℓ(θ, d) = inf E      f (s) ds + g(Πν ) ,          (2.3)
                    (ν,d)      0                ν≤S     0
                                        ∗
where we seek an optimal stopping time ν realizing the minimum such that we obtain the Bayes
rule (ν ∗ , j(Πν ∗ )) minimizing the Bayes risk in (2.1).
   This formulation covers a range of standard choices. However, our attention will primarily be
on the following examples. Let D = [0, 1] and consider the squared loss,
                                               ℓL2 (θ, d) = (θ − d)2 .
Then the optimal declaration is j(π) = π and the optimal terminal cost becomes
                                               gL2 (π) = π(1 − π).
Similarly, if D = [0, 1] with cross-entropy loss,
                                ℓCE (θ, d) = −θ log(d) − (1 − θ) log(1 − d),
then the optimal declaration is j(π) = π and the optimal terminal cost becomes
                                   gCE (π) = −π log(π) − (1 − π) log(1 − π).

                        WHEN SHOULD ONE STOP THE MOST EXCITING GAME?                                    5


More generally, different terminal decision rules simply lead to different choices of the terminal cost
g. One may, for example, restrict the declarations to soft classification rules as in [9]. We lay out
the assumptions on g in Section 3.2.
   Concrete examples of win-martingales include a family of canonical posterior martingales driven
by Brownian noise and pinned to the binary outcome θ at time S, stemming from the literature
on specific distances between continuous-time martingales. For instance, specific relative entropy
selects the Aldous martingale ΠA , whose dynamics are
                                        sin(πΠA )
                                dΠA
                                  s =     √ s dWs ,             s ∈ [0, S),
                                        π S−s
while suitable choices of specific p–Wasserstein distances produce the Bass martingale ΠB [2, 5]
and the classical binary sequential-inference martingale ΠI :
                             φ(Φ−1 (ΠB s ))                 ΠI (1 − ΠIs )
                       dΠB
                         s =    √           dWs ,   dΠIs = s√             dWs .
                                  S−s                           S−s
Here W is a Brownian motion and φ, Φ are the standard normal pdf/cdf. The Aldous martingale is
often presented as the win probability in the “most exciting game,” in the sense that it maximizes
“excitement” (equivalently, uncertainty) about the binary outcome under an entropy metric.
   To connect this class of games with the analysis in the sequel, we now specialize to win-
martingales with separable volatility of the form
                             dΠs = ρ(s)σ(Πs ) dWs ,          Π0 = x ∈ (0, 1),                      (2.4)
for a Brownian motion W , a continuous deterministic time factor ρ : [0, S) → (0, ∞), and a state-
dependent volatility σ such that (2.4) admits a strong [0, 1]–valued solution. At this stage we do not
impose detailed assumptions on σ; these will be stated in the next section. The key point is that
(2.4) separates the time-inhomogeneous and state-dependent features of the posterior dynamics.
The win-martingale Π is the only state process and so we will, for simplicity, assume (Gs )s∈[0,S] is
the filtration generated by Π augmented to satisfy the usual conditions.
   This structure makes a time change natural. Define
                                                 Z s
                                        A(s) :=      ρ2 (v) dv,                                  (2.5)
                                                   0
which we assume to be finite for all s ∈ [0, S), and let
                                        T := lim A(s) ∈ (0, ∞].
                                             s↗S

Since A is strictly increasing, we denote its inverse by Γ : [0, T ) → [0, S) and define the time-changed
process
                                        Xt := ΠΓ(t) ,      t < T.
Under the standing assumptions introduced later, the process X solves the time-homogeneous SDE
                                           dXt = σ(Xt ) dBt                                        (2.6)
for a Brownian motion B with respect to the operational filtration (Ft )t<T , where Ft = GΓ(t) with
the usual augmentation. We use the convention Γ(T ) = S. Thus, the deterministic time factor has
been absorbed into the clock, while the state dependence remains in the diffusion coefficient.
   If T < ∞, the preterminal process X has the continuous extension
                                    XT := lim Xt = lim Πs = ΠS− .
                                           t↑T         s↑S
In general, this left limit need not equal ΠS = θ.
   The objective in (2.3) transforms accordingly for stopping rules that occur before the terminal
time. The running cost becomes
                                         c(t) := f (Γ(t))Γ′ (t).                             (2.7)

6                       WHEN SHOULD ONE STOP THE MOST EXCITING GAME?


If ν < S almost surely and τ = A(ν), then τ < T almost surely. Conversely, a stopping time
τ < T corresponds to ν = Γ(τ ) < S. The time change therefore gives a one-to-one correspondence
between preterminal stopping rules and preserves their costs.
   For the canonical examples above, T = ∞ and X∞ = θ almost surely. With the conventions
A(S) = ∞ and Γ(∞) = S, the correspondence then also includes terminal stopping. The time-
changed problem is                     Z       τ            
                                    inf E           c(u) du + g(Xτ ) ,                           (2.8)
                                    τ ≥0    0
where the infimum is taken over extended (Ft )t≥0 –stopping times for which the expectation is finite.
   We also study finite-horizon problems of the form (2.8). Such a horizon may arise because T < ∞
or because an exogenous decision deadline is imposed before T . In either case, we formulate the
problem using only the information contained in X. In particular, when the deadline coincides with
the original terminal time S and T = A(S) < ∞, we tacitly assume that no additional information is
revealed at S, so that ΠS− = ΠS . We set aside the exceptional case in which additional information
is revealed discontinuously at the terminal time, so that ΠS− ̸= ΠS . Such a terminal information
jump leads to a different decision problem that is not considered here.
   More generally, by restarting the problem from time t and utilizing the strong Markov property,
one is led to the family
                                              Z τ                      
                                                                     x
                            VT (t, x) := inf E      c(t + u) du + g(Xτ ) ,                       (2.9)
                                      τ ≤T −t   0
        x                    x
where X solves (2.6) with X0 = x, and the infimum is taken over stopping times with respect to
the usual augmentation of the filtration generated by X x . The constraint τ ≤ T − t is interpreted
as τ ≤ ∞ when T = ∞, and we minimize over stopping times for which the expectation is finite.
   Thus, sequential prediction in a game with binary outcome naturally leads to an optimal stopping
problem for a posterior martingale, and for the class (2.4) this problem can be rewritten, after a
deterministic time change, as an optimal stopping problem for a time-homogeneous diffusion. The
next section takes the transformed problem variables (σ, c, g) as primitives and formalizes the
assumptions under which the transformed problem is well posed.

                              3. Setup and Preliminary Analysis
   In this section we formalize the class of optimal stopping problems studied throughout the paper,
either stemming from motivating problems such as those in Section 2 or in their own right. We
first introduce the underlying state process and the associated infinite-horizon stopping problem.
We then collect the assumptions and present different formulations of associated problems used in
the subsequent analysis. Finally, we derive a number of preliminary analytical results.
3.1. Problem formulation. Let (Ω, F, P) be a probability space supporting a standard Brownian
motion B = (Bt )t≥0 , and let F = (Ft )t≥0 denote the usual augmentation of the natural filtration
of B.
   For each x ∈ (0, 1), we consider a process X x = (Xtx )t≥0 solving the stochastic differential
equation
                                    dXtx = σ(Xtx ) dBt ,  X0x = x.                             (3.1)
We will impose assumptions below ensuring that (3.1) admits a unique strong solution and that
the boundary points {0, 1} are inaccessible in finite time. For x ∈ {0, 1} we extend the definition
by letting the process remain constant, that is, Xtx = x for all t ≥ 0.
   For x ∈ (0, 1), under these assumptions X x is a time-homogeneous martingale diffusion taking
values in [0, 1] and absorbed at the endpoints. Since σ depends on the state alone, in line with the
terminology of [8], we call X x an autonomous win-martingale. However, since autonomy is assumed
throughout the remainder of the paper, we suppress the qualifier “autonomous” in what follows.

                        WHEN SHOULD ONE STOP THE MOST EXCITING GAME?                                      7


  We let L denote the infinitesimal generator associated with X x , given by
                                               1
                                          L = σ 2 (x)∂xx .
                                               2
  Let c : R+ → (0, ∞) be a measurable running cost and let g : [0, 1] → R+ be a bounded
measurable terminal cost. The infinite-horizon optimal stopping problem is
                                             Z τ                     
                                                                   x
                           V (t, x) := inf E      c(t + u) du + g(Xτ ) ,           (3.2)
                                           τ               0
where the infimum is taken over all F–stopping times τ such that the expectation is finite. We
denote this set by T (t) . In particular, since g is bounded, every admissible stopping time τ ∈ T (t)
satisfies                                 Z       τ      
                                       E               c(t + u) du < ∞.
                                               0
Similarly, we also define T as the set of stopping times such that
                                          Z τ        
                                        E      c(u) du < ∞.
                                                       0

It clearly holds that T (t) ⊆ T when c is integrable on [0, T1 ] for any T1 ≥ 0.
   We denote the state space by
                                          S := R+ × (0, 1).
Furthermore, we define the continuation and stopping regions by
             C := {(t, x) ∈ S : V (t, x) < g(x)},              D := {(t, x) ∈ S : V (t, x) = g(x)}.   (3.3)
For convenience we also define the extended state space by
                                               S = R+ × [0, 1].
However, we consider points (t, x) to be in S unless explicitly stated.

3.2. Assumptions. We now collect the assumptions used throughout the paper. We separate the
baseline assumptions needed for the basic formulation and qualitative structure from the extended
regularity assumptions needed for the finer analysis of the time-inhomogeneous problem.
Assumption A (Baseline assumptions). Assume the following.
    (i) The function σ : [0, 1] → R+ is C([0, 1]), Liploc ((0, 1)), and satisfies σ(x) = 0 if and only if
        x ∈ {0, 1}. Moreover, σ −2 ∈ L1loc ((0, 1)) and, for any a ∈ (0, 1),
                      Z xZ y
                                  1
                                 2
                                     dz dy → ∞         as x → 0 and as x → 1.                      (3.4)
                        a    a σ (z)

   (ii) The running cost c : R+ → (0, ∞) is C 1 ([0, ∞)) and there exists a constant K > 0 such
        that
                                    c′ (t)
                                           ≤ K,       t ≥ 0.                               (3.5)
                                     c(t)
  (iii) The terminal cost g : [0, 1] → R+ is C([0, 1]), C 2 ((0, 1)), concave, and g(x) = 0 if and only
        if x ∈ {0, 1}.
  (iv) There exists x0 ∈ (0, 1) such that Lg is strictly decreasing on (0, x0 ) and strictly increasing
        on (x0 , 1).
   (v) For all t ≥ 0, it holds that
                                         Lg(x0 ) + c(t) < 0.

8                        WHEN SHOULD ONE STOP THE MOST EXCITING GAME?


   Assumption A.(i) fixes the class of posterior diffusions considered in the paper, namely, posterior
diffusions with unique strong solutions such that the process stays in (0, 1) in finite time, see
Proposition 3.1. Assumptions A.(ii) and A.(iii) state the basic assumptions on the running cost
and the terminal cost. The concavity of g and its vanishing on the boundary in Assumption A.(iii)
are natural in the processes arising from Section 2. Indeed, since π 7→ h(π, d) is affine for every fixed
d, the induced terminal cost g is the pointwise minimum of affine functions, and hence concave.
   The second part of Assumption A.(ii) gives an exponential bound for the growth of the cost.
Namely, we have |∂t log(c(v))| ≤ K for v ≥ 0 and integration gives
                                                 c(v + u)
                                           log            ≤ |u|K
                                                   c(v)
where v + u ≥ 0. By exponentiation, we obtain the exponential growth condition
                                   c(v)e−K|u| ≤ c(v + u) ≤ c(v)eK|u| .                              (3.6)
Thus, we get the local (in u) estimate
                                   |c′ (v + u)| ≤ Kc(v + u) ≤ K ′ c(v),                             (3.7)
where for, say, |u| ≤ 1, K ′ := KeK . Equation (3.5) enables control of the running cost useful for
basic continuity results such as Proposition 3.5.
  Assumption A.(iv) ensures a unimodal structure of the stopping problem. Namely, the closer the
process is to the boundary {0, 1}, the more likely it should be that we stop. This can be realized
through the Lagrange formulation of the problem given in Proposition 3.6. Finally, Assumption
A.(v) ensures a nonempty continuation set, while also ensuring a bounded running cost.
  For the time-inhomogeneous problem we impose the following additional assumptions.
Assumption B (Extended assumptions). In addition to Assumption A, assume the following:
   (i) The coefficients satisfy σ ∈ C 2 ((0, 1)) and g ∈ C 3 ((0, 1)).
  (ii) For the point x0 appearing in Assumption A.(iv),
                        ∂x Lg(x) < 0    on (0, x0 ),    ∂x Lg(x) > 0      on (x0 , 1).
    (iii) Either
           (a) ∥g ′ ∥∞ < ∞, or
           (b) there exists m > 0 such that c(t) ≥ m for all t ≥ 0.
    (iv) The functions σ, g, and Lg are symmetric around 1/2.
     (v) The stochastic flow derivative (∂x Xtx )t∈[0,T1 ] , defined below in (3.14), is a true martingale
          for every x ∈ (0, 1) and T1 < ∞.
   Assumption B.(i) ensures enough differentiability to apply modern regularity techniques in opti-
mal stopping. Assumption B.(ii) strengthens Assumption A.(iv), removing stationary points. The
assumptions in Assumption B.(iii) are used to make derivative estimates of the value function finite.
   Our main interest lies in symmetric games, and Assumption B.(iv) will simplify several later
arguments. Most of the analysis can be directly extended to asymmetric problems, but doing so
requires additional bookkeeping. Finally, Assumption B.(v) can be verified in several standard
ways. For many examples, such as the classical sequential testing problem with σ(x) = x(1 − x),
the condition ∥σ ′ ∥∞ < ∞ is enough to verify Novikov’s condition. For other examples, such as
the Bass win-martingale, Novikov’s condition may be less tractable. A useful alternative sufficient
condition is linear growth of the Lamperti drift given in (3.11),
                                            |µ(l)| ≤ k(1 + |l|),
for some constant k > 0, which implies the martingale property by a Beneš-type argument; see e.g.
[25, Theorem 4.1]. This indeed holds for the Bass win-martingale.

                       WHEN SHOULD ONE STOP THE MOST EXCITING GAME?                                 9


3.3. Basic consequences of the setup. We first record the basic consequences of the setup and
basic assumptions.
Proposition 3.1. Under Assumption A.(i), for every x ∈ (0, 1) the SDE (3.1) admits a unique
strong solution. Moreover, the boundary points {0, 1} are inaccessible in finite time and
                                       x
                                      X∞ := lim Xtx ∈ {0, 1}
                                              t→∞

almost surely.
Proof. Since σ ∈ Liploc ((0, 1)), a standard localization argument yields existence and pathwise
uniqueness of X x up to the first exit time from (0, 1). The Feller test (3.4) implies that the
boundary points are inaccessible in finite time. Since X x is a bounded martingale in [0, 1], it
converges almost surely to a random variable in [0, 1]. Since the process is in natural scale, the
scale function is finite at 0 and 1, so the limit must lie in {0, 1}. See e.g. [23, Chapter 5]. □
  As with the extension of X x to x ∈ {0, 1}, we also extend the definition of the value function to
the extended state space S by setting
                                            V (t, x) ≡ 0
on (t, x) ∈ S \ S under Assumption A.(iii) since g(x) = 0 if x ∈ {0, 1}. Let Fx := (Ftx )t≥0 denote
the usual augmentation of the natural filtration of X x .
Proposition 3.2. Under Assumption A.(i), for every x ∈ (0, 1), the filtrations F and Fx coincide.
Proof. Fix a t < ∞ and x ∈ (0, 1). Since Xsx ∈  / {0, 1} for all s ≤ t almost surely, it follows that
σ(Xsx ) ̸= 0, and thus
                                            Z t
                                                   1
                                      Bt =           x)
                                                        dXsx
                                             0   σ(X s
by (3.1). Hence Bt is Ftx –measurable. Conversely, X x is adapted to F by (3.1). Hence, the raw
filtration generated by B is contained in the raw filtration generated by X x , and therefore their
usual augmentations coincide.                                                                      □
Proposition 3.3. Under Assumption A.(i), there exists a jointly measurable version of (t, x, ω) 7→
Xtx (ω) such that on compacts of S,
                                       (t, x) 7→ Xtx
is continuous almost surely.
Proof. Since σ ∈ Liploc ((0, 1)), the SDE (3.1) admits a unique strong solution up to the first exit
time from (0, 1). Furthermore, the solution has continuous paths. By Proposition 3.1, the exit time
is infinite due to the Feller condition. Using [30, Theorem V.37], the flow x 7→ Xtx is continuous in
the topology of uniform convergence on compacts, almost surely. Thus, joint continuity holds almost
surely. Since (t, x, ω) 7→ Xtx (ω) is jointly almost surely continuous in the first two arguments and
measurable in the last argument, a standard modification argument yields a Carathéodory function.
Thus, it is jointly measurable in (t, x, ω).                                                        □
Proposition 3.4. Under Assumption A.(ii), the set of admissible strategies obeys T (t) = T .
Proof. We already have T (t) ⊆ T . For the converse, take τ ∈ T and any t ≥ 0. Then, by (3.6), we
have c(t + u) ≤ eKt c(u) for any u ≥ 0. Hence,
                             Z τ                    Z τ        
                                                 Kt
                           E      c(t + u) du ≤ e E        c(u) du < ∞
                               0                         0
by assumption.                                                                                     □

10                      WHEN SHOULD ONE STOP THE MOST EXCITING GAME?


Proposition 3.5. Under Assumptions A.(i), A.(ii), and A.(iii), for every fixed admissible stopping
time τ ∈ T , the map                   Z τ                      
                           (t, x) 7→ E      c(t + u) du + g(Xτx )
                                                0
is continuous on S.
Proof. Since the expression is additively separable, it suffices to show continuity of
                              Z τ            
                       t 7→ E      c(t + u) du ,      and       x 7→ E[g(Xτx )].
                                 0

For temporal continuity, if t ∈ [0, T1 ], then c(t + u) ≤ eKT1 c(u) by (3.6). Thus, since τ ∈ T , we can
apply dominated convergence to conclude temporal continuity.
  For spatial continuity we first take (xn ) ⊂ (0, 1) such that xn → x ∈ (0, 1). Then, pathwise on
{τ < ∞}, we have
                                           Xτx(ω)
                                              n
                                                  (ω) → Xτx(ω) (ω)
                                                                   y
for almost all ω ∈ Ω by Proposition 3.3. On {τ = ∞} we have Xτy = X∞ ∈ {0, 1} for all y ∈ (0, 1),
hence
                                       g(Xτxn ) = 0 = g(Xτx )
for all n. Combining, we get for any stopping time that g(Xτxn ) → g(Xτx ) almost surely. Since g is
bounded, dominated convergence yields the claim for x ∈ (0, 1).
   To extend to the endpoints we note that by continuity of g we can for every ε > 0 find a δ > 0
such that g(x) < ε for all x ∈ [0, δ]. Since X x is a bounded martingale, optional sampling yields
E[Xτx ] = x for possibly infinite stopping times τ . Markov’s inequality yields
                                                          x
                                            P(Xτx > δ) ≤ ,
                                                          δ
and hence
                                                                               x
                      E[g(Xτx )] ≤ εP(Xτx ≤ δ) + ∥g∥∞ P(Xτx > δ) ≤ ε + ∥g∥∞ .
                                                                               δ
Taking the limit we get
                                       0 ≤ lim sup E[g(Xτx )] ≤ ε.
                                              x↘0
Since ε was arbitrary, we get spatial continuity at 0. A symmetric argument at 1 yields the
claim.                                                                                   □

3.4. Transformations and subproblems. Different transformations of the problem yield in-
sights into the structure of the solutions. A standard transformation is the Lagrange formulation
of the problem defined by
                                      W (t, x) := V (t, x) − g(x).
Then Dynkin’s formula yields
                                              Z τ                           
                                                     c(t + u) + Lg(Xux )
                                                                       
                           W (t, x) = inf E                                du ,                    (3.8)
                                       τ        0
by the following proposition.
Proposition 3.6. Under Assumption A, it holds that
                                               Z τ           
                               x                        x
                          E[g(Xτ )] − g(x) = E      Lg(Xu ) du ,                                   (3.9)
                                                          0

for any stopping time τ adapted to F. Specifically, the representation (3.8) holds.

                       WHEN SHOULD ONE STOP THE MOST EXCITING GAME?                                11


Proof. Fix x ∈ (0, 1) and an F–stopping time τ . Since g ′ may be unbounded near the endpoints
and τ may be unbounded, we need to localize in space and time, respectively. For m large enough
that x ∈ (1/m, 1 − 1/m), set
                             ηm := inf{u ≥ 0 : Xux ∈
                                                   / (1/m, 1 − 1/m)}.
By Proposition 3.1, ηm ↗ ∞ almost surely. Since g ∈ C 2 (1/m, 1 − 1/m) with bounded derivatives
on compact subintervals, Dynkin’s formula applied to τ ∧ n ∧ ηm gives
                                                  Z τ ∧n∧ηm            
                       E[g(Xτx∧n∧ηm ) − g(x)] = E            Lg(Xux ) du .
                                                             0
Letting m → ∞, the left-hand side converges by dominated convergence, because g is bounded and
continuous. On the right-hand side, concavity of g implies Lg ≤ 0, so monotone convergence yields
                                                   Z τ ∧n            
                           E[g(Xτx∧n ) − g(x)] = E         Lg(Xux ) du .
                                                             0
Finally let n → ∞. Again the left-hand side converges by dominated convergence, using the
convention Xτx = X∞ x on {τ = ∞}, while the right-hand side converges by monotone convergence

since Lg ≤ 0. Hence, we arrive at (3.9). Adding the time cost and taking the infimum over stopping
times τ ∈ T , we arrive at (3.8).                                                                □
   Although the formulations in (t, x)–coordinates are natural, the state dependence of the diffusion
coefficient complicates the analysis. To work with a unit diffusion coefficient, we introduce the
Lamperti transformation. Fix a reference point z ∈ (0, 1), say z = 1/2 under the symmetry
assumption B.(iv), and define                     Z x
                                                      1
                                        Ψ(x) :=             dy,
                                                   z σ(y)
for x ∈ (0, 1). Then Ψ is strictly increasing, and hence invertible on its image. Writing l = Ψ(x),
define the transformed process
                                            Llt := Ψ(Xtx ).
As in the original coordinates we formally extend the process and the mapping at the endpoints
by Llt ≡ l for all t when l = Ψ(x) := limy→x Ψ(y) for x ∈ {0, 1}, where the limit may be infinite.
Under Assumption B.(i) on σ, Itô’s formula shows that Ll solves
                                  dLlt = µ(Llt ) dt + dBt ,          Ll0 = l,                 (3.10)
where
                                                       σ ′ (Ψ−1 (l))
                                           µ(l) = −                  .                        (3.11)
                                                             2
The transformed state space is
                                           S̃ := R+ × Ψ((0, 1)),
and we note that the assumptions in Section 3.2 do not impose any assumptions on the size of
Ψ((0, 1)), other than it being a nonempty interval.
  Define the transformed value function
                                         Z τ                      
                      Ṽ (t, l) := inf E      c(t + u) du + g̃(Lτ ) = V (t, Ψ−1 (l)),
                                                                l
                                  τ        0
where the infimum is taken over admissible F stopping times and g̃(l) := g(Ψ−1 (l)). Similarly,
define                              Z τ                        
                                         c(t + u) + L̃g̃(Lu ) du = W (t, Ψ−1 (l)),
                                                          l
                                                             
                 W̃ (t, l) := inf E
                              τ        0
where the infinitesimal generator of Ll is
                                                            1
                                               L̃ = µ(l)∂l + ∂ll .
                                                            2

12                       WHEN SHOULD ONE STOP THE MOST EXCITING GAME?


Similarly, we also denote the Lamperti-transformed sets by C,    ˜ D̃ and so on, meaning, e.g., (t, l) ∈ C˜
                    −1
if and only if (t, Ψ (l)) ∈ C.
   Through the Lamperti transformation, the derivative of the stochastic flow can easily be derived
under Assumptions A.(i) and B.(i) on σ. Differentiating the integrated version of (3.10) gives
                                              Z t
                                      l
                                  ∂l Lt = 1 +     µ′ (Llu )∂l Llu du,
                                                     0
for l ∈ Ψ((0, 1)), and hence
                                                     Z t                    
                                      ∂l Llt = exp               µ′ (Llu ) du ,                     (3.12)
                                                             0
up to the first time Llt ∈ Ψ({0, 1}), which does not happen in finite time.
  By the chain rule this yields
                                                Z t ′′ x
                                    σ(Xtx )           σ (Xu )σ(Xux )
                                                                        
                               x
                           ∂x Xt =          exp −                    du ,                           (3.13)
                                      σ(x)          0       2
and equivalently
                            d(∂x Xtx ) = σ ′ (Xtx )∂x Xtx dBt ,     ∂x X0x = 1.                (3.14)
It should be clear from the explicit expression (3.13) that joint continuity and measurability state-
ments like those in Proposition 3.3 can also be made for (t, x, ω) 7→ ∂x Xtx (ω).
   Although the main motivation comes from exciting games that naturally lead to infinite-horizon
problems, the regularity analysis is more conveniently carried out for finite-horizon problems. We
therefore consider, for each 0 < T < ∞, the family
                                                   Z τ                       
                                                                            x
                           VT (t, x) := inf E            c(t + u) du + g(Xτ ) ,                (3.15)
                                        τ ∈TT −t         0
where
                                     TT −t := {τ ∈ T : τ ≤ T − t}.
Likewise, we denote the finite-horizon versions of the infinite-horizon quantities by the T sub-
script, e.g., CT and W̃T for the finite-horizon continuation region and the finite-horizon Lamperti-
transformed Lagrange formulation, respectively. Formally, we also write V∞ = V , etc. for the
infinite-horizon problem. Specifically, we denote the state space by
                                          ST := [0, T ) × (0, 1),
and the extended state space by
                                        S T := [0, T ] × [0, 1].
As for the infinite-horizon state space, we will consider points (t, x) to be in the state space ST
unless explicitly stated. We formally set
                                             VT (t, x) := g(x)
for (t, x) ∈ S T \ ST .
   When no ambiguity arises, we suppress the dependence of the admissible class of stopping times
on the horizon. We emphasize that the running cost c remains defined on all of R+ .
3.5. Preliminary Analysis. We next address initial properties of the value function and the
optimal stopping rule. The following results hold for T ≤ ∞ unless otherwise stated.
Proposition 3.7. If Assumption A and T ≤ ∞ hold, then VT is upper semicontinuous, CT is open,
and DT is closed. Furthermore, the stopping time
                     τT∗ (t, x) := inf{0 ≤ s < T − t : (t + s, Xsx ) ∈ DT } ∧ (T − t)               (3.16)
is the smallest optimal stopping time for T < ∞.

                        WHEN SHOULD ONE STOP THE MOST EXCITING GAME?                                 13


Proof. If T = ∞, taking the infimum over continuous functions indexed by a family τ ∈ T induces
an upper semicontinuous function VT . For T < ∞, fix (t, x) ∈ ST and ε > 0. Choose an ε–optimal
time τ ∈ TT −t such that
                                            Z τ                     
                                                                  x
                           VT (t, x) + ε > E     c(t + u) du + g(Xτ ) .
                                                 0
Let (tn , xn ) → (t, x) and define τn := τ ∧ (T − tn ), for which τn → τ almost surely. Reverse Fatou’s
lemma and continuity yield
                          Z τn                               Z τ                     
                                                     xn                              x
                 lim sup E       c(tn + u) du + g(Xτn ) ≤ E         c(t + u) du + g(Xτ ) ,
                n→∞        0                                   0
where we use that on a finite horizon the integrand can easily be dominated. Since VT (tn , xn ) is
the optimal value, we have
                                lim sup VT (tn , xn ) ≤ VT (t, x) + ε.
                                   n→∞
Since ε > 0 was arbitrary, VT is upper semicontinuous. Since g is continuous, it holds that VT − g
is upper semicontinuous and thus CT is open and DT is closed, with respect to ST .
    The second claim follows from standard optimal stopping arguments, see [28, Corollary 2.9], if
τT∗ (t, x) < ∞ almost surely, which holds in the finite-horizon problem.                           □
       R∞
    If 0 c(t) dt < ∞, then stopping at infinity may also be optimal for the infinite-horizon problem.
We later show that τT∗ (t, x) remains optimal in the infinite-horizon problem.
    Next, we analyze the structure of the state space. Introduce the set
                                 U := {(t, x) ∈ S : Lg(x) < −c(t)}.
Proposition 3.8. Under Assumption A, it holds that U ∩ ST ⊆ CT .
Proof. Take any (t, x) ∈ U ∩ ST . Since Lg and c are continuous, U is open and thus U ∩ ST is open.
Thus, there exists ε > 0 such that
                           Rε (t, x) := [t, t + ε) × (x − ε, x + ε) ⊂ U ∩ ST .
Let
                                τε := inf{u ≥ 0 : (t + u, Xux ) ∈
                                                                / Rε (t, x)}
be the first exit time from Rε (t, x), which we note is admissible even if T < ∞. Furthermore, τε > 0
almost surely. Then                        Z τε                          
                                                                   x
                                                                      
                           WT (t, x) ≤ E         c(t + u) + Lg(Xu ) du < 0.
                                           0
Therefore VT (t, x) < g(x), and hence (t, x) ∈ CT .                                                  □
   Assumption A.(v) guarantees a nonempty continuation region ex ante, since it implies that the
t–slice of U is nonempty for all t ≥ 0. Assumption A.(iv) then gives the basic interval structure of
the t–slice.
Lemma 3.9. Under Assumption A it holds that
                                       Lg(0+) = Lg(1−) = 0.
Consequently, U (t) ⊂ (0, 1) and U(t) is an interval for every t ≥ 0, where U (t) := {x : (t, x) ∈ U}.
Proof. We only treat the case x → 1 since the other endpoint is analogous. By Assumption A.(iv),
the limit Lg(1−) exists. Since g is concave, Lg ≤ 0. Suppose, for contradiction, that Lg(1−) ≤ −ε
for some ε > 0. By monotonicity we then have Lg(x) ≤ −ε for all x ∈ (x0 , 1), so that
                                              2ε
                                 g ′′ (x) ≤ − 2    ,   x ∈ (x0 , 1).
                                             σ (x)

14                       WHEN SHOULD ONE STOP THE MOST EXCITING GAME?


Integrating twice yields
                                        Z x            Z y         
                                              ′              ′′
                        g(x) = g(x0 ) +      g (x0 ) +      g (z) dz dy
                                         x0              x0
                                                              Z xZ y
                                                  ′                     1
                             ≤ g(x0 ) + (x − x0 )g (x0 ) − 2ε          2
                                                                            dz dy.
                                                                x0 x0 σ (z)
Letting x → 1 and using the Feller condition (3.4) gives 0 = g(1) ≤ −∞, a contradiction.
  For the second part, Assumption A.(iv) implies that for each t ≥ 0, the equation
                                              Lg(x) = −c(t)
has at most two solutions, which lie inside (0, 1). Hence U (t) is either empty or an open interval
strictly contained in (0, 1). By Assumption A.(v), U(t) is nonempty and so we are done.          □
     We denote the upper boundary of U by γ, that is,
                              γ(t) := sup{x ∈ (x0 , 1) : Lg(x) + c(t) = 0}.
By Lemma 3.9, we have γ(t) ∈ (x0 , 1) for all t ≥ 0. Furthermore, under the extended Assumption
B, it holds that (t, x) 7→ Lg(x) + c(t) is C 1 ([0, ∞) × (0, 1)), and so the implicit function theorem
yields that t 7→ γ(t) is C 1 ([0, ∞)) since Assumption B.(ii) ensures
                                       ∂x (Lg(x) + c(t))             > 0,
                                                            x=γ(t)
for t ≥ 0.

                                            4. Main Results
   We now state the main results of the paper. The proofs are postponed to the following sec-
tions and will generally be proved first for the homogeneous infinite-horizon problem, then for the
inhomogeneous finite-horizon, and finally for the inhomogeneous infinite-horizon problem. In all
statements of the current section we assume Assumption B and T ≤ ∞. The first main structural
result shows that the continuation set inherits the same one-interval geometry as U , namely, by
Assumption B.(iv),
                               U = {(t, x) ∈ S : 1 − γ(t) < x < γ(t)}.
Theorem 4.1 (Structure of the continuation region). There exists a lower semicontinuous boundary
bT : [0, T ) → (1/2, 1) such that
                               CT = {(t, x) ∈ ST : 1 − bT (t) < x < bT (t)}.                     (4.1)
The first hitting time in (3.16) is given by
               τT∗ (t, x) = inf{0 ≤ u < T − t : Xux ̸∈ (1 − bT (t + u), bT (t + u))} ∧ (T − t)
and is an optimal stopping time for (3.15) if T < ∞ and (3.2) if T = ∞. Furthermore,
                                       γ(t) < bT (t) < 1,        t < T.
  For the inhomogeneous case, we establish Theorem 4.1 in four steps. First, we extend the
conclusion of Proposition 3.7 to the infinite-horizon problem by a limiting argument. Second, we
prove existence of a boundary function satisfying
                                       γ(t) ≤ bT (t) ≤ 1,       t < T.
Third, we prove bT (t) < 1. Finally, using the smooth fit obtained in Theorem 4.2 below, we prove
bT (t) > γ(t). This result is the main qualitative description of the optimal rule. The decision maker
continues only while the posterior remains sufficiently uncertain. The boundary bT (t) determines
how close the posterior must be to certainty before stopping becomes optimal. In particular, the

                        WHEN SHOULD ONE STOP THE MOST EXCITING GAME?                                  15


strict upper boundary bT (t) < 1 for t < T implies that there always is a level of uncertainty at
which it is optimal to make the decision.
   The next result records the regularity of the value function and establishes the well-known
smooth-fit principle.
Theorem 4.2 (Regularity and smooth fit). The value function is VT ∈ C 1,2 (ST \ ∂DT ) ∩ C 1 (ST ).
   The proof of this theorem is one of the main technical parts of the paper. For finite horizons,
one can show probabilistic regularity of the optimal stopping boundary by showing that the lower
semicontinuity of bT can be extended to Lipschitz continuity. This yields the spatial and temporal
smooth fit. However, the arguments do not extend directly to the infinite-horizon case, due to
integrability issues on an infinite horizon. Instead, we show the spatial smooth fit by a simple
argument based on uniform convergence.
   We can also show that the regularity found in Theorem 4.2 is in some sense maximal.
Corollary 4.3. The second spatial derivative of the value function admits the representation
                                     (
                                       −2 c(t)+∂
                                               σ
                                                  t VT (t,x)
                                                 2 (x)       for (t, x) ∈ CT
                     ∂xx VT (t, x) =    ′′
                                       g (x)                 for (t, x) ∈ (DT )◦ .
Specifically, it is not continuous across the boundary.
   The specific representation of the temporal derivative will be given in (6.23) and (6.14) below
for finite and infinite horizons, respectively. The smooth-fit principle also enables us to upgrade
the Lipschitz continuity of bT to C 1 ([0, T )) by direct application of [10].
Corollary 4.4. The boundary satisfies bT ∈ C 1 ([0, T )).
  The regularity in Theorem 4.2 leads to an equation for the unknown boundary itself. The integral
equation is particularly useful for numerical schemes based on Picard iteration.
Theorem 4.5 (Free-boundary integral equation). The optimal boundary bT solves
                      "             Z T −t
              g(x) = E g(XTx −t ) +        c(t + u)1{Xux ∈(1−bT (t+u),bT (t+u))} du
                                           0
                                          Z T −t                                           #       (4.2)
                                      −            Lg(Xux )1{Xux ̸∈(1−bT (t+u),bT (t+u))} du   ,
                                           0

for x = bT (t) and x = 1 − bT (t) with t < T . For T = ∞, the integral is interpreted as the monotone
limit as the integration domain expands and g(XTx −t ) = 0 since X∞ x ∈ {0, 1}, almost surely.

   Moreover, this equation characterizes the optimal boundary uniquely in the following sense. If
β : [0, T ) → (1/2, 1) is a continuous function satisfying
                                               γ(t) < β(t) < 1
and solves (4.2) with bT (t) replaced by β(t) for all t < T , then β(t) = bT (t) for all t < T .
  Before proving these statements under Assumption B, we will first take a detour into the homo-
geneous infinite-horizon problem, which admits constant optimal stopping boundaries, when they
exist. The proof techniques are different and allow for less regularity in the assumptions.

                         5. Homogeneous Infinite-Horizon Problems
   In this section we assume Assumption A with T = ∞ and the time cost c being constant. Then
the infinite-horizon optimal stopping problem, (3.2), becomes time-homogeneous. That is, we are
to solve                                     Z τ              
                                  V (x) = inf E            c du + g(Xτx ) ,                        (5.1)
                                           τ ∈T        0

16                      WHEN SHOULD ONE STOP THE MOST EXCITING GAME?


for a process X x given by (3.1). We note that τ ∈ T is equivalent to E[τ ] < ∞ for such a constant
time cost. As usual in homogeneous one-dimensional optimal stopping problems, we formulate a
free-boundary problem and verify that it indeed solves the optimal stopping problem. The natural
free-boundary problem is as follows:
                      LVb (x) = −c                          x ∈ (A, B)                        (5.2)
                        Vb (x) = g(x)                                 x ∈ {A, B}                   (5.3)
                       Vb ′ (x) = g ′ (x)                             x ∈ {A, B}                   (5.4)
                        Vb (x) < g(x)                                 x ∈ (A, B)                   (5.5)
                        Vb (x) = g(x)                                 x ∈ [0, 1] \ (A, B)          (5.6)
                       0 < A < B < 1.                                                              (5.7)
Note that since we only work under Assumption A, we have formulated the problem to allow for
asymmetric boundaries. The following is an extension of [9] for general win-martingales.
Theorem 5.1. Under Assumption A, the free-boundary problem admits a solution Vb ∈ C 2 ((0, 1) \
{A, B}) ∩ C 1 ((0, 1)) which is unique. If Assumptions A.(i)-A.(iv) and Lg(x0 ) ≥ −c hold, then
(5.2)–(5.6) can only hold if A = B, that is, Vb = g.
Proof. We rewrite the ODE in (5.2) as
                                                             2c
                                               Vb ′′ (x) = − 2    .                                (5.8)
                                                            σ (x)
Let ψ be any particular solution to the inhomogeneous ODE (5.8). Then the general solution is
ψ(x) + c1 x + c2 for constants c1 and c2 . Using the boundary conditions for smooth and continuous
fit, (5.3) and (5.4), at A, we get the representation for the candidate solution
                      VbA (x) := (x − A)(g ′ (A) − ψ ′ (A)) + g(A) − ψ(A) + ψ(x)                   (5.9)
for x ∈ (A, B).
   Define W
          cA (x) = VbA (x) − g(x) and H(x) = g(x) − ψ(x). We can then write
                               cA (x) = (x − A)H ′ (A) + H(A) − H(x).
                               W
The smooth and continuous fit at B can be written in terms of H as
                                            H ′ (A) = H ′ (B)                                    (5.10)
                                                     H(B) − H(A)
                                            H ′ (B) =                                     (5.11)
                                                         B−A
given A ̸= B, as will be shown later. That is, we want to show that there exists a unique pair
of points such that the tangents of H at these points are equal and the slope of the secant line
connecting the function values coincides with the tangents. To this end, we will need to inspect
the H function and thus the g and ψ functions.
   By Lemma 3.9, we have Lg(0+) = Lg(1−) = 0 and the equation Lg(x) = −c has two unique
solutions 0 < x∗ < x∗ < 1. Thus,
                                                            2
                          H ′′ (x) = g ′′ (x) − ψ ′′ (x) = 2    (Lg(x) + c) ,
                                                          σ (x)
which leads us to conclude H ′ is strictly increasing on (0, x∗ ) and (x∗ , 1) while strictly decreasing
on (x∗ , x∗ ). Furthermore, for any fixed y ∈ (0, 1), we have
                                 Z x                       Z x
                         ′             ′′         ′             2c
                       ψ (x) =       ψ (z)dz + ψ (y) = −        2
                                                                    dz + ψ ′ (y),
                                  y                         y σ (z)

                         WHEN SHOULD ONE STOP THE MOST EXCITING GAME?                                     17


which diverges by (3.4) since for x > y we have
         Z x              Z x            Z xZ x              Z xZ u
                1             x−z                   1                1
               2
                    dz ≥       2
                                    dz =        du 2    dz =        2
                                                                         dz du → ∞
           y σ (z)         y σ (z)        y   z   σ (z)       y  y σ (z)

for x → 1 by Fubini’s theorem. Hence, we have ψ ′ (1−) = −∞ and a similar argument shows
ψ ′ (0+) = ∞. As for H ′ we can write
                                                           ′         
                              ′       ′      ′       ′     g (x)
                            H (x) = g (x) − ψ (x) = ψ (x)          −1
                                                           ψ ′ (x)
and we want to show H ′ (0+) = −∞ and H ′ (1−) = ∞. We only consider the x → 0 case, the case
x → 1 being similar. Since g is concave with g(0) = 0 and g(x) > 0 for x ∈ (0, 1), g ′ (x) > 0 for
sufficiently small x > 0, and limx↘0 g ′ (x) exists. Suppose limx↘0 g ′ (x) < ∞. Then H ′ (0+) = −∞
follows from ψ ′ (x) → ∞. Conversely, if limx↘0 g ′ (x) = ∞, we consider
                                           g ′′ (x)   Lg(x)
                                             ′′
                                                    =       →0
                                           ψ (x)       −c
for x → 0 since Lg(0+)
                      ′= 0, which
                                 eventually converges monotonically by Assumption A.(iv). Thus,
                      g (x)
by L’Hôpital’s rule, ψ′ (x) − 1 → −1 eventually bounded away from 0 and thus, H ′ (0+) = −∞
and similarly H ′ (1−) = ∞.
   By the preceding facts we get that there exists a unique solution x ∈ (0, x∗ ) to the equation
H (x) = H ′ (x∗ ), and likewise a unique x ∈ (x∗ , 1) such that H ′ (x) = H ′ (x∗ ). For x̃ ∈ (x∗ , x∗ )
  ′

there exist two solutions to H ′ (x) = H ′ (x̃), one in (x, x∗ ) and one in (x∗ , x). Finally, a solution to
(5.10) cannot exist in [0, x) ∪ (x, 1]. We note that the solution to (5.10) must have A ∈ [x, x∗ ] and
B ∈ [x∗ , x] since if, say, A ∈ (x∗ , x∗ ) then
                                                                 Z x
                 cA (x) = (x − A)H ′ (A) + H(A) − H(x) =
                 W                                                   H ′ (A) − H ′ (y) dy > 0
                                                                    A

for x ∈ (A, x∗ ), which contradicts VbA (x) ≤ g(x). A similar argument holds for B. In particular we
must have A < B.
  To summarize our findings, we have that A ∈ [x, x∗ ] and B ∈ [x∗ , x] which are disjoint sets.
Defining the restrictions H := H|[x,x∗ ] and H := H|[x∗ ,x] we have two continuous convex functions
on disjoint compact domains. Thus, by Bisztriczky’s theorem, see [9], there exists exactly one
common supporting tangent line ℓ(x) := sx + r where
                                               H(B) − H(A)
                                           s=                  .
                                                   B−A
A sufficient condition for this tangent line of the restricted functions to be a tangent of the function
H, and hence be equal to the slope of H at A and B, is that A ∈ (x, x∗ ) and B ∈ (x∗ , x). Assume
for contradiction that ℓ supports H at x. Then
                                                s ≤ H ′ (x),                                         (5.12)
by convexity. If ℓ supports H at B ∈ (x∗ , x), then
                                     s = H ′ (B) > H ′ (x∗ ) = H ′ (x),
and if ℓ supports H at B = x, then
                                           s ≥ H ′ (x) > H ′ (x),
and both cases lead to a contradiction. Hence ℓ must support H at x∗ . However, this yields
                                        Z x∗                  Z x∗
               H(x∗ ) − H(x)        1          ′          1
           s=                  = ∗           H (y) dy > ∗          H ′ (x) dy = H ′ (x),
                   x∗ − x        x −x x                 x −x x

18                       WHEN SHOULD ONE STOP THE MOST EXCITING GAME?


which also contradicts (5.12). Analogous arguments rule out support at the endpoints x∗ , x∗ , and
x. Hence there exists a unique solution to (5.10) and (5.11) with A ∈ (x, x∗ ) and B ∈ (x∗ , x).
   Finally, we can also check the inequality constraint (5.5). Recall H ′ (A) − H ′ (x) has roots at A
and B, and some point x̃ ∈ (x∗ , x∗ ). Furthermore, it is strictly negative for x ∈ (A, x̃) and strictly
positive for x ∈ (x̃, B). Hence,
                                           Z x
                                 W
                                 cA (x) =      H ′ (A) − H ′ (y) dy < 0
                                                  A
for x ∈ (A, x̃], and similarly, for x ∈ [x̃, B)
                                                          Z B
                      W
                      cA (x) = W
                               cA (x) − W
                                        cA (B) = −                 H ′ (A) − H ′ (y) dy < 0.
                                                           x

By pasting to obey (5.6), we conclude VbA (·) solves the free-boundary problem uniquely, and hence
we are done with the first claim.
  For the latter claim, assume Lg(x0 ) ≥ −c and (5.2)–(5.7). Then, by Assumption A.(iv) and the
ODE (5.2), we have Lg(x) ≥ −c = LVbA (x) for x ∈ (A, B). Specifically, Assumption A.(iv) yields
that the inequality is strict for all x ∈ (A, B) \ {x0 }, that is, we have g ′′ (x) > VbA′′ (x) for a set with
positive measure. Thus,
                                           Z B             Z y           
                                                    ′              ′′
                      VA (B) = VA (A) +
                       b         b               VA (A) +
                                                  b              VA (z) dz dy
                                                                 b
                                            A                A
                                         Z B            Z y          
                                                ′             ′′
                               < g(A) +        g (A) +       g (z) dz dy = g(B),
                                            A              A

and hence (5.3) cannot hold at B, so we reach a contradiction.                                              □
  We can now verify that the solution to the free-boundary problem solves the optimal stopping
problem. The verification follows from the generalized Itô formula and a standard martingale
argument, see e.g. [28]. We provide the main steps below.
Theorem 5.2. The following holds for the optimal stopping problem in (5.1):
   (i) If Assumptions A.(i)-A.(iv) and Lg(x0 ) ≥ −c hold, then V ≡ g.
  (ii) Under Assumption A, the optimal solution is given by
                                    (
                                      VbA∗ (x), x ∈ (A∗ , B ∗ )
                            V (x) =
                                      g(x),     x ∈ [0, A∗ ] ∪ [B ∗ , 1],

        where VbA∗ (x) is given by (5.9), and A∗ and B ∗ form the unique solution pair to the equations
        (5.10) and (5.11).
Proof. For the case (i), we get Lg(x) ≥ −c for all x. Since c + Lg ≥ 0, the Lagrange formulation
gives W ≥ 0. Immediate stopping gives W ≤ 0, hence W = 0 and V = g. For the case (ii), instead
of working with V , we will verify using the Lagrange formulation of the problem. Let
                                                     Z τ                 
                                                                   x
                       W (x) := V (x) − g(x) = inf E      (c + Lg(Xu )) du ,
                                                      τ        0

where the equality follows from (3.8). The candidate solution is WA∗ (x) = VbA∗ (x) − g(x) for
x ∈ (A∗ , B ∗ ) and WA∗ (x) = 0 otherwise. By the change-of-variable formula with local time on
curves [27], and by the smooth fit, we have
                             Z t                                    Z t
               x
      WA∗ (Xt ) = WA∗ (x) +              x
                                 LWA∗ (Xs )1{Xsx ̸∈{A∗ ,B ∗ }} ds +     σ(Xsx )WA′ ∗ (Xsx )dBs . (5.13)
                                 0                                         0

                         WHEN SHOULD ONE STOP THE MOST EXCITING GAME?                                 19


Note that σ(x)WA′ ∗ (x) is globally bounded since A∗ and B ∗ are bounded away from {0, 1}, so the
                               Rt
local martingale term, Mt = 0 σ(Xsx )WA′ ∗ (Xsx )dBs , is a square-integrable martingale. Since we
consider stopping times with E[τ ] < ∞, we get E[Mτ ] = 0. Thus, by using (5.2) in (A∗ , B ∗ ) and
WA∗ (x) = 0 together with c + Lg(x) ≥ 0 for x ̸∈ (A∗ , B ∗ ) in (5.13), we get
                                   Z τ                 
                                                 x
                                 E      (c + Lg(Xu )) du ≥ WA∗ (x)
                                       0

for any τ ∈ T by taking expectation. Taking infimum, we arrive at W (x) ≥ WA∗ (x). Conversely,
plugging τ ∗ (x) = inf{t ≥ 0 : Xtx ̸∈ (A∗ , B ∗ )}, which satisfies E[τ ∗ (x)] < ∞, into (5.13), we have
                                         "Z ∗                         #
                                              τ (x)
                                                               x
                          WA∗ (x) = E               (c + Lg(Xu )) du ≥ W (x),
                                           0

by taking expectation.                                                                                □

  Thus, one-dimensional asymmetric versions of Theorems 4.1 and 4.2 also hold under the baseline
Assumption A given a constant running cost c. Similarly, an asymmetric version of Corollary 4.4
holds trivially while asymmetric versions of Corollary 4.3 and Theorem 4.5 can be shown by similar
arguments as for the inhomogeneous case below. The nonconstant running-cost case requires more
work, but the homogeneous infinite-horizon problem will be useful for comparison in multiple results
below.

                                     6. Inhomogeneous Problems
   In this section we will work under the extended Assumption B. We first tackle initial regularity
results for the value function to obtain estimates on the derivatives. Then we turn to regularity of
the optimal stopping boundary and finally we move on to the smooth fit and upgrade the regularity
of the optimal stopping boundary.
   It should first be noted that many regularity results have a local nature which in the temporal
coordinate is located in the open set (0, T ). To extend the result to hold on [0, T ) one may consider
an extension of the running cost c. Namely, it is not hard to see that for every ε > 0 there exists
an extension c̄ : [0, ∞) → (0, ∞) such that c̄(t + ε) = c(t) and the problem with the c̄ running
cost satisfies Assumption B. If VT denotes the original value function and V̄T +ε denotes the value
function with the running cost c̄ on an extended horizon, then
                                       VT (t, x) = V̄T +ε (t + ε, x).                              (6.1)
This means that if a regularity property can be shown on (0, T + ε) for general problems such as
V̄T +ε then the property specifically holds on [0, T ) for VT .

6.1. Properties of the value function. We first show that the infinite-horizon problem can be
realized as the limit of the finite-horizon problems, which in turn yields existence of an optimal
stopping time in the infinite-horizon problem.
Proposition 6.1. For every (t, x) ∈ S it holds that VT (t, x) ↘ V∞ (t, x) and τT∗ (t, x) ↗ τ∞
                                                                                            ∗ (t, x) as
                                  ∗
T ↗ ∞ with T > t. Furthermore, τ∞ is an optimal stopping time for (3.2).
Proof. It holds that T 7→ VT (t, x) is decreasing since the set of admissible stopping times is increas-
ing and similarly VT (t, x) ≥ V∞ (t, x) for all T > t. Furthermore, VT (t, x) ≥ 0 so a limit exists, say
V ∞ (t, x), thus V ∞ (t, x) ≥ V∞ (t, x). Now fix an ε > 0 and take τ ∈ T such that
                                Z τ                      
                                                       x
                              E       c(t + u) du + g(Xτ ) ≤ V∞ (t, x) + ε.
                                 0

20                       WHEN SHOULD ONE STOP THE MOST EXCITING GAME?


For each T , τ ∧ (T − t) is admissible for the VT problem. Hence,
                                      "Z                                        #
                                          τ ∧(T −t)
                                                                     x
                        VT (t, x) ≤ E               c(t + u) du + g(Xτ ∧(T −t) ) .
                                               0

Since τ and τ ∧ (T − t) are in T , monotone convergence yields the limit of the integral term, while
dominated convergence yields the limit of the g term by the path continuity of X x and g(Xτx ) = 0
on the event {τ = ∞}. Hence, taking limsup, we get
                               V ∞ (t, x) = lim sup VT (t, x) ≤ V∞ (t, x) + ε,
                                                   T →∞

and letting ε → 0, we arrive at VT ↘ V∞ pointwise. Define the extended stopping and continuation
sets
                          D̂T := DT ∪ ([T, ∞) × (0, 1)),    CˆT := S \ D̂T .
From the monotonicity it is clear that a limit exists, D̂T ↘ D∞ , and CˆT ↗ C ∞ . Furthermore, the
limits are closed and open, respectively. The monotonicity also yields a limit τT∗ (t, x) ↗ τ ∞ (t, x)
since
                        T 7→ τT∗ (t, x) = inf{s ≥ 0 : (t + s, Xsx ) ∈ DT } ∧ (T − t)
                                         = inf{s ≥ 0 : (t + s, Xsx ) ∈ D
                                                                       bT }

is increasing pathwise. It holds that
                τ ∞ (t, x) = lim τT∗ (t, x) ≤ τD∞ (t, x) := inf{s ≥ 0 : (t + s, Xsx ) ∈ D∞ }.
                            T →∞

For the converse, we make the following pathwise argument. Take any r < τD∞ . Then
                                        Kr := {(t + s, Xsx ) : 0 ≤ s ≤ r}
is a compact subset of C ∞ since Xsx ∈ (0, 1) for finite times and the paths are continuous. Since
C ∞ is a union of increasing open sets,
                                                      CˆT ,
                                                  [
                                          C∞ =
                                                           T >t

there exists some T0 > t + r such that for all T > T0 it holds that Kr ⊆ CˆT . From this, we conclude
that τT∗ (t, x) > r for all T > T0 . Since r was arbitrary, we can arrive at
                                   τ ∞ (t, x) = lim τT∗ (t, x) ≥ τD∞ (t, x).
                                                    T ↗∞

In total, we have τ ∞ = τD∞ .
   We need to identify the limit of the stopping times with the proposed optimal stopping time for
the infinite-horizon problem given in (3.16). To this end, note that since V∞ ≤ VT , D ⊆ D      bT for all T ,
               ∞                                   ∞
and so D ⊆ D . For the converse, if (t, x) ∈ D , then (t, x) ∈ D   bT for all T > t, i.e. (t, x) ∈ DT , thus
VT (t, x) = g(x). But then, by the convergence of the value function, g(x) = VT (t, x) → V∞ (t, x).
Thus (t, x) ∈ D and so in total D = D∞ which yields τ ∞ (t, x) = τ∞    ∗ (t, x).
                          ∗
   Lastly, to show that τ∞ (t, x) is an optimal stopping time, we first show that τ∞      ∗ (t, x) ∈ T . For

finite T > t, we have          "Z ∗                    #
                                   τT (t,x)
                            E               c(t + u) du ≤ VT (t, x) ≤ ∥g∥∞ .
                                    0

Using monotone convergence, we have
                                "Z ∗                    #
                                    τ∞ (t,x)
                              E              c(t + u) du ≤ ∥g∥∞ ,
                                           0

                           WHEN SHOULD ONE STOP THE MOST EXCITING GAME?                                            21


and so τ∞∗ (t, x) ∈ T by Proposition 3.4. To show that the stopping time achieves optimality, we

utilize monotone convergence as above and dominated convergence on the bounded g to get
                                                "Z ∗                                    #
                                                   τ∞ (t,x)
                  V∞ (t, x) = lim VT (t, x) = E             c(t + u) du + g(Xτx∞
                                                                               ∗ (t,x) ) .
                                T →∞                     0
      ∗ (t, x) is admissible and attains the infinite-horizon value as claimed.
Thus τ∞                                                                                                            □
  Next, we show a technical lemma for the spatial concavity of the value function in (t, x) coordi-
nates.
Lemma 6.2. For every t ∈ [0, T ) the map x 7→ VT (t, x) is concave on [0, 1] for T ≤ ∞.
Proof. Consider first T < ∞. If t = T , then VT (t, x) = g(x), hence concave. Fix a t ∈ [0, T ). We
first give a probabilistic proof that for deterministic times the transition semigroup operator on
X x preserves concavity. Let (Ps )s≥0 denote the transition semigroup of the Markov process X x ,
defined by
                                            Ps f (x) = E[f (Xsx )]
for appropriate test functions f .
   Let Zsx := ∂x Xsx . By Assumption B.(v), (Zsx )s∈[0,T ] is a true exponential martingale and E[Zsx ] =
1 for all x ∈ (0, 1) and s ∈ [0, T ]. Assume f ∈ Cb1 ([0, 1]). Let x ∈ (0, 1) and take h ∈ [0, 1 − x). The
integral remainder formula yields
                                                       Z 1
                             f (Xtx+h ) − f (Xtx ) = h     f ′ (Xtx+rh )Ztx+rh dr
                                                             0
and so the difference quotient of the semigroup operator is given by
                                                   Z 1
                         Pt f (x + h) − Pt f (x)
                                                 =     E[f ′ (Xtx+rh )Ztx+rh ]dr,                               (6.2)
                                    h               0
by Fubini since f ′ is bounded and Zty is positive and has expectation 1. Fix an r ∈ [0, 1]. Then
    E|f ′ (Xtx+rh )Ztx+rh − f ′ (Xtx )Ztx | ≤ ∥f ′ ∥∞ E|Ztx+rh − Ztx | + E[|f ′ (Xtx+rh ) − f ′ (Xtx )|Ztx ].   (6.3)
The first term goes to 0 by Scheffé’s lemma since y 7→                Zty
                                                                is almost surely continuous, Z y is
                 x+rh
positive, and E[Zt    ] = E[Ztx ] = 1. The second term goes to 0 by dominated convergence since
f is bounded and y 7→ f ′ (Xty ) is almost surely continuous. Hence
 ′

                                     E[f ′ (Xtx+rh )Ztx+rh ] → E[f ′ (Xtx )Ztx ],
for any r ∈ [0, 1]. Then, by another application of dominated convergence, and a symmetric
argument for the left difference quotient, we get
                                          ∂x (Pt f )(x) = E[f ′ (Xtx )Ztx ].                                    (6.4)
  As argued above, Z x is a likelihood process and thus Girsanov’s theorem induces a new measure
Qx on Ft by
                                                dQx
                                                       = Ztx ,
                                                 dP Ft
where                                                 Z s
                                           Wsx = Bs −     σ ′ (Xux ) du
                                                             0
for s ∈ [0, t] is a Qx –Brownian motion. The process X x satisfies X0x = x and
                                   dXsx = σ ′ (Xsx )σ(Xsx ) ds + σ(Xsx ) dWsx ,
and (6.4) becomes
                                                                 x
                                            ∂x Pt f (x) = EQ [f ′ (Xtx )].                                      (6.5)

22                      WHEN SHOULD ONE STOP THE MOST EXCITING GAME?


Let Y x = (Ytx )t∈[0,T ] be the unique strong solution, on some Wiener space (Ω, G, G, Q) carrying a
Brownian motion W = (Wt )t∈[0,T ] , of
                                 dYtx = σ ′ (Ytx )σ(Ytx )dt + σ(Ytx )dWt ,
with Y0x = x. Then, since the law of X x under Qx is equal to the law of Y x under Q, we can write
(6.5) as
                                        ∂x Pt f (x) = EQ [f ′ (Ytx )].
By the comparison principle, see e.g. [21], we have that x 7→ Ytx is increasing almost surely. If f
is concave, then x 7→ f ′ (Ytx ) is almost surely decreasing, and hence x 7→ ∂x Pt f (x) is decreasing.
Therefore, we conclude x 7→ Pt f (x) is concave.
   Next, assume f is concave with 0 ≤ f (x) ≤ g(x) for x ∈ [0, 1]. There exists a sequence (fn )n∈N ⊂
Cb1 ([0, 1]) of concave functions such that fn → f uniformly. By the triangle inequality, we have
                                    ||Pt fn − Pt f ||∞ ≤ ||fn − f ||∞ ,
so Pt fn → Pt f uniformly. Noting that uniform convergence respects concavity, we have x 7→ Pt f (x)
is concave on (0, 1). Since f is bounded between 0 and g, and g(x) = 0 if and only if x ∈ {0, 1}, it
holds that x 7→ Pt f (x) is concave on [0, 1].
   Next, we will upgrade this to hold for stopping times. Specifically, we first prove this for discrete
stopping times in the Bermudan approximation. Define for n ∈ N the dyadic Bermudan version of
(3.15), namely, VTn (t, x) := vTn (0, x) where
                                               Z τ                           
                           n                                              x
                          vT (k, x) := inf E        c(t + k∆ + u) du + g(Xτ )
                                     τ ∈TTn,k
                                           −t     0

for k = 0, . . . , 2n , where ∆ = (T − t)2−n and TTn,k  −t is the set of stopping times taking values in
                 n                           n        n,0
{0, ∆, . . . , (2 − k)∆}. We will denote TT −t := TT −t for simplicity. By the strong Markov property
and the fact that the running cost is deterministic, the dynamic programming principle implies
                                           Z ∆                                        
                     vTn (k, x) = min g(x),     c(t + k∆ + u) du + P∆ vTn (k + 1, ·)(x)
                                           0
for k = 0, . . . , 2n − 1 with vTn (2n , x) = g(x). We proceed to prove concavity of x 7→ vTn (k, x)
by backward induction. At k = 2n concavity holds by concavity of g. For k < 2n , assume
x 7→ vTn (k + 1, x) is concave. Then P∆ vTn (k + 1, ·)(x) is concave and adding the running cost
preserves the concavity. The pointwise minimum of two concave functions is concave. Hence
x 7→ vTn (k, x) is concave. By backward induction, it then holds that x 7→ vTn (k, x) is concave for
any k ∈ {0, 1, . . . , 2n }, and so x 7→ VTn (t, x) is concave.
   Next, we pass from the Bermudan approximation to the continuous-time problem. Since TTn−t ⊆
  n+1
TT −t ⊆ TT −t , we have
                                       VTn (t, x) ≥ VTn+1 (t, x) ≥ VT (t, x)
for x ∈ [0, 1]. Hence, for each x, the limit
                                       V T (t, x) := lim VTn (t, x)
                                                      n→∞

 exists and satisfies V T (t, x) ≥ VT (t, x). To prove the converse, fix τ ∈ TT −t and define the dyadic
 approximation τn := inf{k∆n : k∆n ≥ τ } ∧ (T − t) where ∆n := (T − t)2−n . Then τn ∈ TTn−t
Rgives τn ↘ τ almost surely. Since X x has continuous paths and the integrated cost, u 7→ Ft (u) :=
   u
  0 c(t + r)dr, is continuous, we have
                                  Ft (τn ) + g(Xτxn ) → Ft (τ ) + g(Xτx ),
and dominated convergence yields
             V T (t, x) = lim VTn (t, x) ≤ lim E Ft (τn ) + g(Xτxn ) = E [Ft (τ ) + g(Xτx )] .
                                                                   
                         n→∞               n→∞

                           WHEN SHOULD ONE STOP THE MOST EXCITING GAME?                                      23


Since τ ∈ TT −t was arbitrary, taking the infimum over τ yields
                                             V T (t, x) ≤ VT (t, x).
Thus VTn (t, x) ↘ VT (t, x) pointwise as n → ∞. Pointwise limits of concave functions preserve
concavity, and hence x 7→ VT (t, x) is concave.
   For T = ∞, we use the pointwise convergence from Proposition 6.1 and conclude x 7→ V∞ (t, x)
is concave.                                                                                  □
  From concavity, we get local Lipschitz regularity. However, we will need explicit Lipschitz bounds
and a probabilistic representation of the derivative in finite horizon, when it exists. When g ′ is
bounded, under Assumption B.(iii).(a), the argument in the proof of Lemma 6.2 yielding (6.4) gives
the representation by exchanging t with a bounded stopping time. In the case of unbounded g ′ the
argument is less clear. To this end, we prove the following lemma.
Lemma 6.3. Let [A, B] ⊂ (0, 1) and T1 < ∞ be given. For any ε > 0 such that [A−ε, B+ε] ⊂ (0, 1),
there exists a δ > 0 such that for all x, y ∈ [A, B] with |x − y| < δ it holds that
                                                 |Xtx − Xty | ≤ ε
for t ≤ inf{s ≥ 0 : Xsx ̸∈ (A, B)} ∧ T1 .
Proof. We write
                      x̃ := Ψ(x),       ỹ := Ψ(y),         Ã := Ψ(A),            B̃ := Ψ(B).
Define                                                      Z t
                            Dt := Ltx̃ − Ltỹ = x̃ − ỹ +         (µ(Lsx̃ ) − µ(Lsỹ )) ds.
                                                              0
Let ε̃ > 0 be such that [Ã − ε̃, B̃ + ε̃] ⊂ Ψ((0, 1)) and consider ρ̃ = inf{s ≥ 0 : Lsx̃ ̸∈ [Ã, B̃] or Lsỹ ̸∈
[Ã − ε̃, B̃ + ε̃]} ∧ T1 . Then, for t ≤ ρ̃, we have
                                         Z t                                        Z t
                                                 x̃       ỹ
                     |Dt | ≤ |x̃ − ỹ| +     |µ(Ls ) − µ(Ls )| ds ≤ |x̃ − ỹ| + Kε̃     |Ds | ds,
                                       0                                                 0
where Kε̃ is a uniform Lipschitz constant for µ on [Ã − ε̃, B̃ + ε̃]. By Grönwall’s inequality, we have
                                     |Dt | ≤ |x̃ − ỹ|etKε̃ ≤ |x̃ − ỹ|eT1 Kε̃ .
So in total, we get
              |Xtx − Xty | ≤ KΨ−1 |Ltx̃ − Ltỹ | ≤ KΨ−1 |x̃ − ỹ|eT1 Kε̃ ≤ KΨ−1 KΨ eT1 Kε̃ |x − y|
for t ≤ ρ̃, where KΨ and KΨ−1 are Lipschitz constants for Ψ and Ψ−1 . Taking
                                                 
                                               ε      1 −T1 Kε̃
                                δ ≤ min ε̃,              e
                                             KΨ−1 KΨ
proves the claim.                                                                                            □
  Importantly, for a given ε > 0, the constant δ > 0 appearing in Lemma 6.3 can be chosen
independently of the sample path.
Proposition 6.4. Let T < ∞. For every t ∈ [0, T ] the map x 7→ VT (t, x) is Liploc ((0, 1)). Specifi-
cally, for the optimal stopping time τ ∗ := τT∗ (t, x),
                                   ∂x VT (t, x) = E g ′ (Xτx∗ )∂x Xτx∗ ,
                                                                     
                                                                                               (6.6)
for almost every x ∈ (0, 1). In particular, for x, y ∈ [a, b] ⊂ (0, 1),
                                    |VT (t, x) − VT (t, y)| ≤ Kspace |x − y|,                             (6.7)
where Kspace   := ∥g ′ ∥
                    ∞ under Assumption B.(iii).(a), and there exists an interval [A, B] ⊂ (0, 1)
independent of t and T such that Kspace := ∥g ′ ∥L∞ ([a,b]∪[A,B]) < ∞ if Assumption B.(iii).(b) holds.

24                        WHEN SHOULD ONE STOP THE MOST EXCITING GAME?


Proof. By Lemma 6.2, we get that x 7→ VT (t, x) is Liploc ((0, 1)) since it is concave. We would
like to repeat the arguments above from the proof of (6.4). If Assumption B.(iii).(a) holds, then
the argument leading to (6.4) extends to every bounded stopping time τ ∈ TT −t . Indeed, by joint
continuity of the stochastic flow, the integral remainder formula gives the stopping time equivalent
of (6.2),
                        1 h                      i Z 1 h                         i
                                  x+h
                          E g(Xτ ) − g(Xτ ) = x
                                                          E g ′ (Xτx+rh )Zτx+rh dr.
                        h                              0
Arguing as in (6.3), where E[Zτx+rh ] = E[Zτx ] = 1 by optional sampling on bounded stopping times,
we arrive at
                                      ∂x E[g(Xτx )] = E g ′ (Xτx )Zτx ,
                                                                    
                                                                                               (6.8)
             ′
given that g is bounded as assumed in Assumption B.(iii).(a).
   Thus, if (t, x) ∈ ST and x + h ∈ [0, 1],
                                                          h                       i
                           VT (t, x + h) − VT (t, x) ≤ E g(Xτx+h  ∗  ) − g(Xτx∗ )
where τ ∗ := τT∗ (t, x) since τ ∗ is admissible for the problem with initial data (t, x + h). Similarly, if
x − h ∈ [0, 1], then                                      h                   i
                            VT (t, x) − VT (t, x − h) ≥ E g(Xτx∗ ) − g(Xτx−h
                                                                          ∗  )
since τ ∗ is admissible for the problem with initial data (t, x − h). Dividing by h and taking limits,
utilizing (6.8), we get
                              ∂x+ VT (t, x) ≤ E[g ′ (Xτx∗ )∂x Xτx∗ ] ≤ ∂x− VT (t, x)             (6.9)
since the left and right derivatives exist by concavity. This in turn yields (6.6) when the derivative
exists.
   Now assume Assumption B.(iii).(b) and g ′ is unbounded. Then, letting c := inf t≥0 c(t) > 0 and
considering the homogeneous infinite-horizon problem
                                                     Z τ                   
                                                                         x
                                     V (x) := inf E         c du + g(Xτ )
                                             τ      0
                                    ∗    ∗
which has the continuation set (A , B ) given by Theorem 5.2, it holds that V (x) ≤ VT (t, x) for all
(t, x) ∈ ST so VT (t, x) = g(x) for all t and T if x ̸∈ (A∗ , B ∗ ). Specifically, in (3.15) it is enough to
consider stopping times where τ ∈ TT −t with
                                τ ≤ inf{u ≥ 0 : Xux ̸∈ (A∗ , B ∗ )} ∧ (T − t),
and hence, by Lemma 6.3, for small enough h > 0 and all u ≤ τ , we have Xux+rh ∈ [A∗ −ε, B ∗ +ε] ⊂
(0, 1) for some ε > 0 and so |g ′ (Xτx+rh )| < ∥g ′ ∥L∞ ([A∗ −ε,B ∗ +ε]) for all r ∈ [0, 1] if x ∈ (A∗ , B ∗ ).
Thus, by boundedness, and since we consider bounded stopping times, we can also apply the
admissibility arguments from (6.9) and from the proof of (6.4) to this case and get (6.6) for points
of differentiability.
   For the Lipschitz bound, we first take t ≤ T , x and x + h in (A∗ , B ∗ ) for some h > 0, and let
τ := τT∗ (t, x). Since τ ∗ is admissible for initial data (t, x + h), we have
 ∗

    VT (t, x + h) − VT (t, x)   1 h                      i Z 1 h                            i
                                          x+h         x
                              ≤ E g(Xτ ∗ ) − g(Xτ ∗ ) =           E g ′ (Xτx+rh
                                                                             ∗   )∂x Xτx+rh
                                                                                        ∗     dr ≤ Kspace ,
                h               h                               0
by Fubini and since |g ′ (Xτx+rh
                             ∗   )| < Kspace , ∂x Xτx+rh
                                                     ∗      > 0, and E[∂x Xτx+rh
                                                                               ∗   ] = 1 by Assumption B.(v)
since τ ∗ ≤ T − t. Similarly τh∗ := τT∗ (t, x + h) is admissible for initial data (t, x) so
   VT (t, x + h) − VT (t, x)   1 h                         i Z 1 h                           i
                                                                        ′
                             ≥ E g(Xτx+h  ∗   ) − g(X  x
                                                        ∗
                                                       τh )  =     E  g   (X x+rh
                                                                            τh∗   )∂  X x+rh
                                                                                     x τ∗      dr ≥ −Kspace .
               h               h          h
                                                                 0                       h

Taking limsup and liminf, respectively, we get
                                           |∂x+ VT (t, x)| ≤ Kspace ,

                         WHEN SHOULD ONE STOP THE MOST EXCITING GAME?                                   25


where ∂x+ denotes the right derivative. This bound indeed holds for all x ∈ [a, b] by the definition
of Kspace and VT (t, x) = g(x) if x ̸∈ (A∗ , B ∗ ) given Assumption B.(iii).(b). A similar argument
for the left derivative gives (6.7) as claimed. By the same method, we can achieve the bound
Kspace = ∥g ′ ∥∞ under Assumption B.(iii).(a).                                                     □
   In the proof, we had to split the cases of Assumption B.(iii).(a) and B.(iii).(b) since we wanted
the Lipschitz constant to be independent of the time horizon. But we may use the same trick
to bound by a homogeneous infinite-horizon problem under either of the two assumptions to get
a horizon-dependent estimate of the problem. That is, for finite T , define cT := inf t≤T c(t) and
consider the associated homogeneous infinite-horizon problem denoted by V (·; T ). It holds that
                                             V (x; T ) ≤ VT (t, x),                                 (6.10)
and so the stopping set of V (·; T ) is contained in the stopping set of VT . This in turn implies that
                                       Xsx ∈ [A∗ (T ), B ∗ (T )] ⊂ (0, 1),                          (6.11)
provided x ∈ [A∗ (T ), B ∗ (T )], for all s ≤ τT∗ (t, x), when A∗ (T ) and B ∗ (T ) denote the optimal
stopping boundaries for V (x; T ) given in Theorem 5.2, and τT∗ (t, x) denotes the optimal stopping
time of VT .
  Using this, we can translate Proposition 6.4 into the Lagrange-formulated problem.
Corollary 6.5. Let T < ∞. For every t ∈ [0, T ] the map x 7→ WT (t, x) is Liploc ((0, 1)). Specifically,
for the optimal stopping time τ ∗ := τT∗ (t, x),
                                              "Z ∗                        #
                                                 τ
                           ∂x WT (t, x) = E        ∂x Xux ∂x (Lg)(Xux ) du ,
                                                    0

for almost every x ∈ (0, 1). In particular, for x, y ∈ [a, b] ⊂ (0, 1),
                                 |WT (t, x) − WT (t, y)| ≤ 2Kspace |x − y|,                         (6.12)
where Kspace is defined in Proposition 6.4.
Proof. Since WT (t, x) = VT (t, x) − g(x), (6.12) follows from (6.7) by the triangle inequality in a
neighborhood as in Proposition 6.4. Assume (t, x) is a point of differentiability for VT . Then
                              ∂x WT (t, x) = E g ′ (Xτx∗ )∂x Xτx∗ − g ′ (x).
                                                                

Let f (x, z) := g ′ (x)z, and define
                                                   σ 2 (x)        (σ ′ (x)z)2
                            A := σ ′ (x)σ(x)z∂xz +         ∂xx +              ∂zz .
                                                      2                 2
Using (6.11), we see that f restricted to [A∗ (T ), B ∗ (T )] is in the domain of A. Since τ ∗ is finite,
we may apply Dynkin’s formula to obtain
                            "Z ∗                         #      "Z ∗                            #
                               τ                                    τ
                                 A g ′ (Xux )∂x Xux du = E               ∂x Xux ∂x (Lg)(Xux ) du ,
                                                   
           ∂x WT (t, x) = E
                                 0                                    0

where the second equality follows by direct computation.                                                □
   We now turn to the time derivative, where we also want a probabilistic expression for the deriv-
ative in the infinite-horizon case, when it exists. Recall the exponential growth condition on the
running cost from Assumption A.(ii).
Proposition 6.6. For any T ≤ ∞ and x ∈ [0, 1], it holds that t 7→ VT (t, x) is Liploc ([0, T )).
Specifically, at points of differentiability it holds that
              E[c(t + τ ∗ )] − c(t) ≤ ∂t VT (t, x) ≤ E[c(t + τ ∗ )] − c(t) + K ′′ P(τ ∗ = T − t),   (6.13)

26                       WHEN SHOULD ONE STOP THE MOST EXCITING GAME?


for T < ∞, where τ ∗ := τT∗ (t, x) is the optimal stopping time and K ′′ := ∥Lg∥∞ , and
                                                           ∗
                                   ∂t V∞ (t, x) = E[c(t + τ∞ (t, x))] − c(t),                             (6.14)
when T = ∞, with the convention c(t + ∞) := 0, which is well-defined. In particular, for T ≤ ∞
and |s − t| ≤ 1,
                             |VT (t, x) − VT (s, x)| ≤ Ktime |s − t|,                     (6.15)
where Ktime := K ′ ∥g∥∞ + K ′′ .
Proof. We first take T < ∞. If x ∈ {0, 1}, then the statement holds since τT∗ (t, x) = 0 almost
surely, so fix any x ∈ (0, 1). We will show the result through the Lagrange-formulated problem WT
defined in (3.8). We will first prove (6.13) by bounding the left and right derivatives from below
and above, respectively.
   Let t ∈ (0, T ) and h > 0 such that t − h ≥ 0, and assume, for simplicity, that h ≤ 1. Denote the
optimal stopping time by τ ∗ := τT∗ (t, x). Then τ ∗ is admissible for the problem with initial data
(t − h, x). We have
                                "Z ∗                            #     "Z ∗ Z                          #
                                    τ                                     τ    1
WT (t, x) − WT (t − h, x)             c(t + u) − c(t − h + u)
                            ≥E                                du = E             c′ (t + u − rh) dr du ,
             h                    0              h                      0    0

by the fundamental theorem of calculus. By (3.7), we have
                                    |c′ (t + u − rh)| ≤ K ′ c(t + u),
                                        R τ∗
and since τ ∗ ∈ TT −t ⊂ T , we have E[ 0 c(t + u) du] < ∞, and
                                  Z 1
                                        c′ (t + u − rh) dr → c′ (t + u)
                                         0
as h ↘ 0, we can apply dominated convergence theorem to get
                                            "Z ∗               #
                                                τ
               WT (t, x) − WT (t − h, x)
       lim inf                           ≥E       c′ (t + u) du = E[c(t + τ ∗ )] − c(t).                  (6.16)
         h↘0               h                  0

For the upper bound on the right derivative we let t ∈ (0, T ) and h ∈ (0, 1] such that t + h ≤ T .
We note that τ ∗ may be inadmissible for the problem with initial data (t + h, x). Thus let uh =
T − (t + h) and consider the stopping time τ ∗ ∧ uh . First, by the strong Markov property, the
dynamic programming principle for the Lagrange-formulated problem yields
                         "Z ∗                                                         #
                            τ ∧uh
                                                 x                                x
                                                    
           WT (t, x) = E          c(t + u) + Lg(Xu ) du + 1{τ ∗ >uh } WT (T − h, Xuh ) ,
                              0

and hence
                                  "Z                                                                        #
                                         τ ∗ ∧uh
                                                   c(t + h + u) − c(t + u) du − 1{τ ∗ >uh } WT (T − h, Xuxh ) .
                                                                           
 WT (t + h, x) − WT (t, x) ≤ E
                                     0

For any y ∈ (0, 1), it holds that
                                                               Z h           
                               1               1
                          0 ≤ − WT (T − h, y) ≤ E                     ∥Lg∥∞ du = K ′′
                               h               h                 0

since −c(u) ≤ 0 for all u ≥ 0 and thus
                                    "Z ∗                               #
                                        τ ∧uh Z 1
      WT (t + h, x) − WT (t, x)
                                ≤E                c′ (t + u + rh) dr du + K ′′ P(τ ∗ > uh ).              (6.17)
                  h                   0        0

                              WHEN SHOULD ONE STOP THE MOST EXCITING GAME?                                              27


Since uh ↗ T − t and
                               Z 1
                                     1{u≤uh } c′ (t + u + rh)dr → 1{u≤T −t} c′ (t + u),
                                0
by dominated convergence, we get
                                                             "Z                                 #
                                                                       τ∗
                 WT (t + h, x) − WT (t, x)
         lim sup                           ≤E                               c′ (t + u) du + K ′′ P(τ ∗ = T − t).    (6.18)
           h↘0               h                                     0

Thus, if (t, x) is a point of differentiability, we have (6.13) by (3.8) since g(x) is independent of t.
   To prove the local Lipschitz property we need to bound the right and left derivatives from above
and below, respectively. For the left derivative let again t ∈ (0, T ) and h ∈ (0, 1] such that t−h ≥ 0.
Let τh∗ := τT∗ (t − h, x), then τh∗ ∧ (T − t) is admissible for the problem with initial data (t, x). Hence,
similar to (6.17), we get
                                          "Z ∗                                    #
                                               τh ∧(T −t) Z 1
        WT (t, x) − WT (t − h, x)
                                     ≤E                       c (t + u − rh) dr du + K ′′ P(τh∗ > T − t).
                                                               ′
                     h                       0             0

By (3.7), we get
     "Z ∗                                    #    "Z ∗                                               #
          τh ∧(T −t) Z 1                             τh ∧(T −t) Z 1
                          ′                                          ′
   E                     c (t + u − rh) dr du ≤ E                   c ((t − h + u) + (1 − r)h) dr du
          0           0                                                 0                   0
         "Z ∗                                            #             "Z                            #
            τ ∧(T −t) Z 1
                  h                                                              τh∗
     ′                                                         ′
 ≤K E                         c(t − h + u) dr du ≤ K E                                 c(t − h + u) du ≤ K ′ ∥g∥∞
              0           0                                                  0

since (1 − r)h ≤ 1 and
                                    "Z                             #
                                           τT∗ (s,y)
                              0≤E                      c(s + u) du ≤               sup VT (s, y) ≤ ∥g∥∞
                                       0                                     (s,y)∈ST

for any s ∈ [0, T ). Thus, since P(τh∗ > T − t) ≤ 1, and recalling Ktime = K ′ ∥g∥∞ + K ′′ , we have
                    "Z ∗                                   #
                       τh ∧(T −t) Z 1
                 E                    c′ (t + u − rh) dr du + K ′′ P(τh∗ > T − t) ≤ Ktime .      (6.19)
                          0              0

Similarly, for the right derivative, letting τh∗ := τT∗ (t + h, x), we have
                                             "Z ∗ Z                             #
                                                   τh    1
              WT (t + h, x) − WT (t, x)
                                         ≥E                c′ (t + u + rh) dr du ≥ −K ′ ∥g∥∞ ,                      (6.20)
                          h                      0     0

by (3.7). Combining (6.16),(6.18), (6.19), and (6.20), we get
                                         |WT (t, x) − WT (s, x)| ≤ Ktime |s − t|,
for |s − t| ≤ 1, which again is equivalent to (6.15) by (3.8) since g(x) is independent of t. Using the
argument around (6.1), we can extend the conclusion to t = 0.
    If T = ∞, then the inadmissibility corrections can be ignored in the proof above. Hence for
the infinite-horizon problem, we get (6.14) almost everywhere and (6.15). Note that this derivative
                          ∗ (t, x) = ∞ with positive probability, then c(s) → 0 as s → ∞ because
is well-defined since if τ∞
  ∗
τ∞ (t, x) ∈ T .                                                                                      □
  Combining Propositions 6.4 and 6.6, we get that (t, x) 7→ VT (t, x) is locally Lipschitz.
Theorem 6.7. The function (t, x) 7→ VT (t, x) is Liploc (ST ) for T ≤ ∞.

28                            WHEN SHOULD ONE STOP THE MOST EXCITING GAME?


Proof. First, let T < ∞ and consider (tn , xn ) → (t, x) ∈ [0, T ) × (0, 1) such that |tn − t| < 1 and
xn ∈ [a, b] ⊂ (0, 1) for all n ∈ N. By (6.15) and (6.7), we have
     |VT (tn , xn ) − VT (t, x)| ≤ |VT (tn , xn ) − VT (t, xn )| + |VT (t, xn ) − VT (t, x)|
                                ≤ Ktime |tn − t| + Kspace |xn − x| ≤ 2(Ktime + Kspace )∥(tn , xn ) − (t, x)∥2 ,
which, we note, is uniform in T . Thus, for the infinite-horizon problem we have
         |V∞ (t, x) − V∞ (s, y)| = lim |VT (t, x) − VT (s, y)| ≤ 2(Ktime + Kspace )∥(t, x) − (s, y)∥2 ,
                                      T →∞

by Proposition 6.1 and so we are done.                                                                            □

   With the Lipschitz regularity of the value function obtained in this section we are able to
strengthen the pointwise convergence result of Proposition 6.1.
Corollary 6.8. For every I = [t1 , t2 ] ⊂ [0, ∞) and J = [a, a] ⊂ (0, 1) it holds that
                                                        VT → V∞
uniformly on I × J for T → ∞.

Proof. Proposition 6.1 yields pointwise monotone convergence, so Dini’s theorem yields the result
since (t, x) 7→ V∞ (t, x) is continuous by Theorem 6.7.                                        □

  The conclusions of Proposition 6.4 and 6.6, and Theorem 6.7 can be directly translated into the
Lamperti-transformed problem since Ψ−1 is locally regular. We present the result needed for the
Lagrange formulation of the Lamperti-transformed problem on finite horizon.

Corollary 6.9. Let T < ∞. The function (t, l) 7→ W̃T (t, l) is Liploc (S̃T ). Specifically, at points of
differentiability it holds that
                                                  "Z ∗                         #
                                                     τ̃
                                                            l            l
                                ∂l W̃T (t, l) = E       ∂l Lu ∂l (L̃g̃)(Lu ) du                   (6.21)
                                                          0

where τ̃ ∗ := τ̃T∗ (t, l) is the optimal stopping time, and

                  E[c(t + τ̃ ∗ )] − c(t) ≤ ∂t W̃T (t, l) ≤ E[c(t + τ̃ ∗ )] − c(t) + K ′′ P(τ̃ ∗ = T − t),   (6.22)
where K ′′ is defined in Proposition 6.6.

Proof. The first two claims hold by applying the chain rule to Theorem 6.7 and Corollary 6.5. The
latter holds by Proposition 6.6.                                                               □

  The bounds on the time derivative in (6.13) and (6.22) are useful for the analysis below. However,
we can in fact get an exact stochastic representation for the time derivative in the finite-horizon
case as well, by a technique similar to [22].

Theorem 6.10. Let T < ∞. It holds that
 ∂t VT (t, x) =E[c(t + τ ∗ )] − c(t)                                                                   (6.23)
                            "                           (Z ∗                              ∗
                                                                                                       )#
                                                            τ                           τ
                    1                    1 ′ x
                                                                                     Z
                                     ∗ ∗            x         σ ′ (Xsx )σ(Xsx )             σ(Xsx )
               −        E c(t + τ )τ − g (Xτ ∗ )∂x Xτ ∗             ∂x Xsx      ds −        ∂x Xsx dBs     ,
                  T −t                   2                0                           0

for almost every (t, x) ∈ ST where τ ∗ := τT∗ (t, x).

                          WHEN SHOULD ONE STOP THE MOST EXCITING GAME?                                         29

                                                     (T −t)
Proof. Take any (t, l) ∈ S̃T . Let T[0,1] denote the set of stopping times with respect to the
filtration (Fs(T −t) )s∈[0,1] . Then
                                    Z τ                       
                                                           l
              ṼT (t, l) = inf E         c(t + u) du + g̃(Lτ )                           (6.24)
                           τ ≤T −t    0
                                      "Z                         #
                                                    θ(T −t)
                      =       inf       E                     c(t + u) du + g̃(Llθ(T −t) )                 (6.25)
                              (T −t)
                          θ∈T[0,1]              0
                                            Z θ
                                                                                    √           √      
                                                                                            t,l/ T −t
                      =       inf       E            (T − t)c(t + (T − t)u) du + g̃( T − tYθ          )    (6.26)
                               (T −t)
                          θ∈T[0,1]              0
               √
              i T −t √
and Yst,i := Ls(T −t) / T − t, which solves
                                             √        √
                                         Z s
                             Yst,i = i +       T − tµ( T − tYut,i ) du + Wst
                                                      0
                          √
where Wst := Bs(T −t) /       T − t, so (Wst )s∈[0,1] is a Brownian motion.
                                                                         There is a one-to-one corre-
spondence between the optimal stopping times of (6.24) and (6.26).
  Consider a new Wiener space (Ω, G, G, Q) carrying a Brownian motion W = (Wt )t≥0 , and define
the process I t,i as the unique strong solution to
                                           √        √
                                       Z s
                               t,i
                             Is = i +        T − tµ( T − tIut,i ) du + Ws .
                                                      0
Letting T[0,1] be the stopping times with respect to G restricted to [0, 1], we can consider the
auxiliary optimal stopping problem
                                                                        √
                                    Z θ                                           
                 I                Q                                            t,i
                V (t, i) := inf E        (T − t)c(t + (T − t)u) du + g̃( T − tIθ ) .      (6.27)
                               θ∈T[0,1]               0

By a similar argument to Proposition 3.7 there exists a smallest optimal stopping time θ∗ that
achieves the infimum in√(6.27), which is a first hitting time. Note that distributional equivalence
yields V I (t, i) = ṼT (t, i T − t), and so the optimal stopping time is given by
                                                                  √
                       θ∗ (t, i) = inf{s ∈ [0, 1) : (t + (T − t)s, T − tIst,i ) ∈ D̃T } ∧ 1.
Thus again by the distributional equivalence √      of paths, we may conclude that (I t,i , θ∗ ) is equal in
          t,i  ∗                ∗       ∗
law to (Y , τ̃ /(T − t)) for τ̃ := τ̃T (t, i T − t). Furthermore, by the argument around (6.11), we
have
                                          Ψ([A∗ (T ), B ∗ (T )])   Ψ((0, 1))
                                  Ist,i ∈      √                 ⊂ √
                                                 T −t                T −t
for all s ≤ θ∗ (t, i) when i is within the interval and similarly in the Lamperti and original coor-
dinates. In the following analysis we restrict to such an interval, which ensures boundedness by
Assumption B.(i).
   Differentiating the flow t 7→ Ist,i as in (3.12) away from T , we get
                                                                          η(t,Iut,i )
                                            z                 }|                {
                                                    √                1 ′ √
                                  Z s
                                             1
                     ∂t Ist,i =         − √                  t,i           t,i t,i
                                                  µ( T − tIu ) − µ ( T − tIu )Iu
                                    0     2 T −t                     2
                                                ′
                                                  √      t,i     t,i
                                      + (T − t)µ ( T − tIu )∂t Iu du.
Defining Z(s) = ∂t Ist,i , we get the equivalent differential equation Z(0) = 0 and
                                                                  √
                              Z ′ (s) = η(t, Ist,i ) + (T − t)µ′ ( T − tIst,i )Z(s)

30                         WHEN SHOULD ONE STOP THE MOST EXCITING GAME?


i.e.                                         Z s              Rs        ′
                                                                            √   t,i
                                ∂t Ist,i =         η(t, Iut,i )e u (T −t)µ ( T −tIv )dv du.
                                              0

Similarly, for the flow i 7→ Ist,i we get
                                                                     √
                                                   Z s                          
                                                                    ′
                                ∂i Ist,i = exp                              t,i
                                                           (T − t)µ ( T − tIv )dv .
                                                       0
                                                    √
The function (t, i) 7→ V I (t, i) = ṼT (t, i T − t) is locally Lipschitz by an argument similar to
Theorem 6.7. Let (t, i) be a point of differentiability. For fixed θ, let J(t, i; θ) denote the objective
in (6.27). If θ∗ is optimal at (t, i), then localization to a compact interval strictly containing the
homogeneous bound and dominated convergence show that J(·, ·; θ∗ ) is differentiable at (t, i). For
h > 0,
                              V I (t + h, i) − V I (t, i)      J(t + h, i; θ∗ ) − J(t, i; θ∗ )
                                                             ≤                                 ,
                                           h                                  h
while division by h < 0 reverses the inequality. At a differentiability point the two one-sided limits
agree, so ∂t V I (t, i) = ∂t J(t, i; θ∗ ). The same argument applies to the spatial derivative. Applying
these identities and differentiating the objective in (6.27), we get
                                     h Z θ∗
                ∂t V I (t, i) = EQ            (T − t)c′ (t + (T − t)u)(1 − u) − c(t + (T − t)u) du
                                        0
                                                                                            !
                                               √               √                     t,i
                                                         t,i               t,i     I  ∗
                                                                                                 i
                                       + g̃ ′ ( T − tIθ∗ )       T − t∂t Iθ∗ − √ θ
                                                                                 2 T −t

where θ∗ is the optimal stopping time for initial data (t, i), and we note that the integral term can
be simplified using integration by parts,
Z s                                     Z s(T −t)                                   Z s
            ′                                      ′
    (T − t)c (t + (T − t)u)(1 − u) du =           c (t + u) du − c(t + s(T − t))s +     c(t + (T − t)u) du.
 0                                                 0                                              0

Similarly, for the spatial derivative of V I we get
                                             h √                   √               i
                           ∂i V I (t, i) = EQ g̃ ′ ( T − tIθt,i∗ )    T − t∂i Iθt,i∗ .

To revert the transformation, we first note that by the chain rule away from T , we have
                                                                                    
                              I          l               l           I          l
        ∂t ṼT (t, l) = ∂t V       t, √         +               ∂i V     t, √
                                        T −t        2(T − t)3/2                T −t
            "                                                                          !
                  √                  √                     t,i
                ′            t,i                t,i     Iθ∗             l          t,i
          Q
      =E g̃ ( T − tIθ∗ )               T − t∂t Iθ∗ − √          +              ∂i Iθ∗ − c(t + θ∗ (T − t))θ∗
                                                      2 T −t        2(T  −  t)
                   Z θ∗ (T −t)              #
               +               c′ (t + u) du ,
                    0

            √                                                                                     √
                                                                                              t,l/ T −t
where i = l/ T − t. Furthermore, recalling (3.12), we note that for fixed
                                                                      √
                                                                          t the quantity ∂i Is
                                                                                      t,l/ T −t
has the same law under Q as ∂l Lls(T −t) has under P. Similarly, ∂t Is           has the same law under
Q as
                                          Z s(T −t) ∂ Ll
                 l                1                  l s(T −t)     l       l ′   l
                                                                                      
               Zs(T −t) := −                                     µ(Lu ) + L u µ (Lu )   du
                             2(T − t)3/2 0            ∂l Llu

                        WHEN SHOULD ONE STOP THE MOST EXCITING GAME?                                     31


has under P. This can indeed be extended to path laws, jointly with the optimal stopping time.
Namely, (I t,i , ∂i I t,i , ∂t I t,i , θ∗ ) under Q has the same law as
                                               Ll·(T −t)
                                                                                           !
                                                                                      τ̃ ∗
                                               √         , ∂l Ll·(T −t) , Z·(T
                                                                           l
                                                                               −t) ,
                                                 T −t                                T −t

has under P. Thus, we can express ∂t ṼT (t, l) by
                                                                                           
                                    ∗               1           ∗ ∗  1 ′ l          l
            ∂t ṼT (t, l) = E[c(t + τ )] − c(t) −      E c(t + τ )τ + g̃ (Lτ ∗ )∂l Lτ ∗ Ξτ ∗ ,
                                                  T −t               2
where Ξ is given by
                                 µ(Llu ) + Llu µ′ (Llu )
                              Z t                                 Z t               Z t
                 Ll                                                  µ(Llu )             1
            Ξt = t l − l +                               du = 2              du +            dBu ,
                ∂l Lt          0         ∂l Llu                          l
                                                                   0 ∂l Lu
                                                                                           l
                                                                                     0 ∂l Lu

and we again note that the preceding inclusion implies bounded coefficients for Ξ on s ≤ τ̃ ∗ .
Rewriting in terms of ∂t VT (t, x) = ∂t ṼT (t, Ψ(x)), we get the claim.                   □

   The probabilistic representation of the temporal derivative is nice but does not play a role in the
following analysis of the optimal stopping problem, since the bound in Corollary 6.9 is easier to
control. However, it does enter into the probabilistic representation of the second spatial derivative
as seen in Corollary 4.3.
   Before going on to the regularity of the optimal stopping boundary, we conclude this section
with a classical result on the regularity of the value function.
Proposition 6.11. The value function VT satisfies
                              (∂t + L)VT (t, x) = −c(t),          (t, x) ∈ CT ,                      (6.28)
                                        VT (t, x) = g(x),         (t, x) ∈ DT ,                      (6.29)
for any T ≤ ∞. Specifically, the functions ∂t VT , ∂x VT , and ∂xx VT are jointly continuous in (t, x) ∈
CT .
Proof. Since CT is open by Proposition 3.7 and (t, x) 7→ VT (t, x) is continuous by Theorem 6.7, the
PDE (6.28) follows from standard Markovian optimal stopping arguments applied locally; see for
example the methodology in [24, Theorem 2.7.7]. The condition (6.29) follows from the definition
of DT .                                                                                           □

   Equipped with Proposition 6.11 we can specify the points of differentiability of VT , namely, VT
is differentiable away from the boundary. This indeed also yields the first part of Corollary 4.3.
Corollary 6.12. The second spatial derivative of the value function admits the representation
                                    (
                                      −2 c(t)+∂  t VT (t,x)
                                              σ 2 (x)
                                                            for (t, x) ∈ CT
                    ∂xx VT (t, x) =    ′′
                                      g (x)                 for (t, x) ∈ (DT )◦ .

Proof. The expression for ∂xx VT (t, x) in (DT )◦ is obvious. In the continuation region the value
function VT obeys the partial differential equation (6.28), and thus the expression for ∂xx VT in CT
can easily be obtained.                                                                            □

6.2. Properties of the optimal stopping boundary. Next, we investigate the structure of the
continuation set. We first show that the continuation set, and thus the optimal stopping boundary,
can be described by at most two functions, partially showing Theorem 4.1.

32                            WHEN SHOULD ONE STOP THE MOST EXCITING GAME?


Proposition 6.13. Let T ≤ ∞. There exists a lower semicontinuous function bT : [0, T ) → [1/2, 1]
such that the continuation region is given by
                                  CT = {(t, x) ∈ ST : 1 − bT (t) < x < bT (t)}.                                (6.30)
Furthermore, bT (t) ≥ γ(t) for any t ∈ [0, T ).
Proof. First, let T < ∞. We prove the equivalent statement in the Lamperti coordinates. Note first
that L̃g̃(l) = Lg(Ψ−1 (l)), and hence, by Assumption A.(iv), Assumption B.(ii), and Assumption
B.(iv), it holds that ∂l L̃g̃(l) ≥ 0 for l ≥ 0 and ∂l L̃g̃(l) ≤ 0 for l ≤ 0. Furthermore, by symmetry
we must have ∂l W̃T (t, 0) = 0 and the derivative exists since (t, 0) ∈ C˜T . Consider initial data (t, l)
with l > 0 and any fixed t ∈ [0, T ). Let
                                              α(l) := inf{u ≥ 0 : Llu ≤ 0},
and τ̃ ∗ := τ̃T∗ (t, l). Rewriting (6.21) by the tower property, we get

      ∂l W̃T (t, l)
         "Z ∗                                              #
             τ̃ ∧α(l)     Z u           
                                ′  l                 l
     =E               exp      µ (Lv ) dv ∂l (L̃g̃)(Lu ) du
           0                  0
            "                  (Z                      ) "Z ∗      (Z             )                        ##
                                  α(l)                      τ̃        u
                                          ′                              ′                            Ll
       + E 1{τ̃ ∗ >α(l)} exp             µ (Llv ) dv    E      exp          l                 l
                                                                        µ (Lv ) dv ∂l (L̃g̃)(Lu ) du Fα(l)
                                  0                          α(l)        α(l)

and by the strong Markov property, we get
                     "Z ∗                               #
                        τ̃ ∧α(l)                            h                                                  i
    ∂l W̃T (t, l) =E             ∂l Lu ∂l (L̃g̃)(Lu ) du + E 1{τ̃ ∗ >α(l)} ∂l Llα(l) ∂l W̃T (t + α(l), Llα(l) ) ,
                                     l            l
                          0

at points of differentiability. But now Llα(l) = 0 on {τ̃ ∗ > α(l)}, thus, by the initial observations
that ∂l W̃T (t, 0) = 0 and ∂l (L̃g̃)(l) ≥ 0, we have
                                             "Z ∗                                 #
                                                τ̃ ∧α(l)
                           ∂l W̃T (t, l) = E             ∂l Llu ∂l (L̃g̃)(Llu ) du ≥ 0
                                                       0

for every t ∈ [0, T ) and almost all l ≥ 0 such that (t, l) ∈ S̃T . Since l 7→ W̃T (t, l) is locally Lipschitz,
and hence absolutely continuous, we get
                                                           Z l2
                             W̃T (t, l2 ) − W̃T (t, l1 ) =      ∂l W̃T (t, l) dl ≥ 0
                                                                    l1

for all 0 ≤ l1 ≤ l2 < Ψ(1).
   If (t, l) ∈ D̃T for l > 0, then for any ε > 0 such that (t, l + ε) ∈ S̃T it holds that
                                          0 ≥ W̃T (t, l + ε) ≥ W̃T (t, l) = 0.
Hence (t, l + ε) ∈ D̃T . By a completely analogous argument on l ≤ 0 we can conclude that there
exists a function b̃T : [0, T ) → [0, Ψ(1)] such that
                                      C˜T = {(t, l) ∈ S̃T : −b̃T (t) < l < b̃T (t)}.
Since C˜T is open, it holds that b̃T (t) is lower semicontinuous. Translating back to ST space, we
get the first claim where bT (t) := Ψ−1 (b̃T (t)). The second claim follows from U ∩ ST ⊆ CT by
Proposition 3.8.

                         WHEN SHOULD ONE STOP THE MOST EXCITING GAME?                                       33


   For infinite horizon we use the pointwise monotone convergence of Proposition 6.1. Since T 7→ VT
is decreasing, the t–slices of DT decrease, i.e. T 7→ bT increases. Furthermore, bT (t) ∈ [γ(t), 1], so
there exists a limit
                                      bT (t) ↗ b∞ (t) := sup bT (t)                             (6.31)
                                                            T >t
where b∞ (t) ∈ [γ(t), 1]. Recall that bT is lower semicontinuous for any T < ∞. Since b∞ is the
pointwise supremum of lower semicontinuous functions, it is lower semicontinuous itself. Recall the
definition of the extended continuation set CˆT . The monotonicity of T 7→ CˆT combined with (6.30)
yields
                             CˆT ↗ {(t, x) ∈ S : x ∈ (1 − b∞ (t), b∞ (t))}
while from Proposition 6.1 we had CˆT ↗ C∞ , whence the desired conclusion.                      □
Remark 6.14. We note that this argument is specialized to smooth symmetric costs g. For the
classical hard-classification cost g(x) = x ∧ (1 − x), the existence of a boundary function instead
follows directly from the concavity of VT , since g is affine on each side of 1/2 and VT (t, ·) ≤ g with
equality at the endpoints..
  Proposition 6.13 also showed ∂l W̃T (t, l) ≥ 0 for l ≥ 0 and T < ∞. We need a stronger result for
the subsequent analysis.
Lemma 6.15. Let T < ∞. If (t, l) ∈ C˜T with l > 0, then ∂l W̃T (t, l) > 0. Furthermore, if
I = (t1 , t2 ) with 0 < t1 < t2 and a ∈ (0, inf t∈I γ̃(t)), then inf t∈I ∂l W̃T (t, a) ≥ k > 0 uniformly in
T ∈ (T1 , ∞) for some T1 > t2 .
Proof. Take (t, l) ∈ C˜T such that l > 0. Since C˜T is open, we can find an open rectangle R with
(t, l) ∈ R and R ⊂ C˜T such that for every (t′ , l′ ) ∈ R it holds that l′ > 0. Let ρ := inf{s ≥ 0 :
(t+s, Lls ) ̸∈ R}, and note that Llρ ≥ 0 and τ̃T∗ (t, l) ≥ ρ almost surely. Thus using the tower property
and strong Markov property as above, we get
                                     Z ρ                             h                           i
                   ∂l W̃T (t, l) = E       ∂l Lu ∂l (L̃g̃)(Lu ) du + E ∂l Llρ ∂l W̃T (t + ρ, Llρ )
                                               l            l

                                     Z0 ρ                                                          (6.32)
                                               l            l
                                 ≥E        ∂l Lu ∂l (L̃g̃)(Lu ) du > 0,
                                     0

where we used ∂l W̃T (t + ρ, Llρ ) ≥ 0 by Proposition 6.13, ∂l (L̃g̃)(l) > 0 on l > 0 by Assumption
B.(ii), and ρ > 0 almost surely.
   For the second part take any T ≥ T1 and note that we can take ε, δ > 0 with δ < T1 − t2 and
define the open rectangle R := Iδ × Jε where Iδ := (t1 − δ, t2 + δ) and Jε := (a − ε, a + ε) such
that, for any (t, l) ∈ R, it holds that 0 < l < inf t∈I γ̃(t) since γ̃ ∈ C 1 ([0, ∞)). In particular, ε and
δ can be chosen uniformly in T for T > t2 since γ̃ is independent of T . The functions l 7→ µ′ (l)
and l 7→ ∂l (L̃g̃)(l) are continuous with ∂l (L̃g̃)(l) > 0 on Jε . Hence, there exist constants k1 , k2 > 0
such that
                                      ∂l (L̃g̃)(l) ≥ k1 ,     |µ′ (l)| ≤ k2 ,                           (6.33)
                                                                              a            ∗
on Jε . Define the stopping time ρ(t) := inf{s ≥ 0 : (t + s, Ls ) ̸∈ R} ≤ τ̃T (t, a), and note in
particular that E[ρ(t)] ≥ k3 for all t ∈ I for some k3 > 0. Thus, by arguing as in (6.32), we get
                             "Z                             #
                                ρ(t)
           ∂l W̃T (t, a) ≥ E         ∂l Lu ∂l (L̃g̃)(Lu ) du ≥ k1 e−k2 t2 E[ρ(t)] ≥ k1 k3 e−k2 t2 =: k,
                                         a            a
                               0

and k > 0. Since T > t2 was arbitrary, we arrive at the result.                                             □
Remark 6.16. For each fixed T , a positive lower bound on ∂l W̃T (t, a) over a compact time interval
would follow directly from pointwise positivity and continuity of (t, l) 7→ ∂l W̃T (t, l). The argument
above is needed to obtain a lower bound that is uniform in the horizon T .

34                        WHEN SHOULD ONE STOP THE MOST EXCITING GAME?


   In Proposition 6.13 we obtained γ(t) ≤ bT (t) ≤ 1. To make the first inequality strict we will
use the smooth-fit principle. To this end, we need sufficient regularity of the optimal stopping
boundary. In the case of t 7→ c(t) increasing it is easy to show that t 7→ bT (t) is decreasing, and
so starting the process X x at the boundary will result in the process hitting the interior of the
stopping region immediately. However, since t 7→ c(t) is not assumed to be increasing, t 7→ bT (t)
may be increasing. We need to show that t 7→ bT (t) does not increase too fast. To this end, we will
show that bT is locally Lipschitz continuous by a method similar to [12].
   On the other hand, we can easily get bT (t) < 1 on finite horizon by arguing as in (6.10)–(6.11).
However, this argument does not work for infinite horizon if Assumption B.(iii).(b) is not satisfied.
In addition, bT is lower semicontinuous, and thus we may get arbitrarily close to 1. To find a
uniform upper bound away from 1 on any compact interval we will utilize a bound obtained from
a particularly nice infinite-horizon problem in Lemma 6.17.
Lemma 6.17. For any I = (t1 , t2 ) with 0 ≤ t1 < t2 , there exists a constant a < 1 such that
supt∈I bT (t) ≤ a uniformly in T ∈ (t2 , ∞].
Proof. If Assumption B.(iii).(b) holds, then bT (t) ≤ B ∗ < 1 where B ∗ is given in Theorem 5.2
using the constant time cost c = inf t≥0 c(t) > 0. If Assumption B.(iii).(a) holds, we introduce a
new running cost defined by c(t) = e−λt c(t) for λ > K, where K is the constant in Assumption
A.(ii). Then c ∈ C 1 ([0, ∞)), c(t) > 0, and
                                                      ′      
                                         ′            c (t)
                                        c (t) = c(t)        −λ ,                             (6.34)
                                                      c(t)
hence |c′ (t)|/c(t) ≤ λ + K < ∞, and so Assumption A.(ii) holds for c. From (6.34) we get
                                            c′ (t) ≤ c(t)(K − λ) < 0,
so c is decreasing. Hence, we can consider the infinite-horizon optimal stopping problem with
running cost c and value function V .
  Take t ∈ (0, ∞) and ε > 0 such that t ≥ ε. Then
                                         "Z ∗                                   #
                                            τ (t−ε,x)                        
             W (t − ε, x) − W (t, x) ≥ E              c(t − ε + u) − c(t + u) du ≥ 0,   (6.35)
                                                 0

where τ ∗ denotes the optimal stopping time for V .      Thus, if (t, x) is in the stopping set for W ,
denoted by D, then 0 ≥ W (t − ε, x) ≥ W (t, x) = 0 and so (t − ε, x) ∈ D. Since V admits an optimal
stopping boundary, say b, it holds that t 7→ b(t) is increasing. Furthermore, since c ≥ c for all t ≥ 0
it holds that V ≤ VT , and hence bT ≤ b for any T ≤ ∞.
   Assume for contradiction that there exists a point t′ ≥ 0 such that b(t′ ) = 1. Since t 7→ b(t)
is increasing, we have b(t′ + s) = 1 for s ≥ 0. Thus, the first hitting time to the stopping set for
the V problem with initial data (t′ , x) is almost surely infinite, for any x ∈ (0, 1), since {0, 1} are
inaccessible in finite time. By the choice of c, we also have that stopping at infinity is admissible.
Indeed, by applying (3.6) to c, we have
                                                          ′
                                         c(t′ + u) ≤ e−λt c(t′ )e(K−λ)u ,
     R∞
so   0    c(t′ + u) du < ∞. Hence
                                     Z ∞                       Z ∞
                      V (t′ , x) = E      c(t′ + u) du + g(X∞
                                                            x
                                                              ) =    c(t′ + u) du > 0,
                                    0                               0
         x ) = 0 almost surely.
using g(X∞                                               ′
                                        However, 0 ≤ V (t , x) ≤ g(x) and g is continuous with g(1) = 0,
so taking the limit as x → 1 we get limx→1 V (t′ , x) = 0 and thus, we reach a contradiction.
   Since t 7→ b(t) is increasing and pointwise b(t) < 1, there exists a constant a < 1 such that for
any bounded interval I := (t1 , t2 ) it holds that supt∈I b(t) ≤ a < 1. Since bT ≤ b, we have the
desired result when T ∈ (t2 , ∞].                                                                 □

                             WHEN SHOULD ONE STOP THE MOST EXCITING GAME?                                             35


   We are now ready to show that the optimal stopping boundary is locally Lipschitz continuous.
We will do so through the Lamperti-transformed problem. Take any 0 < t1 < t2 < ∞ and define
I := (t1 , t2 ). Since t 7→ γ̃(t) is continuous and γ̃(t) > 0 for all t ≥ 0, there exists a a ∈ (0, inf t∈I γ̃(t))
as in Lemma 6.15. Furthermore, for such a it holds that supt∈I W̃T (t, a) < 0 for any T ≤ ∞.
Similarly, take a ∈ (supt∈I b̃T (t), Ψ(1)) which is possible by Lemma 6.17. Defining J := (a, a) it
holds that
                               0 < a < inf γ̃(t) ≤ b̃T (t) ≤ sup b̃T (t) < a < Ψ(1),
                                           t∈I                        t∈I

uniformly in T ∈ (t2 , ∞].
   Take any T < ∞. On I × J we have ∂l W̃T ≥ 0, W̃T is continuous, W̃T (t, a) = 0, and
supt∈I W̃T (t, a) < 0, so the intermediate value theorem yields existence of a solution to W̃T (t, l) =
−δ in I × J for small δ > 0, say δ < − supt∈I W̃T (t, a)/2. Since b̃T (t) is the 0 level set of W̃T (t, l),
the −δ level set is in the interior of (I × J ) ∩ C˜T and so ∂l W̃T > 0 by Lemma 6.15. Thus, the −δ
level set is given by a function t 7→ aδT (t). Furthermore, by Proposition 6.11, W̃T is C 1 here, and
hence t 7→ aδT (t) is C 1 by the implicit function theorem. In fact, it holds that

                                                                ∂t W̃T (t, aδT (t))
                                             ∂t aδT (t) = −                         ,
                                                                ∂l W̃T (t, aδT (t))
for t ∈ I.
Lemma 6.18. Let T < ∞. For any ε > 0 such that Iε := [t1 + ε, t2 − ε] has nonempty interior,
there exists a Kε > 0 uniformly for all sufficiently large T such that
                                                       |∂t aδT (t)| ≤ Kε
for any t ∈ Iε and δ > 0 sufficiently small.
Proof. Fix any ε > 0 such that Iε has nonempty interior. Consider (t, l) ∈ I × J on which we have
m1 , m2 , m3 > 0 such that
                                                    ∂l (L̃g̃)(l) ≥ m1 ,                                           (6.36)
                                                            ′
                                                          |µ (l)| ≤ m2 ,                                          (6.37)
and
                                                 inf ∂l W̃T (t, a) > m3 ,                                         (6.38)
                                                 t∈I

uniformly in T , where (6.38) is given by k in the second claim of Lemma 6.15 while (6.36) and
(6.37) can be found on I × J by an argument similar to (6.33).
   Fix any t ∈ Iε , let l = aδT (t), τ̃ ∗ := τ̃T∗ (t, l) and define the stopping time

                                       τr (t, l) = inf{u ≥ 0 : Llu ̸∈ J } ∧ (t2 − t)
for t ∈ Iε . From Corollary 6.9, we have
            |∂t W̃T (t, l)| ≤ E |c(t + τ̃ ∗ ) − c(t)| + 1{τ̃ ∗ =T −t} K ′′
                                                                          
                               "Z ∗                                                                           #
                                   τ̃ ∧τr
                                          |c′ (t + u)| du + 1{τ̃ ∗ >τr } |c(t + τ̃ ∗ ) − c(t + τr )| + K ′′
                                                                                                            
                            ≤E
                                   0

                          ≤ K∥Lg∥∞ E[τ̃ ∗ ∧ τr ] + (2∥Lg∥∞ + K ′′ )E 1{τ̃ ∗ >τr }
                                                                                 

                          ≤ K1 (E[τ̃ ∗ ∧ τr ] + E 1{τ̃ ∗ >τr } )
                                                             

36                          WHEN SHOULD ONE STOP THE MOST EXCITING GAME?


for K1 = (K + 4)∥Lg∥∞ by Assumption A.(ii), ∥c∥∞ ≤ ∥Lg∥∞ , and since K ′′ ≤ 2∥Lg∥∞ . Recall
∂l W̃T (t, l′ ) ≥ 0 and ∂l (L̃g̃)(l′ ) ≥ 0 for l′ ≥ 0. By the strong Markov property on (6.21), we have
                            "Z ∗                                                                            #
                                 τ̃ ∧τr
                                            l            l                         l                    l
           ∂l W̃T (t, l) =E             ∂l Lu ∂l (L̃g̃)(Lu ) du + 1{τ̃ ∗ >τr } ∂l Lτr ∂l W̃T (t + τr , Lτr )
                              0
                           "Z                                                                                            #
                                  τ̃ ∗ ∧τr
                      ≥E                     ∂l Llu ∂l (L̃g̃)(Llu ) du + 1{τ̃ ∗ >τr ,τr <t2 −t} ∂l Llτr ∂l W̃T (t + τr , a) ,
                              0

since the process will hit the a–level before it hits the a–level given that τr is less than t2 − t and
τ̃ ∗ . Thus, by the previous considerations and recalling (3.12), we have
∂l W̃T (t, l) ≥ e−m2 (t2 −t) E m1 (τ̃ ∗ ∧ τr ) + m3 1{τ̃ ∗ >τr ,τr <t2 −t} ≥ K2 E τ̃ ∗ ∧ τr + 1{τ̃ ∗ >τr ,τr <t2 −t} > 0
                                                                                                                 

for K2 = e−m2 (t2 −t1 ) (m1 ∧ m3 ). Thus
                             E[τ̃ ∗ ∧ τr + 1{τ̃ ∗ >τr } ]                           P(τ̃ ∗ > τr )
                                                                                                               
            δ        K1                                          K1
       |∂t aT (t)| ≤                                           ≤      1+                                          .
                     K2 E[τ̃ ∗ ∧ τr + 1{τ̃ ∗ >τr ,τr <t2 −t} ]   K2      E[τ̃ ∗ ∧ τr + 1{τ̃ ∗ >τr ,τr <t2 −t} ]
Splitting the numerator into the space and time component of τr , we note
                                                  P(τ̃ ∗ > τr , τr < t2 − t)
                                                                                      ≤1
                                               E[τ̃ ∗ ∧ τr + 1{τ̃ ∗ >τr ,τr <t2 −t} ]
and
                        P(τ̃ ∗ > τr , τr = t2 − t)             P(τ̃ ∗ > τr , τr = t2 − t)
                                                            ≤                                    ≤ ε−1
                     E[τ̃ ∗ ∧ τr + 1{τ̃ ∗ >τr ,τr <t2 −t} ]   E[1{τ̃ ∗ >τr ,τr =t2 −t} (t2 − t)]
since t ∈ Iε . Hence, we have that ∂t aδT (t) is bounded for t ∈ Iε by some Kε that is uniform for
(t, l) ∈ Iε × J and eventually uniformly in δ.                                                  □
Proposition 6.19. The optimal stopping boundary t 7→ bT (t) is Liploc ([0, T )) for T ≤ ∞.
Proof. First, let T < ∞. As noted, we have that aδT (t) < b̃T (t) for all t ∈ I. Furthermore,
since l 7→ W̃T (t, l) is increasing, (aδT )δ>0 is increasing on t ∈ I as δ ↘ 0. Hence, by monotone
convergence, a limit a0T exists and satisfies a0T (t) ≤ b̃T (t). Since aδT are the level sets and W̃T is
continuous, we get W̃T (t, a0T (t)) = 0, and hence a0T (t) ≥ b̃T (t). Thus, we have aδT (t) → b̃T (t) for
t ∈ I. To conclude local Lipschitz continuity we use the pointwise convergence and Lemma 6.18.
That is, for t, s ∈ Iε we can write
                   |b̃T (t) − b̃T (s)| ≤|b̃T (t) − aδT (t)| + |aδT (t) − aδT (s)| + |aδT (s) − b̃T (s)|
                                             ≤|b̃T (t) − aδT (t)| + Kε |t − s| + |aδT (s) − b̃T (s)|
                                                → Kε |t − s|
as δ → 0, and hence b̃T ∈ Liploc ((0, T )). For infinite horizon, note that
             |b̃∞ (t) − b̃∞ (s)| ≤ |b̃∞ (t) − b̃T (t)| + Kε |t − s| + |b̃∞ (s) − b̃T (s)| → Kε |t − s|,
as T → ∞ by (6.31). Finally, we can also conclude that bT is locally Lipschitz on [0, T ) since Ψ−1
is Lipschitz on J and the extension to 0 is due to (6.1).                                        □

6.3. Regularity and the smooth fit. Next, we use the Lipschitz boundary to show that the
stopping set is probabilistically regular, which in turn gives the smooth-fit property of the value
function in Theorem 4.2 for finite horizon due to [11].
Lemma 6.20. Let ((tn , xn ))n∈N ⊂ CT with (tn , xn ) → (t, bT (t)). Then τT∗ (tn , xn ) → 0 almost surely
for any T ≤ ∞.

                          WHEN SHOULD ONE STOP THE MOST EXCITING GAME?                                       37


Proof. Let t ∈ (0, T ), take ε > 0 and t1 , t2 ∈ (0, T ) such that t is in the interior of Iε = [t1 + ε, t2 − ε]
as above, and let Kε be the upper Lipschitz constant for b̃T on Iε . Set l = b̃T (t) and take a compact
J := [l − r, l + r] ⊂ Ψ((0, 1)) for some r > 0. Define the stopping time
                                          τ J := inf{s ≥ 0 : Lls ̸∈ J },
for which we note τ J > 0 almost surely since Ll has continuous paths. Now consider the stopped
exponential martingale                                           !
                                        Z s∧τ J
                              J                          l
                             Zs := E            (Kε − µ(Lu )) dBu .
                                                    0

The process Z J  is indeed a true martingale on, say, s ∈ [0, δ] for δ := t2 − ε − t > 0, by Novikov’s
condition due to the localization on J . By Girsanov’s theorem, we can define the new measure QJ
on Fδ by
                                           dQJ
                                                   = ZδJ ,
                                            dP
                                                            Fδ
and, up to τ J , it holds that
                                               Lls − Kε s = l + BsJ ,
where B J is a Brownian motion under QJ .
  Consider the first hitting time to the upper boundary
                                     σ l := inf{s > 0 : Lls > b̃T (t + s)}.
Since b̃T is Lipschitz, we have
                             σJ
                              l := inf{0 < s < δ ∧ τ
                                                     J
                                                       : Lls − Kε s > l} ≥ σ l                           (6.39)
where inf of the empty set is ∞ by convention. Thus, by the previous considerations, we have
                                   σJ
                                    l = inf{0 < s < δ ∧ τ
                                                          J
                                                            : BsJ > 0}
and, specifically, σ J            J
                     l = 0 holds Q –almost surely by standard results, see e.g. [23, Problem 7.18].
Since P is an equivalent measure, we have
                                                    P(σ l = 0) = 1
by (6.39). Thus l = b̃T (t) is probabilistically regular for (D̃T )◦ , and thus also D̃T , with respect to
L. Since t was arbitrary, for any t ∈ (0, T ), the boundary point (t, l) = (t, b̃T (t)) is probabilistically
regular for D̃T and (D̃T )◦ . Furthermore, since l 7→ Lls is continuous, it also holds that (t, b̃T (t)) is
Green regular for D̃T and (D̃T )◦ by [11, Corollary 5], that is,
                                             lim                P(τ (tn , ln ) ≥ δ) = 0                  (6.40)
                                   C˜T ∋(tn ,ln )→(t,b̃T (t))

for every δ > 0, where
                                   τ (t, l) = inf{s ≥ 0 : (t + s, Lls ) ∈ A}
for A = D̃T and A = (D̃T )◦ . In fact, [11, Corollary 6] upgrades the convergence in probability
to almost sure convergence. The same conclusions can then be translated directly to the ST
coordinates and extended to t = 0 by (6.1).
   Specifically, for ((tn , xn ))n∈N ⊂ CT with (tn , xn ) → (t, bT (t)) it holds that τT∗ (tn , xn ) → 0 almost
surely.                                                                                                      □
  We can now prove the temporal smooth fit. We note that since VT is C 1,2 on CT , the probabilistic
derivative representations derived above hold at every point of CT , rather than merely almost
everywhere.

38                        WHEN SHOULD ONE STOP THE MOST EXCITING GAME?


Proposition 6.21. For any T ≤ ∞, let ((tn , xn ))n∈N be a sequence as in Lemma 6.20. Then
                                             lim ∂t VT (tn , xn ) = 0.                                     (6.41)
                                            n→∞

Proof. It holds that E[c(tn + τT∗ (tn , xn ))] − c(tn ) → 0 since c is bounded and τT∗ (tn , xn ) → 0 almost
surely. Furthermore, if T < ∞, then, by (6.40), we have P(τT∗ (tn , xn ) = T − tn ) → 0. Hence (6.13)
and (6.14) imply the temporal smooth fit.                                                                 □
   The spatial smooth fit requires more work in the infinite-horizon case. Indeed, we will need the
finite-horizon smooth fit for the approach below.
Proposition 6.22. For any T < ∞, let ((tn , xn ))n∈N be a sequence as in Lemma 6.20. Then
                                        lim ∂x VT (tn , xn ) = g ′ (bT (t)).
                                       n→∞

Proof. By an application of dominated convergence theorem and Scheffé’s lemma, since g ′ is locally
bounded by Kspace , and ∂x X x is a true martingale on [0, T ], as in Lemma 6.2 and Proposition 6.4,
we have                                    h                                      i
               lim ∂x VT (tn , xn ) = lim E g ′ (Xτx∗n(tn ,xn ) )∂x Xτx∗n(tn ,xn ) = g ′ (bT (t)),
                   n→∞                 n→∞               T                     T
       ∗
using τT (tn , xn ) → 0 almost surely.                                                                         □
  In the proof of the spatial smooth fit we made use of the probabilistic representation of the
spatial derivative on finite horizon. This derivative is not directly available in the infinite-horizon
case. We thus must take a different approach. We first prove the following convergence result.
Proposition 6.23. For every I = [t1 , t2 ] ⊂ [0, ∞) and J = [a, a] ⊂ (0, 1) it holds that x 7→ V∞ (t, x)
is differentiable, and
                                           ∂x VT → ∂x V∞
uniformly on I × J for T → ∞.
Proof. Let δ > 0 such that Jδ = [a − δ, a + δ] ⊂ (0, 1). We will first show that ∂xx VT is uniformly
bounded on I × Jδ to show that x 7→ ∂x VT (t, x) is Lipschitz continuous.
  Recall from Corollary 6.12 that we have an expression for ∂xx VT (t, x), which can be bounded by
                                                                 c(t) + |∂t VT (t, x)|
                              |∂xx VT (t, x)| ≤ |g ′′ (x)| + 2                         .
                                                                       σ 2 (x)
It holds that supx∈Jδ |g ′′ (x)| < ∞, inf x∈Jδ σ 2 (x) > 0, and supt∈I c(t) < ∞. Furthermore, |∂t VT (t, x)| ≤
Ktime from Proposition 6.6 which is independent of T . Thus, there exists a uniform constant Kδ
such that
                                             |∂xx VT (t, x)| ≤ Kδ ,
whenever it exists on I × Jδ . It then follows that
                                   |∂x VT (t, x) − ∂x VT (t, y)| ≤ Kδ |x − y|,                             (6.42)
for all x, y ∈ Jδ . Namely, we may, without loss of generality, assume x < bT (t) < y. Then, by
smooth fit, we have
      |∂x VT (t, x) − ∂x VT (t, y)| =|∂x VT (t, x) − ∂x VT (t, bT (t)−) + ∂x VT (t, bT (t)+) − ∂x VT (t, y)|
                                      Z bT (t)                     Z y
                                    =          ∂xx VT (t, z) dz +       ∂xx VT (t, z) dz ≤ Kδ |x − y|.
                                       x                              bT (t)

  Next, we show that ∂x VT is uniformly Cauchy in T on I × J . Take h ∈ (0, δ) and x ∈ J such
that x + h ∈ Jδ . By the fundamental theorem of calculus
                                                       Z h
                           VT (t, x + h) − VT (t, x) =     ∂x VT (t, x + r)dr,
                                                              0

                          WHEN SHOULD ONE STOP THE MOST EXCITING GAME?                                         39


and so, by the triangle inequality,
                                                      Z h
     VT (t, x + h) − VT (t, x)                  1                                                    hKδ
                               − ∂x VT (t, x) ≤             |∂x VT (t, x + r) − ∂x VT (t, x)| dr ≤         (6.43)
                 h                              h      0                                              2
by (6.42). For T, S > t2 , we then have
                 |∂x VT (t, x) − ∂x VS (t, x)|                                                             (6.44)
                                VT (t, x + h) − VT (t, x)     VT (t, x + h) − VS (t, x + h)
               ≤ ∂x VT (t, x) −                            +                                (6.45)
                                            h                               h
                    VS (t, x) − VT (t, x)     VS (t, x + h) − VS (t, x)
                 +                        +                             − ∂x VS (t, x)      (6.46)
                              h                           h
                        2
               ≤hKδ + ∥VT − VS ∥L∞ (I×Jδ ) ,                                                (6.47)
                        h
by (6.43). Since VT converges uniformly on I × Jδ as T → ∞, it specifically holds that VT
is uniformly Cauchy, hence, for any ε > 0, we can choose T, S large enough such that ∥VT −
VS ∥L∞ (I×Jδ ) < hε/4. Similarly, we can take h < ε/(2Kδ ). Thus, taking supremum over I × J in
(6.44)-(6.47), we get
                                      ∥∂x VT − ∂x VS ∥L∞ (I×J ) < ε,
i.e. ∂x VT is uniformly Cauchy in T on I × J and so it converges uniformly to some function
(t, x) 7→ U (t, x). By the fundamental theorem of calculus, we have
                                                 Z x                   Z x
                     V∞ (t, x) − V∞ (t, y) = lim     ∂x VT (t, z) dz =     U (t, z) dz,
                                                 T →∞ y                        y

so we identify U (t, x) = ∂x V∞ (t, x).                                                                        □
  Using this, we can now proceed to the proof of the main result, Theorem 4.2.
Proof of Theorem 4.2. Since VT is locally Lipschitz and equals g on DT , once ∂t VT and ∂x VT on CT
extend continuously to the boundary with limits 0 and g ′ , respectively, a standard pasting argument
yields that VT ∈ C 1 (ST ). By this observation it suffices to restrict to sequences approaching the
boundary from the continuation region. By Propositions 6.11, 6.21, and 6.22, we are only missing
the spatial smooth fit for the infinite-horizon case.
   Let ((tn , xn ))n∈N be as in Lemma 6.20 (for T = ∞). Since b∞ is locally Lipschitz by Proposition
6.19, b∞ (tn ) → b∞ (t) and |xn − b∞ (tn )| → 0. By restricting to sufficiently large n, all the points
(tn , xn ) and (tn , b∞ (tn )) lie in a common compact subset of [0, ∞) × (0, 1).
   Using the inequality
             |∂x V∞ (tn , xn ) − ∂x V∞ (t, b∞ (t))| ≤ |∂x V∞ (tn , xn ) − ∂x V∞ (tn , b∞ (tn ))|
                                                      + |∂x V∞ (tn , b∞ (tn )) − ∂x V∞ (t, b∞ (t))| ,
we will establish that each term vanishes as n → ∞. By Proposition 6.23 and the estimate (6.42)
(which is uniform in the horizon T ), there is a constant K depending on the compact such that
            |∂x V∞ (tn , xn ) − ∂x V∞ (tn , b∞ (tn ))| = lim |∂x VT (tn , xn ) − ∂x VT (tn , b∞ (tn ))|
                                                           T →∞
                                                          ≤ K|xn − b∞ (tn )| → 0.
At the same time, Proposition 6.23 implies that x 7→ V∞ (s, x) is differentiable on (0, 1) for every
s ≥ 0. Since V∞ (s, y) = g(y), y ≥ b∞ (s), differentiability at the boundary gives ∂x V∞ (s, b∞ (s)) =
g ′ (b∞ (s)), s ≥ 0. Consequently,
                 |∂x V∞ (tn , b∞ (tn )) − ∂x V∞ (t, b∞ (t))| = g ′ (b∞ (tn )) − g ′ (b∞ (t)) → 0

40                      WHEN SHOULD ONE STOP THE MOST EXCITING GAME?


by continuity of b∞ and g ′ . This completes the proof for the upper boundary, while the lower
boundary holds similarly by symmetry. Hence we are done.                                    □

   With the smooth-fit property of the value function in finite horizon we are finally able to verify
that the optimal stopping boundary is away from the set U. This in turn will give us the final part
of Theorem 4.1.

Proof of Theorem 4.1. The optimality of the first hitting time to the stopping set was proven in
Proposition 3.7 for finite horizon and Proposition 6.1 for infinite horizon. The existence of a lower
semicontinuous boundary bT such that bT (t) ≥ γ(t) and the continuation set is given by (6.30) was
proven in Proposition 6.13. From Lemma 6.17, we have bT (t) < 1, and so we are only missing
bT (t) > γ(t) for all t ∈ [0, T ) with T ≤ ∞.
   If the conclusion holds for finite T , then it can be extended to infinite horizon by noting that
T 7→ bT is increasing. Let T < ∞ and assume for contradiction that bT (t0 ) = γ(t0 ) for some
t0 ∈ (0, T ). Choose δ, η > 0, with t0 + δ < T , such that (t, γ(t) + z) ∈ U whenever |t − t0 | < δ and
z ∈ (−η, 0). Set
                                      W (t, z) := WT (t, γ(t) + z).
Then W < 0 in this cylinder and W (t0 , 0) = 0. Moreover,
                                  1
              ∂t W − γ ′ (t)∂z W + σ 2 (γ(t) + z)∂zz W = − c(t) + Lg(γ(t) + z) > 0.
                                                                              
                                  2
The operator is uniformly parabolic on the closure of a smaller cylinder. After reversing time, the
parabolic Hopf lemma, see e.g. [29, Theorem 3.2.3], at the flat lateral boundary z = 0 gives
                                             ∂z W (t0 , 0) > 0.
On the other hand, spatial smooth fit gives
                                  ∂z W (t0 , 0) = ∂x WT (t0 , γ(t0 )) = 0,
which is a contradiction. Hence bT (t) > γ(t) for t ∈ (0, T ). The conclusion can be extended to
t ∈ [0, T ) by arguing as around (6.1).                                                       □

   The separation of the optimal stopping boundary from U is useful since it yields a strict inequality
c(t) + Lg(x) > 0 close to the boundary. First, this can be utilized to conclude that the smooth fit
is in some sense the maximal regularity we can achieve as stated in Corollary 4.3.

Proof of Corollary 4.3. The first part is given by Corollary 6.12. For the second part, Proposition
6.11 yields that ∂xx VT is continuous in CT . We can utilize (6.41) to get
                                                                     2c(t)
                                   lim ∂xx VT (tn , xn ) = −                  ,
                                  n→∞                             σ 2 (b
                                                                       T (t))

for a sequence (tn , xn ) → (t, bT (t)) with (tn , xn ) ∈ CT for all n ∈ N. Now, combining this with the
fact that ∂DT ⊂ ST \ U, where U denotes the closure of U in S, we obtain
                                                               2c(t)
                                        g ′′ (bT (t)) > −                .
                                                            σ 2 (bT (t))
Thus, ∂xx VT has a discontinuity across the boundary.                                                 □

   With the smooth-fit property of the value function, Lipschitz stopping boundaries, and the
separation of the boundary and the U set, we can upgrade to continuously differentiable optimal
stopping boundaries by [10, Theorem 2.4], thereby proving Corollary 4.4.

                        WHEN SHOULD ONE STOP THE MOST EXCITING GAME?                                    41


Proof of Corollary 4.4. The result follows if we can verify [10, Assumption 2.3]. Their problem
is formulated as a maximization problem, and we implicitly use the standard conversion from
minimization with running cost to maximization with terminal gain. Take any t0 ∈ (0, T ). By
Theorem 4.1 giving γ(t) < bT (t) < 1 for all t < T it holds that there exists an open rectangle R
with closure R ⊂ [0, T ) × (0, 1) and (t0 , bT (t0 )) ∈ R such that: (i) VT is continuously differentiable
in time and space on R, by Theorem 4.2, (ii) with some abuse of notation, g ∈ C 2 (R), c ∈ C 1 (R),
and h(t, x) = c(t) + Lg(x) > 0, by Assumption B.(i) on g, Assumption A.(ii), and Theorem 4.1, (iv)
σ ∈ C 1 (R) bounded away from 0 with σ ′ being Lipschitz continuous on R, by Assumption B.(i) on
σ, and since σ(x) = 0 if and only if x ∈ {0, 1}, which the boundary is away from. Assumption (iii)
in [10, Assumption 2.3] is trivially satisfied since X has no drift and the optimal stopping problem
is without discounting. By arguing as in (6.1) we can extend to [0, T ).
   Thus, since bT is Lipschitz continuous on [0, T1 ] for any T1 < T by Proposition 6.19, we have the
claim by applying [10, Theorem 2.4].                                                                    □

                             7. Free-Boundary Integral Equation
   To get an explicit equation for the boundary in both the finite- and infinite-horizon cases, we can
utilize the previous results to obtain a nonlinear integral equation under Assumption B, which we
will assume throughout the section. We treat the finite- and infinite-horizon cases simultaneously,
and we obtain uniqueness in both cases. For any function f : [0, T ) → (1/2, 1), we define the family
of sets
                                    Ctf := {x : x ∈ (1 − f (t), f (t))}
for t ∈ [0, T ). In the proof below we suppress the T notation for bT . Note in particular that
CtbT = {x ∈ (0, 1) : (t, x) ∈ CT }.
Proof of Theorem 4.5. Take any (t, x) ∈ ST and let r ∈ (0, T − t). Define rm = r ∧ ηm , where ηm is
as in Proposition 3.6. For simplicity, we write b(t) := bT (t). On every compact time interval, the
curves b and 1 − b are separated and of bounded variation. Moreover, VT is C 1,2 off the curves and
the spatial concavity gives the local variation condition in [27, Remark 3.2]. The change-of-variables
formula [27, Theorem 3.1] may therefore be applied successively to the two curves, yielding
                                                Z rm
                           x
            VT (t + rm , Xrm ) − VT (t, x) =          (∂t VT + LVT )(t + u, Xux )1{Xux ̸∈∂C b } du
                                                                                            t+u
                                                  0
                                                Z rm
                                             +        σ(Xux )∂x VT (t + u, Xux )1{Xux ̸∈∂C b } dBu
                                                                                          t+u
                                                Z0 rm
                                                       1
                                             +           ∆x ∂x VT (t + u, Xux )1{Xux ∈∂C b } dℓu ,
                                                  0    2                                t+u

                                                 x
where ℓu is the sum of the local times of X along 1 − b and b, and we have defined the operator
∆x by
                              ∆x ∂x VT (t, x) = ∂x VT (t, x+) − ∂x VT (t, x−).
The local time integral vanishes by the spatial smooth fit, Theorem 4.2. Taking expectation, we
note that the local martingale term vanishes, since σ(Xux )∂x VT (t + u, Xux ) is bounded on [0, rm ].
Thus, we have
                                          h Z rm                                                i
                     x
    E[VT (t + rm , Xrm )] − VT (t, x) = E        (∂t VT + LVT )(t + u, Xux )1{Xux ̸∈∂C b } du
                                                                                        t+u
                                           Z0 rm                                                  
                                                                                      x
                                      =E            −c(t + u)1{Xux ∈C b } + Lg(Xu )1{Xux ̸∈C b } du .
                                                                   t+u                    u+t
                                            0
The integrand in the last expression is nonpositive. As m → ∞, bounded convergence applies to
the value term, while monotone convergence applies to the integral term. Hence the identity holds
with rm replaced by r.

42                          WHEN SHOULD ONE STOP THE MOST EXCITING GAME?


     Now let r ↑ T − t. If T < ∞, the Lagrange formulation gives, for h > 0 and y ∈ [0, 1],
                                       −h∥Lg∥∞ ≤ WT (T − h, y) ≤ 0.
Thus VT (T − h, ·) → g(·) uniformly as h ↓ 0. Since X x has continuous paths and g is continuous,
                                           VT (t + r, Xrx ) → g(XTx −t )
almost surely and in L1 . If T = ∞, then 0 ≤ V∞ (t + r, Xrx ) ≤ g(Xrx ) → 0 almost surely and in L1 .
Letting r ↑ T − t and rearranging therefore gives
                  Z T −t                           Z T −t                                    
                                                               x                        x
    VT (t, x) = E         c(t + u)1{Xux ∈C b } du −        Lg(Xu )1{Xux ̸∈C b } du + g(XT −t ) , (7.1)
                                               t+u                                           t+u
                        0                                             0

Evaluating (7.1) at x = b(t) and x = 1 − b(t), we obtain (4.2).
   Next, we show uniqueness. Assume that there exists a solution β to (4.2) such that β(t) ∈ (γ(t), 1)
for all t < T and β ∈ C([0, T )). We define the β–analogue of VT in (7.1) by
                                      Z T −t                              
                         β                     β         x           x
                       VT (t, x) := E         F (t + u, Xu ) du + g(XT −t ) ,
                                                   0

where
                                  F β (u, x) := c(u)1{x∈C β } − Lg(x)1{x̸∈C β } .
                                                                       u                 u

Note in particular that since F β ≥ 0, the integral is well-defined but possibly infinite when T = ∞.
Define the first hitting time
                                                                     f
                            τ f (t, x) = inf{0 ≤ s < T − t : Xsx ∈ ∂Ct+s } ∧ (T − t),
for f ∈ {b, β}.
   Take any (t, x) ∈ ST and denote τ β := τ β (t, x). Since F β ≥ 0, Tonelli’s theorem and the strong
Markov property justify the following decomposition also when T = ∞:
                 "Z β                                                                             #
                    τ
     β                  β         x                     β       β   x                       x
   VT (t, x) = E      F (t + u, Xu ) du + 1{τ β <T −t} VT (t + τ , Xτ β ) + 1{τ β =T −t} g(XT −t ) . (7.2)
                    0

On {τ β < T − t}, we have Xτxβ = β(t + τ β ) or Xτxβ = 1 − β(t + τ β ), and since β and 1 − β solve
(4.2), we have
                                    VTβ (t + τ β , β(t + τ β )) = g(β(t + τ β )),
by symmetry. Thus (7.2) becomes
                                               "Z                                             #
                                                           τβ
                              VTβ (t, x) = E                    F β (t + u, Xux ) du + g(Xτxβ ) .   (7.3)
                                                       0

If x ∈ (0, 1) \ Ctβ , then Xux ̸∈ Ct+u
                                    β
                                       for all u < τ β , so by the definition of F β , we have
                                          " Z β                           #
                                                 τ
                           VTβ (t, x) = E −        Lg(Xux ) du + g(Xτxβ ) = g(x),                   (7.4)
                                                       0

where the last equality follows from Proposition 3.6. Similarly, if x ∈ Ctβ , then Xux ∈ Ct+u
                                                                                          β
                                                                                              for all
     β                             β
u < τ , so by the definition of F , we have
                                      "Z β                       #
                                         τ
                       VTβ (t, x) = E      c(t + u) du + g(Xτxβ ) ≥ VT (t, x),                  (7.5)
                                               0

                        WHEN SHOULD ONE STOP THE MOST EXCITING GAME?                                    43


since τ β is a suboptimal stopping time. In particular, if τ β ̸∈ T , then the inequality trivially holds.
Now consider the Lagrange-formulated version of VTβ denoted by WTβ (t, x) := VTβ (t, x) − g(x). The
integral equation (4.2) yields WTβ (t, β(t)) = 0 and WTβ is given by
                                        Z T −t                              
                            β                              x
                          WT (t, x) = E         H(t + u, Xu )1{X x ∈C β } du ,
                                                                   u       t+u
                                             0

where, utilizing Proposition 3.6, we get

                                       H(u, x) := c(u) + Lg(x).

Note in particular that this is a well-defined improper integral. By Proposition 3.6,
                                     Z T −t             
                                                    x
                                   E         −Lg(Xu ) du ≤ g(x),
                                         0

so only the nonnegative c term can diverge. Equation (7.4) and (7.5) then yield WTβ (t, x) = 0 for
x ∈ (0, 1) \ Ctβ and WTβ (t, x) ≥ WT (t, x) for x ∈ Ctβ .
   Assume for contradiction that there exists a t < T such that β(t) > b(t). Since β and b are
continuous and differ at t, there is a δ ∈ (0, T − t) such that β(t + u) > b(t + u) for u ∈ [0, δ].
Furthermore, one can find a compact rectangle R such that

                      R ⊂ {(t + u, y) ∈ ST : u ∈ [0, δ], y ∈ (b(t + u), β(t + u))}.

Put x = β(t) and ρ := τ b (t, x) ∧ δ. Then WTβ (t, x) = 0 and the strong Markov property gives
                                 Z ρ                                h               i
                   β                             x                       β         x
            0 = WT (t, x) = E         H(t + u, Xu )1{X x ∈C β } du + E WT (t + ρ, Xρ ) .       (7.6)
                                                         u   t+u
                                   0

The point (t + ρ, Xρx ) lies in the true stopping set. Indeed, if ρ = τ b (t, x), the process is on its
boundary, while if ρ = δ < τ b (t, x), it remains above the upper boundary. Hence WT (t+ρ, Xρx ) = 0.
Since WTβ ≥ WT in C β and WTβ = 0 outside C β , the terminal term above is nonnegative. Thus (7.6)
gives
                                             Z ρ                              
                                 β                           x
                          0 = WT (t, x) ≥ E        H(t + u, Xu )1{X x ∈C β } du                   (7.7)
                                                                       u    t+u
                                                 0
                                                                                            β
Moreover, for u < ρ, continuity of the paths gives Xux > b(t + u). Consequently, on {Xux ∈ Ct+u },

                                       b(t + u) < Xux < β(t + u).

Since b(t + u) > γ(t + u), we have H(t + u, Xux ) > 0 on this event. Thus, the integral in (7.7) above
is nonnegative. Furthermore, the local nondegeneracy gives positive probability that the process
enters R and spends positive Lebesgue time there. The first expectation is therefore strictly positive,
which is a contradiction. Hence β(t) ≤ b(t) for all t < T .
   Now assume for contradiction that there exists a t < T such that β(t) < b(t). Taking x = b(t),
we thus get
                                             Z T −t                                  
                                 β                              x
               0 = WT (t, x) − WT (t, x) = E         H(t + u, Xu )1{X x ∈C b \C β } du .
                                                                             u    t+u   t+u
                                                     0

Again, H > 0 on Cub \ Cuβ for any u ∈ (t, T ) and there is nonzero probability of staying in that set
for nonzero Lebesgue time. This gives another contradiction, and we conclude that β(t) = b(t). □

44                      WHEN SHOULD ONE STOP THE MOST EXCITING GAME?


                                             8. Examples
  We now illustrate the preceding results for the win-martingales introduced in Section 2. The
main examples are the Aldous, Bass, and sequential testing win-martingales, whose time-changed
volatility coefficients are
                         sin(πx)
                 σA (x) =        ,    σB (x) = φ(Φ−1 (x)),     σI (x) = x(1 − x).
                            π
We consider the terminal costs induced by optimal actions as in Section 2:
                   gL2 (x) = x(1 − x),      gCE (x) = −x log x − (1 − x) log(1 − x),
where we note that gCE fails to obey Assumption B.(iii).(a), and thus, we have to make use of
Assumption B.(iii).(b) for cross-entropy loss.
8.1. Constant optimal stopping boundaries.
Example 8.1. We first compare the Aldous and Bass win-martingales
                                                         √             in the homogeneous infinite-
horizon setting. The function ρ is given by ρ(s) = 1/ S − s so the time transformation in (2.5)
is                        Z s                           
                                 1                  S−s
                   A(s) =            du = − log             ,  Γ(t) = S(1 − e−t ),
                            0 S−u                    S
and hence T = ∞. If
                                                      c0
                                            f (s) =       ,
                                                    S−s
then c(t) ≡ c0 by (2.7). Thus, the time-changed problem is precisely the homogeneous infinite-
horizon problem studied in Section 5. The optimal rule is therefore the first exit time from a fixed
interval given by Theorem 5.2.
   In Figure 1 we take c0 = 0.075 and use the L2 –loss. The dotted curve corresponds to the Aldous
win-martingale and the dashed curve to the Bass win-martingale. Numerically, the Aldous value
function lies above the Bass value function, meaning that, under the same terminal loss and running
cost, the Aldous game is more costly to predict optimally. In this sense it is the more difficult, or
more exciting, game to call.

8.2. Nonconstant optimal stopping boundaries. If the transformed running cost is monotone,
then the optimal stopping boundary inherits a corresponding monotonicity. This monotonicity is
determined by the cost-to-noise ratio f /ρ2 .
Proposition 8.2. Assume Assumption B for the time transformed problem. If s 7→ f (s)/ρ2 (s) is
increasing, then the continuation region of the original problem is shrinking. Equivalently, t 7→ bT (t)
is decreasing.
   If A(s) → ∞ as s → S and s 7→ f (s)/ρ2 (s) is decreasing, then the continuation region of the
original problem is expanding. Equivalently, t 7→ b(t) is increasing.
Proof. By the definition of the time change and (2.7),
                                                              f (Γ(t))
                                    c(t) = f (Γ(t))Γ′ (t) =             .
                                                              ρ2 (Γ(t))
Since Γ is increasing, c has the same monotonicity as f /ρ2 .
   Suppose first that c is increasing and let t1 ≤ t2 < T . Using an optimal stopping time for
the problem started from (t2 , x) as an admissible stopping time for the problem started from
(t1 , x), we obtain WT (t2 , x) ≥ WT (t1 , x) by arguing as in (6.35). Thus, if (t1 , x) ∈ DT , then
0 ≥ WT (t2 , x) ≥ WT (t1 , x) = 0, so it follows that (t2 , x) ∈ DT . Therefore, the stopping set expands
with time, and t 7→ bT (t) is decreasing.

                            WHEN SHOULD ONE STOP THE MOST EXCITING GAME?                             45



                     0.25



                     0.20



                VT   0.15



                     0.10



                     0.05



                     0.00

                            0.0             0.2                0.4        0.6         0.8      1.0
                                                                     π



       Figure 1. Numerical plot of the value function x 7→ V (x) for the Aldous (dotted)
       and Bass (dashed) win-martingales with L2 –loss and constant transformed running
       cost c0 = 0.075. The vertical lines indicate the optimal stopping boundaries from
       Theorem 5.2, and the solid curve is x 7→ gL2 (x).

  If T = ∞ and c is decreasing, the reverse comparison gives
                                          "Z ∗                                  #
                                             τ∞ (t1 ,x)                      
            W∞ (t2 , x) − W∞ (t1 , x) ≤ E               c(t2 + u) − c(t1 + u) du ≤ 0.
                                                           0

Hence the continuation set expands, and t 7→ b(t) is increasing.                                     □
Remark 8.3. It should be noted that for the second case of Proposition 8.2 it is necessary that we
assume T = ∞. If T < ∞, then τT∗ (t1 , x) may not be admissible for the problem with initial data
(t2 , x). In fact, the set of stopping times over which the infimum is taken decreases, and so one
cannot expect to get a lower value alone from the decrease in the temporal cost.
  Thus, the monotonicity of the continuation region is governed by f /ρ2 , not by f alone. In
particular, an increasing running cost in the original time scale may still lead to an expanding
continuation region if the noise level increases sufficiently fast.
Example 8.4. We illustrate this point for the classical sequential testing win-martingale on the
horizon S = 1 with the same time scaling
                                                           ΠIs (1 − ΠIs )
                                                  dΠIs =     √            dWs ,
                                                                S−s
using the L2 –loss and three increasing original time costs.
   The left panel of Figure 2 uses
                                  k(s + α)
                                  f (s) =  , c(t) = k(1 + α − e−t )
                                   1−s
with k = 0.03 and α = 1. The transformed running cost is increasing, resulting in a shrinking
continuation region. The middle panel uses
                              f (s) = k(s + α),                  c(t) = k(1 + α − e−t )e−t ,

46                                WHEN SHOULD ONE STOP THE MOST EXCITING GAME?


with k = 0.24 and α = 0.01. The transformed running cost is nonmonotone, and so the resulting
optimal stopping boundary is correspondingly nonmonotone. The right panel uses the constant
running cost
                                       f (s) = k,      c(t) = ke−t ,
with k = 0.06. The transformed running cost is decreasing. Hence, the continuation region expands
over time.
  These three choices show that monotone running costs in the original time scale can produce
shrinking, nonmonotone, or expanding continuation regions after the time change. It can be verified
that all of the examples satisfy Assumption B. Namely, the first satisfies Assumption B.(iii).(a) and
B.(iii).(b) while the latter two satisfy only B.(iii).(a).


                       Shrinking                               Non-monotone                              Expanding
     1.0



     0.8



     0.6
 π




     0.4



     0.2



     0.0

           0.0   0.2   0.4       0.6   0.8   1.0   0.0   0.2     0.4       0.6   0.8   1.0   0.0   0.2   0.4       0.6   0.8   1.0
                             s                                         s                                       s



           Figure 2. Numerical plot of the optimal stopping boundaries for the classical se-
           quential testing win-martingale with L2 –loss and S = 1. The three panels corre-
           spond to transformed running costs that are increasing, nonmonotone, and decreas-
           ing, respectively. Solid curves are the optimal stopping boundaries while the dashed
           lines are γ and 1 − γ.

Example 8.5. Finally, we consider an oscillatory transformed running cost for the Aldous win-
martingale. We take S = 1, use the cross-entropy loss, and prescribe the transformed running cost
directly by
                                       c(t) = k1 + k2 sin(2πt),                               (8.1)
where k1 = 0.125 and k2 = 0.075. In the original time scale this corresponds to
                                        k1 + k2 sin(−2π log(1 − s))
                                f (s) =                             .
                                                   1−s
It can easily be verified that Assumption B holds, specifically with Assumption B.(iii).(b) by the
                                                                      ′
choice of k1 > k2 , while Assumption B.(iii).(a) does not hold since gCE is unbounded.
   The optimal stopping boundary is plotted in Figure 3. Since the transformed running cost
is periodic in t, the boundary oscillates in the transformed time variable. Consequently, when
viewed in the original time variable s, namely, as b(A(s)), the boundary need not have a limit as
s ↗ 1. This illustrates that the local C 1 –regularity of the boundary in transformed time cannot
be extended to the terminal time point. We give a proof of this fact in the following proposition.

                           WHEN SHOULD ONE STOP THE MOST EXCITING GAME?                                         47


                     1.0



                     0.8



                     0.6
                 π

                     0.4



                     0.2



                     0.0

                           0.0           0.2        0.4         0.6         0.8           1.0
                                                           s



        Figure 3. Numerical plot of the optimal stopping boundary for the Aldous win-
        martingale with cross-entropy loss and sinusoidal transformed running cost c(t) =
        k1 + k2 sin(2πt). The dashed curves show γ and 1 − γ.

Proposition 8.6. Consider an optimal stopping problem (2.3) such that the time transformation
obeys A(s) → ∞ as s → S. Assume, furthermore, that the transformed optimal stopping problem
satisfies Assumption B and the transformed running cost is given by (8.1) for some constants
k1 > |k2 | > 0. Then the optimal stopping boundary in the original problem s 7→ b∞ (A(s)) does not
converge as s → S.
Proof. Since A(s) → ∞ for s → S, we need to show t 7→ b∞ (t) does not converge as t → ∞. As
noted in Example 8.5, c is periodic with period 1, that is, c(t + 1) = c(t). Thus t 7→ V (t, x) is
periodic, and so by the characterizations of C in (3.3) and (4.1), it holds that t 7→ b∞ (t) is periodic.
Thus it is enough to show that the optimal stopping boundary is not constant.
  Assume for contradiction that b∞ (t) ≡ B and let
                                     τ (x) := inf{u ≥ 0 : Xux ̸∈ (1 − B, B)}.
It holds that E[τ (x)] < ∞ since the diffusion is nondegenerate in (1 − B, B). Then, by (8.1), the
value function is given by
                                                            "Z                        #
                              h                     i          τ (x)
                  V (t, x) = E g(Xτx(x) ) + k1 τ (x) + k2 E          sin(2π(t + u)) du       (8.2)
                                                                      0
                                   k2
                                      (cos(2πt)(1 − C(x)) + sin(2πt)S(x)),
                                 = H(x) +                                                                    (8.3)
                                   2π
where the second equality follows by integration and the trigonometric identity
                                    cos(a + b) = cos(a) cos(b) − sin(a) sin(b),
and we have defined the functions
              h                    i
    H(x) := E g(Xτx(x) ) + k1 τ (x) ,            C(x) := E[cos(2πτ (x))],         S(x) := E[sin(2πτ (x))].
By Theorem 4.2, smooth fit implies
                                      k2
                     g ′ (B) = H ′ (B−) +(− cos(2πt)C ′ (B−) + sin(2πt)S ′ (B−)),
                                      2π
for all t ≥ 0 where we have used that the terms in (8.3) are C 2 ((1 − B, B)). Since this holds for
all t ≥ 0, the last term must vanish. However, it is a linear combination of sine and cosine, so we

48                      WHEN SHOULD ONE STOP THE MOST EXCITING GAME?


must also have
                                       C ′ (B−) = S ′ (B−) = 0.                                     (8.4)
Now, let u(t, x) := E[cos(2π(t + τ (x)))]. Then u solves the Dirichlet problem,
                  ∂t u(t, x) + Lu(t, x) = 0,                            x ∈ (1 − B, B),             (8.5)
                                u(t, x) = cos(2πt),                     x ∈ {1 − B, B},             (8.6)
since the first exit time from (1 − B, B) is almost surely finite. Again
                                u(t, x) = cos(2πt)C(x) − sin(2πt)S(x),
so (8.5) yields                                                     
                    cos(2πt) LC(x) − 2πS(x) − sin(2πt) LS(x) + 2πC(x) = 0.
This implies
                             LC(x) = 2πS(x),       LS(x) = −2πC(x),                                 (8.7)
for x ∈ (1 − B, B), with C(B) = C(1 − B) = 1 and S(B) = S(1 − B) = 0.
   Note that (C(x), S(x)) is the mean of a unit vector. Defining
                                         q(x) := C 2 (x) + S 2 (x),
we have q(x) ≤ 1 and q(B) = q(1 − B) = 1. Furthermore, it holds that
                   Lq(x) = σ 2 (x) (C ′ (x))2 + (S ′ (x))2 + C(x)C ′′ (x) + S(x)S ′′ (x)
                                                                                        
                                                                                                    (8.8)
                         = σ 2 (x) (C ′ (x))2 + (S ′ (x))2 ≥ 0.
                                                          

By the one-dimensional maximum principle, see e.g. [29, Theorem 1.1.2], q is either constant or
q ′ (B−) > 0 since q(x) ≤ q(B) = q(1 − B) = 1. If q(x) ≡ 1, then q ′′ (x) = 0, so C and S are constant
by (8.8), and by the boundary conditions C(x) ≡ 1 and S(x) ≡ 0. But then, the second expression
in (8.7) states 0 = −2π, hence q cannot be constant. Calculating q ′ (B−) we get
                        0 < q ′ (B−) = 2C(B−)C ′ (B−) + 2S(B−)S ′ (B−) = 0
by (8.4). Hence, we reach a contradiction to the assumption of b∞ (t) ≡ B, proving the claim.           □
   The motivating games all exhibit the same temporal component of the diffusion ρ. However, it
should be clear from the time transformation in Section 2 that the methodology can handle more
general ρ. In fact, we did not use any monotonicity relations for ρ, and similarly, we did not make
use of S being finite. We will consider a specific example arising from sequential hypothesis testing,
following [14].
Example 8.7. Let R be a Gaussian random variable with mean m and variance ξ 2 , and consider
the observation process
                                         Ys = Rs + Ŵs
where Ŵ is a Brownian motion in the full model. The goal is to test the hypothesis H0 : R < 0
against H1 : R ≥ 0 upon sequential observation of Y . The posterior probability process is
                                           Πs = P(R ≥ 0 | Gs )
where (Gs )s≥0 is the filtration generated by Y , and it can be shown, see [14], that Πs solves the
stochastic differential equation
                                                ξφ(Φ−1 (Πs ))
                                         dΠs = p              dWs ,                                  (8.9)
                                                     1 + sξ 2
with some initial condition, where W is a Brownian motion adapted to the observation filtration
(Gs )s≥0 . Thus this process falls into the scope of win-martingales with separable diffusion coefficients
and
                                                                      ξ
                                σ(π) = φ(Φ−1 (π)),        ρ(s) = p
                                                                    1 + sξ 2

                         WHEN SHOULD ONE STOP THE MOST EXCITING GAME?                                      49


yielding the time transformation
                                                             exp(t) − 1
                              A(s) = log(1 + sξ 2 ),         Γ(t) =     ,
                                                                 ξ2
and specifically T = ∞ if S = ∞. A typical objective in sequential hypothesis testing is to consider
                                            Z ν                      
                                                                    π
                           v(s, π) := inf E      f (s + u) du + g(Πν ) ,                      (8.10)
                                          ν∈T Π       0
where the infimum is taken over stopping times with respect to the Ππ filtration such that the
expectation is finite. Here Ππ is the flow enlargement of (8.9), and g is the terminal penalty
stemming from a loss function as in Section 2.
   In [14] the authors consider problems such as (8.10) for more general posterior martingales, not
necessarily being on separable form but having a volatility coefficient which is decreasing in time.
Furthermore, they assume a constant time cost f (s) ≡ c0 > 0 and the hard classification problem.
The authors go on to study this problem in great detail to prove well-posedness and regularity
of the value function. In [14, Proposition 4.3] the authors prove that v is jointly continuous on
[0, ∞) × [0, 1] and remark that they expect the result to hold if s 7→ f (s) is increasing. Their
proof of joint continuity relies on temporal monotonicity of the value function v, and so by similar
arguments as in Proposition 8.2 one may indeed expect their proof to carry over.
   However, applying the time transformation to arrive at (2.9) with
                                                         
                                                exp(t) − 1 exp(t)
                                     c(t) = f
                                                    ξ2       ξ2
we can conclude that the postulated result can be extended to general f such that c satisfies
Assumption A.(ii), at least in the case of the posterior probability process in (8.9) stemming from
the Gaussian prior, under a smooth terminal penalty, such as the one induced by L2 –loss.
Example 8.8. If f (s) ≡ c0 > 0 in Example 8.7, then t 7→ c(t) is unbounded, so Assumption A.(v)
does not hold for large t, making instantaneous stopping optimal for such times. Consider the L2 –
loss, which gives a terminal cost of g(x) = x(1 − x). To obey Assumption A.(v) we may consider
the problem for an initial time horizon S < S ′ where
                                                      1 +
                                                      
                                         ′      1
                                       S =         −       .
                                              2πc0 ξ 2
If s ≥ S ′ , instantaneous stopping is optimal in (8.10) by the converse argument of Proposition 3.8.
If S ′ > 0, then 0 < T < T ′ := log(ξ 2 /(2πc0 )). For every such horizon T , we note that Assumption
B holds with a horizon-dependent extension of c(t) for t > T , specifically, t 7→ cT (t) can be made
increasing on R+ , e.g.
                                      (
                                        c(t)                            t≤T
                             cT (t) =                        λ   (T −t)
                                        MT − (MT − c(T ))e     T        t > T,
where MT = (1/(2π) + c(T ))/2 and λT = c(T )/(MT − c(T )). For every T < T ′ , it holds that
cT (t) ≥ c0 ξ −2 =: c for all t ≥ 0. Hence the optimal stopping boundary t 7→ bT (t) is decreasing by
Proposition 8.2 and bT (t) ≤ B ∗ < 1 where B ∗ is given in Theorem 5.2 with time cost c. It is thus
not hard to show by monotone limit arguments, for T → T ′ , similar to Proposition 6.1 and the
end of Proposition 6.13 that for the infinite-horizon optimal stopping problem (8.10) the optimal
stopping time is given by
                      ν ∗ = inf{s ∈ [0, S ′ ) : Ππs ̸∈ (1 − bT ′ (A(s)), bT ′ (A(s)))} ∧ S ′
where t 7→ bT ′ (t) := limT →T ′ bT (t) is decreasing with bT ′ (A(s)) ∈ [γ(A(s)), B ∗ ] for s < S ′ and
                                                        √
                                                            c0 t/2
                                                                  
                                                     −1
                                        γ(t) := Φ φ            e       ,
                                                           ξ

50                      WHEN SHOULD ONE STOP THE MOST EXCITING GAME?


where φ−1 is the inverse of φ restricted to [0, ∞).
  To compare, consider the following sequential inference problem studied in [13],
                                              h                    i
                                   v̂ := inf E ℓL2 (R, R̂ν ) + c0 ν ,
                                         ν

where R̂s = E [R | Gs ]. In [13] the authors show that this is a particularly simple problem, yielding
a deterministic optimal stopping time given by
                                                        1 +
                                                         
                                           ∗     1
                                         ν̂ = √ − 2           .
                                                  c0 ξ
That is, when seeking a point estimate of the realization of R under an L2 –loss with a constant
time cost, the optimal stopping rule is to use the point estimate at a specific deterministic time
point. On the other hand, when estimating the sign of R under an L2 –loss with a constant time
cost, the optimal stopping rule is nontrivial but occurs before a different specific deterministic time
point S ′ . Notably, there is no general order in the deterministic cutoffs of the decision times for
the two problems, meaning that if, say, c0 < 1/(4π 2 ), then S ′ > ν̂ ∗ . However, we may of course
still get ν ∗ < ν̂ ∗ .

                                             9. Conclusion
   This paper studied when to stop observing a posterior win-martingale and make a terminal
decision. Starting from a sequential “stop-and-declare” problem, we reduced the Bayes risk to an
optimal stopping problem for the posterior belief. For win-martingales with separable volatility, a
deterministic time change removes the deterministic time factor from the dynamics and transfers
it to the running cost. This gives a common framework for a general class of win-martingales such
as the Aldous, Bass, and binary sequential-inference martingales, while allowing general running
costs and terminal penalties.
   Under our standing assumptions, we characterized the optimal stopping rule by a free boundary.
In the homogeneous infinite-horizon problem, the continuation region is an interval with two con-
stant boundaries. Under the extended assumptions, the inhomogeneous finite- and infinite-horizon
problems have continuation regions with time slices of the form (1 − bT (t), bT (t)), and the first
exit from this region is optimal. We established that the value function is C 1 globally and C 1,2
away from the free boundary, proved C 1 regularity of bT before the terminal horizon, and derived
a nonlinear integral equation that characterizes the boundary uniquely. Importantly, these do not
rely on monotone properties of the temporal cost.
   Although the analysis captures many settings, it deliberately assumes that the time-changed
win-martingale remains in (0, 1) at every finite time, and therefore excludes models that can reach
{0, 1} in finite time after the time change. Thus, in the present setting, the game is revealed only in
the limit, or through a singular deterministic time factor at the terminal time. This leaves open the
early-termination formulation considered by Guo, Howison, Possamaı̈, and Reisinger [20], where the
win-probability martingale may be absorbed at 0 or 1 strictly before the prescribed horizon. This
includes cases such as the Wright–Fisher martingale and a Brownian motion absorbed at {0, 1}. In
such models, there are two distinct stopping mechanisms. Namely, these are the decision maker’s
voluntary stopping time and the exogenous termination time
                                    ζ := inf{s ≥ 0 : Πs ∈ {0, 1}}.
Extending the present theory to this setting would require incorporating absorbing endpoints that
are reached in finite time and understanding how the interaction between voluntary stopping and
exogenous game termination changes the geometry and regularity of the optimal boundary. We
leave this case for future work.

                           WHEN SHOULD ONE STOP THE MOST EXCITING GAME?                                           51


                                                  References
 [1] D. Aldous. What is the max-entropy win-probability martingale? https://www.stat.berkeley.edu/~aldous/
     Research/OP/max_ent_mg.html.
 [2] J. Backhoff, G. Pammer, and W. Schachermayer. The L2 gradient flow of the Bass functional in martingale
     optimal transport. Math. Financ. Econ., 19(4):665–686, 2025.
 [3] J. Backhoff, Z. Wang, and X. Zhang. Exciting games and Monge-Ampère equations. arXiv preprint
     arXiv:2412.01995, 2024.
 [4] J. Backhoff-Veraguas and M. Beiglböck. The most exciting game. Electronic Communications in Probability,
     29:1–12, 2024.
 [5] J. Backhoff-Veraguas, W. Schachermayer, and B. Tschiderer. The Bass functional of martingale transport. Ann.
     Appl. Probab., 35(6):4282–4301, 2025.
 [6] J. Backhoff-Veraguas and X. Zhang. Specific Wasserstein divergence between continuous martingales. Mathe-
     matics of Operations Research, 2026.
 [7] D. Brigo and F. Vrins. On the boundaries, asymptotic law and Bernoulli-Doob representation of homogeneous
     bounded martingales. arXiv preprint arXiv:2607.12365, 2026.
 [8] S. Campbell and K. K. Engelund. Embedding martingale diffusions as binary posteriors in sequential inference.
     arXiv preprint arXiv:2607.20373, 2026.
 [9] S. Campbell and Y. Zhang. A bayesian sequential soft classification problem for a brownian motion’s drift. arXiv
     preprint arXiv:2501.11314, 2025.
[10] T. De Angelis and D. Lamberton. A probabilistic approach to continuous differentiability of optimal stopping
     boundaries. Electronic Journal of Probability, 31:1–46, 2026.
[11] T. De Angelis and G. Peskir. Global C 1 regularity of the value function in optimal stopping problems. Ann.
     Appl. Probab., 30(3):1007–1031, 2020.
[12] T. De Angelis and G. Stabile. On Lipschitz continuous optimal stopping boundaries. SIAM J. Control Optim.,
     57(1):402–436, 2019.
[13] E. Ekström, I. Karatzas, and J. Vaicenavicius. Bayesian sequential least-squares estimation for the drift of a
     Wiener process. Stochastic Process. Appl., 145:335–352, 2022.
[14] E. Ekström and J. Vaicenavicius. Bayesian sequential testing of the drift of a Brownian motion. ESAIM Probab.
     Stat., 19:626–648, 2015.
[15] E. Ekström and Y. Wang. Multi-dimensional sequential testing and detection. Stochastics, 94(5):789–806, 2022.
[16] N. Gantert. Einige grosse Abweichungen der Brownschen Bewegung. PhD thesis, Rheinische Friedrich-Wilhelms-
     Universität Bonn, 1991.
[17] P. V. Gapeev and G. Peskir. The Wiener sequential testing problem with finite horizon. Stoch. Stoch. Rep.,
     76(1):59–75, 2004.
[18] P. V. Gapeev and A. N. Shiryaev. Bayesian quickest detection problems for some diffusion processes. Adv. in
     Appl. Probab., 45(1):164–185, 2013.
[19] P. V. Gapeev and Y. I. Stoev. On the sequential testing and quickest change-point detection problems for
     Gaussian processes. Stochastics, 89(8):1143–1165, 2017.
[20] G. Guo, S. D. Howison, D. Possamaı̈, and C. Reisinger. Randomness and early termination: what makes a game
     exciting? Probab. Theory Related Fields, 192(1–2):135–162, 2025.
[21] N. Ikeda and S. Watanabe. A comparison theorem for solutions of stochastic differential equations and its
     applications. Osaka Math. J., 14(3):619–633, 1977.
[22] P. Jaillet, D. Lamberton, and B. Lapeyre. Variational inequalities and the pricing of American options. Acta
     Appl. Math., 21(3):263–289, 1990.
[23] I. Karatzas and S. E. Shreve. Brownian motion and stochastic calculus, volume 113 of Graduate Texts in Math-
     ematics. Springer-Verlag, New York, second edition, 1991.
[24] I. Karatzas and S. E. Shreve. Methods of mathematical finance, volume 39 of Applications of Mathematics (New
     York). Springer-Verlag, New York, 1998.
[25] F. Klebaner and R. Liptser. When a stochastic exponential is a true martingale. Extension of the Beneš method.
     Theory Probab. Appl., 58(1):38–62, 2014.
[26] D. I. Lisovskii. Bayesian sequential testing problem for a Brownian bridge. Theory of Probability & Its Applica-
     tions, 63(4):556–579, 2019.
[27] G. Peskir. A change-of-variable formula with local time on curves. J. Theoret. Probab., 18(3):499–535, 2005.
[28] G. Peskir and A. Shiryaev. Optimal stopping and free-boundary problems. Lectures in Mathematics ETH Zürich.
     Birkhäuser Verlag, Basel, 2006.
[29] M. H. Protter and H. F. Weinberger. Maximum principles in differential equations. Springer-Verlag, New York,
     1984. Corrected reprint of the 1967 original.

52                         WHEN SHOULD ONE STOP THE MOST EXCITING GAME?


[30] P. E. Protter. Stochastic integration and differential equations, volume 21 of Stochastic Modelling and Applied
     Probability. Springer-Verlag, Berlin, second edition, 2005. Corrected third printing.
[31] R. T. Rockafellar and R. J.-B. Wets. Variational analysis. Springer-Verlag, Berlin, 1998.
[32] A. N. Shiryaev. Two problems of sequential analysis. Cybernetics, 3(2):63–69, 1967.
[33] J. Wolfers and E. Zitzewitz. Prediction markets. Journal of Economic Perspectives, 18(2):107–126, 2004.
