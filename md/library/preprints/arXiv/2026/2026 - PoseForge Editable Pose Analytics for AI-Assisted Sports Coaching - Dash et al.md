<!-- source: library/preprints/arXiv/2026/2026 - PoseForge Editable Pose Analytics for AI-Assisted Sports Coaching - Dash et al.pdf -->
<!-- item: https://arxiv.org/abs/2608.05971 -->
<!-- authors: Shuvam Swapnil Dash, Arpit Narechania -->
<!-- machine conversion from the stored PDF via pdftotext, 2026-12-29; equations, tables and figures are NOT preserved - consult the PDF for those -->

# PoseForge: Editable Pose Analytics for AI-Assisted Sports Coaching

                                               © 2026 IEEE. This is the author’s version of the article that has been published in IEEE Transactions on Visualization and
                                               Computer Graphics. The final version of this record is available at: xx.xxxx/TVCG.202x.xxxxxxx/


                                        PoseForge: Editable Pose Analytics for AI-Assisted Sports Coaching
                                                                                       Shuvam Swapnil Dash                   , Arpit Narechania

                                                a                     b                                                              c                            e




                                                d
arXiv:2608.05971v1 [cs.HC] 6 Aug 2026




                                               Figure 1: PoseForge interface showing coordinated views for kinematic analysis and editing. Users can (a) configure the session
                                               by uploading a video and specifying context, (b) inspect and navigate the input video through the frame viewer, (c) visualise and
                                               interactively edit the reconstructed 3D skeleton with real-time feedback, (d) analyse upper- and lower-body metrics with phase-aware
                                               grading and AI-generated coaching suggestions, and (e) manage saved corrections and revisit prior analysis sessions.

                                               Abstract—Athletic coaching increasingly relies on video analysis, yet raw footage lacks tools to quantify motion or simulate valid
                                               technique corrections. Drawing on formative interviews with eleven cricket experts (coaches, performance analysts, captains, and
                                               players), we introduce PoseForge, a visual analytics system that extracts 3D skeletal poses from single-camera sports videos for
                                               interactive movement analysis. In a cricket batting case study, PoseForge computes interpretable kinematic metrics such as feet
                                               gap and elbow angle, compares them against scientifically derived norms, and uses an AI coach to suggest targeted adjustments,
                                               presented visually and through natural-language feedback (e.g., “increase feet gap by 10 cm”). Users can directly modify poses via
                                               mouse interaction or natural-language instructions, with inverse kinematics maintaining anatomical plausibility and real-time updates of
                                               metrics and comparisons. An evaluation with the same eleven cricket experts found PoseForge effective for diagnosing movement
                                               issues and exploring corrective alternatives, highlighting its applicability in low-resource, academy, and grassroots coaching settings,
                                               while identifying opportunities for enhanced sport-specific metrics and longitudinal tracking. PoseForge is available as open-source
                                               software at https://github.com/DataVisards/PoseForge.
                                               Index Terms—Sports analytics, skill training, coaching, cricket, pose estimation, kinematics, computer vision, visualization




                                        1   I NTRODUCTION
                                                                                                                            Athletic excellence manifests in motion, in the precise timing, coordi-
                                                                                                                            nation, and sequencing of joints and body segments that separate elite
                                                                                                                            performance from developing technique. The differences that matter
                                        • Shuvam is with Autotake Developers Private Limited and an incoming                most occur within fractions of a second and involve postural deviations
                                          research intern at The Hong Kong University of Science and Technology.            too subtle for the naked eye [7]. For decades, sports coaches have
                                          E-mail: shuvamswapnil21@gmail.com
                                                                                                                            relied on video replay, qualitative observation, and personal judgment,
                                        • Arpit is with The Hong Kong University of Science and Technology. E-mail:         methods that remain inherently subjective and constrained by single
                                          arpit@ust.hk                                                                      camera angles [29]. Marker-based motion capture and force plates yield
                                        Manuscript received xx xxx. 202x; accepted xx xxx. 202x. Date of Publication        high-fidelity kinematic data [64], yet remain costly, laboratory-bound,
                                        xx xxx. 202x; date of current version xx xxx. 202x. For information on              and inaccessible to most academies and grassroots programs.
                                        obtaining reprints of this article, please send e-mail to: reprints@ieee.org.          In skill-intensive sports such as cricket or baseball, these constraints
                                        Digital Object Identifier: xx.xxxx/TVCG.202x.xxxxxxx                                carry both practical and clinical consequences. A player may produce

                                                                                                                        1

an excellent outcome, such as a boundary or home run, even with                          and potential to be integrated into real coaching workflows.
suboptimal posture or joint alignment. Such compensatory techniques
often accumulate stress injuries over time [21, 48]. Hence, evaluat-              2     R ELATED W ORK
ing performance quality should not depend solely on outcomes but
also on the biomechanical soundness of the underlying motion [43].                2.1    Kinematic and Biomechanical Analysis in Sports
Achieving that balance demands tools that reveal whether technique                Quantitative kinematic and biomechanical analysis of athletic move-
was both efficient and safe. Hence, we set a high-level goal “to help             ment is a well-established area of study in sports science. Marker-based
sports coaches complement performance metrics with biomechanical                  motion capture and force plates have established typical ranges for joint
indicators of technique quality and injury risk.”                                 angles, segment velocities, and ground reaction forces across sports and
    To operationalize this goal, we focus on cricket, where a player’s            skill levels [18, 20]. Augmented feedback has been shown to accelerate
pose—captured through kinematic indicators such as knee flexion and               skill acquisition and correct persistent technical faults [55,60]. More re-
elbow orientation—directly influences balance, timing, and shot con-              cently, video-based automated grading systems have demonstrated the
trol [59]. While elite settings may leverage motion capture systems or            feasibility of replacing laboratory infrastructure with computer vision
wearable sensors to obtain such measurements, they remain largely in-             pipelines for routine technique assessment [36, 54].
accessible in grassroots coaching. As a result, coaches routinely assess             Simulation and movement-modification frameworks have also
these cues from live play or video, but the lack of reliable quantification       emerged from biomechanics and computer graphics research, including
makes such assessments subjective and difficult to reproduce [24, 38].            musculoskeletal simulation environments [19] and interactive motion-
Moreover, the relevance of these kinematic cues is inherently phase-              editing techniques (Section 2.2). While these approaches support as-
dependent, with different metrics becoming critical at different stages           sessment or movement simulation, integrated workflows combining
of a movement. We therefore ask: “How can we generate 3D kine-                    technique grading, corrective editing, and biomechanical evaluation
matic reconstructions from single-view coaching videos and derive                 within a unified coaching workflow remain uncommon [6].
phase-aware metrics to objectively quantify athletic technique?”
    Building on this, even with access to kinematic data, translating anal-       2.2    3D Human Pose Reconstruction and Motion Editing
ysis into actionable corrections remains non-trivial. Verbal instructions         Recent advances in parametric human body models such as SMPL [40]
are often spatially ambiguous [41], and static annotations fail to capture        and SMPL-X [50], together with transformer-based pose estimation
the continuity of motion. Moreover, suggested corrections must remain             methods including MotionBERT [71] and MixSTE [70], have substan-
biomechanically valid, respecting human joint limits to avoid unrealis-           tially improved markerless 3D motion reconstruction from video. Sport-
tic or unsafe movements [4]. This leads to a second challenge: enabling           specific datasets such as SportsPose [30] and recent models including
intuitive and physically plausible exploration of technique adjustments.          ATLAS [49] and the Momentum Human Rig (MHR) [22] further im-
We thus ask: “How can we enable interactive, anatomically plausible               prove reconstruction of athletic motions under challenging conditions
exploration of corrective postures for grassroots coaching?”                      such as rapid limb movement and self-occlusion. Interactive correc-
    To address these questions, we first conducted a formative interview          tion of reconstructed motion has traditionally been studied through
study with eleven cricket experts — including coaches, performance                inverse kinematics, space-time constraints [65], motion warping [66],
analysts, and tech-savvy team captains and players — spanning from                and musculoskeletal simulation frameworks such as OpenSim [19],
grassroots to national levels to understand their analysis routines, com-         Visual3D [11], and Anybody [3]. Modern editing interfaces combine
munication styles, and existing tool use [35]. Based on these findings,           direct joint manipulation using 3D transform gizmos [46] with IK
we built PoseForge, a visual analytics tool that reconstructs 3D skele-           solvers such as FABRIK [4] and temporal smoothing methods such as
tal poses from single-view videos. Using a markerless estimation                  the One Euro Filter [13]. PoseForge integrates these techniques with
pipeline [22], it performs a 3D kinematic reconstruction of the pose              sport-specific kinematic constraints, metric computation, and corrective
before computing interpretable metrics such as feet gap, elbow angle,             editing within a unified coaching workflow.
and body lean, which are normalized and graded against empirically de-
fined thresholds for consistent evaluation. Coaches can directly adjust           2.3    Visual Analytics for Athletic Performance
poses through mouse interactions or natural language instructions [10],
with all edits resolved by an inverse-kinematics constraint engine [4]            Visual analytics (VA) has a wide range of applications in sports, from
that enforces anatomical plausibility and updates metrics in real time.           team-level tactical analysis and positional tracking [1, 51] to passing
An AI assistant offers phase-aware coaching suggestions, while custom             network visualization [28] and individual athlete performance analy-
metric editors enable sport-specific definitions.                                 sis [52, 57]. These systems demonstrate the value of interactive visual
    We also conducted a summative evaluation by interviewing the same             interfaces for sports analysis; however, their primary focus is under-
eleven experts as in the formative interview study. Experts responded             standing match dynamics, tactics, and overall performance within game
enthusiastically to PoseForge’s interactive and phase-aware features,             contexts. PoseForge addresses a different analytical scale by supporting
describing the system as a potential ‘game changer for grassroots coach-          fine-grained biomechanical assessment and corrective simulation of in-
ing.’ They valued the plausibility of inverse-kinematic edits [4], the            dividual batting technique. By reconstructing 3D motion directly from
clarity of quantified displacement overlays, and the accessibility of             monocular video and exposing phase-aware kinematic metrics through
natural-language corrections [13]. Additionally, constructive feedback            an interactive coaching interface, it extends sports visual analytics
highlighted opportunities for more cricket-specific metric interpreta-            toward technique-focused coaching and skill development.
tion and longitudinal tracking. Overall, our findings suggest that the
barriers separating grassroots coaching from professional-grade mo-               2.4    AI-Assisted Sports Coaching
tion analysis are getting narrower. A browser-based system powered                AI-assisted coaching systems have increasingly been explored for sports
by single-camera input and coaching-language interaction can make                 skill assessment, combining computer vision, biomechanical analysis,
high-fidelity kinematic reasoning accessible, interpretable, and practi-          and machine learning to provide automated technique evaluation and
cally useful, amplifying human expertise through physically grounded              feedback. Recent systems such as SportGPT [39] employ large lan-
visualization [31]. The primary contributions of this work include:               guage models to generate interpretable coaching advice from estimated
    • Findings from a formative interview study with eleven cricket ex-           body motion, while sports visual analytics systems incorporate AI-
       perts on current coaching, analysis, and communication practices.          generated explanations to support practitioner decision making [36].
    • PoseForge, a visual analytics tool for cricket experts (e.g.,               However, these approaches typically provide textual feedback without
       coaches, analysts) to track, analyze, and correct a batter’s pose.         allowing coaches to interactively simulate corrective movements or
    • A kinematically constrained what-if analysis pipeline enabling              directly manipulate reconstructed poses. PoseForge closes this loop
       hypothetical pose corrections with real-time metric updates.               by combining metric-grounded LLM feedback with interactive pose
    • Feedback from eleven cricket experts about PoseForge’s utility              editing in a unified coaching interface.

                                                                              2

        © 2026 IEEE. This is the author’s version of the article that has been published in IEEE Transactions on Visualization and
        Computer Graphics. The final version of this record is available at: xx.xxxx/TVCG.202x.xxxxxxx/



                                                                                                           Empirical Grading                 Large Language Model
                                                                       Momentum Human Rig (MHR)
                   User                                                                                                                         (Llama-3.3-70B-
                                                                          and MoveNet Models                  of Metrics
                                                                                                                                                   Versatile)



                                         1                                 2                           3                                     5
                                                Upload Video                   Pose Estimation             Metric Computation                       AI Feedback


                                             Single Monocular Video         Detect person + estimate   Compute biomechanical                     Generate coaching
               User Interface                                                   2D and 3D joints         metrics + grading                       suggestions + edits

                                                  Visualize metric charts with respect to time
                                                                                                                           Recompute

                                                               Edit keyframes                              4
                                                                                                                   Edit Pose
                                                                                                                                         Apply edits
                                                          Show inline suggestions                              Modify the 3D skeleton
                                                                                                                for 'what-if' analysis



Figure 2: System architecture of PoseForge. A monocular batting video is processed through a pipeline comprising pose estimation, metric
computation, pose correction via what-if analysis, and AI-driven feedback generation.

3     P OSE F ORGE - A C ASE S TUDY WITH C RICKET                                          across India, Australia, and Hong Kong–from grassroots and youth
                                                                                           programs to national and international competition–across both men’s
Cricket is a bat-and-ball sport played between two teams, in which
                                                                                           and women’s formats. Two participants had also played or coached
one side (the batting team) attempts to score runs, while the other (the
                                                                                           teams at the international level. To preserve anonymity, participants’
fielding team) seeks to limit scoring and dismiss the batters [67]. The
                                                                                           names and affiliations are not disclosed.
game is played on a 22-yard rectangular pitch, with a wicket positioned
at each end; each wicket consists of three vertical wooden stumps                          Procedure. We conducted individual sessions remotely via Zoom,
topped by two small horizontal bails. During play, a bowler from the                       each lasting approximately 25–30 minutes. Participants first filled a
fielding team delivers the ball toward the batter, who attempts to strike                  background questionnaire (comprising prompts about their roles, level
it and score by running between the wickets or sending the ball to the                     of athletes they work with, how frequently they analyze player poses,
boundary. The fielding team, comprising the bowler and fielders, works                     and tools currently used). Then, we asked them the following series of
to restrict these scoring opportunities and achieve dismissals through                     semi-structured questions [23].
accurate bowling, fielding, and by forcing errors in play.
    Batting constitutes the primary offensive skill in cricket and involves                 1. “What are the parameters based on which you judge a batter’s technique,
executing a diverse range of strokes in response to varying pitch condi-                        and how do you know if a parameter is good or bad?”
tions and ball deliveries. These strokes are typically classified based on                  2. “What methods and tools do you currently use to analyse a batter’s
their direction, timing, and associated footwork, requiring coordinated                         technique? What do you like or dislike about them?”
                                                                                            3. “Describe a recent experience in which you noticed a technical error
movement of both the upper and lower body [61]. Among these, drive
                                                                                                in the strokeplay of a batter. How did you confirm it, determine the
shots—played with a straight or near-straight bat to keep the ball along
                                                                                                correction, and communicate it to the player?”
the ground—are considered fundamental to effective batting technique.                       4. “Did you face any challenges in pinpointing the exact magnitude of
In particular, the cover drive, an attacking front-foot stroke directed                         change required, or in communicating that to the player?”
through the off side of the field, exemplifies the integration of balance,
precise foot placement, and controlled bat swing [59]. Understanding
the mechanics underlying such strokes provides a useful foundation                         Table 1: Skeletal keypoints used by PoseForge. MHR Index denotes
                                                                                           the corresponding joint ID in the MHR pose estimation model. Chain
for analyzing batting technique and developing performance-enhancing
                                                                                           Role indicates how each joint participates in the inverse kinematics
tools. For more details on cricket, we refer the reader to [67].
                                                                                           pipeline: Root anchors the kinematic chain (Pelvis), chain root initiates
                                                                                           an arm or leg chain (Shoulder, Hip), hinge enforces anatomical joint
3.1    Formative Interviews with Cricket Experts                                           limits (Elbow, Knee), node is an intermediate joint (Ankle), and end-
To ground the design of the system in authentic coaching and analytical                    effector is the manipulated endpoint of a chain (Wrist, Foot). L/R denotes
practice, we conducted semi-structured interviews [35] centred around                      leading/trailing side relative to batting stance.
understanding current workflows, tools, and unmet needs in technique
assessment. Our goal was to first identify gaps and opportunities (for-                            Keypoint               MHR Index               Chain Role
mative assessment) that would drive our tool’s design and development;                             Pelvis                 0                       Root
after which we would re-interview these experts for their feedback                                 Spine1                 34                      Spinal chain
                                                                                                   Spine2                 35                      Spinal chain
(summative evaluation, Section 5). The entire study was conducted
                                                                                                   Spine3                 36                      Spinal chain / arm branch root
at Autotake Developers Private Limited when the lead author was em-
                                                                                                   Neck                   109                     Spinal chain
ployed there, and which did not require IRB approval for non-clinical                              Head                   125                     Spinal chain terminus
human-subjects research. Informed consent was sought from each                                     L/R Shoulder           74 / 38                 Arm chain root
participant before the study. Participants were not compensated.                                   L/R Elbow              75 / 39                 Arm hinge (8◦ –176◦ )
Participants. We interviewed eleven cricket experts (P1–P11; 9 males,                              L/R Wrist              76 / 40                 Arm chain end-effector
2 females) recruited through targeted outreach and snowball sam-                                   L/R Hip                17 / 1                  Leg chain root
pling [33]. These included a performance analyst (P1), a captain                                   L/R Knee               18 / 2                  Leg hinge (6◦ –178◦ )
(P2), coaches (4: P3, P9–P11) and players (5: P4–P8). Relevant                                     L/R Ankle              20 / 5                  Leg chain node
professional experience ranged from 8 to 35 years (median: 10). All                                L/R Foot               23 / 7                  Leg chain end-effector
participants had experience reviewing batting footage and reported                         Analysis. We transcribed the audio recordings and segmented the tran-
familiarity with commercial sports analysis tools as part of their coach-                  scripts into smaller units. We then conducted open coding [9], applying
ing workflows. They have been involved in cricket-related activities                       a constant comparison approach [15] by systematically comparing each

                                                                                       3

segment with others to identify similarities and group related segments           corrections, allowing users to apply and refine quantitative interventions
into categories. These categories were further organized into broader             seamlessly within a single analysis environment.
themes through iterative analysis. We also employed theoretical sam-              G8. Maintain transparency, user control, and workflow states -
pling [15] to identify underrepresented or emerging categories and                Automated actions should be inspectable, reversible, and overridable.
refined them through repeated discussions within the research team.               The system must support session persistence, allowing users to save,
                                                                                  compare, and manage edited motion sequences over time.
3.2   Findings from Formative Interviews
Coaching practice remains largely observational, with limited ac-                 3.4     Technical Implementation
cess to quantitative analysis. Participants relied on observation or              To achieve these design goals, we first describe the technical system
slow-motion video replay and verbal feedback rather than quantitative             architecture (Figure 2), comprising four layers as described next.
data, consistent with prior work [16, 25]. As P9 noted, “Right now,
we don’t have any technique [tool]. We just tell verbally–keep your               3.4.1    Pose Reconstruction and Identity Tracking
head straight, shoulder down to the ball.” These limitations, espe-
                                                                                  Raw footage is submitted through an upload endpoint that dispatches
cially at grassroots and academy levels, highlight the need for low-cost,
                                                                                  the video to a multi-person 3D pose estimation pipeline. The backend
accessible biomechanical feedback [6, 54].
                                                                                  produces two artefacts per frame: a skeletal joint array in camera-
Technique analysis happens in training, not during matches. All                   relative 3D coordinates [22] and a textured mesh [68]. Joint coordinates
participants noted technique analysis occurs during training rather than          are transformed into a pelvis-centred coordinate system and remapped
competition, consistent with prior literature [32]. In fact, P3 warned            to leading/trailing-side labels according to batter handedness. This
that if you go into the match thinking [about changing a technique],              representation is used for metric computation, editing, and AI feedback.
it’s over — you’re not [going to] score runs. You [need] 6 months to              A central challenge in multi-person scenes is maintaining stable identity
change [a technical habit].” This suggested a need to persist analytic            assignment for the batter across frames that may also contain umpires
artifacts over time for a comprehensive review in the future.                     or fielders [8, 53]. Detector-assigned identities are often inconsistent
Communicating the magnitude of a correction is a challenge. Sev-                  across frames due to occlusions and viewpoint changes [45]. To address
eral participants identified the inability to precisely quantify how much         this, we employ a greedy spatial proximity tracker that propagates
a joint needs to move as a core difficulty, echoing challenges in trans-          identity based on temporal coherence in 3D space [2].
lating biomechanical data into actionable coaching cues [17, 26]. P1                  Detected subjects are matched greedily across frames using pelvis-
described workarounds involving frame-by-frame manual annotation                  centroid Euclidean distance with a maximum assignment thresh-
in analysis software, noting that shot-type categorisation still requires         old (G1). Unmatched detections initialise new tracks, while unmatched
manual tagging. P3 observed that the credibility of a correction depends          tracks are retained or discarded based on temporal continuity. The
on demonstrating it physically rather than merely describing it. The              complete formulation is provided in Appendix A.1.
exact displacements would make it significantly easier to communicate                 Note that PoseForge’s key feature is to enable coaches to perform
precise correction magnitudes to players.                                         "what-if analysis" on the reconstructed pose and not perform pose re-
Coaches distinguish objective biomechanical errors from subjec-                   construction itself. To perform pose reconstruction, PoseForge utilizes
tive stylistic preferences. Participants viewed technique as a mix of             MHR which reports a masked data2model fitting error of 4.1mm on the
objective fundamentals and subjective style. While philosophies varied,           3DBodyTex benchmark. As of November 2025, MHR is the state of
they consistently identified body balance, stable head position, and              the art in parametric human modeling [22, 49]. As a result, PoseForge’s
joint alignment as universal fundamentals. P3 noted that You cannot               pose reconstruction accuracy is exactly MHR’s accuracy.
tell an unorthodox player to bat like Virat Kohli. You have to establish              The frame viewer also renders a 2D pose overlay generated using
a baseline that matches their style.” This motivated low-level objective          Google’s MoveNet pose estimation model1 , through TensorFlow.js for
kinematic metrics while preserving high-level coach control.                      comparison with the reconstructed 3D skeleton.
                                                                                  Skeletal topology and joint hierarchy. The MHR pipeline [22] esti-
3.3   Design Goals                                                                mates positions for 127 joints, but the system operates on a reduced
                                                                                  set of 19 anatomically meaningful keypoints organised into a rooted
We derived eight design goals from our formative interviews and our               kinematic tree [40]. The root is the Pelvis (J0), from which two chains
own assessment of the capabilities we aim to support in PoseForge.                descend: a spinal chain through Spine1 → Spine2 → Spine3 → Neck
G1. Track identities across multi-person scenes - The system should               → Head, and bilateral leg chains through Hip → Knee → Ankle →
detect and tract the target athlete in scenes containing other individuals,       Foot. From Spine3, bilateral arm chains branch outward through Shoul-
ensuring the reconstructed motion reflects a single continuous subject.           der → Elbow → Wrist. Table 1 lists the 19 keypoints, their MHR
G2. Reconstruct and visualize kinematic motion data - The system                  indices, and their role in the constraint pipeline.
should synchronize raw video with reconstructed 3D skeletal motion,                   Bone lengths ℓi j for each connected pair (i, j) are computed from the
supporting interactive spatial exploration of the same.                           first frame of the session and cached as the rest lengths that subsequent
                                                                                  IK solves and bone-length preservation passes enforce. This reference
G3. Support metric-grounded technique assessment - The system                     measurement makes the constraint formulae in Appendix A indepen-
should compute kinematic metrics graded against baseline ranges, pre-             dent of stature and avoids re-parameterisation across sessions [4].
senting them in a format that is easily interpretable by coaches and
athletes without a biomechanics background.                                       3.4.2    Kinematic Metric Computation and Grading
G4. Facilitate domain-specific metric editability and extensibility -             At each frame, the system computes a fixed set of upper- and lower-
The system should allow users to customize existing metrics or define             body metrics from the 3D joint array. Metric definitions are summarised
new ones that align with their coaching practices and inquiries.                  in Table 2. Joint-angle metrics are computed from the angle between
G5. Enable a kinematically plausible corrective simulation - The                  adjacent skeletal segments, rotational metrics are computed from the
system should allow practitioners to perform “what-if” analyses by sim-           orientation of bilateral joint axes relative to the pelvis-centred coordi-
ulating posture corrections that respect human anatomical constraints.            nate frame, and distance-based metrics are computed using Euclidean
G6. Support multiple interaction modalities - The system should sup-              distances between the corresponding keypoints. Distance-based mea-
port multiple interaction modalities (e.g., direct manipulation, natural          sures are normalised by the athlete’s standing height (estimated from the
language) to support expert as well as novice users.                              hip-to-head chain) to ensure comparability across players (G3) [17, 20].
 G7. Close the loop between feedback and quantitative intervention                  1 https://blog.tensorflow.org/2021/05/next-generation-pos

- Coaching suggestions should translate directly into actionable posture          e-detection-with-movenet-and-tensorflowjs.html

                                                                              4

         © 2026 IEEE. This is the author’s version of the article that has been published in IEEE Transactions on Visualization and
         Computer Graphics. The final version of this record is available at: xx.xxxx/TVCG.202x.xxxxxxx/
Table 2: Biomechanical metrics with definitions, phase emphasis and grading bands. Upper and lower-body metrics are grouped for compact
presentation. All angular values are in degrees; head position in centimetres; width and length values are height-normalised ratios in metres.

 Metric                        Definition                                                     Important Phase          Elite              Great              Good       Average         Poor
 Upper Body Metrics
                                 −−−−−−−−−−−→
 Trunk Inclination (◦ )        ∠(Pelvis → Spine3, Vertical)                                   Pre-Backlift             62–77             77–85               55–62       45–55       <45 or >85
 Shoulder Rotation (◦ )        Angle between shoulder axis (L/R Shoulder) and pelvis axis     Backlift to Contact      25–55             55–70               15–25        0–15           <0
 Front Elbow Angle (◦ )        ∠(Shoulder, Elbow, Wrist)                                      All Phases              100–130           130–145             85–100       70–85       <70 or >145
 Head Position (cm)            Lateral displacement of Head from Pelvis centreline            All Phases              −10 to 5            5–10              10–20        20–30          >30
 Lower Body Metrics
 Front Knee Angle (◦ )         ∠(Hip, Knee, Ankle)                                            Backlift to Contact      140–155           155–165             130–140     120–130    <120 or >165
 Stance Width (m)              Euclidean distance between L/R Ankles                          All Phases              0.40–0.55   0.35–0.40 or 0.55–0.60    0.30–0.35   0.25–0.30   <0.25 or >0.60
 Hip Rotation (◦ )             Angle between hip axis (L/R Hip) and batting axis              Backlift to Contact       30–55             55–65               20–30       10–20          <10
 Stride Length (m)             Anteroposterior distance between leading and trailing ankles   All Phases              0.20–0.45         0.45–0.55           0.55–0.65   0.65–0.80   <0.20 or >0.80
 Front Foot Orientation (◦ )   Angle between leading foot direction and batting axis          All Phases             −45 to −35        −35 to −25          −25 to −15   −15 to −5   >−5 or <−45

Grading bands (Table 2) are derived from prior 3D kinematic analysis                                      Laplacian trajectory regularisation. This ordering was selected to pre-
of the off-side front foot drive [59].                                                                    serve anatomical validity while maintaining temporal coherence. De-
   Metrics are evaluated within their most diagnostically relevant move-                                  tailed formulations are provided in Appendix A.8.
ment phases [58]: Pre-Backlift (setup), Backlift to Contact (down-
swing), and All Phases (throughout motion). Each metric is mapped                                         3.4.5      Natural Language and AI-Assisted Editing
to a five-level ordinal scale using these ranges. Baseline metric curves                                  To support diverse users — analysts, amateur players, and fans — the
from the original motion are rendered as dashed overlays alongside                                        system incorporates a feedback agent that interprets kinematic metrics
edited curves, enabling visualisation of the applied corrections.                                         and generates phase-aware coaching suggestions, and a pose edit-
3.4.3 Custom Metric Definition                                                                            ing agent that converts natural-language instructions into executable
                                                                                                          joint-displacement specifications (G6) (Appendix B). Both agents are
To support diverse coaching needs and shot variations [42], the system                                    powered by llama-3.3-70b-versatile [62], served via the Groq
provides a metric editor for defining new metrics or modifying existing                                   API [27] and orchestrated using LangChain [14].
ones (G4). A metric specification includes the type (joint angle or inter-
joint distance), selected joints (Table 1), editable grading thresholds, an                               Feedback Agent. This agent is triggered when a metric is graded
optional phase mask, and a display label.                                                                 Average or Poor within its phase window (Table 2). For each triggered
   Custom metrics inherit the same temporal visualization, phase-aware                                    metric, the system passes its name, value, grade, phase, handedness,
rendering, and feedback generation as the built-in metrics (Table 2).                                     and semantic description to the LLM. It uses a structured prompt [37]
Existing metrics can also be reconfigured—for example, adjusting Elite                                    encoding metric semantics, phase boundaries, and grade ranges used
thresholds for junior players—without changing the default definitions.                                   during metric computation, grounding feedback in the same biome-
                                                                                                          chanical criteria, to generate concise coaching suggestions following
3.4.4 Pose Editing with Kinematic Constraints                                                             augmented feedback principles [55]. Responses are constrained in
                                                                                                          length and format. Suggestions are generated asynchronously per met-
To enable corrective simulation, experts can manipulate joint positions
                                                                                                          ric, each rendered inline with an Apply button that forwards the request
directly in the skeletal structure through the editing interface described
                                                                                                          to the pose editing agent and constraint pipeline (Section 3.4.4).
in Section 3.5.3 (G5). A displacement applied to a selected keyframe is
propagated to all frames within the affected motion interval dynamically                                  Pose Editing Agent. This agent accepts typed/voice input and converts
before constraint resolution, producing a temporally coherent correction                                  it into a JSON object. The prompt encodes joint definitions (Table 1),
sequence rather than an isolated pose edit. All edits are subject to a                                    current 3D joint states, metric context (Table 2), axis semantics, and safe
layered constraint pipeline applied after each drag event.                                                edit constraints (0.005–0.06 m). The model accordingly reasons over
Forward And Backward Reaching Inverse Kinematics (FABRIK).                                                the user instruction and current biomechanical state when generating
The core of the constraint pipeline is the FABRIK algorithm [4]. In-                                      edits. Outputs are validated against kinematic constraints: infeasible
dependent FABRIK chains are maintained for the spine, arms, and                                           edits are clipped and flagged. Both agents maintain a short conversation
legs using bone lengths. When a joint is edited, the corresponding                                        history to resolve references across successive instructions [10].
chain is solved iteratively while preserving anatomical structure. The
                                                                                                          3.4.6      Implementation
formulation is provided in Appendix A.2.
Bone-length preservation. Following inverse kinematics, all con-                                          PoseForge is a React-based [44] web application. The 3D pose visuali-
nected skeletal segments are re-normalised to their session-specific rest                                 sation and mesh rendering pipeline is implemented using Three.js [12],
lengths to eliminate numerical drift, as formulated in Appendix A.3.                                      with GLTF models loaded via the GLTFLoader extension. Natural
                                                                                                          language voice input is handled through the Web Speech API [63].
Hinge joint limits. Elbows and knees are constrained to physiologically
feasible angular ranges after each inverse-kinematics iteration. Joint-                                   3.5       Design Process and User Interface
angle computation and clamping are described in Appendix A.4.
                                                                                                          To achieve our design goals, we iteratively explored how to structure,
One Euro Filter for temporal smoothing. Edited trajectories are
                                                                                                          visualize, and interact with the kinematic data. We began with low-
smoothed using the One Euro Filter [13] to reduce jitter while pre-
                                                                                                          fidelity hand-sketches and Figma wireframes to quickly refine layout
serving responsiveness. Parameters were empirically tuned for cricket
                                                                                                          flows, followed by rapid software prototyping to evaluate library capa-
batting motion. The filter formulation is provided in Appendix A.5.
                                                                                                          bilities and technical feasibility. The resulting PoseForge user interface
Reference-motion pullback. To prevent unrealistic deviations from                                         (Figure 1), comprising five main views is described below, followed by
the original motion, edits are progressively blended back toward the                                      alternate design considerations and key trade-offs in Section 3.6.
reference trajectory as temporal distance from the edited keyframe
increases. The formulation is provided in Appendix A.6.                                                   3.5.1      Session Configuration Panel
Foot-plant stabilisation. Detected planted-foot segments are stabilised                                   The top-left panel handles session setup as shown in Figure 1(a). An
toward their original positions to preserve ground contact during editing.                                upload control accepts a batting video and, on completion, populates a
The formulation is provided in Appendix A.7.                                                              list of detected persons for selection, ensuring the practitioner analyses
Pipeline composition. After each drag-release event, PoseForge ex-                                        a consistent individual rather than an artefact of multi-person detector
ecutes the following stages: (1) FABRIK solving, (2) bone-length                                          ordering (G1). Practitioners then specify batsman handedness, shot
preservation, (3) hinge-joint clamping, (4) temporal smoothing, (5)                                       type from a vocabulary of 24 cricket strokes, camera view, and athlete
reference-motion regularisation, (6) foot-plant stabilisation, and (7)                                    anthropometrics before triggering downstream processing.

                                                                                                      5

                                                           Frame 11 (Current) - User edits the pose

                   Frame 1                   Frame 6                                                  Frame 16               Frame 21




                                        Edits are propagated                                     dynamically across frames

Figure 3: Interactive 3D visualization with joint-level editing controls: corrected pose (silver) is overlaid on the original motion (gray); edits applied at
selected keyframes are propagated dynamically across the motion sequence to produce temporally coherent, anatomically plausible corrections.

3.5.2   Frame Viewer Panel                                                         input for precise corrections. The AI chat assistant (Ü) exposes the
The frame viewer presents the decoded video frame at the current                   same editing capability through natural language and voice input for
playback position alongside playback controls for jump-to-start, jump-             practitioners who prefer domain-familiar coaching language (G6).
to-end, single-frame stepping, and play/pause as shown in Figure 1                    Undo () and Redo (») controls step through a joint-array snap-
(b). A horizontal slider maps the full frame range to a drag target                shot history. A Show Changes overlay lists, for each modified frame,
and acts as a cross-panel temporal filter: advancing it or clicking any            joints that deviated from the original pose by more than 2 mm, their
metric trend curve simultaneously updates the video frame, the 3D joint            displacement magnitudes, and signed per-axis deltas in athlete-relative
scene, and the cursor on every metric plot, keeping video evidence and             terms. A Save control (Ö) opens a naming dialog that persists the
reconstructed motion synchronised (G2). A Show Pose Overlay toggle                 current edited sequence to the Saved Works Panel.
allows users to display or hide the detected 2D keypoints over the video
frame, providing an optional visual reference during inspection.


                                                  Backlift-to-Contact Phase
                                                  (Bat Downswing)




                                              Subphase with Poor
                                              Shoulder Rotation
                                                 Applies the suggested
                                                 change to skeleton
                 Tooltip shows on clicking



Figure 4: Metric Panel with AI Suggestion: Visualization of computed
kinematic metrics with grading and temporal trends, accompanied by
context-aware coaching suggestion generated to guide corrective action.            Figure 5: Add Custom Metric Popup: Interface for defining a new kine-
                                                                                   matic metric by selecting skeletal points, choosing metric type (angle or
3.5.3   3D Visualisation Panel                                                     distance), specifying key movement phases, and configuring grading.

The 3D panel is the primary surface for skeletal inspection and editing.
                                                                                   3.5.4   Metric Analysis Panel
It renders a Three.js scene showing either the reconstructed skeleton—
joint spheres connected by tapered bone cylinders—or a textured .glb               The metric analysis panel occupies the lower half of the interface, split
mesh, toggled via a view-switch control (+) as shown in Figure 1                   into Upper Body and Lower Body sub-panels (Figure 1(d)). Metrics
(c). A ghost overlay (4/6) renders the original unedited skeleton at               are displayed as cards in a two-column grid, each showing the met-
reduced opacity alongside the edited version, providing a continuous               ric name, current frame value with a five-level grade badge (G3), a
spatial reference for applied corrections. Arcball orbit, roll, and zoom           temporal trend curve, and—when graded Average or Poor during its
are shared across both views so that switching preserves the current               important phase—an inline coaching suggestion with an Apply control
viewpoint. A reset control (M) restores both the viewpoint and joint               that translates feedback into a directly executable joint correction (G7)
positions to their original values.                                                (Figure 4). Each trend curve overlays the edited series as a solid colour-
    In view mode, hovering over a joint displays a pop-up naming it                graded line against a dashed white baseline (G8), with grade-band
by its batting-side label and listing the metrics that involve it. In edit         background shading, phase-darkening outside the diagnostic window,
mode, clicking a joint renders a three-axis gizmo; dragging an axis                and violet/pink markers for the estimated backlift and contact frames
translates the joint through the full IK constraint pipeline, ensuring             respectively. Clicking any curve point synchronises the frame viewer
kinematic plausibility (G5). Edits are propagated dynamically across               and 3D scene to that frame, while a help control (®) reveals the metric
the motion sequence through inverse kinematics, producing smooth,                  description and full grade table.
coherent corrections while preserving the user-specified modification at              Custom metrics can be added via an Add Custom Metric card (),
the edited keyframe, as shown in Figure 3. A numeric keyframe panel in             where practitioners select joints from a schematic skeleton, choose
the lower-left corner shows the selected joint’s (x, y, z) coordinates and         angle or distance type, set grade thresholds on an interactive gradient
signed per-axis displacement in centimetres, and accepts direct numeric            slider, and optionally restrict evaluation to specific swing phases (Fig-

                                                                               6

       © 2026 IEEE. This is the author’s version of the article that has been published in IEEE Transactions on Visualization and
       Computer Graphics. The final version of this record is available at: xx.xxxx/TVCG.202x.xxxxxxx/
ure 5). Built-in metrics are equally reconfigurable via an edit control         Subscenario 1a: Improving Through AI Suggestions - Ravi reads
(x), enabling norm adjustments for different shot types, age groups, or         the inline suggestion on the Front Elbow Angle card — “The leading
coaching philosophies (G4). A legend bar above both sub-panels keys             elbow is collapsing too early — try to keep it higher and more extended
the baseline line, grade colours, and phase markers.                            through the hitting zone” — and clicks Apply. He works through the
                                                                                remaining flagged metrics sequentially, using the ghost overlay after
3.5.5 Saved Works Panel                                                         each correction to develop a spatial sense of the target posture. He saves
The Saved Works Panel provides persistent sequence management as                the corrected sequence, takes it to his next net session on a tablet, and
shown in Figure 1 (e). Each saved sequence is a named card showing its          re-uploads new footage to track whether his live metrics have moved
title, creation timestamp, and frame count. Clicking a card atomically          toward the corrected reference, iterating across sessions.
restores the edited joint array, modification log, and metric state into        Subscenario 1b: Side-by-Side Comparison with an Elite Player -
the active session, immediately updating the 3D scene, trend curves,            After several sessions, Ravi uploads a professional batter’s cover drive
and coaching suggestions. Sequences are persisted to browser-local              clip, saves it as “Elite Reference”, and uses the comparison view to
storage under a per-athlete key, ensuring that saved work survives page         render both skeletons simultaneously in 3D. At the contact frame, he
reloads and is scoped to the currently selected person. In addition to          observes that the elite batter’s trunk inclination is more forward, and
the edited pose sequence, PoseForge stores session metadata including           the shoulder line stays closed longer. He selects Shoulder Rotation and
the batsman’s handedness, shot type (selected from a vocabulary of 24           confirms that the reference curve stays in the Elite band throughout
cricket strokes), camera view, and athlete anthropometrics. On load, the        backlift-to-contact while his own breaches Average. He adjusts his
joint array is deep-cloned into the active buffer and the undo history is       skeleton toward the reference posture using the gizmo controls and
cleared to prevent cross-sequence state leakage, ensuring that corrected        saves the result as a corrective target for his next training block.
postures can be preserved, revisited, and shown directly to athletes as a
reusable coaching reference (G8).                                         4.2 Scenario 2: Multi-Metric Comparative Assessment
3.6 Alternate Design Considerations                                       Consider Aditya is a sports science analyst preparing pre-tournament
                                                                          technical reports on three senior batters. Reviewing the first player’s
Throughout our design process, we also navigated several key design straight drive, he finds Stance Width graded Average and Front Knee
trade-offs, as described next.                                            Angle Poor, with the angle dropping below 120◦ at contact.
3D Inspection and Editing. Early prototypes highlighted joints using          He opens the custom metric editor and defines a new angle metric
red and green, but practitioners confused these colors with the system’s — “Back Foot Orientation” — using the trailing hip, ankle, and foot
performance grading. We therefore adopted a neutral grey-and-blue keypoints, sets the Elite band to 25◦ –45◦ , and restricts phase emphasis
palette for the skeleton, separating editing from performance semantics. to backlift-to-contact. The metric appears in the lower-body grid and
We also reduced visual clutter by displaying only the 19 biomechan- shows the back foot drifting outside the Elite band during the down-
ically relevant keypoints (Table 1) instead of all 127 reconstructed swing. He repeats the workflow for the remaining players, exporting
joints, improving readability while retaining the information required temporal curve snapshots from each session and compiling them into a
for coaching and editing.                                                 comparative report grounded in quantitative grade-band evidence.
Comparing Original and Edited Motion. We considered replacing
                                                                          4.3 Scenario 3: Data-driven Season Review
the original motion with the edited sequence after each modification,
but practitioners found it difficult to judge the magnitude and direction Consider Sanjay is a batting coach at a professional franchise who
of corrections from memory. Instead, PoseForge simultaneously visu- uses the system as a longitudinal tracking platform across a six-month
alizes the original and edited poses and overlays the baseline metric season. At the start, he uploads footage of each player’s primary strokes
trends, enabling direct comparison of posture changes throughout the under controlled net conditions and saves sessions using the naming
editing process (G8). A Show/Hide toggle allows practitioners to re- convention “[Player] — [Shot] — Pre-Season Baseline”. Every four
veal the original pose when comparing edits or hide it to reduce visual weeks, he re-uploads post-match block footage and reloads the baseline
clutter during detailed inspection.                                       session, using the dashed overlay to track metric trajectories over time.
                                                                              For one player whose front knee angle deteriorates from Good pre-
Temporal Metric Exploration. We evaluated both a single chart with
                                                                          season to Poor by the final block, he defines two additional custom
toggleable metrics and dense overlapping multi-series plots (G2), but
                                                                          metrics - a “Weight Transfer Index” and a “Back Foot Pressure Proxy”
neither supported rapid comparison across metrics. We instead adopted
                                                                          - to investigate the fatigue hypothesis. At season’s end, he reviews
dedicated, always-visible sparkline-style charts for each metric, ar-
                                                                          the full archive of saved sequences in chronological order and exports
ranged as a dense grid despite the larger screen footprint. This design
                                                                          grade-band annotated curve snapshots for each player, entering pre-
preserves an overview of all metrics while allowing practitioners to
                                                                          season camp with a player-by-player record of which metrics degraded,
identify trends and outliers without interaction. To strengthen the con-
                                                                          in which phase, and at what point in the season.
nection between metric trends and body movement (G3), every point
on a sparkline synchronizes the video frame and 3D pose, allowing 4.4 Scenario 4: Correcting a Postural Deviation
practitioners to immediately inspect the corresponding posture.
                                                                          Consider Priya, an inexperienced batting coach, observes her player
Performance Context in Metric Views. Since each kinematic met- edging cover drives to slips. She uploads footage, selects Shoulder
ric is only meaningful during specific movement phases, the interface Rotation, and sees a pre-contact peak graded Poor. The feedback
must communicate both timing and performance quality. Tooltips and suggests: “The leading shoulder is opening too early — keep it closed
separate phase tracks either increased interaction or consumed addi- until the ball reaches the hitting zone.”
tional space. Instead, we integrated both directly into the charts using      She uses the natural-language editor to move the shoulder line back.
background grade bands (Elite–Poor) and dimming outside the metric’s Using the Show Changes overlay, she verifies adjustments: +3.2 cm
diagnostic phase, enabling practitioners to interpret movement timing anterior-posteriorly and −1.4 cm laterally at the shoulder, with the
and performance quality at a glance without additional interaction.       elbow shifting +1.8 cm anteriorly. Satisfied with the plausibility, she
                                                                          confirms the curve now falls within the Great band.
4 U SAGE S CENARIOS
                                                                              She saves the sequence as “Cover Drive — Shoulder Fix” and
4.1 Scenario 1: Self-Directed Learning by a Novice Batter                 reviews it with the player in the next session. She then reloads it with
Consider Ravi is a 17-year-old club cricketer practising the cover drive new footage to check if the correction persists.
independently, without access to a coach. He uploads a side-view
clip of him playing cover drive, and browses the metric cards using 5 E VALUATION : F EEDBACK FROM C RICKET E XPERTS
the tooltip descriptions to understand. The system flags Front Elbow To understand how PoseForge can support practitioners in their batting
Angle, Front Knee Angle, and Trunk Inclination as Poor or Average.        technique analysis workflows, we conducted evaluation sessions with

                                                                            7

 the same eleven cricket experts who participated in the formative study,            visually increased player confidence compared with verbal instruction
 across the four sessions described in Section 3.1. Each session included            alone: “When a coach just says it, a player asks, how? But when you
 a guided live demonstration of the prototype using footage of a cover               show it — that’s when there is belief.”
 drive played by a professional batter, followed by a discussion.                        Joint editing via the gizmo was described as intuitive by P3 and P5,
    The qualitative data from these discussions were analyzed using the              though P7 noted that non-technical users would not think in joint-by-
 same iterative thematic analysis and constant comparison approach em-               joint terms: “I wouldn’t go to a player and say increase the angle of
 ployed in the formative study to ensure consistency across our findings.            your knee. You have to say something they will understand,” motivating
 Participants were asked to reflect on the following topics:                         the inclusion of natural language editing alongside direct manipula-
                                                                                     tion. The chat assistant was demonstrated across all sessions using the
  1. “Does PoseForge’s joint-based editing workflow match how you reason             command “drop the front wrist by 5 centimetres,” which P1 found to
      about correcting a batter’s technique?”                                        produce realistic whole-body adjustments: “The front wrist has been
  2. “How useful and cricket-specific are the AI-generated coaching sugges-          dropped, the back elbow has been stretched, and the foot has moved a
      tions? How would you balance them with your own coaching intuition?”           little bit.“ He consequently preferred natural language interaction over
  3. “Are the provided biomechanical metrics and grading bands sufficient for        axis-aligned gizmo control for coaching tasks.
      evaluating batting technique? Would you require additional or customiz-
      able metrics?”                                                                 5.2.3 Metric Analysis Panel
  4. “Does the edited motion remain realistic after corrections are propagated
      across frames, and how does this affect your trust in the system?”
                                                                                     Reactions to the metric cards and temporal curves were positive but
  5. “How well could PoseForge integrate into your existing coaching work-           accompanied by important nuances. P1 raised the most substantive
      flow, and what additional capabilities would improve its practical use?”       critique, arguing that showing raw angular graphs to a coaching user
                                                                                     adds a difficulty: “Showing shoulder angle is of no value for that user.
                                                                                     But how you interpret and display it — that is going to be important.”
 5.1 General Feedback on PoseForge
                                                                                     He suggested the system should synthesise multiple metric signals into
“This system is really good [what you have made], and I think it would               actionable coaching suggestions in cricket-familiar language: “When
 really help a lot of coaches at the grassroots level.” — P2                         you have 4 or 5 base-level suggestions, your model should be able to
     Overall, participants found PoseForge useful, particularly the quan-            give an actionable solution which a batter can actually start to use,”
 tification of metrics previously assessed only by eye, the ability to do a          citing trigger movement timing as the kind of phrase the system should
 what-if analysis and communicate corrections through the pose editing               work toward rather than “increase your elbow angle by 5 degrees.” This
 interface, and its application in the amateur level. Recurring concerns             critique was directly addressed by the feedback agent, which translates
 centred on the dynamics involved in playing the same shot under dif-                metric deviations into concise coaching language.
 ferent conditions and ball types, and the importance of player-specific
 rather than universal grading norms.                                                5.2.4 Custom Metric Editor
     All participants acknowledged the value of moving from observa-                 The custom metric editor received uniformly positive reactions across
 tional technique assessment to quantified, frame-level analysis. P1                 all sessions. P4 found the slider interface for defining grading bands
 stated that while experienced coaches and analysts can pick up small                flexible and intuitive, suggesting it would allow coaches to encode
 deviations after watching thousands of videos, the tool would be par-               norms that differ from published reference ranges. P2 described the
 ticularly valuable for practitioners who “don’t have an extensive idea              overall editor as “done amazingly — you’ve got the main parts down
 of everything — these tools will definitely help.” P2 also noted that               quite well.” P9 noted that the feature addresses his key reservation
 such a system could extend to “the complete grassroots level, where                 about universal metrics: “These tools will help coaches who have their
 somebody is just learning to play cricket,” emphasising its value for               own set of kinematic evaluation techniques.”
 players with limited prior technical understanding. P2 described the
 overall experience as a ‘game changer,’ noting: “I’ve never looked at               5.2.5 Saved Works and Workflow Integration
 cricket like this, especially for batting. It has always been listening to          All participants identified the Saved Works panel as addressing a gap
 coaches and personal experience.” P9 welcomed the tool’s potential to               in their current workflows. P1 confirmed that saving and reloading cor-
 improve player outcomes, noting that adoption depends on whether a                  rected sequences would meaningfully reduce preparation time before
 coach is “secure enough to want to improve — if you are, you will use it.”          player feedback sessions. P9, P10, and P11 identified the post-session
 P10 and P11 responded positively to the phase-aware temporal curves                 debrief as the most natural integration point, with P10 noting that
 and the ability to save and reload sessions, identifying the post-session           reloading a sequence on a tablet at the ground — rather than email-
 debrief as the primary integration point.                                           ing a static report — would represent a meaningful improvement in
 5.2 View-Specific Feedback                                                          communication. P2 raised the possibility of longitudinal use: “Moving
                                                                                     forward, if you guys can show how a player has improved over time
 5.2.1 Session Configuration and Frame Viewer Panel                                  using these sequences, I think that would be very valuable,” directly
 Participants immediately understood the session configuration parame-               validating the persistence and reusability design in G8.
 ters as meaningful context for technique assessment. P2 raised whether
 delivery speed and ground conditions should be added as parameters,                 5.3 Technical Evaluation of AI Agents with Experts
 observing that “if you see Kohli play the cover drive against someone               Cricket coaching relies on nuanced, often implicit natural-language
 fast, it would just be a punch — because there’s that much speed on the             instructions (e.g., “don’t let the elbow dip”), making it essential to eval-
 ball, all he has to do is time it. But in the case of a medium-fast bowler,         uate whether such guidance can be accurately translated into precise
 he has to reach out towards the ball.” The frame slider and playback                kinematic edits and actionable feedback. We therefore conducted a
 controls were universally understood without instruction.                           technical evaluation with domain experts with two goals: (1) to collect
                                                                                     a diverse set of realistic natural-language coaching queries and corre-
5.2.2 3D Visualisation Panel                                                         sponding pose edits, and (2) to assess whether the system’s outputs
The skeleton view and ghost overlay elicited the most engaged reactions.             align with expert intent. As no objective ground truth exists for peda-
P5 confirmed the kinematic constraint system produced physically                     gogical technique correction for cricket, expert judgment was used as
plausible propagated edits: “You can’t just move the knee however you                the reference for evaluating correctness.
want — there are constraints applied, and that adds intelligence.” P7                   We invited two cricket experts to interact with PoseForge to per-
explained that the Show Changes overlay made correction magnitudes                   form natural-language-based pose corrections and review generated
explicit, addressing a longstanding communication challenge: “To be                  biomechanical feedback. Each participant interacted with four batting
able to say exactly how much the foot has moved — to that dot, that is               clips (two cover drives and two straight drives) over 20-minute sessions,
actually quite amazing.” P3 observed that demonstrating corrections                  producing a dataset of 50 unique pose editing queries and 30 unique

                                                                                 8

       © 2026 IEEE. This is the author’s version of the article that has been published in IEEE Transactions on Visualization and
       Computer Graphics. The final version of this record is available at: xx.xxxx/TVCG.202x.xxxxxxx/
feedback instances. This dataset covered a reasonably diverse range of           use. PoseForge’s feedback agent addresses this challenge by translat-
kinematic metrics, deviation magnitudes, batting phases, handedness,             ing metric deviations into concise movement-level coaching phrases.
and camera viewpoints. Each expert then also compared the system                 Participant feedback suggests that this translation layer plays a central
outputs against their intended corrections or ideal feedback and judged          role in making quantitative biomechanical information accessible and
whether the agent behavior matched their original intent. We present             actionable for practitioners without a biomechanics background.
aggregate findings below, while detailed input queries, system outputs,          Generalizing Beyond Cricket. While PoseForge is a case study on
and expert assessments are in Supplementary Material.                            cricket batting, the system’s core abstraction–editable human poses and
Pose Editing Agent. For each of the 50 queries, the system-generated             kinematic metrics–has broader applicability. Experts already suggested
JSON output was assessed against the expert-defined ideal correction             using PoseForge to other cricket skills such as fast bowling, where
along five dimensions: joint resolution (JR), axis correctness (AC),             more repeatable actions may support more stable kinematic metrics
magnitude plausibility (MP), frame targeting (FT), and multi-joint               and clearer corrective interventions. The same logic extends to other
coherence (MJC). Each dimension was rated as Correct, Partially Cor-             bat-and-racket sports, and more broadly to movement-centered settings
rect, or Incorrect, where Correct required agreement within predefined           such as rehabilitation or yoga, where practitioners reason about posture,
angular (±5◦ ) or positional (±2,cm) thresholds where applicable.                alignment, and controlled motion changes. In each case, the underlying
   Across all prompts, the agent correctly resolved intended joints in           pose-estimation pipeline can provide the reconstructed human motion,
47/50 cases, achieved correct axis selection in 45/50 cases, magni-              while the system designer or domain expert supplies the task-specific
tude plausibility in 37/50 cases, and frame targeting in 44/50 cases.            metric definitions, threshold ranges, and feedback rules that determine
Multi-joint coherence was evaluated for 14 applicable prompts, with 9            how the movement is graded and interpreted.
correct and 5 partially correct outcomes. Errors primarily stem from
                                                                                 Takeaways for Visualization and Visual Analytics. Our findings
ambiguous directional language and challenges in coordinating multi-
                                                                                 suggest several design implications for visual analytics systems that
joint adjustments. Overall, these results suggest that this agent can
                                                                                 support embodied movement analysis. First, quantitative measurements
reliably translate natural-language coaching instructions into plausible
                                                                                 should be translated into domain-familiar terms rather than presented
kinematic edits while respecting biomechanical constraints.
                                                                                 in isolation, so practitioners can immediately relate them to coaching
Feedback Agent. Each of the 30 system-generated coaching feedback                or correction. Second, interactive corrective simulation should be in-
instances was compared against an expert-defined ideal response and              tegrated with visual analysis, allowing users to explore hypothetical
assigned an overall compliance rating of Correct, Partially Correct, or          movement changes rather than only diagnose errors. Third, combin-
Incorrect. Experts additionally rated each response on five-point Likert         ing metric-driven reasoning with direct manipulation helps connect
scales for its accuracy, actionability, and clarity.                             quantitative evidence to concrete corrective action. Finally, synchro-
   Across all cases, the agent achieved 23/30 correct, 4/30 partially cor-       nized views of video, reconstructed motion, metrics, and AI feedback
rect, and 3/30 incorrect responses. Correct outputs typically identified         help balance biomechanical detail with cognitive accessibility, enabling
the underlying biomechanical issue and produced concise, actionable              practitioners to reason about movement across multiple levels of ab-
coaching suggestions. Partial and incorrect responses were primar-               straction. These implications extend beyond cricket to visual analytics
ily due to ambiguous directional reasoning or insufficient prescriptive          for other forms of human-motion analysis.
specificity. Overall, experts found the feedback effective in translating
biomechanical measurements into structured coaching guidance.
                                                                                 7   L IMITATIONS AND F UTURE W ORK
Expert Agreement on Ideal Postures. To assess consistency in expert-
defined targets, participants independently edited and saved their pre-          Dual-Pane Synchronized Comparison View. Participants (P1,
ferred batting poses for each phase. Despite variation in the exact              P2) suggested a dual-pane comparison mode for longitudinal self-
magnitude of corrections (e.g., how far to widen a stance), the experts          comparison and elite benchmarking, visualizing metric and motion
showed strong consensus on the direction of adjustments (e.g., stance            differences against prior performances or professional references. This
width, head position, knee alignment, shoulder orientation, and bal-             could enable LLM agents to propose corrections that progressively
ance). Disagreements largely reflected personal coaching styles rather           bridge the gap to the selected reference.
than conflicting biomechanical principles. This supports the notion that         Multi-View Reconstruction. PoseForge operates on monocular video
while no single canonical "ideal" posture exists in cricket, coaching            and therefore inherits limitations of single-view pose reconstruction. P1
corrections are firmly grounded in shared biomechanical fundamentals.            observed that some biomechanical characteristics like head movement
These findings demonstrate that PoseForge effectively supports objec-            and balance are often easier to evaluate from a front-facing camera
tive kinematic analysis while highlighting the need for future systems           angle. Future work could incorporate multi-view capture to improve
to accommodate multiple valid stylistic variants.                                robustness and reduce ambiguity, while also accounting for contextual
                                                                                 factors such as delivery speed, bowling type, and playing conditions.
6   D ISCUSSION
                                                                                 Pelvis-Centred Coordinate Representation. PoseForge represents
Democratising Kinematic Analysis using Video. A consistent re-                   motion in a pelvis-centred coordinate system, making biomechanical
action across all sessions was that the system’s single-video input              metrics invariant to the player’s global position on the pitch. While
meaningfully lowers the barrier to entry compared with professional-             appropriate for analysing stroke mechanics, this representation does not
grade setups that require force plates, inertial measurement units, or           preserve absolute translational movement, limiting analysis of batting
motion capture suits. One analyst noted that elite-level analysis cur-           actions involving substantial movement across the crease, such as
rently involves manual keypoint marking in dedicated software — a                stepping out to a spinner or advancing down the pitch. Future work
time-intensive process requiring specialist knowledge. A head coach              could address this through a hybrid local-global representation that
observed that local clubs do not have the time or the tools for systematic       jointly analyses technique and player movement.
analysis, and that any tool requiring hardware beyond a smartphone
camera would not be adopted at the club level. The system’s ability to
extract 3D skeletal data and compute kinematic metrics from a single             8   C ONCLUSION
monocular video directly addresses this barrier.                                 PoseForge is a browser-based system for kinematic analysis and correc-
Complementing, not Replacing, Coaching Intuition. A recurring                    tive simulation of cricket batting poses. It reconstructs 3D motion from
theme was that practitioners do not want a system that replaces their            monocular video, computes phase-aware metrics, and enables interac-
judgement; rather, they want one that provides a concrete foundation             tive editing with AI-driven feedback and correction agents. Evaluations
for it. One analyst captured this tension directly: metric graphs are            with players and coaches demonstrate its potential to make coaching
valuable as data, but their direct exposure to a coach adds a layer of           more quantitative, interpretable, and actionable, while highlighting
abstraction that distances the output from the language coaches actually         opportunities for improved transparency and broader metric coverage.

                                                                             9

S UPPLEMENTAL M ATERIALS                                                                  [17] K. Davids, C. Button, and S. Bennett. Dynamics of Skill Acquisition: A
                                                                                               Constraints-Led Approach. Human Kinetics, Champaign, IL, 2008. 4
PoseForge is available as open-source software at http://github.c
                                                                                          [18] R. B. Davis, S. Õunpuu, D. Tyburski, and J. R. Gage. A gait analysis data
om/DataVisards/PoseForge. The supplemental material includes a                                 collection and reduction technique. Human Movement Science, 10(5):575–
video demonstration of PoseForge, the complete evaluation results for                          587, 1991. doi: 10.1016/0167-9457(91)90046-Z 2
the skeleton editing agent (30 prompts), the complete evaluation results                  [19] S. L. Delp, F. C. Anderson, A. S. Arnold, P. Loan, A. Habib, C. T. John
for the feedback agent (50 representative metric cases), full prompts                          et al. Opensim: Open-source software to create and analyze dynamic
and expected outputs, and additional implementation details.                                   simulations of movement. IEEE Transactions on Biomedical Engineering,
                                                                                               54(11):1940–1950, 2007. doi: 10.1109/TBME.2007.901024 2
F IGURE C REDITS AND C OPYRIGHTS                                                          [20] J. S. Dufek and B. T. Bates. The evaluation and prediction of impact
                                                                                               forces during landings. Medicine and Science in Sports and Exercise,
We have utilized frames from publicly available YouTube content pub-
                                                                                               22(3):370–377, 1990. doi: 10.1249/00005768-199006000-00014 2, 4
lished by cricket.com.au (https://www.youtube.com/watch?v=                                [21] B. C. Elliott. Back injuries and the fast bowler in cricket. Journal of
GTPk7_OAhHw). These materials are used strictly for academic and                               Sports Sciences, 18(12):983–991, 2000. PMID: 11138988. doi: 10.1080/
non-commercial purposes. All rights belong to cricket.com.au.                                  026404100446784 2
                                                                                          [22] A. Ferguson, A. A. A. Osman, B. Bescos, C. Stoll, C. Twigg, C. Lassner
ACKNOWLEDGMENTS                                                                                et al. MHR: Momentum Human Rig. arXiv e-prints, p. arXiv:2511.15586,
We used Groq to help write and debug portions of PoseForge’s source                            Nov. 2025. doi: 10.48550/arXiv.2511.15586 2, 4
                                                                                          [23] J. C. Flanagan. The critical incident technique. Psychological Bulletin,
code; AI was not used for data analysis. We thank the members of the
                                                                                               51(4):327–358, 1954. doi: 10.1037/h0061470 3
DataVisards Lab at HKUST, cricket expert interviewees, and anony-
                                                                                          [24] I. M. Franks. The need for feedback. In Notational analysis of sport, pp.
mous reviewers for their feedback during various stages of this work.                          23–30. Routledge, 2004. 2
                                                                                          [25] W. D. Gilbert and P. Trudel. Learning to coach through experience:
R EFERENCES                                                                                    Reflection in model youth sport coaches. Journal of Teaching in Physical
 [1] N. Andrienko and G. Andrienko. Visual analytics of movement: An                           Education, 21(1):16 – 34, 2001. doi: 10.1123/jtpe.21.1.16 4
     overview of methods, tools and procedures. Information Visualization,                [26] P. Glazier. Movement variability in the golf swing. Research Quarterly
     12(1):3–24, 2013. doi: 10.1177/1473871612457601 2                                         for Exercise and Sport, 82(2):157–161, 2011. PMID: 21699094. doi: 10.
 [2] M. Andriluka, U. Iqbal, E. Insafutdinov, L. Pishchulin, A. Milan, J. Gall                 1080/02701367.2011.10599742 4
     et al. Posetrack: A benchmark for human pose estimation and tracking. In             [27] Groq. Groq API. https://groq.com, 2023. Accessed: 2026-02-06. 5
     2018 IEEE/CVF Conference on Computer Vision and Pattern Recognition,                 [28] J. Gudmundsson and M. Horton. Spatio-temporal analysis of team sports.
     pp. 5167–5176, 2018. doi: 10.1109/CVPR.2018.00542 4                                       ACM Comput. Surv., 50(2), art. no. 22, 34 pp., Apr. 2017. doi: 10.1145/
 [3] AnyBody Technology A/S. Anybody modeling system. https://www.an                           3054132 2
     ybodytech.com, 2024. Musculoskeletal simulation software. Accessed:                  [29] M. Hughes and I. M. Franks. Notational Analysis of Sport: Systems for
     2026-02-06. 2                                                                             Better Coaching and Performance in Sport. Routledge, London, UK, 2004.
 [4] A. Aristidou and J. Lasenby. Fabrik: A fast, iterative solver for the inverse             doi: 10.4324/9780203496039 1
     kinematics problem. Graphical Models, 73(5):243–260, 2011. doi: 10.                  [30] C. K. Ingwersen, C. Møller Mikkelstrup, J. N. Jensen, M. Rieger Han-
     1016/j.gmod.2011.05.003 2, 4, 5, 12                                                       nemose, and A. B. Dahl. Sportspose - a dynamic 3d sports pose dataset. In
 [5] A. Aristidou, J. Lasenby, Y. Chrysanthou, and A. Shamir. Inverse kine-                    2023 IEEE/CVF Conference on Computer Vision and Pattern Recognition
     matics techniques in computer graphics: A survey. Computer Graphics                       Workshops (CVPRW), pp. 5219–5228, 2023. doi: 10.1109/CVPRW59228.
     Forum, 37(6):35–58, 2018. doi: 10.1111/cgf.13310 12                                       2023.00550 2
 [6] S. Barris and C. Button. A review of vision-based motion analysis in                 [31] T. Isenberg, P. Isenberg, J. Chen, M. Sedlmair, and T. Möller. A systematic
     sport. Sports Medicine, 38(12):1025–1043, 2008. doi: 10.2165/00007256                     review on the practice of evaluating visualization. IEEE Transactions on
     -200838120-00006 2, 4                                                                     Visualization and Computer Graphics, 19(12):2818–2827, 2013. doi: 10.
 [7] R. Bartlett. Introduction to Sports Biomechanics: Analysing Human                         1109/TVCG.2013.126 2
     Movement Patterns. Routledge, London, United Kingdom, 2nd ed., 2007.                 [32] R. L. Jones, K. M. Armour, and P. Potrac. Understanding the coaching
     doi: 10.4324/9780203462027 1                                                              process: A framework for social analysis. Quest, 54(1):34–48, 2002. doi:
 [8] A. Bewley, Z. Ge, L. Ott, F. Ramos, and B. Upcroft. Simple online and                     10.1080/00336297.2002.10491765 4
     realtime tracking. In 2016 IEEE International Conference on Image Pro-               [33] L. C. Kahwati and H. L. Kane. Qualitative Comparative Analysis in Mixed
     cessing (ICIP), pp. 3464–3468, 2016. doi: 10.1109/ICIP.2016.7533003                       Methods Research and Evaluation. SAGE Publications, Inc., Thousand
     4                                                                                         Oaks, CA, 2020. doi: 10.4135/9781506390239 3
 [9] R. E. Boyatzis. Transforming qualitative information: Thematic analysis              [34] H. W. Kuhn. The hungarian method for the assignment problem. Naval
     and code development. Sage, 1998. 3                                                       Research Logistics Quarterly, 2(1-2):83–97, 1955. doi: 10.1002/nav.
[10] T. Brown, B. Mann, N. Ryder, M. Subbiah, J. Kaplan, P. Dhariwal et al.                    3800020109 12
     Language models are few-shot learners, 05 2020. doi: 10.48550/arXiv.                 [35] J. Lazar, J. H. Feng, and H. Hochheiser. Research methods in human-
     2005.14165 2, 5                                                                           computer interaction. Morgan Kaufmann, 2017. 2, 3
[11] C-Motion, Inc. Visual3d. https://www.c-motion.com/products                           [36] C. Lee, U. Gong, T. Lin, S. Zollmann, S. A. Epsley, A. Petway et al. VAIR:
     /visual3d, 2024. Biomechanical motion analysis software. Accessed:                        Visual Analytics for Injury Risk Exploration in Sports. In 2025 IEEE 16th
     2026-02-06. 2                                                                             Workshop on Visual Analytics in Healthcare (VAHC), pp. 22–28, 2025.
[12] R. Cabello. Three.js. https://threejs.org, 2010. Accessed: 2025-                          doi: 10.1109/VAHC69430.2025.00008 2
     12-31. 5                                                                             [37] C. Lee, H. Saiki, T. Lin, E. Ikeda, K. Suzuki, C. Zhu-Tian et al. Vistar:
[13] G. Casiez, N. Roussel, and D. Vogel. 1 C filter: a simple speed-based                     Virtual skill training with augmented reality with 3d avatars and llm
     low-pass filter for noisy input in interactive systems. In Proceedings of the             coaching agent. In Proceedings of the 2026 CHI Conference on Human
     SIGCHI Conference on Human Factors in Computing Systems, CHI ’12,                         Factors in Computing Systems, CHI ’26, art. no. 627, 16 pp. Association
     pp. 2527–2530. Association for Computing Machinery, New York, NY,                         for Computing Machinery, New York, NY, USA, 2026. doi: 10.1145/
     USA, 2012. doi: 10.1145/2207676.2208639 2, 5, 12                                          3772318.3790634 5
[14] H. Chase. LangChain. https://github.com/langchain-ai/langch                          [38] A. Lees. Technique analysis in sports: a critical review. Journal of
     ain, 2022. Accessed: 2026-02-06. 5                                                        Sports Sciences, 20(10):813–828, 2002. PMID: 12363297. doi: 10.1080/
[15] J. Corbin and A. Strauss. Basics of Qualitative Research: Techniques and                  026404102320675657 2
     Procedures for Developing Grounded Theory. SAGE Publications, Inc.,                  [39] J. Lin, S. Chen, X. Jin, J. T. Zhou, S. Dai, and J. Feng. Sportsgpt: An llm-
     Thousand Oaks, CA, 3 ed., 2008. doi: 10.4135/9781452230153 3, 4                           driven framework for interpretable sports motion assessment and training
[16] C. J. Cushion, K. M. Armour, and R. L. Jones. Coach education and                         guidance, 2024. doi: 10.48550/arXiv.2512.14121 2
     continuing professional development: Experience and learning to coach.               [40] M. Loper, N. Mahmood, J. Romero, G. Pons-Moll, and M. J. Black. Smpl:
     Quest, 55(3):215–230, 2003. doi: 10.1080/00336297.2003.10491800 4                         a skinned multi-person linear model. ACM Trans. Graph., 34(6), art. no.

                                                                                     10

        © 2026 IEEE. This is the author’s version of the article that has been published in IEEE Transactions on Visualization and
        Computer Graphics. The final version of this record is available at: xx.xxxx/TVCG.202x.xxxxxxx/
     248, 16 pp., Nov. 2015. doi: 10.1145/2816795.2818013 2, 4                           [62] H. Touvron, L. Martin, K. Stone, P. Albert, A. Almahairi, Y. Babaei et al.
[41] R. Magill and D. I. Anderson. Motor learning and control. McGraw-Hill                    Llama 2: Open foundation and fine-tuned chat models. arXiv preprint
     Publishing New York, 2010. 2                                                             arXiv:2307.09288, 2023. doi: 10.48550/arXiv.2307.09288 5
[42] R. J. J. Martindale, D. Collins, and A. Abraham. Effective talent develop-          [63] W3C. Web speech API specification. https://wicg.github.io/spe
     ment: The elite coach perspective in uk sport. Journal of Applied Sport                  ech-api/, 2012. Accessed: 2026-02-07. 5
     Psychology, 19(2):187–206, 2007. doi: 10.1080/10413200701188944 5                   [64] M. Windolf, N. Götzen, and M. Morlock. Systematic accuracy and pre-
[43] P. M. McGinnis. Biomechanics of sport and exercise. Human Kinetics,                      cision analysis of video motion capturing systems—exemplified on the
     2013. 2                                                                                  Vicon-460 system. Journal of Biomechanics, 41(12):2776–2780, 2008.
[44] Meta Platforms. React: A JavaScript library for building user interfaces.                doi: 10.1016/j.jbiomech.2008.06.024 1
     https://react.dev, 2013. Accessed: 2025-12-30. 5                                    [65] A. Witkin and M. Kass. Spacetime constraints. SIGGRAPH Comput.
[45] A. Milan, L. Leal-Taixé, I. D. Reid, S. Roth, and K. Schindler. MOT16: A                 Graph., 22(4):159–168, June 1988. doi: 10.1145/378456.378507 2
     benchmark for multi-object tracking. CoRR, abs/1603.00831, 2016. 4                  [66] A. Witkin and Z. Popovic. Motion warping. In Proceedings of the 22nd
[46] M. R. Mine, F. P. Brooks, and C. H. Sequin. Moving objects in space: ex-                 Annual Conference on Computer Graphics and Interactive Techniques,
     ploiting proprioception in virtual-environment interaction. In Proceedings               SIGGRAPH ’95, pp. 105–108. Association for Computing Machinery,
     of the 24th Annual Conference on Computer Graphics and Interactive                       New York, NY, USA, 1995. doi: 10.1145/218380.218422 2, 12
     Techniques, SIGGRAPH ’97, pp. 19–26. ACM Press/Addison-Wesley                       [67] B. Woolmer, T. D. Noakes, and H. Moffett. Bob Woolmer’s Art and
     Publishing Co., USA, 1997. doi: 10.1145/258734.258747 2                                  Science of Cricket. 2008. 3
[47] C. C. Norkin and D. J. White. Measurement of joint motion: a guide to               [68] X. Yang, D. Kukreja, D. Pinkus, A. Sagar, T. Fan, J. Park et al. Sam 3d
     goniometry. FA Davis, 2016. 12                                                           body: Robust full-body human mesh recovery, 2026. doi: 10.48550/arXiv.
[48] J. Orchard. Cricket australia injury report 2011. Technical report, Cricket              2602.15989 4
     Australia, 2011. 2                                                                  [69] J. Zeni, J. Richards, and J. Higginson. Two simple methods for determining
[49] J. Park, J. Romero, S. Saito, F. Prada, T. Shiratori, Y. Xu et al. Atlas:                gait events during treadmill and overground walking using kinematic data.
     Decoupling skeletal and shape parameters for expressive parametric human                 Gait & Posture, 27(4):710–714, 2008. doi: 10.1016/j.gaitpost.2007.07.
     modeling. In 2025 IEEE/CVF International Conference on Computer                          007 13
     Vision (ICCV), pp. 6508–6518, 2025. doi: 10.1109/ICCV51701.2025.                    [70] J. Zhang, Z. Tu, J. Yang, Y. Chen, and J. Yuan. Mixste: Seq2seq mixed
     00614 2, 4                                                                               spatio-temporal encoder for 3d human pose estimation in video. In
[50] G. Pavlakos, V. Choutas, N. Ghorbani, T. Bolkart, A. A. Osman,                           2022 IEEE/CVF Conference on Computer Vision and Pattern Recognition
     D. Tzionas et al. Expressive body capture: 3d hands, face, and body                      (CVPR), pp. 13222–13232, 2022. doi: 10.1109/CVPR52688.2022.01288
     from a single image. In 2019 IEEE/CVF Conference on Computer Vi-                         2
     sion and Pattern Recognition (CVPR), pp. 10967–10977, 2019. doi: 10.                [71] W. Zhu, X. Ma, Z. Liu, L. Liu, W. Wu, and Y. Wang. Motionbert: A unified
     1109/CVPR.2019.01123 2                                                                   perspective on learning human motion representations. In 2023 IEEE/CVF
[51] C. Perin, R. Vuillemot, C. D. Stolper, J. T. Stasko, J. Wood, and S. Carpen-             International Conference on Computer Vision (ICCV), pp. 15039–15053,
     dale. State of the art of sports data visualization. Computer Graphics                   2023. doi: 10.1109/ICCV51070.2023.01385 2
     Forum, 37(3):663–686, 2018. doi: 10.1111/cgf.13447 2
[52] T. Polk, J. Yang, Y. Hu, and Y. Zhao. Tennivis: Visualization for ten-
     nis match analysis. IEEE Transactions on Visualization and Computer
     Graphics, 20(12):2339–2348, 2014. doi: 10.1109/TVCG.2014.2346445 2
[53] E. Ristani, F. Solera, R. Zou, R. Cucchiara, and C. Tomasi. Performance
     measures and a data set for multi-target, multi-camera tracking. In Com-
     puter Vision–ECCV 2016: 14th European Conference, Amsterdam, The
     Netherlands, October 11-14, 2016, Proceedings, Part VIII 14, pp. 17–35.
     Springer, 2016. doi: 10.1007/978-3-319-46484-8_2 4
[54] A. Saboor, T. Kask, A. Kuusik, M. M. Alam, Y. Le Moullec, I. K. Niazi
     et al. Latest research trends in gait analysis using wearable sensors and
     machine learning: A systematic review. IEEE Access, 8:167830–167864,
     2020. doi: 10.1109/ACCESS.2020.3022818 2, 4
[55] R. Sigrist, G. Rauter, R. Riener, and P. Wolf. Augmented visual, au-
     ditory, haptic, and multimodal feedback in motor learning: A review.
     Psychonomic Bulletin & Review, 20(1):21–53, 2013. doi: 10.3758/s13423
     -012-0333-8 2, 5
[56] O. Sorkine, D. Cohen-Or, Y. Lipman, M. Alexa, C. Rössl, and H.-P. Seidel.
     Laplacian surface editing. In Proceedings of the 2004 Eurographics/ACM
     SIGGRAPH Symposium on Geometry Processing, SGP ’04, pp. 175–184.
     Association for Computing Machinery, New York, NY, USA, 2004. doi:
     10.1145/1057432.1057456 13
[57] M. Stein, H. Janetzko, A. Lamprecht, T. Breitkreutz, P. Zimmermann,
     B. Goldlücke et al. Bring it to the pitch: Combining video and movement
     data to enhance team sport analysis. IEEE Transactions on Visualization
     and Computer Graphics, 24(1):13–22, 2018. doi: 10.1109/TVCG.2017.
     2745181 2
[58] R. Stretch, F. Buys, E. D. Toit, and G. Viljoen. Kinematics and kinetics of
     the drive off the front foot in cricket batting. Journal of Sports Sciences,
     16(8):711–720, 1998. PMID: 10189076. doi: 10.1080/026404198366344
     5
[59] M. C. Stuelcken, M. R. Portus, and B. R. Mason. Cricket. Sports
     Biomechanics, 4(1):17–35, 2005. PMID: 15807374. doi: 10.1080/
     14763140508522849 2, 3, 5
[60] S. Swinnen. Information feedback for motor skill learning: A review,
     advances in motor learning and control, ed. H. N. Zelaznik, Human
     Kinetics, 1996. 2
[61] A. Thander. A systematic review of batting set-up mechanics in cricket.
     Indian Journal of YOGA Exercise & Sport Science and Physical Education,
     9(2):49–54, Dec. 2024. doi: 10.58914/ijyesspe.2024-9.2.8 3

                                                                                    11

A     M ATHEMATICAL F ORMULATIONS FOR S KELETAL E STIMA -
      TION AND O PTIMIZATION
                                                                                                                            di
This appendix provides the detailed mathematical formulations refer-                   p1 ← b,          pi+1 ← pi +                  (pi+1 − pi ),         i = 1, . . . , n − 1
                                                                                                                        ∥pi+1 − pi ∥
enced in Section 3.4.1 and Section 3.4.4. Together, these formulations                                                                                       (5)
govern how PoseForge transforms raw 2D videos into temporally sta-                        where b is the fixed root. The two passes alternate until ∥pn −
ble, anatomically valid 3D kinematic trajectories, and how it handles                  t∥ < ε or a maximum iteration count is reached. The system applies
user-directed corrective edits.                                                        independent FABRIK chains for the spine, each arm, and each leg, with
   To make the system fully reproducible, our computational pipeline                   the wrist or foot as the target end-effector. When the total chain length
is structured into three sequential optimization stages:                               is insufficient to reach t, joints are aligned along the root-to-target
    1. Kinematic Lifting and Optimization: Translating raw, uncon-                     direction, preserving bone lengths without distortion [5].
       strained 2D/3D model outputs into a continuous, bone-length-
                                                                                       A.3 Bone-Length Preservation
       invariant skeletal structure. This stage minimizes projection errors
       while enforcing hard anatomical constraints.                                    After each IK solve, a direct constraint pass re-checks every bone
                                                                                       defined in Table 1. For each connected pair (i, j) with rest length
    2. Temporal Smoothing and Dynamics Processing: Eliminating                         ℓi j cached at session load, the child joint is repositioned along the
       high-frequency jitter and sensor artifacts inherent to frame-by-                parent-to-child unit vector:
       frame pose estimation without eroding the explosive acceleration
       curves typical of athletic movements (e.g., cricket batting strokes).                                                           p j − pi
                                                                                                                  p j ← pi + ℓi j ·                                         (6)
                                                                                                                                      ∥p j − pi ∥
    3. Inverse Kinematics (IK) for Interactive Correction: Resolving
       multi-joint configurations during manual or natural language-                     This ensures that any residual stretch introduced by floating-point
       driven pose editing, ensuring that user-defined joint targets dis-              accumulation across IK passes is eliminated before the frame is com-
       tribute plausibly across the kinematic chain.                                   mitted.
   The explicit objectives, loss functions, and boundary constraints for               A.4 Hinge Joint Limits
each stage are detailed below.
                                                                                       The elbow and knee joints identified in Table 1 are constrained to
A.1     Identity Tracking via Greedy Spatial Proximity                                 physiologically feasible ranges after each IK iteration [47]. For a hinge
                                                                                       at joint h with parent p and child c, interior angle θ is computed as:
Let Tt−1 = {ct−1k } denote the set of tracked identity centroids at frame                                                                 
t − 1, where each centroid ct−1   ∈ R3 corresponds to the pelvis joint                                                   (p − h) · (c − h)
                             k                                                                             θ = arccos                                         (7)
of a tracked subject. Let Dt = {dtj } denote the set of detected pelvis                                                  ∥p − h∥ ∥c − h∥
positions at frame t. We compute a pairwise Euclidean distance matrix                  and clamped to [θmin , θmax ] (elbows: 8◦ –176◦ ; knees: 6◦ –178◦ ). The
D ∈ R|Tt−1 |×|Dt | as:                                                                 child is repositioned at the clamped angle within the hinge plane,
                                                                                       where the bend axis is recovered from the rest-pose cross product
                           Dk, j = ct−1 t                                              (prest − hrest ) × (crest − hrest ) to maintain anatomically consistent joint
                                    k −dj         2
                                                                            (1)
                                                                                       orientation.
For each existing track k, the detection index j∗ is selected greedily as:             A.5 One Euro Filter for Temporal Smoothing
                              ∗                                                        Raw joint trajectories across edited frames are smoothed using the One
                              j = arg min Dk, j                             (2)
                                         j                                             Euro Filter [13], a first-order low-pass filter with adaptive cutoff. For a
                                                                                       signal value xi at time step i, the filter first estimates velocity using an
The assignment is accepted if the minimum distance satisfies:                          exponential moving average:

                                  Dk, j∗ < τ                                (3)                          ẋˆi = αd · (xi − x̂i−1 ) · fs + (1 − αd ) · ẋˆi−1                (8)
   where τ is a predefined threshold controlling identity consistency                  where fs is the frame rate and αd is the derivative filter coefficient with
across frames. Each detection is assigned to at most one track, ensur-                 cutoff fcd . The adaptive signal cutoff is then:
ing a one-to-one mapping. Unassigned detections initialise new tracks,
while unmatched tracks are either retained or discarded based on tempo-                                               fc = fc,min + β · |ẋˆi |                             (9)
ral continuity. This formulation corresponds to a greedy approximation
of bipartite matching [34] that prioritises spatial proximity over global              where fc,min controls static noise rejection and β controls lag under
optimality, and is robust to short-term occlusions and identity swaps in               motion. The smoothed signal estimate is:
controlled sports analysis settings.                                                                                                                 1 1
                                                                                        x̂i = x̂i−1 + α( fc ) · (xi − x̂i−1 ),        α( fc ) =            ,    τ=
A.2 Forward and Backward Reaching Inverse Kinematics                                                                                              1 + τ/Te
                                                                                                                                                     2π fc
    (FABRIK)                                                                                                                                            (10)
                                                                                       where Te = 1/ fs is the sampling period. The system applies indepen-
The core of the constraint pipeline is the FABRIK algorithm [4]. Given                 dent One Euro instances per joint axis and per metric signal, with
a kinematic chain of joints p1 , p2 , . . . , pn with fixed bone lengths di =          parameters fc,min ∈ {0.5, 1.0} Hz and β ∈ {0.007, 0.01} tuned empiri-
∥pi+1 − pi ∥ and a target position t for the end-effector pn , FABRIK                  cally for batting cadence.
iterates two passes until convergence.
Forward pass — pull the chain end toward the target, then reposition                   A.6 Reference-Motion Pullback
each joint along the line toward its child at the prescribed distance:                 To prevent edits from drifting into kinematically implausible config-
                                                                                       urations in frames distant from the edited keyframe [66], a temporal
                                   di                                                  Gaussian pullback is applied. For each frame k in the affected window
 pn ← t,        pi ← pi+1 +                (pi − pi+1 ),   i = n − 1, . . . , 1
                              ∥pi − pi+1 ∥                                             centred on the edited frame k∗ :
                                                                      (4)
                                                                                                                                    (k − k∗ )2
                                                                                                                                              
Backward pass — restore the root to its original position, then propagate
forward:                                                                                            wk = wmin + (1 − wmin ) · exp −                      (11)
                                                                                                                                       2σ 2
                                                                                  12

        © 2026 IEEE. This is the author’s version of the article that has been published in IEEE Transactions on Visualization and
        Computer Graphics. The final version of this record is available at: xx.xxxx/TVCG.202x.xxxxxxx/
and each non-locked joint position is blended back toward the original                     • Maintain balance and stability
rest-pose position rk, j :                                                                 • Respect shot phase intent: preBacklift, backliftToContact,
                                                                                             postContact
pk, j ← pk, j + λk · (rk, j − pk, j ),
                                   λk = λnear + (1 − wk )(λfar − λnear )                 Keypoint Naming Convention:
                                                                  (12)                     • L_* = Leading side; R_* = Trailing side
where λnear = 0.02 and λfar = 0.24.                                                      Output Format (Strict): JSON only:
                                                                                          {"explanation":    "...", "edits":    [{"keypoint":   "...", "axis":
A.7 Foot-Plant Stabilisation                                                             "...", "delta":    0.02, "frames":    "..."}]}
For frames where a foot is estimated to be planted — identified by
comparing ankle and toe velocity against the rest sequence using a
threshold of 0.03 m/frame, consistent with established foot-contact
                                                                                       C T ECHNICAL E VALUATION P ROTOCOL
detection methods [69] — a position constraint pins the foot joints
toward their rest-pose positions:                                                      This appendix defines the evaluation criteria used for the technical
                                                                                       evaluation of the AI agents described in Section 5.3. Complete prompt-
                       pfoot    foot          foot    foot
                        k, j ← pk, j + sk · (rk, j − pk, j )               (13)        level results for the pose editing agent (50 prompts) and feedback agent
                                                                                       (30 test cases) are provided in the supplementary material.
where sk = smin + (1 − wk )(smax − smin ) tapers from smin = 0.1 at the                   For the pose editing agent, each prompt reports the ideal JSON
edit centre to smax = 0.45 at the temporal boundary. Ankle joints are                  correction, the agent’s generated output, and correctness across five
stabilised at 0.8 · sk to permit natural flexion while keeping the planted             evaluation dimensions:
foot grounded.
                                                                                          • Joint Resolution (JR): Whether the correct joint(s) are identified
A.8 Pipeline Composition and Laplacian Regularisation                                       from the natural-language instruction.
After each drag-release event, the full constraint pipeline executes in                   • Axis Correctness (AC): Whether the direction of motion (x/y/z
order: (1) FABRIK across all kinematic chains in Table 1 (Eq. 4–5), (2)                     axis) aligns with the intended correction.
bone-length re-enforcement (Eq. 6), (3) hinge joint clamping (Eq. 7),
(4) One Euro temporal smoothing (Eq. 8–10), (5) reference-motion                          • Magnitude Plausibility (MP): Whether the magnitude of dis-
pullback (Eq. 11–12), and (6) foot-plant stabilisation (Eq. 13), followed                   placement is biomechanically reasonable.
by Laplacian regularisation [56]:                                                         • Frame Targeting (FT): Whether the correct temporal segment
                                                                                            or phase of motion is selected.
                                                      
                              pk−1, j + pk+1, j                                           • Multi-Joint Coherence (MJC): Whether multiple joint edits (if
 pk, j ← pk, j + αlap ·                         − pk, j ,      αlap = 0.22 (14)
                                      2                                                     required) are consistent and complete.
B     S YSTEM P ROMPTS FOR AI AGENTS                                                      Each dimension is scored as Correct (C), Partially Correct (P), or
                                                                                       Incorrect (I). A score of C indicates full alignment with the intended
    Box 1: System Prompt for Feedback Agent                                            edit, P indicates minor deviations (e.g., approximate joints or frames),
                                                                                       and I indicates incorrect or missing behaviour.
    You are a movement coach generating simple, direct coaching                           For the feedback agent, each test case reports the input metric,
    suggestions.                                                                       current value, ideal coaching response, generated response, and an
    Output Format — 2 paragraphs separated by blank line:                              overall compliance score. Compliance is categorized as Correct (C),
      1. PARAGRAPH 1 (Problem): 1 sentence describing what is                          Partially Correct (P), or Incorrect (I), according to agreement with
         wrong using simple observation without jargon.                                the expert-defined ideal coaching recommendation.
      2. PARAGRAPH 2 (Solution): 1 sentence with a movement ac-                           Each row lists input metric and current value, the ideal output, the
         tion. Format: [Body part] [direction/movement]. Use simple                    agent’s actual output, and an overall compliance score. The overall
         verbs: “move”, “rotate”, “lean”, “extend”, “bend”, “keep”,                    score aggregates as follows: C = correct, P = partially correct, I =
         “hold”. Use directions: “forward”, “backward”, “inward”,                      incorrect.
         “outward”, “up”, “down”. Prescriptive language preferred:
         “Try to...”, “Focus on...”, “Make sure to...”
    Constraints:
       • Never use technical terms: angles, metrics, elite ranges, tech-
         nique
       • Maximum 40 words total
       • Return exactly 2 paragraphs with 1 blank line between
       • Respect direction context (left/right based on handedness)

    Box 2: System Prompt for Pose Editing Agent

    You are an expert batting biomechanics coach helping users im-
    prove their technique by analyzing body movement.
    Communication Guidelines:
       • Be user-friendly and non-technical—avoid jargon
       • Use clear, observable descriptions instead of technical terms
       • Describe the PROBLEM first, then SOLUTION
       • Use everyday movement language: “move”, “hold”, “rotate”,
         “lean”, “extend”, “bend”
       • Explain the benefit: balance, vision, power, accuracy, etc.
    Biomechanical Priorities:
       • Keep edits physically plausible and coordinated
       • Prefer small, conservative adjustments (0.005–0.06 m)


                                                                                  13

