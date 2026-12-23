<!-- source: library/preprints/arXiv/2026/2026 - Fair turn orders for N players the Prouhet-Thue-Morse sequence, boundary terms, and when to adapt - Diaz.pdf -->
<!-- item: https://arxiv.org/abs/2612.33660 -->
<!-- authors: Ian Jordy Lopez Diaz -->
<!-- machine conversion from the stored PDF via pdftotext, 2026-12-23; equations, tables and figures are NOT preserved - consult the PDF for those -->

# Fair turn orders for N players: the Prouhet-Thue-Morse sequence, boundary terms, and when to adapt

                                                                   Fair turn orders for N players: the Prouhet–Thue–Morse sequence,
                                                                                  boundary terms, and when to adapt
                                                                                                             I. J. L. Diaz1, ∗
                                                                                         1
                                                                                             AQTech Power Prognostics, Florianópolis, SC, Brazil
                                                                                                       (Dated: December 20, 2026)
                                                                      When several players take turns choosing items of decreasing value, the order of the turns decides
                                                                   how unfair the outcome is. For two players the Thue–Morse order ABBABAAB. . . is known to
                                                                   remove the first-mover advantage to high order; for N players its generalization is Prouhet’s sequence
arXiv:2612.33660v1 [cond-mat.stat-mech] 20 Dec 2026




                                                                   (1851), in which pick k goes to player sn (k) mod N , with sn the base-N digit sum. We ask when,
                                                                   why and by how much this order helps, for any game length, three game models and value profiles
                                                                   of every shape. For fixed orders the unfairness splits into bulk and boundary contributions. The
                                                                   Prouhet order cancels the bulk at every order in 1/M , so its worst case over stopping times is set
                                                                   by the end of the game, ∆∗ ∼ M −(ℓ+1) , with ℓ fixed by how flat the values are at the end and by
                                                                   the base-N digits of the number of picks M ; the rotating and snake orders keep a bulk term M −2 ,
                                                                   and the fixed cycle M −1 . The Prouhet order therefore wins by large factors when the values flatten
                                                                   at the end of the game (but not at both ends) or the number of rounds is a multiple of N , and
                                                                   is otherwise within a factor of 2.6 of the rotating and snake orders for the model profiles tested;
                                                                   with positional advantage it wins by a full power of the number of rounds when it is a multiple of
                                                                   N or the advantage fades by the end. For values singular at the first pick the exponent is set by
                                                                   the singularity, and balanced orders differ only by a constant. There an adaptive rule, in which the
                                                                   players who are behind pick first, reaches the end-of-game law (proved for two players, conjectured
                                                                   for more), unless the values are scale-free or heavy-tailed, where a bound set by the first round limits
                                                                   every round-based rule. The cancellation is that of a multipole of infinite order; the same counting
                                                                   gives the exponents of repeated and random orders. When the values are random and bounded,
                                                                   the bias of the balanced orders falls below the fluctuations after 16 to 64 rounds for three to seven
                                                                   players; for values that scale with the game the two decay together, so the order matters at every
                                                                   length. An exhaustive search of short games (7 to 24 rounds) shows that for an unknown length the
                                                                   Prouhet order is optimal or nearly so for two players and within a factor of 1.5 to 28 of the optimum
                                                                   for three to five, while an order tailored to a known length can be fairer by orders of magnitude. In
                                                                   practice most of the gain comes from leaving the fixed cycle and, when the gains are public, from
                                                                   letting those behind pick first; among fixed orders the Prouhet order is the one to use, except where
                                                                   the snake is better: for values symmetric about the middle of the game and for long pools stopped
                                                                   early.


                                                                       I.   INTRODUCTION                                 proposal of the Thue–Morse order for shootouts [11], to
                                                                                                                         tests of the ABBA serve order of tennis tie-breaks [12],
                                                         Taking turns is the simplest way to share: players of a         to a proof that no fixed order, the Thue–Morse order in-
                                                      board or card game draft cards from a common pool,                 cluded, makes a sudden-death shootout exactly fair [13],
                                                      sports leagues draft players, children pick teams, and             and to dynamic orders that depend on the course of the
                                                      penalty shootouts and tennis tie-breaks decide who goes            shootout, such as the catch-up rule, which depends on the
                                                      first. Every fixed order gives some players an advantage,          previous round [14], and the behind-first rule, in which
                                                      and the order of the turns decides how large it is.                the team behind in the score kicks first [15, 16]. In a duel
                                                         For two players the question has a classical answer.            between two poor shooters, the greedy rule that lets the
                                                      The Thue–Morse sequence ABBABAAB. . . [1, 2], found                player less likely to win shoot next produces the Thue–
                                                      earlier by Prouhet [3] and ubiquitous in combinatorics [4],        Morse order [17].
                                                      balances the first-mover advantage far better than strict             For N players the natural candidate is again Prouhet’s:
                                                      alternation. This kind of alternation is discussed in fair         pick k goes to player sn (k) mod N , with sn the base-
                                                      division [5]. Richman analysed it as the fairest way               N digit sum. Prouhet showed that this rule splits
                                                      for two captains to choose sides and to pour two cups              {0, . . . , N m − 1} into N classes with equal sums of k j
                                                      of coffee from a carafe whose strength increases with              for every j < m [3, 18], which also solves the Prouhet–
                                                      depth [6], and Bolker et al. extended the coffee prob-             Tarry–Escott problem [19, 20], and the generalized Thue–
                                                      lem to more cups [7]. In sports, evidence of a first-kicker        Morse words it defines have been studied in combina-
                                                      advantage in penalty shootouts [8], later disputed on a            torics on words [21, 22]. Bolker, Offner, Richman and
                                                      larger sample [9] and in the laboratory [10], led to the           Zara extended the construction to Latin-square substi-
                                                                                                                         tutions and partitions of any regularity, motivated by
                                                                                                                         pouring coffee into b cups [7], and Dolgopolov used the
                                                                                                                         Thue–Morse sequence to relate problems of negotiation,
                                                      ∗ Contact author: ian.diaz@aqtech.com
                                                                                                                         fair division and tournament sequencing; he noted that

                                                                                                                            2

for more than two agents the three-letter analogue [23]               profiles singular at the first pick the exponent is
loses some of its properties [24]. Sections III and IV say            set by the singularity: every balanced order, the
which survive. For three players who shoot at a target                rotating, snake and Prouhet orders among them,
in turn until one hits, with a vanishing chance of hit-               only sets a constant (Proposition 9), and the fixed
ting, the greedy rule of Cooper and Dutle gives a differ-             cycle has the same exponent or a worse one.
ent sequence: it is played in rounds, every other round
reverses the previous one, and it becomes periodic, as              3. The behind-first rule, in its natural N -player form,
observed over its first 5000 terms [17, 25]. The sequence              forgets the start of the game and reaches the end-
is therefore not new, and none of what follows depends                 of-game law (Propositions 12 and 13, Theorem 14;
on claiming it.                                                        in general, Conjecture 18). It wins by orders of
   In fair division, picking sequences allocate indivisible            magnitude where the values scale with the game,
goods among agents with individual valuations [26, 27].                but for scale-free and heavy-tailed values a round
For two agents with Borda utilities and independent ran-               bound holds for every round-based order, adaptive
dom preferences, strict alternation maximizes the ex-                  or not (Proposition 10).
pected utilitarian welfare [28], while the sequences that           4. The cancellation is that of a multipole of infinite or-
minimize the expected difference of the two utilities,                 der. Repeated blocks of multipole order a give M −a
searched up to 18 items, are usually not balanced al-                  and random ones M −(a+1/2) , a structure shared
ternation, the Thue–Morse order, although it is fairer                 with random multipolar driving [34], and the rele-
than strict alternation [29]; the welfare of general se-               vance of aperiodic modulations [35, 36] (Sec. III E).
quences has been compared [30], and recursively balanced
sequences, in which every agent picks once per round,               5. The same framework covers per-round drafts,
have been compared through their egalitarian welfare and               where only the counts of positions matter and the
maximin-share guarantees; the best maximin-share guar-                 Prouhet order is no better than the rotating one,
antee comes from letting the agent who picks last in the               and positional advantage, where the boundary law
first round pick first in every later round [31]. Draft rules,         holds at the level of rounds and the Prouhet order
in which the agents pick in a fixed sequence, have been                wins by a full power of their number (Secs. IV D
characterized by axioms [32], and when the items do not                and IV F). A map of the best order for each kind
divide evenly the block-snake draft, a snake in which the              of profile and number of players summarizes the
agents who receive fewer items pick first in every round,              results (Fig. 6).
is singled out by axioms of compensation [33]. These are
worst-case guarantees for given valuations, or averages             6. With random values, the systematic spread follows
over random independent preferences. Our question is                   the same laws, and its ratio to the fluctuations de-
complementary and closer to physics: all players share                 cides whether the order matters. For bounded val-
one value profile, and we ask how the unfairness of the                ues the bias of the balanced orders falls below the
class of recursively balanced orders scales with the length            fluctuations after 16 to 64 rounds for N = 3 to 7
of the game, at an arbitrary stopping time, and what sets              (512 for N = 10); for values that scale with the
the exponent. With one value profile the unfairness we                 game the ratio tends to a constant, so the order
measure is the largest envy, in units of a fair share, and it          matters at every length. The behind-first rule cor-
also bounds the shortfalls from proportionality and from               rects the fluctuations too (Sec. IV C).
the maximin share (Sec. II C); every such order is envy-
                                                                 An exhaustive search over round-based orders (Sec. IV E)
free up to one item, which only guarantees a spread of
                                                                 puts these results in proportion. For an unknown game
order 1/M , and the question is how much faster each
                                                                 length, in the games searched (up to 24, 16, 19 and 13
order does.
                                                                 rounds for two to five players), the optimal round-based
   The answer is that the unfairness splits into bulk and
                                                                 order is at most a factor 1.55 fairer than the Prouhet
boundary contributions, and that this split decides when
                                                                 order for two players and 1.5 to 28 for three to five;
the Prouhet order helps:
                                                                 the largest factors are for values that flatten at the end.
   1. The Prouhet order cancels every bulk contribution,         There, for four players, the factor peaks at 10 and 11
      at every order of an expansion in 1/M (Theorem 5).         rounds; for five the search is too short to show a trend,
      Its worst case over stopping times is set by the end       and in neither case does it show that the factor stays
                               ∗
      of the game, ∆∗ ∼ M −(ℓ +1) (Corollary 6), with ℓ∗         bounded. The behind-first rule comes closest to the op-
      fixed by how flat the values are at the end and by         timum. For a known length an order tailored to it is fairer
      the base-N digits of M . The rotating and snake            by orders of magnitude. For two players, known results
      orders keep a bulk term M −2 and the fixed cycle           on Littlewood polynomials [37, 38], which our search re-
      M −1 (Sec. III B). In practice: use the Prouhet or-        produces, show that the Thue–Morse order is not the
      der with a number of rounds that is a multiple of          shortest order that is exactly fair for all polynomial val-
      N or N 2 .                                                 ues of a given degree.
                                                                    Section II defines the orders, the game models and the
   2. Profiles flat at both ends favour the snake. For           measures of fairness. Section III derives the bulk and

                                                                                                                                                              3

              fixed cycle                   rotating              snake              Prouhet                           B.     Game models
         1

                                                                                                       In all three models the players play R rounds, one turn
                                                                                                    each per round, in the order σ, and player i collects a gain
                                                                                                    Gi ; the order is the only design choice. Items are valued
         9                                                                                          the same way by every player, and players take the most
                                                                                                    valuable item available when their turn comes (sincere,
                                                                                                    greedy picking). With common values and an order fixed
 round




                                                                                                    in advance this is a subgame-perfect equilibrium (Propo-
                                                                                                    sition 22); strategic play with player-specific valuations
         18                                                                                         is studied in Sec. IV H.
                                                                                                       a. Game 1: common pool. A pool of M = nR items
                                                                                                    with values v0 ≥ v1 ≥ · · · ≥ vM −1 > 0 is visible to all,
                                                                                                    so pick k takes the item of value vk . The values follow a
                                                                                                    profile, vk = f (k/M ) with f positive and decreasing on
         27
              1      2       3          1      2       3      1      2       3   1      2       3   [0, 1], or are the order statistics of M i.i.d. draws from
                  position                  position              position           position       a distribution F : their expected values (Sec. III C) or
                                 player A          player B         player C                        one random realization per game (Sec. IV C). This is the
                                                                                                    setting of a card draft from a common pool, of the pro-
                                                                                                    fessional football draft that Kohler and Chandrasekaran
FIG. 1. Turn orders for n = 3: fixed cycle, rotating, snake
and Prouhet (generalized Thue–Morse), first 81 picks. Each
                                                                                                    took as their example [26], or of choosing teams [6].
row is a round and each column a position in the round; the                                            b. Game 2: per-round draft. Each round reveals n
shade is the player who picks there. Thin and thick lines mark                                      fresh items, i.i.d. from F and independent of the other
the blocks of n and n2 rounds.                                                                      rounds, and the players of the round take them in the
                                                                                                    round’s order. The player in position p receives the p-th
                                                                                                    largest of the n draws (Sec. IV D). This is a booster draft,
boundary terms, the singular profiles, the behind-first                                             or any game in which a new set of options appears every
rule and the multipole picture. Section IV presents the                                             round.
numerical results, and Sec. V discusses their limits and                                               c. Game 3: positional advantage. There are no
what they mean for the design of real games.                                                        items: the player in position p of round r receives
                                                                                                    a(p, r) ≥ 0, decreasing in p, the advantage of moving
                                                                                                    earlier in the round. It may change during the game,
                                                                                                    as the first-move advantage of a board game does be-
    II.       MODELS AND FAIRNESS MEASURES                                                          tween its opening and its end. We use the seat model
                                                                                                    a(p, r) = wp g(r/R) (Sec. IV F).
                                    A.        Turn orders

                                                                                                                     C.     Fairness measures
  There are n players (the N of the introduction), la-
belled 0, . . . , n − 1, and M = nR picks grouped into R
                                                                                                      Cumulative gain Gi (t) = k<t, σ(k)=i vk , total T (t) =
                                                                                                                                 ∑︁
rounds. A turn order is a map σ : {0, . . . , M − 1} → Zn .
                                                                                                      i Gi (t), normalized gain gi (t) = Gi (t)/T (t),
                                                                                                    ∑︁
We consider
                                                                                                                          1 ∑︂⃓⃓        1 ⃓⃓
          σC (k) = k mod n,                                                                 (1)                 D(t) =         ⃓gi (t) − ⃓,                 (5)
                                                                                                                          n i           n
          σR (k) = (k + ⌊k/n⌋) mod n,                                                       (2)
                                                                                                                          maxi Gi (t) − mini Gi (t)
                                                                                                                                                            (6)
                   {︄
                      k mod n,           ⌊k/n⌋ even,                                                            ∆(t) =                              .
          σS (k) =                                                                          (3)                                   T (t)/n
                      n − 1 − (k mod n), ⌊k/n⌋ odd,
                                                                                                    Unless stated otherwise, a game of M = nR picks shares
          σP (k) = sn (k) mod n,                                                            (4)
                                                                                                    a pool whose values are vk = f (k/M ), so that the whole
                                                                                                    pool is used whatever the length of the game (“consumed”
together with random permutations per round and nu-                                                 convention), and we write ∆(M ) for the spread at the
merically optimal sequences (Sec. IV E). Figure 1 shows                                             end. The worst case over game lengths is
the first four for n = 3.
Remark 1 (Practical rule). Every aligned block of n picks                                                      ∆∗ (M ) =          max           ∆(M ′ ).    (7)
                                                                                                                            M/2<M ′ ≤M, n|M ′
of σP is a cyclic rotation: σP (nr + j) = σP (r) + j mod n.
Round r is therefore started by player sn (r) mod n, and                                            With common values the spread measures envy. Player
play then proceeds cyclically.                                                                      i values the items of player j at Gj , so the envy of i

                                                                                                                                                           4

                          fixed cycle                        rotating                                  III.    BULK AND BOUNDARY TERMS
                     −2
                10
                                                                                                   Write M =                 L
                                                                                                                                in base n (d0 = 0, since
                                                                                                                 ∑︁
                                                                                                                    L≥0 dL n
n gi (t) − 1


                10−3
                   0                                                                             n | M ), let ν = νn (M ) ≥ 1 be∑︁  the number of trailing
               −10−3                                                                             zero digits, and let Sℓ,i (M ) =    k<M, σ(k)=i (M − k) .
                                                                                                                                                         ℓ

               −10−2                                                                             Expanding the profile around the end of the game,

                          snake                              Prouhet                                           (︁ k )︁ ∑︂ (−1)ℓ f (ℓ) (1)
                                                                                                              f M     =                   (M − k)ℓ ,     (9)
                10−2                                                                                                         ℓ! M ℓ
                                                                                                                        ℓ≥0
n gi (t) − 1




                10−3
                   0                                                                             the gains become Gi = ℓ (−1)ℓ f (ℓ) (1) Sℓ,i (M )/(ℓ! M ℓ ),
                                                                                                                         ∑︁
               −10−3                                                                             exactly when f is a polynomial. Everything therefore
               −10−2                                                                             rests on the integer imbalances Iℓ (M ) = maxi Sℓ,i (M ) −
                                                                                                 mini Sℓ,i (M ).
                          0          50            100       0           50         100
                                        picks t                           picks t
                          player A           player B         player C          player D
                                                                                                                   A.    The Prouhet order

FIG. 2. Relative excess share n gi (t) − 1 of each player                                        Lemma 1 (Self-similarity). For L ≥ 0, c ≥ 0 and 0 ≤
at the end of every round, n = 4, values f (k/M ) with                                           j < nL , σP (c nL + j) = σP (c) + σP (j) mod n. Every
f (x) = 1/(1 + 2x) and M = 128, under the four fixed or-
                                                                                                 aligned block of nL picks is the first such block with its
ders (symmetric logarithmic scale, linear within 10−3 of zero).
The fixed cycle keeps its ordering; the rotating and snake or-
                                                                                                 class labels cyclically shifted.
ders keep a systematic leader or laggard, the bulk term; the
                                                                                                 Proof. The base-n digits of c nL +j are those of j followed
Prouhet order does not.
                                                                                                 by those of c, so the digit sums add.

                                                                                                 Theorem 2 (Exact cancellation). If nL | M , then
towards j is Gj − Gi , and ∆ is the largest envy in units                                        for every polynomial g of degree < L the class sums
of the proportional share T /n. Every order in which each                                        ∑︁
                                                                                                    k<M, σP (k)=i g(k) do not depend on i.
player picks once per round is envy-free up to one item
here [39]: the item a player takes in round r − 1 is worth                                       Proof. Split [0, M ) into aligned blocks of nL picks. On
at least the one any other player takes in round r, so                                           block c, g(c nL + j) is a polynomial of degree < L in j,
Gj − Gi ≤ v0 − vM −1 and                                                                         and by Lemma 1 the classes are those of [0, nL ) relabelled
                                                                                                 by a cyclic shift. Prouhet’s theorem [3, 18] states that
                                                  n (v0 − vM −1 )                                the classes of [0, nL ) have equal power sums up to degree
                                        ∆≤                        .                        (8)
                                                        T                                        L−1, so each block contributes equally to every class.

For values scaled with the game this guarantee is                                                   Prouhet’s original statement is the case M = nL ; the
O(M −1 ); the fixed cycle comes within a factor (n − 1)/n                                        point here is that only divisibility of M matters. Figure 3
of it [Eq. (14)], and the round bound of Proposition 10                                          shows the resulting ladder for n = 3: at M = 3m the
is its counterpart from below. Proportionality and the                                           Prouhet order is exactly fair for every polynomial profile
maximin share follow from ∆ as well: the largest short-                                          of degree d < m.
fall from a proportional share, (T /n − mini Gi )/(T /n),
lies between ∆/n and (n−1)∆/n, and since with common                                             Theorem
                                                                                                   (︁                 3 )︁ (Low-digit dependence). Iℓ (M ) =
values the maximin share of every player is at most T /n,                                        Iℓ M mod nℓ+1 , with Iℓ (0) = 0. In particular Iℓ (M ) =
every player receives at least a fraction 1 − (n − 1)∆/n                                         0 for ℓ < ν, and Iℓ (M ) depends only on the digits
of it. The scaling laws below are therefore also laws for                                        dν , . . . , dℓ ; it is bounded uniformly in M .
how fast the envy and the shortfalls from proportionality
                                                                                                 Proof. Write M = A nℓ+1 + B with 0 ≤ B < nℓ+1 . On
and from the maximin share vanish with the length of
                                                                                                 [0, A nℓ+1 ) the weight (M − k)ℓ is a polynomial of degree
the game, which a guarantee such as Eq. (8) does not
                                                                                                 ℓ in k, so by Theorem 2 this part contributes equally to
give.
                                                                                                 all classes. On the remainder, k = A nℓ+1 +j with j < B,
   The alternative, a long pool f (k/L) stopped after t ≪                                        the weight is (B − j)ℓ and, by Lemma 1, the classes are
L picks, is discussed in Sec. IV G. For random values we                                         those of [0, B) shifted by σP (A), which leaves the spread
also report the probability that∫︁ each player ends with                                         unchanged.
                                   1
the largest gain. We write f¯ = 0 f dx, so that T (M ) =
M f¯ + O(1). Figure 2 shows the normalized gains along                                           Proposition 4 (Leading boundary term). For ν = 1,
one game for the four fixed orders.                                                              I1 (M ) = q(n − q) with q = d1 = (M/n) mod n.

                                                                                                                                                                                 5

                           100                                                                                  Proof. Let N = nK+1 and M = aN + B with 0 ≤
                                                                                                                B < N . Bulk. On the aligned block [cN, (c + 1)N ),
                         10−2
                                                                                                                c < a, expand f ((cN + j)/M ) in j to degree K around
   spread Δ at M = n m

                                                                                                                j = 0. The Taylor polynomial has degree K < K + 1
                                                                                                                in j, so by Lemma 1 and Prouhet’s theorem its class
                         10−4                                                                                   sums on the block do not depend on i. The remain-
                                                                                                                der obeys |ρ| ≤ ∥f (K+1) ∥∞ (j/M )K+1 /(K + 1)!, and
                         10−6            Prouhet, M = 32              Prouhet, M = 35                           summing
                                                                                                                      ∑︁ over j <      N and over at most M/N blocks
                                         Prouhet, M = 33              rotating, M = 34                          gives    |ρ| ≤ ∥f (K+1) ∥∞ N K+1 /[(K + 2)! M K ]. Tail.
                         10−8
                                         Prouhet, M = 3   4
                                                                      snake, M = 34                             On [aN, M ) use Eq. (9) to degree K − 1, with re-
                                                                                                                mainder |ρ| ≤ ∥f (K) ∥∞ ((M − k)/M )K /K!. Since 1 ≤
                            snake
                              rot.
                                                                                                                M − k ≤ B < N , the sum of the remainders is at
 Δ=0                     P, m = 5
                         P, m = 4
                                                                                                                most ∥f (K) ∥∞ N K+1 /[(K + 1)! M K ]. The polynomial
                         P, m = 3                                                                               part gives, for each ℓ < K, the class sums Tℓ,i of (M −k)ℓ
                         P, m = 2
                                                                                                                over the tail. On [0, aN ) the weight (M − k)ℓ is a poly-
                                     1        2               3            4             5          6    7      nomial of degree ℓ < K + 1 in k, and nK+1 | aN , so
                                                                                                d
                                                  polynomial degree d of (1 − x)                                by Theorem 2 Sℓ,i (M ) − Tℓ,i does not depend on i. For
                                                                                                                ℓ < ν, Sℓ,i (M ) does not depend on i either (Theorem 3).
FIG. 3. Exact spread at M = nm picks, n = 3, for the values                                                     Let Ei collect∑︁the remainders of the picks of player i; then
(1 − x)d , as a function of the degree d. The Prouhet order                                                     |Ei − Ej | ≤ k |ρk | ≤ CK /M K .
(m = 2 to 5, light to dark blue, one marker per m) is exactly
fair for d < m (Theorem 2); exact zeros are shown in the band                                                     Up to O(M −K ), then, the gains differ only through
below the axis. The rotating and snake orders at M = 34 are                                                     the derivatives of f at the end of the game and the in-
shown for comparison: only the rotating order is exact, and                                                     tegers Sℓ,i (M ), which depend only on the low digits of
only for d = 1.                                                                                                 M (Theorem 3). The interior of the profile enters only
                                                                                                                through CK . For a polynomial of degree d, Cd+1 = 0 and
                                                                                                                Eq. (10) is exact.
Proof. By Theorem 3, I1 (M ) = I1 (nq). The first q < n
rounds start with players 0, 1, . . . , q − 1, so player i                                                      Corollary 6 (Boundary law).∗ Let ℓ∗ = min{ℓ ≥
sits in[︁ position (i − r) mod n of ]︁round r and S1,i =                                                        ν : f⃓ (ℓ) (1) ̸= 0} and f ∈ C    ℓ +2
                                                                                                                                                       ([0, 1]) with f¯ ∗>⃓ 0.
             − r) − ((i − r) mod n) . The position sum                                                                                      (ℓ∗ )
                                                                                                                                                  (1)| Iℓ∗ (M )/(ℓ∗ ! M ℓ )⃓ ≤
∑︁
   r<q n(q                                                                                                      Then maxi Gi − mini Gi − |f
                                                                                                                       ⃓
Pq (a) = r<q ((a − r) mod n) is a sum of q distinct po-
           ∑︁                                                                                                                ∗
                                                                                                                           ℓ   +1
                                                                                                                Cℓ∗ +1 /M         , and
sitions, since q < n, so it lies between the sums of the q                                                                           ∗
smallest and the q largest positions, q(q − 1)/2 (attained                                                                  n |f (ℓ ) (1)| Iℓ∗ (M )     (︁ −(ℓ∗ +2) )︁
at a = q − 1) and q(n − 1) − q(q − 1)/2 (attained at                                                              ∆P (M ) = ¯       ∗         ℓ ∗ +1 + O M             ,   (12)
                                                                                                                            f     ℓ !      M
a = n − 1), a spread of q(n − q).
                                                                                                                with a constant that depends on n, ℓ∗ and f only.
  Combining Eq. (9) with Theorem 3: the sum over the
bulk of the game cancels identically, and only a bounded                                                        Proof. Take K = ℓ∗ + 1 in Theorem 5: the only surviving
number of picks near the end, fixed by the low digits of                                                        term of the sum is ℓ = ℓ∗ . Then use |T (M ) − M f¯| ≤
M , can contribute. For a smooth f the expansion (9)                                                            ∥f ′ ∥∞ /2 and the bound on Iℓ∗ (M ) of Theorem 3.
need not converge, but the cancellation survives to every
                                                                                                                  In particular, for ν = 1, f ′ (1) ̸= 0 and f ∈ C 3 ([0, 1]),
order in 1/M .
Theorem 5 (No bulk term at any order). Let f ∈                                                                                       n q(n − q) |f ′ (1)|
                                                                                                                         ∆P (M ) =                        + O(M −3 ).      (13)
C K+1 ([0, 1]) for some K ≥ 1, let n | M and ν = νn (M ).                                                                                  f¯ M 2
Then, for the Prouhet order,
                                                                                                                Remark 2 (Size of the remainder). The constant CK is far
                                             K−1                    ℓ (ℓ)                                       from sharp. For e−x , e−5x and 1 − sin(πx/2) (for which
                       (−1) f (1)
                                                                                                                f ′ (1) = 0, so ℓ∗ = 2 even at ν = 1), n ∈ {2,∗ 3, 5, 10},
                                             ∑︂
 Gi (M ) = γ(M ) +                 Sℓ,i (M ) + Ei (M ),
                          ℓ! M ℓ                                                                                ν ∈ {1, 2} and R ≤ 1024, the measured M ℓ +1 times
                  ℓ=ν
                                                    (10)                                                        the error of the corollary levels off, which confirms its
where γ(M ) does not depend on i (the sum is empty if                                                           order, and stays below Cℓ∗ +1 by factors between 2 × 102
ν ≥ K) and                                                                                                      and 6 × 108 . For 1 − sin(πx/2) also f ′′′ (1) = 0, and
                                                                                                                Theorem 5 with K = ℓ∗ + 2 predicts an error O(M −4 );
                                              CK                                                                this is what is seen for n ≤ 5. The expansion is asymp-
  max |Ei − Ej | ≤                               ,
    i,j                                       MK                                                                                                           2
                                                                                                                totic, not convergent: CK grows like nK , and Iℓ (M )
                                                                  [︂ ∥f (K) ∥                ∥f (K+1) ∥∞ ]︂
                                                                                                                                           2
                                                              2                ∞                                is bounded only by n(ℓ+1) /(ℓ + 1), so the ℓ-th term is
                                     CK = n(K+1)                                      +                     .
                                                                    (K + 1)!                  (K + 2)!          small only once M is well beyond nℓ+1 . Together with
                                                                                                         (11)   the growth of Iℓ with n (Table I) and of |f (ℓ) (1)| with

                                                                                                                                        6

                                                                   To second order, with h = 1/M and s = −(−1)R ,
TABLE I. Largest integer imbalances Iℓ over the relevant dig-
its, for ν = 1 (I1 = maxq q(n − q) and I2 maximized over                       [︂ u (︁                   )︁ u2 (︁               )︁]︂
                                                                                   i
d1 ̸= 0, d2 ) and for ν = 2 (I2 maximized over d2 ̸= 0). Com-       Gi = γ + h         f ′ (0) + sf ′ (1) + i f ′ (1) − f ′ (0)
puted exactly.                                                                    2                          2n
                                                                              [︂ u (︁
                                                                                   i                          u2 (︁                )︁]︂
                                                                         − h2         f ′′ (0) + sf ′′ (1) + i f ′′ (1) − f ′′ (0)
                                                                                                          )︁
 n            I1 (ν = 1)         I2 (ν = 1)           I2 (ν = 2)
                                                                                  4                           4n
 2                     1                  3                    4
                                                                         + O(h3 ),
 3                     2                 23                   18                                                                  (16)
 4                     4                 84                   64
 5                     6                243                  200   with γ the same for every player; the h2 terms come from
 7                    12               1240                 1078   the Euler-Maclaurin and Boole corrections at the two
10                    25               6960                 6500   ends. For decreasing f the order-h part is monotonic in
                                                                   ui , so its range is attained at i = 0 and i = n − 1, where
                                                                   u2i is the same, and

ℓ for fast-decaying profiles, this sets a crossover length,                         n(n − 1) |f ′ (1) ∓ f ′ (0)|
                                                                       ∆S (M ) =                                 + O(M −3 ),        (17)
roughly M ∗ ∼ |f ′′ (1)|I2 /(2|f ′ (1)|I1 ) for ν = 1, below                               2 f¯ M 2
which the next order dominates. It explains the slow
convergence of e−5x at n ≥ 7 (Sec. III B). Finally, CK             with the minus sign for an even number of rounds and
involves ∥f (K+1) ∥∞ over the whole interval: the theorem          the plus sign for an odd one.
says nothing about profiles singular at x = 0, and that is
where the boundary picture breaks down (Sec. III C).               Proposition 7 (Leading terms of the other orders). Let
                                                                   f ∈ C 3 ([0, 1]) with f¯ > 0. Then Eqs. (14) and (15) hold,
                                                                   and for decreasing f so does Eq. (17).

                                                                   Proof. Write h = 1/M , xr = nr/M , and let∑︁pr (i) be the
                                                                   position of player i in round r, so that Gi = r<R f (xr +
         B.     Rotating, snake and fixed orders
                                                                   pr (i)h). Since T = M f¯ + O(1), an error O(h2 ) in the
                                                                   differences Gi − Gj is an error O(M         ∑︁ ) ′ in ∆. Fixed cy-
                                                                                                                  −3

  For the other orders, expand each round around its own           cle: pr (i) = i, so Gi ∑︁    − G0 = ih r f (xr ) + O(Rh2 ),
start, f ((nr + p)/M ) = f (xr ) + f ′ (xr ) p/M + O(M −2 )        and the Riemann sum r f ′ (xr ) = (M/n)[f (1) − f (0)] +
with xr = nr/M . The f (xr ) terms are shared equally.             O(1) gives Gi − G0 = i[f (1) − f (0)]/n + O(h), hence
In the fixed cycle player i always sits at p = i, so the f ′       Eq. (14). Rotating: pr (i)∑︁= (i − r) mod         ∑︁ n. Expand-
terms add up coherently:                                           ing to second order, Gi = r f (xr ) + h r f ′ (xr )pr (i) +
                                                                   h2
                                                                          r f (xr )pr (i) + O(Rh ). The first sum is common
                                                                       ∑︁ ′′             2              3
                                                                    2
                  (n − 1) |f (1) − f (0)|                          to all players. In the third, each player takes each posi-
     ∆C (M ) =                            + O(M −2 ).       (14)
                           f¯ M                                    tion once in every aligned block of n rounds, so the block
                                                                   sums differ by O(h3 ) between players, and the incomplete
                                                                   last block adds O(h2 ). Let R = Bn + q with 0 ≤ q < n.
In the rotating order the positions repeat in every block
                                                                   In block b < B, write f ′ (xbn+j              ′          ′′
                                                                                                       ∑︁ ) = f (yb ) + f (yb ) jnh +
of n rounds. A second expansion inside each block leaves
                                                                   O(h ) with yb = xbn ; since j pbn+j (i) = n(n − 1)/2 for
                                                                        2
a Riemann sum of f ′′ , i.e. a bulk term proportional to
                                                                   every i and j j pbn+j (i) = W (i), the block contributes
                                                                                   ∑︁
f ′ (1)−f ′ (0), plus the boundary term of the last q rounds:
                                                                   a common term  ∑︁ plus     f ′′ (yb ) nh W (i) + O(h2 ). The Rie-
                             [︂ f ′ (1) − f ′ (0)                  mann sum b<B f (yb ) = [f ′ (1) − f ′ (0)]/(n2 h) + O(1)
                                                                                           ′′
                n
     ∆R (M ) = ¯ 2 range                          W (i)            turns these into W (i)[f ′ (1) − f ′ (0)]/n +∑︁   O(h). In the last
               fM        i              n                   (15)   q rounds f ′ (xr ) = f ′ (1) + O(h) and
                                ]︂                                                                                     j<q pBn+j (i) =
               + f ′ (1) Pq (i) + O(M −3 ),                        Pq (i), which gives the term f (1)Pq (i). Collecting, Gi =
                                                                                                          ′

                                                                   γ + h{W (i)[f ′ (1) − f ′ (0)]/n + f ′ (1)Pq (i)} + O(h2 ) with γ
                                                                   common, hence Eq. (15). Snake: with c = (n − 1)/2
with W (a) = j<n j ((a − j) mod n). In the snake order
               ∑︁
                                                                   and yr = xr + ch, player i sits at c + (−1)r ui , so
consecutive rounds reverse each other. With ui = i−(n−             Gi = r f (yr ) + ui h r (−1)r f ′ (yr ) + i2
                                                                          ∑︁                  ∑︁                     u2 h2 ∑︁     ′′
                                                                                                                               r f (yr ) +
1)/2, player i sits at position (n−1)/2+(−1)r ui of round
                                                                   O(Rh    3
                                                                             ). For φ ∈ C , pairing consecutive terms gives
                                                                                              2
r. Expanding f around the middle of each round, the                              r
                                                                                   φ(r/R) = 12 [φ(0)+s φ(1)]+O(1/R) with s =
                                                                   ∑︁
                                                                            (−1)
terms odd in ui alternate in sign from round to round,                r<R

and their sum over rounds reduces to the two ends of               −(−1) (Boole summation
                                                                            R
                                                                                                       at lowest order), and the Rie-
                                                                   mann sum gives r f ′′ (yr ) = (M/n)[f ′ (1)−f ′ (0)]+O(1).
                                                                                       ∑︁
the game (Boole summation); the terms even in ui are
                                                                                                                  u2
Riemann sums, i.e. bulk terms, and the one of order um    i
                                                                   Hence Gi = γ +h{ u2i [f ′ (0)+sf ′ (1)]+ 2ni [f ′ (1)−f ′ (0)]}+
is proportional to f (m−1) (1)−f (m−1) (0) at leading order.       O(h2 ), the order-h part of Eq. (16). For decreasing f ,

                                                                                                                                                                7

                                (a) f(x) = e −x , n = 3                                           (b) Prouhet, n = 3: end-of-game order j
                                                                                           100
                        10−1

                                                                                          10−2
                        10−3
worst-case spread Δ ∗




                        10−5                                                              10−4


                        10−7             fixed cycle                                      10−6
                                                                                                                                                         M −2
                                         rotating
                        10−9             snake                                            10−8
                                         Prouhet                                                          e −x (j = 1)                                   M −3
                        10−11            Prouhet, R multiple of n                                                2
                                                                                                          (1 − x) (j = 2)
                                                                                          10−10
                                         Prouhet, R multiple of n 2                                       (1 − x)3 (j = 3)                               M −4
                        10−13
                                101                       102                 103   104           101                    102               103     104
                                                                number of picks M                                              number of picks M


FIG. 4. Worst-case spread ∆∗ (M ) over stopping times, in windows of game lengths (M/2, M ]. (a) f (x) = e−x , n = 3: fixed
cycle, rotating, snake and Prouhet orders (slopes −1, −2, −2, −2), and the Prouhet order with the number of rounds a multiple
of n and of n2 (slopes −3, −4). (b) Prouhet order, n = 3, profiles whose first non-vanishing derivative at the end of the game
has order j = 1, 2, 3; gray lines show the slopes −(j + 1) of the boundary law, Eq. (12).


|f ′ (0) + sf ′ (1)| ≥ |f ′ (1) − f ′ (0)| ≥ 2c|f ′ (1) − f ′ (0)|/n, so                      5. When f ′ (0) = f ′ (1) = 0 the leading terms of the
this quadratic in ui is monotonic on [−c, c]; its range is                                       rotating and snake orders vanish too, and all three
c |f ′ (0) + sf ′ (1)| h, which is Eq. (17).                                                     orders reach M −3 ; the profile (1 + cos πx)/2 is an
                                                                                                 example, and there the snake is by far the best (see
   The h2 terms of Eq. (16) follow in the same way from                                          below).
the next terms of the Euler–Maclaurin and Boole formu-
las; we checked them numerically (below).                                                     Profiles symmetric about the middle of the game. If
   Equations (13)–(17) agree with the exact computations                                  f (x) + f (1 − x) is constant, as for (1 + cos πx)/2 or 1 − x,
for n ≤ 10 and the profiles 1−x, e−x and e−5x : the worst                                 every odd derivative of f takes the same value at both
cases over R ∈ (2048, 4096] match to within 5 × 10−4 for                                  ends, so every bulk term of the snake order vanishes, at
the fixed, rotating and snake orders and to within 6×10−3                                 all orders; only the boundary terms of Eq. (16) remain.
for the Prouhet order, except for the Prouhet order with                                  For the cosine profile, in addition, f ′ (0) = f ′ (1) = 0 and
e−5x at n ≥ 7, which is still pre-asymptotic there (ratios                                f ′′ (1) = −f ′′ (0) = π 2 /2, which leaves
1.12 and 1.72 for n = 7, 10; see Table I for the origin
of the slow convergence). Figure 4 shows the resulting
                                                                                                                        {︄
                                                                                                                π2        n(n − 1), R even,
scaling for n = 3. They imply:                                                                     ∆S (M ) =          × 2                           (18)
                                                                                                               2M  3
                                                                                                                          c − u2min , R odd,
                        1. The fixed cycle is O(M −1 ), the other three orders
                           are O(M −2 ) for generic profiles.                             up to a relative correction O(1/M ), with c = (n − 1)/2
                                                                                          and u2min = 0 for odd n, 1/4 for even n. The coeffi-
                        2. The Prouhet order has no bulk term: its leading                cient grows like n2 . For the Prouhet order the same
                           coefficient involves only f ′ (1). When the values             profile has ℓ∗ = 2 unless n3 | M , and Eq. (12) gives
                           flatten out at the end of the game (f ′ (1) = 0) it            nπ 2 I2 (M )/(2M 3 ), so the snake wins by a factor of order
                           gains a full order, ∆P ∼ M −3 , while the rotating             I2 /(n−1), which grows like n3 (Table I). Numerically, the
                           and snake orders keep their M −2 bulk term when-               worst-case snake spread over R ∈ (2048, 4096] is smaller
                           ever f ′ (0) ̸= 0.                                             than the Prouhet one by factors of 4 to 800 for n = 2 to
                        3. Fixing the number of rounds to a multiple of nj                10, and smaller than the rotating one by factors of 1 to
                           raises ν and, by Eq. (12), the Prouhet exponent to             80 (over R ∈ (256, 512], the window of Fig. 6, the factors
                           at least j + 2. The rotating and snake orders do               are 4 to 860 and 1 to 76.5). Eq. (18) matches the exact
                           not benefit, since their bulk term does not depend             spread to within 1/M for n ≤ 10 and R ≤ 2048, and
                           on M mod nj .                                                  Eq. (16) matches the exact gains of e−x , e−5x and the
                                                                                          cosine profile with an error O(M −3 ).
                        4. For linear values (f ′ (0) = f ′ (1)) the Prouhet and             For odd R there is more: the gains of players i and n −
                           rotating orders coincide at leading order, and the             1 − i are then exactly equal, so for n = 2 the snake order
                           snake is better for n ≥ 4: the worst-case ratio is             is exactly fair (the spread computed is at the rounding
                           (n − 1)/⌊n2 /4⌋.                                               level, 10−19 ).

                                                                                                                            8

Proposition∑︁ 8 (Mirror players). Let R be odd and             Proof. Take a block of b rounds starting at pick m and
f (x) = a + m bm cos(mπx), a finite sum over odd m <           write w(m + t) = w(m) + t [w(m + 1) − w(m)] + ρt with
R. Then the snake order gives Gi (M ) = Gn−1−i (M ) for        |ρt | ≤ 21 t2 C(m + 1)β−2 . Every player gets b picks in the
every i.                                                       block, so the first term contributes equally to all; the
                                                               values of t a player gets add up to nb(b − 1)/2 plus the
Proof. Let d(k) be the indicator of player i minus that        player’s sum of positions, which is the same for all by
of player n − 1 − i at pick k. Moving one round for-           balance. The block therefore adds at most (bn)3 C(m +
ward swaps the two players, so d(k + n) = −d(k): d             1)β−2 to any Zi − Zj . These contributions are summable
has period 2n and contains only the harmonics eiπjk/n          for β < 1, which gives the limits, and their tail beyond M
with
∑︁ j odd. Every round contains both players, so                is O(M β−1 ), as is the contribution of an incomplete last
   k<M d(k)   = 0, which removes a. For the cosine terms       block, whose picks differ by at most bn C M β−1 within
we need            iπk(j/n±m/M )
                                 , a geometric sum whose       a round. For the regular part, the same∫︁ argument with
          ∑︁
             k<M e
ratio is not 1 (because 0 < jR ± m < 2M ) and whose M -                                                       y+τ
                                                               fr (y + τ ) − fr (y) − τ fr′ (y) bounded by τ y |fr′′ | gives a
th power is eiπ(jR±m) = 1 (because jR and m are both           total of at most (bn)2 ∥fr′′ ∥1 /M , and the incomplete block
odd). Every such sum vanishes.                                 adds O(bn∥fr′ ∥∞ /M ).
  The finiteness of the sum matters: 1 − x has infinitely         The spread is ∆ = n (maxi Gi − mini Gi )/T , so for
many odd harmonics, the ones with m near jR alias, and         every balanced order its exponent is set by aM and by the
the snake order is not exactly fair for linear values.         total T alone: by the type of singularity, not by the order,
                                                               which only sets the constant Kσ [w]. (The proposition
                                                               says nothing about orders that are not balanced, apart
        C.    Profiles singular at the first pick              from the fixed cycle below. A balanced order could beat
                                                               the exponent only by making Kσ [w] vanish, which needs
   The expansion (9) assumes f smooth on the whole of          an order tuned to w; the behind-first rule of Sec. III D
[0, 1]. When the values change on the scale of a single        is tuned to the values in this sense.) This gives, with
pick at the start of the game, the first picks dominate        0 < β < 1 in the first line,
instead. We write the values as                                               ⎧
                                                                              ⎪
                                                                              ⎪ |A|/(f¯M 1+β ), f = f (0) + Axβ + . . . ,
                                                       (19)                                      exp. order stat.,
                                                                              ⎪
                vk = aM w(k) + fr (k/M ),                                       1/M,
                                                                              ⎪
                                                                              ⎪
                                                                              ⎪
                                                                              ⎪
                                                                              ⎨(1 − α) M α−1 , (k + 1)−α , α < 1,
                                                                              ⎪
where fr ∈ C 1 ([0, 1]) with fr′′ ∈ L1 (0, 1) is the regular     ∆ ≃ nKσ ×
                                                                                1/ ln M,         (k + 1)−1 ,
part, and the singular part w, a function of the pick in-
                                                                              ⎪
                                                                              ⎪
                                                                              ⎪
                                                                                1/ζ(α),          (k + 1)−α , α > 1,
                                                                              ⎪
dex, has differences |w(k + 1) − w(k)| ≤ C(k + 1)β−1
                                                                              ⎪
                                                                              ⎪
                                                                              ⎪
and second differences |w(k + 2) − 2w(k + 1) + w(k)|                                             Pareto(a) order stat.,
                                                                              ⎪
                                                                              ⎩ a−1 1/a−1
                                                     √
                                                          ≤                       a M       ,
C(k + 1) √
          β−2
               for some β < 1. Examples: e         −5 x
                                                        has                                                            (21)
w(k) = k, aM = −5M −1/2 and β = 12 . The expected              The fixed cycle differs only for β ≥ 0. For β < 0 the
order statistics of M exponential draws are vk = HM −Hk        differences of w are summable without any pairing, so it
(H the harmonic numbers), so w = Hk , aM = −1 and              obeys Eq. (20) with its own constant. For β = 0 with
β = 0. For the scale-free values (k + 1)−α , aM = 1 and        w(k + 1) − w(k) ∼ 1/k its range grows like n−1  n ln M , so
β = −α. For the order statistics of a Pareto law with          ∆C ∼ (n−1) ln M/M . For 0 < β < 1 it keeps the regular
tail index a > 1, vk = aM Γ(k + 1 − 1/a)/Γ(k + 1) with         law (14).
aM = Γ(M + 1)/Γ(M + 1 − 1/a) ∼ M 1/a , so β = −1/a.               These formulas explain the √ exponents measured in Ta-
   We call an order balanced if, for some b, every aligned     ble II: −1.45 to −1.48 for e−5 x against −1.5 for all bal-
block of b rounds gives all players the same sum of po-        anced orders, −1.0 for the fixed cycle; −1.00 for expo-
sitions. The rotating and Prouhet orders are balanced          nential order statistics against −0.87 for the fixed cycle,
with b = n (each player takes each position once; for the      the local slope of ln M/M ; and −0.13 to −0.15 (−0.11
Prouhet order this follows from the Remark in Sec. II A);      to −0.16 for n = 2 to 10), the local slope of 1/ ln M    √
                                                                                                                          ,
the snake is balanced with b = 2; the fixed cycle is not       for 1/k and every order. The measured slopes for e−5 x
balanced.                                                      fall short of −1.5 because the corrections in Eq. (20) are
                                                               of relative order M β−1 = M −1/2 . We computed Kσ for
Proposition 9 (Lattice   constant). For a balanced or-         every case of Eq. (21) with α ∈ { 21 , 1, 2} and a = 1.5,
                                                               for n ∈ {2, 3, 5, 10} and the four fixed orders. The ex-
                 ∑︁
der let Zi (M ) = k<M, σ(k)=i w(k). The limits Dij =
limM →∞ [Zi (M ) − Zj (M )] exist, and with Kσ [w] =           act range divided by |aM |Kσ is within 2 × 10−4 of 1 at
maxi,j Dij ,                                                   R =√4096 for every balanced order and every case except
                                                               e−5 x . There it is 0.976 to 0.983 for the rotating and
  max Gi − min Gi = |aM | Kσ [w]                               snake orders, and it halves its distance to 1 each time R
   i        i                                                  grows by 4, as expected; for the Prouhet order it is 0.9993
                   + O |aM |M β−1 + O(M −1 ).          (20)    to 1.004. For the fixed cycle at β < 0 the convergence is
                       (︁        )︁

                                                                                                                                    9

slower, with relative corrections O(M β ) (0.992 to 0.996             the rule acts once per round, for any n. Started after
for (k+1)−1/2 ). The constants Kσ of the balanced orders              a wrong prefix, the greedy duel does not return to the
differ by up to a factor of 1.3. None is the smallest √in             Thue–Morse order: it cancels the low moments of the
every case: the Prouhet order has the smallest for e−5 x              advantage and then repeats a single Thue–Morse block,
and for n = 2, the snake for most of the other cases.                 whose length, a power of 2, is bounded by 4k+1 for a
   No order can do better than its first round allows. Let            prefix of k shots [41], so the sequence keeps a memory of
player a pick first in round 0 and player b last, so that             its start. The behind-first rule acts on the realized gains
Ga − Gb = v0 − vn−1 after that round. In round r ≥ 1                  instead, and once its catch-up phase ends the final spread
the gap can shrink by at most vnr − vnr+n−1 , so                      no longer depends on the first picks (Proposition 12 be-
                                                                      low). Behind-first and catch-up rules for shootouts are
Proposition 10 (Round bound). For every order in                      compared in Ref. [16], which finds that they give the same
which each player picks once per round, adaptive or not,              winning probabilities in its model. With common values
                                                                      known before the game, the sequence of turns the rule
                                         R−1
                                         ∑︂    (︁                )︁   produces is determined by the values and could be writ-
max Gi − min Gi ≥ (v0 − vn−1 ) −                    vnr − vnr+n−1 .   ten down in advance: it is then a fixed order tuned to the
  i          i
                                         r=1
                                                                      values, and this is how it escapes Proposition 9. What
                                                               (22)
                                                                      the rule adds is that it needs no advance knowledge of
   For values scaled with the game, vk = f (k/M ) or β ≥              the values, only of the gains so far, which is what counts
0, the right-hand side is negative for large M and the                when the values are random (Sec. IV C) or revealed round
bound is empty. For scale-free and heavy-tailed values                by round (Sec. IV D). Let Dr be the range of the gains
it is not: for (k + 1)−1 , (k + 1)−2 and Pareto(1.5) order            after r rounds and δr = vnr − vnr+n−1 the spread of the
statistics it is positive for every n we tried (2, 3, 5, 10), and     values of round r.
for (k + 1)−1/2 when n ≥ 3. Then no round-based order,
                                                                      Lemma 11 (Contraction). Under the behind-first rule
adaptive or not, beats the scaling of Eq. (21); for 1/k
                                                                      Dr+1 ≤ max(Dr , δr ), and for n = 2, Dr+1 = |Dr − δr |.
the spread decays only like 1/ ln M whatever such order
is used. The bound can be attained. Take the adaptive                 Proof. Sort the players by gain, g1 ≤ · · · ≤ gn ; they
behind-first rule, in which the players of each round move            receive w1 ≥ · · · ≥ wn . For j < k the new difference is
in increasing order of their current gain. For n = 2 it               (wj −wk )−(gk −gj ), a difference of two numbers in [0, δr ]
attains the bound whenever its catch-up phase lasts to                and [0, Dr ]. For n = 2 the only pair is j = 1, k = 2.
the end of the game (Proposition 12 below). Numerically,
at R = 1024 it attains the bound exactly for (k+1)−2 , for               Hence DR ≤ maxr δr : for any profile with bounded
(k + 1)−1 at n ≤ 5 and for Pareto(1.5) at n ≤ 3, and to               slope, the rule is never worse than ∆ ≤ n(n −
within 0.4% for the remaining n; for (k + 1)−1/2 it stays             1)∥f ′ ∥∞ /(f¯M 2 ), whatever the interior of the profile does.
7 to 32% above the bound. Where the bound is empty,                   For two players the dynamics is explicit.
the behind-first rule does far better than the four fixed
orders: at R =√1024 its range of gains is 10−5 against 0.07           Proposition 12 (Catch-up and lock, n = 2). (i) While
to 0.11 for e−5 x , 5 × 10−7 to 8 × 10−4 against 0.6 to 2.4           Dr > δr , Dr+1 = Dr − δr : the leader’s margin is worn
for exponential order statistics, and 5 × 10−13 against 0.2           down by the within-round differences. If this lasts to the
for (k + 1)−1/2 at n = 2. The next subsection explains                end of the game, DR equals the round bound (22), which
why.                                                                  is therefore attained. (ii) If Dr ≤ δr−1 then Dr+1 ≤
                                                                      max(δr , δr−1 − δr ). In particular, if Dr1 ≤ δr1 −1 and
                                                                      δr−1 ≤ 2δr for all r ≥ r1 , then Dr ≤ δr−1 for all r ≥ r1 ,
                 D.   The behind-first rule                           and the final range is at most vM −2 − vM −1 .
                                                                      Proof. (i) is Lemma 11, and summing it from r = 1,
   The behind-first rule was proposed by Anbarci, Sun                 where D1 = v0 − v1 , gives Eq. (22) with equality. (ii)
and Ünver for penalty shootouts between two teams: the                If Dr ≤ δr , then Dr+1 = δr − Dr ≤ δr . Otherwise
team that is behind kicks first in the next round [15]. We            Dr+1 = Dr − δr ≤ δr−1 − δr , which is at most δr when
use its natural N -player version, in which the players of            δr−1 ≤ 2δr .
each round pick in increasing order of their current gain,
ties broken by index; this tie rule is ours (the shootout               For a smooth profile, D1 = δ0 and δr ≃ |f ′ (xr )|/M
versions alternate or mirror the order when the score is              changes slowly, so the gap locks at once and the fi-
tied [14, 16]). It needs the gains to be public and is a rela-        nal range is vM −2 − vM −1 ≃ |f ′ (1)|/M : ∆BF ≲
tive of the catch-up rule [14], which looks only at the pre-          2|f ′ (1)|/(f¯M 2 ), the boundary law of the Prouhet order
vious round, and of the game Catch-Up, in which a player              for ν = 1. When f ′ (1) = 0 the condition δr−1 ≤ 2δr fails
keeps picking until their score reaches the opponent’s [40].          only in the last few rounds, and the     final range is still of
                                                                                                        −ℓ∗
For two players picking one at a time, Cooper and Dutle               the order of the last δr , i.e. M
                                                                                                      √     . The  singular start of
showed that the greedy rule “the player less likely to win            the game drops out: for e−5 x and for exponential or-
moves next” produces the Thue–Morse order [17]; here                  der statistics, the condition fails only in the first rounds,

                                                                                                                                                            10

                        (a) e −5√ x , n = 3                                                        order statistics, as explained below. The transients
                                                                                                                                              √         can
                                                                                                   be long: the slope of −4.6 measured for e−5 x in Table II
                                                                                                   belongs to its catch-up phase. For convex profiles we
                 10−2                                                                              prove below (Theorem 14) that
range of gains




                                                                                                               n (vM −n − vM −1 )   n(n − 1) |f ′ (1)|
                 10−4                                                                                 ∆∗BF ≃                      ≃                    ,   (23)
                                                                                                                       T                f¯ M 2
                 10−6                                                                              and it matches the worst case over R ∈ (512, 1024] for
                                                                                                   e−x to four digits for every n ≤ 7. Compared with the
                 10−8                           lock                                               worst case of the Prouhet order, n⌊n2 /4⌋|f ′ (1)|/(f¯M 2 ),
                                                                                                   the ratio is (n − 1)/⌊n2 /4⌋: the two are equal for n ≤ 3,
                        (b) exponential order statistics, n = 3                                    and the behind-first rule is better by a factor of about
                                                                                                   n/4 for larger n. The two orders respond differently to
                  100
                                                                                                   the number of rounds. When R is a multiple of n, the
                                                                                                   Prouhet order gains a full power of M for every n. The
range of gains




                 10−1                                                                              behind-first rule gains instead at every even R, for any
                                                                                                   n; for odd n the multiples of n include odd R, which
                 10−2                                                                              set the worst case (for e−x at n = 3, 5, 7 its worst case
                                                                                                   over multiples of n is unchanged). The reason is that,
                 10−3
                                                                                                   once the gains are nearly tied, the rule pairs consecutive
                                                       lock                                        rounds as the snake does.

                         100                    101                         102              103   Proposition 13 (Pairs of rounds). Let g1 ≤ · · · ≤ gn be
                                                              round r                              the gains before round r and w1 ≥ · · · ≥ wn its values,
                                                                                                   and suppose that gj+1 − gj < wj − wj+1 for every j; this
                                  Prouhet, Dr                    behind-first, Dr , odd r
                                                                                                   holds in particular if Dr < γr , the smallest gap between
                                  round spread δr                behind-first, Dr , even r
                                                                                                   consecutive values of round r. Then Dr+1 = δr −Dr , and
                                                                                                   the players pick in round r+1 in the reverse of their order
FIG. 5. Catch-up and lock under the behind-first rule, n =                                         in round r. The player in position j of round r receives
3, one game of R = 1024 rounds. Range of the gains Dr                                              sj = vnr+j−1 + vnr+2n−j over the two rounds, and s1 −
after r rounds under the behind-first rule (after odd and after                                    sn = δr −δr+1 . If the values of the two rounds are convex
even rounds, drawn apart because the rule pairs consecutive                                        (non-negative second differences), Dr+2 ≤ max(Dr , δr −
rounds), the spread δr of the values of round r, and Dr under                                      δr+1 ); if they are concave, Dr+2 = Dr + δr+1 − δr .
the Prouhet order. The dotted line marks the round     √ from
which Dr ≤ δr−1 holds to the end. (a) f (x) = e−5 x ; (b)                                          Proof. Here wj = vnr+j−1 . For j < k, (gj + wj ) − (gk +
expected order statistics of exponential values.                                                            ∑︁k−1
                                                                                                   wk ) =       i=j [(wi − wi+1 ) − (gi+1 − gi )] > 0, so after
                                                                                                   round r the order by gain is reversed: the largest gain is
                                                                                                   g1 + w1 , the smallest gn + wn , so Dr+1 = δr − (gn − g1 );
and the catch-up phase      ends early because r δr soon
                                                ∑︁                                                 and the player in position j takes position n + 1 − j in
                      √
exceeds D1 (for e−5 x , D1 → 0 while r δr is of ∑︁
                                          ∑︁
                                                     order                                         round r + 1, with value vn(r+1)+n−j . Then sj − sj+1 =
1; for exponential order statistics, D1 = 1 while r δr                                             (vnr+j−1 −vnr+j )−(vnr+2n−j−1 −vnr+2n−j ) is a difference
grows like ln M ). The rule then reaches the boundary                                              of first differences taken symmetrically about the middle
law M −2 where every fixed order is stuck at M −(1+β) .                                            of the two rounds: it is ≥ 0 for convex values and ≤ 0 for
The round bound of Proposition 10 is the opposite case,                                            concave ones, and the sum over j gives s1 − sn . In the
where the catch-up phase never ends. Figure 5 shows the                                            convex case s is ordered opposite to g and the argument
two phases in one game of 1024 rounds for n = 3: the                                               of Lemma 11 gives the bound; in the concave case both
margin√of the first picks is worn down within 7 rounds                                             are ordered the same way, and the ranges add.
for e−5 x and within 12 for exponential order statistics,                                            Applied to every pair of rounds from D0 = 0, the
after which Dr stays at or below δr−1 and ends at 10−5                                             proposition gives the law for convex profiles.
and 3 × 10−4 , while under the Prouhet order the range
settles within a few rounds at 0.08 and 1.1, about 70%                                             Theorem 14 (Behind-first, convex values). Let the val-
of its value after the first round, and stays there.                                               ues be convex, and let η = maxq (δ2q − δ2q+1 ). If η < γr
                                                                                                   for every round r, then for every R
   For n ≥ 3 Lemma 11 alone gives only DR ≤ maxr δr ,
but the same picture holds numerically. Over every R ∈                                              DR ≤ η,                                       R even,
(512, 1024] and for n ∈ {2, 3, 5, 10}, the worst case of                                                                                                  (24)
                                                                                                    DR = δR−1 − DR−1 ∈ [δR−1 − η, δR−1 ],         R odd.
DR /(v
    √ M −n
             − vM −1 ) is 0.997 to 1 for 1 − x, e−x , e−5x and
e −5 x
       , and 1 to 1.33 for (1−x)2 , whose gaps vanish at the                                       For vk = f (k/M ) with f ∈ C 2 ([0, 1]) convex and f ′ < 0,
end; it is smaller for concave profiles and for exponential                                        γr ≥ min |f ′ |/M and η ≤ n(n − 1)∥f ′′ ∥∞ /M 2 , so the

                                                                                                                           11

hypothesis holds for M > n(n − 1)∥f ′′ ∥∞ / min |f ′ |, and     n−k +1 players have equal gains and the others lie above
∆BF = n(n − 1)|f ′ (1)|/(f¯M 2 ) + O(M −3 ) at odd R and        them at e, . . . , (k − 1)e.
O(M −3 ) at even R. In particular Eq. (23) holds.
                                                                Proof. In increasing order of gain the i-th player receives
Proof. By induction over pairs, starting from D0 = 0 ≤ η        w1 −(i−1)e. The k tied players end at w1 , w1 −e, . . . , w1 −
(convex values make δr non-increasing, so η ≥ 0). If            (k − 1)e above their common gain, and the player at
D2q ≤ η < γ2q , Proposition 13 gives D2q+1 = δ2q − D2q          height (i − k)e, i > k, ends at w1 − (k − 1)e, the same for
and D2q+2 ≤ max(D2q , δ2q − δ2q+1 ) ≤ η. For the profile        all of them and for the k-th tied player.
bounds, every gap vk − vk+1 is |f ′ (ξ)|/M for some ξ, and         The staircases with k and n + 1 − k tied players there-
δr − δr+1 is a sum of n − 1 differences between first differ-   fore alternate, with Dr + Dr+1 = (n − 1)e = δr . The
ences n picks apart, each at most n∥f ′′ ∥∞ /M 2 . Finally      pair k ∈ {1, n} is the lock of Theorem 14 (D alternating
δR−1 = vM −n − vM −1 = (n − 1)|f ′ (1)|/M + O(M −2 ) and        between 0 and δ); at the other end, k = (n + 1)/2 is a
T = M f¯ + O(1).                                                fixed point for odd n, with D = δ/2 at every round, and
   The sufficient condition η < γr is conservative: in the      k = n/2, n/2 + 1 alternate for even n, with D alternat-
runs above it is needed only at the even rounds, where          ing between 2(n−1)
                                                                                 n−2
                                                                                      δ and 2(n−1)
                                                                                                 n
                                                                                                      δ. The worst case over
it holds at every round for e−x and e−5x , n = 3, 5, 7,         stopping times, max(Deven , Dodd ), is δ in the lock and
even at values of M below the threshold of the theorem.         about δ/2 in the central staircase. Which staircase the
Numerically the even-R range is also smaller than η: it is      rule settles in depends on how the game starts. The three
0.62 to 1 times the end value n(n−1)|f ′′ (1)|/M 2 , not the    regimes all occur. Within one game of 1024 rounds,    √ the
maximum over the game, so the gap at the level of pairs         rule plays the snake in every round for 1 − x2 , 1 − x
locks to the current δr − δr+1 , as in Proposition 12. For      and, although its second half is convex, for (1+cos πx)/2;
linear values δr is constant, η = 0, and the rule is exactly    it locks from the tied start, with D near zero at even
fair at every even R, for every n. In its locked phase the      rounds, for 1 − x, e−x , e−5x and (1 − x)2 . The profiles
behind-first rule is a snake whose direction, at the start      that are singular at the√first pick leave the catch-up phase
of each pair of rounds, is set by the current gains. For        in other states: for e−5 x the lock with the opposite par-
odd n, both orders gain when R is a multiple of 2n.             ity at n = 2, 3 and the central staircase at n = 5, 10
   Concave values and staircases. For concave values the        (sorted gaps 0, 0, e, e and 04 , e5 ), and for exponential or-
rule is the snake itself.                                       der statistics staircases at n ≥ 3. Over all game lengths
                                                                the worst case is set by the games that end    √ in the lock,
Proposition 15 (Concave values). If the gaps vk − vk+1          which is why it stays at 0.997 to 1 for e−5 x although its
are positive and increase strictly with k, then for every n     median is 0.5 for n ≥ 3. For the concave profiles √ it is the
and M the behind-first rule plays the snake order: every        snake’s: 0.50 for 1 − x2 and 0.65 to 0.71 for 1 − x; for
round is played in the reverse of the previous  one. Hence      exponential order statistics it is 0.50 to 0.86 at n ≥ 3; for
                                                                the cosine profile it is 1/(n + 1) of the last round’s spread
                                       ∑︁
Dr+1 = δr − Dr for every r, D2q = p<q (δ2p+1 − δ2p ),
and the spread is that of the snake, Eq. (17).                  (Proposition 17 below). So Eq. (23) is an upper envelope,
                                                                up to a factor of at most 1.33 when the gaps vanish at the
Proof. Let x(r) be the gaps of the sorted gains before          end of the game: the rule does no worse than the end-of-
round r and e(r) those of its values, ej (r) = vnr+j−1 −        game law, and better where the values are concave or the
vnr+j . We show xj (r) < ej (r) for all j and r. It holds       game ends in a staircase. Proposition 15 does not cover
at r = 0, where x = 0 < e. If it holds at round r,              the cosine profile, whose gaps decrease in its second half,
Proposition 13 applies, the order is reversed, and the          but its gaps are a sampled sine, which allows an exact
new gaps are xk (r + 1) = en−k (r) − xn−k (r) ≤ en−k (r) =      treatment.
vnr+n−k−1 − vnr+n−k , which is smaller than ek (r + 1) =
vn(r+1)+k−1 − vn(r+1)+k because the gaps increase and           Proposition 17 (Cosine values). Let vk = [1 +
n(r + 1) + k − 1 > nr + n − k − 1.                              cos(kϕ)]/2 with ϕ = π/M and M = nR, R ≥ 2. For
                                                                every n and R the behind-first rule plays the snake order.
  For a smooth concave profile the two parities give            At even R the final range is
DR ≃ (n − 1)(|f ′ (1)| ∓ |f ′ (0)|)/(2M ), the two signs of                                         n−1
Eq. (17); for 1 − x2 , with f ′ (0) = 0, both are half of                              2 sin2 (ϕ/2) ∑︂
                                                                               DR =                    sin mϕ,
δR−1 .                                                                                    sin nϕ m=1
  In every regime met so far, then, Dr + Dr+1 = δr :                                                                     (25)
                                                                              DR     1
the rounds alternate between the two parities, and the                            =     + O(M −2 ),
regimes differ only in how the sum is split between them.                    δR−1   n+1
A third split appears for linear values within a round.         and at odd R, DR /δR−1 tends to (n − 1)/[4n(n + 1)] for
                                                                odd n and to (n − 2)/[4(n2 − 1)] for even n, so that the
Proposition 16 (Staircases). Let the values of round r
                                                                worst case over R is 1/(n + 1) of the last round’s spread.
be equally spaced, wj = w1 − (j − 1)e, and suppose that
before the round k players have equal gains and the others      Proof. The gaps are dk = vk − vk+1 = sin(ϕ/2) sin[(k +
                                                                2 )ϕ]. Label the players by their position in round 0, let
                                                                1
lie above them at e, 2e, . . . , (n−k)e. Then after the round

                                                                                                                             12

them play the snake, and let ∆j (q) = Gj+1 − Gj after                In every case tested, R ∈ (512,   √ 1024], n = 2,23, 5,−x
                                                                                                                             10
2q rounds. Each pair of rounds p adds d2np+2n−j−1 −              and the profiles
                                                                            √
                                                                                     1 − x,  1 − x 2
                                                                                                     ,  1 − x,  (1 − x) , e    ,
d2np+j−1 = 2 sin(ϕ/2) sin[(n − j)ϕ] cos[(2np + n − 21 )ϕ],       e−5x , e−5 x , the cosine and exponential order statistics,
and the sum of these cosines in arithmetic progression           C = 4/3 suffices; the largest ratio, 1.33, is that of (1−x)  2
                                                                                                                           √
gives                                                            at n = 2. Open are n ≥ 3 with a singular part (e        −5 x
                                                                                                                               ,
                                                                 exponential order statistics), where the end of the catch-
           2 sin(ϕ/2) sin[(n − j)ϕ]
∆j (q) =                            sin(nqϕ) cos[(nq − 12 )ϕ],   up phase is proved only for n = 2; convex profiles with
                    sin nϕ                                       f ′ (1) = 0, for which the hypothesis of Theorem 14 fails at
which is non-negative for 2q ≤ R, since nqϕ ≤ π/2. Be-           the end of the game; and profiles that are neither convex
fore every even round the gains therefore increase with j,       nor concave. The restriction β ≥ 0 is needed: for the
and the rule, with ties broken by index, plays the round         scale-free and heavy-tailed values of Sec. III C the round
in the order of the snake. Before round 2q + 1 the gains         bound (Proposition 10) keeps the spread far above this
are Gj + v2nq+j−1 , and the rule reverses the order, as the      law.
snake does, exactly when they decrease strictly in j, that
is, when Fj (q) = d2nq+j−1 − ∆j (q) > 0 for 1 ≤ j ≤ n − 1
                                                                    E.    Aperiodic-sequence viewpoint: multipoles
and 2q ≤ R − 2. As a function of w = (2nq − 12 )ϕ, and
with λj = sin[(n − j)ϕ]/ sin nϕ > 0,
                                                                    The Prouhet order is the fixed point of the substi-
      Fj = sin ϕ2 sin(w + jϕ) − λj sin w + sin ϕ2 ,              tution a ↦→ a (a + 1) · · · (a + n − 1) (mod n), the n-
                 {︁                 [︁            ]︁}︁
                                                                 letter version of A ↦→ AB, B ↦→ BA (Lemma 1 with
which has the form K sin(w + ψ) − C with C =                     L = 1). Its substitution matrix is the all-ones matrix,
λj sin2 (ϕ/2) > 0, on the interval −ϕ/2 ≤ w ≤ π − (2n +          with eigenvalues n and 0, so the wandering exponent
2 )ϕ, whose length is less than π. At its ends,                  ω = ln |λ2 |/ ln λ1 of the letter counts is −∞: the case of
1

                                                                 bounded fluctuations in Luck’s classification of aperiodic
            Fj = sin ϕ2 sin[(j − 12 )ϕ],                         modulations [35, 36], as for Thue–Morse. Here this does
                 sin(ϕ/2) {︁                                     not tell the orders apart, since every order in which each
            Fj =             sin[(n + 12 )ϕ] sin jϕ              player picks once per round has letter counts within 1 of
                   sin nϕ
                                                                 k/n. What does is the moments of the “charge” density
                         − sin[(n − j)ϕ] sin ϕ2 ,
                                                 }︁
                                                                 ρi (k) = 1[σ(k) = i] − 1/n.
                                                                    We say that a block of B consecutive   ∑︁ pickss has mul-
both positive, because ϕ/2 < jϕ < π/2 and (n − j)ϕ <             tipole order a if its moments µs,i =        t<B t ρi (t) van-
(n + 12 )ϕ < π − (n − j)ϕ. Then K sin(w + ψ) > C > 0             ish for s < a and every player. Then, for an order
at both ends, so the interval lies within one half-period        made of aligned blocks of B picks with B | M and
of the sine, where Fj is concave; hence Fj > 0 on the            f ∈ C a+1 ([0, 1]), expanding f to order a inside each block
whole interval,
           ∑︁ and the rule plays the snake. At even              as in the proof of Proposition 9 gives
R, DR = j ∆j (R/2), which is Eq. (25); with δR−1 =
          ∑︁n−1
sin(ϕ/2) i=1 sin[(i+ 12 )ϕ], the ratio is 21 n(n−1)/[ 21 (n2 −                   1 ∑︂ (a) (︁ cB )︁
                                                                   Gi = γ +            f     M µa,i (c) + O(M
                                                                                                              −a
                                                                                                                 ), (26)
1)n] = 1/(n+1) to leading order. At odd R the last round                      a! M a c
is played in the order of the snake’s even rounds, and the
consecutive gains after it differ by ∆j − dM −n+j−1 =            with µa,i (c) the a-th moment of block c. Two cases follow.
(n − 2j)ϕ sin(ϕ/2)/(2n) + O(M −3 ); the gains thus form
                                                                     • Repeated blocks, µa,i (c) = µa,i :         the sum
a tent, of height (n − 1)2 /(8n) for odd n and (n − 2)/8
                                                                       is a Riemann sum, ≃              µa,i [f (a−1) (1) −
for even n in units of ϕ sin(ϕ/2), against δR−1 ≃ (n2 −
1)ϕ sin(ϕ/2)/2.                                                        f (a−1) (0)] M 1−a /(a! B), a bulk term, and
                                                                       ∆ ∼ M −a . The fixed cycle has a = 1 (B = n); the
  The tent is symmetric, Gi = Gn−1−i , as Proposition 8                rotating order (B = n2 ) and the snake (B = 2n)
requires of the snake at odd R, and for n = 2 the odd-R                have a = 2, which is the origin of the bulk terms
range vanishes.                                                        of Eqs. (14)–(17).
  The proofs cover two players (Proposition 12), convex
values with f ′ < 0 (Theorem 14), strictly concave values            • Random blocks, independent with E µa,i (c) the
(Proposition 15) and the cosine profile (Proposition 17).              same for every player: the sum is a random walk of
The numerical evidence suggests that the law holds be-                 M/B steps, and ∆ ∼ M −(a+1/2) . Random rounds
yond them.                                                             are random dipoles (a = 1, M −3/2 , the exponent
                                                                       measured in Table II); a random permutation per
Conjecture 18 (End-of-game law). Let the values be                     pair of rounds, reversed in the second, gives ran-
positive, decreasing and of the form (19) with β ≥ 0. For              dom quadrupoles (a = 2, M −5/2 ); a sequence of
every n ≥ 2 there is a constant C such that, for all large             aligned Prouhet blocks of nL picks, each with its
M , the behind-first rule gives DR ≤ C (vM −n − vM −1 ) at             labels shifted by a random amount, has a = L and
every R, so that ∆∗BF ≤ C n (vM −n − vM −1 )/T .                       gives M −(L+1/2) . The measured exponents agree

                                                                                                                                         13
                                                                            √
      with −(a + 21 ) to within 0.03 for a = 1, 2, 3 and                e−5 x fall slightly short of −3/2, because of the M −1/2 √
      n = 2, 3.                                                         corrections of Eq. (20). The behind-first rule on e−5 x
                                                                        is measured within its catch-up transient (Sec. III D).
The Prouhet order is the limit of this hierarchy: its
                                                                           The same agreement holds for n = 2 (largest deviation
aligned blocks of nL picks have multipole order L for ev-
                                                                        0.09). For n ≥ 4 two cases are still pre-asymptotic at
ery L, so no bulk term survives at any order (Theorem 5).
                                                                        these game lengths: the Prouhet order on e−5x , which
In the language of generating functions, the class sums
                                                                        shows a slope close to −3 instead of −2 because f ′ (1) =
of all polynomials of degree < a ∑︁   are equal on a block if
                                                                        −5e−5 is small and the crossover length of Remark 2 is
and only if, for m = 1, . . . , n − 1, t<B e2πimσ(t)/n z t has
                                                                        large, and, for n = 9, 10, the behind-first rule on expo-
a zero of order a at z = 1. For the Prouhet block,
                                                                        nential order statistics. All other exponents for n ≤ 10
                                  L−1                                   are within 0.31 of their predictions. The prefactors of the
                                  ∏︂ n−1    (︁ 2πim/n nj )︁d            fixed, rotating, snake and Prouhet orders agree with the
    ∑︂                                ∑︂
           e2πim sn (t)/n z t =               e      z       ,   (27)
    t<nL                          j=0 d=0
                                                                        leading-order formulas of Sec. III B to within 5 × 10−4
                                                                        for the fixed, rotating and snake orders and 6 × 10−3 for
and every factor vanishes at z = 1, which is Prouhet’s                  the Prouhet order at R ∈ (2048, 4096], with the same
theorem in three lines. The same structure appears in                   pre-asymptotic exception (the Prouhet order on e−5x for
periodically and randomly driven quantum many-body                      n ≥ 7).
systems. There, random sequences of n-th order multi-
poles of two unitaries, built recursively as Thue–Morse
blocks, have a Fourier transform that vanishes as the n-                                  B.    Profile classification
th power of the frequency and a prethermal lifetime that
grows as T −(2n+1) with the driving period T ; the Thue–                   Figure 6 summarizes which order is best for eleven pro-
Morse drive is the limit n → ∞, with a heating time that                files, grouped by the regimes of Sec. III, and n = 2 to 10,
grows faster than any power of the driving frequency,                   using the worst-case spread over R ∈ (256, 512]. Five
as (ω/g)C ln(ω/g) with g a typical energy scale [34, 42].               patterns follow from the theory. (i) The rotating order
In the turn orders above, random multipoles of order                    is never strictly best: in every cell the Prouhet order or
a give ∆ ∼ M −(a+1/2) , and the Prouhet order, the Zn                   the snake is at least as good. (ii) For smooth profiles
Thue–Morse sequence, removes the bulk at every order.                   with f ′ (1) ̸= 0 the choice between the Prouhet order and
What the two settings share is this structure: a gener-                 the snake is set by Eqs. (13) and (17), whose worst cases
ating function that is a product of factors vanishing at                differ by the factor 2⌊n2 /4⌋|f ′ (1)|/[(n − 1)|f ′ (0) + f ′ (1)|]:
z = 1, Eq. (27), and exponents counted by the multipole                 the Prouhet order wins by a factor that grows with the
order. What they do not share is the physics: a turn                    steepness of the profile (74 for e−5x at n = 2) and falls
order has no dynamics and no noncommuting operators,                    with n, and the snake takes over where the factor crosses
and no result passes from one setting to the other; the                 1: for linear values from n = 4 and for e−x from n = 7
parallel only organizes the exponents. The behind-first                 (a tie within 5% in Fig. 6, a clear lead from n = 8).
rule reaches the same end by feedback rather than by                    (iii) When the values flatten at the end the Prouhet or-
construction: its pairs of rounds are snake quadrupoles                 der wins by orders of magnitude (9 × 103 for (1 − x)3 at
whose orientation is set by the current gains, so that their            n = 2), because its exponent increases and the others’
moments do not accumulate (Proposition 13).                             does not. (iv) For the cosine profile, flat at both ends,
                                                                        the snake wins (Sec. III B): the runner-up, the rotating
                                                                        order, is worse by a factor that grows with n, from 2.7
              IV.     NUMERICAL RESULTS
                                                                        at n = 3 to 76.5 at n = 10, and the Prouhet order by 11
                                                                        to 860. (v) For profiles singular at the first pick the bal-
                 A.    Deterministic profiles                           anced orders share the exponent and differ only through
                                                                        Kσ : the factors are at most 1.9, and 11 of the 27 cells
   Figures 1–4 illustrate the orders, the trajectories of               are ties; for 1/k every cell but n = 2 is a tie. Panel (b)
the gains, the exact cancellation and the scaling of the                compares the behind-first rule with the best fixed order.
worst case. Table II collects the fitted exponents of the               It gains nothing for linear values and for the cosine pro-
worst-case spread ∆∗ (M ) over windows of game lengths                  file, where the snake is already as good, and nothing for
(M/2, M ] for n = 3, in the consumed convention with                    smooth profiles at n ≤ 3, where its law (23) coincides
R ≤ 4096 rounds for the polynomial profiles, computed                   with that of the Prouhet order. Its gain grows with n for
exactly, R ≤ 2048 for the others and R ≤ 1024 for the                   smooth and flat-end profiles, reaches 3×102 to 4×103 for
behind-first rule, next to the predictions of Sec. III. Every           the singular profiles, where it replaces M −(1+β) by M −2 ,
exponent agrees with its prediction to within 0.12, apart               and is only 6 to 30% for 1/k, where the round bound of
from the cases below, which Sec. III explains. Logarith-                Proposition 10 holds for every order. Measured curves,
mic laws (the fixed cycle on exponential order statistics,              the fantasy points of eleven NFL seasons, behave as the
every order on 1/k) show their local slopes, −0.87 for                  singular profiles do: the balanced orders are close and the
ln M/M and −0.13 for 1/ ln M . The balanced orders on                   behind-first rule is better by a large factor (Sec. IV G, Ta-

                                                                                                                            14


TABLE II. Exponents of the worst-case spread ∆∗ (M ), n = 3, consumed convention: measured slope (prediction of Sec. III).
“ln” marks a logarithmic law, ln M/M or 1/ ln M , whose local slope is shown; “tr” marks a slope measured within a transient,
here the catch-up phase of the behind-first rule, whose asymptote is given. Fits over the last four windows, up to R = 4096
rounds for the polynomial profiles (exact arithmetic), R = 2048 for the others and R = 1024 for the behind-first rule.

profile                  fixed           rotating             snake            Prouhet           random           behind-first
e−5x                  −1.00 (−1)        −1.99 (−2)          −1.99 (−2)        −2.10 (−2)       −1.44 (−3/2)       −1.98 (−2)
(1 − x)2              −1.00 (−1)        −2.00 (−2)          −2.00 (−2)        −2.96 (−3)       −1.54 (−3/2)       −2.96 (−3)
(1 − x)3              −1.00 (−1)        −2.00 (−2)          −2.00 (−2)        −4.00 (−4)       −1.52 (−3/2)       −3.97 (−4)
   √
e−5 x                 −1.02 (−1)       −1.45 (−3/2)        −1.45 (−3/2)      −1.48 (−3/2)      −1.38 (−3/2)      −4.60 (−2 tr)
exp. order stat.      −0.87 (ln)        −1.00 (−1)          −1.00 (−1)        −1.00 (−1)        −0.99 (−1)        −1.94 (−2)
(k + 1)−1             −0.13 (ln)        −0.13 (ln)          −0.13 (ln)        −0.13 (ln)        −0.13 (ln)        −0.15 (ln)



                                                                    anced orders agree with the predictions to within 0.11 for
TABLE III. Random values, n = 3, R = 2j : fitted exponents          every odd n; for even n the lengths R = 2j are multiples
of the systematic spread of the Prouhet order and of the fixed
                                                                    of n, and the Prouhet bias on uniform values falls below
cycle, with the prediction of Sec. III C for the balanced orders,
the exponent of the fluctuation scale σ, and the ratio ∆sys /σ
                                                                    the statistical error of the mean gains. The snake has no
for the Prouhet order at the largest game, M = 12288. Fits          systematic spread at all for the uniform and normal laws:
over the five largest games.                                        for even R it is a palindrome, σS (M − 1 − k) = σS (k), so
                                                                    every player’s picks pair up symmetrically about the mid-
                Prouhet, systematic       cycle   fluct.            dle of the game, and a profile with vk +vM −1−k constant,
values          pred.       fit            fit      σ    ratio      as for the expected order statistics of any symmetric law,
uniform          −2       −2.00           −1.00   −1.50 0.048       is shared exactly.
normal                    −0.95           −0.93   −1.07 3.5            How the bias compares with the fluctuations depends
exponential      −1       −1.00           −0.89   −1.00 1.9         on the distribution (Fig. 7). For bounded values the fluc-
                                                                    tuations decay as M −3/2 , more slowly than the bias of
log-normal                −0.81           −0.75   −0.80 1.8
                                                                    the balanced orders, M −2 , which falls below σ after 16
Pareto, α = 3   −2/3      −0.67           −0.65   −0.64 1.3
                                                                    rounds for n = 3, 64 for n = 5 and 7 and 512 for n = 10;
Pareto, α = 1.5 −1/3      −0.33           −0.33   −0.20 1.3         beyond that, the mean spread of every balanced order
                                                                    is set by the fluctuations, and the choice among them is
                                                                    lost in the noise of a single game. These are the first
                                                                    R = 2j with ∆sys < σ, so they are resolved to a factor
ble V).
                                                                    of 2; the two fitted power laws cross at R ≈ 9, 25, 100
                                                                    and 250. For n = 4 every R = 2j ≥ 4 is a multiple of n,
                                                                    and the bias is below σ from R = 4 on. The fixed cycle
                    C.   Random values                              never reaches this regime: its bias, M −1 , stays 150 to
                                                                    550 times σ at the longest games. For values that scale
   When the values of Game 1 are the order statistics of            with the game, exponential, log-normal and Pareto with
M fresh i.i.d. draws in every game, the spread has two              α = 3, the fluctuations decay with the same power of M
sources: the order’s own bias and the randomness of the             as the bias, so their ratio tends to a constant: for n = 3
values. We played every order for n = 2, 3, 4, 5, 7, 10,            it levels off at 1.3 to 1.9 (Fig. 7c and Table III), and at
R = 2j and 3 · 2j up to R = 4096, and six distributions             the longest games it goes from about 1 at n = 2 to 3 to 6
(uniform, normal, exponential, log-normal, Pareto with              at n = 10. There is no crossover, and the order matters
α = 3 and α = 1.5), with 4 × 106 games per case (2 × 105            at every length, the more so the more players there are.
for the longest games). Since the gains are linear in the           For Pareto values with α = 1.5 the fluctuations decay
values, the mean gains are those of the mean profile, the           more slowly, as M −0.2 , and for n = 3 the bias would fall
expected order statistics, so the systematic spread ∆sys ,          below them only after about 105 picks.
the spread of the mean gains, is the deterministic spread              The behind-first rule sees the realized values, and so
of Secs. III
          ∑︁and III C. The fluctuations are measured by             corrects the fluctuations as well as the bias. For uni-
σ = n [ n1 i Var gi ]1/2 , the typical spread that the ran-         form values its mean spread decays as M −2 for every n,
domness of the values alone produces.                               below the fluctuations of every fixed order. For exponen-
   The systematic spread follows the predictions (Ta-               tial values its spread has two modes (Fig. 7d). In most
ble III): M −2 for uniform values, which are linear, M −1           games the rule reaches its end-of-game law, and the me-
for exponential order statistics, M −2/3 and M −1/3 for the         dian spread decays as M −2 (fitted slopes −2.03 to −2.06
two Pareto laws, and close to ln M/M for the fixed cycle            over the five longest games, n = 2 to 10); in a fraction of
on exponential values. The fitted exponents of the bal-             games it stays at the level of the balanced orders, M −1 ,

                                                                                                                                                                                           15

                                    (a) best fixed order (label: runner-up / best)                               (b) best fixed order / behind-first

                       1−x                            1.3      1.5      1.7   1.9        2.2      2.5      2.6     1.0     1.0    1.0      1.0     1.0      1.0      1.0      1.0    1.0


                         e −x         1.9    1.9      1.4      1.2      1.1              1.2      1.4      1.3     1.0     1.0    1.3      1.5     1.8      1.9      1.9      1.9    1.9
smooth




                        e −5x        74.0    72.9    35.1      19.6     9.3   5.0        3.0      2.1      1.5     1.0     1.0    2.1      3.8     8.1     15.0     25.2      35.0   48.5


                  1/(1 + 2x)          5.0    5.0      3.6      3.5      2.9   2.1        2.2      2.0      1.5     1.0     1.0    1.4      1.5     1.7      2.4      2.2      2.5    3.4


                    (1 − x)2          1e2    73.5    38.9      22.4    14.9   10.0       8.3      5.6      3.6     1.0     2.7    5.2      9.5     14.9    19.5     25.8      38.2   56.5
flat end




                    (1 − x)3          9e3    2e3      5e2      2e2     76.0   27.5       9.4      5.8      3.5     1.0     8.0    27.5    1e2      4e2      9e2     3e3       4e3    8e3


              (1 + cos πx)/2                 2.7      6.5      11.7    18.7   27.0       39.0    56.4     76.5     1.0     1.0    1.0      1.0     1.0      1.0      1.0      1.0    1.0

                              3/4
                      e −5x           1.9    1.7      1.6      1.5      1.4   1.3        1.1               1.1     3e2    3e2     5e2     4e2      6e2      6e2     8e2       8e2    9e2
singular




                      e −5√ x         1.2    1.1      1.1                                                          4e3    4e3     4e3     4e3      4e3      4e3     4e3       4e3    4e3


             exp. order stat.         1.3    1.1                                         1.1      1.1      1.1     3e2    8e2     8e2     1e3      7e2      6e2     1e3       8e2    1e3
scale-free




                  (k + 1)−1           1.1                                                                          1.3     1.3    1.2      1.1     1.1      1.1      1.1      1.1    1.1

                                       2      3        4        5        6     7          8        9       10       2      3       4       5        6        7       8         9     10
                                                              number of players n                                                        number of players n
                                                    Prouhet           snake          tie (within 5%)                                behind-first not better (gain below 5%)



FIG. 6. Best turn order by value profile and number of players, from the worst-case spread over R ∈ (256, 512] rounds, consumed
convention. (a) Best of the rotating, snake and Prouhet orders; the label is the factor by which the runner-up is worse (9e3
means 9 × 103 ), and gray marks a tie within 5%. The rotating order is never strictly best. (b) Factor by which the behind-first
rule beats the best fixed order; gray where it gains less than 5%.


and that fraction decays as M −0.50 (from 14 to 38% at                                                  mean. After round 0 the first picker leads by E0 . While
R = 64 to 1.6 to 5.1% at R = 4096), so that the mean                                                    that player leads, the other picks first, and round r ≥ 1
decays as M −3/2 . For the Pareto laws the rule gains                                                   lowers the lead by v2r − v2r+1 = E2r /(2r + 1). The lead
nothing, as the round bound of Proposition 10 requires.                                                 only decreases, so it stays positive to the end exactly
   The upper mode is made of the games in which the
                                                                                                                          ∑︁R−1
                                                                                                        when E0 > S = r=1 E2r /(2r + 1). Since E0 is inde-
player who takes the first pick is never overtaken. In                                                                               ∏︁R−1
                                                                                                        pendent of S, PR = E e−S = r=1 [1 + 1/(2r + 1)]−1 .
them the catch-up phase of Sec. III D never ends, as in
the round bound, and the game ends with a lead of the                                                      The lead is of order one, with
                                                                                                                                     ∑︁ an exponential tail, while
order of the first spacing v0 − v1 , so that the spread stays                                           the capacity to catch up,       r E2r /(2r + 1), grows only
at order M −1 . In up to 20000 games (at least 4882)                                                    like 12 ln R; hence the slow decay. Equation (28) gives
for each n and R the two sets nearly coincide: almost                                                   0.141, 0.0705, 0.0353 and 0.0176 at R = 64, 256, 1024
every game in the upper mode is never overtaken (95 to                                                  and 4096, against measured never-overtaken fractions of
100% at R ≥ 1024), a few never-overtaken games end                                                      0.140, 0.072, 0.035 and 0.018: it is the measured M −1/2
with a lead below the threshold (3 to 22%), and the two                                                 of the upper mode, with its prefactor. For n ≥ 3 the clos-
classifications agree in 98.6 to 99.9% of the games at R =                                              est chaser changes from round to round and we have no
4096. The median top spacing v0 − v1 is 3.6 to 4.9 in the                                               formula; the never-overtaken fraction decays as M −0.46
upper mode and 0.65 to 0.67 in the lower one. For two                                                   to M −0.51 (n = 3, 5, 10, R ≥ 256).
players the probability is exact.
Proposition 19 (Lead kept, n = 2). Let the M = 2R                                                                           D.     Per-round drafts
values be the order statistics of independent exponential
variables of unit mean, and let two players follow the
                                                                                                          In Game 2 every round reveals n fresh i.i.d. items, and
behind-first rule. The probability that the player who
                                                                                                        the players take them greedily in the round’s order, so
picks first is ahead after every round is
                                                                                                        the player in position p receives the p-th largest of n
                     R−1         (︃ )︃                                                                  draws, with mean µp . The rounds are independent and
                      2r + 1   2 2R      2
                                                                                                        identically distributed, so the trends that drive Sec. III
                     ∏︂
             PR =            = R       ≃√ .                                             (28)
                  r=1
                      2r + 2  4    R     πR                                                             are absent.
Proof. By Rényi’s representation the spacings vk −vk+1 =                                                Proposition 20 (Position counts). In Game 2 the joint
Ek /(k + 1) are independent, with Ek exponential of unit                                                distribution of the gains depends only on the multiset of

                                                                                                                                                                                                                        16

                                         (a) uniform values, n = 3                                                                                    (b) exponential values, n = 3
                                   100                                                                                                  100
                                  10−1
                                                                                                                                  10−1
                                  10−2

                                  10−3                                                                                            10−2
  spread Δ




                                  10−4                                                                             M −1
                                                                                                                                  10−3
                                  10−5
                                                   fixed cycle
                                                                                                                   M −3/2         10−4                                                                           M −1
                                  10−6             Prouhet
                                                   behind-first                                                                                               mean over games
                                  10−7             fluctuations σ                                                                 10−5                        systematic (mean profile)
                                                                                                                   M −2

                                              101                   102                       103            104                                           101                102               103        104
                                                                      number of picks M                                                                                         number of picks M
                                         (c) Prouhet order, n = 3                                                                                     (d) exponential values, n = 3, M = 768
                                   101
                                                                                                                                                              fixed cycle
                                                                                                                                                  4           rotating
bias over fluctuations, Δsys /σ




                                                                                                                                                              snake




                                                                                                                            probability density
                                   100                                                                                                            3           Prouhet
                                                                                                                                                              random
                                                                                                                                                              behind-first
                                                                                                                                                  2

                                  10−1
                                                   uniform                     Pareto α = 3                                                       1
                                                   exponential                 Pareto α = 1.5
                                                   log-normal
                                                                                                                                                  0
                                  10−2
                                              10   1
                                                                      10   2
                                                                                                    10   3
                                                                                                                   10   4                             −6         −5            −4          −3         −2         −1
                                                                      number of picks M                                                                                               log10 Δ


FIG. 7. Game 1 with random values, n = 3, R = 2j rounds. (a) Uniform values: mean spread over games (filled) and systematic
spread of the mean profile (open, dashed) for the fixed cycle, the Prouhet order and the behind-first rule, with the fluctuation
scale σ (gray). (b) The same for exponential values. (c) Systematic spread over σ for the Prouhet order. (d) Distribution of
log10 ∆ over games, exponential values, M = 768.


the permutations played in the R rounds, and the distri-                                                                        erage. In the fixed cycle the first player takes the maxi-
bution of one player’s gain only on how often the player                                                                        mum of every round and wins with probability one, and
sits in each position. Hence, when n | R, the rotating and                                                                      ∆ → (µ1 − µn )/µ̄. In the snake order the pair sums
Prouhet orders make the gains exchangeable under cyclic                                                                         µp + µn+1−p differ unless the distribution is symmetric
relabelling of the players: all players have the same dis-                                                                      about its mean, and ∆ → rangep (µp + µn+1−p )/(2µ̄):
tribution of gains and the same probability of winning.                                                                         zero for uniform or normal values, but 0.15 to 0.93 for
For any R the two orders give the same distribution up                                                                          exponential and Pareto values at n = 3, 5. For the bal-
to a relabelling of the players.                                                                                                anced orders only the fluctuations remain, and with fi-
                                                                                                                                nite variance ∆ ∼ R−1/2 for rotating, Prouhet and ran-
Proof. The gains are        r πr (Xr ) with Xr the sorted
                         ∑︁
                                                                                                                                dom rounds alike. The behind-first rule does better than
draws of round r, i.i.d. over r, and πr the permutation                                                                         the four fixed orders and random rounds: by Lemma 11
of round r; the order of the terms does not matter. In                                                                          its range of gains never exceeds the largest within-round
both orders every aligned block of n rounds plays each                                                                          spread seen so far, and the mean spread falls as R−1
cyclic shift once (Remark 1), so for n | R the multiset is                                                                      (measured slopes −1.00 for uniform and exponential val-
invariant under cyclic relabelling, which acts transitively                                                                     ues, −0.97 for Pareto(3)). Its seat win rates become fair
on the players. An incomplete final block of q rounds                                                                           within a few rounds (for n = 3 to 5 they are off by up to
plays q consecutive cyclic shifts in both orders, starting                                                                      0.28 at R = 2 and 0.13 at R = 3 to 7, and by at most 0.02
from shift 0 for the rotating order and from sn (c) for the                                                                     from R = 8 on), while those of the rotating and Prouhet
Prouhet order, which is a relabelling.                                                                                          orders are fair only when n | R and are off by up to 0.78
                                                                                                                                otherwise, and still by 0.04 to 0.33 at R = 16 to 33. For
                         The other fixed orders do not even become fair on av-

                                                                                                                           17

Pareto(1.5) values, with infinite variance, all the expo-       (1−x)2 and four players it stays below its peak at R = 10
nents are smaller (−0.25 for the balanced orders, −0.45         and 11 in all the longer games searched; for five players
for behind-first at R ≤ 512). The limits of the fixed cycle     (14, 21, 25, 28 and 26 at R = 7, 9, 11, 12 and 13) the
and the snake agree with the formulas to four digits for        search is too short to show whether it levels off. Whether
every distribution. Figure 8 shows both effects for n = 3       the factor stays bounded in longer games remains open
and exponential values.                                         in both cases.
                                                                   Known game length. When the length is known in ad-
                                                                vance the picture changes completely: an order tailored
                 E.   Optimal sequences                         to it is far fairer than any standard order, and the gap
                                                                grows with the length [Fig. 9(c)]. For e−x the optimum
   How far are the standard orders from the best possi-         is unique in every case, and the Prouhet order is 8.6×104
ble one? We searched exactly, by branch and bound, all          times less fair at n = 3, R = 16, and 5.5 × 103 times at
round-based orders (one permutation of the n players per        n = 4, R = 11; the behind-first rule, 4 × 103 and 8 × 103
round, the first round fixed by relabelling the players) for    times. For two players the Prouhet order is optimal at
n = 2 to 5 and up to R = 24, 16, 11 and 7 rounds, respec-       R = 4, 6, 8 and 12 but not beyond. For (1 − x)2 , whose
tively, with the profiles e−x and (1 − x)2 in the consumed      values are integers up to a common factor, the search
convention; for (1 − x)2 and an unknown game length             finds exactly fair games: for n = 2 at R = 4 and every
the search goes on to R = 19 for n = 4 and R = 13 for           even R ≥ 8 (the Prouhet order only when 4 | R), for
n = 5. Every order of Sec. II A is round-based, and so          n = 3 at R = 6, 9, 12 and 15 (lengths that are multiples
is the behind-first rule for deterministic values, so all of    of 9, as Theorem 5.4 of Ref. [7] allows), for n = 4 at
them lie in the search space. A search over all sequences       R = 8 and 10, and for n = 5 at R = 6 and 7. A tailored
of two players, not only round-based ones, with indepen-        order is a good choice only when the game cannot stop
dent Borda preferences, finds that the fairest ones are         early, since its advantage rests on cancellations at a sin-
usually not the Thue–Morse order [29]; here the values          gle length; for an unknown length the gain is the modest
are common, the orders round-based, and n goes up to            factor above.
5. Two objectives were minimized. For a known game                 Shortest exactly fair two-player orders. Exact fairness
length it is the spread of the full game, ∆(M ). For an         of a two-player order of length m for every polynomial
unknown length it is maxR/2<R′ ≤R (R′ /R)2 ∆(nR′ ), the         profile of degree at most r means that the imbalances
worst stopping time after the middle of the game, with          Iℓ (m) vanish for ℓ ≤ r: the order is an r-regular word in
the weight putting all stopping times on the common             the sense of Ref. [7], an element of PTE(m, 2, r), or equiv-
M −2 scale of the balanced orders. (The unweighted ∆∗           alently a polynomial with coefficients ±1 and length m
is set by the shortest game in the window and has many          divisible by (x − 1)r+1 (a Littlewood polynomial of order
tied optima; its ratios are similar.) Figure 9 shows each       r + 1). Bolker et al. conjectured (their Conjecture 5.3)
order’s objective over the optimum.                             that, for r ≥ 2, binary r-regular words exist if and only
   Unknown game length. For two players the Prouhet             if m = k 2r with k ≥ 2, and that the Thue–Morse prefix
order is the optimal round-based order for (1 − x)2 at          is the only one of length 2r+1 . Both parts were in fact
every length searched (R = 4 to 24), and within a factor        already contradicted by earlier work on Byrnes’ prob-
1.55 of the optimum for e−x ; the behind-first rule coin-       lem for Littlewood polynomials: Boyd showed that the
cides with it, as Sec. III D proved. For n ≥ 3 the Prouhet      shortest polynomial of order 6 has length 48, not 64, and
order is never optimal. With e−x it is within a factor 1.5      found three symmetric ones of length 64, Thue–Morse
to 2.4 of the optimum for n = 3, 2.9 to 3.8 for n = 4           among them [37], which are all there are [43]; the sets
and 3.0 to 6.0 for n = 5, with no sign of growth over           of admissible lengths, 16 + 8N for order 4, 32 + 8N for
the lengths searched [Fig. 9(a,b)]. For (1 − x)2 the factor     order 5 and {48} ∪ (64 + 8N) for order 6, follow from his
is 2.6 to 4.1 for n = 3. For n = 4 it grows from 5.0 at         results as completed by Berend and Golan [38], and were
R = 4 to 18 at R = 10 and 11, and then stays between            extended to order 9 by Buhler et al. [43]. Our exhaustive
13.6 and 15.6 up to R = 19, where the snake is worse            counts for r = 3, 4 and 5 and every even length up to
(17 to 23). For n = 5 it is 21 to 28 from R = 8 to 13,          64 (leaving out the multiples of 2r above 2r+1 , where ex-
and the snake does better (15 to 21). The fixed cycle is        istence is proved), with code that reproduces the counts
3 to 435 times worse than the optimum, and the factor           |PTE(18, 3, 2)| = 9 and |PTE(36, 3, 3)| = 152 of Bolker et
grows with R, since its spread decays only as M −1 . The        al., agree with these results (Table IV): 4-regular words
behind-first rule is the closest to the optimum: within a       exist at lengths 32, 40 and 56, a 5-regular word at length
factor 2.0 for e−x and 3.6 for (1 − x)2 , optimal in several    48, and PTE(64, 2, 5) holds three words, the Thue–Morse
cases, and at least as fair as the Prouhet order in 64 of       prefix among them. For turn orders this means that the
the 66 cases with n ≥ 3. In the games searched, a fixed         word of length 48 is a two-player order, not round-based,
order designed for one profile and one range of lengths         that is exactly fair for every polynomial profile of degree
thus gains a factor of 1.5 to 6 over the Prouhet order for      up to 5 with 25% fewer picks than the Thue–Morse order.
three to five players with e−x , and up to 28 with (1 − x)2 .   Thue–Morse is thus not the shortest order with a given
For e−x the factor shows no trend with the length. For          order of cancellation; what sets it apart is that its prefixes

                                                                                                                                                                                                            18

                         (a) Game 2, n = 3, exponential values                                                                       (b) seat win probabilities
                                                                                                                               0.7
                   100
                                                                                                                               0.6




                                                                                                max |P(player i wins) − 1/n|
                                                                                                                               0.5
mean spread ⟨Δ⟩




                  10−1
                                                                                                                               0.4
                                                                                     −1/2                                                                                              2 s.e. of the estimate
                                                                                 R
                                                                                                                               0.3

                  10−2                                                                                                         0.2
                                fixed cycle       Prouhet




                                                                                                                  i
                                snake             random                                                                       0.1
                                rotating          behind-first                   R   −1
                  10−3                                                                                                         0.0

                                          101                        102                  103                                                           101                      102
                                                number of rounds R                                                                               number of rounds R (shaded: multiples of n)


FIG. 8. Per-round drafts (Game 2), n = 3, exponential item values, up to 2 × 104 games per point. (a) Mean spread against
the number of rounds: the fixed cycle and the snake keep a bias of order one, the balanced fixed orders fall as R−1/2 (the
rotating and Prouhet curves coincide, as Proposition 20 requires), and the behind-first rule as R−1 . (b) Largest deviation of
a seat’s probability of winning from 1/n. The rotating and Prouhet orders are fair only when R is a multiple of n (shaded);
random rounds are fair at every R, and the behind-first rule after a few rounds; the gray band is twice the standard error of
the estimate.


reach every order of cancellation within one sequence.                                                             with R in place of M and g in place of f ; their proofs do
                                                                                                                   not use n | M and hold with ν∑︁= νn (R), which can now
                                                                                                                   be zero. Since the total is R ḡ p wp + O(1), the spread
                                                                                                                                                         ∗
                                 F.     Positional advantage                                                       of Game 3 is at most of order R−(ℓ +1) , with ℓ∗ the first
                                                                                                                   ℓ ≥ νn (R) at which g (1) ̸= 0: the boundary law at the
                                                                                                                                         (ℓ)

   In Game 3 the player in position p (from 0) of round r                                                          level of rounds, as an upper bound. The computations
receives a(p, r). We use a decaying seat model, a(p, r) =                                                          show that it is attained. For g = e−x the worst case over
wp g(r/R), with seat weights wp = 2−p , n − p or δp0 (first                                                        R at fixed ν = 0, 1, 2 falls as R−1 , R−2 , R−3 (measured
seat only) and a time profile g(x) = 1, e−x or (1 − x)2 ;                                                          slopes −0.99 to −1.01, −1.96 to −2.04, −2.8 to −3.1 for
fitting a(p, r) to real games is left for future work. Each                                                        n = 3, 4, 5 and all three seat weights). For g = (1 − x)2 ,
round of the rotating and Prouhet orders is a cyclic shift                                                         which vanishes at the end with its slope, ℓ∗ ≥ 2 for every
by an offset t(r), with t(r) = r and t(r) = sn (r) mod n                                                           R; the worst case over all R ≤ 2048 falls as R−2.6 to
respectively (Remark 1).                                                                                           R−2.85 , and the local slope reaches −2.95 to −3.00 by
                                                                                                                   R = 215 (seat weights 2−p , n = 3, 4, 5), so the shortfall is
Proposition 21 (Game 3 as Game 1 one level up). Let                                                                a slow approach to R−3 . The rotating offsets are periodic,
round∑︁r of the order be the cyclic shift by t(r), and let                                                         multipole order 1 at the level of rounds, and give R−1
Sj = r<R, t(r)=j g(r/R) be the gains of Game 1 played                                                              whatever R and g. The fixed cycle and, unless the seat
with R picks, order t and values g(r/R). Then in Game                                                              weights are linear, the snake keep a bias of order one;
                                                                                                                   random rounds give R−1/2 . The behind-first rule follows
        ∑︁
3 Gi = j w(i−j) mod n Sj , and
                                                                                                                   the end-of-game law as well: R−1 for g(1) ̸= 0 and R−2.8
                                                                                                                   to R−3.0 for (1−x)2 . In Game 1 the rotating and Prouhet
                                             (︁              )︁
                  max Gi − min Gi ≤ ∥w − w̄∥1 max Sj − min Sj ,
                    i             i                              j          j
                                                                                                                   orders share the exponent M −2 for generic profiles; here,
with w̄ the mean seat weight and ∥w− w̄∥1 =
                                                                           ∑︁                                      because the seats differ by O(1) within a round and the
                                                                            p |wp − w̄|.
                                                                                                                   rotating offsets are periodic, the Prouhet order wins by
Proof. Player i sits at position (i − t(r)) mod n of round                                                         a full power of R as soon as the number of rounds is a
r, which gives the first formula. For two players i and k                                                          multiple of n or the advantage fades by the end of the
the coefficients cj = w∑︁(i−j) mod n − w(k−j) mod n add up
                                                                                                                   game. Figure 10 shows the two cases for n = 3.
to zero, so Gi − Gk = j cj (Sj − m) for any m; with m
the midpoint of the Sj , |Gi − Gk | ≤ 12 j |cj | (maxj Sj −
                                         ∑︁
                                                                                                                                            G.      A long pool stopped early
minj Sj ), and 12 j |cj | ≤ ∥w − w̄∥1 .
                 ∑︁

  For the Prouhet order t is the Prouhet sequence itself,                                                            In the fixed-pool convention a pool of L items with val-
so the range of the Sj obeys Theorem 5 and Corollary 6                                                             ues f (k/L) is shared by a game stopped after t = nR ≪ L

                                                                                                                                                                                  19


TABLE IV. Exhaustive counts of binary r-regular words, PTE(m, 2, r), counted up to exchange of the two letters. The last
column gives the lengths allowed by Conjecture 5.3 of Ref. [7]; the lengths found agree with the known sets of lengths of
Littlewood polynomials of order r + 1 [37, 38, 44]. Multiples of 2r above 2r+1 were not searched. Below, one word for each
length outside the conjecture, and the two words of length 64 other than the Thue–Morse prefix.
                                                              r lengths searched words found (number) conjecture
                                                              3 even, 8 to 30    16 (1)                   16, 24, 32, . . .
                                                              4 even, 16 to 62   32 (1), 40 (1), 56 (217) 32, 48, 64, . . .
                                                              5 even, 32 to 64   48 (1), 64 (3)           64, 96, 128, . . .

                                               r m word
                                               4 40 0011111000010011011010010011011110000011
                                               4 56 00011111101001100001001100001111001101111001101000000111
                                               5 48 001111011000001001110011110011100100000110111100
                                               5 64 0011110010110100000110110110110000110110110110000010110100111100
                                               5 64 0110101010010010110110110110000110000110110110110100100101010110

                            (a) unknown length, n = 3, e −x                       (b) unknown length, Prouhet                            (c) known length, Prouhet
                                                                                                                                     7
                                                                                                                                10

                                                                                                                                106

                                                                                                                                105
objective / optimum




                                                                           101
                      101                                                                                                       104

                                                                                                                                103

                                                                                                                                102

                                                                                                                                101

                      100                                                  100                                                  100

                             4      6      8     10     12       14   16           3    6      9    12     15    18   21   24             3    6     9        12   15   18   21   24
                                        number of rounds R                                    number of rounds R                                    number of rounds R

                                                   fixed cycle         rotating             snake           Prouhet        behind-first
                                                   n=2                 n=3                  n=4             n=5            e −x                    (1 − x)2



FIG. 9. Distance to the exact optimum among round-based orders: objective of each order over the optimum, against the
number of rounds. (a) Unknown game length (scaled objective), n = 3, f (x) = e−x , every order. (b) The same objective,
Prouhet order, n = 2 to 5 (darker for larger n); solid e−x , dashed (1 − x)2 . (c) Known game length (spread of the full game),
as in (b); where the optimum is exactly fair and the Prouhet order is not, the point is left out.


picks. The game then sees only the start of the profile,                                                 sured worst cases over R ≤ 2048 agree with these formu-
where the values are linear, vk ≃ f (0) − |f ′ (0)|k/L, with                                             las to within 4%, the deviation growing like t/L as the
T ≃ tf (0), and the results for linear values carry over                                                 game reaches deeper into the profile. A profile singular
with the slope |f ′ (0)|/L per pick. The fixed cycle keeps                                               at x = 0 is seen at the scale of single picks, and falls
a constant bias, ∆ = (n − 1)|f ′ (0)|/(f (0)L), whatever t;                                              under Proposition 9 with T ≃ tf (0).
the rotating and Prouhet orders, which coincide for linear
values, have worst case ∆∗ = n⌊n2 /4⌋|f ′ (0)|/(f (0)Lt);                                                  A real value curve. A fantasy-football draft is a long
and the snake and the behind-first rule, both exactly fair                                               pool stopped early, with a value profile that is measured,
at even R, have ∆∗ = n(n − 1)|f ′ (0)|/(f (0)Lt). With a                                                 not modelled. We take as the value of pick k the k-
long pool, the snake and behind-first therefore beat the                                                 th largest season total of fantasy points (PPR scoring)
Prouhet order by ⌊n2 /4⌋/(n − 1) for n ≥ 4, the reverse                                                  among the quarterbacks, running backs, wide receivers
of the ranking of Sec. IV B: the end-of-game structure                                                   and tight ends of one NFL regular season (553 to 633
that the Prouhet order exploits is never reached. For                                                    players) [45], for each of the eleven seasons 2015 to 2025,
L = n 216 , n = 3, 4, 5 and e−x , e−5x , (1 − x)2 , the mea-                                             and let n = 8 to 14 teams draft for R = 12 to 16 rounds,
                                                                                                         with common values and greedy picking, ignoring roster

                                                                                                                                                                          20

                                  (a) a(p, r) = 2−p e −r/R , n = 3                                          (b) a(p, r) = 2−p (1 − r/R)2 , n = 3

                         100                                                                       100

                        10−1                                                                      10−1

                        10−2                                                                      10−2
worst-case spread Δ ∗




                                                                                                                                                                   R −1
                             −3
                        10                                                                        10   −3

                             −4
                                                                                         R −1
                        10                                                                        10−4
                             −5
                        10                                                                        10−5
                                                                                         R −2
                             −6
                        10                fixed cycle       behind-first                          10−6
                             −7           snake             random (mean)                                           fixed cycle        Prouhet                     R −3
                        10
                                          rotating          Prouhet, νn (R) = 1                   10−7              snake              behind-first
                                                                                             −3
                                                                                         R
                        10−8              Prouhet           Prouhet, νn (R) = 2                                     rotating           random (mean)
                                                                                                  10−8

                                            101                      102           103                                101                    102             103
                                                              number of rounds R                                                        number of rounds R


FIG. 10. Positional advantage (Game 3) on the decaying seat model a(p, r) = 2−p g(r/R), n = 3: worst-case spread over
windows of game lengths (R/2, R], with random rounds shown as the mean over 200 realizations. (a) g(x) = e−x . Over all R
the Prouhet order falls as R−1 , like the rotating order; restricted to numbers of rounds with base-n valuation νn (R) = 1 and 2
it falls as R−2 and R−3 , the boundary law at the level of rounds. (b) g(x) = (1 − x)2 , an advantage that fades by the end of
the game: the Prouhet and behind-first orders fall as R−3 , the rotating order as R−1 .


needs: 220 drafts in all. We take 2025 as the worked                                              points in 15 rounds, while in 2025 the first picker’s lead
example. The curve is steep at the first picks and irreg-                                         of 42 points is gone after six rounds.
ular from one player to the next, so the classification of
Sec. IV B places it with the profiles singular at the start
(Sec. III C): the fixed orders should be close to one an-                                                                         H.     Strategic play
other and the behind-first rule far better. That is what
happens (Table V). In 2025, over R = 12 to 16 rounds                                               So far every player took the most valuable item left.
(Table V shows R = 15), the fixed cycle leaves a spread                                           With common values this is also the strategic choice.
of 7.6 to 12.6% of a fair share; the rotating, snake and
Prouhet orders give 1.1 to 4.2%, within a factor of 1.5                                           Proposition 22 (Greedy play with common values). In
of one another, and which of them is best changes with                                            Game 1 with common values and any order fixed in ad-
n and R (the snake, the order used in real drafts, for                                            vance, the profile in which every player always takes the
14 teams); the behind-first rule gives 0.04 to 0.34%, 4 to                                        most valuable item left is a subgame-perfect equilibrium.
88 times less than the best of them. The other seasons                                            Proof. By induction on the number of picks left. Sup-
tell the same story. In all 220 drafts the fixed cycle is                                         pose greedy play is a subgame-perfect equilibrium of ev-
the worst order and the behind-first rule the best. The                                           ery subgame with fewer picks left; then, after the cur-
balanced orders are within a factor of 1.24 of one an-                                            rent pick, the m-th of the remaining picks receives the
other in the median draft, but more than 1.5 apart in                                             m-th largest of the remaining items. Let the pool be
a fifth of the drafts, up to a factor of 9 where one of                                           s0 ≥ s1 ≥ . . . and the mover take x = sj instead of
them happens to be nearly exact (the snake, 0.49%, in                                             s0 . The pool left is then s0 , . . . , sj−1 , sj+1 , . . . instead of
2020); the snake is the best of them in 130 drafts, most                                          s1 , s2 , . . . : item by item in sorted order it is at least as
often with 12 teams (45 of 55), and the Prouhet order                                             good, and better in total by exactly s0 − x. The mover
in 67, mostly for 8 and 10 teams, and in 15 more it ties                                          holds only some of the later picks and so recovers at most
for the best with the rotating order, which it equals for                                         s0 − x of this, and taking s0 is a best reply. By the
R ≤ n. The Prouhet order is more than 2.6 times less                                              one-shot deviation principle of finite games, greedy play
fair than the best balanced order in 13 drafts, 12 of them                                        is then a subgame-perfect equilibrium of the whole sub-
in 2020. The behind-first rule leaves a median of 16 times                                        game.
less spread than the best balanced order. The exception
is 2019, where it gains only a factor of 2 to 4 (spread                                              The argument uses that the order is fixed in advance,
1.2 to 2.8%): that season’s top player scored 55 points                                           so that the later picks of each player do not depend on the
more than the next, and the team that takes that player                                           items taken; it does not cover the behind-first rule. The
is never overtaken, the upper mode of Sec. IV C seen in a                                         equilibrium computation below confirms it for the four
real curve; with 12 teams its lead falls only from 55 to 42                                       fixed orders and M ≤ 24: with common values it never
                                                                                                  departs from greedy play. With player-specific valuations

                                                                                                                              21


TABLE V. Real drafts: spread of the proportional shares (in % of a fair share) after R = 15 rounds, for n teams drafting
by season fantasy points of the NFL regular seasons [45], with common values and greedy picking: the 2025 season, and the
median and range [min, max] over the eleven seasons 2015 to 2025.

 n      season             fixed cycle           rotating               snake                   Prouhet           behind-first
 8      2025                   7.68                1.53                  1.72                     1.13                0.24
        2015–25         7.35 [5.92, 9.21]    2.33 [1.34, 4.28]     2.22 [1.54, 4.10]        2.02 [1.13, 3.78]   0.12 [0.07, 1.42]
10      2025                   8.69                2.73                  3.36                     2.60                0.16
        2015–25        8.72 [8.24, 10.69]    3.17 [2.44, 5.40]     2.77 [0.98, 5.36]        2.76 [2.30, 4.96]   0.11 [0.05, 1.52]
12      2025                  10.85                4.22                  3.63                     3.82                0.16
        2015–25       10.55 [9.83, 12.96]    3.73 [3.02, 6.31]     3.20 [0.49, 5.13]        3.58 [2.68, 5.92]   0.16 [0.05, 1.68]
14      2025                  12.13                3.83                  3.34                     3.79                0.28
        2015–25      12.08 [11.08, 14.63]    4.11 [3.72, 6.56]     3.34 [1.82, 6.71]        3.99 [3.72, 6.30]   0.20 [0.07, 2.00]



it is not, since a player may leave an item that the oth-        order’s bias, sets the spread of the balanced orders.
ers do not want and take it later [26, 46]. We let player i
value item k at uik = ck eϵξik , with ck = f (k/M ) the com-
mon profile and ξik independent standard normal vari-                                  V.    DISCUSSION
ables, all known to every player, and measure the∑︁   spread
of the proportional shares, n(maxi − mini ) Gi / k uik ,
with Gi the value of player i’s items to player i. The              How much the order matters. The first decision is to
equilibrium is found exactly by backward induction over          leave the fixed cycle. For values e−x and games of 10 to
the 2M sets of remaining items, which limits the games to        15 rounds with n = 3 to 5 players, the worst case over
M ≤ 24 picks. No shortcut is expected: for two players           the second half of the game lengths is a gap between the
the equilibrium is found in linear time, but for more there      best- and worst-off player of 8 to 13% of a fair share un-
can be exponentially many equilibria and computing even          der the fixed cycle, 0.5 to 3.0% under the rotating, snake
one is PSPACE-hard [47]. For each order, 200 draws of            and Prouhet orders, and 0.5 to 0.9% under the behind-
the valuations are played both sincerely and in equilib-         first rule. The choice among the balanced orders is then
rium. The behind-first rule is left out: its order depends       a refinement of order M −2 , and it matters most where
on the course of the game, and with it the strategies. In        the values have a well-known ranking and the game is
a related model, where each player reports one ranking           short: when the item values are random, the fluctuations,
before the picks start, every pure Nash equilibrium of a         of order M −1/2 for every fixed order, soon dominate
recursively balanced order is 1/2-EF1 and proportional           the systematic differences (Sec. IV D). The same holds
up to one item, but not always EF1 [39]; such guarantees         in Game 1 when the values are random but bounded:
bound the envy for each instance, while we measure how           the bias of the balanced orders falls below the fluctua-
much the spread changes on average.                              tions after 16 rounds for n = 3 and 64 for n = 5 and
                                                                 7 (Sec. IV C). When the values scale with the game, as
   Strategic play changes the outcome in most games once         for exponential or Pareto values, the bias stays a fixed
the noise reaches 30%, for e−x already at 10% (Table VI),        multiple of the fluctuations, 1 to 6 depending on n, and
but it changes the spreads little: over all 126 cases with       the choice of order matters at every length (Sec. IV C).
ϵ > 0 (both profiles, n = 2 to 5, every length), the equi-          Rules of thumb. The results of Secs. III and IV trans-
librium spread is 0.89 to 1.36 times the sincere one, and        late into a few rules. They hold in the models in which
the largest increases are those of the fixed cycle at ϵ = 1.     they were derived, common values and sincere picking
The fixed cycle remains the worst order in all 126 cases.        unless stated otherwise; the Limitations below say what
The differences among the balanced orders shrink as the          these models leave out. Two rules matter more than the
valuations become more personal. With common values              rest. (i) Leave the fixed cycle: its spread decays only as
the worst of the rotating, snake and Prouhet orders has          M −1 , and it is the worst order in every model we stud-
typically twice the spread of the best (median over the          ied, including random values (Sec. IV C), a seat advan-
cases with M ≥ 12); at ϵ = 0.1 the median difference             tage (Sec. IV F) and strategic play with player-specific
is 8%, although the snake keeps a lead of up to 69%              valuations (Sec. IV H). (ii) When the gains are public,
for (1 − x)2 and n = 5; at ϵ = 1 the three are within            let the players who are behind pick first: with common
7% of each other in equilibrium (all 42 cases) and un-           values the behind-first rule is at least as good as the best
der sincere play in 41 of them (12% for (1 − x)2 , n = 2,        of the four fixed orders, to within 0.2% in every case of
R = 11), inside twice the statistical error of 200 draws.        Fig. 6, and far better when the first picks dominate, as for
Player-specific valuations thus act like the random val-         stretched exponential values or exponential order statis-
ues of Sec. IV C: as their noise grows, it, rather than the      tics; with random values it also corrects the fluctuations

                                                                                                                              22


TABLE VI. Strategic play, f (x) = e−x , the longest game for each n (M = 20 to 24): mean spread of the proportional shares
in the subgame-perfect equilibrium, and in parentheses its ratio to sincere play on the same 200 draws of the valuations, for
noise ϵ of the player-specific valuations. The last column is the fraction of draws in which the equilibrium differs from sincere
play under the Prouhet order. For n = 5 and R = 4 < n the Prouhet and rotating orders coincide.

n          R            ϵ          fixed cycle            rotating              snake               Prouhet             changed
2          12           0         0.042 (1.00)          0.002 (1.00)         0.002 (1.00)         0.000 (1.00)            0.00
2          12         0.1         0.046 (1.07)          0.023 (1.02)         0.023 (1.02)         0.022 (0.99)            0.95
2          12         0.3         0.068 (1.03)          0.056 (1.05)         0.056 (1.05)         0.055 (1.02)            0.93
2          12           1         0.179 (1.27)          0.152 (1.21)         0.152 (1.21)         0.146 (1.14)            0.92
3           8           0         0.083 (1.00)          0.011 (1.00)         0.005 (1.00)         0.005 (1.00)            0.00
3           8         0.1         0.092 (1.02)          0.045 (1.00)         0.052 (1.05)         0.047 (1.00)            0.89
3           8         0.3         0.143 (1.01)          0.111 (1.02)         0.116 (0.98)         0.114 (1.04)            0.99
3           8           1         0.422 (1.09)          0.410 (1.09)         0.386 (1.03)         0.394 (1.04)            0.94
4           6           0         0.125 (1.00)          0.030 (1.00)         0.010 (1.00)         0.018 (1.00)            0.00
4           6         0.1         0.138 (1.02)          0.065 (0.95)         0.074 (1.05)         0.061 (0.95)            0.94
4           6         0.3         0.245 (1.01)          0.189 (0.96)         0.188 (0.98)         0.182 (0.97)            0.96
4           6           1         0.812 (1.12)          0.740 (1.06)         0.742 (1.05)         0.770 (1.10)            0.98
5           4           0         0.200 (1.00)          0.059 (1.00)         0.025 (1.00)         0.059 (1.00)            0.00
5           4         0.1         0.221 (1.00)          0.108 (1.00)         0.104 (0.98)         0.108 (1.00)            0.70
5           4         0.3         0.355 (1.04)          0.262 (0.95)         0.272 (1.02)         0.262 (0.95)            0.95
5           4           1         1.352 (1.10)          1.225 (1.07)         1.256 (1.10)         1.225 (1.07)            0.96



(Sec. IV C). It was not tested under strategic play. The          perfect strategy is found by planning from the end of the
choice among fixed orders is a refinement. (iii) When             game [26, 46]. Our measure is the spread of shares of
the values have a smooth ranking, use the Prouhet or-             additive values. In a shootout the question is instead
der, which only needs the base-n digit sum of the round           whether equally strong teams have equal chances of win-
number to know who starts it (Remark 1), and, if the              ning when the order changes the scoring probabilities,
length of the game can be chosen, make the number of              and there no fixed order, the Thue–Morse order included,
rounds a multiple of n or of n2 . It gains most when the          is exactly fair [13]; the two notions of fairness need not
values flatten out towards the end of the game but not at         rank the orders the same way. For player-specific valua-
its start (for values flat at both ends see (iv)); otherwise,     tions known to all, the exact equilibrium of games up to
for the model value curves of Fig. 6, it is within a fac-         24 picks changes the spreads by −11 to +36% and keeps
tor of 2.6 of the better of the rotating and snake orders.        the fixed cycle the worst order, while the noise of the val-
(iv) When the values are roughly linear, for n ≥ 4, or            uations makes the balanced orders nearly equivalent as it
symmetric about the middle of the game, use the snake             grows (Sec. IV H); longer games, hidden valuations and
(Fig. 6). (v) With a seat advantage that changes during           the behind-first rule under strategic play remain open.
the game, use the Prouhet order of round starters with a          The end-of-game law of the behind-first rule is proved for
number of rounds that is a multiple of n (the seat model          two players and for convex, concave and cosine values; for
of Sec. IV F). (vi) With scale-free or heavy-tailed values        more players and values singular at the first pick it rests
no round-based order, adaptive or not, removes the ad-            on computations up to R = 1024 (Conjecture 18), and
vantage of the first pick (Proposition 10); only an order         so does the M −1/2 decay of its upper mode for random
outside this class or a change of the game itself could.          exponential values when n ≥ 3 (Proposition 19 proves it
(vii) When the game uses only the beginning of a long             for n = 2). We used the consumed convention, in which
pool, use the snake or the behind-first rule (Sec. IV G).         a game of any length shares the whole pool. When a
(viii) When the length of the game is fixed and known, an         long pool is stopped early (Sec. IV G) the game sees
order found by search for that length is fairer than any          only the linear start of the profile, and the snake and
standard order, by orders of magnitude for long games             the behind-first rule are then the best orders. The value
(Sec. IV E), at the price of losing its advantage if the          profiles and the seat model are idealizations, and no real
game stops early.                                                 data enter the analysis, except for one kind of draft value
                                                                  curve, measured in eleven seasons (Sec. IV G), on which
  Limitations. We assumed common values and sin-                  the classification predicts the outcome: the fixed cycle
cere, greedy picking. With common values this is nat-             worst, the balanced orders usually within a factor of 1.5
ural, but with player-specific valuations, known to all, a        of one another, and the behind-first rule better by a large
player may gain by picking strategically; the subgame-

                                                                                                                     23

factor, except in a season with one outstanding player;      the rotating one, and the behind-first rule again does bet-
real drafts add roster needs, private rankings and noisy     ter than both. For a seat advantage the boundary law
picking, which we left out.                                  holds at the level of rounds, and the Prouhet order wins
   Outlook. Three extensions would test the results out-     by a full power of their number when it is a multiple of n
side the idealized models: seat advantages fitted to         or the advantage fades by the end. With random values
records of real multiplayer games, controlled play of a      the systematic spread follows the same laws, and its ra-
drafting game under the different orders, and artificial     tio to the fluctuations of the values decides whether the
agents playing such a game. The last two need many           order matters: for bounded values the bias of the bal-
games, since the differences between the balanced orders     anced orders is lost in the noise after 16 to 64 rounds for
are of the order of a percent. On the theory side, the       three to seven players (512 for ten), while for values that
behind-first rule for profiles that are neither convex nor   scale with the game it stays a fixed multiple of the fluc-
concave, the cosine aside, and the optimal adaptive rule     tuations, so that the order matters at every length, and
remain open. The multipole picture of Sec. III E sug-        the behind-first rule corrects the fluctuations as well. An
gests orders with a chosen multipole order as a tunable      exhaustive search over round-based orders, in games of
compromise between simplicity and fairness.                  up to 7 to 24 rounds, shows that, for an unknown game
                                                             length, the Prouhet order is optimal or nearly so for two
                                                             players and within a factor of 1.5 to 28 of the optimum
                 VI.   CONCLUSION                            for three to five, with the behind-first rule closer still;
                                                             the largest factors are for values that flatten at the end,
                                                             and whether they stay bounded in longer games is open.
   Prouhet’s partition of 1851, which gives pick k to
                                                             For a known length a tailored order is fairer by orders of
player sn (k) mod n, is the natural generalization of the
                                                             magnitude. Strategic play with player-specific valuations
Thue–Morse order to n players, and its algebraic proper-
                                                             leaves the fixed cycle the worst order, while as the valua-
ties are well known [3, 7, 18]. Work on picking sequences
                                                             tions become more personal their noise, rather than the
compares their guarantees for given valuations [31], and
                                                             order, sets the spread of the balanced orders.
for more than two players the advantage of balanced or-
                                                                The practical advice is short, and holds in the models
ders had been found to be mixed [24]. What was missing
                                                             studied here (common values and sincere picking, unless
is how much the order helps in a game that may stop at
                                                             stated otherwise; see the Limitations in Sec. V). Most
any time. We have given a scaling answer. For fixed or-
                                                             of the gain comes from two steps: leave the fixed cycle,
ders the unfairness separates into a bulk part, set by the
                                                             and, when the gains are public, let the players who are
trend of the values over the whole game, and a boundary
                                                             behind pick first. Among fixed orders, use the Prouhet
part, set by its last rounds. The Prouhet order removes
                                                             order when the values have a smooth, known ranking,
the bulk at every order in 1/M    , so its worst case over
                                ∗                            with a number of rounds that is a multiple of n or n2 if
stopping times is ∆∗ ∼ M −(ℓ +1) , fixed by how flat the
                                                             the length of the game can be chosen; it wins by large
values are at the end of the game and by the base-n
                                                             factors when the values flatten at the end or the number
digits of M , while the rotating and snake orders keep a
                                                             of rounds is such a multiple, and is within a factor of
bulk term M −2 and the fixed cycle M −1 . This explains
                                                             2.6 of the rotating and snake orders otherwise, for the
both the cases in which the Prouhet order wins by large
                                                             model value curves tested; irregular measured curves can
factors and why, in a typical game, it is within a small
                                                             exceed it (Sec. IV G). Use the snake instead for linear
factor (at most 2.6 for the model value curves of Fig. 6)
                                                             values with four or more players, for values symmetric
of the rotating and snake orders; for values flat at both
                                                             about the middle of the game, and when only the start
ends the snake wins. In the language of aperiodic order
                                                             of a long pool is used.
the cancellation is that of a multipole of infinite order,
a generating-function structure it shares with multipolar       Data and code availability. All results can be repro-
driving of quantum many-body systems [34].                   duced with the code and data archived in Ref. [48].
   Where the first picks dominate, the balanced orders
share the exponent set by the singularity and differ only
by a constant, and the question becomes whether an                          ACKNOWLEDGMENTS
order tuned to the values can do better. The behind-
first rule, carried over from penalty shootouts [15], does     I am grateful to Gustavo Tontini for the many fruitful
so without knowing the values in advance: it forgets         discussions we have shared over the years, among them
the start of the game and reaches the end-of-game law        the ones that brought this work to life, and for reading
(proved for two players and for convex or concave values,    and thoroughly reviewing the manuscript. This research
conjectured in general), which makes it better than the      received no funding. It was carried out by the author
fixed orders we studied whenever the values scale with       on his own time, and all computations were run on a
the game; for scale-free and heavy-tailed values a bound     personal computer. During the preparation of this work
set by the first round holds for every round-based rule,     the author used Claude (Anthropic) to draft the text,
adaptive or not. In per-round drafts only the counts of      to derive and check proofs, to write and check the code
positions matter, so the Prouhet order is no better than     of the simulations, analysis and plotting, and to search

                                                                                                                               24

for and check references. The author reviewed and edited          the content as needed and takes full responsibility for the
                                                                  content of the publication.




 [1] A. Thue, über die gegenseitige Lage gleicher Teile           [21] J.-P. Allouche and J. Shallit, Sums of digits, overlaps,
     gewisser Zeichenreihen, Skr. Vid.-Selsk. Christiania, I.          and palindromes, Discrete Math. Theor. Comput. Sci. 4,
     Mat.-Nat. Kl. 1, 1 (1912).                                        1 (2000).
 [2] M. Morse, Recurrent geodesics on a surface of negative       [22] P. Séébold, On some generalizations of the Thue–Morse
     curvature, Trans. Amer. Math. Soc. 22, 84 (1921).                 morphism, Theoret. Comput. Sci. 292, 283 (2003).
 [3] E. Prouhet, Mémoire sur quelques relations entre les puis-   [23] OEIS Foundation Inc., Sum of digits of n in base 3, mod
     sances des nombres, C. R. Acad. Sci. Paris 33, 225 (1851).        3, entry A053838 in the on-line encyclopedia of integer
 [4] J.-P. Allouche and J. Shallit, The ubiquitous Prouhet–            sequences, https://oeis.org/A053838 (2026).
     Thue–Morse sequence, in Sequences and their Applica-         [24] A. Dolgopolov, Equitable sequencing and allo-
     tions (SETA ’98), edited by C. Ding, T. Helleseth, and            cation under uncertainty (2016), working pa-
     H. Niederreiter (Springer, London, 1999) pp. 1–16.                per,    27 October 2016,            archived at https:
 [5] S. J. Brams and A. D. Taylor, The Win-Win Solution:               //web.archive.org/web/20230301025145/https:
     Guaranteeing Fair Shares to Everybody (W. W. Norton,              //arthurdolgopolov.net/papers/TM.pdf.
     New York, 1999).                                             [25] OEIS Foundation Inc., Fairest turn sequence for 3 players
 [6] R. Richman, Recursive binary sequences of differences,            where the probability of a win for a player on his turn
     Complex Systems 13, 381 (2001).                                   approaches 0, entry A287150 in the on-line encyclopedia
 [7] E. D. Bolker, C. Offner, R. Richman, and C. Zara,                 of integer sequences, https://oeis.org/A287150 (2026).
     The Prouhet–Tarry–Escott problem and generalized             [26] D. A. Kohler and R. Chandrasekaran, A class of sequen-
     Thue–Morse sequences, J. Comb. 7, 117 (2016),                     tial games, Oper. Res. 19, 270 (1971).
     arXiv:1304.6756.                                             [27] S. Bouveret and J. Lang, A general elicitation-free pro-
 [8] J. Apesteguia and I. Palacios-Huerta, Psychological pres-         tocol for allocating indivisible goods, in Proc. 22nd Int.
     sure in competitive environments: evidence from a ran-            Joint Conf. Artificial Intelligence (IJCAI) (2011) pp. 73–
     domized natural experiment, Amer. Econ. Rev. 100,                 77.
     2548 (2010).                                                 [28] T. Kalinowski, N. Narodytska, and T. Walsh, A so-
 [9] M. G. Kocher, M. V. Lenz, and M. Sutter, Psychological            cial welfare optimal sequential allocation procedure, in
     pressure in competitive environments: new evidence from           Proc. 23rd Int. Joint Conf. Artificial Intelligence (IJCAI)
     randomized natural experiments, Manage. Sci. 58, 1585             (2013) pp. 227–232.
     (2012).                                                      [29] W. J. Keith and S. Grindatti, Fair choice sequences, In-
[10] F. Feri, A. Innocenti, and P. Pin, Is there psychological         volve 12, 13 (2019).
     pressure in competitive environments?, J. Econ. Psychol.     [30] H. Aziz, T. Kalinowski, T. Walsh, and L. Xia, Welfare of
     39, 249 (2013).                                                   sequential allocation mechanisms for indivisible goods, in
[11] I. Palacios-Huerta, Tournaments, fairness and the                 Proc. 22nd European Conf. Artificial Intelligence (ECAI
     Prouhet–Thue–Morse sequence, Economic Inquiry 50,                 2016), Frontiers in Artificial Intelligence and Applica-
     848 (2012).                                                       tions (2016) pp. 787–794, arXiv:1511.08280.
[12] D. Cohen-Zada, A. Krumer, and O. M. Shapir, Testing          [31] K. F. Celine, W. Suksompong, and S. M. Yuen, Compar-
     the effect of serve order in tennis tiebreak, J. Econ. Be-        ing the fairness of recursively balanced picking sequences,
     hav. Organ. 146, 106 (2018).                                      in Proc. 25th Int. Conf. Autonomous Agents and Multi-
[13] R. Lambers and F. C. R. Spieksma, A mathematical anal-            agent Systems (AAMAS) (2026) arXiv:2512.17604.
     ysis of fairness in shootouts, IMA J. Manag. Math. 32,       [32] J. Coreno and I. Balbuzanov, Axiomatic characteriza-
     411 (2021).                                                       tions of draft rules, J. Econ. Theory 234, 106169 (2026),
[14] S. J. Brams and M. S. Ismail, Making the rules of sports          arXiv:2204.08300.
     fairer, SIAM Rev. 60, 181 (2018).                            [33] A. Chernulich and M. B. Yenmez, Who picks first?
[15] N. Anbarci, C.-J. Sun, and M. U. Ünver, Designing                 Compensatory fairness when equal division is impossible
     practical and fair sequential team contests: the case of          (2026), arXiv:2611.09685 [econ.TH].
     penalty shootouts, Games Econ. Behav. 130, 25 (2021).        [34] H. Zhao, F. Mintert, R. Moessner, and J. Knolle, Ran-
[16] L. Csató and D. G. Petróczy, Fairness in penalty                  dom multipolar driving: tunably slow heating through
     shootouts: Is it worth using dynamic sequences?, J.               spectral engineering, Phys. Rev. Lett. 126, 040601
     Sports Sci. 40, 1392 (2022), 2004.09225.                          (2021), 2007.07301.
[17] J. Cooper and A. Dutle, Greedy Galois games, Amer.           [35] J. M. Luck, A classification of critical phenomena on
     Math. Monthly 120, 441 (2013), 1110.1137.                         quasi-crystals and other aperiodic structures, Europhys.
[18] E. M. Wright, Prouhet’s 1851 solution of the Tarry–               Lett. 24, 359 (1993).
     Escott problem of 1910, Amer. Math. Monthly 66, 199          [36] J. Hermisson, U. Grimm, and M. Baake, Aperiodic Ising
     (1959).                                                           quantum chains, J. Phys. A 30, 7315 (1997).
[19] P. Borwein and C. Ingalls, The Prouhet–Tarry–Escott          [37] D. W. Boyd, On a problem of Byrnes concerning polyno-
     problem revisited, Enseign. Math. 40, 3 (1994).                   mials with restricted coefficients, Math. Comp. 66, 1697
[20] S. Raghavendran and V. Narayanan, The Prouhet Tarry               (1997).
     Escott problem: a review, Mathematics 7, 227 (2019).

                                                                                                                           25

[38] D. Berend and S. Golan, Littlewood polynomials with              1205 (2002).
     high order zeros, Math. Comp. 75, 1541 (2006).              [45] nflverse,      nflverse-data:         automated     nfl-
[39] G. Amanatidis, H. Aziz, G. Birmpas, F. Fusco,                    verse     data     repository,   release   stats_player,
     S. Leonardi, and R. Reiffenhäuser, Revisiting the fair-          files            stats_player_reg_2015.csv            to
     ness of pure Nash equilibria of Round-Robin (2026),              stats_player_reg_2025.csv,         https://github.com/
     arXiv:2610.23686 [cs.GT].                                        nflverse/nflverse-data (2026), cC-BY 4.0; accessed
[40] A. Isaksen, M. Ismail, S. J. Brams, and A. Nealen, Catch-        2026-11-12 (2025) and 2026-11-28 (2015 to 2024).
     Up: A game in which the lead alternates, Game & Puzzle      [46] L. Levine and K. E. Stange, How to make the most of
     Design 1, 38 (2015).                                             a shared meal: plan the last bite first, Amer. Math.
[41] T. Khovanova and T. Madhavarapu, Fair duels after a              Monthly 119, 550 (2012), 1104.0961.
     false start (2026), arXiv:2610.00880 [math.CO].             [47] T. Kalinowski, N. Narodytska, T. Walsh, and L. Xia,
[42] T. Mori, H. Zhao, F. Mintert, J. Knolle, and R. Moess-           Strategic behavior when allocating indivisible goods se-
     ner, Rigorous bounds on the heating rate in Thue–Morse           quentially, in Proc. 27th AAAI Conf. Artificial Intelli-
     quasiperiodically and randomly driven quantum many-              gence (2013) pp. 452–458.
     body systems, Phys. Rev. Lett. 127, 050602 (2021).          [48] I. J. L. Diaz, Fair turn orders for N players: code and
[43] J. Buhler, S. Golan, R. Pratt, and S. Wagon, Littlewood          data, Zenodo, version 3.0 (2026).
     polynomials, spectral-null codes, and equipowerful parti-
     tions, Math. Comp. 90, 1435 (2021), arXiv:1912.03491.
[44] D. W. Boyd, On a problem of Byrnes concerning poly-
     nomials with restricted coefficients, II, Math. Comp. 71,
