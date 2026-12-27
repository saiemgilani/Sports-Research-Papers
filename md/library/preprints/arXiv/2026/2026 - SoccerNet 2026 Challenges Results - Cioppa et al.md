<!-- source: library/preprints/arXiv/2026/2026 - SoccerNet 2026 Challenges Results - Cioppa et al.pdf -->
<!-- item: https://arxiv.org/abs/2607.07320 -->
<!-- authors: Anthony Cioppa, Silvio Giancola, Håkan Ardö, Mohamad Dalal, Jan Held, Jérémie Ochin, Jiayuan Rao, Karen Sanchez, Renaud Vandeghen, Artur Xarles, Olivier Barnich, Albert Clapés, Mathieu Delvaux, Sergio Escalera, Bernard Ghanem, Cédric Hons, Antoine Houet, Sotiris Manitsaris, Tom Michel, Pierre Miralles, Thomas B. Moeslund, Mikael Nilsson, Bogdan Stanciulescu, Marc Van Droogenbroeck, Yanfeng Wang, Weidi Xie, Faisal Altawijri, Mohamed Atef, Semen Budennyy, Vasiliy Chelpanov, Puhua Chen, Yixin Chen, Lechao Cheng, Jianling Chu, Ju-Seong Do, Oleg Durygin, Omar Fetouh, Mirco Fuchs, Youssef Ghallab, Falguni Ghosh, Wonjun Heo, Yufeng Hu, Weixuan Huang, Phuong-Linh Huynh-Ha, Matvey Isupov, Yangguang Ji, Siyuan Jiang, Zhenxiang Jiang, Wonyong Jo, Ho-Young Jung, SeongHeon Kang, MinJae Kim, Youngseon Kim, Jakub Komosa, Artem Konshin, Trung-Hoang Le, Jongmin Lee, Lingling Li, Litao Li, Vadim Linkov, Fang Liu, Haoxuan Ma, Shun Makino, Ismail Mathkour, Konstantin Mitin, Mikhail Moiseev, Takumi Nagaya, Yuki Nakamura, Thanh-Khoi Nguyen, Hoang-Phuc Nguyen, Trong-Thuan Nguyen, Christian Orduz, Kwanyong Park, Fabian Perez, Parthsarthi Rawat, SuHyun Rim, Hoover Rueda-Chacón, Atom Scott, Minori Sugimura, Yuyang Sun, Shengeng Tang, Minh-Triet Tran, Ikuma Uchida, Juan Vanegas, Thanh-Nhan Vo, Jiangtao Wang, Yaxiong Wang, Xiaogang Wang, Ruifeng Wang, Rio Watanabe, Jiali Wen, Yongliang Wu, Di Yang, Xu Yang, Zhuo Yang, Xinyu Ye, Yibo Yu, Zihan Zhai, Yu Zhang, Zhenyu Zhao, Zhun Zhong, Yixi Zhou, Xingyu Zhu, Wenbo Zhu, Julian Ziegler -->
<!-- machine conversion from the stored PDF via pdftotext, 2026-12-27; equations, tables and figures are NOT preserved - consult the PDF for those -->

# SoccerNet 2026 Challenges Results

                                                                                                            1

                                            SoccerNet 2026 Challenges Results

                         Anthony Cioppa1⋆ , Silvio Giancola2⋆ , Håkan Ardö3† , Mohamad Dalal4† , Jan
                            Held1,5† , Jérémie Ochin6,7† , Jiayuan Rao8† , Karen Sanchez2† , Renaud
                            Vandeghen1† , Artur Xarles9,10† , Olivier Barnich11‡ , Albert Clapés9,10‡ ,
                            Mathieu Delvaux11‡ , Sergio Escalera9,10,4‡ , Bernard Ghanem2‡ , Cédric
                            Hons11‡ , Antoine Houet11‡ , Sotiris Manitsaris6‡ , Tom Michel11‡ , Pierre
                               Miralles7‡ , Thomas B. Moeslund4,12‡ , Mikael Nilsson13‡ , Bogdan
                          Stanciulescu6‡ , Marc Van Droogenbroeck1‡ , Yanfeng Wang8‡ , Weidi Xie8‡ ,
                        Faisal Altawijri14 , Mohamed Atef15 , Semen Budennyy16 , Vasiliy Chelpanov17 ,
                        Puhua Chen18 , Yixin Chen19 , Lechao Cheng20 , Jianling Chu20 , Ju-Seong Do21 ,
                         Oleg Durygin16 , Omar Fetouh15 , Mirco Fuchs22 , Youssef Ghallab15 , Falguni
                            Ghosh23 , Wonjun Heo24 , Yufeng Hu25 , Weixuan Huang26 , Phuong-Linh
arXiv:2607.07320v1 [cs.CV] 8 Jul 2026




                          Huynh-Ha27 , Matvey Isupov17 , Yangguang Ji28 , Siyuan Jiang20 , Zhenxiang
                        Jiang29 , Wonyong Jo21 , Ho-Young Jung21 , SeongHeon Kang21 , MinJae Kim21 ,
                         Youngseon Kim30 , Jakub Komosa31 , Artem Konshin17 , Trung-Hoang Le27,32 ,
                            Jongmin Lee30 , Lingling Li18 , Litao Li19 , Vadim Linkov16 , Fang Liu18 ,
                           Haoxuan Ma26 , Shun Makino33 , Ismail Mathkour14 , Konstantin Mitin16 ,
                          Mikhail Moiseev17 , Takumi Nagaya34,35 , Yuki Nakamura36,35 , Thanh-Khoi
                           Nguyen27,32 , Hoang-Phuc Nguyen27 , Trong-Thuan Nguyen27,32 , Christian
                          Orduz37 , Kwanyong Park24 , Fabian Perez37 , Parthsarthi Rawat38 , SuHyun
                           Rim21 , Hoover Rueda-Chacón37 , Atom Scott36,39 , Minori Sugimura34,35 ,
                          Yuyang Sun40 , Shengeng Tang20 , Minh-Triet Tran27,32 , Ikuma Uchida34,35 ,
                          Juan Vanegas37 , Thanh-Nhan Vo27,32 , Jiangtao Wang41 , Yaxiong Wang20 ,
                         Xiaogang Wang42 , Ruifeng Wang41 , Rio Watanabe33 , Jiali Wen19 , Yongliang
                          Wu40 , Di Yang41 , Xu Yang40 , Zhuo Yang43 , Xinyu Ye44 , Yibo Yu45 , Zihan
                           Zhai18 , Yu Zhang46 , Zhenyu Zhao18 , Zhun Zhong20 , Yixi Zhou19 , Xingyu
                                           Zhu46,29 , Wenbo Zhu47 , and Julian Ziegler22

                             University of Liège, Liège, Belgium · 2 King Abdullah University of Science and
                                        1

                        Technology, Thuwal, Saudi Arabia · 3 Spiideo, Malmö, Sweden · 4 Aalborg University,
                            Aalborg, Denmark · 5 SpAItial, Munich, Germany · 6 Center for Robotics, Mines
                             Paris, PSL, Paris, France · 7 Footovision, Paris, France · 8 Shanghai Jiao Tong
                               University, Shanghai, China · 9 Universitat de Barcelona, Barcelona, Spain ·
                              10
                                 Computer Vision Center, Cerdanyola del Vallès, Spain · 11 EVS Broadcast
                        Equipment, Liège, Belgium · 12 Pioneer Center for Artificial Intelligence, Copenhagen,
                         Denmark · 13 Lund University, Lund, Sweden · 14 TAHAKOM, Riyadh, Saudi Arabia
                        · 15 Mohamed Bin Zayed University for Artificial Intelligence (MBZUAI), Abu Dhabi,
                              UAE · 16 Sber AI, Moscow, Russia · 17 Salute For Business, Moscow, Russia ·
                           18
                              Intelligent Perception and Image Understanding Lab, Xidian University, Xi’an,
                             China · 19 South China University of Technology, Guangzhou, China · 20 Hefei
                          University of Technology, Hefei, China · 21 Kyungpook National University, Daegu,
                           Republic of Korea · 22 Leipzig University of Applied Sciences, Leipzig, Germany ·
                              23
                                 Friedrich-Alexander University Erlangen-Nuremberg, Erlangen, Germany ·
                         24
                            University of Seoul, Seoul, Republic of Korea · 25 Shenzhen Institute for Advanced
                         Study, University of Electronic Science and Technology of China, Shenzhen, China ·

 26
   Nanjing University, Nanjing, China · 27 University of Science, Ho Chi Minh City,
 Vietnam · 28 Nanyang Technological University, Singapore, Singapore · 29 National
   University of Singapore, Singapore, Singapore · 30 Chung-Ang University, Seoul,
  Republic of Korea · 31 Artificial Intelligence Society Golem, Warsaw University of
 Technology, Warsaw, Poland · 32 Vietnam National University, Ho Chi Minh City,
Vietnam · 33 MIXI Inc, Tokyo, Japan · 34 AllClip, Inc., Tokyo, Japan · 35 University of
Tsukuba, Tsukuba, Japan · 36 Playbox Inc., Tokyo, Japan · 37 Universidad Industrial
de Santander, Bucaramanga, Colombia · 38 GameChanger by Dick’s Sporting Goods,
 MA, USA · 39 Nagoya University, Nagoya, Japan · 40 Southeast University, Nanjing,
China · 41 University of Science and Technology of China, Hefei, China · 42 Southwest
University, Chongqing, China · 43 Peking University, Beijing, China · 44 University of
   North Carolina at Chapel Hill, Chapel Hill, USA · 45 Johns Hopkins University,
     Baltimore, USA · 46 Beijing Freedo Technology Co., Ltd., Beijing, China ·
                  47
                     University of California, Berkeley, Berkeley, USA


        Abstract. The SoccerNet 2026 Challenges constitute the sixth annual
        edition of the SoccerNet open benchmarking effort, dedicated to advanc-
        ing computer vision research in sports video understanding. This year’s
        challenges span five vision-based tasks: (1) Ball Action Anticipation, pre-
        dicting the timing and class of ball-related actions within a short future
        window from a preceding observation window; (2) Player-Centric Ball
        Action Spotting, temporally localizing and classifying ball-related actions
        while assigning each action to the acting player through team affiliation
        and jersey number; (3) Novel View Synthesis, rendering images unob-
        served from camera poses in multi-view football scenes; (4) Spiideo Soc-
        cerNet Synloc, localizing athletes in real-world pitch coordinates from a
        single calibrated static-camera image; and (5) Visual Question Answer-
        ing, answering multiple-choice questions about football broadcasts across
        text, image, and video inputs. For each task, participants were provided
        with annotated data, a unified evaluation protocol, and a public base-
        line. This edition saw broad participation, with 427 teams submitting
        1,129 entries across the five tasks and 28 teams contributing reviewed
        technical reports. This paper describes each task and its evaluation pro-
        tocol, presents the challenge leaderboards, and summarizes the leading
        submissions, with the aim of documenting the current state of each task
        as measured on held-out challenge data.

        Keywords: Sports · Video understanding · Challenges · Spotting · Lo-
        calization · Novel view synthesis · Visual question answering


1     Introduction
Sports video understanding has grown into a well-established area of computer
vision research [28, 71, 105], drawing on athlete segmentation [17, 18], detec-
tion [107], and tracking [66, 68, 89, 100], re-identification [8, 68, 99], pose estima-
tion [54, 63], action recognition [26, 42–45, 56] and spotting [11, 15, 16, 34, 35, 50,
0
    ⋆ Equal contribution. † Task leader. ‡ Task supervisor.

                                                                       SN2026         3

      BAA             PCBAS              NVS               SSS               VQA




Fig. 1: Overview of the challenges. In 2026, the SoccerNet challenges encompass
five vision tasks: (1) Ball Action Anticipation (BAA), focusing on predicting the timing
and class of ball-related actions occurring within a five-second window from a preced-
ing 30-second observation window, (2) Player-Centric Ball Action Spotting (PCBAS),
focusing on temporally localizing and classifying ball-related actions while assigning
each action to the acting player through team affiliation and jersey number, (3) Novel
View Synthesis (NVS), focusing on rendering images from camera poses unobserved
during training in multi-view soccer scenes, (4) Spiideo SoccerNet Synloc (SSS), fo-
cusing on localizing athletes in real-world pitch coordinates from a single calibrated
static-camera image, and (5) Visual Question Answering (VQA), focusing on answer-
ing multiple-choice questions about football broadcasts across text, image, and video.


90, 93, 94, 109, 110], camera calibration [25, 38, 40, 64, 65, 103, 104], and, increas-
ingly, multimodal and vision-language modeling [2, 30, 77–79, 85, 112]. Football
is a particularly demanding sport for these computer vision tasks: broadcasts
contain many small, visually similar players who frequently occlude one another,
the events of interest are brief and sparsely distributed in long untrimmed video,
camera viewpoints change abruptly, and the semantics of the game depend on
tactical context that is not easily observable from pixels [14, 28]. Hence, it is a
great playground to develop models that must combine fine-grained perception
with temporal reasoning.
    Progress on such tasks depends on shared data and evaluation protocols that
make results comparable across methods. The SoccerNet initiative was created in
2018 [32] to provide this foundation for football video understanding: large-scale
annotated datasets released under open licenses for research, public baselines
and development kits, and standardized metrics. Since 2021, these resources
have been accompanied by an annual open challenge [20, 21, 33, 36] in which
academic and industrial teams submit to a common evaluation server, with rank-
ings determined on a private challenge split. The challenge format reduces the
risk of fraudulent or non-reproducible evaluation and lowers the barrier to entry
for teams without large in-house datasets, while the requirement of technical
reports documents the methods behind the leading entries.

1.1   SoccerNet dataset history and related works
Giancola et al . [32] introduced SoccerNet in 2018 to provide a large-scale, openly
available dataset for reproducible research in football video understanding. The
original release contained 500 broadcast games drawn from the six major Eu-
ropean championships (Serie A, La Liga, Premier League, Ligue 1, Bundesliga,

4      A. Cioppa et al.

and Champions League), and defined the task of action spotting for the tem-
poral localization of goals, cards, and substitutions. The dataset has since been
extended through several releases, each adding annotations, modalities, and as-
sociated tasks. Deliège et al . [23] introduced SoccerNet-v2, increasing the action
spotting annotations to 110,458 actions across 17 classes and adding annotations
for camera shots and replays links. The first SoccerNet challenge was organized in
2021 around action spotting and replay grounding. In 2022, Cioppa et al . [14] in-
troduced SoccerNet-v3 and SoccerNet-Tracking [19]. SoccerNet-v3 added multi-
view spatial annotations for players, the ball, field lines, and goal parts, to-
gether with three tasks: pitch localization, camera calibration, and player re-
identification. SoccerNet-Tracking introduced multiple object tracking on single-
view clips, with metadata such as jersey numbers and team affiliations. In 2023,
SoccerNet-Captions [70] added natural language descriptions of broadcast events
for dense video captioning, and SoccerNet-MVFouls [44] added a multi-view
video dataset for foul recognition and characterization. In 2024, the project
released SoccerNet-Depth [60] for monocular depth estimation on team-sports
video, SoccerNet-XFoul [45], a multi-modal dataset of more than 22k video-
question-answer triplets on refereeing decisions„ SoccerNet-Echoes [30] for com-
mentary generation, and SoccerNet-GSR [100] for game state reconstruction from
broadcast video. More recently, SoccerNet released the action anticipation [22],
Spiideo SoccerNet Synloc [6], and group activity recognition [56] datasets and
tasks,
    The results of the previous editions of the SoccerNet challenges have been re-
ported in dedicated challenge papers [20, 21, 33, 36], which this paper continues
for the 2026 edition. Overall, the methods developed through the SoccerNet chal-
lenges have supported many applications such as athlete fatigue assessment [10],
game summarization [29, 69], pass prediction and feasibility analysis [5, 49], 3D
understanding [39], and tactics [76]. Concurrently, several datasets supported the
research community with open-source data such as SoccerDB [55], SoccerReplay-
1988 [78], AthleticPose [101], WorldPose [54], or SoccerTrack [87, 88].

1.2   SoccerNet 2026 challenges overview
The 2026 edition proposed five vision-based tasks, illustrated in Fig. 1: (1) Ball
Action Anticipation, which requires predicting the timing and class of ball-related
actions occurring within a five-second window, given a preceding 30-second ob-
servation window, over 10 action classes [22]; (2) Player-Centric Ball Action
Spotting, which requires temporally localizing and classifying ball-related actions
across 8 classes while also assigning each action to the acting player through
team affiliation (left or right) and jersey number [73]; (3) Novel View Synthesis,
which requires rendering images from camera poses not observed during training
in multi-view soccer scenes; (4) Spiideo SoccerNet Synloc, which requires local-
izing athletes in real-world pitch coordinates from a single calibrated, static-
camera image [6]; and (5) Visual Question Answering, which requires answering
multiple-choice questions about soccer broadcasts [112]. Together, these tasks
cover complementary forms of perception and reasoning.

                                                                   SN2026        5

    Participation in the 2026 edition was substantial. Across the five tasks, 427
teams submitted 1,129 entries, and 28 of the top-teams provided reviewed tech-
nical reports. The leaderboards reported in this paper include only teams that
submitted a reviewed technical report. This restriction omits some entries for
which no report was available, so the reported rankings are not a complete order-
ing of all submissions. In the main paper, we summarize the winning submission
for each task, and the supplementary material collects the technical report sum-
maries of the remaining participating teams, organized by task. The remainder
of the paper details each task in turn.
Contributions. This paper makes the following contributions: (1) it documents
the five 2026 tasks and their evaluation protocols, providing a single reference
for their definitions, datasets, and evaluation scores, (2), it presents the chal-
lenge leaderboards on the held-out challenge splits and summarizes the original
contributions of the leading submissions, identifying the design choices that dis-
tinguished them, (3) it draws together recurring methodological themes across
tasks and notes where performance remains limited, indicating directions where
further progress is most needed.

2     Ball Action Anticipation
2.1   Task description
Introduced in [22], Ball Action Anticipation requires models to observe 30 sec-
onds of video and classify and temporally locate ball-related actions occurring in
the following 5 seconds. The challenge uses the SN-BAA dataset [22], which com-
prises clips extracted from English Football League matches. The public develop-
ment data cover 7 matches, while the final challenge evaluation uses 2 additional
matches with private annotations. Compared with conventional action-detection
settings, BAA is particularly challenging because models must predict unseen
events under partial observability and high uncertainty, with the existence of
multiple plausible future outcomes.

2.2   Evaluation scores
The Ball Action Anticipation task is evaluated using an adaptation of mean
Average Precision (mAP) to the anticipation setting [22], at temporal tolerances
δ ∈ 1, 2, 3, 4, 5, ∞. Finite tolerances assess both action recognition and temporal
localization, while mAP@∞ evaluates only action recognition. Participants are
ranked by mAPavg , the average of the six mAP@δ scores, providing a balanced
measure of recognition and temporal localization.

2.3   Leaderboard
This year, 9 teams participated in the Ball Action Anticipation challenge, sub-
mitting a total of 68 entries, with 5 teams also providing a technical report.
The best submission achieved a mAPavg of 24.08, outperforming the proposed
baseline by 7.32 points. The complete leaderboard can be found in Tab. 1.

6      A. Cioppa et al.


                                                        mAP@δ ↑
Rank Participant             mAPavg ↑ δ =1       2      3       4      5      ∞
1      FAANTRA-WS              24.08     9.02 18.18 23.72 27.92 30.18 31.78
2      alter                   21.36     7.54 16.35 21.57 24.80 26.21 28.14
3      FAANTRA-TS              21.14     9.21 16.61 21.38 23.92 25.51 27.32
       Baseline [22]           16.76     5.70 13.00 16.30 19.18 21.02 22.86
4      Sarthi-GameChanger      16.49     5.48 12.17 15.79 18.65 20.93 24.38
5      VLM-TCF                 15.27     5.25 10.89 15.34 17.90 19.23 20.73
Table 1: Ball Action Anticipation. The main evaluation metric, mAPavg , is high-
lighted in bold, as are the best results for each metric. We report only teams with
submitted and reviewed technical reports, and their summary can be found in the
Supplementary Material or Sec. 2.4 for the winning team.

2.4   Winner
FAANTRA-WS: Two-Phase Warm-Started FAANTRA with Temporal
Calibration for SoccerNet Ball Action Anticipation
Weixuan Huang (231220091@smail.nju.edu.cn)
FAANTRA-WS adapts the official FAANTRA baseline for SoccerNet Ball
Action Anticipation [22] using high-resolution temporal modeling and
validation-calibrated inference. Training uses 448p frames, 64-frame clips, and
a 0.5/0.5 observation-prediction split. The main model uses a RegNetY-GSF
backbone and a FUTR-style transformer with eight action queries, trained with
a two-phase warm-start recipe: 30 epochs from ImageNet-pretrained weights
followed by 30 epochs initialized from the full phase-one checkpoint. Class-
weighted classification and segmentation losses, ℓ1 offset regression, actionness
supervision, and a reduced EOS weight improve rare-class performance. At
inference, RegNetY-008 and RegNetY-006 checkpoints are combined through
asymmetric logit ensembling, followed by class-wise temporal shifts, and a 10−3
confidence threshold with empty-clip rescue. The resulting system ranked first
place with a challenge mAPavg of 24.08.

2.5   Results
The first SoccerNet Ball Action Anticipation challenge extends action detection
to the more demanding task of predicting actions within an unobserved future
window. This setting introduces partial observability and increased uncertainty,
as multiple future action sequences may be plausible from the same observed
context.
    Most submissions build on the FAANTRA baseline [22], which uses a stan-
dard transformer encoder-decoder with learnable action queries to predict future
action classes and timings, trained through sequential query matching and an
auxiliary context-segmentation loss. Several methods improved the representa-
tion of the observed visual context by increasing the input frame resolution
from 224p to 448p or 720p, or by using larger spatial backbones to capture
finer-grained visual cues. The resulting richer contextual representations proved

                                                                     SN2026        7

beneficial for anticipating actions in the subsequent unobserved interval. Some
participants also moved beyond single-model inference by fusing predictions from
multiple experts trained with different resolutions or backbone capacities, help-
ing account for the uncertainty inherent in the task and the presence of multiple
plausible future outcomes. One method further modeled temporal uncertainty
using soft Gaussian targets for action timestamps. Training improvements in-
cluded a two-stage strategy with increased model capacity in the second stage,
exponential moving averages of the model weights to stabilize optimization, and
replacing sequential query matching with Hungarian matching to allow greater
flexibility in assigning roles to individual queries. VLM-TCF followed the most
distinct approach, extracting tactical context with a vision-language model and
providing it to FAANTRA for future action anticipation.
    Overall, the challenge results highlight the importance of richer contextual
representations, complementary model ensembles, and training strategies that
explicitly account for the uncertainty of future actions.


3     Player-Centric Ball Action Spotting
3.1   Task description
Player-centric ball action spotting (PCBAS) extends the spotting tasks intro-
duced in [20, 21, 36]. Participants must identify and temporally localize actions
while determining both the team affiliation and jersey number of the acting
player. The benchmark considers eight action classes: Drive, Pass, Cross, Shot,
Header, Throw-in, Tackle, and Block, where each action is annotated at a single
temporal point corresponding to the moment it occurs. The challenge is built
upon the FOOTPASS dataset [73]. All annotated actions are retained, includ-
ing those occurring during replay segments or close-up shots, making the task
particularly challenging under realistic broadcast conditions.

3.2   Evaluation scores
The task is evaluated using the macro F1-score in a low-confidence, high-recall
regime, following [73]. Predictions with confidence below τ = 0.15 are discarded.
A prediction is considered a true positive if it falls within ±12 frames of a ground-
truth annotation and its action class, team affiliation, and jersey number all
match the corresponding ground-truth labels. The final score is the average of
the class-wise F1-scores over all foreground action classes.

3.3   Leaderboard
This year, 6 teams participated in the PCBAS challenge, submitting a total
of 124 submissions. The best submission achieved a macro F1@0.15 of 58.94,
outperforming the proposed baseline, based on Track-Aware Action Detection
(TAAD) [91] and Denoising Sequence Transduction Model (DST) [72], by 12.5
points. The complete leaderboard can be found in Tab. 2.

8        A. Cioppa et al.


    Rank    Participant                                      Macro F1@0.15 ↑
    1       FSITAHAKOM      PCBAS-1
                                                                          58.94
    2       AISATSANZPCBAS-2                                               56.40
    3       TeamKISTPCBAS-3                                                55.69
    4       UniBW Munich VISPCBAS-4                                        50.35
            Baseline                                                       46.41
    5       WRF32010PCBAS-5                                                46.06
    6       Sarthi-GameChangerPCBAS-6                                      44.63
Table 2: Player-Centric Ball Action Spotting. The main evaluation metric, Macro
F1@0.15, is highlighted in bold, and higher values indicate better performance. We
report only teams with submitted and reviewed technical reports, and their summary
can be found in the Supplementary Material or Sec. 3.4 for the winning team.

3.4     Winner

PCBAS-1
PAVE - Per-player Attention with agreement-based Voting Ensemble
Faisal Altawijri and Ismail Mathkour (faltawijri@tahakom.com, imathk-
our@tahakom.com)
PAVE is a Per-player Attention and Voting Ensemble method. The main
contribution is to strengthen both temporal modeling and model agreement
within the TAAD–DST framework. For TAAD, a temporal transformer is
added on top of ROI-aligned X3D player features, allowing each player tracklet
to be classified with frame-level temporal context. Optimization, scheduling,
class weighting, and the number of sampled tracklets are also returned. For
DST, the flat role-vector encoding is replaced with per-player attention over
the 26 role slots. The strongest variants first model spatial relations between
players at each frame, then model each player’s temporal evolution; one parallel
spatial-temporal variant is included to increase ensemble diversity. The final
PAVE submission combines four independently trained variants with different
capacities and attention configurations using weighted event fusion. Agreement
filtering suppresses single-model false positives, while a tackle-specific exception
preserves recall for the rarest class. PAVE obtains 58.94 Macro-F1 and ranks
first.

3.5     Results
Compared to previous SoccerNet action spotting tasks, PCBAS is substantially
more challenging because actions must be localized and associated with individ-
ual players despite ambiguous visual evidence, occlusions, and off-screen events.
    Participating teams explored a wide range of approaches. Several methods
improved the baseline components (TAAD [91] and DST [72]) through enhanced
temporal modeling, alternative visual backbones, and improved player interac-
tion modeling in the game-state encoder. Other approaches shifted the focus
toward game-state reasoning and explicit ball tracking, treating tactical infor-
mation and player-ball interactions as primary cues while using visual features

                                                                   SN2026        9

as complementary information. Some methods also adopted fully player-centric
formulations, performing long-range temporal modeling independently for each
player track using both visual and tactical features.
    Two recurring themes emerged across submissions: ball tracking for extract-
ing ball-centered visual features and player-ball interaction cues, and hand-
crafted tactical features derived from the provided game-state information. As
observed across previous SoccerNet challenges, substantial gains were also ob-
tained through improved training strategies, class-imbalance mitigation, model
ensembling, confidence calibration, and dedicated post-processing.
    Nevertheless, the Tackle class remained particularly challenging for all par-
ticipants. As the rarest action category in the dataset and one of the most fre-
quently affected by occlusions, it consistently achieved the lowest performance
across submissions. These results suggest that further progress will require meth-
ods that better handle gaps in player tracklets, maintain player identities through
occlusions, and exploit broader game context when visual evidence is ambiguous
or entirely missing.


4     Novel View Synthesis

4.1   Task description

Novel view synthesis aims to render images of a scene from previously unseen
viewpoints, given a set of posed input images. The task requires reconstructing
both the scene geometry and appearance well enough to produce photorealistic
views from novel camera poses. For the task, we created a synthetic dataset with
Blender based on real soccer broadcast footage. We inferred the player position
using inverse kinematics based on the 3D joint data derived from real-world
player coordinates with manual correction when necessary. The training set for
each scene consists of approximately 420 images rendered at 4K resolution and
downsampled versions at lower resolutions. In addition to the images, we provide
the corresponding ground-truth camera parameters in COLMAP format [86], as
well as an initial point cloud inferred from the training views.


4.2   Evaluation scores

We evaluate the different methods using the following scores: PSNR, SSIM
and LPIPS but only the PSNR is used for ranking following common prac-
tice.Regarding PSNR, it may favor Gaussian primitives [57, 58] rather than
sharper primitives [46–48] for complex high-frequency regions, which can repre-
sent most of the scene with the grass pitch in close-up views. In contrast, the
SSIM and LPIPS scores are better aligned with human perception for image
quality. In that regard, the best ranking team has been able to improve both
baselines of 3DGS [57] and Triangle Splatting [47] by more than +3 PSNR, but
was unable to improve LPIPS compared to Triangle Splatting. Compared to
traditional benchmarks used in for the task of novel view synthesis [9, 59] which

10     A. Cioppa et al.

provide the camera poses and ground-truth images for both training and evalu-
ation, our benchmark only provides the camera poses without the ground-truth
images for the evaluation (challenge) set. This approach limits overfitting.


4.3   Leaderboard

This year, 65 teams participated in the novel view synthesis challenge, submitting
a total of 95 submissions, with 4 teams also providing a technical report. The
best submission achieved a PSNR of 29.89, outperforming the proposed baseline
by 3.15 points. The complete leaderboard can be found in Tab. 3.


                         Method             PSNR ↑ SSIM ↑ LPIPS ↓
                  Sarthi-GameChanger          29.89 0.791 0.388
                      Ju-Seong Do             28.94  0.785   0.364
              Hands-On-Computer-Vision 28.54         0.778   0.380
                           noual              28.20  0.762   0.407
                     Baseline (3DGS)          26.74  0.751   0.410
              Baseline (Triangle Splatting) 26.43    0.757 0.359
Table 3: Novel View Synthesis. The main evaluation score, PSNR, is highlighted
in bold. Best performances are also shown in bold. Only the teams who provided a
reviewed technical reports are reported and their summary can be found in Supple-
mentary Material or Sec. 4.4 for the winning team.




4.4   Winner

NVS-1
DENSER - Depth-Guided Ensemble with Staged EFA-GS Reconstruction for
Soccer Novel View Synthesis
Parthsarthi Rawat (sarthi.rawat@gc.com)
DENSER is a Depth-guided ENsemble with Staged EFA-GS Reconstruction
for soccer novel view synthesis. The SoccerNet-NVS challenge [95] exposes a
critical distribution mismatch: ground-level broadcast cameras constitute 59%
of evaluation views yet under 2% of training cameras, causing standard methods
such as 3DGS [57] and Triangle Splatting [47] to underfit these views and pro-
duce visible artifacts. DENSER extends EFA-GS [108], an alias-free Gaussian
splatting method built on camera-height-based loss weighting that assigns up
to 5× weight to ground-level views, (2) scale-and-shift-invariant depth supervi-
sion from Depth-Anything-V2 [113, 114] to regularize geometry in textureless
regions, and (3) a three-model pixel-average ensemble whose members diverge
from a shared 90k-iteration checkpoint by varying training length and Gaussian
scale clamping. On five held-out challenge scenes, DENSER achieves a mean
PSNR of 29.89 dB, SSIM of 0.791, and LPIPS of 0.366, ranking first overall.

                                                                     SN2026       11

4.5   Results

For this first edition of the Novel View Synthesis challenge, the dataset was
designed to make the task accessible to participants with limited prior experi-
ence in this field. Although the training split contains a dense set of viewpoints,
the cameras are placed at locations that remain plausible for broadcast produc-
tion. The objective is therefore to reconstruct the scene accurately enough to
synthesize unseen and interesting viewpoints, which makes novel view synthesis
for soccer both appealing and technically challenging. We provide two baselines
based on splatting strategies, 3D Gaussian Splatting (3DGS) [57] and Trian-
gle Splatting [47]. The leaderboard in Tab. 3 shows that the best submission
reaches 29.89 PSNR, improving over the 3DGS baseline by 3.15 dB and over
the Triangle Splatting baseline by 3.46 dB, while Triangle Splatting remains the
best method according to LPIPS. The second-ranked submission first densifies
the sparse COLMAP point cloud [86] using GaussianPro [13], before training
an antialiased 3DGS model with longer and scene-specific optimization sched-
ules. The remaining technical reports explore complementary directions, such as
combining depth-regularized 3DGS, view-dependent appearance correction, and
a heterogeneous ensemble in which Triangle Splatting is used more selectively for
players and the ball. Finally, the report of the last team argues for 2D Gaussian
Splatting [52] as a domain-specific representation for soccer, motivated by the
planar structure of the pitch.


5     Spiideo SoccerNet Synloc

5.1   Task description

A novel athlete detection and localization task, is introduced, shifting analytics
inputs from classical SoccerNet broadcast to static cameras. This task aims to
detect and locate athletes on the pitch. Utilizing static cameras eliminates frame-
by-frame camera estimation and captures the entire pitch for the entire game.
However, it necessitates high-resolution (4K) cameras, leaving distant athletes
challenging to handle. Specifically, given an image from a static camera covering
half a pitch and its calibration, the objective is to localize each athlete via their
pelvis projection onto the ground plane.


5.2   Evaluation scores

The primary evaluation metric is mAP-LocSim [6], an average precision metric
that uses LocSim to determine correct detections. It is based on the distance d
between the predicted and ground-truth positions in real-world pitch coordinates
                        d2
and defined as eln 0.05 τ 2 , where the distance tolerance τ is set to 1 m. This
metric increases with both detection and localization accuracy, but it is difficult
to intuitively interpret in absolute terms. To address that, frame accuracy is
also introduced. It evaluates the percentage of images with perfect predictions,

12      A. Cioppa et al.


Rank        Participant                      mAP-LocSim             FrameAccuracy
  1         SELabSoccer    SSS-1
                                                      97.67                   81.91
  2         PitchSeerSSS-2                             94.95                  59.17
  3         FC AllClip ResearchSSS-3                   94.70                 82.79
  4         Sarthi-GameChangerSSS-4                    94.05                  75.92
  5         JuMiLeSSS-5                                89.15                  71.66
            (Baseline)                                 77.30                  33.74
  6         linux godfatherSSS-6                       66.92                  26.52
Table 4: Spiideo SoccerNet Synloc. The main metric (mAP-LocSim) and best per-
formances are bolded. Only teams submitting reviewed technical reports are included.
Team summaries are available in the Supplementary Material, with the winning team
detailed in Sec. 5.4.




that is, zero false positives or negatives and all players correctly detected. A
correct detection is defined by a LocSim below 0.5, corresponding to a 0.48-
meter distance. Note that evaluation occurs exclusively in pitch coordinates,
permitting any image-space athlete representation to be used.


5.3    Leaderboard

This year, 88 teams contributed 171 submissions to the Spiideo SoccerNet synloc
challenge. The top submission achieved a 97.67 mAP-LocSim, outperforming the
baseline by 20 points. Tab. 4 presents the complete leaderboard.


5.4    Winner

SSS-1
Boundary-Aware Adaptive Tiling and Geometric Keypoint Coupling for Metric
Athlete Localization
Thanh-Khoi Nguyen, Hoang-Phuc Nguyen, Phuong-Linh Huynh-Ha, and Minh-
Triet Tran (23120009@student.hcmus.edu.vn, nhphuc222@apcs.fitus.edu.vn, hh-
plinh22@apcs.fitus.edu.vn, tmtriet@fit.hcmus.edu.vn)
The method is based on a top-down framework for metric-scale athlete local-
ization from single calibrated broadcast frames. The pipeline addresses extreme
scale disparities through Boundary-Aware Adaptive Tiling, which dynamically
expands fixed-grid crops based on coarse YOLO26-Large detections to guaran-
tee full object containment [1, 84]. For precise localization, we adapt RTMPose-
X [53] into a two-keypoint estimator predicting only the pelvis and its ground
projection. We re-dimension the SimCC head and contract the Gated Attention
Unit to operate exclusively on this pair, enforcing their physical coupling under
perspective foreshortening. Finally, deterministic ray casting intersects the 2D
ground-projection points with the pitch plane, directly lifting predictions into
metric world coordinates without learnable height assumptions. Our method

                                                                   SN2026       13

achieves state-of-the-art performance, ranking first on the challenge leaderboard
with a LocSim score of 97.67 on the private test set.


5.5   Results

Detecting small athletes required adapting standard techniques to better uti-
lize the high resolution inputs. All teams employed baseline detectors: YOLO26
[84] (SSS-1, SSS-2, SSS-4, SSS-5), RF-DETR [82] (SSS-3), or YOLOX-Pose [67]
(SSS-6). Some utilized auxiliary pose estimators—RTMPose-X [53] (SSS-1) or
ViTPose [111] (SSS-2, SSS-3)—to regress a two-point model (the pelvis and its
ground-plane projection). This image-space position was then mapped to the
ground plane via the provided camera calibration.
    High-resolution processing techniques varied. Tiling was applied adaptively
(SSS-1, detailed above) and non-adaptively (SSS-3), with the latter requiring
specific NMS techniques to merge duplicate detections of players split across
tiles. SSS-4 executed the detector twice—first globally, then on resolution-scaled
player crops—enabling subpixel accuracy for distant athletes by upsampling.
Finally, SSS-5 retrained their detector at a higher input resolution.
    Custom training losses also improved performance. As evaluation occurs in
pitch-space, incorporating a world-coordinate Huber Loss (SSS-2) or directly
optimizing the LocSim metric (SSS-4) proved beneficial. Standard pixel-based
losses suboptimally allocate model capacity, whereas these custom losses priori-
tize the precise localization of small, distant athletes over large, proximate ones
(where equivalent pixel-space errors yield significantly larger real-world coordi-
nate errors). Similar prioritization was achieved via adaptive sample reweighting
(SSS-4), assigning higher weights to small or poorly detected players.
    Furthermore, the provided camera calibration imposes geometric constraints
on the image-space relationship between the pelvis and its ground-plane pro-
jection. SSS-5 leveraged this by introducing a deviation-penalizing loss during
training and enforcing the constraint during post-processing.


6     Visual Question Answering

6.1   Task description

Visual question answering (VQA) evaluates whether a model can answer natural-
language questions from visual evidence [4]. The SoccerNet 2026 VQA challenge
extends this setting to soccer understanding, where questions may require broad-
cast perception, temporal localization, match context, and domain knowledge.
The task is based on SoccerAgent and SoccerBench [77], with one additional
game-state image QA category. Each sample provides a question, four candidate
answers, and, when needed, an associated image or video; participants submit
one option identifier among O1, O2, O3, and O4.
   The benchmark covers 14 categories across text, image, and video. Text
questions focus on background knowledge and match situations. Image

14     A. Cioppa et al.

questions cover camera views, player identity, jersey numbers, scoreboards,
and game-state counting. Video questions cover camera switching, replay
grounding, action classification, commentary, jersey color reasoning, and
multi-view foul recognition. These tasks reuse SoccerBench/SoccerWiki [77],
SoccerReplay-1988 [78], MatchTime [79], SoccerNet-v2 [23], SoccerNet-
v3/Jersey Number [14], SoccerNet-Caption [70], SoccerNet-XFoul [45], and
SoccerNet Game State Reconstruction [100]. The public train and validation
splits are derived from SoccerBench, while the hidden test and challenge splits
are released through the SoccerNet VQA 2026 benchmark [96].

6.2   Evaluation scores
The challenge is evaluated by answer accuracy. For the 500-question challenge
split, the score is the percentage of questions for which the submitted option
matches the ground truth:

                            \mathrm {Accuracy} = \frac {\#\mathrm {Correct}}{500} \times 100\%.    (1)


6.3   Leaderboard
This year, the visual question answering challenge received 76 submissions, and
8 teams submitted technical reports. The best reported submission achieved
an accuracy of 98.0% on the 500-question challenge split. The leaderboard for
teams with submitted reports can be found in Tab. 5; a random-choice reference
is included for context.

6.4   Winner

VQA-1
Frontier VLMs are Strong Zero-Shot Soccer Video Reasoners with Proper


                    Rank Participant                                     Accuracy (%) ↑
                      1     vitomeme                                                 98.0
                      2     Sarthi-GameChanger                                       96.0
                      3     fkasNeverwinhh                                           95.0
                      4     MIXI × Playbox                                           90.0
                     11     vtnhan                                                   87.0
                     12     nujnow                                                   86.0
                     16     ysKim                                                    85.0
                     34     arthur_g                                                 59.0
                      –     Random                                                   25.0
Table 5: Visual Question Answering. The main evaluation score is accuracy. Best
performance is highlighted in bold. Only teams that submitted technical reports are
reported.

                                                                   SN2026       15

Elicitation
Xingyu Zhu, Yu Zhang, Wenwu He, Yuyang Sun, Haoxuan Ma, Yongliang
Wu, Xiaogang Wang, Xinyu Ye, Zhenxiang Jiang, Yangguang Ji, and
Wenbo Zhu, Xu Yang (xingyu.zhu@nus.edu.sg, zhangyu@freedotech.com,
hewenwu@freedotech.com, neilyysun@gmail.com, hunterwrynn@gmail.com,
yongliang0223@gmail.com, wangxiaogang@swu.edu.cn, xinyuye@cs.unc.edu,
zhenxiang.jiang@u.nus.edu, yji011@e.ntu.edu.sg, wenbo_zhu@berkeley.edu,
xuyang_palm@seu.edu.cn)
The method is a task-routed VLM elicitation system for SoccerNet VQA,
built on the principle that frontier VLMs already possess strong multimodal
perception and reasoning abilities, but require task-specific scaffolding to
unlock them reliably. The pipeline routes each question to one of four elicitation
paradigms: knowledge grounding, visual prompting, reasoning decomposition,
and temporal understanding. For factual questions, structured match metadata,
event timelines, web-grounded evidence, and task taxonomies are injected
into the context. For spatially demanding tasks, images are augmented with
visual prompts such as numbered player boxes and structured person lists. For
ambiguous reasoning tasks, observation is separated from judgment through
multi-round prompting and database-backed reference anchors. For temporal
questions, frame sampling density is adapted according to video duration and
coarse-to-fine analysis is performed when necessary. Using Gemini-3.1-Pro
as the unified reasoning engine, the method achieves 97.6% accuracy on the
500-question test set.


6.5   Results

The submitted reports show that the strongest VQA systems did not rely on a
single direct prompting strategy. Instead, they routed questions by task type
and constructed targeted evidence before selecting an option. The winning team
used Gemini as a unified reasoning backbone [31], while Sarthi-GameChanger
built a Claude-based specialist-agent pipeline [3]; fkasNeverwinhh trained a
Qwen3-VL-based multi-expert system with LoRA adaptation [7, 51]. Across
these approaches, structured context from SoccerAgent/SoccerWiki [77],
SoccerReplay-1988 [78], and SoccerNet-Caption [70] was repeatedly used to turn
knowledge-heavy and commentary-related questions into retrieval-grounded
reasoning rather than open-ended recall.
    The reports also indicate that task-specific visual tools were critical for the
harder image and video categories. Several teams refined SoccerAgent-style tool
chains by adding person detection and visual prompts [81], face or identity
matching [24], pose-guided jersey-number crops [111], CLIP-style retrieval [75],
and player segmentation [80]. These choices particularly helped with jersey num-
bers, player/background-knowledge image QA, game-state counting, and replay
or foul-related video questions. Remaining errors were concentrated in cases with
small or occluded players, ambiguous broadcast viewpoints, noisy entity linking,
and temporal evidence that appears only briefly. Overall, the challenge suggests

16     A. Cioppa et al.

that soccer VQA is best handled by combining strong general VLMs with soccer-
specific retrieval and lightweight task-specialized perception modules.


7    Conclusion
This paper reported the outcome of the SoccerNet 2026 challenges, the sixth
annual edition of the benchmark, covering five vision-based tasks: Ball Action
Anticipation, Player-Centric Ball Action Spotting, Novel View Synthesis, Spiideo
SoccerNet Synloc, and Visual Question Answering. For each task, we described
the data and evaluation protocol, reported the leaderboard on the held-out chal-
lenge split, and summarized the leading submissions, all of which improved over
the provided baselines. Recurring gains came from higher input resolution, larger
or ensembled models, careful calibration, and the explicit use of domain structure
such as camera geometry and tactical features. By continuing to release open
datasets, standardized protocols, and public baselines, the SoccerNet challenges
aim to support reproducible benchmarking in sports video understanding, and
we intend to maintain and extend this effort in future editions.

                            Bibliography


[1] Akyon, F.C., Onur Altinuc, S., Temizel, A.: Slicing aided hyper infer-
    ence and fine-tuning for small object detection. In: IEEE Int. Conf. Im-
    age Process. (ICIP). pp. 966–970. IEEE, Bordeaux, France (Oct 2022).
    https://doi.org/10.1109/icip46576.2022.9897990 12, 35
[2] Andrews, P., Nordberg, O.E., Zubicueta Portales, S., Borch, N., Guribye,
    F., Fujita, K., Fjeld, M.: AiCommentator: A multimodal conversational
    agent for embedded visualization in football viewing. In: Int. Conf. Intell.
    User Interfaces. pp. 14–34. ACM, Greenville, SC, USA (Mar 2024). https:
    //doi.org/10.1145/3640543.3645197 3
[3] Anthropic: Claude Sonnet. https://www.anthropic.com/claude/sonnet
    (2025) 15, 38
[4] Antol, S., Agrawal, A., Lu, J., Mitchell, M., Batra, D., Zitnick, C.L.,
    Parikh, D.: VQA: Visual question answering. In: IEEE Int. Conf. Com-
    put. Vis. (ICCV). pp. 2425–2433. IEEE, Santiago, Chile (Dec 2015).
    https://doi.org/10.1109/iccv.2015.279 13
[5] Arbués Sangüesa, A., Martín, A., Fernández, J., Ballester, C., Haro, G.:
    Using player’s body-orientation to model pass feasibility in soccer. In:
    IEEE/CVF Conf. Comput. Vis. Pattern Recognit. Work. (CVPRW). pp.
    3875–3884. IEEE, Seattle, WA, USA (Jun 2020). https://doi.org/10.
    1109/cvprw50498.2020.00451 4
[6] Ardö, H., Nilsson, M., Cioppa, A., Magera, F., Giancola, S., Liu, H.,
    Ghanem, B., Van Droogenbroeck, M.: Spiideo SoccerNet SynLoc: Sin-
    gle frame world coordinate athlete detection and localization with syn-
    thetic data. In: Int. Jt. Conf. Comput. Vis. Imaging Comput. Graph. The-
    ory Appl. vol. 2, pp. 278–285. SCITEPRESS - Science and Technology
    Publications, Porto, Portugal (Feb 2025). https://doi.org/10.5220/
    0013108200003912 4, 11, 35, 36, 37
[7] Bai, S., Cai, Y., Chen, R., Chen, K., Chen, X., Cheng, Z., Deng, L., Ding,
    W., Gao, C., Ge, C., Ge, W., Guo, Z., Huang, Q., Huang, J., Huang, F.,
    Hui, B., Jiang, S., Li, Z., Li, M., Li, M., Li, K., Lin, Z., Lin, J., Liu, X.,
    Liu, J., Liu, C., Liu, Y., Liu, D., Liu, S., Lu, D., Luo, R., Lv, C., Men,
    R., Meng, L., Ren, X., Ren, X., Song, S., Sun, Y., Tang, J., Tu, J., Wan,
    J., Wang, P., Wang, P., Wang, Q., Wang, Y., Xie, T., Xu, Y., Xu, H.,
    Xu, J., Yang, Z., Yang, M., Yang, J., Yang, A., Yu, B., Zhang, F., Zhang,
    H., Zhang, X., Zheng, B., Zhong, H., Zhou, J., Zhou, F., Zhou, J., Zhu,
    Y., Zhu, K.: Qwen3-VL technical report. arXiv abs/2511.21631 (2025).
    https://doi.org/10.48550/arXiv.2511.21631 15
[8] Balaji, B., Bright, J., Prakash, H., Chen, Y., Clausi, D.A., Zelek, J.: Jer-
    sey number recognition using keyframe identification from low-resolution
    broadcast videos. In: Int. ACM Work. Multimedia Content Anal. Sports
    (MMSports). pp. 123–130. ACM, Ottawa, Ontario, Can. (Oct 2023).
    https://doi.org/10.1145/3606038.3616162 2

18     A. Cioppa et al.

  [9] Barron, J.T., Mildenhall, B., Verbin, D., Srinivasan, P.P., Hedman,
      P.: Mip-NeRF 360: Unbounded anti-aliased neural radiance fields. In:
      IEEE/CVF Conf. Comput. Vis. Pattern Recognit. (CVPR). pp. 5460–
      5469. IEEE, New Orleans, LA, USA (Jun 2022). https://doi.org/10.
      1109/cvpr52688.2022.00539 9
 [10] Bou, X., Correger, N., Cloots, A., Gavage, C., Giancola, S., Schwartz,
      C., Delvaux, F., Cloots, R., Van Droogenbroeck, M., Cioppa, A.: Towards
      athlete fatigue assessment from association football videos. In: IEEE/CVF
      Conf. Comput. Vis. Pattern Recognit. Work. (CVPRW). pp. 1–13. IEEE,
      Denver, CO, USA (Jun 2026) 4
 [11] Cabado, B., Cioppa, A., Giancola, S., Villa, A., Guijarro-Berdiñas, B.,
      Padrón, E.J., Ghanem, B., Van Droogenbroeck, M.: Beyond the Pre-
      mier: Assessing action spotting transfer capability across diverse domains.
      In: IEEE/CVF Conf. Comput. Vis. Pattern Recognit. Work. (CVPRW).
      vol. 27, pp. 3386–3398. IEEE, Seattle, WA, USA (Jun 2024). https:
      //doi.org/10.1109/cvprw63382.2024.00343 2
 [12] Carion, N., Gustafson, L., Hu, Y.T., Debnath, S., Hu, R., Suris, D., Ryali,
      C., Alwala, K.V., Khedr, H., Huang, A., Lei, J., Ma, T., Guo, B., Kalla, A.,
      Marks, M., Greer, J., Wang, M., Sun, P., Rädle, R., Afouras, T., Mavroudi,
      E., Xu, K., Wu, T.H., Zhou, Y., Momeni, L., Hazra, R., Ding, S., Vaze,
      S., Porcher, F., Li, F., Li, S., Kamath, A., Cheng, H.K., Dollár, P., Ravi,
      N., Saenko, K., Zhang, P., Feichtenhofer, C.: SAM 3: Segment anything
      with concepts. In: Int. Conf. Learn. Represent. (ICLR). pp. 1–78. Rio De
      Janeiro, Braz. (Apr 2026) 35
 [13] Cheng, K., Long, X., Yang, K., Yao, Y., Yin, W., Ma, Y., Wang, W., Chen,
      X.: GaussianPro: 3D Gaussian splatting with progressive propagation. In:
      Int. Conf. Mach. Learn. (ICML). Proc. Mach. Learn. Res., vol. 235, pp.
      123–8140. ML Res. Press (2024) 11, 34
 [14] Cioppa, A., Deliège, A., Giancola, S., Ghanem, B., Van Droogenbroeck,
      M.: Scaling up SoccerNet with multi-view spatial localization and re-
      identification. Sci. Data 9(1), 1–9 (Jun 2022). https://doi.org/10.
      1038/s41597-022-01469-1 3, 4, 14
 [15] Cioppa, A., Deliège, A., Giancola, S., Ghanem, B., Van Droogenbroeck,
      M., Gade, R., Moeslund, T.B.: A context-aware loss function for action
      spotting in soccer videos. In: IEEE/CVF Conf. Comput. Vis. Pattern
      Recognit. (CVPR). pp. 13123–13133. IEEE, Seattle, WA, USA (Jun 2020).
      https://doi.org/10.1109/cvpr42600.2020.01314 2
 [16] Cioppa, A., Deliège, A., Giancola, S., Magera, F., Barnich, O., Ghanem,
      B., Van Droogenbroeck, M.: Camera calibration and player localization in
      SoccerNet-v2 and investigation of their representations for action spotting.
      In: IEEE Int. Conf. Comput. Vis. Pattern Recognit. Work. (CVPRW),
      CVsports. pp. 4532–4541. Nashville, TN, USA (Jun 2021). https://doi.
      org/10.1109/CVPRW53098.2021.00511 2
 [17] Cioppa, A., Deliège, A., Istasse, M., De Vleeschouwer, C., Van Droogen-
      broeck, M.: ARTHuS: Adaptive real-time human segmentation in sports
      through online distillation. In: IEEE Int. Conf. Comput. Vis. Pattern

                                                                   SN2026       19

     Recognit. Work. (CVPRW), CVsports. pp. 2505–2514. IEEE, Long Beach,
     CA, USA (Jun 2019). https://doi.org/10.1109/cvprw.2019.00306 2
[18] Cioppa, A., Deliège, A., Van Droogenbroeck, M.: A bottom-up approach
     based on semantics for the interpretation of the main camera stream in
     soccer games. In: IEEE Int. Conf. Comput. Vis. Pattern Recognit. Work.
     (CVPRW), CVsports. pp. 1846–1855. Salt Lake City, UT, USA (Jun 2018).
     https://doi.org/10.1109/CVPRW.2018.00229 2
[19] Cioppa, A., Giancola, S., Deliège, A., Kang, L., Zhou, X., Cheng, Z.,
     Ghanem, B., Van Droogenbroeck, M.: SoccerNet-tracking: Multiple ob-
     ject tracking dataset and benchmark in soccer videos. In: IEEE Int. Conf.
     Comput. Vis. Pattern Recognit. Work. (CVPRW), CVsports. pp. 3490–
     3501. IEEE, New Orleans, LA, USA (Jun 2022). https://doi.org/10.
     1109/cvprw56347.2022.00393 4
[20] Cioppa, A., Giancola, S., Somers, V., Joos, V., Magera, F., Held, J.,
     Ghasemzadeh, S.A., Zhou, X., Seweryn, K., Kowalczyk, M., Mróz, Z.,
     Łukasik, S., Hałoń, M., Mkhallati, H., Deliège, A., Hinojosa, C., Sanchez,
     K., Mansourian, A.M., Miralles, P., Barnich, O., De Vleeschouwer, C.,
     Alahi, A., Ghanem, B., Van Droogenbroeck, M., Gorski, A., Clapés, A.,
     Boiarov, A., Afanasiev, A., Xarles, A., Scott, A., Lim, B., Yeung, C., Gon-
     zalez, C., Rüfenacht, D., Pacilio, E., Deuser, F., Altawijri, F.S., Cachón,
     F., Kim, H., Wang, H., Choe, H., Kim, H.J., Kim, I.M., Kang, J.M., Tur-
     sunboev, J., Yang, J., Hong, J., Lee, J., Zhang, J., Lee, J., Zhang, K., Ha-
     bel, K., Jiao, L., Li, L., Gutiérrez-Pérez, M., Ortega, M., Li, M., Lopatto,
     M., Kasatkin, N., Nemtsev, N., Oswald, N., Udin, O., Kononov, P., Geng,
     P., Alotaibi, S.G., Kim, S., Ulasen, S., Escalera, S., Zhang, S., Yang, S.,
     Moon, S., Moeslund, T.B., Shandyba, V., Golovkin, V., Dai, W., Chung,
     W., Liu, X., Zhu, Y., Kim, Y., Li, Y., Yang, Y., Xiao, Y., Cheng, Z.,
     Li, Z.: SoccerNet 2024 challenges results. arXiv abs/2409.10587 (2024).
     https://doi.org/10.48550/arXiv.2409.10587 3, 4, 7
[21] Cioppa, A., Giancola, S., Somers, V., Magera, F., Zhou, X., Mkhallati,
     H., Deliège, A., Held, J., Hinojosa, C., Mansourian, A.M., Miralles, P.,
     Barnich, O., De Vleeschouwer, C., Alahi, A., Ghanem, B., Van Droogen-
     broeck, M., Kamal, A., Maglo, A., Clapés, A., Abdelaziz, A., Xarles, A.,
     Orcesi, A., Scott, A., Liu, B., Lim, B., Chen, C., Deuser, F., Yan, F.,
     Yu, F., Shitrit, G., Wang, G., Choi, G., Kim, H., Guo, H., Fahrudin, H.,
     Koguchi, H., Ardö, H., Salah, I., Yerushalmy, I., Muhammad, I., Uchida, I.,
     Be’ery, I., Rabarisoa, J., Lee, J., Fu, J., Yin, J., Xu, J., Nang, J., Denize,
     J., Li, J., Zhang, J., Kim, J., Synowiec, K., Kobayashi, K., Zhang, K.,
     Habel, K., Nakajima, K., Jiao, L., Ma, L., Wang, L., Wang, L., Li, M.,
     Zhou, M., Nasr, M., Abdelwahed, M., Liashuha, M., Falaleev, N., Oswald,
     N., Jia, Q., Pham, Q.C., Song, R., Hérault, R., Peng, R., Chen, R., Liu,
     R., Baikulov, R., Fukushima, R., Escalera, S., Lee, S., Chen, S., Ding, S.,
     Someya, T., Moeslund, T.B., Li, T., Shen, W., Zhang, W., Li, W., Dai,
     W., Luo, W., Zhao, W., Zhang, W., Yang, X., Ma, Y., Joo, Y., Zeng,
     Y., Gan, Y., Zhu, Y., Zhong, Y., Ruan, Z., Li, Z., Huang, Z., Meng, Z.:

20     A. Cioppa et al.

      SoccerNet 2023 challenges results. Sports Eng. 27(2), 1–18 (Jul 2024).
      https://doi.org/10.1007/s12283-024-00466-4 3, 4, 7
 [22] Dalal, M., Xarles, A., Cioppa, A., Giancola, S., Van Droogenbroeck, M.,
      Ghanem, B., Clapés, A., Escalera, S., Moeslund, T.B.: Action anticipation
      from soccernet football video broadcasts. In: IEEE/CVF Conf. Comput.
      Vis. Pattern Recognit. Work. (CVPRW). pp. 6070–6081. IEEE, Nashville,
      TN, USA (Jun 2025). https://doi.org/10.1109/cvprw67362.2025.
      00605 4, 5, 6, 30, 31
 [23] Deliège, A., Cioppa, A., Giancola, S., Seikavandi, M.J., Dueholm, J.V.,
      Nasrollahi, K., Ghanem, B., Moeslund, T.B., Van Droogenbroeck, M.:
      SoccerNet-v2: A dataset and benchmarks for holistic understanding of
      broadcast soccer videos. In: IEEE/CVF Conf. Comput. Vis. Pattern
      Recognit. Work. (CVPRW). pp. 4503–4514. IEEE, Nashville, TN, USA
      (Jun 2021). https://doi.org/10.1109/cvprw53098.2021.00508 4, 14
 [24] Deng, J., Guo, J., Yang, J., Xue, N., Kotsia, I., Zafeiriou, S.: ArcFace: Ad-
      ditive angular margin loss for deep face recognition. IEEE Trans. Pattern
      Anal. Mach. Intell. 44(10), 5962–5979 (Oct 2022). https://doi.org/10.
      1109/tpami.2021.3087709 15
 [25] Falaleev, N.S., Chen, R.: Enhancing soccer camera calibration through key-
      point exploitation. In: Int. ACM Work. Multimedia Content Anal. Sports
      (MMSports). vol. 6, pp. 65–73. ACM, Melbourne, Victoria, Aust. (Oct
      2024). https://doi.org/10.1145/3689061.3689074 3
 [26] Fang, J., Yeung, C., Fujii, K.: Foul prediction with estimated poses from
      soccer broadcast video. Sports Eng. 28(2), 1–10 (Jul 2025). https://doi.
      org/10.1007/s12283-025-00515-6 2
 [27] Feichtenhofer, C.: X3D: Expanding architectures for efficient video recog-
      nition. In: IEEE/CVF Conf. Comput. Vis. Pattern Recognit. (CVPR). pp.
      200–210. IEEE, New Orleans, LA, USA (Jun 2020). https://doi.org/
      10.1109/cvpr42600.2020.00028 33
 [28] Gade, R., Merler, M., Thomas, G., Moeslund, T.B.: The (Computer)
      Vision of Sports: Recent Trends in Research and Commercial Systems
      for Sport Analytics, chap. 14, pp. 1–16. Chapman and Hall/CRC, New
      York City, NY, USA (2024). https://doi.org/10.1201/9781003328957,
      https://doi.org/10.1201/9781003328957 2, 3
 [29] Gautam, S., Midoglu, C., Shafiee Sabet, S., Kshatri, D.B., Halvorsen, P.:
      Soccer game summarization using audio commentary, metadata, and cap-
      tions. In: Work. User-centric Narrat. Summ. Long Videos (narsum). pp.
      13–22. ACM, Lisboa Portugal (Oct 2022). https://doi.org/10.1145/
      3552463.3557019 4
 [30] Gautam, S., Sarkhoosh, M.H., Held, J., Midoglu, C., Cioppa, A., Giancola,
      S., Thambawita, V., Riegler, M.A., Halvorsen, P., Shah, M.: SoccerNet-
      Echoes: A soccer game audio commentary dataset. Int. Symp. Multime-
      dia (ISM) pp. 71–78 (Dec 2024). https://doi.org/10.1109/ism63611.
      2024.00016 3, 4

                                                                 SN2026       21

[31] Gemini Team: Gemini: A family of highly capable multimodal models.
     arXiv abs/2312.11805 (2023). https://doi.org/10.48550/arXiv.
     2312.11805 15
[32] Giancola, S., Amine, M., Dghaily, T., Ghanem, B.: SoccerNet: A scalable
     dataset for action spotting in soccer videos. In: IEEE/CVF Conf. Com-
     put. Vis. Pattern Recognit. Work. (CVPRW). pp. 1792–179210. IEEE,
     Salt Lake City, UT, USA (Jun 2018). https://doi.org/10.1109/cvprw.
     2018.00223 3
[33] Giancola, S., Cioppa, A., Deliège, A., Magera, F., Somers, V., Kang,
     L., Zhou, X., Barnich, O., De Vleeschouwer, C., Alahi, A., Ghanem, B.,
     Van Droogenbroeck, M., Darwish, A., Maglo, A., Clapés, A., Luyts, A.,
     Boiarov, A., Xarles, A., Orcesi, A., Shah, A., Fan, B., Comandur, B.,
     Chen, C., Zhang, C., Zhao, C., Lin, C., Chan, C.Y., Hui, C.C., Li, D.,
     Yang, F., Liang, F., Da, F., Yan, F., Yu, F., Wang, G., Chan, H.A., Zhu,
     H., Kan, H., Chu, J., Hu, J., Gu, J., Chen, J., Soares, J.V.B., Theiner,
     J., De Corte, J., Brito, J.H., Zhang, J., Li, J., Liang, J., Shen, L., Ma,
     L., Chen, L., Santos Marques, M., Azatov, M., Kasatkin, N., Wang, N.,
     Jia, Q., Pham, Q.C., Ewerth, R., Song, R., Li, R., Gade, R., Debien, R.,
     Zhang, R., Lee, S., Escalera, S., Jiang, S., Odashima, S., Chen, S., Masui,
     S., Ding, S., Chan, S.w., Chen, S., El-Shabrawy, T., He, T., Moeslund,
     T.B., Siu, W.C., Zhang, W., Li, W., Wang, X., Tan, X., Li, X., Wei, X.,
     Ye, X., Liu, X., Wang, X., Guo, Y., Zhao, Y., Yu, Y., Li, Y., He, Y., Zhong,
     Y., Guo, Z., Li, Z.: SoccerNet 2022 challenges results. In: Int. ACM Work.
     Multimedia Content Anal. Sports (MMSports). pp. 75–86. ACM, Lisbon,
     Port. (Oct 2022). https://doi.org/10.1145/3552437.3558545 3, 4
[34] Giancola, S., Cioppa, A., Georgieva, J., Billingham, J., Serner, A., Peek,
     K., Ghanem, B., Van Droogenbroeck, M.: Towards active learning for ac-
     tion spotting in association football videos. In: IEEE/CVF Conf. Comput.
     Vis. Pattern Recognit. Work. (CVPRW). pp. 5098–5108. IEEE, Vancouver,
     Can. (Jun 2023). https://doi.org/10.1109/cvprw59228.2023.00538 2
[35] Giancola, S., Cioppa, A., Ghanem, B., Van Droogenbroeck, M.: Deep
     learning for action spotting in association football videos, Ser. Com-
     put. Vis., vol. 9, chap. 2.5, pp. 427–459. World Sci. (Jul 2025). https:
     //doi.org/10.1142/9789819807154_0018, https://doi.org/10.1142/
     9789819807154_0018 2
[36] Giancola, S., Cioppa, A., Gutiérrez-Pérez, M., Held, J., Hinojosa, C.,
     Joos, V., Leduc, A., Magera, F., Sanchez, K., Somers, V., Xarles, A.,
     Agudo, A., Alahi, A., Barnich, O., Clapés, A., De Vleeschouwer, C., Es-
     calera, S., Ghanem, B., Moeslund, T.B., Van Droogenbroeck, M., Abe,
     T., Alotaibi, S., Altawijri, F., Araujo, S., Bai, X., Bi, X., Cao, J., Chao,
     V., Czarnogórski, K., Deuser, F., Du, M., Feng, T., Frenzel, P., Fuchs,
     M., García, J., Habel, K., Hashiguchi, T., Hirose, S., Hu, X., Hwang,
     Y., Inoue, R., Itsuji, R., Iwai, K., Ji, H., Ji, Y., Jiao, L., Kageyama,
     Y., Kamikawa, Y., Kanasugi, Y., Kim, H., Kim, J., Kurihara, T., Li,
     B., Li, L., Li, X., Lian, Y., Liang, D., Lin, H., Lin, J., Liu, J., Liu, L.,
     Liu, S., Liu, Z., Lu, Y., Méndez, F., Ma, H., Ma, W., Maksymiuk, J.,

22     A. Cioppa et al.

      Mantilla, H., Mathkour, I., Matthes, D., Motomochi, A., Muhammad,
      A.R., Nakayama, H., Oh, J., Oo, Y.M., Ortega, M., Oswald, N., Ot-
      subo, R., Perez, F., Qi, M., Rey, C., Reyes-Angulo, A., Rose, O., Rueda-
      Chación, H., Saito, H., Sarmiento, J., Sawafuji, K., Scott, A., Shen, X.,
      Shrestha, P., Sim, J.Y., Sun, L., Sun, Y., Suzuki, T., Tang, L., Tonouchi,
      M., Uchida, I., Velesaca, H.O., Wang, T., Watanabe, R., Wu, J., Wu,
      Y., Yamagishi, S., Yang, D., Yang, X., Yang, Y., Ye, H., Ye, X., Yeung,
      C., Yu, X., Zhang, C., Zhang, D., Zhang, K., Zhao, Z., Zhou, X., Zhu,
      W., Ziegler, J.: SoccerNet 2025 challenges results. arXiv abs/2508.19182
      (2025). https://doi.org/10.48550/arXiv.2508.19182 3, 4, 7
 [37] Gu, A., Dao, T.: Mamba: Linear-time sequence modeling with selective
      state spaces. In: Conf. Lang. Model. pp. 1–32. Philadelphia, PA, USA
      (Oct 2024) 32
 [38] Gutiérrez-Pérez, M., Agudo, A.: No bells, just whistles: Sports field regis-
      tration by leveraging geometric properties. In: IEEE/CVF Conf. Comput.
      Vis. Pattern Recognit. Work. (CVPRW). pp. 3325–3334. IEEE, Seattle,
      WA, USA (Jun 2024). https://doi.org/10.1109/cvprw63382.2024.
      00337 3
 [39] Gutiérrez-Pérez, M., Agudo, A.: SoccerNet-v3D: Leveraging sports broad-
      cast replays for 3D scene understanding. In: IEEE/CVF Conf. Comput.
      Vis. Pattern Recognit. Work. (CVPRW). pp. 5968–5977. IEEE, Nashville,
      TN, USA (Jun 2025). https://doi.org/10.1109/cvprw67362.2025.
      00595 4
 [40] Gutiérrez-Pérez, M., Agudo, A.: PnLCalib: Sports field registration via
      points and lines optimization. Comput. Vis. Image Underst. 267, 104712
      (Apr 2026). https://doi.org/10.1016/j.cviu.2026.104712 3
 [41] Hahne, C., Aggoun, A.: PlenoptiCam v1.0: A light-field imaging frame-
      work. IEEE Trans. Image Process. 30, 6757–6771 (2021). https://doi.
      org/10.1109/tip.2021.3095671 35
 [42] Held, J., Cioppa, A., Giancola, S., Almahmoud, E., Collins, K.M., Bhatt,
      U., Ghanem, B., Van Droogenbroeck, M.: Enhancing football refereeing
      with AI: VARS and X-VARS for assisted decision-making. In: MathSport
      Conference. Luxembourg (Jun 2025) 2
 [43] Held, J., Cioppa, A., Giancola, S., Hamdi, A., Devue, C., Ghanem, B.,
      Van Droogenbroeck, M.: Towards an AI-powered video assistant referee
      system (VARS) for association football. In: Scand. Conf. Image Anal.
      (SCIA). Lect. Notes Comput. Sci., vol. 15725, pp. 295–309. Springer Nat.
      Switz. (2025). https://doi.org/10.1007/978-3-031-95911-0_21
 [44] Held, J., Cioppa, A., Giancola, S., Hamdi, A., Ghanem, B., Van Droogen-
      broeck, M.: VARS: Video assistant referee system for automated soccer
      decision making from multiple views. In: IEEE/CVF Conf. Comput. Vis.
      Pattern Recognit. Work. (CVPRW). pp. 5086–5097. IEEE, Vancouver,
      Can. (Jun 2023). https://doi.org/10.1109/cvprw59228.2023.00537
      4
 [45] Held, J., Itani, H., Cioppa, A., Giancola, S., Ghanem, B., Van Droogen-
      broeck, M.: X-VARS: Introducing explainability in football refereeing with

                                                                 SN2026      23

     multi-modal large language models. In: IEEE/CVF Conf. Comput. Vis.
     Pattern Recognit. Work. (CVPRW). pp. 3267–3279. IEEE, Seattle, WA,
     USA (Jun 2024). https://doi.org/10.1109/cvprw63382.2024.00332
     2, 4, 14
[46] Held, J., Son, S., Vandeghen, R., Rebain, D., Gadelha, M., Zhou, Y.,
     Cioppa, A., Lin, M.C., Van Droogenbroeck, M., Tagliasacchi, A.: Mesh-
     Splatting: Differentiable rendering with opaque meshes. In: IEEE/CVF
     Conf. Comput. Vis. Pattern Recognit. (CVPR). IEEE, Denver, CO, USA
     (Jun 2026) 9
[47] Held, J., Vandeghen, R., Deliège, A., Hamdi, Abdullah Rebain, D.,
     Giancola, S., Cioppa, A., Vedaldi, A., Ghanem, B., Tagliasacchi, A.,
     Van Droogenbroeck, M.: Triangle splatting for real-time radiance field ren-
     dering. In: Int. Conf. 3D Vis. (3DV). pp. 1–10. Vancouver, Can. (Mar 2026)
     9, 10, 11, 34, 35
[48] Held, J., Vandeghen, R., Hamdi, A., Deliège, A., Cioppa, A., Giancola,
     S., Vedaldi, A., Ghanem, B., Van Droogenbroeck, M.: 3D convex splat-
     ting: Radiance field rendering with 3D smooth convexes. In: IEEE/CVF
     Conf. Comput. Vis. Pattern Recognit. (CVPR). pp. 21360–21369. IEEE,
     Nashville, TN, USA (Jun 2025). https://doi.org/10.1109/CVPR52734.
     2025.01990 9
[49] Honda, Y., Kawakami, R., Yoshihashi, R., Kato, K., Naemura, T.: Pass
     receiver prediction in soccer using video and players’ trajectories. In:
     IEEE/CVF Conf. Comput. Vis. Pattern Recognit. Work. (CVPRW). pp.
     3502–3511. IEEE, New Orleans, LA, USA (Jun 2022). https://doi.org/
     10.1109/cvprw56347.2022.00394 4
[50] Hong, J., Zhang, H., Gharbi, M., Fisher, M., Fatahalian, K.: Spotting
     temporally precise, fine-grained events in video. In: Eur. Conf. Comput.
     Vis. (ECCV). Lect. Notes Comput. Sci., vol. 13695, pp. 33–51. Springer
     Nat. Switz., Tel Aviv, Israël (2022). https://doi.org/10.1007/978-3-
     031-19833-5_3 2
[51] Hu, E.J., Shen, Y., Wallis, P., Allen-Zhu, Z., Li, Y., Wang, S., Wang, L.,
     Chen, W.: LoRA: Low-rank adaptation of large language models. In: Int.
     Conf. Learn. Represent. (ICLR). pp. 1–13. Virtual conference (Sept 2022)
     15
[52] Huang, B., Yu, Z., Chen, A., Geiger, A., Gao, S.: 2D Gaussian splatting for
     geometrically accurate radiance fields. In: ACM SIGGRAPH Conf. Pap.
     vol. 35, pp. 1–11. ACM, Denver, CO, USA (Jul 2024). https://doi.org/
     10.1145/3641519.3657428 11
[53] Jiang, T., Lu, P., Zhang, L., Ma, N., Han, R., Lyu, C., Li, Y., Chen,
     K.: RTMPose: Real-time multi-person pose estimation based on MMPose.
     arXiv abs/2303.07399 (2023). https://doi.org/10.48550/arXiv.
     2303.07399 12, 13, 35
[54] Jiang, T., Billingham, J., Müksch, S., Zarate, J., Evans, N., Oswald, M.R.,
     Polleyfeys, M., Hilliges, O., Kaufmann, M., Song, J.: WorldPose: A world
     cup dataset for global 3D human pose estimation. In: Eur. Conf. Comput.
     Vis. (ECCV). Lect. Notes Comput. Sci., vol. 15077, pp. 343–362. Springer

24     A. Cioppa et al.

      Nat. Switz. (Dec 2024). https://doi.org/10.1007/978-3-031-72655-
      2_20 2, 4
 [55] Jiang, Y., Cui, K., Chen, L., Wang, C., Xu, C.: SoccerDB: A large-scale
      database for comprehensive video understanding. In: Int. ACM Work. Mul-
      timedia Content Anal. Sports (MMSports). pp. 1–8. ACM, Seattle, WA,
      USA (Oct 2020). https://doi.org/10.1145/3422844.3423051 4
 [56] Karki, D., Ramazanova, M., Cioppa, A., Giancola, S., Ghanem, B.: Pix-
      els or positions? benchmarking modalities in group activity recognition.
      arXiv abs/2511.12606 (2025). https://doi.org/10.48550/arXiv.
      2511.12606 2, 4
 [57] Kerbl, B., Kopanas, G., Leimkuehler, T., Drettakis, G.: 3D Gaussian splat-
      ting for real-time radiance field rendering. ACM Trans. Graph. 42(4), 1–14
      (Jul 2023). https://doi.org/10.1145/3592433 9, 10, 11, 34
 [58] Kheradmand, S., Rebain, D., Sharma, G., Sun, W., Tseng, J., Isack, H.,
      Kar, A., Tagliasacchi, A., Yi, K.M.: 3D Gaussian splatting as Markov chain
      Monte Carlo. In: Adv. Neural Inf. Process. Syst. (NeurIPS). vol. 37, pp.
      80965–80986. Curran Assoc. Inc., Vancouver, Can. (Dec 2024) 9
 [59] Knapitsch, A., Park, J., Zhou, Q.Y., Koltun, V.: Tanks and temples: bench-
      marking large-scale scene reconstruction. ACM Trans. Graph. 36(4), 1–13
      (Jul 2017). https://doi.org/10.1145/3072959.3073599 9
 [60] Leduc, A., Cioppa, A., Giancola, S., Ghanem, B., Van Droogenbroeck,
      M.: SoccerNet-Depth: a scalable dataset for monocular depth estimation
      in sports videos. In: IEEE/CVF Conf. Comput. Vis. Pattern Recognit.
      Work. (CVPRW). vol. 12, pp. 3280–3282. IEEE, Seattle, WA, USA (Jun
      2024). https://doi.org/10.1109/cvprw63382.2024.00333 4
 [61] Lin, H., Chen, S., Liew, J., Chen, D.Y., Li, Z., Shi, G., Feng, J., Kang,
      B.: Depth Anything 3: Recovering the visual space from any views. In:
      Int. Conf. Learn. Represent. (ICLR). pp. 1–25. Rio De Janeiro, Braz. (Apr
      2026) 34
 [62] Liu, Z., Lin, Y., Cao, Y., Hu, H., Wei, Y., Zhang, Z., Lin, S., Guo, B.: Swin
      transformer: Hierarchical vision transformer using shifted windows. In:
      IEEE/CVF Int. Conf. Comput. Vis. (ICCV). pp. 9992–10002. IEEE, Mon-
      tréal, Can. (Oct 2021). https://doi.org/10.1109/iccv48922.2021.
      00986 33
 [63] Ludwig, K.: Human pose estimation in images and videos for sports ana-
      lytics: 2D keypoint and 3D mesh estimation for challenging scenarios and
      extreme poses. Ph.D. thesis, Universität Augsburg, Germany (Jul 2025) 2
 [64] Magera, F., Hoyoux, T., Barnich, O., Van Droogenbroeck, M.: A universal
      protocol to benchmark camera calibration for sports. In: IEEE/CVF Conf.
      Comput. Vis. Pattern Recognit. Work. (CVPRW). pp. 3335–3346. IEEE,
      Seattle, WA, USA (Jun 2024). https://doi.org/10.1109/cvprw63382.
      2024.00338 3
 [65] Magera, F., Hoyoux, T., Castin, M., Barnich, O., Cioppa, A., Van Droogen-
      broeck, M.: Can geometry save central views for sports field registration?
      In: IEEE/CVF Conf. Comput. Vis. Pattern Recognit. Work. (CVPRW).

                                                                    SN2026       25

     pp. 6060–6069. IEEE, Nashville, TN, USA (Jun 2025). https://doi.org/
     10.1109/cvprw67362.2025.00604 3
[66] Maglo, A., Orcesi, A., Pham, Q.C.: Efficient tracking of team sport players
     with few game-specific annotations. In: IEEE/CVF Conf. Comput. Vis.
     Pattern Recognit. Work. (CVPRW). pp. 3460–3470. IEEE, New Orleans,
     LA, USA (Jun 2022). https://doi.org/10.1109/cvprw56347.2022.
     00390 2
[67] Maji, D., Nagori, S., Mathew, M., Poddar, D.: YOLO-pose: Enhancing
     YOLO for multi person pose estimation using object keypoint similar-
     ity loss. In: IEEE/CVF Conf. Comput. Vis. Pattern Recognit. Work.
     (CVPRW). pp. 2636–2645. IEEE, New Orleans, LA, USA (Jun 2022).
     https://doi.org/10.1109/cvprw56347.2022.00297 13
[68] Mansourian, A.M., Somers, V., De Vleeschouwer, C., Kasaei, S.: Multi-
     task learning for joint re-identification, team affiliation, and role classifi-
     cation for sports visual tracking. In: Int. ACM Work. Multimedia Content
     Anal. Sports (MMSports). pp. 103–112. ACM, Ottawa, Ontario, Can. (Oct
     2023). https://doi.org/10.1145/3606038.3616172 2
[69] Midoglu, C., Sabet, S.S., Sarkhoosh, M.H., Majidi, M., Gautam, S., Sol-
     berg, H.M., Kupka, T., Halvorsen, P.: AI-based sports highlight generation
     for social media. In: Proceedings of the Mile-High Video Conference. pp.
     7–13. ACM, Denver, CO, USA (Feb 2024). https://doi.org/10.1145/
     3638036.3640799 4
[70] Mkhallati, H., Cioppa, A., Giancola, S., Ghanem, B., Van Droogenbroeck,
     M.: SoccerNet-caption: Dense video captioning for soccer broadcasts com-
     mentaries. In: IEEE/CVF Conf. Comput. Vis. Pattern Recognit. Work.
     (CVPRW). pp. 5074–5085. IEEE, Vancouver, Can. (Jun 2023). https:
     //doi.org/10.1109/cvprw59228.2023.00536 4, 14, 15
[71] Moeslund, T.B., Thomas, G., Hilton, A.: Computer vision in sports.
     Springer, Cham, Switzerland (2014). https://doi.org/10.1007/978-
     3-319-09396-3, https://doi.org/10.1007/978-3-319-09396-3 2
[72] Ochin, J., Chekroun, R., Stanciulescu, B., Manitsaris, S.: Beyond pixels:
     Leveraging the language of soccer to improve spatio-temporal action de-
     tection in broadcast videos. In: Adv. Concepts Intell. Vis. Syst. (ACIVS).
     Lect. Notes Comput. Sci., vol. 15656, pp. 552–563. Springer Nat. Switz.
     (2025). https://doi.org/10.1007/978-3-032-07343-3_44 7, 8, 33
[73] Ochin, J., Chekroun, R., Stanciulescu, B., Manitsaris, S.: FOOTPASS: A
     multi-modal multi-agent tactical context dataset for play-by-play action
     spotting in soccer broadcast videos. Comput. Vis. Image Underst. 269,
     1–13 (Jun 2026). https://doi.org/10.1016/j.cviu.2026.104790 4, 7,
     33
[74] Ochin, J., Devineau, G., Stanciulescu, B., Manitsaris, S.: Game state and
     spatio-temporal action detection in soccer using graph neural networks and
     3D convolutional networks. In: Int. Conf. Pattern Recognit. Appl. Methods
     (ICPRAM). pp. 636–646. SCITEPRESS - Sci. Technol. Publ., Porto, Port.
     (2025). https://doi.org/10.5220/0013161100003905 33

26     A. Cioppa et al.

 [75] Radford, A., Kim, J.W., Hallacy, C., Ramesh, A., Goh, G., Agarwal, S.,
      Sastry, G., Askell, A., Mishkin, P., Clark, J., Krueger, G., Sutskever, I.:
      Learning transferable visual models from natural language supervision. In:
      Int. Conf. Mach. Learn. (ICML). Proc. Mach. Learn. Res., vol. 139, pp.
      8748–8763. ML Res. Press, Virtual Conf. (Jul 2021) 15
 [76] Rao, J., Gui, T., Wu, H., Wang, Y., Xie, W.: GenTac: Generative modeling
      and forecasting of soccer tactics. arXiv abs/2604.11786 (2026). https:
      //doi.org/10.48550/arXiv.2604.11786 4
 [77] Rao, J., Li, Z., Wu, H., Zhang, Y., Wang, Y., Xie, W.: Multi-agent system
      for comprehensive soccer understanding. In: ACM Int. Conf. Multimedia
      (MM). pp. 3654–3663. ACM, Dublin, Irel. (Oct 2025). https://doi.org/
      10.1145/3746027.3755144 3, 13, 14, 15, 38
 [78] Rao, J., Wu, H., Jiang, H., Zhang, Y., Wang, Y., Xie, W.: Towards univer-
      sal soccer video understanding. In: IEEE/CVF Conf. Comput. Vis. Pattern
      Recognit. (CVPR). pp. 8384–8394. IEEE, Nashville, TN, USA (Jun 2025).
      https://doi.org/10.1109/cvpr52734.2025.00785 4, 14, 15
 [79] Rao, J., Wu, H., Liu, C., Wang, Y., Xie, W.: MatchTime: Towards
      automatic soccer game commentary generation. In: Proceedings of the
      Conference on Empirical Methods in Natural Language Processing. pp.
      1671–1685. Assoc. Comput. Linguistics, Miami, FL, USA (2024). https:
      //doi.org/10.18653/v1/2024.emnlp-main.99 3, 14
 [80] Ravi, N., Gabeur, V., Hu, Y.T., Hu, R., Ryali, C., Ma, T., Khedr, H.,
      Rädle, R., Rolland, C., Gustafson, L., Mintun, E., Pan, J., Alwala, K.V.,
      Carion, N., Wu, C.Y., Girshick, R., Dollar, P., Feichtenhofer, C.: SAM 2:
      Segment anything in images and videos. In: Int. Conf. Learn. Represent.
      (ICLR). pp. 1–44. Singapore (Feb 2025) 15
 [81] Redmon, J., Divvala, S., Girshick, R., Farhadi, A.: You only look once:
      Unified, real-time object detection. In: IEEE Conf. Comput. Vis. Pattern
      Recognit. (CVPR). pp. 779–788. Inst. Electr. Electron. Eng. (IEEE), Las
      Vegas, NV, USA (Jun 2016). https://doi.org/10.1109/cvpr.2016.91
      15
 [82] Robinson, I., Robicheaux, P., Popov, M., Ramanan, D., Peri, P.: RF-
      DETR: Neural architecture search for real-time detection transformers.
      In: Int. Conf. Learn. Represent. (ICLR). pp. 1–14. Rio De Janeiro, Braz.
      (Apr 2026) 13
 [83] Sapkota, K.R., Roelofsen, S., Rozantsev, A., Lepetit, V., Gillet, D., Fua, P.,
      Martinoli, A.: Vision-based unmanned aerial vehicle detection and track-
      ing for sense and avoid systems. In: IEEE/RSJ Int. Conf. Intell. Robot.
      Syst. (IROS). pp. 1556–1561. Inst. Electr. Electron. Eng. (IEEE), Dae-
      jeon, South Korea (Oct 2016). https://doi.org/10.1109/iros.2016.
      7759252 36
 [84] Sapkota, R., Cheppally, R.H., Sharda, A., Karkee, M.: YOLO26: Key archi-
      tectural enhancements and performance benchmarking for real-time object
      detection. arXiv abs/2509.25164 (2025). https://doi.org/10.48550/
      arXiv.2509.25164 12, 13, 35

                                                                 SN2026      27

[85] Sarkhoosh, M.H., Gautam, S., Midoglu, C., Nguyen, T., Held, J., Cioppa,
     A., Giancola, S., Thambawita, V., Riegler, M.A., Halvorsen, P.: Be-
     yond audio: Enhancing SoccerNet-echoes with multimodal event extrac-
     tion using LLMs. Int. J. Semantic Comput. 19(4), 589–613 (Nov 2025).
     https://doi.org/10.1142/s1793351x25450035 3
[86] Schönberger, J.L., Frahm, J.M.: Structure-from-motion revisited. In: IEEE
     Conf. Comput. Vis. Pattern Recognit. (CVPR). pp. 4104–4113. Inst.
     Electr. Electron. Eng. (IEEE), Las Vegas, NV, USA (Jun 2016). https:
     //doi.org/10.1109/cvpr.2016.445 9, 11
[87] Scott, A., Uchida, I., Kuroda, K., Kim, Y., Fujii, K.: SoccerTrack v2: A
     full-pitch multi-view soccer dataset for game state reconstruction. arXiv
     abs/2508.01802 (2025). https://doi.org/10.48550/arXiv.2508.
     01802 4
[88] Scott, A., Uchida, I., Onishi, M., Kameda, Y., Fukui, K., Fujii, K.: Soc-
     cerTrack: A dataset and tracking algorithm for soccer with fish-eye and
     drone videos. In: IEEE/CVF Conf. Comput. Vis. Pattern Recognit. Work.
     (CVPRW). pp. 3568–3578. IEEE, New Orleans, LA, USA (Jun 2022).
     https://doi.org/10.1109/cvprw56347.2022.00401 4
[89] Seweryn, K., Cheć, G., Łukasik, S., Wróblewska, A.: Improving object
     detection quality in football through super-resolution techniques. In: Int.
     Conf. Comput. Sci. Lect. Notes Comput. Sci., vol. 15903, pp. 151–163.
     Springer Nat. Switz. (2025). https://doi.org/10.1007/978- 3- 031-
     97626-1_11 2
[90] Seweryn, K., Wróblewska, A., Łukasik, S.: Survey of action recognition,
     spotting, and spatio-temporal localization in soccer — current trends and
     research perspectives. ACM Trans. Intell. Syst. Technol. 17(2), 1–37 (Jan
     2026). https://doi.org/10.1145/3776541 3
[91] Singh, G., Choutas, V., Saha, S., Yu, F., Van Gool, L.: Spatio-temporal
     action detection under large motion. In: IEEE/CVF Winter Conf. Appl.
     Comput. Vis. (WACV). pp. 5998–6007. IEEE, Waikoloa, HI, USA (Jan
     2023). https://doi.org/10.1109/wacv56688.2023.00595 7, 8, 33
[92] SJTU-AI4Sports: SoccerWiki: A large-scale soccer knowledge base. https:
     //huggingface.co/datasets/SJTU-AI4Sports/SoccerWiki (2025) 38
[93] Soares, J.V.B., Shah, A.: Action spotting using dense detection an-
     chors revisited: Submission to the SoccerNet challenge 2022. arXiv
     abs/2206.07846 (2022). https://doi.org/10.48550/arXiv.2206.
     07846 3
[94] Soares, J.V.B., Shah, A., Biswas, T.: Temporally precise action spotting
     in soccer videos using dense detection anchors. In: IEEE Int. Conf. Im-
     age Process. (ICIP). pp. 2796–2800. IEEE, Bordeaux, France (Oct 2022).
     https://doi.org/10.1109/icip46576.2022.9897256 3
[95] SoccerNet: SoccerNet novel view synthesis challenge. https://github.
     com/SoccerNet/sn-nvs (2026) 10, 34
[96] SoccerNet: SoccerNet visual question answering challenge. https : / /
     huggingface.co/datasets/SoccerNet/SN-VQA-2026 (2026) 14

28     A. Cioppa et al.

 [97] Solovyev, R.: Ball action spotting. https://github.com/lRomul/ball-
      action-spotting (2023) 31
 [98] Solovyev, R., Wang, W., Gabruseva, T.: Weighted boxes fusion: Ensem-
      bling boxes from different object detection models. Image Vis. Comput.
      107, 104117 (Mar 2021). https://doi.org/10.1016/j.imavis.2021.
      104117 37
 [99] Somers, V., De Vleeschouwer, C., Alahi, A.: Body part-based representa-
      tion learning for occluded person re-identification. In: IEEE/CVF Winter
      Conf. Appl. Comput. Vis. (WACV). pp. 1613–1623. IEEE, Waikoloa, HI,
      USA (Jan 2023). https://doi.org/10.1109/wacv56688.2023.00166 2
[100] Somers, V., Joos, V., Cioppa, A., Giancola, S., Ghasemzadeh, S.A.,
      Magera, F., Standaert, B., Mansourian, A.M., Zhou, X., Kasaei, S.,
      Ghanem, B., Alahi, A., Van Droogenbroeck, M., De Vleeschouwer, C.: Soc-
      cerNet game state reconstruction: End-to-end athlete tracking and identi-
      fication on a minimap. In: IEEE/CVF Conf. Comput. Vis. Pattern Recog-
      nit. Work. (CVPRW). pp. 3293–3305. IEEE, Seattle, WA, USA (Jun 2024).
      https://doi.org/10.1109/cvprw63382.2024.00334 2, 4, 14
[101] Suzuki, T., Tanaka, R., Yeung, C., Fujii, K.: AthleticsPose: Authen-
      tic sports motion dataset on athletic field and evaluation of monocu-
      lar 3D pose estimation ability. In: Int. ACM Work. Multimedia Con-
      tent Anal. Sports (MMSports). pp. 8–17. ACM, Dublin, Irel. (Oct 2025).
      https://doi.org/10.1145/3728423.3759402 4
[102] Tan, M., Le, Q.V.: EfficientNetV2: Smaller models and faster training. In:
      Int. Conf. Mach. Learn. (ICML). Proc. Mach. Learn. Res., vol. 139, pp.
      10096–10106. ML Res. Press, New York City, NY, USA (Jul 2021) 31
[103] Theiner, J., Ewerth, R.: TVCalib: Camera calibration for sports field
      registration in soccer. In: IEEE/CVF Winter Conf. Appl. Comput. Vis.
      (WACV). pp. 1166–1175. Inst. Electr. Electron. Eng. (IEEE), Waikoloa,
      HI, USA (Jan 2023). https://doi.org/10.1109/wacv56688.2023.00122
      3
[104] Theiner, J., Müller-Budack, E., Ewerth, R.: Unified sports field registration
      with lens distortion modeling. In: IEEE/CVF Conf. Comput. Vis. Pattern
      Recognit. (CVPR). pp. 10067–10076. IEEE, Denver, CO, USA (Jun 2026)
      3
[105] Thomas, G., Gade, R., Moeslund, T.B., Carr, P., Hilton, A.: Computer
      vision for sports: current applications and research topics. Comput. Vis.
      Image Underst. 159, 3–18 (Jun 2017). https://doi.org/10.1016/j.
      cviu.2017.04.011 2
[106] Ultralytics: Ultralytics YOLO pose estimation documentation. https://
      docs.ultralytics.com/tasks/pose/ (2025) 35
[107] Vandeghen, R., Cioppa, A., Van Droogenbroeck, M.: Semi-supervised
      training to improve player and ball detection in soccer. In: IEEE Int.
      Conf. Comput. Vis. Pattern Recognit. Work. (CVPRW), CVsports. pp.
      3480–3489. IEEE, New Orleans, LA, USA (Jun 2022). https://doi.org/
      10.1109/cvprw56347.2022.00392 2

                                                                   SN2026       29

[108] Wang, J., Zhou, P., Li, C., Quan, R., Qin, J.: Low-frequency first: Elimi-
      nating floating artifacts in 3D Gaussian splatting. arXiv abs/2508.02493
      (2025). https://doi.org/10.48550/arXiv.2508.02493 10, 34
[109] Xarles, A., Escalera, S., Moeslund, T.B., Clapés, A.: T-DEED: Temporal-
      discriminability enhancer encoder-decoder for precise event spotting in
      sports videos. In: IEEE/CVF Conf. Comput. Vis. Pattern Recognit. Work.
      (CVPRW). pp. 3410–3419. IEEE, Seattle, WA, USA (Jun 2024). https:
      //doi.org/10.1109/cvprw63382.2024.00345 3
[110] Xarles, A., Escalera, S., Moeslund, T.B., Clapés, A.: AdaSpot: Spend res-
      olution where it matters for precise event spotting. In: IEEE/CVF Conf.
      Comput. Vis. Pattern Recognit. (CVPR). pp. 24010–24020. IEEE, Denver,
      CO, USA (Jun 2026) 3
[111] Xu, Y., Zhang, J., Zhang, Q., Tao, D.: ViTPose++: Vision transformer
      for generic body pose estimation. IEEE Trans. Pattern Anal. Mach. Intell.
      46(2), 1212–1230 (Feb 2024). https://doi.org/10.1109/tpami.2023.
      3330016 13, 15, 35
[112] Yang, H., Rao, J., Wu, H., Xie, W.: SoccerMaster: A vision foundation
      model for soccer understanding. In: IEEE/CVF Conf. Comput. Vis. Pat-
      tern Recognit. (CVPR). IEEE, Denver, CO, USA (Jun 2026) 3, 4
[113] Yang, L., Kang, B., Huang, Z., Xu, X., Feng, J., Zhao, H.: Depth anything:
      Unleashing the power of large-scale unlabeled data. In: IEEE/CVF Conf.
      Comput. Vis. Pattern Recognit. (CVPR). pp. 10371–10381. IEEE, Seat-
      tle, WA, USA (Jun 2024). https://doi.org/10.1109/cvpr52733.2024.
      00987 10, 34
[114] Yang, L., Kang, B., Huang, Z., Zhao, Z., Xu, X., Feng, J., Zhao, H.: Depth
      anything V2. In: Adv. Neural Inf. Process. Syst. (NeurIPS). pp. 1–37.
      Curran Assoc. Inc., Vancouver, Can. (Dec 2024) 10, 34
[115] Ye, V., Li, R., Kerr, J., Turkulainen, M., Yi, B., Pan, Z., Seiskari, O., Ye,
      J., Hu, J., Tancik, M., Kanazawa, A.: gsplat: An open-source library for
      gaussian splatting. J. Mach. Learn. Res. 26(34), 1–17 (2025) 34
[116] Yu, Z., Chen, A., Huang, B., Sattler, T., Geiger, A.: Mip-splatting: Alias-
      free 3D Gaussian splatting. In: IEEE/CVF Conf. Comput. Vis. Pattern
      Recognit. (CVPR). pp. 19447–19456. Inst. Electr. Electron. Eng. (IEEE),
      Seattle, WA, USA (Jun 2024). https://doi.org/10.1109/cvpr52733.
      2024.01839 34
[117] Zhang, H., Cisse, M., Dauphin, Y.N., Lopez-Paz, D.: mixup: Beyond em-
      pirical risk minimization. In: Int. Conf. Learn. Represent. (ICLR). pp.
      1–13. Vancouver, Can. (Apr 2018) 31

30     A. Cioppa et al.

8     Supplementary Material
8.1   Ball Action Anticipation
FAANTRA-WS: Two-Phase Warm-Started FAANTRA with Temporal
Calibration for SoccerNet Ball Action Anticipation
Weixuan Huang (231220091@smail.nju.edu.cn)
FAANTRA-WS adapts the official FAANTRA baseline for SoccerNet Ball
Action Anticipation [22] using high-resolution temporal modeling and
validation-calibrated inference. Training uses 448p frames, 64-frame clips, and
a 0.5/0.5 observation-prediction split. The main model uses a RegNetY-GSF
backbone and a FUTR-style transformer with eight action queries, trained with
a two-phase warm-start recipe: 30 epochs from ImageNet-pretrained weights
followed by 30 epochs initialized from the full phase-one checkpoint. Class-
weighted classification and segmentation losses, ℓ1 offset regression, actionness
supervision, and a reduced EOS weight improve rare-class performance. At
inference, RegNetY-008 and RegNetY-006 checkpoints are combined through
asymmetric logit ensembling, followed by class-wise temporal shifts, and a 10−3
confidence threshold with empty-clip rescue. The resulting system ranked first
place with a challenge mAPavg of 24.08.
BAA-2
High-Resolution and EMA-Stabilized Ball Action Anticipation
Jianling Chu, Siyuan Jiang, Lechao Cheng, Shengeng Tang, Yaxiong Wang,
and Zhun Zhong (2024212135@mail.hfut.edu.cn, jsy2585633266@gmail.com,
chenglc@hfut.edu.cn,       tangsg@hfut.edu.cn,     wangyx@hfut.edu.cn,       zhun-
zhong007@gmail.com)
Our method builds on the FAANTRA baseline and is trained exclusively on
the SoccerNet Ball Action Anticipation dataset, with task-specific refinements
tailored to the challenge protocol. To better capture fine-grained ball-centric
spatial cues, we increase the input resolution from 224p to 448p while preserving
the efficient RegNetY-400MF backbone, Group Shift Fusion module, and
query-based transformer encoder-decoder for joint temporal segmentation,
action anticipation, and offset regression. To stabilize optimization under the
small-batch regime, we maintain an exponential moving average of model
parameters with a decay rate of 0.999 and use the EMA model for validation.
Moreover, we replace the original tightV2-based checkpoint selection with
six-mAP, which averages anticipation mAP across multiple temporal tolerances
and is better aligned with the official leaderboard metric. These targeted
adaptations yield an average mAP of 21.36.
BAA-3
FAANTRA-TS - FAANTRA-based Two-Stage Training for Ball Action
Anticipation in Soccer Broadcasts
Zhenyu Zhao, Zihan Zhai, Tingting Li, Fang Liu, Lingling Li, and Puhua
Chen      (25171213940@stu.xidian.edu.cn,         25171213969@stu.xidian.edu.cn,
25241215337@stu.xidian.edu.cn,          f63liu@163.com,        llli@xidian.edu.cn,
phchen@xidian.edu.cn)

                                                                    SN2026       31

We propose a FAANTRA-based two-stage training approach for ball action
anticipation in soccer broadcasts. Our method leverages the FAANTRA archi-
tecture, a Transformer-based model designed to capture long-range temporal
dependencies between video frames through self-attention mechanisms. To fully
exploit the available data, we adopt a multi-resolution training strategy: the
model is first trained on low-resolution (224p) video data for 30 epochs to obtain
a robust initialization, followed by fine-tuning on high-resolution (720p) data for
20 epochs to enhance spatiotemporal representation capabilities. Additionally,
we implement a careful checkpoint selection strategy to mitigate performance
instability caused by validation set fluctuations. Our final submission achieves
a score of 21.14 on the 2026 SoccerNet Ball Action Anticipation Challenge test
set, significantly outperforming the baseline of 16.76.
BAA-4
Hierarchical GRU with Input-Conditioned Slot Queries for Ball Action Antici-
pation
Parthsarthi Rawat (sarthi.rawat@gc.com)
We present a hierarchical model for ball action anticipation in football broad-
cast video [22]. Given a 30-second observation window, the system predicts ac-
tions in the subsequent 5-second window across 10 action classes. A shared local
Transformer encodes clip-level features within each 5-second sub-window using
a frozen EfficientNetV2 backbone [97, 102]; a GRU aggregates temporal context
across all six sub-windows; a Transformer decoder with K=4 input-conditioned
event slots then decodes predictions via three decoupled heads (objectness, class,
temporal offset). Slot queries are seeded from a global GRU summary, enabling
adaptation to the specific input sequence rather than relying on a fixed initializa-
tion. We introduce frequency-reweighted Hungarian matching to systematically
favor rare action classes during training and Gaussian soft targets for smoother
temporal bin supervision. A weighted random sampler and feature MixUp aug-
mentation [117] further mitigate severe class imbalance. On the SoccerNet Ball
Action Anticipation benchmark [22], our single-model achieves 17.91% mAP on
the test server without end-to-end backbone fine-tuning.
BAA-5
VLM-TCF - VLM-Assisted Tactical Context Fusion for Ball Action Anticipation
Falguni Ghosh (falguni.ghosh@fau.de)
This work extends the FAANTRA transformer baseline for SoccerNet Ball
Action Anticipation by incorporating tactical context extracted using a
pretrained vision-language model. A pretrained frozen Qwen2.5-VLM is
prompted as a soccer tactical agent to produce compact structured descriptors
from sampled video frames, encoding possession, field position, pressure,
support, and progression direction. The resulting 20-dimensional context vector
is integrated through a dual-pathway fusion mechanism, influencing both
encoder representations and decoder queries. This design allows high-level
semantic priors to complement learned visual features during anticipation.
Under identical training settings, incorporating such structured context leads
to improved anticipation performance, particularly under stricter temporal

32      A. Cioppa et al.

localization constraints. The results suggest that externally derived semantic
cues can contribute to action prediction. Future improvements may involve
developing soccer-specific VLMs or extracting generic visual context from
general VLMs and then using it to build tactical context.


8.2   Player-Centric Ball Action Spotting

PCBAS-1
PAVE - Per-player Attention with agreement-based Voting Ensemble
Faisal Altawijri and Ismail Mathkour (faltawijri@tahakom.com, imathk-
our@tahakom.com)
PAVE is a Per-player Attention and Voting Ensemble method. The main
contribution is to strengthen both temporal modeling and model agreement
within the TAAD–DST framework. For TAAD, a temporal transformer is
added on top of ROI-aligned X3D player features, allowing each player tracklet
to be classified with frame-level temporal context. Optimization, scheduling,
class weighting, and the number of sampled tracklets are also returned. For
DST, the flat role-vector encoding is replaced with per-player attention over
the 26 role slots. The strongest variants first model spatial relations between
players at each frame, then model each player’s temporal evolution; one parallel
spatial-temporal variant is included to increase ensemble diversity. The final
PAVE submission combines four independently trained variants with different
capacities and attention configurations using weighted event fusion. Agreement
filtering suppresses single-model false positives, while a tackle-specific exception
preserves recall for the rarest class. PAVE obtains 58.94 Macro-F1 and ranks
first.
PCBAS-2
PC-SSAS - Player-Centric State-Space Action Spotting
Vadim Linkov, Artem Konshin, Vasiliy Chelpanov, Oleg Durygin, Mikhail
Moiseev, Matvey Isupov, Konstantin Mitin, and Semen Budennyy
(wadim.linkov@gmail.com, A.m.konshin@gmail.com, vachelpanov@gmail.com,
oleg.dur97@gmail.com,        m.moiseev@innopolis.ru,         matsupus@gmail.com,
Mitin-uap@yandex.ru, Budennyysemen@gmail.com)
We developed a player-centric action spotting system that combines tactical
player states, ball detections, and frozen full-frame visual embeddings. Sparse
tracking rows are converted into dense frame-player tensors with fixed player
slots, kinematic features, visibility masks, ball geometry, possession heuristics,
and recent interaction indicators. Actor tokens are initialized from tabular
features with role and side embeddings, fused with global visual context through
cross-attention, and encoded temporally per player. Frame-level context is
obtained by attention pooling over actors and processed with a Mamba
state-space temporal backbone [37], then projected back to player tokens. The
model uses eventness, class, and hierarchical branch/fine heads for related
action groups. Training uses event-centered sliding windows, Gaussian temporal
targets, focal BCE for eventness, and class-balanced sampling. Predictions are

                                                                SN2026      33

calibrated with class-wise threshold tuning and decoded with player-aware
suppression.
PCBAS-6
Dual-Backbone Fusion and High-Order Geometric Reasoning for PC-BAS
Ruifeng Wang, Di Yang, and Jiangtao Wang (wrf3210@mail.ustc.edu.cn,
yangdi9860@gmail.com, jiangtao.pku@gmail.com)
We propose an enhanced player-centric ball action spotting framework for
the SoccerNet 2026 Challenge. Our method refines the baseline in both two
stages. First, we employ a dual-backbone visual feature extraction framework
combining CNN (X3D-L[27]) and Transformer (Swin3D[62]) architectures.
To resolve temporal jitter and exploit complementary strengths in temporal
resolution and spatial context, we propose a decision-level fusion strategy
using temporal Gaussian filtering and weighted averaging. Second, we enhance
tactical reasoning by introducing High-Order Geometric Features, such as
absolute speed and proximity to opponents/teammates, to inject physical priors
into the model. Additionally, we integrate a 1D Temporal Convolution Module
(TCM) before the Transformer Encoder to provide a local temporal inductive
bias, effectively smoothing fragmented logits and suppressing high-frequency
noise. Extensive experiments validate that our proposed modules effectively
boost Micro F1, precision, and recall.
PCBAS-7
Retraining and Post-Processing Extensions to the FOOTPASS Baselines
Parthsarthi Rawat (sarthi.rawat@gc.com)
We describe our system for the SoccerNet 2026 Player-Centric Ball-Action
Spotting Challenge [73], which requires jointly predicting who performs which
action and when across eight classes in broadcast soccer video. Building on
the three FOOTPASS baselines [73] —TAAD [74, 91], TAAD+GNN [74],
and TAAD+DST [72]—, we contribute four targeted extensions: (1) gradient
checkpointing to enable full X3D [27] backbone fine-tuning on a single consumer
GPU; (2) concatenation of GNN logits into the DST encoder, combining
graph-based tactical context with per-player visual features to form richer
598-dimensional sequence tokens; (3) square-root frequency class weighting to
address the severe 213:1 pass-to-tackle imbalance in the training corpus; and
(4) a post-processing pipeline comprising per-class logit gating against raw
TAAD and GNN scores, temporal frame refinement, jersey re-assignment, and
a two-model ensemble. The primary metric is Macro F1, the unweighted mean
across all eight action classes. Our system achieves 0.548 on the test set and
0.446 on the held-out challenge set.


8.3   Novel View Synthesis

NVS-1
DENSER - Depth-Guided Ensemble with Staged EFA-GS Reconstruction for
Soccer Novel View Synthesis
Parthsarthi Rawat (sarthi.rawat@gc.com)

34     A. Cioppa et al.

DENSER is a Depth-guided ENsemble with Staged EFA-GS Reconstruction
for soccer novel view synthesis. The SoccerNet-NVS challenge [95] exposes a
critical distribution mismatch: ground-level broadcast cameras constitute 59%
of evaluation views yet under 2% of training cameras, causing standard methods
such as 3DGS [57] and Triangle Splatting [47] to underfit these views and pro-
duce visible artifacts. DENSER extends EFA-GS [108], an alias-free Gaussian
splatting method built on camera-height-based loss weighting that assigns up
to 5× weight to ground-level views, (2) scale-and-shift-invariant depth supervi-
sion from Depth-Anything-V2 [113, 114] to regularize geometry in textureless
regions, and (3) a three-model pixel-average ensemble whose members diverge
from a shared 90k-iteration checkpoint by varying training length and Gaussian
scale clamping. On five held-out challenge scenes, DENSER achieves a mean
PSNR of 29.89 dB, SSIM of 0.791, and LPIPS of 0.366, ranking first overall.
NVS-2
From Sparse to Dense: GaussianPro Initialization for SoccerNet Novel View Syn-
thesis
Ju-Seong Do, Wonyong Jo, SuHyun Rim, MinJae Kim, SeongHeon Kang, and
Ho-Young Jung (jsdo@knu.ac.kr, whdnjsdyd111@knu.ac.kr, suhyun@knu.ac.kr,
kmjj139@knu.ac.kr, rkd970728@gmail.com, hoyjung@knu.ac.kr)
We address the SoccerNet Novel View Synthesis Challenge 2026, which requires
rendering novel views of multi-view scenes. Notably, a substantial fraction of
challenge views falls outside the spatial coverage of the training cameras, posing
a camera extrapolation problem rather than interpolation. To address this, we
apply GaussianPro’s PatchMatch depth propagation [13] to the initial COLMAP
cloud before training 3D Gaussian Splatting [57]. The propagation extends depth
estimates into regions where the original cloud is sparse, growing it from roughly
200K to between 1.5 and 2.9 million points per scene and yielding a more uni-
form spatial coverage, including in regions far from training viewpoints. This
denser, more uniform initialization is the main factor behind our gains. We also
enable the antialiasing filter [116], and our final models reach 28.94 PSNR on the
challenge leaderboard (+2.20 dB over the official baseline of 26.74 dB). Code:
https://github.com/Do-sensei/sn-nvs-2026.
NVS-3
Pushing the Limits of Novel View Synthesis in Soccer Scenes Through
Ensembles
Fabian Perez, Juan Vanegas, Christian Orduz, and Hoover Rueda-Chacón
(perez2258059@correo.uis.edu.co,      juan2221931@correo.uis.edu.co,   chris-
tian.orduz@correo.uis.edu.co, hfarueda@uis.edu.co)
Our solution builds upon 3D Gaussian Splatting [57] with the gsplat
framework [115]. We improve the baseline through three complementary
components: first, we strengthen the appearance module with dropout, layer
normalization, and residual color corrections, improving extrapolation to
unseen cameras. Second, we inject dense monocular depth priors from Depth
Anything 3 [61] and optimize them with a scale-and-shift invariant depth loss
plus gradient matching, encouraging consistent geometry. Third, we ensemble

                                                                  SN2026      35

five independently trained 3DGS models with a Triangle Splatting model [47],
using SAM 3 masks [12] to favor sharper player and ball renderings while
preserving the background. A final Multi-Variate Gaussian Distribution color
transfer [41] reduces color drift under extreme viewpoints, yielding stable
renderings and consistent gains over the baseline. Code is publicly available at
https://github.com/cvail-research/soccernet-nvs-2026.


8.4   Spiideo SoccerNet Synloc

SSS-1
Boundary-Aware Adaptive Tiling and Geometric Keypoint Coupling for Metric
Athlete Localization
Thanh-Khoi Nguyen, Hoang-Phuc Nguyen, Phuong-Linh Huynh-Ha, and Minh-
Triet Tran (23120009@student.hcmus.edu.vn, nhphuc222@apcs.fitus.edu.vn, hh-
plinh22@apcs.fitus.edu.vn, tmtriet@fit.hcmus.edu.vn)
The method is based on a top-down framework for metric-scale athlete local-
ization from single calibrated broadcast frames. The pipeline addresses extreme
scale disparities through Boundary-Aware Adaptive Tiling, which dynamically
expands fixed-grid crops based on coarse YOLO26-Large detections to guaran-
tee full object containment [1, 84]. For precise localization, we adapt RTMPose-
X [53] into a two-keypoint estimator predicting only the pelvis and its ground
projection. We re-dimension the SimCC head and contract the Gated Attention
Unit to operate exclusively on this pair, enforcing their physical coupling under
perspective foreshortening. Finally, deterministic ray casting intersects the 2D
ground-projection points with the pitch plane, directly lifting predictions into
metric world coordinates without learnable height assumptions. Our method
achieves state-of-the-art performance, ranking first on the challenge leaderboard
with a LocSim score of 97.67 on the private test set.
SSS-2
PitchSeer
Mohamed Atef, Omar Fetouh, and Youssef Ghallab
(mohamed.abouelhadid@mbzuai.ac.ae,                   Omar.elsalakh@mbzuai.ac.ae,
Youssef.Ghallab@mbzuai.ac.ae)
We present PitchSeer, a two-stage top-down framework for single-frame athlete
localization in world coordinates using synthetic soccer data. Our method
combines YOLO26-pose [106] for athlete detection with ViTPose++ [111]
for fine-grained estimation of pelvis and ground-contact keypoints from
player-centered crops. The predicted ground points are projected onto the
pitch plane using the provided camera calibration parameters to recover
metric player locations, following the SynLoc benchmark formulation [6].
To better optimize localization performance in the evaluation space, we
introduce a projection-aware refinement stage that supervises projected
world-coordinate predictions with a Huber-based loss. Experimental results
show that higher-resolution 4K inference significantly improves localization
accuracy, while the proposed refinement strategy further enhances performance

36     A. Cioppa et al.

for lightweight models. The proposed pipeline effectively combines accurate
detection, transformer-based pose estimation, geometric projection, and
projection-space optimization within a compact and efficient framework for
athlete localization.
SSS-3
Tile-Consistent Detection and Pitch-Space NMS for Single-Frame Athlete Lo-
calization
Ikuma Uchida, Minori Sugimura, and Takumi Nagaya (ikuma.uchida@allclip.co,
minorex.0117@gmail.com, nagaya.takumi@image.iit.tsukuba.ac.jp)
We present FC AllClip’s submission to the Spiideo SoccerNet SynLoc 2026 chal-
lenge for single-frame, world-coordinate athlete detection and localization. Our
four-stage pipeline performs tile-based player detection with RF-DETR cross-
tile fusion via Soft-NMS, top-down pose estimation with a weighted ViTPose
ensemble, and a constant pixel shift followed by our pitch-space NMS. We make
two contributions. First, tile-consistent training and inference align the object-
scale distribution between training and deployment, preserving sensitivity to
small distant players and lifting detection AP50:95 from 0.517 to 0.878. Second,
pitch-space NMS projects pelvis-ground keypoints to the bird’s-eye view via the
ground-truth camera matrix and applies metric-aware greedy suppression, re-
moving duplicates co-located on the pitch yet distant in pixels. On the official
challenge split, our final model attains mAP-LocSim of 94.70, a +17.4 absolute
gain over the baseline, placing third on the final leaderboard.
SSS-4
Two-Stage World-Space Pose Refinement for Precise Soccer Player Localization
Parthsarthi Rawat (sarthi.rawat@gc.com)
We present a two-stage detection-and-refinement pipeline for sub-meter soccer
player localization in world coordinates from broadcast 4K images. The first
stage employs a YOLO26x [83] pose model operating at 1920 px resolution on
full 4K frames to produce player bounding boxes and coarse ground-projected
keypoint estimates.The second stage extracts a padded crop around each
detection and applies a second YOLO26x pose model at 640 px crop resolution
to regress the ground-projected keypoint with sub-pixel precision. To bridge
pixel-space training and metric-space evaluation, we derive a differentiable
coordinate transform —reversing letterbox scaling, crop offsets, and perspective
camera projection— and introduce a multi-scale LoCSim loss that jointly
penalizes world-space error at τ ∈ {0.25, 0.50, 1.0} m. The loss is injected only
into the one-to-many detection branch, leaving the one-to-one inference head
unaffected while directing gradients toward small, hard-to-localize players. On
the SpiideoSynLoc [6] challenge set, our method achieves 94.05% mAP-LocSim
at τ =1 m and 98.90% at τ =5 m.
SSS-5
High-Resolution Pose Estimation with Geometric Priors
Julian Ziegler and Mirco Fuchs (julian.ziegler@htwk-leipzig.de, mirco.fuchs@htwk-
leipzig.de)
To address the degradation of accuracy for distant subjects in broadcast

                                                                  SN2026       37

footage, we implement a two-pronged approach: first, a substantial increase in
input spatial resolution to 4k to preserve high-frequency details; second, the
integration of geometric priors derived from the camera’s vertical vanishing
point. This geometric knowledge is employed both as an auxiliary training
loss and as a deterministic post-inference correction mechanism to ensure
predicted poses align with the scene’s gravitational vector. Our empirical
results demonstrate that while the high-resolution backbone provides the most
significant boost in frame accuracy, the addition of geometric post-processing
and Non-Maximum Suppression (NMS) further refines the results and boosts
precise localization. This combined approach achieves 89.15% mAP-LocSim on
the challenge set, marking a significant improvement over the baseline.
SSS-6
MS-WBF - Multi-Scale WBF Ensemble for Player Localization
Jakub Komosa (qbakom@gmail.com)
I adopted the official Spiideo SoccerNet SynLoc baseline [6] (YOLOX-Pose
Medium with two keypoints per detection: a body anchor and a ground
pelvis projected to BEV via the per-image camera matrix). I finetuned the
baseline checkpoint for 30 additional epochs on the train split, then ran both
checkpoints at three letter-box input sizes (640, 960, 1280) for multi-scale
test-time augmentation. The six resulting predictions were combined through
a two-level Weighted Box Fusion [98] tree at IoU 0.55: per-checkpoint scale
fusion, then pairwise checkpoint fusion. The submission score threshold was set
to the F1-optimal value computed on the validation split, and all keypoints
were rescaled to native 4K coordinates as required by the evaluator. A post-hoc
per-camera breakdown revealed that the residual gap to the leading methods
is dominated by false-positive over-prediction on high-volume cameras rather
than localization error. Final challenge mAP-LocSim: 66.92.


8.5   Visual Question Answering

VQA-1
Frontier VLMs are Strong Zero-Shot Soccer Video Reasoners with Proper
Elicitation
Xingyu Zhu, Yu Zhang, Wenwu He, Yuyang Sun, Haoxuan Ma, Yongliang
Wu, Xiaogang Wang, Xinyu Ye, Zhenxiang Jiang, Yangguang Ji, and
Wenbo Zhu, Xu Yang (xingyu.zhu@nus.edu.sg, zhangyu@freedotech.com,
hewenwu@freedotech.com, neilyysun@gmail.com, hunterwrynn@gmail.com,
yongliang0223@gmail.com, wangxiaogang@swu.edu.cn, xinyuye@cs.unc.edu,
zhenxiang.jiang@u.nus.edu, yji011@e.ntu.edu.sg, wenbo_zhu@berkeley.edu,
xuyang_palm@seu.edu.cn)
The method is a task-routed VLM elicitation system for SoccerNet VQA,
built on the principle that frontier VLMs already possess strong multimodal
perception and reasoning abilities, but require task-specific scaffolding to
unlock them reliably. The pipeline routes each question to one of four elicitation
paradigms: knowledge grounding, visual prompting, reasoning decomposition,

38     A. Cioppa et al.

and temporal understanding. For factual questions, structured match metadata,
event timelines, web-grounded evidence, and task taxonomies are injected
into the context. For spatially demanding tasks, images are augmented with
visual prompts such as numbered player boxes and structured person lists. For
ambiguous reasoning tasks, observation is separated from judgment through
multi-round prompting and database-backed reference anchors. For temporal
questions, frame sampling density is adapted according to video duration and
coarse-to-fine analysis is performed when necessary. Using Gemini-3.1-Pro
as the unified reasoning engine, the method achieves 97.6% accuracy on the
500-question test set.
VQA-2
MAESTRO - Multi-Agent Expert System for Task-Routed Operations
Parthsarthi Rawat (sarthi.rawat@gc.com)
We present MAESTRO (Multi-Agent Expert System for Task-Routed
Operations), our solution to the SoccerNet VQA Challenge 2026 [77], achieving
96.0% accuracy on the held-out challenge set. The challenge presents 500
multiple-choice questions spanning 14 task categories across text, image, and
video modalities. MAESTRO is a master-router and specialist-agent pipeline
built on Claude Sonnet 4.6 [3]. A routing agent infers the task category
from each question’s material path and dispatches to one of 14 specialist
sub-agents, each with a dedicated system prompt and context pipeline. Two
knowledge sources are shared across all agents: SoccerWiki [92] for player
and club entity profiles, and the Game Dataset for match event annotations
and timestamps. Metadata-driven context construction maps material paths
directly to structured ground-truth records, making inference deterministic for
knowledge retrieval tasks. Cost-efficient inference is achieved via the Anthropic
Batch API. MAESTRO requires no task-specific fine-tuning, relying entirely on
retrieval, structured context injection, and prompt engineering.
VQA-3
MSUE - Multi-Modal Soccer Understanding Expert
Litao Li, Yibo Yu, , Yufeng Hu, Zhuo Yang, Jiali Wen, Yixin Chen, and Yixi
Zhou (seonyee@foxmail.com, 1635299640@qq.com, 1797535757@qq.com,
1115237279@qq.com,           1583412876@qq.com,           2762227829@qq.com,
1140977318@qq.com)
We propose MSUE, a modular multi-expert framework for SoccerNet VQA.
MSUE builds 32,151 high-quality instruction samples by converting soccer
text, image, and video data into unified caption and MCQ formats, followed by
multi-VLM consistency filtering and task-guided dialogue synthesis. The model
adopts a two-stage adapted Qwen3-VL-32B backbone, using full-parameter
caption tuning for domain visual semantics and LoRA-based VQA tuning
for instruction alignment. A Qwen3-4B router dispatches each question to
specialized text, image, or video experts, which integrate the fine-tuned
visual backbone with SoccerWiki and SoccerReplay retrieval for grounded
reasoning. Failure-aware modules further handle jersey color, commentary, and
background-knowledge QA. MSUE achieves 0.95 accuracy on the SoccerNet

                                                                SN2026      39

VQA benchmark, demonstrating the effectiveness of expert routing and
retrieval-augmented multimodal adaptation.
VQA-4
Task-Adaptive SoccerAgent for 2026 SoccerNet VQA
Yuki Nakamura, Shun Makino, Atom Scott, and Rio Watanabe
(yuki.nakamura@playbox.co,       shun.makino@mixi.co.jp,     atom@playbox.co,
rio.watanabe@mixi.co.jp)
Our method builds on SoccerAgent by selectively updating task-specific modules
while preserving effective baseline chains. We use Gemini 3.1 Pro Preview as
the orchestrator. For image-based QA, we replace the face recognition module
with InsightFace to improve player identification. Jersey number recognition
combines ViTPose-based body localization, PARSeq OCR, and voting-based
aggregation for robust number prediction. For the Game state relevant task, we
use RF-DETR and SAM2 to extract player clips, then estimate player roles
with an LLM. Video-based tasks are enhanced with speech transcription and
time-windowed match-history retrieval, enabling better alignment between
visual evidence, commentary, and match context. For visually holistic tasks
such as camera status, replay grounding, and multi-view foul recognition, we
use direct multimodal inference to avoid unnecessary long chains. This pipeline
achieved 90.2% on CHALLENGE, reaching 4th place in the SoccerNet VQA
task. Future work will extend retrieval beyond SoccerWiki and reduce runtime
through toolchain pruning.
VQA-10
DREAM - Dynamic Reasoning with Experience-Augmented Memory for
SoccerNet 2026-VQA
Thanh-Nhan Vo, Thanh-Khoi Nguyen, Trong-Thuan Nguyen, Trung-Hoang Le,
and Minh-Triet Tran (vtnhan@selab.hcmus.edu.vn, ntkhoi@selab.hcmus.edu.vn,
ntthuan@selab.hcmus.edu.vn, lthoang@fit.hcmus.edu.vn, tmtriet@fit.hcmus.edu.vn)
We propose DREAM, our novel approach to the SoccerNet Challenge 2026-
VQA, which redefines the idea of sports multimedia understanding through
the integration of structured strategic search and experience-driven learning.
DREAM fundamentally treats complex multi-modal queries as state-space
exploration using a dynamic DFS-based multi-agent reasoning tree. The
framework allows coordinated LLM agents to decompose complex soccer
questions into sequential sub-tasks, backtracking and adapting when local
reasoning paths fail. To overcome repetitive errors in this search space,
we propose an experience-driven episodic memory module. An auxiliary
critic analyzes past training failures offline to create succinct correction
guidelines that the agent dynamically retrieves during inference. By proactively
conditioning the search context, this memory module mitigates hallucinations
and effectively guides the DFS path toward an optimal solution. Coupled with
majority-voting self-consistency decoding, the framework achieves a remarkable
87% overall accuracy on the SoccerBench challenge set.
VQA-11
Robust SoccerNet VQA via Task-Specific Tool Refinement

40     A. Cioppa et al.

Wonjun Heo and Kwanyong Park (heodnjswns40@uos.ac.kr, kwany-
ong.park@uos.ac.kr)
We improve SoccerAgent with task-specific refinements that reduce open-ended
answer generation, long-context matching errors, and dependence on individual
samples. For the Camera Detection tool, question options filter few-shot
examples, constrain output instructions, and restrict answer parsing, so the
model selects only among valid camera labels. For the Replay Grounding tool,
we reformulate the task from index generation over long multimodal contexts
into retrieval: the replay and each candidate clip are encoded independently
using Qwen3-VL-Embedding-8B, and the source clip is selected by cosine
similarity. For counting players and referees, our new Grounding Count tool
employs task decomposition, replacing direct numeric prediction with color
voting, rule-based query parsing, person grounding, and deterministic role and
color filtering. For the Face Recognition tool, we aggregate face embeddings
from usable reference images and match query images based on minimum
distance, reducing dependence on individual frames. These refinements yield a
controlled, evidence-based, and robust VQA pipeline.
VQA-15
Task-Adaptive Multimodal Reasoning for SoccerNet Visual Question Answering
Youngseon Kim and Jongmin Lee (thsu1084@cau.ac.kr, jmlee@cau.ac.kr)
We present a task-adaptive multimodal reasoning pipeline for SoccerNet
Visual Question Answering. Instead of applying a single model uniformly
to all questions, our system selects different solving strategies according to
the main bottleneck of each task. For background-knowledge questions, it
retrieves soccer-domain facts and verifies answers using compact evidence. For
image-based knowledge questions, it grounds visual entities with CLIP and
FAISS before connecting them to textual records. For localized visual tasks,
the pipeline applies task-specific modules such as camera-view classification,
jersey-number aggregation, scoreboard cropping, and small-object reasoning.
For video and commentary-based tasks, it combines commentary retrieval,
rule-based event analysis, dynamic few-shot prompting, and multimodal
fallback with stronger models when evidence is weak or ambiguous. This design
improves robustness by combining domain knowledge, visual grounding, textual
evidence, and conservative fallback decisions across diverse SoccerNet VQA
question types.
