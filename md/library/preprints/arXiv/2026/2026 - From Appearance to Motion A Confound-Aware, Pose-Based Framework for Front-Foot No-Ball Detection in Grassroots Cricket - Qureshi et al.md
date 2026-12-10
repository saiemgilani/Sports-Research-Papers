<!-- source: library/preprints/arXiv/2026/2026 - From Appearance to Motion A Confound-Aware, Pose-Based Framework for Front-Foot No-Ball Detection in Grassroots Cricket - Qureshi et al.pdf -->
<!-- item: https://arxiv.org/abs/2612.13816 -->
<!-- authors: Muhammad Danial Ahmad Qureshi, Yasir Mahmood, Syed Farooq Ali, Ehtesham ul Haq Dar, Atif Alvi -->
<!-- machine conversion from the stored PDF via pdftotext, 2026-12-10; equations, tables and figures are NOT preserved - consult the PDF for those -->

# From Appearance to Motion: A Confound-Aware, Pose-Based Framework for Front-Foot No-Ball Detection in Grassroots Cricket

                                                       ORIGINAL ARTICLE

  From Appearance to Motion: A Confound-Aware, Pose-Based
Framework for Front-Foot No-Ball Detection in Grassroots Cricket
  Muhammad Danial Ahmad Qureshi1 | Dr. Yasir Mahmood2 | Dr. Syed Farooq Ali1                                               |
                     Dr. Ehtesham ul Haq Dar1 | Dr. Atif Alvi1
            1
                Department of Artificial Intelligence, University of Management and Technology, Lahore, Punjab, Pakistan
  2
      Department of Computer Science and Software Engineering, College of Computing and Artificial Intelligence, United Arab
                         Emirates University (UAEU), P.O. Box 15551, Al Ain, United Arab Emirates

       Correspondence: Yasir Mahmood, Department of Computer Science and Software Engineering, United Arab Emirates
                            University, Al Ain, United Arab Emirates. yasir.mahmood@uaeu.ac.ae
                                               Received:       Revised:      Accepted:

Keywords: no-ball detection | grassroots cricket | pose estimation | deep ensemble | explainable AI | video analysis |
confounding



Abstract
Front-foot no-ball adjudication is routine in professional cricket, where multi-camera rigs and high frame rates
make the call straightforward. Grassroots cricket has none of that, and the deliveries are recorded on a single
phone from the side, at low resolution, against cluttered backgrounds. We study this setting across three stages
that move from what a picture looks like toward what actually happens on the pitch. First, we build an
explainable deep ensemble over region-of-interest crops, combining four convolutional backbones through a
stacking meta-learner, and reach an area under the curve of 0.864 on a large augmented test. SHAP and LIME
suggest the models lean on scene context as much as on the foot. We then test that suspicion directly. On a
balanced set of 83 labelled still images, a pose-geometry classifier that uses only stride and foot placement
reaches an area under the curve of 0.777, but a classifier built from nothing but colour histograms reaches
0.756 on the same images. The still frames are therefore separable by background alone, so single-frame
accuracy on this data cannot be read as evidence that a model has learned the rule. This motivates a video
pipeline that tracks the bowler at 60 frames per second, finds every delivery from the foot-separation signal,
locates the front foot at the plant, and judges it against the popping crease. On six continuous clips the detector
recovers all 38 deliveries with no false alarms, and the geometric decision separates clear no-balls from legal
deliveries with per-clip area under the curve up to 1.00, routing marginal deliveries to human review. The
work reframes a familiar classification task as a detection and geometry problem, and it is explicit about where
single-frame appearance ends and motion has to begin.
1 Introduction
One of those calls that an umpire makes time and time again in a match is a front-foot no-ball. It is short law.
When the ball is delivered, some part of the bowler's front foot, whether it is planted or still in the air, must be
behind the popping crease. This is a near-solved issue on television. A number of high frame rate cameras are
focused on a well-kept pitch, the point of view remains stationary and a third umpire can walk through the
delivery frame, one frame at a time, until the precise moment of contact is captured on the screen [1].

The amateur game doesn't have that. A club or academy match is typically recorded on one phone, set up off to
the side. The image is blurred, the crease is often barely discernible over the dry soil, people and kit are visible
in the background, and the camera wobbles as the person holding it moves. Nearly all published no-ball
detectors have been designed and evaluated for broadcast video in which the image is already crisp and steady
[2, 3, 4]. Those same appearance-based recipes are brought to the phone footage and the assumptions they rely
on fall away.

This paper treats the grassroots case seriously and proceeds through three stages to work through it. Every
stage takes the question deeper into the image, towards the delivery. The first is a standard appearance model,
an explainable deep ensemble over still frames, to the extent that the concept can be taken. The second
becomes a sceptic: it replaces raw pixels with body position and queries the extent to which the claimed
accuracy is actually due to geometry and the extent to which it is due to the background behind the bowler.
The answer is not the easy answer. The third stage reacts to that response. It removes single frames completely,
can play back motion, can pick up each delivery from a continuous clip and can check the front foot against the
crease at the time of landing.

There are three implications from this. The first is a region-focused deep ensemble with stacking and post-hoc
explanation which is a strong grassroots baseline, and is claimed to act much like appearance-based no-ball
classifiers do. The second is a confound analysis on the labeled stills, and we demonstrate that a classifier
trained with only a colour histogram is within a whisker of a classifier trained on body geometry; on these
frames, then, a good accuracy number doesn't really tell us much about whether a model has learned the rule.
The third is a video pipeline which extracts each delivery from a continuous clip as a separate clip, identifies
the bowler's front foot at the plant and applies a simple geometric rule to the deliveries, with an explicit review
band for the close ones. It has recovered all deliveries over six clips without any false alarms and on clean
deliveries the geometric call has an area under the curve of 1.00 per clip. The three stages are outlined in
Figure 1, and the results from each stage are passed on to the next.
FIGURE 1 | Overview of the three-stage study. Stage one classifies region-of-interest crops with a deep ensemble and explains
the predictions. Stage two tests whether single-frame accuracy reflects geometry or scene context. Stage three moves to video,
where each delivery is detected and the front foot is judged against the crease at contact, with a review band for marginal calls.
2 Related Work
2.1 No-ball and umpiring systems in cricket

As broadcast technology developed, so did automated umpiring. Leg-before-wicket and boundary decisions
are now supported by ball-tracking and trajectory systems, while several studies have introduced classical
vision or learning to third umpire tasks like run-outs and stumping [1, 5]. There is a small line of work for the
front-foot no-ball. Early works were based on image subtraction and edge cues to extract the foot and the
crease [3] and more recent works are based on transfer learning of broadcast frames [2, 4]. The reported
accuracies are good but the training and test footage is professional with clear markings and a non-moving
viewpoint. The broader body of literature on vision-based shot classification and delivery segmentation in
cricket is no exception to this trend, which relies on good video [6, 7]. The grassroots case, that with the soft
images and busy backgrounds, has been looked at by almost nobody.

2.2 Deep networks and ensembles for image classification

CNNs are still the preferred choice for image classification [8, 9]. The benefits of stacking small filters deeply
were demonstrated by VGG16 [10], very deep residual connections rendered networks trainable [11] and
inverted residuals were shown to be a low-cost way to achieve a bit of accuracy for cheap inference with
MobileNetV2 [12]. Single models wobble on small data, and ensembles are the usual cure; stacked
generalisation goes one step further and trains a meta-learner on the outputs of the base models [13]. Random
forests and support vector machines remain as meta-learners and as baselines [14, 15] and features and model
outputs have been weighted using attention [16].

2.3 Explainable AI

Deep classifiers do not explain themselves, making post-hoc explanation part of any careful evaluation. SHAP
assigns a game-theoretic attribution to each prediction based on its inputs [17], LIME approximates the local
surrogate function around a single prediction [18] and Grad-CAM selects the regions of the image that a
convolutional network learned on [19]. Here explanation is not window dressing. It's the first thing that gives
away the fact that the appearance models are reading the background and that hint is what we will test later.

2.4 Human pose estimation in sport

With markerless pose estimation, it is now possible to make biomechanical analysis from ordinary video,
without the need for markers.Markerless pose estimation has been working its way into the world of
biomechanical analysis without a lot of fanfare. Part affinity fields were introduced by OpenPose for multi-
person 2D pose [20], an efficient on-device pipeline was packaged by MediaPipe [21] and fast keypoint heads
were attached to real-time detectors by the YOLO family [22, 23]. A recent systematic review documents the
rate of their spread in sport [24]. We make use of pose twice: as a source of biomechanical features on single
frames, and as the backbone of a video pipeline that finds the delivery and the foot without any manual
annotation whatsoever.

3 Data
3.1 Still images

The still-image work is based on two sources. The first set is a public set of 77 real-match images, 52 no-ball
and 25 legal images, taken in the wild with motion blur and mixed angles. The other is our own collection of
148 images, 87 legal and 61 no-ball, which were collected in a controlled side-on format with minimal changes
in viewpoint at Bedian Spins Cricket Ground in Lahore. The two sets when combined yield 225 images, and
when cropped to the front foot of the bowler and the popping crease, a region-of-interest set of 149 images. As
the raw number of images is small, each set was expanded to approximately 2000 images with horizontal flips,
rotations, scaling, brightness and contrast changes, noise, and random crops, as is common for low-data image
problems [25]. The image data are listed in Table 1. The professional and grassroots capture conditions are
compared in Figure 2, while Figure 3 to 5 display sample images from the Kaggle, custom, and region-of-
interest data sets, respectively.

TABLE 1 | Summary of the image and video data used in this study.
                      Set                                    Items                                       Notes
Kaggle (still)                                         77 (52 NB / 25 L)                        real-match, uncontrolled
Custom (still)                                         148 (61 NB / 87 L)                        Bedian Spins, side-on
Combined (still)                                               225                                 Kaggle + custom
ROI crop (still)                                               149                                 foot + crease only
Augmented (each)                                             ≈ 2000                            flips, rotation, noise, crop
Pose subset (still)                                    83 (42 NB / 41 L)                        balanced, ground-truth
Video clips                                                6 at 60 fps                            side-on, ≈109 s total
Deliveries (video)                                             38                                   labelled per ball




FIGURE 2 | Professional against grassroots capture. The two settings differ in camera count, resolution, pitch condition,
viewpoint stability, and how the decision is made. These differences motivate a method built for noisy, low-data conditions.
3.2 Video clips

We took six side-on shots at 60 fps on a single mobile phone, portrait, 464 x 832 for the third stage. They are
approximately 109 seconds in total and each has several deliveries like a normal net or practice session would.
Each candidate that delivered the pipeline was then manually annotated as legal, no-ball, or borderline,
providing us with an annotation ground truth with which to score against. Importantly, the clips are taken from
the same dry, faint-crease surface that makes the still-image problem hard, and test the pipeline rather than
flatter it.




FIGURE 3 | Representative Kaggle samples. The top row shows no-ball instances where the front foot oversteps the popping
crease, and the bottom row shows legal deliveries.
FIGURE 4 | Representative samples from the custom set collected at Bedian Spins Cricket Ground under a controlled side-on
setup.




FIGURE 5 | Region-of-interest crops that isolate the bowler's front foot and the popping crease, which carry the decision for a
no-ball.


4 Proposed Framework
The framework is the three stages of Figure 1, taken in turn. The video stage carries the main methodological
weight and is drawn out in full in Figure 6.

4.1 Stage one: appearance-based deep ensemble
The first stage addresses the problem as a simple binary image classification. All images are cropped to the
area around the front foot and the crease, eliminating most of the background and concentrating the network
around the area of the frame that is going to make the call. Four base models are trained: a small convolutional
network, VGG16, ResNet50, and MobileNetV2 [10, 11, 12]. Each model produces a probability of a no ball.
Those probabilities are then combined a few different ways, by simple averaging, by weighted averaging, by
an attention-based combiner, and by a stacking meta-learner trained on the base outputs [13]. We chose
logistic regression as the meta-learner because we did not need a more complex combination of the base
probabilities. Writing pₘ for the no-ball probability from base network m, the meta-learner turns the four
numbers into a single score with a logistic map,

                         ŷ = σ( Σm=1 to M wm pm + b ),      σ(z) = 1 / (1 + e−z)      (1)

with M = 4, learned weights wₘ and bias b, and a crop is read as a no-ball once ŷ ≥ 0.5. Both the networks and
the meta-learner are trained under the binary cross-entropy loss
                        ℒ = −(1/N) Σi=1 to N [ yi log pi + (1 − yi) log(1 − pi) ],     (2)

where yᵢ ∈ {0, 1} is the true label and pᵢ the predicted no-ball probability for image i.
SHAP and LIME are then run over the trained models to see what they actually use [17, 18]. We come back to
those explanations in Section 5, because they are the first place the appearance approach starts to look shaky.
Figure 7 shows the training and inference pipeline for this stage.

4.2 Stage two: single-frame pose geometry

The second stage is to store the pixels and operate on the body geometry. Each image is processed by a
pose estimator that detects a keypoint head, and the largest person detected is assumed to be the bowler
[23, 22]. From the keypoints, we create a short list of biomechanical characteristics that describe the
delivery stride, each of which is divided by the length of the torso, which means that the zoom of the
camera is irrelevant. The seven features that go in are stride width, front foot position in front of the hips,
back foot position behind the hips, vertical distance between the feet, front knee angle, trunk lean, and
front shin angle. This is a seven dimensional vector that is used to train a logistic regression classifier, as
well as variants of random forest and support vector machine classifiers for comparison [14, 15]. All
numbers in this report are five-fold stratified cross-validated.

This stage is based on one question. If body geometry alone is sufficient to distinguish the classes,
perhaps one frame is all that is needed. To determine if any such separation exists, we add a deliberately
stupid baseline that does not include any pose or foot, just a colour histogram of the entire image. If that
colour baseline can also divide the classes, then the difference between legal and no-ball images is in the
scene, not in the delivery, and a one frame accuracy can't be relied upon. A permutation test and a
bootstrap interval are reported alongside the cross-validated scores, so that the reader can make their own
judgment about significance.

4.3 Stage three: video pipeline
The third stage runs on continuous video and returns a decision for every delivery. It has six steps, drawn in
Figure 6.
Pose tracking. Each frame passes through the pose estimator, which returns keypoints for everyone in view.
Bowler isolation. Over a clip the bowler is the one person who covers real horizontal ground, from run-up to
follow-through. We stitch detections into tracks by nearest-neighbour association and keep the track with the
widest horizontal range. That single rule picks the bowler out from the mostly static keeper and batter.
Delivery segmentation. A delivery stride is the point where the two feet are stretched furthest apart. Writing
xₐᴸ(t) and xₐᴿ(t) for the horizontal positions of the left and right ankles in frame t, the foot-separation signal is
                                          s(t) = | xaL(t) − xaR(t) |,        (3)

and a delivery is logged at every local maximum of s(t) that clears a height threshold η and sits clear of its
neighbours,
                               ℱ = { t* : s(t*) ≥ η, s(t*) = max |t−t*|≤δ s(t) }.   (4)

A raised-arm check, true when a wrist climbs above the shoulder near the peak, throws out the peaks that come
from the bowler simply standing or walking. What this buys us is a set of delivery instants pulled straight from
a long clip, with no manual cutting.
Plant-frame selection. Right around each peak the front foot drops and then plants. We take the frame where it
reaches its lowest point while the stride is still open, which is the moment of contact the law cares about.
Front-foot localisation. At the plant frame the front foot is simply the leading foot in the direction of travel,
read off the keypoints. That fixes the pixel position we then judge.
Crease calibration and decision. The camera does not move within a clip, so the popping crease sits in the
same place in every frame. We therefore calibrate it once for the clip rather than hunting for it frame by frame,
which is exactly how professional line-call rigs are set up. Written in normal form as ax + by + c = 0 with a² +
b² = 1, the signed distance from the front-foot point (xᶠ, yᶠ) to the crease is just
                                            d = a xf + b yf + c,          (5)

and the oriented margin is m = κ d, where κ ∈ {−1, +1} fixes the bowling direction so that a positive margin
means the foot is behind the crease. The call is then a three-way rule with a review band of half-width τ, where
τ is set by the measurement precision,
                      call = { legal, m ≥ τ; no-ball, m ≤ −τ; review, |m| < τ.             (6)

Any delivery whose margin lands inside the band goes to review rather than being forced into a call. That split
is the on-field-versus-third-umpire split of real cricket, put into the pipeline on purpose.
Everything here runs on off-the-shelf pose estimation and schoolbook geometry, so the pipeline needs
essentially no training and no manual annotation of the video beyond that one crease calibration.
FIGURE 6 | The proposed video pipeline. A continuous side-on clip is processed frame by frame with a pose estimator. The
bowler is isolated as the track with the largest horizontal travel. Deliveries are found as peaks in the foot-separation signal, gated
by a raised-arm check. At each delivery the plant frame is selected and the front foot is localised. A popping-crease reference,
calibrated once per static camera, is compared against the foot to produce a signed margin, which yields a legal or no-ball call, or
a review flag when the margin is within the measurement band.

4.4 Implementation
Pose estimation uses a YOLO keypoint model [23]. OpenCV handles video decoding, image processing, and
the geometric computations, and scikit-learn handles the classifiers and the statistics. The still-image ensemble
uses the standard settings described above. All of the video processing runs on a single CPU at interactive
speed, which is the point: the pipeline stays inside the budget of the setting it is meant for.
The measures we report are the usual ones. With TP, TN, FP, and FN standing for the counts of true and false
positives and negatives, precision, recall, and the F1 score are
                     P = TP / (TP + FP),         R = TP / (TP + FN),          F1 = 2PR / (P + R),             (7)

accuracy is (TP + TN) / (TP + TN + FP + FN), and ranking quality is captured by the area under the receiver
operating characteristic curve [26].
FIGURE 7 | Training and inference pipeline of the appearance stage: region-of-interest cropping, four convolutional backbones,
and an ensemble or stacking meta-learner over the base predictions.


5 Results
5.1 Stage one: appearance-based ensemble
Tables 2–8 present the appearance stage in each of the data variants. The individual networks are all over the
place on the raw Kaggle images (Table 2) which is what a small sample does. VGG16, ResNet50 and the
weighted ensemble just average out to the majority no-ball class, and get a score of zero on legal precision and
recall; MobileNetV2 does a bit better with an accuracy of 0.83. The stacking ensemble comes out on top with
0.92 accuracy, 0.90 macro F1, and 0.91 weighted F1. Several ensembles reach 0.92 accuracy with
augmentation (Table 3), and everything is stabilized. The custom set (Table 4) reveals a brutal domain shift.
The plain CNN, ResNet50, and the ensemble of MobileNetV2 plus CNN stumble and miss every sample on
the legal side, treating all the samples as no balls. Once again the stacking ensemble is the most balanced. The
custom set is recovered by adding the augmenting set (Table 5) and the attention ensemble achieves 0.77
accuracy. The pecking order for the combined set (Table 6) and augmented version (Table 7) is the same, and
the stacking ensemble accuracy is 0.83 on the augmented combined data.
The region-of-interest experiment (Table 8) is reduced to the foot and crease and produces the best and most
consistent numbers when tested on 1000 augmented images. The logistic-regression stacking ensemble is
accurate at 86.96 percent, while the MobileNetV2 and the MobileNetV2-plus-CNN ensembles are 0.818 and
0.50, respectively, under a coin flip. The confusion matrices are shown in Figure 9, accuracy, precision, recall
and F1 comparisons are shown in Figure 10 and accuracy is tracked in Figure 11 for each variant of the
datasets.
There is one proviso that must be emphasized. The 1000-image test is not a new sample of new match footage,
it's an augmented stress test based on a small sample of the held-out footage, so the numbers are optimistic
against real data that hasn't been seen.
We flag it here so the appearance results are read as what they are: a strong baseline, but one bound to
appearance.

TABLE 2 | Performance on the original Kaggle set. Ens1 = VGG16 + ResNet50, Ens2 = MobileNetV2 + CNN, MHA = multi-
head attention ensemble, Stacking = logistic-regression meta-learner. L = legal, NB = no-ball, P = precision, R = recall.
   Model            L-P          L-R           L-F1           NB-P              NB-R          NB-F1          Acc    Macro-F1         Weighted-
                                                                                                                                        F1
CNN                 0.33         0.20          0.25           0.56              0.71           0.62          0.50      0.44            0.47
VGG16               0.00         0.00          0.00           0.67              1.00           0.80          0.67      0.40            0.53
ResNet50            0.00         0.00          0.00           0.64              0.88           0.74          0.58      0.37            0.49
MobileNetV          1.00         0.50          0.67           0.80              1.00           0.89          0.83      0.78            0.81
2
Ens1                0.00         0.00          0.00           0.67              1.00           0.80          0.67      0.40            0.53
Ens2                0.57         1.00          0.73           1.00              0.62           0.77          0.75      0.75            0.76
Weighted            0.00         0.00          0.00           0.67              1.00           0.80          0.67      0.40            0.53
MHA                 0.67         0.50          0.57           0.78              0.88           0.82          0.75      0.70            0.74
Stacking            1.00         0.75          0.86           0.89              1.00           0.94          0.92      0.90            0.91



TABLE 3 | Performance on the augmented Kaggle set. M = macro average, W = weighted average.
 Model       L-P          L-R    L-F1       NB-P      NB-R     NB-F1           Acc     M-P        M-R       M-F1    W-P       W-R       W-F1
CNN          0.67         0.50   0.57       0.78       0.88     0.82           0.75    0.72       0.69       0.70   0.74      0.75       0.74
VGG16        1.00         0.75   0.86       0.89       1.00     0.94           0.92    0.94       0.88       0.90   0.93      0.92       0.91
ResNet5      0.50         0.50   0.50       0.75       0.75     0.75           0.67    0.62       0.62       0.62   0.67      0.67       0.67
0
MobileN      1.00         0.25   0.40       0.73       1.00     0.84           0.75    0.86       0.62       0.62   0.82      0.75       0.69
etV2
Ens1         1.00         0.50   0.67       0.80       1.00     0.89           0.83    0.90       0.75       0.78   0.87      0.83       0.81
Ens2         1.00         0.75   0.86       0.89       1.00     0.94           0.92    0.94       0.88       0.90   0.93      0.92       0.91
Weighted     1.00         0.25   0.40       0.73       1.00     0.84           0.75    0.86       0.62       0.62   0.82      0.75       0.69
MHA          1.00         0.75   0.86       0.89       1.00     0.94           0.92    0.94       0.88       0.90   0.93      0.92       0.91
Stacking     0.67         0.50   0.57       0.78       0.88     0.82           0.75    0.72       0.69       0.70   0.74      0.75       0.74



TABLE 4 | Performance on the custom set (no augmentation). Values are for the no-ball (NB) and legal (L) classes.
    Model            P_NB          R_NB            F1_NB               P_L             R_L               F1_L       Mac-F1            W-F1
CNN                  0.400          1.000             0.571            0.000           0.000             0.000       0.286            0.229
VGG16                0.714          0.417             0.526            0.696           0.889             0.781       0.653            0.679
ResNet50             0.400          1.000             0.571            0.000           0.000             0.000       0.286            0.229
MobileNetV2          0.385          0.417             0.400            0.588           0.556             0.571       0.486            0.503
Ens1                 0.563          0.750             0.643            0.786           0.611             0.688       0.665            0.670
Ens2                 0.400          1.000             0.571            0.000           0.000             0.000       0.286            0.229
Weighted             0.571          0.667             0.615            0.750           0.667             0.706       0.661            0.670
MHA                  0.455          0.417             0.435            0.632           0.667             0.649       0.542            0.563
Stacking             0.636          0.583             0.609            0.737           0.778             0.757       0.683            0.698
TABLE 5 | Performance on the augmented custom set. NB = no-ball, LB = legal ball.
   Model            P_NB       R_NB           F1_NB             P_LB             R_LB             F1_LB            Acc       Mac-F1           W-F1
CNN                 0.625      0.833            0.714           0.857             0.667           0.750            0.733      0.732           0.736
VGG16               0.407      0.917            0.564           0.667             0.111           0.190            0.433      0.377           0.340
ResNet50            0.400      1.000            0.571           0.000             0.000           0.000            0.400      0.286           0.229
MobileNetV          0.462      0.500            0.480           0.647             0.611           0.629            0.567      0.554           0.569
2
Ens1                0.400      1.000            0.571           0.000             0.000           0.000            0.400      0.286           0.229
Ens2                0.600      0.750            0.667           0.800             0.667           0.727            0.700      0.708           0.703
Weighted            0.600      0.750            0.667           0.800             0.667           0.727            0.700      0.708           0.703
Stacking            0.583      0.583            0.583           0.722             0.722           0.722            0.667      0.653           0.667
MHA                 0.692      0.750            0.720           0.824             0.778           0.800            0.767      0.764           0.768



TABLE 6 | Performance on the combined Kaggle and custom set. LB = legal ball, NB = no-ball, M = macro, W = weighted.
 Model      LB-P       LB-R    LB-F1      NB-P          NB-R     NB-F1           Acc      M-P         M-R          M-F1    W-P        W-R       W-F1
CNN         0.000      0.000   0.000      0.532         1.000     0.694      0.532        0.266       0.500        0.347   0.283      0.532     0.369
VGG16       0.625      0.682   0.652      0.696         0.640     0.667      0.660        0.660       0.661        0.659   0.663      0.660     0.660
ResNet50    0.000      0.000   0.000      0.532         1.000     0.694      0.532        0.266       0.500        0.347   0.283      0.532     0.369
MobileNe    0.488      0.955   0.646      0.750         0.120     0.207      0.511        0.619       0.537        0.427   0.628      0.511     0.413
tV2
Ens1        0.652      0.682   0.667      0.708         0.680     0.694      0.681        0.680       0.681        0.680   0.682      0.681     0.681
Ens2        0.539      0.636   0.583      0.619         0.520     0.565      0.575        0.579       0.578        0.574   0.581      0.575     0.574
Weighted    0.632      0.545   0.585      0.643         0.720     0.679      0.638        0.637       0.633        0.632   0.638      0.638     0.635
Stacking    0.690      0.909   0.784      0.889         0.640     0.744      0.766        0.789       0.775        0.764   0.796      0.766     0.763
MHA         0.583      0.636   0.609      0.652         0.600     0.625      0.617        0.618       0.618        0.617   0.620      0.617     0.617




TABLE 7 | Performance on the combined augmented set.
 Model      LB-P       LB-R    LB-F1      NB-P          NB-R     NB-F1           Acc      M-P         M-R          M-F1    W-P        W-R       W-F1
CNN          0.55       0.68   0.61       0.71          0.59      0.64           0.63     0.63        0.63         0.63    0.64       0.63      0.63
VGG16        0.60       0.73   0.66       0.76          0.64      0.69           0.68     0.68        0.68         0.67    0.69       0.68      0.68
ResNet50     0.52       0.77   0.62       0.75          0.48      0.59           0.60     0.64        0.63         0.60    0.66       0.60      0.59
MobileNe     0.58       0.82   0.68       0.80          0.54      0.64           0.65     0.69        0.68         0.66    0.71       0.65      0.65
tV2
Ens1         0.65       0.77   0.70       0.78          0.68      0.72           0.71     0.72        0.72         0.71    0.73       0.71      0.71
Ens2         0.63       0.79   0.70       0.77          0.66      0.71           0.70     0.70        0.72         0.70    0.71       0.70      0.70
Weighted     0.66       0.82   0.73       0.80          0.70      0.75           0.74     0.73        0.76         0.74    0.75       0.74      0.74
MHA          0.69       0.86   0.76       0.83          0.72      0.77           0.76     0.76        0.79         0.76    0.77       0.76      0.76
Stacking     0.74       0.91   0.82       0.88          0.78      0.83           0.83     0.81        0.85         0.82    0.83       0.83      0.83




TABLE 8 | Performance on the region-of-interest cropped set, evaluated on 1000 augmented images.
           Model                        Acc                         Precision                             Recall                       F1
Stacking (LR)                          86.96%                            0.833                            0.909                       0.870
MobileNetV2                            82.61%                            0.769                            0.909                       0.833
Ens2                                   82.61%                            0.769                            0.909                       0.833
VGG16                                  78.26%                            0.714                            0.909                       0.796
MHA                                    78.26%                            0.714                            0.909                       0.800
Ens1                             78.26%                   0.714                    0.909                   0.800
Weighted                         78.26%                   0.714                    0.909                   0.800
CNN                              73.91%                   0.727                    0.727                   0.729
ResNet50                         52.17%                   0.000                    0.000                   0.000



5.2 Explaining the appearance stage

The explanations fit together like a disconcerting narrative. At first glance, LIME (Figure 12) lights up the foot
and the crease on many correct crops, which is reassuring; however, the same maps change with anything in
the background. MobileNetV2 has the widest distribution of attributions (Figure 13) and nudges the decision in
the same manner as the base models on features unrelated to the foot. The two tools combine to suggest that
the context is seeping into the decision, and that is the suspicion that the next stage targets.




FIGURE 8 | Receiver operating characteristic curves for the appearance models on the 1000-image augmented test. The
stacking ensemble reaches an area under the curve of 0.864. ResNet50 sits on the diagonal at 0.50.
FIGURE 9 | Confusion matrices for the appearance models on the region-of-interest evaluation. Ensemble and stacking
approaches give the most balanced counts across legal and no-ball.




FIGURE 10 | Model comparison on accuracy, precision, recall, and F1 for the large augmented test. The stacking ensemble
leads, and ResNet50 degrades because of prediction collapse.
FIGURE 11 | Accuracy of all models across the dataset variants. The stacking ensemble is the most consistent across conditions.




FIGURE 12 | LIME explanation for a correctly classified crop. The most influential regions include the front foot and the
crease line, but the attribution also responds to background content.
FIGURE 13 | SHAP summary for the stacking ensemble. MobileNetV2 has the widest attribution range, and the base models
can reinforce each other on features that are not the foot.

5.3 Stage two: single-frame geometry and the confound

For the pose stage we work with a balanced ground-truth subset of 83 images, 42 no-ball and 41 legal. Pose
estimation finds the bowler and the front foot on every one of them; Figure 14 shows a few detections. The
numbers in Table 9 are the ones to use. The pose-geometry classifier achieves a cross-validated area under the
curve of 0.777 at 0.71 accuracy, with stride width and back-foot position being the most effective at separating
(Figure 15), and the ROC in Figure 16. The observed area is 0.762 with a null mean area of 0.496, and a p-
value of 0.002. The bootstrap 95 percent interval for the area is (0.65, 0.86).

Next, the probe that counts. Without any pose or foot information, a classifier trained on a colour histogram of
the image only achieves a cross-validated area under the curve of 0.756 on the same 83 images. This is
practically the same as the pose result. That is, the legal and no-ball stills can be distinguished by colour and
background only. The two classes were recorded in two different sessions and locations, and a model can get
mid-to-high 0.7 numbers by just reading the scene – not the foot. The message of the lesson is clear: a single-
frame accuracy, whether it is obtained by a convolutional ensemble or from pose geometry or from a simple
colour histogram, does not constitute evidence that the model has learned the no-ball rule. That's the real-life
impetus to video.

TABLE 9 | Single-frame pose-geometry results on the balanced ground-truth subset (83 images), with the colour-histogram
confound probe. All scores are five-fold cross-validated. For the pose-geometry logistic-regression model, a label-permutation
test gives p = 0.002 and the bootstrap 95 percent interval for the area under the curve is [0.65, 0.86].
                 Method                                   ROC-AUC                                     Accuracy
Pose-geometry (logistic regression)                      0.777 ± 0.124                                0.71 ± 0.10
Pose-geometry (random forest)                            0.710 ± 0.065                                0.69 ± 0.10
Pose-geometry (SVM, RBF)                                 0.702 ± 0.120                                0.70 ± 0.09
Colour histogram (confound probe)                        0.756 ± 0.102                                    —
FIGURE 14 | Pose-based front-foot detection on still images. The leading foot is recovered on every image, which supplies the
geometric features and the confound analysis.




FIGURE 15 | Distribution of the pose-geometry features for legal and no-ball images. Stride width and back-foot position carry
the strongest single-feature signal, and the combined classifier reaches an area under the curve of 0.78.
FIGURE 16 | Receiver operating characteristic for the pose-geometry classifier under five-fold cross-validation.

5.4 Stage three: video detection and geometric decision

The six clips and their per-ball ground truth are used to score the video stage. The detector proposed 38
candidate deliveries, and each one was a true delivery – no false alarms, 100 per cent detection accuracy. The
foot-separation signal for a 22-second clip is displayed in figure 17 with the deliveries marked, and the front
foot pinned down at each delivery is displayed in figure 18 for the same clip.

The position of the front foot on the call is lined up with the per-clip crease at the plant. Each clip has a fixed
camera and we score within the clip and pool. The signed margin is the area under the curve between legal and
no-ball, and is 1.00 on one clip, 0.89 on another, 0.72 on a third, and 0.50 on a fourth. That fourth clip is a
series of marginal no-balls, the front foot landing within a few pixels of the crease, the sub centimetre variety
of call a human umpire sends upstairs. Pooled over all the definitive deliveries the area under the curve is 0.69.
The per-clip breakdown is shown in Table 10.

These numbers have a certain integrity. The geometric call understands when a delivery is clearly legal or
clearly over the line and on the clean clips it understands all the balls. If it's a real line-ball, then a single side-
on phone can't fix it and the best thing to do is not to bluff a decision. Figure 19 is a call on a delivery, front
foot, crease and margin between the front foot and the crease. The review band is the one that absorbs the
marginal deliveries and it gets its position on the basis of the data and not for caution.

TABLE 10 | Video results per clip. Detection precision is the fraction of detected candidates that were real deliveries. Verdict
AUC is the separation of the geometric margin against the per-ball ground truth.
              Clip                           Dur (s)                        Deliveries                     Verdict AUC
WA0038                                        30.1                               9                              0.89
WA0039                                        23.2                               5                              1.00
WA0043                                         5.5                               2                          single-class
WA0044                                               5.6                                 3                single-class
WA0045                                              22.0                                 10             0.50 (marginal)
WA0046                                              22.5                                 9                    0.72
Total / pooled                                      ≈109                                 38                   0.69
Detection precision across all clips: 38 of 38 candidates were real deliveries (100%).




FIGURE 17 | Automatic delivery segmentation of a 22-second clip. Each peak in the foot-separation signal is a delivery stride,
detected without manual cutting.




FIGURE 18 | Front-foot localisation at the plant for every delivery segmented from a single clip. The bowler is identified and
the leading foot is marked on each ball.
6 Limitations
There are some boundaries that restrict what we can say. The video evaluation is based on six clips and 38
deliveries, which is sufficient to validate detection and to characterise the geometric call, but insufficient to
make a strong statement about verdict accuracy. The pipeline is not stress-tested across viewpoints, all the
clips are shot from the same camera position. The crease is hand-calibrated once per clip, which works well for
a fixed camera, but is still a manual step. The marginal deliveries are at the upper limit of the accuracy of the
verdict for phone footage, because the crease may be hard to see and the resolution may be low. The point of
confusion that we point to is baked into the way the data was collected on the stills, and it would decrease if
legal and no-ball examples were collected in the same session and setting. None of this has anything to do with
the main conclusion: single-frame accuracy on this data is complicated and video geometry is the more solid
basis for the decision.




FIGURE 19 | Geometric decision rendered on a delivery. The front foot, the calibrated popping crease, and the signed margin
give the call, with marginal margins routed to review.


8 Conclusion and Future Work

We wanted to find out about front-foot no-balls in grassroots cricket and traced the issue from appearance to
motion. An explainable deep ensemble gives a good appearance baseline and achieves an area under the curve
of 0.864 on the augmented test. A confound analysis then reveals a colour histogram that matches body
geometry in the same stills – the single-frame accuracy here is reading the scene, not the rule. So we have
developed a video pipeline that identifies all deliveries in a continuous clip, identifies the front foot at contact
and compares it with the crease using an explicit review band. In six clips, it identifies every delivery without
false alarms and the geometric call distinguishes between clear no balls and legal deliveries with an area under
the curve of up to 1.00, which are sent for review.

The road ahead is fairly clear. A foot-tip and shoe keypoint model would refine the measurement that currently
restricts the number of marginal calls, higher frame-rate and higher resolution capture would raise the
resolution limit, and a light calibration routine would remove the manual step from the crease. A larger multi-
camera collection would allow for the same level of confidence in the accuracy of verdicts as is currently
available for the detection. The bigger picture goes beyond cricket. If there is a physical definition behind a
visual decision, it is worthwhile to ask if the classifier learned the definition or if it is a shortcut, and when it is
a shortcut, it's typically a geometry of the event that is the path to take.

Data Availability
Available from the corresponding author on reasonable request.

Conflicts of Interest
The authors declare that there is no conflict of interest regarding the publication of this article.

Funding
This research is fully funded by the Office of the Associate Provost for Research at United Arab Emirates
University through its agreements with participating publishers for open-access publication.

Acknowledgments

In compiling the custom dataset, Moiz Ullah Moaz (Student at COMSATS University), Muhammad Affan
Mirza (Student at Arfa Karim Tower) and Abdul Subhan Majeed (Student at Govt College Gulberg) had a
significant role in a controlled environment at Bedian Spins Cricket Ground, Lahore, Pakistan. The authors are
also grateful to the help and co-operation of the staff of the cricket ground and the ground owner in obtaining
the dataset.

References
1. Ganesh N. Iyer, V. Bala Vignesh, S. Srihari, K. Neethu, and Zaid Hasan. 2020. “Automated Third Umpire Decision
     Making in Cricket Using Machine Learning Techniques.” In Proceedings of the 4th International Conference on
     Intelligent Computing and Control Systems (ICICCS), 1216–1221. IEEE.
2. Sazzad Das, Md. Mahbubur Rahman, et al. “Deep Transfer Learning-Based Foot No-Ball Detection in Live Cricket
     Match.” Computational Intelligence and Neuroscience 2023 (2023): 2398121.
3. Anik Chowdhury, Md. Sohel Rahman, and Md. Ashiqur Rahman. “Application of Computer Vision in Cricket: Foot
     Overstep No-Ball Detection.” Journal of Physics: Conference Series. Also available via ResearchGate 314449012.
4. V. M. Vinod, J. Vijayalakshmi, G. Murugesan, S. Bhoovitha, A. Aravindan, and S. Varshini. 2024. “Revolutionizing
      Cricket: Deep Learning Solutions for Accurate No-Ball Detection.” In Proceedings of the IEEE International
      Conference on Computing and Communication Technologies, 1–6. IEEE.
5. Ashish Kumar, Sourav Garg, et al. “Cricket Umpire Assistance and Ball Tracking System Using a Single Smartphone
     Camera.” arXiv preprint arXiv:2007.14152.
6. Md. Ferdouse Ahmed Foysal, Mohammad Shakirul Islam, Asif Karim, and Nafis Neehal. “Shot-Net: A Convolutional
     Neural Network for Classifying Different Cricket Shots.” Communications in Computer and Information Science
     1035 (2019): 111–120.
7. M. J. Ferdous, M. Billah, J. Karmoker, M. R. Ameen, A. Islam, and M. O. Faruqe. “Automated Wicket-Taking Delivery
      Segmentation and Weakness Identification in Cricket Videos Using OCR-Guided YOLOv8 and Trajectory
      Modeling.” arXiv preprint arXiv:2510.00000.
8. Alex Krizhevsky, Ilya Sutskever, and Geoffrey E. Hinton. 2012. “ImageNet Classification with Deep Convolutional
     Neural Networks.” In Advances in Neural Information Processing Systems (NeurIPS), Vol 25, 1097–1105.
9. Yann LeCun, Yoshua Bengio, and Geoffrey Hinton. “Deep Learning.” Nature 521, no. 7553 (2015): 436–444.
10. Karen Simonyan, and Andrew Zisserman. “Very Deep Convolutional Networks for Large-Scale Image Recognition.”
     International Conference on Learning Representations (ICLR). arXiv:1409.1556.
11. Kaiming He, Xiangyu Zhang, Shaoqing Ren, and Jian Sun. 2016. “Deep Residual Learning for Image Recognition.” In
     Proceedings of the IEEE Conference on Computer Vision and Pattern Recognition (CVPR), 770–778.
12. Mark Sandler, Andrew Howard, Menglong Zhu, Andrey Zhmoginov, and Liang-Chieh Chen. 2018. “MobileNetV2:
     Inverted Residuals and Linear Bottlenecks.” In Proceedings of the IEEE Conference on Computer Vision and Pattern
     Recognition (CVPR), 4510–4520.
13. David H. Wolpert. “Stacked Generalization.” Neural Networks 5, no. 2 (1992): 241–259.
14. Leo Breiman. “Random Forests.” Machine Learning 45, no. 1 (2001): 5–32.
15. Corinna Cortes, and Vladimir Vapnik. “Support-Vector Networks.” Machine Learning 20, no. 3 (1995): 273–297.
16. Ashish Vaswani, Noam Shazeer, Niki Parmar, Jakob Uszkoreit, Llion Jones, Aidan N. Gomez, Lukasz Kaiser, and
     Illia Polosukhin. “Attention Is All You Need.” Advances in Neural Information Processing Systems (NeurIPS) 30.
17. Scott M. Lundberg, and Su-In Lee. 2017. “A Unified Approach to Interpreting Model Predictions.” In Advances in
     Neural Information Processing Systems (NeurIPS), Vol 30, 4765–4774.
18. Marco Tulio Ribeiro, Sameer Singh, and Carlos Guestrin. 2016. ““Why Should I Trust You?”: Explaining the
     Predictions of Any Classifier.” In Proceedings of the 22nd ACM SIGKDD International Conference on Knowledge
     Discovery and Data Mining, 1135–1144.
19. Ramprasaath R. Selvaraju, Michael Cogswell, Abhishek Das, Ramakrishna Vedantam, Devi Parikh, and Dhruv Batra.
     2017. “Grad-CAM: Visual Explanations from Deep Networks via Gradient-Based Localization.” In Proceedings of
     the IEEE International Conference on Computer Vision (ICCV), 618–626.
20. Zhe Cao, Gines Hidalgo, Tomas Simon, Shih-En Wei, and Yaser Sheikh. “OpenPose: Realtime Multi-Person 2D Pose
     Estimation Using Part Affinity Fields.” IEEE Transactions on Pattern Analysis and Machine Intelligence 43, no. 1
     (2021): 172–186.
21. Camillo Lugaresi, Jiuqiang Tang, Hadon Nash, Chris McClanahan, Esha Uboweja, Michael Hays, Fan Zhang, Chuo-
     Ling Chang, Ming Guang Yong, Juhyun Lee, et al. “MediaPipe: A Framework for Building Perception Pipelines.”
     arXiv preprint arXiv:1906.08172.
22. Joseph Redmon, Santosh Divvala, Ross Girshick, and Ali Farhadi. 2016. “You Only Look Once: Unified, Real-Time
      Object Detection.” In Proceedings of the IEEE Conference on Computer Vision and Pattern Recognition (CVPR),
      779–788.
23. Glenn Jocher, Ayush Chaurasia, and Jing Qiu. 2023. “Ultralytics YOLO.” https://github.com/ultralytics/ultralytics,
     Software, version 8.
24. Aritz Badiola-Bengoa, and Amaia Mendez-Zorrilla. “The Application of Deep Learning Human Pose Estimation in
     Sport: A Systematic Review.” Sports Medicine - Open 11.
25. Connor Shorten, and Taghi M. Khoshgoftaar. “A Survey on Image Data Augmentation for Deep Learning.” Journal of
     Big Data 6, no. 1 (2019): 60.
26. Tom Fawcett. “An Introduction to ROC Analysis.” Pattern Recognition Letters 27, no. 8 (2006): 861–874.
