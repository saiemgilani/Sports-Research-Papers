<!-- source: library/preprints/arXiv/2026/2026 - PL-NBA A Possession-level Universal Basketball Video Dataset Supporting Multiple Visual Understanding Tasks - Zhao et al.pdf -->
<!-- item: https://arxiv.org/abs/2608.19646 -->
<!-- authors: Yunhao Zhao; Haoying Sun; Jiarui Li; Zhuming Wang; Ya Jing; Xiangbo Shu; Lifang Wu; Changwen Chen -->
<!-- machine conversion from the stored PDF via pdftotext, 2026-12-31; equations, tables and figures are NOT preserved - consult the PDF for those -->

# PL-NBA: A Possession-level Universal Basketball Video Dataset Supporting Multiple Visual Understanding Tasks

                                          PL-NBA: A Possession-level Universal Basketball Video Dataset
                                               Supporting Multiple Visual Understanding Tasks
                                                           Yunhao Zhao                                  Haoying Sun                                     Jiarui Li
                                                 holhouse@emails.bjut.edu.cn                      sunhaoying97@163.com                       ljr2024@emails.bjut.edu.cn
                                                Beijing University of Technology             Beijing University of Technology             Beijing University of Technology
                                                         Beijing, China                               Beijing, China                                Beijing, China

                                                         Zhuming Wang                                       Ya Jing                                 Xiangbo Shu
                                                      wzm1030@126.com                               jingya@bjut.edu.cn                   Nanjing University of Science and
                                               Beijing University of Technology              Beijing University of Technology                      Technology
arXiv:2608.19646v1 [cs.CV] 20 Aug 2026




                                                        Beijing, China                                 Beijing, China                            Nanjing, China

                                                                                 Lifang Wu∗                              Changwen Chen
                                                                              lfwu@bjut.edu.cn                    changwen.chen@polyu.edu.hk
                                                                      Beijing University of Technology           Hong Kong Polytechnic University
                                                                                Beijing, China                         Hong Kong, China




                                         Figure 1: Existing datasets (middle) primarily annotate isolated event clips, overlooking the inherent temporal dynamics
                                         of basketball games. In contrast, our proposed PL-NBA dataset (bottom) captures all constituent events within a complete
                                         offensive possession. This provides unified, high-quality data support for various downstream tasks.
                                         Abstract                                                                Keywords
                                         Visual understanding in sports has emerged as a hot topic in com-       Basketball video dataset, Visual Understanding, Event recognition
                                         puter vision in recent years. Most existing basketball video datasets
                                         adopt single action or activity as sample, which can neither preserve   1    Introduction
                                         the temporal continuity of game events nor support complex tasks        Visual understanding tasks in sports constitute a pivotal interdis-
                                         such as action anticipation. To address this issue, this paper con-     ciplinary research area integrating computer vision and sports
                                         structs the first possession-level basketball video dataset (PL-NBA),   science. In recent years, significant progress has been made in nu-
                                         in which each sample is composed of a complete NBA offensive            merous sub-tasks, such as video captioning[24, 25, 28, 29], event
                                         possession. Collected from 60 NBA games, PL-NBA contains 11,000         recognition[5, 7, 18, 20], and group activity recognition[4, 9, 19, 22].
                                         valid offensive possession clips and 31,567 annotated events with           However, existing sports video understanding research is con-
                                         player names, captions, event types and timestamps. Each video          strained by specific datasets—relevant tasks focus mainly on the
                                         clip includes multiple events and preserves the continuity of events,   action level with single-dimensional annotations. Such datasets
                                         which is helpful for analysis of tactic. Experiment is conducted on     can only support single sub-tasks and fail to reflect the contex-
                                         multiple visual understanding tasks, including event recognition,       tual dependencies between actions, thus failing to support complex
                                         video captioning, temporal action localization and action antici-       application scenarios like tactical analysis and intelligent broadcast.
                                         pation. Experimental results show that existing methods achieve             Among various sports disciplines, basketball, characterized by
                                         limited performance on above four tasks, demonstrating that PL-         its fast pace and diverse types of action, has become a key research
                                         NBA is a challenging benchmark for sports video understanding.          hotspot for visual understanding. In a basketball game, an offensive
                                                                                                                 possession serves as the fundamental unit of tactical execution. It
                                                                                                                 is widely adopted to calculate offensive efficiency and defensive
                                                                                                                 efficiency, acting as a critical benchmark to evaluate team perfor-
                                         ∗ Corresponding Author                                                  mance. Meanwhile, it also serves as the basic unit for the audience

                     Table 1: Comparison between existing basketball video datasets and our PL-NBA dataset.

    Name                                     FSN         NBA           NSVA          BH-Commentary        VC-2022      FineSports      PL-NBA
    Year                                     2018        2020          2022               2024              2024           2024          2026
    Sample Level                            event       event         event               event            event          event       possession
    Number of Samples                       2,000       9,172         32,019              4,396            11,489         10,000        11,000
    Data Source                              NBA     NBA:18-19      NBA:18-19          NBA:20-23         NBA:22-23         NBA        NBA:22-25
    Video Resolution                          —        1080P          720p               720p              720p             —           1080P
    Audio Track                               ×          ×             ×                  ×                 ×               ×             ✓
    Event Recognition                         ×           ✓                ✓                ×                 ×             ×              ✓
    Temporal Action Localization              ×           ×                ×                ×                 ×             ×              ✓
    Spatiotemporal Action Localization        ×           ×                ×                ×                 ×             ✓              ×
    Video Captioning                          ✓           ×                ✓                ✓                 ✓             ×              ✓
    Action Anticipation                       ×           ×                ×                ×                 ×             ×              ✓


to understand the progression of game and tactical logic. A pos-               video-level labels to reduce annotation costs.The NSVA dataset[21]
session may include a series of coherent actions, such as dribbling,           is the only existing multi-task sports video analysis dataset, support-
passing, and shooting. As illustrated in Figure 1, there are clear             ing video captioning, action recognition, and player identification.
logical connections between consecutive actions.                               It contains 32,019 NBA clips, 172 fine-grained action categories
   In summary, a possession-level basketball video dataset can not             and the identity information of 184 players.The BH-Commentary
only support a simple visual understanding task but also adapt to              dataset[30] is proposed for basketball highlight commentary gener-
various complex research needs, promising to advance basketball                ation, including 4,396 NBA highlight videos and corresponding pro-
video understanding toward a more practical direction. To this end,            fessional commentaries.The VC-2022 dataset[23] is a player-aware
this study constructs a new basketball game video dataset named                video captioning dataset with 3,977 clips and associated visual and
PL-NBA. Unlike traditional datasets centered on individual events,             name knowledge of 286 players.The FineSports dataset[26] focuses
each sample in PL-NBA contains a complete offensive possession,                on fine-grained spatiotemporal action localization and recognition,
fully preserving the continuity of action sequences and the integrity          containing 10,000 NBA videos and 123,000 annotated spatiotempo-
of tactical scenarios.                                                         ral bounding boxes.
The contributions of this paper are as follows:                                    Among the mentioned basketball video datasets, except for the
   (1) We construct the first possession-level basketball video dataset,       NSVA dataset[21] which contains rich annotation information to
named PL-NBA. It includes 11,000 valid offensive possessions with              support more than one downstream task, all other datasets can
31,567 events collected from 60 NBA games, and multiple labels                 only cater to a single visual understanding task. To address this
including player names, captions, event types, and timestamps. It              issue, our proposed PL-NBA dataset can be adapted to diverse
can provide comprehensive annotation support for various sports                downstream tasks. Table 1 presents the comparison between PL-
visual understanding tasks.                                                    NBA and aforementioned datasets.
   (2) We conduct benchmark experiments on event recognition,
video captioning, and temporal action localization using PL-NBA,
validating the effectiveness of our dataset.                                   2.2    Visual Understanding Tasks
   (3) We propose the action anticipation task in basketball games             This section presents four typical visual understanding tasks in
based on the PL-NBA dataset and present a baseline method, which               sports video analysis. It also introduces three novel tasks developed
provides a novel task paradigm and a feasible baseline reference               based on the PL-NB dataset.
for the research on intelligent analysis of basketball events.                 Event Recognition (ER): This task aims to identify the specific
                                                                               event categories related to sports competitions from videos[14, 16].
2     Related Work                                                             It takes a video as input and outputs the corresponding event type.
This chapter will respectively introduce mainstream basketball                 Temporal Action Localization (TAL): This task locates the tem-
video datasets and related visual understanding tasks.                         poral boundaries where actions occur[13, 15, 31].
                                                                               Spatiotemporal Action Localization (SAL): This task extends
2.1    Survey of Basketball Video Datasets                                     TAL to recognize action categories and temporal boundaries while
Researchers have developed several basketball video datasets, each             localizing players via bounding boxes [26]. PL-NBA provides no
equipped with specific annotations to support their corresponding              bounding box annotations, making it incompatible with SAL tasks.
downstream tasks. The FSN dataset[28] is designed for video cap-               Video Captioning(VC): It aims to convert video content into
tioning, consisting of 2,000 high-definition NBA videos and detailed           human-understandable text[8, 10, 11, 17].
descriptive paragraphs.The NBA dataset[27] targets group activity              Action Anticipation: The proposed task takes pre-offensive his-
recognition, covering 9 categories of group actions, and adopts                torical video clips to predict offensive tendencies: perimeter offense
                                                                           2

Figure 2: Overview of the PL-NBA annotation workflow. The pipeline ensures data quality through perspective control
(retaining only overhead court shots and discarding close-up shots) and joint annotation by three experienced experts (who
label independently first and reach a consensus through discussion for divergences). The resulting possession-level annotations
are stored in a structured JSON format (right), providing precise video-time-anchored labels for visual understanding tasks.


(2ptShot, 3ptShot) and inside offense (Layup, Dunk). PL-NBA with            3.2    Data Annotation
complete possession videos is the first dataset supporting this task.       A possession-level video sample contains multiple sub-events. Each
Fine-grained Event Recognition: A novel task derived from PL-               sub-event is accompanied by comprehensive annotation, including
NBA, which aims to detect all contained events within a possession.         event type, player name, event outcome, timestamp, and anonymized
Owing to page constraints, the preliminary experiment results are           text description, as shown in the JSON example shown in Figure 2.
available at https://github.com/holhouse/PL-NBA-Dataset.                       There are 13 categories of sub-event types, as illustrated in Ta-
Fine-grained Video Captioning: A novel task based on PL-NBA                 ble 2. Player names are cross-verified with textual game records
to generate textual descriptions for complete offensive possessions.        from the official NBA website via jersey numbers, manually vali-
Preliminary results will be released via the above link.                    dated to ensure accuracy. Timestamp labels record the start and end
                                                                            time points of each sub-event in the original video file, with the unit
3     Dataset Construction                                                  of second:frame (sexagesimal). Event outcome labels are a newly
This work constructs a possession-level basketball video dataset            introduced annotation type in the PL-NBA dataset, representing
(PL-NBA). Centered on complete offensive possessions from NBA               the final result of each sub-event. The corresponding outcomes for
games, the dataset provides high-quality data support for visual            different event types are also presented in Table 2. Anonymized
understanding tasks through multiple and refined annotations. The           text descriptions fully depict the event content in textual form,
dataset construction pipeline is illustrated in Figure 2.                   generated by Gemini 3 large language model(LLM).

3.1    Data Collection                                                      3.3    Dataset Statistics
Considering the scenario complexity and authority of official NBA           PL-NBA contains 11,000 possession-level video samples (average
games, all samples are derived from 2022–2025 season replays, with          12.11 s) and 31,567 event-level sub-events, covering 13 sub-event
60 official matches selected to cover all 30 league teams.                  categories and 22 corresponding event types with outcomes. All
Perspective control: Only overhead court shots are retained, as             samples offer synchronized 1080P visuals and 48 kHz audio, en-
this perspective can fully present player positions, tactical move-         abling commentary extraction and audio-related downstream tasks,
ments, and ball possession transitions. Close-up shots, audience            like sound event detection. Detailed event distributions are pre-
shots, and non-game-related content (e.g., post-game interviews,            sented in Table 2. The data follows real-game natural frequencies,
commercial breaks) are excluded to reduce irrelevant visual noise.          forming a long-tailed distribution with frequent events such as
Multi-expert annotation: Three basketball-dataset annotators                PassBall.success and rare cases like Dribble.turnover. Corresponding
label all samples independently. Discrepancies are discussed until a        strategies are adopted in subsequent experiments to tackle this
consensus is reached.                                                       long-tailed distribution problem.
Possession Boundary Definition: A possession starts from the
first overhead view when the offensive team gains ball possession,          3.4    Data Availability Statement
typically with an inbound pass; it ends once the ball possession            This dataset is released under the Creative Commons Attribution-
switches, such as after an offensive score.                                 NonCommercial 4.0 International License (CC BY-NC 4.0), which
                                                                        3

    Table 2: Distribution of Sub-Events in PL-NBA Dataset.                      The model takes video clips of three historical sub-events (balanc-
                                                                             ing temporal context and computational efficiency) before the initi-
       Sub-Event Type       Sub-Event Outcome          Count                 ation of the offensive action as input, and we first uniformly sample
       Dribble                    success               8429                 𝑇 = 90 frames to form the visual sequence 𝑉 = {𝑣 1, 𝑣 2, . . . , 𝑣𝑇 }. A
                                  fouled                 566                 visual backbone extracts spatial features for each frame, generating
                                 turnover                292                 the sequence of features 𝐹 :
       PassBall                      success            7037                                  𝐹 = Backbone(𝑉 ) = {𝑓1, 𝑓2, . . . , 𝑓𝑇 }           (1)
                                    turnover             471
                                     outside            302                     To capture the complex temporal dynamics and dependencies
                                                                             within the historical context, 𝐹 is fed into a Transformer encoder-
       3ptShot                       made               1005                 decoder structure. The output sequence is then projected into the
                                     missed             1641                 offensive mode space, producing the predicted probability distribu-
       2ptShot                       made               425                  tion 𝑦ˆ over two categories: perimeter offense and inside offense:
                                     missed             495                                     𝑦ˆ = Softmax(Transformer(𝐹 ))                    (2)
       Layup                          made              1131
                                                                                The model is optimized with the Cross-Entropy loss function
                                     missed             892
                                                                             between predicted probabilities 𝑦ˆ and ground-truth labels 𝑦𝑐 :
                                     fouled              963
                                                                                                                𝐶
                                                                                                               ∑︁
       FreeThrow                     made               568                                         L𝐶𝐸 = −          𝑦𝑐 log(𝑦ˆ𝑐 )                (3)
                                     missed             295                                                    𝑐=1

       Dunk                          made               614                  where 𝐶 = 2. Specifically, perimeter offense includes 2ptShot and
       Hold                         success             1933                 3ptShot, while inside offense includes Layup and Dunk.
       HandOff                      success             800
       InboundPass                  success             656                  4.3    Baselines for Existing Tasks
       Steal                        success             685                  For the three visual understanding tasks, we employ classic net-
       DefensiveRebound             success             1867                 works to build baselines and evaluate their performance on PL-NBA
       OffensiveRebound             success             500                  dataset. For event recognition, we use ResNet-18 as the backbone
                                                                             to extract visual features of 22 sub-events, and introduce the mo-
                                                                             tion enhancement module from the Detector-Free model[6] to em-
explicitly stipulates that the dataset is restricted to academic and         bed dynamic motion information of adjacent frames. The fused
research purposes and permits free use, modification, and distribu-          spatial-temporal features are then fed into a classification network
tion.                                                                        to recognize the 22 sub-events. For video captioning, we build a
                                                                             baseline framework based on the CLIP4Caption model[17]. It ex-
4     Baseline Methods                                                       tracts visual features of sub-events with CLIP[12] and converts the
                                                                             visual features into textual descriptions through an encoder-decoder
To thoroughly evaluate the effectiveness of the PL-NBA dataset,
                                                                             structure. For temporal action localization, we adopt the TriDet
we conduct benchmark experiments on four visual understand-
                                                                             model[13] to construct the baseline. We extract video features of
ing tasks: Event Recognition, Video Captioning, Temporal Action
                                                                             full offensive possessions using I3D[2], and output the offensive
Localization, and a newly introduced Action Anticipation task.
                                                                             action categories and their corresponding temporal boundaries via
                                                                             its network structure.
4.1    Data Resampling Strategy
Basketball events exhibit a long-tailed distribution. For event recog-       4.4    Experimental Settings
nition and video captioning tasks, we down-sample PassBall.success           Data Partition: We adopt a 7:3 train-test split for all downstream
and Dribble.success to 2,000 samples each, and construct a balanced          tasks on PL-NBA. Event recognition and video captioning use 20,101
subset containing 20,101 sub-event samples. For temporal action lo-          annotated sub-events as experimental data, which are clipped from
calization and action anticipation, we focus on the localization and         full videos based on fine-grained timestamp annotations. Temporal
prediction of offensive actions (regardless of whether the shot is           action localization and action anticipation adopt 4,554 complete
made or missed), and build a specialized subset with 4,554 offensive         offensive possessions as experimental data, preserving the complete
possessions that only covers four core offensive categories: 2ptShot,        temporal structure and continuous action context.
3ptShot, Layup, and Dunk.                                                    Evaluation Metrics: Event recognition employs Precision, Recall
                                                                             and F1-score. Video captioning adopts BLEU-4, CIDEr, ROUGE-L
4.2    Action Anticipation Baseline                                          and METEOR. Temporal action localization adopts average pre-
Action anticipation requires the model to predict the forthcoming            cision under different IoU thresholds (0.3/0.4/0.5/0.6/0.7). Action
offensive tendency (perimeter or inside offense) in advance. To              anticipation adopts classification accuracy as the evaluation met-
establish a baseline for this novel task, we propose a Transformer-          ric to measure the correctness of predicting the two high-level
based predictive framework.                                                  offensive tendencies: perimeter offense and inside offense.
                                                                         4

         Table 3: The Performance of Event Recognition on the PL-NBA Dataset: Precision(%), Recall(%) and F1-score.

  Sub-event                       Precision       Recall      F1-score         Sub-event                     Precision      Recall       F1-score
  Dribble.success                   83.11          53.06       0.6477          Dunk.made                       92.31         66.06        0.7701
  Hold.success                      70.20          81.29       0.7534          FreeThrow.made                  77.10        100.00        0.8707
  DefensiveRebound.success          84.62          66.47       0.7445          Dribble.fouled                  29.65         50.50        0.3738
  PassBall.success                  55.64          70.00       0.6200          OffensiveRebound.success        31.67         42.70        0.3636
  3ptShot.missed                    82.20          66.67       0.7362          2ptShot.missed                  43.28         65.91        0.5225
  Layup.made                        67.66          67.66       0.6766          2ptShot.made                    38.60         57.89        0.4632
  3ptShot.made                      66.18          76.97       0.7117          PassBall.outside                55.10         50.00        0.5243
  Layup.fouled                      70.59          74.27       0.7256          FreeThrow.missed                92.31         45.28        0.6076
  Layup.missed                      60.47          49.37       0.5436          Dribble.turnover                40.00         15.38        0.2222
  HandOff.success                   87.93          35.92       0.5100          PassBall.turnover               28.57         23.81        0.2597
  Steal.success                     42.86          49.18       0.4580          InboundPass.success             87.18         87.18        0.8718


Implementation Details: For fair comparison, all baseline mod-                 cues such as possession state or team identity, it remains challeng-
els in Section 4.3 adopt the same hyperparameters and settings                 ing to distinguish different types of rebounds.
as documented in their original papers. The proposed action an-
ticipation framework takes Timesformer[1] as backbones to ob-                   Table 4: The Performance of VC Task Using Clip4Caption.
tain frame-level visual features, which are then fed into a unified
Transformer-based encoder-decoder architecture (FANNTRA)[3]                               CIDEr     METEOR        Rouge-L        BLEU-4
for context modeling, and outputs the final prediction through a                          134.1       28.2          54.8          32.7
linear classification head.

                                                                               Video Captioning: Table 4 presents the quantitative results of
4.5    Experimental Result                                                     video captioning on the Clip4Caption model. The evaluation is con-
                                                                               ducted using four standard metrics: BLEU-4, ROUGE-L, METEOR,
Event Recognition: Table 3 shows the recognition results of each
                                                                               and CIDEr. BLEU-4 measures n-gram precision, focusing on the flu-
subcategory. Overall, several event categories achieve excellent
                                                                               ency and lexical accuracy of the generated text. ROUGE-L evaluates
recognition performance, including InboundPass.success (0.8718)
                                                                               the longest common subsequence, verifying the structural and con-
and FreeThrow.made (0.8707), with F1-scores no less than 0.75. These
                                                                               tent consistency. METEOR incorporates synonymy and stemming
events generally share common characteristics such as highly dis-
                                                                               to assess semantic adequacy, while CIDEr, being consensus-based,
tinguishable visual features, standardized motion patterns, and
                                                                               is highly sensitive to fine-grained event semantics and measures
strong scene constraints. Specifically, the FreeThrow.made category
                                                                               the consistency with human references. The strong performance
achieves a recall rate of 1.0, mainly due to the highly regular and
                                                                               across all metrics indicates that the anonymized text description
fixed pattern of the free-throw scenario and the standardized shoot-
                                                                               annotations provided by the PL-NBA dataset can supply strong
ing motion, which facilitates effective feature modeling by the
                                                                               supervisory signals for the Clip4Caption model and help the model
model. Similarly, this also applies to InboundPass.success. In contrast,
                                                                               generate textual descriptions. These results validate that the PL-
Hold.success and HandOff.success, as relatively static ball-control
                                                                               NBA dataset can effectively support the video captioning task and
events, have limited motion amplitude but relatively stable dura-
                                                                               generate coherent, information-rich natural language descriptions
tion and clear ball-possession relationships. Such temporal stability
                                                                               for basketball game videos.
helps the model learn consistent sequential feature representations.
However, some event categories still show poor recognition per-
formance with F1-scores below 0.5. Through analysis, two main                    Table 5: Average Precision (%) of TAL task Using TriDet.
factors limiting event recognition performance can be summarized:
first, visual feature homogeneity. For example, Steal.success (0.4580)              Action / tIoU     0.3      0.4        0.5     0.6      0.7
and PassBall.turnover (0.2597) both appear visually as possession                   3ptShot          91.19     91.13     89.33   85.54    79.40
changes. Their core difference lies in the underlying causes (defen-                2ptShot          51.32     50.95     50.73   44.33    35.55
sive interception versus offensive mistakes) rather than observable                 Layup            72.67     71.37     65.93   55.63    41.37
motion patterns. Due to the lack of explicit discriminative visual                  Dunk             25.72     23.95     19.25   13.96    7.35
cues and causal modeling, the model is prone to misclassification.
Second, the lack of high-level semantic information. OffensiveRe-                   Average          60.23    59.35      56.31   49.87    40.92
bound.success (0.3636) and DefensiveRebound.success exhibit highly
similar motion patterns following missed shots. Their key distinc-             Temporal Action Localization: As shown in Table 5, consider-
tion lies in the ball-possession context and offensive/defensive roles.        able performance differences are observed among the four offensive
Since the current visual branch does not explicitly model contextual           events in terms of temporal action localization under various tIoU
                                                                           5

Figure 3: Qualitative temporal action localization results on PL-NBA using Tridet at tIoU=0.5, showing four basketball offensive
events: 3ptShot, 2ptShot, Layup, and Dunk. Green bars indicate ground-truth segments, and red bars show model predictions.


thresholds using the Tridet model on the PL-NBA dataset. Specif-               82.00%, followed by 3ptShot. In contrast, the low accuracy of Layup
ically, 3ptShot achieves the best localization performance across              degrades the overall prediction performance for inside offense. The
all tIoU values from 0.3 to 0.7. This is because it occurs in the              current baseline only adopts raw visual and temporal features for
long-range outer area, with highly distinguishable visual features             modeling, leaving considerable room for improvement. Future work
and clear temporal boundaries, enabling the model to stably cap-               can incorporate fine-grained auxiliary information, such as player
ture its unique spatiotemporal characteristics. 2ptShot and Layup              bounding box coordinates, court prior knowledge including the
achieve moderate detection accuracy. Although they have certain                three-point line and restricted area, as well as tactical positioning
scene recognition features, their performance decreases steadily as            and motion trajectories, to further enhance the model’s ability to
the tIoU threshold increases. The poor detection performance of                distinguish between perimeter and inside offensive tendencies.
Dunk is mainly attributed to two factors: first, it is highly similar to
Layup visually, with the only critical difference lying in the detailed
                                                                               5    Conclusion
motion of pressing the ball into the rim at the final stage; second,
players usually hang on the basket after completing a dunk, which              This paper constructs PL-NBA, the first possession-level basketball
seriously interferes with the determination of the temporal bound-             video dataset capable of supporting various visual understanding
aries of this action. Figure 3 shows the qualitative visualization             tasks. Collected from NBA matches, the PL-NBA dataset contains
results of the four offensive events at tIoU=0.5. Notably, the pre-            11,000 complete offensive possession samples and provides multiple
dicted intervals of 3ptShot, 2ptShot, and Layup are highly consistent          annotations, covering diverse fine-grained events and preserving
with the ground truth, whereas the predicted results of Dunk show              the contextual relevance among basketball game events. We verify
deviations, aligning with the previous analysis.                               the effectiveness of the dataset on three existing visual understand-
                                                                               ing tasks: event recognition, video captioning, and temporal action
  Table 6: Accuracy(%) of action anticipation on PL-NBA.                       localization. In addition, we propose the action anticipation task
                                                                               for predicting upcoming offensive tendencies with a Transformer-
                                                                               based baseline model. The results confirm the feasibility of con-
       Action      Fold 1     Fold 2    Fold 3    Mean ± Std
                                                                               ducting tactical prediction based on historical visual context. The
       3ptShot      73.30      74.85     70.10    72.75 ± 2.38
                                                                               fully open-source PL-NBA dataset is expected to offer solid data
       2ptShot      87.70      74.00     84.30    82.00 ± 7.20
                                                                               support for future research in sports visual understanding.
       Layup        50.30      58.20     45.70    51.40 ± 6.31
       Dunk         63.60      69.50     57.30    63.47 ± 6.10
                                                                               References
       Average      66.20     68.72     61.17     65.36 ± 3.78
                                                                                [1] Gedas Bertasius, Heng Wang, and Lorenzo Torresani. 2021. Is Space-Time
                                                                                    Attention All You Need for Video Understanding?. In Proceedings of the 38th
                                                                                    International Conference on Machine Learning (Proceedings of Machine Learn-
Action Anticipation: Table 6 reports the three-fold cross-validation                ing Research, Vol. 139), Marina Meila and Tong Zhang (Eds.). PMLR, 813–824.
results based on random fold splitting for the action anticipation                  https://proceedings.mlr.press/v139/bertasius21a.html
task. This task takes video clips of three historical sub-events before         [2] João Carreira and Andrew Zisserman. 2017. Quo Vadis, Action Recognition? A
                                                                                    New Model and the Kinetics Dataset. In 2017 IEEE Conference on Computer Vision
the offensive action as input, and predicts two high-level offensive                and Pattern Recognition (CVPR). 4724–4733. doi:10.1109/CVPR.2017.502
tendencies: perimeter offense (including 3pt and 2pt shot) and inside           [3] Mohamad Dalal, Artur Xarles, Anthony Cioppa, Silvio Giancola, Marc Van
                                                                                    Droogenbroeck, Bernard Ghanem, Albert Clap’es, Sergio Escalera, and
offense (including layup and dunk). The proposed baseline achieves                  Thomas Baltzer Moeslund. 2025. Action Anticipation from Soccernet Football
an overall accuracy of 65.38±3.7The experimental results verify that                Video Broadcasts. 2025 IEEE/CVF Conference on Computer Vision and Pattern
predicting subsequent offensive tendencies based on historical sub-                 Recognition Workshops (CVPRW) (2025), 6070–6081. https://api.semanticscholar.
                                                                                    org/CorpusID:277824228
event video observations is feasible. Among the four fine-grained               [4] Xiaojing Ge, Rui Yan, Xiangbo Shu, Keke Chen, Wei Tian, and Guo-Sen Xie. 2025.
actions, 2ptShot achieves the highest and most stable accuracy of                   Coarse-Fine Nested Network for Weakly Supervised Group Activity Recognition.
                                                                           6

     IEEE Transactions on Neural Networks and Learning Systems 36, 4 (2025), 7103–              [21] Dekun Wu, He Zhao, Xingce Bao, and Richard P. Wildes. 2022. Sports Video
     7115. doi:10.1109/TNNLS.2024.3401608                                                            Analysis on Large-Scale Data. In Computer Vision – ECCV 2022, Shai Avidan,
 [5] Zongshuai Hao, Xin Wang, Shoucun Zheng, Anand Paul, Simon K.S. Cheung,                          Gabriel Brostow, Moustapha Cissé, Giovanni Maria Farinella, and Tal Hassner
     Chiung Ching Ho, and Sadia Din. 2021. Recognition of basketball players’ action                 (Eds.). Springer Nature Switzerland, Cham, 19–36.
     detection based on visual image and Harris corner extraction algorithm. J. Intell.         [22] Lifang Wu, Meng Tian, Ye Xiang, Ke Gu, and Ge Shi. 2024. Learning Label
     Fuzzy Syst. 40, 4 (Jan. 2021), 7589–7599. doi:10.3233/JIFS-189579                               Semantics for Weakly Supervised Group Activity Recognition. IEEE Transactions
 [6] Dongkeun Kim, Jinsung Lee, Minsu Cho, and Suha Kwak. 2022. Detector-Free                        on Multimedia 26 (2024), 6386–6397. doi:10.1109/TMM.2024.3349923
     Weakly Supervised Group Activity Recognition. In 2022 IEEE/CVF Conference                  [23] Zeyu Xi, Ge Shi, Xuefen Li, Junchi Yan, Zun Li, Lifang Wu, Zilin Liu, and Liang
     on Computer Vision and Pattern Recognition (CVPR). 20051–20061. doi:10.1109/                    Wang. 2025. A simple yet effective knowledge guided method for entity-aware
     CVPR52688.2022.01945                                                                            video captioning on a basketball benchmark. Neurocomputing 619 (2025), 129177.
 [7] Kun Luo. 2021. Elements and construction of sports visual image action recogni-            [24] Zeyu Xi, Ge Shi, Haoying Sun, Bowen Zhang, Shuyi Li, and Lifang Wu. 2025. EIKA:
     tion system based on visual attention analysis. In 2021 IEEE International Confer-              Explicit & Implicit Knowledge-Augmented Network for entity-aware sports video
     ence on Advances in Electrical Engineering and Computer Applications (AEECA).                   captioning. Expert Systems with Applications 274 (2025), 126906.
     411–414. doi:10.1109/AEECA52519.2021.9574383                                               [25] Zeyu Xi, Haoying Sun, Yaofei Wu, Junchi Yan, Haoran Zhang, Lifang Wu, Liang
 [8] Hassan Mkhallati, Anthony Cioppa, Silvio Giancola, Bernard Ghanem, and                          Wang, and Changwen Chen. 2025. Player-Centric Multimodal Prompt Generation
     Marc Van Droogenbroeck. 2023. SoccerNet-Caption: Dense Video Captioning                         for Large Language Model Based Identity-Aware Basketball Video Captioning. In
     for Soccer Broadcasts Commentaries. In 2023 IEEE/CVF Conference on Computer                     Proceedings of the IEEE/CVF International Conference on Computer Vision. 24330–
     Vision and Pattern Recognition Workshops (CVPRW). 5074–5085. doi:10.1109/                       24339.
     CVPRW59228.2023.00536                                                                      [26] Jinglin Xu, Guohao Zhao, Sibo Yin, Wenhao Zhou, and Yuxin Peng. 2024. FineS-
 [9] Muhammad Adi Nugroho, Sangmin Woo, Sumin Lee, Jinyoung Park, Yooseung                           ports: A Multi-Person Hierarchical Sports Video Dataset for Fine-Grained Action
     Wang, Donguk Kim, and Changick Kim. 2024. Flow-Assisted Motion Learning                         Understanding. In 2024 IEEE/CVF Conference on Computer Vision and Pattern
     Network for Weakly-Supervised Group Activity Recognition. In Computer Vision                    Recognition (CVPR). 21773–21782. doi:10.1109/CVPR52733.2024.02057
     – ECCV 2024: 18th European Conference, Milan, Italy, September 29–October 4, 2024,         [27] Rui Yan, Lingxi Xie, Jinhui Tang, Xiangbo Shu, and Qi Tian. 2020. Social Adaptive
     Proceedings, Part XLVIII (Milan, Italy). Springer-Verlag, Berlin, Heidelberg, 73–91.            Module for Weakly-Supervised Group Activity Recognition. In Computer Vision –
     doi:10.1007/978-3-031-73195-2_5                                                                 ECCV 2020, Andrea Vedaldi, Horst Bischof, Thomas Brox, and Jan-Michael Frahm
[10] Ji Qi, Jifan Yu, Teng Tu, Kunyu Gao, Yifan Xu, Xinyu Guan, Xiaozhi Wang, Bin                    (Eds.). Springer International Publishing, Cham, 208–224.
     Xu, Lei Hou, Juanzi Li, and Jie Tang. 2023. GOAL: A Challenging Knowledge-                 [28] Huanyu Yu, Shuo Cheng, Bingbing Ni, Minsi Wang, Jian Zhang, and Xiaokang
     grounded Video Captioning Benchmark for Real-time Soccer Commentary                             Yang. 2018. Fine-Grained Video Captioning for Sports Narrative. In 2018 IEEE/CVF
     Generation. In Proceedings of the 32nd ACM International Conference on In-                      Conference on Computer Vision and Pattern Recognition. 6006–6015. doi:10.1109/
     formation and Knowledge Management (Birmingham, United Kingdom) (CIKM                           CVPR.2018.00629
     ’23). Association for Computing Machinery, New York, NY, USA, 5391–5395.                   [29] Benhui Zhang, Junyu Gao, and Yuan Yuan. 2024. A Descriptive Basketball High-
     doi:10.1145/3583780.3615120                                                                     light Dataset for Automatic Commentary Generation. In Proceedings of the 32nd
[11] Mengshi Qi, Yunhong Wang, Annan Li, and Jiebo Luo. 2020. Sports Video Caption-                  ACM International Conference on Multimedia (Melbourne VIC, Australia) (MM
     ing via Attentive Motion Representation and Group Relationship Modeling. IEEE                   ’24). Association for Computing Machinery, New York, NY, USA, 10316–10325.
     Transactions on Circuits and Systems for Video Technology 30, 8 (2020), 2617–2633.              doi:10.1145/3664647.3681178
     doi:10.1109/TCSVT.2019.2921655                                                             [30] Benhui Zhang, Junyu Gao, and Yuan Yuan. 2024. A Descriptive Basketball High-
[12] Alec Radford, Jong Wook Kim, Chris Hallacy, Aditya Ramesh, Gabriel Goh,                         light Dataset for Automatic Commentary Generation. In Proceedings of the 32nd
     Sandhini Agarwal, Girish Sastry, Amanda Askell, Pamela Mishkin, Jack Clark,                     ACM International Conference on Multimedia (Melbourne VIC, Australia) (MM
     Gretchen Krueger, and Ilya Sutskever. 2021. Learning Transferable Visual                        ’24). Association for Computing Machinery, New York, NY, USA, 10316–10325.
     Models From Natural Language Supervision. In Proceedings of the 38th Inter-                     doi:10.1145/3664647.3681178
     national Conference on Machine Learning (Proceedings of Machine Learning                   [31] Chen-Lin Zhang, Jianxin Wu, and Yin Li. 2022. ActionFormer: Localizing Mo-
     Research, Vol. 139), Marina Meila and Tong Zhang (Eds.). PMLR, 8748–8763.                       ments of Actions with Transformers. In Computer Vision – ECCV 2022, Shai
     https://proceedings.mlr.press/v139/radford21a.html                                              Avidan, Gabriel Brostow, Moustapha Cissé, Giovanni Maria Farinella, and Tal
[13] Ding Shi, Yujie Zhong, Qiong Cao, Lin Ma, Jia Li, and Dacheng Tao. 2023. TriDet:                Hassner (Eds.). Springer Nature Switzerland, Cham, 492–510.
     Temporal Action Detection with Relative Boundary Modeling. 2023 IEEE/CVF
     Conference on Computer Vision and Pattern Recognition (CVPR) (2023), 18857–
     18866. https://api.semanticscholar.org/CorpusID:257495834
[14] Muhammad Shoaib and Ghassan Husnain. 2026. Deep learning-based spatiotem-
     poral action recognition in football using I3D and TSN with pose estimation.
     Biomedical Signal Processing and Control 111 (2026), 108356. doi:10.1016/j.bspc.
     2025.108356
[15] Zheng Shou, Dongang Wang, and Shih-Fu Chang. 2016. Temporal Action Local-
     ization in Untrimmed Videos via Multi-stage CNNs. In 2016 IEEE Conference on
     Computer Vision and Pattern Recognition (CVPR). 1049–1058. doi:10.1109/CVPR.
     2016.119
[16] Khurram Soomro and Amir R. Zamir. 2014. Action Recognition in Realistic Sports
     Videos. Springer International Publishing, Cham, 181–208. doi:10.1007/978-3-
     319-09396-3_9
[17] Mingkang Tang, Zhanyu Wang, Zhenhua LIU, Fengyun Rao, Dian Li, and Xiu
     Li. 2021. CLIP4Caption: CLIP for Video Caption. In Proceedings of the 29th
     ACM International Conference on Multimedia (Virtual Event, China) (MM ’21).
     Association for Computing Machinery, New York, NY, USA, 4858–4862. doi:10.
     1145/3474085.3479207
[18] Gangqiang Wang, Zhaokun Chen, and Wei Jiang. 2025. Spatio-Temporal Graph
     Convolutional Network for Action Recognition in Sports Training. In 2025 3rd
     International Conference on Data Science and Information System (ICDSIS). 1–6.
     doi:10.1109/ICDSIS65355.2025.11071075
[19] Zhuming Wang, Yihao Zheng, Jiarui Li, Yaofei Wu, Yan Huang, Zun Li, Lifang
     Wu, and Liang Wang. 2025. VicKAM: Visual Conceptual Knowledge Guided
     Action Map for Weakly Supervised Group Activity Recognition. In Proceedings
     of the 33rd ACM International Conference on Multimedia (Dublin, Ireland) (MM
     ’25). Association for Computing Machinery, New York, NY, USA, 4542–4551.
     doi:10.1145/3746027.3755496
[20] Jiangning Wei, Bo Yu, Hao Zhang, and Jun Liu. 2023. Skeleton Based Graph
     Convolutional Network Method for Action Recognition in Sports: A Review. In
     2023 8th IEEE International Conference on Network Intelligence and Digital Content
     (IC-NIDC). 66–70. doi:10.1109/IC-NIDC59918.2023.10390711

                                                                                            7
