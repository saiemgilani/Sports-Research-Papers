<!-- source: library/preprints/arXiv/2026/2026 - Isotonic Bradley-Terry Model for Paired Comparison Data - Yamasaki.pdf -->
<!-- item: https://arxiv.org/abs/2608.02081 -->
<!-- authors: Ryoya Yamasaki -->
<!-- machine conversion from the stored PDF via pdftotext, 2026-12-26; equations, tables and figures are NOT preserved - consult the PDF for those -->

# Isotonic Bradley-Terry Model for Paired Comparison Data

                                                   Isotonic Bradley-Terry Model for Paired
                                                              Comparison Data

                                                                            Ryoya Yamasaki
                                          Hitotsubashi Institute for Advanced Study, Hitotsubashi University, 2-1
                                                        Naka, Kunitachi, 186-8601, Tokyo, Japan.


                                                      Contributing authors: ryoya.yamasaki@r.hit-u.ac.jp;


                                                                                  Abstract
arXiv:2608.02081v1 [cs.LG] 3 Aug 2026




                                             In this paper, we study prediction problems for paired comparison data, for exam-
                                             ple, predicting the win probability between two unmatched players and ranking
                                             all the players according to the order of their strengths by using win probability
                                             data between two matched players. Paired comparison data are typically ana-
                                             lyzed using Bradley-Terry and Thurstone-Mosteller models. These models predict
                                             the win probability by transforming the difference between learned rate parame-
                                             ters, which represent players’ strengths, with a pre-specified inverse link function,
                                             and employ the order of learned rate parameters for player ranking. However,
                                             these models may suffer from model misspecification owing to the selection of
                                             a fixed inverse link function. Therefore, in this study, we propose to learn the
                                             rate parameters by a (sub-)gradient method and the inverse link function by an
                                             isotonic regression technique alternately. The proposed model guarantees mono-
                                             tonic improvement in training error, and is likely to yield an exact tie when the
                                             available data is insufficient to establish a strict ranking. We also verified that
                                             the proposed model could improve the win probability prediction and ranking
                                             performance through numerical experiments with synthetic data and real-world
                                             data of football Premier League, baseball MLB, and tennis ATP tour.

                                             Keywords: Isotonic regression, Bradley-Terry model, paired comparison data




                                        1 Introduction
                                        In this paper, we study prediction problems for paired comparison data [1, 2], for
                                        example, predicting the win probability between two unmatched players (or teams)
                                        and ranking all the players according to the order of their strengths by using win


                                                                                      1

probability data between two matched players for chess, tennis, and soccer matches.
Similar problems arise in surveys of people’s perceptions and preferences, as in Kissler
and Bäuml [3], Maydeu-Olivares and Böckenholt [4], Mazzuchi et al. [5] and Chatbot
arena [6, 7], since it is burdensome for subjects to completely rank all items and a
survey often only inquire comparisons between two items.
    Paired comparison data are typically analyzed using generalized Bradley-Terry
model, such as Bradley-Terry model [8–11], Thurstone-Mosteller model [12, 13], and
variants by Stern [14]. These models introduce real-valued rate parameters that rep-
resent players’ strengths, predict the win probability by transforming the difference
between learned rate parameters with a pre-specified inverse link function, and rank
the players from highest to lowest according to the descending order of the learned
rate parameters.
    Generalized Bradley-Terry model has excellent interpretability and usability. How-
ever, conventional usages of generalized Bradley-Terry model that select a fixed inverse
link function before learning rate parameters may suffer from model misspecification
and perform poorly. We are interested in how good a model can be designed while
maintaining the excellent interpretability of generalized Bradley-Terry model that
represents players’ strengths by real-valued parameters. Therefore, in this paper, we
propose to learn not only the rate parameters but also the inverse link function, and
to mitigate model misspecification by iterating these learnings alternately: there, we
learn the rate parameters by a (sub-)gradient method and the inverse link function by
an isotonic (monotone) regression technique [15–19]. We also study under what sit-
uations the proposed model can improve the win probability prediction and ranking
performance through synthetic data experiments, and verify practical effectiveness of
the proposed model through real-world data experiments.
    The remaining part of this paper is organized as follows: Section 2 presents the
problem formulation and review of generalized Bradley-Terry model. We describe the
proposed model in Section 3, and discuss relationships between that model and related
model, nonparametric Bradley-Terry model [20–22] in Section 4. In Sections 5.1 and
5.2, we present results of the numerical experiments respectively for synthetic data
and real-world data. Our experimental codes are summarized at https://github.com/
yamasakiryoya/IBT. Finally, we conclude this study and mention future prospects
regarding the proposed model in Section 6.

2 Preliminaries: Problem Formulation and
  Generalized Bradley-Terry Model
In this section, we describe the formulation of prediction problems for paired compari-
son data addressed in this paper, and review a conventional statistical model for those
problems, generalized Bradley-Terry model. In order to facilitate concrete understand-
ing, this paper adopts the description and terminologies supposing the win probability
prediction and player ranking as application.
    Suppose that there exists 𝑛 ∈ N players (or teams) in total, and that
we have data about the win probability for matches (e.g., chess, tennis,
and soccer) between two different players: let 𝐷 tra ≔ {(𝑖, 𝑗) ∈ [𝑛] 2 |


                                           2

Fig. 1 Examples of the inverse link function 𝜎.


players 𝑖 and 𝑗 have played a match at least once.} (note that ( 𝑗, 𝑖) ∈ 𝐷 tra when
(𝑖, 𝑗) ∈ 𝐷 tra ), where we suppose that a player can either win, lose, or draw in each
match, and let win probability 𝑦 𝑖, 𝑗 be

                     ‘the number of times that (#) player 𝑖 has won player 𝑗’
                              +0.5×‘# players 𝑖 and 𝑗 have drawn’
                                                                                          (1)
                    ‘the number of matches between players 𝑖 and 𝑗 ’

so that 𝑦 𝑗,𝑖 = 1 − 𝑦 𝑖, 𝑗 for every (𝑖, 𝑗) ∈ 𝐷 tra according to the convention [23, 24].
      We are interested in predicting ‘the probability that player 𝑖 will win player
𝑗 ’ + 0.5 × ‘the probability that players 𝑖 and 𝑗 will draw’, which is also
denoted 𝑦 𝑖, 𝑗 , for an unmatched player pair (𝑖, 𝑗) ∈ 𝐷 tes ≔ {(𝑖, 𝑗) ∈ [𝑛] 2 |
players 𝑖 and 𝑗 have not played a match.} ⊆ {(𝑖, 𝑗) ∈ [𝑛] 2 | 𝑖 ≠ 𝑗 } \ 𝐷 tra . Also, we
are interested in ranking the players so that a higher-ranked player tends to win a
lower-ranked player.
      Generalized Bradley-Terry model serves as a basic approach for addressing the
above two interests. This model introduces real-valued parameters (𝑟 𝑖 )𝑖 ∈ [𝑛] (which we
call rate parameters) that represent players’ strengths, predicts the win probability
𝑦 𝑖, 𝑗 by 𝜎(𝑟ˆ𝑖 − 𝑟ˆ𝑗 ) with learned rate parameters (𝑟ˆ𝑖 )𝑖 ∈ [𝑛] and a function 𝜎 , which we
call inverse link function following the terminology of generalized linear model [25]. It
can also rank the players from highest to lowest according to the descending order of
(𝑟ˆ𝑖 )𝑖 ∈ [𝑛] (or some alternatives discussed in Section 3).
      For such a usage, the inverse link function 𝜎 should be a non-decreasing function
from R to [ 0, 1] and satisfy the symmetry 𝜎(−𝑢) = 1−𝜎(𝑢) so that 𝜎(𝑢) ≤ 0.5 for 𝑢 < 0,
𝜎( 0) = 0.5, 𝜎(𝑢) ≥ 0.5 for 𝑢 > 0, and the model predicts that player 𝑖 is not weaker
than player 𝑗 if 𝑟ˆ𝑖 ≥ 𝑟ˆ𝑗 . We denote the set of such functions as Σ. As the inverse link
function 𝜎 ∈ Σ, Bradley-Terry model [8–11] applies the logistic function 𝜎Logistic (𝑢) ≔
1/( 1 + 𝑒 −𝑢 ) so that 𝜎(𝑟 𝑖 − 𝑟 𝑗 ) = 𝑠𝑖 /(𝑠𝑖 + 𝑠 𝑗 ) with 𝑠𝑖 = 𝑒𝑟𝑖 , and Thurstone-Mosteller
model [12,    ∫ 𝑢 13] applies the cumulative distribution function of the Gauss distribution
                               2
𝜎(𝑢) = −∞ ( 2𝜋) −1/2 𝑒 −𝑣 /2 𝑑𝑣 (see also Figure 1). Also, Stern [14] proposed to use
             ∫ ∞ ∫ 𝑒𝑢 𝑤
𝜎(𝑢) = 0 0 {Γ(𝑠)} −2 (𝑣𝑤) 𝑠−1 𝑒 − (𝑣+𝑤) 𝑑𝑣 𝑑𝑤 with a hyper-parameter 𝑠 ∈ ( 0, ∞) and
the gamma function Γ. This proposal corresponds to predicting the win probability
𝑦 𝑖, 𝑗 by the probability Pr (𝑋𝑖 < 𝑋 𝑗 ) with independent gamma random variables 𝑋𝑖 , 𝑋 𝑗
of common shape parameter 𝑠 and scale parameter 𝑒𝑟𝑖 , 𝑒𝑟 𝑗 , or equivalently, by the
probability that player 𝑖 will be the first to score 𝑠 points under the assumption that


                                                  3

players 𝑖 and 𝑗 score points according to a Poisson process with rates 𝑒𝑟𝑖 , 𝑒𝑟 𝑗 when
𝑠 ∈ N. This inverse link function 𝜎(𝑢) parameterizes a continuous transition between
purely random and deterministic regimes by the hyper-parameter 𝑠: Specifically, it
degenerates to the constant function 𝜎(𝑢) = 1/2 as 𝑠 → 0, reduces to the logistic
function when 𝑠 = 1, and approaches the deterministic step function 𝜎(𝑢) ≤ 0 for
𝑢 < 0, = 0.5 for 𝑢 = 0, and ≥ 0.5 for 𝑢 > 0 as 𝑠 → ∞.
    A learning procedure for the rate parameters is typically designed according to the
interpretation that 𝜎(𝑟 𝑖 − 𝑟 𝑗 ) is an estimation model of 𝑦 𝑖, 𝑗 as
                                                                                                              
                                                          1            ∑︁
                     (𝑟ˆ𝑖 )𝑖∈ [𝑛] ∈ arg min                                        𝜙(𝜎(𝑟 𝑖 − 𝑟 𝑗 ), 𝑦 𝑖, 𝑗 )       (2)
                                    (𝑟𝑖 ) 𝑖 ∈ [𝑛]       |𝐷 tra |
                                                                   (𝑖, 𝑗 ) ∈𝐷tra


with a non-negative-valued loss function 𝜙, where |𝐷| is the cardinality of the set 𝐷 .
Popular instances of the loss function 𝜙 are, for example, the negative log-likelihood
(NLL) loss 𝜙nll (𝑢, 𝑣) ≔ −𝑣 log 𝑢 if 𝑢 ∈ ( 0, 1] , 0 if 𝑣 = 0, or ∞ if 𝑢 = 0 and 𝑣 ≠ 0
and robust alternatives [26, 27] including the squared loss 𝜙sq (𝑢, 𝑣) ≔ (𝑢 − 𝑣) 2 . For a
loss function 𝜙 that is strictly convex with respect to the first argument, under some
regularity conditions1 the problem (2) becomes convex and has a unique solution,
which can obtained by Majorize-Minimize (MM) algorithm [24, Section 2]. For the
win probability prediction, we can employ the same-form criterion as that for learning
the rate parameters:

                                         1          ∑︁
                                                             𝜙(𝜎(𝑟 𝑖 − 𝑟 𝑗 ), 𝑦 𝑖, 𝑗 )                             (3)
                                        |𝐷|
                                                (𝑖, 𝑗 ) ∈𝐷


with learned rate parameters (𝑟 𝑖 )𝑖∈ [𝑛] = (𝑟ˆ𝑖 )𝑖∈ [𝑛] and 𝐷 = 𝐷 tes . On the other hand,
when we are further interested in the player ranking, we can rely on Kendall’s Tau
(Kendall’s rank correlation coefficient) [28],
                                                             𝑛+ − 𝑛 −
                                              √︁                                                                   (4)
                                                    (|𝐷| − 𝑛+ )(|𝐷| − 𝑛 − )

with (𝑟 𝑖 )𝑖∈ [𝑛] = (𝑟ˆ𝑖 )𝑖 ∈ [𝑛] and 𝐷 = 𝐷 tes , 𝑛+ = (𝑖, 𝑗 ) ∈𝐷 1 ((𝜎(𝑟 𝑖 −𝑟 𝑗 )−0.5)·(𝑦 𝑖, 𝑗 −0.5) > 0) ,
                                                         Í
and 𝑛 − = (𝑖, 𝑗 ) ∈𝐷 1 ((𝜎(𝑟 𝑖 −𝑟 𝑗 ) − 0.5) · (𝑦 𝑖, 𝑗 − 0.5) < 0) , where 1 is the indicator function
            Í
that values 1 (𝑐) = 1 if the condition 𝑐 is true or 0 otherwise, and Spearman’s Rho
(Spearman’s rank correlation coefficient) [29]; Kendall’s Tau is considered to be more
stable than Spearman’s Rho in terms of ties (e.g., 𝜎(𝑟 𝑖 − 𝑟 𝑗 ) = 0.5), mathematically
easier to handle, and therefore preferred as described in Noether [30].

   1 [9, 24] assumed that in every possible partition of 𝑛 players into two nonempty subsets, some player
𝑖 in the second set wins some player 𝑗 in the first set at least once (i.e., 𝑦𝑖, 𝑗 > 0 for (𝑖, 𝑗 ) ∈ 𝐷tra ). This
condition works in two ways: First, it guarantees that there are no incomparable player subsets; if there are,
the learning loses the identifiability of the rate parameters. Second, it guarantees that there are no players
with all loses or all wins; if there are, the rate parameter can take the value ±∞.




                                                                   4

3 Proposal: Isotonic Bradley-Terry Model
Generalized Bradley-Terry model has excellent interpretability, which comes from
real-valued representation of the players’ strengths. However, conventional usages of
generalized Bradley-Terry model that select a fixed inverse link function 𝜎 in advance
may suffer from model misspecification and perform poorly. Even with model selec-
tion that selects an inverse link function from multiple pre-specified candidates based
on learning results, it is not ensured to select a inverse link function that is optimal
among the class Σ. We are interested in how good a model can be designed while main-
taining the excellent interpretability of generalized Bradley-Terry model that models
players’ strengths by real-valued parameters. Therefore, in this paper, we propose to
learn (optimize) the inverse link function 𝜎 as well.
    In this paper, for optimization of the inverse link function 𝜎 , we relay on
(generalized) isotonic regression [16–19], a nonparametric approach:

                     ˆ ≔ ‘a polyline function connecting the unique elements
                     𝜎
                                                                                                                                   (5)
                          of (𝑟ˆ𝑖 − 𝑟ˆ𝑗 , 𝜎
                                          ˆ 𝑖, 𝑗 ) (𝑖, 𝑗 ) ∈𝐷tra sorted in (𝑟ˆ𝑖 − 𝑟ˆ𝑗 ) (𝑖, 𝑗 ) ∈𝐷tra ’

with ( 𝜎
       ˆ 𝑖, 𝑗 ) (𝑖, 𝑗 ) ∈𝐷tra that are defined, for learned rate parameters (𝑟ˆ𝑖 )𝑖∈ [𝑛] , by
                                                                                                          
                                                             1            ∑︁
  (𝜎
   ˆ 𝑖, 𝑗 ) (𝑖, 𝑗 ) ∈𝐷tra ∈       arg min                                             𝜙(𝜎𝑖, 𝑗 , 𝑦 𝑖, 𝑗 )
                              ( 𝜎𝑖, 𝑗 ) (𝑖, 𝑗) ∈𝐷tra       |𝐷 tra |
                                                                      (𝑖, 𝑗 ) ∈𝐷tra
                                                                                                                                   (6)
                                      s.t.                 𝜎 𝑗,𝑖 = 1 − 𝜎𝑖, 𝑗 and 𝜎𝑖, 𝑗 ≤ 𝜎𝑖 ′ , 𝑗 ′ if 𝑟ˆ𝑖 − 𝑟ˆ𝑗 ≤ 𝑟ˆ𝑖 ′ − 𝑟ˆ𝑗 ′
                                                           for all (𝑖, 𝑗), (𝑖 ′ , 𝑗 ′ ) ∈ 𝐷 tra .

See Figure 1 for an instance of the polyline function. We propose to first select an
inverse link function 𝜎 (for example, 𝜎 = 𝜎Logistic ) and then iterate the updates (2)
and (5) alternately: Denoting 𝜎                     ˆ [0] ≔ 𝜎 , calculate the solution (𝑟ˆ𝑖 )𝑖∈ [𝑛] of (2) with
𝜎 = 𝜎   ˆ [𝑡 −1] as (𝑟ˆ𝑖[𝑡 ] )𝑖∈ [𝑛] and solution 𝜎              ˆ of (5) with (𝑟ˆ𝑖 )𝑖∈ [𝑛] = (𝑟ˆ𝑖[𝑡 ] )𝑖∈ [𝑛] as 𝜎
                                                                                                                  ˆ [𝑡 ] as
increasing the index 𝑡 ∈ N. We call this model isotonic Bradley-Terry model. While
previous works employ ( 𝜎                  ˆ [0] , (𝑟ˆ𝑖[1] )𝑖∈ [𝑛] ) , the isotonic Bradley-Terry model employs
 ˆ [𝑡 ] , (𝑟ˆ𝑖[𝑡 ] )𝑖 ∈ [𝑛] ) or ( 𝜎
(𝜎                                 ˆ [𝑡 ] , (𝑟ˆ𝑖[𝑡+1] )𝑖∈ [𝑛] ) with 𝑡 ∈ N.
    We can perform the update (5) (global minimization) of the inverse link function
with pool-adjacent-violators (PAV) algorithm [15]2 , that is, Algorithm 1 in this paper:

Theorem 1 If 𝜙(𝑢, 𝑣) is strictly convex in 𝑢 ∈ (0, 1) at every 𝑣 ∈ [0, 1] such as 𝜙 = 𝜙nll , 𝜙sq ,
Algorithm 1 provides a solution of (6), or equivalently, 𝜎        ˆ in (5) can be represented as
                 
                 
                  𝑧1                            if 𝑢 ≤ 𝐿 1
                 
                 
                 𝑧𝑘
                                                if 𝑢 ∈ [𝐿 𝑘 , 𝑅 𝑘 ] with some 𝑘 ∈ [𝑁]
         ˆ (𝑢) =
         𝜎                              𝑢−𝑅 𝑘                                                    (7)
                 
                 
                  𝑧 𝑘 + (𝑧 𝑘+1 − 𝑧  )
                                    𝑘 𝐿 𝑘+1 −𝑅 𝑘 if 𝑢 ∈ [𝑅 𝑘 , 𝐿 𝑘+1 ] with some 𝑘 ∈ [𝑁 − 1]
                 
                 𝑧
                  𝑁                             if 𝑢 ≥ 𝑅 𝑁

  2 There are also other algorithms to solve isotonic regression problem; see, for instances, Brunk et al. [31],
Thompson Jr. [32], Lee [33], Best and Chakravarti [34]. However, PAV algorithm achieves the information-
theoretic lower bound of computation complex.


                                                                           5

  Algorithm 1: PAV algorithm for the isotonic regression problem (6)
       Input: Loss function 𝜙, inputs (𝑟ˆ𝑖 − 𝑟ˆ𝑗 ) (𝑖, 𝑗 ) ∈𝐷tra , and targets
                   (𝑦 𝑖, 𝑗 ) (𝑖, 𝑗 ) ∈𝐷tra .
       /* Initialize estimates 𝐿 𝑘 , 𝑅 𝑘 , and 𝑧 𝑘 for 𝑘 = 1, . . . , 𝑁.                                    */
     1 Let {𝑥 𝑘 } 𝑘=1
                    𝑁
                           be unique sorted elements of {𝑟ˆ𝑖 − 𝑟ˆ𝑗 } (𝑖, 𝑗 ) ∈𝐷tra : 𝑥 1 < · · · < 𝑥 𝑁 ,
        𝑟ˆ𝑖 − 𝑟ˆ𝑗 ∈ {𝑥 𝑘 } 𝑘=1 𝑁
                                      for all (𝑖, 𝑗) ∈ 𝐷 tra , and 𝑥 𝑘 ∈ {𝑟ˆ𝑖 − 𝑟ˆ𝑗 } (𝑖, 𝑗 ) ∈𝐷tra for all
         𝑘 = 1, . . . , 𝑁 .
     2 Left edge of 𝑘 th input group 𝐿 𝑘 ← 𝑥 𝑘 , right edge of 𝑘 th input group
         𝑅 𝑘 ← 𝑥 𝑘 , and 𝑘 th target group Y𝑘 ← {𝑦 𝑖, 𝑗 | 𝑟ˆ𝑖 − 𝑟ˆ𝑗 = 𝑥 𝑘 } (𝑖, 𝑗 ) ∈𝐷tra for
         𝑘 = 1, . . . , 𝑁 .
     3 Target estimateÍfor 𝑘 th group
         𝑧 𝑘 ∈ arg min𝑢 𝑣∈ Y𝑘 {𝜙(𝑢, 𝑣) + 𝜙( 1 − 𝑢, 1 − 𝑣)} for 𝑘 = 1, . . . , 𝑁 .
       /* Update estimates 𝐿 𝑘 , 𝑅 𝑘 , and 𝑧 𝑘 for 𝑘 = 1, . . . , 𝑁.                                        */
     4 while 𝑧 1 < · · · < 𝑧 𝑁 is false do
             /* Update groups: Merge adjacent groups if target
                  estimates violate order.                                                                  */
     5       Index of updated group 𝑙 ← 1, 𝐿 1′ ← 𝐿 1 , 𝑅1′ ← 𝑅1 , and Y1′ ← Y1 .
     6       for 𝑘 = 1, . . . , 𝑁 − 1 do
     7            if 𝑧 𝑘 < 𝑧 𝑘+1 then 𝑙 ← 𝑙 + 1, 𝐿 𝑙′ ← 𝐿 𝑘+1 , 𝑅𝑙′ ← 𝑅 𝑘+1 , and
                    Y𝑙′ ← Y𝑘+1 ;
     8            else 𝑅𝑙′ ← 𝑅 𝑘+1 and Y𝑙′ ← Y𝑙′ ∪ Y𝑘+1 ;
     9       𝑁 ← 𝑙 , 𝐿 𝑘 ← 𝐿 ′𝑘 , 𝑅 𝑘 ← 𝑅 ′𝑘 , and Y𝑘 ← Y𝑘′ for 𝑘 = 1, . . . , 𝑁 .
             /* Update target                estimates.                                                     */
                                     Í
    10       𝑧 𝑘 ∈ arg min𝑢 𝑣∈ Y𝑘 {𝜙(𝑢, 𝑣) + 𝜙( 1 − 𝑢, 1 − 𝑣)} for 𝑘 = 1, . . . , 𝑁 .
       Output: (𝐿 𝑘 , 𝑅 𝑘 , 𝑧 𝑘 ) 𝑘 ∈ [ 𝑁 ] , or 𝜎   ˆ 𝑖, 𝑗 = 𝑧 𝑘 if 𝑟ˆ𝑖 − 𝑟ˆ𝑗 ∈ [𝐿 𝑘 , 𝑅 𝑘 ] for all
                      (𝑖, 𝑗) ∈ 𝐷 tra .


with (𝐿 𝑘 , 𝑅 𝑘 , 𝑧 𝑘 ) 𝑘 ∈ [ 𝑁 ] given by Algorithm 1.



Proof of Theorem 1 This theorem can be proved based on the fact that the problem (6)
is a convex and separable problem under the assumption of Theorem 1; refer to Best and
Chakravarti [34, Section 3] or de Leeuw et al. [35, Sections 2.3 and 3.1] for general cases, and
to Barlow et al. [18, Section 1.3] and Robertson et al. [19, Theorem 1.5.1] for the specific case
with 𝜙 = 𝜙sq .                                                                                 □
                                                            Í
    The inner optimization problem of Algorithm 1, arg min𝑢 𝑣 ∈ Y𝑘 {𝜙(𝑢, 𝑣)+𝜙( 1 −𝑢, 1 −
𝑣)}, appeared in Lines 3 and 10 may be a significant computational burden. However,
for a special selection of the loss function 𝜙, this inner problem has a closed-form
solution that can be calculated sequentially and quickly:

                                           Í
Theorem 2 For 𝜙 = 𝜙nll , 𝜙sq , arg min𝑢 𝑣 ∈ Y𝑘 {𝜙(𝑢, 𝑣) + 𝜙(1 − 𝑢, 1 − 𝑣)} in Lines 3 and 10 of
Algorithm 1 becomes | Y1𝑘 | 𝑣 ∈ Y𝑘 𝑣, and 𝜎
                           Í
                                          ˆ in (5) and (7) belongs to Σ.




                                                          6

                                                                   Í
Proof of Theorem 2 The stationary condition becomes 𝜕𝑢 [ 𝑣 ∈ Y𝑘 {𝜙(𝑢, 𝑣) + 𝜙(1 − 𝑢, 1 − 𝑣)}] =
     Í                                                  1               Í
𝜕𝑢 [− 𝑣 ∈ Y𝑘 {𝑣 log 𝑢 + (1 − 𝑣) log(1 − 𝑢)}] = 𝑢(1−𝑢)       {𝑢|Y𝑘 | − 𝑣 ∈ Y𝑘 𝑣} for 𝜙 = 𝜙nll or
𝜕𝑢 [ 𝑣∈ Y𝑘 {𝜙(𝑢, 𝑣) + 𝜙(1 − 𝑢, 1 − 𝑣)}] = 𝜕𝑢 [2 𝑣 ∈ Y𝑘 (𝑢 − 𝑣) 2 ] = 4{|Y𝑘 |𝑢 − 𝑣 ∈ Y𝑘 𝑣} for 𝜙 = 𝜙sq .
    Í                                          Í                               Í
This concludes the proof of this theorem.                                                           □

      However, since the mean | Y1𝑘 | 𝑣 ∈ Y𝑘 𝑣 can take 0, it should be noted that the test
                                                        Í

evaluation of the isotonic Bradley-Terry model, |𝐷1tra | (𝑖, 𝑗 ) ∈𝐷tes 𝜙( 𝜎
                                                                                      Í
                                                                                                      ˆ (𝑟ˆ𝑖 − 𝑟ˆ𝑗 ), 𝑦 𝑖, 𝑗 ) for
 𝜙 = 𝜙nll , can not be calculated (i.e., take NaN). For the the player ranking, the isotonic
Bradley-Terry model does not suffer from this issue by using the evaluation criterion
(4), but for evaluation of the win probability prediction this model may not be suitable
when we have to use the criterion (3) with 𝜙 = 𝜙nll (it does not suffer from this issue
when using the criterion (3) with 𝜙 = 𝜙sq ).
      An important point to remark is that subsequent learning of rate parameter by
minimizing (2) with 𝜎 = 𝜎                   ˆ [𝑡 ] , 𝑡 ≥ 1 can become non-convex generally. However, we
can employ a sub-gradient method with line search of the step size to update the
rate parameters without increasing the training error, though it has no guarantee of
global optimization. Thus, we propose to learn the rate parameters by a (sub-)gradient
method (MM algorithm [24] is also possible for the first time only) and the inverse link
function by an isotonic regression technique alternately, for the isotonic Bradley-Terry
model, ( 𝜎    ˆ [𝑡 ] , (𝑟ˆ𝑖[𝑡 ] )𝑖∈ [𝑛] ) or ( 𝜎
                                               ˆ [𝑡 ] , (𝑟ˆ𝑖[𝑡+1] )𝑖∈ [𝑛] ) with 𝑡 ∈ N.
      Another noteworthy property of the isotonic Bradley-Terry model is that it is more
likely to result in a tie; consider it can hold that 𝜎                         ˆ (𝑟 𝑖 − 𝑟 𝑗 ) = 0.5 even if 𝑟 𝑖 ≠ 𝑟 𝑗 . The
isotonic Bradley-Terry model can accurately output a tie as undecidable when one
has insufficient training pair comparison data to accurately rank the pairs. In relation
to this property, it should be noted that in the isotonic Bradley-Terry model, ranking
                                                                                                             Í
should be performed according to the descending order of Borda count ( 𝑗 ∈ [𝑛] 𝜎(𝑟ˆ𝑖 −
𝑟ˆ𝑗 ))𝑖 ∈ [𝑛] as Shah and Wainwright [36], not that of the rate parameters (𝑟ˆ𝑖 )𝑖∈ [𝑛] : Borda
count would better reflect the strength than the rate parameters for the isotonic
                                                                             Í                         Í
Bradley-Terry model, since (i) 𝑟ˆ𝑘 > 𝑟ˆ𝑙 ⇐⇒
                                                                             Í 𝑗 ∈ [𝑛] 𝜎(𝑟 𝑘 − 𝑟 𝑗 ) > Í 𝑗 ∈ [𝑛] 𝜎(𝑟 𝑙 − 𝑟 𝑗 )
                                                                                         ˆ      ˆ                     ˆ ˆ
for strictly increasing 𝜎 , but (ii) 𝑟ˆ𝑘 > 𝑟ˆ𝑙 ⇐ 𝑗 ∈ [𝑛] 𝜎(𝑟ˆ𝑘 − 𝑟ˆ𝑗 ) > 𝑗 ∈ [𝑛] 𝜎(𝑟ˆ𝑙 − 𝑟ˆ𝑗 ) ,
𝑟ˆ𝑘 > 𝑟ˆ𝑙 ⇒ Í    𝜎(𝑟ˆ𝑘 − 𝑟ˆ𝑙 ) ≥ 0.5, and          Í 𝑟 𝑘 > 𝑟 𝑙 ⇒ 𝜎(𝑟 𝑘 − 𝑟 𝑗 ) ≥ 𝜎(𝑟 𝑙 − 𝑟 𝑗 ) for all 𝑗 ∈ [𝑛] , but
                                                      ˆ        ˆ           ˆ    ˆ           ˆ ˆ
𝑟ˆ𝑘 > 𝑟ˆ𝑙 ⇏ 𝑗 ∈ [𝑛] 𝜎(𝑟ˆ𝑘 − 𝑟ˆ𝑗 ) > 𝑗 ∈ [𝑛] 𝜎(𝑟ˆ𝑙 − 𝑟ˆ𝑗 ) for 𝜎 that is only non-decreasing and
not strictly increasing.

4 Discussion: Relationships to Nonparametric
  Bradley-Terry Model
A significant characteristic of the isotonic Bradley-Terry model is the use of isotonic
regression for the win probability prediction and player ranking. A previous model,
nonparametric Bradley-Terry model [20–22], for the win probability prediction also
shares this characteristic. We here discuss relationships between the isotonic Bradley-
Terry model and nonparametric Bradley-Terry model.
   Under the assumption that the player ranking is known, nonparametric Bradley-
                                                   ˆ 𝑖, 𝑗 defined by the following bivariate
Terry model predicts the win probability 𝑦 𝑖, 𝑗 as 𝜎



                                                                7

isotonic regression problem:
                                                                                                           
                                                              1            ∑︁
   (𝜎
    ˆ 𝑖, 𝑗 ) (𝑖, 𝑗 ) ∈𝐷tra ∈       arg min                                             𝜙(𝜎𝑖, 𝑗 , 𝑦 𝑖, 𝑗 )
                               ( 𝜎𝑖, 𝑗 ) (𝑖, 𝑗) ∈𝐷tra       |𝐷 tra |
                                                                       (𝑖, 𝑗 ) ∈𝐷tra

                                       s.t.                 𝜎 𝑗,𝑖 = 1 − 𝜎𝑖, 𝑗 and 𝜎𝑖, 𝑗 ≤ 𝜎𝑖 ′ , 𝑗 if player 𝑖 ′ is higher-
                                                            ranked than player 𝑖 for all (𝑖, 𝑗), (𝑖 ′ , 𝑗) ∈ 𝐷 tra        (8)

with 𝐷 tra = {(𝑖, 𝑗) ∈ [𝑛] 2 | 𝑖 ≠ 𝑗 }. Then, the solution (𝜎𝑖, 𝑗 ) (𝑖, 𝑗 ) ∈𝐷tra =
(𝜎 ˆ 𝑖, 𝑗 ) (𝑖, 𝑗 ) ∈𝐷tra given by (6) satisfies the conditions in (8), but the solution
(𝜎𝑖, 𝑗 ) (𝑖, 𝑗 ) ∈𝐷tra = ( 𝜎    ˆ 𝑖, 𝑗 ) (𝑖, 𝑗 ) ∈𝐷tra given by (8) does not necessarily satisfy the struc-
tural conditions as in generalized Bradley-Terry model. Therefore, the training error
    1       Í
 | 𝐷tra |                        ˆ 𝑖, 𝑗 , 𝑦 𝑖, 𝑗 ) by the isotonic Bradley-Terry model (6) is larger than or
                (𝑖, 𝑗 ) ∈𝐷tra 𝜙( 𝜎
equal to the training error by the nonparametric Bradley-Terry model (8). This point
may be a demerit of the isotonic Bradley-Terry model.
       On the other hand, the availability for predicting the win probability of an
unmatched player pair and the possibility to improve the player ranking are merits
of the isotonic Bradley-Terry model: Both models construct nonparametric estimates
(𝜎 ˆ 𝑖, 𝑗 ) (𝑖, 𝑗 ) ∈𝐷tra , but the isotonic Bradley-Terry model can predict the win probability
for an unmatched player pair by assuming the structural model 𝜎                                     ˆ (𝑟ˆ𝑖 − 𝑟ˆ𝑗 ) . Also,
                                                                                           ˆ 𝑖, 𝑗 = 𝜎
introducing the model 𝜎                  ˆ 𝑖, 𝑗 = 𝜎 ˆ (𝑟ˆ𝑖 − 𝑟ˆ𝑗 ) allows for the discussion of updating the rate
parameters and player ranking; the nonparametric Bradley-Terry model is designed
under the assumption that the rankings are known in advance, making it difficult to
update them.

5 Numerical Experiments
5.1 Synthetic Data Experiments
We are interested in practical behaviors of the isotonic Bradley-Terry model and sit-
uations where that model can improve the win probability prediction performance
or ranking performance compared with the traditional Bradley-Terry model. To
investigate those aspects, we present synthetic data experiments in this subsection.

Procedure 1
We generated synthetic data (Cauchy- 𝑁 ) consisted of 𝑛 = 25, 50, 100, 200, 400 players
and win probabilities 𝑦 𝑖, 𝑗 = 1 − 𝑦 𝑗,𝑖 ∼ Binomial (𝑁, 𝜎Cauchy (𝑟˜𝑖 − 𝑟˜𝑗 ))/𝑁 with the num-
ber 𝑁 = 1, 5, 25 of matches for each pair of players, underlying inverse link function
𝜎Cauchy (𝑢) ≔ 1𝜋 arctan (𝑢) + 12 , which is the cumulative distribution function of the
standard Cauchy distribution, and underlying players’ strengths 𝑟˜𝑖 ∼ Normal ( 0, 1) ,
where Binomial (𝑢, 𝑣) is the binomial distribution with 𝑢 trials and probability 𝑣 , and
where Normal (𝑢, 𝑣) is the normal distribution with mean 𝑢 and variance 𝑣 . We divided
all the player pairs into 𝐷 tra and 𝐷 tes in 1 : 9, 3 : 7, . . ., 9 : 1 ratios. Because a
random variable following Binomial (𝑁, 𝜎Cauchy (𝑢))/𝑁 with 𝑢 ∈ R has the expectation
value 𝜎Cauchy (𝑢) , the Bradley-Terry model with 𝜎 = 𝜎Cauchy can perform consistent



                                                                           8

estimation of the rate parameter (𝑟˜𝑖 )𝑖=1             𝑛 (ignoring the degrees of freedom for transla-

tion) when 𝑛 → ∞, or 𝑁 → ∞, and so on [10, 37, 38]. However, since we are interested
in a situation with model misspecification, we compared the Bradley-Terry model,
(𝜎ˆ [0] , (𝑟ˆ𝑖[1] )𝑖 ∈ [𝑛] ) , and isotonic Bradley-Terry model, ( 𝜎      ˆ [𝑡 ] , (𝑟ˆ𝑖[𝑡+1] )𝑖 ∈ [𝑛] ) for 𝑡 ∈ [ 9]
and ( 𝜎  ˆ [𝑡 ] , (𝑟ˆ𝑖[𝑡 ] )𝑖 ∈ [𝑛] ) for 𝑡 ∈ [ 10] , with 𝜎
                                                           ˆ [0] = 𝜎Logistic , not with 𝜎       ˆ [0] = 𝜎Cauchy .
This setting is that the Bradley-Terry model can suffer from model misspecification,
which leaves room for improvement by using the isotonic Bradley-Terry model; See
Appendix A for experiments with a specified model. We learned the rate parameters
(2) by a coordinate sub-gradient method with line search of the step size and inverse
link function (6) by PAV algorithm (exactly, we used the IsotonicRegression class
of the Python package sklearn.isotonic [39]), with the objective function (3) for
𝜙 = 𝜙sq (WPP error); See Appendix B for experiments with 𝜙 = 𝜙nll . We repeated this
procedure 1000 trials with random data generation to obtain 1000 test evaluations of
the errors, (3) and (4). Also, we evaluated the tie rate defined by

                                     |{(𝑖, 𝑗) ∈ 𝐷 | 𝜎(𝑟 𝑖 − 𝑟 𝑗 ) = 0.5}|
                                                                          .                                     (9)
                                                    |𝐷|

A larger value of the tie rate means more ties in (𝜎(𝑟 𝑖 − 𝑟 𝑗 )) (𝑖, 𝑗 ) ∈𝐷 . Note that, since
nonparametric Bradley-Terry model reviewed in Section 4 is not applicable to the win
probability prediction for unmatched players, we did not try that method.

Procedure 2
It was observed from Figure 2 that excessive updates in the isotonic Bradley-Terry
model lead to performance degradation due to overfitting. Therefore, the appropriate
selection of the number of updates is crucial. In this additional experiment procedure,
we compared the Bradley-Terry model with the isotonic Bradley-Terry model whose
number of updates was determined via 10-fold cross-validation. We performed this
procedure 1000 trials and evaluated (3), (4), and (9) similar to Procedure 1.

Consideration of Results
Figure 2 shows the dependence of behaviors of the isotonic Bradley-Terry model
(𝜎ˆ [∗] , (𝑟ˆ𝑖[∗] )𝑖∈ [𝑛] ) learned with the loss 𝜙 = 𝜙sq on the number of updates. It would be
obvious that the training WPP error does not increase with each update due to the
design of the isotonic Bradley-Terry model. The test WPP error with 𝜙 = 𝜙sq was
also improved by the isotonic Bradley-Terry model in many cases. In particular, the
improvement was more pronounced when 𝑛, 𝑁 , and the ratio of |𝐷 tra | were small and
when 𝑛 or 𝑁 was large; while the isotonic Bradley-Terry model ( 𝜎              ˆ [1] , (𝑟ˆ𝑖[1] )𝑖 ∈ [𝑛] ) was
the best performer in most cases even when it improved, the isotonic Bradley-Terry
model ( 𝜎    ˆ [1] , (𝑟ˆ𝑖[2] )𝑖 ∈ [𝑛] ) , which underwent more updates, could achieve the best per-
formance under smaller 𝑛, 𝑁 , and the ratio of |𝐷 tra | and under larger 𝑛 and 𝑁 . The
improvement under small 𝑛, 𝑁 , and the ratio of |𝐷 tra | is unrelated to model misspec-
ification, and is likely due to the Bradley-Terry model’s severe failure from overfitting
caused by the scarcity of training data, as Figure 3 also illustrates that |𝑟ˆ𝑖[1] − 𝑟ˆ[1]                𝑗 |




                                                         9

can take a large value for the learned rate parameters (𝑟ˆ𝑖[1] )𝑖∈ [𝑛] ) . On the other hand,
the improvement under large 𝑛 and 𝑁 would be specific to cases of model misspec-
ification, as verified in Appendix A. Regarding training and test ranking errors, the
isotonic Bradley-Terry model improved Kendall’s Tau in most cases. The isotonic
Bradley-Terry model can be interpreted as improving overall ranking performance by
withholding judgment as a tie for player pairs whose strict ranking is difficult to be
determined, as suggested from Figure 2. We can see similar results from Table 1, which
summarizes the results of Procedure 2.

5.2 Real-World Data Experiments
In this subsection, we address numerical experiments with real-world data to see
practical effectiveness of the isotonic Bradley-Terry model.

Procedure 1
We here used win probability data of football Premier League (PL) for 2024/2025
season of 𝑛 = 20 teams and 380 matches (https://www.football-data.co.uk/mmz4281/
2425/E0.csv), baseball MLB for 2025 season of 𝑛 = 30 teams and 2430 matches
(https://www.retrosheet.org/gamelogs/gl2025.zip), and tennis ATP tour for 2025 sea-
son of 𝑛 = 457 players, 2944 matches, and 2522 matched player pairs (https://
github.com/JeffSackmann/tennis atp/blob/master/atp matches 2025.csv). ATP win
probability data is sparse in the sense that only 2522 patterns were played out of
𝑛(𝑛 − 1)/2 = 104196 possible match patterns between two different players. Similar to
the synthesis data experiments in Section 5.1, we compared the (isotonic) Bradley-
Terry models, ( 𝜎                                     ˆ [𝑡 ] , (𝑟ˆ𝑖[𝑡 ] )𝑖∈ [𝑛] ) for 𝑡 ∈ [ 10] , learned with
                   ˆ [𝑡 ] , (𝑟ˆ𝑖[𝑡+1] )𝑖∈ [𝑛] ) and ( 𝜎
𝜙 = 𝜙sq and 𝜎 ˆ [0] = 𝜎Logistic , in terms of WPP error (3) with 𝜙 = 𝜙sq , Kendall’s Tau
(4), and tie rate (9). See also Appendix B for experiments with 𝜙 = 𝜙nll .

Procedure 2
In order to study practical performance comparison, we took an additional experiment
procedure to compare the Bradley-Terry model with the isotonic Bradley-Terry model
whose number of updates was determined via 10-fold cross-validation.

Consideration of Results
Figure 4 shows the dependence of behaviors of the isotonic Bradley-Terry model
 ˆ [∗] , (𝑟ˆ𝑖[∗] )𝑖 ∈ [𝑛] ) on the number of updates, and Table 2 summarizes the results of
(𝜎
Procedure 2. Results are similar to those for synthetic data experiments in Section 5.1:
The isotonic Bradley-Terry model improved the WPP error when the ratio of |𝐷 tra |
was small for the PL and MLB data with small 𝑛, whereas it improved the WPP error
across a wider range of ratio of |𝐷 tra | for the ATP data with large 𝑛; Although verifi-
cation is difficult due to the nature of real-world data, the latter improvement might
be attributed to the mitigation of model misspecification by the isotonic Bradley-
Terry model as Figure 5, rescaled version illustrates. Also, isotonic Bradley-Terry
model improved the ranking performance in most cases. These results suggest practical
effectiveness of the proposed isotonic Bradley-Terry model.


                                                     10

                            𝑁 = 1, |𝐷tra | : |𝐷tes | =                  𝑁 = 5, |𝐷tra | : |𝐷tes | =                      𝑁 = 25, |𝐷tra | : |𝐷tes | =
                      1:9            5:5                 9:1   1:9               5:5                 9:1        1:9               5:5                 9:1




                25
                100
     (3), 𝑛 =
                400
                25
                100
     (4), 𝑛 =




11
                400
                25
                100
     (9), 𝑛 =
                400
     Fig. 2 Part of results of synthetic data experiments, Procedure 1 in Section 5.1: For Cauchy-𝑁 synthetic data with 𝑁 = 1, 5, 25 (left to right), mean
     (marker) and 0.25, 0.5, and 0.75 quantiles (lower, middle, and upper bars) of 1000 trial training (red, solid, diamond) and test (blue, dashed, circle)
     evaluation of WPP error (3) with the squared loss 𝜙 = 𝜙sq , Kendall’s Tau (4), and tie rate (9) (top to bottom) for the isotonic Bradley-Terry model
     learned with the squared loss 𝜙 = 𝜙sq . Smaller (3), or larger (4) indicates a better model. The marker for the best model and model with the most
     ties was filled in, and the outer frame of the figure was highlighted in gray if the best model was significantly better than the Bradley-Terry model
     with respect to Mann-Whitney U test of the significance level 0.05.

                          𝑁 = 1, |𝐷tra | : |𝐷tes | =                               𝑁 = 5, |𝐷tra | : |𝐷tes | =                           𝑁 = 25, |𝐷tra | : |𝐷tes | =
                 1:9               5:5                     9:1          1:9                 5:5                  9:1           1:9                5:5                 9:1




         25
          𝑛=
        100
         400




12
                                                                        Rescaled version: 𝑛, 𝑁 , |𝐷tra | : |𝐷tes | =
                                                       25, 1, 1:9   25, 1, 5:5         25, 1, 9:1            25, 5, 1:9   100, 1, 1:9




     Fig. 3 Part of results of synthetic data experiments, Procedure 1 in Section 5.1: For Cauchy-𝑁 synthetic data with 𝑁 = 1, 5, 25 (left to right), black
                                                                                                                                             [1]  [1]
     diamonds and red circles are training and test data 𝑦𝑖, 𝑗 , and a green curve and a blue polyline are the Bradley-Terry model 𝜎ˆ [0] (ˆ
                                                                                                                                           𝑟𝑖 − 𝑟ˆ𝑗 ) and
                                                [1]     [1]                                                                                                [1]  [1]
                                  ˆ [1] (ˆ
     isotonic Bradley-Terry model 𝜎      𝑟𝑖         − 𝑟ˆ𝑗 ) learned with the squared loss 𝜙 = 𝜙sq in a certain trial, over the range [ −1.1 · max𝑖, 𝑗 | 𝑟ˆ𝑖 − 𝑟ˆ𝑗 |, 1.1 ·
                  [1]  [1]
     max𝑖, 𝑗 | 𝑟ˆ𝑖 − 𝑟ˆ𝑗 | ] or [ −7, 7] in the rescaled version.

     Table 1 Results of synthetic data experiments, Procedure 2 in Section 5.1: For Cauchy-𝑁 synthetic data with 𝑁 = 1, 5, 25 (left to right), mean and standard
     deviation (std) (meanstd ) of 1000 trial test evaluation of WPP error (3) with the squared loss 𝜙 = 𝜙sq and Kendall’s Tau (4) for the Bradley-Terry model
     (upper) and model-selected isotonic Bradley-Terry model learned with the squared loss 𝜙 = 𝜙sq (lower). Smaller (3), or larger (4) indicates a better model. It
     also includes 𝑝-value for the Mann-Whitney U test in the parentheses: A value below the significance level 0.05 implies that the isotonic Bradley-Terry model
     performs significantly better and is highlighted in red bold.
                                        𝑁 = 1, |𝐷tra | : |𝐷tes | =                                    𝑁 = 5, |𝐷tra | : |𝐷tes | =                                   𝑁 = 25, |𝐷tra | : |𝐷tes | =
                         1:9         3:7         5:5              7:3       9:1         1:9        3:7         5:5              7:3       9:1         1:9        3:7         5:5             7:3        9:1

                      .3956.0474 .3531.0481 .2921.0540 .2361.0445 .2157.0531 .1371.0350 .0563.0095 .0465.0065 .0435.0072 .0419.0115 .0361.0140 .0115.0018 .0098.0013 .0092.0015 .0089.0025
                      .3689.0489 .3065.0393 .2576.0355 .2276.0356 .2147.0511 .1332.0328 .0568.0095 .0469.0067 .0438.0074 .0422.0116 .0361.0138 .0116.0019 .0097.0014 .0091.0016 .0087.0025




                25
                       (.0000)     (.0000)    (.0000)    (.0004)    (.4096)    (.0089)    (.8939)    (.9159)    (.8419)    (.7239)    (.5418)    (.9035)    (.2069)    (.1547)    (.0842)
                      .3830.0289 .2756.0402 .2104.0143 .2010.0139 .1968.0206 .0774.0124 .0448.0029 .0415.0028 .0403.0032 .0395.0050 .0155.0026 .0094.0006 .0088.0006 .0085.0007 .0084.0011
                      .3501.0265 .2459.0202 .2098.0133 .2015.0138 .1971.0208 .0761.0110 .0450.0031 .0416.0028 .0403.0032 .0395.0050 .0155.0027 .0092.0006 .0085.0006 .0081.0007 .0080.0011




                50
                       (.0000)     (.0000)    (.2574)    (.7773)    (.6132)    (.0423)    (.9571)    (.7823)    (.5899)    (.3755)    (.6927)    (.0000)    (.0000)    (.0000)    (.0000)
                      .3497.0163 .2042.0068 .1952.0063 .1921.0073 .1904.0105 .0499.0027 .0407.0014 .0394.0014 .0388.0016 .0385.0026 .0104.0005 .0086.0003 .0084.0003 .0082.0003 .0082.0005
                      .2941.0123 .2038.0065 .1953.0063 .1922.0073 .1904.0105 .0500.0026 .0406.0014 .0391.0015 .0385.0017 .0381.0026 .0101.0006 .0082.0003 .0079.0003 .0077.0004 .0077.0005




                100
                       (.0000)     (.1584)    (.6476)    (.5822)    (.4895)    (.7431)    (.0349)    (.0000)    (.0000)    (.0006)    (.0000)    (.0000)    (.0000)    (.0000)    (.0000)




     (3), 𝑛 =
                      .2289.0133 .1934.0037 .1901.0038 .1887.0042 .1879.0057 .0426.0009 .0391.0008 .0385.0008 .0382.0009 .0381.0014 .0090.0002 .0083.0001 .0082.0001 .0081.0002 .0081.0003
                      .2202.0067 .1934.0037 .1900.0039 .1885.0042 .1877.0058 .0424.0010 .0387.0008 .0380.0009 .0377.0010 .0376.0014 .0086.0002 .0078.0002 .0076.0002 .0076.0002 .0075.0003




13
                200
                       (.0000)     (.4075)    (.1961)    (.1280)    (.1423)    (.0000)    (.0000)    (.0000)    (.0000)    (.0000)    (.0000)    (.0000)    (.0000)    (.0000)    (.0000)
                      .1984.0025 .1894.0024 .1879.0025 .1872.0026 .1869.0033 .0399.0005 .0383.0005 .0380.0005 .0379.0005 .0378.0008 .0085.0001 .0081.0001 .0081.0001 .0081.0001 .0080.0001
                      .1980.0026 .1890.0025 .1875.0025 .1868.0026 .1864.0033 .0395.0005 .0378.0005 .0375.0005 .0374.0006 .0373.0008 .0079.0001 .0076.0001 .0075.0001 .0075.0001 .0075.0002




                400
                       (.0010)     (.0019)    (.0002)    (.0001)    (.0013)    (.0000)    (.0000)    (.0000)    (.0000)    (.0000)    (.0000)    (.0000)    (.0000)    (.0000)    (.0000)
                      .1684.0862 .2556.0824    .2989.0775    .3345.0865   .3536.1330 .3217.0879 .5378.0498   .5766.0454    .5912.0515   .6007.0780 .5712.0784 .7535.0246   .7718.0219   .7788.0254   .7832.0415
                      .1707.0883 .2653.0873    .3154.0842    .3534.0933   .3713.1445 .3270.0895 .5530.0522   .5937.0473    .6082.0532   .6184.0800 .5751.0790 .7652.0251   .7844.0223   .7913.0258   .7957.0413




                25
                        (.3049)    (.0051)      (.0000)       (.0000)      (.0020)     (.0757)   (.0000)      (.0000)       (.0000)      (.0000)     (.1161)   (.0000)      (.0000)      (.0000)      (.0000)
                       .2147.0533 .3084.0393   .3602.0366    .3760.0405   .3851.0609 .4677.0431 .5844.0243   .6010.0235    .6076.0257   .6119.0368 .7166.0252 .7768.0115   .7848.0113   .7880.0125   .7900.0182
                       .2223.0555 .3277.0434   .3760.0393    .3918.0437   .4012.0659 .4798.0447 .6013.0259   .6184.0247    .6245.0265   .6284.0378 .7271.0256 .7894.0117   .7973.0114   .8000.0126   .8017.0181




                50
                        (.0010)    (.0000)      (.0000)       (.0000)      (.0000)     (.0000)   (.0000)      (.0000)       (.0000)      (.0000)     (.0000)   (.0000)      (.0000)      (.0000)      (.0000)
                       .2707.0302 .3710.0193   .3892.0196    .3965.0226   .4009.0323 .5620.0176 .6063.0138   .6138.0139    .6169.0151   .6187.0207 .7664.0085 .7873.0064   .7909.0066   .7923.0072   .7931.0099
                       .2854.0325 .3862.0208   .4046.0208    .4118.0238   .4158.0336 .5776.0186 .6229.0142   .6297.0141    .6319.0156   .6328.0212 .7786.0088 .7994.0065   .8019.0065   .8025.0072   .8027.0099




                100
                        (.0000)    (.0000)      (.0000)       (.0000)      (.0000)     (.0000)   (.0000)      (.0000)       (.0000)      (.0000)     (.0000)   (.0000)      (.0000)      (.0000)      (.0000)




     (4), 𝑛 =
                       .3366.0149 .3932.0120   .4017.0122    .4056.0132   .4077.0179 .5961.0100 .6158.0091   .6194.0092    .6210.0097   .6218.0119 .7828.0047 .7920.0043   .7937.0044   .7944.0046   .7948.0056
                       .3520.0154 .4072.0127   .4149.0126    .4183.0137   .4201.0184 .6118.0104 .6300.0092   .6322.0092    .6327.0098   .6329.0121 .7948.0048 .8021.0043   .8026.0044   .8025.0046   .8023.0056




                200
                        (.0000)    (.0000)      (.0000)       (.0000)      (.0000)     (.0000)   (.0000)      (.0000)       (.0000)      (.0000)     (.0000)   (.0000)      (.0000)      (.0000)      (.0000)
                       .3817.0083 .4038.0078   .4080.0079    .4099.0083   .4110.0104 .6110.0065 .6203.0063   .6220.0063    .6229.0064   .6233.0074 .7899.0030 .7941.0029   .7949.0029   .7953.0030   .7955.0035
                       .3942.0088 .4150.0080   .4183.0081    .4196.0085   .4202.0106 .6244.0066 .6311.0063   .6316.0063    .6316.0064   .6315.0074 .7999.0030 .8020.0029   .8018.0029   .8015.0029   .8012.0034




                400
                        (.0000)    (.0000)      (.0000)       (.0000)      (.0000)     (.0000)   (.0000)      (.0000)       (.0000)      (.0000)     (.0000)   (.0000)      (.0000)      (.0000)      (.0000)

                         PL, |𝐷tra | : |𝐷tes | =                              MLB, |𝐷tra | : |𝐷tes | =                                 ATP, |𝐷tra | : |𝐷tes | =
              1:9                 5:5               9:1             1:9                 5:5                  9:1               1:9              5:5                9:1




      (3)
      (4)
      (9)
     Fig. 4 Part of results of real-world data experiments, Procedure 1 in Section 5.2: For PL, MLB, and ATP data (left to right), mean (marker) and
     0.25, 0.5, and 0.75 quantiles (lower, middle, and upper bars) of 1000 trial training (red, solid, diamond) and test (blue, dashed, circle) evaluation of
     WPP error (3) with the squared loss 𝜙 = 𝜙sq , Kendall’s Tau (4), and tie rate (9) (top to bottom) for the isotonic Bradley-Terry model learned with
     the squared loss 𝜙 = 𝜙sq . Smaller (3), or larger (4) indicates a better model. The marker for the best model and model with the most ties was filled
     in, and the outer frame of the figure was highlighted in gray if the best model was significantly better than the Bradley-Terry model with respect to




14
     Mann-Whitney U test of the significance level 0.05.

                          PL, |𝐷tra | : |𝐷tes | =                             MLB, |𝐷tra | : |𝐷tes | =                               ATP, |𝐷tra | : |𝐷tes | =
                1:9                5:5              9:1             1:9                5:5                  9:1               1:9             5:5                 9:1




                                                                    Rescaled version: Data, |𝐷tra | : |𝐷tes | =
                                                          PL, 1:9        ATP, 1:9            ATP, 5:5              ATP, 9:1




     Fig. 5 Part of results of real-world data experiments, Procedure 1 in Section 5.2: For PL, MLB, and ATP data (left to right), black diamonds and red
                                                                                                                           [1]  [1]
                                                                                                                  ˆ [0] (ˆ
     circles are training and test data 𝑦𝑖, 𝑗 , and a green curve and a blue polyline are the Bradley-Terry model 𝜎      𝑟𝑖 − 𝑟ˆ𝑗 ) and isotonic Bradley-Terry
                       [1]  [1]                                                                                                [1]  [1]                     [1]  [1]
     model 𝜎  ˆ [1] (ˆ
                     𝑟𝑖 − 𝑟ˆ𝑗 ) learned with the squared loss 𝜙 = 𝜙sq in a certain trial. over the range [ −1.1 · max𝑖, 𝑗 | 𝑟ˆ𝑖 − 𝑟ˆ𝑗 |, 1.1 · max𝑖, 𝑗 | 𝑟ˆ𝑖 − 𝑟ˆ𝑗 | ] or
     [ −7, 7] in the rescaled version.

     Table 2 Results of real-world data experiments, Procedure 2 in Section 5.2: For PL, MLB, and ATP data (left to right), mean and std (meanstd ) of 1000
     trial test evaluation of WPP error (3) with the squared loss 𝜙 = 𝜙sq and Kendall’s Tau (4) for the Bradley-Terry model (upper) and model-selected
     isotonic Bradley-Terry model learned with the squared loss 𝜙 = 𝜙sq (lower). Smaller (3), or larger (4) indicates a better model. It also includes 𝑝-value for
     the Mann-Whitney U test in the parentheses: A value below the significance level 0.05 implies that the isotonic Bradley-Terry model performs significantly
     better and is highlighted in red bold.
                               PL, |𝐷tra | : |𝐷tes | =                                MLB, |𝐷tra | : |𝐷tes | =                              ATP, |𝐷tra | : |𝐷tes | =
              1:9        3:7            5:5              7:3   9:1     1:9        3:7          5:5           7:3    9:1        1:9        3:7        5:5          7:3   9:1




15
           .2186.0420 .1336.0274 .1012.0136 .0932.0153 .0881.0274 .1407.0285 .0765.0062 .0683.0050 .0654.0068 .0641.0131 .4267.0139 .4015.0139 .2986.0201 .2673.0115 .2543.0177
           .2125.0403 .1310.0224 .1027.0138 .0942.0156 .0889.0276 .1359.0235 .0770.0064 .0686.0051 .0657.0069 .0643.0131 .4141.0143 .3396.0115 .2813.0107 .2628.0099 .2529.0171




     (3)
            (.0004)     (.1613)    (.9892)    (.9223)    (.7480)   (.0010)     (.9485)    (.9023)    (.8122)    (.6737)   (.0000) (.0000) (.0000) (.0000) (.0593)
           .1759.0914 .3048.0643 .3637.0512 .3872.0701 .4096.1441 .0526.0484 .1017.0341 .1224.0356 .1358.0507 .1438.0991 .0646.0266 .1095.0209 .1479.0204 .1720.0240 .1889.0470
           .1800.0939 .3127.0671 .3745.0541 .3989.0740 .4243.1499 .0537.0495 .1057.0373 .1283.0396 .1426.0566 .1527.1093 .0664.0273 .1152.0226 .1521.0209 .1760.0250 .1932.0489




     (4)
             (.1398)   (.0016)    (.0000)    (.0002)    (.0149)     (.3086)   (.0049)    (.0003)    (.0015)    (.0182)     (.0697) (.0000) (.0000) (.0002) (.0190)

6 Conclusion and Future Works
In this study, because conventional usages of generalized Bradley-Terry model may
suffer from model misspecification owing to the selection of a fixed inverse link func-
tion, we proposed the isotonic Bradley-Terry model that learns the rate parameters by
a (sub-)gradient method and the inverse link function by an isotonic regression tech-
nique alternately. Through numerical experiments, we confirmed that the proposed
model could improve the win probability prediction and ranking.
    Generalized Bradley-Terry model is also a foundation for analysis of a variety of
advanced prediction problems for paired comparison data. When we have access to
covariates that characterize each player, we can model the rate parameters in terms
of those covariates [40, 41]. We can consider home-field (or first-move) advantage
by using different rate parameters for home and away settings [42]. When paired
comparisons are performed in prolonged time periods, it may be better to incorporate
time-dependence into the model of the rate parameters; for example, Elo rating system
[23, 43] is a representative time-dependent extension of the Bradley-Terry model. A
multi-stage expansion [44–46], for example, for distinguishing draws, and Plackett-
Luce model [11, 47, 48] for multi-player matches (e.g., horse racing) with 3 or more
players are also closely related. It is one promising direction for future research to
apply the idea of the isotonic Bradley-Terry model that also learns the inverse link
function for these advanced problems.
Acknowledgements. This work was supported by JSPS KAKENHI Grant Number
JP24K23856 and ISM Cooperative Research Program 2025-ISMCRP-1001 and 2026-
ISMCRP-1006. The author would like to express gratitude to the providers of the
open-access datasets used in this study. The football Premier League data were sourced
from football-data.co.uk maintained by Joseph Buchdahl, the baseball MLB data were
from retrosheet.org by Tom Thress, and the tennis ATP tour data were from the
Github repository by Jeff Sackmann (all data were accessed on 14 May 2026).

Appendix A              Experiments with Specified Model
We here show the experimental results with specified model: We generated synthetic
data (Logistic- 𝑁 ) consisted of 𝑛 = 25, 50, 100, 200, 400 players and win probabilities
𝑦 𝑖, 𝑗 = 1 − 𝑦 𝑗,𝑖 ∼ Binomial (𝑁, 𝜎Logistic (𝑟˜𝑖 − 𝑟˜𝑗 ))/𝑁 with the number of matches 𝑁 =
1, 5, 25, and underlying players’ strengths 𝑟˜𝑖 ∼ Normal ( 0, 1) . We performed additional
experiments keeping all other settings identical to Procedures 1 and 2 of the synthetic
data experiments in Section 5.1. Figures B1 and B2 and Table B1 are specified-model
versions of Figures 2 and 3 and Table 1. The isotonic Bradley-Terry model improved
the test WPP error with 𝜙 = 𝜙sq when 𝑛, 𝑁 , and the ratio of |𝐷 tra | were small
(not when 𝑛 or 𝑁 was large unlike cases with model misspecification), and improved
Kendall’s Tau in most cases.




                                           16

Appendix B             Experiments with NLL Loss
We here show the experimental results with NLL loss 𝜙 = 𝜙nll . Figures B3–B6 and
Tables B2 and Table B3 are NLL versions of Figures 2–5 and Tables 1 and Table 2.
The test WPP error with NLL loss 𝜙 = 𝜙nll frequently yields NaN values. Thus, even
if rank tests indicate statistical significance, the isotonic Bradley-Terry model would
still be considered unsuitable for win probability prediction in this setting. On the
other hand, ranking performance could be calculated in all cases, and it was confirmed
that that performance was improved even with the isotonic Bradley-Terry model using
NLL loss.

References
 [1] Bradley, R.A.: Science, statistics, and paired comparisons. Biometrics 32(2), 213–
     239 (1976) https://doi.org/10.2307/2529494

 [2] Cattelan, M.: Models for Paired Comparison Data: A Review with Emphasis on
     Dependent Data. Statistical Science 27(3), 412–433 (2012) https://doi.org/10.
     1214/12-sts396

 [3] Kissler, J., Bäuml, K.-H.: Effects of the beholder’s age on the perception of
     facial attractiveness. Acta Psychologica 104(2), 145–166 (2000) https://doi.org/
     10.1016/s0001-6918(00)00018-4

 [4] Maydeu-Olivares, A., Böckenholt, U.: Modeling subjective health outcomes: Top
     10 reasons to use Thurstone’s method. Medical Care 46(4), 346–348 (2008) https:
     //doi.org/10.1097/mlr.0b013e31816dd8d9

 [5] Mazzuchi, T.A., Linzey, W.G., Bruning, A.: A paired comparison experiment
     for gathering expert judgment for an aircraft wiring risk assessment. Reliability
     Engineering & System Safety 93(5), 722–731 (2008) https://doi.org/10.1016/j.
     ress.2007.03.011

 [6] Rafailov, R., Sharma, A., Mitchell, E., Manning, C.D., Ermon, S., Finn, C.: Direct
     preference optimization: Your language model is secretly a reward model. In:
     Advances in Neural Information Processing Systems, vol. 36, pp. 53728–53741
     (2023). https://doi.org/10.52202/075280-2338

 [7] Chiang, W.-L., Zheng, L., Sheng, Y., Angelopoulos, A.N., Li, T., Li, D., Zhu,
     B., Zhang, H., Jordan, M.I., Gonzalez, J.E., Stoica, I.: Chatbot arena: An open
     platform for evaluating llms by human preference. In: Proceedings of the 41st
     International Conference on Machine Learning (2024)

 [8] Zermelo, E.: Die Berechnung der Turnier-Ergebnisse als ein Maximumproblem
     der Wahrscheinlichkeitsrechnung. Mathematische Zeitschrift 29, 436–460 (1929)
     https://doi.org/10.1007/bf01180541



                                          17

                            𝑁 = 1, |𝐷tra | : |𝐷tes | =                  𝑁 = 5, |𝐷tra | : |𝐷tes | =                      𝑁 = 25, |𝐷tra | : |𝐷tes | =
                      1:9            5:5                 9:1   1:9               5:5                 9:1        1:9               5:5                 9:1




                25
                100
     (3), 𝑛 =
                400
                25
                100
     (4), 𝑛 =




18
                400
                25
                100
     (9), 𝑛 =
                400
     Fig. B1 Part of results of synthetic data experiments, Procedure 1 in Section 5.1 and Appendix A: For Logistic-𝑁 synthetic data with 𝑁 = 1, 5, 25
     (left to right), mean (marker) and 0.25, 0.5, and 0.75 quantiles (lower, middle, and upper bars) of 1000 trial training (red, solid, diamond) and test
     (blue, dashed, circle) evaluation of WPP error (3) with the squared loss 𝜙 = 𝜙sq , Kendall’s Tau (4), and tie rate (9) (top to bottom) for the isotonic
     Bradley-Terry model learned with the squared loss 𝜙 = 𝜙sq . Smaller (3), or larger (4) indicates a better model. The marker for the best model and
     model with the most ties was filled in, and the outer frame of the figure was highlighted in gray if the best model was significantly better than the
     Bradley-Terry model with respect to Mann-Whitney U test of the significance level 0.05.

                                𝑁 = 1, |𝐷tra | : |𝐷tes | =                                            𝑁 = 5, |𝐷tra | : |𝐷tes | =                           𝑁 = 25, |𝐷tra | : |𝐷tes | =
                    1:9                  5:5                         9:1                   1:9                 5:5                  9:1           1:9                5:5                 9:1




          25
          𝑛=
        100
          400




19
                                                                                           Rescaled version: 𝑛, 𝑁 , |𝐷tra | : |𝐷tes | =
                                                              25, 1, 1:9               25, 1, 5:5         25, 1, 9:1            25, 5, 1:9   100, 1, 1:9




     Fig. B2 Part of results of synthetic data experiments, Procedure 1 in Section 5.1 and Appendix A: For Logistic-𝑁 synthetic data with 𝑁 =
     1, 5, 25 (left to right), black diamonds and red circles are training and test data 𝑦𝑖, 𝑗 , and a green curve and a blue polyline are the Bradley-Terry
                       [1]  [1]                                             [1]  [1]
     model 𝜎  ˆ [0] (ˆ
                     𝑟𝑖 − 𝑟ˆ𝑗 ) and isotonic Bradley-Terry model 𝜎 ˆ [1] (ˆ
                                                                          𝑟𝑖 − 𝑟ˆ𝑗 ) learned with the squared loss 𝜙 = 𝜙sq in a certain trial, over the range
                          [1]       [1]                        [1]         [1]
     [ −1.1 · max𝑖, 𝑗 | 𝑟ˆ𝑖     − 𝑟ˆ𝑗     |, 1.1 · max𝑖, 𝑗 | 𝑟ˆ𝑖     − 𝑟ˆ𝑗       | ] or [ −7, 7] in the rescaled version.

     Table B1 Results of real-world data experiments, Procedure 2 in Section 5.1 and Appendix A: For Logistic-𝑁 synthetic data with 𝑁 = 1, 5, 25 (left to right),
     mean and std (meanstd ) of 1000 trial test evaluation of WPP error (3) with the squared loss 𝜙 = 𝜙sq and Kendall’s Tau (4) for the Bradley-Terry model
     (upper) and model-selected isotonic Bradley-Terry model learned with the squared loss 𝜙 = 𝜙sq (lower). Smaller (3), or larger (4) indicates a better model. It
     also includes 𝑝-value for the Mann-Whitney U test in the parentheses: A value below the significance level 0.05 implies that the isotonic Bradley-Terry model
     performs significantly better and is highlighted in red bold.
                                        𝑁 = 1, |𝐷tra | : |𝐷tes | =                                    𝑁 = 5, |𝐷tra | : |𝐷tes | =                                   𝑁 = 25, |𝐷tra | : |𝐷tes | =
                         1:9         3:7         5:5              7:3       9:1         1:9        3:7         5:5              7:3       9:1         1:9        3:7         5:5             7:3        9:1

                       .3880.0477 .3464.0475 .2870.0541 .2315.0433 .2102.0519 .1303.0331 .0544.0094 .0451.0067 .0422.0073 .0407.0114 .0337.0128 .0105.0017 .0090.0013 .0084.0015 .0081.0024
                       .3611.0504 .3022.0392 .2545.0361 .2240.0356 .2100.0508 .1274.0310 .0551.0093 .0455.0068 .0425.0075 .0411.0115 .0339.0127 .0107.0017 .0091.0014 .0085.0015 .0082.0024




                25
                        (.0000)     (.0000)    (.0000)    (.0010)    (.5361)    (.0362)    (.9767)    (.9472)    (.8325)    (.7538)    (.6652)    (.9977)    (.9642)    (.8482)    (.6980)
                       .3752.0298 .2710.0398 .2068.0152 .1970.0144 .1928.0205 .0750.0122 .0434.0031 .0402.0030 .0390.0034 .0383.0051 .0141.0027 .0086.0006 .0080.0006 .0078.0007 .0076.0011
                       .3450.0267 .2434.0204 .2068.0142 .1976.0146 .1930.0205 .0745.0111 .0437.0032 .0403.0030 .0391.0034 .0383.0051 .0143.0027 .0087.0007 .0080.0006 .0078.0007 .0077.0011




                50
                        (.0000)     (.0000)    (.6370)    (.7658)    (.5799)    (.3816)    (.9603)    (.8317)    (.7519)    (.6307)    (.9572)    (.9445)    (.8182)    (.6749)    (.5883)
                       .3435.0173 .2001.0077 .1911.0074 .1880.0082 .1864.0109 .0484.0027 .0394.0016 .0381.0016 .0376.0019 .0372.0027 .0095.0005 .0079.0003 .0076.0003 .0075.0004 .0074.0006
                       .2907.0126 .2003.0076 .1913.0074 .1881.0082 .1865.0110 .0486.0028 .0395.0016 .0381.0016 .0376.0019 .0372.0027 .0095.0006 .0079.0003 .0076.0003 .0075.0004 .0074.0006




                100
                        (.0000)     (.7224)    (.7049)    (.5934)    (.5593)    (.9628)    (.6839)    (.6029)    (.5398)    (.5284)    (.8941)    (.6309)    (.5824)    (.5240)    (.4992)




     (3), 𝑛 =
                       .2241.0122 .1895.0047 .1861.0048 .1847.0051 .1840.0063 .0413.0011 .0378.0010 .0372.0010 .0369.0011 .0368.0015 .0082.0002 .0076.0002 .0074.0002 .0074.0002 .0074.0003
                       .2176.0069 .1895.0047 .1861.0048 .1847.0051 .1840.0063 .0413.0011 .0378.0010 .0372.0010 .0369.0011 .0368.0015 .0082.0002 .0076.0002 .0074.0002 .0074.0002 .0074.0003




20
                200
                        (.0000)     (.5886)    (.5340)    (.5075)    (.5082)    (.6519)    (.5377)    (.5147)    (.5053)    (.5029)    (.5746)    (.5215)    (.5021)    (.5075)    (.5000)
                      .1945.0032 .1854.0032 .1839.0032 .1832.0033 .1829.0039 .0386.0007 .0371.0007 .0368.0007 .0366.0007 .0366.0009 .0077.0001 .0074.0001 .0074.0001 .0073.0001 .0073.0002
                      .1945.0033 .1854.0032 .1839.0032 .1832.0033 .1829.0039 .0386.0007 .0371.0007 .0368.0007 .0366.0007 .0366.0009 .0077.0001 .0074.0001 .0074.0001 .0073.0001 .0073.0002




                400
                        (.6775)     (.5125)    (.5060)    (.5042)    (.5016)    (.5271)    (.5066)    (.5015)    (.5000)    (.5022)    (.5110)    (.5000)    (.5000)    (.5000)    (.5000)
                      .1839.0879 .2705.0834    .3118.0800    .3464.0870   .3683.1309 .3532.0893 .5582.0553   .5951.0526    .6093.0579   .6173.0834 .6021.0770 .7749.0303   .7918.0287   .7986.0314   .8027.0454
                      .1858.0898 .2810.0867    .3287.0864    .3651.0936   .3861.1414 .3594.0913 .5730.0570   .6115.0533    .6262.0589   .6328.0851 .6059.0771 .7857.0300   .8033.0286   .8101.0310   .8147.0440




                25
                        (.3055)    (.0036)      (.0000)       (.0000)      (.0024)     (.0595)   (.0000)      (.0000)       (.0000)      (.0000)     (.1291)   (.0000)      (.0000)      (.0000)      (.0000)
                       .2300.0545 .3201.0422   .3713.0400    .3878.0435   .3965.0613 .4892.0463 .6027.0312   .6191.0303    .6256.0320   .6297.0424 .7412.0287 .7962.0171   .8037.0167   .8068.0175   .8085.0225
                       .2386.0572 .3395.0453   .3869.0423    .4037.0464   .4128.0645 .5014.0475 .6193.0317   .6360.0309    .6418.0324   .6455.0432 .7512.0287 .8079.0170   .8151.0164   .8179.0171   .8189.0222




                50
                        (.0004)    (.0000)      (.0000)       (.0000)      (.0000)     (.0000)   (.0000)      (.0000)       (.0000)      (.0000)     (.0000)   (.0000)      (.0000)      (.0000)      (.0000)
                       .2849.0318 .3830.0230   .4012.0232    .4086.0256   .4127.0339 .5812.0219 .6246.0190   .6323.0191    .6353.0201   .6372.0250 .7870.0121 .8067.0107   .8102.0108   .8116.0113   .8124.0135
                       .3002.0348 .3979.0242   .4165.0242    .4237.0268   .4274.0355 .5966.0224 .6410.0191   .6476.0191    .6499.0201   .6511.0252 .7985.0121 .8179.0104   .8204.0105   .8209.0110   .8212.0133




                100
                        (.0000)    (.0000)      (.0000)       (.0000)      (.0000)     (.0000)   (.0000)      (.0000)       (.0000)      (.0000)     (.0000)   (.0000)      (.0000)      (.0000)      (.0000)




     (4), 𝑛 =
                       .3483.0165 .4050.0152   .4136.0154    .4174.0162   .4196.0198 .6145.0139 .6342.0130   .6378.0131    .6395.0135   .6405.0153 .8023.0078 .8111.0074   .8127.0075   .8135.0076   .8139.0084
                       .3626.0170 .4191.0157   .4269.0158    .4302.0164   .4318.0202 .6302.0142 .6481.0130   .6504.0131    .6511.0135   .6513.0153 .8135.0077 .8205.0072   .8210.0073   .8209.0075   .8207.0082




                200
                        (.0000)    (.0000)      (.0000)       (.0000)      (.0000)     (.0000)   (.0000)      (.0000)       (.0000)      (.0000)     (.0000)   (.0000)      (.0000)      (.0000)      (.0000)
                       .3935.0107 .4157.0103   .4200.0103    .4219.0106   .4229.0122 .6294.0094 .6388.0092   .6405.0092    .6413.0093   .6418.0101 .8090.0053 .8132.0052   .8139.0052   .8143.0053   .8145.0056
                       .4061.0111 .4272.0105   .4305.0105    .4317.0107   .4321.0124 .6426.0094 .6495.0091   .6501.0092    .6501.0092   .6500.0100 .8185.0052 .8206.0051   .8203.0051   .8199.0052   .8197.0056




                400
                        (.0000)    (.0000)      (.0000)       (.0000)      (.0000)     (.0000)   (.0000)      (.0000)       (.0000)      (.0000)     (.0000)   (.0000)      (.0000)      (.0000)      (.0000)

                            𝑁 = 1, |𝐷tra | : |𝐷tes | =                 𝑁 = 5, |𝐷tra | : |𝐷tes | =                       𝑁 = 25, |𝐷tra | : |𝐷tes | =
                      1:9            5:5                 9:1   1:9              5:5                 9:1        1:9                5:5                 9:1




                25
                100
     (3), 𝑛 =
                400
                25
                100
     (4), 𝑛 =




21
                400
                25
                100
     (9), 𝑛 =
                400
     Fig. B3 Part of results of synthetic data experiments, Procedure 1 in Section 5.1 and Appendix B: For Cauchy-𝑁 synthetic data with 𝑁 = 1, 5, 25
     (left to right), mean (marker) and 0.25, 0.5, and 0.75 quantiles (lower, middle, and upper bars) of 1000 trial training (red, solid, diamond) and test
     (blue, dashed, circle) evaluation of WPP error (3) with the NLL loss 𝜙 = 𝜙nll , Kendall’s Tau (4), and tie rate (9) (top to bottom) for the isotonic
     Bradley-Terry model learned with the NLL loss 𝜙 = 𝜙nll . Smaller (3), or larger (4) indicates a better model. The marker for the best model and
     model with the most ties was filled in, and the outer frame of the figure was highlighted in gray if the best model was significantly better than the
     Bradley-Terry model with respect to Mann-Whitney U test of the significance level 0.05.

                                𝑁 = 1, |𝐷tra | : |𝐷tes | =                                            𝑁 = 5, |𝐷tra | : |𝐷tes | =                           𝑁 = 25, |𝐷tra | : |𝐷tes | =
                    1:9                  5:5                         9:1                   1:9                 5:5                  9:1           1:9                5:5                 9:1




          25
          𝑛=
        100
          400




22
                                                                                           Rescaled version: 𝑛, 𝑁 , |𝐷tra | : |𝐷tes | =
                                                              25, 1, 1:9               25, 1, 5:5         25, 1, 9:1            25, 5, 1:9   100, 1, 1:9




     Fig. B4 Part of results of synthetic data experiments, Procedure 1 in Section 5.1 and Appendix B: For Cauchy-𝑁 synthetic data with 𝑁 =
     1, 5, 25 (left to right), black diamonds and red circles are training and test data 𝑦𝑖, 𝑗 , and a green curve and a blue polyline are the Bradley-Terry
                       [1]  [1]                                              [1]  [1]
     model 𝜎  ˆ [0] (ˆ
                     𝑟𝑖 − 𝑟ˆ𝑗 ) and isotonic Bradley-Terry model 𝜎  ˆ [1] (ˆ
                                                                           𝑟𝑖 − 𝑟ˆ𝑗 ) learned with the NLL loss 𝜙 = 𝜙nll in a certain trial, over the range
                          [1]       [1]                        [1]         [1]
     [ −1.1 · max𝑖, 𝑗 | 𝑟ˆ𝑖     − 𝑟ˆ𝑗     |, 1.1 · max𝑖, 𝑗 | 𝑟ˆ𝑖     − 𝑟ˆ𝑗       | ] or [−7, 7] in the rescaled version.

     Table B2 Results of synthetic data experiments, Procedure 2 in Section 5.1 and Appendix B: For Cauchy-𝑁 synthetic data with 𝑁 = 1, 5, 25 (left to right), mean and
     std (meanstd ) of 1000 trial test evaluation of WPP error (3) with the NLL loss 𝜙 = 𝜙nll and Kendall’s Tau (4) for the Bradley-Terry model (upper) and
     model-selected isotonic Bradley-Terry model learned with the NLL loss 𝜙 = 𝜙nll (lower). Smaller (3), or larger (4) indicates a better model. It also includes 𝑝-value for
     the Mann-Whitney U test in the parentheses: A value below the significance level 0.05 implies that the isotonic Bradley-Terry model performs significantly better and
     is highlighted in red bold. – implies that errors include NaN.
                                          𝑁 = 1, |𝐷tra | : |𝐷tes | =                                         𝑁 = 5, |𝐷tra | : |𝐷tes | =                                    𝑁 = 25, |𝐷tra | : |𝐷tes | =
                           1:9           3:7           5:5             7:3        9:1         1:9          3:7         5:5              7:3       9:1         1:9        3:7         5:5             7:3        9:1

                      11.80764.3672 2.15161.6534 .6032.4154 .3801.2002 .3341.1798 1.3032.6484 .3235.1244 .2877.0172 .2833.0169 .2809.0250 .3371.1100 .2810.0106 .2790.0112 .2780.0123 .2773.0166
                            –                         –          –          –           –          –          –          –          –          –          –          –          –          –




                25
                                    2.15161.6534
                         (.7136)       (.5000)     (.5362)    (.5438)    (.5460)     (.7645)    (.8782)    (.9476)    (.8897)    (.6829)    (.8684)    (.9655)    (.9281)    (.6875)    (.4358)
                      6.39593.1135 .4528.1934 .3143.0543 .2967.0256 .2905.0254 .5110.2260 .2860.0097 .2819.0085 .2806.0091 .2797.0125 .2893.0247 .2790.0073 .2783.0074 .2780.0077 .2778.0093
                                          –           –          –          –           –          –          –          –          –          –          –          –          –          –




                50
                      6.39593.1135
                         (.5000)       (.5119)     (.5367)    (.6271)    (.5387)     (.5739)    (.9896)    (.9988)    (.9624)    (.7921)    (.9575)    (.9768)    (.8379)    (.2425)    (.1130)
                       .9624.3679 .3020.0186 .2886.0083 .2848.0085 .2828.0124 .2960.0235 .2807.0052 .2792.0053 .2786.0057 .2783.0072 .2800.0049 .2778.0049 .2775.0050 .2774.0051 .2774.0059
                       .9624.3679         –           –          –          –           –          –          –          –          –          –          –          –          –          –




                100
                         (.5000)       (.6354)     (.8181)    (.8499)    (.5953)     (.8472)   (1.0000) (1.0000) (.9995)         (.6208)    (.9986)    (.9980)    (.5629)    (.0551)    (.0037)




     (3), 𝑛 =
                       .3476.0412 .2863.0044 .2824.0044 .2808.0048 .2798.0066 .2831.0036 .2789.0036 .2782.0037 .2779.0038 .2777.0045 .2784.0035 .2775.0035 .2774.0036 .2773.0036 .2772.0039
                       .3476.0412         –           –          –          –           –          –          –          –          –          –          –          –          –          –




23
                200
                         (.5000)       (.9847)     (.9992)    (.9750)    (.8104)    (1.0000) (1.0000) (1.0000) (.9838)           (.3354)    (.9859)    (.8261)    (.5511)    (.0136)    (.0000)
                       .2927.0046 .2816.0028 .2798.0028 .2790.0030 .2786.0038 .2800.0026 .2781.0026 .2778.0026 .2776.0027 .2775.0029 .2778.0025 .2774.0026 .2774.0026 .2773.0026 .2773.0027
                            –             –           –          –          –           –          –          –          –          –          –          –          –          –          –




                400
                         (.7571)      (1.0000)    (1.0000) (.9986)       (.3936)    (1.0000) (1.0000) (1.0000) (.9800)           (.0429)    (.9437)    (.3308)    (.0378)    (.0009)    (.0000)
                       .1681.0867     .2679.0743     .3221.0720    .3479.0836   .3578.1319 .3226.0896   .5402.0493   .5755.0456    .5903.0518   .5995.0780 .5724.0800 .7514.0250   .7699.0220   .7774.0255   .7818.0416
                       .1705.0892     .2799.0786     .3359.0776    .3619.0886   .3724.1421 .3289.0921   .5542.0515   .5920.0471    .6071.0531   .6175.0812 .5770.0807 .7634.0257   .7828.0224   .7905.0256   .7956.0414




                25
                         (.2606)       (.0004)        (.0000)       (.0001)      (.0091)     (.0581)     (.0000)      (.0000)       (.0000)      (.0000)     (.0879)   (.0000)      (.0000)      (.0000)      (.0000)
                        .2113.0518    .3330.0364     .3631.0366    .3761.0404   .3843.0611 .4774.0416   .5831.0242   .5998.0234    .6065.0256   .6109.0365 .7146.0252 .7749.0114   .7833.0112   .7868.0124   .7889.0181
                        .2184.0543    .3461.0382     .3780.0393    .3918.0429   .4010.0664 .4898.0428   .6001.0253   .6174.0244    .6239.0263   .6278.0379 .7255.0260 .7881.0116   .7965.0114   .7995.0126   .8010.0181




                50
                         (.0023)       (.0000)        (.0000)       (.0000)      (.0000)     (.0000)     (.0000)      (.0000)       (.0000)      (.0000)     (.0000)   (.0000)      (.0000)      (.0000)      (.0000)
                        .2972.0254    .3727.0196     .3886.0198    .3958.0225   .4002.0322 .5618.0174   .6051.0138   .6129.0139    .6161.0151   .6180.0208 .7639.0084 .7859.0064   .7898.0065   .7913.0072   .7922.0099
                        .3089.0266    .3875.0211     .4044.0208    .4112.0237   .4158.0339 .5773.0182   .6223.0143   .6294.0143    .6317.0154   .6326.0211 .7771.0088 .7988.0064   .8017.0066   .8023.0072   .8026.0099




                100
                         (.0000)       (.0000)        (.0000)       (.0000)      (.0000)     (.0000)     (.0000)      (.0000)       (.0000)      (.0000)     (.0000)   (.0000)      (.0000)      (.0000)      (.0000)




     (4), 𝑛 =
                        .3525.0138    .3926.0120     .4010.0122    .4050.0132   .4072.0178 .5947.0100   .6149.0090   .6187.0092    .6205.0097   .6213.0119 .7810.0046 .7909.0042   .7927.0043   .7936.0046   .7940.0056
                        .3656.0146    .4070.0126     .4147.0127    .4181.0137   .4199.0184 .6108.0104   .6296.0092   .6319.0094    .6327.0098   .6327.0121 .7939.0048 .8019.0043   .8026.0044   .8025.0046   .8023.0056




                200
                         (.0000)       (.0000)        (.0000)       (.0000)      (.0000)     (.0000)     (.0000)      (.0000)       (.0000)      (.0000)     (.0000)   (.0000)      (.0000)      (.0000)      (.0000)
                        .3816.0083    .4031.0078     .4075.0079    .4095.0083   .4106.0104 .6099.0064   .6197.0062   .6215.0063    .6224.0064   .6229.0074 .7885.0029 .7932.0029   .7941.0029   .7945.0029   .7947.0035
                        .3944.0088    .4147.0081     .4179.0082    .4192.0084   .4197.0107 .6237.0066   .6308.0064   .6314.0064    .6313.0064   .6313.0074 .7994.0031 .8019.0029   .8018.0029   .8015.0029   .8012.0035




                400
                         (.0000)       (.0000)        (.0000)       (.0000)      (.0000)     (.0000)     (.0000)      (.0000)       (.0000)      (.0000)     (.0000)   (.0000)      (.0000)      (.0000)      (.0000)

                         PL, |𝐷tra | : |𝐷tes | =                               MLB, |𝐷tra | : |𝐷tes | =                               ATP, |𝐷tra | : |𝐷tes | =
               1:9               5:5                9:1             1:9                 5:5                   9:1              1:9              5:5               9:1




      (3)
      (4)
      (9)
     Fig. B5 Part of results of real-world data experiments, Procedure 1 in Section 5.2 and Appendix B: For PL, MLB, and ATP data (left to right),
     mean (marker) and 0.25, 0.5, and 0.75 quantiles (lower, middle, and upper bars) of 1000 trial training (red, solid, diamond) and test (blue, dashed,
     circle) evaluation of WPP error (3) with the NLL loss 𝜙 = 𝜙nll , Kendall’s Tau (4), and tie rate (9) (top to bottom) for the isotonic Bradley-Terry
     model learned with the NLL loss 𝜙 = 𝜙nll . Smaller (3), or larger (4) indicates a better model. The marker for the best model and model with the
     most ties was filled in, and the outer frame of the figure was highlighted in gray if the best model was significantly better than the Bradley-Terry
     model with respect to Mann-Whitney U test of the significance level 0.05.




24
                          PL, |𝐷tra | : |𝐷tes | =                              MLB, |𝐷tra | : |𝐷tes | =                              ATP, |𝐷tra | : |𝐷tes | =
                1:9                5:5              9:1             1:9                 5:5                  9:1               1:9            5:5                9:1




                                                                     Rescaled version: Data, |𝐷tra | : |𝐷tes | =
                                                          PL, 1:9         ATP, 1:9            ATP, 5:5              ATP, 9:1




     Fig. B6 Part of results of real-world data experiments, Procedure 1 in Section 5.2 and Appendix B: For PL, MLB, and ATP data (left to right),
                                                                                                                                                  [1]  [1]
                                                                                                                                         ˆ [0] (ˆ
     black diamonds and red circles are training and test data 𝑦𝑖, 𝑗 , and a green curve and a blue polyline are the Bradley-Terry model 𝜎      𝑟𝑖 − 𝑟ˆ𝑗 )
                                                    [1]     [1]                                                                                             [1]  [1]
                                      ˆ [1] (ˆ
     and isotonic Bradley-Terry model 𝜎      𝑟𝑖         − 𝑟ˆ𝑗 ) learned with the NLL loss 𝜙 = 𝜙nll in a certain trial, over the range [ −1.1 · max𝑖, 𝑗 | 𝑟ˆ𝑖 − 𝑟ˆ𝑗 |, 1.1 ·
                  [1]  [1]
     max𝑖, 𝑗 | 𝑟ˆ𝑖 − 𝑟ˆ𝑗 | ] or [ −7, 7] in the rescaled version.

     Table B3 Results of real-world data experiments, Procedure 2 in Section 5.2 and Appendix B: For PL, MLB, and ATP data (left to right), mean and std (meanstd ) of
     1000 trial test evaluation of WPP error (3) with the NLL loss 𝜙 = 𝜙nll and Kendall’s Tau (4) for the Bradley-Terry model (upper) and model-selected isotonic
     Bradley-Terry model learned with the NLL loss 𝜙 = 𝜙nll (lower). Smaller (3), or larger (4) indicates a better model. It also includes 𝑝-value for the Mann-Whitney U
     test in the parentheses: A value below the significance level 0.05 implies that the isotonic Bradley-Terry model performs significantly better and is highlighted in red
     bold. – implies that errors include NaN.
                               PL, |𝐷tra | : |𝐷tes | =                                MLB, |𝐷tra | : |𝐷tes | =                                      ATP, |𝐷tra | : |𝐷tes | =
               1:9         3:7           5:5             7:3   9:1      1:9        3:7         5:5           7:3    9:1          1:9          3:7             5:5              7:3        9:1




25
           2.58041.2334 .5358.3756 .3328.0542 .3189.0318 .3112.0334 .9516.5431 .3638.0609 .3502.0046 .3469.0049 .3453.0079 9.02692.2872 2.2744.3300 1.6829.2006 1.4985.1946 1.4047.3220
                 –           –          –          –          –          –          –          –          –          –     9.02692.2872 2.2744.3300 1.6829.2006 1.4985.1946 1.4047.3220




     (3)
              (.9870)     (.6934)    (.7872)    (.7159)    (.7064)    (.7125)    (.7757)    (.9274)    (.9519)    (.9238)     (.5000)     (.5000)     (.5000)     (.5000)     (.5000)
            .1736.0932   .3206.0575 .3711.0488 .3934.0693 .4154.1429 .0533.0483 .1031.0341 .1239.0354 .1375.0508 .1454.0989   .0678.0239   .1364.0173     .1651.0175      .1818.0234   .1966.0463
            .1779.0969   .3299.0604 .3833.0513 .4051.0740 .4279.1460 .0545.0497 .1065.0363 .1297.0398 .1454.0560 .1551.1072   .0693.0244   .1414.0185     .1704.0186      .1870.0249   .2020.0485




     (4)
              (.1219)     (.0001)    (.0000)    (.0001)    (.0232)     (.2910)   (.0151)    (.0003)    (.0004)    (.0127)       (.0814)     (.0000)        (.0000)         (.0000)      (.0064)

 [9] Ford Jr., L.R.: Solution of a ranking problem from binary comparisons. The
     American Mathematical Monthly 64(8, Part 2), 28–33 (1957) https://doi.org/10.
     2307/2308513

[10] Bradley, R.A., Terry, M.E.: Rank analysis of incomplete block designs: I. The
     method of paired comparisons. Biometrika 39(3/4), 324–345 (1952) https://doi.
     org/10.2307/2527550

[11] Luce, R.D.: Individual Choice Behavior vol. 4. John Wiley & Sons, New York
     (1959)

[12] Thurstone, L.L.: A law of comparative judgment. Psychological Review 34(4),
     273–286 (1927) https://doi.org/10.1037/h0070288

[13] Mosteller, F.: Remarks on the method of paired comparisons: I. The least
     squares solution assuming equal standard deviations and equal correlations.
     Psychometrika 16(1), 3–9 (1951) https://doi.org/10.1007/978-0-387-44956-2 8

[14] Stern, H.: A continuum of paired comparisons models. Biometrika 77(2), 265–273
     (1990) https://doi.org/10.2307/2336804

[15] Ayer, M., Brunk, H.D., Ewing, G.M., Reid, W.T., Silverman, E.: An empiri-
     cal distribution function for sampling with incomplete information. The Annals
     of Mathematical Statistics 26(4), 641–647 (1955) https://doi.org/10.1214/aoms/
     1177728423

[16] Brunk, H.D.: Maximum likelihood estimates of monotone parameters. The Annals
     of Mathematical Statistics 26(4), 607–616 (1955) https://doi.org/10.1214/aoms/
     1177728420

[17] Van Eeden, C.: Maximum likelihood estimation of ordered probabilities. Pro-
     ceedings of the Koninklijke Nederlandse Akademie van Wetenschappen, Seriese
     A 59(4), 444–455 (1956) https://doi.org/10.1016/s1385-7258(56)50060-1

[18] Barlow, R.E., Bartholomew, D.J., Bremner, J.M., Brunk, H.D.: Statistical
     Inference Under Order Restrictions: The Theory and Application of Isotonic
     Regression. John Wiley & Sons, London and New York (1972)

[19] Robertson, T., Wright, F.T., Dykstra, R.L.: Order Restricted Statistical Infer-
     ence. John Wiley & Sons, Chichester (1988)

[20] Chatterjee, S.: Matrix estimation by universal singular value thresholding. The
     Annals of Statistics 43(1), 177–214 (2015) https://doi.org/10.1214/14-aos1272

[21] Shah, N., Balakrishnan, S., Guntuboyina, A., Wainwright, M.: Stochastically
     transitive models for pairwise comparisons: Statistical and computational issues.
     In: Proceedings of the 33rd International Conference on Machine Learning, pp.



                                         26

    11–20 (2016). https://doi.org/10.1109/tit.2016.2634418

[22] Chatterjee, S., Guntuboyina, A., Sen, B.: On matrix estimation under mono-
     tonicity constraints. Bernoulli 24(2), 1072–1100 (2018) https://doi.org/10.3150/
     16-bej865

[23] Elo, A.E., Sloan, S.: The Rating of Chessplayers: Past and Present. Arco
     Publishing, Inc., New York (1978)

[24] Hunter, D.R.: MM algorithms for generalized Bradley-Terry models. The Annals
     of Statistics 32(1), 384–406 (2004) https://doi.org/10.1214/aos/1079120141

[25] Nelder, J.A., Wedderburn, R.W.M.: Generalized linear models. Journal of the
     Royal Statistical Society Series A: Statistics in Society 135(3), 370–384 (1972)
     https://doi.org/10.2307/2344614

[26] Bianco, A.M., Yohai, V.J.: Robust estimation in the logistic regression model. In:
     Robust Statistics, Data Analysis, and Computer Intensive Methods, pp. 17–34
     (1996). https://doi.org/10.1007/978-1-4612-2380-1 2

[27] Yamasaki, R., Tanaka, T.: Label Smoothing is Robustification against Model
     Misspecification. arXiv preprint arXiv:2305.08501 (2023)

[28] Kendall, M.G.: A new measure of rank correlation. Biometrika 30(1-2), 81–93
     (1938) https://doi.org/10.2307/2332226

[29] Spearman, C.: The Proof and Measurement of Association between Two Things.
     The American Journal of Psychology 15(1), 72–101 (1904) https://doi.org/10.
     1037/11491-005

[30] Noether, G.E.: Why kendall tau? Teaching Statistics 3(2), 41–43 (1981) https:
     //doi.org/10.1111/j.1467-9639.1981.tb00422.x

[31] Brunk, H.D., Ewing, G.M., Utz, W.R.: Minimizing integrals in certain classes of
     monotone functions. Pacific Journal of Mathematics 7(1), 833–847 (1957) https:
     //doi.org/10.2140/pjm.1957.7.833

[32] Thompson Jr., W.A.: The problem of negative estimates of variance components.
     The Annals of Mathematical Statistics 33(1), 273–289 (1962) https://doi.org/10.
     1214/aoms/1177704731

[33] Lee, C.-I.C.: The min-max algorithm and isotonic regression. The Annals of
     Statistics 11(2), 467–477 (1983) https://doi.org/10.1214/aos/1176346153

[34] Best, M.J., Chakravarti, N.: Active set algorithms for isotonic regression; a
     unifying framework. Mathematical Programming 47(1), 425–439 (1990) https:
     //doi.org/10.1007/bf01580873



                                          27

[35] Leeuw, J., Hornik, K., Mair, P.: Isotone optimization in R: Pool-adjacent-violators
     algorithm (PAVA) and active set methods. Journal of Statistical Software 32(5),
     1–24 (2010) https://doi.org/10.18637/jss.v032.i05

[36] Shah, N.B., Wainwright, M.J.: Simple, robust and optimal ranking from pairwise
     comparisons. Journal of Machine Learning Research 18(199), 1–38 (2018)

[37] Han, R., Ye, R., Tan, C., Chen, K.: Asymptotic theory of sparse Bradley–Terry
     model. Annals of Applied Probability 30(5), 2491–2515 (2020) https://doi.org/
     10.1214/20-aap1564

[38] Simons, G., Yao, Y.-C.: Asymptotics when the number of parameters tends
     to infinity in the Bradley-Terry model for paired comparisons. The Annals of
     Statistics 27(3), 1041–1060 (1999) https://doi.org/10.1214/aos/1018031267

[39] Pedregosa, F., Varoquaux, G., Gramfort, A., Michel, V., Thirion, B., Grisel, O.,
     Blondel, M., Prettenhofer, P., Weiss, R., Dubourg, V., Vanderplas, J., Passos, A.,
     Cournapeau, D., Brucher, M., Perrot, M., Duchesnay, E.: Scikit-learn: Machine
     learning in Python. Journal of Machine Learning Research 12, 2825–2830 (2011)

[40] Springall, A.: Response surface fitting using a generalization of the Bradley-
     Terry paired comparison model. Journal of the Royal Statistical Society Series C:
     Applied Statistics 22(1), 59–68 (1973) https://doi.org/10.2307/2346303

[41] De Soete, G., Winsberg, S.: A Thurstonian pairwise choice model with univariate
     and multivariate spline transformations. Psychometrika 58(2), 233–256 (1993)
     https://doi.org/10.1007/bf02294575

[42] David, H.A.: The Method of Paired Comparisons vol. 12. Charles Griffin and
     Company Ltd., London (1963)

[43] Glickman, M.E.: A comprehensive guide to chess ratings. American Chess Journal
     3(1), 59–102 (1995)

[44] Glenn, W.A., David, H.A.: Ties in paired-comparison experiments using a mod-
     ified Thurstone-Mosteller model. Biometrics 16(1), 86–109 (1960) https://doi.
     org/10.2307/2527957

[45] Rao, P.V., Kupper, L.L.: Ties in paired-comparison experiments: A generaliza-
     tion of the Bradley-Terry model. Journal of the American Statistical Association
     62(317), 194–204 (1967) https://doi.org/10.2307/2285921

[46] Davidson, R.R.: On extending the Bradley-Terry model to accommodate ties in
     paired comparison experiments. Journal of the American Statistical Association
     65(329), 317–328 (1970) https://doi.org/10.1080/01621459.1970.10481082

[47] Plackett, R.L.: The analysis of permutations. Journal of the Royal Statistical



                                          28

    Society Series C: Applied Statistics 24(2), 193–202 (1975) https://doi.org/10.
    2307/2346567

[48] Marden, J.I.: Analyzing and Modeling Rank Data. CRC Press, Boca Raton
     (1996)




                                       29


