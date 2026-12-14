<!-- source: library/preprints/arXiv/2026/2026 - Motion-Dependent Uncertainty for Asynchronous Stereo Human Pose Reconstruction A Controlled Reliability Study - Hazarika et al.pdf -->
<!-- item: https://arxiv.org/abs/2612.17057 -->
<!-- authors: Jigyashman Hazarika, Prince Kumar, Karthik Vasu -->
<!-- machine conversion from the stored PDF via pdftotext, 2026-12-14; equations, tables and figures are NOT preserved - consult the PDF for those -->

# Motion-Dependent Uncertainty for Asynchronous Stereo Human Pose Reconstruction: A Controlled Reliability Study

                                                      Motion-Dependent Uncertainty for Asynchronous Stereo
                                                  Human Pose Reconstruction: A Controlled Reliability Study
                                            Jigyashman Hazarika                              Prince Kumar                                    Dr. Karthik Vasu*
                                          24ug1byai019@bmsit.in                         24ug1byai065@bmsit.in                              v.karthik@bmsit.in
                                         Dept. of AIML, BMSIT&M                        Dept. of AIML, BMSIT&M                            Dept. of AIML, BMSIT&M
                                              Bengaluru, India                              Bengaluru, India                                  Bengaluru, India


                                         Abstract                                                           chronous stereo vision, uncertainty propagation, selective
                                                                                                            prediction, risk-coverage evaluation, robust triangulation,
                                         Conventional multi-view triangulation assumes that cross-
                                                                                                            association gating.
                                         camera image detections correspond to the same physical
arXiv:2612.17057v1 [cs.CV] 10 Dec 2026




                                         instant. In consumer asynchronous stereo systems operat-
                                         ing under unequal frame rates, residual clock offsets, fast        1    Introduction
                                         athletic motion, and multi-person crossings, this assump-
                                         tion fails and leaves residual timing errors whose severity        This work started while we were building an ungenlocked
                                         depends strongly on joint motion. We present AST-Cov,              dual-camera markerless pipeline for monitoring sports
                                         an analytical, training-free reliability framework that            kinematics. Consumer cameras without hardware syn-
                                         propagates first-order image-plane velocity uncertainty            chronization run at unequal frame rates (e.g., 30 Hz versus
                                         (σ∆t,i
                                           2
                                                gi gi⊤ ), together with spatial detector and calibra-       60 Hz) and drift apart, and players occlude and cross one
                                         tion covariances, through Huber-whitened triangulation,            another. Downstream gait and stroke analyses then show
                                         and adds observability-aware abstention and association-           abrupt 3D spikes. Spatial detector failures cause some of
                                         gated temporal interpolation (≤ 85 ms gap). To separate            them, but most arise because triangulation treats velocity-
                                         uncertainty ranking from changes in reconstruction ac-             lagged or identity-switched observations as clean, simul-
                                         curacy, we introduce a matched-coordinate protocol (A0)            taneous measurements. Multi-camera studio domes are
                                         that shares bit-identical 3D coordinates (≤ 0.0 mm dif-            expensive and 3D ground-truth labels for neural lifters are
                                         ference) with spatial isotropic baselines (B7). Across 152         scarce, so we asked a narrower question: can analytical
                                         reserved synthetic trajectories spanning 19 regimes and            first-order propagation of timing uncertainty, combined
                                         N = 8 independent seed clusters, A0 reduces Area Un-               with geometric and track-continuity abstention, flag or
                                         der the Risk-Coverage Curve (AURC) relative to B7 by               isolate degraded 3D joint estimates before they corrupt
                                         16.84% (−6.394 mm, 95% CI [−10.050, −2.963] mm) on                 downstream kinematics?
                                         primary asynchronous regimes, 13.82% across all asyn-                 Reconstructing three-dimensional human kinematics
                                         chronous regimes, and 7.22% on unseen chirp motion.                from widely separated two-view cameras is a central
                                         All eight clusters favor A0 (unadjusted one-sided ex-              problem in markerless motion capture, human–computer
                                         act permutation p = 0.00391), but conservative 18-test             interaction, robotics, and applied sports biomechanics.
                                         Holm–Bonferroni correction gives pHolm = 0.07031, so               Standard geometric triangulation methods treat 2D joint
                                         multiplicity-corrected significance at α = 0.05 is not             detections across cameras as simultaneous projections of
                                         claimed. Rank-one directionality adds 3.90% on primary             a static 3D point [1, 2]. In low-cost deployments such
                                         curved/drifting regimes but falls to 0.73% (p = 0.17188)           as consumer dual-camera rigs without hardware genlock,
                                         on unseen chirp motion, and covariance-weighted op-                this assumption routinely breaks down because of unequal
                                         timization gives no meaningful full-coverage accuracy              nominal frame rates (e.g., 30 Hz versus 60 Hz), uncom-
                                         benefit (0.45%). Nominal 95% covariance ellipsoids are             pensated clock offsets, clock drift, variable-frame-rate
                                         empirically uncalibrated (53.06%–100.00% coverage). On             jitter, partial occlusions, narrow baseline geometry, and
                                         four reserved local collegiate tennis stereo intervals eval-       ambiguous multi-person identity switches.
                                         uated with anatomical consistency proxies (without real-              When a temporal mismatch δt persists after nearest-
                                         world 3D ground truth), association gating eliminates              frame pairing or approximate software synchronization,
                                         bridged identity switches and reduces multi-person bone-           an athlete moving at velocity Ẋ(t) induces a structured
                                         length coefficient of variation from 37.03% (and 107.64%           image-plane discrepancy gi δt tangent to the apparent
                                         without gating) to 7.81% at 46.85% coverage, with 1.27–            2D joint trajectory gi ∈ R2 . Temporal alignment alone,
                                         1.86 ms/frame CPU reconstruction overhead and ∼35 ms               whether by nearest-frame selection or linear keypoint
                                         centered lookahead.                                                interpolation, does not tell downstream consumers how
                                                                                                            reliable each resulting 3D joint estimate is. A stationary
                                         Keywords:       3D human pose reconstruction, asyn-
                                                                                                            torso joint observed near a frame midpoint tolerates
                                            * Corresponding author: Dr. Karthik Vasu                        mild asynchrony, whereas a rapidly accelerating distal
                                         (v.karthik@bmsit.in).                                              joint (e.g., a wrist during an overhead or groundstroke


                                                                                                        1
swing) can suffer large depth and lateral errors even when          2. A matched-coordinate protocol separates uncertainty
its cross-view epipolar residual looks small. Pipelines                ranking from changes in the triangulated coordinates.
that cannot tolerate catastrophic outliers therefore need              A0-ASTCov(Rank) evaluates AST-Cov uncertainty
to separate full-coverage reconstruction accuracy from                 on the exact baseline coordinates (≤ 0.0 mm co-
selective reconstruction reliability, the ability to rank              ordinate difference), and trace-matched isotropic,
prediction risk and abstain from degraded observations.                direction-shuffled, and 90◦ -rotated variants serve as
   We develop and evaluate AST-Cov (Motion-Aware                       negative controls.
Anisotropic Spatiotemporal Uncertainty), an analytical,
training-free reliability framework for asynchronous two-           3. On reserved synthetic benchmarks, modeling motion-
view 3D human pose reconstruction. It needs neither                    dependent temporal uncertainty reduces AURC by
a synchronized studio with 4–10+ views nor a 3D neu-                   16.84% on primary asynchronous regimes (13.82%
ral predictor trained on large labeled sets. AST-Cov                   overall; 7.22% on unseen chirp motion). Rank-one
augments per-view spatial detector and calibration co-                 anisotropy adds 3.90% on curved/drifting motion,
variances with a first-order velocity-coupled temporal                 while isotropic temporal magnitude is enough on un-
uncertainty outer product σ∆t,i2
                                  gi gi⊤ , propagates effec-           seen chirp motion (0.73%; p = 0.17188). Covariance-
tive observation covariances through Huber-whitened                    weighted optimization gives a null result for full-
Levenberg–Marquardt triangulation, and applies explicit                coverage accuracy (0.45%).
geometric abstention together with association-gated in-
                                                                    4. On four reserved collegiate tennis stereo intervals
terpolation (≤ 85 ms gap).
                                                                       without 3D motion-capture ground truth, we mea-
   We address four research questions, each answered on
                                                                       sure coverage–consistency trade-offs. Association
confirmatory data kept separate from development:
                                                                       gating eliminates bridged identity switches and re-
 • RQ1 (Motion-Dependent Selective Ranking):                           duces multi-person bone-length CV from 37.03% and
   Does propagating first-order temporal velocity co-                  107.64% without gating to 7.81% at 46.85% cover-
   variance improve risk-coverage ordering over station-               age. The 95% covariance ellipsoids are uncalibrated
   ary spatial uncertainty under identical reconstructed               (53.06%–100.00% coverage).
   coordinates?
 • RQ2 (Magnitude vs. Directionality): How                         2     Related Work
   much of any uncertainty-ranking benefit comes
   from scalar temporal variance scaling versus the
                                                                   2.1    Classical and Robust Two-View Tri-
   anisotropic rank-one orientation aligned with 2D
   joint velocity?                                                        angulation
 • RQ3 (Full-Coverage Accuracy & Calibration):                     Classical two-view and multi-view triangulation methods
   Does incorporating anisotropic covariance inside non-           recover 3D points via optimal polynomial reprojection
   linear triangulation improve full-coverage 3D ac-               minimization or Gauss–Newton iteration under isotropic
   curacy beyond temporal alignment alone, and are                 Gaussian
                                                                         ∑︁ pixel−1noise−1[1,2]. First-order covariance propaga-
   heuristic covariance ellipsoids empirically calibrated?         tion ( i J⊤i Σi Ji )     is standard in photogrammetry and
                                                                   geometric vision [2], but textbook formulations restrict
 • RQ4 (Association & Real-World Trade-Offs):                      Σi to spatial pixel noise and assume synchronized shut-
   How necessary are upstream track-continuity barri-              ters. Robust M-estimators such as Huber weighting [3]
   ers to prevent identity-crossing blowups under multi-           suppress gross keypoint outliers during optimization but
   person asynchronous capture?                                    do not model the velocity-aligned ambiguity caused by
                                                                   residual timestamp misalignment.
1.1    Contributions
We present AST-Cov as a training-free reliability frame-           2.2    Multi-View Uncertainty and Learned
work and a controlled comparison of temporal uncertainty                  3D Pose Lifting
mechanisms; we do not claim a better tracker or a more
                                                                   In 3D human pose estimation, supervised volumetric
accurate end-to-end reconstructor. The contributions
                                                                   and algebraic methods [6], multi-way pictorial match-
below are limited to results that held up in confirmatory
                                                                   ing frameworks such as MVPose [7], and weakly super-
evaluation on N = 8 reserved synthetic seed clusters and
                                                                   vised heatmap lifting approaches such as MetaPose [8]
four local CalTennis evaluation intervals:
                                                                   perform well in synchronized 4- to 8-camera capture
 1. We combine spatial confidence, calibration floors,             studios. Recent uncertainty-aware methods incorporate
    residual timing uncertainty, and finite-difference im-         Monte Carlo camera extrinsic sampling for uncalibrated
    age velocity into closed-form 3D risk scores, paired           views [9] or transformer-based aleatoric weighting across
    with observability and identity-continuity abstention          synchronized sequences in UPose3D [10]. Our analyti-
    gates. No 3D training labels are needed.                       cal comparator B9-IsoIRLS applies the isotropic spatial-


                                                               2
Table 1: Methodological positioning of AST-Cov relative to prior triangulation, pose reconstruction, and selective risk
literature.
         Method / Reference Sync Model                 Uncertainty Repr.       Abstention / As- Distinction vs. AST-
                                                                               soc.             Cov
         Hartley & Sturm [1]; Strict synchronous Spatial        Fisher None                        Omits timing residual co-
         H&Z [2]                                 J⊤ Σ−1
                                                     s J
                                                                                                              2 gg⊤
                                                                                                   variance σ∆t
         Huber IRLS [3]       Frame-agnostic     Scalar robust weights None                        Spatial residual influence
                                                                                                   without motion direction-
                                                                                                   ality
         Spatiotemporal BA [4]; Continuous offset Global nonlinear tra- Multi-view BA (4– Heavy multi-frame prior;
         Furgale et al. [5]        + motion prior     jectory opt.            10+ views)           AST-Cov gives lightweight
                                                                                                   per-joint selective risk
         Learnable Triang. [6]; Synchronous 4–8+ Learned scalar / affin- Heatmap / picto- Requires 3D studio super-
         MVPose [7]                views              ity weights             rial structure       vision or synchronous cap-
                                                                                                   ture
         MetaPose [8]; Prob. Tri- Synchronous         Heatmap + MC cam- Multi-view consen- Spatial/extrinsic                un-
         ang. [9]                  multi-view         era extrinsic posterior sus                  certainty rather than
                                                                                                   clock-offset kinematics
         UPose3D [10]              Synchronous 4+ Learned transformer Temporal              cross- Supervised neural fusion;
                                   views              aleatoric unc.          view fusion          B9-IsoIRLS is only an an-
                                                                                                   alytical comparator
         SyncDiffPose [11]         Weakly     synced Learned diffusion de- Temporal diffusion Requires 800k-frame 3D
                                   (800k frames)      noising                 prior                training set; AST-Cov is
                                                                                                   training-free
         Selective Prediction [12, General regression Confidence     ranking Coverage-risk re- Provides          risk-coverage
         13]                       / classif.         (AURC / E-AURC)         ject option          evaluation adapted here
                                                                                                   to 3D geometry
         AST-Cov (Ours)            Async + drift Σdet + Σcal + σ∆t    2 gg⊤ Ray/cond/unc           Training-free analytical
                                   (≤ 85 ms)                                  + track barrier selective risk + safety
                                                                                                   barrier



confidence IRLS weighting used in this literature; it is               3     Problem   Formulation                                and
not a reproduction of the trained UPose3D architecture.
                                                                             Methodology
                                                                       3.1    Problem Statement and Coordinate
2.3    Asynchronous   Calibration   and                                       Geometry
       Continuous-Time Reconstruction
                                                                       Consider a dynamic 3D skeleton with J anatomical
For asynchronous cameras, continuous-time multi-sensor                 joints (J = 8 proximal and upper-body keypoints in
calibration [5] and Spatiotemporal Bundle Adjustment                   our schema: left/right shoulders, hips, elbows, and
(STBA) [4] jointly optimize camera parameters, temporal                wrists) moving continuously along unknown trajecto-
offsets, and smooth motion trajectories, typically using 4–            ries Xj (t) ∈ R3 . Two calibrated cameras i ∈ {W, E}
10+ overlapping views and global motion priors. More re-               observe the scene asynchronously at discrete recording
cently, SyncDiffPose [11] trains diffusion denoisers across            timestamps tW = {tW,k }N      k=1 and tE = {tE,m }m=1 ex-
                                                                                                      W                      NE
800,000 weakly synchronized multi-view images with 3D                  pressed in seconds. For each calibrated camera i, a
ground truth. Two-view markerless capture in the field                 projective mapping πi (X; Ki , Ri , ti , di ) ∈ R2 projects
has neither dense camera overlap nor labeled 3D training               world coordinates X ∈ R3 (with positive camera-frame
data, so it needs lightweight, training-free uncertainty               depth Zi > 10−3 m) onto image pixels using intrinsics Ki ,
scores together with a rule for when to abstain.                       extrinsics (Ri , ti ), and active lens distortion di (Brown–
                                                                       Conrady radial-tangential or equidistant fisheye), with
                                                                       local image Jacobian Ji (X) = ∂πi (X)/∂X ∈ R2×3 .
2.4    Selective Prediction                    and       Risk-            At camera frame k of reference camera W , an up-
       Coverage Evaluation                                             stream 2D detector and pose estimator output a can-
                                                                       didate set of MW,k bounding boxes, keypoint coordi-
                                                                                (a)                                   (a)
We adopt the risk-coverage curve and the Area Under                    nates {uW,k,j }, and scalar confidences {cW,k,j } ⊂ [0, 1],
the Risk-Coverage Curve (AURC) from selective pre-                     and analogously ME,m candidates in camera E. When
diction [12, 13] and apply them to two-view 3D pose                    camera E operates at a different frame rate or ex-
regression. Table 1 compares AST-Cov with prior work                   hibits an unknown clock offset ∆t (ms) and linear clock
on triangulation, multi-view pose reconstruction, asyn-                drift βdrift (ppm), aligning stream E to query time
chronous bundle adjustment, and selective prediction.                  tq (k) = tW,k (1 + βdrift × 10−6 ) + ∆t/1000 leaves an ir-


                                                                   3
reducible temporal residual δti,k caused by finite inter-                where ∆tE is the median inter-frame period of camera E
frame spacing, interpolation discretization, and offset                  and δrE is the distance from query timestamp tq to its
estimation uncertainty σoff .                                            nearest observed bracket endpoint in stream E. Image
   For each attempted (k, j) pair, selective 3D reconstruc-              velocities gi are computed only from observed stream
tion produces an estimate X̂k,j ∈ R3 , a triage mask                     detections via central finite differences (falling back to one-
vk,j ∈ {0, 1}, and a continuous uncertainty ranking score                sided differences at segment edges) within a maximum
Uk,j ∈ R≥0 such that:                                                    temporal gap of 0.12 s.
  1. Invalid, geometrically degenerate, or association-                     To test whether the directional orientation of the rank-
     ambiguous observations receive an explicit failure sta-             one term gi gi⊤ contributes beyond temporal uncertainty
     tus and are never triangulated across track switches                magnitude alone, we evaluate a trace-matched isotropic
     or long gaps.                                                       control:

  2. Among retained observations, Uk,j orders estimates                                                  1 2
                                                                                  Σtrace,i = Σdet + Σcal
                                                                                                     i + σ∆t,i ∥gi ∥2 I2 ,
                                                                                                                    2
                                                                                                                                    (6)
     monotonically with true Euclidean error ∥X̂k,j −
                                                                                              i
                                                                                                         2
     Xk,j ∥2 , minimizing selective risk over retained cov-
     erage fractions c ∈ (0, 1].                                         which keeps tr(Σtrace,i ) ≡ tr(Σeff,i ) for every joint-frame
                                                                         but removes directional alignment. We also evaluate
                                                                         direction-shuffled (g permuted across valid joints) and
3.2     First-Order Spatiotemporal Observa-                              90◦ -rotated controls, which keep the eigenvalues of Σeff,i .
        tion Covariance
Let camera i ∈ {W, E} observe or interpolate joint j at                  Approximation Boundaries. Equation (2) relies on
an effective physical instant t̃i,k = tW,k + δti,k around                three simplifications: (i) finite-difference velocity gi am-
query instant tW,k , where zero-mean timing error δti,k                  plifies 2D keypoint jitter at rapid stroke reversals; (ii)
has variance σ∆t,i
                2
                   . Expanding the projected 2D position                 omitting the second-order curvature term 12 üi δt2 lim-
via first-order Taylor series in δti,k yields:                           its directional accuracy when motion oscillates rapidly
                                                                         relative to ∆tE ; and (iii) independent per-view block
  πi (X(tW,k + δti,k )) ≈ πi (Xk )                                       structure neglects cross-camera correlated occlusion er-
                 + Ji (Xk )Ẋ(tW,k ) δti,k + O üi δt2i,k , (1)          rors and shared clock-offset perturbations.
                                              (︁         )︁
                   ⏞      ⏟⏟      ⏞
                         gi ∈R2

where gi is the apparent 2D image-plane joint velocity in                3.3     Complete       Frozen                    Pipeline
pixels/second (px/s). Modeling additive spatial detection
noise ϵdet  ∼ (0, Σdet
                                                                                 (A3_ASTCov_AssocGated)
                     i ) and calibration perturbation ϵi ∼
                                                       cal
         i
(0, Σi ) as mutually independent of timing perturbation
      cal
                                                                         Figure 1 and Algorithm 1 summarize the frozen pipeline,
δti,k , the effective 2 × 2 observation covariance matrix in             whose submodules are divided among ablation variants
squared pixels (px2 ) is:                                                A0–A3.
             Σeff,i = Σdet
                       i   + Σcal
                              i + σ∆t,i gi gi ,
                                   2        ⊤
                                                              (2)

which is dimensionally consistent: [σ∆t,i 2
                                              ] = s2 , [gi gi⊤ ] =       3.3.1    Within-View Tracking and Cross-View As-
px /s , so Σeff,i has units of px (Fig. 2).
    2 2                           2                                               sociation
    In the frozen configuration ast_cov_p1_v1.0, spatial
terms are parameterized as isotropic image covariances                   Single-view detections per frame are projected via in-
Σdet   = σdet (ci )2 I2 and Σcal                                         verse court-ground homography Hp2g from bounding-box
                             i = σcal I2 , with:
                                  2
  i
                                                                         bottom centers onto court coordinates. Deterministic
      σdet (ci ) = 1.4 + 2.6 (1 − clip(ci , 0.10, 1.0)) px,   (3)        Hungarian assignment [14,15] (linear_sum_assignment)
                                                                         matches detections across active tracklets (≤ 0.35 s re-
and σcal = 1.5 px. Temporal uncertainty stds (in seconds)                cency) using ground displacement penalized by −0.5×IoU.
combine a base jitter floor σfloor = 0.002 s, offset estima-             Frames are flagged as ambiguous whenever two detections
tion std σoff,s = σoff,ms /1000, and linear interpolation                fall within 0.90 m on the ground plane or when second-
bridge residual error δrE :                                              best assignment cost margin falls below 0.25. Cross-view
                                                                         association matches candidate poses between cameras W
           √︂
                                  2
  σ∆t,W = σfloor2  + (0.5 σoff,s ) ,                      (4)            and E via Hungarian assignment over median symmetric
                                                                         epipolar distance (using undistorted fundamental matrix
           √︄         (︃                  )︃2
                             √︂
   σ∆t,E = σfloor
                2  + 0.35 ∆t2E + δrE    2     + 0.5 σoff,s
                                                      2    ,             Few ) plus 4.0 · min(dground , 10.0 m), capped at 18.0 px
                                                                         and flagging ambiguity when the second-best cross-view
                                                              (5)        margin is < 4.0 px.


                                                                     4
             AST-Cov Training-Free Framework and Experimental Ablation Hierarchy (A0-A3)




       1. Async Streams               2. Assoc. & Alignment                 3. Velocity Covariance           4. Triang. & Abstention
   Cam W (t_W) & Cam E (t_E)       Cross-View + Track Barrier              Sigma_eff = Sigma_det         H = sum w_i J_i^T Sigma^-1 J_i
      + Calibration K, R, t       Offset Sweep + <=85ms Gate          + Sigma_cal + sigma_dt^2 (g g^T)      s_res H^-1 + Abstention




          A0-ASTCov(Rank)                  A1-ASTCov(Opt)                     A2-ASTCov(Abstain)                 A3-ASTCov(Full)
     Uses EXACT B7 X_3d coords        AST-Cov in Huber LM (H2)           Drops ray<4.5deg, cond>4e4,       Adds Hungarian ambiguity
     Isolates ranking (H1a/H1b)      Negligible accuracy change             reproj>12px, depth<=0           & track-boundary barrier




Figure 1: Architectural overview of the frozen AST-Cov pipeline (ast_cov_p1_v1.0) and the ablation hierarchy separating
isolated ranking (A0), optimization weighting (A1), geometric/residual abstention (A2), and association-gated interpolation (A3).


3.3.2    Temporal Alignment and Observability                          the covariance-whitened Huber objective (δH = 2.5):
         Fallbacks                                                                  ∑︂       (︂⃦
                                                                                               ⃦ −1/2
                                                                                                                    ⃦ )︂
                                                                              min3        ρδH ⃦Σeff,i (πi (X) − ui )⃦ ,    (7)
                                                                                                                    ⃦
An unsupervised offset sweep scans ∆t ∈ [−120, +120] ms                        X∈R
                                                                                      i∈{W,E}
                                                                                                                             2

(10 ms coarse, 2 ms fine) over up to 36 sampled non-
ambiguous frames, minimizing capped mean reprojec-                     with IRLS weights wi = min(1, δH / max(10−8 , ∥Li ri ∥2 ))
tion error (min(10.0, r̄) px) regularized by 0.015× in-                and positive-depth verification in both cameras.
trinsic rigid-limb temporal standard deviation. Fall-
back guards return ∆t = 0 ms with conservative                         3.3.5     Local     Fisher            Covariance                and
σoff = 12.0 ms upon INSUFFICIENT_FRAMES (N < 8),                                 COV_ResidualScaled
INSUFFICIENT_MOTION (median 2D speed < 12.0 px/s),                     At convergence, the local robust Fisher information ma-
AMBIGUOUS_ASSOCIATION (> 35% ambiguous frames), or                     trix H ∈ S3+ and regularized inverse are formed as:
FLAT_OBJECTIVE (improvement over zero lag < 0.08),
while MULTIMODAL profiles (distant local minima within
                                                                                         ∑︂
                                                                                  H=          wi Ji (X̂)⊤ Σ−1
                                                                                                           eff,i Ji (X̂).  (8)
0.03) fall back to conservative σoff = 12.0 ms.                                            i∈{W,E}

                                                                       Because two-view 2D triangulation has 4 scalar residual
3.3.3    Association-Gated Interpolation                               equations and 3 3D unknowns (dof = 4 − 3 = 1), un-
                                                                       clipped χ2 /1 variance estimates fluctuate strongly. The
For each query time tq (k) bracketed by
                                                                       implemented COV_ResidualScaled estimator defines:
[tE,l , tE,l+1 ], linear   interpolation      is   permit-                                                       (︃ 2
ted only when safe_interval_mask[l] holds:
                                                                                                                                  )︃
                                                                               ∑︂                                  χ
                                                                        χ2 =          wi ∥Li ri ∥22 , sres = clip      , 1.0, 25.0 ,
10−6 < tE,l+1 − tE,l ≤ 0.085 s, identical positive                                                                 2.0
                                                                               i∈{W,E}
track IDs (tidE,l = tidE,l+1 > 0), and zero association
                                                                                                                                (9)
ambiguity at both endpoints. Confidence propagates
                                                                       yielding Σ3D = gcal sres H−1 (with frozen gcal = 1.0 and
conservatively as min(cE,l,j , cE,l+1,j ). Because bracket
                                                                       eigenvalue floor λa ≥√︁10−10 m2 ). The selective risk rank-
interpolation looks ahead to tE,l+1 (mean half-period +
                                                                       ing score is Urms = tr(Σ3D ). Because sres is heuristi-
window offset sweep ≈ 35 ms), the pipeline runs offline
                                                                       cally clipped to [1, 25] and does not adapt to non-Gaussian
with bounded lookahead and is not strictly causal.
                                                                       heavy-tailed errors, Σ3D is an approximate ranking score.
                                                                       It is neither an exact Bayesian posterior nor a calibrated
3.3.4    Covariance-Whitened Huber Triangula-                          95% confidence region.
         tion
                                                                       3.3.6     Structured Triage and Variant Isolation
Eligible pairs (ci ≥ 0.25, non-ambiguous) are initialized
                                                                                 (A0–A3)
via 4-equation SVD Direct Linear Transform (DLT) on
undistorted keypoints and refined over ≤ 12 damped                     Each (k, j) is assigned a mutually exclusive JointStatus:
Levenberg–Marquardt (λ = 10−3 ) iterations minimizing                  INSUFFICIENT_VIEWS,            AMBIGUOUS_ASSOCIATION,


                                                                  5
                             (a) 1-sigma Observation Covariance Ellipse                                                        (b) Eigenvalues of Sigma_eff
                              8                                                                                          Minor std (orthogonal to g, px)
                                                                                                                         Major std (along motion g, px)




                                                                               1-sigma Image-Plane Std (px)
                              6                                                                               8                                                        7.79
Vertical Image Offset (px)




                              4                    g = [450, 220] px/s

                              2                                                                               6

                              0
                                                                                                              4
                             −2

                             −4
                                                                                                                        2.05        2.05                    2.05
                                             Spatial Only B7 (r=2.05 px)                                      2
                             −6
                                             Trace-Matched Iso (r=5.70 px)
                             −8              AST-Cov (7.79 x 2.05 px)
                                                                                                              0
                                        −5          0            5                                                         Stationary                         Fast Tangent
                                      Horizontal Image Offset (px)                                                          (||g||=0)                      (||g||=500.9 px/s)


Figure 2: Geometric comparison of 1-σ observation covariance ellipses: stationary spatial-only isotropic uncertainty (B7,
r = 2.05 px), trace-matched isotropic control (r = 5.70 px), and AST-Cov rank-one elongation (7.79 × 2.05 px) aligned with
image velocity g = [450, 220] px/s.


OPTIMIZATION_FAILED,        GEOMETRICALLY_DEGENERATE                                                              band); and (4) a single confirmatory run on held-out
(viewing ray angle θray < 4.5◦ , condition number                                                                 evaluation seeds 2100..2107 and four disjoint real-world
κH > 4 × 104 , or non-positive depth), LOW_CONFIDENCE                                                             windows, with no parameter changes or post-hoc thresh-
(mean pixel residual > 12.0 px), or VALID.                                                                        old adjustment.
   We evaluate four incremental configurations:
A0-ASTCov(Rank) computes AST-Cov uncertainty using
                                                                                                                  4.2    Synthetic Benchmark and Dataset
the exact coordinates produced by B7-GeomIso which
isolates selective ranking; A1-ASTCov(Opt) introduces                                                                    Distributions
Σeff,i inside optimization without degeneracy abstention;                                                         Confirmatory synthetic evaluation uses the held-out
A2-ASTCov(Abstain) adds geometric and residual                                                                    split of N = 8 independent seed clusters (2100..2107),
status gating (VALID only); and A3-ASTCov(Full) adds                                                              disjoint from exploratory (100..202), calibration
within-view and cross-view association barriers. Results                                                          (1100..1103), and development validation (1200..1207)
obtained with A0, including the 16.84% AURC reduction,                                                            seeds. Each cluster instantiates 19 stratified regimes (152
do not transfer automatically to the end-to-end accuracy                                                          trajectories total, 2.5 s each, J = 8 joints), summarized
of A3.                                                                                                            in Table 2 alongside all real-world evaluation intervals:

                                                                                                                    • Synchronized references: Clean noiseless 60/60 Hz
4                             Experimental               Protocol            and                                      (S01) and 1.5 px Gaussian 60/60 Hz (S02).
                              Datasets                                                                              • Primary asynchronous regimes (6 regimes): Con-
                                                                                                                      stant 25 ms offset at 60/60 Hz (S03), unequal
4.1                               Experimental    Chronology                 and                                      30/60 Hz +45 ms offset (S04), curved accelerated
                                  Parameter-Freezing Protocol                                                         6.0 m/s motion with +40 ms offset and 350 ppm clock
                                                                                                                      drift (S05), extreme +80 ms offset (S06), variable-
To prevent test-set leakage, evaluation followed four                                                                 frame-rate ±5 ms jitter (S07), and non-i.i.d. cross-
stages in chronological order: (1) exploratory pro-                                                                   view correlated pixel noise ρ = 0.75 (S12).
totyping on synthetic development seeds 100..202;
(2) parameter calibration and lock on split DEV_CAL                                                                 • Unseen chirp trajectories (4 regimes, S16–S19):
(seeds 1100..1103), producing frozen configuration                                                                    Held-out frequency-chirp motion family unseen dur-
ast_cov_p1_v1.0 (SHA-256 3088f4aa...); (3) devel-                                                                     ing development under 30/60 Hz +45 ms offset (S16),
opment validation on seeds 1200..1207 alongside pre-                                                                  350 ppm drift + VFR jitter (S17), heavy-tailed
registration of the 18-hypothesis Holm–Bonferroni fam-                                                                Student-t (df = 3) noise with miscalibrated con-
ily and engineering thresholds (10% AURC reduction,                                                                   fidence (S18), and 20% missing joints + 2.5 px cali-
0.5 mm anisotropy margin, [0.85, 0.98] empirical coverage                                                             bration error (S19).


                                                                                                              6
Algorithm                      1        AST-Cov            Pipeline            3. 02_26 (02_26_2026_16_30_court1, West frames
(A3_ASTCov_AssocGated)                                                            137,856–138,455, 2,300.01–2,310.01 s): Multi-person
Require: Calibrated                 (camW , camE ),      detections               doubles crossing stress; calibration reprojection
     (Bi , ui , ci , ti ), config C (ast_cov_p1_v1.0)                             (1.12, 2.73) px.
  1: Run within-view Hungarian tracking on W, E to as-
     sign tidi [k] and flag ambigi [k] (dground < 0.9 m or
     margin < 0.25).                                                           4. 09_18 (09_18_2025_16_15_court5, West frames
  2: Match cross-view detections (W ↔ E); flag ambigu-                            4,200–4,499, 70.07–75.06 s): Fisheye camera geome-
     ity if margin < 4.0 px or unmatched.                                         try (4.26, 1.52 px).
  3: Build safe_interval_mask on brackets [l, l + 1] re-
     quiring ∆tE ≤ 0.085 s, tidE,l = tidE,l+1 > 0, and
     zero ambiguity.                                                            The real dataset has three limitations: (i) no inde-
  4: Estimate ∆t over [−120, +120] ms with motion, flat,                     pendent real-world 3D MoCap ground truth exists; (ii)
     and multimodal guards; compute σ∆t,W , σ∆t,E .                          no simultaneous third held-out camera view is available
  5: Interpolate stream E strictly across safe brackets;                     for triangulation cross-validation; and (iii) while none
     compute 2D velocities gW , gE (≤ 0.12 s gap).                           of these four temporal windows were touched during
  6: Construct Σeff,i = (σdet (ci )2 + σcal     2
                                                  )I2 + σ∆t,i
                                                         2
                                                              gi gi⊤ .       AST-Cov development (zero development overlap), ear-
  7: Initialize X̂0 via undistorted DLT; optimize Eq. (7)                    lier downstream kinematic studies explored separate por-
     (≤ 12 Huber-LM steps, δH = 2.5).                                        tions of 01_23, 02_18, and 09_18. CalTennis results are
  8: Compute H,√︁         sres = clip(χ2 /2, 1, 25), Σ3D = sres H−1 ,        therefore consistency proxies on collegiate tennis. They
     and Urms = tr(Σ3D ).                                                    do not measure absolute 3D biomechanical accuracy and
  9: Classify JointStatus; abstain if θray < 4.5◦ , κH >                     do not cover professional ATP/WTA play.
     4 × 104 , reprojection > 12 px, or ambiguous.
 10: return           X̂, Urms , Σ3D ,    JointStatus,        valid,
     valid_abstained.
                                                                             4.4    Baselines and Evaluation Metrics
  • Stress and degeneracy regimes: Slow walking (S08),
                                                                             Baselines        include       nearest-frame        DLT
    25% missing joints (S09), view dropout bursts (S10),
                                                                             (B0-DLT(Nearest)), nearest Huber (B3), aligned
    10% overconfident gross outliers (S11), 3 px calibra-
                                                                             Huber nonlinear (B5-AlignHuber), existing strict 8.5 ms
    tion bias (S13), two-person crossing with track swaps
                                                                             greedy 1-to-1 temporal matching with 6 px reprojection
    (S14), and compound narrow 1.5 m stereo baseline
                                                                             filtering (B6a-StrictDP), spatial geometric isotropic
    degeneracy (S15).
                                                                             uncertainty (B7-GeomIso), Savitzky–Golay smoothed
Statistical inference treats the 8 random seed clusters as                   triangulation (B8-SavGol), and a training-free analytical
the independent experimental units; the 152 trajectories                     isotropic confidence-weighted comparator (B9-IsoIRLS),
and the thousands of correlated frame-joints are not                         alongside oracle-offset comparators (Oracle-ASTCov).
treated as independent.                                                      Negative uncertainty controls (CTRL-TraceMatchedIso,
                                                                             CTRL-DirShuffled, CTRL-DirRotated90) share identi-
4.3      Reserved Real-World CalTennis Eval-                                 cal B7 coordinates.
         uation                                                                 Synthetic evaluation measures full-coverage MPJPE
                                                                             (mm), matched-coordinate AURC (mm, integrating se-
Real-world validation uses four reserved dual-camera                         lective Euclidean error over retained coverage (0, 1]),
intervals extracted from the calibrated collegiate ten-                      catastrophic error rate (> 200 mm), empirical 95%
nis dataset CalTennis (demalenk/caltennis, commit                            Mahalanobis ellipsoid coverage (cov95, target band
4af17dd, license CC-BY-NC-4.0) using cached DirectML                         [0.85, 0.98]), cross-view match accuracy, and bridged iden-
YOLOX-M [16] and RTMPose-M [17] weights without                              tity switches. On real CalTennis footage, where true 3D
additional downloads:                                                        coordinates are unknown, we report end-to-end cover-
  1. 01_23 (01_23_2026_17_00_court2, West frames                             age, per-session bone-length Coefficient of Variation (CV,
     3,800–4,099, 63.38–68.36 s):   60 Hz controlled                         %) referenced to frozen development-split median limb
     far-court singles play; calibration reprojection                        lengths disjoint from held-out evaluation intervals (includ-
     (2.05, 2.26) px.                                                        ing disjoint held-out limbs: pelvis, right upper arm, right
                                                                             forearm), and PROXY_AURC (mm) ordering          limb-length
  2. 02_18 (02_18_2026_16_30_court1, dynamic rally                           deviations by joint-pair uncertainty Ua2 + Ub2 . Anatom-
                                                                                                                    √︁

     segment, West frames 58,492–59,092, 1,950.10–                           ical consistency measures the precision and temporal
     1,970.10 s): Fast dynamic rally play; calibration re-                   stability of rigid segments; it is not a measure of absolute
     projection (1.55, 1.87) px.                                             3D joint localization accuracy.


                                                                         7
 Table 2: Dataset distribution across held-out synthetic strata (seeds 2100..2107) and CalTennis intervals (J = 8 joints).
    Dataset / Stratum                   Regimes / Sess.       Traj.   W Frames          Attempted (k, j)    Base Cov. (%)     Gated Cov. (%)
    Sync (S01–S02)                              2 regimes       16             2,400               19,200        99.58 (A0)          99.58 (A2)
    Primary Async (S03–S07,S12)                 6 regimes       48             4,200               33,600        99.69 (A0)          99.69 (A2)
    Unseen Chirp (S16–S19)                      4 regimes       32             2,400               19,200        87.87 (A0)          87.87 (A2)
    Stress / Degen. (S08–S11,S13–S15)           7 regimes       56             6,600               52,800        83.22 (A0)          75.78 (A2)
    Synthetic Total                           19 regimes       152           15,600              124,800        90.89 (A0)          87.74 (A2)
    01_23 Singles (60 Hz)                        1 session       –              300                 2,400        97.67 (B7)          97.08 (A3)
    02_18 Dynamic Rally                          1 session       –              601                 4,808       100.00 (B7)          79.20 (A3)
    02_26 Doubles Crossing                       1 session       –              600                 4,800        98.81 (B7)          46.85 (A3)
    09_18 Fisheye Camera                         1 session       –              300                 2,400        98.33 (B7)          70.25 (A3)
    Real CalTennis Total                       4 sessions        –            1,801               14,408        98.94 (B7)          69.91 (A3)



Table 3: Confirmatory paired seed-cluster results (N = 8 clusters, seeds 2100..2107): uncertainty ranking (H1a), directionality
(H1b), and full-coverage optimization (H2, in mm).
      Regime Agg.         Comparison (A vs. B)                Mean A Mean B                ∆ Rel.% 95% CI                pperm (1-s.)    pHolm
      Primary Async (6)   A0 vs. B7-GeomIso (H1a, AURC)         31.578       37.972    −6.394 −16.84 [−10.050, −2.963]        0.00391   0.07031
      Primary Async (6)   A0 vs. B9-IsoIRLS (H1a, AURC)         31.578       37.930    −6.353 −16.75 [−10.012, −2.917]        0.00391   0.07031
      All Async (10)      A0 vs. B7-GeomIso (H1a, AURC)         28.610       33.199    −4.589 −13.82 [−6.574, −2.670]         0.00391   0.07031
      Unseen Chirp (4)    A0 vs. B7-GeomIso (H1a, AURC)         24.159       26.040    −1.881 −7.22 [−2.793, −1.077]          0.00391   0.07031
      Primary Async (6)   A0 vs. CTRL-TraceMatchedIso (H1b)     31.578       32.859    −1.281 −3.90 [−2.232, −0.424]          0.00391   0.07031
      Primary Async (6)   A0 vs. CTRL-DirShuffled (H1b)         31.578       34.998    −3.421 −9.77 [−5.432, −1.506]          0.00391   0.07031
      Primary Async (6)   A0 vs. CTRL-DirRotated90 (H1b)        31.578       36.546    −4.968 −13.59 [−7.864, −2.176]         0.00391   0.07031
      All Async (10)      A0 vs. CTRL-TraceMatchedIso (H1b)     28.610       29.450    −0.840 −2.85 [−1.357, −0.361]          0.00391   0.07031
      Unseen Chirp (4)    A0 vs. CTRL-TraceMatchedIso (H1b)     24.159       24.336    −0.177 −0.73 [−0.466, +0.055]          0.17188   0.17188
      Primary Async (6) A1 vs. B5-AlignHuber (H2, MPJPE)        40.513       40.695 −0.182     −0.45 [−0.262, −0.096]         0.00781 0.07031



5     Results                                                                 edge narrows to −0.840 mm (2.85%).              On the
                                                                              UnseenChirp regimes, directional anisotropy yields only
5.1     Motion-Dependent Selective Uncer-                                     −0.177 mm (0.73%, 95% CI [−0.466, +0.055] mm, unad-
        tainty Ranking (H1a)                                                  justed p = 0.17188), with individual regimes such as S16
                                                                              (+0.066 mm) and S19 (+0.005 mm) showing essentially
As reported in Table 3 and Fig. 3, evaluating AST-                            no directional advantage over trace-matched isotropic
Cov covariance on coordinates identical to B7-GeomIso                         variance. Whether directional uncertainty beats isotropic
(max|X̂A0 − X̂B7 | = 0.0 mm) improves selective ranking in                    temporal uncertainty therefore depends on the regime.
all 8/8 reserved seed clusters. On the six primary asyn-
chronous regimes, A0 reduces AURC from 37.972 mm
(B7) to 31.578 mm (∆ = −6.394 mm, 16.84% relative re-                         5.3        Full-Coverage Accuracy (H2) and El-
duction; 95% bootstrap CI [−10.050, −2.963] mm) and                                      lipsoid Calibration
outperforms B9-IsoIRLS (37.930 mm) by 16.75%. Across
all 10 asynchronous regimes combined, AURC drops by                           Integrating AST-Cov covariance weights directly in-
13.82% (33.199 → 28.610 mm). On the four unseen                               side Huber triangulation optimization (A1) changes full-
chirp regimes (S16–S19), A0 reduces AURC by 7.22%                             coverage MPJPE on primary asynchronous regimes from
(26.040 → 24.159 mm), a reduction that is positive in all                     40.695 mm (B5-AlignHuber) to 40.513 mm, a negligible
8 seed clusters but below the pre-registered 10% engi-                        difference of −0.182 mm (0.45%). Temporal alignment
neering threshold. On the synchronized regimes, A0 is                         (B5 vs. B0, e.g., 43.43 vs. 238.64 mm on S05) accounts for
non-inferior within 0.5 mm (0.00 mm on S01; 21.49 vs.                         practically all full-coverage accuracy gains, and H2 is not
22.08 mm on S02).                                                             supported. Across seven calibration evaluation regimes
                                                                              (Table 4, Fig. 5a), COV_ResidualScaled exhibits empiri-
                                                                              cal 95% ellipsoid coverage ranging from 53.06% on S15
5.2     Directionality Ablation and Unseen-                                   (narrow degenerate compound) and 74.89% on S11 (10%
        Motion Boundary (H1b)                                                 overconfident outliers) to 99.84%–100.00% on S02, S04,
Table 3 and Fig. 4 isolate the contribution of the direc-                     and S16, outside the predefined [0.85, 0.98] band.
tional outer product gi gi⊤ beyond scalar temporal un-
certainty magnitude. On primary asynchronous regimes,                         5.4        Statistical Interpretation                       Under
A0 outperforms CTRL-TraceMatchedIso by −1.281 mm                                         Small-Cluster Inference
(3.90%, 95% CI [−2.232, −0.424] mm, unadjusted p =
0.00391), CTRL-DirShuffled by −3.421 mm (9.77%),                              With N = 8 independent seed clusters in the frozen con-
and CTRL-DirRotated90 by −4.968 mm (13.59%).                                  firmatory design, the exact paired sign-flip distribution
Across all 10 asynchronous regimes, the directional                           has 28 = 256 permutations, so the minimum attainable


                                                                         8
Selective Risk (Mean 3D Err, mm)                                     S03 Async 60/60 +25ms                                                                              S05 Curved Drift 30/60 +40ms




                                                                                                                         Selective Risk (Mean 3D Err, mm)
                                             47.5

                                             45.0                                                                                                           40

                                             42.5
                                                                                                                                                            35
                                             40.0

                                             37.5                                                                                                           30
                                                                                    B7-GeomIso (AURC=44.6)                                                                           B7-GeomIso (AURC=38.0)
                                             35.0
                                                                                    B9-IsoIRLS (AURC=44.6)                                                                           B9-IsoIRLS (AURC=37.9)
                                                                                                                                                            25
                                             32.5                                   A0-ASTCov(Rank) (AURC=36.2)                                                                      A0-ASTCov(Rank) (AURC=27.8)
                                                                                    A2-ASTCov(Abstain) (AURC=35.9)                                                                   A2-ASTCov(Abstain) (AURC=27.7)


                                                                     S07 VFR Jitter 5ms Async                                                                            S17 Unseen Chirp +350ppm
                        Selective Risk (Mean 3D Err, mm)




                                                                                                                         Selective Risk (Mean 3D Err, mm)
                                                           46                                                                                               28


                                                           44
                                                                                                                                                            26

                                                           42
                                                                                                                                                            24
                                                           40

                                                           38                       B7-GeomIso (AURC=43.5)                                                  22                       B7-GeomIso (AURC=24.5)
                                                                                    B9-IsoIRLS (AURC=43.4)                                                                           B9-IsoIRLS (AURC=24.5)
                                                           36                       A0-ASTCov(Rank) (AURC=37.8)                                                                      A0-ASTCov(Rank) (AURC=21.4)
                                                                                                                                                            20
                                                                                    A2-ASTCov(Abstain) (AURC=37.6)                                                                   A2-ASTCov(Abstain) (AURC=21.4)


                                                                30   40      50    60     70     80     90    100                                                  30     40   50   60     70     80     90    100
                                                                     Retained Joint Coverage (%)                                                                          Retained Joint Coverage (%)


Figure 3: Matched-coordinate selective Risk-Coverage profiles across four asynchronous synthetic regimes (S03, S05, S07,
S17). A0 and B7 evaluate identical 3D coordinates (max |∆X| = 0.0 mm).


                                                                                                                                      5.5                        Real-World CalTennis Results and
Table 4: Empirical calibration of COV_ResidualScaled vs.
Fixed Fisher (target cov95 ∈ [0.85, 0.98]).                                                                                                                      Secondary Matched-Mask Analysis
                                       Regime                         Est.        χ̄2mah cov95 AURC (mm)                          Table 5 and Fig. 6 summarize all four reserved CalTennis
                                       S02 Sync 1.5px   ResScaled  1.37 0.9984                      21.49                         intervals. On controlled 60 Hz singles (01_23), all aligned
                                       S04 Async 30/60  ResScaled   1.04 1.0000                     18.31
                                       S11 Outlier 10% FixedFisher 33.19 0.6968                     56.17                         methods keep > 97% coverage (A3 97.08%, B6a 97.71%)
                                       S11 Outlier 10%  ResScaled 12.25 0.7489                      47.99                         with near-identical PROXY_AURC (A0 10.77 mm vs. trace-
                                       S12 CorrNoise    ResScaled  3.35 0.8913                      38.69
                                       S15 NarrowComp ResScaled 17.35 0.5306                       1787.16                        matched isotropic 10.75 mm). On dynamic rally footage
                                       S16 UnseenChirp  ResScaled  1.01 1.0000                      18.22                         (02_18), A3 retains more joints than strict matching B6a
                                       S18 Student-t    ResScaled  1.47 0.9863                      25.69
                                                                                                                                  (79.20% vs. 70.32% coverage) with lower PROXY_AURC
                                                                                                                                  (29.65 vs. 30.17 mm) but higher e2e bone CV (14.29% vs.
                                                                                                                                  11.71%). On fisheye 09_18, A3 retains 70.25% vs. 64.08%
                                                                                                                                  coverage (B6a) at 20.10% vs. 19.08% CV.
                                                                                                                                     On multi-person doubles stress (02_26), interpolation
                                                                                                                                  without association gating mixes observations from differ-
one-sided p-value is 1/256 = 0.00391 (two-sided 0.00781).                                                                         ent athletes. B7 reaches 37.03% bone CV and covariance-
Under the pre-registered 18-hypothesis Holm–Bonferroni                                                                            weighted A1 reaches 107.64% CV, whereas A3 reduces
correction family [18], multiplying by 18 gives a family                                                                          bone CV to 7.81% at 46.85% coverage (comparable to
minimum adjusted pHolm = 0.07031 (exact 18/256). The                                                                              B6a’s 7.29% at 42.02% coverage). A secondary, post-
unadjusted permutation result (p = 0.00391) and the                                                                               confirmatory analysis restricts the frozen outputs to A3’s
effect sizes (−16.84% Primary, −13.82% All Async) meet                                                                            exact retained mask (Mat.-A3 columns in Table 5; B6a
the pre-registered 10% engineering criterion in all 8 clus-                                                                       arrays were not cached in raw snapshots) On these iden-
ters, but multiplicity-corrected significance at α = 0.05                                                                         tical joints of 02_26, un-gated B7 (22.78% CV) and A1
is not established. The confidence intervals in Table 3                                                                           (40.83% CV) still contain corrupted interpolated frames
are unadjusted cluster intervals.                                                                                                 that A3’s barrier removes (7.81% CV). Conversely, on


                                                                                                                     9
                              0.5 mm margin        Primary Async (6)          UnseenChirp (4)                                       All Async (10)



                            (a) Paired Cluster Effect Sizes (N=8, 95% CI)                                                  (b) Directional Gain (* = UnseenChirp)

                                                                                                                    0.0




                                                                              Delta AURC vs TraceMatchedIso (mm)
    H1b: vs DirRotated90

                                                                                                                   −0.5
      H1b: vs DirShuffled
                                                                                                                   −1.0

H1b: vs TraceMatchedIso                                                                                            −1.5


                                                                                                                   −2.0
       H1a: vs B9-IsoIRLS

                                                                                                                   −2.5

      H1a: vs B7-GeomIso
                                                                                                                   −3.0

                             −10     −8       −6     −4       −2         0                                                  3  4  5  6  7  2   *   *   *    *
                                                                                                                          S0 S0 S0 S0 S0 S1 S16 S17 S18 S19
                      Paired Delta AURC: A0 minus Comp. (mm, <0 favors A0)


Figure 4: Paired cluster AURC differences (N = 8 seeds) isolating temporal magnitude (H1a) vs. anisotropic orientation (H1b),
with per-regime deltas vs. CTRL-TraceMatchedIso; the UnseenChirp boundary is marked (*).


09_18 (Mat.-A3), B7 has 17.52% CV against 20.10% for                    peak traced Python memory. (The gap between A3 at
A3, so the effect of temporal gating under fisheye distor-              1.266 ms/frame and A0 at 1.860 ms/frame comes from dif-
tion is mixed. Neither anatomical consistency nor higher                ferent eligible joint counts and LM convergence counts; A3
coverage proves real-world 3D accuracy.                                 is not algorithmically cheaper.) Upstream DirectML 2D
                                                                        YOLOX+RTMPose inference on the four CalTennis in-
                                                                        tervals takes 44.9–72.0 ms/frame, so the combined end-to-
5.6     Association Behavior and Failure                                end time with CPU reconstruction is 46.2–73.9 ms/frame.
        Analysis                                                        Centered bracket interpolation adds about 35 ms of al-
Across the 8 reserved S14 crossing seeds (Fig. 5b), track-              gorithmic lookahead, and the offset sweep runs once
continuity gating yields zero bridged identity switches                 per window. AST-Cov therefore suits offline or buffered
(0/8 seeds) across detected ambiguities. Frame-level cross-             near-real-time use and cannot run as zero-latency causal
view association accuracy, however, averages only 53.0%                 inference.
(dropping to 26.7%–29.3% on adversarial crossing seeds
with up to 21 incorrect but temporally stable associa-
tions). Having no bridged switches prevents non-physical                6         Discussion
interpolation spikes across detected swaps, but it does not
make multi-person identity tracking reliable. The Supple-               6.1                            Why Selective Ranking Succeeds
mentary Material documents representative failure modes                                                While Full-Coverage Optimization
across the benchmark suite: large timing gaps (S06, plus
                                                                                                       Does Not
unconstrained 01_23 epipolar sweep settling at −120 ms),
high acceleration (S05), unseen chirp modulation (S16–                  AST-Cov improves selective risk ranking (H1a) without
S19), cross-view correlated noise (S12), overconfident                  improving full-coverage 3D accuracy (H2). When tempo-
outliers (S11), narrow geometry (S15), 3 px calibration                 ral misalignment shifts a projected observation along its
bias (S13), and coverage reductions (S09, 02_26).                       velocity vector by gi δti,k , the bias is systematic at that
                                                                        instant. With only two cameras (4 pixel constraints for
5.7     Computational Overhead and La-                                  3 unknowns), down-weighting the velocity-aligned axis
                                                                        in a single frame cannot recover the missing timing dis-
        tency                                                           placement from static geometry unless multi-frame spline
As summarized in Table 6, pure-NumPy CPU triangula-                     priors are added [4]. Propagating σ∆t,i    2
                                                                                                                      gi gi⊤ through
tion and AST-Cov propagation (Python 3.12.10, NumPy                     H does, however, identify which joints and timestamps
                                                                          −1

2.5.4, Windows AMD64, 5 repeats over 120 frames / 960                   carry inflated velocity-coupled uncertainty, so selective
joints) run in 1.27–1.86 ms/frame with ∼2.03–2.09 MB                    abstention can remove the worst errors first.


                                                                   10
                                        (a) Residual-Scaled Calibration Failure                                             (b) S14 Bottleneck & Zero-Bridge Safety
                                                                                                                                                                               25
                                                                                                                                     Match Acc (%)      Incorrect Stable Sw.
                                       1.00   1.00                        1.00   0.99                                                Assoc Cov (%)      Bridged Sw. (=0)
                               1.0
                                                                                                                     100
                                                            0.89
Empirical 95% Ellipsoid Cov.




                                                                                                                                                                               20




                                                                                           Accuracy / Coverage (%)
                               0.8                   0.75                                                            80




                                                                                                                                                                                    Switch Count
                                                                                                                                                                               15
                               0.6                                                                                   60
                                                                   0.53
                                                                                                                                                                               10
                               0.4                                                                                   40

                                                                                                                                                                               5
                               0.2                                                                                   20
                                                                     Target [0.85, 0.98]
                                                                     Nominal 0.95
                                                                                                                                                                               0
                               0.0                                                                                    0
                                                                                                                            2100 2101 2102 2103 2104 2105 2106 2107
                                       S02    S04    S11    S12    S15    S16     S18
                                                                                                                                   Held-Out S14 Crossing Seed


Figure 5: Confirmatory failure diagnostics: (a) empirical 95% ellipsoid coverage violates [0.85, 0.98] across outliers/narrow
geometry and over-covers clean streams; (b) S14 crossing match accuracy drops to 26.7%–29.3% on adversarial seeds despite
zero bridged identity switches.


6.2                                  Temporal Magnitude Versus Direc-                                                 simultaneous third held-out camera view was available for
                                     tional Anisotropy                                                                leave-one-out geometric validation on existing two-view
                                                                                                                      recordings, and earlier downstream kinematic studies ex-
Comparing A0 with CTRL-TraceMatchedIso shows that                                                                     plored disjoint segments of three source recordings (01_23,
the scalar temporal variance magnitude σ∆t,i     2
                                                     ∥gi ∥22                                                          02_18, 09_18), though AST-Cov parameters were never
accounts for most of the ranking gain (37.972 →                                                                       tuned on the four held-out evaluation windows. We ana-
32.859 mm). Rank-one directionality (gi gi⊤ ) adds a                                                                  lyzed only four short real intervals and did not extend
smaller refinement (32.859 → 31.578 mm) when epipo-                                                                   the evaluation across multiple matches.
lar geometry separates errors orthogonal to the viewing
rays from errors along them, as on persistent curved
trajectories (S05). When trajectories reverse rapidly
                                                                                                                      7.2     Statistical Power and Multiplicity
(UnseenChirp) or the streams are already nearly syn-
chronized at 60 Hz (01_23), finite-difference velocity win-                                                                   Boundaries
dows blur the direction, and the simpler trace-matched
                                                                                                                      Although we evaluated 152 synthetic episodes, inference
isotropic model or strict geometric matching does about
                                                                                                                      over N = 8 independent seed clusters limits permutation
as well.
                                                                                                                      granularity to 1/256 = 0.00391. Under the frozen 18-
                                                                                                                      hypothesis Holm–Bonferroni family, pHolm ≥ 0.07031
6.3                                  Necessity of Association-Ambiguity                                               throughout, so multiplicity-corrected significance at α =
                                     Barriers                                                                         0.05 is not claimed.
Covariance-weighted optimization (A1) fails badly under
identity crossings (02_26: 107.64% bone CV). Motion-
dependent covariance weighting should therefore not be
                                                                                                                      7.3     Regime-Dependent Directionality
deployed without upstream association-ambiguity barri-                                                                        and Approximation Limits
ers (A3).
                                                                                                                      Directional anisotropy gains (H1b) diminish to 0.73%
                                                                                                                      (p = 0.17188) on UnseenChirp and vanish on 60 Hz
7                                Limitations and Future Work                                                          real intervals, while covariance-aware LM triangulation
                                                                                                                      (A1) matches aligned Huber triangulation (B5) within
7.1                                  Coordinate Calibration, 3D Ground                                                0.182 mm (H2 null). Neglected O(üi δt2 ) terms degrade
                                                                                                                      variance under extreme reversals, cross-camera correla-
                                     Truth, and Multi-View Constraints
                                                                                                                      tions are omitted (S12), linear σdet (c) scaling is uncal-
CalTennis provides no optical MoCap reference; real                                                                   ibrated against heavy-tailed false positives (S11), syn-
metrics evaluate anatomical bone consistency and                                                                      thetic clutter gaps remain, and ∼35 ms centered looka-
PROXY_AURC rather than true Euclidean 3D accuracy. No                                                                 head precludes zero-latency online execution.


                                                                                                                11
Table 5: Reserved real-world CalTennis evaluation (zero 3D GT: anatomical consistency PROXY_AURC only, in %, mm) and
secondary post-confirmatory matched-A3-mask comparison.
    Interval        Method            Cov. (%) E2E CV% Proxy AURC Held-Out AURC Mat.-A3 CV% Mat.-A3 AURC
                    B6a-StrictDP           97.71              5.63          10.72               7.77              –               –
                    B7-GeomIso             97.67              5.55          10.78               8.31           5.24           10.78
    01_23 Singles
                    A0-ASTCov(Rank)        97.67              5.55          10.77               8.09           5.24           10.76
                    A3-ASTCov(Full)        97.08              5.08          10.60               7.84           5.08           10.61
                    B6a-StrictDP           70.32             11.71          30.17              29.28              –               –
                    B7-GeomIso            100.00             18.94          32.87              32.57          14.40           30.13
    02_18 Rally     A0-ASTCov(Rank)       100.00             18.94          32.81              32.49          14.40           30.09
                    A1-ASTCov(Opt)        100.00             22.15          32.24              31.51          14.29           29.59
                    A3-ASTCov(Full)        79.20             14.29          29.65              28.91          14.29           29.60
                  B6a-StrictDP             42.02              7.29          23.28              21.78              –               –
                  B7-GeomIso               98.81             37.03          47.43              41.49          22.78           24.26
    02_26 Doubles A0-ASTCov(Rank)          98.81             37.03          48.01              42.21          22.78           24.36
                  A1-ASTCov(Opt)           98.81           107.64           60.29              56.51          40.83           24.52
                  A3-ASTCov(Full)          46.85              7.81          23.29              22.00           7.81           23.43
                    B6a-StrictDP           64.08             19.08          40.49              28.15              –               –
                    B7-GeomIso             98.33             25.31          42.97              33.17          17.52           39.58
    09_18 Fisheye
                    A0-ASTCov(Rank)        98.33             25.31          43.00              33.07          17.52           39.61
                    A3-ASTCov(Full)        70.25             20.10          40.63              28.40          20.10           40.60



                                                                           experimental study of it. With coordinates matched on re-
Table 6: Measured runtime and memory profile (reconciled
                                                                           served synthetic regimes, propagating motion-dependent
benchmarks).
                                                                           temporal uncertainty improves risk-coverage ranking
    Stage / Method           ms/fr ms/jnt Py MB Lookah.
                                                                           (16.84% primary asynchronous AURC reduction, 13.82%
    B5-AlignHuber (CPU)       1.776    0.2220      2.028    35.0 ms
    B7-GeomIso (CPU)          1.663    0.2079      2.028    35.0 ms        overall, unadjusted p = 0.00391, pHolm = 0.07031). Tem-
    A0-ASTCov(Rank) (CPU)     1.860    0.2325      2.028    35.0 ms        poral magnitude explains most of this gain, and the
    A1-ASTCov(Opt) (CPU)      1.276    0.1595      2.089    35.0 ms
    A3-ASTCov(Full) (CPU)     1.266    0.1582      2.090    35.0 ms        contribution of directional anisotropy depends on the
    Offset Sweep (window)     0.976    0.1220          –    Window         regime. Full-coverage triangulation accuracy does not
    YOLOX+RTM (DML)       44.9–72.0   5.6–9.0          –     0.0 ms
                                                                           improve beyond temporal alignment (0.45%), raw 95%
                                                                           confidence ellipsoids are uncalibrated (53.06%–100.00%),
                                                                           and multi-person footage needs association-aware inter-
7.4      Uncalibrated Ellipsoids and Multi-                                polation barriers to prevent blowups at identity crossings.
         Person Crossing Limits
Empirical cov95 spans 53.06%–100.00%, requiring post-
hoc calibration before probabilistic interval guarantees
                                                                           9     Ethics, Licensing, and Code
can be claimed. In multi-person crossings, frame-level                           Availability
S14 crossing accuracy averages 53.0% because the tracker
has no appearance ReID embeddings, and the safety                          9.1      Ethics, Licensing, Privacy, and AI-
gating reduces retained coverage to 46.85% on 02_26.                                Assisted Technologies
                                                                           This study conducts secondary analysis exclusively on
7.5      Future Research Directions                                        previously published, openly licensed collegiate tennis
Future work should address three gaps: (1) externally                      recordings and deterministic synthetic trajectories, with
synchronized 3+ view or MoCap benchmarks for absolute                      zero new human-subject recruitment, clinical intervention,
real-world 3D validation; (2) split-conformal quantile                     or biometric identification/re-identification of individu-
calibration to bring nominal confidence ellipsoids inside                  als; no identifiable facial close-ups or personal metadata
target coverage bands; and (3) appearance-aided multi-                     beyond original public video links are published. We
hypothesis tracking to raise multi-person matching recall                  used Claude while doing the research and writing the
while keeping bridged identity switches at zero.                           manuscript. It helped us brainstorm and refine ideas,
                                                                           think through methods, tighten technical explanations,
                                                                           and clean up the language. We checked everything it
8      Conclusion                                                          gave us and rewrote it where needed. The methodology,
                                                                           experimental design, implementation, results, and inter-
We presented AST-Cov, an analytical, training-free frame-                  pretations are ours, and so is responsibility for the final
work for selective 3D human pose reliability with asyn-                    manuscript. We did not use AI to produce any of the
chronous two-view cameras, together with a controlled                      experimental results reported here.


                                                                      12
                                              (a) CalTennis Consistency (A1 107.6% Doubles)                                              (b) Coverage vs. Proxy AURC Trade-Off
                                                  B7-GeomIso                                                                  60         01_23 Singles
End-to-End Bone CV (%) [lower better]

                                        70
                                                  B6a-StrictDP             107.6%                                                        02_18 Rally




                                                                                               Proxy AURC (mm, bone length)
                                                  A0-ASTCov(Rank)                                                                        02_26 Doubles
                                        60        A1-ASTCov(Opt)                                                                         09_18 Fisheye
                                                                                                                              50
                                                  A3-ASTCov(Full)
                                        50
                                                                                                                              40
                                        40

                                        30                                                                                    30


                                        20
                                                                                                                              20
                                        10

                                                                                                                              10
                                        0
                                                01_23            02_18    02_26      09_18                                         40      50       60     70     80      90     100
                                                Singles          Rally   Doubles    Fisheye                                                  End-to-End Retained Coverage (%)


Figure 6: CalTennis proxy evaluation across all four reserved intervals: (a) end-to-end bone CV, where un-gated A1 reaches
107.64% on doubles and A3 reduces it to 7.81%; (b) retained coverage versus PROXY_AURC Pareto trade-offs.


9.2                                          Data and Code Availability                                                            tions on Pattern Analysis and Machine Intelligence,
                                                                                                                                   vol. 44, no. 2, pp. 1066–1080, 2022.
Real-world      tennis     footage    originates   from
the      publicly      hosted      CalTennis     dataset                                                                      [5] P. Furgale, J. Rehder, and R. Siegwart, “Unified
(demalenk/caltennis,            repository       commit                                                                           temporal and spatial calibration for multi-sensor
4af17dd4d398aad4116a35b5a74de4388658d356) under                                                                                   systems,” in IEEE/RSJ International Conference
the Creative Commons Attribution-NonCommercial                                                                                    on Intelligent Robots and Systems (IROS), 2013.
4.0 (CC-BY-NC-4.0) license, and local cached 2D pose
weights derive from public YOLOX-M [16] and RTMPose-                                                                          [6] K. Iskakov, E. Burkov, V. Lempitsky, and
M [17] checkpoints; third-party videos and binary model                                                                           Y. Malkov, “Learnable triangulation of human pose,”
weights are not redistributed. The complete analytical                                                                            in IEEE/CVF International Conference on Com-
reconstruction source code, deterministic synthetic                                                                               puter Vision (ICCV), 2019.
generator, frozen configuration (ast_cov_p1_v1.0,
SHA-256 3088f4aa...), and verification scripts are pub-                                                                       [7] J. Dong, W. Jiang, Q. Huang, H. Bao, and X. Zhou,
licly accessible at https://github.com/jiggsnoway/                                                                                “Fast and robust multi-person 3d pose estimation
Motion-Dependent-Uncertainty-for-Asynchronous-                                                                                    from multiple views,” in IEEE/CVF Conference on
Stereo-Human-Pose-Reconstruction.                                                                                                 Computer Vision and Pattern Recognition (CVPR),
                                                                                                                                  2019.
References                                                                                                                    [8] B. Usman, A. Tagliasacchi, K. Saenko, and A. Sud,
                                                                                                                                  “Metapose: Fast 3d pose from multiple views with-
             [1] R. I. Hartley and P. Sturm, “Triangulation,” Com-
                                                                                                                                  out 3d supervision,” in IEEE/CVF Conference on
                 puter Vision and Image Understanding, vol. 68, no. 2,
                                                                                                                                  Computer Vision and Pattern Recognition (CVPR),
                 pp. 146–157, 1997.
                                                                                                                                  2022.
             [2] R. Hartley and A. Zisserman, Multiple View Geom-
                 etry in Computer Vision, 2nd ed. Cambridge, UK:                                                              [9] B. Jiang, L. Hu, and S. Xia, “Probabilistic triangu-
                 Cambridge University Press, 2004.                                                                                lation for uncalibrated multi-view 3d human pose
                                                                                                                                  estimation,” in IEEE/CVF International Conference
             [3] P. J. Huber, “Robust estimation of a location param-                                                             on Computer Vision (ICCV), 2023.
                 eter,” The Annals of Mathematical Statistics, vol. 35,
                 no. 1, pp. 73–101, 1964.                                                                            [10] V. Davoodnia, S. Ghorbani, M.-A. Carbonneau,
                                                                                                                          A. Messier, and A. Etemad, “Upose3d: Uncertainty-
             [4] M. Vo, Y. Sheikh, and S. G. Narasimhan, “Spa-                                                            aware 3d human pose estimation with cross-view and
                 tiotemporal bundle adjustment for dynamic 3d hu-                                                         temporal cues,” in European Conference on Com-
                 man reconstruction in the wild,” IEEE Transac-                                                           puter Vision (ECCV), 2024, arXiv:2404.14634.


                                                                                              13
[11] L. Li, R. Gu, C. Wang, J. Xing, X. Yu, and X.-P.
     Zhang, “Multi-view 3d human pose estimation with
     weakly synchronized images,” in AAAI Conference
     on Artificial Intelligence, 2025.
[12] Y. Geifman and R. El-Yaniv, “Selective classification
     for deep neural networks,” in Advances in Neural
     Information Processing Systems (NeurIPS), 2017.
[13] Y. Geifman, G. Uziel, and R. El-Yaniv, “Bias-
     reduced uncertainty estimation for deep neural clas-
     sifiers,” in International Conference on Learning
     Representations (ICLR), 2019.
[14] H. W. Kuhn, “The hungarian method for the assign-
     ment problem,” Naval Research Logistics Quarterly,
     vol. 2, no. 1–2, pp. 83–97, 1955.
[15] R. Jonker and A. Volgenant, “A shortest augmenting
     path algorithm for dense and sparse linear assign-
     ment problems,” Computing, vol. 38, pp. 325–340,
     1987.
[16] Z. Ge, S. Liu, F. Wang, Z. Li, and J. Sun, “Yolox:
     Exceeding yolo series in 2021,” arXiv preprint
     arXiv:2107.08430, 2021.
[17] T. Jiang, P. Lu, L. Zhang, N. Ma, R. Han, C. Lyu,
     Y. Li, and K. Chen, “Rtmpose: Real-time multi-
     person pose estimation based on mmpose,” arXiv
     preprint arXiv:2303.07399, 2023.

[18] S. Holm, “A simple sequentially rejective multiple
     test procedure,” Scandinavian Journal of Statistics,
     vol. 6, no. 2, pp. 65–70, 1979.




                                                             14
