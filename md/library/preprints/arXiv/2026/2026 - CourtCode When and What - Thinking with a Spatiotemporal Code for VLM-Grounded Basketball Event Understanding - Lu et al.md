<!-- source: library/preprints/arXiv/2026/2026 - CourtCode When and What - Thinking with a Spatiotemporal Code for VLM-Grounded Basketball Event Understanding - Lu et al.pdf -->
<!-- item: https://arxiv.org/abs/2612.37331 -->
<!-- authors: Zhengyi Lu, Aswini Sivakumar, Lanyu Xu, Yao Qiang -->
<!-- machine conversion from the stored PDF via pdftotext, 2026-12-23; equations, tables and figures are NOT preserved - consult the PDF for those -->

# CourtCode: When and What - Thinking with a Spatiotemporal Code for VLM-Grounded Basketball Event Understanding

                                              CourtCode: When and What — Thinking with a Spatiotemporal Code for
                                                        VLM-Grounded Basketball Event Understanding

                                                                Zhengyi Lu Aswini Sivakumar Lanyu Xu Yao Qiang
                                                             Department of Computer Science and Engineering, Oakland University
                                                                                   Rochester, MI 48309
                                                                     {zhengyilu, aswinisivakumar, lxu, qiang}@oakland.edu
arXiv:2612.37331v1 [cs.CV] 22 Dec 2026




                                         Figure 1. Three ways to find the highlights in a basketball broadcast. (a) Traditional pipelines are trained per domain over fixed
                                         categories. (b) A VLM on raw video answers when and what at once (G2), returning one coarse span and missing the rebound. (c)
                                         CourtCode compiles each window into a spatiotemporal code (G1). Stage I scores windows from the code alone, and Stage II labels the
                                         detected clips from code and frames (G3).

                                                                  Abstract                                   fusion of the code and sampled frames. With frozen percep-
                                                                                                             tion and pixel-free dense localization, CourtCode outper-
                                                                                                             forms frames-only baselines trained on the same backbone
                                         Understanding an untrimmed basketball broadcast means               and zero-shot VLMs in both detection and classification on
                                         answering, for every event, when it happens and what it             MultiSports basketball, and end to end it surpasses a single-
                                         is. Existing approaches remain limited. Traditional sports          score coupled model by 17.8–23.7 class-aware mAP. On
                                         pipelines are domain-specific and closed-taxonomy, while            the larger BasketEvent benchmark (nine classes, 33 unseen
                                         vision–language models (VLMs) struggle with multi-player            games), the code improves recognition over frames only by
                                         geometry and long inputs. Recent “spatial code” ap-                 2.7 mAP, about twice the gain of a generic per-frame code.
                                         proaches capture static frames but omit event dynamics and
                                         temporal boundaries. We propose CourtCode, which rea-
                                         sons over a spatiotemporal code compiled by a training-free
                                         pipeline of off-the-shelf perception models. The code con-          1. Introduction
                                         verts ball motion, rim interactions, and possession changes
                                         into temporal evidence for event detection. A cascaded rea-         Vision language models (VLMs) have advanced rapidly,
                                         soner separates when from what: a text-only, class-agnostic         achieving strong performance on broad image and video
                                         detector first scores temporal windows, preventing recogni-         understanding [9, 10, 20, 26]. Beyond static visual com-
                                         tion errors from shifting event boundaries; detected win-           prehension, they are increasingly applied to motion-centric
                                         dows are then classified through in-context symbolic–visual         tasks, such as object grounding and tracking [22, 28], spa-


                                                                                                         1

tial trajectory reasoning [3, 46], and long-form activity anal-         fine-grained event recognition [3, 45].
ysis [15, 29]. Sports broadcast analysis represents a natural               We propose CourtCode, a framework with a dedicated
frontier for these capabilities, as it requires models to jointly       component targeting each gap. For G1, CourtCode intro-
perceive fast-paced actions, track multiple interacting enti-           duces a spatiotemporal code as a structured textual rep-
ties, reason over evolving spatial configurations, and inter-           resentations generated by a training-free pipeline of off-
pret events across extended temporal contexts [7, 41].                  the-shelf perception models. By organizing observations
    Traditional pipelines (Figure 1a) usually combine a                 into temporally ordered sections such as ball trajectories,
domain-specific feature extractor with a temporal module.               post-rim outcomes, and possession changes, the code trans-
These methods perform well on the tasks and domains                     forms isolated frame-level geometry into coherent motion
for which they are trained, such as action spotting in soc-             patterns and event windows. For G2, we design a cas-
cer [12, 14, 42] and spatio-temporal action detection across            caded two-stage reasoner that separates temporal localiza-
multiple sports [21, 44]. However, they often general-                  tion from event recognition. Specifically, a class-agnostic,
ize poorly to unseen sports or datasets. Moreover, they                 text-based detector first identifies when an event occurs, af-
are restricted to a fixed set of predefined action categories           ter which a classifier determines what happened only within
and lack a natural-language interface for flexible user in-             the detected window. This separation prevents recognition
teraction. In contrast, VLMs (Figure 1b) provide flexi-                 errors from shifting event boundaries. For G3, CourtCode
ble natural-language interaction but face different limita-             performs in-context symbolic–visual fusion by jointly pro-
tions. Spatial reasoning remains a major bottleneck that                viding the spatiotemporal code and video frames to a fine-
linguistic prompting alone cannot resolve [46]; substan-                tuned VLM within a single input sequence, without requir-
tial improvements have so far required large-scale, spatially           ing a separate fusion architecture. The dense localization
supervised training [3]. Processing long and untrimmed                  stage operates entirely on text input. In this work, when
sports broadcasts generates a large volume of visual tokens,            covers all annotated event types, whereas fine-grained what
inducing severe computational overhead and inference la-                recognition covers four on-ball offensive classes on Multi-
tency [9, 19, 31]. Meanwhile, VLMs often yield only coarse              Sports and nine classes, including defensive events, on Bas-
temporal localization of actions and events [15, 29]. Con-              ketEvent.
sequently, their reasoning becomes less reliable as video                   We evaluate CourtCode on the MultiSports basket-
length and scene complexity increase.                                   ball benchmark [21] and the larger BasketEvent bench-
    Specifically, basketball event understanding is especially          mark [50]. Temporal event detection is measured using
challenging because it requires fine-grained recognition                SoccerNet-style Average-mAP [6], while fine-grained event
and precise temporal localization within long, untrimmed                recognition is evaluated as clip classification. We com-
broadcasts. A model must identify both when each event                  pare against trained temporal localizers, video classifiers,
occurs and what happens. However, existing approaches                   frames-only models trained on the same backbone, and
still fall short of meeting these requirements, leaving three           zero-shot VLMs. The results validate the efficacy of all
key gaps: (G1) A temporal–continuity gap. Basketball                    three components. First, the spatiotemporal code provides
events unfold across multiple frames, but existing sym-                 the key representation: removing its temporal structure sub-
bolic representations [4], text that names objects and their            stantially degrades both detection and recognition, the code
measured relations, do not capture this motion efficiently.             alone, without visual frames, already outperforms zero-shot
Dense frame sampling creates too many visual tokens [31],               VLMs in classification, and on BasketEvent, an event-level
while frame-level spatial features encode only isolated mo-             code helps about twice as much as a generic per-frame code.
ments. As a result, models struggle to track trajectories               Second, separating when from what outperforms a single-
and precisely determine when an event begins and ends.                  score coupled model by 17.8–23.7 class-aware mAP end
(G2) A localization–recognition dependency gap. Ex-                     to end and achieves the best performance among trained
isting paradigms tightly couple temporal localization with              baselines at the strictest temporal tolerance, where closely
fine-grained recognition [33, 37] and prompt VLMs to an-                spaced events must be distinguished. Finally, in-context
swer when and what in one shot [15]. This coupling makes                symbolic–visual fusion outperforms either modality alone
precise event timing difficult: one score must answer two               and exceeds trained video classifiers, while using training-
questions, so a window with an obvious event but an am-                 free perception and a pixel-free dense localization stage.
biguous class scores low and drifts toward whichever class                  Our main contributions are summarized as follows:
wins. (G3) A visual–symbolic fusion gap. Visual frames                  • We introduce a compact spatiotemporal code that repre-
capture player and object appearance, while symbolic rep-                  sents ball trajectories, rim interactions, and possession
resentations encode spatial and temporal relationships. Nei-               changes for event localization and recognition.
ther is sufficient alone, and existing methods lack an effec-           • We develop a cascaded reasoner whose first stage is a
tive way to combine these two sources of information for                   pixel-free, class-agnostic when detector over the code,


                                                                    2

  separating localization from fine-grained what recogni-           model reasoning. For example, Thinking with spatial
  tion and preventing classification errors from shifting           code [4] represents video using structured spatial variables,
  event boundaries.                                                 such as 3D bounding boxes and semantic labels, enabling a
• We propose an in-context symbolic–visual fusion strat-            large language model (LLM) to reason directly over scene
  egy that jointly conditions a fine-tuned VLM on the code          geometry. LocateAnything3D [23] similarly introduces a
  and sampled frames, combining spatial, temporal, and ap-          Chain-of-Sight process that generates 2D evidence before
  pearance cues without an additional fusion module.                making 3D predictions. Unlike training-based approaches
                                                                    such as SpatialVLM [3], these methods construct explicit
2. Related Work                                                     symbolic states at inference time, making them model-
                                                                    agnostic. However, they primarily address static or frame-
2.1. Sports-Video Analysis                                          level 3D question answering in generic scenes rather than
Specialized sports-analysis pipelines typically combine             temporally evolving sports events.
domain-specific visual features with temporal modeling                  Recent methods similarly decouple perception from rea-
modules [43, 48]. A central task is action spotting, which          soning using textual evidence units or structured sum-
localizes sparse events in long, untrimmed broadcasts [13].         maries [17, 24]. Zero-shot approaches further incorporate
SoccerNet introduced this setting and the Average-mAP               temporal cues through LLM-generated sub-action descrip-
metric based on a temporal tolerance δ [12], and its annual         tions aligned with video frames [1] or through spatiotempo-
challenges continue to drive progress [6]. Representative           ral prompting [16]. However, these representations remain
methods include end-to-end spotting models [14], architec-          generic and do not explicitly model multi-player geometry
tures designed to improve temporal discriminability [42],           over time. Existing symbolic codes are largely limited to
and approaches that address long-range dependencies and             frame-level snapshots, describing where objects are with-
class imbalance for precise event localization [30]. Spatio-        out reliably capturing when an event occurs. In contrast,
temporal action detection extends event localization to indi-       our spatiotemporal code explicitly captures motion across
vidual players, identifying and tracking their actions over         event windows through ball trajectories, rim-relative posi-
time on densely annotated sports datasets [21, 44]. On              tion, post-rim interactions, possession changes, and defen-
MultiSports, track-aware feature aggregation has achieved           sive proximity. This temporal structure enables event de-
strong tube-detection performance under large actor and             tection directly from the code rather than limiting symbolic
camera motion [34], supported by sports-specific multi-             reasoning to frame-level tasks.
object tracking methods [7]. Concurrent work grounds
events to responsible players using trajectory-guided mod-          3. Method
els trained on 45k in-domain annotations [50]. However,
these systems remain limited by poor generalization, cou-           3.1. Problem Formulation
pled localization and recognition, and the absence of a             Given an untrimmed basketball broadcast, our goal is to
natural-language interface.                                         predict structured when–what event tuples. Formally, for
    On the other side, VLMs [10, 20, 25, 26] provide a              an input video V = {I1 , . . . , IT } containing T frames,
natural-language interface and strong clip-level video un-          the system outputs an event set E = {ti , ci , si }N
                                                                                                                       i=1 . Here,
derstanding [9]. However, they still face two major lim-            N denotes the total number of annotated events in V , ti
itations: weak visual-spatial reasoning that often requires         denotes the timestamp of the i-th event, and ci ∈ C and
dedicated spatial supervision [3, 46], and inefficient pro-         C = {shot, free throw, rebound, screen} represents the fine-
cessing of long videos with only coarse temporal local-             grained event classes. si is a confidence score used to rank
ization [15, 19, 29, 31]. These limitations become espe-            predictions during detection inference. Unlike clip-level
cially severe in long-form sports broadcasts [2]. CourtCode         classification, which assumes one event per trimmed clip,
avoids these limitations by removing the VLM from dense             our setting requires the model to determine both how many
long-video processing. Temporal detection is performed              events occur and when they occur in an untrimmed video.
entirely over text, while the VLM analyzes only short de-
tected clips using the spatiotemporal code for grounding.           3.2. Overview of CourtCode
By further separating class-agnostic localization from event        Figure 2 illustrates the CourtCode pipeline, which consists
recognition, CourtCode improves efficiency without allow-           of three main components for generating structured when–
ing recognition errors to affect event timing.                      what event tuples. First, a training-free perception stack
                                                                    extracts player, ball, rim, and depth information from each
2.2. Structured Perception-to-Text Grounding
                                                                    window. A compiler Φ then transforms these measurements
Our work builds on approaches that convert visual percep-           into the CourtCode as: xw = Φ(w), a structured textual
tion into explicit symbolic representations for language-           representation of the event’s temporal dynamics. Finally,

                                                                3

        Input video               Training-free perception stack                            CourtCode + two-stage reasoner
                                                                                             Court Code(Time-Spatial Code)
                                                                             CourtCode xw = Φ(w)
                                                                           === SCENE ===
                                                                               SCENE
                                                                           [DUR]s      [DUR]s
                                                                                  @ [FPS]fps    @ [FPS]fps
                                                                                             | [W]x[H]        · rim([X],[Y])
                                                                                                       | rim([X],[Y])          · [N] |players
                                                                                                                      | [N] players    ball [K]/[K]
                                      Grounding DINO                             BALLTIMELINE
                                                                           === BALL     TIMELINE===   t=[T]s  ↘ ball([X],[Y])
                                                                                                          (• held by [PLAYER],    ↗↘
                                                                                                                                  / in ﬂight)
                                                                                                                              depth=[D] → rim [PX]px
                                      player & rim detection                      ↘
                                                                           t=[T]sRIM |INTERACTION
                                                                                       ball([X],[Y]) depth=[D]  | ->rim
                                                                                                         off-rim,       [PX]pxsecured → [EVENT]
                                                                                                                   [PLAYER]
                                                                             ...
                                                                                 PLAYERS shooter [PLAYER] · depth order [PLAYER] … [PLAYER]
                                                                           t=[T]s •[PLAYER] | ball([X],[Y]) depth=[D] | ->rim [PX]px
                                                                                 POSSESSION
                                                                           === RIM   === off-rim,[PLAYER]@[T]s
                                                                                                    [PLAYER] secured   →->[PLAYER]@[T]s
                                                                                                                            [EVENT]
                                                                               DEFENSE & BALL
                                                                           === POSSESSION    === [PLAYER]@[T]s -> [PLAYER]@[T]s
                                                                                                  DYNAMICS closest   [PLAYER] [PX]px · [DEG]°
                                      WASB                                 === DEFENSE & BALL DYNAMICS=== closest [PLAYER] [PX]px,
                                      ball tracking                        deﬂectionStage  1
                                                                                     [DEG]deg       dense windows w
                                                                                    When                                                                Gating
                                                                                                                    Text-only LLM
                                                                                                                   Text token        Event_Score
                                      SAM 2                                                                                                    a ∈A
                                      player seg & IDs                                                                        Text-only             event(w) > η
                                                                                                                                                Cascade
                                                                                                         Court Code
                                                                                                                                LLM              Gating
                                                                                    Stage 2                                          Window Center
                                                                                                                                         t_i
                                                                                                          gatedText
                                                                                                                window
                                                                                                                    token w
                                      DepthAnything                                 What                        Image token
                                                                                                                                             Event
                                                                                                                                                      Event
                                                                                                                                                      No Event
                                                                                                                                                               clip
                                                                                                                        Multi-modal
                                      depth estimation                                                             Multi-modal
                                                                                                                           LLM
                                                                                                                                LLM
                                                                                                        frame                                 c∈C
                                                                                                                                                        (ti, ci, si)
                                                                                                          Frames        [EVENT_TYPE]:[SCORE]
                                                                                                                                                   Event Clip

                                                                                           Cascaded two-stage reasoner
Figure 2. The CourtCode pipeline. A training-free perception stack feeds the compiler Φ, which turns each window w into its code
xw = Φ(w). Token colors mark code sections, and blue tokens represent frames. Stage 1 scores xw alone for the class-agnostic when
score event(w). Stage 2 reads xw plus sampled frames for what, giving events (ti , ci , si ), on windows with event(w) > η only.


a two-stage reasoning agent first determines when an event          3.4. CourtCode
occurs using a class-agnostic detector, and then identifies
what happened using a positives-only classifier on the de-          The reasoner requires a representation that provides explicit
tected windows. Thus, visual frames are used only for               multi-object spatial grounding, preserves the temporal evi-
fine-grained recognition and never enter the dense detection        dence that defines an event, and remains compact enough
stage.                                                              for efficient VLM processing. Each code xw carries six
                                                                    sections: S CENE, BALL T IMELINE, R IM I NTERACTION,
                                                                    P LAYERS, P OSSESSION, and D EFENSE & BALL DYNAM -
                                                                    ICS. Together, they meet these requirements along two axes.
3.3. Perception Layer
                                                                       Spatially, the code anchors each object to the court ge-
The perception requirements follow directly from the struc-         ometry. The S CENE section defines the global context,
ture of a basketball event. The ball must be tracked through        including rim position and depth, frame dimensions, and
rapid small-object motion, the rim must be localized to             the numbers of detected players and balls. Each BALL
determine whether the ball approaches or leaves the rim             T IMELINE entry records the ball’s 2D position, depth, rim-
plane, and player identities must remain consistent as pos-         relative height, and 2D/3D distance to the rim. The P LAY-
session changes and the camera moves. Because broad-                ERS section orders players by depth, while D EFENSE &
cast footage varies widely in viewpoint, court appearance,          BALL DYNAMICS captures the nearest-defender distance
and calibration, each measurement must be obtained with-            and spatial relationships among off-ball players. In the ex-
out in-domain training. We therefore use four off-the-              ample shown in Figure 3, these cues allow the reasoner to
shelf components, none trained or tuned on our dataset:             determine that the closest player pair is 71 px apart and far
Grounding DINO [22] detects players, the rim, and the               from the ball, providing explicit multi-player geometry that
backboard across different court settings; WASB [18, 35]            VLMs often infer unreliably from pixels alone.
tracks the small and fast-moving ball; SAM 2 [28] main-                 Temporally, the code represents sequences rather than
tains player identities across camera motion; and Depth             isolated snapshots. The BALL T IMELINE orders observa-
Anything V2 [47] estimates relative depth for rim-plane             tions over time and marks possession state, airborne mo-
reasoning. Each output feeds a section of the CourtCode,            tion, and vertical direction, allowing the reasoner to follow
including player tracks, ball trajectories, rim location, and       a trajectory t1 →t2 → . . . . In Figure 3, for example, the ball
depth cues. Therefore, the perception pipeline is designed          rises from below the rim at t=0.48 s to above it at t=1.12 s.
specifically to make the code’s temporal-spatial evidence           The R IM I NTERACTION section summarizes what happens
measurable.                                                         after the ball approaches the rim, distinguishing downward


                                                                4

                                                                                                                                     a
                                                                                                               string of Ka tokens y1:K a
                                                                                                                                          and evaluates it, using teacher-
                                                                                                               forced likelihood, and normalizes the resulting scores with
                                                                                                               a softmax:
                                                                                                                                     Ka
                                                                                                                                     ∑︂
                                                                                                                          ℓa (w) =         log pS 1 (yka | xw , y<k
                                                                                                                                                                 a
                                                                                                                                                                    ),
                                             Court Code
   === SCENE === duration 1.12s @ 25fps | frame 1280x720 | rim at (410,235) depth=0.20 [conf
                                                                                                                                     k=1                                 (1)
   0.52]; players tracked: 7 (ids [0, 1, 2, 3, 4, 5, 6]) | ball tracked in 29/29 frames; depth in [0,1],
   1=nearest. height: y smaller = higher in image.
                                                                                                                                                exp ℓa (w)
                                            ↗↘
   === BALL TIMELINE === (• held by Pn, / in flight)                                                                      PS 1 (a | xw ) = ∑︁                .
                                                                                                                                             a ∈A exp ℓa (w)
   t=0.00s •P1 | ball(1025,408) depth=0.39 hgt_vs_rim=-0.24H | ->rim 2D=638px Δdepth=0.19                                                     ′           ′
   ...
   t=0.48s  ↗   | ball(988,282) depth=0.19 hgt_vs_rim=-0.07H | ->rim 2D=579px Δdepth=0.01
   t=0.56s  ↗   | ball(950,235) depth=0.17 hgt_vs_rim=+0.00H | ->rim 2D=540px Δdepth=0.03
                                                                                                               The event score then collapses every event class into a sin-
   ...
   t=1.12s  ↗   | ball(702,85) depth=0.07 hgt_vs_rim=+0.21H | ->rim 2D=329px Δdepth=0.13
                                                                                                               gle event-versus-routine decision:
   === RIM INTERACTION (post-rim epilogue) === closest approach: t=1.12s 2D=329px
   Δdepth=0.13 (NOT at rim in 3D); no post-rim frames (tight window) — EVIDENCE
   INSUFFICIENT. === PLAYERS === shooter (last holder before rim): P1; no defender contesting at
   the rim moment. player depth order (near->far): P0 P6 P5 P3 P2 P1 P4 === POSSESSION
   === holder sequence: P1@0.0s; possession changes: 0 === DEFENSE & BALL DYNAMICS
                                                                                                                        event(w) = 1 − PS 1 (NO _ EVENT | xw ).          (2)
   === closest defender-to-ball: P1 95px (Δdepth=0.15) at t=0.44s, ball high (shot zone); ball
   deflection at that moment = 36deg; closest player-pair: 71px, FAR from ball (off-ball)
                                                                                                               and each window contributes one prediction at its center,
                                                                                                               yielding a per-window event score along the video. This
                                                                                                               separates temporal localization from the more difficult task
                                                                                                               of assigning a fine-grained class at the event boundary.
                                                                                                               Meanwhile, teacher-forced scoring produces stable and de-
                                                                                                               terministic candidate scores using one forward pass per can-
                                                                                                               didate. We call this stage class-agnostic because the class
Figure 3. A real CourtCode excerpt—the input to the reasoner.                                                  probabilities are marginalized into a single event score, and
The time-ordered BALL T IMELINE, the R IM I NTERACTION epi-                                                    only event(w) leaves this stage. This design can also de-
logue, and P OSSESSION/D EFENSE reversals let the reasoner re-                                                 tect events outside the s2 label space: defensive steals and
cover a screen despite ambiguous per-frame priors.                                                             blocks are absent from C, yet their windows may still reduce
                                                                                                               PS 1 (NO _ EVENT | xw ) and receive high event scores.
                                                                                                                   The second stage is applied only to windows selected by
motion through the rim plane from a deflection followed                                                        s1. Because each input window is already predicted to con-
by possession. The P OSSESSION section tracks changes                                                          tain an event, s2 performs positives-only classification over
in the ball holder, while D EFENSE & BALL DYNAMICS                                                             the four classes in C, without a NO _ EVENT option. Using
records direction reversals. Each code also includes weak                                                      the same teacher-forced scoring as Equation (1), it produces
candidate-event priors that the reasoner may override. In                                                      a class posterior PS 2 (c | ·), whose argmax determines the
Figure 3, the frame-level priors are ambiguous, but the off-                                                   event label. The classification confidence is then combined
ball player pair and possession sequence together reveal a                                                     with the s1 detection score to form the final prediction.
screen.
                                                                                                               3.6. In-context Fusion
3.5. Two-stage Reasoning
                                                                                                               We compare two regimes for the second-stage posterior on
The LLM processes the code much like a scout reviews a                                                         the same detected windows. In the text-only setting, a fine-
game log: it first scans the full sequence to identify when                                                    tuned LLM predicts the event class from the CourtCode
events occur, then revisits only the detected moments to de-                                                   alone: PS 2 (c | xw ). In the VLM-grounded setting, a fine-
termine what happened. The first stage (s1) is lightweight                                                     tuned VLM jointly processes the CourtCode and sampled
and class-agnostic, while the second stage (s2) performs                                                       video frames: PS 2 (c | xw , w). Fusion is performed entirely
more detailed reasoning and can incorporate visual evi-                                                        in context: the symbolic code and visual frames are rep-
dence from the corresponding video clips.                                                                      resented as tokens within a single input sequence, requiring
   The first stage is a class-agnostic detection pass. Be-                                                     no additional fusion module. The gap between the two rows
cause jointly predicting event timing and fine-grained la-                                                     is exactly what the frames add on top of the code: appear-
bels can propagate recognition errors into localization, this                                                  ance cues for visually distinctive classes, where geometry
stage estimates only whether an event has occurred. For                                                        alone underdetermines the label.
each dense window w, a text-only LLM takes the corre-
sponding code xw as input and scores the four event classes
                                                                                                               3.7. From Scores to Event Outputs
against a fifth candidate, NO EVENT, that stands for routine                                                   The two stages are combined multiplicatively to obtain
play: A = C ∪ {NO EVENT}. Rather than generating a label                                                       the final class-specific score for each window: s(w, c) =
freely, the model writes each candidate a as a fixed answer                                                    event(w) · PS 2 (c | xw , w). The predicted label is c⋆ =


                                                                                                           5

Table 1. Main results. MultiSports: class-agnostic spotting (when; 81 events) and 4-class clip classification (what; 83 clips). BasketEvent:
9-class multi-label what on 3,961 clips from 33 unseen games. Zero-shot VLMs see frames only. Bold/underline: best/second. BasketEvent
uses only our own perception. F1 and exact use per-class thresholds chosen on training clips.

                                           MultiSports Stage-1 (when)     MultiSports Stage-2 (what, 4-class)    BasketEvent (what)
                                                Avg-mAP ↑                    per-class F1 ↑         overall ↑ overall ↑
                 Method                        δ1   δ3  δ5      rec@.5   shot f.t. reb. scr.       ACC mF1 mAP mF1 exact
                 Trained in-domain
                 ActionFormer              56.8 71.3 74.1         –       –      –     –    –       –      –      –      –      –
                 TriDet                    58.9 65.9 68.0         –       –      –     –    –       –      –      –      –      –
                 SlowFast                  65.7 80.9 84.4        92.6    92.9   100   92.6 81.8    91.6   91.8    –      –      –
                 VideoMAE                   –    –    –           –      92.9   100   88.9 81.8    90.4   90.9    –      –      –
                 Zero-shot VLM (frames only)
                 Qwen2.5-VL-7B             43.2   66.8   71.3    79.0    50.7 0.0 0.0       27.7   32.5   19.6   20.6   27.6   0.8
                 Qwen3-VL-8B               50.6   76.5   79.9    85.2    66.7 0.0 0.0       28.6   48.2   23.8   26.2   30.1   3.2
                 InternVL3-8B              56.5   75.7   78.9    86.4    69.3 0.0 0.0        0.0   53.0   17.3   18.6   27.9   0.7
                 InternVL3.5-8B            55.1   74.8   78.5    86.4    69.0 0.0 0.0       22.2   53.0   22.8   20.2   25.8   0.6
                 Gemma-4-12B               49.6   70.2   74.8    81.5    61.5 0.0 0.0       22.2   43.4   20.9   22.3    7.2   5.2
                 GLM-4.6V-Flash            51.7   72.4   76.0    84.0    65.5 0.0 0.0       26.7   47.0   23.1   27.5   32.7   2.9
                 Qwen3.5-9B (our base)     55.8   76.3   79.6    87.7    71.4 25.0 20.0     33.3   54.2   37.4   31.6   37.1   3.3
                 CourtCode (ours) and ablations
                 Text-only (no pixels)  –    –    –               –      89.9 66.7 73.1 54.7       81.9   71.1   38.8   41.6   18.8
                 Frames-only (no code) 48.7 69.5 74.2            82.7    76.1 100 47.4 60.0        67.5   70.9   53.8   57.4   31.2
                 CourtCode (ours)      69.0 81.4 84.2            97.5    96.6 100 94.1 90.9        95.2   95.4   56.5   60.8   38.6



arg maxc∈C s(w, c), so a class receives a high score only                       and are neither trained nor tuned on either dataset. Stage 1
when Stage 1 predicts that the window contains an event                         scans each video with a stride of 1.5 s. Checkpoints, win-
and Stage 2 assigns that class a high posterior. During                         dow and perception configurations, QLoRA hyperparam-
inference, the system scans the video with dense win-                           eters and prompts are in Appendices A–B. The deploy-
dows, compiles the CourtCode for each window, and com-                          ment threshold η=0.9 does not affect any reported result,
putes the event score. Stage 2 is applied only to win-                          as shown in Appendix C.
dows whose event scores exceed a deployment threshold
η. (︁Each prediction is emitted
                            )︁ at the center of its window                      Tasks and Evaluation Metrics. Temporal event detec-
as center(w), c⋆ , s(w, c⋆ ) . For evaluation, we use the                       tion (when) measures how accurately events are localized:
unthresholded score sequence. We report results without                         a prediction is correct when it falls within a tolerance δ
temporal non-maximum suppression (NMS) as the primary                           of a ground-truth event [6]. We report Average-mAP for
setting and use temporal NMS only as an additional high-                        δ=1–5 s and recall@0.5 over all 319 dense predictions
precision operating point. The threshold η therefore affects                    without suppression. Fine-grained recognition (what) is
deployment only, not any reported metric.                                       four-way clip classification over C on MultiSports, scored
                                                                                by accuracy and macro-F1. On BasketEvent it is multi-
4. Experiments                                                                  label, scored by mAP, macro-F1 and exact match, with per-
                                                                                class thresholds chosen on training clips. Protocol details
Dataset. We evaluate on the basketball subset of Multi-                         are in Appendix C.
Sports [21], untrimmed broadcast videos with per-instance
temporal annotations. Its test set contains 12 videos, 81
ground-truth events and 319 densely sampled candidate                           Baselines. Because MultiSports targets tube detection
windows; fine-grained recognition uses 83 in-scope test                         rather than our event-detection protocol [40], we adapt
clips over four on-ball offensive classes, with 484 clips for                   representative baselines using their official implementa-
training. To test scale, we add BasketEvent [50]: 3,961 test                    tions. All are trained on the same split without test-
clips from 33 games unseen in training, with nine multi-                        set tuning, and their outputs are converted to center-
label event classes. Construction details are in Appendix B.                    time predictions under the same no-suppression setting
                                                                                (Appendix C). For when, we compare against Action-
                                                                                Former [49], TriDet [32] and a SlowFast [8] binary spot-
Implementation. We use Qwen3.5-9B as the text rea-                              ter; for what, against SlowFast and VideoMAE [36]. On
soner and Qwen3-VL-8B-Instruct as the VLM; on Bas-                              BasketEvent, a frames-only model trained with our recipe
ketEvent, Qwen3.5-9B also serves as the VLM. All reason-                        but without code serves as the trained baseline. We also
ers are adapted with 4-bit QLoRA on each dataset’s training                     evaluate zero-shot VLMs on frames: InternVL3-8B [5],
split only, while all perception components remain frozen                       InternVL3.5-8B [39], Qwen2.5-VL-7B [25], Qwen3-VL-


                                                                          6

                           GT ± δ tolerance       MLLM on frames
                           ground-truth event     actionness 1 − P(no_event)
    actionness


                 1.0


                 0.5


                 0.0
                  GT
                 Ours
       MLLM
                                                                                        Figure 5. CourtCode per-class F1 on BasketEvent (threshold
                                P23 drive → rim                    ball apex 3.4m
  court code                                                                            0.5), with precision and recall. Percentages give each class’s share
                                                        P4 catch @ arc                  of test clips. Dashed line represents the macro-F1 .
                       0       5          10         15            20          25
                                             time (s)
                                                                                        Fine-grained event recognition (what). On MultiSports,
Figure 4. Stage-1 detection on one test video. The actionness                           the code alone already reaches 81.9% accuracy and 71.1
1 − P (NO EVENT) is computed from the CourtCode alone and                               macro-F1 . Zero-shot VLMs collapse toward the majority
rises only on ground-truth events (red, shaded to the δ tolerance).                     class: apart from our base model Qwen3.5-9B, none recog-
Tracks: ours at @0.5 vs. a zero-shot VLM, dashed boxes marking                          nizes a single free throw or rebound, and macro-F1 stays at
errors; bottom: the compiled code.                                                      or below 37.4. Adding frames raises accuracy to 95.2% and
                                                                                        gives the best score on every class, on par with the trained
                                                                                        video classifiers. The gain over frames only is largest on the
8B [26], Qwen3.5-9B [27], Gemma-4-12B [11] and GLM-                                     temporally defined screen and rebound (+30.9 and +46.7
4.6V-Flash [38].                                                                        F1 ). BasketEvent tests whether this holds on a larger, harder
                                                                                        benchmark, with only our own perception. With the same
                                                                                        recipe, frames + code improves on frames only by +2.7
5. Results and Discussions                                                              mAP, +3.4 macro-F1 and +7.4 exact match. All zero-shot
                                                                                        VLMs stay between 20.2 and 31.6 mAP, including our own
5.1. Main Results                                                                       base model, so the task needs adaptation and is not solved
Temporal event detection (when). Decoupling localiza-                                   by scale alone. Fig. 5 breaks the result down by class.
tion from classification is the key design choice. As Tab. 1                            CourtCode reaches 95.4 F1 on free throw and above 71 on
shows, the class-agnostic detector reaches 69.0 Average-                                made shot, foul, missed shot and rebound, the events with
mAP at δ=1 s, ahead of the trained SlowFast spotter (65.7)                              a clear ball–rim or stoppage signature. Events defined by
and ActionFormer (56.8). This strictest tolerance matters                               possession changes are harder: assist reaches 54.2, turnover
most in basketball, where a shot and its rebound may be                                 45.2 and steal 41.0. Block, the rarest class (3% of clips),
only seconds apart. At δ=5 s it reaches 84.2 Average-mAP,                               remains the hardest at 12.6 F1 .
0.2 below SlowFast, and 97.5% recall, the highest of all
                                                                                        5.2. Ablation Studies
rows. It improves on coupled spotting by 26–31 points
at every tolerance. Fig. 4 plots the event score over a                                 Tab. 2 tests the cascade end to end, then the structure of
test video: it rises only near ground-truth events and stays                            the code, its content, and the perception behind it. In
low during routine play. All rows are scored on this full                               end-to-end spotting a hit needs both time and class cor-
sequence of 319 predictions without suppression, so the                                 rect: a coupled model that answers when and what with
gain does not come from choosing a high-recall thresh-                                  one score reaches 44.3 class-aware Average-mAP at δ=1 s
old. CourtCode thus matches a trained pixel spotter with-                               and our cascade 62.1, a gap that widens to 23.7 at δ=5 s
out in-domain perception training and without frames dur-                               (Tab. 2a; Appendix E). On MultiSports, collapsing the code
ing dense detection. With the same backbone and recipe, a                               to a static snapshot lowers detector Average-mAP from 84.2
frames-only detector reaches only 48.7 at δ=1 s and 82.7%                               to 70.0 and macro-F1 from 71.1 to 55.2 (Tab. 2b). Re-
recall, so the gain comes from the code rather than from                                moving any single layer costs 0.9–1.1 detection mAP and
fine-tuning. Zero-shot VLMs process frames densely yet                                  0.4–1.3 macro-F1 , while keeping only the BALL T IMELINE
reach only 43.2–56.5 at δ=1 s and at most 87.7% recall.                                 costs 13.1 and lowers detection to 76.9: the layers are com-


                                                                                    7

           (a) End-to-end pipeline
            Task: localize then recognize the event in an untrimmed clip. From raw frames alone, shot / rebound / steal look alike — all show a ball moving toward the rim. The cue is the
            temporal ball–rim–possession pattern, which the court code makes explicit.




                   End-to-end VLM baseline — reads raw video, no court code                                             Court code : our structured representation
                                                                                                               === SCENE ===
            Prompt to InternVL3-8B (full clip in, free-form out)                                               rim (811,192) depth=0.06 | players=8 | ball 25/29
            “Identify the highlight event (shot / rebound / steal / block / screen) and the time               depth in [0,1], 1=nearest
            window when it happens.”                                                                           === BALL TIMELINE === (• held Pn, ^/v flight)
                                                                                                               t=0.16 v depth 0.03 ->rim 59px <-- AT RIM PLANE
                                                                                                               t=0.40 v depth 0.05 ->rim 38px <-- AT RIM PLANE
                                                                                  Its answer                   t=0.64 v depth 0.08 ->rim 48px <-- AT RIM PLANE
                                                                                  event = shot                 t=0.88 •P3 depth 0.31 ->rim 141px (loose ball)
                                                                                  ✗ wrong class                t=1.12 •P3 depth 0.39 ->rim 217px
                                                                                                               === RIM INTERACTION ===
                                                                                                               closest 25px (IN RIM PLANE) -> ball OFF-RIM,
                                                                 ground-truth rebound                          then P3 secures it => REBOUND signature
                                                                                                               === POSSESSION ===
                            InternVL3-8B → shot ✗                                      too early!              holders: P3@0.8s | possession changes: 0




          Stage 1 · class-agnostic temporal localization                                               Stage 2 · event reasoning over the court code
                                                                                                       Step 1 — attempt reaches the rim. Ball descends (↓) into the rim plane at t=0.16–0.40s
           Score every 1-s window by 1 − P(no_event).                                                  (Δdepth≈0, 25–59px) — a scoring attempt arrives at the basket.
                                                                                                       Step 2 — miss, not a make. Closest approach 25px IN RIM PLANE, then the ball
           Peaks (≈0.95–0.98 here) isolate candidate                                                   deflects OFF-RIM and keeps falling (depth 0.05→0.31). No basket.
           event windows; ground-truth events (red dashes)                                             Step 3 — loose-ball recovery. P3 first gains the ball at t=0.88s, AFTER rim contact,
           land on the peaks. The peak window's court                                                  and holds it through t=1.12s — possession established post-rim.
           code is handed to Stage 2 for recognition.                                                  Step 4 — decision. A holder appears only post-rim with 0 possession changes before
                                                                                                       the rim → securing a missed shot = rebound.
                                                                                                       → Prediction: rebound conf 0.941 ✓ ground truth = rebound




Figure 6. Case study on a contested rebound. The code shows the ball going OFF - RIM with P3 securing it only post-contact; the cascade
classifies rebound (conf. 0.941, correct), while an end-to-end VLM picks a too-early window and the wrong class.


plementary, and performance comes from spatiotemporal                                                            Table 2. Ablations. (a) MultiSports end-to-end spotting, class-
structure rather than spatial layout.                                                                            aware Avg-mAP: a hit needs both time and class correct. (b) Mul-
                                                                                                                 tiSports, text-only reasoner, δ=5 s with light temporal NMS. (c, d)
   On BasketEvent, all rows share one backbone and recipe                                                        BasketEvent, Qwen3.5-9B with the same QLoRA recipe; shaded
(Tab. 2c). A generic per-frame code adds 1.4 mAP over                                                            rows are the default.
frames only; the event code, which states holders, passes,
shots and rim passes, adds 2.7 and raises macro-F1 from                                                                  (a) End-to-end (MultiSports)                                   δ=1 s    3s     5s
57.4 to 60.8 and exact match from 31.2 to 38.6. Shuffling                                                                Coupled (one model, when + what)                                44.3   50.8   53.6
                                                                                                                         Cascade (ours)                                                  62.1   73.4   77.3
event codes across clips drops mAP to 52.9, below frames
only, so the gain comes from what the code says about the                                                                (b) Temporal structure (MultiSports)                        Det. mAP   mF1 ACC
                                                                                                                         Spatiotemporal code                                           84.2     71.1 81.9
clip, not from extra tokens. The model must also learn to                                                                −R IM I NTERACTION                                            83.1     69.8 80.7
read it: without fine-tuning, the code lowers zero-shot mAP                                                              −P OSSESSION                                                  83.1     70.4 81.3
for all six VLMs, by 1.5 to 6.7. SAM3 tracks lift mAP to                                                                 −D EFENSE                                                     83.3     70.7 81.6
                                                                                                                         BALL T IMELINE only                                           76.9     58.0 80.7
57.7 and exact match to 42.1 (Tab. 2d), so better tracking                                                               Static snapshot                                               70.0     55.2 77.1
carries over directly to recognition.                                                                                    (c) Content of the code (BasketEvent)                           mAP    mF1 exact
                                                                                                                         Frames only (no code)                                           53.8   57.4 31.2
                                                                                                                          + generic per-frame code                                       55.2   58.4 39.0
5.3. Case Study                                                                                                           + event code (ours)                                            56.5   60.8 38.6
                                                                                                                          + event code, shuffled across clips                            52.9   56.9 35.6
Fig. 6 follows one test event from detection to recognition.                                                             (d) Perception (BasketEvent)                                    mAP    mF1 exact
The raw frames are ambiguous: a ball moving toward the                                                                   Own perception (ours)                                           56.5   60.8 38.6
                                                                                                                         SAM3 tracks (upper bound)                                       57.7   60.8 42.1
rim may be a shot, a rebound or a steal. The Ball Time-
line records the ball deflecting OFF - RIM, and Possession
shows P3 gaining control only after the rim contact, clear
evidence of a rebound. Stage 1 localizes the event window,                                                       6. Conclusion
and Stage 2 classifies it as a rebound with confidence 0.941.                                                    We presented CourtCode, a spatiotemporal code of bas-
A VLM reading the raw video instead selects an earlier win-                                                      ketball play with a cascaded reasoner that localizes events
dow and predicts the wrong class.                                                                                from the code alone and recognizes them from code and


                                                                                                          8

frames. On MultiSports, it outperforms frames-only mod-                   [11] Gemma Team. Gemma 4 technical report. arXiv preprint
els trained on the same backbone and zero-shot VLMs, and                       arXiv:2607.02770, 2026. 7
end to end the cascade beats a single-score coupled model                 [12] Silvio Giancola, Mohieddine Amine, Tarek Dghaily, and
by 17.8 class-aware mAP. On BasketEvent, an event-level                        Bernard Ghanem. SoccerNet: A scalable dataset for action
code improves recognition over frames only about twice                         spotting in soccer videos. In Proceedings of the IEEE/CVF
as much as a generic per-frame code. The main limitation                       Conference on Computer Vision and Pattern Recognition
is perception: tracking errors propagate into the code, and                    Workshops (CVPRW), 2018. 2, 3
rare defensive events such as blocks remain hard. Extend-                 [13] Silvio Giancola, Anthony Cioppa, Bernard Ghanem, and
ing CourtCode to full games and other sports is future work.                   Marc Van Droogenbroeck.           Deep learning for action
                                                                               spotting in association football videos. arXiv preprint
                                                                               arXiv:2410.01304, 2024. 3
References                                                                [14] James Hong, Haotian Zhang, Michaël Gharbi, Matthew
                                                                               Fisher, and Kayvon Fatahalian. Spotting temporally precise,
 [1] Amir Aghdam, Vincent Tao Hu, and Björn Ommer.                             fine-grained events in video. In Proceedings of the European
     Actalign: Zero-shot fine-grained video classification via                 Conference on Computer Vision (ECCV), 2022. 2, 3
     language-guided sequence alignment.            arXiv preprint        [15] Bin Huang, Xin Wang, Hong Chen, Zihan Song, and Wenwu
     arXiv:2506.22967, 2025. 3                                                 Zhu. VTimeLLM: Empower LLM to grasp video moments.
 [2] Siyu Cao, Lu Zhang, Ruizhe Zeng, and Zhi-yong Liu. To-                    In Proceedings of the IEEE/CVF Conference on Computer
     wards temporal compositional reasoning in long-form sports                Vision and Pattern Recognition (CVPR), 2024. 2, 3
     videos. arXiv preprint arXiv:2604.22226, 2026. 3                     [16] Wei-Jhe Huang, Min-Hung Chen, and Shang-Hong Lai.
 [3] Boyuan Chen, Zhuo Xu, Sean Kirmani, Brian Ichter, Danny                   Spatio-temporal context prompting for zero-shot action de-
     Driess, Pete Florence, Dorsa Sadigh, Leonidas Guibas, and                 tection. arXiv preprint arXiv:2408.15996, 2024. 3
     Fei Xia. SpatialVLM: Endowing vision-language mod-                   [17] Yanxiang Huang, Guohua Gao, Zhaoyang Wei, and Jianyuan
     els with spatial reasoning capabilities. In Proceedings of                Ni. Video evidence to reasoning: Efficient video under-
     the IEEE/CVF Conference on Computer Vision and Pattern                    standing via explicit evidence grounding. arXiv preprint
     Recognition (CVPR), pages 14455–14465, 2024. 2, 3                         arXiv:2601.07761, 2026. 3
 [4] Jieneng Chen et al. Thinking with spatial code for physical-         [18] Yu-Chuan Huang, I-No Liao, Ching-Hsuan Chen, Tsì-Uîk
     world video reasoning. arXiv preprint arXiv:2603.05591,                   İk, and Wen-Chih Peng. TrackNet: A deep learning network
     2026. 2, 3                                                                for tracking high-speed and tiny objects in sports applica-
                                                                               tions. In IEEE International Conference on Advanced Video
 [5] Zhe Chen, Jiannan Wu, Wenhai Wang, Weijie Su, Guo Chen,
                                                                               and Signal Based Surveillance (AVSS), 2019. 4
     Sen Xing, Muyan Zhong, Qinglong Zhang, Xizhou Zhu,
     Lewei Lu, Bin Li, Ping Luo, Tong Lu, Yu Qiao, and Jifeng             [19] Jindong Jiang, Xiaohui Li, Zhaoyang Liu, et al. STORM:
     Dai. InternVL: Scaling up vision foundation models and                    Token-efficient long video understanding for multimodal
     aligning for generic visual-linguistic tasks. In Proceedings              LLMs. arXiv preprint arXiv:2503.04130, 2025. 2, 3
     of the IEEE/CVF Conference on Computer Vision and Pat-               [20] Bo Li, Yuanhan Zhang, Dong Guo, Renrui Zhang, Feng
     tern Recognition (CVPR), 2024. 6                                          Li, Hao Zhang, Kaichen Zhang, Yanwei Li, Ziwei Liu, and
                                                                               Chunyuan Li. LLaVA-OneVision: Easy visual task transfer.
 [6] Anthony Cioppa, Silvio Giancola, Vladimir Somers, Victor
                                                                               arXiv preprint arXiv:2408.03326, 2024. 1, 3
     Joos, Floriane Magera, et al. SoccerNet 2024 challenges re-
                                                                          [21] Yixuan Li, Lei Chen, Runyu He, Zhenzhi Wang, Gang-
     sults. In Proceedings of the 7th International ACM Workshop
                                                                               shan Wu, and Limin Wang. MultiSports: A multi-person
     on Multimedia Content Analysis in Sports, 2024. 2, 3, 6
                                                                               video dataset of spatio-temporally localized sports actions.
 [7] Yutao Cui, Chenkai Zeng, Xiaoyu Zhao, Yichun Yang,                        In Proceedings of the IEEE/CVF International Conference
     Gangshan Wu, and Limin Wang. SportsMOT: A large multi-                    on Computer Vision (ICCV), pages 13536–13545, 2021. 2,
     object tracking dataset in multiple sports scenes. In Proceed-            3, 6
     ings of the IEEE/CVF International Conference on Com-                [22] Shilong Liu, Zhaoyang Zeng, Tianhe Ren, Feng Li, Hao
     puter Vision (ICCV), 2023. 2, 3                                           Zhang, Jie Yang, Chunyuan Li, Jianwei Yang, Hang Su, Jun
 [8] Christoph Feichtenhofer, Haoqi Fan, Jitendra Malik, and                   Zhu, and Lei Zhang. Grounding DINO: Marrying DINO
     Kaiming He. SlowFast networks for video recognition. In                   with grounded pre-training for open-set object detection. In
     Proceedings of the IEEE/CVF International Conference on                   Proceedings of the European Conference on Computer Vi-
     Computer Vision (ICCV), 2019. 6                                           sion (ECCV), 2024. 1, 4
 [9] Chaoyou Fu, Yuhan Dai, Yongdong Luo, Lei Li, Shuhuai                 [23] NVIDIA. LocateAnything3D: Vision-language 3d detection
     Ren, Renrui Zhang, et al. Video-MME: The first-ever com-                  with chain-of-sight. arXiv preprint arXiv:2511.20648, 2025.
     prehensive evaluation benchmark of multi-modal LLMs in                    3
     video analysis. arXiv preprint arXiv:2405.21075, 2024. 1,            [24] Bowei Pu, Chuanbin Liu, Yifan Ge, Peicheng Zhou, Yiwei
     2, 3                                                                      Sun, Zhiying Lu, Zhangchi Hu, and Hongtao Xie. Decou-
[10] Gemini Team. Gemini 1.5: Unlocking multimodal under-                      pling perception from reasoning for hallucination-resistant
     standing across millions of tokens of context. arXiv preprint             video understanding. arXiv preprint arXiv:2511.18463,
     arXiv:2403.05530, 2024. 1, 3                                              2025. 3


                                                                      9

[25] Qwen Team. Qwen2.5-VL technical report. arXiv preprint               [39] Weiyun Wang, Zhangwei Gao, Lixin Gu, Hengjun Pu, Long
     arXiv:2502.13923, 2025. 3, 6                                              Cui, Xingguang Wei, Zhaoyang Liu, et al. InternVL3.5: Ad-
[26] Qwen Team. Qwen3-VL technical report. arXiv preprint                      vancing open-source multimodal models in versatility, rea-
     arXiv:2511.21631, 2025. 1, 3, 7                                           soning, and efficiency. arXiv preprint arXiv:2508.18265,
[27] Qwen Team.         Qwen3.5: Towards native multimodal                     2025. 6
     agents.      https : / / www . alibabacloud . com /                  [40] Dekun Wu, He Zhao, Xingce Bao, and Richard P. Wildes.
     blog/qwen3-5-towards-native-multimodal-                                   Sports video analysis on large-scale data. In Proceedings
     agents_602894, 2026. 7                                                    of the European Conference on Computer Vision (ECCV),
[28] Nikhila Ravi, Valentin Gabeur, Yuan-Ting Hu, Ronghang                     2022. 6
     Hu, Chaitanya Ryali, Tengyu Ma, Haitham Khedr, Roman                 [41] Tao Wu, Runyu He, Gangshan Wu, and Limin Wang.
     Rädle, Chloe Rolland, Laura Gustafson, Eric Mintun, Junt-                 Sportshhi: A dataset for human-human interaction detection
     ing Pan, Kalyan Vasudev Alwala, Nicolas Carion, Chao-                     in sports videos. In Proceedings of the IEEE/CVF Confer-
     Yuan Wu, Ross Girshick, Piotr Dollár, and Christoph Feicht-               ence on Computer Vision and Pattern Recognition (CVPR),
     enhofer. SAM 2: Segment anything in images and videos.                    2024. 2
     arXiv preprint arXiv:2408.00714, 2024. 1, 4                          [42] Artur Xarles, Sergio Escalera, Thomas B. Moeslund, and Al-
[29] Shuhuai Ren, Linli Yao, Shicheng Li, Xu Sun, and Lu                       bert Clapés. T-DEED: Temporal-discriminability enhancer
     Hou. TimeChat: A time-sensitive multimodal large lan-                     encoder-decoder for precise event spotting in sports videos.
     guage model for long video understanding. In Proceedings                  In Proceedings of the IEEE/CVF Conference on Computer
     of the IEEE/CVF Conference on Computer Vision and Pat-                    Vision and Pattern Recognition Workshops (CVPRW), 2024.
     tern Recognition (CVPR), 2024. 2, 3                                       2, 3
[30] Sanchayan Santra, Vishal Chudasama, Pankaj Wasnik, and               [43] Hao Xu, Arbind Agrahari Baniya, Sam Wells, Mo-
     Vineeth N. Balasubramanian. Precise event spotting in sports              hamed Reda Bouadjenek, Richard Dazeley, and Sunil
     videos: Solving long-range dependency and class imbalance.                Aryal. Deep learning for sports video event detection:
     arXiv preprint arXiv:2503.00147, 2025. 3                                  Tasks, datasets, methods, and challenges. arXiv preprint
[31] Xiaoqian Shen, Yunyang Xiong, Changsheng Zhao, Lemeng                     arXiv:2505.03991, 2025. 3
     Wu, Jun Chen, et al. LongVU: Spatiotemporal adaptive                 [44] Jinglin Xu, Guohao Zhao, Sibo Yin, Wenhao Zhou, and
     compression for long video-language understanding. arXiv                  Yuxin Peng. FineSports: A multi-person hierarchical sports
     preprint arXiv:2410.17434, 2024. 2, 3                                     video dataset for fine-grained action understanding. In Pro-
[32] Dingfeng Shi, Yujie Zhong, Qiong Cao, Lin Ma, Jia Li, and                 ceedings of the IEEE/CVF Conference on Computer Vision
     Dacheng Tao. TriDet: Temporal action detection with rela-                 and Pattern Recognition (CVPR), pages 21773–21782, 2024.
     tive boundary modeling. In Proceedings of the IEEE/CVF                    2, 3
     Conference on Computer Vision and Pattern Recognition                [45] Lingrui Xu, Mandi Liu, and Lei Zhang. Tacticexpert:
     (CVPR), 2023. 6                                                           Spatial-temporal graph language model for basketball tac-
[33] Yoonho Shin, Sanghoon Park, Youngsub Han, Byoung-Ki                       tics. arXiv preprint arXiv:2503.10722, 2025. 2
     Jeon, Soonyoung Lee, and Byung Jun Kang. Soccer-clip:                [46] Jihan Yang, Shusheng Yang, Anjali W. Gupta, Rilyn Han,
     Vision language model for soccer action spotting. IEEE Ac-                Li Fei-Fei, and Saining Xie. Thinking in space: How mul-
     cess, 13:44354–44365, 2025. 2                                             timodal large language models see, remember, and recall
[34] Gurkirt Singh, Vasileios Choutas, Suman Saha, Fisher Yu,                  spaces. arXiv preprint arXiv:2412.14171, 2024. 2, 3
     and Luc Van Gool. Spatio-temporal action detection under
                                                                          [47] Lihe Yang, Bingyi Kang, Zilong Huang, Zhen Zhao, Xiao-
     large motion. In Proceedings of the IEEE/CVF Winter Con-
                                                                               gang Xu, Jiashi Feng, and Hengshuang Zhao. Depth any-
     ference on Applications of Computer Vision (WACV), 2023.
                                                                               thing V2. In Advances in Neural Information Processing
     3
                                                                               Systems (NeurIPS), 2024. 4
[35] Shuhei Tarashima, Muhammad Abdul Haq, Yushan Wang,
                                                                          [48] Hongwei Yin, Richard O. Sinnott, and Glenn T. Jayaputera.
     and Norio Tagawa. Widely applicable strong baseline for
                                                                               A survey of video-based human action recognition in team
     sports ball detection and tracking. In British Machine Vision
                                                                               sports. Artificial Intelligence Review, 57:293, 2024. 3
     Conference (BMVC), 2023. 4
                                                                          [49] Chenlin Zhang, Jianxin Wu, and Yin Li. ActionFormer:
[36] Zhan Tong, Yibing Song, Jue Wang, and Limin Wang.
                                                                               Localizing moments of actions with transformers. In Pro-
     VideoMAE: Masked autoencoders are data-efficient learners
                                                                               ceedings of the European Conference on Computer Vision
     for self-supervised video pre-training. In Advances in Neural
                                                                               (ECCV), 2022. 6
     Information Processing Systems (NeurIPS), 2022. 6
[37] Kim Hoang Tran, Phuc Vuong Do, Ngoc Quoc Ly, and Ngan                [50] Yu Zhang, Jiayuan Rao, Haoning Wu, and Weidi Xie. Bas-
     Le. Unifying global and local scene entities modelling for                ketevent: Understanding who did what and when in basket-
     precise action spotting. In International Joint Conference on             ball videos. arXiv preprint arXiv:2607.21267, 2026. 2, 3,
     Neural Networks (IJCNN), 2024. 2                                          6
[38] V Team et al. GLM-4.5V and GLM-4.1V-Thinking: To-
     wards versatile multimodal reasoning with scalable rein-
     forcement learning. arXiv preprint arXiv:2507.01006, 2025.
     7


                                                                     10

     CourtCode: When and What — Thinking with a Spatiotemporal Code for
               VLM-Grounded Basketball Event Understanding
                                                         Supplementary Material
A. Prompt Templates and Candidate Verbal-                               Stage-1 system prompt (scoring scaffold — no label is decoded) (cont.)

    izations                                                                       the video.

                                                                            The window was auto-proposed and MAY NOT contain
All reasoners are read out by teacher-forced candidate scor-                     a real event. Classify it into EXACTLY ONE
ing (Eq. (1)): the fixed candidate string of each class is                       of: shot, free_throw, rebound, screen,
                                                                                 no_event.
appended to the chat-templated prompt, the log-likelihood
of its tokens is summed, and the candidates are normal-                     Definitions:
                                                                            - shot: a field-goal attempt (2pt/3pt) -- the
ized by a softmax. No free-form generation is parsed at                          ball is released and travels in an arc
any point, and the chat template’s reasoning mode is dis-                        toward the rim (reaches the rim plane).
                                                                            - free_throw: an uncontested shot from the
abled (enable_thinking=False). The boxes below                                   free-throw line, play stopped, the shooter
quote the strings shipped with the code release: literal new-                    alone at the line.
                                                                            - rebound: after a missed shot the ball comes off
lines are preserved, soft line wraps are display-only, and em                    the rim/backboard and a player secures it
dashes are shown as -. The boxes show the MultiSports                            (ball off-rim, then a holder).
                                                                            - screen: an off-ball offensive player sets a
prompts; the BasketEvent variant is described at the end of                      stationary body block to free a teammate (a
this section.                                                                    close off-ball player pair away from the
                                                                                 ball).
 Teacher-forced candidate strings                                           - no_event: routine play (dribble, pass,
                                                                                 transition, set-up) with none of the above.
     Text stages : Final Answer: {"event_type": "<c>"}
                                                                                 When the cues are weak/absent, choose
     Stage-2 VLM : {"event_type": "<c>"}
                                                                                 no_event.

At fine-tuning time the supervised target is the same string                Output EXACTLY two lines:
                                                                            Thought: <one sentence citing the decisive cue>
(plus end-of-sequence), with the loss masked to the answer                  Final Answer: {"event_type": "<one of: shot,
tokens only (prompt positions set to −100) — training and                        free_throw, rebound, screen, no_event>"}
evaluation share one verbalization, and scoring stays deter-
ministic at one forward pass per candidate. The candidate               Stage-1 readout: the detection score

strings share one template and differ only in the class-name                candidates = {shot, free_throw, rebound, screen,
                                                                                 no_event}
tokens, so candidate lengths differ by a few tokens and                     P(a | x_w) = softmax over the five candidate
Eq. (1) is not length-normalized. This does not affect the                       strings    (Eq. (1))
                                                                            event(w)     = 1 - P(no_event | x_w)
Stage-1 detection score, which reads only the NO _ EVENT                               (Eq. (2))
candidate of fixed length; for Stage-2’s class comparison,                  (no text is generated; the class argmax is never
                                                                                 used)
fine-tuning on the same verbalizations calibrates the per-
class scores.
                                                                        User turn (both text stages; CourtCode inserted verbatim)

                                                                            STRUCTURED WORLD-STATE:
Stage-1 class-agnostic detector (text-only). Stage 1 is a
detector, but its prompt deliberately reads like a five-way                 <CourtCode x_w>
choice: the named classes exist only to define the candidate                Classify this window. Output the two required
set A that Eq. (1) scores. At inference nothing is gener-                        lines only.
ated and no label is ever decoded — each candidate string
                                                                       The Stage-2 text classifier uses the same user turn with
is likelihood-scored, and the only quantity that leaves this
                                                                       “window” replaced by “clip”.
stage is the detection score, which marginalizes the class di-
mension away. The class posterior of this stage is discarded;
labels are assigned only by Stage 2, on gated windows.
                                                                       Stage-2 text-only classifier.
 Stage-1 system prompt (scoring scaffold — no label is decoded)         Stage-2 (text-only) system prompt

     You are an expert basketball event analyst. You                        You are an expert basketball event analyst. You
          receive a STRUCTURED TEXT world-state (ball                            receive a STRUCTURED TEXT world-state (ball
          trajectory, ball-vs-rim 2D distance and                                trajectory/position, ball-vs-rim 2D distance
          depth gap, a rim-interaction section,                                  and depth gap, a rim-interaction section,
          players, possession, and a DEFENSE & BALL                              players, possession, and a DEFENSE & BALL
          DYNAMICS section) extracted from a SHORT                               DYNAMICS section) extracted from a SHORT
          candidate window of a game. You do NOT see                             clip. You do NOT see the video.




                                                                   1

 Stage-2 (text-only) system prompt (cont.)                          class. The frames-only, text-only and frames+code rows
                                                                    differ only in which of the two inputs is present.
     The clip contains exactly one on-ball offensive
          event. Choose EXACTLY ONE of: shot,
          free_throw, rebound, screen.
                                                                    B. Implementation, Training, and Data Details
     Definitions:
     - shot: a field-goal attempt (2pt/3pt) -- the
          ball is released and travels in an arc                    Model inventory. All perception components are used
          toward the rim (reaches the rim plane).                   off-the-shelf with no in-domain training or per-game tun-
     - free_throw: an uncontested shot from the
          free-throw line, play stopped, the shooter                ing; the ball tracker is WASB’s publicly released basket-
          alone at the line.                                        ball weight, trained on external ball-detection footage rather
     - rebound: after a missed shot the ball comes off
          the rim/backboard and a player secures it                 than MultiSports or BasketEvent.
          (ball off-rim, then a holder).
     - screen: an off-ball offensive player sets a
          stationary body block to free a teammate (a
          close off-ball player pair away from the
          ball).                                                    Perception settings. Grounding DINO runs per
     Output EXACTLY two lines:                                      frame with the text prompt “a basketball. a
     Thought: <one sentence citing the decisive cue>                basketball player. a basketball rim
     Final Answer: {"event_type": "<one of: shot,
          free_throw, rebound, screen>"}                            hoop.” at box threshold 0.25 and text threshold 0.20.
                                                                    The rim is aggregated as the median detection across the
                                                                    window’s frames; player identities come from SAM 2
Stage-2 VLM (frames + code, in-context fusion). A sin-              promptable mask tracking with greedy centroid asso-
gle user message carries the ≤ 8 sampled frames as images           ciation; the ball track is selected among candidates by
followed by the text below (no system prompt); the Court-           ballistic gating (physically plausible flight), with the
Code is inserted after “Structured cues”:                           WASB heatmap tracker handling the small, fast-moving
 Stage-2 VLM user message (after the frame images)                  ball. Depth Anything V2 provides relative depth nor-
     These frames are a short basketball clip that                  malized to [0, 1] (1 = nearest), read at each object
          CONTAINS exactly one event. shot: a                       centroid; the rim-plane test compares ball and rim depth,
          field-goal attempt (2pt/3pt) -- ball
          released in an arc toward the rim.                        so depth is used ordinally only. Each window is sub-
          free_throw: an uncontested shot from the                  sampled to at most F =32 frames before perception.
          free-throw line, play stopped, shooter alone
          at the line. rebound: after a missed shot                  Table 3. Model inventory. HuggingFace identifiers abbreviated.
          the ball comes off the rim/backboard and a
          player secures it. screen: an off-ball
          offensive player sets a stationary body                   Role                   Checkpoint                Notes
          block to free a teammate.                                 Open-vocab detection   grounding-dino-tiny       players/rim/backboard
     Classify the clip as EXACTLY one of: shot,
          free_throw, rebound, screen.                              Ball tracking          WASB-SBDT (HRNet)         basketball weight
                                                                    Player IDs             sam2.1-hiera-tiny         mask tracking
     Structured cues extracted from this clip:                      Monocular depth        Depth-Anything-V2-Small   relative depth
     <CourtCode x_w>                                                Text reasoner          Qwen3.5-9B                Stage 1/2, teacher-forced
                                                                    VLM (MultiSports)      Qwen3-VL-8B-Instruct      frames + code
     Answer with JSON only.                                         VLM (BasketEvent)      Qwen3.5-9B                frames + code

The frames-only ablation uses the same message with the
“Structured cues” block removed; the code-only rows use
the Stage-2 text classifier above. This is the entire fusion        QLoRA fine-tuning. Both reasoners load as 4-bit NF4
mechanism: code and frames meet as tokens in one se-                double-quantized bases (fp16 compute). The Stage-1 de-
quence, with no added architecture.                                 tector and the Stage-2 text classifier are two adapters over
                                                                    the same quantized text base, swapped at inference; on
BasketEvent (multi-label what). BasketEvent clips can               MultiSports the Stage-2 VLM is a separate base, while on
contain several events, so the prompt lists the event defini-       BasketEvent Qwen3.5-9B serves all three input settings.
tions and asks for one <event>: <yes|no> line per                   All adapters use LoRA r=16, α=32, dropout 0.05 on the
event instead of a single label. The system prompt states           q/k/v/o/gate/up/down projections, AdamW, and the answer-
what the model receives (the sampled frames, the code, or           token loss masking of Appendix A; the MultiSports runs
both), and the user turn carries the frames followed by the         additionally use class-balanced oversampling. Per-run set-
code under the same “STRUCTURED WORLD-STATE”                        tings are in Table 4. The VLM sees 8 frames per clip, long
header as above. The readout follows Eq. (1) per event:             side ≤448 px; clips with fewer than 4 decodable frames are
the yes and no continuations of each line are likelihood-           excluded. Training ran on A100 GPUs; each 4-bit run fits a
scored and normalized, and P (yes) is the score of that             single ∼24 GB GPU.


                                                                2

                Table 4. QLoRA fine-tuning settings.                                frames; (ii) event code, which is compiled from the same
                                                                                    perception outputs but states events rather than frames: the
     Run                                    lr          epochs   grad. accum.       two teams (clustered from jersey colour), the ball-holder
                                                 −4
     Stage-1 detector (text)            2×10              3             4           timeline, passes and team switches, shot attempts (release,
     Stage-2 classifier (text)          2×10−4            4             4
                                                                                    flight, rim approach, next holder), ball passes through the
     Stage-2 VLM (frames+code)          1×10−4            3             8
     BasketEvent (all input settings)   2×10−4            1             8           rim region, and dead-ball stoppages; (iii) shuffled, where
                                                                                    the trained frames+code model is evaluated with each test
                                                                                    clip receiving the event code of a different clip; and (iv)
Window and dataset construction. Stage-1 training                                   SAM3 tracks, where the event code is compiled from the
windows come from the 25 training videos with the most                              dense 25 fps SAM3 player and ball tracks distributed with
annotated events (disjoint from the 12 test videos): one pos-                       the dataset instead of our SAM 2 and WASB tracks (the rim
itive window centered on every ground-truth event (half-                            still comes from our perception), which we report as an up-
width τ =1.6 s, window 3.2 s) plus 5 sampled negative win-                          per bound on tracking quality.
dows per video whose centers lie more than two half-widths
from every event. Stage-1 test windows tile the 12 held-out                         C. Evaluation Protocol and Baseline Adapta-
videos densely at stride ∆=1.5 s, yielding the 319 windows
                                                                                        tion
scored in Table 1; ground truth is the merged set of all an-
notated event times. Stage-2 uses 484 training clips and                            Spotting metric. Each dense window contributes one
83 in-scope test clips built from the same non-overlapping                          prediction at its center time with score event(w). For each
video split, each carrying the CourtCode compiled from                              tolerance δ, predictions are sorted by score and matched
its own ≤ 32 dense frames. Stage-2 clips are cut from                               greedily one-to-one to ground-truth event times within
the per-instance tube annotations—one clip per annotated                            |t − tgt | ≤ δ per video; average precision uses the stan-
event, spanning that event’s own frames—so each clip con-                           dard VOC-interpolated form, with all annotated event types
tains exactly one in-scope event by construction; they are                          merged into one event class (class-agnostic). The head-
not drawn from the dense Stage-1 windows.                                           line curve applies no suppression; recall@.5 reports the
                                                                                    fixed operating point score ≥ 0.5. The light-NMS vari-
Label mapping. MultiSports basketball labels map onto                               ant suppresses any prediction within 2 s of a higher-scored
our vocabulary as in Table 5; steal/block clips are excluded                        one in the same video. A dense window may span more
from Stage-2 by class membership (out-of-scope, detected                            than one event (a shot, then its rebound); the class-agnostic
by Stage 1 only).                                                                   score only asks whether the window is routine, and the
  Table 5. Label mapping from MultiSports to our vocabulary.                        greedy one-to-one matching credits each prediction to at
                                                                                    most one ground-truth event, with clustered events recov-
              MultiSports label                  Ours                               ered by neighboring windows whose centers fall nearer each
              2-point shot, 3-point shot         shot
                                                                                    event.
              free throw                         free_throw
              offensive/defensive rebound        rebound
              screen                             screen
                                                                                    Trained baselines. Every trained baseline uses its official
              pass steal, dribble steal          steal (Stage-1 only)               implementation, is trained on the same MultiSports train-
              block, interfere shot              block (Stage-1 only)               ing videos as our reasoners with its default hyperparame-
                                                                                    ters, and is never tuned on the test split. For when, Ac-
BasketEvent. We use the real-game broadcast clips of                                tionFormer and TriDet are trained on this split and their
BasketEvent (about 9 s each, centered on a play): 8,025                             predicted segments are converted to center-time spots; the
training clips and 3,961 test clips from 33 games that do                           SlowFast spotter is trained as a binary event-vs-background
not appear in training. Each clip carries one or more of                            window scorer over the same windows; all are scored on
nine event labels: made shot, missed shot, free throw, foul,                        the identical no-suppression curve. For what, SlowFast and
turnover, rebound, assist, block and steal. The dataset’s                           VideoMAE are trained on the same 484 clips as our Stage-2
tenth label, jump ball, occurs in only six test clips and is                        classifiers and evaluated on the same 83 test clips. Zero-shot
left out of the class-averaged metrics. Every model reads 8                         VLM rows use the public instruction-tuned checkpoints on
uniformly sampled frames (long side ≤448 px). All codes                             the same sampled frames.
in Table 1 are compiled from our own frozen perception
stack with the settings above; no dataset-provided tracks,                          BasketEvent metrics. Recognition on BasketEvent is
boxes or jersey attributes are used. The code variants of Ta-                       multi-label. mAP is the mean of the per-class average pre-
ble 2(c,d) are: (i) generic per-frame code, the six-section                         cision over the nine classes and needs no threshold. For
CourtCode of the main text compiled on the clip’s sampled                           macro-F1 and exact match, each class is thresholded at the


                                                                                3

value that maximizes its F1 on 1,500 training clips scored by        that class’s probability as the score. The two differ only
the same model; the test set is never used to choose a thresh-       in how the scores are formed, not in training data or back-
old. Exact match requires every label of a clip to be correct.       bone. The cascade reaches 62.1/73.4/77.3 at δ=1/3/5 s
Zero-shot VLMs are scored with the same prompt, readout              against 44.3/50.8/53.6 for the coupled model, gains of
and threshold protocol. For the zero-shot code experiment            +17.8, +22.6 and +23.7 points. At δ=5 s the cascade’s
of Sec. 5.2, the code is appended to the same frames-only            per-class AP is 86.5 (shot), 92.0 (free_throw), 62.5
prompt without any fine-tuning.                                      (rebound) and 68.2 (screen); the residual gap concen-
                                                                     trates on rebound and screen, whose evidence is a tem-
Gate and windowing. No evaluation in this paper ap-                  porally extended pattern that degrades fastest when a dense
plies the gate: Stage-1 Average-mAP integrates the full no-          window sits off-center. These numbers are not comparable
suppression curve, and the cascade evaluation scores every           to the clip-level Stage-2 results of Table 1: there the classi-
test window, so η (set to 0.9 for deployment) touches no re-         fier reads ground-truth event clips, whereas here it runs on
ported number. The window parameters (τ =1.6 s, ∆=1.5 s,             dense candidate windows, so the metric compounds local-
F =32) were fixed once when the corpus was built and never           ization and class-assignment error.
swept against the test videos; the test-window corpus itself
carries no labels—ground truth lives in a separate file read         Which parts of the code matter? Table 6 repeats the sec-
only by the scoring scripts.                                         tion ablation of Table 2(b) with the protocol spelled out:
                                                                     one section at a time is removed from the compiled test
D. Static-Code Ablation Specification                                codes, which are then rescored with the unchanged mod-
                                                                     els (inference-time input ablation; the retrained static snap-
The static snapshot of Table 2(b) is produced by post-
                                                                     shot anchors the lower end). No single section is critical:
processing the compiled codes only (no perception re-run).
                                                                     each removal costs 0.9–1.1 detection mAP and at most 1.3
Removed, as temporal evidence: the BALL T IMELINE
                                                                     mF1 . Keeping only the BALL T IMELINE, however, reduces
is collapsed to a single representative ball frame (no se-
                                                                     mF1 by 13.1 points and detection by 7.3, indicating that the
quence, no flight markers); the R IM I NTERACTION epi-
                                                                     remaining sections are complementary rather than individ-
logue is dropped; the P OSSESSION holder sequence and
                                                                     ually decisive. The BALL T IMELINE therefore provides the
possession-change counts are reduced to the last holder
                                                                     core temporal evidence, while the other sections jointly sup-
only; ball-direction reversals and per-moment deflection
                                                                     ply contextual information needed for more reliable classi-
cues are dropped from D EFENSE; and the candidate-event
                                                                     fication.
priors are dropped, since they are inferred from the timeline        Table 6. Inference-time input ablations, as in Table 2(b) (detector
and would leak temporal conclusions into the static con-             under the original training configuration; classifier is the text-only
dition. Kept, as the single-frame spatial snapshot: S CENE,          4-class model).
P LAYERS (depth order, roles), one ball frame, and static dis-
tances. The same detector and classifier are then retrained            Code variant                              Det. AP@δ5   Cls. ACC   Cls. mF1
and evaluated on this corpus.                                          full code                                    84.2        81.9       71.1
                                                                       −R IM I NTERACTION                           83.1        80.7       69.8
E. Additional Analyses                                                 −P OSSESSION                                 83.1        81.3       70.4
                                                                       −D EFENSE                                    83.3        81.6       70.7
                                                                       BALL T IMELINE only                          76.9        80.7       58.0
End-to-end class-aware spotting. Table 2(a) evaluates
                                                                       static snapshot (retrained; Table 2(b))      70.0        77.1       55.2
localization and recognition jointly over the untrimmed
test videos, with class-aware Average-mAP over C =
{shot, free_throw, rebound, screen}: a predic-                       Token budget. The compiled code averages 1,601 tokens
tion is credited only if it is both within δ of an event             per Stage-1 window (median 1,690, p90 2,020) and 1,141
and carries that event’s label. One temporal spot is de-             per Stage-2 clip—about 5× fewer tokens than the ∼8k vi-
rived from the center of each in-scope tube annotation;              sion tokens of the same 32-frame window at 4482 , with no
defensive steal/block events are excluded so that the                vision encoder in the dense stage. This is the sense in which
label space matches Stage 2. As in the Stage-1 evalua-               the dense stage is efficient: it is a context-budget property
tion, every dense test window is scored with no suppres-             rather than a latency one. It bounds what the dense stage
sion and without the gate. The cascade scores class c as             must hold in context and how that cost grows with video
event(w) · PS2 (c | xw ), with the text-only Stage-2 clas-           length, but it does not translate proportionally into wall-
sifier, so both stages read the code alone. The coupled              clock. A Stage-1 text candidate over 1,601 tokens costs
baseline answers when and what with one score: it is the             0.56 s, while a Stage-2 VLM candidate over 1,141 tokens
same fine-tuned Stage-1 model, decoded as a five-way clas-           plus eight frames costs 0.65 s—the two are comparable,
sifier, so each window emits its argmax class over A with            because 4-bit unbatched decoding is latency- rather than


                                                                 4

throughput-bound. As Table 7 shows, the wall-clock of the                              tracker; at a keyframe stride of 8 it costs 0.26 s instead of
reference implementation is dominated by perception, not                               2.11 s, and Stage-1 detection falls from 84.2 to 79.3—still
by reasoning.                                                                          above trained ActionFormer (74.1) and TriDet (68.0). Sec-
                                                                                       ond, consecutive windows overlap by 1.7 s, so each frame
                                                                                       is currently processed 2.13×. Because F =32 frames are
Where the time goes. Table 7 times the full pipeline end
                                                                                       drawn from a 3.2 s window the effective sampling rate is a
to end, and Table 8 breaks the perception block down by
                                                                                       uniform 10 fps, and the stride ∆=1.5 s is an integer num-
module. Perception, not reasoning, dominates: the four
                                                                                       ber of samples on that grid, so moving to a single global
frozen models account for 72% of dense-stage wall-clock
                                                                                       10 fps grid makes perception shareable across windows ex-
against 25% for text-only Stage-1 scoring, and the reference
                                                                                       actly rather than approximately. Third, a BALL T IMELINE-
implementation runs at ≈7.5× real time. Within perception
                                                                                       only variant can drop SAM 2 entirely and run Grounding
the cost is highly asymmetric—SAM 2 mask propagation
                                                                                       DINO on a few frames for the rim alone, leaving 1.07 s of
alone is 64% of the perception block (46% of the dense
                                                                                       perception per window (−87%) and ≈2.8× real time.
stage) and per-frame Grounding DINO a further 26%, while
                                                                                          Two properties of this curve are worth noting. The ex-
the two modules that produce the BALL T IMELINE, WASB
                                                                                       pensive modules are not wasted—they are what supplies the
and Depth Anything V2, together account for only 10%, or
                                                                                       off-ball evidence, and the residual loss of the cheap settings
0.81 s per window.
                                                                                       concentrates on screen—but they are optional for callers
Table 7. End-to-end runtime. One A100, perception fp16, rea-
soners 4-bit unbatched, F =32 frames per 3.2 s window, long                            who need only temporal localization. And once perception
side ≤448 px; model loading and one warm-up window excluded.                           is amortized, the text-only Stage-1 becomes the dominant
Stage-1 is the 14m48s to score all 319 dense test windows. ∗ per                       cost (47% in setting C, 81% in C + D), i.e. the remaining
video-minute at ∆=1.5 s (40 windows). Shares are of the dense                          budget sits on the side we have already made pixel-free. We
total, which excludes Stage 2.                                                         report only detection AP here: the reduced settings change
                                                                                       the compiled code, and while we re-ran the Stage-1 detec-
     Stage                            per window     per video-min∗     share          tor on them, we neither re-fit nor re-evaluated the Stage-2
     Frame decoding                       0.33 s          13 s           3%            classifiers, so classification under these settings is not mea-
     Perception (4 models)                8.10 s         323 s          72%            sured.
     Court-code compilation Φ             <1 ms           ≈0              –            Table 9. Reduced-cost perception settings. Times per window and
     Stage-1 scoring (5 candidates)       2.78 s         111 s          25%            per video-minute at ∆=1.5 s; RT is the real-time factor. † Caching
     Stage-2 VLM (per gated clip)         2.60 s       gate-dep.          –
                                                                                       is output-identical for the three stateless modules; SAM 2 is
     Dense stages total                   11.2 s        ∼447 s          100%           stateful, so streaming it across window boundaries would change
Table 8. Per-module perception cost, same setting as Table 7. The                      (and plausibly improve) track continuity, and this row is not re-
middle shares are of the 8.10 s perception block; the last column                      measured. ‡ Taken from the BALL T IMELINE-only row of Table 6,
is of the 11.2 s dense-stage total. The two modules that supply the                    an inference-time input ablation on codes compiled with full per-
BALL T IMELINE are the two cheapest.                                                   ception; a re-compiled variant may differ.

 Module                    Supplies        s/win   ms/frame   % perc.    % dense            Setting                          Percep.   Dense    per vid-min    AP@δ5

 SAM 2 (hiera-tiny)        player IDs      5.18      162       64%         46%          A   reference (per-frame GDINO)      8.10 s    11.2 s   447 s (7.5×)    84.2
 Grounding DINO (tiny)     players, rim    2.11       66       26%         19%          B    + GDINO keyframe stride 8       6.25 s    9.4 s    374 s (6.2×)    79.3
 Depth Anything V2 (S)     depth           0.49       15        6%          4%          C    + global 10 fps grid (cached)   2.93 s    5.9 s    235 s (3.9×)   79.3†
 WASB (HRNet)              ball track      0.32      10         4%          3%          D   BALL T IMELINE only              1.07 s     4.2 s   167 s (2.8×)   76.9‡
                                                                                             C + D combined                  0.50 s    3.4 s    138 s (2.3×)   76.9‡
 Perception total                          8.10      253      100%         72%



What the perception budget buys, and what is remov-
able. Read against Table 6, the breakdown defines a cost–
accuracy curve rather than a single operating point: the ex-
pensive 90% of perception (SAM 2 and Grounding DINO)
mainly feeds the player-dependent sections P LAYERS, P OS -
SESSION and D EFENSE, and keeping only the BALL T IME -
LINE costs 7.3 Average-mAP@δ=5. Table 9 prices three
reduced settings.
   First, Grounding DINO does not have to run per frame.
The rim is already reduced to a per-window median and
player identity is carried by SAM 2 promptable tracking, so
the detector only has to seed and periodically re-seed the


                                                                                   5
