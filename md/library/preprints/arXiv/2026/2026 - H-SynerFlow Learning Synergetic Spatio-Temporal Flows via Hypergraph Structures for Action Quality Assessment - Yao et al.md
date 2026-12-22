<!-- source: library/preprints/arXiv/2026/2026 - H-SynerFlow Learning Synergetic Spatio-Temporal Flows via Hypergraph Structures for Action Quality Assessment - Yao et al.pdf -->
<!-- item: https://arxiv.org/abs/2612.18182 -->
<!-- authors: Shaowu Yao, Qing Lei, Hongbo Zhang, Jixiang Du, Jin Gou, Shangce Gao -->
<!-- machine conversion from the stored PDF via pdftotext, 2026-12-22; equations, tables and figures are NOT preserved - consult the PDF for those -->

# H-SynerFlow: Learning Synergetic Spatio-Temporal Flows via Hypergraph Structures for Action Quality Assessment

                                         IEEE TRANSACTIONS ON CIRCUITS AND SYSTEMS FOR VIDEO TECHNOLOGY, VOL. XX, NO. XX, XX XXXX                                                                        1




                                                    H-SynerFlow: Learning Synergetic Spatio-Temporal Flows
                                                     via Hypergraph Structures for Action Quality Assessment
                                                  Shaowu Yao , Qing Lei , Member, IEEE, Hongbo Zhang , Senior Member, IEEE, Jixiang Du ,
                                                           Jin Gou , Senior Member, IEEE, and Shangce Gao , Senior Member, IEEE



                                            Abstract—Long-term action quality assessment (AQA) evalu-
                                         ates the performance of long-term actions that occur in a video.
                                         Existing methods typically rely on global temporal modeling or
                                         decoupled spatio-temporal processing. However, global modeling
                                         approaches often suffer from over-smoothing of fine-grained                                   (a) Synergetic Hypergraph              (b) Decoupled ST-GCN
arXiv:2612.18182v1 [cs.CV] 11 Dec 2026




                                         quality-critical cues, while decoupled methods disrupt the in-
                                         trinsic spatio-temporal consistency that is essential for capturing
                                         coordination dynamics. This work argues that local fine-grained
                                         spatio-temporal consistency representation is more effective than
                                         global temporal modeling for action quality assessment, since
                                         decisive quality cues often manifest in subtle, transient coor-                               (c) 2D Position Embedding            (d) 1D Position Embedding
                                         dination patterns rather than holistic semantics. To this end,
                                         we propose H-SynerFlow, a unified spatio-temporal hypergraph                        Fig. 1. Comparison of spatio-temporal modeling mechanisms. (a) Synergetic
                                         framework that explicitly models high-order dependencies across                     Hypergraph: models dependencies across frames and joints jointly within
                                         frames and joints within a local observation window. Specifically,                  local windows. (b) Decoupled ST-GCN: separates spatial (intra-frame) and
                                                                                                                             temporal (inter-frame) operations, weakening spatio-temporal coupling. (c)
                                         the Synergetic Hypergraph Stream (SHS) constructs multi-                            Transformer with 2D positional encoding: captures frame-joint interactions
                                         granularity hyperedges—fine-grained for capturing local rhyth-                      in a global manner. (d) Transformer with 1D temporal encoding: applies
                                         mic variations, and coarse-grained for stable execution patterns—                   temporal encoding only and ignores explicit spatial structure. These global
                                         to enforce joint-time consistency via semantics-driven rules. Then,                 methods typically do not explicitly enforce local spatio-temporal constraints.
                                         a Semantic-Aligned Multi-Kernel Hypergraph Operator (SA-
                                         MKHO) mitigates the semantic gap between recognition-based
                                         features and the quality assessment target, while the Quality
                                         Perceptive Module (QPM) projects these aligned features onto                        assessment increases, classification task may not full capturing
                                         a set of learnable scoring elements that indicate key quality                       and interpreting the nuances of human movements to accom-
                                         factors. Extensive experiments on RG and Fis-V validate H-
                                         SynerFlow, and experiments on FS1000 further demonstrate
                                                                                                                             modate these application fields [1], [6]. Consequently, accu-
                                         the effectiveness of SHS. In particular, H-SynerFlow achieves a                     rate quantification of action quality through spatio-temporal
                                         Spearman’s correlation of 0.870 on RG, representing a 7.4%                          structure and semantic understanding has emerged as a central
                                         improvement over the previous best result of 0.810. Code is                         challenge in intelligent video analysis.
                                         available at https://github.com/zzhenyao/H-SynerFlow.
                                                                                                                                Existing AQA research can be broadly categorized into three
                                           Index Terms—Action quality assessment, long-term video un-                        paradigms: appearance dynamics modeling using RGB videos,
                                         derstanding, spatio-temporal hypergraph, sports performance                         structured representation via skeleton sequences [4], [7], [8],
                                         analysis.
                                                                                                                             and hybrid multi-modal fusion [3], [9], [10]. Among them,
                                                                                                                             skeleton-based AQA is appealing due to its compact structure
                                                                  I. I NTRODUCTION                                           and robustness to appearance variations, yet it still struggles
                                                                                                                             to capture fine-grained quality cues in long sequences. A
                                               CTION Quality Assessment (AQA) aims to predict
                                         A     the execution quality of human actions from video or
                                         skeletal sequences. Unlike action classification, which iden-
                                                                                                                             counterintuitive observation, termed Performance Inversion, is
                                                                                                                             that skeletal methods often outperform RGB-based methods in
                                                                                                                             action recognition yet tend to lag behind strong RGB baselines
                                         tifies categories, AQA demands fine-grained evaluation of
                                                                                                                             in long-sequence AQA. On the Fis-V dataset [11], SSTDT [4]
                                         performance—spanning fluidity, limb coordination, and struc-
                                                                                                                             achieves a Spearman’s rank correlation coefficient (SRCC) of
                                         tural stability [1]–[5]. As the demand for automated assess-
                                                                                                                             0.698, lagging behind the RGB method of PHI [6]. Through
                                         ment in sports analytics, rehabilitation monitoring, and skill
                                                                                                                             further analysis, we attribute this phenomenon to a funda-
                                            Corresponding author: Qing Lei.                                                  mental limitation of existing skeleton-based AQA methods:
                                            Shaowu Yao, Qing Lei and Jin Gou are with the College of Computer                they lack explicit modeling of fine-grained spatio-temporal
                                         Science and Technology, Huaqiao University, Xiamen 361021, China (e-mail:           consistency. In particular, global temporal aggregation may
                                         yaozhen625@gmail.com; leiqing@hqu.edu.cn; goujin@hqu.edu.cn).
                                            Hongbo Zhang and Jixiang Du are with the Fujian Key Laboratory of Big            smooth out transient but score-critical coordination details,
                                         Data Intelligence and Security, Huaqiao University, Xiamen 361021, China            while decoupled spatio-temporal graph convolution pipelines
                                         (e-mail: zhanghongbo@hqu.edu.cn; jxdu@hqu.edu.cn).                                  (e.g. ST-GCN [12]) break cross-frame, cross-joint coupling,
                                            Shangce Gao is with the Faculty of Engineering, University of Toyama,
                                         Toyama-shi 930-8555, Japan (e-mail: gaosc@eng.u-toyama.ac.jp).                      making it difficult to capture higher-order dependencies among
                                            Digital Object Identifier: 10.1109/TCSVT.2026.3749931                            joint trajectories over time.
                                                                      Copyright © 2026 IEEE. Personal use of this material is permitted. However, permission to use this material
                                                                      for any other purposes must be obtained from the IEEE by sending an email to pubs-permissions@ieee.org.
IEEE TRANSACTIONS ON CIRCUITS AND SYSTEMS FOR VIDEO TECHNOLOGY, VOL. XX, NO. XX, XX XXXX                                               2



   In long-sequence AQA, existing methods typically follow            temporal unity. Firstly, the Synergetic Hypergraph Stream
a segment-as-frame paradigm, yet this approach faces fun-             (SHS) constructs multi-granular hypergraphs via semantics-
damental limitations in both global and decoupled designs.            driven rules to explicitly model local joint-time consistency.
Firstly, global temporal modeling faces an inherent dilemma           By stacking hypergraph blocks with temporal downsampling,
between receptive field expansion and detail preservation.            SHS progressively expands the receptive field while encoding
While the evolution from LSTMs [11] to Transformer-based              structural priors, thereby resolving the conflict between long-
models [13] or Mamba structures [14] successfully captures            range dependency and local fine-grained details. Secondly,
long-range dependencies, and recent multi-modal approaches            the Semantic-Aligned Multi-Kernel Hypergraph Operator (SA-
align semantic contexts [15], the resulting aggregation often         MKHO) employs learnable multi-kernel weights to perform
compresses the sequence into abstract representations. This           differentiated aggregation within hyperedges. This mechanism
process inevitably leads to the “over-smoothing” of fine-             effectively aligns recognition-oriented features with quality-
grained dynamics. However, in quality assessment, decisive            specific semantics while preserving structural stability. Finally,
cues are often embedded in subtle deviations, such as transient       mimicking the decision logic of human judges, the Quality
joint jitter or rhythmic misalignment. Such cues are easily           Perceptive Module (QPM) maps structured joint features from
obliterated when global models sacrifice low-level features for       low-level streams onto learnable quality scoring elements.
high-level context.                                                   Through learnable scoring targets and attention-based pooling,
   Secondly, decoupled spatio-temporal modeling disrupts in-          QPM abstracts scoring semantics from both global coordina-
trinsic joint-time constraints, thereby severing the interaction      tion and local technical details, enabling precise inference of
paths required for physical coordination. Mainstream skele-           the final quality score.
ton representation networks, such as ST-GCNs, as shown in                Extensive experiments on RG [21] and Fis-V [11] demon-
Fig. 1(b), adopt a “space-time split” strategy [16], [17] that        strate the effectiveness of H-SynerFlow. Meanwhile, experi-
intra-frame topology is processed by graph convolution, while         ments on FS1000 [22] further show that SHS can effectively
inter-frame dynamics are handled by 1D temporal convolution.          model local spatio-temporal consistency across different AQA
Although computationally efficient, this isolation cuts off           methods and modality settings. The main contributions are
high-order interaction paths across distinct frames and joints,       summarized as follows:
making it difficult to model coordination chains (e.g., how an
                                                                        • Unified Spatio-Temporal Hypergraph Framework. H-
arm swing at take-off explicitly determines knee cushioning at
                                                                          SynerFlow overcomes the limitations of decoupled mod-
landing). In contrast, alternative Transformer schemes either
                                                                          eling by integrating local fine-grained consistency with
flatten the spatial structure as shown in Fig. 1(d) or apply
                                                                          long-range receptive fields via a hierarchical hypergraph
global attention that neglects local constraints as shown in
                                                                          stream.
Fig. 1(c). Crucially, action quality, unlike action recognition
                                                                        • Bridging the Semantic Gap. A Semantic-Aligned Multi-
which relies on global semantics, is determined by its local-
                                                                          Kernel Hypergraph Operator enables role-sensitive aggre-
window sensitivity to specific critical phases (e.g., the entry
                                                                          gation, effectively aligning generic recognition represen-
phase in diving or landing in figure skating). Within these win-
                                                                          tations with quality-specific semantics.
dows, spatio-temporal consistency is important, as reflected
                                                                        • Quality Perceptive Representation. The proposed Qual-
in limb compactness and precise synchronization. Current
                                                                          ity Perceptive Module leverages learnable prototypes
designs, by decoupling space and time or over-globalizing fea-
                                                                          to abstract scoring semantics from structured features,
tures, fail to explicitly enforce these decisive local constraints.
                                                                          jointly capturing global coordination and local technical
   To overcome these limitations, we propose H-SynerFlow,
                                                                          cues.
a unified spatio-temporal hypergraph framework designed to
                                                                        • Superior Performance and Robustness. Extensive ex-
capture high-order dependencies across frames and joints, as
                                                                          periments demonstrate the performance advantages of H-
illustrated in Fig. 1(a). While hypergraphs have been explored
                                                                          SynerFlow and its robustness to occlusion, and further
in action recognition [18], existing methods remain confined
                                                                          validate the effectiveness of skeleton spatio-temporal con-
to the spatial domain. For instance, Zhou et al. [19] and
                                                                          sistency modeling in broader AQA settings.
Zhu et al. [20] utilize hypergraphs primarily to model non-
physical spatial connections within frames, yet they overlook            The remainder of this paper is organized as follows. Section
explicit joint-time dynamics. Such approaches still fall short        II reviews related work on action quality assessment and
of unifying space and time, failing to capture the fine-grained       hypergraph methods. Section III presents the H-SynerFlow
local variations (e.g., transient coordination) that are critical     framework. Section IV describes experiments and analysis.
for AQA. Unlike decoupled graphs or globally-attentive token          Section V concludes the paper.
mixers, our approach constructs spatio-temporal hyperedges
that explicitly connect multiple joints across adjacent frames
within local windows. This design provides a structured mech-                             II. RELATED WORK
anism to enforce joint-time consistency, enabling the model
to capture the high-order coordination cues critical for precise         This section reviews the mainstream modeling paradigms
quality assessment.                                                   in the AQA task, focusing on the evolution of temporal and
   To achieve this unified modeling, H-SynerFlow is built             skeletal modeling, and discussing the current application status
upon three core components that systematically restore spatio-        of hypergraph learning.
IEEE TRANSACTIONS ON CIRCUITS AND SYSTEMS FOR VIDEO TECHNOLOGY, VOL. XX, NO. XX, XX XXXX                                                                                                                3




                                                  Semantic-Driven Fine-Grained and Coarse-Grained Hyperedge Construction                                         SA-MKHO
                                                      Fine-Grained                                                                                                       0 1    1
                                                                                                                                                                         1 0    1
                                                                                                                                                                         1 1    1
                                                                                                                     1
                                                                                                                  t-                                                     1 1    0




                                                                                                                                     t
                                                                                                                                                                                    Kernel
                                                                                                                                                                                    Dynamic
    Ofﬂine Pose Estimator                                                                                                                                                           Sampling

                     Temporal Slicing

             Backbone                                       t-1                t           t+1
                                                                                                                               t+1
                                                              Time-Windowed Hyperedge Construction
                                                                                                                                                                        Feature
Synergetic Hypergraph Stream                                                                                                                                            Transformation
                                                      Coarse-Grained
(SHS)                                     xL                                                                             t-1

       Multi-Perceptive




                                                                                                                                     t
       Hypergraph Block
                                                                                                                                                        Hyperedge




                                                                                                            t-2
       (MPHB)                                                                                                                                           Feature
                                                                                                                                                        Aggregation




                                                                                                                                         t+
                                                                                                                                         1
       Temporal Pooling
                                                        t-2          t-1           t     t+1      t+2                                                     Vertex
                                                                                                                         t+2                              Feature Aggregation
                                                                  Time-Windowed Hyperedge Construction


 Quality Perceptive Module (QPM)                                                                                                                 Basis Weights
                                                                                                                                                                                       Prediction

    Initial Basis




      Similarity Matrix     Stage 1: Semantic Landing                 Stage 2: Intra-basis Structuring   Stage 3: Guided Semantic Resampling                                                   Target


        Joint Feature                   Hyperedge Feature                  Quality Basis Features           Weighted Sum                      Feat. Proj. Kernel               Frozen Weights


Fig. 2. Overview of H-SynerFlow. The Synergetic Hypergraph Stream (SHS) captures local spatio-temporal consistency through fine-grained and coarse-
grained hyperedge construction with Semantic-Aligned Multi-Kernel Hypergraph operator (SA-MKHO). The Quality Perceptive Module (QPM) projects the
refined features onto quality-aware semantic bases for score prediction.



A. Spatio-Temporal Modeling in AQA                                                                   sequence AQA pipelines.
                                                                                                        Regarding skeletal modeling, Graph Convolutional Net-
   The central research problem in AQA is how to extract                                             works (GCNs) [43]–[45] serve as the primary tool for struc-
features from long videos that accurately reflect action qual-                                       tured representation. Since the introduction of ST-GCN into
ity [23]–[29]. In terms of temporal modeling, the technical                                          AQA [16], research has focused on feature decoupling and
route has evolved from Recurrent Neural Networks (RNNs)                                              enhancement. For example, some works refined action rep-
to the Transformer architecture. Early works widely adopted                                          resentation by decoupling bone and joint graphs [46], in-
LSTM [30] and its variants [11] to handle variable-length                                            troducing orientation features [17], or utilizing contrastive
video sequences. Beyond recurrent modeling, early attempts                                           learning [47]. To address the challenges of long sequences,
also explored context-aware or hierarchical aggregation to                                           hierarchical designs [3], [48] have been employed to mitigate
balance segment-level semantics and local details in long                                            the decay of temporal information, and recent decoupled
sequences [21], [31]–[33]. With the rise of the self-attention                                       spatio-temporal transformer designs further enhance long-
mechanism, the Transformer [13], [34] and Mamba [14], [35]                                           range modeling efficiency [4]. However, as discussed in the
have become dominant due to their powerful long-range de-                                            Introduction, most of these methods are limited to decoupled
pendency capture capabilities. In particular, efficiency-oriented                                    spatio-temporal processing, making it difficult to capture high-
long-sequence designs (e.g., memory-style recurrence or state-                                       order joint synergy.
space modeling) further improve scalability for long-form
sports routines [14], [22]. Furthermore, to compensate for the
limitations of pure visual information, multi-modal methods                                          B. Hypergraph Learning
have emerged [36], enhancing feature semantic alignment                                                 Hypergraphs are a powerful tool for modeling high-order
by integrating audio beats [10], textual descriptions [15], or                                       complex dependencies, owing to their property of using a
expert knowledge [6], [37]. From the perspective of temporal                                         hyperedge to connect an arbitrary number of nodes. Funda-
granularity, existing methods largely rely on global aggrega-                                        mentally, the Hypergraph Neural Network (HGNN) proposed
tion for long-range context [38], [39], while recent studies                                         by Feng et al. [18] and its subsequent variants [49] established
increasingly emphasize local-window or stage-aware modeling                                          the basis for hypergraph convolution. In action analysis, hyper-
(e.g., key phases and sparse informative segments) to pre-                                           graphs have been successfully applied to capture limb group
serve quality-critical details [40]–[42]. Nevertheless, explicit                                     interactions [50] or semantic part associations [51]. However,
modeling of local spatio-temporal consistency within spatio-                                         existing applications are mostly confined to action recognition
temporal neighborhoods remains insufficient in most long-                                            tasks [19], [20] and primarily focus on the static construction
IEEE TRANSACTIONS ON CIRCUITS AND SYSTEMS FOR VIDEO TECHNOLOGY, VOL. XX, NO. XX, XX XXXX                                                                4



of hyperedges in the spatial dimension. In AQA, constructing a                    14           15                Group     Joints and Indices
spatio-temporal hypergraph that jointly spans the temporal and               16
                                                                                           0        17                   [0] Nose, [14] Right Eye,
spatial dimensions to explicitly constrain dynamic consistency                                                    g1
                                                                                                                         [15] Left Eye
during action execution remains underexplored. This is the               2
                                                                                                         5
                                                                                                                         [5] L Shoulder, [6] L Elbow,
main point of departure for the H-SynerFlow framework                                  1                          g2
                                                                                                                         [7] L Wrist
proposed in this paper.
                                                                     3            8                          6           [11] L Hip, [12] L Knee,
                                                                                               11                 g3
                                                                                                                         [13] L Ankle
          III. METHODOLOGY: H-S YNER F LOW
                                                                     4                                                   [1] Neck, [16] R Ear,
                                                                                                         7        g4
   We propose H-SynerFlow (H-SynF), a unified framework                                                                  [17] L Ear
designed to capture local fine-grained spatio-temporal consis-                                 12                        [2] R Shoulder, [3] R Elbow,
                                                                             9                                    g5
tency for Action Quality Assessment (AQA). As illustrated                                                                [4] R Wrist
in Fig. 2, the framework transforms generic skeletal features                                                            [8] R Hip, [9] R Knee,
                                                                                                                  g6
into quality-aware representations through hypergraph-based              10                     13                       [10] R Ankle
spatio-temporal modeling and perceptive quality space projec-
tion.                                                                Fig. 3. Body joint grouping strategy. Joints are partitioned into six functional
                                                                     groups (g1-g6) based on kinematic roles.

A. Overview
   Given an input video, we first extract joint features X ∈             Our design employs multi-granularity hyperedges to enforce
RT ×J×C using a backbone, where T , J, and C denote the              constraints at different scales. We define short-term hyperedges
number of temporal segments (treated as frames), joints, and         within a narrow temporal window (e.g., 3 frames) with sparse
feature channels, respectively. Unlike recognition tasks that        connections to detect local fine-grained perturbations and sub-
focus on class separability, AQA requires modeling subtle            tle rhythmic changes. Complementarily, long-term hyperedges
execution variations. To achieve this, X is fed into the Syner-      span a wider range (e.g., 5 frames) with denser connections
getic Hypergraph Stream (SHS). By modeling the sequence as           to model stable execution patterns and global trends. This
a spatio-temporal hypergraph, SHS explicitly captures high-          dual-scale mechanism ensures the model captures transient
order dependencies across frames and joints, rectifying the          variations while maintaining awareness of the overall action
features from a classification-biased space to a structure-          progression.
sensitive space Xs . Subsequently, to bridge the gap between             1) Semantic Joint Grouping and Hyperedge Semantics: To
low-level kinematics and high-level assessment criteria, the         capture biomechanical synergy beyond static skeletal topol-
Quality Perceptive Module (QPM) projects Xs onto a set of            ogy, we propose a Semantic Joint Grouping mechanism. We
learnable semantic bases. This process abstracts critical quality    partition the 18 COCO keypoints into six functional regions
factors (e.g., stability, rhythm) into a compact descriptor Xq .     (Fig. 3): left/right upper limbs, left/right lower limbs, head,
Finally, a regression head predicts the quality score ŷ. The        and neck. This enables the model to reason about functional
network is trained end-to-end with a regression loss:                collaboration (e.g., stability, coordination), which is crucial for
                                        2                            AQA but often missed by geometry-based graph constructions.
                       Lreg = ∥ŷ − y∥2                       (1)        Based on this partition, for each node vt,j at timestep t
where y is the ground-truth score. We also use a quality             belonging to a functional group gk , where k ∈ {1, . . . , 6}, we
aggregation loss LQPM = Lsim + Ldiv , where Lsim is defined          define three semantic relation groups. Unlike distance-based
in Eq. (12) and Ldiv is defined in Eq. (13), to ensure diversity     neighborhoods, our relations are driven by human functional
of the learned semantic bases. The total training loss is defined    priors:
as:                                                                      • Temporal Self Group: Enforces local posture consistency
                   Ltotal = Lreg + λLQPM                       (2)          by connecting nodes within the same functional region.
                                                                            The set of all nodes in this group is denoted as Gself
                                                                                                                              t,∗ = gk .
where the scaling factor λ = min(1, αLreg /(LQPM + ε)) is                • Symmetric Group: Models bilateral coordination for bal-
dynamically computed (gradient detached) with α = 0.1 and                   ance assessment by connecting to the symmetrically
a small constant ε for numerical stability.                                 opposed functional region. This group is defined as
                                                                            Gsym
                                                                              t,∗ = g((k+2) mod 6)+1 .
B. Semantic-Driven Hyperedge Construction                                • Cross-Group Generalization: Establishes information
   Action quality relies on high-order semantics, such as                   propagation paths between adjacent body parts. This
rhythm and coordination, which emerge from complex inter-                   relation is defined as Ggen
                                                                                                      t,∗ = g(k mod 6)+1 .
actions across both space and time. Existing approaches often            Here, the subscript ∗ denotes the entire set of nodes within
decouple spatial topology and temporal evolution, severing           the target functional group at timestep t. The subscript j (e.g.,
these critical dependencies and limiting the representation of       Gsym
                                                                        t,j ) denotes a singleton set containing its corresponding
multi-joint synergy. To address this, we construct a hypergraph      node. We first identify the position of joint j in its group gk ,
in a unified spatio-temporal space, explicitly modeling high-        and then select the joint at the same intra-group position in
order correlations to capture both local details and global          the target group to establish a one-to-one correspondence. This
consistency.                                                         multi-relation design ensures that after multiple hypergraph
IEEE TRANSACTIONS ON CIRCUITS AND SYSTEMS FOR VIDEO TECHNOLOGY, VOL. XX, NO. XX, XX XXXX                                               5



convolutions, each node’s receptive field can functionally             maps the spatio-temporal coordinates (t, j) to the node index
span the entire body, allowing the model to build a holistic           p, facilitating unified hypergraph operations.
representation from local consistency to global synergy.                   We define the spatio-temporal hypergraph G = (V, E, W mp )
   2) Semantic-Driven Fine- and Coarse-Grained Hyperedge               over the padded domain. The node set covers the entire
Construction: Based on the semantic grouping, we construct             sequence, while the hyperedge set corresponds to valid center
Fine-grained (G fin ) and Coarse-grained (G coa ) hypergraphs to       nodes in the non-padded region: V = {vt,j | 0 ≤ t <
capture action dynamics across different temporal scales. Un-          T ′ , 0 ≤ j < J}, E = {et,j | pad ≤ t < T ′ − pad, 0 ≤
like previous approaches that limit hyperedges to intra-frame          j < J}. Here, the nodes connected by each hyperedge et,j
spatial connections [19], [20], our design explicitly constructs                                                   fin
                                                                       are determined by the fine-grained Nt,j         or coarse-grained
cross-frame and cross-joint hyperedges. This structure ensures         neighborhoods defined previously.
the strict spatio-temporal consistency required for AQA tasks.             To formalize the topology, we introduce the vertex-
      a) Fine-Grained Hyperedge Construction: The fine-                hyperedge incidence matrix H, where H(v, e) = 1 if v ∈ e
grained hypergraph models continuous dynamic changes                   and 0 otherwise. In implementation, rows of H are indexed by
within a short range. For a center frame t, we employ a                hyperedges q = fedge (t, j) (valid timesteps only) and columns
symmetric 3-frame window (t − 1 to t + 1). We select                   by nodes p (all timesteps). We define the vertex-to-hyperedge
representative nodes from the previous and subsequent frames           mapping matrix as He = H ∈ RNe ×N , which encodes the
across all three semantic relations. Specifically, for a node vt,j ,   inclusion of all nodes (including padded context) into the valid
the fine-grained neighborhood is defined as:                           hyperedges.
                                                                           For the reverse mapping (hyperedge-to-vertex), we consider
                      ⋃︂ (︁             sym        gen )︁
            fin
          Nt,j  =           Gself
                              t+s,j ∪ Gt+s,j ∪ Gt+s,j          (3)
                  s∈{−1,1}
                                                                       only the valid nodes that contribute to the final representation:
                                                                       V valid = {vt,j | pad ≤ t < T ′ − pad, 0 ≤ j < J}, with
and the corresponding hyperedge is efin                      fin
                                          t,j = {vt,j } ∪ Nt,j .       cardinality Nvalid = (T ′ − 2pad) · J. The aggregation matrix
This sparse connection strategy focuses on high-frequency              Hv is constructed by selecting columns of He corresponding to
variations and instantaneous cross-part coordination.                  V valid and transposing: Hv = (Hevalid )⊤ ∈ RNvalid ×Ne . This
      b) Coarse-Grained Hyperedge Construction: The                    ensures that features aggregated from hyperedges are mapped
coarse-grained hypergraph spans a 5-frame window (t − 2 to             back solely to the non-padded, valid spatio-temporal locations.
t + 2) to model stable execution patterns. To balance receptive            Finally, for convolution, we employ shared multi-kernel
field expansion with noise suppression, we adopt a temporal            weights W mp ∈ RK×Cin ×Cout , where K is the kernel size.
distance-aware connection strategy: density decreases as               Each hyperedge et,j connects K spatially and temporally
temporal distance increases.                                           aligned neighbors relative to its center vt,j . By enforcing
   For near neighbors (t±1), we use full-group connections for         symmetric window construction, we ensure that the kernel
the Self and Symmetric relations to ensure structural integrity:       center remains structurally aligned across all hyperedges,
           coa1
                     ⋃︂ (︁              sym      gen )︁                preventing convolution offsets and enabling consistent local
         Nt,j   =          Gself
                              t+s,∗ ∪ Gt+s,∗ ∪ Gt+s,j        (4)
                                                                       high-order feature extraction.
                   s∈{−1,1}
                                                                           2) Semantic Aligned Multi-Kernel Hypergraph Operator
   For distant neighbors (t ± 2), we maintain full-group con-          (SA-MKHO): Pre-trained features from action recognition
nections only for the Self relation, while degrading others            models often suffer from a semantic gap, focusing on class
to single representative nodes to mitigate interference from           separability rather than the quality-specific semantics required
distant frames:                                                        for AQA [6]. To bridge this gap, we propose SA-MKHO,
                                                                       which employs distinct kernels for different semantic roles
                    ⋃︂ (︁             sym       gen )︁
           coa2
        Nt,j    =           Gself
                             t+s,∗ ∪ Gt+s,j ∪ Gt+s,j      (5)
                   s∈{−2,2}
                                                                       within a hyperedge. This role-sensitive aggregation mecha-
                                                                       nism explicitly aligns generic recognition representations with
   Finally, the coarse-grained hyperedge is defined as ecoa
                                                          t,j =        quality-aware features that capture rhythm, coordination, and
            coa1     coa2
{vt,j } ∪ Nt,j   ∪ Nt,j   . This design follows the principle of       execution consistency.
temporal locality by gradually reducing connection density as                 a) Multi-Kernel Perceptive v2e Phase - Sliding Window
temporal distance increases, thereby robustly modeling long-           Aggregation: In standard HGNN frameworks [49], multi-
term dependencies while effectively filtering noise.                   kernel aggregation on global incidence matrices is compu-
                                                                       tationally expensive for long sequences. To address this, we
C. Long-Sequence Hypergraph and Semantic Aligned Multi-                leverage the temporal translation invariance of our hypergraph
Kernel Hypergraph Operator (SA-MKHO)                                   structure and introduce a sliding window scheme that enables
   1) Long-Sequence Hypergraph Construction: Given the in-             efficient multi-kernel computation while remaining compatible
put sequence X ∈ RT ×J×C , we first apply symmetric padding            with existing HGNN operations.
to extend the temporal dimension to T ′ = T + 2pad, where                  For each center timestep t, we define a local temporal
pad = ⌊(w−1)/2⌋ depends on the window size w (e.g., w = 3              window [tstart , tend ] with tstart = t − pad and tend = t + pad.
for fine-grained, w = 5 for coarse-grained). We then flatten               The corresponding subset of node features is extracted as:
the sequence into a 1D node representation Xhg ∈ RN ×C
with N = T ′ · J. A bijection p = fnode (t, j) = t · J + j                 t
                                                                          Xsub = Xhg [tstart · J : (tend + 1) · J, :] ∈ RNsub ×Cin   (6)
IEEE TRANSACTIONS ON CIRCUITS AND SYSTEMS FOR VIDEO TECHNOLOGY, VOL. XX, NO. XX, XX XXXX                                                                                                                             6




                                                                                                                                   Q      LN
                                                                                                                                                             M                      M               Linear Layer




                                                  SA-MKHO SA-MKHO
                                                                                                                                                                     Softmax
                                                                                N




                  Fin-HyC
                                                                                                                                   K      LN
          C                                                                                                                                                                                      M Similarity Matrix
                                                                            N




                                                                                      concat
                                                                                                        N                                                                               K        LN Layer Norm
                  Coa-HyC                                                                                                                 Q
                                                                            N                                                                    Stage 1                       Q   Stage 2
          C                                                                                                                                                                                         Two-layer MLP
                                                                                                                1x1 Conv
                                                                                N                                                                   K
                                                                                                                Res Link                                                                            Weighted Sum
                                                                                                                Avg Pooling                                Softmax
                                                                                                                                    Perceptual                                      Q               Joint Feature
                                                                                                                                    Quality
                                                                    C                                   N       Batch Norm
                                                                                                                                    Feature                                        Stage 3           Quality Basis
                                SA-MKHO SA-MKHO




                                                                                                                                                                                             K
                 Fin-HyC




                                                                                                                Activation                                                                           Features
          C                                                         N
                                                                                                        C          + N+
                                                                                       concat
                                                                                                                                   Fig. 5. Schematic of the QPM. The module progressively refines learnable
                                                                                                               Fine                scoring bases into quality features via three interactive stages. The attention
                 Coa-HyC




                                                                                                       Fin-HyC Hyperedge
                                                                    N                                                              interaction unit is detailed at the top.
          C                                                                                                    Construction
                                                                                                               Coarse
                                                                        C
                                                                                                       Coa-HyC Hyperedge

                                                                                                               Construction        D. Synergetic Hypergraph Stream (SHS)
                                                                                                                                      The Synergetic Hypergraph Stream (SHS) addresses the
Fig. 4. Two configurations of the Multi-Perceptive Hypergraph Block                                                                challenge of capturing both local fine-grained consistency
(MPHB). Top: residual variant with skip connection. Bottom: direct variant
without residual connection.                                                                                                       and long-range dependencies. It hierarchically stacks Multi-
                                                                                                                                   Perceptive Hypergraph Blocks (MPHB) to extract complemen-
                                                                                                                                   tary spatio-temporal semantics at multiple scales, inspired by
where Nsub = w · J. This step reorganizes the long sequence                                                                        the Inception-style multi-branch design in Szegedy et al. [52].
into localized blocks.                                                                                                                1) Multi-Perceptive Hypergraph Block (MPHB): As illus-
   Crucially, since the topological rules are consistent across                                                                    trated in Fig. 4, the MPHB transforms input features X
                                                (sub)
time, we extract a shared structural template He      from the                                                                     into enhanced representations X′ via four parallel branches,
global incidence matrix:                                                                                                           including two structural modeling branches (fine-grained and
                                                                                    (sub)
                                                                                                                                   coarse-grained) that employ the previously defined SA-MKHO
                                                                                               ×Nsub
                            He(sub) ∈ {0, 1}Ne                                                                               (7)   operator S(·). Specifically, the fine-grained branch applies
                                                                                                                                   S(·) on the fine-grained hypergraph G fin to capture local
  This template encodes the hyperedge connectivity within                                                                          rhythmic perturbations and micro-movements using a small
a single window and is reused across all timesteps, enabling                                                                       temporal window. Simultaneously, the coarse-grained branch
multi-kernel aggregation via matrix multiplication:                                                                                applies S(·) on the coarse-grained hypergraph G coa to model
        t                   mp                                                                          (sub)
                                                                                                                ×Cout              stable execution patterns and long-term trends using a larger
       Esub = He(sub) Xsub
                       t
                           Wde ,                                                     t
                                                                                    Esub ∈ RNe                               (8)
                                                                                                                                   receptive field. By operating in parallel, these branches enable
where Wde  mp
               denotes the kernels dynamically indexed from                                                                        the model to perceive dynamic variations across different
                                                         (sub)                                                                     temporal scales within a single module.
W mp
       ∈ RK×Cin ×Cout according to node roles in He            .
Finally, the local outputs are concatenated to form the global                                                                        In addition to the fine-grained and coarse-grained structural
hyperedge representation:                                                                                                          branches, MPHB includes a Global Temporal Branch (GTB)
                                                                                                                                   and a Channel Compression Branch (CCB). GTB applies
                                                                                                                                   sliding average pooling to three consecutive temporal positions
                               t
                 E = concatt (Esub ) ∈ RNe ×Cout                                                                             (9)   of the same joint over the full sequence, followed by a linear
                                                                                                                                   projection for channel transformation to supplement intra-joint
  This template reuse strategy enables efficient parallelization
                                                                                                                                   temporal context. CCB applies a linear projection at each
of multi-kernel aggregation across timesteps, trading modest
                                                                                                                                   temporal–joint position to compress the channel dimension.
memory overhead for substantial computational speedup.
                                                                                                                                   The outputs from all four branches are concatenated along
     b) e2v Phase - Center Node Mapping: The final step
                                                                                                                                   the channel dimension. We provide two variants: a residual
maps the aggregated semantics back to the vertex domain.
                                                                                                                                   configuration with skip connection for stable gradient flow,
Since each hyperedge corresponds uniquely to a center node,
                                                                                                                                   and a direct configuration without residual connection. The
we utilize the valid-node aggregation matrix Hv = (Hevalid )⊤
                                                                                                                                   block output is denoted as X′ = M(X).
derived previously:
                                                                                                                                      2) Hierarchical Stacking Architecture: To capture long-
              Xout = Hv E,                                          Xout ∈ RNvalid ×Cout                                   (10)    range dependencies efficiently, SHS stacks L layers of
                                                                                                                                   MPHB hierarchically. Between consecutive layers, we apply
   Combining these steps, SA-MKHO, denoted as S(·), effec-                                                                         a lightweight temporal downsampling operator Tℓ (·) (e.g.,
tively transforms classification-biased features into a quality-                                                                   average pooling) to progressively compress temporal reso-
sensitive semantic space through structure-aware local model-                                                                      lution and expand the effective receptive field. Given the
ing.                                                                                                                               initial features X, the feature evolution is defined recursively
IEEE TRANSACTIONS ON CIRCUITS AND SYSTEMS FOR VIDEO TECHNOLOGY, VOL. XX, NO. XX, XX XXXX                                           7



as X(ℓ) = Tℓ (Mℓ (X(ℓ−1) )). In our implementation, we set         constraint on the initial basis set U(0) penalizes high cosine
L = 5, where the first three layers use the direct MPHB                                                            u⊤ u
                                                                   similarity between basis pairs, where sij = ∥uii∥∥ujj ∥ denotes
configuration and the last two layers adopt the residual variant   the cosine similarity and τ is a similarity threshold:
for stable gradient flow. The final downsampling operator
                                                                                            2      ∑︂
T5 performs temporal mean pooling across the entire se-                      Lsim =                    max(0, sij − τ )2      (12)
                                                                                      Nb (Nb − 1) i<j
quence, producing a compact representation. The final output
Xs ∈ RJ×C integrates multi-scale structural information,              In practice, we employ a threshold-based penalty on cosine
providing a robust, quality-discriminative representation for      distance that applies stronger gradients when bases are nearly
the subsequent scoring stage.                                      identical. Secondly, an attention regulation loss operates on
                                                                   the evolved bases after self-attention:
E. Quality Perceptive Module (QPM)                                                             1     ∑︂
                                                                                    Ldiv =               R(pb,h,i )          (13)
   1) Motivation and Formulation: Human judges evaluate                                      BHNb
                                                                                                    b,h,i
actions by attending to specific semantic regions (e.g., body
parts, keyframes) rather than processing whole-body infor-         where pb,h,i denotes the attention distribution of basis i at
mation holistically. While the node-level representation Xs        Stage 2 in batch sample b and head h. The term R(·) comprises
from SHS captures spatio-temporal cues, it lacks the high-level    a JSD-based diversity penalty between basis pairs and a
structure of a judge’s internal “action paradigm”. To bridge       peak suppression term to discourage over-concentration, both
this gap, we introduce the Quality Perceptive Module (QPM).        averaged across batches and heads. Together, these constraints
QPM constructs a set of learnable scoring bases that map local     encourage the bases to span distinct quality subspaces while
joint features into a structured scoring semantic space. Unlike    maintaining structured and distributed feature aggregation.
Xu et al. [1], our scoring bases act only as aggregation bases       The feature Xq is subsequently fed into a regression MLP to
for higher-level joint features and do not directly modify the     predict the final score. QPM thus transforms low-level spatio-
underlying feature space.                                          temporal features into a high-level representation consistent
   As shown in Fig. 5, QPM is built with stacked attention         with human evaluation logic.
units. We define the attention operator as A(Q, K), where
Layer Normalization is applied solely to the Query/Key to                                IV. E XPERIMENTS
preserve the value distribution of the input features. We            We conduct experiments on RG, Fis-V, and FS1000, cover-
initialize Nb learnable vectors U(0) ∈ RNb ×C as Quality           ing overall performance, skeleton spatio-temporal consistency
Bases. These bases evolve through three stages to mimic the        modeling, robustness, and model analysis.
scoring process:
      a) Stage 1 - Semantic Landing: The scoring bases first       A. Datasets and Implementation Details
query the action features Xs to establish an initial alignment.
                                                                      We conduct extensive experiments on three long-term AQA
This step anchors the abstract basis vectors onto the concrete
                                                                   benchmarks: Rhythmic Gymnastics (RG) [21], Figure Skating
input instance: U(1) = A(U(0) , Xs ).
                                                                   Video (Fis-V) [11], and FS1000 [22].
      b) Stage 2 - Intra-basis Structuring: Scoring dimensions
                                                                      RG Dataset [21] contains 1000 videos covering four events:
are often coupled (e.g., stability correlates with force). To
                                                                   Ball, Clubs, Hoop, and Ribbon (250 videos per event). The
model these dependencies, we perform self-attention on the
                                                                   videos are recorded at 25 fps with an average duration of
scoring bases: U(2) = A(U(1) , U(1) ). This operation or-
                                                                   2300 frames (∼1.6 minutes). We follow the standard protocol
ganizes independent vectors into a structured representation
                                                                   to use 200 videos for training and 50 for testing. The dataset is
space, implicitly capturing the correlations within the scoring
                                                                   characterized by large variance in action duration and rhythmic
criteria system.
                                                                   patterns, evaluating the model’s capability on spatio-temporal
      c) Stage 3 - Guided Resampling: Using the struc-
                                                                   consistency.
tured bases, we query the action features again to extract
                                                                      Fis-V Dataset [11] consists of 500 videos of figure skating
fine-grained details relevant to the scoring logic: U(3) =
                                                                   short programs. The videos have an average length of ∼4500
A(U(2) , Xs ). This step refines the representation by focusing
                                                                   frames at 25 fps (∼3 minutes). Following the official split,
on local execution differences that align with the established
                                                                   we use 400 videos for training and 100 for testing. The anno-
scoring directions.
                                                                   tations include Technical Element Score (TES) and Program
   Finally, we compute a dynamic weight vector w from U(2)
                                                                   Component Score (PCS). We train separate models for TES
via a two-layer MLP (Ψ) and Softmax. The perceptual quality
                                                                   and PCS to assess the technical quality and artistic expression,
feature is obtained by weighted aggregation:
                                                                   respectively.
                             Nb                                       FS1000 Dataset [22] is the first audiovisual multimodal
                                       (3)
                             ∑︂
                      Xq =         wk U k                  (11)    dataset for long-term figure skating AQA. It contains 1,000
                             k=1                                   training videos and 247 validation videos covering eight dis-
  2) Quality Aggregation Loss: To ensure the learned quality       ciplines: men’s, women’s, and pairs’ short programs and free
bases capture diverse and discriminative semantic factors,         skating, and ice dance rhythm dance and free dance. Videos
we introduce a regularization term LQPM = Lsim + Ldiv that         are sampled at 25 fps, with approximately 5,000 frames per
combines two complementary constraints. Firstly, a diversity       video. We evaluate seven scores: TES, PCS, Skating Skills
IEEE TRANSACTIONS ON CIRCUITS AND SYSTEMS FOR VIDEO TECHNOLOGY, VOL. XX, NO. XX, XX XXXX                                                                       8



                                                                  TABLE I
 P ERFORMANCE COMPARISON WITH STATE - OF - THE - ART SINGLE - MODALITY METHODS ON THE RG DATASET. M ETRICS ARE SRCC (↑), MSE (↓), AND
       R-ℓ2 (↓). B OLD AND UNDERLINE INDICATE THE BEST AND SECOND - BEST RESULTS . AVERAGE SRCC IS COMPUTED USING THE F ISHER - Z
                TRANSFORMATION . ∗ DENOTES REPRODUCED OR RECALCULATED RESULTS , AND ’–’ DENOTES UNAVAILABLE RESULTS .

                                         Ball                    Clubs                    Hoop                      Ribbon                    Average
    Venue               Model
                                 SRCC    MSE     R-ℓ2    SRCC MSE        R-ℓ2     SRCC    MSE      R-ℓ2     SRCC MSE         R-ℓ2    SRCC      MSE      R-ℓ2
 TCSVT’19     MS-LSTM∗ [11]      0.606   7.62    2.03    0.597   8.78    4.11     0.625   7.56     2.84     0.693   9.46     3.54    0.632     8.36     3.13
ACM MM’20    ACTION-NET∗ [21]    0.652   8.30    2.21    0.726   5.93    2.78     0.729   5.86     2.20     0.804   6.04     2.25    0.732     6.53     2.36
  ICCV’21          CoRe∗ [53]    0.759   6.80    1.81    0.757   6.10    2.86     0.756   5.35     2.01     0.783   9.01     3.37    0.764     6.82     2.51
  ECCV’22           TPT∗ [39]    0.479   11.48   3.06    0.628   9.22    4.32     0.621   10.93    4.11     0.701   9.33     3.49    0.613     10.24    3.75
  CVPR’22           GDLT [54]    0.746   5.70∗   1.52∗   0.802   4.10∗   1.92∗    0.765   6.22∗    2.34∗    0.741   6.76∗    2.53∗   0.765     5.70∗    2.08∗
     AI’23       MS-GCN [48]     0.640   9.08∗   2.42∗   0.790   5.41∗   2.53∗    0.670   8.77∗    3.29∗    0.790   8.90∗    3.33∗   0.730∗    8.04∗    2.89∗
 TCSVT’23         HGCN∗ [32]     0.717   6.19    1.65    0.753   9.77    4.58     0.751   5.44     2.04     0.796   6.81     2.54    0.756     7.05     2.70
  NCAA’24           DAE∗ [55]    0.560   8.82    2.35    0.742   6.11    2.86     0.714   7.00     2.63     0.746   10.71    4.00    0.697     8.16     2.96
   INFS’24         T2 CR∗ [56]   0.686   8.05    2.14    0.650   6.82    3.19     0.737   7.33     2.76     0.760   7.47     2.79    0.711     7.42     2.72
  IJCAI’24       CoFInAl [57]    0.809   5.09∗   1.35∗   0.806   5.02∗   2.35∗    0.804   20.81∗   7.83∗    0.810   7.13∗    2.66∗   0.807     9.51∗    3.55∗
    KBS’25          SSTDT [4]    0.703   7.82∗   2.08∗   0.800   9.90∗   4.64∗    0.761   26.93∗   10.13∗   0.833   17.58∗   6.57∗   0.779∗    15.56∗   5.86∗
 TCSVT’25          ASGTN [2]     0.792   7.04∗   1.87∗   0.825   4.49∗   2.10∗    0.784   5.29∗    1.99∗    0.793   5.88∗    2.19∗   0.799     5.68∗    2.04∗
    TIP’25             PHI [6]   0.818   –       2.18    0.803   –       2.14     0.812   –        2.11     0.805   –        2.74    0.810     –        2.29∗
       H-SynF (Ours)             0.863   4.76    1.27    0.864   3.61    1.69     0.879   3.95     1.48     0.872   4.73     1.77    0.870     4.26     1.55



(SS), Transitions (TR), Performance (PE), Composition (CO),                         2) Implementation Details: All experiments are imple-
and Interpretation of Music (IN).                                                mented in PyTorch on a single NVIDIA RTX 3090 GPU. In
   1) Evaluation Metrics: To comprehensively assess the cor-                     the preprocessing stage, for RG and Fis-V, we extract skeletons
relation and numerical consistency between predicted scores                      using OpenPose [58] and normalize keypoint coordinates to
and ground-truth scores, we adopt the Spearman’s Rank Cor-                       [0, 1]. We strictly use raw OpenPose outputs without interpo-
relation Coefficient (SRCC) and two numerical error metrics:                     lation to test robustness. The backbone is an ST-GCN [12] pre-
Mean Squared Error (MSE) and Range-Normalized ℓ2 Error                           trained on Kinetics-400 [59], with frozen weights acting solely
(R-ℓ2 ).                                                                         as a feature extractor. Training utilizes the AdamW optimizer
      a) Spearman’s Rank Correlation Coefficient (SRCC):                         with an initial learning rate of 1 × 10−3 , weight decay of
SRCC measures the monotonic relationship between the pre-                        1 × 10−5 , batch size 8, and mixed precision (FP16), following
dicted and ground-truth scores at the ranking level, serving as                  a cosine annealing schedule. To enhance robustness, we apply
the most critical metric in AQA. To accommodate tied ranks,                      skeleton-level augmentations such as random joint dropping
we utilize the Pearson correlation on the rank variables:                        and temporal jittering. Regarding hyperparameters, we tailor
                        ∑︁N                                                      the number of clips and initialization bases Nb for each event:
                              (pi − p̄)(qi − q̄)                                 for RG events (Ball, Clubs, Hoop, Ribbon), clip counts are
            ρ = √︂∑︁ i=1                                   (14)
                       N             2
                                       ∑︁N             2                         set to 40, 170, 120, and 50, with Nb values of 8, 4, 5, and 3,
                       i=1 (pi − p̄)     i=1 (qi − q̄)
                                                                                 respectively; for Fis-V subtasks (PCS, TES), clip counts are
where pi and qi are the ranks of the predicted and ground-                       34 and 60, with Nb set to 3 and 7. Only the PCS task uses
truth scores, respectively, and p̄, q̄ denote their means. A                     30% frame overlap, while others use non-overlapping clips.
higher SRCC value (closer to 1) indicates a stronger alignment                   For FS1000, we extract skeletons using ViTPose [60]. Methods
between the predicted and true rankings.                                         with official configurations follow their original experimental
     b) Numerical Error Metrics (MSE & R-ℓ2 ): We employ                         settings, while the remaining methods use a unified training
Mean Squared Error (MSE) to quantify the absolute prediction                     configuration. The training protocol is kept consistent within
error in the original score scale. A lower MSE indicates                         each base method. Additional architectural and implementa-
higher numerical accuracy. To further normalize errors across                    tion details, along with ablation settings, are provided in the
different events with varying score ranges, we adopt the                         supplementary material.
Range-Normalized ℓ2 Error (R-ℓ2 ). It scales the squared error
by the ground-truth range:                                                       B. Comparison with State-of-the-Art Methods
                              ∑︁N               2                                   We compare H-SynF with existing single-modality AQA
                                 i=1 (ŷi − yi )
             R-ℓ2 = 100 ×                                 (15)                   methods on RG and Fis-V.
                             N · (ymax − ymin )2
                                                                                    1) Performance on the RG Dataset: The four apparatus
where ŷi and yi represent the predicted and ground-truth                        events in RG differ in movement rhythm and apparatus han-
scores, while ymax and ymin define the ground-truth bound-                       dling, placing different demands on limb coordination and
aries.                                                                           postural control during continuous movements. As shown in
   These metrics provide a holistic view: SRCC focuses on                        Table I, H-SynF achieves high SRCC across all four events,
relative ranking consistency, whereas MSE and R-ℓ2 capture                       with an average SRCC of 0.870, exceeding the skeleton-based
absolute numerical precision on raw and normalized scales,                       SSTDT (0.779) by 0.091. Existing skeleton-based methods
respectively.                                                                    typically model spatial joint relations and temporal changes
IEEE TRANSACTIONS ON CIRCUITS AND SYSTEMS FOR VIDEO TECHNOLOGY, VOL. XX, NO. XX, XX XXXX                                                     9



                                                                  TABLE II
  P ERFORMANCE COMPARISON WITH STATE - OF - THE - ART SINGLE - MODALITY METHODS ON THE FIS-V DATASET. T HE PERFORMANCE IS EVALUATED
     USING SRCC (↑), MSE (↓), AND R-ℓ2 (↓). B OLD AND UNDERLINE MARK THE BEST AND SECOND - BEST RESULTS , RESPECTIVELY. ∗ DENOTES
                            REPRODUCED OR RECALCULATED RESULTS , AND ’–’ DENOTES UNAVAILABLE RESULTS .

                                                                         TES                      PCS                      Average
            Venue               Model   Modality   Params(M)
                                                               SRCC MSE          R-ℓ2    SRCC MSE         R-ℓ2    SRCC      MSE      R-ℓ2
        TCSVT’19    MS-LSTM [11]         RGB          2.13     0.650    19.91    –       0.780   8.35     –       0.721∗    14.13∗   –
      ACM MM’20 ACTION-NET∗ [21]         RGB          3.54     0.710    18.01    1.51    0.791   9.29     1.48    0.753     13.65    1.50
         ICCV’21       CoRe∗ [53]        RGB          2.51     0.698    22.35    1.87    0.818   11.36    1.81    0.765     16.86    1.84
         CVPR’22       GDLT [54]         RGB         3.16∗     0.685    37.71∗   3.16∗   0.820   23.47∗   3.74∗   0.761     30.59∗   3.45∗
         ECCV’22        TPT∗ [39]        RGB          5.66     0.631    24.65    2.06    0.801   8.24     1.31    0.727     16.45    1.69
        JVCIR’22    ST-GCN+ [61]        Skeleton    120.79∗    0.670    19.78    2.09∗   0.760   8.88     1.54∗   0.718∗    14.33∗   1.82∗
        TCSVT’23     HGCN∗ [32]          RGB          1.28     0.661    21.42    1.79    0.799   13.40    2.14    0.738     17.41    1.97
      ACM MM’23    LUSD-NET [40]         RGB            –      0.679    –        –       0.823   –        –       0.760     –        –
          INFS’24     T2 CR∗ [56]        RGB          0.62     0.695    23.66    1.98    0.778   12.73    2.03    0.739     18.20    2.01
         NCAA’24       DAE∗ [55]         RGB          0.30     0.654    22.79    1.91    0.777   11.37    1.81    0.721     17.08    1.86
         IJCAI’24    CoFInAl [57]        RGB         9.70∗     0.716    34.91∗   2.92∗   0.843   17.16∗   2.74∗   0.788     26.04∗   2.83∗
           KBS’25      SSTDT [4]        Skeleton     11.36     0.595    27.97∗   2.34∗   0.779   11.65∗   1.86∗   0.698∗    19.81∗   2.10∗
        TCSVT’25       ASGTN [2]         RGB         4.28∗     0.703    24.94∗   2.09∗   0.845   9.91∗    1.58∗   0.784     17.43∗   1.84∗
           TIP’25         PHI [6]        RGB          3.00     0.726    –        2.54    0.867   –        1.65    0.808∗    –        2.10∗
                H-SynF (Ours)           Skeleton     1.31      0.758    16.63    1.39    0.825   7.96     1.27    0.794     12.30    1.33



separately. For example, MS-GCN extracts skeleton features             ranking among samples with similar scores. TES focuses on
through graph and temporal convolutions, while SSTDT uses              technical execution, whereas PCS focuses more on the overall
separate spatial and temporal Transformers before fusion. In           performance of the program. Skeleton representations mainly
contrast, H-SynF directly constructs cross-frame, cross-joint          encode body pose, trajectories, and coordination, whereas
spatio-temporal hyperedges within local temporal windows               RGB features also retain visual cues about appearance and
to jointly model changes in joint motion and coordination              performance. This information may help distinguish samples
between body regions, and progressively expands the temporal           with similar overall performance, while skeleton representa-
receptive field through hierarchical stacking. This model-             tions provide more limited coverage of such differences. H-
ing strategy better matches continuous action execution and            SynF contains only 1.31M parameters, fewer than SSTDT
changes in local coordination in RG.                                   (11.36M) and CoFInAl (9.70M), while maintaining the above
   Compared with RGB methods, H-SynF achieves a higher                 prediction performance.
average SRCC than PHI [6] (0.870 vs. 0.810), together with
the lowest average MSE (4.26) and R-ℓ2 (1.55). On Hoop, its            C. Evaluation of Skeleton Spatio-Temporal Modeling on
SRCC reaches 0.879, compared with 0.804 for CoFInAl [57].              FS1000
These results indicate that pose changes and body coordination            1) Comparison of Skeleton Modeling Settings: To further
encoded in skeletons can support both action quality ranking           validate skeleton spatio-temporal modeling in broader AQA
and relatively accurate score estimation.                              settings, we evaluate five base methods with different input
   2) Performance on Fis-V Dataset: Fis-V provides TES                 modalities and compare the original model, Transformer, and
and PCS scores for the same program, focusing on the                   SHS. Transformer and SHS use the same skeleton input and
difficulty and execution quality of technical elements and the         fusion strategy, differing only in the skeleton spatio-temporal
overall performance of the program, respectively. As shown             modeling module.
in Table II, H-SynF achieves the highest SRCC on TES                      As shown in Table III, adding skeleton representations im-
(0.758), exceeding PHI [6] (0.726) and CoFInAl [57] (0.716),           proves the average SRCC of all five base methods, indicating
along with the lowest MSE and R-ℓ2 . Technical elements                that body structure and motion information can complement
assessed by TES, such as takeoffs, rotations, and landings,            the representations of the original modalities. For example, the
involve continuous postural control. Differences in execution          average SRCC of CoFInAl increases from 0.828 in the original
are reflected in both joint trajectories and coordination between      setting to 0.872 with the skeleton Transformer. With the
body parts. H-SynF jointly aggregates cross-frame, cross-joint         same skeleton input and fusion strategy, replacing Transformer
features within local temporal windows, allowing these motion          with SHS further increases it to 0.886, and this improvement
changes and coordination relations to contribute jointly to            is consistent across all five base methods. Compared with
quality assessment.                                                    global attention modeling, SHS jointly aggregates cross-frame,
   The results on PCS show a different pattern. H-SynF                 cross-joint relations within local temporal windows, allowing
achieves an SRCC of 0.825, higher than the skeleton-based              body motion and coordination information to contribute more
SSTDT [4] (0.779) but lower than PHI and CoFInAl. H-                   directly to quality representations.
SynF achieves the lowest MSE and R-ℓ2 on PCS, indicating                  Different scoring targets do not rely on skeleton information
that it estimates absolute score levels well. Its relatively           to the same extent. SS primarily evaluates the skater’s blade
weaker SRCC, however, indicates limitations in fine-grained            control on the ice. Since the human skeleton does not contain
IEEE TRANSACTIONS ON CIRCUITS AND SYSTEMS FOR VIDEO TECHNOLOGY, VOL. XX, NO. XX, XX XXXX                                                                                                    10



                                                               TABLE III
   P ERFORMANCE COMPARISON OF DIFFERENT SKELETON MODELING SETTINGS ON THE FS1000 DATASET. P ERFORMANCE IS EVALUATED USING SRCC
  (↑) AND R-ℓ2 (↓); AVERAGE SRCC USES THE F ISHER -Z TRANSFORMATION , AND AVERAGE R-ℓ2 USES THE ARITHMETIC MEAN . P ERCENTAGES DENOTE
                           RELATIVE CHANGES FROM THE ORIGINAL SETTING (N ONE ). ∗ DENOTES REPRODUCED RESULTS .

                          Skeleton           TES                PCS                 SS              TR               PE              CO              IN                 Average
                Method
                          Modeling      SRCC      R-ℓ2    SRCC        R-ℓ2    SRCC       R-ℓ2   SRCC     R-ℓ2    SRCC     R-ℓ2   SRCC     R-ℓ2   SRCC     R-ℓ2   SRCC          R-ℓ2

      GDLT∗ [54]            None         0.869     0.89      0.834    0.89    0.836      1.35   0.820     2.03   0.809    0.77   0.826    2.21   0.814    1.53   0.831        1.38
      CVPR’22            Transformer     0.882     0.84      0.852    0.63    0.841      1.35   0.841     1.16   0.818    0.84   0.833    1.29   0.815    1.57   0.842 ↑1.32% 1.10 ↓20.29%
      RGB
                         SHS (Ours)      0.888     0.62      0.879    0.54    0.877      0.90   0.903     1.03   0.853    0.59   0.879    0.95   0.860    0.93   0.878 ↑5.66% 0.79 ↓42.75%

      CoFInAl∗ [57]         None         0.880     0.81      0.813    0.85    0.835      1.54   0.819     1.36   0.806    0.82   0.826    2.49   0.805    1.74   0.828        1.37
      IJCAI’24           Transformer     0.887     0.88      0.874    0.58    0.876      0.94   0.879     1.00   0.854    0.56   0.870    1.00   0.864    1.08   0.872 ↑5.31% 0.86 ↓37.23%
      RGB
                         SHS (Ours)      0.898     0.67      0.886    0.58    0.897      0.84   0.894     0.81   0.864    0.54   0.887    0.85   0.869    0.93   0.886 ↑7.00% 0.75 ↓45.26%

      PAMFN∗ [62]           None         0.871     0.87      0.834    0.70    0.822      1.32   0.831     1.28   0.805    0.69   0.819    1.17   0.802    1.32   0.828        1.05
      TIP’24             Transformer     0.879     0.73      0.829    0.68    0.838      1.19   0.839     1.22   0.815    0.66   0.838    1.06   0.817    1.20   0.838 ↑1.21% 0.96 ↓8.57%
      RGB, Flow, Audio
                         SHS (Ours)      0.880     0.66      0.844    0.66    0.847      1.20   0.850     1.15   0.837    0.63   0.842    1.21   0.837    1.12   0.849 ↑2.54% 0.95 ↓9.52%

      QGVL∗ [9]             None         0.875     0.95      0.874    0.72    0.877      1.01   0.871     1.96   0.849    0.80   0.867    1.06   0.857    1.58   0.867        1.15
      TMM’25             Transformer     0.881     1.11      0.869    0.67    0.869      1.03   0.872     1.41   0.855    0.75   0.872    1.25   0.855    0.95   0.868 ↑0.12% 1.02 ↓11.30%
      RGB, Text
                         SHS (Ours)      0.881     0.79      0.888    0.52    0.884      1.09   0.891     1.13   0.859    0.64   0.880    1.33   0.869    0.97   0.879 ↑1.38% 0.92 ↓20.00%

      MLAVL∗ [5]            None         0.908     0.58      0.876    0.49    0.894      0.85   0.892     0.99   0.881    0.57   0.889    0.83   0.886    0.85   0.890        0.74
      CVPR’25            Transformer     0.908     0.62      0.887    0.52    0.897      0.88   0.896     0.83   0.885    0.50   0.897    1.03   0.891    0.84   0.895 ↑0.56% 0.75 ↑1.35%
      RGB, Text, Audio
                         SHS (Ours)      0.909     0.47      0.906    0.38    0.902      0.91   0.907     0.74   0.900    0.46   0.900    0.72   0.896    0.73   0.903 ↑1.46% 0.63 ↓14.86%



                                                                                                        representations, we visualize clip-level features for MLAVL
                                                                                                        on PCS and CO. As shown in Fig. 6, adding SHS produces
FS1000-PCS




                                                                                                        a progression from low to high scores and a more distinct
                                                                                                        separation between low- and high-score samples, although
                                                                                                        adjacent score groups still partially overlap. This is consistent
                                                                                                        with the performance improvements from SHS in Table III,
             (a) MLAVL               (b) MLAVL+Transformer           (c) MLAVL+SHS(ours)
                                                                                                        indicating that local skeleton spatio-temporal relations can
                                                                                                        further influence the organization of quality-related features.
                                                                                                        Dimensionality reduction and score grouping settings are
                                                                                                        provided in the supplementary material.
FS1000-CO




                                                                                                           Fig. 7 further shows the prediction distributions under differ-
                                                                                                        ent skeleton modeling settings. In the higher-score regions of
                                                                                                        MLAVL-PCS and GDLT-TES, predictions with SHS are closer
                                                                                                        to the ground-truth scores, and the corresponding fitted trends
             (d) MLAVL               (e) MLAVL+Transformer           (f) MLAVL+SHS(ours)
                                                                                                        are closer to the ideal prediction line. Changes in different
Fig. 6. t-SNE visualization of MLAVL clip-level features on FS1000 PCS
and CO under the original, skeleton Transformer, and SHS settings. Colors
                                                                                                        metrics are not fully synchronized: for example, QGVL-
indicate four ground-truth score groups; colorbar values denote their centers.                          CO’s SRCC increases with SHS, while its R-ℓ2 increases
                                                                                                        slightly, indicating improved ranking without a corresponding
                                                                                                        reduction in absolute score error.
blade information, it can only reflect this scoring criterion
indirectly through body posture and motion changes. Although                                            D. Ablation Study
SHS improves the SRCC for SS across all five base methods,                                                 We perform ablation studies on the RG and Fis-V datasets
some error metrics do not improve accordingly. For example,                                             to investigate the effectiveness of our key design choices.
QGVL’s SRCC increases from 0.877 to 0.884, while its R-ℓ2                                                  1) Analysis of Hypergraph Structure: We validate the ef-
increases slightly. This indicates that skeleton spatio-temporal                                        fectiveness of the Synergetic Hypergraph Stream (SHS) by
information can improve motion-related quality ranking, but its                                         comparing it with spatio-temporal modeling paradigms in
description of blade control remains limited by the available                                           Table IV. Full results are in Supplementary Material.
input information. In contrast, IN further depends on the                                                     a) Necessity of Explicit Modeling: The baseline, devoid
correspondence between motion and music. GDLT, CoFInAl,                                                 of any enhancement module, yields the lowest performance
and QGVL do not use audio, whereas MLAVL explicitly                                                     (0.692 RG Avg). Local modeling methods like Decouple-
models audio and motion and can therefore use music-related                                             STGCN improve the result to 0.739, but their receptive fields
information. PAMFN also uses audio, but its staged training                                             remain limited. While 3D convolution (I3D-STC) extends the
strategy may limit joint optimization across modalities for the                                         temporal range, achieving 0.765, it lacks the flexibility to
final scoring objective.                                                                                model non-Euclidean correlations.
   2) Feature and Prediction Visualization: To further ana-                                                Impact of Structural Preservation. Global attention meth-
lyze how different skeleton modeling strategies affect quality                                          ods (1D/2D-Former) achieve competitive ranking scores (e.g.,
IEEE TRANSACTIONS ON CIRCUITS AND SYSTEMS FOR VIDEO TECHNOLOGY, VOL. XX, NO. XX, XX XXXX                                                                                                                                                                                   11



                  Original                                         Original                                               Original
                  +Transformer                                     +Transformer                                           +Transformer
                  +SHS                                             +SHS                                                   +SHS
                                                                                                                                                                                                                   42.5                                                    42.5
Predicted score




                                                 Predicted score




                                                                                                        Predicted score
                                                                                                                                                                                                                   34.6                                                    34.6




                                                                                                                                                                                                          Dim 3




                                                                                                                                                                                                                                                                   Dim 3
                                                                                                                                                                                                                   30.7                                                    30.7



                                                                                                                                                                                                                   26.6                                                    26.6
                           Ground-truth score                               Ground-truth score                                     Ground-truth score
                       (a) MLAVL PCS                                     (b) MLAVL CO                                            (c) GDLT TES
                                                                                                                                                                                                     2                                                        2
                  Original                                         Original                                               Original                                                             Dim                 8.0                                  Dim                8.0
                  +Transformer                                     +Transformer                                           +Transformer                                    Dim 1                                                      Dim 1
                  +SHS                                             +SHS                                                   +SHS




                                                                                                                                                          (a) H-SynF                                                      (b) I3D-STC
Predicted score




                                                 Predicted score




                                                                                                        Predicted score
                                                                                                                                                                                                                   42.5                                                    42.5



                                                                                                                                                                                                                   34.6                                                    34.6




                                                                                                                                                                                                          Dim 3




                                                                                                                                                                                                                                                                   Dim 3
                           Ground-truth score                               Ground-truth score                                     Ground-truth score

                         (d) QGVL SS                                      (e) QGVL CO                                            (f) CoFInAl IN                                                                    30.7                                                    30.7


Fig. 7. Ground-truth versus predicted scores on six FS1000 method–task
                                                                                                                                                                                                                   26.6                                                    26.6
combinations under the original, skeleton Transformer, and SHS settings. The
gray dashed line denotes y = x; colored lines are linear fits for each setting.                                                                                                                      2                                                        2
                                                                                                                                                                                               Dim                 8.0                                  Dim                8.0
                                                                                                                                                                          Dim 1                                                      Dim 1


                                   TABLE IV                                                                                                               (c) Baseline                                                    (d) HGNN-Single
       A BLATION S TUDY ON THE S PATIAL -T EMPORAL C ONSISTENCY M ODULE                                                                                  Fig. 8. Feature space visualization using ISOMAP on the Fis-V TES subset
                               (SHS) IN H-S YN F                                                                                                         for the full model and ablated variants, demonstrating quality separability.

                                                                                  RG Avg                      Fis-V Avg
                                                Model                                                                                                      0.88
                                                                          SRCC R-ℓ2 SRCC R-ℓ2                                                              0.84
                                          Baseline                           0.692               2.84           0.563                    2.84
                                                                                                                                                           0.78
                                 Decouple-STGCN                              0.739               2.75           0.604                    2.45
                                         I3D-STC                             0.765               2.27           0.735                    1.53
                                                                                                                                                        SRCC




                                                                                                                                                           0.72
                                    1D-TVFormer                              0.780               3.43           0.601                    2.25
                                 2D-SpatialFormer                            0.782               2.54           0.612                    2.64              0.66
                                    HGNN-Single                              0.801               2.92           0.646                    1.96                               H-SynF                         1D-TVFormer
                                  H-SynF (Ours)                              0.870               1.55           0.794                    1.33                  0.6          HGNN-Single                    I3D-STC
                                                                                                                                                                            2D-SpatialFormer               Decouple-STGCN
                                                                                                                                                           0.55
                                                                                                                                                                     L0

                                                                                                                                                                           L1

                                                                                                                                                                                  L2

                                                                                                                                                                                       L3

                                                                                                                                                                                                     L4

                                                                                                                                                                                                                  L5

                                                                                                                                                                                                                            L6

                                                                                                                                                                                                                                  L7

                                                                                                                                                                                                                                             L8

                                                                                                                                                                                                                                                  L9

                                                                                                                                                                                                                                                       0

                                                                                                                                                                                                                                                                  1
                                                                                                                                                           (a)




                                                                                                                                                                                                                                                       L1

                                                                                                                                                                                                                                                                  L1
                                                                                                                                                                                                                  Occlusion Levels
                                                                                                                                                           15.5
0.780 RG Avg for 1D-TVFormer). However, flattening the                                                                                                       14
spatio-temporal structure (1D-TVFormer) destroys local geo-                                                                                                  12
                                                                                                                                                             10
                                                                                                                                                        MSE




metric consistency, resulting in instability. This indicates that
                                                                                                                                                              8
structure-agnostic global modeling is insufficient for precise                                                                                                6
AQA regression.                                                                                                                                               4
                                                                                                                                                                     L0

                                                                                                                                                                           L1

                                                                                                                                                                                  L2

                                                                                                                                                                                       L3

                                                                                                                                                                                                     L4

                                                                                                                                                                                                                  L5

                                                                                                                                                                                                                            L6

                                                                                                                                                                                                                                  L7

                                                                                                                                                                                                                                             L8

                                                                                                                                                                                                                                                  L9

                                                                                                                                                                                                                                                         0

                                                                                                                                                                                                                                                                    1
   Superiority of Synergetic Design. We first validate the
                                                                                                                                                                                                                                                       L1

                                                                                                                                                                                                                                                                  L1
                                                                                                                                                           (b)                                                    Occlusion Levels
effectiveness of multi-kernel synergetic modeling by replacing
                                                                                                                                                         Fig. 9. Robustness analysis under joint occlusion on the Ribbon event: SRCC
the SA-MKHO module with a single fixed hypergraph kernel                                                                                                 (top) and MSE (bottom) under increasing levels of random skeleton keypoint
(HGNN-Single), which still effectively captures structural in-                                                                                           masking during inference.
formation and boosts the RG average to 0.801. Our full H-
SynF with SA-MKHO further advances this by employing
multi-kernel synergetic learning, outperforming HGNN-Single                                                                                              low-score samples are more clearly separated. This indicates
by a margin of 0.069 (0.870 vs. 0.801) on RG and reducing                                                                                                greater consistency between the learned features and action
the prediction error on Fis-V significantly. This confirms that                                                                                          quality ranking.
the synergetic integration of multi-scale hypergraph kernels is                                                                                                c) Robustness to Occlusion: To analyze how H-SynF
critical for capturing complex, fine-grained action semantics.                                                                                           responds to missing skeleton keypoints, we progressively
      b) Visualization of Feature Manifolds: To intuitively un-                                                                                          increase the level of random keypoint masking on the Rib-
derstand how different modeling paradigms affect the feature                                                                                             bon event and compare SRCC and MSE across different
space, we visualize the learned representations of test samples                                                                                          modeling paradigms, as shown in Fig. 9. H-SynF maintains
from the Fis-V TES subset using ISOMAP. As shown in                                                                                                      the highest SRCC at L0–L5 but performs slightly below
Fig. 8, high- and low-score samples are intermixed in the                                                                                                2D-SpatialFormer at L6, indicating that local spatio-temporal
feature distributions of Baseline and HGNN-Single. The I3D-                                                                                              relations can still provide useful quality information when
STC model shows some improvement in the distribution.                                                                                                    some joints are missing. As occlusion becomes more severe,
In contrast, the feature distribution of H-SynF varies more                                                                                              local skeleton structures are substantially disrupted and H-
continuously with the ground-truth scores, and high- and                                                                                                 SynF’s performance declines, while global modeling methods
IEEE TRANSACTIONS ON CIRCUITS AND SYSTEMS FOR VIDEO TECHNOLOGY, VOL. XX, NO. XX, XX XXXX                                                                                              12



                           TABLE V                                                                                       TABLE VII
  A BLATION OF AUXILIARY BRANCHES , VALUE NORMALIZATION , AND                                   A BLATION S TUDY OF THE QPM ON THE RG DATASET. S1, S2, S3
     COARSE - GRAINED CONNECTIONS ON RG AND F IS -V. DATASET                                     DENOTE S TAGE 1, S TAGE 2, AND S TAGE 3; Lq DENOTES LQPM .
 AVERAGES ; PERCENTAGES DENOTE CHANGES FROM THE FULL MODEL .
                                                                                                    QPM           Ball              Clubs                Hoop              Ribbon
                        SRCC                  MSE               R-ℓ2
      Setting                                                                           S1 S2 S3 Lq SRCC R-ℓ2 SRCC R-ℓ2 SRCC R-ℓ2 SRCC R-ℓ2
                   RG        Fis-V RG            Fis-V RG             Fis-V
                                                                                                              0.795      1.40   0.792     2.37        0.791   1.89        0.834   2.65
     Full model 0.870 0.794 4.26                 12.30 1.55           1.33              ✓                     0.791      1.60   0.785     2.51        0.756   2.05        0.798   2.53
                                                                                        ✓ ✓                   0.769      3.81   0.740     2.70        0.765   2.45        0.868   1.69
     w/o GTB 0.819 0.713 7.05                    22.88 2.67           2.31
                                                                                        ✓ ✓ ✓                 0.801      1.82   0.831     2.18        0.861   1.73        0.843   2.54
                   ↓5.86%    ↓10.20%   ↑65.49%   ↑86.02%    ↑72.26%   ↑73.68%
                   0.819 0.750 7.13              12.93 2.58           1.40              ✓ ✓ ✓             ✓   0.863      1.27   0.864     1.69        0.879   1.48        0.872   1.77
     w/o CCB
                   ↓5.86%    ↓5.54%    ↑67.37%   ↑5.12%     ↑66.45%   ↑5.26%

      w/ V-LN      0.792 0.743 5.65              20.26 2.11           2.09                    0.9                                       3.5
                   ↓8.97%    ↓6.42%    ↑32.63%   ↑64.72%    ↑36.13%   ↑57.14%
                                                                                                                                        3.2          ball         clubs
     w/o DCC       0.809 0.711 5.99              14.98 2.16           1.63                0.85                                                       ribbon       hoop
                   ↓7.01%    ↓10.45%   ↑40.61%   ↑21.79%    ↑39.35%   ↑22.56%                                                           2.8
                                                                                              0.8




                                                                                       SRCC
      w/ DCC       0.793 0.651 7.15              16.88 2.61           1.77                                                              2.4




                                                                                                                                    Rl2
                   ↓8.85%    ↓18.01%   ↑67.84%   ↑37.24%    ↑68.39%   ↑33.08%             0.75                                            2
                                                                                              0.7                                       1.6
                             TABLE VI                                                     0.65                                          1.2
      A BLATION S TUDY: I MPACT OF M ULTI - SCALE H YPERGRAPH                                        3    4   5    7       8    9                3       4    5       7     8     9
                                                                                        (a)        Number of Quality Bases     (b)       Number of Quality Bases
    C OMPONENTS ON THE RG DATASET. F IN : FINE - GRAINED , C OA :                       Fig. 10. Sensitivity analysis of the number of quality bases in QPM on the
                COARSE - GRAINED , SA: SA-MKHO.                                         RG dataset: SRCC (left) and R-ℓ2 (right).
 Components        Ball               Clubs           Hoop             Ribbon
Fin Coa SA SRCC R-ℓ2 SRCC R-ℓ2 SRCC R-ℓ2 SRCC R-ℓ2                                      terns.
                0.603     2.26   0.677    2.90      0.683    3.92     0.721     3.37       3) Analysis of Quality Perceptive Module (QPM): We
✓         ✓     0.703     1.90   0.776    4.87      0.797    1.80     0.811     2.75    investigate the design choices within the Quality Perceptive
     ✓    ✓     0.710     2.03   0.753    2.95      0.780    1.73     0.755     2.13
✓    ✓          0.685     1.71   0.826    2.44      0.821    2.19     0.844     5.33    Module (QPM) by evaluating the impact of progressive stage
✓    ✓    ✓     0.863     1.27   0.864    1.69      0.879    1.48     0.872     1.77    depth and the regularization loss LQPM . Table VII summarizes
                                                                                        the results on the RG dataset.
                                                                                           Firstly, we analyze the effect of stage depth by incrementally
exhibit relatively greater stability. These results indicate that                       adding QPM stages. The baseline without any QPM stages
H-SynF is relatively robust to mild to moderate keypoint loss                           achieves moderate performance (Ball SRCC: 0.795). With
but more sensitive to severe disruption of local structure.                             all three stages enabled, performance improves substantially
   2) Ablation on Multi-scale Hypergraph Components: We                                 (Ball SRCC: 0.801, Hoop SRCC: 0.861). This demonstrates
dissect the contributions of each component in our Synergetic                           that the complete three-stage progression is necessary for
Hypergraph Stream by systematically ablating the fine-grained                           constructing a comprehensive quality manifold that captures
stream, coarse-grained stream, and SA-MKHO module. As                                   the full spectrum of action semantics.
shown in Table VI, we compare the full H-SynF against four                                 Secondly, we examine the contribution of the QPM regu-
variants with different component combinations.                                         larization loss LQPM . Comparing the variant with all three
   Firstly, removing all hypergraph streams (no components                              stages but without LQPM to the full model reveals consistent
enabled) exhibits the poorest performance, with the SRCC on                             performance gains when the loss is added. For instance, Hoop
Ball dropping to 0.603 compared to 0.863 in the full model.                             SRCC improves from 0.861 to 0.879, and Ball regression
This sharp decline confirms that explicit topological modeling                          error decreases from 1.82 to 1.27. This validates that LQPM
via hypergraph streams is fundamental for capturing skeletal                            is critical for guiding the learned quality bases to maintain
joint dependencies.                                                                     diversity and align effectively with score distributions, thereby
   Secondly, employing only a single granularity stream with                            enhancing both correlation and regression accuracy.
SA-MKHO yields suboptimal results. For instance, fine-                                     Finally, we analyze the impact of the number of learnable
grained only and coarse-grained only achieve SRCCs of                                   quality bases in the QPM. Fig. 10 illustrates the performance
0.797 and 0.780 on Hoop, respectively, both significantly                               variations across different base counts for each RG event.
lower than the full model’s 0.879. This indicates that fine-                               The optimal base count varies significantly depending on
grained local details and coarse-grained global structures are                          the event type, reflecting the diverse semantic complexity
complementary, and their synergetic integration provides more                           of different sports. For instance, Ribbon achieves peak per-
comprehensive spatio-temporal representations.                                          formance with a smaller base count of 3 (SRCC ≈ 0.87),
   Finally, the variant without SA-MKHO (retaining both                                 suggesting a more compact semantic space. In contrast, Ball
streams but using fixed kernels) suffers from notable perfor-                           requires a larger basis set, peaking at 8 bases (SRCC ≈ 0.86),
mance degradation. Most strikingly, on Ribbon, the regression                           likely due to the higher complexity and variability of ball-
error R-ℓ2 deteriorates drastically from 1.77 to 5.33. This                             handling techniques. Similarly, Clubs benefits from 4 bases
validates that SA-MKHO is crucial for adaptively capturing                              while Hoop performs best with 5 bases. Notably, performance
spatio-temporal dependencies across varying ranges, thereby                             degrades when using too few or too many bases, indicating the
enhancing the model’s adaptability to complex motion pat-                               importance of matching the quality subspace dimensionality to
IEEE TRANSACTIONS ON CIRCUITS AND SYSTEMS FOR VIDEO TECHNOLOGY, VOL. XX, NO. XX, XX XXXX                                                               13




 clip_25                                                                      clip_22




 clip_12                                                                      clip_38




                  (a) RG (Ribbon): Samples #188 and #014                                       (b) Fis-V (TES): Samples #331 and #151

Fig. 11. Gradient-based clip attribution for four test samples: (a) RG Ribbon and (b) Fis-V TES. Curves show normalized attribution weights; the highest-
weight clip is marked and illustrated with RGB frames and skeletons.




       (a) Instability across Window Lengths             (b) Clubs Instability Heatmap        (c) Clubs #121 (Frames around Top-1 Instability Frame 2070)




      (d) Fis-V Instability Heatmap                                  (e) Fis-V #305 (Frames around Top-1 Instability Frame 3897)

Fig. 12. Frame-level skeleton instability analysis across RG, Fis-V, and FS1000-LS. Panel (a) compares the mean anomalous-window ratio over different
window lengths. Panels (b)–(e) show the instability distributions and representative frames around the highest-instability locations for Clubs and Fis-V.



task complexity. Based on these observations, we adopt event-                     Applying Layer Normalization to Value in QPM further
specific base counts to maximize adaptivity and performance                    increases prediction errors. On RG, R-ℓ2 increases from 1.55
for each subtask.                                                              to 2.11, and on Fis-V, it increases from 1.33 to 2.09; Fis-
   4) Ablation of Additional Design Choices: Table V ana-                      V MSE also increases from 12.30 to 20.26. These results
lyzes the MPHB auxiliary branches, Value Layer Normaliza-                      support the current setting of normalizing only Query and
tion (V-LN) in QPM, and coarse-grained hyperedge connection                    Key: Query/Key normalization regulates attention matching,
strategies. Removing either GTB or CCB reduces the average                     while retaining unnormalized Value avoids further altering
SRCC on RG from 0.870 to 0.819, indicating that both                           its response distribution before feature aggregation, thereby
auxiliary paths contribute positively to the representation. On                preserving the original feature responses.
Fis-V, removing GTB reduces SRCC to 0.713 and increases                           We also analyze the connection density in coarse-grained
MSE to 22.88; removing CCB yields an SRCC of 0.750 and                         hyperedges. The full model progressively reduces connec-
an MSE of 12.93. GTB supplements the temporal context                          tion density with temporal distance, retaining richer group-
through temporal pooling, while CCB maps channels at each                      level connections in adjacent frames and using sparser
temporal–joint position, providing feature transformations at                  corresponding-joint connections in more distant frames. To
a different level from hyperedge-based structural aggregation.                 evaluate this design, we construct two alternatives: w/o DCC
These results show that the two auxiliary features complement                  (Dense Coarse Connections) applies the sparse distant-frame
multi-granularity hypergraph representations.                                  rule to adjacent frames, while w/ DCC applies the dense
IEEE TRANSACTIONS ON CIRCUITS AND SYSTEMS FOR VIDEO TECHNOLOGY, VOL. XX, NO. XX, XX XXXX                                          14



adjacent-frame rule to distant frames. With w/o DCC, average       local temporal windows. When skeleton sequences exhibit sub-
SRCC on RG and Fis-V drops to 0.809 and 0.711, respec-             stantial local fluctuations, cross-frame joint correspondences
tively; with w/ DCC, it drops further to 0.793 and 0.651.          and local body structure are disrupted, reducing the reliability
Both alternatives perform worse than the full model, with a        of the information available for fine-grained spatio-temporal
larger decline when distant frames are made denser. Under          modeling. Therefore, the higher skeleton instability in Fis-V
the current experimental settings, the original design with        may be one factor behind the smaller performance gains of
denser near-neighbor and sparser distant-neighbor connections      H-SynerFlow on this dataset than on RG.
outperforms both uniform strategies, providing further exper-
imental support for this connection density design.                                        V. C ONCLUSION
                                                                      This paper presents H-SynerFlow, a unified spatio-temporal
                                                                   hypergraph framework for long video action quality assess-
E. Visualization and Skeleton Stability Analysis
                                                                   ment. Our key finding is that local fine-grained spatio-
   1) Clip Importance: To examine how H-SynerFlow re-              temporal consistency is critical for long-term AQA. While
sponds to different local action clips when scoring long           global temporal modeling captures long-range dependencies,
sequences, we compute clip-level gradient attribution based on     quality assessment relies on subtle coordination patterns within
the final predicted score. Fig. 11 shows test samples with low     local temporal windows, such as joint synchronization and
prediction errors from RG Ribbon and Fis-V TES. Attribution        rhythmic coherence during critical execution phases.
computation and normalization details are provided in the             Prior work has explored local modeling via temporal convo-
supplementary material.                                            lutions. We further investigate hypergraph structures for this
   As shown in Fig. 11, attribution responses vary clearly         purpose. Through multi-granular hyperedge construction, H-
across temporal positions, with pronounced peaks in some           SynerFlow explicitly models high-order dependencies across
local clips. The figure further shows the RGB frames and           frames and joints within critical time windows. On the RG
corresponding skeletons at the highest-response position of        dataset, our method achieves state-of-the-art performance with
each sample to visualize the corresponding action content.         a Spearman’s correlation of 0.870, demonstrating consistent
The response peaks occur at different temporal positions           improvements across all apparatus events. On Fis-V, we
across samples, indicating that the final quality prediction       achieve the highest TES SRCC among single-modality meth-
is nonuniformly attributed over time and is more strongly          ods while maintaining competitive performance on PCS. The
associated with certain fine-grained action clips.                 relatively weaker ranking performance on PCS may reflect
   2) Skeleton Stability: To further analyze the difference        the limited coverage of performance information in skeleton
in performance gains of skeleton-only H-SynerFlow between          representations. On FS1000, integrating SHS into five different
RG and Fis-V, we measure frame-level instability in the raw        AQA methods yields a higher average SRCC in every case.
skeleton sequences in terms of pose changes, body center and       This further validates the effectiveness of local spatio-temporal
scale changes, and transient missing joints. Metric definitions,   consistency modeling across methods and modality settings.
thresholds, and window settings are provided in the supple-        The skeleton stability analysis shows that Fis-V has more
mentary material.                                                  missing joints, localization errors, and skeleton fluctuations.
   As shown in Fig. 12(a), Fis-V generally has a higher            These factors may make local spatio-temporal relation model-
mean anomalous-window ratio than the RG events across              ing more difficult. Therefore, maintaining stable cross-frame
the evaluated window lengths. The statistics for the FS1000        and cross-joint relation modeling under incomplete or unstable
women’s short program (FS1000-LS) are also reported as an          skeletons is an important direction for future work.
additional reference for the same type of event as Fis-V. For         Limitations. The current approach has two additional limi-
a five-frame window, the anomalous-window ratios are 55.5%         tations. Firstly, hypergraph construction and convolution incur
for Fis-V and 48.6% for FS1000-LS, compared with 37.9%–            high computational costs. Building and maintaining hyperedge
44.2% for the four RG events. Fig. 12(b)–(e) further shows         topology for each temporal window is less efficient than
representative test samples around the frames with the highest     Transformer’s one-pass global attention. Secondly, not all
instability responses for Clubs and Fis-V. The anomalies           temporal segments require fine-grained modeling. In figure
in Clubs mainly involve local missing joints and positional        skating, gliding transitions (position adjustment, speed prepa-
shifts, whereas the high-instability responses in Fis-V are        ration) have minimal impact on scoring and only need coarse-
more densely distributed. Some Fis-V frames also exhibit clear     grained modeling. Key execution phases (take-off, mid-air
subject mismatches, with the estimated skeleton displaced          rotation, and landing stability) determine quality scores and
from the target athlete onto a person in the background. Such      demand fine-grained local modeling. Similarly, in rhythmic
deviations cause the model to capture information unrelated        gymnastics, apparatus handling and rotational control are more
to the target athlete’s action quality. Accordingly, recent AQA    critical than simple movements.
methods have adopted different strategies to increase their           Future directions. We believe combining local fine-grained
focus on the performer and quality-relevant regions [63]–[66].     modeling with global understanding is promising. Adaptive
These instance-level differences are consistent with the overall   mechanisms could identify key segments for hypergraph-based
statistical trend in Fig. 12(a).                                   modeling while using efficient global modeling elsewhere,
   Through its core SHS module, H-SynerFlow explicitly mod-        reducing computational overhead while maintaining perfor-
els cross-frame, cross-joint spatio-temporal relations within      mance. Moreover, enhancing robustness to pose estimation
IEEE TRANSACTIONS ON CIRCUITS AND SYSTEMS FOR VIDEO TECHNOLOGY, VOL. XX, NO. XX, XX XXXX                                                                    15



errors in high-speed scenarios through temporal smoothing,                       [18] Y. Feng, H. You, Z. Zhang, R. Ji, and Y. Gao, “Hypergraph neural
multi-frame refinement, or robust feature aggregation de-                             networks,” AAAI, vol. 33, no. 01, pp. 3558–3565, 2019.
                                                                                 [19] Y. Zhou, T. Xu, C. Wu, X. Wu, and J. Kittler, “Adaptive hyper-graph
serves further investigation. Incorporating domain knowledge                          convolution network for skeleton-based human action recognition with
or multi-modal information (audio, text) to enhance quality                           virtual connections,” in ICCV, Oct. 2025, pp. 12 648–12 658.
representations also merits exploration.                                         [20] Y. Zhu, G. Huang, X. Xu, Y. Ji, and F. Shen, “Selective hypergraph
                                                                                      convolutional networks for skeleton-based action recognition,” in ICMR,
   H-SynerFlow provides an effective solution for long-                               Jun. 2022, pp. 518–526.
term action quality assessment through explicit local spatio-                    [21] L.-A. Zeng et al., “Hybrid dynamic-static context-aware attention net-
temporal consistency modeling. We hope this work will benefit                         work for action assessment in long videos,” in ACM MM, Oct. 2020,
                                                                                      pp. 2526–2534.
future research in long-term AQA.                                                [22] J. Xia et al., “Skating-mixer: Long-term sport audio-visual modeling
                                                                                      with MLPs,” AAAI, vol. 37, no. 3, pp. 2901–2909, 2023.
                        ACKNOWLEDGMENTS                                          [23] W. Yun, M. Qi, F. Peng, and H. Ma, “Semi-supervised teacher-reference-
                                                                                      student architecture for action quality assessment,” in ECCV, 2024, pp.
   This work was partially supported by the National Nat-                             161–178.
ural Science Foundation of China under grant 62001176;                           [24] A. Dadashzadeh, S. Duan, A. Whone, and M. Mirmehdi, “PECoP:
                                                                                      Parameter efficient continual pretraining for action quality assessment,”
the Natural Science Foundation of Fujian Province of China                            in WACV, Jan. 2024, pp. 42–52.
under grant 2026J001761, 2025J01177, 2025J01179; the Japan                       [25] Y.-M. Li, L.-A. Zeng, J.-K. Meng, and W.-S. Zheng, “Continual action
Society for the Promotion of Science (JSPS) KAKENHI under                             assessment via task-consistent score-discriminative feature distribution
Grants JP25K03179.                                                                    modeling,” IEEE Trans. Circuits Syst. Video Technol., vol. 34, no. 10,
                                                                                      pp. 9112–9124, Oct. 2024.
                                                                                 [26] K. Zhou et al., “MAGR: Manifold-aligned graph regularization for
                              R EFERENCES                                             continual action quality assessment,” in ECCV, 2024, pp. 375–392.
                                                                                 [27] A. Majeedi, V. R. Gajjala, S. S. S. N. GNVV, and Y. Li, “RICA2:
 [1] J. Xu, S. Yin, and Y. Peng, “Human-centric fine-grained action quality           Rubric-informed, calibrated assessment of actions,” in ECCV, 2024, pp.
     assessment,” IEEE Trans. Pattern Anal. Mach. Intell., vol. 47, no. 8, pp.        143–161.
     6242–6255, Aug. 2025.                                                       [28] S.-J. Zhang, J.-H. Pan, J. Gao, and W.-S. Zheng, “Semi-supervised action
 [2] J. Liu et al., “Adaptive spatiotemporal graph transformer network for            quality assessment with self-supervised segment feature recovery,” IEEE
     action quality assessment,” IEEE Trans. Circuits Syst. Video Technol.,           Trans. Circuits Syst. Video Technol., vol. 32, no. 9, pp. 6017–6028, Sep.
     vol. 35, no. 7, pp. 6628–6639, Jul. 2025.                                        2022.
 [3] M. Qi, H. Ye, J. Peng, and H. Ma, “Action quality assessment via hi-        [29] H. Jain, G. Harit, and A. Sharma, “Action quality assessment using
     erarchical pose-guided multi-stage contrastive regression,” IEEE Trans.          Siamese network-based deep metric learning,” IEEE Trans. Circuits Syst.
     Image Process., vol. 34, pp. 6461–6474, 2025.                                    Video Technol., vol. 31, no. 6, pp. 2260–2273, Jun. 2021.
 [4] Q. Lei, L. Yao, H. Zhang, and J. Du, “Skeletal spatio-temporal              [30] S. Hochreiter and J. Schmidhuber, “Long short-term memory,” Neural
     decoupling transformer for long-duration action quality assessment,”             Comput., vol. 9, no. 8, pp. 1735–1780, Nov. 1997.
     Knowledge-Based Syst., vol. 330, p. 114672, Nov. 2025.
                                                                                 [31] J. Gao et al., “An asymmetric modeling for action assessment,” in ECCV,
 [5] H. Xu, X. Ke, H. Wu, R. Xu, Y. Li, and W. Guo, “Language-guided
                                                                                      2020, pp. 222–238.
     audio-visual learning for long-term sports assessment,” in CVPR, Jun.
                                                                                 [32] K. Zhou, Y. Ma, H. P. H. Shum, and X. Liang, “Hierarchical graph
     2025, pp. 23 967–23 977.
                                                                                      convolutional networks for action quality assessment,” IEEE Trans.
 [6] K. Zhou, H. P. H. Shum, F. W. B. Li, X. Zhang, and X. Liang,
                                                                                      Circuits Syst. Video Technol., vol. 33, no. 12, pp. 7749–7763, Dec. 2023.
     “PHI: Bridging domain shift in long-term action quality assessment
                                                                                 [33] Z. Luo, Y. Xiao, F. Yang, J. T. Zhou, and Z. Fang, “Rhythmer: Ranking-
     via progressive hierarchical instruction,” IEEE Trans. Image Process.,
     vol. 34, pp. 3718–3732, 2025.                                                    based skill assessment with rhythm-aware transformer,” IEEE Trans.
 [7] L. Dong, W. Wang, Y. Qiao, and X. Sun, “LucidAction: A hierarchical              Circuits Syst. Video Technol., vol. 35, no. 1, pp. 259–272, Jan. 2025.
     and multi-model dataset for comprehensive action quality assessment,”       [34] A. Vaswani et al., “Attention is all you need,” in NeurIPS, 2017, pp.
     in NeurIPS, 2024, pp. 96 468–96 482.                                             5998–6008.
 [8] M. Nekoui, F. O. T. Cruz, and L. Cheng, “EAGLE-Eye: Extreme-pose            [35] A. Gu and T. Dao, “Mamba: Linear-time sequence modeling with
     action grader using detail bird’s-eye view,” in WACV, Jan. 2021, pp.             selective state spaces,” in COLM, 2024, pp. 1–32.
     394–402.                                                                    [36] Y. Ding et al., “2M-AF: A strong multi-modality framework for human
 [9] H. Xu, H. Wu, X. Ke, Y. Li, R. Xu, and W. Guo, “Quality-guided vision-           action quality assessment with self-supervised representation learning,”
     language learning for long-term action quality assessment,” IEEE Trans.          in ACM MM, Oct. 2024, pp. 1564–1572.
     Multimedia, vol. 27, pp. 7326–7339, 2025.                                   [37] H. Xu et al., “Vision-language action knowledge learning for semantic-
[10] F. Wang, Q. Wang, and D. Chen, “From beats to scores: A multi-modal              aware action quality assessment,” in ECCV, 2024, pp. 423–440.
     framework for comprehensive figure skating assessment,” in CVPRW,           [38] J. Xu, S. Yin, G. Zhao, Z. Wang, and Y. Peng, “FineParser: A fine-
     Jun. 2025, pp. 5895–5904.                                                        grained spatio-temporal action parser for human-centric action quality
[11] C. Xu, Y. Fu, B. Zhang, Z. Chen, Y.-G. Jiang, and X. Xue, “Learning              assessment,” in CVPR, Jun. 2024, pp. 14 628–14 637.
     to score figure skating sport videos,” IEEE Trans. Circuits Syst. Video     [39] Y. Bai et al., “Action quality assessment with temporal parsing trans-
     Technol., vol. 30, no. 12, pp. 4578–4590, Dec. 2020.                             former,” in ECCV, 2022, pp. 422–438.
[12] S. Yan, Y. Xiong, and D. Lin, “Spatial temporal graph convolutional         [40] Y. Ji, L. Ye, H. Huang, L. Mao, Y. Zhou, and L. Gao, “Localization-
     networks for skeleton-based action recognition,” in AAAI, 2018, pp.              assisted uncertainty score disentanglement network for action quality
     7444–7452.                                                                       assessment,” in ACM MM, Oct. 2023, pp. 8590–8597.
[13] S. Zhang et al., “LOGO: A long-form video dataset for group action          [41] S.-J. Zhang, J.-H. Pan, J. Gao, and W.-S. Zheng, “Adaptive stage-
     quality assessment,” in CVPR, Jun. 2023, pp. 2405–2414.                          aware assessment skill transfer for skill determination,” IEEE Trans.
[14] F. Wang, Q. Wang, and P. Zhao, “Learning long-range action repre-                Multimedia, vol. 26, pp. 4061–4072, 2024.
     sentation by two-stream mamba pyramid network for figure skating            [42] S. Zahan, G. M. Hassan, and A. Mian, “Learning sparse temporal video
     assessment,” in ACM MM, Oct. 2025, pp. 867–875.                                  mapping for action quality assessment in floor gymnastics,” IEEE Trans.
[15] Z. Du, D. He, X. Wang, and Q. Wang, “Learning semantics-guided                   Instrum. Meas., vol. 73, pp. 1–11, 2024.
     representations for scoring figure skating,” IEEE Trans. Multimedia,        [43] L. Shi, Y. Zhang, J. Cheng, and H. Lu, “Two-stream adaptive graph
     vol. 26, pp. 4987–4997, 2024.                                                    convolutional networks for skeleton-based action recognition,” in CVPR,
[16] J.-H. Pan, J. Gao, and W.-S. Zheng, “Action assessment by joint relation         2019, pp. 12 026–12 035.
     graphs,” in ICCV, Oct. 2019, pp. 6330–6339.                                 [44] H.-G. Chi, M. H. Ha, S. Chi, S. W. Lee, Q. Huang, and K. Ramani,
[17] B. X. B. Yu, Y. Liu, X. Zhang, G. Chen, and K. C. C. Chan, “EGCN:                “InfoGCN: Representation learning for human skeleton-based action
     An ensemble-based learning framework for exploring effective skeleton-           recognition,” in CVPR, Jun. 2022, pp. 20 154–20 164.
     based rehabilitation exercise assessment,” in IJCAI, Jul. 2022, pp. 3681–   [45] J. Xie, Y. Meng, Y. Zhao, A. Nguyen, X. Yang, and Y. Zheng, “Dy-
     3687.                                                                            namic semantic-based spatial–temporal graph convolution network for
IEEE TRANSACTIONS ON CIRCUITS AND SYSTEMS FOR VIDEO TECHNOLOGY, VOL. XX, NO. XX, XX XXXX                                                 16



     skeleton-based human action recognition,” IEEE Trans. Image Process.,           Shaowu Yao received the B.S. degree from the
     vol. 33, pp. 6691–6704, 2024.                                                   Wuhan Institute of Technology, Wuhan, China. He
[46] X. Chen, A. Pang, W. Yang, Y. Ma, L. Xu, and J. Yu, “SportsCap:                 is currently pursuing the M.S. degree with Huaqiao
     Monocular 3D human motion capture and fine-grained understanding in             University, Xiamen, China. His research interests in-
     challenging sports videos,” Int. J. Comput. Vis., vol. 129, no. 10, pp.         clude long-term action quality assessment and video
     2846–2864, Oct. 2021.                                                           understanding.
[47] L. Yao, Q. Lei, H. Zhang, J. Du, and S. Gao, “A contrastive learning
     network for performance metric and assessment of physical rehabilita-
     tion exercises,” IEEE Trans. Neural Syst. Rehabil. Eng., vol. 31, pp.
     3790–3802, 2023.
[48] Q. Lei, H. Li, H. Zhang, J. Du, and S. Gao, “Multi-skeleton structures
     graph convolutional network for action quality assessment in long               Qing Lei (Member, IEEE) received the Ph.D. from
     videos,” Appl. Intell., vol. 53, no. 19, pp. 21 692–21 705, Oct. 2023.          the Cognitive Science Department of Xiamen Uni-
[49] Y. Gao, Y. Feng, S. Ji, and R. Ji, “HGNN+: General hypergraph neural            versity, China. She is currently an associate professor
     networks,” IEEE Trans. Pattern Anal. Mach. Intell., vol. 45, no. 3, pp.         with the College of Computer Science and Tech-
     3181–3199, Mar. 2023.                                                           nology, Huaqiao University, China. Her research
[50] Y. Gao, J. Lu, S. Li, Y. Li, and S. Du, “Hypergraph-based multi-view            interests include human motion analysis and action
     action recognition using event cameras,” IEEE Trans. Pattern Anal.              understanding.
     Mach. Intell., vol. 46, no. 10, pp. 6610–6622, Oct. 2024.
[51] Y. Feng et al., “Hyper-YOLO: When visual object detection meets
     hypergraph computation,” IEEE Trans. Pattern Anal. Mach. Intell.,
     vol. 47, no. 4, pp. 2388–2401, Apr. 2025.
[52] C. Szegedy et al., “Going deeper with convolutions,” in CVPR, 2015,             Hongbo Zhang (Senior Member, IEEE) received the
     pp. 1–9.                                                                        Ph.D. in Computer Science from Xiamen University
[53] X. Yu, Y. Rao, W. Zhao, J. Lu, and J. Zhou, “Group-aware contrastive            in 2013. Currently, he is currently an associate
     regression for action quality assessment,” in ICCV, 2021, pp. 7899–7908.        professor with the College of Computer Science and
[54] A. Xu, L.-A. Zeng, and W.-S. Zheng, “Likert scoring with grade                  Technology, Huaqiao University, China. His research
     decoupling for long-term action assessment,” in CVPR, 2022, pp. 3222–           interests include computer vision and pattern recog-
     3231.                                                                           nition.
[55] B. Zhang, J. Chen, Y. Xu, H. Zhang, X. Yang, and X. Geng, “Auto-
     encoding score distribution regression for action quality assessment,”
     Neural Comput. Appl., vol. 36, no. 2, pp. 929–942, Jan. 2024.
[56] X. Ke, H. Xu, X. Lin, and W. Guo, “Two-path target-aware contrastive            Jixiang Du received the Ph.D. in Pattern Recogni-
     regression for action quality assessment,” Inf. Sci., vol. 664, p. 120347,      tion and Intelligent System from the University of
     Apr. 2024.                                                                      Science and Technology of China (USTC), Hefei,
[57] K. Zhou, J. Li, R. Cai, L. Wang, X. Zhang, and X. Liang, “CoFInAl:              China in 2005. He is currently a professor with
     Enhancing action quality assessment with coarse-to-fine instruction             the College of Computer Science and Technology,
     alignment,” in IJCAI, 2024, pp. 1771–1779.                                      Huaqiao University, China. He is the director of
[58] Z. Cao, G. Hidalgo, T. Simon, S.-E. Wei, and Y. Sheikh, “OpenPose:              Fujian Key Laboratory of Big Data Intelligence
     Realtime multi-person 2D pose estimation using part affinity fields,”           and Security. His current research interests mainly
     IEEE Trans. Pattern Anal. Mach. Intell., vol. 43, no. 1, pp. 172–186,           include pattern recognition and machine learning.
     Jan. 2021.
[59] J. Carreira and A. Zisserman, “Quo vadis, action recognition? A new
     model and the kinetics dataset,” in CVPR, 2017, pp. 4724–4733.                  Jin Gou (Senior Member, IEEE) received the Ph.D.
[60] Y. Xu, J. Zhang, Q. Zhang, and D. Tao, “ViTPose: Simple vision                  degree in computer science and technology from
     transformer baselines for human pose estimation,” in NeurIPS, 2022,             Zhejiang University, China, in 2006. He is currently
     pp. 38 571–38 584.                                                              a professor with Huaqiao University, Xiamen, China.
[61] H. Li, Q. Lei, H. Zhang, J. Du, and S. Gao, “Skeleton-based deep pose           His main research interests include knowledge fu-
     feature learning for action quality assessment on figure skating videos,”       sion and artificial intelligence.
     J. Vis. Commun. Image Represent., vol. 89, p. 103625, Nov. 2022.
[62] L.-A. Zeng and W.-S. Zheng, “Multimodal action quality assessment,”
     IEEE Trans. Image Process., vol. 33, pp. 1600–1613, 2024.
[63] K. Gedamu, Y. Ji, Y. Yang, J. Shao, and H. T. Shen, “Self-supervised
     sub-action parsing network for semi-supervised action quality assess-
     ment,” IEEE Trans. Image Process., vol. 33, pp. 6057–6070, 2024.                Shangce Gao (Senior Member, IEEE) received his
[64] X. Zhang, H. Feng, M. S. Hossain, Y. Chen, H. Wang, and Y. Yin,                 Ph.D. degree in Innovative Life Science from the
     “Scaled background swap: Video augmentation for action quality as-              University of Toyama, Toyama, Japan, in 2011. He is
     sessment with background debiasing,” ACM Trans. Multimedia Comput.,             currently a Professor with the Faculty of Engineering
     Commun., Appl., vol. 21, no. 8, pp. 1–18, 2025.                                 at the University of Toyama. His research interests
[65] T. Moodley and D. T. van der Haar, “I3D-AE-LSTM: A 2-stream                     focus on brain-inspired neural networks and their
     autoencoder for action quality assessment using a newly created cricket         applications in medical diagnosis and drug discov-
     batsman video dataset,” in WACV, 2025, pp. 5470–5478.                           ery. He serves as an Associate Editor for several
[66] R. Han, K. Zhou, A. Atapour-Abarghouei, X. Liang, and H. P. H. Shum,            international journals, including IEEE Transactions
     “FineCausal: A causal-based framework for interpretable fine-grained            on Neural Networks and Learning Systems and the
     action quality assessment,” in CVPRW, Jun. 2025, pp. 6008–6017.                 IEEE/CAA Journal of Automatica Sinica.
