<!-- source: library/preprints/arXiv/2026/2026 - Selective Transfer of Motion Priors for Monocular and Multi-View Human Motion Capture - Wang et al.pdf -->
<!-- item: https://arxiv.org/abs/2612.41765 -->
<!-- authors: Kaiwen Wang, Kaili Zheng, Wei Hu, Yiming Shi, Chenyi Guo, Ji Wu -->
<!-- machine conversion from the stored PDF via pdftotext, 2026-12-29; equations, tables and figures are NOT preserved - consult the PDF for those -->

# Selective Transfer of Motion Priors for Monocular and Multi-View Human Motion Capture

                                                         Selective Transfer of Motion Priors
                                                 for Monocular and Multi-View Human Motion Capture
                                                   Kaiwen Wang1,*               Kaili Zheng1,*          Wei Hu1                       Yiming Shi1                          Chenyi Guo1,†                  Ji Wu1,2,3,†
                                                           1                                                                                                   2
                                                               Department of Electronic Engineering, Tsinghua University                                           College of AI, Tsinghua University
                                                                          3
                                                                              Beijing National Research Center for Information Science and Technology
                                                                                {wkw23,zkl25,huw26,sym23}@mails.tsinghua.edu.cn
                                                                           guochy@mail.tsinghua.edu.cn                                           wuji_ee@tsinghua.edu.cn
                                                                                         *                         †
                                                                                             Equal contribution.       Corresponding authors.


                                                                      Abstract
arXiv:2612.41765v1 [cs.CV] 25 Dec 2026




                                                                                                                                                      Input              SAM 3D Body                  FlowHMR              Ours

                                            Vision-based motion capture brings 3D movement analysis
                                         to everyday sports settings. A single camera can capture an
                                         athlete’s posture clearly while leaving motion in depth ambigu-
                                         ous. Video-conditioned motion models can recover plausible
                                         trajectories while missing details of the observed pose. We
                                         selectively transfer two motion priors from a frozen model to                                                         One camera                                      Four cameras
                                         a body fitted to the images. Predicted foot support constrains                Foot sliding (mm/frame)   40                                              12
                                                                                                                                                                                                                      Ray-Lateral
                                         translation during stance. Predicted pelvis displacements guide                                                              SAM 3D Body                                     Agreement
                                                                                                                                                 30                  54.45, 30.95                 9
                                         depth refinement. The same framework extends naturally to                                                                                                                    43.29, 9.28
                                                                                                                                                                                                        Ours
                                                                                                                                                 20                                               6     39.83, 4.00
                                         multiple cameras by incorporating geometric constraints from                                                   Ours                 FlowHMR
                                         additional views. Compared with temporal SMPL fitting, our                                              10
                                                                                                                                                        49.68, 6.99           70.61, 5.21         3
                                                                                                                                                                                                                       EasyMoCap
                                                                                                                                                                                                                          46.67, 5.62
                                         method reduces foot sliding on EgoHumans and Harmony4D                                                   0                                               0
                                         by 52.3% with one camera and 19.4% with four. Monocular                                                   45           55           65             75     38           42        46            50
                                         world-space acceleration error decreases by 23.6% across                                                                                      MPJPE (mm)

                                         these datasets and by 26.7% in the fast-paced basketball                        Fig. 1: Top. A badminton return. Colored curves in the 3D views trace the
                                         sequences of Human-M3.                                                          path of the pelvis. Bottom. Mean errors on EgoHumans and Harmony4D.
                                                                                                                         Lower left is better.
                                         1. Introduction
                                         Vision-based motion capture reconstructs human movement                            Video-conditioned motion models learn how poses evolve
                                         from video for applications such as character animation, sports                 over time [1], [10], [11]. In a badminton lunge, for example, a
                                         analysis and 3D replay [1], [2]. These applications require both                motion model can keep the supporting foot steady yet underes-
                                         accurate body poses and a consistent trajectory through the                     timate how far the other foot reaches. A single-image estimator
                                         scene [3], [4]. Even when individual poses match the video                      may capture the full stride while allowing the supporting foot
                                         closely, errors in the trajectory can distort the distance a person             to drift. We observe this trade-off in Fig. 1. FlowHMR [11]
                                         travels and the speed at which they move.                                       produces less foot sliding, while SAM 3D Body [8] gives more
                                            In sports, video from one or a few cameras offers a practical                accurate poses.
                                         way to study how athletes accelerate, stop and change direction                    Translating the generated body can align one foot with the
                                         during training and competition [5]. How accurately we can                      image, but it cannot change the distance between the feet. We
                                         measure these movements depends in part on the viewing                          instead fit the pose to the available views and borrow two cues
                                         angle. An athlete running toward a camera can cover several                     from a frozen motion model. Both cues describe how the body
                                         meters while remaining near the same point in the image [6].                    moves without specifying where the athlete starts or how far
                                         A side view makes the distance traveled much easier to judge.                   the legs reach.
                                            Recent single-image models recover detailed body poses                          The first is foot support. We use the predicted timing
                                         across a wide range of activities [7], [8]. SAM 3D Body [8],                    of support to constrain the velocity of the corresponding
                                         in particular, achieves strong 2D alignment between projected                   foot region on the fitted body. During stance, the pelvis can
                                         body keypoints and the observed person. Even a close match                      continue forward while the foot stays planted. For the foot to
                                         in the image plane leaves uncertainty along the viewing ray.                    remain fixed in the scene, its backward movement relative to
                                         Frame-to-frame depth errors can therefore make a stationary                     the pelvis must match the forward movement of the pelvis. The
                                         foot appear to drift in 3D. Temporal smoothing [9] can                          motion model indicates when this relation holds. The fitted leg
                                         suppress jitter, but it can also soften rapid changes in motion.                constrains how far the pelvis moves.

   The second is pelvis displacement. Between stances, the            Video                     Support-guided fit         Depth refinement
feet provide little guidance about translation. We use the                                                                t−1
                                                                                                                                               depth
motion model to estimate how far the pelvis travels over short                     SAM 3D Body
                                                                                                                              t
                                                                                                                                  Initial   Refined
intervals. This lets us bring visual estimates from different
                                                                                                                          t+1
frames to a common instant before combining them. Each
                                                                                    FlowHMR
local estimate remains anchored to the video, even if the model                                                Foot support
misjudges the total distance traveled.
   As we add cameras, we continue to extract both cues from                                                     Pelvis displacement
the same video. Moving the pelvis along the primary viewing
ray preserves its projection in that image but can shift it
substantially in a side view. We use the size of this projected    Fig. 2: FlowHMR supplies support (green) and pelvis motion (orange).
shift to limit depth corrections. This allows a complementary      Support constrains the fit and its refinement. For each target time t, predicted
view to constrain the reconstruction more strongly than another    displacements bring visual estimates to t before we refine depth along the
                                                                   viewing ray (open to blue markers).
camera looking in nearly the same direction.
   We evaluate selective transfer on EgoHumans [12], Har-
mony4D [13] and Human-M3 [14]. With one camera, pre-                  We run FlowHMR [11] once per person and window on
dicted displacements improve velocity estimates most during        the primary video. Support from the generated feet guides the
rapid motion toward or away from the camera. As more views         temporal fit. We then refine depth at fixed pose. One rotation
constrain depth, the benefit of displacement diminishes, while     per window, estimated from centered hips and shoulders,
support continues to reduce foot sliding.                          aligns the predicted pelvis trajectory Ft with the visual fit.
                                                                   Only differences of Ft enter the optimization.
2. Related Work                                                    3.1. Transferring foot support
Visual body fitting. Monocular methods fit bodies to de-
                                                                   Regional support weights. During push-off, the heel can
tections [15], regress parameters [16], [17] or train with
                                                                   lift while the forefoot stays planted. We score each region
fitting in the loop [18]. Dense cues constrain the surface
                                                                   separately. For person i, time t and region r, let sitr measure
beyond joint locations [8], [19]. Cross-view matching [20]
                                                                   vertex speed and hitr the mean height above a local floor
enables triangulation [21] and fitting [22]. Other methods
                                                                   estimated from the predicted mesh during slow motion. We
fuse estimates [2], [23] or refine monocular predictions across
                                                                   set
views [24]. BundleMoCap [25] interpolates latent keyframes.                                            (︃
                                                                                                              sitr
                                                                                                                      )︃
MAMMA [26] predicts dense landmarks, visibility, uncer-                       qitr = 1{hitr ∈ H} max 1 −           ,0 .        (1)
                                                                                                             vmax
tainty and contact.
    Motion priors for reconstruction. Learned priors capture       A swinging foot can pass close to the floor. Within H =
pose uncertainty [6], transitions [27] or motion sequences [28].   [−3, 5] cm, weight falls linearly to zero at vmax = 1 m/s. If the
GLAMR [3] uses trajectories predicted from local motion as         local floor estimate fails, we weight all foot regions uniformly
anchors for global optimization. SLAHMR [4] combines cam-          during fitting and omit support coupling during refinement.
era motion and human motion priors to recover scene scale and         Translation during stance. Let Rt be the visual pelvis and
trajectories. We use predicted pelvis displacements to compare     Xtk the offset of a foot point in world axes, omitting the
visual depth estimates at a common instant, independent of the     person index. Its world velocity is vtk = (Rt − Rt−1 + Xtk −
trajectory origin.                                                 Xt−1,k )/∆t. During stance, pelvis motion compensates for the
    Foot support and translation. Footplant constraints reduce     relative motion of the foot. This constrains translation without
sliding in motion editing [29] and physics-based capture [30].     prescribing a landing position. We use the Huber penalty [34]
Rempe et al. [31] predict contact timing for dynamics opti-        ρ and speed scale vs ,
mization. WHAM [1] and GVHMR [10] refine trajectories us-                                    ∑︁
                                                                                                i,t,k bitk ρ(∥vitk ∥/vs )
ing foot contact and joint stationarity, respectively. ExMR [32]                 Lfoot = λs               ∑︁              .      (2)
                                                                                                max(1, i,t,k bitk )
refines hand and foot rotations. We use FlowHMR [11], trained
with simulation feedback, to estimate when each foot region        The weight bitk equals qitr at the heel. The two forefoot
is stationary. Applying these weights to a separate visual fit     points split their regional weight equally. We normalize over
lets the fitted body take a different stride.                      all people and valid intervals in the window.

3. Method                                                          3.2. Refining depth with predicted pelvis motion
Overview. We fit one body per person to a calibrated video or      From displacement to depth. At the deepest point of a
a synchronized set of views (Fig. 2). We initialize SMPL [33]      lunge toward the camera, the pelvis is closer than in the
from each person’s SAM 3D Body (SAM3DB) [8] meshes                 surrounding frames. A median of their depths can shorten the
with one shape per window, yielding initial poses and trans-       lunge. Instead, each fitted position Rj predicts the pelvis at
lations (Init). In one view, body size and translation estimates   time t by adding Ft − Fj . The unknown origin of F cancels.
supply metric scale. Extrinsics place the body in the scene.       Let Zt denote optical-axis depth in the primary camera and

dt the unit ray from that camera to Rt . The target correction         add Lfoot during fitting and refine pelvis depth at fixed pose
rt satisfies                                                           with Eq. (4).
                                                                          For each frame with at least two usable views, we estimate a
         Zt (Rt + rt dt ) = median Zt (Rj + Ft − Fj ).          (3)    translation from 12 joint projections. We shift each continuous
                                 j∈Nt
                                                                       track by the componentwise median of its translations. This
Nt includes t and frames within 0.25 s on either side in               constant shift preserves velocities. Tracks without estimates
the same window and uninterrupted primary track. We skip               stay fixed.
refinement where the primary observation is missing. If the
fitted and predicted paths differ only by a constant offset,           4. Experiments
rt = 0 even during rapid motion.
    Sensitivity to other views. Moving along dt preserves the          4.1. Data and protocol
pelvis projection in the primary view but can shift it in other        On EgoHumans [12] and Harmony4D [13], we use external
views. We measure this sensitivity by ht = L2 d⊤     t Ht dt , where
                                                                       views with supplied boxes and identities. The released SMPL
Ht approximates the translation curvature of the other views’          fits serve as reference. We exclude sequences listed in public
reprojection terms (Sec. 3.3). We fix Jacobians and robust             SAM3DB training metadata. We report 13 EgoHumans test se-
weights at initialization. The scale L is the median sum of            quences separately from 24 training-split badminton sequences
both leg lengths times ∆t/(1 s). With only the primary view,           and evaluate 36 Harmony4D sequences.
ht = 0.                                                                   Each sequence has two camera layouts. Starting from dif-
    Keeping support during refinement. Refining depth in-              ferent primary views, we add cameras with complementary
dependently in each frame can displace a planted foot. We              viewing directions. We weight layouts and sequences equally.
couple consecutive corrections during support and retain the              At 20 Hz, all methods share 138,325 person-frames for one
pelvis acceleration penalty with weight λr . For a window of           camera and 136,295 for four cameras, where we require at
T frames, set R̄t = Rt + ct dt and minimize                            least two usable views.
             ∑︂ [︁                                                        We measure joint position and acceleration errors in world
           1
                  (ct − rt )2 + ht c2t + wt (ct − ct−1 )2
                                                          ]︁
           2                                                           coordinates (W-MPJPE, W-Accel, 22 joints) and relative to the
             t                                                         pelvis (MPJPE, Accel, 21 joints). Foot sliding (FS) averages
                                                                (4)
                                    ¨ ∥2 .
                             ∑︂
             + λr L2 T T−2        ∥R̄ t                                the predicted 3D displacement of each heel or big toe over
                             t                                         frame pairs where the corresponding reference point moves
We set wt = pt / max(1 − pt , ϵ) with pt = maxr qitr /(1 +             less than 10 mm [1], [10].
(d⊤                 2                                                     For three Human-M3 basketball clips [14], we link
  t (Rt − Rt−1 )/L) ) to weaken coupling across large depth
jumps. Here ϵ is machine precision. Solving the pentadiagonal          YOLOX [35] detections across frames and views. We score
system gives a translation ct dt that we apply to every joint.         15 world and 14 pelvis-relative joints at recorded timestamps.
                                                                       Heel and toe references are unavailable.
3.3. Temporal SMPL fitting
                                                                       4.2. Implementation
We jointly fit all frames in a window. For each camera c,
                                                                       We freeze FlowHMR (flowhmr_latest) for both the 20
we match projections u of SMPL surface samples to image
                                                                       Hz priors and the 30 Hz baseline resampled to 20 Hz (20
points y obtained by projecting corresponding points on the
                                                                       steps, unit guidance, seed zero, no postprocessing). We fit
SAM3DB mesh. Let Dt x = xt −(xt−1 +xt+1 )/2. We penalize
                                                                       translations and 24 rotations in 6D [36] over 3–120 frames
reprojection error and abrupt image motion over K cameras,
                                                                       using 512 points per view and 250 Adam [37] steps of size
             1 ∑︂
                 K                                                     0.003. We set λs = 0.12 with one camera and 0.06 otherwise.
 Limage =          ⟨ρ(∥u − y∥/S) + m ρ(∥Dt u∥/S)⟩w,c . (5)
             K c=1                                                     4.3. Comparison with existing methods
                                                                       Table 1 groups methods by camera count. Within each setting,
Here S is a pixel tolerance, w weights observed points and m
                                                                       we separate methods that predict their own poses from those
requires valid neighbors in the same view.
                                                                       that use the same SAM3DB meshes.
   Let Xtj denote the offset of joint j from the pelvis.
                                                                          Monocular capture. We evaluate HMR 2.0 [7],
Smoothing world joints Rt + Xtj couples every joint to
                                                                       WHAM [1], GVHMR [10], ExMR [32] and FlowHMR [11]
the same translation. Pelvis and foot-offset accelerations can
                                                                       on the same tracks. We orient each global trajectory once
cancel during stance and reinforce each other during swing.
                                                                       per person-window. W-Accel and FS are independent of the
We regularize pelvis translation and joint offsets separately,
                       ⟨︂      ⟩︂                                      trajectory origin. FlowHMR achieves the lowest errors on
         Lmotion = λr ∥R̈t ∥2 + ⟨ρ(∥Dt Xtj ∥/ℓt )⟩ .        (6)        both metrics across all three groups.
                                                                          Our fit improves on FlowHMR in MPJPE across all groups.
We average over people, time and 21 joint offsets. The metric          On badminton, MPJPE falls from 57.14 to 36.70 mm while
tolerance ℓt corresponds to S at pelvis depth. From Init, the          FS rises from 4.40 to 5.72 mm/frame.
temporal fit minimizes Limage +Lmotion +Lrot +Ldepth , where              Fitting the FlowHMR translation to the image cor-
Ldepth constrains pelvis-relative joint depths in one view. We         respondences in each frame increases badminton FS to

Table 1: W-MPJPE and W-Accel measure world errors without alignment to ground truth. MPJPE and Accel are pelvis-relative. Positions use mm, accelerations
m/s2 and foot sliding (FS) mm/frame. Dashes indicate no shared scene origin. Tables 1–4 mark the best and second-best values including ties at displayed
precision. We rank both groups together per camera count. Lower is better.
                                    EgoHumans test (13)                     EgoHumans badminton (24)                                Harmony4D (36)
Method                   W-MPJPE MPJPE W-Accel Accel           FS W-MPJPE MPJPE W-Accel Accel                   FS W-MPJPE MPJPE W-Accel Accel                       FS
One camera · separate pose predictions
HMR 2.0                    337.99 118.79      31.241 11.183 44.20       345.44 122.42      57.109 12.449 80.69            270.98 104.39      36.517 17.008 59.44
WHAM (camera)              264.05 98.86       20.378 5.956 23.11        286.28 83.77       26.284 4.823 40.30             234.42 82.82       18.749 6.323 34.34
GVHMR (global)                   – 98.80       7.193 5.250 5.31              – 64.38        5.200 3.440 5.00                   – 73.81        6.269 4.635 7.90
ExMR (global)                    – 87.27       6.311 4.721 5.89              – 59.37        4.128 2.962 7.70                   – 72.02        4.769 3.886 10.48
FlowHMR (global)                 – 80.80       6.001 4.772 3.49              – 57.14        3.849 3.138 4.40                   – 75.90        4.156 3.691 6.37
   + 2D fit                209.76 80.80        8.982 4.772 15.10        348.04 57.14        8.919 3.138 21.29             269.04 75.90        6.758 3.691 19.82
One camera · shared SAM3DB meshes
SAM 3D Body                115.70 80.75       23.925   9.928 27.17       97.78    41.93    28.709     8.684 32.22         152.47     53.29   21.664 12.301 31.47
Init (SAM3DB + SMPL fit)   114.06 77.36       24.209   9.609 27.54       95.75    37.38    28.721     8.623 32.20         151.50     50.38   21.506 11.243 30.60
Init + SmoothNet           116.38 80.53        9.169   5.856 15.76       95.68    43.07     7.444     3.335 16.28         151.61     53.38    6.310 4.094 17.44
Init + temporal fit        114.73 76.86        8.643   4.588 13.96       93.34    36.69     7.017     2.911 14.05         142.81     48.54    5.985 3.749 15.32
Ours                       108.44 76.98        7.111   4.626 6.55        83.72    36.70     4.844     2.940 5.72          139.02     48.47    4.735 3.751 7.99
Four cameras · separate pose predictions
HeatFormer                  105.90 84.85      21.033 13.368 36.19       103.39    68.26    21.639 13.773 31.43             82.44     65.14   20.449 15.660 32.98
Four cameras · shared SAM3DB meshes
Triangulation                59.84 70.77      12.704   8.586 13.24       50.47    36.69      6.605    5.597    7.04        45.13     39.62    8.598        8.101 11.51
Ray-Lateral Agreement        58.12 69.81      12.218   8.065 12.15       49.88    36.11      6.391    5.331    6.81        44.58     38.51    7.896        7.488 9.88
EasyMoCap                    60.25 66.65       5.941   4.079 5.50        49.83    39.08      3.409    2.488    4.18        46.08     43.95    3.660        3.147 6.86
  + 2D refinement            62.64 67.81       5.661   4.058 5.17        50.29    39.17      3.352    2.458    4.20        46.31     44.03    3.606        3.110 6.73
Temporal fit                 52.10 65.85       6.255   4.176 5.83        39.71    31.40      3.470    2.558    4.12        36.88     36.04    3.489        3.054 5.20
Ours                         52.09 65.92       6.111   4.191 4.25        39.63    31.39      3.424    2.569    3.28        36.84     36.04    3.467        3.061 4.38


21.29 mm/frame. This 2D fit moves both feet together, leaving                 Table 2: Human-M3 basketball. We score 5,812 of 8,255 person-frames and
the distance between them and MPJPE unchanged.                                4,580 triples at about 10 Hz. Units follow Table 1.
   Shared observations. The SAM 3D Body row reports joints                    Method                      W-MPJPE              MPJPE         W-Accel            Accel
regressed directly from the predicted meshes. For Init, we                    One camera
fit SMPL to the same meshes. SmoothNet [9] smooths the                        FlowHMR                                –            73.38            5.653        5.193
                                                                              FlowHMR + 2D fit                  523.57            73.38           12.385        5.193
resulting joint trajectories, while our temporal fit optimizes                Temporal fit                      555.00            66.69           11.062        5.369
pose and translation jointly. Averaged over sequences, adding                 Ours                              540.67            66.67            8.107        5.469
the priors to this fit reduces W-MPJPE from 121.54 to 115.40                  Three or four cameras
mm, W-Accel from 6.80 to 5.19 m/s2 and FS from 14.66 to                       Triangulation                     189.99            68.00           12.889        7.552
6.99 mm/frame.                                                                EasyMoCap                         228.63           104.17            7.887        6.208
                                                                              Temporal fit                      179.71            57.61            8.561        5.399
   Four cameras. We average HeatFormer [38] predictions in                    Ours                              178.22            57.75            8.173        5.409
world coordinates. Triangulation, Ray-Lateral Agreement [23]
and the body fits share SAM3DB projections. EasyMoCap [22]                                       W-MPJPE gain (mm)                  FS reduction (mm/frame)
triangulates BODY25 points and fits SMPL, optionally refining
the fit in 2D. Our method has the lowest W-MPJPE and FS                          EgoHumans
                                                                                 test
in all three groups. On Harmony4D, for example, W-MPJPE                                        3.97     1.20     0.29     0.02       2.30    1.84     1.90      1.69
drops from 46.08 mm with EasyMoCap to 36.84 mm with
our method. Most of this difference is already present in                        Badminton
the temporal fit (36.88 mm). Across all sequences, the priors                                  4.34     0.80     0.16     0.06       3.88    1.72     0.99      0.86
mainly reduce FS (4.96 to 4.00 mm/frame), with little change
in W-MPJPE (40.52 to 40.48 mm).                                                  Harmony4D
                                                                                               1.07     0.07     0.03     0.02       3.38    1.42     1.14      0.88
   Basketball on Human-M3. Relative to temporal fitting, the
                                                                                 Cameras        1        2            3    4          1       2        3         4
priors reduce W-Accel by 26.7% with one camera and 4.5%
with three or four (Table 2). Pelvis-relative acceleration error              Fig. 3: Gains from combining both cues on the same tracks. Left, reduction
rises slightly. FlowHMR gives the lowest monocular W-Accel,                   in W-MPJPE (mm) over support alone. Right, reduction in sliding over
while the full fit has lower MPJPE (66.67 vs. 73.38 mm).                      displacement alone (mm/frame). Larger gains are better.
Cross-view identity errors contribute to the large world errors
on this dataset.                                                              ment to support reduces W-MPJPE by 4.34 mm with one
                                                                              camera and just 0.06 mm with four. With four cameras, adding
4.4. Ablation Study                                                           support to displacement still reduces FS by 0.86 mm/frame.
Support and displacement across views. We vary the camera                       In two-camera layouts, only the primary view is usable in
count on fixed tracks (Fig. 3). In badminton, adding displace-                13.1% of person-frames. These account for 93.7% of the total

Table 3: Effects of support and displacement on global motion. Root Vel. measures mean 3D pelvis velocity error (m/s) between consecutive frames. We
retain the same 138,325 primary-view person-frames at every camera count and fix λs = 0.06 wherever support is enabled. Other units follow Table 1.
                                       EgoHumans test                                        EgoHumans badminton                              Harmony4D
Fit                      W-MPJPE       Root Vel.    W-Accel           FS       W-MPJPE         Root Vel.     W-Accel     FS    W-MPJPE       Root Vel.   W-Accel      FS
One camera
Temporal fit                 114.73       0.464        8.643        13.96            93.34        0.419        7.017   14.05      142.81        0.324      5.985   15.32
Support only                 112.16       0.409        8.258         9.44            88.43        0.332        6.435    7.63      140.54        0.258      5.148    9.45
Displacement only            108.59       0.323        7.276         9.39            86.21        0.265        5.187   10.36      140.44        0.225      4.846   12.38
Both                         108.19       0.316        7.129         7.09            84.10        0.242        4.855    6.47      139.46        0.221      4.769    9.00
Four cameras
Temporal fit                  55.61       0.238        6.379         5.94            40.84        0.141        3.550    4.24       37.46        0.141      3.552     5.39
Support only                  55.44       0.234        6.280         4.11            40.72        0.140        3.511    3.35       37.38        0.140      3.529     4.50
Displacement only             55.55       0.235        6.297         5.80            40.76        0.139        3.514    4.21       37.44        0.140      3.534     5.37
Both                          55.42       0.232        6.229         4.11            40.66        0.139        3.490    3.34       37.36        0.139      3.518     4.49


      (a) Fencing       Reference     SAM 3D Body     FlowHMR                 Ours             (b) Badminton      Reference    SAM 3D Body    FlowHMR         Ours




       Front toe                                                                                   Pelvis

      (c) Striking      Reference     SAM 3D Body     FlowHMR                 Ours                (d) Roll        Reference    SAM 3D Body    FlowHMR         Ours




      Right heel                                                                                   Pelvis


Fig. 4: Monocular capture rendered from a common viewpoint per action. Faded and solid meshes show the first and last of five frames, aligned at the initial
pelvis. Each plot follows the circled point from its own starting position (open dot). Dots show consecutive frames. The dashed reference and all predictions
share a scale within each action.

Table 4: Monocular results averaged over sequences. Smoothed SMPL                             Displacement alone gives a lower pelvis velocity error than
provides support only, with zero predicted displacement. Units follow Table 1.                support alone (0.265 vs. 0.332 m/s). Combining them gives
Method             Motion source      W-MPJPE MPJPE W-Accel Accel                     FS      the lowest error on both measures.
Temporal fit —                          121.54      49.69      6.798        3.623 14.66          Source of motion priors. Table 4 compares three sources in
Ours         Smoothed SMPL              117.34      49.72      5.384        3.644 7.82
Ours         GVHMR                      116.34      49.70      5.367        3.650 7.84
                                                                                              the same solver. With support from smoothed SMPL meshes
Ours         FlowHMR                    115.40      49.68      5.194        3.640 6.99        and Ft − Fj = 0 in Eq. (3), FS falls to 7.82 mm/frame.
                                                                                              Both GVHMR [10] and FlowHMR further reduce W-MPJPE.
Table 5: Monocular velocity error (m/s). Both variants take the median of
                                                                                              FlowHMR also lowers FS on every sequence, bringing the
local depth estimates. Ours first shifts each estimate to the target frame using              mean to 6.99 mm/frame.
predicted pelvis motion. Wins count sequences with lower error for ours.                         To check whether lower FS comes at the expense of rapid
Motion                                 w/o displacement prior          Ours       Wins        foot motion, we measure 3D velocity error at reference foot
Pelvis in depth, fastest 10%                                0.347      0.264      73/73       speeds of at least 1.5 m/s. Replacing smoothed SMPL with
Pelvis in depth, remaining 90%                              0.173      0.158      72/73       FlowHMR reduces the mean error from 0.747 to 0.722 m/s,
Moving foot (≥ 1.5 m/s)                                     0.743      0.722      70/73
                                                                                              with gains on 68 of 73 sequences.
                                                                                                 Rapid motion in depth. Table 5 holds FlowHMR support
W-MPJPE reduction from adding displacement. When both                                         fixed and varies only Ft − Fj in Eq. (3). We rank intervals by
views are usable, the gain is just 0.05 mm.                                                   absolute reference pelvis speed along the optical axis in each
   Table 3 separates the two effects. In monocular badminton,                                 layout. Predicted displacement reduces velocity error along
support alone nearly halves FS, from 14.05 to 7.63 mm/frame.                                  this axis by 24% in the fastest tenth and 9% elsewhere.

  Extending the median in Eq. (3) to the whole track within                       [8] X. Yang, D. Kukreja, D. Pinkus, T. Fan, J. Park, S. Shin, J. Cao, J.-
each window raises W-MPJPE from 115.40 to 134.51 mm.                                  W. Liu, N. Ugrinovic, A. Sagar, J. Malik, M. Feiszli, P. Dollár, and
                                                                                      K. Kitani, “SAM 3D Body: Robust Full-Body Human Mesh Recovery,”
The local estimate is more accurate on 70 of 73 sequences.                            in Proc. IEEE/CVF CVPR, 2026, pp. 7209–7219.
                                                                                  [9] A. Zeng, L. Yang, X. Ju, J. Li, J. Wang, and Q. Xu, “SmoothNet: A
4.5. Qualitative Results                                                              Plug-and-Play Network for Refining Human Poses in Videos,” in Proc.
                                                                                      ECCV, 2022, pp. 625–642.
Our fit tracks the advancing toe in Fig. 4(a) and keeps the heel                 [10] Z. Shen, H. Pi, Y. Xia, Z. Cen, S. Peng, Z. Hu, H. Bao, R. Hu, and
nearly still in (c), where SAM3DB predicts substantial drift.                         X. Zhou, “World-Grounded Human Motion Recovery via Gravity-View
   The pelvis trajectories in Fig. 4(b,d) start at the same point,                    Coordinates,” in Proc. SIGGRAPH Asia, 2024, pp. 1–11.
                                                                                 [11] Z. Wang, C. Zhao, Q. Shuai, J. Lin, H. Li, Z. Ling, Y. Wen, J. Li,
allowing us to compare both the distance and direction of                             D. Kang, C. Guo, and L. Bao, “FlowHMR: Physically Plausible Motion
travel. Each dot marks a successive frame, so wider spacing                           Capture from Video,” arXiv:2610.03691, 2026. [Online]. Available:
indicates faster motion. In badminton (b), our fit closely                            https://arxiv.org/abs/2610.03691
follows the direction and spacing of the reference points.                       [12] R. Khirodkar, A. Bansal, L. Ma, R. Newcombe, M. Vo, and K. Kitani,
                                                                                      “Ego-Humans: An Ego-Centric 3D Multi-Human Benchmark,” in Proc.
During the roll (d), the pelvis travels a shorter distance in the                     IEEE/CVF ICCV, 2023, pp. 19 807–19 819.
FlowHMR reconstruction than in the reference. Our fit more                       [13] R. Khirodkar, J.-T. Song, J. Cao, Z. Luo, and K. Kitani, “Harmony4D: A
closely reproduces the extent of the movement as the athlete                          Video Dataset for In-The-Wild Close Human Interactions,” in Advances
                                                                                      in Neural Information Processing Systems, vol. 37, 2024, pp. 107 270–
turns over.                                                                           107 285.
                                                                                 [14] B. Fan, S. Wang, W. Guo, W. Zheng, J. Feng, and J. Zhou,
                                                                                      “Human-M3: A multi-view multi-modal dataset for 3d human pose
5. Conclusion                                                                         estimation in outdoor scenes,” arXiv:2308.00628, 2023. [Online].
A motion model can identify the planted foot yet misjudge                             Available: https://arxiv.org/abs/2308.00628
                                                                                 [15] F. Bogo, A. Kanazawa, C. Lassner, P. Gehler, J. Romero, and M. J.
the length of a step. Transferring support timing and local                           Black, “Keep It SMPL: Automatic Estimation of 3D Human Pose and
pelvis displacements lets us fit the stride to the images.                            Shape from a Single Image,” in Proc. ECCV, 2016, pp. 561–578.
Displacements help most during rapid motion in depth with                        [16] A. Kanazawa, M. J. Black, D. W. Jacobs, and J. Malik, “End-to-End
                                                                                      Recovery of Human Shape and Pose,” in Proc. IEEE/CVF CVPR, 2018,
one camera. Support reduces sliding even when several views                           pp. 7122–7131.
already locate the athlete accurately.                                           [17] K. Wang, K. Zheng, Y. Shi, C. Guo, and J. Wu, “Towards Metric-Aware
                                                                                      Multi-Person Mesh Recovery by Jointly Optimizing Human Crowd in
                                                                                      Camera Space,” in Proc. IEEE/CVF CVPR, 2026.
Acknowledgement                                                                  [18] N. Kolotouros, G. Pavlakos, M. J. Black, and K. Daniilidis, “Learning to
                                                                                      Reconstruct 3D Human Pose and Shape via Model-Fitting in the Loop,”
This work was supported by the Beijing Natural Science                                in Proc. IEEE/CVF ICCV, 2019, pp. 2252–2261.
Foundation (Grant No. L252171).                                                  [19] Y. Xu, S.-C. Zhu, and T. Tung, “DenseRaC: Joint 3D Pose and Shape
                                                                                      Estimation by Dense Render-and-Compare,” in Proc. IEEE/CVF ICCV,
                                                                                      2019, pp. 7759–7769.
AI usage statement                                                               [20] J. Dong, W. Jiang, Q. Huang, H. Bao, and X. Zhou, “Fast and Robust
The authors used OpenAI Codex for code implementation,                                Multi-Person 3D Pose Estimation From Multiple Views,” in Proc.
                                                                                      IEEE/CVF CVPR, 2019, pp. 7784–7793.
experimental analysis, drafting and editing the manuscript,                      [21] K. Iskakov, E. Burkov, V. Lempitsky, and Y. Malkov, “Learnable
and preparing tables and figures. An image generation model                           Triangulation of Human Pose,” in Proc. IEEE/CVF ICCV, 2019, pp.
helped explore layouts for Fig. 2. All meshes depict model                            7717–7726.
                                                                                 [22] “EasyMoCap - Make human motion capture easier.” GitHub, 2021.
outputs or reference reconstructions.                                                 [Online]. Available: https://github.com/zju3dv/EasyMocap
                                                                                 [23] F. Koleini, A. Helmy, P. Wang, and X. Cao, “Trust the Ray,
References                                                                            Not the Depth: Ray-Lateral Agreement for Multi-View 3D Human
                                                                                      Pose Fusion,” arXiv:2611.23513, 2026. [Online]. Available: https:
 [1] S. Shin, J. Kim, E. Halilaj, and M. J. Black, “WHAM: Reconstructing              //arxiv.org/abs/2611.23513
     World-grounded Humans with Accurate 3D Motion,” in Proc. IEEE/CVF           [24] H. Xie, S. Xu, C. Guo, M. U. Saleem, W. Wu, C. Chen, A. Helmy,
     CVPR, 2024, pp. 2070–2080.                                                       P. Wang, and H. Xue, “Monocular Models Are Strong Learners for
 [2] Y. Zhang, Z. Li, L. An, M. Li, T. Yu, and Y. Liu, “Lightweight Multi-            Multi-view Human Mesh Recovery,” in Proc. ECCV, 2026, pp. 175–
     Person Total Motion Capture Using Sparse Multi-View Cameras,” in                 194.
     Proc. IEEE/CVF ICCV, 2021, pp. 5560–5569.                                   [25] G. Albanis, N. Zioulis, and K. Kolomvatsos, “BundleMoCap: Efficient,
 [3] Y. Yuan, U. Iqbal, P. Molchanov, K. Kitani, and J. Kautz, “GLAMR:                Robust and Smooth Motion Capture from Sparse Multiview Videos,” in
     Global Occlusion-Aware Human Mesh Recovery With Dynamic Cam-                     20th ACM SIGGRAPH European Conference on Visual Media Produc-
     eras,” in Proc. IEEE/CVF CVPR, 2022, pp. 11 038–11 049.                          tion (CVMP), 2023.
 [4] V. Ye, G. Pavlakos, J. Malik, and A. Kanazawa, “Decoupling Human and        [26] H. Cuevas-Velasquez, A. Yiannakidis, S. Shin, G. Becherini,
     Camera Motion From Videos in the Wild,” in Proc. IEEE/CVF CVPR,                  M. Höschle, J. Tesch, T. Obersat, T. Alexiadis, E. Halilaj, and M. J.
     2023, pp. 21 222–21 232.                                                         Black, “MAMMA: Markerless accurate multi-person motion acquisi-
 [5] S. D. Uhlrich, A. Falisse, Ł. Kidziński, J. Muccini, M. Ko, A. S. Chaud-        tion,” in Proc. IEEE/CVF CVPR, 2026, pp. 7175–7186.
     hari et al., “OpenCap: Human movement dynamics from smartphone              [27] D. Rempe, T. Birdal, A. Hertzmann, J. Yang, S. Sridhar, and L. J. Guibas,
     videos,” PLOS Computational Biology, vol. 19, no. 10, p. e1011462,               “HuMoR: 3D Human Motion Model for Robust Pose Estimation,” in
     2023.                                                                            Proc. IEEE/CVF ICCV, 2021, pp. 11 488–11 499.
 [6] N. Kolotouros, G. Pavlakos, D. Jayaraman, and K. Daniilidis, “Proba-        [28] M. Kocabas, N. Athanasiou, and M. J. Black, “VIBE: Video Inference
     bilistic Modeling for Human Mesh Recovery,” in Proc. IEEE/CVF ICCV,              for Human Body Pose and Shape Estimation,” in Proc. IEEE/CVF
     2021, pp. 11 605–11 614.                                                         CVPR, 2020, pp. 5252–5262.
 [7] S. Goel, G. Pavlakos, J. Rajasegaran, A. Kanazawa, and J. Malik, “Hu-       [29] L. Kovar, J. Schreiner, and M. Gleicher, “Footskate Cleanup for Motion
     mans in 4D: Reconstructing and Tracking Humans with Transformers,”               Capture Editing,” in Proc. ACM SIGGRAPH Symp. Computer Anima-
     in Proc. IEEE/CVF ICCV, 2023, pp. 14 783–14 794.                                 tion, 2002, pp. 97–104.

[30] S. Shimada, V. Golyanik, W. Xu, and C. Theobalt, “PhysCap: Phys-     [33] M. Loper, N. Mahmood, J. Romero, G. Pons-Moll, and M. J. Black,
     ically Plausible Monocular 3D Motion Capture in Real Time,” ACM           “SMPL: a skinned multi-person linear model,” ACM Transactions on
     Transactions on Graphics, vol. 39, no. 6, pp. 1–16, 2020.                 Graphics, vol. 34, no. 6, pp. 1–16, 2015.
[31] D. Rempe, L. J. Guibas, A. Hertzmann, B. Russell, R. Villegas, and   [34] P. J. Huber, “Robust estimation of a location parameter,” Annals of
     J. Yang, “Contact and Human Dynamics from Monocular Video,” in            Mathematical Statistics, vol. 35, no. 1, pp. 73–101, 1964.
     Proc. ECCV, 2020, pp. 71–87.                                         [35] Z. Ge, S. Liu, F. Wang, Z. Li, and J. Sun, “YOLOX: Exceeding
[32] T. Wehrbein and B. Rosenhahn, “ExMR: Extremity motion refinement          YOLO series in 2021,” arXiv:2107.08430, 2021. [Online]. Available:
     for monocular human motion capture,” arXiv:2610.26213, 2026.              https://arxiv.org/abs/2107.08430
     [Online]. Available: https://arxiv.org/abs/2610.26213                [36] Y. Zhou, C. Barnes, J. Lu, J. Yang, and H. Li, “On the Continuity
                                                                               of Rotation Representations in Neural Networks,” in Proc. IEEE/CVF
                                                                               CVPR, 2019, pp. 5738–5746.
                                                                          [37] D. P. Kingma and J. Ba, “Adam: A method for stochastic optimization,”
                                                                               in Proc. International Conference on Learning Representations (ICLR),
                                                                               2015.
                                                                          [38] Y. Matsubara and K. Nishino, “HeatFormer: A neural optimizer for
                                                                               multiview human mesh recovery,” in Proc. IEEE/CVF CVPR, 2025, pp.
                                                                               6415–6424.

SUPPLEMENTARY MATERIAL                                                         Wang et al.                                            1/8

Selective Transfer of Motion Priors
for Monocular and Multi-View Human Motion Capture
Implementation (2)         Foot motion (3)    Depth (4)   Prior sources (5)         Views (6)      Comparisons (7–8)

Evaluation protocol
Table 1 compares methods on the same person-frames within each camera setting. Four-camera scoring requires at least two
usable views. Table 3 retains the primary tracks even when only the primary camera observes a person.
We reserve three Harmony4D sequences for pilot runs. Each evaluation sequence has two nested camera layouts, starting with
                                         ∑︁Let dc point from the rig center to camera c with unit length. At each step we select
the first or middle camera in sorted order.
the additional view that maximizes det c (I − dc d⊤  c ) over the enlarged set. Only the primary video supplies motion priors.
We resolve duplicate assignments and reciprocal identity swaps before fitting.

Table S1. Table 1 coverage by layout. E, B and H denote EgoHumans test, EgoHumans badminton and Harmony4D. Frames
count person-frames. Pairs count consecutive observations of one person. Layouts can overlap.
                                                                           Layout A                                       Layout B
Views                Set                 Sequences               Frames                   Pairs              Frames                   Pairs
1                    E                         13                 9,400                  9,096                    9,953               9,748
                     B                         24                31,333                 30,751                   33,555              33,019
                     H                         36                27,042                 26,774                   27,042              26,774
4                    E                         13                 8,425                  8,092                    9,532               9,236
                     B                         24                31,139                 30,525                   33,223              32,610
                     H                         36                27,004                 26,715                   26,972              26,674
We use the released SMPL fits from EgoHumans (Khirodkar et al., 2023) and Harmony4D (Khirodkar et al., 2024) as reference.
We exclude intervals crossing window or track boundaries. Velocities use consecutive pairs and accelerations use consecutive
triples. Table 1 uses 136,162 pairs and 133,999 triples with one camera and 133,852 pairs and 131,478 triples with four.

Foot sliding
Following WHAM and GVHMR, we measure 3D displacement at 20 Hz for each heel and big toe (SMPL vertices 3216,
3387, 6617 and 6787, or corresponding landmarks). If a reference point moves less than 10 mm in one frame, its predicted
displacement magnitude enters FS (mm/frame). A planted heel can therefore contribute to FS even as the toe lifts. On these
intervals the reference points themselves move 5.92 mm/frame on average in the monocular set. FS measures motion magnitude,
so even a stationary prediction scores zero. We average within each layout, then across layouts and sequences with equal weight.

Runtime from cached observations
Table S2. Seconds per window. Prep includes loading, validation and storage. Gen and Support cover generation and weight
extraction. Total includes fitting and excludes Direct, which times full FlowHMR at 30 Hz separately. Peak gives maximum
GPU memory allocated by PyTorch for our pipeline in MiB.
Frames        People            Views          Prep       Gen             Support            Fit         Total            Direct      Peak
     96              1               1         0.62       1.02               0.37          8.97          11.15             1.36       1946
     96              1               4         0.58       1.01               0.45         10.82          12.80             1.24       1946
    120              2               1         0.94       2.07               0.67         18.55          22.10             2.55       1955
    120              2               4         1.06       2.06               0.52         24.12          27.74             2.58       1955
We time generation on one RTX 4090 and fitting on three Xeon Gold 5118 CPU threads, starting from cached features, tracks,
surface targets and initial bodies. Timings end before depth refinement and track placement. We report medians over three
warm runs with GPU synchronization. Fitting accounts for most of the time.

SUPPLEMENTARY MATERIAL                                                    Wang et al.                                         2/8

From visual observations to a depth correction
Observations and initialization
We sample at 20 Hz. Dynamic programming balances agreement across calibrated views (50 px BODY25 tolerance) and pelvis
continuity. We fuse compatible pelvis rays and interpolate missing initial poses. Missing views supply no image targets.
Each view provides 512 projected SAM 3D Body (Yang et al., 2026) surface targets with barycentric matches on SMPL. We
normalize both terms in Eq. (5) by the total point weight for that view over the window, with a minimum denominator of one.
Missing points have zero weight. Midpoint penalties require valid triples.

Support estimation and transfer
We use the rear quarter and front half of each foot on the mesh predicted by FlowHMR. For interval [t − 1, t], we median-filter
the regional 75th percentile of vertex speeds over three intervals. With a valid floor, the first two frames and last frame receive
zero weight.
A frame qualifies if any region moves at 0.25 m/s or less. We require at least min(20, max(3, ⌊T /3⌋)) such frames in a window
of length T . The local floor is the median of the lowest mesh heights in those frames along the vertical axis of the motion
model (Y for FlowHMR). In Eq. (1), H = [−3, 5] cm and vmax =√1 m/s. In Eq. (2), bitk = ak qitr(k) , where ak = 1 for the
heel and 1/2 for each forefoot point. The speed scale is vs = 0.15 3 m/s. Floor estimation fails in 320 of 2,303 FlowHMR
person-windows. We then use uniform weights and set wt = 0. Pelvis displacements remain available.

Spatial tolerances and regularization
For each box we use a pixel tolerance S of 0.5% of its diagonal, with a minimum of one pixel. To obtain ℓt , we multiply S by
initial pelvis depth (at least 0.1 m), divide by horizontal focal length and average over valid views, falling back to the primary
view. We use a Huber transition of 2.5. In Eq. (6), R̈t = −2Dt R/∆t2 . Joint midpoint regularization requires four frames.
For a single camera, dtj denotes the change from initialization in the optical-axis component of the pelvis-relative offset Xtj .
With the three-frame binomial kernel g = [1, 2, 1]/4 and κ = 2.5, we use
                                                          ⟨︃ (︃               )︃⟩︃
                                                                |(g ∗ dj )t |
                                                Ldepth = ρ                         .
                                                                    κℓt
With multiple cameras this term is zero. For rotation Utj , let θtj denote the angle from initialization and ωtj =
     ⊤
log(Utj Ut+1,j )/∆t the angular velocity vector. With forward difference ∆, we use
                                                        2
                                                           ⟩ + ∥∆ωtj /∆t∥2 /σj2 .
                                                              ⟨︁               ⟩︁
                                            Lrot = λθ ⟨θtj
The root rotation is global and all other rotations are local. In meters, radians and seconds, λθ = 0.5/0.302 , λr = 1.25 × 10−4
and σj is 100 rad/s2 at the root and 200 elsewhere.

Window boundaries and depth refinement
For each frame in overlapping windows, we take the prediction farthest from a window boundary. Ties favor the earlier window.
Eq. (3) uses up to five frames on either side at 20 Hz, or the same 0.25 s radius at the original Human-M3 timestamps. In
Eq. (4), ϵ is float32 machine epsilon. We use only valid triples.

Sensitivity to a change in depth
Let Jtvi and etvi be the translation Jacobian and residual norm for point i, both divided by S. For T frames, A people, K
cameras, primary view v0 and Nv valid samples per view over the window, we use
                                     L2 T A ∑︂        1       ∑︂
                               ht =                               min(1, 2.5/etvi ) ∥Jtvi dt ∥2 .
                                       K         max(1, Nv )
                                             v̸=v0              i valid

Only the position term contributes to sensitivity. We use unit weight at zero residual. The factor T A converts the view average
to a per-person, per-frame sum.

SUPPLEMENTARY MATERIAL                                                  Wang et al.                                        3/8

Foot stability and fast movement
Distributing the foot penalty over time
During push-off, both the planted forefoot and the rising heel can be close to the floor. We compare binary and graded support
with uniform damping as a control (Eq. (2)). Let m indicate that the predicted region lies within [−3, 5] cm of the estimated
floor and let s be its predicted speed. For vmax = 1 m/s,
                     quniform = 1,     qbinary = m 1{s ≤ vmax },        qgraded = m max(1 − s/vmax , 0).
All variants use the same λs per camera setting and normalize over the window. Smoothed SMPL uses the graded rule on
smoothed initial meshes in place of FlowHMR.

Table S3. All rows use FlowHMR pelvis displacements. None omits the foot penalty. Off sets wt = 0 in Eq. (4).
Views         Fit weights             Coupling           W-MPJPE           MPJPE           W-Accel         Accel             FS
    1         None                    Off                      116.94       49.69                 5.39      3.62           11.18
              Uniform                 Off                      116.18       49.75                 4.99      3.61            8.54
              Binary                  Off                      115.37       49.69                 5.10      3.66            8.20
              Graded                  Off                      115.33       49.68                 5.08      3.64            7.94
              Smoothed SMPL           Off                      116.09       49.72                 5.15      3.64            8.48
              Binary                  Binary                   115.62       49.69                 5.48      3.66            7.25
              Graded                  Graded                   115.40       49.68                 5.19      3.64            6.99
    4         None                    Off                       40.49       39.82                 3.93      3.09            4.92
              Uniform                 Off                       40.43       39.82                 3.90      3.09            4.23
              Binary                  Off                       40.48       39.84                 3.93      3.11            4.08
              Graded                  Off                       40.47       39.83                 3.92      3.10            3.99
              Smoothed SMPL           Off                       40.48       39.83                 3.92      3.10            4.02
              Binary                  Binary                    40.49       39.84                 3.94      3.11            4.09
              Graded                  Graded                    40.48       39.83                 3.92      3.10            4.00
Coupling reduces FS by 0.95 mm/frame with one view and changes it by just 0.01 with four. Stronger support also has a cost.
Doubling λs from 0.06 to 0.12 in the four-camera fit lowers FS from 4.00 to 3.63 but increases pelvis-relative acceleration
error on 70 of 73 sequences.

Accuracy during fast foot motion
FS measures stability only when the reference foot point barely moves. We also evaluate each foot when its reference center
moves at least 1.5 m/s. The center is the mean of the heel and two forefoot points. For reference velocity v and prediction
v̂, we measure velocity error ∥v̂ − v∥ and signed error (v̂ − v)⊤ v/∥v∥. Negative values indicate underestimation along the
direction of travel.

Table S4. We score 45,689 fast foot intervals and 159,193 intervals for FS. Removing the displacement prior retains FlowHMR
support and depth refinement. Binary uses discrete support in both stages.
Method                                  Velocity error (m/s)                 Signed error (m/s)                    FS (mm/frame)
Temporal fit                                          0.841                             -0.092                             14.66
Ours (smoothed SMPL)                                  0.747                             -0.147                              7.82
w/o displacement prior                                0.743                             -0.128                              7.14
Binary                                                0.742                             -0.095                              7.25
Graded (ours)                                         0.722                             -0.113                              6.99
Replacing smoothed SMPL with FlowHMR reduces velocity error on 68 of 73 sequences and brings the signed error closer
to zero. The shortfall along the direction of travel is still greater than for the temporal fit.

SUPPLEMENTARY MATERIAL                                                     Wang et al.                                         4/8

Local displacement and direct trajectory fusion
A constant translation can place a predicted trajectory in the scene, but it cannot correct an error in how far the athlete travels.
We compare transferring the entire trajectory with transferring local displacements. All methods in Table S5 start from the
same monocular support fit and use the same oriented FlowHMR prediction. They change only the translation, so MPJPE and
pelvis-relative acceleration error remain fixed.

Aligning a generated trajectory
Let Rt be the fitted pelvis and Ft the predicted pelvis. Within each continuous segment of a person track in a fitting window,
we estimate the least-squares translation ē = meant (Rt − Ft ). Direct fusion places the body at
                                                      (1 − α)Rt + α(Ft + ē).
At α = 1 the generated trajectory determines all displacements. The fit still determines articulation. No reference positions
enter alignment. We retain the support fit where the primary observation is missing.

Aligning local motion
For a fixed camera, the target in Eq. (3) can be written as
                                                                  [︁              ]︁
                                               Z(Ft ) + medianj∈Nt Z(Rj ) − Z(Fj ) .
A local median lets the offset between the two trajectories change over time. To isolate this choice, we expand Nt to the entire
continuous segment, keeping the viewing ray, support coupling and solver fixed. Without the displacement prior, we keep the
local neighborhood and set Ft − Fj = 0.

Table S5. Monocular trajectory transfer. Fast and Other report mean absolute pelvis velocity error along the optical axis (m/s).
Fast covers the top decile of absolute reference speed along this axis in each layout (13,677 pairs). Other columns use the
units of Table 1.
Method                                 W-MPJPE                 W-Accel                      FS               Fast             Other
Direct fusion (25%)                       117.82                  5.568                   7.077             0.306             0.184
Direct fusion (50%)                       125.12                  5.154                   7.555             0.282             0.154
Direct fusion (75%)                       137.06                  4.890                   8.712             0.283             0.138
Direct replacement                        152.22                  4.844                  10.402             0.312             0.139
Whole segment                             134.51                  5.160                   7.821             0.323             0.149
w/o displacement prior                    116.50                  5.324                   7.136             0.347             0.173
Local displacement (ours)                 115.40                  5.194                   6.988             0.264             0.158
Local alignment lowers W-MPJPE on 70 of 73 sequences relative to whole-segment alignment. The latter gives slightly lower
W-Accel and fewer pelvis errors above 2 m (194 vs. 218 person-frames). With local alignment, predicted displacement reduces
the shortfall in fast motion along the optical axis from 0.201 to 0.136 m/s.

Consistency across sequences
Table S6. Mean error reduction relative to each control. We average the two layouts per sequence and resample the 73 paired
sequences with replacement 20,000 times. We report percentile intervals and the number of sequences with lower error.
Control                                Error                           Reduction                   95% interval                Wins
Ours (smoothed SMPL)                   W-MPJPE (mm)                        1.940                  [1.612, 2.290]                 72
                                       W-Accel (m/s2 )                     0.190                  [0.157, 0.223]                 66
                                       FS (mm/frame)                       0.833                  [0.698, 0.981]                 73
w/o displacement prior                 Fast (m/s)                          0.083                  [0.074, 0.093]                 73
                                       Other (m/s)                         0.015                  [0.013, 0.017]                 72

SUPPLEMENTARY MATERIAL                                                    Wang et al.                                        5/8

Motion source and kinematic regularization
Without a motion model (Table 4), we smooth the initial meshes with [1, 4, 6, 4, 1]/16 to estimate support and set predicted
displacement to zero. Switching only the support source to FlowHMR reduces monocular FS from 7.82 to 7.14 mm/frame.
Adding predicted displacement lowers W-MPJPE from 116.50 to 115.40 mm and FS to 6.99.
We also exchange the two predictions between models. We resample static-camera GVHMR from 30 to 20 Hz and align hips
and shoulders once per window. Floor estimation fails in 404 of 2,303 person-windows.

Table S7. Support supplies both the regional weights and the coupling in Eq. (4). Off skips depth refinement. Visual depth
uses the median of unshifted depths without a displacement prior. Units follow Table 1.
Views          Support              Displacement          W-MPJPE            MPJPE                 W-Accel           Accel     FS
    1          GVHMR                Off                       118.72          49.70                   6.32            3.65    8.88
                                    Visual depth              117.10          49.70                   5.45            3.65    7.93
                                    GVHMR                     116.34          49.70                   5.37            3.65    7.84
                                    FlowHMR                   115.89          49.70                   5.30            3.65    7.73
               FlowHMR              Off                       117.77          49.68                   6.12            3.64    7.66
                                    Visual depth              116.50          49.68                   5.32            3.64    7.14
                                    GVHMR                     115.77          49.68                   5.25            3.64    7.08
                                    FlowHMR                   115.40          49.68                   5.19            3.64    6.99
    4          GVHMR                Off                        40.50          39.84                   3.96            3.10    4.12
                                    Visual depth               40.51          39.84                   3.94            3.10    4.10
                                    GVHMR                      40.49          39.84                   3.93            3.10    4.11
                                    FlowHMR                    40.48          39.84                   3.93            3.10    4.10
               FlowHMR              Off                        40.49          39.83                   3.95            3.10    4.01
                                    Visual depth               40.51          39.83                   3.93            3.10    4.00
                                    GVHMR                      40.48          39.83                   3.93            3.10    4.01
                                    FlowHMR                    40.48          39.83                   3.92            3.10    4.00
With GVHMR displacement fixed, FlowHMR support lowers monocular FS from 7.84 to 7.08.

Temporal regularization of joint motion
Let u denote pelvis acceleration divided by s = 2ℓt /∆t2 , and vj the acceleration of joint j relative to the pelvis divided by
the same scale. Write H(x) = ρ(∥x∥) and average over 21 joints. The three joint penalties are
                                      ⟨H(u + vj )⟩j       H(u) + ⟨H(vj )⟩j       ⟨H(vj )⟩j .
                                      ⏞   ⏟⏟      ⏞       ⏞     ⏟⏟       ⏞       ⏞ ⏟⏟ ⏞
                                           World                 Split           Relative (ours)

All retain the separate pelvis penalty in the main paper. Within the quadratic region, World adds ∥u∥2 /2 + u⊤ ⟨vj ⟩j to Relative.
Split retains the first term and drops the cross term. Outside this region, the robust weights can also differ.

Table S8. The same 21 joints and robust loss with both cues enabled. The explicit pelvis coefficient is fixed. World and Split
also penalize translation through the joint term.
Views                    Penalty                   W-MPJPE                MPJPE                         W-Accel              Accel
    1                    World                       116.63                  50.03                           4.946           4.088
                         Split                       117.00                  49.75                           4.792           3.651
                         Relative                    115.40                  49.68                           5.194           3.640
    4                    World                       40.436                  39.88                           3.733           3.112
                         Split                       40.496                  39.94                           3.781           3.135
                         Relative                    40.477                  39.83                           3.924           3.100
In one view, separating joint motion from translation improves pelvis-relative acceleration at the expense of world acceleration.
With four views, the W-MPJPE difference is below 0.1 mm.

SUPPLEMENTARY MATERIAL                                                   Wang et al.                                     6/8

When additional cameras resolve depth
Additional cameras limit the depth update
Free ignores secondary views in the depth update (ht = 0). Angle also sets ht = 0 and scales the target by the minimum
squared cosine between the primary ray and each available ray, including itself. Our update uses the projection sensitivity on
p. 2.

Table S9. Four cameras on the fixed tracks of Table 3. We report W-MPJPE (mm) before and after depth refinement.
Method                              EgoHumans test                                Badminton                        Harmony4D
Support fit                                      55.44                                 40.72                             37.38
Free                                             56.39                                 41.14                             37.68
Angle                                            55.46                                 40.67                             37.37
Ours                                             55.42                                 40.66                             37.36

Table S10. Two-camera layouts. W-MPJPE is pooled over person-frames. Used counts accepted views. Shift measures only
the mean absolute ray correction (mm).
Cameras          Used                  Frames              Support fit       Free              Angle       Ours          Shift
         2       1                      18,098                 111.28      106.69              106.76    106.87          14.55
                 2                     118,299                  46.69       46.94               46.65     46.64           0.37
                 No primary              1,928                 190.10      191.58              190.60    190.21           0.00
Primary-only frames account for 13.1% of the sample and 93.7% of the summed reduction in W-MPJPE from the support fit
to the full method. Each variant estimates its own track translation. A frame without a primary observation receives no ray
update but can inherit the translation from other frames in its track.
With both views available, an unrestricted update increases mean W-MPJPE from 46.69 to 46.94 mm. The angle and sensitivity
rules both keep it below 46.66 mm. Across the layouts in Fig. 3, transferring both cues reduces W-MPJPE by 5.85, 1.14, 0.36
and 0.14 mm from one through four cameras. FS falls by 6.83, 2.39, 1.43 and 1.06 mm/frame.

Beyond four views
We extend the same layouts on the first sequence in each of eleven activity groups. We keep the primary video fixed, add
cameras as on p. 1 and recompute each fit and track translation. The full rigs have 8 to 22 external cameras. For tagging and
assembly, eight cameras already cover the full rig.

Table S11. Same 20,994 person-frames, 20,669 pairs, 20,344 triples and 24,751 eligible foot-point intervals per setting. Used
gives the mean number of views retained per person-frame, averaged over layouts and sequences. Other units follow Table 1.
Views          Used           Method                     W-MPJPE         MPJPE             W-Accel       Accel             FS
    4           3.66          Temporal fit                 45.662         47.42                 4.405    3.422           5.617
                              + Both                       45.595         47.43                 4.330    3.426           4.420
    8           7.17          Temporal fit                 42.147         46.23                 4.266    3.379           5.458
                              + Both                       42.138         46.23                 4.200    3.382           4.350
   All         15.70          Temporal fit                 40.500         45.33                 4.316    3.435           5.407
                              + Both                       40.488         45.33                 4.234    3.434           4.315
All eleven sequences improve in W-MPJPE from four to eight cameras. Support lowers FS on every sequence at all three
camera counts. More views alone do not ensure steadier feet. In the hugging sequence, W-MPJPE falls from 92.20 to 86.89
mm from four to all views, but FS rises from 6.95 to 11.29 mm/frame.

SUPPLEMENTARY MATERIAL                                                 Wang et al.                                      7/8

Matching inputs and track placement
Monocular inputs
We apply the same track corrections and gap interpolation to the outputs of SAM3DB, HMR 2.0 and WHAM. GVHMR
uses the same boxes, 17 projected SAM3DB keypoints and HMR 2.0 features. ExMR uses its own SAM3DB features in
static-camera mode without odometry or ground snapping. We map its SMPL-X outputs to SMPL. Calibrated extrinsics place
camera predictions in the scene.
SmoothNet uses 32-frame SPIN weights on pelvis-relative joints in meters. We average stride-one outputs and restore the
pelvis smoothed by the five-frame kernel on p. 5. Shorter tracks retain their initial offsets (7,747 person-frames).

Placing a continuous track in the scene
Given camera P and SAM3DB projection u of each shoulder, elbow, wrist, hip, knee and ankle X, we estimate translation
δ by least squares on (P1:2 − uP3 )[X + δ, 1]⊤ over valid points. Votes require full rank and at least two views. We take the
coordinatewise median over each continuous fitted track across windows, including unscored frames. Gaps split tracks. Tracks
without votes stay fixed. One offset moves all joints and shoe points.
On the four-camera tracks in Table 1, placement reduces W-MPJPE from 45.52 to 40.52 mm for the temporal fit and from
45.48 to 40.48 mm with both cues. A constant translation preserves all within-track displacements.
HeatFormer (Matsubara and Nishino, 2025) uses four iterations with centered crops of side max(w, h) at both resolutions.
After ScoreFuse we average world joints and foot points across views.

Matching the initial body for EasyMoCap
Table S12. On 136,156 person-frames we compare W-MPJPE before and after independent track placement for each fit.
EasyMoCap uses SAM3DB projections. Table 1 reports EasyMoCap before placement.
Setup                           Stage              Before            After           MPJPE           W-Accel           Accel
Original windows                3D                 49.754           45.853            46.34             3.984           3.096
                                + 2D               50.449           46.385            46.61             3.888           3.064
Matched windows                 3D                 49.822           45.954            46.58             3.990           3.100
                                + 2D               50.373           46.335            46.85             3.887           3.065
Shared body                     3D                 48.672           45.030            44.31             4.037           3.173
                                + 2D               49.373           45.557            44.69             3.939           3.135
Shared body, 512 points         3D                 51.259           47.949            47.99             4.259           3.411
                                + 2D               51.428           48.022            48.06             4.127           3.340
Our fit                         Temporal           45.429           40.428            39.74             3.975           3.091
                                Both cues          45.391           40.387            39.76             3.924           3.100
We first match the fitting windows, then give both methods the same initial poses, translations and shapes. For 512 surface
samples we scale the observation sums by 25/512. With identical placement, the 3D EasyMoCap fit with shared initialization
reaches 45.03 mm, compared with 40.39 mm for our full fit.
Independent detections. With OpenPose BODY25 at 576×368 and one-to-one box matching, EasyMoCap with 2D refinement
and our fit score 85.93 and 39.99 mm W-MPJPE on 135,503 common person-frames.

SUPPLEMENTARY MATERIAL                                                     Wang et al.                                  8/8

Short clips and automatic tracking
MAMMA on four synchronized views
To match the temporal context of MAMMA (Cuevas-Velasquez et al., 2026), we rerun our method on 13 clips of 12 frames
at 20 Hz. We keep the camera assignments and tracks fixed and estimate shape, motion priors, pose and translation within
each clip. MAMMA uses its released solver with temporal and interaction terms. Triangulation uses MammaNet landmarks
alone. We select the first eligible window per dataset and person-count group, then add six windows from other activities. We
require stable identities, fixed extrinsics and complete instance predictions across four views. We map MAMMA output from
SMPL-X to SMPL and score the same 22 joints and four foot points over 312 person-frames. Twelve clips contain eligible
FS samples.

Table S13. We average windows equally. Position errors are in mm, acceleration errors in m/s2 and FS in mm/frame. The
standard fit uses our original windows, scored on the same frames.
Windows            Method                                 W-MPJPE           MPJPE           W-Accel          Accel        FS
All thirteen       MammaNet + triangulation                  56.54              53.33             15.13      14.60          –
                   MAMMA (12 frames)                         44.85              44.31              5.81       3.22      10.17
                   Ours (12 frames)                          35.10              35.47              3.54       2.78       4.30
                   Ours (standard)                           34.93              34.96              3.48       2.77       4.36
With the same 12 frames, our fit has lower W-MPJPE and W-Accel than MAMMA in all 13 clips and lower FS in all 12
eligible clips. Longer context slightly lowers W-MPJPE but increases FS.

Human-M3 basketball across fitting stages (Table 2)
We replace supplied tracks with YOLOX (Ge et al., 2021) detections on all three Human-M3 basketball test clips (Fan et
al., 2023). We link boxes by overlap over time. For multiview fitting we associate players across cameras using pelvis rays
and estimated depth. Camera 0 supplies both cues. At each video timestamp (about 10 Hz), we interpolate the 20 Hz pelvis
trajectory and use the closest support estimate. Our multiview fits include track placement.

Table S14. Scores use 5,812 shared person-frames out of 8,255. Available gives each method’s matched frame count before
intersection. Position and acceleration errors follow Table 2.
Views           Method                        Available              W-MPJPE             MPJPE            W-Accel      Accel
1               FlowHMR (30 Hz)                  6,303                      –             73.38             5.653       5.193
                FlowHMR + 2D fit                 6,303                 523.57             73.38            12.385       5.193
                Temporal fit                     6,303                 555.00             66.69            11.062       5.369
                Support only                     6,303                 539.99             66.67             9.686       5.469
                Both cues                        6,303                 540.67             66.67             8.107       5.469
3–4             Triangulation                    5,817                 189.99             68.00            12.889       7.552
                EasyMoCap                        6,166                 228.63            104.17             7.887       6.208
                Temporal fit                     6,303                 179.71             57.61             8.561       5.399
                Support only                     6,303                 178.56             57.75             8.332       5.409
                Both cues                        6,303                 178.22             57.75             8.173       5.409
We use projected reference boxes only for scoring. We pool 5,139 pairs and 4,580 triples. We compute acceleration as the
difference of consecutive 3D velocities divided by the mean of the two elapsed times. Triples require an uninterrupted track,
identity and window.
Our multiview W-MPJPE is 178.22 mm on the common set and 216.14 mm on all 6,303 matched frames. In a separate check
using projected reference boxes, 186 of the 229 common frames with pelvis error above 1 m have conflicting player identities
across views. The remaining 43 have at least one unverified match.

