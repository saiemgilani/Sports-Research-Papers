<!-- source: library/preprints/arXiv/2026/2026 - Skill Profiling with Attributable Reasoning (SPAR) A Wearable Analysis System for Boxing - Khan et al.pdf -->
<!-- item: https://arxiv.org/abs/2609.30753 -->
<!-- authors: Nibraas Khan; Hanchen David Wang; Enya Bullard; Ritam Ghosh; Ruj Haan; Aarav Agrawal; Meiyi Ma; Nilanjan Sarkar -->
<!-- machine conversion from the stored PDF via pdftotext, 2026-12-30; equations, tables and figures are NOT preserved - consult the PDF for those -->

# Skill Profiling with Attributable Reasoning (SPAR): A Wearable Analysis System for Boxing

                                         S KILL P ROFILING WITH ATTRIBUTABLE R EASONING (SPAR): A
                                                   W EARABLE A NALYSIS S YSTEM FOR B OXING ∗


                                                               Nibraas Khan1,†, Hanchen David Wang1 , Enya Fu Bullard1 , Ritam Ghosh2 ,
                                                                     Ruj Haan3 , Aarav Agrawal4 , Meiyi Ma1 , Nilanjan Sarkar1,5
                                                           1
                                                          Department of Computer Science, Vanderbilt University, Nashville, TN 37235, USA
arXiv:2609.30753v2 [cs.HC] 27 Dec 2026




                                                       2
                                                         Department of Electrical Engineering, Vanderbilt University, Nashville, TN 37235, USA
                                                                         3
                                                                           Independent Researcher, Carlsbad, CA 92011, USA
                                                                              4
                                                                                Milton Academy, Milton, MA 02186, USA
                                                      5
                                                        Department of Mechanical Engineering, Vanderbilt University, Nashville, TN 37235, USA
                                          {hanchen.wang.1, enya.f.bullard, ritam.ghosh, meiyi.ma, nilanjan.sarkar}@vanderbilt.edu
                                                               rujhaan01@gmail.com, aarav_agrawal27@milton.edu




                                                                                              A BSTRACT
                                                  A punch is a ballistic, full-body action driven by a kinetic chain from the legs to the arm. Wearable
                                                  sensors capture this in the gym, but most deployable systems classify which punch was thrown
                                                  rather than how it was thrown. We present Skill Profiling with Attributable Reasoning (SPAR), an
                                                  eight-IMU garment and pressure-insole system that assigns each punch to the experience group of the
                                                  athlete who threw it and treats the explanation of that prediction as feedback. SPAR explains at three
                                                  tiers: a per-joint attribution for the analyst, a counterfactual over kinetic-chain layers for the coach,
                                                  and a plain-language narrative for the athlete. The contribution is the layered framework and its use
                                                  in practice. The classifier supports it. Across 17 participants and 4713 punches, SPAR reaches a
                                                  leave-one-participant-out AUC of 0.842, and 0.917 over the 17 participants. Six coaches mapped the
                                                  tiers to their own coaching role rather than to athlete skill, and found two audiences the design had
                                                  not anticipated. Because every punch inherits its thrower’s experience label, this is experience-group
                                                  classification rather than punch-quality assessment.

                                         Keywords wearable sensors · inertial measurement unit · explainable AI · skill assessment · sports biomechanics ·
                                         human activity recognition
                                         Sport is a complex, high-stakes activity in which performance depends on fine margins. Both the outcome of a contest
                                         and the safety of the athlete often depend on details too fast and too fine for the eye to resolve. These details are the
                                         segmental timing, coordination, and force sequencing of a movement that happens over a few hundred milliseconds.
                                         Athletes improve by analyzing and refining these details of execution. Motion analysis has become increasingly data-
                                         driven, with coaches and sport scientists measuring movement quantitatively rather than judging it by eye alone [1, 2],
                                         as visual analysis is too coarse to resolve fine details or to track how they shift over time [3].
                                         This is especially true of a ballistic sport such as boxing. Punches generate forces large enough that head impact is a
                                         documented injury mechanism [4], and how much force a punch carries depends on technique [5]. Coaches typically
                                         assess technique through observing an athlete, understanding their form, and providing cues based on subjective past
                                         knowledge that is often difficult to articulate or pass to another coach [6]. It also does not scale. In a group class,
                                         the same assessment must cover several athletes at once, and individual diagnosis becomes nearly impossible. What the
                                         coach is doing in that moment is skill assessment. That judgment is what makes feedback actionable. An assessment of

                                            ∗
                                              Citation: Khan, N.; Wang, H.D.; Bullard, E.F.; Ghosh, R.; Haan, R.; Agrawal, A.; Ma, M.; Sarkar, N. Skill
                                         Profiling with Attributable Reasoning (SPAR): A Wearable Analysis System for Boxing. Sensors 2026, 26(23), 7742.
                                         https://doi.org/10.3390/s26237742
                                            †
                                              Corresponding author: nibraas.a.khan@vanderbilt.edu

Running Title for Header


execution identifies areas for improvement, and in boxing, this execution comes down to how the athlete sequences
their movements.
That sequencing is the proximal-to-distal coordination of the kinetic chain. Force begins in the legs, passes through
the trunk, and the arm delivers it, an order that unfolds in a few hundred milliseconds [5, 7]. Boxing is built around
six canonical punches: the straight jab and cross, the lead and rear hook, and the lead and rear uppercut. Each one
drives that chain differently. Despite this complexity, most existing work in boxing has focused on the simple question
of which punch was thrown. These systems track movement at the wrist or upper limb and classify the strike type
with high accuracy [8, 9, 10]. A smaller line of work reports physical outcomes such as punch force and velocity [11],
or pairs a glove-mounted sensor with pressure insoles to separate professional from amateur boxers [12]. While these
systems give an athlete useful information, improving technique requires a system that judges skill and turns that
judgment into a cue.
Any such judgment rests on measurements of the movement itself, and those measurements have so far come mostly
from laboratory studies of punch mechanics [13, 7, 14, 15]. That work achieves a fidelity no field method matches,
but it is not where feedback must be delivered. A boxer who throws isolated punches inside a capture volume while
wearing markers is not moving the way they would in a real training session. The faults worth correcting are the ones
that emerge under the strain and fatigue of real training. Characterizing how a punch is thrown therefore requires
capturing the whole kinetic chain at the speed it operates at during ordinary training rather than in a laboratory.
Sensors worn on the body can capture movement under these conditions. Because they travel with the athlete, there
is no capture volume to work inside and no camera angle to stay within, which makes the measurement ecologically
valid in a way that laboratory instrumentation is not. The punch-classification systems described earlier already rely on
this kind of sensing, though mostly from a single wrist sensor. We extend that sensing across the whole kinetic chain,
and with it the scope of wearable technology in boxing from punch detection to skill assessment. We do this through
our system, Skill Profiling with Attributable Reasoning (SPAR), which classifies each punch as expert or novice, uses
that prediction as a proxy for skill, and explains what drove the difference. SPAR draws on four lines of research:
movement sensing, deep learning, boxing biomechanics, and explainable AI.


0.1   Movement measurement from laboratory to field

Other than manual observation, video review is the most common tool in coaching practice. Athletes record themselves
performing a movement and review the footage to see what went wrong in their form and how to improve. This analysis
is qualitative, bounded by camera angle and the reviewer’s eye, and assessments vary depending on who reviews the
footage [3]. For more quantitative measurement, athletes turn to optical motion capture where depth cameras, force
plates, and other high-precision tools can recover joint kinematics and ground reaction forces at a level of detail that the
eye and video cannot reach [16, 17]. However, this instrumentation is constrained to the lab and cannot capture how
an athlete moves under the ecological demands of real training. Markerless vision extends capture to less constrained
settings [18] where just a camera can capture kinematics. This is more ecologically valid, but it comes with its own
constraints such as occlusion, limited field-of-view, and privacy concerns.
Body-worn sensors avoid these limits by removing the need for an external recording device [1]. Placed on the athlete,
they can capture signals in any setting rather than only in a laboratory. Inertial Measurement Units (IMUs) capture
segment orientation and acceleration; pressure insoles record plantar force; surface electromyography registers muscle
activation [19, 20, 10]. The IMU is one of the most common wearable sensors. It is small, inexpensive, low-power,
and versatile enough to capture various movements such as the cyclical strokes of swimming and the ballistic punches
of boxing.
Researchers have applied wearable sensing across many sports. In team sports, microsensors quantify locomotor load
and detect sport-specific movements on the field [21]. In swimming, one study used six body-worn IMUs to segment
laps, identify the stroke technique, and time the phases within each lap over a full training session [22]. In baseball,
a forearm-worn IMU estimates elbow torque and arm speed for pitching-workload monitoring and has been validated
against marker-based capture [23]. Across these systems, the sensor set stays small. Field IMU studies typically place
one to six sensors on the segment of interest, sample between 50 and 250 Hz, and tie their analysis to one sport’s
movements [1, 24, 2]. Clinical IMU work is most mature in gait analysis, where two sensors per leg recover joint angles
with errors close to those of optical capture [25].
Several wearable systems also pair the sensors with a biomechanical model that fits a skeleton to the body-worn
orientations and recovers the joint angles a laboratory would report [26, 27], among them real-time full-body kinematics
from IMUs and a microcontroller [28], gait kinematics and joint loads outside the laboratory [29], spine kinematics
during walking and running [30], and knee kinematics during soccer kicks [31].


                                                             2

Running Title for Header


0.2   Deep learning on wearable signals

Regardless of the sensor, turning its signal into a decision about the movement requires an analytical layer that activity-
recognition research has refined over more than two decades [32]. The earliest analyses relied on simple summary
statistics of the raw signal. Machine learning soon took over, but for years it relied on the same two-stage pipeline.
First, reduce a window of the signal to a set of hand-crafted features, then pass those features to a classifier [33]. One
early study extracted time- and frequency-domain features such as mean, energy, spectral entropy, and correlation from
body-worn accelerometers and recognized everyday activities with a decision tree [34]. Later work compared large
banks of such features, spanning time-domain, frequency-domain, and wavelet descriptors, to find which best separate
dynamic activities [35]. The classifiers evolved alongside the features, from decision trees and k-nearest neighbors
to support vector machines and random forests [32]. What did not change was the reliance on features a human had
to design.
Deep learning removed the hand-design step by learning features directly from the raw signal. The dominant architec-
tures each capture a different property of how a movement unfolds in time. First, a movement is made of short local
patterns, and any one of them can occur at any time within it. Convolutional neural networks capture these patterns
with local, shift-invariant filters that respond whenever a pattern occurs [36, 37]. Second, a movement is a sequence in
which each timestep follows the one before. Recurrent neural networks model this dependence, carrying a hidden state
forward so that each timestep builds on those before it [38, 39]. Third, a model can link phases far apart in a movement,
as when early leg drive sets up a later arm strike. Transformers capture these links, using self-attention to connect any
two timesteps directly rather than passing the link step by step through a recurrent state [40]. These models are now the
default for human activity recognition.
These models are usually trained as supervised classifiers, which requires a large labeled dataset. Building that dataset
is expensive in part because humans need to decide what the data represents and provide a label. To reduce this cost,
the field has turned to self-supervised pretraining. A model first learns the structure of the raw signal on its own, with no
labels, by reconstructing it [41]. A downstream task then builds on this learned structure and needs far less labeled
data to reach the same accuracy. For inertial data, the most effective approach is masked reconstruction, where the
model recovers deliberately hidden parts of the signal [42, 43]. Time-series foundation models take this a step further,
pretraining one encoder on a large collection of public series so that it can be reused, frozen, on a signal it never
saw [44].

0.3   Boxing biomechanics and wearable sensing

Applying that sensing and modeling stack to boxing draws on two bodies of work: the biomechanics that describes
what separates skilled punching from unskilled, and the wearable systems built for the sport so far. On the first, studies
report the force, velocity, and segmental timing of punches, and how each changes with skill. Olympic-level straight
punches reach impact forces of several thousand newtons and hand velocities near nine meters per second, with most of
the force coming from the effective mass of the whole body rather than the arm alone [4]. A force-plate study of all
six punches finds rear-leg drive critical to punch effectiveness, with the cross producing the largest ground reaction
force [14]. Lower-body strength and power, in turn, predict punch impact in elite boxers [45]. Skill shows up in the
timing. More skilled boxers drive the legs and trunk before the arm, a proximal-to-distal sequence, and reach higher
segment velocities than less skilled boxers [7, 15].
Second, the wearable systems built for boxing mostly use machine learning to recognize punches automatically. Most
place inertial sensors on the wrists or upper body and classify which punch was thrown. One study compared sensor
placements and supervised classifiers, reaching about 0.90 accuracy and close to 0.98 with the best model [8]. Other
work classified punch type and estimated punch range from wrist sensors during bouts [9] and later reduced the labeling
cost of this pipeline with an active-learning scheme that held above 0.91 accuracy while labeling only a small fraction
of the data [46]. A smaller line of work moves past punch type toward performance, using a validated hand-mounted
wearable to compare experienced and non-experienced boxers on punch force, velocity, and trajectory [11]. A recent
review of wearable combat-sports sensing covers technique classification, force measurement, and training-load
monitoring [10]. Most of these systems measure just the wrist or upper body rather than the full kinetic chain and stop
at a punch label or a force value. For an athlete trying to improve their technique, the next step is an assessment of how
well each punch is thrown and feedback on what to change.

0.4   Explainable AI (xAI)

Feedback of that kind is an explanation. A model trained for label accuracy does not reveal which channels, timesteps,
or body segments drove its prediction. To tell an athlete what to change, that prediction must become a statement
about the movement behind it. This is the problem xAI addresses, and its methods have grown along three lines.


                                                             3

Running Title for Header




Figure 1: End-to-end overview. An eight-IMU garment and pressure insoles stream to a classifier over anatomical joint
angles. Three explanation tiers stack on the per-punch prediction.


The first traces a prediction back to its inputs. Attribution methods identify the signals or regions that most influenced
a decision [47, 48, 49, 50, 51], and measures such as perturbation-based fidelity test whether those maps track the
model rather than only looking convincing [52, 53, 54, 55, 56, 57]. Even a faithful map, though, shows only where the
model looked, and leaves open what the athlete should do differently. The second addresses that gap by looking at
what could have been different. Counterfactual methods describe the smallest change to the input that would flip the
decision [58, 59], with quality judged on the validity, sparsity, and proximity of that change [60]. The change is still in
the raw signal, though, not in the words an athlete or coach would use. The third puts the explanation into language,
using language models [61, 62]. Evaluation measures include faithfulness checks on whether the text reflects the
model’s basis for the decision [63] and qualitative human assessments of whether the wording is clear and useful [64].
The three approaches suit different audiences. The attribution map speaks to the engineer or domain expert who can
understand the underlying signals, though on its own it shows where the model looked without giving the transparency
needed to act [65]. The counterfactual and the narrative serve audiences who need the assessment as a concrete change
or in plain language rather than as raw signals. One form of explanation cannot serve all audiences, because an
explanation is audience-relative [66].


0.5   Positioning

SPAR closes the three gaps these lines of work leave open. It instruments the upper- and lower-body kinetic chain with
an eight-IMU garment and a pair of pressure insoles, solves the eight orientations into anatomical joint angles through an
OpenSim musculoskeletal model calibrated to each participant, automatically classifies each punch as expert or novice
on those angles, and explains that prediction rather than returning a label alone (Figure 1). The expert/novice estimate
stands in for skill: what separates the two classes is how they move, and that difference is what the explanation describes.
A movement assessment in a gym reaches three kinds of users, and each reasons at a different level. An analyst
refining the system looks at the joint angles directly and wants to know which joints drove the prediction. A coach
on the training floor thinks in regions of the body and needs the one link in the chain to cue. An athlete wants a
plain-language description of what went wrong and how to fix it. SPAR delivers three tiers of the same prediction, one
for each. Contrastive Ablation Attribution (CAA) attributes the decision to each joint and plantar zone by permuting
that unit’s series across punches and measuring the resulting change. Directed Counterfactual Search (DCS) keeps the
single-change logic of a counterfactual but searches over the kinetic-chain layers in place of raw channels. Grounded
Narrative Generation (GNG) has a language model put the outputs of the other two tiers into plain language.
Analyzing what drives the expert/novice decision reveals what separates expert technique from novice technique. SPAR
treats an explanation of the prediction as feedback on technique. This only holds if the classifier separates the classes
by how a punch was thrown. In Study 1, we collect the dataset in a boxing gym. On that dataset, we evaluate the
classifier with leave-one-participant-out (LOPO) cross-validation and audit the two quantitative tiers. In Study 2,
six practicing boxing coaches use all three tiers, and we assess whether the explanations are useful to them. To our
knowledge, SPAR is the first wearable movement-assessment system to combine full-body kinetic-chain sensing,


                                                             4

Running Title for Header


per-punch experience-group classification, and a three-tier explanation framework, with data collected in an ecologically
valid training setting.
This paper provides four contributions:

       • Three-tier explanation framework: One prediction explained for three audiences, with CAA attributing it to
         eight joints and six plantar zones for the analyst, DCS naming the kinetic-chain layer whose correction would
         most raise it for the coach, and GNG turning that into a paragraph for the athlete.
       • Coach evaluation: Semi-structured interviews in which six practicing boxing coaches used all three tiers were
         analyzed thematically into six themes.
       • Full-body wearable system: An eight-IMU garment and a pair of pressure insoles that instrument the kinetic
         chain from the feet to the arms, a musculoskeletal model calibrated to each participant’s T-pose that converts
         the sensor orientations into anatomical joint angles, and a classifier that passes those angles through a frozen
         time-series foundation model and labels each punch as expert or novice.
       • Real-world boxing dataset: 4713 segmented punches from 17 participants (5 expert, 12 novice), recorded
         during shadowboxing in a boxing gym and covering all six canonical punch types.

The rest of the paper is structured as follows. Section 1 describes the wearable system, the data-collection study,
the signal processing and skill classifier, the three-tier explanation framework, and the coach-evaluation study. Section 2
reports classification, xAI audit, and user-study results. Section 3 discusses the results and limitations, and Section 4
concludes.

1     Materials and Methods
1.1   Wearable System

We developed SPAR to instrument the full kinetic chain. The system comprises three parts: an instrumented garment,
a pair of pressure insoles, and a browser-based collection application.
Eight Bosch BNO055 nine-axis IMUs (Bosch Sensortec GmbH, Reutlingen, Germany) are placed in a two-piece
garment, an upper-body shirt and lower-body pants (Figure 2). The placement follows the biomechanics literature
on punch force and timing. A review of punch biomechanics identifies trunk rotation and lower-extremity drive as
the dominant contributors to punch force [5], so sensors are placed on the thorax, sacrum, and bilateral quadriceps.
A kinematic study shows that proximal-to-distal sequencing separates elite from junior boxers [7], so bilateral shoulder
and elbow sensors observe the arms. All eight are mounted on bone-close landmarks (distal radius, lateral humerus,
spinous processes, sacrum, distal lateral femur) to minimize soft-tissue artifact [1].
The eight sensors sit on a single I2 C bus behind a TCA9548A multiplexer (Adafruit Industries, New York, NY, USA;
Figure 1), which the firmware polls in turn, so a frame is assembled over one polling cycle. The bus runs to an Adafruit
ESP32-C6 Feather (Adafruit Industries, New York, NY, USA), which is worn on the lower back, runs off a small battery,
and streams their unit quaternions over a WebSocket to a laptop at a nominal 100 Hz. The achieved rate is lower and
varies between participants. The median inter-sample interval corresponds to 87 Hz, per-participant means run from 61
to 89 Hz, and the 99th-percentile interval of 21 ms indicates occasional dropped samples on the shared bus. Each IMU
runs in six-degree-of-freedom fusion mode with the magnetometer disabled, since indoor training spaces hold enough
magnetic interference to corrupt the heading estimate. The garment does not record raw acceleration. The extra three
channels per sensor would raise the payload by three quarters on a link that already drops samples, and a slower rate
would cost the sequencing the system is built to measure.
Inside the participant’s footwear, a pair of Novel Loadsol-3 pressure insoles (novel GmbH, Munich, Germany) streams
at 100 Hz to a paired iPhone (Apple Inc., Cupertino, CA, USA) [20]. Each foot reports three plantar pressure zones
(heel, midfoot, forefoot) and their total force. Our system uses the six zone forces only. A wall-clock anchor written at
session start aligns the IMU and insole streams.

Acquisition Error Budget
Table 1 gives the budget, including 15% of frames missing at least one sensor. To check what the wall-clock anchor
leaves between the IMU and insole streams, we averaged the insole force derivative around each labeled punch onset.
The per-participant estimates fall on both sides of zero, seven positive and eight negative, with a mean of −274 ms and a
95% interval of [−947, +399] ms, so we detect no systematic offset. The interval is wide because the estimator is weak:
punching is an upper-body action the insoles register only indirectly, and the punch marks are experimenter keypresses


                                                            5

Running Title for Header




                      (a)                                                                     (b)
Figure 2: Two-piece instrumented garment, with sensor placement shown on the body in Figure 1. (a) Upper-body shirt,
carrying the bilateral shoulder, bilateral elbow, thorax, and sacrum IMUs. (b) Lower-body pants, carrying the bilateral
quadriceps IMUs.


                                   Table 1: Acquisition timing budget over all sessions.
 Quantity                                                                                                       Value
 Median inter-frame interval                                                                      11.5 ms (87.1 Hz)
 Per-participant mean rate                                                                                61–89 Hz
 Jitter (SD of interval)                                                                                     8.4 ms
 99th-percentile interval                                                                                   21.1 ms
 Clock drift (median | · |)                                                                                185 ppm
 Frames missing a sensor                                                                                       15%
 Intra-frame skew                                                                       <11.5 ms (one polling cycle)
 IMU–insole offset (mean over participants)                                           −274 ms, 95% CI [−947, +399]


carrying their own latency. It therefore bounds the precision of the measurement, and we do not see it as evidence of a
misalignment. The inter-segment comparisons in this paper are between IMUs which share one clock and one bus.
Data collection runs through a browser-based application that records the IMU stream, exposes a labeling interface
for the six canonical punch types (jab, cross, lead/rear hook, lead/rear uppercut), and renders a live three-dimensional
skeleton from the sensor orientations for checking data quality during the session (Figure 3). The insoles record in
parallel through Novel’s loadapp (v3.7.19; novel GmbH, Munich, Germany) on the iPhone.

1.2     Study 1: Data Collection

1.2.1    Participants and IRB
The Institutional Review Board of Vanderbilt University Medical Center approved this work under protocol 241478.
Eligibility required age ≥ 18, clearance for moderate physical activity, and no upper-limb injury within six months of


                                                            6

Running Title for Header




Figure 3: Browser-based data collection and review application: live 3-D skeleton viewer (blue lines are body segments
and red dots are joints), WebSocket status, per-sensor calibration display, and punch-type labeling controls. The rate on
each sensor card is the configured 100 Hz. The rates the link achieves are in Table 1.



the session. We stratified participants into experts (three or more years of competitive boxing experience) and novices
(one year or less of training). The final cohort comprised 5 experts (E1–E5) and 12 novices (N1–N12). Eleven were
male, and six were female.


1.2.2   Session Protocol

After consent, we measured the participant’s height, fitted the garment, calibrated the sensors, and ran a single
recording block.
Calibration ran in two stages. First, we swept the garment through a figure-8 motion until every BNO055 reported
full fusion calibration. Second, the participant held an anatomical T-pose for five seconds, and a trimmed eigenvector
mean [67] of each sensor’s window gives a per-sensor rest quaternion qsrest . That reference registers each sensor to its
body segment at model calibration (Section 1.3.2) and fixes each sensor’s heading, which is arbitrary at power-on with
the magnetometer disabled.
Every participant boxed in the orthodox stance and threw the six punches in a fixed order: jab, cross, lead hook, rear
hook, lead uppercut, and rear uppercut, with as many repetitions of each as they wanted and rest between types. The first
author, with seven years of boxing experience, marked each punch with a keypress that recorded its type and, through
the press-to-release interval, its start and end.


1.2.3   Resulting Dataset

We collected 4713 individually segmented punches from the 17 participants, spanning all six canonical punch types,
after discarding sub-100 ms segments as noise. Table 2 reports the per-participant breakdown by identifier, sex, height,
per-punch-type counts, and mean per-punch duration.


                                                           7

Running Title for Header




                                                                                                                              frozen           trained

   Preprocessing                                                          Frozen encoder
                                      22 joint angles                     MOMENT encodes each series on its own

                                      OpenSim IK
    8 IMU orientations                                                               Upsample ×3                         Zero-pad + mask
                                   T-pose-calibrated
          1 punch, ~100                                                          100 → 300 Hz, the same               to 512 samples; the mask
                                    musculoskeletal
        samples at 100 Hz                                                         factor for every punch            hides padding from attention
                                        model
                                                          28 series


        6 plantar forces
          3 zones per foot,
                                                                                  MOMENT encoder                       Mean per phase bin
                                                                               RevIN off, 64 patches of 8            the patches averaged into
            z-scored per
                                                                              samples → 512-d per patch                8 bins along the punch
             participant




   28 × 8 token grid                                              Explanation tiers act on the grid

                                                                  CAA                                 swap one joint's row (here the left hip)
                                                                                                      between two punches of the same person
   28 series




                                                                                                      re-score: drop in P(expert) = attribution
                                                                          punch a        punch b

                                                                  DCS                                 copy one layer's rows (here Engine:
                                                                                                      pelvis and lumbar) into the novice punch
                            8 phase bins
                          224 tokens, 512-d                                                           re-score: rise in P(expert) = DCS gain
                                                                           expert        novice

                                                                                                                           modified grid re-scored
                                                                                                                           by the head

   Trained classifier head
   ~0.8M parameters trained on the 16 training participants of each fold

                      Project + tag                         Duration token                        2 transformer layers               mean of five
        Linear 512 → 192, + series tag (28)         log-duration → 192-d; 224 → 225       4 heads, MLP width 384, attention              heads'
                  + phase tag (8)                                tokens                            across all tokens               calibrated scores



                     Attention pool                     Punch-type embedding                               MLP
                                                                                                                                       P(expert)
               225 tokens → one 192-d vector       learned, 6-way, added to the vector          192 → 64 → 2, softmax




Figure 4: The skill classifier. Top: the eight orientations are solved into 22 joint angles and combined with the six
plantar zones to obtain 28 series. Each series is encoded on its own by the frozen MOMENT encoder and averaged into
eight phase bins, giving a 28 × 8 grid of tokens. Bottom: the trained head, averaged over five seeds. Right: CAA swaps
one joint’s rows between the participant’s punches and DCS copies one layer’s rows from the matched expert punch,
and the modified grid is re-scored by the head.




                                                                             8

Running Title for Header



Table 2: Per-participant breakdown of the Study-1 dataset: identifier, self-reported sex (M/F), height in meters, total
labeled punches, and per-type count with mean punch duration in milliseconds (count/ms).
 ID         Sex    Ht (m) Total           Jab       Cross Lead Hook Rear Hook Lead Uppercut Rear Uppercut
 E1         M        1.89     313     71/978   50/984             43/1182      47/959           59/1154            43/955
 E2         F        1.80     138    23/1126 23/1056              25/1278     20/1252           17/1305           30/1102
 E3         F        1.75     174    34/1165 21/1395              34/1198     24/1274           32/1263           29/1233
 E4         M        1.75     151    29/1299 21/1308              26/1174     21/1202           23/1117           31/1168
 E5         M        1.75     267    31/1787   78/716              47/816      38/760            48/830            25/739
 N1         F        1.57     499    82/1121 100/1037             81/1309     66/1143           85/1077            85/909
 N2         M        1.60     296    43/1077   47/762              52/931      39/796            58/804            57/697
 N3         M        1.75     310     70/901   44/822              44/923      51/885            52/960            49/939
 N4         F        1.60     222     73/761   55/492              25/837      23/705           28/1122            18/745
 N5         M        1.80     279    55/1168 24/2255               38/896     41/1522           62/1066            59/776
 N6         M        1.75     351    68/1244 76/1104              53/1127     43/1264           47/1214           64/1028
 N7         M        1.75     227    46/1283 48/1122              42/1167     36/1234           30/1228           25/1296
 N8         M        1.80     418    64/1301 88/1193              63/1034     74/1237           54/1184           75/1080
 N9         M        1.60     225     28/872   42/765             37/1033      27/795            61/745            30/723
 N10        F        1.60     274    30/1363 61/1140              32/1197     44/1155           48/1164            59/999
 N11        F        1.80     172    18/2189 28/2028               9/2379     30/1665            72/863           15/2381
 N12        M        1.65     397    69/1356   58/949             76/1309     70/1029           82/1245            42/968
 All     11M/6F      n/a    4713 834/1168 864/1041               727/1119    694/1109          858/1055           736/982


1.3     Signal Processing and Skill Classifier

SPAR’s classifier takes one punch’s sensor quaternions and insole channels and labels it expert or novice. It first
solves the orientations into anatomical joint angles, then encodes each joint-angle and plantar-force series with a frozen
pretrained time-series model, and classifies the encoded series with a small transformer trained on the cohort. The series
stay separate through the encoder so that CAA can attribute the prediction to individual joints and DCS can substitute
groups of them.

1.3.1    Preprocessing
Each punch is resampled to a uniform 100 Hz grid, which equalizes the variable sample spacing across participants
(Section 1.1) without adding information the sensors did not capture. Linear interpolation would pull quaternions
off the unit sphere, so orientations are resampled with the RotationSpline class of SciPy (v1.17.0), a minimum-jerk
spline fit in the tangent space of SO(3), which keeps every resampled value a valid rotation. Insole channels are
resampled by piecewise-linear interpolation and z-scored per participant, which removes the body-weight, foot-size,
and shoe-type baselines.
We do not rescale punches to a common length. Duration could itself be a skill signal, since the fastest participant
throws a cross in 492 ms against a cohort mean of 1041 ms, so every series is encoded over a punch’s own samples and
duration is passed to the classifier as its own token.

1.3.2    Representation
The classifier’s input is 28 time series per punch: the 22 joint angles and the six plantar zone forces, each encoded on its
own (Figure 4). The joint angles are described first, then the encoding.
Every channel is normalized with constants the scorer is allowed to see. The joint-angle constants are fitted inside
each outer fold on that fold’s training participants, and the insole channels are z-scored per participant using only that
person’s own data. For a new athlete, the insole statistics are fitted on their own punches. Against a full-session estimate,
the error is 0.27 standard deviations after 10 punches, 0.18 after 20 and 0.10 after 50, so one short session suffices.
From orientation to joint angles. Each participant’s T-pose registers every sensor to its body segment through the IMU
calibration of OpenSim (v4.6) [26, 27]. The musculoskeletal model is the Rajagopal full-body model [68], posed in the
same T-pose, with its upper-body coordinates unlocked and its joint ranges widened for boxing. Inverse kinematics then
fits the model to the eight orientations frame by frame and returns each segment’s rotation relative to its parent along


                                                             9

Running Title for Header


anatomical axes. The pelvis and lumbar spine each have three (tilt, list and rotation for the pelvis; extension, bending
and rotation for the lumbar spine), each hip and shoulder has three (flexion, adduction and rotation), and each elbow
has two (flexion and forearm rotation), for 22 coordinates from eight sensors. The knees are left out, since no sensor
constrains them. A hip flexion angle means the same thing for every participant regardless of how the thigh sensor
was strapped.
Sensors that stop reporting. The garment is programmed such that a sensor that loses its connection repeats its last
value. To account for this, we detect the repeated value by near-identical consecutive samples over most of the punch
and replace that sensor’s stream for the punch with its T-pose reading, so the solver holds the segment at its calibration
pose rather than inventing motion for it. A sensor counts as frozen when at least 90% of its consecutive sample
pairs are identical to within 10−7 . Across all eight sensors, the substitution applies to 12.2% of expert and 10.0% of
novice sensor-punches, and detections are concentrated in the right quad, whose connection was intermittent across the
recording period. Removing the right-hip coordinates constrains costs from 0.042 AUC against 0.121 for the unaffected
left hip, so the substitution does not appear to carry the classification.
Encoding. Each of the 28 series is encoded separately by MOMENT (MOMENT-1-small, loaded through the momentfm
package v0.1.4) [44], a transformer pretrained by masked reconstruction on a large public collection of time series,
with its weights frozen. MOMENT operates on a 512-sample window in patches of eight samples, and at 100 Hz a
punch covers only about 12 of them. The lags between joints are tens of milliseconds, which at that rate fall inside
a single patch where the encoder cannot resolve them. Each series is therefore upsampled by a factor of three and
zero-padded to the window, with an input mask that hides the padding from attention. Three is the largest factor at
which the 95th-percentile punch of 170 samples still fits the window, and it is the same for every punch, so durations and
the timing between joints are preserved. Upsampling does not recover information the sensors did not capture. What it
does is move the inter-joint lags across a patch boundary, since at the native rate a lag of a few tens of milliseconds falls
inside one eight-sample patch where attention cannot resolve it. The 0.076 AUC cost of encoding at the native rate
(Section 2.1.3) is a result of patch resolution. MOMENT also standardizes each series to zero mean and unit variance
before encoding it, which discards the angle a joint was held at and the range it moved through and keeps only the
shape of the trajectory. Posture and range of motion separate the classes, so we disable that step and instead shift and
scale each channel by one constant pair. That pair is fitted inside each outer fold on its training participants, as is every
other data-dependent step in the evaluation: the insole statistics are per participant, the calibration reference is built by
a nested split over the training participants, and the donor standardization used by the counterfactual tier is fitted on
the fold’s training punches. No quantity used to score a held-out participant is estimated with that participant’s data.
The encoder returns one 512-dimensional embedding per patch, and the patches covering the punch are averaged into
eight equal phase bins, so a punch becomes 28 × 8 = 224 tokens.
Foundation models for inertial sensing appeared while we developed SPAR [69, 70, 71]. Their input is accelerometer
and, in some cases, gyroscope signals, whereas we chose to represent each punch as the anatomical joint angles a
musculoskeletal model reports, following the biomechanics literature. A general time-series encoder takes the joint
angles as they are, whereas an inertial one would need them converted back into accelerations and angular velocities.
These models are also typically pretrained at 20 Hz [69, 71]. The constraint is how many samples a punch leaves for
the encoder, which reads each series in patches of eight. At the recorded rate, a punch spans a median of 101 samples,
about 12 patches. At 20 Hz it would span 23 samples, and 11.6% of punches would fall below 16 samples, which
is two patches. That leaves too little of each punch for the encoder to work with, so we encode at the recorded rate.
The inter-layer lags the system is built to observe are of the same order as a 20 Hz sample period, with cohort means
of −29.6 and +53.7 ms. Peak times are located to the nearest recorded sample, so the finest lag a single punch can
carry is 11.5 ms, and anything smaller appears only in an average over many punches. Experts and novices do differ in
this direction, −4 ms against −35 ms on the engine-to-foundation lag. Over 17 participants, the 31 ms gap spans zero,
[−13, +71] ms, so we see no group difference in sequencing.



1.3.3   Classifier

The classifier is a small transformer that maps the 224 tokens to a novice or expert decision (Figure 4, bottom). We
project each token to 192 dimensions and add two learned tags, one for the series and one for the phase bin, so the model
knows which joint and which part of the punch each token came from. We also add a token for the punch’s log-duration,
since the phase bins remove duration. Two transformer layers with four heads attend across the tokens. An attention
pool then collapses them to one vector; we add a learned embedding of the punch type, and a two-layer perceptron
ends in two output nodes, one for novice and one for expert. A softmax over the two gives the class probabilities,
and the expert probability is the score we use throughout. The head has 0.86M trainable parameters. The encoder’s
35M stay frozen.


                                                            10

Running Title for Header


The classifier is implemented in PyTorch (v2.10.0). We train the head in each fold with AdamW (learning rate 3 × 10−4 ,
weight decay 10−4 ) for 20 epochs on class-balanced minibatches of 32 with label smoothing of 0.1. During training, we
zero out all of a series’ tokens with probability 0.2, so the head cannot rely on one joint. With 16 training participants,
different random seeds reach different solutions, so we train five heads and average their calibrated scores.

1.3.4    Training and Evaluation Protocol
The skill label is a property of the participant, so a held-out fold is single-class, and its punches are compared against
opposite-class punches pooled from the other folds. We report AUC rather than accuracy, since accuracy needs a
threshold the model cannot calibrate for an unseen person.
Score calibration. Each fold trains its own head, and heads differ in how confident they are, so we convert each held-out
score to a percentile before pooling. The percentile is the fraction of the fold’s training punches that the punch scores
above. The reference scores must come from that fold’s training participants but not from the fold’s own head, which is
overconfident on punches it has seen. So within each fold we score the training punches with a nested cross-validation
over the training participants, in which every training punch is scored by a head that never saw its participant. With c(x)
the percentile of punch x and Ep and Np the expert and novice punches compared for participant p (their own punches
against the opposite-class punches from the other folds),

                                         1      ∑︂ ∑︂ (︁
                                                         1[c(e) > c(n)] + 12 1[c(e) = c(n)] ,
                                                                                           )︁
                         AUCp =                                                                                        (1)
                                    |Ep | |Np |
                                              e∈Ep n∈Np
and the main result is the mean of AUCp over the 17 participants. The tie term states the implementation’s convention.
No held-out score ties with a pooled score here, so it changes no reported number.
Score scales. CAA and DCS use the raw softmax f (x), always within one fold. The percentile c(x) is a rank against
that fold’s out-of-fold training scores, used only for Equation (1). Pseudocode is in the supplementary material.
Uncertainty. The label is a participant-level property, so the bootstrap is run over the 17 participants, and a 95%
interval is reported throughout. Variation across seeds is reported separately. The independent sample size is 17 people.
The 4713 punches are repeated measures within them, so we also report a subject-level AUC over one mean score per
participant. Because each participant’s AUC uses a pool drawn from the others, we report a clustered bootstrap that
resamples participants and rebuilds those pools alongside the ordinary one.

1.4     Three-Tier Explanation Framework

The expert/novice prediction stands in for the difference in how the two classes move, so explaining what drives it
exposes that difference. SPAR does so with three tiers, each for a different audience: CAA attributes the prediction to
individual joints for the analyst, DCS searches the kinetic-chain layers for the coach, and GNG writes the two up in
plain language for the athlete.
CAA works at the level of individual joints and plantar zones. DCS and GNG group them into three layers along the
proximal-to-distal kinetic chain documented in boxing biomechanics, where force begins in the legs, passes through the
trunk, and the arm delivers it [5, 7]. The grouping and the layer names are ours and follow how coaches describe the
chain. Foundation covers the two hips and the insoles, which capture leg drive, stance, and ground-contact sequencing.
Engine covers the pelvis and lumbar spine, which capture pelvic rotation, trunk rotation, and inter-segment timing.
Delivery covers the two shoulders and two elbows, which capture arm extension, rear-arm sequencing, and retraction.

1.4.1    Contrastive Ablation Attribution
CAA ranks the eight joints and the six plantar zones by how much the prediction changes when each is removed.
We remove one joint at a time by shuffling its tokens across the held-out participant’s punches. Each punch is randomly
paired with another of that participant’s punches and takes that punch’s tokens for joint j, keeping its own tokens for
every other joint and its own duration and punch type. Joint j’s tokens still come from a real punch by the same person
but no longer match the rest of the punch, so whatever the classifier drew from that joint is removed. The classifier is
then re-applied to every punch. With f (x) the classifier’s expert probability and Πj the shuffle,
                                              ϕj = E[f (x)] − E[f (Πj x)] ,                                             (2)
with both expectations over the held-out participant’s punches. We repeat this with five random pairings and average.
Five are enough that the standard error of ϕj from the shuffling is a few thousandths, below the differences between the
leading joints. The procedure repeats for each of the eight joints and, in the same way, for each of the six plantar zones.
We report |ϕj | per fold, averaged over the folds of each class, since a joint can move the prediction in either direction.


                                                           11

Running Title for Header


1.4.2    Directed Counterfactual Search
DCS identifies the one layer whose replacement with an expert’s most raises the expert probability. It runs on the novice
held-out folds.
Replacement is carried out one novice punch at a time. First, an expert punch is chosen from the fold’s training set
to supply the replacement. The novice punch is compared to every training expert punch on the tokens of the series
outside the layer, standardized over the training set, and the expert punch at the smallest Euclidean distance is taken.
The donor is drawn from expert punches of the same type, so a cross is compared against a cross. Second, the layer’s
tokens are copied from the expert punch into the novice punch. A layer consists of its joints’ series, and for Foundation,
the six plantar zones as well. Third, the classifier is re-applied.
With x the novice punch and x(k) the same punch with layer k’s tokens replaced by those of its matched expert,
                                                     (︂    )︂
                                            ∆pk = f x(k) − f (x).                                                        (3)

∆pk is averaged over the participant’s punches, and the layer with the largest rise is their primary gap [58, 59, 72].

1.4.3    Grounded Narrative Generation
GNG puts the two quantitative tiers into plain language for the athlete. The payload for one punch has four parts. It
gives the punch type and the classifier’s expert probability. It lists the CAA attribution of each joint and plantar zone for
that participant, in ranked order. In addition, it lists the DCS rise in expert probability for each layer, in ranked order,
with the largest known as the primary gap.
A language model (Claude Sonnet 4.5, model identifier claude-sonnet-4-5-20250929; Anthropic, San Francisco, CA,
USA) receives the payload together with a short prompt. The prompt defines each layer in body terms (Foundation is
the hips and feet, Engine the pelvis and trunk, Delivery the shoulders and elbows), asks for one short paragraph in the
second person that names the region to work on first and the joints the assessment rested on, and forbids any claim, cue,
or drill that is not in the payload. The model answers in two parts: a one-line restatement of the primary gap and the
three most attributed joints, then the paragraph. A check compares the restatement with the payload, confirms that no
other region is named as the first thing to fix, and regenerates on a mismatch. Grounding rests on the payload containing
only the outputs of the other two tiers, on the prompt confining the model to it, and on that check. That check tests
the restatement line against the payload and leaves the content of the paragraph unverified. The full prompt, model
identifier, settings, and check source are in the supplementary material. We use generation so the tier can match the
register an audience wants, which Study 2 found varies. What we set out to establish is that the narrative restates what
the other two tiers produced and adds nothing of its own, not that generation produces better text than a fixed template.
The payload could carry much more, such as a library of common faults with matching drills or the athlete’s history,
and the same check would apply to each addition. We keep it simple here, since the aim of this paper is to demonstrate
the three-tier framework rather than the richest narrative the third tier could produce.

1.5     Study 2: Coach Evaluation

Study 2 examines how six boxing coaches use SPAR through a thematic analysis of semi-structured interviews [73].
The coaches were recruited from boxing and combat-sport gyms in the Nashville metro area and have 4 to 20 years of
experience across three corporate gym formats. Four run group classes in large gyms (C1, C2, C4, C5), with C1 and C4
in youth programs and C2 in adult classes. Two work in a technique-analysis role with competitive athletes (C3, C6).
Four carry trainer-certification duties (C1, C3, C4, C6). Each coach gave informed consent under the same protocol and
sat for one in-person semi-structured interview of 25 to 30 minutes, working in a browser-based viewer (Figure 5) that
showed recorded punches next to the three system outputs. We asked what each explanation was saying, whether the
coach would have flagged the same issue, and how they would use the system in their own gym.
We transcribed the recordings and followed the six phases of reflexive thematic analysis [73], which is carried out by
one analyst. The coding produced 36 initial codes, grouped into six themes and checked against the transcripts over
repeated passes.


2     Results

Results cover the skill classifier (Section 2.1), the audit of the two quantitative explanation tiers (Section 2.2), and the
thematic analysis of the six coach interviews (Section 2.3).


                                                            12

Running Title for Header




Figure 5: Coach-evaluation viewer used in Study 2. Coaches replay a recorded punch in the 3-D skeleton view and
inspect the three system outputs together: the CAA channel attribution, the DCS counterfactual, and the GNG narrative.
The payload panel scrolls in the viewer, and only its first lines are shown here. This is the prototype shown during the
coach interviews in Study 2, and the feedback in it illustrates how the model responds to its inputs. Section 3.5 states
what the DCS output does and does not establish.




                                                          13

Running Title for Header



Table 3: Per-participant LOPO AUC. Each participant’s calibrated scores, averaged over the five seeds, are compared
with the opposite-class punches from the other folds. The ± is the standard deviation of that AUC across the five
single-seed heads, and the interval is a bootstrap over participants.
  Participant                                            Punches                   LOPO AUC
 E1                                                             313                  0.503 ± 0.291
 E2                                                             138                  0.973 ± 0.055
 E3                                                             174                  1.000 ± 0.002
 E4                                                             151                  1.000 ± 0.001
 E5                                                             267                  0.873 ± 0.123
 N1                                                             499                  0.595 ± 0.136
 N2                                                             296                  0.763 ± 0.128
 N3                                                             310                  0.940 ± 0.114
 N4                                                             222                  0.944 ± 0.068
 N5                                                             279                  0.877 ± 0.102
 N6                                                             351                  0.700 ± 0.131
 N7                                                             227                  0.829 ± 0.118
 N8                                                             418                  0.962 ± 0.135
 N9                                                             225                  0.994 ± 0.135
 N10                                                            274                  0.668 ± 0.173
 N11                                                            172                  0.851 ± 0.134
 N12                                                            397                  0.835 ± 0.168
 Mean over participants                                                                0.842 ±0.097
  bootstrap 95% CI                                                                     [0.769, 0.907]


2.1     Skill Classifier

The classifier reaches a mean-over-participants LOPO AUC of 0.842 (bootstrap 95% CI [0.769, 0.907] over participants).
Table 3 gives the per-participant breakdown.
Thirteen of the 17 exceed 0.70, and seven exceed 0.90. The three lowest are E1 at 0.503, N1 at 0.595 and N10 at 0.668.
Expert and novice folds reach about the same AUC, 0.869 and 0.830 on average.

2.1.1    Uncertainty in the Reported AUC
The 0.842 point estimate is the five-seed ensemble. The ±0.097 reported with it is the standard deviation over all
five seeds. The two are different quantities and Table 4 reports them separately. Two bootstrap intervals accompany
them, and they answer different questions. The first, [0.769, 0.907], resamples the participants but leaves each one’s
comparison pool as it is, so it asks how the cohort’s AUCs would vary. The second, [0.630, 0.995], resamples the
participants and rebuilds the pools, so drawing one expert twice changes the pool every novice is scored against, and the
whole set of AUCs moves with it. The second is the wider and more conservative of the two. The subject-level AUC
over the 17 independent participants is 0.917, and performance is uniform across punch types.

2.1.2    Baselines and Controls
Table 5 reports conventional classifiers over hand-crafted biomechanical features under the same protocol, with controls.
Duration alone reaches 0.442 and punch type alone 0.285, both at or below chance, so neither is carrying the result.
That comparator is deliberately strong. Its features encode magnitude, peak timing, kinetic-chain layer membership and
inter-segment lags, and selecting them required knowing the sport. The encoder is frozen and pretrained on generic
time series, and only a 0.86M-parameter head is fitted. Matching those features without any sport-specific design is
the property we want, because the same pipeline then carries over to another movement. The encoder also keeps each
series separate across eight phase bins, so DCS can exchange a layer and still preserve when within the punch each part
occurred. Per-channel scalars would carry magnitude but not shape.

2.1.3    Ablations
To assess the contribution of the encoder-side choices, we removed each one in turn and re-ran the LOPO evaluation
under the reported protocol. Each arm is compared with the unmodified pipeline run through the same code, and we


                                                           14

Running Title for Header



Table 4: Performance by punch type, and the uncertainty behind the reported AUC. The five-seed ensemble and the
spread across single seeds are different quantities and are reported separately.
 Punch Type                                Punches AUC                           95% CI
 Jab                                           834     0.854                        [0.776, 0.925]
 Cross                                         864     0.801                        [0.695, 0.895]
 Lead hook                                     727     0.855                        [0.770, 0.925]
 Rear hook                                     694     0.851                        [0.761, 0.935]
 Lead uppercut                                 858     0.853                        [0.771, 0.927]
 Rear uppercut                                 736     0.854                        [0.775, 0.926]
 Uncertainty behind the reported AUC
 Five-seed ensemble (reported)             0.842
 Per-seed AUCs                             0.767, 0.981, 0.720, 0.725, 0.846
 Mean over the five seeds                  0.808 (SD 0.097)
 Bootstrap over participants               [0.769, 0.907]
 Clustered bootstrap (pool resampled)      [0.630, 0.995]
 Subject-level AUC (n = 17)                0.917


Table 5: Conventional baselines and trivial controls, all under the same participant-independent protocol with out-
of-fold percentile calibration and a bootstrap over the 17 participants. Rows are comparable with each other; they
use hand-crafted biomechanical features rather than the MOMENT encoder, so they are not directly comparable with
Table 3.
 Punch AUC                                      95% CI            Subject AUC
 Controls
 Duration only                                       0.442         [0.388, 0.493]                                 0.433
 Punch type only                                     0.285         [0.234, 0.339]                                 0.167
 Duration and punch type                             0.473         [0.420, 0.525]                                 0.567
 Baselines
 Gradient-boosted trees                              0.811         [0.743, 0.877]                                 0.917
 Logistic regression (L2)                            0.600         [0.487, 0.713]                                 0.683
 Random forest                                       0.727         [0.639, 0.810]                                 0.833


report what removing the choice costs. Keeping MOMENT’s per-series normalization costs 0.277 AUC and leaves the
classifier close to chance, since the embedding then carries only the shape of each trajectory and not the posture or
range of motion that separate the classes. Encoding the punches at their native rate rather than upsampled by three costs
0.076. Replacing the encoder with the mean and standard deviation of each series in each phase bin, fed to the same
head, costs 0.064.

2.1.4    Held-Out Pairs
Holding out one expert and one novice together, so a single head scores both, gives a mean of 0.798 over all 60 pairs on
one seed (clustered [0.574, 0.987]). The pooled protocol on that seed gives 0.767, so comparing across separately fitted
heads is not what produces the result. The median is 0.968, the distribution being pulled down by pairs involving E1
(Section 3.3). The per-expert breakdown is in the supplementary material.

2.2     Explanation-Quality Audit

We audit the two quantitative tiers on the LOPO classifier. Table 6 reports the CAA attribution of each joint and plantar
zone and the DCS layer substitutions. Figure 6 shows the attribution split by held-out class.

2.2.1    Attribution
On novice held-out folds, the pelvis and the left hip carry the largest attributions, 0.0207 and 0.0191, about three times
the next group of joints. The left elbow, right elbow, right hip and lumbar spine follow between 0.0067 and 0.0051,
and the shoulders sit at or below 0.0042. On expert held-out folds, every attribution is smaller, and the left elbow


                                                             15

Running Title for Header




Table 6: Explanation-quality audit under LOPO. CAA: the mean change in expert probability when that joint’s or zone’s
series are permuted across punches, split by the held-out participant’s class. DCS: change in expert probability when a
layer’s series are substituted with those of the matched expert exemplar.
  CAA—Attribution |ϕj |
  Joint/Zone                         Novice Held-Out                                  Expert Held-Out
 Pelvis                                   0.0207                                              0.0034
 L. hip                                   0.0191                                              0.0083
 R. hip                                   0.0057                                              0.0017
 Lumbar                                   0.0051                                              0.0044
 L. shoulder                              0.0042                                              0.0009
 R. shoulder                              0.0031                                              0.0021
 L. elbow                                 0.0067                                              0.0099
 R. elbow                                 0.0063                                              0.0031
 L. heel                                  0.0009                                              0.0002
 L. midfoot                               0.0008                                              0.0007
 L. forefoot                              0.0009                                              0.0005
 R. forefoot                              0.0002                                              0.0001
 R. midfoot                               0.0004                                              0.0002
 R. heel                                  0.0004                                              0.0002
 DCS—counterfactual substitution
 Layer Replaced                                         Mean ∆pk , Novice Held-Out
 Foundation                                                         +0.231
 Engine                                                             +0.315
 Delivery                                                           +0.304




                (a) Joints                                                     (b) Plantar zones
       Pelvis                                                        L. heel
       L. hip
                                                                 L. midfoot
       R. hip
     Lumbar                                                      L. forefoot
 L. shoulder                                                     R. forefoot
 R. shoulder
                                                                 R. midfoot
    L. elbow
    R. elbow                                                        R. heel
                0     5       10      15       20     25                  0.00     0.25 0.50 0.75 1.00 1.25
                    mean | j| over held-out folds (×10 3)                         mean | j| over held-out folds (×10 3)
                                  novice held-out (12 folds)          expert held-out (5 folds)

Figure 6: Mean CAA attribution per unit under LOPO, split by the held-out participant’s class. (a) The eight joints.
(b) The six plantar zone forces. The two panels are on different x scales. Both show the free permutation, which
Section 2.2.4 reports as an upper bound.




                                                            16

Running Title for Header



Table 7: DCS and CAA per novice participant, both under the punch-type-matched scope. Mean rise in expert
probability when each kinetic-chain layer is replaced with that of the nearest expert punch of the same punch type,
the layer with the largest rise, whether that layer separates from the runner-up at 95% confidence, and the joint or zone
with the largest CAA attribution on that participant’s fold. A check mark (✓) indicates that the 95% bootstrap interval
on the difference between the largest and second-largest rise excludes zero, so the largest rise is resolved. Where the
largest rise is not resolved (–), the system reports that no single region is singled out.
 Participant        Foundation          Engine          Delivery       Largest Rise        Resolved       Top CAA Unit
 N1                   +0.213           +0.380            +0.219        Engine                  ✓          L. hip
 N2                   +0.363           +0.219            +0.121        Foundation              ✓          L. hip
 N3                   +0.187           +0.295            +0.407        Delivery                ✓          L. hip
 N4                   +0.272           +0.244            +0.210        Foundation              –          Pelvis
 N5                   +0.190           +0.404            +0.341        Engine                  ✓          R. elbow
 N6                   +0.248           +0.400            +0.152        Engine                  ✓          Pelvis
 N7                   +0.395           +0.597            +0.305        Engine                  ✓          Lumbar
 N8                   +0.107           +0.194            +0.508        Delivery                ✓          Lumbar
 N9                   +0.263           +0.277            +0.114        Engine                  –          L. shoulder
 N10                  +0.086           +0.059            +0.529        Delivery                ✓          Lumbar
 N11                  +0.324           +0.429            +0.512        Delivery                ✓          L. shoulder
 N12                  +0.123           +0.283            +0.224        Engine                  ✓          L. hip


leads at 0.0099, followed by the left hip at 0.0083 (Table 6, Figure 6). The spread across folds is wide relative to the
gaps between neighboring joints, so those orderings are not resolved for either class. The plantar zones sit an order of
magnitude below the joints, the highest at 0.0009.

2.2.2   Counterfactual
Averaged over the novice folds, replacing a layer with that of the matched expert raises the expert probability by +0.231
for Foundation, +0.315 for Engine and +0.304 for Delivery. Constraining the donor to the same punch type separates
the three layers. With the donor drawn from any punch type, the three means are +0.275, +0.272 and +0.272, which
do not separate the layers. Section 2.2.5 reports both scopes alongside a matched-novice control. The primary gap
differs by participant (Table 7). It is Engine for six of the 12 novices, Delivery for four and Foundation for two, and for
a given novice it is often large. Engine raises N7 by +0.597, Delivery raises N10 by +0.529, and Foundation raises N7
by +0.395. The largest rise separates from the runner-up at 95% confidence for ten of the 12.

2.2.3   Agreement
In the aggregate, the two tiers point at the same part of the body. Both are reported here under the punch-type-matched
scope, so the comparison is between like and like. The proximal units carry the attribution on novice folds, with the
pelvis, a hip or the lumbar spine ranked first for nine of the 12 novices, and the layer with the largest rise is a proximal
one, Engine or Foundation, for eight of the 12.
Per participant, the agreement is weaker. Table 7 lists each novice’s most attributed unit beside the layer whose
substitution moves the model most. The attributed unit falls inside that layer for four of the 12. The attribution ranking
is much the same for everyone, with a proximal unit on top for nine, whereas the largest rise moves between all three
layers, so the unit CAA ranks first is often outside the layer DCS names.
That difference is expected rather than a problem, because the two tiers answer different questions. CAA reports which
series the prediction rests on as thrown, and that is the trunk and hips for almost everyone, since those are the series
that separate the classes. DCS reports which region an expert’s version would change most for one person, and that
depends on where that person differs from the experts the model learned from. A joint can be what the classifier looks
at without being the layer whose substitution moves the model most for that novice, which is why the two tiers are
reported separately.

2.2.4   Permutation Scope and Rank Resolution
Table 6 permutes freely across the participant’s punches so that a replacement may come from a different punch type.
Restricting it to the same type cuts magnitudes by about four (Table 8), so those values are upper bounds, but the
ordering survives (ρ = 0.92 novice, 0.74 expert).


                                                            17

Running Title for Header



Table 8: Attribution under the free permutation of Table 6 and under a permutation restricted to the same punch type,
with a bootstrap interval on the within-type value for novice folds. Both columns are a fresh draw of the shuffle, so the
free column differs from Table 6 by up to 0.0015, within the shuffling standard error. Rank agreement between the two
scopes over all 14 units is Spearman ρ = 0.92 (novice) and 0.74 (expert), and no adjacent pair in the novice ranking
separates at 95% confidence. The six plantar zones are omitted from the table and all sit below 0.001 under both scopes.
The median absolute pairwise correlation between the 28 series is 0.08.
                                          Novice Held-Out                                     Expert Held-Out
 Joint/Zone                 Free            Within-Type            95% CI                 Free            Within-Type
 Pelvis                    0.0192              0.0050              [0.0020,             0.0025               0.0030
                                                                   0.0084]
 L. hip                    0.0192              0.0041              [0.0020,             0.0088               0.0026
                                                                   0.0066]
 R. hip                    0.0059              0.0020              [0.0010,             0.0027               0.0018
                                                                   0.0035]
 Lumbar                    0.0051              0.0030              [0.0016,             0.0043               0.0010
                                                                   0.0047]
 L. shoulder               0.0042              0.0011              [0.0005,             0.0010               0.0039
                                                                   0.0017]
 R. shoulder               0.0033              0.0010              [0.0003,             0.0017               0.0010
                                                                   0.0020]
 L. elbow                  0.0062              0.0011              [0.0005,             0.0110               0.0037
                                                                   0.0017]
 R. elbow                  0.0068              0.0013              [0.0005,             0.0045               0.0021
                                                                   0.0022]



On novice folds, the pelvis, hips and lumbar spine carry 3.1× the attribution of the shoulders and elbows, a paired
difference of +0.0024 [+0.0009, +0.0041]. On expert folds, the groups do not separate. No adjacent pair separates
at 95%, so we read the attribution as locating the prediction in the trunk and hips without ranking individual joints.
Because ϕ is averaged over a participant’s punches, it summarizes the participant rather than the punch in front of the
athlete, and the narrative tier states it in those terms. Two limits apply throughout: correlated series make ϕ a lower
bound, and a channel constant within a participant is invisible to permutation.

2.2.5     Donor Controls for the Counterfactual

Table 9 reports six donor pools. The matched-novice pool is the control, and it is decisive: a novice donor does not raise
the expert probability at all but lowers it by −0.024, −0.005 and −0.049. The rise under an expert donor is therefore
specific to the donor being an expert, and replacing tokens on its own does not produce it. Donor choice still matters.
Taking the farthest expert rather than the nearest moves the layers to +0.156, +0.066 and +0.563. So ∆p is a property
of the donor as much as of the athlete, and we do not read it as a distance to be closed. At participant level, the largest
rise is resolved for 10 of 12 novices. For the other two, the system reports that no single region is singled out. Under the
unmatched donors of the submitted version, several margins were far narrower, N11’s being 0.013, which is the case
matching by punch type resolves.


2.3     User Study

The thematic analysis of the six interviews produced 36 initial codes and six themes.

2.3.1     Theme 1: DCS Lets a Coach Reach More Athletes

All six coaches said DCS was the tier they would use most, because it lets them reach more athletes. In a class of 15 to
30, the limit is not what a coach knows but how many people they can watch closely in one session. DCS names one
region per athlete, which the coaches read as the highest-leverage place to look so that the coach can go straight to a
cue. C1, who runs a youth program, said, “The limiting factor in youth coaching is how many kids I can observe in a
single class. This helps me quickly see what is going on.”


                                                            18

Running Title for Header



Table 9: Counterfactual substitution under different donor pools, as the mean rise in expert probability over the twelve
novice folds. The novice-donor row is the control: the part of the rise it reproduces is sensitivity to substitution rather
than to expertise. The last row is the novice-donor rise as a share of the same-type expert-donor rise. Under the
same-type nearest expert donor, the primary gap is resolved at 95% confidence for 10 of 12 novices.
  Donor Pool                                          Foundation                 Engine                   Delivery
 Expert donor, any punch type (as submitted)             +0.275                   +0.272                  +0.272
 Expert donor, same punch type                           +0.231                   +0.315                  +0.304
 Novice donor, same punch type                           −0.024                   −0.005                  −0.049
 Random expert donor                                     +0.248                   +0.283                  +0.322
 Farthest expert donor                                   +0.156                   +0.066                  +0.563
 5th-nearest expert donor                                +0.316                   +0.302                  +0.217
 Novice share of the expert effect                        −10%                     −2%                     −16%


2.3.2   Theme 2: What Fits Depends on the Coach
Coaches mapped the three tiers to audiences much as SPAR intends, but they split them by coaching role rather than by
athlete skill. The four group-class coaches (C1, C2, C4, C5) said CAA had no place in class (“I don’t look at movement
that way,” C4). The two who work in a technique-analysis role (C3, C6) would use CAA the other way round, to check
their own understanding of a punch after the fact (“A punch happens so quickly. This lets me look at it more objectively.”
C6). Every coach said they would use DCS in class and GNG as a take-home tool. DCS fit the floor because it gives
one cue per athlete that a coach can act on between rounds without stopping to interpret a display. GNG fit the time
after class because it is written text the athlete can review with their own understanding later.

2.3.3   Theme 3: One Voice Does Not Fit Every Audience
The slightly formal voice of the GNG paragraph split the coaches. Four (C1, C2, C4, C6) liked it for take-home material
(“People at nice gyms want the experience to feel premium. The text being slightly formal looks good,” C2). The other
two (C3, C5) felt the same voice was wrong for talking to an athlete face to face and wanted to be able to change it, one
register for a written summary and a blunter one for the floor (“different voice for different people,” C3).

2.3.4   Theme 4: SPAR Can Train New Coaches
The four coaches with trainer-certification duties (C1, C3, C4, C6) saw SPAR as a potential tool for developing coaches,
separate from its use with athletes. New trainers often cannot name what they are seeing. The narrative gives them the
words for it, and once they have seen the pattern enough times, they no longer need the system (“With the system telling
them that the issue is in the engine layer, work on hip rotation, they start to develop a vocabulary.” C3).

2.3.5   Theme 5: Families as Part of Youth Coaching
Both youth-program coaches (C1, C4) raised a use we had not planned for, the GNG paragraph, as a way to keep
parents involved. Both linked family involvement to kids staying in the program (“Kids stay in programs when their
families get invested. If the only person who knows what the kid is working on is me, the kid doesn’t get reinforcement
at home.” C4). Both were also clear that children should not see CAA displays of their own bodies (“Kids should be
feeling the punch, learning to trust their bodies, not analyzing themselves,” C1), so in a youth setting CAA is used just
by the coach and the parent.

2.3.6   Theme 6: Traceability Earns Trust
Two coaches (C5, C6) said they trusted the feedback because they could see where it came from. Each assessment
names the joints the prediction rested on, and the region whose correction most raised it, and the narrative is written
from those two facts alone, so any cue can be traced back to what produced it. C5 put it in terms of the narrative’s inputs
(“The summary text can be trusted more since I know what’s being fed into it.”). C6 contrasted it with AI products that
vendors had pitched before (“We trust it more when we can see what the system is seeing.”).

2.3.7   Other Feedback
Outside the six themes, the coaches pointed out gaps that stop the system from being deployable, and most are
engineering problems rather than model problems. Setup takes about 5 minutes per person now, and the coaches wanted


                                                            19

Running Title for Header


it under a minute. For the outputs, they wanted the CAA display to show direction, the GNG paragraph to have a
send-to-member export, and an adjustable voice. They also wanted the system on a phone or tablet they could use while
coaching rather than on a laptop, and a finer set of cues for advanced and competitive members. These requests came
mostly from the two coaches who work with competitive members (C3, C6).


3     Discussion

3.1   A Three-Tier Explanation Framework for Multiple Audiences

SPAR explains one skill prediction at three tiers for three audiences. We designed CAA, DCS, and GNG for those
tiers, and each is defined by what it gives its audience. Any method that produces the same output could take its place.
Shapley values could be used for CAA, a generative counterfactual for DCS, or a different language model for GNG.
What we argue in this paper is that the structure of the explanation matters. In our case, a skill prediction is presented
differently to the different people who will act on it at the level at which each of them reasons.
The idea that an explanation depends on who receives it is not new. The main xAI taxonomy makes the audience part of
the definition of an explanation [54], and the social-science account holds that people expect explanations to be selected
and contrastive rather than complete [66]. However, a system that acts on this idea is rare. Most xAI work in medicine
and wearable sensing produces a single saliency map and leaves the reader to interpret it [57, 56], and clinical work has
argued that such maps are the wrong output for a practitioner [65].
Study 2 supports the same idea from the practitioner’s side. Together with the literature above, it suggests that one
explanation is unlikely to serve every person who must act on the same model output. Giving each audience its own tier
that traces back to the model is a reasonable design requirement for such systems.

3.2   A Wider Spectrum of Explanations

The three audiences in the previous section were fixed in advance. During Study 2 we learned that there are more
audiences and more relationships between them than the three we designed for. The coaches split the tiers by their own
role rather than by athlete skill; two of them wanted the narrative in one voice for a written summary and another for
the floor, and the youth coaches wanted the paragraph to reach parents while the attribution stayed away from the child.
A framework with three fixed tiers cannot follow this, since the audiences are not fixed and new ones will appear in
every gym the system enters. A more general design would let the audience be set at use rather than at design time.
GNG is a practical place for this spectrum to be developed from. The narrative model currently sees the punch only
through a short text payload, a primary gap, and three joint names, so everything it can say has to pass through that
bottleneck. This does not have to be the case. The encodings of the punch that the classifier uses could be passed to the
language model directly through a learned projection into its embedding space, which is how vision-language models
take in image encoder tokens [74] and how time-series work maps series into a language model’s token space [75].
The language model would then have the movement itself to reason over rather than a summary of it. It could answer a
coach’s follow-up question, compare two of the athlete’s punches, or describe a trend over sessions without a separate
tier for each. The cost is the grounding guarantee that the coaches valued (Theme 6). With the encodings in the prompt,
there is no payload to check the narrative against, so a model of this kind would need to state the reasoning it relied
on alongside the narrative. Reinforcement learning offers ways to train a model to reason in this way, such as group
relative policy optimization, which has been used to elicit explicit reasoning in language models [76], and we leave that
as an open question for future work.

3.3   An Expert Outside the Training Distribution

The explanation tiers are only as good as the classifier they explain. In our cohort, one expert performed differently
from the other four. E1 has the lowest fold AUC at 0.503. Averaged over its punches, E1’s expert probability is 0.41,
the same as the average novice, whereas the other four experts average 0.73 to 0.99. With E1 sitting among the novices,
small changes between seeds move its punches above or below theirs, which is the ±0.29 in Table 3.
A score this low means the classifier found little in E1’s punches that it had learned to associate with experts, and we
attribute this to the experts it learned from. E1’s fold trains on the other four experts, and those four are more similar to
each other than any of them is to E1. To quantify this, we computed the cosine similarity between each participant’s
mean token and the mean token of the other experts. E1 scores 0.80 on this measure, the other four experts score between
0.91 and 0.95, and 11 of the 12 novices score above 0.80 against the same four experts. E1’s three nearest participants
by the same measure are all novices, whereas every other expert’s nearest participant is an expert. The classifier learned


                                                             20

Running Title for Header


what those four experts look like, and E1 does not look like them. This is a consequence of the cohort size, and more
experts would address it.

3.4     Beyond Boxing

The work presented here revolves around boxing, but the explanation framework is more general. It applies wherever a
prediction must be explained to several kinds of people. Clinical and rehabilitation settings are a growing example,
since the same prediction there may have to be explained differently to each of the people who rely on it.
In a gait clinic, for example, a system might flag a patient’s gait as a fall risk. That prediction could be used by
many different people. A biomechanist wants to know which joints the model relied on, a physical therapist wants
to know what to work on in the next session, and the patient needs to hear it in plain language. A family member,
a referring physician, or an insurer may each need something different again. The same holds for rehabilitation exercises,
occupational movement, or any other setting where the people who act on a prediction need to trust it.
This is also how the framework relates to the wider xAI landscape. The field is usually organized by method,
with attribution methods such as SHAP and Grad-CAM [49, 47], counterfactual methods [58, 60], and natural-language
explanations forming separate lines of work that are compared on faithfulness to the model [55, 63]. SPAR does not
add a method to any of these lines. It organizes them by the person they serve rather than by the technique. In this
paper, that meant one method per tier, and Section 3.2 describes a version in which the narrative tier covers more of the
range on its own. In either case, the existing xAI literature supplies the parts, and the framework is a way of arranging
those parts around the people who will use them.

3.5     Scope of the Classification Task

Every punch inherits the experience category of the person who threw it, so the classifier separates two groups
differing in training history. That is experience-group classification, and we keep it distinct from assessment of punch
quality throughout.
A higher expert probability therefore tells us nothing about whether a punch was better, because nothing in the data
records whether it was. A rise under substitution shows classifier sensitivity, and says nothing about whether the
movement is available to the athlete or whether the change would help. Establishing either needs an independent
measure of technique, which this study lacks. We present the DCS output as an exploratory hypothesis; the narrative
tier inherits that status, and the coaches’ view that the tier is useful is not evidence that its output is correct.

3.6     Limitations

Several limitations qualify these findings.

3.6.1    Cohort Size
The 17 participants put us at the low end of the IMU literature for cross-subject work, and the bootstrap intervals over
participants span roughly ±0.07. With five experts, each LOPO fold learns what an expert looks like from four people,
and Section 3.3 shows what happens when one of the five does not resemble the others.

3.6.2    Reliability of the Joint Angles
The explanations presume the inverse kinematics recovers the joints well. The model, its widened coordinate ranges,
the sensor-to-segment registration and the solver’s orientation weights are in the supplementary material. Residuals
vary by sensor (Table 10), from 3.1◦ at the thorax to 22.8◦ at the sacrum, with a cohort mean of 9.5◦ . Heading drift
and garment movement are unquantified: the magnetometer is disabled with no post-session static pose, and these
recordings hold no independent measure of fabric motion. Per-joint attribution on the right arm should be read with that
in mind.

3.6.3    Binary Skill Label
Experts had three or more years of competitive boxing, and novices had one year or less. Skill is a continuum, and it
keeps changing from three years of experience to more, so two classes cannot place a boxer between the groups or
separate two boxers within one.


                                                           21

Running Title for Header



Table 10: Mean inverse-kinematics orientation residual per IMU, as reported by the OpenSense solver and averaged
over participants.
    Sensor                                                                                            Mean Residual (◦ )
    Sacrum                                                                                                          22.8
    L. elbow                                                                                                        13.1
    L. shoulder                                                                                                     10.0
    R. elbow                                                                                                         8.2
    R. quad                                                                                                          7.3
    R. shoulder                                                                                                      6.2
    L. quad                                                                                                          5.7
    Thorax                                                                                                           3.1
    Cohort mean                                                                                                      9.5



3.6.4    Punch-Level Labels
Every punch has the label of the person who threw it, so an expert’s poor punch is labeled expert and a novice’s
best punch is labeled novice. Labeling individual punches is difficult, since a punch has no outcome measure in our
recordings and coaches may not agree on it. The consequence is set out in Section 3.5 and runs through everything
above: what is validated here is a group contrast, and no result in this paper establishes that any individual punch was
well or badly thrown.

3.6.5    Stance
Every participant boxed orthodox, so the lead side is the left side for the whole cohort. A southpaw would reverse this,
and we have not tested whether the classifier transfers across stances.


4     Conclusions

Wearable boxing systems today mostly report which punch was thrown, and the lab studies that can describe technique
do not follow the athlete out of the lab. SPAR addresses that gap. It instruments the full kinetic chain with eight IMUs
and a pair of pressure insoles, converts the sensor orientations into anatomical joint angles through a musculoskeletal
model calibrated to each participant, and assigns each punch to its thrower’s experience group with a small transformer
over a frozen time-series encoder. We collected 4713 punches of six types from 17 participants, five experts with three
or more years of competitive boxing and 12 novices with one year or less, and the classifier reaches a LOPO AUC of
0.842 on those data, with a subject-level AUC of 0.917 over the 17 independent participants, and a wide interval once
the shared comparison pool is resampled.
The prediction on its own is not useful to a coach. CAA reports which joints the prediction rested on for the analyst,
DCS names the kinetic-chain region whose substitution the model responds to most, which illustrates how the model
responds to its inputs rather than prescribing a correction, and GNG writes both into a paragraph for the athlete that says
nothing the first two tiers did not produce. The classifier separates experience groups and never measures the quality
of individual punches, a scope the explanation tiers inherit. The system was evaluated with six practicing coaches,
who said they would use the counterfactual in class settings and the narrative as take-home material and who found
two audiences we had not designed for. This evidence shows that explanations need to be formatted and presented
differently for different audiences.
The work presented here is not tied to boxing or to wearable sensing. Any system that conveys a prediction to different
kinds of people faces the same problem, and each of those people needs an explanation they can act on.


References

 [1] Valentina Camomilla, Elena Bergamini, Silvia Fantozzi, and Giuseppe Vannozzi. Trends supporting the in-field
     use of wearable inertial sensors for sport performance evaluation: A systematic review. Sensors, 18(3):873, 2018.
 [2] Marouen Souaifi, Wissem Dhahbi, Nidhal Jebabli, Halil İbrahim Ceylan, Manar Boujabli, Raul Ioan Muntean, and
     Ismail Dergaa. Artificial intelligence in sports biomechanics: A scoping review on wearable technology, motion
     analysis, and injury prevention. Bioengineering, 12(8):887, 2025.


                                                            22

Running Title for Header


 [3] John Ressman, Wilhelmus Johannes Andreas Grooten, and Eva Rasmussen-Barr. Visual assessment of movement
     quality: a study on intra-and interrater reliability of a multi-segmental single leg squat test. BMC Sports Science,
     Medicine and Rehabilitation, 13(1):66, 2021.
 [4] Timothy J Walilko, David C Viano, and Cynthia A Bir. Biomechanics of the head for olympic boxer punches to
     the face. British journal of sports medicine, 39(10):710–719, 2005.
 [5] Seth Lenetsky, Nigel Harris, and Matt Brughelli. Assessment and contributors of punching forces in combat sports
     athletes: Implications for strength and conditioning. Strength & Conditioning Journal, 35(2):1–7, 2013.
 [6] Riki Lindsay and Seth Lenetsky. The contribution of expert coachesâ experiential knowledge in understanding
     punching performance in boxers. Journal of Emerging Sports Studies, 3(1), 2020.
 [7] Daniel Dinu and Julien Louis. Biomechanical analysis of the cross, hook, and uppercut in junior vs. elite boxers:
     implications for training and talent identification. Frontiers in sports and active living, 2:598861, 2020.
 [8] Matthew TO Worsey, Hugo G Espinosa, Jonathan B Shepherd, and David V Thiel. An evaluation of wearable
     inertial sensor configuration and supervised machine learning models for automatic punch classification in boxing.
     IoT, 1(2):360–381, 2020.
 [9] Saravanan Manoharan, John Warburton, Ravi Hegde, Ranganathan Srinivasan, and Babji Srinivasan. Punch types
     and range estimation in boxing bouts using imu sensors. In 2023 IEEE International Conference on Internet of
     Things and Intelligence Systems (IoTaIS), pages 97–102. IEEE, 2023.
[10] Hongyu Xue, Chaoran Han, and Dinghuang Zhu. Limb biomechanics in combat sports: insights from wearable
     sensor technology. Frontiers in Bioengineering and Biotechnology, 13:1663592, 2025.
[11] Tobias Menzel and Wolfgang Potthast. Application of a validated innovative smart wearable for performance
     analysis by experienced and non-experienced athletes in boxing. Sensors, 21(23):7882, 2021.
[12] Liwa Sha and Wen Hsin Chiu. Wearable sensor-based analysis of punch acceleration and plantar pressure
     distribution in boxing. Sensors, 26(9):2707, 2026.
[13] S Tajibaev, AT Axmedov, U Shomirzaev, and IK Buranov. The forward step in a boxer candidate for master of
     sports: A biomechanical analysis by 3d ma technology. Mental Enlightenment Scientific-Methodological Journal,
     5(07):246–263, 2024.
[14] Charles Stewart, Ross Cornett, Julien S Baker, Yaodong Gu, Frédéric Dutheil, and Ukadike Chris Ugbolue.
     The role of lower limb kinetics in boxing punches and the impact of fatigue on biomechanical performance.
     Bioengineering, 12(12):1355, 2025.
[15] Yang Liu, Zhiqiang Zhu, Xiuxiu Chen, Chengyuan Deng, Xiujie Ma, and Bin Zhao. Biomechanics of the lead
     straight punch of different level boxers. Frontiers in physiology, 13:1015154, 2022.
[16] David W Meister, Amy L Ladd, Erin E Butler, Betty Zhao, Andrew P Rogers, Conrad J Ray, and Jessica Rose.
     Rotational biomechanics of the elite golf swing: Benchmarks for amateurs. Journal of applied biomechanics,
     27(3):242–251, 2011.
[17] Alek Z Diffendaffer, Michael S Bagwell, Glenn S Fleisig, Yuki Yanagita, Megan Stewart, E Lyle Cain Jr, Jeffrey R
     Dugas, and Kevin E Wilk. The clinician’s guide to baseball pitching biomechanics. Sports Health, 15(2):274–281,
     2023.
[18] Robert M Kanko, Jereme B Outerleys, Elise K Laende, W Scott Selbie, and Kevin J Deluzio. Comparison of
     concurrent and asynchronous running kinematics and kinetics from marker-based and markerless motion capture
     under varying clothing conditions. Journal of Applied Biomechanics, 40(2):129–137, 2024.
[19] Xavier Marimon, Itziar Mengual, Carlos López-de Celis, Alejandro Portela, Jacobo Rodríguez-Sanz, Iria Andrea
     Herráez, and Albert Pérez-Bellmunt. Kinematic analysis of human gait in healthy young adults using imu sensors:
     exploring relevant machine learning features for clinical applications. Bioengineering, 11(2):105, 2024.
[20] Geoffrey T Burns, Jessica Deneweth Zendler, and Ronald F Zernicke. Validation of a wireless shoe insole for
     ground reaction force measurement. Journal of sports sciences, 37(10):1129–1138, 2019.
[21] Ryan Chambers, Tim J Gabbett, Michael H Cole, and Adam Beard. The use of wearable microsensors to quantify
     sport-specific movements. Sports medicine, 45(7):1065–1081, 2015.
[22] Mahdi Hamidi Rad, Vincent Gremeaux, Farzin Dadashi, and Kamiar Aminian. A novel macro-micro approach
     for swimming analysis in main swimming techniques using imu sensors. Frontiers in bioengineering and
     biotechnology, 8:597738, 2021.
[23] Christopher L Camp, Stacy Loushin, Stuart Nezlek, Anthony P Fiegen, Dan Christoffer, and Kenton Kaufman.
     Are wearable sensors valid and reliable for studying the baseball pitching motion? an independent comparison
     with marker-based motion capture. The American journal of sports medicine, 49(11):3094–3101, 2021.


                                                          23

Running Title for Header


[24] Manju Rana and Vikas Mittal. Wearable sensors for real-time kinematics analysis in sports: A review. IEEE
     Sensors Journal, 21(2):1187–1207, 2020.
[25] Thomas Seel, Jorg Raisch, and Thomas Schauer. Imu-based joint angle measurement for gait analysis. Sensors,
     14(4):6891–6909, 2014.
[26] Scott L Delp, Frank C Anderson, Allison S Arnold, Peter Loan, Ayman Habib, Chand T John, Eran Guendelman,
     and Darryl G Thelen. Opensim: open-source software to create and analyze dynamic simulations of movement.
     IEEE transactions on biomedical engineering, 54(11):1940–1950, 2007.
[27] Mazen Al Borno, Johanna O’Day, Vanessa Ibarra, James Dunne, Ajay Seth, Ayman Habib, Carmichael Ong,
     Jennifer Hicks, Scott Uhlrich, and Scott Delp. Opensense: An open-source toolbox for inertial-measurement-
     unit-based measurement of lower extremity kinematics over long durations. Journal of neuroengineering and
     rehabilitation, 19(1):22, 2022.
[28] Patrick Slade, Ayman Habib, Jennifer L Hicks, and Scott L Delp. An open-source and wearable system for
     measuring 3d human motion in real-time. IEEE Transactions on Biomedical Engineering, 69(2):678–688, 2021.
[29] Angelos Karatsidis, Moonki Jung, H Martin Schepers, Giovanni Bellusci, Mark De Zee, Peter H Veltink, and
     Michael Skipper Andersen. Musculoskeletal model-based inverse dynamic analysis under ambulatory conditions
     using inertial motion capture. Medical engineering & physics, 65(1):68–77, 2019.
[30] Benjamin E Sibson, Jacob J Banks, Ali Yawar, Andrew K Yegian, Dennis E Anderson, and Daniel E Lieberman.
     Using inertial measurement units to estimate spine joint kinematics and kinetics during walking and running.
     Scientific Reports, 14(1):234, 2024.
[31] Wangyang Xu, Bo Gong, Xinbi Zhang, and Diyan Zhang. Knee kinematics and kicking distance: An imu and
     opensim-based cross-sectional study. Frontiers in Sports and Active Living, 7:1605545, 2025.
[32] Oscar D Lara and Miguel A Labrador. A survey on human activity recognition using wearable sensors. IEEE
     communications surveys & tutorials, 15(3):1192–1209, 2012.
[33] Andreas Bulling, Ulf Blanke, and Bernt Schiele. A tutorial on human activity recognition using body-worn inertial
     sensors. ACM Computing Surveys (CSUR), 46(3):1–33, 2014.
[34] Ling Bao and Stephen S Intille. Activity recognition from user-annotated acceleration data. In International
     conference on pervasive computing, pages 1–17. Springer, 2004.
[35] Stephen J Preece, John Yannis Goulermas, Laurence PJ Kenney, and David Howard. A comparison of feature
     extraction methods for the classification of dynamic activities from accelerometer data. IEEE Transactions on
     Biomedical Engineering, 56(3):871–879, 2008.
[36] Jianbo Yang, Minh Nhut Nguyen, Phyo Phyo San, Xiaoli Li, Shonali Krishnaswamy, et al. Deep convolutional
     neural networks on multichannel time series for human activity recognition. In Ijcai, volume 15, pages 3995–4001.
     Buenos Aires, Argentina, 2015.
[37] Andrey Ignatov. Real-time human activity recognition from accelerometer data using convolutional neural
     networks. Applied Soft Computing, 62:915–922, 2018.
[38] Francisco Javier Ordóñez and Daniel Roggen. Deep convolutional and lstm recurrent neural networks for
     multimodal wearable activity recognition. Sensors, 16(1):115, 2016.
[39] Henry Friday Nweke, Ying Wah Teh, Mohammed Ali Al-Garadi, and Uzoma Rita Alo. Deep learning algorithms
     for human activity recognition using mobile and wearable sensor networks: State of the art and research challenges.
     Expert Systems with Applications, 105:233–261, 2018.
[40] Iveta Dirgová Luptáková, Martin Kubovčík, and Jiří Pospíchal. Wearable sensor-based human activity recognition
     with transformer model. Sensors, 22(5):1911, 2022.
[41] Pascal Vincent, Hugo Larochelle, Isabelle Lajoie, Yoshua Bengio, Pierre-Antoine Manzagol, and Léon Bottou.
     Stacked denoising autoencoders: Learning useful representations in a deep network with a local denoising criterion.
     Journal of machine learning research, 11(12), 2010.
[42] Harish Haresamudram, Apoorva Beedu, Varun Agrawal, Patrick L Grady, Irfan Essa, Judy Hoffman, and Thomas
     Plötz. Masked reconstruction based self-supervision for human activity recognition. In Proceedings of the 2020
     ACM International Symposium on Wearable Computers, pages 45–49, 2020.
[43] Huatao Xu, Pengfei Zhou, Rui Tan, Mo Li, and Guobin Shen. Limu-bert: Unleashing the potential of unlabeled
     data for imu sensing applications. In Proceedings of the 19th ACM Conference on Embedded Networked Sensor
     Systems, pages 220–233, 2021.
[44] Mononito Goswami, Konrad Szafer, Arjun Choudhry, Yifu Cai, Shuo Li, and Artur Dubrawski. Moment: A
     family of open time-series foundation models. arXiv preprint arXiv:2402.03885, 2024.


                                                          24

Running Title for Header


[45] Irineu Loturco, Fabio Y Nakamura, Guilherme G Artioli, Ronaldo Kobal, Katia Kitamura, Cesar C Cal Abad,
     Igor F Cruz, Felipe Romano, Lucas A Pereira, and Emerson Franchini. Strength and power qualities are highly
     associated with punching impact in elite amateur boxers. The Journal of Strength & Conditioning Research,
     30(1):109–116, 2016.
[46] Saravanan Manoharan, John Warburton, Ravi Sadananda Hegde, Ranganathan Srinivasan, and Babji Srinivasan.
     An active machine learning framework for automatic boxing punch recognition and classification using upper
     limb kinematics. Plos one, 20(5):e0322490, 2025.
[47] Ramprasaath R Selvaraju, Michael Cogswell, Abhishek Das, Ramakrishna Vedantam, Devi Parikh, and Dhruv
     Batra. Grad-cam: Visual explanations from deep networks via gradient-based localization. In Proceedings of the
     IEEE international conference on computer vision, pages 618–626, 2017.
[48] Mukund Sundararajan, Ankur Taly, and Qiqi Yan. Axiomatic attribution for deep networks. In International
     conference on machine learning, pages 3319–3328. PMLR, 2017.
[49] Scott M Lundberg and Su-In Lee. A unified approach to interpreting model predictions. Advances in neural
     information processing systems, 30, 2017.
[50] Marco Tulio Ribeiro, Sameer Singh, and Carlos Guestrin. " why should i trust you?" explaining the predictions of
     any classifier. In Proceedings of the 22nd ACM SIGKDD international conference on knowledge discovery and
     data mining, pages 1135–1144, 2016.
[51] Amit Dhurandhar, Pin-Yu Chen, Ronny Luss, Chun-Chen Tu, Paishun Ting, Karthikeyan Shanmugam, and Payel
     Das. Explanations based on the missing: Towards contrastive explanations with pertinent negatives. Advances in
     neural information processing systems, 31, 2018.
[52] Vitali Petsiuk, Abir Das, and Kate Saenko. Rise: Randomized input sampling for explanation of black-box models.
     arXiv preprint arXiv:1806.07421, 2018.
[53] Sara Hooker, Dumitru Erhan, Pieter-Jan Kindermans, and Been Kim. A benchmark for interpretability methods in
     deep neural networks. Advances in neural information processing systems, 32, 2019.
[54] Alejandro Barredo Arrieta, Natalia Díaz-Rodríguez, Javier Del Ser, Adrien Bennetot, Siham Tabik, Alberto
     Barbado, Salvador García, Sergio Gil-López, Daniel Molina, Richard Benjamins, et al. Explainable artificial
     intelligence (xai): Concepts, taxonomies, opportunities and challenges toward responsible ai. Information fusion,
     58:82–115, 2020.
[55] Wojciech Samek, Grégoire Montavon, Sebastian Lapuschkin, Christopher J Anders, and Klaus-Robert Müller.
     Explaining deep neural networks and beyond: A review of methods and applications. Proceedings of the IEEE,
     109(3):247–278, 2021.
[56] Khushi Kalasampath, KN Spoorthi, Sreeparvathy Sajeev, Sahil Sarma Kuppa, Kavya Ajay, and Angulakshmi
     Maruthamuthu. A literature review on applications of explainable artificial intelligence (xai). IEEE access,
     13:41111–41140, 2025.
[57] Erico Tjoa and Cuntai Guan. A survey on explainable artificial intelligence (xai): Toward medical xai. IEEE
     transactions on neural networks and learning systems, 32(11):4793–4813, 2020.
[58] Sandra Wachter, Brent Mittelstadt, and Chris Russell. Counterfactual explanations without opening the black box:
     Automated decisions and the gdpr. Harv. JL & Tech., 31:841, 2017.
[59] Ramaravind K Mothilal, Amit Sharma, and Chenhao Tan. Explaining machine learning classifiers through diverse
     counterfactual explanations. In Proceedings of the 2020 conference on fairness, accountability, and transparency,
     pages 607–617, 2020.
[60] Riccardo Guidotti. Counterfactual explanations and how to find them: literature review and benchmarking: R.
     guidotti. Data Mining and Knowledge Discovery, 38(5):2770–2824, 2024.
[61] Patrick Lewis, Ethan Perez, Aleksandra Piktus, Fabio Petroni, Vladimir Karpukhin, Naman Goyal, Heinrich
     Küttler, Mike Lewis, Wen-tau Yih, Tim Rocktäschel, et al. Retrieval-augmented generation for knowledge-
     intensive nlp tasks. Advances in neural information processing systems, 33:9459–9474, 2020.
[62] Baoyu Jing, Pengtao Xie, and Eric Xing. On the automatic generation of medical imaging reports. In Proceedings
     of the 56th annual meeting of the association for computational linguistics (volume 1: long papers), pages
     2577–2586, 2018.
[63] Alon Jacovi and Yoav Goldberg. Towards faithfully interpretable nlp systems: How should we define and evaluate
     faithfulness? In Proceedings of the 58th annual meeting of the association for computational linguistics, pages
     4198–4205, 2020.


                                                         25

Running Title for Header


[64] Chris Van der Lee, Albert Gatt, Emiel Van Miltenburg, and Emiel Krahmer. Human evaluation of automatically
     generated text: Current trends and best practice guidelines. Computer Speech & Language, 67:101151, 2021.
[65] Marzyeh Ghassemi, Luke Oakden-Rayner, and Andrew L Beam. The false hope of current approaches to
     explainable artificial intelligence in health care. The lancet digital health, 3(11):e745–e750, 2021.
[66] Tim Miller. Explanation in artificial intelligence: Insights from the social sciences. Artificial intelligence,
     267:1–38, 2019.
[67] F Landis Markley, Yang Cheng, John L Crassidis, and Yaakov Oshman. Averaging quaternions. Journal of
     Guidance, Control, and Dynamics, 30(4):1193–1197, 2007.
[68] Apoorva Rajagopal, Christopher L Dembia, Matthew S DeMers, Denny D Delp, Jennifer L Hicks, and Scott L
     Delp. Full-body musculoskeletal model for muscle-driven simulation of human gait. IEEE transactions on
     biomedical engineering, 63(10):2068–2079, 2016.
[69] Xiyuan Zhang, Diyan Teng, Ranak R Chowdhury, Shuheng Li, Dezhi Hong, Rajesh K Gupta, and Jingbo Shang.
     Unimts: Unified pre-training for motion time series. Advances in Neural Information Processing Systems,
     37:107469–107493, 2024.
[70] Shenghuan Miao and Ling Chen. Wonderwall: A virtual-to-real foundation model for imu-based har. Proceedings
     of the ACM on Interactive, Mobile, Wearable and Ubiquitous Technologies, 10(1):1–31, 2026.
[71] Zongzhe Xu, Aakarsh Anand, Sarah Jiang, Chuntung Zhuang, Zitao Shuai, Sriram Sankararaman, and Yuzhe
     Yang. Inertia-1: An open exploration of wearable motion foundation models. arXiv preprint arXiv:2607.06617,
     2026.
[72] Sahil Verma, Varich Boonsanong, Minh Hoang, Keegan Hines, John Dickerson, and Chirag Shah. Counterfactual
     explanations and algorithmic recourses for machine learning: A review. ACM Computing Surveys, 56(12):1–42,
     2024.
[73] Virginia Braun and Victoria Clarke. Using thematic analysis in psychology. Qualitative research in psychology,
     3(2):77–101, 2006.
[74] Yang Liu, Yao Zhang, Yixin Wang, Feng Hou, Jin Yuan, Jiang Tian, Yang Zhang, Zhongchao Shi, Jianping Fan,
     and Zhiqiang He. A survey of visual transformers. IEEE transactions on neural networks and learning systems,
     35(6):7478–7498, 2023.
[75] Ming Jin, Shiyu Wang, Lintao Ma, Zhixuan Chu, James Zhang, Xiaoming Shi, Pin-Yu Chen, Yuxuan Liang,
     Yuan-Fang Li, Shirui Pan, et al. Time-llm: Time series forecasting by reprogramming large language models. In
     International conference on learning representations, volume 2024, pages 23857–23880, 2024.
[76] Daya Guo, Dejian Yang, Haowei Zhang, Junxiao Song, Peiyi Wang, Qihao Zhu, Runxin Xu, Ruoyu Zhang,
     Shirong Ma, Xiao Bi, et al. Deepseek-r1: Incentivizing reasoning capability in llms via reinforcement learning.
     arXiv preprint arXiv:2501.12948, 2025.




                                                        26

Running Title for Header


Supplementary Material

S1. Nested scoring and calibration

The held-out scores of different folds come from different heads, so they are mapped to percentiles of a reference built
from that fold’s training participants before they are pooled. The reference must itself be out of fold, or it is drawn from
punches the head has already fitted. The procedure below is what produces every AUC reported in the paper.
for p in participants: # outer: leave one participant out
    train = [i for i in punches if part[i] != p]
    test = [i for i in punches if part[i] == p]

   for seed in (42, 7, 1337, 2026, 4711):
       head = train_head(features[train], labels[train], seed)
       held = softmax(head(features[test]))[:, EXPERT]

       # out-of-fold reference over the TRAINING participants only:
       # every training punch is scored by a head that never saw its
       # participant, so the percentile is not taken against fitted scores
       ref = empty(len(train))
       for inner_tr, inner_va in GroupKFold(5).split(train, groups=part[train]):
           inner = train_head(features[train[inner_tr]],
                            labels[train[inner_tr]], seed)
           ref[inner_va] = softmax(inner(features[train[inner_va]]))[:, EXPERT]

       c[seed] = searchsorted(sort(ref), held) / len(ref) # percentile

   calibrated[p] = mean over seeds of c[seed] # the ensemble

# Equation (1), with the tie convention the implementation uses.
# Experts are the positive class in every fold, whichever class is held out.
def auc(expert_scores, novice_scores):
    return mean([1.0 if e > n else 0.5 if e == n else 0.0
                for e in expert_scores for n in novice_scores])

for p in participants:
    pool = pooled_opposite_class_excluding(p) # opposite class, other folds
    per_participant[p] = (auc(calibrated[p], pool) if label[p] == EXPERT
                        else auc(pool, calibrated[p]))
reported_auc = mean(per_participant.values())


In this dataset no held-out score ties with a pooled score, so the tie term changes no reported value. Experts are the
positive class in every fold. On an expert fold the held-out scores are the positive set and the pooled novices the
negative set; on a novice fold the orientation is reversed, so AUCp always measures experts ranked above novices as in
Equation (1).


S2. Musculoskeletal model and inverse kinematics

The model is the published Rajagopal full-body model, modified for boxing by unlocking the upper-body coordinates
and widening joint ranges. The table below lists every coordinate that differs from the published version, in degrees, so
the base model can be obtained from its original source rather than redistributed here.
Sensor-to-segment registration uses OpenSense IMU calibration against each participant’s T-pose, with the pelvis IMU
as the base and z as the base heading axis. Orientation weights and solver accuracy are left at their OpenSense defaults;
no per-sensor weighting was applied. Inverse kinematics is run once over each participant’s full stream.


S3. Held-out expert-novice pairs, by expert

Each of the 60 pairs holds out one expert and one novice together and scores both with the head that saw neither, so no
comparison crosses two fitted models. The mean over pairs is 0.798 and the median 0.968. Broken down by expert:
Three of the five experts separate from every novice almost perfectly, one weakly, and one not at all. Excluding E1 the
mean over the remaining 48 pairs is 0.889 with a median of 0.985. This is the same participant discussed in the main
text, measured on a protocol in which each comparison involves a single model.


                                                               27

Running Title for Header



     Table S1: Coordinates of the Rajagopal full-body model that differ from the published version, in degrees.
                      Coordinate               Published range Boxing range Unlocked
                          hip_adduction_r              [-50, 30]            [-60, 60]    –
                          hip_rotation_r               [-40, 40]            [-90, 90]    –
                          hip_adduction_l              [-50, 30]            [-60, 60]    –
                          hip_rotation_l               [-40, 40]            [-90, 90]    –
                          lumbar_extension             [-90, 90]            [-90, 90]   yes
                          lumbar_bending               [-90, 90]            [-90, 90]   yes
                          lumbar_rotation              [-90, 90]          [-120, 120]   yes
                          arm_flex_r                   [-90, 90]          [-180, 180]   yes
                          arm_add_r                   [-120, 90]          [-180, 180]   yes
                          arm_rot_r                    [-90, 90]          [-180, 180]   yes
                          elbow_flex_r                  [0, 150]            [0, 160]    yes
                          pro_sup_r                      [0, 90]           [-90, 180]   yes
                          arm_flex_l                   [-90, 90]          [-180, 180]   yes
                          arm_add_l                   [-120, 90]          [-180, 180]   yes
                          arm_rot_l                    [-90, 90]          [-180, 180]   yes
                          elbow_flex_l                  [0, 150]            [0, 160]    yes
                          pro_sup_l                      [0, 90]           [-90, 180]   yes


Table S2: Held-out expert–novice pair AUC, broken down by expert. Each pair is scored by the one head that saw
neither member.
                                       Expert Mean      Min     Max
                                             E1         0.434     0.031    0.719
                                             E2         0.957     0.804    0.993
                                             E3         0.994     0.961    1.000
                                             E4         0.993     0.970    1.000
                                             E5         0.611     0.396    0.921


S4. Grounded Narrative Generation
S4.1 Model and generation settings


Table S3: Language model and generation settings used by Grounded Narrative Generation, as read from the implemen-
tation.
                      Model                       claude-sonnet-4-5-20250929
                      Maximum output tokens 500
                      Temperature                 not set; the Anthropic API default is used
                      Top-p                       not set; API default
                      System prompt               none; a single user message is sent
                      Regeneration limit          3 attempts


S4.2 Layer definitions supplied to the model

Foundation is the hips and feet; Engine is the pelvis and trunk; Delivery is the shoulders and elbows.

S4.3 Prompt template
You are a boxing coach writing feedback on one punch for the athlete who threw it.
The regions are defined as follows. {layer_defs}

Facts about this punch:
{payload}




                                                             28

Running Title for Header


Answer in two parts.
FACTS: on one line, copy the primary gap and the three most attributed joints from the facts above.
PARAGRAPH: one short paragraph the athlete can act on, in the second person, using only the facts.
Say which region to work on first (the primary gap) and which joints the assessment rested on.
Do not add any biomechanical claim, cue, or drill that is not in the facts.



S4.4 Payload construction

def payload(punch_type, p_expert, caa_ranked, dp_by_layer):
    """The fixed text the language model writes from."""
    order = sorted(dp_by_layer.items(), key=lambda t: -t[1])
    lines = [f"Punch type: {punch_type.replace(’_’, ’ ’)}.",
            f"The classifier’s expert probability for this punch: {p_expert:.2f}.",
            "Attribution (CAA), how much each joint or zone drives the classifier for this athlete, largest first: "
            + ", ".join(f"{u} {v:.3f}" for u, v in caa_ranked),
            "Counterfactual (DCS), rise in expert probability when a region is replaced with a matched expert’s: "
            + ", ".join(f"{L} {v:+.2f}" for L, v in order),
            f"Primary gap: {order[0][0]}."]
    return "\n".join(lines)


An example payload:
Punch type: cross.
The classifier’s expert probability for this punch: 0.04.
Attribution (CAA), how much each joint or zone drives the classifier for this athlete, largest first: Pelvis 0.009, Lumbar
     0.008, R. shoulder 0.006, R. elbow 0.004, L. hip 0.003, L. heel 0.001
Counterfactual (DCS), rise in expert probability when a region is replaced with a matched expert’s: Engine +0.41, Foundation
     +0.22, Delivery +0.18
Primary gap: Engine.



S4.5 The consistency check

def _check(reply, primary, top3, layer_names):
    """The reply restates the primary gap and top joints correctly and names
    no other region as the first thing to fix."""
    import re
    # The model sometimes emphasises its own headings (‘**PARAGRAPH:**‘), which
    # otherwise leaves a stray ‘**‘ at the front of the paragraph.
    m = re.search(r"FACTS:\**(.*?)\**PARAGRAPH:\**(.*)", reply, re.S)
    if not m:
        return False, ""
    facts, para = m.group(1), m.group(2).strip()
    para = re.sub(r"\*\*(.+?)\*\*", r"\1", para).strip()
    if primary.lower() not in facts.lower() or not all(u.lower() in facts.lower() for u in top3):
        return False, para
    others = [L for L in layer_names if L != primary and L.lower() in para.lower()]
    first = re.search(r"(work on|start with|focus on|first)[^.]*", para, re.I)
    if first and any(L.lower() in first.group(0).lower() for L in others):
        return False, para
    return True, para



S4.6 Scope of the consistency check

The check tests the restatement line and one property of the paragraph. It enforces that:

       • the FACTS line restates the primary gap
       • the FACTS line names the three most attributed joints
       • no other layer appears in a ’work on/start with/focus on/first’ clause

It does not enforce that:

       • no claim, cue or drill outside the payload appears
       • quoted numbers match the payload
       • layer definitions are anatomically correct
       • corrective language is not presented as validated


                                                              29

Running Title for Header


What the tier is asked to establish is that the narrative restates the output of the other two tiers and adds nothing of its
own. That is what the check screens and what the prompt constrains. This paper does not set out to show that generation
produces better text than a fixed template. How often generated narratives fall outside the payload is not measured here,
since it would need a corpus scored by independent raters.




                                                            30

