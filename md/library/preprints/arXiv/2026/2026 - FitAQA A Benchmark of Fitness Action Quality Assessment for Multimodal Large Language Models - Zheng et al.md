<!-- source: library/preprints/arXiv/2026/2026 - FitAQA A Benchmark of Fitness Action Quality Assessment for Multimodal Large Language Models - Zheng et al.pdf -->
<!-- item: https://arxiv.org/abs/2608.08736 -->
<!-- authors: Kaili Zheng, Kaiwen Wang, Xun Zhu, Qingyuan Yang, Chenyi Guo, Ji Wu -->
<!-- machine conversion from the stored PDF via pdftotext, 2026-12-08; equations, tables and figures are NOT preserved - consult the PDF for those -->

# FitAQA: A Benchmark of Fitness Action Quality Assessment for Multimodal Large Language Models

                                                             FitAQA: A Benchmark of Fitness Action Quality Assessment
                                                                      for Multimodal Large Language Models
                                                      Kaili Zheng1∗ , Kaiwen Wang1∗ , Xun Zhu1 , Qingyuan Yang2 , Chenyi Guo1† , Ji Wu1, 3, 4†
                                                 1
                                                     Department of Electronic Engineering, Tsinghua University 2 Xinjiang Region Sports Science Research Center
                                                 3
                                                     College of AI, Tsinghua University 4 Beijing National Research Center for Information Science and Technology
                                                                               guochy@mail.tsinghua.edu.cn, wuji_ee@tsinghua.edu.cn


                                                                      Abstract                               increasingly important for corrective feedback and person-
arXiv:2608.08736v3 [cs.AI] 7 Dec 2026




                                                                                                             alized guidance. Consequently, fitness AQA has attracted
                                          Fitness Action Quality Assessment (AQA) is important for           increasing attention in recent years.
                                          intelligent sports training, yet the capabilities of Multimodal
                                          Large Language Models (MLLMs) in this setting remain un-              Meanwhile, Multimodal Large Language Models
                                          derexplored. Existing benchmarks rely on action-specific an-       (MLLMs) (Liu et al. 2023; Hurst et al. 2024; Maaz et al.
                                          notation schemes and focus primarily on final assessment out-      2024; Contributors 2026) have shown growing capabilities
                                          puts, offering limited insight into how models assess exercise     in general visual understanding. Unlike traditional methods
                                          quality. We introduce FitAQA, a systematic benchmark for           that predict scores (Tang et al. 2020; Yu et al. 2021) or labels
                                          evaluating MLLMs in fitness AQA, containing 2,219 videos           for predefined action types (Hülsmann et al. 2018; Jaiswal
                                          and 5,512 QA instances across 30 bodyweight exercises. In          et al. 2025), MLLMs enable action-agnostic assessment with
                                          collaboration with experts in sports science, we develop a         free-form responses, making them a promising foundation for
                                          unified form error taxonomy that defines 38 recurring form
                                                                                                             flexible fitness coaching systems. Despite this potential, their
                                          errors within six complementary quality dimensions: align-
                                          ment, symmetry, stability, coordination, tempo, and complete-      effectiveness for fitness AQA remains underexplored.
                                          ness. This taxonomy provides a shared assessment framework            Unlike general video understanding tasks, fitness AQA
                                          across different exercises. FitAQA further formulates three        requires models to recognize the details of body posture
                                          evaluation tasks: perception for recognizing relevant visual       and motion dynamics that determine execution quality, and
                                          evidence, judgement for combining that evidence with do-           to reason with exercise-specific knowledge of proper form
                                          main knowledge to assess execution correctness, and tempo-         standards, common form errors, and basic biomechanical
                                          ral grounding for localizing form errors over time. Extensive      principles. Existing video understanding benchmarks for
                                          evaluation shows that current MLLMs still struggle to assess       MLLMs (Li et al. 2024a; Fu et al. 2025; Cai et al. 2025)
                                          exercise quality comprehensively and localize form errors pre-
                                          cisely. Controlled experiments highlight the importance of
                                                                                                             primarily evaluate semantic understanding of video content
                                          visual perception, as judgement performance improves sub-          and offer limited evidence of models’ sensitivity to such
                                          stantially with ground-truth perceptual evidence.                  quality-relevant posture and motion cues. Meanwhile, tradi-
                                                                                                             tional fitness AQA datasets are insufficient for systematically
                                        Dataset —                                                            evaluating MLLMs. They rely on scalar quality scores (Par-
                                          https://huggingface.co/datasets/Kelly0510/FitAQA                   mar and Morris 2019a), action-specific error labels (Youssef,
                                                                                                             Zaki, and Gomaa 2022), or unstructured descriptions (Li
                                                                                                             et al. 2024b). Consequently, results are difficult to compare
                                                                  Introduction                               across datasets and exercises. Moreover, evaluation of final
                                        Action Quality Assessment (AQA) aims to evaluate the qual-           outputs alone offers limited insight into why models fail.
                                        ity of human actions. Unlike conventional action recogni-               To bridge this gap, we introduce FitAQA, a benchmark for
                                        tion, which focuses on identifying what action is being per-         systematically evaluating MLLMs in fitness AQA, as illus-
                                        formed (Carreira and Zisserman 2017; Salehi et al. 2024),            trated in Figure 1. FitAQA contains 2,219 videos and 5,512
                                        AQA emphasizes how well the action is executed (Parmar               QA instances covering 30 bodyweight exercises, including
                                        and Tran Morris 2017; Parmar and Morris 2019b). This ca-             both short clips and longer videos. In collaboration with ex-
                                        pability is particularly important in fitness scenarios, where       perts in sports science, we develop a unified form error tax-
                                        subtle differences in posture, motion trajectory, and execution      onomy. Rather than defining a separate label space for each
                                        rhythm can directly affect training effectiveness and move-          exercise, the taxonomy defines 38 recurring posture and mo-
                                        ment safety (Wilk, Zajac, and Tufano 2021; Bonilla et al.            tion errors spanning six quality dimensions: alignment, sym-
                                        2022). With the growing popularity of online and home-               metry, stability, coordination, tempo, and completeness. Dur-
                                        based fitness training, automatic fitness AQA has become             ing annotation, annotators select all applicable form-error
                                                                                                             labels and describe how each selected error manifests in the
                                           ∗
                                               These authors contributed equally.                            video. The resulting annotations combine an action-agnostic
                                           †
                                               Corresponding author.                                         label space with video-specific descriptions of observable
    Existing Datasets                                                                                FitAQA Benchmark
  Quality Score                                       30 fitness exercises                       short clips (<10s)                    long videos (~30s)                        243
                                               •   Full-Body: Jumping Jack…
                                               •   Upper-Body: Push-up…                    QEVD-FIT-300k                         QEVD-FIT-COACH
                                               •   Lower-Body: Squat…                      EgoExo-Fitness                        QEVD-FIT-COACH-Benchmark
                                               •   Core-Strength: Reverse Crunch…                                                                                         1976
                                               •   Flexibility: Arm Circles…               Kinetics-700          UCF101          QEVD-FIT-COACH-Competition
  Correctness Label                                                                                                                                                     long      short
                                                                                         1) Unified Form Error Taxonomy
                                                   Alignment            Symmetry                    Stability             Coordination            Tempo             Completeness

  Action-specific Error Label
                       Push-up
                       • insufficient depth
                       • hip sagging
                       • elbow flare
                                              Forward Head Posture     ROM Asymmetry              Trunk Instability          Movement            Low Cadence          Insufficient ROM
                       Squat                     Lumbar Flexion        Load Asymmetry            Support Instability       Incoordination      Momentum-Driven         Missing Phase
                       • shallow depth                 …                                                                                              …                       …
                       • knee valgus
                       • forward lean                                                     2) Hierarchical Evaluation Tasks
  Unstructured Description                                      Perception                                         Judgement                         Temporal Grounding
        The back is not straight enough.      At the top of the movement, which best describes          In the video, is the glute bridge      When does the hip lift range of motion
                                              the position of the shoulders, hips, and knees?           performed correctly in terms of        fail to meet the required standard
        ROM=5.
                                              A. The hips reach the line between the                    hip height?                            during the glute bridge?
                                                  shoulders and knees                                   A. Yes
         Cannot systematically                B. The hips stay below the line between the               B. No
         evaluate MLLMs                           shoulders and knees



Figure 1: Overview of FitAQA. (a) Unified form error taxonomy enables cross-exercise evaluation through an action-agnostic
label space. (b) Hierarchical evaluation tasks decompose fitness AQA into perception, judgement, and temporal grounding.


evidence. FitAQA further defines three hierarchical evalu-                                              • We develop a unified form error taxonomy that defines
ation tasks: perception, judgement, and temporal grounding.                                               38 recurring errors across six quality dimensions, pro-
Paired perception and judgement questions target the same                                                 viding a shared label space for cross-exercise evaluation.
quality aspect. Perception evaluates whether models recog-                                                We further formulate hierarchical evaluation tasks that
nize the relevant visual evidence, whereas judgement further                                              decompose fitness AQA into perception, judgement, and
requires them to combine the observed evidence with do-                                                   temporal grounding.
main knowledge to assess execution correctness. Temporal                                                • We conduct an extensive evaluation of current MLLMs,
grounding extends the evaluation to longer videos by requir-                                              revealing limited recognition and temporal localization of
ing models to locate when a described form error occurs.                                                  quality-relevant posture and motion evidence. Controlled
Together, these tasks provide a hierarchical view of the capa-                                            experiments further identify visual perception as a key
bilities involved in fitness AQA, spanning visual perception,                                             bottleneck for judgement.
quality judgement, and temporal localization.
   We conduct an extensive evaluation of current MLLMs                                                                                Related Work
on FitAQA. The results show that most models perform on
                                                                                                      Traditional Action Quality Assessment Traditional AQA
par with or only marginally better than simple baselines,
                                                                                                      methods often formulate action assessment as score regres-
and none achieves consistently strong performance across
                                                                                                      sion or classification problems. Score regression is primarily
all six quality dimensions. Perception accuracy remains low
                                                                                                      adopted in competitive sports such as diving (Parmar and
across models, while providing ground-truth perceptual ev-
                                                                                                      Tran Morris 2017; Parmar and Morris 2019b), figure skat-
idence substantially improves judgement, identifying visual
                                                                                                      ing (Xu et al. 2019), gymnastics (Shao et al. 2020; Dong
perception as a key bottleneck. Temporal grounding also re-
                                                                                                      et al. 2024), artistic swimming (Zhang et al. 2023), and ski-
mains challenging, with performance degrading markedly
                                                                                                      ing (Zhang et al. 2025c), where professional judging sys-
under strict overlap thresholds, indicating limited ability to
                                                                                                      tems make quality scores naturally available as supervision.
precisely localize form errors. Taken together, these find-
                                                                                                      In contrast, classification-based AQA is more common in
ings suggest that capabilities demonstrated on general video
                                                                                                      fitness and rehabilitation scenarios, where scalar score su-
understanding benchmarks do not readily transfer to recog-
                                                                                                      pervision is not readily available. Some works (Liao, Vakan-
nizing and localizing the quality-relevant posture and motion
                                                                                                      ski, and Xian 2020) perform correctness classification to
evidence required for fitness AQA.
                                                                                                      determine whether an exercise is executed properly, while
   Our contributions are summarized as follows:                                                       others (Parmar, Gharat, and Rhodin 2022; Marusic, Tapus
 • We introduce FitAQA, a systematic benchmark for eval-                                              et al. 2025) define action-specific error labels and perform
   uating MLLMs in fitness AQA, comprising 2,219 videos                                               multi-label classification. However, both regression and clas-
   and 5,512 QA instances across 30 bodyweight exercises.                                             sification provide limited feedback for users. To improve in-
terpretability, several traditional methods further generate      annotation, the taxonomy was further refined in an itera-
explanatory feedback. For example, AIFit produces rule-           tive manner: annotators reported ambiguous or uncovered
based natural language feedback (Fieraru et al. 2021). Be-        cases, and the experts updated the taxonomy when a recur-
sides, Zhao et al. (Zhao et al. 2022) and Zheng et al. (Zheng     ring error could not be cleanly assigned to an existing type.
et al. 2023) provide skeleton-based feedback through weak         The final taxonomy defines 38 form errors across six quality
supervision. More recently, LLM-FMS (Xing et al. 2025)            dimensions. Alignment covers deviations in joint and body-
and Zhang et al. (Zhang et al. 2026) use LLMs to interpret        segment configuration, Symmetry captures left-right discrep-
structured pose-derived cues for explainable exercise assess-     ancies, and Stability concerns failures to maintain controlled
ment. Overall, traditional AQA methods still largely rely on      support and trunk position. Coordination captures temporal
task-specific models, predefined output spaces, or rule-based     relationships among body parts, Tempo concerns movement
cues, limiting their application in open-ended assessment.        rhythm and cadence, and Completeness assesses whether the
                                                                  required movement phases and range of motion are fully
MLLM-based Action Quality Assessment Recent stud-                 executed. The full taxonomy is provided in the Appendix.
ies have begun to adapt AQA to MLLMs by redesigning
task formulations and supervision signals for multimodal          Video Selection
reasoning and feedback generation. FLEX (Yin et al. 2025)
constructs multimodal and multiview fitness data with struc-      For perception and judgement, we select short clips of the
tured annotations of action steps, error types, and corrective    30 target exercises from QEVD-FIT-300k (Panchal et al.
feedback, enabling quality-related video question answer-         2024), EgoExo-Fitness (Li et al. 2024b), Kinetics-700 (Car-
ing. Qi et al. (Qi et al. 2025) introduce chain-of-thought        reira et al. 2019), and UCF101 (Soomro, Zamir, and Shah
annotations for explainable action form assessment. Pan-          2012). For temporal grounding, we use longer QEVD seg-
chal et al. (Panchal et al. 2024) study live fitness coach-       ments that show a single exercise with changes in execution
ing, where models need to decide both what feedback to            quality over time. The Appendix details how we filter short
provide and when to provide it, while BioCoach (Ji et al.         clips and segment workout videos.
2026) further grounds coaching feedback in 3D pose and
biomechanical cues. Dibenedetto et al. (Dibenedetto et al.        Video Annotation
2025) fine-tune a large multimodal model for fitness error        Video annotation in FitAQA is conducted based on the uni-
detection and temporal localization. Despite these advances,      fied form error taxonomy. Three annotators, all students ma-
existing MLLM-based AQA evaluations remain limited in             joring in sports, participated in the annotation process. Each
their ability to diagnose model capabilities. Some works still    video was first annotated by one annotator and then reviewed
evaluate MLLMs with traditional AQA metrics. Dibenedetto          by one expert. For the short-clip subset, annotators selected
et al. (Dibenedetto et al. 2025) and Freitas et al. (e Freitas    all visible form errors in each video. For every selected form
et al. 2026) assess models through score regression, cor-         error, annotators further wrote a detailed description for this
rectness classification, or exercise-specific error recognition   specific video. These descriptions preserve video-specific vi-
under existing dataset definitions. Other works focus on gen-     sual evidence while keeping the label space unified. For the
erated feedback or explanations. FLEX (Yin et al. 2025), Qi       long-video subset, annotators additionally marked the tempo-
et al. (Qi et al. 2025), Panchal et al. (Panchal et al. 2024),    ral intervals where each error occurred. Since the same form-
and BioCoach (Ji et al. 2026) mainly evaluate generated an-       error type may have multiple descriptions within a video
swers, explanations, or coaching feedback using generic text-     when it manifests differently over time, annotators marked
generation metrics or LLM-as-Judge scores. These evalua-          all corresponding intervals for each unique description.
tions measure whether the final output matches annotations,
but provide limited insight into why models fail.                 Question and Answer Generation
                                                                  Using the resulting video annotations, we construct QA in-
                 FitAQA Benchmark                                 stances for the three hierarchical evaluation tasks in FitAQA:
This section describes the construction pipeline of FitAQA,       perception, judgement, and temporal grounding.
summarized in Figure 2, and presents the resulting dataset           For the perception and judgement tasks, we group short
statistics. Further details are provided in the Appendix.         clips by action type and form-error type and collect the
                                                                  video-specific descriptions within each group. We provide
Unified Form Error Taxonomy                                       the deduplicated descriptions to GPT-5.4 (Singh et al. 2025)
Although bodyweight exercises differ in target muscles and        and prompt it to generate an initial perception and judge-
movement patterns, experts evaluate their execution along a       ment question pair for each action-error group. The percep-
shared set of quality dimensions. This motivates the unified      tion question asks which observable manifestation of the
form error taxonomy in FitAQA, which captures recurring           target aspect is present. All options are phrased as neutral
form errors across exercises. The taxonomy was developed          descriptions of visual manifestations and do not explicitly
in collaboration with experts in sports science. Before an-       label the execution as correct or erroneous. Option A cor-
notation, two experts formulated an initial taxonomy based        responds to the visual manifestation associated with correct
on theoretical knowledge and practical experience in body-        execution, while the remaining options correspond to differ-
weight fitness training, focusing on posture and motion errors    ent error manifestations. The paired judgement question asks
that commonly recur across bodyweight exercises. During           whether the same aspect is executed correctly, with binary
                          Video Selection                                                 Video Annotation                                                   QA Generation
                                                                                                                                           action name, error type,                        multiple-choice
                                                                                   Error Type 1 (e.g. Insufficient Range-of-Motion)        & grouped descriptions          GPT-5.4           questions
  QEVD-FIT-300k     EgoExo-Fitness       Kinetics-700          UCF101                  Description 1 (e.g. The arms are raised only
                                                                                       to shoulder height instead of overhead.)            1
                                                Filter by coarse-grained           Error Type 2
                                                action name                             Description 2
           Filter by fine-grained                                                                                                                   Perception                       Judgement
           action name                          Target-Exercise & Single-          Error Type 3      Error Type 4      Error Type 5 …          How are the … positioned?        Is the movement correct
                                                Subject Filtering                                                                              A. Correct manifestation         in terms of … ?
                                                                                 Select all error types present in the video and               B. Error manifestation 1         A. Yes
                                                                                         describe their manifestations.                        C. Error manifestation 2         B. No
                      Short Clips (< 10 seconds)
                                                                                        Each video is:                                                             questions revised by experts
                                                                                        · first annotated by a student majored in sports
                                                               … 30 target
                                                                 exercises              · then reviewed by an expert in sports science     2                                GPT-5.4-mini
                                                                                                                                                                                              perception &
                                                                                                                                               full video annotation                           judgement
                                                                                                                                               perception question                              answers

                                                                                                                                                                    answers revised by experts
                             QEVD-FIT-COACH-             QEVD-FIT-COACH-
   QEVD-FIT-COACH               Benchmark                  Competition                        0s        10s           20s          30s
                                                                             (error type 1,
                                                                             description 1)
                           Segment multi-action videos
                                                                             (error type 1,
                                                                                                                                                    action name &                question
                           into single-action                                description 2)                                                         error description            template
                                                                             (error type 2,
                           Keep videos with temporally                       description 3)                                                                   Temporal Grounding
                           varying execution quality                          unselected                                                       Find the time interval(s) where the described form error
                                                                              error types                                                      happens in the exercise video.
                      Long Videos (~ 30 seconds)                             Annotate all intervals for each unique description.               Exercise: {action name} Error description: {description}




                                                                 Figure 2: Construction pipeline of FitAQA.


Yes / No options. By holding the assessed aspect fixed, the                                             We construct one question for each unique combination of
pair separates recognition of visual evidence from judgement                                            video, form error, and description, requiring models to lo-
that combines this evidence with domain knowledge. Con-                                                 calize all intervals in which the described error occurs.
ditioning question generation on the annotated descriptions
grounds the options primarily in visual variations observed                                             Dataset Statistics
in the dataset and avoids wording tied to any single video.
                                                                                                        Figure 3 summarizes the dataset statistics. FitAQA contains
Experts then review and revise the question pairs to ensure
                                                                                                        2,219 videos, including 1,976 short clips for perception and
that each perception option maps unambiguously to its cor-
                                                                                                        judgement and 243 long videos for temporal grounding. The
responding judgement answer and to merge pairs assessing
                                                                                                        benchmark contains 288 unique perception and judgement
the same quality aspect.
                                                                                                        question pairs. Instantiating these questions with compatible
   For each revised perception question, we use GPT-5.4-                                                short clips yields 2,562 perception and 2,562 judgement QA
mini to infer an answer for every video of the corresponding                                            instances. The temporal grounding subset contains 388 QA
action type based on its form-error labels and descriptions.                                            instances, resulting in 5,512 QA instances overall. The form
The model is allowed to abstain when the annotation does                                                error distribution is naturally long-tailed, reflecting the fact
not provide sufficient evidence to select a unique option. We                                           that some errors, such as trunk instability and insufficient
then automatically derive the judgement answer from the per-                                            range of motion, occur across many exercises, while oth-
ception answer: option A maps to Yes, non-A options map to                                              ers are specific to particular movement patterns. The average
No, and abstained perception answers remain abstained. This                                             number of options per perception question ranges from 3.0 to
expert-verified mapping is used solely for label construction                                           3.8 across the six quality dimensions. Most temporal ground-
and is not provided to models during evaluation. Experts then                                           ing instances contain a single target interval, while 95 require
inspect the corresponding videos to verify the inferred an-                                             localizing multiple intervals. The interval-duration distribu-
swers, correcting the selected option or marking an instance                                            tion exhibits substantial diversity, covering both transient and
as unanswerable when necessary. After expert verification,                                              sustained form errors.
we downsample the QA instances using mixed-integer lin-
ear programming (MILP) to reduce answer-option imbalance                                                Dataset Quality Validation
while preserving coverage of videos, unique questions, and
option buckets, as detailed in the Appendix.                                                            To examine annotation consistency, we draw a stratified
   For the temporal grounding task, we construct questions                                              random sample of the final QA instances. Each expert re-
directly from the long-video annotations using the template:                                            annotates sampled perception and temporal grounding in-
                                                                                                        stances previously reviewed by the other expert. Together, the
   Find the time interval(s) where the described form                                                   two subsets cover 10.0% of the full dataset, including 257
   error happens in the exercise video.                                                                 perception instances and their 257 matched judgement in-
   Exercise: {action name}                                                                              stances, along with 39 temporal grounding instances. Exact-
   Error description: {description}                                                                     answer agreement for perception reaches 98.4%, with the
                                                                                                        Perception Question
                                                                                                            Word Cloud

                  Action Type                                     Error Type
                  Distribution                                   Distribution




           Average Number of Options             Distribution of Error Interval                 Distribution of Error Interval
            per Perception Question                 Counts in Long Videos                        Durations in Long Videos




         Figure 3: Dataset statistics. In (a) and (b), outer and inner rings denote the short-clip and long-video subsets.


mapped judgement answers inheriting the same agreement.                 treating the answer indicating a form error as the positive
For temporal grounding, the independently annotated tem-                class. For perception and judgement, we include uniform-
poral intervals achieve an mIoU of 97.3%. These cross-check             random and always-correct baselines. The former samples
results provide evidence of high annotation consistency.                uniformly from the available options. The latter always se-
                                                                        lects the correct-execution answer and is included because
                      Experiments                                       prior work has observed that MLLMs tend to overpredict cor-
                                                                        rect execution (e Freitas et al. 2026). For temporal ground-
Evaluated Models                                                        ing, we report recall at IoU thresholds of 0.3, 0.5, and 0.7,
We evaluate a broad range of MLLMs. For open-source                     together with mean IoU (mIoU), adapting standard temporal
models, we include VideoLLaMA3 (Zhang et al. 2025a),                    grounding metrics (Wang et al. 2024; Zhang et al. 2025b) to
Qwen3-VL (Bai et al. 2025), Qwen3.5 (Team 2026b), In-                   the multi-interval setting as detailed in the Appendix. The
ternVL3.5 (Wang et al. 2025), and Gemma-4 (Farabet                      whole-video baseline predicts the entire video as the target
and Lacombe 2026). For the Qwen3.5 series, we evalu-                    interval. All main results are averaged across three runs.
ate both non-thinking and thinking modes, while for the
other open-source families, we use their instruct models. For           Main Results
closed-source systems, we evaluate Gemini and GPT-series                Table 1 reports results across three tasks. Overall, the per-
models, including Gemini-3.1-pro-preview (Team 2026a),                  formance of current MLLMs on FitAQA remains limited.
GPT-5.4, and GPT-5.5. For temporal grounding, we further                Closed-source models generally outperform the evaluated
evaluate specialized temporal grounding models, including               open-source models, which achieve only modest gains over
Grounded-VideoLLM (Wang et al. 2024), VideoMind (Liu                    simple baselines and fall below them on some metrics. Per-
et al. 2025) and TimeLens (Zhang et al. 2025b).                         ception is particularly challenging. Gemini-3.1-pro-preview
   Open-source models are evaluated on two NVIDIA A800                  achieves the highest Q-MAcc of 54.3%, while the best open-
GPUs. We use each model’s official video preprocessing                  source result is 46.3% from Gemma-4-31B, only 3.1 points
pipeline and default decoding settings, running inference               above the always-correct baseline. These results indicate dif-
with vLLM (Kwon et al. 2023) when compatible and with the               ficulty in identifying the quality-relevant posture and mo-
corresponding official Transformers implementation (Wolf                tion evidence in the videos. For judgement, Gemini-3.1-pro-
et al. 2020) otherwise. Closed-source models are evaluated              preview achieves the highest F1 of 72.1%. Among all other
through their official APIs, with the requested frame rate set          MLLMs, recall is at most 48.3% and lower than precision.
to 2 fps. UCF101 samples are instead evaluated at their native          This pattern aligns with prior observations that MLLMs tend
frame rate of 1 fps for all models.                                     to overpredict correct execution and miss form errors (e Fre-
                                                                        itas et al. 2026). All evaluated open-source models fall be-
Evaluation Protocol                                                     low the uniform-random baseline in F1, and thinking mode
For perception, we report accuracy and question-macro ac-               provides no consistent improvement across tasks. Temporal
curacy (Q-MAcc), the mean accuracy across unique ques-                  grounding performance declines sharply as the IoU thresh-
tions. For judgement, we report recall, precision, and F1,              old becomes stricter. GPT-5.5 performs best with 27.0%
                                                    Perception                         Judgement                           Temporal Grounding
 Model                               Think
                                                Accuracy Q-MAcc               Recall     Precision       F1       R@0.3      R@0.5 R@0.7 mIoU
 Simple Baselines
 Uniform Random                            –      33.6             35.7        50.0        58.9         54.1         –            –            –         –
 Always Correct                            –      41.1             43.2        0.0         0.0          0.0          –            –            –         –
 Whole Video                               –       –                –           –           –            –          25.5         4.9          0.0       23.2
 Temporal Grounding Models
 Grounded-VideoLLM-Phi3.5                  –           –            –            –          –            –          11.9          4.4         0.5       13.1
 VideoMind                                 –           –            –            –          –            –          33.0         14.9         4.9       22.8
 TimeLens                                  –           –            –            –          –            –          28.6         16.2         7.5       22.0
 Open-source Models
 VideoLLaMA3-7B                            ✗      38.4             40.8        18.9        59.6         28.7        27.3         12.1         4.9       18.4
 InternVL3.5-8B                            ✗      40.1             43.7        19.5        64.2         29.9        19.8          3.6         0.5       17.3
 InternVL3.5-30B-A3B                       ✗      41.7             44.6        10.3        65.1         17.7        15.2          5.2         1.3       12.1
 Gemma-4-31B                               ✗      43.4             46.3        17.6        65.8         27.8        35.6         16.5         5.4       24.9
 Qwen3-VL-8B                               ✗      41.3             44.2        16.9        64.9         26.8        12.4          3.4         0.3       10.1
 Qwen3-VL-30B-A3B                          ✗      41.4             44.3        12.1        64.8         20.3        32.7         15.7         7.5       24.3
 Qwen3.5-9B                                ✗      41.3             44.6        35.8        63.0         45.7        36.1         19.1         7.0       25.7
 Qwen3.5-9B                                ✓      41.1             43.9        28.9        64.5         39.9        42.3         22.7        10.3       30.4
 Qwen3.5-27B                               ✗      42.5             45.2        37.4        63.4         47.1        51.3         35.1        19.3       37.6
 Qwen3.5-27B                               ✓      42.6             45.7        31.3        66.7         42.6        52.3         30.2        17.0       36.6
 Qwen3.5-35B-A3B                           ✗      42.4             45.6        22.5        64.5         33.4        43.3         26.8        13.7       30.5
 Qwen3.5-35B-A3B                           ✓      42.5             45.9        27.7        65.7         39.0        45.9         25.8        12.9       31.7
 Closed-source Models
 Gemini-3.1-pro-preview                    ✓      50.7             54.3        80.6        65.2         72.1        62.4         43.8        25.8       44.0
 GPT-5.4                                   ✓      47.6             51.3        38.8        72.3         50.5        51.3         28.5        18.6       36.9
 GPT-5.5                                   ✓      51.2             54.1        48.3        71.9         57.8        67.3         42.4        27.0       47.5

    Table 1: Overall results on the three tasks of FitAQA. R@x denotes Recall@x. All values are reported as percentages.

     (a) Perception (Q-MAcc)                      (b) Judgement (F1)                   (c) Temporal Grounding (mIoU)
                 Alignment                                  Alignment                                 Alignment
                          70%                                       80%                                         60%
                         60%                                       60%                                         40%
 Completeness           50% Symmetry Completeness                 40% Symmetry Completeness                        Symmetry            InternVL3.5-30B-A3B
                       40%                                       20%                                          20%                      Gemma-4-31B
                                                                                                                                       Qwen3.5-27B
                      30%                                                                                                              Gemini-3.1-pro-preview
                                                                                                                                       GPT-5.5
    Tempo                      Stability       Tempo                      Stability      Tempo                       Stability

                Coordination                               Coordination                              Coordination
                      Figure 4: Model performance across six quality dimensions on the three tasks of FitAQA.


Recall@0.7 and 47.5% mIoU, while Qwen3.5-27B is the                               on symmetry despite trailing the two closed-source mod-
strongest open-source model with 19.3% Recall@0.7 and                             els overall. Although individual models excel on particular
37.6% mIoU. None of the specialized temporal grounding                            dimensions, none consistently performs well across all six
models surpasses the whole-video baseline in mIoU. These                          dimensions in all three tasks, suggesting that comprehensive
results suggest that current MLLMs struggle to recognize                          fitness AQA remains a challenge for current models.
quality-relevant evidence, detect form errors, and localize
them precisely.                                                                   Controlled Perception-Oracle Evaluation
   Figure 4 shows how each model performs across the six                          We use paired perception and judgement questions to iso-
quality dimensions. In perception, GPT-5.5 and Gemini-3.1-                        late how perception evidence affects judgement. The base-
pro-preview achieve similar Q-MAcc but exhibit different                          line asks the judgement question directly from the video.
dimension profiles, most notably in the stronger tempo per-                       Question-only adds the paired perception question without
formance of GPT-5.5. The judgement advantage of Gemini-                           its answer, while model-perception also supplies the model’s
3.1-pro-preview extends across all six dimensions. In tem-                        answer. Comparing these settings separates any prompting
poral grounding, Qwen3.5-27B achieves the highest mIoU                            effect of the perception question from the contribution of
                                                                                                                                        100




                                                                                                                       Judgement Acc.
 Setting                         Gemma-4-31B                  Qwen3.5-27B                      GPT-5.5                                   90         Gemma-4-31B
                                                                                                                                         80         Qwen3.5-27B
 Baseline                      17.6 / 65.8 / 27.8           37.4 / 63.4 / 47.1           48.3 / 71.9 / 57.8                              70
                                                                                                                                                    GPT-5.5
                                                                                                                                         60
 Question-only                 17.9 / 67.8 / 28.4           21.7 / 64.9 / 32.5           48.0 / 72.1 / 57.6                              50
                                                                                                                                         40
 Model-perception              11.8 / 72.4 / 20.3           16.2 / 71.8 / 26.4           45.7 / 73.0 / 56.2                              30
 GT-perception                 63.2 / 96.3 / 76.3           65.6 / 97.0 / 78.2           90.3 / 99.0 / 94.4                              20
                                                                                                                                              0         25         50        75   100
 GT-perception, no video       68.9 / 99.1 / 81.3           66.8 / 98.9 / 79.8           92.6 / 99.2 / 95.8
                                                                                                                                                         Perception Oracle Acc.

Table 2: Judgement performance under different perception oracle settings.                                             Figure 5: Judgement accuracy as a function
Each cell reports error recall / precision / F1 as percentages.                                                        of perception oracle accuracy.

 Action name: High Knees    Error description: Thighs not raised high enough to be parallel to the ground.




GT
GPT 5.5

 Action name: Butt Kicks    Error description: Insufficient back kick amplitude, no back kicks to the calf above the knee height and close to the hip.




GT
GPT 5.5



          Figure 6: Temporal grounding failure cases. Green bars denote ground truths and red denote predictions of GPT-5.5.


its answer. GT-perception instead provides the ground-truth                                   tain the form error. In the butt-kicks example, the insufficient
answer, while GT-perception, no-video further removes the                                     back-kick amplitude makes the erroneous repetitions deviate
video. The judgement question remains unchanged across                                        from the standard appearance of the exercise, so the model
settings. Importantly, although judgement answers are de-                                     appears to treat them as not performing the target action and
rived from perception answers during dataset construction,                                    instead localizes later, cleaner repetitions. These cases sug-
the perception questions and options describe only neutral                                    gest that the model relies heavily on coarse action semantics
posture and motion evidence. Therefore, supplying the per-                                    and struggles to identify quality-related deviations within the
ception question and its answer only provides perception ev-                                  same exercise sequence.
idence, leaving the model to reason with domain knowledge.
As shown in Table 2, question-only and model-perception                                                                                           Conclusion
bring little improvement over the baseline, whereas GT-
                                                                                              We present FitAQA, a systematic benchmark for evaluat-
perception substantially improves error detection. Notably,
                                                                                              ing MLLMs in fitness action quality assessment. FitAQA
GPT-5.5 reaches 94.4% F1 with GT-perception, much higher
                                                                                              contains 2,219 videos and 5,512 QA instances spanning 30
than Gemma-4-31B and Qwen3.5-27B. These results indi-
                                                                                              bodyweight exercises. It defines a unified taxonomy cover-
cate that perception is a key bottleneck, especially for models
                                                                                              ing 38 form errors across six quality dimensions and in-
with strong knowledge and reasoning capabilities. Figure 5
                                                                                              cludes three hierarchical evaluation tasks: perception, judge-
further varies the correctness of the perception oracle from
                                                                                              ment, and temporal grounding. Experiments show that cur-
0% to 100%, using incorrect answers at 0%, ground-truth
                                                                                              rent MLLMs still struggle to assess exercise quality com-
answers at 100%, and mixtures in between. Judgement accu-
                                                                                              prehensively, particularly in visual perception and temporal
racy increases monotonically for all three models, showing
                                                                                              localization. Performance on judgement improves substan-
a positive dependence of judgement performance on percep-
                                                                                              tially when provided with perception evidence, identifying
tion quality under controlled perception corruption.
                                                                                              visual perception as a key bottleneck. These findings suggest
                                                                                              that current MLLMs have yet to translate their strong se-
Temporal Grounding Failure Cases                                                              mantic video understanding capabilities into reliable quality-
                                                                                              sensitive action assessment. We believe that FitAQA provides
Figure 6 presents two representative temporal grounding fail-
                                                                                              a testbed for developing more reliable fitness AQA models.
ure cases. In the high-knees example, GPT-5.5 predicts al-
most the whole exercise segment, while the ground-truth
interval only covers the early repetitions where the thighs                                                                             Acknowledgements
are not raised high enough. This indicates that the model                                     This research was backed by Huawei’s AI Hundred Schools
finds the action, but fails to pinpoint which repetitions con-                                Program, and the experimental and computational work in
this research leveraged AI compute resources alongside the         Multi-modal LLMs in Video Analysis. In Proceedings of
Huawei Cloud AI Compute Service. This work was also                the IEEE/CVF conference on computer vision and pattern
supported by Capital’s Funds for Health Improvement and            recognition, 24108–24118.
Research (CFH) (2026-2-2191) and Beijing Natural Science           Hülsmann, F.; Göpfert, J. P.; Hammer, B.; Kopp, S.; and
Foundation (L242049).                                              Botsch, M. 2018. Classification of motor errors to provide
                                                                   real-time feedback for sports coaching in virtual reality—A
                        References                                 case study in squats and Tai Chi pushes. Computers & Graph-
Bai, S.; Cai, Y.; Chen, R.; Chen, K.; Chen, X.; Cheng, Z.;         ics, 76: 47–59.
Deng, L.; Ding, W.; Gao, C.; Ge, C.; et al. 2025. Qwen3-VL         Hurst, A.; Lerer, A.; Goucher, A. P.; Perelman, A.; Ramesh,
Technical Report. arXiv preprint arXiv:2511.21631.                 A.; Clark, A.; Ostrow, A.; Welihinda, A.; Hayes, A.; Rad-
Bonilla, D. A.; Cardozo, L. A.; Vélez-Gutiérrez, J. M.;            ford, A.; et al. 2024. GPT-4o System Card. arXiv preprint
Arévalo-Rodríguez, A.; Vargas-Molina, S.; Stout, J. R.; Krei-      arXiv:2410.21276.
der, R. B.; and Petro, J. L. 2022. Exercise selection and          Jaiswal, A.; Luthra, A. S.; Jangir, P.; Garg, B.; and Sri-
common injuries in fitness centers: a systematic integrative       vastava, N. 2025. Real-Time Feedback and Benchmark
review and practical recommendations. International jour-          Dataset for Isometric Pose Evaluation. arXiv preprint
nal of environmental research and public health, 19(19):           arXiv:2506.11774.
12710.                                                             Ji, Y.; Shen, Y.; Zhu, S.; Kong, Y.; and Liu, F. 2026. From 3D
Cai, Y.; Zhang, J.; Gan, Z.; He, Q.; Hu, X.; Zhu, J.; Wang,        Pose to Prose: Biomechanics-Grounded Vision–Language
Y.; Wang, C.; Xue, Z.; Fu, C.; et al. 2025. HumanVideo-            Coaching. arXiv preprint arXiv:2603.26938.
MME: Benchmarking MLLMs for Human-Centric Video                    Kwon, W.; Li, Z.; Zhuang, S.; Sheng, Y.; Zheng, L.; Yu, C. H.;
Understanding. arXiv preprint arXiv:2507.04909.                    Gonzalez, J. E.; Zhang, H.; and Stoica, I. 2023. Efficient
Carreira, J.; Noland, E.; Hillier, C.; and Zisserman, A. 2019.     Memory Management for Large Language Model Serving
A short note on the kinetics-700 human action dataset. arXiv       with PagedAttention. In Proceedings of the ACM SIGOPS
preprint arXiv:1907.06987.                                         29th Symposium on Operating Systems Principles.
Carreira, J.; and Zisserman, A. 2017. Quo vadis, action            Li, K.; Wang, Y.; He, Y.; Li, Y.; Wang, Y.; Liu, Y.; Wang, Z.;
recognition? a new model and the kinetics dataset. In pro-         Xu, J.; Chen, G.; Luo, P.; et al. 2024a. MVBench: A Com-
ceedings of the IEEE Conference on Computer Vision and             prehensive Multi-modal Video Understanding Benchmark.
Pattern Recognition, 6299–6308.                                    In Proceedings of the IEEE/CVF Conference on Computer
Contributors, L.-O. 2026. LLaVA-OneVision-2. In arXiv.             Vision and Pattern Recognition, 22195–22206.
Dibenedetto, G.; Musacchio, E.; Polignano, M.; and Lops,           Li, Y.-M.; Huang, W.-J.; Wang, A.-L.; Zeng, L.-A.; Meng,
P. 2025. Fine-Tuning Large Multimodal Models for Fitness           J.-K.; and Zheng, W.-S. 2024b. EgoExo-Fitness: Towards
Action Quality Assessment. In Adjunct Proceedings of the           Egocentric and Exocentric Full-Body Action Understand-
33rd ACM Conference on User Modeling, Adaptation and               ing. In European conference on computer vision, 363–382.
Personalization, 39–44.                                            Springer.
Dong, L.; Wang, W.; Qiao, Y.; and Sun, X. 2024. Luci-              Liao, Y.; Vakanski, A.; and Xian, M. 2020. A deep learn-
dAction: A Hierarchical and Multi-Model Dataset for Com-           ing framework for assessing physical rehabilitation exercises.
prehensive Action Quality Assessment. Advances in neural           IEEE Transactions on Neural Systems and Rehabilitation En-
information processing systems, 37: 96468–96482.                   gineering, 28(2): 468–477.
Dutta, A.; and Zisserman, A. 2019. The VIA Annotation              Liu, H.; Li, C.; Wu, Q.; and Lee, Y. J. 2023. Visual instruction
Software for Images, Audio and Video. In Proceedings of            tuning. Advances in neural information processing systems,
the 27th ACM International Conference on Multimedia, MM            36: 34892–34916.
’19. New York, NY, USA: ACM.                                       Liu, Y.; Qinghong Lin, K.; Chen, C. W.; and Shou, M. Z.
e Freitas, M. M.; Henriques, R.; Rei, R.; and Martins, P. H.       2025. VideoMind: A Chain-of-LoRA Agent for Long Video
2026. Can Vision Language Models Judge Action Quality?             Reasoning. arXiv e-prints, arXiv–2503.
An Empirical Evaluation. arXiv:2604.08294.                         Maaz, M.; Rasheed, H.; Khan, S.; and Khan, F. 2024. Video-
Farabet, C.; and Lacombe, O. 2026. Gemma 4: Byte for               ChatGPT: Towards Detailed Video Understanding via Large
Byte, the Most Capable Open Models. Google DeepMind,               Vision and Language Models. In Proceedings of the 62nd
Technical Report.                                                  Annual Meeting of the Association for Computational Lin-
Fieraru, M.; Zanfir, M.; Pirlea, S. C.; Olaru, V.; and Sminchis-   guistics (Volume 1: Long Papers), 12585–12602.
escu, C. 2021. AIFit: Automatic 3D Human-Interpretable             Marusic, A.; Tapus, A.; et al. 2025. Skeleton-based trans-
Feedback Models for Fitness Training. In Proceedings of            former for classification of errors and better feedback in low
the IEEE/CVF conference on computer vision and pattern             back pain physical rehabilitation exercises. In 2025 Inter-
recognition, 9919–9928.                                            national Conference On Rehabilitation Robotics (ICORR),
Fu, C.; Dai, Y.; Luo, Y.; Li, L.; Ren, S.; Zhang, R.; Wang,        1274–1280. IEEE.
Z.; Zhou, C.; Shen, Y.; Zhang, M.; et al. 2025. Video-MME:         Panchal, S.; Bhattacharyya, A.; Berger, G.; Mercier, A.;
The First-Ever Comprehensive Evaluation Benchmark of               Böhm, C.; Dietrichkeit, F.; Pourreza, R.; Li, X.; Madan,
P.; Lee, M.; et al. 2024. What to say and when to say             Wilk, M.; Zajac, A.; and Tufano, J. J. 2021. The influence
it: Live fitness coaching as a testbed for situated interac-      of movement tempo during resistance training on muscu-
tion. Advances in Neural Information Processing Systems,          lar strength and hypertrophy responses: a review. Sports
37: 75853–75882.                                                  medicine, 51(8): 1629–1650.
Parmar, P.; Gharat, A.; and Rhodin, H. 2022. Do-                  Wolf, T.; Debut, L.; Sanh, V.; Chaumond, J.; Delangue, C.;
main knowledge-informed self-supervised representations           Moi, A.; Cistac, P.; Rault, T.; Louf, R.; Funtowicz, M.; et al.
for workout form assessment. In European conference on            2020. Transformers: State-of-the-art natural language pro-
computer vision, 105–123. Springer.                               cessing. In Proceedings of the 2020 conference on empirical
Parmar, P.; and Morris, B. 2019a. Action quality assessment       methods in natural language processing: system demonstra-
across multiple actions. In 2019 IEEE winter conference on        tions, 38–45.
applications of computer vision (WACV), 1468–1476. IEEE.          Xing, Q.; Xing, X.; Guo, P.; Tang, Z.; and Shen, Y. 2025.
Parmar, P.; and Morris, B. T. 2019b. What and how well you        LLM-FMS: A fine-grained dataset for functional movement
performed? a multitask learning approach to action quality        screen action quality assessment. PloS one, 20(3): e0313707.
assessment. In Proceedings of the IEEE/CVF conference on          Xu, C.; Fu, Y.; Zhang, B.; Chen, Z.; Jiang, Y.-G.; and Xue, X.
computer vision and pattern recognition, 304–313.                 2019. Learning to score figure skating sport videos. IEEE
                                                                  transactions on circuits and systems for video technology,
Parmar, P.; and Tran Morris, B. 2017. Learning to score
                                                                  30(12): 4578–4590.
olympic events. In Proceedings of the IEEE conference on
computer vision and pattern recognition workshops, 20–28.         Yin, H.; Gu, L.; Parmar, P.; Xu, L.; Guo, T.; Liu, X.; Fu,
                                                                  W.; Zhang, Y.; and Zheng, T. 2025. FLEX: A Large-scale
Qi, M.; Wu, Y.; Zhang, X.; and Ma, H. 2025. Explainable           Multimodal, Multiview Dataset for Learning Structured Rep-
Action Form Assessment by Exploiting Multimodal Chain-            resentations for Fitness Action Quality Assessment. arXiv
of-Thoughts Reasoning. arXiv preprint arXiv:2512.15153.           preprint arXiv:2506.03198.
Salehi, M.; Park, J. S.; Yadav, T.; Kusupati, A.; Krishna, R.;    Youssef, F.; Zaki, A. B.; and Gomaa, W. 2022. Analysis of
Choi, Y.; Hajishirzi, H.; and Farhadi, A. 2024. ActionAt-         the Squat Exercise from Visual Data. In ICINCO, 79–88.
las: A VideoQA Benchmark for Domain-Specialized Action
Recognition. Advances in Neural Information Processing            Yu, X.; Rao, Y.; Zhao, W.; Lu, J.; and Zhou, J. 2021. Group-
Systems, 37: 137372–137402.                                       aware contrastive regression for action quality assessment.
                                                                  In Proceedings of the IEEE/CVF international conference
Shao, D.; Zhao, Y.; Dai, B.; and Lin, D. 2020. FineGYM:           on computer vision, 7919–7928.
A Hierarchical Video Dataset for Fine-Grained Action Un-
                                                                  Zhang, B.; Li, K.; Cheng, Z.; Hu, Z.; Yuan, Y.; Chen, G.;
derstanding. In Proceedings of the IEEE/CVF conference on
                                                                  Leng, S.; Jiang, Y.; Zhang, H.; Li, X.; et al. 2025a. VideoL-
computer vision and pattern recognition, 2616–2625.
                                                                  LaMA 3: Frontier Multimodal Foundation Models for Image
Singh, A.; Fry, A.; Perelman, A.; Tart, A.; Ganesh, A.; El-       and Video Understanding. arXiv preprint arXiv:2501.13106.
Kishky, A.; McLaughlin, A.; Low, A.; Ostrow, A.; Anan-            Zhang, J.; Wang, T.; Ge, Y.; Ge, Y.; Li, X.; Shan, Y.;
thram, A.; et al. 2025. OpenAI GPT-5 System Card. arXiv           and Wang, L. 2025b. TimeLens: Rethinking Video Tem-
preprint arXiv:2601.03267.                                        poral Grounding with Multimodal LLMs. arXiv preprint
Soomro, K.; Zamir, A. R.; and Shah, M. 2012. UCF101: A            arXiv:2512.14698.
Dataset of 101 Human Actions Classes from Videos in the           Zhang, S.; Dai, W.; Wang, S.; Shen, X.; Lu, J.; Zhou, J.;
Wild. arXiv preprint arXiv:1212.0402.                             and Tang, Y. 2023. LOGO: A Long-Form Video Dataset
Tang, Y.; Ni, Z.; Zhou, J.; Zhang, D.; Lu, J.; Wu, Y.; and        for Group Action Quality Assessment. In Proceedings of
Zhou, J. 2020. Uncertainty-aware score distribution learn-        the IEEE/CVF conference on computer vision and pattern
ing for action quality assessment. In Proceedings of the          recognition, 2405–2414.
IEEE/CVF conference on computer vision and pattern recog-         Zhang, Y.; Li, S.; Gao, Y.; and Jiang, Y. 2025c. FineSki-
nition, 9839–9848.                                                ing: A Fine-Grained Benchmark for Skiing Action Quality
Team, G. 2026a. Gemini 3.1 Pro: A Smarter Model for Your          Assessment. arXiv preprint arXiv:2511.10250.
Most Complex Tasks. Google, Technical Report.                     Zhang, Y.; Xu, B.; Lin, Z.; Li, J.; and Ming, A. 2026. Exercise
Team, Q. 2026b. Qwen3.5: Towards Native Multimodal                quality assessment in monocular video streaming. Engineer-
Agents. Alibaba Cloud, Technical Report.                          ing Applications of Artificial Intelligence, 177: 114905.
Wang, H.; Xu, Z.; Cheng, Y.; Diao, S.; Zhou, Y.; Cao,             Zhao, Z.; Kiciroglu, S.; Vinzant, H.; Cheng, Y.; Katircioglu,
Y.; Wang, Q.; Ge, W.; and Huang, L. 2024. Grounded-               I.; Salzmann, M.; and Fua, P. 2022. 3D Pose Based Feed-
VideoLLM: Sharpening Fine-Grained Temporal Ground-                back for Physical Exercises. In Proceedings of the Asian
ing in Video Large Language Models. arXiv preprint                Conference on Computer Vision, 1316–1332.
arXiv:2410.03290.                                                 Zheng, K.; Wu, J.; Zhang, J.; and Guo, C. 2023. A skeleton-
Wang, W.; Gao, Z.; Gu, L.; Pu, H.; Cui, L.; Wei, X.; Liu, Z.;     based rehabilitation exercise assessment system with rotation
Jing, L.; Ye, S.; Shao, J.; et al. 2025. InternVL3.5: Advancing   invariance. IEEE Transactions on Neural Systems and Reha-
Open-Source Multimodal Models in Versatility, Reasoning,          bilitation Engineering, 31: 2612–2621.
and Efficiency. arXiv preprint arXiv:2508.18265.
                                                           Appendix
              Dataset Construction Details                          Prompt 1: Video Selection Prompt
Action List                                                         You are given a video and a target fitness action
Table 3 lists the 30 target bodyweight exercises covered by              list. Please determine whether the video
FitAQA. These actions are selected to cover common home-                should be kept.
based fitness scenarios and span five broad attributes: full-
body cardio, upper-body strength, lower-body strength, core         Keep the video only if all of the following
strength, and flexibility. Since some compound exercises in-            conditions are satisfied:
                                                                    1. The video contains one visible person.
volve multiple body regions or training goals, an action may        2. The person is performing one action from the
be assigned to more than one attribute.                                 target action list.

         No.    Attributes    Action Type                           Return your answer in the following JSON format:
                                                                    {
         1                    Jumping Jack                            "keep": true or false,
         2                    Quick Feet                              "matched_action": "one action from the target
         3                    High Knees                                action list, or null"
         4                    Butt Kicks                            }
         5                    Tuck Jump
         6                    Jumping Lunge                         <VIDEO>
         7                    Mountain Climbers                     Target action list: <TARGET_ACTION_LIST>
         8                    Burpee
         9                    Standing YTW
         10                   Knee Push-up
         11                   Push-up
         12                   Up-Down Plank                        push ups. Since the class labels in Kinetics-700 and UCF101
         13                   Side-Lying Leg Raise                 are coarse-grained and may include videos with multiple
         14                   Squat                                people or irrelevant exercise variants, we further prompt
         15                   Forward Lunge                        Qwen3-VL-8B-Instruct to retain only candidate videos that
         16                   Side Lunge                           contain one of the target exercises performed by a single
         17                   Vertical Jump                        visible subject, as shown in Prompt 1. We retain generic-
         18                   Glute Bridge                         dataset videos only when the model returns keep=true
         19                   Single-Leg Glute Bridge
                                                                   and the matched action belongs to the target action list. We
         20                   Dead Bug
         21                   Bird Dog                             then combine these retained generic-dataset clips with the
         22                   Reverse Crunch                       selected clips from QEVD-FIT-300k and EgoExo-Fitness.
         23                   Alternating Leg V-Up                 This yields 2,168 short clips for human annotation.
         24                   Plank
         25                   Side Plank                           Long-Video Selection
         26                   Cat-Cow Stretch
         27                   Downward-Facing Dog
                                                                   For the long-video subset, we construct candidate videos
         28                   Arm Circles                          from the longer-video subsets of QEVD. Since the original
         29                   Posterior Deltoid Stretch            workout videos contain multiple exercises, we first use the
         30                   Overhead Triceps Stretch             start and end timestamps provided by the source dataset to
                                                                   segment them into single-exercise videos, resulting in 1,519
Table 3: Action list. Colored squares denote attributes:           segments. We then map the exercise names of these segments
  Full-Body Cardio;     Upper-Body Strength;     Lower-            to our 30 target actions and retain segments whose action type
Body Strength; Core Strength; Flexibility.                         falls within the target action list, yielding 856 long-video
                                                                   segments for human annotation.

Short-Clip Selection                                               Unified Form Error Taxonomy
For fitness AQA datasets, we select videos from QEVD-              Table 4 provides the full unified form error taxonomy used for
FIT-300k and EgoExo-Fitness whose exercise names can               annotation. The taxonomy contains 38 form errors organized
be mapped to one of the 30 target actions. For generic             into six quality dimensions: alignment, symmetry, stability,
action-recognition datasets, we first select fitness-related ac-   coordination, tempo, and completeness. Each form error is
tion classes to form a candidate video pool. From Kinetics-        accompanied by an example manifestation to illustrate how
700, we select videos annotated as jumping jacks, squat,           the same abstract error type can appear in concrete exercises.
doing aerobics, exercising arm, exercising with an exercise        The table also includes two auxiliary video-quality tags, in-
ball, high kick, lunge, and yoga. From UCF101, we select           complete subject visibility and poor lighting condition, which
videos from bodyweight squats, jumping jack, lunges, and           are used for further video filtering.
Dimension            No.   Form Error                                   Example Manifestation
                     1     Excessive Ankle Eversion                     Medial arch collapse during vertical jump landing.
                     2     Insufficient Ankle Dorsiflexion              Heels lifted off the floor in squat or downward-facing dog.
                     3     Insufficient Knee Flexion                    Knees stay too straight in quick feet.
                     4     Excessive Knee Flexion                       Working leg bent in side-lying leg raise.
                     5     Excessive Hip Internal Rotation              Knees collapse inward during weight-bearing lower-body movements.
                     6     Excessive Hip External Rotation              Knees turned too far outward in squat or glute bridge.
                     7     Excessive Hip Abduction                      Knee flares too far outward during leg drive in mountain climbers.
                     8     Excessive Hip Adduction                      Knee crosses too far inward during leg drive in mountain climbers.
                     9     Insufficient Hip Flexion                     Torso too upright from limited hip hinge in quick feet.
                     10    Excessive Hip Flexion                        Torso leans too far forward in forward lunge, side lunge, or jumping
                                                                        lunge.
                     11    Insufficient Shoulder External Rotation      Elbows rotate inward during arm circles or standing YTW.
I. Alignment*        12    Insufficient Shoulder Internal Rotation      Elbow points forward instead of outward in overhead triceps stretch.
                     13    Insufficient Shoulder Flexion                Shoulder angle remains too closed in downward-facing dog support.
                     14    Excessive Shoulder Abduction                 Elbows flared too wide from the torso in push-up.
                     15    Excessive Scapular Elevation                 Shoulders shrugged toward the ears in plank or downward-facing dog.
                     16    Insufficient Scapular Protraction            Shoulder blades not spread enough in plank or push-up.
                     17    Excessive Elbow Flexion                      Elbows too bent in posterior deltoid stretch or downward dog support.
                     18    Excessive Lumbar Flexion                     Low back rounds in squat or push-up.
                     19    Excessive Lumbar Extension                   Low back sags in push-up, bird dog extension, or reverse crunch
                                                                        lowering.
                     20    Excessive Thoracic Flexion                   Rounded upper back in plank, push-up, or downward-facing dog.
                     21    Excessive Cervical Flexion                   Head lifted with chin tucked in dead bug or reverse crunch.
                     22    Excessive Cervical Extension                 Gaze lifted toward the ceiling instead of forward in squat.
                     23    Forward Head Posture                         Head reaches forward toward the floor in push-up.
                     24    Incorrect Movement Trajectory                Arms drift forward out of the side plane during standing YTW
                                                                        transitions.
                     25    Incorrect Support Placement                  Improper hand spacing in push-up or stance width in squat.
                     26    Load Distribution Asymmetry                  Uneven shoulder height during downward-facing dog support.
II. Symmetry
                     27    Range-of-Motion Asymmetry                    Uneven leg height in high knees, or asymmetric limb lowering in dead
                                                                        bug.
                     28    Trunk Instability                            Trunk sways side to side with alternating legs in mountain climbers.
III. Stability
                     29    Support Instability                          Unstable landing support in jumping lunge, or shaky leg in glute
                                                                        bridge.
IV. Coordination     30    Movement Incoordination                      Unsynchronized arm-leg motion in jumping jack, or same-side limbs
                                                                        used in dead bug.
                     31    Loss of Eccentric Tempo Control              Letting the leg and torso drop during alternating leg V-up descent.
V. Tempo             32    Momentum-Driven Execution                    Swinging the legs to complete reverse crunch.
                     33    Low Movement Cadence                         Slow leg lift or long pause between steps in high knees.
                 34        Insufficient Range of Motion                 Limited arm raise, arm return, or leg spread in jumping jack.
                 35        Missing Movement Phase                       Missing push-up or jump phase in burpee.
VI. Completeness 36        Insufficient Movement Duration               No hold after entering downward-facing dog.
                 37        Extraneous Movement                          Extra heel lift during glute bridge ascent, or head lift during descent.
                 38        Exercise Mismatch                            Performing substantially different from the requested exercise.
Auxiliary Tags†       -    Incomplete Subject Visibility                Key body parts out of frame or occluded by scene objects.
                      -    Poor Lighting Condition                      Body posture hard to assess due to dim or uneven lighting.
*
  Alignment errors capture postural deviations outside the primary movement range; insufficient amplitude of the main action is labeled as
Insufficient Range of Motion rather than as a joint-specific alignment error (e.g., limited arm raise in jumping jack is not labeled as insufficient
shoulder flexion).
†
  These auxiliary video-quality tags are used to identify videos whose visual conditions make reliable form assessment difficult.

      Table 4: Unified form error taxonomy and auxiliary video-quality tags with example exercise-specific manifestations.
   The unified form error taxonomy was drafted by two ex-                                                             Avg
                                                                     Source                             #Videos
perts based on their theoretical knowledge and practical expe-                                                      Duration
rience in bodyweight fitness training, focusing on posture and       Short-clip subset
motion errors that commonly recur across bodyweight exer-            QEVD-FIT-300k                        1,551        5.7
cises. During annotation, the taxonomy was further refined           EgoExo-Fitness                        183         9.3
in an iterative manner: annotators reported ambiguous or un-         Kinetics-700                          186         7.5
covered cases, and the experts updated the taxonomy when a           UCF101                                 56          –
recurring error could not be cleanly assigned to an existing         Short-clip subtotal                  1,976        6.2
type. For instance, missing movement phase was added after           Long-video subset
annotators observed executions of compound actions such as           QEVD-FIT-COACH                         83        33.2
burpees where a required phase was skipped entirely. After           QEVD-FIT-COACH-Benchmark               44        33.2
annotation, we removed error types that may be plausible for         QEVD-FIT-COACH-Competition            116        26.5
other bodyweight exercises but have no corresponding sam-            Long-video subtotal                   243        30.0
ples in our dataset, such as knee hyperextension, to ensure          Overall total                        2,219         –
that the final taxonomy remains grounded in FitAQA.
                                                                  Table 5: Video composition of FitAQA. Average video du-
Annotation Protocol                                               ration is in seconds. UCF101 consists of image sequences.
Annotators The annotation involved two groups of anno-
tators with distinct roles. The expert annotators were sports-
science experts who collaborated with us on the benchmark         evidence, as if explaining the video to someone who cannot
construction. They drafted and updated the unified form error     see it. For long videos, annotators performed the same label
taxonomy, conducted pre-annotation training, reviewed the         and description annotation, and additionally marked the tem-
completed annotations, and revised the generated perception       poral interval(s) where each described error occurred. When
and judgement question pairs. The three student annotators        the same form-error type appeared with different manifesta-
were recruited from sports colleges based on their domain         tions over time, annotators wrote separate descriptions and
background and familiarity with common bodyweight exer-           marked the corresponding intervals for each unique descrip-
cises. They performed the initial video annotation, including     tion. Annotators also indicated whether the execution quality
selecting visible form-error labels, writing textual descrip-     varied over time, which was later used to identify videos suit-
tions, marking auxiliary video-quality tags, and annotating       able for temporal-grounding evaluation.
temporal intervals for long videos.
                                                                  Annotation Tools For short clips, annotators used our
Training Before annotation, two experts introduced the            custom-built web annotation system, as shown in Figure 7.
correct execution standards and common form errors for the        For long videos, annotators used the video annotation inter-
30 target exercises. Annotators were trained with the unified     face of VGG Image Annotator (Dutta and Zisserman 2019),
form error taxonomy and example videos before annotating          which supports temporal segment annotation in videos.
the benchmark data.
                                                                  Video Filtering For short clips, we filtered out videos
Annotation Instructions Annotators were instructed to             whose only labels were exercise mismatch, poor lighting
identify all visible form errors according to the unified tax-    condition, or incomplete subject visibility. Videos with these
onomy. They annotated only errors that could be confidently       quality-related issues were retained only when they also con-
determined from the video. If camera viewpoint, frame rate,       tained recognizable form errors that could be assessed from
occlusion, or other visual limitations made an error uncertain,   the visible evidence. This step filtered out 192 videos, cor-
the error was not annotated. When the subject was partially       responding to 8.9% of the annotated short-clip candidates.
outside the frame or the video was too dark to assess the         For long videos, we retained only videos whose execution
full movement, annotators marked the corresponding video-         quality varied over time, removing clips that were consis-
quality tag and still annotated any other form errors that        tently correct or consistently exhibited the same error pattern
were visible. Annotators followed additional disambiguation       throughout the segment. This step filtered out 613 videos,
rules for labels that could otherwise be confused. They la-       corresponding to 71.6% of the annotated long-video candi-
beled exercise mismatch only when the performed action fun-       dates.
damentally differed from the requested exercise in its core
movement pattern, moving/static property, involved move-          Expert Review Each video was first annotated by one stu-
ment phase, movement direction, or action type, rather than       dent annotator and then reviewed by one expert. For retained
for local posture errors or insufficient range of motion. When    videos, the expert checked whether the selected form-error
insufficient range of motion and local posture errors co-         labels, textual descriptions, and temporal intervals were con-
occurred, annotators labeled only insufficient range of motion    sistent with the taxonomy and visible video evidence. Expert
if the posture issue was a direct manifestation of the limited    review led to annotation revisions for 162 short clips, cor-
movement range. Otherwise, they labeled both errors. For          responding to 8.2% of the retained short clips, and 24 long
short clips, annotators selected all visible form-error labels    videos, corresponding to 9.9% of the retained long videos.
and wrote a video-specific description for each selected label.   For filtered-out samples, experts further checked 20 short
The descriptions focused on concrete and observable visual        clips and 62 long videos, accounting for approximately 10%
                               Figure 7: Screenshot of the custom-built web annotation system.


of the excluded samples in each subset. All sampled filtering    Question Generation
decisions were confirmed to be correct.
                                                                 For perception and judgement, we first group the annotated
                                                                 short clips by action type and form-error type, and collect the
Video Composition                                                video-specific descriptions within each group. We then use
After annotation and video filtering, FitAQA consists of         GPT-5.4 to generate one perception question and one judge-
2,219 videos in total. The short-clip subset contains 1,976      ment question for each action-error group. This produces
clips from QEVD-FIT-300k, EgoExo-Fitness, Kinetics-700,          348 initial perception-judgement question pairs. As shown in
and UCF101, and is used for perception and judgement eval-       Prompt 2, the model is instructed to generate multiple-choice
uation. The long-video subset contains 243 videos from the       questions primarily grounded in the annotated descriptions
longer-video subsets of QEVD, and is used for temporal           and visual variations observed in the dataset.
grounding evaluation. Table 5 summarizes the final source-          The generated question pairs are further revised by experts
wise composition and average video duration. For UCF101,         before answer inference. During this review, experts verify
we do not report average duration because the retained sam-      that the perception options remain neutral descriptions and
ples are image sequences rather than standard video files.       that each option has an unambiguous semantic mapping to
Prompt 2: Question Generation Prompt
You are an expert in sports science. For a given error type of a specific exercise, design high−quality
    multiple−choice questions based on the textual descriptions of this error type across all video samples.
     The questions should distinguish differences in how different videos exhibit this error type.

{
    "action_name": <ACTION_NAME>,
    "total_num_videos": <ACTION_VIDEO_COUNT>,
    "form_error_type": <FORM_ERROR_TYPE>,
    "num_videos_without_this_error": <NUM_UNMARKED_VIDEOS>,
    "descriptions_of_this_error": <DESCRIPTIONS>
}

You need to generate one ‘perception‘ question and one ‘judgement‘ question.
* ‘perception‘: The question should rely only on visual information in the video and should be answerable
    without knowing the standard for correct exercise execution. For example, "In the video, are the left
    and right hands raised to the same height?"
* ‘judgement‘: The question should require both visual information and knowledge of proper exercise form to
    assess the error or movement quality. For example, "In the video, is the arm range of motion performed
    correctly?"

Requirements:
* ‘perception‘: Each question should provide 2−4 options. The question stem and options should describe only
     visible phenomena in the video, without any subjective evaluation or technical terminology. Option A
    should correspond to the correct execution, while the other options should correspond to different types
     of incorrect execution. The options should be logically mutually exclusive with clear boundaries. Do
    not design questions for which multiple options may apply. Do not use vague degree words.
* ‘judgement‘: The question should ask whether the movement is performed correctly with respect to the
    target aspect. Do not directly copy the name of the error type in the question; instead, convert it into
     a more natural expression. The options should be "Yes" and "No". Do not explain the judging criteria or
     visual characteristics associated with this error type.
* Both types of questions should be grounded in the video content. Do not ask purely theoretical questions.

Notes:
* Videos that are not annotated with this error type should be treated as correct in this aspect.
* You may add reasonable options based on the textual descriptions of existing samples, even if an option
    does not exactly correspond to any existing description.

Output schema:
‘‘‘json
[
  {
     "question_type": "perception",
     "question": "question stem",
     "options": {
       "A": "option 1",
       "B": "option 2",
       "..."
     }
  },
  {
     "question_type": "judgement",
     "question": "judgement stem",
     "options": {
       "A": "Yes",
       "B": "No"
     }
  }
]
‘‘‘
 Prompt 3: Answer Inference Prompt                                                               Before verification
 You are an expert in sports science. Answer the                      After verification    Answerable      Unanswerable
     given question based on the structured                           Answerable           37,270 (1,044)        884
     annotation of the video.                                         Unanswerable              312             2,516
 {
     "action_name": <ACTION_NAME>,                               Table 6: Answer revisions during expert verification. Counts
     "question": <QUESTION>,                                     include matched judgement instances updated through the
     "form_error_type_of_the_question": <                        fixed perception-to-judgement mapping. The value in paren-
       FORM_ERROR_TYPE>,                                         theses denotes the number of option-label corrections among
     "options": <OPTIONS>,                                       instances that remained answerable.
     "video_annotation": <FULL_VIDEO_ANNOTATION>
 }
                                                                 and judgement question pairs, which are then instantiated
 Notes:
                                                                 with videos to form the QA instances.
 * The structured annotation contains the error
     types that occur in the video and their
     corresponding textual descriptions. If an                   Answer Inference
     error type does not appear in the annotation,
      the video should be treated as correct in
                                                                 We construct 20,491 candidate matched perception–
     that aspect.                                                judgement question pairs, corresponding to 40,982 QA in-
                                                                 stances. For each candidate perception instance, we use GPT-
 * If the full annotation uniquely supports one                  5.4-mini to infer the answer from the sample’s full annotation.
     option, set ‘can_answer=true‘ and provide the
      corresponding option letter.                               The prompt is shown in Prompt 3. The model is allowed to ab-
 * If the video annotation does not contain                      stain when the annotations do not provide sufficient evidence
     sufficient information to answer the question               to select a unique option. We then derive the corresponding
     , set ‘can_answer=false‘ and ‘answer=null‘.                 judgement answer from the perception answer: option A is
                                                                 mapped to Yes, non-A options are mapped to No, and ab-
 Output schema:                                                  stained perception answers remain abstained.
 ‘‘‘json
 {                                                                  After automatic inference, experts inspect the correspond-
   "can_answer": true,                                           ing video to verify each inferred answer. They correct the
   "answer": "B"                                                 option label when the video evidence supports a different
 }                                                               option and mark an instance as unanswerable when the video
 ‘‘‘                                                             does not support a unique answer. Any correction to a per-
                                                                 ception answer is propagated to the matched judgement an-
                                                                 swer through the same mapping. Table 6 summarizes the
                                                                 changes made by experts during answer verification. Among
the matched judgement answer. Under this expert-verified         40,982 candidate QA instances, 1,196 change answerability
mapping, the option associated with correct execution is in-     status, yielding an answerability correction rate of 2.92%.
dexed as A during construction and maps to Yes, while the        Specifically, 884 instances initially marked as unanswerable
remaining options map to No. Experts also merge question         are assigned a valid answer, while 312 initially answerable
pairs when different form-error labels lead to the same judge-   instances are marked as unanswerable. Among the 37,270 in-
ment aspect. For instance, Excessive Hip Internal Rotation       stances that remain answerable before and after verification,
and Excessive Hip External Rotation can both be assessed         experts correct the selected option for 1,044, corresponding
through whether the knees track in the correct direction.        to an answer correction rate of 2.80%. Overall, 2,240 in-
Keeping separate judgement questions for such labels would       stances (5.47%) receive either an answerability or option-
make the answer depend on the generating error type rather       label correction. After verification, 38,154 of the 40,982
than the actual queried aspect. We therefore merge them into     candidate QA instances remain answerable. Because each
one aspect-level question to ensure consistent answer assign-    perception question has a matched judgement question, this
ment. By merging groups of two or three related question         total comprises 19,077 answerable perception QA instances
pairs, experts consolidate 110 initial question pairs into 50    and 19,077 matched judgement QA instances.
question pairs. For the remaining 238 non-merged question
pairs, 42 pairs receive wording-level revisions, and another     MILP-Based Downsampling
9 pairs receive substantial rewrites. The wording-level re-      After verification, the perception instances remain strongly
visions mainly adjust option phrasing to make the distinc-       imbalanced across answer options. Because each question is
tions among options clearer while keeping the tested visual      applied to videos of the same exercise, many instances do
cue and answer mapping unchanged. Substantial rewrites are       not exhibit the queried form error, making the option associ-
used when the original question and options are ambiguous        ated with correct execution of the queried aspect dominant.
or do not clearly capture the intended form-error aspect.        Retaining all instances would allow benchmark scores to be
   After revision, FitAQA contains 288 unique perception         driven by this frequent answer rather than reliable recognition
              (a) Perception Answer Distribution                   Prompt 4: Perception and Judgement Prompt
                        79.2%                 12.6%
                                                             A
before                                                       B     You are an expert fitness video question
                41.1%           33.0%       17.1%            C         answering assistant.
                                                             D     Answer the multiple−choice question based only on
  after                                                                 the given video.
                                                             E
                                                                   Return exactly one option letter from the
       0%         25%        50%         75%          100%             provided choices. Do not explain.
              (b) Perception Instances per Video
100%                                                               <VIDEO>
 75%                                                   before
 50%                                                   after       Action: <ACTION_NAME>
 25%                                                               Question: <QUESTION>
  0%                                                               Options:
          1         4            8            12             16    <OPTION_LINES>

Figure 8: Effect of MILP-based downsampling on (a) per-            Answer with exactly one option letter.
ception answer options and (b) the number of perception
instances per video.
                                                                   Prompt 5: Temporal Grounding Prompt
of quality-relevant visual evidence. We therefore downsam-         You are given a fitness exercise video and one
ple the verified instances while preserving dataset coverage.          form−error description. Find the time
Specifically, we formulate the problem as a mixed-integer lin-         interval(s) where the described error is
                                                                       clearly visible.
ear program (MILP). It requires every source video and every
observed question-option bucket to remain represented, lim-        <VIDEO>
its each video to four instances, and restricts overrepresented
buckets relative to the other options for the same question.       Exercise action: <ACTION_NAME>
The objective further favors distributing retained instances       Error description: <ERROR_DETAIL>
across questions and answer options rather than repeatedly
selecting from common buckets.                                     Return continuous interval(s), not individual
   The procedure retains 2,562 perception QA instances and             frames. If the error occurs in multiple
the same number of corresponding judgement instances. It               disjoint intervals, return multiple segments.
                                                                        Return only valid JSON, with no markdown or
preserves all 1,976 source videos and 288 perception ques-
                                                                       explanation.
tions. As shown in Fig. 8(a), the option associated with cor-
rect execution accounts for 79.2% of the verified percep-          Use exactly this schema:
tion instances before downsampling and 41.1% afterward.            {"segments":[{"start":1.0,"end":7.5}]}
Fig. 8(b) further shows that no video contributes more than
four retained instances. Overall, the procedure substantially
reduces answer and video concentration while preserving the
coverage of the verified candidate pool.                          ment. For temporal grounding, all intervals annotated by each
                                                                  expert are treated as a temporal set. We compute IoU from
               Dataset Quality Validation                         the total duration of the intersection and union of the two
We conduct a blinded cross-check on a stratified random           sets for each instance, obtaining an mIoU of 97.3% across
sample covering the six quality dimensions. Within each           the 39 sampled instances. The cross-check is used only to
dimension, we sample 10% of the final perception and tem-         measure agreement, and discrepancies do not alter the final
poral grounding instances, with each sampled perception in-       annotations. The blinded cross-check provides evidence of
stance accompanied by its matched judgement instance. This        high annotation consistency.
yields 257 perception instances, 257 matched judgement in-
stances, and 39 temporal grounding instances. During the                            Evaluation Details
cross-check, experts do not have access to the original an-
swers or temporal intervals. Each expert independently re-        Evaluation Prompts
annotates perception and temporal grounding instances pre-        For perception and judgement, we use the multiple-choice
viously reviewed by the other expert. Judgement answers are       prompt shown in Prompt 4. During dataset construction, the
then derived from the re-annotated perception answers using       answer options follow a fixed order, with option A in each
the same mapping as in dataset construction.                      perception question denoting the manifestation associated
   For perception, the two experts agree on 253 of the 257        with correct execution. To remove positional cues, we shuf-
answers, yielding an exact-answer agreement of 98.4%. Be-         fle the options of each QA instance once before evaluation
cause judgement answers are mapped from perception an-            and remap its ground-truth label accordingly. The resulting
swers, the mapped judgement answers inherit the same agree-       option order is fixed across all evaluated models and runs.
 Prompt 6: Perception-Oracle Prompt Template                      correct malformed outputs.
 You are an expert fitness video question                         Temporal Grounding For general-purpose MLLMs, we
     answering assistant.                                         parse the required segments field. The native outputs of
 Answer the multiple−choice judgement question                    specialized models are first converted into the same list of
     using the available evidence.                                intervals in seconds. We discard intervals with missing fields
 Return exactly one option letter from the                        or non-finite start and end values. Valid timestamps are
     provided choices. Do not explain.                            clipped to the video range [0, T ], where T is the video dura-
                                                                  tion, and intervals with a non-positive duration after clipping
 <VIDEO>
                                                                  are removed. The remaining intervals are sorted chronologi-
 Perception evidence:                                             cally, and overlapping intervals are merged. If none remains,
 Question: <PERCEPTION_QUESTION>                                  the response is treated as an empty prediction.
 Options:
 <PERCEPTION_OPTION_LINES>                                        Evaluation Metrics
 Answer: <PERCEPTION_ANSWER>                                      Perception We report accuracy and question-macro accu-
                                                                  racy (Q-MAcc). Let Np denote the number of perception
 Based on the above perception evidence, answer                   instances, gi the ground-truth option label, and ĝi the parsed
     the following judgement question.                            prediction, with ĝi = ∅ for an invalid response. Accuracy is
 Action: <ACTION_NAME>
                                                                  defined as
                                                                                                Np
 Question: <JUDGEMENT_QUESTION>                                                              1 X
 Options:                                                                           Acc =           1[ĝi = gi ].
                                                                                            Np i=1
 <JUDGEMENT_OPTION_LINES>
                                                                  Let Q denote the set of unique perception questions and Iq
 Answer with exactly one option letter.                           the set of instances associated with question q. Q-MAcc is
                                                                  defined as
                                                                                          1 X 1 X
                                                                           Q-MAcc =                       1[ĝi = gi ].
                                                                                        |Q|      |Iq |
                                                                                             q∈Q        i∈Iq
   For temporal grounding, general-purpose MLLMs use
the prompt shown in Prompt 5. For specialized temporal            By assigning equal weight to each unique question, Q-MAcc
grounding models, we retain their official prompting formats      prevents questions instantiated with more videos from dom-
and native temporal representations. All models receive the       inating the aggregate score.
same exercise action and annotated form error description.        Judgement We treat the answer indicating a form error as
Model-specific outputs, including textual time ranges, sam-       the positive class and report recall, precision, and F1 for this
pled frame indices, and discrete temporal tokens, are con-        class. To ensure that invalid responses are always penalized,
verted into intervals in seconds before evaluation. A single      we count them as false negatives for error-positive instances
predicted interval is treated as a singleton temporal set.        and as false positives for error-negative instances. Using the
                                                                  resulting counts, the metrics are defined as
Controlled Perception-Oracle Prompts
                                                                                     TP                              TP
Prompt 6 presents the prompt template used in the controlled           Recall =              ,     Precision =              ,
                                                                                  TP + FN                         TP + FP
perception-oracle evaluation. In the model-perception and
GT-perception settings, <PERCEPTION_ANSWER> is in-                                                2TP
                                                                                     F1 =                      .
stantiated with the model-predicted and ground-truth per-                                  2TP + FP + FN
ception answers, respectively. In the question-only setting,      A metric is set to zero when its denominator is zero.
<PERCEPTION_ANSWER> is omitted from the template. In              Temporal Grounding For each temporal grounding in-
the GT-perception with no video setting, <VIDEO> is omit-         stance i, let Pi and Gi denote the unions of all predicted and
ted from the GT-perception prompt. The judgement question         ground-truth intervals, respectively. The temporal intersec-
remains identical across all settings, and its ground-truth an-   tion over union (tIoU) is defined as
swer is never provided. All settings use the same fixed, pre-
shuffled option order described above, with no reshuffling                                      µ(Pi ∩ Gi )
                                                                                       tIoUi =              ,
during inference.                                                                               µ(Pi ∪ Gi )
                                                                  where µ(·) denotes the total duration of a temporal region.
Output Parsing Rules                                              This set-based formulation naturally supports multiple dis-
Perception and Judgement We strip leading and trailing            joint intervals while ensuring that overlapping temporal re-
whitespace from each response and normalize the extracted         gions are counted only once.
option label to uppercase. A response is valid only if exactly       We report the mean IoU (mIoU), computed as the average
one label among the provided options can be identified. Re-       tIoU over the Ng temporal grounding instances:
sponses containing no valid label or multiple distinct labels                                      Ng
are treated as invalid. Invalid responses are counted as incor-                                1 X
                                                                                    mIoU =            tIoUi .
rect, and no additional language model is used to interpret or                                 Ng i=1
                                                Perception         Judgement                      Temporal Grounding
    Model                            Think
                                             Accuracy Q-MAcc Recall Precision F1                R@0.3 R@0.5 R@0.7 mIoU
    Simple Baselines
    Uniform Random                      –       33.6       35.7      50.0      58.9      54.1     –        –        –       –
    Always Correct                      –       41.1       43.2      0.0       0.0       0.0      –        –        –       –
    Always Error                        –        –          –       100.0      58.9      74.2     –        –        –       –
    Whole Video                         –        –          –         –         –         –      25.5     4.9      0.0     23.2
    Temporal Grounding Models
    Grounded-VideoLLM-Phi3.5            –         –          –        –         –         –     11.91.5 4.40.8    0.50.3 13.11.6
    VideoMind                           –         –          –        –         –         –      33.0   14.9       4.9    22.8
    TimeLens                            –         –          –        –         –         –      28.6   16.2       7.5    22.0
    Open-source Models
    VideoLLaMA3-7B                     ✗       38.40.6    40.80.5   18.91.1   59.60.8   28.70.9 27.31.8 12.11.5 4.90.9 18.41.6
    InternVL3.5-8B                     ✗       40.10.7    43.70.8   19.51.0   64.20.9   29.90.9 19.82.1 3.60.7 0.50.3 17.31.8
    InternVL3.5-30B-A3B                ✗       41.70.4    44.60.5   10.31.2   65.10.7   17.71.0 15.21.9 5.20.8 1.30.5 12.11.4
    Gemma-4-31B                        ✗       43.40.5    46.30.4   17.61.4   65.80.6   27.81.1 35.61.7 16.51.5 5.41.1 24.91.6
    Qwen3-VL-8B                        ✗       41.30.8    44.20.7   16.91.3   64.90.9   26.81.1 12.41.5 3.40.6 0.30.2 10.11.1
    Qwen3-VL-30B-A3B                   ✗       41.40.4    44.30.5   12.11.1   64.80.7   20.31.0 32.72.2 15.71.6 7.51.2 24.31.9
    Qwen3.5-9B                         ✗       41.30.7    44.60.6   35.81.4   63.01.2   45.71.3 36.11.8 19.11.4 7.01.0 25.71.7
    Qwen3.5-9B                         ✓       41.10.6    43.90.7   28.91.2   64.51.0   39.91.1 42.32.3 22.71.8 10.31.4 30.42.1
    Qwen3.5-27B                        ✗       42.50.5    45.20.4   37.41.3   63.40.9   47.11.1 51.31.9 35.11.7 19.31.5 37.61.8
    Qwen3.5-27B                        ✓       42.60.4    45.70.5   31.31.1   66.70.8   42.61.0 52.32.0 30.21.6 17.01.3 36.61.9
    Qwen3.5-35B-A3B                    ✗       42.40.5    45.60.4   22.51.4   64.50.9   33.41.2 43.31.7 26.81.5 13.71.2 30.51.6
    Qwen3.5-35B-A3B                    ✓       42.50.4    45.90.5   27.71.2   65.70.8   39.01.1 45.91.8 25.81.4 12.91.1 31.71.7
    Closed-source Models
    Gemini-3.1-pro-preview             ✓       50.70.3    54.30.4   80.60.9   65.20.6   72.10.8 62.41.6 43.81.5 25.81.3 44.01.4
      no video                                 39.41.0    41.21.0   18.20.7   58.90.9   27.70.8 27.51.8 7.10.4 1.10.7 20.10.4
    GPT-5.4                            ✓       47.60.4    51.30.5   38.81.1   72.30.8   50.51.0 51.31.9 28.51.6 18.61.4 36.91.8
    GPT-5.5                            ✓       51.20.3    54.10.4   48.31.0   71.90.7   57.80.9 67.31.7 42.41.5 27.01.3 47.51.6
      no video                                 40.70.4    43.90.7   80.61.2   59.20.3   68.30.6 7.80.5 2.40.8 0.20.3 7.30.2

Table 7: Main results across three runs, including the no-video controls used to analyze potential textual bias. Standard deviations
are shown as subscripts where applicable. VideoMind and TimeLens use deterministic decoding in their official inference settings
and are reported without standard deviations. All values are percentages.


   We additionally report Recall@τ , defined as the propor-            Textual Bias Analysis
tion of instances whose tIoU is at least τ :
                                Ng                                     We additionally evaluate Gemini-3.1-pro-preview and GPT-
                        1 X                                            5.5 without video input to probe potential textual bias. The
            Recall@ τ =        1[tIoUi ≥ τ ] .
                        Ng i=1                                         results are reported in Table 7. This setting retains all task-
                                                                       specific textual inputs and, for temporal grounding, provides
We use thresholds τ ∈ {0.3, 0.5, 0.7}.                                 the total video duration to define the valid timestamp range.
                                                                       Removing the video substantially degrades perception and
                   Additional Results                                  temporal grounding performance for both models. Perception
                                                                       Q-MAcc drops close to the always-correct baseline, while
Main Results Across Runs                                               Recall@0.7 falls to nearly zero despite access to the total
Table 7 reports the mean and standard deviation over three             video duration. These results show that perception and tem-
runs where applicable. For completeness, we additionally               poral grounding relies on recognizing visual evidence rather
report an always-error baseline, which predicts every execu-           than on textual priors. Judgement exhibits a different pattern.
tion as erroneous. Although it achieves an F1 of 74.2%, this           Gemini-3.1-pro-preview deteriorates sharply without video,
strategy is clearly unsuitable for practical fitness assessment.       whereas GPT-5.5 achieves a higher F1 by predicting form
Overall, the results are stable across runs, with small standard       errors much more frequently. Their no-video error recalls
deviations on most metrics. Although the relative ordering             are 18.2% and 80.6%, respectively. Without visual evidence,
of similarly performing models varies in some cases, this              Gemini tends to predict correct execution, whereas GPT-5.5
variation does not affect our main conclusion that current             tends to predict form errors in the absence of visual evidence.
MLLMs remain limited on FitAQA.                                        Therefore, the relatively high no-video F1 of GPT-5.5 reflects
                                      Perception (Q-MAcc)                                                               Judgement (F1)                                   Temporal Grounding (mIoU)
                                                    37 38   1     2 3                                                        37 38   1     2 3                                                    38        2          4
                                               36                        4                                              36                        4
                                          35                                  5                                    35                                  5                                37                                      5
                                     34                                           6                           34                                           6
                                33                                                    7                  33                                                    7              35                                                         7
   Gemma-4-31B


                              32                                                          8            32                                                          8
                             31                                                          9            31                                                          9      34                                                                   9
                            30                                                            10         30                                                            10
                            29                                  0%                        11         29                                  0%                        11   33                                      0%                            13
                             28                                   20%                    12           28                                   20%                    12                                              20%
                              27                                    40%                 13             27                                    40%                 13       30                                        40%                      17
                                26                                    60%             14                 26                                    60%             14                                                     60%
                                     25                                 80%      15                           25                                 80%      15                       29                                   80%         22
                                          24                              100%16                                   24                              100%16                                                                 100%
                                               23                        17                                             23                        17                                         28                            24
                                                    22 21 20 19 18                                                           22 21 20 19 18                                                            27         25

                                                    37 38   1     2 3                                                        37 38   1     2 3                                                    38        2          4
                                               36                        4                                              36                        4
                                          35                                  5                                    35                                  5                                37                                      5
                                     34                                           6                           34                                           6
                                33                                                    7                  33                                                    7              35                                                         7
   Qwen3.5-27B




                              32                                                          8            32                                                          8
                             31                                                          9            31                                                          9      34                                                                   9
                            30                                                            10         30                                                            10
                            29                                  0%                        11         29                                  0%                        11   33                                      0%                            13
                             28                                   20%                    12           28                                   20%                    12                                              20%
                              27                                    40%                 13             27                                    40%                 13       30                                        40%                      17
                                26                                    60%             14                 26                                    60%             14                                                     60%
                                     25                                 80%      15                           25                                 80%      15                       29                                   80%         22
                                          24                              100%16                                   24                              100%16                                                                 100%
                                               23                        17                                             23                        17                                         28                            24
                                                    22 21 20 19 18                                                           22 21 20 19 18                                                            27         25

                                                    37 38   1     2 3                                                        37 38   1     2 3                                                    38        2          4
                                               36                        4                                              36                        4
   Gemini-3.1-pro-preview




                                          35                                  5                                    35                                  5                                37                                      5
                                     34                                           6                           34                                           6
                                33                                                    7                  33                                                    7              35                                                         7
                              32                                                          8            32                                                          8
                             31                                                          9            31                                                          9      34                                                                   9
                            30                                                            10         30                                                            10
                            29                                  0%                        11         29                                  0%                        11   33                                      0%                            13
                             28                                   20%                    12           28                                   20%                    12                                              20%
                              27                                    40%                 13             27                                    40%                 13       30                                        40%                      17
                                26                                    60%             14                 26                                    60%             14                                                     60%
                                     25                                 80%      15                           25                                 80%      15                       29                                   80%         22
                                          24                              100%16                                   24                              100%16                                                                 100%
                                               23                        17                                             23                        17                                         28                            24
                                                    22 21 20 19 18                                                           22 21 20 19 18                                                            27         25

                                                    37 38   1     2 3                                                        37 38   1     2 3                                                    38        2          4
                                               36                        4                                              36                        4
                                          35                                  5                                    35                                  5                                37                                      5
                                     34                                           6                           34                                           6
                                33                                                    7                  33                                                    7              35                                                         7
                              32                                                          8            32                                                          8
                             31                                                          9            31                                                          9      34                                                                   9
   GPT-5.5




                            30                                                            10         30                                                            10
                            29                                  0%                        11         29                                  0%                        11   33                                      0%                            13
                             28                                   20%                    12           28                                   20%                    12                                              20%
                              27                                    40%                 13             27                                    40%                 13       30                                        40%                      17
                                26                                    60%             14                 26                                    60%             14                                                     60%
                                     25                                 80%      15                           25                                 80%      15                       29                                   80%         22
                                          24                              100%16                                   24                              100%16                                                                 100%
                                               23                        17                                             23                        17                                         28                            24
                                                    22 21 20 19 18                                                           22 21 20 19 18                                                            27         25

                                                                Alignment                     Completeness                   Coordination              Stability        Symmetry                       Tempo

Figure 9: Results by form error for Gemma-4-31B, Qwen3.5-27B, Gemini-3.1-pro-preview, and GPT-5.5. The numbers around
each polar plot indicate the corresponding taxonomy IDs in Table 4. Questions associated with multiple form errors contribute
to the result for each corresponding error.
a prediction bias toward the error class rather than reliable       Model                     P✓J✓     P✓J✗     P✗J✓       P✗J✗
quality assessment.                                                 Gemma-4-31B                34.2      9.2     11.9          44.7
                                                                    Qwen3.5-27B                28.4     14.1     21.9          35.6
Results by Form Error                                               Gemini-3.1-pro-preview     33.4     17.4     29.8          19.4
Figure 9 shows that model performance varies substantially          GPT-5.5                    40.1     11.0     18.3          30.6
across individual form errors. In perception, GPT-5.5 per-
forms particularly well on ID 7 (Excessive Hip Abduction)         Table 8: Joint correctness of paired perception (P) and judge-
and ID 8 (Excessive Hip Adduction), while Gemini-3.1-pro-         ment (J) predictions. ✓ and ✗ denote correct and incorrect
preview achieves the highest Q-MAcc on ID 13 (Insufficient        predictions, respectively. All values are percentages.
Shoulder Flexion). ID 16 (Insufficient Scapular Protraction)
remains difficult for all four models, with Q-MAcc below
                                                                            Perception   Judgement      Temporal Grounding
29%. For judgement, Gemini-3.1-pro-preview shows a clear            FPS
                                                                             Q-MAcc         F1          R@0.7      mIoU
advantage on ID 5 (Excessive Hip Internal Rotation), ID 6
(Excessive Hip External Rotation), ID 7 (Excessive Hip Ab-            1        44.3          50.4         9.8           30.3
duction), and ID 8 (Excessive Hip Adduction), whereas ID              2        45.1          47.0        18.0           36.0
                                                                      4        45.6          41.8        19.9           37.6
26 (Load Distribution Asymmetry) is consistently challeng-
                                                                      8        46.4          43.1        18.3           35.9
ing. The temporal grounding results reveal complementary
strengths. Qwen3.5-27B performs best on ID 24 (Incorrect
Movement Trajectory), Gemini-3.1-pro-preview on ID 25             Table 9: Effect of video sampling rate on Qwen3.5-27B in
(Incorrect Support Placement) and ID 37 (Extraneous Move-         non-thinking mode.
ment), and GPT-5.5 on ID 13 (Insufficient Shoulder Flex-
ion) and ID 35 (Missing Movement Phase). Moreover, the
strongest model for a given form error is not always consistent   of perception and judgement correctness. The examples in
across perception, judgement, and temporal grounding.             which perception is correct but judgement is incorrect show
                                                                  that a model may identify the observed visual manifestation
Paired Perception and Judgement Results                           yet assess it incorrectly against the exercise standard. Con-
                                                                  versely, several correct judgement predictions accompany an
Table 8 examines the joint correctness of paired percep-
                                                                  incorrect perception answer. Because judgement is binary,
tion and judgement questions. GPT-5.5 achieves the high-
                                                                  such cases can conceal failures to identify the precise visual
est proportion of pairs for which both answers are correct
                                                                  manifestation. These examples reinforce the value of paired
(40.1%). Gemini-3.1-pro-preview, however, has the lowest
                                                                  evaluation for tracing errors to visual evidence recognition
rate of joint failure, with only 19.4% of pairs answered in-
                                                                  or subsequent quality judgement.
correctly on both questions. The asymmetric cases further
reveal that perception and judgement are related but not
equivalent capabilities. For Gemini-3.1-pro-preview, 29.8%        Temporal Duration Distributions
of all paired instances fall into the perception-incorrect and    Figure 11 shows a common tendency toward temporal over-
judgement-correct category, a larger proportion than for the      localization among the six representative models. Each dis-
other models. More specifically, its judgement accuracy re-       tribution is constructed from the ratio of total predicted du-
mains 60.6% among perception-incorrect pairs, compared            ration to total ground-truth duration for each instance, where
with 65.7% among perception-correct pairs. This relatively        a ratio above one indicates an overlong prediction. Five of
small difference shows that an incorrect answer about the         the six models exhibit a median ratio above one, indicating
specific visual manifestation does not necessarily lead to an     that predictions longer than the annotated error regions are
incorrect binary judgement. In contrast, Gemma-4-31B ex-          common. For GPT-5.5, these ratios average 2.43, while the
hibits a much stronger coupling between the two tasks: its        predicted and ground-truth durations average 12.36 and 6.93
judgement accuracy is 78.7% when perception is correct but        seconds, respectively. Such over-localization introduces ex-
only 21.0% when perception is incorrect. Conversely, all four     cessive temporal coverage and reduces tIoU. This tendency
models exhibit cases in which perception is correct but judge-    is consistent with weak performance at stricter thresholds.
ment is incorrect, ranging from 9.2% for Gemma-4-31B to
17.4% for Gemini-3.1-pro-preview. Thus, correctly recog-
nizing the relevant visual state does not always translate into   Effect of Video Sampling Rate
correctly assessing whether the movement constitutes a form       Table 9 evaluates Qwen3.5-27B in non-thinking mode with
error. Overall, these results indicate that perception provides   frame sampling rates ranging from 1 to 8 FPS. Perception
useful evidence for judgement, while successful judgement         Q-MAcc increases only modestly, from 44.3% to 46.4%,
additionally requires interpreting the observed state against     while judgement F1 decreases overall, from 50.4% to 43.1%.
domain knowledge.                                                 Temporal grounding improves up to 4 FPS, reaching 19.9%
                                                                  Recall@0.7 and 37.6% mIoU, before declining at 8 FPS.
Perception and Judgement Cases                                    For Qwen3.5-27B, increasing the sampling rate alone does
Figure 10 qualitatively illustrates the joint outcome patterns    not consistently improve performance, suggesting that sparse
in Table 8 through cases covering all four combinations           sampling is not the sole limitation in this setting.
 Action Name: Glute Bridge                    Form Error: Insufficient Ankle Dorsiflexion
                                          During the glute bridge in the video, which best             During the glute bridge in     Gemma-4-31B: C / B
                                          describes the heels' contact with the floor?                 the video, is the heel         Qwen3.5-27B: C / B
                                                                                                       contact with the floor         Gemini-3.1-pro-preview:
                                          A. Only the left heel lifts off the floor                    correct?                       C/A
                                          B. Both heels lift off the floor                                                            GPT-5.5: B / A
                                          C. Both heels stay on the floor throughout                   A. No
                                          D. Only the right heel lifts off the floor                   B. Yes


 Action Name: Posterior Deltoid Stretch       Form Error: Insufficient Range of Motion
                                          In the video, how is the arm being stretched                 In the video, is the upper     Gemma-4-31B: B / B
                                          positioned relative to the front of the chest?               arm being pulled across        Qwen3.5-27B: B / A
                                                                                                       far enough for the stretch?    Gemini-3.1-pro-preview:
                                          A. The elbow crosses the body’s midline, but there is                                       B/B
                                          space between the upper arm and the chest                    A. No                          GPT-5.5: B / B
                                          B. The elbow crosses the body’s midline, and the upper       B. Yes
                                          arm stays close to the chest
                                          C. The elbow does not cross the body’s midline

 Action Name: Downward-Facing Dog             Form Error: Range-of-Motion Asymmetry
                                          In the video, while holding Downward-Facing Dog,             In the video, is downward-     Gemma-4-31B: C / A
                                          how do the left and right angles between the torso           facing dog performed           Qwen3.5-27B: C / A
                                          and thighs compare?                                          correctly in terms of left-    Gemini-3.1-pro-preview:
                                                                                                       right hip angle symmetry?      A/B
                                          A. The angle is smaller on the left side                                                    GPT-5.5: C / B
                                          B. The angle is smaller on the right side                    A. Yes
                                          C. The angles on both sides are about the same               B. No


 Action Name: Side-Lying Leg Raise            Form Error: Excessive Hip Internal Rotation, Excessive Hip External Rotation
                                          In the video, where does the knee of the lifting leg         In the video, is the knee      Gemma-4-31B: B / B
                                          mainly point?                                                direction of the lifting leg   Qwen3.5-27B: A / B
                                                                                                       correct?                       Gemini-3.1-pro-preview:
                                          A. Toward the floor                                                                         C/A
                                          B. Upward                                                    A. No                          GPT-5.5: B / A
                                          C. Straight forward                                          B. Yes



 Action Name: Side Lunge                      Form Error: Incorrect Movement Trajectory
                                          When stepping into the side lunge in the video, which        When stepping into the         Gemma-4-31B: B / B
                                          best describes where the stepping foot lands and             side lunge in the video, are   Qwen3.5-27B: B / B
                                          where the body weight shifts?                                the stepping foot              Gemini-3.1-pro-preview:
                                          A. The stepping foot lands diagonally forward, while the     placement and body             B/A
                                          body weight stays in place                                   weight shift correct?          GPT-5.5: B / B
                                          B. The stepping foot lands directly to the side, and the
                                          body weight shifts toward the stepping leg                   A. No
                                          C. The stepping foot lands directly to the side, while the   B. Yes
                                          body weight stays in place
                                          D. The stepping foot lands diagonally forward, and the
                                          body weight shifts toward the stepping leg

 Action Name: Push-up                         Form Error: Excessive Scapular Elevation, Insufficient Scapular Protraction
                                          During the push-up, which best describes the                 During the push-up, is the     Gemma-4-31B: B / B
                                          shoulder blade position?                                     shoulder blade position        Qwen3.5-27B: A / A
                                                                                                       correct?                       Gemini-3.1-pro-preview:
                                          A. Shoulders down, shoulder blades spread apart                                             B/A
                                          B. Shoulders down, shoulder blades drawn together            A. No                          GPT-5.5: B / B
                                          C. Shoulders shrugged up, shoulder blades drawn              B. Yes
                                          together
                                          D. Shoulders shrugged up, shoulder blades spread apart

                 video                                            perception                                    judgement                   prediction

Figure 10: Representative paired perception and judgement QA instances. Ground-truth options are highlighted with green
shading. Model outputs are shown as perception/judgement predictions, with green and red text denoting correct and incorrect
predictions, respectively.
                                                                                                             values above 8x are capped
                 median =10.6s               10.0s                5.7s         12.6s               8.4s              11.0s
             8
duration ratio


             6
             4
             2
                                                                                                                                  GT
             0
                     VideoMind          Gemma-4-31B InternVL3.5-30B-A3B Qwen3.5-27B Gemini-3.1-pro-preview          GPT-5.5
    Figure 11: Distributions of the ratios between predicted and ground-truth temporal grounding durations. The values above each
    model report the median predicted duration. The median ground-truth duration is 5.7 seconds.


      Source           Access and Redistribution                           clinical rehabilitation, or medical decision-making system
      Dataset                                                              without further validation. Incorrect feedback may lead to in-
      QEVD             Available from Qualcomm under the Data              appropriate training guidance or injury risk; therefore, mod-
                       License Agreement–Research Use. We do not           els evaluated on FitAQA should not replace professional ad-
                       redistribute the videos; users must obtain QEVD     vice without human oversight. FitAQA is built from existing
                       from Qualcomm and comply with the                   third-party fitness and video datasets, and its release respects
                       agreement.                                          the access, license, and redistribution conditions of the orig-
      EgoExo-          Available by request under the EgoExo-Fitness       inal sources. Since the videos may contain visible human
      Fitness          License Agreement. We do not redistribute the       subjects, we do not collect or annotate any new personally
                       videos; users must request access from the          identifying information, and we release only QA instances,
                       dataset administrators and comply with the          video metadata, and evaluation scripts rather than the origi-
                       agreement.                                          nal videos.
      Kinetics-700     Available through the official Kinetics/CVDF
                       distribution. We do not redistribute the videos;            Artifact Release and Terms of Use
                       users should obtain them from the official source   Table 10 summarizes the source datasets used to construct
                       and follow the applicable terms.                    FitAQA, together with their access and redistribution con-
      UCF101           Available through the official UCF CRCV             ditions. We release only the derived QA instances, video
                       dataset page. We do not redistribute the videos;    metadata required for evaluation, and evaluation code. We
                       users should obtain them from the official source   do not redistribute any original videos. Users must obtain
                       and follow the applicable terms.                    the source datasets from their official providers and comply
                                                                           with the corresponding licenses or terms of use.
    Table 10: Source datasets used to construct FitAQA and their
    access and redistribution conditions.


                              Limitations
    FitAQA currently focuses on bodyweight fitness exercises.
    While this setting covers many common movements, it does
    not include equipment-based exercises. Therefore, errors re-
    lated to equipment usage, such as grip, load selection, equip-
    ment placement, or external-object trajectory, are not eval-
    uated in the current version. The long-video subset is also
    smaller and less diverse than the short-clip subset. This is
    mainly because existing fitness datasets contain relatively
    few long videos with temporally varying execution qual-
    ity, which are necessary for meaningful temporal grounding
    evaluation. Nevertheless, it provides a setting for temporal
    grounding evaluation, and future versions can expand it with
    more exercises, recording conditions, and error transitions.

                       Ethical Considerations
    FitAQA is intended for research evaluation of MLLMs, rather
    than direct deployment as an automated fitness coaching,
