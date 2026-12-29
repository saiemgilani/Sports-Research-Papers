<!-- source: library/preprints/arXiv/2026/2026 - LoL-GPT A Knowledge-Driven MLLM Framework for Teamfight Detection and Tactical Analysis in League of Legends - Grigoryan et al.pdf -->
<!-- item: https://arxiv.org/abs/2612.45128 -->
<!-- authors: Grigor Grigoryan, Cesar O. Diaz, Jordi Sanchez-Riera -->
<!-- machine conversion from the stored PDF via pdftotext, 2026-12-29; equations, tables and figures are NOT preserved - consult the PDF for those -->

# LoL-GPT: A Knowledge-Driven MLLM Framework for Teamfight Detection and Tactical Analysis in League of Legends

                                         IEEE                                                                                                                                    1




                                            LoL-GPT: A Knowledge-Driven MLLM Framework for Teamfight
                                                        Detection and Tactical Analysis in League of Legends
                                                                            Grigor Grigoryan∗ , Cesar O. Diaz† , Jordi Sanchez-Riera∗
                                                                        ∗ Institut de Robòtica i Informàtica Industrial (IRI), CSIC-UPC
                                                                                                   † Omashu S.L




                                            Abstract—Teamfights are a central aspect of League of Legends
                                         (LoL), governing coordinated engagements between teams and
                                         often determining match outcomes. Although Multimodal Large
                                         Language Models (MLLMs) have achieved strong performance
arXiv:2612.45128v1 [cs.CV] 28 Dec 2026




                                         in general video understanding, they lack the domain-specific
                                         knowledge required to model the complex interactions underlying
                                         competitive gameplay, limiting their usefulness for tactical esports
                                         analysis. We propose LoL-GPT, a framework that injects struc-
                                         tured LoL knowledge into MLLMs to enhance their reasoning
                                         over gameplay dynamics. The approach is trained in incremental
                                         steps: first, the model learns to detect key in-game entities;
                                         second, it is aligned with semantic supervision to ground the
                                         notion of teamfights using curated textual annotations. Building
                                         on this domain adaptation, we perform downstream analysis of
                                         detected teamfights, including outcome prediction. Furthermore,          Question:
                                         we incorporate spatial positional information to identify mean-
                                         ingful formations and tactical patterns associated with successful       1. How many champions are in the scene?
                                         engagements. We evaluate each component through comprehen-               2. Are they engaged in a teamfight?
                                         sive quantitative and qualitative experiments. Results show that         3. Which will be the outcome of the teamfight?
                                         LoL-GPT consistently outperforms state-of-the-art MLLMs on
                                         teamfight understanding and outcome prediction, yielding more                             Vanilla                            LoL-GPT
                                         accurate and interpretable analyses. These findings demonstrate
                                         the effectiveness of domain-adapted multimodal models for fine-                           MLLM                               MLLM
                                         grained esports analytics.                                               Answer:                           Answer:
                                           Index Terms—Multimodal learning Gameplay video analysis                1. 5 champions.      ❌            1. 3 champions.     ✅
                                         Tactical coaching Object detection Large Language Models                 2. Yes, because ... ❌             2. No, because... ✅
                                         Graph-based prediction E-sports analytics
                                                                                                                  3. Turret is moving. ❌            3. – (no teamfight)

                                                                I. I NTRODUCTION                                Fig. 1: Comparison of Vanilla MLLM and LoL-GPT for
                                            The rapid growth of competitive electronic sports (e-sports)        Teamfight Analysis.
                                         has reshaped modern entertainment and professional gam-
                                         ing, with League of Legends (LoL) standing out as one of
                                         the most complex and widely played titles. As a real-time,             meaningful and actionable insights. Traditional approaches
                                         multi-agent strategy game, LoL requires players to integrate           typically rely on handcrafted rules, object detection, or iso-
                                         high-level decision-making with precise mechanical execution           lated event recognition, focusing on low-level metrics such as
                                         across multiple phases, including laning, objective control, and       kills, gold differences, and objectives. While useful, these ap-
                                         coordinated team engagements. Each match features two teams            proaches fail to capture higher-level strategic constructs—most
                                         of five players selecting champions with distinct abilities and        notably teamfights—which are central to determining match
                                         roles, creating a highly dynamic environment characterized             outcomes. The intrinsic characteristics of LoL further com-
                                         by rich combinatorial interactions and long-term temporal              plicate this problem. Key information is often embedded in
                                         dependencies. Success in LoL emerges from the interplay of             challenging visual regions such as the minimap, which encodes
                                         individual skill, team coordination, spatial positioning, and          player positioning, vision, and map control but is difficult for
                                         adaptive decision-making under uncertainty. The increasing             standard vision models to interpret [3], [4]. Additionally, visual
                                         availability of professional match recordings and live broad-          variability across a large roster of champions and cosmetic
                                         casts has consequently opened new opportunities for auto-              skins hinders robust recognition. Crucially, decisive events
                                         mated gameplay analysis and tactical insight generation [1],           such as teamfights unfold over extended temporal horizons,
                                         [2].                                                                   requiring models capable of reasoning over sequences rather
                                            Despite this data availability, existing automated analysis         than individual frames. The scarcity of annotated datasets for
                                         methods remain limited in their ability to extract semantically        such high-level concepts further exacerbates these challenges.
                                                                                              0000–0000/00$00.00 © 2021 IEEE

IEEE                                                                                                                             2



   Recent advances in Large Language Models (LLMs) and                                 II. R ELATED W ORK
multimodal learning provide a promising direction for over-
                                                                  A. Sports Analysis
coming these limitations. Multimodal Large Language Models
(MLLMs) have demonstrated strong performance in general              There has been growing interest in the analysis of sports to
vision–language tasks [?], [5], yet they lack the domain-         improve the performance of teams and individual athletes. In
specific knowledge required to reason about complex e-sports      many cases, game recordings followed by post-match analysis
scenarios. In particular, they struggle to capture structured     provide valuable insights into both opponents’ strategies and
gameplay concepts such as teamfights, limiting their appli-       one’s own performance. When properly analyzed, this infor-
cability to tactical analysis.                                    mation can be leveraged to propose tactical, technical, and
                                                                  individual improvements.
   To address this gap, we propose LoL-GPT, a domain-                Sports analysis can be conducted at multiple levels. In
adapted multimodal framework that incrementally equips an         many sports, a common approach involves detecting objects
MLLM with structured knowledge of LoL gameplay. Figure            or players along with their corresponding poses [6]. This is
1 illustrates the limitations of a vanilla MLLM compared to       particularly relevant in combat sports [7]–[10], where body
the proposed LoL-GPT framework in answering key gameplay          orientation and posture play a crucial role. In team sports such
analysis questions. The proposed approach operates in three       as soccer, these detections are often complemented by more
stages. First, the model is trained to detect key in-game         advanced cues, including player tracking [10], [11], trajectory
entities and player presence from visual inputs. Second, the      prediction [12], and temporal analysis [13].
notion of a teamfight is explicitly introduced through curated
                                                                     Beyond the analysis of in-game elements, other approaches
textual supervision, enabling semantic grounding and reliable
                                                                  aim to extract higher-level statistical information, such as the
identification of such events. Third, temporal dynamics are
                                                                  number of goals, match outcomes, and other performance-
modeled using an LSTM module integrated within the MLLM
                                                                  related metrics [14]. These data-driven methods provide com-
to predict teamfight outcomes based on evolving multimodal
                                                                  plementary insights that support performance evaluation and
representations.
                                                                  strategic decision-making.
   Beyond detection and prediction, we further incorporate           More recently, the emergence of transformer architectures
spatial reasoning by modeling player positions during team-       and large pre-trained language models has further extended
fights as graphs, where nodes correspond to players and edges     these approaches by enabling the integration of natural lan-
encode positional relationships. Spectral graph embedding         guage into sports analytics. As a result, research efforts have
techniques are applied to these representations to identify       increasingly shifted toward leveraging these models to en-
and characterize tactical formations associated with successful   rich data-driven analysis with textual descriptions, contextual
engagements. This combination of multimodal perception,           reasoning, and more interpretable insights. Recent work has
temporal reasoning, and graph-based analysis enables the          also begun exploring multimodal large language models for
extraction of interpretable and actionable insights linking       end-to-end sports video understanding and reasoning, such as
positioning strategies to competitive outcomes.                   DeepSport [15], which introduces an agentic reinforcement
                                                                  learning framework for comprehensive sports video analysis.
  The main contributions of this work are as follows:
                                                                  Related efforts further investigate benchmark construction and
                                                                  temporal reasoning in sports videos, including SportR [16] and
  • We propose LoL-GPT, a domain-adapted MLLM frame-              tool-augmented video reasoning frameworks such as VITAL
    work that integrates visual, textual, and temporal learning   [17].
    to enable teamfight detection, understanding, and out-
    come prediction in LoL.
  • We introduce a multimodal pipeline that explicitly            B. MLLMs applied to sports
    grounds high-level gameplay concepts (e.g., teamfights)          Recent advances have increasingly focused on instruction
    within an MLLM, improving its capability for tactical         following Multimodal Large Language Models (MLLMs),
    reasoning in e-sports scenarios.                              which unify multimodal perception and language generation
  • We develop a graph-based representation of player posi-       within a single autoregressive framework. Representative mod-
    tioning and apply spectral analysis to uncover effective      els such as Flamingo [18], BLIP 2 [19], and PaLM E [20]
    tactical formations associated with teamfight success.        combine pretrained vision encoders with frozen or lightly
  • We present a new annotated dataset of teamfights, in-         adapted LLM backbones, enabling efficient multimodal rea-
    cluding temporal segments, semantic descriptions, and         soning while preserving strong linguistic priors. Building upon
    outcome labels, to support training and evaluation of         this paradigm, more recent open weight models, including
    high-level gameplay understanding.                            LLaVA [21], Video LLaMA [?], and InternVL [2], extend
                                                                  these capabilities to video understanding and spatiotemporal
  Overall, this work establishes a foundation for domain-         reasoning through the incorporation of frame level and tem-
aware, interpretable, and semantically rich automated anal-       poral representations.
ysis in competitive multiplayer online battle arena games,           Leveraging these advancements, a growing body of work
advancing the application of multimodal learning in e-sports      applies MLLMs to the automatic generation of sports descrip-
analytics.                                                        tions and live commentary during gameplay [22]–[25]. More

IEEE                                                                                                                               3



recent approaches have further explored video-language rea-        on aggregate match-level features, this setting requires fine-
soning in structured and long-horizon settings, including large-   grained spatiotemporal understanding of player positioning,
scale video MLLM benchmarks and agentic video reasoning            interactions, and tactical context. Such predictions are not
frameworks such as Video-MME [26] and EgoSchema [27].              merely descriptive but prescriptive, offering actionable tactical
These works highlight the importance of temporal grounding         insights that can inform decision-making during gameplay and
and multi-event reasoning in complex video understanding           support performance improvement in future matches.
tasks, which directly transfers to sports analytics.
   However, because each sport exhibits distinct dynamics,                                III. M ETHOD
rules, and spatial structures, general-purpose MLLMs often            To enable tactical analysis of League of Legends (LoL)
require further specialization. To this end, several approaches    gameplay, we propose a framework that transfers LoL-
enhance these models by integrating traditional computer           specific knowledge into a Multimodal Large Language Model
vision components—such as player and ball detection or track-      (MLLM), as illustrated in Figure 2. First, a backbone MLLM
ing modules—into the multimodal pipeline [28]. These hybrid        is adapted to the LoL domain to detect in-game entities,
systems leverage structured spatial representations to improve     with a particular emphasis on identifying teamfights. The
reasoning about player interactions and tactical formations,       detected teamfights are then analyzed using a Long Short-
leading to more accurate and context-aware sports narratives.      Term Memory (LSTM) model to predict their outcomes.
   Despite their strong performance on general-purpose bench-
marks, MLLMs often struggle in specialized domains such as         A. League of Legends Game Concepts
sports and e-sports analytics. These domains exhibit highly           League of Legends (LoL) is a multiplayer online battle arena
structured rules, dense visual scenes, domain-specific termi-      (MOBA) game played between two teams, Tb (blue) and Tr
nology, and temporally extended interactions that are under-       (red), each consisting of five players, i.e., |Tb | = |Tr | = 5.
represented in generic pretraining corpora. Prior work has         Each player pi ∈ Tb ∪ Tr controls a single champion ci , and
shown that vanilla MLLMs frequently rely on superficial            the objective of the game is to destroy the opposing team’s
visual cues or hallucinate incorrect explanations when ap-         Nexus. Matches are played on a fixed map with three lanes
plied to complex game environments [5]. This limitation is         (top, mid, bottom) and surrounding jungle areas, and typically
particularly pronounced in Multiplayer Online Battle Arena         last between 25 and 45 minutes.
(MOBA) games such as League of Legends, where critical                Gameplay consists of interactions among multiple entities,
information is encoded in small-scale visual elements, implicit    including minions mj , which spawn periodically and advance
spatial relationships, and long-horizon tactical dependencies.     along lanes, turrets τk , which provide automated defense at
                                                                   fixed locations, and neutral objectives ol located in the jungle.
C. E-sports Analysis                                               The game is visualized through a fixed top-down perspective
   Many of the techniques originally developed for the analysis    (see Fig. 1), where the main screen displays champions,
of traditional sports have been successfully transferred to the    structures, and combat effects within the team’s vision range.
e-sports domain, enabling the automatic generation of game         A complementary low-resolution minimap provides a symbolic
descriptions [29]–[32] as well as visualizations that facilitate   global view of the battlefield, encoding approximate champion
inspection and post-game analysis [33]. These approaches           locations, objective states, and vision information, albeit with
are especially effective for e-sports that closely resemble        limited spatial precision.
traditional sports in terms of structure and gameplay dynamics.
However, other e-sports exhibit fundamentally different me-           Teamfight Definition. A teamfight is defined as a tempo-
chanics, temporal dynamics, and rule systems, which limit the      rally bounded interval [ts , te ] during which multiple cham-
direct applicability of conventional sports analytics methods.     pions from both teams are simultaneously engaged in combat
   League of Legends (LoL) exemplifies this latter category,       within a localized spatial region. Let C(t) ⊆ Tb ∪Tr denote the
as its complex, multi-agent interactions and non-linear game       set of champions participating in combat at time t. A teamfight
dynamics necessitate specialized analysis techniques. Prior        occurs if
work has explored video captioning for LoL gameplay [34],                             |C(t)| ≥ θp ∀t ∈ [ts , te ],             (1)
the modeling of player performance through game-specific           where θp is a minimum participation threshold (typically
metrics [35], [36], and match outcome prediction using struc-      θp ≥ 4), and the pairwise distances between participating
tured statistical features such as kill counts within logistic     champions remain below a spatial threshold θd . Teamfights
regression frameworks [37]. While these studies provide valu-      represent strategically decisive moments that often determine
able insights, they predominantly rely on either global match      objective control or match momentum.
statistics or post-hoc analysis.
   In contrast, outcome prediction from partial and localized      B. LoL-GPT Framework
gameplay segments—such as teamfights—remains largely un-
                                                                       Input processing. Given a gameplay video V = {It }N t=1
explored, particularly in the context of multimodal reasoning.
                                                                   of League of Legends, consisting of N frames, we first par-
To the best of our knowledge, no existing approach leverages
                                                                   tition the video into a sequence of non-overlapping temporal
Multimodal Large Language Models (MLLMs) to predict
                                                                   intervals of fixed duration s = 5 seconds. Let
match outcomes based on partial video observations of team-
fights. Unlike prior outcome prediction methods that operate                               S = {S (q) }Q
                                                                                                       q=1 ,                    (2)

IEEE                                                                                                                                 4




                                 LoL Entities Detection                  LoL Concepts                     Graph Construction




                              + Champions                          Teamfight Definition              Fight Outcome Prediction
                              + Minions                              + Team A, Team B                  + LSTM with Player's
          ...




                              + Turrets                              + At least 2 champions          position, distance, ...
                              + ...                                  + ...


                                    Multimodal Fusion and Reasoning (LoL-GPT)                            Teamfight Analysis

Fig. 2: LoL-GPT Framework. Given a sequence of frames from a League of Legends match, the proposed framework first
identifies key game entities and teamfight-related concepts, and subsequently performs a detailed analysis of the detected
teamfight.

                                      t(q)
where each segment S (q) = {It } e (q) corresponds to a             base model’s general reasoning capabilities, we apply Low-
                                       t=ts
contiguous set of frames within one temporal interval.              Rank Adaptation (LoRA) to obtain the domain-adapted model
   Object detection. For each frame of the video sequence,          M. During training, the model is fed the subsampled images
first we train an object detector with the main elements of the     alongside the corresponding textual analyses, learning to asso-
game. For each frame It ∈ S (q) , detect a set of LoL-specific      ciate temporal visual patterns with complex in-game concepts.
visual entities                                                        LoL-GPT Inference. The resulting model, LoL-GPT, is
                                 (k)
                        Ot = {ot }K                                 capable of handling complex multimodal queries regarding
                                     k=1 ,
                                      t
                                                            (3)
                                                                    gameplay dynamics. Given an input video segment, users can
where detected objects include champions ci , minions mj ,          query the model to: (1) Identify and localize specific objects
dragons di and neutral monsters nmi .                               and entities appearing across individual frames; (2) Evaluate
  For each temporal segment S (q) , predict a binary label          whether the overall segment constitutes a teamfight; and (3)
                                                                    Generate natural language explanations detailing the strategic
                        z (q) ∈ {0, 1},                      (4)    rationale behind its classification.
where z (q) = 1 indicates that the interval corresponds to a
teamfight, according to the definition introduced in Eq 1, and      C. Teamfight Analysis
z (q) = 0 otherwise.                                                   After identifying teamfight segments, the framework transi-
   Textual Augmentation. To facilitate multimodal instruction       tions from visual-semantic grounding to deep spatial-temporal
tuning, each temporal segment is associated with a detailed         tracking. We evaluate this transition through two complemen-
textual annotation specifying whether the segment constitutes       tary tasks: (i) teamfight outcome prediction and (ii) positional
a teamfight and explaining the underlying criteria that support     pattern analysis. In this multi-stage pipeline, the teamfight
this classification.                                                intervals localized by LoL-GPT dictate the exact temporal
   To accommodate the memory limitations of the downstream          windows evaluated by the LSTM. The LSTM then uses the
Multimodal Large Language Model (MLLM), each video seg-             game-state positional metadata mapped during those intervals
ment is uniformly subsampled before training. Specifically, for     to model momentum and predict engagement success.
a segment of duration 5 seconds, we extract five representative        Teamfight Outcome Prediction. Due to memory con-
frames, corresponding to one frame sampled at the beginning         straints, LoL-GPT is limited to observing only five frames
of each second. This strategy preserves the temporal evolution      from a teamfight interval. While this restricted context is suffi-
of the gameplay while maintaining a manageable input size for       cient for extracting localized information, it is often inadequate
the model.                                                          for accurately predicting the final outcome of a teamfight, as
   The resulting multimodal training sample consists of the five    important temporal dependencies may span a longer period.
sampled frames representing the temporal segment together           To overcome this limitation, teamfight outcome prediction
with its corresponding textual annotation.                          is performed using a Long Short-Term Memory (LSTM)
   Multimodal domain adaptation via LoRA. To enable                 network. By processing the sequence of frames over time,
joint reasoning over individual frames and the video interval       the LSTM captures the temporal evolution of the engagement
as a whole, we adapt a general-purpose, GPT-architecture            and models long-range dependencies in gameplay dynamics,
MLLM (denoted as M0 to the LoL e-sports domain. To                  enabling a more comprehensive representation of the teamfight
ensure parameter-efficient fine-tuning while preserving the         and a more accurate estimation of its outcome.

IEEE                                                                                                                                      5



   The LSTM operates on a sequence of feature vectors en-                strategies, front-to-back formation structures, and other tactical
coding (i) the spatial configuration of each team’s champions            behaviors that influence teamfight performance.
and (ii) complementary team cohesion descriptors computed
at each time step.                                                       D. Collected training data
   Let pit denote the position of the i-th champion at time t,
                                                                            Due to the absence of publicly available datasets tailored
and let ct be the corresponding team centroid. We quantify
                                                                         to our target tasks, we collect a new dataset from YouTube
team cohesion using two complementary measures. First, the
                                                                         gameplay videos and annotate each video manually to generate
team spread is defined as the average distance of players to
                                                                         the ground truth. Since we have three different scenarios, the
the centroid:
                                                                         dataset is also divided in three different sections.
                       1 ∑︂
               St =          i = 1N ⃓pti − ct ⃓2 .
                                     ⃓        ⃓
                                                           (5)              Object detection scenario. We sample 500 frames from
                      N                                                  a diverse set of League of Legends matches and manually
    Second, we compute the convex hull Ht of the set of                  annotate six semantically meaningful classes: red team cham-
team member positions at time t, defined as the smallest                 pions (734 instances), blue team champions (719 instances),
convex polygon that contains all players. Formally, let P t =            red team minions (1,095 instances), blue team minions (1,002
pt1 , . . . , ptn denote the set of player coordinates at time t; then   instances), dragons (10 instances), and neutral monsters (47
Ht = Conv(P t ), where Conv(·) denotes the convex hull                   instances). These categories are chosen to capture the most
operator computed using a standard algorithm (e.g., Graham               strategically relevant in-game entities. To evaluate the YOLO
scan or monotone chain). We then define the formation area               architecture, we apply a 90/10 train–test split. The LoL-GPT
as Area(Ht ), which captures the spatial footprint of the team           model, in contrast, is trained using an 80/20 data split.
formation.                                                                  Teamfight detection scenario. We use several recordings
    Lower values of S t and Area(Ht ) indicate more com-                 from YouTube of approximately 6-hour gameplays. These
pact and coordinated team formations, whereas higher values              videos are divided in segments of 5 seconds, and then 144
correspond to more dispersed configurations. In addition, we             of these segments is annotated. Each annotation contains two
include the number of active players per team at each time               types of data. The first is a binary label indicating whether the
step to account for variations in participation during the               video segment contains a teamfight. The second is a textual
engagement.                                                              description explaining the rationale behind the assigned label.
    Graph clustering. To further analyze teamfight dynamics,             Among the 144 annotated segments, 112 are allocated to the
we perform graph clustering over champion spatial configu-               training set, while the remaining 32 are reserved for testing.
rations in order to identify positional patterns associated with            Teamfight outcome prediction scenario. We annotate 224
successful engagements.                                                  additional 5-second video segments, of which 78 correspond
    For each time step t, we model each team as a fully                  to ties, 72 to red team victories, and 74 to blue team victories.
connected spatial graph                                                  For each video segment, the position of each player is tracked
                                                                         where is annotated as a graph the position of the champions
                         G(t) = (V, E(t)),                        (6)    of each team along with other metrics such as team-level
   where each node vi ∈ V corresponds to a champion ci , and             movement variance, measures of team cohesion, the number of
each edge eij ∈ E(t) encodes the spatial relationship between            actively engaged champions, spatial dispersion, and inter-team
champions ci and cj , typically defined via their pairwise               interaction features such as centroid distances and relative
Euclidean distance in the game space.                                    positional advantages, enabling effective modeling of temporal
   Given the sequence of graphs extracted over the duration of           and strategic dynamics [38].
a teamfight, we apply a spectral embedding technique to obtain
a low-dimensional representation of each graph that captures                                   IV. E XPERIMENTS
the underlying structure of team formations. Specifically, for              We evaluate the proposed LoL-GPT model and compare
each graph Gt = (V, E t ), we construct the (normalized) graph           it against three MLLM: Llama-3.2-11B-Vision-Instruct [39],
Laplacian Lt = I − (Dt )−1/2 At (Dt )−1/2 , where At is the              Qwen2.5-7B-Instruct [40] and InternVL [2]. Each model is
adjacency matrix and Dt is the corresponding degree matrix.              tested in two differend scenarios: (1) LoL entities detection
We then compute the first d eigenvectors associated with                 and (2) LoL teamfight detection and definition. To the best
the smallest non-zero eigenvalues of Lt , forming the spectral           of our knowledge, there is currently no existing method
embedding matrix U t ∈ R|V |×d . Each graph is represented by            in the literature capable of performing end-to-end teamfight
a pooled embedding derived from U t , which is subsequently              detection from raw gameplay video; therefore, we establish a
clustered to identify recurring tactical configurations and po-          performance benchmark by providing a comparison with this
sitioning patterns. In our experiments, we set the number                baseline vanilla MLLM. Our evaluation covers four distinct
of clusters to K = 4, corresponding to distinct formation                areas: First, we assess the model’s ability to detect in-game
archetypes observed in the data.                                         entities essential to League of Legends, such as champions,
   By analyzing the distribution of these clusters across win-           dragons, neutral monsters and minions. Second, we analyze
ning and losing teamfights, we identify spatial arrangements             its performance in identifying teamfights within continuous
that are strongly correlated with successful outcomes. This              gameplay segments. Third, we evaluate its capacity to predict
analysis provides insights into team coordination, spacing               teamfight outcomes, categorized as a win for the blue team, a

IEEE                                                                                                                                         6



           Semantic Class         YOLOv8s    YOLOv8l                 Semantic Class    LLaMA-3.2   InternVL2   Qwen2.5-VL   LoL-GPT (Ours)
                                                                     Champion (red)       26%        15%          11%            61%
           Champion (red team)      58%        76%                   Champion (blue)      28%        25%          25%            76%
           Champion (blue team)     68%        75%                   Dragon              100%        93%          98%           100%
           Dragon                  100%       100%                   Minion (red)         26%        27%          27%            43%
           Minion (red team)        36%        41%                   Minion (blue)        38%        32%          23%            41%
           Minion (blue team)       46%        46%                   Neutral monster     90%         93%          92%            93%
           Neutral monster          93%        93%
                                                                    TABLE II: Object detection scenario. Accuracy across dif-
TABLE I: Object detection scenario. Accuracy across se-             ferent MLLMs.
mantic classes for YOLOv8s and YOLOv8l methods

                                                                    the classification head to mitigate overfitting. An attention
win for the red team, or a tie. Finally, we conduct a deeper        mechanism computes a context vector as a weighted sum of
analysis of player tactics using spectral graph embedding           the LSTM outputs across all time steps. This representation
techniques to identify the specific spatial configurations and      is passed through two fully connected layers with batch
tactical formations associated with higher victory rates.           normalization and ReLU activation, followed by a softmax
                                                                    layer that outputs probabilities for three classes: blue win,
A. Implementation Details                                           red win, and tie. The outcome predictor is trained using the
                                                                    Adam optimizer with a learning rate of 1 × 10−3 and a weight
   The LoL-GPT model is based on the Llama 3.2 11B Vision-          decay of 1×10−4 , optimizing a categorical cross-entropy loss.
Instruct architecture and is fine-tuned using parameter-efficient   Training is conducted with a batch size of 8 on two GPUs,
fine-tuning (PEFT) with Low-Rank Adaptation (LoRA). To              with a total training time of approximately 5 hours.
reduce memory requirements and improve computational effi-
ciency, 4-bit quantization is applied via QLoRA, employing
the NF4 quantization scheme with FP16 computation. All              B. Results
training experiments are conducted on a server equipped with           1) Object Detection Scenario: Table I, show the results of
four NVIDIA A10 GPUs, each with 24 GB of memory.                    two trained YOLOv8 variants [41], [42] on six different LoL
   Object detection. For object detection, a YOLOv8l model          entities. We observe that large and visually distinctive objects
[41] is fine-tuned on a custom annotated dataset comprising         such as dragons and neutral monsters achieve near-perfect
key in-game entities, partitioned into training and validation      accuracy, while smaller and more numerous entities such as
subsets using an 80%/20% split, with each image associated          minions exhibit lower performance. This disparity highlights
with corresponding YOLO-format bounding box annotations.            the challenges associated with scale variation, object density,
The model is initialized with weights pretrained on the COCO        and visual similarity in the dataset.
dataset and subsequently optimized for 350 epochs using the            In Table II, we show the results of our LoL-GTP model
AdamW optimizer with an initial learning rate of 8 × 10−4 ,         compared with other three MLLM models on the same number
a batch size of 16, and an input resolution of 896 × 896,           of classes. The results indicate substantial improvements for
while data loading is performed using four worker threads.          complex classes such as champions, with gains of up to
All experiments are conducted on a single GPU, with the total       +48%, underscoring the effectiveness of multimodal reasoning
training time amounting to approximately 2 hours.                   in disambiguating visually similar entities. In contrast, more
   Teamfight detection. For teamfight detection, the model is       limited improvements are observed for minions and neutral
trained for 10 epochs using two GPUs, with a total training         monsters, which can be attributed to their small size, high
time of approximately 5 hours. Training is conducted with a         spatial density, and frequent occlusions, as well as the already
per-device batch size of 3 and gradient accumulation over 4         strong baseline performance in the case of neutral monsters.
steps, resulting in an effective batch size of 12. The AdamW        The dragon class achieves almost perfect detection accuracy
optimizer is employed with a learning rate of 2 × 10−4 and          in all evaluated models, likely due to its rarity, large scale,
a constant learning rate scheduler, while gradient checkpoint-      and highly distinctive visual appearance, which allow it to be
ing is enabled to further reduce memory consumption. The            easily localized and distinguished from other in-game entities,
model is trained on a custom multimodal dataset composed            particularly minions.
of image–text pairs, where visual inputs are combined with             Champions show relatively high detection accuracy com-
structured conversational prompts. A custom data collator           pared to minions, despite their variability in appearance. This
is implemented to process both modalities, ensuring proper          suggests that their larger size and more distinctive visual
alignment between image tokens and corresponding textual            features contribute positively to detection performance. In
tokens during training.                                             Figure 3, we present a qualitative comparison between LoL-
   Teamfight outcome prediction. For teamfight outcome              GPT and existing MLLMs on real gameplay images. While
prediction, we employ a temporal model based on a 4-layer           LoL-GPT reliably identifies and correctly counts the entities in
bidirectional LSTM with 1024 hidden units per direction. The        the scene, baseline methods fail to provide accurate responses.
model processes input sequences of 32 frames (approximately            2) Teamfight detection scenario: Table III compares
1.07 seconds at 30 FPS), enabling the capture of short-             the performance of three multimodal foundation
term tactical dynamics while limiting temporal dilution. A          models—LLaMA-3.2, InternVL2, and Qwen2.5-VL—with
dropout rate of 0.3 is applied between LSTM layers and within       the proposed LoL-GPT model using four standard language

IEEE                                                                                                                                                                                                7




                                         Q: How many red team champions do you                                                         Q: How many blue team champions do you
                                         see?                                                                                          see?

                                         GT                  4                                                                         GT                      2
                                         LLama-3.2-11B       3                                                                         LLama-3.2-11B           3
                                         Qwen2.5             3                                                                         Qwen2.5                 1
                                         InternVL            2                                                                         InternVL                4
                                         LoL-GPT             4                                                                         LoL-GPT                 2

                                         Q: How many red team minions do you see?                                                      Q: How many blue team minions do you see?


                                         GT                  5                                                                         GT                      5
                                         LLama-3.2-11B       7                                                                         LLama-3.2-11B           4
                                         Qwen2.5             4                                                                         Qwen2.5                 7
                                         InternVL            6                                                                         InternVL                3
                                         LoL-GPT             5                                                                         LoL-GPT                 5


Fig. 3: Object detection scenario. We present four examples of LoL-GPT performing entity detection within a given frame.
While the vanilla model fails to identify these entities accurately, our model successfully detects them across all instances.


Model                           BLEU-1 BLEU-2 METEOR ROUGE-L
Llama-3.2-11B-Vision-Instruct   0.1722   0.0714          0.1552       0.1814
InternVL2-5-8B                  0.1249   0.0778          0.1166       0.1053
Qwen2.5-VL-7B-Instruct          0.1051   0.0617          0.0998       0.0923
Fine-tuned (Ours)               0.3197   0.1944          0.3053       0.3186

TABLE III: Teamfight detection scenario. Performance com-
parison of LLaMA-3.2, InternVL2, Qwen2.5-VL, and the fine-                           Q: Is this a teamfight?                                Q: Is this a teamfight?
tuned model on teamfight explanation generation tasks.                               GT: Yes, this is a teamfight. The red team engages     GT: No, this is not a teamfight. While three red
                                                                                     with five champions against four from blue, but they   champions are attacking a blue champion and their
                                                                                     fail to secure key positioning or control important    tower, the blue team does not have at least three
                                                                                     areas, preventing a clear advantage.                   champions actively involved in the fight.
                                                                                     LLama-3.2-11B: This is not a team fight in League      LLama-3.2-11B: This is a clip from the League of
generation metrics: BLEU-1, BLEU-2, METEOR, and                                      of Legends. The player in the image appears to be      Legends game.The clip shows a teamfight, as
                                                                                     playing a champion who is a tank, and there are no     evidenced by the fact that both teams are gathered in
ROUGE-L. These metrics are widely used in multimodal and                             other players on the screen. ❌                         a group, suggesting a coordinated strategy or
                                                                                                                                            objective. ❌
natural language generation tasks to evaluate how closely the                        Qwen2.5: No, this is not a teamfight as there are
                                                                                     fewer than three champions from each team actively     Qwen2.5: Yes, this is a League of Legends
generated responses match human-written references.                                  engaged.❌                                              teamfight. Both teams are actively engaged in
                                                                                     InternVL: No, this is not a teamfight in League of     combat, using their abilities and skills while
   Each metric captures a different aspect of language perfor-                       Legends. The image shows a star-shaped object and      contesting space and objectives, which is typical of
                                                                                     not any in-game champions or combat. ❌                 a teamfight scenario in the game. ❌
mance. BLEU-1 and BLEU-2 measure word-level and phrase-                              LoL-GPT: Yes, this is a teamfight, with four           InternVL: Yes, this appears to be a League of
                                                                                                                                            Legends teamfight, with multiple champions from
level overlap, respectively, assessing lexical accuracy and                          champions on each side actively engaged. The red
                                                                                                                                            both teams engaged in combat nearby. ❌
                                                                                     team currently has the advantage thanks to better
local coherence. METEOR evaluates semantic similarity by                             positioning and higher health. ✅                       LoL-GPT: Although the clip begins with three red
                                                                                                                                            team champions attacking the blue tower, it is not a
considering synonymy, stemming, and word alignment, often                                                                                   full teamfight because only one blue champion is
                                                                                                                                            actively engaged. ✅
showing stronger agreement with human judgments. ROUGE-
L measures the longest common subsequence between gen-
erated and reference texts, reflecting content preservation and
                                                                                    Fig. 4: Teamfight detection scenario. Qualitative comparison
sentence-level structure.
                                                                                    of teamfight detection and explanation in League of Legends.
   The results indicate that LoL-GPT achieves the best per-                         When presented with the same gameplay frame and user
formance across all evaluated metrics, surpassing the baseline                      query, our fine-tuned model accurately identifies the teamfight
models by a considerable margin. This improvement highlights                        and provides a context-aware explanation. In contrast, the
the importance of integrating domain-specific knowledge into                        base model fails to classify the scene correctly and offers
MLLMs, as such knowledge enables a deeper understanding of                          an irrelevant explanation. This comparison highlights how
the game’s underlying mechanics and contextual interactions.                        domain-specific fine-tuning enhances both perceptual accuracy
Consequently, the model can generate responses that are                             and logical reasoning.
more accurate, coherent, and aligned with expert-level game
understanding.
   To further highlight the differences between the evaluated
methods, we provide a qualitative analysis in Figure 4. This                        These observations demonstrate the model’s enhanced ability
figure presents the input query, the ground-truth description                       to reason about complex in-game situations and generate
used during LoL-GPT training, and the responses generated by                        detailed, contextually accurate descriptions. In contrast, the
each model. As can be observed, LoL-GPT not only correctly                          baseline models often fail to recognize key events or provide
identifies the occurrence of a teamfight but also captures                          incomplete and generic explanations, reflecting their limited
important tactical details, including champion engagement                           understanding of the game’s dynamics and lack of domain-
patterns, player positioning, and relative health conditions.                       specific contextual knowledge.

IEEE                                                                                                                               8




                                                                       Cluster 0       Cluster 1       Cluster 2      Cluster 3




Fig. 5: Outcome prediction scenario. Classification accuracy
as a function of the number of input frames used for prediction.
Results are shown for both the proposed model and a baseline
approach. Each model performs inference using only the
first N frames of each video, illustrating how classification      Fig. 6: Positional analysis. The top row shows the mean
performance changes as more temporal information becomes           cluster graph configuration, while the bottom row shows
available.                                                         the number of frames in which each team’s champions are
                                                                   assigned to each of the four clusters.

   Additional qualitative analysis reveals that the fine-tuned
model is more robust when answering follow-up questions            both using accuracy, precision, recall, specificity, and F1-
focused on tactical assessment rather than numerical scores.       score. Overall, T-LSTM consistently outperforms U-LSTM
For example, when prompted with “Who is winning and                across most metrics, achieving a substantial improvement in
why? Don’t make attention to the score,” our LoL-GPT model         accuracy from 63.6% to 73.3% (+9.7 points). Precision also
correctly emphasizes positioning, engagement status, and rel-      increases from 17.5% to 24.1% (+6.6 points), indicating a
ative health of champions, whereas other baseline models           reduction in false positives and improved reliability of positive
frequently defaults to referring to scoreboard information or      predictions. This is reflected in the higher F1-score, which
misidentifying the engagement.                                     rises from 24.4% to 29.5% (+5.1 points), showing a better
                                                                   balance between precision and recall.
        Metric (%)    U-LSTM    T-LSTM     Improvement
                                                                      Despite these gains, recall slightly decreases, suggesting
        Accuracy        63.6      73.3        +9.7
        Precision       17.5      24.1        +6.6                 a modest reduction in sensitivity. Overall, while the trained
        Recall          40.0      38.0         -2.0                model is more conservative and better at avoiding false
        Specificity     67.7      79.4        +11.7                positives, it still struggles to reliably identify the correct
        F1-score        24.4      29.5        +5.1
                                                                   teamfight outcome. The relatively low F1-score indicates that
TABLE IV: Outcome prediction scenario. Performance com-            distinguishing between blue team wins, red team wins, and ties
parison between untrained LSTM (U-LSTM) and trained                from short 5-second teamfight segments remains a challenging
LSTM (T-LSTM) for teamfight outcome prediction, including          task, likely due to limited temporal information in the input
absolute improvements in percentage points.                        representation.
                                                                      To further analyze these results, we illustrate the evolution
   Beyond single-frame evaluations, the fine-tuned model also      of prediction accuracy over time for both the trained and
demonstrates improved temporal consistency across sequential       untrained LSTM models in Figure 5. Two key trends can be
frames within a teamfight, generating coherent narratives that     observed. First, prediction accuracy increases as the teamfight
describe the evolution of engagements over time. This aspect       progresses temporally. This behavior is expected, since later
is particularly important for downstream applications such         frames provide richer contextual information from the game-
as automated commentary generation and strategy analysis,          play, enabling more reliable predictions. Second, the trained
where accurate and temporally consistent understanding of          LSTM consistently outperforms the vanilla (untrained) model
teamfights is critical.                                            across all time steps. This improvement is also expected, as the
   3) Outcome prediction scenario: We present the results          trained model benefits from learned domain-specific represen-
for teamfight outcome prediction in Table IV. We compare           tations of League of Legends dynamics, whereas the vanilla
an out-of-the-box LSTM model (U-LSTM) with a trained               model lacks contextual understanding of game mechanics and
LSTM model fine-tuned on game data (T-LSTM), evaluating            therefore produces less informed predictions.

IEEE                                                                                                                                                         9



C. Tactical Analysis                                                             [5] F. Shiri, X.-Y. Guo, M. G. Far, X. Yu, R. Haf, and Y.-F. Li, “An empirical
                                                                                     analysis on spatial reasoning capabilities of large multimodal models,”
   Once we have trained a model capable of detecting and                             in EMNLP, 2024.
predicting teamfight outcomes, we perform a more in-depth                        [6] L. Bridgeman, M. Volino, J.-Y. Guillemaut, and A. Hilton, “Multi-person
analysis to leverage these capabilities for identifying optimal                      3d pose estimation and tracking in sports,” in CVPR Workshops, 2019.
                                                                                 [7] S. Ul Husan, M. Verano Merino, and E. Sarasola Nieto, “Semi-automatic
tactics and player positioning that maximize the probability                         estimation of body orientation in football,” in ACM Workshop on
of winning a teamfight. In this case, shown in Figure 6, we                          Multimedia Content Analysis in Sports, 2025.
apply spectral graph theory to the positions of each team’s                      [8] C. Lai, J. Mo, H. Xia, and Y. Wang, “FACTS: Fine-Grained Action
champions and perform clustering analysis on the resulting                           Classification for Tactical Sports,” CoRR, vol. abs/2412.16454, 2024.
                                                                                     [Online]. Available: https://arxiv.org/abs/2412.16454
graphs over time. This allows us to identify the most pre-                       [9] K. Shariatmadar and A. Osman, “AI-Enhanced Precision in Sport Taek-
dominant spatial configurations during teamfights. In the top                        wondo: Increasing Fairness, Speed, and Trust in Competition (FST.ai),”
row of the Figure 6, we present the mean clusters obtained                           arXiv:2507.14657, 2025.
                                                                                [10] E. Quinn and N. Corcoran, “Automation of computer vision applications
through spectral graph theory. The accompanying bar chart                            for real-time combat sports video analysis,” in ECIAIR, 2022.
shows the number of teamfights won by each team for each                        [11] F. Majeed, M. Nazir, K. Swart et al., “Real-time analysis of soccer
positional configuration of the champions. We find that the                          ball–player interactions using graph convolutional networks for en-
                                                                                     hanced game insights,” Scientific Reports, vol. 15, no. 1, 2025.
clusters associated with higher success rates tend to exhibit                   [12] Z. Wang, S. Xu, and W. Shi, “TrajSV: A Trajectory-Based Model for
champions positioned closer together, as well as a higher                            Sports Video Representations and Applications,” IEEE Transactions on
number of champions involved in the engagement, which is                             Circuits and Systems for Video Technology, vol. 36, no. 2, 2026.
consistent with intuitive gameplay dynamics.                                    [13] L. Sha, P. Lucey, Y. Yue et al., “Chalkboarding: A new spatiotemporal
                                                                                     query paradigm for sports play retrieval,” in IUI, 2016.
                                                                                [14] A. Rezaei and L. Wu, “Automated soccer head impact exposure tracking
                          V. C ONCLUSIONS                                            using video and deep learning,” Scientific Reports, vol. 12, 2022.
                                                                                [15] J. Zou, H. Xia, Z. Ye et al., “DeepSport: A Multimodal Large Lan-
   We introduced LoL-GPT, a novel knowledge-driven mul-                              guage Model for Comprehensive Sports Video Reasoning via Agentic
timodal framework designed to extract high-level strategic                           Reinforcement Learning,” arXiv:2511.12908, 2026.
intelligence from League of Legends teamfights. By systemat-                    [16] H. Xia, H. Ge et al., “SportR: A Benchmark for Multimodal Large
                                                                                     Language Model Reasoning in Sports,” in ICLR, 2026.
ically integrating domain-specific concepts into a foundational
                                                                                [17] H. Zhang, X. Gu, J. Li, and et al., “Thinking with videos: Multi-
Multimodal Large Language Model (MLLM), we bridge the                                modal tool-augmented reinforcement learning for long video reasoning,”
gap between raw visual data and nuanced tactical reasoning.                          arXiv:2508.04416, 2025.
Our framework demonstrates superior performance across                          [18] J.-B. Alayrac, J. Donahue, P. Luc et al., “Flamingo: a visual language
                                                                                     model for few-shot learning,” in NeurIPS, 2022.
two key tasks: (1) high-fidelity detection of in-game entities,                 [19] J. Li, D. Li, S. Savarese, and S. Hoi, “Blip-2: Bootstrapping language-
(2) semantic identification of teamfight engagements within                          image pre-training with frozen image encoders and large language
continuous gameplay. The trained model was then employed                             models,” in ICML, 2023.
                                                                                [20] D. Driess, F. Xia, M. S. M. Sajjadi, and et al., “PaLM-E: An embodied
for a comprehensive analysis of teamfights, exploring the rela-                      multimodal language model,” in ICML, 2023.
tionship between teamfight outcome prediction and the spatial                   [21] H. Liu, C. Li, Q. Wu, and Y. J. Lee, “Visual instruction tuning,” in
positioning of each team’s champions, thereby providing a                            NeurIPS, 2023.
more informative characterization of gameplay.                                  [22] X. Sheng, A. Yu, M. Zhang, G. An, J. Park, and K. Cho, “Integrating
                                                                                     temporal event prediction and large language models for automatic
   Although the proposed model establishes a solid foundation                        commentary generation in video games,” Mathematics, vol. 13, no. 17,
for automated e-sports analytics, several limitations remain                         2025.
to be addressed in future work. In particular, we intend                        [23] X. Li, Y. He, S. Zu, Z. Li, T. Shi, Y. Xie, and K. Zhang, “Multi-
                                                                                     modal large language model with rag strategies in soccer commentary
to integrate teamfight analysis directly into the model and                          generation,” in WACV, 2025.
broaden the tactical analysis currently based on champion po-                   [24] H. Xia, Z. Yang, J. Zou et al., “SPORTU: A Comprehensive Sports
sitioning to include additional in-game entities. Furthermore,                       Understanding Benchmark for Multimodal Large Language Models,” in
                                                                                     ICLR, 2025.
future developments will incorporate complementary sources                      [25] W. Tian, R. Lin, H. Zheng et al., “Sportsgpt: An llm-driven frame-
of information generated during matches, such as commentator                         work for interpretable sports motion assessment and training guidance,”
transcripts and minimap data, with the goal of enhancing the                         arXiv:2512.14121, 2025.
model’s analytical depth and overall performance. In addi-                      [26] C. Fu, K. Dai, Y. Luo et al., “Video-mme: The first-ever comprehensive
                                                                                     evaluation benchmark of multi-modal llms in video analysis,” in CVPR,
tion, future work will focus on improving teamfight outcome                          2025.
prediction, as accurately distinguishing between blue team                      [27] K. Mangalam, R. Akshulakov, and J. Malik, “EgoSchema: A Diagnostic
wins, red team wins, and ties from short 5-second segments                           Benchmark for Very Long-form Video Language Understanding,” in
                                                                                     NeurIPS, 2023.
remains a challenging problem that requires richer temporal                     [28] E. Yu, L. Zhao, Y. Wei et al., “Merlin: Empowering Multimodal LLMs
and contextual information.                                                          with Foresight Minds,” in ECCV, 2024.
                                                                                [29] D. Zhang, S. Wu, Y. Guo, and X. Chen, “Generating MOBA Game
                                                                                     Commentaries via Capturing Highlight Events from the Meta-Data,” in
                             R EFERENCES                                             EMNLP, 2022.
 [1] J. Kim, W. Lee, and J. Park, “Structured summarization of league of        [30] Q. Zhang, C.-Y. Chang, S.-J. Wu, H.-C. Chang, and D. S. Roy, “MMDL:
     legends match data optimized for large language model input,” Applied           a multi-modal deep learning for video highlight detection in sports,”
     Sciences, vol. 15, no. 13, 2025.                                                International Journal of Multimedia Information Retrieval, vol. 14,
 [2] Z. Chen, J. Wu, W. Wang et al., “Intern VL: Scaling up vision foundation        no. 2, 2025.
     models and aligning for generic visual-linguistic tasks,” in CVPR, 2024.   [31] N. Hayakawa, K. Shimari, K. Yamasaki, H. Hoshikawa, R. Tsuchida,
 [3] H. Zhu, “League of legends minimap detection tutorial,” https://github.         and K. Matsumoto, “Round Outcome Prediction in VALORANT Using
     com/Maknee/LeagueMinimapDetectionCNN, 2022.                                     Tactical Features from Video Analysis,” in IEEE Conference on Games
 [4] Farza, “DeepLeague,” https://github.com/farzaa/DeepLeague, 2018.                (CoG), 2025.

IEEE                                                                             10



[32] Z. Zhang, F. Cao, Y. Mo et al., “Game-MUG: Multimodal Oriented
     Game Situation Understanding and Commentary Generation Dataset,”
     arXiv:2404.19175, 2024.
[33] P. Xenopoulos, J. Rulff, and C. Silva, “ggViz: Accelerating Large-Scale
     Esports Game Analysis,” Proceedings of the ACM on Human-Computer
     Interaction, vol. 6, 10 2022.
[34] T. Tanaka and E. Simo-Serra, “Lol-v2t: Large-scale esports video
     description dataset,” in CVPR Workshop, 2021.
[35] A. X. Zhang and P. Naidu, “The sido performance model for league of
     legends,” arXiv:2403.04873, 2024.
[36] F. Bahrololloomi, S. Sauer, F. Klonowski, R. Horst, and R. Dörner,
     “A machine learning based analysis of e-sports player performances
     in league of legends for winning prediction based on player roles and
     performances,” in VISIGRAPP, 2022.
[37] J. Junior and C. Campelo, “League of legends: Real-time result predic-
     tion,” in Congresso Brasileiro de Inteligência Computacional, 2023.
[38] Z. C. Lipton, J. Berkowitz, and C. Elkan, “A critical review of recurrent
     neural networks for sequence learning,” arXiv:1506.00019, 2015.
[39] A. Dubey, A. Jauhri, A. Pandey et al., “The llama 3 herd of models,”
     arXiv:2407.21783, 2024.
[40] A. Yang, B. Yang, B. Hui et al., “Qwen2 technical report,”
     arXiv:2407.10671, 2024.
[41] R. Varghese and S. M., “Yolov8: A novel object detection algorithm
     with enhanced performance and robustness,” in ADICS, 2024.
[42] J. Redmon and A. Farhadi, “Yolov3: An incremental improvement,”
     arXiv:1804.02767, 2018.

