<!-- source: library/preprints/arXiv/2026/2026 - TactiPlay Multi-Granularity Tactical Parsing and Video-Anchored Match Review for Amateur Badminton Players - Chen et al.pdf -->
<!-- item: https://arxiv.org/abs/2607.27125 -->
<!-- authors: Qiaoyi Chen, Yuheng Liu, Xinzhuang Xiong, Junze Li, Hongyi Tang, Xinyi Zhang, Qingyu Guo, Xiaojuan Ma -->
<!-- machine conversion from the stored PDF via pdftotext, 2026-12-29; equations, tables and figures are NOT preserved - consult the PDF for those -->

# TactiPlay: Multi-Granularity Tactical Parsing and Video-Anchored Match Review for Amateur Badminton Players

                                         TactiPlay: Multi-Granularity Tactical Parsing and Video-Anchored
                                                  Match Review for Amateur Badminton Players
                                                            Qiaoyi Chen                                  Yuheng Liu                               Xinzhuang Xiong
                                                  qchench@connect.ust.hk                        liuyh357@mail2.sysu.edu.cn                    u3584577@connect.hku.hk
                                             The Hong Kong University of Science                   Sun Yat-sen University                    The University of Hong Kong
                                                      and Technology                             Zhuhai, Guangdong, China                         Hong Kong, China
                                                     Hong Kong, China

                                                                  Junze Li                             Hongyi Tang                                    Xinyi Zhang
                                                  junze.li@connect.ust.hk                        hongytang@polyu.edu.hk                          xzhangfz@cse.ust.hk
                                             The Hong Kong University of Science                The Hong Kong Polytechnic                 The Hong Kong University of Science
                                                      and Technology                                    University                                 and Technology
                                                     Hong Kong, China                               Hong Kong, China                              Hong Kong, China

                                                                                 Qingyu Guo                                     Xiaojuan Ma
                                                                           qingyu.guo@connect.ust.hk                      mxj@cse.ust.hk
arXiv:2607.27125v1 [cs.HC] 29 Jul 2026




                                                                       The Hong Kong University of Science       The Hong Kong University of Science
                                                                                and Technology                            and Technology
                                                                               Hong Kong, China                          Hong Kong, China

                                         Abstract                                                                 When done effectively, retrospective review helps players identify
                                         Amateur badminton players increasingly record matches, yet exist-        weaknesses, recognize missed opportunities, and track progress
                                         ing tools provide only aggregate statistics or generic summaries,        [55]. Yet unlike elite athletes, who benefit from professional coach-
                                         leaving most unable to extract tactical insights without expert guid-    ing and structured review workflows [13, 68, 78, 79], amateurs
                                         ance. A formative study (N=8) reveals the need for multi-granularity,    typically lack an analytical framework. Many cannot spot subtle
                                         video-anchored tactical analysis centered on rallies. We derive a        factors such as positioning inefficiencies, momentum shifts, or poor
                                         taxonomy of performance issues from national-level athletes’ an-         shot selection, and end up rewatching full matches without deriving
                                         notations and present TactiPlay, an interactive system that instan-      actionable insights [41, 85].
                                         tiates an expert-taxonomy-guided, rally-level, video-anchored re-           Current AI-powered tools for amateurs, such as Shanyu AI2 ,
                                         view workflow. The system’s analytical pipeline organizes match          focus on aggregate statistics [31, 71] or general tips on stroke exe-
                                         events into taxonomy-grounded feedback, while its interface links        cution [43]. They seldom deliver event-level tactical reasoning, for
                                         structured reports to rally summaries, video evidence, and court         instance, articulating how slow recovery led to positional disad-
                                         visualizations. A within-subjects study (N=16) shows that TactiPlay      vantage and eventual point loss. Such causal reasoning is central
                                         elicits more frequent, concrete, actionable, and appropriate reflec-     to professional coaching [46, 54] but remains inaccessible to am-
                                         tions than a report-and-statistics baseline. These findings show         ateurs in existing systems. Bridging this gap requires structured,
                                         how organizing reviewed match evidence into a taxonomy-guided,           coach-informed systems that translate video-derived events into
                                         video-linked workflow can support amateur players’ tactical reflec-      multi-level tactical narratives comprehensible to non-expert users.
                                         tion.                                                                       Two intertwined challenges arise. The first is analytical: com-
                                                                                                                  puter vision can detect rallies, strokes, trajectories, and player po-
                                         CCS Concepts                                                             sitions in racket sports [12, 14, 31, 32, 42, 62, 63, 65, 69], but these
                                                                                                                  low-level events do not by themselves provide a structure for tac-
                                         • Human-centered computing → Interactive systems and
                                                                                                                  tical reflection. A review workflow must organize events across
                                         tools; Human computer interaction (HCI); HCI design and evaluation
                                                                                                                  strokes, tactical sequences, and rallies, map them to coach-informed
                                         methods; • Computing methodologies → Artificial intelligence.
                                                                                                                  issue categories, and preserve links to inspectable evidence. Recent
                                                                                                                  work explores LLMs for sensor-to-feedback translation [8, 84] and
                                         Keywords
                                                                                                                  VLMs for hierarchical action assessment [77], but how to organize
                                         Sports Analytics; Racket Sports; Tactical Awareness; Video-Based         their outputs into an evidence-linked tactical review workflow re-
                                         Review                                                                   mains open. The second challenge is interaction design: structured
                                                                                                                  feedback alone is insufficient. Players must be able to explore across
                                         1    Introduction                                                        granularities, from individual strokes through tactical sequences
                                         Personal cameras and venue-installed recording services1 now let         to entire rallies, with each observation grounded in concrete video
                                         amateur badminton players capture and revisit their matches [29].        evidence [24, 57].
                                         1 https://haoqiuwa.com                                                   2 https://coachai.net

                                                                                                                                             Chen et al.


   We address both challenges through an expert-taxonomy-guided,        2.2      Video-Based Analysis in Racket Sports
rally-level, video-anchored review workflow. A formative study          Video analysis and performance indicators support technical di-
with eight amateur badminton players informed the post-match            agnosis and tactical optimization across racket sports [33, 39, 49].
review requirements, and annotations from national-level players        Professional systems such as Hawk-Eye track ball trajectories and
provided the performance-issue taxonomy. We instantiated the            landing points for in-depth match analysis [18]. Computer vision
workflow in TactiPlay through an operational analysis pipeline          now automates court detection [42], player pose estimation [14, 69],
and an interactive interface for multi-granularity exploration of       shuttle tracking [12, 32, 62], stroke classification [61, 67, 83], and
match evidence. A within-subjects study with 16 amateur players         rally segmentation [59]. Datasets such as ShuttleSet [72] and rally
compared this integrated workflow against a report-and-statistics       outcome prediction models [64] enable higher-level tactical infer-
baseline; both conditions used match packages prepared with the         ence, while visualization tools like CoachAI [30] and Sporthesia
same upstream event-detection pipeline, input schema, and manual-       [85] present these analyses through dashboards and in-video over-
verification protocol, and both report generators used GPT-4.1. This    lays. Closest to our setting, VIRD provides immersive 3D analysis
work contributes:                                                       in VR across match, rally, and shot levels for high-performance
                                                                        badminton coaches and players [40]. In contrast, TactiPlay studies
     • A formative study (N=8) identifying design requirements          an accessible 2D post-match workflow for amateurs, organizing
       for multi-granularity, video-anchored tactical review, to-       feedback with an expert-derived issue taxonomy and linking it to
       gether with an expert-derived taxonomy of performance            source video.
       issues grounded in national-level athletes’ annotations.            Several commercial tools target amateur players directly. In bad-
     • An expert-taxonomy-guided review workflow, instantiated          minton, Shanyu AI3 provides automated recording with static sum-
       in TactiPlay through an analytical pipeline and an interface     mary reports, and Yuji4 focuses on swing recording and form cor-
       that connects structured reports, rally-level explanations,      rection. CoachBuddy.ai5 takes a hardware-driven approach, using
       match video, and court visualizations.                           IoT-controlled shuttle-launching machines to simulate match ral-
     • Empirical findings (N=16) showing that the integrated work-      lies and AI-driven opponents. In tennis, SwingVision6 provides
       flow elicits more frequent, concrete, actionable, and appro-     on-device line calling, shot tracking, and statistical summaries.
       priate reflections than a report-and-statistics baseline in a    Across these tools, feedback commonly takes the form of aggregate
       study using reviewed stroke-level and rally-level labels.        statistics, generic summaries, or drill support; direct links from a
                                                                        specific issue to the relevant match evidence and multi-granularity
                                                                        tactical exploration remain limited.
2 Related Work                                                             Wearable-based systems take a complementary approach. Bad-
2.1 Awareness and Reflective Learning in Sports                         minSense [11] uses smartwatch vibration signals to classify strokes,
                                                                        predict stroke quality, and estimate shuttle impact location, but
    Pedagogy
                                                                        does not address rally-level tactical analysis. More recently, LLMs
Match awareness, the ability to perceive game situations, evaluate      and VLMs have been explored for translating low-level data into
options, and select appropriate actions, is a central goal in sports    coaching feedback. BoxingPro [84] fuses wearable IMU data with
pedagogy [5]. Game-centered approaches such as Teaching Games           LLMs to generate boxing coaching through structured prompts.
for Understanding (TGfU) foreground the cognitive skills of when        Iterative prompt engineering has been applied to LLM-based ath-
and why to apply techniques, not merely their physical execu-           letic coaching [8]. HieroAction [77] decomposes action assessment
tion [9, 15, 56]. Reflective learning drives this awareness: coaches    into hierarchical VLM-based sub-action reasoning. Together, these
and athletes use systematic video analysis and guided review to         works show how low-level signals can support automated analysis
strengthen tactical understanding [1, 19, 23, 24, 45, 52].              or generated feedback, but they focus primarily on individual ac-
   Schön distinguishes reflection during performance from system-       tions. They do not address how an amateur player can move across
atic review afterward [58]. He terms these modes reflection-in-action   strokes, tactical sequences, and rallies while inspecting taxonomy-
and reflection-on-action, respectively. Post-match review operates      guided feedback against the corresponding match evidence.
in the latter mode: players revisit recordings, reframe their under-
standing, compare observable decisions with rally outcomes, and
                                                                        2.3      Evidence-Grounded and Interactive
extract actionable insights. The value lies not in mere replay but
in connecting observed events to underlying causes and potential                 Feedback Systems
alternatives [22].                                                      Effective feedback requires evidence anchoring and active explo-
   A gap persists between professional and amateur access to these      ration. Video-anchored feedback can improve understanding and
practices. Professionals rely on advanced coaching systems and          memory, particularly for amateurs who need to inspect concrete ev-
structured workflows for deep tactical insight [13, 68, 78, 79]. Ama-   idence [39, 60, 81]. Interactive review similarly moves users beyond
teurs, by contrast, review performances without analytical frame-       passive report consumption [4, 24].
works and struggle to identify subtle patterns such as positioning
inefficiencies and momentum shifts [41, 70]. Without structured
                                                                        3 https://coachai.net
guidance, their reflection remains informal and yields few action-      4 https://apps.apple.com/us/app/yuji-badminton-smash-helper/id6483210189
able takeaways [45, 85]. TactiPlay targets this gap by scaffolding      5 https://coachbuddy.ai

reflection-on-action for amateur players.                               6 https://www.swingvision.com

TactiPlay: Multi-Granularity Tactical Parsing and Video-Anchored Match Review for Amateur Badminton Players


   YouMove uses augmented-reality mirrors for guided movement                                  connecting local technical and tactical problems to why a rally was
comparison [2], TacticFlow visualizes tactical progressions for post-                          won or lost. These requirements guided the design of TactiPlay; the
match reflection [79], and the R2C2 model demonstrates that struc-                             following sections describe how they were operationalized in the
tured, dialogic reflection improves feedback acceptance [57]. Gen-                             review workflow.
erative AI coaches that produce natural-language advice represent
an emerging direction, though reliability concerns persist [34]. To-                           3.2     Expert Annotation and Taxonomy
gether, these systems show the value of linking feedback to visible                                    Construction
performance and allowing users to interrogate it. However, they do
                                                                                               To ground model-generated feedback in professional expertise,
not establish how to combine taxonomy-guided natural-language
                                                                                               three national-level badminton players (each with >10 years of
feedback, multi-granularity match structure, and direct video veri-
                                                                                               competitive experience and coaching involvement) annotated seven
fication in an amateur post-match workflow.
                                                                                               amateur match videos (∼8 min each, fixed rear-court viewpoint,
                                                                                               players rated Level 2–4). The experts provided free-form, stroke-
3     Needfinding and Analytical Pipeline                                                      by-stroke commentary focusing on technical execution and tactical
This section describes the empirical and analytical foundations of                             awareness, tracing how the preceding two shots influenced the
TactiPlay in four steps: a formative study to identify design require-                         current action. This produced 304 annotated issues (∼43 per video).
ments (Section 3.1), expert annotation to derive a performance-issue                              Two researchers applied open coding to these annotations, it-
taxonomy (Section 3.2), an operational detection pipeline for ex-                              eratively resolving discrepancies to produce a hierarchical taxon-
tracting match events (Section 3.3.1), and a VLM/LLM-driven stage                              omy (Figure 1) with three domains: Technical Execution, Positioning
that maps those events onto the taxonomy to generate structured                                and Recovery, and Tactical Choices, each with sub-problem descrip-
feedback (Section 3.3.2). The detector components provide event                                tors. This taxonomy provides the structured reference for model-
inputs for the review workflow; our contribution centers on how                                generated feedback.
the workflow organizes and links these inputs for reflection.
                                                                                               3.3     Video-to-Report Analysis Pipeline
3.1      Formative Study                                                                       We developed an operational two-stage pipeline that prepares struc-
We focus on singles matches, the most common recreational format,                              tured inputs for the interface (Figure 2). The detection stage ex-
which allows clearer attribution of tactical choices to individual                             tracts match events, including rallies, player positions, and classified
players. We conducted semi-structured interviews (IRB-approved,                                strokes. The analysis and aggregation stage maps these events to
∼30 min each) with eight amateur players recruited from a univer-                              the expert-informed taxonomy and consolidates them into topic
sity badminton club. Participants self-reported Level 2–4 on the                               categories and rally-level summaries.
BadmintonCN nine-level scale7 (distribution: 2, 2, 2.5, 3, 3, 3.5, 4, 4),
placing them at the novice-to-lower-intermediate range: they pos-                              3.3.1 Stage 1: Match Event Detection. In this stage, raw match
sessed basic stroke techniques, played at least weekly, but lacked                             videos, captured from a monocular fixed high-angle broadcast view,
systematic tactical coaching. Throughout this paper, amateur refers                            are processed into structured rally and stroke events that serve as
to such recreational-to-lower-intermediate players, as distinct from                           input to the feedback generation pipeline (Figure 2).
competitive club players or professionals.                                                        Rally segmentation. We segment matches into individual ral-
   Interviews explored participants’ existing reflection practices,                            lies using the Doubao-seed-1.6 VLM10 . The video is divided into one-
the performance aspects they attended to, their assessments of                                 minute segments at 1 fps; the VLM identifies rally boundaries, win-
tools such as Yuji8 and Shanyu AI9 , and desired features for an                               ners, and win reasons. Overlapping clips handle boundary cases. On
ideal review system. Two authors open-coded the interview notes                                109 test rallies, segmentation accuracy was 75%, with winner/win-
and transcripts, compared the codes, and resolved discrepancies                                reason accuracy of 68% on successfully segmented rallies.
through discussion before consolidating four recurring themes.                                    Court mapping and player localization. Court boundaries
Table 1 separates each theme from its supporting interview finding                             are detected via MonoTrack’s graph-based optimization [42]. Player
and shows the design requirement or requirements it informed.                                  positions are estimated using a top-down HRNet model [14, 69]
   Together, these themes yielded three design requirements. DR1:                              and projected onto a standardized court plane via homography
Feedback linked to concrete match footage. Each identified is-                                 mapping of ankle midpoints.
sue should be tied to the relevant moment or short action sequence                                Shuttle tracking and stroke detection. Shuttlecock trajec-
in the player’s own match video. DR2: Tactical awareness, not                                  tories are tracked using the WASB model [65]. Hitting events are
just stroke execution. Feedback should address follow-up actions,                              detected by a geometry-based algorithm that identifies peaks in
shot choices, missed attacking opportunities, and ineffective shot                             vertical position, velocity changes, and trajectory turns [31, 63]
combinations as they unfold in context. DR3: Rally-level out-                                  (precision 0.71, recall 0.72 on 564 hits).
comes as entry points. Feedback should summarize decisive ter-                                    Stroke classification. Based on expert recommendations, shots
minal strokes and visualize both players’ positions at key moments,                            are categorized into 9 types (clear, smash, drop, drive, rush, push,
                                                                                               lob, net shot, cross-court net shot) plus 2 serve types. The VLM
7 Level 1 = beginner, Level 9 = retired national-team player. See https://k.sina.cn/article_   classifies shot type and handside from 11-frame windows centered
6434271872_17f833280001004qof.html.
8 https://apps.apple.com/us/app/yuji-badminton-smash-helper/id6483210189                       10 https://console.volcengine.com/ark/region:ark+cn-beijing/model/detail?Id=
9 https://coachai.net                                                                          doubao-seed-1-6

                                                                                                                                                                                   Chen et al.


                   Table 1: Four formative themes, the interview findings that define them, and their links to DR1–DR3.

  Formative theme                                       Supporting interview finding                                                                       Linked requirement(s)
  Vague impressions without a                           Players often relied on broad post-match impressions rather than a structured                     DR1
  structured reflection framework                       way to examine causes; aggregate summaries alone did not help them connect                        Video-linked evidence
                                                        those impressions to specific moments in their own footage.
  Need for feedback grounded in                         Players wanted each identified issue tied to observable match evidence. Execution                 DR1, DR2
  concrete video evidence                               problems could be inspected at a single stroke, whereas positioning or recovery                   Video-linked evidence;
                                                        problems required the surrounding action–response–consequence sequence to                         tactical context
                                                        interpret the play in tactical context.
  Limits of stroke-only feedback for                    A technically acceptable stroke could still lead to an ineffective follow-up or                   DR2
  tactical interpretation                               reflect an inappropriate shot choice; stroke-focused tools also missed attacking                  Tactical context
                                                        opportunities and ineffective combinations.
  Rally as the natural unit of                          Players treated rally outcomes as natural starting points and wanted to trace wins                 DR3
  reflection                                            and losses to decisive terminal strokes and both players’ positions at key                         Rally-level entry
                                                        moments.


   Technical Execution                                                      Positioning and Recovery                                        Tactical Choices
   Stroke quality and reliability                                           Movement and readiness                                          Shot selection and decision-making


   1   Insufficient depth to reach the baseline                             1   Slow recovery                                               1   Missed open space
       Clear lands short in mid-court, allowing opponent to jump and            Jogs back slowly after clear, still out of position when        Failing to play into the opponent's wide
       smash from an attacking position.                                        opponent smashes.                                               backhand corner when it is left
                                                                                                                                                unguarded.
   2   Insufficient width to reach the sideline                             2   Slow first step
       Cross-court drop lacks diagonal angle, landing near center instead       Hesitating before moving to cover a drop shot, arriving     2   Poor shot-type choice
       of stretching opponent to the sideline.                                  too late to take it at a high contact point.                    Plays soft drop instead of smash when
                                                                                                                                                opponent is off-balance deep in rear court.
   3   Excessive net height                                                 3   Recovery pattern harms timing
       A net shot that passes well above the tape, making it easy for the       Takes roundabout path to rear corner instead of diagonal,   3   Reactive play without a plan
       opponent to kill at the net.                                             wasting steps and time.                                         Simply lifts to mid-court without
                                                                                                                                                variation, giving opponent easy chance to
                                                                                                                                                attack.
   4   Excessive net distance                                               4   Insufficient recentering
       Net shot bouncing 30-40 cm from tape is not tight, enabling              Steps back only halfway after net shot, stays off-center,
       opponent to push or kill.                                                forehand side exposed.                                      4   Likely misjudgment of out ball
                                                                                                                                                Intercepts clear already drifting long,
                                                                                                                                                unnecessarily continuing the rally.
   5   Stroke pace too slow                                                 5   Overcommitted positioning
       Slow drop shot gives opponent time to arrive early and counter at        Steps too far forward anticipating net shot, leaves rear
       the net.                                                                 court open for lift.

   6   Unforced net error                                                   6   Inadequate readiness
       Attempting a net shot that drops directly into the net without any       Lowers racket and stands flat-footed after smashing,
       pressure from the opponent.                                              unprepared for opponent's block.

   7   Unforced out error
       Lift drifts wide or clear sails long beyond lines, even without
       pressure.



Figure 1: Expert-derived taxonomy of amateur badminton performance issues. Open coding of 304 annotations from national-
level players produced three domains with 17 sub-problem descriptors and their operational definitions.


on each hit; however, classification accuracy was insufficient and                                   took approximately 25 minutes per 8-minute match after expert
required manual correction. Hitter identification (based on shuttle-                                 alignment, example review, and schema training. Trajectory and
arm distance) achieved 77.9% accuracy.                                                               player-position traces were not manually reviewed. The reported
   The resulting structured event table records, for each frame:                                     detection metrics therefore motivate this verification step and limit
rally ID, both players’ court positions and zones; for each stroke:                                  claims about autonomous raw-video processing.
hitter, handside, shot type; and for each rally ending: winner and                                      Different upstream errors affect different parts of the review
win reason. For the user study, a trained annotator with Level-3                                     workflow. Rally-boundary and outcome errors most directly affect
badminton proficiency verified and corrected, when necessary, the                                    the Losing Patterns and Winning Patterns reports and the Rally
downstream stroke-level and rally-level labels, including stroke                                     Explainer. Hit-detection, shot-type, and hitter-identification errors
classifications, rally outcomes, and dependent labels. This review                                   affect stroke-level and tactical-chunk diagnoses. Trajectory and

TactiPlay: Multi-Granularity Tactical Parsing and Video-Anchored Match Review for Amateur Badminton Players




Figure 2: Two-stage computational pipeline that organizes match video into structured events and taxonomy-guided feedback.


player-position errors, which were not manually reviewed for the                      together with the rally outcome. In this process, we jointly con-
study, affect heatmaps and coordinate-level evidence. These depen-                    sider both the tactic-level issues corresponding to the three-stroke
dencies make fully autonomous use and lower-burden verification                       window itself and the stroke-level issues identified within each of its
important directions for future work.                                                 constituent shots. From the loser’s perspective, these issues are used
                                                                                      to generate candidate explanations for the rally loss and targeted
3.3.2 Stage 2: Issue Analysis and Aggregation. We first obtain                        coaching suggestions. From the winner’s perspective, the same evi-
the feature-augmented stroke sequence and the associated player                       dence is used to describe how the opponent’s observable problems
positions mapped onto the singles court plane (Section 3.3.1), which                  may have created the winning condition, while also pointing out
serve as the lowest level of analysis for each rally segment. How-                    any potential imperfections on the winner’s side. All issues are
ever, individual strokes are often too atomic to capture meaningful                   merged without distinguishing descriptor categories, and aggre-
tactical patterns. To address this, we segment each rally into tactical               gated once from the loser’s perspective and once from the winner’s
units, including prefix tactics (one or two opening strokes), three-                  perspective. We then cluster these aggregated issues into represen-
stroke tactical chunks, and terminal tactics (win or loss). This design               tative subtopics, which summarize common losing and winning
follows prior analyses in racket sports, which identify three-shot                    patterns at the end of rallies and form the basis of Topic 1: Losing
subsequences as the minimal tactical unit [28, 70]. Three consecu-                    Patterns (Terminal) and Topic 2: Winning Patterns (Terminal)
tive strokes form an observable action–response–outcome pattern                       in Section 4.1.
and thus provide a suitable granularity for tactical analysis.                           Non-terminal tactics. Beyond the terminal segments, we also
   We used GPT-4.1 as a vision-language model to support multi-                       analyze non-terminal tactics to capture how issues accumulate
ple analysis tasks in this stage. For issue generation, each prompt                   throughout the course of a rally. These intermediate chunks are
receives both visual and structured input: an annotated hit-frame                     process-oriented: instead of being tied directly to rally outcomes,
image showing player skeletons and color-coded shuttle trajecto-                      they reveal recurring weaknesses such as repeated execution flaws,
ries (distinguishing incoming and outgoing paths), together with                      unstable recovery patterns, or consistently reactive shot choices.
the detected event features (stroke types, player positions, shuttle                  Here, issues are first grouped by descriptor categories (technical
coordinates) and the taxonomy descriptors as a reference frame.                       execution, positioning and recovery, and tactical choices), and then
The model outputs JSON-formatted issues tagged with category,                         aggregated across chunks to reveal systematic weaknesses that
descriptor, and evidence grounded in court coordinates. Specifically,                 unfold during the rally process. To further organize these recurring
the model (1) generates issues at both stroke and tactic levels, (2)                  problems into coherent patterns, we apply clustering on the ag-
produces rally-level summaries, and (3) clusters scattered issues                     gregated issues to derive fine-grained subtopics. These subtopics
into coherent subtopics and associates them with relevant rally                       capture recurring tactical awareness and technical execution prob-
segments.                                                                             lems, and serve as the foundation for Topic 3: Tactical Awareness
   Building on these tactical units, we adopt a hierarchical descrip-                 Issues (Non-Terminal) and Topic 4: Technical Execution Is-
tor scheme that also aligns with our taxonomy introduced in Sec-                      sues (Non-Terminal) in Section 4.1.
tion 3.2. At the stroke level, descriptors capture Technical Execu-                      Rally-level summarization. Finally, we synthesize the out-
tion problems (Figure 1), since execution quality is attributable to                  puts of all analysis units within a rally, including prefix tactics
a single shot. At the tactic level, descriptors capture Positioning                   (one or two opening strokes), three-stroke tactical chunks, termi-
and Recovery and Tactical Choices (Figure 1), which emerge more                       nal tactics (win or loss), and stroke-level analyses, into a concise
meaningfully when analyzed within and across short sequences.                         textual summary. This summary distills the key problems, tactical
Following this scheme, we output all detected issues with their cat-                  developments, and decisive moments of the rally into an accessible
egory, descriptor, concise evidence grounded in court coordinates                     narrative form. It serves as the basis of the Rally Explainer panel
or discrete areas, and actionable suggestions for improvement.                        (Figure 3-C) described in Section 4.2. It provides players with an
   Terminal tactics. We treat the final part of a rally as a terminal                 at-a-glance account of what happened in each rally before they
tactic, defined as its last three strokes (or fewer if the rally ended
earlier). Unlike regular chunks, terminal tactics must be interpreted

                                                                                                                                    Chen et al.




Figure 3: The TactiPlay interface. (A) Rally metadata and match progress. (B) Color-coded rally timeline (green = win, red = loss).
(C) Rally Explainer with auto-generated textual summary. (D) Dynamic court heatmap showing striker (×) and receiver (◦)
positions. (E) Structured feedback report with four topics: Losing Patterns (E1), Winning Patterns (E2), Tactical Awareness
Issues (E3), and Technical Execution Issues (E4). (F) Subtopic cards: expanded (F1) with problem description, improvement
advice, and linked video segments; collapsed (F2) showing title and frequency-based star rating.


explore more detailed issue categories and feedback in subsequent       Awareness Issues (E3) surfaces decision-making problems such as
panels.                                                                 missed opportunities, and Technical Execution Issues (E4) pinpoints
   In summary, the pipeline organizes detected strokes, positions,      execution flaws that accumulate over time. This separation of tacti-
and trajectories into tactical chunks, taxonomy-grounded issues,        cal and technical dimensions addresses DR2.
rally summaries, and cross-rally clusters. These outputs feed the          Each topic is decomposed into subtopics, recurring patterns ob-
interactive modules described next.                                     tained by clustering aggregated issues (Section 3.3.2), presented in
                                                                        descending frequency. Subtopic cards display a problem description
4     TactiPlay: System Overview                                        with improvement suggestions, or for Topic 2, successful strategies
                                                                        with refinement notes, together with all associated video segments.
TactiPlay is a video-based post-match review system for amateur
                                                                        Pressing the play button replays the corresponding snippet, ground-
badminton players. Building on the design requirements from our
                                                                        ing every piece of feedback in observable performance (DR1).
formative study (Section 3.1), it integrates three modules: struc-
tured feedback reports that organize analyses into taxonomy-
grounded topics linked to video evidence (DR1, DR2; Figure 3-E);        4.2    Rally-Centered Review (DR3)
rally-centered review that treats rallies as the natural unit of        A segmented timeline (Figure 3-B) divides the match into rallies
reflection, distinguishing outcome-oriented from process-oriented       color-coded by outcome. Selecting a rally opens synchronized video
analyses (DR3; Figure 3-A–D); and dynamic court visualizations          playback with contextual metadata: rally ID, score, outcome, du-
that project player positions and stroke contexts onto a standard-      ration, and stroke count. Beneath the video, the Rally Explainer
ized court synchronized with video playback (Figure 3-D). Together,     (Figure 3-C) provides an auto-generated summary describing the
these modules transform match events into structured narratives         rally’s flow, momentum shifts, and terminal cause, enabling players
that help players understand what happened, which observable            to grasp what happened without replaying every stroke. These ele-
patterns contributed to the outcome, and how to improve.                ments operationalize rallies as the natural unit of reflection (DR3).

4.1    Structured Feedback Reports (DR1, DR2)                           4.3    Dynamic Court Visualization
The structured report (Figure 3-E) organizes pipeline outputs into      The dynamic heatmap (Figure 3-D) projects CV detections onto
four topics (Section 3.3.2). Two outcome-level topics capture ter-      a standardized singles court. At each stroke, a cross marks the
minal tactics: Losing Patterns (E1) identifies recurrent ways rallies   striker’s position and a circle marks the receiver’s, enabling assess-
were lost, while Winning Patterns (E2) highlights successful strate-    ment of spatial tendencies and positional vulnerabilities. A density
gies. Two process-level topics capture non-terminal issues: Tactical    overlay aggregates positions across all rallies or a selected rally to

TactiPlay: Multi-Granularity Tactical Parsing and Video-Anchored Match Review for Amateur Badminton Players


reveal court coverage patterns. During playback, the video panel
overlays synchronized court segmentation, player skeletons, and
shuttle trajectories, providing time-aligned spatial context.



5     User Study
We conducted a controlled within-subjects experiment to evaluate
how amateur players engage with TactiPlay and how its integrated
review workflow affects tactical reflection. Both conditions used
match packages prepared with the same upstream event-detection
pipeline, input schema, and manual-verification protocol, includ-
ing checks of stroke-level and rally-level labels, and both report
generators used GPT-4.1. Each participant reviewed two different                      Figure 4: Baseline report-and-statistics system: (A) rally meta-
matches across conditions, with match-condition assignment and                        data, (B) clickable timeline with basic rally-to-video playback
system order counterbalanced; thus, data preparation rather than                      but no rally-specific explanation, (C) global heatmap, (D)
match content was held constant. The study tests how the two                          overall evaluation, and (E) five-dimensional technical anal-
review systems organize and link reviewed match evidence, not                         ysis. Report items are not video-linked, and rally selection
autonomous raw-video processing. Each participant played and                          does not update the report or heatmap.
recorded two matches from a fixed broadcast-view camera angle.
We compared subjective ratings, reflection quality, and qualitative
feedback across conditions.                                                           5.3     Procedure and Tasks
                                                                                      The study received institutional IRB approval; all participants gave
                                                                                      informed consent. To ground the reflection tasks in authentic play-
5.1     Baseline System                                                               ing experiences, we invited participants one week before the main
We designed the baseline as a representative report-and-statistics                    session to play two matches in a gymnasium equipped with an
system inspired by commercial products such as Shanyu AI, not as                      overhead camera. Each player was randomly paired with two other
a state-of-the-art benchmark or component ablation. It generated a                    participants and took a different side in each match. Matches lasted
fixed summary report from its assigned match package (Figure 4),                      8.03 ± 1.85 minutes on average. Both recordings from each par-
whereas TactiPlay used taxonomy-guided issue generation, rally-                       ticipant were processed with the same upstream event-detection
level organization, and evidence-linked interaction. The baseline                     pipeline (Section 3.3.1) and input schema. A trained Level-3 bad-
report comprised an Overall Evaluation (D) and a Technical                            minton annotator applied the same manual-verification protocol to
Analysis (E) covering front court, mid court, rear court, defense,                    stroke-level and rally-level labels (∼25 minutes per 8-minute match).
and attack-defense transitions. Its timeline (B) supported basic                      The two match-specific packages were assigned to the systems in
rally-to-video navigation, but selection did not update the heatmap                   counterbalanced order.
or report or provide a rally-specific explanation. The heatmap (C)                       Each main session lasted approximately 80–100 minutes and
remained a global aggregate without rally-level filtering or synchro-                 followed four steps. (1) Introduction. Participants were welcomed,
nized trajectory replay. Thus, the baseline combined a fixed report                   briefed on the study objectives, and signed informed consent.
and aggregate statistics with basic video navigation. In contrast,                    (2) First condition. Participants reviewed one of their own matches
TactiPlay provided a taxonomy-organized report, subtopic-linked                       using the baseline or TactiPlay at their own pace, identifying key
clips, rally-specific explanations through the Rally Explainer, and                   problems and areas for improvement. Afterward, they completed
rally-filtered heatmaps synchronized with selected video evidence.                    (a) a Likert-scale questionnaire on subjective perceptions of the
The comparison supports the integrated workflow as a whole, not                       review process, reflection outcomes, and perceived workload, (b) a
any single component.                                                                 reflection task in which they listed the key problems and improve-
                                                                                      ment points they identified (later categorized and scored for reflec-
                                                                                      tion quality), and (c) a semi-structured interview covering which
                                                                                      features and feedback modalities were most helpful, whether the
5.2     Participants                                                                  feedback aligned with perceived performance, and suggestions for
We recruited 16 amateur badminton players (10 male, 6 female; aged                    improvement.
20–27, 𝑀 = 23.87, 𝑆𝐷 = 3.66) from university clubs and recreational                   (3) Second condition. Participants repeated the same procedure
groups via social media and word of mouth. Self-reported skill lev-                   with the other system and a different match video. System order
els ranged from Level 2 to Level 4 on the BadmintonCN nine-level                      and match-side assignments were counterbalanced using a 2 × 2
scale (Section 3.1), matching our target population: novice-to-lower-                 Latin square design.
intermediate recreational players who possess basic technical skills                  (4) Comparison. Participants compared the two systems in a cross-
and play regularly but lack systematic tactical training or profes-                   condition interview covering helpfulness, differences in their re-
sional coaching. Participants had 1–10 years of playing experience                    flection process, and support for identifying detailed problems and
(𝑀 = 4.13, 𝑆𝐷 = 3.11) and played at least once per week.                              tactical opportunities.

                                                                                                                                        Chen et al.


5.4    Measurements                                                       accounts together with the observed order of report, video, and
We evaluated the two review conditions from three perspectives:           heatmap use in the logs.

5.4.1 Reflection Quality Assessment. After each review session,           6     Results
participants listed the key problems they identified and correspond-
                                                                          We report quantitative comparisons using Wilcoxon signed-rank
ing improvement suggestions. We assessed these reflection entries
                                                                          tests [76] for paired data and Mann–Whitney U tests [44] for in-
on frequency and quality [6, 38, 75], categorizing each entry using
                                                                          dependent samples, complemented by the interview coding and
the performance taxonomy (Section 3.2): Technical Execution, Posi-
                                                                          interaction-log analysis described in Section 5.4.3.
tioning and Recovery, and Tactical Choices. An entry could receive
labels from multiple taxonomy domains when it addressed more
than one aspect of play. Two professional badminton players rated         6.1    Reflection Outcomes
each entry on three 7-point dimensions while checking it against          We first report the quality of reflections participants produced after
the corresponding match footage. We removed condition labels              each session, assessed by two professional badminton players (Fig-
from all entries before rating. The rubric used three badminton-          ure 5, Part A). This was our primary measure of reflective outcomes.
specific dimensions. Concreteness ranged from a vague statement               Frequency. TactiPlay elicited nearly twice as many reflection
such as “my defense was bad” to a reflection that identified a spe-       entries as the baseline (79 vs. 44). Because entries could receive
cific rally, shot sequence, court area, or decision context [38]. Ac-     multiple domain labels, percentages use all entries in each condition
tionability ranged from general advice such as “play better” to a         as the denominator and need not sum to 100%. Baseline reflections
specific adjustment in recovery direction, shot choice, or follow-up      concentrated on technique execution (65.91%), with fewer entries
action [75]. Appropriateness ranged from a proposed fix that              on positioning/recovery (25.00%) and tactical choices (20.45%). Tac-
did not match the visible problem to one that logically addressed         tiPlay entries were less concentrated on technical execution and
the problem shown in the footage [38]. The raters first calibrated        more broadly distributed across positioning/recovery and tactical
on a shared subset, then independently categorized and scored all         choices. P3 attributed this shift to the layered feedback structure:
entries. They resolved categorization disagreements through discus-       “It not only covered how well I executed a shot, but also addressed my
sion and averaged the quality scores. Inter-rater reliability was high    positioning choices and shot selection, so I also considered positioning
(Concreteness ICC = .875; Actionability ICC = .872; Appropriateness       and tactical decisions.”
ICC = .906; all 𝑝 < .001).                                                    Quality. TactiPlay significantly outperformed the baseline on
                                                                          all three quality dimensions overall. Concreteness improved signifi-
5.4.2 Subjective Ratings. After each condition, participants rated        cantly for technique execution and positioning/recovery, though
their experience on 7-point Likert items (1 = Not at all, 7 = Very        not for tactical choices. Linked clips anchored reflections in con-
much). Rather than adopting a single validated instrument, we de-         crete rallies, whereas baseline feedback was often too vague to
signed targeted single-item probes organized around three aspects         act upon. As P5 noted, the baseline merely stated that transitions
of the review experience: Participant-perceived feedback quality          between offense and defense were “worth noting” without specify-
(helpfulness, actionability, credibility) captures participants’ judg-    ing the actual issue. Actionability (𝑀 = 5.44, 𝑆𝐷 = 1.12) showed
ments of whether the system output was useful, actionable, and            significant advantages across all categories. Under the baseline,
believable [74, 75]. System usefulness and review process (efficiency,    reflections stopped at describing problems. P16 noted: “There were
satisfaction, ease of use, functional completeness and integration,       hardly any concrete suggestions, so I couldn’t turn them into a training
intention to continue use) captures how the system shapes practi-         plan.” With TactiPlay, participants formulated concrete improve-
cal review. We assessed completeness and integration jointly be-          ment plans. P7 explained: “I realized I relied too much on straight
cause TactiPlay combines report, video, and visualization as a co-        shots, so I need to play more cross-court and recover earlier.” Appro-
hesive workflow rather than as independent modules. Reflection            priateness (𝑀 = 5.80, 𝑆𝐷 = 1.25) was likewise significantly higher
support (performance understanding, problem identification, tacti-        across all categories, with TactiPlay’s reflections showing tighter
cal awareness) captures participants’ perceptions of whether the          alignment between diagnosed problems and proposed fixes. P16
review helped them understand their performance [24, 37]. These           noted: “It pointed out that my late recovery cost me the initiative, and
subjective constructs are distinct from the expert-rated quality of       suggested that after a diagonal clear I should immediately return to
participants’ written reflections. Neither measure constitutes ob-        the center—a fix that directly echoed the problem itself.”
jective per-item validation of every generated tactical diagnosis.
Three exploratory workload items (mental demand, effort, frustra-
tion), adapted from standard workload dimensions [26], captured           6.2    Subjective Experience
perceived cognitive burden.                                               Part B of Figure 5 reports participant perceptions rather than objec-
                                                                          tive feedback correctness. Of 11 subjective items, eight favored Tac-
5.4.3 Interaction Logs and Qualitative Insights. System logs cap-         tiPlay significantly, two showed marginal trends, and one (feedback
tured usage time, rally replay counts, navigation sequences, and          credibility) showed no significant difference. Three exploratory
subtopic click rates (the latter for TactiPlay only). Two authors open-   workload items showed no statistically significant differences be-
coded transcripts from the two post-condition interviews and the          tween conditions; participant comments suggested that reduced
exit interview to identify recurring themes across conditions. For        manual scanning was offset by report volume and technical lan-
the interaction-strategy comparison, we interpreted these coded           guage.

TactiPlay: Multi-Granularity Tactical Parsing and Video-Anchored Match Review for Amateur Badminton Players



   A Expert-rated reflection quality                                                                                             B Participant-perceived ratings
   1–7 scale; nT = TactiPlay entries; nB = Baseline entries                                               TactiPlay   Baseline   1–7 scale; within-subjects comparison, N=16                            TactiPlay   Baseline
                                          0       1           3                         5                      7 Sig. Power                                                         0   1   3            5        7 Sig. Power
                                                                                            5.67                                                                                                                6.50
                        Concreteness                                        4.55                                 ***    0.99                              Feedback Helpfulness                     5.12                 *** 1.00
      Overall
                                                                                        5.44                                       Feedback                                                               5.88
        nT=79           Actionability                              3.92                                          ***    1.00        Quality              Feedback Actionability                  4.69                   **   0.83
        nB=44
                                                                                             5.80                                                                                                     5.56
                     Appropriateness                                 4.05                                        ***    1.00                               Feedback Credibility                    5.12                  –   0.34
                                                                                             5.91                                                                                                                6.56
                        Concreteness                                            4.83                             ***    0.97                                Efficiency of Review                   5.06                 *** 1.00
     Technique
     Execution                                                                          5.54                                                                                                                  6.12
    nT=38 (48.10%)      Actionability                                    4.31                                    ***    0.97                                         Satisfaction                  5.12                 **   0.92
    nB=29 (65.91%)                                                                             5.93                               Usefulness &                                                                 6.44
                     Appropriateness                                      4.43                                   ***    0.99     Review Process                      Ease of Use                          5.75          +    0.42
                                                                                        5.46                                                                                                                6.06
                        Concreteness                                 4.00                                         *     1.00                       Completeness & Integration                   4.56                    *** 1.00
   Positioning &
     Recovery                                                                      5.30                                                                                                                        6.31
    nT=28 (35.44%)      Actionability                         3.59                                                **    1.00                                    Intention to Use                       5.31             **   0.96
    nB=11 (25.00%)                                                                      5.46                                                                                                                6.19
                     Appropriateness                              3.77                                            **    1.00                       Performance Understanding                             5.69           +    0.42
                                                                                            5.74                                   Reflection                                                              6.06
                        Concreteness                                             4.94                             –     0.26        Support              Problem Identification                  4.75                   **   0.90
      Tactical
      Choices                                                                            5.65                                                                                                              5.94
    nT=23 (29.11%)      Actionability                         3.50                                                **    0.91                                 Tactical Awareness                 4.50                    **   0.95
    nB=9 (20.45%)                                                                                  6.20
                     Appropriateness                                 4.00                                         *     0.70




Figure 5: Comparison of TactiPlay and baseline evaluation results. Bars show means for 1–7 ratings from a zero baseline;
whiskers show ±1 SD, clipped at the scale bounds. Part A: Expert-rated reflection quality; 𝑛𝑇 and 𝑛𝐵 denote condition-level
entry counts. Domain coding was multi-label, so percentages need not sum to 100%. Part B: Participant-perceived ratings
(within-subjects, 𝑁 = 16). Significance: − 𝑝 > .10; + .05 < 𝑝 < .10; ∗ 𝑝 < .05; ∗∗ 𝑝 < .01; ∗ ∗ ∗ 𝑝 < .001. Rightmost values report
observed power.


   Participant-perceived feedback quality. Participants rated                                                                      and loosely coupled with evidence (P6, P9, P13). Performance under-
helpfulness and actionability significantly higher for TactiPlay. They                                                             standing ratings were slightly higher for TactiPlay but not signifi-
valued that each subtopic linked to video segments across rallies,                                                                 cantly different, as the baseline already provided a sufficient match
revealing recurring problems translatable into training goals (P16:                                                                overview.
“The video examples under each point were very specific, so I knew
exactly what to work on next”). Credibility ratings were slightly
higher but not significantly different. The baseline’s vagueness
paradoxically felt “realistic” to some participants, while TactiPlay’s
detail made small analytical mismatches immediately visible (P3:
                                                                                                                                   6.3          Interaction Patterns
“Sometimes the system said I was intercepted, but in the clip the shuttle
was actually out. That made me question the analysis”).                                                                            Figure 6 summarizes generated and viewed subtopics within Tacti-
   System usefulness and review process. Participants rated                                                                        Play. Interviews and coded review sequences revealed a condition-
review efficiency significantly higher for TactiPlay: linked clips re-                                                             level shift in review strategy: with TactiPlay, 12 of 16 participants
duced manual scene-searching (P1: “TactiPlay saved me time. . . I                                                                  used a report-driven strategy and four used a video-driven strategy;
could immediately watch dense clusters of related clips”). Satisfaction                                                            under the baseline, only six were report-driven, while 10 relied on
ratings were also significantly higher, with participants describing                                                               video-driven manual search.
the feedback as “very intuitive” (P1), “thorough and detailed” (P4),                                                                  Report-driven (12/16 participants): players started from the
and “direct rather than abstract” (P16), compared to the baseline                                                                  structured report, formed hypotheses about their weaknesses, and
which was perceived as “polite but vague.” Ratings of complete-                                                                    validated them through linked clips and the heatmap, forming
ness and integration and intention to use were likewise significantly                                                              an iterative verification loop. P7: “I carefully read each item, then
higher, with participants praising the seamless linkage between                                                                    clicked the linked rally to watch, and used the heatmap to confirm
report, video, and heatmap.                                                                                                        the positioning issue.”
   Reflection support. Participants rated support for problem                                                                         Video-driven (4/16 participants): players relied on direct video
identification and tactical awareness significantly higher under Tac-                                                              inspection via the timeline and heatmap, consulting the report
tiPlay. Grouped exemplars made weaknesses salient and verifiable,                                                                  afterward. P9: “I first used the timeline to filter out lost rallies, then
and linked rally replays turned abstract descriptions into concrete                                                                checked the heatmap, and only afterward looked at the text analysis.”
decision-making insights (P1: “Sometimes the tactical text felt vague,                                                                Under the baseline, report-driven users found verification effort-
but once I clicked the linked clips, I immediately understood what it                                                              ful because the report did not link directly to video evidence. As P12
meant”). Baseline feedback was perceived as broad, praise-oriented,                                                                noted: “When it said my net play was unstable, I had already forgotten
                                                                                                                                   which rally it was.” This reversal from predominantly video-driven
                                                                                                                                   search in the baseline to predominantly report-to-evidence review
                                                                                                                                   in TactiPlay is consistent with a change in how participants moved
                                                                                                                                   among reports, video, and spatial evidence.

                                                                                                                                                                    Chen et al.



               A Subtopics generated and viewed                                                             B Participant viewing-rate heatmap
               Number of subtopics per participant                              Generated     Viewed        Viewed / generated subtopics
                                                                                                                    T1 Losing T2 Winning T3 Tactical T4 Technical
                25
                                                                                                             P01        1.00       1.00         0.45       0.71
                                                                                                             P02        1.00       0.67         0.38       0.40
                                                                                                             P03        1.00       0.86         0.40       1.00
                20
                                                                                                             P04        0.80       1.00         0.25       0.56
                                                                                                             P05        1.00       0.67         0.40       0.50
                                                                                                             P06        1.00       0.50         0.32       0.80
                15                                                                                           P07        0.75       1.00         1.00       1.00
                                                                                                             P08        0.25       0.50         0.17       0.57
                                                                                                             P09        0.40       0.00         0.15       0.20
                                                                                                             P10        0.80       0.67         0.16       0.33
                10
                                                                                                             P11        1.00       1.00         0.79       0.40
                                                                                                             P12        1.00       1.00         0.92       1.00
                                                                                                             P13        0.83       1.00         0.22       0.44
                 5                                                                                           P14        1.00       1.00         1.00       0.00
                                                                                                             P15        0.33       0.25         0.22       0.00
                                                                                                             P16        0.20       1.00         0.35       0.83
                 0
                          T1 Losing                  T2 Winning   T3 Tactical               T4 Technical            0                                  1
                                                                                                                                 Viewing rate




Figure 6: Interaction logs within TactiPlay. (A) Generated and viewed subtopics by participant and feedback topic; points show
participants and boxplots summarize distributions. (B) Per-participant viewing rate (viewed/generated, capped at 1.0) across
the four topics.


7     Discussion                                                                            player’s private mental state. Design Implication 1 (DI1): Ex-
This work addresses the challenge amateur badminton players face                            plain tactical opportunities with observable match evidence.
in deriving tactical insights from match recordings. Participants                           Future systems can identify when visible play created, preserved,
rated the review process as more efficient with TactiPlay, and their                        or closed an opportunity and link that explanation to the relevant
written reflections shifted from vague impressions toward more                              sequence. Explicit review controls can still support different levels
concrete, actionable, and appropriate tactical reasoning. We first                          of detail, but personalization should rely on user-provided goals
discuss how the formative design requirements (DR1–DR3) were                                and observable behavior rather than inferred private intentions.
realized, then present design implications from our evaluation.
                                                                                            7.1.2 Towards Actionable Alternatives. Although TactiPlay
7.1    Design Implications                                                                  links textual suggestions to video clips, participants still asked
                                                                                            to see how an improvement could be performed in situ, such as
Our formative study identified three design requirements: DR1
                                                                                            adjusted footwork or an alternative return trajectory. This request
(feedback linked to concrete match footage), DR2 (attention to tac-
                                                                                            extends the observed value of evidence linking from showing the
tical awareness), and DR3 (rally-level entry points for reflection).
                                                                                            problem to situating a possible response. Prior work has shown that
TactiPlay operationalizes each through its core modules: video-
                                                                                            counterfactual visualizations improve causal understanding [36],
anchored subtopic clips (DR1), the taxonomy-grounded four-topic
                                                                                            and situated annotations increase feedback clarity in sports [41, 85].
structure (DR2), and the rally-centered timeline with Rally Ex-
                                                                                            Design Implication 2 (DI2): Visualize alternative actions in
plainer (DR3). Building on the evaluation, we identify three further
                                                                                            the original play context. Future systems can overlay suggested
design implications for future systems. The observed strategy re-
                                                                                            movement paths or return trajectories on court maps or video
versal (Section 6.3) provides the empirical starting point: 12 of 16
                                                                                            frames, allowing players to compare the observed action with a
participants used a report-to-evidence loop with TactiPlay, whereas
                                                                                            concrete alternative.
10 of 16 relied on video-driven manual search with the baseline.
The implications below distinguish observations supported by this
comparison from directions motivated by the study’s limitations.                            7.1.3 Towards Longitudinal Tracking. Our study reviewed one
                                                                                            match per condition and therefore cannot distinguish isolated mis-
7.1.1 Explaining Tactical Opportunities from Observable                                     takes from persistent weaknesses. We derive the next implication
Play. The report-to-evidence loop shows that participants used                              from this study boundary rather than from a direct participant find-
linked clips and heatmaps to interpret and verify structured feed-                          ing. Prior work shows how longitudinal and cross-session views can
back. This interaction pattern supports explanations that connect                           reveal sustained performance trends [53, 66, 80]. Design Implica-
factual events to observable tactical opportunities, such as a weak                         tion 3 (DI3): Support longitudinal tracking and cross-match
opponent return that created an attacking chance or a slow recov-                           comparison. Future systems can visualize how issues recur or di-
ery that exposed open court space [27, 79]. These explanations                              minish across games, map tactical diversity over time, and compare
should remain grounded in shot sequences, court positions, oppo-                            performance against different opponents. Such views would help
nent responses, and rally outcomes rather than claim access to a                            players distinguish one-off errors from systematic habits.

TactiPlay: Multi-Granularity Tactical Parsing and Video-Anchored Match Review for Amateur Badminton Players


7.2     Broader Implications                                                          supports the integrated workflow rather than independent compo-
Our structured, taxonomy-grounded feedback approach could ex-                         nent effects. Both conditions used match packages prepared with
tend to other racket sports (tennis, table tennis, squash), where                     the same upstream event-detection pipeline, input schema, and
similar rally-based tactical structures exist [47, 51, 82]. Cross-sport               manual-verification protocol, and both report generators used GPT-
transfer would still require sport-specific validation of the taxon-                  4.1. However, each participant reviewed two different matches, with
omy and event representations rather than direct reuse of bad-                        match-condition assignment counterbalanced. The conditions also
minton categories. In coaching contexts, AI can transform underuti-                   differed in prompt structure, taxonomy organization, rally sum-
lized match recordings into structured reflection materials [7, 35],                  maries, cross-rally clustering, video linking, interaction, and poten-
acting as an “assistant coach” that compiles key rallies for coaches                  tially output length. Component-level and text-length-controlled
to review efficiently [73].                                                           ablations remain future work.
   However, AI feedback must align with coaching philosophy to
avoid confusion [48], and interpretability, such as linking diagnoses                 8     Conclusion
to video evidence, is essential for building trust [25]. Our findings                 We presented TactiPlay, an interactive system that instantiates an
also highlight the importance of adaptive feedback depth: some                        expert-taxonomy-guided, rally-level, video-anchored review work-
participants preferred concise cues, while others valued detailed tac-                flow designed to help amateur badminton players move from broad
tical chains, suggesting that future systems should tailor complexity                 impressions to structured tactical reflection. A formative study
to users’ needs [17, 20, 50].                                                         (N=8) and an expert-derived performance taxonomy informed its
   At a broader level, AI coaching tools have the potential to connect                analytical pipeline and interactive review interface.
recreational training, youth development, and professional practice,                     In a within-subjects evaluation (N=16), TactiPlay elicited more
aligning with Long-Term Athlete Development (LTAD) principles                         frequent, concrete, actionable, and appropriate reflections than
[48, 66].                                                                             a report-and-statistics baseline. Participants also reflected more
                                                                                      broadly on positioning and tactical choices, and 12 of 16 used a
                                                                                      report-to-evidence strategy that connected structured feedback to
                                                                                      linked clips and court visualizations. These findings support the
7.3     Limitations and Future Work
                                                                                      integrated review workflow under reviewed stroke-level and rally-
First, our participants were novice-to-intermediate amateur sin-                      level labels; they do not establish autonomous raw-video analysis
gles players (N=16) aged 20–27, limiting generalizability across                      or objective correctness for every generated diagnosis. Overall, or-
ages, skill levels, and doubles play. Feedback needs and reflection                   ganizing reviewed match evidence around taxonomy-guided issues,
practices vary across ages and expertise [16], while doubles intro-                   rallies, and inspectable video links can support amateur players’ tac-
duces different tactical demands [21]. Future studies should recruit                  tical reflection. Future explanations should connect factual events to
broader samples and test whether rally reconstruction, tactical                       observable tactical opportunities without inferring players’ private
chunking, and taxonomy-based categorization transfer to doubles                       intentions.
and other racket sports or require alternative, customizable views.
Second, our subjective items targeted specific aspects of the re-                     Acknowledgments
view experience rather than validated psychological constructs. Al-
                                                                                      This project is supported by the HKUST Sports Science and Tech-
though informed by established assessment dimensions, the custom
                                                                                      nology Research Grant (Grant No.: SSTRG24EG07).
items lacked formal psychometric validation; future work should
use standardized instruments or validate new scales. Third, we
evaluated reflection rather than subsequent match performance,
                                                                                      References
                                                                                       [1] Alisa G. Anderson, Zoe Knowles, and David Gilbourne. 2004. Reflective Practice
so whether the observed insights changed behavior remains un-                              for Sport Psychologists: Concepts, Models, Practical Implications, and Thoughts
known. Timely feedback can support actionable learning [4], but                            on Dissemination. The Sport Psychologist 18, 2 (2004), 188–203. doi:10.1123/tsp.
our post-match design may reduce immediacy. Longitudinal stud-                             18.2.188
                                                                                       [2] Fraser Anderson, Tovi Grossman, Justin Matejka, and George Fitzmaurice. 2013.
ies should compare post-match and more immediate feedback and                              YouMove: enhancing movement training with an augmented reality mirror. In
measure whether either produces sustained tactical adaptation.                             Proceedings of the 26th Annual ACM Symposium on User Interface Software and
                                                                                           Technology (St. Andrews, Scotland, United Kingdom) (UIST ’13). Association
Fourth, our study evaluated the integrated review workflow us-                             for Computing Machinery, New York, NY, USA, 311–320. doi:10.1145/2501988.
ing manually verified stroke-level and rally-level labels; trajectory                      2502045
and player-position traces were not manually reviewed. Verifica-                       [3] Adrià Arbués-Sangüesa, Coloma Ballester, and Gloria Haro. 2019. Single-
                                                                                           Camera Basketball Tracker through Pose and Semantic Feature Fusion.
tion took approximately 25 minutes per 8-minute match, limiting                            arXiv:1906.02042 [cs.CV] doi:10.48550/arXiv.1906.02042
immediate deployment and motivating more reliable event detec-                         [4] Arnold Baca and Philipp Kornfeind. 2006. Rapid Feedback Systems for Elite Sports
tion and field testing [3, 10]. Without verification, rally-boundary                       Training. IEEE Pervasive Computing 5, 4 (2006), 70–76. doi:10.1109/MPRV.2006.82
                                                                                       [5] J. Berry, B. Abernethy, and J. Côté. 2008. The contribution of structured activity
and outcome errors can affect report topics and Rally Explainers;                          and deliberate play to the development of expert perceptual and decision-making
hit-detection, shot-type, and hitter-identification errors can affect                      skill. Journal of Sport & Exercise Psychology 30, 6 (Dec. 2008), 685–708. doi:10.
                                                                                           1123/jsep.30.6.685
stroke- and chunk-level diagnoses; and trajectory or player-position                   [6] Andrzej Białecki, Peter Xenopoulos, Paweł Dobrowolski, Robert Białecki, and
errors can affect heatmaps and coordinate-level evidence. We also                          Jan Gajewski. 2024. ESPORT: Electronic Sports Professionals Observations and
did not systematically validate the objective correctness of each                          Reflections on Training. Physical Culture and Sport. Studies and Research 105, 1
                                                                                           (2024), 13–23. doi:10.2478/pcssr-2024-0021
generated tactical diagnosis. Per-item expert validation remains                       [7] James Bridgeman and Andrea Giraldez-Hayes. 2024. Using artificial intelligence-
necessary before autonomous deployment. Fifth, the comparison                              enhanced video feedback for reflective practice in coach development: benefits

                                                                                                                                                                         Chen et al.


     and potential drawbacks. Coaching: An International Journal of Theory, Research         [30] Tzu-Han Hsu, Ching-Hsuan Chen, Nyan Ping Jut, Tsì-Uí İk, Wen-Chih Peng,
     and Practice 17, 1 (2024), 32–49.                                                            Yu-Shuen Wang, Yu-Chee Tseng, Jiun-Long Huang, Yu-Tai Ching, Chih-Chuan
 [8] Enya Bullard, Nibraas Khan, and Nilanjan Sarkar. 2025. Enhancing Athletic Per-               Wang, and Yuan-Hsiang Lin. 2019. CoachAI: A Project for Microscopic Bad-
     formance Through AI: An Iterative Prompt Engineering Approach for LLM-Based                  minton Match Data Collection and Tactical Analysis. In 2019 20th Asia-Pacific
     Coaching Feedback. In International Conference on Human-Computer Interaction                 Network Operations and Management Symposium (APNOMS). IEEE, Piscataway,
     (Communications in Computer and Information Science, Vol. 2529). Springer Nature             NJ, USA, 1–4. doi:10.23919/APNOMS.2019.8893039
     Switzerland, Cham, Switzerland, 251–255. doi:10.1007/978-3-031-94171-9_22               [31] Yi-Hua Hsu, Chih-Chang Yu, and Hsu-Yung Cheng. 2024. Enhancing badminton
 [9] David Bunker and Rod Thorpe. 1982. A Model for the Teaching of Games in                      game analysis: an approach to shot refinement via a fusion of shuttlecock tracking
     Secondary Schools. Bulletin of Physical Education 18, 1 (1982), 5–8.                         and hit detection from monocular camera. Sensors 24, 13 (2024), 4372.
[10] Subhajit Chaudhury, Daiki Kimura, Phongtharin Vinayavekhin, Asim Munawar,               [32] Yu-Chuan Huang, I-No Liao, Ching-Hsuan Chen, Tsì-Uí İk, and Wen-Chih Peng.
     Ryuki Tachibana, Koji Ito, Yuki Inaba, Minoru Matsumoto, Shuji Kidokoro, and Hi-             2019. TrackNet: A Deep Learning Network for Tracking High-speed and Tiny
     roki Ozaki. 2019. Unsupervised temporal feature aggregation for event detection              Objects in Sports Applications. arXiv:1907.03698 [cs.LG] https://arxiv.org/abs/
     in unstructured sports videos. In 2019 IEEE International Symposium on Multime-              1907.03698
     dia (ISM). IEEE, Piscataway, NJ, USA, 9–16. doi:10.1109/ISM46123.2019.00011             [33] Mike Hughes and Roger Bartlett. 2002. The use of performance indicators in
[11] Taizhou Chen, Kai Chen, Xingyu Liu, Pingchuan Ke, and Zhida Sun. 2026. Bad-                  performance analysis. Journal of sports sciences 20 (11 2002), 739–54. doi:10.1080/
     minSense: Enabling Fine-Grained Badminton Stroke Evaluation on a Single                      026404102320675602
     Smartwatch. arXiv:2603.21825 [cs.HC] doi:10.48550/arXiv.2603.21825                      [34] Matthew Jörke, Shardul Sapkota, Lyndsea Warkenthien, Niklas Vainio, Paul
[12] Yu-Jou Chen and Yu-Shuen Wang. 2024. TrackNetV3: Enhancing ShuttleCock                       Schmiedmayer, Emma Brunskill, and James A. Landay. 2025. GPTCoach: Towards
     Tracking with Augmentations and Trajectory Rectification. In Proceedings of                  LLM-Based Physical Activity Coaching. In Proceedings of the 2025 CHI Conference
     the 5th ACM International Conference on Multimedia in Asia (Tainan, Taiwan)                  on Human Factors in Computing Systems (CHI ’25). Association for Computing
     (MMAsia ’23). Association for Computing Machinery, New York, NY, USA, Article                Machinery, New York, NY, USA, Article 993, 46 pages. doi:10.1145/3706598.
     1, 7 pages. doi:10.1145/3595916.3626370                                                      3713819
[13] Xiangtong Chu, Xiao Xie, Shuainan Ye, Haolin Lu, Hongguang Xiao, Zeqing Yuan,           [35] Matthias Jud and Stefan Thalmann. 2025. AI in digital sports coaching–
     Chen Zhu-Tian, Hui Zhang, and Yingcai Wu. 2021. TIVEE: Visual exploration and                a systematic review. Managing Sport and Leisure 30, 6 (2025), 1577–1593.
     explanation of badminton tactics in immersive visualizations. IEEE Transactions              doi:10.1080/23750472.2024.2449016
     on Visualization and Computer Graphics 28, 1 (2021), 118–128.                           [36] Smiti Kaul, David Borland, Nan Cao, and David Gotz. 2021. Improving visualiza-
[14] MMPose Contributors. 2020. OpenMMLab Pose Estimation Toolbox and Bench-                      tion interpretation using counterfactuals. IEEE Transactions on Visualization and
     mark. https://github.com/open-mmlab/mmpose.                                                  Computer Graphics 28, 1 (2021), 998–1008.
[15] Christopher Cushion, Paul Ford, and Andrew Williams. 2012. Coach behaviours             [37] Lisanne Kleygrewe, RI Vana Hutter, Matthijs Koedijk, and Raôul RD Oudejans.
     and practice structures in youth soccer: Implications for talent development.                2024. Changing perspectives: Enhancing learning efficacy with the after-action
     Journal of sports sciences 30 (09 2012). doi:10.1080/02640414.2012.721930                    review in virtual reality training for police. Ergonomics 67, 5 (2024), 628–637.
[16] K. Anders Ericsson. 2006. The Influence of Experience and Deliberate Practice on        [38] Äli Leijen, Kai Valtna, Djuddah AJ Leijen, and Margus Pedaste. 2012. How to
     the Development of Superior Expert Performance. In The Cambridge Handbook                    determine the quality of students’ reflections? Studies in Higher Education 37, 2
     of Expertise and Expert Performance, K. Anders Ericsson, Neil Charness, Paul J.              (2012), 203–217.
     Feltovich, and Robert R. Hoffman (Eds.). Cambridge University Press, Cambridge,         [39] Dario G. Liebermann, Larry Katz, Mike Hughes, Roger Bartlett, Jim McClements,
     UK, 683–704. doi:10.1017/CBO9780511816796.038                                                and Ian Franks. 2002. Advances in the application of information technology to
[17] Juliana Exel and Peter Dabnichki. 2024. Precision sports science: what is next               sport performance. Journal of sports sciences 20 (11 2002), 755–69. doi:10.1080/
     for data analytics for athlete performance and well-being optimization? Applied              026404102320675611
     Sciences 14, 8 (2024), 3361.                                                            [40] Tica Lin, Alexandre Aouididi, Zhutian Chen, Johanna Beyer, Hanspeter Pfis-
[18] Anna Fitzpatrick, Joe Stone, Simon Choppin, and John Kelley. 2023. Analysing                 ter, and Jui-Hsien Wang. 2024. VIRD: Immersive Match Video Analysis for
     Hawk-Eye ball-tracking data to explore successful serving and returning strate-              High-Performance Badminton Coaching. IEEE Transactions on Visualization and
     gies at Wimbledon. International Journal of Performance Analysis in Sport 24 (12             Computer Graphics 30, 1 (2024), 458–468. doi:10.1109/TVCG.2023.3327161
     2023), 1–18. doi:10.1080/24748668.2023.2291238                                          [41] Tica Lin, Ruxun Xiang, Gardenia Liu, Divyanshu Tiwari, Meng-Chia Chiang,
[19] I. M. Franks and G. Miller. 1991. Training coaches to observe and remember.                  Chenjiayi Ye, Hanspeter Pfister, and Chen Zhu-Tian. 2025. SportsBuddy: De-
     Journal of Sports Sciences 9, 3 (1991), 285–297. doi:10.1080/02640419108729890               signing and Evaluating an AI-Powered Sports Video Storytelling Tool Through
     Autumn.                                                                                      Real-World Deployment. In 2025 IEEE 18th Pacific Visualization Conference (Paci-
[20] Yan Gao. 2025. The role of artificial intelligence in enhancing sports education             ficVis). IEEE, Piscataway, NJ, USA, 214–223.
     and public health in higher education: innovations in teaching models, evaluation       [42] Paul Liu and Jui-Hsien Wang. 2022. MonoTrack: Shuttle trajectory reconstruction
     systems, and personalized training. Frontiers in Public Health 13 (2025), 1554911.           from monocular badminton video. arXiv:2204.01899 [cs.CV] https://arxiv.org/
[21] Wolf Gawin, Chris Beyer, and Marko Seidler. 2015. A competition analysis of the              abs/2204.01899
     single and double disciplines in world-class badminton. International Journal of        [43] Ji Ma, Jiale Wu, Haoyu Wang, Yanze Zhang, Xiao Xie, Zheng Zhou, Hui Zhang,
     Performance Analysis in Sport 15, 3 (2015), 997–1006.                                        Jiachen Wang, and Yingcai Wu. 2025. T3Set: A Multimodal Dataset with Targeted
[22] Graham Gibbs. 1988. Learning by Doing: A Guide to Teaching and Learning                      Suggestions for LLM-based Virtual Coach in Table Tennis Training. In Proceedings
     Methods. Further Education Unit, Oxford Polytechnic, Oxford, UK.                             of the 31st ACM SIGKDD Conference on Knowledge Discovery and Data Mining V.
[23] Wade Gilbert and Pierre Trudel. 2001. Learning to Coach through Experience: Re-              2. Association for Computing Machinery, New York, NY, USA, 5686–5697.
     flection in Model Youth Sport Coaches. Journal of Teaching in Physical Education        [44] Henry B Mann and Donald R Whitney. 1947. On a test of whether one of
     21 (10 2001), 16–34. doi:10.1123/jtpe.21.1.16                                                two random variables is stochastically larger than the other. The annals of
[24] Ryan Groom, Christopher Cushion, and Lee Nelson. 2011. The Delivery of                       mathematical statistics 18, 1 (1947), 50–60. doi:10.1214/aoms/1177730491
     Video-Based Performance Analysis by England Youth Soccer Coaches: Towards               [45] Iain McCormick and Stewart Forsyth. 2024. Assessing the effectiveness of group
     a Grounded Theory. Journal of Applied Sport Psychology 23, 1 (01 2011), 16–32.               based reflective practice for coaches. International Journal of Evidence Based
     doi:10.1080/10413200.2010.511422                                                             Coaching and Mentoring 22, 1 (Feb. 2024), 293–302. doi:10.24384/rhbp-8660
[25] Fabian Hammes, Alexander Hagg, Alexander Asteroth, and Daniel Link. 2022.               [46] Tim McGarry, Peter O’Donoghue, and Jaime Sampaio (Eds.). 2013. Routledge
     Artificial intelligence in elite sports—a narrative review of success stories and            handbook of sports performance analysis. Routledge, London, UK.
     challenges. Frontiers in sports and active living 4 (2022), 861466.                     [47] Daniel Memmert, Koen APM Lemmink, and Jaime Sampaio. 2017. Current
[26] Sandra G Hart and Lowell E Staveland. 1988. Development of NASA-TLX (Task                    approaches to tactical performance analyses in soccer using position data. Sports
     Load Index): Results of empirical and theoretical research. In Advances in psy-              medicine 47, 1 (2017), 1–10.
     chology. Vol. 52. Elsevier, Amsterdam, The Netherlands, 139–183.                        [48] Mitchell Naughton, Paul M Salmon, Heidi R Compton, and Scott McLean. 2024.
[27] Xusheng He, Wei Liu, Shanshan Ma, Qian Liu, Chenghao Ma, and Jianlong Wu.                    Challenges and opportunities of artificial intelligence implementation within
     2025. FineBadminton: A Multi-Level Dataset for Fine-Grained Badminton Video                  sports science and sports medicine teams. Frontiers in Sports and Active Living 6
     Understanding. arXiv:2508.07554 [cs.CV] doi:10.48550/arXiv.2508.07554                        (2024), 1332427.
[28] Yuchen He, Zeqing Yuan, Yihong Wu, Liqi Cheng, Dazhen Deng, and Yingcai Wu.             [49] Peter O’Donoghue. 2006. The use of feedback videos in sport. International
     2024. ViSTec: Video Modeling for Sports Technique Recognition and Tactical                   Journal of Performance Analysis in Sport 6 (11 2006), 1–14. doi:10.1080/24748668.
     Analysis. Proceedings of the AAAI Conference on Artificial Intelligence 38, 8 (2024),        2006.11868368
     8490–8498. doi:10.1609/aaai.v38i8.28692                                                 [50] Sajjad Pashaie, Sardar Mohammadi, and Hamed Golmohammadi. 2024. Unlocking
[29] Kristina Host and Marina Ivašić-Kos. 2022. An overview of Human Action                       Athlete Potential: The Evolution of Coaching Strategies through Artificial Intelli-
     Recognition in sports based on Computer Vision. Heliyon 8, 6 (2022), e09633.                 gence. OnlineFirst in Proceedings of the Institution of Mechanical Engineers, Part
     doi:10.1016/j.heliyon.2022.e09633                                                            P: Journal of Sports Engineering and Technology. doi:10.1177/17543371241300889

TactiPlay: Multi-Granularity Tactical Parsing and Video-Anchored Match Review for Amateur Badminton Players


[51] Rūtenis Paulauskas, Domantas Šakinis, and Bruno Figueira. 2025. Padel vs. tennis           Analysis. arXiv:2306.04948 [cs.LG] https://arxiv.org/abs/2306.04948
     doubles: a comparison of performance demands and game attributes. Frontiers            [73] Zhe Wang, Petar Veličković, Daniel Hennes, Nenad Tomašev, Laurel Prince,
     in Sports and Active Living 7 (2025), 1540424.                                              Michael Kaisers, Yoram Bachrach, Romuald Elie, Li Kevin Wenliang, Federico
[52] Alastair Pearson, Tom Webb, Gemma Milligan, and Matt Miller-Dicks. 2023.                    Piccinini, et al. 2024. TacticAI: an AI assistant for football tactics. Nature
     The use of video feedback as a facet of performance analysis: an integrative                communications 15, 1 (2024), 1906.
     review. International Review of Sport and Exercise Psychology 18 (07 2023), 417–439.   [74] Joshua Weidlich, Aron Fink, Andreas Frey, Ioana Jivet, Sebastian Gombert, Lukas
     doi:10.1080/1750984X.2023.2235700                                                           Menzel, Tornike Giorgashvili, Jane Yau, and Hendrik Drachsler. 2025. Highly
[53] Charles Perin, Romain Vuillemot, and Jean-Daniel Fekete. 2013. SoccerStories: A             informative feedback using learning analytics: how feedback literacy moderates
     kick-off for visual soccer analysis. IEEE transactions on visualization and computer        student perceptions of feedback. International Journal of Educational Technology
     graphics 19, 12 (2013), 2506–2515.                                                          in Higher Education 22, 1 (2025), 43.
[54] Derek Peters and Peter O’Donoghue (Eds.). 2013. Performance analysis of sport          [75] Grant Wiggins. 2012. Seven keys to effective feedback. Feedback 70, 1 (2012),
     IX. Routledge, London, UK.                                                                  10–16.
[55] Tom Polk, Dominik Jäckle, Johannes Häußler, and Jing Yang. 2019. CourtTime:            [76] Frank Wilcoxon. 1945. Individual comparisons by ranking methods. Biometrics
     Generating actionable insights into tennis matches using visual analytics. IEEE             bulletin 1, 6 (1945), 80–83.
     Transactions on Visualization and Computer Graphics 26, 1 (2019), 397–406.             [77] Junhao Wu, Xiuer Gu, Zhiying Li, Yeying Jin, Yunfeng Diao, Zhiyu Li, Zhenbo
[56] Machar Reid, Miguel Crespo, Brendan Lay, and Jason Berry. 2007. Skill acquisition           Song, Xiaomei Zhang, and Zhaoxin Fan. 2025. HieroAction: Hierarchically
     in tennis: Research and current practice. Journal of Science and Medicine in Sport          Guided VLM for Fine-Grained Action Analysis. arXiv:2508.16942 [cs.CV] doi:10.
     10, 1 (2007), 1–10. doi:10.1016/j.jsams.2006.05.011                                         48550/arXiv.2508.16942
[57] Joan Sargeant, Jocelyn Lockyer, Karen Mann, Eric Holmboe, Ivan Silver, Heather         [78] Jiang Wu, Dongyu Liu, Ziyang Guo, and Yingcai Wu. 2022. RASIPAM: Interactive
     Armson, Erik Driessen, Tanya Macleod, Wendy Yen, Kathryn Ross, and Mary                     pattern mining of multivariate event sequences in racket sports. IEEE Transactions
     Power. 2015. Facilitated Reflective Performance Feedback: Developing an                     on Visualization and Computer Graphics 29, 1 (2022), 940–950.
     Evidence- and Theory-Based Model That Builds Relationship, Explores Reac-              [79] Jiang Wu, Dongyu Liu, Ziyang Guo, Qingyang Xu, and Yingcai Wu. 2021. Tac-
     tions and Content, and Coaches for Performance Change (R2C2). Academic                      ticFlow: Visual analytics of ever-changing tactics in racket sports. IEEE Transac-
     medicine : journal of the Association of American Medical Colleges 90 (07 2015).            tions on Visualization and Computer Graphics 28, 1 (2021), 835–845.
     doi:10.1097/ACM.0000000000000809                                                       [80] Yingcai Wu, Ji Lan, Xinhuan Shu, Chenyang Ji, Kejian Zhao, Jiachen Wang, and
[58] Donald A Schön. 2017. The reflective practitioner: How professionals think in               Hui Zhang. 2017. iTTVis: Interactive visualization of table tennis data. IEEE
     action. Routledge, New York, NY, USA.                                                       transactions on visualization and computer graphics 24, 1 (2017), 709–718.
[59] Shin Yue See, Raveendran Paramesran, Mohd Fikree Hassan, and Ganesh Krish-             [81] Gabriele Wulf. 2013. Attentional focus and motor learning: a review of 15
     nasamy. 2025. A Comparative Analysis of Deep Learning Models and Gradient                   years. International Review of Sport and Exercise Psychology 6, 1 (2013), 77–104.
     Computation for Rally Detection in Badminton Videos. SN Computer Science 6,                 doi:10.1080/1750984X.2012.723728
     5 (May 2025), 447. doi:10.1007/s42979-025-03935-0                                      [82] Huagen Yin, Yanxiang Zhou, Xia Chen, and Lin Zhou. 2025. Construction and
[60] Roland Sigrist, Georg Rauter, Robert Riener, and Peter Wolf. 2012. Augmented                application of the technical and tactical efficiency evaluation model for table
     visual, auditory, haptic, and multimodal feedback in motor learning: A review.              tennis matches based on grey correlation. BMC Sports Science, Medicine and
     Psychonomic bulletin & review 20 (11 2012). doi:10.3758/s13423-012-0333-8                   Rehabilitation 17, 1 (2025), 1–14.
[61] Maria Skublewska-Paszkowska, Paweł Powroźnik, and Edyta Łukasik. 2020.                 [83] Guangyu Zhu, Changsheng Xu, Qingming Huang, Wen Gao, and Liyuan Xing.
     Learning Three Dimensional Tennis Shots Using Graph Convolutional Networks.                 2006. Player Action Recognition in Broadcast Tennis Video with Applications to
     Sensors 20 (10 2020), 6094. doi:10.3390/s20216094                                           Semantic Analysis of Sports Game. In Proceedings of the 14th ACM International
[62] Nien-En Sun, Yu-Ching Lin, Shao-Ping Chuang, Tzu-Han Hsu, Dung-Ru Yu,                       Conference on Multimedia. Association for Computing Machinery, New York, NY,
     Ho-Yi Chung, and Tsì-Uí İk. 2020. TrackNetV2: Efficient Shuttlecock Tracking                USA, 431–440. doi:10.1145/1180639.1180728
     Network. In 2020 International Conference on Pervasive Artificial Intelligence         [84] Man Zhu, Pengfei Huang, Xiaolong Xu, Houpeng He, and Lijie Zhang. 2025. Box-
     (ICPAI). IEEE, Piscataway, NJ, USA, 86–91. doi:10.1109/ICPAI51961.2020.00023                ingPro: An IoT-LLM Framework for Automated Boxing Coaching via Wearable
[63] Wuzhou Sun. 2023. SoloShuttlePose. https://github.com/sunwuzhou03/                          Sensor Data Fusion. Electronics 14, 21 (2025), 4155.
     SoloShuttlePose.                                                                       [85] Chen Zhu-Tian, Qisen Yang, Xiao Xie, Johanna Beyer, Haijun Xia, Yingcai Wu,
[64] Yong En Tan, John See, Junaidi Abdullah, Lai Kuan Wang, and Kar Weng Ban.                   and Hanspeter Pfister. 2022. Sporthesia: Augmenting sports videos using natural
     2022. A deep learning based framework for badminton rally outcome prediction.               language. IEEE transactions on visualization and computer graphics 29, 1 (2022),
     In 2022 International Symposium on Intelligent Signal Processing and Communica-             918–928.
     tion Systems (ISPACS). IEEE, Piscataway, NJ, USA, 1–5. doi:10.1109/ISPACS57703.
     2022.10082764
[65] Shuhei Tarashima, Muhammad Abdul Haq, Yushan Wang, and Norio Tagawa.
     2023. Widely Applicable Strong Baseline for Sports Ball Detection and Tracking.
     arXiv:2311.05237 [cs.CV] https://arxiv.org/abs/2311.05237
[66] Kevin Till, Rhodri S Lloyd, Sam McCormack, Graham Williams, Joseph Baker,
     and Joey C Eisenmann. 2022. Optimising long-term athletic development: An
     investigation of practitioners’ knowledge, adherence, practices and challenges.
     PloS one 17, 1 (2022), e0262995.
[67] Satvik Vats and Shiva Mehta. 2024. Rallying Innovations: CNN-SVM Frameworks
     for Badminton Shot Recognition. In 2024 15th International Conference on Com-
     puting Communication and Networking Technologies (ICCCNT). IEEE, Piscataway,
     NJ, USA, 1–6. doi:10.1109/ICCCNT61001.2024.10723988
[68] Jiachen Wang, Dazhen Deng, Xiao Xie, Xinhuan Shu, Yu-Xuan Huang, Le-Wen
     Cai, Hui Zhang, Min-Ling Zhang, Zhi-Hua Zhou, and Yingcai Wu. 2021. Tac-
     valuer: Knowledge-based stroke evaluation in table tennis. In Proceedings of the
     27th ACM SIGKDD Conference on Knowledge Discovery & Data Mining. Associa-
     tion for Computing Machinery, New York, NY, USA, 3688–3696.
[69] Jingdong Wang, Ke Sun, Tianheng Cheng, Borui Jiang, Chaorui Deng, Yang Zhao,
     Dong Liu, Yadong Mu, Mingkui Tan, Xinggang Wang, Wenyu Liu, and Bin Xiao.
     2020. Deep High-Resolution Representation Learning for Visual Recognition.
     arXiv:1908.07919 [cs.CV] https://arxiv.org/abs/1908.07919
[70] Jiachen Wang, Jiang Wu, Anqi Cao, Zheng Zhou, Hui Zhang, and Yingcai Wu.
     2021. Tac-miner: Visual tactic mining for multiple table tennis matches. IEEE
     Transactions on Visualization and Computer Graphics 27, 6 (2021), 2770–2782.
[71] Wei-Yao Wang, Kai-Shiang Chang, Teng-Fong Chen, Chih-Chuan Wang, Wen-
     Chih Peng, and Chih-Wei Yi. 2020. Badminton coach ai: A badminton match
     data analysis platform based on deep learning. Physical Education Journal 53, 2
     (2020), 201–213.
[72] Wei-Yao Wang, Yung-Chang Huang, Tsi-Ui Ik, and Wen-Chih Peng. 2023. Shut-
     tleSet: A Human-Annotated Stroke-Level Singles Dataset for Badminton Tactical

