<!-- source: library/preprints/arXiv/2026/2026 - A general Bayesian two-stage rating system for inferring teams and individuals from paired comparisons - Hua et al.pdf -->
<!-- item: https://arxiv.org/abs/2612.04891 -->
<!-- authors: Robert Hsuan-Fu Hua, Ruby Chiu-Hsing Weng -->
<!-- machine conversion from the stored PDF via pdftotext, 2026-12-04; equations, tables and figures are NOT preserved - consult the PDF for those -->

# A general Bayesian two-stage rating system for inferring teams and individuals from paired comparisons

                                                     A general Bayesian two-stage rating system for
                                                      inferring teams and individuals from paired
                                                                      comparisons
                                                             Robert Hsuan-Fu Huaa , Ruby Chiu-Hsing Wengb,∗
arXiv:2612.04891v1 [stat.AP] 3 Dec 2026




                                                a
                                                    Department of Statistics, Florida State University, FL 32304, Tallahassee, USA
                                                b
                                                    Department of Statistics, National Chengchi University, 11605, Taipei, Taiwan




                                          Abstract
                                          Learning how to rank has been the area of a renewed interest in the machine
                                          learning community. For ranking from paired comparisons, two popular rat-
                                          ing systems are Elo and Glicko. These two systems and their variants have
                                          been successfully used by a variety of leagues organized around two-player
                                          games, and Elo is particular beloved because of its elegancy and interpretabil-
                                          ity. Therefore, though rating systems such as TrueSkill and TrueSkill2 have
                                          been proposed for multiple teams/players games, the problem of extending
                                          Elo to such scenarios remains of interest. In this paper, we propose a gen-
                                          eral Bayesian two-stage rating framework, where the first stage estimates
                                          team skills by employing a rating method such as Elo, Glicko, TrueSkill,
                                          and many others, and the second stage estimates individual skills through a
                                          simple team-individual relationship. Online games and sports data are used
                                          to illustrate the estimation and prediction of the proposed method. We find
                                          that, when team sizes are uneven, a common practice that defines the team
                                          skill as the sum of its members’ strengths may be over-confident in predic-
                                          tions. For doubles sports data, we demonstrate that the proposed method
                                          substantially improves the prediction over the traditional methods.
                                          Keywords: Elo, Glicko, McNemar test, ranking, Trueskill


                                            ∗
                                             Corresponding author
                                             Email addresses: hh24c@fsu.edu (Robert Hsuan-Fu Hua), chweng@nccu.edu.tw
                                          (Ruby Chiu-Hsing Weng )
1. Introduction
    In the 1950s, Arpad Elo developed the Elo system (Elo, 1978) for rating
tournament chess players. It is a probabilistic scheme that updates a player
strength θ by
                            θ̂′ = θ̂ + K(s − p̂),                        (1)
where K is some constant, s = 1 if the player wins, 0.5 if a tie occurs, and 0
otherwise, and p̂ is the approximate probability that the player defeats its op-
ponent. The idea behind the Elo system is to adjust a player’s skill according
to the difference between the actual outcome (s) and the expected outcome p̂.
His system was intended as an improvement over a non-probabilistic method
in use by the US Chess Federation (USCF), and afterwards this system and
variants thereof have also been used successfully by the World Chess Fed-
eration (FIDE) and a variety of games and sports; see Stefani (2011) for a
review of sport rating systems. The Elo update rule (1) has been extended
in various ways. Glickman (1999) proposed the first Bayesian rating system,
Glicko, which improves over Elo by incorporating the variability in parameter
estimates to account for the uncertainty in the player’s skill. For sport games,
many extended Elo by utilizing score differentials, or margins of victory; see
Kovalchik (2020), Ingram (2021), among others.
    For rating of individuals from games with multiple teams and players,
the TrueSkill system by Herbrich et al. (2006) and the algorithms in Weng
and Lin (2011) have been adapted by many commercially successful games;
moreover, an advanced version Trueskill2 by Minka et al. (2018), which incor-
porates additional covariate information, is shown to perform much better.
As Elo is beloved in the two-player games, the problem of extending Elo from
singles games to doubles games is of great interest to many researchers and
practitioners. A simple and direct way to answer this question is to treat
each team as an entity and proceed to apply the equation (1) or the equations
(3a) and (3b) below. This approach, hereafter referred to as the traditional
approach, in commonly used. For instance, Glickman et al. (2018) employed
the traditional Elo and Glicko to rank beach volleyball teams, and found that
these probabilistic schemes improved over the point accumulation system in
use by Fédération Internationale de Volleyball (FIVB) in predicting match
outcomes. So, they proposed to use probabilistic rating systems for beach
volleyball games. The greater predictability of the systems, however, is not
without its limitations. One concern is its lack of individual ratings. Unlike
the point accumulation system that computes the FIVB points of players, Elo

                                       2
and Glicko provide ranks only for teams. Another concern is that it treats
each team as entirely different from the other teams regardless of whether
they share a player or not. For an illustrative example, in the beach volleyball
matches from 2007-2015, the team Barbora Hermannova/Marketa Slukova
has played against Giulia Toti/Laura Giombini exactly once in 2015, but
neither team has appeared before. So, when these two teams played against
each other in 2015, the traditional approach treated them as two entirely new
teams and assigned a win probability of 0.5 to each of the two teams. Yet
all these four players have played several matches from 2007-2014, but such
information is ignored completely by the traditional approach. The same
problem happens in tennis doubles, especially for mixed doubles, where most
partnerships are temporary. For instance, Serena Williams and Andy Mur-
ray teamed up just in Wimbledon in 2019 and made the third round. The
fact that both of them are top tennis players is completely overlooked. One
attempt for resolving these concerns might be to consider a team’s ability
as the sum or average of its members, and incorporate this into the proba-
bilistic rating systems. Some ad hoc extensions of Elo for doubles games by
averaging players’ skills can be found on the Internet by practitioners.
    Actually, the idea of averaging or summing-up members’ skills has been
proposed in the literature. Huang et al. (2004, 2006) proposed algorithms to
sum up members’ skills and infer individual skills from group comparisons,
with applications to classification problems in offline settings. The sum-up
approach was also used in Herbrich et al. (2006) and Weng and Lin (2011)
for rating players from online games with multiple teams/players. Menke
and Martinez (2008) incorporated neural networks with a paired comparison
model for rating individual players from a two-team computer game, where
they proposed to averaging players’ strengths to take into account the un-
balanced number of players in each team and unequal amount of time spent
on the game. Nikolenko and Sirotkin (2011) and Minka et al. (2018) have
also considered the averaging approach and extended the message passing
algorithm of Herbrich et al. (2006) in several ways. Since the simple aver-
age strength is the ratio of the sum to the team size, one may think that
the average and the sum contain similar information and hence will perform
similarly in data analysis. However, for games with uneven team sizes, a
team with a larger sum of strengths may turn out to have a smaller aver-
age strength; thus, the information from the average strength and the total
strength can be quite different. As there is a growing number of online games
with uneven team sizes, the issue of choosing between the average and the

                                       3
sum deserves more research. Take Small Teams and Large Teams data in
Herbrich et al. (2006) as examples - these two datasets consist of game out-
comes from uneven head-to-head games, where the authors defined the team
score as the sum of individual scores and the team strength as the sum of
individual strengths, and assigned the team with a larger team score as win-
ner. With such definitions, teams with more members tend to have higher
team scores, greater team strengths, and larger win probabilities. So, larger
teams are much more likely to win, and defining the team strength as the
total strength can further assure that larger teams have a higher chance of
being predicted as winners.
    This paper addresses the problem of rating teams and individual players
from paired comparisons where the two competing teams may have uneven
number of players. We start with defining the team strength as a weighted
sum of individual members’ strengths, which includes the average strength
and the total strength as special cases. Next, we proceed to develop a gen-
eral Bayesian two-stage rating framework - the first stage updates teams’
skills and the second stage updates individuals’ skills through a simple team-
individual relationship. The development can be viewed as an extension of
Weng and Lin (2011), but the focus of the present paper is more on the two-
stage structure so as to incorporate it with many existing rating systems,
including Elo, TrueSkill, and many others. Moreover, in addition to the use
of a weighted strength, our theorem allows the skill to be updated after each
game or a rating period. This flexibility makes it possible for our two-stage
framework to be incorporated with Glicko and its variants, where the skills
are updated after a rating period. Then, we compare the average strength
approach and the total strength approach. For games with a fixed number
of players in each team, we show that these two approaches are equivalent
in terms of estimating win probabilities and predicting match outcomes. Yet
they can be quite different for games of uneven team size. Our experiments
on the aforementioned Small Teams and Large Teams data reveal that the
total strength approach and the average strength approach perform quite
differently in predicting games not won by larger teams. When applying
the two-stage-Elo and two-stage-Glicko to two doubles matches sports data,
our experiments show that the proposed two-stage method substantially im-
proves over the traditional approach in predicting game outcomes, especially
when team-to-player ratio is high. The team-to-player ratio is defined as the
ratio of the total number of distinct teams to the total numbers of distinct
players in the data. For instance, for doubles matches with a total of k dis-

                                      4
tinct teams, if players never change their partnerships, then there will be 2k
players and hence the team-to-player ratio is 1/2; but if individual players
tend to team up with different partners, then the team-to-player ratio would
be larger. We test the significance of the prediction improvements by the
McNemar test for dependent proportions. For an account of the test, we
refer to Agresti (2002, Chapter 10); see also Dietterich (1998) for the use
of the McNemar test in comparing prediction performance of classifiers in
machine learning areas.
    The organization of the paper is as follows. Section 2 reviews some prob-
abilistic rating systems. Section 3 presents the proposed two-stage rating
framework and shows how it can be combined with existing rating systems.
The main theoretical justification is based on the Woodroofe-Stein’s iden-
tity (Woodroofe, 1989). Section 4 contains real applications and simulation
studies. Possible extensions and concluding remarks are given in Section 5.
Appendixes provide a brief review of the Woodroofe-Stein’s identity and some
theoretical proofs. We use the terms paired comparisons and head-to-head
comparisons interchangeably throughout the paper.

2. Review of probabilistic rating systems
2.1. Elo
    Elo rating system is the update rule (1). The central idea of Elo is to
think of a player’s performance X as a normal distribution. With the normal
probability distribution Xi ∼ N (θi , σ 2 ), he is able to calculate p̂ in (1) as
P (Xi > Xj ), the approximate probability that player i defeats its opponent
j. Though the original Elo update uses normal probability distribution, many
have switched it to the logistic distribution as the calculation is simpler and
some practical applications found that it may slightly improve the prediction.
Specifically, the most used win probability of i over j is specified as
                                          1                        1
pij = P (i beats j|θi , θj ) =                          =                      , b = log(10)/400.
                                 1 + 10−(θi −θj )/400       1 + e−b(θi −θj )
                                                                                             (2)
This win probability is obtained by assuming that the performance difference
Xi − Xj follows a logistic distribution. It is also a reparametrization of the
Bradley-Terry model (Bradley and Terry, 1952), which asserts that for two
players with strength parameters λi and λj , the probability that i wins is
P (i beats j) = λi /(λi + λj ).

                                              5
2.2. Glicko
    One restriction with the Elo system is the assumption of constant vari-
ance across players. To address this problem, Glickman (1999) proposed the
Glicko system, which characterizes a player’s by two numbers: the mean (µ)
to measure the average skill and the variance (σ 2 ) to measure the degree of
uncertainty in the player’s skill. To begin, it divides time into several rating
periods and assumes players’ skills are constant within each rating period.
Prior to rating period t, a player’s skill (θit ) is assumed to follow N (µit , σit2 ).
During the rating period, suppose that player i plays mj games against op-
ponent j, where j = 1, . . . , J, and that the jth opponent’s strength θj follows
          2                   2
N (µjt , σjt ), with µjt and σjt known. Then, Glicko models the game outcomes
by the Bradley-Terry model and updates skills by their posterior means and
variances, calculated from some large sample approximations. Let sijl be the
outcome of the lth game where i plays against opponent j, with sijl = 1 if i
wins, sijl = 0.5 if the game results in a tie, and sijl = 0 if i loses. The Glicko
system is summarized as follows:
                                             J X mj
                                      b    X
                 µi,t+1 = µit + 1        1          g(σjt )(sijl − p̂ij ),        (3a)
                                  2 + δ2
                                 σit        j=1 l=1
                                       −1
                  2          1       1
                 σi,t+1 =        + 2         + ν 2,                               (3b)
                            σit2    δi
where b = log(10)/400,
                                1
                     g(σ) = q             ,                                       (4a)
                                  3b2 σ 2
                             1 + π2
                                         1
                     p̂ij =                             ,                         (4b)
                          1 + 10−g(σjt )(µit −µjt )/400
                         " J                                 #−1
                              X
                      2     2                  2
                     δi = b     mj (g(σjt )) p̂ij (1 − p̂ji )    ,                (4c)
                                j=1

and ν 2 is a constant indicating the increase in the posterior variance from
a rating period to the next rating period. The addition of ν 2 is justified by
assuming that strength θit evolves over time through a random walk model.
The value of ν 2 needs to be inferred in the model fitting process. The compu-
tations of (3a) and (3b) are performed simultaneously for all players during
the rating period.

                                             6
2.3. Rating systems for multiple teams/players
      Many online games involve multiple teams and players. TrueSkill is the
Bayesian ranking system developed by Microsoft Research (Herbrich et al.,
2006) for Xbox live. It updates the skill ratings for players after each game.
See also Dangauthier et al. (2007) for an extension of TrueSkill for histor-
ical ratings through time. Suppose that there are k teams in the current
match, with possibly multiple players in each team. The current belief
about a player’s skill is assumed to follow a normal distribution with mean
µ and variance σ 2 , regarded as the prior of skill. Then, TrueSkill uses the
Thurstone-Mosteller model for modeling game outcomes, and applies approx-
imate message passing techniques to revise the belief about a player’ skill;
essentially, the revised strength is represented by the approximated posterior
mean and variance. Particularly, for a two-player game with the winning
player denoted by W and the losing player by L, their approximate Bayesian
inference gives the following update equations for µW , µL , σW and σL :
                                                        s
                 2                                              2
                                                                                    
  ′            σW        µW − µ L ϵ             ′             σW        µW − µ L ϵ
µW = µW +           ·υ            ,       and σW = σW 1 − 2 · ω                  ,
               cij          cij     cij                        cij         cij     cij
                                                       s
              σL2                                            σL2
                                                                                  
    ′                   µW − µ L ϵ                ′                   µW − µ L ϵ
 µL = µL −         ·υ           ,        and   σL = σL 1 − 2 · ω               ,       ,
              cij         cij     cij                        cij         cij     cij
where c2ij = 2β 2 + σW
                     2
                       + σL2 , the two functions υ and ω are given by
                  ϕ(t − α)
      υ(t, α) =              and ω(t, α) = υ(t, α) · (υ(t, α) + (t − α)),
                  Φ(t − α)
and ϵ is the draw margin determined by the chance of drawing. The parame-
ter β in c2ij represents the variance of performance; the notation ϕ and Φ refer
to the density and cumulative distribution functions of a standard normal
variate. Note that the Thurstone-Mosteller model uses a normal distribution,
but the Bradley-Terry model is a logistic distribution.
    In related work, Weng and Lin (2011) employ the Woodroofe-Stein’s iden-
tity and moment matching techniques to approximate the posterior mean and
variance of a player’s strength. Let the current belief about the qth player of
                                                                       2
the ith team be normally distributed with mean µiq and variance σiq      . Their
                                   2
update equations for µiq and σiq are below:
                            2                              2
                           σiq                           σiq
                                                                
                ′                     2 ′     2
               µiq = µiq + 2 Ωi , (σiq ) = σiq max 1 − 2 ∆i , κ ,            (5)
                           σi                             σi

                                       7
where σi2 = nq=1
             P i 2
                   σiq , the parameter κ is a small positive lower bound to
avoid a negative variance, and the quantities Ωi and ∆i are defined as
                    X σ2                              X σi 2
                             i
              Ωi =             (sij − p̂ij ), ∆i = γi            p̂ij p̂ji . (6)
                    j:j̸=i
                           cij                        j:j̸=i
                                                             cij

In (6), the summation is over all teams j ̸= i, sij = 1 if i beats j, 0.5 if a tie
occurs, and 0 otherwise, and p̂ij is the estimated win probability of i over j.
With the Bradley-Terry models, p̂ij is given as
                           eµi /cij
            p̂ij =                       , where cij = (σi2 + σj2 + 2β 2 )1/2 .   (7)
                     eµi /cij + eµj /cij
The parameter γi < 1 in (6) controls the reduction rate of variance, set to
1/k or σi /cij , where k is the number of teams in the current match. Note
that if the scale parameter 1/cij in (7) is replaced by b = log(10)/400, then
p̂ij is of the form (2).

3. The two-stage rating method
3.1. Main framework
    Weng and Lin’s formula (5) updates skills after each game, and it concerns
only inferences about individual skills. The reason for their ignoring team
skills might be that, for online games, partnerships are often provisional and
hence team skills are of less interest. Yet, for games such as doubles tennis,
both team ranking and individual skills are of interest. In what follows we
will extend Weng and Lin’s method by allowing the team strength to be a
weighted sum of individual skills and the skill update to be performed after
each game or a rating period. Then, we formulate it as a general Bayesian
two-stage rating method. Lemma 1 and Theorem 1 below establish the main
framework.
    Let D denote the game outcomes in an updating period and θi be the
strength of team i, i = 1, ..., k. Here an updating period can be the comple-
tion of a tournament or just a single match, and k is the number of distinct
teams during this period. We may use the term rating period interchange-
ably. In the Bayesian framework, the strength parameter θi is a random
variable. Prior to the rating period, θi is assumed to follow N (µi , σi2 ). This
is the current belief about i. Let Zi be the normalized quantity of θi ,
                                     θi − µ i
                              Zi =            , i = 1, ..., k.                    (8)
                                        σi

                                             8
So, Zi is also a random variable and, prior to the rating period, Zi follows
N (0, 1). The posterior distribution of (Z1 , ..., Zk ) given game outcomes D is
                                        k
                                        Y
                  p(z1 , ..., zk |D) ∝ ( ϕ(zi ))L(z1 , ..., zk ; D),           (9)
                                       i=1

where ϕ(·) is the density function of a univariate standard normal variate,
and L(z1 , ..., zk ; D) is the likelihood function of (z1 , ..., zk ) based on game
outcomes D. Denote the posterior means of θi given D and Zi given D as
E(θi |D) and E(Zi |D), respectively; similarly, denote the posterior variances
as V ar(θi |D) and V ar(Zi |D). Define

                 Ei = σi E(Zi |D) and Vi = 1 − V ar(Zi |D).                   (10)

Lemma 1. The posterior mean and variance of team i’s strength θi given
game outcomes D can be written as

                            E(θi |D) = µi + Ei ,                             (11a)
                            V ar(θi |D) = σi2 (1 − Vi ).                     (11b)



The proof follows easily from the relation between Zi and θi in (8). First
write θi = µi + σi Zi by (8), next take posterior means and variances on both
sides, and then (11a) and (11b) follow. Lemma 1 says that the quantity Ei
is the expected amount of adjustment in team i’s mean strength µi , and the
quantity Vi indicates the reduction factor in team i’s variance. This forms
the first stage of our framework. The following lemma establishes the bounds
for the expected value of Vi with respect to the random game outcomes D.

Lemma 2. The expected value of Vi lies between 0 and 1; that is, 0 ≤
E(Vi ) ≤ 1.

Proof. By (8) we have V ar(Zi ) = 1; and together with the inequalities
0 ≤ E(V ar(Zi |D)) ≤ V ar(Zi ), we obtain

        1 = V ar(Zi ) ≥ E(V ar(Zi |D)) = E(1 − Vi ) = 1 − E(Vi ) ≥ 0.

Hence, 0 ≤ E(Vi ) ≤ 0. This completes the proof.

                                          9
    Lemma 2 suggests that reasonable estimates of Vi would lie between 0
and 1; therefore, by (11b), the resulting estimate of V ar(θi |D) would be less
than σi2 . The interpretation is that as a team participates in more matches,
we would learn more about the team’s strength, and hence the uncertainty
about the team’s strength is expected to get smaller.
    In Theorem 1 below, we assume that a team’s       Pni strength is a weighted
sum of its members’ strengths; that is, θi =             q=1 αiq θiq , where θiq is the
strength of the qth player of team i, and αiq is the weight representing the
contribution of the player. For example, for many online games, the amount
of time team members spent on the game may differ, and stronger players
may have larger contribution to the game; and for team sports consisting of
a fixed number of players on the field, the contributions of team members
from a large roster may be quite different. In fact, in TrueSkill2, players’
play time are incorporated into the weights. With αiq = 1, it corresponds
to summing up members’ skills; and with αiq = 1/ni , it gives the average
strength. Here the team sizes ni can be unequal. Note that calling αij a
weight is slightly misusing the terminology as the values need not sum to 1.
Now, assume that at the start of the rating period, the prior distribution of
                                         2
the strength parameter θiq isP N (µiq , σiq ) and θiq ’s are
                                                          Pnindependent.     So, θi has
                 2              ni                  2         i    2 2
a prior N (µi , σi ) with µi = q=1 αiq µiq and σi = q=1 αiq σiq .

Theorem 1. Suppose that each player joins just one team within an updating
period. Let Ei and Vi be as in (10). Then,
                                             2
                                        αiq σiq
                     E(θiq |D) = µiq +          Ei ,                             (12a)
                                         σi2
                                       "                2 #
                                     2           αiq σiq
                     V ar(θiq |D) = σiq 1 −                Vi .                 (12b)
                                                    σi


    The derivation of Theorem 1 is based on the Woodroofe-Stein’s identity.
The basic steps are below. We first use this identity to express the mean
and covariance of the posterior distributions of the normalized team skills
(9) in terms of the gradient and Hessian of the likelihood function L; and
similarly for the mean and covariance of the posterior distributions of the
normalized individual skills. Then, from these expressions, we extract the
relationship between team skills and individual skills through differentiation

                                          10
rules. A brief review of the identity is given in Appendix A, and the proof
of Theorem 1 is in Appendix B. The proof resembles that in Weng and Lin
(2011), but here we extend their results in two ways. First, we consider
a team’s strength as a weighted sum of individuals’ strengths. With the
inclusion of weights, the normalized team skills are slightly different, yet
the differentiation technique is similar. Second, we allow the skill to be
updated after a rating period. If there are m independent games during
the rating period, then the likelihood function L in (9) is the product of m
individual likelihood terms. This likelihood can be compared with that in the
multiple teams scenario in Herbrich et al. (2006) and Weng and Lin (2011).
Specifically, they consider a single game with multiple teams, a k-team game,
say; the outcome of a k-team game is considered as a result of k − 1 or
k(k − 1)/2 two-team games, and the resulting likelihood of the k-team game
is the product of several individual two-team likelihoods. So, though the
likelihoods and subsequent derivations are alike, there is a subtle difference
between them. Theorem 1 establishes the second stage of our framework.
Equation (12a) says that the adjustment to player q’s mean strength µiq
                                                                 2
is proportional to q’s contribution αiq and its uncertainty σiq    . The greater
the contribution, the larger the adjustment; the higher the uncertainty, the
larger the adjustment. Equation (12b) shows that the reduction factor for
  2
σiq  is proportional to (αiq σiq )2 ; the greater the contribution, the more we
learn about q’s skill, and hence the smaller the uncertainty about the q’s
strength. Now, suppose that there are k teams in the updating period, and
let Ωi and ∆i denote estimates of Ei and Vi in (10). Then, our two-stage
update equations can be written as the following:
    Team skill update: for i = 1, ..., k,
                               µ′i = µi + Ωi ,                            (13a)
                               (σi2 )′ = σi2 (1 − ∆i ),                   (13b)
   Individual skill update: for q = 1, ..., ni ,
                                            2
                                      αiq σiq
                          µ′iq = µiq +        Ωi ,                        (14a)
                                        σi2
                                                   2
                                              αiq σiq
                                                       
                            2 ′     2
                          (σiq ) = σiq 1 −            ∆i .                (14b)
                                               σi2
This general framework is presented in Algorithm 1. In particular, when
αiq = 1 for all i and q, the equations (14a) and (14b) simplify to formulas

                                         11
in Weng and Lin (2011). We make some remarks here. First, the two-stage
framework presented here actually holds for games with multiple teams in
a match, but in the rest of the paper we will focus on head-to-head games.
Section 3.2 shows how existing rating systems for head-to-head games can be
incorporated into the first stage of our framework. Second, the assumption
that each player joins just one team in the updating period is satisfied for
our applications in Section 4. Possible relaxation of the assumption will be
discussed at the concluding section.

3.2. Combining with two-player updating equations
    The main task is to determine the estimates Ωi and ∆i in (13a) and (13b)
when combined with different updating systems.

3.2.1. Revisited Weng and Lin’s method
    For paired comparisons, Ωi and ∆i in (6) are reduced to the following:

                       σi2                                     σi 2
                Ωi =       (sij − p̂ij ) and ∆i = γi p̂ij p̂ji       ,                 (15)
                       cij                                     cij

where γi is set to 1/2 or σi /cij . Now we will show that, for paired compar-
         2
isons, (σiq /σi2 )∆i is always less than 1, and hence the positive threshold κ in
(5) to prevent a negative variance is actually not necessary. To see this, by
the expression of ∆i in (15) and the definition of cij in (7), we obtain
              2          2                                          2
             σiq        σiq σi2                                   σiq
                                                                              
                 ∆i = γj 2 2 p̂ij p̂ji = γj p̂ij p̂ji                              ,
             σi2        σi cij                              σi2 + σj2 + 2β 2
                                                      2
which is less than 1 as 0 < γj , p̂ij , p̂ji < 1 and σiq ≤ σi2 . So, the update
equations (13a), (13b), (14a), and (14b) can be applied with Ωi and ∆i given
in (15).

3.2.2. Combining with Elo
    The Elo system (1) is of the form (13a) with Ωi = K(sij − p̂ij ). With its
assumption of equal variance, we have σiq = σ ∀i, q, and hence
                              2
                        αiq σiq     αiq σ 2       αiq
                            2
                                = Pni     2 2
                                              = Pni 2 .
                         σi        q=1 αiq σ     q=1 αiq




                                           12
Algorithm 1 Framework of our two-stage rating method
                                                       2
  1. Given a game outcome and current µiq and σiq        , i = 1, ..., k, q = 1, ..., ni ,
     where k is the number of distinct teams in the updating period.
  2. For i = 1, ..., k, set µi = nq=1  αiq µiq , σi2 = nq=1
                                 P i                  P i 2 2
                                                             αiq σiq .
  3. For i = 1, ..., k, calculate Ωi and ∆i by existing rating system.
  4. (a) (first stage) Team skill update: For i = 1, 2, let

                               µ′i = µi + Ωi , (σi2 )′ = σi2 (1 − ∆i ).

       (b) (second stage) Individual skill update: For q = 1, ..., ni , let
                                                      "               2 #
                                  2
                           α    σ
                                                           
                             iq  iq                          α iq σiq
              µ′iq = µiq +                 2 ′
                                    Ωi , (σiq      2
                                              ) = σiq   1−              ∆i .         (16)
                             σi2                                σi




Algorithm 2 The two-stage-Elo (head-to-head games with possibly uneven
team sizes)
   1. Given K > 0, a game outcome between 1 and 2, and current µiq ,
      i = 1, 2, q = 1, ..., ni .
   2. For i = 1, 2, set µi = nq=1
                                 P i
                                     αiq µiq , and set sij = 1 if i wins, 1/2 if a
      draw occurs, and 0 if i loses.
   3. For i = 1, 2, set Ωi = K(sij − p̂ij ), where

                                                    1
                                    p̂ij =                      .                    (17)
                                             1 + e−b(µi −µj )
   4. (a) (first stage) Team skill update: For i = 1, 2, let

                                             µ′i = µi + Ωi ,

       (b) (second stage) Individual skill update: For q = 1, ..., ni , let
                                                   αiq
                                     µ′iq = µiq + Pni        2
                                                                    Ωi .             (18)
                                                        q=1 αiq




                                             13
Algorithm 3 The two-stage-Glicko (head-to-head games with possibly un-
even team sizes)
   1. Given game outcomes in a rating period       Pand   current ratings
                                                                        P i at team
      level, µi and σi2 , i = 1, ..., k, where µi = nq=1
                                                      i
                                                         αiq µiq , σi2 = nq=1  2 2
                                                                              αiq σiq ,
      and k is the number of teams in the updating period.
   2. Set b = log 10/400; set g(σ), p̂ij , and δi2 as in (4a)-(4c). Define
                                       J Xmj
                                  b    X
                         Ωi = 1      1        g(σj )(sijl − p̂ij ),
                              σ 2 +  2
                                    δ j=1 l=1
                                 i     i


                                                   σi2
                                      ∆i =                .
                                                σi2 + δi2
   3. (a) (first stage) Team skill update: For i = 1, ..., k, let

                              µ′i = µi + Ωi , (σi2 )′ = σi2 (1 − ∆i ).

       (b) (second stage) Individual skill update: For q = 1, ..., ni , let
                                 2                         2 2
                            αiq σiq                       αiq σiq
                                                                   
                 ′                         2 ′     2
                µiq = µiq +         Ωi , (σiq ) = σiq 1 −         ∆i + ν 2 .
                             σi2                           σi2




                                           14
Letting the current strength be µiq , the mean update equation in (16) be-
comes
                                          αiq
                          µ′iq = µiq + Pni 2 Ωi .
                                         q=1 αiq

For the sum-up approach and the average approach, we have
                                  1
                   µ′iq = µiq +      Ωi   and µ′iq = µiq + Ωi ,              (19)
                                  ni
respectively. We present the two-stage Elo in Algorithm 2.
    In particular, if n1 = n2 = 2, we obtain an Elo algorithm for doubles,
hereafter referred to as Elo-d. Further, the sum-up approach gives αiq = 1
for i, q = 1, 2, and the team and individual updates become
                                                      1
                        µ′i = µi + Ωi ,   µ′iq = µiq + Ωi ;                  (20)
                                                      2
and alternatively, the average approach sets αiq = 1/2 for i, q = 1, 2, and we
have
                        µ′i = µi + Ωi , µ′iq = µiq + Ωi .                 (21)
We note that though Elo is not a Bayesian rating system, its update equation
can be derived from a Bayesian framework. For instance, the team skill
update (13a) with Ωi = (σi2 /cij )(sij − p̂ij ) in (15) resembles the Elo equation
provided σi = σ for all i; see also Ingram (2021) for deriving an Elo-like
equation from a Bayesian perspective. This justifies the incorporation of Elo
into our Bayesian framework.

3.2.3. Combining with Glicko
    It is easily seen that Glicko’s update equation for mean skill (3a) is of the
form (13a) with
                                     J Xmj
                              b     X
                    Ωi,t = 1                g(σjt )(sijl − p̂ij ).
                           σ2
                              + δ12 j=1 l=1
                             it    i


Though the variance update formula (3b) does not seem to be of the form
(13b), we actually can rewrite it as
                       −1
                                    σit2 δi2                 σit2
                                                                  
    2          1     1       2                  2   2
   σi,t+1 =        + 2     +ν = 2            + ν = σit 1 − 2          + ν 2.
              σit2  δi            σit + δi2               σit + δi2
                                                                          (22)

                                          15
If without the addition of ν 2 , then (22) fits into the form (13b) with
                               ∆i = σit2 /(σit2 + δi2 ).
As the variance addition ν 2 can be justified as the evolution of player’s
strength over time, we may include ν 2 at the individual skill update stage.
The incorporation of Glicko into the two-stage method is presented in Algo-
rithm 3. In particular, for doubles matches we have n1 = n2 = 2 and will
refer to it as Glicko-d.

3.2.4. Combining with TrueSkill and others
    The update equations of TrueSkill for two-player games are given in Sec-
tion 2.3. To incorporate the equations with our two-stage method, we simply
substitute Ωi and ∆i in (13a) and (13b) with
           2                                       2
                                                                      
          σW        µW − µ W ϵ                    σW      µW − µ L ϵ
   ΩW =        ·υ            ,         and ∆W = 2 · ω              ,       ,
          cij          cij     cij                cij        cij     cij
            σL2                                   σL2
                                                                      
                     µW − µ W ϵ                           µW − µ L ϵ
   ΩL = −       ·υ             ,        and ∆L = 2 · ω            ,        .
            cij         cij      cij              cij        cij     cij
      Since (12a) and (12b) in Theorem 1 depend on the two-player rating
system used in the first stage only through Ei and Vi , our method can be
naturally incorporated with many other systems including the Stephenson
system, the algorithm by Ingram (2021), some extensions of Elo and Glicko
that include covariates such as home field in the model, and so on. The
only requirement is that a team’s strength is defined as the weighted sum
of individual strengths. We may even combine our two-stage method with
rating systems which can only be computed numerically, but without ana-
lytical updating equations. To see how, suppose that there are k teams in
the current match, and that through numerical computation the team skills
are found to be µ′i and (σi′ )2 , for i = 1, ..., k. Then, by re-expressing µ′i and
(σi′ )2 as
                                                                (σi′ )2
                                                                      
             ′          ′                  ′ 2       2
            µi = µi + (µi − µi ) and (σi ) = σi 1 − 1 − 2                  ,
                                                                  σi
the team skill adjustments Ωi and ∆i can be calculated by
                                                           (σi′ )2
                     Ωi = µ′i − µi     and ∆i = 1 −                .
                                                            σi2
With Ωi and ∆i , we can then update individual skills using (14a) and (14b).

                                          16
3.3. Some equivalent properties
    For games with a fixed team size, for instance, doubles tennis, basketball,
and so on, the information contained in the average strength and the total
strength is the same, as they differ only by a scale. Let p̂ave      sum
                                                            ij and p̂ij  denote
the estimated win probability of team i over team j using the average and
the sum-up approaches, respectively. Proposition 1 below shows that, for the
two-stage-Elo in Algorithm 2, the estimated win probabilities p̂ave         sum
                                                                  ij and p̂ij
are the same. The key observation is that Elo’s estimated win probability
(17) depends on strengths only through the strength difference between the
two competing teams. So, it suffices to show that the strength differences by
the two approaches are the same when the team size is fixed. The proof is
given in Appendix C.

Proposition 1. Suppose that n1 = n2 = n for each match. Let p̂ave ij and
  sum
p̂ij denote the estimated win probability of team i over team j using the
average and the sum-up approaches, respectively. Then, Algorithm 2 yields
p̂ave    sum
  ij = p̂ij  throughout the update process.

   Proposition 2 below shows that the estimated win probabilities p̂ave
                                                                     ij and
p̂sum
  ij  are the same for the two-stage-Glicko in Algorithm 3. The key obser-
vation is that Glicko’s estimated win probability (4b) depends on strengths
only through the strength difference between the two competing teams and
the team variances. The proof is given in Appendix D.

Proposition 2. Suppose that n1 = n2 = n for each match. Let p̂ave        ij and
  sum
p̂ij denote the estimated win probability of team i over team j using the
average and the sum-up approaches, respectively. In Algorithm 3, if we set
ν ave = nν sum and initial standard deviations σiq
                                                ave     sum
                                                    = nσiq  , then p̂ave    sum
                                                                     ij = p̂ij
throughout the update process.

   With these two propositions, experiments on doubles matches data in
Section 4.2 will just use the average approach. Though propositions here
consider only the two-stage-Elo and the two-stage-Glicko, it is possible to
apply similar arguments to other rating systems.




                                      17
4. Experiments
4.1. Data from Halo 2
    We consider Small Teams and Large Teams data from Bungie Studios
during the beta testing of the Xbox title Halo 2.1 The Small Teams data
consists of 27,539 game outcomes from 4992 players; each game contains up
to 12 players in 2 teams. The team size varies from team to team, and
from game to game. For instance, in game 1, there are 4 members in team
1 and 3 members in team 2; in game 2, there are 2 members in team 1
and just one member in team 2. In each game, the individual members’
scores are recorded. The Large Teams data consists of 1199 games from 2576
players; each game contains up to 16 players in 2 teams. These data have
been analyzed by Herbrich et al. (2006) and Weng and Lin (2011), where the
team score is determined as the sum of individual members’ scores and the
team strength is defined as the sum of individual members’ strengths; that
is,
                                      ni
                                      X
                           scorei =         scoreiq , i = 1, 2,                    (23)
                                      q=1
                                      ni
                                      X
                               µi =         µiq , i = 1, 2.                        (24)
                                      q=1


There are two concerns here. First, with the team score defined as (23), a
larger team is more likely to have a higher team score, and hence a higher
win chance. Indeed, after removing tie games, there are 4910 games with
uneven number of players, where larger teams won 3601 out of these 4910
games. Second, with the team strength defined as the total strength as
in (24), a larger team would tend to have a greater strength, and hence a
paired comparison model like Bradley-terry model would assign a higher win
probability to it. Consequently, a team with more members has a higher win
chance and tends to be predicted as a winning team. So, we also consider
defining the team score as average score and the team strength as the average

   1
    Credits for the use of the Halo 2 Beta Data set are given to Microsoft Research Ltd.
and Bungie.




                                            18
strength; that is,
                                   ni
                                   X
                        scorei =         scoreiq /ni , i = 1, 2,              (25)
                                   q=1
                                   Xni
                            µi =         µiq /ni , i = 1, 2,                  (26)
                                   q=1


4.1.1. Parameter settings and evaluation criterion
    We assess prediction performance of Algorithm 1 with Ωi and ∆i as in
(15). As in Herbrich et al. (2006) and Weng and Lin (2011), we set µi =
25 and σi2 = (25/3)2 as initial values, and set the variance of performance
β 2 = (25/6)2 . We set γi in (6) to 1/k, where k is the number of teams
in a game. For Small Teams data, we have k=2. Following the evaluation
criterion in these two papers, we use the current µ to calculate p̂ij and predict
the outcome of the next game, with tie games (score1 =score2 ) excluded from
the evaluation. Further, if prior to the game we have µ1 = µ2 , it is considered
a wrong prediction. This situation occurs in early games because all players’
µ were set equally in the beginning.
    To examine whether the improvement in prediction accuracy is significant,
we conduct the McNemar test for dependent proportions. Let πi , i = 1, 2,
be the probability of correct prediction with classifier i; and let mij be the
number of cases for which classifier i predicts correctly and classifier j predicts
incorrectly. Then, the McNemar
                          √         test statistic for H0 : π1 ≥ π2 vs H1 : π1 <
π2 is Z = (m21 − m12 )/ m12 + m21 , and H0 is rejected if Z > zα , where
zα is the upper α quantile of the standard normal distribution; see Agresti
(2002, Chapter 10). In our experiment, we will test whether the accuracy
rate of the average strength approach (π2 ) is greater than that of the sum of
strength approach (π2 ) on games not won by larger teams. The p-value will
be reported.

4.1.2. Results
    Table 1(a) contains results with Small Teams data. The left hand side
shows that, when team score is defined as the sum of individual scores
as in (23), there are 21,251 games left after removing tie games. Among
these 21,251 games, 3601 are won by larger teams, 1309 are won by smaller
teams, and the remaining games are of even team size. So, out of the 4910
(=3601+1309) unbalanced matches, the win rate of larger teams is 3601/4910

                                           19
≈ 73.34%, disproportionately one-sided. Then, as for the definition of team
strength in step 2 of Algorithm 1, we consider both the average approach
and the sum of strengths approach, which correspond to setting µi as (24)
and (26), respectively. For a total of 21,251 games, the sum of strengths ap-
proach correctly predicted 14,058 matches, which gives an accuracy rate of
0.6616, equivalent to an error rate of 0.3384 reported in Table 3 of Weng and
Lin (2011); and with the average strength approach, there are 13,263 cor-
rectly predicted games, corresponding to an accuracy rate of 0.6241. Among
the 3601 games won by larger teams, the sum of strengths approach has
correctly predicted 3531 games, about 98% (found by 3531/3601) accuracy,
while the average strength approach only has 1979 correct predictions, about
55% (found by 1979/3601) accuracy. Yet for the 1309 games won by smaller
teams, the sum of strengths approach has only 146 correct predictions, about
11% accuracy (found by 146/1309), which is much less than the 71% accu-
racy (found by 931/1309) by the average strength approach; here the p-value
of the McNemar test is nearly 0, indicating a considerable difference between
the average approach and the sum of strengths approach.
    The right hand side of Table 1(a) presents results with the scenario where
team score is set to the average score, as defined in (25). With this defini-
tion, there are 21,893 games left after removing tie games. Among them,
3263 games are won by larger teams, 2290 are won by smaller teams, and
the remaining are of even size. With the use of average score, of the 5553
(=3263+2290) unbalanced games, the win proportion of larger teams is about
58.76% (found by 3263/5553), much closer to a 50% win rate. The prediction
results show that the sum of strengths approach has about 97% prediction
accuracy for games won by larger teams, but only about 11% for games won
by smaller teams. In contrast, the average approach has accuracy rates 56%
and 67%, respectively, which is much stable. The p-value of the McNemar
test is also nearly 0.
    The prediction results for Large Teams data are given in Table 1(b).
Compared with Small Teams data, here the sum of strengths approach has
even poorer prediction performance for games won by smaller teams; the ac-
curacy rate is around 7% when team score is defined as the sum of scores, and
around 5% when team score is defined as the average score. The explanation
of the poorer performance is that the team size can be even more unbalanced
in Large Teams data; hence, with the sum of strengths approach, the gap
between the team strengths will be wider and the smaller team can hardly
be predicted as the winner. For both sides of Table 1(b), the p-values of the

                                     20
                    Table 1: Prediction results for Halo2 games.
                  games larger-win smaller-win               games      larger-win    smaller-win
                  21,250       3601           1309           21,893           3263           2290

 team strength              correct predictions                       correct predictions
       sum-up      14,058            3531            146     13,740            3174            252
                 (0.6616)        (0.9806)       (0.1115)   (0.6276)        (0.9727)       (0.1100)
       average     13,263            1979            931      13768            1832           1533
                 (0.6241)        (0.5496)       (0.7112)   (0.6289)        (0.5614)       (0.6694)
                               (a) Small Teams data.
Left: team score = sum of individual scores; Right: team score = average of individual
                                       scores.

                  games       larger-win    smaller-win      games      larger-win    smaller-win
                    823              216            112        878             207            176

 team strength              correct predictions                       correct predictions
       sum-up         516             214              8        502             205              9
                 (0.6270)        (0.9907)       (0.0714)   (0.5718)        (0.9903)       (0.0511)
       average        472             111             69        492             100            106
                 (0.5735)        (0.5139)       (0.6161)   (0.5604)        (0.4831)       (0.6023)
                               (b) Large Teams data.
Left: team score = sum of individual scores; Right: team score = average of individual
                                       scores.


McNemar tests are also nearly 0.
    Figure 1 presents the calibration plots for Small Teams data. To con-
struct these plots, games are first grouped into bins based on their predicted
winning probabilities. The x-axis represents the model’s predicted winning
probability for the victorious team, while the y-axis shows the actual em-
pirical winning probability observed within each bin. The dots indicate the
point estimates for each probability interval, and the dashed lines represent
the corresponding 95% confidence intervals. Figures 1(a) and 1(b) display
the results where the victory condition is determined by the average score and
the sum-up score, respectively. In both panels, the left plots showcase the
sum of strengths approach, while the right plots depict the average strength
approach. The results show that, for both Figures 1(a) and 1(b), the sum
of strengths approach yields predicted win probabilities that align closely to
the actually rates when the predicted win probabilities are between [0.5, 0.9).
However, it is highly over-confident when the predicted win probabilities are
in [0.95, 1); moreover, the 95% confident interval is very short, indicating

                                             21
                 (a) Small Teams data with average score.
              Left: sum of strengths; Right: average strength




                 (b) Small Teams data with sum-up score.
              Left: sum of strengths; Right: average strength
                           Figure 1: Calibration plot


that there is a relatively large number of games lying in this range. In con-
trast, the calibration plots of the average strength approach are generally
reasonable.
    Finally, we remark that the results obtained here may not be expected
in reality because if the conditions of victory for a game were changed from
sum of individual score to average of individual score, it would change how
people play. So, the conclusions need to be drawn with caution.




                                      22
4.2. Doubles matches
    We use two doubles datasets to evaluate the Elo-d, Glicko-d, and the
traditional Elo and Glicko, where Elo-d and Glicko-d refer to Algorithms 2
and 3, respectively, with ni = nj = 2. The first is a women beach volleyball
data.2 As in Glickman et al. (2018), we take data in 2007-2014 as training
set and that in 2015 as test set for prediction. Yet, since our purpose is
not to compare probabilistic rating systems with FIVB system, the study
here is not restricted to matches involving teams having FIVB rankings from
2014. The second is men’s doubles tennis data from Association of Tennis
Professionals (ATP).3 We take data from 2010 to 2017 as training set, and
data in 2018-2019 as test set for prediction.
    Table 2 presents some data statistics. For the beach volleyball data,
totally there are 11,596 matches in which 9998 matches are in the training
set and 1598 are in the test set. Of the 11,596 matches, there are 1030 distinct
teams and 1047 distinct players. The column “(once)” indicates the numbers
of teams/players appearing just once; that is, 224 out of the 1030 teams
appear only once, and 210 out of the 1047 players appear only once. This
gives the proportion of teams with only one appearance to be 224/1030 (≈
0.22), and the proportion of players with only one appearance to be 210/1047
(≈ 0.20). For the training data, there are 896 distinct teams with 911 distinct
players; and for the test data, there are 220 distinct teams with 373 distinct
players. The column “(new)” indicates the numbers of teams/players in the
test set that have not appeared in the training set; that is, 134 out of 220
teams and 136 out of 373 players in the test set have not appeared in the
training set.
    For the tennis data, there are 12,430 matches in total, where 9859 matches
are in training set and 2571 are in the test set. Among the 12,430 matches,
there are 4645 distinct teams and 969 distinct players, where 1992 out of the
4645 teams appear only once, and 209 out of the 969 players appear only
once. So, the proportion of teams making only one appearance is 1992/4645
(≈ 0.43), and for players, the proportion is 209/969 (≈ 0.22). Among the
training data, there are 3790 distinct teams with 858 distinct players. For
the test data, there are 1126 distinct teams and 472 distinct players, where
855 teams and 111 players have never appeared in the training data.

  2
      https://github.com/BigTimeStats/beach-volleyball
  3
      https://www.flashscore.com/tennis/atp-doubles/


                                          23
                               Table 2: Data statistics
                   Beach volleyball                          Tennis
                   whole (once) training test (new)         whole (once) training   test (new)
 # matches          11,596           9998 1598              12,430           9859    2571
 # teams             1030 (224)        896   220 (134)       4645 (1992)     3790   1126 (855)
 # players           1047 (210)        911   373 (136)        969 (209)       858    472 (111)
 team-to-player    1030/1047 ≈ 0.98                         4645/969 ≈ 4.8
 one-appear-team   224/1030 ≈ 0.22                          1992/4645 ≈ 0.43


    We made some comparisons of these two data. Both data consist of
about 12,000 matches. While the tennis data has slightly fewer players,
it has much more teams. Define the team-to-player ratio as the ratio of
team numbers to player numbers. For doubles matches, if players never
change their partnerships, then the team-to-player ratio is 1/2. A larger
team-to-player ratio indicates that individual players are more likely form
teams with different players. For tennis data, the ratio is 4645/969 ≈ 4.8; in
contrast to tennis data, the beach volleyball data has a much lower team-to-
player ratio 1030/1047 ≈ 0.98. Another viewpoint is from the proportions
of one-appearance players and teams. We find that while the proportions of
one-appearance-player in these two datasets are quite close (0.22 vs 0.20),
the proportion of one-appearance-team in the tennis data is about twice
as much as that in the beach volleyball data (0.43 vs 0.22). We also note
that, for beach volleyball data, the test set contains 134 teams/136 players
not appearing in the training set; but for tennis data, though the test set
contains 855 new teams, there are just 111 new players in the test set. As
our proposed two-stage method would make use of individual’s ability, most
of the 855 teams would not be treated as entirely new teams. So, we expect
that our proposed two-stage method will make a larger improvement over
the traditional approach on the tennis data.

4.2.1. Parameter settings and error rates calculation
    We set initial µ = 1500. For Elo system, we try various K values ranging
from 18 to 80. With each K in the pre-specified set, we calculate the total
discrepancy based on the training set. For Glicko, we need to determine the
initial σ and the constant ν 2 . We try a variety of (σ, ν) values. The total
discrepancy is defined as
                      X
                    −    (sij log p̂ij + (1 − sij ) log(1 − p̂ij )),


                                         24
where sij = 1 if i wins and 0 otherwise, p̂ij is the expected win probability
of i, and the summation is taken over all matches in the training set. The
total discrepancy has been used in Glickman (1999, 2001).
     We report the prediction error rates associated with the two smallest total
discrepancy values based on the training set. The prediction error rates are
calculated in two manners. (1) Long-term forecast: fix the estimated skills
calculated at the end of training, and use them to forecast all matches in
the test set. (2) Rolling forecast: sequentially predict each game outcome
and update skill ratings across the test set; and for Glicko, the prediction
and update are performed period-wisely. The long-term forecast has been
used by Glickman et al. (2018). For both long-term and rolling forecasts,
first we obtain p̂ij , the win probability of i over j, prior to a match in the
test data. Then, a prediction is considered incorrect if p̂ij > 0.5 but i loses,
or p̂ij < 0.5 but i wins. With this, we obtain the prediction error rates for
test data. Matches with p̂ij = p̂ji = 0.5 were inconclusive and hence ignored
from the calculation. To examine whether the reduction in prediction error
is significant, we conduct the McNemar test for H0 : π1 ≤ π0 vs H1 : π1 > π0 ,
where π0 is the accuracy rate of the traditional approach, and π1 is that of
the proposed two-stage method.

4.2.2. Results
    For simplicity, throughout this section we refer to the traditional Elo as
Elo and the traditional Glicko as Glicko. Figure 2 presents prediction error
rates with Elo and Elo-d over a set of K values ranging from around 20 to
80. It shows that, for both datasets and with whatever long-term of rolling
forecasts, Elo-d consistently gives lower error rates across these K values. For
beach volleyball data, the results associated with the best K values, around
50-60, are reported in Table 3. For tennis data, some details associated with
the best K values, around 25 to 30, are given in Table 4. The “error” and
“discrep” values correspond to the error rate of test set and the discrepancy
is based on the training set. The prediction error rates associated with the
two smallest discrepancy in the training set are reported. For the case of the
smallest discrepancy, we conduct the McNemar test for testing whether the
improvement of the proposed two-stage method is significant. For instance,
in Table 3(a), the smallest discrepancies occur at K = 60 for both Elo and
Elo-d. The p-value of the test is reported in the column “p-value.” The
column “K” is the K factor of the Elo algorithm; “ties” reports the number
of games in which the predicted win probabilities are 0.5 for both teams. For

                                      25
Glicko algorithm, we present results with a variety of “period” and “(σ, ν)”
combinations in Table 5 and Table 6. The McNemar test associated with the
smallest discrepancy was conducted. The p-values in Tables 3 and 4 are 0.000,
0.003, 0.000, and 0.000, which show very strong evidences that π1 > π0 ; that
is, Elo-d significantly yields greater prediction accuracy than the traditional
Elo. The p-values of the McNemar test for Glicko vs Glicko-d in Table 5(a)
and Table 6(a)(b) are also very significant. An exception is Table 5(b), where
p-value is about 0.07, a bit higher than significance level 0.05. This may be
explained by the facts that the team-to-player ratio for beach volleyball is
relatively small, meaning that players tend to team up with same partners,
and that there are fewer tie games with the rolling forecast setting.
    There are much more ties with the long-term forecasting. For beach vol-
leyball data, Table 3(a) and Table 5(a) show that there are 139 ties with
the traditional method and only 5 ties with the two-stage approach; and for
tennis data Table 4(a) and Table 6(a) show that there are over 800 ties with
the traditional method and no ties with the two-stage approach. With rolling
forecast, part (b) of Table 3 to Table 6 show that there are far fewer ties.
The larger “ties” values for the traditional method are due to treating A/B
and A/C as two entirely different teams. For example, the team Barbora
Hermannova/Marketa Slukova has played against Giulia Toti/Laura Giom-
bini exactly once in 2015, but neither team has appeared from 2007-2014.
So, when the two teams played against each other in 2015, the traditional
method treated them as two entirely new teams and assigned a win proba-
bility of 0.5 to each of the two teams. However, all these four players have
played several matches from 2007-2014. Table 7 presents wins and loses by
those four players in the training set. For instance, Hermannova has ap-
peared in 109 matches in the training set, the numbers of matches won and
lost are 46 and 63, respectively; see Table 7 for more details. By taking
such information into account, the two-stage approach correctly predicted
that Barbora Hermannova/Marketa Slukova would defeat Giulia Toti/Laura
Giombini, and the predicted win probability is as high as 0.95.
    To sum up, the two-stage method performs better in terms of error rates
than basic Elo and Glicko. A simple intuition is that the two-stage method
provides ratings for both teams and individuals, while basic approach pro-
vides ratings only for teams and treats A/B and A/C as two entirely different
teams. Therefore, with the basic approach, the information of A’s strength
is not extracted from performance of A/B to infer the strength of A/C.


                                      26
(a) Beach volleyball data. Left: long-term forecast; Right: rolling forecast




    (b) Tennis data. Left: long-term forecast; Right: rolling forecast
                     Figure 2: Prediction errors with Elo and Elo-d




   Table 3: Prediction results with beach volleyball data. Left: Elo; Right: Elo-d.
                               (a) Long-term forecast.
     K      error discrep ties            K     error discrep ties p-value
     50 0.3283 0.5861 139                 50 0.3070 0.5681           5
     60 0.3338 0.5857 139                 60 0.3038 0.5680           5    0.000
                                   (b) Rolling forecast.
      K      error    discrep   ties         K     error   discrep   ties   p-value
      50   0.2966      0.5861    17          50 0.2782      0.5681      2
      60   0.2922      0.5857    17          60 0.2794      0.5680      2    0.003




                                           27
           Table 4: Prediction results with tennis data. Left: Elo; Right: Elo-d.
                                  (a) Long-term forecast.
         K     error discrep ties            K      error discrep ties p-value
         25 0.4107 0.6579 847                20 0.3886 0.6381          0
         30 0.4072 0.6577 847                25 0.3886 0.6377          0     0.000
                                      (b) Rolling forecast.
         K      error    discrep   ties         K     error    discrep    ties   p-value
         25   0.3944      0.6579   142          20 0.3676       0.6381       0
         30   0.3993      0.6577   142          25 0.3680       0.6377       0     0.000




 Table 5: Prediction results with beach volleyball data. Left: Glicko; Right: Glicko-d.
                                (a) Long-term forecast.
period (σteam , ν)     error discrep ties           (σind , ν)    error discrep ties              p-value
1        (300, 5)    0.3317 0.5820 139              (260, 8)    0.3202 0.5751         5             0.000
         (320, 5)    0.3324 0.5820 139              (300, 8)    0.3214 0.5751         5
7        (260, 10) 0.3310 0.5833 139                (300, 15) 0.3208 0.5733           5
         (300, 15) 0.3317 0.5838 139                (320, 15) 0.3220 0.5733           5
                                      (b) Rolling forecast.
period     (σteam , ν)     error   discrep ties          (σind , ν)     error    discrep   ties   p-value
1          (320, 5)      0.3011     0.5820    27         (300, 5)     0.2888      0.5716      2     0.070
           (360, 5)      0.3011     0.5822    27         (320, 5)     0.2895      0.5717      2
7          (250, 10)     0.3024     0.5834    27         (300, 10)    0.2901      0.5720      2
           (260, 10)     0.3017     0.5833    27         (320, 10)    0.2914      0.5720      2




     Table 6: Prediction results with tennis data. Left: Glicko; Right: Glicko-d.
                               (a) Long-term forecast.
period (σteam , ν)    error discrep ties           (σind , ν)    error discrep ties               p-value
1       (80, 15)    0.4066 0.6590 847              (100, 5)    0.3909 0.6420      0
        (100, 0)    0.4066 0.6574 847              (120, 5)    0.3917 0.6419      0                 0.000
7       (80, 15)    0.4060 0.6587 847              (100, 10) 0.3913 0.6398        0
        (100, 0)    0.4066 0.6574 847              (120, 10) 0.3932 0.6396        0
                                      (b) Rolling forecast.
period     (σteam , ν)     error   discrep ties          (σind , ν)     error    discrep   ties   p-value
1          (80, 5)       0.3920     0.6586 206           (100, 5)     0.3695      0.6420      0
           (100, 0)      0.3899     0.6574 206           (120, 5)     0.3687      0.6419      0    0.000
7          (100, 8)      0.3852     0.6575 206           (140, 5)     0.3656      0.6383      0
           (120, 5)      0.3860     0.6575 206           (150, 5)     0.3652      0.6384      0



                                               28
Table 7: Wins and loses by Hermannova, Slukova, Toti and Giombini in the training set.
                     Hermannova Slukova              Toti Giombini
               win           46     158                2       41
               lose          63      97               18       69
               total        109     255               20      110

 Table 8: Prediction errors for simulation of 5 vs 5.(true α1 = 0.4 for generating data)
           α1 (for updating)       0.20     0.30      0.40     0.50      0.60
           K = 18                0.3278 0.3278 0.3263 0.3246 0.3257
           K = 25                0.3280 0.3276 0.3270 0.3274 0.3267


4.3. Simulation
    The unequal weights can be applied in some circumstances; for instance,
the captain or a certain role of a team may be more crucial and deserve a
larger weight. Here we conduct simulation studies to evaluate the two-stage
Elo in Algorithm 2 with unequal weights. Suppose that there are 100 players
in total. We generate the true rating of each player from N (1500, 3002 ). Con-
sider head-to-head matches with 5 players on each group. For each match,
5 players are randomly selected from the 100 players to form team 1, and
another 5 players form team 2. For i = 1, 2, the strength of team i is set to
µi = Σ5j=1 αi µij , where the true weight of the first player is set to α1 = 0.4,
and the weights of the remaining players are all 0.15, found by (1 − α1 )/4.
Let the win probability of team 1 over team 2 be p12 = 1/(1 + e−b(µ1 −µ2 ) )
with b = log(10)/400. The game outcome is determined by a S, Bernoulli
variate with success probability p12 ; set the winner as team 1 if S = 1, and
team 2 if S = 0. A total of 10,000 matches are generated.
    Table 8 reports test errors with rolling forecast where all 10,000 matches
were predicted. The calculation of test errors is as in Section 4.2.1. To
update the ratings, we set initial µ = 1500 and try various α1 values in
{0.2, 0.3, 0.4, 0.5, 0.6}, and set α2 = α3 = α4 = α5 = (1−α1 )/4. Note that the
value of α1 = 0.2 corresponds to using equal weights for updating the ratings.
The Elo’s K factor is set to 18 and 25. We found that smaller prediction
errors are attained when the α1 values in the updating rules are between 0.4
and 0.6. This shows that the unequal weights update outperforms the equal
weight one. In practical applications, the best choice of α1 value may be
determined from a training set.


                                           29
5. Concluding remarks
    We have presented a general Bayesian two-stage rating framework and
showed how it can be united with many existing two-player rating systems.
Although the focus here has been head-to-head games, the basic framework
in Algorithm 1 actually holds for games with multiple teams in a match.
The team sizes are allowed to be unequal, which is quite common in online
games. Aside from Halo analyzed in this paper, Enemy Territory (Menke and
Martinez, 2008) and Gears of War (Minka et al., 2018) are also online games
for which our method can be applied to. Furthermore, for many extensions
of Elo and Glicko, for instance, Stephenson and Sonas (2020) or systems that
take covariates into consideration, it is straightforward to incorporate them
into the first stage of our framework, as long as a team’s strength is defined
as a weighted sum of individual members’ strengths. Experiments on game
data with uneven team size revealed a very strong evidence that defining
team strength as the sum of individual strengths may be over-confident in its
prediction. For doubles tennis and beach volleyball datasets, our experiments
showed that the proposed two-stage approach substantially improved over the
traditional method, and the improvements are very statistically significant in
almost all cases considered. As the latter outperformed the non-probabilistic
point accumulation system of FIVB competition (Glickman et al., 2018), our
approach may further improve over the non-probabilistic system.
    Some questions deserve further study. First, Theorem 1 assumes that each
player only joins one team during an updating period. It may be possible
to relax this assumption. Currently, we are able to obtain a mean update
equation analogous to (12a), but the update equation for variance is likely
to be more complicated. We hope to report the details in a separate paper.
Second, in settings where competition outcomes depends more on certain
players on the team, our simulation study in Section 4.3 simply takes the
largest weight α1 to be a pre-specified value, and sets the remaining weights
as αj = (1 − α1 )/(team size − 1). It is of interest to explore other weight
schemes. For instance, for games in which players play different roles on a
team, one may consider different weights for different roles; and for games
where the roles are the same, one may assign larger weights to stronger
players or players who spent more time on the game. The determination of
the weight schemes is likely to depend on the game design. And whatever
the weights are, once they are available, our proposed two-stage method can
be applied. Third, though we have assumed that the prior distributions of

                                     30
the team members’ strengths are independent, it is possible to relax the
assumption and consider competition and cooperation interactions among
them. We leave it as future work.




                                  31
Appendix A. Review of Woodroofe-Stein’s identity
    Stein (Stein, 1981) stated a simple lemma concerned with the expectation
with respect to a normal distribution. Woodroofe (1989) developed a version
of Stein’s identity concerning Eh(Z), the expectation of a function h(z) with
respect to a probability density of the form in (A.1) below. Weng and Lin
(2011) called this identity as Woodroofe-Stein’s identity.
    As the expression of Eh(Z) for a general h involves complex notation, for
the purpose of our theoretical justification, below we only state results about
the mean and the covariance matrix. To fix ideas, let Z = [Z1 , . . . , Zp ]T be
a p-dimensional random vector with the probability density

                                  Cϕp (z)f (z),                           (A.1)

where C is the normalizing constant and ϕp (z) is the density of a p-variate
standard normal variate. Suppose f is twice continuously differentiable.
Then,
                                   
                             ∇f (Z)
              E[Z] = E                ,                               (A.2)
                             f (Z)
                                  2      
                                  ∇ f (Z)
            E[Zi Zj ] = δij + E              , i, j = 1, . . . , p,   (A.3)
                                   f (Z) ij

where δij = 1 if i = j and 0 otherwise, and [·]ij indicates the (i, j) component
of a matrix.

Appendix B. Proof of Theorem 1
     We extend the results of Weng and Lin (2011) in two ways: one is to
define the team strength as a weighted sum of strengths, and the other is to
allow the skill to be updated after an updating period. The basic structure
of the proof is similar. So, below we only describe the main steps.
     Suppose there are m games played by k teams during the updating period.
Let Zi and Z̄iq be the normalized quantities of the random variables θi and
θiq , respectively; that is,

                            θi − µi                θiq − µiq
                     Zi =             and Z̄iq =             .            (B.1)
                               σi                      σiq


                                       32
From here, it is straightforward to derive the relation between Zi and Z̄iq :
                                        Pni
                             θi − µ i     q=1 αiq σiq Z̄iq
                        Zi =          =                    .           (B.2)
                                σi            σi
Let z = (z1 , ..., zk ) and z̄ = (z̄11 , ..., z̄1n1 , z̄21 , ..., z̄2n2 , ..., z̄k1 , ..., z̄knk ). So,

                                 (z1 , ..., zk ) = (z1 (z̄), ..., zk (z̄)).                          (B.3)

Suppose that team i appears in m games in the rating period and let D
denote the game outcomes. Let ℓl (θ) be the likelihood function for the lth
game outcome. By the relation between Zi and θi in (B.1) and the relation
between z and z̄ in (B.3), we can write ℓl (θ) = ℓl (θ(z)) = fl (z) = f¯l (z̄).
Assume that the m games are independent. Then, the likelihood function
based on these m games is
                                        m
                                        Y                   m
                                                            Y
                             f (z) =          fl (z) =            f¯l (z̄) = f¯(z̄).
                                        l=1                 l=1

    Some equations are needed. First, from the relation between Zi and Z̄iq
in (B.2), we have
                                              ∂zi      αiq σiq
                                                     =         ;
                                              ∂ z̄iq     σi

and together with chain rule and the relation fl (z) = f¯l (z̄), we obtain

                 ∂ f¯l (z̄)   ∂zi ∂ f¯l (z̄)   ∂zi ∂fl (z)   αiq σiq ∂fl (z)
                            =                =             =                 ,                       (B.4)
                  ∂ z̄iq      ∂ z̄iq ∂zi       ∂ z̄iq ∂zi      σi     ∂zi

                                                                2
                                  ∂ f¯l2 (z̄)                        ∂fl2 (z)
                                                  
                                                      αiq σiq
                                              =                               .                      (B.5)
                                    ∂ z̄ 2iq            σi            ∂zi2
Moreover, by straightforward calculation, we have
                                                  m
                       ∂ log f (z)   ∂f (z)/∂zi X ∂fl (z)/∂zi
                                   =           =              ,
                           ∂zi          f (z)    l=1
                                                     f l (z)
                                                        m
                       ∂ log f¯(z̄)   ∂ f¯(z̄)/∂ z̄iq X ∂ f¯l (z̄)/∂ z̄iq
                                    =                =                    ,
                          ∂ z̄iq           f¯(z̄)      l=1
                                                              f¯l (z̄)


                                                       33
                            m                         m
                                                                        !2
            ∂ 2 log f (z) X ∂ 2 fℓ (z)/∂zi2           X ∂fℓ (z)/∂zi
                         =                  −                                ,
                 ∂zi2      ℓ=1
                                 fℓ (z)               ℓ=1
                                                               fℓ (z)
                                                                            !2
            ∂ 2 log f¯(z̄) X ∂ 2 f¯ℓ (z̄)/∂ z̄iq
                             m                        m
                                              2       X ∂ f¯ℓ (z̄)/∂ z̄iq
                          =          ¯ℓ (z̄)     −                               .
                     2
                 ∂ z̄iq     ℓ=1
                                   f                   ℓ=1
                                                             f¯ℓ (z̄)

From these, we can establish (12a) and (12b).
   We note that if a player joins more than one team during the updating
period, say team i and team j, then the application of chain rule in the first
equality of (B.4) should contain not only ∂ f¯ℓ (z̄)/∂zi , but also ∂ f¯ℓ (z̄)/∂zj ;
and similarity for (B.5).

Appendix C. Proof of Proposition 1
   From Algorithm 2, the win probability has the form
                                                1
                               p̂ij =                      .
                                        1 + e−b(µi −µj )
So, the win probability of team i over team j depends on strengths only
                                                                   ave(t)      sum(t)
through the strength difference between the two teams. Let ζr             and ζr
denote the mean strength of player r after the update of the t-th match, using
the average and the sum-up approaches, respectively. Let R and S be two
competing teams, where R consists of players (r1 , ..., rn ) and S consists of
players (s1 , ..., sn ). It suffices to show that the strength difference between
any two competing teams is the same for both the average and the sum-
up approaches. Recall from Section 3.2.2, for the sum-up approach and the
average approach, we have
                                   1
                    µ′iq = µiq +      Ωi   and µ′iq = µiq + Ωi ,                     (C.1)
                                   ni
                    ave(t)       sum(t)
respectively. Let ar    and ar       be the total adjustment to player r after
the update of the first t matches, with the average and the sum-up ap-
                               ave(t)     sum(t)
proaches, respectively. Then, ar      = nar      ; hence,

                               ζrave(t) = µ0 + aave(t)
                                                r      ,                             (C.2)


                                           34
                                                         ave(t)
                           sum(t)         sum(t)        ar
                          ζr      = µ0 + ar      = µ0 +         .                                 (C.3)
                                                                    n
                                                                                            ave(t)
Particularly, if player r has not played in the first t matches, then ar = 0.
Now, by (C.2), the strength difference between R and S with the average
approach is
             1 ave(t)                   1 ave(t)
                      + ... + ζrave(t)                            ave(t)
                                                                         
               ζr1               n
                                        −      ζs      +  ... + ζs n
             n                              n 1
             1
            = (aave  (t)
                         + ... + (aave  (t)
                                            − (aave  (t)
                                                         − ... − (aave     (t)
                                                                               
                 r1 )               r2 )         s1 )                sn )        ,                (C.4)
             n
and by (C.3), the strength difference between R and S with the sum-up
approach is
            ζrsum(t)           sum(t)          sum(t)           sum(t)
                                                                      
               1
                     + ... + ζrn        −    ζs1      + ... + ζsn

        = (ar1 ) /n + ... + (arn ) /n − (as1 ) /n − (aave
               ave (t)               ave (t)          ave (t)              (t)
                                                                               
                                                                       sn ) /n ,

which equals to (C.4). Thus, the strength differences based on the average
and the sum-up approaches are the same. This completes the proof.

Appendix D. Proof of Proposition 2
   For the Glicko system,the estimated win probabilities with the average
and the sum-up approaches can be written as
                              1                                                   1
p̂ave
  ij =            −g((σjave )2 )(µave ave       ,    p̂sum
                                                       ij  =            −g((σjsum )2 )(µsum −µsum
                                                                                                          .
         1 + 10                   i −µj )/400                  1 + 10                   i     j   )/400

                                                                                                 (D.1)
At the beginning of the first updating period, we have µave
                                                          i   = µavej  and µsum
                                                                             i   =
  sum          ave      sum
µj ; Phence p̂ij = p̂ij = 1/2. Further, recall that the team variance is
σi2 = nq=1i   2 2
            αiq σiq , where n1 = n2 = n. So, with the average strength, we
have αiq = 1/n for all q and (σiave )2 = nq=1 (1/n)2 (σiq
                                                       ave 2
                                        P
                                                          ) ; and with the total
                                               sum 2
                                                         Pn        sum 2
strength, we have αiq = 1 for all q and (σi ) =             q=1 (σiq ) ; together
                                                  ave       sum
with the assumed initial standard deviations σiq      = nσiq    , the initial team
variances are
                n
                X                       n
                                        X                               n
                                                                        X
  (σiave )2 =             2   ave 2
                      (1/n )(σiq ) =                 2 sum 2
                                              (1/n )(nσiq ) =                   sum 2
                                                                              (σiq ) = (σisum )2 .
                q=1                     q=1                             q=1
                                                                                                 (D.2)

                                                    35
With p̂ave
        ij  = p̂sum      ave 2
                ij , (σi ) = (σi
                                        sum 2
                                           ) , and the formulas of Ωi and ∆i in
Algorithm 3, we have Ωi = Ωi and ∆ave
                           ave      sum
                                                i   = ∆sum i   .
    To show that p̂ave
                    ij  =  p̂ sum
                              ij  for  the subsequent     updating   periods, it suffices
to show that, after strength adjustment, the average strength and the to-
tal strength approaches still have the same strength difference between two
competing teams and the same team variance; that is, (σiave )2 = (σisum )2 and
µave
  i  − µave
         j  = µsum
                i    − µsum
                         j     . To see it, first, after updating strength, the ad-
justment to µiq is αiq (σiq /σi )2 Ωi . So, for the average approach and the total
                                              ave
approach, such adjustments are (1/n)(σiq          /σiave )2 Ωave
                                                             i
                                                                       sum
                                                                 and (σiq  /σisum )2 Ωsum
                                                                                      i   ,
respectively, where
          ave
   (1/n)(σiq  /σiave )2 Ωave
                         i
                                       sum
                             = (1/n)(nσiq  /σisum )2 Ωsum
                                                      i
                                                               sum
                                                          = n(σiq  /σisum )2 Ωsum
                                                                              i   .
      ave(t)      sum(t)
Let ζr       and ζr       denote the mean strength of player r after the strength
update. Then, similar to the proof of Proposition 1, for two teams (r1 , ..., rn )
and (s1 , ..., sn ), we can obtain
                1 ave(t)                    1 ave(t)
                          + ... + ζrave(t)               + ... + ζsave(t)
                                                                          
                   ζr1               n
                                            −      ζs1              n
                n                             n
                  sum(t)          sum(t)
                                            − ζssum(t)           sum(t)
                                                                       
               = ζr1     + ... + ζrn             1
                                                       + ... + ζsn        ,

which implies that after strength adjustment we still have µave            i  − µave
                                                                                 j   =
 sum     sum
µi − µj . Next, from the individual variance update formula in step 3(b)
of Algorithm 3, we have
                                      (1/n)2 (σiqave 2
                                                    ) ave
                                                          
            ave 2 ′      ave 2
        ((σiq ) ) = (σiq ) 1 −                         ∆i     + (ν ave )2
                                         (σiave )2
                                        (1/n)2 (nσiq sum 2
                                                        ) sum
                                                               
                           sum 2
                    = (nσiq ) 1 −               sum 2
                                                           ∆i      + (nν sum )2
                                            (σi )
                                              sum 2
                                           (σiq    ) sum
                                                                       
                       2       sum 2                              sum 2
                    = n (σiq ) 1 − sum 2 ∆i                   + (ν )
                                           (σi )
                             sum 2 ′
                    = n2 ((σiq   ) );
         ave ′     sum ′
hence (σiq  ) = n(σiq ) . Now, with similar derivation as (D.2), we obtain
       ave 2    sum 2
that (σi ) = (σi ) after strength adjustment. This completes the proof.

References
Agresti, A. (2002). Categorical Data Analysis (2nd ed.). Wiley-Interscience.

                                            36
Bradley, R. and M. Terry (1952). The rank analysis of incomplete block
  designs: I. the method of paired comparisons. Biometrika 39, 324–345.

Dangauthier, P., R. Herbrich, T. Minka, and T. Graepel (2007). TrueSkill
 Through Time: Revisiting the History of Chess Advances in Neural Infor-
 mation Processing Systems 20.

Dietterich, T. G. (1998). Approximate statistical tests for comparing super-
  vised classification learning algorithms. Neural computation 10 (7), 1895–
  1923.

Elo, A. E. (1978). The rating of chessplayers, past and present. Arco Pub..

Glickman, M. E. (1999). Parameter estimation in large dynamic paired com-
  parison experiments. Applied Statistics 48 (3), 377–394.

Glickman, M. E. (2001). Dynamic paired comparison models with stochastic
  variances. Journal of Applied Statistics 28 (6), 673–689.

Glickman, M. E., J. Hennessy, and A. Bent (2018). A comparison of rating
  systems for competitive women’s beach volleyball. Statistica Applicata-
  Italian Journal of Applied Statistics (2), 233–254.

Herbrich, R., T. Minka, and T. Graepel (2006). TrueSkillTM : A Bayesian
  skill rating system. Advances in Neural Information Processing Systems
  19.

Huang, T.-K., R. C. Weng, and C.-J. Lin (2004). A generalized Bradley-
 Terry model: From group competition to individual skill. Advances in
 Neural Information Processing Systems 17.

Huang, T.-K., R. C. Weng, and C.-J. Lin (2006). Generalized Bradley-Terry
 models and multi-class probability estimates. Journal of Machine Learning
 Research 7, 85–115.

Ingram, M. (2021). How to extend Elo: a Bayesian perspective. Journal of
  Quantitative Analysis in Sports 17 (3), 203–219.

James, W. and C. Stein (1961). Estimation with quadratic loss. In Proc.
  Fourth Berkeley Symp. Math. Statist. Prob., Volume 1, pp. 361–379.



                                    37
Kovalchik, S. (2020). Extension of the elo rating system to margin of victory.
  International Journal of Forecasting 36 (4), 1329–1341.

Menke, J. E. and T. R. Martinez (2008). A Bradley-Terry artificial neu-
 ral network model for individual ratings in group competitions. Neural
 Computing and Applications 17, 175–186.

Minka, T., R. Cleven, and Y. Zaykov (2018). Trueskill 2: An improved
 bayesian skill rating system Technical Report.

Nikolenko, S. and Sirotkin, A. (2011). A new bayesian rating system for
  team competitions. Proceedings of the 28th International Conference on
  Machine Learning (ICML-11) , 601–608

Stefani, R. (2011). The methodology of officially recognized international
  sports rating systems. Journal of Quantitative Analysis in Sports 7 (4).

Stein, C. (1981). Estimation of the mean of a multivariate normal distribu-
  tion. Annals of Statistics 9, 1135–1151.

Stephenson, A., and Sonas, J. (2016). PlayerRatings: Dynamic Updating
  Methods for Player Ratings Estimation. URL https://cran.r-project.
  org/web/packages/PlayerRatings/index.html. R pakcage version 1.1-
  0.

Weng, R. C. and C.-J. Lin (2011). A Bayesian approximation method for
 online ranking. Journal of Machine Learning Research 12, 267–300.

Woodroofe, M. (1989). Very weak expansions for sequentially designed ex-
 periments: linear models. Annals of Statistics 17, 1087–1102.




                                     38
