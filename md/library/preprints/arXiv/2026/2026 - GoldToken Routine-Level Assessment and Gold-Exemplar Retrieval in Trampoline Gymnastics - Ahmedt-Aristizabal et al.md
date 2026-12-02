<!-- source: library/preprints/arXiv/2026/2026 - GoldToken Routine-Level Assessment and Gold-Exemplar Retrieval in Trampoline Gymnastics - Ahmedt-Aristizabal et al.pdf -->
<!-- item: https://arxiv.org/abs/2612.01068 -->
<!-- authors: David Ahmedt-Aristizabal, Mohammad Ali Armin, Abdelwahed Khamis, Leo Lebrat, Clinton Fookes, Simon Denman, Lars Petersson -->
<!-- machine conversion from the stored PDF via pdftotext, 2026-12-02; equations, tables and figures are NOT preserved - consult the PDF for those -->

# GoldToken: Routine-Level Assessment and Gold-Exemplar Retrieval in Trampoline Gymnastics

                                            GoldToken: Routine-Level Assessment and Gold-Exemplar
                                                      Retrieval in Trampoline Gymnastics

                                          David Ahmedt-Aristizabal1,2 , Mohammad Ali Armin1 , Abdelwahed Khamis1,2 ,
                                                Léo Lebrat1,2 , Clinton Fookes2 , Simon Denman2 , Lars Petersson1
                                                                                   1
                                                                                 CSIRO, Australia.
                                                                2
                                                                    Queensland University of Technology, Australia.
arXiv:2612.01068v1 [cs.CV] 1 Dec 2026




                                                                                          Abstract
                                             Action quality assessment (AQA) commonly estimates routine-level performance scores from video,
                                             but these scores do not identify individual movements that may warrant closer examination. In
                                             trampoline gymnastics, official total and execution scores provide routine-level supervision, while
                                             element-level deduction annotations are unavailable. We investigate what can be recovered from
                                             these scores and whether gold-exemplar comparisons can support the review of individual elements.
                                             GoldToken automatically segments routines and extracts element-level motion descriptors. It
                                             separates a reference-free model trained to estimate official total scores from an element-review
                                             branch trained on routine-level execution marks. The review branch ranks elements by their
                                             deviations from reference memories organised by automatically estimated element classes, and
                                             retrieves comparison examples from training routines selected using execution-score rankings
                                             within the competition and round. We evaluated 201 routines from 79 athletes using repeated
                                             athlete-grouped cross-validation, alongside a separate controlled synthetic study. Adding motion
                                             to routine content yielded a mean absolute error of 4.78 versus 4.97 points (95% confidence interval
                                             for the paired difference: −0.45 to 0.06), while reference comparisons provided no clear scoring
                                             advantage. Motion retained a modest adjusted association with execution, but selected element
                                             deviations showed no clear association with execution. In the synthetic study, quality rankings
                                             depended on the assumed feature–quality relationship and were similar with and without routine-
                                             score supervision. GoldToken provides candidate elements and reference comparisons for further
                                             examination, but without element-level deduction labels, these outputs cannot be interpreted as
                                             verified execution errors, and their practical value for coaching remains to be established. [Project
                                             website]

                                             Keywords: Trampoline gymnastics, Action quality assessment, Sports performance analysis,
                                             Routine-level score supervision, Gold-exemplar retrieval, Computer vision




                                        1 Introduction
                                        In individual trampoline gymnastics, a complete routine contains ten consecutive elements. The total
                                        score combines difficulty, execution, time of flight and horizontal displacement, with penalties applied
                                        following explicit technical guidelines [6]. These routine-level marks summarise performance, but do
                                        not identify individual mistakes in execution. To obtain finer detail in understanding performance,
                                        coaches use video analysis to revisit movements and compare performances that are otherwise difficult
                                        to assess in real time. Video feedback and self-modelling have also been shown to support skill learning
                                        in studies of young gymnasts and children learning trampoline skills [3, 14]. These findings motivate
                                        tools that organise video comparisons, though do not address whether automatic selections identify
                                        meaningful execution differences.
                                            In computer vision, action quality assessment (AQA) estimates performance scores from video.
                                        Multitask approaches combine score prediction with action recognition and commentary generation [12].


                                                                                              1
                          Whole routine                                                           GoldToken
                                                                       Video
       1    2      3      4     5       6    7      8      9      10           1   2     3    4     5     6    7    8     9    10


                          Total points lost                                                                        Inspect
                              0.6 points                                                                           Element 8
                                                                                                                   (double straddle)
                                    ?
                         Possible allocations
                  −0.3                             −0.3                                                            Compare
                                    or                                                                             Retrieved example
           −0.2                      −0.2                 −0.2                                                     same class
                                    or
                         −0.4               −0.1                 −0.1          From a high-execution routine
Fig. 1: One routine score, many possible explanations. A complete trampoline routine comprises
ten consecutive aerial skills, called elements. The left panel illustrates how a hypothetical loss of 0.6
execution points could arise from different distributions of deductions across elements, which are
not identified by the routine-level execution mark. The right panel illustrates how GoldToken uses
video-derived motion descriptors and routine-level execution supervision to select elements for review
and retrieve comparisons from high-execution training routines. Element 8 (double straddle) provides
an example of this process. These comparisons support visual inspection but do not establish whether
a selected element contains an execution fault.

Reference-based methods also use comparisons between performances: CoRe predicts relative scores
between videos with shared attributes, such as action category and difficulty [17]; whereas FineDiving
uses annotated action procedures to align query and exemplar performances [16]. Reference comparison
is therefore an established AQA strategy. Recent gymnastics-specific work, such as FineGrade [10],
combines fine-grained action annotations with verified official difficulty, execution, neutral-deduction
and total scores at the event level. However, these annotations do not provide verified execution
deductions for individual elements. Accurate routine scores and fine-grained action annotations
therefore do not, by themselves, establish whether differences between individual elements reflect
execution quality. Our focus is this distinction when supervision is available only at routine level and
elements are identified automatically.
    Trampoline-AQA provides public competition videos and routine-level annotations for examining
this question [11]. A high routine total may reflect completion, greater difficulty, better execution,
or a combination of these factors. Selecting references by total score can therefore favour difficult
routines without ensuring that their individual elements are well executed. Execution marks provide a
more direct basis for reference selection, but they still summarise performance across an entire routine,
without identifying which elements incurred deductions (Fig. 1). Moreover, differences between the
motion descriptors of a query element and a reference may arise from imperfect element classification,
variations in movement style or camera viewpoint, and errors in motion reconstruction. Consequently,
these comparisons can highlight elements for further examination, but their deviations cannot be
reliably interpreted as execution errors.
    We therefore ask: To what extent can routine-level score supervision support total-score estimation
and gold-exemplar review of individual elements, and how do model design and errors in automatic
element processing affect the interpretation of these outputs?
    GoldToken represents automatically segmented elements using compact motion descriptors, termed
element tokens (Fig. 2). The framework separates two tasks. A reference-free branch estimates official
total scores from routine content and motion. An element-review branch learns from routine-level
execution scores, ranks elements by their deviations from reference groups, and retrieves similar exem-
plars. Gold-exemplar memories contain elements from training routines selected using execution-score
rankings within competition and round. The selected elements are then pooled into reference memories
organised by automatically estimated coarse element class, allowing retrieval across competitions and
rounds. Final-score-only and alternative reference-selection variants remain comparison conditions.
The framework also reports prediction intervals for routine scores. A separate rule withholds ele-
ment review when the analysed element count is inconsistent with a complete routine, or the motion
descriptors differ markedly from the training data. Our evaluation uses 201 routines from 79 athletes
across four international competitions, with athletes separated between training and testing. The
study makes three contributions:


                                                                           2
Table 1: Analysed routines by competition and round. YOG, Youth Olympic Games; OG, Olympic
Games; AG, Asian Games. Completion is defined by the official count of ten elements. Athletes are
counted once within each row, but may appear in several rounds or competitions. The final row reports
the 79 distinct athletes.
         Competition               Round             Routines       Women   Men   Complete   Interrupted   Athletes
         Buenos Aires 2018 (YOG)   Final                  16            8     8         15            1         16
         Tokyo 2020 (OG)           Qualification 1        32           16    16         29            3         32
                                   Qualification 2        32           16    16         21           11         32
                                   Final                  16            8     8         15            1         16
         Hangzhou 2022 (AG)        Qualification 1        16            6    10         12            4         16
                                   Final                  11            3     8          9            2         11
         Paris 2024 (OG)           Qualification 1        32           16    16         26            6         32
                                   Qualification 2        30           14    16         22            8         30
                                   Final                  16            8     8         14            2         16
         All                                             201           95   106        163           38         79



1. A video-analysis framework that separates total-score estimation from gold-exemplar retrieval for
   element review, allowing the two outputs to be evaluated independently.
2. An analysis of the roles of routine content, motion, and reference selection in public trampoline
   videos, including sensitivity to scoring conditions and automatic element recognition.
3. Complementary diagnostics comprising a separate synthetic study of element-quality recovery and
   real-data checks of selection stability, prediction intervals, and sensitivity to processing errors.

2 Materials and Methods
2.1 Study design and dataset
We used Trampoline-AQA, a public dataset of competition videos and routine-level annotations [11].
Of the 206 available routines, 201 produced at least one automatically parsed element and were
included. The five excluded routines were from the women’s competition at the Hangzhou 2022 Asian
Games, where the parser detected at most one flight per routine. Reported performance is therefore
conditional on obtaining at least one parsed element. The analysed sample comprised 95 women’s
and 106 men’s routines performed by 79 athletes from 28 nations. It covered qualification rounds and
finals at the Buenos Aires 2018 Youth Olympic Games, Tokyo 2020 Olympic Games, Hangzhou 2022
Asian Games, and Paris 2024 Olympic Games. Each routine was analysed from a single broadcast
view. The video files analysed in this study were 1920 × 1080 pixels at 25 frames per second. The
dataset labels a single primary view for every routine and records no camera position, so viewpoint
could not be examined as a factor. Table 1 summarises the sample. We matched each routine to
the official competition results, including difficulty, execution, time of flight, horizontal displacement,
penalties and total score. All 201 execution marks agreed with the official records. Three stored totals
differed and were replaced by the official values throughout the analysis. Official records identified 163
complete routines with ten credited elements and 38 interrupted routines with two to nine elements.
Official counts were used for evaluation and explicitly identified diagnostic comparisons; they were not
inputs to the main video-based models.

2.2 Scoring context and available supervision
For individual trampoline, the total score is
                                            Y = D + E + T + H − P,                                                    (1)

where D is difficulty, E is execution, T is time of flight, H is horizontal displacement, and P denotes
penalties [6]. The records used here provide execution marks for whole routines, without element-
level labels. Interrupted routines receive credit for fewer elements, affecting several score components.
Total-score prediction therefore depends on routine completion, content, and execution. Scoring
conditions also varied across rounds. Under the earlier Code of Points, the first qualification routine
had special requirements and only selected elements contributed to difficulty [5]. This applied to the
first qualification round at Tokyo 2020. Competition and round were consequently included as context
variables, and execution-based reference selection was performed within each competition and round.
GoldToken uses routine-level score supervision: the score-estimation branch learns the official total,


                                                                3
 Aerial skill
 Element 8                                    ···                                      ···
 single view


 3D motion
 SMPL-X
 12 frames/s


                            1       2         3       4           5        6       7         8         9   10
Element
                          double double   triple    double      triple    single double double double double
descriptors
                           tuck   tuck     tuck      tuck        tuck    straddle tuck straddle tuck straddle



                                                                      Review branch              Score branch
     Training routines                            Double straddle                                Total score
   Within competition / round                       gold memory

Round A
                                                      (E)
                                          Query z8
Round B                                       r8
                                                                mg8

        Execution rank

               Select 3 elements to inspect                                Gold-exemplar retrieval

               1 2 3 4 5 6 7 8 9 10                                              3 nearest per model

                     Query movement                                             Retrieved example




     Query token zi
                    (E)
                                        Gold reference                     Class mean mgi
     Selection distance ri              Reference distance dij             Review eligibility
Fig. 2: GoldToken predicts a routine’s score and identifies movements for review. Video is
converted into 3D motion and element descriptors; element 8 (double straddle) illustrates the process.
The score branch predicts the total and its uncertainty. The review branch selects three elements
that differ most from their class’s gold-reference average, then retrieves similar examples from high-
execution training routines. Five models combine their results. The bottom sequences support visual
inspection, without frame alignment or automatic fault diagnosis. Diamonds indicate review eligibility.


while the element-review branch learns the official execution mark. Element boundaries and coarse
classes are estimated automatically. Neither branch uses manual element-quality annotations.

2.3 Automatic element extraction and motion representation
Fig. 2 summarises the pipeline. The athlete was tracked through each video, and PromptHMR [15]
reconstructed body motion using the SMPL-X model [13]. The motion-analysis stream was sampled
at 12 frames per second. An automatic parser identified elements and estimated rotation and body


                                                            4
position. Bed contacts were detected as local maxima of the vertical image position of the tracked
athlete’s bounding box, and the intervals between consecutive contacts were considered flights. A
flight counted as an element when the body’s net somersault rotation, measured from the 12-frame-
per-second orientation, reached 0.45 turns; the routine was the contiguous run of such flights, which
excludes preparatory jumps and the out-bounce. Each element spanned from two frames before its
take-off to two frames before the next take-off. Its first and last three frames were labelled take-off and
landing, and the frames between them formed the flight phase. Somersaults and twists were counted
using orientation measurements at the video’s native frame rate. For this, PromptHMR was run a
second time on every frame of the 25-frames-per-second source videos, and each flight was mapped
onto these frames by time. The sequence of 3D body orientations was smoothed using a rotation-aware
filter; somersaults were counted as the winding number of the body’s long axis in its main rotation
plane, and twists as the accumulated rotation about the long axis. Counts were rounded to quarter
somersaults and half twists, and the sign of the somersault rotation gave the direction. Body position
was estimated from hip and knee angles during flight, at its most flexed frame: straddle when the hip
angle was below 135◦ and the angle between the thighs above 45◦ ; otherwise tuck when both hip and
knee angles were below 135◦ , pike when only the hip angle was below 135◦ , and straight in all other
cases.
     Coarse class labels were formed by combining estimated somersault count with body position:
tuck, pike, straight or straddle. The approximate tariff of an element was 0.1 points per quarter
somersault plus 0.1 per half twist, with 0.1 added for each somersault beyond the first in pike or
straight elements of two or more somersaults, a simplified form of the Code of Points tariff. Twist
count therefore entered the tariff, but neither twist count nor direction entered the coarse class, with
15 such classes considered in the analysed data. These classes therefore do not identify complete
Fédération Internationale de Gymnastique (FIG) skills, and were not checked against competition
cards. A predicted straddle somersault, for example, may reflect leg separation or a parsing error. The
parser identified 1799 elements across the dataset, of which 1732 had usable motion descriptors. For 67
elements, the automatically detected intervals were too short to contain any flight-phase frames after
separating the take-off and landing phases. Consequently, motion descriptors could not be computed
for these elements. Fifty-three routines contained at least one such element. Throughout the paper,
parsed elements contribute to routine-content counts, while analysed elements have motion descriptors
available for modelling. We considered 36 candidate representations containing 4–40 measurements per
element. Five feature families described engineered kinematics, body orientation, joint positions during
flight, frequency summaries of motion, and engineered measurements combined with body posture.
Examples included estimated height, horizontal displacement, duration, joint angles and rotation.
The candidate representations and their preprocessing procedures are described in Supplementary
Section S2.1. All data-dependent transformations, including feature standardisation, skill-specific
adjustments and principal-component analysis, were fitted using the corresponding training partition.
     Of the 36 candidate representations, 30 were derived from five engineered and pose-based feature
sources, each reduced to 4, 8 or 16 principal components, with or without an adjustment for parsed
skill identity. This adjustment used ordinary least-squares regression to remove the fitted skill-specific
mean from each measurement before principal-component analysis. Skill identity was defined by
somersault direction, quarter somersault count, half-twist count and body position. The remaining six
candidates comprised two engineered-feature representations (with and without the skill adjustment)
and four frequency-based representations. Let x  ei denote the measurements of element i, standardised
using the fitting elements. Every representation was P then centred on the coarse class, ui = x   e i − µ gi ,
where gi is the predicted coarse class, and µg = ( i∈g x    ei + κ x̄)/(ng + κ) with κ = 5 is the mean of
the ng fitting elements of class g , shrunk towards the overall mean x̄ of the fitting elements. A class
without fitting elements takes x̄.
     A supervised projection compressed these measurements into an element token. Let tv(i) be the
training target of the routine containing element i, and let t̄ denote the mean of the target over the
fitting routines, each routine counted once rather than once per element. With n fitting elements, we
formed
                                     n                        n
                                 1X                        1X
                            C=          ui u⊤
                                            i ,    M=            (tv(i) − t̄)ui u⊤
                                                                                 i .                     (2)
                                 n i=1                     n i=1

The projection directions satisfy

                                     Mpj = λj Cϵ pj ,       zi = P⊤ ui ,                                  (3)


                                                      5
where the columns of P are the eigenvectors with the smallest eigenvalues. The regularised matrix
Cϵ = C + ϵ tr(C) I/d, with ϵ = 10−3 and d the number of measurements, keeps the problem well posed
when measurements are collinear or constant, and the eigenvectors are scaled so that P⊤ Cϵ P = I.
The number of retained dimensions (three, five or eight) was selected through athlete-grouped inner
validation, minimising prediction MAE for the corresponding routine-level target (Section 2.6). This
construction favours directions whose squared deviations are associated with lower routine-level targets.
It uses the same routine target for all elements belonging to that routine, without assigning an element-
level quality label. Separate projections used official totals for score estimation and official execution
marks for element review. All learned scaling, centring, dimensionality reduction and projection steps
were fitted within the relevant training partition.

2.4 Routine-level score estimation
The routine-content descriptor cv contains the parsed element count, counts of each coarse class and
the summed approximate difficulty tariff. It also includes competition, round and the women’s or
men’s competition category. These counts use all parsed elements, including those without usable
                                                                                      (Y )
motion descriptors. Let Nv be the number of analysed elements in routine v , and let zi be a token
obtained from the total-score-supervised projection. The estimator combines routine content with the
sum and mean of its tokens:
                                            "     Nv          Nv
                                                                        #
                                          ⊤
                                                 X    (Y ) 1  X    (Y )
                             Ybv = bY + wY cv ;      zi ;        z        .                       (4)
                                                 i=1
                                                           Nv i=1 i

Coefficients were fitted by ridge regression [7]. This estimator uses no reference comparisons. A
content-only ridge model assesses the additional information carried by motion. The reference-free
configuration was selected after examining the component comparisons. Its adoption as the framework’s
score estimator was therefore an exploratory decision. All 201 routines had at least one analysed
element, so Nv ≥ 1 in Equation (4). The simulated removal of elements in Section 2.9 also kept at
least one analysed element per routine.

2.5 Gold-exemplar retrieval for element review
                                 (E)
The review branch uses tokens zi learned from routine-level execution marks. Each training routine
received the percentile rank of its execution mark within its competition and round. For candidate
reference fractions of 20%, 30% and 40%, the selection cutoff was respectively the 80th, 70th or
60th percentile of these ranks pooled across all training routines. Routines at or above the cutoff
supplied reference elements. The reference fraction was selected through the inner-validation procedure
described in Section 2.6 and applied to the final review branch. The selected routines were then pooled:
the memories are organised by coarse class only, so a query element is compared with, and retrieves,
reference elements from any competition and round in the training data, but never from a test athlete.
For coarse class g , the gold memory Mg contains the corresponding tokens from these routines, with
mean mg . For an element assigned to class gi , its deviation vector and magnitude are
                                          (E)
                                  ∆i = zi       − mgi ,   ri = ∥∆i ∥2 ,                               (5)

If a class has no reference elements, the pooled reference memory is used: its mean replaces mg and
retrieval searches all reference elements. A ridge model estimates routine execution from routine
content, the sum and mean of the deviation vectors, and the summed deviation magnitudes within
each class. This routine-level objective determines the representation and model settings. Element
selection uses deviation magnitude, which is neither an estimated deduction nor a signed contribution
to the predicted score. For a single model, the three elements with the largest magnitudes are selected.
Exemplars are retrieved by Euclidean distance between the query token and entries in its reference
memory. The final element-review ensemble combines five models, each fitted using four-fifths of
the outer-training athletes. These subsets came from an athlete-grouped five-fold split of the outer-
training athletes, stratified by completion, and each model repeated the selection of representation and
settings (Section 2.6) on its own subset. Each model’s magnitudes are divided by its mean magnitude
over training elements, then averaged across models. The three largest averaged values determine
the elements selected for review, with ties broken by element order. For each selected element, the
models also rank their three nearest references. These lists are combined using a Borda count: a


                                                     6
model’s first, second and third references receive 3, 2 and 1 points. A reference is identified by its
routine and element number, which are the same in all five models because they index the same
parsed elements. A reference that is not among a model’s three nearest, including one outside that
model’s memory, receives no points from that model. Points are summed over the five models, and
the three highest-ranked references are retained, with ties broken by their original order in the dataset
(routine index, followed by element number). This combines reference identities across models without
directly comparing distances from different learned representations. Here, “gold” denotes selection
from routines with high execution marks; it does not certify the execution of every reference element.


2.6 Training, model selection and comparison conditions
Evaluation used five-fold cross-validation grouped by athlete, repeated five times with different
groupings (random seeds and split identifiers in Supplementary Section S1). Complete and interrupted
routines were balanced across folds. Each routine received five test predictions, each from a model
trained without that athlete’s routines. Competition and camera-source independence were not enforced.
Within each outer training set, three-fold athlete-grouped validation selected the motion representation
and model settings using mean absolute error (MAE) on the relevant target: total score or execution
mark. Representation selection initially used six learned motion groups, a 30% reference fraction
and five projection dimensions. Subsequent selection considered four, six or eight groups, reference
fractions of 20%, 30% or 40%, and projection dimensions of three, five or eight. Ridge penalties were
selected from 13 candidates by leave-one-out validation on training routines; this penalty-selection step
was not grouped by athlete. Matched component comparisons reused the representation and settings
selected for the full reference model. They therefore assess component changes under shared settings,
rather than the best independently optimised version of every comparator. Total-score comparisons
included: i) routine content alone; ii) routine content and motion, without references; iii) routine
content and reference deviations, using learned motion groups and references selected by total score;
and iv) variants using content-adjusted reference selection, coarse element classes, random references
or one pooled memory.
    For content-adjusted selection, the training routines were divided into five athlete-grouped folds.
Each routine received a content-only prediction from a ridge model fitted on the other four folds.
Reference routines were then ranked by the difference between their official total and this out-of-fold
prediction. Random-reference comparisons filled each group’s memory with randomly drawn training
elements, as many as the score-based rule would have selected for that group. The pooled-memory
comparison used a shared reference memory instead of separate memories for element groups. Learned
motion groups were formed by clustering training tokens, followed by balanced assignment and
temporal smoothing. These groups describe clusters of whole-element descriptors, not verified phases
within an element. The coarse-class comparator instead used the automatically estimated somersault-
count and body-position categories. Review comparisons used total-score supervision with references
selected by totals, and execution-score supervision with references selected by totals, randomly, or by
execution marks within competition and round. Single-model and five-model outputs were compared.
    Every fitted step used only the routines of the corresponding training partition. Standardisation,
removal of per-skill means, principal components, class means, projections, motion groups, reference
selection and memories, ridge readouts, novelty thresholds and interval quantiles were fitted on the
inner-fit routines during selection, and on the outer-training routines, or their proper-training and
ensemble subsets, for the final fit (Supplementary Table S1). For the review branch, the motion
representation and model settings were selected through inner validation using a learned-group model
trained on execution marks, with references selected by total score. The selected representation and
applicable settings were then used in the final review configuration, which employed coarse-class
memories and execution-based reference selection. These settings were not independently optimised for
the final review configuration. The parser and routine-content counts involve no fitting; the parser’s
fixed rules were developed on the same broadcast videos without using the scores. The search for the
ridge penalty is the only model-selection step that was not grouped by athlete.
    A separate diagnostic supplied official element count and completion status, first alone and then
alongside each model’s usual inputs. This assessed the effect of element-count errors using information
unavailable to the main video-based system. The configuration and choice of score estimator were
refined after examining analyses of the same dataset. Each outer test fold contains athletes excluded
from model fitting, but these development choices were not evaluated on a separate, untouched dataset.
This also applies to the pool of 36 candidate representations, which was assembled in earlier work that


                                                   7
compared features partly by how well they separated elements of high- and low-execution routines in
these data; the nested selection chooses among the candidates within each fold, but the pool itself is
not independent of the scores. Supplementary Section S1.2 provides further details on the exploratory
development of the pipeline and its implications for interpreting the evaluation results.

2.7 Prediction intervals and availability of element review
Nominal 90% score intervals used split conformal prediction [1, 9]. Within each outer training split,
two-thirds of the athletes were used to fit the interval estimator, and one-third were used to obtain
calibration errors. The calibration third was one fold of an athlete-grouped three-fold split of the
outer-training athletes, stratified by completion. The whole procedure of Section 2.6, including the
choice of representation, settings and ridge penalties, was repeated on the proper-training athletes
alone; the calibration athletes contributed only their absolute errors and were not used for fitting or
selection. Calibration errors were grouped by the number of analysed elements: ten or more versus
fewer than ten. Although an official trampoline routine contains at most ten elements, the automatic
parser could overestimate this count, resulting in more than ten analysed elements. For calibration
group g , the interval was
                                     I0.90 (v ) = [Ybv − qg , Ybv + qg ],                           (6)
where qg is the ⌈0.90(ng + 1)⌉-th smallest absolute error among the ng calibration routines. Groups
with fewer than nine calibration routines used the pooled calibration value, as nine is the minimum
sample size for a finite 90% split-conformal quantile under this rule. In the official-count diagnostic,
groups instead followed official completion status. Coverage and width were evaluated on held-out
athletes. Split conformal coverage is guaranteed when calibration and test routines are exchangeable.
Calibration and test athletes were disjoint, but routines of the same athlete are correlated, the folds
were stratified by completion, and the calibration groups were small (on average 24 routines with at
least ten analysed elements and 29 with fewer per fold). The nominal level is therefore approximate,
and coverage was measured on held-out athletes with athlete-bootstrap confidence intervals. Point-
prediction errors from this experiment are reported separately because fewer athletes were used for
fitting than in the main score-estimation evaluation. The pooled-calibration comparator used one
calibration-error distribution without separating routines by analysed element count. A training-
group mean baseline replaced the fitted score estimator with group-specific mean training totals and
calibrated errors around those predictions. We also evaluated a quantile-based interval comparator:
conformalised quantile regression with gradient-boosted quantile models of the total, using the score
estimate, the mean deviation from the references, and the novelty score as inputs, fitted on the
proper-training routines and conformalised on the calibration routines.
    Element review follows a separate rule. It is displayed only when exactly ten elements have usable
descriptors and at least three of the five review models pass a novelty check. For each model, token
coordinates are centred and scaled using the mean and standard deviation of all its fitting tokens.
Element novelty is the Euclidean distance from the training centre in these standardised coordinates,
and routine novelty is the mean of its element distances. The threshold is the 95th percentile of
routine novelty among outer-training athletes excluded from fitting that ensemble member. Novelty
is measured against the full training representation, not only the gold memory. Routines failing the
review rule still receive a score estimate and interval, but element selections and exemplar comparisons
are withheld. Passing this rule does not establish that a selected element contains an execution error.

2.8 Outcome measures and statistical analysis
Score estimation was evaluated using MAE, root mean squared error (RMSE) and Spearman’s rank
correlation (ρ). Metrics are reported as mean and standard deviation across the five cross-validation
repeats. The 25 test folds were not treated as independent repetitions. For paired MAE comparisons,
each routine’s absolute errors were averaged across repeats before calculating differences between
models. Confidence intervals used 2000 bootstrap resamples of athletes, retaining each athlete’s
routines and repeated predictions together [4]. Five contrasts compared the learned-group reference
model with the content-only model, reference-free motion model, and the content-adjusted, coarse-class
and random-reference variants. Two-sided bootstrap tail probabilities were adjusted using Holm’s
method [8], separately for all routines and complete routines only. A reference margin of 0.25 score
points, approximately half the median gap between consecutive complete routines in the competition
finals, helped interpret effect sizes. This was an interpretive reference, not a formal equivalence criterion.
The later choice of the reference-free model as the framework’s score estimator was exploratory.


                                                      8
    To examine execution information in the total-score model, its motion contribution was defined as
its prediction minus the content-only prediction. Partial Spearman correlations with official execution
marks were calculated on complete routines, adjusting for the content-only prediction and, in further
analyses, difficulty and scoring conditions. The primary element-review analysis used complete routines
that met the review criteria. We correlated the summed deviations of the three selected elements with
routine execution marks, adjusting for difficulty and competition round. Associations were examined
within individual test folds and after averaging each routine’s outputs across repeats. Within-fold
correlations were averaged across the 25 folds. Because folds contained few routines per round, their
scoring-condition adjustment used an indicator for Tokyo’s first qualification round. Analyses of
averaged outputs used competition and round. These summaries differ in both aggregation and
adjustment and are reported separately, with athlete-bootstrap confidence intervals.
    Review checks examined reference-source competitions and score percentiles, selection frequencies
by element position and class, and selection of the last analysed element in interrupted routines.
Agreement between learned motion groups and automatic coarse classes was summarised using
normalised mutual information and same-class retrieval frequency.
    Selection stability was measured using the mean pairwise Jaccard overlap of the three selected
elements across five repeats (ten pairs per routine). The chance baseline was the expected overlap of two
independent random selections of three elements without replacement, accounting for each routine’s
number of analysed elements. For the positional diagnostic, the chance probability of selecting the last
analysed element was 3/n, where n is the number of analysed elements. The chance-adjusted difference
compared interrupted and complete routines after subtracting this probability. Both analyses included
the 186 routines with at least four analysed elements; confidence intervals used athlete bootstrap.
    Automatic element counts were compared with official counts. For complete routines with ten
parsed elements, we compared the approximate difficulty tariff with official difficulty and the flight-
time proxy with official time of flight. The tariff analysis excluded Tokyo’s first qualification round
because its difficulty-scoring rules differed. The flight-time proxy sums intervals between detected bed
contacts and can include contact time. Agreement was assessed using Bland–Altman analysis [2], with
a pre-specified tolerance of ±0.5 s for the flight-time limits of agreement.
    Pearson correlations described associations among official score components and between totals
and official element counts.

2.9 Controlled synthetic diagnostics and simulated pipeline errors
This controlled experiment was intended to examine the information available for recovering hidden
element quality under specified generating assumptions, rather than to reproduce or validate the
GoldToken element-review algorithm. The synthetic study examined a simplified problem in which
element features, hidden qualities and aggregate routine scores were generated directly. It was separate
from the competition-video pipeline and did not test video reconstruction or the revised review
ensemble. Hidden element qualities were withheld from the score-supervised estimator and used to
evaluate its quality rankings. Each generated dataset had a bank of N element types. Type m has a
difficulty Dm ∼ U (0, 10), known to every model, and a hidden centroid µm ∼ U ([0.15, 0.85]5 ) in a
five-dimensional feature space. A routine draws a performer class c (low, medium or high, each with
probability one third), a length L, and L element types uniformly with replacement. Each element i
then receives a hidden quality and observed features,
                                             fi = clip[0,1] µmi + σ0 e−βqi εi , εi ∼ N (0, I5 ),
                                                                            
           qi ∼ Beta q̄c κc , (1 − q̄c )κc ,                                                         (7)

with (q̄c , κc ) equal to (0.30, 12), (0.55, 4) and (0.85, 25) for the three classes and σ0 = 0.45. Better
elements therefore lie closer to their type centroid, and β is the feature–quality coupling: at β = 0 the
features carry no information on quality. The routine score is the difficulty-weighted mean quality on
a 1–10 scale, rounded to an integer,
                                                        P D q 
                                                                      mi i
                                  Sr = clip[1,10] round 10 Pi∈r             .                          (8)
                                                                 i∈r D mi


    The analytic estimator uses the training features, element types, difficulties and routine scores,
never the qualities. It estimates each type centroid µ̂m as a trimmed mean of the type’s training
features, shrunk towards the overall mean with a weight of five elements,   and computes for each
element the log-dispersion gi = − 21 log max(∥fi − µ̂mi ∥2 − bmi , 10−8 )/5 , where bm corrects for the


                                                    9
error in µ̂m . Quality is estimated as q̂i = clip[0,1] (a gi + b), with the two parameters fitted by least
squares of Sr /10 on the difficulty-weighted mean of gi over the training routines (routines at the
score limits 1 and 10 weighted 0.25). Because gi ≈ − log σ0 + βqi , the generating values are a = 1/β
and b = log σ0 /β . The naive baseline uses distances to plain-mean centroids, mapped to quality by a
Gaussian kernel without routine scores. The true-link oracle uses the true centroids and the true σ0
and β , and needs neither scores nor qualities. The quality-supervised oracle uses the true centroids
and fits a monotone map from gi to the hidden qualities of the training elements. Both oracles thus
use generating information unavailable to the analytic estimator; they rank elements almost identically
and differ in how they place the ranking on the quality scale.
    Each realisation generated 1500 routines and split them at random into 1125 training and 375
test routines; no separate calibration set was used. Recovery was measured on the test elements
by Spearman’s correlation between estimated and hidden quality, pooled over all test elements of
a realisation, and by the mean absolute error of the element score, Dmi qi . Routine-score accuracy
was measured by the RMSE of the rounded routine score. The main experiment used N = 60 types,
routines of 4–12 elements, β = 2 and 15 independent realisations.
    The synthetic experiments varied feature–quality coupling (Figure 8; β from 0 to 8, with N = 100
types and routines of 5–12 elements, in three realisations that shared types, routines, qualities and
noise across β ) and in additional diagnostics, element-identity mislabelling and unequal element-type
frequencies were included (Supplementary Figure S2). Separately, we tested the revised video pipeline
under simulated errors applied to held-out routine representations after fitting and calibration on
unperturbed data:
1. Missing elements: each analysed element was removed independently with probability 0.1, 0.2 or
   0.3, retaining at least one element in a routine.
2. Noisy motion measurements: Gaussian noise had standard deviation 0.25, 0.5 or 1.0 times the
   corresponding training-feature standard deviation.
3. Incorrect coarse classes: labels were replaced with probability 0.1, 0.2 or 0.3 by a different class
   drawn using training-class frequencies.
    Routine content was recomputed after element removal and class replacement, while the approximate
tariff of a relabelled element was kept as parsed. Each condition was drawn once per test fold,
giving 25 realisations per condition. The same removal and class-replacement patterns were used for
score estimation and review. Motion noise was drawn separately for each review model’s selected
representation. We measured changes in score error, interval coverage, review availability and selection
overlap. Selection overlap was assessed among routines receiving review under both clean and perturbed
conditions. These tests modified extracted representations; the broadcast videos themselves were
unchanged.

3 Results
3.1 Routine totals reflect completion and scoring conditions
Official total scores were strongly associated with the number of credited elements (Pearson r = 0.96;
Fig. 3A). Complete routines scored between 38.9 and 63.4 points, whereas interrupted routines scored
between 6.1 and 43.5 points. The relationship between total score and execution depended on the
scoring conditions. Across all 163 complete routines, totals correlated strongly with difficulty (r = 0.84)
but weakly with execution (r = 0.04). The 29 complete routines from Tokyo’s first qualification round
combined relatively low difficulty marks with high execution marks under that round’s different scoring
requirements. Excluding these routines increased the correlations of total score with difficulty and
execution to 0.88 and 0.60, respectively (Fig. 3B). The correlation between difficulty and execution
also changed, from −0.48 to 0.21 (Fig. 3C). Among the remaining 134 complete routines, pooled
across competitions and rounds, the top 30% by official total score comprised 40 routines. Their mean
difficulty and execution marks were 17.5 and 16.0, compared with 14.2 and 15.0 for the other 94
routines (Fig. 3D). Thus, routines with higher total scores had higher difficulty and execution marks
on average, with a larger difference observed in difficulty.

3.2 Automatic element counts and motion measurements
The automatic element count matched the official count in 84 of 201 routines. Most discrepancies
involved one element: 47 routines were counted one short and 40 one over. Among the 163 complete


                                                    10
                              A                                                                                                                                                           B Complete routines

                                   60               complete (n = 163)                                                                                                                        r = 0.88
                                                    interrupted (n = 38)                                                                                                                 60   with grey: 0.84
                                   50
                   Total score




                                                                                                                                                                        Total score
                                                                                                                                                                                         55
                                   40

                                   30                                                                                                                                                    50

                                   20                                                                                                                                                    45
                                                                                                                                                                                                                                                          r = 0.60
                                   10                                                                          r = 0.96                                                                  40                                                         with grey: 0.04


                                              1         2       3         4         5       6       7      8                               9                    10                              5     10      15                               12.5 15.0 17.5
                                                                Completed skills (official)                                                                                                     Difficulty (D)                                   Execution (E)



                              C             Complete routines                                                                                                                             D Comparable rounds
                                                                                                               r = 0.21                                                                  18                                              17
                                                                                                                                                                                                     17.5
                                   18                                                                    with grey: −0.48
                                                                                                                                                                                         16                                              16          16.0
                   Execution (E)




                                                                                                                                                                                                                         Execution (E)
                                                                                                                                                                        Difficulty (D)
                                   16                                                                                                                                                                           14.2                     15                     15.0
                                                                                                                                                                                         14

                                                                                                                                                                                         12                                              14
                                   14             Q1 (n = 38)
                                                  Q2 (n = 43)                                                                                                                                                                            13
                                                                                                                                                                                         10
                                                  Final (n = 53)
                                   12             Tokyo 2020 Q1 (n = 29)                                                                                                                                                                 12
                                                                                                                                                                                          8

                                            2.5         5.0             7.5      10.0           12.5      15.0                                             17.5                               Top 30% Other                                    Top 30% Other
                                                                                                                                                                                              by total complete                                by total complete
                                                                              Difficulty (D)                                                                                                  (n = 40) (n = 94)                                (n = 40) (n = 94)


Fig. 3: Relationships among official routine scores. (A) Total score against the official number of
credited elements for all 201 routines. (B) Total score against difficulty and execution for complete
routines. (C) Execution against difficulty. Hollow grey markers in (B) and (C) identify the 29 complete
routines from Tokyo’s first qualification round. Correlations shown in colour exclude these routines;
“with grey” includes them. All correlations are Pearson correlations. (D) Difficulty and execution
marks for the top 30% of complete routines by total score, and other routines. This comparison pools
routines across competitions and rounds after excluding Tokyo’s first qualification round. Horizontal
lines indicate means.


                      A                Same count in 84 of 201 routines                                                         B                                 Complete routines, parser found ten skills
                              13                                                                    8                                                       4                                                                                   +4.02 s
                                                                                                                 Video minus official time of flight (s)




                              12                                                                    4

                              11                                                1                   33
 Skills found by the parser




                                                                                                                                                            3                                                                                   mean difference +2.98 s
                              10                                                                    65

                                   9                                                            2   37

                                   8                                                    3       1   10                                                      2                                                                                   +1.93 s
                                   7                                                                3

                                   6                                1     2     2                   2
                                                                                                                                                            1
                                   5                        1       5     2

                                   4                4       2       1
                                                                                                                                                                                                           Tokyo 2020 (n = 27)
                                                                                                                                                            0
                                   3          1     3       2             1                                                                                                                                Paris 2024 (n = 28)
                                   2          2     1                                                                                                                                                      Hangzhou 2022 (n = 8)
                                                                                                                                                                                                           Buenos Aires 2018 (n = 2)
                                   1          1                                                     1                                                      −1

                                        1     2     3       4       5     6     7       8       9   10                                                                      16                17         18         19                    20
                                                  Completed skills (official)                                                                                         Mean of video and official time of flight (s)

Fig. 4: Agreement between automatic processing and official routine measurements. (A) Automatically
parsed element counts against official counts. Cell values are numbers of routines; the diagonal indicates
agreement. (B) Bland–Altman comparison of the video-derived timing proxy and official time of flight
in the 65 complete routines with ten parsed elements. The solid line indicates the mean difference and
dashed lines the 95% limits of agreement. The video proxy includes some bed-contact time.

routines, the parser identified exactly ten elements in 65 cases (Fig. 4A). After accounting for
unavailable motion descriptors, 62 complete routines contained exactly ten analysed elements. The


                                                                                                                                                                     11
Table 2: Total-score estimation on held-out athletes. Values are mean (standard deviation) across
the five repeated athlete-grouped evaluations. MAE and RMSE are in score points. Spearman’s ρ is
calculated from the pooled test predictions within each repeat. The upper block uses automatically
parsed element counts. In the lower block, official element count and completion status are supplied,
either alone or alongside the usual model inputs. These are diagnostic conditions. For the official-
count-only model, complete routines receive identical predictions within a test fold. Its pooled rank
correlation is consequently sensitive to differences between fold-specific predictions.
                                                                All routines (n = 201)             Complete (n = 163)
           Model                                             MAE          RMSE      Spearman ρ                  MAE
           Skill count from the video
             Routine content only                       4.97 (0.09)   7.02 (0.13)    0.69 (0.01)           4.46 (0.11)
             Score estimate: content and motion         4.78 (0.19)   7.24 (0.26)    0.73 (0.01)           4.29 (0.14)
             With references: learned motion groups     4.91 (0.13)   7.48 (0.36)    0.73 (0.02)           4.43 (0.12)
             With references: content-adjusted totals   4.92 (0.12)   7.49 (0.35)    0.73 (0.02)           4.42 (0.12)
             With references: skill-type groups         4.80 (0.09)   7.13 (0.27)    0.73 (0.00)           4.34 (0.03)
             With random references                     4.90 (0.14)   7.38 (0.31)    0.73 (0.02)           4.41 (0.13)
             With one shared reference library          4.91 (0.17)   7.47 (0.42)    0.73 (0.02)           4.42 (0.12)
           Official skill count given
             Official skill count alone                 3.11 (0.03)   4.01 (0.04)    0.37 (0.04)           3.40 (0.04)
             Routine content                            2.01 (0.03)   2.73 (0.04)    0.87 (0.01)           2.06 (0.04)
             Score estimate: content and motion         1.93 (0.08)   2.87 (0.62)    0.90 (0.01)           1.95 (0.12)
             With references: learned motion groups     1.97 (0.07)   2.79 (0.34)    0.89 (0.01)           2.00 (0.11)
             With references: skill-type groups         2.01 (0.06)   2.69 (0.08)    0.89 (0.01)           2.03 (0.09)



approximate difficulty tariff underestimated official difficulty. Among the 52 complete routines with ten
parsed elements outside Tokyo’s first qualification round, the mean difference was −6.5 points, with
95% limits of agreement from −9.5 to −3.5 points. The video-derived flight-time proxy overestimated
official time of flight by 2.98 s on average in the 65 complete routines with ten parsed elements. Its
95% limits of agreement were 1.93–4.02 s, outside the pre-specified tolerance of ±0.5 s (Fig. 4B).
Inspection showed that the detected intervals included part of the contact with the trampoline bed.
The proxy therefore did not provide an interchangeable measurement of official flight time.

3.3 Total-score estimation on held-out athletes
Table 2 reports the athlete-grouped evaluation. The content-only model achieved an MAE of 4.97
points. Adding motion yielded an MAE of 4.78 points and increased Spearman’s ρ from 0.69 to
0.73, while RMSE increased from 7.02 to 7.24 points. The paired MAE difference was −0.20 points
(95% confidence interval [CI]: −0.45 to 0.06), so an improvement over routine content alone was not
established. Published results on Trampoline-AQA are not included as direct benchmarks because
they used a different evaluation protocol (Section 4.1).
    The reference comparisons did not demonstrate a scoring advantage. The learned-group reference
model achieved an MAE of 4.91 points, compared with 4.92 for content-adjusted references, 4.90
for random references and 4.91 for a pooled memory. Grouping references by coarse element class
yielded an MAE of 4.80 points. The learned-group reference model had an MAE 0.13 points higher
than the reference-free estimator (95% CI: 0.03 to 0.24; Holm-adjusted p = 0.04). This difference was
smaller than the 0.25-point interpretive reference margin. The choice of the reference-free model as
the framework’s score estimator followed these comparisons.
    Providing official element count and completion status substantially reduced prediction error. These
variables alone achieved an MAE of 3.11 points. When added to the usual inputs, the content-only
and content-plus-motion models achieved MAEs of 2.01 and 1.93 points, respectively. Their paired
difference remained uncertain (95% CI: −0.23 to 0.09). These diagnostic conditions used information
unavailable to the main video-based system. A severe parsing failure produced an implausible score
estimate: one complete routine was represented by a single parsed element, and the unconstrained
motion-based estimator predicted a mean total of −6.3 points across repeats. This routine was retained
in the reported results.

3.4 Motion and routine-level execution scores
The motion contribution to the total-score prediction retained a modest association with routine
execution. After adjustment for the content-only prediction, difficulty, and the indicator for Tokyo’s
first qualification round, the mean within-fold partial Spearman correlation was 0.23 (95% CI: 0.11 to


                                                               12
Table 3: Gold-reference selection and element-review diagnostics on held-out athletes. Columns
indicate the training target, reference-selection rule and number of models. “Best E” uses high-
execution training routines selected within competition and round. Score percentiles refer to complete
training routines. Correlations relate summed deviations to execution marks, adjusting for difficulty
unless otherwise indicated. “Within-fold” averages correlations across 25 test folds; “averaged over
retrainings” uses routine outputs averaged across five repeats. Intervals are 95% athlete-bootstrap
confidence intervals. Selection overlap is the mean pairwise Jaccard index across repeats. Chance-
adjusted diagnostics account for the number of analysed elements and include routines with at least
four analysed elements. a High execution percentiles reflect the reference-selection rule, not verified
exemplar quality. b Primary review analysis: selected elements in review-eligible routines, adjusting for
difficulty and round.
      Trained on                           Totals           E                   E               E                       E
      References from                    top totals     top totals           random           best E                  best E
      Models combined                        1              1                   1               1          5 (element-review ensemble)
      Where the references come from
       Same competition                      0.35          0.38                0.43            0.45                    0.44
       D percentile, median                  0.76          0.77                0.38            0.55                    0.55
       E percentile, median                  0.56          0.57                0.42           0.71a                   0.71a
      Correlation of deviations with E at fixed D
                                            0.07            0.11                0.11          −0.02                  −0.04
        Within-fold estimate
                                       [−0.05, 0.18]   [−0.01, 0.23]       [−0.02, 0.23]   [−0.13, 0.12]          [−0.16, 0.11]
                                            0.05            0.26                0.22           0.07                  −0.07
        Averaged over retrainings
                                       [−0.12, 0.23]    [0.07, 0.42]        [0.04, 0.39]   [−0.12, 0.25]          [−0.24, 0.13]
                                                                                                                     −0.12
        selected elements onlyb              —              —                   —               —
                                                                                                                  [−0.30, 0.10]
      Selection overlap across retrainings
        Jaccard index (chance 0.24)          0.40          0.46                0.44            0.46                   0.59
      Last element selected
        Interrupted routines                0.81           0.74                0.78            0.80                    0.88
        Complete routines                   0.30           0.28                0.30            0.29                    0.27
                                            0.27           0.23                0.26            0.28                    0.37
        Difference beyond chance
                                        [0.17, 0.38]   [0.11, 0.35]        [0.12, 0.38]    [0.16, 0.39]            [0.26, 0.48]



0.33). When each routine’s predictions were averaged across the five repeats, the partial correlation
was 0.30 (95% CI: 0.15 to 0.44), adjusting for the content-only prediction, difficulty, competition,
and round. These estimates differ in both prediction aggregation and scoring-context adjustment;
their difference cannot be attributed to averaging alone. Direct execution-score prediction showed
little improvement over routine content. The execution-supervised model with coarse-class references
achieved an MAE of 1.67 execution points, compared with 1.69 for the content-only model. The paired
difference had a 95% CI of −0.12 to 0.09. Thus, the association with execution did not translate into
a clear improvement in execution-score prediction.

3.5 Gold-exemplar selection changes the comparisons but does not validate
    local errors
Reference selection changed the characteristics of the retrieved examples (Table 3). With total-score
supervision and references selected by totals, the reference routines had median difficulty and execution
percentiles of 0.76 and 0.56. For the final element-review ensemble, using references selected by
execution within competition and round, these percentiles were 0.55 and 0.71. The higher execution
percentile follows from the selection rule. Learned motion groups showed little agreement with the
automatic coarse element classes: normalised mutual information was 0.015, and 24% of retrieved
references shared the query element’s coarse class. The coarse-class memory enforced class matching
except when a pooled-memory fallback was required, which occurred for approximately 1% of the
final element-review ensemble’s references. The primary review analysis included 62 complete routines
receiving review. After adjustment for difficulty and round, the summed deviations of the three selected
elements had a partial Spearman correlation of −0.12 with routine execution (95% CI: −0.30 to 0.10).
The interval included zero and remained compatible with a moderate negative association; the analysis
did not establish a relationship between selected deviations and execution marks. Combining five
models increased selection consistency. Across the 186 routines with at least four analysed elements,
the mean Jaccard overlap of the three selected elements across retraining repeats was 0.59, compared
with 0.46 for a single execution-supervised model and a chance baseline of 0.24. The chance baseline
accounts for the number of analysed elements in each routine, and these comparisons include routines
for which element review was withheld.

                                                                      13
                                            Element review available
                              Selected element              Retrieved gold exemplar

A   Higher routine execution score                                                1 2 3 4 5 6 7 8 9 10

 Element 4              Double tuck     Element 7             Double tuck    Element 8     Double straddle




B Lower routine execution score                                                   1 2 3 4 5 6 7 8 9 10

 Element 3               Triple tuck    Element 7          Double straddle   Element 9        Double tuck




C                                           Element review withheld




                                           9 analysed < 10 required

Fig. 5: GoldToken element review. (A,B) Selected movements (grey) are paired with retrieved
examples from high-execution routines (blue). Higher and lower scores refer to the whole routine. (C)
Review is withheld because only nine elements could be analysed; ten are required. Each tile shows
one pose from a movement, with dots indicating other frames.


     In the positional diagnostic, using the same 186 routines, the last analysed element was selected in
88% of the 24 interrupted routines and 27% of the 162 complete routines, averaged across the five
repeats. After adjusting for the expected chance selection probability of 3/n for each routine, where n
is its number of analysed elements, the difference between interrupted and complete routines was 0.37
(95% CI: 0.26 to 0.48). Most interrupted routines were ineligible for displayed review, so this result
describes the underlying rankings rather than the review outputs shown to users. Fig. 5 illustrates
two routines receiving review and one complete routine with only nine usable element descriptors, for
which review was withheld. The reconstructed motion shows the selected elements alongside their
retrieved comparisons. These examples illustrate the system outputs without establishing that the
selected elements contain execution faults. Fig. 6 provides the corresponding source-video views and
deviation profiles for the two review-eligible cases. Together, these views make the model outputs
inspectable; they do not provide expert confirmation of execution errors.


                                                      14
                  A. Element review: higher-execution routine (Figure 5A)

                                Skill 4: double, tuck                         Skill 7: double, tuck                        Skill 8: double, straddle




                      Reference: Paris 2024 qual. 1, skill 9          Reference: Paris 2024 qual. 2, skill 2         Reference: Tokyo 2020 qual. 2, skill 8




                  Deviation from the references for all ten analysed skills (mean of the five models)
              2
  Deviation
   (scaled)




                                                                                                                                                                   training
              1                                                                                                                                                    mean


              0
                         1               2                 3        4             5              6           7            8               9                10
                      double          double            triple   double        triple         single      double       double          double            double
                       tuck            tuck              tuck     tuck          tuck         straddle      tuck       straddle          tuck            straddle


                  B. Element review: lower-execution routine (Figure 5B)

                                Skill 3: triple, tuck                       Skill 7: double, straddle                           Skill 9: double, tuck




                      Reference: Paris 2024 qual. 2, skill 5         Reference: Tokyo 2020 qual. 2, skill 10          Reference: Paris 2024 final, skill 8




                  Deviation from the references for all ten analysed skills (mean of the five models)
              2
  Deviation
   (scaled)




                                                                                                                                                                   training
              1                                                                                                                                                    mean


              0
                          1              2                 3        4           5                6            7           8               9                10
                       triple         double            triple   double       double          double       double      double          double            double
                        tuck           tuck              tuck     tuck         pike          straddle     straddle      tuck            tuck            straddle


Fig. 6: Source-video examples of element review for the two routines shown in Figure 5A,B. (A) A
routine with a higher execution mark. (B) A routine with a lower execution mark. For each of the
three selected elements, orange frames show representative broadcast images from early flight, near
the flight apex, and late flight. Blue frames show the corresponding images from the highest-ranked
retrieved gold exemplar, drawn from a training routine. Reference labels identify the competition,
round and element number of each exemplar. Exemplars were selected using the consensus ranking
of the five-model review branch. The lower plots show the normalised deviation magnitude for each
of the ten analysed elements, averaged across the five models. The dashed line at one represents
the mean deviation over the training elements. Orange bars indicate the three elements selected for
review, while grey bars represent the remaining elements. Element classes are automatically estimated
and are not verified FIG skill identities. These examples illustrate the retrieved comparisons without
establishing that the selected elements contain execution errors.

3.6 Score uncertainty and availability of element review
The nominal 90% prediction intervals contained the official total for 92% of test predictions (95%
CI: 89% to 94%; Fig. 7A). Coverage across individual test folds ranged from 80% to 100% and was
below 85% in seven of the 25 folds. Mean interval width was 24.4 score points: 16.8 points for routines
with at least ten analysed elements, and 31.2 points for those with fewer than ten. Supplying the
official element count reduced the mean width to 10.2 points while retaining 92% coverage (Fig. 7B).
The calibrated training-group mean baseline also achieved 92% coverage. For routines with at least
ten analysed elements, its interval width was 14.6 points, compared with 16.8 for the model. Adding
motion did not clearly narrow intervals relative to routine content alone: the width difference was
0.20 points (95% CI: −0.13 to 0.51). The interval experiment had an MAE of 5.00 points, compared


                                                                                        15
                              A        Empirical coverage of 90% prediction intervals                     B        Prediction interval width
                                             By skill count (used)                                                             mean 16.8
                                             One calibration group                      Skill count from video:
                                             Earlier quantile model                      ten or more analysed
                       All routines                                                                                                               mean 31.2
                                                                                         Skill count from video:
                         Complete                                                      fewer than ten analysed
                                                                                                                       mean 10.1
                       Interrupted                                                         Official count given:
                                                                                             complete routines
      Ten or more skills analysed                                                                                      mean 10.9
                                                                                           Official count given:
         Fewer than ten analysed                                                           interrupted routines
                                                                        target 0.90

                                       0.6         0.7         0.8    0.9        1.0                               0      10             20          30       40             50
                             Share of routines whose official total lies in the range                              Range width (points); one dot per split



                              C        Element-review availability (31% overall)                          D        Routine-level score error by review availability


       Complete, ten skills analysed                                        99%
                           (n = 310)                                                               Total score:                               3.1
                                                                                                score estimate                                                     5.9

                                                                                                    Total score:                               3.2
   Complete, other number analysed 0%                                                      routine content only                                                    6.0
                         (n = 505)
                                                                                               Execution score:          0.9
                                                                                              review-aid model                     1.8
                        Interrupted        3%
                          (n = 190)                                                            Execution score:            1.2                       Review available
                                                                                           routine content only                    2.0               Review withheld

                                       0         25%         50%      75%      100%                                0           2              4           6              8
                                       Share of predictions with feedback shown                                          Mean absolute error (points)

Fig. 7: Score uncertainty and availability of element review. (A) Empirical coverage of nominal
90% intervals. Blue denotes calibration stratified by analysed element count, orange denotes pooled
calibration and green denotes the quantile-based comparator. Error bars are 95% athlete-bootstrap
confidence intervals. (B) Interval widths across the 25 test folds, including the official-count diagnostic.
(C) Review availability; counts refer to test predictions, with five predictions per routine. (D) Score
errors for predictions with review available or withheld, including content-only controls. These
conditional errors describe the selected subsets; they are not element-level validation measures.

with 4.78 in the main point-prediction evaluation, because part of the training data was reserved
for calibration. Element review was available for 31% of the 1005 test predictions, comprising five
predictions per routine (Fig. 7C). It was available for 99% of predictions from complete routines with
exactly ten analysed elements and for none from complete routines with another analysed count. One
interrupted routine was incorrectly represented by ten analysed elements and also received review.
Total-score MAE was 3.05 points when review was available and 5.88 when it was withheld. The
content-only baseline showed a similar separation, at 3.15 and 5.97 points. Execution-score MAE was
also lower when review was available, at 0.9 versus 1.8 points for the execution-supervised model and
1.2 versus 2.0 points for the content-only baseline (Fig. 7D). These lower errors therefore characterised
the selected subset and did not establish the correctness of the element-review outputs.

3.7 Element-quality recovery in the synthetic study
In the synthetic attribution experiment, using 15 realisations of 1500 generated routines, the analytic
estimator achieved a Spearman correlation of 0.834 with hidden element quality, compared with 0.833 for
the baseline that did not use routine scores, and 0.837 for the true-link oracle. These pooled correlations
partly reflected differences between performer classes. Within the high-, medium- and low-performing
classes, the analytic estimator’s correlations were 0.35, 0.78 and 0.54, respectively. The analytic
estimator achieved a routine-score RMSE of 0.85 on the synthetic 1–10 scale, compared with 0.86 for
the no-score baseline. Thus, although local quality could be ranked under the generating assumptions,
the results did not establish an additional ranking advantage from routine-score supervision. The
feature–quality coupling experiment further examined the conditions supporting recovery (Fig. 8).
When generated features contained no information about quality (β = 0), the recovered rankings
were close to chance. Ranking performance improved as coupling increased to intermediate values,
but deteriorated at the strongest tested setting: the analytic estimator’s correlation decreased from
0.92 at β = 4 to 0.81 at β = 8, while the true-link oracle’s correlation increased from 0.94 to 0.98.
The analytic estimator’s element-score MAE also increased from 0.49 to 0.61 across these settings.
Additional diagnostics examined element-identity mislabelling and unequal element-type frequencies
(Supplementary Fig. S2). Test-time identity errors caused greater deterioration than training-time
errors, while recovery for rare element types declined as their frequency decreased. These experiments


                                                                             16
                A               Quality-ranking correlation
                                                                                              B                    Element-score error
                                                                                                             1.3
                          1.0                                                                                                                  analytic estimator
                                                                                                             1.2

                          0.8                                                                                1.1
   Spearman correlation




                                                                                         Element-score MAE
    with hidden quality


                                                                                                             1.0
                          0.6
                                                                                                             0.9

                          0.4                                                                                0.8
                                                               true-link oracle
                                                               analytic estimator                            0.7
                          0.2
                                     β = 0: no quality                                                       0.6
                                     information in features
                          0.0                                                                                0.5

                                 0      1     2      3     4   5    6     7     8                                  0     1    2    3     4    5     6     7     8
                                             Feature–quality coupling β                                                      Feature–quality coupling β

Fig. 8: Controlled synthetic diagnostic of feature–quality coupling. The parameter β controls how
strongly the generated measurement depends on hidden element quality (Equation 7). (A) Rank
correlation with hidden quality for the analytic estimator and the true-link oracle, which knows the
true centroids and link. (B) Element-score mean absolute error for the analytic estimator. Each point
is the mean of three realisations of 1500 routines with 100 element types, which share types, routines,
qualities and noise across β ; shaded bands show ±1 standard deviation across the three realisations.
The analytic estimator improves over intermediate coupling values but loses accuracy at the strongest
tested setting. These results concern a simplified synthetic estimator and do not measure the accuracy
of element review on competition videos.


concern the specified synthetic generator and do not validate local execution-error detection in
competition videos.

3.8 Sensitivity to simulated processing errors
The processing-error tests used the estimator fitted for the interval experiment, with a clean-input MAE
of 5.00 points. Missing elements caused the largest deterioration. At an element-removal probability of
0.30, MAE increased to 13.3 points and interval coverage decreased from 92% to 62%. Element review
was withheld for 97% of predictions. Motion noise had a smaller effect on total-score error: MAE
reached 5.5 points at the largest tested noise level, equal to one training-feature standard deviation.
However, noise equal to one-quarter of a training-feature standard deviation changed the selected
element set in 34% of routines receiving review under both clean and noisy inputs. Review availability
changed little at this noise level. With a coarse-class replacement probability of 0.10, score MAE
was 5.1 points and 77% of selected sets remained unchanged. Thus, small changes in routine-score
error could accompany changes in the elements presented for examination. Under element removal,
selection overlap was evaluated only for routines receiving review before and after perturbation. These
routines retained all ten analysed elements required by the review rule, so unchanged selections arose
by construction. This conditional result does not demonstrate robustness to missing elements. Full
severity curves are provided in Supplementary Fig. S1.

4 Discussion
GoldToken recovered a modest routine-level signal associated with execution, while its element-review
outputs remained harder to interpret. References did not provide a clear scoring advantage, and the
measured association between selected deviations and routine execution was uncertain. Element-level
fault accuracy could not be measured because deduction labels were unavailable. These findings
distinguish the information available from routine scores from the evidence needed to interpret
individual movement comparisons.

4.1 What routine-level supervision can recover
Routine completion and content were strong predictors of total score. Providing official element counts
substantially reduced prediction error, whereas adding motion to automatically estimated content did


                                                                                    17
not produce a clear improvement (Table 2). This makes element recognition a central measurement
issue for the application. Errors in counts, classes, and timing affect the information entering both
branches before score learning or reference comparison takes place (Fig. 2). Scoring context also
changes what a high total represents. The relationship between total and execution differed when
routines with different difficulty requirements were pooled (Fig. 3). Execution-based reference selection
within competition and round addresses this difference more directly than selection by total score. It
does not, however, isolate execution quality from all variations in routine composition. The adjusted
association between motion and execution indicates some information beyond the measured content
variables, but the uncertain improvement in direct execution-score prediction limits its practical
interpretation. CoRe [17] and FineDiving [16] provide established approaches to reference-based AQA.
More recently, FineGrade [10] introduced FineGym-AQA, combining fine-grained gymnastics action
annotations with verified official difficulty, execution, neutral-deduction and total scores. Although
this provides richer supervision aligned with judging rules, the score components are recorded at the
event level rather than as execution deductions for individual elements. Our comparisons examine
reference mechanisms within a shared representation and selection protocol rather than reproducing
these published systems. The absence of a scoring advantage here therefore concerns this pipeline and
dataset, and does not establish that reference-based approaches are generally ineffective for AQA.
The original Trampoline-AQA study [11] reported a Spearman rank correlation of 0.938 for total-
score estimation, compared with 0.73 for our content-plus-motion model. However, that study used a
fixed split of 155 training and 51 test videos, whereas our evaluation used repeated athlete-grouped
cross-validation on 201 routines with automatically parsed elements. The architectures and input
representations also differ. These results are therefore not directly comparable, and our experiments
do not establish competitive score-estimation performance relative to published AQA methods.


4.2 What gold-exemplar retrieval can support
Gold-exemplar retrieval produces a candidate movement paired with a reference that can be inspected
(Fig. 5). Its potential role in performance analysis is to organise comparisons for examination. Selecting
references from high-execution routines defines their provenance, but a strong routine mark does not
certify every element within that routine. Coarse-class matching makes the selection rule explicit,
although the classes omit twist count and rotation direction and are themselves automatically estimated.
Large deviations may consequently reflect differences between movements that are not technically
equivalent. Their unsigned magnitude also gives no direction for a correction and cannot be read as a
deduction in score points. The primary review association was imprecise and remained compatible with
a moderate negative relationship (Table 3). This leaves uncertainty about the execution information in
the deviations, while the absence of local labels prevents assessment of whether the selected elements
incurred deductions. Combining models made selections more repeatable, but repeatability and fault
accuracy are different properties. Video modelling and feedback have supported skill learning in
gymnastics and trampoline studies [3, 14]. These findings motivate visual comparisons, but the effects
of GoldToken’s automatic selections on coaching decisions, review time or athlete learning were not
measured.


4.3 What the controlled diagnostics add
The synthetic study illustrates conditions under which hidden element quality can be recovered from
features generated with a known relationship to quality. However, the similar ranking performance
of the analytic estimator and the no-score baseline indicates that recovery cannot be attributed to
routine-score supervision alone. Moreover, the pooled correlations do not establish accurate quality
ranking within individual routines. At the strongest feature–quality coupling, the analytic estimator
deteriorated while the oracle’s ranking improved, exposing a limitation of the estimator even in that
simplified setting (Fig. 8). The experiment clarifies conditions under which recovery can occur; it
does not validate the connection between reconstructed video features and real execution faults. The
video-pipeline perturbations identify a different limitation. Missing elements strongly affected score
estimates and interval coverage, while motion noise could change element selections with relatively
little change in score error. Routine-score accuracy is therefore insufficient to assess the stability of
review outputs. Measurement quality, score accuracy and selection stability need separate evaluation.
These tests reveal sensitivity to controlled changes in extracted representations, rather than covering
every possible broadcast-video or reconstruction failure.


                                                   18
4.4 Practical interpretation and limitations
The current score errors and broad prediction intervals limit use for distinguishing closely ranked
performances. Coverage near the nominal level does not imply precise prediction for an individual
routine, and the intervals provide no probability that a selected element contains a fault (Fig. 7).
Review was available for only 31% of test predictions. Lower score errors in this subset also occurred for
the content-only baseline, consistent with selection of easier cases rather than evidence of accurate local
feedback. Motion noise could alter selections without triggering withholding, so passing the review rule
should not be interpreted as a guarantee of reliability. The primary review analysis involved only 62
complete routines, limiting precision. Body proportions, individual style, viewpoint and reconstruction
errors remain possible contributors to deviations. Each token summarises an entire element, which can
obscure brief faults or their timing; the current outputs do not locate a fault within an element. The
analysis also excludes routines for which parsing failed completely. Athlete-grouped evaluation tests
athletes excluded from model fitting within the competition environments represented in the dataset. It
does not establish transfer to other venues, camera setups, training settings or sports. The parser and
coarse classes are specific to trampoline. Pipeline development and selection of the score estimator were
informed by analyses of the same dataset. Restricting fitted transformations to training data within
each split does not remove the influence of these development choices. Comparators also shared settings
selected for the full reference model, limiting conclusions about independently optimised alternatives.
An independent dataset was not used to evaluate the final system after these development decisions.


5 Conclusion
We presented GoldToken, a framework for routine-level assessment and gold-exemplar retrieval in
trampoline gymnastics. It separates total-score estimation from an element-review branch trained on
routine execution scores. Routine completion and automatic element recognition strongly influenced
score estimation. Motion retained a modest association with routine execution, but reference compar-
isons provided no clear scoring advantage. Combining review models improved selection consistency,
while selected deviations showed no clear association with routine execution. The synthetic study
showed that hidden element quality could be ranked under an assumed relationship between features
and quality, but routine-score supervision provided no clear ranking advantage over a baseline that did
not use those scores. These results do not establish that the available routine-level scores can identify
local execution faults in competition videos. GoldToken provides candidate movements and reference
comparisons for inspection. Without element-level deduction labels, fault-localisation accuracy remains
unknown, and benefits for coaching have not been demonstrated.


References
 [1] Angelopoulos AN, Bates S (2023) Conformal prediction: A gentle introduction. Foundations and
     Trends in Machine Learning 16(4):494–591. https://doi.org/10.1561/2200000101

 [2] Bland JM, Altman DG (1986) Statistical methods for assessing agreement between two methods
     of clinical measurement. The Lancet 327(8476):307–310. https://doi.org/10.1016/S0140-6736(86)
     90837-8

 [3] Boyer E, Miltenberger RG, Batsche C, et al (2009) Video modeling by experts with video
     feedback to enhance gymnastics skills. Journal of Applied Behavior Analysis 42(4):855–860.
     https://doi.org/10.1901/jaba.2009.42-855

 [4] Efron B, Tibshirani RJ (1994) An Introduction to the Bootstrap. Chapman and Hall/CRC,
     https://doi.org/10.1201/9780429246593

 [5] Fédération Internationale de Gymnastique (2017) 2017–2020 Code of Points, Trampoline
     Gymnastics. Date of publication 1 November 2017

 [6] Fédération Internationale de Gymnastique (2021) Trampoline Gymnastics Code of Points 2022–
     2024. https://www.gymnastics.sport/publicdir/rules/files/en TRA%20CoP%202022-2024.pdf,
     accessed 2026-10-30

                                                    19
 [7] Hoerl AE, Kennard RW (1970) Ridge regression: Biased estimation for nonorthogonal problems.
     Technometrics 12(1):55–67. https://doi.org/10.1080/00401706.1970.10488634

 [8] Holm S (1979) A simple sequentially rejective multiple test procedure. Scandinavian Journal of
     Statistics 6

 [9] Lei J, G’Sell M, Rinaldo A, et al (2018) Distribution-free predictive inference for regression.
     Journal of the American Statistical Association 113(523):1094–1111. https://doi.org/10.1080/
     01621459.2017.1307116

[10] Li Y, Leung H (2026) Finegrade: A rule-consistent scoring framework for fine-grained action
     quality assessment. In: Proceedings of the IEEE/CVF Conference on Computer Vision and
     Pattern Recognition (CVPR) Findings, pp 8258–8267

[11] Lin F, Huang J, Chen Z, et al (2025) Enhancing long-term action quality assessment: A
     dual-modality dataset and causal cross-modal framework for trampoline gymnastics. Sensors
     25(18):5824

[12] Parmar P, Morris BT (2019) What and how well you performed? A multitask learning approach
     to action quality assessment. In: 2019 IEEE/CVF Conference on Computer Vision and Pattern
     Recognition (CVPR). IEEE, pp 304–313, https://doi.org/10.1109/cvpr.2019.00039

[13] Pavlakos G, Choutas V, Ghorbani N, et al (2019) Expressive body capture: 3D hands, face, and
     body from a single image. In: 2019 IEEE/CVF Conference on Computer Vision and Pattern
     Recognition (CVPR). IEEE, pp 10967–10977, https://doi.org/10.1109/cvpr.2019.01123

[14] Ste-Marie DM, Vertes K, Rymal AM, et al (2011) Feedforward self-modeling enhances skill
     acquisition in children learning trampoline skills. Frontiers in Psychology 2. https://doi.org/10.
     3389/fpsyg.2011.00155

[15] Wang Y, Sun Y, Patel P, et al (2025) PromptHMR: Promptable human mesh recovery. In:
     2025 IEEE/CVF Conference on Computer Vision and Pattern Recognition (CVPR). IEEE, pp
     1148–1159, https://doi.org/10.1109/cvpr52734.2025.00115

[16] Xu J, Rao Y, Yu X, et al (2022) Finediving: A fine-grained dataset for procedure-aware action
     quality assessment. In: Proceedings of the IEEE/CVF conference on computer vision and pattern
     recognition, pp 2949–2958

[17] Yu X, Rao Y, Zhao W, et al (2021) Group-aware contrastive regression for action quality
     assessment. In: Proceedings of the IEEE/CVF international conference on computer vision, pp
     7919–7928




                                                  20
Supplementary Material
S1 Evaluation and fitting protocol
S1.1 Fitting and calibration boundaries
Table S1 summarises the data partitions used at different stages of GoldToken. The evaluation protocol
is described in Section 2.6 of the main manuscript. Model fitting and reference construction used the
relevant training partitions, while the outer test athletes were excluded from model fitting.
    Splits and seeds. The outer splits used scikit-learn’s stratified group k -fold (five folds, shuffled,
grouped by athlete and stratified by official completion), with random seeds 0 to 4 for repeats 0
to 4; a split is identified as repeat r, fold f . Each outer fold has a base seed s = 1000r + f . The
inner three-fold athlete-grouped split used for selection takes seed s. In the interval experiment, the
calibration athletes are one fold of a three-fold athlete-grouped split with seed s + 77 (on average 109
proper-training and 52 calibration routines per fold). The five training subsets of the review ensemble
come from a five-fold athlete-grouped split with seed s + 91, and member k uses seed s + 100(k + 1) for
its own selection and fitting. Principal components, k -means and the out-of-fold content predictions
use fixed seeds. Athlete identities were disjoint between the outer training and test partitions, and
between the proper-training and calibration partitions in the prediction-interval experiment.
    Fitting sequence. Within each outer fold: (i) the candidate representations are rebuilt with
standardisation, per-skill adjustment and principal components fitted on the fitting elements; (ii) each
candidate is scored by inner validation with six motion groups, a 30% reference fraction and five
projection dimensions; (iii) the best candidate is scored over the 27 combinations of groups, reference
fraction and dimension; (iv) the selected configuration is refitted on all fitting routines, with the ridge
penalty chosen by leave-one-out on the same routines; (v) only then are the test routines predicted. In
the interval experiment, steps (i)–(iv) run on the proper-training athletes alone, so the calibration
athletes influence neither the representation nor any setting or penalty; their absolute errors set the
interval width. Each member of the review ensemble runs steps (i)–(iv) on its own subset, and its
novelty threshold comes from the outer-training athletes left out of that subset.


S1.2 Analysis provenance
The GoldToken pipeline was developed through exploratory analyses of the Trampoline-AQA dataset.
The pool of 36 candidate motion representations was assembled during earlier analyses of these videos,
including comparisons informed by routine-level execution scores. Although representation selection



Table S1: Data used by fitted stages of the revised pipeline. Inner training data are used during
model selection; outer training data are used for the corresponding final fit. Calibration and ensemble
subsets are specified separately.
      Stage                         Data and supervision
      Routine-content extraction    Automatic element counts, coarse classes and approximate tariff; competition, round
                                    and sex are included as context. No fitting; the parser’s fixed rules use no scores.
      Candidate representations     Pool of 36 representations developed during exploratory analyses of the same dataset;
                                    all learned preprocessing transformations refitted within the corresponding training
                                    partition.
      Feature standardisation and   Elements from the fitting routines only.
      class centring
      Score-supervised projection   Elements from the fitting routines and their routine targets: totals for score estimation,
                                    execution marks for the review branch.
      Representation and            Inner athlete-grouped validation within the outer training set.
      model-setting selection
      Learned motion groups         Fitting elements only; used in the learned-group comparators.
      Reference selection and       Fitting routines only. The final review branch uses execution marks ranked within
      memory construction           competition and round.
      Ridge readout                 Fitting routines and the appropriate routine-level target; penalty selected within these
                                    data (13 values from 10−2 to 104 , leave-one-out, not grouped by athlete).
      Five-model review ensemble    Each model uses four-fifths of the outer-training athletes.
      Novelty threshold             For each ensemble model, the remaining fifth of outer-training athletes, excluded from
                                    that model’s fit.
      Prediction-interval           Absolute prediction errors on calibration athletes, separate from the proper-training
      calibration                   athletes used to fit the interval estimator and to select its representation, settings and
                                    penalties.



                                                               21
was subsequently performed within each training partition, the candidate pool was not independent of
the dataset used for evaluation.
    The final processing configuration and model choices were also informed by earlier analyses. These
included the selection of a reference-free total-score estimator, the use of a five-model ensemble for
element review, and revisions to element classification and reference selection. An earlier implementation
fitted some unsupervised transformations using the complete dataset. The analyses reported in this
manuscript were subsequently repeated with all learned transformations fitted within the corresponding
training partitions.
    The reported athlete-grouped evaluation therefore assesses performance on athletes excluded from
model fitting, but it does not provide independent confirmation of the final configuration after these
development decisions. No separate, untouched dataset was available for this purpose.
    The videos came from four competitions, each represented by a single broadcast view. Because the
evaluation splits were grouped by athlete rather than competition or video source, the results do not
establish generalisation to unseen competition environments or camera configurations.


S2 Technical implementation
The main manuscript describes the GoldToken processing pipeline, supervised element-token projection,
routine-score estimator, gold-exemplar retrieval, and review-availability criteria. This section records
additional implementation considerations for reproducing the experiments.

S2.1 Feature computation and numerical settings
The candidate motion representations differed in their feature families, dimensionality, and optional
adjustment for the parsed skill. Every representation subsequently used coarse-class centring before
the supervised projection. All learned transformations were fitted within the corresponding training
partition. Routine-content descriptors used every automatically parsed element, whereas motion-based
summaries used only elements with valid descriptors.
    Parser. Bed contacts are local maxima of the vertical centre of the athlete’s box (12 frames per
second, Savitzky–Golay smoothing with window 5 and order 2), at least eight frames apart and with
a prominence of at least 0.12 times the range between the 5th and 95th percentiles of that signal. A
flight between two contacts is an element when its net somersault rotation, the dominant unwrapped
Euler angle of the 12-frame-per-second global orientation, is at least 0.45 turns. The opening phase
starts at the latest flight frame with a hip or knee angle below 135◦ . For counting, PromptHMR was
re-run on all frames at 25 frames per second, with the athlete box interpolated by time. The global
orientation was smoothed by a forward and backward geodesic exponential filter on the rotation
group (weightP0.3). Somersaults are the winding number of the body’s long axis L(t) in the plane
with normal t L(t) × L(t + 1), and twists the accumulated rotation about the long axis from a
swing–twist decomposition of each frame-to-frame rotation. Quarter somersaults and half twists are
round(4| · |) and round(2| · |). Body position uses interior hip (neck–hip–knee) and knee (hip–knee–
ankle) angles, the smaller of the two sides, and the angle between the thighs, at the flight frame with
the smallest sum of hip and knee angles. Elements whose flight phase contains no frame receive no
motion descriptor (67 elements); routines are excluded only when no element is parsed (five routines).
    Candidate representations. The 36 candidates are built from seven sources, each computed per
element. (1) Engineered kinematics (173 measurements): the somersault and twist curves over a 21-
frame window centred on the top of the flight; the minimum hip and knee angles and the thigh angle over
the window; the body-centre position over the window; and five scalars (flight time, height, horizontal
travel, distance from the routine’s centre and opening time). (2) The same plus the window-mean body
pose (311 measurements). (3) Source (2), standardised and reduced to 64 principal components, whose
scores were standardised again before the optional skill adjustment and final PCA. Without the skill
adjustment, this second standardisation gives the components approximately equal variance, leaving no
preferred directions for the final PCA. (4) Body orientation (267 measurements): the global orientation
relative to the top of the flight over the 21-frame window plus the window-mean pose and body-centre
position. (5) Flight posture (204 measurements): the mean body pose and joint positions over the
flight phase. For each of sources (1)–(5), we considered 4, 8 or 16 final principal components, with
and without the parsed-skill adjustment (30 candidates). (6) Ten engineered execution measurements
(height, distance from the routine’s centre, opening time, horizontal travel, minimum hip and knee
angles, thigh angle, flight duration, and raw somersault and twist turns), standardised, with and


                                                   22
without the skill adjustment (two candidates). (7) Frequency summaries (40 measurements): for four
signals over a ±25-frame window at 25 frames per second around the top of the flight (three entries of
the global rotation matrix and the summed squared frame-to-frame change of all joint rotations), the
peak frequency and its power, the power in six bands between 0 and 12.5 Hz, the spectral centroid
and the spectral entropy; used standardised or reduced to 10, 16 or 32 principal components (four
candidates). The skill adjustment regresses the measurements on one-hot indicators of the 81 parsed
skills (direction, quarter somersaults, half twists and body position) by least squares on the fitting
elements; skills absent from the fitting elements are not adjusted.
    Missing and constant values. The sources contain no missing values. Constant measurements (2 to
13 per source, for example the orientation relative to the top of the flight at the top itself) keep a
unit scale in standardisation and therefore contribute zeros. Any non-finite value would be set to zero;
none occurred.
    Projection. After a second standardisation on the fitting elements, every representation is centred
on the coarse class with the shrunk mean of main Section 2.3 (κ = 5). The target mean t̄ is the mean
over fitting routines. The generalised symmetric eigenproblem of Equation (3) is solved with SciPy
after symmetrising M and C and adding ϵ tr(C)I/d with ϵ = 10−3 ; the eigenvectors of the three, five
or eight smallest eigenvalues form P.
    Readouts. Ridge regressions use scikit-learn’s RidgeCV with an intercept, 13 penalties spaced
logarithmically from 10−2 to 104 and its efficient leave-one-out criterion. The inputs (counts, tariff,
context indicators and token summaries) are not standardised. Means over a routine’s elements divide
by max(Nv , 1), which never fell below one.




S2.2 Reference-model comparison settings
The reference-based comparisons used alternative reference-selection and grouping procedures. Content-
adjusted selection ranked training routines using official totals relative to out-of-fold content-only
predictions. Random-reference comparisons drew reference elements at random within each group,
while the pooled-memory comparison omitted element-group separation. Learned-group comparisons
used clustering of training element tokens, followed by balanced assignment and temporal smoothing.
These clusters represent similarities between whole-element descriptors and are not verified sub-phases
within individual elements. The matched comparisons used the representation and settings selected
for the full reference model rather than independently optimising each comparator.
    Content-adjusted references. Within a training set, a five-fold athlete-grouped split of the training
routines (seeded by the model’s seed) gives each training routine a content-only prediction from a ridge
model fitted on the other four folds. Routines are ranked by the official total minus this prediction,
and the top fraction supplies the references.
    Random references. Each group’s memory holds training elements of that group drawn at random,
as many as the score-based rule would have selected for the group (at least one), so the memory size
is matched but scores play no part. The pooled-memory comparison uses all reference elements as one
memory for every group.
    Learned motion groups. K ∈ {4, 6, 8} group centres come from k -means (ten initialisations) on
the training tokens. Tokens are assigned by balanced optimal transport (Sinkhorn iterations in the
log domain, 100 iterations, entropic regularisation 0.05, squared Euclidean cost divided by its mean
over the training tokens). The transport problem is solved once on the training tokens, and its dual
potentials are kept fixed to assign every later token, so test tokens do not influence each other or
the training assignments. Assignments are then smoothed along the element order of each routine by
Viterbi decoding with a switching penalty of 2.
    Reference selection and retrieval. Only the final review branch, and the execution-based comparison
condition in Table 3, rank routines within competition and round; the total-score conditions rank them
over all training routines. In all conditions the selected routines are pooled, so retrieval is restricted
by coarse class or learned group but not by competition or round. A class without reference elements
falls back on the pooled memory for both its mean and its retrieval; this applied to 0.8% of the final
element-review ensemble’s references. The consensus of the five models (points, identities, missing
candidates and ties) is defined in Section 2.5.


                                                   23
S3 Simulated processing errors
We evaluated the sensitivity of the revised video pipeline to controlled perturbations of extracted
routine representations. All perturbations were applied to held-out inputs after model fitting and
interval calibration on unperturbed data. The original broadcast videos were not modified.
    Three perturbations were considered:
1. Missing elements. Each analysed element was independently removed with probability 0.10, 0.20,
   or 0.30, retaining at least one analysed element per routine. Routine-content descriptors were
   recomputed from the remaining elements.
2. Motion-feature noise. Gaussian noise was added to motion measurements with standard deviations of
   0.25, 0.50, or 1.00 times the corresponding training-feature standard deviation. Noise was generated
   separately for each review model because the models could use different motion representations.
3. Incorrect coarse classes. Predicted element classes were resampled with probabilities of 0.10, 0.20,
   or 0.30, using the training-class frequencies. This affected routine-content variables and class-
   dependent processing. The same element-removal and class-replacement patterns were used for the
   score-estimation and element-review branches.
    Fig. S1 reports the effects on score error, prediction-interval coverage, review availability, and
selection overlap. Selection overlap was evaluated only for routines receiving review under both clean
and perturbed conditions. Under element removal, these routines necessarily retained the ten analysed
elements required by the review gate. The resulting unchanged selections therefore do not demonstrate
robustness to missing elements.
    Realisations and seeds. Each condition was drawn once per outer test fold, from a random generator
seeded with the fold’s base seed s = 1000r + f , the severity level and the kind of error, giving 25
realisations per condition (five per routine). Element removal and class replacement used the same
generator and training-class frequencies for the score estimator and the element-review ensemble, so
they removed or relabelled the same elements; motion noise was drawn separately for each review
model in its own representation.
    Stage. The perturbations were applied to the test routines’ extracted representations after the
candidate measurements had been built and after all models had been fitted and calibrated. Noise was
added to the selected candidate measurements before the projection, with standard deviation equal to
the severity times each measurement’s standard deviation over the training elements. Element removal
deleted analysed elements; parsed elements without descriptors were never removed. Class replacement
always drew a different class, from the training-class frequencies with the original class excluded.
    Recomputed quantities. After removal, the element count, the class counts and the summed tariff
of the routine content were reduced accordingly. After class replacement, the class counts, the class
centring in the projection, the class memory used for deviations and retrieval, and the per-class
deviation sums followed the new class; the approximate tariff and the per-skill adjustment inside the
candidate measurements kept the parsed values. Deviation scales, novelty thresholds and interval
widths kept their clean values. Fig. S1 and the numbers in main Section 3.8 come from the same runs.

S4 Additional controlled synthetic diagnostics
The synthetic experiments examine a simplified attribution problem in which element identities, hidden
element quality, and observed features are generated under known assumptions. These experiments
are separate from the competition-video pipeline. They do not evaluate 3D motion reconstruction,
automatic element parsing, or the final five-model review ensemble.

S4.1 Additional experimental settings
The synthetic generator and analytic estimator are defined in Section 2.9 of the main manuscript.
The experiments compare an analytic estimator trained using routine-level scores with baseline and
oracle configurations. Oracle configurations differ in the information available to them. In particular,
access to the true generating relationship is distinct from training using hidden element-quality labels.
These configurations must therefore be interpreted separately.
   Table S2 lists what each configuration uses. Further settings: in the analytic estimator, a type’s
centroid is the 10% trimmed mean of its training features when it has at least five training elements
and the plain mean otherwise, before shrinkage; the correction is bm = 5 s2m /Km , with s2m the mean
per-dimension variance of the type’s Km training features; types absent from training take the


                                                   24
                            A Missed skills                                      Noisier motion summaries                   Mislabelled skill types
                            15                                             15                                         15




         MAE of the total
                                                                                        Routine content only
                                                                                        Score estimate



            (points)
                            10                                             10                                         10

                             5                                              5                                          5

                             0                                              0                                          0

                            B
                            1.0                                            1.0                                        1.0
       Coverage of the
         90% range




                            0.8                                            0.8                                        0.8


                            0.6                                            0.6                                        0.6



                            C
                            0.4                                            0.4                                        0.4
       Share given




                            0.3                                            0.3                                        0.3
        feedback




                            0.2                                            0.2                                        0.2

                            0.1                                            0.1                                        0.1

                            0.0                                            0.0                                        0.0

                            D
                            1.0                                            1.0                                        1.0
       with clean flags
        Flag overlap




                                        unchanged by construction:
                                           a routine still shown
                            0.5               has lost no skill            0.5                                        0.5



                            0.0                                            0.0                                        0.0
                                  0.0        0.1        0.2          0.3         0.00   0.25    0.50           1.00         0.0      0.1      0.2     0.3
                                        Share of skills dropped                    Noise SD (in feature SDs)                Share of skill types changed

Fig. S1: Sensitivity to simulated processing errors on held-out athletes. Severity zero denotes clean
inputs. (A) Mean absolute error of the score estimator and content-only baseline, fitted using the
proper-training subset of the interval-calibration experiment. (B) Empirical coverage of nominal 90%
prediction intervals. (C) Proportion of predictions receiving element review. (D) Jaccard overlap of
the three selected elements, restricted to routines receiving review under both clean and perturbed
conditions. The unchanged selections under element removal are conditional on retaining the elements
required by the review gate.



overall mean. The naive baseline maps each element’s distance di to its plain-mean type centroid
to exp(−d2i /2ℓ2 ), with ℓ the median training distance. The quality-supervised oracle fits an isotonic
regression from gi (computed with the true centroids) to qi on the training elements.
    The main experiment used seeds 0 to 14, with a new element bank, set of routines and train–test
split for each. At β = 0, the inverse mapping used by the true-link oracle is undefined. For this point
in the coupling sweep only, the denominator was replaced by 10−9 , producing binary quality estimates.
The resulting Spearman correlations ranged from −0.02 to 0.00 across the three realisations (seeds
0–2), consistent with chance-level ranking because the generated features contain no information about
hidden quality at β = 0.



Table S2: Information used by each synthetic configuration. All configurations see the element types,
features and difficulties of the test routines; test routine scores are used only to compute errors.
  Configuration                                     Training information                                       Generating information
  Naive baseline                                    Element types and features                                 None
  Analytic estimator                                Element types, features, difficulties and                  None
                                                    routine scores
  True-link oracle                                  None (no fitting)                                          True centroids, σ0 and β
  Quality-supervised oracle                         Hidden qualities of the training elements                  True centroids




                                                                                          25
    Element-identity mislabelling
       A   Quality-ranking correlation                                                                                   B                Routine-score error
                                                                                                                                                training-side mislabelling
                            0.8
                                                                                                                                    2.5         test-side mislabelling
     Spearman correlation




                                                                                                              Routine-score RMSE
      with hidden quality




                                                                                                               (1–10 score scale)
                            0.6
                                                                                                                                    2.0

                            0.4
                                                                                                                                    1.5

                            0.2
                                        training-side mislabelling
                                                                                                                                    1.0
                                        test-side mislabelling
                            0.0
                                   0          10         20     30                   40           50                                        0      10                                20          30         40         50
                                         Element-identity mislabel rate (%)                                                                      Element-identity mislabel rate (%)

    Unequal element frequencies
                            C Frequent and rare types                                       D Correlation by Km                                                                  E     Centroid error by Km
                                                                                                                                                                                0.30
                            0.8                                                             0.8




                                                                                                                                                                     ̂ − μm ‖
     Spearman correlation




                                                                     Spearman correlation
      with hidden quality




                                                                      with hidden quality




                                                                                                                                                                                0.25
                            0.6                                                             0.6




                                                                                                                                                    Centroid error ‖μm
                                                                                                                                                                                0.20

                                        all elements                                                                                                                            0.15
                            0.4                                                             0.4
                                        (instance-weighted)
                                        frequent types                                                                                                                          0.10
                            0.2         (top third)                                         0.2
                                        rare types                                                                                                                              0.05
                                        (bottom third)
                            0.0                                                             0.0                                                                                 0.00
                                  0.0   0.5        1.0   1.5   2.0                                 101         102                        103                                              101        102        103
                                        Zipf exponent s                                                Training instances                                                                   Training instances
                                    (0 = equal frequencies)                                               per type, Km                                                                         per type, Km

Fig. S2: Synthetic sensitivity to element-identity errors and unequal element frequencies. (A,B)
Quality-ranking correlation and routine-score error under training-side or test-side element-identity
mislabelling; mean and ±1 standard deviation over five realisations. (C) Overall, frequent-type and
rare-type quality correlations as the Zipf exponent s increases (values pooled over five realisations).
(D,E) Quality correlation and centroid-estimation error against element training frequency, pooled over
all s and realisations. These diagnostics concern generated features and identities, not reconstructed
video motion.


S4.2 Element-identity errors and rare types
Fig. S2 examines the sensitivity of local quality recovery to element-identity mislabelling and unequal
element-type frequencies. Under the tested settings, test-time identity corruption produced a larger
deterioration than training-time corruption. These experiments altered the generated element identities
rather than adding noise to motion features. When element-type frequencies became more unequal,
the overall instance-weighted quality correlation changed relatively little, while performance for rare
element types deteriorated. These findings illustrate how aggregate quality-recovery measures can
conceal poor performance for infrequent types. They concern the generated population and do not
establish corresponding error rates in competition videos.
    Both diagnostics used 100 element types, routines of 5–12 elements, 1500 routines per realisation
(1125 training, 375 test), β = 2 and the analytic estimator. In the mislabelling experiments, each
element’s type was replaced with probability p ∈ {0, 1, 2, 5, 10, 20, 30, 40, 50}% by one of the other 99
types, chosen uniformly, so a replacement never returned the original type. Features and scores were
unchanged, but the model used the difficulty of the wrong type. Training-side mislabelling corrupted
the training routines and evaluated on clean test routines; test-side mislabelling fitted on clean training
routines and corrupted the test routines. Five realisations (seeds 0 to 4) were run; lines are means and
shaded bands ±1 standard deviation across realisations. At 50% mislabelling, the quality correlation
was 0.72 for training-side and 0.41 for test-side corruption (0.83 without corruption).
    In the frequency experiments, element types were drawn with probabilities proportional to m−s
for s ∈ {0, 0.5, 1, 1.5, 2}. In each realisation, rare types were the 33 types with the fewest training
elements and frequent types the 34 with the most. Correlations were computed on test elements pooled
over the five realisations, so these panels have no bands. As s rose from 0 to 2, the correlation for
rare types fell from 0.83 to 0.50, while the overall correlation stayed at 0.83. At s = 2 the rare group


                                                                                                        26
contained only 70 test elements over all realisations, and on average 19.6 of the 100 types did not
occur in training. The panels by training frequency pool all values of s and all realisations; correlations
are shown for bins with at least 30 test elements and centroid errors for bins with at least three types,
and the lowest bin (1 to 10 training elements) is drawn at 3.2.




                                                    27
