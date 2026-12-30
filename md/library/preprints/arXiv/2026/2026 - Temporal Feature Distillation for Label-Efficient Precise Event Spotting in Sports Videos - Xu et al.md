<!-- source: library/preprints/arXiv/2026/2026 - Temporal Feature Distillation for Label-Efficient Precise Event Spotting in Sports Videos - Xu et al.pdf -->
<!-- item: https://arxiv.org/abs/2607.10998 -->
<!-- authors: Hao Xu; Xinyu Wei; Sam Wells; Sunil Aryal -->
<!-- machine conversion from the stored PDF via pdftotext, 2026-12-30; equations, tables and figures are NOT preserved - consult the PDF for those -->

# Temporal Feature Distillation for Label-Efficient Precise Event Spotting in Sports Videos

                                             Temporal Feature Distillation for Label-Efficient Precise Event
                                                              Spotting in Sports Videos
                                                                         Hao Xu                                                            Xinyu Wei
                                                                  Deakin University                                                      Champion Data
                                                                Melbourne, Australia                                                  Melbourne, Australia
                                                          august.xu@research.deakin.edu.au                                      felix.wei@championdata.com.au

                                                                       Sam Wells                                                           Sunil Aryal
                                                                Paralympics Australia                                                  Deakin University
                                                                 Melbourne, Australia                                                Melbourne, Australia
                                                             sam.wells@paralympic.org.au                                           sunil.aryal@deakin.edu.au

                                         Abstract                                                                  category of events—such as a forehand stroke in tennis or a pass in
                                         Precise Event Spotting (PES) requires distinguishing visually similar     soccer—from long, untrimmed video sequences [6]. Unlike coarse
                                         yet semantically distinct adjacent frames, making it fundamentally        action recognition, PES requires frame-level temporal precision and
                                         different from image classification and coarse action recognition.        faces unique challenges inherent to sports scenarios, including rapid
                                                                                                                   motion, frequent occlusion, camera motion, and visually subtle
arXiv:2607.10998v1 [cs.CV] 13 Jul 2026




                                         Although self-distillation methods such as DINO have shown strong
                                         representation learning ability in images, we find that directly apply-   events [6, 30, 31].
                                         ing them to PES is ineffective: without supervised guidance, subtle           Although recent fully supervised methods have achieved promis-
                                         but crucial motion cues are often suppressed as noise, leading to         ing results on multiple sports datasets [6, 16, 26, 31, 37], their re-
                                         representations that are insensitive to precise event boundaries.         liance on dense frame-level annotations limits scalability [17]. An-
                                         To address this, we propose Temporal Feature Distillation, a semi-        notating sports videos is time-consuming, often requires expert
                                         supervised objective that aligns temporally informative backbone          knowledge, and can be inconsistent when event boundaries are
                                         features, rather than projection-head outputs, to preserve motion-        ambiguous. The challenge is even greater in amateur sports videos,
                                         sensitive and boundary-aware cues for frame-level localization. A         where lower frame rates make precise timestamp annotation more
                                         supervised warm-up with a ramp-up schedule further stabilizes             difficult.
                                         training by ensuring that meaningful event cues are learned be-               Another defining characteristic of sports videos is their continu-
                                         fore unlabeled distillation begins. We also introduce Transformer         ous and large-scale generation, as new matches are recorded daily
                                         Gate Shift, a multi-scale gated shifting module that injects motion-      across professional and amateur levels. Effectively leveraging this
                                         aware temporal information into Vision Transformers. Experiments          ever-growing pool of unlabeled data is therefore essential. In paral-
                                         on four fine-grained sports benchmarks show consistent improve-           lel, Unsupervised (USL) and semi-supervised learning (SSL) have
                                         ments over fully supervised and semi-supervised baselines. Under          gained substantial attention and demonstrated success in various
                                         10% supervision on FSPerf, our method improves mAP by 4.54                domains, including 2D image classification [2, 33], segmentation,
                                         points over the strongest competing approach, and with only 80%           and general video action recognition [8, 9, 19, 20, 29, 32, 34]. De-
                                         labeled data, it matches or surpasses the fully supervised 100% base-     spite this progress, such approaches remain largely underexplored
                                         line on two of the four datasets. Code is available at the anonymous      in sports-specific PES, where their potential impact is particularly
                                         repository: https://anonymous.4open.science/r/TFD-8535.                   significant.
                                                                                                                       Although SSL and USL have been highly effective for image
                                         CCS Concepts                                                              representation learning, directly applying existing self-distillation
                                                                                                                   frameworks to PES is non-trivial. Methods such as DINO [2, 14, 18]
                                         • Computing methodologies → Computer vision.
                                                                                                                   align projection-head outputs across augmented views to encourage
                                                                                                                   semantic invariance, which is well suited to image classification. In
                                         Keywords                                                                  contrast, PES requires discriminating between temporally adjacent
                                         Precise event spotting, semi-supervised learning, sports video un-        frames that may appear visually similar yet correspond to different
                                         derstanding                                                               event states. Enforcing strong projection-level invariance in this
                                                                                                                   setting can suppress the subtle temporal boundary cues required
                                         1    Introduction                                                         for precise spotting.
                                                                                                                       Through systematic analysis (Figure 4), we observe that DINO-
                                         With the rapid growth of broadcast and amateur recordings, sports
                                                                                                                   style projection alignment over-smooths representations across
                                         videos have become an important source for performance analy-
                                                                                                                   neighboring frames, reducing boundary sensitivity that is criti-
                                         sis, coaching, and audience engagement [36]. Among sports video
                                                                                                                   cal for PES. Motivated by this observation, we propose Temporal
                                         understanding tasks, detecting the precise moment of key events
                                                                                                                   Feature Distillation (TFD), which aligns temporally structured back-
                                         plays a fundamental role in interpreting game dynamics [6].
                                                                                                                   bone features rather than projection-head outputs.
                                            Precise Event Spotting (PES) is a task specifically designed for
                                         sports videos, aiming to identify both the temporal location and the

Conference’17, July 2017, Washington, DC, USA                                                          Hao Xu, Xinyu Wei, Sam Wells, and Sunil Aryal




Figure 1: Performance comparison across four sports datasets under varying annotation ratios. Our method consistently
outperforms both the supervised baseline and the strongest competing SSL method across label regimes. Using only 80% labeled
data, it matches or surpasses the fully supervised 100% baseline on 2 of 4 datasets. At 10% supervision, our method shows
consistent gains across all datasets.


    Furthermore, we introduce a temporal-aware Vision Transformer            Existing PES methods primarily adopt two paradigms for tempo-
backbone by integrating a multi-scale gated shifting mechanism            ral modeling: transformer-based approaches and lightweight shift-
into a standard 2D ViT. This design enables temporal information ex-      based modules. Transformer-based methods [1, 30, 40] and more
change across frames while retaining the simple and effective struc-      complex temporal modeling designs [16] are capable of capturing
ture of image-based transformers, without relying on dedicated            long-range temporal dependencies, but often incur substantial com-
video-specific architectures. In addition, we propose motion-aware        putational overhead, typically exceeding 600 GFLOPs. In contrast,
and temporally consistent augmentation strategies that explicitly         lightweight temporal modules such as TSM [10], GSM [21], and GSF
emphasize moving objects—an important characteristic of sports            [22] enable 2D vision backbones to model temporal information
videos, where background appearance often remains largely static          efficiently, achieving competitive accuracy with significantly lower
and event-relevant information is primarily driven by motion.             computational cost (approximately 40–45 GFLOPs). Owing to this
    Extensive experiments across multiple sports datasets show that       favorable efficiency–accuracy trade-off, shift-based modules have
our approach consistently outperforms existing SSL methods and            become a core component of several state-of-the-art PES models
strong fully supervised baselines, particularly in low-label regimes.     [6, 16, 26, 31].
Under only 10% supervision on FSPerf, it improves mAP by 4.54                E2E-Spot [6] established a strong and efficient baseline for PES
points over the strongest competing approach. As shown in Figure 1,       by integrating GSM into a RegNetY [15] backbone and is widely
it also matches or exceeds the fully supervised 100% baseline using       regarded as a foundational model in this domain. Building upon this
only 80% labeled data on two of the four datasets.                        framework, subsequent works have improved temporal discrimi-
    Our key contributions are summarized as follows:                      nation through finer-grained temporal perception (T-DEED [31]),
                                                                          vision–language feature fusion (UGLF [26]), and enhanced spa-
     • Temporal Feature Distillation: a task-driven alternative           tial–temporal feature injection combined with contrastive learning
       to DINO-style self-distillation that replaces projection-head      (ASTRM [16]). Multimodal approaches such as ASTRA [30] fur-
       alignment with temporally structured backbone-feature align-       ther extend PES by incorporating audio cues to complement visual
       ment, preserving motion-sensitive and boundary-aware cues          information. Notably, all these methods rely on fully supervised
       for frame-level event localization.                                learning, requiring extensive frame-level annotations.
     • A multi-scale gated shifting module tailored for Vision
       Transformers that enables temporal exchange without re-            2.2    Unsupervised Learning
       quiring a dedicated video-transformer design.                      Unsupervised learning, particularly in the form of self-supervised
     • Motion-aware and temporally consistent augmenta-                   learning, has emerged as an effective paradigm for pretraining
       tion strategies designed specifically for sports videos to         deep models without relying on manual annotations. By designing
       prevent trivial learning and enhance temporal continuity.          surrogate learning objectives, self-supervised methods enable mod-
                                                                          els to learn meaningful representations that can be transferred to
                                                                          downstream tasks with limited labeled data.
2 Related Work                                                               Among these approaches, DINO [2] has demonstrated that strong
                                                                          visual representations can be learned through self-distillation by
2.1 Precise Event Spotting                                                enforcing consistency between different augmented views of the
PES was originally introduced by Hong et al. [6] as a task specifically   same image, without using any labels. Models pretrained with
designed for sports video understanding. The objective of PES is to       DINO achieve competitive performance after fine-tuning on small
predict a set of temporal locations (frame indices) at which events       labeled datasets. Building upon this idea, Teeti et al. [24] extends
occur, along with their corresponding event classes. A prediction is      self-distillation to videos by introducing asymmetric temporal con-
considered correct if its timestamp falls within a tolerance window       texts, where the teacher observes a broader temporal window to
of 𝛿 frames around a ground-truth event and the predicted class           encourage the student to predict future information and capture
label is correct, where 𝛿 is typically set between 1 and 3 frames.        temporal dependencies.

Temporal Feature Distillation for Label-Efficient Precise Event Spotting in Sports Videos                                                             Conference’17, July 2017, Washington, DC, USA



                                       Teacher (EMA Student)

                                           ViT Encoder Block                  ViT TGS                                     ViT Encoder                 ViT TGS




                                                                                        Left Shift
                                                          Delta = 1                       Static
                                                            Frame X                     Right Shift
           Weak
                                                                                                                                                                                  (T,E)


                                                         Conv 1D (delta =1)      Gate
                                                                                                                                                         TFD




                                                                                                      Softmax Weighting



                                                                                                                              Linear Projection
                                                         (Linear + Sigmoid)


                                                                ⊙                                                                                 ⊕
                                                         Shifting Operation




       Strong (Motion                                          Delta = 3
      Aware + Temporal
          Dropout)                                             Delta = 5



                                           ViT Encoder Block                  ViT TGS                                     ViT Encoder                 ViT TGS                 Temporal Block

                                        Student




Figure 2: Overall architecture of the proposed SSL framework. The student and EMA teacher networks are built upon ViT
encoder blocks with TGS modules and a temporal block. Multi-scale gated temporal shifting and motion-aware augmentations
are used to enable effective temporal feature distillation.


   Alternatively, VideoMAE [25] adopts a masked autoencoding                                    al. [11] represents one of The first attempts to apply SSL to sports
strategy with a high masking ratio, training models to reconstruct                              video event spotting via multimodal knowledge distillation, where
masked video content and thereby learn compact spatiotemporal                                   a student RGB model is guided by a teacher, integrating pose estima-
representations. While these methods have shown strong perfor-                                  tion, ball tracking, and court detection. While effective, this reliance
mance in representation learning, they are primarily designed for                               on multiple domain-specific pretrained models limits scalability
pretraining and do not directly address task-specific supervision                               and generalisability. In contrast, our approach operates purely on
such as frame-level event localization.                                                         RGB frames without any auxiliary components.


2.3      Semi-Supervised Learning                                                               3 Method
Semi-supervised learning aims to leverage large amounts of un-                                  3.1 Problem Definition
labeled data alongside a limited set of labeled samples [3], often                              We consider PES in sports videos under a semi-supervised setting.
incorporating techniques from self-supervised learning. SSL has                                 Given an input clip 𝑋 ∈ R𝑇 ×𝐻 ×𝑊 ×3 , the task is to predict an event
been extensively studied in 2D vision tasks such as image classi-                               class for each frame. The training set D = {𝑋𝑖 }𝑖=1
                                                                                                                                                  𝑁 is divided into a
fication, image retrieval, and object detection. Motivated by these                             labeled subset D𝑙 , which provides frame-level event annotations,
successes, recent works have increasingly explored SSL in the video                             and an unlabeled subset D𝑢 , which contains no annotations. Our
domain [3]. Most image or video-based SSL methods are built upon                                objective is to improve frame-level event classification by exploiting
two core principles: consistency regularization and pseudo-labeling                             D𝑢 together with the limited labeled data in D𝑙 .
[27]. Consistency regularization encourages a model to produce in-
variant predictions under perturbations in the input or model space,
while pseudo-labeling assigns high-confidence predictions on un-                                3.2                       Transformer Gate Shift (TGS)
labeled data as supervisory signals during training. Consistency-                               Vision Transformers (ViTs) have been widely adopted across com-
based approaches typically rely on data augmentations or multi-                                 puter vision tasks, including self-supervised representation learning
view sampling to enforce feature or prediction consistency across                               in DINO [2], due to their strong ability to capture fine-grained spa-
different views of the same video. Representative methods include                               tial details and the interpretability offered by self-attention mech-
FixMatch [20], SVFormer [34], End-to-End Semi-Supervised Learn-                                 anisms. In contrast, existing fully supervised approaches for PES
ing for Video [8], VideoSSL [7], and recent extensions tailored                                 predominantly rely on 2D CNN backbones for their simplicity
for video representation learning [9]. In contrast, pseudo-labeling-                            and efficiency. When combined with temporal modules such as
based approaches focus on generating reliable labels for unlabeled                              MFS [37], GSM [21], GSF [22], and TSM [10], CNN-based models
data, often through teacher–student frameworks or multi-view                                    can capture temporal information without introducing dedicated
agreement mechanisms [13, 19, 28, 32, 35]. Recent work by Liu et                                video backbones. However, these temporal modules are primarily

Conference’17, July 2017, Washington, DC, USA                                                             Hao Xu, Xinyu Wei, Sam Wells, and Sunil Aryal


                                                                         remains unchanged. This design enables feature-wise control over
                                                                         whether and how temporal information is exchanged across frames.
                                                                           Temporal shifting is then applied as
                                                                                                                                               
                                                                                                         (𝑑 )                (𝑑 )        (𝑑 )
                                                                             Y (𝑑 ) = Concat Shift−𝑑 ( X̃past ), Shift+𝑑 ( X̃future ), X̃static   , (5)

                                                                         where Shift−𝑑 and Shift+𝑑 denote temporal shifts toward the past
                                                                         and future, respectively.
                                                                            The outputs from different temporal scales are fused using learn-
                                                                         able softmax-normalized weights:
                                                                                          ∑︁                        exp(𝑤𝑑 )
Figure 3: Effect of the proposed Temporal Motion Augmenta-                           Y=       𝛼𝑑 Y (𝑑 ) , 𝛼𝑑 = Í                  .       (6)
tion. The top row shows augmented frames, while the bottom                                 𝑑∈D                    𝑗 ∈ D exp(𝑤 𝑗 )
row presents the corresponding original images.
                                                                            Finally, a projection layer and a residual connection are applied:
                                                                                                     Z = X + Proj(Y),                               (7)
designed for convolutional architectures, and effective temporal
modelling mechanisms for 2D ViTs remain underexplored.                   yielding temporally enhanced token representations that can be
   To address this limitation, we adopt a Vision Transformer back-       seamlessly integrated into standard Vision Transformer blocks.
bone and propose TGS as shown in Figure 2, a temporal module
tailored for ViTs. TGS enables temporal information exchange while       3.3     Temporal Motion Augmentation (TMA)
preserving the core token-processing structure of image-based            Consistency regularization typically trains a student to match a
transformers. In practice, TGS is inserted at the end of each ViT        teacher under stronger augmentations, encouraging invariance
encoder block, allowing temporal information to be progressively         to input perturbations. While effective in image-based learning,
injected throughout the backbone. Let the input token features be        directly applying standard image augmentations to sports videos is
X ∈ R𝐵×𝑇 ×𝑁 ×𝐶 , where 𝐵 denotes the batch size, 𝑇 the temporal          suboptimal. Random cropping or masking may remove small but
length, 𝑁 the number of tokens per frame, and 𝐶 the feature dimen-       critical cues such as the ball, and large static background regions
sion. We first apply layer normalization and ReLU activation to X,       can dominate the augmented views, reducing sensitivity to event-
and then reshape the features to X̃ ∈ R (𝐵·𝑁 ) ×𝐶 ×𝑇 so that temporal    relevant motion.
convolution can be applied independently to each token sequence             To address this, we propose TMA, shown in Figure 3, which is
along the temporal dimension. To capture temporal context at mul-        designed to emphasize motion-sensitive regions in sports videos.
tiple scales, we apply depthwise 1D convolutions with kernel sizes       Our design is motivated by the observation that the most informa-
𝑘𝑑 = 2𝑑 + 1, where 𝑑 ∈ D = {1, 3, 5}. For each scale, the temporally     tive elements in PES are typically moving objects, such as the ball
aggregated feature is passed through an MLP that preserves the           and player contact regions.
channel dimension 𝐶, followed by a sigmoid activation to generate           Concretely, we compute a motion map using frame differences
a full element-wise gate:                                                between adjacent frames, which highlights moving regions with-
                                                                     out requiring external components such as tracking or detection
                 G (𝑑 ) = 𝜎 MLP Conv1D (𝑑 ) ( X̃) ,               (1)
                                                                         models. The motion map is divided into non-overlapping spatial
where Conv1D (𝑑 ) operates along the temporal dimension and G (𝑑 ) ∈     patches, and each patch is assigned a motion score by averaging its
R (𝐵·𝑁 ) ×𝐶 ×𝑇 is the resulting gate tensor. Unlike GSM, GSF, and re-    top 2% highest-motion pixels. This top-percentile strategy helps pre-
lated gating-based temporal modules that typically generate coarse       serve small but fast-moving objects that would otherwise be over-
gates for only a few channel groups, TGS produces a gate value for       whelmed by static background areas. Patches are then ranked by
every feature element. This full element-wise gating allows finer        motion score, and the highest-motion regions are preserved while
control over temporal information flow and helps preserve subtle         the remaining background regions are down-weighted, thereby
local cues that are important for precise event spotting. The input      encouraging the model to focus on motion-relevant cues.
features are split equally along the channel dimension into three           In addition, we introduce temporal masking by randomly drop-
groups,                                                                  ping multiple short temporal segments from each clip. This forces
                                                                       the model to infer missing information from surrounding frames
                       X = Xpast, Xfuture, Xstatic ,              (2)
                                                                         and encourages stronger temporal reasoning. Together, these spa-
and the corresponding gates are partitioned in the same way:             tial and temporal augmentations produce more informative views
                        h
                          (𝑑 )    (𝑑 )      (𝑑 )
                                                   i                     for consistency-based learning in semi-supervised PES.
                G (𝑑 ) = Gpast , Gfuture , Gstatic   .       (3)

   Each component is modulated by its corresponding gate:                3.4     Temporal Feature Distillation (TFD)
                                                                         While TGS already yields strong performance under fully super-
            X̃∗(𝑑 ) = G∗(𝑑 ) ⊙ X∗,   ∗ ∈ {past, future, static},   (4)
                                                                         vised training, effectively leveraging large amounts of unlabeled
where ⊙ denotes element-wise multiplication. Only the gated past         sports videos remains essential for further improving generaliza-
and future groups are temporally shifted, while the static group         tion. To this end, we adopt a self-distillation framework inspired

Temporal Feature Distillation for Label-Efficient Precise Event Spotting in Sports Videos                                 Conference’17, July 2017, Washington, DC, USA


                                                                        Inter-frame Cosine Similarity: TFD vs DINO
                                                                    (Lower at boundary = higher boundary sensitivity)
                 Inter-frame cosine similarity   1.0

                                                 0.8
                        cos(f_t, f_{t+1})

                                                 0.6

                                                 0.4
                                                           TFD (Ours)
                                                 0.2       DINO
                                                           GT event boundary
                                                 0.0
                                                       0             20             40                  60                    80
                                                                                  Frame index (within clip)

Figure 4: Inter-frame cosine similarity between adjacent backbone features for TFD (ours) and DINO on a representative
Tennis clip. TFD features consistently exhibit sharp similarity drops at ground-truth event boundaries (dotted lines), indicating
high boundary sensitivity. DINO features remain near-constant (1̃.0) across most boundaries, confirming that projection-level
invariance suppresses the temporal discriminability required for precise event spotting.


by DINO, while introducing task-driven modifications specifically                            to as low as 0.003 at one boundary compared to 0.999 for DINO —
tailored for PES.                                                                            while maintaining a non-boundary average of 0.936, demonstrating
   Given an input video clip X ∈ R𝐵×𝑇 ×𝐶 ×𝐻 ×𝑊 , we generate two                             that TFD preserves boundary-sensitive representations without
augmented views using weak and strong augmentation strategies,                               collapsing overall feature quality.
denoted as X𝑤 and X𝑠 , respectively. The student network processes                              To address this issue, we introduce Temporal Feature Distillation,
the strongly augmented view X𝑠 , while the teacher network pro-                              which aligns temporally structured backbone features produced
cesses the weakly augmented view X𝑤 . The teacher parameters                                 by the TGS-enhanced ViT directly, rather than projected repre-
are updated as an exponential moving average (EMA) [23] of the                               sentations. By distilling features that explicitly encode multi-scale
student parameters, providing stable targets during training.                                temporal dependencies, TFD better preserves motion-sensitive and
   Unlike standard DINO-style self-distillation, which aligns projection-                    boundary-aware information that is crucial for frame-level event
head outputs to promote semantic invariance, such invariance is less                         spotting. In addition, we observe that purely unsupervised pre-
suitable for PES. PES requires distinguishing between temporally                             training is insufficient for PES. For computational efficiency, sports
adjacent frames that are visually similar yet semantically distinct.                         videos are typically resized to relatively low resolutions, where
Enforcing projection-level invariance can suppress subtle temporal                           small but critical objects such as tennis or table tennis balls may
boundaries and motion-sensitive cues that are critical for accurate                          occupy only a few pixels. Without supervised guidance, these sub-
event localization. In sports videos, this may bias the model toward                         tle motion cues can be treated as noise and ignored by the model.
dominant large-scale motion, such as player movement, while re-                              To mitigate this issue, we adopt a supervised warm-up strategy, in
ducing sensitivity to small but semantically important objects such                          which the model is first trained on labeled data to establish event-
as the ball, as illustrated in Figure 5. This limitation can be partially                    aware and object-sensitive representations. The unlabeled distilla-
understood through DINO’s prototype-based design. DINO learns                                tion loss is then gradually introduced using a ramp-up schedule,
a large set of prototypes to capture diverse semantic categories                             enabling the model to exploit unlabeled data without suppressing
in image datasets. However, frames within a short sports video                               small yet essential event cues. Together, these design choices enable
clip typically occupy a much narrower semantic space and exhibit                             effective semi-supervised learning for PES by combining the sta-
high visual similarity. As a result, projection-head alignment may                           bility of self-distillation with task-aware temporal representations
encourage neighboring frames to map to a limited subset of pro-                              and motion-focused supervision.
totypes, reducing temporal separability and weakening sensitivity
to fine-grained event transitions. This reveals a mismatch between                              Distillation Objective. Let the teacher and student networks ex-
projection-level invariance and the frame-level localization objec-                          tract backbone features from the weakly and strongly augmented
tive of PES.                                                                                 views:
   To empirically validate this claim, Figure 4 visualises the inter-                                F𝑡 = T (X𝑤 ),    F𝑠 = S(X𝑠 ),       F𝑡 , F𝑠 ∈ R𝐵×𝑇 ×𝐷 ,        (8)
frame cosine similarity cos(𝑓𝑡 , 𝑓𝑡 +1 ) between adjacent backbone
features for both TFD and DINO on a representative Tennis clip.                              where T denotes the EMA teacher and S the student. Features
DINO features remain near-constant (≥0.999) across almost all                                are ℓ2 -normalized along the channel dimension, and gradients are
ground-truth event boundaries, confirming that projection-level                              stopped on the teacher branch.
invariance suppresses temporal discriminability. In contrast, TFD                               Temporal alignment loss. We align temporally corresponding
features exhibit sharp similarity drops at boundaries — reducing                             frames by minimizing cosine distance between teacher and student

Conference’17, July 2017, Washington, DC, USA                                                                     Hao Xu, Xinyu Wei, Sam Wells, and Sunil Aryal


features:                                                                           For TMA, each frame is partitioned into a 16 × 16 grid. We identify
                               𝐵 ∑︁                                                the 9 grid cells with the largest temporal variation and apply the
                        1     ∑︁                                   
            Lalign =                              𝑠
                                         1 − cos F𝑏,𝑡       𝑡
                                                      , sg(F𝑏,𝑡 )        ,    (9)   augmentation with probability 0.5. For frame masking, the mask
                       𝐵|Ω|                                                         length is set to 3, with at most 5 masked segments per video clip.
                              𝑏=1 𝑡 ∈Ω

where Ω = {1, . . . ,𝑇 } denotes the set of temporal indices (identical             More details can be found in the supplementary materials.
for the weak and strong views), and sg(·) indicates the stop-gradient
operator.                                                                           5.2    Evaluation Protocol
   Supervised loss. For labeled data, the event spotting head is                    We evaluate our method under semi-supervised settings across all
trained with the standard cross-entropy loss:                                       datasets by varying the proportion of labeled training data. Specifi-
                              Lsup = CE( ŷ, y),                             (10)   cally, we consider 10%, 20%, 40%, and 80% labeled data, covering both
                                                                                    low-label and label-rich regimes, with particular emphasis on the
where ŷ denotes the predicted class probabilities and y the ground-                low-label setting. For fair comparison, all methods are trained with
truth event labels.                                                                 three different random seeds, and the reported results are averaged
   Overall objective. The final training objective combines the                     across runs. We follow the standard evaluation protocols adopted
supervised loss and the temporal feature distillation loss:                         in recent state-of-the-art PES methods [6, 16, 31]. Performance is
                        LTFD = Lsup + 𝜆(𝑡) Lalign,                           (11)   measured using Average Precision within a temporal tolerance of 𝛿
                                                                                    frames (AP@𝛿). AP is computed independently for each event class,
The weight 𝜆(𝑡) is introduced after a supervised warm-up stage
                                                                                    and mean Average Precision (mAP) is obtained by averaging across
and is progressively increased using a cosine ramp-up schedule.
                                                                                    all classes. Following prior work, we emphasize strict localization
Specifically, the model is first trained using only Lsup for 5 epochs.
                                                                                    performance, particularly at 𝛿 = 1. Results under other tolerance
The distillation term is then activated and its weight is gradually
                                                                                    settings, including 𝛿 ∈ {0, 2}, are provided in the supplementary
increased from 0 to 1 over the next 10 epochs, after which it remains
                                                                                    materials.
fixed at 1 for the rest of training.
                                                                                       Baselines. We compare our method against recent fully super-
                                                                                    vised, semi-supervised, and self-supervised approaches. For meth-
4    Datasets                                                                       ods not originally designed for PES, particularly SSL and USL meth-
To evaluate the effectiveness of our method, we conduct experi-                     ods, we adapt them to the PES setting under a unified implemen-
ments on several widely adopted PES benchmarks, including Ten-                      tation protocol. In particular, all ViT-based baselines use the same
nis, Figure Skating, and FineDiving. Tennis [6] contains 3,345                      ViT-S + TGS backbone, together with the same input resolution, clip
video clips collected from 28 professional tennis matches, recorded                 length, optimizer, training schedule, and evaluation protocol unless
at 25 or 30 FPS. The dataset includes 33,791 frame-level event anno-                method-specific components require otherwise. This controlled
tations across six event categories. Following the standard protocol,               setting reduces confounding factors from backbone architecture
videos from 19 matches are used for training and validation, while                  and temporal modeling capacity, allowing the comparison to focus
the remaining 9 matches are reserved for testing. Figure Skating                    mainly on differences in learning objectives. Since some SSL/USL
[5] includes 371 short-program performances extracted from 11                       methods were originally proposed with different architectural or
broadcast videos recorded at 25 FPS during Winter Olympics and                      procedural assumptions, these results should be interpreted as con-
World Championships events. The dataset provides 3,674 anno-                        trolled adaptations to PES rather than exact reproductions of each
tated events across four classes. Following [6], we evaluate on two                 method’s original optimal setting. For fully supervised baselines,
standard splits: the Competition Split (FSComp) and the Perfor-                     results under 100% annotation are provided in the supplementary
mance Split (FSPerf). FineDiving [38] contains 3,000 diving clips                   material.
with temporal annotations, totaling 7,010 events across four classes.
We convert the annotations into frame-level labels following the
                                                                                    5.3    Performance Comparison
evaluation protocol in [6] to ensure consistency with existing PES
benchmarks.                                                                         Table 1 presents quantitative comparisons with recent fully super-
                                                                                    vised, SSL, and USL approaches under varying annotation ratios.
5 Evaluations                                                                       Overall, our method achieves the best mAP in 14 out of 16 evalua-
                                                                                    tion settings, demonstrating consistent superiority across datasets
5.1 Experimental Details                                                            and supervision regimes. The advantage is particularly pronounced
All experiments are conducted on 8 NVIDIA A100 GPUs. Unless oth-                    in low-label scenarios, where effective utilization of unlabeled data
erwise specified, models are trained for 50 epochs with a batch size                becomes critical. Under the 10% annotation setting, our method
of 4 using the AdamW optimizer [12]. The learning rate and weight                   consistently delivers the largest performance gains. For example,
decay are both set to 1 × 10−4 , and the default clip length is 100                 on FSPerf with 10% labeled data, the strongest competing method
frames. In semi-supervised training, the teacher model is updated as                (ASTRM) achieves 45.75 mAP, whereas our method reaches 50.29
an EMA of the student following Mean Teacher [23]. We use a base                    mAP, yielding a substantial improvement of +4.54. Similar trends
EMA decay of 0.9995 and a fast EMA decay of 0.99. We first perform                  are observed across all four datasets, where our approach outper-
a supervised warm-up for 5 epochs. The unlabeled distillation loss                  forms both fully supervised and SSL baselines under limited super-
is then introduced progressively using a cosine ramp-up schedule                    vision. As the amount of labeled data increases, our method remains
over 10 epochs, with the maximum weighting coefficient 𝜆 set to 1.                  competitive and maintains leading performance in most cases. On

Temporal Feature Distillation for Label-Efficient Precise Event Spotting in Sports Videos                                          Conference’17, July 2017, Washington, DC, USA


Table 1: Performance comparison (mAP %) under different annotation ratios (10%, 20%, 40%, 80%) across fine-grained sports
datasets. Our method demonstrates clear advantages in low-label regimes while remaining competitive as supervision increases.
Complete results for all annotation ratios are provided in the supplementary material.

 Model                             Tennis                                           FS_Comp                           FS_Perf                          FineDiving
                        0.1      0.2    0.4           0.8            0.1           0.2    0.4       0.8     0.1     0.2     0.4      0.8      0.1      0.2    0.4        0.8
 Fully Supervised
 ASTRM [16]            76.61    86.33     90.46      92.97        31.71        55.42       65.94   72.49   45.75   61.69   74.14    79.96    45.50    57.02    62.86    66.19
 E2E-200 [6]           64.38    79.70     88.11      91.84        23.72        51.01       63.66   72.67   37.20   59.72   73.08    79.14    39.12    55.08    56.88    63.35
 T-Deed [31]           36.69    65.04     80.21      91.44        15.21        41.93       56.96   67.43   20.32   51.81   68.40    77.95    34.31    51.12    58.06    65.89
 MFS [37]              37.84    71.15     86.39      91.38        16.37        49.24       63.33   70.08   29.34   57.55   73.39    78.45    40.77    55.02    60.58    65.39
 ViT-Tiny [4]          10.96    44.60     60.40      71.30        2.65         11.55       23.57   47.99   2.13    17.27   39.74    57.71    34.65    48.42    57.87    64.32
 ViT-Small [4]         46.32    60.61     73.42      80.34        25.23        35.33       53.53   65.58   27.80   38.71   40.03    59.34    43.68    53.38    60.61    63.88
 SSL & USL
 Kwon et al. [9]       70.13    81.33     88.42      89.55        17.81        52.29       66.34   66.95   36.61   65.35   74.91    75.93    52.01    58.28    62.90    67.92
 Teeti et al. [24]     72.08    83.61     89.27      92.10        24.08        48.95       63.18   75.82   45.07   62.49   68.10    82.71    51.92    58.33    61.75    67.66
 Zhou et al. [39]      79.76    82.86     91.92      92.39        37.94        56.80       60.30   74.73   42.62   61.03   51.67    80.85    50.15    59.08    61.10    65.02
 Dino [2]              69.55    75.62     83.92      88.92        24.00        34.08       57.10   63.04   18.82   42.62   67.67    72.28    41.82    45.62    48.98    55.70
 Ours
 Ours (ViT-S)         80.19     85.70     90.81      93.04        38.29       65.58        70.20   79.27   50.29   69.08   77.63    84.52    52.87    60.33    63.22    66.57


Table 2: Ablation on Tennis and FSPerf with ViT backbones.                                          not limited to low-resource settings. In summary, the results in-
Results are mAP (%) at 𝛿 = 1 using 10% labeled data. (1) evalu-                                     dicate that our method (1) substantially improves performance in
ates the contributions of TGS and TFD across backbone scales;                                       low-label regimes, (2) scales effectively as supervision increases,
(2) compares TFD with different view generation strategies,                                         and (3) generalizes well across datasets of varying difficulty.
where Δ is relative to TFD + Standard Views; and (3) studies
clip length for the full model, where Δ is relative to the de-
fault setting 𝐿 = 100.                                                                              5.4    Ablations
                                                                                                    We conduct ablation studies to analyze the contribution of each de-
                                                     Tennis                   FSPerf                sign component, as shown in Table 2. All results are reported under
  Section     Variant
                                                  mAP         Δ            mAP         Δ            a strict temporal tolerance of 𝛿 = 1, and experiments are performed
                                                                                                    on two representative datasets (Tennis and FSPerf) to demonstrate
  (1) Architectural Contribution
                                                                                                    that the observed trends are consistent across different sports sce-
              ViT-Tiny                            10.96       –             2.13       –
                                                                                                    narios. All ablations are conducted under the 10% labeled setting
              ViT-Tiny + TGS                      44.77     +33.81          9.70     +7.57
                                                                                                    with identical training configurations unless otherwise specified.
              ViT-Tiny + TFD                      52.60     +41.64          8.61     +6.48
                                                                                                       TGS. We first evaluate the impact of the proposed TGS under
              ViT-Tiny + TGS + TFD                72.26     +61.30         24.09     +21.96
              ViT-Small                           51.56       –            28.61       –
                                                                                                    fully supervised training by comparing both ViT-Tiny and ViT-
              ViT-Small + TGS                     68.39     +16.83         41.37     +12.76
                                                                                                    Small backbones with and without TGS. As shown in Table 2, adding
              ViT-Small + TFD                     60.85     +9.29          29.50     +0.89
                                                                                                    TGS consistently improves performance across both model scales.
              ViT-Small + TGS + TFD               80.19     +11.80         50.29     +8.92          For ViT-Tiny, TGS boosts mAP from 10.96 to 44.77 on Tennis and
                                                                                                    from 2.13 to 9.70 on FSPerf. For ViT-Small, it further improves
  (2) TFD Under Different View Generation Strategies                                                performance from 51.56 to 68.39 on Tennis and from 28.61 to 41.37
            TFD + Standard Views             75.32   –                     48.56       –            on FSPerf, corresponding to gains of +16.83 mAP and +12.76
            TFD + Temporal Aug. (Ours) 80.19 +4.87                         50.29     +1.73
                                                                                                    mAP, respectively. These results show that TGS effectively injects
  (3) Varying Clip Length (Full Model)                                                              temporal modeling capacity into ViT backbones, with consistent
             𝐿 = 50                               73.50      -6.69         55.85     +5.56          benefits across different model sizes.
             𝐿 = 75                               77.38      -2.81         56.97     +6.68             TFD. We further analyze the proposed TFD objective under
             𝐿 = 100                              80.19        –           50.29       –            different view generation strategies. Even with standard augmenta-
             𝐿 = 125                              76.72      -3.47         58.97     +8.68          tion, TFD already outperforms the fully supervised ViT baseline,
             𝐿 = 200                              76.04      -4.15         58.78     +8.49          showing its ability to exploit unlabeled data effectively. However,
                                                                                                    TFD without TGS is suboptimal, as vanilla ViT primarily captures
                                                                                                    spatial features and lacks explicit temporal modeling. When com-
Tennis, where even 10% supervision already provides strong learn-                                   bined with TGS, TFD becomes substantially more effective because
ing signals, our approach still achieves the best results at higher                                 the teacher–student alignment is performed on features that already
ratios (e.g., 93.04 mAP at 80%), demonstrating that the gains are                                   encode meaningful temporal patterns.

Conference’17, July 2017, Washington, DC, USA                                                           Hao Xu, Xinyu Wei, Sam Wells, and Sunil Aryal


                                                                          Table 3: Model complexity comparison. CNN-based and ViT-
                                                                          based methods are grouped separately because their compu-
                                                                          tational characteristics are not directly comparable. FPS is
                                                                          measured under the same inference setting for all models.

                                                                                     Model              Params (M)     GFLOPs      FPS
                                                                                     CNN-based
                                                                                     E2E-200               4.45         42.19      5392
                                                                                     MFS                   4.46         42.92      3053
                                                                                     ASTRM                 8.69         134.47     4177
                                                                                     T-DEED                16.42        43.35      3995
                                                                                     ViT-based
                                                                                     ViT-Tiny              5.97         182.63     4497
                                                                                     ViT-Tiny + TGS        7.37         273.41     2184
Figure 5: Attention map comparison between our TFD (top)                             ViT-Small             23.45        644.30     1649
and vanilla DINO (bottom) across Tennis, Figure Skating, and                         ViT-Small + TGS       28.89       1000.15     867
Diving. Our model attends to event-relevant regions such
as the ball, while DINO diffuses attention across dominant
background structures.                                                    provides a practical balance between temporal coverage, computa-
                                                                          tional cost, and overall performance across datasets. These results
                                                                          suggest that while 𝐿 = 100 serves as a strong and consistent default,
   Figure 5 further supports this observation through attention           clip length remains an important dataset-specific hyperparameter
map comparisons with vanilla DINO across three sports. DINO               in sports video understanding.
often focuses mainly on the player while neglecting small but im-            Model Complexity. Table 3 reports parameter count, GFLOPs,
portant cues such as the ball, or produces diffuse attention over         and FPS. Parameter count is computed as the total number of learn-
the whole frame. In contrast, our method consistently attends to          able parameters. GFLOPs are obtained from the measured MACs
event-relevant regions, including the ball and player contact areas.      using the standard conversion 1 MAC = 2 FLOPs, and FPS is mea-
This more localized and discriminative attention pattern is consis-       sured as the number of processed frames per second during infer-
tent with the quantitative gains in Table 1, especially in low-label      ence on a single clip of 100 frames after warm-up. Since CNN-based
regimes.                                                                  and ViT-based PES models differ substantially in their underlying
   TMA. TMA emphasizes motion-salient regions when construct-             computational characteristics, direct efficiency comparisons across
ing paired temporal views before applying TFD. By encouraging             these architectural families are not entirely fair. We therefore fo-
feature alignment to focus on dynamically changing regions rather         cus on the incremental overhead introduced by TGS relative to
than static background content, the model learns more discrimi-           the vanilla ViT-S backbone. Compared with ViT-S, TGS increases
native and event-relevant representations. As shown in Table 2,           the parameter count by 5.44M (from 23.45M to 28.89M), the com-
this leads to a clear improvement (+4.87 mAP) on Tennis, reaching         putational cost by 355.85 GFLOPs (from 644.30 to 1000.15), and
80.19 mAP. The gain is more pronounced on Tennis likely because           reduces inference speed from 1649 FPS to 867 FPS. Although this
the camera is usually static, making motion regions easier to sepa-       introduces a non-trivial overhead, it consistently improves spot-
rate from the background. In contrast, the improvement on FS is           ting performance. Under fully supervised training, TGS improves
more limited, as camera motion often co-occurs with athlete mo-           mAP by +16.83 on Tennis and +12.76 on FSPerf over ViT-S, with
tion, making motion cues less distinctive. These results confirm the      larger gains observed when combined with TFD and temporal aug-
importance of motion-aware temporal pairing for effective feature         mentation. These results indicate that TGS provides a favorable
distillation in PES.                                                      accuracy–complexity trade-off within the ViT-based PES setting.
   Clip Length. We further study the effect of clip length on per-
formance. As shown in Table 2, the optimal temporal context is            6   Conclusion
dataset-dependent. On Tennis, performance degrades consistently           In this paper, we propose a semi-supervised framework for PES
as clip length deviates from the default 𝐿 = 100, with drops of up        that improves both temporal modeling and unlabeled data utiliza-
to −6.69 mAP at 𝐿 = 50, suggesting that Tennis events are best cap-       tion. We introduce TGS to inject temporal motion cues into ViT
tured within a moderate and precise temporal window. In contrast,         backbones, TFD to align temporally meaningful features across aug-
on FSPerf, all alternative clip lengths outperform the default setting,   mented views, and TMA to emphasize motion-salient regions dur-
with both shorter clips (𝐿 = 75, +6.68) and longer clips (𝐿 = 125,        ing semi-supervised training. Experiments on multiple fine-grained
+8.68; 𝐿 = 200, +8.49) yielding consistent gains. This indicates that     sports datasets show consistent improvements across annotation ra-
FSPerf benefits from a different temporal context, where shorter          tios, with especially strong gains in low-label settings. These results
clips may reduce irrelevant motion while longer clips better cap-         highlight the importance of task-aware temporal representation
ture the preparation and follow-through phases of figure skating          learning for fine-grained sports video understanding. More detailed
elements. Nevertheless, we adopt 𝐿 = 100 as the default setting           discussions on limitations and future directions are provided in the
because it is a standard choice in prior PES methods [5, 16] and          supplementary material.

Temporal Feature Distillation for Label-Efficient Precise Event Spotting in Sports Videos                                        Conference’17, July 2017, Washington, DC, USA


References                                                                                       to Enhance Action Prediction. In Proceedings of the IEEE/CVF International Con-
 [1] Mengqi Cao, Min Yang, Guozhen Zhang, Xiaotian Li, Yilu Wu, Gangshan Wu,                     ference on Computer Vision (ICCV) Workshops. 3281–3291.
     and Limin Wang. 2022. SpotFormer: A transformer-based framework for precise            [25] Zhan Tong, Yibing Song, Jue Wang, and Limin Wang. 2022. Videomae: Masked
     soccer action spotting. In 2022 IEEE 24th International Workshop on Multimedia              autoencoders are data-efficient learners for self-supervised video pre-training.
     Signal Processing (MMSP). IEEE, 1–6.                                                        Advances in neural information processing systems 35 (2022), 10078–10093.
 [2] Mathilde Caron, Hugo Touvron, Ishan Misra, Hervé Jégou, Julien Mairal, Piotr           [26] Kim Hoang Tran, Phuc Vuong Do, Ngoc Quoc Ly, and Ngan Le. 2024. Unifying
     Bojanowski, and Armand Joulin. 2021. Emerging properties in self-supervised                 global and local scene entities modelling for precise action spotting. In 2024
     vision transformers. In Proceedings of the IEEE/CVF international conference on             International Joint Conference on Neural Networks (IJCNN). IEEE, 1–8.
     computer vision. 9650–9660.                                                            [27] Jesper E Van Engelen and Holger H Hoos. 2020. A survey on semi-supervised
 [3] Yanbei Chen, Massimiliano Mancini, Xiatian Zhu, and Zeynep Akata. 2022. Semi-               learning. Machine learning 109, 2 (2020), 373–440.
     supervised and unsupervised deep visual learning: A survey. IEEE transactions          [28] Renaud Vandeghen, Anthony Cioppa, and Marc Van Droogenbroeck. 2022. Semi-
     on pattern analysis and machine intelligence 46, 3 (2022), 1327–1347.                       supervised training to improve player and ball detection in soccer. In Proceedings
 [4] Alexey Dosovitskiy, Lucas Beyer, Alexander Kolesnikov, Dirk Weissenborn, Xi-                of the IEEE/cvf conference on computer vision and pattern recognition. 3481–3490.
     aohua Zhai, Thomas Unterthiner, Mostafa Dehghani, Matthias Minderer, Georg             [29] Xiang Wang, Shiwei Zhang, Zhiwu Qing, Yuanjie Shao, Changxin Gao, and
     Heigold, Sylvain Gelly, et al. 2020. An image is worth 16x16 words: Transformers            Nong Sang. 2021. Self-supervised learning for semi-supervised temporal action
     for image recognition at scale. arXiv preprint arXiv:2010.11929 (2020).                     proposal. In Proceedings of the IEEE/CVF Conference on Computer Vision and
 [5] James Hong, Matthew Fisher, Michaël Gharbi, and Kayvon Fatahalian. 2021.                    Pattern Recognition. 1905–1914.
     Video pose distillation for few-shot, fine-grained sports action recognition. In       [30] Artur Xarles, Sergio Escalera, Thomas B Moeslund, and Albert Clapés. 2023.
     Proceedings of the IEEE/CVF International Conference on Computer Vision. 9254–              Astra: An action spotting transformer for soccer videos. In Proceedings of the 6th
     9263.                                                                                       International Workshop on Multimedia Content Analysis in Sports. 93–102.
 [6] James Hong, Haotian Zhang, Michaël Gharbi, Matthew Fisher, and Kayvon Fa-              [31] Artur Xarles, Sergio Escalera, Thomas B Moeslund, and Albert Clapés. 2024.
     tahalian. 2022. Spotting temporally precise, fine-grained events in video. In               T-deed: Temporal-discriminability enhancer encoder-decoder for precise event
     European Conference on Computer Vision. Springer, 33–51.                                    spotting in sports videos. In Proceedings of the IEEE/CVF Conference on Computer
 [7] Longlong Jing, Toufiq Parag, Zhe Wu, Yingli Tian, and Hongcheng Wang. 2021.                 Vision and Pattern Recognition. 3410–3419.
     Videossl: Semi-supervised learning for video classification. In Proceedings of the     [32] Kun Xia, Le Wang, Sanping Zhou, Gang Hua, and Wei Tang. 2023. Learning
     IEEE/CVF winter conference on applications of computer vision. 1110–1119.                   from noisy pseudo labels for semi-supervised temporal action localization. In
 [8] Akash Kumar and Yogesh Singh Rawat. 2022. End-to-end semi-supervised learn-                 Proceedings of the IEEE/CVF International Conference on Computer Vision. 10160–
     ing for video action detection. In Proceedings of the IEEE/CVF conference on                10169.
     computer vision and pattern recognition. 14700–14710.                                  [33] Qizhe Xie, Minh-Thang Luong, Eduard Hovy, and Quoc V Le. 2020. Self-
 [9] Donghyeon Kwon, Inho Kim, and Suha Kwak. 2025. Boosting Semi-Supervised                     training with noisy student improves imagenet classification. In Proceedings of
     Video Action Detection with Temporal Context. In 2025 IEEE/CVF Winter Confer-               the IEEE/CVF conference on computer vision and pattern recognition. 10687–10698.
     ence on Applications of Computer Vision (WACV). IEEE, 847–858.                         [34] Zhen Xing, Qi Dai, Han Hu, Jingjing Chen, Zuxuan Wu, and Yu-Gang Jiang.
[10] Ji Lin, Chuang Gan, and Song Han. 2019. Tsm: Temporal shift module for efficient            2023. Svformer: Semi-supervised video transformer for action recognition. In
     video understanding. In Proceedings of the IEEE/CVF international conference on             Proceedings of the IEEE/CVF conference on computer vision and pattern recognition.
     computer vision. 7083–7093.                                                                 18816–18826.
[11] Zhaoyu Liu, Kan Jiang, Murong Ma, Zhe Hou, Yun Lin, and Jin Song Dong. 2025.           [35] Bo Xiong, Haoqi Fan, Kristen Grauman, and Christoph Feichtenhofer. 2021. Mul-
     Few-Shot Precise Event Spotting via Unified Multi-Entity Graph and Distillation.            tiview pseudo-labeling for semi-supervised learning from video. In Proceedings
     arXiv preprint arXiv:2511.14186 (2025).                                                     of the IEEE/CVF international conference on computer vision. 7209–7219.
[12] Ilya Loshchilov and Frank Hutter. 2017. Decoupled weight decay regularization.         [36] Hao Xu, Arbind Agrahari Baniya, Sam Well, Mohamed Reda Bouadjenek, Richard
     arXiv preprint arXiv:1711.05101 (2017).                                                     Dazeley, and Sunil Aryal. 2025. Deep Learning for Sports Video Event Detection:
[13] Sauradip Nag, Xiatian Zhu, Yi-Zhe Song, and Tao Xiang. 2022. Semi-supervised                Tasks, Datasets, Methods, and Challenges. arXiv:2505.03991 [cs.CV] https:
     temporal action detection with proposal-free masking. In European Conference                //arxiv.org/abs/2505.03991
     on Computer Vision. Springer, 663–680.                                                 [37] Hao Xu, Xinyu Wei, Sam Wells, and Sunil Aryal. 2025. Multi-Focus Temporal
[14] Maxime Oquab, Timothée Darcet, Théo Moutakanni, Huy Vo, Marc Szafraniec,                    Shifting for Precise Event Spotting in Sports Videos. arXiv:2507.07381 [cs.CV]
     Vasil Khalidov, Pierre Fernandez, Daniel Haziza, Francisco Massa, Alaaeldin El-             https://arxiv.org/abs/2507.07381
     Nouby, et al. 2023. Dinov2: Learning robust visual features without supervision.       [38] Jinglin Xu, Yongming Rao, Xumin Yu, Guangyi Chen, Jie Zhou, and Jiwen Lu.
     arXiv preprint arXiv:2304.07193 (2023).                                                     2022. Finediving: A fine-grained dataset for procedure-aware action quality
[15] Ilija Radosavovic, Raj Prateek Kosaraju, Ross Girshick, Kaiming He, and Piotr               assessment. In Proceedings of the IEEE/CVF conference on computer vision and
     Dollár. 2020. Designing network design spaces. In Proceedings of the IEEE/CVF               pattern recognition. 2949–2958.
     conference on computer vision and pattern recognition. 10428–10436.                    [39] Feixiang Zhou, Bryan Williams, and Hossein Rahmani. 2024. Towards adap-
[16] Sanchayan Santra, Vishal Chudasama, Pankaj Wasnik, and Vineeth N Balasub-                   tive pseudo-label learning for semi-supervised temporal action localization. In
     ramanian. 2025. Precise Event Spotting in Sports Videos: Solving Long-Range                 European Conference on Computer Vision. Springer, 320–338.
     Dependency and Class Imbalance. In Proceedings of the Computer Vision and              [40] He Zhu, Junwei Liang, Chengzhi Lin, Jun Zhang, and Jianming Hu. 2022. A
     Pattern Recognition Conference. 3163–3172.                                                  transformer-based system for action spotting in soccer videos. In Proceedings
[17] Madeline C Schiappa, Yogesh S Rawat, and Mubarak Shah. 2023. Self-supervised                of the 5th international acm workshop on multimedia content analysis in sports.
     learning for videos: A survey. Comput. Surveys 55, 13s (2023), 1–37.                        103–109.
[18] Oriane Siméoni, Huy V Vo, Maximilian Seitzer, Federico Baldassarre, Maxime
     Oquab, Cijo Jose, Vasil Khalidov, Marc Szafraniec, Seungeun Yi, Michaël Rama-
     monjisoa, et al. 2025. Dinov3. arXiv preprint arXiv:2508.10104 (2025).
[19] Ayush Singh, Aayush J Rana, Akash Kumar, Shruti Vyas, and Yogesh Singh Rawat.
     2024. Semi-supervised active learning for video action detection. In Proceedings
     of the AAAI Conference on Artificial Intelligence, Vol. 38. 4891–4899.
[20] Kihyuk Sohn, David Berthelot, Nicholas Carlini, Zizhao Zhang, Han Zhang,
     Colin A Raffel, Ekin Dogus Cubuk, Alexey Kurakin, and Chun-Liang Li. 2020.
     Fixmatch: Simplifying semi-supervised learning with consistency and confidence.
     Advances in neural information processing systems 33 (2020), 596–608.
[21] Swathikiran Sudhakaran, Sergio Escalera, and Oswald Lanz. 2020. Gate-shift
     networks for video action recognition. In Proceedings of the IEEE/CVF conference
     on computer vision and pattern recognition. 1102–1111.
[22] Swathikiran Sudhakaran, Sergio Escalera, and Oswald Lanz. 2023. Gate-shift-fuse
     for video action recognition. IEEE Transactions on Pattern Analysis and Machine
     Intelligence 45, 9 (2023), 10913–10928.
[23] Antti Tarvainen and Harri Valpola. 2017. Mean teachers are better role models:
     Weight-averaged consistency targets improve semi-supervised deep learning
     results. Advances in neural information processing systems 30 (2017).
[24] Izzeddin Teeti, Rongali Sai Bhargav, Vivek Singh, Andrew Bradley, Biplab Baner-
     jee, and Fabio Cuzzolin. 2023. Temporal DINO: A Self-Supervised Video Strategy

