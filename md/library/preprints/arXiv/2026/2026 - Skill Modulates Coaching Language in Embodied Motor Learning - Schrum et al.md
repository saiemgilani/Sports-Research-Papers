<!-- source: library/preprints/arXiv/2026/2026 - Skill Modulates Coaching Language in Embodied Motor Learning - Schrum et al.pdf -->
<!-- item: https://arxiv.org/abs/2612.35977 -->
<!-- authors: Mariah Schrum, Srijan Srivatsa, Laporsha Dees, Evelyn Dixon, Patricio Reyes Gomez, Deepak Gopinath, Emily Sarah Sumner, Guy Rosman, Tiffany Chen -->
<!-- machine conversion from the stored PDF via pdftotext, 2026-12-23; equations, tables and figures are NOT preserved - consult the PDF for those -->

# Skill Modulates Coaching Language in Embodied Motor Learning

                                         Skill Modulates Coaching Language in Embodied Motor Learning
                                                      Mariah Lynn Schrum                                             Srijan Srivatsa                               Laporsha Dees
                                                     Toyota Research Institute                                 Toyota Research Institute                      Toyota Research Institute
                                                     Los Altos, California, USA                                Los Altos, California, USA                  Cambridge, Massachusetts, USA
                                                     mariah.schrum@tri.global                                  srijan.srivatsa@tri.global                   laporsha.dees.ctr@tri.global

                                                            Evelyn Dixon                                       Patricio Reyes Gomez                              Deepak Gopinath
                                                     Toyota Research Institute                                Toyota Research Institute                      Toyota Research Institute
                                                     Los Altos, California, USA                           Cambridge, Massachusetts, USA                   Cambridge, Massachusetts, USA
                                                      evelyn.dixon@tri.global                            patricio.reyesgomez.ctr@tri.global                 deepak.gopinath@tri.global
arXiv:2612.35977v1 [cs.AI] 21 Dec 2026




                                                      Emily Sarah Sumner                                              Guy Rosman                                  Tiffany L. Chen
                                                   Toyota Research Institute                                Toyota Research Institute                         Toyota Research Institute
                                                 Cambridge, Massachusetts, USA                            Cambridge, Massachusetts, USA                       Los Altos, California, USA
                                                    emily.sumner@tri.global                                  guy.rosman@tri.global                             tiffany.chen@tri.global

                                         Abstract                                                                                1   Introduction
                                         Effective coaching requires instruction to be tailored to each stu-                     Recent advances in conversational AI have enabled the develop-
                                         dent’s skill level. While prior work has shown the importance of                        ment of AI-based coaching systems capable of delivering verbal
                                         adaptive feedback, there is little quantitative evidence showing                        feedback in complex skill-learning domains, including sports and
                                         how coaching language itself changes as a function of skill level -                     performance driving [8, 9, 13]. Systems such as ApexTrainer [6]
                                         particularly in real-time embodied domains. To address this gap, we                     demonstrate the promise of conversational AI for interpreting per-
                                         collected a naturalistic dataset of an expert coach providing verbal                    formance data and providing actionable guidance to learners. How-
                                         instructions to students of varying skill in a high-performance driv-                   ever, these systems exhibit one key limitation: they struggle to adapt
                                         ing simulation. Using linguistic and interaction measures, we show                      their feedback appropriately as a learner’s skill evolves, reducing
                                         that, as skill improves, coaching language shifts from concrete, in-                    their perceived value for more experienced learners [6].
                                         structional feedback, towards evaluative and affective language. At                        Prior work in sports coaching and motor learning has shown the
                                         the same time, while overall feedback amount decreases, language                        importance of adapting feedback as learners progress from novice
                                         diversity increases, indicating a move toward denser, more expres-                      to expert [4]. For example, studies have examined the role of verbal
                                         sive communication. Together, these findings provide us with a                          feedback for supporting learning and motivation [5, 16, 18] and
                                         better understanding of how a human coach modulates language                            have shown that more advanced learners often require not only
                                         as a function of learner skill and provide empirical grounding for                      different types of feedback but also different levels of instructional
                                         the design of adaptive and personalized AI coaching systems.                            support [15, 18]. However, much of this work relies on qualitative
                                                                                                                                 observations and outcome-level measures, providing limited quan-
                                         CCS Concepts                                                                            titative insight into how coaching language changes as a function
                                         • Human-centered computing → Empirical studies in HCI;                                  of learner skill. In particular, there is a lack of empirical work char-
                                         Human computer interaction (HCI).                                                       acterizing how the amount, structure, and linguistic diversity of
                                                                                                                                 coaching language evolve across skill levels within a given task and
                                         Keywords                                                                                coaching context.
                                                                                                                                    To support the development of skill-adaptive AI coaching sys-
                                         AI coaching, verbal feedback, skill, personalization
                                                                                                                                 tems, it is necessary to obtain quantitative, data-driven evidence
                                         ACM Reference Format:                                                                   about how human coaches adjust their verbal feedback as learners
                                         Mariah Lynn Schrum, Srijan Srivatsa, Laporsha Dees, Evelyn Dixon, Patri-                become more advanced. Without these data-driven insights, AI
                                         cio Reyes Gomez, Deepak Gopinath, Emily Sarah Sumner, Guy Rosman,                       coaches will have to rely on heuristics or ad hoc feedback strategies
                                         and Tiffany L. Chen. 2026. Skill Modulates Coaching Language in Embodied                that may fail to align with the learner’s needs. In this work, we
                                         Motor Learning. In Extended Abstracts of the 2026 CHI Conference on Human
                                                                                                                                 address this gap by characterizing how human coaching language
                                         Factors in Computing Systems (CHI EA ’26), April 13–17, 2026, Barcelona,
                                                                                                                                 systematically varies as a function of learner skill in a high perfor-
                                         Spain. ACM, New York, NY, USA, 6 pages. https://doi.org/10.1145/3772363.
                                         3799008                                                                                 mance driving (HPD) domain, a compelling domain for studying
                                                                                                                                 coaching language because of the controlled and repeatable nature
                                                                                                                                 of the task. To enable this characterization, we collect a dataset of
                                                                                                                                 learners of diverse skill levels interacting with an experienced HPD
                                         This work is licensed under a Creative Commons Attribution 4.0 International License.
                                         CHI EA ’26, Barcelona, Spain
                                                                                                                                 coach. Specifically, we aim to understand how the type of feedback,
                                         © 2026 Copyright held by the owner/author(s).                                           the amount of feedback, and the diversity of feedback change as a
                                         ACM ISBN 979-8-4007-2281-3/2026/04                                                      function of skill. We further analyze how these metrics evolve over
                                         https://doi.org/10.1145/3772363.3799008

CHI EA ’26, April 13–17, 2026, Barcelona, Spain                                                                                    Schrum et al.


the course of a coaching session and provide insight into how this      age was 35.4 (SD: 8.7) and 47.83% were female. 52.2% identified as
evolution is modulated by learner skill. By quantitatively modeling     White, 26.1% as African American, 17.4% as Hispanic/Latino, and
these human-human interactions, our work provides the empirical         4.4% as Asian.
grounding for the development of a data-driven AI coach that is             Coaching was provided by a professional instructor with over a
capable of determining not only what to say but also how to adapt       decade of performance driving experience and more than six years
its instructions as the learner’s skill evolves.                        of coaching experience, including both on-track and simulator-
                                                                        based training. The coach was prompted to provide real-time feed-
2    Related Work                                                       back as they normally would in a coaching session to encourage
                                                                        naturalistic interactions.
We review prior work on skill-aware instruction, human coaching
                                                                            After observing the participant drive a lap around the track,
adaptation, and adaptive AI tutoring systems.
                                                                        the coach was prompted to rate the participant’s skill level from
   Skill–Feedback Alignment in Embodied Instruction: Prior
                                                                        1-100, anchored with standard HPD skill designations [14] (novice,
work across education, motor learning, and HCI shows that instruc-
                                                                        intermediate, intermediate 2, and advanced). 100 corresponded to
tional feedback must be aligned with learner skill. When feedback
                                                                        the level of a professional F1 driver. 78.3% were rated between 1
is mismatched to expertise, it can increase cognitive load, hinder
                                                                        and 30 (novice), 17.4% between 31 and 50 (intermediate 1), and 4.4%
learning, and reduce motivation (i.e., the expertise reversal effect)
                                                                        between 51 and 60 (intermediate 2). No participants were rated
[25, 26]. In embodied, time-critical motor domains such as high-
                                                                        above 60. We note that these are subjective ratings by the coach
performance driving, these effects are amplified: overly detailed
                                                                        which differ from the skill scores described in Section 4.
feedback can disrupt performance for advanced learners by divert-
                                                                            Simulator Setup: We collected data in a static driving simulator
ing attention from task-relevant cues, while insufficient guidance
                                                                        - a modality that is commonly used for coaching in HPD due to
for novices can lead to confusion and breakdowns in shared under-
                                                                        its accessibility and safety. The simulator was built on the CARLA
standing [3, 10, 19, 22, 30].
                                                                        physics engine adapted for racing on the Thunderhill West and
   Skill-Dependent Adaptation in Human Coaching: Research
                                                                        East tracks in Willows, CA. Vehicle telemetry, control inputs, and
in coaching and motor learning suggests that instructors adapt
                                                                        audio were recorded using ROS, enabling synchronized capture of
both the type and amount of feedback as learners gain experience.
                                                                        driving behavior and verbal coaching. The student and coach each
Novices tend to receive frequent, directive feedback, whereas more
                                                                        had their own audio channels to support downstream analysis of
skilled learners receive less frequent, more evaluative and abstract
                                                                        coaching instructions.
feedback that supports autonomy and refinement [16, 18]. Qualita-
                                                                            Procedure: Figure 1 shows an overview of the study. Each par-
tive studies further suggest shifts in terminology and framing as
                                                                        ticipant was assigned one of four tracks (Thunderhill East or West,
learners acquire domain knowledge [1, 7]. However, this literature
                                                                        clockwise or counterclockwise) and drove on this track for the en-
largely relies on qualitative analyses or outcome-level measures,
                                                                        tirety of the study. At the beginning of the study, participants filled
offering limited quantitative insight into how coaching language
                                                                        out a consent form outlining the study procedure and any potential
itself—such as feedback volume, functional role, or linguistic diver-
                                                                        risks (e.g., motion sickness), followed by a demographics survey.
sity—systematically varies with learner skill within a shared task
                                                                        Next they completed skidpad drills and a baseline lap in which
and coaching context.
                                                                        they drove around the track without receiving any instructions
   Adaptive Instruction in Education and AI Tutoring Sys-
                                                                        or feedback from the coach. The data from the skidpad drills and
tems: Intelligent tutoring systems and AI-supported learning envi-
                                                                        baseline lap are used in our analysis to gain an unbiased estimate
ronments have explored adaptive feedback based on learner knowl-
                                                                        of student skill before coaching begins. Next, the participant was
edge and performance [2, 21, 27, 29], with recent extensions to
                                                                        introduced to the coach and the coach drove a demonstration lap,
motor learning and shared autonomy–based coaching [11, 23, 24].
                                                                        explaining the basics of HPD. Lastly, the participant completed one
Across these systems, adaptation typically occurs at the level of
                                                                        more baseline lap without any instruction from the coach.
task selection, curriculum structure, or control authority. Language,
                                                                            The rest of the study proceeded in 20-minute blocks. In each
when present, is often treated as fixed or templated rather than
                                                                        block the participant drove laps around the track while the coach
as an adaptive channel. Consequently, comparatively little work
                                                                        provided verbal instructions both during the lap (concurrent feed-
has examined how the language of an AI coach should adapt with
                                                                        back) and in between each lap (between-lap feedback). At the end of
learner skill—particularly in embodied motor domains where feed-
                                                                        20 minutes the coach and participant completed surveys. The partic-
back form, density, and abstraction are critical.
                                                                        ipant answered questions related to motion sickness and workload
                                                                        and the coach rated the participant’s current skill level. Lastly, the
3    Study Design and Data Collection                                   participant completed two retention laps in which no coaching in-
We conducted a simulator study to collect a dataset of real-time        structions were provided. Participants completed on average three
coaching instructions delivered to participants of diverse HPD skill    blocks, totaling approximately 60 minutes of coaching per partici-
levels. The study protocol was reviewed and approved by WCG IRB         pant.
#20232162.
   Participants: We collected data from a total of 23 participants
spanning novice to advanced-intermediate skill. We recruited novice
participants through a professional recruiting firm and recruited
more experienced HPD drivers via word-of-mouth. The average

Skill Modulates Coaching Language in Embodied Motor Learning                                             CHI EA ’26, April 13–17, 2026, Barcelona, Spain




Figure 1: Study protocol flow highlighting pre-study logistical procedures (blue), coach observation of baseline laps and drills
(yellow, green), coach demonstration (red), repeated coaching block (grey), and post-study procedures (blue).


4    Quantifying Coaching Language and Skill                               is_encouragement (bool): True if the utterance is motivational or
To analyze how coaching language varies with learner skill, we                 encouraging (e.g., “you got this”). While the categories overlap,
extract language data from each session and estimate each partic-              is_encouragement supports motivation or confidence, whereas
ipant’s skill level. Below, we describe how language is extracted              is_feedback_positive explicitly evaluates prior driving be-
from audio recordings and processed for analysis. We then outline              havior.
our approach for estimating learner skill and describe the linguistic         To verify the fidelity of the labels provided by LLaMA, we had
metrics used in our analyses.                                              two independent reviewers (following the same prompts provided
Language Extraction: Audio recordings from the coach were                  to LLaMA) label 100 samples. We found that LLaMA’s labels closely
time-synchronized with vehicle telemetry, allowing us to segment           matched those of human annotators (91.9% label accuracy, micro-
coaching audio by lap start and end times. This resulted in one            F1 = 0.73) and achieved agreement comparable to human–human
coaching audio file per lap. Each audio segment was transcribed            consistency (92.3%), suggesting that the model performs within the
using OpenAI Whisper, producing a text transcript of the coach’s           range of human inter-annotator variability.
instructions for each lap.                                                 Skill Estimation: To study how language differs based on skill
   Recent work has shown that large language models (LLMs) can             level, we require an expressive, robust, and scalable estimate of
reliably support categorization of utterances in interaction settings      learner skill —one that can be computed autonomously from be-
[12, 28]. Inspired by this prior work, we used an LLM (LLaMA               havioral data and therefore supports real-time adaptation in AI
3.1) [17] to assist with categorizing utterances based on their in-        coaching systems. Because participants drove on one of four dif-
structional function. We ran the model locally using the Ollama            ferent tracks to improve generalization, lap time alone was not a
framework and prompted it with the following: "You are annotating          reliable proxy for overall skill. Moreover, discrete skill labels or
utterances from a high-performance driving coach. Each input is a          coach-assigned ratings are costly to obtain, subject to rater bias,
SINGLE utterance from the coach, spoken during or between laps on          and difficult to scale across participants or contexts.
a race track. The utterance may belong to multiple categories (e.g.,          Instead, we estimate participant skill using the data-driven ap-
both instructional and encouragement)". Feedback categories were           proach described in [20], which produces a continuous vector rep-
chosen to reflect functionally distinct roles of coaching language         resentation of driver skill based on driving trajectories, control
identified in prior work on motor learning and coaching (e.g., action      inputs, and vehicle telemetry data. The skidpad drills and initial
guidance, performance evaluation, and attentional or motivational          baseline laps were used to compute this skill representation. We
regulation) [16, 18]. The following description of each category was       then applied dimensionality reduction to the resulting skill vectors
provided to LLaMA.                                                         and converted each participant’s representation into a percentile
is_instructional (bool): True if the utterance is primarily giv-           score, yielding a reproducible estimate of overall skill that is well
    ing driving instructions or commands about what to do with             suited for large-scale analysis.
    the car, line, gaze, etc. Examples: “brake later here”, “look to the      To validate this data-driven skill estimate, we compared it to the
    apex”, “turn in earlier”.                                              coach’s independent assessments and found a strong positive cor-
is_feedback_positive (bool): True if the utterance contains pos-           relation (Spearman’s 𝜌 = 0.754, 𝑝 < 0.001), indicating substantial
    itive feedback related to actions (e.g., “good line”).                 agreement between the two. We nonetheless rely on the data-driven
is_feedback_negative (bool): True if the utterance contains neg-           skill estimate in our analysis as coach ratings may be biased and
    ative or corrective feedback; it can be gentle (e.g., “too early on    influenced by limited exposure to the participant.
    throttle”).                                                            Language Metrics: We analyzed coaching language using three
is_caution (bool): True if the utterance warns, asks to be careful,        primary metrics: feedback type, feedback amount, and language di-
    or regulates risk (e.g., “take it easy”).                              versity. Feedback type captures the functional role of each utterance,

CHI EA ’26, April 13–17, 2026, Barcelona, Spain                                                                                      Schrum et al.




    (a) Negative feedback                         (b) Positive feedback         (c) Encouragement                   (d) Cautionary feedback




 (e) Instructional feedback                       (f) Feedback amount         (g) Language diversity                  (h) Diversity change
Figure 2: Relationships between data-driven estimates of learner skill and coaching language characteristics. Top row: evaluative
feedback (positive and negative) and affective feedback (encouragement and caution). Bottom row: instructional feedback,
feedback amount, and language diversity.


distinguishing between instructional feedback that provides action-       As shown in Figs. 2a and 2b, this pattern is reflected in strong posi-
able guidance for future behavior, evaluative feedback that reflects      tive correlations between skill and both negative (𝜌 = .63, 𝑝 = .001)
on prior performance (positive or negative), and affective feedback       and positive (𝜌 = .61, 𝑝 = .002) feedback , suggesting that coaches
that regulates motivation, attention, or risk (e.g., encouragement        expect experienced drivers to already know what actions to take
and caution). Feedback amount was measured as the total number            and instead use language to refine execution.
of utterances per lap. Language diversity was quantified using the            In addition to this shift toward evaluation, more skilled dri-
type–token ratio, defined as the ratio of unique words to total words     vers also receive significantly more affective feedback compared
within a lap-level transcript.                                            to novices. As shown in Figs. 2c and 2d, both encouragement and
                                                                          cautionary feedback increase with skill (𝜌 = .77, 𝑝 < .001; 𝜌 = .56,
                                                                          𝑝 = .005), suggesting that as learners become more proficient,
5    Results
                                                                          coaching language increasingly focuses on maintaining optimal
In the following section, we conduct correlation analyses to in-          engagement and managing risk.
vestigate how language changes with initial learner skill. We use         Feedback Amount Decreases with Increasing Skill: Not only
Spearman’s rank-order correlation (𝜌) for all analyses. To account        does the type of feedback vary with skill, but the amount of feed-
for differences in driving speed and lap duration, all count-based        back also has a strong relationship with skill. As shown in Fig. 2f,
language metrics are normalized by the total number of utterances         novices tend to receive more feedback overall compared to more
per lap. Normalized metrics are then averaged across laps for each        advanced drivers (𝜌 = −.78, 𝑝 < .001), with the most novice driver
driver. We focus our analysis only on concurrent feedback - i.e.,         receiving nearly twice as much feedback as the most experienced
feedback provided by the coach during lap driving. We leave the           driver. This pattern suggests that coaches actively regulate how
analysis of between-lap feedback to future work.                          frequently they intervene, providing denser guidance for novices
Feedback Type Varies with Learner Skill: As skill increases,              while allowing advanced drivers greater autonomy. This finding
coaching shifts from action prescription to performance evaluation.       is in keeping with prior work in the expert reversal effect which
Novice drivers, who have limited intuition about which actions to         suggests that additional feedback may be harmful to experts by
take and when, primarily receive concrete instructional feedback          increasing cognitive load rather than supporting performance [15].
with the most novice learners receiving nearly double the percent-        Language Diversity Reflects Skill-Dependent Coaching Strate-
age of instructional feedback compared to the most experienced            gies: Despite providing less feedback overall to experienced drivers,
learner (Fig. 2e; 𝜌 = −.75, 𝑝 < .001). This pattern reflects a coaching   as shown in Fig. 2g, the diversity of the language that the coach uses
strategy focused on direct action guidance rather than performance        increases significantly with skill (𝜌 = .84, 𝑝 < .001), suggesting that
evaluation or risk management.                                            the coach may be communicating information in a more compact,
   As learners become more skilled, the coach increasingly shifts         expressive way. This pattern may also reflect the coach’s use of
away from prescriptive instruction toward evaluating the quality          more diverse language to convey increasingly complex concepts
of the learner’s actions. Specifically, we find that more skilled dri-    to advanced drivers, or the emergence of a richer shared language
vers receive significantly more evaluative feedback—utterances that       between experienced drivers and the coach, in which shorthand,
comment on performance rather than prescribing what to do next.

Skill Modulates Coaching Language in Embodied Motor Learning                                                   CHI EA ’26, April 13–17, 2026, Barcelona, Spain


domain-specific terminology, and varied expressions can be used          interaction may limit conclusions about longer-term adaptation or
effectively.                                                             learning effects.
Skill Modulates How Coaching Language Evolves Over Time:
In addition to summary metrics, we aim to analyze how skill may
inform the evolution of these metrics through repeated interactions.
To do this, we compute a line of best fit for a given metrics over the   References
set of laps in which the participant interacts with the coach and         [1] Andy Abraham and Dave Collins. 1998.                    Examining and Extend-
                                                                              ing Research in Coach Development.                 Quest 50, 1 (1998), 59–79.
investigate if this rate of change correlates with skill. We do not           arXiv:https://doi.org/10.1080/00336297.1998.10484264 doi:10.1080/00336297.1998.
observe skill-dependent differences in how feedback types change              10484264
over time, likely reflecting the relatively short interaction window      [2] Vincent Aleven, Elmar Stahl, Silke Schworm, Frank Fischer, and R. Wallace. 2003.
                                                                              Help Seeking and Help Design in Interactive Learning Environments. Review of
(<2 hours). In contrast, we find that language diversity continues            Educational Research 73 (3) (09 2003), 277–. doi:10.3102/00346543073003277
to diverge over time, increasing more rapidly for skilled drivers         [3] Robyn Carston. 1999. Herbert H. Clark, Using language. Cambridge: Cambridge
                                                                              University Press, 1996. Pp. xi+432. Journal of Linguistics 35 (03 1999), 167 – 222.
(𝜌 = .51, 𝑝 = .014) as shown in Figure 2h. This suggests that while           doi:10.1017/S0022226798217361
high-level coaching strategies may stabilize quickly, the shared          [4] William J Clancey. 1986. Intelligent Tutoring Systems: A Tutorial Survey. (1986).
language between coach and skilled learner continues to evolve,           [5] Ross Corbett, Mark Partington, Lisa Ryan, and Ed Cope. 2024. A systematic
                                                                              review of coach augmented verbal feedback during practice and competition
becoming richer and more expressive with repeated interaction.                in team sports. International Journal of Sports Science & Coaching 19, 2 (2024),
                                                                              864–881. doi:10.1177/17479541231218665
                                                                          [6] Jean Costa, Allison Morgan, Hiroshi Yasuda, Emily Sarah Sumner, Deepak
6    Conclusion and Design Implications                                       Gopinath, Sheryl Chau, Hieu Nguyen, Andrew Best, Guy Rosman, and Tiffany L.
                                                                              Chen. 2025. From Dashboards to Dialogue: Evaluating a Conversational AI
Our results demonstrate that adapting verbal feedback based on                Coach for Performance Driving Skill Development. In Proceedings of the 17th
learner skill is critical for enabling an AI coach to effectively mir-        International Conference on Automotive User Interfaces and Interactive Vehicular
ror the way a human coach interacts with learners of diverse skill            Applications (AutomotiveUI ’25). ACM. doi:10.1145/3744333.3747811
                                                                          [7] Christopher Cushion, Paul Ford, and Andrew Williams. 2012. Coach behaviours
levels. Specifically, AI coaches should be capable of shifting their          and practice structures in youth soccer: Implications for talent development.
feedback from concrete, instructional guidance toward richer, more            Journal of sports sciences 30 (09 2012). doi:10.1080/02640414.2012.721930
evaluative language as learner skill increases. Whereas novices ben-      [8] Andreas Göldi, Roman Rietsche, and Lyle Ungar. 2025. Efficient Management of
                                                                              LLM-Based Coaching Agents’ Reasoning While Maintaining Interaction Qual-
efit from frequent, explicit instructions, more experienced learners          ity and Speed. In Proceedings of the 2025 CHI Conference on Human Factors in
appear to expect more diverse feedback that supports performance              Computing Systems. 1–18.
                                                                          [9] Deepak Gopinath, Xiongyi Cui, Jonathan DeCastro, Emily Sumner, Jean Costa,
refinement rather than step-by-step direction.                                Hiroshi Yasuda, Allison Morgan, Laporsha Dees, Sheryl Chau, John Leonard,
   In practice, this suggests that an AI driving coach should dy-             et al. 2025. Computational teaching for driving via multi-task imitation learning.
namically regulate both feedback density and linguistic form based            In 2025 IEEE International Conference on Robotics and Automation (ICRA). IEEE,
                                                                              7019–7027.
on an inferred skill estimate. For example, a novice might receive       [10] Pamela J Hinds. 1999. The curse of expertise: The effects of expertise and debiasing
directive prompts such as “brake now” or “turn in earlier,” while a           methods on prediction of novice performance. Journal of Experimental Psychology:
higher-skilled driver might instead hear, “you committed early to             Applied 5, 2 (1999), 205–221.
                                                                         [11] Zhimin Hou, Cunjun Yu, David Hsu, and Haoyong Yu. 2023. TeachingBot: Robot
the apex on that last turn.” Beyond feedback frequency, the coach             Teacher for Human Handwriting. arXiv preprint arXiv:2309.11848 (2023).
should also adjust abstraction and language diversity, selecting         [12] et al. Huang. 2025. Are Prompts All You Need? Evaluating Prompt-based Large
                                                                              Language Models Across Classification Tasks. Empirical Software Engineering
more expressive or domain-specific phrasing as shared expertise               Journal (2025). doi:10.1007/s00766-025-00451-8 Benchmarking prompt-based
develops.                                                                     large language models (zero- and few-shot) on multiple classification tasks show-
   By quantitatively characterizing how human coaching language               ing competitive performance.
                                                                         [13] Chutian Jiang, Yinan Fan, Junan Xie, Emily Kuang, Baichuan Feng, Kaihao Zhang,
varies with skill, our work provides empirical guidance for design-           and Mingming Fan. 2025. Designing LLM-Powered Multimodal Instructions to
ing AI systems that adapt not only the content of feedback, but               Support Rich Hands-on Skills Remote Learning: A Case Study with Massage
also its timing, density, and linguistic structure in embodied, time-         Instructors and Learners. In Proceedings of the 2025 CHI Conference on Human
                                                                              Factors in Computing Systems. 1–17.
critical domains.                                                        [14] Just Track It. 2026. Run Groups Explained. https://justtrackit.net/home/run-
                                                                              groups/. Accessed: 2025-10-12.
                                                                         [15] Slava Kalyuga, Paul Ayres, Paul Chandler, and John Sweller. 2003. The exper-
7    Limitations                                                              tise reversal effect. Educational Psychologist 38, 1 (2003), 23–31. doi:10.1207/
                                                                              S15326985EP3801_4
Our study is limited by the fact that data was collected from a sin-     [16] Robert J. Mason, Damian Farrow, and John A. C. Hattie. 2020. Sports coaches’
gle coach. While this allowed us to control for individual coaching           knowledge and beliefs about the provision, reception, and evaluation of verbal
style, future work should examine whether these patterns general-             feedback. Frontiers in Psychology 11 (2020), 571552. doi:10.3389/fpsyg.2020.571552
                                                                         [17] Meta AI. 2024. The LLaMA 3 Herd of Models. arXiv preprint arXiv:2407.21783
ize across multiple coaches. Importantly, the computational pipeline          (2024).
used here (automatic transcription, LLM-assisted functional label-       [18] Emma Petancevski, Joshua Inns, Job Fransen, and Franco Impellizzeri. 2022. The
ing, and telemetry-based skill estimation) is fully scalable and can          effect of augmented feedback on the performance and learning of gross motor
                                                                              and sport-specific skills: A systematic review. Psychology of Sport and Exercise 63
be applied to larger multi-coach and multi-domain datasets.                   (08 2022), 102277. doi:10.1016/j.psychsport.2022.102277
   Additionally, our investigation focused on the domain of HPD.         [19] Alan W. Salmoni, Richard A. Schmidt, and Charles B. Walter. 1984. Knowledge
                                                                              of results and motor learning: a review and critical reappraisal. Psychological
Although this domain provides a useful testbed for studying em-               bulletin 95 3 (1984), 355–86. https://api.semanticscholar.org/CorpusID:7626089
bodied, time-critical coaching, other motor domains may produce          [20] Mariah Schrum, Allison Morgan, Deepak Gopinath, Jean Costa, Emily Sumner,
different language–skill relationships. Extending this analysis to            Guy Rosman, and Tiffany Chen. 2025. A Data-Driven Framework for Skill
                                                                              Representation. In Proceedings of the 2025 ACM/IEEE International Conference on
additional embodied tasks will be an important direction for fu-              Human-Robot Interaction (HRI). https://leap-hri.github.io/docs/LEAP-HRI_2025_
ture work. Finally, the relatively short duration of each coaching            paper_2.pdf LEAP-HRI Workshop.

CHI EA ’26, April 13–17, 2026, Barcelona, Spain                                                                                                                    Schrum et al.


[21] Mariah L. Schrum, Erin Hedlund-Botti, and Matthew Gombolay. 2023. Reciprocal          [26] John Sweller, Paul Ayres, Slava Kalyuga, and Paul Chandler. 2011. The Expertise
     MIND MELD: Improving Learning From Demonstration via Personalized, Recip-                  Reversal Effect. Faculty of Education - Papers 38 (02 2011). doi:10.1007/978-1-
     rocal Teaching. In Proceedings of the 6th Conference on Robot Learning (Proceedings        4419-8126-4_12
     of Machine Learning Research, Vol. 205), Karen Liu, Dana Kulic, and Jeff Ichnowski    [27] Kurt Vanlehn. 2011. The Relative Effectiveness of Human Tutoring, Intelligent
     (Eds.). PMLR, 956–966. https://proceedings.mlr.press/v205/schrum23a.html                   Tutoring Systems, and Other Tutoring Systems. Educational Psychologist 46 (10
[22] David Sherwood. 1988. Effect of Bandwidth Knowledge of Results on Movement                 2011), 197–221. doi:10.1080/00461520.2011.611369
     Consistency. Perceptual and Motor Skills 66 (05 1988), 535–542. doi:10.2466/pms.      [28] Yuqi Wang, Wei Wang, Qi Chen, Kaizhu Huang, Anh Nguyen, and Suparna De.
     1988.66.2.535                                                                              2023. Prompt-based Zero-shot Text Classification with Conceptual Knowledge.
[23] Megha Srivastava, Erdem Biyik, Suvir Mirchandani, Noah D. Goodman, and                     In Proceedings of the 61st Annual Meeting of the Association for Computational
     Dorsa Sadigh. 2022. Assistive Teaching of Motor Control Tasks to Humans. In                Linguistics: Student Research Workshop. https://aclanthology.org/2023.acl-srw.4/
     Advances in Neural Information Processing Systems, Vol. 35.                                Shows that prompt-based methods enable large language models to perform
[24] Megha Srivastava, Reihaneh Iranmanesh, Yuchen Cui, Deepak Gopinath,                        zero-shot text classification across sentiment and topic tasks.
     Emily Sarah Sumner, Andrew Silva, Laporsha Dees, Guy Rosman, and Dorsa                [29] Beverly Woolf. 2009. Building Intelligent Interactive Tutors. doi:10.1016/B978-0-
     Sadigh. 2025. Shared Autonomy for Proximal Teaching. arXiv preprint                        12-373594-2.X0001-9
     arXiv:2502.19899 (2025).                                                              [30] Gabriele Wulf. 2007. Attention and motor skill learning. Human Movement
[25] John Sweller, Paul Ayres, and Slava Kalyuga. 2011. Cognitive Load Theory.                  Science 26, 4 (2007), 593–610.
     Springer.
