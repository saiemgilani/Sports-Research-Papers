<!-- source: library/preprints/arXiv/2026/2026 - Learning from Instructors Instruction-Guided Tai Chi Action Quality Assessment without Task-Specific Annotations and Training - Shen et al.pdf -->
<!-- item: https://arxiv.org/abs/2612.36555 -->
<!-- authors: Qingwei Shen, Yuchuan Deng, Hongyang Li, Zijie Xin, Jingyu Liu, Ruihong Yin, Juan Zhong, Fugui Gao, Xirong Li -->
<!-- machine conversion from the stored PDF via pdftotext, 2026-12-23; equations, tables and figures are NOT preserved - consult the PDF for those -->

# Learning from Instructors: Instruction-Guided Tai Chi Action Quality Assessment without Task-Specific Annotations and Training

                                                 Learning from Instructors: Instruction-Guided Tai Chi Action Quality
                                                     Assessment without Task-Specific Annotations and Training

                                                                 Qingwei Shen, Yuchuan Deng, Hongyang Li, Zijie Xin, Jingyu Liu,
                                                                      Ruihong Yin*, Juan Zhong, Fugui Gao, and Xirong Li
                                                                                  Renmin University of China
arXiv:2612.36555v1 [cs.CV] 22 Dec 2026




                                                                     Abstract                                 gles and relative joint positions, are more clearly observable
                                                                                                              at particular moments during execution. Therefore, provid-
                                         Action Quality Assessment (AQA) for Tai Chi is challeng-             ing useful coaching feedback requires determining when to
                                         ing because technical instructions prescribe specific move-          inspect a movement, which joint relationships to examine,
                                         ments at specific moments. This requirement makes anno-              and how to use the resulting evidence to identify execution
                                         tations difficult to obtain and limits the use of annotation-        errors and provide corrective guidance.
                                         dependent methods. AQA with pre-trained multimodal large                 Existing Tai Chi AQA studies [12, 22, 26] primarily
                                         language models (MLLMs) can ease this problem, but it                characterize overall form-level scores, paying less explicit
                                         is limited by inaccurate visual perception. To address               attention to which movement phases are more relevant to
                                         these challenges, we propose a novel framework named                 assessing specific technical requirements. More broadly,
                                         TaiChiCoach, using technical instructions and instruc-               AQA research [4, 30, 33] has explored fine-grained tempo-
                                         tor demonstrations to generate coaching feedback with-               ral annotations and modeling to capture the internal struc-
                                         out task-specific annotations or additional model train-             ture of action sequences, improving the assessment perfor-
                                         ing. The framework proceeds in four steps. First, Hu-                mance. However, these approaches remain focused on score
                                         man Pose Estimation reconstructs 3D human poses from                 prediction, offering limited guidance on specific execution
                                         the videos. Second, Instruction-Guided Checkpoint De-                errors and how to correct them.
                                         sign translates technical instructions into checkpoints com-             Recent approaches [3, 7, 13, 34], such as TechCoach [15]
                                         putable from the poses. Third, Checkpoint-Based Moment               and AgentCoach [17], move beyond numerical scoring to
                                         Localization uses these checkpoints to locate assessment             generate coaching feedback. However, such methods re-
                                         moments. Fourth, Evidence-Grounded Feedback Genera-                  quire task-specific training on data annotated with coaching
                                         tion prompts an MLLM to compare practitioner and in-                 feedback. Collecting fine-grained coaching annotations for
                                         structor checkpoint values, diagnose execution errors and            the 24-form Tai Chi routine is particularly costly because of
                                         generate coaching feedback, reducing reliance on direct vi-          its diverse forms, long motion sequences, and dependence
                                         sual perception. To the best of our knowledge, this is the           on domain expertise. Pretrained MLLMs [6, 20, 27], with
                                         first work to provide coaching feedback for Tai Chi. Human           their capacity for zero-shot generalization, offer a potential
                                         evaluation shows that the generated coaching feedback is             alternative without task-specific fine-tuning. Nevertheless,
                                         judged reasonable in 88.5% cases.                                    applying them directly to Tai Chi AQA does not guarantee
                                                                                                              accurate understanding of human poses. Our experiments
                                                                                                              show that, in a zero-shot setting, MLLM can misjudge fine-
                                         1. Introduction                                                      grained pose details, resulting in incorrect coaching feed-
                                                                                                              back for Tai Chi AQA. For example, the model misunder-
                                         Tai Chi is a popular daily fitness exercise. Instructors             stand the practitioner’s stance sufficiently wide and pro-
                                         can help practitioners identify and correct execution errors.
                                                                                                              vides positive feedback instead of identifying the execution
                                         However, such guidance is not always available. There-
                                                                                                              error (see Fig. 1b). These observations motivate compar-
                                         fore, automated action quality assessment based on Tai Chi           ing practitioner and instructor movements using 3D pose to
                                         videos can bridge this gap.                                          provide explicit evidence for coaching feedback.
                                            Tai Chi forms follow technical instructions that specify              Motivated by these challenges, this work proposes a
                                         the posture and coordination of body parts. Some move-               novel instruction-guided framework for Tai Chi action qual-
                                         ment details relevant to these instructions, such as joint an-
                                                                                                              ity assessment that generates coaching feedback without
                                           * Corresponding author.                                            task-specific annotation and additional model training. Us-


                                                                                                          1

Figure 1. TaiChiCoach vs. its predecessors. (a) Annotation-Dependent AQA: Collecting fine-grained coaching annotations for Tai Chi
requires domain expertise and involves examining multiple assessment moments within long movement sequences, making the process
time-consuming. (b) Direct Zero-Shot MLLM: Direct Zero-Shot MLLM (e.g., Qwen-3.8-Max [20]) for Tai Chi AQA struggles to accu-
rately understand human pose from the videos and identify execution errors. (c) TaiChiCoach (Ours): Our TaiChiCoach can diagnose the
execution errors accurately and generate actionable coaching feedback, without task-specific annotation and additional model training.


ing the instructor’s demonstrations as a reference, this              links potential execution errors and corrective suggestions
framework comprises four key steps. First, Human Pose                 to observable instruction-guided pose evidence.
Estimation reconstructs 3D poses from both instructor and                 To the best of our knowledge, this is the first work to
practitioner videos. This reduces reliance on direct visual           generate coaching feedback for Tai Chi action quality as-
understanding. Second, Instruction-Guided Checkpoint De-              sessment. Our contributions are summarized as follows:
sign maps technical instructions to checkpoints defined by            • We propose a novel instruction-guided framework for Tai
computable pose measurements, making the corresponding                   Chi AQA, without task-specific annotation and additional
assessment requirements explicit and measurable. Third,                  model training.
Checkpoint-based Moment Localization derives the assess-              • We introduce Instruction-Guided Checkpoint Design to
ment moments from these checkpoints, aligning temporal                   translate technical instructions into measurable pose
frame selection with the technical instructions. Fourth,                 checkpoints.
Evidence-Grounded Feedback Generation compares prac-                  • We develop Checkpoint-based Moment Localization to
titioner and instructor checkpoint measurements, identifies              locate suitable assessment moments based on the com-
execution errors, and generates coaching feedback. This                  putable checkpoints.



                                                                  2

• We devise Evidence-Grounded Feedback Generation to                 mentary and corrective demonstrations for physical activity.
  recognize execution errors and generate coaching feed-             BioCoach [13] presents a biomechanics-grounded vision-
  back using pose evidence from specific moments and                 language framework to yield fitness coaching feedback.
  checkpoints.                                                       These approaches move beyond numerical scoring, but rely
• Human evaluation shows an agreement rate of 88.5%,                 on task-specific training with expert-annotated feedback,
  supporting the effectiveness of our framework.                     making data preparation and model adaptation costly.
                                                                         To reduce dependence on task-specific annotations and
2. Related Work                                                      training, recent work has investigated the potential of pre-
                                                                     trained MLLMs [6, 14, 20, 23, 27, 28] for AQA. [25] mea-
2.1. AQA for Tai Chi                                                 sures the zero-shot scoring capability of pretrained MLLMs
Existing research on Tai Chi AQA [12, 22, 26] has devel-             for AQA, which demonstrates only modest performance.
oped dedicated datasets and assessment methods. In de-               [11] observes that off-the-shelf MLLMs over-rely on prior
tail, UMONS-TAICHI [22] introduces a multimodal Tai Chi              knowledge when assessing action quality. These find-
motion capture dataset in which each video is labeled with           ings motivate exploring prior knowledge to support assess-
a ranking scale between 0 and 10. [12] proposes a two-               ment. AgentCoach [17] explores this direction by combin-
stage framework that first estimates 3D human poses and              ing MLLM reasoning with 3D pose [16] to generate coach-
then applies improved Dynamic Time Warping (DTW) [21]                ing feedback. By linking coaching points to specific pose-
to compare static and dynamic features between the prac-             related parameters, it provides an initial exploration of when
titioner’ pose and the standard pose. TaiChi-AQA [26]                and where to check the action. However, these correspon-
provides multi-dimensional form-level scores, along with             dences rely on a manually constructed taxonomy.
an attention-based framework for score prediction. How-                  Inspired by these studies, we propose an instruction-
ever, overall skill ratings and form-level scores alone do not       guided framework for Tai Chi AQA that uses technical in-
specify when a particular technical requirement should be            structions to determine when to examine a technical re-
checked or which joint relationships provide the assessment          quirement and which joint relationships to measure. 3D
evidence. Furthermore, these methods do not offer action-            pose provides explicit and computable movement evidence
able coaching feedback to guide daily Tai Chi practice.              for comparison between instructor and practitioner, reduc-
                                                                     ing reliance on direct video understanding by MLLMs. Pre-
2.2. Fine-Grained Temporal Modeling for AQA                          trained MLLMs interpret this evidence according to the
AQA studies [1, 4, 8–10, 29–31, 33] have explored fine-              technical instructions to identify execution errors and gen-
grained temporal modeling to capture the internal structure          erate coaching feedback, without task-specific annotations
of action sequences. For example, FineDiving [30] intro-             and additional model training.
duces a diving dataset in which each action is manually
decomposed into consecutive steps with sub-action labels             3. Method
and temporal boundaries. It also proposes a procedure-
                                                                     This work aims to use Tai Chi instructions as guidance and
aware assessment method that segments input videos into
                                                                     the instructor’s video as a reference to generate coaching
steps and uses cross-attention [24] to compare their step-
                                                                     feedback for Tai Chi, without task-specific annotation and
level features for score prediction. LOGO [33] extends the
                                                                     additional model training. As illustrated in Fig. 2, the
fine-grained temporal annotation to multi-person long-form
                                                                     framework takes Tai Chi technical instructions and videos
artistic swimming, providing frame-wise action and forma-
                                                                     of the instructor and practitioner as inputs and comprises
tion annotations. TPT [4] adopts a set of learnable queries to
                                                                     four steps: (1) Human Pose Estimation, which reconstructs
implicitly capture fine-grained temporal structure of an ac-
                                                                     3D pose to support the visual understanding of MLLM; (2)
tion. These studies demonstrate the benefits of fine-grained
                                                                     Instruction-Guided Checkpoint Design, which constructs
temporal modeling for AQA. However, they primarily focus
                                                                     computable checkpoints from Tai Chi technical instruc-
on score prediction, offering limited support for identifying
                                                                     tions; (3) Checkpoint-based Moment Localization, which
specific execution errors and providing suggestions on how
                                                                     locates assessment moments based on these checkpoints;
to correct them.
                                                                     and (4) Evidence-Grounded Feedback Generation, which
2.3. Coaching Feedback Generation for AQA                            utilizes an MLLM to compare instructor and practitioner
                                                                     checkpoint measurements at the localized moments, iden-
Another line of work [2, 3, 5, 7, 13, 18, 34, 35] focuses            tify execution errors, and generate coaching feedback.
on generating coaching feedback. For instance, NAE [34]
introduces narrative action evaluation to generate profes-           3.1. Human Pose Estimation
sional feedback on diving execution. ExpertAF [3] com-
                                                                     To address MLLMs’ limitations in understanding human
bines video and 3D pose to produce actionable expert com-
                                                                     poses from video, this work first extracts 3D human poses

                                                                 3

Figure 2. Framework of our proposed TaiChiCoach. A pretrained 3D pose estimator first reconstructs 3D human poses from instructor
and practitioner videos. Then, Instruction-Guided Checkpoint Design extracts computable checkpoints from Tai Chi technical instructions.
Checkpoint-based Moment Localization uses these checkpoints to locate assessment moments in an instructor demonstration and transfers
them to other videos through DTW alignment. Finally, Evidence-Grounded Feedback Generation guides an MLLM to identify execution
errors and generate actionable coaching feedback, using structured checkpoint measurements at the selected moments as evidence.


from both instructor and practitioner videos. The pretrained           such as the angle between the shoulder and hip lines; (3)
Fast SAM 3D Body [32] is used, which includes an MHR-                  directional joint offsets, such as the right wrist’s upward off-
to-SMPL conversion module. This whole process to obtain                set from the pelvis; and (4) Euclidean joint distances, such
the SMPL representation is denoted by                                  as the distance between the right wrist and pelvis. Each
                                                                       operation also specifies its input points and their order, cal-
                       (Jt , θt ) = F (It )                  (1)       culation rule, measurement unit, and output components.
                                                                          Checkpoint Design. We split the technical instructions
where It ∈ RH×W ×3 is one frame in the video, and Jt ∈                 into text segments at punctuation marks and assign each
R24×3 denotes predicted 3D joint coordinates. θt contains              segment a unique identifier. The segments, complete techni-
the estimated SMPL rotation and shape parameters.                      cal instructions, form information, measurement specifica-
   Then, the SMPL pose parameters are applied in the                   tion, and output guidelines are then structured and prompted
following stages. In Checkpoint-based Moment Localiza-                 into a pretrained MLLM. The MLLM selects relevant joints
tion (see Sec. 3.3), the joint coordinates support checkpoint          or midpoints and combines them with the available opera-
measurement, while the joint rotations enable DTW-based                tions to define pose measurements, and generate the corre-
alignment. Besides, we serialize joint names and 3D coor-              sponding temporal conditions for moment localization. For
dinates into structured prompts to provide pose evidence for           example, the requirement to keep the right elbow slightly
Evidence-Grounded Feedback Generation (see Sec. 3.4).                  bent can be associated with the angle formed by the right
3.2. Instruction-Guided Checkpoint Design                              shoulder, elbow, and wrist, with the elbow as the vertex.
                                                                          For each text segment, the MLLM produces a checkpoint
Instruction-Guided Checkpoint Design translates Tai Chi                and classifies it as direct, proxy, or unsupported based on the
technical instructions into candidate checkpoints, each rep-           evidence from joint measurements. Observation limitations
resented by computable pose metrics (e.g., left wrist height)          are explicitly recorded for requirements involving palm ori-
and checking conditions (e.g., local maximum). The met-                entation, muscle relaxation, or actual weight bearing. The
rics specify which joint relationships to examine, while               same measurement may support multiple checkpoints.
the conditions guide subsequent moment localization (see
Sec. 3.3). The module comprises two steps:                             3.3. Checkpoint-based Moment Localization
   Measurement Tool Definition. We define a generic mea-               Based on the checkpoints measurements and conditions ob-
surement based on SMPL joint coordinates. The avail-                   tained in Sec. 3.2, Checkpoint-based Moment Localization
able input points include SMPL joints and the midpoints                identifies assessment moments (i.e., when to assess) in an
between paired left and right joints at the hips, shoulders,           instructor demonstration and transfers them to practitioner
wrists, and ankles. These points support four measurement              or other instructor videos through DTW alignment. As pre-
operations: (1) three-point joint angles, such as the right            sented in Fig. 3, it comprises two steps:
shoulder-elbow-wrist angle; (2) four-point vector angles,


                                                                   4

Figure 3. Details of Checkpoint-based Moment Localization. It includes two parts: (a) Moment Selection: The checkpoints measure-
ments are first organized into time series. Then, a candidate interval and a representative frame within it are selected according to the
checkpoint conditions. (b) Moment Alignment: DTW aligns pose sequences using the mean geodesic distance over SMPL parameters,
transferring the selected instructor moments to target videos.


   Moment Selection. We first compute the checkpoint                       Evidence Preparation. We compute the selected check-
measurements defined in Sec. 3.2 for each frame of the                 point measurements for the practitioner and instructors.
instructor demonstration and organize them into scalar time            To account for variation across instructor demonstrations,
series. These series are smoothed using a sliding-window               we construct two reference intervals for each checkpoint
median filter, and temporal derivatives are estimated to cap-          from valid instructor summaries: (1) [m − 2M AD, m +
ture changes and stability. For each target assessment mo-             2M AD], where m and M AD denote the median and me-
ment, we evaluate temporal conditions within a predefined              dian absolute deviation across instructors. (2) [P 10, P 90],
part of the corresponding form. Each condition converts                where P 10 and P 90 are the 10th and 90th percentiles
the relevant measurement values or derivatives into frame-             of these measurements. The practitioner’s value is clas-
level scores between 0 and 1. We combine these condition               sified as below, within, or above each interval. Dis-
scores through a weighted average to obtain a frame-level              agreement between these two comparisons is recorded
localization score. Candidate intervals are identified using           as a reliability warning, alongside indicators of measure-
the score thresholds and minimum-duration requirements of              ment stability. Then, we combine the resulting evi-
the essential conditions. An interval and its representative           dence with technical instructions and checkpoint measure-
moment are then selected according to the corresponding                ment definitions to form a structured textual input for
predefined selection policy.                                           MLLM reasoning.
   Moment Alignment. To address differences in execu-                      Reasoning. Guided by explicit reasoning and output in-
tion speed, we use DTW [21] to establish frame correspon-              structions, the MLLM first interprets checkpoint compar-
dences between Tai Chi videos. The alignment cost be-                  isons according to the technical instructions, treating ref-
tween two frames is defined as the mean geodesic distance              erence intervals as descriptive evidence. Then, it com-
over the SMPL joint rotations. Based on these frame-level              bines relevant comparisons to generate up to three priori-
costs, DTW finds an alignment path that preserves temporal             tized findings with coaching suggestions, each linked to in-
order and minimizes the cumulative frame-level cost.                   struction segments and numerical evidence. Unusable mea-
                                                                       surements cannot support findings, while reliability warn-
3.4. Evidence-Grounded Feedback Generation                             ings require tentative conclusions. The model may return
Evidence-Grounded Feedback Generation identifies poten-                no findings when evidence is insufficient.
tial execution errors and generates coaching feedback from
pose evidence. It comprises two stages:


                                                                   5

4. Experiments
4.1. Dataset and Evaluation Metrics
Dataset. We collected 56 practitioner videos and 146 in-
structor videos of Tai Chi, then selected ten videos from
each group with the best filming conditions and segmented
them into 24 form-level clips, yielding 480 clips in total.
Measurements from the ten selected instructors provide the
reference checkpoint values for assessment.
   Given the effort required for precise temporal annota-           Figure 4. Human evaluation of the generated coaching feedback
tion, we label ground-truth timestamps for seven intermedi-         on 520 cases. Each bar shows the percentages of reasonable, prob-
ate moments from the first three forms of a single instructor       lematic, and cannot-judge ratings, normalized over the number of
video to evaluate moment localization. For coaching feed-           assessed units n.
back generation, we consider 52 assessment moments per
practitioner, including 24 final postures and 28 intermediate       Table 1. Moment localization on seven intermediate moments
moments, yielding 520 cases across ten practitioners.               from one instructor video. The manually provided final-posture
   Evaluation Metrics. For moment localization, we                  boundaries are excluded. Lower is better for all metrics.
report mean absolute error (MAE), normalized MAE
(nMAE), and maximum absolute error (MaxAE). For N                      Method               MAE (s)     nMAE (%)      MaxAE (s)
evaluated moments, let mi = |t̂i − ti | denote the absolute            Uniform                 1.576           8.50         4.167
difference between the predicted and annotated timestamps,             AgentCoach-style        1.410           7.68         4.033
and let Ti denote the duration of the corresponding Tai Chi            Ours                    0.343           2.18         0.500
form:
                                    N
                                 1 ∑︂
                      MAE =            mi ,                         4.3. Main Results
                                N i=1
                                  N                                 Moment localization. We compare our moment localiza-
                              1 ∑︂ mi                    (2)
                   nMAE =              ,                            tion with Uniform sampling and an AgentCoach-style lo-
                              N i=1 Ti                              cator inspired by AgentCoach [17]. Uniform samples se-
                  MaxAE = max mi .                                  lects assessment moments at equal time intervals within
                              1≤i≤N                                 each form. AgentCoach-style locator selects the minimum
MAE and nMAE measure the average absolute timestamp                 or maximum of a predefined primary checkpoint. For fair-
error between predictions and annotations, MaxAE mea-               ness, all mothods use the same form boundaries. Both
sures the largest absolute error. We report MAE and                 AgentCoach-style locator and Ours additionally share the
MaxAE in seconds and nMAE as a percentage. If moment                same predefined static search ranges, while ours retains its
i has no valid prediction, its error is set to Ti .                 geometric conditions and temporal constraints.
   For coaching feedback, we report the percentages of                  Tab. 1 compares the moment localization performance
feedback units labeled as reasonable, problematic, and can-         of these methods. Our method achieves an MAE of 0.343 s,
not judge by human reviewers. We compute these percent-             an nMAE of 2.18%, and a MaxAE of 0.500 s. Uniform
ages separately for diagnostic findings, corrective guidance        and AgentCoach-style obtain MAEs of 1.576 s and 1.410 s,
sentences, and complete coach summaries, using the num-             respectively, with maximum errors of 4.167 s and 4.033 s.
ber of assessed units for each component as denominator.            These results demonstrates that our method obtains lowest
                                                                    moment localization error.
4.2. Implementation Details                                             Fig. 5 illustrates representative localization results. Ex-
We use GPT-6 Astra [19] offline to define computable                ample (a) shows that Uniform sampling locates a moment
checkpoints and moment localization conditions from the             from another action phase. In example (b), AgentCoach-
technical instructions. These specifications remain fixed           style locates a moment showing ball-holding pose rather
during inference. All MLLM-based feedback generation                than the intended bow-stance pose, producing an error of
settings use Qwen-3.8-Max [20], with temperature 0.2 and            3.533 s, compared with 0.467 s for Ours. Therefore, our
top-p 0.8. Reasoning is enabled with a budget of 4,000 to-          method achieves the best overall localization performance.
kens, and the maximum output length is 16,384 tokens.                  Coaching feedback. We report human evaluation on
                                                                    520 cases, comprising 240 final postures and 280 interme-
                                                                    diate moments. Four volunteers with prior Tai Chi experi-
                                                                    ence reviewed the generated feedback after receiving two


                                                                6

Figure 5. Examples of moment localization results. From left to right, the columns show manually annotated frames and those located
by Uniform, AgentCoach-style, and Ours.


hours of training from a Tai Chi expert. Each case was as-          Table 2. Feedback generation settings on 30 target moments. PKF
sessed by one reviewer, who could consult the technical in-         denotes paired practitioner and instructor keyframes.
structions, paired instructor and practitioner keyframes, the
                                                                                        Practitioner Instructor Technical   Paired Checkpoint
corresponding form-level video, and the complete routine            Setting                video       video instructions keyframes   data    MLLM
video alongside the generated feedback.                             A                       ✓         –         –         –         –        ✓
    The evaluation includes 1,075 diagnostic findings, 1,416        B                       ✓         ✓         –         –         –        ✓
                                                                    C                       ✓         ✓         ✓         –         –        ✓
corrective guidance sentences, and 520 coach summaries.             D                       –         –         ✓         ✓         –        ✓
Fig. 4 reports the proportions of reasonable, problematic,          TaiChiCoach             –         –         ✓         –         ✓        ✓
                                                                    TaiChiCoach + PKF       –         –         ✓         ✓         ✓        ✓
and cannot-judge ratings. The trained reviewers rate most           Rule                    –         –         ✓         –         ✓        –
assessed feedback units as reasonable: 89.95% of diagnos-
tic findings, 90.18% of corrective guidance sentences, and
81.15% of coach summaries. Put it together, 88.5% of the                 Fig. 6 presents coaching feedback excerpts for the
3,011 annotated items were reviewed as reasonable. These            same practitioner’s second right bow-stance parting mo-
results proves the effectiveness of the proposed method in          ment across all settings. Incorrect statements in the coach-
generating reasonable coaching feedback.                            ing feedback are highlighted in red. We can observe that
                                                                    all settings except TaiChiCoach and TaiChiCoach + PKF
4.4. Ablation Studies                                               exhibit varying degrees of errors, demonstrating the effec-
MLLM input configurations. To investigate the contribu-             tiveness of our method.
tion of each component to coaching feedback generation,
we ablate the inputs to the MLLM. Tab. 2 summarizes                 5. Conclusions
seven settings for ablation study, which are evaluated on
                                                                    This work presents TaiChiCoach, an instruction-guided
30 target moments from three practitioners, with ten mo-
                                                                    framework for Tai Chi AQA that generates coaching feed-
ments per practitioner. Setting A uses the practitioner video
                                                                    back without task-specific quality annotations and addi-
only, B adds an instructor video, and C further adds tech-
                                                                    tional model training. By combining technical instruc-
nical instructions. D replaces the videos with paired in-
                                                                    tions with reconstructed 3D poses, TaiChiCoach intro-
structor and practitioner keyframes while retaining the in-
                                                                    duces Instruction-Guided Checkpoint Design to obtain
structions. Our method, TaiChiCoach uses technical in-
                                                                    computable checkpoints from technical instructions. Then,
structions and checkpoint measurements without visual in-
                                                                    Checkpoint-based Motion Localization identifies relevant
put. TaiChiCoach + PKF adds the same paired keyframes
                                                                    assessment moments based on these checkpoints. Finally,
used by D. Setting Rule uses the same structured input as
                                                                    Evidence-grounded Feedback Generation employs MLLM
TaiChiCoach, but generates feedback using fixed decision
                                                                    to identify execution errors and generate coaching feed-
rules and templates instead of MLLM reasoning.
                                                                    back based on explicit pose comparisons between instruc-


                                                                7

Figure 6. Coaching Feedback excerpts across seven input configurations for the same practitioner and target moment. The image pairs are
shown for context and are used as model inputs only in settings D and TaiChiCoach+PKF. Inaccurate statements are highlighted in red.
Box colors indicate different setting groups, not feedback correctness.


tors and practitioners. TaiChiCoach achieves an agreement
rate of 88.5% on 240 practitioner videos, indicating the con-
sistency between its generated feedback and human judg-
ments.


                                                                  8

References                                                                [16] Camillo Lugaresi, Jiuqiang Tang, Hadon Nash, Chris Mc-
                                                                               Clanahan, Esha Uboweja, Michael Hays, Fan Zhang, Chuo-
 [1] Qi An, Mengshi Qi, and Huadong Ma. Multi-stage con-                       Ling Chang, Ming Guang Yong, Juhyun Lee, et al. Medi-
     trastive regression for action quality assessment. In ICASSP,             apipe: A framework for building perception pipelines. arXiv
     2024. 3                                                                   preprint arXiv:1906.08172, 2019. 3
 [2] Kumar Ashutosh and Kristen Grauman. Learning skill-                  [17] Dizhi Ma, Jiakun Yu, Xinyi Wang, Xiyun Hu, Liang He,
     attributes for transferable assessment in video, 2026. 3                  Sooyeon Jeong, and Karthik Ramani. AgentCoach: Llm-
 [3] Kumar Ashutosh, Tushar Nagarajan, Georgios Pavlakos,                      based adaptive coaching feedback for motor skill learning.
     Kris Kitani, and Kristen Grauman. Expertaf: Expert action-                In CHI, 2026. 1, 3, 6
     able feedback from video. In CVPR, 2025. 1, 3
                                                                          [18] Filip Noworolnik and Joanna Jaworek-Korjakowska. Assess-
 [4] Yang Bai, Desen Zhou, Songyang Zhang, Jian Wang, Er-                      ing the quality of soccer shots from single-camera video with
     rui Ding, Yu Guan, Yang Long, and Jingdong Wang. Ac-                      vision-language models and motion features. In ICCVW,
     tion quality assessment with temporal parsing transformer.                2025. 3
     In ECCV, 2022. 1, 3
                                                                          [19] OpenAI. GPT-6 Astra: The next generation in intelligence
 [5] Edoardo Bianchi, Jacopo Staiano, and Antonio Liotta.
                                                                               for work. https://deploymentsafety.openai.
     ProfVLM: A lightweight video-language model for multi-
                                                                               com/gpt-6-astra, 2026. Accessed: 2026-11-16. 6
     view proficiency estimation. 2026. 3
                                                                          [20] Qwen Team. Qwen3.8-Max: A new bar for coding and
 [6] Gheorghe Comanici, Eric Bieber, Mike Schaekermann, Ice
                                                                               cowork. https://qwen.ai/blog?id=qwen3.8,
     Pasupat, Noveen Sachdeva, Inderjit Dhillon, Marcel Blis-
                                                                               2026. Accessed: 2026-11-16. 1, 2, 3, 6
     tein, Ori Ram, Dan Zhang, Evan Rosen, et al. Gemini 2.5:
                                                                          [21] Hiroaki Sakoe and Seibi Chiba. Dynamic programming al-
     Pushing the frontier with advanced reasoning, multimodality,
                                                                               gorithm optimization for spoken word recognition. IEEE
     long context, and next generation agentic capabilities. arXiv
                                                                               transactions on acoustics, speech, and signal processing,
     preprint arXiv:2507.06261, 2025. 1, 3
                                                                               1978. 3, 5
 [7] Xu Dong, Wanqing Li, Anthony Adeyemi-Ejeye, and An-
                                                                          [22] Mickaël Tits, Sohaı̈b Laraba, Eric Caulier, Joëlle Tilmanne,
     drew Gilbert. BoT-Feedback: Grounding multimodal rea-
                                                                               and Thierry Dutoit. UMONS-TAICHI: A multimodal motion
     soning in biomechanical evidence for explainable human ac-
                                                                               capture dataset of expertise in taijiquan gestures. Data in
     tion feedback. arXiv preprint arXiv:2610.06972, 2026. 1,
                                                                               brief, 2018. 1, 3
     3
 [8] Xu Dong, Xinran Liu, Wanqing Li, Anthony Adeyemi-                    [23] Hugo Touvron, Louis Martin, Kevin Stone, Peter Albert,
     Ejeye, and Andrew Gilbert. UIL-AQA: Uncertainty-aware                     Amjad Almahairi, Yasmine Babaei, Nikolay Bashlykov,
     clip-level interpretable action quality assessment: X. dong et            Soumya Batra, Prajjwal Bhargava, Shruti Bhosale, et al.
     al. IJCV, 2026. 3                                                         Llama 2: Open foundation and fine-tuned chat models. arXiv
                                                                               preprint arXiv:2307.09288, 2023. 3
 [9] Huilin Ge, Bingying Hu, Yixuan Zhao, Xiangbo Shu, Meiqi
     Cao, and Zheng Wang. MN-AQA: Multi-stage neuro-                      [24] Ashish Vaswani, Noam Shazeer, Niki Parmar, Jakob Uszko-
     symbolic action quality assessment for explainable diving                 reit, Llion Jones, Aidan N Gomez, Łukasz Kaiser, and Illia
     scoring. Pattern Recognition, 2026.                                       Polosukhin. Attention is all you need. 2017. 3
[10] Kumie Gedamu, Yanli Ji, Yang Yang, Jie Shao, and                     [25] Henry O Velesaca, David Freire-Obregon, Luigi Miranda,
     Heng Tao Shen. Self-supervised sub-action parsing network                 and Abel Reyes-Angulo. Can vision-language models judge
     for semi-supervised action quality assessment. TIP, 2024. 3               olympic diving? from reasoning to scores in zero-shot action
[11] Rui Henriques, Ricardo Rei, Pedro Henrique Martins, et al.                quality assessment. arXiv preprint arXiv:2609.19354, 2026.
     Can vision language models judge action quality? an em-                   3
     pirical evaluation. arXiv preprint arXiv:2604.08294, 2026.           [26] Dejin Wang, Fengyan Lin, Kexin Zhu, and Zhide Chen.
     3                                                                         TaiChi-AQA: A dataset and framework for action quality as-
[12] Shouming Hou, Aoyu Xia, Zixuan Lu, and Weibo Yang. In-                    sessment and visual analysis. IET Computer Vision, 2026. 1,
     terpretable two-stage action quality assessment via 3d human              3
     pose estimation and dynamic feature alignment. The Visual            [27] Weiyun Wang, Zhangwei Gao, Lixin Gu, Hengjun Pu, Long
     Computer, 2025. 1, 3                                                      Cui, Xingguang Wei, Zhaoyang Liu, Linglin Jing, Shenglong
[13] Yuyang Ji, Yixuan Shen, Shengjie Zhu, Yu Kong, and Feng                   Ye, Jie Shao, et al. InternVL3.5: Advancing open-source
     Liu. From 3d pose to prose: Biomechanics-grounded vision-                 multimodal models in versatility, reasoning, and efficiency.
     language coaching. In CVPR, 2026. 1, 3                                    arXiv preprint arXiv:2508.18265, 2025. 1, 3
[14] Feng Li, Renrui Zhang, Hao Zhang, Yuanhan Zhang, Bo Li,              [28] Zhiyu Wu, Xiaokang Chen, Zizheng Pan, Xingchao Liu,
     Wei Li, Zejun Ma, and Chunyuan Li. Llava-next-interleave:                 Wen Liu, Damai Dai, Huazuo Gao, Yiyang Ma, Chengyue
     Tackling multi-image, video, and 3d in large multimodal                   Wu, Bingxuan Wang, Zhenda Xie, Yu Wu, Kai Hu, Jiawei
     models. arXiv preprint arXiv:2407.07895, 2024. 3                          Wang, Yaofeng Sun, Yukun Li, Yishi Piao, Kang Guan,
[15] Yuan-Ming Li, An-Lan Wang, Ling-An Zeng, Kun-Yu Lin,                      Aixin Liu, Xin Xie, Yuxiang You, Kai Dong, Xingkai Yu,
     Yu-Ming Tang, and Weishi Zheng. Techcoach: Towards                        Haowei Zhang, Liang Zhao, Yisong Wang, and Chong Ruan.
     technical-point-aware descriptive action coaching. In AAAI,               DeepSeek-VL2: Mixture-of-experts vision-language models
     2026. 1                                                                   for advanced multimodal understanding. 2024. 3


                                                                      9

[29] Huangbiao Xu, Xiao Ke, Yuezhou Li, Rui Xu, Huanqi Wu,
     Xiaofeng Lin, and Wenzhong Guo. Vision-language action
     knowledge learning for semantic-aware action quality as-
     sessment. In ECCV, 2024. 3
[30] Jinglin Xu, Yongming Rao, Xumin Yu, Guangyi Chen, Jie
     Zhou, and Jiwen Lu. Finediving: A fine-grained dataset for
     procedure-aware action quality assessment. In CVPR, 2022.
     1, 3
[31] Jinglin Xu, Sibo Yin, Guohao Zhao, Zishuo Wang, and
     Yuxin Peng. Fineparser: A fine-grained spatio-temporal ac-
     tion parser for human-centric action quality assessment. In
     CVPR, 2024. 3
[32] Timing Yang, Sicheng He, Hongyi Jing, Jiawei Yang, Zhijian
     Liu, Chuhang Zou, and Yue Wang. Fast SAM 3D Body: Ac-
     celerating sam 3d body for real-time full-body human mesh
     recovery. In ECCV, 2026. 4
[33] Shiyi Zhang, Wenxun Dai, Sujia Wang, Xiangwei Shen, Ji-
     wen Lu, Jie Zhou, and Yansong Tang. Logo: A long-form
     video dataset for group action quality assessment. In CVPR,
     2023. 1, 3
[34] Shiyi Zhang, Sule Bai, Guangyi Chen, Lei Chen, Jiwen Lu,
     Junle Wang, and Yansong Tang. Narrative action evaluation
     with prompt-guided multimodal interaction. In CVPR, 2024.
     1, 3
[35] Kaili Zheng, Kaiwen Wang, Xun Zhu, Qingyuan Yang,
     Chenyi Guo, and Ji Wu. FitAQA: A benchmark of fitness ac-
     tion quality assessment for multimodal large language mod-
     els. arXiv preprint arXiv:2608.08736, 2026. 3




                                                                   10
