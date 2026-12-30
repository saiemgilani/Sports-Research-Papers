<!-- source: library/preprints/arXiv/2026/2026 - Capturing Uncertainty in Human Motion for Representation Learning in Soccer - Xu et al.pdf -->
<!-- item: https://arxiv.org/abs/2608.11203 -->
<!-- authors: Yizhou Xu; Lars Bretzner; Tiesheng Wang; Atsuto Maki -->
<!-- machine conversion from the stored PDF via pdftotext, 2026-12-30; equations, tables and figures are NOT preserved - consult the PDF for those -->

# Capturing Uncertainty in Human Motion for Representation Learning in Soccer

                                         Capturing Uncertainty in Human Motion for Representation Learning in Soccer

                                                                   Yizhou Xu1,2 Lars Bretzner2 Tiesheng Wang2 Atsuto Maki1
                                                                     1
                                                                       KTH Royal Institute of Technology 2 EA Sports TRACAB *
                                                                        1                                            2
                                                                            {yizhoux,atsuto}@kth.se                      {lbretzner,tiewang}@ea.com



                                                                      Abstract
                                                                                                                                                              Continuous              Predicted Motion
                                                                                                                                                                Motion
                                         This paper presents a self-supervised representation learn-                                                           Learning
                                                                                                                                                                                           Motion
                                         ing framework for understanding 3D skeleton-based human                                                         Discrete Motion
                                                                                                                                                                                          Predictor
                                                                                                                                                          Distribution
                                         motion in soccer, using future motion prediction as the learn-                                                     Learning                      Discrete
                                         ing objective. Since human motion is inherently uncertain,                                                                                      Motion Code
arXiv:2608.11203v1 [cs.CV] 11 Aug 2026




                                         accounting for multiple plausible futures is essential for cap-                                                                                  Predictor

                                         turing the underlying motion dynamics and learning effective                                               Data-derived Predicted
                                         representations. To this end, we introduce a conditioning                          Observed Motion         Motion Label Distribution
                                         module for motion prediction that models a probabilistic
                                         distribution over discretized future motions in 3D Euclidean                                                                                          Learned
                                                                                                                                              Future Motion                                 Representation
                                         space, learning multimodality with explicit supervision from
                                         future trajectories. Experiments on large-scale soccer player                                                   Graph Neural Network
                                                                                                                           Step 1: Self-supervised Learning
                                         tracking data show that our approach substantially improves
                                         motion prediction accuracy. Moreover, the learned represen-                                                             Action Recognition
                                                                                                                                                                               Jogging
                                                                                                                                                                                            Event Spotting

                                         tations effectively transfer to multiple soccer downstream                                                                            Walking
                                                                                                                                                                               Running


                                         applications, demonstrating strong cross-task generalization.                                                                                          Event Occurence



                                                                                                                                                              Step 2: Adapting for Downstream Tasks


                                                                                                                          Figure 1. Overview of our self-supervised framework for human
                                                                                                                          motion representation learning. We introduce a conditioning mod-
                                         1. Introduction                                                                  ule for motion prediction that learns a discrete distribution over
                                                                                                                          future motions, enabling representations to capture uncertainty and
                                         Human motion understanding is a fundamental problem in
                                                                                                                          adapt effectively to downstream tasks.
                                         computer vision, where 3D skeleton data is widely used due
                                         to its robustness to environmental variations and lightweight
                                                                                                                          benchmarks for different tasks [47, 57, 65]. As a result, prac-
                                         representation. In recent years, skeletal representations have
                                                                                                                          titioners often have to maintain separate models for different
                                         demonstrated strong performance in tasks such as motion
                                                                                                                          tasks, complicating deployment.
                                         prediction [45, 48, 49] and action recognition [10, 59, 74],
                                         enabling applications in human-robot interaction [21, 34],                           To bridge these gaps, we study self-supervised represen-
                                         autonomous driving [54], and sports analytics [27, 77].                          tation learning from unlabeled 3D skeleton tracking data in
                                                                                                                          soccer, using motion prediction as the learning objective.
                                             Despite their effectiveness, skeleton-based methods still
                                                                                                                          Soccer offers a challenging yet well-suited setup for our
                                         face notable challenges in practical applications. Most exist-
                                                                                                                          purpose. Compared with lab environments, soccer player
                                         ing approaches rely on lab-captured data, whereas real-world
                                                                                                                          motions are faster, more diverse, and inherently multimodal.
                                         motions are often more diverse and less constrained. In ad-
                                                                                                                          Soccer applications require multiple downstream tasks, such
                                         dition, real-world systems often require a unified pipeline
                                                                                                                          as action recognition and event detection. Moreover, a con-
                                         for multiple motion understanding tasks. Although recent
                                                                                                                          sistent skeleton definition can be used across tasks, making
                                         work has begun to explore shared skeleton representations
                                                                                                                          soccer a compelling domain for representation learning.
                                         transferable across tasks [76], most existing research remains
                                         task-specific due to variations in skeleton definitions across                       Motion prediction forecasts future pose sequences from
                                                                                                                          historical observations, using future motion as supervision
                                             * This work was conducted as academic research at KTH Royal Institute        without requiring manual annotations. It has been widely
                                         of Technology in collaboration with Electronic Arts.                             studied with recent approaches typically based on graph con-


                                                                                                                     1

volutional networks (GCNs) [15, 45, 48]. However, existing           2. Related Work
methods primarily prioritize prediction accuracy, leaving the
potential of motion prediction as a self-supervised objective        2.1. Human Motion Prediction
for representation learning underexplored.
                                                                     Human motion prediction aims to forecast future motion
    Using motion prediction as a self-supervised objective in-       from observations. Early approaches modeled temporal dy-
troduces two key challenges. Motion prediction is commonly           namics with recurrent neural networks (RNNs) [13, 17, 20,
formulated as a regression task, assuming a deterministic            28, 53] or convolutional neural networks (CNNs) [6, 37].
future given the observations. However, human motion is              More recent methods represent motion as a dynamic graph
inherently stochastic and multimodal, making uncertainty             and employ GCNs [15, 38–40, 45, 48, 49, 60, 67] to capture
modeling essential for learning representations that encode          structured inter-joint relationships. Multilayer perceptron
the underlying dynamics of human motion. In addition, ex-            (MLP)-based approaches have also been explored, including
isting models typically process the entire sequence without          pure feedforward architectures [25] and methods incorpo-
frame-level supervision, which may limit their effectiveness         rating physics-inspired priors [67, 68, 71]. Despite their
for frame-level downstream tasks.                                    success, most existing methods treat motion prediction as
    To address these challenges, we propose learning a dis-          deterministic regression, emphasizing mean prediction accu-
crete distribution over possible future motion modes, as             racy rather than modeling distributions over possible futures.
illustrated in Figure 1. Specifically, we introduce a codebook           Another line of work focuses on diverse human mo-
that discretizes future motions at a fixed prediction horizon        tion prediction, aiming to generate multiple plausible fu-
in 3D Euclidean space, mapping each ground-truth motion              tures from a single observation. Most approaches ad-
to a discrete code that provides explicit supervision for dis-       dress this using generative models, including generative
tribution learning. This supervision is crucial for stable and       adversarial networks (GANs) [4, 35], variational autoen-
efficient distribution learning and prevents mode collapse           coders (VAEs) [7, 75], and diffusion- and flow-based models
in the codebook. By predicting probabilities rather than a           [3, 9, 14, 46, 55, 62]. In these methods, diversity is typi-
single outcome, the model can capture multiple plausible fu-         cally achieved by sampling from a continuous latent distri-
tures and avoid producing an average motion. Furthermore,            bution, often Gaussian. While various sampling strategies
we introduce frame-level supervision for motion prediction,          have been proposed to improve diversity and prediction qual-
requiring motion predictions at each frame rather than only          ity [2, 16, 26, 32, 50, 73, 78], these methods primarily focus
at the end of a sequence. This design provides dense supervi-        on generating diverse samples rather than learning a condi-
sion throughout the sequence, which enables more efficient           tional probability distribution over future modes, which is
learning and is essential for learning frame-wise representa-        essential for capturing multimodal motion dynamics. More-
tions needed by frame-level downstream tasks.                        over, diffusion- and flow-based methods are typically opti-
   We evaluate our approach on two soccer player motion              mized for generation and lack a standardized latent repre-
datasets: the WorldPose dataset from the FIFA World Cup              sentation that can be readily used for downstream tasks. In
2022 [30] and a proprietary dataset. Results show that learn-        contrast, our approach explicitly learns a reusable represen-
ing a discrete future motion distribution significantly im-          tation and models the distribution of future motion, enabling
proves motion prediction performance. We further fine-tune           learned representations to account for multimodality.
the pre-trained model on two downstream tasks with differ-
ent temporal granularities: sequence-level action recognition
and frame-level shot spotting. Across both tasks, the learned        2.2. Skeleton-based Action Recognition
representations yield consistent performance gains, indicat-
                                                                     Skeleton-based action recognition is a well-studied prob-
ing effective generalization to diverse applications.
                                                                     lem in human motion understanding [42, 57, 59, 66, 74],
   In summary, our contributions are as follows:                     with supervised GCN-based models achieving strong per-
                                                                     formance [10, 11, 36, 41, 43, 84]. Although some works
• We propose a self-supervised framework for learning hu-            explore unsupervised learning to reduce dependence on la-
  man motion representations in soccer, using frame-level            beled data [1, 18, 24, 31, 51, 52, 63, 69, 81], they typically
  motion prediction as the learning objective;                       rely on datasets designed for classification and treat them as
• We introduce discrete future distribution learning to model        unlabeled data during training, which limits data scale and
  uncertainty in motion prediction, which enriches the               motion diversity. In contrast, large-scale unlabeled data is
  learned motion representations;                                    readily accessible in soccer through player tracking, while
• We demonstrate on real-world soccer datasets that the pro-         annotations are scarce. We therefore adopt motion prediction
  posed approach significantly improves motion prediction            for self-supervised learning and adapt the learned represen-
  and generalizes to diverse downstream tasks.                       tations for action recognition as a downstream task.


                                                                 2

2.3. Discrete Latent Modeling of Skeleton Motion                         node connections, where all joints in a frame are connected
                                                                         to the player node. All temporal connections are directed
Discrete latent representations for skeleton motion have been
                                                                         from past to future to prevent future information leakage.
explored mainly in the context of text-to-motion generation
                                                                         In particular, each player node is temporally connected to
[8, 12, 22, 23, 29, 33, 82, 83]. These works typically learn a
                                                                         player nodes at all future frames. With this design, any
discrete codebook in the latent space using reconstruction-
                                                                         two nodes in the graph are separated by at most three hops,
based objectives such as VQ-VAE [64], where discretization
                                                                         enabling efficient information flow across space and time.
serves to bridge continuous motion with discrete language
                                                                         Node and Edge Features. Each node feature encodes the
tokens. While effective for motion generation, such code-
                                                                         3D coordinates of the joint together with a learnable joint-
books are learned without explicit supervision, making them
                                                                         type embedding. Each edge is similarly associated with a
weakly constrained and prone to collapse or under-utilization.
                                                                         feature that encodes its connection type (e.g., skeletal or
A small number of works sample from a discrete latent space
                                                                         temporal connection) and the geometric distance between
for motion prediction [56, 72], but in the absence of explicit
                                                                         the connected nodes. These features provide the input repre-
supervision, these methods suffer from similar limitations.
                                                                         sentations for graph-based message passing. Details of the
In contrast, our approach learns a discrete distribution in 3D
                                                                         node and edge features are provided in Appendix A.
motion space, using future motion as explicit supervision,
resulting in more stable and reliable representations.                   3.2.2. Graph Transformer Network
                                                                         To capture spatio-temporal dependencies in the constructed
3. Method                                                                graph, we use a Graph Transformer Network (GTN) as a
In this section, we present our self-supervised learning frame-          graph neural network (GNN) backbone for representation
work for skeleton-based motion understanding. We first for-              learning. GTN adopts modern transformer components into
mulate the problem in Section 3.1, then describe the graph-              graph message passing. The causal graph structure ensures
based modeling backbone in Section 3.2, the proposed dis-                that the node representations produced by GTN encode only
crete distribution learning (DDL) framework in Section 3.3,              past information, making them well-suited for frame-level
and its adaptation to downstream tasks in Section 3.4.                   motion prediction. Implementation details of GTN are pro-
                                                                         vided in Appendix B.
3.1. Problem Formulation                                                 GTN for Motion Prediction. GTN outputs a node repre-
We learn human motion representations using frame-level                  sentation for each joint per frame, which is used to predict
motion prediction as a self-supervised objective. Given an               future motions of this joint over the next T frames via a
observed motion sequence of N frames, X1:N = {xt }N                      shared linear projection. The model is trained with a motion
                                                             t=1 ,
where xt ∈ RJ×3 denotes a human pose represented by                      prediction loss Lmotion , defined as the mean squared error
the 3D coordinates of J joints, the model predicts future                (MSE) between the predicted and ground-truth motion. See
motion at each observed frame t. Specifically, for each                  Appendix B.2 for the formal formulation.
t ∈ {1, . . . , N }, the model predicts the next T future frames         3.3. DDL for Future Motion
X̂t+1:t+T from the observed prefix X1:t , supervised by the
ground-truth sequence Xt+1:t+T .                                         To model uncertainty in motion prediction, we introduce a
                                                                         future motion codebook that discretizes the 3D future motion
3.2. Graph Modeling of Skeletal Motion                                   space. This enables the model to learn a discrete distribution
                                                                         over future motion codes, which subsequently conditions the
3.2.1. Spatio-temporal Graph Construction
                                                                         final motion prediction. We describe the codebook construc-
Given a skeletal motion sequence X1:N , we represent it as               tion in Section 3.3.1, and the discrete distribution learning
a spatio-temporal graph with the joints as nodes and edges               (DDL) mechanism in Section 3.3.2.
capturing the natural human body structure and its temporal
dynamics. Specifically, each node corresponds to a joint at a            3.3.1. Codebook Construction
specific frame. To support frame-level tasks, we introduce               We introduce a future motion codebook to enable distribu-
an abstract player node at each frame, which is connected to             tion learning over possible future motions. The codebook
all joints in that frame to aggregate joint-level information            defines a deterministic mapping from continuous motion to
into a frame-level representation.                                       a finite set of discrete codes, allowing the model to predict a
    Edges are constructed to capture the skeletal structure              categorical distribution over the codes. Specifically, we dis-
and temporal evolution, with directed edges enforcing tem-               cretize the joint-level 3D motion space at a fixed future offset
poral causality to support frame-level learning. Specifically,           of tf frames and keep the codebook unchanged thereafter to
the edges include (a) semantic skeletal connections (bones)              ensure stable learning. During training, ground-truth future
within a frame; (b) temporal connections linking the same                motions are mapped to their corresponding codes to serve as
joints across consecutive frames by directed edges; (c) player           supervision signals, enabling self-supervised learning of the


                                                                     3

                                                                               Bind weights


                                                                                         Shared Future Motion Codebook

                                                                                                                                        Represent joint-level motion
                                                                                                                                        in 3D motion space

                                                                 Linear
                                                MLP
                                                                Projection
                                                                                                           Look up
                                                                                                                                       Partition the 3D motion space
              Observed Motion                                                                                                          via a balanced KD Tree
                                                                     Node-wise
                                                                    Distributions                                                    Motion Codebook Construction


                    Graph Construction                                                sample (train)
                                                                                      argmax (inference)


                                                                                                                                               MLP

                                                                                                                                                             Motion
             Input Graph         GTN     Node Representations                                                        Concatenation                          Prediction



Figure 2. Overview of our discrete distribution learning approach. For each node representation produced by the Graph Transformer
Network (GTN), the model predicts a categorical distribution over a shared motion codebook, which is constructed by discretizing the
joint-level 3D motion space. A code is then sampled from this distribution (argmax during inference), and its embedding is concatenated
with the node representation for final motion prediction.

future motion distribution. Since discretization is performed                                 tions. As shown in Figure 2, given GTN-produced node
at the joint level with each code representing a 3D joint dis-                                representations, the model infers a distribution over motion
placement, a skeleton motion with J joints is encoded by                                      codes and samples a code accordingly. The corresponding
J motion codes. Given a codebook of size K, this yields a                                     code embedding is then fused with the node representation
combinatorial space of size K J for each skeleton motion,                                     for final motion prediction. Note that using the code embed-
enabling expressive modeling of skeleton dynamics.                                            ding alone for motion prediction would discard fine-grained
    To ensure balanced code utilization, we employ a bal-                                     continuous motion information due to discretization, which
anced k-dimensional tree (KD-tree) to partition the 3D mo-                                    can be detrimental for accurate motion prediction. Therefore,
tion space into K regions. As shown in Figure 2 on the                                        we use the code embedding as a conditioning signal rather
right side, we first collect motion samples from the training                                 than a standalone representation. To prevent code embedding
set to represent the 3D motion space, where each sample                                       collapse, we tie the code embedding matrix to the projec-
corresponds to a 3D displacement of a joint at the tf -th                                     tion layer used for code classification. This weight sharing
frame. Starting from all samples as a single region, the algo-                                enforces embedding separation, since identical embeddings
rithm recursively selects the most populated region, splits it                                would prevent correct classification of motion codes.
along the dimension with the largest variance at the median,                                     Formally, for a node u, let the node representation pro-
                                                                                                                                 (L)
and repeats this process until K regions are obtained. This                                   duced by the L-layer GTN be hu ∈ Rd . The code em-
procedure produces a set of regions with comparable sam-                                      bedding matrix is E = {eck }k=1 ∈ RK×d , where each
                                                                                                                               K

ple counts, where each region defines a motion code. Full                                     eck ∈ Rd is the embedding of code ck . The probability
algorithmic details are provided in Appendix C.                                               distribution over the codebook is predicted by
    By splitting along directions with the highest variation
                                                                                                       pu = softmax proj MLPcode (h(L)
                                                                                                                                              
while enforcing balanced partitions, the KD-tree captures                                                                                u ) /τ ,       (1)
the structure of the motion distribution and yields motion                                    where proj(·) is a linear projection from Rd to RK , with its
codes with near-uniform usage frequency, which is crucial                                     weights tied to the code embedding matrix E. MLPcode is a
for effective distribution learning. The resulting codebook                                   two-layer MLP mapping from Rd to Rd , with GELU activa-
provides an efficient mapping from continuous motions to                                      tion and hidden dimension d. τ is a temperature controlling
discrete codes via tree traversal, enabling stable supervision                                the distribution sharpness. We use τ = 1 for training.
with minimal additional costs during training.                                                   A motion code cu is then sampled from pu during train-
                                                                                              ing, whereas during inference we select the most probable
3.3.2. DDL for Motion Prediction                                                              code. The selected code embedding ecu ∈ Rd is subse-
                                                                                                                                           (L)
DDL captures future motion uncertainty by predicting a cat-                                   quently fused with the node representation hu via concate-
egorical distribution over the motion codebook. The final                                     nation followed by an MLP:
motion predictor is then conditioned on a code sampled from                                                                               
this distribution, enabling uncertainty-aware motion predic-                                                hfused
                                                                                                             u     = MLPfuse [h(L)u ∥ ecu ] ,          (2)


                                                                                     4

                         Table 1. Motion prediction results. We report MPJPE from 80 ms to 1000 ms; lower is better.

                                    MPJPE (mm) ↓ on WorldPose                                            MPJPE (mm) ↓ on ProSoccer
Model
                 80ms    160ms   320ms   400ms   560ms    720ms    880ms    1000ms    80ms    160ms   320ms   400ms   560ms    720ms    880ms    1000ms
Zero             200.4   397.3   784.6   976.5   1356.5   1734.4   2109.4   2387.2    148.1   297.4   587.9   731.1   1015.0   1296.9   1576.5   1783.5
LTD [48]         19.0    39.3    72.5    89.2    142.2    217.6    328.3    436.0     15.7    28.7    54.7    68.0    102.6    148.4    209.4    267.1
HisRep [49]      18.7    39.1    72.0    88.6    132.9    195.3    287.4    376.3     15.3    28.3    54.1    67.4    100.2    143.7    202.2    257.4
MSR-GCN [15]     23.7    46.5    81.3    100.3   161.2    238.5    351.5    459.4     24.9    43.6    76.6    94.6    144.2    205.0    289.9    362.9
PGBIG [45]       17.3    37.8    69.0    85.6    135.1    202.7    305.6    405.8     17.8    34.1    64.7    80.7    121.6    170.7    238.2    300.9
SiMLPe [25]      19.7    43.7    83.5    103.5   158.2    232.7    341.2    445.5     17.7    34.3    66.6    83.4    124.7    176.7    245.0    308.7
GCNext [67]      18.5    41.3    77.5    95.4    142.7    211.1    308.2    403.2     18.8    37.0    71.2    88.6    130.8    184.3    253.8    317.8
GTN (ours)       16.3    34.1    62.9    77.8    118.6    176.7    261.1    344.7     15.2    27.8    53.2    66.4    99.0     141.8    199.6    254.7
GTN+DDL (ours)   15.6    32.5    61.0    76.2    115.9    173.4    256.7    338.6     13.8    24.4    49.2    62.3    94.5     136.6    193.5    247.7



where MLPfuse is a two-layer MLP from Rd to Rd with                             frame, producing a confidence score in [0, 1]. The model is
GELU activation and hidden dimension d.                                         trained with binary cross-entropy loss. During inference, the
   A learnable projection Wp : Rd → RT ×3 is then used to                       model outputs frame-wise confidence scores and identifies
predict joint-level motion for node u from the fused repre-                     the shooting frame as the temporal peak, applying a threshold
sentation hfused
            u    :                                                              to confirm shot presence.

                 m̂u,1:T = Wp hfused
                               u     ∈ RT ×3 .                      (3)         4. Experiments
Training Objective. Given the ground-truth future motion                        4.1. Motion Prediction
at the tf -th frame, we obtain the corresponding motion code                    Data. We evaluate motion prediction performance on two
via KD-tree traversal and use it as supervision. Code predic-                   soccer player tracking datasets, with all data interpolated to
tion is treated as a classification task and optimized using                    25 Hz. The observation window N is 50 frames, and the
a standard cross-entropy loss Lcode . The overall training                      prediction horizon T is 10 frames. WorldPose [30] contains
objective combines the motion loss Lmotion and the code                         approximately 11.4 hours of player tracking data from 8
loss Lcode with a coefficient α controlling the contribution                    matches of the 2022 FIFA World Cup. Although introduced
of the DDL objective:                                                           for pose estimation, we repurpose its ground-truth anno-
                                                                                tations for motion prediction. We hold out the BRA-KOR
                   L = Lmotion + α Lcode .                          (4)         match for evaluation and use the remaining matches for train-
                                                                                ing, resulting in 9.5 hours of training data and 1.9 hours of
3.4. Adaptation to Downstream Tasks                                             test data. ProSoccer is a proprietary dataset composed of
Our model is straightforwardly adaptable to downstream                          commercial soccer player tracking data, with a substantially
tasks. Given the learned representations, we perform task-                      larger scale than WorldPose.
specific adaptation by attaching a lightweight prediction head                  Experimental Details. We construct the future motion
and fine-tuning the network using only the GTN backbone,                        codebook by discretizing the motion at the 5th (tf = 5)
without the DDL module. DDL is used solely during pre-                          prediction step. We use dataset-specific configurations and
training to enhance representation quality, and is not required                 training setups, with full details provided in Appendix D.1.
for adaptation. We demonstrate this transferability on two                      Metric. We evaluate motion prediction performance using
downstream tasks: action recognition and shot spotting.                         Mean Per Joint Position Error (MPJPE), computed as the
Action Recognition. Action recognition is a sequence-                           average Euclidean distance between predicted and ground-
level classification task. We fine-tune the model by adding a                   truth joint positions (lower is better). Results are reported
linear classification head on top of the graph representation,                  at prediction horizons from 80 ms to 1000 ms, with longer
obtained by mean-pooling the node representations from the                      horizons predicted autoregressively by the model.
final GTN layer across all nodes in the graph. All parameters                   Baselines. We compare our method with six representa-
are optimized using standard cross-entropy loss.                                tive prior motion prediction approaches: LTD [48], His-
Shot Spotting. Shot spotting aims to temporally localize                        Rep [49], MSR-GCN [15], PGBIG [45], SiMLPe [25], and
the frame at which a shot occurs within a motion sequence,                      GCNext [67]. We additionally include a naive baseline Zero
or determine that no shot is present. We formulate it as                        that repeats the last observed frame. Details of motion pre-
a frame-level prediction task, where the model predicts a                       diction baselines are provided in Appendix E.1.
confidence score for each frame, indicating the likelihood of                   Motion Prediction Results. Table 1 reports motion pre-
a shot. We fine-tune the model by applying a linear layer with                  diction results on WorldPose and ProSoccer. As shown in
sigmoid activation to the player node representation at each                    the table, the GTN backbone alone outperforms all baseline


                                                                            5

                                Stochastic Motion Prediction ( = 1.0)                                                                         Stochastic Motion Prediction ( = 10.0)

     -2.0s    -1.2s     -0.4s      0s    1s    2s      3s   4s   0s     1s   2s    3s   4s                        -2.0s      -1.2s        -0.4s    0s     1s    2s       3s   4s      0s    1s     2s   3s    4s
             Past (s)                         GT (s)                     Samples (s)                                        Past (s)                           GT (s)                        Samples (s)




                                        (a) τ = 1.0                                                                                                     (b) τ = 10.0

Figure 3. Stochastic motion predictions. Ten motion samples are predicted at temperatures (a) τ = 1 and (b) τ = 10. Gray denotes the input
sequence, green the ground truth, and red the predictions; color gradients indicate temporal progression.


                                                                                                          600 Time Horizon                        Hisrep
methods on both datasets, demonstrating its effectiveness for
modeling soccer player motion. Incorporating discrete dis-                                                         80ms                           GTN+DDL
                                                                                                          500      320ms
tribution learning (DDL) further improves performance over                                                         560ms
                                                                                                                   1000ms




                                                                                                 MPJPE (mm)
the GTN backbone by a clear margin for both short-term and                                                400
long-term predictions, highlighting the benefit of explicitly                                             300
modeling future motion uncertainty. Although the codebook                                                 200
is constructed using motion at the 5th future frame (200 ms
                                                                                                          100
at 25 Hz), the performance improvement extends beyond the
direct prediction window of 10 frames (400 ms) under autore-                                                  0
                                                                                                                  5

                                                                                                                              0

                                                                                                                                      5

                                                                                                                                              0

                                                                                                                                                       5

                                                                                                                                                                   0

                                                                                                                                                                             5

                                                                                                                                                                                       0

                                                                                                                                                                                               5

                                                                                                                                                                                                        0
gressive evaluation. This indicates that DDL improves the                                                     -0.

                                                                                                                          -1.

                                                                                                                                  -1.

                                                                                                                                          -2.

                                                                                                                                                   -2.

                                                                                                                                                               -3.

                                                                                                                                                                         -3.

                                                                                                                                                                                   -4.

                                                                                                                                                                                           -4.

                                                                                                                                                                                                    -5.

                                                                                                                                                                                                              -
                                                                                                                                                                                                             5.0
                                                                                                          0.0

                                                                                                                      0.5

                                                                                                                              1.0

                                                                                                                                       1.5

                                                                                                                                                  2.0

                                                                                                                                                          2.5

                                                                                                                                                                        3.0

                                                                                                                                                                              3.5

                                                                                                                                                                                       4.0

                                                                                                                                                                                                 4.5
overall quality of the learned motion representation, rather                                                                                      Motion Speed Range (m/s)
than biasing the model toward a specific temporal horizon.
                                                                                                   Figure 4. Motion prediction performance across different motion
Qualitative Diverse Motion Prediction Results. To ex-                                              speeds on WorldPose. We compare the GTN trained with DDL
amine the learned distribution, we sample joint motion codes                                       (solid) against HisRep (dashed).
from the learned distribution pu (Equation 1) to enable
stochastic motion prediction at inference. Given a 2-second                                        contrast, our GTN+DDL exhibits more robust performance
input (50 frames), we generate 10 future motions of 4 sec-                                         as speed increases, with significantly slower error growth.
onds (100 frames) and visualize them in Figure 3 with two                                          As a result, our approach outperforms HisRep by an increas-
different temperatures. At τ = 1 (Figure 3a), the predictions                                      ing margin in high-speed scenarios, demonstrating strong
exhibit some diversity, but remain concentrated around dom-                                        robustness to fast motions. We observe a similar trend on
inant modes. Increasing τ to 10 (Figure 3b) produces more                                          ProSoccer in Appendix H and further show that GTN plays
diverse samples, some of which are closer to the ground truth.                                     an important role in the robustness to high-speed motion,
This indicates that the learned codebook captures multimodal                                       with DDL providing consistent gains.
structure and uncertainty, though the prediction-only training
objective leads to a sharp distribution. Simply increasing                                         4.2. Downstream Tasks
the temperature can reveal the learned latent multimodality                                        4.2.1. Action Recognition
without retraining. We provide a further quantitative evalu-                                       Data. We evaluate the learned motion representations on
ation showing this effect in Appendix I. Nevertheless, our                                         two action recognition benchmarks. WorldPoseAR is an 8-
goal is representation learning rather than diverse motion                                         class soccer action recognition benchmark we constructed
generation. This experiment serves only as a qualitative                                           from WorldPose [30], containing seven off-ball movement
demonstration of learned uncertainty.                                                              actions and one ball-kicking action. SoccerAR is an in-house
Motion Prediction across Different Speeds. To evaluate                                             benchmark with 35 action classes, covering both on-ball and
robustness across different speeds, we group the test set by                                       off-ball actions. In both datasets, each sample is a 50-frame
motion speed using 0.5 m/s intervals, ranging from 0-0.5 m/s                                       skeleton sequence with a single label, and the validation and
to above 5 m/s. Figure 4 compares our GTN trained with                                             test sets are class-balanced. Details of the action recognition
DDL against the strongest baseline HisRep on WorldPose,                                            benchmarks are provided in Appendix F.
reporting MPJPE for short-term (80 ms, 320 ms) and long-                                           Experimental Details. We fine-tune the motion prediction
term (560 ms, 1000 ms) horizons. As shown in the figure,                                           pre-trained model for action recognition, with full details
HisRep exhibits lower error at the lowest speed range, but                                         provided in Appendix D.2. We report test-set accuracy as
its error increases rapidly as the motion speed grows. In                                          the mean and standard deviation over three random seeds.


                                                                                             6

Table 2. Action recognition results. “Random” denotes random            Table 3. Shot spotting results. “Random” denotes random initializa-
initialization; “Pre-trained” denotes WorldPose (for WorldPoseAR)       tion; “Pre-trained” denotes ProSoccer pre-trained model weights.
or ProSoccer (for SoccerAR) pre-trained model weights.
                                                                              Model           Initialization           Average-AP ↑
                                        WorldPoseAR    SoccerAR               ST-GCN [74]     Random                   0.8776±0.0070
Model           Initialization
                                         Acc. (%) ↑    Acc. (%) ↑             CTR-GCN [10]    Random                   0.8835±0.0010
ST-GCN [74]     Random                   94.66±0.51    55.81±0.40             BlockGCN [84]   Random                   0.8540±0.0324
CTR-GCN [10]    Random                   92.42±0.44    55.31±0.70             GTN (ours)      Random                   0.8957±0.0022
BlockGCN [84]   Random                   78.96±4.53    57.87±1.16             MAMP [52]       Pre-trained (MAMP)       0.8237±0.0031
GTN (ours)      Random                   87.83±0.36    56.67±0.96             GTN (ours)      Pre-trained (GTN)        0.9242±0.0035
MAMP [52]       Pre-trained (MAMP)       93.17±0.50    59.12±0.18             GTN (ours)      Pre-trained (GTN+DDL)    0.9274±0.0030
GTN (ours)      Pre-trained (GTN)        95.41±0.75    62.70±1.01
GTN (ours)      Pre-trained (GTN+DDL)    96.21±0.29    64.15±0.47
                                                                        Average-AP, following the SoccerNet event spotting pro-
                                                                        tocol [19]. To account for small temporal misalignments, a
Baselines. We compare our approach with three repre-                    prediction is considered correct if it falls within a range of
sentative skeleton-based action recognition methods: ST-                δ frames around the ground-truth shooting frame. For each
GCN [74], CTR-GCN [10], and BlockGCN [84]. We addi-                     δ, we compute Average Precision (δ-AP) as the area under
tionally evaluate a GTN baseline trained from scratch using             the precision-recall curve, and define Average-AP as the
the same architecture as our pre-trained models. To com-                mean δ-AP over δ ∈ {0, 1, . . . , 10}. Details of Average-AP
pare with self-supervised learning approaches, we include               calculation are provided in Appendix G.
MAMP [52]. Details are provided in Appendix E.2.                        Baselines. We use the same baselines as in action recogni-
Results. Table 2 reports action recognition results on                  tion, given the limited prior work on skeleton-based event
WorldPoseAR and SoccerAR. The GTN initialized with                      spotting. We set all GCN temporal strides to 1 to preserve
GTN+DDL pre-trained weights achieves the best perfor-                   sequence length for frame-level prediction. Implementation
mance consistently with 96.21% accuracy on WorldPoseAR                  details are provided in Appendix E.2.
and 64.15% accuracy on SoccerAR, substantially outper-                  Results. Table 3 presents shot spotting results. As shown,
forming all baselines, including the self-supervised learning           our GTN fine-tuned from GTN+DDL pre-trained weights
method MAMP [52]. The same GTN trained from scratch                     achieves the best performance, with an Average-AP of
shows substantially lower performance, indicating the im-               0.9274, significantly outperforming all baselines, includ-
portance of representation learning via motion prediction.              ing the self-supervised learning method MAMP [52]. Its
Pre-training with the plain GTN also performs strongly, but             substantial improvement over the randomly initialized GTN
remains below the DDL pre-trained model. This is consis-                confirms the benefits of representation learning. Together
tent with its lower motion prediction accuracy in Table 1               with the action recognition results, this demonstrates that the
and demonstrates the benefit of DDL pre-trained representa-             learned representations generalize effectively across multiple
tions for downstream tasks. We additionally evaluate motion             downstream tasks. The model initialized from a plain pre-
prediction baselines as pre-training methods for action recog-          trained GTN remains competitive but shows lower perfor-
nition in Appendix J.1, further highlighting the importance             mance, further indicating that DDL helps learn stronger rep-
of our framework for representation learning.                           resentations. We also evaluate motion prediction baselines
                                                                        as pre-training methods for shot spotting in Appendix J.2,
4.2.2. Shot Spotting                                                    further underscoring the importance of our framework for
Data. We evaluate shot spotting on an in-house benchmark,               representation learning beyond motion prediction alone.
where each sample is a 50-frame skeleton motion sequence.
Frame-level annotations are provided for all sequences. For             4.3. Ablation Study
positive samples, the shooting frame is labeled 1, and all              To analyze the contribution of individual design choices, we
other frames are labeled 0, whereas for negative samples,               conduct a series of ablation studies on both WorldPose and
all frames are labeled 0. The dataset includes over 15,000              ProSoccer datasets. Unless otherwise stated, all ablation ex-
samples split into training, validation, and test sets, with            periments follow the same settings as the motion prediction
approximately balanced positive and negative samples.                   experiments, except that we set the batch size to 64.
Experimental Details. We fine-tune the GTN model pre-                   Necessity of Distribution Learning. To disentangle the ef-
trained on ProSoccer for shot spotting using the same settings          fect of DDL from predicting an intermediate target, we com-
as action recognition, except for a batch size of 32. Results           pare our model with a variant that predicts the same future
are reported as the mean and standard deviation over three              motion via regression. As shown in Table 4, on both World-
random seeds.                                                           Pose and ProSoccer, while direct regression improves over a
Metric. We evaluate shot spotting performance using                     plain GTN, DDL achieves a further reduction in MPJPE, in-


                                                                    7

                                                                                                                                                              80ms
                                                                                                                                                              160ms
Table 4. Ablation study on distribution learning. “Reg.” denotes                                                6                                             320ms




                                                                                       MPJPE from Step 5 (mm)
replacing DDL with regression. The metric is MPJPE ↓.                                                                                                         400ms
                                                                                                                4                                             560ms
                                                                                                                                                              720ms
                                                                                                                                                              880ms
milliseconds      80       160     320     400     560     720     880     1000                                 2                                             1000ms
 WorldPose                                                                                                      0
GTN+DDL           15.6     32.5    61.0    76.2    115.9   173.4   256.7   338.6
GTN+Reg.          15.8     33.5    62.2    77.0    116.8   174.4   257.1   338.0
                                                                                                                2
GTN               16.3     34.1    62.9    77.8    118.6   176.7   261.1   344.7                                4
 ProSoccer
                                                                                                                6
GTN+DDL           14.1     24.9    49.6    63.0    95.2    137.1   194.1   248.0                                    1   2   3   4    5      6     7   8   9     10
GTN+Reg.          15.4     28.2    54.2    67.7    101.1   144.8   203.7   259.6                                                    Target Step
GTN               15.4     28.2    54.4    67.9    101.0   144.5   203.4   259.1
                                                                                          Figure 5. Impact of the target step on WorldPose. The plot shows
Table 5. Ablation study on prediction granularity. “w/o frame-level”                      MPJPE changes relative to the default setting (the 5th step), where
uses sequence-level supervision instead; “w/o joint-level” uses a                         positive ∆MPJPE indicates worse performance and negative values
skeleton-level codebook instead. The metric is MPJPE ↓.                                   indicate improvement.

milliseconds        80      160     320     400    560     720     880     1000
 WorldPose
                                                                                         term accuracy. Overall, the 5th step provides a balanced
                                                                                         trade-off between short- and long-term performance. Similar
Full model          15.6    32.5    61.0    76.2   115.9   173.4   256.7   338.6
w/o frame-level     18.6    40.7    78.9    97.9   144.1   212.9   311.3   404.8         trends are observed on ProSoccer (Appendix K.1).
w/o joint-level     16.3    34.0    62.9    78.1   118.4   176.3   260.0   341.6         Further Ablation Studies. We conduct further ablation
 ProSoccer                                                                               studies in Appendix K.2 and find that nonlinear code pre-
Full model          14.1    24.9    49.6    63.0   95.2    137.1   194.1   248.0         diction and weight tying consistently improve performance,
w/o frame-level     16.5    28.9    57.1    72.4   109.5   155.9   219.1   279.1
w/o joint-level     15.6    28.1    53.7    67.3   101.1   145.0   204.9   262.3
                                                                                         while sampling during training has a limited impact. We also
                                                                                         show in Appendix K.3 that performance generally improves
                                                                                         as the codebook size K increases from 16 to 512, while
                                                                                         larger codebooks provide little or no additional benefit.
dicating clear additional gains from modeling a distribution
over future motions.                                                                      5. Conclusion and Future Work
Necessity of Fine-grained Prediction. Our framework
models motion with fine-grained supervision in both time                                 In this work, we exploit motion prediction as a self-
and body structure. Specifically, it predicts future motion                              supervised objective to learn human motion representations
at each frame and represents each skeleton motion using J                                in soccer. To capture the uncertainty in human motion, we
joint-level codes, yielding a discrete motion space of size K J                          propose learning a discrete distribution over future motion.
at each frame. We ablate these designs by replacing frame-                               This is achieved by discretizing the 3D future motion space
level supervision with sequence-level supervision, and by                                into a codebook, enabling self-supervised distribution learn-
replacing joint-level code prediction with a single skeleton-                            ing over possible motion modes. Experiments on soccer
level code supervised by averaged joint motions. As shown                                player tracking data show that our approach significantly
in Table 5, both variants consistently degrade performance,                              improves motion prediction performance and learns repre-
demonstrating the importance of both frame-level supervi-                                sentations that transfer effectively to multiple downstream
sion and joint-level codebook design. We further show in                                 tasks. These findings demonstrate the effectiveness of mo-
Appendix K.4 that frame-level pre-training is crucial for                                tion prediction with discrete distribution learning for repre-
learning representations that transfer effectively to frame-                             sentation learning. Importantly, our model maintains more
level downstream tasks such as shot spotting.                                            stable performance under high-speed motion, highlighting
                                                                                         robustness in fast and highly dynamic scenarios.
Impact of the Target Step. We study the impact of select-
                                                                                            By focusing on individual player motions, our method
ing different future steps as the DDL target. Since the pre-
                                                                                         provides a foundation for learning player-centric motion rep-
diction horizon is 10 frames, we vary the target from the 1st
                                                                                         resentations from large-scale soccer tracking data. Beyond
to the 10th future step. As shown in Figure 5 on WorldPose,
                                                                                         individual kinematics, soccer player motion is also shaped by
using earlier steps (e.g., the 2nd step) improves short-term
                                                                                         interactions with the ball, teammates, opponents, and the sur-
accuracy, yielding lower MPJPE than the default setting (the
                                                                                         rounding game context. Incorporating such factors is a topic
5th step), but degrades long-term performance, with MPJPE
                                                                                         for future extensions to enable comprehensive multi-agent
increasing at horizons beyond 560 ms. Conversely, using
                                                                                         and ball-aware representation learning.
later steps improves long-term prediction at the cost of short-


                                                                                   8

Acknowledgements                                                       [10] Yuxin Chen, Ziqi Zhang, Chunfeng Yuan, Bing Li, Ying
                                                                            Deng, and Weiming Hu. Channel-Wise Topology Refinement
This work was partially supported by the Wallenberg AI, Au-                 Graph Convolution for Skeleton-Based Action Recognition.
tonomous Systems and Software Program (WASP) funded                         In Proceedings of the IEEE/CVF International Conference
by the Knut and Alice Wallenberg Foundation. The compu-                     on Computer Vision (ICCV), pages 13359–13368, 2021. 1, 2,
tations were enabled by the Berzelius resource provided by                  7, 4, 8
the Knut and Alice Wallenberg Foundation at the National               [11] Hyung-gun Chi, Myoung Hoon Ha, Seunggeun Chi,
Supercomputer Centre.                                                       Sang Wan Lee, Qixing Huang, and Karthik Ramani. In-
                                                                            foGCN: Representation Learning for Human Skeleton-Based
                                                                            Action Recognition. In Proceedings of the IEEE/CVF Con-
References
                                                                            ference on Computer Vision and Pattern Recognition (CVPR),
 [1] Mohamed Abdelfattah and Alexandre Alahi. S-JEPA: A                     pages 20186–20196, 2022. 2
     Joint Embedding Predictive Architecture for Skeletal Action       [12] Seunggeun Chi, Hyung Gun Chi, Hengbo Ma, Nakul Agar-
     Recognition. In European Conference on Computer Vision                 wal, Faizan Siddiqui, Karthik Ramani, and Kwonjoon Lee.
     (ECCV), 2024. 2                                                        M2D2M: Multi-Motion Generation from Text with Discrete
 [2] Sadegh Aliakbarian, Fatemeh Sadat Saleh, Mathieu Salz-                 Diffusion Models. In European Conference on Computer
     mann, Lars Petersson, and Stephen Gould. A Stochastic                  Vision (ECCV), pages 18–36, 2024. 3
     Conditioning Scheme for Diverse Human Motion Prediction.          [13] Hsu kuang Chiu, Ehsan Adeli, Borui Wang, De An Huang,
     In Proceedings of the IEEE/CVF Conference on Computer                  and Juan Carlos Niebles. Action-agnostic human pose fore-
     Vision and Pattern Recognition (CVPR), pages 5223–5232,                casting. In Proceedings of the IEEE/CVF Winter Conference
     2020. 2                                                                on Applications of Computer Vision (WACV), pages 1423–
 [3] German Barquero, Sergio Escalera, and Cristina Palmero.                1432, 2019. 2
     BeLFusion: Latent Diffusion for Behavior-Driven Human             [14] Cecilia Curreli, Dominik Muhle, Abhishek Saroha, Zhen-
     Motion Prediction. In Proceedings of the IEEE/CVF Interna-             zhang Ye, Riccardo Marin, and Daniel Cremers. Nonisotropic
     tional Conference on Computer Vision (ICCV), pages 2317–               Gaussian Diffusion for Realistic 3D Human Motion Predic-
     2327, 2023. 2                                                          tion. In Proceedings of the IEEE/CVF Conference on Com-
 [4] Emad Barsoum, John Kender, and Zicheng Liu. HP-GAN:                    puter Vision and Pattern Recognition (CVPR), pages 1871–
     Probabilistic 3D Human Motion Prediction via GAN. In                   1882, 2025. 2
     Proceedings of the IEEE Conference on Computer Vision and         [15] Lingwei Dang, Yongwei Nie, Chengjiang Long, Qing Zhang,
     Pattern Recognition (CVPR) Workshops, pages 1418–1427,                 and Guiqing Li. MSR-GCN: Multi-Scale Residual Graph
     2018. 2                                                                Convolution Networks for Human Motion Prediction. In
 [5] Shaked Brody, Uri Alon, and Eran Yahav. How Attentive are              Proceedings of the IEEE/CVF International Conference on
     Graph Attention Networks? In International Conference on               Computer Vision (ICCV), pages 11467–11476, 2021. 2, 5, 4,
     Learning Representations (ICLR), 2021. 2                               8
 [6] Judith Butepage, Michael J. Black, Danica Kragic, and Hed-        [16] Lingwei Dang, Yongwei Nie, Chengjiang Long, Qing Zhang,
     vig Kjellstrom. Deep Representation Learning for Human                 and Guiqing Li. Diverse Human Motion Prediction via
     Motion Prediction and Classification. In Proceedings of the            Gumbel-Softmax Sampling from an Auxiliary Space. In
     IEEE Conference on Computer Vision and Pattern Recogni-                Proceedings of the 30th ACM International Conference on
     tion (CVPR), pages 6158–6166, 2017. 2                                  Multimedia, pages 5162–5171. Association for Computing
 [7] Yujun Cai, Yiwei Wang, Yiheng Zhu, Tat-Jen Cham, Jianfei               Machinery, Inc, 2022. 2
     Cai, Junsong Yuan, Jun Liu, Chuanxia Zheng, Sijie Yan,            [17] Katerina Fragkiadaki, Sergey Levine, Panna Felsen, and Jiten-
     Henghui Ding, Xiaohui Shen, Ding Liu, and Nadia Magnenat               dra Malik. Recurrent Network Models for Human Dynamics.
     Thalmann. A Unified 3D Human Motion Synthesis Model                    In Proceedings of the IEEE/CVF International Conference
     via Conditional Variational Auto-Encoder. In Proceedings of            on Computer Vision (ICCV), pages 4346–4354, 2015. 2
     the IEEE/CVF International Conference on Computer Vision          [18] Luca Franco, Paolo Mandica, Bharti Munjal, and Fabio
     (ICCV), pages 11645–11655, 2021. 2                                     Galasso.      HYperbolic Self-Paced Learning for Self-
 [8] Changan Chen, Juze Zhang, Shrinidhi K. Lakshmikanth, Yusu              Supervised Skeleton-based Action Representations. In In-
     Fang, Ruizhi Shao, Gordon Wetzstein, Li Fei-Fei, and Ehsan             ternational Conference on Learning Representations (ICLR),
     Adeli. The Language of Motion: Unifying Verbal and Non-                2023. 2
     verbal Language of 3D Human Motion. In Proceedings of             [19] Silvio Giancola, Mohieddine Amine, Tarek Dghaily, and
     the IEEE/CVF Conference on Computer Vision and Pattern                 Bernard Ghanem. SoccerNet: A Scalable Dataset for Action
     Recognition (CVPR), pages 6200–6211, 2025. 3                           Spotting in Soccer Videos. In Proceedings of the IEEE Con-
 [9] Ling-Hao Chen, JiaWei Zhang, Yewen Li, Yiren Pang, Xi-                 ference on Computer Vision and Pattern Recognition (CVPR)
     aobo Xia, and Tongliang Liu. HumanMAC: Masked Motion                   Workshops, pages 1711–1721, 2018. 7, 5
     Completion for Human Motion Prediction. In Proceedings of         [20] Anand Gopalakrishnan, Ankur Mali, Dan Kifer, C Lee Giles,
     the IEEE/CVF International Conference on Computer Vision               and Alexander G Ororbia. A Neural Temporal Model for Hu-
     (ICCV), pages 9544–9555, 2023. 2                                       man Motion Prediction. In Proceedings of the IEEE/CVF Con-


                                                                   9

     ference on Computer Vision and Pattern Recognition (CVPR),               Skeleton-Based Action Learning. In European Conference
     pages 12116–12125, 2019. 2                                               on Computer Vision (ECCV), pages 209–225, 2022. 2
[21] Liang Yan Gui, Kevin Zhang, Yu Xiong Wang, Xiaodan                  [32] Hee Jae Kim and Eshed Ohn-Bar. Motion Diversification
     Liang, José M.F. Moura, and Manuela Veloso. Teaching                     Networks. In Proceedings of the IEEE/CVF Conference on
     Robots to Predict Human Motion. In IEEE International                    Computer Vision and Pattern Recognition (CVPR), pages
     Conference on Intelligent Robots and Systems, pages 562–                 1650–1660, 2024. 2
     567, 2018. 1                                                        [33] Hanyang Kong, Kehong Gong, Dongze Lian, Michael Bi
[22] Chuan Guo, Xinxin Zuo, Sen Wang, and Li Cheng. TM2T:                     Mi, and Xinchao Wang. Priority-Centric Human Motion
     Stochastic and Tokenized Modeling for the Reciprocal Gen-                Generation in Discrete Latent Space. In Proceedings of
     eration of 3D Human Motions and Texts. In European Con-                  the IEEE/CVF International Conference on Computer Vision
     ference on Computer Vision (ECCV), pages 580–597, 2022.                  (ICCV), pages 14806–14816, 2023. 3
     3                                                                   [34] Hema S. Koppula and Ashutosh Saxena. Anticipating Human
[23] Chuan Guo, Yuxuan Mu, Muhammad Gohar Javed, Sen Wang,                    Activities Using Object Affordances for Reactive Robotic Re-
     and Li Cheng. MoMask: Generative Masked Modeling of 3D                   sponse. IEEE Transactions on Pattern Analysis and Machine
     Human Motions. In Proceedings of the IEEE/CVF Conference                 Intelligence, 38(1):14–29, 2016. 1
     on Computer Vision and Pattern Recognition (CVPR), pages            [35] Jogendra Nath Kundu, Maharshi Gor, and R. Venkatesh Babu.
     1900–1910, 2024. 3                                                       BiHMP-GAN: Bidirectional 3D Human Motion Prediction
[24] Tianyu Guo, Hong Liu, Zhan Chen, Mengyuan Liu, Tao                       GAN. In Proceedings of the AAAI Conference on Artificial
     Wang, and Runwei Ding. Contrastive Learning from Ex-                     Intelligence, pages 8553–8560. AAAI Press, 2019. 2
     tremely Augmented Skeleton Sequences for Self-Supervised            [36] Jungho Lee, Minhyeok Lee, Dogyoon Lee, and Sangyoun Lee.
     Action Recognition. In Proceedings of the AAAI Conference                Hierarchically Decomposed Graph Convolutional Networks
     on Artificial Intelligence, pages 762–770, 2022. 2                       for Skeleton-Based Action Recognition. In Proceedings of
[25] Wen Guo, Yuming Du, Xi Shen, Vincent Lepetit, Xavier                     the IEEE/CVF International Conference on Computer Vision
     Alameda-Pineda, and Francesc Moreno-Noguer. Back to                      (ICCV), pages 10444–10453, 2023. 2
     MLP: A Simple Baseline for Human Motion Prediction. In              [37] Chen Li, Zhen Zhang, Wee Sun, Lee Gim, and Hee Lee.
     Proceedings of the IEEE/CVF Winter Conference on Applica-                Convolutional Sequence to Sequence Model for Human Dy-
     tions of Computer Vision (WACV), pages 4809–4819, 2023.                  namics. In Proceedings of the IEEE Conference on Computer
     2, 5, 4, 7, 8                                                            Vision and Pattern Recognition (CVPR), pages 5226–5234,
[26] Reyhaneh Hosseininejad, Megh Shukla, Saeed Saadatnejad,                  2018. 2
     Mathieu Salzmann, and Alexandre Alahi. MotionMap: Rep-              [38] Maosen Li, Siheng Chen, Yangheng Zhao, Ya Zhang, Yan-
     resenting Multimodality in Human Pose Forecasting. In Pro-               feng Wang, and Qi Tian. Dynamic Multiscale Graph Neural
     ceedings of the IEEE/CVF Conference on Computer Vision                   Networks for 3D Skeleton Based Human Motion Prediction.
     and Pattern Recognition (CVPR), pages 22680–22689, 2025.                 In Proceedings of the IEEE/CVF Conference on Computer Vi-
     2                                                                        sion and Pattern Recognition (CVPR), pages 214–223, 2020.
[27] Christian Keilstrup Ingwersen, Christian Møller Mikkelstrup,             2
     Janus Nørtoft Jensen, Morten Rieger Hannemose, and An-              [39] Maosen Li, Siheng Chen, Xu Chen, Ya Zhang, Yanfeng Wang,
     ders Bjorholm Dahl. SportsPose - A Dynamic 3D Sports Pose                and Qi Tian. Symbiotic Graph Neural Networks for 3D
     Dataset. In Proceedings of the IEEE Conference on Com-                   Skeleton-Based Human Action Recognition and Motion Pre-
     puter Vision and Pattern Recognition (CVPR) Workshops,                   diction. IEEE Transactions on Pattern Analysis and Machine
     pages 5219–5228, 2023. 1                                                 Intelligence, 44(6):3316–3333, 2022.
[28] Ashesh Jain, Amir R. Zamir, Silvio Savarese, and Ashutosh           [40] Maosen Li, Siheng Chen, Zijing Zhang, Lingxi Xie, Qi Tian,
     Saxena. Structural-RNN: Deep Learning on Spatio-Temporal                 and Ya Zhang. Skeleton-Parted Graph Scattering Networks
     Graphs. In Proceedings of the IEEE Conference on Computer                for 3D Human Motion Prediction. In European Conference
     Vision and Pattern Recognition (CVPR), pages 5308–5317,                  on Computer Vision (ECCV), pages 18–36, 2022. 2
     2016. 2                                                             [41] Hongda Liu, Yunfan Liu, Min Ren, Hao Wang, Yunlong
[29] Biao Jiang, Xin Chen, Wen Liu, Jingyi Yu, Gang Yu, and Tao               Wang, and Zhenan Sun. Revealing Key Details to See Differ-
     Chen. MotionGPT: Human Motion as a Foreign Language. In                  ences: A Novel Prototypical Perspective for Skeleton-based
     Advances in Neural Information Processing Systems, pages                 Action Recognition. In Proceedings of the IEEE/CVF Con-
     20067–20079, 2023. 3                                                     ference on Computer Vision and Pattern Recognition (CVPR),
[30] Tianjian Jiang, Johsan Billingham, Sebastian Müksch, Juan                pages 29248–29257, 2025. 2
     Zarate, Nicolas Evans, Martin R. Oswald, Marc Polleyfeys,           [42] Jun Liu, Amir Shahroudy, Mauricio Perez, Gang Wang, Ling-
     Otmar Hilliges, Manuel Kaufmann, and Jie Song. WorldPose:                Yu Duan, and Alex C. Kot. NTU RGB+D 120: A Large-Scale
     A World Cup Dataset for Global 3D Human Pose Estimation.                 Benchmark for 3D Human Activity Understanding. IEEE
     In European Conference on Computer Vision (ECCV), pages                  Transactions on Pattern Analysis and Machine Intelligence,
     343–362, 2024. 2, 5, 6                                                   42(10):2684–2701, 2019. 2
[31] Boeun Kim, Hyung Jin Chang, Jungho Kim, and Jin Young               [43] Ziyu Liu, Hongwen Zhang, Zhenghao Chen, Zhiyong Wang,
     Choi. Global-Local Motion Transformer for Unsupervised                   and Wanli Ouyang. Disentangling and Unifying Graph Con-


                                                                    10

     volutions for Skeleton-Based Action Recognition. In Pro-                  human pose prediction in the wild. In Proceedings - IEEE
     ceedings of the IEEE/CVF Conference on Computer Vision                    International Conference on Robotics and Automation, pages
     and Pattern Recognition (CVPR), pages 143–152, 2020. 2                    8246–8253, 2022. 2
[44] Ilya Loshchilov and Frank Hutter. Decoupled weight de-               [56] Tim Salzmann, Marco Pavone, and Markus Ryll. Motron:
     cay regularization. In International Conference on Learning               Multimodal Probabilistic Human Motion Forecasting. In
     Representations (ICLR), 2019. 3                                           Proceedings of the IEEE Conference on Computer Vision and
[45] Tiezheng Ma, Yongwei Nie, Chengjiang Long, Qing Zhang,                    Pattern Recognition (CVPR), pages 6447–6456, 2022. 3
     and Guiqing Li. Progressively Generating Better Initial              [57] Amir Shahroudy, Jun Liu, Tian-Tsong Ng, and Gang Wang.
     Guesses Towards Next Stages for High-Quality Human Mo-                    NTU RGB+D: A Large Scale Dataset for 3D Human Ac-
     tion Prediction. In Proceedings of the IEEE Conference on                 tivity Analysis. In Proceedings of the IEEE Conference on
     Computer Vision and Pattern Recognition (CVPR), pages                     Computer Vision and Pattern Recognition (CVPR), pages
     6437–6446, 2022. 1, 2, 5, 4, 8                                            1010–1019, 2016. 1, 2
[46] Yue Ma, Frederick W. B. Li, and Xiaohui Liang. Gaussian-             [58] Noam Shazeer. GLU Variants Improve Transformer. arXiv
     Mixture Latent Flow for Stochastic 3D Human Motion Pre-                   preprint arXiv:2002.05202, 2020. 1
     diction. In Proceedings of the IEEE/CVF Conference on                [59] Lei Shi, Yifan Zhang, Jian Cheng, and Hanqing Lu. Two-
     Computer Vision and Pattern Recognition (CVPR), pages                     Stream Adaptive Graph Convolutional Networks for Skeleton-
     7131–7141, 2026. 2                                                        Based Action Recognition. In Proceedings of the IEEE/CVF
[47] Naureen Mahmood, Nima Ghorbani, Nikolaus F. Troje, Ger-                   Conference on Computer Vision and Pattern Recognition
     ard Pons-Moll, and Michael J. Black. AMASS: Archive of                    (CVPR), pages 12026–12035, 2019. 1, 2
     motion capture as surface shapes. In Proceedings of the              [60] Theodoros Sofianos, Alessio Sampieri, Luca Franco, and
     IEEE/CVF International Conference on Computer Vision                      Fabio Galasso. Space-Time-Separable Graph Convolutional
     (ICCV), pages 5442–5451, 2019. 1                                          Network for Pose Forecasting. In Proceedings of the
[48] Wei Mao, Miaomiao Liu, Mathieu Salzmann, and Hongdong                     IEEE/CVF International Conference on Computer Vision
     Li. Learning Trajectory Dependencies for Human Motion                     (ICCV), pages 11209–11218, 2021. 2
     Prediction. In Proceedings of the IEEE/CVF International             [61] Jianlin Su, Murtadha Ahmed, Yu Lu, Shengfeng Pan, Wen
     Conference on Computer Vision (ICCV), pages 9489–9497,                    Bo, and Yunfeng Liu. RoFormer: Enhanced transformer with
     2019. 1, 2, 5, 3, 7, 8                                                    Rotary Position Embedding. Neurocomputing, 568:127063,
[49] Wei Mao, Miaomiao Liu, and Mathieu Salzmann. History                      2024. 1, 2
     Repeats Itself: Human Motion Prediction via Motion Atten-            [62] Jiarui Sun and Girish Chowdhary. CoMusion: Towards Con-
     tion. In European Conference on Computer Vision (ECCV),                   sistent Stochastic Human Motion Prediction via Motion Dif-
     pages 474–489, 2020. 1, 2, 5, 3, 7, 8                                     fusion. In European Conference on Computer Vision (ECCV),
[50] Wei Mao, Miaomiao Liu, and Mathieu Salzmann. Gener-                       pages 18–36, 2024. 2
     ating Smooth Pose Sequences for Diverse Human Motion                 [63] Shengkai Sun, Zhiyong Cheng, Zefan Zhang, Jianfeng Dong,
     Prediction. In Proceedings of the IEEE/CVF International                  Zhihui Li, and Meng Wang. Exploring Adaptive Masked
     Conference on Computer Vision (ICCV), pages 13309–13318,                  Reconstruction for Self-Supervised Skeleton-Based Action
     2021. 2                                                                   Recognition. In Proceedings of the IEEE/CVF Conference on
[51] Yunyao Mao, Wengang Zhou, Zhenbo Lu, Jiajun Deng, and                     Computer Vision and Pattern Recognition (CVPR), 2026. 2
     Houqiang Li. CMD: Self-supervised 3D Action Represen-                [64] Aaron van den Oord, Oriol Vinyals, and Koray Kavukcuoglu.
     tation Learning with Cross-Modal Mutual Distillation. In                  Neural Discrete Representation Learning. In Advances in
     European Conference on Computer Vision (ECCV), pages                      Neural Information Processing Systems, 2017. 3
     734–752, 2022. 2                                                     [65] Hongsong Wang, Xiaoyan Ma, Jidong Kuang, and Jie Gui.
[52] Yunyao Mao, Jiajun Deng, Wengang Zhou, Yao Fang, Wanli                    Heterogeneous Skeleton-Based Action Representation Learn-
     Ouyang, and Houqiang Li. Masked Motion Predictors are                     ing. In Proceedings of the IEEE/CVF Conference on Com-
     Strong 3D Action Representation Learners. In Proceedings of               puter Vision and Pattern Recognition (CVPR), pages 19154–
     the IEEE/CVF International Conference on Computer Vision                  19164, 2025. 1
     (ICCV), pages 10181–10191, 2023. 2, 7, 4, 8                          [66] Jiang Wang, Xiaohan Nie, Yin Xia, Ying Wu, and Song-Chun
[53] Julieta Martinez, Michael J. Black, and Javier Romero. On                 Zhu. Cross-view Action Modeling, Learning and Recognition.
     Human Motion Prediction Using Recurrent Neural Networks.                  In Proceedings of the IEEE Conference on Computer Vision
     In Proceedings of the IEEE Conference on Computer Vision                  and Pattern Recognition (CVPR), pages 2649–2656, 2014. 2
     and Pattern Recognition (CVPR), pages 2891–2900, 2017. 2             [67] Xinshun Wang, Qiongjie Cui, Chen Chen, and Mengyuan
[54] Brian Paden, Michal Čáp, Sze Zheng Yong, Dmitry Yershov,                 Liu. GCNext: Towards the Unity of Graph Convolutions
     and Emilio Frazzoli. A survey of motion planning and control              for Human Motion Prediction. In Proceedings of the AAAI
     techniques for self-driving urban vehicles. IEEE Transactions             Conference on Artificial Intelligence, pages 5642–5650, 2024.
     on Intelligent Vehicles, 1(1):33–55, 2016. 1                              2, 5, 4, 8
[55] Saeed Saadatnejad, Ali Rasekh, Mohammadreza Mofayezi,                [68] Dong Wei, Huaijiang Sun, Fan Liu, and Yuhui Zheng. Pro-
     Yasamin Medghalchi, Sara Rajabzadeh, Taylor Mordan, and                   gressive Guessing to Fixed Point: Rethinking Human Motion
     Alexandre Alahi. A generic diffusion-based approach for 3D                Prediction with Deep Equilibrium Models. In Proceedings of


                                                                     11

     the IEEE/CVF Conference on Computer Vision and Pattern                    Action Representation Learning. In European Conference on
     Recognition (CVPR), 2026. 2                                               Computer Vision (ECCV), pages 36–51, 2022. 2
[69] Lehong Wu, Lilang Lin, Jiahang Zhang, Yiyang Ma, and Jiay-           [82] Jianrong Zhang, Yangsong Zhang, Xiaodong Cun, Yong
     ing Liu. MacDiff: Unified Skeleton Modeling with Masked                   Zhang, Hongwei Zhao, Hongtao Lu, Xi Shen, and Ying Shan.
     Conditional Diffusion. In European Conference on Computer                 Generating Human Motion From Textual Descriptions With
     Vision (ECCV), pages 110–128, 2024. 2                                     Discrete Representations. In Proceedings of the IEEE Confer-
[70] Ruibin Xiong, Yunchang Yang, Di He, Kai Zheng, Shuxin                     ence on Computer Vision and Pattern Recognition (CVPR),
     Zheng, Chen Xing, Huishuai Zhang, Yanyan Lan, Liwei                       pages 14730–14740, 2023. 3
     Wang, and Tieyan Liu. On layer normalization in the trans-           [83] Chongyang Zhong, Lei Hu, Zihao Zhang, and Shihong Xia.
     former architecture. In Proceedings of the 37th International             AttT2M: Text-Driven Human Motion Generation with Multi-
     Conference on Machine Learning, pages 10524–10533, 2020.                  Perspective Attention Mechanism. In Proceedings of the
     1                                                                         IEEE/CVF International Conference on Computer Vision
[71] Chenxin Xu, Robby T. Tan, Yuhong Tan, Siheng Chen,                        (ICCV), pages 509–519, 2023. 3
     Yu Guang Wang, Xinchao Wang, and Yanfeng Wang. EqMo-                 [84] Yuxuan Zhou, Xudong Yan, Zhi-Qi Cheng, Yan Yan, Qi Dai,
     tion: Equivariant Multi-Agent Motion Prediction With Invari-              and Xian-Sheng Hua. BlockGCN: Redefine Topology Aware-
     ant Interaction Reasoning. In Proceedings of the IEEE Con-                ness for Skeleton-Based Action Recognition. In Proceedings
     ference on Computer Vision and Pattern Recognition (CVPR),                of the IEEE/CVF Conference on Computer Vision and Pattern
     pages 1410–1420, 2023. 2                                                  Recognition (CVPR), pages 2049–2058, 2024. 2, 7, 4, 8
[72] Guowei Xu, Jiale Tao, Wen Li, and Lixin Duan. Learning
     Semantic Latent Directions for Accurate and Controllable
     Human Motion Prediction. In European Conference on Com-
     puter Vision (ECCV), pages 56–73, 2024. 3, 7
[73] Sirui Xu, Yu Xiong Wang, and Liang Yan Gui. Diverse
     Human Motion Prediction Guided by Multi-level Spatial-
     Temporal Anchors. In European Conference on Computer
     Vision (ECCV), pages 251–269, 2022. 2
[74] Sijie Yan, Yuanjun Xiong, and Dahua Lin. Spatial Temporal
     Graph Convolutional Networks for Skeleton-Based Action
     Recognition. In Proceedings of the AAAI Conference on
     Artificial Intelligence, 2018. 1, 2, 7, 4, 8
[75] Xinchen Yan, Akash Rastogi, Ruben Villegas, Kalyan
     Sunkavalli, Eli Shechtman, Sunil Hadap, Ersin Yumer, and
     Honglak Lee. MT-VAE: Learning Motion Transformations to
     Generate Multimodal Human Dynamics. In European Con-
     ference on Computer Vision (ECCV), pages 265–281, 2018.
     2
[76] Di Yang, Yaohui Wang, Shuai Shao, François Brémond, and
     Jiangtao Wang. PRISM: Learning a Shared Primitive Space
     for Transferable Skeleton Action Representation. In Proceed-
     ings of the IEEE/CVF Conference on Computer Vision and
     Pattern Recognition (CVPR), 2026. 1
[77] Calvin Yeung, Kenjiro Ide, and Keisuke Fujii. AutoSoccer-
     Pose: Automated 3D posture Analysis of Soccer Shot Move-
     ments. In Proceedings of the IEEE Conference on Computer
     Vision and Pattern Recognition (CVPR) Workshops, 2024. 1
[78] Ye Yuan and Kris Kitani. DLow: Diversifying Latent Flows
     for Diverse Human Motion Prediction. In European Con-
     ference on Computer Vision (ECCV), pages 346–364, 2020.
     2
[79] Ye Yuan and Kris M. Kitani. Diverse Trajectory Forecast-
     ing with Determinantal Point Processes. In International
     Conference on Learning Representations (ICLR), 2020. 7
[80] Biao Zhang and Rico Sennrich. Root mean square layer
     normalization. In Advances in Neural Information Processing
     Systems, 2019. 1
[81] Haoyuan Zhang, Yonghong Hou, Wenjing Zhang, and Wan-
     qing Li. Contrastive Positive Mining for Unsupervised 3D


                                                                     12

A. Graph Node and Edge Features
                                                                                                      Output Motions
Node Features. Each node corresponds to a joint j (or
the player node) at frame t, with features encoding its 3D                                                Linear
position and joint type (e.g., wrist, elbow, knee). For each
joint type tj , we learn a trainable embedding etj ∈ Rd that                                            RMSNorm
captures its semantic identity in a d-dimensional latent space,
                                                                                        UPDATE
while the 3D coordinate xj,t ∈ R3 is linearly projected into
                                                                                                           Add
the same space. For the player node, we use the pelvis 3D
coordinates. The node feature is computed as
                                                                                                      Feed Forward
             (0)                                                                                       (SwiGLU)
            hj,t = RMSNorm Wn xj,t + etj ,
                                                                                                        RMSNorm
where Wn ∈ Rd×3 is a learnable weight matrix, and RM-
SNorm [80] denotes root mean square normalization.
                                                                                                           Add

Edge Features. Each edge (v, u), defined as directed from                               AGGREGATE
v to u, carries a feature that encodes the spatial relationship                                     Multi-head Attention
between the two nodes, along with an edge-type indicator
specifying whether the connection is skeletal, temporal, or
linked to the player node. For each edge type t(v, u), we                                  Head 1       Head 2             Head n
learn an embedding et(v,u) ∈ Rde in a de -dimensional space,
while the Euclidean distance ∥xv −xu ∥2 is linearly projected                          RoPE
into the same latent space. The edge feature is computed as
                                                                                                        RMSNorm
                                                        
      avu = RMSNorm We ∥xv − xu ∥2 + et(v,u) ,

where We ∈ Rde ×1 is learnable and RMSNorm [80] de-
notes root mean square normalization.

B. Details of Graph Transformer Network
                                                                                                        Input Graph
B.1. Model Architecture
In this section, we introduce our Graph Transformer Network
                                                                      Figure 6. Architecture of the Graph Transformer Network (GTN).
(GTN) as a GNN backbone for this work. A GNN updates
node representations by iteratively aggregating information
from neighboring nodes. For a node u, let its incoming                representation by combining the aggregated message with
neighbors be Nu = {v | (v, u) ∈ E}, where E is the edge               its previous state.
set and (v, u) is a directed edge from node v to node u. Each             We follow modern Transformer designs to implement
                               (0)
node u has a node feature hu , and each edge (v, u) has an            GTN, including pre-normalization [70] with RMSNorm [80],
edge feature avu .                                                    an FFN with SwiGLU activation [58], and rotary positional
          (k)
    Let hu denote the representation of node u at layer k.            embeddings (RoPE) [61] to encode temporal information.
The general message-passing for one GNN layer is given by             The aggregation function AGGREGATE(·) is implemented
                                                                      using multi-head attention. An additional RMSNorm is ap-
      M(k−1)
       u     = {(h(k−1)
                  v     , avu ) | v ∈ Nu },                           plied after the final layer. An overview of the GTN architec-
         m(k)                (k−1)
                                   , M(k−1)
                                            
                                                           (5)        ture is shown in Figure 6.
          u = AGGREGATE hu            u       ,
          (k)         (k−1)     (k)
                                                                         At layer k, pre-normalization is first applied to node rep-
         hu = UPDATE hu     , mu ,                                    resentations:
where Mu(k−1) denotes the set of neighboring node
                                                                                                                    
                                                                                    h̃(k−1)
                                                                                      u       = RMSNorm h(k−1) u       ,
representations and their associated edge features,                                                                             (6)
AGGREGATE(·) is any permutation-invariant func-                                     h̃(k−1)
                                                                                      v       = RMSNorm      h (k−1)
                                                                                                               v       .
                                               (k)
tion that produces the aggregated message mu , and
UPDATE(·) is a learnable function that updates the node                  The attention weight from node v to node u is then com-


                                                                  1

   Table 6. Motion prediction results with an additional comparison between GATv2 and GTN. GATv2 results are highlighted in blue.

                                        MPJPE (mm) ↓ on WorldPose                                               MPJPE (mm) ↓ on ProSoccer
Model
                    80ms     160ms   320ms   400ms     560ms    720ms    880ms    1000ms     80ms    160ms   320ms   400ms   560ms    720ms    880ms    1000ms
Zero                200.4    397.3   784.6   976.5     1356.5   1734.4   2109.4   2387.2     148.1   297.4   587.9   731.1   1015.0   1296.9   1576.5   1783.5
LTD [48]            19.0     39.3    72.5    89.2      142.2    217.6    328.3    436.0      15.7    28.7    54.7    68.0    102.6    148.4    209.4    267.1
HisRep [49]         18.7     39.1    72.0    88.6      132.9    195.3    287.4    376.3      15.3    28.3    54.1    67.4    100.2    143.7    202.2    257.4
MSR-GCN [15]        23.7     46.5    81.3    100.3     161.2    238.5    351.5    459.4      24.9    43.6    76.6    94.6    144.2    205.0    289.9    362.9
PGBIG [45]          17.3     37.8    69.0    85.6      135.1    202.7    305.6    405.8      17.8    34.1    64.7    80.7    121.6    170.7    238.2    300.9
SiMLPe [25]         19.7     43.7    83.5    103.5     158.2    232.7    341.2    445.5      17.7    34.3    66.6    83.4    124.7    176.7    245.0    308.7
GCNext [67]         18.5     41.3    77.5    95.4      142.7    211.1    308.2    403.2      18.8    37.0    71.2    88.6    130.8    184.3    253.8    317.8
GATv2 [5]           26.5     48.6    83.2    102.5     155.6    231.3    341.1    447.4      17.0    30.1    56.9    71.0    106.0    151.1    211.7    268.9
GTN (ours)          16.3     34.1    62.9    77.8      118.6    176.7    261.1    344.7      15.2    27.8    53.2    66.4    99.0     141.8    199.6    254.7



puted as                                                                              where Wp is a learnable projection from Rd to RT ×3 .
                                                                                       For skeletons with J joints, the model is trained
                qu = RoPE WQ h̃(k−1)
                                u      ,                                              with an MSE loss between the predicted future motion
                                                                                    M̂t+1:t+T = {m̂j,t+1:t+T }Jj=1 and the ground-truth future
                kv = RoPE WK h̃(k−1)
                                v       + avu ,                            (7)        motion Mt+1:t+T = {mj,t+1:t+T }Jj=1 , where mj,t+τ =
                                 ⊤ 
                                  q kv                                                xj,t+τ − xj,t :
               αuv = softmaxv∈Nu √u       ,
                                    dk                                                                    N      J    T
                                                                                                       1 X 1 XX
                                                                                           Lmotion =                     ∥m̂j,t+τ − mj,t+τ ∥22 .           (11)
where qu and kv denote the query and key vectors, respec-                                              N t=1 JT j=1 τ =1
tively; WQ and WK are learnable projection matrices; dk is
the dimensionality of the key vectors; and RoPE(·) denotes                            B.3. Empirical Comparison of GTN and GATv2
rotary positional encoding [61], applied using the temporal                           Our GTN adopts multi-head attention to aggregate informa-
index of the corresponding node.                                                      tion from neighboring nodes. This shares the attention-based
   The AGGREGATE(·) function computes a weighted                                      message passing paradigm with GATv2 [5], although GATv2
sum over neighbors, followed by a linear projection:                                  employs a linear attention formulation. To evaluate the im-
                            X                                                         pact of transformer-like attention in our GTN, we conduct
          agg(k−1)
              u     = WO         αuv WV h̃(k−1)
                                            v    ,      (8)                           motion prediction experiments with GATv2 as the baseline
                                     v∈Nu                                             and compare GTN with GATv2 on both the WorldPose and
where WV and WO are learnable projections.                                            ProSoccer datasets.
   For the update function UPDATE(·), we apply a feed-                                   We train GATv2 under the same settings as GTN on the
forward network (FFN) with residual connections:                                      WorldPose and ProSoccer datasets. To ensure a fair com-
                                                                                      parison, we use identical architectural configurations: an
   z(k−1) = h(k−1) + agg(k−1) ,                                                       8-layer GATv2 with a hidden dimension of 512 for World-
    u        u          u
                                                                                    Pose and a 12-layer GATv2 with a hidden dimension of 1024
     h(k)
      u = UPDATE hu
                        (k−1)
                              , agg(k−1)
                                   u                                       (9)        for ProSoccer. Motion sequences are centered at the pelvis
                                                                                  of the first frame, with random xy-plane rotations applied
          = z(k−1)
             u     + FFN RMSNorm z(k−1)    u    ,                                     as data augmentation during training. Training follows the
                                                                                      same protocol as GTN. We use AdamW as the optimizer
            (k−1)
where zu      denotes the residual combination of the pre-                            with a weight decay of 0.1, along with a cosine annealing
vious node representation and the aggregated message, and                             scheduler with 2% linear warm-up. Models on WorldPose
FFN(·) is a position-wise feed-forward network with a                                 are trained for 50k steps with a learning rate of 2 × 10−4 and
SwiGLU activation.                                                                    a batch size of 64 on a single NVIDIA H200 GPU. Models
                                                                                      on ProSoccer are trained for 100k steps with a learning rate
B.2. GTN for Motion Prediction                                                        of 3 × 10−4 and a batch size of 256 across four NVIDIA
        (L)
Let hj,t ∈ Rd denote the final-layer representation of joint                          H200 GPUs.
j at frame t from an L-layer GTN. A shared linear layer is                               Table 6 presents the results of the GATv2 model (high-
then applied to predict the next T -frame motion of this joint                        lighted in blue), along with the results previously reported
m̂j,t+1:t+T ∈ RT ×3 :                                                                 in Table 1. Across both WorldPose and ProSoccer, GTN
                                                                                      consistently and significantly outperforms GATv2 across all
                                                     (L)
                           m̂j,t+1:t+T = Wp hj,t ,                       (10)         prediction horizons. This performance gap suggests that, in


                                                                                  2

addition to attention-based message passing, the architec-          Algorithm 1 Balanced KD-tree Motion Codebook Construction
tural components introduced in GTN, including multi-head                                                             |M|
                                                                      Input: motion samples M = {mi ∈ R3 }i=1 , mi =
attention and nonlinear feedforward transformations, pro-
                                                                      (mxi , myi , mzi ); target codebook size K
vide greater representational capacity for modeling complex
                                                                      Output: KD-tree T with K leaf nodes, each leaf corre-
motion dynamics. These findings support the choice of GTN
                                                                      sponds to a region in the 3D motion space
as the backbone model in this work.
                                                                      Create root node r with all samples: S(r) ← M, where
C. Balanced KD-tree Motion Codebook
                                                                      S(r) denotes the sample set associated with node r
Here we provide the algorithmic details of the balanced KD-           Initialize leaf set L ← {r}
tree used to construct the motion codebook. We construct              while |L| < K do
the KD-tree from future motion samples extracted from the                Select the leaf with the most samples:
training set.
    Formally, for a joint j at frame t, the codebook is con-                              u ← arg max |S(v)|
                                                                                                    v∈L
structed from motions at a fixed future offset of tf frames.
A future motion sample is defined as
                                                                         Select the split axis with maximum variance:
                                           3
               mj,t = xj,t+tf − xj,t ∈ R ,              (12)
                                                                           au ← argmaxd∈{x,y,z} Var {mdi : mi ∈ S(u)}
                                                                                                                     

where xj,t ∈ R3 denotes the 3D coordinates of joint j at
                                                         |M|
frame t. We collect such motions M = {mi ∈ R3 }i=1                       Set the split threshold as the median along axis au :
from the training set and partition the continuous 3D motion
space into K regions using a balanced KD-tree algorithm, as                       θu ← Median {mai u : mi ∈ S(u)}
                                                                                                                       
illustrated in Algorithm 1. The algorithm recursively splits
the motion space along the dimension with the highest vari-
ance using median thresholds, producing balanced partitions              Create children nodes uL , uR and partition samples:
with comparable sample counts. This balanced partition-
ing ensures near-uniform code utilization, enabling effective                     S(uL ) ← {mi ∈ S(u) | mai u ≤ θu }
learning of multimodal future motion distributions.
                                                                                 S(uR ) ← {mi ∈ S(u) | mai u > θu }
D. Experimental Details
D.1. Experimental Details for Motion Prediction                         If |S(uL )| = 0 or |S(uR )| = 0, break
                                                                        Update leaf set L ← (L \ {u}) ∪ {uL , uR }
We use different configurations for WorldPose and ProSoc-             end while
cer. For WorldPose, we use an 8-layer GTN with a hidden               Assign code indices {1, . . . , K} to leaf nodes in L
dimension of 512 and 8 attention heads. For ProSoccer, we             Return T , rooted at r with stored {au , θu , uL , uR } for
use a 12-layer GTN with a hidden dimension of 1024 and                each internal node u
16 attention heads. The codebook size is set to 512, con-
structed using motion at the 5th future frame (tf = 5). The
loss weight α is set to 0.001 for WorldPose and 0.01 for            We train for ten epochs with a learning rate of 2 × 10−4 ,
ProSoccer. Motion sequences are centered at the pelvis of           using AdamW with a weight decay of 0.1, and a cosine an-
the first frame, with random xy-plane rotations applied as          nealing scheduler with 1000 warm-up steps. We follow the
data augmentation during training.                                  same preprocessing as in motion prediction, except without
   All models are trained using AdamW [44] with a weight            random xy-plane rotations. Training uses a batch size of 16
decay of 0.1 and a cosine annealing scheduler with a 2%             on a single NVIDIA H200 GPU.
linear warm-up. WorldPose models are trained for 50k steps
with a learning rate of 2 × 10−4 and a batch size of 64 on a        E. Details of Baseline Methods
single NVIDIA H200 GPU. ProSoccer models are trained
for 100k steps with a learning rate of 3 × 10−4 and a batch         E.1. Details of Motion Prediction Baselines
size of 256 across four NVIDIA H200 GPUs.                           We adopt 6 prior works as baselines for motion prediction.
                                                                    LTD [48] introduces motion prediction in the trajectory
D.2. Experimental Details for Action Recognition                    space using a discrete cosine transform (DCT) together with
We fine-tune a WorldPose pre-trained GTN for World-                 a learnable graph structure to model spatial dependencies.
PoseAR and a ProSoccer pre-trained GTN for SoccerAR.                HisRep [49] proposes to use attention over observations to


                                                                3

                                             Table 7. Motion prediction baseline model settings.

                                                   WorldPose                                                ProSoccer
Setting
                            LTD    HisRep   MSR-GCN     PGBIG   SiMLPe     GCNext    LTD    HisRep   MSR-GCN      PGBIG   SiMLPe   GCNext
Number of Layers / Stages   12     12       4           12      48         48        24     24       4            24      48       48
Hidden Dimension            256    256      512         32      63         63        512    512      512          32      63       63
Dropout Rate                0.2    0.1      0.1         0.1     0          0         0      0        0.1          0.1     0        0
Training Steps              800k   800k     200k        800k    200k       200k      800k   800k     800k         800k    200k     200k
Batch Size                  64     64       64          64      256        256       64     64       64           64      256      256
Learning Rate               2e-4   2e-4     2e-4        2e-4    5e-4       6e-4      1e-4   1e-4     2e-4         2e-4    5e-4     5e-4
DCT Length                  50     20       35          20      50         50        50     20       35           20      50       50
Auxiliary Learning Rate                                                    1e-8                                                    1e-8



capture repeating motion patterns.                                         convolution.
MSR-GCN [15] proposes a multi-scale fine-to-coarse-to-                        For shot spotting, we modify the models by setting the
fine architecture with explicit supervision at each resolution             temporal stride to 1 across all GCN layers so that the output
level.                                                                     sequence length matches the input sequence length. We then
PGBIG [45] progressively refines initial guesses for mo-                   apply a linear head followed by a sigmoid function to the
tion prediction using recursively smoothed ground-truth se-                per-frame representations to produce frame-level confidence
quences as supervision.                                                    scores.
SiMLPe [25] demonstrates that a lightweight MLP with                          All three models are trained using the AdamW optimizer
standard training practices can achieve competitive motion                 with a weight decay of 1 × 10−4 , and a cosine annealing
prediction performance.                                                    scheduler with the first 1000 steps reserved for linear warm-
GCNext [67] proposes a universal graph convolution frame-                  up. We use 10 layers and a hidden dimension of 256 for these
work that dynamically selects graph convolution operations                 models. For action recognition, we train them for 50 epochs
across layers and samples.                                                 with a batch size of 16 and a learning rate of 3 × 10−4 ; the
    As our focus is on representation learning, we do not                  dropout rate is set to 0.5 for ST-GCN and BlockGCN, and
include diffusion-based or flow-based methods as baselines.                0.2 for CTR-GCN. For shot spotting, we also train for 50
Unlike the predictive baselines listed above, diffusion-based              epochs with a batch size of 32 and a dropout rate of 0.5. The
or flow-based models do not provide a consistent per-sample                learning rate is set to 5 × 10−3 for ST-GCN and CTR-GCN,
latent representation that can be adapted for downstream                   and 2 × 10−3 for BlockGCN.
tasks, making them unsuitable for representation learning
purposes.                                                                  E.2.2. Self-supervised Learning Baseline
    All models are trained using the AdamW optimizer with                  MAMP [52] is a transformer-based self-supervised method
a weight decay of 1×10−4 . A cosine annealing learning rate                that learns skeleton representations by masking motion-rich
scheduler is employed, with the first 1,000 training steps used            regions and predicting the masked joint motion.
for warm-up. Skeleton sequences are centered at the pelvis                    We pre-train two MAMP models separately on World-
joint in the first frame, and random rotation augmentation                 Pose and ProSoccer. The WorldPose pre-trained model is
in the xy-plane is applied during training. Hyperparameters                fine-tuned for action recognition on WorldPoseAR, while the
used for baseline models are shown in Table 7.                             ProSoccer pre-trained model is fine-tuned for action recog-
                                                                           nition on SoccerAR and for shot spotting. We use a spatial
E.2. Details of Baselines for Downstream Tasks                             patch size of one joint and a temporal patch size of five
We adopt three representative supervised learning methods                  frames, corresponding to 0.2 seconds. We mask 90% of the
and one self-supervised learning method as baseline methods                spatio-temporal tokens using motion-aware masking with
for both action recognition and shot spotting.                             τ = 0.8 and predict normalized joint motion. The encoder
                                                                           consists of eight transformer layers with a hidden dimen-
E.2.1. Supervised Learning Baselines                                       sion of 256 and eight attention heads, while the decoder
ST-GCN [74] is a classic baseline that models human skele-                 consists of three layers with a hidden dimension of 256. We
tons as spatio-temporal graphs and applies graph convolu-                  pre-train MAMP for 100,000 steps with a batch size of 32
tions over joints and time.                                                using AdamW with a weight decay of 0.05. The learning
CTR-GCN [10] introduces channel-wise topology refine-                      rate follows a cosine schedule from 3 × 10−4 to 1 × 10−5
ment to adaptively learn joint dependencies.                               after 5,000 linear warm-up steps. Random xy-plane rotation
BlockGCN [84] preserves skeletal topology by encoding                      augmentation is applied only during pre-training.
physical joint connectivity and employs block-based graph                     For action recognition, we average the encoder represen-


                                                                       4

tations over the temporal dimension, concatenate the repre-            ing, the sample is labeled as SHOOTING.
sentations of joints, and pass them through a classification
MLP with a hidden dimension of 2,048 and a dropout rate of             G. Details of Average-AP Calculation
0.3. The model is optimized using cross-entropy loss with
label smoothing of 0.1.                                                We adopt Average-AP to evaluate shot spotting performance,
    For shot spotting, we average the encoder representations          following the SoccerNet event spotting metric Average-
over the joint dimension and apply a linear head to each               mAP [19], computed over a single class in our setting. To
temporal-patch representation. The head predicts five frame-           account for small temporal misalignments, a prediction is
level logits for each patch, which are reshaped to recover             considered correct if it falls within a predefined temporal
the original 50-frame temporal resolution. The logits are              tolerance around the ground-truth shooting frame. The final
optimized using binary cross-entropy loss, and a sigmoid               metric aggregates performance over multiple tolerance levels
function is applied at inference time to obtain frame-level            to provide a robust measure of spotting accuracy.
confidence scores.                                                         Formally, assume the test set contains N samples
    For both tasks, we fine-tune the pre-trained MAMP en-              {Xi }N i=1 . We partition the samples into a positive set P,
coder for 10 epochs using AdamW with a learning rate of                consisting of sequences that contain an event, and a neg-
2 × 10−4 , a weight decay of 0.1, and a cosine schedule with           ative set N , consisting of sequences with no events. Let
1,000 linear warm-up steps. The batch sizes are 16 for action          N+ = |P|.
recognition and 32 for shot spotting.                                      For each sample Xi , the model predicts an event times-
                                                                       tamp t̂i with a confidence score ŝi . For samples Xi ∈ P, the
F. Details of Action Recognition Benchmarks                            ground-truth event occurs at frame ti . Given a confidence
                                                                       threshold θ, a sample Xi is predicted as positive at frame t̂i
F.1. WorldPoseAR                                                       if ŝi ≥ θ.
                                                                           To allow minor temporal misalignment, we introduce
WorldPoseAR is a soccer action recognition benchmark
                                                                       a temporal tolerance δ. For samples in P, a prediction is
constructed using skeletal sequences from the WorldPose
                                                                       considered temporally correct if |t̂i − ti | ≤ δ.
dataset [30]. It comprises 8 action classes: STANDING,
WALKING, JOGGING, RUNNING, SIDE_STEPPING,                                  Under tolerance δ, the number of true positives with a
JOGGING_BACK, WALKING_BACK, and KICKING. The                           threshold θ is
KICKING class includes all ball-kicking actions, such as                                     X
                                                                                 TPδ (θ) =        I(ŝi ≥ θ) I(|t̂i − ti | ≤ δ).
short passing, long passing, crossing, and shooting, while
                                                                                             Xi ∈P
the remaining seven classes correspond to off-ball player
movement actions.                                                         The number of false positives is
   The dataset is split into training, validation, and test sets
with 3,058, 400, and 800 samples, respectively. The vali-
                                                                                   X                                       X
                                                                       FPδ (θ) =           I(ŝi ≥ θ) I(|t̂i −ti | > δ)+           I(ŝi ≥ θ).
dation and test sets are class-balanced, containing 50 and                         Xi ∈P                                   Xi ∈N
100 samples per class. Each sample comprises a 50-frame
skeleton sequence at 25 Hz, with a single class label.                    Precision and recall are then

F.2. SoccerAR                                                                                       TPδ (θ)
                                                                                       Pδ (θ) =                  ,
                                                                                               TPδ (θ) + FPδ (θ)
SoccerAR is an in-house benchmark for soccer action recog-
nition, comprising 35 classes and over 20,000 samples. It                                      TPδ (θ)
                                                                                      Rδ (θ) =         .
covers a wide range of actions on the pitch, including both                                     N+
on-ball actions (e.g., shooting, passing, dribbling) and off-
ball actions (e.g., running, walking, bending). The dataset               Performance under tolerance δ is measured using Average
is split into training, validation, and test sets, with the val-       Precision (δ-AP), defined as the area under the precision–
idation and test sets containing 50 samples per class. The             recall curve:
skeletal sequences in this dataset are derived from the same                                   Z
tracking data as ProSoccer.                                                            δ-AP = Pδ (θ) dRδ (θ).
    Each sample consists of a 50-frame skeleton sequence
annotated with a class label. Although some action classes                In practice, the integral is computed using a step-wise
are not mutually exclusive in principle, each sample in the            approximation by sweeping the threshold θ. Let π denote
dataset is annotated with exactly one class label. When                the ordering of samples by decreasing confidence,
multiple actions occur simultaneously, on-ball actions are
prioritized. For example, if a player is running while shoot-                              ŝπ1 ≥ ŝπ2 ≥ · · · ≥ ŝπN .


                                                                   5

         500 Time Horizon                Hisrep                                                    400
                  80ms                   GTN+DDL                                                   350
                  320ms
         400      560ms                                                                            300                                                            GTN     Time Horizon
                  1000ms                                                                                                                                          GTN+DDL      80ms
MPJPE (mm)




                                                                                          MPJPE (mm)
         300                                                                                       250                                                                         320ms
                                                                                                   200                                                                         560ms
         200                                                                                                                                                                   1000ms
                                                                                                   150
         100                                                                                       100
                                                                                                    50
             0                                                                                       0
                 5

                       0

                             5

                                     0

                                           5

                                                   0

                                                        5

                                                                0

                                                                     5

                                                                           0




                                                                                                         5

                                                                                                                 0

                                                                                                                         5

                                                                                                                                 0

                                                                                                                                          5

                                                                                                                                                  0

                                                                                                                                                          5

                                                                                                                                                                  0

                                                                                                                                                                          5

                                                                                                                                                                                  0
             -0.

                      -1.

                            -1.

                                   -2.

                                          -2.

                                                -3.

                                                       -3.

                                                             -4.

                                                                    -4.

                                                                          -5.




                                                                                                        -0.

                                                                                                                -1.

                                                                                                                        -1.

                                                                                                                                -2.

                                                                                                                                        -2.

                                                                                                                                                 -3.

                                                                                                                                                         -3.

                                                                                                                                                                 -4.

                                                                                                                                                                         -4.

                                                                                                                                                                                 -5.
                                                                                 -




                                                                                                                                                                                          -
                                                                                5.0




                                                                                                                                                                                         5.0
         0.0

                 0.5

                         1.0

                               1.5

                                      2.0

                                              2.5

                                                    3.0

                                                           3.5

                                                                 4.0

                                                                       4.5




                                                                                                   0.0

                                                                                                             0.5

                                                                                                                    1.0

                                                                                                                            1.5

                                                                                                                                    2.0

                                                                                                                                             2.5

                                                                                                                                                     3.0

                                                                                                                                                             3.5

                                                                                                                                                                     4.0

                                                                                                                                                                             4.5
                                         Motion Speed Range (m/s)                                                                       Motion Speed Range (m/s)

  Figure 7. Motion prediction performance across different mo-                              Figure 8. Motion prediction performance across different motion
  tion speeds on ProSoccer. We compare HisRep (dashed) and our                              speeds on WorldPose. We compare GTN with DDL (solid) and
  GTN+DDL model (solid).                                                                    without DDL (dashed).


  Then δ-AP can be written as                                                                          350         GTN
                                                                                                                   GTN+DDL
                                                                                                       300
                               N                                                                                                                                               Time Horizon
                                                                                                       250                                                                               80ms
                               X
                 δ-AP =              Rδ (ŝπi ) − Rδ (ŝπi−1 ) Pδ (ŝπi ),
                                                                                           MPJPE (mm)
                                                                                                                                                                                         320ms
                               i=1                                                                     200                                                                               560ms
                                  where Rδ (ŝπ0 ) = 0.                                                150                                                                               1000ms
                                                                                                       100
     Lowering the threshold from ŝπi−1 to ŝπi includes exactly
                                                                                                        50
  one additional prediction. Since only samples in P may
                                                                                                         0
  contribute to true positives, the corresponding increment in
                                                                                                            5

                                                                                                                    0

                                                                                                                            5

                                                                                                                                    0

                                                                                                                                             5

                                                                                                                                                     0

                                                                                                                                                             5

                                                                                                                                                                     0

                                                                                                                                                                             5

                                                                                                                                                                                     0
                                                                                                        -0.

                                                                                                                -1.

                                                                                                                        -1.

                                                                                                                                -2.

                                                                                                                                         -2.

                                                                                                                                                 -3.

                                                                                                                                                         -3.

                                                                                                                                                                 -4.

                                                                                                                                                                         -4.

                                                                                                                                                                                 -5.

                                                                                                                                                                                          -
                                                                                                                                                                                         5.0
  recall is
                                                                                                       0.0

                                                                                                              0.5

                                                                                                                      1.0

                                                                                                                              1.5

                                                                                                                                      2.0

                                                                                                                                              2.5

                                                                                                                                                       3.0

                                                                                                                                                               3.5

                                                                                                                                                                     4.0

                                                                                                                                                                             4.5
                                                                                                                                        Motion Speed Range (m/s)
                                          
                               I Xπi ∈ P I(|t̂πi − tπi | ≤ δ)
   Rδ (ŝπi ) − Rδ (ŝπi−1 ) =                                .                              Figure 9. Motion prediction performance across different motion
                                            N+                                               speeds on ProSoccer. We compare GTN with (solid) and without
                                                                                             DDL (dashed).
             Substituting this expression yields the form of δ-AP:
                           N
                        1 X                           
       δ-AP =                 Pδ (ŝπi ) I Xπi ∈ P I(|t̂πi − tπi | ≤ δ)
                       N+ i=1
                        1 X
                     =           Pδ (ŝπi ) I(|t̂πi − tπi | ≤ δ).                            in Figure 4, our GTN+DDL model performs slightly worse
                       N+                                                                    than HisRep in the low-speed range but remains significantly
                             Xπi ∈P
                                                                                             more robust as motion speed increases. Consequently, it
     Finally, to summarize performance across different tem-                                 outperforms HisRep by an increasingly larger margin in
  poral tolerances, we report Average-AP, defined as the mean                                higher-speed motion scenarios, demonstrating strong robust-
  δ-AP over a set of tolerances ∆:                                                           ness to fast motion.
                                   1 X
                 Average-AP =            δ-AP.
                                  |∆|                                                           Moreover, we compare our GTN trained with and without
                                                          δ∈∆
                                                                                             DDL across different motion speed ranges. Figure 8 and 9
  In this work, we set ∆ = {0, 1, ..., 10}.                                                  show the results on WorldPose and ProSoccer, respectively.
                                                                                             As shown, GTN and GTN+DDL exhibit similar trends as
  H. Further Motion Prediction Results Across                                                motion speed increases, with GTN+DDL outperforming the
      Different Speeds                                                                       vanilla GTN in most cases by a notable margin, particularly
                                                                                             when trained on the large ProSoccer dataset. These results
  In addition to WorldPose, we also report motion prediction                                 suggest that much of the robustness to high-speed motion,
  performance across different speed ranges on ProSoccer, as                                 compared with traditional models such as HisRep, comes
  shown in Figure 7, comparing our GTN model trained with                                    from the frame-level learning framework with GTN, while
  DDL against HisRep. Consistent with the WorldPose results                                  DDL provides additional and consistent performance gains.


                                                                                      6

                                Table 8. Diverse motion prediction results with different temperatures.

                                        WorldPose                                                  ProSoccer
   Temperature τ
                    APD ↑    ADE ↓     FDE ↓ MMADE ↓           MMFDE ↓         APD ↑    ADE ↓     FDE ↓ MMADE ↓         MMFDE ↓
   1                1.268    2.224     6.561    4.810          10.791          0.685    2.012     5.899    3.175        7.796
   2                1.873    2.171     6.344    4.751          10.552          1.318    1.929     5.574    3.088        7.452
   5                2.790    2.092     6.011    4.662          10.184          4.924    1.667     4.525    2.791        6.324
   10               3.615    2.021     5.718    4.582          9.852           5.147    1.687     4.560    2.796        6.320


I. Diverse Motion Prediction Results with                               ground-truth motions by retrieving sequences with similar
    Different Temperatures                                              final observed poses, assuming that their ground-truth fu-
                                                                        ture motions are interchangeable as plausible continuations.
DDL introduces stochasticity into motion prediction, with a             Specifically, we retrieve sequences whose final observed
temperature τ in Equation 1 controlling the randomness of               poses are within an L2 distance threshold of 0.5, and use
the sampling distribution. While τ is fixed during training, it         their future motions as alternative ground-truth futures.
can be adjusted at inference time to encourage more diverse
predictions. In this section, we evaluate our model under               Results. Table 8 reports the diverse motion prediction re-
different temperature settings with commonly used diverse               sults under different temperature settings on WorldPose and
motion prediction metrics.                                              ProSoccer. Consistent with the qualitative results in Figure 3,
                                                                        increasing the temperature substantially improves diversity,
Experiment Setting. We evaluate our GTN+DDL models                      as indicated by higher APD, while also improving the accu-
(last row in Table 1, both models trained on WorldPose and              racy metrics. This trend is consistent across models trained
ProSoccer) under different temperatures during inference.               on both WorldPose and ProSoccer. These results further sug-
We use 50 input frames to autoregressively predict 50 future            gest that our model captures motion multimodality through
frames (2s → 2s), and generate K = 50 prediction samples                the discrete motion codebook. At τ = 1, the learned dis-
per input. We use subsets of the WorldPose and ProSoccer                tribution appears sharp, likely due to the prediction-only
test sets for this experiment. For WorldPose, we include only           training objective, as reflected by the limited APD. However,
the first two clips from the BRA-KOR match. For ProSoccer,              simply increasing the inference temperature better reveals
we use approximately 2% of the test set.                                the learned distribution, leading to more diverse predictions
                                                                        and improved performance across all metrics.
Metrics. We employ five commonly used metrics to evalu-                 J. Downstream Comparison with Pre-training
ate both diversity (APD) and the accuracy of diverse motion
                                                                            Based Baselines
predictions (ADE, FDE, MMADE, and MMFDE).
• APD: Average Pairwise Distance (APD) measures sample                  Although prior works (e.g., LTD [48], HisRep [49], and
  diversity by computing the average L2 distance between                SiMLPe [25]) on motion prediction primarily focus on pre-
  all pairs of motion samples.                                          dictive accuracy and are not explicitly designed for repre-
• ADE: Average Displacement Error (ADE) calculates the                  sentation learning, these methods nonetheless learn latent
  average L2 distance between the ground-truth future mo-               representations during training. In this section, we treat all
  tion and the closest predicted motion sample over all time            our trained motion prediction baseline models in Table 1
  steps.                                                                as pre-trained models and adapt them to downstream tasks
• FDE: Final Displacement Error (FDE) computes the L2                   in the same manner as our approach. Specifically, we ex-
  distance between the final ground-truth pose and the final            tract representations from their latent space as learned rep-
  pose of the closest predicted motion sample.                          resentations, and use an identical fine-tuning protocol for
• MMADE: Multi-Modal ADE (MMADE) is the multi-                          both action recognition and shot spotting. We then evaluate
  modal version of ADE. Given multiple ground-truth future              and compare their performance with our models on these
  motions, MMADE is computed as the mean ADE over all                   tasks. This allows the comparison with motion-prediction
  ground-truth future motions.                                          pre-training based baselines.
• MMFDE: Multi-Modal FDE (MMFDE) is the multimodal
  version of FDE. Given multiple ground-truth future mo-                J.1. Action Recognition
  tions, MMFDE is computed as the mean FDE over all                     Table 9 presents action recognition results in comparison
  ground-truth final poses.                                             with motion-prediction pre-training based methods. The
   Following prior works [72, 79], we obtain multimodal                 methods are grouped into from-scratch and pre-training


                                                                  7

Table 9. Comparison of action recognition results with pre-training       Table 10. Comparison of shot spotting results with pre-training
based baselines. “Random”: random initialization; “Pre-trained”:          based baselines. “Random”: random initialization; “Pre-
WorldPose (for WorldPoseAR) or ProSoccer (for SoccerAR) pre-              trained”: ProSoccer pre-trained model weights. Additional motion-
trained model weights. Additional motion-prediction pre-training          prediction pre-training baselines are highlighted in red. Our models
baselines are highlighted in red. Our models are in blue.                 are in blue.


Model            Initialization
                                         WorldPoseAR    SoccerAR                           Model                    Initialization              Average-AP ↑
                                          Acc. (%) ↑    Acc. (%) ↑
                                                                                                    From-scratch training methods
 From-scratch training methods
                                                                                           ST-GCN [74]              Random                      0.8776±0.0070
ST-GCN [74]      Random                    94.66±0.51    55.81±0.40                        CTR-GCN [10]             Random                      0.8835±0.0010
CTR-GCN [10]     Random                    92.42±0.44    55.31±0.70                        BlockGCN [84]            Random                      0.8540±0.0324
BlockGCN [84]    Random                    78.96±4.53    57.87±1.16                        GTN (ours)               Random                      0.8957±0.0022
GTN (ours)       Random                    87.83±0.36    56.67±0.96
                                                                                                    Pre-training based methods
 Pre-training based methods
LTD [48]         Pre-trained (LTD)         86.71±1.16    49.94±0.60
                                                                                           LTD [48]                 Pre-trained (LTD)           0.7166±0.0212
HisRep [49]      Pre-trained (HisRep)      81.38±5.06    51.20±0.21                        HisRep [49]              Pre-trained (HisRep)        0.7265±0.0046
MSR-GCN [15]     Pre-trained (MSR-GCN)     75.75±1.65    40.63±0.45                        MSR-GCN [15]             Pre-trained (MSR-GCN)       0.4351±0.0208
PGBIG [45]       Pre-trained (PGBIG)       70.08±2.02    35.87±0.33                        PGBIG [45]               Pre-trained (PGBIG)         0.4236±0.0021
SiMLPe [25]      Pre-trained (SiMLPe)      70.33±2.25    37.31±1.04                        SiMLPe [25]              Pre-trained (SiMLPe)        0.6985±0.0098
GCNext [67]      Pre-trained (GCNext)      77.83±2.75    42.73±0.96                        GCNext [67]              Pre-trained (GCNext)        0.6821±0.0057
MAMP [52]        Pre-trained (MAMP)        93.17±0.50    59.12±0.18                        MAMP [52]                Pre-trained (MAMP)          0.8237±0.0031
GTN (ours)       Pre-trained (GTN)         95.41±0.75    62.70±1.01                        GTN (ours)               Pre-trained (GTN)           0.9242±0.0035
GTN (ours)       Pre-trained (GTN+DDL)     96.21±0.29    64.15±0.47                        GTN (ours)               Pre-trained (GTN+DDL)       0.9274±0.0030

                                                                                                    15                                                     80ms
                                                                                                                                                           160ms
                                                                           MPJPE from Step 5 (mm)

                                                                                                                                                           320ms
based categories. All motion-prediction pre-training base-                                          10                                                     400ms
                                                                                                                                                           560ms
lines (highlighted in red) perform substantially worse than                                                                                                720ms
                                                                                                                                                           880ms
our models and remain far behind non-pretraining baselines                                           5                                                     1000ms
such as ST-GCN. This suggests that, despite sharing the
same motion prediction objective, differences in model de-                                           0
sign and learning framework lead to representations with
varying degrees of transferability, with our method being                                            5
significantly more effective for downstream tasks like action                                            1    2    3      4      5    6     7    8     9      10
recognition.                                                                                                                  Target Step

                                                                          Figure 10. Impact of the target step on ProSoccer. The plot shows
                                                                          MPJPE changes relative to the default setting (the 5th step), where
                                                                          positive ∆MPJPE indicates worse performance than the default
J.2. Shot Spotting                                                        setting and negative values indicate improvement.

Table 10 shows shot spotting results in comparison with                   K. Further Ablation Studies
motion-prediction pre-training based methods. Methods are
grouped into from-scratch and pre-training based categories.
                                                                          K.1. Impact of the Target Step on ProSoccer
As can be seen from the table, motion-prediction pre-training             Figure 10 illustrates the effect of selecting different future
based baselines (highlighted in red) yield substantially infe-            motion steps as the prediction target for distribution learning
rior results, failing to match the performance of from-scratch            on ProSoccer. Consistent with the WorldPose results in Fig-
training methods and our models. A likely reason is that                  ure 5, choosing an earlier step (e.g., the 3rd step) improves
these methods typically rely on discrete cosine transform                 short-term prediction but degrades long-term performance,
(DCT) and are trained at the sequence level, which leads                  while selecting a later step (e.g., the 8th-10th steps) enhances
to oversmoothed frame-level representations. In contrast,                 long-term prediction at the expense of short-term accuracy.
our model benefits from explicit fine-grained frame-level                 An exception is the 1st step, which yields suboptimal results,
modeling. This further suggests that motion prediction alone              likely due to its strong dependence on motion history and
is insufficient for transferability. Our model design and                 the limited multimodality at that time horizon. Overall, con-
learning framework are essential for effective representation             sistent with the findings on WorldPose, using the 5th step as
learning, with the frame-level objective further benefiting               the prediction target provides a balanced trade-off between
fine-grained tasks such as shot spotting.                                 short- and long-term performance.


                                                                      8

                                                              Table 11. Ablation study on codebook design.
                                                     MPJPE (mm) ↓ on WorldPose                                                   MPJPE (mm) ↓ on ProSoccer
                               80ms     160ms      320ms   400ms    560ms    720ms    880ms     1000ms   80ms     160ms     320ms     400ms       560ms     720ms    880ms   1000ms
Full model                     15.6      32.5      61.0    76.2     115.9     173.4    256.7     338.6   14.1      24.9      49.6        63.0      95.2     137.1    194.1    248.0
w/o nonlinear projection       15.7      32.7      61.2    76.3     116.3     174.1    258.2     341.0   14.2      25.1      50.0        63.6      96.2     138.5    196.3    251.2
w/o weight tying               15.6      32.5      61.2    76.4     116.5     175.0    259.8     342.8   14.1      25.1      50.0        63.4      96.0     138.6    196.4    251.2
w/o sampling during training   15.6      32.6      61.2    76.3     116.3     173.2    256.1     336.9   14.1      25.0      49.8        63.2      95.5     137.6    194.6    248.8

                                                                    Table 12. Impact of codebook size.
                                      MPJPE (mm) ↓ on WorldPose                                                           MPJPE (mm) ↓ on ProSoccer
# Codes      80ms    160ms     320ms       400ms      560ms       720ms     880ms     1000ms     80ms    160ms      320ms        400ms      560ms         720ms     880ms    1000ms
16           15.8     33.1      61.6        76.6      116.6       174.7     258.4     340.8       14.6   26.5        51.8         65.2          97.8      140.3     198.2    253.4
32           15.9     33.2      62.0        77.0      117.2       175.9     260.9     344.8       14.5   26.2        51.4         64.7          97.2      139.5     197.4    252.7
64           15.7     32.7      61.3        76.4      116.4       174.3     258.0     340.8       14.4   25.8        50.7         64.0          96.5      138.7     196.2    251.1
128          15.7     32.9      62.1        77.6      118.0       176.6     261.3     344.4       14.3   25.5        50.4         63.8          96.5      139.1     197.1    252.5
256          15.6     32.5      61.3        76.5      116.4       173.7     256.4     337.0       14.2   25.2        50.0         63.4          96.1      138.6     196.5    251.4
512          15.6     32.5      61.0        76.2      115.9       173.4     256.7     338.6       14.1   24.9        49.6         63.0          95.2      137.1     194.1    248.0
1024         15.6     32.4      61.1        76.5      116.7       175.3     259.4     342.7       14.0   24.7        49.4         63.0          96.0      138.9     196.8    251.9
2048         15.5     32.3      61.2        76.5      116.8       175.7     259.4     341.8       13.9   24.6        49.7         63.0          95.1      136.8     193.8    247.7
4096         15.6     32.3      60.9        76.2      116.0       174.7     257.5     339.4       13.8   24.3        49.5         63.0          95.4      137.6     195.1    249.8
8192         15.6     32.1      61.0        76.4      116.9       175.7     259.7     343.3       13.8   24.3        49.5         62.9          95.7      138.4     196.2    251.1


K.2. Ablation Study on Codebook Design                                                           Table 13. Impact of frame-level pre-training on shot spotting.

We perform ablation studies on our discrete codebook design                                     Model           Initialization                                       Average-AP ↑
by removing or replacing specific components. Specifically,                                     GTN (ours)      Pre-trained (sequence-level GTN+DDL)                 0.9142±0.0033
we evaluate 3 model variants:                                                                   GTN (ours)      Pre-trained (frame-level GTN+DDL)                    0.9274±0.0030
• w/o nonlinear projection: The MLP layer before code
   prediction is replaced by a linear layer, excluding nonlin-
   earity.                                                                                     in the table, increasing the codebook size from 16 to 512
• w/o weight tying: The weights of the code embedding                                          consistently improves performance across all time horizons
   and the prediction layer are untied.                                                        on both datasets. However, beyond 512, further increases
• w/o sampling during training: Sampling during training                                       provide no observable benefit on WorldPose, and only minor
   is disabled. Instead, we directly select the code with the                                  improvements for short-term prediction on ProSoccer, while
   highest probability to guide the final motion prediction                                    long-term performance shows no notable difference. Given
   during training.                                                                            the increased computational and memory costs with larger
In Table 11, we present results on both WorldPose and                                          codebooks, a codebook size of 512 represents a favorable
ProSoccer. Removing the nonlinearity in the code predic-                                       trade-off between efficiency and accuracy.
tion layer (row 2) consistently degrades performance. This
                                                                                               K.4. Impact of Frame-level Learning on
is likely because the same node representation is linearly
                                                                                                     Frame-level Applications
mapped to both code classification and motion prediction,
forcing it to serve two competing objectives and limiting                                      To assess the importance of frame-level pre-training for
task-specific specialization. In the third row of the table,                                   frame-level downstream tasks, we reuse the ProSoccer
we untie the weights of the code embedding and the pre-                                        GTN+DDL model trained with sequence-level supervision
diction layer. Although this introduces slightly more model                                    in the “w/o frame-level” ablation of Table 5 and fine-tune it
parameters, the performance degrades, suggesting that shar-                                    for shot spotting under the same protocol as the full model.
ing weights between the code embedding and the prediction                                      As shown in Table 13, replacing frame-level supervision with
layer leads to more efficient training. Disabling sampling                                     sequence-level supervision during pre-training decreases
during training, as shown in the last row of the table, re-                                    Average-AP for shot spotting by 0.0132. This gap demon-
sults in only a marginal performance drop, indicating that                                     strates that frame-level pre-training yields more temporally
sampling is not a critical factor for overall performance.                                     fine-grained representations that transfer more effectively to
                                                                                               frame-level tasks such as shot spotting.
K.3. Impact of Codebook Size K
We also investigate the impact of codebook size K. In Table
12, we report results using codebook sizes ranging from
16 to 8192 on both WorldPose and ProSoccer. As shown


                                                                                        9

