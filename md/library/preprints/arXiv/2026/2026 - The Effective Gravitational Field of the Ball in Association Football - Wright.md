<!-- source: library/preprints/arXiv/2026/2026 - The Effective Gravitational Field of the Ball in Association Football - Wright.pdf -->
<!-- item: https://arxiv.org/abs/2608.20395 -->
<!-- authors: Oliver B. Wright -->
<!-- machine conversion from the stored PDF via pdftotext, 2026-12-26; equations, tables and figures are NOT preserved - consult the PDF for those -->

# The Effective Gravitational Field of the Ball in Association Football

                                                                 The Effective Gravitational Field of the Ball in Association Football

                                                                                                        Oliver B. Wright1, 2, 3, ∗
                                                           1
                                                               Plum Science Co., Ltd., Haruno Bldg. 3F, 1-323 Minami 1 Nishi 16, Chuo-ku, Sapporo 060-0061, Japan
                                                                                          2
                                                                                            Hokkaido University, Sapporo 060-0808, Japan
                                                                 3
                                                                   Graduate School of Engineering, The University of Osaka, 2-1 Yamadaoka, Suita 565-0871, Japan
                                                                                                    (Dated: September 15, 2026)
                                                                    In association football, collective player motion is organized around the ball. We ask whether
                                                                  this many-agent motion can be described by an effective field analogous to gravitational attraction,
                                                                  emphasizing that the measured quantity is a radial drift velocity, as in overdamped dynamics, rather
                                                                  than a Newtonian acceleration. Using public tracking data from ten matches, we characterize this
                                                                  radial drift velocity through the distance-dependent mean D(r) and the ball-position-dependent field
arXiv:2608.20395v2 [physics.soc-ph] 12 Sep 2026




                                                                  K(x, y). After excluding restarts and other constrained phases of play, both goalkeepers, the player
                                                                  nearest to the ball, and small player–ball separations, a persistent inward drift velocity remains, with
                                                                  a global mean of about 0.9 m s−1 . The distance dependence is not described by an inverse power of r:
                                                                  D(r) decreases at short range and then forms a broad plateau that persists to the largest measured
                                                                  separations. The mean K(x, y) is positive over most of the pitch, with a central depression about
                                                                  15% below the non-goalmouth average and stronger suppression near the goalmouths, where the
                                                                  mean drift velocity becomes slightly negative, corresponding to weak effective repulsion. The role-
                                                                  resolved D(r) shows a pronounced defender minimum near r ≃ 12 m and a pronounced attacker
                                                                  maximum near r ≃ 60 m, whereas only defenders produce effective repulsion near the goals in
                                                                  K(x, y). These results show that football tracking data can reveal simple effective laws of active
                                                                  many-body motion while retaining clear signatures of player role and pitch geometry.


                                                                      I.   INTRODUCTION                                    Football is already a major application area for spa-
                                                                                                                        tiotemporal tracking data. Such data have supported
                                                     People often say that when amateurs play football, the             large-scale match analysis and surveys of tactical and
                                                  players look like bees around a honeypot. The phrase is               positional analysis in team sports [6–10]. More specif-
                                                  meant as criticism, but it also contains a physical ques-             ically, tracking-based football studies have used player
                                                  tion. The ball is a moving focus of attention, and the                and ball positions to estimate which player or team can
                                                  players continually reorganize their positions around it.             reach each part of the pitch first, how open or danger-
                                                  At low skill levels the attraction may look like a collapse           ous different locations are, and how valuable a pass into
                                                  onto the ball. At higher levels the player–ball distances             a given region may be [11–18]. Novillo et al. [19] ana-
                                                  are larger, the structure is more organized, and tacti-               lyzed the velocity modulus, i.e., the total speed, and the
                                                  cal constraints are stronger, but the ball still acts as the          angle of the player velocity relative to the ball direction
                                                  dominant moving object in the game. The question is                   as functions of player–ball distance, player role, and at-
                                                  therefore not whether players follow the ball, but how                tacking or defensive phase of play. In parallel, physics-
                                                  this motion can be quantified.                                        and dynamics-oriented studies have examined statisti-
                                                     The gravitational analogy is useful because it gives a             cal regularities, the motion and spacing of team forma-
                                                  simple language for the problem. In Newtonian gravity, a              tions, player-motion correlations, ball-possession dynam-
                                                  mass generates a field, and other bodies accelerate in re-            ics, marking dynamics, and stochastic interaction models
                                                  sponse to it. In football, however, the analogy cannot be             [20–28]. Despite this extensive work, to our knowledge
                                                  literal. Players are active, decision-making, speed-limited           tracking data have not previously been used to extract
                                                  agents, not passive particles, and the relevant response              the signed ball-directed drift velocity of the players ei-
                                                  is not a sustained acceleration toward the ball. The                  ther as an effective distance-dependent radial law D(r)
                                                  more natural quantity to measure is an overdamped drift               or as a ball-position map of the same inward radial drift
                                                  velocity: after reaction and decision processes have oc-              velocity, K(x, y).
                                                  curred, how much of a player’s velocity is directed toward              We address this gap with a direct kinematic approach.
                                                  the instantaneous ball position? Similar effective-force              Using publicly available match tracking data [29, 30], we
                                                  or effective-field descriptions have been useful in other             apply the method to ten games. The retained sample is
                                                  many-agent systems, including pedestrian dynamics and                 restricted to periods of open play, with the goalkeepers
                                                  active matter [1–3]. Experiments on animal groups, in-                and the player nearest to the ball excluded. At each re-
                                                  cluding the murmurations of starling flocks, have also                tained time, we calculate the component of each included
                                                  shown that collective response must be quantified with-               player’s velocity toward the instantaneous ball position.
                                                  out reducing each agent to a simple passive body [4, 5].              For the eight games with registered player roles, we also
                                                                                                                        resolve the analysis into attackers, midfielders, defenders
                                                                                                                        and goalkeepers.
                                                  ∗ olly@eng.hokudai.ac.jp
                                                                                                                          Averaging this inward velocity component at fixed

                                                                                                                                      2

player–ball distance gives the radial drift velocity D(r),
whereas averaging it at fixed ball position gives the drift
velocity field K(x, y). Together, these quantities can be
used to test the gravity analogy without assuming a par-
ticular functional form. Within this analogy, positive
mean drift velocity corresponds to effective attraction to-
ward the ball, whereas negative mean drift velocity cor-
responds to effective repulsion.


      II.   RADIAL DRIFT VELOCITY AND
             EFFECTIVE ATTRACTION

   The gravitational analogy suggests looking for a field
generated by the ball. In football, the quantity of in-               FIG. 1. Definition of the radial drift velocity. The vector ri (t)
terest is not a Newtonian acceleration. Players are self-             points from the ball to player i. The player velocity ẋi (t) is
propelled agents, and their motion is limited by reac-                projected onto this radial direction, with the sign chosen so
tion time, running speed, anticipation, and tactics. The              that positive Di (t) corresponds to motion toward the ball.
simplest useful quantity is therefore the component of a
player’s velocity directed toward the instantaneous ball
position.                                                             The function D(r) is the mean inward drift velocity as a
   Let b(t) be the ball position and xi (t) the position of           function of player–ball distance r, averaged over player
player i at time t. The vector from the ball to the player            index i and time t within that distance interval. It is
is                                                                    the nearest analog, in the present overdamped setting,
                                                                      of a radial attraction law: as in motion through a vis-
         ri (t) = xi (t) − b(t),           ri (t) = |ri (t)|.   (1)   cous medium under a constant force, the relevant phys-
                                                                      ical quantity is a drift velocity rather than a continuing
Here ri (t) is the two-dimensional distance on the pitch              acceleration.
between player i and the supplied ball coordinate. Thus,                 The second average represents how the attraction
when the ball is airborne, the distance is computed using             strength varies with ball position on the pitch. Unlike
its projection on the pitch plane rather than its three-              the ideal Newtonian problem of a point mass in homoge-
dimensional position. The player velocity is estimated                neous space, the football pitch is not a uniform universe:
from the tracking data by the central difference                      the average player motion around a ball near a touchline,
                                                                      corner, or goalmouth need not be the same as around a
                         xi (t + ∆t) − xi (t − ∆t)                    ball in midfield. Dividing the pitch into rectangular cells,
             ẋi (t) ≃                             .            (2)
                                   2∆t                                let cell(x, y) denote the cell centered at (x, y), where x
                                                                      is measured along the goal-to-goal direction and y across
The radial drift velocity of player i toward the ball is
                                                                      the width of the pitch. If Nxy is the number of recorded
then defined as
                                                                      player–time observations for which the ball lies in this
                                            ri (t)                    cell, then
                   Di (t) = −ẋi (t) ·             .            (3)
                                            ri (t)
                                                                                              1            X
                                                                                 K(x, y) =                                 Di (t).   (5)
This definition and sign convention are illustrated in                                       Nxy
                                                                                                   (i,t): b(t)∈cell(x,y)
Fig. 1. The minus sign makes the convention intuitive.
If Di (t) > 0, the player is moving toward the ball. If               The field K(x, y), which we term the ball-position drift
Di (t) < 0, the player is moving away from it. The quan-              velocity field, is the mean inward drift velocity, expressed
tity Di (t) has units of velocity, so it should be interpreted        as a function of ball position. In this average the player–
as an overdamped drift velocity rather than as a force or             ball distance r is not fixed; the average is taken over
acceleration. [31]                                                    the player positions that occur whenever the ball is in
    Two averages of Eq. (3) are used below. The first                 the specified cell, and therefore over the corresponding
characterizes the player–ball distance-dependent “gravi-              times t as well. Its role is analogous to a local strength
tational” law. Let bin(r) denote a one-dimensional in-                parameter of attraction, with K(x, y) < 0 corresponding
terval of player–ball distance centered at r. If Nr is                to local effective repulsion. If the radial law took the
the number of recorded player–time observations with                  form D(r) ∝ G/r2 or D(r) ∝ G/r, for example, the
ri (t) ∈ bin(r), then                                                 natural quantity to map would be the fitted coefficient
                                                                      G across the pitch. Determining whether this football
                         1           X
             D(r) =                                  Di (t).    (4)   “gravitation” strength varies across the pitch is a core
                         Nr                                           objective of this paper.
                              (i,t): ri (t)∈bin(r)

                                                                                                                           3

III.   TRACKING DATA AND INCLUDED PLAY

   The analysis is based on ten games corresponding to
public Metrica Sports tracking data for three anonymized
matches [29] and Bundesliga tracking data for seven iden-
tified matches [30]. In all cases, player and ball coordi-
nates were converted to meters on a 105 × 68 m pitch,
and the tracking interval was ∆t = 0.04 s for both data
sets. The Metrica coordinates correspond to increments
of about 1 mm on the pitch, whereas the Bundesliga co-
ordinates are given in 1 cm increments. These values
describe only the numerical precision of the stored co-
ordinates and should not be interpreted as the physi-
cal tracking accuracy or as an exact measurement of a
player’s center of mass.                                       FIG. 2. Typical snapshot of the ball and player positions in
   The analysis started from the full-game tracking files.     Game 1. The opposing teams are represented by red (Away)
                                                               and blue (Home). The enlarged blue marker identifies the
The retained sample is smaller because the aim is to
                                                               Home player closest to the ball. The ball is shown by the
characterize open-play motion toward the ball, not mo-         black-and-white marker and lies very close to that player in
tion during restarts or other constrained situations. The      this frame, with a separation of r = 0.13 m. The frame corre-
raw data were processed with a Python analysis pipeline,       sponds to t = 2723.44 s (≃ 45.4 min) in period 1. A 20 s movie
which identified unusable time intervals and discarded         clip including this frame is given in Supplementary Video 1.
the corresponding tracking frames before any drift veloc-
ities were calculated. Frames were excluded when the ball
position was missing or outside the pitch, when neighbor-         In all ten games, player velocities were calculated from
ing tracking frames required for the evaluation of Eq. (2)     the central difference in Eq. (2), using the positions at
were unavailable, or when play was associated with cor-        t+∆t and t−∆t with ∆t = 0.04 s. The two positions used
ners, throw-ins, goal kicks, kickoffs, free kicks, fouls, or   for each velocity are separated by 0.08 s. Although differ-
similar stoppages. The same filtering logic was applied        entiation can in principle amplify short-time fluctuations
to all ten games: frames during and around constrained         in the measured positions, we verified that the resulting
phases of play were removed before calculating Di (t).         velocity statistics are insensitive to such fluctuations at
The detailed numerical rule and its application to the         the level relevant here: the mean player speeds changed
two data sets are given in Appendix A.                         by less than 0.2% in representative tests using smoothed
   At each retained time, the analysis pipeline identified     trajectories. Thus the central-difference estimates are
the player closest to the ball and omitted that player         sufficiently stable for the present analysis, in which large
before calculating the averages. This rule uses only the       numbers of individual values are subsequently averaged.
computed player–ball distances; it does not require defin-     We then calculated each retained value of Di (t). To ob-
ing which team has possession or which player is con-          tain D(r), these values were averaged in successive 5 m
trolling the ball. The closest player is often directly in-    distance intervals beginning at r = 0. Observations with
volved with the ball, for example by dribbling, receiv-        r < 2 m were excluded, so the first interval, 0–5 m, con-
ing, or challenging for it. Very small player–ball sep-        tains only observations with 2 ≤ r < 5 m. For a fixed
arations, r < 2 m, were also excluded. This removes            ball position, each distance interval corresponds to an an-
the immediate ball-interaction region, where contact-          nular region centered on the ball; near the pitch bound-
scale events—touches, tackles, shielding, and rebounds—        aries, and at sufficiently large r, this region is truncated
dominate, rather than the motion of the surrounding            by the finite rectangular pitch. The 5 m interval width is
players. The public tracking files provide a single two-       not the spatial resolution of the tracking data, but only
dimensional ball coordinate in each frame. Such data           the width over which values of Di (t) are averaged. A
are well-suited for locating the ball on the pitch and con-    much finer interval, such as 1 m, would give noisier aver-
structing the tactical-scale drift velocity field considered   ages and is not needed for the question addressed here,
here, but not for resolving ball–foot contact or close-        namely the large-scale form of D(r).
control microdynamics. The effect of retaining the clos-          To obtain K(x, y), the same values of Di (t) were aver-
est player is examined in Appendix B; it changes only          aged separately for each rectangular pitch cell containing
the shortest-distance part of D(r) slightly and has little     the ball. The full-pitch grid contains 24 × 16 cells; with
effect on the overall radial law or the field K(x, y).         the pitch dimensions stated above, each cell has dimen-
   Figure 2 shows a typical still from Game 1. The blue        sions 4.375 × 4.25 m. For the main K(x, y) maps, equiv-
player closest to the ball is shown by an enlarged marker,     alent cells were symmetry-averaged to improve statis-
and the two teams are distinguished by blue and red. A         tics and display the common pitch-scale pattern. The
20 s video of a typical midfield situation from Game 1 is      main results below use the same definitions, exclusion
given in Supplementary Video 1.                                rule, time step, distance intervals, and pitch grid for all

                                                                                                                              4


TABLE I. Size of the 10-game data set after the exclusions described in the text. The half-time score is given in the same team
order as the final score. The last column gives the number of individual values of Di (t) used in the averages. Games 1–3 use
Metrica Sports data. For Games 1 and 2, the two sides are labeled Home and Away, and for Game 3 they are labeled Team A
and Team B. Games 4–10 use Bundesliga data.
Game           Match and final score                                 Half-time score      Included time        Values of Di (t)
Game 1         Home 3–1 Away                                               1–0              39.95 min             1,132,657
Game 2         Home 3–2 Away                                               1–1              37.75 min             1,068,920
Game 3         Team A 0–2 Team B                                           0–1              35.55 min            1,008,516
Game 4         1. FC Köln 1–2 FC Bayern München                          0–1              38.31 min            1,086,006
Game 5         Fortuna Düsseldorf 4–0 SSV Jahn Regensburg                 0–0              30.31 min              859,441
Game 6         VfL Bochum 1848 3–0 Bayer 04 Leverkusen                     2–0              26.72 min              718,744
Game 7         Fortuna Düsseldorf 3–1 F.C. Hansa Rostock                  2–0              32.02 min              908,055
Game 8         Fortuna Düsseldorf 0–1 1. FC Nürnberg                     0–0              36.84 min             1,045,026
Game 9         Fortuna Düsseldorf 1–0 FC St. Pauli                        1–0              40.61 min            1,138,256
Game 10        Fortuna Düsseldorf 1–2 1. FC Kaiserslautern                1–0              41.56 min             1,180,200
Total          –                                                            –              359.62 min            10,145,821



ten games. Further numerical details are given in Ap-
pendix A; the maps before symmetry averaging are in-
cluded in Appendix C.


     IV.   DISTANCE DEPENDENCE OF THE
                 ATTRACTION

   We first consider the distance-dependent radial drift
velocity D(r). This is the most direct test of the gravi-
tational analogy, because in Newtonian gravity the field
of a point source is identified by how its strength varies
with distance from that source. In the football analogy,
the source is the ball, and r is the player–ball separation.
   Figure 3(a) shows D(r) for the ten games. In all cases
the drift velocity is positive over almost all plotted dis-
tances, except for Game 2 at the largest distances, be-
yond about 65 m. Thus, after removing the nearest
player to the ball, the remaining players, excluding the
goalkeepers, still move on average toward the instanta-
neous ball position. The equal-weight ten-game mean
inward drift velocity is

               Dmean = 0.89 ± 0.16 m s−1 ,                (6)

where the uncertainty is the standard deviation across
the ten games. Comparing this velocity with the total
player speeds plotted by Novillo et al. [19] as functions of     FIG. 3. (a) Distance-dependent radial drift velocity D(r) for
player–ball distance, their role-averaged outfield speeds        the ten sample games. Positive values correspond to motion
are about 2.4 m s−1 , whereas goalkeeper speeds are about        toward the ball. The horizontal dashed line indicates the
1.1 m s−1 . The mean inward drift velocity in Eq. (6) is         equal-weight ten-game mean value, 0.89 m s−1 . (b) Average
about 40% of a typical outfield player’s total speed. A          of the ten curves in (a). The error bars denote one standard
value of 0.89 m s−1 is comparable to a slow walking speed.       deviation across the ten game-specific values of D(r) in each
   Although the ten games differ in detail, the radial de-       distance interval. As a plotting convention, the points are
                                                                 placed at the centers of the 5-m distance intervals, with the
pendence has the same overall form up to about 50 m.
                                                                 first point at r = 2.5 m.
We therefore use the ten-game mean in Fig. 3(b) to de-
scribe the common radial behavior. As r increases from
the shortest retained separations, the mean drift veloc-
ity decreases sharply to a shallow local minimum around          0.9 m s−1 extending to about 65 m. The error bars de-
r ≃ 12 m and then rises to a broad plateau of about              note one standard deviation across the ten game-specific

                                                                                                                          5

values of D(r) in each distance interval and widen no-
ticeably beyond about 50 m as the data become sparser.
At the largest separations, the annular sampling region
around the ball is also increasingly truncated by the fi-
nite pitch. A plausible explanation for the short-distance
enhancement is that, even after the nearest player has
been excluded, other players only a few meters from the
ball are often directly involved in the local play, through
pressing, challenging, or support movements that have a
large component toward the ball. The broad plateau, in
contrast, is a role-averaged feature rather than evidence
that all players have the same distance dependence. The
role dependence of D(r) is examined in Sec. VI.
   We compare the short-distance behavior with the
speed–distance analysis of Novillo et al. [19]. They ana-     FIG. 4. Symmetry-averaged ten-game mean map of K(x, y)
lyzed total player speed and movement direction as func-      over the pitch. For each game, values at locations related by
tions of player–ball distance, player role, and attack-       left–right and end-to-end pitch symmetry are combined, and
ing or defensive phase. They found that total speed           the resulting field is subjected to count-weighted Gaussian
decreases within approximately 2 m of the ball, which         smoothing with a standard deviation of one grid cell (σx =
they attributed to close ball control. This is a different    4.375 m and σy = 4.25 m). The ten smoothed game maps
regime from the short-distance enhancement observed           are then averaged with equal weight. The color scale gives
here, because separations below 2 m are excluded from         K(x, y) in m s−1 , i.e., the mean inward velocity component of
                                                              the included players when the ball lies in the corresponding
the present analysis. Novillo et al. also averaged speed
                                                              pitch cell. The pitch markings are included only to identify
and movement direction separately, whereas D(r) aver-         the spatial regions.
ages the signed inward component of each player’s ve-
locity. These averages therefore cannot in general recon-
struct D(r).                                                  Gaussian filter is applied separately to the accumulated
   The game contexts and score histories are summarized       inward-velocity sum and the number of observations in
in Table I. The ten games span a range of outcomes            each cell, and the smoothed field is obtained from their
and scoring patterns, providing a useful test of whether      ratio. The ten symmetry-averaged and smoothed fields
the observed radial drift velocity persists under different   are then averaged with equal weight and displayed over
match situations. Despite this variation, Fig. 3(a) shows     the full pitch. This improves the statistics and empha-
the same broad behavior across all ten games. This sup-       sizes the common pitch-scale structure. The correspond-
ports the interpretation of D(r) as a robust first charac-    ing unsymmetrized K(x, y) maps, obtained without the
terization of the distance dependence of the ball-directed    symmetry averaging but with the same count-weighted
drift velocity, rather than as a feature of one particular    smoothing, are shown in Appendix C.
game, outcome, or score history.                                 The values of K(x, y) are directly comparable with the
                                                              values of D(r), because both are averages of the same in-
                                                              ward velocity Di (t). In the absence of smoothing, averag-
V.   BALL POSITION DRIFT VELOCITY FIELD                       ing the cell values of K(x, y) over the pitch with weights
            ACROSS THE PITCH                                  Nxy , the number of retained Di (t) values entering Eq. (5)
                                                              in each cell, gives for each game the same global mean
   The radial average D(r) is the distance law: the mean      inward drift velocity as averaging Di (t) directly. Taking
inward drift velocity at fixed player–ball distance. The      the equal-weight mean of these game-wise values then
field K(x, y) is the complementary pitch-position aver-       gives Dmean = 0.89 m s−1 , up to rounding. Figure 4
age: the mean inward drift velocity when the ball is in       should therefore be read as a smoothed spatial decompo-
a particular part of the pitch. In this second average,       sition of this mean: most regions are close to the global
the player–ball distance r is not fixed. The result is a      mean, whereas the goalmouth regions lie well below it.
position-dependent velocity: positive values mean aver-          The figure shows several recognizable characteristics.
age motion toward the ball, and negative values mean          Away from the goalmouths, K(x, y) varies only weakly
average motion away from it.                                  across the main part of the pitch. The attraction toward
   Figure 4 shows the ten-game mean symmetry-averaged         the ball is not produced by one special part of the pitch,
K(x, y) field. For each game, values at locations related     but is present over a wide range of ball positions.
by left–right and end-to-end pitch symmetry are first av-        Near the goalmouths, K(x, y) is strongly reduced and
eraged together. The resulting symmetry-averaged field        becomes slightly negative in well-defined regions. In the
is then subjected to count-weighted Gaussian smoothing        effective-field analogy, these regions correspond to weak
with a standard deviation of one grid cell, correspond-       local repulsion. When the ball is close to goal, some of
ing to σx = 4.375 m and σy = 4.25 m. Specifically, the        the included players hold position, move away from the

                                                                                                                          6

                                                                  The central depression should not be interpreted sim-
                                                               ply as evidence that teams prefer attacking down the
                                                               wings. Because the nearest player to the ball is excluded,
                                                               the average represented by K(x, y) is mainly the motion
                                                               of the remaining players. When the ball is central, one
                                                               player is often already engaging the ball carrier, whereas
                                                               the other players have different tasks: defenders mark
                                                               receivers, screen passing lanes, protect both sides of the
                                                               pitch, or hold the defensive line, and attackers move away
                                                               from the ball to create passing options across the pitch
                                                               or closer to the opponent’s goal. These useful movements
                                                               need not have a large component toward the ball. If too
                                                               many players moved rapidly toward a central ball, they
                                                               would open side lanes and space behind them. Wide
FIG. 5. Three-dimensional visualization of the ten-game        ball positions are different: play is compressed against
mean K(x, y) map in Fig. 4. The plotted surface is −K(x, y),   a boundary, and many recovery, pressing, and support
so reduced values of K(x, y) appear as raised features.        runs have a larger component toward the ball. The ap-
                                                               pearance of a central depression in K(x, y) therefore im-
                                                               plies that, for central ball positions, the remaining players
ball to recover shape, or prepare for the next phase of        have a weaker average inward drift velocity, not that the
play. Because the player nearest to the ball has been          central region is unimportant. The role dependence of
omitted, K(x, y) in these regions mainly reflects the av-      K(x, y) is examined in Sec. VI.
erage motion of the remaining players.                            A natural question is whether the player density could
   There is no contradiction between the local negative        be responsible for the central depression. To test this,
values of K(x, y) near the goalmouths and the positive         a player-density map was constructed from the same re-
radial curve D(r). The two quantities average the same         tained periods of play used for the drift velocity analysis,
set of individual drift velocities in different ways: in the   as shown in Appendix D. The nearest player to the ball
calculation of D(r), the average is taken over all ball        was included because the purpose here is only to count
positions at fixed player–ball distance, whereas in the        player positions. At the resolution of the grid, the largest
calculation of K(x, y), the average is taken over all re-      player density occurs at the center of the pitch. The cen-
tained times for which the ball lies in a given pitch cell.    tral depression in K(x, y) is not caused by a lack of play-
Local goalmouth behavior can appear clearly in K(x, y)         ers in the central region. Players are often concentrated
while being averaged together with the rest of the pitch       there, but their average motion has a smaller component
in D(r).                                                       toward the ball.
   Figure 5 shows the same ten-game mean field as Fig. 4,         To sum up, D(r) and K(x, y) provide complementary
but plotted as −K(x, y). With this convention, regions         averages of the same radial drift velocity: D(r) describes
of reduced inward drift velocity appear as raised features,    its dependence on player–ball distance, whereas K(x, y)
making the goalmouth suppression especially clear.             shows how the inward drift velocity varies with the ball’s
                                                               position on the pitch.
   A second, weaker feature is visible near the center of
the pitch as a broad region of reduced K(x, y), which
appears as a shallow elevation in the −K(x, y) represen-
tation of Fig. 5. For quantitative analysis, K(x, y) was            VI.   DEPENDENCE ON PLAYER ROLE
averaged over an approximately 60×30 m region centered
on the pitch midpoint. The value used for comparison              The averages considered so far combine outfield players
was the mean of K(x, y) over the much larger part of the       with different playing roles. There is no reason to expect
map excluding the goalmouths, rather than over only the        defenders, midfielders, and attackers to contribute in the
cells immediately surrounding the central region. On the       same way to the inward drift velocity. Indeed, Novillo
105×68 m pitch, let xg = min(x, 105−x) be the distance         et al. [19] found pronounced role-dependent differences
from the nearest goal line, and let yc = |y − 34| be the       in both total player speed and the direction of motion
distance from the pitch centerline. Cells with xg < 13 m       relative to the ball. We therefore repeat the present
and yc < 14 m were excluded from the non-goalmouth             analysis separately for the registered attacker, midfielder,
average. This removes the central√ region in front of ei-      and defender roles. Reliable role labels are available for
ther goal, extending to about 132 + 142 ≃ 19 m from            Games 3–10, so this part of the analysis uses those eight
the center of each goal. With this definition, the 10-game     games. Their broad positional composition is summa-
mean gives Knon−goal ≃ 0.99 m s−1 , whereas the central        rized in Table II. For each role, D(r) and K(x, y) are
region has Kcenter ≃ 0.84 m s−1 . The mean inward drift        first calculated separately for each game and are then
velocity in the central region is therefore lower than the     averaged with equal weight over the eight games. All
non-goalmouth average by about 15%.                            other analysis choices remain unchanged.

                                                                                                                            7

                                                                 defensive line, mark opponents, or move laterally to pre-
TABLE II. Broad positional composition for Games 3–10.
                                                                 serve shape rather than close directly on the ball. Such
The entries give the numbers of attackers (ATT), midfielders
(MID), and defenders (DEF), summed over the two teams            motion reduces the inward component of their velocity
and excluding the two goalkeepers. At this three-role level      without necessarily reducing their total speed.
the numbers are constant within each match, including across        At large r, the attacker curve develops a pronounced
substitutions.                                                   maximum near r ≃ 60 m. The mean attacker inward
Game                                     ATT / MID / DEF         drift velocity is about 0.9 m s−1 over 10–50 m and about
Game 3                                         3/9/8             1.4 m s−1 over 50–65 m, with game-to-game standard de-
Game 4                                        2/10/8             viations of about 0.2 m s−1 . In all eight games, the latter
Game 5                                        2/10/8             mean is higher than the former. (The estimated prob-
Game 6                                         4/8/8             ability of obtaining so consistent a difference by chance
Game 7                                        3/10/7             is 0.8%.) A weaker local maximum visible in the overall
Game 8                                         3/9/8             D(r) around 50–60 m probably reflects the same effect,
Game 9                                        4/10/6             diluted because attackers account for only 2–4 of the 20
Game 10                                       3/9/8              outfield positions in these games. One possible explana-
                                                                 tion for the attacker maximum is that such large separa-
                                                                 tions occur when play has moved far from the advanced
                                                                 attackers, who then make long runs toward the ball to
                                                                 rejoin the play.
                                                                    The smoother midfielder curve may reflect their role in
                                                                 connecting defense and attack. Midfielders often move
                                                                 with the play and provide support around the ball, so
                                                                 their motion can retain a substantial inward component
                                                                 over a broad range of r. This role may also explain why
                                                                 their curve lacks both the small-r defender minimum and
                                                                 the large-r attacker maximum. As r increases, their mo-
                                                                 tion may more often involve maintaining position and
                                                                 team shape rather than moving directly toward the ball,
                                                                 leading to a gradual reduction in the inward component.
                                                                    The role-resolved results of Novillo et al. [19] provide
                                                                 a useful comparison. Their total-speed curves vary com-
                                                                 paratively smoothly with player–ball distance, with no
FIG. 6. Mean radial drift velocity separated by player role.     counterpart of the pronounced defender minimum near
The attacker, midfielder, and defender curves are equal-weight   r ≃ 12 m, and their continuous analysis ends at 50 m,
averages over Games 3–10, for which registered outfield-player   before the attacker maximum found here. The role-
roles are available. For comparison, the solid black curve       dependent structure in D(r) therefore provides informa-
is the corresponding eight-game mean without role separa-        tion complementary to their role-resolved speed analysis.
tion. Only 5-m player–ball distance intervals to which all
                                                                    The spatial fields can be used to show how this role
eight games contribute are shown. Goalkeepers and the near-
est player are excluded. Positive values denote mean motion      dependence varies with ball position. Figure 7 shows the
toward the ball.                                                 mean K(x, y) fields for the same three roles. All three
                                                                 have reduced inward drift velocity near the goalmouths,
                                                                 but the magnitude and sign depend on role.
   The radial curves show a clear dependence on player              In the smoothed eight-game mean fields, K(x, y) re-
role. As shown in Fig. 6, attackers and midfielders have         mains non-negative throughout for attackers and mid-
the strongest inward drift velocity at low r, both reach-        fielders, with minimum values of about 0.07 m s−1 and ef-
ing about 2.0 m s−1 . The defender curve is lower than           fectively zero, respectively. Only the defenders show neg-
either, and it decreases to a pronounced minimum near            ative values near the goals, reaching about −0.2 m s−1 .
r ≃ 12 m before increasing with distance. The midfielder         Thus the effective repulsion near the goalmouths in the
curve decreases gradually with increasing r, whereas the         combined outfield-player K(x, y) field arises entirely from
attacker curve remains close to 0.9 m s−1 over roughly           defenders: attackers and midfielders continue to move, on
15–50 m and then increases at larger r. The three role           average, toward the ball there.
curves become most similar over about 35–50 m. We                   Analysis of the fields in Fig. 7 shows that the central
discuss these curves in more detail below.                       depression discussed in Sec. V is present for all three roles
   The shallow local minimum near r ≃ 12 m noted ear-            and is strongly role dependent. Using the same central-
lier in the role-averaged D(r) is not accidental: it arises      region and non-goalmouth definitions, the reduction is
from the pronounced minimum in the defender contribu-            about 5% for attackers, 11% for midfielders, and 22%
tion. A plausible explanation is tactical. At player–ball        for defenders. This is consistent with the earlier inter-
separations of order 10–15 m, defenders may hold the             pretation that, for central ball positions, tactically useful

                                                                                                                            8

                                                                     VII.    DISCUSSION AND CONCLUSIONS

                                                                    Using tracking data from ten games, we provide a
                                                                 quantitative description of a familiar feature of football:
                                                                 players reorganize their motion around the ball. The ex-
                                                                 tracted drift velocity is not a force or an acceleration,
                                                                 but the signed component of each player’s velocity along
                                                                 the direction toward the instantaneous ball position. By
                                                                 excluding restarts and constrained phases of play, the
                                                                 goalkeepers, the player nearest to the ball, and very small
                                                                 player–ball separations, we focus on the surrounding out-
                                                                 field players during open play.
                                                                    The equal-weight mean inward drift velocity over the
                                                                 ten games is about 0.9 m s−1 . This is not the players’
                                                                 total running speed, but the component directed toward
                                                                 the ball after averaging over many player–time observa-
                                                                 tions. The mean drift velocity is positive in all ten games,
                                                                 despite differences in match outcome, score history, and
                                                                 drift-velocity magnitude.
                                                                    The distance-dependent radial drift velocity D(r)
                                                                 shows a pronounced short-range enhancement followed
                                                                 by a broad plateau. At the shortest analyzed separations,
                                                                 D(r) rises to about 1.6 m s−1 even after the nearest player
                                                                 has been excluded, before decreasing rapidly and passing
                                                                 through a shallow local minimum near r ≃ 12 m. At
                                                                 larger distances, the ten-game mean remains close to its
                                                                 overall value over a broad range. Thus the radial depen-
                                                                 dence consists of a short-range enhancement, a shallow
                                                                 minimum, and an extended region of approximately con-
                                                                 stant inward drift velocity rather than an inverse-power
                                                                 law.
                                                                    The ball-position field K(x, y) provides the comple-
                                                                 mentary spatial description. Away from the goalmouths,
FIG. 7. Mean spatial drift-velocity field separated by player    K(x, y) is broadly positive across the pitch. A broad cen-
role: (a) attackers, (b) midfielders, and (c) defenders. Each    tral depression lies about 15% below the non-goalmouth
map is the equal-weight average over Games 3–10 and uses         average, whereas the reduction is stronger near the goal-
the same 24 × 16 pitch grid, symmetry averaging, and count-      mouths, where K(x, y) can become slightly negative. In
weighted Gaussian smoothing as the main K(x, y) map. The         the effective-field analogy, the predominantly attractive
common color scale runs from −0.3 to 1.7 m s−1 . Positive val-   field develops weak local repulsion near the goals.
ues denote mean motion toward the ball and negative values          For the eight games with registered player roles, sepa-
mean motion away from it.
                                                                 rating the players into attackers, midfielders, and defend-
                                                                 ers reveals the origin of several of these features. At short
                                                                 range, attackers and midfielders have the strongest in-
                                                                 ward drift velocity, both reaching about 2 m s−1 , whereas
movements by the surrounding players need not have a             the defender curve falls to a much deeper minimum of
large component toward the ball.                                 about 0.3 m s−1 near r ≃ 12 m. This defender minimum
                                                                 accounts for the much shallower minimum in the role-
  The appendices give the numerical details and ro-              averaged D(r). The three curves become most similar
bustness tests behind the results presented above. Ap-           at intermediate distances. At larger distances, around
pendix A contains the filtering, binning, and data vol-          60 m, the attacker inward drift velocity develops a pro-
umes used in the calculations. Appendix B gives the              nounced maximum, whereas the defender inward drift
nearest-player inclusion test. Appendix C presents the           velocity continues to increase and the midfielder curve
K(x, y) maps before symmetry averaging and reports               remains relatively flat. The spatial fields give an even
the team-by-team comparison. Appendix D gives the                clearer separation: K(x, y) remains non-negative for at-
player-density test discussed above in connection with           tackers and midfielders, whereas only defenders produce
the central depression. Appendix E contains goalkeeper-          negative values near the goals. Thus the weak effective
inclusion and half-match tests, together with goalkeeper-        repulsion near the goalmouths arises entirely from de-
resolved results for D(r) and K(x, y).                           fenders.

                                                                                                                           9

   The method used to construct D(r) and K(x, y) is not        the markers used to define it differed between the data
specific to association football. In any team sport in         formats.
which players move in relation to a ball, puck, or ball car-      Let t0 and t1 denote the start and end times associated
rier, their velocities can be projected toward that moving     with one such stoppage or constrained-play marker. For
reference and averaged in the same way. In basketball,         Games 1 and 2, these were annotated restart or inter-
handball, ice hockey, lacrosse, rugby, or American foot-       ruption events, including corners, throw-ins, goal kicks,
ball, D(r) could quantify how strongly players move to-        kickoffs, free kicks, fouls, cards, ball-out events, and simi-
ward it as a function of distance, whereas K(x, y) could       lar interruptions. For Game 3, the event file was not used
characterize how this tendency varies across the court,        for this filtering step; instead, the markers were intervals
rink, or field. For football itself, these drift-velocity      in which the public ball position was missing or outside
measures could provide compact descriptors of playing          the pitch. For Games 4–10, the markers were derived
style. A larger D(r) at a given distance would indicate a      from the Bundesliga event data. Each event provides an
stronger tendency to close on the ball, whereas a smaller      event-time timestamp, and some events additionally pro-
value would indicate that players more often maintain          vide a decision-time timestamp. When both timestamps
spacing, delay, or move less directly toward it. From          were present, t0 was taken as the earlier of the event time
the complementary field K(x, y), one can identify where        and decision time and t1 as the later. When no decision
on the pitch these tendencies are strongest or weakest.        time was provided, t0 = t1 was set equal to the event
Such quantities should not by themselves be interpreted        time. In all cases, tracking frames satisfying
as measures of performance, but they provide objective
observables for comparing teams, playing roles, match                            t0 − 3 s ≤ t ≤ t1 + 10 s              (A1)
states, halves, score states, levels of play, and changes
                                                               were excluded.
over a season.
                                                                  After this time-window filtering, a valid ball coordi-
   We deliberately limit the present study to ten pub-         nate was required, and the neighboring frames needed
lic matches and to the radial component of player mo-          for the central-difference velocity in Eq. (2) had to be
tion relative to the instantaneous ball position. We do        available within the same period. For the Bundesliga
not explicitly model possession, passing choices, pressing     data, the supplied ball-status flag was also required to
triggers, defensive lines, tactical formations, or individ-    indicate that the ball was in play. At the player level,
ual decision making. Nevertheless, the principal result        both goalkeepers were excluded, followed by the remain-
is robust: over much of open play, the collective motion       ing player nearest to the ball at each frame, and obser-
of the surrounding players contains a persistent inward        vations with r < 2 m were removed before forming the
component toward the ball, with a characteristic depen-        averages. Referee tracks, where present, were not in-
dence on player–ball distance, systematic spatial varia-       cluded in the player set. The resulting data volumes
tion across the pitch, and clear differences between play-     are shown in Table III. The derived stoppage-window
ing roles. The ball is not a planet, and football players      files used to define the retained data are provided in the
are not satellites orbiting it, but the tracking data nev-     Supplemental Material [32]. This contains the ten game-
ertheless reveal a measurable effective field that provides    specific exclusion-window files, a game-to-file mapping,
a compact statistical description of how player motion is      and a description of the marker definitions and common
organized around the ball.                                     exclusion procedure.
                                                                  The retained times and the final number of Di (t) values
                                                               for each game are shown graphically in Fig. 8. Although
               ACKNOWLEDGMENTS                                 the filtering removes a substantial part of each match,
                                                               the retained data are comparable in size across the ten
  The author thanks Metrica Sports and Bassek et al.           games.
for making the Metrica Sports and Bundesliga tracking
data, respectively, publicly available.
                                                                     Appendix B: Nearest-player inclusion test

                                                                 In the analysis presented in the main text, the player
    Appendix A: Filtering and numerical details                nearest to the ball is omitted at each included frame.
                                                               This should not be interpreted as an attempt to identify
   This appendix gives the numerical filtering rules used      possession. The rule is purely kinematic: the omitted
to produce the retained data in Table III. Games 1 and         player is simply the player with the smallest distance to
2 are supplied as standard Metrica CSV tracking and            the ball in that frame. In many cases this player will
event files, whereas Game 3 is supplied in a later Met-        be carrying, receiving, shielding, or challenging for the
rica format with separate tracking, metadata, and event        ball, but the rule does not require a possession label. Its
files. Games 4–10 use the Bundesliga data, with separate       purpose is to remove the player most directly constrained
tracking, event, and match-information files. The same         by the ball and to analyze the motion of the surrounding
exclusion window was used for all ten games, although          players.

                                                                                                                             10


TABLE III. Data volumes after filtering for the 10 games. The penultimate column gives the number of individual values of
Di (t) entering the averages reported in the main text after all exclusions described. Each value corresponds to one retained
player at one retained time; the final column gives the corresponding per-game mean Di (t).
Game           Raw time (min)        Included time (min)         Included frames      Values of Di (t)     Mean Di (t) (m s−1 )
Game 1             96.67                    39.95                     59,924            1.133 × 106              0.707
Game 2             94.10                    37.75                     56,620            1.069 × 106              0.756
Game 3             95.84                    35.55                     53,324            1.009 × 106              0.823
Game 4             97.31                    38.31                     57,472            1.086 × 106              1.095
Game 5             91.48                    30.31                     45,472            0.859 × 106              1.104
Game 6             94.37                    26.72                     40,075            0.719 × 106              0.917
Game 7             95.02                    32.02                     48,026            0.908 × 106              1.020
Game 8             97.47                    36.84                     55,266            1.045 × 106              0.921
Game 9             94.90                    40.61                     60,911            1.138 × 106              0.932
Game 10            97.87                    41.56                     62,344            1.180 × 106              0.609
Total              955.04                   359.62                   539,434           10.146 × 106                −




FIG. 8. Graphical summary of the filtering in Table III. (a) Raw tracked time and included open-play time for the ten games.
(b) Final number of retained values of Di (t) after all exclusions.


   It is useful to test explicitly whether this choice changes     in the cell and the nearest-player observation also satisfies
the calculated averages. The expectation is different for          the r ≥ 2 m cutoff, so that it is actually added to the aver-
D(r) and for K(x, y). For the radial curve, including              age. Let knear (x, y) denote the mean radial drift velocity
the nearest player can add one extra observation per re-           of these added nearest-player observations. If Nexcl (x, y)
tained frame, provided that the observation satisfies the          is the number of retained non-nearest-player observations
same player-level validity conditions and r ≥ 2 m cut-             in the cell, then N̄ (x, y) ≡ Nexcl (x, y)/Madd (x, y) is the
off. When added, that observation belongs to the dis-              ratio of the number of non-nearest-player observations
tance interval containing the minimum player–ball dis-             already contributing to the cell average to the number of
tance in that frame. Therefore it should mainly affect             nearest-player observations that are added. For cells with
the shortest-distance intervals and should not materially          Madd (x, y) > 0, including the nearest player changes the
change the intermediate- or large-distance part of D(r),           cell average according to
except in rare frames where even the nearest player is far
from the ball.                                                                                 knear (x, y) − Kexcl (x, y)
                                                                    Kincl (x, y) − Kexcl (x, y) =                          .
   For the field K(x, y), the values entering the average                                             N̄ (x, y) + 1
are determined by the pitch cell in which the ball lies,                                                                   (B1)
rather than by the player–ball distance. Let Kexcl (x, y)          For any cell with Madd (x, y) = 0, no nearest-player ob-
denote the cell average used in the analysis presented             servation is added and Kincl (x, y) = Kexcl (x, y). Thus
in the main text, with the nearest player excluded, and            K(x, y) can shift when the nearest player is included,
let Kincl (x, y) denote the corresponding cell average ob-         but the effect is diluted by the much larger number
tained when that player is included. Let Madd (x, y) de-           of retained non-nearest-player observations already con-
note the number of retained frames in which the ball lies          tributing to each cell average. For the 10-game aver-

                                                                                                                          11

age, including the nearest player changes the arithmetic         K(x, y) were recomputed from the two subsets. Table IV
mean of K(x, y) over the 384 pitch cells from 0.918 to           summarizes the results. The team mean drift velocities
0.927 m s−1 . The maximum absolute difference between            differ by no more than 26% in the present sample. The
Kincl (x, y) and Kexcl (x, y) in any cell is 0.041 m s−1 , al-   team-resolved D(r) curves have Pearson correlations be-
though the corresponding fractional difference can be ap-        tween 0.29 and 0.97.
preciable in cells where K(x, y) is close to zero. These
results are consistent with the cell-by-cell dilution ex-          Figure 11 shows the corresponding team-separated ra-
pressed by Eq. (B1).                                             dial curves. The ball-centered drift velocity remains
                                                                 present when the two sides are treated separately. Al-
   Figure 9 shows the numerical effect of restoring the
                                                                 though the two teams differ in overall drift velocity and
nearest player. In panel (a), the solid black curve, labeled
                                                                 in the detailed form of D(r), the main features of the
“nearest player excluded,” is the ten-game mean D(r)
                                                                 full-game curves are retained.
shown in Fig. 3(b). The orange dashed curve is a sep-
arate robustness calculation in which the nearest player            The two teams in the same game do not always have
is restored while all other analysis choices are left un-        the same mean inward drift velocity: the difference is
changed. Restoring this player lowers the first-bin mean,        largest in Game 1 (26%) and Game 2 (17%), whereas it
but has almost no effect at larger player–ball distances.        is below 9% in each of the remaining games. The de-
There is no contradiction between the two short-distance         tailed radial dependence can also differ between the two
values: they correspond to two different player popula-          sides, as reflected by the wider range of D(r) correla-
tions. Adding the nearest player lowers the first-bin av-        tions, from 0.29 to 0.97. In contrast, the team-resolved
erage because the mean Di (t) of the added observations          K(x, y) maps retain similar broad spatial structures in
is below the mean of the observations already present in         every game, with cell-by-cell Pearson correlations rang-
that interval.                                                   ing from 0.904 to 0.988. Thus the large-scale spatial field
   Panel (b) shows the corresponding ten-game                    is not an artifact of averaging two unrelated team-specific
symmetry-averaged K(x, y) field when the nearest                 fields, although both the overall drift velocity and the
player is restored. The spatial pattern changes very             detailed radial dependence can contain substantial team-
little. The Pearson correlation with the corresponding           and game-dependent variation.
map in Fig. 4, obtained with the nearest player excluded,
is 0.9996, and the mean absolute cell-by-cell difference is
only about 0.009 m s−1 . This small change is consistent
with Eq. (B1), because at most one additional player
observation is added per retained frame to the many
player observations contributing to each pitch cell.                        Appendix D: Player-density test
   The positive inward drift velocity is therefore not an
artifact of excluding the nearest player. The exclusion
defines the population considered in the main text: the            One can also ask whether the central depression and
motion of the surrounding outfield players rather than           goalmouth suppression in K(x, y) could be related simply
that of the player most directly constrained by the ball.        to the spatial distribution of the players. If this were the
Restoring that player produces a visible reduction only          case, a similar feature should appear in a position-count
in the shortest-distance part of D(r) and leaves both the        map. We constructed the player-density map shown in
plateau at larger r and the spatial structure of K(x, y)         Fig. 12 from the same retained open-play frames as the
essentially unchanged.                                           drift velocity analysis, but counting all players present in
                                                                 each frame. Both goalkeepers and the player nearest to
                                                                 the ball are included. The map records where players are
       Appendix C: Full-pitch K(x, y) maps and                   located on the pitch, rather than how they move toward
             team-by-team comparison                             the ball.
                                                                    The largest density occurs at the center of the pitch,
  The K(x, y) maps in the main text are symmetry-                to within the grid resolution. Thus the central depres-
averaged to emphasize the common structure of the mea-           sion in K(x, y) is not caused by a lack of players in the
sured fields. Figure 10 shows the corresponding full-            central region. Players are often concentrated there, but
pitch, game-resolved K(x, y) fields before symmetry aver-        their average motion has a smaller component toward the
aging. The purpose is to make explicit what is simplified        ball. Likewise, near the goalmouths, the negative values
by the symmetry operation. The individual games con-             of K(x, y) depend on the direction of player motion and
tain end-to-end and left–right asymmetries, as expected          do not follow from the density map. This is because the
for real matches, but the broad features of the field re-        player-density map and K(x, y) are different quantities.
main visible before folding.                                     The density map counts player positions on the pitch,
  As a second comparison, the same calculation was re-           whereas K(x, y) averages the component of player veloc-
peated separately for the two teams in each game. The            ity toward the ball when the ball lies in a given pitch
values of Di (t) were split by team, and both D(r) and           cell.

                                                                                                                              12




FIG. 9. Nearest-player inclusion test. (a) Ten-game mean radial drift velocity curve D(r) with the nearest player excluded (solid
black) and included (dashed orange), with all other analysis choices unchanged. (b) Ten-game symmetry-averaged K(x, y) map
with the nearest player included.




FIG. 10. Full-pitch maps of K(x, y) before symmetry averaging. Each panel shows one game on the original pitch coordinates
after the same filtering and count-weighted Gaussian smoothing used for the symmetry-averaged K(x, y) maps, with a Gaussian
standard deviation of one grid cell (σx = 4.375 m and σy = 4.25 m).


   Appendix E: Goalkeeper effects and half-match                  less: the correlations between the goalkeeper-excluded
                    variation                                     and goalkeeper-included K(x, y) maps range from 0.9944
                                                                  to 0.9998. Thus restoring the goalkeepers reduces the
   The calculations reported in the main text exclude             mean inward drift velocity but has little effect on the
the two goalkeepers in each game. This choice reflects            overall spatial form of K(x, y).
their highly specialized and positionally constrained role,          For completeness, we also examine the goalkeepers as
which differs qualitatively from that of the outfield play-       a separate playing role using the same Games 3–10 used
ers. To test the influence of this choice, we repeated the        in the role-resolved analysis. This comparison is distinct
calculation after restoring the two goalkeepers in each           from the preceding ten-game goalkeeper-inclusion test:
game while leaving all other analysis choices unchanged,          here the goalkeeper-only results and the outfield-player
including exclusion of the nearest player and the r ≥ 2 m         reference are both equal-weight averages over the same
cutoff.                                                           eight games.
   Table V compares the goalkeeper-excluded calculation             Figure 13(a) compares the eight-game mean D(r) for
used in the main text with a calculation in which the two         the outfield-player sample with that for the goalkeepers
goalkeepers are restored. It reports the change in the            alone. The outfield-player curve is restricted to Games 3–
global mean Di (t) and the correlation between the corre-         10 and excludes both goalkeepers and the player near-
sponding symmetry-averaged K(x, y) maps. The global               est to the ball. The goalkeeper-only curve lies below
mean values are also compared graphically in Fig. 14(a).          the outfield-player curve over most of the distance range
   Restoring the goalkeepers decreases the global mean            and becomes negative at intermediate player–ball sepa-
inward drift velocity by between 7.8% and 9.2% across             rations, approximately 15–40 m. At larger separations it
the ten games, with an average decrease of about 8.4%.            becomes positive again. This behavior is consistent with
This is consistent with the positionally constrained mo-          the reduction in the global mean drift velocity seen when
tion of goalkeepers. The spatial pattern changes much             the goalkeepers are restored in the ten-game test above.

                                                                                                                               13


TABLE IV. Team-by-team comparison for the ten games. Team 1 and Team 2 follow the order of the two sides in Table I.
The percentage difference is 100 × |D̄1 − D̄2 |/D̄, where D̄ is the mean of the two team mean drift velocities. Correlations
(labeled “corr.”) are Pearson correlations between corresponding sampled distance intervals or corresponding symmetry-
averaged K(x, y) grid cells. The D(r) correlations use distance intervals for which both team curves contain at least 103 values.
All calculations use the same analysis choices as in the main text.
                       Team 1                      Team 2
Game                                                                        % Difference        D(r) corr.         K(x, y) corr.
                  mean Di (t) (m s−1 )        mean Di (t) (m s−1 )
Game 1                  0.615                       0.799                      26.0%               0.29                0.981
Game 2                  0.820                       0.693                      16.7%               0.90                0.953
Game 3                  0.830                       0.816                       1.6%               0.91                0.975
Game 4                  1.129                       1.060                       6.3%               0.83                0.959
Game 5                  1.056                       1.151                       8.7%               0.92                0.988
Game 6                  0.902                       0.934                       3.5%               0.96                0.985
Game 7                  1.009                       1.030                       2.0%               0.90                0.960
Game 8                  0.932                       0.911                       2.3%               0.91                0.904
Game 9                  0.923                       0.942                       2.1%               0.84                0.988
Game 10                 0.626                       0.593                      5.4%                0.97                0.972




FIG. 11. Team-separated radial drift velocity curves. The values of Di (t) were split by team before constructing D(r). For
Game 3, the two sides are labeled Team A and Team B.


   Panel (b) shows the corresponding eight-game mean                 ther stronger or weaker inward drift velocity: some games
goalkeeper-only K(x, y) field. When the ball is in a broad           show an increase, others a decrease, and several change
central region of the pitch, the mean goalkeeper drift ve-           only slightly. Most importantly, the mean inward drift
locity is negative, whereas it is positive when the ball             velocity remains positive in both halves of all ten games.
is closer to either end. This pattern is consistent with             Thus the persistent inward drift velocity does not de-
the specialized positioning of goalkeepers: when the ball            pend on averaging the two halves of a match together,
lies centrally, their motion near their own goal has, on             although its magnitude naturally varies between halves.
average, a component away from the instantaneous ball                   Finally, Fig. 15 compares the ten-game mean D(r)
position. When the ball is closer to either end, the mean            with the goalkeepers excluded and included. In both
goalkeeper inward drift velocity becomes positive. The               calculations, the player nearest to the ball is excluded.
goalkeeper-only field therefore differs clearly from that of         Restoring the two goalkeepers has relatively little ef-
the outfield players.                                                fect at short and intermediate distances but progres-
  The half-match results are shown graphically in                    sively reduces the mean inward drift velocity at large
Fig. 14(b), using the values listed in Table VI. The                 r, producing a stronger decrease beyond about 40–50 m.
half-to-half differences range from −16.2% to +12.1%,                This stronger large-distance decrease is consistent with
with a mean absolute difference of about 6.4%. There is              Fig. 13(a), where the goalkeeper-only D(r) lies well be-
no systematic tendency for the second half to exhibit ei-            low the corresponding outfield-player curve over much of

                                                                                                                             14


TABLE V. Goalkeeper-inclusion test for the ten games. The two goalkeepers, normally excluded, are restored while all other
analysis choices are unchanged. The percentage change is the decrease in the global mean drift velocity when the goalkeepers are
included. The last column gives the Pearson correlation coefficient between the goalkeeper-excluded and goalkeeper-included
symmetry-averaged K(x, y) maps.
                     Goalkeepers excluded              Goalkeepers included
Game                                                                                    Decrease             K(x, y) map corr.
                     Mean Di (t) (m s−1 )              Mean Di (t) (m s−1 )
Game 1                      0.707                             0.642                       9.2%                     0.9995
Game 2                      0.756                             0.689                       8.9%                     0.9996
Game 3                      0.823                             0.748                       9.2%                     0.9998
Game 4                      1.095                             1.007                       8.0%                     0.9944
Game 5                      1.104                             1.016                       8.0%                     0.9968
Game 6                      0.917                             0.837                       8.7%                     0.9973
Game 7                      1.020                             0.940                       7.8%                     0.9948
Game 8                      0.921                             0.846                       8.1%                     0.9969
Game 9                      0.932                             0.860                       7.8%                     0.9989
Game 10                     0.609                             0.560                       8.1%                     0.9989



TABLE VI. Half-match comparison of the global mean inward drift velocity. The listed times are the open-play times remaining
after restart windows and other constrained phases of play are removed. The mean values use the goalkeeper exclusion, nearest-
player exclusion, and r ≥ 2 m cutoff used in the main text. The percentage difference is 100(D2 − D1 )/[(D1 + D2 )/2], where
D1 and D2 are the first- and second-half means, respectively.
                                 First half                          Second half
             First-half time                    Second-half time
Game                            mean Di (t)                          mean Di (t)    Difference     Comment
                  (min)                              (min)
                                  (m s−1 )                             (m s−1 )
Game 1            17.52            0.706             22.43              0.708        +0.3%         nearly unchanged
Game 2            23.28            0.721             14.47              0.813        +12.1%        stronger second half
Game 3            16.19            0.834             19.36              0.814        −2.4%         slightly weaker second half
Game 4            23.60            1.067             14.72              1.140        +6.6%         stronger second half
Game 5            15.59            1.102             14.73              1.105        +0.3%         nearly unchanged
Game 6            17.15            0.911              9.57              0.927        +1.7%         slightly stronger second half
Game 7            16.14            1.009             15.88              1.031        +2.2%         slightly stronger second half
Game 8            22.96            0.976             13.89              0.830        −16.2%        weaker second half
Game 9            24.41            0.959             16.20              0.890        −7.5%         weaker second half
Game 10           21.86            0.652             19.70              0.561        −15.0%        weaker second half



                                                                   preciable change in its overall spatial form.




FIG. 12. Ten-game player-density map, including the goal-
keepers and the player nearest to the ball, on the same 24×16
pitch grid as K(x, y). The same count-weighted Gaussian
smoothing as in the other maps was used.


the distance range.
  We also recalculated K(x, y), averaged over all ten
games, with the goalkeepers included and found no ap-

                                                                                                                              15




FIG. 13. Goalkeeper-specific drift velocity for the eight games used for the role-resolved analysis. (a) Equal-weight mean radial
drift velocity D(r) for the outfield players and for the goalkeepers alone. Solid black curve: the two goalkeepers are excluded
and, among the remaining outfield players, the player nearest to the ball at each frame is also excluded. Orange dashed curve:
only the two goalkeepers in each game are included. Both curves are averaged over the same eight games and use the same
open-play filtering, r ≥ 2 m cutoff, and radial binning. (b) Equal-weight mean goalkeeper-only K(x, y) field after the same
symmetry averaging and count-weighted Gaussian smoothing used for the other K(x, y) maps. Positive values denote mean
motion toward the ball and negative values mean motion away from it.




                                                                  FIG. 15. Ten-game mean radial drift velocity D(r) with the
                                                                  two goalkeepers excluded (solid black circles) and included
                                                                  (solid blue squares). In both calculations, the player nearest
                                                                  to the ball is excluded. The same open-play filtering, r ≥ 2 m
                                                                  cutoff, and 5 m distance intervals are used. Positive values
                                                                  denote mean motion toward the ball.




FIG. 14. Goalkeeper-inclusion and half-match tests for the
mean inward drift velocity. (a) Global mean inward drift ve-
locity with the goalkeepers excluded and with the two goal-
keepers restored. (b) Global mean inward drift velocity calcu-
lated separately for the first and second halves of each game.

                                                                                                                              16




 [1] D. Helbing and P. Molnár, Phys. Rev. E 51, 4282 (1995).          foyo Roman, R. López del Campo, R. Resta, and J. M.
 [2] T. Vicsek, A. Czirók, E. Ben-Jacob, I. Cohen, and                Buldú, Sci. Rep. 14, 11780 (2024).
     O. Shochet, Phys. Rev. Lett. 75, 1226 (1995).                [20] R. S. Mendes, L. C. Malacarne, and C. Anteneodo, Eur.
 [3] J. Toner and Y. Tu, Phys. Rev. Lett. 75, 4326 (1995).             Phys. J. B 57, 357 (2007).
 [4] M. Ballerini, N. Cabibbo, R. Candelier, A. Cavagna,          [21] A. Kijima, K. Yokoyama, H. Shima, and Y. Yamamoto,
     E. Cisbani, I. Giardina, V. Lecomte, A. Orlandi,                  Eur. Phys. J. B 87, 41 (2014).
     G. Parisi, A. Procaccini, M. Viale, and V. Zdravkovic,       [22] T. Narizuka and Y. Yamazaki, EPL 116, 68001 (2016).
     Proc. Natl. Acad. Sci. U.S.A. 105, 1232 (2008).              [23] W. Frencken, K. Lemmink, N. Delleman, and C. Viss-
 [5] A. Cavagna, A. Cimarelli, I. Giardina, G. Parisi, R. San-         cher, Eur. J. Sport Sci. 11, 215 (2011).
     tagati, F. Stefanini, and M. Viale, Proc. Natl. Acad. Sci.   [24] F. A. Moura, L. E. B. Martins, R. O. Anido, P. R. C.
     U.S.A. 107, 11865 (2010).                                         Ruffino, R. M. L. Barros, and S. A. Cunha, J. Sports Sci.
 [6] A. Bialkowski, P. Lucey, P. Carr, Y. Yue, S. Sridharan,           31, 1568 (2013).
     and I. Matthews, in Proc. 2014 IEEE Int. Conf. Data          [25] M. Welch, T. M. Schaerf, and A. Murphy, PLoS ONE
     Min. (IEEE, 2014) pp. 725–730.                                    16, e0251970 (2021).
 [7] J. Gudmundsson and M. Horton, ACM Comput. Surv.              [26] A. Chacoma, N. Almeira, J. I. Perotti, and O. V. Billoni,
     50, 1 (2017).                                                     Phys. Rev. E 102, 042120 (2020).
 [8] B. Low, D. Coutinho, B. Gonçalves, R. Rein, D. Mem-         [27] A. Chacoma, O. V. Billoni, and M. N. Kuperman, Phys.
     mert, and J. Sampaio, Sports Med. 50, 343 (2020).                 Rev. E 106, 044308 (2022).
 [9] R. Rein and D. Memmert, SpringerPlus 5, 1410 (2016).         [28] A. Chacoma, N. Almeira, J. I. Perotti, and O. V. Billoni,
[10] F. R. Goes, L. A. Meerhoff, M. J. O. Bueno, D. M.                 Phys. Rev. E 104, 024110 (2021).
     Rodrigues, F. A. Moura, M. S. Brink, M. T. Elferink-         [29] Metrica Sports, Sample data, https://github.com/
     Gemser, A. J. Knobbe, S. A. Cunha, R. S. Torres, and              metrica-sports/sample-data, public sample tracking
     K. A. P. M. Lemmink, Eur. J. Sport Sci. 21, 481 (2021).           and event data. Accessed 20 June 2026.
[11] T. Taki and J.-i. Hasegawa, in Proc. Comput. Graph. Int.     [30] M. Bassek, R. Rein, H. Weber, and D. Memmert, Sci.
     2000 (IEEE, 2000) pp. 227–235.                                    Data 12, 195 (2025).
[12] A. Fujimura and K. Sugihara, Syst. Comput. Jpn. 36, 49       [31] An alternative scalar quantity, −ṙi (t), estimated with
     (2005).                                                           the same central difference, measures the rate of change
[13] J. Fernández and L. Bornn, in Proc. MIT Sloan Sports             of the player–ball separation and therefore includes the
     Anal. Conf. (2018).                                               motion of the ball. Its equal-weight 10-game mean lies be-
[14] W. Spearman, in Proc. MIT Sloan Sports Analytics Conf.            tween about −0.14 and +0.01 m s−1 over 2 ≤ r < 65 m,
     (2018).                                                           consistent with little systematic change in player–ball
[15] F. Martens, U. Dick, and U. Brefeld, Front. Sports Act.           separation on average. We retain Eq. (3) because it mea-
     Living 3, 676179 (2021).                                          sures the player’s directed motion toward the instanta-
[16] D. Link, S. Lang, and P. Seidenschwarz, PLoS ONE 11,              neous ball position.
     e0168768 (2016).                                             [32] See Supplemental Material at [URL will be inserted by
[17] P. Power, H. Ruiz, X. Wei, and P. Lucey, in Proc. 23rd            publisher] for the derived stoppage-window files used in
     ACM SIGKDD Int. Conf. Knowl. Discov. Data Min.                    the 10-game analysis, including the ten game-specific
     (ACM, 2017) pp. 1605–1613.                                        exclusion-window files, a game-to-file mapping, and a de-
[18] T. Narizuka, Y. Yamazaki, and K. Takizawa, Sci. Rep.              scription of the filtering procedure.
     11, 5509 (2021).
[19] Á. Novillo, A. Cordón-Carmona, A. Garcı́a-Aliaga, I. Re-


