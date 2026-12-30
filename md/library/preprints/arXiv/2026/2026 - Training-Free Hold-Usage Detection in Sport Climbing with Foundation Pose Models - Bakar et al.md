<!-- source: library/preprints/arXiv/2026/2026 - Training-Free Hold-Usage Detection in Sport Climbing with Foundation Pose Models - Bakar et al.pdf -->
<!-- item: https://arxiv.org/abs/2609.30026 -->
<!-- authors: Abu Bakar; Abdullah Aftab; Amir Hamza -->
<!-- machine conversion from the stored PDF via pdftotext, 2026-12-30; equations, tables and figures are NOT preserved - consult the PDF for those -->

# Training-Free Hold-Usage Detection in Sport Climbing with Foundation Pose Models

                                                  Training-Free Hold-Usage Detection in Sport
                                                    Climbing with Foundation Pose Models
                                                            Abu Bakar                                 Abdullah Aftab                             Amir Hamza
                                                  Virtual University of Pakistan             Army Public School and Colleges              University of Trento, Italy
                                                       Islamabad, Pakistan                         Rawalpindi, Pakistan                         Trento, Italy
                                                      chbakar26@gmail.com                     abdullahaftabaes98@gmail.com                  amir.hamza@unitn.it



                                            Abstract—Detecting which holds a climber uses, and when,            a localisation problem (climbers contact holds at fingertips
                                         underpins automated scoring, movement analysis, and assistive          and toes, not wrists and ankles) and an occlusion problem
arXiv:2609.30026v1 [cs.CV] 24 Sep 2026




                                         systems for sport climbing. Existing approaches train task-specific    (hands disappear in roughly half of all annotated frames,
                                         models or repurpose 2D pose estimators whose hand keypoint
                                         sits at the wrist and foot keypoint at the ankle i.e. offset from      degrading the wrist signal). We show a frozen, off-the-shelf
                                         the fingertips and toes that actually contact the holds, and whose     human-pose foundation model addresses both problems without
                                         hands are occluded in roughly half of all frames. We show that a       climbing-specific training. Sapiens [5] natively predicts 308
                                         frozen, off-the-shelf pose foundation model is sufficient: using the   keypoints, including individual fingers and toes. By taking
                                         fingertip and toe keypoints of Sapiens, a per-frame proximity test     these true contact keypoints directly, scoring their proximity
                                         against the annotated holds, per-limb mutual exclusion, and a
                                         short temporal-persistence rule, we detect hold usage without any      to annotated holds, resolving per-limb ties, and applying a
                                         climbing-specific training. On the The Way Up dataset (22 videos,      temporal-persistence rule, we detect hold usage accurately.
                                         10 athletes, two routes), our method reaches an event F1 of 90.2%      The fingertip and toe keypoints make inflated regions un-
                                         on a held-out split (89.8% under leave-one-participant-out cross-      necessary, and the temporal pass bridges brief occlusions.
                                         validation) and 79.9% over all 22 videos at any temporal overlap,      Counterintuitively, adding richer foundation cues, such as
                                         and performs best on footholds (F1 89.8% overall, 96.6% held-out).
                                         Under an identical protocol it exceeds our reproductions of the        dense feature-change gating or body-part segmentation, actually
                                         YOLOv8-pose and ViTPose pipelines at every temporal threshold,         degrades performance. The dominant error source is keypoint
                                         with the margin widening under strict timing. An ablation shows        localization, rewarding a minimal, keypoint-only design.
                                         that two intuitively helpful additions—dense foundation-feature           We evaluate on The Way Up (22 videos, 10 athletes, two
                                         change gating and body-part segmentation—both hurt, arguing            routes) using the dataset’s task and temporal-IoU metric. Our
                                         that a minimal, keypoint-only design is the right one for this task.
                                         Finally, standard coaching statistics computed from our automatic      contributions are:
                                         predictions track ground truth closely (Pearson r = 1.00 for climb        • A training-free hold-usage detector built from frozen
                                         time, 0.94 for pace), turning ordinary single-camera video into             foundation models (a promptable segmenter [6], [7] for
                                         reliable performance metrics with no instrumentation.                       the climber box and Sapiens [5] for pose), generalizing
                                            Index Terms—sport climbing, climbing hold detection, hold
                                         usage detection, human pose estimation, foundation models,                  to unseen environments.
                                         training-free, zero-shot, keypoint detection, occlusion handling,         • A same-protocol comparison against YOLOv8-pose and
                                         temporal analysis, movement analysis                                        ViTPose pipelines, and an ablation showing that feature
                                                                                                                     gating and body-part segmentation degrade performance
                                                                I. I NTRODUCTION                                     while minimalism wins.
                                                                                                                   • An occlusion-stratified evaluation quantifying perfor-
                                            Climbing has grown rapidly, from its Olympic debut and
                                                                                                                     mance in heavily occluded scenarios, which prior work
                                         expansion to the proliferation of indoor gyms and youth pro-
                                                                                                                     highlights as hardest but does not measure.
                                         grams. This momentum has created real demand for tools that
                                         analyze climbs automatically for scoring competitions, giving                          II. R ELATED W ORK
                                         athletes technique feedback, generating gym analytics, and Vision for climbing. Camera-based systems analyze climbing
                                         powering assistive systems for visually impaired climbers [1]– using custom detectors or generic pose models for competition
                                         [3]. Almost all of these applications rest on the same primitive: scoring, technique evaluation, and speed climbing [1], [8]–[12].
                                         knowing which holds an athlete uses, and when.                     Reviews of sensor and camera methods [13], [14] show that
                                            Today, this information is obtained manually or via in- prior works either train task-specific detectors or use generic
                                         strumented walls, neither of which scales. Maschek et al. wrist and ankle keypoints. None exploit dense fingertip or toe
                                         formalized a video-based alternative with The Way Up dataset, keypoints, and none operate training-free.
                                         casting hold-usage detection as a 2D-pose problem [4]. Their Pose-based hold-usage detection. Closest to our approach,
                                         baseline uses wrist and ankle keypoints, requiring an inflated Maschek and Schedl [4] introduced The Way Up and evaluated
                                         region of interest to overlap holds. This inherits two weaknesses: baseline models [15]–[17] that use wrist and ankle keypoints
                                         979-8-3195-0247-6/26/$31.00 © 2026 IEEE                            to define an area of interest, triggering usage after 0.5 s of

overlap. Because ankle-only models place the keypoint far occlusions from splitting a grasp; and (4) dwell filtering to
from the toe, they require large and imprecise foot regions, discard intervals shorter than a threshold, removing transient
which the authors identify as a major error source. We adopt contacts [4]. Surviving intervals become our predicted usages
their dataset and metric but replace wrist and ankle keypoints (ℓ, h, tstart , tend ). This linear-time pass costs almost nothing
with fingertips and toes, add per-limb mutual exclusion, and compared to pose inference.
require no training.                                              Minimalism over richer cues. We tested two appearance-based
Foundation models. Promptable segmentation [6], [18] and cues: an occlusion-robust gate using dense feature changes
self-supervised features [19] generalize zero-shot across do- against an empty-wall clean plate [19], and an overlap test
mains. Sapiens [5] natively predicts 308 keypoints, including using Sapiens’ body-part segmentation. Both lowered accuracy
the fingers and toes absent from COCO-style skeletons. We (table III). The task rewards a minimal design because keypoint
use these models frozen. A promptable segmenter supplies the localization, not appearance or semantics, is the dominant
climber box and Sapiens supplies the contact keypoints with source of uncertainty. Adding appearance modelling introduces
no climbing adaptation.                                           new failure modes (e.g., suppressing real contacts if visual
Climbing datasets. Prior datasets target 3D motion, gaze, or changes are subtle, or failing at image scales where hands
speed climbing [8], [12], [20]. The Way Up [4] is the only vanish) without solving the localization bottleneck. Therefore,
dataset annotating which limb uses which hold over specific our final model relies strictly on keypoint proximity.
frame intervals, making it the natural benchmark for our task.
                                                                                      IV. E VALUATION P ROTOCOL
                           III. M ETHOD                           Data and task. We evaluate on The Way Up [4]. The dataset
   We detect hold usage training-free using frozen foundation contains 22 videos, formed from 11 participant recordings of 10
models. The input is a video and hold bounding boxes; the athletes climbing two routes, an easier “orange” route graded
output is a set of usage events defining the limb, hold, and 4c and a harder “green” route graded 5a, on a vertical indoor
frame interval. Fig. 1 shows the pipeline. We process every wall. The footage was captured at 50 FPS and is provided
second frame to keep inference cheap, relying on our temporal at a resolution of 720 × 1280 and a frame rate of 25 FPS.
pass to bridge any short gaps.                                    Every video comes with two kinds of annotation. The first
Climber localization. We run a promptable segmenter [6] with is a bounding box for each hold on the route. The second is
a person prompt, keeping the largest mask’s bounding box. This a list of ground truth usages, where each usage records the
confines pose estimation to the athlete, eliminating background limb involved, the hold it used, the start and end frames of the
distractions and bystander detections. Any zero-shot detector contact, and any frame ranges in which that limb is more than
could serve this role.                                            50% occluded. We take the provided hold boxes as given and
Fingertip and toe pose. Sapiens-1B [5] runs top-down on our task is to detect the usages.
the climber box, predicting 308 keypoints. We keep only the Split and hyperparameters. To be sure we never tune on the
true contact points: the fingertip of each hand and the big toe data we report on, we set aside participant p1, across both
tip of each foot. Reading these directly is our central design routes, as a dedicated validation split. Every hyperparameter,
choice. Earlier works use wrists and ankles, which sit far from ours as well as every baseline’s, is chosen on p1 alone and
the contact point and require an enlarged, imprecise region of then frozen, and we report results on the remaining 20 videos.
interest. Using fingertips and toes removes this offset entirely, The selection criterion is the mean F1 over the three temporal
making such regions unnecessary.                                  IoU thresholds defined below, again measured on p1. The
Per-frame contact score. For limb ℓ and hold h at frame t, frozen values for our method are a margin of τ = 20 px, a
we convert their distance into a score in [0, 1]:                 dwell threshold of 20 frames, and hysteresis enter and exit
                                                                levels of 0.4 and 0.15.
             shℓ (t) = clip 1 − d(tipℓ (t),
                                       τ
                                            Bh )
                                                 , 0, 1  ,    (1) Protocols. Reporting a single split invites two opposite ob-
                                                                  jections. A held out split can be accused of wasting most
where tipℓ (t) is the tip keypoint, Bh the hold box, d(·, ·) of an already small dataset, while tuning on all of the data,
the point-to-box distance, and τ a margin in pixels. The even without training, risks picking parameters that happen to
score is 1 inside the hold and decays to 0 at distance τ , flatter the test videos. To answer both at once, we report three
controlling forgiveness for localization errors. A per-frame protocols and show that they agree. The first is Held out 20,
mutual exclusion rule assigns each limb only its highest-scoring where we tune on p1, freeze, and test on the other 20 videos.
hold, removing spurious ties on densely packed routes.            This is the clean generalization number and we treat it as our
Temporal aggregation. Single-frame decisions are noisy due primary result. The second is LOPO, a leave one participant
to pose jitter, brief occlusions, or hands brushing past holds. out cross validation in which we tune on all participants but
We convert the sequence {shℓ (t)}t into clean intervals via one and test on the participant left out, repeating this so that
a four-stage temporal pass: (1) smoothing with a moving every video is tested exactly once with parameters that were
average to suppress spikes; (2) hysteresis with separate enter never fit to it. This is the most rigorous way to use the full
and exit thresholds to prevent boundary toggling; (3) gap dataset. The third is All 22, p1 fixed, where we simply apply
bridging to merge intervals separated by few frames, preventing the p1 frozen parameters to all 22 videos. This is a convenient

                                       frozen segmenter      frozen Sapiens-1B




                                                                                         per-hold
                                                                                      proximity score




           video frame                 climber box           top-down pose                                      usage events
                                                           fingertips + toes                                    (ℓ, h, ts , te )

Fig. 1: Training-free hold-usage pipeline. Snowflakes ( ) mark the frozen, off-the-shelf foundation models, which receive no
climbing-specific training. A promptable segmenter [6] returns the climber box, Sapiens [5] estimates top-down pose with 308
whole-body keypoints of which we keep the fingertips and toes, and the proximity of each tip to the given hold box (eq. (1)),
after per-limb mutual exclusion and a short temporal pass, yields the usage events.


full dataset number, though it is mildly optimistic on p1 since       0.3 and 0.5, together with the mean tIoU over matched events
those videos helped choose the parameters. The three protocols        as a direct measure of timing quality. We give these metrics
agree to within 0.4 F1 (table V), which indicates that nothing        overall, split into hands and feet, and split by route, and we
is overfit to the validation participant. We therefore use the        macro average over videos so that long climbs do not dominate
held out number as the headline result and the all 22 number          the score. Finally we report occlusion stratified frame recall,
(table I) for the finer grained breakdown by route and limb.          that is, recall computed separately over the ground truth frames
Metrics. We score at the level of usage events rather than            flagged as occluded and those flagged as visible, which directly
individual frames. A predicted usage and a ground truth usage         quantifies performance in the regime the dataset identifies as
are eligible to match only when they involve the same limb            hardest but never measures.
and the same hold. Among eligible pairs, we measure temporal
overlap with the temporal Intersection over Union,                   Baselines. We reproduce the dataset paper’s keypoint method
                                                                     under our own evaluation so that the comparison is fair. In
                                  |Tp ∩ Tg |                         that method, each model’s wrist or ankle keypoint defines an
                         tIoU =              ,                (2)
                                  |Tp ∪ Tg |                         area of interest, which is a box centered on the wrist for hands
where Tp and Tg are the predicted and ground truth frame             and a box extended downward for feet, made larger when only
intervals [21]. Matching is greedy and ordered by score. We          the ankle keypoint is available. The frame is then cropped to
sort the predicted events by confidence and assign each one          the route region, keypoints are stored across frames so that
to the unmatched ground truth event of the same limb and             a momentary detection failure does not break tracking, and a
hold with which it has the highest tIoU, provided that overlap       hold is counted as used once the area of interest overlaps it for
clears the threshold, so that every event is used at most once. A    at least 0.5 s. We use the same two backbones as the dataset
predicted event that finds a match is a true positive, a predicted   paper, namely YOLOv8-pose [17] with its ankle keypoints and
event that does not is a false positive, and a ground truth usage    ViTPose-L [16] with its coco 25 toe keypoints, and we tune
left unmatched is a false negative. We exclude true negatives,       each baseline’s area of interest margin and overlap thresholds
because the vast majority of holds in any video are never used       on p1 under exactly the procedure described above. Our
and counting them would inflate every score [4]. From these          reproductions land below the numbers published in the dataset
counts we report Precision, defined as TP/(TP + FP), Recall,         paper, because we do not replicate their exact per model margin
also called sensitivity and defined as TP/(TP + FN), and             tuning. The comparison we draw is therefore a same conditions
their harmonic mean F1 . We report all three at a tIoU above         one, in which our method and the baselines are evaluated
0, meaning any temporal overlap at all, which is the dataset         identically, and we cite the published numbers only for context
paper’s primary setting, and also at the stricter thresholds of      (table II).

                              V. R ESULTS                                     which reflects the much better temporal alignment that fingertip
                                                                              and toe precision gives us.
   Across all 22 videos at tIoU > 0, our pipeline reaches an
event F1 of 79.9%, with a Precision of 68.5 and a Recall of                                                       event F1 (%), held-out 20
97.2, and it reaches 90.2% on the held out 20 videos under
                                                                                    Method (same protocol)        tIoU > 0 ≥ 0.3 ≥ 0.5
the frozen p1 parameters. The accuracy breaks down sharply
by limb. Footholds are detected best, at an F1 of 89.8% over                        YOLOv8-pose (ankle) [17]          71.4         66.8   57.7
                                                                                    ViTPose-L (coco 25) [16]          67.2         61.0   39.9
all videos and 96.6% on the held out split, while handholds                         Ours (fingertip/toe)              90.2         88.7   83.2
are lower but still strong at 72.7%. This pattern mirrors the
                                                                                    Context: published ViTPose-L acc. 86.6% [4].
hand and foot gap reported for prior models, and it largely
closes it, because the toe keypoints localize feet very precisely             Table II. Same-protocol comparison. All methods tuned on
whereas hands stay harder on account of occlusion. The route                  p1 and evaluated on the held-out 20 videos. Our reproductions
comparison follows the same logic as the dataset paper, where                 of baselines fall below the published results; under identical
the easier green route is detected better than the orange one,                conditions our fingertip/toe method wins at every threshold,
at an F1 of 84.9 against 74.9 overall, the orange route being                 with the gap widening under strict timing thresholds.
harder because its holds sit close together. Recall stays very
high throughout, at 97.2% overall and 98.9% for feet, so the                     The baselines show the high recall and low precision profile
limiting factor for our method is over prediction.                            one would expect, since their wrist and ankle regions of interest
                                                                              fire on several neighbouring holds at once, most of all on the
                       orange (4c)        green (5a)        both (n=22)       densely packed orange route. For context, the dataset paper
tIoU    metric      overall hand foot overall hand foot overall hand foot
                                                                              reports a published ViTPose accuracy of 86.6% at tIoU > 0 [4].
                                                                              Our same conditions reproductions sit below this because we
        R (sens.)    97.3   95.3 99.4   97.0   95.8 98.4   97.2   95.6 98.9
        P            61.2   49.5 81.2   75.7   70.3 84.6   68.5   59.9 82.9   do not replicate their per model margin tuning, which is exactly
>0
        F1           74.9   64.7 88.9   84.9   80.8 90.7   79.9   72.7 89.8   why we compare against our own reproductions rather than
        mean tIoU    72.5    –    –     77.8    –    –     75.2    –    –     their published values.
        R (sens.)    94.0   89.2 99.4   94.4   91.4 98.0   94.2   90.3 98.7   Why the baselines fall behind. The two reproduced baselines
        P            59.2   46.2 81.2   73.7   67.1 84.2   66.5   56.7 82.7
≥ 0.3
        F1           72.4   60.4 88.9   82.6   77.0 90.3   77.5   68.7 89.6
                                                                              share that high recall and low precision profile for a structural
        mean tIoU    75.4    –    –     79.9    –    –     77.6    –    –     reason. Both anchor their region of interest at the wrist or the
        R (sens.)    86.0   76.5 96.4   89.5   84.6 95.0   87.8   80.5 95.7   ankle and then inflate it to reach the real contact point, and this
≥ 0.5
        P            54.3   40.0 78.6   69.9   62.3 81.9   62.1   51.1 80.3   is worst for YOLOv8-pose, whose ankle only keypoint forces a
        F1           66.3   52.1 86.1   78.3   71.4 87.7   72.3   61.8 86.9   large downward box to cover the toe [4]. On the orange route,
        mean tIoU    78.6    –    –     82.2    –    –     80.4    –    –
                                                                              where holds sit close together, such a box overlaps several holds
Table I. Quantitative Results. Event-level Precision, Recall,                 at once, so the method reports several simultaneous usages and
and F1 at three temporal-IoU thresholds, split by route and                   precision collapses, which is why our reproduced ViTPose-L
by hand/foot and averaged over all 22 videos using frozen                     manages only 39.9% F1 at tIoU ≥ 0.5. Fingertip and toe
p1 parameters. Footholds are detected most accurately and                     keypoints make the region unnecessary, because the contact
degrade least under strict timing, while the easier green route               point is the keypoint itself, so exactly one hold is selected per
consistently outperforms the dense orange route.                              limb and the per frame mutual exclusion rule settles the rare tie.
                                                                              The same mechanism explains why our advantage grows with
Timing degradation. Performance degrades gracefully as the                    the temporal threshold. Precise contact points produce intervals
timing requirement tightens. The overall F1 is 79.9% at tIoU >                whose start and end line up with the true grasp, whereas an
0, 77.5% at tIoU ≥ 0.3, and 72.3% at tIoU ≥ 0.5. The foot                     inflated box switches on too early and off too late.
F1 barely moves across these thresholds, going from 89.8 to
89.6 to 86.9%, whereas the hand F1 falls more steeply, from                         Configuration                       F1 @ tIoU > 0 (%)
72.7 to 68.7 to 61.8%, which reflects how much harder it is                         Body-part segmentation only                     1.1
to localize an occluded hand in time. The mean tIoU over                            + dense feature-change gate                    80.4
matched events actually rises as the threshold tightens, from                       Fingertip/toe proximity (final)                90.2
75.2 to 80.4, simply because only the well aligned detections
                                                                              Table III. Ablation (held-out 20). Two intuitively helpful ad-
survive the stricter cutoff.
                                                                              ditions both degrades the performance: body-part segmentation
Comparison with baselines. Under identical evaluation, and                    is unusable at the scale Sapiens requires, and the dense feature
with every hyperparameter tuned on the same validation                        change gate suppresses true usages.
participant, our method beats both reproduced baselines at
every threshold. On the held out 20 videos at tIoU > 0, we                    Error analysis. Our errors concentrate exactly where the pose
reach 90.2% against 71.4% for YOLOv8-pose and 67.2% for                       is least certain. Recall is uniformly high (table I), so missed
ViTPose-L. The gap widens as the timing requirement tightens,                 usages are rare, and the dominant error is over prediction. It is
and at tIoU ≥ 0.5 we reach 83.2% against 57.7% and 39.9%,                     worst for hands on the orange route, where precision drops to

49.5% at tIoU > 0, because the short and closely spaced moves                 Protocol                           headline F1 (%)
there, combined with frequent hand self occlusion, produce                    Held-out 20 (val = p1)                   90.2
brief spurious contacts on neighbouring holds. Feet stay easy                 All 22, frozen p1 params                 90.0
throughout, with a foot F1 of at least 86.9% at every threshold,              LOPO (each video tested once)            89.8
because toes are rarely occluded and footholds are better
                                                                      Table V. Protocol stability at tIoU >0. The three honest
separated on the wall. Near the top of the route the climber
                                                                      reporting protocols agree to within 0.4 F1 , indicating the
occupies a small part of the frame and pose confidence drops,
                                                                      hyperparameters chosen on the validation participant do not
which produces the short false positives visible in the qualitative
                                                                      overfit it.
timelines. None of these failure modes is one that appearance
cues would fix, because they all stem from keypoint uncertainty
under occlusion and small scale, and this is consistent with                             VI. Q UALITATIVE R ESULTS
the ablation result that richer cues do not help.                     Usage timelines. A per-(ℓ, h) timeline that overlays predicted
                                                                      usages against ground truth, colour-coded by TP/FP/FN, shows
     Frame recall (%)                 orange    green   both          predictions tracking the true bottom-to-top progression of the
                                                                      climb. Most usages are recovered with start and end frames
     Occluded GT frames (> 50%)        75.2     86.8    81.0
     Visible GT frames                 97.0     98.9    97.9
                                                                      close to the annotation, and the few errors are short: occasional
                                                                      false positives near the top of the wall, where the climber
Table IV. Occlusion-stratified frame recall. Temporal persis-         occupies a small fraction of the frame and pose confidence is
tence maintains usage through most occluded spans with no             lowest. The timelines also make the route difference visible—
explicit occlusion model; occlusion (mostly of hands) remains         on the densely-packed orange route, hand tracks show more
the hardest regime, consistent with the dataset.                      short spurious segments on adjacent holds than on the green
                                                                      route, matching the lower hand precision in table I.
Ablation study. Starting from the full keypoint model, the            Per-frame overlays. Frame-level overlays that draw the
two richer cues we implemented both reduce accuracy. Body             detected fingertips and toes together with the hold each limb is
part segmentation on its own is almost useless, at an F1 of           assigned confirm the central claim of the method: the contact
1.1%, because at the whole image scale that Sapiens needs,            keypoints land on the correct holds even when the wrist or ankle
the climber’s hands and shoes are simply too small to segment         is laterally offset or the foot is pointed, exactly the situations
reliably. The dense feature change gate, which we intended            that force wrist/ankle baselines to enlarge their region of interest.
as a way to add occlusion robustness, instead lowers F1 from          During hand self-occlusion—where the hand disappears behind
90.2% to 80.4%, because it suppresses genuine usages during           the torso for a span of frames—the gap-bridging stage keeps the
contact. Per frame mutual exclusion leaves the score essentially      correct hold assigned across the occluded interval rather than
unchanged at our tuned operating point, while removing the            terminating and restarting the usage, which is what preserves
densely packed false positives that begin to matter at the stricter   recall on occluded frames (table IV).
thresholds. The final model therefore relies on fingertip and         Feature visualization. A PCA of the dense foundation features,
toe proximity alone.                                                  and of their change against a climber-free clean plate, separates
                                                                      the climber cleanly in feature space. This clean separation
Occlusions. Splitting frame level recall by the dataset’s
                                                                      is what motivated our feature-change gate experiment; the
occlusion flags, we recover 81.0% of the occluded usage
                                                                      ablation, however, shows the signal does not improve detection
frames overall, broken down as 75.2% on the orange route and
                                                                      and in fact suppresses genuine contact (table III), so we report
86.8% on the green route, against 97.9% of the visible frames.
                                                                      the visualization only as a qualitative observation rather than
Occlusion remains the hardest regime, which agrees with the
                                                                      as a component of the method.
dataset paper, but the temporal persistence and gap bridging in
our method keep a usage alive through most occluded spans             VII. A PPLICATIONS : C OACHING S TATISTICS FOR F REE
without any explicit model of occlusion.                               Hold usage is the atomic unit of a climb. Once we know
Reporting protocol. Our headline number is stable across the which hold each limb used and when, an ascent stops being raw
way the data is split. The held out result of 90.2%, the all 22 video and becomes a structured sequence of events that can be
result with frozen parameters of 90.0%, and the LOPO cross measured, summarized, and compared across climbers. This
validation result of 89.8% all agree to within 0.4 F1 , which structure is what scoring, technique analysis, gym analytics,
indicates that the hyperparameters chosen on p1 do not overfit and assistive next hold guidance all ultimately rely on. We
it.                                                                 show that the structure is immediately useful by deriving a set
Sensitivity and timing. The method is not delicately tuned. of standard climbing performance statistics directly from our
The F1 is essentially flat across fingertip margin values from predicted usage events, with no additional model to train and
20 to 60 px and rises smoothly with the dwell threshold, so no extra annotation to collect.
neither setting needs to be hit precisely. All models are frozen         a) Statistics.: From the event stream alone we compute
and run per frame, and the inference cost is dominated by the six quantities that coaches care about. The total climb time is
pose backbone.                                                      the span from the first contact to the last release. The number

of moves is simply the count of usage events. The foot usage          wall and viewpoint; broader wall angles and camera placements
ratio is the fraction of those events that are feet, and it matters   remain to be evaluated.
because loading the legs rather than hanging on the arms
                                                                                                    R EFERENCES
is a hallmark of efficient technique, so a higher ratio tends
to indicate a stronger climber. The mean dwell per hold is             [1] M. Michenthaler, “Automated scoring in climbing competitions,” Master’s
                                                                           thesis, TU Wien, 2022.
the average duration of a usage, which serves as a proxy for           [2] J. Boulanger, L. Seifert, R. Hérault, and J.-F. Coeurjolly, “Automatic
hesitation and for forearm pump, since a tired or uncertain                sensor-based detection and classification of climbing activities,” Sensors,
climber lingers on each hold. The pace is the number of moves              2016.
                                                                       [3] M. Richardson, K. Petrini, and M. Proulx, “Climb-o-vision: A computer
per second, a measure of fluency. The mean limb flight time                vision driven sensory substitution device for rock climbing,” in Extended
is the average gap between releasing one hold and contacting               Abstracts of the CHI Conference on Human Factors in Computing
the next, which captures how crisp the movement is. Because                Systems, 2022.
                                                                       [4] A. Maschek and D. C. Schedl, “The way up: A dataset for hold usage
dwell is localized to individual holds in time, the holds with             detection in sport climbing,” in CVPRW, 2025.
the longest dwell also pick out the crux of the route, the section     [5] R. Khirodkar, T. Bagautdinov, J. Martinez, S. Zhaoen, A. James,
where climbers pause to plan their next move or to recover.                P. Selednik, S. Anderson, and S. Saito, “Sapiens: Foundation for human
                                                                           vision models,” in ECCV, 2024.
       b) Discriminative power.: These statistics separate the         [6] A. Kirillov, E. Mintun, N. Ravi, H. Mao, C. Rolland, L. Gustafson,
ten athletes cleanly. Across the dataset, climb time ranges from           T. Xiao, S. Whitehead, A. C. Berg, W.-Y. Lo, P. Dollár, and R. Girshick,
35 to 186 s, mean dwell from 3 to 11 s, and foot usage from 36             “Segment anything,” in ICCV, 2023.
                                                                       [7] N. Ravi, V. Gabeur, Y.-T. Hu, R. Hu, C. Ryali, T. Ma, H. Khedr, R. Rädle,
to 58%, which is more than enough spread to tell a fast, fluent,           C. Rolland, L. Gustafson, E. Mintun, J. Pan, K. V. Alwala, N. Carion,
leg driven ascent apart from a slow, hesitant, arm dependent               C.-Y. Wu, R. Girshick, P. Dollár, and C. Feichtenhofer, “SAM 2: Segment
one. These are exactly the quantities a coach would otherwise              anything in images and videos,” in ICLR, 2025.
                                                                       [8] H. Vrzáková, J. Koskinen, S. Andberg, A. Lee, and M. J. Amon, “Towards
extract by hand from the footage, and here we obtain them                  automatic object detection and activity recognition in indoor climbing,”
automatically from a single video.                                         Sensors, 2024.
       c) Agreement with ground truth.: A statistic is only useful     [9] R. Beltrán, J. Richter, G. Köstermeyer, and U. Heinkel, “Climbing
                                                                           technique evaluation by means of skeleton video stream analysis,” Sensors,
if it survives the move from ground truth events to our predicted          2023.
events. On the held out climbs, the statistics we compute             [10] Z. Cao, G. Hidalgo, T. Simon, S.-E. Wei, and Y. Sheikh, “OpenPose:
from our automatic predictions track those computed from the               Realtime multi-person 2d pose estimation using part affinity fields,”
                                                                           TPAMI, 2021.
annotations very closely, with a Pearson correlation of r = 1.00      [11] D. Pandurevic, P. Draga, A. Sutor, and K. Hochradel, “Analysis of
for total time, 0.94 for pace, 0.93 for mean dwell, and 0.84               competition and training videos of speed climbing athletes using feature
for foot usage ratio. Total time is essentially exact because it           and human body keypoint detection algorithms,” Sensors, 2022.
                                                                      [12] P. Elias, V. Skvarlova, and P. Zezula, “Speed21: Speed climbing motion
depends only on the first and last events of the climb, which              dataset,” in MMSports, 2021.
are the easiest to get right. Foot usage is the loosest of the four   [13] M. Andrić, F. Ricci, and F. Zini, “Sensor-based activity recognition and
because it inherits the residual hand false positives discussed            performance assessment in climbing: A review,” IEEE Access, 2022.
                                                                      [14] J. Boulanger, L. Seifert, R. Hérault, and J.-F. Coeurjolly, “Automatic
in the error analysis, yet a correlation of 0.84 is still strongly         sensor-based detection and classification of climbing activities,” Sensors,
indicative. Taken together, these results show that the training           2016.
free pipeline turns an ordinary single camera recording into          [15] C. Lugaresi, J. Tang, H. Nash, C. McClanahan, E. Uboweja, M. Hays,
                                                                           F. Zhang, C.-L. Chang, M. G. Yong, J. Lee et al., “MediaPipe: A
reliable coaching metrics, with no instrumented wall, no body              framework for perceiving and processing reality,” in CVPRW, 2019.
worn sensors, and no training specific to a given gym.                [16] Y. Xu, J. Zhang, Q. Zhang, and D. Tao, “ViTPose: Simple vision
                                                                           transformer baselines for human pose estimation,” in NeurIPS, 2022.
                      VIII. C ONCLUSION                               [17] G. Jocher, A. Chaurasia, and J. Qiu, “Ultralytics YOLOv8,” https://github.
                                                                           com/ultralytics/ultralytics, 2023.
   We presented a training-free method for hold-usage detection       [18] N. Ravi, V. Gabeur, Y.-T. Hu, R. Hu, C. Ryali, T. Ma, H. Khedr, R. Rädle,
in sport climbing that uses the fingertip and toe keypoints of             C. Rolland, L. Gustafson, E. Mintun, J. Pan, K. V. Alwala, N. Carion,
                                                                           C.-Y. Wu, R. Girshick, P. Dollár, and C. Feichtenhofer, “SAM 2: Segment
a frozen pose foundation model with a simple proximity and                 anything in images and videos,” arXiv preprint arXiv:2408.00714, 2024.
temporal-persistence rule. It reaches 90.2% event F1 on held-         [19] M. Oquab, T. Darcet, T. Moutakanni, H. V. Vo, M. Szafraniec, V. Khali-
out data (89.8% under cross-validation), outperforms same-                 dov, P. Fernandez, D. Haziza, F. Massa, A. El-Nouby, M. Assran,
                                                                           N. Ballas et al., “DINOv2: Learning robust visual features without
protocol reproductions of YOLOv8-pose and ViTPose, and is                  supervision,” TMLR, 2024.
most accurate on footholds. An ablation shows that richer             [20] M. Yan, X. Wang, Y. Dai, S. Shen, C. Wen, L. Xu, Y. Ma, and C. Wang,
foundation-model cues are unnecessary and even harmful,                    “CIMI4D: A large multimodal climbing motion dataset under human-
                                                                           scene interactions,” in CVPR, 2023.
arguing for minimal designs on this task.                             [21] F. Caba Heilbron, V. Escorcia, B. Ghanem, and J. Carlos Niebles, “Activ-
Limitations .We assume the holds bounding boxes are given, as              ityNet: A large-scale video benchmark for human activity understanding,”
provided by the dataset, and detect usage rather than the holds            in CVPR, 2015.
themselves; integrating zero-shot hold detection is future work.
Hands under prolonged occlusion remain the dominant error
source. Our reproduced baselines fall short of their published
accuracy, so comparisons should be read as same-conditions,
not as claims of accuracy state of the art over the published
ViTPose numbers. Finally, the dataset covers a single vertical

