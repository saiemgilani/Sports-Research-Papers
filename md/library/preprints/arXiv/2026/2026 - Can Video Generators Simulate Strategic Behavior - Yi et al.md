<!-- source: library/preprints/arXiv/2026/2026 - Can Video Generators Simulate Strategic Behavior - Yi et al.pdf -->
<!-- item: https://arxiv.org/abs/2612.27842 -->
<!-- authors: Han Yi, Yulu Pan, Gedas Bertasius -->
<!-- machine conversion from the stored PDF via pdftotext, 2026-12-21; equations, tables and figures are NOT preserved - consult the PDF for those -->

# Can Video Generators Simulate Strategic Behavior?

                                                                   Can Video Generators Simulate Strategic Behavior?

                                                                               Han Yi*      Yulu Pan*     Gedas Bertasius
                                                                               University of North Carolina at Chapel Hill


                                                                    Abstract                                 make it possible to examine how different choices unfold,
                                                                                                             compare their consequences, and assess whether a proposed
arXiv:2612.27842v1 [cs.CV] 17 Dec 2026




                                         Planning in multi-agent environments requires anticipating          strategy achieves its objective. Such a capability would sup-
                                         how other agents will respond to alternative actions. Video         port counterfactual reasoning in many domains that involve
                                         generation models offer a way to simulate how such alter-           coordinated or competing agents, including team sports, au-
                                         natives unfold directly from visual observations. In this           tonomous driving, and multi-robot coordination.
                                         work, we study whether pretrained video generators can                  Video generation models are a natural candidate for such
                                         serve as zero-shot simulators of strategic behavior. We use         a simulator because they operate directly on visual obser-
                                         team sports as a testbed that combines complex multi-agent          vations and do not require a hand-designed state represen-
                                         interaction with explicit rules and measurable outcomes.            tation or environment model. Pretrained image-to-video
                                         Given a single broadcast frame at a decision point in a bas-        models now produce visually realistic continuations from
                                         ketball or soccer game, a pretrained image-to-video model           a single frame [17, 21, 27, 48] and are increasingly stud-
                                         generates multiple continuations of the play. Domain ex-            ied as simulators of the physical world [1, 5, 7]. Simulating
                                         perts screen the generated continuations for physical and           strategic behavior, however, requires more than visual real-
                                         behavioral plausibility, and value models trained on real           ism and physical plausibility.
                                         games estimate the scoring opportunity that each continu-
                                         ation creates. We examine whether the generated contin-                 We argue that a strategic simulator must satisfy three
                                         uations are realistic, strategically valuable, and diverse in       requirements. First, the generated behavior must be real-
                                         a study that covers nine video generators, 200 scenes, over         istic, with agents that move and interact plausibly, team-
                                         6,000 generated continuations, and about 12,000 expert an-          mates that coordinate, and opponents that react to one an-
                                         notations. Most generators fail to produce coherent multi-          other. Second, it must be strategically valuable, meaning
                                         agent plays. The strongest model, Seedance 2.0, generates           that at least some of the generated strategies are effective at
                                         coherent plays for most scenes, but a detailed expert re-           achieving the agents’ objective. Third, it must be diverse, so
                                         view still finds at least one physical or behavioral error in       that repeated sampling from the same initial frame produces
                                         34% of its continuations in basketball and 73% in soccer.           continuations in which the agents pursue different strate-
                                         Even so, with 16 continuations per scene, the best continua-        gies. The first requirement is already challenging for cur-
                                         tion without errors reaches on average 1.54 expected points         rent video generation models [39]. The other two require-
                                         in basketball and 0.28 expected goals in soccer, compared           ments have not been evaluated, since existing video genera-
                                         with 1.02 and 0.08 for the real plays. These results show           tion benchmarks focus on visual quality, physical plausibil-
                                         that pretrained video generators, combined with plausibility        ity, and prompt following, mostly for a single subject or a
                                         screening and value-based selection, can serve as zero-shot         few objects [24, 37, 45, 53]. It therefore remains unknown
                                         simulators of strategic behavior, although realism remains          whether pretrained video generators can serve as zero-shot
                                         their main limitation. The code and data are available on           simulators of strategic behavior, which is the central ques-
                                         project page.                                                       tion of our work.
                                                                                                                 Answering this question requires a domain in which
                                         1. Introduction                                                     many agents interact strategically and in which all three
                                                                                                             requirements can be measured. Team sports provide such
                                         Anticipating how multiple agents will act and respond to
                                                                                                             a testbed, and we focus on basketball and soccer. In both
                                         one another is central to planning and decision-making.
                                                                                                             sports, ten or more players coordinate with their teammates
                                         From the same initial situation, different choices lead to
                                                                                                             and compete against their opponents. Explicit rules and
                                         different interactions and outcomes. A simulator that gen-
                                                                                                             well-understood norms of play give domain experts clear
                                         erates plausible alternatives from a given situation would
                                                                                                             criteria for judging whether generated behavior is realistic.
                                           * Equal contribution.                                             Strategies unfold through observable actions such as passes,


                                                                                                         1
                                                                                                                expected points




         Real play                                                                                        What happened in the game

          Drive · t = 3.9 s                                  Contested jumper · t = 4.7 s

                                                                                                                0.95

                                                                                                                expected points




         Generated Play                                                                                      From the video generator

          Pick-and-roll · t = 1.9 s                          Layup at the rim · t = 3.2 s

                                                                                                                1.65

                                                                                                                expected points




Figure 1. Simulating strategic behavior. From a single broadcast frame at a decision point, a pretrained video generator can produce a
                                                                                                               From the video generator
continuation that creates a better scoring opportunity than the real play. In the real play (top), the ball handler drives and takes a contested
jumper. InPick-and-roll
             the generated ·continuation
                             t = 1.9 s (bottom), a teammate Layup
                                                              sets aatscreen
                                                                       the rim
                                                                             and· cuts
                                                                                   t = 3.2 s rim, where he receives the pass for a layup. Our
                                                                                       to the
value model scores the generated continuation above the real play (1.65 vs. 0.95 expected points). White circles mark the player with the
ball, solid arrows mark player movement, and dashed arrows mark passes.


dribbles, and shots, which makes it possible to distinguish                                                 expected
                                                                           tions per scene, the best continuation    pointserrors reaches
                                                                                                                  without
different strategies directly in the video. Every attacking                on average 1.54 expected points in basketball and 0.28 ex-
play has a well-defined objective, which is to create a high-              pected goals in soccer, compared with 1.02 and 0.08 for the
quality scoring opportunity, so the value of a strategy can                real plays. Third, the continuations without errors are di-
be quantified by the scoring opportunity that it creates.                  verse. Of the 16 continuations of a scene, 10.6 are free of
    Using this testbed, we conduct a systematic empirical                  errors in basketball and 4.3 in soccer on average. They fol-
study of pretrained video generators as zero-shot simulators               low 6.4 different strategies in basketball and 2.9 in soccer.
of strategic behavior (Figure 1). Given a single broadcast                 Together, these findings show that pretrained video genera-
frame at a decision point, an image-to-video model gen-                    tors, combined with plausibility screening and value-based
erates multiple continuations of the play without any task-                selection, can serve as zero-shot simulators of strategic be-
specific fine-tuning. Domain experts screen every contin-                  havior, although realism remains their main limitation.
uation for physical and behavioral errors, such as players                 Contributions. (1) We present the first systematic study
that vanish or defenders that remain passive, and we ana-                  of pretrained video generators as zero-shot simulators of
lyze only the continuations that they judge to be realistic.               strategic behavior. (2) We show that most current video
Value models trained on real games then estimate the scor-                 generators fail to produce coherent multi-agent plays, and
ing opportunity that each continuation creates, in expected                that the realistic continuations of the strongest model create
points for basketball and expected goals for soccer. We use                better scoring opportunities than the real plays and follow
these estimates to select the best continuation and compare                diverse strategies. (3) We release our evaluation data, pro-
it with the real play that followed the same frame. In total,              tocol, and expert annotations to support reproducible com-
our study covers nine video generators, over 6,000 gener-                  parisons with future video generators.
ated continuations, and about 12,000 expert annotations.
   Our study leads to three main findings. First, most cur-                2. Related Work
rent video generators fail to produce coherent multi-agent
plays. Seedance 2.0 is the strongest model and produces a                  Video generators as simulators. Pretrained image-to-
coherent play for most scenes. Even so, the expert screening               video models generate visually realistic continuations from
finds physical or behavioral errors in 34% of its basketball               a single frame [17, 21, 27, 48], motivating their study as
continuations and 73% of its soccer continuations. Second,                 world simulators [1, 5]. Video generation has also been
the generated strategies are valuable. With 16 continua-                   used for decision making, for example, to learn control-


                                                                       2
                                     Generated continuations                                                  Real play
                                                                                                              The ball carrier takes a shot
                                                                  Continuation 1                              from the edge of the penalty area.
                                                                  The team plays a square pass
  Initial frame                                                   before delivering a penetrating pass.
                                                                   Expert screening         Realistic
                                                                   Value model         0.02 expected goals


                                                                  Continuation 2                               Reference:   0.05 expected goals
            Text prompt                                           The team passes out to the right wing and
                                                                  then sends a high cross into the box.
     Continue this soccer play
      into the best possible                                       Expert screening         Rejected
       scoring opportunity.                                        Error: An extra defender appears.          Selected continuation
                                                                                                              The ball carrier plays a through ball
                                                                                                              into the penalty area.


     Video generator                                              Continuation k
                                                                  The ball carrier plays a through ball
          Pretrained · Frozen                                     into the penalty area.
                                                                   Expert screening         Realistic
                                                                   Value model         0.22 expected goals    Highest value:   0.22 expected goals

Figure 2. Empirical study design. Given an initial frame and a text prompt, a pretrained video generator samples k continuations of
the play. Domain experts screen every continuation and reject those with physical or behavioral errors. A value model then estimates the
scoring opportunity that each remaining continuation creates, and we compare the highest-valued continuation with the real play.


lable environments from unlabeled videos [7] or to generate              erate video. Closest to our work, SVI-Bench [39] evaluates
a video plan from a language goal [14]. These works mainly               video generation conditioned on prescribed trajectories or
concern the physical dynamics of a scene or the actions of               on goals with spatial constraints. We study the complemen-
a single agent. In contrast, we study strategic behavior, in             tary setting in which a pretrained generator receives only
which many agents coordinate and compete toward an ob-                   an initial frame and a text prompt, and we ask whether the
jective, and we ask whether pretrained generators can sim-               plays it generates are realistic, strategically valuable, and
ulate it without task-specific fine-tuning.                              diverse.

Evaluating video generators. Existing benchmarks evalu-                  Valuing scoring opportunities. Sports analytics separates
ate visual quality and temporal consistency [24, 33], com-               the quality of a scoring opportunity from the outcome of an
positional prompt following [30, 45], and intrinsic faith-               individual shot. Expected-goals models estimate the prob-
fulness, such as human fidelity and commonsense [53].                    ability that a soccer shot scores [3, 34], expected posses-
Physics-focused studies show that a convincing appearance                sion value models evaluate evolving game states [9, 16],
does not imply physically valid behavior [4, 26, 37]. These              and VAEP values individual actions by how they change the
benchmarks mostly consider a single subject or a few ob-                 probabilities of scoring and conceding [12]. These models
jects and score each video on its own. In a multi-agent                  take tracking or event data from real games as input, which
play, realism also depends on behavior, for example, on                  generated videos do not provide. We therefore estimate ex-
whether the defense reacts to the attack. We therefore rely              pected points and expected goals at the moment of the shot
on domain experts to evaluate the generated continuations,               directly from video. The same value model scores the gen-
as prior work relies on film professionals to judge cinematic            erated continuations and the real plays, so their values are
control [10], and we compare every continuation with the                 directly comparable, and we verify that its estimates agree
real play of the same scene.                                             with human judgment for both (Sec. 3.4).

Multi-agent simulation in sports. Team sports are an es-                 Inference-time sampling and selection. Generating multi-
tablished testbed for video understanding, with benchmarks               ple candidates and selecting among them improves the out-
and methods for action spotting [13, 19, 51], skill estima-              put at the cost of additional inference-time computation in
tion [38], and strategic reasoning [39]. Simulating how a                language models [6], image generation [30, 35], and video
play could unfold has mostly relied on player tracking data.             generation [32, 52]. In visual generation, these methods se-
Prior work models coordinated team behavior [29], simu-                  lect for visual quality, prompt alignment, or physical plau-
lates how a typical defense would have moved [28], and                   sibility. We select for the estimated value of the scoring
generates multi-agent trajectories and team tactics [15, 40].            opportunity, an objective defined by the task. This objective
These methods operate on player positions and do not gen-                makes realism screening necessary, since an error such as


                                                                   3
a passive defense creates an easy scoring opportunity and              3.3. Expert Screening and Annotation
would otherwise be selected. We also test whether the re-
                                                                       Video generators often produce implausible outputs, and
sulting gain over the real play is produced by the prompt or
                                                                       analyzing the strategy or the value of such outputs is not
inflated by the selection itself (Sec. 6).
                                                                       meaningful. For example, a defense that stops defending
                                                                       makes almost any shot look like a good scoring opportu-
3. Empirical Study Design                                              nity. A domain expert for each sport therefore reviews ev-
                                                                       ery continuation generated by Seedance 2.0 and records all
Starting from a single frame of a real play (Sec. 3.1), a
                                                                       errors that it contains. These include physical errors, such
pretrained video generator samples multiple continuations
                                                                       as players that appear or disappear and implausible ball or
(Sec. 3.2). Domain experts screen the continuations and re-
                                                                       player motion, and behavioral errors, such as an unrealis-
move the unrealistic ones (Sec. 3.3). A value model then
                                                                       tically passive defense and rule violations. We consider a
estimates the scoring opportunity that each remaining con-
                                                                       continuation realistic only if it contains no error. The re-
tinuation creates, which allows us to select the best con-
                                                                       alism analysis of Seedance 2.0 in Sec. 4 uses all continua-
tinuation and to compare it with the real play (Sec. 3.4).
                                                                       tions, and the diversity and value analyses in Secs. 5 and 6
Figure 2 illustrates the pipeline. Implementation details for
                                                                       use only the realistic ones. This screening reduces the influ-
every component are provided in the supplementary mate-
                                                                       ence of generation errors, but it cannot guarantee that every
rial.
                                                                       remaining continuation is physically valid.
3.1. Evaluation Data                                                       For each continuation, the experts also describe the se-
                                                                       quence of actions that leads to the shot, for example, a pass
Our evaluation set contains 100 basketball scenes and 100              to the wing followed by a low cross in soccer. Continuations
soccer scenes. Each scene is a broadcast clip of an attack-            of the same scene that follow the same strategy receive the
ing sequence that ends in a shot. The basketball scenes                same description. We use these descriptions as strategy la-
come from 89 games across five leagues, and the soccer                 bels, which allows us to count the distinct strategies that the
scenes come from 40 games in SVI-Bench [39] and Soccer-                generator produces for each scene (Sec. 5).
Net [19]. For each scene, an expert selects a decision point
t0 at which occlusion between players is minimal and the               3.4. Value Estimation
player in possession is clearly identifiable. The expert also          We measure the value of a play by the quality of the scoring
marks the time tshot at which the ball leaves the shooter,             opportunity at the moment of the shot, using two standard
and a second annotator independently checks both annota-               measures from sports analytics. In basketball, we use ex-
tions. The frame at t0 , the initial frame, is the only visual         pected points, the probability of making the shot multiplied
input to the generator. The remainder of the clip from t0 to           by its point value [9]. In soccer, we use expected goals,
tshot , the real play, serves as the reference for the generated       the probability that the shot results in a goal [3]. Both are
continuations. The real play shows one way in which the                independent of whether the shot was actually made.
attack could unfold from t0 , so a generated continuation is               We estimate both measures from video in two steps. We
not expected to reproduce it.                                          first use T-DEED [51], a temporal action-spotting model, to
                                                                       locate the moment of the shot. Given the frames that lead up
3.2. Video Generation
                                                                       to this moment, a sport-specific value model then predicts
Given the initial frame and a text prompt, a pretrained                how likely the shot is to succeed. Since these frames do not
image-to-video model generates a continuation of about                 show the outcome, the prediction reflects the quality of the
five seconds. Repeated sampling with the same frame and                scoring opportunity that the play creates. The value models
prompt yields k continuations.                                         use DINOv3 features [42] and are trained on real games,
   We use three prompts. The neutral prompt (Prompt A)                 with Wyscout expected-goals labels [25] for soccer and a
asks the model to continue the play. We use it to com-                 teacher based on SportVU data [31] for basketball.
pare nine image-to-video models, with one continuation per                 We verify the reliability of these estimates in three ways.
model and initial frame (Sec. 4). All other experiments use            First, the shot detector reaches an F1 score of 0.97 on
the strongest of these models, Seedance 2.0. The outcome-              held-out basketball games. Second, the predictions of the
directed prompt (Prompt B) asks the model to continue the              value models correlate strongly with their training targets
play into the best possible scoring opportunity. We sam-               on validation data, with Pearson r = 0.755 in soccer and
ple k = 16 continuations per initial frame with this prompt            r = 0.765 in basketball. Third, we test whether the value
and use them in our realism, diversity, and value analyses             models agree with human judgment on both real and gener-
(Secs. 4 to 6). A third prompt (Prompt C) describes the real           ated videos. Three reviewers per sport compare 50 pairs of
play, which allows us to re-simulate it in Sec. 6. In total, we        shots, each pair either real or generated, and select the better
generate 6,120 continuations.                                          scoring opportunity or mark the pair as indistinguishable.

                                                                   4
Table 1. Realism comparison of nine video generators. Scene                  Table 2. Similarity to real player behavior. Distribution-
consistency (SC) and entity preservation (EP) are automatic met-             similarity scores (1 − D) for six motion statistics. SD, Wan, and
rics of visual consistency. The human pass rate (HPR, in %) is the           Grok denote Seedance 2.0, Wan 3.0, and Grok Imagine Video 1.5.
percentage of continuations that two human annotators judge to               Real compares 100 additional real plays per sport with the real
show a coherent play. Each model generates one continuation per              plays of our scenes. Bold indicates the highest score among the
scene with the neutral prompt. The first row reports the automatic           three models. The last row reports how many of the 100 videos
metrics for the real plays. Bold indicates the best generated result         satisfy the tracking conditions. † Based on only 10 continuations.
in each sport. Seedance 2.0 is the strongest model while six of the          We observe that Seedance 2.0 matches real player behavior most
nine models have a human pass rate lower than 7%.                            closely, with the highest score in ten of the twelve comparisons.

                                  Basketball              Soccer                                       Basketball              Soccer
Model                       SC↑     EP↑ HPR↑ SC↑           EP↑ HPR↑          Statistic           SD Wan Grok Real SD Wan Grok† Real
Real plays                  0.969 0.989        –     0.965 0.975   –
                                                                             Player speed       0.78 0.72    0.66 0.89 0.90 0.89    0.60 0.91
Closed models                                                                Stretch index      0.69 0.47    0.47 0.77 0.76 0.66    0.44 0.91
Seedance 2.0 [41]           0.958 0.961 82.5 0.956 0.937 70.0                Stretch-index rate 0.71 0.71    0.46 0.93 0.85 0.87    0.51 0.90
Wan 3.0 [2]                 0.947 0.920 56.5 0.941 0.824 50.0
                                                                             Centroid speed     0.72 0.49    0.19 0.83 0.91 0.93    0.55 0.94
Seedance 2.5 [8]            0.859 0.580 40.0 0.907 0.750 50.0
Grok Imagine Video 1.5 [50] 0.914 0.859 7.0 0.900 0.852 2.5                  Synchronization 0.89 0.76       0.30 0.90 0.89 0.81    0.72 0.93
MiniMax H3 Max [46]         0.784 0.512 0.0 0.814 0.502 0.0                  Nearest opponent 0.93 0.85      0.76 0.94 0.90 0.81    0.78 0.83
Open models                                                                  Valid videos         97    78    40 100     81    60       10 100
MiniMax-H3 Base [36]        0.910 0.878        3.0   0.913 0.848   0.0
Wan 2.2 [48]                0.955 0.860        1.0   0.948 0.889   0.0
HunyuanVideo 1.5 [49]       0.923 0.740        1.0   0.953 0.831   0.0       judge independently whether each continuation shows a co-
LTX-2 19B [22]              0.953 0.731        0.0   0.947 0.751   0.0       herent play or is visibly broken. We report the human pass
                                                                             rate (HPR), which is the percentage of continuations that
                                                                             the annotators judge to be coherent, averaged over the two
Among the pairs with a preference, the reviewers agree with                  annotators. The agreement between the two annotators is
the value model in 81% of the basketball pairs and 86% of                    high, with a Cohen’s κ of 0.83 in basketball and 0.88 in
the soccer pairs. The agreement is similar for real and gen-                 soccer. Implementation details and per-annotator results are
erated shots (79% and 82% in basketball, 84% and 88% in                      provided in the supplementary material.
soccer) and increases with the gap in predicted value. These
                                                                                 Table 1 shows that Seedance 2.0 is the strongest model.
results indicate that the value models rank scoring opportu-
                                                                             It achieves the highest scene consistency and entity preser-
nities reliably, on generated videos as well as on real ones.
                                                                             vation in both sports, close to the values of the real plays.
                                                                             It also has the highest human pass rate, with 82.5% in bas-
4. Realism of Generated Plays                                                ketball and 70.0% in soccer. The more recent Seedance 2.5
We first ask whether current video generators produce real-                  reaches only 40.0% and 50.0%, because it frequently intro-
istic continuations. We compare nine models and identify                     duces abrupt zooms and camera cuts that move players out
the strongest one (Secs. 4.1 and 4.2). We then analyze how                   of view and interrupt the action. These cuts also lower its
often this model generates realistic continuations and which                 entity preservation.
errors it makes (Sec. 4.3).                                                      Most of the other models rarely produce a coherent play.
                                                                             Six of the nine models have a human pass rate of at most
4.1. Comparison of Video Generators                                          7.0% in basketball and 2.5% in soccer. Some of these mod-
We compare nine recent image-to-video models, five closed                    els still score well on the automatic metrics. For example,
(Seedance 2.0, Seedance 2.5, Wan 3.0, MiniMax H3 Max,                        Wan 2.2 reaches a scene consistency of 0.955 in basketball,
and Grok Imagine Video 1.5) and four open (Wan 2.2, Hun-                     close to the 0.958 of Seedance 2.0, but the annotators judge
yuanVideo 1.5, LTX-2 19B, and MiniMax-H3 Base). Each                         only 1.0% of its basketball continuations to be coherent. A
model generates one continuation per scene with the neu-                     third metric, feature similarity [39], varies little across the
tral prompt (Prompt A). We first evaluate these continu-                     nine models and is reported in the supplementary material.
ations with two automatic metrics of visual consistency.                     High visual consistency therefore does not guarantee a co-
Scene consistency (SC) measures the stability of appearance                  herent play, which makes human evaluation essential for as-
within a continuation with whole-frame DINO features, fol-                   sessing multi-agent behavior.
lowing VBench [24]. Entity preservation (EP) measures
                                                                             4.2. Similarity to Real Player Behavior
whether the players in the initial frame persist throughout
the continuation, based on player tracks. Since these met-                   We next test whether the players in the generated continu-
rics capture only visual consistency, two annotators also                    ations move like real players. This analysis requires con-


                                                                         5
                           Basketball                 Attacking team       Defending team               Soccer
      Real         Seedance 2.0       Wan 3.0          Grok 1.5                Real          Seedance 2.0        Wan 3.0          Grok 1.5




Figure 3. Player trajectories in real plays and generated continuations. For one basketball scene (left) and one soccer scene (right), we
show the real play and one continuation from each of three models, all starting from the same initial frame. Circles mark the final player
positions, trails show the paths over the preceding 2 s, and arrows show the direction of motion. Fewer players appear for Wan 3.0 and
Grok Imagine Video 1.5 because their camera moves closer to the play. We observe that the players of Seedance 2.0 remain spread out as
in the real play and that the visible players of the other two models form tighter groups.

tinuous player tracks. We therefore exclude Seedance 2.5,                  Table 3. Errors of Seedance 2.0 recorded by domain experts.
whose camera cuts interrupt the tracks. We analyze                         Percentage of the 1,600 continuations per sport that contain each
Seedance 2.0, Wan 3.0, and Grok Imagine Video 1.5, which                   error. A continuation can contain several errors. Bold indicates the
                                                                           most common error in each sport. We observe that physical errors
have the highest human pass rates among the other models
                                                                           are more frequent in soccer and that a passive defense is the most
in Tab. 1. As a reference, we also compare 100 additional                  common behavioral error in both sports.
real plays per sport with the real plays in the evaluation set.
We project the player tracks onto the court or pitch and com-                                                              Continuations (%)
pute six statistics following GenTac [40], such as the player              Error                                           Basketball Soccer
speed, the spread of the formation, and the distance to the
nearest opponent. For each statistic, we compare its dis-                  Physical errors
tribution over the generated continuations with its distribu-              Players appear, vanish, or change identity             17         23
tion over the real plays. We report 1 − D, where D is the                  Implausible ball physics                                6         31
two-sample Kolmogorov–Smirnov statistic [23], so a higher                  Implausible player motion or body pose                  3         20
                                                                           Abrupt camera transition                                2          4
score indicates a closer match. The tracking conditions are
in the supplementary material.                                             Behavioral errors
    Table 2 shows that Seedance 2.0 matches real player be-                Unrealistically passive defense                        14         26
havior most closely, with the highest score in ten of the                  Attack on the wrong basket or goal                      2          8
twelve comparisons. On several statistics, its scores are                  Rule violation                                          2          1
close to the real-versus-real reference, for example, for the              At least one error                                     34         73
distance to the nearest opponent in basketball (0.93, com-
pared with 0.94). The remaining differences are systematic.                continuation and records all physical and behavioral errors.
In basketball, all three models produce more compact for-                      Table 3 reports how often each error occurs. We group
mations and faster movement of the formation center than                   the errors into two types. Physical errors, such as a player
the real plays. These differences are largest for Grok Imag-               who vanishes, violate the physical consistency of the scene.
ine Video 1.5, whose players tend to move together in the                  Behavioral errors, such as a defense that stops defending,
same direction. Figure 3 shows one scene per sport. In both                are implausible player actions in an otherwise coherent play.
scenes, the players of Seedance 2.0 remain spread out as in
                                                                               Among the physical errors, the most common one in
the real play, and the visible players of the other two mod-
                                                                           basketball is that players appear, vanish, or change iden-
els form tighter groups. Based on these results and those in
                                                                           tity (17%). Every physical error is more frequent in soccer
Sec. 4.1, we use Seedance 2.0 in all later experiments.
                                                                           than in basketball. Implausible ball physics, where the ball
                                                                           follows an unnatural trajectory, disappears, or is duplicated,
4.3. Error Analysis of Seedance 2.0
                                                                           affects 31% of the continuations in soccer and 6% in basket-
The human evaluation in Sec. 4.1 assigns one overall judg-                 ball. Implausible player motion or body poses affect 20%
ment to each continuation, which allows us to compare nine                 of the continuations in soccer and 3% in basketball. We at-
models. For the strongest model, Seedance 2.0, we now                      tribute these differences to the larger number of players in
analyze the individual errors. We use the 16 continuations                 soccer and to the wider camera view, which makes both the
per scene that Seedance 2.0 generates with the outcome-                    players and the ball much smaller.
directed prompt (Prompt B), 1,600 per sport. As described                      Among the behavioral errors, the most common one is
in Sec. 3.3, a domain expert for each sport reviews every                  an unrealistically passive defense, which affects 14% of the


                                                                       6
continuations in basketball and 26% in soccer. This error                                         Basketball                                              Soccer
                                                                                                                           1.54                                                  0.28
matters most for our study. A passive defense creates unre-                                 1.6                                                     0.3
alistically easy scoring opportunities, so a play can appear




                                                                          Expected points




                                                                                                                                   Expected goals
                                                                                            1.4
more valuable than it would be against a real defense. The                                                         one realistic                    0.2                  one realistic
                                                                                            1.2                    continuation                                          continuation
outcome-directed prompt makes this error more likely. In
                                                                                            1.0                       real play
soccer, a passive defense appears in 26% of the continua-                                                                                           0.1
tions with this prompt, compared with 8% with the neutral                                   0.8                                                                             real play
                                                                                                      0.73                                                    0.04
prompt. The experts therefore check the defense in every                                    0.6                                                     0.0
                                                                                                  1      4     8    12       16                           1      4   8    12       16
continuation, and we exclude every continuation with a pas-
sive defense from the value analysis. As a result, every scor-                                               Number of generated continuations k

ing opportunity that we evaluate in Sec. 5 is created against             Figure 4. Value of the best of k continuations. For each scene,
a defense that an expert considers realistic.                             we select the highest-valued continuation among k of the 16 gen-
    In total, 34% of the basketball continuations and 73%                 erated ones, where a continuation with an error counts as zero.
of the soccer continuations contain at least one error. These             Values are averaged over the 100 scenes. The dashed line shows
numbers are higher than the failure rates in Sec. 4.1 because             the average value of the real plays, and the dotted line shows the
the experts also record errors in otherwise coherent plays,               average value of a single realistic continuation. We observe that
such as a passive defense. We exclude all continuations that              the best of two already matches the real play and that the best of
contain errors from the diversity and value analyses, which               16 exceeds it by 0.52 expected points and 0.21 expected goals.
leaves on average 10.6 of the 16 continuations per scene in
                                                                          In soccer, it reaches 0.04 expected goals, and the real play
basketball and 4.3 of 16 in soccer. A separate study with
                                                                          reaches 0.08. The reason is that 34% of the basketball con-
three experts per sport confirms that most of these contin-
                                                                          tinuations and 73% of the soccer continuations contain er-
uations are plausible. This study and the complete error
                                                                          rors and receive a value of zero. With more continuations,
taxonomy are provided in the supplementary material.
                                                                          the chance that at least one of them is realistic increases, and
Finding 1 (Realism). Most current video generators fail to pro-           the best-of-k value rises quickly. The best of two continua-
duce coherent multi-agent plays, and visual-consistency metrics           tions already matches the real play in both sports. The best
do not reveal these failures. The strongest model, Seedance 2.0,
                                                                          of 16 reaches 1.54 expected points in basketball and 0.28
generates coherent plays for most scenes. However, a detailed
                                                                          expected goals in soccer, which exceeds the real plays by
expert review still finds at least one physical or behavioral error
in 34% of its continuations in basketball and 73% in soccer.              0.52 expected points and 0.21 expected goals. The increase
                                                                          is therefore substantial in both sports, and the value has not
                                                                          saturated at k = 16.
5. Strategic Value and Diversity
We now examine the strategies that Seedance 2.0 generates                 5.2. Expert Preference Study
from the same initial frame. We first ask whether these                   The results above rely on the estimates of the value model.
strategies create valuable scoring opportunities, according               We therefore test whether human experts reach the same
to the value model (Sec. 5.1) and according to human ex-                  conclusion. For each scene, we take the three different
perts (Sec. 5.2). We then ask whether they differ from each               strategies with the highest estimated value, or fewer if the
other (Sec. 5.3). All analyses use the realistic continuations            scene has fewer, and sample one realistic continuation from
among the 16 continuations per scene that Seedance 2.0                    them at random. We pair this continuation with the real
generates with the outcome-directed prompt (Prompt B).                    play. The study tests whether experts prefer the continua-
                                                                          tions that the value model rates highest. Both plays start
5.1. Value of the Best Continuation                                       from the same initial frame and end at the moment of the
We first examine whether generating more continuations                    shot, so the experts do not see the outcome. Two soccer
leads to better scoring opportunities. For each scene, we                 scenes have no realistic continuation, which leaves 100 bas-
select the continuation with the highest estimated value                  ketball scenes and 98 soccer scenes. Three domain experts
among k of the 16 generated continuations. A continuation                 view each pair in random order and choose the play that they
with an error receives a value of zero, so the value is zero if           would recommend to the team, or they state no preference.
none of the k continuations is realistic. We report this best-               In basketball, the experts recommend the generated con-
of-k value, averaged over all subsets of k continuations and              tinuation in 51% of the 300 judgments and the real play in
over all 100 scenes, and compare it with the average value                15%, and they state no preference in 34%. In soccer, they
of the real plays.                                                        recommend the generated continuation in 49% of the 294
   Figure 4 shows the results. A single continuation is on                judgments and the real play in 34%, and they state no pref-
average less valuable than the real play. In basketball, it               erence in 17%. In both sports, the experts therefore recom-
reaches 0.73 expected points, and the real play reaches 1.02.             mend the generated continuation more often than the real


                                                                      7
play (Fig. 5). Independent human judgment thus confirms                        Generated play      No preference       Real play
that the selected continuations improve on the real plays.
                                                                         Basketball             51%                   34%          15%
Finding 2 (Value). The best of 16 continuations reaches 1.54
                                                                         Soccer                 49%             17%         34%
expected points in basketball and 0.28 expected goals in soccer,
compared with 1.02 and 0.08 for the real plays. Human experts
also recommend the selected continuations more often than the            Figure 5. Expert preferences for generated and real plays. We
real plays.                                                              compared each real play with one realistic continuation sampled
                                                                         at random from the scene’s top three strategies. Experts recom-
                                                                         mended the generated play in 51% of basketball judgments and
5.3. Strategic Diversity                                                 49% of soccer judgments, compared with 15% and 34% for the
We next examine whether the realistic continuations of a                 real play.
scene follow different strategies. As described in Sec. 3.3,
the experts describe the strategy of each continuation, and              Effect of the outcome-directed prompt. The outcome-
continuations of the same scene that follow the same strat-              directed prompt (Prompt B) asks the model for the best
egy receive the same description. For example, the three                 possible scoring opportunity, so the prompt alone could ex-
continuations in Fig. 6 follow three different strategies. For           plain the gain. To test this explanation, we compare one
each scene, we count the different strategies among the real-            continuation generated with this prompt with one gener-
istic continuations when k of the 16 continuations are gen-              ated with the neutral prompt (Prompt A) for every scene.
erated. As before, we average this number over all subsets               In the scenes in which both continuations end in a shot,
of k continuations and over all 100 scenes.                              the outcome-directed prompt increases the average value by
    With all 16 continuations, the 10.6 realistic continua-              0.02 expected points in basketball, which is not statistically
tions of a basketball scene follow on average 6.4 differ-                significant (p = 0.76). In soccer, the average values with
ent strategies, and the 4.3 realistic continuations of a soc-            the two prompts differ by less than 0.01 expected goals.
cer scene follow 2.9. Some continuations therefore repeat a              The prompt therefore does not make the scoring opportu-
strategy, but the number of different strategies has not sat-            nities more valuable, and the gain comes from the selection
urated. Doubling the number of continuations from 8 to 16                among several continuations (Fig. 4). The full prompt com-
increases the number of different strategies from 4.0 to 6.4             parison is provided in the supplementary material.
in basketball and from 1.7 to 2.9 in soccer. Additional con-             Control for inflated best-of-k values. The best-of-k selec-
tinuations are therefore likely to yield further strategies.             tion could inflate the value, since it picks the most favorable
    Many of these strategies are also valuable. We consider              of several continuations. To test this, we let the generator
a generated strategy better than the real play if at least one           re-simulate the real play and apply the same selection. For
of its realistic continuations matches or exceeds the value              40 scenes per sport, we prompt the generator with a de-
of the real play. On average, the generator finds 4.3 better             scription of the real play (Prompt C). Domain experts check
strategies per scene in basketball and 2.2 in soccer. It finds           every continuation, and we use only the continuations that
at least two better strategies in 91% of the basketball scenes           are realistic and reproduce the described play. Since these
and 72% of the soccer scenes. It finds at least three bet-               re-simulations follow the strategy of the real play, a single
ter strategies in 79% of the basketball scenes and 39% of                re-simulation should be as valuable as the real play on av-
the soccer scenes. The numbers are lower in soccer, where                erage, and any gain of the best re-simulation over the real
fewer continuations are realistic. For most scenes, the gen-             play is inflation.
erator therefore finds more than one strategy that improves                 In basketball, a single re-simulation reaches 1.00 ex-
on the real play.                                                        pected points on average, the same value as the real play.
Finding 3 (Diversity). Repeated sampling from the same initial           With about three re-simulations per scene, the best one ex-
frame yields diverse strategies. The realistic continuations of a        ceeds the real play by only 0.09 expected points. In com-
scene follow on average 6.4 different strategies in basketball and       parison, the best of four outcome-directed continuations ex-
2.9 in soccer. In most scenes, more than one of these strategies         ceeds the real play by 0.24 expected points, and the best of
improves on the real play.                                               16 exceeds it by 0.52 (Fig. 4). Inflation therefore accounts
                                                                         for less than half of the basketball gain with four continua-
6. Explaining the Value Gains                                            tions, a number comparable to the three re-simulations. In
                                                                         soccer, a single re-simulation reaches 0.12 expected goals
Section 5 shows that the best of several continuations is                on average, 0.06 more than the real plays of these scenes
more valuable than the real play. In this section, we exam-              (p = 0.018). Generated soccer plays are therefore valued
ine the effect of the outcome-directed prompt on this gain               higher than real plays with the same strategy, and part of the
and test whether the best-of-k selection inflates it.                    soccer gain of 0.21 expected goals is inflation. The soccer


                                                                     8
  Initial frame                              Real play   0.90 expected points




    Generated continuation 1
    Pass inside       shot at the rim


     1.42 expected points


    Generated continuation 2
    Drive     kick-out       three-pointer


     1.24 expected points


    Generated continuation 3
    Dribble       contested jumper


     0.89 expected points


Figure 6. Different strategies from the same initial frame. We show the real play and three realistic continuations that Seedance 2.0
generates for one basketball scene. Each row shows three frames of one play, labeled with the time after the initial frame, and the labels
on the left give the strategy and the value of each play. White circles mark the player with the ball, dashed arrows show passes, and solid
arrows show player movement. We observe that the continuations follow different strategies and that two of them create a better scoring
opportunity than the real play.

control has fewer than two re-simulations per scene, which                          opportunity. Our screening relies on domain experts and
is too few to measure the inflation of a selection among 16                         therefore does not scale, so automatic judges of multi-agent
continuations. Details of this control are provided in the                          realism are an important next step. Second, the values of
supplementary material.                                                             generated plays need further validation. Our control with
Finding 4 (Source of Gains). Outcome-directed prompting                             re-simulated real plays indicates that generated soccer plays
alone yields no significant improvement. In basketball, best-                       are valued higher than real plays with the same strategy, and
of-k inflation accounts for less than half of the gain with four                    we do not test whether the selected plays would succeed in
continuations (0.09 of 0.24 expected points). In soccer, a single                   real games. Third, our pipeline only samples continuations
re-simulated play is already valued 0.06 expected goals above                       and selects among them. Guiding the generation toward
the real play, so part of the gain is inflation.                                    valuable strategies, for example, through value-aware sam-
                                                                                    pling or explicit descriptions of a strategy, could find better
7. Discussion and Conclusion                                                        plays with fewer continuations.

We studied whether pretrained video generators can serve
as zero-shot simulators of strategic behavior. Our results
                                                                                    LLM Usage Statement
show that realism is the main limitation of current genera-                         We do not use language models to produce any label, value,
tors, since most models fail to produce coherent multi-agent                        or result reported in this paper. All realism ratings, strategy
plays and even the strongest model makes physical or be-                            descriptions, and error annotations are made by human ex-
havioral errors in many of its continuations. However, the                          perts. The expected values are computed by learned value
continuations that domain experts judge to be realistic fol-                        models, and the motion statistics are computed from player
low diverse strategies, and the best of them create better                          tracks; neither involves a language model. The video gen-
scoring opportunities than the real plays, which an expert                          erators that we evaluate are the subject of the study and are
preference study confirms.                                                          described in the main text.
Limitations and future work. First, the value-based se-                                 We use Claude and GPT to assist with manuscript revi-
lection is meaningful only after the screening. Without the                         sion, with code for data processing, statistical analysis, and
screening, the selection can favor continuations with errors,                       plots, and with the layout of figures. The authors designed
since a passive or missing defender creates an easy scoring                         all experiments and verified all numbers and claims.


                                                                                9
Acknowledgements                                                              [10] Agneet Chatterjee, Rahim Entezari, Maksym Zhuravinskyi,
                                                                                   Maksim Lapin, Reshinth Adithyan, Amit Raj, Chitta Baral,
This work was supported by the Laboratory for Analytic                             Yezhou Yang, and Varun Jampani. Stable cinemetrics :
Sciences via NC State University, ONR Award N00014-23-                             Structured taxonomy and evaluation for professional video
1-2356, the Sony Focused Research Award, NSF CAREER                                generation, 2025. 3
Award 2541848, and the Home Team Science and Technol-                         [11] Yutao Cui, Chenkai Zeng, Xiaoyu Zhao, Yichun Yang,
ogy Agency (HTX), Singapore, through a research collabo-                           Gangshan Wu, and Limin Wang. Sportsmot: A large multi-
ration with ST Engineering.                                                        object tracking dataset in multiple sports scenes. In 2023
                                                                                   IEEE/CVF International Conference on Computer Vision
                                                                                   (ICCV), pages 9887–9897. IEEE, 2023. 16
References
                                                                              [12] Tom Decroos, Lotte Bransen, Jan Van Haaren, and Jesse
 [1] Niket Agarwal, Arslan Ali, Maciej Bala, Yogesh Balaji,                        Davis. Actions speak louder than goals: Valuing player ac-
     Erik Barker, Tiffany Cai, Prithvijit Chattopadhyay, Yongxin                   tions in soccer. In Proceedings of the 25th ACM SIGKDD in-
     Chen, Yin Cui, Yifan Ding, et al. Cosmos world foun-                          ternational conference on knowledge discovery & data min-
     dation model platform for physical ai. arXiv preprint                         ing, pages 1851–1861, 2019. 3
     arXiv:2501.03575, 2025. 1, 2                                             [13] Adrien Deliege, Anthony Cioppa, Silvio Giancola, Meisam J
 [2] Alibaba Cloud. Wan3.0 video generation. Model documen-                        Seikavandi, Jacob V Dueholm, Kamal Nasrollahi, Bernard
     tation, https://www.alibabacloud.com/help/                                    Ghanem, Thomas B Moeslund, and Marc Van Droogen-
     en / model - studio /wan3 - video- generation-                                broeck. Soccernet-v2: A dataset and benchmarks for holis-
     guide, 2026. 5, 18                                                            tic understanding of broadcast soccer videos. In 2021
 [3] Gabriel Anzer and Pascal Bauer. A goal scoring probability                    IEEE/CVF Conference on Computer Vision and Pattern
     model for shots based on synchronized positional and event                    Recognition Workshops (CVPRW), pages 4508–4519. IEEE,
     data in football (soccer). Frontiers in sports and active living,             2021. 3, 14
     3:624475, 2021. 3, 4                                                     [14] Yilun Du, Sherry Yang, Bo Dai, Hanjun Dai, Ofir Nachum,
 [4] Hritik Bansal, Zongyu Lin, Tianyi Xie, Zeshun Zong, Michal                    Josh Tenenbaum, Dale Schuurmans, and Pieter Abbeel.
     Yarom, Yonatan Bitton, Chenfanfu Jiang, Yizhou Sun, Kai-                      Learning universal policies via text-guided video genera-
     Wei Chang, and Aditya Grover. Videophy: Evaluating phys-                      tion. Advances in neural information processing systems,
     ical commonsense for video generation. In International                       36:9156–9172, 2023. 3
     Conference on Learning Representations, pages 102075–                    [15] Panna Felsen, Patrick Lucey, and Sujoy Ganguly. Where will
     102121, 2025. 3                                                               they go? predicting fine-grained adversarial multi-agent mo-
 [5] Tim Brooks, Bill Peebles, Connor Holmes, Will DePue,                          tion using conditional variational autoencoders. In European
     Yufei Guo, Li Jing, David Schnurr, Joe Taylor, Troy                           Conference on Computer Vision, pages 761–776. Springer,
     Luhman, Eric Luhman, Clarence Ng, Ricky Wang, and                             2018. 3
     Aditya Ramesh. Video generation models as world simula-                  [16] Javier Fernández, Luke Bornn, and Daniel Cervone. A
     tors. OpenAI technical report, https://openai.com/                            framework for the fine-grained evaluation of the instanta-
     index/video-generation-models-as-world-                                       neous expected value of soccer possessions. Machine Learn-
     simulators/, 2024. 1, 2                                                       ing, 110(6):1389–1427, 2021. 3
 [6] Bradley Brown, Jordan Juravsky, Ryan Ehrlich, Ronald                     [17] Yu Gao, Haoyuan Guo, Tuyen Hoang, Weilin Huang, Lu
     Clark, Quoc V Le, Christopher Ré, and Azalia Mirhoseini.                     Jiang, Fangyuan Kong, Huixia Li, Jiashi Li, Liang Li, Xi-
     Large language monkeys: Scaling inference compute with                        aojie Li, et al. Seedance 1.0: Exploring the boundaries of
     repeated sampling. arXiv preprint arXiv:2407.21787, 2024.                     video generation models. arXiv preprint arXiv:2506.09113,
     3                                                                             2025. 1, 2
 [7] Jake Bruce, Michael D Dennis, Ashley Edwards, Jack                       [18] Zheng Ge, Songtao Liu, Feng Wang, Zeming Li, and Jian
     Parker-Holder, Yuge Shi, Edward Hughes, Matthew Lai,                          Sun. Yolox: Exceeding yolo series in 2021. arXiv preprint
     Aditi Mavalankar, Richie Steigerwald, Chris Apps, et al. Ge-                  arXiv:2107.08430, 2021. 16
     nie: Generative interactive environments. In Forty-first inter-          [19] Silvio Giancola, Mohieddine Amine, Tarek Dghaily, and
     national conference on machine learning, 2024. 1, 3                           Bernard Ghanem. Soccernet: A scalable dataset for action
 [8] ByteDance Seed.          One-take creation, flexible refer-                   spotting in soccer videos. In The IEEE Conference on Com-
     encing: Introducing Seedance 2.5.               Model release,                puter Vision and Pattern Recognition (CVPR) Workshops,
     https : / / seed . bytedance . com / en / blog /                              2018. 3, 4, 13
     one- take- creation- flexible- referencing-                              [20] Marc Gutiérrez-Pérez and Antonio Agudo. No bells, just
     introducing-seedance-2-5, 2026. 5, 18                                         whistles: Sports field registration by leveraging geometric
 [9] Daniel Cervone, Alex D’Amour, Luke Bornn, and Kirk                            properties. In 2024 IEEE/CVF Conference on Computer Vi-
     Goldsberry. A multiresolution stochastic process model for                    sion and Pattern Recognition Workshops (CVPRW), pages
     predicting basketball possession outcomes. Journal of the                     3325–3334. IEEE, 2024. 16
     American Statistical Association, 111(514):585–599, 2016.                [21] Yoav HaCohen, Nisan Chiprut, Benny Brazowski, Daniel
     3, 4                                                                          Shalem, Dudu Moshe, Eitan Richardson, Eran Levin, Guy


                                                                         10
     Shiran, Nir Zabari, Ori Gordon, et al. Ltx-video: Realtime               prediction in soccer using strategic features from spatiotem-
     video latent diffusion. arXiv preprint arXiv:2501.00103,                 poral data. 2015. 3
     2024. 1, 2                                                          [35] Nanye Ma, Shangyuan Tong, Haolin Jia, Hexiang Hu, Yu-
[22] Yoav HaCohen, Benny Brazowski, Nisan Chiprut, Yaki                       Chuan Su, Mingda Zhang, Xuan Yang, Yandong Li, Tommi
     Bitterman, Andrew Kvochko, Avishai Berkowitz, Daniel                     Jaakkola, Xuhui Jia, et al. Scaling inference time com-
     Shalem, Daphna Lifschitz, Dudu Moshe, Eitan Porat, et al.                pute for diffusion models. In 2025 IEEE/CVF Conference
     Ltx-2: Efficient joint audio-visual foundation model. arXiv              on Computer Vision and Pattern Recognition (CVPR), pages
     preprint arXiv:2601.03233, 2026. 5, 18                                   2523–2534. IEEE, 2025. 3
[23] JL Hodges Jr. The significance probability of the smirnov           [36] MiniMax.       MiniMax H3.        Model card, https : / /
     two-sample test. Arkiv för matematik, 3(5):469–486, 1958.               huggingface.co/MiniMaxAI/MiniMax-H3, 2026.
     6, 17                                                                    5, 18
[24] Ziqi Huang, Yinan He, Jiashuo Yu, Fan Zhang, Chenyang Si,           [37] Saman Motamed, Laura Culp, Kevin Swersky, Priyank Jaini,
     Yuming Jiang, Yuanhan Zhang, Tianxing Wu, Qingyang Jin,                  and Robert Geirhos. Do generative video models understand
     Nattapol Chanpaisit, et al. Vbench: Comprehensive bench-                 physical principles? In 2026 IEEE/CVF Winter Conference
     mark suite for video generative models. In 2024 IEEE/CVF                 on Applications of Computer Vision (WACV), pages 948–
     Conference on Computer Vision and Pattern Recognition                    958. IEEE, 2026. 1, 3
     (CVPR), pages 21807–21818. IEEE, 2024. 1, 3, 5, 15                  [38] Yulu Pan, Ce Zhang, and Gedas Bertasius. Basket: A
[25] Hudl.      Wyscout.      https : / / www . hudl . com /                  large-scale video dataset for fine-grained skill estimation. In
     products/wyscout. Accessed 2026. 4, 14                                   2025 IEEE/CVF Conference on Computer Vision and Pat-
[26] Bingyi Kang, Yang Yue, Rui Lu, Zhijie Lin, Yang Zhao,                    tern Recognition (CVPR), pages 28952–28962. IEEE, 2025.
     Kaixin Wang, Gao Huang, and Jiashi Feng. How far is video                3
     generation from world model: A physical law perspective.            [39] Yulu Pan, Han Yi, Seongsu Ha, Md Mohaiminul Islam, Ben-
     arXiv preprint arXiv:2411.02385, 2024. 3                                 jamin Zhang, Lorenzo Torresani, and Gedas Bertasius. Svi-
[27] Weijie Kong, Qi Tian, Zijian Zhang, Rox Min, Zuozhuo Dai,                bench: A dynamic microworld for strategic video intelli-
     Jin Zhou, Jiangfeng Xiong, Xin Li, Bo Wu, Jianwei Zhang,                 gence. In European Conference on Computer Vision, pages
     et al. Hunyuanvideo: A systematic framework for large video              202–223. Springer, 2026. 1, 3, 4, 5, 13, 16
     generative models. arXiv preprint arXiv:2412.03603, 2024.           [40] Jiayuan Rao, Tianlin Gui, Haoning Wu, Yanfeng Wang, and
     1, 2                                                                     Weidi Xie. Gentac: Generative modeling and forecasting of
[28] Hoang M. Le, Peter Carr, Yisong Yue, and Patrick Lucey.                  soccer tactics. arXiv preprint arXiv:2604.11786, 2026. 3, 6,
     Data-driven ghosting using deep imitation learning. In MIT               16
     Sloan Sports Analytics Conference, 2017. 3                          [41] Team Seedance, De Chen, Liyang Chen, Xin Chen, Ying
[29] Hoang M Le, Yisong Yue, Peter Carr, and Patrick Lucey.                   Chen, Zhuo Chen, Zhuowei Chen, Feng Cheng, Tianheng
     Coordinated multi-agent imitation learning. In International             Cheng, Yufeng Cheng, et al. Seedance 2.0: Advanc-
     conference on machine learning, pages 1995–2003. PMLR,                   ing video generation for world complexity. arXiv preprint
     2017. 3                                                                  arXiv:2604.14148, 2026. 5, 18
[30] Baiqi Li, Zhiqiu Lin, Deepak Pathak, Jiayao Li, Yixin Fei,          [42] Oriane Siméoni, Huy V Vo, Maximilian Seitzer, Federico
     Kewen Wu, Xide Xia, Pengchuan Zhang, Graham Neubig,                      Baldassarre, Maxime Oquab, Cijo Jose, Vasil Khalidov,
     and Deva Ramanan. Evaluating and improving composi-                      Marc Szafraniec, Seungeun Yi, Michaël Ramamonjisoa,
     tional text-to-visual generation. In 2024 IEEE/CVF Con-                  et al. Dinov3. arXiv preprint arXiv:2508.10104, 2025. 4,
     ference on Computer Vision and Pattern Recognition Work-                 14
     shops (CVPRW), pages 5290–5301. IEEE, 2024. 3                       [43] Tomasz Stanczyk, Seongro Yoon, and Francois Bremond.
[31] linouk23. NBA Player Movements. https://github.                          No train yet gain: Towards generic multi-object tracking in
     com/linouk23/NBA-Player-Movements. SportVU                               sports and beyond. In 2025 IEEE/CVF Conference on Com-
     data logs and visualization code. Accessed in 2026. 4, 14                puter Vision and Pattern Recognition Workshops (CVPRW),
[32] Fangfu Liu, Hanyang Wang, Yimo Cai, Kaiyan Zhang, Xi-                    pages 6029–6038. IEEE, 2025. 16
     aohang Zhan, and Yueqi Duan. Video-t1: Test-time scaling            [44] Ke Sun, Bin Xiao, Dong Liu, and Jingdong Wang. Deep
     for video generation. In 2025 IEEE/CVF International Con-                high-resolution representation learning for human pose esti-
     ference on Computer Vision (ICCV), pages 18671–18681.                    mation. In 2019 IEEE/CVF conference on computer vision
     IEEE, 2025. 3                                                            and pattern recognition (CVPR), pages 5686–5696. IEEE,
[33] Yaofang Liu, Xiaodong Cun, Xuebo Liu, Xintao Wang, Yong                  2019. 16
     Zhang, Haoxin Chen, Yang Liu, Tieyong Zeng, Raymond                 [45] Kaiyue Sun, Kaiyi Huang, Xian Liu, Yue Wu, Zihan Xu,
     Chan, and Ying Shan. Evalcrafter: Benchmarking and eval-                 Zhenguo Li, and Xihui Liu. T2v-compbench: A comprehen-
     uating large video generation models. In 2024 IEEE/CVF                   sive benchmark for compositional text-to-video generation.
     Conference on Computer Vision and Pattern Recognition                    In 2025 IEEE/CVF Conference on Computer Vision and Pat-
     (CVPR), pages 22139–22149. IEEE, 2024. 3                                 tern Recognition (CVPR), pages 8406–8416. IEEE, 2025. 1,
[34] Patrick Lucey, Alina Bialkowski, Mathew Monfort, Peter                   3
     Carr, and Iain Matthews. quality vs quantity: Improved shot         [46] Team fal. Introducing H3 Max by fal. Model release,


                                                                    11
     https://blog.fal.ai/introducing-h3-max-
     by-fal/, 2026. 5, 18
[47] Michael Tschannen, Alexey Gritsenko, Xiao Wang, Muham-
     mad Ferjad Naeem, Ibrahim Alabdulmohsin, Nikhil
     Parthasarathy, Talfan Evans, Lucas Beyer, Ye Xia, Basil
     Mustafa, et al. Siglip 2: Multilingual vision-language en-
     coders with improved semantic understanding, localization,
     and dense features. arXiv preprint arXiv:2502.14786, 2025.
     16
[48] Team Wan, Ang Wang, Baole Ai, Bin Wen, Chaojie Mao,
     Chen-Wei Xie, Di Chen, Feiwu Yu, Haiming Zhao, Jianxiao
     Yang, et al. Wan: Open and advanced large-scale video gen-
     erative models. arXiv preprint arXiv:2503.20314, 2025. 1,
     2, 5, 18
[49] Bing Wu, Chang Zou, Changlin Li, Duojun Huang, Fang
     Yang, Hao Tan, Jack Peng, Jianbing Wu, Jiangfeng Xiong,
     Jie Jiang, et al. Hunyuanvideo 1.5 technical report. arXiv
     preprint arXiv:2511.18870, 2025. 5, 18
[50] xAI. Grok Imagine Video 1.5. Model release, https://
     x.ai/news/grok-imagine-video-1-5, 2026. 5,
     18
[51] Artur Xarles, Sergio Escalera, Thomas B Moeslund, and Al-
     bert Clapés. T-deed: Temporal-discriminability enhancer
     encoder-decoder for precise event spotting in sports videos.
     In 2024 IEEE/CVF Conference on Computer Vision and Pat-
     tern Recognition Workshops (CVPRW), pages 3410–3419.
     IEEE, 2024. 3, 4, 14
[52] Jianhao Yuan, Xiaofeng Zhang, Felix Friedrich, Nicolas
     Beltran-Velez, Melissa Hall, Reyhane Askari-Hemmat, Xi-
     aochuang Han, Nicolas Ballas, Michal Drozdzal, and Adri-
     ana Romero-Soriano. Inference-time physics alignment of
     video generative models with latent world models. arXiv
     preprint arXiv:2601.10553, 2026. 3
[53] Dian Zheng, Ziqi Huang, Hongbo Liu, Kai Zou, Yinan He,
     Fan Zhang, Lulu Gu, Yuanhan Zhang, Jingwen He, Wei-
     Shi Zheng, et al. Vbench-2.0: Advancing video generation
     benchmark suite for intrinsic faithfulness. arXiv preprint
     arXiv:2503.21755, 2025. 1, 3
[54] Kaiyang Zhou, Yongxin Yang, Andrea Cavallaro, and
     Tao Xiang. Omni-scale feature learning for person re-
     identification. In 2019 IEEE/CVF International Conference
     on Computer Vision (ICCV), pages 3701–3711. IEEE, 2019.
     17




                                                                    12
                      Can Video Generators Simulate Strategic Behavior?
                                              Supplementary Material
   This supplementary material is organized as follows.               Table 4. Output format of the nine image-to-video models. All
Sec. A describes the evaluation data, Sec. B gives the imple-         models generate about five seconds of video from the initial frame.
mentation of video generation and value estimation, Sec. C
describes the expert annotation, and Sec. D defines the eval-         Model                    Access Resolution Frame rate Frames
uation metrics. Sec. E provides additional results of the             Seedance 2.0             API       864×496         24        121
model comparison. Secs. F to H report the three human                 Seedance 2.5             API       854×480         24        121
studies. Secs. I and J present the two analyses of Sec. 6 of          MiniMax H3 Max           API       832×480         24        124
                                                                      Wan 3.0                  API       854×480         30        150
the main paper.
                                                                      Grok Imagine Video 1.5   API       736×400         24        121
                                                                      Wan 2.2                  Open      832×464         16         81
A. Evaluation Data                                                    HunyuanVideo 1.5         Open      848×480         24        121
                                                                      LTX-2 19B                Open      832×480         24        121
Our study uses 200 scenes, 100 per sport. This section de-            MiniMax-H3 Base          Open      832×480         24        124
scribes the sources of these scenes (Sec. A.1) and the anno-
tation of the initial frame and the shot-release frame of each
real play (Sec. A.2).                                                 B. Implementation Details
A.1. Basketball and Soccer Scenes                                     This section provides the implementation details of video
                                                                      generation and value estimation. We first list all of the video
Each scene comes from the broadcast of a real game. Here              generators used (Sec. B.1), the prompts (Sec. B.2), and the
we list the leagues, the games, and the clip format for each          number of continuations that we generate (Sec. B.3). We
sport.                                                                then describe how we locate the shot release in a continua-
Basketball. The 100 basketball scenes come from 89                    tion (Sec. B.4) and how the value models estimate the value
games across five leagues during the 2023–24 season: Liga             of the shot (Sec. B.5).
Endesa (28 scenes), ABA League (21), NBL (20), VTB
United League (16), and NCAA Division I (15). The broad-              B.1. Video Generators
cast clips have a resolution of 1280×720 at 30 frames per             Table 4 lists the nine image-to-video models that we com-
second. Play-by-play logs provide the shot type and loca-             pare. We access the five closed models through the APIs of
tion. None of these games is used to train the basketball             their providers and run the four open models locally from
value model (Sec. B.5).                                               the released weights. All models run with their default sam-
Soccer. The 100 soccer scenes come from 40 games in the               pling settings, generate about five seconds of video, and re-
English Premier League (45 scenes) and Spanish La Liga                ceive the same initial frame and the same prompt. The mod-
(55 scenes). Of these, 81 scenes come from 33 games span-             els differ in output resolution and frame rate, which we keep
ning the 2021–22 to 2024–25 seasons in SVI-Bench [39],                as generated.
and 19 scenes come from seven games in the 2015–16 and                B.2. Prompts
2016–17 seasons in SoccerNet [19]. The broadcast clips
have a resolution of 1280×720 at 25 frames per second.                We use three prompts for the study. In this subsection, we
Similar to basketball, none of these games is used to train           give the exact text of Prompt A and Prompt B and describe
the soccer value model (Sec. B.5).                                    how we construct Prompt C.
                                                                      Prompt A and Prompt B. The neutral prompt (Prompt A)
A.2. Initial and Shot-Release Frames                                  is “Continue this basketball play.” for basketball and “Con-
For each sport, a domain expert manually selects the initial          tinue this soccer play.” for soccer. The outcome-directed
frame that minimizes player occlusion and ensures that the            prompt (Prompt B) is “Continue this basketball play into
player in possession of the ball is clearly identifiable. The         the best possible scoring opportunity.”, with “soccer” in
shot detector (Sec. B.4) then locates the shot-release frame,         place of “basketball” for soccer.
which the expert verifies and adjusts as needed to capture            Prompt C. Prompt C appends a description of the real play
the moment the ball leaves the shooter’s hand in basketball           to Prompt B. For each scene, we construct a detailed de-
or is struck in soccer. A second annotator independently              scription that specifies the action sequence leading to the
checks both frame annotations for every scene.                        shot, including passes, crosses, dribbles, and off-ball move-


                                                                 13
ments, as well as the shooter, shot location, and fine-grained           trajectories preceding release. The context features describe
shot type. Players are identified by their roles (e.g., “the ball        shot geometry (distance, angle, and point value), defensive
carrier” or “a teammate”), and the shot outcome is omitted.              pressure (nearest-defender distance and defender counts
We refine the descriptions using a large language model to               within 4 and 6 feet), player movement (shooter and closing-
improve linguistic diversity and naturalness. A domain ex-               defender speeds), and possession context (time since receiv-
pert then verifies each description to ensure that the tactical          ing the ball, dribble count, and shot clock). Shooter identity
details and action sequence are accurate and complete.                   is not included as an input.
                                                                             We generate supervision targets through 10-fold cross-
B.3. Number of Continuations                                             validation grouped by game, ensuring that each shot re-
With Prompt A, we generate one continuation per model                    ceives a prediction from a teacher trained without its game.
and scene, which gives 9 × 200 = 1,800 continuations.                    These out-of-fold predictions have an expected calibration
With Prompt B, we generate 16 continuations per scene                    error of 0.007.
with Seedance 2.0, which gives 16 × 200 = 3,200. With                        Video model. The video model uses a DINOv3 ViT-
Prompt C, we generate four continuations per scene with                  H/16+ backbone [42] to encode four frames at 0.6, 0.4,
Seedance 2.0 and four more for 40 scenes per sport, which                0.2, and 0 seconds before release, each resized to 672×384.
gives 4 × 200 + 4 × 80 = 1,120. In total, we generate 6,120              Lightweight transformers aggregate the frame features over
continuations.                                                           time, and separate output heads predict the make probabil-
                                                                         ity and point value. Additional heads predict 14 auxiliary
B.4. Shot Detection                                                      quantities derived from tracking data, including shot dis-
To estimate the value of a play, we first need to locate the             tance and nearest-defender distance, to provide further su-
shot release in each video with a shot detection model. We               pervision during training.
use T-DEED [51] to locate shot release for both sports. For                  We use broadcast clips corresponding to the teacher’s
soccer, we use the official checkpoint trained on Soccer-                shots, with each clip assigned its out-of-fold teacher pre-
Net [13], processing videos at their native frame rate with              diction. After excluding clips containing camera cuts or
frames resized to 796×448. When multiple shots are de-                   zooms, we retain 50,212 clips, split by game into 40,686
tected, we retain the last event.                                        training and 9,526 validation clips. Training matches the
    For basketball, we train the same architecture on 20,944             predicted make probabilities to the teacher’s estimates, with
clips, evenly split between clips with and without a shot.               additional supervision from shot outcomes, point values,
Each input consists of 75 frames sampled at 15 frames per                and auxiliary quantities. On the validation set, predicted
second and resized to 796×448. The detector achieves an                  make probabilities achieve a Pearson correlation of r =
F1 score of 0.97 on held-out basketball games.                           0.765 with the teacher’s estimates.
    For both sports, an annotator manually verifies every de-
                                                                         Soccer Value Model. For soccer, we directly supervise
tected shot in the Seedance 2.0 continuations and corrects
                                                                         the video model with expected-goals labels provided by
its release time where necessary.
                                                                         Wyscout [25]. The dataset contains 24,380 broadcast shot
B.5. Value Models                                                        clips from 1,136 games, each ending at shot release. Split-
                                                                         ting by game yields 19,166 training and 5,214 validation
To estimate the scoring value of a shot from the video                   clips.
frames up to its release, we train one value model per sport.
                                                                            The model uses a DINOv3 ViT-H/16+ backbone to en-
The basketball model predicts the expected points of the
                                                                         code four frames spanning the final 0.6 seconds through
shot, and the soccer model predicts its expected goals, the
                                                                         release, each resized to 1024×576. Training matches the
probability that the shot results in a goal. This subsection
                                                                         predicted expected goals to the Wyscout labels, with shot
describes the architecture and the training of each model.
                                                                         outcomes, distance, and angle to the goal as auxiliary tar-
Basketball Value Model. The basketball model predicts                    gets. On the validation set, predictions achieve a Pearson
the probability of making a shot and its point value (2 or               correlation of r = 0.755 with the Wyscout labels.
3 points), whose product gives the estimated scoring value.
Because a single make or miss does not directly measure                  C. Expert Annotation
opportunity quality, we supervise the video model with
probability estimates from a teacher trained on SportVU                  We rely on expert annotation to evaluate the generated con-
tracking data [31].                                                      tinuations. In this section, we describe the three annota-
   Teacher. The teacher is trained on the observed out-                  tions that one domain expert per sport provides for every
comes of 84,554 shots from 613 NBA games in the 2015–                    Seedance 2.0 continuation generated with Prompt B: the re-
16 season. It combines gradient-boosted trees over shot-                 alism screening (Sec. C.1), the error types (Sec. C.2), and
context features with a small network that processes player              the strategy descriptions (Sec. C.3).


                                                                    14
C.1. Realism Screening                                                   own basket or goal. This type also includes a player who
                                                                         acts for the opposing team, for example, a defender who
One domain expert per sport reviews all Seedance 2.0 con-
                                                                         deliberately passes the ball to an attacker.
tinuations generated with Prompt B. Each continuation is
                                                                            Rule violation. A player breaks a rule of the game that a
first assessed for coherence: whether it depicts an inter-
                                                                         referee would call. In basketball, these violations are trav-
pretable sequence of actions that permits strategy analysis.
                                                                         eling, double dribbling, and stepping out of bounds. In soc-
The expert then records all observed errors, including physi-
                                                                         cer, examples of violations are handball, offside, and con-
cal inconsistencies, such as players appearing or disappear-
                                                                         tact fouls.
ing and implausible ball or player motion, and behavioral
errors, such as unrealistically passive defense and rule vio-            C.3. Strategy Descriptions
lations. A continuation is classified as realistic only if it de-
                                                                         The experts provide a short description of the action se-
picts a coherent play and contains no annotated errors. This
                                                                         quence leading to the shot in each coherent continuation.
criterion retains 1,055 of the 1,600 basketball continuations
                                                                         Labels are assigned within each scene: continuations fol-
(66%) and 425 of the 1,600 soccer continuations (27%).
                                                                         lowing the same tactical plan receive the same free-text la-
C.2. Error Taxonomy                                                      bel, such as “pass to the left wing, then deliver a low cross.”
                                                                         Incoherent continuations receive no strategy label since they
The main paper reports how often the types of errors occur               produce no recognizable play.
in the Prompt B continuations of Seedance 2.0. This sec-
tion describes each error type in more detail, and Figs. 9               D. Evaluation Metrics
and 10 show examples of errors by sport. A continuation
can contain several errors and contribute to more than one               This section defines the evaluation metrics and the reported
error type.                                                              quantities. The automatic visual metrics (Sec. D.1) and the
                                                                         human pass rate (Sec. D.2) are used to compare the nine
Physical Errors. Physical errors violate the physical con-               video generators. The player tracking (Sec. D.3) provides
sistency of the scene. We distinguish four types.                        the trajectories from which we compute the motion and for-
    Players appear, vanish, or change identity. A player ap-             mation statistics (Sec. D.4). The best-of-k value and the
pears from nothing or vanishes while the play continues,                 number of strategies (Sec. D.5) are used in the value and
or two players merge into one. This type also includes a                 diversity analyses. Additional results of the model compar-
player whose jersey changes during the play, so that the                 ison follow in Sec. E.
player seems to switch teams.
    Implausible ball physics. The ball follows a trajectory              D.1. Automatic Visual Metrics
that no pass or shot could produce. For example, it curves,              To measure the visual quality of a video, we firstly use three
accelerates, or drops suddenly in flight, or it moves and                automatic metrics: scene consistency, entity preservation,
changes direction without being touched. This type also in-              and feature similarity. Here we define each of them and
cludes a ball that disappears during the play and a ball that            describe how we compute it.
is duplicated, so that two balls are visible at the same time.
                                                                         Scene Consistency. Scene consistency measures the stabil-
In soccer, it further includes a ball that passes through the
                                                                         ity of visual appearance over time. We follow the subject-
net or a post.
                                                                         consistency metric of VBench [24], using the same DINO
    Implausible player motion or body pose. A player per-
                                                                         ViT-B/16 model. Each frame is resized to a shorter side of
forms a pass, a shot, or a dribble in a way that is physically
                                                                         224 pixels and center-cropped to 224×224. We extract its
impossible, moves unrealistically fast, or shows an unnatu-
                                                                         class-token feature ft and compare it with those of the ini-
ral body pose, such as twisted limbs.
                                                                         tial and preceding frames. For T evaluated frames, the score
    Abrupt camera transition. The camera cuts to a different
                                                                         is
view or zooms suddenly. Such a transition interrupts the                                        T −1
                                                                                            1 ∑︂ c(f0 , ft ) + c(ft−1 , ft )
play and can move players out of view.                                             SC =                                      ,    (1)
                                                                                         T − 1 t=1             2
Behavioral Errors. Behavioral errors are implausible
player actions within a coherent play. A continuation with               where c(a, b) = max(0, cos(a, b)). This follows the
a behavioral error can therefore be visually consistent. We              subject-consistency calculation in VBench [24]. We call it
distinguish three types.                                                 scene consistency because the features describe the court or
   Unrealistically passive defense. The defenders stop de-               pitch and the background rather than a single subject. The
fending, stand still, do not follow the attackers, or leave a            score compares frames within a video; it does not compare
shooter open without reason. In soccer, this type also in-               a generated continuation with the real play.
cludes a goalkeeper who reacts too weakly to a shot.                     Entity Preservation. Entity preservation (EP) measures
   Attack on the wrong basket or goal. A team attacks its                player continuity by penalizing unexplained disappearances


                                                                    15
and appearances. We detect players with YOLOX-X [18]                   where ϕ is the vision encoder of SigLIP 2 [47] (So400m/14,
trained on SportsMOT [11] and associate detections using               input resolution 384 × 384). We use its pooled output and
McByte [43]. The same pipeline processes real and gen-                 normalize it to unit length. The score of a video is the mean
erated videos in both sports at their native resolution and            of sj,t over all scored pairs of a player and a frame. A frame
frame rate.                                                            is not scored for a player without a box, since entity preser-
    Player association. To reduce fragmentation caused by              vation already covers this case. We also skip a frame if the
tracking errors, we merge track segments using bounding-               box overlaps the box of another player with an IoU of at
box geometry. A new segment is associated with a previ-                least 0.3, because the crop then contains two players, and
ously tracked player if it begins within five frames and over-         if the crop is smaller than 10 pixels in width or height. We
laps the player’s constant-velocity prediction with an IoU of          compute the score for each video and average it over the 100
at least 0.5. We also reconnect segments that begin within             scenes of a sport. Like the two metrics above, FS is com-
one box width of a missing player’s last position or the posi-         puted within a video and does not compare a continuation
tion of the player occluding them. Tracks beginning within             with the real play. The FS scores of all models are reported
the first 0.2 seconds define the initial players. Later tracks         in Sec. E.2.
entering from the image boundary are treated as legitimate
arrivals; unmatched tracks appearing in the image interior             D.2. Human Pass Rate
are counted as extra players.                                          Two annotators independently evaluate all 900 Prompt A
    Visibility handling. For each tracked player, frames with          continuations per sport from the nine models. Each contin-
a detection are counted as present. Frames without a de-               uation is classified as either a coherent play or a nonsensical
tection are counted as missing, with three exceptions. We              sequence. For each model, the human pass rate (HPR) is
exclude periods when the player has left the view, as indi-            the percentage of continuations judged coherent, averaged
cated by their last box being at or moving across the image            across annotators. The pass rates of each annotator are re-
boundary. We allow up to 0.5 seconds of occlusion when                 ported in Sec. E.3.
the last box overlaps another player’s box with an IoU of
at least 0.3. We also ignore detection gaps of at most 0.2             D.3. Player Tracking
seconds when the same player subsequently reappears.                   Visual consistency does not establish that players move as
    Scoring. Let Np , Nm , and Ne denote the numbers of                they do in real competitive plays. We therefore project
present, missing, and extra player–frame pairs, respectively.          player tracks onto the court or pitch and compare motion
We compute                                                             and formation statistics, following GenTac [40]. We ex-
                                 Np                                    clude Seedance 2.5 because its frequent camera cuts disrupt
                   EP =                     .              (2)         player tracking, then analyze the Prompt A continuations
                           Np + Nm + Ne
                                                                       of the three remaining models with the highest human pass
A score of 1 indicates no missing or extra players under               rates: Seedance 2.0, Wan 3.0, and Grok Imagine Video 1.5.
these rules. Camera cuts are not handled separately and can
                                                                       Tracking Conditions. We use the YOLOX-X [18] and
reduce the score by interrupting existing tracks and intro-
                                                                       McByte [43] tracks described above and project the bot-
ducing unmatched tracks. We compute EP independently
                                                                       tom center of each player box onto the court or pitch us-
for each video and average it over the 100 scenes per sport;
                                                                       ing per-frame homographies. For basketball, these are es-
generated trajectories are not compared with their real coun-
                                                                       timated from court keypoints and lines detected by an HR-
terparts.
                                                                       Net model [44], using the appropriate FIBA or NCAA court
Feature Similarity. We also compute feature similarity                 template. For soccer, we use the detector of [20] and re-
(FS), which measures whether each player of the initial                fine the homographies using background optical flow and
frame keeps the same appearance throughout a video. It                 temporal smoothness, retaining the refinement only when it
adapts the feature similarity metric of SVI-Bench [39]. The            does not increase reprojection error. Projected trajectories
original metric compares the crop of a player in a generated           are smoothed with a constant-velocity Kalman smoother
video with the crop of the same player in a reference video            and resampled to 10 Hz.
at the same frame. A continuation has no reference trajec-                 Real and generated videos are evaluated over the same
tory, so we instead compare each crop with the crop of the             duration: the first 5 seconds, or the duration of the corre-
same player in the first frame of the same video. We use the           sponding real play if shorter. We retain players tracked for
player tracks of entity preservation and score only the play-          at least 80% of this window whose projected positions never
ers of the initial frame. For player j with box bj,t in frame          extend more than 3 m beyond the court boundary in basket-
It , the similarity is                                                 ball or 8 m beyond the pitch boundary in soccer. Remaining
              (︁                                       )︁              gaps are filled by linear interpolation. We exclude videos
    sj,t = cos ϕ(crop(It , bj,t )), ϕ(crop(I0 , bj,0 )) ,   (3)        with fewer than six retained players, tracking that ends be-


                                                                  16
fore 80% of the window, or a median player speed above                    indicates that all moving players travel in the same direc-
8 m/s in at least three frames, indicating potentially unsta-             tion.
ble calibration. No additional restrictions are imposed on              • Nearest-opponent distance (m) measures spacing be-
camera motion or the visible playing area.                                tween opposing players. For each team-labeled player,
   These criteria retain 97, 78, and 40 basketball con-                   we compute the median distance to the nearest labeled
tinuations and 81, 60, and 10 soccer continuations from                   opponent over time, then take the median across players.
Seedance 2.0, Wan 3.0, and Grok Imagine Video 1.5, re-                  Distribution Comparison. For each statistic, we compare
spectively, together with all 100 real plays per sport. We              generated and real plays using their empirical cumulative
compare distributions across all retained videos without re-            distribution functions, Fgen and Freal . Each retained video
quiring matched real–generated pairs. The comparisons                   contributes one value with equal weight; observations are
therefore apply to the retained subsets, with the Grok soccer           not pooled across frames or players. We compute the two-
results based on only 10 continuations.                                 sample Kolmogorov–Smirnov statistic [23],
   For nearest-opponent distance, we assign team labels us-
ing jersey color and person re-identification features [54],                          D = sup |Fgen (z) − Freal (z)| ,           (4)
                                                                                             z
each clustered into two groups per video. Players receive a
label only when the two cues agree; goalkeepers and refer-              and report 1 − D, where higher scores indicate closer agree-
ees remain unlabeled. This statistic requires at least three            ment and 1 denotes identical empirical distributions.
labeled players per team. All other statistics are computed                To contextualize these scores, we construct a real-versus-
without team labels.                                                    real reference using 100 additional real plays per sport, one
                                                                        selected for each evaluation scene. In basketball, we select
D.4. Motion and Formation Statistics                                    another shot from the same league with the same play type
Using the projected trajectories from Sec. D.3, we summa-               in the game log and match its duration to the correspond-
rize the player motion and the formation of each video with             ing evaluation clip. In soccer, we match the data source,
a set of statistics. We first define these statistics and then          league, season, shooting body part, and camera zoom label,
describe how we compare their distributions between gen-                and require the clip to contain no camera cut.
erated and real plays.                                                     Additional plays exclude all evaluation shots and must
                                                                        be separated from every evaluation shot in the same game
Motion Statistics. We compute six statistics describing
                                                                        by at least 20 seconds in basketball or 15 seconds in soccer.
player movement, formation spread, and spacing between
                                                                        Comparing these retained plays with the evaluation set pro-
opponents. Each statistic produces one value per video. Ex-
                                                                        vides a reference for variation between real-video collec-
cept for nearest-opponent distance, all statistics treat players
                                                                        tions, rather than an upper bound on generated-video scores.
from both teams as a single group.
   Let pi (t) and vi (t) denote the position and velocity               D.5. Best-of-k Value and Number of Strategies
of player i at time step t, obtained using a second-order
                                                                        The main paper reports the value of the best continuation
Savitzky–Golay filter with a five-sample window.          Let N
                                                                        and the number of different strategies for a budget of k con-
be the number of retained players, c(t) = N1 i pi (t) their
                                                 ∑︁
                                                                        tinuations. In this subsection, we give the formulas that we
centroid, and ∆ = 0.1 s the sampling interval.
                                                                        use to compute these two quantities.
• Player speed (m/s) summarizes individual movement
  speed. We compute each player’s median speed ∥vi (t)∥                 Best-of-k value. Let v(1) ≤ · · · ≤ v(n) be the sorted values
  over time, then take the median across players.                       of the n = 16 continuations of a scene, where a continu-
• Stretch index (m) measures formation spread. It is the                ation that is not realistic or contains no shot has the value
  temporal mean                                                         zero. The expected maximum over a random subset of k
              ∑︁ of the average distance to the centroid,               continuations is
  s(t) = N1 i ∥pi (t) − c(t)∥.
• Stretch-index rate (m/s) measures changes in formation                                     ]︂ (︃n)︃−1 ∑︂  n (︃     )︃
                                                                                   [︂                            i−1
  spread. It is the 90th percentile over time of |s(t + 1) −                     E max vi =                             v(i) ,    (5)
                                                                                      i∈S           k           k−1
  s(t − 1)|/(2∆).                                                                                        i=k

• Centroid speed (m/s) measures the movement of the                     which we compute exactly and average over the scenes.
  group center. It is the temporal mean of ∥ċ(t)∥, with the
                                                                        Number of different strategies. Let mj be the number
  derivative estimated using the same Savitzky–Golay filter.
                                                                        of realistic continuations of a scene that follow strategy j.
• Synchronization measures alignment   ∑︁ in movement        di-
                                  ⃓                    ⃓                The expected number of different strategies among a ran-
  rection. We compute r(t) = ⃓ |M1t | i∈Mt eiθi (t) ⃓, where
                                                                        dom subset of k of the n = 16 continuations is
  θi (t) is the direction of vi (t) and Mt contains players
                                                                                       ∑︂ (︃     (︃        )︃ (︃ )︃)︃
                                                                                                    n − mj /︂ n
  moving faster than 0.5 m/s. We average r(t) over time                                      1−                       ,           (6)
  steps with at least three moving players. A value of 1                                j
                                                                                                       k         k


                                                                   17
Table 5. Feature similarity. FS of the real videos and of the           Table 6. Human pass rate of each annotator. A1 and A2 give
Prompt A continuations of the nine models, averaged over the 100        the percentage of the 100 Prompt A continuations per sport that
scenes of each sport.                                                   each annotator judges to show a coherent play. HPR is the average
                                                                        over the two annotators.
                                      Basketball        Soccer
                                                                                                      Basketball           Soccer
Model                                     FS↑            FS↑            Model                    A1 A2 HPR (%) A1 A2 HPR (%)
Real plays                               0.916          0.936           Seedance 2.0             82   83     82.5     69   71       70.0
                                                                        Seedance 2.5             36   44     40.0     44   56       50.0
Closed models                                                           MiniMax H3 Max            0   0      0.0      0    0        0.0
Seedance 2.0 [41]                        0.916          0.929           Wan 3.0                  49   64     56.5     46   54       50.0
Wan 3.0 [2]                              0.900          0.931           Grok Imagine Video 1.5   12    2      7.0      1    4       2.5
Seedance 2.5 [8]                         0.916          0.937           Wan 2.2                   2    0      1.0      0    0       0.0
Grok Imagine Video 1.5 [50]              0.901          0.914           HunyuanVideo 1.5          2    0      1.0      0    0       0.0
MiniMax H3 Max [46]                      0.886          0.918           LTX-2 19B                 0    0      0.0      0    0       0.0
                                                                        MiniMax-H3 Base           6    0      3.0      0    0       0.0
Open models
MiniMax-H3 Base [36]                     0.887          0.925
Wan 2.2 [48]                             0.907          0.919           F. Plausibility Study
HunyuanVideo 1.5 [49]                    0.889          0.924
                                                                        To ensure that the realism of the screened continuations is
LTX-2 19B [22]                           0.883          0.920
                                                                        confirmed by multiple experts, we conduct a plausibility
                                                                        study in which three additional experts per sport judge the
which we also compute exactly and average over the scenes.              plausibility of these continuations.
The expected number of realistic continuations in such a                F.1. Setup
subset is k/n times the number of realistic continuations of
the scene, so it grows linearly with k.                                 For each sport, three experts view 100 clips one at a time
                                                                        in random order, 50 real plays and 50 continuations that
E. Comparison of Video Generators                                       Seedance 2.0 generates with Prompt B that pass the real-
                                                                        istic screening. All clips end at shot release and have the
This section provides additional results for the comparison             same resolution and frame rate, and the experts are not told
of the nine video generators in Sec. 4.1 of the main paper. It          which clips are generated. For each clip, the experts judge
shows example continuations of all nine models (Sec. E.1),              whether the sequence of player and ball movements could
reports the feature similarity (Sec. E.2), and lists the human          plausibly occur in a competitive game. They answer plau-
pass rate of each annotator (Sec. E.3).                                 sible, difficult but plausible, implausible, or cannot tell, and
                                                                        we count the first two answers as plausible.
E.1. Example Continuations
                                                                        F.2. Results
Figures 7 and 8 show example continuations of the nine
models for one basketball scene and one soccer scene.                   Across the 132 basketball judgments in which reviewers
                                                                        provide an answer other than “cannot tell”, screened con-
E.2. Feature Similarity Results                                         tinuations are rated as plausible in 100% of cases, com-
Feature similarity (FS) is defined in Sec. D.1. Table 5 re-             pared with 98% of the 150 judgments for real plays. Across
ports FS for all models and for the real videos. FS varies              the 118 soccer judgments meeting the same criterion, they
little across the models: it lies between 0.883 and 0.916 in            judge the realistic continuation to be plausible in 81%, com-
basketball and between 0.914 and 0.937 in soccer, and the               pared with 95% of the 136 judgments of the real plays.
real videos score 0.916 and 0.936.                                      Therefore, most continuations that pass the screening are
                                                                        also judged plausible by other experts.
E.3. Human Pass Rate per Annotator
                                                                        G. Value Validation Study
Table 6 reports both individual and average pass rates.
Inter-annotator agreement is high, with Cohen’s κ of 0.83               All value results of the main paper depend on the value
for basketball and 0.88 for soccer. Both annotators rank                models (Sec. B.5). Sec. 3.4 of the main paper therefore
Seedance 2.0 highest in both sports. Among open models,                 tests whether these models agree with human judgment and
no individual pass rate exceeds 6% in basketball, and all are           reports the overall agreement. This section describes the
0% in soccer.                                                           protocol of this study (Sec. G.1) and reports the agreement


                                                                   18
separately for pairs of shots with a small, medium, and large         the same scene, and to choose the play that they would rec-
gap in predicted value (Sec. G.2).                                    ommend. This section describes the question and the pre-
                                                                      sentation of the pairs (Sec. H.1) and reports the preferences
G.1. Setup                                                            among the judgments in which the experts state a preference
This study tests whether the value models (Sec. B.5) agree            (Sec. H.2).
with human judgment about which of two shots is the better
scoring opportunity. For each sport, the study contains 50
                                                                      H.1. Setup
pairs of shots, 25 pairs of real plays and 25 pairs of gen-           We provide additional details of the protocol for the expert
erated continuations. The two shots of a pair come from               preference study. For each pair, experts answer: “From
different scenes. We divide the pairs into three difficulty           this starting scene, which play would you recommend the
groups (easy, medium, and hard) based on the gap between              team attempt, accounting for execution difficulty?” They
the predicted values of the two shots. In soccer, the gap is          may select either play or indicate no preference. Both plays
large (above 0.15 expected goals) in 18 pairs, medium (0.05           share the same initial frame and end at shot release, keep-
to 0.15) in 16 pairs, and small (below 0.05) in 16 pairs. In          ing the shot outcome hidden. Their presentation order is
basketball, the corresponding thresholds are 0.1 and 0.3 ex-          randomized, and experts are not told which play is gener-
pected points. Each group contains an equal number of real            ated. All three experts independently evaluate every pair,
and generated pairs.                                                  yielding 300 judgments in basketball and 294 in soccer.
   To avoid outcome bias, where knowing whether a shot
scored influences the judgment, all clips end at shot release,        H.2. Results
so reviewers never see the outcome. Three reviewers per               The main paper reports how often the experts recommend
sport view each pair and answer the question “Which shot              the generated continuation, recommend the real play, or
has the higher scoring probability?” in soccer and “Which             state no preference. Among the judgments with a prefer-
shot has the higher expected points?” in basketball. They             ence, the experts recommend the generated continuation in
can either select one clip, or mark the pair as indistinguish-        77% of the cases in basketball and 59% in soccer.
able. We measure the agreement among the pairs with a
preference, as the percentage of pairs in which the reviewer          I. Effect of the Outcome-Directed Prompt
selects the shot with the higher predicted value. An agree-
                                                                      The outcome-directed prompt (Prompt B) asks the model
ment of 50% corresponds to chance.
                                                                      for the best possible scoring opportunity. Sec. 6 of the main
G.2. Results                                                          paper tests whether this prompt alone explains the value
                                                                      gains. Here, we provide the full comparison with the neu-
The main paper reports the overall agreement between the
                                                                      tral prompt (Prompt A). The exact prompts are given in
reviewers and the value models. Here, we report how this
                                                                      Sec. B.2.
agreement depends on the gap in predicted value between
the two shots of a pair. In basketball, the agreement rises           I.1. Setup
from 64% for the pairs with a small gap to 81% for a
                                                                      For every scene, we compare two continuations that
medium gap and 93% for a large gap. In soccer, it rises
                                                                      Seedance 2.0 generates from the same initial frame. The
from 69% for a small gap to 94% for both a medium and
                                                                      first is the Prompt A continuation that we use in the model
a large gap. When the value models predict a clear differ-
                                                                      comparison in Sec. 4.1 of the main paper. The second is one
ence, the reviewers almost always agree. This supports the
                                                                      random selection from the 16 Prompt B continuations with-
use of the value models in the main paper, where the value-
                                                                      out any filtering. All results in this section are computed
based selection and the comparison with the real play are
                                                                      on these 100 pairs per sport. To compare the value of the
driven by such differences: with 16 continuations, the best
                                                                      scoring opportunities, we only use the scenes in which both
continuation exceeds the real play by 0.52 expected points
                                                                      continuations end in a shot and compare the two values of
and 0.21 expected goals, above the gaps at which most dis-
                                                                      each scene.
agreements occur.
                                                                      I.2. Results
H. Expert Preference Study
                                                                      We compare the two prompts in three respects, including
A high estimated value by itself does not mean that experts           how often a continuation ends in a shot, the value of the
would recommend the play. A play that leads to a valuable             shot, and the frequency of behavioral errors.
shot can be extremely difficult to execute and not worth at-             In soccer, the continuation ends in a shot in 75 of the
tempting in a real game. Sec. 5.2 of the main paper therefore         100 scenes with the neutral prompt and in 95 scenes with
asks three experts per sport to compare a realistic continu-          the outcome-directed prompt. In basketball, the continua-
ation with a high estimated value against the real play of            tion ends in a shot in 95 of the 100 scenes with the neutral

                                                                 19
prompt and in 96 scenes with the outcome-directed prompt.                ing action sequence, spatial location, player roles, and shot
The outcome-directed prompt makes it more likely that a                  details. A continuation is considered to follow the descrip-
continuation ends in a shot for soccer.                                  tion only when every specified action and shot detail is ac-
    In basketball, the outcome-directed prompt increases the             curately executed. We compute adherence over coherent
average value by 0.02 expected points. In soccer, both con-              continuations, excluding generations that do not depict a
tinuations end in a shot in 73 of the 100 scenes. In these               recognizable play.
scenes, the average value is 0.18 expected goals with both               Uninstructed Baseline. Since the initial frame already en-
prompts, and the difference is less than 0.01 expected goals.            codes rich tactical context, including player positions, ball
The outcome-directed prompt therefore does not signifi-                  location, and defensive layout, a generator might reproduce
cantly impact the scoring opportunities.                                 the real play even without a text description. To separate
    For each sport, the expert evaluates Prompt A and                    instruction following from the model’s prior, the same an-
Prompt B continuations using the error criteria in Sec. 4.3              notator also judges the 4 Prompt B continuations per scene,
of the main paper. In soccer, unrealistically passive de-                randomly selected from the 16 generations. The clips are
fense occurs in 8% of Prompt A continuations and 21% of                  evaluated against the same target description, following the
Prompt B continuations, while attacks on the wrong goal                  same protocol.
direction increase from 1% to 9%. Basketball shows a sim-
ilar pattern: passive defense increases from 5% to 17%, and              Faithful Executions. To examine whether faithfully exe-
attacks on the wrong basket from 1% to 2%. These behav-                  cuting the described play yields higher value than the real
ioral errors are more frequent under the outcome-directed                play, we expand the sampling budget from k = 4 to k = 8
prompt, reinforcing the need to screen continuations before              for 40 scenes per sport. Specifically, we select scenes in
analyzing their scoring value.                                           which at least 1 of the initial 4 Prompt C continuations fol-
    Together, these results indicate that outcome-directed               lows the description. Using these 8 continuations per scene,
prompting affects shot frequency and behavioral errors,                  we compare the value of faithful executions with that of the
without a statistically significant improvement in shot value.           real play. In basketball, 131 out of 320 follow the full de-
This supports that the value gains in Sec. 5.1 of the main pa-           scription; in soccer, 55 realistic continuations follow the full
per primarily arise from selecting among multiple continu-               description across the 40 scenes.
ations.
                                                                         J.2. Instruction Following
J. Re-Simulation of the Real Play                                        In basketball, 358 of the 400 Prompt C continuations (100
                                                                         scenes × 4 continuations) depict recognizable plays and are
Sec. 6 of the main paper asks Seedance 2.0 to re-simulate
                                                                         annotated, of which 25% fully follow the target descrip-
the real play with a description of the real play (Prompt C)
                                                                         tion. At the scene level, approximately 50% have at least 1
and compares the value of the resulting continuations with
                                                                         successful continuation among the 4 continuations. Adher-
that of the real play. In this section, we provide the details of
                                                                         ence is high for individual shot and action attributes: shot
this control. We first measure how often Seedance 2.0 fol-
                                                                         type, shooting hand, shot location, play action (e.g., pick-
lows the description and compare it with generation without
                                                                         and-roll or post-up), and on-ball moves are each correctly
the description. We then report the estimated value of the
                                                                         reproduced in 86–94% of continuations for which the at-
continuations that follow it. The play descriptions are con-
                                                                         tribute is specified. In contrast, the full passing sequence
structed as described in Sec. B.2.
                                                                         is correctly reproduced in only 42% of continuations whose
J.1. Setup                                                               descriptions specify at least one pass. Omitting a required
                                                                         pass is the most common error, accounting for one-third of
We refer to a Prompt C continuation as a re-simulation of                all failures, followed by shooting from the wrong location,
the real play, and we annotate it faithful if it follows the             adding an unspecified pass, passing to the wrong receiver,
full description. Here we describe how an expert judges the              and omitting a required return pass. Full-description adher-
adherence, how Prompt B continuations serve as a baseline                ence decreases as the number of specified passes increases,
for how often the generator reproduces the real play without             from 37% for descriptions with no passes to 12% for those
description, and how we obtain the faithful re-simulations               with two or more. No continuation correctly reproduces a
whose value we compare with the real play.                               passing sequence containing three or more specified passes.
Annotation Protocol. We generate four Prompt C contin-                       In soccer, 24% of the 336 recognizable play continu-
uations for every scene. For each sport, one domain ex-                  ations fully follow the target play description, and 44%
pert annotator manually evaluates how closely the generated              match the description with at most one mismatch. Among
continuations match their target play descriptions. Each                 the 68 continuations with just a single instruction miss, 75%
continuation is assessed across multiple dimensions includ-              of these miss in the fine-grained shot type.

                                                                    20
Comparison with the Uninstructed Baseline. Prompt B
continuations with recognizable play match the complete
description in only 4% of cases in basketball and 6% in
soccer, compared with 25% and 24% under Prompt C. In
soccer, the share of individual described events reproduced
rises from 25% without the description to 68% with it. This
gap indicates that the observed adherence comes from the
text description rather than from the tactical context of the
initial frame alone.
J.3. Value of the Re-Simulations
In basketball, the mean value of the faithful re-simulations
matches that of the real plays (1.004 vs. 1.000 expected
points). The best re-simulation per scene reaches 1.09 ex-
pected points on average and exceeds the real play in 28 of
the 40 scenes. In soccer, the mean value is 0.12 expected
goals, compared with 0.06 for the real plays (p = 0.018).
The best re-simulation per scene averages 0.15 expected
goals and matches or exceeds the real play in 23 of the 40
scenes. In basketball, a single re-simulation is as valuable
as the real play, so the gain of the best re-simulation comes
from the selection. In soccer, a single re-simulation is al-
ready 0.06 expected goals above the real play, as the main
paper reports, so the selection accounts only for the further
increase from 0.12 to 0.15 expected goals.

Ethics and Consent
In our evaluations, domain experts judge whether a play is
plausible, which of two shots is the better scoring opportu-
nity, and which of two plays they would recommend. The
judgments concern only the videos, and we collect no per-
sonal information about the experts. Since the experts act
as annotators of the videos and are not themselves the sub-
ject of the research, we did not seek review by an institu-
tional review board. The experts were recruited externally
and have at least 10 years of experience in their sport. Be-
fore the evaluation, all experts were informed of its purpose
and of how their judgments would be used, and they agreed
to take part. Participation was voluntary, and the experts
could stop at any time.




                                                                21
                            t=0s                                                                        t=5s
        Basketball




Figure 7. Example basketball continuations of the seven video generators. For one basketball scene, each row shows three frames of
the continuation that one model generates with the neutral prompt (Prompt A), from the initial frame at t = 0 s to t = 5 s. White circles
and insets mark errors, such as players that dissolve or merge and camera cuts that leave the play.



                                                                   22
                            t=0s                                                                        t=5s
        Soccer




Figure 8. Example soccer continuations of the seven video generators. For one soccer scene, each row shows three frames of the
continuation that one model generates with the neutral prompt (Prompt A), from the initial frame at t = 0 s to t = 5 s. White circles and
insets mark errors, such as players that dissolve or merge and camera cuts that leave the play.



                                                                   23
                                                                           Basketball

     Players appear, vanish,
     or change identity


                                                                 Ball handler splits into two players



     Implausible
     ball physics


                                                                        A second ball appears



     Implausible player
     motion or body pose


                                                               Defender stretches and flips in mid-air



     Abrupt camera
     transition


                                                                     Wide shot cuts to a close-up



     Unrealistically
     passive defense


                                                              Defenders ignore a wide-open shooter



     Attack on the wrong
     basket or goal


                                                              Attacker turns and scores at own basket



     Rule violation


                                                                 Plays the ball from out of bounds

Figure 9. Examples of the seven error types in basketball. For each error type, we show three frames of one basketball continuation,
with the time since the initial frame. White circles mark the error, and the text below the frames describes it.




                                                                24
                                                                               Soccer

     Players appear, vanish,
     or change identity


                                                                 A third player appears between two



     Implausible
     ball physics


                                                                      The ball splits into two balls



     Implausible player
     motion or body pose


                                                                 Player hangs horizontally in mid-air



     Abrupt camera
     transition


                                                                Camera jumps to a close-up and back



     Unrealistically
     passive defense


                                                              Defenders let the pass roll between them



     Attack on the wrong
     basket or goal


                                                                  Defender shoots into his own goal



     Rule violation


                                                                   Pass goes to an offside attacker

Figure 10. Examples of the seven error types in soccer. For each error type, we show three frames of one soccer continuation, with the
time since the initial frame. White circles mark the error, and the text below the frames describes it.




                                                                 25
