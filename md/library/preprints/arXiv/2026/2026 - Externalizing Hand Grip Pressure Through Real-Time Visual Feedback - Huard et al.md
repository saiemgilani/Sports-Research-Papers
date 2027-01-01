<!-- source: library/preprints/arXiv/2026/2026 - Externalizing Hand Grip Pressure Through Real-Time Visual Feedback - Huard et al.pdf -->
<!-- item: https://arxiv.org/abs/2610.36769 -->
<!-- authors: Andrew L. Huard; Avinash Ajit Nargund; Misha Sra -->
<!-- machine conversion from the stored PDF via pdftotext, 2027-01-01; equations, tables and figures are NOT preserved - consult the PDF for those -->

# Externalizing Hand Grip Pressure Through Real-Time Visual Feedback

                                         IEEE TRANSACTIONS ON VISUALIZATION AND COMPUTER GRAPHICS, VOL. 32, NO. 10, OCTOBER 2026                                                     1




                                                      Externalizing Hand Grip Pressure Through
                                                             Real-Time Visual Feedback
                                                        Andrew L. Huard (Member, IEEE), Avinash Ajit Nargund (Member, IEEE), and Misha Sra




                                            Abstract—Grip pressure, including contact force and its dis-             provide only partial support for this process. Instructional
                                         tribution across the hand, is central to skilled grasping but is not        videos, books, and physical demonstrations are largely termi-
                                         directly visible. This makes it difficult to teach, learn, and self-        nal, conveying general principles or finished postures rather
                                         correct in grip-dependent motor tasks, where verbal instruction
                                         and tactile demonstration provide only partial guidance and no              than feedback during the learner’s own attempt [1], [2]. In-
arXiv:2610.36769v1 [cs.HC] 27 Oct 2026




                                         real-time, spatially resolved feedback tied to the learner’s own            person verbal cues, such as “grip lightly,” can be delivered in
                                         grip. Using an instrumented glove, we compare pressure feedback             the moment, but they remain sparse and high-level, with little
                                         visualizations for such guidance, evaluating how visualization              indication of where force should change or by how much. As a
                                         type and, secondarily, sensor-region mapping shape pressure-                result, existing instructional channels do not provide the real-
                                         matching performance in novices. In a study using baseball
                                         and table tennis as representative grip tasks (N=28), we find               time, spatially resolved feedback needed to communicate the
                                         that a continuous gradient visualization produces significantly             nuances of grip pressure.
                                         more accurate pressure matches and lower gaze entropy than a                   Concurrent visual representations offer a potential solution
                                         discrete bar display, despite participants perceiving the bar as
                                                                                                                     by transforming otherwise invisible aspects of physical perfor-
                                         more precise for pressure magnitude. Perceived precision and
                                         objective performance therefore diverged: the encoding partici-             mance into clear, actionable feedback [3]–[6]. When updated
                                         pants judged more precise was not the one they matched more                 in real time, such cues can serve as instructional scaffolds,
                                         accurately with. Grip-tailored sensor-region mappings further               helping learners perceive deviations in their performance and
                                         reduced perceived temporal demand and effort, although this                 correct them during the task [2], [7]. Over time, this feedback
                                         subjective workload advantage did not extend to objective match-
                                                                                                                     may support the development of internal models that allow
                                         ing accuracy. Overall, continuous pressure feedback supported
                                         more accurate grip matching and more concentrated viewing, and              learners to interpret grip pressure and execute the skill without
                                         we present design considerations for real-time pressure feedback            guidance [1], [8], [9]. However, because the feedback must
                                         in motor skill guidance.                                                    be interpreted while the learner is actively gripping and ma-
                                            Index Terms—Computer aided instruction, data gloves, data                nipulating an object, its effectiveness depends on whether the
                                         visualization, gaze tracking, grasping, force measurement, sports,          visual representation can make pressure information actionable
                                         visual perception.                                                          without exceeding the learner’s limited attentional capacity [1].
                                                                                                                        In this work, we present an exploratory investigation of
                                                                  I. I NTRODUCTION                                   how pressure data visualizations influence the perception and
                                                                                                                     interpretation of tacit grip guidance. We developed a pressure-
                                         H      OW we grasp and manipulate objects is governed by
                                                subtle, continuously adjusted grip pressure. This pres-
                                         sure reflects tacit, embodied knowledge acquired through
                                                                                                                     sensing glove based on the design by Sariya et al. [6], instru-
                                                                                                                     mented with 20 force-sensitive resistors (FSRs). Rather than
                                         repeated experience, making it difficult to quantify, observe,              visualizing each sensor independently, we aggregate pressure
                                         and communicate. Unlike gross hand motion or posture, grip                  data into biomechanically coherent regions. This approach
                                         pressure involves high-dimensional information about where                  builds on recent work in adaptive grasp interfaces [10] and
                                         the hand contacts an object and how force is distributed                    reflects the fact that the hand’s many degrees of freedom are
                                         across the hand over time. These contact points and force                   not controlled independently: joints within a finger are coupled
                                         distributions can shift continuously during a task, yet they                through shared musculature [11], [12], and pressing with one
                                         are rarely available to either the learner or instructor as                 digit can involuntarily recruit force from the others [12], [13].
                                         explicit feedback. Grip pressure is therefore usually inferred              Digits that serve a common functional role can therefore be-
                                         indirectly from cues such as hand posture, forearm tension,                 have as a single virtual finger [14], motivating the aggregation
                                         facial expression, and object deformation or movement.                      of dense per-sensor data into a smaller number of functionally
                                            Acquiring grip-dependent motor skills therefore benefits                 meaningful sensor-regions.
                                         from real-time, concurrent feedback, where relevant correc-                    Using the GRASP taxonomy, we selected two target grips
                                         tions can be sensed and applied while the grip is being                     whose virtual finger structures recur across skilled domains
                                         performed [1]. The channels commonly used to teach grip                     (Table I): a spherical grasp, contextualized in baseball pitching
                                                                                                                     but shared with other throwing and ball-handling skills, and
                                           The authors are with the Department of Electrical and Computer Engi-      an index-finger-extension grip, contextualized in table tennis
                                         neering, University of California, Santa Barbara, Santa Barbara, CA 93106
                                         USA                                                                         but also relevant to golf and index-guided tool control in
                                           Manuscript received August 10, 2026; revised October 16, 2026.            carpentry [15], [16]. These sport contexts gave participants
                                                                                                  0000–0000/00$00.00 © 2026 IEEE
IEEE TRANSACTIONS ON VISUALIZATION AND COMPUTER GRAPHICS, VOL. 32, NO. 10, OCTOBER 2026                                                 2




Fig. 1: Visual encodings implemented in the pressure glove real-time visual feedback interface. (a) Continuous linear-vector
gradient visualization providing feedback spatially aligned with the hand’s sensor-region mapping. (b) Discrete pressure-sensitive
bars displaying averaged regional grasp forces featuring numerical values (1–5) and color-coded ranges.


TABLE I: The two studied GRASP-taxonomy grips [15] and                       • RQ2: How does the sensor-region mapping (tailored vs.
other skills sharing their virtual-finger structure.                           generic) affect (a) grip pressure matching performance,
                                                                               (b) user workload, and (c) visual attention?
 Grip               Task           Other skills
                                                                             • RQ3: How do users perceive each encoding, and how
 Precision Sphere   Baseball       Water polo throw, clay shaping,             does each support familiarization with the feedback?
 (Grasp 13)                        changing a lightbulb, holding a
                                   tennis ball before a serve                The key contributions of this work are as follows:
 Index Finger       Table tennis   Golf, wood chisel control in              • We present a pressure feedback system that aggregates
 Extension                         carpentry, scalpel/electrocautery pen       dense hand-pressure data into task-relevant regions and
 (Grasp 17)                        guidance, chef’s knife with index
                                   along the spine                             visualizes it through two encodings: a continuous Gradi-
                                                                               ent visualization and a discrete Bar visualization, eval-
                                                                               uated against reference grip-pressure profiles recorded
                                                                               from experts performing each canonical grip on the
a familiar object to hold and a reason to hold it in a particular
                                                                               physical object.
way. Target pressure profiles were recorded by having experts
                                                                             • Through a mixed-design user study (N=28), we show that
in baseball and table tennis execute each canonical grip on the
                                                                               the continuous Gradient encoding enables significantly
corresponding physical object while wearing the same glove,
                                                                               more accurate pressure matching and lower gaze entropy
so that novices matched a demonstrated pressure distribution
                                                                               than the discrete Bar encoding, despite participants not
rather than a numerically authored target. From these grips, we
                                                                               strongly preferring it.
generated grip-tailored sensor-region mappings and compared
                                                                             • We found that grip-tailored sensor-region mappings re-
them with a non-tailored generic map. We also designed two
                                                                               duce perceived effort and temporal demand, but we found
representations of the aggregated pressure data, a continuous
                                                                               no significant difference in objective matching accuracy
Gradient visualization and a discrete Bar visualization, to ex-
                                                                               relative to a generic mapping.
amine how visual encoding affects performance and attention.
                                                                             • Based on these findings, we present design implications
We evaluated the effects of both sensor-region mapping and
                                                                               for future grip guidance systems that externalize tacit
visual encoding on task load, attention, and pressure-matching
                                                                               pressure information through real-time visual feedback.
performance. Results are averaged across the two grip types
so that these comparisons are not specific to either grip.
   We evaluated these factors in a mixed-design user study                                     II. R ELATED W ORK
with novice participants (N=28). Using performance metrics,
surveys, gaze behavior, and qualitative feedback, we examine               A. Interactive Feedback for Motor Skill Guidance
how visual encoding and sensor-region mapping shape a user’s                  The sensing modality underlying a motor feedback system
ability to interpret visual pressure feedback and reproduce                determines what aspects of performance can be observed,
target grip-pressure distributions. Our results show that the              evaluated, and communicated for skill guidance. Much prior
continuous Gradient encoding produces significantly more                   work has focused on kinematic tracking, in which a novice’s
accurate pressure matching and lower gaze entropy than the                 pose or movement is compared against an expert reference
discrete Bar encoding, although participants perceived the Bar             and deviations are communicated through visual or haptic
as more precise.                                                           feedback [17]–[20]. This approach is effective for tasks where
   • RQ1: How does pressure visualization encoding (con-                   motion alignment is the primary guidance objective, but kine-
      tinuous vs. discrete) affect (a) grip pressure matching              matic data provides limited access to the internal or contact-
      performance, (b) user workload, and (c) visual attention?            level mechanics that produce the observed motion.
IEEE TRANSACTIONS ON VISUALIZATION AND COMPUTER GRAPHICS, VOL. 32, NO. 10, OCTOBER 2026                                             3




Fig. 2: Pressure data is collected and visualized by (a) sampling 20 glove-mounted FSRs, (b) performing analog-to-digital
conversion via an Arduino Uno R3, (c) normalizing raw pressure signals to the MVC, and (d) visualizing the reference and
current pressure profiles.


   To address this limitation, recent feedback systems have          real-time visual access to localized grip pressure so that users
incorporated neuromuscular sensing, such as surface elec-            can regulate their own contact force while performing the task.
tromyography (sEMG) and electrical impedance tomography
(EIT), to visualize hidden muscle engagement [3]–[5]. These          C. Visualizing Force for Closed-Loop Control
approaches extend feedback beyond external pose or move-                Visual representations of embodied data, such as heatmaps,
ment to the physiological activity driving action. However,          contours, spatial overlays, and abstract displays, can translate
neither kinematic nor neuromuscular sensing directly captures        otherwise hidden physiological or contact-level signals into
how force is distributed across the contact surface between the      actionable feedback [4]–[6], [17], [18]. For grip pressure
hand and object. In grip-dependent domains such as sports,           guidance, however, the feedback must be interpreted while
musical performance, and tool use, expert execution depends          the user is actively grasping and manipulating an object. This
not only on movement trajectory or muscle activation, but            creates a design challenge such that detailed feedback may
also on where and how much pressure is applied over time.            provide more information, but can also exceed the learner’s
Despite its relevance to skilled performance, localized contact      attentional capacity during concurrent motor control [1], [6].
force distribution remains underexplored in interactive motor        Effective representations must therefore balance precision,
guidance systems. In this work, we investigate real-time visual      interpretability, responsiveness, and cognitive load [32]–[34].
feedback for grip pressure as a means of externalizing this          They must also preserve enough spatial structure for users to
otherwise difficult-to-observe dimension of skilled action.          understand where pressure should change, without overwhelm-
                                                                     ing them with dense sensor-level data.
                                                                        The choice of visual encoding shapes the perceptual task
B. Feedback Modalities in Motor Guidance                             users must perform. Position- and length-based encodings,
   Motor guidance systems also differ in how they deliver            such as bars, support accurate readout of individual mag-
feedback and in how much responsibility they assume for              nitudes [35], whereas continuous spatial fields can be read
the user’s action. Prior work has explored feedback through          more holistically, allowing users to extract summary infor-
sound [21], visual displays [5], [6], and haptic cues [22].          mation from distributed features rapidly and with limited
Haptic guidance systems can intervene directly in physical ex-       attention [36]–[38]. The spatial organization of the feedback
ecution through physical guidance, force feedback, impedance         also matters. Feedback placed on or near the hand region it
control, exoskeletons, or electrical muscle stimulation [22]–        describes can support more direct action, whereas feedback
[27]. By partially imposing or constraining the movement,            shown apart from the hand must first be mentally mapped back
these systems can reduce early errors and physically guide           to the relevant contact area [39]. These considerations suggest
users toward a target action [22], [23], [28].                       a tradeoff between discrete displays optimized for reading
   However, physically enforced guidance can also reduce             specific pressure values and continuous displays optimized for
the need for users to actively interpret errors and generate         spatial matching and rapid interpretation. They also motivate
corrective motor commands themselves. Prior work on mo-              reducing dense sensor data into meaningful regions rather
tor learning has noted that excessive or overly continuous           than presenting each pressure sensor independently. Our study
guidance can produce dependency on the external scaffold             examines these design choices by comparing continuous and
and limit learning transfer [1], [2], [29]. Techniques such as       discrete visual encodings, as well as grip-tailored and generic
bandwidth feedback address this issue by triggering assistance       sensor-region mappings, for real-time grip pressure matching.
only when error exceeds a predefined threshold [30]. In
contrast, concurrent visual feedback supports a different form                            III. S YSTEM D ESIGN
of guidance that informs rather than enforces. Users must              To capture and externalize tacit grip forces, we developed
perceive the feedback, interpret their state relative to a target,   a real-time visual feedback system consisting of a sensor-
and intentionally adjust their own movement in a closed-loop         equipped wearable glove and a custom visualization appli-
process [1], [31]. Our approach follows this active-correction       cation. This section describes the hardware used to capture
model. Rather than physically guiding the hand, we provide           contact force, the design rationale for aggregating sensor data
IEEE TRANSACTIONS ON VISUALIZATION AND COMPUTER GRAPHICS, VOL. 32, NO. 10, OCTOBER 2026                                                 4



into grip-relevant regions, and the visual encodings used to            most usable, but the pilot did not specify which sensors should
provide real-time feedback.                                             be mapped together into a region. This outcome is consistent
                                                                        with prior work showing that reducing the complexity of
A. Pilot Study                                                          concurrent visual feedback can support early performance by
                                                                        lowering attentional demand [6], [7]. We therefore designed
   We conducted a pilot study to determine how pressure                 sensor-region mappings that aggregate dense pressure data
data from the glove should be aggregated for real-time grip             into a small number of task-relevant regions across the hand
guidance. We compared three levels of aggregation: no aggre-            (Figure 4).
gation, where each sensor was shown independently; regional                To define these sensor-region mappings, we used the
aggregation, where sensors were grouped by finger or hand               GRASP taxonomy [15], which characterizes grasps partly in
region; and full aggregation, where the whole hand was repre-           terms of virtual fingers: functional units in which multiple
sented as a single pressure value. The no aggregation condition         digits act together during grasping. This provided a biome-
was consistently judged unworkable: participants could attend           chanical basis for mapping sensors into regions according to
to only a few hand regions at once, had insufficient time to            the functional structure of each target grip rather than treating
respond before the target updated, and reported higher effort           each sensor independently. To isolate the effect of sensor-
without improved matching. The full aggregation condition               region mapping from the amount of information shown, all
was easiest to control, but too coarse to represent the target          study conditions used four regions; the tailored and generic
grips. In contrast, regional aggregation provided the best              mappings differed in how sensors were assigned to those
balance between usability and grip specificity.                         regions, not in the number of regions presented.
   The pilot also revealed a consistent observation that shaped
                                                                           The table tennis tasks (forehand, backhand, and slice) use
our final design: participants experienced strong biomechanical
                                                                        the handshake grip, classified in GRASP as Index Finger
coupling between hand regions. They noted that pressure
                                                                        Extension (Grasp 17), in which the index finger operates
applied to one part of a finger altered readings elsewhere
                                                                        independently of the other digits. This grip structure maps
on the same finger, and that adjusting one region could
                                                                        onto four task-relevant sensor-mapping regions: the palm, the
unintentionally perturb others, such as the finger and palm
                                                                        middle-ring-pinky region, the index finger, and the thumb.
regions involved in stabilizing the same object. These findings
                                                                        The baseball tasks (fastball, change-up, and tag-out) use a
motivated our final sensor-region mapping strategy, in which
                                                                        spherical grip, classified as Precision Sphere (Grasp 13), which
sensors were allocated into four task-relevant sensor-regions
                                                                        decomposes into the palm, the thumb, and the remaining four
based on the functional virtual finger structure of each target
                                                                        fingers. Because pitch control relies strongly on the index
grasp [14], [15] and prior evidence of inter-finger coupling
                                                                        and middle fingers, we further divided the four-finger sensor-
during force production [13]. This design aimed to preserve
                                                                        region into index-middle and ring-pinky regions. These VF-
task-relevant pressure structure while reducing attentional and
                                                                        informed, task-specific assignments define the grip-tailored
control demands.
                                                                        sensor-region mapping (Mapping A; see Figure 4).
                                                                           The generic sensor-region mapping (Mapping B) preserves
B. Pressure Glove Design                                                the same four-region structure but shifts the boundary between
   To provide visual feedback of contact force distribution, we         finger groups so that the mapping no longer follows the task-
implemented a pressure-sensing glove based on the design                specific functional organization of the grip. For table tennis,
by Sariya et al. [6]. The glove integrates 20 force-sensitive           the index finger is grouped with the middle finger rather than
resistors as shown in Figure 5 (FSRs; DF9-161 ) into a cotton           treated independently. For baseball, the ring finger is grouped
inspection glove2 to capture pressure across the hand. Raw              with the index-middle region rather than the pinky. Thus,
analog signals are routed through CD74HC4067 multiplexers3              Mapping B is not a single mapping reused across sports;
to an Arduino Uno R3, which digitizes the 20-sensor array               rather, it is a non-tailored comparison mapping defined relative
and transmits the data over serial to a custom Unity desktop            to each sport’s tailored mapping. This design allows us to
application (v6000.2.6f2) at 22 Hz. The Unity application               compare whether aligning sensor regions with task-specific
renders real-time feedback on a hand mesh at 30 FPS, holding            grip structure improves workload, attention, and pressure-
the most recent sensor telemetry between updates, as detailed           matching performance while holding the number of displayed
in Section III-D.                                                       sensor-regions constant.


C. Sensor-Region Mapping                                                D. Visualizations
   The pilot study established that displaying all 20 sensors             To investigate how visual encoding affects real-time grip
independently (Figure 5) was unworkable, while full-hand                matching, we implemented two representations of the same
aggregation was too coarse to represent task-relevant grip              aggregated sensor-region data: Gradient, which renders zonal
structure. An intermediate regional granularity was therefore           pressure as a spatially aligned continuous color field, and Bar,
  1 DF9 Series Datasheet: cdn.velleman.eu/downloads/25/infosheets/fsr
                                                                        which represents average zonal pressure as discrete bars on a
datasheet.pdf
                                                                        1 − 5 numerical scale.
  2 Cotton inspection glove, Amazon ASIN: B08NB72PRT                      1) Gradient Visualization: The Gradient visualization
  3 CD74HCx4067 Datasheet: ti.com/lit/ds/symlink/cd74hc4067.pdf         projects pressure values onto the corresponding regions of a
IEEE TRANSACTIONS ON VISUALIZATION AND COMPUTER GRAPHICS, VOL. 32, NO. 10, OCTOBER 2026                                                5




Fig. 3: To visualize the gradient, we (a) aggregate the extrema of the calibrated pressure values and their UV coordinates, (b)
define the color range via a linear mapping function, (c) calculate the UV vector direction, and (d) apply the resulting linear
interpolation across each mesh sensor-region.


3D mesh via a real-time spatial interpolation pipeline (Figure            2) Bar Visualization: The Bar visualization displays one
3). The mesh is the rigged hand model from the Meta                    bar next to each of the hand’s K = 4 sensor-regions (Zk ).
Interaction SDK4 (the stock OculusHand asset), rendered at             To calculate the fill level of each bar, we first compute
a fixed scale for all participants; it was not resized to individual   the normalized bounded pressure, Pnorm,i , for each sensor
hand dimensions.                                                       i ∈ Zk . This value is calculated using the sensor’s raw pressure
   For each region, sensor locations on the mesh define control        reading, Praw,i , and its calibrated maximum limit, Pmax,i :
points in UV space. At each update, the system identifies the                                                            
                                                                                                            Praw,i
sensors with the minimum and maximum normalized pressure                                Pnorm,i = clamp            , 0, 1            (6)
values in that sensor-region and uses their UV coordinates                                                  Pmax,i
umin and umax , to define the gradient direction vector:                 The average normalized pressure, P̄k , for a given sensor-
                                                                       region k is then calculated as the arithmetic mean of the
                         vdir = umax − umin                     (1)    bounded sensor readings in that region, where Nk is the
                                                                       number of active sensors in the region:
   If |vdir |2 < 0.00001, no stable spatial direction can be                                        1 X
estimated. In this case, the sensor-region is rendered with a                               P̄k =       Pnorm,i                     (7)
                                                                                                    Nk
uniform color corresponding to the region’s pressure value.                                           i∈Zk

Otherwise, the normalized direction vector is:                            The bar’s visual fill percentage is driven directly by P̄k .
                                                                       Its numerical annotation is scaled from 1 to 5 to provide a
                                       vdir                            discrete readout of the same aggregated pressure value.
                               d̂ =                             (2)
                                      ∥vdir ∥

   Let u be the UV coordinate of the current pixel being               E. Data Logging
evaluated. The vector v from the minimum pressure node to                Grip pressure data were continuously logged in the Unity
the current pixel is:                                                  application for each trial, including initial calibration values
                                                                       and raw analog-to-digital converter (ADC) readings from all
                                                                       20 sensors. In parallel, participant gaze was recorded on a
                             v = u − umin                       (3)
                                                                       desktop computer using Beam Eye Tracker software with a
                                                                       Google Pixel 8a webcam positioned at a 35-degree angle.
   The scalar projection of the pixel onto the normalized
gradient axis determines its raw distance along the line, which
is converted into a normalized interpolation factor t ∈ [0, 1]:
                                                       !
                                      v · d̂
                      t = clamp               , 0, 1            (4)
                                      ∥vdir ∥

  Finally, let Clow and Chigh be the boundary colors corre-
sponding to the minimum and maximum pressure values. The
color Cpx for the pixel is calculated by linear interpolation:
                                                                       Fig. 4: Mapping of hand segmentation into four aggregate
                                                                       sensor-regions. For baseball, (a) represents Sensor-Region
                   Cpx = Clow + t(Chigh − Clow )                (5)    Mapping A while (b) represents Sensor-Region Mapping B.
  4 https://developers.meta.com/horizon/documentation/unity/
                                                                       For table tennis, (c) represents Sensor-Region Mapping A
unity-isdk-interaction-sdk-overview/                                   while (d) represents Sensor-Region Mapping B.
IEEE TRANSACTIONS ON VISUALIZATION AND COMPUTER GRAPHICS, VOL. 32, NO. 10, OCTOBER 2026                                            6



We time-synchronized the gaze and pressure streams for each
trial and post-processed the combined dataset offline using the
methods described in Section IV-C.

F. Target Pressure Profiles
   Each sport was associated with three target grips: fastball,
change-up, and tag-out for baseball, and forehand, backhand,
and slice for table tennis.
   The reference profile for each grip was recorded by an
expert who executed the grip on the same physical object
used in the study while wearing the instrumented glove. Two
experts contributed profiles, one recording the three baseball
grips and the other the three table tennis grips. Each held
each grip for three repetitions. Every recording was normalized
to the expert’s MVC for the corresponding object using the
same calibration procedure later applied to study participants
                                                                   Fig. 5: Location of 20 FSR sensors distributed across the hand.
(Section IV-A), then averaged across repetitions to yield one
                                                                   Each FSR component is denoted by a black circle and its
reference profile per grip. Because profiles were stored as a
                                                                   corresponding sensor ID number (0-19).
per-sensor proportion of MVC rather than as raw ADC values,
the same profile could be rescaled to each participant’s own
grip strength; the rescaled profile supplies Pideal,i in Eq. 8.    to normalize target pressure profiles to each participant’s grip
   Throughout each trial, the target profile was rendered on a     strength. In the practice period, participants tried all six grip
second hand mesh displayed alongside the participant’s live        profiles across both objects and both visualization conditions,
hand, using the same visual encoding as the active condition,      familiarizing themselves with the color encodings and the grip-
so that participants could compare the two directly. The target    match-and-release protocol to register a match.
remained static for the duration of a trial.
                                                                      Each trial presented one target grip for 20 seconds, during
                                                                   which participants adjusted their grip on the physical object
                   IV. U SER E VALUATION                           to match the target pressure profile displayed on a virtual
   We conducted a user study to examine how visualization          hand, completing as many successful matches as possible
type and sensor-region mapping affect novice user ability to       within that window. Trials were organized into blocks, each
match target grip-pressure profiles using the pressure glove       pairing one sport (baseball, table tennis) to one visualization
system described in Section III. Sessions were conducted in a      (Gradient, Bar). Each block comprised nine trials, consisting
quiet laboratory. The study ran on a desktop computer with a       of the three target grips for that sport presented three times
27-inch monitor (1920 × 1080 resolution) and an NVIDIA             each in randomized order. Each participant completed all four
RTX 3070 GPU. The Unity visualization ran at 30 FPS,               blocks, for a total of 36 trials.
with pressure telemetry updated at 22 Hz as described in              The grip-matching phase used a 2×2 mixed-factorial design,
Section III-B. Participants were seated 0.67 meters from the       with Visualization as the within-subjects factor and sensor-
screen and rested their gloved arm on a table to stabilize the     region mapping as the between-subjects factor. Sport was not
hand throughout the session. The study was approved by the         treated as an experimental factor, and the two blocks sharing
University of California Santa Barbara Institutional Review        a visualization condition were averaged to yield a single value
Board (Protocol #27-26-0012), and all participants provided        per visualization per participant (Section IV-C). The order of
informed consent before participation. Below, we describe          the four blocks was counterbalanced across participants using
the study design, tasks, procedure (Figure 6), measures, and       a Balanced Latin square design. After each block, participants
participants.                                                      completed the NASA Task Load Index (TLX) [40] to assess
                                                                   subjective workload. At the end of the study, participants
                                                                   indicated their preferred visualization and took part in a semi-
A. Study Procedure and Task
                                                                   structured interview (prompts listed in Table II) with the
   Participants began the study (Figure 6) by providing in-        researcher.
formed consent and completing a demographic questionnaire
along with a pre-study survey assessing their prior experience
and familiarity with wearable haptics and visual feedback in       B. Participants
sports training through 5-point Likert scale items.                   Following initial pilot tests, a power analysis was conducted
   Before the grip-matching trials, participants completed a       to determine the required sample size. Assuming medium
grip-pressure calibration and a practice period. During cal-       effect size (f = 0.25), significance level of α = 0.05, a
ibration, participants performed three maximum voluntary           statistical power of 1 − β = 0.8 and correlation of 0.6 among
contraction (MVC) attempts per object, once for the baseball       repeated measures with 2 groups and 2 measurements, the
and once for the table tennis paddle, which were averaged          analysis indicated a target sample of 28 participants.
IEEE TRANSACTIONS ON VISUALIZATION AND COMPUTER GRAPHICS, VOL. 32, NO. 10, OCTOBER 2026                                                   7




Fig. 6: Study procedure. Participants provided informed consent, confirmed glove fit and sensor functionality, and completed
a pre-study demographic and experience questionnaire. In the calibration phase, three MVC attempts per object (baseball and
table tennis paddle) were averaged to normalize target pressure profiles to each participant’s grip strength. During the practice
period, participants familiarized themselves with all six grip profiles, both visualization conditions, and the grip-match-release
protocol. The grip-matching phase comprised four counterbalanced blocks (balanced Latin square), each pairing one sport
with one visualization. In each 20-second trial, participants matched a target pressure profile displayed on a virtual hand,
maximizing successful matches. After each block, participants completed the NASA-TLX. The study concluded with a post-
study preference questionnaire and a semi-structured interview.


       TABLE II: Semi-structured interview prompts.                       computed as the average absolute difference across N active
 #     Prompt
                                                                          sensors (Eq. 8) (varied by sport), with pressures normalized
                                                                          to [0,1] via system calibration:
 I1    Can you describe how you used the visualization to adjust your
       grip?                                                                                         N
 I2    What were you paying attention to the most?                                            1 X
                                                                                     MAE(t) =       |Puser,i (t) − Pideal,i (t)|       (8)
 I3    Can you walk us through your decision making process for how                           N i=1
       you decided that you matched the template?
 I4    When the visualization changed, how clear was it what you should      From the MAE time series data, we derived four perfor-
       do with your hand?
 I5    Were adjustments obvious or did you have to reason them out?       mance metrics based on the concept of a “match”. A match
 I6    How did your experience differ between the two visualizations?     was defined as a local minimum in the MAE signal, corre-
 I7    Did one support quicker or more confident adjustments?             sponding to the completion of a grip repetition as indicated
 I8    Was there a moment when the visualization didn’t help or was
       confusing?                                                         by a full grip release between consecutive repetitions. Based
 I9    What would have made it clearer in that moment?                    on this, we computed four metrics, (1) mean MAE across
                                                                          matches, (2) minimum MAE across matches, (3) time to first
                                                                          match, and (4) total number of matches.
   We subsequently recruited 28 participants aged between 18                    b) Gaze Metrics: To objectively evaluate visual attention
to 37 years (M = 23, SD = 4.6). All participants were                     and scanning behavior, we computed gaze entropy, horizontal
right-handed and reported no color vision deficiencies or any             gaze dispersion, and vertical gaze dispersion over each trial.
hand-related conditions that could affect grip performance.               Gaze entropy serves as a proxy for attention and cognitive
Prior experience with wearable haptics (e.g., fitness trackers)           load, as higher entropy has been empirically shown to corre-
was moderate-to-high for 10 participants, while 6 reported                late with greater attention dispersion and lower task perfor-
regular use of visually-augmented sports training applications.           mance [41]–[43]. We computed gaze entropy by discretizing
Participants received $20 compensation for the 50-minute                  the 1920 × 1080 screen into 1600 bins of size 48 × 27 pixels
session.                                                                  each, deriving a probability distribution of gaze positions over
                                                                          these bins, and applying the Shannon entropy formula to
C. Dependent Variables                                                    quantify the uniformity of gaze distribution.
                                                                             For gaze dispersion, we quantified the spread of gaze in the
   In order to evaluate the effect of region-based sensor
                                                                          horizontal and vertical directions separately. Raw gaze posi-
mapping and visualization on grip-matching performance and
                                                                          tions in screen coordinates were first converted to visual angles
workload, we collected data from the pressure glove trials, in-
                                                                          relative to the mean gaze position over the trial block, after
cluding normalized pressure readings from the 20 FSR sensors,
                                                                          which we computed the standard deviation of these angles
eye-gaze positions, post-block NASA Task Load Index [40]
                                                                          along each axis to obtain horizontal and vertical dispersion
responses, and visualization preferences.
   For both the grip-matching performance and gaze measures,              measures respectively.
per-trial values were averaged across the nine trials of each
block. These block-level means, along with the NASA-TLX                                            V. R ESULTS
scores collected after each block, were then averaged across                The study followed a mixed design, with sensor-region
the two blocks sharing a visualization, yielding one value per            mapping as a between-subjects factor and visualization type
participant per visualization.                                            as a within-subjects factor. Data were collected across two
     a) Grip-Matching Performance: Grip-matching accuracy                 representative tasks, baseball and table tennis, which served
was quantified per trial using Mean Absolute Error (MAE),                 to contextualize the grips of interest (see Table I) within
IEEE TRANSACTIONS ON VISUALIZATION AND COMPUTER GRAPHICS, VOL. 32, NO. 10, OCTOBER 2026                                            8



realistic sport-specific actions. Because each sensor-region              c) Average Match MAE: For mean MAE across all
mapping is derived from the grip it accompanies, grip and           matches in a block, the ordered beta regression residuals did
mapping are not independent factors, and we do not model            not satisfy model fit diagnostics despite the outcome being
grip separately. All metrics were therefore averaged across         bounded between 0 and 1, so we fitted a GLMM with a
the two blocks sharing a visualization prior to modeling            Gamma family and log link function, which provided adequate
to obtain estimates that are not specific to either grip. To        fit. The mean MAE showed a significant main effect of Vi-
account for this mixed-design, we used linear mixed models          sualization (χ2 = 3.98, p = .046) with participants achieving
(LMMs) and generalized linear mixed models (GLMMs) to               lower MAE in the Gradient condition (M = 0.256, SD =
evaluate statistical differences across experimental conditions.    0.047) compared to Bar condition (M = 0.263, SD = 0.044).
Subjective workload data (NASA-TLX) were modeled using              The main effect of Sensor-Region Mapping (χ2 = 0.42,
LMMs fitted with the lme4 [44] and lmerTest [45] pack-              p = .516) and the Sensor-Region Mapping × Visualization
ages in R. Performance metrics were modeled using GLMMs             interaction (χ2 = 0.05, p = .826) were not significant.
fitted with the glmmTMB package [46], with family and link          These results indicate that Visualization condition influenced
function chosen based on the expected scale and distribution        grip-matching accuracy consistently across both sensor-region
of each metric. The sensor-region mapping, visualization type,      mapping conditions, with the Gradient visualization yielding
and their interaction were entered as fixed effects, and par-       lower absolute error.
ticipant ID was included as a random intercept to account                 d) Mean Best Match MAE: As the MAE of the best
for inter-individual variability. Residual diagnostics for all      match was bounded between 0 and 1, we used ordered beta
models were assessed using the DHARMa package [47], which           regression with a logit link. Results showed a significant main
generates simulation-based residuals to check distributional fit,   effect of Visualization (χ2 = 8.44, p < 0.01), with errors
dispersion, and other misspecification. Model convergence was       being lower with the Gradient visualization (M = 0.228,
assessed separately via optimizer warnings, gradient values,        SD = 0.051) compared to the Bar visualization (M =
and Hessian conditioning. We applied Type-II Wald tests using       0.239, SD = 0.048). Neither the main effect of sensor-
the car package [48] to assess the significance of fixed effects    region mapping (χ2 = 0.53, p = 0.467) nor the Sensor-
and used emmeans [49] for post-hoc pairwise comparisons             Region Mapping × Visualization interaction (χ2 = 0.20,
when interaction effects were significant.                          p = 0.655) was significant, indicating that the advantage of
                                                                    the Gradient visualization was consistent across both sensor-
                                                                    region mappings.
A. Grip-Matching Performance
                                                                    B. Task Load & Preference
   The average grip-matching performance metrics for each
visualization condition are presented in Figure 7.                     NASA-TLX responses were analyzed using LMMs with
      a) Mean Number of Matches: As the mean number of              sensor-region mapping and Visualization as fixed effects. No
matches was expected to be strictly positive and follow a           significant effects were observed for the overall weighted
right-skewed distribution we applied a Gamma distribution           TLX score, mental demand, physical demand, frustration, or
with a log link function. Results showed that a significant         perceived performance. A significant main effect of sensor-
main effect of Visualization (χ2 = 5.29, p < 0.05) with             region mapping was found for temporal demand (χ2 = 5.99,
participants achieving more matches in the Gradient condition       p = .014), with Mapping B participants reporting higher
(M = 6.13, SD = 2.36) compared to the Bar condition                 temporal demand (M = 55.9, SD = 20.1) than Mapping A
(M = 5.73, SD = 1.98). There was also a significant Sensor-         participants (M = 37.9, SD = 20.2). For effort, a significant
Region Mapping × Visualization interaction (χ2 = 5.83, p <          Sensor-Region Mapping × Visualization interaction was ob-
0.05), while the main effect of sensor-region mapping was not       served (χ2 = 6.90, p = .009 ); in the Bar condition, Mapping
significant (χ2 = 0.58, p = 0.44). Post-hoc tests revealed that     A participants reported lower effort (M = 54.3, SD = 21.4)
the effect of visualization was significant only in Mapping A       than Mapping B (M = 72.5, SD = 13.6, p < .05), whereas
(Bar/Gradient ratio of means = 0.87, p < 0.001).                    no significant difference between sensor-region mappings was
                                                                    found in the Gradient condition (p = .247).
      b) Mean Time to First Match: As the block-level average
                                                                         a) Visualization Preference: When asked to indicate their
time (in seconds) needed to make the first match in a trial
                                                                    preferred visualization at the end of the study, participants
would be strictly positively and right-skewed, we modeled
                                                                    were evenly split: 50% (n=14) favored the Bar condition, while
it using a Gamma distribution and log link function. Results
                                                                    50% (n=14) favored the Gradient condition.
showed no significant main effect of Sensor-Region Mapping
(χ2 = 2.90, p = 0.088) or Visualization (χ2 = 3.32, p =
0.068), nor was there a significant interaction between the         C. Gaze Metrics
two (χ2 = 2.82, p = 0.092). The performance of the                     Gaze logs were processed to extract gaze positions per block
participants was similar across the Bar (M = 4.00, SD =             using the recorded timestamps. From these, we computed
1.14) and Gradient (M = 3.69, SD = 1.02) visualization              gaze entropy, horizontal dispersion (x-dispersion), and vertical
conditions. Similarly, their performance remained consistent        dispersion (y-dispersion) to characterize gaze behavior. Gaze
between Mapping A (M = 4.14, SD = 1.18) and Mapping B               entropy measures the unpredictability of gaze distribution
(M = 3.55, SD = 0.90).                                              across the visual scene, with lower entropy indicating more
IEEE TRANSACTIONS ON VISUALIZATION AND COMPUTER GRAPHICS, VOL. 32, NO. 10, OCTOBER 2026                                                   9



                                                                        b) Gaze X-dispersion: Gaze X-dispersion showed a sig-
                                                                   nificant main effect of visualization (χ2 = 33.27, p < .001),
                                                                   indicating that participants scanned more broadly from left to
                                                                   right with the Gradient visualization (M = 5.3◦ , SD = 1.07◦ )
                                                                   compared to the Bar (M = 4.65◦ , SD = 1.33◦ ) across both
                                                                   sensor-region mapping conditions. Neither the main effect of
                                                                   Sensor-Region Mapping (χ2 = 0.007, p = .93) nor the Sensor-
                                                                   Region Mapping × Visualization interaction (χ2 = 0.11, p =
                                                                   .73) were significant.
                                                                        c) Gaze Y-dispersion: Gaze Y-dispersion was analyzed
       (a) Number of matches          (b) Time to first match
                                                                   using a GLMM with a Gaussian distribution and log link
                                                                   function.
                                                                      Results showed a significant main effect of Visualization
                                                                   (χ2 = 10.89, p < .001), with participants exhibiting signifi-
                                                                   cantly lesser vertical gaze coverage in the Bar visualization
                                                                   condition (M = 10.4◦ , SD = 2.64◦ ) compared to the
                                                                   Gradient (M = 11.1◦ , SD = 3.25◦ ) across both the sensor-
                                                                   region mapping conditions. Neither the main effect of Sensor-
                                                                   Region Mapping (χ2 = 0.10, p = 0.74) nor the Sensor-Region
                                                                   Mapping × Visualization interaction (χ2 = 1.50, p = 0.22)
                                                                   were significant, indicating that the effect of Visualization
        (c) Avg match MAE              (d) Best match MAE          condition on vertical gaze dispersion was consistent regardless
Fig. 7: The performance of the participants is measured using      of sensor-region mapping.
mean (a) number of matches, (b) time to first match, (c) aver-
age match MAE and (d) best match MAE. Participants made
significantly more matches per block and were significantly
more accurate with the Gradient visualization. The time to first
match did not differ significantly between the visualization
conditions. The whiskers indicate significant post-hoc com-
parisons (* denotes p < 0.05; ** denotes p < 0.01).

                                                                      (a) Gaze Entropy    (b) Gaze X-dispersion   (c) Gaze Y-dispersion

focused and systematic scanning [41]–[43], [50]–[52]. Hori-        Fig. 8: The gaze behavior of the participants is measured using
zontal and vertical dispersion quantify the spatial spread of      mean (a) gaze entropy, (b) gaze X-dispersion and (c) gaze
gaze along each axis, reflecting how broadly or narrowly           Y-dispersion over a trial block. Participants exhibited signif-
a participant’s attention was distributed across the feedback      icantly higher gaze entropy with the Bar visualization, indi-
display. Raw gaze coordinates (in pixels) were converted to        cating more exploratory and less structured scanning patterns.
visual angle using the screen’s physical dimensions and the        Both gaze X-dispersion and Y-dispersion were significantly
participant’s viewing distance, mapping screen positions to        higher with the Gradient visualization, reflecting broader
degrees of visual angle subtended at the eye. Dispersion was       visual scanning across the interface. The whiskers indicate
then computed as the standard deviation of visual angle values     significant post-hoc comparisons (*** denotes p < 0.001).
across all gaze samples within each trial, separately for the
horizontal and vertical axes.
      a) Gaze Entropy: Gaze entropy showed a significant                             VI. Q UALITATIVE R ESULTS
main effect of visualization type (χ2 = 25.90, p < .001),             Approximately five hours of post-study interviews with
with greater gaze entropy in the Bar condition (M = 6.44           the 28 participants were audio recorded and transcribed. We
bits, SD = 0.71) compared to the Gradient (M = 6.09                analyzed these transcripts together with participants’ open-
bits, SD = 0.74). The main effect of Sensor-Region Mapping         ended survey responses. Two researchers independently read a
was not significant (χ2 = 0.68, p = .411), but the Sensor-         subset of the transcripts and generated initial codes inductively,
Region Mapping × Visualization interaction was significant         then met to consolidate these into a shared codebook. Both
(χ2 = 4.74, p = .029). Follow-up pairwise comparisons              researchers then applied the codebook across the full set
showed that the Bar-vs-Gradient difference in entropy was          of transcripts and open-ended responses, meeting to discuss
significant in both mapping conditions, but substantially larger   and resolve disagreements and to refine code definitions as
in Mapping A (ratio = 1.08, z = 5.16, p < .0001) than in           needed. Related codes were grouped into the topics reported
Mapping B (ratio = 1.03, z = 2.00, p = .046), indicating that      below. Where we report participant counts, these are intended
the visualization effect on gaze entropy was attenuated under      to convey how widely a view was expressed among our
Mapping B relative to Mapping A.                                   participants rather than to support statistical inference.
IEEE TRANSACTIONS ON VISUALIZATION AND COMPUTER GRAPHICS, VOL. 32, NO. 10, OCTOBER 2026                                            10



   1) “How Much” Versus “Where”: Participants consistently             3) Attentional and Physical Demand: Participants reported
described the two encodings as answering different questions:       different kinds of demand for the two encodings. For some, the
the Bar told them how much pressure to apply, while the             spatial detail of the Gradient condition translated into broader
Gradient told them where to apply it.                               monitoring demand. They reported needing to track “too many
   Ten participants identified the Bar condition as more ef-        things” (P77, Mapping A), the feedback having “a bit more
fective for conveying precise levels of pressure intensity          noise” (P22, Mapping B), and requiring focus on “almost every
compared to the Gradient condition. P77 (Mapping A) noted           corner” of the hand (P26, Mapping B). The Bar’s limited visual
that the change in bar fill with applied pressure made it “the      elements, while lower in granularity, reduced the number
most intuitive of all” and indicated that the numerical and         of cues these participants needed to monitor simultaneously,
color cues offered supplementary information. The value of          making it “more cognitively manageable” (P16, Mapping B).
different cues was also emphasized by P31 (Mapping A), who             Others located the demand in the Bar’s numerical targets
stated, “higher the bar goes up the color also changes, which       instead. These participants described the Gradient condition
tells me I’m applying too much pressure.” Three participants        as requiring “less mental effort” (P11), feeling “less taxing
similarly found the numerical cues helpful to correlate the         and easier” (P41, Mapping A), and producing fewer feel-
discrete pressure ranges to the applied force. In contrast, four    ings of frustration with less “mental load” (P39, Mapping
participants perceived the Gradient condition as less precise       A). By contrast, the Bar visualization was considered more
for matching pressure intensity, with P15 (Mapping A) noting,       “physically strenuous and effortful” (P14, Mapping B) and
“The gradient tells you more what to grip with less precision       to require “more attention” (P41, Mapping A), with P41
on how hard to grip.”                                               mentioning that the “bars felt really specific and honestly
   Conversely, participants generally found the Gradient visu-      unattainable.” Taken together, these accounts suggest that the
alization more effective for mapping pressure to specific hand      Gradient distributed attention more widely across the hand,
locations. P13 and P39 noted that the continuous shading en-        whereas the Bar concentrated attention on a smaller display but
abled them to identify the regions that needed adjustments, and     added the work of translating numerical targets into physical
it supported targeted muscle flexing by guiding them where          grip adjustments.
to apply or avoid pressure (P33, P45, P76, P77). P76 said the
                                                                       4) Strategies for Managing Multiple Regions Under Time
differences in the highlighted areas indicated to them that “they
                                                                    Pressure: Participants described strategies that reduced the
shouldn’t use that muscle to touch the object,” illustrating how
                                                                    matching task to something they could manage within the 20-
the color gradient supported the development of mental models
                                                                    second window. Ten participants incorporated the visualization
for grip placement. Several participants attributed the ease of
                                                                    sequentially and made adjustments to the grip one finger or
use of the Gradient condition to its spatial layout, with P14
                                                                    region at a time. P29 (Mapping A) described this strategy:
(Mapping B) explaining it was “easier to understand because
                                                                    “I focused on one area or a specific region. . . then I figured
all [the] fingers are lining up.” Some participants reported that
                                                                    out if I was pressing too hard or too little and then I
the Bar visualization initially presented spatial ambiguity, as
                                                                    tried to adjust. . . while trying not to affect other regions too
it omitted linking each bar to a specific finger or region (P12).
                                                                    much.” Six participants also indicated that they prioritized
However, once participants developed familiarity, five reported
                                                                    functionally critical areas, particularly the thumb, index, and
that the Bar’s simpler structure reduced monitoring effort. P29
                                                                    middle fingers, instead of monitoring the entire hand.
explained that “it was easier to match the bars on the four
regions rather than gradients.”                                        Eleven participants often settled on a “close enough” match
   Although the Bar and Gradient conditions visualize the           rather than trying to achieve exact alignment. Three specifi-
same aggregated data, participants described them as convey-        cally mentioned they stopped when the visualization appeared
ing the answers to where and how much differently. According        sufficiently similar to the reference, with P15 (Mapping A)
to them, the Gradient spread attention across the hand, while       explaining that trying to improve the match might cause them
the Bar’s exact numerical targets imposed a translational effort.   to “mess up somewhere else.” Others stopped when matches
Rather than judging one encoding as better overall, participants    looked “close” or “near there” under time pressure (P17, P33,
assigned each a role, which is consistent with the even split in    P34). Colors were used as the primary cue to determine if
stated preference reported in Section V-B0a: precise magnitude      there was a match. P41 (Mapping A) mentioned that they were
guidance for the Bar and spatial guidance for the Gradient.         “looking at the number for guidance” but for the judgment they
   2) Perceived Stability and Noise: Participant perception of      were “just looking at the color.” Five participants also captured
feedback stability varied between the two visualization condi-      mental snapshots of target sensor-regions before adjusting their
tions. The Gradient was perceived as being “noisy” and harder       grip.
to read precisely (P22, P77), which made it harder for some            P15’s concern about “mess[ing] up somewhere else” shows
to notice their “small mistakes,” while others found it allowed     that participants understood the hand’s regions to be coupled
for a “more smooth and satisfying experience” (P37, Mapping         and deliberately limited how much of the feedback they
A). The Bar visualization was perceived as more stable and          acted on at once, so as to avoid disturbing a partial match
responsive to overall grip strength by seven participants, but      already achieved. These accounts share a common function of
its numerical display was described as “oscillating” (P14,          trading completeness for control, revealing a tradeoff between
Mapping B) and frustrating because it was difficult to maintain     precision and the heuristic shortcuts used to achieve the best
the exact target values (P4, P14, P18, P37).                        performance possible under time pressure.
IEEE TRANSACTIONS ON VISUALIZATION AND COMPUTER GRAPHICS, VOL. 32, NO. 10, OCTOBER 2026                                            11



   5) Shifting Reliance on the Display: Participants described     condition. Conversely, the aggregated targets in the Bar condi-
their reliance on the feedback changing over the session, from     tion provided a simplified error signal [54]. While sufficient for
deliberate reading toward adjustments made without conscious       global force scaling, this abstraction lacked the topographical
reference to the display. Five participants suggested that the     detail necessary for the fine-grained adjustments required to
tacit knowledge could be communicated more effectively             produce accurate matches.
through a staged process. P32 explained that “the bar graph           Designers of grip pressure feedback systems should favor
would be easier to start off just to get a sense and feel for      continuous spatial visualizations when grip precision is the
how it works with less information,” while P71 described the       primary objective (RQ1). By preserving the anatomical to-
Bar condition as “not so overwhelming” and “accessible.”           pography of the hand, continuous encodings minimize the
   Familiarity also influenced how participants incorporated       cognitive translation between visual error and motor action,
the feedback and made adjustments, with many shifting from         enabling participants to pinpoint adjustments intuitively.
sequential adjustments toward faster, holistic matching strate-
gies. Many participants (P4, P5, P11, P16, P18, P26, P41, P75)
mentioned making instinctive adjustments without conscious         B. Visual encodings shape attention and correction strategies.
deliberation. P18 (Mapping B) mentioned that the adjustments          The Bar condition’s reduced spatial fidelity affected match-
“felt like intuition” and P4 (Mapping B) stated they understood    ing throughput, with participants completing fewer matches
how to “alter [their] adjustments based on the visualization.”     than in the Gradient condition, though this effect was signifi-
   Six participants described developing an intuitive sense of     cant only under the grip-tailored sensor-region mapping (Map-
hand positioning and force application that they reported was      ping A) (Section V-A) (RQ1). While time to first match did
absent before using the system. Participants P13 and P18,          not differ significantly between visual encodings, participants
who had no prior sports experience, reported recognizing and       described a slower, analytical “finger-by-finger” adjustment
understanding proper gripping techniques for the first time.       strategy for managing the Bar’s discrete regions under time
That participants with no prior sports experience reported rec-    pressure (Section VI-4), and separately characterized the Bar
ognizing correct grips for the first time suggests the feedback    condition as “physically strenuous” and attentionally demand-
did more than support in-the-moment matching: as participants      ing, locating that demand in the specificity of the targets
became more familiar, they described an emerging sense of          themselves (Section VI-3). This sequential correction pattern
pressure and placement that they applied with less direct          may have contributed to the reduced matching rate [1], [8],
reference to the display.                                          [9]. However, not all participants found the Bar condition
                                                                   more demanding. Some participants found its smaller set
      VII. D ISCUSSION AND D ESIGN I MPLICATIONS                   of cues more cognitively manageable and reported that its
                                                                   simpler structure reduced monitoring effort once they were
   Our quantitative and qualitative results suggest that the
                                                                   familiar with it (Section VI-1), while others described the
choice between continuous (Gradient) and discrete (Bar) con-
                                                                   Gradient condition as requiring attention across the whole
tact force visualizations, along with their underlying sensor-
                                                                   hand (Section VI-3). This split, together with the absence of
region mapping, may have shaped how participants processed
                                                                   a significant main effect of visualization on any NASA-TLX
feedback, corrected errors, and formulated motor strategies.
                                                                   subscale (RQ1), suggests the encodings differ in the kind of
                                                                   demand imposed rather than its total amount. The Gradient
A. Continuous visual encodings help with accurate correc-          condition distributed monitoring across the hand, whereas the
tions.                                                             Bar condition concentrated it on fewer elements while adding
   Participants matched the reference grip more accurately with    the work of converting numerical targets into grip adjustments.
the Gradient condition, yielding lower MAE (RQ1, Section              Gaze entropy and dispersion, which are proxies for visual
V-A). Both encodings were driven by the same 20 sensors            attention [41]–[43], show a parallel pattern (RQ1). Entropy
aggregated into the same K = 4 sensor-regions, so this             was significantly higher in Bar (Section V-C), consistent
advantage does not follow from one display covering more           with more frequent attention-switching as participants trans-
of the hand than the other, but from how those values are          lated numerical values into hand regions [41]–[43]. This held
presented. By overlaying feedback across the hand, the contin-     under both mappings but was attenuated under the generic
uous spatial mapping may have minimized the transformation         one (RQ2), mirroring the effort interaction above. Dispersion
costs required to map visual error signals onto specific hand      moved oppositely as gaze was wider in Gradient on both axes,
regions [53], which may have led to lower MAE. The spatial         reflecting that encoding’s whole-hand signal rather than added
alignment in the Gradient condition likely facilitated faster      search. Because entropy was computed over fixed screen-
development of internal models of the pressure application,        space bins, it would ordinarily rise with the area gaze covers.
allowing for precise grip corrections [8], [9]. By rendering       Gradient’s combination of wider dispersion and lower entropy
feedback on the region it concerns, the Gradient condition         indicates a few widely spaced fixations rather than dense
aligns with the proximity compatibility principle, lowering        region-by-region sampling suggesting that participants read the
the cost of mapping pressure magnitude to hand location [39]       pattern at a glance. Bar’s lack of an explicit bar-to-region link
(Section VI-1). The continuous field may also have supported       (Section VI-1) may explain this pattern, as participants would
holistic processing of the whole-hand pressure pattern [36]–       have needed to sample the target profile repeatedly to recover
[38] consistent with the lower gaze entropy observed in this       that correspondence. In short, Bar’s narrower gaze footprint
IEEE TRANSACTIONS ON VISUALIZATION AND COMPUTER GRAPHICS, VOL. 32, NO. 10, OCTOBER 2026                                              12



was not a more efficient one as it paired with higher entropy         error or throughput (Section V-A). Mapping also had no main
and higher matching error, with the latter being consistent           effect on gaze entropy or on gaze dispersion along either axis
across both mappings.                                                 (RQ2, Section V-C). The grip-tailored mapping (Mapping A)
   Together, these findings suggest that designers should con-        concentrated feedback on the contact regions most relevant to
sider the amount of information shown and the attentional             each grip type, with the regions defined by the virtual fingers
strategy an encoding elicits (RQ1). Continuous encodings              in the GRASP taxonomy [15]. In contrast, the non-tailored
may be particularly useful when users must make repeated              mapping (Mapping B) distributed sensors across less grip-
corrections under time pressure. When discrete encodings are          relevant regions, introducing spatial ambiguity that may have
necessary, explicit visual links between each bar and the hand        increased the interpretive burden on the user [1], [32]. Because
region it summarizes may reduce the correspondence-search             each visualization summarized pressure within regions defined
cost reflected in Bar condition’s gaze entropy.                       by the sensor-region mapping, visualization and mapping were
                                                                      not independent design choices.
C. Perceived magnitude precision did not track matching                  The higher temporal demand reported by Mapping B partic-
accuracy.                                                             ipants across both visualization conditions (RQ2, Section V-B)
                                                                      suggests that resolving which hand regions required adjust-
   Many participants judged the Bar more precise for reading
                                                                      ment consumed time, effort, and attention that would otherwise
pressure magnitude (Section VI-1) even though they matched
                                                                      have gone to grip correction. To find a match within the
more accurately, completed more matches (Section V-A), and
                                                                      time constraints of a trial, participants described a strategy of
exhibited lower gaze entropy (Section V-C) with the Gradi-
                                                                      working through the hand one region at a time and settling for
ent (RQ1, RQ3). In the interviews, many participants found
                                                                      a close-enough match, which may explain the higher temporal
the Bar more intuitive and accessible, and several described
                                                                      demand (Section VI-4).
the Gradient as less precise for judging how hard to press
                                                                         The two significant Sensor-Region Mapping × Visualiza-
(Section VI-1). This is consistent with established findings that
                                                                      tion interactions contextualize that cost (Sections V-A). The
position and length are among the most accurate channels for
                                                                      Gradient condition’s advantage in number of matches held
reading a specific value [35], so the Bar was better suited
                                                                      only under Mapping A, and the effort cost of Mapping B
to judging how much pressure to apply. But reading an exact
                                                                      appeared only under the Bar condition. One reading is that
value is not what the task required. MAE averages error across
                                                                      spatial alignment operates at two coupled levels: how sensors
all active sensors (Eq. 8), so matching rewards reproducing
                                                                      are aggregated into regions and how summaries of those
a pressure distribution across the hand rather than hitting a
                                                                      regions are represented visually. The Gradient condition can
target magnitude in any one region. The encoding participants
                                                                      only make visible the task-relevant structure created by the
judged more precise was therefore not the one they matched
                                                                      mapping; when the sensor-region mapping did not follow the
more accurately with (RQ3). Neither encoding was perceived
                                                                      grip, its throughput advantage disappeared. Because the Bar
as steady: participants described the Gradient condition as
                                                                      condition did not explicitly show where each summarized re-
noisy and the Bar condition’s numbers oscillating and hard
                                                                      gion lay on the hand, the same mapping mismatch may instead
to hold at the target (Section VI-2).
                                                                      have surfaced as additional translational effort. Mapping did
   The difference is that the Bar named a value to reach
                                                                      not affect reported effort in the Gradient condition, which
through the discrete numbers on the display, allowing partici-
                                                                      suggests a continuous display can absorb some of the cost
pants to interpret fluctuations as a gap to close. The Gradient
                                                                      of a sensor-region mapping that does not match the grip.
provided a less explicit reference against which to judge such
                                                                      Participants under Mapping B still described the Gradient
fluctuations. Therefore, participants may have judged precision
                                                                      condition as easier to understand because the fingers lined up
by whether the display stated a target, not by how closely it
                                                                      (Section VI-1), indicating that correspondence to hand layout
let them match one (RQ3). On this reading, the two encodings
                                                                      remained legible even where the sensor assignment did not
suit different stages of learning, starting with the Bar condition
                                                                      follow the grip. Feedback actionability therefore depends not
followed by the Gradient condition after familiarization, a
                                                                      only on how information is displayed but also on how well its
sequence participants proposed themselves (Section VI-5).
                                                                      spatial structure maps onto the relevant action surfaces [15],
   We recommend that designers should leverage discrete visu-
                                                                      [55], [56].
alizations for initial familiarization, transitioning to continuous
                                                                         When generating pressure sensor-region mappings for the
spatial feedback as learners progress toward precise closed-
                                                                      hand, designers should pair continuous spatial encodings with
loop correction (RQ3).
                                                                      mapping strategies grounded in established grasp taxonomies
                                                                      or task-specific biomechanical analyses rather than applying
D. Mapping alignment shapes the effectiveness of visual feed-         uniform or anatomically generic mappings (RQ2).
back.
   Beyond visual encoding, our results suggest that the effec-                              VIII. L IMITATIONS
tiveness of contact force feedback depends on whether the                The current prototype was designed exclusively for right-
sensor-region mapping strategy aligns with the biomechanical          handed users and built in a single fixed form factor, limiting
demands of the grip (RQ2). That dependence, however, was              the generalizability of the findings.
one of cost and not of capability as mapping affected reported           The system also relies on FSR sensors, which are suscep-
workload (Section V-B) but had no main effect on matching             tible to erratic readings and electromagnetic noise at high
IEEE TRANSACTIONS ON VISUALIZATION AND COMPUTER GRAPHICS, VOL. 32, NO. 10, OCTOBER 2026                                                         13



resistance values. These signal artifacts introduce extraneous      difficult to articulate or teach. In this work, we investigated
cognitive load that higher-fidelity sensing hardware could          how to externalize this invisible data through real-time visual
potentially mitigate [32], [54].                                    feedback to support hand-grip guidance. We evaluated whether
   An off-the-shelf cotton glove was used, and its fit was not      concurrent visual feedback of hand grip pressures should be
tailored to individual participants. We did not characterize        visualized using continuous or discrete encodings (RQ1), with
the fabric’s stiffness, and variation in stiffness, fit, and hand   our results indicating a precision-usability tradeoff: the con-
morphology (e.g., hand length versus breadth) across partici-       tinuous Gradient condition yielded more accurate matching
pants may have shifted sensor positions relative to anatomical      and lower gaze entropy without a measurable change in re-
landmarks such as the abductor pollicis brevis. These differ-       ported workload, yet many participants found the discrete Bar
ences affect how pressure transferred to the sensors and likely     condition more intuitive for initial familiarization (RQ3). Fur-
contributed error to the MAE in Eq. 8. The reference profiles       thermore, grip-tailored sensor-region mappings significantly
were recorded using the same off-the-shelf glove and carry          reduced perceived temporal demand and effort (RQ2), likely
the same sensor-placement variability. Differences in hand          by reducing the spatial ambiguity participants faced when
morphology between the reference experts and our participants       interpreting which hand regions required adjustment. Based
may therefore contribute to the MAE in Eq. 8 independently          on these findings, we propose design guidelines for haptic-to-
of how accurately a participant reproduced the intended grip.       visual feedback systems that externalize grip pressure.
   The experimental tasks involved static grip adjustments on
physical sports objects in a laboratory setting. Real-world
                                                                                             ACKNOWLEDGMENTS
sports contexts require these grips to be executed and main-
tained during high-velocity, dynamic movements (e.g., hitting        We thank Erika Hucal for her help constructing the instru-
a ball while swinging a table tennis paddle). The current           mented glove prototype.
study does not account for the additional biomechanical forces
and complex attentional demands present in fully dynamic                                          R EFERENCES
environments [33], [34].
   Finally, since the mappings were defined based on grip type,      [1] R. Sigrist, G. Rauter, R. Riener, and P. Wolf, “Augmented visual,
                                                                         auditory, haptic, and multimodal feedback in motor learning: a review,”
which we evaluated across the two sports, a sport–mapping                Psychonomic Bulletin & Review, vol. 20, no. 1, pp. 21–53, Feb 2013.
interaction is expected. Sport was therefore treated as task         [2] A. W. Salmoni, R. A. Schmidt, and C. B. Walter, “Knowledge of results
context rather than as an experimental factor, so our analyses           and motor learning: A review and critical reappraisal,” Psychological
                                                                         Bulletin, vol. 95, no. 3, pp. 355–386, 1984.
collapse across it and we do not report sport-specific effects.      [3] H.-i. Kim, B. Yoon, S. Y. Oh, and W. Woo, “Visualizing Hand Force with
                                                                         Wearable Muscle Sensing for Enhanced Mixed Reality Remote Collab-
                                                                         oration,” IEEE Transactions on Visualization and Computer Graphics,
                     IX. F UTURE W ORK                                   vol. 29, no. 11, pp. 4611–4621, 2023.
   While our study demonstrates that real-time visual feedback       [4] J. Zhu, Y. Lei, A. Shah, G. Schein, H. Ghaednia, J. Schwab,
                                                                         C. Harteveld, and S. Mueller, “Musclerehab: Improving unsupervised
can successfully externalize tacit grip knowledge, long-term             physical rehabilitation by monitoring and visualizing muscle
motor skill transfer should be investigated by removing the              engagement,” in Proceedings of the 35th Annual ACM Symposium on
real-time feedback and testing whether tacit grip skills are             User Interface Software and Technology, ser. UIST ’22. New York,
                                                                         NY, USA: Association for Computing Machinery, 2022. [Online].
retained [2], [57].                                                      Available: https://doi.org/10.1145/3526113.3545705
   Furthermore, our qualitative results also point to a staged       [5] R. Liu, Y. Peng, T. Oku, C.-C. Liao, E. Wu, S. Furuya, and
motor guidance approach. Future designs should explore adap-             H. Koike, “Piamuscle: Improving piano skill acquisition by cost-
                                                                         effectively estimating and visualizing activities of miniature hand
tive visualization pipelines that dynamically adjust whether             muscles,” in Proceedings of the 2025 CHI Conference on Human
discrete or continuous visual encodings are presented based on           Factors in Computing Systems, ser. CHI ’25. New York, NY, USA:
real-time user performance [58], [59]. For instance, systems             Association for Computing Machinery, 2025. [Online]. Available:
                                                                         https://doi.org/10.1145/3706598.3713465
could automatically transition from the accessible, discrete         [6] A. Sariya, A. Huard, I. Jain, A. Caetano, T. Höllerer, and M. Sra,
Bar condition to the continuous Gradient condition once the              “Hand grip pressure visualization for task assistance,” in 2024 IEEE
user’s grip-matching MAE stabilizes below a predetermined                International Symposium on Mixed and Augmented Reality Adjunct
                                                                         (ISMAR-Adjunct), 2024, pp. 369–370.
threshold [30], [32].                                                [7] W. Delamare, T. Janssoone, C. Coutrix, and L. Nigay, “Designing 3D
   Lastly, to improve ecological validity, systems should be             gesture guidance: Visual feedback and feedforward design options,”
assessed in real-world settings by evaluating grip performance           in Proceedings of the International Working Conference on Advanced
                                                                         Visual Interfaces (AVI ’16). ACM, 2016, pp. 152–159.
during dynamic, high-velocity scenarios, such as actively
                                                                     [8] D. M. Wolpert, Z. Ghahramani, and M. I. Jordan, “An internal model for
pitching a baseball or swinging a table tennis paddle. However,          sensorimotor integration,” Science, vol. 269, no. 5232, pp. 1880–1882,
making this transition will require future hardware iterations           1995.
to be significantly more robust, incorporating stretchable and       [9] D. M. Wolpert, J. Diedrichsen, and J. R. Flanagan, “Principles of
                                                                         sensorimotor learning,” Nat. Rev. Neurosci., vol. 12, no. 12, pp. 739–751,
durable materials, noise-resistant sensor arrays, and support            Dec. 2011.
for a diverse range of hand sizes and handedness [55].              [10] A. Caetano, Y. Luo, A. Sharma, and M. Sra, “GraspR: A computational
                                                                         model of spatial user preferences for adaptive grasp UI design,” in
                                                                         Proceedings of the 38th Annual ACM Symposium on User Interface
                       X. C ONCLUSION                                    Software and Technology, ser. UIST ’25. ACM, 2025, pp. 1–16.
                                                                    [11] M. Santello, M. Flanders, and J. F. Soechting, “Postural hand synergies
  Tacit grip knowledge, an intuitive yet often invisible and em-         for tool use,” Journal of Neuroscience, vol. 18, no. 23, pp. 10 105–
bodied understanding of how to apply hand pressure, remains              10 115, 1998.
IEEE TRANSACTIONS ON VISUALIZATION AND COMPUTER GRAPHICS, VOL. 32, NO. 10, OCTOBER 2026                                                                       14



[12] M. H. Schieber and M. Santello, “Hand function: peripheral and central       [29] E. Pezent, S. Fani, J. Bradley, M. Bianchi, and M. K. O’Malley,
     constraints on performance,” Journal of Applied Physiology, vol. 96,              “Separating haptic guidance from task dynamics: A practical solution
     no. 6, pp. 2293–2300, 2004.                                                       via cutaneous devices,” in Proceedings of the 2018 IEEE Haptics
[13] V. M. Zatsiorsky, Z.-M. Li, and M. L. Latash, “Enslaving effects in               Symposium (HAPTICS), 2018, pp. 20–25.
     multi-finger force production,” Experimental Brain Research, vol. 131,       [30] D. E. Sherwood, “Effect of bandwidth knowledge of results on move-
     no. 2, pp. 187–195, 2000.                                                         ment consistency,” Perceptual and Motor Skills, vol. 66, no. 2, pp. 535–
[14] T. Iberall, “Grasp planning from human prehension,” in Proceedings                542, 1988.
     of the 10th International Joint Conference on Artificial Intelligence        [31] F. Lebrun, C. Simon, A. Boukezzi, S. Otmane, and A. Chellali, “Mentor-
     (IJCAI), vol. 2, 1987, pp. 1153–1156.                                             guided learning in immersive virtual environments: The impact of
[15] T. Feix, J. Romero, H.-B. Schmiedmayer, A. M. Dollar, and D. Kragic,              visual and haptic feedback on skill acquisition,” IEEE Transactions on
     “The grasp taxonomy of human grasp types,” IEEE Transactions on                   Visualization and Computer Graphics, vol. 31, no. 5, pp. 3547–3557,
     Human-Machine Systems, vol. 46, no. 1, pp. 66–77, 2016.                           2025.
[16] Z. Zhao, W. Li, Y. Li, T. Liu, B. Li, M. Wang, K. Du, H. Liu, Y. Zhu,        [32] J. Sweller, “Cognitive Load Theory: Recent Theoretical Advances,” in
     Q. Wang, K. Althoefer, and S.-C. Zhu, “Embedding high-resolution                  Cognitive Load Theory, J. L. Plass, R. Moreno, and R. Brünken, Eds.
     touch across robotic hands enables adaptive human-like grasping,”                 Cambridge University Press, 2010, pp. 29–47.
     Nature Machine Intelligence, vol. 7, no. 6, pp. 889–900, June 2025.          [33] M. R. Endsley, “Toward a theory of situation awareness in dynamic
[17] F. Anderson, T. Grossman, J. Matejka, and G. Fitzmaurice, “YouMove:               systems,” Human Factors: The Journal of the Human Factors and
     Enhancing movement training with an augmented reality mirror,” in                 Ergonomics Society, vol. 37, no. 1, pp. 32–64, 1995. [Online].
     Proceedings of the 26th Annual ACM Symposium on User Interface                    Available: https://doi.org/10.1518/001872095779049543
     Software and Technology, ser. UIST ’13. ACM, 2013, pp. 311–320.              [34] C. D. Wickens, “Multiple resources and mental workload,” Human
[18] R. Sodhi, H. Benko, and A. Wilson, “LightGuide: Projected visual-                 Factors, vol. 50, no. 3, pp. 449–455, jun 2008.
     izations for hand movement guidance,” in Proceedings of the SIGCHI           [35] W. S. Cleveland and R. McGill, “Graphical perception: Theory, exper-
     Conference on Human Factors in Computing Systems, ser. CHI ’12.                   imentation, and application to the development of graphical methods,”
     ACM, 2012, pp. 179–188.                                                           Journal of the American Statistical Association, vol. 79, no. 387, pp.
[19] S. Wang, M. Parsons, J. Stone-McLean, P. Rogers, S. Boyd, K. Hoover,              531–554, 1984.
     O. Meruvia-Pastor, M. Gong, and A. Smith, “Augmented reality as a            [36] D. Ariely, “Seeing sets: Representation by statistical properties,” Psy-
     telemedicine platform for remote procedural training,” Sensors, vol. 17,          chological Science, vol. 12, no. 2, pp. 157–162, 2001.
     no. 10, Oct. 2017.                                                           [37] G. A. Alvarez and A. Oliva, “Spatial ensemble statistics are efficient
[20] W. Chinthammit, T. Merritt, S. Pedersen, A. Williams, D. Visentin,                codes that can be represented with reduced attention,” Proceedings of
     R. Rowe, and T. Furness, “Ghostman: Augmented reality application for             the National Academy of Sciences, vol. 106, no. 18, pp. 7345–7350,
     telerehabilitation and remote instruction of a novel motor skill,” BioMed         2009.
     Research International, vol. 2014, p. 646347, 2014.                          [38] D. Whitney and A. Yamanashi Leib, “Ensemble perception,” Annual
[21] K. Masai, T. Kajiyama, T. Muramatsu, M. Sugimoto, and T. Kimura,                  Review of Psychology, vol. 69, pp. 105–129, 2018.
     “Virtual reality sonification training system can improve a novice’s fore-   [39] C. D. Wickens and C. M. Carswell, “The proximity compatibility
     hand return of serve in tennis,” in 2022 IEEE International Symposium             principle: Its psychological foundation and relevance to display design,”
     on Mixed and Augmented Reality Adjunct (ISMAR-Adjunct). IEEE,                     Human Factors, vol. 37, no. 3, pp. 473–494, 1995.
     2022, pp. 845–849.
                                                                                  [40] S. G. Hart and L. E. Staveland, “Development of NASA-TLX (Task
[22] K. Lee, D. S. Yang, K. Singh, and J. Nishida, “Hapticus: Exploring the            Load Index): Results of Empirical and Theoretical Research,” in
     effects of haptic feedback and its customization on motor skill learning:         Advances in Psychology, ser. Human Mental Workload, P. A. Hancock
     Tactile, haptic, and somatosensory approaches,” in Proceedings of the             and N. Meshkati, Eds. North-Holland, Jan. 1988, vol. 52, pp.
     2025 CHI Conference on Human Factors in Computing Systems, ser.                   139–183. [Online]. Available: https://www.sciencedirect.com/science/
     CHI ’25. New York, NY, USA: Association for Computing Machinery,                  article/pii/S0166411508623869
     2025. [Online]. Available: https://doi.org/10.1145/3706598.3713821
                                                                                  [41] Y. Lee and K. Jung, “The effect of visual attention dispersion
[23] T. Langerak, J. J. Zarate, V. Vechev, D. Lindlbauer, D. Panozzo,
                                                                                       on cognitive response time,” Journal of Eye Movement Research,
     and O. Hilliges, “Optimal control for electromagnetic haptic guidance
                                                                                       vol. 18, no. 5, p. 52, Oct. 2025. [Online]. Available: https:
     systems,” ser. UIST ’20. New York, NY, USA: Association for
                                                                                       //doi.org/10.3390/jemr18050052
     Computing Machinery, 2020, pp. 951–965. [Online]. Available:
                                                                                  [42] N. Ayala, A. Zafar, S. Kearns, E. Irving, S. Cao, and E. Niechwiej-
     https://doi.org/10.1145/3379337.3415593
                                                                                       Szwedo, “The effects of task difficulty on gaze behaviour during
[24] Y. A. Shim, K. Park, S. Lee, J. Son, T. Woo, and G. Lee, “Fs-pad:
                                                                                       landing with visual flight rules in low-time pilots,” Journal of Eye
     Video game interactions using force feedback gamepad,” in Proceedings
                                                                                       Movement Research, vol. 16, no. 1, p. 3, Mar. 2023. [Online]. Available:
     of the 33rd Annual ACM Symposium on User Interface Software
                                                                                       https://doi.org/10.16910/jemr.16.1.3
     and Technology, ser. UIST ’20. New York, NY, USA: Association
     for Computing Machinery, 2020, pp. 938–950. [Online]. Available:             [43] P. Bhavsar, B. Srinivasan, and R. Srinivasan, “Quantifying situation
     https://doi.org/10.1145/3379337.3415850                                           awareness of control room operators using eye-gaze behavior,” Comput-
                                                                                       ers & Chemical Engineering, vol. 106, pp. 191–201, 2017, eSCAPE-26.
[25] C.-Y. Tsai, I.-L. Tsai, C.-J. Lai, D. Chow, L. Wei, L.-P. Cheng,
     and M. Y. Chen, “Airracket: Perceptual design of ungrounded,                 [44] D. Bates, M. Mächler, B. Bolker, and S. Walker, “Fitting linear mixed-
     directional force feedback to improve virtual racket sports experiences,”         effects models using lme4,” Journal of statistical software, vol. 67, pp.
     in Proceedings of the 2022 CHI Conference on Human Factors                        1–48, 2015.
     in Computing Systems, ser. CHI ’22. New York, NY, USA:                       [45] A. Kuznetsova, P. B. Brockhoff, and R. H. Christensen, “lmertest
     Association for Computing Machinery, 2022. [Online]. Available:                   package: tests in linear mixed effects models,” Journal of statistical
     https://doi.org/10.1145/3491102.3502034                                           software, vol. 82, pp. 1–26, 2017.
[26] T. Hashimoto, S. Yoshida, and T. Narumi, “Metamorphx: An ungrounded          [46] M. E. Brooks, K. Kristensen, K. J. Van Benthem, A. Magnusson,
     3-dof moment display that changes its physical properties through                 C. W. Berg, A. Nielsen, H. J. Skaug, M. Mächler, and B. M. Bolker,
     rotational impedance control,” in Proceedings of the 35th Annual ACM              “glmmtmb balances speed and flexibility among packages for zero-
     Symposium on User Interface Software and Technology, ser. UIST ’22.               inflated generalized linear mixed modeling,” The R Journal, vol. 9, no. 2,
     New York, NY, USA: Association for Computing Machinery, 2022.                     pp. 378–400, 2017.
     [Online]. Available: https://doi.org/10.1145/3526113.3545650                 [47] F. Hartig, “Dharma: residual diagnostics for hierarchical (multi-
[27] P. Lopes, D. Yüksel, F. Guimbretière, and P. Baudisch, “Muscle-                 level/mixed) regression models,” CRAN: Contributed Packages, 2016.
     plotter: An interactive system based on electrical muscle stimulation that   [48] J. Fox and S. Weisberg, An R companion to applied regression.
     produces spatial output,” in Proceedings of the 29th Annual Symposium             Thousand Oaks CA: Sage, 2019. [Online]. Available: https://www.
     on User Interface Software and Technology (UIST ’16). ACM, 2016,                  john-fox.ca/Companion/
     pp. 207–217.                                                                 [49] R. Lenth, H. Singmann, J. Love, P. Buerkner, and M. Herve, “Package
[28] C. E. Seim, D. Quigley, and T. E. Starner, “Passive haptic learning of            ‘emmeans’,” R package version, vol. 1, no. 3.2, 2019.
     typing skills facilitated by wearable computers,” in CHI ’14 Extended        [50] K. Krejtz, A. Duchowski, T. Szmidt, I. Krejtz, F. González Perilli,
     Abstracts on Human Factors in Computing Systems (CHI EA ’14).                     A. Pires, A. Vilaro, and N. Villalobos, “Gaze transition entropy,” ACM
     ACM, 2014, pp. 2203–2208.                                                         Transactions on Applied Perception, vol. 13, no. 1, pp. 4:1–4:20, 2015.
IEEE TRANSACTIONS ON VISUALIZATION AND COMPUTER GRAPHICS, VOL. 32, NO. 10, OCTOBER 2026                                                                      15



[51] B. Shiferaw, L. Downey, and D. Crewther, “A review of gaze entropy as                                Andrew L. Huard (M’08) received the B.S. and
     a measure of visual scanning efficiency,” Neuroscience & Biobehavioral                               M.S. degrees in electrical engineering from Califor-
     Reviews, vol. 96, pp. 353–366, 2019.                                                                 nia Polytechnic State University, San Luis Obispo,
[52] L. L. Di Stasi, C. Diaz-Piedra, H. Rieiro, J. M. Sánchez Carrión,                                  CA, USA, in 2010. He is currently pursuing the
     M. Martin Berrido, G. Olivares, and A. Catena, “Gaze entropy                                         Ph.D. degree in electrical and computer engineer-
     reflects surgical task load,” Surgical Endoscopy, vol. 30, no. 11,                                   ing at the University of California, Santa Barbara,
     pp. 5034–5043, Nov 2016. [Online]. Available: https://doi.org/10.1007/                               CA, USA. His research interests include developing
     s00464-016-4851-8                                                                                    information theory frameworks for human-computer
[53] A. Larsen and C. Bundesen, “Effects of spatial separation in visual                                  interaction, electromagnetic propagation, and elec-
     pattern matching: Evidence on the role of mental translation,” Journal of                            tromagnetic interference. He is a Senior Principal
     Experimental Psychology: Human Perception and Performance, vol. 24,                                  Electrical Engineer with Raytheon Intelligence and
     no. 3, pp. 719–731, 1998, place: US Publisher: American Psychological       Space, Electronic Warfare Systems, in Goleta, CA, USA. He holds two patents
     Association.                                                                in passive microwave direction finding.
[54] S. D. McDougle, R. B. Ivry, and J. A. Taylor, “Taking aim at the
     cognitive side of learning in sensorimotor adaptation tasks,” Trends in
     Cognitive Sciences, vol. 20, no. 7, pp. 535–544, 2016.
[55] S. Sundaram, P. Kellnhofer, Y. Li, J.-Y. Zhu, A. Torralba, and W. Ma-
     tusik, “Learning the signatures of the human grasp using a scalable
     tactile glove,” Nature, vol. 569, no. 7758, pp. 698–702, May 2019.
[56] A. A. Nargund, A. M. Park, T. Höllerer, and M. Sra, “Embedded vs.
     situated: An evaluation of ar facial training feedback,” arXiv preprint
     arXiv:2602.01050, 2026.
[57] R. Sigrist, G. Rauter, R. Riener, and P. Wolf, “Terminal feedback
     outperforms concurrent visual, auditory, and haptic feedback in learning
     a complex rowing-type task,” Journal of Motor Behavior, vol. 45, no. 6,
     pp. 455–472, 2013.                                                                                   Avinash Ajit Nargund (M’24) received the B.S.
[58] P. M. Fitts and M. I. Posner, Human performance. Oxford, England:                                    degree in telecommunication engineering from R.V.
     Brooks/Cole, 1967.                                                                                   College of Engineering, India, in 2015, and the M.S.
[59] M. A. Guadagnoli and T. D. Lee, “Challenge point: A framework                                        degree in electrical and computer engineering from
     for conceptualizing the effects of various practice conditions in motor                              Georgia Institute of Technology, Atlanta, GA, USA
     learning,” Journal of Motor Behavior, vol. 36, no. 2, pp. 212–224, jun                               in 2018. He is currently pursuing the Ph.D. degree
     2004.                                                                                                in electrical and computer engineering at the Uni-
                                                                                                          versity of California, Santa Barbara, CA, USA. His
                                                                                                          research interests include developing information
                                                                                                          theory frameworks for human-computer interaction
                                                                                                          and radar for autonomous vehicle engineering.




                                                                                                          Dr. Misha Sra received the S.M. degree in media
                                                                                                          arts and sciences from the MIT Media Lab, Cam-
                                                                                                          bridge, MA, USA, in 2013 and the Ph.D. degree in
                                                                                                          media arts and sciences from the MIT Media Lab in
                                                                                                          2018. She is currently the Gerngross Assistant Pro-
                                                                                                          fessor in the Department of Computer Science at the
                                                                                                          University of California, Santa Barbara, CA, USA.
                                                                                                          Her research focuses on human-computer interac-
                                                                                                          tion, extended reality, and human-centered artificial
                                                                                                          intelligence (AI), with an emphasis on designing
                                                                                                          novel interfaces, interactions, tools, and systems for
                                                                                 psychomotor skill acquisition, task guidance, and creative collaboration. Her
                                                                                 work explores the implications of AI-infused experiential interfaces, human-
                                                                                 AI interaction, and the shift toward human-centric AI systems to augment
                                                                                 human capabilities. Dr. Sra’s awards and honors include a Faculty Fellowship
                                                                                 from the Hellman Foundation, an Early CAREER Award from the National
                                                                                 Science Foundation, a Google Research Scholar Award, the Best Dissertation
                                                                                 Award from the IEEE Visualization and Graphics Technical Committee, a
                                                                                 Best Paper Award from ACM CHI, a Silver Edison Award, and a Best Paper
                                                                                 Award from ACM VRST.
