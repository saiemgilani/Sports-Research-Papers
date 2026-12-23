<!-- source: library/preprints/arXiv/2026/2026 - Variance Scaling of Elo Ratings under Rating-Based Matching - Nozawa.pdf -->
<!-- item: https://arxiv.org/abs/2612.36369 -->
<!-- authors: Wataru Nozawa -->
<!-- machine conversion from the stored PDF via pdftotext, 2026-12-23; equations, tables and figures are NOT preserved - consult the PDF for those -->

# Variance Scaling of Elo Ratings under Rating-Based Matching

                                                                      VARIANCE SCALING OF ELO RATINGS
                                                                        UNDER RATING-BASED MATCHING

                                                                                    B Y WATARU N OZAWA1,a
                                                            1
                                                                Department of Economics, Fukuoka University, a nozawa@fukuoka-u.ac.jp

                                                                 Elo ratings can serve both to select opponents and to forecast game out-
                                                            comes, and the outcomes of the selected games update the ratings. We show
                                                            how this feedback lets the matching rule shape the scale of the ratings and,
                                                            in turn, the accuracy of forecasts across the population. In a finite popula-
arXiv:2612.36369v1 [math.PR] 22 Dec 2026




                                                            tion with fixed, bounded skills and Bradley–Terry outcomes, each round di-
                                                            vides the players at random into batches of mean size B and pairs neighbours
                                                            within each batch in an overall virtual order by rating band, with independent
                                                            uniform positions within bands. Thus B = 2 gives a uniform perfect match-
                                                            ing, and larger batches bring opponents closer in this order on average. At a
                                                            fixed gain and under a sufficient condition on the band width, the expected
                                                            population variance is of order B 2 under every invariant law, even when all
                                                            skills are identical, and of order min(t, B 2 ) after t ≥ 1 rounds from zero rat-
                                                            ings. At stationarity, the mean absolute rating gap and mean excess log loss
                                                            are of order one on played games. Under the width condition, uniformly sam-
                                                            pled pairs evaluated at the same ratings have a mean absolute gap of order B.
                                                            Their mean excess log loss has the same order for sufficiently large B. Rank-
                                                            cut counts and Lyapunov drift give variance bounds uniform over population
                                                            sizes and skill arrays with a common bound, at fixed model parameters. An
                                                            invariant law exists for every positive gain K, logistic slope β, and mean
                                                            boundary spacing. It is unique, with Cesàro convergence, when Kβ ≤ 4.


                                              1. Introduction.

                                              1.1. How matching shapes the rating scale. Elo ratings [7] can serve two purposes at
                                           once. A matchmaker can use them to select opponents of similar rating, and the same ratings
                                           give a forecast for a game between any two players. Each game then updates the ratings
                                           that select future opponents. This feedback matters for prediction. At a fixed logistic slope, a
                                           rating difference is proportional to the predicted log odds of a win, so a change in the scale
                                           of the ratings changes the forecasts even if it leaves the ranking intact. We ask two questions.
                                           How does the matching rule shape the rating scale? And what does an evaluation on the
                                           games that are played tell us about forecasts across the population?
                                              How tightly to match by skill is a practical design choice. In Call of Duty’s core multiplayer
                                           modes, skill percentiles are one input to lobby formation, and the underlying skill scores are
                                           used to balance teams. In a 2024 North American test in Modern Warfare III, Activision
                                           reported that fewer players returned within 14 days under looser skill constraints than under
                                           the standard configuration [1, pp. 8–9, 14–15].
                                              The scale of the ratings can itself change under adaptive comparison. In the Math Garden
                                           system, where current ratings guide the selection of practice items, Hofman et al. [11] docu-
                                           ment an increase over time in the spread of the ratings of subtraction items, and Bolsinova,
                                           Gergely and Brinkhuis [3] find such inflation in simulations with adaptive item selection

                                              MSC2020 subject classifications. Primary 60J05; secondary 60J20, 62F07.
                                              Keywords and phrases. Elo ratings, rating-based matching, Markov chains, stationary distributions, variance
                                           scaling, rank cuts, Lyapunov drift.

                                                                                                   1

2                                         W. NOZAWA

when learner and item ratings are both updated. We study how matching shapes the scale of
ordinary Elo ratings in a model where all players have the same role.
   In our model the strength of rating-based matching is a single parameter, the mean batch
size B, and the skills and the update rule are held fixed. In each round the players arrive in a
uniformly random order, and the list is split into consecutive batches of about B players. Each
batch is ordered by rating band, keeping arrival order within a band, and neighbours in this
order are paired. In the arrival interpretation, B is the average number of arrivals collected per
batch. At B = 2 the result is a uniform perfect matching. Larger batches let the matchmaker
pair players who are closer in the overall virtual order of Section 2.2, in which positions
within each band are randomized independently of the batch allocation. The correlation ρrank
of opponents’ ranks in this virtual order satisfies 1 − ρrank ≍ B −2 (Proposition 2.3).
   Our central insight is that the batch size governs the order of the rating spread. Under a
sufficient condition on the width of the rating bands, the rating of a uniformly sampled player
has stationary standard deviation of order B. This holds uniformly over population sizes and
skill configurations, and in particular when all players have the same skill, so that every true
win probability is one half. From zero ratings the expected population variance is of order
min(t, B 2 ) after t rounds, reaching its stationary order of magnitude on the time scale B 2 .
   At stationarity, the mean absolute rating gap is of order one on played games for every
B. Under the width condition, uniformly sampled pairs evaluated at the same ratings have
a mean absolute rating gap of order B. At the fixed logistic slope, their mean absolute pre-
dicted log odds are therefore of order B, while the true log odds stay bounded. We measure
forecast accuracy by the mean excess log loss relative to forecasts based on the true skills.
At stationarity this loss is of order one on played games for every B, and of order B on
uniformly sampled pairs for sufficiently large B under the same condition. An evaluation on
played games alone can therefore miss a substantial loss of accuracy on pairs drawn across
the population. The scale of the raw ratings can differ across batch sizes at fixed skills.
   The simulations in Section 6 illustrate these orders. With 1024 players whose skills are
equally spaced in [−1, 1], we fix the gain, logistic slope and band spacing, and vary B from
2 to 64. The estimated stationary variance rises from 0.737 to 125.962. Mean excess log loss
changes from 0.064 to 0.076 nats per game on played games and from 0.064 to 3.073 on
uniformly sampled pairs. In a separate simulation with identical skills, the variance estimate
at B = 64 is 117.682.

    1.2. Main results and proof ideas. Consider an even population of N ≥ 4 players with
fixed skills, centered and bounded in absolute value by τ . In each round, the players are
allocated uniformly at random to q batches of prescribed, nearly equal even sizes, where
2 ≤ q ≤ N/2 and B = N/q. Fresh Poisson boundaries with mean spacing δ > 0 partition
the rating axis into bands shared by all batches. Conditional on the ratings and bands, each
player draws an independent uniform virtual location in the band containing their rating,
and players are paired consecutively in virtual order within each batch. This rule has the
same law as the arrival description above (Appendix A.4). The bands make the matching
probabilities continuous in the rating state and give each perfect matching positive probability
at every state (Lemma 2.4). Outcomes follow the binary Bradley–Terry model [5]. The true
win probabilities and the Elo forecasts use the same logistic slope β > 0, and all players
update simultaneously with a fixed gain K > 0.
    Write VN for the expected population variance under an invariant law and VN (t) for the
expected population variance after t rounds from zero ratings. Let ρrank be the correlation
of opponents’ ranks in the overall virtual order. Proposition 2.3 gives an exact formula for
it, which depends only on the batch sizes. Under the sufficient width condition (W), Theo-
rems 4.1 and 4.2 give
       VN ≍ B 2 ≍ (1 − ρrank )−1 ,       VN (t) ≍ min(t, B 2 )    for every integer t ≥ 1.

                             VARIANCE SCALING OF ELO RATINGS                                   3

The comparisons are uniform over population sizes, batch counts and admissible skill arrays,
for fixed model parameters, a common skill bound and common width-condition data. The
stationary estimates hold under every invariant law, and the upper bounds hold for every
δ > 0. The same theorems give the corresponding orders for every fixed positive moment
of the absolute ratings. Condition (W) uses a bound on the penalty from rating gaps and
requires a positive margin after accounting for virtual displacement. Either of two explicit
tests implies it. Test (D) bounds δ by the smallest conditional standard deviation of an update.
The threshold in test (N) is independent of the skill bound.
   Proposition 4.5 shows that the mean absolute rating gap on played games is bounded above
and away from zero, at stationarity and at every positive integer time from zero, for every
δ > 0.√Under (W), the corresponding orders for a uniform pair of distinct players are B and
min( t, B). The excess log loss bounds in Propositions 5.2 and 5.4 transfer this comparison
to prediction. At stationarity the loss on played games is of order one for every δ > 0, and the
loss on uniform pairs is of order B for sufficiently large B under (W).
   The proofs start from the conservation of total rating. The combined rating of a set of
players changes only through games with one player inside the set and one outside, so the
number of games crossing a cut controls the transfers between the two parts of the population.
For a cut in the overall virtual order, a batch contributes exactly one crossing game if it has
an odd number of players on one side, and none otherwise. Given the ratings and virtual
locations, the mean number of crossings after virtual rank k is of order min(k, N − k, q).
The lower bound extends to cuts defined by arbitrary label sets (Lemma 2.2). Applied to
cuts in the actual rating order, it gives the upper Lyapunov drift estimate of Lemma 3.1.
For the lower bounds on the scale we use a quadratic potential with a clipped derivative,
which separates the gain from outcome noise from the cost of matching across rating gaps.
Condition (W) leaves a positive margin after the cost of virtual displacement, and the ordering
within batches controls the remaining cost. A single lower drift estimate (Lemma 4.3) then
gives both the stationary and the zero-start lower bounds.
   An invariant law exists for every K, β, δ > 0 (Theorem 3.2). The proof follows the drift and
tightness argument of Cortez and Tossounian [6, Theorems 2.5 and 3.1], with the cut-crossing
drift in place of their estimate for a sequential model with fixed sampling probabilities, and
with continuity of the matching probabilities giving the Feller property. When Kβ ≤ 4, the
invariant law is unique (Theorem 3.3). We replay the matches and outcomes of one chain
from a second initial state, show that the replay law is absolutely continuous with respect
to the genuine path law from that state (Lemma 3.4), and apply the asymptotic coupling
criterion of Hairer, Mattingly and Scheutzow [10, Corollary 2.2]. The replay also transfers
ergodic averages to chains started from any fixed centered rating state. The empirical Cesàro
laws converge almost surely to the invariant law, and their expectations converge to the same
law, weakly and for continuous test functions of polynomial growth.
   The remaining results separate several senses in which a rating system can perform well
(Section 5). Balanced games are informative about the skill difference of the two oppo-
nents. As normalized mean per-game information approaches its maximum, the informa-
tion in the unit direction of the centered skill vector tends to zero if the skill variance stays
bounded away from zero (Proposition 5.1). The population objective for fitting a Bradley–
Terry model to the stationary Elo forecasts on played games uniquely identifies the centered
skill vector (Proposition 5.2), and every player’s mean forecast on played games agrees with
that player’s mean win probability, although calibration conditional on the signed rating gap
fails (Corollary 5.3). Across the population, the mean squared error of the raw ratings is
VN (1 + O(B −1 )) under (W), and an exact decomposition separates the mismatch of scale
from imperfect correlation with the skills (Proposition 5.4). In the simulations the raw error
rises alongside the rating–skill correlation, while the error after an optimal fixed rescaling
falls.

4                                           W. NOZAWA

   1.3. Relation to previous work. Glickman and Jones [8] review paired-comparison mod-
els and rating systems. Aldous [2] studies the Elo Markov chain with uniformly sampled
pairs, including convergence to a unique invariant law under his assumptions. Cortez and
Tossounian [6] establish exponential convergence in 2-Wasserstein distance for a sequen-
tial Elo chain with uniformly sampled pairs, under their assumptions and an initial moment
condition. They also give a population-uniform small-gain bound of order the square root
of the gain on stationary mean absolute rating error relative to skills. Olesker-Taylor and
Zanetti [13] give graph-dependent accuracy bounds for time-averaged projected Elo on
exogenous comparison graphs, including parallel games. In these models the comparison
law is specified independently of the current ratings. In our chain the matching law depends
on the current ratings, and we vary the strength of this dependence at a fixed gain. The sta-
tionary linear balance and quadratic estimate in Proposition 4.1 and Lemma 4.2 of [6] have
counterparts here (Lemma 4.4).
   Jabin and Junca [12] study limited-range interactions in kinetic equations for ratings and
show that groups with different rating offsets can emerge depending on initial conditions.
We study a finite population with fixed skills, unprojected updates at fixed gain and random
batches in each round. Our results give population-uniform moment bounds at stationarity
and at finite times.
   For the adaptive learning systems mentioned above, the Urnings algorithm of Bolsinova et
al. [4] modifies the transitions to preserve a prescribed invariant distribution under adaptive
comparison selection. We retain ordinary Elo and derive finite-population scale laws for sta-
tionary and transient dispersion, separating the gaps on played games from those on uniform
pairs.
   The distinction between information on a single comparison and information about the
skill vector is related to paired-comparison design and estimation. Graßhoff and Schwabe [9]
show that optimal Bradley–Terry designs depend on the skill configuration. Shah et al. [14]
characterize the dependence of minimax estimation error on comparison graph topology in a
fixed-design setting. We study the information generated by an endogenous comparison rule
and identify skills at the level of a stationary fitting objective.
   Section 2 introduces the model and matching geometry. Section 3 establishes existence,
uniqueness and Cesàro convergence under the respective conditions. Section 4 gives the scale
and gap estimates. Section 5 studies information, prediction, calibration and rating accu-
racy. Section 6 provides numerical illustrations. Section 7 discusses open questions, and
Appendix A gives auxiliary proofs.

   2. Model and matching geometry. Players are paired within random batches. The order
of the virtual locations yields bounds on how many games cross a cut and an exact formula
for the correlation of opponents’ ranks.

   2.1. Skills, forecasts and updates. Fix an even population of N = 2m ≥ 4 players. Player
i has a fixed skill θi and an initial rating Ri,0 . We normalize the skills and initial ratings so
that
                                  N
                                 ∑︂                N
                                                  ∑︂
                                       θi = 0,          Ri,0 = 0.
                                 i=1              i=1

We assume |θi | ≤ τ for a fixed τ > 0, with no restriction on the distribution or spacing of the
skills. The centering conditions amount to choosing the origins of the skill and rating scales,
since win probabilities and Elo forecasts depend on differences and the matching rule below
is invariant in law under common translations of ratings.

                              VARIANCE SCALING OF ELO RATINGS                                     5

   Time proceeds in rounds t = 0, 1, . . .. Given the rating vector Rt = (Ri,t )N
                                                                                i=1 at the start
of round t, the players are first partitioned into pairs according to the matching rule in Sec-
tion 2.2. Each pair then plays one game, with no draws. The Bradley–Terry win probability
and the Elo forecast use the same logistic function with slope parameter β > 0,
                                                        1
                                         pβ (x) =            ,
(2.1)                                               1 + e−βx
                        pij = pβ (θi − θj ),        pˆ︁ij,t = pβ (Ri,t − Rj,t ).
The skill bound gives a ≤ pij ≤ 1 − a, where a = pβ (−2τ ) > 0. For a matched pair {i, j}, let
Wij,t indicate a win by i over j, with Wji,t = 1 − Wij,t . Conditional on the history through
the selection of the matching, outcomes are independent across games, with win probabilities
pij .
   At the end of the round, all ratings are updated simultaneously. With a common fixed gain
K > 0, the new rating of player i, whose opponent is j, is
(2.2)                          Ri,t+1 = Ri,t + K(Wij,t − pˆ︁ij,t ).
Write ∆Ri,t = Ri,t+1 − Ri,t . For each matched pair, ∆Rj,t = −∆Ri,t . Thus each rating
changes by at most K, and the population sum is conserved. The rating process has state
space
                                                         N
                                                        ∑︂
                                                    N
                                  H0 = {r ∈ R :               ri = 0}.
                                                        i=1

We suppress the time subscript when discussing a single round, retaining the player indices.

   2.2. Random-batch matching with Poisson bands. Choose the number of batches q, an
integer with 2 ≤ q ≤ m, and let B = N/q be the mean batch size. All batch sizes are even
and as nearly equal as possible. If m is divisible by q, all batches have size B. Otherwise, use
the two even sizes immediately below and above B, with the number of batches of each size
chosen so that their sizes sum to N . For example, with N = 24, we form four batches of size
6 when q = 4, and ∑︁
                   three batches of size 4 and two of size 6 when q = 5. Write ng for the size
                       q
of batch g, so that g=1 ng = N . Arrange the batch sizes in a fixed order.
   Given the rating vector Rt , construct the matching in round t as follows.
1. Batch allocation. Choose uniformly among all allocations of the player labels to the q
   batches with prescribed sizes n1 , . . . , nq .
2. Virtual locations. Independently of the batch allocation, draw a homogeneous Poisson
   point process Πt of intensity 1/δ on the rating axis R, where δ > 0. Its points partition
   the axis into intervals closed on the left and open on the right, which we call bands. All
   batches use the same bands. Given the ratings and bands, draw the virtual location Zi,t of
   each player i uniformly in the band containing Ri,t . These draws are independent across
   players and independent of the batch allocation.
3. Pairing. Within each batch, sort the players by increasing virtual location and pair them
   consecutively. If ig,1 , . . . , ig,ng is the resulting order in batch g, the perfect matching is
                                   q
                                  ⋃︂
                           Mt =         {{ig,2h−1 , ig,2h } : 1 ≤ h ≤ ng /2} .
                                  g=1

   Write Mt (i) for the opponent of player i, and M for the matching when the round is
   understood.

6                                         W. NOZAWA

   To interpret the rule in terms of arrivals, draw a uniform random arrival order indepen-
dently of the Poisson boundaries and split the list into consecutive batches of the prescribed
sizes. Order each batch by rating band, preserving arrival order within each band. Condi-
tional on the ratings and bands, this gives the same matching law as the virtual-location rule.
Appendix A.4 constructs both procedures from common random draws so that their match-
ings agree almost surely.
   Each round uses fresh randomness for the batch allocation, the Poisson boundaries, and
the within-band draws. Game outcomes and updates follow Section 2.1, with Elo forecasts
evaluated at the actual ratings Rt . The rating process is a time-homogeneous Markov chain
on H0 .
   For later use, the batch sizes satisfy
                         B                                    2N
                            ≤ ng ≤ 2B,       ng ≤ 2⌈m/2⌉ ≤        .
                         2                                     3
Conditional on the ratings, two players with ratings Ri,t and Rj,t belong to the same band
with probability
                                        e−|Ri,t −Rj,t |/δ .
Thus, δ sets the scale of rating differences over which the random order within a band can
determine the relative order of two players. In our analysis, the primary role of the Poisson
bands is to ensure that the matching probabilities depend continuously on the rating vector,
as shown in Lemma 2.4(i).
   We focus on B as the main parameter governing the strength of rating-based matching.
When B = 2, every batch contains two players, so the uniform allocation gives a uniform
perfect matching. Larger batches allow the rating-based ordering to operate over a larger pool
of potential opponents. Section 2.3 quantifies this effect through the correlation of opponents’
virtual ranks.

   2.3. Virtual locations, cuts and rank correlation. How does batch size affect the asso-
ciation between opponents’ ranks? Sorting all players by their virtual locations gives their
virtual ranks. Proposition 2.3 gives an exact formula for the correlation between opponents’
virtual ranks. It depends only on the batch sizes, and its difference from one is of order B −2 .
The calculation uses the independence built into the matching rule. Conditional on R and
Z = (Zi )Ni=1 , the ranks are fixed and the batch allocation is still uniform. We can therefore
average squared rank gaps between opponents over the batch allocation.
   To use the virtual locations to study actual rating gaps, we first control the displacement
|Zi − Ri |. Replacing the actual ratings of two opponents by their virtual locations changes
the gap by at most the sum of their displacements. The next lemma gives the common law of
these displacements, which enters the scale and opponent-gap estimates in Section 4.

   L EMMA 2.1 (Virtual displacement). Conditional on R, each displacement |Zi − Ri | has
the same law, which depends only on δ. A random variable T with this law has unbounded
support and satisfies
                                         2δ
                                  ET =      ,       ET 2 = δ 2 .
                                         3
  P ROOF. Conditional on R, the distances L and D from Ri to the left and right Poisson
boundaries are independent exponentials of mean δ. Hence |Zi − Ri | has the law of |U (L +
D) − L|, where U is uniform on [0, 1] and independent of L, D. This law depends only on δ.
  Given L + D, the offset L is uniform on [0, L + D] because the joint density of L, D is
constant at a fixed sum. The offsets L and U (L + D) are therefore conditionally independent

                                    VARIANCE SCALING OF ELO RATINGS                                             7

                                                 Cut after rank 6                               Left count
                   1                                       7            9                  12
   Batch 1                                                                                       1 (odd)

                         2      3                    6                        10
   Batch 2                                                                                       3 (odd)

                                       4     5                      8                11
   Batch 3                                                                                      2 (even)



F IG 1. A realized allocation to three batches of four players. Numbers are global virtual ranks. The cut is after
rank 6. Within each batch the players are paired consecutively in their virtual order. Batches 1 and 2 contain
odd numbers of ranks from the left of the cut, and each contributes one crossing (heavy line). Batch 3 contributes
none. Thus X6 = 2 in this realization.


and uniform on that interval. The two triangles in the unit square where the offsets differ by
more than a fraction x of the interval length give
                   P T > x(L + D) | L + D = (1 − x)2 ,
                    (︁                        )︁
                                                                0 ≤ x ≤ 1,
where we realize T as |U (L + D) − L|. Integrating gives conditional first and second
moments (L + D)/3 and (L + D)2 /6, respectively. Taking expectations yields the stated
moments, since E(L + D) = 2δ and E[(L + D)2 ] = 6δ 2 . Taking x = 1/2 shows that T
exceeds half the band length with conditional probability 1/4. Since the band length has
unbounded support, so does T . Because the Poisson boundaries are shared, the displacements
can be dependent conditional on R.

    The virtual order also lets us count games between the players on either side of a rank cut.
Lemma 2.2 gives a lower bound that applies to any partition of the player labels into two
nonempty sets. Section 3 uses this bound for cuts of the actual rating order to control the drift
of the rating process.
    For a set S of player labels, the cut determined by S is the partition of the labels into S and
its complement. A game crosses this cut if exactly one label in its matched pair belongs to S.
For 1 ≤ k < N , the cut after virtual rank k is the cut determined by the labels with virtual
rank at most k. Let Xk count the games crossing this cut.

   L EMMA 2.2 (Games crossing a cut). (i) For every allocation, a batch with an odd number
of labels on one side of a cut contains at least one crossing game. For the cut after virtual
rank k, the crossing count Xk equals the number of batches with an odd number of labels
among the first k virtual ranks, and Xk ≤ min(k, N − k, q).
   (ii) Given R, Z, fix any set of k player labels. The expected number of games crossing its
cut, averaged over the batch allocation, is at least min(k, N − k, q)/8. In particular,
             min(k, N − k, q)
(2.3)                         ≤ X k ≤ min(k, N − k, q),                     X k = E[Xk | R, Z].
                    8


   P ROOF. For (i), a game contributes one label to the count on a given side of the cut exactly
when it crosses the cut. Every other game contributes zero or two. Thus an odd count forces
a crossing. For the cut after virtual rank k, the labels on the first side form an initial block in
each batch. Consecutive pairing gives exactly one crossing when the block has odd size and
none when it has even size (Figure 1). Each crossing uses one label from each side, and each
batch contributes at most one crossing.

8                                            W. NOZAWA

   For (ii), we bound the probability of an odd count in each batch and then sum over the
batches. Fix R, Z and the cut. Let S be its smaller side, choosing either side if they have
equal size, and put s = |S| = min(k, N − k). Since each batch has even size, its counts on
the two sides of the cut have the same parity. All probabilities below are conditional on R, Z.
   Represent the uniform allocation by a uniform permutation       ∏︁q of the labels into numbered
slots, with ng slots in batch g. Each allocation arises from g=1 ng ! permutations. Before
revealing the labels, fix a batch g, list its slots and the slots outside it in fixed orders, and pair
corresponding slots until the shorter list is exhausted. The slots outside batch g include those
of at least one other batch. Thus both lists have at least B/2 slots, so at least B slots belong
to these pairs.
   Call a slot pair mixed if exactly one of its labels belongs to S, and let F be the event that
there is a mixed pair. Conditional on the unordered contents of each pair and the labels in the
unpaired slots, all orientations of the pairs are equally likely. On F , choose a mixed pair using
a fixed order of the pairs. With all other orientations fixed, its two equally likely orientations
give opposite parities for the count in batch g. Thus the probability of an odd count is at least
1
2 P(F ).
   To bound P(F ), reveal the slots of the labels in S in a fixed order. Let J be the index of
the first reveal of a paired slot, with J = ∞ if none is revealed. Until that reveal, all paired
slots are still available. Each reveal therefore hits a paired slot with conditional probability at
least B/N = 1/q. Hence
                                                                   s
                               P(J ≤ s) ≥ 1 − (1 − 1/q)s ≥             ,
                                                                 q+s
where the last inequality follows from 1 − 1/q ≤ e−1/q and es/q ≥ 1 + s/q.
   Suppose that J = j, so that the jth reveal is the first to reach a paired slot. Both slots in
that pair were unrevealed before step j. Since step j reveals just one slot, its partner is still
unrevealed afterward. Given the first j reveals, its occupant is uniform among the N − j
unrevealed labels, of which N − s lie outside S. Consequently,
                                      s
                                     ∑︂               N −s 1
                           P(F ) ≥         P(J = j)       ≥ P(J ≤ s).
                                     j=1
                                                      N −j 2

The probability of an odd count in batch g is therefore at least s/[4(q + s)]. Summing over
the q batches and using (i) gives an expected crossing count of at least qs/[4(q + s)] ≥
min(s, q)/8. This proves (ii) and (2.3).

   Sample a uniformly oriented game by drawing a label i uniformly, independently of the
round, and taking j = M (i). Write ri and rj for the two players’ virtual ranks and ρrank for
their Pearson correlation.
   The games in Figure 1 illustrate how the matching pairs consecutive ranks within each
batch. In a batch of size n, these rank gaps are of order N/n on average. Since a uniform
rank has variance of order N 2 , this suggests that 1 − ρrank is of order B −2 .

    P ROPOSITION 2.3 (Virtual rank correlation).        For the stated batch design,
                                             q
                                     6       ng 2N − ng + 2
                                            ∑︂
(2.4)                1 − ρrank =                                ≍ B −2 .
                                   N − 1 g=1 N (ng + 1)(ng + 2)

The same formula holds for the correlation conditional on R, Z. In particular, if all batches
have size B, then
                                           6(2N − B + 2)
                         1 − ρrank =                           .
                                      (N − 1)(B + 1)(B + 2)

                             VARIANCE SCALING OF ELO RATINGS                                  9

    P ROOF. Fix R, Z. The virtual ranks in a batch of size n form a uniform n-element subset
U1 < · · · < Un of {1, . . . , N }. Put U0 = 0 and Un+1 = N + 1. The n + 1 gaps Uℓ+1 − Uℓ
are positive integers with sum N + 1. Conversely, the partial sums of any such gap vector
recover a unique subset. Thus the gap vector is uniform over all such vectors, and the gaps
are exchangeable. Each gap has mean (N + 1)/(n + 1) and the same second moment as the
first gap U1 . In particular, this second moment is common to all games in the batch.
(︁U1For
     +1
        )︁0 ≤∑︁
              d ≤ N − n, the event U1 > d means that all n sampled ranks exceed d. Using
               U1 −1
    2      =   d=0 (d + 1), we obtain
                        (︃        )︃          N −n        (︃     )︃ (︁N +2)︁
                           U1 + 1        1 ∑︂                N −d
                      E              = (︁N )︁      (d + 1)         = (︁n+2
                                                                        N
                                                                          )︁ .
                              2          n
                                                               n        n
                                          d=0

The last sum counts the (n + 2)-element subsets of {1, . . . , N + 2} by their second smallest
element, d + 2. There are d + 1 choices below it and N − d elements above it. Hence
                             (︃        )︃
                                U1 + 1            (N + 1)(2N − n + 2)
                  EU12 = 2 E              − EU1 =                          .
                                  2                  (n + 1)(n + 2)
  The uniformly sampled endpoint belongs to batch g with probability ng /N . Averaging the
common second moment within each batch gives
                                             q
                               2
                                            ∑︂ ng (N + 1)(2N − ng + 2)
                   E[(ri − rj ) | R, Z] =                                  .
                                            g=1
                                                  N   (ng + 1)(ng + 2)

Both endpoint ranks are uniform on {1, . . . , N }, even conditional on R, Z and the allocation,
because the opponent map permutes the labels. They have the same mean and variance (N 2 −
1)/12, so
                                             N2 − 1
                             E[(ri − rj )2 ] =      (1 − ρrank ).
                                                6
The same identity holds for the conditional expectation and conditional correlation given
R, Z. Since the conditional squared gap above is constant in R, Z, both correlations give
(2.4). Finally, B/2 ≤ ng ≤ 2B and ng ≤ N make the fraction (2N − ng + 2)/[(ng + 1)(ng +
2)] of order N/B 2 , uniformly over the batches. The weights ng /N sum to one, yielding the
stated order.

   For B = 2, the two virtual ranks form a uniform ordered pair of distinct ranks, giving the
finite-population correlation ρrank = −1/(N − 1). More generally, (2.4) depends only on the
batch sizes. It measures the association between opponents’ virtual ranks. The association
between their actual rating values also depends on the rating state and the placement of the
bands.

   2.4. Population dispersion and sampling conventions. We measure the spread of ratings
across the population by the expected population variance, both at stationarity and at finite
times. We also compare actual opponents with uniformly sampled pairs. To define these
quantities, we specify how we average over rating states and how we sample pairs.
   For an invariant law π, let Eπ denote expectation over the rating state with law π. For
a fixed initial state x, let Ex denote expectation for the process started at x, including the
independent draw of a uniform endpoint when one is used. At stationarity and at time t,
respectively, define
                              [︄    N
                                         ]︄                 [︄    N
                                                                         ]︄
                                 1 ∑︂ 2                        1 ∑︂ 2
(2.5)                VN = Eπ          R ,        VN (t) = E         R       .
                                 N i=1 i                       N i=1 i,t

10                                         W. NOZAWA

In the second expression, the initial state is understood. The ratings sum to zero in every state,
so the average squared rating is the population variance. Theorem 3.2 establishes existence
and moment bounds for invariant laws, and Theorem 3.3 gives a sufficient condition for
uniqueness.
   For actual opponents, EM denotes expectation over a rating state with law π and a fresh
uniformly oriented game, including its outcome. For comparison, EU denotes expectation
over a rating state with the same law π and a uniform ordered pair of distinct player labels
drawn independently of the state and the matching. The uniform pair is used only to evaluate
quantities at the sampled state. At a finite time t, we apply the corresponding sampling rule
to the rating state after t completed rounds.
   Conditional on the realized rating state, virtual locations, and matching, each endpoint
of a uniformly oriented game is uniform on the player labels. The first endpoint is drawn
uniformly, and the second is its image under the opponent map, which permutes the labels.
Each endpoint of a uniformly sampled pair is also uniform on the player labels.
   For nonnegative quantities, we write x ≲ y if x ≤ Cy for a common constant C, and x ≳ y
if y ≲ x. We write x ≍ y when both bounds hold. Unless otherwise indicated, the constants
may depend on the fixed parameters K, β, δ, τ , on fixed moment orders, and on common
width-condition data where required. They are uniform over N, q, t, admissible skill arrays,
and invariant laws. In particular, the mean boundary spacing δ is fixed and strictly positive.

   2.5. Regularity of the matching law. The Poisson bands make the matching probabilities
continuous in the rating vector and give every perfect matching positive probability. We use
these properties at fixed population size to establish existence and uniqueness of the invariant
law and to identify skill differences from stationary comparisons.
   For x ∈ H0 , let Qx be the law of the perfect
                                           ∑︁ matching produced by the rule in Section 2.2
at rating state x. We use ∥µ − ν∥TV = 21 M |µ(M ) − ν(M )|.

   L EMMA 2.4 (Regularity of the matching law).        Fix the batch design and δ > 0. For all
x, y ∈ H0 and every perfect matching M ,
                                      N                           √
                                     ∑︂                            N
                (i)   ∥Qx − Qy ∥TV ≤    (1 − e−|xi −yi |/δ ) ≤       ∥x − y∥2 ,
                                          i=1
                                                                   δ
                                          exp[−(maxi xi − mini xi )/δ]
                       (ii)   Qx (M ) ≥                                > 0.
                                                  (N − 1)!!

    P ROOF. To prove (i), construct the matchings at x and y using the same batch allocation
and Poisson boundaries. For each player, draw an independent uniform variable on [0, 1] and
use it in both states as the fractional position of that player’s virtual location within their
band. If no boundary lies between xi and yi for any i, every player has the same band and
virtual location in both constructions, so the matchings coincide. The number of boundaries
between xi and yi is Poisson with mean |xi − yi |/δ. The probability of at least one boundary
is therefore 1 − e−|xi −yi |/δ . The coupling bound for total variation and a union bound give
the first inequality in (i). The second follows from 1 − e−u ≤ u and Cauchy–Schwarz.
   To prove (ii), the probability that no boundary lies between the smallest and largest rat-
ings is exp[−(maxi xi − mini xi )/δ]. On this event, conditional on the boundaries, all virtual
locations are independent and uniform in the same band, independently of the batch alloca-
tion. The conditional matching law is invariant under relabeling and hence uniform over the
(N − 1)!! perfect matchings. This gives the lower bound in (ii).

                             VARIANCE SCALING OF ELO RATINGS                                 11

   3. Stationary laws and time averages. We establish existence and population-uniform
moment bounds for all positive gains, logistic slopes and mean boundary spacings. We prove
uniqueness and convergence of time averages under the sufficient condition Kβ ≤ 4. The
scale estimates in subsequent sections apply to every invariant law, regardless of uniqueness.

   3.1. Existence and moment control. To establish existence and bound the moments of
invariant laws, we use a Lyapunov function that grows rapidly as ratings move away from
zero. Its drift is its expected change over one round, conditional on the current ratings. We
seek a drift bound in which the expected decrease grows with the value of the function when
that value is large. This gives a uniform bound over time on its expectation, which makes the
time-averaged laws tight. The Feller property then ensures that their weak limits are invariant.
The same drift bound also controls moments under any invariant law.
   The negative contribution to the drift comes from games between players with widely sep-
arated ratings. In such a game, the Elo forecast gives the higher-rated player a win probability
close to one, while the true win probability is bounded away from one. The expected transfer
therefore goes from the higher-rated player to the lower-rated player. To quantify this effect
across the population, we order players by their actual ratings. After a monotone transforma-
tion of the ratings, the gap between two opponents is the sum of the successive increments
at the cuts they cross. Lemma 2.2 applies to cuts determined by arbitrary sets of labels, so
it bounds from below the expected number of games crossing each cut in the actual rating
order. Summing the increments with these crossing counts gives a lower bound on the total
transformed gap, and hence quantifies the negative contribution to the drift.
   Let P be the one-round transition operator on H0 , so that Pf (R) = E[f (Rt+1 ) | Rt = R]
whenever this expectation is defined. For s > 0, set
                                                N
                                          1 ∑︂
                                 Ms (R) =       cosh(sRi ),
                                          N i=1

and denote the mean of the q largest values of cosh(sRi ) by Mstop (R). The latter controls
the contribution of the extreme ratings to the drift.

   L EMMA 3.1 (Uniform upper drift). For every admissible batch design and skill array,
every δ > 0, and every R ∈ H0 , the following bound holds whenever 0 < sK ≤ 1.
                                                    s
(3.1)                   (P − I)Ms ≤ C1 s2 Ms − c1 (Mstop − 1),
                                                    B
where c1 = Ka/16 and C1 = K/(2eβ) + eK 2 /2. Here I denotes the identity operator.

  P ROOF. We first bound the drift in one game. We then use the cut bound to estimate the
expected total transformed gap across games and relate that estimate to the q largest terms in
Ms .
Step 1. Drift in one game. Fix the state R and the matching M . Write σi = sinh(sRi ) for
each player. In a game with Ri ≥ Rj , the two players’ combined contribution after a transfer
u to player i is
                       Φij (u) = cosh(s(Ri + u)) + cosh(s(Rj − u)).
For |u| ≤ K, we have Φ′′ij (u) = s2 Φij (u) ≤ es2 Φij (0), since cosh(x + y) ≤ e|y| cosh x and
sK ≤ 1. As |∆Ri | ≤ K, Taylor’s formula gives
         E[Φij (∆Ri ) − Φij (0) | R, M ] ≤ Φ′ij (0) E[∆Ri | R, M ] + 21 eK 2 s2 Φij (0).

12                                             W. NOZAWA

The addition formulas give
                                                                  (︃                 )︃
                                                                       s(Ri − Rj )
                  Φ′ij (0) = s(σi − σj ) = sΦij (0) tanh                                  ≥ 0.
                                                                            2
We can therefore use the upper bound E[∆Ri | R, M ] = K(pij − pˆ︁ij ) ≤ K(e−β(Ri −Rj ) − a).
Applying tanh x ≤ x and xe−βx ≤ 1/(eβ) for x ≥ 0 gives
               E[Φij (∆Ri ) − Φij (0) | R, M ] ≤ C1 s2 Φij (0) − Kas(σi − σj ).

Step 2. From cut crossings to the total gap. To use Lemma 2.2, we compare the total gap
across actual games with a sum that counts each cut increment min(k, N −k, q) times. Taking
the difference between the upper and lower q terms in the transformed rating order gives
exactly these weights. It also retains the extremes on both sides, which we use in Step 3.
   Order players by their actual ratings, breaking ties by label, and write R(k) and σ(k) for
the corresponding ordered values. Set
                                             q
                                            ∑︂ (︁                   )︁
                                   Ls =             σ(N +1−ℓ) − σ(ℓ) .
                                            ℓ=1

Let ξk = σ(k+1) − σ(k) ≥ 0, and let X    ˜︁k count the actual games crossing the cut after rank k
in this order. If Γ is the sum of the transformed gaps over the actual games, then
                          N
                          ∑︂−1                           N
                                                         ∑︂−1
                     Γ=          X
                                 ˜︁k ξk ,         Ls =          min(k, N − k, q) ξk .
                          k=1                            k=1

In the first identity, each game contributes the increments at the cuts it crosses. In the second,
the ℓth difference contributes ξk exactly when ℓ ≤ k ≤ N − ℓ.
   The cut here is determined by the k lowest-rated labels, so we use the arbitrary-label-set
bound in Lemma 2.2. Given R, Z, the expected crossing count is at least min(k, N − k, q)/8.
The cut and its increment are fixed given R. Averaging over Z given R and using the two
identities yields
                                            E[Γ | R] ≥ Ls /8.

Step 3. From the total gap to the largest terms. Let Rmed be a median. Since q ≤ N/2, the
upper and lower q terms in Ls give the q largest transformed distances from the median in
each half of the rating order. Thus, for any set A of q labels,
                                ∑︂
                                     |σi − sinh(sRmed )| ≤ Ls .
                                   i∈A

   Centering controls the additional distance from the median to zero. The gaps R(N +1−ℓ) −
R(ℓ) are nonincreasing in ℓ, so their mean
                                      ∑︁ over the first q terms is at least their mean over all
                                   −1
N/2 terms. The latter equals 2N         i |Ri − Rmed |, which is at least 2|Rmed | because the
ratings sum to zero. Applying sinh x − sinh y ≥ 2 sinh((x − y)/2) for x ≥ y and Jensen’s
inequality gives Ls ≥ 2q| sinh(sRmed )|. Taking A to be the labels of the q largest values of
cosh(sRi ), the triangle inequality and cosh x − 1 ≤ | sinh x| give
                        q(Mstop − 1) ≤ Ls + q| sinh(sRmed )| ≤ 2Ls .

                             VARIANCE SCALING OF ELO RATINGS                                    13

   Each player appears in exactly one game. Summing the one-game bounds, averaging over
the matching, and dividing by N therefore gives
                                             Kas
                         (P − I)Ms ≤ C1 s2 Ms −  E[Γ | R]
                                              N
                                             Kas
                                ≤ C1 s2 Ms −     Ls
                                             8N
                                             Ka s
                                ≤ C1 s2 Ms −      (Mstop − 1),
                                             16 B
where q/N = 1/B. This proves (3.1).

   The existence argument below follows the same drift and tightness steps as Cortez and
Tossounian [6, Theorem 3.1]. In their sequential model, every pair has a fixed sampling prob-
ability, and their drift estimate uses the pair with the largest and smallest rating errors. Here
the matching law depends on the current ratings. Lemma 2.2 controls the combined contribu-
tion of games crossing cuts in the actual rating order, yielding the drift estimate used below
for population-uniform moment bounds on the scale B.
   Set bmax = min{1/K, c1 /(2C1 )}, with c1 and C1 as in Lemma 3.1. For 0 < b0 ≤ bmax ,
write b = b0 /B and κ = c1 b0 /(2B 2 ).

   T HEOREM 3.2 (Existence and upper scale). For every K, β, δ > 0, the following hold.
   (i) An invariant probability law on H0 exists.
   (ii) For every invariant law π and every 0 < b0 ≤ bmax ,
                                  [︄    N
                                                         ]︄
                                     1 ∑︂
(3.2)                          Eπ          cosh(b0 Ri /B) ≤ 2.
                                     N i=1
  (iii) For every fixed p > 0 and every invariant law π,
                                     [︄    N
                                                    ]︄
                                        1 ∑︂
                                  Eπ          |Ri |p ≲p B p .
                                        N i=1
The implicit constant depends only on K, β, τ, p.

   P ROOF. We derive a geometric drift bound with fixed point 2. Its iterate controls the time-
averaged laws from a fixed initial state and gives an exponential moment bound for every
invariant law.
   Geometric drift at scale B. Fix 0 < b0 ≤ bmax . Since b0 ≤ 1/K, we have bK ≤ 1, so we
may apply Lemma 3.1 with s = b. The same restriction gives 0 < κ ≤ a/(32B 2 ) < 1. The
restriction b0 ≤ c1 /(2C1 ) gives C1 b2 ≤ κ. Using Mbtop ≥ Mb and c1 b/B = 2κ, we obtain
                      (P − I)Mb ≤ κMb − 2κ(Mb − 1) = −κMb + 2κ.
Hence
(3.3)                              PMb ≤ (1 − κ)Mb + 2κ.
Subtracting 2 and iterating yields, for every x ∈ H0 and every integer t ≥ 0,
(3.4)             P t Mb (x) ≤ 2 + (1 − κ)t (Mb (x) − 2) ≤ max{2, Mb (x)}.
In particular, Mb (0) = 1, so the expectation from zero is at most 2 at every time.
   Existence. Fix an initial state x, and let µt be the average of the laws at times 0, . . . , t −
1. By (3.4), the integrals of Mb against the Cesàro laws µt are uniformly bounded. Since

14                                           W. NOZAWA

Mb (y) ≥ N −1 cosh(b maxi |yi |) and Mb is continuous, its sublevel sets are compact in H0 .
Markov’s inequality therefore gives tightness.
   By Lemma 2.4(i), the matching probabilities are continuous in the rating state. Given a
matching, the outcome probabilities depend only on skills, and each fixed-outcome update
is continuous in the ratings. Since there are finitely many matchings and outcomes, Pf is
a finite sum of bounded continuous functions for every bounded continuous f . Thus P is
Feller. For such an f ,
                                             P t f (x) − f (x)
                          ∫︂
                             (Pf − f ) dµt =                   −→ 0.
                                                      t
Passing to a weakly convergent subsequence shows that its limit is invariant. This is the
Krylov–Bogolyubov argument.
  Exponential moments under any invariant law. Fix an invariant law π. To apply invari-
ance before establishing integrability of Mb , take H ≥ 2 and use Mb ∧ H. Invariance gives
Eπ [Mb ∧ H] = Eπ [P t (Mb ∧ H)]. By positivity of P t and (3.4),
                 P t (Mb ∧ H) ≤ H ∧ P t Mb ≤ H ∧ {2 + (1 − κ)t (Mb − 2)}.
The right-hand side is bounded by H and tends pointwise to 2. Bounded convergence gives
Eπ [Mb ∧ H] ≤ 2. Letting H → ∞ gives (3.2) by monotone convergence.
   Polynomial moments. The ratio |z|p / cosh(bmax z) is bounded on R. Evaluate this bound
at z = Ri /B, average over the players, and apply (3.2) with b0 = bmax .

   3.2. Uniqueness and time averages. We now study uniqueness of the invariant law and
convergence of time averages from every fixed initial state. To compare two starting states,
we run the chain from one state and replay its matches and outcomes from the other. When
Kβ ≤ 4, the Euclidean distance between the two rating vectors cannot increase under these
common updates, because the logistic forecast has maximal slope β/4.
   This is where rating-based matching matters. The same matching can have different proba-
bilities at the two rating vectors, and the replay uses matches drawn at the first chain’s ratings.
However, Lemma 2.4(i) controls the difference between the two matching laws, and we will
show that the distances between the two rating vectors are summable. Together, these prop-
erties allow us to transfer almost-sure properties of a genuine chain to the replay. We use this
construction together with the asymptotic coupling criterion of Hairer, Mattingly and Scheut-
zow [10, Corollary 2.2] to establish uniqueness, and then extend the convergence of ergodic
averages to arbitrary initial states.

   T HEOREM 3.3 (Uniqueness and Cesàro convergence). If 0 < Kβ ≤ 4, the invariant law
π on H0 is unique. For a chain X started from any fixed x ∈ H0 and every integer t ≥ 1, let
                                       t−1
                                     1 ∑︂
                               µ
                               ˆ︁t =      δXk ,       µt = Ex [ˆ︁
                                                               µt ]
                                     t
                                       k=0

denote its empirical and expected Cesàro laws, respectively, where δz denotes the point mass
at z.
   Almost surely, µ
                  ˆ︁t converges weakly to π, and
                                    ∫︂           ∫︂
                                          µt −→ f dπ
                                       f dˆ︁

for every continuous function f of polynomial growth. Both convergences also hold for µt .

                             VARIANCE SCALING OF ELO RATINGS                                  15

   We establish uniqueness by applying the following special case of the asymptotic coupling
criterion of Hairer, Mattingly and Scheutzow [10, Corollary 2.2].
Asymptotic coupling criterion (Hairer, Mattingly and Scheutzow). Consider a Markov
chain on a Polish metric space (E, d), and denote its path law starting from z ∈ E by Pz .
Suppose that for each x, y ∈ E there exists a joint law of two paths, depending measurably
on (x, y), with the following properties:
   (i) The marginal path laws are absolutely continuous with respect to Px and Py , respec-
tively.
   (ii) With positive probability, the distance between the states on the two paths at time t
tends to zero as t → ∞.
   Then the chain has at most one invariant probability measure.
   In our setting, the following lemma provides the two ingredients needed to apply this
criterion, together with estimates that will allow us to transfer time averages between starting
states.

   L EMMA 3.4 (Replay from another initial state). Assume 0 < Kβ ≤ 4, and let x, y ∈ H0 .
Let X be the chain started from x, with matching Mt and outcomes Wij,t in round t. Define
the replay Y by Y0 = y and
                                 (︁                        )︁
                Yi,t+1 = Yi,t + K Wij,t − pβ (Yi,t − Yj,t ) , j = Mt (i).
Write dt = ∥Xt − Yt ∥2 , and denote by Pz the path law of the chain started from z ∈ H0 .
Then:
  (i) Almost surely, dt+1 ≤ dt for every t ≥ 0. Moreover,
                                        [︄ ∞ ]︄
                                          ∑︂
                                      E      dt < ∞.
                                           t=0

  (ii) The path law of Y is absolutely continuous with respect to the path law Py .

  The proof is given in Appendix A.3.

   P ROOF OF T HEOREM 3.3. We first establish uniqueness using Lemma 3.4. We then
transfer the ergodic averages under the invariant law to chains started from arbitrary initial
states.
Step 1. Uniqueness.
    The centered state space H0 , equipped with the Euclidean metric, is Polish. For any x, y ∈
H0 , let X and Y be the trajectories constructed in Lemma 3.4.
    Since X is a genuine chain and Y satisfies Lemma 3.4(ii), their joint law satisfies condition
(i) of the criterion. Moreover, Lemma 3.4(i) gives
                            ∥Xt − Yt ∥2 −→ 0         almost surely,
so condition (ii) is also satisfied.
   The joint path law depends measurably on x and y. Indeed, the probabilities of finite
sequences of matchings and outcomes are continuous in the initial states, as are the corre-
sponding rating trajectories. Thus the probabilities of cylinder events are measurable.
   The asymptotic coupling criterion therefore gives uniqueness of the invariant law, whose
existence was established in Theorem 3.2.
Step 2. Transfer of time averages to arbitrary initial states.
   Take b0 = bmax and the corresponding b. Choose a countable uniformly dense subset of
C0 (H0 ), the continuous functions vanishing at infinity.

16                                         W. NOZAWA

  Since the unique invariant law π is ergodic and Mb is π-integrable by (3.2), apply
Birkhoff’s theorem to the chain started under π and condition on its initial state. For π-almost
every initial state y, along the chain R started from y, almost surely,
                                                     ∫︂
                                    1 ∑︂
                                          f (Rk ) −→ f dπ
                                    t
                                     k<t

simultaneously for all functions f in the dense set, and the averages of Mb (Rk ) converge to
a finite limit. Fix such a state y.
   Now fix any x ∈ H0 , and let X and Y be as in Lemma 3.4. By part (ii) of the lemma, the
same almost-sure properties hold along the replay Y . Since each function in the dense set is
uniformly continuous and dt → 0, the averages along X have the same limits.
   Moreover, dt ≤ d0 and cosh(u + v) ≤ e|v| cosh u give
                                   Mb (Xt ) ≤ ebd0 Mb (Yt ).
Consequently, almost surely,
                                  ∫︂
                 1 ∑︂
                       f (Xk ) −→ f dπ        for all f in the dense set,
                 t
                   k<t
(3.5)
                                     1 ∑︂
                                sup       Mb (Xk ) < ∞.
                                t≥1 t
                                           k<t

Step 3. Convergence of empirical and expected Cesàro laws.
   Work on the probability-one event in (3.5). Since Mb has compact sublevel sets and
                                        ∫︂
                                   sup Mb dˆ︁   µt < ∞,
                                     t≥1

the empirical laws µˆ︁t are tight. The limits of the bounded tests in (3.5) identify every weak
limit as π. Hence µ
                  ˆ︁t converges weakly to π.
   At fixed N , every continuous function f of polynomial growth satisfies |f | = o(Mb ) at
infinity.
∫︁        Using continuous cutoffs, the uniform bound on the empirical integrals of Mb , and
   Mb dπ ≤ 2, we obtain
                                     ∫︂             ∫︂
                                            µt −→ f dπ.
                                         f dˆ︁

The argument applies to every such function on the same probability-one event.
  Finally, f 2 ≤ Cf Mb for a constant Cf . Jensen’s inequality and (3.4) give
                              [︄(︃∫︂       )︃2 ]︄
                      sup Ex         f dˆ︁
                                        µt        ≤ Cf max{2, Mb (x)}.
                       t≥1

Uniform integrability therefore yields
                           ∫︂            [︃∫︂       ]︃ ∫︂
                              f dµt = Ex         µt −→ f dπ.
                                              f dˆ︁

Taking bounded continuous f also gives weak convergence of µt .

   4. Stationary scale and its formation. We now study how the scale of rating dispersion
depends on the mean batch size B. We derive population-uniform estimates of the variance
both at stationarity and at each time when all ratings start from zero. We then compare the
rating gaps between actual opponents with those between uniformly sampled players.

                             VARIANCE SCALING OF ELO RATINGS                                 17

   4.1. Width conditions and scale theorems. Theorem 3.2 gives an upper bound of order
  2
B for the stationary variance. The exponential drift estimate in Lemma 3.1 also yields an
upper bound of order min(t, B 2 ) from zero. We seek matching lower bounds in both cases,
using a common one-round drift estimate.
   Consider the change in half the sum of the squared ratings in a game between i and j.
Since ∆Rj = −∆Ri , the change is
                                  (Ri − Rj )∆Ri + (∆Ri )2 .
Conditional on the ratings and the matching, the squared-update term has expectation at least
K 2 a(1−a), while the mean transfer of points may reduce the potential. The latter depends on
actual rating differences, whereas the matching rule controls gaps between virtual locations.
By Lemma 2.1, the root mean square virtual displacement is δ, regardless of batch size. We
impose a width condition that leaves a positive margin after accounting for this displacement
cost, and use the geometry of the batches to control the remaining cost of gaps between paired
virtual locations.
   We give two explicit sufficient width tests. Write Lβ = β/4 and CL = Lβ (1 − KLβ +
K 2 L2β ).
                                              √︁
(D)                                   δ ≤ K a(1 − a),
                                             K
(N)                                  δ2 ≤         .
                                            16CL
The threshold in (D) is the smallest possible conditional standard deviation of a rating update
over the admissible skill range. Test (N) exploits the logistic form of the win probability and
has a threshold√independent of the skill bound τ . For fixed β, τ , the two thresholds on δ have
orders K and K as K ↓ 0.
   To treat the two tests within a common argument, we allow a skill-dependent linear cor-
rection to the quadratic rating potential. For ℓ ∈ {0, 1}, b∗ > 0, a rating difference x, and a
skill difference y, define
              Uℓ (x, y) = (x + ℓy)(pβ (x) − pβ (y))
(4.1)
                           − K{pβ (y)(1 − pβ (y)) + (pβ (x) − pβ (y))2 − b∗ }.
In a game between i and j, the conditional expected change in half the sum of (Ri + ℓθi )2
and (Rj + ℓθj )2 is
                               K[Kb∗ − Uℓ (Ri − Rj , θi − θj )].
The case ℓ = 0 gives the uncorrected quadratic potential. At equal ratings the conditional
mean square of one update is K 2 /4 for every skill difference, suggesting b∗ = 1/4. For
this choice, U0 (0, y) = 0, so a quadratic upper envelope would require a zero slope there.
Its slope (1/2 − pβ (y))(1 − 2KLβ ) is generally nonzero. With ℓ = 1, the correction gives
U1 (0, y) = −y(pβ (y) − 1/2) ≤ 0. The logistic structure then permits the bound U1 (x, y) ≤
CL x2 uniformly over skill differences.

Width condition. There exist ℓ ∈ {0, 1}, b∗ > 0, and a convex, nondecreasing function Ψ :
[0, ∞) → [0, ∞) satisfying
                   Ψ(0) = 0,       Uℓ (x, y) ≤ Ψ(|x|)    (x ∈ R, |y| ≤ 2τ ),
(W)
                                 gW = Kb∗ − EΨ(2T ) > 0,
where T is from Lemma 2.1. The choices and the positive margin gW are common over the
population family and independent of N, q, the skill array, and the state.

18                                        W. NOZAWA

   The first requirement in (W) bounds the expected one-game change in the corrected
quadratic potential, divided by K, from below by the fixed gain Kb∗ minus a penalty that
depends on the rating gap alone. The absolute difference between the actual and virtual gaps
is at most |Zi − Ri | + |Zj − Rj |. By convexity, the penalty at this sum is bounded by the
mean of Ψ(2|Zi − Ri |) and Ψ(2|Zj − Rj |). The second requirement ensures that the gain
exceeds the expected displacement penalty in this bound. The margin gW leaves room for the
cost of gaps between paired virtual locations.

Sufficient tests and slope bound. The following slope bound holds for all x ∈ R, |y| ≤ 2τ ,
ℓ ∈ {0, 1}, and b∗ > 0:
                                                1                     β
(S)               |∂x Uℓ (x, y)| ≤ CU := 1 − a +  + (2τ + 2K(1 − a)) .
                                                e                     4
Test (D) implies (W) with ℓ = 0, b∗ = a(1 − a). Test (N) implies (W) with ℓ = 1, b∗ = 1/4.
Both include equality.

  The proof, including the construction of the envelopes Ψ, is given in Appendix A.1. The
next two theorems use (W) only for the lower bounds. All comparisons use the uniformity
convention in Section 2.4.

   T HEOREM 4.1 (Stationary scale). For every positive δ, every invariant law π, and every
fixed p > 0,
                                   [︄    N
                                                   ]︄
                                      1 ∑︂
                               Eπ                p
                                            |Ri | ≲p B p .
                                      N i=1

In particular, VN ≲ B 2 . If (W) holds (in particular, whenever either (D) or (N) holds), the
moment bounds hold with ≍p in place of ≲p , and
(4.2)                            VN ≍ B 2 ≍ (1 − ρrank )−1 .

   T HEOREM 4.2 (Formation of the scale from zero). Start from Ri,0 = 0 for every i. For
every positive δ and fixed p > 0, the following bounds hold uniformly over integers t ≥ 1:
                              [︄    N
                                                ]︄
                                 1 ∑︂                   √
                             E          |Ri,t |p ≲p min( t, B)p .
                                 N i=1

In particular, VN (t) ≲ min(t, B 2 ). If (W) holds (in particular, under either (D) or (N)), the
moment bounds hold with ≍p in place of ≲p , and
(4.3)                                VN (t) ≍ min(t, B 2 ).

   Both theorems hold with or without uniqueness of the invariant law. Under the width
condition, as B grows, the virtual rank correlation approaches one and the stationary variance
is of order B 2 , even though skills stay bounded. The zero-start variance has order t up to
B 2 and order B 2 thereafter. Thus B 2 is the time scale for the formation of dispersion; the
estimate concerns the order of the variance at each time. A single one-round lower bound
yields both theorems.

                             VARIANCE SCALING OF ELO RATINGS                                  19

   4.2. A common lower drift. For a matched pair i, j, define the normalized conditional
second moment of an update
                                                      pij − pij )2
                              Qij = pij (1 − pij ) + (ˆ︁
(4.4)
                                   = K −2 E[(∆Ri )2 | R, M, i, j],
where the conditioning fixes a matched pair before the outcomes. The bounds a(1 − a) ≤
Qij ≤ 1 − a follow from the variance term and from
                             Qij = pij (1 − pˆ︁ij )2 + (1 − pij )ˆ︁
                                                                 p2ij .
Indeed the right side, as a convex function of the forecast in [0, 1], is bounded by max(pij , 1−
pij ) ≤ 1 − a. The same two bounds hold for any forecast in [0, 1] and any win probability in
[a, 1 − a].
   The sum of paired virtual gaps in a batch is bounded by the range of its virtual locations,
which need not be uniformly bounded. To control this cost, for h ≥ K we clip the derivative
of the quadratic potential to the window [−h, h]:
                                                                ∫︂ x
                    fh (x) = (−h) ∨ (x ∧ h),         Hh (x) =        fh (u) du.
                                                                   0
The intervals between paired clipped virtual locations have total length at most 2h per batch.
The quadratic gain is retained for games whose ratings and updates stay in the window, while
games near or beyond its boundary require a separate estimate. Define
                                       N
                                   1 ∑︂
                        Wh (R) =         [Hh (Ri ) + ℓθi fh (Ri )] + τ h,
                                   N i=1
                                       N
                                   1 ∑︂
                        mh (R) =         1{|Ri |>h−K} ,
                                   N i=1
where ℓ is from (W). The constant τ h makes the potential nonnegative, and mh (R) is the
fraction of players near or beyond the boundary of the window.

  L EMMA 4.3 (Uniform lower drift).        Assume (W). For every state and h ≥ K,
                                       KgW                       h
                    (P − I)Wh (R) ≥          − KC∂ mh (R) − 2KCU
                                          2                      B
(4.5)
                                                          h
                                     ≥ c0 − C0 mh (R) − C0 ,
                                                          B
where CU is from (S) and
                                     1
        C∂ = 3K(1 − a) + 4ℓτ +         ,      c0 = KgW /2,        C0 = K max(C∂ , 2CU ).
                                    eβ

  The three terms represent the gain remaining after accounting for virtual displacement, the
boundary cost, and the cost of the gaps between paired virtual locations.

   P ROOF. Fix R, the virtual locations Z from Section 2.2, and the matching M before
drawing outcomes. Orient each game {i, j} so that Ri ≥ Rj and let ∆ij be the conditional
expected change in the two players’ summands of N Wh , divided by K. We have
                                             ⎡              ⃓ ⎤
                                                            ⃓
                                          K ⎣     ∑︂        ⃓
                        (P − I)Wh (R) = E              ∆ij ⃓⃓ R⎦ .
                                          N
                                               {i,j}∈M      ⃓

20                                        W. NOZAWA

Call a game interior if both ratings have absolute value at most h − K, and a boundary game
otherwise. We first obtain a common bound for these two types of games, then control the
displacement and sum over all games.
Step 1. Interior games.
   Both ratings stay in [−h, h] after the update, where Hh (x) = x2 /2 and fh (x) = x. Since
∆Rj = −∆Ri , the change in the two summands is
                             [Ri − Rj + ℓ(θi − θj )]∆Ri + (∆Ri )2 .
By (4.4),
                        ∆ij = KQij − [Ri − Rj + ℓ(θi − θj )](ˆ︁
                                                             pij − pij )
                            = Kb∗ − Uℓ (Ri − Rj , θi − θj ).

Step 2. Boundary games.
   Write r = fh (Ri )−fh (Rj ) ≥ 0 for the clipped rating gap in the game under consideration.
Convexity of Hh bounds the change in the two Hh terms below by r∆Ri . Since fh is 1-
Lipschitz, the change in the sum of the two skill terms is bounded below by −2ℓτ K. It
follows that
                         ∆ij ≥ r(pij − pˆ︁ij ) − 2ℓτ ≥ −(1 − a)r − 2ℓτ.
   To apply the same displacement estimate to interior and boundary games, we compare the
boundary penalty (1 − a)r + 2ℓτ with Uℓ (r, −2τ ). At the comparison skill difference −2τ ,
the win probability equals a, yielding the linear term (1 − a)r. For every r ≥ 0,
              Uℓ (r, −2τ ) ≥ (1 − a)r + Kb∗ − {1/(eβ) + (2ℓτ + K)(1 − a)}
(4.6)
                            ≥ (1 − a)r + Kb∗ − C∂ + 2ℓτ.
Indeed pβ (−2τ ) = a, r(1 − pβ (r)) ≤ 1/(eβ), and the normalized second moment in (4.1) is
at most 1 − a.
   Combining (4.6) with Step 1, for every game with clipped rating gap r = fh (Ri )−fh (Rj ),
                     ∆ij ≥ Kb∗ − Uℓ (r, y) − C∂ 1{max(|Ri |,|Rj |)>h−K} ,
where y = θi − θj for an interior game and y = −2τ for a boundary game. In both cases
|y| ≤ 2τ . The comparison value for a boundary game is used only in this bound.
Step 3. From rating gaps to virtual gaps.
   Put Ti = |Zi − Ri | and ζ = fh (Zi ) − fh (Zj ) for the signed clipped virtual gap. The Lips-
chitz property gives |r − ζ| ≤ Ti + Tj . Using (S), then (W), monotonicity and convexity,
                           Uℓ (r, y) ≤ Uℓ (r − ζ, y) + CU |ζ|
                                    ≤ Ψ(Ti + Tj ) + CU |ζ|
                                    ≤ 12 [Ψ(2Ti ) + Ψ(2Tj )] + CU |ζ|.

Step 4. Summation over games.
   There are N/2 games, each displacement occurs once, and at most N mh (R) games are
boundary games. Within a batch, the intervals between the paired ordered values of fh (Zi )
have disjoint interiors in [−h, h]. Their total length over all batches is at most 2qh. Thus
                                           N
                ∑︂              N       1 ∑︂
                        ∆ij ≥     Kb∗ −       Ψ(2Ti ) − 2CU qh − C∂ N mh (R).
                                2       2 i=1
              {i,j}∈M

                              VARIANCE SCALING OF ELO RATINGS                              21

By Lemma 2.1, each displacement given R has the law of T . Taking the expectation given R
and multiplying by K/N yields
                                       KgW       h
                   (P − I)Wh (R) ≥         − 2KCU − KC∂ mh (R),
                                        2        B
which proves (4.5).


From the lower drift to the scale bounds.
   In stationarity the mean drift vanishes. For sufficiently large B, choosing h as a small
multiple of B therefore forces the expected mass outside the interior window to be bounded
                                       √ inequality bounds the expected growth of Wh over
below. From zero ratings, the same drift
t rounds. With h proportional to min( t, B), we obtain a lower bound on the first absolute
moment and use the upper scale bound to control all positive moments from below. In both
proofs let i be a uniform label independent of the state. Its absolute rating moments are the
expected population moments.
   Two observations apply to both proofs. First, the potential satisfies
                              N                         N
                           1 ∑︂                      h ∑︂
(4.7)                 0≤         Hh (Ri ) ≤ Wh (R) ≤       |Ri | + 2τ h.
                           N i=1                     N i=1

Indeed Hh ≥ 0, Hh (x) ≤ h|x| and |ℓθi fh (Ri )| ≤ τ h. Also Hh (x) ≥ h2 /8 for |x| ≥ h/2, by
its quadratic form on the window and monotonicity in |x|.
    Second, conditional on any state and matching, a player’s two possible post-update ratings
differ by exactly K. At least one has absolute value at least K/2, and each outcome has
conditional probability at least a. Consequently
(4.8)                           P(|Ri,t | ≥ K/2) ≥ a,   t ≥ 1,
for any initial distribution. The bound also holds for a stationary rating Ri by invariance.
This deals with bounded values of the target scale, for which the window argument need not
provide a positive estimate.

  P ROOF OF T HEOREM 4.1. Fix any invariant law π. Theorem 3.2 gives the moment upper
bounds without (W) and, by (4.7), makes each Wh integrable.
  Assume (W). By invariance,
                                     Eπ [(P − I)Wh ] = 0.
Taking the expectation in (4.5) bounds the mass outside the inner window.
                                                     c0  h
                  P(|Ri | > h − K) = Eπ mh (R) ≥        − ,         h ≥ K.
                                                     C0 B
Set α = c0 /(2C0 ). If αB ≥ 3K/2, take h = αB. Then h − K ≥ h/3, so P(|Ri | > αB/3) ≥
α. Otherwise αB/3 < K/2, and (4.8) gives P(|Ri | > αB/3) ≥ a from the last update alone.
Thus for every p > 0,
                                E|Ri |p ≥ (αB/3)p min{a, α}.
At p = 2, we have VN = ERi2 , and Proposition 2.3 gives (4.2).

22                                        W. NOZAWA

   P ROOF OF T HEOREM 4.2. Upper bounds. Take t ≥√1 and b0 = bmax . A single exponen-
tial moment at the desired scale suffices. At s = b0 / t we have sK ≤ 1. Dropping the
nonpositive term in (3.1) and iterating from Ms (R0 ) = 1 gives EMs (Rt ) ≤ (1 + C1 s2 )t ≤
     2
eC1 b0 < 2, since C1 b20 ≤ c1 b0 /2 ≤ a/32. At s = b0 /B, (3.4) gives the bound 2 at every time.
Taking the larger exponent yields
                                          (︃            )︃
                                               b0 Ri,t
                                    E cosh        √        ≤ 2.
                                             min( t, B)
This gives all the upper bounds without (W), since |x|p / cosh(b0 x) is bounded for every
p > 0.                                           √
  Lower bounds. Assume (W). Keep h = α min( t, B) fixed throughout the first t rounds,
with α > 0 as in the stationary proof. Then C0 h/B ≤ c0 /2 and h2 ≤ α2 t.
  First suppose h ≥ 2K and h2 ≥ 8C0 .
Step 1. Growth of the potential.
   Each player counted by mh contributes at least h2 /8 to the sum of the Hh ’s, since h −
K ≥ h/2. Thus mh ≤ 8Wh /h2 by (4.7). Set wk = EWh (Rk ) for 0 ≤ k ≤ t. For 0 ≤ k < t,
Lemma 4.3 gives
                       wk+1 ≥ (1 − 8C0 /h2 )wk + c0 /2,         w0 = τ h.
In this lower bound each round adds c0 /2 and retains a nonnegative fraction 1 − 8C0 /h2 of
the previous value. Iteration and t/h2 ≥ 1/α2 give
            wt      c0                             c0               2

              2
                ≥        {1 − (1 − 8C0 /h2 )t } ≥      (1 − e−8C0 /α ) =: c2 > 0.
            h     16C0                            16C0
Step 2. From the potential to the first moment.
  The last update gives E|Ri,t | ≥ aK/2 by (4.8). Hence (4.7) yields c2 h ≤ E|Ri,t | + 2τ ≲
E|Ri,t |. If either size restriction fails, h is bounded and the last update alone gives the same
comparison h ≲ E|Ri,t |.
Step 3. From the first moment to all positive moments.
   In both cases, by Paley–Zygmund and the second-moment upper bound,
                                                  )︁ (E|Ri,t |)2
                           P |Ri,t | ≥ 12 E|Ri,t | ≥
                            (︁
                                                                 ≳ 1.
                                                      4VN (t)
                            √
On this event |Ri,t | ≳ min( t, B), which gives the lower bound for every p > 0, including
0 < p < 1. Taking p = 2 proves (4.3).

   4.3. Actual and uniformly sampled opponents. The population spread need not be typical
of the games actually played. We compare the mean absolute rating gap on played games with
that for uniformly sampled distinct players, in stationarity and from zero. Two stationary
identities will also explain the prediction results in Section 5. Only the first is needed here to
control absolute opponent gaps.

   L EMMA 4.4 (Stationary balances).      Under every invariant law and for every fixed label
vector f = (fi )N
                i=1 ,

(4.9)                      EM [(Ri − Rj )(ˆ︁
                                          pij − pij )] = KEM Qij ,
(4.10)                       EM [(fi − fj )(ˆ︁
                                            pij − pij )] = 0.

                             VARIANCE SCALING OF ELO RATINGS                                  23

   P ROOF. We obtain both ∑︁  balances from the squared distance to a fixed vector. For fixed f ,
                            1
half the squared distance 2 k (Rk − fk )2 is integrable by Theorem 3.2, so its mean change
in stationarity is zero. Since ∆Rj = −∆Ri , each game contributes
                           [(Ri − Rj ) − (fi − fj )]∆Ri + (∆Ri )2
to the change. This is symmetric in the two endpoints, so 2/N times the sum over games
is the mean over oriented games. Condition first on R, M and the selected game. Using
E[∆Ri | R, M, i, j] = K(pij − pˆ︁ij ) and (4.4), then averaging and dividing by K, gives
                      [︁{︁                        }︁            ]︁
                  EM (Ri − Rj ) − (fi − fj ) (ˆ︁     pij − pij ) = KEM Qij .
The case f = 0 gives (4.9). Subtracting the general identity from this case gives (4.10). Both
balances concern the actual opponent j = M (i).

  Define AM = EM |Ri − Rj | and AU = EU |Ri − Rj |. At a finite time t, write AM (t) =
E|Ri,t − Rj,t | for a fresh game sampled from the state after t rounds and AU (t) for the
expectation of the same absolute difference with a uniform pair of distinct labels at that state.
Both expectations include the randomness in the state. In each ratio we take expectations
before dividing.

  P ROPOSITION 4.5 (Relative opponent gaps). Fix δ > 0.
  (i) For every invariant law, the actual-opponent mean gap satisfies
                                          K(1 − a) + 1/(eβ)
                               Ka ≤ AM ≤                    .
                                                    a
  (ii) From zero ratings, AM (t) ≍ 1 uniformly √
                                               in t ≥ 1.
  (iii) Under (W), AU ≍ B and AU (t) ≍ min( t, B) from zero for t ≥ 1. Hence
                               AM
(4.11)                            ≍ B −1 ,       VN ≍ (AU /AM )2 ,
                               AU
                           AM (t)       1
(4.12)                            ≍     √                (t ≥ 1),
                           AU (t)   min( t, B)
with the last comparison for zero initial ratings.

   P ROOF. The first balance controls stationary gaps. For a fresh game we hide one past
outcome to get a lower bound. From zero, the ranges of the virtual locations within batches
give an upper bound.
   Stationary games. For each game,
                                1
               a|Ri − Rj | −      ≤ (Ri − Rj )(ˆ︁
                                               pij − pij ) ≤ (1 − a)|Ri − Rj |.
                               eβ
Indeed, orient the game so Ri ≥ Rj . Then a − e−β(Ri −Rj ) ≤ pˆ︁ij − pij ≤ 1 − a and xe−βx ≤
1/(eβ) for x ≥ 0. Under any invariant law the middle term averages to KEM Qij by (4.9).
Using a(1 − a) ≤ Qij ≤ 1 − a gives both stated bounds.
   A fresh game after t ≥ 1 rounds. For the lower bound, choose a uniform label i indepen-
dently. Reveal the history through the matching in round t − 1 and all outcomes in that round
except the game between i and its opponent k. Given this information both outcomes have
probability at least a. Let R+ and R− be the two possible rating vectors after that round.
They differ only at i and k, by K in opposite directions.
   Use the same fresh batch allocation, Poisson boundaries, and uniform fractions in the two
cases, independently of the hidden outcome. With probability at least e−2K/δ , the boundaries

24                                        W. NOZAWA

miss both intervals between the alternative ratings, whose union has length at most 2K. On
this event all virtual locations coincide in the two constructions, so i has the same opponent
j. The absolute difference between the two signed gaps is K, or 2K if j = k. Conditional
also on the fresh draws, the expected absolute gap on this event is therefore at least
                              a |Ri+ − Rj+ | + |Ri− − Rj− | ≥ aK.
                               (︁                          )︁

Averaging gives AM (t) ≥ aKe−2K/δ for any initial law.
   For the upper bound, consider a batch with label set I and virtual locations as in Sec-
tion 2.2. The paired intervals in virtual order have disjoint interiors, so their total length is
at most the virtual range. The virtual range is at most the raw range plus the sum of the dis-
placements over the batch. The triangle inequality for the game gaps adds at most this same
sum again. Hence
                   ∑︂                                          ∑︂
                         |Ri − Rj | ≤ max Rk − min Rk + 2          |Zk − Rk |.
                                        k∈I        k∈I
                 {i,j}∈M                                       k∈I
                 {i,j}⊂I

Choose distinct labels at the raw extremes of each batch, even at ties. Write |Rt |[1] ≥ · · · ≥
|Rt |[N ] for the ordered absolute ratings. The sum of all raw ranges is bounded by the sum
of the 2q largest absolute ratings, at most twice the sum of the q largest. By Lemma 2.1,
each mean absolute displacement given the state is 2δ/3. Averaging over the N/2 games and
taking expectations therefore gives
                                          q
                                       4 ∑︂            8δ
                               AM (t) ≤ E    |Rt |[i] + .
                                       N i=1           3
Lemma A.1 in Appendix A.2 and qB = N bound this uniformly from zero.
  Uniform pairs. In any centered state,
                        ⃓              ⃓
                        ⃓              ⃓
                        ⃓∑︂            ⃓ ∑︂                ∑︂
             N |Ri | = ⃓⃓ (Ri − Rj )⃓⃓ ≤      |Ri − Rj | ≤      (|Ri | + |Rj |).
                        ⃓ j̸=i         ⃓ j̸=i              j̸=i

Sum over i and divide by N (N − 1). The uniform mean gap is at least N/(N − 1) times
the mean absolute rating and at most twice that mean. Thus under (W), taking expectations
                                                                                  √
and applying Theorems 4.1 and 4.2 at order one gives AU ≍ B and AU (t) ≍ min( t, B)
from zero for t ≥ 1. Together with the actual-game bounds and VN ≍ B 2 from (4.2), these
estimates give (4.11) and (4.12).

   Proposition 4.5 concerns first absolute moments. For the information results in Section 5.1,
we also record a variance floor and the second-moment identity for actual opponents. By
conditioning on the pre-update state, matching and uniform label in one stationary round, the
law of total variance gives VN ≥ K 2 EM [pij (1 − pij )] ≥ K 2 a(1 − a) > 0. For the stationary
actual-opponent rating correlation ηR = CorrM (Ri , Rj ), equal endpoint marginals give
(4.13)                         EM (Ri − Rj )2 = 2VN (1 − ηR ).

   5. Implications for rating and prediction. Section 4 shows that the mean absolute rat-
ing gap on played games is of order one for every δ > 0. Under (W), the population rating
standard deviation is of order B. We examine what this separation implies for information
about skill differences and the overall skill scale, for forecasts on played games and uniform
pairs, and for rating accuracy in the original units. The analysis applies to any invariant law.
The population lower bounds in Section 5.3 use (W).

                             VARIANCE SCALING OF ELO RATINGS                                     25

   5.1. Information on played games and rating dispersion. The variance pij (1 − pij ) plays
two roles. It determines the Fisher information β 2 pij (1 − pij ) in a game’s outcome about the
opponents’ skill difference, and it determines the variance 4K 2 pij (1 − pij ) of the noise that
the outcome adds to their rating gap. Both are largest for an evenly matched game.
   Given the observed past and the initial ratings, the current ratings are determined and the
matching uses fresh randomness. The matching factors in this conditional sequential likeli-
hood are independent of the skill parameter, and the information contributed by a round is
obtained from its outcome likelihood with the matching fixed. We average this information
over the stationary matching law, treating the initial ratings as given.
   For a game between i and j, the score in the skill vector is β(Wij − pij )(ei − ej ), where ei
is the i-th coordinate vector. Conditional independence across games gives the mean Fisher
information matrix for a round,
                               ∑︂
                      I =E            β 2 pij (1 − pij )(ei − ej )(ei − ej )⊤ .
                             {i,j}∈M

Since ∥ei − ej ∥2 = 2, the trace is at most N β 2 /4. Dividing by this maximum gives the
normalized mean information per game about the skill difference of its opponents:
                        4 tr I
(5.1)              F=          = 4EM [pij (1 − pij )] = 1 − EM (2pij − 1)2 .
                        N β2
Thus 4a(1 − a) ≤ F ≤ 1, with equality at the upper end when almost surely all played games
are balanced.
   Write Vθ = N −1 i θi2 . For Vθ > 0, the information in the unit direction of the centered
                  ∑︁
skill vector is
                             θ⊤ Iθ   β2
(5.2)                   S=         =     EM [pij (1 − pij )(θi − θj )2 ].
                             N Vθ    2Vθ
A common multiplier of all skills changes the scale of their differences. The information per
round about this multiplier at the true skill vector is N Vθ S.

  P ROPOSITION 5.1 (Information and rating dispersion).             (i) If Vθ > 0, then
                                                               (︃              )︃2
                                                                        βτ
(5.3)              cτ (1 − F ) ≤ 2Vθ S ≤ 1 − F,         cτ =                       .
                                                                    sinh(βτ )
The same comparison holds for averages over any fixed sequence of complete matchings.
   (ii) For every invariant law and every admissible skill vector, including identical skills,
                 2VN (1 − ηR ) = K 2 F + EM {Ri − Rj − 2K(ˆ︁     pij − pij )}2
                                             [︁                                ]︁
(5.4)
                               ≥ K 2 F.

   P ROOF. (i) On [0, βτ ], convexity places sinh x between its tangent at zero and its chord,
                      √
so x ≤ sinh x ≤ x/ cτ . For x = β|θi − θj |/2, the logistic formula gives (2pij − 1)2 =
4pij (1 − pij ) sinh2 x. Hence
                  cτ (2pij − 1)2 ≤ β 2 (θi − θj )2 pij (1 − pij ) ≤ (2pij − 1)2 .
The squared imbalance (2pij − 1)2 averages to 1 − F . Thus (5.1)–(5.2) give (5.3) for Vθ > 0,
also on averaging over any fixed sequence of complete matchings.

26                                            W. NOZAWA

   (ii) Take a stationary game and keep the same two players after the update, denoting
their new ratings by Ri′ , Rj′ . Conditional on R, M and all outcomes in the round, i is uni-
form by construction and j = M (i) is uniform since M permutes the labels. By stationarity,
EM [(Ri′ )2 ] = EM [(Rj′ )2 ] = VN . The sum of their ratings is conserved, so
              EM [(Ri′ − Rj′ )2 ] = 4VN − EM [(Ri + Rj )2 ] = EM [(Ri − Rj )2 ].
By (2.2), the updated gap is
                  Ri′ − Rj′ = Ri − Rj − 2K(ˆ︁
                                           pij − pij ) + 2K(Wij − pij ).
Given R, M, i, j, the last term has mean zero and variance 4K 2 pij (1 − pij ). Squaring and
averaging thus gives (5.4) by (5.1) and (4.13). The variance floor VN ≥ K 2 a(1 − a) > 0 in
Section 4.3 ensures that ηR is defined even for identical skills.

   Games between similar skills can be highly informative about the difference between their
two opponents while contributing little information about the scale of all skills. In particular,
(5.3) gives S → 0 when F → 1 along families with skill variance bounded away from zero.
The increase in F reported in Section 6 is empirical, and the limit F → 1 as B → ∞ remains
open for general nonconstant skills. The corresponding information for a full round depends
also on the population size through the factor N Vθ .
   The same balanced games inject more noise into the rating gap. Equation (5.4) gives
                                 K 2F                        K 2F
                       VN ≥               ,       1 − ηR ≥        ≳ B −2 .
                               2(1 − ηR )                    2VN
The second bound uses Theorem 3.2 and F ≥ 4a(1 − a). By Proposition 2.3 it gives 1 − ηR ≳
1 − ρrank . This comparison is one-sided, and a bound of order one on the mean squared rating
gap between actual opponents remains open. The first inequality quantifies the dispersion
required to sustain a high actual-opponent correlation.
   Local response to a scale error. Hold the matching law defining I fixed. For a realized
matching M , write LM for the conditional log likelihood of the round’s outcomes as a func-
tion of the candidate skills. The Elo increment is (K/β)∇LM (R). At R = (1 + λ)θ, a first-
order expansion at λ = 0 gives
                        θ⊤ E[∆R]    KS
                                 =−    λ + O(λ2 )               (Vθ > 0).
                          N Vθ       β
Indeed, the expected score vanishes at θ, and its derivative in the direction θ, averaged
over matchings, is −Iθ. At λ = 0, the projected increment θ⊤ ∆R/(N Vθ ) has variance
K 2 S/(β 2 N Vθ ) by the score covariance identity. Thus S determines the local mean correc-
tion and update noise in the skill direction for this fixed matching law.

   5.2. Loss, identification and calibration on played games. For Bernoulli probabilities
u, v ∈ (0, 1), let
                                                 u               1−u
                          DKL (u∥v) = u log        + (1 − u) log     .
                                                 v               1−v
Natural logarithms are used throughout. The mean excess log loss of Elo on played games is
RM = EM DKL (pij ∥ˆ︁  pij ). A separate question is what skills the collection of Elo forecasts
identifies. To answer it, we fit a Bradley–Terry model to those forecasts using the stationary
fitting objective EM DKL (ˆ︁pij ∥pβ (ϑi − ϑj )).

                             VARIANCE SCALING OF ELO RATINGS                                  27

   P ROPOSITION 5.2 (Loss and identification on played games).          For every invariant law,
the following hold.
   (i) The mean excess log loss satisfies
                              βKa(1 − a)
(5.5)                                        ≤ RM ≤ βK(1 − a).
                           1 + 1/[2a(1 − a)]
  (ii) For every fixed candidate skill vector ϑ ∈ RN ,
                        pij ∥pβ (ϑi − ϑj )) = EM DKL (ˆ︁
                EM DKL (ˆ︁                            pij ∥pij )
(5.6)
                                                + EM DKL (pij ∥pβ (ϑi − ϑj )).
The stationary fitting objective is uniquely minimized by θ over centered candidate vectors.
  (iii) The sum of the two mean divergences satisfies
                 RM + EM DKL (ˆ︁
                              pij ∥pij ) = βKEM Qij
(5.7)
                                              {︃                      }︃
                                                 F                  2
                                         = βK            pij − pij ) .
                                                   + EM (ˆ︁
                                                 4

  P ROOF. The identities follow by comparing a proposed gap x with the true skill gap. The
change in expected log loss is affine in the win probability u. Indeed, in DKL (u∥pβ (x)) −
DKL (u∥pij ) the entropy cancels, leaving slope β(θi − θj − x). Comparing its values at pij
and pˆ︁ij gives
                          pij ∥pβ (x)) − DKL (ˆ︁
                     DKL (ˆ︁                  pij ∥pij )
                        = DKL (pij ∥pβ (x)) + β(ˆ︁
                                                pij − pij )(θi − θj − x).
For 0 < u < 1 and z ∈ R, the expected log loss gives
                    DKL (u∥pβ (z)) ≤ log(1 + eβz ) − βuz ≤ log 2 + β|z|.
Apply this with z = x or z = θi − θj . Theorem 3.2 gives finite first moments, so all terms in
both applications below are integrable.
   A fixed candidate. Set x = ϑi − ϑj . The last term averages to zero by (4.10) with f = θ − ϑ,
proving (5.6). The excess over the value at θ is thus an average of nonnegative divergences.
Every distinct pair has positive stationary probability by Lemma 2.4(ii). Thus zero excess
requires all candidate probabilities to equal the true ones. Since pβ is strictly increasing, all
pair differences agree. Centering removes the common additive constant.
   Current ratings. Set x = Ri − Rj . Now the first divergence vanishes and the last term
averages to −βKEM Qij by (4.9) and (4.10) with f = θ. This proves the first equality in
(5.7). The second follows from (4.4) and (5.1). For u, v ∈ (0, 1),
                                                           (u − v)2
                             2(u − v)2 ≤ DKL (u∥v) ≤                .
                                                           v(1 − v)
The lower bound follows by Taylor expansion in u at the minimum v, since the second
derivative is 1/[u(1 − u)] ≥ 4. The upper bound follows by applying log t ≤ t − 1 to both
logs. Using the lower bound for the forward divergence and the upper bound for the reverse
gives EM DKL (ˆ︁pij ∥pij ) ≤ RM /[2a(1 − a)]. Now (5.7) and a(1 − a) ≤ Qij ≤ 1 − a give
(5.5).

   The bounds in (5.5) are proportional to βK, with constants depending on a. The outcome
variance contributes βKF/4 to the sum of the two divergences in (5.7). Using this contribu-
tion and the comparison of the divergences in the proof gives RM ≥ βKF/{4(1 + 1/[2a(1 −
a)])}, at least as large as the lower bound in (5.5) since F ≥ 4a(1 − a). Despite this positive
excess loss, (5.6) identifies the true skills through the stationary fitting objective.

28                                        W. NOZAWA

  C OROLLARY 5.3 (Calibration on played games). For every invariant law, the mean fore-
cast for each player agrees with that player’s mean win probability:
                             pij − pij | i = k] = 0
                         EM [ˆ︁                          (1 ≤ k ≤ N ).
For the higher-rated player, the mean forecast error weighted by the absolute rating gap is
positive. More precisely,
                 EM [(Ri − Rj )(ˆ︁
                                pij − pij )] = KEM Qij ≥ Ka(1 − a) > 0.
Consequently calibration conditional on the rating gap fails.

   P ROOF. Use (4.10) with f the indicator of label k. Reversing the orientation of the game
in the term with fj gives 2EM [ˆ︁pij − pij | i = k]/N = 0. The positive expectation follows
from (4.9) and Qij ≥ a(1 − a). Orienting each game toward the higher-rated player leaves
the product unchanged and makes the rating gap nonnegative. If the mean forecast error were
zero conditional on Ri − Rj , the product would have mean zero.

   Per-player mean calibration and identification come from the same stationary balance
(4.10) for fixed label vectors. The quadratic balance (4.9) records the aggregate gap-weighted
overstatement that offsets the positive second moment of the updates. These two checks on
calibration therefore address different aspects of the same forecasts.

   5.3. Uniform-pair prediction and accuracy of raw ratings. Sample a uniform pair of
distinct labels at the same stationary rating state, independently of the matching, as in Sec-
tion 4.3. Write RU = EU DKL (pij ∥ˆ︁   pij ). To assess the ratings themselves, compare them with
skills in their original units and after a common change of scale.

   P ROPOSITION 5.4 (Uniform-pair loss and rating error).       For every invariant law the fol-
lowing hold.
  (i) The mean excess log loss on uniform pairs satisfies
(5.8)                   aβAU − log 2 ≤ RU ≤ log 2 + (1 − a)βAU .
In particular RU ≲ B for every δ > 0. Under (W), RU ≍ B for all admissible B ≥ B0 , with
B0 depending only on the parameters and the common width-condition data.
   (ii) When Vθ > 0, let
                                      Eπ [N −1 i Ri θi ]
                                              ∑︁
                                 γ=        √             .
                                             VN Vθ
This is the Pearson correlation of the rating and skill of a uniformly sampled player under
the invariant law. Then
                       [︄                  ]︄
                          1 ∑︂                 √︁        √︁                √︁
(5.9)               Eπ         (Ri − θi )2 = ( VN − Vθ )2 + 2(1 − γ) VN Vθ ,
                          N i
                      [︄                   ]︄
                         1 ∑︂
(5.10)         min Eπ         (cRi − θi ) = Vθ (1 − γ 2 ),
                                         2
               c∈R       N i

where c is one fixed constant for the invariant law. For identical skills the raw error is VN .
For every skill vector, under (W) the raw error is VN (1 + O(B −1 )) as B → ∞.

                             VARIANCE SCALING OF ELO RATINGS                                    29

  P ROOF. (i) Orient the uniform pair with Ri ≥ Rj , which leaves the divergence unchanged.
The expected log loss is then
  log(1 + eβ(Ri −Rj ) ) − βpij (Ri − Rj ) = β(1 − pij )(Ri − Rj ) + log(1 + e−β(Ri −Rj ) ).
The coefficient 1 − pij lies in [a, 1 − a]. Both the last logarithm and the true Bernoulli
                                                                                       √ entropy
lie in [0, log 2]. Subtracting the entropy and averaging gives (5.8). Since AU ≤ 2 VN ≲ B
by Theorem 3.2, the upper bound holds for every positive band width. Under (W), Propo-
sition 4.5 gives AU ≳ B. The linear term in the lower bound then dominates log 2 for all
sufficiently large admissible B.
                                  √ substitute the definition of γ. For the second identity, mini-
    (ii) Expand the first square and
mize the quadratic c2 VN −  √︁2cγ   VN Vθ + Vθ . The variance floor in Section 4.3 gives VN > 0,
so the minimizer is c = γ Vθ /VN . When Vθ = √       0, centering gives θ = 0. The absolute devi-
ation of the raw error from VN is at most Vθ + 2 VN Vθ . Since Vθ ≤ τ 2 , Theorem 4.1 under
(W) gives the stated relative error.

   Together with Proposition 5.2, this shows why the choice of comparison pairs matters for
evaluating Elo. Under (W), the mean rating gap between uniformly sampled players and their
mean excess log loss are both of order B for large B. On played games the loss stays of order
one. The same growth of the rating scale explains how raw rating error can grow even when
ratings are highly correlated with skills. Equation (5.10) quantifies the improvement available
from a single rescaling chosen with knowledge of the true skills and the invariant law. For
forecast evaluation the intended pair distribution is part of the specification, just as the rating
units are part of a comparison of numerical skill accuracy. Section 6 examines how these
quantities vary with B in the simulations.

   6. Numerical illustrations. We illustrate the theoretical predictions for rating disper-
sion, opponent correlations and gaps, the formation of the rating scale over time, and the
implications of rating-based matching for information and predictive accuracy.

    6.1. Stationary rating dispersion and opponent gaps. Under (W), Theorem 4.1 gives
VN ≍ B 2 ≍ (1 − ρrank )−1 . Proposition 4.5 gives AM ≍ 1, AU ≍ B and AM /AU ≍ B −1 .
We vary B at fixed population size, skills and update parameters, and vary N at fixed B to
illustrate population uniformity.
    Design. In the main series we take N = 1024, equally spaced (grid) skills θi = −1 +
2(i − 1)/(N − 1), K = 0.5, β = 1, τ = 1 and δ = 0.1, with equally sized batches of size
B = 2, 4, 8, 16, 32, 64. Both width tests (D) and (N) and the uniqueness condition Kβ ≤ 4
hold. For each setting we simulate eight independent paths, four from zero and four from
randomly permuted, equally spaced centered ratings with standard deviation B. We esti-
mate stationary quantities by averaging over a later portion of each path and across paths,
extending the simulations as needed to pass the prescribed diagnostic checks. All reported
settings pass the primary checks. Uniform-pair gaps are computed exactly at sampled states
and uniform-pair losses are estimated using additional uniform matchings. The replication
materials accompanying the preprint as arXiv ancillary files specify the averaging periods,
diagnostics, sampling and uncertainty calculations and report all experiments. They include
simulation and figure-generation code and the summarized results. The archived path-level
files are not included, but the simulations can be rerun from the supplied settings and seeds.
    Figure 2(a) shows a large increase in population variance as matching becomes more local.
In the grid series, the variance rises from 0.737 at B = 2 to 125.962 at B = 64, with a descrip-
tive log–log slope of 1.836 over B = 16, 32, 64, close to the predicted power 2. To isolate dis-
persion generated by the rating process itself, we repeat the experiment with identical skills

30                                                                              W. NOZAWA

            (a) Rating variance                                            (b) Absolute gaps                                        (c) Population uniformity
                                                                                                                             0.05
      102         B 2 ref.                                                       B ref.                                                                         B = 16
                                                                     101
                  Grid                                                           Grid AM                                                                        B = 64
                  Identical                                                      Grid AU                                     0.04




                                                 Mean absolute gap
                                                                                 Identical AM
      101                                                                        Identical AU                                0.03




                                                                                                                   VN /B 2
VN



                                                                                                                             0.02
      100
                                                                     100
                                                                                                                             0.01

     10−1                                                                                                                    0.00
            2      4      8       16   32   64                             2      4      8          16   32   64                     512          1024           2048
                              B                                                                 B                                                   N


F IG 2. Stationary rating dispersion and opponent gaps. Panels (a)–(b): grid and identical skills, N = 1024.
Panel (c): grid skills, B = 16, 64, N = 512, 1024, 2048. In all panels, δ = 0.1. Error bars show approximate
95% confidence intervals, generally smaller than the plotting symbols. Dotted reference lines in (a)–(b) have
slopes 2 and 1, respectively, and are anchored at the grid estimates at B = 64.


(θi = 0). At B = 64 the variance is 117.682, close to the grid estimate, and the corresponding
slope over the three largest batch sizes is 1.961.
   Panel (b) compares the mean absolute rating gaps of actual opponents and uniform pairs.
In the grid series, as B increases from 2 to 64, AM falls from 0.9794 to 0.6193 while AU
rises to 12.9717, leaving the former gap at about 4.8% of the latter. Over B = 16, 32, 64,
the descriptive log–log slopes for AU and AM /AU are 0.918 and −0.980, close to the pre-
dicted powers 1 and −1. The gap between these scales is present in both skill configurations.
Consistent with this increasing locality, both ρrank and the estimated actual rating correla-
tion ηR rise from near zero to about 0.997 in the grid series. At B = 64, the scaled deficits
B 2 (1 − ηR ) and B 2 (1 − ρrank ) are 11.81 and 11.12, respectively. The theoretical lower bound
K 2 F/(2VN ) in Proposition 5.1 is about one third of the estimated actual correlation deficit
at this setting.
   Panel (c) illustrates the population-uniform scale estimate by varying N at fixed B =
16, 64. At either batch size, VN /B 2 changes little as N rises from 512 to 2048. For B = 64,
the variance estimates range from 125.230 to 127.413 and the relative gaps are all about
0.048.

   6.2. Formation of the rating scale from zero. Under (W), Theorem 4.2 gives VN (t) ≍
min(t, B 2 ) from zero, identifying B 2 as the time scale of dispersion formation. Figure 3
plots the variance VN (t) against time t in panel (a) and the rescaled variance VN (t)/B 2
against rescaled time t/B 2 in panel (b), averaging the four zero-start paths per grid setting at
each recorded time.
   The variance initially grows approximately linearly in time and then levels off at a batch-
size-dependent scale. The rescaled curves show this transition around the predicted time
scale. For B = 64, the mean variance is 99.851 at t = B 2 and 125.580 at t = 4B 2 , com-
pared with the stationary estimate 125.962.

    6.3. Information, prediction and rating accuracy. We vary B in the grid series to exam-
ine which skill comparisons are played, how much information they carry, and how forecasts
perform under the two sampling laws in Section 5.
    Figure 4(a) compares the mean absolute skill gaps of actual opponents and uniform pairs.
As B increases from 2 to 64, the gap on played games falls from 0.6681 to 0.1328, about one
fifth of the uniform-pair mean of 0.6680.

                                                                            VARIANCE SCALING OF ELO RATINGS                                                                                                               31

                                     (a) Variance                                                                                           (b) Rescaled variance
                           102
                                                                                                                                     10−1



                           101                                                                                                       10−2




                                                                                                                        VN (t)/B 2
VN (t)



                                                                                                                                     10−3
                           100
                                                                                                                                                                                                  B=2           B = 32
                                                                                                                                     10−4                                                         B=4           B = 64
                                                                                                                                                                                                  B=8           Reference
                          10−1                                                                                                                                                                    B = 16
                                                                                                                                     10−5
                                     100          101            102         103                       104        105                               10−3                      10−2         10−1        100          101
                                                                        t                                                                                                                t/B 2


F IG 3. Formation from zero ratings (grid skills). Shaded bands show approximate 95% confidence intervals based
on the four paths at each positive time and are generally narrow on the logarithmic scale. The reference curve in
(b) is (K 2 /4) min(t/B 2 , 1), with coefficient given by the first-round variance.


                                (a) Skill gaps                                                         (b) Information comparison                                                    (c) Prediction loss
                          0.7                                                                                                         1−F                                                    M
                                                                                                10−1                                  2Vθ S                                                  U
                          0.6                                                                                                         Theoretical range
Mean absolute skill gap




                          0.5                                                                                                                                                  100




                                                                                                                                                            Excess log loss
                                                                                 1 − F, 2Vθ S




                          0.4

                          0.3

                          0.2
                                                                                                10−2
                          0.1              Uniform pairs                                                                                                                      10−1
                                           Played games
                          0.0
                                 2         4       8        16     32       64                          2     4          8             16      32      64                            2       4     8       16     32      64
                                                        B                                                                        B                                                                     B


F IG 4. Skill gaps, information and excess log loss (nats per game) for grid skills. Error bars show approximate
95% confidence intervals, generally smaller than the plotting symbols. The horizontal line in (a) is the exact mean
absolute skill gap for uniform pairs. In (b), 1 − F is the deficit from maximal normalized information per game.
Shading shows the theoretical range [cτ (1 − F ), 1 − F ] for 2Vθ S at the estimates of F . In (c), RM and RU
denote the losses on played games and uniform pairs, respectively.


   In panel (b), F increases from 0.8672 to 0.9931, so the plotted deficit 1 − F falls. Mean-
while 2Vθ S falls from 0.11793 to 0.00685. The games in this series become more informative
about their own skill differences and less informative about the overall skill scale. The ratio
2Vθ S/(1 − F ) increases from 0.888 to 0.993, within the band from Proposition 5.1(i) and
nearer its upper edge as the skill gaps narrow.
   At B = 2, the two losses in panel (c) coincide in theory because every player has a uni-
formly sampled opponent. As B increases to 64, the estimated played-game loss changes
from 0.0637 to 0.0758 and the uniform-pair loss rises from 0.0638 to 3.0731. These esti-
mates illustrate the separation between the two losses in Propositions 5.2 and 5.4. A forecast
evaluation based on played games therefore describes a different set of comparisons from
one based on uniformly sampled players.
   The error decomposition in Proposition 5.4(ii) shows how rating scale and association
differ in this series. As B increases from 2 to 64, the rating–skill correlation γ rises from
0.760 to 0.980, while the mean squared error of raw ratings rises from 0.317 to 113.586.
At B = 64 the squared difference in standard deviations accounts for 113.324 of that error

32                                        W. NOZAWA

in (5.9). With the optimal fixed rescaling in (5.10) chosen separately at each B, the error
decreases from 0.141 at B = 2 to 0.013 at B = 64.

   7. Concluding remarks. The results of this article show that rating dispersion is an
endogenous property of the matching and update rules, rather than simply a reflection of the
dispersion of skills. Several mathematical questions arise from the present analysis.
   A first question concerns the robustness of the scale estimates to changes in the match-
ing rule. The upper and lower drift arguments rely on different geometric properties: lower
bounds on the expected number of games crossing arbitrary cuts and upper bounds on the
total length of paired intervals after clipping the virtual locations, respectively. It would be
useful to formulate general conditions on rating-dependent matching laws under which these
two properties yield the same variance scaling. Even within the present model, it remains to
be determined whether the width condition (W) can be relaxed.
   A second question is whether the mean squared rating gap on played games admits a
population-uniform upper bound of order one. Under (W), such a bound would sharpen the
one-sided comparison in Section 5.1 to
                                     1 − ηR ≍ 1 − ρrank .
Establishing this comparison would clarify how the geometry of matching in rank space is
reflected in the geometry of the stationary rating distribution.
   A related but distinct question concerns the skill differences between actual opponents.
A bound on rating gaps alone does not establish that skill gaps become small. It remains to
identify conditions on sequences of skill arrays under which
                            EM [(θi − θj )2 ] −→ 0     as B → ∞,
and to determine the rate of convergence when it occurs. This would clarify when increas-
ingly local comparisons in rating space also lead to increasingly balanced games in terms of
true skills, and quantify the resulting loss of information about the overall skill scale.
   Finally, the time scale for the formation of rating dispersion need not coincide with the
time scale for convergence to stationarity. Obtaining quantitative convergence bounds and
determining their dependence on the population size and batch size would provide a fuller
description of the dynamics beyond the moment estimates established here.

                          APPENDIX A: TECHNICAL PROOFS
    Appendix A.1 verifies the width tests for the variance lower bounds, and Appendix A.2
controls the largest ratings for the finite-time bound on opponent gaps. Appendix A.3 proves
the replay lemma used for uniqueness and convergence of time averages. Appendix A.4 ver-
ifies the arrival-order interpretation of the matching rule in Section 2.2.

   A.1. Verification of the width conditions. For each test, we choose ℓ ∈ {0, 1} and b∗ >
0 and seek a convex, nondecreasing envelope Ψ with Ψ(0) = 0 that satisfies
                Uℓ (x, y) ≤ Ψ(|x|)   (x ∈ R, |y| ≤ 2τ ),      EΨ(2T ) < Kb∗ .
These are the two requirements in (W). We first bound the slope of Uℓ , then construct an
envelope whose expected value can be bounded using the displacement law.
  Slope bound. Differentiating (4.1) gives
               ∂x Uℓ = (pβ (x) − pβ (y))(1 − 2Kp′β (x)) + xp′β (x) + ℓyp′β (x).

                               VARIANCE SCALING OF ELO RATINGS                                33

For |y| ≤ 2τ , the probability difference is at most 1 − a in absolute value. Since p′β ≤ Lβ and
|xp′β (x)| ≤ β|x|e−β|x| ≤ 1/e, we obtain
                     |∂x Uℓ | ≤ (1 − a)(1 + 2KLβ ) + 1/e + 2τ Lβ = CU ,
which is (S).
  Common envelope. For C, s > 0, set
          Ψ(r) = max {rz − z 2 /(4C)} = C r2 − (r − s/(2C))2+ ,
                                         {︁                  }︁
                                                                               r ≥ 0,
                   0≤z≤s

where (·)+ denotes the positive part. This function is convex and nondecreasing. It follows
Cr2 up to s/(2C) and then follows the tangent there. By Lemma 2.1, ET 2 = δ 2 and T has
unbounded support, so
                   EΨ(2T ) = 4Cδ 2 − CE (2T − s/(2C))2+ < 4Cδ 2 .
                                            [︁               ]︁

Thus 4Cδ 2 ≤ Kb∗ suffices for the strict margin in (W), including at equality. The choices in
the two tests are
                   Test    ℓ    b∗       C     s         4Cδ 2 ≤ Kb∗ reads
                                                                √︁
                   (D)     0 a(1 − a) 1/(4K) 1 − a       δ ≤ K a(1 − a)
                   (N)     1 1/4        CL    CU         δ 2 ≤ K/(16CL ).
These choices depend only on the common model parameters. It remains to check the enve-
lope inequality for each row.
   Test (D). For |y| ≤ 2τ , pβ (y)(1 − pβ (y)) ≥ b∗ . Take z = |pβ (x) − pβ (y)| ≤ s in the defi-
nition of the envelope. Then (4.1) gives
                                U0 (x, y) ≤ |x|z − Kz 2 ≤ Ψ(|x|).
   Test (N). We first prove U1 (x, y) ≤ CL x2 for all real x, y with b∗ = 1/4. The result-
ing quadratic coefficient is independent of the skill bound. Write u = pβ (x) − 1/2 and
v = pβ (y) − 1/2, so pβ (y)(1 − pβ (y)) = 1/4 − v 2 and
                      U1 (x, y) = (x + y)(u − v) − K(u − v)2 + Kv 2 .
Simultaneous sign reversal preserves this expression. We may therefore take x ≥ 0, in which
case 0 ≤ u ≤ Lβ x.
   If y ≥ 0, the monotonicity and slope bound of pβ give (x − y)(u − v) ≥ (u − v)2 /Lβ .
Consequently, (x + y)(u − v) ≤ 2x(u − v) − (u − v)2 /Lβ . Also 0 ≤ v = u − (u − v) ≤
Lβ x − (u − v). Substitution and completion of the square give
                                                                           )︁2
               U1 ≤ 2x(u − v) − (1/Lβ + K)(u − v)2 + K Lβ x − (u − v)
                                                           (︁

                               (u − v − Lβ (1 − KLβ )x)2
                  = C L x2 −                             .
                                          Lβ
   If y < 0, then y ≤ v/Lβ , u − v > 0, and uv ≤ 0. Thus (x + y)(u − v) ≤ (x + v/Lβ )(u − v)
and −K(u − v)2 + Kv 2 = −Ku2 + 2Kuv ≤ −Ku2 . The maximum of (x + v/Lβ )(u − v)
over real v is (Lβ x + u)2 /(4Lβ ). Using this bound and adding the nonnegative term K 2 Lβ u2
gives
                               (Lβ x + u)2
                      U1 ≤                 − Ku2
                                  4Lβ
                               Lβ x2 xu (KLβ − 1/2)2 2
                           ≤        +   +           u ≤ CL x2 .
                                4     2     Lβ

34                                        W. NOZAWA

The last step uses 0 ≤ u ≤ Lβ x.
   To obtain the envelope inequality, return to |y| ≤ 2τ and set r0 = CU /(2CL ). For |x| ≤ r0 ,
the quadratic bound gives U1 (x, y) ≤ Ψ(|x|). For |x| > r0 , apply (S) between x and sgn(x)r0
and use the quadratic bound at the latter point to obtain
                         U1 (x, y) ≤ U1 (sgn(x)r0 , y) + CU (|x| − r0 )
                                  ≤ CL r02 + CU (|x| − r0 ) = Ψ(|x|),
completing the verification of (W).

   A.2. Extreme ratings and finite-time opponent gaps. Write |Rt |[1] ≥ · · · ≥ |Rt |[N ]
for the ordered absolute ratings after t rounds. Take b0 = bmax and b = b0 /B. In the proof
of Proposition 4.5(ii), the contribution of the batch ranges to AM (t) is at most 4/B times
the expected mean of the q = N/B largest absolute ratings. The mean of eb|Rt |[i] over these
ranks is at most 2BMb (Rt ), and (3.4) bounds its expectation from zero by 4B. Jensen’s
inequality then gives (B/bmax ) log(4B) for the expected mean absolute rating at these ranks.
The following bound removes the extra logarithm.

  L EMMA A.1 (Uniform upper-tail average). Start from R0 = 0. For every δ > 0,
                                  [︄ q             ]︄
                                    1 ∑︂ b|Rt |[i]
(A.1)                     sup E           e           ≤ 128.
                           t≥0      q i=1

Consequently the expected mean of the q largest absolute ratings is at most (B/bmax ) log 128
at every integer time t ≥ 0.

   P ROOF. To offset the factor B from selecting the largest ratings, we bound higher expo-
nential moments and take the corresponding roots. We keep the negative drift term involv-
ing Mstop in Lemma 3.1 and control the remaining summands of Ms using Ms/2 . Define
Jr = (64r2 Mrb )1/r for powers of two r with 2r2 ≤ B.
Step 1. Compare successive exponents. Fix an admissible r ≥ 2. The largest q summands of
                  top                                       top
Mrb contribute Mrb    /B. Every other summand is at most Mrb    , so cosh(2w) ≤ 2 cosh2 (w)
gives
                                         √︂
                                              top
                           cosh(rbRi ) ≤ 2Mrb     cosh(rbRi /2)
                                                                            √︂
                                                            2      2              top
for these remaining summands. Summing and using 2uv ≤ u + v with u = Mrb              /(2r2 )
and v = rMrb/2 gives
                             top                        top
                          Mrb                        Mrb
                                   √︂
                                          top
                   Mrb ≤         + 2Mrb Mrb/2 ≤ 2 + r2 Mrb/2          2
                                                                         ,
                             B                         r
where the last step uses 2r2 ≤ B. Since Jr/2
                                          r
                                             = (16r2 Mrb/2 )2 , multiplication by 64r2 gives
           top
Jrr ≤ 64Mrb + Jr/2 r
                     /4. By Bernoulli’s inequality, (1 − 1/r)r/2 ≥ 1/2, so (1 − 1/r)r ≥ 1/4.
Consequently,
                                                               top
                           Jrr−1 Jr − (1 − 1/r)Jr/2 ≤ 64Mrb
                                [︁                    ]︁
                                                                   .
If the bracket is positive, the left-hand side is at most Jrr − [(1 − 1/r)Jr/2 ]r . Otherwise the
left-hand side is nonpositive.

                            VARIANCE SCALING OF ELO RATINGS                               35

Step 2. Bound the drift of Jr . Jensen’s inequality and the concave tangent bound for m ↦→
(64r2 m)1/r give
                                              Jr
                               (P − I)Jr ≤        (P − I)Mrb .
                                             rMrb
Lemma 3.1 applies with s = rb, since rbK ≤ r/B ≤ 1. Using Jr /Mrb = 64r2 /Jrr−1 , we
obtain
                                                                    top
                  B2                                        64r2 Mrb
                                   (︃               )︃
                                      C1 b0      1
                       (P − I)Jr ≤          r+         Jr −
                 c1 b0                 c1       Mrb           Jrr−1
                                 ≤ rJr − r2 Jr − (1 − 1/r)Jr/2
                                             [︁                  ]︁

                                     = r(r − 1)(Jr/2 − Jr ).
The second line uses Step 1 and C1 b0 /c1 ≤ 1/2, Mrb ≥ 1, and r/2 + 1 ≤ r. Thus
                                                               c1 b0 r(r − 1)
(A.2)              PJr ≤ (1 − λr )Jr + λr Jr/2 ,        λr =                  .
                                                                     B2
These are convex weights because c1 b0 ≤ a/16 and 2r2 ≤ B give 0 < λr ≤ a/(32B) < 1.
Step 3. Iterate from zero. For r = 1, J1 = 64Mb , and (3.4) gives EJ1 (Rt ) ≤ 128 for every
t ≥ 0. For each subsequent power of two r, assume the bound at r/2 for all times. At time
zero, Jr (0) = (64r2 )1/r ≤ 64, using r ≤ 2r−1 . Taking expectations in (A.2) then propagates
the bound EJr (Rt ) ≤ 128 by induction on time.
Step 4. Bound the mean over the largest ratings. Take the largest power of two r with 2r2 ≤
B. It exists because B ≥ 2, and maximality gives B < 8r2 . By the power mean inequality
and e|w| ≤ 2 cosh w,
               (︄ q             )︄r      q
                 1 ∑︂ b|Rt |[i]       1 ∑︂ rb|Rt |[i]
                       e            ≤       e         ≤ 2BMrb (Rt ) ≤ Jr (Rt )r .
                 q i=1                q i=1
Taking the rth root and then expectations proves (A.1). Jensen’s inequality over the q ranks
and the ratings gives the stated mean bound.

   A.3. Proof of Lemma 3.4. Let X be the chain from x, let Y replay its matchings and
outcomes from y, and write dt = ∥Xt − Yt ∥2 , as in Lemma 3.4. We use a two-round con-
traction and the drift of Mb to show that the distances are summable. Summability and the
regularity of the matching law then give absolute continuity with respect to the genuine path
law from y. Use b = bmax /B and κ = c1 bmax /(2B 2 ) in (3.4).
Step 1. Nonexpansion under common updates.
   For each game {i, j} ∈ Mt , let
                         ∫︂ 1
                              p′β (1 − u)(Yi,t − Yj,t ) + u(Xi,t − Xj,t ) du.
                                 (︁                                      )︁
               cij,t = K
                           0

Subtracting the two rating updates gives
                                Xt+1 − Yt+1 = Jt (Xt − Yt ),
where Jt acts on each matched pair by
                               (Jt w)i = (1 − cij,t )wi + cij,t wj

36                                        W. NOZAWA

and symmetrically for j. The transformation preserves the sum of the coordinates, and for
any vector w,
                                       ∑︂
(A.3)            ∥w∥22 − ∥Jt w∥22 = 2        cij,t (1 − cij,t )(wi − wj )2 .
                                         {i,j}∈Mt

Since 0 < cij,t ≤ Kβ/4 ≤ 1, the transformation cannot increase the norm. In particular,
dt+1 ≤ dt .
Step 2. Two-round contraction on compact sets.
   To obtain a uniform contraction estimate on compact sets, we consider two successive
rounds. At the critical value Kβ = 4, if both rating vectors are zero, every coefficient cij,t
equals one. The transformation Jt then exchanges the coordinates of each pair and preserves
every Euclidean norm. Taking two rounds avoids this degeneracy.
   Suppose first that Xt ̸= 0. Since Xt is centered, it has at least two distinct ratings. In the
graph joining players with unequal ratings, two players with the same rating share a neighbor
of a different rating. The graph is therefore connected, so for every centered unit vector
w, some edge {i, j} satisfies wi ̸= wj . On this edge, the gap in the integral defining cij,t
is nonzero near its Xt endpoint. Since p′β attains its maximum only at zero, 0 < cij,t < 1.
Lemma 2.4(ii) gives positive probability that the edge is played, and (A.3) then gives strict
contraction.
   If Xt = 0, every player gains or loses K/2 in the first round, so Xt+1 ̸= 0. Condition on
the first-round matching and outcomes. If ∥Jt w∥2 = 1, apply the preceding argument to the
centered unit vector Jt w in the second round. If the first round contracts, Step 1 preserves
that strict inequality in the second round. For both Xt ̸= 0 and Xt = 0, every centered unit
vector w therefore satisfies
                                 E[∥Jt+1 Jt w∥2 | Xt , Yt ] < 1.
This conditional expectation is continuous in the two states and w, since it is a finite sum
over matchings and outcomes, with continuous matching probabilities by Lemma 2.4(i) and
continuous rating updates.
   Put D = d0 . Among the two states, the condition Mb ≤ 3 confines the first to a compact
set. Requiring the second state to lie within distance D of the first gives a compact set of state
pairs. On this set and the centered unit sphere, the continuous conditional expectation above
attains a maximum 1 − η < 1. Step 1 gives dt ≤ D for every t. Thus whenever Mb (Xt ) ≤ 3,
we can apply the bound to the normalized discrepancy when dt > 0, obtaining
(A.4)             E[dt+2 | Xt , Yt ] ≤ (1 − η)dt      whenever Mb (Xt ) ≤ 3.
The inequality also holds when dt = 0.
Step 3. Summability of the distances.
   At levels Mb (Xt ) ≤ 3, we use contraction of the distance. Above level 3, we use the drift
of Mb , since 2 − Mb (Xt ) ≤ −1 there.
   Put λ = 1 − (1 − κ)2 , AD = 2λ/η, and Ht = dt (Mb (Xt ) + AD ). By nonexpansion and
the two-round version of (3.4), and then by (A.4), we have the respective bounds
                                                  (︁                         )︁
                E[dt+2 Mb (Xt+2 ) | Xt , Yt ] ≤ dt Mb (Xt ) + λ(2 − Mb (Xt )) ,
                       AD E[dt+2 | Xt , Yt ] ≤ AD dt − 2λdt 1{Mb (Xt )≤3} .
The second bound uses nonexpansion above level 3. Adding gives
                                           (︁                             )︁
              E[Ht+2 | Xt , Yt ] − Ht ≤ λdt 2 − Mb (Xt ) − 21{Mb (Xt )≤3}
                                         ≤ −λdt ,

                             VARIANCE SCALING OF ELO RATINGS                                   37

where on the compact set the last inequality follows from Mb ≥ 1.
  Summing over even times and using d2k+1 ≤ d2k , we obtain
                                ∑︂        2d0 (Mb (x) + AD )
                              E      dt ≤                    .
                                                   λ
                                  t≥0

This proves part (i) of the lemma.
Step 4. Absolute continuity of the replay.
   We now construct a genuine chain Y˜︁ started from y that follows the replay as long as it
accepts the matchings of X.
   For each round, define
                                           {︃           }︃
                                              QYt (Mt )
                                  rt = min 1,              .
                                              QXt (Mt )
Until the first rejection, use fresh uniform variables, independent of the matchings and out-
comes of X and of each other, to accept the proposed matching Mt with probability rt . On
acceptance, copy the outcomes of X. On rejection, draw a matching from the normalized
positive part of QYt − QXt , sample fresh outcomes, and let Y˜︁ evolve independently there-
after. When the two matching laws coincide, acceptance is certain and no residual draw is
needed.
   Before the first rejection, the conditional probability of using a given matching M , given
the history up to the beginning of round t, is
                          min{QXt (M ), QYt (M )}
                              (︁                  )︁
                            + QYt (M ) − QXt (M ) + = QYt (M ).
The acceptance test depends only on the states and the proposed matching. Given an accepted
matching, the copied outcomes therefore have the usual skill-dependent law. The same out-
come law is used on rejection, so Y˜︁ has path law Py .
   By Lemma 2.4(ii), every rt is positive. Along the original replay, which continues even
after a rejection, Lemma 2.4(i) gives
                                                                √
                                                                  N
                      E[1 − rt | Xt , Yt ] = ∥QXt − QYt ∥TV ≤       dt .
                                                                 δ
             ∑︁
By Step 3, t (1 − rt ) < ∞ almost surely. Since − log r ≤ 2(1 − r) for r ≥ 1/2 and every
rt > 0,
                                ∏︂
                                     rt > 0      almost surely.
                                 t≥0

Conditional on the full sequence of matchings and outcomes of X, this product is the proba-
bility that no matching is ever rejected. On that event, Y˜︁ agrees with the replay at every time.
Consequently, for any Borel set A of paths,
                                             ⎡                  ⎤
                                                        ∏︂
                                 Py (A) ≥ E ⎣1{Y ∈A}         rt ⎦ .
                                                        t≥0

Positivity of the product gives P(Y ∈ A) = 0 whenever Py (A) = 0.                              □

38                                                W. NOZAWA

   A.4. Equivalence of the arrival and virtual-location rules. Fix a rating vector. The
arrival and virtual-location rules of Section 2.2 can be constructed from common random
draws so that their matchings agree almost surely. In particular, the two rules give the same
matching law conditional on the ratings and bands.

   P ROOF. Common draws. Use the Poisson bands and uniform batch allocation of Sec-
tion 2.2. Independently, draw one uniform variable Ui on (0, 1) for each player, with all
draws independent. Use Ui as the fractional position of Zi within the band containing Ri .
Form an arrival list by sorting each batch by Ui and concatenating the batches in their pre-
scribed order.
   Uniform arrival order. Each ∏︁   list specifies one allocation and one order within every batch.
The allocation has probability g ng !/N !. Conditional on it, the orders within the batches
                                                             ∏︁
are independent and uniform, with joint probability 1/ g ng !. Every list thus has probability
1/N !. The list is independent of the bands, as are the allocation and the uniform draws used
to construct it. Splitting the list into batches of the prescribed sizes recovers the allocation.
   Agreement of the matchings. Within each batch, sorting by Zi orders the bands from left
to right and orders players in the same band by Ui , since they share the band’s endpoints.
The arrival rule orders the bands in the same way and preserves the order of the Ui within
each band. Thus pairing consecutive players gives identical matchings whenever the Ui are
distinct and all bands are bounded, an event of probability one. On this event the construction
works for every rating vector.

                                        STATEMENT ON AI USE
   Generative AI (ChatGPT, OpenAI) was used in research planning, exploration and formu-
lation of mathematical ideas, drafting and checking of mathematical arguments and proofs,
implementation and testing of the simulation and replication code, numerical analysis and
preparation of figures and tables, literature searches and bibliographic checks, and drafting
and revision of the manuscript and its LaTeX source. The author takes responsibility for the
contents of the manuscript and the replication materials.

                            FUNDING AND COMPETING INTERESTS
   No specific funding was received for this work. The author declares no competing inter-
ests.

                                               REFERENCES
 [1] Activision Publishing, Inc. (2024). Matchmaking series: The role of skill in matchmaking. White paper,
           Activision Research. https://www.activision.com/cdn/research/CallofDuty_Matchmaking_Series_2.
           pdf
 [2] A LDOUS , D. (2017). Elo ratings and the sports model: A neglected topic in applied probability? Statist. Sci.
           32 616–629. https://doi.org/10.1214/17-STS628
 [3] B OLSINOVA , M., G ERGELY, B. and B RINKHUIS , M. J. S. (2026). Keeping Elo alive: Evaluating and
           improving measurement properties of learning systems based on Elo ratings. Brit. J. Math. Statist.
           Psych. 79 95–110. https://doi.org/10.1111/bmsp.12395
 [4] B OLSINOVA , M., M ARIS , G., H OFMAN , A. D., VAN DER M AAS , H. L. J. and B RINKHUIS , M. J. S.
           (2022). Urnings: A new method for tracking dynamically changing parameters in paired comparison
           systems. J. Roy. Statist. Soc. Ser. C 71 91–118. https://doi.org/10.1111/rssc.12523
 [5] B RADLEY, R. A. and T ERRY, M. E. (1952). Rank analysis of incomplete block designs: I. The method of
           paired comparisons. Biometrika 39 324–345. https://doi.org/10.1093/biomet/39.3-4.324
 [6] C ORTEZ , R. and T OSSOUNIAN , H. (2026). Convergence and stationary distribution of Elo rating systems.
           Ann. Appl. Probab. 36 3395–3418. https://doi.org/10.1214/26-AAP2306
 [7] E LO , A. E. (1978). The Rating of Chessplayers, Past and Present. New York: Arco Publishing.

                                 VARIANCE SCALING OF ELO RATINGS                                            39

 [8] G LICKMAN , M. E. and J ONES , A. C. (2025). Models and rating systems for head-to-head competition.
          Annu. Rev. Stat. Appl. 12 259–282. https://doi.org/10.1146/annurev-statistics-040722-061813
 [9] G RASSHOFF , U. and S CHWABE , R. (2008). Optimal design for the Bradley–Terry paired comparison
          model. Stat. Methods Appl. 17 275–289. https://doi.org/10.1007/s10260-007-0058-4
[10] H AIRER , M., M ATTINGLY, J. C. and S CHEUTZOW, M. (2011). Asymptotic coupling and a general form
          of Harris’ theorem with applications to stochastic delay equations. Probab. Theory Related Fields 149
          223–259. https://doi.org/10.1007/s00440-009-0250-6
[11] H OFMAN , A. D., B RINKHUIS , M. J. S., B OLSINOVA , M., K LAIBER , J., M ARIS , G.
          and VAN DER M AAS , H. L. J. (2020). Tracking with (un)certainty. J. Intell. 8 10.
          https://doi.org/10.3390/jintelligence8010010
[12] JABIN , P. E. and J UNCA , S. (2015). A continuous model for ratings. SIAM J. Appl. Math. 75 420–442.
          https://doi.org/10.1137/140969324
[13] O LESKER -TAYLOR , S. and Z ANETTI , L. (2024). An analysis of Elo rating systems via Markov chains. In
          Advances in Neural Information Processing Systems 37 138289–138323. Neural Information Process-
          ing Systems Foundation. https://doi.org/10.52202/079017-4389
[14] S HAH , N. B., BALAKRISHNAN , S., B RADLEY, J., PAREKH , A., R AMCHANDRAN , K. and WAINWRIGHT,
          M. J. (2016). Estimation from pairwise comparisons: Sharp minimax bounds with topology depen-
          dence. J. Mach. Learn. Res. 17 1–47. https://www.jmlr.org/papers/v17/15-189.html
