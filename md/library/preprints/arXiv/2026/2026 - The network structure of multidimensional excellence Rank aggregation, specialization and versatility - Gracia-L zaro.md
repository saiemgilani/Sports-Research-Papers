<!-- source: library/preprints/arXiv/2026/2026 - The network structure of multidimensional excellence Rank aggregation, specialization and versatility - Gracia-L zaro.pdf -->
<!-- item: https://arxiv.org/abs/2612.33795 -->
<!-- authors: Carlos Gracia-Lázaro -->
<!-- machine conversion from the stored PDF via pdftotext, 2026-12-22; equations, tables and figures are NOT preserved - consult the PDF for those -->

# The network structure of multidimensional excellence: Rank aggregation, specialization and versatility

                                                    The network structure of multidimensional
                                                  excellence: Rank aggregation, specialization and
arXiv:2612.33795v1 [physics.soc-ph] 21 Dec 2026




                                                                    versatility
                                                                           Carlos Gracia-Lázaro
                                                    School of Architecture and Technology, Universidad San Jorge, Spain


                                                                                     Abstract
                                                        Countries may export different products, researchers may con-
                                                    tribute to several scientific fields, and athletes may compete in differ-
                                                    ent disciplines. In each of these systems, entities can be ranked across
                                                    multiple domains whose populations differ in size and overlap only
                                                    partially. Comparing entities that occupy leading positions in a single
                                                    ranking with those that perform well across several rankings poses a
                                                    natural problem of aggregation. How does the structure of partici-
                                                    pation shape the measurement and distribution of multidimensional
                                                    excellence? Although participation in additional domains can increase
                                                    individual scores, the concentration of high achievements among the
                                                    same individuals can reduce the average score of the population, even
                                                    when the distribution of achievements within each domain remains
                                                    unchanged. To study this problem, we represent a collection of rank-
                                                    ings as a weighted bipartite network linking entities to the domains in
                                                    which they are ranked. We introduce an index that rewards additional
                                                    achievements with geometrically decreasing weights and allows us to
                                                    vary the relative importance of versatility, selectivity and ranking size.
                                                    By expressing the index as an integral over a threshold filtration of
                                                    the network, we derive its exact conditional mean and variance under
                                                    independent rank permutations within domains. We also obtain an
                                                    exact expression for the expected overlap between domains under a
                                                    microcanonical ensemble preserving both degree sequences. As an
                                                    empirical application, we study three competitive sports, namely
                                                    alpine skiing, cycling and swimming, where the two sets of nodes
                                                    represent athletes and disciplines. In 33 of the 34 sex–year strata
                                                    examined, the observed mean score was below its expectation under
                                                    independent within-domain rank permutations. The three systems
                                                    differ substantially in their patterns of participation. In cycling, the
                                                    exact microcanonical expectation illustrates how adding a discipline
                                                    can change the expected overlap between two others while leaving
                                                    their observed overlap unchanged.


                                                                                        1
Keywords: bipartite networks; rank aggregation; specialization; versatil-
ity; null models; sports analytics


1    Introduction
The assessment of excellence across multiple activities poses a problem that
is simultaneously individual and structural. An individual may achieve
the highest possible performance in one activity, compete successfully in
several related activities, or exhibit a combination of moderate performances
in otherwise distinct domains. These profiles cannot generally be ordered
without specifying the relative value attributed to peak achievement and
breadth. Moreover, the set of activities available to an individual is not
independent of the opportunities, constraints and capabilities underlying
participation. A multidimensional ranking should therefore be interpreted
in the context of the network of activities from which it emerges.
    Competitive sport provides a particularly transparent instance. In cy-
cling, for example, road racing, cyclocross, mountain biking and track events
differ in their competitive populations and in the physiological, technical
and institutional requirements of participation. The corresponding rank-
ings are ordinarily constructed using discipline-dependent rules, and the
number of ranked competitors can differ substantially. Direct addition of
federation points is consequently not meaningful without an external cal-
ibration. Conversely, counting the number of activities in which an ath-
lete competes disregards performance. Similar problems arise in research,
economic production and other settings in which entities are evaluated in
partially overlapping domains.
    Rank aggregation is a well-established subject. Ordered weighted av-
eraging (OWA) operators assign weights to the ordered values of criteria
rather than to their identities [1]. Rank-dependent scoring rules combine
positional scoring with such aggregation [2]. In sports, multidimensional
measures have been used to construct robust comparisons of Tour de France
riders [3]. These precedents imply that an ordered or nonlinear sum of rank-
derived scores is not, in itself, a new class of aggregation operators. Our
concern is instead the joint problem of aggregation over partially overlap-
ping, heterogeneous-sized rankings, the interpretation of resulting scores in a
bipartite network, and their calibration against structural and performance
null models.
    Related questions arise in multilayer networks, where the same individ-
uals may participate in several layers and their positions across layers may
be correlated [4]. A complementary literature considers specialization and


                                      2
diversification as network properties. Bipartite interaction networks provide
natural representations of ecological specialization [5] and economic capabil-
ities [6]. Community detection and statistically validated projections allow
the identification of nontrivial patterns in two-mode networks [7, 8]. These
methods address interactions or joint participation, but do not by them-
selves distinguish highly ranked achievements from marginal participation.
Here we retain the ordinal performance information on the edges, and use
it to develop a filtration of the network indexed by achievement threshold.
    Our contributions are threefold. First, we specify a parsimonious index
with explicit and interpretable controls over peak achievement, versatility
and rank normalization.
    Second, rather than proposing a new class of aggregation operators, we
exploit the threshold representation of the index to connect ordered rank
aggregation with the statistical mechanics of bipartite networks. This con-
nection enables the exact derivation of the individual conditional mean and
variance under independent within-discipline rank permutations, accounting
simultaneously for heterogeneous ranking sizes and individual participation
profiles. In particular, these moments can be obtained without enumerating
all possible permutations or relying on Monte Carlo estimation.
    Third, we derive an exact expression for the expected overlap between
disciplines under a uniform microcanonical ensemble preserving both de-
gree sequences. Together with the conditional rank-permutation moments,
this result provides a complementary analytical framework for separating
the structural organization of participation from the association of achieve-
ments. The framework can be extended to systems with hierarchical disci-
plines and repeated observations. A controlled synthetic example illustrates
the implementation, followed by an empirical application to three competi-
tive sports—alpine skiing, cycling, and swimming—that highlights distinct
participation patterns and structural baselines.


2    Weighted bipartite representation
Let G = (A, D, E) be a simple bipartite graph, with individuals A =
{1, . . . , n}, disciplines D = {1, . . . , m} and edges indicating observed ranked
participation within a fixed observation window. Its incidence matrix is
B ∈ {0, 1}n×m , with entries Bij = 1 if individual i has a valid rank in
discipline j. Denote the two sets of degrees by
                                m
                               ∑︂                        n
                                                        ∑︂
                        di =         Bij ,       Nj =         Bij .            (1)
                               j=1                      i=1



                                             3
The number Nj is the actual size of the ranking, not the number of in-
dividuals in the union of rankings. We exclude empty ranking columns.
Under complete coverage, each discipline provides an ordinal position rij ∈
{1, . . . , Nj } for every attached individual, with r = 1 the best position. Ties
may be represented by midranks, retaining the observed multiset of rank
values in subsequent randomizations.
    The absence of an edge is not interpreted as evidence of poor perfor-
mance. It represents the absence of an observed ranked achievement. Ac-
cordingly, the index is a measure of realized excellence, not latent capability.
A missing ranking due to an unavailable source is not equivalent to a known
absence of participation: the former must be recorded as missing coverage
and handled by restricting the analysis or reporting uncertainty. For nota-
tional simplicity, we initially assume that all rankings in a defined stratum
are fully observed.
    We normalize rank positions according to
                                      rij − 1
                          xij = 1 −           ,     Bij = 1.                  (2)
                                        Nj

The best rank receives unit score and the bottom rank receives 1/Nj in an
untied ranking. This convention ensures that an observed achievement is
positive, while maintaining invariance to monotonic transformations of the
original performance scale. It neither implies that all disciplines are equally
competitive nor estimates the magnitude of the gap between adjacent com-
petitors.
    Introduce the local edge score
                     {︄ γN η
                       xij j , Bij = 1,
               wij =                      γ > 0, 0 ≤ η ≤ 1.                 (3)
                       0,      Bij = 0,

The exponent γ controls selectivity. Larger values emphasize the highest-
ranked achievements. The exponent η controls how absolute rank and rank-
ing size enter the transformation. At η = 0 the score depends only on the
relative position specified by Eq. (2). At η = 1, for fixed r,
                           (︃            )︃γN
                                   r−1
                    lim         1−              = exp[−γ(r − 1)].             (4)
                   N →∞             N

More generally, at fixed r and large N , log w = −γ(r − 1)N η−1 + O(N η−2 ).
Thus η = 1 suppresses the tendency for fixed non-leading ranks to approach
unit score as the ranking grows. At fixed relative position, however, in-
creasing η penalizes larger rankings. This is a normative choice about what

                                           4
constitutes a high achievement, not an estimate of field strength. All first
ranks score one regardless of N . An explicit reward for larger competitive
populations would require a distinct factor.
   The numerical scale of γ is not invariant to η: changing η can make
the transformation extremely selective. For matched comparisons, a useful
equivalent parameterization is
                                             γ (Nj /N∗ )η
                              wij = xij∗                    ,                (5)
with a common prespecified reference N∗ > 0 and γ∗ = γN∗η . This is a repa-
rameterization, not a new functional form. For a common reference ranking
with fixed N∗ , the value at a specified rank or percentile is unchanged as η
varies. We retain Eq. (3) as the general definition and report the reference
scale whenever parameter comparisons use Eq. (5).


3    A geometrically discounted excellence index
For individual i, let wi(0) ≥ wi(1) ≥ · · · ≥ wi(di −1) be the nonzero edge
weights in decreasing order. Define
                                    i −1
                                   d∑︂
                  Si (α, γ, η) =           αk wi(k) ,           0 ≤ α < 1.   (6)
                                   k=0

An empty sum is zero. When α = 0, the convention is α0 = 1, and only the
maximum weight contributes. Equivalently, absent edges can be padded
with zeros and the sum can run to m − 1. The baseline α = 1/2, γ =
1, η = 0 gives successive achievements geometrically diminishing weights
while retaining the simple rank normalization.
    The distinction from an ordinary weighted mean is consequential: the
geometric weights are not normalized by an individual’s observed degree. A
degree-dependent normalization would penalize a champion for recording an
additional weaker performance. By using a common scale, we deliberately
retain participation breadth as part of realized excellence. If a unit upper
bound is desired, the common transformation (1−α)Si preserves the ranking
for fixed α; for comparisons across α a finite-m normalization Si (1−α)/(1−
αm ) is also possible.
Proposition 1 (Basic properties). For fixed 0 ≤ α < 1 and local scores in
[0, 1], the index is invariant to permutations of discipline labels, nondecreas-
ing in every local score, and satisfies
                                            1 − αdi    1
                        wi(0) ≤ Si ≤                <                        (7)
                                             1−α      1−α

                                              5
for nonempty finite profiles and 0 < α < 1. Appending a positive score,
without changing existing scores, increases Si strictly for 0 < α < 1. For
α = 0, the index equals the maximum.
Proof. The ordered entries are coordinatewise monotone and all coefficients
are nonnegative. The upper bound follows from replacing every entry by
one. Appending a positive value to the zero-padded vector cannot decrease
any order statistic and strictly increases at least one of them. All coefficients
are strictly positive if α > 0. Permutation invariance follows from sorting.


    The append property applies to a fixed set of former scores: it does not
assert that the index of an athlete is unaffected by changes in the rankings
of others or by revisions to the ranking population.
Proposition 2 (Diminishing returns and aggregation of disjoint profiles).
On a fixed set of nonnegative scores, S is a monotone submodular set func-
tion. For disjoint subsets of achievements U, V ,
               max[S(U ), S(V )] ≤ S(U ∪ V ) ≤ S(U ) + S(V ).                (8)
    The proof is given in Section 4, following Proposition 4. It formalizes
diminishing marginal credit to additional achievements of a given quality.
It does not impose a penalty for having diverse achievements.
    The limit α → 1− gives the sum of local scores on a finite profile. For
γ → 0+ all observed ranks approach one, so the index becomes (1−αdi )/(1−
α). For γ → ∞, only first ranks contribute (with ties at rank one treated
according to the rank convention). The parameters thus interpolate between
the valuation of specialization and breadth, and between participation and
exceptional positions. The index is nondecreasing in α and nonincreasing in
γ and η for a fixed profile under Eq. (3), though the ordering of individuals
can change in either direction.

3.1   Specialist–generalist crossover
For a champion in one discipline, S = 1. A generalist achieving the same
local score z in d disciplines has S = z(1 − αd )/(1 − α) and outranks that
champion precisely when z exceeds
                                        1−α
                                 zc =          .                             (9)
                                        1 − αd
At α = 1/2, two performances must each exceed 2/3, and three must each
exceed 4/7. These are transformed local scores, not raw percentiles. Con-
versely, for α > 0, a champion with a second positive achievement always

                                        6
exceeds an otherwise identical single-discipline champion. The crossover is
a value judgment made transparent rather than an empirically established
equivalence of athletic performance.

3.2    Parameter-independent dominance
Although the index generally induces parameter-dependent rankings, some
comparisons are invariant under the entire family of aggregation rules.
   For an observed achievement, define the nonnegative rank loss

                                ℓij = − log xij .                         (10)

The transformed local score can then be expressed as

                            wij = exp(−γNjη ℓij ).                        (11)

Proposition 3 (Parameter-independent dominance). Consider two indi-
viduals a and b, with da ≥ db . Suppose there exists an injective matching ϕ
from the achievements of b into those of a such that, for every achievement
j of b,

                                  ℓa,ϕ(j) ≤ ℓbj ,                         (12)
                            Nϕ(j) ℓa,ϕ(j) ≤ Nj ℓbj .                      (13)

Then
                           Sa (α, γ, η) ≥ Sb (α, γ, η)                    (14)
for every 0 ≤ α < 1, γ > 0 and 0 ≤ η ≤ 1.

Proof. For 0 < η < 1, observe that

                              N η ℓ = ℓ1−η (N ℓ)η .                       (15)
                                            η
The two inequalities therefore imply Nϕ(j)    ℓa,ϕ(j) ≤ Njη ℓbj . The endpoint
cases follow directly from the assumptions. Since the exponential transfor-
mation is decreasing in the rank loss, every matched achievement of a has a
local score at least as large as its counterpart in b. Sorting these scores and
padding the shorter profile with zeros preserves componentwise dominance.
The result follows from the nonnegative geometric aggregation weights.

    This sufficient condition defines a parameter-independent preorder on
individuals, and hence a partial order on the corresponding equivalence
classes of mutually dominating achievement profiles. It distinguishes com-
parisons that follow from the observed achievement profiles themselves from

                                       7
those that depend on the normative valuation of specialization, selectivity
and ranking size. In empirical applications, the fraction of comparable pairs
and the set of undominated individuals provide complementary descriptors
of ranking robustness.


4    Threshold filtration and exact conditional null
     moments
The index admits a network interpretation beyond its expression as an or-
dered weighted sum. For t ∈ [0, 1] define a thresholded bipartite graph
                                                    ∑︂
             Bij (t) = Bij 1{wij > t},     Ci (t) =    Bij (t).         (16)
                                                       j

The family G(t) forms a nested sequence of subgraphs: increasing the
threshold progressively removes lower achievements. The degree trajectory
Ci (t) describes the breadth of an individual’s excellence at every threshold.
Proposition 4 (Filtration identity). The index can be written as
                    ∫︂ 1
                                                  1 − αc
              Si =       hα (Ci (t)) dt, hα (c) =        .               (17)
                      0                           1−α
Here h0 (0) = 0 and h0 (c) = 1 for c > 0.
                                                   ∫︁ 1
Proof. Each ordered weight satisfies wi(k) = 0 1{wi(k) > t} dt. For each
threshold precisely the first Ci (t) terms in the ordered sum contribute. Sum-
ming the resulting geometric progression proves the identity.
Proof of Proposition 2. Let U ⊆ V be two sets of achievements and let
e ∈
  / V be an additional achievement of weight z. By Proposition 4, its
marginal contribution to U is
                                               ∫︂ z
             ∆S(e | U ) = S(U ∪ {e}) − S(U ) =      αCU (t) dt,  (18)
                                                   0
where CU (t) denotes the number of achievements in U with weight greater
than t. Since CU (t) ≤ CV (t) for every t and 0 ≤ α < 1, we obtain
                        ∆S(e | U ) ≥ ∆S(e | V ) ≥ 0.                     (19)
This establishes submodularity and monotonicity. For disjoint sets U and
V , submodularity gives
            S(U ∪ V ) ≤ S(U ) + S(V ) − S(∅) = S(U ) + S(V ).
The lower bound follows from monotonicity.

                                      8
    Mathematically, Eq. (17) is a Choquet integral with the cardinality-
based capacity hα (|U |) (normalized by hα (m) if necessary); the general
OWA–Choquet equivalence is established in the aggregation literature [9].
Our use of this identity is to link the weighted network filtration to condi-
tional rank-null moments, rather than to claim a new integral representation
for OWA operators in general.
    Equation (17) supplies a common language for individual and collec-
tive outcomes. At each threshold, the network determines both the degrees
entering the index and the distribution of shared high-level achievements
across disciplines. It therefore permits the comparison of compatibility net-
works at different levels of excellence without a single arbitrary top-K cut.

4.1   Conditional rank-permutation ensemble
Retain the complete observed matrix B and independently permute all ranks
within each discipline. This preserves di , Nj , the observed compatibility
structure and the marginal distribution of local scores. It removes the asso-
ciation between an individual’s identity and its relative performance in each
discipline. For an attached individual the probability of exceeding threshold
t in discipline j is
                                 1 ∑︂
                        pj (t) =          1{wℓj > t}.                    (20)
                                 Nj
                                   ℓ:Bℓj =1

For an individual with neighborhood Di , Ci (t) is a sum of independent, gen-
erally nonidentical Bernoulli variables. Its probability generating function
at α is                           ∏︂
               E0 [αCi (t) | B] =    [1 − (1 − α)pj (t)] ≡ Pi (t).       (21)
                               j∈Di

By Proposition 4,
                                              ∫︂ 1
                                     1
                 µi ≡ E0 [Si | B] =                  [1 − Pi (t)] dt.   (22)
                                    1−α        0

All pj are step functions determined by the empirical rank multisets, so the
integral can be evaluated exactly by summing over the distinct local score
levels. The expression remains valid when rank lists include ties.
    An analogous expression gives the variance. For s ≤ t, the two indicators




                                      9
for one discipline are nested. Consequently
                                   ∏︂
                       Qi (s, t) =    [1 − (1 − α)pj (s)
                                         j∈Di

                                             − α(1 − α)pj (t)]            (23)
                                                 Ci (s)+Ci (t)
                                       = E0 [α                   | B].

Extending Qi symmetrically to s > t gives
                           ∫︁ 1 ∫︁ 1
                                 0 [Qi (s, t) − Pi (s)Pi (t)] ds dt
                   σi2 =    0
                                                                    .     (24)
                                           (1 − α)2

These expressions provide exact individual conditional moments. However,
the scores of different individuals are not independent under this null en-
semble, since ranks are assigned without replacement within each  ∑︁discipline.
   For example, the variance of the population mean S = n−1 i Si is
                               ⎡                                ⎤
                            1 ⎣∑︂ 2        ∑︂
            Var0 (S | B) = 2        σi + 2    Cov0 (Si , Sj | B)⎦ .       (25)
                            n
                                         i             i<j

The individual variances alone are therefore insufficient to characterize un-
certainty at the population level.
    For system-level statistics, including population averages, dispersion
measures, degree-conditioned distributions and correlations between indi-
vidual indicators, we propose sampling the joint null distribution by in-
dependently permuting complete ranking columns. Each null realization
                                               (b)      (b)
produces a complete score vector S(b) = (S1 , . . . , Sn ), from which the
statistic of interest is recomputed.
    This procedure preserves the dependence induced by the assignment
of ranks without replacement. Independently sampling each individual’s
marginal null distribution would, in contrast, destroy this dependence and
could lead to incorrect uncertainty estimates.
    The exact individual variance can be computed through the same parti-
tion of [0, 1] used for the mean, although the double integral may be costly
for large heterogeneous lists. Joint permutation sampling thus complements,
rather than replaces, the analytical results.

4.2   Large-ranking limit
For independent complete untied rankings whose sizes tend to infinity, at
η = 0 the relative scores approach independent U (0, 1) variables. For d

                                                10
   rankings, the (k + 1)th largest value is Beta distributed with parameters
   (d − k, k + 1). Hence
                                                d−1
                                                ∑︂         Γ(d + 1)Γ(d − k + γ)
                                   E0 S(d) =          αk                        .                         (26)
                                                           Γ(d + 1 + γ)Γ(d − k)
                                                k=0

   The degree dependence persists even in the absence of correlated perfor-
   mance (Fig. 1). In particular, at fixed α < 1 and γ > 0, this expression
   tends to 1/(1 − α) as d → ∞: the first finitely many order statistics con-
   verge to one, and the remaining geometric tail is uniformly bounded. Thus
   boundedness alone does not eliminate the advantage of many opportunities.

                              (a) Local scores                                     (b) Independent ranks
                    1.0                                                                =1
                                                                             1.5       =4
                    0.8
Transformed score




                                                                                       = 16
                                                            Expected index




                    0.6                    N=100                             1.0
                                           N=1,000
                    0.4                    N=10,000
                                                                             0.5
                    0.2
                    0.0                                                      0.0
                          0          50               100                                5           10
                                Absolute rank                                        Number of rankings
   Figure 1: (a) Local scores at fixed absolute rank for η = 0 (solid, γ = 4) and
   η = 1 (dashed, γ = 0.04), matched at N = 100. (b) Exact continuous-limit
   expectation, Eq. (26), with α = 1/2 and three selectivity values.
            Alt text: Two plots show local score decay with rank and increasing expected index
                                                with degree.

       A complementary score is Zi = (Si − µi )/σi when σi > 0. A conditional
   percentile or permutation tail probability can be reported when the distri-
   bution is skewed or discrete. This adjusted statistic must not replace the
   raw index silently: Si rewards realized breadth and achievement, whereas
   Zi assesses whether the profile is exceptional relative to its observed oppor-
   tunities. A world champion in a very small ranking may have little variance
   under the null, and the adjusted statistic may be undefined. Neither mea-
   sure establishes a causal effect of diversification.



                                                             11
4.3   Concordance and population-level excellence
The sum of individual scores does not necessarily increase when rank associ-
ation becomes stronger. Consider a common population ranked in precisely
two disciplines. For any participant,

                  Si = wi1 + wi2 − (1 − α) min(wi1 , wi2 ).            (27)

The sums of the two marginal weights are invariant to within-discipline
permutations. Therefore increasing the sum of shared excellence (the sum
of minima) decreases aggregate S. In this case, perfect positive rank de-
pendence maximizes the sum of minima by the rearrangement inequality,
while opposite rank orders minimize it. More generally, the integrand in
Eq. (17) is concave in threshold degree: transferring a high-level achieve-
ment from an already highly connected individual to an individual with
fewer high-level achievements increases total threshold credit. Individual
versatility and population-wide distribution of excellence are thus distinct
objects. This relationship motivates separate measures of joint achievement
and individual rank aggregation rather than interpreting the system-wide
mean as a direct measure of cross-discipline complementarity.


5     Network structure and complementary null en-
      sembles
5.1   Participation overlap
The projection of B onto the discipline layer has entries
                             ∑︂
                      Ojk =      Bij Bik ,    j ̸= k.                  (28)
                               i

Raw overlap is affected by the sizes of disciplines and by the distribu-
tion of individual degrees. We therefore compare it with a binary bipar-
tite ensemble preserving both degree sequences. A canonical alternative is
the bipartite configuration model with independent edges and probabilities
πij = ai bj /(1 + ai bj ), where the expected degrees match the observations
[8, 10]. Under this ensemble Ojk follows a Poisson-binomial distribution
with summands of probabilities πij πik . In the microcanonical alternative,
exact row and column sums are preserved, for example by Curveball trades
[11]. These two ensembles need not give identical results, especially for
sparse or highly heterogeneous graphs.



                                     12
5.2   Exact microcanonical expectation of participation over-
      lap
Under the uniform microcanonical ensemble, the expected overlap between
two disciplines can be expressed exactly in terms of the number of binary
matrices with prescribed margins.
   Let d = (d1 , . . . , dn ) and N = (N1 , . . . , Nm ) denote the observed row
and column degree sequences, respectively. Define
                         ⃓{︂                                        }︂⃓
          Ω(d, N) = ⃓ B ∈ {0, 1}n×m : B1m = d, B ⊤ 1n = N ⃓ ,                (29)
                         ⃓                                            ⃓

where degree vectors are understood as column vectors and Ω is zero for
infeasible margins. Both individuals and disciplines are labelled.
    For a subset A ⊆ D, let 1A denote its incidence vector in the disci-
pline space, and let d−i denote the degree sequence obtained by removing
individual i.

Proposition 5 (Exact microcanonical overlap). For any feasible degree
sequences d and N, the expected participation overlap between two distinct
disciplines j and k under the uniform fixed-margin ensemble is

                                n
                               ∑︂            ∑︂
                                                        Ω(d−i , N − 1A )
                               i=1        A⊆D
                                     |A|=di , {j,k}⊆A
               Etop [Ojk ] =                                               .   (30)
                                                   Ω(d, N)

Proof. By linearity of expectation,
                                        n
                                       ∑︂
                     Etop [Ojk ] =           Pr(Bij = Bik = 1).                (31)
                                             top
                                       i=1

Fix individual i and a possible neighbourhood A ⊆ D of size di containing
both j and k. Once this neighbourhood is specified, the remaining incidence
matrix has row degrees d−i and column degrees N − 1A . The number of
admissible completions is therefore Ω(d−i , N − 1A ).
   Distinct neighbourhoods of the same individual define disjoint sets of
matrices. Summing their cardinalities and dividing by the total number of
admissible matrices gives the joint inclusion probability for that individual.
Summation over individuals proves the result.

   Individuals with the same degree are exchangeable under the uniform
microcanonical ensemble. Writing nq = |{i : di = q}| and denoting by d(−q)

                                             13
the sequence obtained by removing one occurrence of degree q, Eq. (30)
reduces to
                       ∑︂        ∑︂
                           nq            Ω(d(−q) , N − 1A )
                             q≥2          A⊆D
                            nq >0    |A|=q, {j,k}⊆A
            Etop [Ojk ] =                                       .        (32)
                                               Ω(d, N)

    The expression is valid for arbitrary feasible degree sequences. Its com-
putational cost depends on the number of disciplines, the distribution of
degrees and the complexity of counting matrices with prescribed margins.
Recursive counting methods exploiting symmetries among equal-degree rows
can make exact evaluation practical in suitable regimes [12].
    In particular, individuals of degree one contribute indirectly through the
number of admissible completions, although they cannot contribute directly
to any pairwise overlap. This distinction is especially relevant in systems
dominated by specialists.
    A useful consistency condition follows from the conservation of the total
number of pair incidences. Every admissible matrix satisfies
                                              n (︃ )︃
                               ∑︂            ∑︂   di
                                     Ojk =              .                (33)
                                                    2
                               j<k           i=1

Consequently,
                                                   n (︃ )︃
                            ∑︂                    ∑︂   di
                                  Etop [Ojk ] =           .              (34)
                                                       2
                            j<k                   i=1

The microcanonical ensemble thus redistributes a fixed total number of pair
incidences among discipline pairs. This constraint induces dependence be-
tween projected overlaps and provides a direct numerical consistency check.
    The exact structural expectation complements the conditional perfor-
mance moments derived in Section 4. The two ensembles condition on
different information. The structural ensemble fixes the degree sequences
and randomizes participation, whereas the rank-permutation ensemble fixes
the complete participation network and randomizes achievements.

5.3   Statistical assessment of structural overlap
The standardized participation overlap is defined as

                                  Ojk − Etop [Ojk ]
                             Tjk = √︁               ,                    (35)
                                     Vartop [Ojk ]


                                          14
whenever the denominator is positive. Positive and negative values indicate
more and less joint participation than expected, respectively.
    When exact calculation is computationally prohibitive, the null moments
can be estimated by sampling. If Markov chain methods are used, conver-
gence and autocorrelation should be assessed for the observables of interest.
    Standardized overlaps are descriptive measures. Statistical inference
requires appropriate null tail probabilities and, when several discipline pairs
are tested, a multiple-testing correction that accounts for the dependence
between tests.

5.4   Performance association on the fixed network
Joint participation does not necessarily imply that the same individuals
perform well in both disciplines. Let
                             Ijk = {i : Bij Bik = 1}                      (36)
denote the set of individuals ranked in both disciplines. We measure rank
concordance within this set using Spearman’s correlation coefficient,
                  ρjk = corSpearman ({rij }i∈Ijk , {rik }i∈Ijk ).         (37)
Spearman correlations are computed by reranking within the common set,
and are undefined for constant ranks or insufficient shared participants.
They quantify concordance within the selected population, not similarity of
the absolute percentile distributions or transferability of ability. An inde-
pendent rank-permutation test on B assesses whether the observed concor-
dance is atypical given its shared set size and the marginal rank distribu-
tions.
    To distinguish the overlap of excellent participants from concordance at
all ranks, define                  ∑︂
                         Ojk (t) =     Bij (t)Bik (t).                   (38)
                                      i
Under the rank-null ensemble, its expectation is exactly
                       E0 [Ojk (t) | B] = Ojk pj (t)pk (t).               (39)
For two thresholds s, t the corresponding expression is Ojk pj (s)pk (t). A
threshold-integrated excess can be defined by
                    ∫︂ 1
              Ljk =      [Ojk (t) − Ojk pj (t)pk (t)] dt
                      0
                     ∑︂                           ∫︂ 1
                  =       min(wij , wik ) − Ojk        pj (t)pk (t) dt. (40)
                     i∈Ijk                         0



                                          15
Unlike Spearman correlation, Ljk is expressly sensitive to the level of joint
achievements, and it has expectation zero under the fixed-topology null.
The scale of Ljk grows with overlap; for pairwise comparison we propose
its permutation-standardized residual (where defined), or division by Ojk as
an effect-size measure. The use of a common threshold is meaningful only
under a common local scoring convention; alternative γ, η values should be
treated as sensitivity analyses.
    These statistics distinguish three possibilities: joint participation with-
out performance concordance, performance concordance in a small shared
set, and substantial excess joint excellence. A two-layer representation of
discipline compatibility can therefore retain validated topological links sep-
arately from performance links. The original bipartite incidence matrix
remains the primary data object; projected links are not direct interactions
between disciplines.


6    Synthetic demonstration
To illustrate the approach in a controlled setting, we generate an artificial
network with 600 individuals and 12 disciplines partitioned into three groups
of four. Each individual is assigned a preferred group uniformly and draws a
degree from {1, 2, 3, 4, 5} with probabilities (0.24, 0.27, 0.25, 0.16, 0.08). Dis-
ciplines are sampled without replacement, with relative sampling weight
seven for disciplines in the preferred group and one otherwise. The syn-
thetic system is deliberately constructed to contain known structural and
performance associations. Its purpose is therefore not to validate the empir-
ical relevance of the indicator or to establish its superiority over alternative
measures, but to illustrate the interpretation of its components under con-
trolled conditions and to verify their numerical implementation.
    Recovering a planted pattern in this setting is a consistency check, not
independent evidence that the same pattern exists in competitive systems.
Empirical validation requires independent datasets, and a systematic syn-
thetic validation would additionally require variation in network size, degree
heterogeneity, association strength and the data-generating mechanism.
    For each individual and group we draw an independent standard normal
latent variable uic . Within discipline j in group c(j), participants are or-
dered by the synthetic performance uic(j) + 0.6ϵij , where ϵij is independent
standard normal noise. This construction creates both participation overlap
and concordance within groups, but the two mechanisms are distinct. It is
not a physiological model of sport.
    We use α = 1/2, γ = 4, η = 0. Starting from the synthetic incidence


                                        16
matrix, we perform 10,000 attempted Curveball trades followed by 2,500 at-
tempted trades before each of 199 retained matrices. Both degree sequences
are verified after each retained sample. We estimate the mean and standard
deviation in Eq. (35) using the sample mean and sample standard deviation
of the corresponding overlaps. Since mixing has not been independently
assessed, these estimates are used exclusively for descriptive purposes. The
fixed-topology ensemble consists of 499 independent within-discipline rank
permutations. All random draws use a fixed seed.
    The generated network has 1,549 edges and discipline populations be-
tween 109 and 147. Mean standardized participation overlap is 5.57 within
the planted groups and −2.14 between groups. The corresponding mean
Spearman correlations are 0.746 and 0.066 (Fig. 2). The overall mean of
the pairwise correlations is 0.251, compared with approximately zero under
independent rank permutations. The integrated excess of shared excellence
per common participant (Eq. (40)) averages 0.072 within planted groups
and 0.006 between them. These descriptive outcomes distinguish the two
planted patterns, without presupposing that they are equivalent.
    The mean raw index is 0.403, below the exact rank-null expectation
of 0.444. The root mean squared difference between the exact individual
null means and their Monte Carlo estimates is 0.015. As illustrated in
Fig. 3, the mean index rises with degree in both the generated network
and the null. The observed mean lies below the null expectation in every
degree stratum for this realization. This is compatible with the mechanism
discussed after Eq. (27): concentrating strong performances among the same
individuals reduces the number of people receiving strong leading scores.
This comparison is descriptive. No significance test of the population-level
deviation is reported here, and such a test would require the joint null
distribution of the corresponding aggregate statistic. The result is not proof
of a universal sign for the multilayer, heterogeneous case.


7    Comparative empirical analysis
We examine three competitive systems that allow us to address comple-
mentary aspects of multidimensional excellence. Alpine skiing provides a
natural distinction between speed and technical events. Cycling allows us
to examine how the choice of disciplines affects the interpretation of partici-
pation overlap. Swimming, in turn, allows us to distinguish two dimensions
of specialization, stroke and distance.




                                      17
         (a) Overlap                                    (b) Concordance      1.0
                                 7.5
 D1                                                D1




                                                                                   Spearman correlation
 D2                              5.0               D2
                                                                             0.5
 D3                                                D3
 D4                              2.5               D4
                                      Overlap z



 D5                                                D5
 D6                                                D6
 D7                              0.0               D7                        0.0
 D8                                                D8
 D9                                2.5             D9
D10                                               D10
D11                                5.0            D11                          0.5
D12                                               D12
                                   7.5
                                                                               1.0
       D1
       D2
       D3
       D4
       D5
       D6
       D7
       D8
       D9
      D10
      D11
      D12




                                                         D1
                                                         D2
                                                         D3
                                                         D4
                                                         D5
                                                         D6
                                                         D7
                                                         D8
                                                         D9
                                                        D10
                                                        D11
                                                        D12




Figure 2: Synthetic demonstration. (a) Standardized participation overlap
Tjk (Eq. (35)) estimated from 199 degree-preserving randomizations. (b)
Spearman rank concordance among common participants. Disciplines are
displayed in their planted group order; this is a demonstration of the two
statistics, not an inferred community-recovery benchmark.
Alt text: Two 12 by 12 heatmaps display three blocks of elevated participation overlap
                              and rank concordance.




                                             18
              0.7       Synthetic observation
                        Exact rank-null expectation
              0.6
 Mean index




              0.5
              0.4
              0.3
              0.2
                    1             2                3               4             5
                                      Number of ranked disciplines
Figure 3: Synthetic mean excellence by observed degree compared with the
exact conditional rank-null mean from Eq. (22). The curves quantify the
expected effect of participation breadth separately from the observed rank
association.
 Alt text: Both curves increase with degree; synthetic observations lie below the exact
                                      null curve.


7.1            Data construction and audit
We analysed each sport separately by sex and calendar year. For alpine
skiing, we used the FIS points lists valid on 30 April in 2024–2026 for down-
hill, super-G, giant slalom and slalom. For cycling, we used elite World
Championship placings in the road race, individual time trial, cyclo-cross,
Olympic cross-country mountain biking and individual pursuit on the track
(2010–2020). For swimming, we ranked valid World Championship heat
times across all heats in freestyle, backstroke, breaststroke and butterfly at
50, 100 and 200 m (2023–2025). We assigned midranks to ties.
     In each case, Nj counts athletes with a recorded placing in the list
or round analysed. The cycling window follows the years covered by the
published archive. For skiing and swimming we used three consecutive
annual lists or editions with the same primary events. The comparison
concerns participation patterns within each system. Calendar years need not
coincide with sporting seasons, and the observation periods do not support
comparisons of concurrent trends.
     We evaluated the fixed-margin counts Ω for alpine skiing and cycling.
In swimming we obtained exact structural expectations under a separate


                                               19
block permutation model. Sections S1–S3 of the Supplementary Information
describe eligibility, record linkage and coverage. Sections S1.4 and S2.4
check the counting algorithms by exhaustive enumeration and comparison
with Curveball simulations.

7.2   Research questions and parameter selection
We addressed four questions concerning the relationship between participa-
tion and multidimensional excellence.

  1. How does the distribution of participation across disciplines differ be-
     tween competitive systems?

  2. How does the observed mean score compare with its expectation un-
     der independent rank permutations given the observed participation
     network?

  3. How sensitive is the expected overlap between two disciplines to the
     inclusion of other disciplines in the network?

  4. Do individuals who participate in several disciplines also tend to per-
     form well in them, and how does this association affect aggregate
     excellence?

    The parameters are not treated as free coefficients to be optimized in
order to obtain a particular ordering of individuals. Instead, they encode
three distinct and explicitly stated choices: the marginal valuation of addi-
tional achievements (α), the selectivity of individual achievements (γ∗ ), and
the relative importance of absolute versus relative rank (η).
    These choices can be calibrated through interpretable reference condi-
tions. For example, α specifies the ratio between successive coefficients in
the ordered aggregation. Moreover, at the reference ranking size N∗ , requir-
ing a relative score x∗ ∈ (0, 1) to receive a transformed score w∗ ∈ (0, 1)
determines
                                      log w∗
                                 γ∗ =         .                           (41)
                                       log x∗
Finally, η = 0 and η = 1 represent the relative-rank and asymptotically
absolute-rank conventions, respectively.
    For the empirical comparison, we used α = 1/2, γ∗ = 1, η = 0 and
N∗ = 1000 in all three systems. Under this specification, each successive
achievement receives half the weight of the preceding one, and local scores
retain the relative rank normalization of Eq. (2). The reference size N∗ has
no effect when η = 0.

                                     20
    Using the same specification across systems allows us to examine the
effect of differences in participation under a common valuation of achieve-
ments. Other parameter choices may lead to different individual rankings.

7.3   Comparative results
The three systems differ considerably in their patterns of participation (Ta-
ble 1 and Fig. 4). The proportion of individuals ranked in a single discipline
ranges from 10.0% in alpine skiing to 90.3% in cycling, with swimming oc-
cupying an intermediate position. Despite these differences, the observed
mean score falls below its conditional rank-permutation expectation in 33
of the 34 sex–year strata. The only exception is men’s cycling in 2016,
where the observed and expected means are nearly identical (0.5196 and
0.5192, respectively). This pattern is consistent with the concentration of
high achievements discussed in Section 4. Since athletes may appear in
several years, we report this comparison descriptively.

Table 1: Participation and multidimensional excellence at the reference
parameters. Here m is the number of disciplines, n the total number of
athlete–year observations, M the number of ranked achievements and f1
the percentage of observations of degree one. S and µ denote the observed
and expected mean scores, respectively, weighting each athlete–year obser-
vation equally.
           System        m        n         M   f1 (%)    S      µ
           Alpine skiing  4   33,194   92,136     10.0 0.856 0.980
           Cycling        5    5,602    6,171     90.3 0.536 0.543
           Swimming      12    2,534    4,460     33.8 0.707 0.753

    In alpine skiing, the excess of joint achievement was greater within the
speed and technical groups than between them in all six strata. None of
the 1,999 permutations in each stratum produced a contrast as large as
the observed one. After applying Holm’s correction [13] to the six one-sided
tests, all adjusted p-values were 0.003, the minimum attainable value in this
analysis (Supplementary Information, Section S1.3). In all six strata, partic-
ipation overlap exceeded its fixed-margin expectation for both within-group
pairs and for the cross-group pair of super-G and giant slalom (Supplemen-
tary Information, Section S1.4).
    Cycling illustrates the sensitivity of the structural null model to the
choice of disciplines. The road race and cyclo-cross shared 32 rider–year
observations. The exact microcanonical expectation was 84.9 when the


                                       21
                          (a) Alpine skiing                       Cycling                                  Swimming
                    100                                      90
Athlete-years (%)




                                                                                                           58
                     50
                                34        32                                                        34
                                     24
                           10                                     9                                             7
                                                                       <1                                           1   <1 <1
                      0
                           1    2     3 4                    1    2     3                              1   2     3 4 5      6
                                     Degree                            Degree                                   Degree


                          (b) Score by degree                                                      (c) Cycling overlap
                    2.0         Conditional mean                                           RR-CX
                                Observed
                                                                                           RR-XC
                    1.5
    Mean score




                                                                                           RR-IP
                    1.0
                                                                                           CX-XC

                    0.5                                                                    CX-IP                    Five events
                                                                                                                    Without TT
                                                                                           XC-IP                    Observed
                    0.0
                           1    2    3    4    1     2   3    1   2        3   4   5   6           0        40     80      120
                           Alpine skiing           Cycling            Swimming                              Rider-years


Figure 4: Participation and conditional expectations. (a) Degree frequencies
within each sport, rounded to whole percentages. (b) Observed scores and
expectations under independent rank permutations within events, averaged
over athlete–years of each degree. In swimming, n5 = 3 and n6 = 1. (c)
Observed overlaps and exact microcanonical expectations summed over the
22 cycling strata. The two event sets share six pairs. We recomputed
both degree sequences after removing the individual time trial (TT). RR
denotes road race, CX cyclo-cross, XC cross-country mountain biking and
IP individual pursuit.
                     Alt text: Three panels compare participation degree distributions, observed and
                    expected mean scores by degree, and cycling event overlaps with and without the
                                                 individual time trial.




                                                                      22
individual road time trial was included and 31.1 when it was excluded,
although the observed overlap remained unchanged (Section S2).
    In swimming, 84.3% of event pairs contested by the same swimmer
across different distances shared the same stroke, compared with an ex-
pected 26.7% under a null model preserving individual participation at each
distance. Among swimmers ranked in exactly two events, the mean score
was 0.0449 below its expectation under a more restrictive null model in
which ranks were permuted only among swimmers with identical partici-
pation profiles. This additional conditioning preserves the distribution of
performances within each profile. By Eq. (27), the observed deficit can
therefore be attributed entirely to the alignment of performances within
these profiles (Section S3).
    Across a grid of 700 parameter settings spanning α ∈ [0, 0.95], γ∗ ∈
[0.25, 16] and η ∈ [0, 1], the lowest median Kendall τb relative to the reference
ranking was 0.768 in alpine skiing, 0.782 in cycling and 0.540 in swimming.
The dominance criterion guaranteed that the relative ordering could not
be reversed by any admissible choice of parameters for 75.0%, 85.9% and
62.6% of within-stratum pairs, respectively. Restricting the comparison to
pairs in which both individuals were ranked in at least two disciplines gave
corresponding percentages of 71.8%, 64.8% and 80.3%. (Supplementary
Information, Section S4, Fig. S2 and Tables S10–S11).
    Swimming showed the greatest sensitivity to parameter choices. Vary-
ing η alone from zero to one reduced the median Kendall τb to 0.543. This
sensitivity depended strongly on the reference ranking size and was particu-
larly pronounced in comparisons between specialists and individuals ranked
in several events (Supplementary Information, Section S4.5).


8    Discussion
The approach separates ordinal excellence from the network of opportuni-
ties in which it is observed. Its central advantage is not a claim that one
universal ordering of athletes exists, but an explicit characterization of the
choices needed to construct such an ordering. Geometric discounting yields
a bounded score with diminishing marginal credit, while the rank transfor-
mation controls how competitive positions are valued. The filtration identity
shows that this score aggregates a full spectrum of excellence thresholds. Its
precise conditional expectation under rank permutations makes it possible
to distinguish high realized scores from high scores expected merely from
multiple observed opportunities.
    A noteworthy point is that association across local scores can affect


                                       23
the aggregate in unintuitive ways. Because the maximum and other lead-
ing order statistics drive the index, positive association among a person’s
rankings need not increase the population mean at fixed marginals: con-
centrating achievements in the same individuals can reduce the breadth of
high scores across the population. The sign of an individual or system-level
deviation from the null is therefore an empirical question. The proposed
performance projection provides complementary information rather than a
redundant visualization of the index.

8.1   Size, selectivity and hard thresholds
Our relative normalization assigns identical scores to first-ranked perform-
ers, irrespective of competitive population size. Ranking population size is
not a direct measure of competitive difficulty. Larger fields may reflect a
popular discipline, a broader eligibility rule or a more complete reporting
system. Rewarding size directly would embody a distinct assumption, which
could be implemented through a bounded factor v(Nj ) ∈ (0, 1], e.g.

               v(N ) = 1 − exp(−N/N0 ),        w
                                               ˜︁ij = v(Nj )wij .          (42)

This changes the equal-champion convention and introduces a reference
scale N0 ; it is not part of our baseline definition. As an alternative, a
hard cutoff in absolute rank defines
                             (K)
                           wij     = wij 1{rij ≤ K}.                       (43)

The resulting S-K family (e.g. K = 10, 100, 1000) provides interpretable
cases focusing on top-K achievements, but creates discontinuities and dis-
cards all ranks below the threshold. Another convention is to truncate and
renormalize the top min(K, Nj ) ranking; this is a different indicator and
should not be conflated with a cutoff applied to the original normalized
scores.

8.2   Taxonomy and nonindependence of disciplines
Splitting one discipline into several near-equivalent ranking lists can increase
the index even if no new capability is demonstrated. This is a genuine limita-
tion of any breadth-rewarding, discipline-symmetric aggregation. An exact
duplicate of a list, for example, gives an individual additional positive credit
whenever α > 0. The geometric bound limits but does not eliminate this
effect. A related issue arises in multilayer representations of urban trans-
port, where individual lines can be treated as separate layers or grouped
according to the mode of transport [14].

                                       24
     The choice of disciplines also affects the structural null model. In cy-
cling, 401 of the 411 rider–year observations shared by the road race and the
individual time trial had no recorded cyclo-cross classification in the same
year. Including the time trial therefore increases the degrees of many road
cyclists without increasing their observed overlap with cyclo-cross. The mi-
crocanonical ensemble redistributes the additional pair incidences subject
to the degree constraints, without accounting for the close relationship be-
tween the two road events. This helps explain why the expected overlap
between road racing and cyclo-cross increases from 31.1 to 84.9.
     The sensitivity of the structural baseline to the choice of disciplines is
therefore a limitation when interpreting departures from the null model. A
hierarchical null model could additionally preserve individual degrees within
predefined families of disciplines, allowing comparisons conditional on this
structure. The distance-conditioned null model used in swimming provides
an example of this approach (Section S3).
     At the individual level, a hierarchical extension of the index could aggre-
gate achievements within predefined families first and then between families,
or introduce a network-informed redundancy penalty using similarities esti-
mated in a disjoint observation period. Such extensions change the interpre-
tation of the basic index and are not introduced here as free modifications.
     Sporting participation is influenced by institutional eligibility, opportu-
nity, resources, calendars, age, injury and strategic decisions. The condi-
tional rank-null model controls for observed ranked participation, not these
unobserved mechanisms. A positive concordance between disciplines can
stem from shared skills, selection into both disciplines or other common
causes. Longitudinal analyses and independent physiological or institu-
tional data would be needed to address causal transfer. Similarly, a cross-
sport comparison of rankings measures realized ordinal achievement under
an agreed convention, not a universal physiological measure of athletic abil-
ity.

8.3   Beyond competitive sport
The framework may be useful for other bipartite systems with multiple
ordinal rankings, such as researchers and fields, institutions and activity
domains or countries and product categories. The methodological prerequi-
sites are nonredundant domains, meaningful rank populations and traceable
entity identities. Economic complexity measures and ecological specializa-
tion metrics provide important comparison points; the present approach
differs in attaching explicit ordinal achievements to participation edges and
using a common threshold filtration. Cross-domain claims require direct


                                      25
validation rather than extrapolation from sporting data.


9    Conclusions
We have formulated a bounded, geometrically discounted index of multidi-
mensional excellence on weighted bipartite networks and derived its filtra-
tion representation and exact conditional null moments. The index makes
the trade-off between specialization and versatility transparent and allows
different sensitivities to relative and absolute rank.
    The comparison of alpine skiing, cycling and swimming illustrates how
differences in participation and in the choice of disciplines affect the in-
terpretation of multidimensional excellence. Despite these differences, the
observed mean score fell below its conditional expectation in 33 of the 34
sex–year strata. Moreover, a substantial fraction of pairwise comparisons
satisfied the sufficient condition for parameter-independent dominance.
    Whether similar patterns arise in other bipartite systems, such as inter-
national trade or scientific production, remains an open question.


Data and code availability
The analysis scripts, synthetic data and numerical results are publicly avail-
able at https://github.com/carlosgracialazaro/multidimensional-excellence.
The original empirical data sources and the procedures used to construct the
networks are described in the Supplementary Information. Redistribution
of third-party data is subject to the terms of the respective providers.


Acknowledgements
The author conceived the study, formulated the research question and
the excellence index, established the theoretical framework, explored the
mathematical derivations, identified the empirical datasets, and wrote the
manuscript. ChatGPT (OpenAI) was used during the development of this
work to assist with dataset processing, figure preparation, and linguistic
revision. All scientific and methodological decisions were made by the
author, who verified the outputs and assumes full responsibility for the
content, interpretation, and conclusions of the work.




                                     26
Declaration of competing interest
The author declares that he has no known competing financial interests
or personal relationships that could have appeared to influence the work
reported in this paper.


References
 [1] Ronald R. Yager. On ordered weighted averaging aggregation operators
     in multicriteria decisionmaking. IEEE Transactions on Systems, Man,
     and Cybernetics, 18(1):183–190, 1988. doi: 10.1109/21.87068.
 [2] Judy Goldsmith, Jérôme Lang, Nicholas Mattei, and Patrice Perny.
     Voting with rank dependent scoring rules. In Proceedings of the
     Twenty-Eighth AAAI Conference on Artificial Intelligence, pages 698–
     704, 2014. URL https://www.lamsade.dauphine.fr/~lang/papers/
     glmp-aaai14.pdf.
 [3] Laurens Cherchye and Frederic Vermeulen. Robust rankings of mul-
     tidimensional performances: An application to Tour de France rac-
     ing cyclists. Journal of Sports Economics, 7(4):359–373, 2006. doi:
     10.1177/1527002505275092.
 [4] Alberto Aleta and Yamir Moreno. Multilayer networks in a nutshell.
     Annual Review of Condensed Matter Physics, 10:45–62, 2019. doi: 10.
     1146/annurev-conmatphys-031218-013259.
 [5] Nico Blüthgen, Florian Menzel, and Nils Blüthgen. Measuring special-
     ization in species interaction networks. BMC Ecology, 6:9, 2006. doi:
     10.1186/1472-6785-6-9.
 [6] Andrea Tacchella, Matthieu Cristelli, Guido Caldarelli, Andrea
     Gabrielli, and Luciano Pietronero. A new metrics for countries’ fit-
     ness and products’ complexity. Scientific Reports, 2:723, 2012. doi:
     10.1038/srep00723.
 [7] Michael J. Barber. Modularity and community detection in bipartite
     networks. Physical Review E, 76:066102, 2007. doi: 10.1103/PhysRevE.
     76.066102.
 [8] Fabio Saracco, Mika J. Straka, Riccardo Di Clemente, Andrea Gabrielli,
     Guido Caldarelli, and Tiziano Squartini. Inferring monopartite projec-
     tions of bipartite networks: an entropy-based approach. New Journal
     of Physics, 19:053022, 2017. doi: 10.1088/1367-2630/aa6b38.

                                    27
 [9] Jean-Luc Marichal. The influence of variables on pseudo-boolean
     functions with applications to game theory and multicriteria decision
     making. Discrete Applied Mathematics, 107(1–3):139–164, 2000. doi:
     10.1016/S0166-218X(00)00264-X.

[10] Fabio Saracco, Riccardo Di Clemente, Andrea Gabrielli, and Tiziano
     Squartini. Randomizing bipartite networks: the case of the World
     Trade Web. Scientific Reports, 5:10595, 2015. doi: 10.1038/srep10595.

[11] Giovanni Strona, Domenico Nappo, Francesco Boccacci, Simone Fat-
     torini, and Jesus San-Miguel-Ayanz. A fast and unbiased procedure to
     randomize ecological binary matrices with fixed row and column totals.
     Nature Communications, 5:4114, 2014. doi: 10.1038/ncomms5114.

[12] Jeffrey W. Miller and Matthew T. Harrison. Exact sampling and count-
     ing for fixed-margin matrices. The Annals of Statistics, 41(3):1569–
     1592, 2013. doi: 10.1214/13-AOS1131.

[13] Sture Holm. A simple sequentially rejective multiple test procedure.
     Scandinavian Journal of Statistics, 6(2):65–70, 1979. doi: 10.2307/
     4615733.

[14] Alberto Aleta, Sandro Meloni, and Yamir Moreno. A multilayer per-
     spective for the analysis of urban transportation systems. Scientific
     Reports, 7:44359, 2017. doi: 10.1038/srep44359.




                                    28
                           Supplementary Information
The network structure of multidimensional excellence: Rank aggregation, specialization
                                   and versatility


Contents

S1 Alpine skiing (FIS)                                                                              2
   S1.1 Sampling and network construction . . . . . . . . . . . . . . . . . . . . . . . . .         2
   S1.2 Individual scores and conditional dispersion . . . . . . . . . . . . . . . . . . . .        3
   S1.3 Speed and technical events     . . . . . . . . . . . . . . . . . . . . . . . . . . . . .    4
   S1.4 Participation overlap at fixed degrees . . . . . . . . . . . . . . . . . . . . . . . .      5

S2 Cycling at the UCI World Championships                                                           6
   S2.1 Event selection and record linkage . . . . . . . . . . . . . . . . . . . . . . . . .        6
   S2.2 How event choice changes the structural baseline . . . . . . . . . . . . . . . . .          7
   S2.3 Separating shared participation from performance alignment . . . . . . . . . . .            8
   S2.4 Checks on the fixed-margin expectation . . . . . . . . . . . . . . . . . . . . . .          9

S3 Stroke and distance in championship swimming                                                    10
   S3.1 Comparable rankings across strokes and distances . . . . . . . . . . . . . . . . .         10
   S3.2 Conditional overlap along each dimension . . . . . . . . . . . . . . . . . . . . .         11
   S3.3 Joint performance and the population mean . . . . . . . . . . . . . . . . . . . .          12

S4 Participation, rank stability and dominance                                                     13
   S4.1 How participation affects the comparison       . . . . . . . . . . . . . . . . . . . . .   13
   S4.2 Sensitivity to the valuation of achievements . . . . . . . . . . . . . . . . . . . .       14
   S4.3 Simple measures and the top decile . . . . . . . . . . . . . . . . . . . . . . . . .       15
   S4.4 Parameter-independent comparisons . . . . . . . . . . . . . . . . . . . . . . . .          15
   S4.5 Which comparisons change in swimming? . . . . . . . . . . . . . . . . . . . . .            16




                                                 1
S1     Alpine skiing (FIS)

S1.1    Sampling and network construction

Sampling rule. We selected the published list valid on 30 April in each of 2024, 2025 and
2026 from the FIS Alpine Skiing points archive. The three official CSV exports (Table S1)
contain both sex categories. We retained the full open ranking within each category without
an additional age filter. Each file contained one row per FIS code. File hashes are recorded in
sources.csv.

Table S1: Source files and coverage. Registry totals include athletes without a position in the
four primary events.
                   Season     List     ID     Calculated     Valid in April      Rows
                   2023/24     21     390     9 Apr 2024               11–30    12,844
                   2024/25     21     412    15 Apr 2025               17–30    12,930
                   2025/26     22     452    21 Apr 2026               23–30    13,144


An edge requires a published position. In all 30 sex–year–event combinations the positions
matched ascending competition ranks of the points, including ties. We used midranks for
scoring. Zero points are valid. A score of 999.99 with an official position was retained in the
primary analysis. We also removed these entries and recomputed ranks and population sizes
as a sensitivity check.

Table S2: Distinct ranked athletes n, event sizes and counts nk of athletes ranked in exactly k
events. DH denotes downhill, SG super-G, GS giant slalom and SL slalom. M and W follow
the source categories.
                 Year Sex      n     DH      SG     GS     SL    n1     n2      n3       n4
                 2024   M    6622    2304   3848   6209   6219   700   2085    1638   2199
                 2024   W    4377    1340   2372   4119   4160   419   1582    1096   1280
                 2025   M    6608    2307   3778   6237   6193   674   2179    1537   2218
                 2025   W    4414    1330   2319   4163   4198   419   1668    1053   1274
                 2026   M    6715    2422   3835   6348   6275   685   2223    1479   2328
                 2026   W    4458    1362   2338   4192   4268   417   1703    1015   1323

Table S2 shows that only 9.35–10.57% of athletes had degree one. Between 28.86 and 34.67%
appeared in all four rankings. The FIS rules allow earlier points to persist. The degree therefore
describes breadth of ranking coverage, which can exceed the number of events actually contested
during a season.
Combined event. Adding alpine combined (AC) left all six athlete populations unchanged.
AC fell from 2,697 ranked athletes in 2024 to 2,149 in 2025 and 1,772 in 2026. All 1,772 AC
entries in 2026 carried the base-list marker (*). We retain AC as a sensitivity analysis. The
2025/26 FIS Points Rules, sections 4.2 and 5.2, describe carry-over and flags. Flag frequencies
are recorded by year to avoid assuming stable coding.




                                                    2
S1.2    Individual scores and conditional dispersion

The primary analysis uses α = 1/2, γ∗ = 1, η = 0 and N∗ = 1000. The reference size cancels at
η = 0. Within each stratum the local score is wij = 1 − (rij − 1)/Nj for ranked achievements.
The index sums scores in decreasing order with weights 1, 1/2, 1/4, 1/8.
Conditional calculation. Within each discipline we assign the observed scores uniformly
without replacement to its ranked athletes, independently across disciplines. Individuals shar-
ing a neighbourhood have identical marginal null moments. We evaluated ∏︁    each distinct profile
once. For the survival function pj (t) of the scores in event j, let Pi (t) = j∈Di (1 − pj (t)/2).
For s ≤ t define                        ∏︂
                            Qi (s, t) =     (1 − pj (s)/2 − pj (t)/4).                        (S1)
                                           j∈Di

Extend Qi symmetrically. Then
             (︃   ∫︂ 1          )︃                  [︄∫︂                            (︃∫︂ 1             )︃2 ]︄
       µi = 2 1 −      Pi (t) dt ,        σi2 = 4               Qi (s, t) ds dt −             Pi (t) dt       .   (S2)
                     0                                 [0,1]2                             0

The implementation uses the union of score breakpoints. On the upper triangle each term of
the expanded product separates as f (s)g(t). For interval widths hk , its contribution across
both triangles is                      (︄                  )︄
                              ∑︂          ∑︂
                                 hk gk 2      hℓ fℓ + hk fk .                            (S3)
                                     k              ℓ<k

The diagonal squares enter once. Prefix sums avoid a dense matrix over all score levels. The
expansion has 2di terms and is practical for this pilot.

Table S3: Mean observed and expected scores, range of conditional standard deviations, mean
standardized score and Pearson correlation with degree.
                 Year    Sex         S̄        µ̄      min σ       max σ             Z̄       r(d, Z)
                 2024    M     0.8575     0.9850      0.2784       0.3118    -0.4069          0.4647
                 2024    W     0.8518     0.9736      0.2784       0.3118    -0.3890          0.4314
                 2025    M     0.8594     0.9843      0.2784       0.3118    -0.3993          0.4396
                 2025    W     0.8490     0.9697      0.2784       0.3118    -0.3859          0.4258
                 2026    M     0.8617     0.9858      0.2784       0.3118    -0.3967          0.4404
                 2026    W     0.8516     0.9708      0.2784       0.3118    -0.3814          0.4000

As shown in Table S3, no profile had near-zero conditional dispersion at the reference pa-
rameters. The residual correlation between degree and standardized score motivates a second
null model that preserves event-specific score distributions within participation profiles (Sec-
tion S1.3). Standardization centres each profile in expectation under the chosen null. It imposes
no zero-correlation constraint on observed data. The six overlapping populations are analysed
separately. We make no independence assumption across years or athletes.




                                                       3
S1.3    Speed and technical events

We specified two pairs before inspecting the rankings, DH–SG and GS–SL. The other four
pairs link speed and technical events. For each pair, let Mjk be the mean of min(wij , wik ) over
                                               ∫︁ 1
athletes ranked in both. Define ejk = Mjk − 0 pj (t)pk (t) dt, the integrated excess per shared
athlete. Each pair receives equal weight within its class.
                                                       ∑︂       ∑︂
                      ∆ = 12 (eDH,SG + eGS,SL ) − 14                  ejk .                  (S4)
                                                    j∈{DH,SG} k∈{GS,SL}




Table S4: Observed contrast, permutation standard deviation, sensitivity excluding 999.99
points, and exploratory profile-conditioned results. The last two columns give the profile-null
mean of the uncentred contrast in M and the observed uncentred contrast minus that mean.
               Year   Sex       ∆    Null SD   Exclusion    Profile mean   Residual
               2024   M     0.0370    0.0023       0.0362        -0.0219     0.0589
               2024   W     0.0383    0.0030       0.0380        -0.0208     0.0591
               2025   M     0.0393    0.0023       0.0384        -0.0216     0.0609
               2025   W     0.0386    0.0031       0.0380        -0.0216     0.0602
               2026   M     0.0406    0.0023       0.0399        -0.0233     0.0639
               2026   W     0.0393    0.0030       0.0382        -0.0216     0.0608


Joint permutation test. For the contrast in Table S4, each replicate permuted every column
among its ranked athletes and recomputed the six pair statistics jointly. None of 1,999 draws
per stratum reached the observed contrast. The one-sided Monte Carlo estimate (1+b)/(1+B)
was 0.0005 in each stratum, the simulation resolution. Holm adjustment across six tests gives
0.003. These tests concern a specified partition conditional on participation. They do not test
community recovery or the binary topology.
Exploratory follow-up. After observing the degree association, we additionally permuted
each column within exact four-event participation profiles, preserving the performance distri-
bution of each profile in each event. This yielded negative mean contrasts under the restricted
null. Observed contrasts exceeded every one of 999 draws per stratum. The conditional excess
remained positive. These checks use the same observations and require independent replication.
Pairwise pattern. Within shared participants, Spearman correlations ranged from 0.793 to
0.844 for DH–SG and 0.828 to 0.842 for GS–SL. SG–GS provided the strongest cross-group
association (0.474–0.517), while DH–SL was close to zero (−0.047 to −0.0002). The six pair
estimates per stratum are in pairs.csv.
Longitudinal feasibility. Among athletes ranked in 2025, 584 athlete–event pairs newly
appeared in 2026 after absence from that event in both earlier snapshots. Absence from the
entire 2024 list also counts as absence. This exploratory count includes multiple events per
athlete and may include re-entry. Predictive validation is pending.




                                               4
S1.4    Participation overlap at fixed degrees

We asked whether the two pairs with strong performance concordance in Section S1.3 also
shared more skiers than expected from the event sizes and individual degrees. This exploratory
comparison uses the uniform distribution over labelled binary matrices with both margins fixed.
It uses only the presence of a published position.
Exact calculation. All f rows of degree four are forced. Removing them subtracts f from
every column and every pair overlap without changing the number of admissible matrices.
Only 39–105 downhill places then remain in each stratum. We filled downhill first using the
column recursion of Section S2.2. Among the three remaining columns, rows of residual degree
three are again forced. If a and b rows now require one and two entries, respectively, and the
remaining column sums are t, u, v, the completion count is
                                 b (︃ )︃(︃     )︃(︃            )︃
                                ∑︂   b      a       a − t + 2l
                                                                 .
                                     l     t−l      u−b+l
                                l=0

Infeasible terms vanish. Choosing l degree-two rows for the first column leaves b − l rows
requiring both remaining columns. Of the a − t + 2l rows requiring one entry, exactly u − b + l
must take the second.
For a pair j, k, let X = Ojk − f and let A count completions summed over one labelled residual
row whose neighbourhood includes both events. Let B2 be the corresponding sum over ordered
pairs of distinct such rows. For each choice we sum over all admissible neighbourhoods of
the marked rows and count the remaining matrices with the reduced margins. Each matrix
contributes X and X(X − 1) times, respectively. Thus

                Etop Ojk = f + A/Ω,       Vartop Ojk = (B2 + A)/Ω − (A/Ω)2 .

Standardized overlap. Entries are Tjk from the main text, computed from exact moments
and rounded for display.

              Year   Sex   DH–SG      GS–SL    DH–GS      DH–SL      SG–GS    SG–SL
              2024   M       16.61      5.25    −2.67     −16.40       4.47   −5.65
              2024   W       16.45      4.78    −2.92     −13.30       1.82   −3.65
              2025   M       27.11      5.87    −4.55     −24.09       5.27   −6.29
              2025   W       21.71      3.82    −3.60     −20.35       4.78   −4.68
              2026   M       23.95      6.47    −4.52     −22.64       4.04   −4.52
              2026   W       17.64      4.06    −1.54     −16.89       4.33   −5.42

DH–SG and GS–SL exceeded expectation in all six strata, as did SG–GS across the two groups.
For DH–SG the excess was only 1.15–2.26% of the expected overlap. The small null standard
deviations (0.86–2.07 skiers) explain the large standardized values. We report these residuals
descriptively.
Checks. Direct enumeration of all 65,536 binary 4 × 4 matrices confirmed all three integer
counts for each of 16,145 distinct labelled margin combinations and six pairs. For each ski
stratum we also ran 16 separately seeded Curveball chains from the observed residual matrix
with r rows, discarding 100r trades and making 5r further attempts before each of 1,000
retained draws. Across 36 comparisons, absolute errors in the simulated means were below
0.061 skiers and relative errors in standard deviations below 1.3%. Lag-one autocorrelation
reached 0.447. The simulations serve only as a check on the exact calculations.


                                                5
S2     Cycling at the UCI World Championships

S2.1    Event selection and record linkage

The unit is a rider in one calendar year. Cyclo-cross and road championships held in the
same year need not belong to aligned seasons. These networks describe recorded championship
placings.
Source. We used J. Korf (2023), UCI race results 2010–2020, Mendeley Data, version 2,
doi:10.17632/mkzht8948x.2 (CC BY 4.0). We used the advertised period, excluding additional
2021 records. We selected World Championship lists coded Elite, excluding separate junior,
under-23 and masters lists. We applied no further age filter. Event selection followed inspection
of coverage. Comparisons are exploratory.
Eligibility. Nj counts riders with recorded positive numerical places in each sex, year and
event. Unplaced riders, including unclassified non-finishers, contribute no edge. We retained
236 ranked records marked LAP. Counts therefore refer to classified riders, irrespective of laps
completed. The archive cannot establish the number of starters.
The four-event network includes the road race (RR), cyclo-cross (CX), Olympic cross-country
mountain biking (XC) and individual pursuit on the track (IP). Each represents one cycling
discipline. We expanded the network by adding the individual road time trial (TT), then
examined the alternative of retaining TT alone for road cycling. The two road events award
separate titles. Their inclusion gives road riders two opportunities to appear.

Table S5: Recorded placings across eleven editions and counts of rider-years by degree in the
five-event network. Each year contributes a separate ranking per event and category.
                Category     RR    TT    CX    XC    IP      n     n1    n2    n3
                F            922   512   428   612   212   2316   1968   326   22
                M           1055   660   593   942   235   3286   3089   195    2

Identity audit. The archive provides no UCI rider ID. Decoding literal hexadecimal escapes
in 19 names as Windows-1252 linked two previously separate 2010 results. Within each sex and
year, full name, country and archived age gave the same partition as decoded names alone, with
or without case, punctuation, spacing and accent normalization. Archived age is unrelated to
our eligibility rule. No key occurred twice in one event. Homonyms and spelling changes remain
possible. We assigned new identifiers in each stratum, so the 5,602 rider-years in Table S5 can
include repeated riders.
Rank audit. All 110 lists contained distinct positive integer positions starting at one. Ten
lists in seven strata had internal gaps totalling 12 positions. We ranked the available rows
consecutively within each list, with Nj equal to its recorded size. A gap need not indicate a
missing rider. Consecutive ranks do not establish completeness either. The sensitivity analysis
excludes all seven affected strata. Annual sizes and degree counts are in summary.csv.




                                                6
S2.2    How event choice changes the structural baseline

In the expanded network, 545 of 5,602 rider-years (9.73%) had at least two placings. Removing
TT left 131 of 4,867 (2.69%). Removing RR instead left 122 of 4,072 (3.00%). These denom-
inators change because riders with no remaining placing leave the network. The five-event
projection contains 521 + 3 × 24 = 593 pair incidences, of which 411 (69.3%) join the two
road events. After excluding all strata with rank gaps the corresponding share was 264 of 392
(67.3%).

Table S6: Observed overlaps and exact expected counts under uniform binary networks with
fixed degrees. Expectations are summed across 22 strata after refitting the margins for each
event set. A dash denotes an excluded event.
                               Observed                      Expected
               Pair        F     M    Total     All five   Without TT   Without RR
               RR–TT     261    150       411      98.6             –            –
               RR–CX      26      6        32      84.9          31.1            –
               RR–XC       9      0         9     125.4          46.2            –
               RR–IP      18      1        19      38.8          14.6            –
               TT–CX       9      1        10      47.1             –         23.3
               TT–XC       1      1         2      70.2             –         35.1
               TT–IP      25     12        37      21.7             –         10.7
               CX–XC      43     30        73      60.5          23.2         30.2
               CX–IP       0      0         0      18.5           7.2          9.1
               XC–IP       0      0         0      27.2          10.6         13.6

RR–CX illustrates the sensitivity of the comparison. Its 32 shared rider-years lie close to the
four-event expectation and well below the five-event expectation (Table S6). Adding TT re-
allocates the expected overlap across pairs because it changes the row degrees. In contrast,
CX–XC exceeds its expectation under all three choices, while RR–XC falls below both appli-
cable expectations.
Exact fixed-margin baseline. Let C(N ; b, c) count labelled∑︁binary matrices with column
totals N , b specified rows of degree two, c of degree three and j Nj − 2b − 3c of degree one.
Infeasible counts are zero. With ej denoting a unit vector and v = N − ej − ek , conditioning
on one shared row gives
                                                     ∑︁
                                 b C(v; b − 1, c) + c ℓ̸=j,k C(v − eℓ ; b, c − 1)
                      Etop Ojk =                                                  .
                                                   C(N ; b, c)

A degree-two row uses exactly the two columns, whereas a degree-three row needs a third
column. We evaluate counts recursively, grouping rows by remaining degree as in Miller and
Harrison
     ∑︁ (2013). To fill a column of size q, ∏︁  select
                                                   (︁ )︁xd of the ad rows of residual degree d
with d xd = q. Weight each continuation by d xadd and reduce the selected degrees by one.
Memoization and integer arithmetic give exact counts. Section S2.4 checks the recursion against
direct enumeration and Curveball. An independent rejection sampler with 1,999 accepted draws
per stratum and specification reproduced all 22 summed expectations to within 0.18 incidences.




                                                   7
S2.3    Separating shared participation from performance alignment

At α = 1/2, γ∗ = 1, η = 0 and N∗ = 1000, the five-event mean S was 0.551 for F and
0.526 for M. The corresponding conditional means were 0.563 and 0.528. We enumerated the
product of the incident rank lists for each distinct profile, feasible because di ≤ 3. Conditional
standard deviations ranged from 0.288 to 0.312. The means weight each rider-year equally
within category.
                                                                           ∑︁
For a pair with O = |I| > 0 shared riders in one stratum, write H = i∈I min(wij , wik ) and
         ∫︁ 1
H0 = O 0 pj (t)pk (t) dt. Under a random pairing of the two score lists restricted to the shared
riders, the expected sum is
                      1 ∑︂ ∑︂
               HI =           min(waj , wbk ).        Ljk = HI − H0 + H − HI .
                      O                                     ⏞ ⏟⏟ ⏞    ⏞ ⏟⏟ ⏞
                        a∈I b∈I                             shared margins   alignment

The first term measures how the two score distributions among shared riders differ jointly from
the full-list baseline. The second measures the contribution of the actual pairing given those
distributions. It vanishes for a single shared rider. For O = 0 all three sums are zero. Only 76
of the 220 pair-by-stratum cells contain two or more shared riders.

Table S7: Joint performance in the five-event network. Entries sum stratum-specific quantities
before rounding. Pairs with no common riders are omitted.
                      Pair         O         H        H0    HI − H 0   H − HI
                      RR–TT       411   186.602   140.215    32.471     13.916
                      RR–CX        32    18.303    10.969     5.988      1.346
                      RR–XC         9     5.438     3.073     2.484     −0.119
                      RR–IP        19     7.777     6.650     0.736      0.390
                      TT–CX        10     5.607     3.446     1.936      0.225
                      TT–XC         2     0.096     0.683    −0.587      0.000
                      TT–IP        37    21.654    12.979     6.846      1.829
                      CX–XC        73    34.410    25.038     6.600      2.772

For RR–CX, the shared margins account for 5.99 of the 7.33 excess units (Table S7). The
excess was 7.43 in F and −0.09 in M, with only six shared male rider-years. Excluding strata
with gaps left 24 shared rider-years and an excess of 5.71, including 4.77 from shared margins.
Most of the pooled excess is attributable to the score margins of shared riders. The small
shared sets and repeated athletes limit inference. We report descriptive totals without treating
years or pair incidences as independent replicates.




                                                  8
S2.4    Checks on the fixed-margin expectation

Scope of the calculation. We evaluated Ω for alpine skiing (Section S1.4) and cycling. The
five-event cycling networks contained 156–373 riders per sex and year, with maximum degree
three. We repeated the count after removing either road event. The block permutations in
Section S3 give an exact expectation without evaluating Ω.
Exhaustive enumeration. For each labelled row we listed every subset of columns of the
required size. We enumerated their Cartesian product, grouped the matrices by their column
sums and tallied each pair overlap directly. We compared the number of matrices and the sum
of each overlap with the denominator and numerator, respectively, in Section S2.2. The checks
used integer equality before division.


                  Columns    Row degrees       Matrices    Margin sets   Pair checks
                     3       (1, 1, 2, 2)             81           19            57
                     4       (1, 2, 3, 2)            576           79           474
                     5       (1, 1, 2, 3, 3)      25,000          581         5,810
                   Total                          25,657          679         6,341


All counts and overlap sums agreed. These small cases test the implementation for the row
degrees encountered in cycling.
Independent Curveball implementation. For each of 22 strata and three event sets we
started 32 separately seeded chains at the observed matrix. Each trade draws two distinct rows
uniformly, keeps shared events fixed and repartitions the remaining events uniformly subject
to both row degrees. Unchanged allocations are allowed. With n nonempty rows we discarded
100n attempted trades and made 5n more before each of 1,000 retained matrices per chain.
We checked both margins in every draw.
For each pair we summed the overlaps over strata at matching chain and draw indices. The
Monte Carlo√standard error (MCSE) is the standard deviation of the 32 resulting chain means
divided by 32. Errors below are in rider–years. RMSE denotes the root mean squared
difference from the exact totals across pairs.


               Event set      Pairs      RMSE      Max. absolute error    Max. MCSE
               All five           10    0.03250                0.07135         0.06019
               Without TT          6    0.02187                0.03427         0.03402
               Without RR          6    0.00717                0.01223         0.02745


For RR–CX, the simulated and exact totals were 84.861 and 84.932 with TT, and 31.128 and
31.105 without TT. Across the 484 stratum-specific estimates the largest absolute error was
0.0321. The largest absolute lag-one autocorrelation was 0.094 and the largest classical unsplit
R
ˆ︁ was below 1.001. These diagnostics concern the overlap means in these networks. They do
not establish mixing for tail probabilities or other networks. Files cells.csv and totals.csv
report all comparisons.




                                                    9
S3     Stroke and distance in championship swimming

S3.1    Comparable rankings across strokes and distances

Swimming allows two distinct comparisons. A swimmer may contest several distances in one
stroke or swim the same distance in several strokes. To separate these patterns, we selected the
four individual stroke categories offered at each of 50, 100 and 200 m. The resulting 12 events
form a balanced design in freestyle, backstroke, breaststroke and butterfly. Freestyle denotes
the event category. We use the three longer freestyle events (400, 800 and 1500 m) and the two
individual medleys (200 and 400 m) in a sensitivity analysis.
Sources and scope. We used the official OMEGA results for the long-course World Aquatics
Championships in Fukuoka (2023), Doha (2024) and Singapore (2025). Each ranking orders
valid preliminary times across all heats of one individual event. This common round avoids
selecting finalists or combining repeated swims. We excluded relays, swim-offs, later rounds,
non-starts and disqualifications (165 and 47 across all 17 events, including 138 and 35 in the
primary 12). The analysis describes heat performances among selected entrants. Qualification
tactics may influence these times.
Audit. Within each edition we linked results by the LENEX athlete identifier. Identifiers
were unique among athlete records. We analysed each sex and edition separately. For all 102
individual lists, competition ranks reconstructed from times agreed with published places. We
also matched every ranked entry to the corresponding PDF results book by event number, heat
and lane. Both formats share a provider. We used midranks for ties, which affected 428 of the
4,460 primary entries. Source URLs and SHA-256 digests are in sources.csv.

Table S8: Coverage by edition and sex. The full programme contains 17 individual events. For
the balanced design, n counts swimmers, M counts ranked swims and nq counts swimmers of
degree q.
                   Year    Sex    n17   M17         n    M     n1     n2    n≥3
                   2023    F      443    866    382      691   124   215     43
                   2023    M      560   1038    487      841   178   271     38
                   2024    F      391    761    350      634   105   211     34
                   2024    M      501    948    437      758   148   260     29
                   2025    F      431    843    383      695   119   224     40
                   2025    M      567   1010    495      841   183   283     29
                   Total         2893   5466   2534     4460   857   1464   213

The primary rankings ranged from 25 to 119 swimmers. Of 2,534 swimmer-editions, 1,677
(66.2%) included at least two events. The maximum degree was six. The totals count returning
swimmers separately in each edition.




                                               10
S3.2    Conditional overlap along each dimension

Of 2,217 unordered pairs of events linked by a swimmer in one edition, 1,459 shared a stroke,
486 shared a distance and 272 shared neither. The opportunities for these matches differ. To
assess stroke repetition, we condition on how many strokes each swimmer contested at each
distance. To assess distance repetition, we condition on the number of distances contested in
each stroke.
Conditional randomization. For the first comparison, a block∑︁      b is a distance. Write Xibℓ = 1
if swimmer i has a placing in stroke ℓ at distance b, and let qib = ℓ Xibℓ . Independently within
each block, uniformly permute the complete stroke vectors among swimmers with the same qib .
This preserves each event size, each swimmer’s degree, the degree within each block and all
within-block overlaps. It imposes additional constraints on the fixed-margin ensemble of the
main text.
For Gib = {a : qab = qib } let πibℓ = |Gib |−1 a∈Gib Xabℓ . Independence between block permu-
                                                ∑︁
tations gives the exact expected number of matches
                       ∑︂ ∑︂ ∑︂                               ∑︂ ∑︂ ∑︂
                  T =               Xibℓ Xicℓ ,    Eblock T =             πibℓ πicℓ .
                        i   b<c    ℓ                                     i   b<c   ℓ
                                          ∑︁ ∑︁
The number of eligible pairs is A = i b<c qib qic . Interchanging stroke and distance gives
the second comparison. All expectations are computed within strata before summation.

Table S9: Repetition across distinct distances (left) and across distinct strokes (right). Each
column group uses its own conditioning rule.
                                           Same stroke             Same distance
                       Year       Sex     A       T         ET      A         T         ET
                       2023       F     289    242          77.1   127        80        45.9
                       2023       M     322    272          86.6   135        85        47.8
                       2024       F     257    207          70.0   121        71        43.9
                       2024       M     280    250          77.0   106        76        37.0
                       2025       F     280    226          72.5   146        92        54.0
                       2025       M     303    262          78.9   123        82        46.5
                       Total            1731   1459        462.0   758       486       275.1

Among pairs spanning distances, 84.3% shared a stroke against an expected 26.7%. Among
pairs spanning strokes, 64.1% shared a distance against an expected 36.3%. Both observed
counts exceeded their respective expectations in each stratum. Pairs differing in both dimen-
sions contribute to both denominators. These descriptive comparisons are dependent. The
programme, entry rules and scheduling can all affect observed participation.




                                                      11
S3.3            Joint performance and the population mean

At α = 1/2, γ∗ = 1, η = 0 and N∗ = 1000, the observed mean S lay below its conditional rank-
null mean in all six strata. The conditional standard deviations ranged from 0.235 to 0.312
after rounding. We integrated over empirical threshold intervals, retaining ties. Adding the five
remaining events increased S for 300 of the original 2,534 swimmer-editions. Within-stratum
Kendall τb between the two orderings ranged from 0.916 to 0.937 on the common population.

                (a) Shared swimmer-editions                                                    (b) Joint performance

           50       282 15 57 24           1   37 10     2 187 39      0
                                                                                                                   0.049
 Free




          100 282        130 25 18         3   6    9    2   62 64     2
                                                                                 Same stroke
          200 15 130            1    4     7   1    3    1   10 17 15                                                               0.099
           50 57 25 1               197 57     6    3    1   35 16     3
 Back




          100 24 18 4 197                125 1      1    0   18 16     2

          200   1    3     7    57 125         0    0    0   1   6     4                          -0.007
                                                                             Same distance
           50 37 6         1    6    1     0       226 51 26     2     0                                                           0.094
 Breast




          100 10 9         3    3    1     0 226         134 3   2     0

          200   2    2     1    1    0     0   51 134        2   2     1

           50 187 62 10 35 18 1 26 3                     2       162 9                                             0.051
                                                                                     Neither
 Fly




          100 39 64 17 16 16 6                 2    2    2 162         71
                                                                                                                           0.071
          200   0    2     15   3    2     4   0    0    1   9   71

                    Free            Back        Breast           Fly                            0.00          0.05        0.10
                                                                                                 Excess per shared swimmer-edition



                                                                                                  Shared margins           Alignment



Figure S1: (a) Shared swimmer-editions. Both axes order distances as 50, 100 and 200 m
within each stroke. (b) The decomposition from Section S2 summed over pairs and strata,
divided by the corresponding total overlap. The shared margins contribute little on average
for pairs at the same distance, despite positive alignment.

Joint permutations. Summing the pairwise minima H over the network gave 1,047.91 against
756.58 expected under independent column permutations. Restricting permutations within
each event to swimmers with exactly the same set of events raised the expectation to 901.04.
Each expectation sums products of the appropriate empirical survival functions integrated over
thresholds. For each null and stratum, none of 4,999 joint draws reached the observed stratum
total. These exploratory comparisons retain dependence between pairs and do not assume
independent editions.
A direct check for degree two. Let g group swimmers in one stratum who contested exactly
the same two events. With Hg the observed sum of minima and HI,g its expectation under
random pairing within g, the two marginal sums are fixed. The two-event identity in the main
text gives              ∑︂
                            (Si − Eprofile Si ) = −(1 − α)(Hg − HI,g ).
                                                   i∈g

Across 1,464 such swimmer-editions, the summed alignment was 131.486. The mean score
difference was therefore −0.04491, ranging from −0.04732 to −0.04369 across strata. The
identity fixes the sign given the alignment. It does not imply a causal effect of specialization.




                                                                            12
S4     Participation, rank stability and dominance

S4.1   How participation affects the comparison

The primary networks in Sections S1–S3 comprise 41,330 athlete–years and 102,767 ranked
achievements. We compared athletes within each of 34 sport, sex and year strata. Athletes
may recur across years.
The overall mean score was below its conditional expectation in 33 of 34 strata. The direction
varied with degree (Fig. 4b of the main text). Skiers ranked in all four events averaged 1.321
against an expected 1.225. For those ranked in one event the corresponding means were 0.184
and 0.500. In swimming the largest group consisted of athletes ranked in two events. Their
mean was 0.686 against 0.845 under unrestricted within-event permutations. The smaller deficit
of 0.045 in Section S3 arises when permutations also preserve the score distribution of each
participation profile.
Removing TT left the 32 shared road race and cyclo-cross observations unchanged but reduced
their expected number from 84.9 to 31.1. Riders classified only in the two road events, for
instance, lost their sole pair incidence.




                                             13
S4.2      Sensitivity to the valuation of achievements

We compared each ordering with the reference (α, γ∗ , η) = (0.5, 1, 0), using N∗ = 1000 through-
out. For each stratum we evaluated the Cartesian product

       α ∈ {0, 0.05, . . . , 0.95},                 γ∗ ∈ {2q : q = −2, . . . , 4},                 η ∈ {0, 0.25, 0.5, 0.75, 1}.

Each of the 700 settings uses the same participants and ranks. We report the median Kendall
τb across strata for each sport and setting. Section S4.3 also examines the top decile.

                  (a) Rank agreement with the reference
                                                                                                   τb 0.5      0.6     0.7       0.8     0.9     1.0

                  γ*
                                   Alpine skiing                           Cycling                                   Swimming
                       16

          η=0           2

                       .25

                       16

       η = 0.25         2

                       .25

                       16

        η = 0.5         2

                       .25

                       16

       η = 0.75         2

                       .25

                       16

          η=1           2

                       .25
                             0     .25       .5   .75   .95    0     .25      .5       .75   .95        0        .25         .5          .75   .95
                                             α                               α                                               α



                    (b) Simple measures                                                            (c) Comparable pairs

                                                                                                                        75.0
         Degree                                                                    Alpine skiing
                                                                                                                     71.8

            Peak                                                                                                                          85.9
                                                                                        Cycling
                                                                                                        64.8

            Sum              Alpine skiing                                                           62.6
                                                                                     Swimming
                             Cycling                                                                                              80.3
           Mean              Swimming                                                                                             d≥2
                                                                                                                 All

                  0.0            0.2     0.4    0.6      0.8       1.0                             60            70       80                     90
                                       Median Kendall τb                                                          Pairs (%)


Figure S2: (a) Median rank agreement. Within each map, α increases to the right and γ∗
upwards. White circles mark the reference. (b) Agreement with simple measures. (c) Pairs
with a guaranteed weak ordering over the full parameter domain, before and after requiring
both athletes to have at least two ranked achievements.

The lowest median τb over the grid was 0.768 in skiing, 0.782 in cycling and 0.540 in swimming.
In swimming the minimum occurred at (0.15, 0.25, 1). At η = 1, the exponent γ∗ Nj /N∗ can be
small for short lists. This compresses differences between local scores and can give participation
breadth greater influence on the ordering.



                                                                    14
S4.3    Simple measures and the top decile

For a stratum of size n, let k = ⌈n/10⌉. Assign membership ai = 1 above the cut and zero
below it. Divide the remaining places equally among those ∑︁ tied at the cut. For two orderings
with memberships ai and bi , the retained fraction is k −1 i min(ai , bi ). This equals the usual
overlap fraction in the absence of boundary ties. We rounded log scores to 12 decimal places
before comparing them to limit numerical tie breaking.

Table S10: Agreement with the reference ordering. Each cell gives the median τb and median
percentage of the top decile retained across strata, computed separately. Peak, sum and mean
use the observed local scores. The last row gives the minimum of each median over the 700
settings. The two minima may occur at different settings.
                                 Alpine skiing            Cycling            Swimming
                Measure           τb      Top (%)        τb   Top (%)         τb    Top (%)
                Degree         0.608         29.0    0.289          44.9   0.236         47.3
                Peak           0.888         63.1    0.955          69.6   0.826         69.7
                Sum            0.899         76.6    0.983          87.7   0.905         83.9
                Mean           0.825         67.6    0.909          48.9   0.773         53.5
                Grid minimum   0.768         63.1    0.782          65.9   0.540         61.6

The undiscounted sum agreed most closely with the index in all three sports. Agreement across
the whole ranking could still conceal differences near the top. In cycling, for example, the mean
local score gave a median τb of 0.909 but retained only 48.9% of the reference top decile.


S4.4    Parameter-independent comparisons

For each unordered pair we tested both directions of the matching criterion in the main text.
An achievement can cover another if its losses ℓ and N ℓ are both no larger. We processed the
achievements to be covered in increasing order of ℓ, using the eligible unused match with the
largest N ℓ. This choice preserves feasibility. If a feasible assignment uses another match now
and the chosen one later, the two can be exchanged because later bounds on ℓ are at least as
large and the displaced match has no larger N ℓ.

Table S11: Within-stratum dominance. Counts are summed over strata. Comparable pairs
include mutual matches once. An athlete is undominated if no other athlete dominates them
without reciprocal dominance. Percentages use the pair and athlete counts in each row.
       Sport       Set    Athlete–years          Pairs Comparable (%) Mutual Undom. (%)
       Skiing   All             33,194 95,544,934                    74.99         132     29 (0.09)
                d≥2             29,880 77,284,465                    71.84          17     29 (0.10)
       Cycling  All              5,602    740,400                    85.85          98     71 (1.27)
                d≥2                545      7,483                    64.79           0     51 (9.36)
       Swimming All              2,534    542,871                    62.61          35     25 (0.99)
                d≥2              1,677    235,477                    80.31           0     25 (1.49)

The criterion gives a lower bound on the share of pairs whose order cannot reverse. An
unmatched pair may still retain its order for all parameter values. Restricting the comparison
to d ≥ 2 reduced this bound in cycling but raised it in swimming. The restriction selects pairs
after scoring and leaves Nj and all ranks unchanged.



                                                    15
S4.5    Which comparisons change in swimming?

The lowest median τb in swimming was 0.540 at (α, γ∗ , η) = (0.15, 0.25, 1). Changing only η
from zero to one gave almost the same result (0.543). We therefore examined how the choice
of reference size affects this comparison. This exploratory check was prompted by the grid
results.
Reference size. The 12 swimming lists contained between 25 and 119 athletes each. At
γ∗ = 1, η = 1 and N∗ = 1000, the exponents applied to the relative scores range from 0.025 to
0.119. Small exponents bring all positive scores closer to one. An additional placing can then
outweigh a large difference in rank.
To vary the relative exponents
                      ∏︁12      across events while holding their geometric mean at one, we
also set N∗ = G = ( j=1 Nj )   1/12 separately in each stratum. Here G ranged from 48.7 to
65.7. Both choices give the same reference ranking at η = 0. At other values of η, changing
N∗ rescales all exponents by a common factor and is equivalent to changing γ∗ .

Table S12: Median Kendall τb relative to the reference ranking across the six swimming strata,
with α = 0.5 and γ∗ = 1. Only the first row belongs to the original grid.
                       Reference size   η=0        0.25     0.50    0.75      1
                       N∗ = 1000        1.000   0.865      0.703   0.589   0.543
                       N∗ = G           1.000   0.953      0.905   0.861   0.819

Pairwise reversals. We counted a reversal when (Saref − Sbref )(Sa − Sb ) < 0. Pairs tied in
either ranking remain in the denominator and contribute no reversal. We pooled counts within
the six strata, comparing no athletes across strata. Degree refers to the 12 events selected here.

Table S13: Percentage of pairs reversing order relative to the reference. The first column of
percentages uses the setting with the lowest median τb on the grid. The last two use η = 1 in
Table S12.
           Ranked events per swimmer       Pairs        Grid minimum   N∗ = 1000     N∗ = G
           One each                       63,391                9.71          9.71     9.71
           One vs. two or more           244,003               39.35         39.27     9.93
           Two or more each              235,477                9.78          9.57     8.01
           All pairs                     542,871               23.06         22.94     9.07

The choice of scale mattered most when only one swimmer had multiple placings. For two
swimmers ranked in one event each, a common positive rescaling of the exponents preserves
their order at fixed η. This explains the identical first-row percentages. None of the pairs
certified by the dominance criterion reversed order in any of these comparisons.
The matching criterion certified 38.34% of the mixed pairs in swimming (93,552 of 244,003),
compared with 87.74% in skiing and 68.38% in cycling. Failure to certify a pair leaves its
ordering unresolved. The reversal rates in Table S13 measure changes actually observed at the
specified settings.




                                                   16
