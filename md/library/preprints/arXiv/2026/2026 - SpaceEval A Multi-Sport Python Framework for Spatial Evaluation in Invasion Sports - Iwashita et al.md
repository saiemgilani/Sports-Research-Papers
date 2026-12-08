<!-- source: library/preprints/arXiv/2026/2026 - SpaceEval A Multi-Sport Python Framework for Spatial Evaluation in Invasion Sports - Iwashita et al.pdf -->
<!-- item: https://arxiv.org/abs/2603.06585 -->
<!-- authors: Shunsuke Iwashita, Titouan Jeannot, Braden Eberhard, Jacob Miller, Rikako Kono, Calvin Yeung, Keisuke Fujii -->
<!-- machine conversion from the stored PDF via pdftotext, 2026-12-08; equations, tables and figures are NOT preserved - consult the PDF for those -->

# SpaceEval: A Multi-Sport Python Framework for Spatial Evaluation in Invasion Sports

                                        IJABC: International Journal of Activity and Behavior Computing                   1




                                              SpaceEval: A Multi-Sport Python
                                             Framework for Spatial Evaluation in
                                                      Invasion Sports
arXiv:2603.06585v2 [cs.HC] 6 Dec 2026




                                            Shunsuke Iwashita1 , Titouan Jeannot2 , Braden Eberhard3 ,
                                         Jacob Miller4 , Rikako Kono1 , Calvin Yeung1 , and Keisuke Fujii1,∗
                                                                       1
                                                                           Nagoya University, Nagoya, Japan
                                                                2
                                                                    Aix-Marseille Université, Marseille, France
                                             3
                                                 The Wharton School, University of Pennsylvania, Philadelphia, PA, USA
                                                                                 4
                                                                                     Shown Space, USA
                                                           ∗
                                                               Corresponding author fujii@i.nagoya-u.ac.jp
                                                                ORCID: Keisuke Fujii 0000-0001-5487-4297



                                                                                       Abstract
                                                 Spatial decision-making is central to invasion sports, as players con-
                                             tinuously create, occupy, and contest space through coordinated multi-
                                             agent behavior. However, computational methods for evaluating such
                                             behavior are often tightly coupled to a particular sport, data provider,
                                             or set of modeling assumptions, which limits reproducibility and reuse
                                             across datasets. We present SpaceEval, an open-source Python frame-
                                             work that separates data standardization from sport-specific spatial mod-
                                             eling. SpaceEval converts heterogeneous tracking and event data into a
                                             common representation and provides a shared interface for applying spa-
                                             tial evaluation models while retaining sport-dependent assumptions about
                                             movement, interactions, and game context. We demonstrate the frame-
                                             work in Ultimate Frisbee and soccer using representative models with
                                             different formulations of spatial control and player movement. Basket-
                                             ball provides the source domain for BIMOS. The case studies show that
                                             the same analysis pipeline can be applied to heterogeneous spatiotempo-
                                             ral observations while making explicit how data availability and modeling
                                             assumptions affect the resulting evaluations. We additionally introduce
                                             UFATrack, a synchronized tracking and event dataset for Ultimate Fris-
                                             bee, as a diagnostic case study for the framework. Rather than assuming
                                             that spatial behavior is identical across sports, SpaceEval provides a re-
                                             producible infrastructure for representing, implementing, and comparing
                                             sport-aware spatial analyses under a common computational interface.
                                        Keywords: space evaluation; tracking data; invasion sports




                                        SpaceEval: Multi-Sport Spatial Evaluation
IJABC: International Journal of Activity and Behavior Computing                            2


1     Introduction
Possession-based invasion sports such as Ultimate Frisbee (hereafter Ultimate),
basketball, and soccer share a tactical principle: teams create scoring oppor-
tunities by opening space and using it before the defense recovers [9]. From
an activity and behavior computing perspective, these sports offer structured
multi-agent testbeds in which spatial behavior—where agents move, how they
coordinate, and how they respond to others—can be represented and evaluated
from heterogeneous spatiotemporal observations. Tracking data make this mea-
surable, but most spatial evaluation methods remain tied to one sport, event
vocabulary, provider format, or set of motion assumptions [25, 14, 12]. This
fragmentation limits reproducible implementation and makes it difficult to dis-
tinguish failures caused by data conversion from those caused by an unsuitable
sport model.
    In this paper, we introduce SpaceEval, a multi-sport Python framework for
spatial evaluation in invasion sports. The framework builds on OpenSTARLab
[34], an open-source environment for spatiotemporal agent-data analysis, and
extends it in two directions. First, a new Space Data Module in the OpenSTAR-
Lab preprocessing package converts heterogeneous tracking and event data into
a documented common space-data contract with standardized match metadata,
metric field coordinates, temporal indices, player identities, and ball/disc coor-
dinates. Second, the SpaceEval Python package evaluates sport-aware spatial
models through a shared interface for batch processing and visualization. The
current implementation includes Off-Ball Scoring Opportunity (OBSO) [25],
a soccer model that combines transition, control, and scoring probabilities;
Counterfactual-Ready Space Value (CRSV), an Ultimate model for evaluat-
ing reachable space and off-ball initiation timing [12]; and Ball Intercept and
Movement for Off-ball Scoring (BIMOS) [14], a basketball-derived model that
accounts for delivery paths and interception risk. Figure 1 summarizes this
workflow1 .
    The purpose of the common layer is not to imply that the objectives, rules,
physics, or scoring frequencies of different sports are interchangeable. Its prac-
tical value is narrower and testable: the same ingestion, coordinate checks,
batch execution, output structure, and visualization routines can be reused,
while sport-specific assumptions remain visible and replaceable. This separa-
tion supports reproducible implementation, controlled transfer tests, and clearer
diagnosis of why a model succeeds or fails in a new domain.
    Specifically, this paper makes three contributions. First, it defines and doc-
uments a common space-data contract and preprocessing workflow that make
heterogeneous invasion-sport data callable through the same spatial-evaluation
API; the main fields and retained sport-specific extensions are summarized in
Section 3, with field summaries in Appendix B.2. Second, it implements a shared
SpaceEval package that exposes model-specific assumptions, such as Ultimate
disc-throwing constraints [13, 12] and BIMOS delivery-path assumptions [14],
   1 Preprocessing Package: https://github.com/open-starlab/PreProcessing; SpaceEval Package:
https://github.com/open-starlab/spaceEval.



SpaceEval: Multi-Sport Spatial Evaluation
IJABC: International Journal of Activity and Behavior Computing                     3




     Figure 1: Overview of SpaceEval. Heterogeneous tracking and event data are
    converted to a common analysis-ready contract, after which sport-aware models
    produce model-specific spatial maps and summaries through a shared execution
                                      interface.


instead of hiding them behind a nominally universal model. Third, it demon-
strates the framework through two bounded case studies: CRSV-based tim-
ing analysis on UFATrack, a newly constructed dataset of 20 possessions from
one quarter of a professional Ultimate Frisbee Association (UFA) match, and a
World Cup 2022 soccer evaluation comparing BIMOS and OBSO. The empirical
goal is not to claim sport-general model superiority, but to show how a shared
infrastructure can support auditable experiments under explicit data and model
limitations.


2      Related Work
Off-ball performance is commonly studied through spatial metrics such as domi-
nant regions, pitch control, and opportunity value. Early work used Voronoi ge-
ometry and minimum-arrival-time ideas to quantify space and teamwork [28, 10];
later methods added player-specific kinematics and space weighting [3, 18, 19].
Probabilistic formulations such as OBSO estimate off-ball scoring opportuni-
ties in soccer [25], while related work quantifies space creation among attackers
and defenders [6]. Further extensions model defensive positioning, transition
value, and shot-taking in soccer [29, 30, 33, 20], and cutting or off-ball scoring
in basketball [16, 27, 14].
    Reproducibility across sports and data providers has been addressed at sev-
eral complementary layers. Biermann et al. proposed a unified event taxonomy


SpaceEval: Multi-Sport Spatial Evaluation
IJABC: International Journal of Activity and Behavior Computing                  4


and multimodal dataset for invasion games [2], showing that shared semantic
structure can be useful without erasing sport-specific events. For football, the
Common Data Format (CDF) defines a standardized representation for match
data across providers [1]. SpaceEval does not replace these broader event ontolo-
gies or claim a complete provider-neutral match-data standard. It instead tar-
gets the narrower analysis layer required by spatial models: metric coordinates,
synchronized player and ball/disc states, links to events, explicit availability
of velocity, and a common output interface. Thus, CDF-like interchange stan-
dards, cross-sport event taxonomies, and SpaceEval’s model-execution contract
are complementary rather than competing contributions.
    Despite progress in individual models, spatial methods are rarely executable
on a new dataset without sport- and provider-specific redesign. Field geometry,
player counts, ball movement, event vocabularies, sampling rates, and observ-
able state differ; a plausible soccer-pass model can be inappropriate for a bas-
ketball drive or an Ultimate cut. We therefore focus on the boundary between
shared engineering structure and sport-specific scientific assumptions. The goal
is not a universally correct model, but a common representation and evaluation
pipeline that makes those differences explicit and testable rather than silently
hard-coded.
    Ultimate is a useful focal sport because it shares invasion-sport structure
with basketball and soccer while making initiation timing especially consequen-
tial: players cannot dribble, the thrower is stationary after a catch, and the disc
must be released before the stall count. Existing Ultimate analytics relies mainly
on event logs, state-transition models, or field-value models [31, 32, 15, 11, 5].
Continuous trajectory-based analysis of off-ball initiation remains limited, al-
though recent work adapts pitch-control ideas to Ultimate and evaluates timing
through temporal counterfactuals [13, 12]. These properties make Ultimate a
useful diagnostic testbed for asking whether a shared platform can quantify
where space is available and when it becomes exploitable. Appendices A.1
and A.2 provide longer background and rule-level details. A comparison with
related open-source tools [22, 23, 21, 24] is provided in Appendix A.3.


3    Methods
Our framework consists of two software contributions. First, we add a Space
Data Module to the OpenSTARLab preprocessing package, which converts het-
erogeneous tracking and event data into a common analysis contract. Second,
we implement the SpaceEval Python package, which takes this contract as input
and evaluates sport-aware spatial models through a shared interface for batch
processing and visualization. Table 1 makes the boundary explicit: SpaceEval
standardizes the fields and software calls needed for spatial analysis, while re-
taining provider- and sport-specific semantics, rules, and physical assumptions.
Appendices B.1–B.3 give the preprocessing pipeline and field summaries, and
Appendix B.4 describes the model interface.
    We use three model families. Let R denote the finite grid of candidate field


SpaceEval: Multi-Sport Spatial Evaluation
IJABC: International Journal of Activity and Behavior Computing                                    5


  Table 1: Common SpaceEval contract and intentionally retained sport/provider
                                specificity.

Layer             Shared representation or interface           Retained specificity
Match     meta-   Match/team identifiers, period and           Rules, field geometry, player count,
data              time, metric field dimensions, at-           competition metadata
                  tacking direction
Tracking state    Player identifier/team, (x, y) posi-         Sampling rate, visible-player cover-
                  tion, ball/disc position, frame/time         age, coordinate source, measured or
                  index, availability flags                    estimated velocity
Events            Start/end time or frame, acting/re-          Provider vocabulary, event seman-
                  ceiving player, team, locations, type        tics, possession rules, sport-specific
                  and subtype fields                           actions
Models     and    Batch call, spatial grid, map                Motion and delivery physics, param-
outputs           and play-level summary, parameter            eters, target outcome, interpretation
                  metadata                                     and calibration



locations. OBSO typically estimates scoring probability from off-ball locations
by combining score, transition, and pitch-control models [25]:
                       X
           P (G | D) =     P (Gr | Cr , Tr , D)P (Cr | Tr , D)P (Tr | D),   (1)
                           r∈R

where D is the game state, Tr a transition to r, Cr attacking control there, and
Gr scoring from that location. Equation 1 is the soccer baseline; Appendix C.1
gives the control formulation called Potential Pitch Control Field (PPCF) [25].
    For Ultimate, we use CRSV (Counterfactual-Ready Space Value), which
evaluates usable space under reachability and game constraints so that tem-
porally shifted off-ball runs can be compared within the same context [12].
Building on Ultimate pitch control, the weighted PPCF for receiver j is

                  wUPPCFj (t, r) = UPPCFj (t, r)wd (t, r)ws (t, r),                              (2)

where wd penalizes throw distance and ws accounts for marker obstruction. Let
Ωj (t) be the simultaneous-arrival region where receiver j and the disc can meet
under the motion and throw model. The frame value and timing-shifted scenario
value are
                                    1     X
                    Vframe (t) =             wUPPCFj (t, r),                 (3)
                                 |Ωj (t)|
                                                r∈Ωj (t)
                                             w
                         (ξ)               1 X          (ξ)
                      Vscenario = max                 Vframe (t + k),                            (4)
                                      t    w
                                                k=1

                                                                         (ξ)
where ξ advances or delays the receiver’s initiation time, Vframe is the frame value
recomputed for that timing-shifted scenario, and w is the averaging-window
length in frames. Timing effectiveness is
                                          (0)                   (ξ)
                           Vtiming = Vscenario − max Vscenario .                                 (5)
                                                        ξ̸=0


SpaceEval: Multi-Sport Spatial Evaluation
IJABC: International Journal of Activity and Behavior Computing                  6


A positive value indicates that observed initiation outperformed all tested coun-
terfactual shifts. The same temporal shift ξ is applied to the target receiver and
the defender nearest to that receiver at the observed initiation frame t0 , while
all remaining players and the disc retain their observed trajectories. Appen-
dices C.2 and C.3 provide the details of CRSV and the counterfactual motion
model.
    For the controlled transfer test, we use BIMOS, originally developed for
basketball off-ball scoring prediction [14]. BIMOS replaces OBSO’s static-target
control view with a delivery-path view:
                             X
                P (G | D) =      P (Gr | Cr , Tr , D)P (Cr ∩ Tr | D).           (6)
                            r∈R

The second term is the Potential Ball Control Field (PBCF), which evaluates
whether the attacking team can deliver and control the ball along the evolving
path, not only at a fixed target. This matters in congested scenes, where a
defender may intercept the ball before either team reaches the nominal target.
Appendix C.4 gives the implementation details.
    For Ultimate, we summarize observed receiver runs and compare timing only
when all 21 offsets have complete one-second windows. The high-wUPPCF
area ratio is a separate frame-level diagnostic. Appendix D.1 defines the anal-
ysis units and metrics; Appendix B.6 documents implementation and eligibility
checks. We use 2022 World Cup data from PFF FC (continuous tracking and
events) and StatsBomb (events and 360 player-position snapshots). For soc-
cer, we report next-match-goal correlations and shot log loss from uncalibrated
scores, with separate PFF velocity conditions and StatsBomb snapshot analysis
(Appendices D.1 and D.4).


4    Datasets
UFATrack is derived from the second quarter of an official UFA (Ultimate Fris-
bee Association) match between the Oakland Spiders and the Salt Lake Shred
on June 27, 2025, as illustrated in Figure 2. It contains 20 possession sequences
and about 9.5 minutes of effective play, excluding pulls and offense–defense tran-
sitions. Tracking is provided at 10 fps for all 14 on-field players and the disc
on a 109.73 m × 48.77 m field. The disc position is obtained from the annotated
holder and linearly interpolated during non-possession intervals. Coordinate
generation and alignment included manual checking during dataset construc-
tion. These checks support the use of the released coordinates for this anal-
ysis; they do not turn interpolated disc positions into direct observations of
in-flight disc motion. Synchronizing broadcast video, player tracks, and events
is resource-intensive; the second quarter was annotated because it contains both
scoring and turnover sequences and a marked change in score context, making
it useful for a diagnostic check of the pipeline. It was not selected or presented
as a representative sample of league- or team-level performance. We set |ξ| ≤ 10
frames. Further UFATrack details are provided in Appendix D.2.


SpaceEval: Multi-Sport Spatial Evaluation
IJABC: International Journal of Activity and Behavior Computing                 7




 Figure 2: UFATrack dataset, derived from official UFA match footage between the
Oakland Spiders and the Salt Lake Shred on June 27, 2025. It provides synchronized
  player/disc coordinates and event annotations for 20 possessions in the analyzed
second quarter. The dataset is available at https://zenodo.org/records/17840132.


    The soccer evaluation uses PFF continuous tracking and StatsBomb 360
event-linked freeze-frames from the 64-match 2022 World Cup. PFF permits
tracking-derived and zero-initial-velocity comparisons; StatsBomb lacks contin-
uous trajectories. The providers are analyzed separately because temporal cov-
erage and player visibility differ. Dataset sources, metadata, and inclusion rules
are detailed in Appendix D.4.


5     Results
5.1    Ultimate diagnostic case study with timing counter-
       factuals
Figure 3 shows observed maximum Vframe for 61 receiver runs (mean 0.5846) and
Vtiming for the 43 runs in 16 possessions with complete windows under all 21
offsets (mean −0.0850, median −0.0553). Appendix D.1 details inclusion counts
and near-zero reporting. The pooled distributions do not support a comparison
of team quality.
    Preferred offsets depend on disc speed and the search range (Appendix D.3).
A negative timing value compares the observed run with the best prescribed
alternative; it is not proof of an erroneous decision. Runs within a possession
are dependent, and no run-level significance test is used.
    Figure 4 reports all 20 files; at τ = 0.7, the frame-weighted mean area ratio


SpaceEval: Multi-Sport Spatial Evaluation
IJABC: International Journal of Activity and Behavior Computing                                                                       8


                       (a) Observed runs (n = 61)                                           (b) Complete timing families (n = 43)
                 15
                                                   Median = 0.573                            Median = -0.055
                                                                                       12
Number of runs




                                                                      Number of runs
                 10
                                                                                        8


                  5
                                                                                        4



                  0                                                                     0
                      0.0    0.2     0.4     0.6        0.8     1.0                         −0.4     −0.3       −0.2     −0.1   0.0
                              Maximum observed Vframe                                                          Vtiming


Figure 3: Pooled Ultimate run distributions. (a) Observed maximum Vframe for all
  61 released receiver runs. (b) Vtiming for the 43 runs with complete one-second
windows under all 21 offsets. Histogram counts represent runs; the different sample
    sizes reflect metric-specific temporal support. The dashed line marks zero.


is 0.1461. Threshold sensitivity and alternative-threshold counts are reported
in Appendix D.3. These curves are descriptive diagnostics; we do not infer
associations with goals or turnovers or reconstruct the earlier 19-file selection.
    In Figure 5, delaying the selected receiver–defender pair by one second in-
creases Vscenario from 0.3928 to 0.5318 (Appendix D.3). This prescribed com-
parison does not predict receiver selection, execution, or adaptive defensive re-
sponse.

5.2                    Soccer evaluation with continuous tracking and freeze-
                       frames
The three evaluation sets are PFF with tracking-derived velocity (TDV), PFF
with zero initial velocity (ZIV), and StatsBomb (ZIV). The PFF contrast holds
other inputs fixed; Appendix D.4 details set construction.
    BIMOS has lower mean shot log loss than OBSO in all three sets (Ap-
pendix D.1.1, Table 7). Labels and score clipping are specified in Appendix D.1.
These uncalibrated scores do not establish goal-prediction superiority, and loss
magnitudes are not directly comparable across providers.
    Table 2 reports absolute pooled correlations between current-match indica-
tors and next-match goals. The PFF correlations change little between velocity
conditions; Appendix D.1.1 quantifies these differences.
    Only OBSO exceeds the absolute goal-count correlation in both PFF
conditions and StatsBomb. These descriptive associations do not establish
statistically significant differences or out-of-sample predictive superiority (Ap-
pendix D.1). Correlation uncertainty is addressed in Appendix D.1.1, Table 8.
    The model difference between OBSO and BIMOS is visible in the spatial
surfaces in Figure 6. OBSO evaluates control at candidate target locations,
whereas BIMOS evaluates delivery and control along the ball path. In congested


SpaceEval: Multi-Sport Spatial Evaluation
IJABC: International Journal of Activity and Behavior Computing                                                                                                           9



                                                                                 τ = 0.6        τ = 0.7       τ = 0.8        No eligible frames

                                                         2_1                      2_2                            2_3                              2_4
                                                   0.6

                                                   0.3

                                                   0.0
                                                         0      20   40          0         10       20          0       10      20            0           3          6
Fraction of grid cells with offensive wUPPCF > τ




                                                         2_5                      2_6                            2_7                              2_8
                                                   0.6

                                                   0.3

                                                   0.0
                                                         0       6        12     0         8       16           0        4        8           0          4       8
                                                         2_9                      2_10                           2_11                             2_12
                                                   0.6

                                                   0.3

                                                   0.0
                                                         0       8        16     0         15           30      0        6        12          0          8       16
                                                         2_13                     2_14                           2_15                             2_16
                                                   0.6

                                                   0.3

                                                   0.0
                                                         0      15   30          0         20        40         0       20       40           0          15      30
                                                         2_17                     2_18                           2_19                             2_20
                                                   0.6

                                                   0.3

                                                   0.0
                                                         0      20   40          0         6        12          0       8       16            0              5       10
                                                                                     Time within each CSV (s; means in 5-s bins)

  Figure 4: Offensive high-wUPPCF area ratio for all 20 released CSV files. Points
 show means over eligible frames within successive five-second bins; the final bin can
   be shorter. Only frames with an identified offensive holder contribute, and gray
intervals contain no eligible frames. Each panel resets the local clock. Colors indicate
                              thresholds (τ = 0.6, 0.7, 0.8).


Table 2: Absolute Pearson correlations between each current-match metric at t and
goals in the next match at t + 1. TDV denotes tracking-derived velocity; ZIV denotes
                                  zero initial velocity.

                                                                t/t+1                                        Goals
                                                                               PFF (TDV)             PFF (ZIV)               StatsBomb (ZIV)
                                                                BIMOS                 0.1466                 0.1479                         0.1061
                                                                OBSO                  0.1958                 0.1923                         0.1264
                                                                Shots                 0.0399                 0.0399                         0.0568
                                                                Goals                 0.1586                 0.1586                         0.1172



SpaceEval: Multi-Sport Spatial Evaluation
IJABC: International Journal of Activity and Behavior Computing                                                                                  10




                        (a) Actual                                                              (b) Paired delay: +1.0 s
                        Frame 24                                                                Frame 34
                  50                                                                      50
    y (m)




                                                                            y (m)
                  25                                                                      25



                   0                                                                       0
                        0                  50                    100                            0                  50                    100
                                           x (m)                                                                   x (m)

                 1.0                                                                     1.0
                                                   Vscenario = 0.3928                                                       Vscenario = 0.5318
Receiver value




                                                                        Receiver value




                 0.5                                                                     0.5

                                                        Vframe
                                                        Full 1-s mean
                 0.0                                                                     0.0
                       0.0           0.5        1.0              1.5                           0.0         0.5             1.0          1.5
                               Time from run initiation (s)                                            Time from run initiation (s)



                                                0.0                      0.5                                 1.0
                                                             Receiver-specific wUPPCF


Figure 5: Timing example for 2_1.csv, receiver 9: (a) actual motion; (b) receiver
 and paired defender delayed by 1.0 s. Blue/red indicate offense/defense; outlined
markers and traces identify the shifted pair, black diamonds the disc, and magenta
circles the meeting regions. Lower panels show frame values and one-second means.
          Selection and snapshot conventions are detailed in Appendix D.3.




SpaceEval: Multi-Sport Spatial Evaluation
IJABC: International Journal of Activity and Behavior Computing                   11


shot scenes, defenders between passer and target can reduce PBCF before the
ball reaches the nominal target, so BIMOS can assign lower value to apparently
open regions protected by interception lanes. These surfaces are generated with
zero initial player velocity and should be interpreted as static model-implied
maps.




         (a) PPCF×Transition                               (b) PBCF

 Figure 6: Spatial control for the same soccer shot freeze-frame using (a) PPCF
 multiplied by transition probability in OBSO [25] and (b) PBCF in BIMOS [14].
  Both panels initialize player velocity to zero; the comparison visualizes different
model assumptions under this static protocol rather than observed dynamic recovery.




6    Discussion
SpaceEval does not imply that one spatial model should be applied unchanged
to every invasion sport. The objectives, scoring frequencies, laws, physics, and
observable data differ substantially. The framework instead separates a shared
engineering layer–data conversion, coordinate validation, batch execution, out-
put metadata, and visualization–from the sport-specific model and validation
layer. This makes transfer failures informative: an analyst can inspect whether
the issue lies in data coverage, coordinate representation, motion assumptions,
delivery physics, event semantics, parameterization, or the selected outcome.
    The standardized contract is therefore useful even when no model trans-
fers successfully. It makes provider-specific conversion steps explicit, records
whether velocities are observed or imputed, and permits compatible spatial
models to use the same prepared scenes with consistent temporal and coordinate
conventions. The existing provider-adaptation examples and their limited code-
count scope are documented in Appendix B.5. In this sense, SpaceEval comple-
ments cross-sport event taxonomies and football data-exchange standards such
as CDF: it is an analysis interface for controlled spatial-model experiments, not
a claim that distinct sports share identical semantics.
    The Ultimate results are diagnostic evidence from one professional quarter,
with 43 runs eligible for full timing comparisons. Disc speed, search range,
area threshold, and the paired-defender assumption affect the results (Ap-


SpaceEval: Multi-Sport Spatial Evaluation
IJABC: International Journal of Activity and Behavior Computing                 12


pendix D.3). These comparisons do not establish adaptive defensive behavior
or causal claims about mistakes, goals, or team quality. Additional matches
and independent tactical validation are required.
    PFF scene ordering and pooled correlations change little under the con-
trolled initial-velocity comparison (Appendix D.1.1); this does not imply that
velocity is unimportant in individual scenes. Tracking error, missing-velocity
fallback, provider-specific visibility, and actor/offside rules remain limitations
(Appendices C.4 and D.4). Uncalibrated spatial scores, including sums above
one before clipping, do not establish dynamic soccer-model superiority. Broader
data, validated soccer-specific parameters, and out-of-sample calibration remain
necessary.
    The framework contribution should therefore be evaluated on two axes. En-
gineering reproducibility concerns whether heterogeneous data are converted
into a documented common contract and processed through the same callable,
batch, and visualization interfaces. Scientific validity concerns whether a partic-
ular model and parameterization fit the sport, dataset, and coaching question.
SpaceEval primarily advances the first axis and provides bounded evidence on
the second. This distinction prevents over-interpreting framework portability
as automatic model validity.
    Several choices are intentionally conservative. We use transparent, model-
based spatial quantities rather than end-to-end learned representations because
the Ultimate sample is small and coaching feedback requires interpretability. We
also avoid tuning thresholds and counterfactual windows to maximize outcomes.
These choices may reduce apparent performance, but they make the examples
auditable and reduce the risk that cross-sport claims reflect dataset-specific
calibration.


7    Conclusion
We introduced SpaceEval, a multi-sport Python framework that combines a
documented common space-data contract, shared execution and visualization
interfaces, and explicit sport-aware model components. The framework is in-
tended to test cross-sport portability without assuming that rules, motion, or
model scores are interchangeable. UFATrack demonstrated reproducible CRSV-
based timing diagnostics on 20 possession files, with 43 receiver runs eligible for
the complete timing comparison, while the World Cup experiment compared
tracking-derived and zero initial velocity on identical PFF scenes and evaluated
StatsBomb freeze-frames separately. The lower BIMOS log loss persisted across
these sets, but the uncalibrated scores and provider-specific protocols do not
establish dynamic model superiority. Future work should expand UFATrack
across matches, support established provider standards where appropriate, val-
idate transferred motion and control parameters, calibrate model outputs, and
evaluate analyst-in-the-loop use.




SpaceEval: Multi-Sport Spatial Evaluation
IJABC: International Journal of Activity and Behavior Computing              13


Acknowledgments
This study was financially supported by JSPS KAKENHI 23H03282 and
JP24K23889.


References
 [1] Gabriel Anzer, Kilian Arnsmeyer, Pascal Bauer, Joris Bekkers, Ulf Brefeld,
     Jesse Davis, Nicolas Evans, Matthias Kempe, Samuel J. Robertson,
     Joshua Wyatt Smith, and Jan Van Haaren. Common data format (cdf):
     A standardized format for match-data in football (soccer). arXiv preprint
     arXiv:2505.15820, 2025.

 [2] Henrik Biermann, Jonas Theiner, Manuel Bassek, Dominik Raabe, Daniel
     Memmert, and Ralph Ewerth. A unified taxonomy and multimodal dataset
     for events in invasion games. In Proceedings of the 4th International Work-
     shop on Multimedia Content Analysis in Sports, pages 1–10, 2021.
 [3] Ulf Brefeld, Jan Lasek, and Sebastian Mair. Probabilistic movement models
     and zones of control. Machine Learning, 108(1):127–147, 2019.
 [4] DataBallPy contributors. DataBallPy: Soccer event and tracking data inte-
     gration and analysis. https://github.com/Alek050/databallpy. Official
     source repository and documentation; accessed 2026-10-28.

 [5] Braden Eberhard, Jacob Miller, and Nate Sandholtz. A machine learn-
     ing approach to player value and decision making in professional ultimate
     frisbee. In MIT Sloan Sports Analytics Conference, 2025.
 [6] Javier Fernández and Luke Bornn. Wide open spaces: A statistical tech-
     nique for measuring space creation in professional soccer. In 12th MIT
     Sloan Sports Analytics Conference, 2018.

 [7] floodlight contributors. floodlight: Python package for analysis of sports
     data. https://github.com/floodlight-sports/floodlight. Official
     source repository and documentation; accessed 2026-10-28.
 [8] floodlight contributors. floodlight.models.space: Discrete voronoi space-
     control models.       https://floodlight.readthedocs.io/en/latest/
     modules/models/space.html. Official API documentation; accessed 2026-
     10-28.
 [9] Keisuke Fujii. Machine Learning in Sports: Open Approach for Next Play
     Analytics. Springer, 2025.

[10] Akira Fujimura and Kokichi Sugihara. Geometric analysis and quantitative
     evaluation of sport teamwork. Systems and Computers in Japan, 36(6):49–
     58, 2005.


SpaceEval: Multi-Sport Spatial Evaluation
IJABC: International Journal of Activity and Behavior Computing                 14


[11] Ian Geertsen. Player efficiency rating in the AUDL: Developing an impact
     metric for ultimate frisbee, 2021. Updated 2021-12-12.

[12] Shunsuke Iwashita, Ning Ding, and Keisuke Fujii. Evaluating movement
     initiation timing in ultimate frisbee via temporal counterfactuals. In In-
     ternational Workshop on Machine Learning and Data Mining for Sports
     Analytics. Springer, 2025.
[13] Shunsuke Iwashita, Atom Scott, Rikuhei Umemoto, Ning Ding, and
     Keisuke Fujii. Space evaluation based on pitch control using drone video
     in ultimate. arXiv preprint arXiv:2409.14588, 2024.
[14] Rikako Kono and Keisuke Fujii. Mathematical models for off-ball scoring
     prediction in basketball. In International Workshop on Machine Learning
     and Data Mining for Sports Analytics. Springer, 2024.

[15] Hilary Lam, Otto Kolbinger, Martin Lames, and Tiago Guedes Russo-
     manno. State transition modeling in ultimate frisbee: adaptation of a
     promising method for performance analysis in invasion sports. Frontiers in
     Psychology, 12:664511, 2021.
[16] Leonardo Lamas, Felipe Santana, Matthew Heiner, Carlos Ugrinowitsch,
     and Gilbert Fellingham. Modeling the offensive-defensive interaction and
     resulting outcomes in basketball. PLoS One, 10(12):1–14, 12 2015.
[17] Daniel Link, Steffen Lang, and Philipp Seidenschwarz. Real time quan-
     tification of dangerousity in football using spatiotemporal tracking data.
     PLoS One, 11(12):e0168768, 2016.

[18] Florian Martens, Uwe Dick, and Ulf Brefeld. Space and control in soccer.
     Frontiers in Sports and Active Living, 3:676179, 2021.
[19] Takuma Narizuka, Yoshihiro Yamazaki, and Kenta Takizawa. Space evalu-
     ation in football games via field weighting based on tracking data. Scientific
     Reports, 11(1):5509, 2021.
[20] Yohei Ogawa, Rikuhei Umemoto, and Keisuke Fujii. Pitch-wide space eval-
     uation for soccer transitions. In International Workshop on Machine Learn-
     ing and Data Mining for Sports Analytics. Springer, 2025.
[21] Gerard Oonk, Daan Grob, and Matthias Kempe. DataBallPy: Load, syn-
     chronize, and analyse your soccer data. Journal of Open Source Software,
     11(120):10223, 2026.
[22] PySport and kloppy contributors. kloppy: Soccer data processing and
     standardization. https://github.com/PySport/kloppy. Official source
     repository and documentation; accessed 2026-10-28.




SpaceEval: Multi-Sport Spatial Evaluation
IJABC: International Journal of Activity and Behavior Computing             15


[23] Dominik Raabe, Henrik Biermann, Manuel Bassek, Martin Wohlan, Ru-
     mena Komitova, Robert Rein, Tobias Kuppens Groot, and Daniel Mem-
     mert. floodlight – a high-level, data-driven sports analytics framework.
     Journal of Open Source Software, 7(76):4588, 2022.
[24] Laurie Shaw.      LaurieOnTracking: Code and tutorials for metrica
     tracking data. https://github.com/Friends-of-Tracking-Data-FoTD/
     LaurieOnTracking. Official source repository; accessed 2026-10-28.
[25] William Spearman. Beyond expected goals. In Proceedings of the 12th MIT
     Sloan Sports Analytics Conference, pages 1–17, 2018.
[26] William Spearman, Austin Basye, Greg Dick, Ryan Hotovy, and Paul Pop.
     Physics-based modeling of pass probabilities in soccer. In Proceedings of
     the 11th MIT Sloan Sports Analytics Conference, 2017.
[27] Bence Supola, Thomas Hoch, and Arnold Baca. Modeling the formation
     of defensive gaps in basketball: Cutting on a teammate’s drive. PLoS One,
     18(2):e0281467, 2023.
[28] Tsuyoshi Taki, Jun-ichi Hasegawa, and Teruo Fukumura. Development of
     motion analysis system for quantitative evaluation of teamwork in soccer
     games. In Proceedings of 3rd IEEE International Conference on Image
     Processing, volume 3, pages 815–818. IEEE, 1996.
[29] Masakiyo Teranishi, Kazushi Tsutsui, Kazuya Takeda, and Keisuke Fujii.
     Evaluation of creating scoring opportunities for teammates in soccer via
     trajectory prediction. In International Workshop on Machine Learning and
     Data Mining for Sports Analytics, pages 53–73. Springer, 2022.
[30] Rikuhei Umemoto and Keisuke Fujii. Evaluation of team defense position-
     ing by computing counterfactuals using statsbomb 360 data. In StatsBomb
     Conference, 2023.
[31] Jeremy Weiss and Sean Childers. Maps for reasoning in ultimate. In In-
     ternational Workshop on Machine Learning and Data Mining for Sports
     Analytics, pages 21–27, 2013.
[32] Jeremy C Weiss and Sean Childers. Spatial statistics to evaluate player
     contribution in ultimate. In MIT Sloan Sports Analytics Conference, 2014.
[33] Calvin Yeung and Keisuke Fujii. A strategic framework for optimal deci-
     sions in football 1-vs-1 shot-taking situations: An integrated approach of
     machine learning, theory-based modeling, and game theory. Complex &
     Intelligent Systems, pages 1–20, 2024.
[34] Calvin Yeung, Kenjiro Ide, Taiga Someya, and Keisuke Fujii. Openstarlab:
     open approach for spatio-temporal agent data analysis in soccer. Complex
     & Intelligent Systems, 11(8):342, 2025.



SpaceEval: Multi-Sport Spatial Evaluation
IJABC: International Journal of Activity and Behavior Computing                16


Supplementary Materials
A     Extended Background
A.1     Related work
On-ball player performance is often modeled via event prediction, while off-ball
movement is commonly assessed through spatial metrics. Representative math-
ematical approaches include dominant regions based on Voronoi geometry and
minimum-arrival-time ideas [28, 10], later extended toward player-specific kine-
matics and space weighting [3, 18, 19]. More recent probabilistic formulations
estimate OBSO [25] and quantify space-creating movements among attackers
and defenders [6]. Beyond these core threads, rule-based evaluations of off-ball
actions in basketball examine cutting and its impact on open shots [27, 16]. In
soccer, rule-based notions of dangerousness have been explored [17]. Building
on OBSO [25], researchers extended scoring with defender modeling and other
variants [29, 33, 20], adapted ideas to defenders in soccer [30], to attackers in
basketball [14], and to Ultimate [12]. In particular, [14] proposed BIMOS, which
models pass-to-score, dribble-to-score, and interception contexts.

A.2     Ultimate rules and motivation
Our analysis follows the men’s professional Ultimate Frisbee Association (UFA)
format. Two teams of seven play on an 80-yard central playing field plus two
20-yard end zones, with a width of 53 and one-third yards. Players may pass
in any direction, must set a pivot foot after a catch, and the thrower must
release within a 7-second stall count tracked by officials. Games consist of four
12-minute quarters, and play is largely continuous; outside of goals, fouls, or
timeouts, the flow rarely stops. Possession changes on incompletions, out-of-
bounds throws, interceptions, or stalls, and the defense takes over at the spot
to attack the opposite end zone. A completed pass into the end zone scores
one point, after which the scoring team executes a “pull”, a long restart throw
similar to a kickoff.
    Ultimate shares core features with basketball, American football, and soc-
cer, including coordinated possessions, spatial pressure, and timing-dependent
openings, while offering analytically useful constraints: no dribbling, a station-
ary thrower, a fixed stall count, and largely continuous play. These constraints
make off-ball initiation timing more observable and consequential. Work on
Ultimate analytics is limited but growing. Early studies introduced location-
based completion and scoring probability maps to quantify the value of field
regions, later extended to a player-contribution metric [31, 32]. Passes and
turnovers have been modeled as zone-to-zone state transitions [15], and league-
facing summaries such as an AUDL Player Efficiency Rating have also appeared
[11]. Using professional tracking, [5] trained completion-probability and field-
value models from four seasons of data. However, most prior Ultimate work re-
lies on discrete event logs rather than continuous trajectories, which constrains


SpaceEval: Multi-Sport Spatial Evaluation
IJABC: International Journal of Activity and Behavior Computing                          17


off-ball initiation analysis. Recent pitch-control-based studies adapted soccer
ideas to Ultimate [13] and then evaluated initiation timing through temporal
counterfactuals [12].

A.3      Relationship to existing open-source tools
Table 3 distinguishes documented implementations from possible connections.
Existing tools already cover both standardization and spatial analysis. SpaceE-
val connects provider preparation to sport-specific models for the bounded di-
agnostic experiments reported here; this comparison is not an accuracy or speed
benchmark.
 Table 3: Scope of related software and its relationship to the reported SpaceEval
          workflows. Provider examples are illustrative, not exhaustive.


Tool          Main role      Implemented data and            Relationship to this work
                             model capabilities

kloppy [22]   Soccer         PFF tracking, StatsBomb         Potential upstream adapter;
              ingestion      events/360 and Metrica          no kloppy–SpaceEval
                             event/tracking parsers;         connection is used in these
                             common objects and              experiments.
                             coordinate/orientation
                             transforms.

floodlight    Multisport     Sport-independent               Overlapping spatial analysis;
[23, 7, 8]    analytics      objects/readers (e.g.,          a SpaceEval adapter and
                             Kinexon, StatsBomb);            model comparison remain
                             Euclidean and motion-based      prospective.
                             discrete Voronoi control.

DataBallPy    Soccer data    Event/tracking                  Its kloppy bridge is
[21, 4]       fusion         synchronization; native         implemented; no SpaceEval
                             parsers and kloppy bridge;      integration is evaluated here.
                             Voronoi/Gaussian control
                             and dangerous accessible
                             space (optional
                             dependency).

LaurieOn      Soccer         Metrica loaders, velocity       Attributed component reuse
Tracking [24] modeling       estimation, visualization and   in SpaceEval; not proof of
                             Spearman-style probabilistic    full published OBSO
                             pitch control.                  reproduction.

SpaceEval     Cross-sport    OpenSTARLab inputs;             Computed here on UFA,
(this work)   execution      soccer OBSO/BIMOS,              PFF and StatsBomb.
                             basketball BMOS/BIMOS,          External model connections
                             and Ultimate                    remain future work.
                             wUPPCF/CRSV routines.


    New adapters require explicit mapping of identifiers, units, time, attack-


SpaceEval: Multi-Sport Spatial Evaluation
IJABC: International Journal of Activity and Behavior Computing                 18


ing direction, visibility and velocity availability, followed by validation. Only
Ultimate and soccer are evaluated empirically here. The reported computation
and sensitivity checks do not establish universal interoperability, tactical ground
truth or superior calibrated prediction.


B     Preprocessing and SpaceEval Implementation
      Details
B.1     Preprocessing package for space data format
The Space Data Module of the OpenSTARLab preprocessing package [34] adds
provider adapters for soccer and Ultimate that convert raw tracking or posi-
tional data into an analysis-ready common contract. A generalized Space data
class stores match metadata, team and player identities, metric field dimensions,
temporal indices, and frame-by-frame player and ball/disc positions. The corre-
sponding pipeline merges raw files, sorts and aligns timestamps, maps coordinate
systems, handles missing values, attaches team and period labels, identifies on-
field players, and constructs the per-frame structures used by spatial models.
Each output also records data availability, including whether velocity is ob-
served, estimated, or unavailable. This design standardizes the inputs required
by SpaceEval without suppressing provider- or sport-specific semantics.
    The key features are as follows. Common Space Class: the module or-
ganizes metadata, team and player identities, field dimensions, and frame-by-
frame positional data. Provider Adapters: raw files are merged, timestamps
are aligned, and coordinates are mapped to metric units while preserving the
original provider semantics. Context and Provenance: each frame is enriched
with team labels, period indices, match-level metadata, and availability flags.
Analysis-Ready Output: the resulting contract is callable by SpaceEval and
downstream modeling modules, while optional sport-specific fields remain avail-
able as extensions.

B.2     Space data format
The preprocessing package produces a shared core schema with sport- and
provider-specific extensions. The required core covers match and team identi-
fiers, metric field dimensions, period and time indices, player identity and team,
player (x, y) position, ball/disc position, and links to event records where avail-
able. Optional fields include velocity, orientation, possession labels, provider-
specific event attributes, and visibility masks. Soccer event logs and tracking
or freeze-frame inputs are reshaped into structured DataFrames that preserve
both common fields and original semantics. Ultimate uses the same core with a
different number of players, field geometry, and a disc instead of a ball. Tables 4
and 5 summarize the currently exported event and tracking fields.
    The Common Data Format (CDF) for football aims at broad provider-
independent exchange of match data [1]. SpaceEval is compatible in spirit with


SpaceEval: Multi-Sport Spatial Evaluation
IJABC: International Journal of Activity and Behavior Computing                   19


such standards but has a narrower purpose: it defines the minimum analysis con-
tract required to execute spatial models and records model-relevant availability
such as whether velocity is measured. A CDF or another provider standard can
therefore serve as an upstream source, with a thin adapter mapping its fields to
the SpaceEval core. SpaceEval preserves additional provider fields rather than
discarding them.

            Table 4: Description of event variables after preprocessing.

Variables        Type    Description
Team             str     Team associated with the event (“Home” or “Away”)
Type             str     Type of the event
Subtype          str     Subtype of the event (e.g., success, fail)
Period           int     Match period index (sport-specific)
Start Frame      int     Frame index at event start
Start Time [s]   float   Time in seconds at event start
End Frame        int     Frame index at event end
End Time [s]     float   Time in seconds at event end
From             str     Player performing the action
To               str     Player receiving the action, if applicable
Start X          float   Starting x-coordinate of the event
Start Y          float   Starting y-coordinate of the event
End X            float   Ending x-coordinate of the event
End Y            float   Ending y-coordinate of the event



   Table 5: Description of tracking variables after preprocessing. The number K
   denotes the number of recorded players per team, which depends on the sport.

Variables                     Type     Description
Period                        int      Match period
Time [s]                      float    Time in seconds
Home_1_x ... Home_K_x         float    X-coordinates of home players 1–K
Home_1_y ... Home_K_y         float    Y-coordinates of home players 1–K
Away_1_x ... Away_K_x         float    X-coordinates of away players 1–K
Away_1_y ... Away_K_y         float    Y-coordinates of away players 1–K
ball_x                        float    Ball or disc X-coordinate
ball_y                        float    Ball or disc Y-coordinate



B.3     Customization and flexibility
The OpenSTARLab preprocessing package provides configurable preprocessing
options, allowing users to tailor the pipeline to different project needs. Its modu-
lar design supports integration into larger data-processing workflows. Additional




SpaceEval: Multi-Sport Spatial Evaluation
IJABC: International Journal of Activity and Behavior Computing               20


documentation is available online2 . The following code example illustrates the
preprocessing interface for the World Cup soccer dataset.
 Python code example for preprocessing World Cup Soccer dataset

 from preprocessing import Space_data
 Space_data(data_provider="fifa_wc_2022",
            event_data_path="path/to/event/folder",
            tracking_data_path="path/to/tracking/folder",
            out_path="path/to/save/preprocessed/files"
            ).preprocessing()


B.4    SpaceEval package for multi-sport spatial evaluation
The SpaceEval package provides a common execution framework for spatial
evaluation models across multiple sports. Building on the common space-data
contract, it offers tools for calculating pitch control, space value, and related
metrics, together with interfaces for implementing sport-specific models and
controlled transfer tests. “Common” refers to input validation, batching, output
metadata, and visualization; it does not imply that model scores are semanti-
cally identical or scientifically valid across sports. Comparisons of models de-
veloped for different sports are therefore accompanied by the data-availability
and parameter assumptions used in each run.
    SpaceEval provides four practical capabilities. Unified Space Evalua-
tion Class: users specify event and tracking inputs, configure model options,
and execute workflows through a common interface. Sport-Specific Space
Models: the package includes OBSO [25], BIMOS [14], and Ultimate-specific
pitch-control variants. Batch Processing and Dataset-Level Evaluation:
multiple matches or scenes can be processed automatically. Built-in Visual-
ization Tools: model outputs can be rendered as heatmaps or event-level scene
visualizations on standardized fields. The following code example illustrates the
SpaceEval interface for UFA data.
 Python code example for evaluating space in UFA Ultimate dataset

 from spaceeval import Space_Model

 Space_Model(space_model="wUPPCF",
             event_data="events/",
             tracking_home="tracking_home/",
             tracking_away="tracking_away/",
             provider="UFA", out_path="output/")

   The validated space-data adapter uses the provider identifier UFATrack. The
revised UFA results use the corrected numerical implementation and explicit run
manifest described below.
   2 Comprehensive dataset documentation:  https://openstarlab.readthedocs.io/en/
latest/Pre_Processing/Sports/Space_Eval/Data_Provider/index.html.




SpaceEval: Multi-Sport Spatial Evaluation
IJABC: International Journal of Activity and Behavior Computing                21


B.5    Existing provider-adaptation scope
The PFF and StatsBomb workflows provide two existing adaptation examples.
PFF event rows are linked by match, period, and start frame to tracking posi-
tions and persistent player identities, from which velocity is derived. StatsBomb
event UUIDs are joined to their supplied 360 snapshots; provider coordinates
are converted to metres, visible actors and teams are identified, and unavail-
able velocity is represented by the explicit zero-initial-velocity condition. Both
routes supply compatible scene positions, team membership, time/event iden-
tifiers, and velocity availability to the model calculations, while preserving the
provider-specific inclusion and actor/offside rules described in Appendix D.4.
     The documented PFF preparation blocks contain 356 nonblank, noncom-
ment physical Python lines, excluding docstrings: loading (12), event conver-
sion and label mapping (108), scene/identity/appearance preparation (211), and
velocity derivation (25). The scoped StatsBomb blocks contain 70 lines: event
mapping (6), coordinate conversion (6), snapshot/direct-array preparation (54),
input-error definition (2), and imports (2). Coordinate handling and checks can
share a block; batch execution, model wrappers, and tests are outside these
counts. These are counts of existing code with different reuse histories, not
newly written lines, development hours, or a controlled extension benchmark.
     For model integration, the existing BIMOS soccer transfer connects prepared
player/team/velocity inputs to delivery-path control, defines the pass/dribble
mixture and spatial aggregation, and documents its physical parameters and
numerical checks. Provider loading and scene matching can be reused when the
new model’s required fields are available; models requiring absent observations
need additional data or an explicit assumption. The documented integrations
establish executability under the stated configurations, without measuring de-
velopment savings or validating the transferred behavioral assumptions.

B.6    UFA implementation validation and reproducibility
We validated the UFA adapter on all 20 released CSV files (5,728 frames,
85,920 object rows). Conversion preserved player/disc positions and times-
tamps exactly, retained holder identities and a one-to-one defender mapping,
and gave a maximum metric-coordinate round-trip error of 3.56 × 10−15
m. These are software-conversion checks, not measurements of annota-
tion accuracy. The accompanying code directory reproducibility/ufa/
provides the frozen reanalysis source, final summaries and checksums; its
README.md specifies the source revisions, data retrieval and rerun commands.
Figures 3 and 5 can be regenerated directly from the saved outputs using
reproducibility/make_ufa_figures.py, without rerunning the models. This
study-specific code is versioned separately from the installed SpaceEval package.
     The corrected computation keeps original player IDs through holder removal
and target-specific arrival filtering, uses a single 54 × 24 endpoint grid over
[0, 109.73]×[0, 48.77] m for control, weights, and CRSV, and tests the marker dis-
tance in metres. The existing arrival-time equations, hazard rates, and explicit


SpaceEval: Multi-Sport Spatial Evaluation
IJABC: International Journal of Activity and Behavior Computing                     22


Euler integration are retained. To prevent probability overshoot, residualP mass
S is allocated using left-endpoint hazards hj by ∆Pj = Shj δt, with H = j hj
and δt = min(∆T, 0.5/H, Tmax − t), where t is elapsed integration time and
the hazard bound is omitted when H = 0. Thus each step preserves nonnega-
tive remaining mass. The executed maximum step is ∆T = 0.005 s. Integration
starts at the hypothetical disc-arrival time and stops when S ≤ 0.01; the reanal-
ysis explicitly sets a 20 s maximum duration. Failure to reach that tolerance
raises an error before normalization. The probability bound is distinct from
step-size accuracy, which is assessed separately below. The individual attack-
ing contributions are not renormalized; the team field retains the implemented
A/(A + D) normalization before spatial weighting. These scoped corrections do
not guarantee exact reproduction of the previous numerical values.

 Table 6: UFA numerical settings and verification scope. Numerical tests validate
          implementation, not the behavioral assumptions of the model.

Item                     Executed setting or result
Physical parameters      Maximum player speed 6.9 m/s; acceleration 6.2 m/s2 ;
                         arrival-time uncertainty 0.45 s; attacking/defending control
                         rates both 4.3 s−1 ; nominal disc speed 15.44 m/s; marker cut-
                         off 3 m. No additional reaction-time term is applied, match-
                         ing the implemented intercept formula.
Reference calculations   Independent scalar checks at 36 synthetic and 16 real targets
                         agreed within 9.99 × 10−16 under identical settings. Analytic
                         meeting-region and zero-shift identity checks also passed.
Step-size check          On four real frames, ∆T = 0.005 versus 0.001 s gave
                         maximum team-map, player-map, and Vframe differences of
                         0.001540, 0.001943, and 0.001138, respectively (24 receiver
                         values). For three prespecified complete timing families, the
                         maximum Vtiming change was 0.000283; all three best offsets
                         were unchanged. These checks are not a global error bound.
Complete batch           62,602 state evaluations, including repeated shifted states:
                         no probability overshoot or nonconverged grid point; max-
                         imum integration duration 9.43 s. The measured 6-worker
                         rerun took approximately 1271 s in the recorded environ-
                         ment, with independent verification processes running con-
                         currently. This is an observed wall time, not a controlled
                         performance benchmark; plotting and manuscript prepara-
                         tion are excluded.
Test scope               12 scenario/CRSV tests plus kernel reference and invariance
                         tests passed. Statement coverage was 90.1–95.2% across the
                         three reanalysis Python modules; this excludes embedded
                         C++ and upstream repositories and is not branch coverage.




SpaceEval: Multi-Sport Spatial Evaluation
IJABC: International Journal of Activity and Behavior Computing                   23


C     Model Formulations
C.1     OBSO Framework
The off-ball scoring opportunity (OBSO) [25] quantifies the likelihood that the
attacking team will score with the next on-ball action, including contributions
from off-ball players who do not currently possess the ball. OBSO is formulated
as a decomposition over a finite grid of possible pitch locations R:
                        X
           P (G | D) =      P (Gr | Cr , Tr , D)P (Cr | Tr , D)P (Tr | D),  (7)
                        r∈R

where D is the instantaneous game state. The three probabilistic components
are P (Tr | D), the transition probability that the next on-ball action occurs
at r; P (Cr | Tr , D), the probability that the attacking team controls the ball
at r given that transition; and P (Gr | Cr , Tr , D), the probability of scoring
from r given transition and control. The control probability is modeled using
the Potential Pitch Control Field (PPCF), which describes the probability that
each player can reach and control the ball at a location within a given time
horizon.
    For each player j, the temporal evolution of control probability is
                                                                !
   dPPCFj                            X
            (t, r, T | s, λj ) = 1 −    PPCFk (t, r, T | s, λk ) fj (t, r, T | s)λj ,
      dT
                                     k
                                                                                 (8)
                                                           −1
                                           T − τexp,j (t, r)
             fj (t, r, T | s) = 1 + exp −π      √                 ,              (9)
                                                  3s
where fj is the arrival probability, τexp,j is player j’s expected intercept time,
λj is the control-rate parameter, and s captures uncertainty in arrival time.
Integrating over T ≥ 0 yields each player’s marginal control probability, and
summing over attackers gives
                                        X
                      PPCF(t, r) =              PPCFj (t, r).                 (10)
                                      j∈attackers


C.2     CRSV framework
Unlike the OBSO family, which scores eventual scoring opportunities from lo-
cations, CRSV [12] quantifies usable space values aligned with reachability and
game constraints. It is counterfactual-ready: jointly shifting the receiver and
its corresponding defender permits timing comparisons under the construction
in Appendix C.3. Building on [25] and the Ultimate-specific extension UPPCF
[13], wUPPCF downweights far targets and potential block lanes for receiver j:

                wUPPCFj (t, r) = UPPCFj (t, r)wd (t, r)ws (t, r).               (11)


SpaceEval: Multi-Sport Spatial Evaluation
IJABC: International Journal of Activity and Behavior Computing                  24


Here wd penalizes distance from the disc and ws accounts for marker obstruction
along the intended trajectory. Let Ωj (t) denote the predicted simultaneous-
arrival region where receiver j and the disc can meet under the motion and
throw model. The frame-wise value is
                                  1     X
                  Vframe (t) =               wUPPCFj (t, r).               (12)
                               |Ωj (t)|
                                          r∈Ωj (t)

For a timing-shifted scenario indexed by ξ, the scenario value is
                                              w
                         (ξ)              1 X (ξ)
                       Vscenario = max       Vframe (t + k).                   (13)
                                     t    w
                                             k=1
       (ξ)
Here Vframe is the frame value recomputed under timing shift ξ, and w is the
averaging-window length in frames. The timing metric compares the realized
timing with the best counterfactual:
                                    (0)                   (ξ)
                        Vtiming = Vscenario − max Vscenario .                  (14)
                                                   ξ̸=0

    In the implementation, CRSV is evaluated on the same finite grid R used for
the spatial-value maps. The weighted field wUPPCFj (t, r) is receiver-specific:
it first estimates whether receiver j can control location r, and then down-
weights locations that are less useful because of throw distance or marker ob-
struction. The set Ωj (t) restricts the average to locations that are feasible under
the receiver-motion and disc-flight assumptions; therefore, Vframe is not an av-
erage over the whole field, but over the reachable receiver–disc meeting region.
    Specifically, the meeting model solves ∥pj + vj u − pd ∥ = vd u for a positive
time u, retaining the largest positive solution as in the reference formulation.
The region is the finite-grid circle centred at pj + vj u with radius ∥vj u∥/2; an
empty or nonphysical region has value zero. We use the original receiver ID to
select its marginal map, retain full precision during aggregation, and compute
Vscenario over complete, consecutive 10-frame windows (w = 10, one second),
without zero padding or bridging invalid frames. The actual offset is excluded
from the alternative maximum, so Vtiming can be positive when actual timing
outperforms every nonzero alternative.
    The high-wUPPCF area ratio used in the Ultimate case study is a com-
plementary field-level summary. For each frame, we compute the fraction of
grid cells whose weighted control value exceeds the fixed cell-level threshold
(τ = 0.7). This ratio measures how much favorable offensive space is available
in the current frame, whereas Vframe and Vtiming focus on the space available to
a detected receiver movement. We also evaluate τ = 0.6 and 0.8. Thresholds
0.3 and 0.4 on the resulting area ratio are descriptive summaries, not optimized
decision boundaries or validated predictors of possession outcomes.

C.3     Counterfactual motion model
For each offensive player, a contiguous interval with the released selected=True
flag defines one movement; t0 and t1 are its first and last frames. We use


SpaceEval: Multi-Sport Spatial Evaluation
IJABC: International Journal of Activity and Behavior Computing                   25


these released intervals without rerunning detection. Initiation-detection code
is publicly available, but its version and settings have not been verified as the
generating provenance of the released flags. Thus, t0 is an operational start
of the supplied movement interval, not an independently re-annotated onset.
The paired defender d(j) is the geometrically nearest defender at t0 , with ties
resolved by the lowest original ID. The counterfactual family applies the same
temporal offset ξ to the trajectories of j and d(j), while all remaining players
and the disc retain their observed trajectories. The receiver–defender pairing is
fixed across offsets. For earlier initiation (ξ < 0), each selected player’s original
movement is replayed |ξ| frames earlier and translated to maintain continuity at
the new initiation point. For delayed initiation (ξ > 0), a short bridging segment
is inserted for each selected player: the player moves linearly from its original
position at t0 using its own average velocity over the preceding one second, after
which its original trajectory is followed with a continuity correction. Thus, ξ is
a shared temporal-shift parameter for the receiver–defender pair.
    In the reported experiments, the temporal offset is restricted to |ξ| ≤ 10
frames. Because UFATrack is sampled at 10 fps, this corresponds to at most
one second of earlier or delayed initiation. Positive ξ denotes a delayed initiation,
while negative ξ denotes an earlier initiation. The bridge uses the preceding 10
frames, converting frame indices to seconds at 10 fps. Player velocities are esti-
mated by backward differences at 10 fps and a five-frame constant-polynomial
smoothing filter; samples exceeding 12 m/s are omitted before the finite-sample
mean. The first derivative uses the first available forward difference, edge win-
dows use the first/last complete window, and an entirely missing velocity window
is assigned zero and logged. Positions are unchanged by velocity estimation.
Shifted-pair velocities are recomputed from their shifted coordinates. Candi-
date counterfactuals are evaluated only within the observed play segment, so
the comparison remains local to the original game context. This counterfac-
tual construction is intentionally conservative: the corresponding defender’s ob-
served movement is shifted by the same prescribed offset, rather than predicted
as a new tactical response. It does not change the thrower’s decision process or
search over alternative receiver routes. Its purpose is to compare the timing of a
receiver–defender pair relative to the remaining observed game context. There-
fore, Vtiming should be interpreted as a timing diagnostic under this paired-shift
assumption, not as a full counterfactual prediction of what would have happened
in the match.
    Each offset is evaluated on [t0 + ξ, t1 + ξ] with the original duration. We
exclude an offset if this interval or its velocity-estimation context exceeds the
observed data, a delayed bridge lacks one second of history, the receiver is an
observed holder, the holder is unknown or belongs to the defense, or no complete
10-frame evaluation window exists. The disc and all non-paired trajectories and
observed holder identities remain fixed. The primary comparison requires all 21
offsets for the same movement; partial families remain in the manifest but are
not mixed into that comparison. Field excursions are reported without clipping
coordinates and examined separately in the boundary sensitivity.



SpaceEval: Multi-Sport Spatial Evaluation
IJABC: International Journal of Activity and Behavior Computing                  26


C.4     BIMOS Framework
BIMOS [14] was designed to address a limitation of OBSO regarding interception
possibilities. OBSO assumes that all players move toward location r rather than
selecting alternate paths that may offer a higher chance for ball interception3 .
BIMOS combines transition and control models:
                            X
                P (G | D) =    P (Gr | Cr , Tr , D)P (Cr ∩ Tr | D).         (15)
                                r∈R

The second term is the Potential Ball Control Field (PBCF), which estimates the
probability that the attacking team delivers and controls the ball upon sending
it to r. PBCF evaluates the dynamically changing ball location at each time
horizon, whereas PPCF uses a fixed target position. The integration is carried
out over 0 ≤ T ≤ Tflight , with fj (t, r, T | s) interpreted as the probability that
player j arrives at the ball location within time T . BIMOS can be extended to
dribbling by adjusting ball speed and the set of attackers, and by combining pass
and dribble components. The soccer mixture used here is specified below and
is a transfer assumption rather than a fit to observed soccer action frequencies.
     The soccer transfer uses a 105 × 68 m pitch and a 50 × 32 grid. The executed
settings are maximum player speed 5 m/s, reaction time 0.7 s, arrival-time
uncertainty 0.45 s, attacking and defending control rates 4.3 s−1 , goalkeeper
control rate 12.9 s−1 , and ball speed 15 m/s. The configured maximum accel-
eration of 7 m/s2 is unused by both integrators. The integration step is 0.04 s
and the probability-mass convergence tolerance is 0.01; OBSO uses a maximum
integration time of 10 s, with step halving on overshoot up to eight times in the
executed accelerated engine. The attacking arrival-time limit is 3.32026 s; the
same defending cutoff is active in OBSO only. In PFF, the model ball origin is
the event actor position. The actor is included in OBSO and pass-control calcu-
lations but receives zero off-ball credit; the dribble component uses the nearest
attacker to the ball origin. Offside filtering uses the maximum of the second-last
defender position, ball position, and halfway line, with a 0.2 m tolerance. BI-
MOS uses pass weight w(d) = max{0.15, 0.85 clip((d − 10)/20, 0, 1)}, where d is
distance in metres and the dribble weight is 1 − w(d). These settings document
the transfer configuration; the weights and distance constants were not cali-
brated from soccer observations. PFF velocities are derived from position/time
differences within each period, with a seven-frame, first-order Savitzky–Golay
filter and rejection above 12 m/s; unavailable derived velocities fall back to zero.
ZIV zeroes the input velocities after derivation and orientation, immediately be-
fore model integration. Entry and exit checks confirm that the zero vectors are
not overwritten; recorded positions and maximum running speed remain un-
changed. Scoring and transition grids are each divided by their own maximum,
with the transition grid multiplying OBSO only.
     The original OBSO study’s complete reference implementation and match-
ing event/tracking data were unavailable for direct reproduction of published
  3 This was partially considered in [26].




SpaceEval: Multi-Sport Spatial Evaluation
IJABC: International Journal of Activity and Behavior Computing                 27


outputs on identical scenes. Comparisons with the original component routines
assess numerical implementation agreement, not independent reproduction of
the published OBSO results.


D     Evaluation Metrics and Datasets
D.1     Evaluation metrics
A receiver run is a contiguous block of released selected frames for one player.
We evaluate maximum Vframe over each observed run and Vtiming only when the
actual run and all 20 nonzero offsets have a valid one-second (10-frame) evalua-
tion window. The separate high-wUPPCF area ratio is the fraction of grid cells
whose normalized offensive team wUPPCF exceeds τ = 0.7. Implementation
and eligibility checks are documented in Appendix B.6.
    For Ultimate, the unit of timing analysis is a selected movement, not an
independent possession. The 20 source possessions contain 61 selected move-
ments in 17 possessions. All 61 provide eligible framewise values, 60 provide a
complete actual 10-frame window, and 43 movements in 16 possessions support
all 21 offsets. There are 1,116 eligible movement–offset combinations per disc-
speed condition; every exclusion is retained in the manifest. We summarize the
actual maximum Vframe over eligible frames and compare Vtiming on the fixed
43-movement cohort. The high-control ratio uses eligible observed frames with
an identified offensive holder and is averaged within successive five-second bins,
including the eligible observed part of a final incomplete bin. Because verified
source-file mappings to OAK/SLC and event outcomes are unavailable in the
released CSVs, these summaries are pooled or identified by source possession,
without inferred team or goal/turnover labels. Movements within a possession
are not independent replicates; we report descriptive sensitivity rather than
inferential p-values.
    For the Ultimate results in Figure 3, the observed maximum Vframe over
all 61 runs has mean 0.5846. The complete 43-run timing cohort has mean
Vtiming = −0.0850 and median −0.0553. Forty-two values are negative and
one is positive; with a numerical reporting tolerance of 0.002, 40 are negative,
two are near zero, and one is positive. Thus, the figure panels use different,
explicitly stated inclusion criteria. These pooled distributions do not support a
comparison of team quality.
    For soccer, scene scores are summed across shots, passes, crosses, and drib-
bles to form team–match indicators. We report pooled Pearson correlations be-
tween current-match indicators and next-match goals, with their absolute values
in Table 2. PFF (TDV) and PFF (ZIV) use the same 87 consecutive-match pairs
across 32 teams, while StatsBomb (ZIV) uses 96 pairs across 32 teams. Pairs
are formed from consecutive scheduled matches without bridging unavailable
observations. A scene score sums the final model values sampled at represented
players’ grid cells. PFF excludes actor and offside credit; StatsBomb includes
the visible actor and disables offside filtering. Shot log loss directly uses these


SpaceEval: Multi-Sport Spatial Evaluation
IJABC: International Journal of Activity and Behavior Computing              28


sums after clipping to [10−15 , 1 − 10−15 ], with natural logarithms and equal
weight per retained shot. PFF positives are the source shot Subtype success
(187 positive labels), not independently verified goal counts. StatsBomb pos-
itives are native Shot outcomes labeled Goal (164). The raw sums are not
independently calibrated probabilities, and the providers’ loss magnitudes are
not directly comparable.
    For the current-match shot and goal baselines and the next-match goal tar-
get, both soccer analyses use full-match StatsBomb event outcomes in periods 1–
4, independently of whether a shot has a retained model snapshot. Shots count
native Shot events, and goals count those with outcome Goal. PFF fixtures
are linked to the corresponding StatsBomb matches, and the player-attributed
counts are aggregated by team; StatsBomb uses the same native event fields di-
rectly. In-match penalties and extra time are included, while penalty shootouts
and own goals recorded outside Shot events are excluded. These counts are dis-
tinct from the PFF shot success flags used for log loss and from goals among
retained snapshots.
    Of the 128 PFF team–match observations, 122 are available after reprocess-
ing the five matches flagged by the slot-coverage audit with 17 tracking slots
per team and identities aligned to the raw PFF jersey order. Six observations
remain unavailable: one includes a participant beyond the 17 stored slots, and
five have retained players without usable tracked positions. France used 18 par-
ticipants in the final. A team–match is available only when every participating
player has a retained slot and at least one usable position. Requiring both
matches in a consecutive pair to be available excludes nine of the 96 scheduled
consecutive-match pairs, leaving the same 87 pairs for TDV and ZIV. No pair
bridges an unavailable match. StatsBomb retains all 96 consecutive-match pairs
under its separately stated snapshot-availability rules.

D.1.1   Soccer uncertainty and velocity sensitivity
The paired-valid samples contain 1,484 PFF shots and 1,412 StatsBomb shots,
each spanning 64 matches. Table 7 reports the mean losses: BIMOS is lower
than OBSO under each protocol. The PFF velocity conditions differ in mean
loss by 0.0304 for OBSO and 0.0024 for BIMOS, retaining the same model order-
ing. These results describe the scoring and clipping protocol in Appendix D.1;
they do not establish calibrated goal-prediction superiority or permit direct
comparison of loss magnitudes between providers.
    For log loss, we resample 64 complete matches with replacement, retaining
all eligible shots and both model outputs within each sampled match. Mean
loss is calculated over sampled shots, not equally weighted match means. We
use 5,000 replicates (seed 47) and 2.5th–97.5th percentile intervals. PFF ve-
locity conditions use identical shots and match draws; StatsBomb is resampled
separately. This preserves within-match dependence but not all repeated-team
or tournament dependence.
    Raw shot scores exceeded one for 13 OBSO and zero BIMOS PFF (TDV)
shots, 14 OBSO and zero BIMOS PFF (ZIV) shots, and 71 OBSO and one


SpaceEval: Multi-Sport Spatial Evaluation
IJABC: International Journal of Activity and Behavior Computing                     29


Table 7: Mean shot log loss and 95% match-cluster bootstrap intervals. Differences
                            are BIMOS minus OBSO.

       Set                   OBSO               BIMOS              Difference
                              0.7629             0.4759             −0.2871
       PFF (TDV)         [0.6205, 0.9129]   [0.4130, 0.5426]   [−0.4373, −0.1447]
                              0.7933             0.4735             −0.3198
       PFF (ZIV)         [0.6463, 0.9530]   [0.4117, 0.5397]   [−0.4779, −0.1702]
                              2.1635             0.3668             −1.7967
       StatsBomb (ZIV)   [1.8000, 2.5767]   [0.3169, 0.4385]   [−2.1919, −1.4421]



BIMOS StatsBomb shots. Clipping these summed scores for log loss is distinct
from excluding scenes with invalid control probabilities.
    Across all 70,478 paired PFF events, mean absolute TDV–ZIV scene-
score changes were 0.003563 [0.003428, 0.003716] for OBSO and 0.002538
[0.002469, 0.002612] for BIMOS; scene-order Spearman correlations were 0.9950
and 0.9659, respectively. Mean grid-cell absolute differences were 0.000230
[0.000225, 0.000235] and 0.000233 [0.000230, 0.000237]. These mean intervals
use the same 5,000-replicate match-cluster scheme. The pooled next-match-goal
correlation changes (TDV minus ZIV) were 0.003521 [−0.000813, 0.007077]
for OBSO and −0.001365 [−0.005230, 0.002657] for BIMOS. Their intervals
resample complete team sequences, preserving existing match pairs without
bridging missing matches. They quantify velocity sensitivity, not uncertainty
intervals for each reported correlation or evidence that either condition is more
accurate.
    For the 1,484 paired PFF shots, mean absolute TDV–ZIV scene-score
changes were 0.012773 [0.011083, 0.014706] for OBSO and 0.006445 [0.005635,
0.007327] for BIMOS; scene-order Spearman correlations were 0.9962 and
0.9676, respectively.     Mean grid-cell absolute differences were 0.000589
[0.000548, 0.000634] and 0.000428 [0.000400, 0.000458]. These mean inter-
vals use the same 5,000-replicate match-cluster scheme. Initial velocity shifts
the effective arrival-model starting position over the 0.7 s reaction interval,
while player-position score sampling and maximum speed remain fixed; small
average effects therefore do not imply that momentum is unimportant in
individual scenes.
    Table 8 retains the absolute correlation point estimates and reports corrected
95% intervals obtained from the signed Pearson-correlation intervals.
    The complete-team-sequence bootstrap samples 32 teams with replacement
in each of 5,000 replicates (seed 47), retaining existing consecutive-match pairs
without bridging missing observations. The PFF conditions use identical re-
sampling draws and the same 87 pairs; StatsBomb uses its own 96-pair sam-
ple. First, we calculate the signed Pearson correlation in each replicate and
obtain its 2.5th–97.5th percentile interval. For example, the PFF (TDV) shot-
count correlation has a signed interval of [−0.1108, 0.1749]. Because it includes
zero, mapping the entire interval through the absolute-value function gives
[0.0000, 0.1749]. For signed intervals that do not include zero, the displayed


SpaceEval: Multi-Sport Spatial Evaluation
IJABC: International Journal of Activity and Behavior Computing                30


bounds are the smaller and larger endpoint magnitudes. Absolute values are
not taken before calculating the signed percentiles.

Table 8: Absolute correlations between current-match indicators at t and goals at
t + 1, with 95% intervals obtained by mapping the signed team-sequence bootstrap
                   intervals through the absolute-value function.

           t/t+1                             Goals
                      PFF (TDV)           PFF (ZIV)        StatsBomb (ZIV)
                          0.1466             0.1479             0.1061
           BIMOS     [0.0000, 0.3097]   [0.0000, 0.3128]   [0.0000, 0.2527]
                          0.1958             0.1923             0.1264
           OBSO      [0.0000, 0.3675]   [0.0000, 0.3645]   [0.0000, 0.2852]
                          0.0399             0.0399             0.0568
           Shots     [0.0000, 0.1749]   [0.0000, 0.1749]   [0.0000, 0.1799]
                          0.1586             0.1586             0.1172
           Goals     [0.0051, 0.2971]   [0.0051, 0.2971]   [0.0000, 0.2644]


    The BIMOS, OBSO, and shot-count intervals include zero in all three sets.
The PFF goal-count intervals exclude zero, while the StatsBomb goal-count
interval includes zero. These are descriptive associations in one tournament.
Resampling complete team sequences preserves within-team match-pair depen-
dence but does not capture all dependence between opponents. A lower bound
of zero for the absolute correlation means that zero remains compatible with the
underlying signed interval; it does not mean that the true correlation is zero.
However, interval overlap is not a test of differences between indicators.

D.2    UFATrack dataset
For the Ultimate domain, we constructed UFATrack from the second quar-
ter of an official UFA match between the Oakland Spiders and the Salt Lake
Shred (score: OAK 4–9 SLC) held on June 27, 2025. The dataset is avail-
able at https://zenodo.org/records/17840132. Broadcast-video synchro-
nization, player tracking, and event annotation are resource-intensive, so the
present release focuses on one complete quarter. The second quarter contains
both scoring and turnover sequences and a marked change in score context, mo-
tivating a diagnostic check of spatial variation within the annotated segment;
the released CSVs do not supply the verified outcome mapping needed for an
outcome-stratified reanalysis. This rationale does not make the quarter rep-
resentative of either team or the league, and no population-level inference is
made.
    The source video is recorded at 30 fps, and the released tracking data are
sampled at 10 fps. The dataset contains approximately 9.5 minutes of effec-
tive play after excluding pulls and offense–defense transition intervals. The
analyzed data contain 20 possession sequences with metric (x,y) coordinates
on a 109.73 m × 48.77 m field. For each frame, the positions of all 14 on-
field players and the disc are provided. Field reference points were annotated
using a custom interface, and player-track identities were manually reconciled


SpaceEval: Multi-Sport Spatial Evaluation
IJABC: International Journal of Activity and Behavior Computing                  31


between the separately recorded left- and right-half views. Manual corrections
addressed tracking-ID switches while retaining the existing bounding-box po-
sitions. The resulting metric coordinates and their correspondence with the
video were reviewed during dataset preparation. These checks do not consti-
tute an independent ground-truth estimate of absolute positional accuracy. The
disc position is assigned to the annotated holder during possession and linearly
interpolated during non-possession intervals. Linear interpolation is an input
representation, not a reconstruction of curved or three-dimensional disc flight.
Moreover, the released holder flags identify a unique holder in 5,713 of 5,728
frames, with an offensive holder in 5,655; the disc coincides with that designated
holder. These flags therefore do not independently identify all true pre-release
or flight intervals. Restricting to offensive-holder frames does not establish that
interpolation is harmless. We instead quantify sensitivity to the hypothetical
disc-speed assumption, while retaining this limitation.
    The released CSVs retain possession segmentation, attack/defense classes,
holder flags, and selected movement intervals, but do not include a verified
source-file correspondence for team names or goal/turnover/foul/timeout
events. Consequently, the reanalysis does not attach such outcome labels or
reuse the earlier outcome-associated counts. The source files match the cited
Zenodo release. Because all observations come from one professional quarter,
this remains a focused diagnostic testbed rather than a population-level sample
of team quality.

D.3     UFA sensitivity analysis
The best offset occurs at the search boundary (ξ = ±10 frames) for 20 of 43
runs. A negative timing value therefore reflects comparison with the best of
several prescribed alternatives, rather than proof of an erroneous decision. The
primary paired-shift model preserves the observed disc trajectory and every
player’s trajectory except those of the receiver and its initially nearest defender;
the restricted defender-fixed check below does not estimate adaptive defensive
behavior.
    Disc-speed sensitivity recomputed both pitch control and the meeting region
at 13.896, 15.44, and 16.984 m/s (−10%, nominal, +10%), using the same
43 complete movement families. Relative to the nominal condition, Spearman
correlations of Vtiming were 0.970 and 0.959, with mean absolute changes of
0.0120 and 0.0117. However, the best offset changed for 16 and 14 movements,
and the maximum absolute change was 0.1083. Thus, overall ordering was
comparatively stable while individual timing prescriptions were not invariant.
Restricting the offset range to ±5 frames on the same cohort gave ρ = 0.904 and
raised mean Vtiming from −0.0850 to −0.0531, as expected when the alternative
set shrinks. A reporting tolerance of ±0.002 is used only to flag numerically
near-zero values; it is neither a confidence interval, a global numerical-error
bound, nor a practical-effect threshold.
    For the high-control ratio, the frame-weighted means at τ = 0.6, 0.7, 0.8
were 0.2721, 0.1461, and 0.0604; possession-mean rankings correlated with the


SpaceEval: Multi-Sport Spatial Evaluation
IJABC: International Journal of Activity and Behavior Computing                    32


nominal ranking at 0.928 and 0.905 for the two alternatives. Nevertheless, the
numbers of possessions ever exceeding an area ratio of 0.4 were 17, 14, and 0.
Absolute threshold-based categories therefore depend strongly on τ , and these
counts are not evidence of a goal association.
    Five of the 43 complete families contained at least one offset in which the
tracked receiver or paired defender lay outside the field during selected frames;
one also did so at the actual offset. The strict all-offsets-in-field subset contained
38 movements. Alternatively, retaining only in-field offsets for the 42 movements
with an in-field actual run left 12–20 nonzero alternatives per movement and
did not change the best offset or timing value, to numerical precision. This
is a restricted-alternative sensitivity, not a full 21-offset cohort. It checks the
selected pair during evaluation, not every player, the feasibility of the bridge,
or all acceleration constraints. Finally, fixing the defender’s observed trajectory
while shifting only the receiver was tested on three deterministic examples (first,
middle, and last complete family). The timing magnitude changed in all three
examples, with a mean absolute change of 0.0226; this limited ablation does not
establish general robustness to defensive responses.
    Figure 5 uses the first complete candidate in file/start-frame order (2_1.csv,
receiver 9, frames 16–33). The example is reproducibly selected, not a recon-
struction of the unidentified run in the earlier figure. The delayed scenario shifts
the receiver and its paired defender by 10 frames (1.0 s). Snapshots show the
same run phase, eight frames after initiation; dotted lines mark this phase in
the lower panels. Blue/red markers indicate offense/defense; enlarged outlined
markers and traces identify the shifted pair, black diamonds the disc, and ma-
genta circles the modeled meeting regions. Lower panels show frame values
and complete one-second means, giving Vscenario = 0.3928 for actual motion
and 0.5318 after delay. Other players and the disc follow their observed tra-
jectories at each scenario frame. This illustration compares prescribed timing
alternatives; it does not predict the thrower’s receiver selection, execution, or
an adaptive defensive response.

D.4     World Cup Soccer datasets
For soccer, the PFF FC’s 2022 World Cup dataset was utilized; the dataset com-
bines broadcast-derived tracking data, event records, and play-by-play player
grades for all 64 matches of the FIFA World Cup Qatar 2022.4 The release
includes match, player, roster, and competition metadata, together with data
specifications. Its time-ordered tracking records provide player and ball po-
sitions across frames, supporting analysis of player motion as well as event
context. The spatial evaluation uses the event and tracking components; the
supplied player grades are not used.
    In addition, the analysis uses StatsBomb event data and associated 360
freeze-frames from the same 64-match 2022 World Cup tournament.5 The event
  4 https://www.blog.fc.pff.com/blog/pff-fc-release-2022-world-cup-data
  5 StatsBomb 2022 World Cup data release.




SpaceEval: Multi-Sport Spatial Evaluation
IJABC: International Journal of Activity and Behavior Computing                  33


records describe on-ball actions and their outcomes, while the 360 data provide
the locations of visible players around selected events. Unlike continuous track-
ing, these event-linked snapshots do not provide continuous player trajectories,
and player visibility and snapshot availability vary across events. PFF track-
ing and StatsBomb 360 are therefore treated as separate datasets with different
temporal and spatial coverage.
    The soccer evaluation comprises three sets: PFF (TDV), PFF (ZIV), and
StatsBomb (ZIV). PFF (TDV) uses continuous tracking with player velocities
derived from consecutive positions. PFF (ZIV) uses the same eligible PFF
scenes with all initial player velocities set to zero, holding positions, player in-
clusion, grid, and model parameters fixed. StatsBomb (ZIV) uses event-linked
360 freeze-frames with zero initial player velocity because continuous player tra-
jectories are unavailable. The two PFF sets provide a controlled comparison of
the initial-velocity assumption, while StatsBomb provides a separate snapshot-
based evaluation.
    The soccer evaluation uses separate PFF continuous-tracking and StatsBomb
360 datasets from the 64-match, 32-team 2022 World Cup. Both include shots,
passes, crosses, and dribbles from periods 1–4, including in-match penalties and
extra time but excluding penalty shootouts. PFF events are linked to their un-
shifted Start Frame; precise timing before shot contact was not independently
verified. PFF shot identifiers combine match ID and the original, zero-based
event-row number. StatsBomb events are matched to their 360 freeze-frames
by event UUID, with no additional temporal offset, and the event location sup-
plies the model ball origin. StatsBomb coordinates are converted from 120 × 80
provider units to a 105 × 68 m pitch. In StatsBomb, a cross is a Pass event
marked as a cross; the remaining included categories use Shot, Pass, and Drib-
ble labels. Carry events are not included.
    PFF retains 70,478 of 71,522 selected events, including 1,484 of 1,559 shots.
The 1,044 omitted events comprise 801 linked frames outside the tracking range,
158 without a usable actor position at the linked frame, 76 with an event–
tracking period mismatch, and 9 whose actor is absent from the retained tracking
slots. All 70,478 usable snapshots are analyzed, including 2,854 with fewer
than 11 represented players on at least one side; the remaining 67,624 have 11
represented players per side. The retained exports store up to 17 players per
team across a match. France used 18 participants in the final, so its full roster
cannot be represented within that limit. Of 1,995 player appearances, 13 lack a
usable model representation (one outside the retained slots and 12 with no usable
tracked position). PFF uses on-pitch actor and visible defending-goalkeeper
checks, appearance windows, and offside filtering with a 0.2 m tolerance; the
actor receives zero off-ball credit.
    StatsBomb retains 59,960 of 71,761 selected events, including 1,412 of 1,453
shots. Omitted events comprise 11,479 without a 360 snapshot, 151 without a
visible defender, and 171 with invalid model control probabilities. Both models
use the same retained scenes; invalid control probabilities are not clipped into
validity. Visible-player counts range from one to 11 per side, with median eight;
only five usable snapshots contain 11 visible players on both sides. A missing


SpaceEval: Multi-Sport Spatial Evaluation
IJABC: International Journal of Activity and Behavior Computing                    34


visible goalkeeper is retained without inventing a position. The actor is included
in scene totals, offside filtering is disabled, and initial velocities are zero. These
provider-specific rules, visibility limits, and outcome labels preclude treating
PFF and StatsBomb as interchangeable samples.




SpaceEval: Multi-Sport Spatial Evaluation
