<!-- source: library/preprints/arXiv/2026/2026 - How opponent selection shapes the skill-rating relationship of players in competitive games - Saha et al.pdf -->
<!-- item: https://arxiv.org/abs/2612.36952 -->
<!-- authors: Shatadru Saha, Shivani Choudhury, Vishwa Bandhu Pathak, Deepak Bhat -->
<!-- machine conversion from the stored PDF via pdftotext, 2026-12-23; equations, tables and figures are NOT preserved - consult the PDF for those -->

# How opponent selection shapes the skill-rating relationship of players in competitive games

                                                  ,




                                                  How opponent selection shapes the skill–rating
                                                  relationship of players in competitive games
                                                  Shatadru Saha,1,2 Shivani Choudhury,3 Vishwa Bandhu Pathak4 and Deepak Bhat 4,∗

                                                  1
                                                    School of Physical Sciences, National Institute of Science Education and Research, Jatni 752050, India
                                                  2
                                                    Homi Bhabha National Institute, Training School Complex, Anushaktinagar, Mumbai 400094, India
arXiv:2612.36952v1 [physics.soc-ph] 22 Dec 2026




                                                  3
                                                    Department of Physics and Astronomy, University of New Mexico, USA
                                                  4
                                                    Department of Physics, School of Advanced Sciences, Vellore Institute of Technology, Vellore 632014, Tamil Nadu, India
                                                  ∗
                                                    To whom correspondence should be addressed: deepak.bhat@vit.ac.in



                                                  Abstract
                                                  Player ratings are widely regarded as indicators of their intrinsic skill in competitive games. However, how strategic
                                                  opponent selection, whereby players choose their opponents based on their ratings, influences the skill-rating
                                                  relationship remains poorly understood. We investigate the relationship between chess players’ ratings and their
                                                  playing accuracy using an agent-based model in which accuracy is treated as the probability of a player making
                                                  engine-like moves throughout a game. We find that random pairing of players produces a definite relationship
                                                  between skill and rating, but the resulting ratings are an order of magnitude lower than those observed in real-
                                                  world chess players. In contrast, strategic pairing, in which players select opponents with ratings similar to their
                                                  own in a regulated manner, can reproduce the range of ratings observed in competitive chess. Strikingly, we find
                                                  that personalized strategic pairing —a common practice in chess—can undermine the relationship between skill and
                                                  rating, allowing a player with lower intrinsic skill to attain a higher rating than a more skilled player.
                                                  Keywords Competitive games, Chess rating, Elo rating, Opponent selection

                                                  Significance statement
                                                  When does a performance-based rating system cease to measure the underlying skill it is intended to quantify? We
                                                  often assume that a highly rated player is more skilled than low-rated players. However, ratings are determined not
                                                  only by game outcomes, which reflect the players’ skills, but also by how players select their opponents. Tactical
                                                  opponent selection can lead to an inflated rating, whereas an oblivious choice can result in an artificial decline. Our
                                                  investigation of in silico competitive games reveals how opponent selection helps players to calibrate their ratings
                                                  and its implications for the relationship between skill and rating. It also unveils that individualized opponent selection
                                                  can weaken the skill–rating relationship, thereby compromising the reliability of ratings as measures of intrinsic skill.


                                                  Introduction                                                            on the game outcome and the opponent’s rating. A victory
                                                                                                                          increases the player’s rating, whereas a defeat decreases it.
                                                  Games have been an integral part of human society since
                                                                                                                          Consequently, a player’s rating is expected to reflect their
                                                  ancient times. Whether pursued for competition, leisure, or
                                                                                                                          playing skill [6]. However, in competitive games, players can
                                                  both, they have long been an engaging human activity. Beyond
                                                                                                                          influence the pool of opponents they face by choosing specific
                                                  entertainment, games serve as a medium for social interaction
                                                                                                                          tournaments or competitions [7, 8]. Such opponent selection
                                                  and cognitive development, fostering cooperation, competition,
                                                                                                                          can serve as a strategy for improving one’s rating, while an
                                                  and strategic thinking. They also provide structured settings
                                                                                                                          inappropriate choice of opponents may have the opposite effect.
                                                  in which interactions between individuals produce observable
                                                                                                                          Despite its potential influence, how opponent selection shapes
                                                  outcomes, typically classified as victory, draw, or defeat [1].
                                                                                                                          the relationship between a player’s skill and rating has received
                                                     Although the outcome of a game between two players is
                                                                                                                          little attention.
                                                  often uncertain, players’ skills play a crucial role [2, 3]. Skills
                                                                                                                              Chess, a strategic game that originated in India [9], is one
                                                  are neither unique nor easily quantifiable, but ratings assigned
                                                                                                                          of the most widely played games worldwide and has captivated
                                                  to players serve as indicators of their skill levels. In high-level
                                                                                                                          individuals from diverse fields, including the arts, sciences, and
                                                  competitive games, specific rating systems, such as Elo or
                                                                                                                          sports [10]. Identifying skill in chess is relatively less difficult.
                                                  Glicko, are commonly adopted to assign numerical ratings to
                                                                                                                          Empirical analyses of chess games show that the accuracy, which
                                                  players [4, 5]. According to the update rules of these rating
                                                                                                                          measures the proximity of a player’s moves to engine-like best
                                                  systems, a player’s rating is revised after each game based

Figure 1 Rating (red squares) of top chess players, (a) Magnus Carlsen and (b) Jeffery Xiong, at different years, as reported by FIDE [17]
in July. The gray dots in the background represent the ratings of the opponents, and the black triangles indicate the average ratings of the
opponents the players faced. Being the highest-rated player, Magnus Carlsen predominantly faced opponents with considerably lower ratings. In
contrast, Jeffery Xiong faced opponents with ratings both higher and lower than his own. More data is available in SI (Fig. S1). (c) Schematic
illustration of the rating evolution of a top-rated player as a function of the number of games.



moves, can be regarded as a measure of playing skill [11, 12].                chess players, a few earlier studies have examined the chess-
Players who play more accurately are also generally known to                  rating systems using theoretical and computational approaches
attain higher ratings [11, 12, 13, 14, 15]. Furthermore, chess                [22, 23, 24, 25, 26, 27, 28]. However, these studies primarily
players selectively choose their opponents by participating in                focus on the convergence of Elo ratings to steady-state values
specific tournaments permitted by FIDE [16]. These aspects                    [24, 25], the predictive power of rating systems [23, 22], and
make chess a suitable setting for investigating how opponent                  rating discrepancies arising from intransitivity [27]. A theoretical
selection influences the relationship between skill and rating.               framework that connects a player’s intrinsic skill to game
    In chess, the Elo rating system is widely used to assign                  outcomes and, in turn, to rating updates, thereby predicting
numerical ratings to players [18, 5]. Extensive historical data on            the evolution of player ratings, remains elusive. Moreover, a
chess ratings, spanning nearly two decades, are publicly available            detailed investigation of the effect of opponent selection on the
through the website of the International Chess Federation                     rating is yet to be carried out.
(FIDE) [17]. These data also reveal that new players enter the                    In this study, we investigate the evolution of Elo ratings in
list with an average rating of about 1400, well above the rating              chess using an agent-based model that explicitly incorporates
floor of 1000 (increased to 1400 in March 2024) [16]. For top                 skill-dependent game outcomes and outcome-dependent rating
players, the rating then increases with participation in games and            updates. We establish a relationship between skill and rating
tends to approach a saturation value, rs . For elite chess players,           under random pairing of players. However, the ratings attained
this saturation rating is around 2700, with the highest rating                under random pairing are an order of magnitude lower than those
ever achieved being 2882 [17]. Typical rating growth of two top-              observed among real-world chess players. We show that strategic
rated chess players and the range of ratings of their opponents               opponent selection plays a crucial role in reproducing real-
are shown in Figure 1(a) and (b). The figures also show that                  world rating distributions. In this strategy, each player selects a
the players play with opponents of similar rating. Figure 1(c)                fraction of the total player pool consisting of opponents with the
depicts a schematic growth of a chess player’s rating with the                closest ratings to boost their own rating. Furthermore, through
number of games.                                                              specific examples, we demonstrate that unregulated opponent
    For the Elo rating system to provide a reliable measure of                selection, in which players are free to choose their opponents,
playing strength in chess, the saturation rating should reflect               can undermine the relationship between skill and rating, allowing
a player’s intrinsic skill and consistently distinguish between               a less-skilled player to attain a higher rating than a more-skilled
players of different skill levels: a player with higher intrinsic skill       player.
should attain a higher saturation rating [5]. However, a recent
analysis of historical chess ratings revealed that incumbent
World Champions were not the highest-rated players in the                     Rating dynamics under random
world for approximately 43% of the time they held the title
[19]. More than five players have occupied the number-one                     pairing
position in the world rankings for over a year without ever                   We consider a population of N players, each characterized
becoming undisputed World Champions [19]. This discrepancy                    by two attributes: playing accuracy (a) and rating (r).
is also evident in the distribution of peak ratings. Of the 19                Let {a1 , a2 , . . . , aN } and {r1 , r2 , . . . , rN } denote the sets of
undisputed World Champions in chess history, 15 have held an                  accuracies and ratings, respectively, of the N players. We
official FIDE rating, and only five of them have crossed the 2800             assume that accuracy (a) represents an intrinsic skill that
rating threshold as of December 2026 [20, 21]. In contrast, 15                remains unchanged throughout a player’s games. For simplicity,
players have achieved a classical FIDE rating above 2800, ten of              the accuracy of each player is drawn independently from a
whom have never been undisputed World Champions [20]. While                   uniform distribution over the interval [0, 1]. In contrast, the
these observations demand the study of Elo rating dynamics of                 rating (r) is used to infer a player’s accuracy from the outcomes
                                                                          2

        (a)


                                                             200 (c)                        a=1                                 200 (d)




                                                                                                        Saturation rating, rs
                                                                                            a=0.75




                                         Average rating, r
                                                             100                                                                100

                                                                                            a=0.5
                                                               0                                                                   0

                                                                                            a=0.25
         (b)                                                 -100                                                               -100

                                                             -200
                                                                                            a=0                                 -200
                                                                    0   100   200    300      400    500                               0    0.25         0.5     0.75   1
                                                                          games per player, g                                                      accuracy, a

               0 Normalized rating 1


Figure 2 Model for rating evolution of chess players with random pairing in games: (a) Games between two players result in an outcome that
depends on the skill of the players. The rating of the two players is updated using the outcome according to the Elo rating scheme. (b) Random
pairing, in which every player can be paired with any other player, corresponds to a complete interaction network. (c) Average rating of players
with different accuracy (averaged over 1000 trajectories). Symbols are Monte Carlo simulation results, and the solid line is from numerical
integration of Eq. 5. (d) Saturation rating increases with the accuracy of the players. Gray background represents the rating of individual players
after reaching saturation, and the solid line is the average saturation rating given in Eq. 8. The spread of the gray dots indicates the standard
deviations of the rating fluctuations.



of the games they play. We initialize the rating of every player                           (pw ), losing (pl ), or drawing (pd ) the game as
to zero, and let it evolve as the player participates in games.
   In each game, two players are selected randomly from the                                                                     pw (a, b) = a(1 − b) ,                      (1a)
population of N players to compete against each other. We refer                                                                 pl (a, b) = (1 − a)b ,                      (1b)
to this selection procedure as random pairing. See Fig. 2(b) for
the interaction network between the players. We assume that                                                                     pd (a, b) = ab + (1 − a)(1 − b) .           (1c)
the outcome of a game is determined by the skills of the two
players selected, while their post-match ratings are determined                             Alice wins with probability pw = a(1 − b), corresponding to the
by the game outcome and their respective pre-match ratings, see                            case in which she makes the best moves while Bob does not.
Fig. 2(a). We next describe how we determine game outcomes                                 Conversely, Alice loses with probability pl = (1 − a)b, when she
from player accuracies and subsequently update their ratings.                              fails to make the best moves while Bob does. A draw occurs
   Outcome determination: We assume that game outcomes are                                 when both players either make the best moves or fail to do so,
probabilistic, with the outcome probabilities determined by the                            giving pd = ab + (1 − a)(1 − b). These probabilities satisfy
accuracies of the two players. To formulate these probabilities,                           pw + pl + pd = 1, and the outcome of each game is sampled
we treat playing accuracy, which is the probability of making                              accordingly.
an optimal move during a game in our model, as a skill.                                        We denote the outcome of a game from Alice’s perspective
Thus, a player with the highest accuracy (1) makes optimal                                 by SA , which takes the value 1 if Alice wins (Bob loses), 0.5 if
moves throughout the game, whereas a player with the lowest                                the game ends in a draw, and 0 if Alice loses (Bob wins). The
accuracy (0) consistently deviates from optimal play. A player                             outcome of a game is probabilistic and is characterized by the
with an intermediate accuracy of 0.5, for instance, has an                                 following distribution:
equal probability of making an optimal or non-optimal move                                                   ⎧
throughout the game. This probabilistic interpretation provides a                                            ⎨0 ,
                                                                                                             ⎪                               with probability pl ,
convenient representation of player skill and allows us to express                                       SA = 0.5 ,                          with probability pd ,           (2)
                                                                                                             ⎪
the probabilities of winning, losing, and drawing as functions of                                             1,                             with probability pw .
                                                                                                             ⎩
the respective accuracies of the two opponents.
   Empirical observations suggest that games between highly                                   Rating update: Once a game completes, we update the
accurate players often end in draws [29, 30], whereas games                                ratings of both players based on their relative ratings and the
between players with substantially different accuracies tend to                            outcome of the game according to the Elo rating system [18].
favour the more accurate player [12]. Our model for determining                            The updated rating of Alice is given by
game outcomes is designed to qualitatively capture these
                                                                                                                new
features.                                                                                                      rA   = rA + K[SA − fA (rA , rB )] ,                           (3)
   We now formulate the outcome probabilities in terms of the
playing accuracies of the two players. Consider a game between                             where K is the growth coefficient and fA (rA , rB ) is the
Alice and Bob, with playing accuracies a and b, and ratings rA                             expectation function. Bob’s rating changes by the same
                                                                                                                                            new    new
and rB , respectively. We define the probabilities of Alice winning                        magnitude but with the opposite sign, such that rA   + rB   =
                                                                                           rA + rB . Consequently, the sum of the ratings of all players
                                                                                           remains constant throughout the evolution. Since all players
                                                                                      3

start with zero ratings, this reflects the zero-sum nature of the                                            f A (r A , r B )
rating update rule [31].                                                            stronger opponent                           weaker opponent
   The expectation function in Eq. 3, which is central to the                            (rA < rB)                                  (rA > rB)
Elo rating scheme [18], is defined as                                                                    1.0

                                                                                                                         win
                                         1                                                      win
                fA (rA , rB ) =              rA −rB ,        (4)
                                  1 + 10−      σ
                                                                                                         0.5         draw        lose
where σ is a scaling constant. The expectation function can be                               draw
interpreted as the expected score of Alice in a game against
Bob [18, 32]. It takes values between 0 and 1, depending on                                           lose
                                                                                                              0
the relative ratings of the two players. When Alice has a much
                                                                                                 Rating difference, rA - rB
higher rating than Bob, the expectation function is close to 1,
indicating that Alice is expected to win (SA = 1). Conversely,          Figure 3 Rating gain in a game depends on the relative rating of
when Alice has a lower rating than Bob, it is close to 0,               two players: After a game with Bob, the rating change of Alice is
indicating that Alice is expected to lose (SA = 0). In the              proportional to SA − fA (rA , rB ), and the change depends on the
rating update Eq. 3, the difference in the outcome (SA ) and the        relative ratings of the players, see Eq. 3. Even a draw can result in
                                                                        a rating loss to Alice when Bob is lower-rated (i.e., weaker), while
expectation function fA (rA , rB ) together determine the change
                                                                        a defeat can lead to a substantially larger loss. The corresponding
in the rating. Therefore, Alice’s rating increases when SA = 1
                                                                        changes are illustrated as arrows for the different game outcomes.
and decreases when SA = 0 (loss), irrespective of Bob’s rating.
   In classical chess, the scaling constant is fixed at σ = 400,
whereas the growth coefficient K takes one of three values: 10,
20, or 40, depending on the player’s rating, age, and experience.       compute the rating evolution for players of different accuracies;
A larger value of K results in faster rating adjustments and,           see Fig. 2(c) for the results. The rating grows with the number
consequently, faster convergence towards the saturation rating.         of games for a skilled player (a > 0.5), and it decreases for
Particularly, K = 40 for new players until 30 games and for             a poorly skilled (a < 0.5) player. In either case, the rating
under-18 players below 2300; K = 20 below 2400; K = 10                  saturates beyond a certain number of games, see Fig. 2(c). The
once 2400 is reached. In this study, we use σ = 400 and K = 10                                                                   ∂r
                                                                        saturation rating can be computed explicitly by setting ∂g  =0
throughout our analysis.                                                in Eq. 5. Thus obtained saturation rating is,
   We now outline the main results. Under random pairing,
each player participates in an average fraction of 2/N of the
                                                                                                 [︄ (︄       2a+1
                                                                                                                  )︄    ]︄
total games. The evolution of a player’s rating is stochastic                                σ          1−e 2
due to random pairings with players of varying accuracy and                           rs =         ln   2a+1         −1                           (8)
                                                                                           ln 10       e 2 −2 − 1
the probabilistic outcomes of games. By averaging over these
variations, we compute the evolution of the average rating r of
a player with accuracy a, as a function of the number of games          The saturation rating is proportional to the scaling constant
per player g, defined as the total number of games played divided       σ but is independent of the growth coefficient K. It increases
by the number of players. Because two players are involved in a         monotonically with accuracy, as shown in Fig. 2(d). It is positive
game, the average number of games played by each player, on             for a > 0.5, zero for a = 0.5 and negative for a < 0.5. Thus, a
average, is 2g. When the number of players is large (N → ∞),            higher saturation rating corresponds to greater accuracy.
the evolution of the average rating is given by                             Interestingly, our analysis reveals that the saturation rating of
                                                                        a player with 100% accuracy is approximately 210 (see Fig. 2(c)
                   dr
                      ≈ 2K [ S(a) − f (r) ] ,                (5)        and (d)). This value is substantially lower than the ratings of
                   dg
                                                                        top-rated classical chess players, which typically approach 2800
See the Appendix for the detailed derivation. The average               (see Fig. 1). The rating evolution described by Eq. 5 suggests
outcome of a game for a player with accuracy a against the              that neither the number of players nor the growth coefficient
rest of the players S(a) is given by                                    can account for the discrepancy. Although the initial ratings
                                                                        could account for it to some extent, particularly because new
                                    2a + 1                              players enter the FIDE list with an average initial rating of
                        S(a) =             .                 (6)
                                      4                                 around 1400, assigning a nonzero initial rating of 1400 merely
                                                                        shifts all players’ ratings by the same amount (see SI, Fig. S2),
Similarly, an approximate expectation function of the player with       without bringing the maximum rating close to that of top-rated
rating r, averaged over all the opponents, is given by                  real-world players. Similarly, considering different non-uniform
                               (︄                       )︄              accuracy distributions over the same range, [0, 1], raises the
                      1              e h(g) + 10−r/σ                    rating of the player with a = 1 only when the mean accuracy
            f (r) =       ln                                 (7)
                    2h(g)           e−h(g) + 10−r/σ                     is extremely small, which gives unrealistic draw probabilities,
                                                                        see SI, Section S2.2 and Fig. S3. Therefore, to address this
where h(g) = 1 − 10−Kg/2σ .                                             discrepancy, we next introduce strategic opponent selection as
   We could not determine the mathematical form for the rating          a mechanism that allows the high ratings of top chess players
as a function of g. Therefore, we integrate Eq. 5 numerically and       without giving unrealistic draw probabilities.
                                                                    4

       (a)                                                  1500                                                                   1500
                                                                    (b)                           a=1                                          (c)
                                                                                                  a=0.75




                                                                                                           Saturation rating, rs
                                                            1000                                                                   1000




                                        Average rating, r
                                                             500                                                                    500
                                                                                                  a=0.5
                                                               0                                                                      0

                                                             -500                                                                   -500
                                                                                                  a=0.25
                                                            -1000                                                                  -1000
                                                                                                  a=0
                                                            -1500                                                                  -1500
                                                                    0       1       2         3        4                                   0         0.25       0.5       0.75   1
          0    Normalized rating    1                                     games per player, g (×105)                                                        accuracy, a

Figure 4 Schematics and results for strategic pairing: (a) Schematic illustration of strategic pairing among players. Each node represents a
player, the edges represent mutually accepted games between pairs of players, and the node colors indicate the current ratings of the players,
normalized by the highest rating. (b) Evolution of the average rating of strategic players with different accuracies. (c) Saturation rating of
strategic players as a function of accuracy a. The gray cloud represents saturation ratings obtained from individual simulations, while the orange
squares represent averages over bins of width 0.04. In these simulations, each player chooses to play against only the 3% of players with the
closest ratings. The total number of players is 1000. The results in (b) are averaged over 1000 independent simulation runs.



Rating dynamics under strategic                                                                   As a consistency check, we first consider sufficiently
                                                                                              large values of x, for which the opponent-selection window
pairing                                                                                       encompasses nearly the entire rating range of the population. In
So far, our model assumes random pairing of players; in                                       this limit, our simulations reproduce the results of the random-
practice, opponents are often selected by tournament organizers                               pairing model. We then progressively decrease x to investigate
or by the players themselves based on their ratings [16,                                      the effects of strategic pairing. As x decreases, the saturation
33, 8]. Consequently, top-rated players generally compete                                     ratings of highly skilled players increase, owing to reduced rating
against opponents with similar ratings. Such pairings can                                     losses from draws and defeats against lower-rated opponents
serve the interests of both tournament organizers and players.                                (see SI, Fig. S4 for the dependence of saturation rating on x).
While organizers may favor matchups between highly rated                                      Figures 4(b) and (c) show the rating evolution and saturation
players to attract spectators, players may prefer opponents                                   ratings, respectively, of players with different accuracies, and
with similar ratings to avoid substantial rating losses from                                  opponents are selected from the 3% of players with the closest
unexpected defeats against lower-rated opponents. Specifically,                               ratings. As in random pairing, the rating under strategic pairing
when playing against a weaker opponent, even a draw can result                                increases with the number of games for a > 0.5, whereas
in a rating reduction, while a loss can lead to a substantial                                 it decreases for a < 0.5, eventually reaching saturation, see
rating penalty, as shown in Fig. 3. Thus, choosing opponents                                  Figure 4 (b). The saturation rating, rs , increases with accuracy,
with similar ratings can help players minimize potential rating                               ranging from approximately −1500 for the least accurate player
losses. Conversely, playing against stronger opponents can offer                              (a = 0) to approximately 1500 for the most accurate player
opportunities for rating gains: a loss results in only a modest                               (a = 1), as shown in Fig. 4(b) and (c). Thus, under strategic
rating reduction, a draw can increase the rating, and a win can                               pairing, higher playing accuracy translates into a higher rating.
yield a substantial rating gain (Fig. 3).                                                     Importantly, when the average initial rating of approximately
    To study the effect of pairing between players of similar                                 1400 is taken into account, the saturation rating of the most
ratings, we modify the random-pairing assumption introduced                                   accurate player would become comparable to those of top-rated
earlier and assume that each player plays only with the x% of                                 chess players. Further tuning of x can increase the saturation
other players whose ratings are closest to their own. We refer to                             rating even more.
this as the strategic pairing model.                                                              We note from Fig. 4(b) that a typical player in the strategic
    To implement the strategic pairing, we construct an ordered                               pairing model requires O(105 ) games to reach saturation,
list of players based on their current ratings. We then select a                              substantially more than the O(103 ) games played by a real-
player at random and choose an opponent randomly from the                                     world chess player. This discrepancy possibly stems from our
x% of players with ratings closest to the player. However, the                                assumption that all players start with an initial rating of zero.
pairing is accepted only if the player also belongs to the x%                                 In real-world chess, new players compete against established
of players with ratings closest to the opponent. Otherwise, the                               players whose ratings have already evolved. As illustrated in
opponent is replaced by another candidate, and the selection                                  Fig. S5, in the model a newcomer playing exclusively against
process is repeated. Thus, a game takes place only when the                                   already-saturated players reaches saturation much faster, in
two players mutually satisfy the nearest-rated-player criterion.                              O(103 ) games, which is comparable to the real-world scenario.
Figure 4(a) illustrates how strategic pairing restricts each player                           Furthermore, FIDE employs higher rating growth coefficients
to a subset of the population as potential opponents. Using this                              (K) than those considered here for players under 18 and for
scheme, we perform computer simulations to investigate the                                    new players during their first 30 games, potentially accelerating
evolution of player ratings.                                                                  their initial rating growth and convergence to saturation. A more
                                                                                              systematic investigation of these effects, which could provide a

                                                                                          5

       (a)
                                                              250 (b)                                        250 (c)

                                                              200                                            200




                                          Average rating, r
                                                              150                                            150

                                                              100                                            100
                                                                              Strategy: nearest 0.1%                          Strategy: nearest 0.1%
                                                               50             a = 0.98 without strategy       50                a = 1 without strategy
                Local pairing                                                 a = 0.98 with strategy                            a = 0.98 with strategy
                                                                0                                              0
                                                                    0   500      1000       1500     2000          0    500     1000      1500      2000
       (d)                                                    250 (e)                                        250 (f)

                                          Average rating, r   200                                            200

                                                              150                                            150

                                                              100                                            100
                                                                                Strategy: top 0.1%                              Strategy: top 0.1%
                                                               50             a = 0.98 without strategy       50                a = 1 without strategy
                                                                              a = 0.98 with strategy                            a = 0.98 with strategy
                 Elite pairing
                                                                0                                              0
                                                                    0   250      500         750     1000          0    250      500       750      1000
          0    Normalized rating    1                                   games per player, g                             games per player, g

Figure 5 Schematics and results for Local and Elite pairing: (a) and (d) are schematic illustrations of a single player following Local Pairing and
Elite Pairing, respectively. Each node represents a player, and each edge represents a mutually accepted game between two players. The node
colors indicate the current ratings of the players, normalized by the highest rating. The magenta nodes and edges highlight the strategic player
and their games, respectively. (b) The saturation rating of a strategic player with accuracy 0.98 following Local Pairing is higher than that of
a player with the same accuracy who selects opponents randomly. (c) The saturation rating of a strategic player with accuracy 0.98 following
Local Pairing is higher than that of a player with accuracy 1 who selects opponents randomly. The results in (e) and (f) are analogous to those
in (b) and (c), respectively, but for Elite Pairing.



more realistic description of rating evolution in real-world chess,                         strategic player chooses x% of the total players closest to their
is beyond the scope of the present study.                                                   own rating as the opponents; (b) Elite pairing, in which the
                                                                                            strategic player chooses the top-most rated x% of the total
                                                                                            players as opponents. The difference between Local Pairing
Ramifications of personalized                                                               and Elite Pairing is illustrated schematically in Figs. 5(a) and
                                                                                            (d), respectively. Both represent cases of unregulated strategic
strategic pairing                                                                           pairing, in which one player is free to choose their opponents,
Although the saturation rating obtained from the strategic                                  while the remaining players do not employ any specific pairing
pairing is comparable to the ratings observed in real-world chess                           strategy. With these settings, we carry out computer simulations
competitions, the assumption that every player plays only with                              and study the rating evolution of players.
the x% of other players having ratings closest to their own is                                  We find that a strategic player with certain accuracy a,
highly idealized. Real-world chess players have a choice not to                             following either the Local or Elite Pairing strategy, achieves a
play certain tournaments; the number of opponents and hence                                 higher saturation rating than a player with the same accuracy
x is not necessarily the same for all players. Here we discuss how                          who selects opponents randomly, as shown in Fig. 5(b) and (e).
such individualized or unregulated strategic pairing can influence                          More strikingly, the strategic player with a lower accuracy also
the accuracy-rating relationship.                                                           attains a higher saturation rating than a player with perfect
    Because the rating gains depend crucially on the choice of                              accuracy (a = 1) who selects opponents randomly, as shown in
x, when individualized, the strategic pairing may lead to non-                              Fig. 5(c) and (f). Furthermore, the saturation rating under Elite
uniform rating gains across the population. In particular, a                                Pairing is higher than that under Local Pairing, indicating that
relatively low-skilled player may choose a smaller value of x,                              selecting higher-rated opponents can yield larger rating gains
thereby attaining higher gains and a higher saturation rating.                              and, consequently, a higher saturation rating.
Conversely, a highly skilled player may choose a larger value of x,                             These examples demonstrate that unregulated strategic
resulting in lower gains and a comparatively modest saturation                              opponent selection can undermine the reliability of ratings
rating. In this way, unregulated strategic pairing can undermine                            as measures of intrinsic skill. Rather than reflecting skill
the ability of ratings to reliably distinguish players of different                         alone, ratings can be strongly influenced by the strategies
intrinsic skills. We demonstrate this using specific cases here.                            players adopt to enhance them. This highlights the need for
    Let us consider a specialized situation in which, except                                regulating opponent selection to ensure that ratings remain
for one strategic player, the rest of the players participate in                            reliable indicators of player skill.
random pairing. The strategic player can participate in two
types of opponent selection: (a) Local pairing, in which the
                                                                                        6

Discussion and Conclusions                                                Acknowledgements
Establishing a strong relationship between skill and rating in            The authors acknowledge the use of ChatGPT (GPT-6,
competitive games is essential for identifying the most skilled           OpenAI) for assistance with language editing and improving
players and making reliable predictions of match outcomes.                the readability of the manuscript. Claude (Anthropic; Claude
In this context, under what circumstances the performance-                Opus 5.5) was used to help write FIDE rating data scraping and
based rating system ceases to measure the underlying skill                processing code (Figs. 1 and S1). It also helped optimize and
plays an important role. Opponent selection, in which players             modify the simulation codes (verified to reproduce the same
strategically choose whom to compete against, can influence               results as the originals) and prepare plotting code. All data
this relationship and potentially compromise the identification           plots are made directly from the simulation outputs or FIDE
of the better-skilled players. Motivated by these considerations,         records. The authors take full responsibility for the content of
we investigated how opponent selection influences player ratings          the manuscript.
in chess.
    By treating accuracy as a skill of chess players, we developed
a model that incorporates skill-dependent game outcomes and               Author contributions statement
the Elo method for rating updates. We showed that, under                  DB and SS conceptualized the problem, performed the analysis,
random pairing of players, the rating of a player increases               and wrote the manuscript. SC contributed to the analysis during
monotonically with a player’s accuracy. However, even the most            the initial stage of the work. VB assisted in conceptualizing the
skilled player attains a saturation rating that is an order of            problem.
magnitude lower than the ratings of top-level real-world chess
players. By introducing a strategic pairing in which players
compete against opponents with similar ratings, we are able               References
to reproduce real-world chess ratings. Recognizing that players
                                                                          1. R. D. Luce and H. Raiffa. Games and decisions. SIAM
have freedom in choosing their opponents, we further investigate
                                                                              Review, 1(2):178–179, 1959.
the effects of individualized strategic pairing under different
                                                                          2. Phil Scarf, Akshay Khare, and Naif Alotaibi. On skill and
circumstances. We find that a player can attain a higher
                                                                              chance in sport. IMA Journal of Management Mathematics,
saturation rating simply by strategically selecting opponents,
                                                                              33(1):53–73, 01 2022.
without any improvement in intrinsic skill. Remarkably, we show
                                                                          3. Maximilian Jerdee and M. E. J. Newman. Luck, skill,
through idealized cases that a player with lower accuracy can
                                                                              and depth of competition in games and social hierarchies.
achieve a higher rating than a more accurate player who follows
                                                                              Science Advances, 10(45):eadn2654, 2024.
random pairing. These findings highlight how opponent selection
                                                                          4. Amy N. Langville and Carl D. Meyer. Who’s #1?: The
can influence ratings and underscore the need for appropriate
                                                                              Science of Rating and Ranking. Princeton University Press,
regulations governing players’ choice of opponents. Overall,
                                                                              2012.
our study highlights the important role of opponent selection
                                                                          5. Mark E. Glickman and Albyn C. Jones. Models and rating
in shaping rating evolution and demonstrates that competitive
                                                                              systems for head-to-head competition. Annual Review of
ratings reflect not only player skill but also the structure of
                                                                              Statistics and Its Application, 12(Volume 12, 2025):259–
competition.
                                                                              282, 2025.
    Opponent selection is not unique to chess; competitors in
                                                                          6. Sandeep Chowdhary, Iacopo Iacopini, and Federico
other sports, such as boxing [34] and tennis [8], also exercise
                                                                              Battiston.     Quantifying human performance in chess.
choice in selecting their opponents. However, quantifying player
                                                                              Scientific Reports, 13(1):2113, 2023.
skill in a manner suitable for predictive modelling can be
                                                                          7. Julien Guyon. “choose your opponent”: A new knockout
challenging in these sports. In chess, playing accuracy provides a
                                                                              design for hybrid tournaments. Journal of Sports Analytics,
convenient measure of skill, which we interpret probabilistically
                                                                              8(1):9–29, 2022.
as the likelihood of playing an optimal game. This simplified
                                                                          8. Nicholas G. Hall and Zhixin Liu. Opponent choice in
representation of skill makes it possible to investigate the effect
                                                                              tournaments: winning and shirking. Journal of Quantitative
of strategic opponent selection on rating evolution.
                                                                              Analysis in Sports, 20(2):67–86, 2024.
    In real games, a player’s intrinsic skill is not known
                                                                          9. Harold James Ruthven Murray.           A History of Chess.
beforehand and may evolve with experience. Our model assumes
                                                                              Clarendon Press, Oxford, 1913.
fixed accuracy and does not account for skill improvement over
                                                                          10. Gary Alan Fine. Players and Pawns: How Chess Builds
time, providing an interesting direction for future work. Another
                                                                              Community and Culture. University of Chicago Press,
possibility is to investigate matchmaking systems that combine
                                                                              Chicago, IL, 2015.
random and strategic pairing, allowing players to initially face a
                                                                          11. Merim Bilalić, Mario Graf, and Nemanja Vaci. Computers
wider range of opponents to establish their ratings, followed by
                                                                              and chess masters: The role of AI in transforming elite
predominantly local pairing to ensure more competitive matches.
                                                                              human performance.         British Journal of Psychology,
We hope this study stimulates further research into these and
                                                                              117(2):585–609, 2026.
related questions concerning the interplay between player skill,
                                                                          12. Andrés Chacoma and Orlando V. Billoni.          Emergent
opponent selection, and rating evolution.
                                                                              complexity in the decision-making process of chess players.
                                                                              Scientific Reports, 15:23234, 2025.
                                                                          13. Angel Blanch and Albert Martı́nez. Age and skill in chess:
                                                                              Accuracy and speed-accuracy performance in reasoning and
                                                                      7

    knowledge. Applied Cognitive Psychology, 37(3):569–577,                  Journal of Economic Psychology, 75:102099, 2019.
    2023.                                                                    Applications of sports data to study decision making.
14. Kenneth W. Regan, Bartlomiej Macieja, and Guy McC.                   34. Zafer Akin, Murat Issabayev, and Islam Rizvanoghlu.
    Haworth.          Understanding distributions of chess                   Incentives and strategic behavior of professional boxers.
    performances. In H. Jaap van den Herik and Aske Plaat,                   Journal of Sports Economics, 24(1):28–49, 2023.
    editors, Advances in Computer Games, pages 230–243,
    Berlin, Heidelberg, 2012. Springer Berlin Heidelberg.
15. Akash Adhikari, Stanislav Anatolyev, and Dmitry Dagaev.              Appendix A: Derivation of rating
    Do mistakes provoke new mistakes? evidence from chess.
    IEEE Transactions on Games, 16(2):483–488, 2024.
                                                                         evolution under random pairing
16. FIDE. FIDE Handbook. Accessed November 2026.                         Here we explain how to compute the average outcome S(a)
17. International Chess Federation (FIDE). FIDE world top                and the average expectation function f (r) given in Eq. 6 and
    chess players – standard top players (open). https://                Eq. 7, respectively. To that end, consider the set of accuracies
    ratings.fide.com/top_lists.phtml?list=open, 2026.                    {a1 , a2 , . . . , aN } and ratings {r1 , r2 , . . . , rN } of N players. Let
    Accessed: November 26, 2026.                                         the Nth player in the list be a test player having rating r = rN
18. Arpad E. Elo. The Rating of Chessplayers, Past and Present.          and accuracy a = aN . We now compute S(a) and f (r) for the
    Arco Pub., New York, 1978.                                           test player.
19. Nathaniel Green. How often is the world champion the best               Computation of the average outcome,
    player? Chess.com, 2022.
                                                                                                                 N −1
20. International Chess Federation (FIDE). FIDE Ratings and                                               1  ∑︂
                                                                                             S(a) =             SA (a, ai ),
    Statistics. https://fide.com. Accessed: 2026-11-14.                                                 N −1
                                                                                                                  i=1
21. Wojciech Bartelski. OlimpBase: History of Elo ratings 1971–
    2001. Archive of historical FIDE rating lists. Accessed 22           involves two kinds of averaging: (i) averaging over several games
    December 2026.                                                       between the test player and the ith player (opponent) having
22. Baback Vaziri, Shaunak Dabadghao, Yuehwern Yih, and                  accuracy ai , that is SA , and (ii) the average over N − 1
    Thomas L. Morin. Properties of sports ranking methods.               opponents. Using Eq 2 and Eq. 1, the average outcome of
    Journal of the Operational Research Society, 69(5):776–787,          games played by the test player against the ith player (opponent)
    2018.                                                                having accuracy ai , is
23. Daniel Barrow, Ian Drayer, Peter Elliott, Garren Gaut, and
    Braxton Osting. Ranking rankings: an empirical comparison                                                        1
                                                                                             SA = pw (a, ai ) +        pd (a, ai ) ,              (9)
    of the predictive power of sports ranking methods. Journal                                                       2
    of Quantitative Analysis in Sports, 9(2):187–202, 2013.              where pw (a, ai ) and pd (a, ai ) are probabilities for the test player
24. Bertram Düring, Marco Torregrossa, and Marie-Therese                to win and draw against the ith player, respectively. Now, the
    Wolfram.        Boltzmann and fokker–planck equations                average over different opponents gives the average outcome
    modelling the elo rating system with learning effects. Journal
    of Nonlinear Science, 29(3):1095–1128, 2019.                                                   N −1 [︃                          ]︃
                                                                                                1  ∑︂                   1
25. Pierre-Emmanuel Jabin and Stéphane Junca. A continuous                         S(a) =                 pw (a, ai ) + pd (a, ai )            (10)
                                                                                              N −1                      2
    model for ratings. SIAM Journal on Applied Mathematics,                                             i=1

    75(2):420–442, 2015.
                                                                         Substituting the expressions for pw and pd from Eq. 1, and
26. David Aldous. Elo ratings and the sports model: A neglected                           ∑︁ −1
                                                                         noting that N 1−1 N           1
                                                                                             i=1 ai = 2 in the large N limit, we get the
    topic in applied probability? Statistical Science, 32(4):616
                                                                         average outcome given in Eq. 6. Let us now look at the average
    – 629, 2017.
                                                                         of the expectation function over all N − 1 opponents:
27. Adam H. Hamilton, Anna Kalenkova, and Matthew
    Roughan. The impact of intransitivity on the elo rating                                                       N −1
    system. PLOS ONE, 20(12):1–25, 12 2025.                                                               1  ∑︂
                                                                                              f (r) =           fA (r, ri )                     (11)
28. Roberto Cortez and Hagop Tossounian. Convergence and                                                N −1
                                                                                                                   i=1
    stationary distribution of elo rating systems. The Annals of
    Applied Probability, 36(4):3395 – 3418, 2026.                        Once again, this too involves two kinds of averages: (i) averaging
29. Mark E. Glickman. Rating competitors in games with                   over several games between the test player and the ith player,
    strength-dependent tie probabilities.       Journal of Data          that is fA (r, ri ), and (ii) the average over N − 1 opponents.
    Science, 24(4):646–665, 2026.                                           First-order approximation: The expectation function [Eq. 4]
30. Qiyu Zhou. Has the number of draws in chess increased?               is nonlinear, and computing the average expectation function
    ChessBase, March 2018. Accessed: 2026-11-27.                         in Eq. 11 is intractable without linearizing it. Therefore, we
31. John von Neumann and Oskar Morgenstern. Theory of                    approximate the expectation function as follows
    Games and Economic Behavior. Princeton University Press,
                                                                                                              1             ln 10
    Princeton, NJ, 1944.                                                                     fA (r, ri ) ≈      + (r − ri )       .             (12)
                                                                                                              2              4σ
32. Jordi Prats Rodrı́guez. Chess cheats in check? Significance,
    20(1):4–5, 02 2023.                                                  We would like to substitute this form into Eq. 11 and carry out
33. Uri Zak, Judith Avrahami, and Yaakov Kareev.              The        the summation. The sum of ratings of all the players must add
                                                                                                     ∑︁N −1
    lions–foxes dilemma: The case of chess tournaments.                  up to zero, and therefore,     i    ri = −r is finite. For this
                                                                     8

                                    a=1
      Average rating, r   200

                          150

                          100
                                                                           Eq. 5
                           50                                              Eq. 15
                                                                           simulation
                            0
                                0         100         200          300       400        500
                                              games per player, g

Figure 6 Comparison of first-order approximation results in Eq. 15
(dashed line) and Eq. 5 (solid line) with the simulation results
(symbol). Eq. 5 matches better than the first-order approximation.


                                   ∑︁ −1
reason, in the large N limit, N 1−1 N i     ri is negligible. Using
these arguments in Eq. 11, we arrive at a first-order approximate
form for the average of the expectation function

                                                      1    ln 10
                                            f (r) ≈     +r                                    (13)
                                                      2     4σ

Substituting Eqs. 13 and Eq. 6 in Eq. 5, we obtain,
                                                (︃                )︃
                                    dr   K                 ln 10
                                       ≈          2a − 1 −       r .                          (14)
                                    dg   2                   σ

Setting the initial rating of players to zero, we find the rating
evolution of players,

                                     2a − 1
     r(a, g) = σ                            h(g) ,          h(g) = 1 − 10−αg ,                (15)
                                      ln 10

where α = K/2σ characterizes how fast the rating reaches
saturation, r(a, g → ∞) = σ 2a−1
                               ln 10 .
   Equation 15 qualitatively captures the growth of the
ratings but does not match the simulation results due to the
approximations made in the expectation function in Eq. 12, see
Fig. 6.
   Improved approximation: The relationship derived between
rating and accuracy of a player in Eq. 15 can be used to improve
the relationship. To this end, in Eq. 11, we rewrite the rating
of the opponent ri in terms of the accuracy of the opponent ai
using Eq. 15. Then the averaging is carried out over all possible
values of accuracies. Thus,

                                     N −1                   ∫︂ 1
                             1
                                                                   fA [r, r′ (a′ , g)]da′ ,
                                ∑︂
  f (r) =                          fA (r, ri ) ≈                                              (16)
                           N −1                              0
                                      i=1


where r′ (a′ , g) is the rating of the opponent with accuracy a′ .
Substituting the form of r′ (a′ , g) provided in Eq 15 in the explicit
form of the expectation function fA [r, r′ (a′ , g)] and integrating
it with respect to a′ , we obtain Eq 7. Figure 6 demonstrates
how the first-order approximation in Eq. 15 and Eq. 5 compares
with the simulations.




                                                                                                     9
