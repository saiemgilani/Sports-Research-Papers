<!-- source: library/preprints/arXiv/2026/2026 - Rule2Referee An Efficient Referee Framework for Functional Fitness via Rulebook and Video Alignment - Li et al.pdf -->
<!-- item: https://arxiv.org/abs/2612.04917 -->
<!-- authors: Fan Li, Zhengyi Lu, Lanyu Xu, Arun Iyengar, Yao Qiang -->
<!-- machine conversion from the stored PDF via pdftotext, 2026-12-04; equations, tables and figures are NOT preserved - consult the PDF for those -->

# Rule2Referee: An Efficient Referee Framework for Functional Fitness via Rulebook and Video Alignment

                                         Rule2Referee: An Efficient Referee Framework for
                                            Functional Fitness via Rulebook and Video
                                                            Alignment
                                                                        Fan Li1* , Zhengyi Lu1* , Lanyu Xu1 , Arun Iyengar2 , Yao Qiang1
                                                          1 Department of Computer Science and Engineering, Oakland University, Rochester Hills, USA
                                                                                  2 Intelligent Data Management and Analytics LLC, USA
arXiv:2612.04917v1 [cs.CV] 3 Dec 2026




                                        Fig. 1: Refereeing a shallow squat. General Vision-Language Models [36] struggle with fine-grained movement assessment,
                                        while threshold-based methods [31] lack explainability. Rule2Referee aligns rulebooks with movement videos to construct
                                        rule-linked evidence, enabling accurate, efficient, and consistent rep assessment.

                                           Abstract—In functional fitness, rulebooks define movement         tions and key requirements for assessing validity [13]. These
                                        boundaries and validity requirements, providing consistent stan-     publicly available standards provide consistent guidelines for
                                        dards for repetition (rep) segmentation and assessment. Existing     participants and evaluators, making assessment decisions eas-
                                        segmentation methods rely on learned periodic patterns or
                                        manually defined procedures that may not align with rule-            ier to follow and verify. Therefore, enabling AI-based frame-
                                        books. General Vision-Language Models (VLMs) struggle to             works to apply rulebooks is essential for reliable movement
                                        capture fine-grained movement and link rules to visual evidence,     assessment. However, existing methods still face challenges
                                        while existing coaching frameworks often rely on human-defined       in aligning rules with movement videos. General Vision-
                                        features or evaluation procedures, risking rule-inconsistent as-     Language Models (VLMs) can jointly process textual rules and
                                        sessments. Moreover, processing numerous video frames in-
                                        curs high token and computational overhead. To this end, we          videos, but often struggle to capture fine-grained movement
                                        propose Rule2Referee, an efficient referee framework aligning        details [17, 34] and link specific rules to visual evidence [25],
                                        rulebooks with videos for automated rep segmentation and             as shown in Fig. 1. Recent VLM- and large language model
                                        consistent assessment. A constrained Large Language Model            (LLM)-based movement assessment frameworks [14, 21, 38]
                                        (LLM)-based compilation derives a movement-specific Temporal         often rely on manually predefined kinematic features or eval-
                                        Phase Pattern (TPP) from rulebooks. A general matching method
                                        aligns TPP with kinematic trends to locate rep boundaries and        uation procedures rather than deriving them from rulebooks,
                                        rule-aligned keyframes. Then, a compact, rule-linked evidence        potentially causing inconsistencies with official standards and
                                        enables efficient LLM assessment. Experiments across multiple        limiting generalizability.
                                        datasets show a 22.7% relative reduction in rep counting nMAE
                                        on RepCountA and an improvement of 6.2 points in valid rep              In this work, we focus on functional fitness due to its well-
                                        assessment F1 on CFRep over the best baselines. Rule2Referee
                                        uses 3.7× fewer input tokens than video-based VLMs with higher
                                                                                                             defined and well-maintained movement standards. Unlike tra-
                                        accuracy. A collaborative edge deployment on Jetson Xavier           ditional Action Quality Assessment (AQA) tasks that evaluate
                                        and GPU workstation demonstrates Rule2Referee’s practical            the overall quality of a movement sequence [26, 40, 43],
                                        feasibility.                                                         functional fitness typically involves multiple repetitions (reps)
                                                              I. I NTRODUCTION                               of the same movement, requiring each rep to be segmented and
                                                                                                             individually assessed against specific rules. Existing methods
                                          In competitive sports, rehabilitation, and other standardized
                                                                                                             have limitations in supporting general and adaptive rep seg-
                                        activities, rulebooks define movement start and end condi-
                                                                                                             mentation. Learning-based methods [1, 12] detect reps through
                                          * Equal contribution. Email: {fanli,zhengyilu}@oakland.edu.        learned periodic patterns that may not align with rulebook-
defined boundaries. Rule-based methods [33] use predefined       TABLE I: Comparison of Rule2Referee with existing move-
movement conditions but often require manual configuration       ment assessment frameworks.
for each movement. These gaps highlight three challenges                                          LLM-FMS BioCoach AgentCoach KD-Judge Rule2Referee
                                                                 Comparison Dimension
in aligning movement rules with video for rep segmentation                                          [38]    [14]      [21]      [31]      (Ours)

and validity assessment. Challenge 1: How to automatically       Direct rulebook-based criteria                                   ✓         ✓
                                                                 Rule-aligned rep segmentation                                    ✓         ✓
derive movement-specific temporal patterns from rulebooks?       Sparse keyframe evidence            ✓                  ✓                   ✓
These patterns should capture key movement states and their      No fixed-threshold assessment       ✓                                      ✓
                                                                 Error explanations                  ✓        ✓         ✓                   ✓
temporal order without manual configuration. Challenge 2:
How to align rule-derived patterns with observed motion
to locate rep boundaries and rule-aligned keyframes? The
patterns define movement states but not their locations in       Neither directly predicts rep boundaries. DeTRC [22] predicts
video. Challenge 3: How to achieve accurate and efficient rep    rep intervals using dynamic queries, while MDL [33] counts
assessment? Processing numerous video frames with VLMs is        reps using manually defined movement phases. But, these
computationally expensive.                                       methods do not directly consider rulebook-defined boundaries.
   To address these challenges, we propose Rule2Referee, an      Other methods focus on rep segmentation. AIFit [10] uses pose
efficient referee framework for functional fitness that aligns   similarity and autocorrelation, while BioCoach [14] detects
rulebooks with movement videos to support automated rep          cycles through joint-angle peaks and valleys. AgentCoach [21]
segmentation and consistent assessment. Specifically, we use     aligns movements with reference reps using DTW. KD-
constrained LLM-based compilation to derive Temporal Phase       Judge [31] extracts kinematic features from rulebooks using
Pattern (TPP) with posture anchors and ordered transitions       LLMs but relies on manually designed boundary detection
from the rulebook. A general matching method then aligns         functions. Instead, a general matching method in Rule2Referee
TPP with frame-level kinematic trends to locate rep boundaries   aligns rulebook-derived TPPs with kinematic trends, enabling
and rule-aligned keyframes. This process automatically adapts    automatic rule-aligned rep segmentation and counting.
to new or updated movement rules without manually redesign-      Language models for movement assessment. Video-based
ing segmentation procedures. By separating segmentation from     AQA typically predicts an overall quality score [42]. Recent
validity assessment, we construct compact, rule-linked evi-      studies also generate movement feedback and explanations [4,
dence from the localized keyframes and provide it to an LLM      18, 44]. General VLMs can directly analyze movement videos,
for rep assessment. This reduces input tokens while preserving   but often struggle with fine-grained motion details and rule-
essential information for accurate and efficient assessment.     based judgment [24, 41]. Other methods use structured motion
Our main contributions are summarized as follows:                information for LLM/VLM-based assessment. LLM-FMS [38]
                                                                 uses human-defined kinematic features and scoring criteria for
   • We propose Rule2Referee, an efficient referee framework
                                                                 LLM assessment. BioCoach [14] combines visual embeddings
      that aligns rulebooks with videos for automated rep
                                                                 and biomechanical constraints to generate VLM-based feed-
      segmentation and consistent assessment.
                                                                 back. AgentCoach [21] extracts coaching points from tutorial
   • We develop an integrated pipeline that compiles rule-
                                                                 videos and uses reference-based kinematic checks for LLM
      books into TPP, aligns TPP with frame-level kine-
                                                                 feedback. These methods rely on predefined features or refer-
      matic trends to locate rep boundaries and rule-aligned
                                                                 ences, which may lead to inconsistencies with official move-
      keyframes, and constructs rule-linked evidence for effi-
                                                                 ment rules. Our rule-linked evidence design in Rule2Referee
      cient and accurate rep assessment.
                                                                 aligns keyframe information with rulebook requirements, en-
   • We evaluate our framework across multiple datasets,
                                                                 abling accurate and consistent assessment.
      achieving strong rep segmentation performance, a 22.7%
      relative reduction in rep counting nMAE on RepCountA,                                          III. M ETHOD
      and an improvement of 6.2 points in valid rep assessment
      F1 on CFRep. Rule2Referee uses 3.7× fewer input tokens        We propose Rule2Referee, an efficient referee framework
      than video-based VLMs with higher accuracy.                that aligns rulebooks with videos for automated rep segmen-
   • We deploy Rule2Referee collaboratively on a Jetson AGX      tation and consistent assessment. Given an untrimmed video
      Xavier and a GPU workstation, demonstrating practical      V of an athlete performing a known movement and movement
      feasibility for functional fitness refereeing.             standards, our goal is to segment each rep and assess its
                                                                 validity according to movement rules. Movement standards
                    II. R ELATED WORK                            are divided into three categories: rep start, rep end, and rep
Rep counting and segmentation. Tab. I compares existing          requirements. For each rep, the framework outputs its temporal
movement assessment frameworks with Rule2Referee across          boundaries si and assessment results, including a validity
key capabilities. In functional fitness, validity assessment     decision, per-category rule checks, a movement description,
requires first segmenting each rep. Existing rep counting        and a rule-based explanation.
methods mainly estimate the total number of reps. RepNet [9]        As illustrated in Fig. 2, Rule2Referee first compiles text-
learns periodicity through temporal self-similarity, while ES-   based movement standards into a joint-condition map C,
Counts [32] predicts a density map using video exemplars.        formalized kinematic feature rules R, and TPP Φ. Given the
Fig. 2: Overview of Rule2Referee using a squat as an example. (a) Rulebook Compilation: A three-stage compilation to derive
TPP from the rulebook. (b) Perception and Rep Segmentation: Matches video-derived kinematic trends with calibrated TPPs to
locate reps and rule-aligned keyframes. (c) Rep Evidence: Constructs keyframe evidence from rules, skeletons, and kinematic
measurements. (d) LLM Assessment: Predicts rep validity and generates rule-based explanations.


input video, a pose estimation model extracts keypoints P. The                    kinematic features from the rulebook without manual feature
formalized rules R are then used to extract kinematic features                    design [38].
F = R(P) from these keypoints. Matching these kinematic                           Temporal phase pattern. Prior work uses pretrained LLMs
signals with calibrated TPP Φ∗ identifies rep boundaries si                       to generate temporal descriptions of actions [28]. In contrast,
and rule-aligned keyframes ti,k . For each rep, the framework                     to address Challenge 1, we develop a constrained TPP gen-
combines the mapped rules C, keyframe skeletons P(ti,k ),                         eration method that automatically derives fine-grained tem-
and kinematic measurements F(ti,k ) to construct rule-linked                      poral patterns from movement rulebooks. It takes the text
evidence ei . Finally, an LLM judge uses this evidence to                         rules C and the kinematic rule set R as inputs. First, the
evaluate individual requirements and generate the assessment.                     program extracts kinematic measurements ki, j in R and builds
Sec. III-A addresses Challenge 1 by compiling rulebooks                           a kinematic feature list. The list preserves the calculation
into TPP. Sec. III-B addresses Challenge 2 by aligning these                      definition and rule source. The LLM can only select fea-
patterns with video to locate rep boundaries and rule-aligned                     tures from this list without introducing new measurements
keyframes. Sec. III-C and Sec. III-D address Challenge 3                          or modifying the definitions. Then, we use example-guided
through rule-linked evidence construction and efficient LLM-                      prompting with explicit feature-selection and output-format
based validity assessment.                                                        constraints. Based on C, the LLM determines the phase order,
                                                                                  using start/end rules as boundary anchors and movement
A. Rulebook compilation                                                           requirements as necessary intermediate anchors. It then selects
   This module performs a three-stage LLM-based compilation                       relevant kinematic features from the provided list to describe
process only once offline for all movements.                                      each phase. Since rulebooks do not specify all transitions, the
Rule mapping and formalization. We adopt an existing                              LLM infers feature trends between adjacent anchors based
method [31] for rule mapping and formalization, as shown                          on movement descriptions. The generated TPP is defined as
in Fig. 2(a). First, we use Retrieval-Augmented Generation                        Φ = (anc0 , trans1 , anc1 , . . . , transL , ancL ), where L denotes the
(RAG) [16] to retrieve movement-specific rules from the                           number of transitions. Each anchor specifies the states of
rulebook. Through prompt engineering, these rules are mapped                      selected kinematic features ki, j (e.g., maximum or minimum),
into a hierarchical rule set C = {ci → {bi, j : hi, j }nj=1  i
                                                                 }3i=1 , where    while each transition describes their trends (e.g., decreasing
ci represents one of the three standard categories, and ni                        or increasing). As shown in Fig. 2(a), a squat TPP assigns
denotes the number of rules in category ci . Each rule maps                       maximum and minimum states to the hip angle at standing
a body part or equipment bi, j to its corresponding movement                      and bottom anchors, with decreasing and increasing transitions
condition hi, j . Next, we use Chain-of-Thought (CoT) [37]                        between these anchors. The detailed prompt is provided in
prompting to convert C into a formalized kinematic rule set                       Listing 1. This process supports new movements and rule
R = {ci → {bi, j : ri, j }nj=1
                            i
                               }3i=1 , where ri, j = (pi, j , ki, j ) specifies   updates, keeping LLM assessment standards up to date.
the relevant keypoints or equipment pi, j and a computable                           We design a generate–validate–repair loop to ensure TPP
kinematic condition ki, j based on features such as joint an-                     structural and logical consistency. The program checks feature
gles and relative positions. This process automatically derives                   definitions against the list, verifies rule references, and checks
Listing 1: Prompt template for TPP inference                         matching function identifies candidate reps by matching the
|[System]|
You are a movement-cycle analyzer. Infer the phase sequence of one
                                                                     observed trend with the ordered transitions defined in the
  repetition from movement rules and predefined features.            TPP. For multi-feature TPP, each transition uses a primary
1. Movement Interpretation
    Use rule text to determine movement requirements                 feature for phase localization and auxiliary features for trend
    and feature definitions for measurements.
    Do not invent features or modify their formulas.                 confirmation. This helps suppress false detections when noise
2. Rule Section Roles                                                produces movement-like trends in a single feature. Since
    Use rule sections by role:
    - rep_start / rep_end: first/last anchor.
    - rep_requirements: necessary intermediate states.
                                                                     each transition connects consecutive anchors, matching their
3. Phase Construction
                                                                     endpoints locates rep boundaries and rule-aligned keyframes.
    Alternate anchors and transitions:
    - Anchors: key postures or feature values.                       The perception and segmentation module only identifies reps,
      # Values: high/low, minimum/maximum, true/false
    - Transitions: feature trends.                                   while a separate assessment module determines the validity of
      # Trends: increasing/decreasing/stable/unknown
                                                                     each rep.
4. Rule Grounding
    Cite rule IDs for rule-supported phases. Mark
    inferred trends and explain uncertainties.
                                                                     C. Rep evidence
5. Coordinate Conventions
    - Image Y increases downward.
    - Relative Y = Y(first object) - Y(second object).
                                                                        To address Challenge 3, we construct compact, adaptive, and
    - Ground height = Y(ground) - Y(object).
                                                                     rule-linked evidence from localized keyframes rather than full
6. Output Format
    Return one JSON object with: movement, features,                 video frames. We organize evidence by rule category, pairing
    sequence, boundary, uncertainties.
                                                                     each requirement with relevant measurements. BioCoach [14]
                                                                     passes detected violations to a VLM, whereas our method lets
                                                                     the LLM directly assess validity using rule-linked measure-
the alternating order of anchors and transitions. If validation
                                                                     ments. For each rep, the textual evidence is e = [S, (Ci , Mi )],
fails, the program sends the TPP, error messages, and original
                                                                     where S is the keyframe skeleton, and Ci and Mi are the rules
inputs back to the LLM for correction.
                                                                     of the i-th category in C and kinematic measurements. S here
Feature calibration. A TPP Φ defines the posture anchor              gives the 2D positions of the 14 joints at each keyframe.
and transition, with multiple candidate kinematic features for       We use the pose model’s 2D coordinates (x, y) and visibility
each transition. We use one or two annotated videos per              scores, excluding depth estimates. Coordinates are centered at
movement for offline calibration. We automatically search            the hip midpoint, scaled by torso length, and low-visibility
for suitable features and matching parameters τ (Sec. III-B),        joints are marked unreliable.
starting with single-feature candidates and combining multiple          Unlike rep segmentation using selected kinematic features
features when needed to better identify rep boundaries. The          from the calibrated TPP, evidence builder uses more kinematic
selected configuration remains fixed during online rep seg-          features from R (Sec. III-A) to provide assessment. For each
mentation. We select kinematic features ϕ from the original          feature, we provide its rule expression and corresponding mea-
TPP Φ and matching parameters τ by maximizing F1, where              surements at rule-aligned keyframes. This enables automatic,
(ϕ ∗ , τ ∗ ) = arg maxϕ⊆Φ, τ F1(ϕ, τ). The calibrated TPP is then    movement-specific evidence construction without manual fea-
defined as Φ∗ = (ϕ ∗ , τ ∗ ).                                        ture design. Following posecodes [8], we assign each body part
                                                                     a kinematic category, such as deep-bent, half-bent, slightly-
B. Perception and rep segmentation
                                                                     bent, or straight for the knee, with cut points at 100◦ , 140◦ ,
   To address Challenge 2, we align rule-derived TPP with            and 160◦ . We also record changes between keyframes and
kinematic trends to locate rule-aligned rep boundaries and           events such as the minimum knee angle. The cut points are
keyframes, rather than relying on periodic motion patterns [10,      not fitted to labels. Values within 8◦ of a cut point are reported
14]. The segmentation module takes the calibrated TPP Φ∗ and         numerically and marked as borderline, allowing the judge to
frame-level kinematic signals F as inputs. F is computed from        determine rule compliance directly from the measured angle.
human keypoints or object bounding boxes using the feature              Apparent depth varies with body proportions and cam-
definitions in R. TPP anchors correspond to the start, end, and      era viewpoint, so we contextualize measurements using two
intermediate movement states specified by the rulebook.              references. The self-reference compares a category-specific
   To achieve automatic rep segmentation without manually            quantity, such as the hip-to-knee offset at the bottom, with the
selecting features or designing movement-specific rep pat-           athlete’s other reps in the same video, reporting their median
terns, we introduce a general matching function that can             and the current rep’s rank. With the athlete and camera held
be applied to different movements by directly interpreting           fixed, this comparison helps control for body proportions and
their corresponding TPPs. This function consists of two gen-         projection without labels. The class reference reports quartiles
eral components: trend processing and cycle matching. The            of the same quantity separately for passed and failed reps
trend processing function smooths the signals and computes           from training athletes. It is the only label-derived component
frame-to-frame measurement differences. Positive, negative,          and is used only where the class distributions overlap, such
and zero differences indicate increasing, decreasing, and stable     as deadlift lockout and the double-under rope rule. Addi-
trends, respectively. Consecutive identical labels are merged        tionally, for deadlift, whose standard refers to the bar, we
into compact trend segments, converting continuous kinematic         additionally report the shoulder-to-bar offset, bar height, and
signals into discrete patterns for TPP matching. The cycle           hand-to-bar distance using barbell boxes detected around two
keyframes [19]. Each numerical value is reported with its unit          dataset covering three movements with multiple reps per video
and sign convention.                                                    and rep-level rule compliance annotations. We also use LLM-
                                                                        FMS [38], which evaluates movement requirements through
D. LLM assessment
                                                                        keyframe-based VQA, and Fitness-AQA [27], which contains
   We use Qwen3.5-9B [29] as the judge fθ , operating in text-          single-rep videos with corresponding knee and elbow error
only mode and adapted with LoRA [11]. The system prompt                 annotations for overhead presses.
assigns it the role of a certified judge evaluating one rep at a
                                                                        Models. For offline rulebook compilation, we use four gen-
time and establishes a neutral prior: a category fails only when
                                                                        eration models: GPT-6.1-Sol with low reasoning, GPT-6-
the evidence clearly demonstrates a violation and passes only
                                                                        Luna, GPT-5.4, and GPT-5.4-mini, with temperature 0. To
when the evidence supports compliance. The evidence e serves
                                                                        select a reliable generation model, we use three LLM evalua-
as the user prompt.
                                                                        tors [31]: Gemini 3.8 Flash, Gemini 4 Argon, and DeepSeek
   The judge returns a fixed four-line response with the de-
                                                                        V4.1 Flash [39]. In rep segmentation, we use BlazePose [7]
cision first: VERDICT states the validity decision; CHECKS
                                                                        for pose estimation and GDINO-Tiny [19] for equipment
reports one status per category; DESCRIPTION summarizes
                                                                        detection when needed. For LLM-FMS and Fitness-AQA
the evidence in at most 45 words without evaluative language;
                                                                        datasets, we use Sapiens2-1B [15] for pose estimation. For
and EXPLANATION explains, in at most 40 words, how the
                                                                        rep validity assessment, we use Qwen3.5-9B [29] as the
verdict follows from the standard and identifies any failed
                                                                        judge with thinking disabled and greedy decoding, fine-tuned
rules. During inference, descriptions and explanations are
                                                                        using LoRA [11] (r=16, ωt =8, rare labels oversampled at
generated only for invalid reps to reduce unnecessary output
                                                                        most 8 times) on the training split only. We set ωt =8 for
tokens and inference latency.
                                                                        decision-related tokens and oversample examples with rare
   Because generation is autoregressive, placing the verdict
                                                                        labels by a factor of at most eight. At inference, we disable
first has two effects. First, the verdict and checks are generated
                                                                        thinking and use greedy decoding. We compare our method
before any free-form text, so errors in description cannot influ-
                                                                        with three closed-source VLMs, i.e., Claude Sonnet 5.5 [3],
ence these decisions. Second, the description and explanation
                                                                        Qwen3.8-Max [30], and MiniMax-M3 [23], and four open-
are conditioned on the verdict, which means they explain a
                                                                        source VLMs, i.e., Qwen2.5-VL-7B [5], Qwen3-VL-8B [6],
decision already made, rather than constitute the reasoning
                                                                        InternVL3.5-8B [36], and Qwen3.5-9B [29], using keyframes,
used to reach it. This order also makes the decision available
                                                                        rep clips, or all frames from each segment as visual input.
within a few tokens and allows decoding to stop after CHECKS
when only counting is required.                                         Metrics. We evaluate rule mappings against the original
   We fine-tune the judge on predicted segments from the                rulebooks using Mean Weighted Score (MWS) [31], combin-
training set to match test-time conditions. Training targets use        ing faithfulness, completeness, and internal consistency with
the four-line format: VERDICT and CHECKS come from cate-                weights of 0.4, 0.4, and 0.2, respectively. For rep segmentation,
gory labels, while DESCRIPTION and EXPLANATION come                     we report micro-averaged F1 at temporal IoU (tIoU) thresholds
from annotators’ written evidence. Because descriptive tokens           of 0.30 and 0.50, based on one-to-one matching between
dominate the targets, standard language-modeling loss may un-           predicted and ground-truth reps. For rep counting, we use
derweight validity decisions. We therefore upweight decision-           normalized MAE (nMAE) and off-by-one accuracy (OBO).
related tokens using L (θ ) = − ∑t ωt log∑pθω(yt t |y<t ,e) , where t   nMAE averages each video’s absolute counting error divided
                                               t
indexes target tokens, with ωt > 1 for tokens in the VERDICT            by the ground-truth rep count. OBO measures the percentage
and CHECKS lines and ωt = 1 otherwise. We oversample                    of videos with an absolute counting error of at most one. For
examples with rare labels, as some categories fail in fewer than        rep validity assessment, following [24], we report rule-level
4% of reps. For each training prompt, we recompute the class            balanced accuracy (BA) on LLM-FMS and BA per error on
reference excluding all reps from the corresponding athlete,            Fitness-AQA. For CFRep, predicted and annotated reps, valid
preventing that athlete’s labels from entering the reference.           or not, are matched one-to-one at temporal IoU ≥ τ, and a rep
                                                                        is a true positive only if it is both matched and judged valid.
                        IV. E XPERIMENT                                 We report valid-rep F1 per movement and overall at τ=0.5 and
A. Experimental setup                                                   0.7, alongside invalid rep F1, with invalid reps as positives.
Dataset. We evaluate our framework on three tasks: rep                  Ablations also report validity accuracy and Disc. BA, the BA
segmentation, rep counting, and rep validity assessment. For            over the four requirements with at least five examples per class.
segmentation, we select rulebook-defined movements from                 Confidence intervals come from paired bootstraps over videos
MDL [33], which contains self-recorded videos of 10 move-               (CFRep), subjects (LLM-FMS) and reps (Fitness-AQA).
ments captured at different camera angles and distances. We             Hardware Environment. All training and evaluation are con-
manually annotate missing rep boundaries for seven move-                ducted on a workstation equipped with an NVIDIA RTX PRO
ments according to the rulebook, for evaluation only. For rep           6000 Blackwell GPU (96 GB). In our collaborative deployment
counting, we evaluate on MDL and RepCountA [12], selecting              on a Jetson AGX Xavier and a GPU workstation, the Jetson
three movements covered by the rulebook: air squat, push-up,            segments reps from live video streams, while the workstation
and pull-up. For rep validity assessment, we use CFRep [2], a           evaluates each completed rep.
                                                                                       TABLE III: Rep counting results on RepCountA and MDL.
                                                                                       Method                     RepCountA                 MDL
                                                                                                              nMAE↓       OBO↑       nMAE↓        OBO↑
                                                                                       RepNet [9]              0.287      0.453       0.200       0.592
                                                                                       RACnet [20]             0.409      0.453       0.468       0.183
                                                                                       DeTRC [22]              0.359      0.547       0.098       0.859
                                                                                       ESCounts [32]           0.292      0.566       0.110       0.859
                                                                                       IVAC-P2 L [35]          0.490      0.358       0.408       0.225
                                                                                       Rule2Referee (Ours)     0.222      0.604       0.035       0.930


Fig. 3: MWS of generation models assessed by LLM evalua-
tors.                                                                                  Rule2Referee achieves the lowest nMAE and highest OBO on
                                                                                       both datasets. The stronger performance on MDL results from
TABLE II: Rep segmentation comparison on MDL. Gaussian                                 clearer body visibility, enabling more stable kinematic signals.
and EMA are peak/valley-based baselines for rep segmenta-                              Compared with the best-performing baselines on RepCountA,
tion.                                                                                  Rule2Referee achieves a 22.7% relative reduction in rep
                                                                                       counting nMAE and an absolute improvement of 3.8 points in
                     Evaluation Details                     F1 Score ↑
                                                                                       OBO. Unlike the baselines, our method automatically derives
Movement            # Reps         tIoU        Gaussian      EMA       Rule2Referee
                                                                                       kinematic features and TPP from the rulebook, showing the
Deadlift              385                        0.832       0.921          0.982
                                   0.30                                                effectiveness of rule-aligned rep counting.
Shoulder press        387                        0.965       0.927          0.983
                                                                                       Rep validity evaluation. As shown in Tab. IV, Rule2Referee
Air squat             738                        0.832       0.971          0.977
Other 7               45
                                   0.50
                                                 0.860       0.833          1.000
                                                                                       achieves the best overall performance across all three bench-
Other 7: overhead squat, box jump, pull-up, push-up, thruster, stationary lunge, and
                                                                                       marks. On CFRep, Rule2Referee outperforms the best VLMs
burpee. Rule2Referee achieves an F1 score of 1 on each of the seven movements.         by 6.2 and 22.1 points in overall valid F1 (τ = 0.5) and invalid
                                                                                       F1, respectively. The larger invalid F1 gain reflects the VLMs’
                                                                                       bias toward valid predictions, yielding valid-rep F1 scores
B. Results                                                                             close to the all-valid baseline (0.838). Rule2Referee also
Rule mapping. To select a reliable generation model, we                                reduces nMAE from 0.282 to 0.154 and improves OBO from
compare four models in mapping movement standards into                                 0.368 to 0.789. Although rule-linked evidence provides the
structured rules. Three LLM evaluators are used to calculate                           necessary information, the zero-shot Rule2Referee struggles
MWS. As shown in Fig. 3, GPT-6.1-Sol achieves the highest                              to interpret and combine it reliably (Sec. IV-C). Fine-tuning
MWS across all three LLM evaluators. While the rankings of                             improves the model’s ability to use this evidence for accurate
other models vary, GPT-6.1-Sol consistently ranks first. These                         assessment. On LLM-FMS, our method outperforms the best-
results support its selection as the rule generation model for                         performing VLM by 24.1 points in average BA (0.754 vs.
the rule mapping and formalization stages.                                             0.513). On Fitness-AQA, it improves BA by 4.7 and 27.2
Rep segmentation. We evaluate Rule2Referee on 10 MDL                                   points for knee and elbow assessment, respectively. These
movements against two baselines. The Gaussian baseline fol-                            results suggest that general-purpose VLMs can recognize
lows BioCoach [14], using Gaussian smoothing and peak/val-                             actions but may struggle to detect subtle violations. Instead,
ley detection. The EMA baseline replaces Gaussian smoothing                            Rule2Referee aligns rulebooks with videos to construct com-
with exponential moving average smoothing. Since MDL an-                               pact, rule-linked evidence for accurate and consistent LLM
notations differ from rulebook-defined boundaries for deadlift                         assessment.
and shoulder press, we use tIoU thresholds of 0.30 for these
movements and 0.50 for the others. As shown in Tab. II,                                C. Ablation study
Rule2Referee outperforms both baselines on the three reported                          Zero-shot LLM vs. Rulebook-aligned LLM. To evaluate
movements and on average across the other seven. Baseline                              whether the internal movement knowledge of LLMs can
methods can detect rep cycles but not identify rulebook-                               reliably generate rule mappings for TPP construction, we
defined rep boundaries. This mismatch may affect keyframe                              compare zero-shot LLM and rulebook-aligned settings. Both
extraction and validity assessment. Our automated rep seg-                             use GPT-6.1-Sol to generate mappings for 11 movements
mentation achieves F1 scores above 0.97 on three major                                 from the MDL and CFRep datasets. Zero-shot LLM uses
movements and 1.0 on the remaining seven, demonstrating its                            only movement names and output-format requirements, while
effectiveness and suggesting generalizability despite limited                          rulebook-aligned additionally uses rules and definitions. Both
test samples.                                                                          settings are evaluated using the same criteria. As shown in
Rep count. We evaluate rep counting performance on the Rep-                            Tab. V, rulebook-aligned LLM consistently outperforms zero-
CountA test split and MDL datasets, comparing Rule2Referee                             shot LLM across all three evaluators. Tab. VI illustrates two
with five representative methods. Except for RepNet, all                               examples. For box jump, zero-shot LLM generates conditions
baselines were trained on RepCountA and evaluated zero-                                similar to the rulebook definitions. However, for movements
shot on MDL without fine-tuning. As shown in Tab. III,                                 such as thruster, it produces incorrect start and end conditions
TABLE IV: Results of rep analysis and assessment. We compare a text-only judge (Qwen3.5-9B) using rule-linked evidence
with VLMs using images (Img). All VLMs are evaluated zero-shot with the same rules and instructions as our judge, without
model-specific prompt tuning. CFRep is evaluated on predicted segments (Sec. IV), with all frames of each segment provided
to the VLMs. Shading indicates the best and second-best results.
                                                    CFRep (segmentation → judgment)                                      LLM-FMS (BA ↑)                           Fitness-AQA OHP (BA ↑)
                                      Per Movement                   Overall            Valid-rep Count
                                      Valid F1@0.5 ↑        Valid ↑ Valid ↑ Invalid ↑
Method                     Input   Squat Deadlift    DU     F1@0.5 F1@0.7 F1@0.5 nMAE↓ OBO↑                DS    HS   ILL    SM     ASLR TSPU       RS        Avg Knees Elbows     Avg
Closed-source VLMs
Claude Sonnet 5.5 [3]      Img     0.867   0.866    0.712   0.816    0.781     0.315     0.400    0.316 0.445 0.641 0.506 0.438 0.422 0.629 0.541 0.513 0.747             0.513    0.630
Qwen3.8-Max [30]           Img     0.877   0.866    0.800   0.847    0.810     0.154     0.431    0.263 0.405 0.570 0.638 0.464 0.348 0.627 0.546 0.511 0.543             0.500    0.521
MiniMax-M3 [23]            Img     0.886   0.873    0.649   0.813    0.772     0.419     0.282    0.368 0.411 0.566 0.540 0.432 0.336 0.544 0.557 0.490 0.507             0.496    0.501
Open-source VLMs, 7–9B
Qwen2.5-VL-7B [5]          Img     0.847   0.866    0.777   0.827    0.790     0.098     0.461    0.211   0.401 0.539 0.492 0.333   0.333   0.555 0.511 0.453     0.532   0.511    0.522
Qwen3-VL-8B [6]            Img     0.876   0.866    0.835   0.859    0.821     0.352     0.351    0.316   0.370 0.553 0.562 0.333   0.333   0.500 0.497 0.453     0.710   0.450    0.580
InternVL3.5-8B [36]        Img     0.883   0.919    0.364   0.778    0.731     0.548     0.398    0.316   0.407 0.536 0.500 0.500   0.293   0.470 0.515 0.467     0.569   0.498    0.533
Qwen3.5-9B [29]            Img     0.876   0.866    0.761   0.840    0.799     0.462     0.335    0.368   0.390 0.540 0.499 0.375   0.333   0.510 0.504 0.453     0.500   0.480    0.490
Rule2Referee: Rule-linked evidence referee, Qwen3.5-9B text-only
Rule2Referee (zero-shot) Evidence 0.704 0.782 0.804 0.764            0.727     0.567     0.409    0.368 0.752 0.724 0.769 0.347 0.839 0.788 0.775 0.717 0.570             0.561    0.566
Rule2Referee (LoRA) Evidence 0.957 0.923 0.880 0.921                 0.879     0.769     0.154    0.789 0.773 0.753 0.770 0.387 0.863 0.779 0.860 0.754 0.794             0.785    0.790
Abbreviations: DU = Double-Under; DS = Deep Squat; HS = Hurdle Step; ILL = In-Line Lunge; SM = Shoulder Mobility; ASLR = Active Straight Leg Raise; TSPU = Trunk
Stability Push-Up; RS = Rotary Stability.



TABLE V: Rulebook ablation results measured by MWS,                                              TABLE VII: Evidence form and adaptation on CFRep
using GPT-6.1-Sol as the generator and three LLM evaluators.                                     (τ=0.5). S: keyframe skeleton; M: kinematic measurements
                                                                                                 (Sec. III-C). C only: the rule mapping text C (Sec. III-A).
                                            Gemini            Gemini           DeepSeek
Method                                     3.8 Flash          4 Argon          V4.1 Flash
                                                                                                 Img: keyframe images, read by Qwen3.5-9B as a VLM. Rows
                                                                                                 above the line describe deadlift lock-out by the knee angle at
Zero-shot LLM                                0.702              0.629            0.556
Rulebook-guided LLM (Ours)                   0.971              0.964            0.960
                                                                                                 the last frame, the last row by the torso inclination.
                                                                                                                                       Zero-shot                           LoRA
TABLE VI: Qualitative comparison of zero-shot and rulebook-                                      Evidence                      Disc.        Acc          F1       Disc.     Acc       F1
aligned movement conditions.                                                                     Img only (keyframes)          0.496        0.604   0.711         0.609    0.749    0.849
Zero-shot LLM                              Rulebook-aligned LLM                                  S only                        0.464        0.318   0.121         0.511    0.708    0.794
                               Good case: Box jump                                               C only                        0.500        0.278   0.000         0.500    0.722    0.838
Start: Both feet on the floor.             Start: Both feet on the ground.                       M only                        0.707        0.675   0.743         0.742    0.788    0.849
End: Both feet on the box; hips and        End: Both feet on the box; hips and                   M+Img                         0.691        0.651   0.718         0.691    0.796    0.860
knees fully extended.                      knees fully extended.                                 S+M                           0.661        0.639   0.705         0.779    0.816    0.871
Requirement: Jump onto the box with        Requirement: Jump onto the box with                   S+M+Img                       0.634        0.573   0.630         0.725    0.808    0.866
both feet taking off together.             simultaneous two-foot takeoff.
                                 Bad case: Thruster                                              S+M+C (Rule2Referee)          0.690        0.694   0.764         0.803    0.882    0.921
Start: × Hips and knees extended.          Start: Full squat; hip crease below the
                                           top of the knee.
End: Barbell overhead; × must align        End: Object above the head; may be in
vertically over the body’s middle.         front of, directly over, or behind the
                                           head’s center.
                                                                                                 with the skeleton and 0.634 with both), which suggests that a
                                                                                                 frozen judge struggles to integrate different types of evidence
                                                                                                 without training. LoRA resolves this for the skeleton, where
that differ from the rulebook. Such errors can affect both                                       S+M gains 3.7 points over M (0.779), but not for images,
rep segmentation and validity assessment, showing that LLM                                       which lower M to 0.691 and S+M to 0.725. The rows so
knowledge alone cannot reliably recover rulebook require-                                        far measure deadlift lock-out by the knee angle at the final
ments.                                                                                           frame, which misses the annotators’ criterion of standing fully
Evidence form and adaptation. Tab. VII compares evidence                                         upright and is vulnerable to occlusion. Replacing it with the
forms, each evaluated zero-shot and with LoRA. All scores are                                    most upright torso inclination, Rule2Referee (S+M+C) raises
Disc. BA unless noted. Img only is at chance zero-shot (0.496)                                   Disc. BA from 0.779 to 0.803 and F1 from 0.871 to 0.921.
and reaches 0.609 with LoRA. S only stays near chance in                                         These results highlight the effectiveness of compact, rule-
both settings (0.464 and 0.511). C only gives the judge the                                      linked evidence and LoRA fine-tuning for integrating multiple
rulebook text C and no evidence of the rep, so it is at chance                                   evidence types.
by construction (0.500), with the zero-shot judge rejecting
every rep and the LoRA judge accepting every rep. Against                                        D. Efficiency analysis
this floor, M only gives the largest gain, 20.7 points zero-                                        We evaluate the efficiency of Rule2Referee’s online assess-
shot (0.707) and 24.2 with LoRA (0.742). Zero-shot, every                                        ment by measuring LLM token consumption and inference
channel added to M lowers the score (0.691 with images, 0.661                                    latency in a collaborative deployment on a Jetson AGX Xavier
                                                                                      In 2023 20th Conference on Robots and Vision (CRV), pages 288–295.
                                                                                      IEEE, 2023.
                                                                                  [2] Lucas Alves, Fan Li, and Lanyu Xu. RepVal: A skeleton-based
                                                                                      validation system for functional fitness repetition on edge devices. In
                                                                                      Proceedings of the Tenth ACM/IEEE Symposium on Edge Computing
                                                                                      (SEC), pages 1–8, 2025.
                                                                                  [3] Anthropic. System card: Claude Sonnet 5.5. https://www.anthropic.com/
                                                                                      claude-sonnet-5-5-system-card, 2026. Model claude-sonnet-5-5,
                                                                                      accessed October 2026.
                                                                                  [4] Kumar Ashutosh, Tushar Nagarajan, Georgios Pavlakos, Kris Kitani, and
                                                                                      Kristen Grauman. ExpertAF: Expert actionable feedback from video.
                                                                                      In IEEE/CVF Conference on Computer Vision and Pattern Recognition
                                                                                      (CVPR), 2025.
                                                                                  [5] Shuai Bai et al. Qwen2.5-VL technical report. arXiv preprint
                                                                                      arXiv:2502.13923, 2025.
                                                                                  [6] Shuai Bai et al.        Qwen3-VL technical report.        arXiv preprint
                                                                                      arXiv:2511.21631, 2025.
                                                                                  [7] Valentin Bazarevsky, Ivan Grishchenko, Karthik Raveendran, Tyler Zhu,
                                                                                      Fan Zhang, and Matthias Grundmann. BlazePose: On-device real-time
                                                                                      body pose tracking. arXiv preprint arXiv:2006.10204, 2020.
Fig. 4: Cost and latency per judged rep on CFRep. (a)                             [8] Ginger Delmas, Philippe Weinzaepfel, Thomas Lucas, Francesc Moreno-
Offline, test split (one RTX PRO 6000, every judge uses 16–                           Noguer, and Grégory Rogez. PoseScript: 3D human poses from natural
                                                                                      language. In European Conference on Computer Vision (ECCV), 2022.
24 GB); VLMs give the verdict as the last JSON field, whereas                     [9] Debidatta Dwibedi, Yusuf Aytar, Jonathan Tompson, Pierre Sermanet,
ours outputs it first. (b) Live streaming latency (collaborative                      and Andrew Zisserman. Counting out time: Class agnostic video
deployment), from the end of a rep to its verdict; mean over                          repetition counting in the wild. In 2020 IEEE/CVF Conference on
                                                                                      Computer Vision and Pattern Recognition (CVPR), pages 10384–10393.
the 45 reps of three sets.                                                            IEEE, 2020.
                                                                                 [10] Mihai Fieraru, Mihai Zanfir, Silviu Cristian Pirlea, Vlad Olaru, and Cris-
                                                                                      tian Sminchisescu. Aifit: Automatic 3d human-interpretable feedback
                                                                                      models for fitness training. In 2021 IEEE/CVF Conference on Computer
and a GPU workstation. As shown in Fig. 4a, Rule2Referee                              Vision and Pattern Recognition (CVPR), pages 9914–9923. IEEE, 2021.
achieves 3.7× lower token consumption than VLMs processing                       [11] Edward J. Hu, Yelong Shen, Phillip Wallis, Zeyuan Allen-Zhu, Yuanzhi
video (2.9k vs. 10.7k), while achieving higher Disc. BA. The                          Li, Shean Wang, Lu Wang, and Weizhu Chen. LoRA: Low-rank
                                                                                      adaptation of large language models. In International Conference on
VLMs generate about 150 reasoning tokens before reaching                              Learning Representations (ICLR), 2022.
a verdict (4.1–4.5 s), whereas our judge outputs the verdict at                  [12] Huazhang Hu, Sixun Dong, Yiqun Zhao, Dongze Lian, Zhengxin Li,
approximately the sixth token (0.47 s) and completes all re-                          and Shenghua Gao. Transrac: Encoding multi-scale temporal correlation
                                                                                      with transformers for repetitive action counting. In 2022 IEEE/CVF
quirement checks by 0.82 s. With greedy decoding, generation                          Conference on Computer Vision and Pattern Recognition (CVPR), pages
can stop after the checks without affecting the verdict. In our                       18991–19000. IEEE, 2022.
collaborative deployment (Fig. 4b), the verdict arrives 0.57–                    [13] International Functional Fitness Federation (iF3). iF3 movement stan-
                                                                                      dards 2026. https://functionalfitness.sport/wp-content/uploads/2026/02/
1.31 s after a rep ends. Most of this time is spent in the judge                      iF3-Movement-Standards-2026.pdf, 2026. 2026 competition season.
and the segmenter, and the deadlift adds 0.6 s for the barbell                        Accessed October 2026.
detector. The supplementary material gives the deployment                        [14] Yuyang Ji, Yixuan Shen, Shengjie Zhu, Yu Kong, and Feng Liu. From
                                                                                      3d pose to prose: Biomechanics-grounded vision-language coaching.
details.                                                                              In Proceedings of the IEEE/CVF Conference on Computer Vision and
                                                                                      Pattern Recognition (CVPR), 2026.
                           V. C ONCLUSION                                        [15] Rawal Khirodkar, He Wen, Julieta Martinez, Yuan Dong, Zhaoen Su,
                                                                                      and Shunsuke Saito. Sapiens2. In International Conference on Learning
   We presented Rule2Referee, an efficient referee framework                          Representations (ICLR), 2026. arXiv:2604.21681.
for functional fitness that aligns rulebooks with movement                       [16] Patrick Lewis, Ethan Perez, Aleksandra Piktus, Fabio Petroni, Vladimir
videos. It automatically compiles the rulebook into a TPP, then                       Karpukhin, Naman Goyal, Heinrich Küttler, Mike Lewis, Wen-tau Yih,
                                                                                      Tim Rocktäschel, et al. Retrieval-augmented generation for knowledge-
matches it with kinematic trends to locate rep boundaries and                         intensive nlp tasks. Advances in neural information processing systems,
rule-aligned keyframes, and constructs rule-linked evidence                           33:9459–9474, 2020.
for accurate, efficient, and consistent rep assessment. Exper-                   [17] Kun Li, Jihao Gu, Fei Wang, Zhiliang Wu, Hehe Fan, and Dan Guo. Ma-
                                                                                      bench: Towards fine-grained micro-action understanding. arXiv preprint
iments across multiple datasets show strong performance in                            arXiv:2603.26586, 2026.
rep segmentation, counting, and validity assessment. Notably,                    [18] Yuan-Ming Li, An-Lan Wang, Kun-Yu Lin, Yu-Ming Tang, Ling-
Rule2Referee outperformed evaluated video-based VLMs with                             An Zeng, Jian-Fang Hu, and Wei-Shi Zheng. TechCoach: Towards
                                                                                      technical-point-aware descriptive action coaching.        arXiv preprint
fewer input tokens, and a collaborative deployment on Jetson                          arXiv:2411.17130, 2024.
AGX Xavier and a GPU workstation demonstrates practical                          [19] Shilong Liu, Zhaoyang Zeng, Tianhe Ren, Feng Li, Hao Zhang, Jie
feasibility. Our framework provides a foundation for extend-                          Yang, Qing Jiang, Chunyuan Li, Jianwei Yang, Hang Su, et al. Ground-
                                                                                      ing dino: Marrying dino with grounded pre-training for open-set object
ing rulebook-based movement assessment to other domains,                              detection. In European conference on computer vision, pages 38–55.
including clinical rehabilitation and competitive sports.                             Springer, 2024.
                                                                                 [20] Yanan Luo, Jinhui Yi, Yazan Abu Farha, Moritz Wolter, and Juergen
                              R EFERENCES                                             Gall. Rethinking temporal self-similarity for repetitive action counting.
 [1] Ali Abedi, Paritosh Bisht, Riddhi Chatterjee, Rachit Agrawal, Vyom               In 2024 IEEE International Conference on Image Processing (ICIP),
     Sharma, Dinesh Babu Jayagopi, and Shehroz S Khan. Rehabilitation                 pages 2187–2193. IEEE, 2024.
     exercise repetition segmentation and counting using skeletal body joints.   [21] Dizhi Ma, Jiakun Yu, Xinyi Wang, Xiyun Hu, Liang He, Sooyeon
     Jeong, and Karthik Ramani. AgentCoach: LLM-based adaptive coaching              systematic survey of trends, challenges, and future directions. arXiv
     feedback for motor skill learning. In Proceedings of the CHI Conference         preprint arXiv:2502.02817, 2025.
     on Human Factors in Computing Systems (CHI), 2026.                         [43] Sania Zahan, Ghulam Mubashar Hassan, and Ajmal Mian. Learning
[22] Xiaoxuan Ma, Zishi Li, Qiuyan Shang, Wentao Zhu, Hai Ci, Yu Qiao,               sparse temporal video mapping for action quality assessment in floor
     and Yizhou Wang. Efficient action counting with dynamic queries.                gymnastics. IEEE Transactions on Instrumentation and Measurement,
     International Journal of Computer Vision, 134(8):364, 2026.                     73:1–11, 2024.
[23] MiniMax. MiniMax-M3. https://huggingface.co/MiniMaxAI/MiniMax-             [44] Shiyi Zhang, Sule Bai, Guangyi Chen, Lei Chen, Jiwen Lu, Junle Wang,
     M3, 2026. Model MiniMax-M3, accessed October 2026. Technical                    and Yansong Tang. Narrative action evaluation with prompt-guided
     report: arXiv:2606.13392.                                                       multimodal interaction. In IEEE/CVF Conference on Computer Vision
[24] Miguel Monte e Freitas, Rui Henriques, Ricardo Rei, and Pedro Hen-              and Pattern Recognition (CVPR), 2024.
     rique Martins. Can vision language models judge action quality? an
     empirical evaluation. arXiv preprint arXiv:2604.08294, 2026.
[25] Sunny Panchal, Apratim Bhattacharyya, Guillaume Berger, Antoine
     Mercier, Cornelius Böhm, Florian Dietrichkeit, Reza Pourreza, Xuanlin
     Li, Pulkit Madan, Mingu Lee, et al. What to say and when to say it:
     Live fitness coaching as a testbed for situated interaction. Advances in
     Neural Information Processing Systems, 37:75853–75882, 2024.
[26] Paritosh Parmar and Brendan Morris. Action quality assessment across
     multiple actions. In 2019 IEEE winter conference on applications of
     computer vision (WACV), pages 1468–1476. IEEE, 2019.
[27] Paritosh Parmar, Amol Gharat, and Helge Rhodin. Domain knowledge-
     informed self-supervised representations for workout form assessment.
     In European Conference on Computer Vision (ECCV), 2022.
[28] Zefeng Qian, Xincheng Yao, Yifei Huang, Chongyang Zhang, Jiangy-
     ong Ying, and Hong Sun. Beyond label semantics: Language-guided
     action anatomy for few-shot action recognition. In 2025 IEEE/CVF
     International Conference on Computer Vision (ICCV), pages 10421–
     10431. IEEE, 2025.
[29] Qwen Team. Qwen3.5: Towards native multimodal agents. https://qwen.
     ai/blog?id=qwen3.5, 2026.
[30] Qwen Team. Qwen3.8-Max: A new bar for coding and cowork, 2026.
     Official release blog, August 2026. Alibaba Cloud Model Studio, model
     qwen3.8-max, accessed October 2026.
[31] Shaibal Saha, Fan Li, Yunge Li, Arun Iyengar, Lucas Alves, and
     Lanyu Xu. Kd-judge: A knowledge-driven automated judge framework
     for functional fitness movements on edge devices. arXiv preprint
     arXiv:2604.19834, 2026.
[32] Saptarshi Sinha, Alexandros Stergiou, and Dima Damen. Every shot
     counts: Using exemplars for repetition counting in videos. In Asian
     Conference on Computer Vision, pages 384–402. Springer, 2024.
[33] Lúcia Sousa, Daniel Canedo, Pedro Santos, and António Neves. A
     movement description language for functional training exercise analysis.
     Journal of Functional Morphology and Kinesiology, 11(2):162, 2026.
[34] Chongjun Tu, Lin Zhang, Peng Ye, Xianfang Zeng, Wei Cheng, Gang
     Yu, Tao Chen, et al. Favor-bench: A comprehensive benchmark for fine-
     grained video motion understanding. Advances in Neural Information
     Processing Systems, 38, 2026.
[35] Hang Wang, Zhi-Qi Cheng, Youtian Du, and Lei Zhang. IVAC-
     P2 L: Leveraging irregular repetition priors for improving video action
     counting. IEEE Transactions on Multimedia, 2025.
[36] Weiyun Wang et al. InternVL3.5: Advancing open-source multi-
     modal models in versatility, reasoning, and efficiency. arXiv preprint
     arXiv:2508.18265, 2025.
[37] Jason Wei, Xuezhi Wang, Dale Schuurmans, Maarten Bosma, Fei Xia,
     Ed Chi, Quoc V Le, Denny Zhou, et al. Chain-of-thought prompting
     elicits reasoning in large language models. Advances in neural infor-
     mation processing systems, 35:24824–24837, 2022.
[38] Qingjun Xing, Xuyang Xing, Ping Guo, Zhenhui Tang, and Yanfei Shen.
     Llm-fms: A fine-grained dataset for functional movement screen action
     quality assessment. PloS one, 20(3):e0313707, 2025.
[39] Anyi Xu, B Li, Bangcai Lin, Bing Xue, BingCheng Xian, Bingzheng
     Xu, Bochao Wu, Bowei Zhang, Boyi Deng, CC Yu, et al. Deepseek-
     v4. 1-flash: Pushing the limits of kv cache compression. arXiv preprint
     arXiv:2609.19969, 2026.
[40] Huangbiao Xu, Xiao Ke, Huanqi Wu, Rui Xu, Yuezhou Li, and Wen-
     zhong Guo. Language-guided audio-visual learning for long-term sports
     assessment. In 2025 IEEE/CVF Conference on Computer Vision and
     Pattern Recognition (CVPR), pages 23967–23977. IEEE, 2025.
[41] Yichen Xu, Yuanhang Liu, Chuhan Wang, Zihan Zhao, Jinghan Luo,
     Jianzhe Ma, Wenxuan Wang, and Qin Jin.               RefereeBench: Are
     video MLLMs ready to be multi-sport referees? arXiv preprint
     arXiv:2604.15736, 2026.
[42] Hao Yin, Paritosh Parmar, Daoliang Xu, Yang Zhang, Tianyou Zheng,
     and Weiwei Fu. A decade of action quality assessment: Largest
