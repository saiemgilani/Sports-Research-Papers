<!-- source: library/preprints/arXiv/2026/2026 - puma cdot ai Poomsae Uncertainty-Aware Movement Alignment - Shariatmadar et al.pdf -->
<!-- item: https://arxiv.org/abs/2611.41375 -->
<!-- authors: Keivan Shariatmadar, Kambiz R. Ali -->
<!-- machine conversion from the stored PDF via pdftotext, 2026-12-01; equations, tables and figures are NOT preserved - consult the PDF for those -->

# puma$\cdot$ai: Poomsae Uncertainty-Aware Movement Alignment

                                                 puma·ai: Poomsae Uncertainty-Aware Movement Alignment
                                                            An Evidence Framework for Recognized Taekwondo Poomsae


                                                                  Keivan Shariatmadar1∗ Kambiz R. Ali MBE2

                                                    1
                                                        AutomaTiQ, htw saar University of Applied Sciences, Saarbrücken, Germany
                                                             2
                                                               British Taekwondo, Poomsae Referee Chair, United Kingdom
                                                                                Hypothesis and Theory
arXiv:2611.41375v1 [cs.AI] 30 Nov 2026




                                                                                       Abstract

                                                  Recognized Taekwondo Poomsae consists of prescribed forms whose ordered movements
                                              provide a natural reference for video analysis. A pose trajectory, however, can be ambiguous
                                              because of a missed track, an obscured joint, a segmentation error, or an ambiguity in how
                                              a performance aligns to the reference. We propose Poomsae Uncertainty-Aware Movement
                                              Alignment (puma·ai), a shared video-analysis method with an expert-curated, versioned
                                              reference for each form. Movement-level edit alignment allows unmatched observed segments
                                              and unmatched reference occurrences. A set of near-optimal paths represents alternative
                                              alignments, and a separate visibility test determines whether the video supports a movement-
                                              level assessment. We derive an exact forward–backward test for individual edge support and
                                              bound its sensitivity to cost perturbations on a fixed edit graph. Exhaustive enumeration
                                              of an abstract example shows how a possible extra movement can be localized to an
                                              interval while its attribution to a particular segment remains ambiguous. The proposed
                                              evaluation starts with Taegeuk Il Jang and combines athlete-disjoint testing, a paired camera
                                              comparison, and a controlled reader study with qualified judges. The intended outputs
                                              are reviewable clips and auditable coaching or education prompts. The framework yields a
                                              testable hypothesis: at comparable decision coverage under matched observation conditions,
                                              retaining plausible alignments will reduce unsupported movement assertions relative to
                                              single-best alignment under the same evidence gate. The paper develops the formulation
                                              and proposed tests. Empirical performance and benefits to users remain to be measured.

                                         Keywords Taekwondo Poomsae, pose estimation, sequence alignment, epistemic uncertainty,
                                         selective prediction, judge education


                                         1    Introduction

                                         The same set of movements can be performed at different tempos, and a similar-looking video
                                         sequence can arise from different movement orders or camera views. Recognized Poomsae
                                         narrows the analysis problem because the intended form is known. Its reference sequence
                                         can constrain where the system looks and how it associates observed segments with expected
                                         movements. For a coach, a useful output is the span of video in which a transition warrants
                                         review. For a judge educator, it is a reproducible case with the relevant occurrence, camera
                                         view, and reasons for uncertainty.
                                            ∗
                                              Correspondence: keivan.shariatmadar@gmail.com. WT and ETU Education Committee Member and
                                         Technical Delegate. Luxembourg Referee Chair.




                                                                                           1
       Form reference                   Edit alignment
      Ordered occurrences                 Supported paths
    Expert-approved examples        Candidate matches and gaps
                                                                        Reviewer output
                                                                       Candidate evidence clip
                                                                        or reason to abstain
    Synchronized video              Evidence assessment
      Movement candidates                  View adequacy
     Visibility and provenance      Visible anchors and intervals




Figure 1: puma·ai workflow. The form reference constrains alignment. The evidence assessment
separately checks whether the available video supports the observation that would appear in
the review record.

World Taekwondo (WT) distinguishes accuracy from presentation in recognized Poomsae. Its
published rulebook allocates four points to accuracy and six to presentation. Accuracy includes
basic and form-specific movements and balance. Presentation includes speed and power, rhythm
and tempo, and expression of energy [1, Arts. 15–16]. The recognized Poomsae handbook
provides examples of wrong, extra, and omitted techniques [2, pp. 20–23]. This study considers
whether a video analysis system can locate observable sequence deviations and provide evidence
for qualified reviewers. Video may support kinematic observations, while application of a rule
to a case and evaluation of presentation require sport-specific judgment. Estimated motion
speed alone provides no direct measure of mechanical power or force.
We develop an occurrence-level alignment model that retains alternative explanations and an
explicit option to withhold an assessment. We treat coaching and judge education as separate
outcomes. A system can improve retrieval of the relevant movement without improving the
judge’s interpretation. The proposed experiments measure both. The primary hypothesis
of puma·ai is that, at comparable decision coverage, retaining alternative alignments within
an evidence-gated reviewer yields fewer unsupported assertions than using a single best path
with the same pose inputs, reference examples and evidence gate. We distinguish an incorrect
assertion on a reference-labeled case from a definite assertion made with inadequate video.
The planned evaluation measures each separately. A paired camera experiment tests whether
a second view improves coverage at comparable risk. A reader study tests whether the cues
improve reference-supported reasoning.


2    Related work and positioning

Hoang and Ahn [3] use estimated three-dimensional poses and dynamic time warping (DTW) to
align performances of Taegeuk Il Jang with a reference. Their separation of posture from body
proportions is directly relevant to feature design. Their approach motivates the single-reference
DTW baseline. DTW aligns time series under local path constraints [4]. In the proposed
analysis, explicit gap transitions make potentially unmatched occurrences and observations
available for review.
Related work in diving provides a useful precedent for evaluating correspondence at the level
of procedural steps. FineDiving includes annotations of consecutive steps and aligns steps
between performances for quality assessment [5]. Its annotations and scoring target are specific
to diving. Here the movement occurrence is the unit of alignment, and the initial output is


                                                  2
an observation with supporting evidence. Temporal action segmentation addresses a related
problem: competing partitions can split a single action or merge two actions. Learned methods
such as MS-TCN offer a future candidate-generation comparison once sufficient in-domain
annotations are available [6]. The first experiment uses a fixed segmentation baseline and a
human-boundary comparison.
Lee and Jung [7] report an RGB-D dataset of individual Taekwondo techniques. Unit-technique
clips can support component-level analysis, while alignment and omission detection require
ordered routines and occurrence-level annotations. Huang and Zheng [8] release synchronized
frontal and lateral recordings for Taegeuk 1–8, accompanied by frame-aligned two-dimensional
pose estimates. These data can support ingestion, synchronized-view workflow checks and
exploratory alignment, within the academic and educational use described by the article, with
permission and use terms to be confirmed before reuse. The data article describes controlled
capture and estimates the landmarks with MediaPipe. The released joints alone cannot furnish
an adjudicated record of rule-relevant omissions or supply calibrated three-dimensional reference
measurements.
Choi and Heo [9] evaluate neural networks for classifying labeled Poomsae postures. Frame
classification supports recognizing posture categories, while omission and repetition depend on
a segment’s position in the full form. In a case study of Pyongwon, Arriola-Peztña et al. [10]
compare computer vision-based accuracy evaluation with judges’ assessments. Kim and Park
[11] analyze recognized Poomsae score sheets by scoring item and competition stage. Such score
summaries support analyzing scoring criteria separately, while providing limited information
about the correctness or visibility of a particular movement. Jeon et al. [12] examine judging
reliability in freestyle Poomsae. Their work motivates distinguishing agreement and repeatability
in study design, with neither their task nor their reliability estimates assumed to transfer to
recognized Poomsae. A systematic review by Hua et al. [13] distinguishes recognition and
movement measurement from the evidence required to support scores or rule-based deductions.
Taken together, prior work motivates a reference comparison and a separate, movement-level
assessment of what the system has localized and what the video can substantiate. The proposed
research tests those two capabilities directly.


3    Scope and intended applications

The initial setting is an offline review of individual recognized Poomsae performed by consenting
adults. The form identifier is supplied by the coach or session record. The first research form
is Taegeuk Il Jang. A second form such as Koryo is a follow-on study requiring a new expert
reference and a new validation set. The proposal preserves a distinction between movement
observation, educational feedback and official scoring. Manual reviewers retain decision authority,
and the initial system has no scoring or results write access.
Freestyle has a different technical and presentation framework [1, Arts. 9 and 15–16]. Para
Poomsae has a separate rulebook [14]. A future Para study would require co-design with Para
athletes and relevant officials, with references reflecting the applicable category and eligible
adaptations. The present formulation does not infer a sport class. If an event adopts a specific
interpretation or rule edition, reviewers must record that edition in the study protocol and
reference manifest.




                                                3
                    Table 1: Potential uses and the level of evidence required.
Use                         Proposed output                               Assessment scope
Sequence practice           Clip of a possible repeated, omitted,         Initial pilot focuses on extra and
                            or unexpected segment                         omitted segments.
Coaching movement           Aligned clips for a visible stance,           Coach verifies the observation and
review                      transition, or direction change               selects feedback.
Judge education             Shared cases with original video and          Initial reader study tests the effect
                            independent reviewer rationales               of AI suggestions.
Pair and team practice      Offset between corresponding                  Requires per-person tracking and
                            movement onsets                               separate validation.
Athlete progress            Trends in coach-confirmed                     Requires repeat-session data.
                            observations under comparable
                            capture conditions
Event video management      Read-only indexing by performance             Requires authorized exports and
                            ID, form, and court                           event reconciliation.


4     Form references and observed movement segments

Let f be a recognized form and r the reference edition, which records the applicable rulebook
and interpretation. Define

                         Tf,r = (q1 , . . . , qJ ),   qj = (j, κj , σj , ℓj , θj , Ej ).

Here κj denotes the technique or group of simultaneous actions, σj the stance, ℓj laterality,
θj the expected direction and Ej a set of expert-accepted examples. The index j identifies an
occurrence even if the same technique appears at multiple positions. The reference records
sources, training examples and permissible variation agreed by reviewers. Explicitly marked
disagreements stay in the annotation record. If reviewers accept alternate sequence structures,
each approved structure can be evaluated on its own ordered graph. The initial pilot uses a
fixed sequence.
A shared pose estimator yields time-stamped image landmarks. Candidate movement intervals
Ii = [si , ei ], i = 1, . . . , N , are ordered and non-overlapping in the initial formulation. For a
reproducible baseline, smooth visible joint-speed traces within contiguous tracked intervals,
propose boundaries at local minima of a pooled motion-energy trace with minimum spacing, and
retain the intervening intervals as candidates. Choose smoothing, spacing and prominence on
development data. Sustained low motion may be an intentional hold, and missed tracks break the
trace rather than count as low speed. Test the resulting segmentation against expert boundaries
and keep a human-boundary comparison to identify propagation of segmentation errors. We
distinguish apparent body orientation and laterality from motion in camera coordinates and
retain original timestamps for timing analyses. Per-view descriptors may include observable
joint angles and direction changes where justified by the view. Encode cyclic orientations with
sine and cosine components or use a wrapped angular residual so that crossing the angle origin
does not inflate the distance. A two-dimensional projection generally does not identify a unique
three-dimensional pose. In a Taegeuk Il Jang study, Fukushima et al. [15] compared joint
angles from calibrated multiview OpenPose triangulation with VICON and found that errors
differed across joint regions. This motivates verifying each cue’s measurement performance
under the planned acquisition setup. View fusion therefore operates on synchronized evidence
and comparable features, with 3D reconstruction requiring a separately calibrated acquisition
system.
Let xi ∈ Rd describe segment i, and Oi ⊆ {1, . . . , d} denote its observable feature indices. Pose-

                                                      4
model scores can help build a mask but require validation against manual visibility annotations.
They are not probabilities that a technique was correctly executed. Write zjk for expert exemplar
                                                  ref . The intersection is A             ref
k of occurrence j, with available coordinates Ojk                             ijk = Oi ∩ Ojk . Use
nonnegative weights wm , strictly positive scales am , and a bounded loss ρ(u) = min(|u|, c)
with c > 0. For exemplar pairs whose overlap meets a prespecified minimum and contains the
features needed for comparison, define

                                       m∈Aijk wm ρ((xim − zjkm )/am )
                                       P
                         dij = min                P                           .                (1)
                               k∈Kij                   m∈Aijk wm

The nonempty-overlap and weight conditions guarantee a positive denominator for every
k ∈ Kij . If this set is empty, use a prespecified finite unknown-match cost and mark the entry
as unsupported for assessment. It is useful to vary that cost in sensitivity analysis because a
very low or high default can change the inferred edit path. Fit scales, weights and thresholds
with development data only, and control exemplar counts or compare them explicitly because
the minimum in Eq. (1) tends to favor larger reference sets. The output is a dissimilarity, with
no interpretation as a deduction or calibrated probability.


4.1   Timing, visibility and comparable measurements

For camera v, let tv be a local video timestamp and let t = av tv + bv be its mapping to the
shared reference clock. A shared clock may make av = 1 appropriate. Otherwise, two or more
synchronization events at different times allow drift to be checked. Define the alignment residual
for check event h as rvh = av tvh +bv −tref
                                        h . Report absolute residuals and missing synchronization
events. Withhold a two-view decision when synchronization cannot be verified within the
preregistered tolerance for the movement criterion. Frame timestamps, synchronization residuals
and original clip windows are retained for review.
Use view-specific features and reference examples tagged by capture setup. Normalize image-
plane lengths by a prespecified scale measured from sufficiently tracked frames. Keep camera
direction and athlete laterality in separate fields. Where a scale estimate or left–right identity
is unreliable, drop only the affected features and record the reason. When comparing two views,
calculate per-view distances on the same candidate interval. One proposed fusion policy averages
the finite per-view costs over usable views with fixed, development-set weights, retaining which
views contributed to each comparison. A task can require a particular view or cue even if
the aligner can assign a finite cost from another view. This distinction is represented by the
separate evidence gate in Fig. 1.


5     Edit alignment and evidence sufficiency

5.1   Minimum-cost alignment

Construct a directed acyclic graph from s = (0, 0) to t = (N, J). The state (i, j) denotes
consumed observed segments and expected occurrences. A diagonal edge matches the next
segment to the next occurrence. An observation-only edge leaves a segment unmatched
(insertion), and a reference-only edge leaves an occurrence unmatched (deletion). With positive
gap costs λI , λD , the minimum forward cost is
                                             
                                              F (i − 1, j − 1) + dij ,
                                             
                                             
                            F (i, j) = min      F (i − 1, j) + λ ,
                                                               I          ,                    (2)
                                             
                                              F (i, j − 1) + λ
                                             
                                                                   D


                                                   5
with F (0, 0) = 0, F (i, 0) = iλI , F (0, j) = jλD . The recurrence is a movement-level instance of
global sequence alignment with gaps [16]. A gap represents a relation in the model. An extra
observation may be a split segment, and a reference gap may originate in a merged segment or
lost track. An out-of-order pair may appear as an insertion and a deletion. The model therefore
treats order changes as cases for review without asserting a dedicated transposition detector.


5.2   Alternative paths and exact edge support

For fixed features, template and gap costs, let C(π) be the sum of edge costs along path π, and
let
                        Πδ = {π : s ⇝ t, C(π) ≤ F (t) + δ},      δ ≥ 0.                      (3)
This is a set of plausible alignments under a specified cost and tolerance. The tolerance is in
cost units and is fitted with development data. It provides no nominal statistical coverage. Let
B(v) be the shortest cost from state v to t.
Proposition 1. An edge e = (u, v) is supported by at least one path in Πδ if and only if

                                 F (u) + c(e) + B(v) ≤ F (t) + δ.

Proof. Any path that visits e pays at least F (u) + c(e) + B(v). Conversely, concatenating
shortest prefix and suffix paths with e attains the bound. Topological order of the edit graph
makes this concatenation a path. The claimed condition is equivalent to its cost lying within
the specified tolerance.

A forward pass, a backward pass and one edge scan obtain the support of each edge in O(N J)
time and memory, excluding feature extraction and costs. For expected occurrence j, let Lj be
the labels projected from the supported edges that consume it, with label i for a match and
label ∅ for an unmatched occurrence. A singleton {i} establishes stable correspondence relative
to Πδ . A singleton {∅} establishes that the model always leaves the occurrence unmatched.
Sets combining different observed indices indicate localization uncertainty, and sets combining
an index and ∅ indicate uncertainty about the existence of a match. Joint claims require a
constrained path query because individually supported edges may occur on different paths. For
a binary event predicate P implemented by a small state machine on the edit graph, it holds on
every admissible path if the minimum cost of any path violating P exceeds F (t) + δ.
When multiple views or expert-vetted variants are plausible, Πδ can be computed separately for
each explicitly defined scenario. An assessment can then require the same conclusion across
scenarios judged applicable, with the tolerance interpreted relative to each scenario’s optimum.
The primary experiment assesses a fixed policy and uses a prespecified sensitivity analysis to
vary the mask, unknown cost, segmentation and gap costs. An omitted source or unavailable
view remains visible in the audit record.


5.3   Sensitivity to tolerance and cost uncertainty

Define the slack of an edge as

                               m(e) = F (u) + c(e) + B(v) − F (t).                              (4)

The slack is nonnegative and gives the minimum tolerance required to admit the edge. If δ1 ≤ δ2 ,
then Πδ1 ⊆ Πδ2 . With the gate and the map from paths to labels held fixed, a singleton label set
can grow as tolerance increases, and a larger set cannot become a singleton. Coverage therefore
cannot increase as a function of δ on fixed opportunities under this policy. The empirical error

                                                6
rate among issued assessments can increase or decrease because the cases removed may differ in
difficulty.

Proposition 2. Suppose the graph is fixed and the cost of each edge changes by at most ε. For
any edge e, the perturbed slack m′ (e) satisfies

                                     |m′ (e) − m(e)| ≤ 2(N + J)ε.

Proof. Every edge consumes at least one index, so any complete path has at most L = N + J
edges. Its cost changes by at most Lε. Both the minimum over all paths and the minimum
over paths through e can therefore change by at most Lε, since the sets of paths are fixed.
Subtracting the two minima gives the bound.

For fixed δ, an edge with m(e) < δ − 2Lε is guaranteed to remain supported. An edge with
m(e) > δ + 2Lε is guaranteed to remain excluded. Edges between these two limits require
further analysis. The inequality bounds sensitivity to a specified cost perturbation. It does not
quantify the probability of error or cover changes to the graph caused by candidate segmentation,
and it does not replace a visibility check when a camera becomes unavailable.


5.4   Selective assessment

For a task-specific opportunity u, evaluate adequate visual evidence G(u) ∈ {0, 1}, and let
H(u) be the set of propositions projected from plausible paths for that opportunity, using a
predefined label vocabulary Yu . Define
                                 (
                                 y,    G(u) = 1 and H(u) = {y},     y ∈ Yu ,
                       yb(u) =                                                                  (5)
                                 ⊥,    otherwise.

A reference gap can yield a possible omission only when its interval and bracketing movements are
identifiable, the relevant motion is observable through the interval, and tracking or segmentation
failure is not a plausible explanation under the prespecified gate. Near the start or end of a
routine, use a verified recording boundary as an anchor only if the footage includes the complete
relevant interval. A possible extra segment also requires corroborating sequence context. An
abstention records whether the problem is visibility, missing anchors, segmentation or alignment
ambiguity, or an unavailable input. This use of rejection motivates evaluation with risk and
coverage together [17]. It transfers no guarantee from that work.


5.5   Symbolic analysis of a repeated segment

Consider the synthetic reference A, B, C and observation A, B1 , B2 , C, where B1 and B2 have
the same movement descriptor but distinct timestamps. Let identical labels cost zero, other
matches cost three, and each gap cost one. With δ = 0, the optimum cost is one. The
observations can be reconciled by inserting either B1 or B2 , and both routes are optimal. The
two observed segments can be shown together for review if the video supports the interval.
The alignment cannot establish which B to label as extra. The support test returns both
insertion locations. A constrained query verifies that every minimum-cost path inserts exactly
one segment within that pair. A visually obscured turn is a different failure: even agreement
among optimal paths cannot make its stance assessable. These examples illustrate the decision
logic without estimating performance on athletes or videos.
The localization ambiguity in Fig. 2 persists for all nonnegative tolerances. A stronger conclusion,
that every admissible path leaves exactly one of the two B segments unmatched and has no

                                                  7
                                                       Insert B1      Insert B2
                                           3 C


        Consumed reference occurrences j
                                                                                                             Finish



                                           2 B




                                           1 A



                                                     Start
                                             0

                                                 0                 1 A              2 B1              3 B2       4 C
                                                                         Consumed observed segments i


Figure 2: Two minimum-cost paths in the symbolic example. Horizontal edges consume an
observed segment without matching it to a reference occurrence. A diagonal edge consumes one
of each. The paths agree about the affected pair but identify different segments as unmatched.
Only the optimal edges are highlighted.


deletion, holds only within a specific tolerance range. To see this, let a mismatched diagonal
have cost µ > 0, and write λI , λD > 0 for the two gap costs. If there are d deletions, the path
must have d + 1 insertions because the observation has one more segment than the reference.
Hence F (t) = λI and a path with a deletion has excess cost at least λI + λD . This bound is
attained by replacing one zero-cost diagonal in an optimal path with a deletion and an insertion.
A deletion-free path can insert outside the B pair only by leaving BBC or ABB to match
against ABC. Either case requires exactly one mismatch, at an excess cost of µ. Consequently,
the stronger conclusion holds when

                                                                    0 ≤ δ < min{µ, λI + λD }.                          (6)

Equality admits a counterexample. In the plotted example (µ, λI , λD ) = (3, 1, 1). At δ = 0
there are two admissible paths using six distinct edges. At δ = 2 there are 15 admissible paths
using 23 distinct edges. Figure 3 reports the complete sweep over the distinct integer tolerances.
The fully admitted graph contains 129 paths. These counts describe the symbolic graph only.




                                                                                  8
                             (a) Full alignments                                                  (b) Individual edit edges


                       120                                                                   40




                                                                           Supported edges
    Admissible paths




                        90                                                                   30



                        60                                                                   20



                        30                                                                   10



                         0                                                                    0
                             0   1      2    3   4    5    6   7   8                              0   1      2    3   4    5    6   7   8
                                     Tolerance above optimum δ                                            Tolerance above optimum δ


Figure 3: Exact tolerance sweep for the symbolic example. The dashed line marks the first
tolerance admitting an alignment with a deletion. To its left, every admissible path leaves one
segment in the repeated pair unmatched. The two panels distinguish whole-path ambiguity
from the number of edges that can appear in at least one such path.


6                      Proposed empirical tests

6.1                     Reference annotation and data splits

Develop a form manifest with qualified judges and coaches. Define observable labels, occurrence
anchors, allowed variants, reasons for an uncertain decision, and clip provenance. Figure 4
shows how the panel records support the technical comparison and reader study. Collect
consented adult practice routines with fixed frontal and lateral cameras, both showing the feet
and the full body. Verify time offsets and residual synchronization errors before comparing
measurements across views. Preserve raw timestamps in seconds and report onset and offset
errors in milliseconds. Collect ordinary routines for the principal evaluation and intentionally
difficult cases for a separate stress test. Enriched omissions, occlusions, and repetitions in the
stress test do not estimate their competition prevalence.
Two or more qualified annotators independently mark movement identity, start and end,
event type, visibility, and rationale before seeing model output. Retain the initial labels. An
adjudicator or panel may resolve disagreements with documented reasons, with a separate
uncertain disposition for unresolved cases. Record when adjudication uses a better view than the
system. If adjudicators have no evidence for an underlying event, report the item as unresolved
and retain it for evaluating the system’s handling of uncertainty. Use a physically observable,
independently reviewed trace as the movement reference where one is available. A judge’s
unexplained total score is unsuitable as an occurrence-level reference.
Group all views and attempts from an athlete in one partition. Keep development, tolerance
selection and held-out evaluation disjoint. Freeze the pose estimator, candidate segmentation,
versioned examples and thresholds before the held-out evaluation. Where practical, hold out an
entire venue and report venue-specific results, including deviations in camera angle, lighting,
uniform and visibility. Record participant and event counts by split and report sparse cases
explicitly. The public Taegeuk dataset has a versioned repository record [18]. It can support
exploratory work within the scope described by the data authors. It should be treated as
development data if it informs choices.



                                                                       9
      Practice recordings                Technical comparison
         Same performance                    One view versus two
       Front and lateral views              Compare paired outputs
                                                                                     Reader study
                                                                                 Video alone versus AI cues
                                                                                 Randomized case allocation
      Independent panel                     Locked reference
   Movement labels and reasons                Adjudicated events
     View adequacy by task                 Unresolved cases retained




Figure 4: Proposed validation data flow. The independent panel supplies the common event
reference and per-view adequacy labels. The technical comparison pairs camera configurations
on the same performance. The reader comparison allocates cases across conditions without
repeat exposure for a given reader. The locked reference is used only to assess their responses.


6.2    Unit of annotation and review record

Record an occurrence identifier even when it is normal or insufficiently observed. For possible
extras, define opportunities using prespecified intervals between reference anchors. Annotators
may use all authorized views to establish the best available reference event label. They then
assess whether the specific test view supports that label on its own. This yields a distinction
between event validity and evidence sufficiency. If independent annotators disagree about
timing, preserve the individual intervals as well as the adjudicated interval, and state the rule
for tolerance-based comparison.

                   Table 2: Proposed fields in the annotation and review record.
Record group                 Required fields                           Purpose
Reference                    Form, edition, occurrence or interval     Reconstruct the comparison unit.
                             identifier
Observation                  Source clip, view, timestamps, visible    Verify what the review system could
                             landmarks and anchors                     observe.
Disposition                  Candidate label or abstention,            Check whether the finding follows
                             rationale, evidence window                from the supplied video.
Human review                 Independent labels, adjudication          Preserve disagreement and trace a
                             status and reason, adjudicated            final label to evidence.
                             interval


Set metrics before viewing held-out labels. Include correct movements when defining the
opportunities for selective assessment. Log system output for low-visibility footage even when
no event label can be established. In that stratum, report the proportion of cases receiving a
definite assertion despite the expert adequacy label. This is a measure of unsupported assertion.
It is distinct from event error, which requires a reference event label.


6.3    Comparators and outcomes

Start by comparing a single-exemplar constrained DTW implementation, a movement edit
aligner that returns its minimum-cost path, and the proposed multi-exemplar selective procedure.
For the primary single-best-path comparison, hold the reference examples, pose inputs and

                                                      10
visibility rules fixed, and change only whether the decision uses the best path or the set of
admissible paths. Apply the evidence gate to both conditions. Use separate gate-on and
gate-off analyses to estimate the effect of the gate. Use shared detections and segmentation
where they are compatible. Report end-to-end accuracy separately from an analysis using
human-verified boundaries. Compare one view against two on the same performance and
include an ablation of the visibility gate and the plausible-path tolerance. Ordinary DTW yields
temporal correspondence. For any event-level comparison, prespecify how its path is converted
to extra and omitted segment candidates, and otherwise compare its alignment outcomes.
For detection metrics, match predicted and adjudicated events one to one, using event type and
a preregistered temporal tolerance. Use an occurrence ID and its anchored neighborhood for
omissions. Define false alerts per routine, per-class precision and recall, and onset and offset
error quantiles for matched events. Any unreported labeled event, including an abstention,
is a miss for end-to-end recall. Report that recall alongside conditional error among issued
assessments. For a matched-coverage baseline, vary a predefined scalar quality threshold on
the single-path output, using the same visibility features and development split. Report the
observed test coverage of each operating point. For a fixed, model-independent set U of evaluable
decision opportunities with reference labels yu , define

                                   bu ̸= ⊥}                      bu ̸= ⊥, ybu ̸= yu }
                           P                              P
                             u∈U 1{y                       u∈U 1{y
               \ =
              Coverage                         ,   Risk
                                                   d =                                  .      (7)
                                  |U|                                bu ̸= ⊥}
                                                              P
                                                               u∈U 1{y

Risk is undefined at zero coverage, and coverage is undefined if the eligible set is empty. For
unresolved reference labels, report the count and distribution of system decisions separately.
Define the evaluation strata and denominators before unblinding. Report risk–coverage curves
over decision settings and error rates by visibility stratum. For the paired camera contrast, fix
the underlying opportunity set across views. At held-out opportunity u, denote issuance in the
                                          (2)        (1)
two-view and single-view conditions by Au and Au , respectively. The difference in coverage is
                                                1 X (2)
                                                       Au − A(1)
                                                                 
                                ∆ coverage =                 u .                               (8)
                                b
                                               |U| u∈U

Report this difference with both risk estimates and counts of discordant issuance, since identical
aggregate coverage can hide different coverage by case. Resample whole athletes with all their
cases and view conditions intact. Use athlete-clustered paired resampling to estimate intervals
when enough independent athletes are available. Summarize venue effects descriptively if there
are too few venues for inference. Set sample sizes and acceptance thresholds before testing using
the desired uncertainty on event-level estimates and an independent recruitment feasibility
check.


6.4   Judge reader study

Compare ordinary video review with the same video interface plus the AI-generated clip cues
and reasons for abstention. Independent adjudicators define the reference before the study.
Randomize and counterbalance condition assignment across qualified readers and case sets.
Each reader sees each case only once. Each case is assessed in both conditions across readers.
Hide the reference from readers and blind assessment of written rationales to study condition
where feasible. Preserve raw responses and exposure to any erroneous suggestions.
The primary endpoint is the proportion of all assigned reader–case decisions meeting a pre-
specified rubric for reference-supported observations and reasons. On cases the panel marks
as insufficient, the rubric requires recognition of the missing evidence. An unsubmitted re-
sponse counts as unsuccessful and is also reported separately. Secondary outcomes include time


                                                   11
from case presentation to finalized response, rate of appropriately unresolved decisions, and
acceptance of incorrect cues. Use a crossed reader and case analysis that accounts for repeated
performances from the same athlete where applicable. Agreement may rise because readers
share a cue, so agreement alone cannot establish correctness. Experimental work on AI decision
aids in other domains motivates measuring whether reviewers accept incorrect suggestions [19].
If a follow-on study asks readers for an initial judgment before revealing the cue, analyze it as a
separate interface intervention because the extra step can change review time and deliberation.
An immediate improvement in case review would support a decision-aid claim. Demonstrating
learning requires a separate follow-up on new clips without the aid.


7     Discussion

7.1   Limitations and governance

The proposed gate relies on visibility and segmentation definitions that may differ across staff,
forms and views. A common pose estimator can fail in both cameras for similar reasons. Camera
checks and abstention may reduce coverage, especially in groups or conditions less represented
by the development data. Record and inspect such differences before considering a new setting.
A stable alignment reflects the chosen cost and reference examples. Expert review, independent
annotations and sensitivity analysis remain necessary to assess its relevance.
Before data collection, document ethics review where applicable, informed consent, recording
and reuse permissions, retention limits and access roles. Keep the reference edition, model
identifier, timestamps, video provenance, overlays and reviewer rationale in the trace. Provide
a way to correct an erroneous cue and retain the history. The pilot serves coaching and judge
education. Official scoring, athlete classification and disciplinary decisions remain outside the
evaluation.


7.2   Conclusion

Recognized Poomsae offers a prescribed sequence that can make AI-assisted video review
testable at the movement level. Explicit edit operations expose possible gaps, and alternative
alignment paths show when a specific attribution depends on the selected path. The evidence
test prevents an apparently stable alignment from standing in for a usable view. The next
empirical question is whether this combination yields accurate movement-level observations
from video and improves review under controlled testing with coaches and judges.


Data and code availability

No participant recordings were collected or analyzed for this paper. The worked example and
tolerance plots use abstract symbols and specified edit costs. The workflow and validation
figures diagram the proposed method and study design. The data article and repository record
describe the public dataset. Researchers should confirm allowable reuse with the data provider
before using the recordings. The accompanying source package includes a deterministic check
of the worked example, the edge-support calculation, and the threshold in Eq. (6), as well as
the source for all figures.




                                                12
Acknowledgments

Thanks to GM Ramin Ray, Sport Director of Austrian Taekwondo Federation for his advice
and corporations.




                                         13
References
 [1] World Taekwondo. Poomsae competition rules and interpretation, 2024. In force as of 30 September 2024.
     Rulebook PDF.
 [2] World Taekwondo. World taekwondo recognized poomsae handbook, 2026. Version 1.0, July 2026. Copy
     hosted by Taekwondo Bond Nederland. Handbook PDF.
 [3] Thi Thuy Hoang and Heejune Ahn. An evaluation method of taekwondo poomsae performance. Journal of
     Information and Communication Convergence Engineering, 21(4):337–345, 2023. doi:
     10.56977/jicce.2023.21.4.337.
 [4] Hiroaki Sakoe and Seibi Chiba. Dynamic programming algorithm optimization for spoken word recognition.
     IEEE Transactions on Acoustics, Speech, and Signal Processing, 26(1):43–49, 1978. doi:
     10.1109/TASSP.1978.1163055.
 [5] Jinglin Xu, Yongming Rao, Xumin Yu, Guangyi Chen, Jie Zhou, and Jiwen Lu. FineDiving: A fine-grained
     dataset for procedure-aware action quality assessment. In Proceedings of the IEEE/CVF Conference on
     Computer Vision and Pattern Recognition, pages 2949–2958, 2022. CVF proceedings.
 [6] Yazan Abu Farha and Jürgen Gall. MS-TCN: Multi-stage temporal convolutional network for action
     segmentation. In Proceedings of the IEEE/CVF Conference on Computer Vision and Pattern Recognition,
     pages 3575–3584, 2019. CVF proceedings.
 [7] Jinkue Lee and Hoeryong Jung. TUHAD: Taekwondo unit technique human action dataset with key
     frame-based CNN action recognition. Sensors, 20(17):4871, 2020. doi: 10.3390/s20174871.
 [8] Chien-Chung Huang and Qing-Wei Zheng. A dual-view videos and two-dimensional pose annotation dataset
     of taekwondo poomsae (Taegeuk 1–8) for human motion analysis. Data in Brief, 69:113324, 2026. doi:
     10.1016/j.dib.2026.113324.
 [9] Taeseok Choi and Seoyoon Heo. Towards automated taekwondo poomsae scoring: Evaluating modern
     neural network techniques. Journal of International Academy of Physical Therapy Research, 16(1):
     3401–3409, 2025. doi: 10.20540/JIAPTR.2025.16.1.3401.
[10] Heriberto Arriola-Peztña, Jorge-Ernesto González-Diaz, Yara-Anahí Jiménez-Nieto, Adolfo
     Rodríguez-Parada, Martin Mancilla-Gómez, and Gabriel Rodríguez-Vásquez. Computer vision applied to
     sports: A case study for evaluating the accuracy of poomsae Pyongwon. In Jezreel Mejía, Mirna Muñoz,
     Alvaro Rocha, Fernando Matos, Francisco Javier Espinosa-Faller, and Joel Antonio Trejo-Sanchez, editors,
     New Challenges in Software Engineering, volume 1209 of Studies in Computational Intelligence, pages
     469–485. Springer, Cham, 2025. doi: 10.1007/978-3-031-90310-6_29.
[11] Hyeong-Ju Kim and Ju-Sik Park. Analysis of scoring differences by scoring item according to the
     competition stage of taekwondo’s official poomsae. Journal of Coaching Development, 28(3):224–231, 2026.
     Korean Citation Index record.
[12] Min-Woo Jeon, Hong-Suk Kim, Ji-Yong Park, and Hye-Soo Cho. Revisiting judging reliability in taekwondo
     freestyle poomsae: implications for AI-supported evaluation. Frontiers in Psychology, 17:1881296, 2026. doi:
     10.3389/fpsyg.2026.1881296.
[13] Junyi Hua, Yiwen Chen, Chaosheng Tang, Jiani Ye, Dinghuang Zhu, and Shengming Yu. A systematic
     review of validation evidence for movement sensing and rule-based scoring in taekwondo poomsae. Sensors,
     26(23):7420, 2026. doi: 10.3390/s26237420.
[14] World Taekwondo. World Para taekwondo poomsae competition rules, 2024. In force as of 30 September
     2024. Rulebook PDF.
[15] Takashi Fukushima, Klaus Haggenmueller, and Martin Lames. Validity of OpenPose key point recognition
     and performance analysis in taekwondo. In Proceedings of the 14th International Symposium on Computer
     Science in Sport, volume 209 of Lecture Notes in Data Engineering and Communication Technologies, pages
     68–76. Springer Nature Singapore, 2024. doi: 10.1007/978-981-97-2898-5_8.
[16] Saul B. Needleman and Christian D. Wunsch. A general method applicable to the search for similarities in
     the amino acid sequence of two proteins. Journal of Molecular Biology, 48(3):443–453, 1970. doi:
     10.1016/0022-2836(70)90057-4.
[17] Yonatan Geifman and Ran El-Yaniv. Selective classification for deep neural networks. In Advances in
     Neural Information Processing Systems, volume 30, 2017. Proceedings.
[18] QingWei Zheng. Taekwondo poomsae (8 forms): Front and side videos with 12-keypoint pose annotations
     (MediaPipe), 2025. Mendeley Data, version 1. Dataset DOI: 10.17632/bjy7vr4xkt.1.
[19] Zana Buçinca, Maja Barbara Malaya, and Krzysztof Z. Gajos. To trust or to think: Cognitive forcing
     functions can reduce overreliance on AI in AI-assisted decision-making. Proceedings of the ACM on
     Human-Computer Interaction, 5(CSCW1), 2021. doi: 10.1145/3449287.




                                                      14
