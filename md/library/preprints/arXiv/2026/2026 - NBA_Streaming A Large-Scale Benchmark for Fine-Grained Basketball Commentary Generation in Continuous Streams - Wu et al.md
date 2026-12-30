<!-- source: library/preprints/arXiv/2026/2026 - NBA_Streaming A Large-Scale Benchmark for Fine-Grained Basketball Commentary Generation in Continuous Streams - Wu et al.pdf -->
<!-- item: https://arxiv.org/abs/2608.09200 -->
<!-- authors: Lifang Wu; Yuyang Wu; Yangdong Gao; Fengyu Liu; Ya Jing; Liang Wang -->
<!-- machine conversion from the stored PDF via pdftotext, 2026-12-30; equations, tables and figures are NOT preserved - consult the PDF for those -->

# NBA_Streaming: A Large-Scale Benchmark for Fine-Grained Basketball Commentary Generation in Continuous Streams

                                                                                                                                                                                     1




                                           NBA Streaming: A Large-Scale Benchmark for
                                         Fine-Grained Basketball Commentary Generation in
                                                        Continuous Streams
                                                          Lifang Wu, Senior Member, IEEE, Yuyang Wu, Yangdong Gao, Fengyu Liu, Ya Jing∗ ,
                                                                                   and Liang Wang, Fellow, IEEE



                                           This work has been submitted to the IEEE for possible publication.        generic scenes to structured sports videos, supporting ap-
arXiv:2608.09200v3 [cs.CV] 21 Sep 2026




                                         Copyright may be transferred without notice, after which this version may   plications such as automatic commentary generation [5]–
                                                                 no longer be accessible.
                                                                                                                     [8]. Compared with generic captioning, sports commentary
                                            Abstract—Live basketball commentary generation requires de-              requires a deeper understanding of domain-specific semantics,
                                         termining when an event is sufficiently observable and describing           including player identities, fine-grained actions, outcomes,
                                         it before subsequent events unfold. However, existing methods
                                         are primarily designed for pre-segmented clips or complete
                                                                                                                     and surrounding game context. Automatically generating such
                                         videos, making them unsuitable for continuous streams. Existing             commentary is valuable for intelligent broadcasting, accessible
                                         datasets also provide limited supervision for player identities,            sports viewing, and large-scale game analysis.
                                         fine-grained actions, event attributes, and coherent event chains,             Despite recent progress, existing methods remain limited
                                         restricting the factual richness of generated commentary. To                in realistic streaming basketball scenarios. First, most ap-
                                         address these limitations, we introduce NBA Streaming, a large-
                                         scale benchmark for online fine-grained basketball commentary
                                                                                                                     proaches [9], [10] are designed for offline settings, where the
                                         generation. It contains 307.5 hours of basketball broadcasts and            full video is available for analysis, making them unsuitable
                                         approximately 35K temporally aligned events, with annotations               for real-time applications that require online response. Sec-
                                         of event boundaries, player identities, fine-grained actions, event         ond, existing datasets [5], [11], [12] mainly focus on clip-
                                         chains, and natural-language commentary. By moving from                     level video understanding or captioning tasks. They do not
                                         isolated clips to continuous streams, NBA Streaming enables
                                         unified evaluation of event localization, response reliability,
                                                                                                                     simultaneously provide continuous game streams and event-
                                         factual grounding, and commentary quality under causal con-                 level temporal boundaries. Beyond these limitations, current
                                         straints. We further propose a causal two-stage framework that              methods also suffer from insufficient semantic granularity.
                                         combines completion-first localization with ball-centric semantic           Existing basketball video descriptions [9], [12], [13] are
                                         grounding, enabling the system to identify complete events                  typically limited to coarse event categories and lack fine-
                                         from observed streams and organize scene, event, identity, and
                                         action cues for commentary generation. Extensive experiments
                                                                                                                     grained semantic elements such as detailed actions, player
                                         reveal the difficulty of NBA Streaming, where existing baselines            identities, and event chains. As a result, they cannot meet the
                                         struggle with online timing, factual grounding, and fine-grained            requirements of professional basketball commentary, which
                                         description. Our framework consistently improves over strong                requires not only identifying what happens but also generating
                                         alternatives, while the remaining gap highlights NBA Streaming              commentary with coherent logical relations.
                                         as a valuable benchmark for streaming sports video under-
                                         standing and generation. The dataset is publicly available at
                                                                                                                        To address this gap, we introduce NBA Streaming, a large-
                                         https://github.com/wyy-081/NBA Streaming.                                   scale benchmark for fine-grained streaming basketball com-
                                                                                                                     mentary generation. As illustrated in Fig. 1, the task con-
                                            Index Terms—Basketball commentary generation, online
                                                                                                                     tinuously processes an incoming game video and addresses
                                         temporal localization, streaming video understanding, video-
                                         language modeling                                                           two questions: when to comment and what to comment. The
                                                                                                                     benchmark provides full-game video streams, event bound-
                                                                                                                     aries, player identities, action details, and contextual event
                                                                  I. I NTRODUCTION                                   relations, enabling evaluation of event localization, response
                                                                                                                     timeliness, and commentary quality under causal constraints.
                                            Video captioning has advanced rapidly with recent progress                  Based on this benchmark, we propose a causal two-stage
                                         in video understanding and vision-language modeling [1]–                    framework to address two challenges: online event localization
                                         [4]. This progress has extended video-language research from                and commentary generation with rich event details. Stage I
                                                                                                                     adopts completion-first localization: it first determines whether
                                           ∗ Corresponding author: Ya Jing.                                          an event has just ended and then selects the most complete
                                           Lifang Wu, Yuyang Wu, Yangdong Gao, and Ya Jing are with the School       event segment from the observed history. Since ball motion
                                         of Information Science and Technology, Beijing University of Technology,
                                         Beijing 100124, China (e-mail: lfwu@bjut.edu.cn; yuyang wu2003@163.co       naturally connects event types, involved players, and fine-
                                         m; gyd2389@163.com; jingya004@126.com).                                     grained actions in basketball, Stage II performs ball-centric
                                           Fengyu Liu is with Fudan University, Shanghai, China (e-mail: liufengyu   semantic grounding to organize these cues and generate more
                                         bj@163.com).
                                           Liang Wang is with the Institute of Automation, Chinese Academy of        accurate commentary.
                                         Sciences, Beijing 100864, China (e-mail: wangliang@nlpr.ia.ac.cn).             The main contributions of this paper are summarized as

                                                                                                                                                                            2




        Traditional Basketball Commentary vs Streaming Basketball Commentary
           Traditional Basketball Commentary                                    Streaming Basketball Commentary (NBA_Streaming)
                                                                                                         Continuous Quarter Video
                  Pre-segmented Clips



                                                                                                                  Jamal Murray makes
                                                                                                                                            Time
                                                                      Christian Braun steals                                                       Streaming Inference
                                                                                                                   a layup two-pointer,
                                                                             the ball                                                                  (Real-time)
                                                                                                                assisted by Nikola Jokić.
                                                                       from Julius Randle                         J. McDaniels commits
     Traditional Basketball Commentary dataset                            on a lost ball.                                                                 Continuously
                                                                                                                a shooting personal foul.                receiving video
   MSR-VTT: A group of players are playing basketball
                                                                                                                                                             stream
    NBA-identity: B. Adebayo misses a 2pt jump shot                               Rich Semantic Annotations
          NSVA: Miss B. Adebayo jump shot                                          Event Chain         Identity-Aware
                                                               Rich Event                                                Fine-grained
                   Key Limitations                               Types                                                     Actions                     Silence-or-Comment
                                                                                                                                                         Decision Making
                                                                                                             LeBron
                                                              Foul                                           James      Pull-up Stepback
                                                                        Block    Turnover      Steal

                     Coarse-grained
                                                                                                              James                                         Trigger
       Offline                           Shorthand                                                            Harden                                      Commentary
                      descriptions                            Steal      Shot      Miss     Rebound                     Assist Turnaround
                                        descriptions


                                                             Two Core Questions
                 When to comment?                                                                                  What to comment?

Fig. 1. Comparison between traditional clip-based basketball captioning and streaming basketball commentary. Unlike pre-segmented offline settings,
NBA Streaming operates on continuous quarter-long videos with rich event, identity, and fine-grained action annotations, requiring the model to jointly
determine when to comment and what to comment in real time.


follows:                                                                               In basketball, EAC [10], LLM-IAVC [9], and BaskID-
   • We formulate the task of Fine-Grained Basketball Com-                          Cap [18] leverage external knowledge or separately annotated
     mentary Generation in Continuous Streams and introduce                         player regions to generate identity-aware descriptions. How-
     NBA Streaming. This benchmark enables evaluation of                            ever, these designs incur substantial annotation costs.
     two core model capabilities: online event localization and                        Existing basketball commentary benchmarks, including VC-
     basketball commentary generation with rich event details.                      NBA-2022 [14], BH-Commentary [12], NBA-Identity [9], and
   • Our causal two-stage framework introduces two inno-                            NSVA [13], are also primarily clip-based. In contrast, our work
     vations: Stage I uses event-completeness supervision to                        directly processes continuous game streams and jointly mod-
     accurately localize complete event segments. Stage II uses                     els event localization, player identities, fine-grained actions,
     ball-centric semantic grounding to progressively model                         and natural-language commentary generation, while learning
     event classification, player identities, and fine-grained ac-                  player identities under weak supervision without requiring
     tions. Notably, player identity recognition is learned in a                    annotated player regions.
     weakly supervised manner without introducing additional
     identity annotations or external knowledge.
   • Experiments show clear gains in temporal localization
                                                                                    B. Online Temporal Action Localization
     and commentary quality, while NBA Streaming provides
     a challenging testbed for Fine-Grained Basketball Com-                            Online temporal action localization detects action instances
     mentary Generation in Continuous Streams.                                      from streaming videos without accessing future, a causal
                                                                                    setting also considered in online action segmentation [19].
                        II. R ELATED W ORK                                          FineAction [20] highlights the challenges of localizing fine-
                                                                                    grained and densely occurring actions with ambiguous tem-
A. Sports Video Captioning                                                          poral boundaries. Existing methods, including MATR [21],
   Sports video captioning [3], [14] aims to generate domain-                       HAT [22], and OnPoint [23], satisfy the causal observation
specific textual descriptions for sports videos. Compared with                      constraint, but often involve boundary regression and online
generic video captioning, it requires models to capture not                         suppression or merging. Consequently, the prediction submis-
only visual content, but also action processes, event outcomes,                     sion time may not align with the actual event completion time.
and structured sports semantics. Related studies have explored                         In contrast, our method immediately commits an event
hierarchical and concept-aware video captioning [15], [16], as                      upon the first valid end trigger, without delayed merging or
well as long-term athlete association in sports videos [17].                        subsequent boundary revision.

                                                                                                                                                                                  3



      Raw Data Sources             Time Alignment                  Annotate Boundaries                           commentary, we use Llama3-8B [32] to expand the PBP
         Play-by-Play                 Via OCR                      Provide Commentary
        Clock   Event                                                 Time         Event
                                                                                                                 descriptions into natural commentary according to templates
       11:45 A. Simons steal
                 D. White
                                                                      1m23s A. Simons steal
                                                                                   D. White
                                                                                                                 designed for different event types.
       11:38                                                          1m29s
              running dunk                                                       running dunk
       11:02     T. Maxey
                                                                      2m13s        T. Maxey
                                                                                                                    To quantify annotation quality, we randomly sample 20
                running 3pt                                                       running 3pt
                …                                                                 …                              games and evaluate three aspects: whether the PBP timestamp
        Broadcast Video                                          Determine the
                                                                  event type                                     is included within the annotated interval, whether the expanded
                                                                 Made/Missed/Steal/Block
                                                            A. Simons steal
                                                                            …
                                                                                                                 commentary is semantically consistent with the original PBP
                                       Clock: 11:02
                                    Real time: 1min23s      Set Window Duration       Merge Events with Causal   description and whether the annotated boundaries cover the
                                     A. Simons steal            by Event Type              Relationships
                                                                         1m23s-1m27s                             complete event process. The pass rates for timestamp inclu-
     Manual Checking
                                                                       Template-Guided
                                                                                                                 sion, commentary consistency, and complete-event coverage
       The facts in the caption match the event record                    Writing A. Simons steals
  The complete event is fully covered by the video window
                                                                                                                 are 97%, 99%, and 96%, respectively.
                                                            A. Simons steal             the ball
          The PBP timestamp falls in the window
                                                                                  from Julius Randle
                  Start            End
                                                                                     on a bad pass.

                                                                                                                 B. Dataset Statistics
Fig. 2. Construction pipeline of NBA Streaming. The pipeline integrates play-
by-play records and broadcast videos, aligns event timestamps with video time                                       NBA Streaming contains 152 full-game replays totaling
via OCR, annotates event boundaries and commentary, and merges causally                                          approximately 307.5 hours, with 35K events and 50.4K com-
related adjacent events into coherent event chains. Manual checking is then                                      mentary sentences. To support systematic training and evalua-
performed to ensure temporal coverage and semantic consistency.
                                                                                                                 tion, we perform a game-level partition, using 121 games for
                                                                                                                 training, 15 for validation, and 16 for testing.
C. Streaming Video Understanding                                                                                    As shown in Fig. 3, the dataset covers 11 major ac-
                                                                                                                 tion families, including layups, jump shots, three-point
   Existing streaming video understanding methods, includ-
                                                                                                                 shots, dunks, hook shots, rebounds, steals, fouls, blocks,
ing Live Video Captioning [24], Streaming Dense Video
                                                                                                                 turnovers/violations, and jump balls. These major families are
Captioning [25], LiveCC [26], OVBench [27], VideoLLM-
                                                                                                                 further divided into a total of 71 fine-grained action categories,
Online [28], long-term memory approaches [29], [30], and
                                                                                                                 providing detailed supervision for semantic understanding and
StreamMind [31] aim to perform online perception, memory
                                                                                                                 commentary generation.
updating, and real-time response over continuously arriving
                                                                                                                    At the event level, NBA Streaming further defines 15
video streams without accessing future frames.
                                                                                                                 event types: 2pt made, 2pt missed, 2pt missed rebound, 3pt
   However, these works mainly focus on open-domain video
                                                                                                                 made, 3pt missed, 3pt missed rebound, putback chain, steal,
understanding, online dialogue, and real-time response. Fine-
                                                                                                                 turnover, rebound, foul, shot foul chain, block chain, jump
Grained Basketball Commentary Generation in Continuous
                                                                                                                 ball, and violation. These labels characterize the overall se-
Streams introduces additional challenges: it requires not only
                                                                                                                 mantic category of each event.
timely event triggering and accurate temporal localization,
but also domain-specific commentary grounded in fine-grained                                                        The identity annotations cover all 30 NBA teams and
basketball semantics.                                                                                            contain 539 distinct player identities, providing comprehensive
                                                                                                                 identity supervision for player-aware event understanding and
                                                                                                                 commentary generation.
                                       III. DATASET                                                                 As shown in Table I, NBA Streaming surpasses existing
A. Data Construction                                                                                             basketball datasets in both the number of events and total
   Play-by-play (PBP) records are chronological logs that                                                        video duration. It also provides 50.4K commentary sentences
describe game events and their corresponding game-clock                                                          with an average length of 13.2 words, reflecting richer natural-
timestamps. NBA Streaming is constructed from official NBA                                                       language descriptions.
PBP records and full broadcast videos of 152 games from the                                                         We also introduce a taxonomy of semantic granularity to
2025–26 NBA season. Since PBP records use the game clock                                                         systematically compare the semantic levels of captions across
while broadcast videos follow an independent timeline, we                                                        different datasets. Specifically, captions are evaluated along
apply OCR to recognize the on-screen game clock and match                                                        five dimensions, each assigned a binary score of 0 or 1:
it with the official timestamps. NBA Streaming preserves con-                                                      • Specific basketball action: whether the caption explicitly
tinuous full-game videos, supporting online event perception                                                         describes a basketball action or event type, rather than
and commentary generation.                                                                                           providing only a generic scene-level description;
   As shown in Fig. 2, three annotators with basketball ex-                                                        • Player name: whether the caption explicitly includes
pertise reviewed representative games and jointly established                                                        specific player names rather than using generic references
event-type-specific boundary rules. For each discrete PBP                                                            such as “a player”;
timestamp, they set the start and end boundaries according                                                         • Complex event details: whether the caption captures
to the event type, thereby expanding the timestamp into a                                                            detailed event types, such as turnovers, violations, fouls,
complete event window. We further merge the boundaries of                                                            and their underlying causes;
related events.                                                                                                    • Complete event chain: whether the caption describes
   Since the original PBP descriptions consist of brief ab-                                                          multiple temporally related events, forming a coherent
breviations and cannot be used directly as natural-language                                                          event sequence, such as shot → miss → rebound;

                                                                                                                                                                           4




                                                                                 Layup                                         Dunk                    Jump Ball
                                                                    •    Layup                                    •     Dunk                      •    Jump Ball
                                                                    •    Cutting Layup                            •     Tip Dunk
                                          Jump                      •    Putback Layup                            •     Putback Dunk
           Rebound                         Ball                     •    Driving/Running Layup                    •     Cutting Dunk
                                                                    •    Running Alley-Oop Layup                  •     Driving Dunk                         Block
                                                                    •    Driving/Running Reverse Layup            •     Running Dunk
                                                                    •    Driving/Running Finger Roll Layup        •     Running Alley-Oop Dunk     •   Block
                                                    Hook
         Jump
         Shot                                                              Turnover & Violation                             3-Point Shot                     Foul
                            NBA                                     •    Palming Turnover                         •     Pullup 3pt                •    Personal Foul
                         Streaming                                  •    Traveling Turnover                       •     Step Back 3pt             •    Shooting Foul
                                                      3-Point       •    Kicked Ball Violation                    •     Running 3pt               •    Technical Foul
        Steal                                          Shot         •    Step Out-Of-Bounds Turnover              •     Turnaround 3pt
                                                                    •    Lost Ball Out-Of-Bounds Turnover         •     Jump Shot 3pt
                                                                    •    Bad Pass Out-Of-Bounds Turnover          •     Running Pullup 3pt
          Dunk                                                                                                                                              Steal
                                                                                                                                                   •   Bad Pass
                      Turnover                    Block                          Jump Shot                                     Hook                •   Lost Ball
                                   Foul
                         &
                      Violation                                     •    Jump Shot                               •     Hook
                                                                    •    Fadeaway Shot                           •     Driving Hook
                                                                    •    Bank Jump Shot                          •     Turnaround Hook                      Rebound
                                                                    •    Floating Jump Shot                      •     Driving Bank Hook
                                                                    •    Driving Floating Jump Shot              •     Turnaround Bank Hook       •    Offensive Rebound
                                                                    •    Driving Floating Bank Jump Shot                                          •    Defensive Rebound



Fig. 3. Fine-grained action taxonomy of NBA Streaming. The taxonomy organizes basketball actions into 11 major action families and further divides them
into 71 fine-grained action categories, covering diverse shooting, rebounding, defensive, foul, turnover, and other basketball actions.

                                                                TABLE I
                                  C OMPARISON OF NBA S TREAMING WITH EXISTING VIDEO - LANGUAGE DATASETS .

   Dataset                        #Events         #Sent.        Dur. (h)         Avg. Words          Streaming              Identity         Semantic Granularity
   MSR-VTT [11]                    10.0k          200.0k         41.2               9.2                      ×                  ×                       1
   FSN [5]                          2.0k            6.5k           –                 –                       ×                  ×                       2
   NSVA [13]                       32.0k           44.6k         84.8               6.5                      ×                  ✓                       4
   BH-Commentary [12]               4.3k            4.3k         10.1                –                       ×                  ×                       3
   VC-NBA-2022 [14]                 3.9k            3.9k           –                 –                       ×                  ✓                       3
   NBA-Identity [9]                 9.7k            9.7k          8.9                –                       ×                  ✓                       3
   NBA Streaming                   35.0k          50.4k          307.5              13.2                     ✓                  ✓                       5


  •   Fluent natural language: whether the caption is ex-                          where Ge is the event-ending detector, Ge (X≤t ) is the pre-
      pressed as a fluent natural-language sentence, rather than                   dicted ending probability, τ is the trigger threshold, and I[·]
      as shorthand descriptions.                                                   is the indicator function. Here, yt = 0 denotes silence and
                                                                                   yt = 1 denotes an event trigger.
                                                                                      At the first trigger, the current step is fixed as the event
C. Ethics Statement
                                                                                   end, the start is recovered from the observed history, and
   The NBA Streaming dataset is released under the Creative                        commentary is generated from the resulting event:
Commons Attribution-NonCommercial 4.0 International Li-
cense (CC BY-NC 4.0), restricting its use to academic and                                                                    t̂e = t,
research purposes while permitting free use, modification, and
                                                                                                                      t̂s = Gs (X≤t , t̂e ),                            (2)
distribution with proper attribution and strictly prohibiting any                                                                        
commercial use.                                                                                                  ĉ = H Xt̂s :t̂e , P(ê) ,

                                                                                   where t̂e and t̂s are the predicted event end and start, re-
                             IV. M ETHOD
                                                                                   spectively. Gs is the completeness-aware causal start localizer,
A. Task Definition                                                                 which selects the most complete event interval from end-
   At decision step t, the model observes only the video prefix                    anchored historical candidates. The resulting event is denoted
X≤t = {x1 , . . . , xt }, where xi is the i-th frame and future                    by ê = (t̂s , t̂e ), and Xt̂s :t̂e is its corresponding video segment.
frames are unavailable. The commentary decision is                                 P(ê) denotes the visual and semantic prompts extracted from
                                                                                   the event, H is the commentary generator, and ĉ is the
                       yt = I [Ge (X≤t ) > τ ] ,                           (1)     generated commentary.

                                                                                                                                    5



B. Architecture Design                                               fuse these three visual features according to the current ball
                                                                     motion, producing a frame-level event visual representation.
   Fig. 4 shows our causal two-stage framework for complete-
                                                                        The ball-motion sequence and event-visual sequence are
event localization and ball-centric semantic grounding.
                                                                     then encoded by separate temporal Transformers. Cross-
   1) Stage I: Completeness-Aware Causal Event Localiza-
                                                                     temporal attention establishes the correspondence between ball
tion: Rather than predicting the start and end boundaries
                                                                     motion and visual changes. Finally, a learnable event query
independently, Stage I identifies a complete event interval from
                                                                     aggregates the fused sequence into an event representation.
the observed stream. This preserves the complete event chain.
                                                                     The predicted event category and event representation serve
The spatial tokens from the visual encoder are aggregated
                                                                     as the textual and visual event prompts, respectively, and also
through learnable spatial attention and projected into frame-
                                                                     guide M2 and M3.
level features. A temporal Transformer encodes the current
                                                                           c) M2: Event-Guided Player Identity Recognition Mod-
observation window, using a learnable end query to determine
                                                                     ule: M2 uses the event type predicted by M1 to determine the
whether the event has ended. When the end probability first
                                                                     player role to be recognized and the temporal interval relevant
exceeds the threshold, the model immediately fixes the current
                                                                     to that role. For example, shooter identification focuses on
timestamp as the event endpoint. The historical memory and
                                                                     observations before the ball begins to rise. At each selected
current observation are then encoded by a context Trans-
                                                                     timestamp, M2 reuses the largest-scale feature from M1,
former, and multiple candidates of different durations ending
                                                                     which covers the potential ball handler, without invoking an
at this timestamp are constructed. Each candidate integrates
                                                                     additional player detector or tracker.
its internal interval content, boundary context, and duration
                                                                        At selected timestamps, M2 extracts the player appearance
representation. The completeness head evaluates the event
                                                                     from the large-scale region to identify the player. Meanwhile,
completeness of each candidate. During inference, the can-
                                                                     ball motion and the spatial relationship between the ball and
didate interval with the highest completeness score is selected
                                                                     this region are used to determine which timestamps are most
as the event interval.
                                                                     relevant to the target role. A temporal Transformer encodes
   2) Stage II: Conditional Semantic Pyramid: Since event
                                                                     these observations into a candidate sequence. The model then
types, player identities, and fine-grained actions directly affect
                                                                     learns a query for each player role to assign attention weights
the quality of basketball commentary, we design four com-
                                                                     across the candidate timestamps. The player appearance fea-
plementary modules to model these semantics. M0 provides
                                                                     tures are aggregated according to these weights, producing the
global scene context. M1 focuses on ball motion to recognize
                                                                     identity representation of the target role.
event types and event chains, serving as the semantic founda-
                                                                        Since the commentary provides player names and their roles
tion for M2 player identity recognition and M3 fine-grained
                                                                     but does not specify the corresponding video timestamps,
action recognition.
                                                                     the role-related observation sequence is treated as a weakly
      a) M0: Global Scene Context Module: A one-layer spa-           supervised set from which the target identity must be inferred.
tial Transformer first models relationships among the spatial        Finally, the predicted role and player name form the textual
tokens extracted by the visual encoder. Four learnable frame         identity prompt, while the aggregated identity representation
queries then cross-attend to the encoded spatial tokens, pro-        is projected into a continuous identity prompt.
ducing four compact representations for each frame. These
                                                                           d) M3: Event-Guided Fine-Grained Action Recognition:
representations are concatenated over time and processed by
                                                                     M3 uses the event type predicted by M1 to determine the
a three-layer temporal Transformer to capture event evolution.
                                                                     fine-grained action category and its relevant temporal phase.
Finally, 32 learnable scene queries retrieve global information
                                                                     It directly reuses the ball-motion features and the three ball-
from the temporal sequence through two query layers, each
                                                                     centered visual features extracted by M1, including local
containing query self-attention and cross-attention. The result-
                                                                     ball appearance, surrounding interaction context, and a large-
ing scene tokens are projected into the MLLM’s language-
                                                                     scale region covering the ball handler. M3 further models the
embedding space.
                                                                     player’s visual changes within the large-scale region and its
      b) M1: Ball Motion-Conditioned Event Perception Mod-           spatial relationship with the ball using a temporal Transformer.
ule: M1 recognizes event semantics from ball motion and              Each action category is associated with a learnable action
nearby visual features. At frame t, the frozen WASB detec-           query, which attends to the corresponding key phase and
tor [33] provides the ball position pt and confidence ct . We        aggregates its features into an action representation. Finally,
derive the validity indicator gt and construct                       the recognized category and aggregated representation are
                                                                     respectively used as the textual and visual action prompts for
              mt = [pt , vt , ∥vt ∥, at , ∥at ∥, ct , gt ],   (3)    the MLLM.

   where vt and at are the ball velocity and acceleration. Cen-
tered on the ball position, the model extracts visual information    C. Optimization Objectives
at three progressively larger scales: a local feature describing        Stage I uses Focal Loss [34] for event-ending detection and
the ball itself, a contextual feature capturing its interaction      binary cross-entropy for candidate completeness, with tempo-
with the surroundings, and a large-scale feature covering the        ral IoU serving as the completeness target for each candidate.
potential ball handler. Motion-Conditioned Spatial Attention         M1 uses weighted cross-entropy for the 15 event categories
uses the ball-motion representation as the query to dynamically      and five auxiliary event attributes: shot or non-shot, two or

                                                                                                                                                                                  6




 Stage 1                        Time                  Stage 2       Event-Guided Player Identity                        Event-Guided Fine-Grained
                                                                       Recognition Module                               Action Recognition Module
                                                                                                                                       Ball-Box Relationship
                                                                               Temporal
                                                                                                                      Temporal
                                                                              Transformer
                                                                                                                     Transformer
                           Visual Encoder                                                                                                                       Identity
                                                                    Event             Role Query                Action                         Event
                                                                 Classification                                 Query                       Classification
                         Spatial Transformer
           History                 Current                                                                 MCSA

                                                                           Visual                                               Visual
                                                                          Encoder                                              Temporal           Event
                  Learnable       Temporal                                                                                                     Classification    Fine-
                  End Query      Transformer                                                                               Cross Temporal                       Grained    MLLM
                                                                                          Visual                              Attention                         Action
                                                                                         Features                                                 Event
                                                                  Ball                Ball Motion                               Motion        Representation
                                        event ended             Detection              Features                                Temporal
              Context Transformer
                                                                                              Ball Motion-Conditioned Event Perception Module

                                                                Global Scene Context Module                                                                      Event
                                                                     Spatial                                           Temporal
              Candidate Event Sequence (2-20s)
                                                                  Transformer                                         Transformer                     Global




                                                                                                        …
                                                                                                                                                      Scene
                                                                  4 Spatial Queries                                 32 Scene Queries                 Prompts

                     Event Window with the Highest                                                  Spatial Token
                          Completeness Score


Fig. 4. Overview of the proposed causal two-stage framework for streaming basketball commentary generation. Stage I performs completion-first localization
to identify complete events from the observed video stream. Stage II performs ball-centric semantic grounding to progressively organize scene, event, player
identity, and fine-grained action cues for accurate commentary generation.



three-point attempt, made or missed result, post-shot state, and                     MatchTime [8], originally designed for soccer commentary
non-shot event type. M2 combines a weak set-level identity                        generation, and IAVC [9], a basketball commentary method
loss over all ball-anchored observations, a second identity                       with explicit player-identity awareness, are further adapted as
classification loss to the identity representation selected by                    sports commentary baselines using MATR-localized segments.
the corresponding role query, and a supervised contrastive                        These baselines are evaluated in terms of response timing,
loss [35] that pulls together appearance representations of the                   boundary localization, semantic recognition, and overall com-
same player while separating those of different players. M3                       mentary quality.
combines standard and class-balanced cross-entropy [36] for                          2) Implementation Details: We employ a frozen CLIP [38]
both shot attributes and fine-grained action categories.                          encoder to extract visual features. In Stage I, the current
                                                                                  observation window and historical memory contain 60 and
                             V. E XPERIMENTS                                      72 frames, respectively, providing 22 seconds of context. The
                                                                                  event-ending threshold is set to 0.5. We construct 37 end-
A. Experimental Settings                                                          anchored candidates with durations from 2 to 20 seconds at
   1) Dataset and Baselines: All experiments are conducted                        0.5-second intervals. Stage I is trained for 50 epochs using
on NBA Streaming using the same data split, 6-FPS input, and                      AdamW [39], with a global batch size of 576 and an initial
three NVIDIA A100 GPUs. We adapt and retrain all baselines                        learning rate of 1 × 10−4 . In Stage II, each localized event
on our dataset, except for the standalone frozen Qwen3-VL-                        retains at most 128 frames. M1, M2, and M3 are trained for
8B-Instruct model [37]. StreamMind [31] and VideoLLM-                             15, 30, and 20 epochs with batch sizes of 512, 768, and 512,
Online [28] are adopted as streaming video language baselines.                    respectively. All modules are optimized using AdamW [39].
MATR [21], HAT [22], and OnPoint [23] are adopted as Stage-                       During final commentary training, CLIP [38], Qwen3-VL-8B-
I online localization baselines. For Stage II, Qwen3-VL-8B-                       Instruct [37], and the pretrained M1–M3 modules are frozen,
Instruct [37] is used as the commentary generator. In these                       while M0 and visual projectors are optimized. The model is
two-stage settings, we train a dedicated visual projector and                     trained for up to 12 epochs with a batch size of 4 per GPU.
soft prompts, and convert the event type predicted in Stage I
into a textual prompt.
   We also separately evaluate the native capability of frozen                    B. Evaluation Metrics
Qwen3-VL-8B-Instruct [37] using only a manually designed                             We evaluate the model in terms of temporal localization,
instruction prompt. In this zero-shot setting, the model directly                 commentary generation, and runtime efficiency. For Stage II,
relies on its original visual encoder and pretrained multimodal                   we evaluate only events whose start and end boundary errors
reasoning and generation capabilities, without any additional                     are both within 2 seconds, with further comparisons on the
training or task-specific adaptation on NBA Streaming.                            common event subset.

                                                                                                                                     7



   1) Temporal Localization Ability: We report Start ∆t and            1) Comparison on Commonly Matched Events: To elimi-
End ∆t, which measure the mean absolute errors between the          nate the influence of different event matching sets and enable
predicted and ground-truth start and end boundaries, respec-        a fair comparison of commentary generation quality, we fur-
tively. For matching, a predicted event is considered correctly     ther evaluate all methods on the subset of events commonly
matched to a ground-truth event only when both its start and        matched by all methods. Table III compares all methods on this
end boundaries fall within ±2 s of the corresponding ground-        identical event set. Our method achieves the best performance
truth boundaries, and all such matches are established in a         across all metrics, outperforming the best-performing baseline
one-to-one manner. Event Response corresponds to recall [40],       on each metric by 293.718 CIDEr points, 31.315 BLEU-4
measuring the proportion of annotated events that receive a         points, and 29.923, 31.884, and 30.272 percentage points in
correct response, whereas Correct Response corresponds to           Identity, Event Type, and Action Accuracy, respectively.
precision [40], measuring the proportion of system responses           2) Qualitative Results: Fig. 5 presents four representative
correctly matched to annotated events.                              commentary examples. In the first three cases, our method
   2) Commentary Generation Quality: Linguistic quality is          closely matches the ground truth, correctly recognizing the
evaluated using CIDEr [41] and BLEU-4 [42], with both               event classification, player identities, and fine-grained actions,
scores multiplied by 100. Factual correctness is measured by        while the baselines produce clear errors in event classification
Identity Accuracy, Event Type Accuracy, and Fine-grained            or player identity. The fourth example further illustrates a
Action Accuracy, which evaluate player names, 15 event types,       more challenging case of a complex event chain. Although
and individual action terms in the commentary, respectively.        our method successfully captures the overall structure of the
   3) Runtime Efficiency: To evaluate real-time efficiency, we      putback chain, including the missed shot, offensive rebound,
measure throughput on the full test set under a unified three-      and subsequent putback layup, it still makes errors in the
GPU protocol. Each GPU processes one independent video              identities of the involved players. This indicates that, despite
stream, and no stream is split across GPUs. For each method,        strong performance on individual events, complex event chains
the measured pipeline covers raw-video decoding, its native         such as putback chain remain challenging because they re-
feature extraction, online event localization, and commentary       quire temporally consistent association of multiple actions and
generation. Aggregate throughput is computed as the total           player roles across successive event stages.
number of frames processed by all three GPUs divided by the            3) Human and LLM Evaluation: We randomly sample 100
wall-clock time of the slowest GPU. Since the three streams         events commonly matched by all methods and evaluate the
are each supplied at 6 FPS, their combined input rate is            generated commentaries using GPT-5.6 and two human raters.
18 FPS; therefore, an aggregate throughput above 18 FPS             For human evaluation, method identities are anonymized,
indicates real-time processing of all three streams.                and the outputs are scored independently by each rater. All
                                                                    evaluations follow the same 0–5 rubric: 5 indicates that all core
C. Results on NBA Streaming                                         facts are correct; 4 allows one minor error; 3 indicates that the
   As shown in Table II, our method achieves the lowest             main event is correctly identified, but the commentary contains
boundary errors, with Start ∆t and End ∆t of 2.470 s and            one error that affects understanding; 2 captures only the broad
2.094 s, reducing the corresponding errors of OnPoint by            event with multiple errors; 1 indicates an incorrect main event;
38.2% and 37.7%, respectively. It also obtains the highest          and 0 denotes an irrelevant output. Our method achieves an
Event Response and Correct Response scores of 0.6539 and            average GPT-5.6 score of 3.24, compared with 2.11-2.45 for
0.5910, indicating broader coverage of ground-truth events and      the baselines. The two human raters assign average scores of
fewer incorrect responses. These improvements mainly result         3.14 and 3.25 to our method, while the corresponding base-
from the explicit completeness supervision in Stage I, which        line scores range from 1.94-2.10 and 1.74-2.21, respectively.
enables more accurate event localization. Among matched             Both LLM-based and human evaluations demonstrate that our
events whose start and end boundary errors are both within          method generates higher-quality basketball commentary.
2 s, our method outperforms the best-performing baseline on            4) Ablation Study: Table IV progressively adds M1–M3
each metric by 174.583 CIDEr points, 20.597 BLEU-4 points,          to the Global Scene Context Module (M0), with all variants
23.991 percentage points in Identity Accuracy, and 17.606           evaluated on the same localized events. The Ball Motion-
percentage points in Fine-grained Action Accuracy. It also          Conditioned Event Perception Module (M1) improves Event
improves Event Accuracy by 25.271 percentage points over            Accuracy from 13.458% to 69.896%, Action Accuracy from
the strongest two-stage baseline. These results demonstrate         17.546% to 39.979%, CIDEr from 18.916 to 71.456, and
the effectiveness of ball-centric semantic grounding. Although      BLEU-4 from 11.212 to 26.703. These results demonstrate that
Qwen3-VL [37] achieves seemingly high Event Accuracy, it            ball-centered motion and visual evidence provide substantially
matches only 52 events and its predictions largely collapse         stronger event semantics than global scene features alone.
to 2pt-miss, making the result unrepresentative. Finally, our       Identity Accuracy slightly decreases from 0.462% to 0.146%,
complete model achieves a throughput 230.65 FPS, exceeding          which is reasonable because M1 focuses on event perception
the fastest baseline by 72.14 FPS. This efficiency mainly ben-      without explicit player-identity supervision.
efits from our event-driven two-stage design and feature reuse,        Adding the Event-Guided Player Identity Recognition Mod-
whereas Qwen3-VL directly uses its native visual encoder and        ule (M2) sharply increases Identity Accuracy from 0.146% to
full multimodal inference pipeline, and the other baselines re-     28.647%, while CIDEr and BLEU-4 increase from 71.456 to
tain their respective feature-extraction and inference pipelines.   231.513 and from 26.703 to 38.334, respectively. CIDEr mea-

                                                                                                                                                             8




 0022500100 / Q4
 6:57.0 Ground Truth: T. Jones steals the ball from J. Richardson on a lost ball.
 6:57.3 Ours: T. Jones steals the ball from J. Richardson on a lost ball.
 6:57.6 MATR+Qwen3-VL: J. Embiid misses a driving floating two-pointer. J. McDaniels grabs the defensive rebound after
 J. Embiid's missed driving floating two-pointer.




 0022500112 / Q2
 29:26.3 Ground Truth: D. Avdija misses a driving layup two-pointer. N. Batum grabs the defensive rebound after D.
 Avdija's missed driving layup two-pointer.
 29:26.3 Ours: D. Avdija misses a driving layup two-pointer. N. Batum grabs the defensive rebound after D. Avdija's missed
 driving layup two-pointer.
 29:24.5 HAT+Qwen3-VL: J. Embiid misses a jump shot three-pointer. J. McDaniels grabs the defensive rebound after J.
 Embiid's missed jump shot three-pointer.




 0022500343 / Q4
 13:10.5 Ground Truth: W. Clayton Jr. misses a pullup three-pointer. A. Hukporti grabs the defensive rebound after W.
 Clayton Jr.'s missed jump shot three-pointer.
 13:10.3 Ours: W. Clayton Jr. misses a pullup three-pointer. A. Hukporti grabs the defensive rebound after W. Clayton Jr.'s
 missed jump shot three-pointer.
 13:09.3 HAT+Qwen3-VL: J. Embiid steals the ball from J. McDaniels on a lost ball.




 0022500137 / Q3
 26:28.0 Ground Truth: C. Coward misses a driving floating two-pointer. C. Coward grabs the offensive rebound after
 missing his driving floating two-pointer. C. Coward makes a putback layup two-pointer.
 26:26.3 Ours: K. George misses a driving floating two-pointer. M. Williams grabs the offensive rebound after K. George's
 missed driving floating two-pointer. C. Gillespie makes a putback layup two-pointer.
 26:26.2 MATR+IAVC: O. Ighodaro makes a cutting dunk two-pointer, assisted by D. Schröder.


Fig. 5. Qualitative comparison on four representative basketball events, highlighting event understanding, player identity recognition, and fine-grained action
description under different event complexities.



sures similarity to the reference commentary using TF-IDF-                       correctly grounded identities that improve exact lexical and
weighted n-grams, and is therefore particularly sensitive to                     local phrase matching with the reference commentary.
informative and discriminative content such as player names.                       Finally, the Event-Guided Fine-Grained Action Recognition
In contrast, BLEU-4 measures modified n-gram precision up                        Module (M3) improves Action Accuracy from 40.723% to
to 4-grams with a brevity penalty, and thus benefits from                        47.053%, while CIDEr further increases from 231.513 to

                                                                                                                                                           9



                                                                 TABLE II
C OMPARISON OF ONLINE EVENT LOCALIZATION , COMMENTARY GENERATION , AND EFFICIENCY WITH EXISTING METHODS . C DENOTES CIDE R , WHILE
                     I D ., E VT., AND ACT. DENOTE IDENTITY, EVENT- TYPE , AND ACTION ACCURACIES (%), RESPECTIVELY.

Method                         Start ∆t (s) ↓ End ∆t (s) ↓ Event Response ↑ Correct Response ↑               C↑     B-4 ↑    Id. ↑   Evt. ↑ Act. ↑ FPS ↑

Qwen3-VL [37]                     56.360            56.120              0.0141              0.0236         16.091 4.503 2.532 55.769 3.279 11.73
VideoLLM-Online [28]                 –               5.663              0.5329              0.4443         12.236 7.965 0.110 8.316 15.071 52.39
MATR [21] + Qwen3-VL [37]          5.474             5.057              0.4915              0.3618         42.864 17.651 0.088 46.116 22.397 93.64
HAT [22] + Qwen3-VL [37]          16.682            16.509              0.3650              0.3728         37.257 20.569 0.000 44.585 29.447 95.86
MATR [21] + MatchTime [8]          5.474             5.057              0.4915              0.3618         73.772 19.110 4.542 46.006 25.732 78.96
StreamMind [31]                      –              31.867              0.4549              0.2722         14.902 4.423 0.375 17.586 4.933 158.51
MATR [21] + IAVC [9]               5.474             5.057              0.4915              0.3618         50.981 17.741 2.067 45.590 23.914 75.74
OnPoint [23] + Qwen3-VL [37]       3.998             3.359              0.2613              0.0915         27.287 11.263 0.457 27.254 13.018 83.07
Ours                               2.470             2.094              0.6539              0.5910        248.355 41.166 28.533 71.387 47.053 230.65



                              TABLE III                                          on the generated commentary rather than a degradation of the
C OMPARISON ON THE EVENTS COMMONLY MATCHED BY ALL METHODS .                      underlying event perception. Overall, the substantial gains in
  C DENOTES CIDE R , WHILE I D ., E VT., AND ACT. DENOTE IDENTITY,
     EVENT- TYPE , AND FINE - GRAINED ACTION ACCURACIES (%),                     Identity and Action Accuracy, together with the consistent im-
RESPECTIVELY. H IGHER VALUES INDICATE BETTER PERFORMANCE FOR                     provements in CIDEr and BLEU-4, demonstrate that accurate
                           ALL METRICS .                                         player grounding and fine-grained action understanding are
                                                                                 key to our commentary generation performance.
Method                           C         B-4      Id.      Evt.      Act.

VideoLLM-Online [28]            15.962   11.962     0.000   10.870    22.283                           VI. C ONCLUSIONS
MATR [21] + Qwen3-VL [37]       46.760   15.741     0.830   50.000    18.919
                                                                                    We introduce NBA Streaming, a benchmark for fine-
HAT [22] + Qwen3-VL [37]        50.900   16.490     0.794   50.000    22.581
MATR [21] + MatchTime [8]       73.880   16.896     4.979   50.000    18.378     grained basketball commentary generation in continuous
StreamMind [31]                 15.749    4.591     0.450   21.739     5.612     streams, together with a two-stage framework combin-
MATR [21]+IAVC [9]              40.623   14.372     1.660   49.275    15.676     ing completion-first localization and ball-centric semantic
OnPoint [23] + Qwen3-VL [37]    31.300   11.272     0.459   32.609    15.962     grounding. Extensive experiments reveal the difficulty of
Ours                           367.598   48.211    34.902   81.884    52.853
                                                                                 NBA Streaming, where existing baselines struggle with online
                                                                                 timing, factual grounding, and fine-grained description. Our
                               TABLE IV                                          framework consistently improves over strong alternatives in
    A BLATION RESULTS OF THE SEMANTIC MODULES IN S TAGE II. C                    event localization and commentary generation, demonstrating
   DENOTES CIDE R , WHILE I D ., E VT., AND ACT. DENOTE IDENTITY,
  EVENT- TYPE , AND FINE - GRAINED ACTION ACCURACIES (%). H IGHER
                                                                                 the effectiveness of the proposed design.
     VALUES INDICATE BETTER PERFORMANCE FOR ALL METRICS .                           Overall, NBA Streaming provides a challenging benchmark
                                                                                 for realistic streaming sports video understanding and com-
 Variant                C         B-4        Id.          Evt.        Act.       mentary generation. Despite the improvements achieved by
                                                                                 our framework, challenges remain in modeling complex event
 M0          18.916 11.212 0.462 13.458                              17.546      chains and consistently resolving player identities and fine-
 M0+M1       71.456 26.703 0.146 69.896                              39.979      grained actions across successive event stages. Future work
 M0+M1+M2    231.513 38.334 28.647 72.008                            40.723      will explore more robust multimodal grounding and more
 M0+M1+M2+M3 248.355 41.166 28.533 71.387                            47.053
                                                                                 efficient online generation methods to further advance fine-
                                                                                 grained commentary generation in continuous video streams.

248.355 and BLEU-4 from 38.334 to 41.166. Fine-grained                                                       R EFERENCES
action recognition provides more discriminative action seman-                    [1] A. Yang, A. Nagrani, P. H. Seo, A. Miech, J. Pont-Tuset, I. Laptev,
tics for CIDEr while producing more accurate action words                            J. Sivic, and C. Schmid, “Vid2seq: Large-scale pretraining of a visual
and phrases for BLEU-4. This improvement suggests that                               language model for dense video captioning,” in 2023 IEEE/CVF Con-
                                                                                     ference on Computer Vision and Pattern Recognition (CVPR), 2023, pp.
finer action distinctions directly contribute to more precise and                    10 714–10 726.
informative commentary generation. Beyond these numerical                        [2] M. M. Islam, N. Ho, X. Yang, T. Nagarajan, L. Torresani, and
changes, M3 more explicitly exposes fine-grained action cues                         G. Bertasius, “Video recap: Recursive captioning of hour-long
                                                                                     videos,” 2024 IEEE/CVF Conference on Computer Vision and Pattern
to the generator, making action semantics directly available                         Recognition (CVPR), pp. 18 198–18 208, 2024. [Online]. Available:
throughout the commentary generation process. This is par-                           https://api.semanticscholar.org/CorpusID:267759646
ticularly useful for distinguishing events that share the same                   [3] B. Kim, D. Hwang, S. Cho, Y. Jang, H. Lee, and M. Lee, “Show, think,
                                                                                     and tell: Thought-augmented fine-tuning of large language models for
coarse event type but differ in their specific action patterns.                      video captioning,” in 2024 IEEE/CVF Conference on Computer Vision
Identity Accuracy remains stable (28.647% to 28.533%),                               and Pattern Recognition Workshops (CVPRW), 2024, pp. 1808–1817.
whereas Event Accuracy changes slightly from 72.008% to                          [4] K. Wu, P. Li, J. Fu, Y. Li, Y. Wu, Y. Liu, J. Wang, and S. Zhou, “Event-
                                                                                     equalized dense video captioning,” in Proceedings of the IEEE/CVF
71.387%. Since M1 remains frozen, this small fluctuation                             Conference on Computer Vision and Pattern Recognition, 2025, pp.
mainly reflects the influence of additional semantic prompts                         8417–8427.

                                                                                                                                                              10



 [5] H. Yu, S. Cheng, B. Ni, M. Wang, J. Zhang, and X. Yang, “Fine-                     the IEEE/CVF Conference on Computer Vision and Pattern Recognition,
     grained video captioning for sports narrative,” in Proceedings of the              2024, pp. 18 243–18 252.
     IEEE Conference on Computer Vision and Pattern Recognition, 2018,             [26] J. Chen, Z. Zeng, Y. Lin, W. Li, Z. Ma, and M. Z. Shou, “Livecc:
     pp. 6006–6015.                                                                     Learning video llm with streaming speech transcription at scale,” in Pro-
 [6] H. Mkhallati, A. Cioppa, S. Giancola, B. Ghanem, and M. Van Droogen-               ceedings of the Computer Vision and Pattern Recognition Conference,
     broeck, “Soccernet-caption: Dense video captioning for soccer broad-               2025, pp. 29 083–29 095.
     casts commentaries,” in Proceedings of the IEEE/CVF Conference on             [27] Z. Huang, X. Li, J. Li, J. Wang, X. Zeng, C. Liang, T. Wu, X. Chen,
     Computer Vision and Pattern Recognition, 2023, pp. 5074–5085.                      L. Li, and L. Wang, “Online video understanding: Ovbench and
 [7] J. Qi, J. Yu, T. Tu, K. Gao, Y. Xu, X. Guan, X. Wang, B. Xu,                       videochat-online,” in Proceedings of the Computer Vision and Pattern
     L. Hou, J. Li et al., “Goal: A challenging knowledge-grounded video                Recognition Conference, 2025, pp. 3328–3338.
     captioning benchmark for real-time soccer commentary generation,” in          [28] J. Chen, Z. Lv, S. Wu, K. Q. Lin, C. Song, D. Gao, J.-W. Liu, Z. Gao,
     Proceedings of the 32nd ACM international conference on information                D. Mao, and M. Z. Shou, “Videollm-online: Online video large language
     and knowledge management, 2023, pp. 5391–5395.                                     model for streaming video,” in Proceedings of the IEEE/CVF Conference
 [8] J. Rao, H. Wu, C. Liu, Y. Wang, and W. Xie, “Matchtime: Towards                    on Computer Vision and Pattern Recognition, 2024, pp. 18 407–18 418.
     automatic soccer game commentary generation,” in Proceedings of the           [29] D. Chatterjee, E. Remelli, Y. Song, B. Tekin, A. Mittal, B. Bhatnagar,
     2024 Conference on Empirical Methods in Natural Language Process-                  N. C. Camgoz, S. Hampali, E. Sauser, S. Ma et al., “Streaming videollms
     ing, 2024, pp. 1671–1685.                                                          for real-time procedural video understanding,” in Proceedings of the
 [9] Z. Xi, H. Sun, Y. Wu, J. Yan, H. Zhang, L. Wu, L. Wang, and C. Chen,               IEEE/CVF International Conference on Computer Vision, 2025, pp.
     “Player-centric multimodal prompt generation for large language model              22 586–22 598.
     based identity-aware basketball video captioning,” in Proceedings of          [30] H. Zhang, Y. Wang, Y. Tang, Y. Liu, J. Feng, and X. Jin, “Flash-vstream:
     the IEEE/CVF International Conference on Computer Vision, 2025, pp.                Efficient real-time understanding for long video streams,” in Proceedings
     24 330–24 339.                                                                     of the IEEE/CVF international conference on computer vision, 2025, pp.
[10] Z. Xi, G. Shi, X. Li, J. Yan, Z. Li, L. Wu, Z. Liu, and L. Wang,                   21 059–21 069.
     “Knowledge guided entity-aware video captioning and a basketball              [31] X. Ding, H. Wu, Y. Yang, S. Jiang, Q. Zhang, D. Bai, Z. Chen, and
     benchmark,” arXiv preprint arXiv:2401.13888, 2024.                                 T. Cao, “Streammind: Unlocking full frame rate streaming video dia-
[11] J. Xu, T. Mei, T. Yao, and Y. Rui, “Msr-vtt: A large video description             logue through event-gated cognition,” in Proceedings of the IEEE/CVF
     dataset for bridging video and language,” in Proceedings of the IEEE               International Conference on Computer Vision, 2025, pp. 13 448–13 459.
     conference on computer vision and pattern recognition, 2016, pp. 5288–        [32] A. Grattafiori, A. Dubey, A. Jauhri, A. Pandey, A. Kadian, A. Al-Dahle,
     5296.                                                                              A. Letman, A. Mathur, A. Schelten, A. Vaughan et al., “The llama 3
[12] B. Zhang, J. Gao, and Y. Yuan, “A descriptive basketball highlight                 herd of models,” arXiv preprint arXiv:2407.21783, 2024.
     dataset for automatic commentary generation,” in Proceedings of the           [33] S. Tarashima, M. A. Haq, Y. Wang, and N. Tagawa, “Widely applicable
     32nd ACM international conference on multimedia, 2024, pp. 10 316–                 strong baseline for sports ball detection and tracking,” arXiv preprint
     10 325.                                                                            arXiv:2311.05237, 2023.
[13] D. Wu, H. Zhao, X. Bao, and R. P. Wildes, “Sports video analysis on           [34] T.-Y. Lin, P. Goyal, R. Girshick, K. He, and P. Dollár, “Focal loss
     large-scale data,” in European conference on computer vision. Springer,            for dense object detection,” in Proceedings of the IEEE international
     2022, pp. 19–36.                                                                   conference on computer vision, 2017, pp. 2980–2988.
                                                                                   [35] P. Khosla, P. Teterwak, C. Wang, A. Sarna, Y. Tian, P. Isola,
[14] Z. Xi, G. Shi, X. Li, J. Yan, Z. Li, L. Wu, Z. Liu, and L. Wang, “A
                                                                                        A. Maschinot, C. Liu, and D. Krishnan, “Supervised contrastive learn-
     simple yet effective knowledge guided method for entity-aware video
                                                                                        ing,” Advances in neural information processing systems, vol. 33, pp.
     captioning on a basketball benchmark,” Neurocomputing, vol. 619, p.
                                                                                        18 661–18 673, 2020.
     129177, 2025.
                                                                                   [36] Y. Cui, M. Jia, T.-Y. Lin, Y. Song, and S. Belongie, “Class-balanced loss
[15] L. Gao, Y. Lei, P. Zeng, J. Song, M. Wang, and H. T. Shen, “Hierarchical
                                                                                        based on effective number of samples,” in Proceedings of the IEEE/CVF
     representation network with auxiliary tasks for video captioning and
                                                                                        conference on computer vision and pattern recognition, 2019, pp. 9268–
     video question answering,” IEEE Transactions on Image Processing,
                                                                                        9277.
     vol. 31, pp. 202–215, 2021.
                                                                                   [37] S. Bai, Y. Cai, R. Chen, K. Chen, X. Chen, Z. Cheng, L. Deng,
[16] B. Yang, M. Cao, and Y. Zou, “Concept-aware video captioning:
                                                                                        W. Ding, C. Gao, C. Ge et al., “Qwen3-vl technical report,” arXiv
     Describing videos with effective prior information,” IEEE Transactions
                                                                                        preprint arXiv:2511.21631, 2025.
     on Image Processing, vol. 32, pp. 5366–5378, 2023.
                                                                                   [38] A. Radford, J. W. Kim, C. Hallacy, A. Ramesh, G. Goh, S. Agarwal,
[17] L. Kong, D. Huang, and Y. Wang, “Long-term action dependence-based                 G. Sastry, A. Askell, P. Mishkin, J. Clark et al., “Learning transferable
     hierarchical deep association for multi-athlete tracking in sports videos,”        visual models from natural language supervision,” in International
     IEEE Transactions on Image Processing, vol. 29, pp. 7957–7969, 2020.               conference on machine learning. PmLR, 2021, pp. 8748–8763.
[18] H. Li, H. Zhang, Z. Xi, H. Sun, and L. Wu, “A novel identity-aware            [39] I. Loshchilov and F. Hutter, “Decoupled weight decay regularization,”
     video captioning method with multi-perspective visual information for              arXiv preprint arXiv:1711.05101, 2017.
     basketball,” Engineering Applications of Artificial Intelligence, vol. 176,   [40] M. Sokolova and G. Lapalme, “A systematic analysis of performance
     p. 114756, 2026.                                                                   measures for classification tasks,” Information processing & manage-
[19] X. Jiang, X. Xu, C. Liu, Z. Wang, J. Song, Z. Sun, A. Cichocki, and H. T.          ment, vol. 45, no. 4, pp. 427–437, 2009.
     Shen, “Egocentric online action segmentation via parametric context           [41] R. Vedantam, C. Lawrence Zitnick, and D. Parikh, “Cider: Consensus-
     memory learning,” IEEE Transactions on Image Processing, 2026.                     based image description evaluation,” in Proceedings of the IEEE confer-
[20] Y. Liu, L. Wang, Y. Wang, X. Ma, and Y. Qiao, “Fineaction: A fine-                 ence on computer vision and pattern recognition, 2015, pp. 4566–4575.
     grained video dataset for temporal action localization,” IEEE transac-        [42] K. Papineni, S. Roukos, T. Ward, and W.-J. Zhu, “Bleu: a method for
     tions on image processing, vol. 31, pp. 6937–6950, 2022.                           automatic evaluation of machine translation,” in Proceedings of the 40th
[21] Y. Song, D. Kim, M. Cho, and S. Kwak, “Online temporal action local-               annual meeting of the Association for Computational Linguistics, 2002,
     ization with memory-augmented transformer,” in European Conference                 pp. 311–318.
     on Computer Vision. Springer, 2024, pp. 74–91.
[22] S. Reza, Y. Zhang, M. Moghaddam, and O. Camps, “Hat: History-
     augmented anchor transformer for online temporal action localization,”
     in European Conference on Computer Vision. Springer, 2024, pp. 205–
     222.
[23] S. Reza, G. Jagatap, M. Moghaddam, O. Camps, and A. Fanelli,
     “Onpoint: Offline-to-online multi-level distillation for point-supervised
     online temporal action localization,” arXiv preprint arXiv:2607.00289,
     2026.
[24] E. Blanco-Fernández, C. Gutiérrez-Álvarez, N. Nasri, S. Maldonado-
     Bascón, and R. J. López-Sastre, “Live video captioning,” Multimedia
     Tools and Applications, vol. 84, no. 35, pp. 44 863–44 895, 2025.
[25] X. Zhou, A. Arnab, S. Buch, S. Yan, A. Myers, X. Xiong, A. Nagrani,
     and C. Schmid, “Streaming dense video captioning,” in Proceedings of

