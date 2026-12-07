<!-- source: library/preprints/arXiv/2026/2026 - SpoTTA Precise Event Spotting Through Practical Test-Time Adaptation - Sait et al.pdf -->
<!-- item: https://arxiv.org/abs/2612.07256 -->
<!-- authors: Ahmad Sait, Shyma Alhuwaider, Merey Ramazanova, Andrés Villa, Abdelrahman Eldesokey, Anthony Cioppa, Katie Mills, Johsan Billingham, Kerry Peek, Bernard Ghanem, Silvio Giancola -->
<!-- machine conversion from the stored PDF via pdftotext, 2026-12-07; equations, tables and figures are NOT preserved - consult the PDF for those -->

# SpoTTA: Precise Event Spotting Through Practical Test-Time Adaptation

                                                SpoTTA: Precise Event Spotting Through Practical Test-Time Adaptation

                                           Ahmad Sait1 , Shyma Alhuwaider1 , Merey Ramazanova1 , Andrés Villa1 , Abdelrahman Eldesokey1 ,
                                         Anthony Cioppa2 , Katie Mills3,4 , Johsan Billingham3 , Kerry Peek3,5 , Bernard Ghanem1 , Silvio Giancola1
                                                     1
                                                    King Abdullah University of Science and Technology 2 Université de Liège 3 Fédération
                                                  Internationale de Football Association 4 Sheffield Hallam University 5 University of Sydney
arXiv:2612.07256v1 [cs.CV] 4 Dec 2026




                                                                                                                                        Realistic Shifts

                                            Source Distribution                           Viewpoint Shift         Gender Shift                   Environmental Shift    Technology Shift
                                            Wide shot · Clear sky · Women · Digital       Wide shot to Close-up   Women to Men                   Clear sky to Rain      16:9 Digital to 4:3 Analog




                                            Practical Test-Time Adaptation




                                         2018                                                            2015                    2010                          2007                   1991           1990
                                                                                                                  Unlabeled test stream


                                        Figure 1. Only time will show you how the world changes, not another synthetic benchmark. We show how 3 decades of footage
                                        provide realistic examples of natural shifts, caused by changing broadcast technology, camera viewpoints, athlete genders, environmental
                                        conditions, and more. SpoTTA enables unsupervised online adaptation of precise event spotting models to continually shifting distributions.


                                                                                      Abstract                                      malization statistics near their frozen source values, and
                                                                                                                                    (3) a drift-adaptive teacher update scheduler. We evaluate
                                                                                                                                    SpoTTA on an historical World Cup dataset HistWC that
                                        The task of precise event spotting consists in locating the                                 covers three decades of naturally shifting football broad-
                                        exact frames at which events occur in a long, untrimmed                                     cast, with frame-level header annotations. Our results show
                                        video. Across a realistic dataset of historical football                                    that SpoTTA robustly handles a long stream of era transi-
                                        footage, visual shifts caused by new camera viewpoints, en-                                 tions and distribution shifts without collapsing, raising av-
                                        vironmental conditions, athlete genders and broadcast tech-                                 erage tight mAP from the unadapted source model’s per-
                                        nology can hinder spotting performance. Moreover, when                                      formance of 48.03 to 52.02, enabling consistent automated
                                        events are sparse throughout the game, self-training can re-                                analysis of historical football footage.
                                        inforce biased predictions toward the dominant background
                                        class. To address these limitations, we propose SpoTTA, a
                                        practical test-time adaptation framework for precise event                                  1. Introduction
                                        spotting that addresses continuous visual drift and extreme
                                        event sparsity. SpoTTA introduces (1) a confidence-gated                                    Precise event spotting (PES) identifies the frames at which
                                        action-clip memory bank that concentrates the self-training                                 events occur in a long, untrimmed video [10]. Recent meth-
                                        signal on the sparse event clips, (2) an adaptive source-                                   ods have improved spotting across sports [4, 5, 17, 30, 33,
                                        free batch-normalization tether that pulls the running nor-                                 40], but performance can degrade when test footage differs
from the training data [2]. In a continuous video stream, the       1. We define the problem of practical test-time adaptation
visual distribution, also called domain, can shift continually         for precise event spotting, focusing on the challenges of
while the events of interest occupy only a small fraction of           continuous distribution shifts and extreme event sparsity.
frames. These challenges are particularly evident in histor-        2. We propose SpoTTA, a source-free test-time adapta-
ical football broadcasts, as illustrated in Figure 1, where            tion method that combines a confidence-gated action-
the scenes depict changes in camera work, match condi-                 clip memory bank, a source-statistics tether, and a drift-
tions, broadcast technology, as well as differences between            adaptive teacher update scheduler.
women’s and men’s tournaments, among other factors.                 3. We evaluate SpoTTA across 15 historical FIFA World
    Test-Time Adaptation (TTA) addresses domain shift by               Cup tournaments with naturally occurring distribution
adapting a pre-trained model to unlabeled target data during           shifts, showing consistent improvements over the source
inference, without requiring access to the original training           model and existing TTA methods.
data. However, many early TTA methods assume that test
samples arrive as independent and identically distributed           2. Related Work
(i.i.d.) batches from a fixed target distribution [20, 32, 38].     Precise Event Spotting (PES). PES localizes events at in-
Historical sports broadcasts break these assumptions, as            dividual frames in long, untrimmed videos, with applica-
consecutive frames are temporally correlated while visual           tions in football [5, 8, 41], diving, skating, tennis, and floor
distributions shift continually across different eras, envi-        exercise [16, 17, 31, 33, 42, 45]. Early approaches used pre-
ronments, and broadcast technologies. Practical Test-Time           extracted frame features [7, 8, 34, 48], while recent end-to-
Adaptation (PTTA) addresses these conditions, with meth-            end methods jointly learn visual representations and tem-
ods such as RoTTA and its follow up works developed pri-            poral localization. T-DEED [42] uses multi-scale temporal
marily for image classification [12, 15, 47]. Evaluating            modeling, whereas AdaSpot [43] allocates high-resolution
PTTA for precise event spotting, however, requires long             processing to informative regions. To address foreground–
video streams with sparse and precisely annotated events            background imbalance, Santra et al. [31] explore spatio-
and naturally occurring distribution shifts. Existing PES           temporal refinement and contrastive learning, while E2E-
benchmarks primarily focus on event localization [5] or             Spot [17] increases foreground loss weights. Building on
cross-domain transfer [2], without evaluating long-horizon          E2E-Spot, SpoTTA addresses the complementary challenge
adaptation across successive, naturally evolving domains.           of adapting precise event spotting to historical broadcasts
Our work study this problem across decades of historical            with evolving visual distributions and sparse events.
broadcasts, where the same event type appears under chang-          Test-Time Adaptation (TTA). TTA adapts pre-trained
ing visual conditions. One straightforward approach is to           models to unlabeled target data during inference [20, 38],
adapt RoTTA [47] to PES and use its category-balanced               commonly by adjusting normalization statistics [20, 22,
memory to replay both event-containing and background               25, 32, 35] or minimizing prediction entropy [27, 28, 38].
clips. Yet, even an event-containing clip consists mostly of        While these methods often assume independent samples
background frames [17], so balancing clips can still leave          from a stationary target distribution, real-world streams ex-
the frame-level training signal dominated by background.            hibit temporal correlations and evolving distributions [6,
Our adaptation of RoTTA for precise event spotting, which           47]. Practical TTA (PTTA) addresses these non-i.i.d. con-
we call RoTTA-Spot, underperforms compared to the un-               ditions [12, 15, 36, 39, 47]. For instance, CoTTA [39]
adapted source model under continuous adaptation on an              enforces teacher–student consistency across augmented in-
historical World Cup dataset.                                       puts, while UnMix-TNS [36] maintains similarity-aware
    Motivated by these findings, we propose SpoTTA, a               normalization statistics. However, PTTA methods are pri-
robust, source-free practical test-time adaptation method           marily evaluated on image classification benchmarks [11,
for precise event spotting under continual domain shift             14, 47], which do not capture the extreme foreground–
which introduces three components: (1) a confidence-                background imbalance of precise event spotting. Video
gated action-only memory that concentrates self-training on         TTA has been explored for action recognition under syn-
sparse events, preventing background frames from dominat-           thetic corruptions [19, 23] and temporal action localization
ing the adaptation signal, (2) an adaptive source-free batch-       using vision–language models, as in T3AL [21]. Unlike
normalization statistics tether (i.e., an elastic rope) that lim-   these approaches, SpoTTA targets precise frame-level event
its normalization drift, and (3) a drift-adaptive exponential       spotting under continual distribution shifts, explicitly ad-
moving average scheduler that adjusts teacher updates in            dressing temporal correlation and event sparsity.
response to distribution shifts. Under continuous adapta-           Memory-Augmented Adaptation. Memory-based PTTA
tion on HistWC, SpoTTA outperforms the unadapted source             mitigates forgetting in non-i.i.d. streams by replaying se-
model on all 15 historical test tournaments, raising average        lected target samples. NOTE [11] uses prediction-balanced
tight mAP from 48.03 to 52.02. Our contributions are:               reservoir sampling, SoTTA [12] selects confident class-
balanced samples, and RoTTA [47] additionally consid-            framework. The framework maintains a student with pa-
ers timeliness and uncertainty. Other approaches priori-         rameters θS and an EMA teacher with parameters θT . The
tize prediction consistency [46], sample diversity [1, 24],      teacher produces pseudo-labels that supervise the student
or distributional coverage [3, 37]. Teacher–student frame-       on memory samples, and its parameters are updated to-
works complement memory replay through EMA-generated             ward the student’s after each adaptation step with EMA
pseudo-labels, as in RoTTA [47] and ResiTTA [49], which          rate ν. However, applied directly to precise event spotting,
additionally aligns target normalization statistics with their   RoTTA-Spot underperforms compared to the source model
source values. For video adaptation, MC-TTA [44] main-           under continuous adaptation.
tains teacher and student feature memories for multimodal           We attribute this degradation to two properties of the
prototype alignment. However, these strategies do not ex-        task. The first is event sparsity: events occupy a tiny frac-
plicitly address the extreme frame-level imbalance of pre-       tion of frames, so memory and pseudo-labels are dominated
cise event spotting, where even event-containing clips con-      by background, and self-training reinforces this class. The
sist mostly of background [17]. SpoTTA addresses this lim-       second is visual drift: the input distribution shifts over the
itation through confidence-gated action memory, comple-          stream, causing the teacher and the running normalization
mented by source-tethered normalization and drift-adaptive       statistics to lag behind or diverge from the source.
teacher updates to stabilize continual adaptation.                  To address these limitations, SpoTTA extends RoTTA-
                                                                 Spot with three components, each targeting these challenges
3. Methodology                                                   (Figure 2): (1) a confidence-gated action-clip memory bank
                                                                 that retains only clips with confident action predictions,
3.1. Problem Definition                                          concentrating self-training on sparse events; (2) a source-
Precise Event Spotting (PES). PES aims to localize and           statistics tether that constrains the running normalization
classify events at exact timestamps in long, untrimmed           statistics toward their frozen source values, limiting the
video streams [10]. We decompose a video stream in clips         effects of visual drift and event sparsity; and (3) a drift-
V = (x1 , x2 , . . .), where xk denotes the k-th clip. For C     adaptive teacher update scheduler that adjusts the teacher’s
event classes, each frame j has a ground-truth label yk,j ∈      update rate ν in response to changes in the input distribu-
{0, 1, . . . , C}, where 0 denotes background and c > 0 de-      tion.
notes an event of class c. The model predicts frame-level        3.3. Gated Action-Only Memory
class probabilities from which event timestamps and classes
are extracted. In this work, we focus on binary header spot-     A clip in our stream spans roughly one hundred frames,
ting (C = 1), with event probability pk,j ∈ [0, 1].              of which at most a few depict an action. Even clips that
Practical Test-Time Adaptation for PES. Following                contain an action are therefore dominated by background,
RoTTA [47], we consider a practical test-time adaptation         and clips with no event yield pseudo-labels that are entirely
(PTTA) setting in which a source-pretrained model adapts         background. To avoid filling the memory with such clips,
online to the continuous stream V of temporally correlated       SpoTTA admits a clip xk to the CSTU memory only if at
and unlabeled video clips xk . The stream spans succes-          least one of its frames has a predicted event probability pk,j
sive target distributions Pδ , where δ indexes latent distri-    at or above an event-confidence threshold τ :
butions whose transitions are unknown to the model. These
distributions can shift due to changes in visual conditions,                            max pk,j ≥ τ,                      (1)
                                                                                          j
camera viewpoints, and video quality. Moreover, events              The memory thus acts as an action-focused buffer: its
are sparse relative to background frames, making unsuper-        entire capacity is devoted to clips predicted to contain
vised adaptation prone to background-dominated predic-           events, which increases exposure to sparse events during
tions. Our objective is to maintain accurate frame-level         self-training.
event spotting throughout the evolving stream, without ac-
cess to source training data or target labels.                   Memory-driven student update. The student is updated
                                                                 after every U admitted clips, using augmented samples
3.2. SpoTTA overview
                                                                 drawn from the memory, following the augmentation-driven
SpoTTA builds on RoTTA [47], a test-time adaptation              robust training of RoTTA [47]. We retain RoTTA’s timeli-
(TTA) method designed for continually shifting input             ness reweighting strategy, which scales each sample’s con-
streams. We adapt it to precise event spotting, yielding a       tribution to the training loss according to its age in memory.
baseline we call RoTTA-Spot. RoTTA-Spot supplies the
core adaptation components: a category-balanced sampling         3.4. Source-Tethered RobustBN
with timeliness and uncertainty (CSTU) memory, Robust            RobustBN [47] updates each BatchNorm layer’s statistics
Batch Normalization (RobustBN), and a teacher–student            using an exponential moving average (EMA) of incoming
                                                                                                                                                                                                                  B
                                                              A    Confidence-Gated Action-Only Memory
                                                                   gate

                                                                                                                                                                                                        Teacher
                                                                          ✓
                                                                                                                                                       augment
                                                                                                                                                                                                                             timeliness-weighted
                                                                          ✗                                                                                                                                  C                 consistency loss

        Action-containing clip
                                     Teacher              1   accept          2    score                  3       select candidate                           4    replace if better

                                  (pseudo-label)                                                                                                                                                                  B                       update
                                                                                  ℋnew                                                                           if ℋ_new < ℋ_cand
                                                                       ✓                           ℋ = 0.30     ℋ = 0.62      ℋ = 0.87      ℋ = 0.41


                                                                                                                                                                       replace


                                                                                                                                                                                                        Student
                                                                                                                           highest ℋ                         else discard
                                                                           ℋ = age + uncertainty                           (worst sample)



    B     Tethered RobustBN                                        Source                                       C Drift-Adaptive EMA Scheduler
                                                                                                                 B          Drift-Adaptive EMA Scheduler
    v
                                                                                                                               student          teacher                                                      student                   teacher
                                                                                                                                                       EMA                                                                   EMA
                                                                   RobustBN
                                                                                                                                         student         EMA         teacher                            student        EMA      teacher
                                  Sn+2             Sn+1            Tethered RobustBN                                                 small shift = slow update                                                    large shift = fast update
                                                                                                                  update rate
                                                                       Memory-batch update
                                                                                                                                 small shift → slow update                                             large shift → fast catch-up
              Sn+3                                                                                              update rate


                                  S̃ n+2    S̃ n+1                                                                                                                                                                                                 time



                         S̃ n+3                                   Sn
                                                                                                              Video Stream

                                           S0
                                                                                           μ                                         small visual shift                          distribution shifts              large visual shift
                                                                                                                                                                                                                                 stream → time




Figure 2. SpoTTA Overview. (A): Confidence gate admits clips containing at least one high-confidence event prediction into the action-
only CSTU memory, concentrating self-training on sparse events (Section 3.3). (B): During adaptation, the source tether pulls the Ro-
bustBN running statistics Sn , Sn+1 , Sn+2 , ... of both the student and teacher toward their frozen source values S0 , using a layer-specific
strength ρl (Section 3.4), resulting in source-tethered statistics used for normalization by Sen . (C): After every U admitted clips, the stu-
dent is updated using augmented memory samples and a timeliness-weighted loss. A drift-adaptive EMA scheduler adjusts the teacher’s
update rate based on changes in normalization statistics relative to their recent history, without requiring knowledge of domain boundaries
(Section 3.5).


batch statistics at rate α, promoting steadier adaptation.                                                         tation step n by Sn , and the resulting source-tethered statis-
However, even with filtering, these updates can accumulate                                                         tics used for normalization by Sen . For each RobustBN layer
and reflect changes in class proportions, making normal-                                                           l and channel c, we retain the source’s mean and variance
ization sensitive to label shift, which causes RoTTA-Spot                                                                    l
                                                                                                                   (µls,c , vs,c ) from the model checkpoint. We also maintain
to collapse (Refer Section 4.3). Our goal is to adapt to                                                           target’s (denoted as t) statistics (µlt,c , vt,c
                                                                                                                                                                l
                                                                                                                                                                    ), and it is initial-
changes in the input distribution while limiting this sensi-                                                                                          l       l
                                                                                                                   ized with the source statistics (µs,c , vs,c ).
tivity and preserving source information. We therefore turn                                                            At adaptation step n, RobustBN produces the intermedi-
to recent TTA methods that combine source and target nor-                                                          ate statistics Sen by updating the target statistics using the
malization statistics [22, 35, 49]. TEMA [35] introduces                                                           current memory-batch’s (denoted as b) feature mean and
source-directed rectification to constrain divergence from                                                         variance as (µlb,c , vb,c
                                                                                                                                          l
                                                                                                                                             ):
the source statistics. Motivated by these complementary
                                                                                                                                                                                                 l,(n−1)
mechanisms, we combine RobustBN’s gradual adaptation                                                                                                    µlt,c = (1 − α)µt,c                                       + αµlb,c ,                         (2)
with TEMA’s source-directed tethering, enabling normal-                                                                                                   l             l,(n−1)     l
ization to track distributional changes while limiting drift                                                                                             vt,c = (1 − α)vt,c     + αvb,c .                                                            (3)
from the source statistics. Specifically, we apply the tether                                                      We then obtain the source-tethered statistics Sn by mixing
to RobustBN’s EMA target statistics in both the student and                                                        the intermediate statistics Sen with the frozen source statis-
EMA teacher.                                                                                                       tics S0 , using a layer-specific source tether weight ρl :
                                                                                                                       µ̃lc = (1 − ρl )µlt,c + ρl µls,c ,                                  (4)
Source-tethered normalization statistics. We denote the                                                                                                                                   2
                                                                                                                           ṽcl = (1 − ρl )ṽt,c
                                                                                                                                             l         l
                                                                                                                                                           + ρl (1 − ρl ) µ̃lt,c − µls,c .
                                                                                                                                                                                        
normalization statistics of the frozen source s by S0 , and                                                                                      + ρl vs,c
the intermediate statistics produced by RobustBN at adap-                                                                                                                                  (5)
The updated target statistics (µ̃lt,c , ṽt,c
                                          l
                                              ) are stored as the tar-   the student is optimized toward a collapsed teacher. We
get running statistics for the next adaptation step.                     therefore tether both networks to the source.
    A larger ρl gives the frozen source statistics greater influ-
ence over normalization at layer l. This is intended to pull             3.5. Drift-Adaptive EMA Scheduler
the target normalization statistics towards the source statis-           RoTTA-Spot updates its EMA teacher toward the student
tics to limit normalization drift while still allowing the layer         after every adaptation step at a fixed rate ν. The rate ν sets
to incorporate target information.                                       how quickly the teacher absorbs new information, and since
    To determine ρl , we approximate each channel’s features             the teacher produces the pseudo-labels, it directly affects the
as a Gaussian distribution and measure the divergence be-                quality of supervision. A small ν makes the teacher lag be-
tween its target and source statistics. The symmetric KL di-             hind visual drift, so its pseudo-labels become stale. A large
vergence for layer l, recorded during adaptation step n − 1,             ν makes it follow noisy student updates, which destabilizes
is the sum across its Cl channels:                                       training. A single fixed ν therefore cannot balance (1) sta-
             Cl
                                                                         ble adaptation while the stream is stationary with (2) rapid
                                                                         response when it drifts.
                                                               
 (n−1)                                         l,(n−1) l,(n−1)
             X
gl       =         DSKL N (µls,c , vs,c
                                    l
                                        ), N (µt,c    , vt,c   ) .
             c=1
                                                                             Prior work has used divergence between batch-
                                                     (6)                 normalization statistics to guide test-time adaptation. Niloy
    We standardize the divergences across the RobustBN                   et al. [26] compare current and running statistics to detect
layers of both networks and clamp the resulting z-scores                 domain changes and Shift-Aware [13] adjusts its adaptation
  (n−1)                                                                  rate according to estimated shift severity.
zl      to [−1, 1]. Each clamped z-score is mapped to a
                (n)                                                          Building on these ideas, we use the memory-batch fea-
source weight ρel for adaptation step n:
                                                                         ture statistics to modulate the teacher’s EMA rate ν accord-
               (n)       m (n−1)                                         ing to how unusual the current drift is relative to recent his-
             ρel     =    (z     + 1),           m = 0.5.         (7)
                         2 l                                             tory. We treat changes in feature statistics as a proxy for
                                                                         drift in the target distribution Pδ . At each model update,
  From the second adaptation step onward, we smooth the
                                                                         triggered after every U admitted action clips, the teacher
mapped weights:
                                                                         processes the unaugmented memory batch. For each Ro-
          ρl
             (n)
                   = 0.9 ρl
                           (n−1)          (n)
                                   + 0.1 ρel ,      n ≥ 2.        (8)    bustBN layer l and channel c, we measure the Symmet-
                                                                         ric Kullback-Leibler (SKL) divergence between the current
    Before the first adaptation step, all recorded divergences           memory-batch feature statistics and the previous target run-
are initialized to zero, resulting in a z-score of zero for ev-          ning statistics. We average these divergences across the Cl
ery layer. Consequently, the tether weight for every layer               channels in the layer:
                          (1)
at the first update is ρl = m/2 = 0.25. The mapping                                    Cl
allows layers with larger relative source–target divergences                       1 X
                                                                                          DSKL N (µlb,c , vb,c
                                                                                                           l
                                                                                                               ), N (µlt,c , vt,c
                                                                                                                              l
                                                                                                                                   
                                                                            dl =                                                  ) .    (9)
to receive a stronger contribution from the source statistics.                     Cl c=1
    This conservative weighting is motivated by the sparsity
of action frames in the video stream. Although the mem-                     Following the aggregation structure of [26], we average
ory prioritizes clips with confident action predictions, most            the layer-wise divergences across the teacher’s L RobustBN
frames within those clips are background. We therefore use               layers to obtain the global drift:
the source statistics to pull the normalization statistics of the
                                                                                                            L
layers with larger relative source–target divergences back to                                          1X
                                                                                                  d=      dl .                          (10)
source statistics to prevent model collapse as the feature dis-                                        L
                                                                                                          l=1
tribution changes.
                                                                            Rather than using d directly, we standardize it against a
Teacher-student tethering. The teacher’s weights are an                  running baseline to measure how unusual the current drift is
EMA of the student’s, but its normalization statistics are               relative to recent updates. We maintain exponential moving
not: each network estimates running statistics from its own              averages of the drift mean d¯ and variance v̄, updated at each
forward passes, so the two drift independently. Tether-                  step with rate γ:
ing only the student would leave the teacher exposed to
collapse, which matters because the teacher produces the                                   d¯ = (1 − γ) d¯ + γ d                        (11)
pseudo-labels that drive memory admission and the targets                                                           ¯2
                                                                                           v̄ = (1 − γ) v̄ + γ (d − d)                  (12)
the student is trained against. If its statistics drift toward
the background-dominated target, its predictions collapse to                More over the z-score measures how many standard de-
background, the memory stops retaining action clips, and                 viations the current drift lies from the recent average.
                                                                   RoTTA. Further details on the baseline adaptations methods
                           d − d¯                                  are provided in the supplementary material.
                         z=√                               (13)
                             v̄ + ϵ                                Source Model. We leverage E2E-Spot [17] as the pre-
  This is passed through a sigmoid to produce the effective        cise event spotting method, trained on footage from the
EMA rate:                                                          2019 FIFA Women’s World Cup (FWWC2019). The model
                                                                   performs binary frame-level classification, distinguishing
   νeff = νbase + (νmax − νbase ) · σ(κ (z − zthresh ))    (14)    headers from background. All adaptation methods share the
                                                                   same pre-trained source checkpoint and differ only in their
   where κ controls the sigmoid steepness, zthresh is the z-       test-time adaptation strategies.
score threshold, νbase is the lower bound on the EMA update        Evaluation Protocols. We evaluate all adaptation methods
rate, and νmax is the upper bound.                                 on the final matches of the 15 previous World Cup tourna-
   After the student is updated using the distillation loss, the   ments from 2018 to 1990, containing 1,845 timestamped
resulting rate updates the teacher parameters θT towards the       header annotations, under two TTA protocols. (1) Con-
updated student parameters θS :                                    tinuous adaptation processes the tournaments sequentially
            (n)                (n−1)          (n−1)                in reverse chronological order, without resetting the model
           θT     = (1 − νeff )θT      + νeff θS      .    (15)    nor its adaptation state between tournaments. This protocol
                                                                   evaluates long-horizon adaptation under successive natural
   When the current drift is high relative to its recent his-
                                                                   distribution shifts. (2) Episodic adaptation resets the model
tory, νeff increases, allowing the teacher to blend in student
                                                                   and all adaptation state to their initial source configuration
updates more quickly. As the drift becomes less unusual
                                                                   before each tournament, evaluating adaptation to individual
relative to its recent average, νeff decreases toward νbase .
                                                                   target distributions without accumulated cross-tournament
This provides a short-term adaptation boost in response to
                                                                   updates. All methods follow a predict-then-adapt paradigm,
distribution shifts without requiring knowledge of domain
                                                                   which means that predictions for each incoming batch are
boundaries.
                                                                   produced before the model adapts on this batch, and the
                                                                   batch is not inferred a second time. Following [9], we re-
4. Experiments
                                                                   port per-tournament tight mean Average Precision (mAP),
4.1. Experimental Setup                                            computed by integrating AP over temporal tolerance win-
                                                                   dows ranging from 1 to 5 seconds.
Dataset. We evaluate SpoTTA on the Historical World Cup
(HistWC) dataset. The HistWC finals evaluation set spans           Implementation Details. Videos are sampled at 2 fps and
18 FIFA World Cup tournaments from 1990 to 2023 and                we infer 100-frame clips with 50-frame overlap. Incom-
contains 2,192 timestamped header annotations following            ing batches contain eight clips, except for CoTTA, which
the consensus protocol of Peek et al. [29]. Unlike estab-          only uses four. Adaptation is done per world cup domain,
lished TTA benchmarks that primarily rely on synthetic per-        which means batches only contains samples from a sin-
turbations [14, 18], HistWC contains natural distribution          gle distribution. SpoTTA uses a CSTU memory contain-
shifts arising from changes in broadcast technology, envi-         ing up to eight clips and a confidence gate threshold of
ronmental conditions and camera viewpoints, among oth-             τ = 0.7. Adaptation is triggered after every U = 2 clips
ers. This makes HistWC a realistic test bed for studying           passing the confidence gate. Each adaptation update per-
long-horizon adaptation under naturally changing distribu-         forms one Adam update on the student’s BatchNorm affine
tions. Further dataset details are provided in the supplemen-      parameters, with learning rate 10−3 . We use target-statistics
tary material.                                                     momentum α = 0.05, cap the layer-wise tether strengths
TTA Baselines. We compare SpoTTA against the un-                   ρl at m = 0.5, and smooth them with update rate 0.1.
adapted source model and five other TTA baselines.                 For the teacher’s EMA rate νeff , we set νbase = 0.001,
TENT [38] minimizes prediction entropy by updating                 νmax = 0.02, γ = 0.2, κ = 10, and zthresh = 1. Ex-
batch-normalization affine parameters. TEMA [35] in-               periments ran on a single NVIDIA GB10 GPU.
corporates frozen source statistics into target normaliza-
                                                                   4.2. Main Results
tion, while UnMix-TNS [36] maintains separate normal-
ization components to handle correlated test samples.              Continuous Adaptation. Table 1 reports tight mAP when
CoTTA [39] uses augmentation-averaged teacher predic-              adaptation state is retained across tournaments processed
tions and stochastic restoration of source weights to limit        from 2018 to 1990. Under the continuous protocol, SpoTTA
error accumulation. RoTTA-Spot is our adaptation of                achieves the highest mean score of 52.02 ± 0.15 tight mAP,
RoTTA [47] to clip-based action spotting and serves as our         exceeding the source model (48.03) by 3.99 points. Overall,
direct baseline using the original RobustBN, a category-           SpoTTA improves on the source in 13 of the 15 tournaments
balanced CSTU memory, and teacher-student updates from             and achieves the best per-tournament score among all eval-
Table 1. Continuous test-time adaptation on HistWC finals. The source model is trained on FWWC2019 and achieves 57.9 tight
mAP on the source domain. The 15 test tournaments are processed in reverse chronological order, with adaptation state carried across
tournaments. Results are averaged over five seeds. The best and second-best scores in each column are bold and underlined, respectively.

Method             2018 2015 2014 2011 2010 2007 2006 2003 2002 1999 1998 1995 1994 1991 1990                                    Mean
Source              51.9   56.1   53.3   54.2   53.8    49.5   48.5   48.4   43.5   46.3   41.9    37.9   40.6   57.0   37.6     48.03
TEMA [35]           54.7   56.2   49.7   51.3   55.6    51.4   49.2   47.4   44.1   50.0   39.5    39.2   44.9   54.1   39.6   48.45±0.00
CoTTA [39]          49.8   56.5   49.6   50.5   51.1    47.5   45.8   46.9   48.3   49.3   43.9    42.0   48.0   54.2   48.1   48.77±0.16
UnMix-TNS [36]      48.7   54.3   51.1   50.6   52.4    50.3   45.9   46.8   39.3   46.2   40.0    35.4   40.0   53.7   35.2   45.99±0.77
RoTTA-Spot [47]     53.5   53.8   48.5   50.3   52.8    50.8   48.2   44.2   41.7   47.7   40.9    36.8   43.3   51.6   37.3   46.76±0.15
TENT [38]           44.2   32.1    7.4    9.1    4.0     0.0    9.1    0.0    9.1    0.0    0.0     0.0    0.0    0.0    0.0    7.66±0.00
SpoTTA (Ours)       54.4   58.0   50.5   51.1   56.8    51.9   51.4   51.0   48.0   48.7   47.0    44.7   52.8   58.1   56.1   52.02±0.15

Table 2. Episodic test-time adaptation on HistWC finals. The source model is trained on FWWC2019 and achieves 57.9 tight mAP on
the source domain. The model and adaptation state are reset to their initial source configuration before each of the 15 test tournaments.
Results are averaged over five seeds. The best and second-best scores in each column are bold and underlined, respectively.

Method             2018 2015 2014 2011 2010 2007 2006 2003 2002 1999 1998 1995 1994 1991 1990                                    Mean
Source              51.9   56.1   53.3   54.2   53.8    49.5   48.5   48.4   43.5   46.3   41.9    37.9   40.6   57.0   37.6     48.03
TEMA [35]           54.7   56.8   50.4   51.8   55.4    50.6   48.4   46.2   45.0   49.3   40.2    37.3   44.3   53.7   39.7   48.25±0.00
CoTTA [39]          49.8   56.1   48.3   48.1   50.6    48.9   42.7   43.1   45.1   45.9   35.0    37.2   40.7   50.7   41.9   45.60±0.12
UnMix-TNS [36]      48.7   54.4   51.2   50.2   53.2    50.0   46.0   46.2   40.8   45.8   39.5    38.2   38.7   54.6   36.8   46.27±1.47
RoTTA-Spot [47]     53.5   55.4   47.4   52.8   52.7    49.4   46.4   44.7   44.2   47.0   41.8    36.7   41.4   54.2   37.9   47.02±0.09
TENT [38]           44.2   53.3   40.6   39.3   46.8    41.6   38.7   39.2   42.1   40.4   33.9    37.9   34.3   43.3   30.2   40.38±0.00
SpoTTA (Ours)       54.4   57.6   49.4   53.2   57.6    47.5   48.2   47.6   46.9   49.1   43.9    43.1   40.3   53.0   41.8   48.90±0.04


uated models in 10 of them. CoTTA is the strongest com-                46.27. CoTTA drops from 48.77 to 45.60 mAP under reset,
peting baseline at 48.77 mAP, followed by TEMA at 48.45.               which may explain how its slow mean-teacher and stochas-
Their gains over the source are modest (+0.74 and +0.42),              tic restoration framework may have been benefiting from a
while SpoTTA exceeds CoTTA by 3.26 points. RoTTA-                      longer stream to distill a stable target, which the episodic
Spot and UnMix-TNS fall below the unadapted source                     protocol limits. TENT improves substantially, from 7.66 to
model by 1.27 and 2.04 points, respectively. TENT exhibits             40.38 mAP, but remains 7.65 points below the source. Re-
the largest model collapse, averaging 7.66 mAP and scoring             setting between the years gave TENT a complete model re-
zero on eight of the fifteen tournaments. We attribute this            set to escape model collapse, but it still remains 7.65 points
collapse to entropy minimization reinforcing the model’s               below the source. None of the methods achieves the high-
existing bias toward the background class in a background-             est score on every tournament: SpoTTA ranks first on five,
dominated stream. Furthermore, it can be observed that the             TEMA on four, the unadapted source on five, and CoTTA
gains vary substantially across tournaments. SpoTTA im-                on one. SpoTTA’s average improvement over the source de-
proves over the source by 12.19 points on FWC1994 and                  creases from 3.99 points continuously to 0.87 episodically.
18.47 points on FWC1990, while its smallest positive im-               This difference shows that retaining adaptation state across
provement is 1.12 points on FWWC1991. However, it falls                tournaments contributes substantially to its performance on
below the source on FWC2014 (−2.77) and FWWC2011                       the evaluated stream.
(−3.13), showing that its overall advantage does not extend
to every target tournament.                                            4.3. Ablation Study
Episodic Adaptation Table 2 reports tight mAP when the                 We isolate the contribution of each SpoTTA component
model and adaptation state are reset to the source configu-            by individually disabling the action-only confidence gate,
ration before each tournament. Under episodic adaptation,              source tether, and drift-adaptive EMA scheduler (Table 3).
SpoTTA achieves the highest mean score of 48.90 ± 0.04                 The source model and RoTTA-Spot serve as reference base-
tight mAP, exceeding TEMA (48.25) and the source model                 lines. Under continuous adaptation, all three components
(48.03) by 0.65 and 0.87 points, respectively. RoTTA-Spot              contribute to performance, with the source tether having
improves slightly compared to its continuous counterpart,              the largest impact (−7.91 mAP), followed by the action-
reaching 47.02 mAP, while UnMix-TNS changes a little at                only confidence gate (−2.78) and adaptive EMA (−2.02).
Table 3. SpoTTA ablation study: mean tight mAP (%) over           Table 4. Per-year tight mAP by shift severity. Light, Medium,
2018–1990 under continuous and episodic adaptation. Each leave-   and Heavy groups correspond to terciles of the per-year shift score
one-out row removes a single component from the full SpoTTA       sy ∈ [0, 7], which aggregates seven shift axes. Icons denote gen-
configuration. ± denotes the standard deviation over 5 seeds.     der ( ), floodlit broadcasts ( ), shading or rain ( ), alternate
                                                                  broadcasts ( , shown when AB ≥ 5), viewpoint ( , covering
 Configuration                  Continuous        Episodic        camera distance and elevation), and temporal footage degrada-
                                                                  tion ( ). Small signed values beside the SpoTTA scores indicate
 Source                           48.03            48.03
 RoTTA-Spot                    46.76 ± 0.15     47.02 ± 0.09
                                                                  changes from Source in mAP points. Mean rows average the years
                                                                  in each group. All scores are averaged over five seeds.
 SpoTTA w/o Gate               49.24 ± 0.24     48.07 ± 0.10
 SpoTTA w/o Tether             44.11 ± 0.98     47.53 ± 0.01
 SpoTTA w/o Adaptive EMA       50.00 ± 0.26     48.89 ± 0.03                         Year   Shifts   sy     Source Continuous   Episodic

 SpoTTA                       52.02 ± 0.15     48.90 ± 0.04                          2015            1.43   56.13 58.04 +1.91 57.58 +1.45




                                                                    Light (N = 5)
                                                                                     2011            1.58   54.20 51.07 −3.13 53.23 −0.97
                                                                                     2014            2.01   53.25 50.48 −2.77 49.39 −3.86
Together, they stabilize normalization, focus self-training                          2003            2.25   48.35 51.04 +2.69 47.61 −0.74
                                                                                     1999            2.47   46.33 48.69 +2.36 49.06 +2.73
on sparse events, and adapt teacher updates to distribution
                                                                                     Mean                   51.65 51.86 +0.21 51.37 −0.28
shifts. Under episodic adaptation, their impact diminishes:




                                                                    Medium (N = 5)
the tether remains beneficial (−1.37), while removing adap-                          2006            2.53   48.52 51.38 +2.86 48.24 −0.28
tive EMA has a negligible effect (−0.01), highlighting its                           2018            2.59   51.94 54.43 +2.49 54.43 +2.49
importance for long-term continuous adaptation instead.                              2007            2.66   49.51 51.86 +2.35 47.49 −2.02
                                                                                     2010            2.79   53.79 56.79 +3.00 57.56 +3.77
4.4. Performance by Domain Shift                                                     1994            3.21   40.58 52.77 +12.19 40.33 −0.25
                                                                                     Mean                   48.87 53.45 +4.58 49.61 +0.74
We characterize each tournament using seven fine-grained
shift axes, aggregated into a per-year score sy ∈ [0, 7], to                         1995            4.06   37.89 44.67 +6.78 43.12 +5.23
                                                                    Heavy (N = 5)


examine how distribution shifts relate to source degradation                         1998            4.14   41.85 47.01 +5.16 43.85 +2.00
                                                                                     1991            4.35   56.96 58.08 +1.12 52.95 −4.01
and adaptation gains. We divide the 15 tournaments into
                                                                                     2002            4.59   43.50 47.97 +4.47 46.86 +3.36
Light, Medium, and Heavy shift groups using score terciles.                          1990            4.61   37.64 56.11 +18.47 41.78 +4.14
Table 4 compares SpoTTA against the source model under                               Mean                   43.57 50.77 +7.20 45.71 +2.14
continuous and episodic adaptation, with detailed shift an-
notations provided in the supplementary material.
   The source model’s mean performance decreases from
51.65 mAP in the Light group to 48.87 and 43.57 in the            5. Conclusion
Medium and Heavy groups, respectively. On the other hand,
SpoTTA’s gains increase with shift severity under both
                                                                  We introduced SpoTTA, a source-free method for practical
protocols. Continuous adaptation yields +0.21, +4.58,
                                                                  test-time adaptation of precise event spotting models under
and +7.20 mAP for Light-, Medium-, and Heavily-shifted
                                                                  visual distribution shifts. SpoTTA focuses self-training on
years, respectively, compared with −0.28, +0.74, and
                                                                  sparse events through a confidence-gated action-only mem-
+2.14 under episodic adaptation. The scores of the Light
                                                                  ory, limits normalization drift through source-statistics teth-
group (+0.21 continuous and −0.28 episodic) is consis-
                                                                  ering, and adapts teacher updates to distribution changes.
tent with the fact that these tournaments are distributionally
more similar to the 2019 source distribution along the shift          We evaluated SpoTTA on HistWC, a dataset of histor-
axes, which leaves less distribution mismatch for SpoTTA          ical football broadcasts exhibiting naturally occurring dis-
to tackle. Continuous adaptation substantially narrows the        tribution shifts. Under continuous adaptation, SpoTTA im-
performance gap between the Light and Heavy group. The            proved average tight mAP from 48.03 to 52.02, outperform-
source model scores 51.65 and 43.57 mAP in these groups,          ing the source model on 13 of 15 tournaments. Episodic
respectively, whereas SpoTTA reaches 51.86 and 50.77.             resets reduced performance to 48.90, highlighting the ben-
The gap therefore shrinks from 8.08 to 1.09 mAP, a re-            efits of retaining adaptation state accross the continually
duction of approximately 86%. Retaining adaptation state          shifting domains. Ablations identified source tethering as
provides substantially larger gains for Medium and Heavy          the most influential component. The domain-shift analysis
shifts, as illustrated by 1994 (−0.25 episodic vs. +12.19         shows that SpoTTA narrows the performance gap between
continuous) and 1990 (+4.14 vs. +18.47). However, older           Light and Heavy shifts from 8.08 to 1.09 mAP, demon-
tournaments occur later in the stream and exhibit overlap-        strating greater robustness across historical broadcast con-
ping shifts, preventing us from isolating the contribution of     ditions. Future work will investigate multiple event classes
individual shift factors.                                         and different stream orders.
LLM Usage Statement                                                    [8] Silvio Giancola, Mohieddine Amine, Tarek Dghaily, and
                                                                           Bernard Ghanem. Soccernet: A scalable dataset for action
Claude Code was used to assist with code implementation                    spotting in soccer videos. In Proceedings of the IEEE confer-
and experimentation. GPT-6 was used for manuscript cor-                    ence on computer vision and pattern recognition workshops,
rections, including grammar, clarity, and phrasing, as well                pages 1711–1721, 2018. 2
as figure generation. All LLM-assisted outputs were re-                [9] Silvio Giancola, Anthony Cioppa, Adrien Deliège, Floriane
viewed and validated by the authors.                                       Magera, Vladimir Somers, Le Kang, Xin Zhou, Olivier Bar-
   The largest amount of LLM use (Claude Code) was to                      nich, Christophe De Vleeschouwer, Alexandre Alahi, et al.
assist us with coding up many pseudo-coded ideas and run-                  Soccernet 2022 challenges results. In Proceedings of the 5th
ning experiments. The results of those experiments were re-                International ACM Workshop on Multimedia Content Anal-
                                                                           ysis in Sports, pages 75–86, 2022. 6
viewed by us and if a failure, we return to making up ideas
                                                                      [10] Silvio Giancola, Anthony Cioppa, Bernard Ghanem, and
and the process continues. GPT-6 was assisting in writing
                                                                           Marc Van Droogenbroeck. Deep Learning for Action Spot-
but was a burden more than a helping hand: it was very                     ting in Association Football Videos, page 427–459. WORLD
technical in sections of the paper where readers wouldn’t                  SCIENTIFIC, 2025. 1, 3
need to care about the technical details just yet. The figures        [11] Taesik Gong, Jongheon Jeong, Taewon Kim, Yewon Kim,
were also generated with GPT and were edited to remove                     Jinwoo Shin, and Sung-Ju Lee. Note: Robust continual test-
unnecessary technical information.                                         time adaptation against temporal correlation. Advances in
                                                                           Neural Information Processing Systems, 35:27253–27266,
References                                                                 2022. 2
                                                                      [12] Taesik Gong, Yewon Kim, Taeckyung Lee, Sorn Chottana-
 [1] Shyma Alhuwaider, Yasmeen Alsaedy, Merey Ramazanova,                  nurak, and Sung-Ju Lee. Sotta: Robust test-time adaptation
     Silvio Giancola, and Bernard Ghanem. Gotta be diverse:                on noisy data streams. In Thirty-seventh Conference on Neu-
     Rethinking memory policies for test-time adaptation. arXiv            ral Information Processing Systems (NeurIPS), 2023. 2
     preprint arXiv:2605.19890, 2026. 3                               [13] Shivam Grover and Ali Etemad. Shift-aware test time adap-
 [2] Bruno Cabado, Anthony Cioppa, Silvio Giancola, Andrés                tation and benchmarking for time-series forecasting. In Sec-
     Villa, Bertha Guijarro-Berdiñas, Emilio J Padrón, Bernard           ond Workshop on Test-Time Adaptation: Putting Updates to
     Ghanem, and Marc Van Droogenbroeck. Beyond the pre-                   the Test! at ICML 2025, 2025. 5
     mier: Assessing action spotting transfer capability across di-   [14] Dan Hendrycks and Thomas Dietterich. Benchmarking neu-
     verse domains. In Proceedings of the IEEE/CVF Conference              ral network robustness to common corruptions and perturba-
     on Computer Vision and Pattern Recognition, pages 3386–               tions. In International Conference on Learning Representa-
     3398, 2024. 2                                                         tions (ICLR), 2019. 2, 6
 [3] Hyeongheon Cha, Dong Min Kim, Hye Won Chung, Taesik              [15] Trung-Hieu Hoang, Duc Minh Vo, and Minh N. Do. Per-
     Gong, and Sung-Ju Lee. Snap: Low-latency test-time adap-              sistent test-time adaptation in recurring testing scenarios. In
     tation with sparse updates, 2025. 3                                   Thirty-eighth Conference on Neural Information Processing
 [4] Anthony Cioppa, Adrien Deliège, Silvio Giancola, Bernard             Systems (NeurIPS), 2024. 2
     Ghanem, Marc Van Droogenbroeck, Rikke Gade, and                  [16] James Hong, Matthew Fisher, Michaël Gharbi, and Kayvon
     Thomas B. Moeslund. A context-aware loss function for ac-             Fatahalian. Video pose distillation for few-shot, fine-grained
     tion spotting in soccer videos. pages 13123–13133, 2020.              sports action recognition. In Proceedings of the IEEE/CVF
     1                                                                     International Conference on Computer Vision, pages 9254–
 [5] Adrien Deliège, Anthony Cioppa, Silvio Giancola,                     9263, 2021. 2
     Meisam J. Seikavandi, Jacob V. Dueholm, Kamal Nas-               [17] James Hong, Haotian Zhang, Michaël Gharbi, Matthew
     rollahi, Bernard Ghanem, Thomas B. Moeslund, and Marc                 Fisher, and Kayvon Fatahalian. Spotting temporally precise,
     Van Droogenbroeck. Soccernet-v2: A dataset and bench-                 fine-grained events in video. In Proceedings of the European
     marks for holistic understanding of broadcast soccer videos.          Conference on Computer Vision (ECCV), 2022. 1, 2, 3, 6
     In Proceedings of the IEEE/CVF Conference on Computer            [18] Joachim Houyon, Anthony Cioppa, Yasir Ghunaim, Mo-
     Vision and Pattern Recognition (CVPR) Workshops, pages                tasem Alfarra, Anaı̈s Halin, Maxim Henry, Bernard Ghanem,
     4508–4519, 2021. 1, 2                                                 and Marc Van Droogenbroeck. Online distillation with con-
 [6] Benoı̂t Gérin, Anaı̈s Halin, Anthony Cioppa, Maxim                   tinual learning for cyclic domain shifts. pages 2437–2446,
     Henry, Bernard Ghanem, Benoı̂t Macq, Christophe                       2023. 6
     De Vleeschouwer, and Marc Van Droogenbroeck. Multi-              [19] Masud An-Nur Islam Fahim, Mohammed Innat, and Jani
     stream cellular test-time adaptation of real-time models              Boutellier. St2st: Self-supervised test-time adaptation for
     evolving in dynamic environments. pages 4472–4482, 2024.              video action recognition. In 2024 IEEE/CVF Conference
     2                                                                     on Computer Vision and Pattern Recognition Workshops
 [7] Silvio Giancola and Bernard Ghanem. Temporally-aware                  (CVPRW), pages 1057–1066, 2024. 2
     feature pooling for action spotting in soccer broadcasts. In     [20] Yanghao Li, Naiyan Wang, Jianping Shi, Jiaying Liu, and
     Proceedings of the IEEE/CVF conference on computer vi-                Xiaodi Hou. Revisiting batch normalization for practical do-
     sion and pattern recognition, pages 4490–4499, 2021. 2                main adaptation. arXiv preprint arXiv:1603.04779, 2016. 2
[21] Benedetta Liberatori, Alessandro Conti, Paolo Rota, Yiming     [33] Dian Shao, Yue Zhao, Bo Dai, and Dahua Lin. Finegym: A
     Wang, and Elisa Ricci. Test-time zero-shot temporal action          hierarchical video dataset for fine-grained action understand-
     localization. In Proceedings of the IEEE/CVF conference             ing. In Proceedings of the IEEE/CVF Conference on Com-
     on computer vision and pattern recognition, pages 18720–            puter Vision and Pattern Recognition (CVPR), pages 2616–
     18729, 2024. 2                                                      2625, 2020. 1, 2
[22] Hyesu Lim, Byeonggeun Kim, Jaegul Choo, and Sungha             [34] Joao VB Soares, Avijit Shah, and Topojoy Biswas. Tem-
     Choi. TTN: A domain-shift aware batch normalization in              porally precise action spotting in soccer videos using dense
     test-time adaptation. In International Conference on Learn-         detection anchors. In 2022 IEEE International Conference
     ing Representations (ICLR), 2023. 2, 4                              on Image Processing (ICIP), pages 2796–2800. IEEE, 2022.
[23] Wei Lin, Muhammad Jehanzeb Mirza, Mateusz Kozinski,                 2
     Horst Possegger, Hilde Kuehne, and Horst Bischof. Video        [35] Zixian Su, Jingwei Guo, Kai Yao, Xi Yang, Qiufeng Wang,
     test-time adaptation for action recognition. In Proceedings         and Kaizhu Huang. Unraveling batch normalization for re-
     of the IEEE/CVF Conference on Computer Vision and Pat-              alistic test-time adaptation. In Proceedings of the AAAI con-
     tern Recognition, pages 22952–22961, 2023. 2                        ference on artificial intelligence, pages 15136–15144, 2024.
[24] Jarod Lévy, Hubert Banville, Jérémy Rapin, Jean-Remi             2, 4, 6, 7
     King, Thomas Moreau, and Stéphane d’Ascoli. Dance: De-        [36] Devavrat Tomar, Guillaume Vray, Jean-Philippe Thiran, and
     tect and classify events in eeg, 2026. 3                            Behzad Bozorgtabar. Un-mixing test-time normalization
[25] M Jehanzeb Mirza, Jakub Micorek, Horst Possegger, and               statistics: Combatting label temporal correlation. In Inter-
     Horst Bischof. The norm must go on: Dynamic unsupervised            national Conference on Learning Representations (ICLR),
     domain adaptation by normalization. In 2022 IEEE/CVF                2024. 2, 6, 7
     Conference on Computer Vision and Pattern Recognition          [37] Yu-Wen Tseng, Xingyi Zheng, Ya-Chen Wu, I-Bin Liao,
     (CVPR), pages 14745–14755. IEEE, 2022. 2                            Yung-Hui Li, Hong-Han Shuai, and Wen-Huang Cheng. One
                                                                         pool is not enough: Multi-cluster memory for practical test-
[26] Fahim Faisal Niloy, Sk Miraj Ahmed, Dripta S. Raychaud-
                                                                         time adaptation, 2026. 3
     huri, Samet Oymak, and Amit K. Roy-Chowdhury. Effective
                                                                    [38] Dequan Wang, Evan Shelhamer, Shaoteng Liu, Bruno Ol-
     restoration of source knowledge in continual test time adap-
                                                                         shausen, and Trevor Darrell. Tent: Fully test-time adaptation
     tation. In IEEE/CVF Winter Conference on Applications of
                                                                         by entropy minimization. arXiv preprint arXiv:2006.10726,
     Computer Vision (WACV), 2024. 5
                                                                         2020. 2, 6, 7
[27] Shuaicheng Niu, Jiaxiang Wu, Yifan Zhang, Yaofo Chen,
                                                                    [39] Qin Wang, Olga Fink, Luc Van Gool, and Dengxin Dai.
     Shijian Zheng, Peilin Zhao, and Mingkui Tan. Efficient
                                                                         Continual test-time domain adaptation. In Proceedings of
     test-time model adaptation without forgetting. In Interna-
                                                                         the IEEE/CVF conference on computer vision and pattern
     tional conference on machine learning, pages 16888–16905.
                                                                         recognition, pages 7201–7211, 2022. 2, 6, 7
     PMLR, 2022. 2
                                                                    [40] Wei-Yao Wang, Yung-Chang Huang, Tsi-Ui Ik, and Wen-
[28] Shuaicheng Niu, Jiaxiang Wu, Yifan Zhang, Zhiquan Wen,              Chih Peng. Shuttleset: A human-annotated stroke-level sin-
     Yaofo Chen, Peilin Zhao, and Mingkui Tan. Towards stable            gles dataset for badminton tactical analysis. In Proceedings
     test-time adaptation in dynamic wild world. arXiv preprint          of the 29th ACM SIGKDD Conference on Knowledge Dis-
     arXiv:2302.12400, 2023. 2                                           covery and Data Mining (KDD), 2023. 1
[29] Kerry Peek, Andrew G. Ross, Paula R. Williamson, Julia         [41] Artur Xarles, Sergio Escalera, Thomas B Moeslund, and Al-
     Georgieva, Thor Einar Andersen, Tim Meyer, Vincent Gout-            bert Clapés. Astra: An action spotting transformer for soccer
     tebarge, Sara Dahlen, Mike Clarke, and Andreas Serner.              videos. In Proceedings of the 6th International Workshop on
     Consensus on the descriptors, definitions, and reporting            Multimedia Content Analysis in Sports, pages 93–102, 2023.
     methods for heading in football studies: A delphi study.            2
     PLOS ONE, 20(7):e0327189, 2025. 6                              [42] Artur Xarles, Sergio Escalera, Thomas B Moeslund, and Al-
[30] Jiayuan Rao, Haoning Wu, Hao Jiang, Ya Zhang, Yanfeng               bert Clapés. T-deed: Temporal-discriminability enhancer
     Wang, and Weidi Xie. Towards universal soccer video un-             encoder-decoder for precise event spotting in sports videos.
     derstanding. In Proceedings of the IEEE/CVF Conference              In Proceedings of the IEEE/CVF Conference on Computer
     on Computer Vision and Pattern Recognition (CVPR), 2025.            Vision and Pattern Recognition, pages 3410–3419, 2024. 2
     1                                                              [43] Artur Xarles, Sergio Escalera, Thomas B Moeslund, and Al-
[31] Sanchayan Santra, Vishal Chudasama, Pankaj Wasnik, and              bert ClapÃŠs. Adaspot: Spend resolution where it matters
     Vineeth N Balasubramanian. Precise event spotting in sports         for precise event spotting. arXiv preprint arXiv:2602.22073,
     videos: Solving long-range dependency and class imbalance.          2026. 2
     In Proceedings of the Computer Vision and Pattern Recogni-     [44] Baochen Xiong, Xiaoshan Yang, Yaguang Song, Yaowei
     tion Conference, pages 3163–3172, 2025. 2                           Wang, and Chang sheng Xu. Modality-collaborative test-
[32] Steffen Schneider, Evgenia Rusak, Luisa Eck, Oliver Bring-          time adaptation for action recognition. In 2024 IEEE/CVF
     mann, Wieland Brendel, and Matthias Bethge. Improving               Conference on Computer Vision and Pattern Recognition
     robustness against common corruptions by covariate shift            (CVPR), pages 26722–26731, 2024. 3
     adaptation. In Advances in Neural Information Processing       [45] Jinglin Xu, Yongming Rao, Xumin Yu, Guangyi Chen, Jie
     Systems (NeurIPS), pages 11539–11551, 2020. 2                       Zhou, and Jiwen Lu. Finediving: A fine-grained dataset for
     procedure-aware action quality assessment. In Proceedings
     of the IEEE/CVF conference on computer vision and pattern
     recognition, pages 2949–2958, 2022. 2
[46] Yongcan Yu, Lijun Sheng, Ran He, and Jian Liang. Stamp:
     Outlier-aware test-time adaptation with stable memory re-
     play. In European Conference on Computer Vision, pages
     375–392. Springer, 2024. 3
[47] Longhui Yuan, Binhui Xie, and Shuang Li. Robust test-
     time adaptation in dynamic scenarios. In Proceedings of
     the IEEE/CVF Conference on Computer Vision and Pattern
     Recognition, pages 15922–15932, 2023. 2, 3, 6, 7
[48] Xin Zhou, Le Kang, Zhiyu Cheng, Bo He, and Jingyu
     Xin. Feature combination meets attention: Baidu soccer em-
     beddings and transformer based temporal detection. arXiv
     preprint arXiv:2106.14447, 2021. 2
[49] Xingzhi Zhou, Zhiliang Tian, Ka Chun Cheung, Simon See,
     and Nevin L. Zhang. Resilient practical test-time adapta-
     tion: Soft batch normalization alignment and entropy-driven
     memory bank. arXiv preprint arXiv:2401.14619, 2024. 3, 4
     SpoTTA: Precise Event Spotting Through Practical Test-Time Adaptation
                                              Supplementary Material
6. Dataset                                                          For i.i.d. streams, we include Digits [s7] for cross-
                                                                 dataset representation shifts and the synthetic corruption
6.1. FWWC2019 Dataset (Source Distribution)                      sets ImageNet-C and CIFAR-10/100-C [14]. Other bench-
The FWWC2019 dataset, annotated and introduced by [s3],          marks include Office-Home [s10] for visual-style varia-
provides the source data for training E2E-Spot, using broad-     tion and VisDA-C [s8] for the synthetic-to-real gap, while
cast footage from the 2019 FIFA Women’s World Cup. Its           KITTI-C [s2] addresses driving under synthetic noise.
training split comprises 39 games covering 3,896.6 min-             For non-i.i.d. streams, we include the CCC benchmark
utes and containing 4,088 annotated headers. The valida-         from RDumb [s9] for continuous transitions, the RoTTA
tion split contains 5 games, 542.5 minutes of footage, and       framework [47] for correlative label shifts, the HARTH
668 annotated headers. The test split contains 1 game, 99        dataset [s6] under the non-i.i.d. setup of NOTE [11], and
minutes of footage, and 137 annotated headers. Header den-       the ITD benchmark from ADVMEM [s1]. Video action
sities are 1.05, 1.23, 1.38 events per minute for train, vali-   recognition is represented by the corrupted UCF101, SSv2,
dation, and test splits, respectively.                           and Kinetics400 sets from ViTTA [s5], while SoccerNet-
                                                                 v2 [5] is the standard for broadcast precise event spot-
6.2. HistWC Dataset (Target Distribution)                        ting. As SoccerNet-v2 predominantly features men’s pro-
                                                                 fessional leagues, it cannot evaluate gender shift, and its
The FIFA HistWC target dataset comprises 18 World Cup            narrow three-year window (2014–2017) doesn’t help with
tournaments spanning 33 years (1990–2023) and contains           studying long-term evolutionary shift.
2,192 timestamped header annotations following the con-
                                                                    In contrast, HistWC introduces a comprehensive natural
sensus protocol of Peek et al. [29]. Each tournament is rep-
                                                                 temporal shift drawn from over three decades of broadcast
resented by its final match only. For our adaptation experi-
                                                                 history (1990–2023) and includes both men’s and women’s
ments, we use a target stream of 15 tournaments in reverse
                                                                 matches for a cross-gender shift. It also captures tempo-
chronological order, from 2018 to 1990, containing 1,845
                                                                 ral degradation of footage like chroma subsampling, color
annotated headers.
                                                                 bleed, and unstable white balance. By leveraging real tech-
Annotation Protocol. Annotation followed the consensus           nological and athletic evolution rather than simulated noise,
framework of Peek et al. [29], adopting their operational        HistWC provides a unique benchmark for evaluating how
definition of a header as a “head-to-ball contact where the      decades of distribution shift affect precise event spotting.
player makes a deliberate movement to redirect the trajec-       HistWC therefore poses a concrete question: using a model
tory of the ball.” Labeling was carried out by a group of        trained on modern, high-quality, densely annotated football
annotators trained on the consensus [29] for consistency.        footage to spot actions, how does it perform on older, lower-
Statistics. Table 5 summarizes the composition of HistWC         quality footage from past decades, and when it underper-
across all 18 tournaments. Drawn from FIFA’s historical          forms, how can it be adapted to spot actions better with no
World Cup archives, these finals comprise 43 video files         labels?
containing 51 playing intervals, totaling 32.5 hours of anno-
tated playing time with 2,192 header events. Footage from        6.4. Visual Distribution Shifts
1990–1999 uses a 4:3 display aspect ratio, while 2002 on-
                                                                 HistWC exhibits natural visual distribution shift relative to
ward uses 16:9, with 2003 as an exception: its first half
                                                                 the FWWC2019 source domain, where G = W , F l = D,
uses 16:9, while its second half and Golden-Goal extra pe-
                                                                 Sh = 0, AB = 2, D = 5, and E = 5. We characterize
riod use 4:3. These aspect ratios are preserved across the
                                                                 these shifts through seven fine-grained annotation axes.
224p and 1080p versions. Annotated playing time ranges
                                                                    Temporal footage degradation. Broadcast technol-
from 81.1 to 141.3 minutes per final, with 82–180 headers
                                                                 ogy has evolved considerably over the past three decades.
and densities of 0.80–2.18 events per minute. The 15 fi-
                                                                 Footage from 1990 through 2003 was captured at 4:3 with
nals from 2018 to 1990 form the target stream used in our
                                                                 the desaturated colors characteristic of analog broadcast
adaptation experiments.
                                                                 hardware, and later years progressively transition to digital
                                                                 HD by 2011. We use the calendar distance between a target
6.3. HistWC in Context
                                                                 tournament y and the 2019 source tournament as a proxy
To place HistWC within the existing landscape of distribu-       for technological changes in broadcast hardware, including
tion shifts, Table 6 compares it against a diverse set of es-    chroma subsampling, color bleeding, etc. The resulting do-
tablished adaptation benchmarks.                                 main gap is gradual rather than binary, which distinguishes
Table 5. HistWC finals statistics. Duration denotes annotated playing time in minutes, and density is the number of header events divided
by that duration. The final row reports the number of distinct years, genders, and underlying aspect ratios, the sums for Duration and No.
Events, and the aggregate density (total events / total duration).

                    Year Gender Aspect ratio Duration (mins) No. Events Density (event/min)
                    2023    Women          16:9                104.6                84                  0.80
                    2022     Men           16:9                141.3               139                  0.98
                    2019    Women          16:9                 99.0               124                  1.25
                    2018     Men           16:9                 98.5               118                  1.20
                    2015    Women          16:9                 94.3               122                  1.29
                    2014     Men           16:9                129.0               133                  1.03
                    2011    Women          16:9                125.2               143                  1.14
                    2010     Men           16:9                129.5               127                  0.98
                    2007    Women          16:9                 94.7               107                  1.13
                    2006     Men           16:9                122.0               111                  0.91
                    2003    Women          Mixed               102.8               100                  0.97
                    2002     Men           16:9                 94.7               119                  1.26
                    1999    Women           4:3                122.2               180                  1.47
                    1998     Men            4:3                 97.1                99                  1.02
                    1995    Women           4:3                 95.4               100                  1.05
                    1994     Men            4:3                123.5               127                  1.03
                    1991    Women           4:3                 81.1               177                  2.18
                    1990     Men            4:3                 94.3                82                  0.87
                     18         2             2                1949.1             2192                  1.12

Table 6. Comparison of TTA benchmarks. The “Stream” column distinguishes independent samples (i.i.d.) from correlated sequences
(non-i.i.d.).

            Name                          Stream        Mod.     Task          Shift               Samples      Domain
            Digits [s7]                   i.i.d.        IMG      Cls.          Cross-data           ∼100K       Digits
            Office-Home [s10]             i.i.d.        IMG      Cls.          Cross-style          15,588      Objects
            VisDA-C [s8]                  i.i.d.        IMG      Cls.          Syn-to-Real          ∼280K       Objects
            ImageNet-C [14]               i.i.d.        IMG      Cls.          15 Syn.              3.75M       General
            CIFAR-10/100-C [14]           i.i.d.        IMG      Cls.          15 Syn.               750K       General
            KITTI-C [s2]                  i.i.d.        IMG      Detect.       15 Syn.              ∼7.5K       Driving
            HARTH [s6]                    non-i.i.d.    IMU      Cls.          Temporal             ∼15K        Human Act.
            CCC (RDumb) [s9]              non-i.i.d.    IMG      Cls.          Cont. Math            Var.       General
            DomainNet (PTTA) [47]         non-i.i.d.    IMG      Cls.          Dirichlet LS         ∼10K        General
            ITD [s1]                      non-i.i.d.    VID      Tracking      Temporal Dyn.         ∼1K        Natural
            UCF101-C [s5]                 non-i.i.d.    VID      Act. Rec.     ViTTA Corr.          13,320      General
            SSv2-C [s5]                   non-i.i.d.    VID      Act. Rec.     ViTTA Corr.          ∼24K        Human-Obj
            Kinetics400-C [s5]            non-i.i.d.    VID      Act. Rec.     ViTTA Corr.          ∼20K        General
            HistWC (Ours)                 non-i.i.d.    VID      Act. Spot.    Historical            2,192      Soccer


HistWC from benchmarks that apply synthetic corruptions
at discrete severity levels. We normalize the calendar dis-                                             2019 − y
                                                                                               s    =                                (16)
tance by the maximum gap of 29 years (1990–2019), as                                                       29
shown in Eq. (16). The icon is displayed for tournaments
preceding 2011 (y < 2011).                                                Gender. World Cups follow a four-year cycle in which
                                                                        even years host the men’s tournament and the following odd
                                                                        years host the women’s. Although the mechanics of head-
ing are similar across genders, differences in player appear-     Table 7. Per-year visual shift annotations on HistWC. G indi-
ance and broadcast conventions introduce visual distribu-         cates the tournament category (W for women and M for men); Fl
tion shifts relative to the women’s football footage used for     for broadcast lighting (D for daylight and F for floodlit); Sh indi-
                                                                  cates pitch shading as 0 (none), 1 (mild), 2 (strong), and 3 for rain;
source training. We annotate the tournament category as
                                                                  AB counts headers shown by a close-up, high-corner, behind-goal,
Gy ∈ {W, M }, distinguishing women’s (W) and men’s (M)            or low-sideline camera; D and E rate camera distance and eleva-
tournaments. Equation (17) assigns a score of 1 to men’s          tion from 1 (close or low) to 5 (closest to the camera and elevation
tournaments and 0 to women’s tournaments.                         of the 2019 source broadcast). Eq. (22) defines the combined shift
                                                                  score sy .
                     s   = 1[Gy = M ]                     (17)
                                                                  Year        G       Fl         Sh                  AB           D    E   sy
   Broadcast lighting. Pitch appearance varies with light-
ing conditions, including daylight and artificial stadium         2019       W        D              0                2            5   5     –
floodlighting. These conditions affect the illumination,          2018       M        D              0                2            2   2   2.59
color distribution, and contrast of the footage. We distin-       2015       W        D              2                5            4   4   1.43
                                                                  2014       M        D              1                0            4   4   2.01
guish daylight (D) from floodlit (F) broadcasts, denoted by
                                                                  2011       W        F              0                2            4   5   1.58
F ly ∈ {D, F }. Equation (18) assigns a score of 1 to floodlit
                                                                  2010       M        F              0                9            4   5   2.79
broadcasts and 0 to daylight broadcasts.                          2007       W        F              0                0            2   3   2.66
                                                                  2006       M        D              0                3            3   3   2.53
                     s    = 1[Fly = F ]                   (18)    2003       W        D              2                1            3   3   2.25
                                                                  2002       M        F              0               39            3   3   4.59
   Environmental shading. Unlike prior TTA benchmarks             1999       W        D              0               11            2   2   2.47
that simulate environmental conditions through synthetic          1998       M        D              0               26            1   2   4.14
corruptions [14], HistWC instead captures naturally occur-        1995       W        D              3                9            1   1   4.06
ring conditions, such as harsh sunlight casting half the pitch    1994       M        D              0                4            2   3   3.21
in shadow, stadium floodlighting, or rain. These alter color      1991       W        F              0               15            1   1   4.35
distributions and contrast in ways difficult to replicate arti-   1990       M        F              0               14            2   3   4.61
ficially. We annotate pitch shading and weather conditions
using Shy ∈ {0, 1, 2, 3}, where 0 denotes no shading, 1
mild shading, 2 strong shading, and 3 rain. We normalize          These include close-up, high-corner, behind-goal, and low-
this rating to obtain the shading score in Eq. (19).              sideline cameras. We normalize this count by the maximum
                                                                  observed count of 39, recorded in the 2002 tournament, as
                                 Shy
                         s   =                            (19)    shown in Eq. (21). The icon is displayed when ABy ≥ 5.
                                  3
   Camera distance and elevation. Broadcast camera con-                                                    ABy
ventions have also evolved over time, introducing variations                               s    =                                          (21)
                                                                                                         maxy′ ABy′
in camera distance and elevation. Such camera-geometry
shifts are known to degrade models [s4]. We annotate cam-         Quantifying distribution shifts. We aggregate these di-
era distance Dy ∈ {1, . . . , 5} and camera elevation Ey ∈        mensions into a single per-tournament shift score used
{1, . . . , 5} separately. A rating of 1 denotes a close camera   throughout our analysis. We normalize each of the seven
or low elevation, respectively, while 5 denotes the configu-      annotation axes to [0, 1]. Camera distance and elevation
ration most similar to the 2019 source broadcast, which had       contribute separately, giving the combined viewpoint score
a far camera and high elevation. Equation (20) combines           a range of [0, 2], while each of the other five shift scores
the normalized distance and elevation scores, with larger         ranges from 0 to 1. Summing these six shift scores there-
values indicating greater differences from the source view-       fore yields a per-tournament score sy ∈ [0, 7]:
point. Both axes are represented by the same viewpoint
icon.                                                                                                        X
                                                                                     sy =                                         si       (22)
                       5 − Dy   5 − Ey
                 s   =        +                           (20)                                 i∈[       ,   ,   ,    ,   ,   ]
                          4        4
   Alternate broadcasts. Some tournaments frequently cut             Using terciles of the observed shift scores across the fif-
to alternate camera angles, producing viewpoints rarely en-       teen target tournaments, we partition the tournaments into
countered in the 2019 source training data. We denote by          Light (sy ≤ 2.47), Medium (2.53 ≤ sy ≤ 3.21), and Heavy
ABy ∈ N0 the number of annotated headers captured by              (sy ≥ 4.06) shift groups. Table 7 brings together all seven
cameras other than the standard middle broadcast camera.          shift axes and the resulting score for each target tournament.
7. Baseline Adaptations to PES                                   target tournaments by their mean processing time on an
                                                                 NVIDIA GB10, including prediction and adaptation. Peak
We adapt five TTA baselines to E2E-Spot using the same           memory is the largest peak CUDA allocation across the
source checkpoint and input processing. All methods pro-         measured runs.
duce predictions for each incoming batch before adapting
on that batch. Below, we describe the changes required           8.1. Performance Along the Test Stream
for image-based TTA baselines to deal with video clips and
frame-level predictions. The code and hyperparameters for        Table 8 reports per-tournament performance in reverse
all baselines will be made publicly available in a GitHub        chronological order (2018 → 1990), matching the order in
repository with the camera-ready version.                        which the models encounter the target domains.
TENT [38] updates BatchNorm affine parameters through
entropy minimization. For precise event spotting, we aver-       Table 8. Per-year performance along the HistWC test stream.
age the entropy over all frame predictions in the incoming       Rows follow the test stream from 2018 to 1990. Scores are tight
                                                                 mAP (%), averaged over five seeds. Small signed values show
batch.
                                                                 SpoTTA’s change from Source in mAP points.
TEMA [35] combines source and target normalization
statistics using layer-specific divergence. We apply it
                                                                 Year          Source          Continuous            Episodic
to both spatial 2D and temporal 3D BatchNorm layers.
Our implementation initializes the target statistics from the    2018          51.94           54.43 +2.49          54.43 +2.49
source checkpoint. Each batch updates the target statistics      2015          56.13           58.04 +1.91          57.58 +1.45
for subsequent predictions while the source statistics and       2014          53.25           50.48 −2.77          49.39 −3.86
                                                                 2011          54.20           51.07 −3.13          53.23 −0.97
model parameters remain frozen.
                                                                 2010          53.79           56.79 +3.00          57.56 +3.77
CoTTA [39] uses teacher–student adaptation with                  2007          49.51           51.86 +2.35          47.49 −2.02
augmentation-averaged predictions and stochastic restora-        2006          48.52           51.38 +2.86          48.24 −0.28
tion toward the source parameters. We compute its                2003          48.35           51.04 +2.69          47.61 −0.74
distillation loss over frame-level predictions and augment       2002          43.50           47.97 +4.47          46.86 +3.36
complete video clips.                                            1999          46.33           48.69 +2.36          49.06 +2.73
UnMix-TNS [36] maintains multiple normalization com-             1998          41.85           47.01 +5.16          43.85 +2.00
ponents to accommodate different target distributions. We        1995          37.89           44.67 +6.78          43.12 +5.23
apply its component-based normalization to the backbone’s        1994          40.58           52.77 +12.19         40.33 −0.25
spatial 2D and temporal 3D BatchNorm layers, retaining the       1991          56.96           58.08 +1.12          52.95 −4.01
                                                                 1990          37.64           56.11 +18.47         41.78 +4.14
frame-level spotting output.
RoTTA-Spot [47] We adapt RoTTA by storing complete               Avg.          48.03           52.02 +3.99          48.90 +0.87
video clips in its CSTU memory. For memory balancing,
a clip is assigned to the action category when any frame is         The source model achieves 57.9 mAP on its original
predicted as an action, and to background otherwise. For         2019 domain, but its performance deteriorates on older tour-
clips with predicted actions, clip uncertainty is the mini-      naments, reaching only 37.64 mAP in 1990. In contrast,
mum frame uncertainty among action-predicted frames. For         continuous SpoTTA progressively narrows this gap on sev-
clips where all of its frames were predicted background, it is   eral tournaments toward the end of the stream. It achieves
the average frame uncertainty across the clip. At each adap-     52.77 mAP in 1994 and 56.11 mAP in 1990, reducing their
tation update, frame-level teacher predictions on the stored     respective gaps to the source domain reference from 17.32
clips supervise the student. Unlike SpoTTA, RoTTA-Spot           and 20.26 points to just 5.13 and 1.79 points.
admits both action and background clips to the CSTU mem-            Episodic SpoTTA improves on Source in 8 of the 15
ory without a confidence gate, uses a fixed teacher EMA          tournaments, but its performance still generally declines on
rate, and has no source tether. RoTTA-Spot and SpoTTA            older footage, reaching only 41.78 in 1990, which is far
use the same augmentation of stored clips.                       below the 57.9 mAP achieved on the 2019 source domain
                                                                 and the 56.11 mAP under the continuous setting. Retaining
8. More Ablation Studies                                         adaptation state is therefore associated with substantially
We analyze SpoTTA along the test stream and further ex-          larger gains on several older tournaments than resetting at
amine the effects of the tether cap, memory size, confidence     each tournament.
threshold, and tethering scope.
                                                                 8.2. Effect of Tether Cap
   Tables 9–12 report continuous tight mAP as the mean ±
sample standard deviation over five seeds. Speed is com-         In Table 9, we vary the tether-strength cap m ∈
puted by dividing the annotated playing time of all fifteen      {0, 0.25, 0.5, 0.75, 1}, which determines how strong the
source statistics can contribute to the normalization statis-       raises tight mAP from 51.04 to 52.02. This gain though
tics, while keeping all other settings fixed, with m = 0.5 as       comes at a higher cost: peak memory increases from 10.23
the main configuration. Setting m = 0 disables the tether           to 72.94 GiB, and processing speed decreases from 20.9×
in both networks.                                                   to 11.8× real time. Even one clip improves on Source
                                                                    (51.04 vs. 48.03), showing that useful adaptation is pos-
Table 9. Effect of tether-strength cap under continuous adap-       sible with a small memory.
tation. Tight mAP is mean ± sample standard deviation over five
seeds. Speed is the target stream’s 1,604.3 minutes of annotated
playing time divided by mean processing time, including predic-     8.4. Effect of Confidence Threshold
tion and adaptation; 1× denotes real-time video processing. Peak
CUDA allocated memory is in GiB.                                    We examine SpoTTA’s sensitivity to the confidence thresh-
                                                                    old τ , which determines whether a clip is eligible for mem-
     Tether                     Speed relative Peak memory          ory insertion. Table 11 varies τ ∈ {0.5, 0.6, 0.7, 0.8, 0.9}
                 Tight mAP                                          while keeping all other settings fixed; τ = 0.7 is the main
     cap m                      to real time ↑    (GiB)
                                                                    configuration.
        0      44.11 ± 0.98         15.6×          72.94
      0.25     50.74 ± 0.10         14.0×          72.94
   0.5 (main) 52.02 ± 0.15          11.8×          72.94            Table 11. Effect of confidence threshold under continuous
      0.75     52.53 ± 0.18         12.1×          72.94            adaptation. Tight mAP is mean ± sample standard deviation over
        1     52.94 ± 0.16          11.7×          72.94            five seeds. Speed is the target stream’s 1,604.3 minutes of an-
                                                                    notated playing time divided by mean processing time, including
                                                                    prediction and adaptation; 1× denotes real-time video processing.
   Removing the tether reduces tight mAP to 44.11, below            Peak CUDA allocated memory is in GiB.
Source (48.03) and there is a clear incremental increase of
tight mAP as we increase this cap. A cap of 0.25 raises               Confidence                    Speed relative Peak memory
                                                                                      Tight mAP
accuracy to 50.74, while 0.75 and 1 reach 52.53 and 52.94,            threshold τ                   to real time ↑    (GiB)
respectively, exceeding the main setting (52.02) in results.          0.5        52.61 ± 0.10            9.1×           72.94
These results show that a stronger source contribution when           0.6         52.38 ± 0.30          10.9×           72.94
needed, without being limited, can result in a higher score,          0.7 (main) 52.02 ± 0.15           11.8×           72.94
with m = 1 giving the highest accuracy among the tested               0.8         51.14 ± 0.21          15.5×           72.94
settings. Processing speed decreases from 15.6× real time             0.9         49.48 ± 0.13          19.0×           72.94
at m = 0 to 11.7× at m = 1, showing that tethering the
target statistics takes more time but is worth the wait for a
higher accuracy (+8.83).                                               A threshold of 0.5 gives the highest accuracy (52.61
                                                                    mAP), exceeding the main setting of 0.7 by 0.59 points. In-
8.3. Effect of Memory Size                                          creasing the threshold to 0.9 reduces accuracy to 49.48 but
In Table 10, we vary SpoTTA’s memory size b ∈                       increases processing speed from 9.1× to 19.0× real time.
{1, 2, 4, 8}, which determines how many clips we could put          This is because a stricter gate allows fewer clips to trigger
in the memory, while keeping all other settings fixed, with         adaptation, which reduces computation time but results in a
b = 8 as the main configuration.                                    lower tight mAP, so we consider this trade-off and choose a
                                                                    confidence threshold of 0.7 as our main setting.
Table 10. Effect of memory size under continuous adaptation.
Tight mAP is mean ± sample standard deviation over five seeds.      8.5. Effect of Tethering the Teacher, Student, or
Speed is the target stream’s 1,604.3 minutes of annotated playing        Both
time divided by mean processing time, including prediction and
adaptation; 1× denotes real-time video processing. Peak CUDA        We examine whether the source tether should be applied to
allocated memory is in GiB.                                         the teacher, the student, or both networks. Table 12 com-
                                                                    pares teacher-only and student-only tethering against the
    Memory                     Speed relative Peak memory           main configuration, which tethers both.
                Tight mAP
     size b                    to real time ↑    (GiB)
                                                                       Tethering both networks gives the highest accuracy
    1         51.04 ± 0.41         20.9×           10.23            (52.02 mAP), compared with student-only (48.91) and
    2         51.57 ± 0.15         20.3×           18.74            teacher-only tethering (23.04). The large drop with teacher-
    4         51.60 ± 0.19         18.3×           36.85            only tethering shows the importance of also constraining
    8 (main) 52.02 ± 0.15          11.8×           72.94            the student over a long stream. Tethering both improves on
                                                                    student-only tethering by 3.11 mAP, supporting the use of
   Increasing memory from one to eight clips gradually              the tether in both networks during continuous adaptation.
Table 12. Effect of tethering the teacher, student, or both under
continuous adaptation. Tight mAP is mean ± sample standard
deviation over five seeds. Speed is the target stream’s 1,604.3 min-
utes of annotated playing time divided by mean processing time,
including prediction and adaptation; 1× denotes real-time video
processing. Peak CUDA allocated memory is in GiB.

    Tethered                       Speed relative Peak memory
                   Tight mAP
    networks                       to real time ↑    (GiB)
  Teacher only 23.04 ± 1.10             8.5×           72.94
  Student only 48.91 ± 0.22            13.7×           72.94
  Both (main) 52.02 ± 0.15             11.8×           72.94


9. Qualitative Results
We compare SpoTTA with Source, TENT, TEMA, CoTTA,
UnMix-TNS, and RoTTA-Spot under the visual shifts de-
scribed in Section 6.4. Figures 3, 4, 5, 6, 7, and 8 illustrate
footage degradation, gender, lighting, shading and weather,
camera distance and elevation, and alternate broadcasts,
respectively. Figure 9 shows more examples of how the
adapters perform on the most heavily-shifted final: 1990.
Each video frame appears above its corresponding detection
graph, showing all seven methods under continuous adapta-
tion and a confidence display threshold of 0.7. Gold stars
mark ground-truth times, green stars represent SpoTTA, and
shaded bands indicate ±2.5 seconds around each annota-
tion. Faint markers fall below the confidence threshold and
are not treated as detections. The suppression examples
contain no annotated header within the displayed window.
                     Source          TEMA                TENT             CoTTA                                    Source         TEMA                TENT             CoTTA
                     UnMix-TNS       RoTTA-Spot          SpoTTA           GT                                       UnMix-TNS      RoTTA-Spot          SpoTTA           GT
             100%                                                                                           100%
             80%                                                                                            80%
Confidence




                                                                                               Confidence
             60%                                                                                            60%
             40%                                                                                            40%
             20%                                                                                            20%
              0%                                                                                             0%
               31:00        31:02      31:04         31:06        31:08        31:10   31:12                  31:33       31:35     31:37         31:39        31:41        31:43   31:45
                                                  Time (mm:ss)                                                                                 Time (mm:ss)

                         (a) FWC1994, second half, header 37 at 31:06.                                                 (b) FWWC1991, first half, header 64 at 31:39.

Figure 3.    Temporal footage degradation. In these older broadcasts, SpoTTA places detections closer to the annotated ground truth
headers than the other methods. Both examples show older 4:3 broadcasts with visible differences in image quality and color appearance
from the source footage.




                     Source          TEMA                TENT             CoTTA                                    Source         TEMA                TENT             CoTTA
                     UnMix-TNS       RoTTA-Spot          SpoTTA           GT                                       UnMix-TNS      RoTTA-Spot          SpoTTA           GT
             100%                                                                                           100%
             80%                                                                                            80%
Confidence




                                                                                               Confidence




             60%                                                                                            60%
             40%                                                                                            40%
             20%                                                                                            20%
              0%                                                                                             0%
               09:41        09:43      09:45         09:47        09:49        09:51   09:53                  05:35       05:37     05:39         05:41        05:43        05:45   05:47
                                                  Time (mm:ss)                                                                                 Time (mm:ss)

                    (a) FWC2010, second half of extra time, header 9 at 09:47.                                          (b) FWC1994, second half, header 9 at 05:41.

Figure 4. Gender shift. These examples are drawn from men’s tournaments, whereas the source model is trained on women’s football
footage. Several methods predict the header at the same timestamp, but SpoTTA assigns the highest confidence in both examples.
                    Source         TEMA                TENT             CoTTA                                     Source         TEMA                TENT             CoTTA
                    UnMix-TNS      RoTTA-Spot          SpoTTA           GT                                        UnMix-TNS      RoTTA-Spot          SpoTTA           GT
             100%                                                                                         100%
             80%                                                                                          80%
Confidence




                                                                                             Confidence
             60%                                                                                          60%
             40%                                                                                          40%
             20%                                                                                          20%
              0%                                                                                           0%
               21:01       21:03     21:05         21:07        21:09        21:11   21:13                  46:44        46:46     46:48         46:50        46:52        46:54   46:56
                                                Time (mm:ss)                                                                                  Time (mm:ss)

                       (a) FWWC1991, second half, header 40 at 21:07.                                                (b) FWWC2011, second half, header 53 at 46:50.

Figure 5. Broadcast lighting. Both examples show matches played under stadium floodlights. Left: only SpoTTA exceeds the threshold
near the annotated header. Right: SpoTTA assigns the highest confidence among the seven methods.




                    Source         TEMA                TENT             CoTTA                                     Source         TEMA                TENT             CoTTA
                    UnMix-TNS      RoTTA-Spot          SpoTTA           GT                                        UnMix-TNS      RoTTA-Spot          SpoTTA
             100%                                                                                         100%
             80%                                                                                          80%
Confidence




                                                                                             Confidence




             60%                                                                                          60%
             40%                                                                                          40%
             20%                                                                                          20%
              0%                                                                                           0%
               01:01       01:03     01:05         01:07        01:09        01:11   01:13                  30:26        30:28     30:30         30:32        30:34        30:36   30:38
                                                Time (mm:ss)                                                                                  Time (mm:ss)

                        (a) FWWC1995, second half, header 2 at 01:07.                                            (b) FWWC2015, second half, 30:32 (no annotated header).

Figure 6. Environmental shading and weather. Left: rainy footage from 1995, where SpoTTA assigns the highest confidence. Right:
sunny patches and stadium shadows in 2015, where Source, TEMA, and RoTTA-Spot produce false-positive header detections while
SpoTTA suppresses itself and produces no detection above the threshold.
                     Source          TEMA                TENT             CoTTA                                    Source          TEMA                TENT             CoTTA
                     UnMix-TNS       RoTTA-Spot          SpoTTA           GT                                       UnMix-TNS       RoTTA-Spot          SpoTTA           GT
             100%                                                                                           100%
             80%                                                                                            80%
Confidence




                                                                                               Confidence
             60%                                                                                            60%
             40%                                                                                            40%
             20%                                                                                            20%
              0%                                                                                             0%
               08:20        08:22      08:24         08:26        08:28        08:30   08:32                  06:41       06:43      06:45         06:47        06:49        06:51   06:53
                                                  Time (mm:ss)                                                                                  Time (mm:ss)

                (a) FWWC1999, second half of extra time, header 4 at 08:26.                                              (b) FWC2002, first half, header 13 at 06:47.

Figure 7.    Camera distance and elevation. These examples show viewpoints that are different from the distant and elevated source
viewpoint. Left: SpoTTA localizes the header more precisely than the other methods. Right: SpoTTA assigns highest confidence among
the methods.




                     Source          TEMA                TENT             CoTTA                                    Source          TEMA                TENT             CoTTA
                     UnMix-TNS       RoTTA-Spot          SpoTTA           GT                                       UnMix-TNS       RoTTA-Spot          SpoTTA
             100%                                                                                           100%
             80%                                                                                            80%
Confidence




                                                                                               Confidence




             60%                                                                                            60%
             40%                                                                                            40%
             20%                                                                                            20%
              0%                                                                                             0%
               04:09        04:11      04:13         04:15        04:17        04:19   04:21                  44:25       44:27      44:29         44:31        44:33        44:35   44:37
                                                  Time (mm:ss)                                                                                  Time (mm:ss)

                    (a) FWC1994, second half of extra time, header 3 at 04:15.                                 (b) FWC2002, first half, goalkeeper save at 44:31 (no header).

Figure 8. Alternate broadcast framing. Left: a close-up header, which SpoTTA localizes more closely than the other methods. Right:
a goalkeeper save shown from behind the goal, with no annotated header in the window. TEMA and RoTTA-Spot produce false positive
detections, while SpoTTA remains below the threshold.
                    Source         TEMA                TENT             CoTTA                                    Source          TEMA                TENT             CoTTA
                    UnMix-TNS      RoTTA-Spot          SpoTTA           GT                                       UnMix-TNS       RoTTA-Spot          SpoTTA           GT
             100%                                                                                         100%
             80%                                                                                          80%
Confidence




                                                                                             Confidence




             60%                                                                                          60%
             40%                                                                                          40%
             20%                                                                                          20%
              0%                                                                                           0%
               27:01       27:03     27:05         27:07        27:09        27:11   27:13                  33:45       33:47      33:49         33:51        33:53        33:55   33:57
                                                Time (mm:ss)                                                                                  Time (mm:ss)

                        (a) FWC1990, second half, header 19 at 27:07.                                                  (b) FWC1990, first half, header 28 at 33:51.

Figure 9. Combined heavy shifts in 1990. This final has the highest aggregate shift score (4.61) among the target tournaments, with as
many as five shifts ( , , , , ). Left: SpoTTA assigns the highest confidence. Right: SpoTTA detects a header missed by Source and
RoTTA-Spot at the threshold.
Supplementary References
 [s1] Shyma Alhuwaider, Motasem Alfarra, Juan C Perez, Merey
      Ramazanova, and Bernard Ghanem. Advmem: Adver-
      sarial memory initialization for realistic test-time adap-
      tation via tracklet-based benchmarking. arXiv preprint
      arXiv:2509.02182, 2025.
 [s2] Andreas Geiger, Philip Lenz, and Raquel Urtasun. Are we
      ready for autonomous driving? the kitti vision benchmark
      suite. In Proceedings of the IEEE Conference on Computer
      Vision and Pattern Recognition (CVPR), 2012.
 [s3] Silvio Giancola, Anthony Cioppa, Julia Georgieva, Johsan
      Billingham, Andreas Serner, Kerry Peek, Bernard Ghanem,
      and Marc Van Droogenbroeck. Towards active learn-
      ing for action spotting in association football videos. In
      2023 IEEE/CVF Conference on Computer Vision and Pat-
      tern Recognition Workshops (CVPRW), pages 5098–5108.
      IEEE, 2023.
 [s4] Tzofi Klinghoffer, Jonah Philion, Wenzheng Chen, Or
      Litany, Zan Gojcic, Jungseock Joo, Ramesh Raskar, Sanja
      Fidler, and Jose M Alvarez. Towards viewpoint robust-
      ness in bird’s eye view segmentation. In Proceedings of the
      IEEE/CVF International Conference on Computer Vision,
      pages 8515–8524, 2023.
 [s5] Wei Lin, Shijie Gao, Jiaming Zhang, Marc Pollefeys, Luc
      Van Gool, and Fisher Yu. Video test-time adaptation for ac-
      tion recognition. In Proceedings of the IEEE/CVF Confer-
      ence on Computer Vision and Pattern Recognition (CVPR),
      2023.
 [s6] Aleksej Logacjov, Kerstin Bach, Atle Kongsvold,
      Hilde Bremseth Bårdstu, and Paul Jarle Mork. Harth:
      a human activity recognition dataset for machine learning.
      Sensors, 21(23):7853, 2021.
 [s7] Yuval Netzer, Tao Wang, Adam Coates, Alessandro Bis-
      sacco, Bo Wu, and Andrew Y Ng. Reading digits in nat-
      ural images with unsupervised feature learning. In NeurIPS
      Workshop on Deep Learning and Unsupervised Feature
      Learning, 2011.
 [s8] Xingchao Peng, Ben Usman, Neela Kaushik, Judy Hoff-
      man, Dequan Wang, and Kate Saenko. Visda: The
      visual domain adaptation challenge.         arXiv preprint
      arXiv:1710.06924, 2017.
 [s9] Thomas Pu, Ajad Chhatkuli, Danda Pani Paudel, and Luc
      Van Gool. Rdumb: A simple approach that questions our
      progress in continual test-time adaptation. In Advances in
      Neural Information Processing Systems (NeurIPS), 2023.
[s10] Hemanth Venkateswara, Jose Eusebio, Saurav Orbes-
      Arango, and Sethuraman Panchanathan. Deep hashing net-
      work for unsupervised domain adaptation. In Proceedings
      of the IEEE Conference on Computer Vision and Pattern
      Recognition (CVPR), 2017.
