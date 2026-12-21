<!-- source: library/preprints/arXiv/2026/2026 - SnookerBench From Visual Perception to Physical Prediction - Du et al.pdf -->
<!-- item: https://arxiv.org/abs/2612.28594 -->
<!-- authors: Zongze Du, Tianhua Gong, Jiuhe Shu, Hao Zhong, Haokai Zhang, Yu Bo, Mingyu Liu, Ke Liu, Hao Chen, Chunhua Shen -->
<!-- machine conversion from the stored PDF via pdftotext, 2026-12-21; equations, tables and figures are NOT preserved - consult the PDF for those -->

# SnookerBench: From Visual Perception to Physical Prediction

                                                                                        : From Visual Perception to Physical Prediction

                                                                  Zongze Du1 Tianhua Gong2 Jiuhe Shu1 Hao Zhong1 Haokai Zhang1
                                                                      Yu Bo1 Mingyu Liu1 Ke Liu1 Hao Chen1 Chunhua Shen1
                                                                                   1                                        2
                                                                                       Zhejiang University                      The University of Hong Kong
                                                                                            snookerai.github.io/snookerbench
                                                                        § Code: Benchmark · Training                     õ Dataset               ò Models: Point SFT · Direct RL
arXiv:2612.28594v1 [cs.CV] 17 Dec 2026




                                          Watch a snooker broadcast                                                                                                              broadcast time




                                            003 Standard overhead             004 Player close-up             005 Pocket close-up                     006 Standard overhead                                007 Replay
                                                  00:39.20 - 00:55.72          00:55.72 - 00:59.96                 00:59.96 - 01:06.00                     01:06.00 - 01:10.44                           01:10.44 - 01:18.40


                                          Can VLMs understand snooker?
                                            Stroke reference construction                                                                                                        Evaluate physical prediction
                                                                                                                                                                                 Reference-aligned evaluation
                                                    p3                                                                                                                                             Start   Contact Cushion Cushion   Stop
                                             p4
                                                   p5        p2                   Broadcast +        Physical                                          Reference points           Cue-ball

                                                                                                      Engine
                                                                                                                                                                                  route
                                                                                  aligned views                                                                                                     p1       p2      p3      p4      p5

                                                                         p1                                                                                                       Reference

                                                                                                                                                                                  VLM prediction




                                            Challenge the VLM

                                                                                                        Vision-Language Model
                                                                                 Pre-strike image                                                       VLM prediction
                                                                                  + task context     Perceive the state         Predict the shot

                                                                                                        Ball locations          Trajectory + events




                                         Figure 1. Overview of SnookerBench. Top: segments 003–007 show broadcast view changes and replay around a stroke. Center: the
                                         reference-construction branch organizes aligned broadcast evidence into reference routes, while the model branch receives only a pre-strike
                                         image and task context to predict the cue-ball route and events. Right: evaluation separates visible-start grounding and planning-reference
                                         agreement at selected contact/stop positions from predicted routes and physics-related geometric checks. Reference construction and
                                         model evaluation are separate stages; our physical-validation engine checks constraints on model outputs. Example routes illustrate the
                                         representation, and reference agreement and geometric checks do not certify full physical feasibility.

                                                                        Abstract                                                       classification study. The benchmark distinguishes planning
                                                                                                                                       target and position choices from predicting motion paths and
                                                                                                                                       physical consistency, while diagnosing models through joint
                                         Broadcast sports footage links visual observations to ac-                                     route responses. Evaluation of current models shows that
                                         tion outcomes, but camera cuts and occlusions complicate                                      precise start localization coexists with substantial stopping-
                                         stroke-level supervision. We present SnookerBench, which                                      position error, with a best model stopping MAE of 118.19
                                         converts snooker broadcasts into pre-strike observations and                                  pixels. Thinking-enabled chain-of-thought SFT of a 27B
                                         event-annotated reference routes through camera recogni-                                      model improves first-contact reference agreement but leaves
                                         tion, stroke alignment, and trajectory reconstruction. The                                    substantial stopping error, motivating separate assessment of
                                         stroke data contain 6,398 training examples and 256 eval-                                     target-contact planning and whole-route physical prediction.
                                         uation examples, accompanied by a single-match camera-


                                                                                                                                1
1. Introduction                                                           Our evaluation reveals a gap between precise visual local-
                                                                      ization and reliable physical prediction, with improvements
Snooker combines strategic decision-making with contin-               in first-contact agreement not guaranteeing better whole-
uous physical dynamics, offering both a valuable research             route forecasts. Leading models localize the visible cue
setting for visual intelligence and commercial opportunities          ball at 0.75 pixels MAE, yet the best model stopping MAE
in broadcasting, coaching, and player training. Players strike        remains 118.2 pixels versus 89.1 for the human expert ag-
a white cue ball to pot legal object balls for points or play         gregate; model Prediction Pass reaches at most 48.4% on
safety to restrict an opponent’s opportunities [32]. A shot           contact-eligible strokes. Thinking-enabled CoT SFT of a
must account for both the immediate target and how the                27B model reduces first-contact MAE from 44.5 to 37.7 pix-
cue ball’s final position affects subsequent attacking and            els and raises Prediction Pass from 21.9% to 23.7%, while
defensive options; executing that choice depends on continu-          stopping MAE increases from 159.3 to 162.1 pixels. These
ous motion shaped by velocity, spin, and collision mechan-            configuration-level results support separate assessment of
ics [19]. This coupling makes snooker a useful setting for            first-contact agreement and whole-route physical prediction,
studying how visual observations relate to action outcomes.           without isolating causal effects of reasoning mode or pre-
In practice, snooker forms part of a global cue-sports in-            training data.
dustry: Mordor Intelligence estimates the broader billiards
                                                                          In summary, our main contributions are threefold:
and snooker equipment market at USD 350.86 million in
                                                                      • A traceable data pipeline converting snooker broadcasts
2025 [21]. Reliable match understanding could therefore
                                                                         into 6,398 training and 256 evaluation strokes (100%
support trajectory visualization in broadcasts, tactical review
                                                                         simulator-replayable) with expert-guided CoT rationales
for coaches, and training feedback for recreational players.
                                                                         for a training subset.
    Understanding snooker shots from real video, however,
                                                                      • A suite of linked benchmark tasks and a physical-
requires inferring player intent and predicting motion from
                                                                         validation engine that disentangle visual grounding, shot
incomplete physical information. First, the same table layout
                                                                         planning, and continuous physical prediction.
can support potting, positional play, or safety, so static ball
                                                                      • Evaluations of current models and domain-fine-tuned con-
coordinates do not uniquely specify which ball a player
                                                                         figurations, with reference-complexity analyses identify-
intends to strike or where the cue ball should finish. Second,
                                                                         ing gaps between first-contact agreement and whole-route
pre-strike images do not fully reveal stroke velocity, spin, or
                                                                         physical prediction.
friction, so even accurate ball localization cannot uniquely
determine the subsequent trajectory [19]. Prior billiards AI
has made progress in simulated eight-ball search [27], break-         2. Background
shot analytics [36], and physics-engine-grounded language
                                                                      2.1. Related Work
assistance or synthetic collision benchmarks [20, 28], but
these settings do not by themselves address recovering shot           Development and Evaluation of Multimodal Models. Ca-
evidence from edited match footage. A benchmark grounded              pabilities of multimodal large language models (MLLMs)
in real broadcasts must therefore distinguish what the scene          are rapidly expanding from foundational visual perception
reveals, what a player may intend, and what the physical              to long-video comprehension—with Gemini 4 Argon reach-
interaction may produce.                                              ing 91.7% on LVBench [16, 29]—and sustained multi-step
    We introduce SnookerBench, which converts real match              planning in digital environments, exemplified by coding
broadcasts into traceable stroke-level data for evaluating shot       and computer-use agents such as GPT-6 Astra [22]. In
planning and physical prediction. Constructing these data             parallel, evaluation benchmarks have evolved toward fine-
requires handling camera cuts and replays that distribute             grained capability diagnosis. Video-MME evaluates tempo-
preparation, contact, and final stopping positions across             ral comprehension across video durations [13], Grounding-
views. Inspired by SoccerNet-v2’s association of events               Bench links visual-chat responses to explicit image re-
and camera shots [10] and MatchTime’s emphasis on tempo-              gions [35], and BLINK probes fine-grained visual per-
ral alignment [23], our pipeline identifies informative views,        ception [14]. SpatialVLM studies spatial reasoning [7],
aligns strokes using scoreboard and motion cues, and recon-           while EmbSpatial-Bench and VSI-Bench assess spatial rela-
structs event-annotated cue-ball routes. Direct observations,         tions, distances, directions, and route planning in embodied
reconstructed portions, and unresolved gaps remain explic-            and video scenes [12, 33]. Synthetic benchmarks such as
itly distinguished; subsequent footage constructs references          PHYRE, CLEVRER, and Physion probe physical reason-
rather than serving as model input. The benchmark then mea-           ing through interaction, causal events, and outcome predic-
sures contact and stopping agreement with recorded play,              tion [4, 5, 34]. Moving closer to interaction, PhysBench
together with route distances and physical-validation checks,         probes object properties, relationships, and physical dynam-
separating visual grounding, planning reference agreement,            ics [9], while EgoPlan-Bench evaluates goal-directed action
and physical prediction.                                              selection from task progress and egocentric observations [8].


                                                                  2
Together, these benchmarks trace a progression from per-                 two-stage design: first reconstructing traceable stroke-level
ceiving scenes to representing space and selecting high-level            routes from multi-view match broadcasts (Sec. 3), and then
actions.                                                                 disentangling visual grounding, shot planning, and engine-
An Intermediate Bridge Toward Physical AI. As multi-                     validated physical prediction during evaluation (Sec. 4).
modal intelligence extends beyond digital interfaces toward
Physical AI, frontier models are increasingly tested on em-              3. Data Construction Pipeline
bodied control: vision-language-action models transfer web               We convert long snooker broadcasts into stroke-level data
knowledge to robotic manipulation [39], Anthropic reports                in three stages: preparing source videos, organizing camera
a 64.9% success rate for Claude Fable 5.2 on RoboDojo                    segments into stroke records, and reconstructing ball posi-
Sim [3], and general-purpose MLLMs are directly deployed                 tions and trajectories. The resulting pre-strike observations
on physical robotic arms [17]. Yet direct hardware deploy-               and reference routes support the planning and prediction
ment reveals persistent bottlenecks in precision and action              evaluation below.
efficiency [17], where end-to-end execution failures con-
flate errors in visual perception, strategic intent, physical            3.1. Data Preparation
dynamics prediction, and low-level motor control. This gap               We process 175 recordings of the 2026 World Champi-
underscores the importance of an intermediate evaluation                 onship from the WST website, covering qualifying and
link on the path to Physical AI—testing whether models                   main-draw play and totaling 538.43 hours and 872.97 GB. A
can connect observed visual scenes and intended actions to               separate Wilson–Moody YouTube edit supplies the camera-
reliable, continuous physical predictions as an offline pre-             classification study. We check media integrity, retain source
requisite to embodied actuation. Unlike sports-video bench-              identities and original timestamps, and screen ASR tran-
marks centered on fine-grained action recognition, event                 scripts for text and timing errors. Full source accounting
spotting, and commentary alignment [10, 18, 23, 25], struc-              and transcript-quality details appear in the supplement; seg-
tured multi-agent tactical models [30], or break-shot ana-               mentation below relies on visual and scoreboard evidence.
lytics and simulator-grounded pool systems [20, 28, 36],
SnookerBench operationalizes this intermediate testbed di-
rectly on real match video. Its fixed table geometry, finite
objects, and explicit rules cleanly constrain the state space
without hardware actuation noise, while partially observed
strokes and spin-dependent trajectories preserve the core
difficulties of bridging visual grounding, goal-directed plan-
ning, and physical prediction.

2.2. Snooker Strategy and Physics
Snooker combines scoring with precise control of future ball
positions. Within an individual game (frame), a player’s
uninterrupted turn is a visit; the cue ball is struck to pot legal       Figure 2. Broadcast camera views. View changes and replays
object balls, alternating reds and colors before ordered color           distribute stroke evidence across segments. Illustrative artwork, not
clearance [32]. Attacking play balances potting with cue-                a seven-class test sample.
ball positioning for the subsequent stroke, whereas safety
play seeks to restrict the opponent’s options. This creates
a chess-like strategic structure, yet execution difficulty is            3.2. Match Videos to Stroke Clips
physically bounded by distance, cut angle, and available                 For multi-hour recordings (e.g., 3–4 hours), we first split play
route corridors [1]. Good positional play therefore cannot be            into individual games and remove intermissions. Within
judged solely by Euclidean proximity to the next ball.                   each game, we align broadcast camera shots with player
    Meanwhile, stroke physics extends well beyond idealized              strokes. PySceneDetect detects camera boundaries; score-
elastic collisions: cue-induced spin (top, screw, stun, and              board OCR supplies score changes and scoring visits, while
side) and cloth friction govern post-contact cue-ball deflec-            static–moving–static cue-ball intervals help delimit candi-
tion and cushion rebounds [11, 19]. Tangential ball–ball                 date strokes. One camera shot can contain several strokes,
friction at impact also induces throw, deflecting the object             and evidence for one stroke can span several camera shots
ball away from the line joining the ball centers [2]. Because            (Fig. 2).
a pre-strike frame does not explicitly reveal stroke speed or               We group views of the same stroke using source time,
spin, the same visible layout physically admits multiple post-           score intervals, and motion evidence, keeping replays sep-
contact trajectories. These domain properties motivate our               arate from the live timeline. OCR provides alignment cues


                                                                     3
rather than determining stroke timing alone, since score
updates can be delayed and unsuccessful strokes need not
increase the score. Extraction prioritizes visits of at least 50
points, favoring successful attacking play.

    Model                 Acc. Macro F1 Middle F1 Other F1
    Gemini 3.8 Flash      96.09   88.25      57.78    80.77
    GPT-6.1 Sol           94.87   87.44      70.00    73.12
    DeepSeek V4.1 Flash   90.40   77.03      52.63    61.18
    Claude Sonnet 5.5     88.54   72.97      37.93    54.95
                                                                       Figure 3. Ball and table localization. Color-matched rings identify
Table 1. Camera classification on 1,073 human-annotated test           the colored balls, whose locations anchor trajectory association;
segments (%). Middle and Other denote class F1 for middle-pocket       the yellow quadrilateral marks the playing-surface boundary.
and other views.
                                                                       table geometry, and then use our physical engine to infer
   To assess whether VLMs can automate view filtering, we              the connecting segments. Reconstruction converts dense
evaluate seven-class camera classification against human-              observations into a start, first contact, subsequent cushion
annotated ground truth on 1,073 test segments, using five              events, and stop, separating the cue-ball route (labeled pk in
chronologically sampled frames per query and fourteen in-              figures, corresponding to Pk in Sec. 4) from the target ball’s
context examples. Overall accuracy of 88.54%–96.09% (Ta-               potting direction (Fig. 4), while keeping directly observed,
ble 1) and standard-overhead F1 of 99.56%–100.00% (see                 reconstructed, and unresolved portions explicitly distinct.
supplement) demonstrate strong perception. Yet middle-
pocket and other-view F1 remain at 37.93%–70.00% and
54.95%–80.77%, respectively: subtle view distinctions still
cause errors despite in-context examples. High aggregate
accuracy therefore does not guarantee reliable automated                                         p1   p2   q1
multi-view editing.                                                                                                   q2
   Our pipeline uses DINO [6] rather than a VLM to se-                                                     p3

lect standard-overhead views for trajectory extraction. In
a separate human-labeled audit, all 160 selected overhead
segments were correct (100% precision), with one missed
overhead segment, so recall was not perfect. We adopt this
view-specific filter while using the seven-class study to diag-        Figure 4. Reconstructed stroke. White: cue-ball route (p1 , p2 , p3 ).
nose broader broadcast understanding.                                  Cyan: target ball q1 to pocket q2 . Dotted lines are label leaders; p2
                                                                       and q1 denote different ball centers.
3.3. Ball and Route Reconstruction
                                                                          The resulting stroke-level dataset contains 6,398 training
For each stroke record, a snooker-specific YOLO detec-
                                                                       examples from 397 games and 256 evaluation examples from
tor [24] trained on manually annotated images localizes the
                                                                       17 games (spanning 142 direct, 90 one-cushion, and 24 multi-
cue ball, red balls, and six colors. Table keypoints provide
                                                                       cushion strokes). Each example pairs a pre-strike image
geometric references for mapping between image and ta-
                                                                       with an event-annotated reference cue-ball trajectory; subse-
ble coordinates (Fig. 3). Ball locations and table geometry
                                                                       quent video frames are used solely to construct ground-truth
form the shared scene representation for tracking, trajectory
                                                                       references rather than supplied as model input. Crucially,
reconstruction, and route-constraint checks.
                                                                       100% of our reconstructed reference trajectories can be de-
   We initialize TAPNext++ [15, 38] from an unambiguous
                                                                       terministically replayed in our physical simulator, verifying
YOLO cue-ball detection and track every video frame within
                                                                       the geometric and physical consistency of the benchmark
a continuous camera segment, using reverse tracking to re-
                                                                       ground truth.
cover earlier positions when initialization is delayed. When
camera cuts or occlusions introduce intermediate gaps (as              4. Shot Planning and Prediction
shown in Fig. 1), the tracker resets at view boundaries to first
extract known trajectory segments from live overhead views,            Planning selects a target ball and desired cue-ball destination;
followed by structured completion: because inter-collision             prediction estimates the connecting motion and its physical
motion is nearly linear, we back-solve for missing interme-            consistency (Fig. 5). We evaluate both through a joint route
diate vertices (such as the cushion rebound points p3 and              response, separating visual grounding from physical fore-
p4 in Fig. 1) from the observed directional segments and               casting.


                                                                   4
                         Route overview                          Candidate A: stun + side




                                          Reconstruction
                                          A: stun + side
                                          B: draw
                                                                                   5.09 m/s
                                          C: stun

                                                                                                                            How should I plan this shot?

                         Candidate B: draw                         Candidate C: stun

                                                                                                      These are simulated candidate plans.
                                                                                                      A: stun + side, aiming for a red-ball cannon.
                                                                                                      B: draw along a one-cushion cue-ball route.
                                                                                                      C: stun toward a different cue-ball endpoint.
                                                                                                      Compare potting feasibility and the position.



                                          1.50 m/s                                 3.99 m/s




Figure 5. Shot-planning alternatives in one table state, illustrating the trade-offs motivating expert-reviewed CoT supervision (Sec. 4.3). The
simulated candidates and dialogue are illustrative, not evaluated model outputs.


   Data component                                          Count / size                4.2. Evaluation Metrics
   WST source recordings                                              175              Endpoint grounding. For u ∈ {P1 , P2 , Pstop }, we average
   Source duration                                               538.43 h              per-stroke coordinate MAE over available predictions and
   Segmented frame groups                                           1,412              compute threshold accuracy over all N inputs:
   Frames (train / evaluation)                                 397 / 17                         MAEi (u) = 21 ∥ûi − ui ∥1 ,
   Reconstructed trajectories                                    6,654                                                        N
                                                                                                                                                           (2)
                                                                                                            100 ∑︂
     Training / evaluation (aligned with CoT)               6,398 / 256                         Acc@r (u) =        I[∥ûi − ui ∥2 ≤ r].
                                                                                                             N i=1
   Camera-classification test segments                               1,073
                                                                                       P1 measures perception; P2 and Stop measure planning
Table 2. SnookerBench dataset statistics. Segmented frame                              reference agreement. Thresholds are 20 pixels for P1 /P2
groups are source-indexed and include the auxiliary camera-study                       and 80 for Stop. Missing predictions are non-hits; reference
video. The dataset contains 6,654 reconstructed trajectories, with                     disagreement alone does not invalidate an alternative legal
6,398 training strokes aligned with expert-guided CoT rationales                       plan.
and 256 evaluation strokes.                                                                Route prediction. We resample each complete polyline
                                                                                       into K = 64 equal-arc-length points, Ŝ = (ŝa ) and S =
                                                                                       (sb ), to compare routes with different vertex counts:
4.1. Task and Output                                                                                            1 (︂∑︂
                                                                                                  DC (Ŝ, S) =          min ∥ŝa − sb ∥2
                                                                                                               2K a b
Given a pre-strike image I and legally-on ball color c, the                                                          ∑︂                   )︂
model returns an event-typed route:                                                                                +      min ∥sb − ŝa ∥2 ,     (3)
                                                                                                                                          a
                                                                                                                                  b

              τ̂ = {(P̂k , êk )}nk=1 ,             P̂k ∈ R2 .               (1)               DF (Ŝ, S) = min max ∥ŝa − sb ∥2 .
                                                                                                                  π∈ΠK (a,b)∈π

                                                                                       Here ΠK contains monotone order-preserving couplings.
Here, P1 is the initial cue-ball center, P2 its center at first                        Chamfer measures spatial proximity, while discrete Fréchet
contact (not the object-ball center), intermediate vertices                            penalizes ordering mismatch and worst-case deviation.
mark cushions or secondary contacts, and Pn is the final                                  Physical validation. On a 1000 × 2000 canonical table,
stop. Coordinates map from [0, 1000] to 1920 × 1080 image                              our engine checks containment, first-contact geometry (con-
pixels; subsequent video supplies reference route τ . Speed                            tact envelope, incidence, and earlier blockers), and declared
and spin are unspecified, so reference agreement does not                              cushion rebounds (rail proximity and incoming/outgoing
imply a unique or optimal shot choice.                                                 directions). Contact/Cushion report passes over assessable


                                                                                   5
                           State         Planning                          Prediction                        Condition

                                                         Trajectory                     Physics




                                                                                                       l↓
                                                                                                                                           P1 @20




                                                    ↓




                                                                                                         ↑
                                                                                                   Fai
                                ↓


                                         ↓




                                                             ↓
                                                   AE




                                                                                                   s
                                                                                                n↑
                                                                           ct ↑
                                                                     ↓
                                                                                                                                                 100




                                                                                               Pas
                               E


                                        E
         Model




                                                             er




                                                                                               cal
                            MA


                                     MA




                                                                    het
                                              pM




                                                                                         o
                                                           f




                                                                                                                ↑
                                                        am




                                                                          nta


                                                                                      shi

                                                                                          ysi


                                                                                            d.
                                                                                                                                                75




                                                                     c




                                                                                                                 s
                                                                                                              Pas
                                             Sto




                                                                  Fré




                                                                                        Pre
                                                        Ch




                                                                          Co


                                                                                  Cu
                                                                                                                                                              P2 @20
                           P1


                                    P2




                                                                                        Ph
                                                                                                                          Cushion
                                                                                                                                               50

Human (3 experts)           2.65    12.79     89.14     35.36 173.80      61.9        87.1    41.0    40.7    39.4                             25

Flagship Models
Gemini 4 Argon              1.40    19.62 118.19 48.44 226.04             89.9        81.5    14.1    45.3    30.4
Claude Opus 5.5             0.88    23.09 126.93 48.18 235.24             80.6        93.3    18.5    39.0    30.0
                                                                                                                           Contact                        Stop @80
GPT-6 Astra                 0.75    23.29 124.99 48.97 240.96             78.9        80.0    21.9    48.4    29.5
Qwen4 Max                   0.99    26.96 139.16 52.62 255.68             79.4        83.9    20.3    32.7    20.9
                                                                                                                                          Condition
Flash / Efficient Models                                                                                                                    Pass
GPT-6.1 Sol                 1.37    18.57 132.21 50.71 251.03             81.0        90.5    19.1    47.7    33.5
                                                                                                                                        Human (3 experts)
Gemini 3.8 Flash            1.28    20.30 128.59 53.99 253.22             76.1        98.8    25.0    39.2    26.1                      GPT-6.1 Sol
DeepSeek V4.1 Flash         6.07    30.68 140.77 60.32 270.54             35.6        78.6    64.1    19.5    16.7                      Gemini 4 Argon
Claude Sonnet 5.5          26.79    68.65 163.62 102.64 324.23            29.1        53.7    71.5    18.9     8.2                      Gemini 3.8 Flash
                                                                                                                                        DeepSeek V4.1 Flash
Open-weight Models                                                                                                                      Qwen3.8-27B (base)
Qwen3.5-9B (base)†         84.21    39.82 197.58 131.46 465.85             0.8        50.0    93.8    16.7     0.0
Qwen3.8-27B (base)         24.81    44.55 159.30 77.50 310.34             34.4        67.9    67.6    21.9    11.7
Qwen3.8-27B-expert          1.15    37.75 162.07 72.60 305.08             52.6        75.9    49.0    23.7    17.9


Table 3. SnookerBench main leaderboard. Evaluation across 256 strokes from 17 games; errors in pixels and rates in percent. Left:
Green bold shading marks the best model result per column; underlining marks the second-best. The bold -expert row (CoT SFT) reports
the thinking-enabled repeat (both runs in the supplement) († 9B base: 16/256 valid responses with thinking). Right: Percentage radar
comparison of representative models and the three-expert aggregate.


checks. Let V contain valid routes with at least one decidable                               seeks a direct leave but leaves a longer, harder shot on a red
check and F ⊆ V those with any explicit violation:                                           near the bottom cushion; C plans a cannon to prepare the red
                    PhysicalFail = 100 |F |/|V |.                               (4)          above-right of the black. Their relative value depends on the
                                                                                             layout and tactical objective.
Undecidable checks are neither passes nor failures; geometry
                                                                                                To teach these connections, we pair training trajectories
checks do not certify complete dynamics.
                                                                                             with coaching chain-of-thought (CoT) [31] rationales gen-
   Conditional success. To separate target-choice differ-
                                                                                             erated by Gemini 4 Argon under expert guidance. Expla-
ences from post-contact prediction errors, we score model
                                                                                             nations read the layout, infer first-contact geometry, trace
m on its first-contact-aligned subset:
                                                                                             contact/cushion motion, and relate it to subsequent play.
              Em = {i : ∥P̂2,i − P2,i ∥2 ≤ 20 px},                                           The CoT data are reviewed by three human experts. Refer-
                       |Jm |                   |Am |     (5)                                 ence routes and continuation evidence construct supervision
    PredPass = 100           , Passcond = 100         .
                      |Em |                     |Em |                                        only; student inference receives the pre-strike image and task
Here Jm ⊆ Em passes independent physical-geometry                                            prompt.
checks without reference-stop or departure similarity; Am ⊆                                    Teacher CoT Prompt (Condensed)
Em passes physical and reference-agreement screens, in-
                                                                                               Explain the recorded shot using the pre-strike image and teacher-only
cluding start error ≤ 10 pixels, stop RMSE ≤ 200 pixels, de-                                   shot evidence.
parture error ≤ 60◦ , and event conditions. Full-cohort pass                                   1. Read the layout: locate the cue ball and relevant object balls.
is 100|Am |/N . Detailed tolerances and missing-evidence                                       2. Explain the pot: infer first-contact geometry from the object-ball
handling are in the supplement.                                                                potting line.
                                                                                               3. Trace the leave: explain supported contacts, cushions, and the
                                                                                               stopping region in order.
4.3. Expert-Guided CoT                                                                         4. Connect future play: explain targets and angles for the next two
Figure 5 motivates reasoning that links physical interactions                                  shots; mark unsupported details as unknown.
                                                                                               Do not invent spin, power, or guaranteed pots. Record uncertainty
to subsequent play. With no easy direct position on a red, A                                   and conflicts separately.
aims to knock a red closer to a pocket for easier potting; B


                                                                                       6
5. Evaluation                                                                Per-stroke audits reveal two observable problems: omit-
                                                                          ted reference cushion events, such as GPT-6.1 Sol under-
5.1. Main Benchmark Evaluation                                            declaring cushions on 68/90 one-cushion and 24/24 multi-
We evaluate model configurations on 256 strokes from 17                   cushion routes; and declared contact points or rebound direc-
games using shared pre-strike images, reference routes, and               tions that violate the engine’s necessary geometric checks.
scoring rules, and compare them with an aggregate of three                These checks do not fully recover spin, speed, or friction,
semi-professional snooker experts (Table 3). Metric defini-               nor do they establish that every alternative plan disagreeing
tions are given in Sec. 4; counts and inference configurations            with the reference is infeasible.
are detailed in the supplement.
                                                                          5.3. Supervised Adaptation and Route Distributions
Visual localization and planning reference agreement.
Accurate localization of visible positions does not guarantee             Table 5. Thinking-enabled 27B comparison. Errors use com-
accurate future-position estimates. GPT-6 Astra achieves                  pleted routes (pixels); Pred/Cond use each model’s contact-eligible
0.75 pixels MAE for the cue-ball start, and leading models                subset (%). P2 @20 uses all 256 inputs.
attain first-contact MAE of 18.57–26.96 pixels. Yet the
best model stopping MAE remains 118.19 pixels, above the                                    Final P2 @20↑ Stop↓ Fréc.↓ Pred↑ Cond↑
expert aggregate’s 89.14 pixels.                                                Base         256     50.0 159.3   310.3   21.9    11.7
                                                                                Point SFT    217     56.6 163.5   302.2   27.6    17.9
                                                                                Expert       255     67.6 162.1   305.1   23.7    17.9
Whole-route prediction and physical checks. Gemini 4
Argon achieves the lowest model Fréchet distance (226.04
pixels), while Claude Opus 5.5 achieves the lowest model
Chamfer distance (48.18 pixels); both exceed the expert ag-
gregate’s 173.80 and 35.36 pixels, respectively. GPT-6 Astra              Supervision and training cost. We independently adapt
leads Prediction Pass on contact-eligible strokes (48.4%),                Qwen3.8-27B using coordinate/event answers from 6,398
and GPT-6.1 Sol leads model Condition Pass (33.5%, versus                 strokes (point SFT) or reviewed CoT and answers from 3,283
39.4% for experts). Both rates use model-specific contact-                strokes (expert). Both use language-layer LoRA (rank 16,
eligible subsets and should be read alongside the denomina-               scaling 32), frozen base/vision weights, and BF16 FSDP on
tors in the supplement.                                                   eight accelerators. Training uses AdamW (2×10−5 learning
                                                                          rate), 5% warmup, cosine decay, global/microbatch 32/1,
5.2. Complexity and Error Analysis                                        and two epochs. Point SFT/expert require 398/204 updates
                                                                          over 110.0/62.5 minutes between first and last TensorBoard
Table 4. Complexity stratification vs. SOTA models. Stop MAE              loss records, excluding initialization and final saving.
and discrete Fréchet distance (pixels, ↓) across reference cushion
strata (n = 142, 90, 24). Full cohort breakdowns are in the supple-
ment.                                                                     Training loss versus inference. Point SFT disables think-
                                                                          ing during training, but both adapted models are evaluated
                       0 Cush. (142) 1 Cush. (90) ≥ 2 Cush. (24)          with thinking enabled in Table 5. Expert supervises token
                                                                          cross-entropy over explanations and answers, not coordinate
   Model               Stop    Fréc.   Stop Fréc.   Stop    Fréc.
                                                                          regression; its loss falls from 1.30 to 0.61 (Fig. 6). The latest
   Human (3 experts)    84.3   146.2   84.7 184.4 134.6    297.4          point-SFT run uses a concise-reasoning prompt and 4,096
   Gemini 4 Argon      109.4   189.0 117.1 239.3 174.4     395.1          total generation tokens, versus 16,384 for expert and 32,768
   GPT-6 Astra         108.5   180.4 132.3 285.7 195.3     431.3          for the base. Data size, prompts, and budgets differ; this
   Claude Opus 5.5     112.1   178.4 134.1 277.9 187.8     411.0
   GPT-6.1 Sol         117.3   193.1 139.1 294.3 194.4     431.5          compares complete configurations rather than isolating a
                                                                          causal CoT effect.
   27B SFT-CoT         150.1   265.9 172.0 340.8 195.9     404.2


   We stratify strokes by reference cushion count: 142                    Contact planning improves more than route predic-
zero-cushion, 90 one-cushion, and 24 multi-cushion cases.                 tion. Expert raises P2 @20 from 50.0% to 67.6% (+17.6
Gemini 4 Argon’s Fréchet distance rises from 189.0 pixels                 points), reducing P2 MAE from 44.5 to 37.7 pixels. Predic-
on zero-cushion routes to 395.1 on multi-cushion routes;                  tion/Condition Pass rise from 21.9%/11.7% to 23.7%/17.9%,
SFT-CoT scores 265.9 and 404.2 pixels, respectively (Ta-                  but Stop MAE worsens (159.3 to 162.1 pixels) and Fréchet
ble 4). These observational strata, especially the small multi-           distance improves by only 1.7%. First-contact agreement im-
cushion subset, do not establish causal effects or overall                proves without comparable whole-route gains; these results
rankings.                                                                 do not establish a pretraining cause.


                                                                      7
                                                  Base       Expert                                       Train     Point SFT
            Expert training loss
                                                                                                          Test      Expert
                                           P2                +17.6
  1.2                                                                                  75
                                         Stop   +4.7




                                                                           Share (%)
                                          Evt            +4.9                          50
  0.8
                                         Pred     +1.8

                                                 +6.2                                  25
                                         Cond
  0.4
        0           102            204      0      40        80                         0
                   Step                           Rate (%)                                  3   4           5        6            7       8
                                                                                                    Number of trajectory points
Figure 6. Expert-supervised SFT. Left: token cross-entropy over
204 updates (raw values and trailing 20-step mean); dashed line:
                                                                          Figure 7. Trajectory-length distributions. Train: 6,398 refer-
epoch boundary. Right: base-to-expert changes in percentage
                                                                          ences; test and each thinking-enabled SFT: 256 inputs. Curves are
points, both with thinking. P2: @20; Stop: @80; Evt: event
                                                                          shape-preserving interpolations of discrete frequencies, not density
order; Pred/Cond: conditional Prediction/Condition Pass.
                                                                          estimates. Missing final routes (point SFT: 39; expert: 1) remain in
                                                                          the denominator.

Conditional rates need their denominators. Point SFT
completes 217 routes, with 39 generation-limit truncations;               6. Limitations and Outlook
expert completes 255. Their approximately 17.9% Condition
Pass corresponds to 26/145 and 31/173: equal conditional                  Our benchmark has three limitations. First, a pre-strike im-
rates do not imply equal full-cohort pass counts. Matched-                age does not fully reveal cue speed or spin, so the same ball
sample analyses are provided in the supplement.                           layout can produce different trajectories; disagreement with
                                                                          the recorded route need not imply a physics error. We also
                                                                          use one endpoint for both the intended cue-ball destination
Matched strokes separate coverage from prediction. On                     and its predicted stopping position, without evaluating these
the 121 strokes contact-eligible for both SFT configurations,             abilities separately. Second, regarding data coverage, cam-
point SFT and expert pass Prediction on 37 and 29 strokes,                era classification is currently evaluated on a single match,
and Condition on 24 and 21. Expert’s higher full-cohort                   and stroke extraction prioritizes 50+ scoring visits (favoring
contact accuracy therefore does not imply uniformly bet-                  attacking play). Third, while gating on P2 improves compa-
ter physics after target alignment. This comparison fixes                 rability with recorded play, a recorded trajectory represents
the evaluated strokes, but not training-set size, prompts, or             one realized outcome rather than the sole optimal plan. In
generation budgets; it cannot isolate a causal CoT effect.                future work, we plan to develop a simulation-grounded shot-
                                                                          value scorer that jointly evaluates pot feasibility, execution
                                                                          margin, cue-ball leave quality, and offensive/defensive value
A short-route bias persists. Three-point references ac-                   across alternative valid plans.
count for 55.4% of training and 52.0% of test strokes; refer-
ences with at least five points account for 8.5% and 11.3%,               7. Conclusion
respectively (Fig. 7). Point SFT and expert each produce
176 three-point routes, representing 81.1% and 69.0% of                   SnookerBench converts broadcast video into stroke-level
their completed outputs. Point SFT produces no routes with                planning and prediction evaluation. Models localize visi-
five or more points and expert produces only two, versus                  ble balls precisely but exhibit substantial route deviation
29 test references. Endpoint averages can therefore conceal               and engine-detectable physical violations. Thinking-enabled
missing intermediate events. Point count measures event-                  CoT SFT improves first-contact agreement but yields mixed
representation length, not video duration or continuous path              route and stopping results, motivating separate assessment
length.                                                                   of planning and physical prediction. Future work will ex-
                                                                          pand physical-interaction supervision and simulation-based
   Shorter routes can be valid alternatives, so we jointly
                                                                          evaluation of alternative strategies.
assess contact agreement, event complexity, and physics
                                                                             We release the pipeline, evaluation code, training recipes,
rather than equating more points with better predictions.
                                                                          annotations, and two 27B checkpoints (links on the first
Results reflect single training runs on a development-exposed
                                                                          page). Match videos are not redistributed; users rebuild the
evaluation set. Further methodological analyses of inference
                                                                          benchmark images from their own copies.
settings and matched samples, aimed at better exploiting the
available data, are provided in the supplement.


                                                                      8
LLM Usage Statement                                                       [11] Antonio Doménech. Non-smooth modelling of billiard- and
                                                                               superbilliard-ball collisions. International Journal of Mechan-
Generative AI tools were used to assist with organizing re-                    ical Sciences, 50:752–763, 2008. 3
search records, drafting this manuscript, and preparing code.             [12] Mengfei Du, Binhao Wu, Zejun Li, Xuanjing Huang, and
Teacher-generated textual rationales were also prepared for                    Zhongyu Wei. EmbSpatial-Bench: Benchmarking spatial
a training subset.                                                             understanding for embodied tasks with large vision-language
                                                                               models. In Proceedings of the 62nd Annual Meeting of the
References                                                                     Association for Computational Linguistics (Volume 2: Short
                                                                               Papers), pages 346–355, 2024. 2
 [1] David G. Alciatore. Margin of error based on distance and            [13] Chaoyou Fu, Yuhan Dai, Yongdong Luo, Lei Li, Shuhuai
     cut angle. Technical Proof TP 3.4, 2018. Originally posted                Ren, Renrui Zhang, Zihan Wang, Chenyu Zhou, Yunhang
     July 8, 2003; revised November 11, 2018. 3                                Shen, Mengdan Zhang, Peixian Chen, Yanwei Li, Shaohui
 [2] David G. Alciatore. The effects of cut angle, speed, and                  Lin, Sirui Zhao, Ke Li, Tong Xu, Xiawu Zheng, Enhong Chen,
     spin on object ball throw. Technical Proof TP A.14, 2025.                 Caifeng Shan, Ran He, and Xing Sun. Video-MME: The first-
     Originally posted July 15, 2005; revised May 19, 2025. 3                  ever comprehensive evaluation benchmark of multi-modal
 [3] Anthropic. Claude fable 5.2 and mythos 5.2, 2026. Published               LLMs in video analysis. In Proceedings of the IEEE/CVF
     November 9, 2026; accessed November 15, 2026. 3                           Conference on Computer Vision and Pattern Recognition,
 [4] Anton Bakhtin, Laurens van der Maaten, Justin Johnson,                    pages 24108–24118, 2025. 2
     Laura Gustafson, and Ross Girshick. PHYRE: A new bench-              [14] Xingyu Fu, Yushi Hu, Bangzheng Li, Yu Feng, Haoyu Wang,
     mark for physical reasoning. In Advances in Neural Informa-               Xudong Lin, Dan Roth, Noah A. Smith, Wei-Chiu Ma, and
     tion Processing Systems, 2019. 2                                          Ranjay Krishna. BLINK: Multimodal large language mod-
                                                                               els can see but not perceive. In European Conference on
 [5] Daniel M. Bear, Elias Wang, Damian Mrowca, Felix Binder,
                                                                               Computer Vision, 2024. 2
     Hsiao-Yu Fish Tung, R. T. Pramod, Cameron Holdaway, Sirui
     Tao, Kevin Smith, Fan-Yun Sun, Li Fei-Fei, Nancy Kanwisher,          [15] Google DeepMind.           TAPNext++: VOTSp2026 point
     Joshua B. Tenenbaum, Daniel L. K. Yamins, and Judith Fan.                 tracking implementation. https : / / github . com /
     Physion: Evaluating physical prediction from vision in hu-                google-deepmind/tapnet/tree/main/tapnet/
     mans and machines. In Advances in Neural Information                      tapnextpp/votsp2026, 2026. Official implementation;
     Processing Systems (Datasets and Benchmarks Track), 2021.                 accessed November 16, 2026. 4, 12
     2                                                                    [16] Koray Kavukcuoglu. Gemini 4 argon: Our next era of frontier
                                                                               intelligence. Google, 2026. Published September 30, 2026;
 [6] Mathilde Caron, Hugo Touvron, Ishan Misra, Hervé Jégou,
                                                                               accessed November 15, 2026. 2
     Julien Mairal, Piotr Bojanowski, and Armand Joulin. Emerg-
                                                                          [17] Christopher Leet, Achyutha Menon, Sravanthi Machcha, Sven
     ing properties in self-supervised vision transformers. In Pro-
                                                                               Koenig, Tzu Kit Chan, and Jay Chooi. The bitter lesson comes
     ceedings of the IEEE/CVF International Conference on Com-
                                                                               to robotics. arXiv preprint arXiv:2610.25287, 2026. 3
     puter Vision, 2021. 4
                                                                          [18] Yi-Xuan Li, Lei Chen, Runyu He, Zhenzhi Wang, Gang-
 [7] Boyuan Chen, Zhuo Xu, Sean Kirmani, Brian Ichter, Danny                   shan Wu, and Limin Wang. MultiSports: A multi-person
     Driess, Pete Florence, Dorsa Sadigh, Leonidas Guibas, and                 video dataset of spatio-temporally localized sports actions. In
     Fei Xia. SpatialVLM: Endowing vision-language mod-                        Proceedings of the IEEE/CVF International Conference on
     els with spatial reasoning capabilities. In Proceedings of                Computer Vision, 2021. 3
     the IEEE/CVF Conference on Computer Vision and Pattern               [19] S. Mathavan, M. R. Jackson, and R. M. Parkin. A theoreti-
     Recognition, 2024. 2                                                      cal analysis of billiard ball dynamics under cushion impacts.
 [8] Yi Chen, Yuying Ge, Yixiao Ge, Mingyu Ding, Bohao Li,                     Proceedings of the Institution of Mechanical Engineers, Part
     Rui Wang, Ruifeng Xu, Ying Shan, and Xihui Liu. EgoPlan-                  C: Journal of Mechanical Engineering Science, 224(9), 2010.
     Bench: Benchmarking multimodal large language models for                  2, 3
     human-level planning. International Journal of Computer              [20] Sean Memery, Kevin Denamganai, Jiaxin Zhang, Zehai Tu,
     Vision, 134:118, 2026. 2                                                  Yiwen Guo, and Kartic Subr. CueTip: An interactive and
 [9] Wei Chow, Jiageng Mao, Boyi Li, Daniel Seita, Vitor                       explainable physics-aware pool assistant. arXiv preprint
     Guizilini, and Yue Wang. PhysBench: Benchmarking and                      arXiv:2501.18291, 2025. 2, 3
     enhancing vision-language models for physical world under-           [21] Mordor Intelligence. Billiards and snooker equipment market
     standing. In International Conference on Learning Represen-               size and share, 2026. January 2026 estimation framework;
     tations, 2025. 2                                                          accessed 12 November 2026. 2
[10] Adrien Deliège, Anthony Cioppa, Silvio Giancola, Meisam J.           [22] OpenAI. GPT-6 Astra: A new generation of intelligence,
     Seikavandi, Jacob V. Dueholm, Kamal Nasrollahi, Bernard                   2026. Accessed November 15, 2026. 2
     Ghanem, Thomas B. Moeslund, and Marc Van Droogen-                    [23] Jiayuan Rao, Haoning Wu, Chang Liu, Yanfeng Wang, and
     broeck. SoccerNet-v2: A dataset and benchmarks for holistic               Weidi Xie. Matchtime: Towards automatic soccer game com-
     understanding of broadcast soccer videos. In Proceedings of               mentary generation. In Proceedings of the 2024 Conference
     the IEEE/CVF Conference on Computer Vision and Pattern                    on Empirical Methods in Natural Language Processing, pages
     Recognition Workshops, 2021. 2, 3                                         1671–1685, 2024. 2, 3


                                                                      9
[24] Joseph Redmon, Santosh Divvala, Ross Girshick, and Ali                 [36] Qian-Ru Zhang, Zheng Wang, Cheng Long, and Siu-Ming
     Farhadi. You only look once: Unified, real-time object detec-               Yiu. Billiards sports analytics: Datasets and tasks. ACM
     tion. In Proceedings of the IEEE Conference on Computer                     Transactions on Knowledge Discovery from Data, 18:1–27,
     Vision and Pattern Recognition, pages 779–788, 2016. 4                      2024. 2, 3
[25] Dian Shao, Yue Zhao, Bo Dai, and Dahua Lin. FineGym:                   [37] Chujie Zheng, Shixuan Liu, Mingze Li, Xiong-Hui Chen,
     A hierarchical video dataset for fine-grained action under-                 Bowen Yu, Chang Gao, Kai Dang, Yuqiong Liu, Rui Men,
     standing. In Proceedings of the IEEE/CVF Conference on                      An Yang, Jingren Zhou, and Junyang Lin. Group sequence
     Computer Vision and Pattern Recognition, 2020. 3                            policy optimization. arXiv preprint arXiv:2507.18071, 2025.
[26] Zhihong Shao, Peiyi Wang, Qihao Zhu, Runxin Xu, Junxiao                     23
     Song, Xiao Bi, Haowei Zhang, Mingchuan Zhang, Y. K. Li,                [38] Artem Zholus, Carl Doersch, Yi Yang, Skanda Koppula, Vior-
     Y. Wu, and Daya Guo. DeepSeekMath: Pushing the limits                       ica Patraucean, Xu Owen He, Ignacio Rocco, Mehdi S. M.
     of mathematical reasoning in open language models. arXiv                    Sajjadi, Sarath Chandar, and Ross Goroshin. TAPNext: Track-
     preprint arXiv:2402.03300, 2024. 23                                         ing any point (TAP) as next token prediction. arXiv preprint
[27] Michael Smith. PickPocket: A computer billiards shark.                      arXiv:2504.05579, 2025. 4
     Artificial Intelligence, 171(16–17):1069–1091, 2007. 2                 [39] Brianna Zitkovich, Tianhe Yu, Sichun Xu, Peng Xu, Ted Xiao,
[28] Ben Wang, Xiaogang Li, Ruochen Gao, Peiyao Xiao,                            Fei Xia, et al. RT-2: Vision-language-action models transfer
     Chengliang Xu, Zeyu Wang, Zichao Chen, Bing Zhao, and                       web knowledge to robotic control. In Proceedings of The 7th
     Hu Wei. BilliardPhys-Bench: Benchmarking physical reason-                   Conference on Robot Learning, pages 2165–2183, 2023. 3
     ing and visual dynamics of multimodal LLMs. arXiv preprint
     arXiv:2605.30900, 2026. 2, 3
[29] Weihan Wang, Zehai He, Wenyi Hong, Yean Cheng, Xiaohan
     Zhang, Ji Qi, Ming Ding, Xiaotao Gu, Shiyu Huang, Bin Xu,
     Yuxiao Dong, and Jie Tang. LVBench: An extreme long video
     understanding benchmark. In Proceedings of the IEEE/CVF
     International Conference on Computer Vision, pages 22958–
     22967, 2025. 2
[30] Zhe Wang, Petar Veličković, Daniel Hennes, Nenad Tomašev,
     Laurel Prince, Michael Kaisers, Yoram Bachrach, Romuald
     Elie, Li Kevin Wenliang, Federico Piccinini, William Spear-
     man, Ian Graham, Jerome Connor, Yi Yang, Adrià Recasens,
     Mina Khan, Nathalie Beauguerlange, Pablo Sprechmann, Pol
     Moreno, Nicolas Heess, Michael Bowling, Demis Hassabis,
     and Karl Tuyls. TacticAI: An ai assistant for football tactics.
     Nature Communications, 15:1906, 2024. 3
[31] Jason Wei, Xuezhi Wang, Dale Schuurmans, Maarten Bosma,
     Brian Ichter, Fei Xia, Ed Chi, Quoc V. Le, and Denny Zhou.
     Chain-of-thought prompting elicits reasoning in large lan-
     guage models. In Advances in Neural Information Processing
     Systems, 2022. 6
[32] World Professional Billiards and Snooker Association. Of-
     ficial Rules of the Games of Snooker and English Billiards.
     WPBSA, 2024. Revised September 2024. Sections 2–3. 2, 3,
     12
[33] Jihan Yang, Shusheng Yang, Anjali W. Gupta, Rilyn Han, Li
     Fei-Fei, and Saining Xie. Thinking in space: How multimodal
     large language models see, remember, and recall spaces. In
     Proceedings of the IEEE/CVF Conference on Computer Vi-
     sion and Pattern Recognition, 2025. 2
[34] Kexin Yi, Chuang Gan, Yunzhu Li, Pushmeet Kohli, Jiajun
     Wu, Antonio Torralba, and Joshua B. Tenenbaum. CLEVRER:
     Collision events for video representation and reasoning. In
     International Conference on Learning Representations, 2020.
     2
[35] Hao Zhang, Hongyang Li, Feng Li, Tianhe Ren, Xueyan Zou,
     Shilong Liu, Shijia Huang, Jianfeng Gao, Lei Zhang, Chun-
     yuan Li, and Jianwei Yang. LLaVA-Grounding: Grounded
     visual chat with large multimodal models. In Computer Vision
     – ECCV 2024, 2024. 2


                                                                       10
                                                  Supplementary Material
     Media scope                     Files    Hours         GB                A.1. Acquisition Checks and Transcript Repair
     WST inventory                    206    583.13     950.34                File availability and usable supervision are separate checks.
     Selected WST sources             175    538.43     872.97                All 206 inventory videos passed container probing; nine
     Derived WST frame parts        1,459    523.21     914.57                recovered videos were integrated with recorded hash checks
     YouTube frame clips               17      4.31       2.96                and 27 decoding samples. These checks do not certify every
                                                                              decoded frame. Original files and transcript versions are
Table S1. Corpus scope at the archived acquisition audit. GB                  preserved so downstream labels can be traced to the exact
denotes 109 bytes of the listed media, not additional disk allocation.        media.
Source and derived rows overlap and must not be added. Frame
                                                                                 The inherited transcripts require repair before they can
parts are not necessarily complete physical frames.
                                                                              support temporal grounding. The saved audit flags 123
                                                                              unique items for text or timing review, including repetitive
                                                                              output and subtitles extending beyond the video. These are
    This supplementary material follows the main paper’s                      screening flags, not a measured ASR error rate. Platform
pipeline. Sections A–C expand data construction; D spec-                      captions are also automatic and are not human reference
ifies metrics and the engine; E describes expert-guided ra-                   transcripts.
tionales; F–H add benchmark, supervised-adaptation, and                          The prepared repair workflow uses voice-activity detec-
exploratory RL analyses; I summarizes reproducibility and                     tion, chunked Whisper large-v3 transcription, word times-
release scope. Supplementary tables, figures, and equations                   tamps, and checks for repetition and out-of-range timing. It
use independent S-prefixed numbering.                                         must preserve the original video clock, distinguish commen-
                                                                              tary from referee speech, and permit empty output when no
                                                                              speech is present. The latest verified record contains a suc-
A. Data Preparation and Provenance                                            cessful audio probe but a subsequently cancelled 79-video
                                                                              rerun; we do not claim that all transcripts were repaired. Vi-
This section expands the data-preparation stage of the main                   sual frame segmentation does not depend on assuming those
paper. A snooker frame is one game, a camera segment is a                     transcripts are correct.
continuous view, and a stroke can span several camera seg-
ments. We distinguish source recordings, exported parts,                      A.2. Frame Splitting and Intermission Removal
source-indexed frame groups, and reconstructed strokes                        A source session spans multiple physical frames and may
rather than adding incompatible units.                                        include breaks. The processing pipeline combines score-
                                                                              board observations with visual evidence to propose frame
Table S2. Supervision and evaluation units. Rationale pairs are               boundaries, retain opening context, and identify intermis-
a subset of training trajectories, not additional examples. Source-           sions. Each exported part preserves its source interval and
indexed groups and retained physical games have different scopes.             frame-group identity; removing a break must not erase the
                                                                              mapping to the source clock.
       Unit                                            Count                      The final conservative policy removes only continuously
                                                                              supported intermission cores of at least 600 seconds after
       Source-indexed frame groups                      1,412
                                                                              boundary protection. Sixty-four cores totaling 14.984 hours
       Exported parts (all sources)                     1,476
       Retained games: train / test                  397 / 17                 were removed, while 188 short or uncertain candidates were
       Reconstructed strokes: train / test        6,398 / 256                 retained. The combined WST and YouTube manifest con-
       Expert-reviewed rationale pairs                  3,283                 tains 1,476 parts in 1,412 source-indexed frame groups, to-
       Camera segments: development / test        314 / 1,073                 taling 527.52 hours. These groups are not independently
                                                                              verified unique games across all sources. Automatic comple-
                                                                              tion and file checks do not establish that every boundary is
    The complete WST inventory contains 206 recordings;                       exact or every break has been removed.
the 175 selected sources total 538.43 hours. Derived frame
files overlap their sources, so neither duration nor storage                  A.3. Score Timelines and Frame-Level Labels
should be summed across these rows. In the combined mani-                     The unit of organization is a physical frame, with time in-
fest, 64 groups have A/B parts; the 1,412 groups are not an                   tervals for changes within it. Scoreboard OCR provides
independently verified cross-source count of unique games.                    score observations and, where visible, the player-to-act in-
The 397/17 games retained for trajectory training/evaluation                  dicator. We use these to propose scoring visits: consecutive
represent a later selection stage.                                            scoring during one turn, rather than a player’s cumulative


                                                                         11
frame score. Current trajectory extraction prioritizes candi-                     Class               Gemini   GPT    DS Claude
date visits of at least 50 points. Raw readings, corrections,                     Standard overhead    99.89 100.00 99.78    99.56
source times, and unresolved jumps should remain separately                       Zoomed overhead      96.77 98.41 87.88     85.25
recoverable.                                                                      Player close-up      99.13 98.79 99.31     98.42
                                                                                  Left-corner view     92.31 86.29 73.41     70.83
    Score constancy is not a defensive label: it can also reflect                 Right-corner view    91.08 85.45 65.00     63.85
a missed pot, delayed scoreboard update, occlusion, or a foul-                    Middle-pocket        57.78 70.00 52.63     37.93
related transition. A single OCR error can persist through                        Other view           80.77 73.12 61.18     54.95
caching and cause a valid visit to be rejected. In an audited
example, the true sequence 67 → 74 → 75 → 82 was read                    Table S3. Seven-class camera F1 (%). Model order and configura-
as 67 → 14 → 15 → 82, which induced an apparent score                    tions match the main camera table; DS denotes DeepSeek.
regression and subsequent jump.
    Our annotation design therefore separates observed score               Reference → prediction              Gem.   GPT      DS    Cl.
events from interpretations such as a safety exchange or an                Right corner → left corner            10     23     50    35
attempt to lay a snooker. When the deficit exceeds the points              Left corner → right corner             0      2     11    23
available from the remaining balls, the trailing player may                Other → middle pocket                  8      8     11    17
seek foul points through snookers [32]; this score state does              Right corner → middle pocket           8      1      0    11
not prove the intention of any particular stroke. It requires
the remaining-ball and legal-phase evidence, not OCR alone.              Table S4. Selected fixed-test confusion counts. Gem., DS and Cl.
Frame-level records should contain interval labels and uncer-            denote the Gemini, DeepSeek and Claude configurations in the
tainty, rather than forcing an entire frame into one tactical            main camera table.
class. The OCR manifest records 548,957 sampled observa-
tions, including 438,218 with frame-score readings. These
repeated observations are neither human ground truth nor                     Corner labels follow example-based camera geometry
counts of strokes or pots. Prioritizing scoring visits biases            rather than literal screen left/right; similar compositions and
the reconstructed dataset toward attacking play; it does not             partial pocket views remain confusable. Fourteen in-context
cover all safety and snooker-setting situations.                         examples do not eliminate these errors, but this study does
                                                                         not isolate the causal effect of context count. Saved API
B. Camera Understanding and View Filtering                               responses include operational retries after truncation and
                                                                         different reasoning budgets; classification accuracy is not
This study tests whether VLMs can replace camera-view de-                first-response format accuracy.
cisions inside the pipeline; it is not an end-to-end evaluation              The production pipeline uses a dedicated DINO filter
of several-hour video understanding. Each query contains                 to select standard-overhead views and retains ambiguous
five chronologically sampled frames from one segment and                 segments for verification. In its archived local audit, all
fourteen labeled in-context examples, and predicts one of                160 selected segments were correct and one positive was
seven camera classes. The 314 development and 1,073 test                 missed: 100% precision and recall 160/161 on that audit.
segments come from the same match, so this experiment                    This supports the operational choice of a specialized filter,
does not establish cross-tournament or cross-broadcaster                 not a guarantee of error-free filtering across all matches.
generalization.
   The camera study uses human-assigned labels. Annota-                  C. From Camera Segments to Stroke Trajecto-
tion provenance distinguishes model suggestions from inde-                   ries
pendent review: an earlier overhead-filter audit contained
382 subsequently bulk-accepted suggestions, which are not                Camera cuts are not stroke boundaries. PySceneDetect pro-
independent ground truth for that filter merely because of               poses camera segments, while score timelines and static–
a label-field name. The seven-class study uses a later label             moving–static evidence propose stroke intervals; adjacent
revision; the earlier filter audit and camera results are not            views belonging to one stroke are associated by source time.
pooled into one independent validation set.                              Replays retain a separate temporal relationship rather than
   Class F1 is 2T P/(Nreference +Npredicted ), and macro-F1              becoming new strokes, and cross-view association does not
weights the seven classes equally. All 1,073 segments have               concatenate two viewpoints into one pixel coordinate system.
final outputs. Overall accuracy is 88.54%–96.09%, with
standard-overhead F1 of 99.56%–100.00%; middle-pocket
                                                                         C.1. Localization, Tracking, and Event Reconstruc-
and other-view F1 remain 37.93%–70.00% and 54.95%–
                                                                               tion
80.77%, respectively. High aggregate scores therefore do                 In the point-tracking branch, we initialize TAPNext++
not guarantee that automatic editing preserves and joins                 512 [15] with a unique above-threshold YOLO cue-ball
every relevant view correctly.                                           candidate inside the table; ambiguous initialization is de-


                                                                    12
ferred. Once initialized, the tracker runs on every frame                D. Evaluation Definitions and Engine Scope
without truncating motion when a frame-level detection is
missed. If initialization occurs after the beginning of a cam-           The benchmark separates visual state, planning reference
era segment, earlier positions are recovered by tracking the             agreement, and physical prediction. P1 evaluates current-
preceding images in reverse, before reinitializing the for-              position localization; P2 and the stopping point measure
ward state. Tracking resets at camera boundaries and retains             agreement with recorded choices; whole-route distances and
                                                                         engine checks evaluate prediction. A single pre-strike image
source timestamps and visibility flags so that low-visibility
                                                                         does not uniquely determine speed, spin, or optimal strategy,
model estimates remain identifiable.
                                                                         so reference disagreement does not automatically invalidate
    Stroke extraction requires semantic events rather than               an alternative shot choice.
polyline vertices alone. Static–moving–static intervals pro-                Models return full-image coordinates normalized to 0–
vide candidate stroke boundaries; event reconstruction then              1000 and event types; distance metrics are computed af-
distinguishes the pre-strike cue-ball centre, first contact, sub-        ter conversion to the original 1920 × 1080 image pixels.
sequent rebounds, and stopping position. Our qualifying-                 Mean distances over valid outputs and threshold accura-
video extraction branch also uses frame-level YOLO associa-              cies over all 256 inputs are reported separately; absent final
tion and local ball-contour recovery to supply measurements              routes never count as successes. Training rewards using post-
for this reconstruction stage. The resulting stroke representa-          contact paths or other normalizations are not numerically
tion is distinct from raw point-tracker output: the cue-ball             interchangeable with these distances.
route is represented separately from the target ball and its
potting direction. We store dense observations separately                D.1. Endpoint and Route Metrics
from event nodes so that a gap boundary or localization jit-             To separate static visual perception from alignment with
ter is not labelled as a collision merely because it creates a           demonstrated shot choices, we evaluate three key endpoints
polyline vertex.                                                         u ∈ {P1 , P2 , Pstop } (where Pstop denotes the route end-
                                                                         point) using per-endpoint coordinate MAE and Euclidean
   Direct observations, reconstructed segments, and unre-                threshold accuracy Acc@r across N evaluation strokes:
solved gaps must remain distinguishable. Completing coor-
dinates does not make a route independently verified. The                                1 (︁                          )︁
                                                                              MAE(u) =        |x̂u − xu | + |ŷu − yu | ,
obstructed Wilson–Moody processing study illustrates this                                2
distinction: its recorded first batch produced 173 candidates                                    N                                  (S1)
                                                                                         100 ∑︂ (︂ (i)                    )︂
in eight delivered frame reports, of which 55 passed pro-                    Acc@r (u) =            I ∥û − u(i) ∥2 ≤ r .
                                                                                          N i=1
grammatic completeness checks. These counts are neither
precision nor recall. Another frame’s delivery was blocked
                                                                         In the main leaderboard, P1 MAE and radar metric P1 @20
because an input image occurred after the strike.
                                                                         (r = 20 px) measure static visual grounding, whereas P2
    Scoreboard errors can also remove valid visits before                MAE, P2 @20 (r = 20 px), Stop MAE, and Stop@80 (r =
tracking begins. In a separate audit, isolated digit errors              80 px) serve as planning reference-agreement proxies that
propagated through caching and monotonic-score checks,                   quantify how closely predicted contact and stopping choices
causing entire visits to be rejected. Therefore, an unselected           match recorded play.
segment does not imply that no scoring action occurred. The                 To evaluate whole-route geometric discrepancy when
annotation representation links source time, frame/stroke                vertex counts n and m differ, both polylines are resam-
identity, table calibration, ball centers, dense tracks, sparse          pled by equal arc length into K = 64 ordered points,
events, and visibility. YOLO training uses human ball anno-              Ŝ = (ŝ1 , . . . , ŝK ) and S = (s1 , . . . , sK ). We compute
tations; the cue-ball center and object-ball centers are stored          bidirectional Chamfer distance and order-preserving discrete
separately. The first-contact point denotes the cue-ball center          Fréchet distance:
at impact, not the struck object ball center, a distinction that                                        K
directly affects P2 error and contact-envelope validation.                                         1 ∑︂
                                                                              Chamfer(Ŝ, S) =          min ∥ŝa − sb ∥2
                                                                                                  2K a=1 b
   Post-strike footage can construct reference trajectories,
                                                                                                            K
but evaluation inputs contain only the pre-strike image and                                            1 ∑︂                         (S2)
                                                                                                  +         min ∥sb − ŝa ∥2 ,
legally-on color. Later observations used for labels are kept                                         2K     a
                                                                                                         b=1
separate from student inputs to avoid future-information
leakage. Audits check both image timing and reference                          Fréchet(Ŝ, S) = min        max ∥ŝa − sb ∥2 ,
                                                                                                  π∈ΠK (a,b)∈π
completeness: completing a route neither validates a suppos-
edly pre-strike input nor independently verifies its physical            where ΠK denotes the set of monotone order-preserving cou-
accuracy.                                                                plings over {1, . . . , K}. Chamfer captures spatial proximity,


                                                                    13
whereas discrete Fréchet penalizes sequential disorder and                     Model                  Failed   Assessed   Fail (%)
worst-case path excursion.                                                     GPT-6.1 Sol               49        256       19.1
                                                                               Gemini 3.8 Flash          64        256       25.0
D.2. Physics and Pass Metrics                                                  DeepSeek V4.1 Flash      164        256       64.1
                                                                               Claude Sonnet 5.5        183        256       71.5
Low distance to a reference route does not guarantee physi-                    Qwen3.8-27B (base)       173        256       67.6
cal validity, as a predicted path may still go out of bounds,                  Claude Opus 5.5           47        254       18.5
miss the target’s contact envelope, or violate rebound geom-                   GPT-6 Astra               56        256       21.9
etry. Our self-implemented physical-validation engine maps                     Gemini 4 Argon            36        256       14.1
                                                                               Qwen4 Max                 52        256       20.3
coordinates to a 1000 × 2000 canonical table and evaluates
three decidable constraint families: (1) table containment
                                                                        Table S5. Physical-failure counts. The denominator contains valid
ctab (τ̂ ) ∈ {0, 1}, testing whether all vertices lie within            routes with at least one decidable physical check; each stroke
table boundaries; (2) first-contact geometry (Contact)                  contributes at most one failure.
ccnt (τ̂ ) ∈ {0, 1, na}, testing start consistency, the target
ball’s contact envelope, forward approach side, and absence
of earlier obstacle-ball collisions along P̂1 → P̂2 ; and (3)           RMSE ≤ 200 px, rectified departure-direction error ≤ 60◦ ,
declared cushion rebound (Cushion) ccsh (τ̂ ) ∈ {0, 1, na},             table containment, collision-direction evidence, a reference-
testing rail proximity, valid incoming/outgoing normal di-              aware contact check, and applicable cushion/event condi-
rections, and nondegenerate segments for declared rebounds              tions (tolerances and denominators are in the supplement).
(an omitted cushion declaration is not counted as a pass).
Let V denote valid routes with at least one decidable check             D.3. Engine Tolerances and Unknown States
and F ⊆ V denote routes failing at least one check; the                 Our self-implemented physical-validation engine checks ta-
stroke-level physical failure rate is                                   ble containment, legal first-contact geometry, and declared
                  {︁       ⃓
             F = τ̂ ∈ V ⃓ ctab = 0 ∨ ccnt = 0 ∨ ccsh = 0 ,
                                                            }︁          cushion events. The current implementation maps coor-
                                                                        dinates to a 1000 × 2000 canonical table, using a con-
                      |F |                                              tainment margin of 15, a rail-proximity band of 75, and
PhysicalFail = 100         .
                      |V |                                              a normal-direction tolerance of 3 in canonical-table units.
                                                          (S3)          First-contact checks include start consistency, the contact en-
   Because a table layout may admit multiple legal object               velope, approach side, and earlier obstacle intersections;
balls, comparing post-contact routes against a single record-           cushion checks require rail proximity, consistent incom-
ing across all strokes conflates choosing an alternative tar-           ing/outgoing normal directions, and nondegenerate segments.
get with failing post-contact physics. To control for target            Tangential events or ambiguous corner assignments can re-
choice, we gate on the P2 -eligible subset Em where the pre-            main undecidable.
dicted first contact aligns with the recorded shot, and define
                                                                            Physical Fail uses valid routes with at least one decidable
two complementary conditional metrics—Prediction Pass
                                                                        check as its denominator and routes with any explicitly failed
(PredPass) and Condition Pass (Passcond ):
                                                                        check as its numerator. Multiple violations in one stroke are
                                                                        counted once; undecidable or inapplicable checks are neither
               {︂                 ⃓                         }︂
                                       (i)    (i)
       Em = i ∈ {1, . . . , N } ⃓ ∥P̂2 − P2 ∥2 ≤ 20 px ,
                                  ⃓
                                                                        failures nor passes. Opus has 254 assessable routes and each
                 |Jm |                           |Am |                  other model has 256, within the same 256-stroke cohort. The
PredPass = 100         ,       Passcond = 100          ,                engine validates the implemented physical constraints rather
                 |Em |                           |Em |
                                                                        than certifying complete dynamics for unspecified speed,
                 |Am |
  Passfull = 100       .                                                spin, or friction; absence of an explicit failure does not imply
                  N
                                                            (S4)        that every check was supported by evidence.
Their design purposes and criteria are distinct: (1) PredPass
isolates physical-geometry feasibility after aligning first con-
                                                                        D.4. Prediction Success and Coverage
tact, without referencing recorded stopping positions or de-            Prediction Pass is computed per stroke within P2 Euclidean
parture directions; a stroke i ∈ Jm ⊆ Em must jointly pass              error at most 20 pixels. Predictions must be valid, lie in-
table containment, independent first-contact and forward-               side the table, and pass independent first-contact geometry
incidence checks, post-contact tangent direction (≤ 90◦                 and forward-incidence checks, with post-contact deviation
from the theoretical tangent), and all applicable declared              from the theoretical tangent at most 90◦ . A negative contact-
cushion checks (enabled when > 3 real points declare a                  detector result unsupported by the reference self-check be-
rebound). (2) Passcond additionally requires agreement                  comes unknown rather than being replaced by reference-
with the recorded demonstration: a stroke i ∈ Am ⊆ Em                   contact proximity as an independent pass. After trailing
must satisfy start Euclidean error ≤ 10 px, stop coordinate             padding is removed, cushion checks apply only when there


                                                                   14
      Model                       Eligible Pass Fail Unknown Rate          passed/assessable counts for contact and cushion checks.
      GPT-6.1 Sol                    218   104   36      78   47.7         These automatic statistics are not fully human-verified accu-
      Gemini 3.8 Flash               222    87   53      82   39.2
      DeepSeek V4.1 Flash            174    34   81      59   19.5
                                                                           racy estimates.
      Claude Sonnet 5.5              122    23   69      30   18.9            The current 200-pixel/60◦ thresholds retain an earlier
      Qwen3.8-27B                    128    28   63      37   21.9
      Claude Opus 5.5                213    83   57      73   39.0
                                                                           frozen policy. The calibration record archived on 12 Novem-
      GPT-6 Astra                    217   105   35      77   48.4         ber searched stopping RMSE thresholds {80, 120, 160, 200}
      Gemini 4 Argon
      Qwen4 Max
                                     214
                                     211
                                            97
                                            69
                                                 49
                                                 67
                                                         68
                                                         75
                                                              45.3
                                                              32.7
                                                                           and departure thresholds {20, 40, 60}◦ , requiring at least
      CoT SFT (initial)              170    41   82      47   24.1         five automatic passes and calibration precision at least 0.85,
      CoT SFT (reported repeat)      173    41   81      51   23.7
                                                                           then maximizing recall. In that historical record, 51 eligible
                                                                           human labels from five calibration frames yielded 19 true
Table S6. Prediction Pass accounting. Eligible denotes P2 error at
                                                                           and three false automatic passes; twelve designated valida-
most 20 pixels; Rate is Pass/Eligible in percent, retaining unknown
cases in the denominator.
                                                                           tion frames had no eligible human labels. These historical
                                                                           records do not validate the newly added models. Current
                                                                           full-cohort acceptance should therefore be read as coverage
are more than three real points and a declared cushion, and                under a frozen screen, not held-out human accuracy.
all declared cushions must pass. Inapplicable cushions do                     The frozen Condition screen has no whole-route Fréchet
not count as individual cushion successes; missing evidence                or Chamfer threshold and does not require every reference
is not a joint pass.                                                       event to be reproduced. It checks declared events and con-
    The joint-geometry rate excludes reference stopping and                ditions on the start, contact, departure, and stop. A short
departure-similarity thresholds and differs from Condition                 route can therefore pass while omitting later recorded behav-
Pass, which permits a reference-evidence fallback; neither is              ior; pass rates must be read alongside route distances, event
the complement of Physical Fail. Models can have different                 coverage, and qualitative cases.
P2 -eligible sets, so we report numerators, denominators,
unknown counts, and cohort coverage, and supplement the                    E. Expert-Guided Rationale Construction
supervision comparison with shared-P2 -eligible samples.                   Training subset. The reported SFT-CoT checkpoint uses
                                                                           3,283 retained rationale-bearing examples, rather than all
D.5. Reference-Conditioned Screening
                                                                           6,398 training trajectories. The filtering counts below de-
The frozen screen uses ∥P̂1 − P1 ∥2 ≤ 10 and ∥P̂2 −                        scribe this training subset.
P2 ∥2 ≤ 20 in√original-image pixels. Stopping RMSE is                          Snooker-expert guidance shaped and refined the teacher
∥P̂n − Pn ∥2 / 2 ≤ 200, distinct from the main table’s coor-               prompt: work backward from the potting line to first-contact
dinate MAE. Departure error is the absolute angle between                  geometry, relate post-contact cue-ball motion to positional
predicted and reference P2 → P3 after table rectification,                 play, and explain the next two shots. During red–color alter-
bounded by 60◦ . Collision-direction evidence must be avail-               nation, explanations identify the color to position for after
able, indicate forward incidence toward the recorded target,               a red and the next red by its center in the current image
and have tangent deviation at most 90◦ . Missing or reversed               after a color. Gemini 4 Argon generates explanations from
direction evidence requires review; the angle gate does not                the original pre-strike image, reference route, and available
prove impossibility for every spin state.                                  current-shot and continuation evidence. Continuation associ-
   The route must remain inside the table. Declared cushion                ations retain their coordinate-frame scope, and the teacher
events must pass the cushion check. An intermediate turn                   is instructed not to assert unsupported spin, exact angles, or
or secondary ball-contact event must match the reference                   guaranteed pots.
event type at the same index within 40 original-image pixels;                  Teacher-explanation generation is separated from student-
otherwise it requires review. A failed first-contact geometry              answer assembly. Structured teacher outputs cover layout,
check rejects the prediction when the same check accepts                   the current pot, the cue-ball route, and the next two shots,
the recorded reference. If the reference check itself lacks                with a separate audit field for uncertainty or conflict. Au-
support, reference proximity can anchor contact with a warn-               tomated checks cover output structure, ball colors, pockets,
ing rather than treating the detection inventory as decisive.              ball centers, event order, and explicit copying of reference
Therefore, Pass is a reference-supported screen and need not               cue-ball coordinates; geometry checks additionally screen
be a strict subset of the separate Contact column’s passes.                conflicts between first contact and the potting line. Devel-
   The reported automatic counts apply the same frozen                     opment reviewed two-shot and then eight-shot pilots; bulk
rules without model-specific review exclusions. Earlier                    processing also recorded image-based spot checks of 12 and
manually filtered counts are not mixed with these numer-                   18 examples covering direct, one-cushion, and multi-cushion
ators. Table S7 reports distance coverage, P2 -eligible                    routes. The final CoT data are reviewed by three human
counts, automatic passes, and both rates; Table S9 gives                   experts.


                                                                      15
                Model                    Distance coverage     P2 eligible   Auto pass    Conditional (%)    Full cohort (%)
                GPT-6.1 Sol                        256/256        218/256           73                33.5               28.5
                Gemini 4 Argon                     256/256        214/256           65                30.4               25.4
                Claude Opus 5.5                    254/256        213/256           64                30.0               25.0
                GPT-6 Astra                        256/256        217/256           64                29.5               25.0
                Gemini 3.8 Flash                   256/256        222/256           58                26.1               22.7
                Qwen4 Max                          256/256        211/256           44                20.9               17.2
                DeepSeek V4.1 Flash                256/256        174/256           29                16.7               11.3
                Qwen3.8-27B (base)                 256/256        128/256           15                11.7                5.9
                Claude Sonnet 5.5                  256/256        122/256           10                 8.2                3.9

Table S7. Automatic acceptance in the 15 November 2026 snapshot, ranked by full-cohort rate. Conditional rates divide automatic passes
by model-specific P2 -eligible counts; full-cohort rates divide by all 256 inputs. Continuous distances average over valid subsets. All nine
models use the same automatic rule without model-specific human exclusions.


    Teacher Prompt for Evidence-Grounded Snooker Coaching

    Task. Inspect {pre-shot image} and the teacher-only {shot evidence}. Write concise first-person coaching notes for
    the recorded shot, normally 300–750 English words and no more than 1,000. Use only the image and supported evidence; do not
    invent competing pots or guaranteed outcomes.
    • Read the layout. Locate the visible cue ball and relevant object balls. Estimate cue_start independently in full-image
      0–1000 coordinates; describe the selected ball in layout.
    • Explain the current pot. In current_shot, name the selected ball, supported pocket, contact side, and incoming approach.
      Work from the object-ball potting line to cue-ball contact geometry. Do not name a pocket if its line is unknown.
    • Trace positional play. In cue_route, explain the initial departure, every supported cushion or secondary contact in order, and
      the stopping region using visible landmarks. Do not copy reference cue-ball coordinates, point IDs, or unsupported spin, power,
      and exact angles.
    • Plan the next two shots. In next_shot, identify the color to position for after a red, or identify the next red by its current-image
      center after a color. In third_shot, explain the following target and angle when supported; otherwise use null. Preserve
      each coordinate’s image-frame scope.
    • Audit separately. Use teacher_audit with status supported, uncertain, or conflict and an issues list. Do not
      rationalize contradictions or mention private reference evidence inside the coaching notes.
    • Return one JSON object only: cue_start, layout, current_shot, cue_route, next_shot, third_shot,
      teacher_audit. No answer tags, Markdown fences, or student route answer. Each description is a single paragraph.
    Teacher-only       evidence:         {reference route; supported object-ball potting line; next two
    targets; coordinate scopes; uncertainty flags}.
    Student assembly: use the original image/task prompt, the retained coaching explanation, and the unchanged reference trajectory
    as its final answer. Audit fields and future evidence are not student inputs.


Figure S1. Editable teacher-prompt template, condensed from the actual schema. Private labels support explanation construction, not student
inference. The teacher emits a structured rationale; the final trajectory is assembled separately. Suppressing explicit reference wording does
not establish independent or causally faithful reasoning.


   Targeted repair retained 1,669 existing candidates and                 servations retain missingness flags without fabricated route
recovered 1,614 of 1,747 held examples, yielding 3,283 final              points. Final examples reuse images and unchanged refer-
rationale–trajectory pairs (51.3% of the 6,398 unique train-              ence trajectories from the 6,398-stroke training set, with no
ing strokes), not 3,283 additional strokes. The remaining                 image overlap with the 256 evaluation strokes. The ratio-
3,115 strokes have trajectory labels without retained ratio-              nales are conditioned on reference answers and continuation
nales. Of the held candidates, 133 were excluded: 121 still               evidence; suppressing explicit reference wording does not
required verification of first-contact geometry or event or-              establish independent or causally faithful reasoning.
der, and 12 teacher explanations failed checks after retries.
Cases with localized events but missing intermediate ob-                    The main paper’s coaching example illustrates why
                                                                          endpoint-only supervision is incomplete. Without an easy


                                                                     16
  Model                    Inside table ↑   Tangent reversal ↓              Model                           Contact       Cushion
  GPT-6.1 Sol            100.0 (256/256)        21.9 (40/183)               GPT-6.1 Sol              81.0 (200/247)   90.5 (38/42)
  Gemini 4 Argon         100.0 (256/256)        24.5 (45/184)               Gemini 4 Argon           89.9 (222/247)   81.5 (66/81)
  Claude Opus 5.5         99.2 (254/256)        34.1 (61/179)               Claude Opus 5.5          80.6 (199/247)   93.3 (28/30)
  GPT-6 Astra            100.0 (256/256)        19.7 (35/178)               GPT-6 Astra              78.9 (195/247)   80.0 (32/40)
  Gemini 3.8 Flash        97.3 (249/256)        22.4 (39/174)               Gemini 3.8 Flash         76.1 (188/247)   98.8 (82/83)
  Qwen4 Max              100.0 (256/256)        42.7 (76/178)               Qwen4 Max                79.4 (196/247)   83.9 (26/31)
  DeepSeek V4.1 Flash     94.5 (242/256)        35.0 (64/183)               DeepSeek V4.1 Flash       35.6 (88/247)   78.6 (44/56)
  Qwen3.8-27B (base)      94.9 (243/256)        31.0 (58/187)               Qwen3.8-27B (base)        34.4 (85/247)   67.9 (38/56)
  Claude Sonnet 5.5       91.4 (234/256)        32.3 (61/189)               Claude Sonnet 5.5         29.1 (72/247)   53.7 (36/67)

Table S8. Additional diagnostics on the same 256-stroke cohort.        Table S9. Denominators for the main-table physical constraints.
Values are percentages (passed/judged or reversal/measurable).         Values are percentages (passed/assessable). Cushion checks assess
                                                                       only declared events.

direct red-ball continuation, one route develops a red toward
a pocket, another preserves a direct position but leaves a
longer next shot, and a third develops the cluster before link-        these are observational strata rather than controlled exper-
ing to the red above and right of the black. An explanation            iments. Alongside conditional physical passes, we report
should distinguish intention, visible geometry, and outcomes           routes declaring fewer cushions than the reference to expose
dependent on execution parameters rather than declare every            event omissions hidden by short predictions. With only 24
candidate guaranteed to succeed.                                       multi-cushion strokes, we do not fit a general complexity
                                                                       law.
E.1. Teacher–Student Information Boundary
The teacher can access reference routes, supported potting
lines, and evidence from the next two shots to construct train-        F.2. Expert Route Evaluation
ing explanations; student inference receives neither those
                                                                       Three semi-professional experts independently annotate the
labels nor audit fields. Explanation quality is also distinct
                                                                       256 images before their routes are aggregated to one per im-
from physical realizability: review by three experts can re-
                                                                       age. The interface shows the unmarked pre-strike image and
duce unsupported statements without measuring every force
                                                                       the same legally-on-color rule, without reference or model
and spin parameter. We treat these explanations as supervi-
                                                                       routes. Aggregated routes comprise 137 three-point, 99 four-
sion, not independent ground truth for causal reasoning.
                                                                       point, and 20 five-point predictions. Individual ability or
                                                                       inter-rater variance cannot be inferred from this aggregate,
F. Additional Benchmark Analyses                                       and prior image exposure was not measured.
All models share the 256 strokes, references, and scoring                  The audit flags six possible object-center clicks at P2 , five
rules. Continuous distances use valid results: 254 for Opus            possible alternative legal reds, fifteen declared-cushion con-
and 256 for the other configurations in the nine-model com-            flicts, and 44 contact conflicts whose reference self-check
parison. Qwen4 Max receives an additional coordinate ex-               also fails. These overlapping flags are not confirmed error
planation with image dimensions, the normalization formula,            totals. A nine-case purposive review confirms two object-
and a synthetic center-point example; shared data and scor-            center clicks and two secondary-contact/cushion-type confu-
ing do not imply identical wording in every prompt.                    sions; it cannot estimate random-sample accuracy.
    The tangent-reversal diagnostic uses 204 available
recorded target/pocket lines, excluding near-normal inci-
dence within 3◦ and degenerate departures. It compares                 F.3. Small-Scale Planning Development
the post-contact direction with the incoming direction af-
ter removing the component along the target line, counting             A separate 16-stroke study compares ten saved prompt con-
deviations above 90◦ as reversals. It is conditional on the            figurations within one scoring visit: twelve no-cushion, three
recorded target choice and does not certify full dynamics.             one-cushion, and one multi-cushion route. Models declare
                                                                       current and next targets in addition to a route, with coverage
F.1. Reference-Cushion Strata                                          between 13/16 and 16/16. Repeated development access and
Reference routes define 142 no-cushion, 90 one-cushion, and            changing target/answer contracts make this an interface and
24 multi-cushion strokes before inspecting model outputs.              failure-mechanism diagnostic, not an independent planning
No cushion does not mean no secondary ball contact, and                leaderboard or a causal comparison of prompting methods.


                                                                  17
Table S10. Stratification accounting. Each stratum gives valid responses / P2 -eligible responses / joint physical passes. Omission counts
report fewer declared cushions than recorded among valid reference-cushion routes (not a replacement for the frozen Prediction Pass).
Invalid outputs never count as passes.

                        Model                     0 cushions     1 cushion      ≥ 2 cushions      Omitted: 1   Omitted: ≥ 2
                        Gemini 4 Argon        142 / 115 / 53   90 / 82 / 35       24 / 17 / 9         46/90           23/24
                        Claude Opus 5.5       141 / 112 / 44   89 / 84 / 34       24 / 17 / 5         70/89           24/24
                        GPT-6 Astra           142 / 120 / 56   90 / 79 / 41       24 / 18 / 8         66/90           24/24
                        Qwen4 Max             142 / 116 / 35   90 / 76 / 28       24 / 19 / 6         75/90           24/24
                        GPT-6.1 Sol           142 / 114 / 54   90 / 85 / 40      24 / 19 / 10         68/90           24/24
                        Gemini 3.8 Flash      142 / 121 / 43   90 / 82 / 36       24 / 19 / 8         49/90           23/24
                        DeepSeek V4.1 Flash    142 / 91 / 18   90 / 67 / 14       24 / 16 / 2         64/90           24/24
                        Claude Sonnet 5.5      142 / 61 / 13    90 / 48 / 9       24 / 13 / 1         71/90           24/24
                        Qwen3.8-27B (base)     142 / 68 / 15    90 / 47 / 8       24 / 13 / 5         73/90           23/24
                        27B-expert             142 / 87 / 23   89 / 70 / 15       24 / 16 / 3         60/89           24/24
                        Human (3 experts)     142 / 120 / 50   90 / 79 / 31       24 / 22 / 9         22/90           19/24


Table S11. Stage-level necessary-geometry diagnostics within the same model-specific P2 -eligible strata. Contact is the joint first-
contact/forward-incidence/tangent-side check (passed/eligible); rebound is the declared cushion check (passed/applicable). No applicable
rebound is shown as –, not success. These checks do not assess an omitted event or full spin-dependent dynamics.

                                                       0 cushions                1 cushion             ≥ 2 cushions
                            Model                  Contact     Rebound     Contact    Rebound       Contact    Rebound
                            Gemini 4 Argon          54/115       14/16        39/82       36/44        9/17        8/9
                            Claude Opus 5.5         44/112         1/1        34/84       15/17        5/17        1/1
                            GPT-6 Astra             57/120         1/2        42/79       17/21        8/18        3/4
                            Qwen4 Max               35/116         4/4        29/76       10/13        6/19        4/5
                            GPT-6.1 Sol             55/114         4/5        41/85       18/20       10/19        5/5
                            Gemini 3.8 Flash        44/121       26/27        38/82       37/37        8/19      10/10
                            DeepSeek V4.1 Flash      18/91        7/10        16/67       14/19        2/16        4/4
                            Claude Sonnet 5.5        13/61        6/14         9/48         7/8        1/13        2/2
                            Qwen3.8-27B (base)       19/68       12/18        10/47        9/13        5/13        1/1
                            27B-expert               26/87       18/24        16/70       19/23        3/16        4/5
                            Human (3 experts)       57/120       16/25        32/79       56/59       10/22      14/15



G. Supervised Adaptation and Matched Diag-                                    hit the generation limit; all 217 completed answers contain
    nostics                                                                   nonempty, closed thinking. Failures remain in the 256-input
                                                                              denominator, whereas distance means use completed out-
The two 27B adapters are independently initialized from                       puts.
the same base and trained for two epochs. Point SFT uses                          The no-thinking retest achieves P2 MAE 30.36 pixels,
6,398 examples and expert uses a 3,283-example subset,                        Stop MAE 157.30, and Fréchet 285.39. It is a new inference
not additional data. Training minimizes supervised token                      run and is not pooled by best score with the historical 59/256
cross-entropy without an RL reward.                                           passes. On the same 217 strokes completed by the thinking
   Point SFT supervises answers without rationales; ex-                       model, no-thinking and thinking pass Condition on 47 and
pert supervises rationales and final answers, including cur-                  26 strokes, respectively; truncation alone does not explain
rent/next targets and event-typed routes. Both use AdamW                      the difference. Prompt and budget also change, so this is not
(β1 = 0.9, β2 = 0.999, zero weight decay, gradient clipping                   an isolated ablation of the thinking mechanism.
at 1), training sequence length 4,096, and language-layer                         Distribution curves use original frequencies at integer
LoRA with frozen original weights and vision modules. Dif-                    counts, joined by shape-preserving piecewise cubic interpo-
ferent supervised tokens make absolute losses unsuitable for                  lation. They are not kernel-density estimates, and area under
comparing physical understanding across models.                               a curve has no probability interpretation. Each denominator
   The main comparison uses base, concise-thinking point                      is the training count or all 256 evaluation inputs, without
SFT, and expert with total generation budgets of 32,768,                      renormalizing over completed outputs.
4,096, and 16,384 tokens. Point SFT’s requested 800-token                         To separate denominator changes, we also compare com-
reasoning target is soft; the hard limit includes thinking                    mon contact-eligible subsets. Base and expert share 105
and the final answer. All 39 unfinished point-SFT outputs                     strokes: Prediction passes are 22 and 30, and Condition


                                                                      18
                 Setting       Protocol          Valid        P1 MAE      P2 MAE        Stop MAE     Chamfer    Fréchet    Contact pass
                 Route         Route         16/16               1.84           48.80      145.12       61.35    251.68           9/16
                 P1            Plan          15/16               2.11           37.47      100.06       35.37    183.17          10/16
                 P2            Plan          16/16              27.30           90.92      167.83       97.45    316.41           3/16
                 P3            Plan          16/16               2.34           46.31      143.76       52.74    236.67           7/16
                 P4            Plan          16/16               1.97           28.91      113.45       40.90    182.65           8/16
                 P5            Plan          16/16               3.79           57.92      134.10       60.27    228.87           8/16
                 P6            Plan          16/16               1.97           42.92      161.08       64.20    267.52           3/16
                 P7            Plan          16/16               2.17           33.57      108.92       39.75    189.79           7/16
                 P8            Plan          14/16              22.05           45.35      144.85       60.92    249.02           8/16
                 P9            Plan          13/16               9.89           25.30      122.49       46.94    204.13          10/16

Table S12. All saved Qwen3.8-27B settings on the same 16-stroke planning-development cohort. Route uses route-only output; P1–P9
declare current and next targets. Distances are conditional means in pixels against the recorded route, not scores of alternative-plan quality.
Contact checks additionally enforce the declared target for the Plan protocol.


Table S13. Training configuration. Time spans first-to-last Tensor-                     gains under these configurations; it does not establish an
Board loss records, including intervening checkpoint overhead but                       independent causal effect of CoT supervision.
excluding earlier initialization and saving after the last record.
                                                                                        G.1. Repeated Inference with the Same Weights
                                           Point SFT                   Expert
                                                                                        The reported CoT model is trained on the 3,283 rationale–
   Training examples                        6,398                     3,283             trajectory pairs described above and evaluated at checkpoint
   Epochs / updates                       2 / 398                   2 / 204             204. Both base and SFT-CoT configurations enable medium-
   LoRA rank / scaling                    16 / 32                   16 / 32             effort thinking; the base uses a normal generation cap of
   Global / per-device batch                32 / 1                    32 / 1            32,768 tokens, versus 16,384 for CoT. Their prompts and
   Devices / precision                  8 / BF16                  8 / BF16
                                                                                        answer contracts also differ, preventing an interpretation of
   Peak learning rate                  2 × 10−5                  2 × 10−5
                                                                                        configuration differences as an isolated causal effect of CoT
   Warmup / schedule                 5% / cosine               5% / cosine
   Training time (min)                      110.0                      62.5             supervision.
   First / last token loss          0.945 / 0.476             1.298 / 0.615                 The main tables and analysis consistently report the sec-
                                                                                        ond inference run with the same weights: 255/256 valid
                                                                                        routes, 173 contact-eligible responses, 41 Prediction Passes
Table S14. Inference settings of the same point-SFT weights. One                        (23.7%), and 31 Condition Passes (17.9%). This run was
generation per input; no per-case best-of selection. Conditional
                                                                                        selected for its higher Condition Pass; the initial run yielded
rates use each row’s eligible subset.
                                                                                        254 valid routes, 170 eligible responses, 41 Prediction Passes
                                                                                        (24.1%), and 23 Condition Passes (13.5%). Both runs use
                       Final     P2 eligible         Prediction    Condition
                                                                                        the same weights, prompt, and thinking configuration. The
  Thinking off          256                196           83/196         54/196          repeat is not an independent training seed, and reported met-
  Concise thinking      217                145           40/145         26/145
                                                                                        rics are not assembled from per-metric best values across
                                                                                        runs.
Table S15. Original point-count frequencies. 0 denotes no final
route, not a zero-point trajectory. Rare long routes are retained.

                           3           4         5       6     7   8      0
     Train              3547      2307      488          53    2   1      0
     Test                133        94       24           4    1   0      0
     Point SFT (on)      176        41        0           0    0   0     39
     Expert (on)         176        77        1           1    0   0      1
     Point SFT (off)     181        69        6           0    0   0      0



passes 13 and 21. Thinking point SFT and expert share
121 strokes: Prediction passes are 37 and 29, and Condi-
tion passes 24 and 21. Thus, expert’s contact-coverage gain
does not automatically translate into conditional physical


                                                                                   19
G.2. A Successful Single-Cushion Comparison
To complement the local three-point improvements of our RL model below, we show a four-point prediction from a flagship
model. This example requires a bottom-cushion encounter and a return segment after first contact, beyond locating the target
ball. We inspect the full event sequence, motion directions, and stop. This is a post-hoc qualitative example, not a new
success-rate estimate.
                             Reference                                                      Gemini 4 Argon




Figure S2. Reference agreement on a single-cushion stroke. Left: recorded reference; right: the original Gemini 4 Argon prediction, using
the same source image and crop. Numbers indicate start, first contact, cushion, and stop; arrows follow motion order. The model preserves
travel toward the bottom cushion followed by a return, but its stop remains left and below the reference rather than exactly reconstructed.

What succeeds. In this Stuart Bingham stroke, the model                    Gemini 4 Argon — model answer
predicts first contact and retains both the bottom-cushion                {"points": [[589.5,628.8],
encounter and the subsequent return. First-contact error                    [431.5,743.0], [412.0,823.0],
is 6.5 pixels; initial post-contact departure differs from the              [402.0,755.0]],
reference by 0.4◦ in rectified-table coordinates, and stopping-           "point_types": ["start",
                                                                            "first_contact","cushion","stop"]}
coordinate RMSE is 23.4 pixels. Every predicted point is
retained in the figure; neither the rebound nor the stop is
                                                                            The same response directly returns the route and event
repositioned for presentation.
                                                                         labels, without a textual explanation.

Scope of the success. Prediction and reference share start,
                                                                         Relation to our models. This rebound example belongs
first contact, one cushion event, and stop. Both contact and
                                                                         to the flagship model, not to our expert or RL model. The
cushion conditions pass the frozen geometric checks; the
                                                                         following section separately presents verified local RL im-
reference has neither provenance flags nor a contact-fallback
                                                                         provements and failures. Fluent explanations, small contact
warning. Rebound location and return distance nevertheless
                                                                         errors, or nearby stops are each insufficient on their own to
retain residual errors. These observations support close ref-
                                                                         establish a correct complex route.
erence agreement and necessary-condition satisfaction, not
verification of unobserved speed, spin, or optimal tactical
value.




                                                                    20
G.3. Further Successful Predictions and Model Outputs
Two further strokes illustrate a short return after near-straight contact and a short downward-left departure after a cut. Both are
three-point, no-cushion routes, not multi-rebound successes. Coordinates are unchanged; each box shows the actual response
from the same generation as its plotted prediction.
                               Reference                                                       Claude Opus 5.5




Figure S3. Michael Holt stroke: reference and Claude Opus 5.5 prediction. The short post-contact return is reproduced, with 7.1-pixel
contact error, 1.2◦ rectified-table departure error, and 13.4-pixel stopping-coordinate RMSE. Points 1, 2, and 3 denote start, first contact, and
stop.


                               Reference                                                          GPT-6 Astra




Figure S4. Stan Moody stroke: reference and GPT-6 Astra prediction. The model preserves the downward-left departure and short stopping
distance. Contact error is 7.4 pixels, departure error 6.9◦ , and stopping-coordinate RMSE 8.5 pixels. Cropping and scaling are identical
within each pair.

  Claude Opus 5.5 — response excerpts                                         GPT-6 Astra — model answer

  Select: “I chose a near-straight pot on the red at about (913,             {"points": [[357.6,624.1],
                                                                               [419.8,601.9], [395.8,657.4]],
  780) in image pixels into the bottom-left pocket.”
                                                                             "point_types": ["start",
  Return: “A touch of screw brings the cue ball back slightly                  "first_contact","stop"]}
  towards the centre-bottom area.”
                                                                               Astra directly returns a three-point route without a tex-
   These sentences come from the same Opus response as                      tual explanation. Both new cases pass the frozen contact
Fig. S3; other sentences are omitted. Screw is the model’s                  check, with event-supported references and no provenance
proposed mechanism, not a measured spin annotation. Coor-                   flags. They illustrate successful local route prediction with-
dinate agreement alone does not verify that mechanism.                      out estimating overall success or establishing an optimal
                                                                            next shot.




                                                                       21
G.4. Grounded Planning in Expert Outputs
Our expert model can decompose aspects of shot planning
into image-grounded contact geometry and continuation
choices. We show short, verbatim excerpts from two evalua-
tion responses alongside predictions from those same gen-
erations. Purple routes mark start, first contact, and stop;
cyan circles identify the proposed next target. Quoted coor-
dinates are normalized to 0–1000 over the full image. These
examples examine interpretable local planning, rather than
equating coherent language with correct full dynamics.
                                                                          Figure S6. Black-to-red planning. The actual three-point model
                                                                          output is retained; the cyan circle marks its suggested subsequent
                                                                          red.

                                                                            Qwen3.8-27B-expert — black-to-red excerpts

                                                                            Rule conditioning. “Since the black is the ball on, I need to
                                                                            pot the black and plan position for a red next.”
                                                                            Contact geometry. “The pot line runs from the black at (503,
                                                                            741) toward the bottom-left corner pocket at (198, 825). That
                                                                            means the cue ball needs to strike the black on its upper-right
                                                                            side, opposite the pocket direction.”
                                                                            Continuation. “For the next shot, I want to play the red at
Figure S5. Red-to-blue planning. The plotted route is the expert’s          [567, 587] into the left middle pocket.”
own prediction; its post-contact stop does not exactly match the
reference.
                                                                              The response uses the ball-on information supplied in the
  Qwen3.8-27B-expert — red-to-blue excerpts
                                                                          prompt, derives the contact side, and selects a visible red for
                                                                          continuation. Its verbal choices agree with the target fields
  Contact geometry. “Working backward from the pot line—                  in the final output, whose proposed stop lies to the red’s
  which runs from (475, 724) down and left toward (206, 815)—             right. We use this example only as a grounded planning
  the cue ball needs to make contact on the upper-right side of           explanation: its recorded reference has unresolved observa-
  this red.”                                                              tion gaps and fails reference-contact validation, precluding
  Continuation. “For the next shot, the target is the blue ball at
                                                                          certification of full-route success or optimal positioning.
  (502, 470). Stopping the cue ball in that open region around
                                                                              Both sets of excerpts come from the reported expert eval-
  (590, 640) leaves a clean, workable angle looking up and to
  the left at the blue, with an unobstructed path to the contact          uation run, not from training-time teacher rationales or text
  side of the blue and a clear view of the pot line toward the            authored for the figures. We check ball identities, rule order,
  top-left corner pocket.”                                                and agreement with final coordinates against the full re-
                                                                          sponses before selecting short passages; erroneous reasoning
   The response links the target pocket to the contact side               is not rewritten into a correct explanation. These qualitative
and selects a legal subsequent colour. This agrees with its               examples neither estimate the prevalence of good reason-
final coordinates: contact error is 6.7 pixels and departure              ing nor establish that verbal reasoning causally improves
error is 11.4◦ . Stopping-coordinate RMSE nevertheless re-                prediction.
mains 66.0 pixels; the blue is the model’s proposed continu-
ation, not a reproduction of the recorded next shot. Locally
plausible planning thus coexists with inaccurate stopping
control.




                                                                     22
H. Exploratory Reinforcement Learning                                     H.2. Why Penalties Do Not Eliminate Three-Point
                                                                               Shortcuts
Beyond supervised adaptation, we tested several 27B
reinforcement-learning configurations to analyze further uses             We first penalized near-stationary post-contact outputs by
of trajectory supervision, not to introduce a new RL algo-                up to 0.15 in point-SFT RL, then capped count-mismatch
rithm. This section retains completed checkpoint evaluations,             credit and gated first-leg motion in separate expert-initialized
including improvements and regressions. These exploratory                 runs. These mechanisms target different failures; they are
runs differ in reward, initialization, output contract, and train-        not simultaneously active penalties or a controlled incremen-
ing duration; they are neither single-variable ablations nor              tal ablation. A motion-deficit penalty alone does not test
multi-seed statistical estimates.                                         whether a cushion event is missing: a three-point answer
                                                                          with nonzero post-contact motion may still omit a rebound.
    Main observation. RL provides measurable gains over
                                                                              The early penalty uses the larger deficit in the first leg
SFT without resolving event-structure learning. Relative
                                                                          from P2 and the maximum radial extent about P2 . Reference-
to its expert-SFT initialization, motion/count RL reduces
                                                                          dependent thresholds are one quarter of the reference first leg
mean P2 , stopping, and Fréchet errors by 13.8%, 19.5%, and
                                                                          (capped at 12) and one quarter of its radial extent; each term
17.1%, respectively, while producing minimal three-point
                                                                          activates only when its reference motion exceeds 5. These
routes throughout the test set. We separate these gains from
                                                                          distances use image-diagonal normalization to 1000. Radial
reward shortcuts and case-level reasoning below.
                                                                          extent prevents inflating motion with local zigzags, but does
                                                                          not ensure event completeness.
H.1. Training Lineage and Evaluation Settings                                 For the motion/count branch analyzed here, valid-output
                                                                          reward is given below. Let n, m denote reference and pre-
Direct RL starts from the base model, and point-SFT RL
                                                                          dicted point counts, G1 , G2 Gaussian similarities for start
starts from merged two-epoch point-SFT weights. The ex-
                                                                          and contact, E the ordered mean squared Euclidean pixel
pert branches start from the same CoT-SFT weights: post-
                                                                          error over P3 through stop, and d the stopping distance in
contact-MSE and motion/count variants restart indepen-
                                                                          pixels. Gaussian distances use image-diagonal normaliza-
dently, while steps 399 and 500 are checkpoints from one
                                                                          tion to 1000, with scales 28 and 42. Invalid outputs receive
continuing RL run. Eight-slot RL starts from eight-slot
                                                                          −1.
trajectory SFT at step 200, not from expert SFT. The RL
branches use the same 6,398 training trajectories.                             R = 0.1 + 0.2G1 + 0.2G2 + Rpost ,
   The expert-initialized and eight-slot runs use group-                            ⎧
                                                                                                  0.35
relative advantages (GRPO [26]) with a GSPO policy objec-
                                                                                    ⎨0.15q +              ,      m = n,              (S5)
                                                                            Rpost =           1 + E/2500
tive [37], updating the full language model while freezing the                      ⎩                         2
                                                                                      0.15 [max(0, 1 − d/100)] , m ̸= n.
vision tower. This uses existing optimization methods and is
not parameter-budget matched to LoRA SFT. The archived                    Here q         =      min(1, Lpred /T ), with T             =
eight-slot configuration is listed below; its log spans 526               min(60, max(0, Lref − 20)/2) in pixels and q = 1
updates, whereas evaluation uses checkpoint 450.                          when T = 0; L is the P2 –P3 length. The implementation
   The additional RL evaluations generate once per stroke,                applies this gate only in the count-matched branch. Count
retain failures, and do not select a per-case best answer. In-            mismatch lowers the available reward ceiling but adds no
puts contain only the pre-strike image, legally-on color, and             negative penalty: sufficiently accurate format, start, and
the corresponding task prompt. Native medium thinking is                  contact can still earn approximately 0.5, with a ceiling of
enabled with a 16,384-token generation limit. The historical              0.65, even when later events are omitted.
point-SFT run with thinking off is explicitly separated: it                  We therefore describe a reward shortcut, not a globally
diagnoses reward–metric behavior rather than replacing the                optimal three-point solution or intentional cheating: a per-
thinking-enabled main comparison. Some historical SFT                     fect matched answer can still score 1. The test set already
and additional RL runs use different hardware and inference               contains 133 three-point references, so three points alone are
backends, so differences are not a weights-only controlled                not an error. The stronger evidence of structural collapse is
experiment.                                                               that all remaining 123 references with four or more points
   Checkpoint selection is not a uniform test-score search.               also receive three-point outputs. Nonempty thinking and
The motion/count branch selects step 600 among the retained               valid formatting likewise do not establish complete physical
steps 600, 650, and 700 using training reward and stopping                reasoning.
diagnostics; earlier weights were not fully retained. Step
200 for point-SFT RL was selected before this comparison.
                                                                          H.3. Reproducible Eight-Slot Reward
We do not interpret these runs as method-wise optima or                   The eight-slot answer contains a real-event prefix, a stop,
combine per-metric best values from different runs.                       and trailing padding; after parsing, it may contain fewer


                                                                     23
Table S16. Exploratory 27B post-training results on the same 256 strokes. Distances average valid outputs. Condition reports passed/P2 -
eligible and percentage; Full uses all 256 inputs. The historical point-SFT run with thinking off is a diagnostic, not the main paper’s
thinking-enabled comparison.

              Configuration                          Step Valid P2 MAE↓ Stop MAE↓ Fréchet↓                   Condition↑     Full↑
              Base                                     –    256        44.55         159.30     310.34 15/128 (11.7%) 5.9%
              Direct RL                              300    253        27.95         134.90     260.87 33/189 (17.5%) 12.9%
              Point SFT (historical, thinking off)   398    256        30.39         154.18     278.91 59/196 (30.1%) 23.0%
              Point SFT + RL                         200    249        45.23         138.64     262.47 38/158 (24.1%) 14.8%
              Expert SFT                             204    255        37.75         162.07     305.08 31/173 (17.9%) 12.1%
              Expert + RL (399)                      399    256        43.14         128.18     256.44    7/93 (7.5%) 2.7%
              Expert + RL (500)                      500    254        46.81         121.95     252.49    5/91 (5.5%) 2.0%
              Expert + post-contact MSE RL           100    256        41.36         152.53     276.08 25/168 (14.9%) 9.8%
              Expert + motion/count RL               600    256        32.53         130.44     252.88 45/188 (23.9%) 17.6%
              Eight-slot SFT                         200    255        38.47         154.59     277.53 23/177 (13.0%)       9.0%
              Eight-slot SFT + RL                    450    253        41.14         136.12     261.61   0/162 (0.0%)       0.0%


Table S17. Archived eight-slot RL configuration. Training draws             coordinate similarity therefore does not guarantee learning
eight completions per prompt; test sampling is separate.                    the correct event structure.

   Setting                                                 Value            H.4. Distance Improvements and Event Degenera-
   Devices / mixed precision                           8 / BF16
                                                                                  tion
   Prompt batch / completions per prompt                    8/8             Motion/count RL reduces P2 MAE from 37.75 to 32.53,
   Mini-batch / per-device micro-batch                      8/1             Stop MAE from 162.07 to 130.44, and Fréchet from 305.08
   Peak learning rate / warmup steps                  10−6 / 10             to 252.88 relative to expert SFT; Condition changes from
   Weight decay / gradient clipping                     0.1 / 1.0           31/173 to 45/188. Yet all 256 valid routes contain only
   KL loss coefficient                                     10−4
                                                                            three points. Since 123 test references have at least four
   Lower / upper clipping                        0.0003 / 0.0004
   Maximum prompt / response tokens               4,096 / 16,384
                                                                            points, improved mean distances and more screening passes
   Training temperature / top-p                         1.0 / 1.0           can coexist with systematic event omission.
   Test temperature / top-p                             1.0 / 0.7              The gain is not solely an eligibility-denominator effect.
   Data shuffle seed                                           42           On 161 strokes contact-eligible for both models, expert SFT
                                                                            passes 28 and RL passes 39 (17.4% versus 24.2%). Using
                                                                            all 256 inputs, passes increase from 31 to 45 (12.1% to
than eight real points. Invalid answers receive −1. Valid                   17.6%). Distance means, however, use 255 and 256 valid
answers combine format, corresponding-point similarity, and                 outputs, respectively; their relative reductions are not paired
post-contact route similarity. Let n and m be reference                     effects on an identical valid subset or claims of statistical
and predicted real-point counts and di the original-image                   significance.
Euclidean pixel error of the ith pair:
                                                                            Table S18. Real-point counts in completed RL inference. Failures
                                                                            remain within 256 inputs; 123 references have at least four points.
                  R = 0.1 + 0.7Rpoint + 0.2Rroute ,
                                                                            Only legal trailing padding is removed.
                          min(m,n)
                      1       ∑︂           1
             Rpoint =                              ,            (S6)           Configuration                   3    4–7       8     No route
                      n       i=1
                                     1 + (di /50)2
                                 1                                             Reference                     133    123      0            0
             Rroute =                     2
                                            .                                  Expert + RL (500)             254      0      0            2
                        1 + (Dpost /56)                                        Expert + post-MSE RL          255      1      0            0
Dpost is discrete Fréchet distance from P2 onward after 64-                    Expert + motion/count RL      256      0      0            0
point resampling, preserving aspect ratio and normalizing                      Eight-slot SFT + RL             0      0    253            3
the image diagonal to 1000. Reference padding earns no
credit and missing predicted slots contribute zero. How-                       The other expert-initialized variants also favor minimal
ever, there is no explicit penalty for extra real points and no             three-point answers: all 254 valid outputs at step 500 have
separate event-count or thinking-length reward. Optimizing                  three points, and post-contact-MSE RL produces 255 three-


                                                                       24
                    0.7                                                                           8       Predicted
                                                                                                          Reference




                                                                          Mean real-point count
                    0.6                                                                           7
  Training reward




                    0.5                                                                           6

                    0.4                                                                           5

                    0.3                                                                           4

                    0.2
                                                                                                  3

                          0   100   200      300     400       500                                    0     100       200      300     400   500
                                     Training step                                                                     Training step

Figure S7. Archived eight-slot RL dynamics. Faint curves are per-step means; solid curves are trailing averages of up to 20 steps. The dotted
line marks evaluated checkpoint 450. Reference counts vary with training batches. Reward and point counts are training diagnostics, not test
accuracy.


point and one four-point route. Conversely, all 253 valid
eight-slot RL outputs declare eight real points although test
references contain only 3–7. Its Stop MAE and Fréchet
improve over eight-slot SFT, but Condition is 0/162 because
later events lack the required screening support; this does
not prove that every route is physically impossible.
   Figure S7 shows predicted real-point counts moving from
approximately three toward eight while reference means
remain much lower. This is consistent with a reward lacking
an extra-point penalty, but one run does not isolate causality.
We therefore report event count, event type, and continuous
geometry separately rather than treating reward growth as
sufficient evidence of improved physical understanding.
H.5. Why Screening Passes Do Not Replace Route
     Quality
The historical point-SFT run with thinking off passes Condi-
tion on 59/256 inputs, versus 45/256 for motion/count RL,
although RL has better mean Fréchet and stopping error.
On their 171 shared contact-eligible strokes, passes remain
55 versus 41. In the paired 256-stroke comparison, RL has
lower Fréchet on 139 strokes and SFT on 117. The difference
therefore reflects not only eligibility denominators but also
the conjunction of departure, stopping, and event thresholds.
   The screen audit also finds four accepted historical point-
SFT routes with a separate warning about possible post-
contact obstacles, a warning not propagated as a rejection
term in the frozen Condition rule. Six accepted routes use
reference-supported contact fallback. These cases expose
the engine’s coverage boundary, not four or six dynamically
verified ground-truth errors. A future scorer should explicitly
audit undeclared post-contact interactions while accounting
for detection and spin uncertainty.




                                                                     25
H.6. Reference-Aligned Local Improvements
We select qualitative examples from all 256 strokes using contact, departure, stop, and event count jointly, rather than screening
status alone. The two strokes below come from different matches; both references have event support and no provenance flags.
Reference, SFT, and RL panels use the same original image, crop, and archived coordinates, with arrows following point order.
They demonstrate agreement with the recorded route, not dynamically certified tactical optimality.
    A. Yellow-ball shot

                  Reference                                     Expert SFT                            + motion/count RL




    B. Blue-ball shot


                  Reference                                     Expert SFT                            + motion/count RL




Figure S8. Local improvements on simple three-point routes. Left: reference; middle: expert SFT; right: subsequent motion/count RL. A:
RL recovers the reference’s downward-right departure. B: RL reduces the rightward deviation and excessive stopping distance, but still does
not reproduce the exact stop. Neither case contains a cushion event; these examples do not establish reliable rebound prediction.

   A: correcting departure. In the yellow-ball example,                       B: reducing directional and distance errors. In the
SFT moves upward-right after contact while the reference                  blue-ball example, SFT travels excessively to the right af-
moves downward-right; RL recovers the latter direction.                   ter contact; RL departs closer to the reference’s downward
Rectified-table departure error decreases from 97.8◦ to 1.6◦ ,            direction. Departure error decreases from 37.1◦ to 12.3◦ ,
and stopping-coordinate RMSE from 105.8 to 20.3 pixels.                   and stopping-coordinate RMSE from 220.4 to 42.4 pixels.
The RL route remains slightly too long, so this is closer                 RL nevertheless stops short and to the right. Both refer-
reference agreement, not exact prediction.                                ences already have three points; these gains do not imply
                                                                          preservation of longer event sequences.
  Claude Opus 5.5 — same-input comparison
                                                                            Motion/count RL — recorded prediction
 “The cue ball is just left of the yellow on almost the same line.
 The brown sits further along that line.”                                  {"points": [[419,458], [490,468],
                                                                             [520,530]],
 “A stun shot makes the cue ball drift slightly down and right,            "point_types": ["start",
 then stop.”                                                                 "first_contact","stop"]}

   This API explanation and its paired prediction use the                    The box reproduces the plotted evaluation record. Held-
input of case A: departure error is 10.6◦ and stopping-                   out RL thinking is unavailable in the accessible archive; the
coordinate RMSE 37.6 pixels. The text is not RL reasoning;                later training excerpt is separate.
stun is the API model’s proposed mechanism, not a measured                   For motion/count RL, only these two strokes meet the
cue action.                                                               qualitative filter: matching event count, contact error below
                                                                          15 pixels, departure error below 20◦ , stop RMSE below 60
                                                                          pixels, event-supported references, a screening pass, and
                                                                          no provenance flags. This post-hoc filter changes neither
                                                                          benchmark scoring nor overall-success estimates.


                                                                     26
    C. Missing cushion event

                   Reference                                   Expert SFT                              + motion/count RL




    D. Incorrect post-contact direction

                   Reference                                   Expert SFT                              + motion/count RL




Figure S9. Failure diagnostics, separate from the improvements above. Columns show reference, expert SFT, and subsequent RL with
explicit motion arrows. C: RL omits a reference cushion event. D: RL reverses the reference-relative departure despite matching point count.
SFT is also imperfect in both cases; these panels are not successful predictions.

   C: both outputs contain errors. SFT retains a bottom-                    D: correct count does not ensure direction. Both mod-
cushion event, but its rebound position, stop, and departure             els output three points, with P2 errors of 4.4 and 3.4 pixels,
differ from the reference (departure error 42.8◦ ). RL re-               but departure errors of 31.0◦ and 141.5◦ , respectively. SFT
moves that event and increases departure error to 146.2◦ .               also fails to reproduce the reference exactly; RL introduces
This is a regression case: proximity to some endpoints or                a much larger directional error. Neither a screening pass nor
retaining a rebound label is insufficient evidence of a correct          a small P2 error is treated as whole-stroke success in this
route.                                                                   example.




                                                                    27
H.7. A Reward Shortcut in an Actual Training Response
    Training sample: 4 reference / 3 predicted                                              Total reward = 0.498

                                                                    Format                               0.100



                                                                         Start                                                    0.200



                                                                    Contact                                                      0.198



                                                              Post-contact 0.000

                                                                             0.0                  0.1                         0.2
                                                                                              Reward contribution
           Reference                 RL output

Figure S10. An original step-600 training completion and its logged reward decomposition. The four-point reference includes a bottom-
cushion rebound; the model outputs three points. Post-contact credit is zero, yet format, start, and contact contribute 0.498. This diagnoses
training behavior; it is neither an additional test case nor independently verified physical ground truth.

    The entire thinking sentence in Fig. S10 is: “The cue                 videos are subject to copyright and must be acquired inde-
ball P1 is at approximately (630, 561).” It is followed by                pendently from authorized sources. The released annota-
(630, 561), (550, 645), and (520, 640), typed as start, first             tions provide source identities, time intervals, and derived-
contact, and stop; the reference has four points including a              sample mappings, and a released tool cuts the exact pre-
cushion event. No argument about rebound, spin, or stopping               strike frames from the user’s own copies, so no raw footage
is present, and we do not supply one on the model’s behalf.               is redistributed.
The source-image hash matches the training manifest.                          Reproduction requires fixed image/reference manifests,
    The completion receives 0.100 format credit, 0.1999 start             coordinate transforms, predictions, scoring configurations,
credit, 0.1981 contact credit, and zero post-contact credit,              and output coverage. Success rates retain passed, contact-
totaling 0.4980; stopping error is 230.1 pixels. All eight                eligible, and full-input counts; common contact-eligible sub-
completions for this prompt in the batch have three points,               sets diagnose denominator changes. Different training or
scoring 0.4980–0.4993. Even with capped mismatch credit,                  inference runs remain separate rather than being merged by
the observed policy can concentrate on the first two points               best metric. Training rewards and test-screen definitions
while omitting later events. This is a local reward shortcut,             are preserved separately to distinguish reward changes from
not evidence that complete routes are unlearnable.                        evaluation improvements.
    This training reference comes from the automatic pipeline                 The central limitation is that a single image admits multi-
and is not marked independently reviewed. It establishes                  ple reasonable actions while execution parameters are only
the supervision and reward actually encountered, not inde-                partially observed. Contact gating reduces target-choice
pendent physical truth. Unlike the held-out SFT excerpts                  ambiguity but cannot value every alternative attacking or de-
above, this text is an RL training completion. We assess                  fensive strategy. Current engine constraints are measurable
reasoning through its correspondence with events and coor-                diagnostics, not full dynamical certification of spin, friction,
dinates, rather than treating fluent explanation as evidence              and force. Future scoring will combine simulation, expert
of correctness.                                                           preferences, and execution uncertainty to assess the quality
                                                                          of shot choices more directly.
I. Reproducibility, Release, and Scope                                        SFT and RL show adaptation benefits from the data, but
                                                                          gains depend on metrics and output structure. Further use of
We release the processing pipeline, evaluation implementa-
                                                                          these data calls for studying event completeness and inter-
tion, prompt templates, training configurations, the stroke
                                                                          action consistency with matched samples, matched budgets,
annotations with their scoring contexts, the teacher ratio-
                                                                          and independent validation.
nales, and two 27B checkpoints (point SFT and direct RL);
links are given on the first page. The weights of the ball
detector used for tracking are not yet released. Broadcast


                                                                    28
