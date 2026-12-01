<!-- source: library/preprints/arXiv/2026/2026 - Structural pressure networks and the collective resolution of high-pressing sequences in football - Song et al.pdf -->
<!-- item: https://arxiv.org/abs/2611.39934 -->
<!-- authors: Youcheng Song, Maddalena Torricelli, Brennan Klein -->
<!-- machine conversion from the stored PDF via pdftotext, 2026-12-01; equations, tables and figures are NOT preserved - consult the PDF for those -->

# Structural pressure networks and the collective resolution of high-pressing sequences in football

                                                            Structural pressure networks and the collective
                                                            resolution of high-pressing sequences in football
                                                            Youcheng Song1,2 , Maddalena Torricelli2 , and Brennan Klein∗2,3,4,5
arXiv:2611.39934v1 [physics.soc-ph] 29 Nov 2026




                                                            1
                                                              Department of Statistics, University of Illinois Urbana-Champaign, Urbana, Illinois, USA
                                                                 2
                                                                   Network Science Institute, Northeastern University, Boston, Massachusetts, USA
                                                          3
                                                            Department of Communication Studies, Northeastern University, Boston, Massachusetts, USA
                                                                   4
                                                                     Department of Physics, Northeastern University, Boston, Massachusetts, USA
                                                               5
                                                                 Institute for Experiential AI, Northeastern University, Boston, Massachusetts, USA


                                                                                             December 1, 2026


                                                                                                    Abstract
                                                                 In football, whether a high press succeeds depends on more than just the defender
                                                            closing down the ball carrier. Here, we represent each high-pressure event as a structural
                                                            pressure network, a graph-based representation that captures pressure on the carrier
                                                            and possible receivers, passing lanes, player space, and overall team shape. We use
                                                            features of these networks to predict whether a press ends in success, failure, or neither,
                                                            fitting the model to events from 1.2 million pressing sequences in 9,220 league matches.
                                                            At the onset of a pressing sequence, the model distinguishes successful presses from
                                                            other outcomes. Averaging the difference between the model’s predicted probabilities
                                                            of success and failure over a team’s presses in a season can define an expected press
                                                            value—how promising a team’s presses are, on average, when they begin—which is
                                                            positively correlated with expected-goal difference per match in each of the 29 league-
                                                            seasons. Lastly, this framework permits counterfactual positioning experiments in which
                                                            we move one pressing player slightly and examine how a related model’s prediction
                                                            changes. More broadly, information about the collective arrangement of players (i.e.,
                                                            the network) can help us understand pressing across football.


                                                  1         Introduction
                                                  In football, the team without the ball often tries to win it back by pressing, closing down the
                                                  player in possession to force a turnover or at least to stop the attack from developing [1, 2].
                                                  When a team presses high, it tries to win the ball back near its opponent’s goal, and whether
                                                      ∗
                                                          b.klein@northeastern.edu


                                                                                                        1
a press succeeds depends on more than just the defender closing down the ball carrier [2,
3]. It also depends on where that defender’s teammates are, i.e., which receivers they mark,
which passing lanes they close, and how much space they leave the opponent to play into [4,
5, 3]. A teammate who cuts off a forward pass, for example, can force the carrier to play
backward even when the pressing team does not regain possession. And while a fan or analyst
watching the play may see how that teammate’s positioning shaped the carrier’s decision, it
is less clear how to quantify that contribution when the forward pass was never attempted.
    The simplest measures of pressing come from event data, which record when and where
attacking actions (e.g., passes, carries, shots, and dribbles) and defensive actions (e.g., tackles,
interceptions, and clearances) take place. Hudl StatsBomb, for instance, records “pressure” as
a separate event when a defender closes down the player on the ball, identifying the defender
and logging where the pressure began and how long it lasted [6]. Event data of this kind
can be used both to study trends in how teams play under pressure and to develop metrics
and models of how they press their opponents. A recent study of ten top-flight men’s and
women’s competitions found that the number of passes completed under pressure per match
rose between 2020 and 2025 [7]. From the defending team’s perspective, a common measure
of pressing intensity is passes per defensive action, which counts how many passes a team
allows its opponent in a given area of the pitch for each defensive action it takes there [8]. The
VPEP model (Valuing Pressure decisions by Estimating Probabilities) goes a step further,
using recorded pressure events to estimate how a decision to press changes the team’s chances
of recovering the ball and its risk of conceding a shot [1].
    To understand how the players supporting a press constrain or enable the options available
to the ball carrier, we also need to know where those players are as the press unfolds. Tracking
data record every player’s position several times a second, making it possible to estimate how
much pressure a defender puts on a potential receiver before the carrier attempts a pass [9,
2]. Across the pitch, these estimates can describe how intensely each defender presses each
attacker [8] or, for example, how pressure is distributed across the team in possession [10].
Tracking data have also been used to predict whether the pressing team will regain the ball [3]
and to examine how the likelihood of regaining the ball changes when one defender is moved
to a different position in the model while the other players are held fixed [11].
    Broadcast frames offer a middle ground between event data and tracking data. In its
StatsBomb 360 data, Hudl uses a shared event ID to link a snapshot from the television
broadcast to the corresponding event record. This frame then provides the position and team
of each player in the camera’s view at that moment, which can be combined with the event
record that identifies who performed the action, what they did, and other associated event
metadata [12]. Researchers have used StatsBomb 360 data to study how teams disrupt an
opponent’s build-up [4], evaluate team defense from the positions of the visible players [13],
estimate individual players’ contributions to a press [5], and compare defenders’ observed
positions with counterfactual alternatives [14]. Because a frame shows several players at the
same moment, we can also represent those players as nodes in a network and use links to
describe the relationships among them. In football, networks have been used to characterize
teams’ passing structures [15, 16, 17] and to describe team shape in terms of players’ spatial


                                                 2
connectivity on the pitch [18]. Researchers have also built networks directly from broadcast
frames to study when teams concede goals [19] and which teammate receives a pass [20].
    Here, we ask what the network configuration of the two teams can tell us about how a
pressing sequence will end. To describe that configuration, we represent the players visible in
a broadcast frame as nodes in a structural pressure network. We use two types of links to
connect players in this network: 1) passing links, which trace the lanes from the ball carrier
to teammates who could receive a pass, and 2) pressure links, which describe how much
pressure the defending players apply to the carrier and potential receivers. We also measure
how much space is available to each player and describe each team’s shape by identifying
which teammates are adjacent on the pitch and how far apart they are [18]. To test how
much this collective information adds to our ability to predict the outcome of a press, we
compare a model based on the carrier’s position, recent play, and direct pressure on the ball
with one that also accounts for the arrangement of the surrounding players. We then use the
full model to measure how promising a team’s presses are, on average, when they begin, and
examine how this expected press value relates to expected-goal difference per match. Finally,
we use a similar model to estimate how the chance of regaining the ball would change if
the player closing down the carrier were in a slightly different position when they applied
pressure. For each press, we compare the predicted regain probability at the player’s true
observed position with the mean across nearby alternatives; the average difference across a
player’s presses can then serve as a proxy for the effectiveness of their positioning. In sum,
the network lets us evaluate pressing as a collective effort, using the arrangement of both
teams to better predict how a press will end and assess how well the player closing down the
ball is positioned.


2     Results
2.1    The press as a network
We construct a structural pressure network for each high-pressure event using the positions of
the ball carrier and the other players visible in the associated StatsBomb 360 frame (Fig. 1a).
We call a pass, carry, or dribble a high-pressure event when a player makes it in their team’s
own half under close pressure from an opponent. A pressing sequence consists of one or more
such events during a continuous spell of pressure on the same team, with at most five seconds
between the end of one event and the start of the next (Section 4.2).
     The network combines four representations of the same spatial configuration (Fig. 1b,c).
(i) Pressure links connect pressing outfield players to the ball carrier and possible receivers,
with larger weights for closer opponents. (ii) Passing links connect the carrier to possible
receivers, with weights that decrease with passing distance and obstruction by pressing players.
(iii) Voronoi cells describe the space closest to each player within the observed area. (iv) A
shape graph for each team connects neighboring teammates and describes the spacing between
them [18]. Together, these representations describe how pressure on the ball relates to the
passing options and open space around it.


                                               3
    (a) High-press situation                 (b) Network layers                     (c) Structural Pressure Network   (d) Prediction
                                                     Pressure         Passing                                               SPN instances
       Ball carrier




                                 Closest
                                 presser


                                                                                                                          Network features
                                                Player space        Team shape




                                                                                                                              XGBoost
         StatsBomb 360
         observed area



                                                                                                                      Psuccess Pneither Pfailure
                      Attack →
                                           Carrier        Team in possession       Pressing team   Goalkeeper


Figure 1: Constructing and using structural pressure networks. (a) Schematic of
a high-press situation within the StatsBomb 360 broadcast frame observed area. (b) Four
representations of the same situation: pressure links, passing options, player space (Voronoi
cells), and team shape graph [18]. (c) These layers combine into a structural pressure network.
(d) Features extracted from individual networks enter an XGBoost classifier, which estimates
the probabilities that a pressing sequence will end in success, neither, or failure.


    We extract features from each network, including the total pressure on the carrier, the
number of open passing options, how evenly pressure is spread across the carrier and possible
receivers, and how much space is available to players ahead of the ball. For each high-pressure
event, we calculate 26 model inputs. Nine describe the carrier’s location, recent play, and
direct pressure on the ball. The other 17 describe passing options, the distribution of pressure
across the carrier and possible receivers, player space, and team shape. Two presses can put
similar pressure on the carrier, for example, while only one leaves an open forward pass to a
teammate under little pressure. We use these inputs to fit a single gradient-boosted classifier
(XGBoost) across five leagues (Fig. 1d). Each event supplies one training example, labeled
with the eventual outcome of its pressing sequence.
    The classifier estimates the probabilities that a pressing sequence ends in success, failure,
or neither. A sequence ends in success when the pressing team regains possession or wins a
favorable stoppage. Failure includes the opponent escaping the press or the pressing team
committing a foul. Neither describes a resolved sequence in which the opponent retains
possession without escaping, such as a return to its goalkeeper or a retained throw-in. We
excluded sequences whose outcome could not be determined. We evaluate predictions at
sequence onset, using the first high-pressure event to predict the sequence’s eventual outcome.

2.2      Predicting the resolution of pressing sequences
At the onset of a pressing sequence, the model distinguishes sequences that go on to succeed
from those ending in failure or neither (Fig. 2a). We fitted the classifier to events from
1,245,248 sequences across 9,220 matches in 24 men’s league-seasons of the Premier League,

                                                                               4
   (a) Prediction accuracy                          (b) Feature contributions                        (c) Collective features
   Cross-validation Chance                                  Carrier position                         Fitting pool
         Fitting pool                       Pressure spread across targets                                    EPL
   Outside leagues: 2025/26                         Incoming-ball direction                               La Liga
                  EPL                                                                                Bundesliga
              La Liga                                 Distance to touchline
         Bundesliga                                                                                       Serie A
                                            Uncrossed shape-graph outlets
              Serie A                                                                                     Ligue 1
                                                Best forward-receiver relief
              Ligue 1                                                                                 Euro 2020
   Outside tournaments                           Change in carrier position                           Euro 2024
          Euro 2020                                     Pressure on carrier                             WC 2022
          Euro 2024                            Best forward passing option
            WC 2022                                                                                     WC 2026
                                              Recent opponent possession                Collective        Outside
            WC 2026                                                                     Other              pooled
                     0.5 0.65 0.7 0.75 0.8                                 0.0     0.1      0.2                  0.0     0.02 0.04
                       Success AUC at onset                                    Mean |SHAP value|                  Log-loss reduction

Figure 2: Predicting the resolution of pressing sequences. (a) Success AUC at
sequence onset in cross-validation and nine outside datasets. The dashed line marks cross-
validated performance. (b) The ten features with the largest mean absolute TreeSHAP
contributions at sequence onset in the nine outside datasets, colored by feature group. (c)
Reduction in onset log loss when collective network features are added to the matched
comparison model. Positive values indicate that the collective network features improve the
model. Error bars show 95% match-bootstrap intervals.


La Liga, Bundesliga, Serie A, and Major League Soccer (MLS). In five-fold cross-validation,
keeping whole matches together, the area under the receiver operating characteristic curve
(AUC) for success at onset was 0.709 (95% match-bootstrap interval 0.708–0.710). We then
applied the fitted model without refitting to 314,030 sequences from 2,006 matches in five
outside league-seasons and four international tournaments. AUCs ranged from 0.720 to 0.733
in the five league-seasons and from 0.714 in the 2022 World Cup to 0.750 in Euro 2020.
Across the five outside league-seasons, presses succeeded more often and failed less often than
the model predicted, so the predicted difference between the success and failure rates was 8.7
percentage points below the observed difference (Supplementary Section C.3).
    To examine which inputs contributed most to the model’s predictions, we used Tree-
SHAP [21] to estimate each input’s contribution to the three outcome scores at sequence onset.
For each input, we averaged the absolute contributions across outcomes and all 314,030 onsets
in the nine outside datasets (Fig. 2b). The carrier’s position along the pitch contributed most
on average, followed by how evenly pressure was distributed across the carrier and possible
receivers and then by the direction from which the ball had arrived. Four of the ten leading
inputs were collective features, including the number of passing lanes to outfield teammates
that crossed no edge of the pressing team’s shape graph and a measure that combined the
openness of a forward passing lane with how little pressure its receiver faced.
    To test how much information about the surrounding players added to prediction, we
compared the full model with a model fitted to the same events using only the nine inputs
describing the carrier’s location, recent play, and direct pressure on the ball. We compared
their predictions at onset using log loss, which penalizes a model more heavily if it assigns low


                                                                     5
                                  (a) Premier League 2025/26                                                                     (b) Across league-seasons
                                               ρ = 0.67 (95% CI 0.28–0.87)
   Expected-goal difference per match
                                         1.0                                              ARS




                                                                                                               Spearman ρ with xG difference
                                                                                                         MCI                                   0.75

                                         0.5                            MUN
                                                                          CHE          BHA
                                                                CRY BRE                                                                        0.50
                                                                          LIV
                                                              BOU             NEW
                                         0.0
                                                            FUL
                                                                       AVL LEE
                                                                NFO                                                                            0.25
                                                            EVE       SUN TOT
                                        −0.5               WHU
                                                     WOL
                                                                                                                                               0.00
                                                                                                                                                         EPL 2025/26
                                        −1.0                      BUR
                                                                                                                                                         Overall median: 0.52

                                                       −0.02            0.00       0.02          0.04                                                 Fitting pool     Outside
                                                        Expected press value (relative to league mean)                                                24 seasons      5 seasons



Figure 3: Expected press value and team performance. (a) Expected press value,
centered on the league-season mean, versus expected-goal difference per match for Premier
League teams in 2025/26. The line shows a least-squares fit, and the annotation gives
Spearman’s ρ and its approximate 95% interval. (b) Within-season correlations across 29
league-seasons. Each point represents one league-season. Crimson circles identify fitting-pool
seasons and light-blue diamonds identify outside seasons. The outlined diamond highlights
Premier League 2025/26, and the horizontal line marks the overall median.

probability to an outcome that actually follows. Adding the 17 collective features reduced log
loss from 0.970 to 0.943 in cross-validation and from 0.996 to 0.967 across the pooled outside
datasets, relative reductions of 2.7% and 2.9%, respectively (Fig. 2c). The full model improved
predictions in each of the nine outside datasets, with all nine paired 95% match-bootstrap
intervals for the reduction in log loss above zero.

2.3                                       Expected press value and team performance
We use the model’s predictions to summarize how promising a team’s presses are, on average,
when they begin. For each pressing sequence, we subtract the predicted probability of failure
from the predicted probability of success at onset. Averaging these differences over team t’s
eligible presses in a league-season gives its expected press value,
                                                                                          1 X +
                                                                                                 ps − p −                                                                         (1)
                                                                                                          
                                                                                Vt =                    s ,
                                                                                          Nt s∈S
                                                                                                 t


where St contains the team’s Nt eligible pressing sequences, and p+ s and ps are the predicted
                                                                            −

probabilities of success and failure at the onset of sequence s. Each press contributes equally
to the team’s average. For Fig. 3a, we center each team’s expected press value by subtracting
the mean success-minus-failure prediction across all eligible presses in its league-season. A
team to the right of zero therefore began its presses in situations the model rated more
favorably than the league-season average.

                                                                                                 6
    To assess how expected press value relates to team performance, we compared it with
expected-goal difference per match within each league-season. We calculated expected-goal
difference per match by subtracting a team’s expected goals conceded from its expected goals
created and dividing by matches played. Then for the 24 fitting-pool seasons, we scored
each press with a classifier trained on other matches. For the five outside seasons, we used
the classifier trained on all 24 seasons. In the Premier League in 2025/26, Spearman’s rank
correlation was ρ = 0.67 (approximate 95% interval 0.28–0.87, Fig. 3a). The correlation was
positive in all 29 league-seasons (median ρ = 0.52, range 0.16–0.81, Fig. 3b). Approximate
95% intervals excluded zero in 17 seasons.
    Within a league-season, teams with higher expected-goal difference tended to begin
their presses in situations the model rated more favorably. Complete season estimates and
comparisons with points per match are reported in Supplementary Section D.

2.4    Counterfactual positioning experiments
We next asked how the predicted chance of regaining the ball would change if the defender
closing down the carrier had applied pressure from a slightly different position (Fig. 4a).
For this analysis, we used recorded StatsBomb pressure events, which identify the defender
applying pressure. We fitted a separate classifier to 20,293 eligible pressure events in the
2025/26 Premier League to predict whether the pressing team would regain controlled
possession in play within five seconds. We used the 8,607 events that met our high-press
criteria for the positioning experiment.
    For each high press, we sampled 64 candidate positions between 0.5 and 2 meters from the
presser’s observed location (Fig. 4a). At each valid alternative, we moved the presser, held
the other players and the preceding play fixed, and rebuilt the structural pressure network.
We scored the observed position and its alternatives with the same classifier, fitted with that
match held out. We define model-based position quality as the predicted regain probability at
the observed position minus the mean across its valid alternatives, expressed in percentage
points. A positive value means that, given how the play had developed, the model rated the
presser’s observed position more favorably than the nearby alternatives on average.
    Across the 8,607 eligible high presses, the pressing team regained controlled possession
within five seconds in 17.1% of cases. The predicted regain probability at the presser’s
observed position exceeded the mean across its nearby alternatives in 55.2% of presses, with
an average difference of 0.39 percentage points across all presses. Giving each eligible press
equal weight, mean position quality was positive for all 20 clubs, ranging from 0.20 to 0.51
percentage points. Clubs with higher mean position quality tended to finish the season with
more points (Spearman’s ρ = 0.58, 95% fixture-bootstrap interval [−0.03, 0.64], Fig. 4b).
    Among the 181 players with at least 15 eligible high presses and at least 1,350 Premier
League minutes, Jayden Bogle had the highest mean position quality (Fig. 4c). Across his 22
eligible presses, the model assigned his observed positions a regain probability 1.67 percentage
points higher than that of his nearby alternatives on average (95% fixture-bootstrap interval
[0.87, 2.60]). Adrien Truffert followed at 1.53 percentage points across 18 presses and Rodri
at 1.48 across 16. See Supplementary Table A8 for full player results.

                                               7
                      (a) Counterfactual positioning experiment
                                                                                                                                       For each valid alternative



                                                                                                                                             Rebuild network
                                                                                                    Sample alternative
                                                                                                    pressing locations
                                   Ball carrier


                                                                                                                                                  Apply model


                                                    Presser                                                      0.5m


                                                                                                                                     Compare regain probabilities

                                                                                                                    2m



                                                             Carrier             Team in possession           Pressing team           Alternative position


                      (b) High presses and season points                                                                            (c) Highest player scores
                                  90   ρ = 0.58 (95% CI −0.03 to 0.64)                                              Jayden Bogle (Leeds)     1                                    1.67
                                                                                          ARS
    Season points (EPL 2025/26)




                                  80                                                              MCI      Adrien Truffert (Bournemouth)     2                                    1.53

                                                                           MUN                                           Rodri (Man City)    3                                    1.48
                                  70
                                                               AVL                                               Luke Shaw (Man United)      4                                    1.45
                                                                                    LIV
                                  60                                 CHE BHA
                                                                                          BOU                     Mats Wieffer (Brighton)    5                                    1.41
                                                          SUN        NEW            BRE
                                  50                    EVE                                                        Lewis Hall (Newcastle)    6                                    1.35
                                                                                   FUL
                                                                         LEE
                                         TOT                   CRY                                             Vitalii Mykolenko (Everton)   7                                    1.33
                                  40                                   NFO   WHU
                                                                                                               Wilson Isidor (Sunderland)    8                                    1.15
                                  30
                                                                                                                  Sander Berge (Fulham)      9                                    1.12
                                                              BUR
                                  20                                   WOL                                       Jurriën Timber (Arsenal) 10                                      1.10

                                       0.2             0.3                 0.4              0.5                                                  0.0     0.5     1.0      1.5
                                             Club mean regain probability difference (pp)                                                        Regain probability difference (pp)



Figure 4: Model-based position quality during Premier League high presses. (a)
Schematic of the counterfactual positioning experiment. We move the recorded presser to
nearby positions while holding the other players fixed. At each valid alternative, we rebuild
the structural pressure network and predict the probability of a controlled regain within five
seconds. Position quality is the predicted regain probability at the observed position minus
the mean across valid alternatives, expressed in percentage points. (b) Correlation between
club mean position quality and the 2025/26 season points for all 20 Premier League clubs.
(c) The ten highest player means among the 181 players with at least 15 eligible high presses
and at least 1,350 Premier League minutes (15 full-match equivalents) that season.


3                                 Discussion
We developed a model that estimates, at the start of a high press, whether the pressing
sequence will end in success, failure, or neither, building on earlier work that used player
positions to measure pressure on potential receivers [2] and predict whether the pressing team
would regain the ball [3]. Fitted to 1.2 million pressing sequences from five top-flight men’s
leagues, our model distinguished successful presses from other outcomes in cross-validation
(AUC of 0.709) and when applied without refitting to five outside league-seasons and four


                                                                                                          8
international tournaments (AUCs from 0.714 to 0.750). Information about the network
arrangement of the surrounding players, e.g., passing options the carrier never used, improved
these predictions beyond the carrier’s location, recent play, and direct pressure on the ball.
Adding these collective features from our structural pressure networks reduced onset log
loss in each of the nine outside datasets, with a 2.9% reduction across the pooled outside
data—evidence that the collective arrangement of off-ball players helps predict how a press
will end. While it may seem obvious that off-ball positioning matters to a press, representing
both teams in a network gives us a way to begin quantifying what the surrounding players
contribute beyond the defender closing down the ball.
    At the start of each pressing sequence, our model estimates how likely the press is to
succeed and how likely it is to fail. Averaging the difference between these two probabilities
over all of a team’s pressing sequences across a given season gives its expected press value, a
measure we introduced to quantify how promising the team’s presses are when they begin.
This complements measures of pressing intensity, such as passes per defensive action [8],
because a team can press infrequently and still choose favorable moments to do so. We
found that teams with higher expected press value also tended to have a higher expected-goal
difference per match, which is encouraging for a measure calculated before the outcome of
each press is known. Teams with higher expected-goal difference also tended to begin their
presses closer to the opponent’s goal (Supplementary Section D). Expected press value reflects
where a team’s presses begin on the pitch as well as the arrangement of players around the
ball. Because the measure captures both, it lets a coaching staff compare presses that begin
in similar areas on the pitch but are set up differently, then estimate how a novel player
network arrangement could change the chance of success.
    The network can also be used to evaluate the positioning of the player closing down the
ball. We fitted an additional model that predicts the probability that the pressing team
will regain possession within five seconds of a press. Following earlier studies that moved
a defender and recalculated a model’s output [14, 11], we used the predicted chance of a
regain at the presser’s observed position as a baseline and compared it with the average
across alternate positions 0.5–2 meters away. These small changes in the presser’s location
can qualitatively change the situation, for instance by adding pressure on the ball or opening
a passing lane the presser had been blocking. As such, we rebuilt the structural pressure
network at each alternative position, ran each counterfactual network through the model, and
recorded the predicted regain probability. Across the eligible Premier League high presses,
17.1% of which ended in a controlled regain, players’ observed positions had a predicted
regain probability 0.39 percentage points higher, on average, than the nearby alternatives.
If a player’s observed positions score above the nearby alternatives on average, this may
reflect strong positional awareness; averaging this difference over each player’s presses gives a
ranking of players by the model’s assessment of their positioning, an interpretable measure
that analysts could use to identify positionally sound players for recruitment or to work on
positioning in training.
    More topically, we used the 2026 men’s World Cup to examine pressing efficiency and
individual positioning in a tournament setting (Table 1), finding qualitatively reasonable player


                                               9
Table 1: Pressing efficiency and position quality at the 2026 men’s World Cup.
Pressing efficiency is the mean first-to-last change in P (success) − P (failure) across linked
sequences, using a model fitted to the tournament. Position quality compares observed and
nearby alternative positions using the five 2025/26 Premier League regain models, applied
without refitting.

                     Pressing efficiency                               Position quality
Rank Player (team)              Sequences Score (pp)   Player (team)            High presses Score (pp)
   1   Elliot Anderson (ENG)            6    +41.36    Moisés Caicedo (ECU)                5     +1.86
   2   Agustín Canobbio (URU)           7    +40.53    Julián Álvarez (ARG)                6     +1.53
   3   Amine Gouiri (ALG)               5    +38.82    Dayot Upamecano (FRA)               5     +1.40
   4   Federico Viñas (URU)             5    +32.06    Rodri (ESP)                         6     +1.06
   5   Mikel Oyarzabal (ESP)            6    +27.66    Nathaniel Brown (GER)               5     +1.04
   6   Farès Chaïbi (ALG)               6    +26.81    Pedro Vite (ECU)                   10     +0.89
   7   Romano Schmid (AUT)              6    +25.19    Azzedine Ounahi (MAR)               6     +0.88
   8   Nathaniel Brown (GER)            5    +20.10    Breel Embolo (SUI)                  9     +0.87
   9   Azzedine Ounahi (MAR)            5    +17.88    Farès Chaïbi (ALG)                  8     +0.79
  10   Michael Olise (FRA)              7    +17.67    Eldor Shomurodov (UZB)              5     +0.74


rankings. The pressing-efficiency ranking is a player-level analogue of the team comparison
in Fig. 3a; for teams, we averaged the difference between the predicted probabilities of
success and failure at the start of their presses. For players, we used a sequence model fitted
to the tournament and averaged the change in that difference from the first event to the
last across the presses linked to each player (Supplementary Section C.4). England’s Elliot
Anderson ranked first among players with at least five linked sequences and at least 180
tournament minutes. Across the six pressing sequences linked to him, England’s predicted
chance of success rose by 19.12 percentage points on average from the first event to the last,
while its predicted chance of failure fell by 22.24 points. For positioning, we repeated the
counterfactual player comparison in Fig. 4c, applying our regain model to the tournament
without refitting. We compared the predicted chance of regaining the ball within five seconds
at each presser’s observed position with the average across nearby alternatives, and by this
measure, Moisés Caicedo ranked first among the players with at least five high presses and
who played at least 180 tournament minutes, followed by Julián Álvarez. Together, these
World Cup rankings illustrate two ways to use the arrangement of both teams to evaluate
a player’s role in a collective press. Across several league seasons, we could use the same
approach to examine how a player’s pressing varies against different opponents, with enough
matches to revisit situations that arise only a few times in a single tournament.
    Three limitations affect how these results should be used and suggest where the model
could be improved and extended. First, how closely the predicted probabilities match observed
outcomes varies across competitions: across the five outside league-seasons, the predicted
difference between the success and failure rates was 8.7 percentage points below the observed
difference, so expected press value is best compared between teams in the same league-season
(Supplementary Section C.3). Second, half a season provides too few high presses to separate


                                                  10
lasting positional habits from the particular situations a player faced; rankings before and
after January 1 agreed weakly (Spearman’s ρ = 0.07), but random splits of each player’s
own matches yielded a median correlation of only 0.13 (Supplementary Section E.5), so
testing persistence will require pooling multiple seasons. Third, our analyses cover only men’s
football. Since 2020, for example, the spatial structure and passing networks have changed
more in elite women’s football than in men’s on many measures [7], and in general, we may
not expect insights from models trained on men’s competitions to carry over directly to
women’s [22, 23]. Repeating the comparison of feature sets in women’s competitions would
show how much the collective features add in that setting.
    Moving forward, our experiments can be extended to the off-ball teammates who support
a press away from the ball. A broadcast frame shows where such a teammate stood if they
were in the camera’s view, but the event record names only the presser, so we evaluated
the presser’s position given where the teammates stood and left the contribution of any
named teammate unmeasured. With the presser held in place, we could move the teammate
covering a forward receiver and estimate how the predicted chance of a regain changes, as has
been illustrated with tracking data [11]. Tracking data would let us identify the teammate
across presses, follow how receivers moved as defenders closed on them, and see what triggers
teammates to cover certain passing lanes.
    Which outcome we ask the model to predict also matters; for example, a high press that
forces an opponent to play back to the goalkeeper may have done exactly what the pressing
team intended. In our sequence analyses, a press that ended with the opponent retaining
possession through a pass back to its goalkeeper counted as neither. The same networks
could be used to study which arrangements force play backward or prevent an opponent
from playing through the first line of pressure [4]. Ultimately, we hope this work encourages
others to try different predictors and to choose outcomes that reflect what a team is trying to
achieve. In each case, however, we argue that the network will continue to be an informative
mathematical syntax for capturing the complexity of football positional tactics, allowing us
to simultaneously value the player closing down the ball and the teammates covering the
next pass in the same model.


4     Methods & Data
4.1    Data and preprocessing
We used licensed Hudl StatsBomb event and 360 data from men’s competitions [12], where
event data records each action and the player who performed it, and the corresponding 360
frame gives the positions and teams of the players in the broadcast frame. We constructed
each network from the carrier’s location and the positions of the surrounding players visible
in that frame.
    We fitted the sequence classifier using matches from the Premier League, La Liga,
Bundesliga, and Serie A from 2020/21 through 2024/25 and Major League Soccer from
2021 through 2024. These 24 league-seasons contributed 2,562,468 high-pressure events in


                                              11
1,245,248 resolved pressing sequences from 9,220 matches. We evaluated the classifier without
refitting on nine outside datasets: the available 2025/26 matches from the four European
fitting leagues and Ligue 1, Euro 2020, Euro 2024, and the 2022 and 2026 World Cups.
Together they contributed 314,030 resolved sequences from 2,006 matches (Supplementary
Table A1).
    To recover the positions of the players at the time of a given action, we matched its event
record to the corresponding 360 frame by identifier. For approximately one third of the fitting
matches, the provider data came with frame identifiers that did not have a corresponding
event identifier, so we needed to use event order and the location of the player performing
the action to link the two records (Supplementary Section A.3). Note that none of the 2,006
outside matches required this extra step.
    For the counterfactual positioning experiments, we sampled alternative positions between
0.5 and 2 meters from the presser’s observed position. To measure those distances in meters,
we rescaled the provider’s 120 × 80 coordinate grid to a pitch measuring 105 × 68 meters. We
used this scale throughout and oriented the pitch so that increasing x always meant moving
toward the opponent’s goal from the perspective of the team in possession.

4.2    High-pressure events and sequence outcomes
To identify occasions when a team came under pressure in its own half, we considered its
passes, carries, and dribbles, excluding play patterns originating from free kicks, corners,
throw-ins, and kick-offs. At each candidate event, we calculated a pressure score from the
distances between the carrier and the visible opposing outfield players. The score also accounts
for the nearest pitch boundary, since it constrains the space into which the carrier can move.
We classified a candidate action as a high-pressure event if its pressure score exceeded 0.65
and at least one opposing outfield player was within 6.4 meters of the carrier (Supplementary
Section A.1).
    A press can continue as the ball gets passed between teammates. We grouped successive
high-pressure events for the same team in possession within the same period, allowing at
most five seconds between the end of one event and the start of the next. An intervening
on-ball action by the opponent, an observed release from pressure, an escape across halfway,
or a stoppage would end the sequence. A change in the provider’s possession identifier alone
did not end the sequence, since the possession identifier could change even between a player’s
carry and the pass they made immediately afterward. And finally, we refer to the first
qualifying event as the sequence’s onset.
    Starting at the final high-pressure event, we followed play until we could determine the
outcome or the period ended. A regain or favorable stoppage counted as success for the
pressing team. An escape by the opponent or a foul by the pressing team counted as failure.
If the opponent retained possession without escaping, the outcome was neither. We excluded
unresolved sequences. We also required an identifiable carrier and a network with at least
four players at every high-pressure event, so a sequence with a usable onset could still be
excluded if a later event could not be represented (Supplementary Sections A.2 and A.4).


                                              12
4.3    Structural pressure networks and features
For each high-pressure event, we used the visible players as nodes and constructed two types
of links (Fig. 1). Pressure links connect an opposing outfield player to the carrier or a possible
receiver, and their weight increases as the opponent gets closer. Passing links connect the
carrier to teammates who could receive the ball, and their weight decreases as the receiver
gets farther away and as an opposing outfielder stands closer to the line of the pass. We
measured the space available to each player using a Voronoi tessellation of the visible players’
locations (clipped to the part of the pitch visible in the frame). Each player’s cell is the area
that is closer to that player than to any other visible player. To describe team shape, we used
the shape graph of Brandes et al. [18], which connects each outfield player to neighboring
teammates. Four inputs to our model use the lengths of these links, whether a passing lane
crosses them, or whether an opponent stands on them.
     Our sequence classifier used 26 inputs. Nine described the carrier’s position, recent
play, and direct pressure on the ball. Direct pressure combined the contributions of the
visible opposing outfielders and, unlike the detection score in Section 4.2, excluded the pitch
boundary. The other 17 inputs described passing options, how pressure was spread across the
carrier and possible receivers, player space, and team shape. For example, one input combined
each forward passing link’s weight with the pressure on its receiver and kept the best option,
measuring how readily the carrier could reach a forward teammate under little pressure.
Inputs measuring change used differences from the preceding observation, without division
by elapsed time. Supplementary Section B defines all 26 inputs, including the preceding
observation used for each change and the handling of missing values.

4.4    Model fitting and onset evaluation
We fitted a three-outcome XGBoost classifier [24] across the five leagues. Each high-pressure
event supplied a training example labeled with its sequence’s eventual outcome. To give long
and short presses equal total weight, we assigned each event a weight of 1/n, where n is the
number of events in its sequence. We used XGBoost’s handling of missing inputs and applied
no additional weights to balance the outcomes. We selected the tree settings on a validation
subset of the fitting pool and retained them across evaluation fits (Supplementary Section C).
    We evaluated one prediction per sequence, at the onset of its first high-pressure event.
In five-fold cross-validation, we kept whole matches together and predicted each fold with
a classifier fitted to the other four. We calibrated the onset predictions by temperature
scaling [25], which divides the classifier’s three outcome scores by a common positive value
before converting them to probabilities. We estimated this value from predictions and
observed outcomes in half the matches of each held-out fold and applied it to the other half,
then exchanged their roles. Each evaluated match was therefore held out from both the
classifier fit and the temperature estimate used to score it.
    For the nine outside datasets, we fitted the classifier to all 24 fitting-pool seasons. To
estimate a single calibration temperature, we used the onset predictions made when each
fitting-pool match was held out and the observed outcomes of those sequences. We then


                                               13
applied the fitted classifier and temperature unchanged to all nine outside datasets. We used
the AUC to measure how well the model distinguished successful presses from those ending in
failure or neither and assessed calibration by comparing predicted probabilities with observed
outcome frequencies. Supplementary Sections C and C.3 give the interval procedures and the
calibration comparison.

4.5    Collective-feature comparison and feature contributions
To identify which inputs contributed most to the predictions, we calculated exact TreeSHAP
contributions [21] for the classifier fitted to the full fitting pool at all 314,030 onsets in
the nine outside datasets (Fig. 2b). At each onset, TreeSHAP assigns each input a signed
contribution to each of the three outcome scores. We divided the contributions by the fitted
temperature, which puts them on the scale of the calibrated scores that are converted to the
reported probabilities. We ranked inputs by their mean absolute contribution, giving equal
weight to each onset and each outcome, so that contributions in opposite directions could not
cancel. Supplementary Section C.2 gives the complete ranking.
    To test whether the 17 collective features improved prediction, we compared the full
classifier with a nine-input classifier that used only the inputs for the carrier’s position, recent
play, and direct pressure on the ball (Fig. 2c, Supplementary Table A2). We fitted both
classifiers to the same events with the same outcomes, sequence weights, match folds, and tree
settings, and estimated a separate temperature for each using the procedure in Section 4.4.
    We compared the classifiers using multiclass log loss, the mean negative logarithm of the
probability assigned to the outcome that occurred [26]. We subtracted the full classifier’s
loss from the nine-input classifier’s loss, so a positive difference indicates that adding the
collective features improved prediction. We calculated this difference in cross-validation, in
each outside dataset, and across all outside onsets pooled, giving each onset equal weight.
For 95% intervals, we drew whole matches with replacement 200 times and evaluated both
classifiers on the same matches in each draw, re-estimating their temperatures and holding
their fitted trees fixed (Supplementary Section C.1).

4.6    Expected press value and team performance
At the onset of each of a team’s eligible presses, we subtracted the calibrated probability
that the press would fail from the calibrated probability that it would succeed. We averaged
these differences over the league-season, giving each press equal weight, to obtain the team’s
expected press value (Eq. 1). For the 24 fitting-pool league-seasons, we used predictions from
matches held out during fitting and calibration. For the five outside league-seasons, we used
the classifier and temperature estimated from the full fitting pool. For Fig. 3a, we centered
each team’s value on the mean across all eligible presses in its league-season.
    To calculate each team’s expected-goal difference per match, we summed the StatsBomb
expected-goal values of its own shots, subtracted the total for its opponents’ shots, and
divided by the number of matches it played. These values come from the event records, so the
calculation included fixtures for which 360 data were unavailable. We used all available fixtures

                                                14
with event data and a recorded score, including MLS playoff fixtures, and excluded shoot-out
attempts. Within each league-season, we calculated Spearman’s rank correlation across teams
between expected press value and expected-goal difference per match, with approximate
95% intervals using the Bonett-Wright adjustment [27]. Supplementary Section D gives the
correlation for each league-season, the corresponding correlations with points per match, and
the analysis of where teams began their presses.

4.7    Counterfactual positioning experiments
We compared the recorded presser’s position with nearby alternatives, drawing on previous
experiments that moved a defender and recalculated the predicted outcome [14, 11]. Each
StatsBomb pressure event in the 2025/26 Premier League names the pressing player. We
identified the opposing ball carrier from nearby on-ball events and located that player in
the same 360 frame as the presser. A pressure could qualify whether or not it belonged to a
pressing sequence. Across all 380 fixtures, we retained 20,293 pressures for which we could
locate the outfield presser and the carrier, test nearby alternatives, and determine whether
the pressing team regained controlled possession in play within five seconds.
    We fitted a binary XGBoost classifier to predict this five-second regain outcome, giving
each of the 20,293 eligible pressures equal training weight. At each recorded pressure, we
calculated the same 26 inputs as for the sequence classifier, using the play preceding that
event and constructing each team’s shape graph independently (Supplementary Section B.1).
We used five-fold cross-validation, keeping whole matches together. Supplementary Section E
gives the carrier-identification procedure, outcome rules, model settings, and validation
results.
    For the positioning experiment, we selected as high presses the 8,607 pressures that met
the spatial criteria of Section 4.2 at the observed positions. The carrier was in their team’s
own half, the pressure score exceeded 0.65, and at least one visible pressing outfielder was
within 6.4 meters of the carrier. At each high press, we moved the recorded presser, who
could differ from the defender nearest the carrier. We used a scrambled Sobol sequence to
sample 64 candidate positions uniformly by area between 0.5 and 2 meters from the presser’s
observed position. We retained candidates inside the pitch and the visible area of the frame
and at least 0.5 meters from every other visible player. At each valid alternative, we held all
other players fixed and rebuilt the structural pressure network. We also held the preceding
play fixed, so changes in pressure and space were calculated relative to the same preceding
observation at every candidate position (Supplementary Section E.3).
    We scored the observed position and its valid alternatives with the same classifier, fitted
with that match held out. We defined model-based position quality for pressure event e as
                                         "                        #
                                                  1    X
                              Qe = 100 pbeobs −            pbe (a) ,                         (2)
                                                 |Ae | a∈A
                                                         e


where pbeobs is the predicted regain probability at the observed position, Ae is the set of valid
alternatives, and pbe (a) is the predicted regain probability at alternative a. We express Qe in

                                               15
percentage points. A positive value means the model assigned the observed position a higher
regain probability than the mean across its alternatives.
    We averaged Qe within players and clubs, giving each eligible high press equal weight.
The player ranking required at least 15 eligible high presses and at least 1,350 Premier
League minutes during the season, equivalent to 15 full matches. Club means included all
eligible high presses. To obtain 95% intervals for player means, we resampled each player’s
contributing fixtures with replacement 2,000 times. We compared club means with final
season points using Spearman’s rank correlation. For its 95% interval, we resampled the
season’s 380 fixtures with replacement 10,000 times, recomputing all club means in each draw
and holding final points fixed. Supplementary Section E gives the matchweek comparison
and sampling checks.
    We applied the same eligibility criteria, positioning procedure, and five-second regain
definition to the 103 matches of the 2026 men’s World Cup with 360 data. Because no
tournament match belonged to any of the five Premier League folds, we used all five fitted
classifiers without refitting and averaged their predicted regain probabilities at each observed
or alternative position. We evaluated the predictions at the observed positions against the
recorded five-second regain outcomes and used Eq. 2 to calculate position quality for each
eligible high press. We ranked players by their mean position quality, requiring at least five
eligible high presses and at least 180 tournament minutes (Supplementary Section E.6).


Additional Information
Competing interests
The authors declare no competing interests.

Data and code availability
The data used for the full analysis were supplied under an institutional license from Stats-
Bomb and are subject to its access conditions. The fitted sequence and regain mod-
els and the code for applying them are available at https://github.com/Terreturn/
Football-pressure-sequence-analysis, where we show how to use publicly available
event and 360 data from the 2022 men’s World Cup to construct structural pressure networks,
calculate each team’s expected press value, and evaluate the positioning of individual pressers.
Reproducing the full study requires access to the licensed data.


References
 [1] Pieter Robberechts. “Valuing the art of pressing”. In: StatsBomb Innovation in Football
     Conference. 2019.




                                              16
 [2] Simon Merckx, Pieter Robberechts, Yannick Euvrard, and Jesse Davis. “Measuring
     the effectiveness of pressing in soccer”. In: 8th Workshop on Machine Learning and
     Data Mining for Sports Analytics (MLSA 2021), ECML/PKDD. 2021. url: https:
     //dtai.cs.kuleuven.be/events/MLSA21/papers/MLSA21_paper_merckx.pdf.
 [3] Leander Forcher, Tobias Beckmann, Oliver Wohak, Christian Romeike, Ferdinand Graf,
     and Stefan Altmann. “Prediction of defensive success in elite soccer using machine
     learning – Tactical analysis of defensive play using tracking data and explainable AI”.
     In: Science and Medicine in Football 8.4 (2024), pp. 317–332. doi: 10.1080/24733938.
     2023.2239766.
 [4] Maaike Van Roy, Pieter Robberechts, and Jesse Davis. “Optimally disrupting oppo-
     nent build-ups”. In: StatsBomb Conference. 2021. url: https://eos.cs.kuleuven.
     be / sites / eos . cs . kuleuven . be / files / Research % 20Paper _ DTAI _ Disrupting %
     20Buildups.pdf.
 [5] Minho Lee, Geonhee Jo, Miru Hong, Pascal Bauer, and Sang-Ki Ko. “exPress: Contextual
     valuation of individual players within pressing situations in soccer”. In: MIT Sloan
     Sports Analytics Conference. 2025. url: https : / / www . sloansportsconference .
     com/research-papers/contextual-valuation-of-individual-players-within-
     pressing-situations-in-football.
 [6] Will Morgan. How StatsBomb data helps measure counter-pressing. StatsBomb blog.
     2018. url: https://blogarchive.statsbomb.com/articles/soccer/how-statsbomb-
     data-helps-measure-counter-pressing/.
 [7] Rebecca Carstens, Raj Deshpande, Pau Esteve, Nicolò Fidelibus, Sara Linde Neven,
     Ramona Ottow, Lokamruth K.R., Paula Rodríguez-Sánchez, Luca Santagata, Javier M.
     Buldú, Brennan Klein, and Maddalena Torricelli. “Evolution of spatial structure, passing
     network patterns, and gameplay intensity in elite women’s and men’s football (2020–
     2025)”. In: Scientific Reports 16 (2026), p. 22007. doi: 10.1038/s41598-026-52701-6.
 [8] Joris Bekkers. Pressing intensity: An intuitive measure for pressing in soccer. 2024. doi:
     10.48550/arXiv.2501.04712. arXiv: 2501.04712 [stat.AP].
 [9] Gennady Andrienko, Natalia Andrienko, Guido Budziak, Jason Dykes, Georg Fuchs,
     Tatiana von Landesberger, and Hendrik Weber. “Visual analysis of pressure in football”.
     In: Data Mining and Knowledge Discovery 31.6 (2017), pp. 1793–1839. doi: 10.1007/
     s10618-017-0513-2.
[10] Chaoyi Gu, Jiaming Na, Yisheng Pei, and Varuna De Silva. “Player pressure map: A
     novel representation of pressure in soccer for evaluating player performance in different
     game contexts”. In: MIT Sloan Sports Analytics Conference. 2024. doi: 10.48550/
     arXiv.2401.16235. arXiv: 2401.16235 [cs.LG].




                                              17
[11] Minho Lee, Geonhee Jo, Miru Hong, Pascal Bauer, and Sang-Ki Ko. “Contextual
     evaluation of individual contributions from pressing situations in football”. In: Machine
     Learning and Data Mining for Sports Analytics (MLSA 2025). Communications in
     Computer and Information Science. Cham: Springer Nature Switzerland, 2026, pp. 35–
     47. doi: 10.1007/978-3-032-15165-0_3.
[12] StatsBomb Services Ltd. StatsBomb football data (private dataset). Access provided
     under institutional license. 2025. url: https://statsbomb.com.
[13] Rikuhei Umemoto, Kazushi Tsutsui, and Keisuke Fujii. “A generalized valuation method
     for team defense by estimating probabilities in football games”. In: Proceedings of the
     13th International Conference on Sport Sciences Research and Technology Support
     (icSPORTS 2025). SciTePress, 2025, pp. 79–89. doi: 10.5220/0013706900003988.
[14] Rikuhei Umemoto and Keisuke Fujii. “Evaluation of team defense positioning by
     computing counterfactuals using StatsBomb 360 data”. In: StatsBomb Conference. 2023.
     url: https://blogarchive.statsbomb.com/uploads/2023/10/Evaluation- of-
     Team-Defense-Positioning-by-Computing-Counterfactuals-Using-StatsBomb-
     360-Data.pdf.
[15] Javier M. Buldú, Javier Busquets, Johann H. Martínez, José L. Herrera-Diestra, Ignacio
     Echegoyen, Javier Galeano, and Jordi Luque. “Using network science to analyse football
     passing networks: Dynamics, space, time, and the multilayer nature of the game”. In:
     Frontiers in Psychology 9 (2018), p. 1900. doi: 10.3389/fpsyg.2018.01900.
[16] Thomas U. Grund. “Network structure and team performance: The case of English
     Premier League soccer teams”. In: Social Networks 34.4 (2012), pp. 682–690. doi:
     10.1016/j.socnet.2012.08.004.
[17] Javier M. Buldú, Javier Busquets, Ignacio Echegoyen, and Francisco Seirul·lo. “Defining
     a historic football team: Using network science to analyze Guardiola’s FC Barcelona”.
     In: Scientific Reports 9.1 (2019), p. 13602. doi: 10.1038/s41598-019-49969-2.
[18] Ulrik Brandes, Hadi Sotudeh, Doğan Parlak, Paolo Laffranchi, and Mert Erkul. “Shape
     graphs and the instantaneous inference of tactical positions in soccer”. In: npj Complexity
     2.1 (2025), p. 25. doi: 10.1038/s44260-025-00047-x.
[19] Jiong Zhang and Lin Zuo. Bond fracture cascade analysis of defensive networks in
     elite football: A statistical mechanics approach. Research Square preprint. 2026. doi:
     10.21203/rs.3.rs-9397572/v1.
[20] Jingyi Wang, Da Li, Kaixin Wang, and Zhangqin Huang. Hierarchical possession-aware
     graph pointer network for pass receiver selection. 2026. doi: 10.48550/arXiv.2609.
     04803. arXiv: 2609.04803.
[21] Scott M. Lundberg, Gabriel Erion, Hugh Chen, Alex DeGrave, Jordan M. Prutkin,
     Bala Nair, Ronit Katz, Jonathan Himmelfarb, Nisha Bansal, and Su-In Lee. “From
     local explanations to global understanding with explainable AI for trees”. In: Nature
     Machine Intelligence 2.1 (2020), pp. 56–67. doi: 10.1038/s42256-019-0138-9.


                                              18
[22] Kerianne Lawson Rubenstein. Joint production, ownership structure, and resource
     allocation in the NBA and WNBA. SSRN preprint. 2026. doi: 10.2139/ssrn.7711398.
[23] Eduardo G. Minuci and Kerianne Rubenstein. “The role of off-season play, COVID-19,
     and the 2020 CBA in WNBA career continuity”. In: Eastern Economic Journal 52
     (2026), pp. 539–561. doi: 10.1057/s41302-026-00329-9.
[24] Tianqi Chen and Carlos Guestrin. “XGBoost: A scalable tree boosting system”. In:
     Proceedings of the 22nd ACM SIGKDD International Conference on Knowledge Discov-
     ery and Data Mining. Association for Computing Machinery, 2016, pp. 785–794. doi:
     10.1145/2939672.2939785.
[25] Chuan Guo, Geoff Pleiss, Yu Sun, and Kilian Q. Weinberger. “On Calibration of Modern
     Neural Networks”. In: Proceedings of the 34th International Conference on Machine
     Learning. Vol. 70. PMLR, 2017, pp. 1321–1330. url: https://proceedings.mlr.
     press/v70/guo17a.html.
[26] Tilmann Gneiting and Adrian E. Raftery. “Strictly proper scoring rules, prediction,
     and estimation”. In: Journal of the American Statistical Association 102.477 (2007),
     pp. 359–378. doi: 10.1198/016214506000001437.
[27] Douglas G. Bonett and Thomas A. Wright. “Sample size requirements for estimating
     Pearson, Kendall and Spearman correlations”. In: Psychometrika 65.1 (2000), pp. 23–28.
     doi: 10.1007/BF02294183.




                                            19
                    Supplementary Information for
    Structural pressure networks and the collective resolution of
                 high-pressing sequences in football
                   Youcheng Song, Maddalena Torricelli, Brennan Klein
                                 b.klein@northeastern.edu


A      Detection, outcomes, and data coverage
A.1     Detecting pressure at an on-ball event
The pressure score combines a contribution from each visible opposing outfielder with one
from the nearest pitch boundary. An opponent or boundary at distance d contributes
                                                        −1
                                                 π(d − a)
                          q(d; a, σ) = 1 + exp     √           ,                     (A1)
                                                     3σ
where d is in meters, a is the distance at which the contribution falls to 0.5, and σ controls
how quickly it falls with distance. We used (a, σ) = (6.4, 2.2) meters for outfield opponents
and (3.2, 1.1) meters for the nearest boundary. Writing qj for opponent j’s contribution    and
qb for the boundary contribution, we calculated the score as 1 − (1 − qb ) j (1 − qj ). We
                                                                                Q
required this score to exceed 0.65 and an opposing outfielder to be within 6.4 meters, so a
nearby boundary alone could never qualify an event. In the sequence and regain classifiers,
direct pressure on the carrier omits the boundary contribution (Table A2).
    For a dribble, we first looked for the end location of a preceding carry. If that location
was unavailable, we used the start location of a following carry, regardless of the dribble
outcome. The carry and dribble had to involve the same player, team, and possession and
occur in the same period, with no more than 0.01 seconds between the end of one and the
start of the other. When a dribble location was recorded, the carry location also had to agree
with it within 0.2 provider-grid units. If neither carry supplied a usable location, we used the
recorded dribble location when available.

A.2     Grouping events and assigning an outcome
Two consecutive high-pressure events belonged to the same sequence when they occurred
in the same period of the match, the same team had the ball for both, and no more than
five seconds passed between the end of the earlier event and the start of the later one. The
sequence ended if the earlier event or any action between the two went out of play, was
ruled offside, or took the ball across halfway. It also ended at an intervening on-ball action
by the opponent, a foul, a shot, a substitution or injury stoppage, a restart, a goalkeeper
gaining control, or an action by the team in possession that had a frame but did not meet
the high-pressure criteria. If an intervening action lacked a frame, we kept the sequence open
unless the event record itself showed that the press had ended.

                                              20
    To assign the outcome, we followed the final high-pressure event through the subsequent
play. A regain, a pressing-team goalkeeper collection, an opposition clearance that lost
possession, a foul won by the pressing team, or a restart awarded to it counted as success.
A regain required a pass, carry, dribble, or shot by the pressing team, and a recorded ball
recovery or interception did not count on its own. A completed escape across halfway, a
forward or long lateral escape, a goal scored by the team in possession, or a foul committed by
the pressing team counted as failure. A retained opposition restart, a return to the opposition
goalkeeper, or a release from pressure without an escape counted as neither. An out-of-play or
offside decision took precedence over an apparent escape across halfway. If the period ended
before we could determine the outcome, or the events did not establish one, we excluded the
sequence as unresolved.
    When the opponent retained possession and the pressure lifted, we classified the release
using the direction and length of the ball’s movement during the final high-pressure event.
If that event was a dribble, or if its pass or carry lacked a start or end location, we left
the sequence unresolved. A displacement shorter than 3 meters counted as neither. For
displacements of at least 3 meters, movement within 60 degrees of the opponent’s attacking
direction counted as a forward escape, and a switch of at least 25 meters at an angle greater
than 60 and less than 120 degrees from forward counted as a long lateral escape. Both types
of escape counted as failure for the pressing team. All other classifiable releases counted as
neither.

A.3     Linking frames to events by location
Each StatsBomb 360 frame records the identifier of the event it belongs to. In 3,450 of the
11,239 matches with both event and 360 data, none of these identifiers appeared in the event
records, while in every other match at least 96.9% did. The 3,450 matches were all in the
fitting pool: 3,428 from La Liga and the Bundesliga between 2020/21 and 2024/25, ten from
the Premier League, and twelve from Serie A. In these matches, we went through the frames
in order and linked each to the earliest event not yet linked whose location agreed with the
frame’s actor within 0.051 units on each axis of the 120 × 80 grid. Each search covered up to
60 events with recorded locations, starting up to three such events before the previous link.
This linked 94.2% of the frames in these matches, and we discarded the rest. These matches
contributed 34.4% of the sequences in the fitting sample. Hiding the identifiers in the 2025/26
Bundesliga and La Liga and linking by location instead recovered 98.1% and 98.3% of the
onsets found with identifiers. The outcome changed for 17 of the 107,232 recovered onsets.

A.4     From detected sequences to the fitting sample
Table A1 follows the data from detected presses to sequences with both a usable network at
every event and a known outcome. Across the 24 fitting-pool league-seasons, 9,233 matches
had both event and 360 data. We reconstructed 1,245,988 resolved, representable sequences
in 9,230 of these matches. The sample used to fit the sequence classifiers contained 1,245,248
sequences from 9,220 matches. It did not include the ten Premier League fixtures whose

                                              21
frames we linked by location (Section A.3), which would have added 740 sequences, 0.06%
of the total. Because we required a usable network throughout the sequence, an otherwise
usable onset could be lost if a later event could not be represented. Of the 48 detected
sequences in the 2025/26 Premier League that could not be represented, two had a usable
onset and were excluded only because a later event lacked a usable network. No sequence at
the 2026 World Cup was excluded for this reason.
Table A1: Coverage by competition and season. The match column counts fixtures
with both event and 360 data. Among the detected sequences, a sequence is represented if we
could construct a network at every high-pressure event. A represented sequence is resolved if
we could assign an outcome and unresolved otherwise. Fitting-pool counts include the ten
Premier League fixtures that were not in the fitting sample (Section A.4).

        Dataset                  Matches Detected Represented Resolved Unresolved
        Fitting pool
        Bundesliga 2020/21           306    40,270       40,250    39,407        843
        Bundesliga 2021/22           305    38,790       38,774    37,822        952
        Bundesliga 2022/23           306    38,722       38,710    37,913        797
        Bundesliga 2023/24           306    41,537       41,528    40,698        830
        Bundesliga 2024/25           306    40,083       40,072    39,179        893
        Premier League 2020/21       380    51,615       51,521    50,971        550
        Premier League 2021/22       380    48,689       48,608    47,938        670
        Premier League 2022/23       380    50,378       50,319    49,640        679
        Premier League 2023/24       380    53,561       53,496    52,787        709
        Premier League 2024/25       380    51,441       51,398    50,800        598
        La Liga 2020/21              380    46,260       46,246    45,742        504
        La Liga 2021/22              380    46,057       46,043    45,376        667
        La Liga 2022/23              380    45,283       45,269    44,565        704
        La Liga 2023/24              380    49,250       49,237    48,542        695
        La Liga 2024/25              380    48,315       48,299    47,635        664
        MLS 2021                     471    76,118       75,876    74,297      1,579
        MLS 2022                     489    78,809       78,563    76,989      1,574
        MLS 2023                     521    85,207       85,044    83,672      1,372
        MLS 2024                     522    90,189       90,035    88,685      1,350
        Serie A 2020/21              380    50,631       50,600    49,937        663
        Serie A 2021/22              380    49,615       49,598    48,754        844
        Serie A 2022/23              381    49,670       49,644    48,936        708
        Serie A 2023/24              380    48,684       48,670    48,074        596
        Serie A 2024/25              380    48,278       48,268    47,629        639
        Fitting-pool total         9,233 1,267,452    1,266,068 1,245,988     20,080
        Outside datasets
        Premier League 2025/26       380    63,411       63,363   62,375         988
        La Liga 2025/26              376    61,804       61,781   60,928         853
        Bundesliga 2025/26           300    49,373       49,358   48,229       1,129


                                             22
         Dataset                   Matches Detected Represented Resolved Unresolved
         Serie A 2025/26                379     60,253       60,222     59,200       1,022
         Ligue 1 2025/26                302     49,162       49,152     48,087       1,065
         Euro 2020                       51      6,361        6,359      6,251         108
         Euro 2024                       51      6,499        6,496      6,391         105
         World Cup 2022                  64      8,060        8,053      7,922         131
         World Cup 2026                 103     14,929       14,923     14,647         276
         Outside total                2,006    319,852      319,707    314,030       5,677

    In 2025/26, each of the four European leagues in the fitting pool had more detected
pressing sequences per match than in any of its earlier seasons (Table A1). In the Premier
League, for example, the number rose from 135.4 per match in 2024/25 to 166.9 in 2025/26.
We also detected more pressing sequences per match at the 2026 World Cup than at the 2022
edition.


B      Network feature definitions
We built each event’s structural pressure network from the same 360 frame that qualified
it as a high-pressure event. The network has four layers: pressure links from the pressing
outfielders to the carrier and possible receivers, passing links from the carrier to those receivers,
a Voronoi cell for each visible player, and a shape graph for each team. The 26 inputs in
Table A2 summarize these layers together with the carrier’s position and recent play.
    We write c for the carrier, r for a visible teammate who could receive a pass, and j for a
visible pressing outfielder. The team in possession attacks toward increasing x, so receiver r
is ahead of the ball if xr > xc . The event record and the 360 frame each give a location for
the carrier. For sequence events, we built the network from the event location when it was
available and took the carrier-position input from the frame’s actor.
    For each pressing outfielder j and target t (the carrier or a possible receiver), we calculated
the pressure contribution ajt = q(djt ; 6.4, 2.2) from their separation djt in meters (Eq. A1).
We call a link active when ajt > 0.05. Total pressure on the carrier included every visible
pressing outfielder. To measure how pressure was spread across targets, we summed the
active contributions at each target, divided each target’s sum by total active pressure, and
divided the entropy of the resulting distribution by log(max(2, K)), where K is the number
of targets (the carrier plus visible receivers). For presser focus across targets, we applied the
same calculation to each presser’s active links and averaged over pressers with at least one
active link. Larger values of either entropy mean that pressure was spread more evenly. Both
were zero when no link was active.
    The weight of a passing link is close to 1 for a short pass along a clear line, and the weight
decreases as the pass gets longer or as a pressing outfielder stands closer to its line. We
calculated it as wcr = exp(−dcr /18)(1 − bcr ), where dcr is the distance from the carrier to the
receiver in meters and bcr measures obstruction. Under this construction, the distance factor
is 0.5 for a receiver 12.5 meters away, and therefore, an unobstructed receiver counts as an

                                                 23
open passing option (wcr > 0.5) only when closer than 12.5 meters. To measure obstruction,
we considered each pressing outfielder located between the carrier and the receiver along the
line of the pass, meaning that their perpendicular projection fell on the segment joining the
two players. For an outfielder at perpendicular distance h meters from the line, we calculated
q(h; 1.2, 0.6) using Eq. A1. We set bcr to the largest of these values, which comes from the
outfielder closest to the line, or to zero if that value was 0.05 or less. This value is 0.97 for an
outfielder standing on the line, which cuts the passing weight by 97%. It falls to 0.5 at 1.2
meters from the line and below 0.05 beyond about 2.2 meters. The goalkeeper of the team in
possession could be a receiver, and the pressing goalkeeper counted toward neither pressure
nor obstruction.
    We computed each player’s Voronoi cell with both goalkeepers included when visible and
clipped it to the part of the pitch in the broadcast camera’s view. We write Ai for player i’s
clipped cell area and A for the visible pitch area. Team shapes are the sparse subgraphs of
each team’s Delaunay triangulation described by Brandes et al. [1]. We left goalkeepers out
of the shape graphs unless the goalkeeper was the carrier.
    Several inputs compare the current frame with preceding play. At sequence onset, we
searched up to ten preceding event records in the same period, stopping at any stoppage,
and selected the most recent one with a usable ball location distinct from the current one.
Later in a sequence, incoming-ball distance and direction used the most recent distinct ball
location within the sequence and fell back on the selected pre-sequence event when necessary.
For the four change inputs, we subtracted the value at the immediately preceding sequence
event, even when the ball had stayed at the same location. At onset, we used the value at
the selected pre-sequence event when its frame supplied the required measurement. Changes
kept each feature’s original units and were missing when the earlier value was unavailable.
    When no receiver was ahead of the carrier, the best forward passing option and best
forward-receiver relief were zero, as was forward passing space when the spatial geometry
was available. An area share was missing when we lacked the visible-area polygon or a
required Voronoi cell. Local presser spread required at least five visible pressing outfielders,
nearest-presser support required at least one shape edge connected to that presser, and the
forward share of carrier space required a carrier cell with positive area.
Table A2: Inputs to the pooled sequence classifier. The nine inputs in the first
group describe the play at the ball and also enter the nine-input classifier. The remaining 17
describe the surrounding players.

Feature                       Definition                                                    Units
Nine-input and full classifiers (9 inputs)
Incoming-ball distance      Distance from the selected preceding ball location to the       Meters
                            current ball location.
Incoming-ball direction     Cosine of the angle between that displacement and the           Unitless
                            attacking direction.
Carrier position            Longitudinal coordinate of the frame’s actor divided by pitch   Fraction
                            length, clipped to [0, 1].
Change in carrier position  Current minus preceding normalized longitudinal position.       Fraction


                                                  24
Feature                        Definition                                                      Units
Distance to touchline          Carrier
                                   Q distance to the nearer touchline.                         Meters
Pressure on carrier            1 − j (1 − ajc ) over visible pressing outfielders.             Unitless
Change in carrier pressure     Current  minus
                                           P preceding pressure on the carrier.                Unitless
Effective pressers             ( j ajc )2 / j a2jc over active links to the carrier, or zero   Effective
                                P
                               with none.                                                      count
Recent opponent possession     One if the pressing team performed the selected pre-sequence    Binary
                               event, zero if the team in possession performed it, and
                               missing if no event was selected.
Full classifier only (17 collective inputs)
Open passing options          Number of receivers with passing weight wcr > 0.5.               Count
Best forward passing option Largest wcr over receivers ahead of the carrier.                   Unitless
Pressure spread across        Normalized entropy of total active pressure across the carrier   Unitless
targets                       and all receivers.
Mean receiver pressure        Mean over receivers of the sum of pressure contributions         Unitless
                              ajr ≥ 0.05.
Presser focus across targets Mean normalized entropy of each active presser’s pressure         Unitless
                              across targets. Higher values mean individual pressers spread
                              their pressure more evenly.
Carrier space                 Carrier’s Voronoi area as a share of the visible pitch area,     Fraction
                              Ac /A.
Forward-receiver space        Sum of Ar /A over receivers ahead of the carrier.                Fraction
Change in carrier space       Current minus preceding carrier area share.                      Fraction
Change in forward-receiver    Current minus preceding forward-receiver area share.             Fraction
space
Uncrossed shape-graph         Number of outfield receivers whose segment from the carrier      Count
outlets                       crosses no pressing-team shape edge. Touching an endpoint
                              alone does not count as crossing.
Opponent shape links cut      Fraction of the possession team’s shape edges with a pressing    Fraction
                              outfielder strictly within 2 meters whose perpendicular
                              projection falls on the edge.
Longest pressing-team shape Maximum edge length in the pressing team’s shape graph.            Meters
link
Best forward-receiver relief  Largest wcr j (1 − ajr ) over forward receivers, combining an    Unitless
                                           Q
                              open lane with lower pressure at the receiver.
Forward passing space         Sum of wcr Ar /A over forward receivers.                         Fraction
Local presser spread          Mean distance of the five pressing outfielders nearest the       Meters
                              carrier from their centroid.
Nearest-presser support       Median length of the pressing-team shape edges incident to       Meters
                              the presser nearest the carrier.
Forward share of carrier      Fraction of the carrier’s clipped Voronoi cell lying ahead of    Fraction
space                         its longitudinal position.



B.1       Building the team shape graphs
For the sequence classifiers, we recorded the uncrossed shape-graph outlets, opponent shape
links cut, longest pressing-team shape link, and nearest-presser support as missing if either
team’s shape graph could not be constructed. For the regain model, we constructed the two


                                                    25
teams’ graphs separately, so a failure for one team left the inputs based on the other team’s
graph available.


C      Model specification and prediction comparisons
We fitted a three-outcome XGBoost classifier [2] to the 26 inputs in Table A2. We used 2,850
boosting rounds with XGBoost’s histogram method, maximum depth 7, learning rate 0.05,
minimum child weight 3.7355, minimum loss reduction for a split 1.44164, and L2 penalty
3.80847. Row and column sampling fractions were 0.882904 and 0.871906, respectively,
and the random seed was 202405. We used these settings for the full fitting pool, for each
cross-validation fold, and for the nine-input classifier. During model development, we chose
the maximum depth and minimum child weight by comparing depths of 7, 9, and 11 and two
minimum child weights, with early stopping, on a fixed sample of 1,383 fitting-pool matches
(15%) stratified by league-season. This sample included matches from all five cross-validation
folds and none from the outside datasets.
     Each event in a resolved sequence was labeled with the sequence’s outcome and weighted
by 1/n, where n is the number of events in that sequence. We used five folds of whole matches
without shuffling (GroupKFold). During model development, we examined performance in
the outside datasets when comparing candidate features. For the outside predictions in Fig. 2,
we fitted the sequence classifier and estimated its calibration temperature using only the
fitting pool (Section 4.4). Table A3 gives the success AUC and interval for each dataset in
Fig. 2a.
     Presses from the same match share players and opponents. For success AUC, calibration
comparisons, and the main log-loss comparison, we therefore sampled whole matches with
replacement, taking every evaluated onset in each selected match. We drew 200 samples
within competition-season and, in the fitting pool, within classifier fold and calibration half
(Section C.3). For comparisons between classifiers, we used the same sampled matches for
both. We held the fitted trees fixed and refitted the calibration parameters in each draw
using the sampled fitting-pool predictions, including when evaluating an outside dataset. We
took the 2.5th and 97.5th percentiles as the limits of a 95% interval. These intervals describe
sampling variation across fixtures conditional on the fitted trees and the competitions studied.
Table A3: Discrimination at sequence onset. AUC measures how well predicted success
probabilities rank sequences that succeeded above those ending in failure or neither. Intervals
are 95% match-bootstrap intervals. Each outside dataset used the same fitted classifier and
temperature.

                Dataset                  Matches    Onsets   AUC 95% interval
                Cross-validation           9,220 1,245,248 0.7092 [0.7079, 0.7104]
                Premier League 2025/26       380    62,375 0.7278 [0.7232, 0.7325]
                La Liga 2025/26              376    60,928 0.7200 [0.7154, 0.7252]
                Bundesliga 2025/26           300    48,229 0.7333 [0.7283, 0.7393]
                Serie A 2025/26              379    59,200 0.7316 [0.7262, 0.7361]


                                               26
                Dataset                 Matches        Onsets    AUC 95% interval
                Ligue 1 2025/26              302       48,087   0.7238   [0.7182, 0.7299]
                Euro 2020                     51        6,251   0.7498   [0.7283, 0.7713]
                Euro 2024                     51        6,391   0.7412   [0.7249, 0.7575]
                World Cup 2022                64        7,922   0.7145   [0.6992, 0.7256]
                World Cup 2026               103       14,647   0.7282   [0.7195, 0.7383]



C.1     Additional information from network features
We fitted the nine- and 26-input classifiers as described in Section 4.5 and compared them at
the same onsets. For N evaluated onsets, let ys denote the observed outcome of sequence s
and ps,ys the calibrated probability assigned to that outcome at onset. The multiclass log
loss is
                                                N
                                             1 X
                                    L=−            log ps,ys ,                           (A2)
                                            N s=1
where the logarithm is natural and the loss is in nats per onset. We report the absolute
reduction L9 − L26 and the relative reduction (L9 − L26 )/L9 , weighting each onset equally
in pooled estimates. Table A4 reports both losses, their difference, and a paired 95%
match-bootstrap interval for the difference (Section C).
Table A4: Added information from 17 collective features. Onset log loss for the
nine-input and 26-input classifiers, in nats per onset. Positive reductions favor the full
classifier. Intervals are paired 95% match-bootstrap intervals.

              Dataset                  9 inputs 26 inputs Reduction 95% interval
              Cross-validation          0.9700        0.9434     0.0265   [0.0262, 0.0269]
              Premier League 2025/26    1.0051        0.9763     0.0287   [0.0270, 0.0307]
              La Liga 2025/26           1.0019        0.9753     0.0266   [0.0248, 0.0285]
              Bundesliga 2025/26        1.0089        0.9781     0.0308   [0.0283, 0.0330]
              Serie A 2025/26           0.9961        0.9662     0.0299   [0.0278, 0.0321]
              Ligue 1 2025/26           0.9909        0.9645     0.0265   [0.0246, 0.0285]
              Euro 2020                 0.9325        0.9016     0.0309   [0.0252, 0.0367]
              Euro 2024                 0.9331        0.8992     0.0339   [0.0286, 0.0391]
              World Cup 2022            0.9455        0.9114     0.0341   [0.0302, 0.0388]
              World Cup 2026            0.9953        0.9649     0.0305   [0.0266, 0.0338]
              Outside pooled            0.9963        0.9674     0.0289   [0.0280, 0.0296]


    Some of the information in the collective features could come from how many players the
frame showed or how many defenders were near the carrier. To test this, we added eleven
local-defender and frame-count inputs to the nine-input classifier: the distance and the sine
and cosine of the direction of each of the two nearest pressing outfielders, the numbers of
pressing outfielders within 5 and 10 meters of the carrier, and three counts of visible players
(all players, pressing outfielders, and the carrier plus outfield receivers). We compared this
20-input classifier with a 37-input classifier that also included the 17 collective features. We

                                                 27
also grouped matches by how often a recorded possession began with a block or clearance,
using this frequency as a proxy for differences in possession recording. We fitted and calibrated
both classifiers separately for matches in which at least 1.5% of possessions in the first two
periods began this way and for those below that threshold. Adding the collective features
still reduced onset log loss, by 0.0183 nats per onset in cross-validation and 0.0190 nats per
onset across the pooled outside onsets.

C.2     TreeSHAP contributions
We computed exact TreeSHAP contributions [3] at all 314,030 outside onsets for the 26-input
classifier fitted to the whole fitting pool. We used XGBoost’s tree-path-dependent calculation,
which weights alternative paths by the training cover stored at tree nodes. At each onset, the
baseline and the 26 signed contributions sum to the classifier’s raw score for each outcome.
We divided both by the fitted temperature, which puts them on the scale of the calibrated
scores. We then ranked the inputs by their mean absolute contribution across the three
calibrated outcome scores and all outside onsets, weighting each outcome and each onset
equally (Table A5). For the 95% intervals, we resampled whole matches with replacement
within each outside dataset 500 times, holding the classifier and its temperature fixed.
Table A5: Feature contributions at sequence onset. Mean absolute TreeSHAP
contributions across the three calibrated outcome scores and all outside onsets, in class-score
units before conversion to probabilities. Group separates the nine inputs describing play at
the ball, which both classifiers used, from the 17 collective features (Table A2). We obtained
95% intervals for the pooled contributions by resampling matches within each outside dataset.

          Rank Feature                              Group        Mean |SHAP| 95% interval
             1   Carrier position                   Ball               0.2194   [0.2189, 0.2199]
             2   Pressure spread across targets     Collective         0.0821   [0.0818, 0.0824]
             3   Incoming-ball direction            Ball               0.0699   [0.0698, 0.0701]
             4   Distance to touchline              Ball               0.0669   [0.0667, 0.0671]
             5   Uncrossed shape-graph outlets      Collective         0.0648   [0.0645, 0.0651]
             6   Best forward-receiver relief       Collective         0.0615   [0.0614, 0.0617]
             7   Change in carrier position         Ball               0.0594   [0.0592, 0.0595]
             8   Pressure on carrier                Ball               0.0592   [0.0590, 0.0593]
             9   Best forward passing option        Collective         0.0442   [0.0441, 0.0442]
            10   Recent opponent possession         Ball               0.0425   [0.0423, 0.0426]
            11   Change in carrier pressure         Ball               0.0402   [0.0401, 0.0403]
            12   Forward share of carrier space     Collective         0.0379   [0.0378, 0.0380]
            13   Presser focus across targets       Collective         0.0336   [0.0335, 0.0337]
            14   Incoming-ball distance             Ball               0.0320   [0.0318, 0.0321]
            15   Mean receiver pressure             Collective         0.0297   [0.0295, 0.0298]
            16   Local presser spread               Collective         0.0292   [0.0291, 0.0293]
            17   Open passing options               Collective         0.0290   [0.0289, 0.0291]
            18   Forward passing space              Collective         0.0287   [0.0286, 0.0288]
            19   Change in forward-receiver space   Collective         0.0264   [0.0263, 0.0265]
            20   Forward-receiver space             Collective         0.0239   [0.0238, 0.0240]


                                                    28
          Rank Feature                              Group        Mean |SHAP| 95% interval
            21   Change in carrier space            Collective           0.0192   [0.0191, 0.0192]
            22   Carrier space                      Collective           0.0186   [0.0185, 0.0186]
            23   Effective pressers                 Ball                 0.0180   [0.0180, 0.0181]
            24   Nearest-presser support            Collective           0.0179   [0.0179, 0.0180]
            25   Opponent shape links cut           Collective           0.0124   [0.0124, 0.0124]
            26   Longest pressing-team shape link   Collective           0.0109   [0.0109, 0.0110]



C.3     Probability calibration
To test whether adjusting the three outcome scores improved agreement with observed
outcomes [4], we compared the original probabilities with three adjustment rules: a common
temperature, which changes how strongly the predicted probabilities favor the highest-scoring
outcome; separate offsets for success and failure, which shift their average predictions relative
to neither; and both together. We fitted each rule by minimizing multiclass log loss with equal
weight per onset, using either all fitting-pool seasons or, to check whether recent matches
gave a better calibration, only the 243,150 onsets in 1,785 matches played from May 25, 2024
through May 25, 2025. To evaluate each rule on unseen matches, we split the matches within
each held-out classifier fold and competition-season into two halves using a reproducible hash
of their identifiers, estimated the rule on one half, scored the other, and then exchanged their
roles.
    We preferred a simpler rule when the paired 95% interval for its difference from the
lowest-loss rule included zero. A common temperature fitted to all seasons gave a held-out
loss 0.000012 nats per onset higher than temperature and offsets together (paired 95% interval
[−0.000047, 0.000032]), so we kept the common temperature. In the outside datasets it also
gave the lowest loss of the seven options (the original probabilities and each rule fitted to all
seasons or to recent matches), 0.9674 nats per onset against 0.9682 to 0.9705 for the others.
To score the outside datasets, we estimated this temperature once from held-out predictions
at all 1,245,248 fitting-pool onsets.
    For onset s with uncalibrated probabilities psk for outcome k, temperature scaling gives
                                                         1/T
                                                     psk
                                      pesk = P                 1/T
                                                                     ,                               (A3)
                                                 ℓ∈{−,0,+} psℓ

where T is shared across the three outcomes. The value used outside the fitting pool was
T ≈ 1.099 (1/T = 0.909793), which draws extreme probabilities slightly toward the center.
We estimated the success calibration slope by logistic regression of the observed success
indicator on the predicted log odds of success. In cross-validation, this slope moved from
0.912 before calibration to 1.005 after calibration, close to the value of one expected when
the predicted spread agrees with observations. Across the five outside league-seasons, mean
predicted success was 19.42% versus 24.20% observed, and mean predicted failure was 42.60%
versus 38.72% observed, leaving the predicted success-minus-failure balance 8.66 percentage
points below the observed balance (Table A6). The bias depended on the season: success was

                                                    29
under-predicted in all six 2025/26 datasets, including the 2026 World Cup, and over-predicted
in the three earlier tournaments.
Table A6: Onset calibration of the sequence classifier. Mean predicted and observed
percentages of sequences ending in success and failure; the rest ended in neither. Balance bias
is the predicted balance (success minus failure) minus the observed balance, in percentage
points, with its 95% match-bootstrap interval. Slope is the calibration slope for success.

                                   Success (%) Failure (%)      Balance bias (pp)
          Sample                   Pred. Obs. Pred. Obs.       Bias 95% interval      Slope
          Cross-validation         18.37 18.13   42.75 42.99   0.47 [0.37, 0.60]      1.005
          Premier League 2025/26   19.36 24.95   42.55 37.90 −10.24 [−10.83, −9.72]   1.082
          La Liga 2025/26          19.48 23.89   42.99 39.79 −7.61 [−8.40, −6.97]     1.068
          Bundesliga 2025/26       20.14 25.88   42.65 37.71 −10.68 [−11.33, −9.85]   1.096
          Serie A 2025/26          18.89 23.83   42.67 39.18 −8.42 [−9.00, −7.72]     1.091
          Ligue 1 2025/26          19.34 22.37   42.06 38.86 −6.23 [−7.00, −5.69]     1.057
          Euro 2020                17.07 13.66   42.97 43.74   4.18 [2.38, 6.26]      1.176
          Euro 2024                17.70 14.40   41.71 40.35   1.95 [0.17, 3.52]      1.091
          World Cup 2022           16.95 14.33   42.01 42.88   3.49 [1.73, 5.47]      1.011
          World Cup 2026           18.65 22.39   42.55 38.89 −7.40 [−9.03, −5.68]     1.062
          Five outside leagues     19.42 24.20 42.60 38.72    −8.66 [−8.95, −8.31]    1.080
          Outside pooled           19.24 23.45 42.57 38.96    −7.83 [−8.12, −7.50]    1.083



C.4     Player pressing efficiency at the 2026 men’s World Cup
For the pressing-efficiency ranking in Table 1, we used a separate 15-input classifier fitted to
events from the 2026 men’s World Cup using XGBoost 3.0.0. Each event received its own
outcome label and equal training weight. We applied the fitted classifier to 30,381 events from
the 103 tournament fixtures with 360 data and used its predicted probabilities without further
calibration. At the first and last scored events of each sequence, we subtracted the predicted
probability of failure from the predicted probability of success. The increase or decrease in
this difference over the sequence, expressed in percentage points, gave the sequence its score.
    We considered sequences with at least two scored events, all in the same period and
possession. We linked a player to a sequence if they applied an eligible high press for the
pressing team during that possession and period, with the pressure recorded between the
first and last scored events in event order, inclusive. Each sequence counted once per player.
Teammates linked to the same sequence received its full score. We averaged these scores for
each player and ranked the 17 players with at least five linked sequences and at least 180
tournament minutes.


D      Team measures and performance associations
The team analysis covered 599 team-seasons across 29 league-seasons. We used 1,524,067
eligible onsets to estimate expected press value and 10,985 fixtures with performance data to

                                                 30
calculate season results. We assigned each sequence to the pressing team and averaged the
calibrated onset probability of success minus that of failure within each team-season (Eq. 1).
In Fig. 3a, zero is the mean over eligible presses in the same league-season. Subtracting this
common value preserves the ordering of teams.
    We summed shot expected goals for and against each team, including extra time and
excluding shoot-outs, and divided the difference by the number of fixtures with performance
data. We also calculated points per match from recorded scores, assigning three points for
a win and one for a draw. We included MLS playoff fixtures and excluded one 2021/22
Bundesliga fixture without a recorded score. Table A7 gives the within-season Spearman
correlations with both measures and the approximate 95% intervals. Expected press value
correlated positively with expected-goal difference per match in all 29 league-seasons (median
ρ = 0.52, range 0.16 to 0.81), with 95% intervals above zero in 17 of them. Its median
correlation with points per match was 0.43, and that correlation was positive in every
league-season, although only 0.002 in MLS 2021 (shown as 0.00 in Table A7).
    For the correlations across teams in Fig. 3 and Table A7, each observation was a team’s
season average. We calculated approximate 95% intervals with the Bonett-Wright approxi-
mation [5]. For n teams and estimated Spearman correlation ρ, the standard error on the
Fisher scale is                                   r
                                                     1 + ρ2 /2
                                  SE[atanh(ρ)] =               .                          (A4)
                                                       n−3
We transformed atanh(ρ) ± 1.96 SE back to the correlation scale to obtain the interval limits.
This approximation treats clubs as independent within a league-season.
    To examine where teams began their presses, we averaged the carrier’s longitudinal
position over the onsets of each team’s presses. We ranked teams by this mean position and
by expected-goal difference per match within the same league-season. Because the carrier’s
coordinate increases with distance from the carrier’s own goal line, a smaller value places
the press closer to the carrier’s own goal, which the pressing team is attacking. Spearman’s
correlation was negative in all 29 league-seasons (median ρ = −0.67, range −0.89 to −0.29).
Teams with higher expected-goal difference thus tended to begin their presses closer to that
goal. Estimating how much starting position explains the association between expected press
value and expected-goal difference would require an adjusted comparison.
    Temperature scaling had little effect on team rankings. The median within-season
Spearman correlation between rankings with and without it was 0.997. Of the 599 team-
seasons, 486 kept their rank, 585 stayed within one place, and none moved more than three
places.
Table A7: Expected press value and season performance. Within-season Spearman
correlations with expected-goal difference (xGD) and points per match. Intervals use the
Bonett-Wright approximation. Daggers mark the five outside league-seasons.

           League-season           Teams xGD ρ 95% interval Points ρ 95% interval
           Bundesliga 2020/21         18    0.74 [0.36, 0.91]     0.75 [0.39, 0.91]
           Bundesliga 2021/22         18    0.39 [−0.11, 0.73]    0.43 [−0.07, 0.76]


                                             31
           League-season             Teams xGD ρ 95% interval Points ρ 95% interval
           Bundesliga 2022/23           18    0.28   [−0.22, 0.67]   0.05   [−0.43, 0.50]
           Bundesliga 2023/24           18    0.54   [0.06, 0.81]    0.50   [0.02, 0.80]
           Bundesliga 2024/25           18    0.64   [0.21, 0.87]    0.58   [0.11, 0.84]
           Bundesliga 2025/26†          18    0.76   [0.39, 0.92]    0.81   [0.49, 0.94]
           Premier League 2020/21       20    0.55   [0.11, 0.81]    0.40   [−0.07, 0.72]
           Premier League 2021/22       20    0.67   [0.28, 0.87]    0.50   [0.05, 0.78]
           Premier League 2022/23       20    0.60   [0.17, 0.84]    0.59   [0.16, 0.83]
           Premier League 2023/24       20    0.52   [0.07, 0.79]    0.45   [−0.02, 0.75]
           Premier League 2024/25       20    0.58   [0.14, 0.82]    0.47   [0.01, 0.77]
           Premier League 2025/26†      20    0.67   [0.28, 0.87]    0.59   [0.16, 0.83]
           La Liga 2020/21              20    0.58   [0.15, 0.83]    0.24   [−0.23, 0.62]
           La Liga 2021/22              20    0.40   [−0.08, 0.72]   0.20   [−0.27, 0.59]
           La Liga 2022/23              20    0.47   [0.01, 0.76]    0.30   [−0.17, 0.66]
           La Liga 2023/24              20    0.25   [−0.22, 0.63]   0.45   [−0.01, 0.76]
           La Liga 2024/25              20    0.55   [0.10, 0.81]    0.43   [−0.04, 0.74]
           La Liga 2025/26†             20    0.33   [−0.15, 0.68]   0.14   [−0.33, 0.55]
           Ligue 1 2025/26†             18    0.81   [0.50, 0.94]    0.80   [0.47, 0.93]
           MLS 2021                     27    0.48   [0.10, 0.74]    0.00   [−0.38, 0.38]
           MLS 2022                     28    0.26   [−0.13, 0.58]   0.17   [−0.22, 0.51]
           MLS 2023                     29    0.20   [−0.18, 0.53]   0.14   [−0.24, 0.49]
           MLS 2024                     29    0.16   [−0.22, 0.50]   0.11   [−0.27, 0.46]
           Serie A 2020/21              20    0.67   [0.27, 0.87]    0.74   [0.40, 0.90]
           Serie A 2021/22              20    0.40   [−0.08, 0.72]   0.37   [−0.11, 0.70]
           Serie A 2022/23              20    0.45   [−0.02, 0.75]   0.48   [0.02, 0.77]
           Serie A 2023/24              20    0.26   [−0.22, 0.63]   0.20   [−0.27, 0.60]
           Serie A 2024/25              20    0.36   [−0.11, 0.70]   0.32   [−0.15, 0.68]
           Serie A 2025/26†             20    0.56   [0.12, 0.82]    0.69   [0.31, 0.88]



E     Counterfactual positioning experiments
E.1     Pressure-event eligibility and carrier identification
At a recorded pressure event, the actor named in the event record is the presser. To score
that defender’s position, we also needed to identify the opposing ball carrier and locate that
player among the opponents in the pressure frame. We required one outfield actor at the
recorded pressure location, at least four player nodes, and a valid polygon marking the visible
area. We considered each recorded pressure separately, so several pressures could precede the
same regain.
    To establish who controlled the ball when pressure began, we looked for opposing passes,
carries, and dribbles with a frame within half a second of the pressure on either side. We
required a controlling action at the pressure time, a carry spanning that time, or control
actions by the same player on either side. We discarded assignments when another player
controlled the ball, the ball had been released or was in flight, or play had stopped.
    Once we had identified the carrier in a nearby frame, we matched players in that frame
to players in the pressure frame. A pair had to agree on team and goalkeeper status. For

                                               32
complete matching, we allowed a common positional offset of up to 3 meters if the offsets
estimated separately for the two teams agreed within 0.5 meters. After alignment, paired
players could be at most 0.5 + 12|∆t| meters apart, where ∆t is the time between frames in
seconds. We accepted a carrier location only if every feasible complete matching placed the
carrier at that point.
    When complete matching failed, we tried a partial match using the original coordinates.
It had to include players from both teams, at least four players in total, and at least 80% of
the players in the smaller frame. Every matching with the largest feasible number of pairs
had to agree on the carrier’s location. If usable reference frames disagreed, we excluded the
pressure.
    We checked carrier identification on events whose carrier was known because the carrier
was the recorded actor. We hid the actor and applied the same half-second matching rule,
which accepted 20,137 of 713,114 masked targets. Every accepted assignment named the
correct player, and 15 (0.07%) placed that player at the wrong point in the frame. Because a
pressure event names only the presser, these known-carrier events provide our reference for
assignment error.
    To ensure there was room to test positions around the presser, we checked eight equally
spaced directions at distances of 1.25 and 2 meters. At each distance at least four directions
had to yield a valid position under the pitch, visibility, and player-separation rules in
Section E.3. We applied this check before sampling the 64 candidate positions. Of 132,415
recorded pressures across all 380 Premier League fixtures, 20,293 met the carrier, frame,
space, and outcome requirements. These involved 476 named pressers.
    Of the 20,293 accepted Premier League pressures, 12,843 used a reference event at or
before the pressure and 7,450 used one after it. A later reference helped establish who had
the ball at the time of pressure. We excluded reference timing and evidence of the subsequent
regain from the classifier inputs.
    For the high-press experiment, we then required the carrier to be in the possession team’s
own half, with a visible pressing outfielder within 6.4 meters and a boundary-inclusive pressure
score above 0.65 (Section A.1). Applied at the observed positions, these conditions retained
8,607 pressures by 452 players. We kept this set of presses fixed when moving the presser.

E.2     Regain outcome and model fitting
We started the five-second outcome window at the recorded pressure. A completed pressing-
team pass, a carry or shot by that team, or a goalkeeper action that secured the ball (a
successful collection, a keeper-sweeper claim, or a won smother) established control directly.
A successful recovery, interception, or won tackle required confirmation. Among the next
two on-ball events, we required a pressing-team pass, carry, or shot within two seconds and
before any opponent contact or stoppage. A pass used for confirmation could be incomplete.
A regain beginning within five seconds could therefore be confirmed shortly after the window
ended. We counted a favorable restart without prior control as no regain. We excluded
observations if the period or event record ended before we could determine the outcome.


                                              33
    We fitted the binary XGBoost classifier using only observed positions from the 20,293
eligible pressures. Each pressure received equal training weight. We calculated the 26 inputs
in Table A2 at the pressure event, used preceding play for context, and constructed the
two team shapes independently (Section B.1). We divided matches into five folds without
shuffling. Each fit used 250 boosting rounds with XGBoost’s histogram method, maximum
depth 3, learning rate 0.04, minimum child weight 10, L2 penalty 1, full row and column
sampling, and the training-fold regain frequency as its starting probability. We used the
resulting binary probabilities directly to score each held-out match, including the alternative
positions tested in that match.
    Across all eligible pressures, 3,593 ended in controlled regains. Mean predicted regain
probability was 17.67%, compared with 17.71% observed. Held-out AUC was 0.630, average
precision was 0.249 against a base rate of 0.177, and log loss was 0.452 against 0.467 for a
constant prediction at the base rate. In the subset of 8,607 high presses used in Fig. 4, 1,473
ended in controlled regains. AUC was 0.625, with a mean predicted regain probability of
17.08% and an observed rate of 17.11%.

E.3     Alternative positions and network reconstruction
We sampled positions in a ring around the observed presser so that equal areas of the ring
received equal sampling weight. For each eligible high press, we took the first 64 points (u, v)
of a two-dimensional scrambled Sobol sequence in the unit square,√using a seed derived from
the match and event identifiers. We set the displacement to r = 0.25 + 3.75u meters and
its angle to θ = 2πv relative to the direction from the presser to the carrier. This gives radii
between 0.5 and 2 meters.
    A candidate had to lie inside the pitch and the visible area, at least 0.5 meters from every
other visible player. We discarded invalid candidates without replacing them. Of 550,848
proposals across 8,607 high presses, 540,886 were valid. Each pressure retained between 32
and 64 alternatives.
    At each valid position we moved only the recorded presser and rebuilt the pressure links,
passing links, Voronoi cells, and team shapes. We retained the preceding play as observed.
For a feature measuring change, we therefore subtracted the same preceding value from the
newly calculated current value. We scored all positions for a pressure with the classifier fitted
without that match and subtracted the mean alternative prediction from the observed-position
prediction (Eq. 2).
    Moving a presser changes the pressure on the carrier and, because the preceding play
was held fixed, also the change in carrier pressure since the preceding observation. To see
how much the scores depended on this second input, we rescored the same 8,607 presses and
540,886 alternatives with the same fitted models, holding the change in carrier pressure at
its observed value while recalculating current pressure and space at each alternative. Mean
position quality fell from 0.391 to 0.067 percentage points (95% fixture-bootstrap interval
[0.038, 0.096]). When we also held the changes in carrier space and forward-receiver space at
their observed values, it was 0.028 percentage points ([0.002, 0.054]). Across the 181 ranked
players, Spearman’s correlation with the original scores was 0.79 with the pressure change

                                               34
held fixed and 0.74 with all three changes held fixed, and five and three of the original top ten,
respectively, remained in the top ten. The correlation between club means and season points
fell from 0.58 to 0.25 and 0.27. The estimated advantage therefore depended substantially on
updating the features that describe how the press had developed.

E.4     Aggregation and uncertainty
To calculate club and player means, we gave each eligible high press equal weight. We
assigned each press to the pressing club and combined a player’s presses across clubs using
the provider’s player identifier. The player ranking required at least 15 eligible high presses
and 1,350 Premier League minutes. We summed unrounded provider minutes across fixtures
and clubs before applying the minutes threshold. The 181 players who met both conditions
entered Fig. 4c. Club means included every eligible press. For a 95% interval around an
individual player or club mean, we resampled its contributing fixtures with replacement 2,000
times, keeping all eligible high presses from each sampled fixture.
    For the association between mean position quality and season points across the 20 clubs,
we drew 380 whole fixtures with replacement in each of 10,000 draws. Within each draw,
we recomputed the club means together and correlated them with the clubs’ actual final
points totals. The observed Spearman correlation was 0.576, with a 95% percentile interval
of [−0.035, 0.643] (Fig. 4b). To keep the number of fixtures per club fixed, we also resampled
38 complete official matchweeks with replacement in each of 10,000 draws. Each club played
once per matchweek, giving it 38 fixtures in every draw. The corresponding interval was
[0.015, 0.624].

E.5     Sampling and temporal checks
To check whether 64 proposals were sufficient to estimate the local average, we recalculated
each pressure’s score using the valid positions among the first 32 proposals. Both calculations
used the same observed position, classifier, and ordering of proposals. Across all 8,607 high
presses, the median absolute difference was 0.052 percentage points and the 95th percentile
was 0.218 percentage points.
    We estimated each player’s mean separately for fixtures played before January 1, 2026
and for fixtures played on or after that date, requiring at least five eligible high presses across
at least three matches in each half. Both halves used the same match-held-out scores from
classifiers fitted across the whole season. Among the 197 players who qualified, Spearman’s
correlation between the two rankings was 0.067 (approximate 95% interval [−0.07, 0.20]).
With half a season of presses per player, two rankings would agree only partly even if each
player’s positioning were stable. To gauge how much, we reassigned each player’s matches
to the two halves at random, keeping the number of that player’s matches in each half, so
that any lasting difference between players appeared equally in both halves. Over 1,000 such
reassignments, the median correlation was 0.13 (central 95% range 0.03 to 0.22). When we
instead shuffled presses among players within each half, which removes any lasting difference
between players, the median was −0.01 (−0.14 to 0.13). The observed correlation fell in the

                                                35
lower part of the first range and the upper part of the second. Separating lasting positional
habits from the particular situations players faced will therefore require more presses per
player than half a season provides.

E.6     Applying the regain model to the 2026 men’s World Cup
The 2026 men’s World Cup provided a separate test of the regain model trained on Premier
League pressures. We applied the same carrier-identification, pressure-eligibility, and outcome
rules to the 103 of 104 fixtures with both event and 360 data. We identified 1,360 eligible high
presses and obtained 84,928 valid alternatives using the sampling procedure in Section E.3.
At each observed and alternative position, we averaged the five Premier League classifiers’
regain probabilities. We then calculated position quality within each pressure and averaged
those scores within each player. No World Cup data were used to fit the classifiers.
    We evaluated the predictions at the observed positions against the recorded outcomes.
There were 219 controlled regains within five seconds among 1,360 high presses. The AUC was
0.641 (95% percentile interval [0.602, 0.678], resampling 103 whole fixtures with replacement
in each of 10,000 draws). Mean position quality across the high presses was 0.37 percentage
points, compared with 0.39 in the Premier League. For the player ranking, we counted
eligible pressures in the 103 fixtures with frames and tournament minutes in all 104 fixtures.
Sixty-three players had at least five eligible high presses and at least 180 minutes.


F     High-press position quality by player
Table A8 lists every player who logged Premier League minutes in 2025/26 and ranks the 452
who had at least one eligible high press by their mean position quality (Eq. 2). Figure 4c
shows the ten highest means among the 181 players with at least 15 eligible high presses and
at least 1,350 minutes, who appear in bold. Players with few presses fill both ends of the
table: each of the 26 players ranked above Jayden Bogle, first in Fig. 4c, had eight or fewer
eligible high presses, and each of the 37 ranked below the lowest-ranked player who qualified
for the figure had 13 or fewer.
Table A8: High-press position quality in the 2025/26 Premier League. The table
lists all 537 players who logged league minutes. Scores are mean observed-minus-alternative
differences in predicted five-second regain probability, in percentage points per high press.
Ranks use unrounded scores across all players with a score. Exact ties share a rank. Bold
rows identify players with at least 15 eligible high presses and 1,350 league minutes. A dash
indicates that the player had no eligible high presses.

                                                                         High     Position
 Rank Player                          Club(s)                  Minutes presses quality (pp)
      1 Virgil van Dijk               Liverpool                  3,848.7       1        +4.638
      2 Arthur Masuaku                Sunderland                   141.5       1        +4.373
                                                                     Continued on the next page


                                                36
Table A8 continued
                                                                    High     Position
Rank Player                       Club(s)                 Minutes presses quality (pp)
    3   Christian Nørgaard        Arsenal                     145.0      1         +4.150
    4   Matt Doherty              Wolves                      852.6      2         +3.803
    5   Nathan Collins            Brentford                 3,332.6      6         +3.789
    6   Dane Scarlett             Tottenham Hotspur            20.3      1         +3.415
    7   Mateo Kovačić             Manchester City             170.2      3         +3.234
    8   Saša Kalajdžić            Wolves                       21.3      1         +2.732
    9   Jorge Cuenca              Fulham                    1,047.3      5         +2.729
   10   Emmanuel Agbadou          Wolves                    1,228.3      2         +2.686
   11   Adam Smith                AFC Bournemouth           1,210.7      8         +2.556
   12   Luke O’Nien               Sunderland                  679.1      1         +2.427
   13   Myles Lewis-Skelly        Arsenal                     848.0      3         +2.352
   14   Wataru Endo               Liverpool                   222.4      1         +2.304
   15   Arnaud Kalimuendo         Nottingham Forest           144.4      5         +2.153
   16   Alex Tóth                 AFC Bournemouth             198.1      4         +2.141
   17   Victor Lindelöf           Aston Villa               1,063.3      1         +2.123
   18   Morato                    Nottingham Forest         1,525.7      3         +2.029
   19   David Møller Wolfe        Wolves                    1,185.1      7         +1.994
   20   Facundo Buonanotte        Chelsea; Leeds United        96.6      4         +1.921
   21   Andy Irving               West Ham                    206.5      5         +1.761
   22   Max Alleyne               Manchester City             146.9      1         +1.758
   23   Ibrahima Konaté           Liverpool                 3,431.4      7         +1.751
   24   Matthijs de Ligt          Manchester United         1,308.0      8         +1.748
   25   Noussair Mazraoui         Manchester United         1,112.6      8         +1.729
   26   William Saliba            Arsenal                   2,934.3      6         +1.727
   27   Jayden Bogle              Leeds United             3,043.0      22        +1.667
   28   Adrien Truffert           AFC Bournemouth          3,772.4      18        +1.532
   29   Tosin Adarabioyo          Chelsea                     935.8      3         +1.522
   30   Bafodé Diakité            AFC Bournemouth           1,448.7      4         +1.493
   31   Cristian Romero           Tottenham Hotspur         2,057.2     11         +1.492
   32   Rodri                     Manchester City          1,676.0      16        +1.482
   33   Luke Shaw                 Manchester United        3,513.4      19        +1.448
   34   Chadi Riad                Crystal Palace              619.1      1         +1.414
   35   Mats Wieffer              Brighton                 2,108.8      20        +1.409
   36   Guido Rodríguez           West Ham                    204.8      5         +1.398
   37   Joe Gomez                 Liverpool                   723.4      4         +1.394
   38   Marcos Senesi             AFC Bournemouth           3,672.8      8         +1.382
   39   Andy Robertson            Liverpool                 1,325.1      2         +1.369
   40   Konstantinos Mavropanos   West Ham                  2,820.7      3         +1.360
   41   Lewis Hall                Newcastle United         2,472.0      20        +1.355
   42   Destiny Udogie            Tottenham Hotspur         1,483.9      7         +1.349
   43   Souza                     Tottenham Hotspur           157.8      1         +1.339
   44   Vitalii Mykolenko         Everton                  3,262.4      20        +1.331
   45   Ashley Barnes             Burnley                      99.7      2         +1.318
   46   Igor Julio                West Ham                    132.2      2         +1.315
   47   James Tarkowski           Everton                   3,678.5      4         +1.313
   48   Joško Gvardiol            Manchester City           1,514.3      8         +1.302
   49   Pau Torres                Aston Villa               1,884.6      4         +1.247
                                                                Continued on the next page

                                            37
Table A8 continued
                                                                High     Position
Rank Player                     Club(s)               Minutes presses quality (pp)
   50   Merlin Röhl             Everton                   767.8     13         +1.244
   51   Ladislav Krejčí         Wolves                  2,594.5      6         +1.206
   52   Harrison Reed           Fulham                    134.8      4         +1.183
   53   Wilfried Gnonto         Leeds United              686.8     11         +1.167
   54   Fer López               Wolves                    287.9      8         +1.152
   55   Wilson Isidor           Sunderland             1,356.2      19        +1.147
   56   Trevoh Chalobah         Chelsea                 3,145.4      5         +1.145
   57   Tammy Abraham           Aston Villa               356.8      5         +1.142
   58   Sander Berge            Fulham                 3,210.9      42        +1.123
   59   Marc Guiu               Chelsea; Sunderland       333.3      6         +1.120
   60   Jean-Clair Todibo       West Ham                2,020.8      4         +1.118
   61   Joe Willock             Newcastle United        1,140.4     19         +1.114
   62   Jurriën Timber          Arsenal                2,737.8      21        +1.095
   63   Tyrone Mings            Aston Villa             1,471.8      1         +1.077
   64   Frank Onyeka            Brentford                 126.6      2         +1.074
   65   Matt O’Riley            Brighton                  233.2      9         +1.071
   66   André                   Wolves                 3,066.3      47        +1.069
   67   Carlos Baleba           Brighton               1,787.5      32        +1.063
   68   Kenny Tete              Fulham                  1,971.1      9         +1.061
   69   Joachim Andersen        Fulham                  3,193.4     13         +1.048
   70   Declan Rice             Arsenal                3,440.2      16        +1.026
   71   Sepp van den Berg       Brentford               3,112.6      3         +1.022
   72   Daniel James            Leeds United              655.0      9         +1.019
   73   Axel Disasi             West Ham                1,375.1      5         +1.012
   74   Jan Paul van Hecke      Brighton                3,578.6     14         +1.007
   75   Pascal Struijk          Leeds United            3,265.8     11         +1.003
   76   James Hill              AFC Bournemouth         2,375.0      7         +0.993
   77   Lamare Bogarde          Aston Villa             1,213.1     21         +0.992
   78   Freddie Potts           West Ham                1,296.4     13         +0.988
   79   Zeki Amdouni            Burnley                   102.0      1         +0.987
   80   Malick Thiaw            Newcastle United        3,365.3      9         +0.986
   81   Reinildo Mandava        Sunderland              2,199.7     11         +0.983
   82   Curtis Jones            Liverpool              2,206.4      30        +0.970
   83   Jamaldeen Jimoh-Aloba   Aston Villa                15.9      1         +0.968
   84   Michael Keane           Everton                 2,875.8      8         +0.955
   85   Rúben Dias              Manchester City         2,389.8      6         +0.944
   86   Lutsharel Geertruida    Sunderland              1,924.6     10         +0.936
   87   Youri Tielemans         Aston Villa            2,028.1      31        +0.932
   88   Michael Kayode          Brentford              3,624.1      29        +0.925
   89   Ben Davies              Tottenham Hotspur         147.2      2         +0.921
   90   Joël Veltman            Brighton                1,226.6     12         +0.912
   91   Hannibal Mejbri         Burnley                1,378.0      27        +0.912
   92   Maxence Lacroix         Crystal Palace          3,419.5     10         +0.902
   93   Ryan Sessegnon          Fulham                 2,044.3      17        +0.897
   94   Ola Aina                Nottingham Forest       1,745.1      9         +0.893
   95   Neco Williams           Nottingham Forest      3,530.1      25        +0.862
   96   Jaydee Canvot           Crystal Palace          1,507.5      8         +0.851
                                                            Continued on the next page

                                          38
Table A8 continued
                                                               High     Position
Rank Player                      Club(s)             Minutes presses quality (pp)
   97   Martín Zubimendi         Arsenal              3,305.9      40        +0.844
   98   Josh Cullen              Burnley              1,667.0      18        +0.824
   99   Gabriel Magalhães        Arsenal               3,089.2      5         +0.814
  100   Nordi Mukiele            Sunderland           3,084.5      18        +0.794
  101   Manuel Ugarte            Manchester United     1,024.2     18         +0.793
  102   Max Kilman               West Ham              1,758.5      4         +0.787
  103   Tomáš Souček             West Ham              2,467.5     10         +0.786
  104   Rodrigo Bentancur        Tottenham Hotspur    2,075.3      21        +0.783
  105   Joël Piroe               Leeds United            360.6      3         +0.781
  106   Jacob Bruun Larsen       Burnley               1,184.5     23         +0.772
  107   Igor Jesus               Nottingham Forest    2,498.3      51        +0.761
  108   Harvey Barnes            Newcastle United     2,229.2      24        +0.761
  109   Tyler Adams              AFC Bournemouth      1,951.6      36        +0.743
  110   Charalampos Kostoulas    Brighton                497.7     16         +0.739
  111   Dennis Cirkin            Sunderland              369.3      8         +0.732
  112   Jarrod Bowen             West Ham             3,750.5      36        +0.718
  113   Chris Richards           Crystal Palace        3,159.6     10         +0.718
  114   Murillo                  Nottingham Forest     2,336.5      8         +0.713
  115   Gabriel Martinelli       Arsenal               1,258.0     16         +0.711
  116   John Stones              Manchester City         503.8      2         +0.705
  117   Taiwo Awoniyi            Nottingham Forest       604.7      8         +0.702
  118   Will Hughes              Crystal Palace       1,761.7      31        +0.697
  119   Ferdi Kadıoğlu           Brighton             3,480.6      30        +0.697
  120   Pablo Felipe             West Ham                901.1     34         +0.693
  121   Marc Cucurella           Chelsea              3,044.3      21        +0.691
  122   Rodrigo Muniz            Fulham                1,107.4     11         +0.691
  123   Idrissa Gueye            Everton              2,279.9      40        +0.689
  124   Riccardo Calafiori       Arsenal              1,876.8      17        +0.687
  125   Gabriel Jesus            Arsenal                 502.9     11         +0.677
  126   Sven Botman              Newcastle United      2,075.2      6         +0.673
  127   Alexander Isak           Liverpool               769.4     10         +0.673
  128   Alex Scott               AFC Bournemouth      3,143.0      48        +0.670
  129   Florentino Luís          Burnley              2,308.9      30        +0.669
  130   Enzo Fernández           Chelsea              3,485.1      50        +0.666
  131   Taty Castellanos         West Ham             1,471.0      29        +0.666
  132   Jordan Henderson         Brentford            2,155.5      28        +0.660
  133   Granit Xhaka             Sunderland           3,243.6      34        +0.652
  134   Phil Foden               Manchester City      2,313.3      55        +0.640
  135   Nathaniel Clyne          Crystal Palace          659.8     11         +0.633
  136   Nico O’Reilly            Manchester City      2,920.2      40        +0.626
  137   Iliman Ndiaye            Everton              3,041.6      36        +0.626
  138   Donyell Malen            Aston Villa             755.9     11         +0.626
  139   Mikkel Damsgaard         Brentford            2,275.1      50        +0.620
  140   Jean-Ricner Bellegarde   Wolves               1,385.0      20        +0.620
  141   Jeremie Frimpong         Liverpool             1,176.9     17         +0.620
  142   James Justin             Leeds United         2,157.8      20        +0.619
  143   Ilia Gruev               Leeds United         1,480.0      23        +0.615
                                                           Continued on the next page

                                           39
Table A8 continued
                                                            High     Position
Rank Player                   Club(s)             Minutes presses quality (pp)
  144   Patrick Dorgu         Manchester United    1,616.6      19        +0.615
  145   Maxim De Cuyper       Brighton             1,597.0      22        +0.612
  146   Leandro Trossard      Arsenal              2,191.4      26        +0.600
  147   Mohamed Salah         Liverpool            2,403.5      26        +0.597
  148   Alysson               Aston Villa              69.4      1         +0.593
  149   Djed Spence           Tottenham Hotspur    2,336.2      22        +0.590
  150   Matheus Nunes         Manchester City      3,168.3      24        +0.589
  151   Lucas Pires           Burnley              1,591.4      26        +0.588
  152   Stefanos Tzimas       Brighton                196.4     10         +0.584
  153   Dominik Szoboszlai    Liverpool            3,628.6      63        +0.582
  154   Sandro Tonali         Newcastle United     2,812.8      60        +0.577
  155   Ben Doak              AFC Bournemouth         177.0      2         +0.572
  156   Kobbie Mainoo         Manchester United    1,896.7      20        +0.570
  157   Marcus Tavernier      AFC Bournemouth      2,981.4      53        +0.568
  158   Chris Wood            Nottingham Forest       962.3     18         +0.553
  159   Jack Grealish         Everton              1,774.4      21        +0.545
  160   Santiago Bueno        Wolves                2,840.1      6         +0.545
  161   Samuel Chukwueze      Fulham                1,204.2     14         +0.544
  162   Nayef Aguerd          West Ham                196.9      1         +0.544
  163   Yankuba Minteh        Brighton             2,634.2      49        +0.542
  164   Amadou Onana          Aston Villa           1,945.9     12         +0.536
  165   Aaron Hickey          Brentford               800.1     11         +0.535
  166   Alexis Mac Allister   Liverpool            2,980.6      58        +0.535
  167   Lesley Ugochukwu      Burnley              2,543.2      40        +0.530
  168   Tyrick Mitchell       Crystal Palace       3,608.9      52        +0.527
  169   Ryan Christie         AFC Bournemouth       1,115.5     17         +0.524
  170   Pascal Groß           Brighton             1,818.9      29        +0.521
  171   Wesley Fofana         Chelsea               1,908.2      4         +0.520
  172   Noah Sadiki           Sunderland           3,222.6      46        +0.517
  173   Lukas Nmecha          Leeds United          1,274.3     24         +0.511
  174   Nico González         Manchester City      1,750.2      26        +0.509
  175   Sean Longstaff        Leeds United          1,181.0     37         +0.508
  176   Lucas Paquetá         West Ham             1,647.3      30        +0.498
  177   Fábio Carvalho        Brentford               140.5      5         +0.498
  178   Bruno Fernandes       Manchester United    3,397.9      81        +0.497
  179   Jacob Ramsey          Newcastle United     1,680.5      31        +0.494
  180   Gabriel Gudmundsson   Leeds United         2,892.0      26        +0.493
  181   Marcus Edwards        Burnley               1,185.0     14         +0.493
  182   Moisés Caicedo        Chelsea              3,127.5      35        +0.490
  183   Reece James           Chelsea              2,206.6      16        +0.486
  184   Anthony Gordon        Newcastle United     1,951.4      49        +0.479
  185   Jadon Sancho          Aston Villa             979.9      4         +0.478
  186   Jérémy Doku           Manchester City      1,953.4      24        +0.475
  187   Jacob Murphy          Newcastle United     1,820.6      43        +0.471
  188   Kevin Schade          Brentford            3,000.5      32        +0.469
  189   Yehor Yarmoliuk       Brentford            2,915.8      65        +0.465
  190   Jhon Arias            Wolves                1,253.8     29         +0.464
                                                        Continued on the next page

                                        40
Table A8 continued
                                                                  High     Position
Rank Player                    Club(s)                  Minutes presses quality (pp)
  191   Quilindschy Hartman    Burnley                    2,006.8     11         +0.464
  192   Jefferson Lerma        Crystal Palace             1,981.1     10         +0.463
  193   Keane Lewis-Potter     Brentford                 2,209.4      24        +0.462
  194   Mateus Fernandes       West Ham                  3,299.2      41        +0.461
  195   Piero Hincapié         Arsenal                    2,000.3      8         +0.456
  196   Ibrahim Sangaré        Nottingham Forest         2,279.5      39        +0.456
  197   James Milner           Brighton                     906.0     14         +0.453
  198   Tijjani Reijnders      Manchester City           1,789.9      37        +0.450
  199   Bruno Guimarães        Newcastle United          2,758.6      59        +0.448
  200   Christantus Uche       Crystal Palace               259.0      9         +0.448
  201   John McGinn            Aston Villa               2,303.3      16        +0.448
  202   Adam Wharton           Crystal Palace            2,800.3      40        +0.444
  203   Matty Cash             Aston Villa               3,312.7      21        +0.442
  204   Vitaly Janelt          Brentford                 1,647.5      28        +0.439
  205   Malo Gusto             Chelsea                   2,518.8      22        +0.438
  206   Andrey Santos          Chelsea                    1,417.0     14         +0.429
  207   Martin Ødegaard        Arsenal                   1,513.5      21        +0.423
  208   Mohamadou Kanté        West Ham                     126.8      3         +0.408
  209   Jørgen Strand Larsen   Crystal Palace; Wolves    2,544.7      50        +0.406
  210   Lisandro Martínez      Manchester United          1,367.8      4         +0.405
  211   Sebastiaan Bornauw     Leeds United                 480.6      2         +0.405
  212   Ollie Watkins          Aston Villa               3,077.7      37        +0.397
  213   Enzo Le Fée            Sunderland                3,256.4      58        +0.388
  214   Anthony Elanga         Newcastle United          1,535.7      22        +0.381
  215   Timothy Castagne       Fulham                     2,092.8      7         +0.380
  216   Georginio Rutter       Brighton                  1,955.0      37        +0.379
  217   Roméo Lavia            Chelsea                      458.9      5         +0.376
  218   Jackson Tchatchoua     Wolves                    2,073.0      15        +0.373
  219   Richarlison            Tottenham Hotspur         2,213.0      47        +0.366
  220   Viktor Gyökeres        Arsenal                   2,487.5      33        +0.362
  221   Bernardo Silva         Manchester City           3,106.2      73        +0.361
  222   Kevin Danso            Tottenham Hotspur          1,722.0      2         +0.360
  223   Callum Marshall        West Ham                      71.9      4         +0.357
  224   Yasin Ayari            Brighton                  2,166.0      38        +0.357
  225   Callum Hudson-Odoi     Nottingham Forest         1,997.0      22        +0.354
  226   Conor Bradley          Liverpool                  1,030.0     10         +0.351
  227   Saša Lukić             Fulham                    1,916.0      44        +0.349
  228   Olivier Boscagli       Brighton                     900.0      1         +0.344
  229   Savinho                Manchester City              979.2      9         +0.336
  230   Eddie Nketiah          Crystal Palace               510.6      6         +0.333
  231   Lewis Dunk             Brighton                   3,172.5      7         +0.332
  232   Erling Haaland         Manchester City           3,255.8      44        +0.331
  233   Anton Stach            Leeds United              2,598.5      44        +0.330
  234   Eberechi Eze           Arsenal; Cr. Palace       2,104.6      37        +0.329
  235   Casemiro               Manchester United         2,767.2      34        +0.324
  236   Raúl Jiménez           Fulham                    2,411.6      41        +0.323
  237   Micky van de Ven       Tottenham Hotspur         3,417.5      21        +0.323
                                                              Continued on the next page

                                         41
Table A8 continued
                                                                    High     Position
Rank Player                     Club(s)                   Minutes presses quality (pp)
  238   Ryan Yates              Nottingham Forest             754.4     11         +0.321
  239   Rayan Cherki            Manchester City            1,986.2      20        +0.320
  240   James McAtee            Nottingham Forest             402.0     12         +0.317
  241   Matheus Cunha           Manchester United          2,725.8      43        +0.317
  242   Simon Adingra           Sunderland                    717.4     16         +0.315
  243   Maxime Estève           Burnley                     3,244.0      3         +0.312
  244   Antoine Semenyo         Bournemo.; Man. City       3,531.1      56        +0.305
  245   Ezri Konsa              Aston Villa                 3,367.2      5         +0.294
  246   Amad Diallo             Manchester United          2,593.2      27        +0.292
  247   Tyler Dibling           Everton                       419.9      8         +0.292
  248   Evann Guessand          Aston Villa; Cr. Palace     1,063.0     10         +0.291
  249   Pedro Porro             Tottenham Hotspur          3,132.8      15        +0.290
  250   Elliot Anderson         Nottingham Forest          3,657.2      72        +0.289
  251   Dan Burn                Newcastle United            2,492.9     13         +0.289
  252   Alex Iwobi              Fulham                     2,620.9      20        +0.286
  253   Radu Drăgus, in         Tottenham Hotspur             607.5      1         +0.284
  254   Dwight McNeil           Everton                     1,271.4     21         +0.278
  255   João Pedro              Chelsea                    2,933.5      43        +0.278
  256   Emile Smith Rowe        Fulham                     2,109.6      54        +0.273
  257   Nikola Milenković       Nottingham Forest           3,730.3      6         +0.266
  258   Trai Hume               Sunderland                 3,380.3      36        +0.261
  259   Florian Wirtz           Liverpool                  2,608.6      48        +0.257
  260   El Hadji Malick Diouf   West Ham                    2,969.4     11         +0.256
  261   Jorrel Hato             Chelsea                     1,308.8     10         +0.252
  262   Mateus Mané             Wolves                     2,021.9      52        +0.251
  263   Alejandro Garnacho      Chelsea                    1,423.1      23        +0.251
  264   Danny Welbeck           Brighton                   2,479.2      56        +0.251
  265   Jean-Philippe Mateta    Crystal Palace             2,428.8      34        +0.247
  266   Nicolás Domínguez       Nottingham Forest           1,304.5     34         +0.239
  267   Tom Cairney             Fulham                        915.9      8         +0.237
  268   Adam Armstrong          Wolves                      1,251.0     27         +0.235
  269   Nick Woltemade          Newcastle United           2,100.0      74        +0.234
  270   Romelle Donovan         Brentford                      69.6      1         +0.232
  271   David Brooks            AFC Bournemouth            1,376.6      20        +0.232
  272   Marshall Munetsi        Wolves                        973.2     27         +0.231
  273   Yoane Wissa             Newcastle United              658.2     10         +0.230
  274   Aaron Wan-Bissaka       West Ham                   2,318.8      19        +0.229
  275   Igor Thiago             Brentford                  3,646.3      84        +0.224
  276   Dominic Calvert-Lewin   Leeds United               3,001.8      50        +0.224
  277   Noah Okafor             Leeds United               1,702.9      27        +0.222
  278   Carlos Alcaraz          Everton                       800.6     20         +0.221
  279   Kyle Walker             Burnley                    3,441.9      39        +0.219
  280   Hugo Ekitiké            Liverpool                  1,990.2      29        +0.215
  281   Thierno Barry           Everton                    2,116.3      49        +0.215
  282   Morgan Gibbs-White      Nottingham Forest          3,356.0      61        +0.207
  283   Mathys Tel              Tottenham Hotspur          1,554.0      22        +0.206
  284   Liam Delap              Chelsea                     1,295.9     23         +0.202
                                                                Continued on the next page

                                          42
Table A8 continued
                                                                    High     Position
Rank Player                     Club(s)                   Minutes presses quality (pp)
  285   Tim Iroegbunam          Everton                    1,660.5      22        +0.202
  286   Jake O’Brien            Everton                     3,422.6      6         +0.202
  287   Lyle Foster             Burnley                    1,525.3      24        +0.190
  288   Noni Madueke            Arsenal                     1,335.6     21         +0.187
  289   Dango Ouattara          Brentford                  2,517.0      44        +0.186
  290   Oscar Bobb              Fulham; Manchester City     1,182.3     28         +0.185
  291   Hugo Bueno              Wolves                     2,638.1      23        +0.181
  292   Dominic Solanke         Tottenham Hotspur           1,125.3     21         +0.180
  293   Bryan Mbeumo            Manchester United          2,838.3      45        +0.176
  294   Tom Edozie              Wolves                         25.6      2         +0.163
  295   João Palhinha           Tottenham Hotspur          2,486.2      40        +0.157
  296   Daichi Kamada           Crystal Palace             2,080.9      28        +0.150
  297   Hwang Hee-chan          Wolves                     1,574.9      33        +0.149
  298   Mathias Jensen          Brentford                  2,490.2      41        +0.145
  299   Yeremy Pino             Crystal Palace             2,255.0      45        +0.145
  300   Leon Bailey             Aston Villa                   547.2      6         +0.134
  301   Estêvão                 Chelsea                       952.0     11         +0.127
  302   Pedro Neto              Chelsea                    2,874.9      22        +0.127
  303   Justin Devenny          Crystal Palace                921.5     18         +0.123
  304   Conor Gallagher         Tottenham Hotspur           1,323.7     18         +0.122
  305   Diego Gómez             Brighton                   2,284.6      97        +0.120
  306   Joelinton               Newcastle United           2,186.5      39        +0.106
  307   Crysencio Summerville   West Ham                   2,705.1      18        +0.102
  308   Bertrand Traoré         Sunderland                    702.1      6         +0.097
  309   Josh King               Fulham                     1,461.1      31        +0.096
  310   Morgan Rogers           Aston Villa                3,623.3      55        +0.095
  311   Randal Kolo Muani       Tottenham Hotspur          1,851.8      25        +0.094
  312   João Gomes              Wolves                     3,110.6      51        +0.088
  313   Benjamin Šeško          Manchester United          1,863.8      35        +0.077
  314   Romaine Mundle          Sunderland                    494.7     19         +0.077
  315   Ethan Ampadu            Leeds United               3,462.2      21        +0.075
  316   Harrison Armstrong      Everton                       588.7     19         +0.075
  317   Beto                    Everton                    1,744.5      36        +0.072
  318   James Ward-Prowse       Burnley; West Ham           1,210.4     19         +0.067
  319   Justin Kluivert         AFC Bournemouth             1,071.2     21         +0.063
  320   Toti Gomes              Wolves                      1,587.6      1         +0.063
  321   Cole Palmer             Chelsea                    2,174.4      15        +0.061
  322   Harry Wilson            Fulham                     2,890.9      26        +0.061
  323   Kiernan Dewsbury-Hall   Everton                    2,851.3      88        +0.059
  324   Cristhian Mosquera      Arsenal                     1,132.4      6         +0.059
  325   Brenden Aaronson        Leeds United               2,638.1      66        +0.057
  326   Kaoru Mitoma            Brighton                   1,890.7      30        +0.055
  327   Kieran Trippier         Newcastle United           1,764.3      15        +0.055
  328   Nilson Angulo           Sunderland                    447.1      6         +0.046
  329   Mikel Merino            Arsenal                     1,186.4     16         +0.044
  330   Josh Laurent            Burnley                    1,975.2      20        +0.044
  331   Jaidon Anthony          Burnley                    2,978.6      61        +0.042
                                                                Continued on the next page

                                          43
Table A8 continued
                                                                High     Position
Rank Player                   Club(s)                 Minutes presses quality (pp)
  332   Jack Fletcher         Manchester United           125.6      7         +0.041
  333   Archie Gray           Tottenham Hotspur         1,671.0      8         +0.040
  334   Xavi Simons           Tottenham Hotspur        1,971.6      25        +0.039
  335   Jack Hinshelwood      Brighton                 1,896.9      42        +0.038
  336   Dilane Bakwa          Nottingham Forest           623.5     11         +0.032
  337   Evanilson             AFC Bournemouth          2,952.0      34        +0.030
  338   Álex Jiménez          AFC Bournemouth          2,535.4      17        +0.029
  339   Ezra Mayers           West Ham                    152.7      1         +0.028
  340   Brian Brobbey         Sunderland               2,111.8      24        +0.027
  341   Omari Hutchinson      Nottingham Forest        1,868.9      31        +0.026
  342   Enes Ünal             AFC Bournemouth             374.8      8         +0.021
  343   Nicolò Savona         Nottingham Forest         1,140.4     10         +0.018
  344   Hjalmar Ekdal         Burnley                   1,702.8      5         +0.018
  345   Jaka Bijol            Leeds United              2,135.4      4         +0.017
  346   Soungoutou Magassa    West Ham                  1,096.6     16         +0.015
  347   Eli Junior Kroupi     AFC Bournemouth          1,823.9      35        +0.014
  348   Rayan                 AFC Bournemouth           1,186.4     13         +0.006
  349   Oleksandr Zinchenko   Nottingham Forest           380.9      1         +0.002
  350   Boubacar Kamara       Aston Villa               1,539.1     14         +0.001
  351   Cody Gakpo            Liverpool                2,989.9      25         -0.002
  352   James Garner          Everton                  3,771.5      45         -0.002
  353   Loum Tchaouna         Burnley                  1,444.0      34         -0.005
  354   Tolu Arokodare        Wolves                   1,642.6      30         -0.008
  355   Fabian Schär          Newcastle United          1,243.5      5          -0.008
  356   Pedro Lima            Wolves                      311.1      2          -0.016
  357   Lewis Cook            AFC Bournemouth           1,015.3     11          -0.017
  358   Antonee Robinson      Fulham                    1,661.1     12          -0.020
  359   Ethan Nwaneri         Arsenal                     214.7      4          -0.020
  360   Daniel Muñoz          Crystal Palace           2,651.7      32         -0.021
  361   Milos Kerkez          Liverpool                 2,536.6      8          -0.022
  362   Joshua Zirkzee        Manchester United           774.1     15          -0.029
  363   Zian Flemming         Burnley                  1,942.7      35         -0.030
  364   Mohammed Kudus        Tottenham Hotspur        1,662.6      43         -0.031
  365   Ismaïla Sarr          Crystal Palace           2,405.4      32         -0.031
  366   Omar Marmoush         Manchester City             810.9     14          -0.033
  367   Eliezer Mayenda       Sunderland                  862.0     13          -0.036
  368   Habib Diarra          Sunderland               1,562.3      33         -0.037
  369   Bashir Humphreys      Burnley                   1,748.7      6          -0.045
  370   Amine Adli            AFC Bournemouth           1,271.9     19          -0.045
  371   Ethan Pinnock         Brentford                   341.0      2          -0.047
  372   Federico Chiesa       Liverpool                   524.3      7          -0.047
  373   Emiliano Buendía      Aston Villa              1,944.2      35         -0.057
  374   Mason Mount           Manchester United         1,148.0     23          -0.068
  375   Lucas Bergvall        Tottenham Hotspur         1,087.4     24          -0.069
  376   Dan Ndoye             Nottingham Forest         1,292.0     23          -0.070
  377   Rico Lewis            Manchester City             482.3      3          -0.073
  378   Brennan Johnson       Cr. Palace; Tottenham    1,915.9      34         -0.079
                                                            Continued on the next page

                                        44
Table A8 continued
                                                                   High     Position
Rank Player                  Club(s)                     Minutes presses quality (pp)
  379   Douglas Luiz         A. Villa; Nottingham For.     1,019.2     15          -0.081
  380   Joe Rodon            Leeds United                  3,298.0      6          -0.088
  381   Ki-Jana Hoever       Wolves                          460.8      5          -0.090
  382   Rayan Aït-Nouri      Manchester City               1,094.1      7          -0.093
  383   Tawanda Chirewa      Wolves                           41.2      1          -0.105
  384   Bukayo Saka          Arsenal                      2,474.6      36         -0.108
  385   Ao Tanaka            Leeds United                  1,465.9     11          -0.108
  386   Harvey Elliott       Aston Villa; Liverpool          148.5      2          -0.109
  387   Rico Henry           Brentford                     1,503.0     11          -0.112
  388   Oliver Sonne         Burnley                         207.7      4          -0.114
  389   William Osula        Newcastle United                974.1     20          -0.120
  390   Shea Lacey           Manchester United                57.9      1          -0.127
  391   Jaydon Banel         Burnley                          12.9      2          -0.133
  392   Kevin                Fulham                        1,194.2     13          -0.134
  393   Ryan Gravenberch     Liverpool                     3,341.3     14          -0.142
  394   Chris Rigg           Sunderland                      848.6      9          -0.143
  395   Jamie Gittens        Chelsea                         574.7     10          -0.148
  396   Brajan Gruda         Brighton                        823.1     18          -0.149
  397   Tyrique George       Chelsea; Everton                464.8     11          -0.173
  398   Ollie Scarles        West Ham                        754.9      4          -0.181
  399   Lewis Miley          Newcastle United             1,706.9      21         -0.183
  400   Issa Diop            Fulham                          926.4      2          -0.192
  401   Josh Acheampong      Chelsea                         764.7      3          -0.194
  402   Armando Broja        Burnley                       1,003.0     18          -0.198
  403   Calvin Bassey        Fulham                        2,840.3     10          -0.198
  404   Adama Traoré         Fulham; West Ham                551.4      4          -0.212
  405   Chemsdine Talbi      Sunderland                   1,710.9      23         -0.214
  406   Tino Livramento      Newcastle United              1,504.1     13          -0.232
  407   Niclas Füllkrug      West Ham                        452.2      6          -0.235
  408   Lorenzo Lucca        Nottingham Forest               155.0      2          -0.238
  409   Ross Barkley         Aston Villa                     956.4     12          -0.260
  410   Kyle Walker-Peters   West Ham                      1,550.4     13          -0.262
  411   Nathan Patterson     Everton                         279.1      3          -0.265
  412   Yerson Mosquera      Wolves                        2,356.2     14          -0.280
  413   Pape Matar Sarr      Tottenham Hotspur             1,612.4     12          -0.309
  414   Kristoffer Ajer      Brentford                     2,026.2      9          -0.318
  415   Callum Wilson        West Ham                     1,452.3      24         -0.337
  416   Axel Tuanzebe        Burnley                       1,341.3      3          -0.350
  417   Jack Harrison        Leeds United                    323.2      5          -0.366
  418   Emiliano Martínez    Aston Villa                   3,150.6      1          -0.391
  419   Marc Guéhi           Cr. Palace; Man. City         3,499.8      7          -0.407
  420   Wilson Odobert       Tottenham Hotspur             1,121.3     13          -0.409
  421   Angel Gomes          Wolves                          515.5      9          -0.422
  422   Bradley Burrows      Aston Villa                      23.6      3          -0.437
  423   Yves Bissouma        Tottenham Hotspur               685.2      9          -0.450
  424   Diogo Dalot          Manchester United             2,895.8     12          -0.468
  425   Kai Havertz          Arsenal                         646.0      6          -0.472
                                                               Continued on the next page

                                       45
Table A8 continued
                                                           High     Position
Rank Player                  Club(s)             Minutes presses quality (pp)
  426   Julio Soler          AFC Bournemouth         49.1       4         -0.474
  427   Benoît Badiashile    Chelsea                529.7       1         -0.499
  428   Ben White            Arsenal                771.0       5         -0.505
  429   Ian Maatsen          Aston Villa          1,791.1      10         -0.517
  430   Ayden Heaven         Manchester United    1,037.6       3         -0.522
  431   Leny Yoro            Manchester United    1,960.8       6         -0.553
  432   Jonah Kusi-Asare     Fulham                  94.8       3         -0.555
  433   Divine Mukasa        Manchester City         36.5       1         -0.581
  434   Lucas Digne          Aston Villa          2,060.0       4         -0.603
  435   Joel Drakes-Thomas   Crystal Palace          25.1       1         -0.611
  436   Luis Guilherme       West Ham               149.4       3         -0.728
  437   Rodrigo Gomes        Wolves               1,098.5      12         -0.736
  438   George Earthy        West Ham                11.7       1         -0.753
  439   Rio Ngumoha          Liverpool              682.7       8         -0.774
  440   Luca Netz            Nottingham Forest      417.2       5         -0.842
  441   Junai Byfield        Tottenham Hotspur        9.5       1         -0.884
  442   Mike Trésor          Burnley                 75.9       1         -0.931
  443   Rio Cardines         Crystal Palace         101.2       1         -1.118
  444   Max Dowman           Arsenal                189.4       2         -1.207
  445   Borna Sosa           Crystal Palace         142.8       1         -1.233
  446   Tommy Watson         Brighton                89.0       2         -1.247
  447   Joe Worrall          Burnley                592.4       1         -1.430
  448   Reiss Nelson         Brentford              186.5       2         -1.649
  449   Harry Maguire        Manchester United    1,832.0       1         -2.086
  450   Omar Alderete        Sunderland           3,110.1       2         -2.388
  451   Jocelin Ta Bi        Sunderland              38.3       1         -2.418
  452   Dan Ballard          Sunderland           2,409.0       1         -3.257
    -   Aaron Ramsdale       Newcastle United     1,147.8       0              -
    -   Abdukodir Khusanov   Manchester City      1,587.5       0              -
    -   Alex Murphy          Newcastle United        22.4       0              -
    -   Alisson              Liverpool            2,634.1       0              -
    -   Alphonse Areola      West Ham             2,015.1       0              -
    -   Altay Bayındır       Manchester United      609.2       0              -
    -   Andrés García        Aston Villa            118.9       0              -
    -   Angus Gunn           Nottingham Forest       48.3       0              -
    -   Antoni Milambo       Brentford               49.6       0              -
    -   Antonín Kinský       Tottenham Hotspur      725.7       0              -
    -   Bart Verbruggen      Brighton             3,811.9       0              -
    -   Ben Winterburn       AFC Bournemouth         13.0       0              -
    -   Bendito Mantato      Manchester United       22.4       0              -
    -   Bernd Leno           Fulham               3,812.4       0              -
    -   Callum Olusesi       Tottenham Hotspur       21.3       0              -
    -   Caoimhín Kelleher    Brentford            3,719.0       0              -
    -   Dan Bentley          Wolves                 301.7       0              -
    -   Dan Neil             Sunderland              25.8       0              -
    -   Dário Essugo         Chelsea                 49.0       0              -
    -   David Raya           Arsenal              3,728.6       0              -
                                                      Continued on the next page

                                       46
Table A8 continued
                                                             High     Position
Rank Player                    Club(s)             Minutes presses quality (pp)
    -   Dean Henderson         Crystal Palace       3,712.6       0              -
    -   Diego Coppola          Brighton               218.7       0              -
    -   Emil Krafth            Newcastle United        51.0       0              -
    -   Filip Jörgensen        Chelsea                439.2       0              -
    -   Freddie Woodman        Liverpool              246.7       0              -
    -   George Hemmings        Aston Villa             38.1       0              -
    -   Gianluigi Donnarumma   Manchester City      3,386.0       0              -
    -   Giorgi Mamardashvili   Liverpool              968.0       0              -
    -   Guglielmo Vicario      Tottenham Hotspur    3,129.3       0              -
    -   Hamed Traorè           AFC Bournemouth         22.4       0              -
    -   Harry Howell           Brighton               110.3       0              -
    -   Hákon Valdimarsson     Brentford              107.5       0              -
    -   Jair Cunha             Nottingham Forest      594.5       0              -
    -   Jamaal Lascelles       Newcastle United        33.4       0              -
    -   James Maddison         Tottenham Hotspur       69.2       0              -
    -   James Rowswell         Tottenham Hotspur        2.0       0              -
    -   James Trafford         Manchester City        412.6       0              -
    -   Jarrad Branthwaite     Everton                742.2       0              -
    -   Jenson Seelt           Sunderland             148.5       0              -
    -   Jerome Abbey           Wolves                  22.9       0              -
    -   Jesse Derry            Chelsea                 54.0       0              -
    -   Joe Knight             Brighton                 1.8       0              -
    -   John Victor            Nottingham Forest      473.2       0              -
    -   Jordan Pickford        Everton              3,782.2       0              -
    -   Josh Dasilva           Brentford               21.5       0              -
    -   José Sá                Wolves               2,303.7       0              -
    -   Jota Silva             Nottingham Forest       16.4       0              -
    -   Karl Darlow            Leeds United         2,203.0       0              -
    -   Kayden Rodney          Crystal Palace           8.8       0              -
    -   Kaye Furo              Brentford                8.5       0              -
    -   Kepa Arrizabalaga      Arsenal                101.2       0              -
    -   Levi Colwill           Chelsea                259.7       0              -
    -   Lucas Perri            Leeds United         1,619.9       0              -
    -   Mads Hermansen         West Ham             1,788.2       0              -
    -   Mamadou Sarr           Chelsea                118.5       0              -
    -   Marco Bizot            Aston Villa            649.6       0              -
    -   Martin Dúbravka        Burnley              3,507.2       0              -
    -   Matz Sels              Nottingham Forest    2,970.9       0              -
    -   Max Weiß               Burnley                308.5       0              -
    -   Melker Ellborg         Sunderland             308.8       0              -
    -   Myles Peart-Harris     Brentford                3.1       0              -
    -   Nathan Aké             Manchester City        807.7       0              -
    -   Nehemiah Oriola        Brighton                 1.8       0              -
    -   Nick Pope              Newcastle United     2,727.6       0              -
    -   Odsonne Édouard        Crystal Palace           7.5       0              -
    -   Patrick Roberts        Sunderland              37.6       0              -
    -   Robert Sánchez         Chelsea              3,407.8       0              -
                                                        Continued on the next page

                                         47
Table A8 continued
                                                                        High     Position
Rank Player                          Club(s)                  Minutes presses quality (pp)
    -   Robin Roefs                  Sunderland                 3,517.5       0             -
    -   Romain Esse                  Crystal Palace                65.1       0             -
    -   Sam Byram                    Leeds United                  23.1       0             -
    -   Sam Johnstone                Wolves                     1,207.2       0             -
    -   Sean Neave                   Newcastle United              21.3       0             -
    -   Senne Lammens                Manchester United          3,198.5       0             -
    -   Shumaira Mheuka              Chelsea                        8.9       0             -
    -   Solly March                  Brighton                      64.4       0             -
    -   Stefan Ortega                Nottingham Forest            297.3       0             -
    -   Séamus Coleman               Everton                       40.1       0             -
    -   Trey Nyoni                   Liverpool                     53.9       0             -
    -   Tyler Fletcher               Manchester United             26.4       0             -
    -   Tyler Fredricson             Manchester United              9.3       0             -
    -   Tyrell Malacia               Manchester United             37.9       0             -
    -   Veljko Milosavljević         AFC Bournemouth              412.4       0             -
    -   Walter Benítez               Crystal Palace               101.8       0             -
    -   Zach Abbott                  Nottingham Forest            179.6       0             -
    -   Ðorđe Petrović               AFC Bournemouth            3,823.6       0             -



Supplemental References
[1] Ulrik Brandes, Hadi Sotudeh, Doğan Parlak, Paolo Laffranchi, and Mert Erkul. “Shape
    graphs and the instantaneous inference of tactical positions in soccer”. In: npj Complexity
    2.1 (2025), p. 25. doi: 10.1038/s44260-025-00047-x.
[2] Tianqi Chen and Carlos Guestrin. “XGBoost: A scalable tree boosting system”. In:
    Proceedings of the 22nd ACM SIGKDD International Conference on Knowledge Discov-
    ery and Data Mining. Association for Computing Machinery, 2016, pp. 785–794. doi:
    10.1145/2939672.2939785.
[3] Scott M. Lundberg, Gabriel Erion, Hugh Chen, Alex DeGrave, Jordan M. Prutkin,
    Bala Nair, Ronit Katz, Jonathan Himmelfarb, Nisha Bansal, and Su-In Lee. “From
    local explanations to global understanding with explainable AI for trees”. In: Nature
    Machine Intelligence 2.1 (2020), pp. 56–67. doi: 10.1038/s42256-019-0138-9.
[4] Chuan Guo, Geoff Pleiss, Yu Sun, and Kilian Q. Weinberger. “On Calibration of Modern
    Neural Networks”. In: Proceedings of the 34th International Conference on Machine
    Learning. Vol. 70. PMLR, 2017, pp. 1321–1330. url: https://proceedings.mlr.
    press/v70/guo17a.html.
[5] Douglas G. Bonett and Thomas A. Wright. “Sample size requirements for estimating
    Pearson, Kendall and Spearman correlations”. In: Psychometrika 65.1 (2000), pp. 23–28.
    doi: 10.1007/BF02294183.



                                               48
