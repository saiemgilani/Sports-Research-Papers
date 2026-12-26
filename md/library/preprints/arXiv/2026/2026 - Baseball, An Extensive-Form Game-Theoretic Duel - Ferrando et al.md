<!-- source: library/preprints/arXiv/2026/2026 - Baseball, An Extensive-Form Game-Theoretic Duel - Ferrando et al.pdf -->
<!-- item: https://arxiv.org/abs/2607.29041 -->
<!-- authors: Sebastian E. Ferrando, Eli Kohn -->
<!-- machine conversion from the stored PDF via pdftotext, 2026-12-26; equations, tables and figures are NOT preserved - consult the PDF for those -->

# Baseball, An Extensive-Form Game-Theoretic Duel

                                                         Baseball, An Extensive-Form Game-Theoretic Duel
                                                                         Sebastian E. Ferrando, ∗1 and Eli Kohn, †2
                                                 1
                                                    Department of Mathematics, Toronto Metropolitan University, Toronto, Canada
                                                2
                                                    Department of Mathematics and Statistics, McGill University, Montreal, Canada


                                                                                             August 3, 2026
arXiv:2607.29041v1 [math.OC] 31 Jul 2026




                                                                                                Abstract

                                                    We formulate a baseball plate appearance as a finite two-person, zero-sum, extensive-form game with
                                                chance moves and imperfect information. Successive pitch cycles are connected through the evolving
                                                count, while the Batter chooses an action without observing the Pitcher’s current pitch selection. Ter-
                                                minal outcomes are valued through a run-expectancy utility that incorporates both runs scored during
                                                the plate appearance and the continuation value of the half-inning. We implement the sequence-form
                                                representation of the game, whose linear-programming formulation grows linearly with the game tree
                                                and permits exact minimax equilibrium computations for trees far beyond the practical range of the
                                                normal form. Nature’s transition probabilities are estimated from MLB Statcast data. We also estab-
                                                lish two complementary dynamic-programming interpretations. For general finite two-person zero-sum
                                                games with perfect recall, we show that the dual variables of the sequence-form best-response programs
                                                decompose into reach weights and conditional continuation values. Under the additional state-Markov
                                                assumptions of the baseball model, we prove that the full minimax equilibrium can be computed by
                                                backward induction over the twelve non-terminal counts. The resulting computations produce equilib-
                                                rium strategies, continuation values, and conditional and reach-weighted measures of the strategic cost
                                                of non-optimal actions.



                                           Introduction

                                              A baseball plate appearance is naturally a finite-horizon dynamic game. The strategic interaction unfolds
                                           through successive pitch cycles, the count records the accumulation of earlier outcomes, and each pitch may
                                           either terminate the plate appearance or change the continuation game. The players also face asymmetric
                                           information when choosing their current actions: the Pitcher selects a pitch, while the Batter chooses whether
                                           to Swing or Take without observing that selection. These features make the plate appearance a particularly
                                           concrete setting in which to study the formulation and exact computation of equilibrium behavior in a
                                           multi-stage game with chance moves, imperfect information, and endogenous stopping.

                                              Most existing game-theoretic treatments of the Pitcher–Batter confrontation do not retain this complete
                                           dynamic structure. A rich empirical literature has studied whether professional athletes follow optimal mixed
                                           strategies: Walker and Wooders [22] argue for minimax play in professional tennis, Kovash and Levitt [6]
                                           find systematic departures from Nash behavior in baseball and American football, and Palacios-Huerta [16]
                                           provides supporting evidence from penalty kicks. These studies, together with most game-theoretic models of
                                           the Pitcher–Batter matchup, treat a play or pitch as an isolated one-shot matrix game, sometimes specifying
                                             ∗ Corresponding author: ferrando@torontomu.ca
                                             † eli.d.kohn@gmail.com




                                                                                                   1

a separate game for each count. Sabermetric work [18], by contrast, develops detailed predictive models from
play-by-play data, most notably through the run-expectancy framework popularized by Tango, Lichtman,
and Dolphin, but does not generally place those models within a dynamic equilibrium computation.

   We model the complete plate appearance as a single extensive-form game in which the count develops
endogenously and determines the available continuation and stopping possibilities. Within each pitch cycle,
the Pitcher acts first, reflecting the physical order of play, but the Batter’s decision nodes following the
possible Pitcher actions belong to a common information set. The current interaction therefore imposes
the same non-observability restriction as a simultaneous-move game, while the extensive form preserves
the history dependence of the complete plate appearance. To compute its minimax equilibrium without
constructing the exponentially large normal form, we use the sequence-form representation introduced by
von Stengel [20]; see also Koller, Megiddo, and von Stengel [7]. Its realization-plan formulation has size
linear in the game tree and permits exact equilibrium computation for plate appearances involving multiple
pitches and richer action sets. Our objective is not to predict an individual pitch outcome, but to build and
solve a structurally consistent dynamic model in which strategies may depend on the observed history while
respecting the Batter’s lack of information about the current pitch choice.

   Our principal computational contribution is not a new sequence-form algorithm, but the formulation and
exact solution of the complete Pitcher–Batter interaction as an imperfect-information extensive game. As far
as we know, this is the first use of von Stengel’s sequence form to compute an exact equilibrium on the full
game tree of a plate appearance. Following the framework of Koller, Megiddo, and von Stengel [9], sequence-
form methods have overcome the normal-form bottleneck in games with millions of nodes, including linear-
programming approximations for heads-up Texas Hold’em [1], exact equilibrium computation in Rhode Island
Hold’em [5], and iterative double-oracle expansion of large zero-sum trees [2]. We bring this computational
framework to a sports interaction in which successive stages are linked by an evolving state, current actions
are chosen under asymmetric information, and terminal outcomes determine both immediate rewards and
continuation values. The sequence form thereby makes it possible to compute equilibrium behavior for the
plate appearance as one connected, multi-stage strategic interaction rather than as a collection of isolated
matrix games.

   A particularly close point of comparison is Mercier [13], who models the Pitcher–Batter interaction as
a family of simultaneous normal-form games indexed by the baseball state (R, O, C), with C denoting the
count. His payoffs incorporate both immediate and expected future runs, so the two approaches share a zero-
sum formulation, mixed strategic behavior, and a run-based valuation of outcomes. The principal difference
is dynamic. In Mercier’s model, the count selects the pitch-level game to be played; in our model, the count
is generated endogenously within a single extensive plate appearance and determines the continuation and
termination possibilities available from the current history. Behavioral strategies therefore connect decisions
across the possible evolution of the plate appearance, subject to the Batter’s information, while terminal
payoffs depend on the fixed initial base–out record through the run-expectancy utility. We abstract from
foul balls with two strikes, which would permit arbitrarily long plate appearances and substantially enlarge
the game tree; see Footnote 1.

   A second baseball paper bears directly on the modeling claim above. Douglas, Witt, Bendy, and Vorob-
eychik [3] propose a zero-sum stochastic game model of a full baseball at-bat, with the count as the state
variable and on-base percentage as the game’s value; they observe that such a game can in principle be solved
by classical stochastic-game methods, but do not supply a proof that this reduction is exact, do not use the
sequence form, and do not represent within-pitch imperfect information through an explicit information-set
structure. Our count-state recursion in Section 5.4 can be read as making rigorous, for the run-expectancy
utility and under the stated state-Markov assumptions, the reduction they propose informally; Theorems
5.5 and 5.8, by contrast, concern the general perfect-recall case and have no analogue in their paper.

  The paper makes three connected contributions, centered on the exact computation and interpretation of
equilibrium behavior in a dynamic game with imperfect information. First, we formulate the complete plate
appearance as a single extensive-form game in which the count develops endogenously and terminal outcomes
are valued according to the initial base–out record. We then implement the sequence-form representation


                                                      2

to compute exact minimax equilibria on the full imperfect-information tree. This replaces optimization over
the exponentially large space of complete pure-strategy plans by linear programs whose size is linear in the
game tree, thereby allowing substantially richer and longer plate appearances to be treated computationally.

   Second, for general finite two-person zero-sum games with perfect recall, we give a dynamic interpretation
of quantities arising from the sequence-form best-response programs. Using linear-programming duality,
strong duality, and complementary slackness, we show that their dual variables decompose as the product of
the weight of reaching an information set and the conditional value of continuing from that information set.
The resulting quantity coincides with the counterfactual value used in counterfactual regret minimization [25];
our contribution is not the quantity itself, but its direct derivation from von Stengel’s sequence-form best-
response program. This also clarifies the distinction between dynamic programming for a best response
against a fixed opponent and computation of the minimax equilibrium of the full game.

   Third, under the additional state-Markov assumptions of the baseball model, we prove that the full min-
imax equilibrium admits an exact state reduction and can be computed by backward induction over the
twelve non-terminal counts. With the full Pitcher action set, the recursion requires solving twelve local 8 × 2
zero-sum matrix games. Building on the resulting equilibrium strategies and continuation values, we intro-
duce conditional and reach-weighted measures of the cost of a non-optimal action at each count and record.
These measures identify, after accounting for the probability of reaching each count, the situations in which
strategic choices matter most. Thus, the sequence-form and count-state computations play complementary
roles: the former applies to the full history-dependent game, while the latter provides a sharper reduction
when the count is a sufficient state.

  The remainder of the paper is organized as follows. Sections 1–2 formulate the plate appearance as an
extensive-form game with chance moves and imperfect information and embed it in its baseball context:
the game tree, information partitions, and the Batter’s perfect recall in Section 1; the base–out records,
run-expectancy utility, and Nature’s Statcast-estimated transition kernel in Section 2. Section 3 shows why
the normal form is computationally intractable, and Section 4 introduces the sequence-form realization plans
that avoid this bottleneck. Section 5 develops the two dynamic-programming results described above: the
reach-weighted continuation-value interpretation of the best-response duals (Theorems 5.5 and 5.8), and
the count-state minimax recursion and its strategic-leverage measures (Proposition 5.1). Section 6 reports
numerical equilibria and compares model-implied swing probabilities to empirical Statcast frequencies. The
appendices collect standard normal-form LP results, the perfect-recall proof, and the sequence-form programs
used in the computations.



1      Game Theory Model

    The model is designed to capture the following features of the interaction:


    1. The plate appearance is treated as a sequential process in which decisions depend on the observed
       history of play rather than as a collection of independent pitch-level choices. The evolving count and
       prior actions are therefore incorporated explicitly into the game’s records.
    2. The interaction involves imperfect information: the batter does not observe the pitch type prior to
       the pitch. Consequently, batting decisions are made without knowledge of the pitcher’s realized pitch
       choice.

    3. The extensive-form representation imposes consistency conditions on strategies across histories and
       information sets. In particular, admissible pitch-selection behavior must arise from behavioral strategies
       defined on the underlying sequential game.
    4. The payoff structure incorporates initial records and continuation values (reflecting how the present
       plate appearance seats in the dynamical state of the game) and a stopping rule. These features act as


                                                        3

      boundary conditions to the full plate appearance. Therefore, strategic actions are evaluated through
      their effect on the subsequent evolution of the plate appearance and dependent on its embedding into
      the overall game.


  The formal model introduced below is constructed to make these features explicit while remaining com-
putationally tractable through a sequence-form representation.


1.1    Primitives

  We model a plate appearance in the traditional game theoretic framework as an extensive-form game with
chance moves and imperfect information. That is, we consider a rooted infinite directed tree, T = (V, E),
with root x0 . Each vertex v ∈ V is owned by one of three players

                                  P := {Pitcher (P), Batter (B), Nature (N)}

We refer to the Pitcher (P) and the Batter(B) as being strategic players. Let Vi ⊆ V denote the set of
vertices owned by player i ∈ P. Then {VP , VB , VN } form a partition of the sets of vertices in V , i.e.:
V = VP ∪ VB ∪ VN and Vi ∩ Vj = ∅ for all i ̸= j.

   Let X be the set of paths in the tree, i.e. a sequence {Xk }k≥0 of connected nodes with X0 = x0 ; the
framework assumes that a map τ : X → {1, 2, . . .} is available which is a stopping time in the following
sense: given X, X ′ ∈ X such that Xk = Xk′ , for 0 ≤ k ≤ τ (X), it then follows that τ (X ′ ) = τ (X). Relying
on τ we will work with the stopped tree defined as containing finite paths X = (X0 , X1 , . . . , Xτ (X) ) and will
refer to Xτ (X) as a terminal node or leaf which we will also write as Xτ . An explicit stopping time τ will
be introduced in Definition 1.3 below once some preliminary modeling choices have been made. It should be
clear from context when we refer to the background infinite tree or the stopped tree.

  At each node x owned by i ∈ P, there is a set of available actions:


   • AP = Θ × Λ, where Θ = {Fastball, Offspeed} and Λ = {Bottom, Middle, Top, Chase} is the pitcher’s
     action set.
   • AB = {Swing, Take} is the batter’s action set.
   • AN = {Single, Double, Triple, HomeRun, Out, Strike, Ball} is Nature’s action set.

                                                                                               a
  Each directed edge e = (x, x′ ) ∈ E, represents an action taken at node x. We write x −→ x′ to denote the
                     ′
edge joining x and x . The edge is labeled by action a ∈ Ai for the case that x ∈ Vi ; traversing this edge
corresponds to player i choosing action a, after which the game transitions from x to the successor node x′ .

  Owners of vertices alternate deterministically in a fixed order from Pitcher → Batter → Nature. The root
node x0 is owned by the Pitcher. We refer to Figure 1 for a visualization of the sequential actions and the
game tree.

   We also identify nodes with the results of actions, i.e. VB ⊆ AP , VN ⊆ AB and VP ⊆ AN ; it will also
follow from our constructions that the leaves for our stopped tree will be actions from nature. On the other
hand, the root node x0 will be the empty set (which could be considered to be the first action by nature).


1.2    The history set H

  We define the history h associated to a node x as the sequence of action labels encountered along the
unique path segment from the root x0 to x. Each node x ∈ V has a unique history since the path segment


                                                        4

from the root to x is unique. Formally, a history is a finite sequence of action labels h = (a1 , . . . , ak ) such
that there exist vertices x1 , . . . , xk ∈ V , xk = x, with
                                                     a         a       a
                                                 x0 −→
                                                     1     2
                                                       x1 −→        k
                                                             · · · −→ xk .
We denote by H the set of all such histories, notice that for each such x-given history h = (a1 , . . . , ak ), there
is a set of paths Xx ⊆ X defined by Xx = {X ∈ X : Xk = x}.
Definition 1.1 (Set Z of terminal histories). Let Z ⊂ H be the set of terminal histories, i.e. h ∈ Z if and
only if h = (a1 , . . . , aτ (X) ) where Xτ = x and x is the node associated to h. A terminal history will represent
the entire sequence of actions for a completed plate appearance. The terminal vertex x ∈ V corresponding
to a terminal history z ∈ Z has no outgoing edges.

  We note that, in order to give meaning to the stopping time associated with a given path in the baseball
setting, we must retain certain information about the history corresponding to a node in the tree. In
particular, we need to keep track of the accumulation of previous actions by nature that resulted in either
a ball or a strike. This is important because, once four balls or three strikes have been accrued during a
plate appearance, the plate appearance terminates and results either in a walk (with the runner advancing
to first) or in an out, respectively. We refer to Section 2 for the introduction of some minimal vocabulary to
describe the baseball game.
Definition 1.2 (Count). Let count : H → N≤4 × N≤3 be a function mapping a history to its pitch count,
expressed as the tuple (Balls, Strikes). For any history h = (a1 , . . . , ak ), we define:
                                                 k              k
                                                                                 !
                                                X               X
                                  count(h) =        1ai =Ball ,   1ai =Strike
                                                         i=1           i=1


  One pitch cycle consists of the ordered triple of moves
                                                   
                                       aP , aB , aN ∈ AP × AB × AN .
Because a count of four balls or three strikes can be reached only once, and because an in-play event ends
the appearance immediately, every history has a length of at most 6 pitch cycles.1

  Next we introduce an explicit stopping time τ required by our setting, it encodes the end of a plate
appearance in our model.
Definition 1.3 (Stopping Time τ , Stopped Histories and Terminal Nodes). Consider a path X ∈ X we
define τ : X → N by taking τ (X) to be the smallest index k such that x = Xk−1 is a node in V owned by
                                                          ak
Nature and there exists a Nature’s action aN = ak , Xk−1 −→  Xk , satisfying:
      
      aN = Ball
                                                     and count(h) = (3, s) with s ≤ 2 (Walk),
      
        aN = Strike                                   and count(h) = (b, 2) with b ≤ 3 (Strikeout),
      
      
        aN ∈ {Single, Double, Triple, HomeRun, Out}     (In-play event),
      

where h ∈ H denotes the action history associated to x. The history h′ = (h, aN ), achieved by extending
the history h with Nature’s action aN , is then a terminal history (as per Definition 1.1 above). Xτ = Xk is
called a terminal node.

  From the above definition, it follows that τ is indeed a stopping time. Note that τ (X) ∈ {4, 7, 10, . . .} as
actions along paths come in groups of pitch cycles (each such of length 3). Therefore the number of pitch
cycles can be defined by
                                                      τ (X) − 1
                                             ρ(X) ≡             .                                            (1)
                                                          3
   1 This modeling choice is a deviation from the true nature of a plate appearance in baseball. In fact, it is possible to have

a foul ball at two strikes, which extends the plate appearance without updating the count. However, as we will see, allowing
for this possibility increases the size of the game tree significantly and thus the computational complexity of solving for the
minimax solution. Thus, we do not allow for this possibility.


                                                                   5

1.3    Information Sets

  For each strategic player i ∈ {P, B, N }, the set Vi is partitioned into sets Uij , j ∈ {1, . . . , ki }, where each
Uij is an information set.  Ui is the collection of all information sets Uij , j ∈ {1, . . . , ki } and is called the
information partition of player i. We denote A(Uij ) := A(x), x ∈ Uij , as the action set of the information
set. In the specific context of our extensive form game tree, we have the action set at a node x is uniquely
determined by the owner of x, and all nodes owned by the same strategic player have the same available
action set, that is A(x) = Ai , for x ∈ Vi . Each information set Uij has the property that A(x) = A(x′ )
whenever x and x′ are in the same information set Uij .

  We interpret the nodes in an information set to be indistinguishable. That is, if x and x′ are both in Uij ,
player i knows that the play of the game reached information set Uij , but he does not know which specific
node in the information set has been reached ([15]).

  Concretely, we define each information set in the information partition of the Pitcher as a singleton.
That is, every information set UPj contains exactly one node x ∈ VP . This corresponds to the Pitcher
knowing/observing nature’s outputs; in particular, P has perfect recall. In the context of the game tree, this
means that the Pitcher knows exactly which vertex they are at when they are called on to make a decision. On
the other hand, we model the Batter’s uncertainty when facing the present pitch by defining his information
partition so that he cannot discern the most recent action taken by the Pitcher. Mathematically, for every
Pitcher’s node x ∈ VP , the set of all its immediate child nodes forms a single information set for the batter.
Formally, UB = {UBx }x∈VP , where:

                                 UBx = {x′ ∈ VB | (x, x′ ) ∈ E} for each x ∈ VP .


  We interpret the above definition of the information partition UB as the Batter not being able to discern
the most recent action the Pitcher took. Figure 1 displays UB1 , the first appearing Batter information
set. Importantly, the Batter is able to remember previous actions by the Pitcher and Nature outcomes, as
otherwise the Batter would not have the property of perfect recall (see Proposition 1.1 below).

  Finally, each information set for Nature is also a singleton corresponding to the possible outputs of the
                           x
Batter. Formally, UN = {UN   }x∈VB , where:
                                  x
                                 UN = {x′ ∈ VN | (x, x′ ) ∈ E} for each x ∈ VB .

Definition 1.4 (Perfect Recall [11] ). A player i is said to have perfect recall if the following two conditions
hold:

   1. No information set of player i intersects the path from the root to any terminal node more than once.
   2. If two nodes x, x′ are in the same information set Uij , then the sequence of player i’s past information
      sets and the actions player i took at those information sets must be identical along the unique paths
      leading to x and x′ .

  Intuitively a player has perfect recall if they remember all actions they made throughout the play of a
game.

Proposition 1.1. The batter has perfect recall.

Proof that the Batter has perfect recall. We verify the two conditions in the definition of perfect recall.

  First, fix a Batter information set UBx , where

                                           UBx = {x′ ∈ VB : (x, x′ ) ∈ E}



                                                          6

for some Pitcher node x ∈ VP . Thus, every node in UBx is an immediate child of x. A path from the root to
a terminal node can leave x through only one outgoing edge and therefore can contain at most one node of
UBx . Hence no Batter information set is encountered more than once along a terminal path.

  Second, let v, v ′ ∈ UBx . Since v and v ′ are both children of the same Pitcher node x, the unique paths from
the root to v and to v ′ coincide up to and including x. They may differ only in the final edge from x, which
represents the Pitcher’s current, unobserved action. Consequently, before reaching the current information
set UBx , the Batter has encountered exactly the same earlier information sets and has taken exactly the
same actions at those information sets along both paths. This verifies the second condition of perfect recall.
Therefore, the Batter has perfect recall.

  Because every information set in the Pitcher’s partition UP is a singleton, it trivially follows that the
pitcher also has perfect recall. 2

                                                                                                                                                                 Action Spaces:
                                                                                                                                                                 AP (8 actions): Θ × Λ
                                                                                                                                                                 AB (2 actions): {Swing, Take}
                                                                                                                                                                 AN (7 actions): {Single, Double, . . . }
                                                                                                   P
                                                                                            hase
                                                                                  e




                                                                      om
                                                                                  n




                                                                                                                                Cu
                                                                                                         Slide

                                                                                                                        Sl                  Cu
                                                                               Zo




                                                To
                                                   p               tt
                                                                                          p, C




                                                                                                                        id         r             rve
                                          ll,                    Bo                                                      er         ve               ,C
                                                                             p,




                                         a                  l,                                                                         ,   Zo
                                     stb
                                                                                                                           ,C                             ha
                                                                                                           r, Zo



                                                         al
                                                                        eu


                                                                                       ngeu




                                Fa                  tb                                                                                          ne          se
                                                                      ng




                                                                                                                             ha
                                                s
                                             Fa
                                                                  ha




                                                                                                                               se
                                                                                                             ne
                                                                                      Cha
                                                                 C




                                                                 Batter’s Information Set (UB )

              B           B                      B                                    B                          B                          B                        B                B

              ..           ..                       ..                                                             ..                       ..                        ..              ..
               .            .                        .            Swing                          Take               .                        .                         .               .


                                                                      N                            N

                                                                        ..
                                                                         .
                                                                                  le
                                                                                            le
                                                                             le




                                                                                                                 St

                                                                                                                    B
                                                                                                         Out
                                                                                 ub
                                                                          ng




                                                                                                    HR
                                                                                       Trip




                                                                                                                     rik

                                                                                                                     al
                                                                        Si

                                                                               Do




                                                                                                                        l
                                                                                                                          e




                                                 P                    P               P            P             P              P           P


Figure 1: The figure displays the possible actions of our three players and the first information set UB1 for
the Batter.


1.4     Nature’s moves and filtered space (Ω, F) = {Fk }.

  Nature is not a strategic player it selects actions by a fixed behavioral strategy βN . The later are probability
distributions over Nature’s action set AN ; details on how we model βN are in Section 2.3. For future reference,
as we will need to enlist Nature as a formal player in von Stengel’s approach, we mention that the information
       j
sets UN  are singletons and correspond to the children that result from Batter’s actions.

   In this section we indicate the factorization of the joint (discrete) probability for each atom z ∈ Z condi-
tional on a joint strategy for Batter and Pitcher.
   2 This is a standard observation; see [4] immediately after Def. 5.2.2 (“Clearly, every perfect-information game is a game of

perfect recall”).




                                                                                                             7

  It is convenient to introduce the usual base space probabilistic notation Ω := Z for the set of terminal
histories. Define the set Hk := {h ∈ H : |h| ≤ k pitch cycles} and truncation maps πk : Ω → Hk , for k ≥ 0,
as follows:

    • The history of z up to and including the k’th batter move,
    • The full history z if the plate appearance ends before k pitch cycles.

  The truncation stops after the batter’s action — rather than after the full cycle (akP , akB , akN ) — so that
Fk captures the information available strictly prior to Nature’s move in cycle k, ensuring P(AkN = a | Fk )
conditions on a σ-algebra that does not yet contain the outcome being measured.

  The maps πk induce an equivalence relation on Ω where z ∼k z ′ if and only if πk (z) = πk (z ′ ). For
any z ∈ Ω, its equivalence class is [z]k = {z ′ ∈ Ω : πk (z ′ ) = πk (z)}. Define the sigma algebra at time
k as Fk := σ(πk ), which is the σ-algebra generated by the partition of Ω into these equivalence classes
{[z]k : z ∈ Ω}. Define random variables Aki : Ω → Ai , i ∈ {P, B, N }, as the actions taken by the Pitcher,
Batter, and Nature respectively at pitch cycle k. The events {AkP = aP }, {AkB = aB }, and {AkN = aN }
are the corresponding measurable subsets of Ω. In particular, the conditional probability of Nature taking
action a ∈ AN at cycle k, given the history up to the Batter’s move in that cycle, is:
                                                   P(AkN = a | Fk ).

  Let z ∗ ∈ Ω be a terminal history associated to terminal node Xτ∗ and x∗ be the node in path X ∗ owned
by nature during pitch cycle j (naturally we take j ≤ ρ(X ∗ )). The associated history h∗ , to the node x∗ ,
corresponds to the sequence of choices made in the first j cycles of the plate appearance up to, and including,
the Batter’s current action:
                                                                                    j∗ j∗
                              h∗ = πj (z) = (a1∗   1∗ 1∗ 2∗ 2∗ 2∗
                                              P , aB , aN , aP , aB , aN , . . . , aP , aB ).

For each pitch cycle k ∈ {1, . . . , j} we have:
           {AkP = ak∗              k        k∗                                                 k∗
                   P } = {z ∈ Ω : AP (z) = aP } = {z ∈ Ω : the pitcher’s action in cycle k is aP }

            {AkB = ak∗              k        k∗                                                k∗
                    B } = {z ∈ Ω : AB (z) = aB } = {z ∈ Ω : the batter’s action in cycle k is aB }


  Next we introduce the (natural) conditional independence assumption for our baseball environment; we
assume that the distribution of Nature’s choice for akN on the current pitch depends exclusively on the actions
chosen by the Pitcher and Batter during this specific cycle, and is conditionally independent of all preceding
cycles given the current actions. Mathematically, this allows us to collapse the conditioning on the full path
down to the current cycle’s events:


                    P(AkN = akN | Fk )(z ∗ ) = P AkN = akN | {AkP = ak∗      k    k∗
                                                                                      ∗
                                                                     P } ∩ {AB = aB } (z ).                 (2)
The above expression is conveniently modeled as there is an abundance of data available (see our Section
2.3). This completes the specification of the probability transition measures at every Nature node across the
game tree which is put to work in Section 3.



2     Plate Appearance Model

2.1    Records

  Our baseball model has a record quantity that records information of a game at a given plate appearance
within a half-inning. We define the record variable s that encodes the runners on base and the number of


                                                            8

outs B. The variable s will also be referred, occasionally, as a state. The number of runners on base as a set
is OB := {∅, 1, 2, 3, 12, 13, 23, 123}. We write the number of outs in the game as the set O := {0, 1, 2}.
Definition 2.1. We define the set of records R as,

                          R := OB × O,      elements of R are denoted s = (ob, o).

                                  
  For example, s = (ob, o) = 12, 2 ∈ R, corresponds to runners on first base and second base with two
outs recorded.

  The following definition is motivated by the need to define a function that maps the current record, and
the results of a plate appearance (a terminal history) to a new record.

  A function f is introduced next, its intent is to approximate baseball dynamics in a computationally
tractable way. In reality, runner advancement depends on many contextual variables (e.g., runner speed,
batted-ball location, and defensive decisions). Our implementation abstracts away these factors and instead
uses a fixed rule-based heuristic that deterministically updates base occupancy and outs as a function of
z ∈ Z.
Definition 2.2 (Record-transition map). We define a function

                                         f : R × Z −→ R ∪ {(∅, 3)}

by cases as follows:


  1. Out If z ∈ {Out, Strikeout} and o < 2, then one out is recorded (o′ = o+1) and the base occupancy
     is unchanged:
                                       f ((ob, o), z) = (ob, o + 1).
     If o = 2, the additional out is the third out and ends the current half-inning. We represent this terminal
     situation by
                                                 f ((ob, 2), z) = (∅, 3).

  2. Walk If z = Walk, the batter advances to first and existing runners advance only when forced: if
     first base was occupied then the runner on first is forced to second; if second was also occupied then
     the runner on second is forced to third; if all three bases were occupied then one run scores.
  3. Single. If z = Single, the batter reaches first and existing runners advance according to a deter-
     ministic case distinction intended to reflect typical outcomes: runners in scoring position are advanced
     home, and runners on first base advance to third base.
  4. Double. If z = Double, the batter reaches second; runners on second and third are assumed to score,
     and a runner on first advances to third base.
  5. Triple. If z = Triple, all existing runners score and the batter reaches third.

  6. Home run. If z = HR, all existing runners score (including the batter) and the bases are cleared.

  The record (∅, 3) is used only to represent the end of the half-inning and is not an element of the ordinary
record space R. For purposes of the utility calculation, we set

                                               RE((∅, 3)) = 0.




                                                      9

2.2    Utility function

  The basic baseball terminology used in this section is collected in Appendix A. Fix an initial base–out
record s− ∈ R, which places the plate appearance within the larger evolution of the half-inning. The count
and the stopping rule determine the continuation and termination possibilities available during the plate
appearance; see Definitions 1.2 and 1.3. A terminal history z ∈ Z ends the plate appearance and produces
the successor record
                                              s+ = f (s− , z),
together with r(s− , s+ ) runs scored during the transition. The utility should therefore reflect both the runs
scored immediately and the effect of the terminal outcome on the expected continuation of the half-inning.

  To define the utility of a terminal history z ∈ Z, we use the baseball measure Run Expectancy (RE),
popularized by Tom Tango [18]. There are eight possible base-occupancy configurations and three possible
numbers of outs, giving the 24 records in R. For each record s ∈ R, RE(s) is the expected number of runs
scored from that record until the end of the half-inning. These values are estimated empirically by averaging
the number of subsequent runs scored whenever the corresponding record occurs. We use the run-expectancy
values reported by Tom Tango [19], together with the terminal convention RE((∅, 3)) = 0 introduced after
Definition 2.2.

  Importantly, the RE value is sensitive to the record of the game. That is, the utility of a single is larger
in a higher leverage record of the game, this matches our intuition that a single with the bases loaded is
more valuable than a single with no runners on base. There are other metrics that measure the “utility” of
a terminal event like linear weights. Furthermore, Yee and Deshpande [24] generalized the run expectancy
measure by conditioning on more record’s parameters like score differential, inning, baserunners and count.
For the purposes of our model we are satisfied with the record dependence coarseness of RE. We define
the utility of a terminal event {Single, Double, Triple, HomeRun, Out, Walk} as the difference of the run
expectancy of the record before and the record after, plus the runs that were scored between the states.

  Writing the records, before and after the terminal history h, as s− , and s+ respectively (see Definition 2.1
for records), this utility function is formally given by:
Definition 2.3. Define the utility functions uB , uP : Z × R → R by:

                     u(z) ≡ uB (z, s− ) ≡ RE f (s− , z) − RE(s− ) + r s− , f (s− , z)
                                                                                    


                                uP (z, s− ) := −uB (z, s− ),   ∀ z ∈ Z, s− ∈ R,
where r(s− , s+ ) ∈ {0, 1, 2, 3, 4} is the number of runs scored during the state transition s− → s+ . Notice
that s− is a fixed external parameter namely, the record at the start of the plate appearance.

   For a fixed initial record s− , the utility of a terminal history depends only on its terminal plate-appearance
outcome and on the resulting record transition. In particular, an Out and a Strikeout have the same utility,
because they produce the same successor record and score the same number of runs. Thus, the seven
terminal outcomes generate at most six distinct utility values, and further numerical coincidences may occur
for particular run-expectancy values. The same terminal outcome may also have different utility under
different initial records, since both the initial run expectancy and the resulting record depend on s− .


2.3    Modeling Nature’s distribution

  A behavioral strategy for player i is a collection of probability distributions {βij }U j ∈Ui , with one distri-
                                                                                           i

bution associated with each information set Uij . For every Uij ∈ Ui , the distribution βij is defined on the
corresponding action set A(Uij ). For Nature, the behavioral distribution at an information set depends on


                                                        10

                                                                                                          j
the Pitcher and Batter actions in the current pitch cycle. More precisely, if the Nature information set UN
                                  j   j
is preceded by the action pair (aP , aB ), we set
                                                                  
                         j
                       βN  (aN ) = P AN = aN AP = ajP , AB = ajB ,         aN ∈ AN .

Thus, Nature need not use the same distribution at every information set. Rather, we assume that the
same conditional probability kernel is used at all Nature nodes preceded by the same current Pitcher–Batter
action pair, independently of the earlier history.

   We obtain MLB Statcast pitch-level data for April 2024 from Baseball Savant [12], using the baseballr
package [17]. Each observed pitch is mapped to the action spaces of the game. Pitch type is classified as
either fastball-family or offspeed, while pitch location is classified as top, middle, bottom, or chase. The
Batter’s action is recorded as either swing or take, and the observed result is mapped to Nature’s action set

                              AN = {Ball, Strike, Out, Single, Double, Triple, HomeRun}.

                                            j
  The conditional probabilities defining βN   are estimated using a multinomial logistic regression with Na-
ture’s action as the categorical response and the current Pitcher and Batter actions as explanatory variables.
For a fixed baseline outcome a0N ∈ AN , the model takes the form
                             P(AN = aN | AP = aP , AB = aB )
                       log                                    = ηaN (aP , aB ),          aN ̸= a0N ,
                             P(AN = a0N | AP = aP , AB = aB )
where the functions ηaN are determined by the chosen regression specification.



3      Strategic Form

3.1     Pure and Mixed Strategies. Game in Normal Form

   Suppose we have Li information sets for player i ∈ {P, B}. As in Section 1.3, we denote the collection of
information sets by Ui = {Uij }L
                               j=1 . Assuming a fixed ordering of the information sets, Definition 3.1 below
                                 i


defines a pure strategy for player i as a tuple of length |Ui | where the entry at component j is the unique
action specified at information set Uij .
Definition 3.1 (Pure strategies [11]). A pure strategy si , i ∈ {P, B}, is a function from each of the players’ in-
formation sets to the set of actions available at that the information set. Using the notation si = (s1i , . . . , sL
                                                                                                                    i ),
                                                                                                                     i


we let:
                       sji : Uij → A(Uij ),    subject to sji (x) = sji (x′ ) for all x, x′ ∈ Uij
i.e. the sji are constant functions on their domains.

    For example, a strategy for the pitcher can be written as:

                                              sP = ( a1P , . . . , ajP , . . . , aL
                                                                                  P ),
                                                                                    P




where sjP (UPj ) = ajP for all j ∈ {1, . . . , LP }.

  Therefore, the set of pure strategies for player i is a cartesian product; i.e. si as in Definition 3.1 belongs
to:                                                   Y
                                              Σi ≡         A(Uij ).
                                                             Uij ∈Ui

Definition 3.2 (Strategy Profile). Let ΣB and ΣP be the set of all pure strategies for batter and pitcher
respectively. A strategy profile is a fixed tuple (sB , sP ) ∈ ΣB × ΣP .


                                                                11

   Note that with a fixed strategy profile, the actions by both the pitcher and batter for the entire plate
appearance are predetermined at the start of the game. The variability in the possible terminal outcomes
is a result of any unpredictability from nature’s moves. The following definition quantifies the conditional
probability of a terminal outcome given a fixed strategy profile.
Definition 3.3 (Conditional pathwise probabilities). For each tree path X, its terminal                    node Xτ gives an
associated terminal history z in Z with z = a1P , a1B , a1N , a2P , a2B , a2N , . . . , akP , akB , akN and k = ρ(X) (where
                                          ⋆                         ⋆
ρ(X) is given in (1)). Let sP (UPj ) = ajP and sB (UBj ) = ajB be a given strategy profile. The (discrete)
probability of reaching atom z, conditioned on a strategy tuple (sB , sP ), is defined to be the probability of
the concatenated nature’s actions along the terminal history z while being consistent with the fixed actions
in (sB , sP ):
                                       k
                                     Y
                    µ z | (sB , sP ) =    P(AjN = ajN | Fj )(z) · 1{sP (z)=aj⋆ , sB (z)=aj⋆ } (z),                       (3)
                                                                                   P          B
                                          j=1

where si (z) ≡ si (X ∩ Ui ) = s(X ∩ Uij ) = s(uji ) and uji is any node in X ∩ Uij . As in subsection 1.4, we have
the sequence of sigma-algebras Fk indexed by completed pitch cycles. The expresssion P(AjN = ajN | Fj )(z)
is handled by our assumption in (2).
Remark 1 (Alternative notations in Game Theory). While Definition 3.3 deviates somewhat from the be-
havioral transition specification used in traditional game theory texts the end result is the same. The standard
presentation of extensive-form games, assigns a probability of 1 to actions aligned with a pure strategy profile
and 0 probability otherwise. Under that paradigm, one would define a joint transition probability pi (z | sB , sP )
for each pitch cycle i as:
                                     (            ⋆                            ⋆                   ⋆
                                       P(AjN = ajN | Fj )(z) if sP (UPj ) = ajP and sB (UBj ) = ajB
                 pj (z | sB , sP ) =
                                       0                     otherwise

The path probability for the entire sequence would then factorize in terms of these behavioral transitions:
                                                             k
                                                           Y
                                          µ z | (sB , sP ) =   pi (z | sB , sP )
                                                              i=1

In our notation, the indicator function 1{... } (z) acts as this exact piecewise condition: it evaluates to 1
cycle-by-cycle if the fixed path z is consistent with the strategy profile (sB , sP ), and instantly zeroes out the
entire product if any strategy choice deviates from the terminal history under evaluation.
Definition 3.4 (Expected Utility). Let U (sB , sP ) be the expected payoff of the strategy profile (sB , sP ).
That is,                                        X                   
                                U (sB , sP ) :=     µ z | (sB , sP ) · u(z),                              (4)
                                                       z∈Z

where the utility function u(z) was defined in Definition 2.3 (in particular u(z) = uB (z)).

  Assuming a zero-sum structure where U (sB , sP ) represents the expected utility of the batter, the game’s
payoff matrix U is constructed by computing these values for all (sB , sP ) ∈ ΣB × ΣP , where rows correspond
to batter strategies and columns correspond to pitcher strategies.

   Finally, a mixed strategy πi for player i is a probability distribution on Σi , the set of those strategies is
denoted by ∆(Σi ). Writing π ≡ (πB , πP ) allows us to define the expected payoff associated to a mixed
strategy:
                 X                                      X X                                         
       U (π) ≡         πB (sB ) U (πB , πP ) πP (sP ) =           πB (sB ) πP (sP ) µ z | (sB , sP ) · u(z), (5)
                 (sB ,sP )                                (sB ,sP ) z∈Z

A special way to define a mixed strategy is to randomize pure strategies locally, namely by indicating a
probability distribution over the set of possible actions for each information set. Such an alternative way to
set probabilities is called a behavioral strategy.


                                                             12

  The specification of 2-tuples π = (πB , πP ), where πi are probability distributions on Σi , and U (π) as in
(5), define what is called a game in normal form.


3.2    Combinatorial Complexity and Computational Intractability

  The standard normal-form linear programs, [11, 14], (24) and (25); see Appendix B, establish the existence
and characterization of a minimax equilibrium. Their direct computational use, however, requires the payoff
matrix indexed by the players’ complete pure-strategy plans. In a multi-stage extensive game, the number
of such plans grows exponentially with the number of information sets, even though the game tree itself
gives a much more compact description of the interaction. The following count illustrates the resulting
computational obstruction in the plate-appearance model.
Remark 2. The number of pure strategies for the Batter and Pitcher grows exponentially with the size of
the tree. The number of information sets for either player is O(bm ), where b is the effective branching factor
per pitch cycle and m is the maximal number of pitch cycles. In our game,

                                               b = 8 · 2 · 2 = 32,

corresponding to eight Pitcher actions, two Batter actions, and at most two Nature outcomes, Ball and
Strike, that allow the plate appearance to continue. This is an upper bound: at three balls, a further Ball
terminates the plate appearance; at two strikes, a further Strike terminates it; and at a full count, neither
outcome produces a continuation. As remarked in Section 1.2, the maximum depth       of our tree is 6 pitch
                                                                                  6
cycles. Hence the number of pitcher, batter, and
                                                 nature
                                                        information  sets isO 32  . By Definition 3.2, the
                                                    6                              6
number of pure strategies for the pitcher is O 8(32 ) , and for the batter O 2(32 ) .

                                                                                         6      6
                                                                                                   
  Consequently, populating the payoff matrix U ∈ R|ΣB |×|ΣP | requires evaluating O 8(32 ) · 2(32 ) matrix
entries. Hence, even though the linear program runs in polynomial time with respect to the input, since the
input is exponential with respect to the size of the tree, it is intractable to use Theorem B.2 to solve for
a minimax solution. This limitation directly motivates the transition to the sequence-form formulation of
von Stengel [7], which bypasses the pure strategy space entirely by framing the optimization over realizable
sequence paths whose growth is strictly linear with respect to the size of the game tree.

   The described computational obstruction can be bypassed whenever all players have perfect recall (as
is the case in our model). The reason is Kuhn’s Theorem ([10]) that indicates that, for each player i with
perfect recall, any of his mixed strategies has an equivalent behavioral strategy. The notion of equivalent here
means that the said strategies induce the same terminal probabilities. A behavioral strategy is specified by
local action probabilities at the player’s information sets. Thus, the number of probability variables required
to represent such a strategy grows linearly with the size of the game tree, whereas the number of complete
pure strategies underlying a mixed-strategy representation grows exponentially. This computational saving
is incorporated into von Stengel’s sequence-form linear programs, which we describe next.



4     von Stengel’s Sequence Form

  The computational obstruction identified in Subsection 3.2 arises from representing strategies as prob-
ability distributions over complete pure-strategy plans. Von Stengel’s sequence form [20, 21] avoids this
obstruction by representing each strategic player through the sequences of that player’s own actions along
the game tree. Pure strategies for the Pitcher and Batter are therefore replaced by sequences, introduced in
Definition 4.1, and behavioral strategies are encoded by realization plans assigning nonnegative weights to
those sequences subject to linear flow constraints. Nature’s moves are incorporated in the same sequence-
based representation, but with the realization plan induced by the fixed behavioral strategy βN introduced in


                                                        13

Section 2.3. For games with perfect recall, realization plans are equivalent to behavioral strategies and lead
to linear-programming formulations whose dimensions grow linearly with the extensive game tree. This pro-
vides the computational representation used below to construct and solve the Pitcher–Batter game without
enumerating its exponentially large normal form. The presentation in this section follows [20].
Definition 4.1 (Sequences). The sequence for a player i defined by a node n of the game tree is the unique
sequence of edge labels for the edges leaving a node owned by player i on the path from the root to node n.
Such sequence is denoted σi (n)

Therefore, sequences for a player i are the restriction of a history (see Section 1.2) to i’s own moves.

Proposition 4.1. Every node in an information set UPi for Pitcher (respectively Batter) defines the same
sequence for the Pitcher (respectively Batter).

Proof. As shown in Section 2 both the pitcher and batter have perfect recall. Thus, by Definition 1.4 for two
nodes x, x′ ∈ UPi , the information sets that intersect the path from the root to x, x′ , as well as the actions
taken at those information sets are the same. Thus, it follows that the sequences defined by x and x′ must
be the same.

   Sequences represent an alternative description of strategies. We inductively define the set of sequences for
a strategic player i ∈ {P, B, N } as follows: let Ui represent the collection of all information sets for player
i. Consider an information set v ∈ Ui . By Proposition 4.1, every node x ∈ v shares the identical history
of actions chosen by player i. We can therefore uniquely define σv as the sequence of player i’s actions
leading from the root of the game tree to the information set v. If player i takes an action a ∈ Ai (v) at
this information set, we denote the single concatenated sequence that appends action a to the history as
σv a. The set of all sequences Si for player i is then constructed by taking the union of the empty sequence
(representing the root) and all possible valid action extensions across their information sets:

                                    Si := {∅} ∪ {σ ≡ σv a | v ∈ Ui , a ∈ Ai (v)},

where σv a ≡ σv ∪ {a} and so si ∈ Si is a set whose elements are (results of) actions.PIt follows that the
total number of sequences for player i is linear in the size of the game tree: |Si | = 1 + v∈Ui |Ai (v)|. This
demonstrates the compactness of the sequence form representation
                                                         Q              when compared to the pure strategy
space, whose cardinality grows multiplicatively: |Σi | = v∈Ui |Ai (v)|.


4.1    Realization Plans

  Analogous to mixed strategies, a realization plan assigns the probability with which a sequence is played.
Given a behavioral strategy βi , the induced realization plan ri : Si → R is defined on the sequence si ∈ Si
by                                                      Y
                                             ri (si ) =   βi (c).                                        (6)
                                                          c∈si


  We say the realization plan ri , defined above, is induced by βi .

Remark 3. Below, we will also rely on a more precise notation namely:


                                                     βi (a | Uij ),
where a ∈ A(Uij ) for a given information set Uij . Clearly, for every Uij ∈ Ui , the functions βi (· | Uij ) satisfy:


  1. βi (a | Uij ) ≥ 0 for all a ∈ A(Uij ),


                                                          14

       P                   j
  2.    a∈A(Uij ) βi (a | Ui ) = 1.


   Instead of using a behavioral strategy to define a realization plan, we can characterize certain structural
properties that must be satisfied in order for a function to be a valid realization plan. Intuitively, these
are network flow constraints: a realization plan must assign probabilities to the extended sequences of an
information set v, such that the sum of the probabilities assigned to the extended sequences σv a equals the
probability assigned to the parent sequence σv . Furthermore, the probability assigned to any sequence must
be non-negative. Formally, these linear constraints are written as:



                                                                ri (∅) = 1,                                (7)
                                                      X
                                        ri (σv ) −            ri (σv a) = 0,   ∀ v ∈ Ui ,                  (8)
                                                     a∈A(v)

                                                                ri (σ) ≥ 0,    ∀ σ ∈ Si .                  (9)
Definition 4.2 (Realization plan). A function ri : Si → R that satisfies the linear equations (7)-(9) is a
realization plan.

  Notice that constraints (7)-(9) are automatically satisfied for Nature as its realization plans are defined
by βN which is fixed (being a non-strategic player). βN was introduced in Section 2.3.

   Conversely, every realization plan satisfying Definition 4.2 is induced by a behavioral strategy; see Propo-
sition C.1 in Appendix C.
Definition 4.3. Define the payoff function
                                                 g : SP × SB × SN → R,
by:                     (
                            u(z), if the sequences s = (sP , sB , sN )is defined by a leaf node z ∈ Z,
              g(s) :=
                            0,    otherwise.

   We define below the expected payoff given the realization plan for the players. Let rN be the realization
strategy induced by βN , where βN is Nature’s distribution introduced in Section 2.3. In particular there is
a single rN as there is a single βN .
Definition 4.4 (Expected Payoff for a given realization plan). Let r = (rP , rB , rN ), and s ∈ S ≡ SP × SB ×
SN . Then, the expected payoff for the Batter given r is given by:
                                              X            Y
                                     GB (r) =     g(s)           ri (si )                                 (10)
                                                        s∈S           i∈{P,B,N }

where s = (sP , sB , sN ). The expected payoff for the Pitcher is computed analogously.

   In games with perfect recall, as is the case of our model, one can replace mixed strategies by behavioral
strategies and the latter can be encoded by realization plans. Therefore, the strategic sequence form formu-
lation given by realization plans and expected payoff (10) represent an equivalent formulation of the original
game. See Section 4 of [20] for details.

  Appendix C.1 proves that every valid realization plan is induced by a behavioral strategy and describes
the relations among pure, mixed, behavioral, and realization-plan representations. Appendix C.2 gives
the sequence-form linear programs for the Batter’s and Pitcher’s best-response problems, together with the
coupled programs used to compute a minimax equilibrium. The dual variables of the best-response programs
are interpreted through dynamic programming in Section 5, while the equilibrium programs provide the
computational basis for the numerical results in Section 6.


                                                                 15

5      Dynamic Programming

  This section develops two complementary connections between dynamic programming and the sequence-
form computation of extensive games. The first applies to the best-response problem in a general finite
two-person zero-sum extensive-form game with perfect recall. Once the opponent’s realization plan is fixed,
the responding player’s optimization problem is a linear program whose size is linear in the game tree and
whose dual variables are indexed by that player’s information sets; see Appendix C. We show that these
dual variables have a direct dynamic interpretation. After normalization by the reach weight generated by
the opponent and Nature, they coincide with conditional continuation values satisfying a Bellman recursion.
Equivalently, the dual variable at an information set v decomposes into the product of the weight of reaching
v and the value of continuing from v. This result, developed for both the Pitcher and Batter and summarized
in Theorems 5.5 and 5.8, connects the linear-programming computation with statewise dynamic quantities
that can be used to interpret a best response. It applies to general games with perfect recall, but concerns
optimization against a fixed opponent strategy and does not, in general, replace the coupled sequence-form
programs required to compute a minimax equilibrium.

   Subsection 5.4 develops a second, more specialized computational reduction. Under the additional state-
Markov assumptions of the baseball model, the extensive continuation game can be indexed by the fixed
initial base–out record s− and the current count c. The full minimax equilibrium can then be computed
recursively by solving a local zero-sum matrix game at each non-terminal count. The resulting quantity
Vs− (c) is the minimax continuation value of the plate appearance conditional on beginning at the state
(s− , c); see Proposition 5.1. Thus, the first dynamic program interprets the sequence-form best-response
computation in the general perfect-recall setting, whereas the second computes the equilibrium itself after
exploiting the sufficient-state structure of the baseball model. Accordingly, Vs− (c) is not a best-response
value against a fixed opponent, is not a sequence-form dual variable, and does not include the probability of
reaching the count. The notation and interpretation of the two value constructions must therefore remain
distinct.

    In our developments, and for convenience, we refer to a running example introduced next.
Running Example 1. Consider the example game tree in Figure 2: a mini-reduced plate appearance where
AP = {F (fastball), O (offspeed)}, AB = {S (swing), T (take)}, and AN = {H (hit), O (out), S (strike)}. A
plate appearance terminates after two pitches.

Remark 4 (Nature Actions and Continuation Paths). While Nature’s full action set is
AN = {Single, Double, Triple, HomeRun, Out, Strike, Ball}, the tree at non-terminal counts only shows two
continuation branches out of each Nature node, since any in-play event (Single, Double, Triple, HomeRun,
Out) immediately ends the plate appearance (Definition 1.2). Only a non-terminal Ball or a non-terminal
Strike allows play to continue into a subsequent pitch cycle.


Batter sequence set.
                                                                                       
                        SB = ∅, S, T, SS2 , ST2 , SS3 , ST3 , T S4 , T T4 , T S5 , T T5


Constraint matrix E.
                             s0    s1   s2    s3    s4        s5   s6   s7     s8    s9     s10
                              ∅  S       T SS2     ST2        SS3 ST3 T S4 T T4 T S5 T T5
                        ∅     1  0       0   0       0          0   0    0    0    0    0
                        v1   −1  1       1   0       0          0   0    0    0    0    0
                E=      v2    0 −1       0   1       1          0   0    0    0    0    0
                        v3    0  0      −1   0       0          1   1    0    0    0    0
                        v4    0 −1       0   0       0          0   0    1    1    0    0
                        v5    0  0      −1   0       0          0   0    0    0    1    1


                                                         16

                                                                                                   1
                                                                                                  UP



                                                                    F                                                        O




                                                                                                                                                               1
                                                                                                                                                              UB


                                S                                                                                                              S
                                                 T                                                                                                                 T
                       S




                                                                             S




                                                                                                                                      S




                                                                                                                                                                                             S
     H




                                                           H




                                                                                                                   H




                                                                                                                                                                            H
              O




                                                                     O




                                                                                                                             O




                                                                                                                                                                                     O
z1       z2                                           z3       z4                                             z5        z6                                             z7       z8
                   F




                                                                         F




                                                                                                                                  F




                                                                                                                                                                                         F
                            O




                                                                                  O




                                                                                                                                           O




                                                                                                                                                                                                  O
                            2
                           UB                                                     3
                                                                                 UB                                                        4
                                                                                                                                          UB                                                      5
                                                                                                                                                                                                 UB




              z9   z10 z11 z12                                      z13 z14 z15 z16                                      z17 z18 z19 z20                                         z21 z22 z23 z24


Figure 2: Extensive-form game tree mapping the sequence positions and information sets U j precisely to
outcomes z1 . . . z24 .


Pitcher sequence set.
                                                                                                        
                                         SP = ∅, F, O, F F2 , F O2 , F F3 , F O3 , OF4 , OO4 , OF5 , OO5


Let F be the sequence-form constraint matrix with rows indexed by pitcher information sets v0 , v1 , . . . , v5
and columns indexed by s0 , . . . , s10 :

                                            s0   s1            s2        s3            s4         s5    s6         s7            s8                s9   s10

                                           ∅     F         O F F2                     F O2    F F3     F O3   OF4                OO4           OF5      OO5
                                    ∅       1     0         0 0                         0      0         0     0                  0             0        0
                                    v1     −1    1         1  0                         0      0         0     0                  0             0        0
                                F =
                                    v2      0    −1        0  1                         1      0         0     0                  0             0        0
                                    v3      0    −1        0  0                         0      1         1     0                  0             0        0
                                    v4      0     0        −1 0                         0      0         0     1                  1             0        0
                                    v5      0     0        −1 0                         0      0         0     0                  0             1        1



   This section uses h to denote a generic node of the game tree, rather than the node symbol x of Section 1,
since x (and y) have by now been fixed as the Batter’s and Pitcher’s realization plans (Appendix C). This
notation then overloads h, previously the label for a history (Section 1.2), and now also employed for the
node that that history defines. The two usages of the notation are in a bijection, so no ambiguity results.
With this convention, σi (h) denotes the sequence of Definition 4.1 – the sequence that node h defines for
player i – now made explicit for an arbitrary player i ∈ {P, B, N } and an arbitrary node h, not necessarily
one owned by i. It specializes to σv of Section 4 when h belongs to an information set v ∈ Ui of its own owner


                                                                                             17

i, i.e. σv = σi (h) for any h ∈ v (well defined by Proposition 4.1); writing σi (h) for i other than the owner of
h is what lets us speak, below, of the Batter’s or Nature’s sequence at a Pitcher node, and vice versa. For
s ∈ SP , Z[s] ≡ {z ∈ Z : σP (z) = s} denotes the leaves whose full Pitcher sequence equals s exactly – i.e.,
the plate appearance ends at the pitch that produced s, with no further pitcher decision. (Z[s] is defined
analogously for s ∈ SB .)

   A remark on the two players’ value functions. Throughout this section, v (and, in sums, v ′ ) denotes the
information set at which a value function or dual variable is evaluated. On the other hand, u(z), the utility
function of Definition 2.3, will always carry an explicit argument z ∈ Z. The Pitcher’s and Batter’s recursions
look parallel but are not literal copies of one another: the Pitcher maximizes his own payoff uP (z) := −u(z),
while the Batter maximizes u(z) directly, because u(z) is defined batter-centrically (Definition 2.3) and the
sequence-form payoff g of Definition 4.3 is built from u(z) with no sign attached. This asymmetry is made
precise in Lemma 5.1 and Remark 5 below.
Lemma 5.1 (Pitcher’s payoff matrix in terms of g). For s ∈ SP , (x⊤ B)s = z∈Z[s] Px (z) uP (z), where x is
                                                                              P

the batter’s realization plan, B is the pitcher’s payoff matrix (Appendix C), uP (z) := −u(z) is the pitcher’s
terminal utility (Definition 2.3), and Px (z) := x(σB (z)) rN (σN (z)).

                                         so BsB ,s = −AsB ,s = − sN ∈SN rN (sN ) g(sB , sN , s). Hence (x⊤ B)s =
                                                                    P
Proof.
P       By Appendix C, BP= −A, P
   sB ∈SB x(sB ) BsB ,s = −       sB ∈SB   sN ∈SN x(sB ) rN (sN ) g(sB , sN , s). By Definition 4.3, g vanishes unless
(sB , sN , s) is the triple defined by some leaf z, in which case g = u(z), so −g = uP (z). Grouping the nonzero
terms by the leaf they come from gives the stated sum, since the leaf z with σP (z) = s is unique once σB (z)
and σN (z) are also fixed.
Remark 5 (The parallel fact for the Batter). The same computation, without the sign flip – because A is
used directly, not through the B = −A relation – gives, for s ∈ SB ,
                                  X
                         (Ay)s =     Py (z) u(z),     Py (z) := y(σP (z)) rN (σN (z)).
                                   z∈Z[s]

This is the plain batter utility u(z) of Definition 2.3, with no sign change: unlike the Pitcher’s problem, the
Batter maximizes u(z) itself, since A is her own payoff matrix. This fact is used implicitly in Section 5.3
below.


5.1    Continuation Value Function and Conditional Probabilities

  The quantity Px (z) of Lemma 5.1 is not a probability distribution over Z: it deliberately omits the pitcher’s
own realization weight, because in the best-response problem the pitcher’s sequence is the variable being
optimized, not a random random draw. This subsection makes precise, and proves well defined, the two
notions the Bellman recursion needs: the total weight carried into a Pitcher information set by the Batter
and Nature alone, and the corresponding conditional probabilities.
Definition 5.2 (Reach weight). Fix a batter realization plan x and Nature’s realization plan rN . For a
pitcher information set v ∈ UP (a singleton, since the Pitcher has perfect information, Section 1.3), let
σB (v) ∈ SB and σN (v) ∈ SN be the batter and Nature sequences defined by the unique path from the root
to v. Define                                                      
                                   Px (Av ) := x σB (v) · rN σN (v) .

The event Av is simply {z ∈ Z : v ⪯ z}, ⪯ is the natural order along paths of the game tree and so Av are
the leaves reachable through v. Lemma 5.3 below shows Px (Av ) is exactly the total Px -weight of Av , so the
notation is consistent with reading Px (Av ) as ”the probability, under x and rN alone, of reaching v.”
Lemma 5.3 (Conservation). For every v ∈ UP and every a ∈ A(v),
                                     X                  X
                        Px (Av ) =        Px (z) +                                  Px (Av′ ).                   (11)
                                            z∈Z[σv a]         v ′ ∈UP : σv′ =σv a



                                                         18

                                                                               P
In particular (taking v to be the root and telescoping), Px (Av ) =               z∈Av Px (z).


Proof. Fix a ∈ A(v). Every continuation of play after the pitcher plays a at v passes through exactly one
batter information set and then one Nature move, after which either a leaf is reached (contributing to the
first sum) or a new pitcher information set v ′ with σv′ = σv a is reached (contributing to the second). Both
the batter’s and Nature’s realization plans satisfy the flow constraint (8): the weight ri (σ) assigned to a
sequence equals the sum of the weights assigned to all one-step extensions of σ. Applying this constraint
repeatedly, layer by layer, from σB (v) · rN (node v) down to the leaves and next-pitcher-nodes below (v, a)
telescopes exactly to the right-hand side of (11); the left-hand side does not depend on a because a is a
pitcher action and affects neither σB (v) nor σN (v). The displayed special case follows by taking v to be the
root, where Px (Aroot ) = x(∅)rN (∅) = 1, and unfolding (11) recursively over all descendants.

  For v with Px (Av ) > 0 we define conditional probabilities by simple normalization,
                                     Px (z)                                              Px (Av′ )
                    Px (z | v) :=            (z ∈ Av ),          Px (Av′ | v) :=                   (v ′ ⪰ v).
                                    Px (Av )                                             Px (Av )
No separate notion of ”conditioning on the action a” is needed: once v and a are fixed, Z[σv a] and {v ′ :
σv′ = σv a} are simply the (disjoint) subsets of Av compatible with that choice, and (11) already accounts for
all of Px (Av ) being split betweenP them. It is also convenient to condition on the smaller event Z[σv a] ⊆ Av
itself, writing, for Px (σv a | v) := z∈Z[σv a] Px (z)/Px (Av ) > 0,
                                                           Px (z)
                                Px (z | σv a) := P                     ′
                                                                          (z ∈ Z[σv a]);
                                                     z ′ ∈Z[σv a] Px (z )

this is the same normalization used below in ḡP (v, a), restricted to the leaves reachable through the specific
extension σv a rather than all of Av .
Definition 5.4 (Pitcher’s normalized value function). Define V : UP → R, for every v with Px (Av ) > 0, by
the backward recursion (well founded, since the tree is finite, Section 1.2)
                                  n                              X                           o
                 V (v) = max        Px (σv a | v) ḡP (v, a) +          Px (Av′ | v) V (v ′ ) ,       (12)
                             a∈A(v)
                                                                       v ′ : σv′ =σv a
                   P
where ḡP (v, a) := z∈Z[σv a] Px (z | σv a) uP (z) is the conditional expected pitcher payoff of ending the plate
appearance on this pitch – equivalently, minus the conditional expectation, given the extension σv a, of the
sequence-form payoff g of Definition 4.3, which returns the batter’s terminal utility u(z) of Definition 2.3
at any leaf z; recall uP (z) := −u(z). The sign is forced by Lemma 5.1: V is defined so that V (v) · Px (Av )
matches the dual variable q ⋆ (v) of the pitcher’s own best-responseP LP (Theorem 5.5 below), and that LP
is stated in terms of B = −A, not A. Also Px (σv a | v) :=             z∈Z[σv a] Px (z)/Px (Av ). (Information sets
unreachable under x, i.e. Px (Av ) = 0, play no role in any best response and are assigned an arbitrary value,
as is standard. We subscript ḡP by the player, and use g rather than u or v in its name, so that three distinct
objects – the batter’s terminal utility u(z), this section’s information-set variable v, and the player-specific
conditional payoff being defined here – never share a symbol. Section 5.3 defines the parallel ḡB , built from
the plain u(z) rather than uP (z), since the Batter needs no sign flip – Remark 5.)


5.2    Bellman Equation and the Pitcher’s Best Response

  Recall from Appendix C that a pitcher best response to x solves the primal-dual pair
                       max (x⊤ B)y s.t. F y = f,                     min f ⊤ q s.t. F ⊤ q ≥ B ⊤ x,
                       y≥0                                            q

whose dual constraints, written information-set by information-set, read
                                                X
                    q(v) ≥ (x⊤ B)σv a +                 q(v ′ ),   ∀ v ∈ UP , a ∈ A(v).                         (13)
                                               v ′ ∈UP : σv′ =σv a


                                                            19

Theorem 5.5. Let q ⋆ be an optimal dual solution to the pitcher’s best-response LP against a fixed batter
realization plan x. Then for every v ∈ UP with Px (Av ) > 0,

                                             q ⋆ (v) = V (v) · Px (Av ).

Proof. By backward (structural) induction on the tree, from the leaves of UP upward.

Base case: v has no pitcher information set below it, i.e. {v ′ : σv′ = σv a} = ∅ for every a ∈ A(v).
Inequality (13) reads q(v) ≥ (x⊤ B)σv a for all a ∈ A(v), so by strong LP duality q ⋆ (v) = maxa∈A(v) (x⊤ B)σv a .
Dividing by Px (Av ) > 0 (a constant that does not depend on a, Definition 5.2) and using Lemma 5.1,
                                     P
                     q ⋆ (v)             z∈Z[σv a] Px (z) uP (z)
                             = max                               = max Px (σv a | v) ḡP (v, a),
                    Px (Av ) a∈A(v)            Px (Av )           a∈A(v)


which is exactly (12) with the second (continuation) term absent, so V (v) = q ⋆ (v)/Px (Av ).

Inductive step. Suppose the claim holds for every pitcher information set v ′ with σv′ = σv a for some
a ∈ A(v) (all children of v in the pitcher’s decision tree). Dividing (13) by Px (Av ) and substituting the
induction hypothesis q(v ′ ) = V (v ′ ) Px (Av′ ),

                       q(v)      (x⊤ B)σv a            X             Px (Av′ )
                               ≥            +                                  V (v ′ ),   ∀a ∈ A(v),
                      Px (Av )    Px (Av )                           Px (Av )
                                                   v ′ : σv′ =σv a


i.e. q(v)/Px (Av ) ≥ the right-hand side of (12) for every a, hence q(v)/Px (Av ) ≥ V (v). For the reverse
inequality, complementary slackness gives an action a⋆ with y ⋆ (σv a⋆ ) > 0 at which (13) holds with equality;
running the same division and substitution at a⋆ shows q ⋆ (v)/Px (Av ) equals the a⋆ term of the maximum
in (12), which is ≤ V (v). Hence q ⋆ (v) = V (v) Px (Av ).

Remark 6. The proof uses only Lemma 5.3 and complementary slackness; there is no step of the form
”P(Aa ) = 1 at the argmax,” which was never a well-defined statement. The pitcher’s own action a is not
a random variable in this computation – it is the decision variable of the very best-response problem being
solved.
Remark 7 (Relation to counterfactual value). The quantity V (v) Px (Av ) in Theorem 5.5 is the same object
as the counterfactual value of information set v against the fixed strategy pair (x, rN ), as used in counterfac-
tual regret minimization [25]: the expected payoff at v weighted by the reach probability of everyone other than
the acting player. That quantity is normally defined directly from a strategy profile and shown to decompose
recursively; Theorem 5.5 instead derives it as the dual variable of von Stengel’s sequence-form best-response
program, via strong duality and complementary slackness. The two routes agree on the value; the derivation
given here is, as far as we know, new.

Remark 8 (Relation to von Stengel’s original treatment). That a sequence-form best response can be com-
puted by backward induction is already implicit in von Stengel [20], Section 6, stated there generically for
whichever player’s best response is being computed. What Theorem 5.5 adds to that account is the explicit split
q ⋆ (v) = V (v) · Px (Av ) of the (unnormalized) dual variable into a reach probability and a per-unit-probability
continuation value, together with the proof, via Lemma 5.3 and complementary slackness, that this split is
exact.
Running Example 2 (Continued). v1 below denotes the root pitcher information set, drawn as UP1 in
Figure 2, and v2 , . . . , v5 the four Pitcher information sets one level down – each a singleton, since the
Pitcher has perfect information,   Preached after one round of batter and Nature moves. With A(v1 ) = {F, O},
Lemma 5.3 gives Px (Av1 ) =            z∈Z[F ] Px (z) + Px (Av2 ) + Px (Av3 ) for the choice aP= F , and Px (Av1 ) =
P
         P
  z∈Z[O] x (z) +  P x (A   v4 ) + P x (A v5 ) for the  choice a   = O.   Using   Lemma   5.1,   z∈Z[F ] Px (z)uP (z) =
  ⊤
(x B)s1 = x(S) rN (H) uP (z1 ) + x(S) rN (O) uP (z2 ) + x(T ) rN (H) uP (z3 ) + x(T ) rNP(O) uP (z4 ), matching
the constraint-matrix row for s1 = F in F above (recall uP = −u), and likewise z∈Z[O] Px (z)uP (z) =


                                                            20

(x⊤ B)s2 = x(S) rN (H) uP (z5 ) + x(S) rN (O) uP (z6 ) + x(T ) rN (H) uP (z7 ) + x(T ) rN (O) uP (z8 ), matching the
row for s2 = O. Equation (12) then reads
                            n
               V (v1 ) = max Px (F | v1 ) ḡP (v1 , F ) + Px (Av2 | v1 )V (v2 ) + Px (Av3 | v1 )V (v3 ),
                                                                                                o
                       Px (O | v1 ) ḡP (v1 , O) + Px (Av4 | v1 )V (v4 ) + Px (Av5 | v1 )V (v5 ) .


5.3    Batter Best Response Dynamic Programming

  The batter’s problem is structurally identical, with one difference: because the batter does not observe the
pitch type, a batter information set v ∈ UB may contain several nodes h ∈ v (one for each pitcher sequence
consistent with what the batter has observed so far). The reach weight must therefore aggregate over all
such h.
Definition 5.6 (Batter reach weight). Fix a pitcher realization plan y and Nature’s plan rN . For a node h,
let σP (h), σN (h) be the pitcher and Nature sequences on the path to h, and set wy (h) := y(σP (h)) rN (σN (h)).
For a batter information set v ∈ UB , define
                                                         X
                                             Py (Av ) :=    wy (h).
                                                                  h∈v

Lemma 5.7. For every v ∈ UB and a ∈ A(v),
                                    X                                       X
                         Py (Av ) =       Py (z) +                                         Py (Av′ ),
                                           z∈Z[σv a]               v ′ ∈UB : σv′ =σv a

                                                                           P
where Py (z) := y(σP (z)) rN (σN (z)). In particular Py (Av ) =                z∈
                                                                                    S            Py (z).
                                                                                        h∈v Ah




Proof. Apply Lemma 5.3’s argument separately to each h ∈ v (using the pitcher’s and Nature’s flow con-
straints below h) and sum over h ∈ v; the batter’s own action a does not affect wy (h) for h ∈ v, so, exactly
as in the pitcher’s case, the left-hand side is common to all a ∈ A(v).

  Define V (v) := p(v)/Py (Av ), by the backward recursion
                                   n                                        X                                  o
                    V (v) = max Py (σv a | v) ḡB (v, a) +                                Py (Av′ | v) V (v ′ ) ,   (14)
                              a∈A(v)
                                                                        v ′ : σv′ =σv a
                    P
where ḡB (v, a) := z∈Z[σv a] Py (z | σv a) u(z) is the conditional expected batter payoff of ending the plate
appearance on this pitch, and Py (σv a | v) is defined exactly as Px (σv a | v) in Definition 5.4, with x, Px
replaced by y, Py . Unlike the pitcher’s ḡP , no sign flip is needed: ḡB is built from the plain utility u(z),
not uP (z), since A is the batter’s own payoff matrix (Remark 5) and the batter’s LP below is a direct
maximization of x⊤ (Ay), not of a negated matrix. Recall from Appendix C that the batter’s best-response
dual constraints are
                                                  X
                        p(v) ≥ (Ay)σv a +                p(v ′ ),  ∀v ∈ UB , a ∈ A(v).                      (15)
                                                 v ′ :σv′ =σv a


Theorem 5.8 (Batter BR DP equals LP dual). Let p⋆ be an optimal dual solution of the batter’s best-
response LP against a fixed pitcher realization plan y. Then for every v ∈ UB with Py (Av ) > 0,

                                              p⋆ (v) = V (v) · Py (Av ).




                                                             21

Proof. Identical to the proof of Theorem 5.5, with Lemma 5.3 replaced by Lemma 5.7, Remark 5 playing the
role Lemma 5.1 played there (unsigned, since A needs no sign flip), and (13) replaced by (15): the base case
divides the equality p⋆ (v) = maxa (Ay)σv a (strong duality, no further batter decisions below v) by Py (Av );
the inductive step divides (15) by Py (Av ), substitutes the induction hypothesis on each child v ′ , and invokes
complementary slackness at the batter’s optimal action to obtain equality. Aggregating over h ∈ v changes
none of the algebra, since Py (Av ) is a single constant not depending on a (Lemma 5.7).


5.4     A Count-State Minimax Recursion and Strategic Leverage

   The Bellman recursions developed above interpret the computation of a best response after the oppo-
nent’s realization plan has been fixed. In a general two-person zero-sum extensive-form game with imperfect
information, such a single-player dynamic program does not replace the coupled sequence-form linear pro-
grams required to compute a minimax equilibrium. The present baseball model, however, has additional
state-Markov structure. Under the assumptions stated below, all histories sharing the same initial base–out
record and current count induce the same continuation game. This permits an exact compression of the
extensive game and a second dynamic program that computes the minimax equilibrium itself; see Proposi-
tion 5.1. The resulting recursion requires only a sequence of local zero-sum matrix-game computations and
also produces the action values used to define conditional and reach-weighted measures of strategic leverage.


5.4.1   The count-state reduction

  Fix an initial base–out record s− ∈ R and write

                                           C := {0, 1, 2, 3} × {0, 1, 2}

for the twelve non-terminal possible count function values. The record s− is fixed throughout the plate
appearance and enters the terminal utility through u( · ; s− ). The count values c = (b, s) ∈ C (as per
Definition 1.2) are the component of the state of the game that evolve after each non-terminal Ball or Strike.
Thus, for the present model, the relevant game context is the pair (s− , c): one solves the count recursion
separately for each initial base–out record under study.

  We formulate the reduction slightly more generally than for our current model. Let

                                      βN (n | s− , c, aP , aB ),   n ∈ AN ,

be Nature’s conditional distribution. We require only that it depends on the past through the current
public state (s− , c) and the current actions (aP , aB ). Our model for Nature’s behavioral distribution, see
Section 2.3, which depends only on (aP , aB ), is a special case.

  For n ∈ AN , write ν(n) for the plate-appearance outcome it names when it ends the plate appearance:
ν(n) := n for n ∈ {Single, Double, Triple, HomeRun, Out}, ν(Ball) := Walk, and ν(Strike) := Strikeout.

  For c = (b, s) ∈ C, say n ∈ AN is terminal at c if n ∈ {Single, Double, Triple, HomeRun, Out}, or n = Ball
and b = 3, or n = Strike and s = 2; and continuing at c otherwise, i.e. n = Ball with b < 3, or n = Strike
with s < 2. Define                       
                                           u ν(n); s− , n terminal at c,
                                                       
                                         
                                         
                                         
                            Ws− (c, n) := Vs− (b + 1, s), n = Ball and b < 3,
                                         
                                         
                                           Vs− (b, s + 1), n = Strike and s < 2.
                                         

The boundary condition of this recursion is entirely the top row: it is fixed once and for all by the terminal
utility function of Definition 2.3, with no reference to Vs− . The bottom two rows are the only place Vs−
enters, and only at a count with b + s one larger than at c.



                                                         22

   Since b + s strictly increases under either non-terminal transition and is bounded above by 5 on C, this
is a well-founded backward recursion on b + s, from 5 down to 0 – as for the tree-indexed recursion of
Definition 5.4, there justified by the finiteness of the tree (Section 1.2), here by the strict monotonicity of
b + s. Its maximum, b + s = 5, is attained only at the full count c = (3, 2), where b = 3 and s = 2 hold
simultaneously, so every n ∈ AN is terminal at (3, 2): Ws− ((3, 2), n) = u(ν(n); s− ) for every n, with no Vs−
appearing at all. This is the base case of the induction; every other count is resolved from values already
fixed at b + s + 1. At count c define the matrix entries Ms− (c) by:
                                                 X
                            Ms− (c)[aP , aB ] :=     βN (n | s− , c, aP , aB ) Ws− (c, n).                 (16)
                                                    n∈AN

it gives a matrix of size |AP | × |AB | matrix, expressed in Batter payoff units.

   Although the extensive tree records the Pitcher move before the Batter move, the Batter information set
joins the nodes generated by the different pitch choices. Consequently, the strategic interaction at a fixed
count is the zero-sum matrix game Ms− (c).
Proposition 5.1 (Count-state equilibrium recursion). Suppose that Nature’s transition kernel depends on
the preceding history only through (s− , c, aP , aB ) and that terminal utility depends only on s− and the terminal
plate-appearance outcome. Then all histories having the same pair (s− , c) have the same continuation value.
This value is determined by

               Vs− (c) =      min       max        πPT Ms− (c)πB =     max        min        πPT Ms− (c)πB ,   (17)
                           πP ∈∆(AP ) πB ∈∆(AB )                     πB ∈∆(AB ) πP ∈∆(AP )


where the successor values appearing in (16) are computed backward from the terminal boundaries. Selecting
a saddle point of Ms− (c) at each count produces a minimax behavioral strategy for the full plate appearance.

Proof. Order the counts backward by the number of additional Balls and Strikes that can occur before
termination. At a count for which every possible Nature outcome terminates the plate appearance, the
continuation game is exactly the finite matrix game in (16); hence its value is given by (17). Suppose
now that the assertion has been established at every count reachable from c after one non-terminal Ball or
Strike. Conditional on the current action pair, Nature either terminates the plate appearance or moves to
one of those successor counts. By the induction hypothesis, the value at a successor count is independent of
the particular history leading to it. Thus every history with current state (s− , c) induces the same matrix
Ms− (c). The minimax theorem gives its value and a local saddle point. Continuing backward to (0, 0) proves
the value statement. Concatenating the local saddle-point strategies over the count states gives behavioral
strategies that guarantee this value from every reachable state, which proves the final assertion.

  Figure 3 displays the state compression established by Proposition 5.1. For a fixed initial record s− , each
node represents one continuation game, regardless of how many extensive-form histories lead to that count.
Ball and Strike outcomes move the game through this state space until a terminal boundary is reached,
whereas every in-play outcome terminates the plate appearance immediately.




                                                           23

                    Strike increases the second coordinate
                                                              Ball increases the first coordinate

                                                             0–0        1–0            2–0          3–0



                                                             0–1        1–1            2–1          3–1           Walk



                                                             0–2        1–2            2–2          3–2
                                                                                                                 Every in-play outcome
                                                                                                                terminates immediately

                                                                           Strikeout


Figure 3: The figure shows the count-state compression obtained under the standard four-Ball, three-Strike
specification. For a fixed initial record s− , all extensive-form histories reaching the same count share the
same continuation game. Non-terminal Ball and Strike outcomes move play among the twelve count states,
while a fourth Ball, a third Strike, or an in-play outcome terminates the plate appearance. The minimax
values are therefore computed backward over this count-state space.


  Therefore, computationally, for each fixed initial record s− , the standard four-Ball, three-Strike model
requires solving one local zero-sum matrix game at each of the twelve non-terminal counts. With the action
sets specified in Section 1, these are twelve 8 × 2 matrix games.

  This conclusion is special to the present state-Markov model and is not a general replacement for von
Stengel’s sequence form. If Nature’s distribution or either player’s feasible strategy depends on pitch se-
quencing, fatigue, learning, or another feature of the preceding history that is not included in the state, two
histories with the same count need not have the same continuation game. The count compression then fails.
The sequence-form formulation remains the general equilibrium method, while Proposition 5.1 identifies a
tractable and empirically relevant subclass. The idea that a full at-bat can be treated as a state-indexed
stochastic game and solved backward from terminal counts is not unprecedented: Douglas et al. [3] propose
exactly this reduction for a baseball at-bat valued by on-base percentage, and remark that it can in principle
be solved by classical stochastic-game methods, without supplying a proof. What Proposition 5.1 adds is a
proof, under the stated hypotheses, that this reduction is exact for the run-expectancy utility and coincides
with the equilibrium of the general sequence-form program of Appendix C rather than merely a plausible
approximation to it; and the action-value and leverage decomposition of Section 5.4 built on top of it, which
we have not found elsewhere in the baseball game-theory literature.


5.4.2   Action values and strategic leverage

  The equilibrium mixture reports which actions are used, but not how costly the unused alternatives would
be. The count-state recursion supplies this missing information. Let (πP∗ (c), πB∗
                                                                                   (c)) be a selected saddle
point of Ms− (c). For a Pitcher action aP and a Batter action aB , define the one-step deviation values
                                                                        QP (s− , c, aP ) := eT          ∗
                                                                                             aP Ms− (c)πB (c),                           (18)
                                                                                −
                                                                        QB (s       , c, aB ) := πP∗ (c)T Ms− (c)eaB .                   (19)
These quantities force the indicated current action and then value all later play through the continuation
recursion. Since the matrix is expressed in Batter payoff units, the action-specific losses are
                                                                   GP (s− , c, aP ) := QP (s− , c, aP ) − Vs− (c) ≥ 0,                   (20)
                                                                         −                                  −
                                                                   GB (s , c, aB ) := Vs− (c) − QB (s , c, aB ) ≥ 0.                     (21)


                                                                                               24

The inequalities follow from the saddle-point property. They vanish for every action used with positive
probability in the selected equilibrium. Hence the gaps quantify something not visible from the strategy
probabilities alone: whether an unused action is nearly interchangeable with the equilibrium support or is
strategically costly.

  We summarize the sensitivity of a state by

                          LP (s− , c) := max GP (s− , c, aP ),                 LB (s− , c) := max GB (s− , c, aB ).               (22)
                                        aP ∈AP                                                   aB ∈AB

This is a conditional leverage: it measures how much action selection matters, conditional on the state (s− , c)
having been reached. Let ρs− (c) denote the equilibrium probability of reaching count c from (s− , 0–0). The
corresponding reach-weighted leverage is

                                          Λi (s− , c) := ρs− (c)Li (s− , c),             i ∈ {P, B}.                              (23)

The distinction is important. A poor action can have a dramatic conditional cost at a count that is almost
never reached, while a smaller action gap at a common count can have a larger effect on the ex ante value of
the plate appearance. Thus Li answers “how consequential is the decision here?”, whereas Λi answers “how
much does this decision state matter from the start of the plate appearance?”

   Because s− enters the terminal utilities, both the equilibrium and the leverage profile can change with
the baseball context even when Nature’s pitch-level kernel is held fixed. The same count can therefore have
different strategic significance with empty bases, a runner in scoring position, or the bases loaded. This is the
principal empirical use of the DP output developed here: it produces a count-by-record map of counterfactual
action costs rather than merely another display of equilibrium mixing probabilities.

                         Where a poor pitch choice matters: equilibrium reach-weighted leverage

                         Runner on third, 0 outs                 Bases loaded, 1 out                   Bases empty, 1 out


                     0    0.94   0.17   0.05     3.92       0   2.79    0.61     0.05    9.24     0   1.00   0.32   0.06   2.97
           Strikes




                     1    0.63   0.36   0.03   22.99        1   1.81    1.10     0.21    0.14     1   0.54   0.41   0.15   0.28


                     2    0.38   0.45   0.18     0.13       2   1.07    1.27     0.58    0.21     2   0.28   0.38   0.24   0.02

                           0      1      2        3              0       1      2            3         0      1      2      3
                                   Balls                                  Balls                                Balls

        Reach-weighted leverage (milli-runs)
                                                        0              11.5             23


Figure 4: Preliminary Pitcher reach-weighted leverage 1000 ΛP (s− , c), in thousandths of a run, for three
initial base–out records. The calculation uses the empirically calibrated three-action Pitcher specification
together with the standard four-Ball, three-Strike count structure. Darker cells mark states at which a poor
pitch choice combines a meaningful conditional loss with a non-negligible equilibrium reach probability.


   Figure 4 illustrates why both forms of leverage are useful. Three-ball counts can carry large conditional
penalties because a Ball is then terminal, but the reach-weighted display prevents a rare state from domi-
nating the interpretation merely because its conditional loss is large. In the present calibration, the largest
reach-weighted Pitcher leverage occurs at the 3–1 count with a runner on third and no outs. Its conditional
action gap is approximately 0.556 runs, its equilibrium reach probability is approximately 0.0414, and their
product is approximately 0.0230 runs. This does not by itself establish empirical optimality or suboptimality
of any observed player. Rather, it identifies the game contexts in which observed decisions would be most
informative to evaluate.


                                                                        25

Remark 9 (Relation to run expectancy). The value function Vs− used in this section is a game-theoretically
consistent analogue of the run-expectancy tables used in sabermetrics (e.g. RE24, [19]), indexed by informa-
tion set — count, pitch history, and the acting player’s belief — rather than by base–out state alone, and
computed as a best response rather than fitted from play-by-play averages.



6    Results

   The numerical analysis illustrates how the extensive-form formulation, the sequence-form linear programs,
and the count-state recursion produce computable equilibrium quantities with distinct strategic interpreta-
tions. We compare equilibrium behavioral strategies across several initial base–out records s− , while retaining
the same underlying game tree and Nature transition kernel, and we compare the Batter’s model-implied
swing probabilities at different counts with empirical frequencies obtained from Statcast.

  The illustrations use two related but distinct computational regimes. First, Figure 4 reports the leverage
quantities generated by the count-state minimax recursion. That computation uses the standard four-Ball,
three-Strike count structure together with the empirically calibrated three-action Pitcher specification. It
demonstrates how the state recursion produces equilibrium continuation values, action values, and reach-
weighted measures of the strategic cost of non-optimal actions.

  Second, the computations reported below solve the coupled sequence-form linear programs on a reduced
extensive game. In this game, a walk occurs after three Balls, a strikeout after two Strikes, and the Pitcher’s
action set is
                        AP = {Fastball Bottom, Offspeed Bottom, Offspeed Chase}.
These restrictions reduce the size of the game tree submitted to the sequence-form programs while preserving
the multi-stage imperfect-information structure of the plate appearance. The resulting equilibrium realization
plans are converted into behavioral strategies and compared across three initial records along the same fixed
path through the game tree. The two computational regimes therefore serve complementary purposes and
are not intended for direct numerical comparison: the first illustrates the full count-state recursion and its
leverage measures, while the second illustrates exact sequence-form equilibrium computation on an explicit
extensive game.

  Observations: We have the strategies for both agents are very similar between all records except when
the counts get closer to the boundary condition. Here we see for s− corresponding to records with runners
on base, when the count gets close to a walk, the pitcher favours pitches that are in the zone and the batter.
On the other hand, when there is a runner on third, the batter favors taking a pitch. Finally, we see when
teh count is 2-1, the equilibrium strategy favors an aggressive approach looking to avoid a strikeout.

  Below is a figure comparing the swing-take equilibrium strategy for the batter at different counts with
that of the empirical frequency computed by Statcast.




                                                      26

                                                                          Equilibrium mixing along a realized plate appearance, compared across base out records

                                                                                               runner on 3rd, 0 out                      bases loaded, 1 out                    bases empty, 1 out
                                           count 0 0                                                       count 1 0                                                          count 2 0                                                     count 2 1
                                                                                                                                                                1.001.00
                      1.0                                                                                                                                               .95                                                   .94 .93                       .96
pitcher behavioural




                                                            .76 .78 .73       OS chase, take                                                  OS chase, take                                                FB bottom, take
    probability




                                                                                   ball                                   .53 .56 .51              ball                                                         strike
                      0.5                                                                                   .47 .44 .49

                                              .24 .22 .27

                                                                                                                                                                                   .05                                                                            .06 .07 .04
                      0.0
                                  FB     OS                    OS                                   FB     OS               OS                                       FB     OS                OS                                FB     OS                           OS
                                bottom bottom                 chase                               bottom bottom            chase                                   bottom bottom             chase                            bottom bottom                        chase


                                                                                                                                                                                      1.00
                      1.0                                                                                                                                              .94 .91                                                .91 .91 .90
batter behavioural
    probability




                                                                                                  .67 .67 .64
                                 .56 .57 .53
                      0.5                              .44 .43 .47
                                                                                                                      .33 .33 .36

                                                                                                                                                                                             .06 .09                                                         .09 .09 .10
                      0.0
                                      Swing                 Take                                    Swing                 Take                                       Swing               Take                                    Swing                            Take


Figure 5: Note the arrow in between each count specifies the edges taken in this fixed path in the game tree.
For example, between count 1-0 and 2-0, even though both agents have distributions over their action, we
follow the deterministic path in the tree defined by the edges representing agent actions of Offspeed Chase
for the pitcher followed by batter Take and nature result of a Ball. The same logic is applied for actions
taken at all the pitch cycles.

                                          Realization-weighted swing rate by count: equilibrium model (walk at 3 balls, K at 2 strikes) vs MLB Statcast at its native counts

                                          runner on 3rd, 0 out                           bases loaded, 1 out                            bases empty, 1 out                            MLB 2018 (true counts)
                                                                                                                                                                                                                                    1.0
                                                                                                                                                                          0      .29           .42           .42      .10
                                      0   .56           .67           .00          0     .57        .67         .94         0           .53        .64         .91                                                                  0.8



                                                                                                                                                                                                                                        swing probability
                                                                                                                                                                                                                                    0.6
                            strikes




                                                                                                                                                                          1      .47           .53           .58      .56
                                                                                                                                                                                                                                    0.4

                                      1   .51           .61           .91          1     .53        .62         .91         1           .49        .59         .90                                                                  0.2
                                                                                                                                                                          2      .51           .58           .65      .72
                                                                                                                                                                                                                                    0.0
                                           0            1                 2               0         1           2                       0          1           2                  0             1            2         3
                                                       balls                                       balls                                          balls                                              balls


                                                 Figure 6: Equilibrium swing rates by count, compared with MLB Statcast data.
                            Let (x, y) denote the equilibrium realization plans obtained from the joint LPs (26) (in Appendix C), and
                            let βB be the behavioural strategy induced by x via Proposition 4.2. Every node of a batter information
                            set u ∈ UB shares the same history of Nature outcomes, so count(u) = (b, s) is well defined (Definition 1.1),
                            as is the batter sequence σB (u) (Proposition 4.1). The first three panels show, for each initial record s− ,
                            the equilibrium probability that the Batter swings at the next pitch conditional on the plate appearance
                            reaching count (b, s):
                                                                    X
                                                                              x(σB (u)) Py (Au ) βB (Swing | u)
                                                                                                     u: count(u)=(b,s)
                                                                                   S(b, s) =                                     X                                                                      .
                                                                                                                                                     x(σB (u)) Py (Au )
                                                                                                                      u: count(u)=(b,s)


                            Here Py (Au ) is the reach weight of Definition 5.6, so that x(σB (u)) Py (Au ) is the equilibrium probability
                            of reaching u; information sets unreached in equilibrium receive zero weight.
                            In the reported equilibria, all reached information sets at a given count play an identical mix, so each
                            cell equals that common value. The model awards a walk at three balls and a strikeout at two strikes
                            (Definition 1.2), so its grid spans b ∈ {0, 1, 2}, s27∈ {0, 1}. The rightmost panel shows league-wide
                            MLB swing frequencies (swings divided by pitches thrown at each count; 2018 MLB Statcast pitch-level
                            data [12]).

7    Conclusion

  We have formulated a complete baseball plate appearance as a finite two-person, zero-sum, extensive-form
game with chance moves and imperfect information. The evolving count connects successive pitch cycles,
while the Batter’s information sets represent the fact that the current pitch choice is not observed before the
Swing-or-Take decision. Terminal outcomes are valued through a run-expectancy utility that incorporates
both the immediate runs scored and the continuation value of the half-inning. This formulation places the
Pitcher–Batter confrontation within a single dynamic game rather than a collection of unrelated pitch-level
matrix games.

   The main computational framework is the sequence-form representation. It replaces optimization over the
exponentially large space of complete pure-strategy plans by coupled linear programs whose dimensions are
linear in the extensive game tree. The resulting realization plans yield exact minimax behavioral strategies
while respecting the information and perfect-recall constraints of the underlying game. Together with the
Statcast-estimated transition kernel for Nature, this provides a complete computational pipeline from the
specification of the dynamic interaction to equilibrium strategies and their baseball interpretation.

   The paper also identifies two distinct roles for dynamic programming. For a general finite two-person zero-
sum extensive-form game with perfect recall, once the opponent’s realization plan is fixed, the dual variables
of the sequence-form best-response program decompose into reach weights and conditional continuation val-
ues. Under the additional state-Markov structure of the present baseball model, the equilibrium problem
itself admits a sharper reduction: the full minimax value and equilibrium strategies can be computed back-
ward over the twelve non-terminal counts by solving one local zero-sum matrix game at each count. These
two computations are complementary. The sequence form applies to the full history-dependent extensive
game, whereas the count-state recursion exploits the more restrictive setting in which the pair consisting of
the initial base–out record and the current count provides a sufficient description of the continuation game.

   The count-state computation also produces equilibrium action values and conditional and reach-weighted
leverage measures. These quantities distinguish the cost of a non-optimal action conditional on reaching a
count from its overall strategic importance after the probability of reaching that count is taken into account.
The numerical results therefore illustrate not only how equilibrium strategies change with the initial base–out
record, but also how the computational framework can identify the stages of the plate appearance at which
strategic choices have the greatest consequences.

  The present specification is deliberately parsimonious, but its main components—the players’ action
sets, the Batter’s information, Nature’s transition probabilities, and the terminal utility—can be refined
without changing the underlying structure of the model. Because the game is formulated in sequence
form, such extensions remain connected to a practical method for computing equilibria, one that has
been applied elsewhere to substantially larger extensive-form games, although we do not explore that scale
here. We have also provided the definitions and computational details needed to reproduce, modify, and
extend the numerical implementation. The software and accompanying documentation are available at
https://github.com/ekohn63/NashEquilibrium/tree/strat_infoset.



Acknowledgements

   The authors thank Aidan Schneider from the Department of Mathematics and Statistics at the University
of Victoria for useful discussions at the beginning of the project.




                                                      28

A       Baseball Terminology and Conventions

   This appendix collects the basic baseball terminology used in Section 2. A run is scored when a player
advances through all four bases and reaches home plate. A baseball game is normally played over nine
innings. If the score is tied after nine innings, additional innings are played until an inning ends with one
team ahead. The team scoring the greater number of runs wins the game. Each inning is divided into two
half-innings. During a half-inning, one team is on offense and sends players to bat, while the other team is
on defense and attempts to record outs. The offensive team seeks to advance runners around the bases and
score runs. A half-inning ends when the defensive team records three outs, after which the teams exchange
offensive and defensive roles.

   A batter who reaches first, second, or third base becomes a runner. Runners may advance when the
batter puts the ball in play, although advancement may also occur through other events such as a walk.
Baseball permits several ways of recording an out. For the purposes of the record-transition map introduced
in Definition 2.1, an out in play and a strikeout both increase the number of outs by one, although they arise
from different terminal histories in the extensive game.

  A plate appearance is one completed turn by a Batter. In our model, its terminal outcomes are
                             {Single, Double, Triple, Home Run, Out, Strikeout, Walk}.
A single, double, or triple is classified according to whether the Batter reaches first, second, or third base,
respectively. On a home run, the Batter and all runners already on base score. A walk places the Batter on
first base and forces other runners to advance when necessary.

  A half-inning therefore consists of a sequence of plate appearances ending when three outs have been
recorded. Each plate appearance may score runs and changes the base–out record. In the mathematical
model, a terminal history z ∈ Z records the sequence of actions leading to the terminal outcome of one plate
appearance.



B       Linear Programming Formulation

B.1      Zero-Sum Equilibrium

Lemma B.1. [Mixed Best Response Support 3 ] Given a mixed strategy πB there is always a pure strategy
sP ∈ ΣP that is as good as a mixed strategy πP . That is,
                                                             X
                     T
               min πB  U πP = min EX∼πB [U (X, sP )] = min        U (sB , sP ) · πB (sB ).
                   πP                sP ∈ΣP                             sP ∈ΣP
                                                                                 sB ∈ΣB


  Similarly, given a mixed strategy πP there is a pure strategy sB that is as good as a mixed strategy πB .
That is:                                             X
                                   T
                            max πB   U πP = max            U (sB , sP ) · πP (sP ).
                                   πB                 sB ∈ΣB
                                                               sP ∈ΣP



B.1.1     Linear Program Formulation for Computing the Equilibrium

  Under the zero-sum framework, the batter selects a mixed strategy πB ∈ ∆(ΣB ) to maximize their expected
payoff against an adversarial pitcher who simultaneously chooses a mixed strategy πP ∈ ∆(ΣP ) to minimize
   3 This is equivalent to the ”Best Response Condition” in Proposition 3.1 of the Algorithmic Game Theory book [14], which

implies that a player’s mixed best response support consists entirely of pure strategies that individually achieve the optimal
value.


                                                               29

it. Symmetrically, for any fixed mixed strategy chosen by the batter, the pitcher seeks an optimal response
to minimize this same expected value:
                                         X X
                                 min                πB (sB ) πP (sP ) U (sB , sP )
                               πP ∈∆(ΣP )
                                               sB ∈ΣB sP ∈ΣP


  For a fixed mixed strategy πB of the batter, the pitcher seeks an optimal adversarial counter-strategy
to minimize the expected payoff. Using Lemma B.1 above, this minimization over the compact strategy
simplex reduces to an optimization over the pitcher’s pure strategy set ΣP . This optimal response defines
the batter’s guaranteed security level, denoted by the scalar α ∈ R:
                                                         X
                                         ⊤
                            α := min πB    U πP = min         U (sB , sP ) πB (sB )
                                       πP                 sP ∈ΣP
                                                                    sB ∈ΣB


  Anticipating this optimal adversarial minimization by the pitcher, the batter selects a mixed strategy
πB ∈ ∆(ΣB ) to maximize their guaranteed security level. This yields the standard maximin optimization
problem:                                                        X
                                      ⊤
                     max      min πB    U πP = max       min         U (sB , sP ) πB (sB )
                   πB ∈∆(ΣB ) πP ∈∆(ΣP )                  πB ∈∆(ΣB ) sP ∈ΣP
                                                                               sB ∈ΣB


  By treating the inner minimization over the finite set ΣP as a system of simultaneous bounding constraints,
the batter’s objective can be cast as the following primal linear programming problem:
                           max        α
                           α, πB
                                              X
                             s.t.     α−             U (sB , sP ) πB (sB ) ≤ 0    ∀ sP ∈ ΣP ,
                                            sB ∈ΣB
                                          X                                                             (24)
                                               πB (sB ) = 1,
                                      sB ∈ΣB

                                      πB (sB ) ≥ 0                                ∀ sB ∈ ΣB ,
                                      α ∈ R.

  Symmetrically, evaluating the game from the pitcher’s perspective, for any fixed mixed strategy πP ∈
∆(ΣP ), the batter will choose an optimal counter-strategy to maximize the expected payoff. Invoking the
second component of the preceding lemma, this optimization similarly reduces to a search over the batter’s
pure strategy space ΣB . The pitcher’s guaranteed upper bound on expected exposure, denoted by the scalar
β ∈ R, is explicitly defined as:
                                                          X
                                          ⊤
                           β := max πB      U πP = max         U (sB , sP ) πP (sP )
                                    πB ∈∆(ΣB )               sB ∈ΣB
                                                                      sP ∈ΣP


   The pitcher seeks a mixed strategy to minimize this maximum guaranteed payoff. This minimax objective
is formally expressed as the following dual linear programming problem:
                           min        β
                           β, πP
                                              X
                             s.t.     β−             U (sB , sP ) πP (sP ) ≥ 0    ∀ sB ∈ ΣB ,
                                            sP ∈ΣP
                                          X                                                             (25)
                                               πP (sP ) = 1,
                                      sP ∈ΣP

                                      πP (sP ) ≥ 0                                ∀ sP ∈ ΣP ,
                                      β ∈ R.

                                                               30

                                                   ⋆
Theorem B.2. There exist optimal mixed strategies πB ∈ ∆(ΣB ) and πP⋆ ∈ ∆(ΣP ) for the strategic-form
game such that:
                                            ⊤                                       ⊤          ⋆ ⊤
                      max         min      πB U πP =        min          max       πB U πP = (πB ) U πP⋆
                   πB ∈∆(ΣB ) πP ∈∆(ΣP )                 πP ∈∆(ΣP ) πB ∈∆(ΣB )

                       ⋆
The strategy profile (πB , πP⋆ ) constitutes a saddle-point minimax solution, corresponding to a Nash equilibrium
of the zero-sum game.

Proof. Let (24) serve as the primal linear programming problem representing the batter’s maximin opti-
mization model. We apply standard algebraic rules of linear programming duality to construct its formal
dual.

   ToPdo so, let πP (sP ) ≥ 0 be the dual multipliers assigned to the system of structural security constraints
α − sB ∈ΣB U (sB , sP ) πB (sB ) ≤ 0 for each sP ∈ ΣP . Similarly,P      let β ∈ R be the free dual variable
corresponding to the primal strategy normalization constraint sB ∈ΣB πB (sP     B ) = 1. Collecting coefficients
yields the dual objective of minimizing β, subject to the dual constraints
                                                                   P        β −    sP ∈ΣP U (sB , sP ) πP (sP ) ≥ 0
for each sB ∈ ΣB , alongside the probability simplex conditions sP ∈ΣP πP (sP ) = 1 and πP (sP ) ≥ 0. By
structural inspection, this exact transformation yields the pitcher’s optimization model formulated in (25).

  Both linear programs are inherently feasible; assigning a uniform probability distribution over the finite
sets ΣB and ΣP satisfies the structural restrictions of both spaces. Furthermore, because the pure strategy
sets are finite, the objectives are bounded over the compact simplices. By the Strong Duality Theorem of
Linear Programming, the existence of a feasible primal-dual pair guarantees that their respective optimal
objective values exist and must coincide, such that α⋆ = β ⋆ . This exact algebraic identity fulfills Von
                                                                                                ⋆
Neumann’s minimax condition, establishing the existence of the optimal mixed strategy pair (πB    , πP⋆ ) and
completing the proof.



C      von Stengel’s Computation of Equilibria

C.1     Realization Plans and Behavioral Strategies

Proposition C.1. For any valid realization plan ri , there exists a behavioral strategy profile βi that induces
ri .

Proof. We construct a candidate behavioral strategy profile βi and verify that it induces ri . For each
information set v ∈ Ui and action a ∈ A(v), define:
                (
                  βi (a | v) = rrii(σ v a)
                                    (σv ) ,                                if ri (σv ) > 0,
                    βi (· | v) is an arbitrary probability distribution over A(v),             if ri (σv ) = 0.
Since ri is a realization plan, it satisfies the conservation
                                                       P
                                                                constraint (8). Thus, when ri (σv ) > 0, summing
                                                         a∈A(v) ri (σv a)
                                                                          = rrii (σ v)
                                 P
over all available actions yields a∈A(v) βi (a | v) =       ri (σv )             (σv ) = 1, confirming βi (· | v) is a valid
probability distribution. The proof that this constructed strategy profile induces ri then follows directly by
induction on the length of the sequence paths.


                                                          Y
                                                                   ∆ A(Uij ) ,
                                                                            
                                                 Bi :=
                                                         Uij ∈Ui
                                                                                                  
                                                        ri (∅) = 1,                               
                                                                       X
                          Ri :=       ri : Si −→ R+ : ri (σv ) =               ri (σv a),   v ∈ Ui  .
                                  
                                                                      a∈A(v)


                                                              31

                                                                ιi
                                                  Σi                       Bi

                                                 δi                          ρi



                                                ∆(Σi )           Φi
                                                                           Ri


                δi (si ) = δsi ,            ιi (si ) = the deterministic behavioral strategy induced by si ,
                           Y                            X                       
           ρi (βi )(σ) =         βi (c),   Φi (πi ) =       πi (si ) ρi ιi (si ) .
                           c∈σ                        si ∈Σi


                                                                                     
                          Φi ◦ δi = ρi ◦ ιi ,         Ri = ρi (Bi ) = conv ρi ιi (si ) : si ∈ Σi .


Figure 7: Relations among pure, mixed, and behavioral strategies and realization plans for player i. The
maps ρi and Φi are generally many-to-one. Under perfect recall, mixed and behavioral strategies have the
same image in the realization-plan polytope Ri .



                 ιi : pure strategy               7−→ deterministic behavioral strategy,
                 δi : pure strategy               7−→ Dirac mixed strategy,
                 ρi : behavioral strategy         7−→ induced realization plan,
                Φi : mixed strategy               7−→ convex combination of pure realization plans.


C.2    Sequence-Form Linear Programs

  Given realization plans r1 and r2 , we will write them as column vectors x and y for the batter and pitcher
respectively. Note x has |SB | components and y has |SP | components.

   We define matrices E and F to capture that vectors x and y constitute valid realization plans as defined
in Definition 4.2 via the system:
                                        Ex = e           Fy = f
where e ∈ R1+|UB | and f ∈ R1+|UP | are conservation vectors whose first entries (corresponding to the empty
sequence ∅) equal 1, and all subsequent entries are 0.

  The payoff matrix A for the batter is constructed with entries indexed by sequences:
                                             X
                                AσP ,σB =         g(σN , σB , σP ) · rN (σN ).
                                                      σN ∈SN

Assuming a zero-sum relationship, the Pitcher’s matrix satisfies B = −A. The expected payoffs can then be
expressed globally using matrix bilinear forms: xT Ay for the Batter and xT By for the Pitcher.


C.3    Best Response Formulations

  To compute a Nash equilibrium for this sequence-form game, we first characterize how an individual player
optimally counters a fixed strategy of their opponent. Given a fixed realization plan x for the batter, the


                                                               32

pitcher solves a linear program to maximize expected payoff. Conversely, taking the algebraic dual of this
program yields the security value bounds enforced by the network structure:

         Pitcher Primal Optimization:                                  Pitcher Dual Optimization:

                   max     (xT B)y                                             min f T q
                    y                                                           q

                    s.t.   F y = f,                                            s.t.   F T q ≥ B T x,
                           y ≥ 0.                                                     q free.


Symmetrically, if the pitcher’s realization plan y is fixed, the batter maximizes expected utility according to
a corresponding primal-dual pair:

         Batter Primal Optimization:                                  Batter Dual Optimization:

                   max     xT (Ay)                                             min eT p
                    x                                                           p
                    s.t.   Ex = e,                                             s.t.   E T p ≥ Ay,
                           x ≥ 0.                                                     p free.




C.4    Joint Linear Program for Zero-Sum Games

   By leveraging linear programming duality, we can combine the optimizations of both players into a single,
unified problem. Substituting the constraints from the batter’s dual optimization problem into the pitcher’s
strategy space yields a single primal-dual system that solves for the game’s saddle-point equilibrium simul-
taneously:


                              Joint Primal LP                      Joint Dual LP
                            min eT p                         max     fT q
                             y,p                             x,q

                             s.t.     E T p − Ay ≥ 0,        s.t.    F T q − B T x ≤ 0,                   (26)
                                      F y = f,                       Ex = e,
                                      y≥0                            x≥0
Theorem C.1. The Nash equilibrium strategies and safety values of the zero-sum extensive-form game are
given explicitly by the solution vector to the joint primal and dual programs in (26).

Proof. The result follows directly from the classical Von Neumann minimax theorem applied to extensive-
form games with perfect recall, mapped via strong linear programming duality. For a complete treatment
of the structural equivalence between extensive-form saddle points and sequence-form linear program opti-
mizations, see the foundational proofs by Koller et al. [8] and von Stengel [20].



References
 [1] Billings, D., Bowling, M., Burch, N., Johanson, M., Kan, M., Morgan, A., & Szafron, D. (2003).
     Approximating game-theoretic optimal strategies for full-scale poker. In Proceedings of the Eighteenth
     International Joint Conference on Artificial Intelligence (pp. 661–668).




                                                        33

 [2] Bošanský, B., Klistinec, P., Albert, J., & Pěchouček, M. (2013). An exact double-oracle algorithm for
     extensive-form games. Proceedings of the International Conference on Autonomous Agents and Multia-
     gent Systems, 255–262.
 [3] Douglas, C., Witt, E., Bendy, M., & Vorobeychik, Y. (2023). Computing an optimal pitch-
     ing strategy in a baseball at-bat. The International FLAIRS Conference Proceedings, 36(1).
     https://doi.org/10.32473/flairs.36.133346 (Preprint: arXiv:2110.04321, 2021.)
 [4] K. Leyton-Brown and Y. Shoham, Essentials of Game Theory: A Concise, Multidisciplinary Introduc-
     tion. Morgan & Claypool Publishers, 2008.
 [5] Gilpin, A., & Sandholm, T. (2005). Optimal Rhode Island Hold’em poker. In Proceedings of the Twen-
     tieth National Conference on Artificial Intelligence (AAAI-05), 1684–1685.
 [6] Kovash, K., & Levitt, S. D. (2009). Professionals Do Not Play Minimax: Evidence from Major League
     Baseball and the National Football League. NBER Working Paper No. 15347. National Bureau of
     Economic Research.
 [7] Koller, D., Megiddo, N., & von Stengel, B. (1996). Efficient Computation of Equilibria for Extensive
     Two-Person Games. Games and Economic Behavior, 14(2), 247–259.
 [8] D. Koller, N. Megiddo, and B. von Stengel, “Fast computation of equilibria in extensive games,” in
     Proceedings of the twenty-sixth annual ACM symposium on Theory of computing, pp. 778–787, 1994.
 [9] Koller, D., Megiddo, N., & von Stengel, B. (1994). Fast algorithms for finding randomized strategies in
     game trees. In Proceedings of the twenty-sixth annual ACM symposium on Theory of computing (pp.
     750–759). https://doi.org/10.1145/195058.195451
[10] H. W. Kuhn. Lectures on the Theory of Games. Annals of Mathematics Studies, No. 37. Princeton
     University Press,Princeton, NJ, 2003.
[11] Maschler, M., Solan, E., & Zamir, S. (2020). Game Theory. Second Edition. Cambridge University
     Press.
[12] Major League Baseball. (n.d.). Statcast. MLB Glossary. https://www.mlb.com/glossary/statcast.
     Accessed July 2026.
[13] J.-F. Mercier. Professionals do play Minimax: Revisiting the Nash equilibrium in Major League Baseball.
    Sports Economics Review, 7:100039, 2024.
[14] Nisan, N., Roughgarden, T., Tardos, E., Vazirani, V., Editors (2007). Algorithmic Game Theory. Cam-
     bridge University Press.
[15] Osborne, M. J., & Rubinstein, A. (1994). A Course in Game Theory. MIT Press.

[16] Palacios-Huerta, I. (2003). Professionals Play Minimax. The Review of Economic Studies, 70(2), 395–
     415.
[17] Petti, B., & Gilani, S. (2026). baseballr: Acquiring and Analyzing Baseball Data. R package, version
     2.0.0. https://billpetti.github.io/baseballr/.
[18] Tango, T. M., Lichtman, M. G., & Dolphin, A. E. (2007). The Book: Playing the Percentages in Baseball.
     Potomac Books, Inc.
[19] Tango, T. M. (n.d.). RE24 Expected Runs Matrix. Tango on Baseball. https://tangotiger.net/re24.
     html
[20] von Stengel, B. (1996). Efficient Computation of Behavior Strategies. Games and Economic Behavior,
     14(2), 220–246.



                                                     34

[21] B. von Stengel, “Equilibrium computation for two-player games in strategic and extensive form,” in
     Algorithmic Game Theory, N. Nisan, T. Roughgarden, E. Tardos, and V. Vazirani, Eds. Cambridge,
     UK: Cambridge University Press, 2007, ch. 3, pp. 53–78.
[22] Walker, M., & Wooders, J. (2001). Minimax Play at Wimbledon. American Economic Review, 91(5),
     1521–1538.

[23] Filar, J., & Vrieze, K. (1997). Competitive Markov Decision Processes. Springer-Verlag, New York.
[24] Yee, R., & Deshpande, S. K. (2023). Evaluating plate discipline in Major League Baseball with Bayesian
     Additive Regression Trees. arXiv preprint arXiv:2305.05752.
[25] Zinkevich, M., Johanson, M., Bowling, M., & Piccione, C. (2007). Regret minimization in games with
     incomplete information. In Advances in Neural Information Processing Systems 20 (NIPS 2007), 1729–
     1736.




                                                    35


