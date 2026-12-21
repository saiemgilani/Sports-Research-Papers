<!-- source: library/preprints/arXiv/2026/2026 - CourtNet From Basketball Broadcast to Tactic Recognition - Hu et al.pdf -->
<!-- item: https://arxiv.org/abs/2612.25695 -->
<!-- authors: Yirong Hu, Jiayuan Rao, Yu Zhang, Zhenhua Zhao, Jihao Long, Wei Hu -->
<!-- machine conversion from the stored PDF via pdftotext, 2026-12-21; equations, tables and figures are NOT preserved - consult the PDF for those -->

# CourtNet: From Basketball Broadcast to Tactic Recognition

                                                                                           CourtNet: From Basketball Broadcast to Tactic Recognition
                                                                             Yirong Hu1                                                           Jiayuan Rao2                                            Yu Zhang2               Zhenhua Zhao1,3                            Jihao Long3                             Wei Hu3
                                                                                                                                                                           1                            2
                                                                                                                                                                                 Peking University        Shanghai Jiao Tong University
                                                                                                                                                                           3
                                                                                                                                                                                 Institute for Advanced Algorithms Research, Shanghai


                                                  Basketball Broadcast Video                                                                                                                                                                                                            Game State Reconstruction
                                                                                                                                                                                                                                                                             32

                                                                                                                                                                                                                                                                                                      10


                                                                                                             MIN 32                                                                                                                                                           55
arXiv:2612.25695v1 [cs.CV] 16 Dec 2026




                                                                                                         NYK 55
                                                                                                                                                  MIN 10
                                                                                                                                                                                                                                                                                             4
                                                  MIN 32
                                                  NYK 55           NYK 4

                                                                      NYK 1
                                                                              MIN 10



                                                                                           NYK 13
                                                                                                                      NYK 1

                                                                                                                          NYK 5MIN 11
                                                                                                                                        NYK 4




                                                                                                                                                                       NYK 55
                                                                                                                                                                                   MIN 32
                                                                                                                                                                                                                          CourtNet-GSR
                                                                              MIN 11                                                                                  MINNYK
                                                                                                                                                                          11 1
                                                                                                                                         MIN 12             NYK 5                     NYK 4
                                         NYK 13            NYK 5                 MIN 6
                                                                                                                                                  MIN 12     NYK 13
                                                                     MIN 6
                                                                                                                                                                                                                                                                                         1
                                                                                                                                                           MIN 6
                                                                                                                                                                                                                                                                                          5      11
                                                                                                                                                                                                                                                                                   13
                                                                                                                                                                                                                                                                                                 12
                                                                                                                                                                                                                                                                                   6




                                                                                                                                                                                                                          CourtNet                                                                CourtNet-Tactic

                                                  Tactic Recognition
                                                                                           3.20 s                                                                                                        5.90 s                                          6.60 s                                                       9.80 s


                                                                                                                                                  Pass                                                                Handoff                               On-ball screen                                                            Shot
                                                                                                                                                                                              NYK #1                                           MIN #11

                                                                                                    11
                                                                                                                                                                                                                                          NYK #1                    NYK #5


                                                                                                                                                                                                          11
                                                                                                                                                                                                               12                                           12
                                                                                                                                                                                                NYK #5                                                                                                     12
                                                                                       6




                                                  #6 McLaughlin                                                                   #11 Reid                                        #11 Reid                          #12 Prince          #11 Reid                  #12 Prince                                    #12 Taurean Prince


                                                                                                                                                                                                                                 MIN     NYK              History            Screen                        Handoff      Pass         Shot    Ball

                                         Figure 1. Basketball game state reconstruction and tactic recognition. CourtNet estimates 2D player and 3D ball trajectories from
                                         broadcast video. A completion model fills gaps in these trajectories. CourtNet-Tactic uses the trajectories before completion to identify
                                         passes, handoffs, on-ball screens, shots, and the players involved.

                                                                                                                                         Abstract                                                                                      GSR task, CourtNet-GSR achieves 66.1 GS-HOTA com-
                                                                                                                                                                                                                                       pared with 50.9 for previous baseline. On reconstructed
                                         Reconstructing player and ball trajectories from broad-                                                                                                                                       trajectories, CourtNet-Tactic achieves micro-F1 scores of
                                         cast video provides a spatial representation of basketball                                                                                                                                    61.9 for tactical event recognition. Taken together, this work
                                         games for motion analysis and tactical reasoning. Yet                                                                                                                                         establishes a task-driven foundation for basketball tactical
                                         camera changes and occlusions leave incomplete observa-                                                                                                                                       analysis from broadcast video and provides it with strong
                                         tions of play. In this work, we study two tasks, basketball                                                                                                                                   automatic pipelines.
                                         game state reconstruction (GSR) and tactic recognition,
                                         and introduce CourtBench to support their evaluation. Its                                                                                                                                     1. Introduction
                                         GSR part pairs broadcast clips with player–ball trajecto-
                                         ries across 98 games, while its tactical part assesses recog-                                                                                                                                 Player movement and ball motion provide the spatial basis
                                         nition of tactics from game states. We propose CourtNet                                                                                                                                       for understanding basketball games, from individual actions
                                         to recover these states and analyze tactical interactions.                                                                                                                                    to coordinated team behavior. Recovering these trajecto-
                                                                                                                                                                                                                                       ries from broadcast video would make spatial analysis pos-
                                         CourtNet-GSR combines visual reconstruction and trajec-
                                                                                                                                                                                                                                       sible without dedicated tracking cameras and support the
                                         tory completion to estimate identity-consistent 2D player
                                         positions and 3D ball positions, while CourtNet-Tactic uses                                                                                                                                   study of spacing, movement, and tactical interactions. Prior
                                         the recovered trajectories for tactic recognition. For the                                                                                                                                    work has investigated player tracking and calibration [13],


                                                                                                                                                                                                                                 1
3D ball reconstruction [2], and in soccer, prior work has                To summarize, we make the following contributions in
focused on game state reconstruction [23] to retrieve trajec-        this paper: (i) we define basketball game state reconstruc-
tories from broadcast video. In basketball broadcast, how-           tion and tactic recognition, and introduce CourtBench with
ever, these trajectories must be recovered under frequent oc-        a GSR dataset and benchmarks for evaluating game states
clusions and camera changes, while preserving player iden-           and their use in tactical analysis; (ii) we propose CourtNet,
tities and the ball’s motion above the court. Also, players          with CourtNet-GSR reconstructing player and ball trajec-
may leave the field of view, and camera cuts can interrupt           tories and CourtNet-Tactic identifying tactical events, their
observations of an ongoing play. As a result, a useful rep-          timing, and participants from these trajectories; and (iii) we
resentation must therefore recover both visible states and           evaluate both tasks through player and ball reconstruction
missing trajectories to describe play.                               comparisons, trajectory completion ablations, and tactic
    In this work, we define two tasks for basketball broadcast       recognition experiments, assessing spatial accuracy, iden-
analysis: (1) Game state reconstruction (GSR) recovers               tity consistency, recovery from missing observations, and
identity-consistent 2D player and 3D ball trajectories in a          event and participant recognition.
shared court coordinate system across camera views. Ball
height captures motion beyond the court plane. (2) Tactic            2. Related Work
recognition identifies events and their participants from re-        Player and Ball Tracking in Broadcast Sports. Occlu-
covered states, including passes, handoffs, on-ball screens,
                                                                     sions, rapid motion, and camera cuts make tracking diffi-
and shots. To develop and evaluate these tasks, we intro-
                                                                     cult in sports broadcasts [5, 6]. Prior work combines cam-
duce CourtBench. Its GSR dataset CourtBench-GSR pairs
                                                                     era calibration with player tracking [13] or uses learned
broadcast video with SportVU trajectories [14], comprising
                                                                     identification to improve association [6, 29]. DeepSport-
6,231 usable clips from 98 games with game-disjoint train-           Lab [9] integrates ball detection, player segmentation, and
ing, validation, and test sets. The benchmark measures spa-          pose estimation, while physics-based methods reconstruct
tial accuracy, identity consistency, and coverage across vis-
                                                                     3D basketball trajectories [2]. Fewer studies address player
ible and missing views. Its tactic benchmark CourtBench-
                                                                     identification and 3D ball reconstruction jointly. We com-
Tactic contains 392 plays from two additional NBA games,
                                                                     bine jersey-based association with spatiotemporal visual
with 1,310 annotated events, and assesses tactic recognition         features for joint player and ball reconstruction.
and participant identification from recovered states.                Sports Game State Reconstruction. GSR recovers ath-
    We further propose CourtNet as a baseline for                    lete identities and spatial positions from broadcast video.
basketball game state reconstruction and trajectory-based            SoccerNet-GSR [23] formalized the task with GS-HOTA
tactical analysis. CourtNet-GSR reconstructs identity-               and an end-to-end baseline. Calibration and association
consistent 2D player trajectories (X, Y) and 3D ball trajec-         methods improve localization under changing views [4, 10,
tories (X, Y, Z) using visual observations, temporal infor-          16, 26]. In basketball, BASKET [18] studies fine-grained
mation, and player interactions. A separately trained condi-         skill estimation at scale. Most GSR methods focus on
tional diffusion module completes missing positions while            2D localization. We jointly recover 2D player trajectories
retaining observed coordinates and identities. CourtNet-             with consistent identities and 3D ball trajectories, including
Tactic uses the recovered trajectories to identify tactical          during gaps in the broadcast view.
events, their timing, and participating players. As shown            Trajectory Modeling and Completion. Trajectory com-
in Figure 1, CourtNet transforms basketball broadcasts into          pletion recovers missing observations using temporal con-
game states and tactical event descriptions, supporting both         text and agent interactions [3, 7, 25]. Building on diffu-
trajectory reconstruction and tactic recognition.                    sion models [12], U2Diff [1] unifies forecasting and com-
    On 541 held-out clips in CourtBench-GSR, CourtNet                pletion, while UniMTD [27] uses masked diffusion for re-
improves GS-HOTA from 50.9 to 66.1 over RF-DETR-H                    covery. GenTac [20] incorporates tactical semantics into
when the court is visible, using the same input player tracks.       multi-player generation, and Min-SNR weighting [11] im-
Completing missing trajectories raises GS-HOTA across                proves diffusion training efficiency. Most studies of tra-
entire clips from 61.6 to 62.5 and achieves 38.0 when the            jectory completion assume that agent identities and ob-
broadcast switches away from the court. Further compar-              served positions are already available. We integrate con-
isons examine motion priors, data augmentation, and model            ditional completion into video-based GSR, where visual lo-
capacity. On CourtBench-Tactic, our rule-based branch                calization and identity association introduce errors into the
achieves 61.9 micro-F1 for recognizing tactical events and           observed trajectories.
50.5 when correct participant identities are also required
(Table 7), demonstrating the potential of reconstructed tra-
jectories for tactical analysis and the remaining challenge of
identifying who participates in each event.


                                                                 2
3. Task Specification                                                   Table 1. CourtBench-GSR dataset statistics. Training, valida-
                                                                        tion, and test games are disjoint.
We study game state reconstruction (GSR) and tactic recog-
nition from basketball broadcasts. Figure 1 illustrates their           Split           # Games         # clips      # Duration (hour)
inputs and outputs.                                                     Train              79           5,091               24.03
3.1. Basketball Game State Reconstruction                               Validation         10            599                2.815
                                                                        Test                9            541                2.518
Given a monocular broadcast video represented by frames
V = {It }Tt=1 , GSR produces frame-aligned trajectories for             Total              98           6,231               29.37
the players and the ball. The player output is
                                                                        Table 2. CourtBench-Tactic evaluation statistics. Per-category
                                                         N              clip and event counts; a clip may contain multiple tactic types.
  P = {(idi , {(Xi,t , Yi,t )}t∈Ti , teami , numberi )}i=1
                                                         p
                                                           ,
                                                                        Shot attempts are split by scoring range.
where idi is a temporally consistent predicted identity,
                                                                        Category                           # Clips             # Events
(Xi,t , Yi,t ) is the 2D court position of player i at frame t,
and teami and numberi denote the player’s team and jersey               On-ball screen                       127                    139
number when available. The ball output is                               Hand-off                              86                     94
                                                                        Pass                                 315                    709
                   B = {(Xt , Yt , Zt )}t∈Tb ,                          Two-point shot attempt               177                    192
                                                                        Three-point shot attempt             173                    176
where (Xt , Yt , Zt ) is the ball’s 3D court position and Zt is
its height above the court. All coordinates are expressed in            cover 632 games from the 2015-2016 NBA season. We col-
meters and aligned with the input video frames. Positions or            lected broadcast footage for 98 games, with a frame rate of
identity attributes may remain unknown, for example during              25 fps and a resolution of 1280 × 720 pixels.
occlusions or non-court views.
                                                                        Data Curation. We curate the data in two steps. The
3.2. Tactic Recognition                                                 Supplementary Materials describe each step in detail.
Given a broadcast video clip of a single basketball play, the           (1) Temporal alignment. We align broadcast videos with
tactic recognition task is to predict a set of tactical events,         SportVU trajectories using a coarse-to-fine procedure. We
                                                                        first sample videos at 2 fps and use PaddleOCR [8] to read
                 E = {(cj , [sj , ej ], Pj )}N
                                             j=1 ,
                                              e                         the game clock in the broadcast scorebug, matching these
                                                                        readings to SportVU records for an initial alignment. We
where Ne is the number of predicted events, cj is the event             then refine the temporal offset by comparing the motion
type, and [sj , ej ] gives the event’s start and end times within       of automatically associated players across the two sources
the clip. Pj maps each participant role for event j to a pre-           while accounting for camera movement. We adjust the off-
dicted player identity (e.g., passer and receiver for a pass).          set only when motion estimates consistently support the
We consider four event types: pass, dribble handoff, on-ball            correction. Otherwise, we retain the initial alignment.
screen, and shot.                                                       (2) Clip selection and quality control. We select offensive
                                                                        sequences in which the ball moves from one baseline across
4. Dataset and Benchmark                                                midcourt into the opposite half, using shot-clock resets as
CourtBench supports training and evaluation for basketball              approximate endpoints. Without shot-clock data, we use
GSR (Section 4.1) and evaluation for tactic recognition                 ball movement toward the opposite basket. We check trajec-
(Section 4.2).                                                          tory continuity, clock consistency, player counts, and tem-
                                                                        poral coverage, excluding clips with unreliable timestamp
4.1. Basketball Game State Reconstruction                               alignment, inconsistent camera and player motion, or valid
CourtBench-GSR provides paired video and trajectory data.               camera coverage regions containing no SportVU players.
We split the data by game and evaluate reconstruction on                Statistics and Evaluation. Table 1 lists 6,231 usable clips
held-out games.                                                         from 98 games with game-disjoint training, validation, and
Data Source. We constructed our dataset by pairing NBA                  test sets. To ensure reliable evaluation, we manually re-
broadcast footage with SportVU tracking data [14]. The                  viewed all 541 test samples to verify the temporal align-
broadcasts provide the visual input for game state recon-               ment between the videos and SportVU trajectories, as well
struction, while SportVU provides ground-truth positions                as the accuracy of the non-court-view annotations. Metrics
for the players and the ball. The available SportVU records             are defined in Section 6.1.



                                                                    3
              CourtNet-GSR                                   Basketball Game State Reconstruction                                                              CourtNet-Tactic
                                                                                                                                                               Tactic Recognition
                                       CourtNet-GSR-Gen                                               CourtNet-GSR-Supp
                                                                                                                                                            Rule-based Event Detection
                                                                                                                                                            Motion ＆ Interaction cues
      1      Tracking ＆ Identification             2    Coordinate Prediction                 3        Trajectory Completion

                                                RGB         Visual Encoder                                                                                        Structured Events
                                                                                                               10 players + ball                              Type + [start, end] + Participants
                                               Frames             Dino v2

                                                                                                       Conditional Diffusion
                                                        Spatiotemporal Modeling
                                                              Camera ·Player ·Ball


                                                        Player XY              Ball XYZ
                     Player
                     crops      Jersey                                                                                                                   Example: pass | [1.2s – 1.8s]
       Tracker                Recognition
          McByte++
                                  Qwen3.5-9B
                                                                                                                                                           Passer:P1 / Receiver:P2



             (Idi,Trackleti,Teami,Numberi)
                                                                                                     Reconstructed Game State
                                                                                                           Player IDs + XY/Ball XYZ

                     (Xt,Yt,Zt)                           Partial Trajectories                Observed Trajectory              Completed Trajectory




Figure 2. CourtNet architecture. CourtNet-GSR-Gen estimates 2D player and 3D ball coordinates from broadcast. CourtNet-GSR-Supp
completes missing trajectories, and CourtNet-Tactic uses the reconstructed trajectories to recognize tactical events.


4.2. Tactic Recognition                                                                                                               (P,
                                                                                                                                       ˜︁ B)
                                                                                                                                          ˜︁ = FGen (V),
CourtBench-Tactic pairs broadcast clips of 392 NBA plays                                                                              (P,
                                                                                                                                       ˆ︁ B)
                                                                                                                                          ˆ︁ = FSupp (P,
                                                                                                                                                      ˜︁ B),
                                                                                                                                                         ˜︁                                        (1)
with annotations of tactical events and participant identities.
                                                                                                                                               Eˆ︁ = FTactic (P,
                                                                                                                                                              ˜︁ B).
                                                                                                                                                                 ˜︁
Data Source. CourtBench-Tactic is derived from PL-
NBA [30], which provides complete NBA clips with event                                          CourtNet-GSR-Supp fills gaps in eligible trajectories and
types, timestamps, player names, and textual descriptions,                                      preserves observed positions. CourtNet-Tactic applies fixed
comprising all possession clips spanning two NBA games                                          rules directly to the partial trajectories to predict events Eˆ︁
from the 2022-2023 season and is used exclusively for                                           and their participants.
evaluation.
Data Curation. PL-NBA provides annotations for passes,                                          5.2. Architecture
shots and handoffs but lacks on-ball screen labels and par-                                     5.2.1. CourtNet-GSR
ticipant roles. We therefore manually labeled them, includ-                                     CourtNet-GSR-Gen estimates 2D player and 3D ball po-
ing the participants for screens and handoffs, ball handler,                                    sitions from broadcast frames and associated tracks in five
screener or the giver and receiver, together with their re-                                     steps.
spective defenders. For passes, we derive the passer and
receiver identities from the existing annotations.                                              (1) Tracking and identity association. We track players
Statistics and Evaluation. The 392 plays span 81 min-                                           with McByte++ [24] and the ball with detections from
utes. Table 2 summarizes 1,310 annotated events across                                          RF-DETR [21]. Qwen3.5-9B [19] reads jersey colors and
four types of tactics. We report two-point and three-point                                      numbers to help associate player tracklets.
shots separately. Since one possession can contain multi-
ple tactic types, we evaluate event timing and participant                                      (2) Shared visual encoding. A DINOv2 encoder initialized
identification using the protocol in Section 6.1.                                               with RF-DETR weights [17, 21] extracts a feature map for
                                                                                                frame It . Spatial pooling yields scene features Gt . Tracked
5. Method                                                                                       boxes define the regions from which we extract player and
                                                                                                ball features Rpt and Rbt .
We propose CourtNet for basketball game state reconstruc-
tion and tactic recognition (Figure 2).                                                         (3) Camera context modeling. The camera module com-
                                                                                                bines scene features Gt across frames using their times-
5.1. Framework Overview                                                                         tamps. It estimates camera context Ct for player and ball lo-
CourtNet-GSR-Gen maps video V to partial trajectories                                           calization and an image-to-court mapping Ht for projecting
(P,
 ˜︁ B)
    ˜︁ shared by two branches.                                                                  player positions.



                                                                                          4
Table 3. Player reconstruction on court-view frames. Both               Table 4. Player recovery over all frames and non-court
methods share tracks and identity attributes, without completion.       views. Supp denotes CourtNet-GSR-Supp. † GT ball conditioning;
Errors use matched predictions. Best results are bold.                  CourtNet uses predicted ball coordinates. Best scores (↑) within
                                                                        each coordinate model are bold. Dashes indicate no predictions.
                   Tracking ↑        Coverage ↑    Error (m) ↓
                                                                                             All frames               Non-court-view
Method       XY-HOTA     GS-HOTA         (%)       Mean    RMSE
                                                                        Completion      GS-HOTA      GS-IDF1      GS-HOTA       GS-IDF1
RF-DETR-H      57.348      50.885      80.166     0.6168   6.4362
Ours (Gen)     74.391      66.103      80.348     0.3068   0.4963                         CourtNet-GSR-Gen coordinates

                                                                        None             61.583       70.114           –           –
(4) Player localization. The player module combines local               Interpolation    59.861       67.474         26.156      24.070
features Rpt and tracked boxes with scene features Gt , cam-            Supp (B)         62.255       69.507         37.454      38.094
era context Ct , and temporal information along each track.             Supp (L)         62.472       69.660         38.031      38.117
Interactions among players further enrich the resulting fea-                                 RF-DETR-H coordinates
tures Pt , which guide geometric projection through Ht and
                                                                        None             47.530       60.837            –           –
learned corrections to estimate 2D court positions.                     Interpolation    45.405       57.329         21.915      17.848
(5) Ball localization. The ball module combines local fea-              Supp (B)†        46.009       57.933         26.100      22.987
tures Rbt and available boxes with scene, camera, and player            Supp (L)†        46.038       57.997         25.940      22.731
context (Gt , Ct , Pt ) and temporal information to predict
3D ball positions. This context helps localize the ball in
                                                                        • Two-point shots. Detect the ball rising from a recent ball
court views even when the detector misses it.
                                                                          handler and traveling toward the basket, with the shooter
    We jointly train the visual encoder and the camera,
                                                                          in the two-point region at release.
player, and ball modules using six losses for position (Lpos ),
motion (Lmotion ), reference point (Lanchor ), residual (Lres ),        • Three-point shots. Apply the same criteria when the
uncertainty (Lunc ), and observation (Lvis ). These losses                shooter releases the ball from beyond the three-point line.
supervise position and motion, regularize player geome-                 • On-ball screens. Identify a teammate near both the ball
try, and train auxiliary uncertainty and visibility heads.                handler and a defender as the handler moves close to the
Section B.2 gives their definitions and weights.                          teammate and retains possession.
                                                                        • Handoffs. Detect a stable transfer of control between
                                                                          nearby teammates when the ball stays low and the re-
CourtNet-GSR-Supp uses conditional diffusion [12, 25]
                                                                          ceiver subsequently moves.
to fill gaps in the trajectories predicted by CourtNet-GSR-
Gen. These gaps can arise from occlusions, lost tracks, or              • Passes. Use ball displacement and speed to detect sta-
camera cuts.                                                              ble transfers of control between teammates. Exclude
(1) Conditioning. The model conditions on observed co-                    handoffs and rebounds following shots.
ordinates, masks, timestamps, and entity types. A motion
prior linearly interpolates between observations and extrap-            6. Experiments
olates at sequence boundaries using velocities estimated                We evaluate visual reconstruction, trajectory completion,
from up to five adjacent observed frames. Each denois-                  and tactic recognition (Sections 6.1–6.4), then ablate both
ing step updates only missing positions and preserves the               stages of CourtNet-GSR (Section 6.5).
observed coordinates.
(2) Two-stage training. We first pretrain the model on                  6.1. Experimental Setup
SportVU trajectories [14] using temporal crops, within-                 Evaluation setting. We evaluate GSR on all 541 test clips
team player permutations, and synthetic visibility gaps.                from nine held-out games, including non-court views and
This procedure yields over seven times as many examples                 clips ineligible for completion. The offline pipeline uses
per epoch as training on CourtBench-GSR. We then fine-                  supplied shot and court-view labels, manually confirmed
tune the model on CourtBench-GSR using visibility masks                 team colors, and observations before and after gaps. We
from the broadcasts. Section C.2 details the augmentations              never use test scores to select or retrain models. Court
and sampling ratios.                                                    views show wide-angle play, although players or the ball
5.2.2. CourtNet-Tactic                                                  may be occluded or outside the frame. Neither visual
                                                                        method outputs coordinates during non-court views, such
CourtNet-Tactic uses the partial trajectories from CourtNet-
                                                                        as close-ups. We evaluate tactic recognition separately on
GSR-Gen, timestamps, and predicted player and team iden-
                                                                        CourtBench-Tactic.
tities. Its rules determine event types, time intervals, and
participant roles.


                                                                    5
Table 5. Player tracking with human-curated tracks. † GT ball            Table 6. 3D ball recovery with trajectory completion. Mean
conditioning; CourtNet uses predicted ball positions. Best/second-       error (m) is conditional on available predictions; coverage and
best scores (↑) within each block are bold/underlined.                   SR@1 m are percentages. Bold marks the best error among equal-
                                                                         coverage completion methods and the highest SR in each subset.
Completion               XY-HOTA GS-HOTA XY-IDF1 GS-IDF1
                                                                         Completion           Coverage ↑           Mean ↓          SR@1 m ↑
                        Our coordinate model
                                                                                                      All frames
None                       74.514     65.667    86.855    74.395
Interpolation              74.451     65.495    85.831    73.411         None                   92.044             0.6130            80.542
CourtNet-GSR-Supp (B)      78.554     68.979    89.001    76.210         Interpolation          99.624             0.7439            82.312
CourtNet-GSR-Supp (L)      79.298     69.563    89.521    76.674         Supp (B)               99.624             0.7046            83.379
                                                                         Supp (L)               99.624             0.7082            83.313
                            RF-DETR-H
                                                                                                Non-court-view frames
None                       57.732     50.888    76.027    64.940
Interpolation              56.810     50.190    73.634    63.015         None                     0                   –                 0
CourtNet-GSR-Supp (B)†     57.441     50.627    74.294    63.491         Interpolation          95.270             2.3333            22.251
CourtNet-GSR-Supp (L)†     57.280     50.529    74.289    63.560         Supp (B)               95.270             1.8168            35.661
                                                                         Supp (L)               95.270             1.8647            34.832

RF-DETR-H baseline. RF-DETR-H uses a fixed pre-
trained RF-DETR court keypoint detector [22] to estimate                 Table 7. Tactic recognition on CourtBench-Tactic. We report
per-frame homographies and project the bottom center of                  F1 scores (%, ↑) using CourtNet-GSR-Gen trajectories without
                                                                         completion. Identity-aware evaluation additionally requires cor-
each player box onto the court. Both methods use the same
                                                                         rect participant roles. Full precision and recall appear in Table 29.
boxes, predicted identities, and jersey attributes to isolate
the effect of coordinate prediction. RF-DETR-H provides                  Event                      Event-only               Identity-aware
no 3D ball estimates.
                                                                         On-ball screen                  55.90                    37.27
                                                                         Hand-off                        57.14                    36.02
Completion settings. We compare no completion, inter-
polation with endpoint extrapolation, and CourtNet-GSR-                  Pass                            67.63                    58.08
Supp Base (B) and Large (L). For each coordinate method,                 2-point shot                    52.07                    42.98
all completion variants use the same player slots, masks,                3-point shot                    62.86                    53.51
and eligibility criteria. We score skipped clips as well.                Micro-average                   61.92                    50.47
For RF-DETR-H, learned completion receives ground-truth
(GT) ball coordinates throughout the timeline as privileged
context, whereas CourtNet uses predicted ball coordinates.               tionally requires all participant roles to match and excludes
The assisted ball input is not scored as a prediction. Imple-            GT events with unresolved identities.
mentation details and completion counts are provided in the              (3) Completion model analysis. On hidden valid po-
Supplementary Materials.                                                 sitions, we report sample-averaged displacement error
                                                                         (avgADE@K), the lowest error among samples for each
Metrics. (1) GSR. XY-HOTA measures spatial tracking.                     entity and window (oracle minADE@K), and continuous
GS-HOTA and GS-IDF1 additionally require correct team                    ranked probability score (CRPS). We use K = 20 for
and jersey attributes [23]. We use a distance-based simi-                diffusion models and K = 1 for deterministic methods.
larity with scale τ = 2 m. Player position errors use spa-               We select checkpoints on validation data and score hidden
tial matching without identity or distance gating, while ball            positions in held-out games (Section E.4).
errors measure 3D distance. These errors are conditional                 6.2. CourtNet-GSR-Gen
on matched player predictions or available ball outputs and
are reported alongside coverage and SR@r, the fraction                   More accurate player localization under shared inputs.
of valid GT targets recovered within r meters. Missing                   Table 3 shows that CourtNet-GSR-Gen raises court-view
predictions count against tracking, coverage, and success                GS-HOTA from 50.89 to 66.10 and XY-HOTA from 57.35
rates.                                                                   to 74.39 over RF-DETR-H. Mean player error falls from
                                                                         0.617 to 0.307 m, a reduction of about 50%, at nearly iden-
(2) Tactic recognition.   We report micro-F1 using one-
                                                                         tical matching coverage. CourtNet-GSR-Gen also predicts
to-one matching within each clip and event class, requir-
                                                                         a 3D ball position for every valid court-view annotation,
ing both temporal boundaries to be within 1 s. Event-only
                                                                         with a mean error of 0.613 m and an SR@1 m of 87.50%.
matching ignores identities; identity-aware matching addi-
                                                                         RF-DETR-H provides no ball estimates.



                                                                     6
 a




 b




 c




 d




                                                                                        Players        Trajectory    Supplemented

Figure 3. Qualitative results of basketball game state reconstruction. (a) Original broadcast frames. (b) Player trajectories from
RF-DETR-H. (c) Player and ball trajectories predicted by CourtNet-GSR-Gen. (d) Final trajectories after completion with CourtNet-GSR-
Supp. Columns show successive moments from the same sequence.

Robustness to large localization errors. RF-DETR-H                    Completion benefits with human-curated tracks. Ta-
has a median player error of 0.46 m and a 90th-percentile             ble 5 evaluates 45 manually curated clips from nine games,
error of 1.12 m (Table 24). Occasional large errors raise             with five clips per game and ten player identities per
its RMSE to 6.44 m. CourtNet-GSR-Gen reduces RMSE to                  clip. Manual curation is limited to reconnecting fragmented
0.50 m, approximately one-thirteenth of the baseline value.           tracks, without removing any observations. Human-curated
                                                                      tracks and team groups are fixed as inputs of CourtNet-
6.3. CourtNet-GSR-Supp                                                GSR-Supp; Qwen-predicted team and jersey attributes are
When players leave and re-enter the view, tracking errors             retained for identity evaluation. With CourtNet coordinates,
can fragment their trajectories or associate different players,       Supp (L) raises GS-HOTA from 65.67 to 69.56 and GS-
leaving completion with a missing endpoint or mismatched              IDF1 from 74.40 to 76.67, gains of 3.90 and 2.28 points.
endpoints. We therefore evaluate both predicted tracks on             Both Base and Large improve all four tracking metrics
the full test set and human-curated “golden” tracks on a              over no completion, whereas interpolation does not. This
diagnostic subset to assess completion with more reliable             comparison demonstrates that CourtNet-GSR-Supp can im-
identity associations.                                                prove spatial tracking and identity-aware scores together,
                                                                      beyond simply increasing the number of available positions.
CourtNet-GSR-Supp improves missing-view recovery.                         These gains demonstrate the benefit of completion with
On non-court-view frames, Supp (L) achieves 38.03 GS-                 curated player associations, while full-pipeline scores also
HOTA versus 26.16 for interpolation, a gain of 11.88 points           reflect failures in constructing its conditioning trajectories.
(Table 4). The full-timeline gain over no completion is               Ball recovery improves accuracy at equal coverage.
smaller: 61.58 to 62.47, while interpolation lowers the score
                                                                      All completion methods raise temporal ball coverage from
to 59.86. GS-IDF1 also decreases from 70.11 to 69.66
                                                                      92.04% to 99.62% (Table 6). At this shared coverage,
with Supp (L). Thus, recovering missing positions improves
                                                                      CourtNet-GSR-Supp improves on interpolation: Supp (B)
tracking quality in aggregate but does not ensure better              reduces non-court-view mean error from 2.33 to 1.82 m and
identity consistency. With RF-DETR-H coordinates and GT               raises SR@1 m from 22.25% to 35.66%; Supp (L) achieves
ball input, Supp also outperforms interpolation on non-court          1.86 m and 34.83%. Supp (B) is slightly better on these ball
views but scores below the baseline without completion on
                                                                      metrics, while Supp (L) is better on player tracking.
the full timeline.




                                                                  7
Table 8. Trajectory completion comparisons and ablations. We mask SportVU trajectories according to broadcast visibility and evaluate
all methods on the same masked player and ball positions across 546 test windows from nine games. B and L denote Base and Large. Bold
marks the lowest error (m, ↓) in each column at the precision shown.

                                                Player XY                          Ball XYZ                              Overall
Method              Prior   Pretrain
                                       avgADE     minADE     CRPS      avgADE         minADE      CRPS    avgADE         minADE      CRPS
Interpolation        –         –        1.210      1.210      0.747      1.118         1.118      0.529        1.201       1.201      0.727
Direct regression    ✓         ✗        0.793      0.793      0.497      1.017         1.017      0.486        0.813       0.813      0.496
SAITS [7]            ✓         ✗        0.988      0.988      0.617      1.104         1.104      0.519        0.999       0.999      0.609
CSDI [25]            ✓         ✗        1.158      0.503      0.417      1.281         0.758      0.367        1.170       0.526      0.413
Supp (B)             ✗         ✗        0.881      0.402      0.338      1.131         0.776      0.399        0.903       0.436      0.344
Supp (B)             ✓         ✗        0.729      0.437      0.345      0.935         0.702      0.364        0.747       0.461      0.347
Supp (B)             ✓         ✓        0.564      0.425      0.301      0.635         0.528      0.255        0.571       0.434      0.297
Supp (L)             ✓         ✓        0.530      0.450      0.301      0.614         0.541      0.257        0.537       0.458      0.297


Qualitative recovery. Figure 3 illustrates the two recon-             Table 9. Effect of temporal and player context on 3D ball local-
struction stages during camera motion and a close-up cut.             ization. We evaluate CourtNet-GSR-Gen before trajectory com-
Gen yields smoother trajectories than RF-DETR-H in the                pletion on valid court-view frames sampled at 12.5 Hz from 541
                                                                      test clips. We group frames by whether the ball detector returns a
visible court sequence; Supp fills both the close-up interval
                                                                      box and report mean 3D error (m) and SR@1 m (%). All variants
and missing player segments within court views.                       use the same training seed and achieve 100% coverage.
6.4. Tactic Recognition from Reconstructed States
                                                                                                   Box present              Box missing
We evaluate CourtNet-Tactic using player and ball trajec-                                         (n = 88,365)             (n = 15,990)
tories predicted by CourtNet-GSR-Gen, without trajectory
                                                                      Configuration                  Error ↓           Error ↓     SR@1 m ↑
completion. RF-DETR-H does not estimate ball trajecto-
ries and therefore cannot supply the inputs required by the           Full model                      0.549            0.902        73.78
same recognition rules. CourtNet-Tactic achieves an event-            No cross-frame attention        0.670            1.477        56.74
                                                                      No player tokens for ball       0.573            0.965        70.32
only micro-F1 of 61.92 and an identity-aware micro-F1 of
50.47 (Table 7). Passes have the highest F1 under both pro-
tocols; screens and handoffs yield lower identity-aware F1,           CourtNet-GSR-Gen. Temporal context helps most when
at 37.27 and 36.02. These results demonstrate the use of              the ball box is missing (Table 9). Restricting temporal at-
reconstructed states for event and participant recognition.           tention to the current frame in the camera, player, and ball
                                                                      branches raises mean 3D error by 0.576 m without a box and
6.5. Ablation Studies                                                 0.121 m with one. Removing player tokens from the ball
CourtNet-GSR-Supp. We mask ground-truth SportVU                       branch’s cross-attention while retaining scene and camera
trajectories according to broadcast visibility to isolate com-        tokens raises error by 0.063 m and lowers SR@1 m by 3.46
pletion from upstream errors (Table 8). Direct regression             percentage points on missing-box samples. Both ablations
achieves an overall avgADE of 0.813 m, the lowest among               increase error on these samples in all nine games.
the four baselines.
    The motion prior can draw on observations outside the             7. Conclusion
window. For Base trained from scratch, it lowers overall
                                                                      We introduced CourtBench and CourtNet to study
avgADE from 0.903 to 0.747 m but raises oracle minADE
                                                                      basketball game state reconstruction and tactic recognition
from 0.436 to 0.461 m. Pretraining on augmented SportVU
                                                                      from broadcast video. CourtNet improves player localiza-
trajectories lowers Base avgADE to 0.571 m. Pretrained
                                                                      tion in court views, and offline completion recovers miss-
Large achieves the lowest avgADE (0.537 m) and pretrained
                                                                      ing positions during gaps in coverage. The partial trajecto-
Base the lowest minADE (0.434 m). We extended training
                                                                      ries also support rule-based recognition of tactical events.
for CSDI and Base without the prior, but training times still
                                                                      Identifying the players involved in each event and complet-
vary across models (Section F.1).
                                                                      ing trajectories when observations are noisy remain open
                                                                      challenges.




                                                                 8
LLM Usage Statement                                                             and pose estimation in team sports scenes. arXiv preprint
                                                                                arXiv:2112.00627, 2021.
We primarily used OpenAI Codex to conduct literature                       [10] Vladimir Golovkin, Nikolay Nemtsev, Vasyl Shandyba, Oleg
searches for related work and assist with code develop-                         Udin, Nikita Kasatkin, Pavel Kononov, Anton Afanasiev,
ment. In preparing the manuscript, we used it to polish and                     Sergey Ulasen, and Andrei Boiarov. From broadcast to min-
streamline the language and to identify typographical and                       imap: Achieving state-of-the-art soccernet game state recon-
grammatical errors. Qwen3.5-9B was used in this work for                        struction. In 2025 IEEE/CVF Conference on Computer Vi-
jersey color recognition and jersey number recognition.                         sion and Pattern Recognition Workshops (CVPRW), pages
                                                                                6010–6028. IEEE, 2025.
References                                                                 [11] Tiankai Hang, Shuyang Gu, Chen Li, Jianmin Bao, Dong
                                                                                Chen, Han Hu, Xin Geng, and Baining Guo. Efficient
 [1] Guillem Capellera, Antonio Rubio, Luis Ferraz, and Anto-                   diffusion training via Min-SNR weighting strategy. In
     nio Agudo. Unified uncertainty-aware diffusion for multi-                  Proceedings of the IEEE/CVF International Conference on
     agent trajectory modeling. In 2025 IEEE/CVF Conference                     Computer Vision, pages 7441–7451, 2023.
     on Computer Vision and Pattern Recognition (CVPR), pages              [12] Jonathan Ho, Ajay Jain, and Pieter Abbeel. Denoising dif-
     22476–22486. IEEE, 2025.                                                   fusion probabilistic models. In Advances in Neural Informa-
 [2] Hua-Tsung Chen, Ming-Chun Tien, Yi-Wen Chen, Wen-Jiin                      tion Processing Systems, 2020.
     Tsai, and Suh-Yin Lee. Physics-based ball tracking and                [13] Min-Chun Hu, Ming-Hsiu Chang, Ja-Ling Wu, and Lin Chi.
     3d trajectory reconstruction with applications to shooting                 Robust camera calibration and player tracking in broadcast
     location estimation in basketball video. Journal of Visual                 basketball video. IEEE Transactions on Multimedia, 13(2):
     Communication and Image Representation, 20(3):204–216,                     266–279, 2010.
     2009.                                                                 [14] Kostya Linou. NBA player movements: Public SportVU
 [3] Han-Jun Choi, Hyunsung Kim, Minho Lee, Minchul Jeong,                      tracking logs. https://github.com/linouk23/
     Changjo Kim, Jinsung Yoon, and Sang-Ki Ko.                 Tra-            NBA-Player-Movements, n.d. Accessed: 2026-11-14.
     jectory imputation in multi-agent sports with derivative-             [15] Adrien Maglo, Astrid Orcesi, and Quoc-Cuong Pham. Kali-
     accumulating self-ensemble. In Joint European Confer-                      Calib: A framework for basketball court registration. In
     ence on Machine Learning and Knowledge Discovery in                        Proceedings of the 5th International ACM Workshop on
     Databases, pages 336–353. Springer, 2025.                                  Multimedia Content Analysis in Sports, 2022.
 [4] Anthony Cioppa, Adrien Deliege, Floriane Magera, Sil-                 [16] Yin May Oo, Yewon Hwang, Muhammad Amrulloh Rob-
     vio Giancola, Olivier Barnich, Bernard Ghanem, and Marc                    bani, Vanyi Chao, Ankhzaya Jamsrandorj, Hoang Quoc
     Van Droogenbroeck. Camera calibration and player localiza-                 Nguyen, Kyung-Ryoul Mun, and Jinwook Kim. Broad-
     tion in soccernet-v2 and investigation of their representations            cast2pitch: Game state reconstruction from unconstrained
     for action spotting. In 2021 IEEE/CVF Conference on Com-                   soccer videos. In 2026 IEEE/CVF Winter Conference on Ap-
     puter Vision and Pattern Recognition Workshops (CVPRW),                    plications of Computer Vision (WACV), pages 4483–4493.
     pages 4532–4541. IEEE, 2021.                                               IEEE, 2026.
 [5] Anthony Cioppa, Silvio Giancola, Adrien Deliege, Le Kang,             [17] Maxime Oquab, Timothée Darcet, Theo Moutakanni, Huy V.
     Xin Zhou, Zhiyu Cheng, Bernard Ghanem, and Marc                            Vo, Marc Szafraniec, Vasil Khalidov, Pierre Fernandez,
     Van Droogenbroeck. Soccernet-tracking: Multiple object                     Daniel Haziza, Francisco Massa, Alaaeldin El-Nouby, Rus-
     tracking dataset and benchmark in soccer videos. In 2022                   sell Howes, Po-Yao Huang, Hu Xu, Vasu Sharma, Shang-
     IEEE/CVF Conference on Computer Vision and Pattern                         Wen Li, Wojciech Galuba, Mike Rabbat, Mido Assran, Nico-
     Recognition Workshops (CVPRW), pages 3490–3501. IEEE,                      las Ballas, Gabriel Synnaeve, Ishan Misra, Herve Jegou,
     2022.                                                                      Julien Mairal, Patrick Labatut, Armand Joulin, and Piotr Bo-
 [6] Yutao Cui, Chenkai Zeng, Xiaoyu Zhao, Yichun Yang,                         janowski. DINOv2: Learning robust visual features without
     Gangshan Wu, and Limin Wang. Sportsmot: A large multi-                     supervision. arXiv preprint arXiv:2304.07193, 2023.
     object tracking dataset in multiple sports scenes. In 2023            [18] Yulu Pan, Ce Zhang, and Gedas Bertasius. BASKET: A
     IEEE/CVF International Conference on Computer Vision                       large-scale video dataset for fine-grained skill estimation. In
     (ICCV), pages 9887–9897. IEEE, 2023.                                       Proceedings of the IEEE/CVF Conference on Computer Vi-
 [7] Wenjie Du, David Cote, and Yan Liu. SAITS: Self-attention-                 sion and Pattern Recognition (CVPR), pages 28952–28962,
     based imputation for time series. Expert Systems with                      2025.
     Applications, 219:119619, 2023.                                       [19] Qwen Team. Qwen3.5: Towards native multimodal agents,
 [8] Yuning Du, Chenxia Li, Ruoyu Guo, Xiaoting Yin, Weiwei                     2026.
     Liu, Jun Zhou, Yifan Bai, Zilin Yu, Yehua Yang, Qingqing              [20] Jiayuan Rao, Tianlin Gui, Haoning Wu, Yanfeng Wang, and
     Dang, and Haoshuang Wang. PP-OCR: A practical ultra                        Weidi Xie. Gentac: Generative modeling and forecasting of
     lightweight OCR system, 2020.                                              soccer tactics. arXiv preprint arXiv:2604.11786, 2026.
 [9] Seyed Abolfazl Ghasemzadeh, Gabriel Van Zandycke,                     [21] Isaac Robinson, Peter Robicheaux, Matvei Popov, Deva
     Maxime Istasse, Niels Sayez, Amirafshar Moshtaghpour,                      Ramanan, and Neehar Peri. RF-DETR: Real-time detec-
     and Christophe De Vleeschouwer. Deepsportlab: a unified                    tion transformer. In International Conference on Learning
     framework for ball detection, player instance segmentation                 Representations, 2026.


                                                                       9
[22] Roboflow. basketball-court-detection-2: Court keypoint
     detection model, version 22. https : / / universe .
     roboflow.com/roboflow- jvuqo/basketball-
     court- detection- 2/model/22, 2026. Roboflow
     Universe. RF-DETR Preview Keypoint Detection (X Large).
     Accessed: 2026-11-17.
[23] Vladimir Somers, Victor Joos, Anthony Cioppa, Silvio Gian-
     cola, Seyed Abolfazl Ghasemzadeh, Floriane Magera, Bap-
     tiste Standaert, Amir M Mansourian, Xin Zhou, Shohreh
     Kasaei, et al. Soccernet game state reconstruction: End-
     to-end athlete tracking and identification on a minimap. In
     2024 IEEE/CVF Conference on Computer Vision and Pat-
     tern Recognition Workshops (CVPRW), pages 3293–3305.
     IEEE, 2024.
[24] Tomasz Stanczyk, Seongro Yoon, and Francois Bremond.
     Training-free long-term multi-object tracking for sports
     video analytics. arXiv preprint arXiv:2608.15688, 2026.
[25] Yusuke Tashiro, Jiaming Song, Yang Song, and Stefano Er-
     mon. CSDI: Conditional score-based diffusion models for
     probabilistic time series imputation. In Advances in Neural
     Information Processing Systems, 2021.
[26] Jonas Theiner and Ralph Ewerth. Tvcalib: Camera cal-
     ibration for sports field registration in soccer. In 2023
     IEEE/CVF Winter Conference on Applications of Computer
     Vision (WACV), pages 1166–1175. IEEE, 2023.
[27] Songru Yang, Zhenwei Shi, and Zhengxia Zou. Unified
     multi-agent trajectory modeling with masked trajectory dif-
     fusion. In 2025 IEEE/CVF International Conference on
     Computer Vision (ICCV), pages 27563–27574. IEEE, 2025.
[28] Xiaohua Zhai, Basil Mustafa, Alexander Kolesnikov, and
     Lucas Beyer. Sigmoid loss for language image pre-training.
     In Proceedings of the IEEE/CVF International Conference
     on Computer Vision (ICCV), pages 11975–11986, 2023.
[29] Ruiheng Zhang, Lingxiang Wu, Yukun Yang, Wanneng Wu,
     Yueqiang Chen, and Min Xu. Multi-camera multi-player
     tracking with deep player identification in sports video.
     Pattern Recognition, 102:107260, 2020.
[30] Yunhao Zhao, Haoying Sun, Jiarui Li, Zhuming Wang, Ya
     Jing, Xiangbo Shu, Lifang Wu, and Changwen Chen. PL-
     NBA: A possession-level universal basketball video dataset
     supporting multiple visual understanding tasks, 2026.




                                                                   10
                                                   Supplementary Material

Contents
A. CourtBench: Dataset Construction and Annotations . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 12

B. CourtNet-GSR-Gen: Implementation Details . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 13

C. CourtNet-GSR-Supp: Trajectory Completion Details . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 15

D. CourtNet-Tactic: Rule-based Recognition . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 15

E. Evaluation and Comparison Protocols . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 16

F. Additional Results and Analysis . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 18




                                                                             11
A. CourtBench: Dataset Construction and An-                           Visual tracking and jersey recognition. We use
    notations                                                         McByte++ [24] for player tracking and RF-DETR [21] with
                                                                      C-BIoU association for ball tracking. For jersey recogni-
A.1. Raw Data Sources                                                 tion, multiple player crops from the same tracklet are jointly
We pair NBA broadcasts with SportVU [14] track-                       provided to Qwen3.5-9B [19] to identify jersey color and
ing records to construct CourtBench-GSR. The available                number. These attributes are then used to associate player
SportVU records cover 632 games from the 2015–2016                    tracklets with SportVU records for motion-based temporal
NBA season. For CourtBench-Tactic, we use PL-NBA [30]                 refinement.
broadcast clips from the 2022–2023 season and their event
labels, timestamps, player names, and descriptions. We use            Motion-based fine alignment. We approximate each
this subset exclusively for tactic evaluation.                        player’s foot position in the image by the midpoint of the
                                                                      bottom edge of their bounding box. For each candidate time
A.2. Construction of CourtBench-GSR                                   offset, we pair these image points with the same players’
Each CourtBench-GSR clip pairs a 1280 × 720, 25 fps                   SportVU court positions at the shifted times. Within each
broadcast with player XY and ball XYZ trajectories in me-             short window, we pool these pairs across players and frames
ters on the same timeline. Each frame carries a court-view            and fit a shared court-to-image affine map by least squares.
label and each entity carries a geometric visibility label. We        The fit allows a common image translation that varies lin-
construct these annotations by aligning the game clocks, re-          early over the window to account for camera motion. We
fining the alignment with player motion, and projecting the           apply the best offset if at least four valid windows support
aligned trajectories into the camera view.                            the fit and the median pixel error falls by at least 8% rela-
                                                                      tive to clock alignment. For clips refined this way, we inter-
OCR-based coarse temporal alignment. We first sam-                    polate between SportVU samples at most 0.12 s apart and
ple the full-game broadcast videos at 2 fps and apply Pad-            leave longer gaps unlabeled.
dleOCR [8] to read the game clock from the scorebug.
Matching these readings to SportVU records within the                 Camera geometry and visibility labels. To simulate
same period establishes an approximate correspondence                 players leaving the broadcast frame during trajectory-
between the full-game video timeline and the tracking                 completion training, we need only an approximate outline
data. This correspondence allows sequences identified in              of the court area in view. We estimate a court-to-image ho-
SportVU to be located and extracted from the broadcast                mography from keypoints detected by KaliCalib [15] and
video.                                                                smooth the estimates within each shot. Projecting SportVU
                                                                      ground positions into the image lets us label each position as
Clip selection. We select offensive sequences in which                inside the frame, outside it, or near its boundary. Visibility
the ball advances from one baseline across midcourt into              is unknown for non-court views or when geometry, position,
the opposite half, then extract the corresponding broad-              or timing is unreliable. For the ball, we use its ground pro-
cast clips. We discard sequences with substantial gaps                jection regardless of height. During fine-tuning, only valid
in SportVU tracking, inconsistent clocks, incorrect player            positions labeled inside the frame serve as observations.
counts, or insufficient temporal coverage. Clips from the
same game stay in the same split.                                     Manual cleaning. A single reviewer then inspected the
                                                                      candidate test clips for video–SportVU consistency, tempo-
Non-court-view identification. To identify court views                ral alignment, and the accuracy of the non-court-view an-
before calibration, SigLIP [28] compares each sampled                 notations. The reviewer excluded samples whose SportVU
image against six text classes: wide-angle court play,                records did not correspond to the video. For samples with
front/back player close-ups, bench, statistics graphics, and          visibly incorrect temporal alignment, the reviewer manu-
crowd. At 25 fps, every fifth frame is classified. A sam-             ally adjusted the offset by comparing the timing of players
ple is non-court-view when its court-class score does not             crossing the midcourt or three-point line, as well as pass-
exceed the maximum alternative-class score; this label is             ing actions, between the video and SportVU trajectories.
extended five frames in each direction. Four consecutive              The reviewer also checked non-court-view annotations and
non-court samples near the beginning also extend the in-              manually specified the affected temporal ranges when the
terval to the clip start. The labels preserve all original            labels were incorrect.
frames. This classifier distinguishes visual view types and              These corrections preserve the video frames and update
does not independently verify whether a court-view image              the aligned coordinates or frame-level view labels. The fi-
is a replay.                                                          nal test set contains 541 reviewed clips. Among these, 45



                                                                 12
received temporal corrections and 16 received non-court-              Table 11. CourtBench-Tactic dataset statistics. All videos
view corrections, with one clip receiving both. This re-              are 1920 × 1080 at 60 fps. Durations are expressed in min-
view focused on temporal alignment and view labels; de-               utes:seconds.
tection, tracking, jersey recognition, and automatic identity
                                                                      Game              Date              Clips      Duration          Frames
associations were not manually verified.
    For the 45 manually retimed clips, each video frame is            MIN–NYK           2022-11-07         200           39:58        143,880
                                                                      IND–ORL           2022-11-19         192           41:13        148,380
assigned the nearest original SportVU sample in the same
game and period. The target timestamp combines the au-                Total             —                  392           81:11        292,260
tomatically aligned clip start, video time, and the man-
ual offset correction. Equidistant matches select the ear-
lier sample; duplicate source timestamps retain their first           A.4. Data for Trajectory Completion
record. Each video frame takes all entities from that one             Both datasets in Table 12 provide SportVU ground truth
source sample, without coordinate interpolation, smooth-              for the ten players (XY) and the ball (XYZ). In the pre-
ing, or completion. We recompute visibility from the re-              training corpus, synthetic masks specify which positions to
timed positions using the same camera geometry. Missing               hide. CourtBench-GSR pairs the trajectories with broad-
source entities remain invalid. We require a timestamp dis-           cast video and provides a visibility label for each player
crepancy no greater than 40 ms. Across the 16,863 affected            and the ball at each frame. Valid positions inside the camera
video frames, the maximum discrepancy is 21 ms; this mea-             view serve as observations. Valid positions outside the view,
sures nearest-sample quantization relative to the requested           near its boundary, or of unknown visibility serve as com-
timestamp, not physical video–trajectory synchronization              pletion targets. The SportVU pretraining games exclude all
error.                                                                CourtBench-GSR validation and test games.
    Table 10 gives the game-disjoint CourtBench-GSR
splits.                                                               Table 12. Trajectory completion datasets. Each dataset is split by
                                                                      game.
Table 10. CourtBench-GSR splits. Duration sums clip lengths at
25 fps, including overlaps within a game.                                                      SportVU corpus       CourtBench-GSR
                                                                      Training stage           Pretraining          Fine-tuning
Split          Games        Clips         Frames        Hours         Games (train/val/test)   87 / 11 / 11         79 / 10 / 9
Train              79       5,091      2,163,036       24.0337        Examples per epoch       9,322 × 4 = 37,288   5,164
Validation         10         599        253,387        2.8154        Mask source              Synthetic gaps       Broadcast visibility labels
Test                9         541        226,586        2.5176
Total              98       6,231      2,643,009       29.3668
                                                                      B. CourtNet-GSR-Gen: Implementation De-
                                                                         tails
A.3. Construction of CourtBench-Tactic
                                                                      B.1. Tracking & Identification
PL-NBA supplies pass, shot, and handoff events. We
retain its passer and receiver annotations. A single re-              McByte++ [24] tracks players independently in each con-
viewer watched every selected clip and identified the giver,          tinuous court-view segment, restarting at shot boundaries
receiver, and their respective defenders for each existing            and after non-court-view intervals. RF-DETR [21] detects
handoff. The reviewer also annotated on-ball screens,                 the ball, and C-BIoU links its detections. Non-court-view
recording the ball handler, screener, and their respective            frames retain their timestamps and carry no player or ball
defenders. A screen begins when the screener sets both                boxes. For each player tracklet, Qwen3.5-9B [19] reads
feet and establishes the screen and ends when the screener            the jersey color and number from up to ten uniformly sam-
starts moving again. Table 11 summarizes the 392 clips.               pled court-view crops, using the two manually specified
They contain 1,310 annotated events, and a clip can contain           team colors for that game. Unreadable numbers remain un-
multiple events.                                                      known. Within each clip, we join tracklets with the same
                                                                      color and known number, including across non-court-view
                                                                      gaps. We link remaining groups only if every cross-group
                                                                      tracklet pair has matching colors, compatible numbers, no
                                                                      shared observation frame, and OSNet cosine similarity of at
                                                                      least 0.9. The main experiments reuse these precomputed
                                                                      tracks, identities, and jersey attributes.




                                                                 13
B.2. Training Objectives                                              Uncertainty. For player i, the model predicts a standard
We train CourtNet-GSR-Gen with the weighted objective                 deviation σit in meters, shared by the two court axes. The
                                                                      corresponding isotropic Gaussian negative log-likelihood,
  L = λpos Lpos + λmotion Lmotion + λanchor Lanchor                   up to an additive constant, is
                                                          (2)
        + λres Lres + λunc Lunc + λvis Lvis .
                                                                                             sg(∥eit ∥22 )
                                                                                          ⟨︃                          ⟩︃
                                                                                 Lunc =            2       + 2 log σit .      (7)
Let ⟨·⟩g denote a mean over valid targets of type g (players                                    2σit                     p
p or ball b) within each window, followed by a mean over
windows. An empty target set contributes zero for that win-           The stop-gradient operator sg holds the measured error
dow. Table 13 gives the weights, smooth-L1 thresholds, and            fixed while this term fits the uncertainty estimate.
motion lags.
                                                                      Observation. Let oit ∈ {0, 1} indicate whether player
Position. For entity i at time t, let eit = x   ˆ︁it − xit be         track i has an observed box at time t, and let qit be
the error between the predicted and SportVU positions in              the predicted probability of that observation. The binary
meters (player XY or ball XYZ). Writing ρβ for the smooth-            cross-entropy loss is
L1 penalty with threshold β, summed over coordinates, we                          ⟨︁                                    ⟩︁
minimize                                                                 Lvis = − oit log qit + (1 − oit ) log(1 − qit ) track . (8)
                        ∑︂ ⟨︁              ⟩︁
               Lpos =          ρβpos (eit ) g .           (3)
                                                                      Here the mean covers all real player tracks and nonpadded
                       g∈{p,b}
                                                                      frames. A missing box contributes a negative example even
The two means give equal weight to players and the ball.              when the player has no coordinate target.
A player target requires an observed box matched to a
SportVU trajectory. A valid ball position provides super-             Table 13. Loss weights and settings for CourtNet-GSR-Gen. The
vision even when its image box is missing.                            smooth-L1 thresholds are in meters and motion lags are in sampled
                                                                      frames.
Motion. For a lag d, the difference between the predicted
                                                                      Weight             Value           Weight                   Value
and SportVU displacements of the same entity is ei,t+d −
eit . Averaging this penalty over the set of lags D gives             λpos                   1           λres                     0.015
                                                                      λmotion             0.75           λunc                      0.01
               1 ∑︂ ∑︂ ⟨︁                           ⟩︁                λanchor              0.5           λvis                      0.02
  Lmotion =                    ρβmot (ei,t+d − eit ) g,d . (4)
              |D|                                                     Smooth-L1 thresholds βpos , βmot                        0.25, 0.10
                  d∈D g∈{p,b}
                                                                      Motion lags D                                            {1, 3, 6}
Here ⟨·⟩g,d uses pairs with valid targets at both endpoints
in the same shot. A constant position offset cancels in the
displacement error.                                                   B.3. Training Configuration
                                                                      Optimization and model selection. Training uses 32-
Reference point. Let bit be the bottom center of a                    sample windows at 12.5 Hz, restricted to individual court-
player’s box and ait the learned image point projected onto           view shots, with a training stride of 32. Tracking, jer-
the court. Their squared distance in normalized image                 sey recognition and identity association supply fixed inputs.
coordinates gives the reference-point penalty                         The six losses first train the localization modules alone, then
                                                                      also update the encoder’s last four blocks and its projec-
               Lanchor = ∥ait − bit ∥22 p .
                           ⟨︁            ⟩︁
                                                        (5)           tion and normalization parameters. Table 14 summarizes
                                                                      the two stages. Both use AdamW with weight decay 10−4
This keeps the learned point near the feet while allowing it
                                                                      and a cosine learning-rate schedule. The checkpoint mini-
to shift with the player’s pose.
                                                                      mizes the equal-weight mean of validation player XY and
                                                                      ball XYZ errors, each first averaged per clip. The ball com-
Residual. Let xprojit  be the court position obtained by pro-         ponent of this selection metric requires a valid image obser-
jecting ait with the frame’s shared image-to-court map-               vation, although ball training also supervises missing-box
ping. The final player prediction adds a correction in meters         frames. The selected visual weights are retained for the final
whose squared length defines                                          evaluation after test-annotation corrections; no retraining or
                         ⟨︁
                 Lres = ∥ˆ︁ xit − xproj  2
                                           ⟩︁                         model selection uses test scores.
                                   it ∥2 p .              (6)

This encourages the shared projection to explain most of
each player’s position.


                                                                 14
Table 14. Training configuration of CourtNet-GSR-Gen. Learn-                 250, 250–500 and 125–N frames, where N is the window
ing rates are initial values; batch sizes are global. Epochs are the         length. Crop bounds are capped at N . We sample crop
recorded completed training epochs.                                          lengths and start frames uniformly and randomly permute
                                                                             the five player slots within each team. This gives 7.22× as
Setting                        Frozen-encoder stage       Joint stage
                                                                             many examples per epoch as fine-tuning (Table 12).
Global batch size                        128                 64                 Player masks simulate a ball-following camera (35%),
Localization learning rate            6 × 10−4            5 × 10−5
Visual learning rate                    Frozen            5 × 10−6
                                                                             internal gaps (25%), a missing prefix (10%), a missing suf-
Completed epochs                          26                 15              fix (10%) or mixed gaps (20%). For internal and endpoint
                                                                             gaps, lengths are drawn uniformly from 50–150 frames
                                                                             (85%) or 17–50 frames (15%), with the upper bound capped
C. CourtNet-GSR-Supp: Trajectory Comple-                                     25 frames below the crop length. Independently, the ball
    tion Details                                                             stays visible (20%) or receives short (50%), long (20%) or
                                                                             mixed gaps (10%). Short gaps span 1–10 frames and long
C.1. Denoising Architecture                                                  gaps 13–75 frames.
At diffusion step s, the denoiser takes the current noisy tra-                  Fine-tuning uses fixed CourtBench-GSR windows with
jectory Xs and estimates the clean player XY and ball XYZ                    recorded visibility masks. At both training stages, observed
coordinates at each missing position. Its output head pre-                   ground-truth positions determine the motion prior and gate.
dicts a per-frame correction Rθ to the observation-derived                   At inference, Gen supplies these positions.
motion prior P,
                                                                             Table 16. CourtNet-GSR-Supp optimization settings. Each stage
                        ˆ︁ 0 = P + g ⊙ Rθ .
                        X                                        (9)         starts with a fresh AdamW optimizer and uses cosine learning-rate
                                                                             decay over elapsed training time.
The gate g tapers the correction near the observations brack-
eting an internal gap and equals one in a one-sided gap.                     Setting                            Pretraining         Fine-tuning
During sampling, missing positions start as Gaussian noise.                  Learning rate / warmup steps       10−4 / 500           10−5 / 200
At each intermediate step, the DDPM sampler [12] com-                        EMA decay                            0.999                0.995
bines X ˆ︁ 0 and Xs with weights set by the cosine noise                     Effective batch size                       1,024 sequences
schedule, then adds Gaussian noise to obtain Xs−1 . The                      Weight decay / gradient clip                  10−4 / 1.0
                                                                             Velocity weight / SNR cap                      0.01 / 5
last of the 100 steps returns the clean estimate directly.                   Validation draws per sequence                     20
Observed coordinates stay fixed throughout.
   The prior also enters the network as an input. For each
                                                                                 Table 16 gives the optimization settings. The loss
entity, the denoiser encodes five consecutive frames as one
                                                                             weights normalized position and velocity MSE by the
token using the noisy coordinates, masked observations,
                                                                             clipped signal-to-noise ratio. Position targets are valid hid-
motion prior, observation and validity masks, and mean
                                                                             den coordinates. Velocity targets span adjacent valid po-
timestamp. Each token receives a diffusion-step embedding
                                                                             sitions with at least one hidden endpoint. Within each se-
and a type embedding distinguishing the two teams and the
                                                                             quence, pretraining gives equal weight to the players as a
ball. In each Transformer block, a token first attends to
                                                                             group and to the ball. Fine-tuning gives equal weight to
the same entity across time in both directions, then to all
                                                                             each entity with valid targets. For each stage, we select
ten players and the ball within the same five-frame interval.
                                                                             the exponential moving average (EMA) checkpoint with the
Base and Large use this same block at the depths and widths
                                                                             lowest validation avgADE under the same weighting.
shown in Table 15.
Table 15. Denoiser sizes for the Base and Large models compared              D. CourtNet-Tactic: Rule-based Recognition
in Table 8.
                                                                             For the court-view clips in Table 7, CourtNet-Tactic takes
                                         Base    Large
                                                                             player XY and ball XYZ from Gen before completion.
                                                                             It uses predicted player identities and a manually verified
              Transformer blocks            8       12                       mapping from jersey colors to teams for each game. We
              Hidden dimension            384      512                       fixed the hand-designed rules in Table 17 before evaluation
              Parameters (millions)     20.14    52.59
                                                                             and applied them across both games. Section E.3 defines the
                                                                             matching protocol, and Table 29 reports per-class results.
C.2. Two-stage Training
Each SportVU window yields four examples per epoch.
We use the full window and three random crops of 125–


                                                                        15
Table 17. CourtNet-Tactic recognition rules. The two shot classes share one detection rule. Distance and speed thresholds are rounded.

Event                Trajectory cues                                            Predicted interval                       Participant roles
Pass                 Control shifts between teammates within 2.0 s.             Last stable control by the passer to     Passer and receiver
                     Horizontal ball displacement reaches 0.61 m and peak       first stable control by the receiver.
                     horizontal speed reaches 1.83 m/s. Handoffs and
                     shot-related rebounds are excluded.
Handoff              Teammates exchange control in the frontcourt within        Period of close contact around the       Giver, receiver, and
                     1.89 m of each other. Ball height stays at or below        exchange, extended to include the        their respective
                     2.74 m near the transfer. The receiver moves at least      transfer time.                           defenders
                     0.30 m over the next 1.05 s.
On-ball screen       The handler keeps control and moves past a                 First to last qualifying frame for the   Handler, screener, and
                     slow-moving teammate. The teammate comes within            pair, extended by 0.12 s at each end.    their respective
                     1.28 m of the handler’s nearest defender and within                                                 defenders
                     1.83 m of the handler’s path.
2-/3-point shot      The ball rises at least 0.61 m and travels toward the      From the shooter’s last control at       Shooter
                     rim after release. The shooter’s position at release       ball height ≤ 1.83 m to closest rim
                     determines the shot class.                                 approach at or after the apex, or
                                                                                descent to ≤ 2.13 m.
Handoffs and screens. For handoffs, the rule combines control stability, player proximity, ball height, and receiver movement. For screens,
it combines the handler’s control and path with the screener’s motion and position relative to the defense. We assign two distinct defenders
by minimizing the sum of the two mean attacker–defender distances before the event. Defender roles remain unknown when observations
are insufficient.

E. Evaluation and Comparison Protocols                                       Curated tracks. We randomly selected five clips per game,
                                                                             reconnected player fragments, and retained all observations
E.1. Comparison Settings                                                     at their original box coordinates. Completion uses the ten
Gen and RF-DETR-H share the supplied player tracks, pre-                     curated identities and their fixed team groups. Scoring
dicted jersey attributes, shot and view labels, and manually                 uses the predicted team and jersey number for each track.
confirmed team colors. Neither visual method produces co-                    Table 27 gives the automatic control on the same 45 clips.
ordinates in non-court views. RF-DETR-H projects box                         Gap filling. Offline interpolation uses timestamps inside
bottom-centers with a per-frame homography from a fixed                      gaps and endpoint velocities for extrapolation. Supp fills
court-keypoint detector [22]. A failed calibration leaves that               missing positions with the mean of 20 trajectory samples.
frame’s player positions missing.                                            The GT ball conditions learned completion for RF-DETR-
Table 18. Inputs and eligibility for trajectory completion.
                                                                             H and is excluded from scoring.
Fractions count eligible clips out of all clips scored.                      E.2. GSR Scoring
                             Gen                  RF-DETR-H                  On the original video timeline, we score frames with ten
                                                                             valid player XY annotations, including occluded and off-
Ball input to Supp           Predicted XYZ        Valid GT XYZ,
                                                                             screen players. We count valid ball XYZ annotations
                                                  all views
                                                                             independently. Coordinates must be finite and marked
Outputs scored               Players, ball        Players only
                                                                             valid.
Predicted team groups        413/541              414/541
Curated team groups          45/45                45/45

Automatic tracks. Completion requires a ball anchor and
five tracks per team with at least one coordinate each.
Within each predicted team, we select the five tracks
with the most observed positions. Interpolation and Supp
(Base/Large) share these slots and missing-position masks
within each coordinate method. They preserve observed po-
sitions and unselected tracks. All 541 clips from nine held-
out games enter scoring, including skipped clips (Table 24).



                                                                       16
Table 19. Frames used for GSR evaluation. Each frame in the                      Table 21. Tactic matching protocols. Both pool event counts
player column contributes ten player instances.                                  across the five classes before computing micro-F1.

                   Video         Frames with            Frames with                             Event-only            Identity-aware
View              frames      10 valid players        valid ball XYZ
                                                                                 Participants   Ignored               Predicted team and jersey
Full test set (541 clips)                                                                                             number must match every
All              226,586                  226,479             225,891                                                 ordered role in Table 17.
Court            208,500                  208,413             207,919
                                                                                 GT events      1,310                 1,258
Non-court         18,086                   18,066              17,972
                                                                                 Passes         709                   657 with a known receiver
Curated subset (45 clips)
All             18,758                     18,758                  18,739           The 52 passes with unknown receivers are excluded from
Court           17,075                     17,075                  17,056        identity-aware recall. After matching, we ignore at most
Non-court        1,683                      1,683                   1,683        one remaining prediction per excluded pass if its times and
                                                                                 known roles agree. Other unmatched predictions count as
   For tracking, a court-plane distance d has similarity
                                                                                 false positives.
                                      2
               sXY (d) = 0.05(d/τ ) ,          τ = 2 m.             (10)         E.4. Completion-Model Analysis
XY tracking uses this score directly (0.05 at 2 m). GS track-                    Table 8 evaluates completion on held-out SportVU trajecto-
ing [23] sets it to zero for a missing or incorrect prediction                   ries. We supply GT coordinates only where the broadcast
of a known GT team or number. Track associations are local                       visibility mask marks an observation. Interpolation uses
to each clip and view subset.                                                    the motion prior with endpoint extrapolation and boundary
Table 20. GSR matching and aggregation. Distances are in me-                     slowdown. We compute the prior before splitting trajecto-
ters. Missing predictions remain in the denominators of tracking,                ries into windows, so it can use visible anchors outside a
coverage, and success rates.                                                     window.
                                                                                 Table 22. Completion errors for one entity in one window.
Metric              Scoring rule                                                 Score valid hidden player XY and ball XYZ. Diffusion uses K =
HOTA                At thresholds 0.05, 0.10, . . . , 0.95, pool                 20 samples, deterministic methods K = 1.
                    detection counts and weight association
                    accuracy by true positives across clips.                     Metric         Reduction over samples
IDF1                Gate detections at similarity ≥ 0.5, assign                  avgADE@K       For each sample, average Euclidean error over
                    tracks one-to-one per clip, and pool identity                               hidden times. Report the mean across samples.
                    counts.                                                      minADE@K       Take the minimum of those sample errors. GT
Player error        Match each frame by minimum total XY                                        selects one trajectory per entity and window,
                    distance (Hungarian), without identity or                                   spanning all its hidden times.
                    distance gates. Pool matched distances.                      CRPS           For each coordinate y, average |Z − y| and
Ball error          At valid GT times with finite predictions, pool                             subtract half the mean of |Z − Z ′ | over all K 2
                    XYZ distances and report mean XY distance                                   sample pairs. Average over coordinates and
                    and mean absolute height error (Table 26).                                  hidden times.
Coverage            Matched players / valid player instances, or                    Each slot averages over windows with a valid hidden tar-
                    finite ball predictions / valid ball times.                  get for that slot. Player averages the ten player slots, Ball
Ball SR@r           Ball predictions with XYZ error ≤ r / valid                  uses the ball slot, and Overall = (10 Player + Ball)/11.
                    ball times, for r ∈ {0.5, 1, 2} m.

   Finite projections outside the court are scored at their full
distance. Errors are undefined when there are no matches or
outputs. Game-macro scores weight games equally.
E.3. Tactic Recognition
For all 392 clips, matching is one-to-one within each clip
and class. Both boundary errors must be at most 1 s (0.5 s
in the sensitivity analysis). Among maximum-cardinality
matchings, we minimize the sum of the larger boundary
error in each pair.


                                                                            17
F. Additional Results and Analysis
F.1. Ablation Protocols and Checkpoint Selection
Common test targets for trajectory completion. Table 8 measures how well each method fills gaps when the observed
positions and identities are correct. Of the 541 test clips from nine games, 538 meet the context and length requirements.
They yield 548 windows, of which 546 contain at least one valid hidden target. All eight methods score the same 491,490
hidden player positions and 22,474 hidden ball positions. This filtering applies only to the completion experiment. The
full-pipeline evaluation retains all 541 clips, including those where completion cannot run.
Model comparisons. The Base variant without the motion prior removes the prior input, the residual connection to the prior,
and its gate (Section C.1). Direct regression retains the prior and Base backbone but predicts the trajectory in a single pass.
We also supply the prior to the adapted SAITS and CSDI baselines. The pretrained variants use the additional SportVU
trajectories, synthetic gaps, temporal crops and player permutations described in Section C.2. Their comparison with training
from scratch measures the combined effect of this pretraining procedure.
Downstream training and checkpoint selection. We train all seven learned models on the same 5,164 windows with
recorded visibility masks and validate on the same 610 windows. We use AdamW, an effective batch size of 1,024, seed
20261010 and a 168-hour limit. Before testing, we freeze the exponential moving average (EMA) checkpoint with the lowest
validation ADE observed so far for each model. This score averages errors over entities with hidden targets within each
window, then over windows. The test metrics average over windows for each entity slot first (Section E.4).
Table 23. Downstream training time and checkpoints used in Table 8. We report elapsed hours and cumulative optimizer steps. The
last column shows the percentage decrease in best validation ADE after checkpoint selection through the end of the run.

                                              Run end                            Tested checkpoint                   Further decrease in
Configuration                         Hours                 Step             Hours                   Step           validation ADE (%)
Direct regression                     25.32              13,433               6.23                3,176                            0.00
SAITS                                 25.32              23,420              18.24               17,095                            0.00
CSDI                                 167.75              38,617             141.27               31,805                            0.45
Base, no prior                       168.00             106,102             145.66               90,181                            0.74
Base, prior                          118.57              54,224             115.66               52,925                            0.00
Base, prior + pretraining             74.49              33,940              62.94               28,907                            0.00
Large, prior + pretraining            74.34              18,790              65.95               16,799                            0.00
SportVU pretraining added 70.19 hours each for Base and Large. Validation ran approximately every six hours for the first four rows and
hourly for the last three.
Effect of longer training. At 25 hours, validation ADE was still falling for CSDI and Base without the prior. We resumed
both runs with their optimizer states, EMA weights and learning-rate schedules intact. By the end of training, best validation
ADE fell from 1.325 to 1.135 m for CSDI and from 3.209 to 0.884 m for Base without the prior. With the prior, Base trained
from scratch reached 0.733 m. Comparing the two Base variants at the earlier cutoff for the no-prior run would therefore
overstate the benefit of the prior.
    Over the last five evaluations, the relative range of validation ADE was 0.49% for CSDI, 0.74% for Base without the
prior and below 0.4% for each prior-conditioned CourtNet variant. Direct regression worsened at all three evaluations after
its selected checkpoint. SAITS had only one later evaluation. The checkpoints used in Table 8 came from 141.27 hours of
training for CSDI and 145.66 hours for Base without the prior. Subsequent training reduced their best validation ADE by
0.45% and 0.74%, respectively (Table 23).
Ball localization before completion. For Table 9, all three models use the same precomputed tracks and observations.
Restricting temporal attention preserves the time encodings. Removing player tokens preserves the scene and camera tokens
and the ball branch’s temporal attention. We evaluate 32-sample windows with stride 16 at 12.5 Hz and group court-view
samples with valid ball ground truth by box availability in the current frame. Adjacent frames may still contain a box. The
full model uses four GPUs and the ablations use gradient accumulation on one GPU, with the same effective batch sizes,
training seed (20260919) and validation criterion (Section B.3). The full pipeline uses the original frame rate and tracks
merged by jersey attributes.



                                                                   18
F.2. Full-Test Player and Ball Reconstruction
Gen estimates court coordinates from video, and Supp fills gaps on eligible tracks. All 541 clips from nine held-out games
enter scoring, including skipped clips. Both coordinate methods use the shared inputs in Section E.1.
Table 24. Player localization and completion targets. Localization uses spatial matches on 208,413 court-view frames with complete
player ground truth. Full-test gap counts include positions before the first observation (prefix) and after the last (suffix).

                                       Court-view localization                               Completion inputs and filled player positions
Coordinates      Median (m)        P90 (m)      RMSE (m)      XY-IDF1       GS-IDF1       Eligible/skipped      Internal         Prefix       Suffix
Gen                    0.240         0.530          0.496        83.557       73.484              413/128       170,489     202,457          95,556
RF-DETR-H              0.455         1.116          6.436        72.837       63.764              414/127       174,147     203,333          96,166

Gen roughly halves the median and P90 localization errors. For RF-DETR-H, 990 matched positions have errors above
10 m, including 38 above 100 m, driving up its RMSE. Of the 468,502 player positions filled with Gen inputs, 63.6% require
extrapolation beyond a track’s first or last observation.
Table 25. Player tracking over the full timeline and during non-court views. Both subsets include eligible and skipped clips with
evaluable frames. On non-court views, no predictions yield zero scores (dashes in Table 4). † RF-DETR-H gives learned completion
ground-truth ball coordinates. CourtNet uses Gen ball estimates.

                                       Full timeline (2,264,790 player positions)              Non-court views (180,660 player positions)
Coordinates      Completion        XY-HOTA        GS-HOTA        XY-IDF1      GS-IDF1       XY-HOTA      GS-HOTA           XY-IDF1          GS-IDF1
                 None                 69.014         61.583        79.725      70.114           0.000            0.000        0.000           0.000
                 Interpolation        66.892         59.861        76.831      67.474          28.403           26.156       28.261          24.070
Gen
                 Supp (B)             69.618         62.255        79.115      69.507          40.172           37.454       42.729          38.094
                 Supp (L)             69.957         62.472        79.476      69.660          40.829           38.031       42.969          38.117
                 None                 53.370         47.530        69.494      60.837           0.000            0.000        0.000           0.000
                 Interpolation        50.653         45.405        65.394      57.329          23.220           21.915       20.540          17.848
RF-DETR-H
                 Supp (B)†            51.415         46.009        66.124      57.933          28.091           26.100       26.785          22.987
                 Supp (L)†            51.489         46.038        66.269      57.997          28.049           25.940       26.636          22.731

Recovery across view types. With Gen coordinates, Large gains 11.88 GS-HOTA points over interpolation on non-court
views. Across the full timeline, it gains 0.89 points over no completion, improving in eight of nine games. Detection recall
rises from 58.278 to 64.754, while precision falls from 78.811 to 68.435 and GS-IDF1 falls from 70.114 to 69.660. With
RF-DETR-H inputs, both learned variants score below no completion on full-timeline GS-HOTA.
Table 26. Ball reconstruction from Gen coordinates. XYZ and XY distances and absolute height errors use valid ground truth with finite
predictions. Coverage and success rates (SR) use all valid GT positions. Missing predictions count as failures for SR.

                                                              XYZ error (m)                   Components (m)                      SR (%)
Frames             Completion        Cov. (%)      Mean     RMSE      Median        P90     XY mean      z MAE           0.5 m        1m        2m
Court view         All variants       100.000     0.6130    0.9553    0.4533     1.1029        0.5481        0.1971   55.958       87.503    97.514
                   None                92.044     0.6130    0.9553    0.4533     1.1029        0.5481        0.1971   51.506       80.542    89.756
                   Interpolation       99.624     0.7439    1.2685    0.4820     1.3940        0.6755        0.2180   51.913       82.312    94.145
Full timeline
                   Supp (B)            99.624     0.7046    1.1632    0.4791     1.3018        0.6380        0.2099   52.292       83.379    95.234
                   Supp (L)            99.624     0.7082    1.1789    0.4789     1.3064        0.6411        0.2111   52.325       83.313    95.103
                   None                 0.000          –         –         –          –             –             –    0.000        0.000     0.000
                   Interpolation       95.270     2.3333    3.1728    1.7198     4.6241        2.2221        0.4713    5.119       22.251    55.158
Non-court view
                   Supp (B)            95.270     1.8168    2.5887    1.2608     3.5724        1.7293        0.3653    9.882       35.661    68.846
                   Supp (L)            95.270     1.8647    2.6804    1.2825     3.6247        1.7698        0.3813   10.294       34.832    67.205

Ball accuracy at equal coverage. All three methods recover 17,122 of 17,972 valid non-court-view ball positions. Base
raises SR@1 m from 22.25% for interpolation to 35.66% and lowers mean XYZ error from 2.33 to 1.82 m.



                                                                      19
F.3. Effect of Player Track Associations
To control for clip selection in Table 5, we score automatic and human-curated tracks on the same 45 clips, five per test
game. Curation reconnects player fragments and fixes team groups for completion. Both conditions retain the original box
observations and predicted jersey attributes for scoring (Section E.1).
Table 27. Automatic and human-curated tracks on the same 45 clips. Scores cover the full timeline. Within each column group, the
change from no completion measures the gain with that group’s input tracks. † Ground-truth ball conditioning.

                                                     Automatic tracks                                         Human-curated tracks
Coordinates      Completion         XY-HOTA        GS-HOTA      XY-IDF1          GS-IDF1      XY-HOTA         GS-HOTA           XY-IDF1      GS-IDF1
                 None                     68.309      60.457       79.064            68.577        74.514            65.667         86.855    74.395
                 Interpolation            65.873      58.517       76.096            65.943        74.451            65.495         85.831    73.411
Gen
                 Supp (B)                 68.416      60.640       78.207            67.719        78.554            68.979         89.001    76.210
                 Supp (L)                 68.941      61.028       78.609            68.007        79.298            69.563         89.521    76.674
                 None                     53.554      47.143       69.718            60.177        57.732            50.888         76.027    64.940
                 Interpolation            50.896      45.040       65.829            56.811        56.810            50.190         73.634    63.015
RF-DETR-H
                 Supp (B)†                51.357      45.497       66.359            57.360        57.441            50.627         74.294    63.491
                 Supp (L)†                51.559      45.603       66.674            57.574        57.280            50.529         74.289    63.560

With Gen inputs, Large improves GS-HOTA over no completion by 0.571 points on automatic tracks and by 3.897 points on
curated tracks. GS-IDF1 falls by 0.570 points with automatic tracks and rises by 2.279 with curated tracks. Identity-aware
scoring still uses the predicted team and jersey number. Of the 450 curated tracks, 449 have the correct predicted team and
383 have both attributes correct.
Table 28. Position recovery with each player’s identity held fixed. Each target was missing before completion. All methods shown cover
all targets. Distances are in meters and SR@1 m is a percentage. The two learned RF-DETR-H variants use ground-truth ball conditioning.

                                   Gen (37,165 player positions)                                  RF-DETR-H (37,198 player positions)
Completion            Mean               RMSE           P90         SR@1 m                Mean              RMSE                 P90         SR@1 m
Interpolation        2.5752              4.0601      6.7367             39.368           5.8889            16.9949            13.0399         27.246
Supp (B)             1.4039              2.0723      3.3564             55.442           2.4691             3.4267             5.7139         30.397
Supp (L)             1.3144              2.0167      2.9595             58.130           2.5058             3.5158             5.6801         30.389

Requiring the recovered position to belong to the designated player also favors learned completion. With Gen inputs, Large
places 58.13% of missing positions within 1 m of the correct player, compared with 39.37% for interpolation (Table 28).
F.4. Detailed Tactic Recognition Results
CourtNet-Tactic uses Gen trajectories before completion. On the 392 CourtBench-Tactic clips, passes have the highest F1
under both matching protocols. Requiring correct participants has the largest effect on handoffs, whose F1 falls from 57.14
to 36.02 (Table 29).
Table 29. Precision, recall and F1 on CourtBench-Tactic (%). Both event boundaries must match within 1 s. Identity-aware matching
also requires the correct player in each role. The five classes contain 1,310 reference events, of which 1,258 have resolved participants.

                                                   Event-only                                                         Identity-aware
Event                               P                    R                     F1                      P                        R                 F1
On-ball screen                   49.18               64.75                   55.90                 32.79                   43.17               37.27
Handoff                          68.66               48.94                   57.14                 43.28                   30.85               36.02
Pass                             78.54               59.38                   67.63                 64.97                   52.51               58.08
2-point shot                     43.15               65.62                   52.07                 35.62                   54.17               42.98
3-point shot                     57.89               68.75                   62.86                 49.28                   58.52               53.51
Micro-average                    62.47               61.37                   61.92                 50.00                   50.95               50.47

Tightening the boundary tolerance to 0.5 s on the same predictions lowers event-only micro-F1 from 61.92 to 37.66 and
identity-aware micro-F1 from 50.47 to 30.68.


                                                                        20
