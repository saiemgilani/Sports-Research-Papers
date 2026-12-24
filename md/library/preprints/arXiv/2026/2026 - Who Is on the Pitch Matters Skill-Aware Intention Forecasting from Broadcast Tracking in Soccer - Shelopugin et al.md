<!-- source: library/preprints/arXiv/2026/2026 - Who Is on the Pitch Matters Skill-Aware Intention Forecasting from Broadcast Tracking in Soccer - Shelopugin et al.pdf -->
<!-- item: https://arxiv.org/abs/2612.37769 -->
<!-- authors: Andrei Shelopugin, Kirill Klem, Nikita Vasyukhin -->
<!-- machine conversion from the stored PDF via pdftotext, 2026-12-24; equations, tables and figures are NOT preserved - consult the PDF for those -->

# Who Is on the Pitch Matters: Skill-Aware Intention Forecasting from Broadcast Tracking in Soccer

                                                                         Who Is on the Pitch Matters:
                                                    Skill-Aware Intention Forecasting from Broadcast Tracking in Soccer

                                                               Andrei Shelopugin* 1 , Kirill Klem2 , and Nikita Vasyukhin1
                                                                                    1
                                                                                        Independent Researcher
                                                                                          2
                                                                                            Central University


                                                                                         December 2026
arXiv:2612.37769v1 [stat.AP] 22 Dec 2026




                                                                                              Abstract
                                           Most models that forecast what a soccer player will do with the ball treat the players as inter-
                                           changeable: two players in the same spot get the same forecast, whoever they are. Most of the
                                           few that take identity into account do it through a player ID. An ID adds one dimension per player,
                                           so it needs a lot of data for every one of them and overfits when a season or two is all there is;
                                           it also says nothing about a player the model has not seen. We model the players as individual
                                           agents instead, each described by what he usually does and how well: a few statistics and ratings
                                           from his club seasons before the tournament. We test this on broadcast tracking of the 2022 FIFA
                                           World Cup. At every action on the ball we forecast the type of action, and for a pass the intended
                                           receiver, the height and the end point; for a carry, its end point. First, the network reads the scene:
                                           where every player is and how he moves, but not who he is. Then the descriptors are added, and
                                           each forecast gets its own set of them. In cross-validation over 44 matches and on ten held-out
                                           test matches, the descriptors improve the forecast of the action and of the receiver, and both im-
                                           prove even for players the model never saw in training. Broadcast tracking needs one more step:
                                           the provider’s estimates of players outside the camera view use later frames. We replace them
                                           with an honest state, each unseen player standing where he was last seen, which recovers about
                                           two fifths of the leaked gain. Finally, a professional analyst judged every action in the 90 minutes
                                           of the World Cup final; where he would have chosen another action, the model is less sure of the
                                           player’s choice too. The code is at https://github.com/andreyshelopugin/WhoIsOnThePitch.
                                           Keywords: soccer, broadcast tracking, action forecasting, multi-agent modelling, heterogeneous
                                           agents, player metrics, sports analytics


                                           1   Introduction

                                           Soccer is a complex game: twenty-two players interact in long continuous phases of play. On
                                           top of that, every player is different. Each brings his own skills and habits to the pitch: some
                                           dribble well, some pass well, others stand out in other parts of the game. The same situation can
                                           therefore play out in very different ways depending on who is involved, and this is a large part
                                           of what makes the game so hard to model. This is also why coaches and scouts study individual
                                           players so closely.
                                               At every moment, the player on the ball has to choose what to do next, and the range of
                                           options is huge. He can pass, dribble, carry the ball into space, shoot or simply clear it away.
                                           Each of these choices has many versions. A pass can go to any teammate or into space, along
                                               * Corresponding author: shelopuginandrey@gmail.com




                                                                                                 1

the ground or through the air, slow or fast, curled or straight, to the feet or ahead of the runner.
Forecasting this choice is useful in many places. It is needed to evaluate decisions, to find the
options a player did not see, and to simulate how a match would go with a different line-up.
     When an action fails, there are two very different explanations. The player may have made
a poor decision, or he may have made a good decision and executed it badly. A pass that is
intercepted can be a bad idea, or a good idea played slightly off target. It also works the other
way round: a winger sends in a cross, the ball flies over the goalkeeper and drops into the net.
By the outcome it is a wonderful shot; by the intention it was a cross, and a poorly struck one,
whatever the winger says after the match. Evaluating players fairly requires telling the decision
and the execution apart, and most data do not. We model the decision itself, not its outcome, so
that execution can then be judged against it.
     A good forecast has to know who is on the ball. Take a player facing a defender. A winger
who beats his man most of the time may well try to dribble past him. A centre-back who rarely
dribbles will usually pass. The same holds for the receivers. A high ball to the far post makes
sense when the striker there is strong in the air, and much less sense when he is not. So the right
choice depends on the players involved, and not only on where everybody stands.
     Most models of soccer decisions ignore this. They see the locations and speeds of the players,
but not who the players are. Two players in the same spot get the same forecast. In effect, the
models treat players as interchangeable.
     Other sports moved away from this assumption long ago. In basketball, models of possession
value have been player-specific for about ten years [8]. Each ball-carrier has his own tendencies
to pass, drive and shoot. In tennis, a model learns the style of each player from his shots [63]. In
cricket, Gürpınar-Morgan et al. [20] go a step further: they describe the batsman and the bowler
by measured rates from their recent deliveries, pulled towards the average for players with little
history, and the forecast of the shot improves.
     Soccer has not caught up. A few models add a learned identity for each player [30, 47]. Such
an identity is only an index. It says nothing about what the player is good at, and it can only be
learned from his games in the training data. This matters in practice: tracking data are costly and
cover far fewer matches than event data, which are cheaper and span many more leagues and
seasons. We take the other route. We measure the skills of each player on large event data and
use these measures in a model trained on a much smaller tracking dataset. A player who appears
in only a few tracked games, or in none, is still described.
     Knowing who the players are matters beyond forecasting, too. Some work searches for the
best strategy for a team and leaves the question of individual players for the future [45]. The
strategy found in this way advises several teams to play more short passes, whoever their players
are. Such advice is hard to use. A team without good passers gains little from being told to pass
more. We think the dependence goes the other way. Which option is best depends on who has to
carry it out. A model of what each player is able to do should therefore come before the search
for the best strategy, not after it.
     There is also a practical problem: the data. Tracking from broadcast video only sees the
players inside the camera frame. Filling in the others is a well-studied problem [11, 16, 38, 64].
It is mostly treated as filling a gap between two sightings: where the player disappeared and
where he appeared again. With both ends known, the task is well constrained, and even a cubic
spline through the two points is a strong baseline. A forecast does not have this luxury: at the
moment of the decision the second sighting lies in the future, and without it the location of an
unseen player quickly becomes uncertain. The estimated locations that providers ship for unseen
players may be made in the same two-sided way (Section 4.1).
     In this paper we forecast what the player on the ball decides to do, at every such decision
of the 2022 FIFA World Cup (Section 3 says exactly which actions count). We predict the type
of action, the intended receiver of a pass, the height and end point of a pass, and the end point
of a carry. The labels describe what the player intended, not what happened. We make three
contributions.


                                                 2

    1. Skills from event data, decisions from tracking. We measure the skill and style of each
       player on event data from his club seasons before the tournament, which exist for players of
       the main professional leagues. We then use these measures in a model trained on a much
       smaller set of tracked matches. The network has two stages, trained together. The first reads
       the scene: where the players are and how they move, without knowing who they are. The
       second is a set of prediction heads, one for each decision (the action, the receiver and so on).
       Each head combines the scene with the descriptors of the players involved, and reads only
       those that matter for its decision. Keeping identity out of the first stage stops the network
       from memorising individual players from a few dozen matches (Section 5.3).
    2. An expert look at the decisions. Data record what happened, not whether it was a good
       idea. A professional analyst went through 1 740 actions on the ball in regular time of the
       World Cup final and marked, for each, whether a better option was available. He agreed
       with the player in 95.2% of the actions. In 3.4% the type of action was right but he preferred
       another option, usually another receiver, and only in 1.4% did he prefer a different type of
       action. Most of his doubts concern one decision, the dribble: he endorsed 93.4% of passes
       but only 76.6% of dribbles. Where the analyst would have chosen another action, the model
       is also less sure of the player’s choice (Section 7.4).
    3. Honest null results. Several plausible features did not help: FIFA video-game ratings, recent
       physical load, the defensive record of the nearest opponent, the position label, and a gate
       that switches the descriptors by situation. The most interesting of them is a network that
       fills in the unseen players itself, as part of the decision model, and learns this filling from the
       decisions. The idea is attractive, but on our data it did not beat the simple last-seen location.
       We report all of them (Section 7.5).

2     Related Work

Valuing players against an average player. Much of sports analytics rates players this way. A
model learns from all players at once how much an action, such as a pass or a carry, changes a
team’s chances to score [18, 43]. A player’s rating is then how much his actions add beyond what
an average player would be expected to achieve. Models based on reinforcement learning work
in the same way: they learn the value of actions [31, 34] or the reward a team is chasing [44],
at the level of the team. For rating players this design is right: the model has to treat all players
the same way; otherwise, a difference in ratings could come from the model and not from the
players. A forecast of decisions answers a different question, what this particular player will do,
and there the same assumption gets in the way.
Player identity in models of decisions. When individual players do enter a model, they usually
enter as an identity learned from the same data. In ice hockey, Liu et al. [32] learn a representa-
tion of each player by predicting who is acting in a given situation. They also report that a plain
one-hot player identity made an expected-goals model worse: its AUC fell from 0.86 to 0.70. As
future work they propose to combine player representations with modelling player interactions,
and to learn representations of line-ups given full observations of the players on the ice. In soc-
cer, Romero et al. [47] study the impact of team and player information on predicting the type
of the next event. This information is an identifier of the team and of the player, each one-hot or
learned as an embedding, plus a four-class position label. Nothing describes what the player is
good at. The identifiers also belong to the player who made the last observed event, not to the
one who makes the next [47, eq. 1]: after a pass, the model knows the passer, while the next
event is usually made by the receiver. The model sees only the last one or three events and no
other players. They conclude that team and player embeddings do not substantially improve the
predictions. With only an identifier, and that of the previous player, this is hardly surprising. Lee
et al. [30] condition a GPT-style event model on the identities of the players on the pitch and use
them to swap one player for another, but they do not measure how much these identities con-


                                                     3

tribute. In basketball, Wang et al. [61] add a learned player embedding to every node of a graph
built from tracking data, and show the effect of the embedding on a single possession rather than
with an ablation. For match outcomes, Wang et al. [60] learn player embeddings from graphs
of past matches and swap star players into a team. In each of the three teams they try, at least
two of the four stars, forwards and a centre-back alike, change the forecast by exactly the same
amount [60, Table 4]. Generative models of play make the same choice. JointDiff [6] generates
the trajectories of all players together with the possession of the ball, and its follow-up [7] adds a
narration of the events. It generates ten-second scenes, among others from the same World Cup
tracking, and can edit the narration, for example change the receiver of a pass, to change the
play; the players in these scenes are slots ordered by tactical role, not individuals. A model of
who is on the pitch could serve such a simulator as the policy of the player on the ball.
    Separating a player’s contribution from his teammates’ is an old problem. Plus-minus in
hockey and basketball credits a player with the goals or points scored while he is on the ice or
the court, so a weak player who shares a line with stars looks strong. Adjusted plus-minus was
built to separate a player from his teammates and opponents by regression [35], and even then it
needs strong regularization, because the same players keep appearing together [52]. A learned
identity repeats this in a neural network: it is fitted to the outcomes a player took part in, so it
takes in his teammates and his team. Instead, we describe each player by how he usually plays.
    Earlier work by one of us adds per-player ratings in aerial and ground duels to a possession-
value model [48], but uses them only to value actions, not to forecast them. We are not aware of
work that measures, on soccer tracking data, how much information about the players improves
the forecast of their decisions. This is the question we take up.
Forecasting actions and receivers. Models of the next event in a match, such as the transformer
of Simpson et al. [53], work on event data, where each event is a single point and the other
players are not visible. They also forecast what happens next rather than what the player intends,
and fit the location of the next event by squared error [53]: when a passer has two good options,
such a forecast lands between them. Yeung et al. [65] avoid this by forecasting one of 20 pitch
zones with cross-entropy, which can give weight to both options. But cross-entropy treats these
areas as unrelated classes: a miss into the neighbouring area costs as much as a miss across the
pitch, and each area is too coarse for the end point of a pass.
    On tracking data, where pass destinations can be predicted from the full scene, they have
been learned as probability maps over the pitch [17]. Spearman et al. [54] estimate who will
receive a pass from the time each player needs to reach the ball and to control it. The velocity
of the ball is taken from the first 0.4 s of its flight, so the direction of the pass is already known;
the authors attribute part of the remaining error to player tendencies their model leaves out.
The intended receiver has been predicted from body orientation [1], from video of the players’
body movements together with their trajectories [23], and with graph attention over all players
[28]. For corner kicks, Wang et al. [62] predict which player touches the ball first and give every
node the player’s height and weight; otherwise the players are anonymous, and the effect of
these two attributes is not measured. In American football, Burke [4] predicts which receiver
the quarterback will target. In an experimental variant he keeps the lower layers, trained on all
quarterbacks, and retrains the upper, decision layers on the passes of a single quarterback; for
Drew Brees the accuracy rises to 64%. This split, shared physics and individual decisions, is close
in spirit to ours. His decision layers, however, have to be refitted on each passer’s own passes,
which only a starting quarterback has enough of, and the size and strength of the receivers are,
in his words, not fully accounted for. Robberechts et al. [46] rate a pass by how much more
value it promises than the most likely pass in the same situation, and call this creativity. In
effect, this measures how effective a decision is compared with what a typical player would do.
Whether the typical pass is also the right one for this particular passer is left open, and a pass
that only a few players can execute may look atypical simply because most players avoid it; the
authors themselves name player-specific models as future work. Ide et al. [24] value the actions


                                                  4

of all 22 players as a multi-agent game; each player is a slot in the possession rather than a
persistent identity, and the authors also name player-specific ability as future work. Apart from
Burke’s single-quarterback variant, the height and weight in TacticAI and the height of the tallest
attacker, which Ide et al. [24] use to value long balls, none of these models knows who the passer
or the possible receivers are, beyond where they stand and how they move.
Expert judgement of decisions. Experts have rated soccer actions before, but for other purposes.
Chawla et al. [9] had two observers rate the quality of 2 932 passes from four Premier League
matches on a six-point scale and trained classifiers to reproduce the rating from tracking data.
Each pass was rated on its own, not against the options the passer had. Dick et al. [13] had four
coaches rate how available each player was in 60 situations and compared the ratings with their
model of availability. Overmeer et al. [39] asked a panel of experts, including members of the
Dutch football association, which of two modified game states gives the more valuable pass, and
used 50 such pairs to test value models. We ask a different question: for every action on the ball
in a match, was a better option available? And we use the answers to check a model trained only
on what the players did, not to train one.
Filling in missing players. Tracking data often misses some players, and several methods re-
construct their paths. The Graph Imputer samples the paths of off-screen players from what
happened before and after the gap [38]. MIDAS predicts locations, velocities and accelerations,
accumulates the predicted velocities forward and backward in time, and combines these esti-
mates in a learned ensemble [11]. TranSPORTmer treats the pattern of missing values as part of
the task [5], and Everett et al. [16] infer the locations of all players from event data alone, where
about 95% of the locations are missing. These methods look at both sides of a gap. This is fine
when the aim is to describe a match that has already been played, for example to count how far
and how fast each player ran. It is not fine at the moment of a decision, because the later frames
already show what the player did. Choi [12] fills in off-screen players from the current frame
only, for real-time measures of space such as pitch control; the aim there is to measure space, not
to forecast decisions. Section 4.1 shows that the off-camera estimates of a commercial tracking
product appear to make the same choice. Our replacement follows a simple idea from work on
missing data: a crude fill-in works well when it still tells the model what is missing [2, 41]. We
keep the last location where a player was seen, together with how long ago that was.

3   Problem Formulation

We predict intentions at control actions: moments at which a single player is unambiguously in
possession of the ball and the action taken is selected rather than imposed. These are passes,
shots, dribbles, carries and set pieces, together with clearances played from control. Events
without this control, such as aerial duels, tackles, blocks, saves and deflections, are excluded. In
them the player has no control of the ball and little choice: the aim may be just to reach the ball
first, and where it goes depends more on the opponent and on chance. A possession is a sequence
of control actions by one team: it ends only when the other team makes a control action, so a
loose ball, a duel or a deflection does not end it.
     Each decision point is labelled with one of four intentions: pass, carry, shot and clearance.
The main split is simple: a pass gives the ball to someone else, a carry keeps it. Controlling the
ball, carrying it and dribbling all keep it, so they form one carry class. Even controlling the ball
is a choice: the player could have passed first time instead. Likewise he could carry on with his
first touch or control it first and then carry. A dribble is a carry that met a defender; whether
that happens depends on the defence. A failed action keeps the label of what the player tried to
do: a pass that is intercepted is still a pass. Dropping failed actions, or labelling them by what
happened, would bias the data: simple passes usually arrive, while risky ones often fail, so a
model trained only on what succeeded would see too few of the difficult options and learn that
players rarely try them. It would also put the outcome into the label.

                                                 5

   The forecast is a structured distribution (Figure 1):
 • the intention A over the four classes (pass, carry, shot, clearance);
 • for a pass:
   – the intended receiver R among the teammates;
   – given the receiver, the height H ∈ {0, 1}, high or not;
   – given the receiver, the pass end point E p ∈ R2 ;
 • for a carry, the end point Ec ∈ R2 , the ball location at the next touch.


                                                        Intention



                        CARRY              CLEARANCE                 PASS                  SHOT



                       End point                                    Receiver




                                                           Height              End point



Figure 1: What the model predicts at a decision point. The intention is one of four actions. A carry has an
end point. A pass has a receiver, and its height and end point are predicted given that receiver. A shot and
a clearance have no further targets. Each arrow is a conditional distribution.

    The pass end point is where the intended receiver would take the ball: his location at the
decision, moved on by his velocity over the flight time of the ball, plus a learned correction for
passes played ahead of him, such as through balls. The flight time is the distance divided by a
fixed average horizontal speed of the ball for the height of the pass (18 m/s along the ground,
17 m/s low, 14 m/s high, which spends part of its speed on going up), at most 1.5 s.
    The correction is a gradient-boosted regression (LightGBM [27], Huber loss), one model for
each of the two coordinates. It reads the geometry of the pass and of the receiver’s run, the height
of the pass and whether it is a header. It is fitted on the passes that reached the receiver directly:
the next touch of the ball is his and comes within three seconds. The time limit removes balls
that bounced or rolled on before he reached them, and with them most of the very long passes.
We accept this: on a long ball the receiver watches the flight and adjusts his run, so the reception
shows where the ball came down rather than where it was aimed. The correction is trained out
of fold by match, so every pass, the failed ones included, gets it from a model that never saw
its match. On these 43 156 passes it brings the target closer to where the receiver took the ball:
from 5.3 m to 4.8 m on average, and from 3.9 m to 3.5 m in the median. To reproduce the target,
follow the step-by-step description in the repository.1
    This target is an approximation: the data say whom a pass was meant for, not the exact spot.
The height and the correction are used only to build it; the model never sees them as input. The
end point is almost entirely determined by the receiver, which is why we model it conditionally
on him (Section 5.2).
    The carry end point is where the ball is at the next touch. We split a run with the ball into
separate decisions, since the player can change his mind after each touch: a carry, a dribble past
a defender and the carry after it are three decisions, each with its own end point.
    Two kinds of failed carries need care. The first is a failed dribble: a defender takes the ball.
The point of the tackle is not where the player meant to go: he wanted to get past the defender
and further on. With this point as the target, the model would learn that dribblers aim to stop in
  1
      https://github.com/andreyshelopugin/WhoIsOnThePitch/tree/main/preprocessing/network_inputs




                                                             6

front of a defender; without these carries it would miss exactly the risky ones, the bias described
above. What we do know is that he wanted to go at least that far. Such an observation is called
censored [26]. So for these carries, 151 in all, a forecast that ends before the point of the tackle
is penalised, and a longer one is not (Section 5.2). This does not push the model towards endless
carries: on the completed ones, the vast majority, the end point is known, and there a forecast
too long is penalised as much as one too short.
    The second is a plain loss of the ball, for example a heavy touch that runs out of play. Here
the data do not say where the player meant to go. A pass has an annotated receiver even when it
fails, a carry has no annotated aim. For these carries, 6% of all, the choice to carry still trains the
intention, but the end point is left out. The missing end points could be sampled from the model
itself, which we leave for future work.
    We model what the player intended. The data annotates, for every pass, the teammate it was
directed at, independently of whether he received it, so completed and intercepted passes toward
the same teammate carry the same label. For carries the end point comes from the trajectory.
Shots and clearances have no target beyond the action itself. One could also forecast where a
shot is aimed or where a clearance is sent, but little of the decision lies there: a shot aims at the
goal, and the point of a clearance is to get the ball away, anywhere. Together with the receiver,
height and end point of a pass and the end point of a carry, the four actions describe the decision
on the ball almost completely. A pass is high (H = 1) if, by the StatsBomb label, the ball rises
above shoulder level; a pass along the ground or a low one is not (H = 0). The height is binary
for a similar reason: an intended pass either runs along the ground or is lifted over the players.
We do not forecast the speed of a pass, which would separate, for example, a driven cut-back
from a soft lay-off. Such finer targets need more data than our 35 or so training matches per fold.

4       Data

We use two independent annotations of all 64 matches of the 2022 FIFA World Cup, without extra
time.2 PFF FC broadcast tracking and events [42] tell where every player is, at 29.97 Hz; each
location is repeated in two consecutive frames, so the effective rate is about 15 Hz. StatsBomb’s
open event data [56] tell who did what and how: the type of every action, the height of every pass
and its recipient, the body part, duels and pressures. With each event StatsBomb also gives a 360
freeze frame: the locations of the players in view (without velocities) and the area the camera
shows. The players in it are anonymous, except the player on the ball and the goalkeepers; the
separate freeze frame of a shot names every player.
    The two providers disagree on the action itself at about one decision in ten, and in places
PFF names a different player on the ball. StatsBomb events are, as far as we know, collected
by annotators watching the video, and we trust them more on what happened. So we take the
decisions, their labels and the player on the ball from StatsBomb, the locations from PFF, and use
each source to check the other.
    StatsBomb events are processed with our own preprocessor; it fixes a number of small errors
in the raw data, and the details are in the code repository. Two of its steps matter most here. First,
a receipt followed by the player’s next action within 0.5 s is merged with that action: StatsBomb
records a first-time pass or shot as a receipt and an action, but for us it is one touch and one
decision. Second, the event types say plainly whether the player had the ball under control. A
recovery pass, for example, is a decision: the player recovered the ball and passed it. A duel
recovery pass is not: the ball simply bounced off a challenge. This lets us keep only the decisions
made with the ball under control, and it relabels some PFF actions: a ball PFF records as a
pass can be a clearance or no decision at all. From these events we build the decision points
of Section 3. Penalties and failed throw-ins are left out, because they are not a choice between
options. So is the ball put out of play for an injured player, which only looks like a clearance.
    2
        Data:




                                                  7

Table 1: Size of the data after the exclusions. A pass can have an end point but no known receiver, and a
carry whose end is unknown keeps its label.

                                                                                    Cross-validation    Test
 Matches                                                                                         44       10
 Decision points                                                                             69 927    16 419
   passes                                                                                    37 348     8 738
   carries                                                                                   30 162     7 118
   clearances                                                                                  1 587     362
   shots                                                                                        830      201
 Decision points at set pieces                                                                 1 848     408
   throw-ins                                                                                    905      199
   free kicks                                                                                   618      131
   corners                                                                                      182       49
   goal kicks                                                                                   119       28
   kick-offs                                                                                     24        1
 Passes with a receiver                                                                      35 284     8 258
 Passes with an end point                                                                    36 965     8 636
 Carries with an end point                                                                   28 362     6 700



    PFF sometimes swaps the tracks of two or three teammates for minutes, so the track of the
player on the ball is someone else’s. We undo part of these swaps with StatsBomb: at each
decision the track nearest to the StatsBomb point of the action votes for the actor, and at shots,
whose freeze frame names every player, each player votes for his own track. Where PFF lost the
actor, we place him at his point in the 360 frame. Some swaps off the ball surely remain. PFF also
keeps players who are sent off or injured, so we take the players on the pitch from StatsBomb.
    From StatsBomb we take the action, the set-piece type, the intended receiver (from PFF where
StatsBomb names none; about 5.5% of the passes have no known receiver in either), the height
of the pass, the end point of a carry, and, as inputs, the height of the incoming pass, whether it
was a header, and where the ball was at the previous event. All attacks are turned the same way.
    In ten matches the PFF tracking is broken beyond repair: it disagrees with PFF’s own event
locations for most players off camera, and locations jump implausibly. We exclude these matches.
The remaining 54 are split by whole matches: 44 for training and evaluation by cross-validation,
and ten for test. The split was drawn once, before any experiment, as the most balanced among
many random splits in the share of each intention and in the strength of the teams. Decision
points without video, with a blind frame or with a broken frame are dropped, about one in ten,
evenly across the parts. We do not reweight the rest: a model in use also sees only what the
camera shows. Table 1 gives the sizes. All choices of the model were made by cross-validation on
the 44 matches (Section 6); the ten test matches were opened once, for the fixed model.
Leakage control. Every input at a decision is built only from frames at or before it. The model
sees the tracking only up to the last frame 0.2 s before the StatsBomb time of the action: an
annotator often marks the action a little after the kick, when the ball already moves and the
receiver has started his run, and a player reacts to a pass only after about 0.2 s. The tracking
is cleaned only backwards in time: implausible jumps are marked unseen, and short gaps are
bridged only when they close before the decision. The providers’ pressure annotations are not
used: an annotator sets them already knowing how the action ended. In an early model they
were suspiciously strong features for that reason alone. Velocities are backward differences, and
the provider’s smoothed coordinates are not used, because the smoothing is bidirectional. The
code of every preprocessing step is available online.3
  3
      https://github.com/andreyshelopugin/WhoIsOnThePitch/tree/main/preprocessing


                                                             8

4.1    Off-Camera Estimates

The broadcast camera follows the ball, so only 62.4% of the players are in frame at the moment
of a decision. For the others the provider ships estimated locations. These estimates look into the
future. A player who comes back into view 0.2 s later is already placed within about 0.3 m of the
point where he reappears (Table 2). An estimate built from the past alone could not know this.

Table 2: How far the provider’s estimate of an unseen player lies from where he reappears and from where
he was last seen. Players who at the moment of a decision had been off camera for at least 10 s, grouped
by how soon they came back into view; median distances.

         Back in view after        Players   Off camera for, s   To reappearance, m   To last sighting, m
            under 0.2 s              3 386               22.3                  0.31                 17.3
               0.2 to 1 s           17 889               22.9                  1.57                 17.4
                1 to 5 s            67 847               23.4                  4.22                 17.2
               5 to 30 s           128 939               27.4                  9.92                 15.7
               over 30 s           113 667               51.8                 14.52                 15.1


    We therefore never use these estimates as input. Each unseen player stands at his last ob-
served location, with a note of how long ago that was (Section 5.1). A reference model that does
read the estimates (Leaked PFF estimates) measures what the leak is worth.

5     Method

The network (Figure 2) reads the last two seconds of tracking and the context of the moment,
builds from them a state for each player and a vector for the whole scene, and from these five
heads forecast the action, the receiver, the height of the pass and the end points of the pass and
of the carry.

5.1    Scene Encoder

Input. The input is the last two seconds before the decision. Of their 60 frames we take every
second one, 30 in all, since half of the provider’s frames repeat the previous one. It covers all
22 players. For each player and frame the input has the same five parts: a location, the location
relative to the actor, a velocity, a flag that says whether he is seen, and the time since he was last
seen. Their values differ for seen and unseen players:
  • Seen: his tracked location, and his velocity from this frame and the one before. The time
    since he was last seen is zero.
  • Not seen now, but seen earlier in the half , in one of two ways:
    – lost during the two seconds of the input: he keeps moving at his last velocity for at most one
       second, then stands still. The time since he was last seen grows with each frame;
    – lost before them: he stands where the camera last saw him, however long ago, and his
       velocity at that moment is kept as an input. The time since he was last seen is capped at
       ten seconds: beyond that the model only knows that the location is old.
  • Never seen in the half : location and velocity are zero, and the time since he was last seen is
    set to ten seconds.




                                                   9

                                                                                                  Player descriptors

                                                                                   Intention
                                                                                                   Playing style

                                                                                Carry end point

 Moment context                                              Scene vector s
                                                                                   Receiver        EPV metrics



                                                                                    Height
Tracking, last 2 s   Player encoder     Interaction     hj
                                                                Attention
                                                                                                       Aerial
   22 players        (GRU, shared)    (transformer)            of the actor
                                                                                Pass end point



                                                      states of the teammates


Figure 2: The encoder (left) sees locations and movement only; it does not know who the players are.
The descriptors are added inside the heads, and each head gets its own set of them (Table 3). The receiver
head scores every teammate by his own state. The height and pass end-point heads are computed for the
chosen receiver: they read the state of the teammate the pass is for, so they depend on the receiver, as in
Figure 1; we draw them side by side to keep the figure simple.


Players. Each frame of a player’s track first goes through one linear layer with a GELU activa-
tion [21], which turns its inputs into a vector of width 128, and then the sequence of these vectors
goes through a two-layer GRU [10], a lighter variant of the LSTM [22]. The GRU is the same
for every player. Its last state is projected and passed through two transformer layers over the
players [58]: by self-attention every player’s vector takes in those of the others, four attention
heads of width 128, so that it carries the scene around him. This is a graph attention network
[59] on the complete graph of the players: each player attends to all the others, and the network
learns whom to look at. The result is the player state h j . The order in which the players are
given does not matter. Every player goes through the same encoder, the actor gathers the others
by attention, which is a weighted sum, and the receiver head compares teammates by a softmax.
The network knows a player only by his track and three flags: his team, whether he is the actor
and whether he is the goalkeeper.
Scene. The actor then looks at all players through attention. The weights depend on the player
states and on where each player is relative to the actor, whether he is seen, and which team he
is on. The result is joined with the actor’s own state and with the context of the moment: open
play or a set piece; the time since the previous action, where it was, and whether it was by the
same team and the same player; how the incoming pass arrived (along the ground, low, high, or
as a header); and the difference in the number of players on the pitch. The score and the minute
are not read. One more layer gives the scene vector s. All hidden layers have width 128.

5.2    Prediction Heads

Each head answers one question about the decision.
Intention. Which of the four actions the player takes, by a softmax. It also reads how long the
current possession has lasted and how it began.
Receiver. The scene vector becomes a query, q = Wq s. Each teammate j gets a key, k j = Wk h j +
Wr g(ρ j ), built from two parts: his state h j , which sums up how he and the players around him
moved over the last two seconds, and ρ j , his location relative to the actor at the decision and
whether   phe is seen, which first goes through a small layer g with a GELU activation. His score is
〈q, k j 〉/ d , with d = 128 the width of the vectors, and a softmax over the teammates turns the
scores into probabilities.
Height. A binary head that reads the scene vector and the key k j of the intended receiver.


                                                                      10

Pass end point. The end point depends on who the pass is for, so the head gives one bivariate
Gaussian per teammate, centred relative to where he stands, with scales of at least 1 m. A player
aims a pass into an area rather than at an exact spot, and the spread of the Gaussian stands for
that area. The head reads the scene vector and the key k j . For a pass with end point E p and
intended receiver R the loss is
                            (                      
                              − log N E p ; µR , ΣR ,                  R known,
                   Lpass =                                                                   (1)
                              − log j p(R = j | s) N E p ; µ j , Σ j , R unknown.
                                    ∑︁


When the receiver is unknown, the loss is that of a mixture density network [3]: the end point
only has to be explained by some teammate, weighted by the probability that the pass is for him,
p(R = j | s), taken from the receiver head. At test time the error is measured at the centre for the
most likely receiver.
    The pass end point head reads the scene vector and the keys, but its loss does not flow back
into them. In an early version it did, and the receiver and the intention trained clearly worse;
once we stopped it, along with other fixes, they recovered. We think the reason is our own target:
we had to construct the end point, the construction is crude (Section 3), and the data behind it
are noisy. This noise disturbed the shared layers and the receiver keys.
Carry end point. Our carry class also holds every reception after which the player keeps the ball
(Section 3). So most carries are just a first touch: the player takes the ball and turns, steps aside
or shields it, and the ball stops a metre or so from him, in any direction; if he simply stops it,
the carry has zero length. The rest are real runs with the ball, and a long run almost always
goes forward. We first forecast the end of a carry with one Gaussian in metres, as for a pass,
and it shrank the long carries towards the short ones. In simple terms, a Gaussian is an ellipse,
symmetric about its centre: stretched forward, it stretches backward just as far. The carries need
an egg shape instead: the blunt end at the player’s feet for the first touches, the pointed end
reaching ahead of him for the runs. So the head describes a carry by how far and in which
direction it goes. It reads s and gives a polar distribution: the length L is log-normal, and the
direction θ follows a von Mises distribution [36] whose concentration grows with the length. In
the plane of the end point the density is

                                                p(log L) p(θ | L)
                                     p(Ec ) =                     ,                              (2)
                                                       L2
so its log-likelihood is comparable with that of a Gaussian. A carry of zero length has no direction,
and only its length enters the loss. A failed dribble is censored (Section 3): its length enters as
log P(L ≥ l). The point forecast is the median length along the mean direction.
Weighted loss. The loss is a weighted sum of the intention cross-entropy and, where the label
exists, the receiver and height cross-entropies and the two end-point negative log-likelihoods.
The intention, the receiver and the pass end point have weight 1, the height and the carry end
point 0.5: the two main decisions count fully, and the pass end point reaches only its own head.
A head without a label at a decision simply adds nothing there, so every decision still trains the
intention.

5.3   Late Fusion of Player Descriptors

Our first version gave the descriptors of every player to the player encoder (early fusion). It
was worse on every head than the same network without descriptors: with a few dozen training
matches, the encoder learned to recognise individual players instead of what their descriptors
mean. So the encoder and the scene vector stay free of identity, and the descriptors enter only
inside the heads.



                                                   11

    Each head m has two small weight matrices. Um maps the descriptors of the player on the
ball and adds the result to the scene vector. Vm maps the descriptors of teammate j and adds the
result to his key k j :
                                             (m)               (m)                (m)
                            s(m) = s + Um dactor ,            kj     = k j + Vm d j     .        (3)
                                                   (m)
The head then works as before on s(m) and k j . In words, the scene says what is happening, and
the descriptors shift it by who is involved. The intention and the carry end point concern only
the player on the ball, so they use only Um . The receiver and the height depend also on who the
teammate is, so they use both. The pass end point uses only Um : we build its target from where
the receiver is and how he moves, not from who he is. Each head reads only the descriptors that
matter for its decision (Table 3). Um and Vm start at zero, so training starts from the network
without descriptors, and everything is trained together from scratch.
    The scheme extends naturally to the opponents: a third matrix would map the descriptors
of a defender and add them in the same way. We tried this for the nearest opponent, and his
defensive descriptors did not help (Section 7.5), so the final model has only Um and Vm .

5.4   Player Descriptors

The descriptors capture a player as he was before the World Cup. Every one of them is computed
from data recorded before the tournament began on 20 November 2022, so nothing from the
matches we forecast enters them. National teams play too few matches for this, so the descriptors
are built from the players’ club football. The one exception is height, which comes from the
player’s profile rather than from his matches. They fall into three groups, eight descriptors in all.
We started from a wider set of descriptors, among them the ratings of the FIFA video game, and
dropped those that did not help (Section 7.5); below we name what the final model reads.
   The final set is small, but we did not plan it that way. We added descriptors one by one and
kept a descriptor only if cross-validation showed a gain; most did not pass. In hindsight this is
not surprising. With a few dozen matches, a long vector of descriptors becomes a fingerprint of
each player, and the network can memorise the players instead of learning what the descriptors
mean.
Playing style. Here what matters is how often a player does something, not how well: we count
the dribbles he attempts, not those that succeed, since the forecast is about what he will try. We
first computed over forty such rates, from passes and shots to tackles and fouls. The model reads
three: dribbles per 60 minutes with the ball in play (all rates below are counted the same way),
the share of possessions he carries rather than passes, and the turnovers per pass.
Aerial ability. An aerial duel rating (ADR), an improved version of our Glicko-2 rating of duels
[19, 49]. Each aerial duel is treated as a game between the players who contest it. A won duel
raises the rating, and a win against a strong opponent raises it more. A new player starts from a
rating set by his position and height, so a player with few duels is rated mostly by these. Next to
the rating we keep the player’s height and his rate of offensive aerial duels per 60 minutes: how
often his team plays the ball to him in the air. Both tell the model how much the rating is worth:
a rating built on few duels says little.
EPV metrics. How much a player’s actions improve his team’s chances, measured with our ex-
pected possession value (EPV) model [48]. For each pass and each carry we take the change in
EPV it brings. It can be negative even when the pass is accurate, for example a safe but ineffective
pass when a better option was open. When the ball is lost, a penalty is added. The sum is the
reward of the action, and it is turned into a rate like the style rates. We tried several versions:
the total reward over all actions, and the reward of accurate passes kept apart from the losses.
The two that helped, and that the model reads, are the rewards of his passes and of his carries.
In hindsight this is natural: two simple numbers that say how much a player gains with the ball
when he passes it and when he carries it.

                                                         12

Shrinkage of the rates. A rate measured over few minutes is mostly noise: a squad player with
two good matches would look like a star. So each rate is shrunk by empirical Bayes [15], from
the last club season that ended before the World Cup. A player’s rate is pulled towards a prior
mean: the mean of his position group in his league. There are six position groups: goalkeepers;
centre-backs; full-backs and wing-backs; central and defensive midfielders; attacking midfielders
and wingers; forwards. The prior also depends on how much he played, since a player who
hardly plays is not an average player: at 100–300 minutes the pass and carry rewards of such
players are about 10% of the league mean. The less he played, the stronger the pull. The strength
of the pull is set per metric and position group, from how well random halves of each player’s
season agree. We keep every player, with no threshold on minutes played: a player with a short
season is described mostly by the prior, a regular mostly by his own record.
    The carry share is a share of his possessions, not a rate per minute. It is measured against his
own league, in the same areas of the pitch, and pulled towards the average player when he has
few possessions. Descriptors are standardised over the 677 players of the tournament. A missing
descriptor is filled with a value typical of the player’s position: the median for a style rate, a value
a little below the middle for a measure of quality. A goalkeeper flag for every player enters the
scene encoder.

5.5    Which Head Reads Which Descriptor

Table 3 shows the routes. They follow the decision each head makes, and we checked them
only in part. Each block of descriptors was removed as a whole (Table 7), the EPV metrics were
tried in the intention head and did not help there, and the style of the teammates was dropped
(Section 7.5). The route of each single descriptor within a block was not tested separately. The
style of the player on the ball goes where his own choice is made: dribbles and the carry share to
the intention and the carry end point, the turnovers per pass to the intention and the three pass
heads. The aerial descriptors go only to the receiver and height heads. The pass reward goes to
the passer and to the teammates in the receiver head; the carry reward to the teammates and to
the carry of the player on the ball.

Table 3: Which player descriptors each prediction reads: those of the player on the ball, and those of each
teammate who could receive the pass. Descriptors tested and removed are listed in Section 7.5.

                                            Player on the ball                              Teammate
Descriptor                Action     Receiver     Height    Pass end    Carry end   Receiver      Height
Dribbles                    •                                               •
Carry share                 •                                               •
Turnovers per pass          •           •           •            •
Aerial duel rating                                                                      •              •
Height                                                                                  •              •
Offensive aerial duels                                                                  •              •
Pass reward                             •           •            •                      •
Carry reward                                                                •           •


6     Evaluation Protocol

We compare four inputs. The network and the training are the same for all four:
 • Visible only: unseen players are masked out;
 • Last seen: an unseen player stands where he was last seen;
 • Leaked PFF estimates: an unseen player takes the provider’s estimate, a reference only;
 • Last seen with player descriptors: the Last seen input plus the player descriptors.


                                                    13

     We train with AdamW [29, 33], learning rate 10−3 , weight decay 10−4 , batches of 256, for
a fixed 15 epochs, and average the weights of the last three (stochastic weight averaging [25]).
There is no early stopping. The descriptor maps use dropout [55] of 0.1.
     All choices (the descriptors, their routes, the loss weights, the learning rate and the weight
decay) were made by five-fold cross-validation over the 44 training and evaluation matches, split
by whole matches. Each variant is run with two or three seeds, and the loss of each decision is av-
eraged over the seeds. To compare two variants we resample the matches (paired bootstrap [14],
5 000 draws) and give a 95% interval for the difference, and count in how many matches the first
variant is better. We report the same comparison on two slices: decisions whose players the fold’s
model saw in training, and those where the player on the ball never had the ball in its training
matches (17.6% of the decisions).
     Training is not deterministic, even with a fixed seed, so the size of the effect varies a little
from run to run. For the main comparison, the descriptors against none, we therefore average
ten runs: three on the first build of the data and seven on a rebuild from scratch. The intention
and the receiver improve in every one of them.
     The ten test matches were opened once, for the fixed model. We do not retrain on all 44
matches: the five fold models of each seed are applied to the test matches and their forecasts
averaged.
     The two main scores are the intention log-loss over the four classes and the receiver log-loss
over the teammates. We also report the height log-loss, the negative log-likelihood of the pass
end point, and the error of the carry end point in metres. Lower is better for all of them. We
also give the accuracy and the macro-F1 of the intention, and the share of passes where the most
likely receiver is the actual one (top-1).
     We compare the networks with simple baselines trained on the same folds (Table 5). For the
intention these are the class frequencies and a logistic regression on the location of the player, the
distances to the three nearest opponents in view, and what happened just before (the previous
action, its team and player, the restart, the incoming ball). For the receiver they are the nearest
teammate and a conditional logit [37]: a linear score for every teammate and a softmax over the
teammates of the same pass. The score takes the distance to the teammate, how far forward he
is, the distance from him to the nearest opponent, and whether he is in view.

7     Results

7.1     Main Results: Last Seen, Leaked Estimates and Descriptors

The three inputs differ only in where the unseen players stand (Tables 4 and 6). For the receiver,
Visible only is the worst and Leaked PFF estimates the best, but the leaked estimates look into the
future. Last seen does not: it beats Visible only in 43 of the 44 matches and closes about two fifths
of the gap between the two. The rest of the gap is what knowing the future is worth. The same
order holds for the height and the pass end point. For the intention the inputs differ far less: the
choice of action seems to depend mostly on the players near the ball, who are almost always in
view.
Table 4: Cross-validation losses, two training seeds, on the same decisions for every input. Lower is better
in every column. Pass end is a negative log-likelihood, so it can be below zero; carry end is the error in
metres. Leaked PFF estimates reads the provider’s estimates, which look into the future.

    Input                                        Intention   Receiver   Height   Pass end    Carry end, m
    Visible only                                  0.3155      1.2085    0.2048    −0.857         4.677
    Last seen                                     0.3127      1.1469    0.1972     −0.957        4.676
    Last seen with player descriptors             0.3092      1.1353    0.1956    −0.947         4.665
    Leaked PFF estimates                          0.3111      1.0650    0.1825    −1.356         4.635



                                                    14

    Adding the player descriptors to Last seen improves both main heads (Tables 4 and 6). Over
ten training runs, the intention gets better in 36 of the 44 matches and the receiver in 32, and
both intervals exclude zero. Both improve even for players the model never saw in training,
again with intervals that exclude zero. The pass height and the carry end point improve too, with
intervals that exclude zero. The pass end point gets slightly worse, the one cost of the descriptors,
and it is also the head that varies most from run to run (Section 8).
    The ten test matches agree. With the descriptors the intention is better in all ten matches and
the receiver in seven, and both intervals exclude zero. The height and the carry end point move
the right way within noise, and the pass end point is slightly worse. Few test decisions have a
player the models never saw, too few for their own interval, but there the receiver gains about as
much as in cross-validation.
Table 5: The networks against simple baselines, in cross-validation. The networks are the mean of ten
training runs. Logistic regression and conditional logit are linear models on a few simple features (Sec-
tion 6). Nearest teammate gives no probabilities, so it has no log-loss.

 Intention                   Log-loss   Accuracy     Macro-F1      Receiver                    Log-loss     Top-1
 Class frequencies             0.840     52.5%            0.17     Uniform                      2.302      10.0%
 Logistic regression           0.431     81.9%            0.68     Nearest teammate               –        27.2%
                                                                   Conditional logit            1.825      37.7%
 Last seen                     0.315     86.3%            0.770    Last seen                    1.145      60.6%
 Last seen with player         0.311     86.6%            0.774    Last seen with player        1.135      60.9%
 descriptors                                                       descriptors


    Both networks are far ahead of the simple baselines (Table 5), and most of what they know
comes from the scene. The descriptors add a little to both the accuracy and the top-1, and both
intervals exclude zero.
Table 6: Paired differences on the 44 cross-validation matches, 95% bootstrap intervals by match. The first
pair is the mean of ten training runs (three in one build of the data and seven in a rebuild from scratch,
Section 6); the other pairs, of two seeds. Negative is better for the first variant.

 Pair                                            Head              Difference [95% interval]     Matches better
 Last seen with player descriptors               intention        −0.0033 [−0.0043, −0.0022]            36/44
 − Last seen                                     receiver         −0.0097 [−0.0141, −0.0055]            32/44
                                                 height           −0.0028 [−0.0042, −0.0014]            31/44
                                                 pass end         +0.0045 [+0.0004, +0.0088]            13/44
                                                 carry end, m      −0.010 [−0.016, −0.004]              31/44
 Last seen − Visible only                        intention        −0.0028 [−0.0045, −0.0012]            29/44
                                                 receiver         −0.0616 [−0.0697, −0.0535]            43/44
                                                 height           −0.0077 [−0.0104, −0.0050]            34/44
                                                 pass end          −0.099 [−0.118, −0.079]              41/44
 Leaked PFF estimates − Last seen                intention        −0.0016 [−0.0032, −0.0000]            31/44
                                                 receiver         −0.0819 [−0.0931, −0.0709]            44/44
                                                 height           −0.0147 [−0.0180, −0.0111]            42/44
                                                 pass end          −0.399 [−0.450, −0.347]              43/44


7.2     Which Descriptors Help

To see what each block of descriptors adds, we retrained the model without each block of de-
scriptors (Table 7), with three seeds and the same five folds. Each block helps where it is routed.


                                                        15

Without the style of the player on the ball, the intention and the pass end point get worse. With-
out the aerial descriptors, the receiver, the height and, slightly, the intention get worse; the pass
end point improves a little, the one cost we see. The pass end point is the least stable head over-
all, here and across seeds; we return to why in Section 8. Without the EPV metrics, the receiver
gets worse, and the gain is largest for players the model has not seen: on their decisions both the
receiver and the pass end point get clearly worse.

Table 7: Retraining without one block of descriptors: change in cross-validated log-loss, without the block
minus the final model, mean of three seeds (positive: the block helps), 95% bootstrap intervals by match.
Bold: the interval excludes zero.

 Without                                        Intention                       Receiver                   Height              Pass end NLL
 Playing style                                   +0.0031                          +0.0008                 −0.0009                    +0.0151
                                            [+0.0019, +0.0044]              [−0.0018, +0.0036]      [−0.0023, +0.0004]        [+0.0083, +0.0225]
 Aerial                                          +0.0015                          +0.0084                 +0.0026                    −0.0062
                                            [+0.0003, +0.0026]              [+0.0043, +0.0124]       [+0.0010, +0.0044]      [−0.0121, −0.0005]
 EPV metrics                                     +0.0006                          +0.0035                 −0.0007                    +0.0017
                                           [−0.0005, +0.0018]               [+0.0001, +0.0069]      [−0.0019, +0.0005]       [−0.0050, +0.0092]



7.3     Permutation Test: What the Players Add




                           Olivier Giroud                                                                Kylian Mbappé
                     France · CF · 36 years · 192 cm                                               France · LW · 23 years · 178 cm


      PLAYING STYLE                                    value   percentile           PLAYING STYLE                                    value   percentile

      Dribbles per 60 min                              0.93         25th            Dribbles per 60 min                              8.48         98th

      Turnovers per pass                               0.25         98th            Turnovers per pass                               0.14        53rd


      AERIAL                                                                        AERIAL
      Aerial duel rating                               1672        93rd             Aerial duel rating                               1521        44th

      Attacking aerial duels per 60 min                6.11         98th            Attacking aerial duels per 60 min                0.42         17th


      EPV METRICS                                                                   EPV METRICS
      Pass reward                                −0.053              0th            Pass reward                                −0.006            22nd

      Carry reward                                0.024            63rd             Carry reward                                 0.106           100th




Figure 3: Pre-tournament descriptors of two French forwards. All values after empirical-Bayes shrinkage,
except the aerial duel rating; rates are per 60 minutes of effective playing time, with the ball in play. Bars
and percentiles: rank among the 677 players of the 2022 World Cup; the tick marks the median.4

Take two well-known forwards of the same team (Figure 3). Olivier Giroud is a target man. He
plays with his back to goal, holds the ball up and lays it off to his teammates, and is among the
best in the air. He stays inside the penalty box, where he meets crosses and cut-backs, and he
rarely drifts wide or runs in behind the defence. Kylian Mbappé is a different type, a player of
speed and space. He often drifts to the left flank, takes the ball and runs with it, and he is at his
  4
      Photos via Wikimedia Commons: Biser Todorov, CC BY-SA 2.0 (Giroud); Bryan Berlin / WikiPortraits, CC BY-SA 4.0 (Mbappé).



                                                                             16

best next to a forward like Giroud, who keeps the ball and plays it into his runs. This is how the
football analyst among the authors describes them, and it is what their profiles show in numbers.
Giroud is in the top few percent of the tournament for attacking aerial duels and high in the
aerial duel rating, while he rarely dribbles, adds little by his carries and the least of all players by
his passes. Mbappé is the opposite: average or below in the air, but near the top for dribbles, and
first in the whole tournament by his carry reward. The pre-tournament data alone tell the two
types apart.
     The question is whether the model sees it too. We swap the descriptors of the two players
and leave everything else as it was. The final model, with three seeds, is applied to the ten test
matches, once with the true descriptors and once with the two swapped. The forecast moves
the way the profiles suggest (Table 8): described as Giroud, Mbappé is expected to carry the ball
less often, and Giroud, described as Mbappé, more often. The probability of a shot moves the
other way: up for Mbappé described as Giroud, down for Giroud described as Mbappé. With the
swapped descriptors the forecast on the test matches gets worse in every fold and every seed: the
intention log-loss rises by about 0.001 and the receiver log-loss by about 0.004, although only
two players are touched.
     The swap also changes the two players as targets. The height head reads the aerial descriptors
of the intended receiver, so a pass to Giroud should be more often expected in the air than a pass
to Mbappé. It is, and the swap reverses it (Table 8), in cross-validation and on the test matches
alike, and the height forecast of these passes gets worse. The samples are small, but the direction
is the same everywhere.

Table 8: Swapping the descriptors of Giroud and Mbappé on the test matches, mean of three seeds: the
forecast at the decisions where each is on the ball, and the change in the probability of a high pass to him.

                                                                      P(carry)                  P(shot)      High pass
 Player                                       Decisions        true      swapped         true      swapped    to him
 Mbappé described as Giroud                   about 220        0.51        0.38      0.053          0.065         +2%
 Giroud described as Mbappé                     about 30       0.27        0.47      0.098          0.082    −2 to −3%


7.4   Agreement with an Expert

The data show what each player chose, not whether it was the right choice. To see how the
forecast relates to the quality of a decision, a professional analyst watched the video of the final
and checked every action on the ball in regular time in three steps:
  1. the intention: does he agree with it, and if not, which one was better;
  2. for a pass he agrees with: was there a better receiver;
  3. for a carry he agrees with: was there a better direction.

Table 9: The analyst’s verdicts on the passes and carries of the final. p: mean probability the model gives
to the action the player chose. Top receiver: how often the model’s most likely receiver is the actual one.

 Pass, analyst says                 n     p       Top receiver          Carry, analyst says                   n         p
 Agrees                           675    0.82         63%               Agrees                               620    0.82
 Another receiver                  40    0.91         31%               Another direction                     5     0.75
 Another action                     7    0.61              –            Another action                        8     0.53


    The final is a test match, so the models have not seen it; the forecasts are those of the five
fold models of two seeds. We use the decision points that the model scores and the analyst
annotated (Table 9). The analyst agreed with the player in about 95% of them; where he did
not, he mostly agreed with the pass but preferred another receiver. This is one match, and a final,



                                                       17

usually played by strong teams. The contested decisions are few, so what the models do on them
is an illustration rather than a measurement.
    The model agrees with the analyst in a useful way. When he prefers another type of action,
the model also gives the player’s choice a lower probability (AUC 0.74), and in about two of five
of these decisions it ranks the analyst’s preferred action first. When he prefers another receiver,
the model is just as sure of the pass, but it ranks the actual receiver first in only 31% of these
passes, against 63% when he agrees. The model learns from all players: most of their decisions
are good, and their mistakes are rare, differ and average out. So a decision it finds unlikely is
often one an expert would question. Like any wisdom of the crowd, this can be wrong: the model
knows what players usually do, not what is best, and learns a common mistake as normal.
    The descriptors move the forecast towards the player’s own habits, and habits cut both ways.
A player who cannot dribble is rightly expected to pass, but a strong dribbler who goes into
one dribble too many does what is normal for him, and the descriptors make that choice less
surprising. They raise the probability of the habitual choice, contested or not. This is what
a player-aware model should do: it explains a choice by who made it, but does not judge it.
Judging it is the step from forecasting to evaluation.
    We ranked the decision points of the final by how much the descriptors raise the probability
of the action the player chose (Table 10). Nineteen of the top twenty are choices between passing
and carrying, one is a shot, and almost all are made by attacking players and midfielders. Mostly
the descriptors make a carry more likely: for Mbappé, Coman, De Paul and Kolo Muani the
model without them leaned towards a pass. In seventeen of the twenty the analyst endorsed the
decision.
Table 10: The twenty decision points of the final where the player descriptors (PD) raise the probability
of the chosen action most. The forecast over pass, carry, shot and clearance (Clear), in percent, without
and with PD; bold: the action the player chose. Analyst: the action he would choose. Minutes as on the
match clock.

                                          Without PD, %                   With PD, %
    Minute   Player                Pass   Carry   Shot    Clear   Pass   Carry   Shot   Clear   Chose   Analyst
     90+9    Kingsley Coman        60.1    39.8    0.0      0.0   27.0    73.0    0.0     0.0   carry   pass
      30     Nicolás Tagliafico    47.9    51.9    0.0      0.2   67.4    32.1    0.0     0.5   pass    pass
      58     Kylian Mbappé         59.3    40.5    0.0      0.2   42.7    57.2    0.0     0.1   carry   carry
      38     Rodrigo De Paul       41.8    58.1    0.0      0.0   25.3    74.7    0.0     0.0   carry   carry
      31     Rodrigo De Paul       69.2    30.8    0.0      0.0   53.2    46.8    0.0     0.0   carry   carry
       5     Alexis Mac Allister   38.3     0.9   60.8      0.0   24.1     0.4   75.5     0.0   shot    shot
      49     Randal Kolo Muani     64.9    34.5    0.0      0.6   50.4    49.1    0.0     0.6   carry   carry
     90+6    Nicolás Tagliafico    54.2    43.2    2.4      0.1   68.6    29.2    2.1     0.1   pass    pass
      36     Kylian Mbappé         57.1    41.9    0.8      0.1   43.0    56.2    0.7     0.1   carry   carry
      72     Kingsley Coman        58.8    40.9    0.0      0.2   44.7    55.0    0.0     0.2   carry   carry
      44     Marcus Thuram         55.9    44.1    0.0      0.0   41.9    58.1    0.0     0.0   carry   carry
     45+6    Lionel Messi          61.7    37.9    0.1      0.3   48.2    51.4    0.1     0.3   carry   carry
      73     Kingsley Coman        26.2    73.8    0.0      0.0   13.3    86.7    0.0     0.0   carry   carry
      43     Randal Kolo Muani     68.1    25.2    0.0      6.7   55.8    38.0    0.0     6.2   carry   other carry
      65     Alexis Mac Allister   31.6    68.1    0.2      0.1   44.2    55.5    0.2     0.1   pass    pass
       5     Kylian Mbappé         63.1    30.8    0.0      6.1   53.7    43.4    0.0     2.8   carry   pass
      18     Kylian Mbappé         77.2    22.8    0.0      0.0   64.6    35.4    0.0     0.0   carry   carry
     45+2    Marcus Thuram         50.5    49.4    0.1      0.0   38.1    61.8    0.0     0.1   carry   carry
      75     Enzo Fernández        51.3    31.3    0.1     17.4   45.7    43.6    0.1    10.6   carry   carry
      21     Alexis Mac Allister   55.0    44.1    0.7      0.2   67.1    32.4    0.3     0.2   pass    pass




                                                          18

7.5   What Did Not Help

We also tried the following descriptors and components, and they did not help. Some were tested
in full cross-validation, others only on an earlier split or with one seed.
A gate that switches the descriptors by situation: by the type of play (open play or the kind
of set piece), the quarter of the pitch along its length, and the channel across it (five channels,
and also three, with the two flanks and the two half-spaces merged). The intuition is similar to
feature-wise modulation [40], where a context scales the features. The gate learned a sensible
map: at corners it opened the height of a player and closed his style. Still, the receiver got worse
by 0.016 to 0.024, while a gate held open matched the model without it, so the gate itself does
the harm. With more matches it may work.
A stochastic imputer that samples the locations of unseen players and is trained together with
the decision model. The receiver got worse by about 0.05, in every seed. We still find the idea
promising. The decision model only links its inputs to the outcome and knows nothing of how a
player moves, while an imputer is a task of its own that learns this motion.
Urgency. Raw minute and score overfit, so we tried a single smooth quantity, clip(∆goals, −2, 2) ·
min(minute/90, 1)/2. It did not improve the intention.
Team strength, our Glicko ratings of the two national teams [51]. The intention got worse by
0.0046 [0.0030, 0.0062] and the receiver by 0.0037 [0.0000, 0.0076] (two seeds): the ratings are
the same for a whole match, so the model probably learns the matches.
Acute physical load of the teammate, his recent runs and sprints. The receiver got slightly worse.
FIFA video-game ratings. The overall rating, pace, shooting, passing, dribbling and defend-
ing, in several combinations. On top of the final model the intention got worse by 0.0016
[0.0000, 0.0033], and the receiver did not improve (two seeds). This surprised us: the players of
a World Cup are the best known, and their ratings should be the most carefully made.
Pass and carry directions: forward, back, left and right. With this few players such a detailed
profile is probably learned by heart.
Split EPV metrics. The gain when the action keeps the ball and the loss when it is turned over,
kept apart to separate a safe player from a risky one. The risk is probably already carried by the
turnovers per pass.
Another way to shrink the descriptors: two seasons, a weight that halves for every year, and a
correction for the strength of the opponent [50]. It was slightly worse than the simple rates.
Defensive descriptors of the nearest opponent. Tackles, interceptions and tackles against drib-
bles, added through a third matrix (Section 5.3). Nothing changed. Raw counts of defensive
actions do not describe a defender well, and we do not yet have a metric that does.
The position label. The receiver improved by 0.006, but the pass end point got worse by 0.014.
In modern football the label means less and less, and the style descriptors describe the role better.
Possession features in every head, not only in the intention. The intention improved by 0.009,
but the receiver got worse by about 0.007.
The style of the teammates in the receiver head. The gain on players the model never saw
shrank from −0.0143, which excludes zero, to −0.0074, which does not.
Shooting descriptors. The carry share probably already says enough.
The preferred foot. To use it, the model would need to know on which foot the ball is, and
broadcast tracking is too rough for that.
Early fusion of all descriptors into the encoder. Worse than none on every head (Section 5.3).
Velocity at disappearance, held while the player stands at his last location. The receiver im-
proved by 0.0065, within noise by match.




                                                 19

8     Limitations and Future Work

Most limits of this study come from the data rather than the method, and each points to a next
step. We list the limits first, then the steps.

8.1    Limitations

Few matches. One tournament gives 54 usable matches: 44 for cross-validation and ten for the
test. A national team plays only a handful of them.
Descriptors from clubs, predictions for national teams. The descriptors come from club sea-
sons, but the forecast is for national teams. The two settings differ: another coach, another role,
and a player from a strong club may play for a weak national team, where he gets the ball far
more often.
Selection by the camera. The model is fitted and scored only on moments with a usable frame.
These are not a random sample of decisions. During replays and shots of the crowd or the bench
there is no tracking, and the broadcast cuts away mostly in quiet moments, while shots are almost
always on camera. A World Cup broadcast cuts away more often than a club one. Conclusions
about decisions in general carry this selection. The limit comes from broadcast video, not from
the method: with in-stadium tracking every moment has a frame.
Noisy data. In places the provider names the wrong player on the ball, which we had to correct
against the StatsBomb events (Section 4); the tracks of players off the ball may still be swapped
in places we did not catch, and such errors add noise to the model.
Uneven coverage. Players outside the leagues the event data follows have fewer or no descrip-
tors. A missing descriptor is filled with a value typical of the player’s position, but such a player
has usually played little in a strong league and is likely weaker than typical.
A constructed target. The target of the pass end point is our construction, not an observation.
Where the receiver would take the ball is not recorded: we build it from the receiver’s position and
velocity, carried at the same speed over the flight time, plus a learned correction. The assumption
of a constant speed is crude, and the precision a pass needs varies with the situation: some passes
must be exact, others may land metres off without cost, while the loss treats them alike. Results
for this head, the least stable one across seeds, should be read with care.
A selected group. The World Cup players are a selected group. The strongest teams play the
most matches, since they go furthest in the knockout rounds, and almost every match has at least
one strong or middling team: two weak teams rarely meet. The players also differ less from each
other than in a club competition, which leaves the model less to tell them apart by, so the effect
of the descriptors may be smaller here than in a club competition.

8.2    Next Steps

Full tracking. In-stadium tracking sees every player at every moment: there is no off-camera
state to reconstruct, no selection by what the camera shows and no leak to guard against. It is
also recorded at 25–50 Hz, against the effective 15 Hz here. It may seem that the missing players
matter little, since the decision depends mostly on those near the ball. But without them a whole
family of auxiliary models, such as pitch control, cannot be computed reliably, and such models
could add to the forecast.
Descriptors from the same competition. With club tracking, descriptors could be computed on
a rolling window, from matches before a date, and used to forecast the club matches after it, so
that they describe the player in the setting where he is forecast. Our descriptors also come from
event data: plentiful but coarse, which is what let a small tracking set borrow from many seasons.
With a large tracking set, the same descriptors could be computed on tracking itself.



                                                20

A decision at every touch. A player decides again at every touch. We already split a run with
the ball at every recorded event, so a carry, a dribble and the carry after it are three decisions,
but the touches within one carry are not recorded. Detecting each touch would turn a carry into
a chain of short decisions with observed targets: each touch is aimed at the next. It would also
separate a failed first touch, most likely aimed close to the player, from a run that was lost later.
How much control he had. We leave out the actions made without control, but the event data
do not record control, so the line is drawn by the type of the event. Clearances show where this
is too coarse. Those made in a duel are out, but a defender who hooks an awkward bouncing
ball away over his own head is still in, next to one who had time to look up, though a pass or a
carry was hardly an option for him. The height and the speed of the ball and the pressure on the
player at the touch could tell such cases apart, or give each action a degree of control instead of
a yes or no.
Weaker competitions. A World Cup gathers the strongest players, and the knockout rounds the
strongest teams: the best are compared with the best, and they differ less than the players of an
ordinary league. Where players differ more, the descriptors may matter more; but players from
weaker teams or youth football also have thinner event data. The same caution applies to the
expert annotation of the final, in which the analyst endorsed about 95% of the decisions: less
prominent matches may look different.
Match-level context. Quantities fixed for a whole match, such as the strength of the two teams,
did not help here: with a few dozen training matches, such a signal has only a few dozen values
to learn from. A season of club data may make it useful.
How precise a pass must be. A cut-back across the six-yard box must be accurate to a few tens
of centimetres; a pass between two centre backs under no pressure can be off by two metres
without cost. The spread of our end-point Gaussian describes how much end points vary in the
data, not how much precision the situation demands. Modelling that precision would separate a
poor execution from a reasonable miss.
Finer targets. The speed of a pass, which separates a driven cut-back from a soft lay-off, or the
direction of a shot, could be added as further heads once there is enough data to learn them.
Separate models for set pieces. Set pieces are too rare here to model apart (Table 1). With
a season of club data, a model for throw-ins alone could single out the players who throw far,
and one for corners those who deliver them well. The model of open play would gain too: it
would no longer have to learn from set pieces, where even the rules differ, such as the distance
the opponents must keep from the ball.
Team style and tactics. We describe the players, but not how their team plays. Corners are a
clear example: some teams play them short, others cross into the box, and knowing which would
improve the forecast. The same holds for how a team builds up from the back or how directly it
attacks. National teams play too few matches to measure this; club data would allow it.
New descriptors, found by the errors. The descriptors here are the ones we could think of and
measure. A natural loop is to train the forecast, look at where it fails, and ask which skill of the
player would have explained the choice; then measure that skill and test it by ablation.
Fewer aerial descriptors. Three descriptors now describe a player in the air: the rating, the
height and the rate of aerial duels. The last two partly tell how far to trust the rating: few duels
make it unreliable, and without duels the height is the best guess. Glicko-2 measures this directly
with its rating deviation, which grows when a player has few duels or has not played for a while.
The rating and its deviation could replace the three.
More expert annotation. More matches and more than one analyst, so that the agreement
between model and expert can be estimated rather than illustrated.
Inputs that need every player. Our encoder is already a graph network over all players in the
frame. With full tracking, inputs that need all twenty-two players, such as pitch control, become
reliable (see the first step above).

                                                 21

A better imputer. Filling in unseen players inside the decision model did not help here, but the
idea remains attractive: an imputer learns how players move, which the decision model does
not. One that also reads the visible players, or is first trained on full tracking with a simulated
camera, may pay off. Both this imputer and the velocity at disappearance (Section 7.5) rest on
the velocity of a player, which broadcast tracking measures roughly; with a precise velocity they
may work.
A model of the outcome. The natural extension of this model is a model of what the intentions
lead to: whether a pass reaches its receiver, whether a carry keeps the ball, whether a header
is won. The same descriptors should help there too, and probably more than here. Anyone can
intend a difficult pass, but only some players complete it; and the EPV rewards already measure
what a player’s actions achieve, not only what he tries.
From forecasting to improving decisions. The expert annotation suggests that most decisions
are already good, but not all. Reinforcement learning is the natural next step. A player-aware
forecast of what each player would do, and can do, is the behaviour model such methods need,
and it keeps any suggested improvement within the reach of the player who has to carry it out.
It would also show where a player’s habits cost his team, such as a strong dribbler who goes into
one dribble too many.

9   Discussion and Conclusion

How the players off camera should be filled in depends on the task. For describing a match,
such as counting how far each player ran, a reconstruction made with hindsight, from where
the players appear later, is the right tool. For forecasting a decision it is the wrong one: at the
moment of the pass the future is not known, and the estimates leak it. We could tell whether
the provider’s estimates are causal only by comparing them with later sightings, and the receiver
gain they bring here is larger than any modelling gain we report. It would help users if providers
described in their documentation how such estimates are made.
    In reinforcement learning terms [57], the intention is the action and our forecast is the policy
of the player on the ball. What then happens is the response of the environment, described by a
model in the reinforcement learning sense: does the pass reach the receiver or is it intercepted,
does it deflect off a defender, does the striker control it, does he win the header. We do not model
this here. A full simulation needs more: where the other players, teammates and opponents alike,
move while the ball travels. Our forecast is one part of such a simulator, the decision of the player
on the ball, and the part where knowing who is on the pitch matters most.
    The choice of receiver depends first on who is free: knowing where the unseen players stand
helps it several times more than knowing who the players are. For the choice of action the two
help about equally, and both gains are small. Most of what the descriptors add comes from a few
of them: two of our own metrics, the EPV rewards and the aerial duel rating, and a few simple
rates of style. Better metrics of what players do may add more.
    Players are not interchangeable, and a forecast of their decisions should know who they are.
A small set of descriptors, measured before the tournament and added late, inside the prediction
heads, improves the forecast of the action and of the receiver, even for players the model never
saw. Where a professional analyst questions a decision, the model finds it less likely too.

Acknowledgements

Andrei Shelopugin thanks Nikita Kozodoi for consultations on machine learning.




                                                 22

References

 [1] Adrià Arbués-Sangüesa, Adrián Martín, Javier Fernández, Coloma Ballester, and Gloria
     Haro. Using player’s body-orientation to model pass feasibility in soccer. In Proceedings of
     the IEEE/CVF Conference on Computer Vision and Pattern Recognition Workshops (CVPRW),
     pages 3875–3884, 2020.

 [2] Dimitris Bertsimas, Arthur Delarue, and Jean Pauphilet. Simple imputation rules for pre-
     diction with missing data: Contrasting theoretical guarantees with empirical performance.
     Transactions on Machine Learning Research, 2024.

 [3] Christopher M. Bishop. Mixture density networks. Technical Report NCRG/94/004, Aston
     University, 1994.

 [4] Brian Burke. DeepQB: Deep learning with player tracking to quantify quarterback decision-
     making & performance. In MIT Sloan Sports Analytics Conference, 2019.

 [5] Guillem Capellera, Luis Ferraz, Antonio Rubio, Antonio Agudo, and Francesc Moreno-
     Noguer. TranSPORTmer: A holistic approach to trajectory understanding in multi-agent
     sports. In Proceedings of the Asian Conference on Computer Vision, pages 1652–1670, 2024.

 [6] Guillem Capellera, Luis Ferraz, Antonio Rubio, Alexandre Alahi, and Antonio Agudo. Joint-
     Diff: Bridging continuous and discrete in multi-agent trajectory generation. In International
     Conference on Learning Representations (ICLR), 2026.

 [7] Guillem Capellera, Luis Ferraz, Antonio Rubio Romano, Antonio Agudo, and Henry Harri-
     son. Narrate to simulate: Trajectory–language diffusion for multi-agent scenes. In Interna-
     tional Conference on Learning Representations (ICLR), 2027. To appear.

 [8] Daniel Cervone, Alex D’Amour, Luke Bornn, and Kirk Goldsberry. A multiresolution stochas-
     tic process model for predicting basketball possession outcomes. Journal of the American
     Statistical Association, 111(514):585–599, 2016.

 [9] Sanjay Chawla, Joël Estephan, Joachim Gudmundsson, and Michael Horton. Classification
     of passes in football matches using spatiotemporal data. ACM Transactions on Spatial Algo-
     rithms and Systems, 3(2):1–30, 2017. doi: 10.1145/3105576.

[10] Kyunghyun Cho, Bart van Merriënboer, Caglar Gulcehre, Dzmitry Bahdanau, Fethi
     Bougares, Holger Schwenk, and Yoshua Bengio. Learning phrase representations using
     RNN encoder-decoder for statistical machine translation. In Proceedings of the 2014 Con-
     ference on Empirical Methods in Natural Language Processing (EMNLP), pages 1724–1734,
     2014.

[11] Han-Jun Choi, Hyunsung Kim, Minho Lee, Minchul Jeong, Changjo Kim, Jinsung Yoon, and
     Sang-Ki Ko. Trajectory imputation in multi-agent sports with derivative-accumulating self-
     ensemble. In Machine Learning and Knowledge Discovery in Databases: Applied Data Science
     Track (ECML PKDD 2025). Springer, 2025. doi: 10.1007/978-3-032-06129-4_20.

[12] Seongjin Choi. Training-free off-screen player imputation for broadcast-based spatial foot-
     ball analytics. arXiv preprint arXiv:2607.11548, 2026.

[13] Uwe Dick, Daniel Link, and Ulf Brefeld. Who can receive the pass? A computational model
     for quantifying availability in soccer. Data Mining and Knowledge Discovery, 36(3):987–
     1014, 2022.

[14] Bradley Efron. Bootstrap methods: Another look at the jackknife. The Annals of Statistics, 7
     (1):1–26, 1979.

                                               23

[15] Bradley Efron and Carl Morris. Data analysis using Stein’s estimator and its generalizations.
     Journal of the American Statistical Association, 70(350):311–319, 1975.

[16] Gregory Everett, Ryan J. Beal, Tim Matthews, Joseph Early, Timothy J. Norman, and Sar-
     vapali D. Ramchurn. Inferring player location in sports matches: Multi-agent spatial im-
     putation from limited observations. In Proceedings of the 2023 International Conference on
     Autonomous Agents and Multiagent Systems, pages 1643–1651. International Foundation for
     Autonomous Agents and Multiagent Systems, 2023.

[17] Javier Fernández and Luke Bornn. SoccerMap: A deep learning architecture for visually-
     interpretable analysis in soccer. In Machine Learning and Knowledge Discovery in Databases.
     Applied Data Science and Demo Track, pages 491–506. Springer International Publishing,
     2021. ISBN 9783030676704. doi: 10.1007/978-3-030-67670-4_30.

[18] Javier Fernández, Luke Bornn, and Daniel Cervone. A framework for the fine-grained eval-
     uation of the instantaneous expected value of soccer possessions. Machine Learning, 110
     (6):1389–1427, 2021.

[19] Mark E Glickman. Example of the Glicko-2 system. Technical report, Boston University,
     2012.

[20] Will Gürpınar-Morgan, Daniel Dinsdale, Joe Gallagher, Aditya Cherukumudi, and Patrick
     Lucey. You cannot do that Ben Stokes: Dynamically predicting shot type in cricket using a
     personalized deep neural network. In MIT Sloan Sports Analytics Conference, 2020.

[21] Dan Hendrycks and Kevin Gimpel. Gaussian error linear units (GELUs). arXiv preprint
     arXiv:1606.08415, 2016.

[22] Sepp Hochreiter and Jürgen Schmidhuber. Long short-term memory. Neural Computation,
     9(8):1735–1780, 1997.

[23] Yutaro Honda, Rei Kawakami, Ryota Yoshihashi, Kenta Kato, and Takeshi Naemura. Pass
     receiver prediction in soccer using video and players’ trajectories. In Proceedings of the
     IEEE/CVF Conference on Computer Vision and Pattern Recognition Workshops (CVSports),
     pages 3503–3512, 2022. doi: 10.1109/CVPRW56347.2022.00394.

[24] Kenjiro Ide, Taiga Someya, Kohei Kawaguchi, and Keisuke Fujii. Strategic multi-agent
     learning for interpretable action valuation of all players in football. arXiv preprint
     arXiv:2610.05961, 2026.

[25] Pavel Izmailov, Dmitrii Podoprikhin, Timur Garipov, Dmitry Vetrov, and Andrew Gordon
     Wilson. Averaging weights leads to wider optima and better generalization. In Conference
     on Uncertainty in Artificial Intelligence (UAI), 2018.

[26] Edward L. Kaplan and Paul Meier. Nonparametric estimation from incomplete observations.
     Journal of the American Statistical Association, 53(282):457–481, 1958.

[27] Guolin Ke, Qi Meng, Thomas Finley, Taifeng Wang, Wei Chen, Weidong Ma, Qiwei Ye, and
     Tie-Yan Liu. LightGBM: A highly efficient gradient boosting decision tree. Advances in Neural
     Information Processing Systems, 30, 2017.

[28] Hyunsung Kim, Sangwoo Seo, Hoyoung Choi, Tom Boomstra, Jinsung Yoon, and Chany-
     oung Park. Better prevent than tackle: Valuing defense in soccer based on graph neural
     networks. In MIT Sloan Sports Analytics Conference, 2026. arXiv:2512.10355.

[29] Diederik P. Kingma and Jimmy Ba. Adam: A method for stochastic optimization. In Inter-
     national Conference on Learning Representations (ICLR), 2015.

                                               24

[30] Minho Lee, Miru Hong, Geonhee Jo, Jae-Hee So, Pascal Bauer, and Sang-Ki Ko. EventGPT:
     Capturing player impact from team action sequences using GPT-based framework, 2025.
     arXiv:2512.17266.

[31] Guiliang Liu, Yudong Luo, Oliver Schulte, and Tarak Kharrat. Deep soccer analytics: learn-
     ing an action-value function for evaluating soccer players. Data Mining and Knowledge
     Discovery, 34(5):1531–1559, 2020.

[32] Guiliang Liu, Oliver Schulte, Pascal Poupart, Mike Rudd, and Mehrsan Javan. Learning
     agent representations for ice hockey. In Advances in Neural Information Processing Systems,
     volume 33, 2020.

[33] Ilya Loshchilov and Frank Hutter. Decoupled weight decay regularization. In International
     Conference on Learning Representations (ICLR), 2019.

[34] Yudong Luo, Oliver Schulte, and Pascal Poupart. Inverse reinforcement learning for team
     sports: Valuing actions and players. In Proceedings of the Twenty-Ninth International Joint
     Conference on Artificial Intelligence (IJCAI), 2020.

[35] Brian Macdonald. A regression-based adjusted plus-minus statistic for NHL players. Journal
     of Quantitative Analysis in Sports, 7(3), 2011. doi: 10.2202/1559-0410.1284.

[36] Kanti V. Mardia and Peter E. Jupp. Directional Statistics. Wiley, Chichester, 2000.

[37] Daniel McFadden. Conditional logit analysis of qualitative choice behavior. In Paul Zarem-
     bka, editor, Frontiers in Econometrics, pages 105–142. Academic Press, New York, 1974.

[38] Shayegan Omidshafiei, Daniel Hennes, Marta Garnelo, Zhe Wang, Adria Recasens, Eugene
     Tarassov, Yi Yang, Romuald Elie, Jerome T Connor, Paul Muller, et al. Multiagent off-screen
     behavior prediction in football. Scientific Reports, 12(1):8638, 2022.

[39] Thijs Overmeer, Tim Janssen, and Wim P. M. Nuijten. Revisiting expected possession value
     in football: Introducing a benchmark, U-Net architecture, and reward and risk for passes.
     arXiv preprint arXiv:2502.02565, 2025.

[40] Ethan Perez, Florian Strub, Harm de Vries, Vincent Dumoulin, and Aaron Courville. FiLM:
     Visual reasoning with a general conditioning layer. In Proceedings of the AAAI Conference on
     Artificial Intelligence, 2018.

[41] Alexandre Perez-Lebel, Gaël Varoquaux, Marine Le Morvan, Julie Josse, and Jean-Baptiste
     Poline. Benchmarking missing-values approaches for predictive models on health databases.
     GigaScience, 11:giac013, 2022. doi: 10.1093/gigascience/giac013.

[42] PFF FC. PFF FC release 2022 World Cup data. https://www.blog.fc.pff.com/blog/
     pff-fc-release-2022-world-cup-data, 2024. Accessed: 2026-07-25.

[43] Paul Power, Hector Ruiz, Xinyu Wei, and Patrick Lucey. Not all passes are created equal:
     Objectively measuring the risk and reward of passes in soccer from tracking data. In Pro-
     ceedings of the 23rd ACM SIGKDD International Conference on Knowledge Discovery and Data
     Mining, pages 1605–1613, 2017. doi: 10.1145/3097983.3098051.

[44] Pegah Rahimian and Laszlo Toka. Inferring the strategy of offensive and defensive play in
     soccer with inverse reinforcement learning. In Machine Learning and Data Mining for Sports
     Analytics (MLSA), 2021.

[45] Pegah Rahimian, Jan Van Haaren, Togzhan Abzhanova, and Laszlo Toka. Beyond action
     valuation: A deep reinforcement learning framework for optimizing player decisions in
     soccer. In MIT Sloan Sports Analytics Conference, 2022.

                                               25

[46] Pieter Robberechts, Maaike Van Roy, and Jesse Davis. un-xPass: Measuring soccer player’s
     creativity. In Proceedings of the 29th ACM SIGKDD Conference on Knowledge Discovery and
     Data Mining, pages 4768–4777, 2023. doi: 10.1145/3580305.3599924.

[47] Raphaël Romero, Yoosof Mashayekhi, Fuyin Lai, Maaike Van Roy, Tijl De Bie, and Jesse
     Davis. Next-event prediction in soccer: Assessing the impact of team and player information.
     In Machine Learning and Data Mining for Sports Analytics (MLSA 2025), volume 2833 of
     Communications in Computer and Information Science, pages 62–73. Springer, 2026. doi:
     10.1007/978-3-032-15165-0_5.

[48] Andrei Shelopugin. Expected possession value of control and duel actions for soccer player
     skills estimation. In International Sports Analytics Conference and Exhibition (ISACE 2026),
     volume 16610 of Lecture Notes in Computer Science, pages 292–314. Springer, 2026.

[49] Andrei Shelopugin and Alexander Sirotkin. Evaluating of football player 1v1 abilities based
     on the Glicko-2 with modifications. In 2023 IEEE 28th Pacific Rim International Symposium
     on Dependable Computing (PRDC), pages 287–291. IEEE, 2023.

[50] Andrei Shelopugin and Alexander Sirotkin. Constructing football club ratings with league
     strength awareness using a modified Glicko model. In International Sports Analytics Confer-
     ence and Exhibition, pages 38–61. Springer, 2026.

[51] Andrei Shelopugin and Alexander Sirotkin. A modified Glicko model for rating soccer clubs
     and national teams worldwide. arXiv preprint arXiv:2611.15378, 2026.

[52] Joseph Sill. Improved NBA adjusted +/- using regularization and out-of-sample testing. In
     MIT Sloan Sports Analytics Conference, 2010.

[53] Ian Simpson, Ryan J Beal, Duncan Locke, and Timothy J Norman. Seq2Event: Learning the
     language of soccer using transformer-based match event prediction. In Proceedings of the
     28th ACM SIGKDD Conference on Knowledge Discovery and Data Mining, pages 3898–3908,
     2022. doi: 10.1145/3534678.3539138.

[54] William Spearman, Austin Basye, Greg Dick, Ryan Hotovy, and Paul Pop. Physics-based
     modeling of pass probabilities in soccer. In Proceedings of the 11th MIT Sloan Sports Analytics
     Conference, 2017.

[55] Nitish Srivastava, Geoffrey Hinton, Alex Krizhevsky, Ilya Sutskever, and Ruslan Salakhutdi-
     nov. Dropout: A simple way to prevent neural networks from overfitting. Journal of Machine
     Learning Research, 15:1929–1958, 2014.

[56] StatsBomb. StatsBomb open data. https://github.com/statsbomb/open-data, 2026.
     Accessed: 2026-07-25.

[57] Richard S. Sutton and Andrew G. Barto. Reinforcement Learning: An Introduction. MIT
     Press, 2nd edition, 2018.

[58] Ashish Vaswani, Noam Shazeer, Niki Parmar, Jakob Uszkoreit, Llion Jones, Aidan N. Gomez,
     Łukasz Kaiser, and Illia Polosukhin. Attention is all you need. In Advances in Neural Infor-
     mation Processing Systems, volume 30, 2017.

[59] Petar Veličković, Guillem Cucurull, Arantxa Casanova, Adriana Romero, Pietro Liò, and
     Yoshua Bengio. Graph attention networks. In International Conference on Learning Repre-
     sentations, 2018.




                                                26

[60] Lintao Wang, Shiwen Xu, Michael Horton, Joachim Gudmundsson, and Zhiyong Wang.
     Player-team heterogeneous interaction graph transformer for soccer outcome prediction.
     In Proceedings of the 31st ACM SIGKDD Conference on Knowledge Discovery and Data Mining,
     pages 2974–2984, 2025. doi: 10.1145/3711896.3737082.

[61] Xing Wang, Yu Fu, Sheng Xu, Konstantinos Pelechrinis, Mingxin Zhang, Miguel Ángel
     Gómez Ruano, Guiliang Liu, and Shaoliang Zhang. HoopEval: Individual player action
     evaluation via deep reinforcement learning. In MIT Sloan Sports Analytics Conference, 2026.

[62] Zhe Wang, Petar Veličković, Daniel Hennes, Nenad Tomašev, Laurel Prince, Michael Kaisers,
     Yoram Bachrach, Romuald Elie, Li Kevin Wenliang, Federico Piccinini, et al. TacticAI: an AI
     assistant for football tactics. Nature Communications, 15(1):1906, 2024.

[63] Xinyu Wei, Patrick Lucey, Stuart Morgan, Machar Reid, and Sridha Sridharan. “the thin
     edge of the wedge”: Accurately predicting shot outcomes in tennis using style and context
     priors. In MIT Sloan Sports Analytics Conference, 2016.

[64] Yi Xu, Armin Bazarjani, Hyung-gun Chi, Chiho Choi, and Yun Fu. Uncovering the missing
     pattern: Unified framework towards trajectory imputation and prediction. In Proceedings
     of the IEEE/CVF Conference on Computer Vision and Pattern Recognition, pages 9632–9643,
     2023.

[65] Calvin CK Yeung, Tony Sit, and Keisuke Fujii. Transformer-based neural marked spa-
     tio temporal point process model for football match events analysis. arXiv preprint
     arXiv:2302.09276, 2023.




                                              27

