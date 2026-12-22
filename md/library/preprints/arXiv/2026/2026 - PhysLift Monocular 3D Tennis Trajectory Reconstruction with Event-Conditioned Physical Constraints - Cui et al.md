<!-- source: library/preprints/arXiv/2026/2026 - PhysLift Monocular 3D Tennis Trajectory Reconstruction with Event-Conditioned Physical Constraints - Cui et al.pdf -->
<!-- item: https://arxiv.org/abs/2612.32768 -->
<!-- authors: Hongkang Cui, Kaiyan Zhang, Jianwei Liu -->
<!-- machine conversion from the stored PDF via pdftotext, 2026-12-22; equations, tables and figures are NOT preserved - consult the PDF for those -->

# PhysLift: Monocular 3D Tennis Trajectory Reconstruction with Event-Conditioned Physical Constraints

                                                             PhysLift: Monocular 3D Tennis Trajectory Reconstruction
                                                                   with Event-Conditioned Physical Constraints
                                                                             Hongkang Cui1,2 , Kaiyan Zhang1,3∗ , Jianwei Liu1
                                                                                        1
                                                                                    Shenzhen Cedarobo Technology Co., Ltd.
                                                                                         2
                                                                                     Harbin Institute of Technology, Shenzhen
                                                                                         3
                                                                                           The University of Hong Kong
                                                                  cuihongkang@stu.hit.edu.cn, kyzhang@connect.hku.hk, jasper.liu@cedarobo.com


                                                                     Abstract                                     ture. Heatmap-based trackers from TrackNet (Huang et al.
arXiv:2612.32768v1 [cs.CV] 17 Dec 2026




                                                                                                                  2019) to TrackNetV3 (Chen and Wang 2023) localize a small,
                                           Reconstructing the 3D tennis ball trajectory from monocular            fast, often blurred ball reliably; learning-based sports-field
                                           broadcast video can support coaching, analytics, and assis-
                                           tive officiating. However, monocular reconstruction is funda-
                                                                                                                  models detect the court landmarks (Homayounfar, Fidler,
                                           mentally challenged by depth ambiguity along the camera’s              and Urtasun 2017; Nie, Chen, and Hamid 2021); and stan-
                                           viewing direction: the same 2D trajectory may correspond to            dard calibration turns those landmarks into a camera pose
                                           substantially different 3D trajectories. Bounce and racket-hit         and the playing plane (Farin et al. 2004; Pulli et al. 2012).
                                           events provide physical anchors that help constrain this am-           Together, these components determine the camera ray corre-
                                           biguity. Building on this insight, we propose PhysLift, which          sponding to each ball detection and recover the metric court
                                           integrates constraints from bounce and racket-hit events with          plane, but they do not determine where an airborne ball lies
                                           ball-flight physics to refine the 3D trajectory predicted by the       along that ray.
                                           2D-to-3D lifting network. Progress on this task, however, is
                                           further limited by the lack of 3D ground truth: existing ten-
                                                                                                                     Monocular 3D reconstruction has one hard problem: depth
                                           nis ball datasets provide only 2D annotations and thus do              ambiguity. A 2D detection only tells us that the ball lies some-
                                           not support direct evaluation of 3D reconstruction accuracy.           where along a camera ray, not how far along it. Broadcast
                                           To address this limitation, we collect the first public tennis         video makes this worse: the camera looks down the length
                                           dataset with per-frame 3D ball ground truth: 156 real ball             of the court from behind one baseline, so a large part of
                                           tracks triangulated by a multi-camera motion-capture system.           the ball’s motion runs along this ray rather than across it.
                                           We further construct a simulated dataset of 30,000 rallies from        In our experiments (Table 1), a baseline whose optimizer
                                           the physical parameters of these real ball tracks. PhysLift at-        minimizes reprojection directly attains 2.0 px on real rallies
                                           tains mean 3D position errors of 0.641 m on real and 0.137 m           while its along-ray error reaches 2.7 m, and the along-ray
                                           on synthetic rallies, achieving state-of-the-art accuracy among        component dominates the position error of every method we
                                           existing methods.
                                                                                                                  evaluate. The principal challenge is not fitting the observed
                                                                                                                  image track but resolving the weakly observed motion along
                                                              1     Introduction                                  the camera ray.
                                         Reconstructing the 3D trajectories of tennis balls is crucial               Existing routes each leave part of this open (Section 2),
                                         for both quantitative tennis analysis and downstream embod-              and fall into two broad families. The first fits a flight model
                                         ied robotics: coaching, match analytics, and assistive offi-             to the observed 2D track by optimization, driving reprojec-
                                         ciating all rest on three-dimensional quantities such as ball            tion error low by construction; but low 2D error does not
                                         speed, bounce height, and where a shot lands, while recent               imply accurate 3D recovery, and on real rallies (Table 1) this
                                         work on humanoid racket sports further relies on 3D ball                 family attains the lowest reprojection error of any method we
                                         trajectories reconstructed from match videos to train ball-              evaluate while incurring by far the largest along-ray depth er-
                                         conditioned motion priors for robot control (Zhang et al.                ror. The second strategy learns to lift the observed sequence
                                         2026). Such quantities are measured today only at the few                directly into metric 3D coordinates. The 2D-to-3D lifting
                                         venues equipped with dedicated multi-camera systems such                 network provides a substantially better depth estimate, but
                                         as Hawk-Eye (Owens, Harris, and Stennett 2003). These sys-               its output is governed by the training distribution and is not
                                         tems are expensive and operationally complex: they require               explicitly constrained to satisfy either the observed image
                                         an array of synchronized high-frame-rate cameras, precise                track or the piecewise free-flight dynamics of a rally, so it
                                         on-site calibration, and dedicated staff to run them.                    shows higher reprojection error. This error cannot be fixed by
                                            Monocular broadcast video, in contrast, is easy to obtain.            a naive physical correction: appending a generic gravity-and-
                                         Two-dimensional perception of such footage is by now ma-                 drag fit degrades accuracy on real rallies. This degradation
                                                                                                                  has two causes. First, such a fit locates its events from the
                                            ∗                                                                     geometry of the trajectory itself, so observation noise makes
                                            Corresponding author.
                                         Accepted at the 41st AAAI Conference on Artificial Intelligence          the detected events imprecise and produces missed and spu-
                                         (AAAI-27).                                                               rious events, which in turn yields implausible segments and


                                                                                                              1
a less accurate fit. Second, minimizing 2D reprojection error           track (Chen et al. 2009), an optimization view recently re-
alone leaves the known contact height at a bounce unused,               visited by Ponglertnapakorn and Suwajanakorn (2025); pin
so the fitted trajectory can still drift along the viewing ray.         the trajectory to a surface of known height, in racket sports
   The validity of free-flight physics suggests that contact            almost always the bounce point (Chen et al. 2021; Gos-
events must play a central role. Bounce and hit events happen           sard, Ziegler, and Zell 2025); or infer depth from apparent
throughout a rally, and they naturally break its trajectory into        size, which a few-pixel broadcast tennis ball does not sup-
free-flight pieces. Such pieces are needed because the ball’s           port (Calandre et al. 2021). Driving reprojection error low by
velocity changes sharply across a hit or a bounce, so event             construction, however, leaves the along-ray direction weakly
information is necessary before physics can be applied to               constrained. Learning-based methods instead regress the lift,
each piece. More importantly, a bounce happens at a known               drawing supervision from simulation because 3D-annotated
height, so its 2D position and the calibrated camera together           broadcasts are scarce (Tobin et al. 2017): Kienzle et al. (2025)
fix a single 3D point.                                                  infer table-tennis spin and 3D trajectory from a 2D track and
   However, detecting tennis events poses a substantial chal-           table keypoints, Kienzle et al. (2026) harden the front end
lenge: bounces and hits are distributed very sparsely along             against imperfect real detections, TT4D (Rahmanian et al.
a rally, so a network trained with frame-level supervision              2026) scales a lift-first per-frame pipeline into a large recon-
detects them unreliably (Appendix C). We therefore pro-                 structed dataset, and SynthNet (Ertner et al. 2024), closest to
pose a bounce-and-hit network (BHNet), which replaces each              our domain, reconstructs monocular tennis trajectories with
sparse event label with a Gaussian target spread over adja-             a GRU event detector and per-shot initial-condition regres-
cent frames and thereby improves both the accuracy and the              sion. PhysLift combines the two: a per-frame lifted trajectory
robustness of event detection.                                          initializes an event-conditioned piecewise flight model fitted
   Using these events effectively, however, requires an op-             at test time, with the contact anchor established at inference
timization that balances the event information against the              rather than assumed of every rally. This line has also largely
raw predicted trajectory, the 2D reprojection error, and the            assessed real-footage accuracy by 2D reprojection, which is
gravity-and-drag flight model. We design event-based trajec-            only weakly sensitive to along-ray displacement. Yet emerg-
tory refinement (ETR), which segments the rally at the de-              ing downstream consumers such as ball-conditioned motion
tected events and optimizes each segment under several well-            priors for humanoid racket sports (Zhang et al. 2026), which
motivated objectives. The two components together form                  align reconstructed 3D ball trajectories with human motion
PhysLift (Fig. 1), which effectively improves trajectory re-            from match videos to guide stroke selection and swing tim-
construction accuracy and achieves state-of-the-art perfor-             ing, depend directly on accurate metric 3D ball states rather
mance.                                                                  than image-plane alignment; we therefore report along-ray
   Contributions. We make four contributions:                           and transverse error separately.
1. PhysLift. A 2D-to-3D lifting framework that reconstructs                 Contact-event detection. A piecewise-physical model
    metric 3D tennis ball trajectories from monocular video             must first locate the contacts, an action-spotting prob-
    using tennis events and flight physics.                             lem whose extreme imbalance—a handful of event frames
2. BHNet. A network that detects the frames where the ball              per long sequence—makes frame-level supervision unreli-
    bounces or is hit. Such frames are rare, so we train it with        able (Giancola et al. 2018). TTNet (Voeikov, Falaleev, and
    Gaussian targets instead of single-frame labels, which              Baikulov 2020) shares one network for ball localization and
    makes detection more accurate and more robust.                      event spotting in table tennis. SynthNet (Ertner et al. 2024)
                                                                        runs a GRU over the 2D track and line-calling systems read
3. ETR. An optimization framework that combines the de-                 the bounce off a discontinuity in it (Chen et al. 2021), so
    tected bounces and hits, the 2D reprojection error, and             both inherit its local artifacts. We instead predict bounce and
    the raw predicted trajectory. It improves the 3D accuracy           hit events from temporally aggregated features, within the
    of the reconstructed trajectory and substantially reduces           keypoint-heatmap tradition (Law and Deng 2018), and use
    its 2D reprojection error.                                          them to decide where physical refinement is valid.
4. RTT and STT. We release two datasets. Real Tennis Tra-                   Physics-based trajectory refinement. Physics enters a
    jectory (RTT) is the first public tennis dataset with per-          learning-based estimator by embedding a differentiable in-
    frame 3D ball ground truth: 156 real ball tracks, calibrated        tegrator in the learning loop (de Avila Belbute-Peres et al.
    and triangulated by multi-view geometry. Synthetic Ten-             2018), by penalizing violations of a governing equation in
    nis Trajectory (STT) provides 30,000 simulated rallies              the loss (Raissi, Perdikaris, and Karniadakis 2019), or by
    generated from the physical parameters of RTT.                      fitting a constrained physical model to a kinematic estimate
                                                                        as post-processing, as PhysCap (Shimada et al. 2020) does
                    2    Related Work                                   for monocular human motion. SynthNet (Ertner et al. 2024)
Monocular 3D ball trajectory reconstruction. Lifting a                  shows why the choice matters: training through iterative in-
projectile from a single view is ill-posed, with restrictive con-       tegration proved unstable, so it supervises initial conditions
ditions for uniqueness (Ribnick, Atev, and Papanikolopoulos             directly and leaves its inference-time rollout exposed to any
2009), so every method imports an outside constraint. Tradi-            error in them. PhysLift takes the last route, posing refinement
tional systems fit hand-designed geometry and physics to the            as a nonlinear least-squares problem in the spirit of bundle
observed 2D track: impose free-flight dynamics and solve                adjustment (Triggs et al. 2000) over a reduced flight model
for the trajectory whose reprojection matches the observed              of gravity and aerodynamic drag (Cross and Lindsey 2014).


                                                                    2
Spin is left as model mismatch: it is unmeasured in our real            Bounce and Hit Event Detection. Although the 2D-to-3D
ground truth, and accurate measurement requires dedicated               lifting network produces a 3D trajectory, it does not explicitly
sensing (Gossard et al. 2024).                                          use event information, and its prediction may therefore ex-
                                                                        hibit framewise jitter and depth drift. We therefore detect the
                                                                        contacts explicitly, to provide physical structure for subse-
                        3       Method                                  quent trajectory refinement. Free-flight dynamics hold only
3.1   Problem Formulation                                               between contacts, so bounce and racket-hit events partition
                                                                        a rally into successive free-flight segments. The two event
Given a raw monocular tennis video, the task is to estimate             types also play different geometric roles: a bounce occurs
the ball’s 3D position at every frame and reconstruct its 3D            at the known ball-center contact height and can therefore
trajectory. Formally, the input is a clip I = {(Ii , ti )}Ti=1          serve as a metric depth anchor, whereas a racket hit occurs
of image frames Ii with timestamps ti , and the output is a             at an unknown height and only delimits adjacent free-flight
per-frame trajectory p̂1:T ∈ RT ×3 . As illustrated in Fig. A1          segments. To detect both event types, we introduce BHNet,
(Appendix A), we represent each 3D ball position as pi =                which attaches one MLP head fq for each q ∈ {b, h} (bounce
(xi , yi , zi )⊤ ∈ R3 in a court-fixed world frame centered at          and racket hit) to the backbone of the 2D-to-3D lifting net-
the court center. We orient the z-axis vertically upward and            work.
align the x-axis with the court length, with positive x pointing           Each head reads the same per-frame contextual feature hi
toward the baseline opposite the camera. We align the y-                as the position head, but through a stop-gradient, so that the
axis with the court width, parallel to the net, and choose its          event objective does not reshape the features used for 2D-to-
positive direction to form a right-handed coordinate system.            3D lifting. Each head emits two channels per frame as shown
                                                                        in Fig. A2 (Appendix A): a heatmap logit ℓqi , whose sigmoid
3.2   Data Preprocessing                                                γiq is the contact confidence, and a time-to-event estimate dqi :
We preprocess each raw video to obtain the two inputs of                        [︃ q ]︃
the 2D-to-3D lifting network. First, a 2D ball detector local-                    ℓi
                                                                                        = fq (stopgrad(hi )) ,      q ∈ {b, h},
izes the ball in every frame; we use TrackNetV3 (Chen and                         dqi                                                (3)
Wang 2023) and normalize its image-plane center (Xi , Yi )                        γiq = sigmoid(ℓqi ).
by the source frame size W × H to obtain the track en-
try ui = (Xi /W, Yi /H). Second, standard court-keypoint
localization and calibration (Farin et al. 2004; Pulli et al.              Both channels exist because contacts are sparse: a rally
2012) recover the intrinsics K and extrinsics (Rc , tc ) by             contains only a few contact frames, so a hard binary tar-
perspective-n-point from the visible landmarks of Fig. A1               get would leave almost no positive frames to learn from.
in each frame, and the recovered camera projects all 13                 The training objectives below therefore spread each contact
landmarks back into the image as the normalized locations               over a short window in the confidence channel and supervise
C̄ ∈ R13×2 . Concatenating the two gives the per-frame input            the time-to-event channel densely. At inference, we decode
vector,                                                                 events from the confidences γiq alone (Algorithm B1); the
                                                                        time-to-event channel serves purely as a training-time auxil-
                                       ⊤ ⊤
                   x i = u⊤
                         [︁             ]︁
                            i , vec(C̄)    .               (1)          iary signal.

3.3   Trajectory Lifting and Event Detection                            Training Objectives. We train the lifting and event mod-
                                                                        ules with separate losses.
2D-to-3D Lifting Network. Given the per-frame input vec-
tors x1:T , we next lift the 2D ball observations into a se-
quence of court-frame 3D positions p̂1:Tnet
                                            . We use a Trans-           Per-frame 2D-to-3D lifting objective. Let p∗i denote the
former (Vaswani et al. 2017) 2D-to-3D lifting network fol-              simulated position target. Dividing each axis by its scale n
lowing the paradigm of Kienzle et al. (2026). We first embed            makes the per-axis residuals comparable. The position loss
each input vector into a token sequence ei = femb (xi ). To             is the mean squared error:
model temporal context across the clip, we pass the token
                                                                                                   T
sequence through a Transformer encoder with rotary posi-                                       1 ∑︂               2
tional encoding (RoPE) (Su et al. 2024) to obtain per-frame                           Lpos =        ∥p̃ − p∗i ⊘ n∥2 .                (4)
                                                                                               T i=1 i
contextual features h1:T = fenc (e1:T ). Finally, a per-frame
regression head fpos maps each contextual feature to normal-
ized 3D coordinates, which are rescaled to obtain the metric            Event objectives. We derive two per-frame targets from
court-frame position p̂inet :                                           the contact times. The first is a Gaussian heatmap hq∗ i , which
                                                                        spreads each contact over a short temporal window so that
            p̃i = fpos (hi ),      p̂inet = p̃i ⊙ n.         (2)        nearby frames also act as positives. The second is a time-to-
                                                                        event value dq∗
                                                                                      i , the time from frame i to its nearest contact,
Here n = [ℓc , wc , h0 ]⊤ stacks the court half-length ℓc , half-       taken positive when the contact is still ahead and negative
width wc , and vertical scale h0 , while ⊙ and ⊘ denote ele-            once it has passed. To define both, let Tq be the set of ground-
mentwise multiplication and division.                                   truth contact times of event type q and, when Tq ̸= ∅, let


                                                                    3
Figure 1: Overview of PhysLift. The 2D-to-3D lifting network takes the detected 2D ball trajectory and image-plane court
landmarks as input and models temporal context with RoPE. BHNet predicts bounce and racket-hit events from backbone
features. The ETR uses the raw 3D trajectory, detected events, and camera calibration for an event-anchored ballistic fit.


τiq,near be the contact time in Tq closest to ti :                     Two-stage training. Although BHNet reads the backbone
                                                                       features through a stop-gradient, we found in practice that
                                (ti − τ )2
                ⎧           [︃             ]︃
                ⎨
                  max   exp   −               , Tq ̸= ∅,               training the event heads jointly still interferes with the
         hq∗
          i =     τ ∈Tq            2σe2                                lifting network and degrades its position predictions (Ap-
                  0,                            Tq = ∅,                pendix C.4). We therefore train the two modules in sequence.
                ⎩
                                                            (5)
                {︃ q,near                                              We first train the lifting network on the synthetic dataset (Sec-
                  τi      − ti , Tq ̸= ∅,                              tion 4.2) using only Lpos . We then freeze the entire lifting
         dq∗
          i =
                  0,              Tq = ∅.                              network and optimize only BHNet with
The width σe = 0.04 s keeps each heatmap peak localized;                                    Levent = Lb + Lh .                      (8)
when no event of type q occurs, dq∗  i = 0 is a placeholder
that the mask below excludes from the loss. The heatmap                3.4   Event-Based Trajectory Refinement
weight wiq = 1 + αhq∗ i with α = 9 emphasizes the rare near-
contact frames, and the mask aqi = 1[Tq ̸= ∅, |dq∗                     Event-based trajectory refinement (ETR) combines four
                                                     i | ≤ He ]
restricts timing supervision to frames within He = 0.30 s of           complementary sources of information. Calibrated image ev-
the nearest contact—a horizon deliberately wider than σe ,             idence constrains motion transverse to the viewing rays, and
so that the timing signal reaches frames the narrow heatmap            the neural trajectory supplies an along-ray depth prior. De-
barely covers.                                                         coded bounces and hits partition the sequence; only retained
   With these targets, the heatmap loss is a weighted mean             bounces provide metric anchors. Gravity-and-drag dynam-
squared error and the timing loss a masked SmoothL1 with               ics couple observations within each flight segment (Fig. 2).
transition β = 0.05 s:                                                 None suffices alone: the lifting network does not enforce
                         ∑︁ q q                                        cross-frame motion, while free-flight fitting from monocu-
                   q         w (γ − hq∗ )2                             lar reprojection remains weakly constrained in depth. ETR
                 Lhm = i i ∑︁i q i          .              (6)         therefore re-estimates the trajectory as event-delimited piece-
                           max ( i wi , 1)
                    ∑︁ q                                               wise free flight, reducing framewise jitter and depth drift
              q        a SmoothL1β (dqi − dq∗  i )                     without changing the network. With intrinsics K and world-
            Ltte = i i           ∑︁ q              ,                   to-camera extrinsics (Rc , tc ), the perspective projection
                           max ( i ai , 1)                 (7)
             Lq = Lqhm + Lqtte .                                                            Π(p) = π (K(Rc p + tc )) ,
                                                                                                                                    (9)
The max(·, 1) denominators guard against batches with no                            π([a, b, c]⊤ ) = [a/c, b/c]⊤
valid frames, and the network’s estimate dqi is expressed in
seconds, matching its target. All four constants (σe , He , α,         relates a candidate 3D trajectory to the observed image
β) are common settings fixed from experience and were not              track. Here p is a court-frame 3D point, the bracketed term
tuned per split. Instantiating Lq for the two event types yields       K(Rc p + tc ) gives its camera-space coordinates [a, b, c]⊤ ,
the bounce and hit losses Lb and Lh used below.                        and π divides them by the depth c to yield the pixel location.


                                                                   4
                                                                        reduced flight model
                                                                          ṙ s (t) = v s (t),   v̇ s (t) = g − k̄d ∥v s (t)∥2 v s (t). (10)
                                                                        Here g = [0, 0, −9.81]⊤ m s−2 . All segments in a rally share
                                                                        one drag variable kd , and the integrator receives its clipped
                                                                        value k̄d at each residual evaluation. Its initial value and
                                                                        clipping range were estimated offline from the real rally tra-
                                                                        jectories we collected rather than tuned per sequence, and
                                                                        are stated with the other constants in Appendix B.
                                                                        Event-Anchored Ballistic Fit. The event partition and
                                                                        gravity-and-drag rollouts define a compact piecewise-
                                                                        ballistic trajectory, while image observations, neural depth,
                                                                        and detected contacts constrain complementary aspects of
                                                                        that trajectory. ETR jointly estimates all segment states and
                                                                        the shared drag coefficient through three residual operators:
                                                                        observation, contact, and validity. These are functional parts
                                                                        of one fit:
                                                                             x = col(r 1 , v 1 , . . . , r S , v S , kd ) ∈ R6S+1 ,
                                                                                             1 (︂
                                                                            x⋆ = arg min           ∥ρobs (x)∥22 + ∥ρcontact (x)∥22 (11)
                                                                                         x   2                            )︂
                                                                                                + ∥ρvalid (x)∥22 .
                                                                        With col stacking its arguments into one vector, the 6S + 1
Figure 2: Guarded ETR on a real rally. (a) The raw network              variables—23.4 on average and 13–43 across our evaluation
trajectory shows framewise jitter and depth drift. (b) Decoded          sequences—are estimated jointly.
events partition the rally; on the shown segment the raw track             Two applicability guards determine whether this fit is used:
misses the ground contact at the interior bounce. (c) ETR fits          an interior bounce must provide a metric ground anchor, and
the segment states with a shared drag coefficient, restoring            the resulting along-ray correction must remain within a fixed
that contact. Insets: side and input camera views.                      threshold; otherwise, the raw network trajectory is retained
                                                                        (Appendix B.4).
                                                                           Each operator is soft and normalizes its coordinates to SI
Event Decoding and Segment Initialization. Events are                   units or pixels. The observation operator fuses the two com-
decoded from the heatmap channels alone: over the visible-              plementary measurement directions of a monocular camera:
frame set V, per-frame logits become confidences, and event-            over the visible frames it penalizes, in pixels, the discrepancy
wise non-maximum suppression retains bounce and hit can-                between the projected candidate Π(r(ti )) and the observed
didates, whose peak confidences we write γsb and γsh . Ordered          track, which constrains transverse motion, and in meters the
together with the first and last visible frames, the retained           along-ray discrepancy between the candidate and the net-
contacts form the boundaries {τs }S+1 s=1 of S flight segments.
                                                                        work prediction p̂inet , which supplies the otherwise weakly
Each boundary knot is initialized by its geometric constraint:          observed depth. Its depth scale σdepth,s is not fixed but grows
a bounce knot by intersecting the camera ray through its ob-            with the segment’s median raw reprojection discrepancy, so
served pixel with the ball-center contact plane, whose height           segments whose network prediction conflicts with the image
zball is that of the ball center rather than the ground plane           evidence may move farther along their viewing rays.
z = 0; a hit knot from the raw neural trajectory. The inter-               The contact operator enforces physical consistency at
section only initializes the bounce knot: during optimization           segment boundaries. Every interior boundary contributes a
the knot stays free, and its contact height is retained through         position-continuity term; each retained interior bounce adds
a soft ground residual instead of a hard constraint. Algo-              a bounce map requiring contact height zball , preserved hor-
rithm B1 (Appendix B) states the full procedure, including              izontal velocity, and vertical velocity reversed with a fixed
the gravity-corrected secant that initializes each segment ve-          restitution, weakened for uncertain bounces by the decoded
locity.                                                                 confidence γsb . A hit boundary keeps only position continuity,
   Each segment s starts from a state y s = [r s (τs )⊤ ,               because a racket stroke may change the velocity arbitrarily.
v s (τs )⊤ ]⊤ ∈ R6 , i.e., the position and velocity at its start          The validity operator carries no measurement information
time τs . These states are free optimization variables, not net-        and acts only as a feasibility guard. Its coordinates are one-
work outputs. When the time argument is omitted, r s and v s            sided normalized violations of flight, segment-start, and hit-
mean their values at τs ; we also write s(i) for the segment            support inequalities—the ball staying above the court and
containing frame i, so that r(ti ) denotes r s(i) (ti ).                inside the playing area, speeds and stroke heights staying
                                                                        physically plausible—plus a Gaussian prior on the shared
Gravity-and-Drag Dynamics. To restrict the degrees of                   drag coefficient; they vanish wherever the trajectory is ad-
freedom introduced by segmentwise fitting, ETR uses the                 missible and grow linearly with the violation.


                                                                    5
   One configuration is used for every sequence and both               valid tracked-ball frames; Appendix D gives the track filter-
evaluation splits. Appendix B states each operator in full,            ing and rally segmentation rules. Because multi-view geom-
along with the depth schedule, the bounce restitution and              etry recovers only the 3D positions of the ball, we enrich the
confidence mappings, the inequality set, and every normal-             triangulated tracks with two further annotations. First, we
ization scale; Appendix C.1 reports sensitivity to the princi-         manually label the keyframes at which the ball bounces or
pal ones.                                                              is hit, taking local minima of the vertical trajectory as initial
                                                                       bounce candidates. Second, we estimate per-frame velocities
                    4    Experiments                                   by finite differences of the triangulated positions.
4.1   Experiment Setup                                                 Data availability. To request access to RTT or STT, email
PhysLift is trained on STT in the two stages of Section 3.3,           Jianwei Liu at jasper.liu@cedarobo.com.
with the full configuration given in Appendix G. We compare
against four baselines on the same evaluation splits: three are        4.3   Evaluation Metrics
learning-based methods, which we retrain on the STT dataset,           We report two groups of metrics: trajectory metrics, which
and the fourth (TT3D; Gossard, Ziegler, and Zell 2025) is              measure the quality of the reconstructed 3D trajectory, and
training-free. Uplifting (Kienzle et al. 2026) is the per-frame        event metrics, which measure the quality of the detected
lifting architecture on which our 2D-to-3D lifting network is          bounces and racket hits.
based; we evaluate its raw outputs. TT4D (Rahmanian et al.
2026) is a single-stage per-frame reconstruction baseline;             Trajectory metrics. Because metric 3D annotation is
since no official implementation is publicly available, we             scarce, prior monocular work reports accuracy mainly as
re-implemented it based on the methodological description              2D reprojection error, which is only weakly sensitive to dis-
provided in the original paper and evaluate its raw outputs.           placement along the viewing ray. We follow that convention
SynthNet (Ertner et al. 2024), retrained on the STT dataset,           and additionally decompose the 3D error along and across
predicts per-stroke initial conditions, refines them with a re-        the ray, so that the weakly observable direction is reported on
projection fit, and then integrates them into ball trajectories.       its own. Let ei = p̂i −pi denote the position error at frame i,
TT3D (Gossard, Ziegler, and Zell 2025) is a training-free              and let di = (pi − C c )/∥pi − C c ∥2 be the unit viewing ray
test-time optimization baseline that anchors each bounce by            from the camera center C c to the ground-truth ball position.
ray–ground intersection; we evaluate it with ground-truth              We then report the following four per-frame errors, the first
bounce times. Section 4.5 additionally compares ETR against            three in metric 3D and the last in the image plane:
generic geometric ODE fitting on the same backbone.                     • Position error (Pos) is the Euclidean position error ∥ei ∥2
                                                                          in meters.
4.2   Datasets
                                                                        • Along-ray error (Depth) is the absolute error component
Synthetic Tennis Trajectory (STT). We generate STT with                   along the viewing ray, |e⊤i di |, the weakly observable di-
a MuJoCo rally simulator (Todorov, Erez, and Tassa 2012)                  rection under a monocular view.
that models gravity, quadratic drag, spin-dependent Magnus
                                                                        • Transverse error (Perp) is the magnitude of the com-
acceleration, angular damping, ball–court and ball–net con-
                                                                          ponent across the ray, ∥ei − (e⊤   i di )di ∥2 . The three are
tacts, and racket strokes. Launch conditions and aerodynamic
parameters are calibrated to the RTT trajectories described               related per frame by Pos2 = Depth2 + Perp2 .
below; each 100 fps rally contains an opening feed followed             • Reprojection error (Reproj) is the image-plane distance
by 2–4 simulated racket returns. For each sampled rally win-              ∥Π(p̂i ) − upxi ∥2 in pixels between the predicted posi-
dow, we draw a broadcast-style pinhole camera and project                 tion projected by the evaluation camera and the observed
the ground-truth 3D ball centers and 13 court landmarks into              2D pixel location upxi   = (Xi , Yi )⊤ (the detector track
normalized image coordinates; Appendix E gives the com-                   on real footage, the projected ground truth on synthetic
plete physical parameters, RTT calibration procedure, stroke              data); frames whose prediction falls behind the camera
and camera distributions, seeds, split construction, and filter-          are excluded.
ing rules. STT contains 30,000 rallies split by rally into 70%         All trajectory errors are reported as means pooled over all
/ 10% / 20% train/validation/test, with per-frame position,            valid frames of the split.
velocity, spin, bounce, and hit labels. Its scale, spin super-
vision, and RTT-calibrated physics provide training signals            Event metrics. We report event quality as bounce F1 score
unavailable from real motion capture while narrowing the               (Bounce F1) and hit F1 score (Hit F1). Each detected event
synthetic-to-real gap.                                                 time is paired with at most one annotated contact, and each
   Real Tennis Trajectory (RTT). The RTT dataset obtains               annotated contact with at most one detection. Scanning the
ground truth on real rallies from a multi-camera motion-               rally in chronological order, we pair a detection with the
capture system at an instrumented venue: the ball center is            nearest annotated contact of the same type whenever the
triangulated from the calibrated views at 50 fps, with all four        two lie within 50 ms of each other. A pair is a true positive; a
cameras covering each frame and a median reprojection error            detection left unpaired is a false positive; an annotated contact
of 1.95 px. The capture rig, its calibration, and the triangu-         left unpaired is a false negative. We accumulate these counts
lation are described in Appendix D. The recordings span                over all rallies of the split and compute one F1 from the
22.6 min in total and contain 156 ball tracks with 73,719              totals, rather than averaging per-rally scores.


                                                                   6
                              Pos    Depth   Perp    Reproj                                     Pos     Depth      Perp     Reproj
  Method                     (m) ↓   (m) ↓   (m) ↓   (px) ↓            Refinement              (m) ↓    (m) ↓      (m) ↓    (px) ↓
  Synthetic tennis dataset                                             Synthetic tennis dataset
  SynthNet‡                    —     2.227   0.003    0.4              none (raw backbone)      0.146   0.132   0.034         3.6
  Uplifting                  0.146   0.132   0.034    3.6              geometric ODE fitting 0.142      0.129   0.038         4.0
  TT4D                       0.239   0.208   0.084    9.0              ETR (ours)               0.137   0.135   0.013         1.3
  TT3D (oracle bounce)†      0.899   0.896   0.022    2.2              Real tennis dataset
  PhysLift (ours)            0.137   0.135   0.013    1.3              none (raw backbone)     0.675    0.666   0.054         5.9
  Real tennis dataset                                                  geometric ODE fitting   0.681    0.662   0.082         8.4
  SynthNet‡                    —     2.700   0.018    2.0              ETR (ours)              0.641    0.638   0.031         2.8
  Uplifting                  0.675   0.666   0.054    5.9
  TT4D                       0.686   0.659   0.112    11.9           Table 2: Refinement mechanism, all rows on the same Uplift-
  TT3D (oracle bounce)†      1.073   1.068   0.047    4.7            ing backbone. Geometric ODE fitting applies the same flight
  PhysLift (ours)            0.641   0.638   0.031    2.8            model without predicted events, ground anchors, or guards.
                                                                     Bold marks the best value in each column and underline the
Table 1: Comparison on the synthetic and real tennis datasets.       second best.
†
  TT3D uses ground-truth bounce times and event-local win-
dows. ‡ SynthNet minimizes reprojection error per flight                Split   Event source            Bounce F1 ↑        Hit F1 ↑
segment. Among the whole-trajectory methods (Uplifting,
TT4D, and PhysLift), bold and underline mark the best and               Synth   Geometric (Uplifting)      0.987            0.960
second-best values.                                                     Synth   Geometric (TT4D)           0.993            0.685
                                                                        Synth   BHNet (ours)               0.996            0.963
                                                                        Real    Geometric (Uplifting)      0.953            0.726
4.4   Comparison with State of the Art                                  Real    Geometric (TT4D)           0.972            0.586
                                                                        Real    BHNet (ours)               0.977            0.892
Table 1 reports the comparison, which supports two obser-
vations.                                                             Table 3: Event detection quality at a 50 ms matching toler-
   PhysLift addresses the complementary limitations of               ance, with bold marking the best value per split and underline
reprojection fitting and pure lifting. Although SynthNet             the second best. Geometric events are strong for bounces but
achieves low Perp and Reproj errors, its image-space objec-          produce many spurious hits (80 false positives for TT4D on
tive leaves depth underconstrained, producing Depth errors           real versus 5 for BHNet); BHNet’s advantage is concentrated
of 2.227 m on the synthetic dataset and 2.700 m on the real          in hit detection and cross-domain stability.
dataset. By anchoring flight segments at detected bounces,
PhysLift reduces these errors to 0.135 m and 0.638 m, re-
spectively, with less than 1 px additional reprojection error.
                                                                     On STT, its along-ray error increases by 0.003 m, while its
TT3D’s remaining Depth errors of approximately 0.9 m to
                                                                     transverse error falls from 0.034 m to 0.013 m and its overall
1.1 m show that bounce anchoring alone is insufficient with-
                                                                     position error falls from 0.146 m to 0.137 m.
out a learned depth prior. PhysLift also outperforms both Up-
lifting and TT4D on the real dataset, achieving lower Depth,
                                                                     4.6   Ablation: Event Source
Perp, and Reproj errors of 0.638 m, 0.031 m, and 2.8 px, re-
spectively.                                                          We compare BHNet with geometric event detection on the
   Overall, event-aware refinement improves image-space              trajectories predicted by Uplifting and TT4D. Table 3 reports
consistency while preserving metric depth accuracy, pre-             detection accuracy. Appendix C.3 measures how changing
venting the reconstructed trajectory from drifting along the         the event source affects reconstruction under a fixed ETR
viewing ray.                                                         configuration.
                                                                        Geometric bounce detection is already reliable, so the
4.5   Ablation: Refinement Mechanism                                 bounce-F1 gap is small, although BHNet still leads on both
                                                                     splits (0.977/0.996 against 0.972/0.993 for the best geometric
To isolate the contribution of event conditioning, we com-
                                                                     variant). BHNet’s decisive advantage is hit detection, where
pare ETR with geometric ODE fitting (Appendix F). Both
                                                                     it reaches 0.892 F1 on real data against 0.726/0.586 for the
methods use the same lifting backbone and gravity-and-drag
                                                                     geometric alternatives, with an order of magnitude fewer
model. The geometric baseline detects events from the raw
                                                                     false positives. It also degrades less across domains (hit F1
3D track and uses no ground anchors. Table 2 reports the
                                                                     drops by 0.071 from the synthetic to the real split, versus
results.
                                                                     0.234 for Uplifting-based geometric detection), because it
   On RTT, geometric ODE fitting increases transverse error          does not rely on clean extrema of the raw 3D track.
from 0.054 m to 0.082 m and reprojection error from 5.9 px
to 8.4 px. Errors in contact timing can shift the fit because
it lacks ground anchors. On STT, geometric fitting slightly                               5    Conclusion
reduces position and depth errors but increases transverse and       We present PhysLift, a framework that reconstructs 3D tennis
reprojection errors. ETR improves all four metrics on RTT.           ball trajectories from monocular video using detected tennis


                                                                 7
events and flight physics. Two components carry the method.          de Avila Belbute-Peres, F.; Smith, K. A.; Allen, K. R.; Tenen-
BHNet detects the bounces and racket hits that delimit free-           baum, J. B.; and Kolter, J. Z. 2018. End-to-End Differen-
flight intervals. ETR then refines the trajectory segment by           tiable Physics for Learning and Control. In Advances in
segment, balancing the detected events, the raw predicted              Neural Information Processing Systems (NeurIPS), 7178–
trajectory, the 2D reprojection error, and a gravity-and-drag          7189.
flight model.
   We also release two datasets: RTT, the first public tennis        Ertner, M. H.; Konglevoll, S. S.; Ibh, M.; and Graßhof, S.
dataset with per-frame 3D ball ground truth, and STT, a sim-           2024. SynthNet: Leveraging Synthetic Data for 3D Trajec-
ulated dataset of 30,000 rallies whose physics is calibrated           tory Estimation from Monocular Video. In Proceedings
to RTT. On both, PhysLift attains state-of-the-art accuracy,           of the 7th ACM International Workshop on Multimedia
with 0.641 m and 0.137 m mean position error respectively.             Content Analysis in Sports (MMSports), 51–58.

                  Acknowledgments                                    Farin, D.; Krabbe, S.; de With, P. H. N.; and Effelsberg,
                                                                       W. 2004. Robust Camera Calibration for Sport Videos
We thank our colleagues at Shenzhen Cedarobo Technology                Using Court Models. In Storage and Retrieval Methods
Co., Ltd. for their assistance with real-world data collection         and Applications for Multimedia 2004, volume 5307 of
and for helping coordinate computing resources for this work.          Proceedings of SPIE, 80–91.
We also thank the anonymous reviewers for their constructive
feedback.                                                            Giancola, S.; Amine, M.; Dghaily, T.; and Ghanem, B. 2018.
                                                                       SoccerNet: A Scalable Dataset for Action Spotting in Soc-
                       References                                      cer Videos. In IEEE/CVF Conference on Computer Vi-
Adams, R. P.; and MacKay, D. J. C. 2007. Bayesian Online               sion and Pattern Recognition Workshops (CVPRW), 1711–
  Changepoint Detection. arXiv:0710.3742.                              1721.
Calandre, J.; Péteri, R.; Mascarilla, L.; and Tremblais, B.          Gossard, T.; Krismer, J.; Ziegler, A.; Tebbe, J.; and Zell,
  2021. Extraction and Analysis of 3D Kinematic Param-                 A. 2024. Table Tennis Ball Spin Estimation with an
  eters of Table Tennis Ball from a Single Camera. In In-              Event Camera. In IEEE/CVF Conference on Computer Vi-
  ternational Conference on Pattern Recognition (ICPR),                sion and Pattern Recognition Workshops (CVPRW), 3347–
  9468–9475.                                                           3356.
Chen, H.-T.; Tien, M.-C.; Chen, Y.-W.; Tsai, W.-J.; and Lee,         Gossard, T.; Ziegler, A.; and Zell, A. 2025. TT3D: Ta-
  S.-Y. 2009. Physics-Based Ball Tracking and 3D Trajec-               ble Tennis 3D Reconstruction. In IEEE/CVF Conference
  tory Reconstruction with Applications to Shooting Loca-              on Computer Vision and Pattern Recognition Workshops
  tion Estimation in Basketball Video. Journal of Visual               (CVPRW), 5867–5877.
  Communication and Image Representation, 20(3): 204–
  216.                                                               Homayounfar, N.; Fidler, S.; and Urtasun, R. 2017. Sports
Chen, S.; Guo, H.; Zhu, S.; Zhang, F.; Huang, Z.; Feng, J.;            Field Localization via Deep Structured Models. In IEEE
  and Kang, B. 2025. Video Depth Anything: Consistent                  Conference on Computer Vision and Pattern Recognition
  Depth Estimation for Super-Long Videos. In IEEE/CVF                  (CVPR), 4012–4020.
  Conference on Computer Vision and Pattern Recognition
                                                                     Huang, Y.-C.; Liao, I.-N.; Chen, C.-H.; İk, T.-U.; and Peng,
  (CVPR), 22831–22840.
                                                                       W.-C. 2019. TrackNet: A Deep Learning Network for
Chen, Y.; Cai, S.; Wang, Y.; and Yan, J. 2021. Monocu-                 Tracking High-Speed and Tiny Objects in Sports Appli-
  lar Visual Analysis for Electronic Line Calling of Tennis            cations. arXiv:1907.03698.
  Games. In Image and Graphics (ICIG), volume 12888
  of Lecture Notes in Computer Science, 515–527. Cham:               Karhade, J.; Keetha, N.; Zhang, Y.; Gupta, T.; Sharma, A.;
  Springer.                                                            Scherer, S.; and Ramanan, D. 2025. Any4D: Unified Feed-
                                                                       Forward Metric 4D Reconstruction. arXiv:2512.10935.
Chen, Y.-J.; and Wang, Y.-S. 2023. TrackNetV3: Enhancing
  ShuttleCock Tracking with Augmentations and Trajectory             Kienzle, D.; Ludwig, K.; Lorenz, J.; Satoh, S.; and Lienhart,
  Rectification. In Proceedings of the 5th ACM Interna-                R. 2026. Uplifting Table Tennis: A Robust, Real-World
  tional Conference on Multimedia in Asia, MMAsia ’23,                 Application for 3D Trajectory and Spin Estimation. In
  1–7. New York, NY, USA: Association for Computing                    IEEE/CVF Winter Conference on Applications of Com-
  Machinery.                                                           puter Vision (WACV), 7440–7449.
Chingmu Vision. 2026. R Series Optical Motion Cap-
                                                                     Kienzle, D.; Schön, R.; Lienhart, R.; and Satoh, S. 2025. To-
  ture Camera (R1/R3). https://www.chingmu.com/product/
                                                                       wards Ball Spin and Trajectory Analysis in Table Tennis
  newsdetail_10740.html. Accessed 2026-07-27.
                                                                       Broadcast Videos via Physically Grounded Synthetic-to-
Cross, R.; and Lindsey, C. 2014. Measurements of Drag and              Real Transfer. In IEEE/CVF Conference on Computer Vi-
  Lift on Tennis Balls in Flight. Sports Engineering, 17(2):           sion and Pattern Recognition Workshops (CVPRW), 5888–
  89–96.                                                               5897.


                                                                 8
Killick, R.; Fearnhead, P.; and Eckley, I. A. 2012. Optimal         Todorov, E.; Erez, T.; and Tassa, Y. 2012. MuJoCo: A
  Detection of Changepoints With a Linear Computational               Physics Engine for Model-Based Control. In IEEE/RSJ
  Cost. Journal of the American Statistical Association,              International Conference on Intelligent Robots and Sys-
  107(500): 1590–1598.                                                tems (IROS), 5026–5033.
Law, H.; and Deng, J. 2018. CornerNet: Detecting Objects as         Triggs, B.; McLauchlan, P. F.; Hartley, R. I.; and Fitzgibbon,
  Paired Keypoints. In European Conference on Computer                A. W. 2000. Bundle Adjustment—A Modern Synthesis.
  Vision (ECCV), 734–750.                                             In Vision Algorithms: Theory and Practice, volume 1883
                                                                      of Lecture Notes in Computer Science, 298–372. Berlin,
Lin, T.; Zhao, X.; Su, H.; Wang, C.; and Yang, M. 2018.               Heidelberg: Springer.
  BSN: Boundary Sensitive Network for Temporal Action
  Proposal Generation. In European Conference on Com-               Vaswani, A.; Shazeer, N.; Parmar, N.; Uszkoreit, J.; Jones, L.;
  puter Vision (ECCV), 3–19.                                          Gomez, A. N.; Kaiser, Ł.; and Polosukhin, I. 2017. Atten-
                                                                      tion Is All You Need. In Advances in Neural Information
Nie, X.; Chen, S.; and Hamid, R. 2021. A Robust and                   Processing Systems (NeurIPS), 5998–6008.
  Efficient Framework for Sports-Field Registration. In
  IEEE/CVF Winter Conference on Applications of Com-                Voeikov, R.; Falaleev, N.; and Baikulov, R. 2020. TTNet:
  puter Vision (WACV), 1936–1944.                                     Real-Time Temporal and Spatial Video Analysis of Table
                                                                      Tennis. In IEEE/CVF Conference on Computer Vision and
Owens, N.; Harris, C.; and Stennett, C. 2003. Hawk-Eye                Pattern Recognition Workshops (CVPRW), 3866–3874.
 Tennis System. In International Conference on Visual
 Information Engineering (VIE 2003), 182–185. Guildford,            Xiao, Y.; Wang, J.; Xue, N.; Karaev, N.; Makarov, Y.; Kang,
 UK: IEE.                                                             B.; Zhu, X.; Bao, H.; Shen, Y.; and Zhou, X. 2025. Spa-
                                                                      tialTrackerV2: Advancing 3D Point Tracking with Explicit
Ponglertnapakorn, P.; and Suwajanakorn, S. 2025. Where Is             Camera Motion. In IEEE/CVF International Conference
  the Ball: 3D Ball Trajectory Estimation from 2D Monoc-              on Computer Vision (ICCV), 6726–6737.
  ular Tracking. In IEEE/CVF Conference on Computer Vi-
                                                                    Zhang, C.-L.; Wu, J.; and Li, Y. 2022. ActionFormer: Local-
  sion and Pattern Recognition Workshops (CVPRW), 6121–
                                                                      izing Moments of Actions with Transformers. In European
  6130.
                                                                      Conference on Computer Vision (ECCV), 492–510.
Pulli, K.; Baksheev, A.; Kornyakov, K.; and Eruhimov, V.            Zhang, K.; Guo, Y.; Han, J.; and Han, K. 2026. Learning
  2012. Real-Time Computer Vision with OpenCV. Com-                   What Rewards Cannot Teach: A Ball-Conditioned Motion
  munications of the ACM, 55(6): 61–69.                               Prior for Humanoid Racket Sports. arXiv:2612.08939.
Rahmanian, N.; Kienzle, D.; Gossard, T.; Kalaria, D.; Lien-
  hart, R.; and Sastry, S. 2026. TT4D: A Pipeline and
  Dataset for Table Tennis 4D Reconstruction from Monoc-
  ular Videos. arXiv:2605.01234.
Raissi, M.; Perdikaris, P.; and Karniadakis, G. E. 2019.
  Physics-Informed Neural Networks: A Deep Learning
  Framework for Solving Forward and Inverse Problems In-
  volving Nonlinear Partial Differential Equations. Journal
  of Computational Physics, 378: 686–707.
Ribnick, E.; Atev, S.; and Papanikolopoulos, N. P. 2009.
  Estimating 3D Positions and Velocities of Projectiles from
  Monocular Views. IEEE Transactions on Pattern Analysis
  and Machine Intelligence (TPAMI), 31(5): 938–944.
Shimada, S.; Golyanik, V.; Xu, W.; and Theobalt, C. 2020.
  PhysCap: Physically Plausible Monocular 3D Motion Cap-
  ture in Real Time. ACM Transactions on Graphics (TOG),
  39(6): 235:1–235:16.
Su, J.; Ahmed, M.; Lu, Y.; Pan, S.; Bo, W.; and Liu, Y. 2024.
  RoFormer: Enhanced Transformer with Rotary Position
  Embedding. Neurocomputing, 568: 127063.
Tobin, J.; Fong, R.; Ray, A.; Schneider, J.; Zaremba, W.; and
  Abbeel, P. 2017. Domain Randomization for Transfer-
  ring Deep Neural Networks from Simulation to the Real
  World. In IEEE/RSJ International Conference on Intelli-
  gent Robots and Systems (IROS), 23–30.


                                                                9
                                                Technical Appendix
In the Appendix, we provide the following:
 • Appendix A: supplementary details and visualizations of
   the court coordinate system and BHNet.
 • Appendix B: implementation details and physical scope
   of ETR.
 • Appendix C: additional experiments, including ETR com-
   ponent, coverage, event-source, and temporal-baseline
   ablations, along-ray depth parameterization, and general
   video-depth/4D comparisons.                                                        Top: Event-head architecture.
 • Appendix D: the RTT capture rig and ground-truth re-
   construction procedure.
 • Appendix E: the STT dataset generation protocol.
 • Appendix F: the geometric ODE fitting baseline.
 • Appendix G: implementation and training details.

A    Supplementary Details and Visualizations
       of the Court Coordinate System and
                     BHNet
The main paper defines the court-fixed coordinate system
and its use in calibration in Sections 3.1 and 3.2, and in-
troduces the BHNet outputs and supervision in Section 3.3.
This appendix adds two visualizations that make the cali-                   Bottom: Supervision targets and decoding pipeline.
bration geometry and BHNet’s architecture-to-segmentation
                                                                     Figure A2: BHNet event heads: architecture (top) and super-
pipeline explicit.
                                                                     vision/decoding pipeline (bottom).
   Figure A1 consolidates the court-fixed frame and the 13               The lower diagram is read from top to bottom along a
landmarks used for monocular calibration. The origin lies at         shared time axis. Blue marks bounces, orange marks racket
the court center on the playing surface; the +x-axis points          hits, and vertical guides align the same contacts across rows.
along the court length away from the camera-side baseline,           Row (a) compares the confidence traces with their Gaussian
the +z-axis points upward, and the +y-axis completes the             targets. Local peaks above the dashed threshold are retained
right-handed frame. The landmarks comprise four baseline             as candidate contacts. Row (b) shows the auxiliary target
corners, four service-box corners, two baseline center marks,        dq∗   = τiq,near − ti within the supervision window ±He .
                                                                       i
two net-post tops, and the net-center top. The camera glyph          Its value is positive before a contact, zero at the contact,
marks the monocular input side, and the vertical scale is            and negative afterward. Each diagonal covers one local con-
enlarged for clarity.                                                tact window. Row (c) places the decoded contacts on the
   Figure A2 shows how BHNet forms the event-delimited               ball-height trajectory. The blue marker is a court bounce,
flight segments used by ETR. The upper diagram contains              whereas the orange markers are racket hits that may occur
separate heads for bounces and racket hits. Both receive the         above the court. Together with the first and last visible frames,
shared lifting feature through a stop-gradient. Each predicts        these contacts divide the trajectory into four consecutive free-
a confidence score and a time-to-event value.                        flight segments s = 1, . . . , 4 for ETR (Algorithm B1). Thus,
                                                                     row (a) provides the candidate contacts, and row (c) shows
                                                                     the resulting segmentation. Row (b) provides temporal super-
                                                                     vision during training but does not determine the segment
                                                                     boundaries.
                                                                         Together, Figures A1 and A2 clarify two structures in
                                                                     the reconstruction pipeline: the court-fixed frame anchors
                                                                     monocular geometry, and BHNet provides the events that
                                                                     delimit ETR flight segments.

                                                                              B     ETR Implementation Details
                                                                     This appendix complements the ETR formulation in Sec-
Figure A1: Court-fixed coordinate frame and 13 landmarks             tion 3.4 with implementation details.
used for monocular camera calibration.                                  Throughout this appendix, what we call an operator is a


                                                                10
normalized residual vector constructed from the optimization             Algorithm B1 Event decoding and segment initialization for
variables and used in the least-squares objective.                       ETR.
  Because the residual operators below repeatedly stack                  Require: timestamps {ti }Ti=1 , visible-frame index set V, observed
vector-valued terms and use one-sided penalties, we restate                  pixels {upx   i }i∈V
two notational conventions used throughout this appendix.                Require: raw positions {p̂inet }Ti=1 , event logits {(ℓbi , ℓhi )}Ti=1 ,
Following the main text, col stacks its arguments into one                   camera (K, Rc , tc )
vector, and [a]+ = max(a, 0) denotes the positive part of a.             Ensure: retained bounce/hit frame-index sets Eb , Eh and associ-
                                                                             ated confidences
B.1    Event Decoding and Segment Initialization                         Ensure: S flight segments with boundaries {τs }S+1       s=1 and initial

Algorithm B1 decodes BHNet logits into retained                              states {y 0s }S s=1

confidence-tagged events and event-delimited flight seg-                     Decode and reconcile event candidates
                                                                          1: for q ∈ {b, h} do
ments. It then initializes their states from the visible-frame            2:      γiq ← sigmoid(ℓqi ) for every i ∈ V
observations, raw network trajectory, and camera calibration.             3:      Cq ← temporal local maxima with γiq ≥ 0.5
   At a retained bounce boundary, the knot position is ini-               4:      Eq ← greedy NMS of Cq by decreasing γiq               ▷ gap ≥ 3
tialized by intersecting the camera ray through its observed                 frames
pixel (upx    px
         b , vb ) with the ball-center contact plane:                     5: end for
                                                                          6: Eh ← {i ∈ Eh : γih ≥ 0.60, i ∈         / Eb }      ▷ bounce priority
                            zball − Cc,z                                     Form event-delimited segments
                 r b0 = C c +            d,
                                  dz                                      7: τfirst ← mini∈V ti ; τlast ← maxi∈V ti
                                                            (B1)          8: TE ← sort{ti : i ∈ Eb ∪ Eh , τfirst < ti < τlast }
                 C c = −R⊤
                         c tc ,                                           9: S ← |TE | + 1
                           −1 px px
                  d = R⊤
                       c K   [ub , vb , 1]⊤ .                            10: (τ1 , . . . , τS+1 ) ← (τfirst , TE , τlast )
                                                                         11: assign [τs , τs+1 ) to segment s; include τS+1 in segment S
Here C c is the camera center in world coordinates and d                     Initialize boundary knots
the ray direction; zball is the ball-center contact height rather        12: for s = 1 to S + 1 do
than the ground plane z = 0.                                             13:      inear
                                                                                   s       ← arg mini∈{1,...,T } |ti − τs |
   It is worth mentioning that the ray–plane intersection ini-           14:      if inear
                                                                                       s     ∈ Eb then
tializes but does not constrain a bounce knot; its contact               15:            r 0s ← ray–contact-plane intersection from upx        inear
                                                                                                                                               s
height enters optimization through the soft ground residual                  (Eq. B1)
in Eq. B4.                                                               16:      else
                                                                         17:            Ws ← {j ∈ {1, . . . , T } : |j − inear
                                                                                                                            s  | ≤ 2}
                                                                         18:            r 0s ← medianj∈Ws p̂jnet               ▷ componentwise
B.2    Observation and Contact Operators                                 19:      end if
Observation operator. The purpose of the observation op-                 20: end for
erator is to keep the optimized trajectory’s reprojection close              Initialize segment states (gravity-only)
to the observed 2D track while preventing its along-ray depth            21: g0 ← 9.81 m s−2
from deviating excessively from that of the raw network tra-             22: for s = 1 to S do
jectory. To this end, it combines pixel reprojection with an             23:      ∆ts ← max(τs+1 − τs , 0.01 s); ∆r s ← r 0s+1 − r 0s
along-ray prior.                                                         24:      v 0s,xy ← ∆r s,xy /∆ts ; vs,z  0
                                                                                                                      ← (∆rs,z + 21 g0 ∆t2s )/∆ts
                                                                                               0 ⊤    0 ⊤ ⊤
   Here upx
                                                                                     0
           i denotes the observed 2D ball position in pixel
                                                                         25:      y s ← [(r s ) , (v s ) ]
coordinates. The observation operator produces the follow-               26: end for
ing residual vector:
                           Π(r(ti )) − upx
                        (︃                        )︃
                                                                         the weight of the along-ray prior for segments whose raw
        ρobs = coli∈V                    i
                                           , eray
                                              i      ,
                                 σpx                                     trajectories have large median 2D reprojection errors. Since
                                                                         σdepth,s normalizes eray    in Eq. B2, a larger value weakens
      λi (p) = ⟨p − C c , dnet
                           i ⟩,
                                                                                                 i
                                                                         this prior. We therefore increase σdepth,s with the segment-
                 λi (r(ti )) − λi (p̂inet )                 (B2)         wise median 2D reprojection error. For segment s, let rspx
        eray
         i   =                              ,                            be the median 2D reprojection error of the raw network
                       σdepth,s(i)
                                                                         trajectory over its visible frames. We define
                   p̂inet − C c
        dnet                                                                                                  rspx − 12
                                                                                                  {︃       [︃           ]︃}︃
         i   =                    .
                 ∥p̂inet − C c ∥2                                                     ηs = min 1, max 0,                     ,
                                                                                                                  12              (B3)
Here dnet
       i   points from the camera center to the network pre-                    σdepth,s = (0.30 + 1.20ηs ) m.
          net
diction p̂i (Eq. 2), and λi gives the corresponding along-
                                                                         Under this schedule, σdepth,s equals 0.30 m when rspx ≤ 12
ray coordinate. Reprojection aligns the rollout with the ob-
                                                                         pixels, grows linearly to 1.50 m as rspx reaches 24 pixels, and
served pixels, while eray
                       i   anchors only its weakly observed
                                                                         remains saturated thereafter.
depth coordinate to the network prediction.
   The two normalization scales, σpx and σdepth,s , in Eq. B2            Contact operator. The purpose of the contact operator is
are set differently. The pixel scale σpx is fixed at 3 pixels.           to maintain position continuity between adjacent flight seg-
The purpose of adapting the depth scale σdepth,s is to reduce            ments while imposing bounce-specific physics at retained


                                                                    11
interior bounces. To this end, it combines boundary po-                       σ = 0.05 m. Thus, only constraint violations contribute
sition continuity with bounce contact and velocity-change                     nonzero residuals. The final block instead encodes the Gaus-
constraints.                                                                  sian drag prior. Stacking these five blocks gives the validity
   Here Sb◦ ⊆ {2, . . . , S} indexes the starts of segments fol-              operator:
lowing retained interior bounces. We write v −         s = v s−1 (τs )
                                                                                                       (︂
and v +s =   v s for  the  velocities   immediately    before and af-                      ρvalid = col ρflight , ρspeed , ρstart ,
ter boundary s. The contact operator produces the following                                                                  )︂        (B6)
residual vector:                                                                                                ρhit , ρdrag .
                     (︄ {︃                    }︃S               )︄
                           r s−1 (τs ) − r s                                  Flight support. The first block in Eq. B6, ρflight , ap-
    ρcontact = col                                  , {bs }s∈S ◦ ,            plies at every visible rollout sample and segment end-
                                 σcont          s=2
                                                              b
                                                                              point. It concatenates the height violation [0.033 m −
                        rs,z − zball
                 ⎡                          ⎤
                                                                              rs,z (t)]+ /0.05 m and the court-length extent violation
                 ⎢         σg (γsb )        ⎥                                 [|rs,x (t)| − 16.5 m]+ /1.0 m.
                 ⎢ ws (v s,xy − v −
                 ⎢ b +
                                     s,xy ) ⎥
                                            ⎥
         bs = ⎢  ⎢                          ⎥ , s ∈ Sb◦ .                     Segment-start and hit support. The second block in
                 ⎢ b + σxy
                                            ⎥                                 Eq. B6, ρspeed , concatenates [∥v s ∥2 − 60 m s−1 ]+ /2 m s−1
                                      −
                                            ⎥
                 ⎣ ws (vs,z + ez vs,z ) ⎦                                     over s = 1, . . . , S. Let Sh index retained hit starts. Be-
                            σz                                                cause bounce boundaries take priority, Snb = {1} ∪ Sh
                                                          (B4)                indexes all non-bounce starts. The third block is ρstart =
The first block enforces position continuity at every inte-                   cols∈Snb ρstart
                                                                                         s    , where
rior boundary. For a retained bounce, the three entries of bs                                   ⎛ [|r | − 13.5 m] [|r | − 6.0 m] ⎞
                                                                                                     s,x           +     s,y          +
respectively impose ball-center contact height, horizontal-                                                          ,                   ,
velocity preservation, and vertical-velocity reversal with                    ρsstart     h
                                                                                      = ws col⎝          0.5 m               0.5 m
                                                                                                                                           ⎠.
                                                                                                ⎜                                          ⎟
restitution. In contrast, a hit contributes only continuity be-                                   [0.05 m − rs,z ]+ + [rs,z − 8 m]+
cause a racket stroke may change velocity discontinuously.                                                      0.2 m
   In Eq. B4, the position-continuity term is normalized by                                               √︁                            (B7)
σcont = 0.06 m. The first entry of bs , which measures the                    At a retained hit, wsh = max(γsh , 0.1); the first segment
ball-center contact-height error, uses zball = 0.033 m. Its                   start uses wsh = 1. The fourth block, ρhit , concatenates over
scale σg (γsb ) is determined by bounce confidence as follows:                s ∈ Sh the stroke-height violations [0.35 m − rs,z ]+ /0.01 m
                        ⎧                                                     and [rs,z − 3.0 m]+ /0.30 m.
                        ⎨0.02 m, γ > 0.9,
                                                                              Drag prior. The final block in Eq. B6 is the scalar drag
             σg (γ) = 0.03 m, 0.7 < γ ≤ 0.9,              (B5)
                                                                              prior ρdrag = (kd − kd0 )/σkd . It uses kd0 = 0.021 m−1 and
                          0.05 m, γ ≤ 0.7.
                        ⎩
                                                                              σkd = 0.005 m−1 , and kd is initialized at kd0 . The optimizer
In Eq. B4, the second and third entries of bs are the                         may propose any value of kd . Before integrating the trajectory
horizontal- and vertical-velocity  terms, respectively. Both                  to compute the residuals, the proposed value is limited to
are weighted by wsb =
                            √︁
                               max(γsb , 0.1). The horizontal                 [0.012, 0.035] m−1 . Together, the five blocks in Eq. B6 enter
                                                                              ETR through ∥ρvalid (x)∥22 in Eq. 11.
term is normalized by σxy = 1.0 m s−1 , whereas the ver-
tical term uses restitution ez = 0.80 and is normalized by                    Physical scope and omitted effects. Omitting the Magnus
σz = 4.0 m s−1 . Lower confidence can therefore enlarge the                   force in ETR does not imply that spin is physically negligi-
contact-height scale and reduce the shared velocity weight,                   ble. STT simulates spin-dependent Magnus dynamics (Ap-
weakening the bounce-specific residuals while leaving posi-                   pendix E), so the learned lifting prior is trained on spin-
tion continuity unchanged.                                                    affected trajectories. However, monocular 2D tracks only
                                                                              weakly constrain spin rate, and incorporating estimated spin
B.3    Validity Operator and Drag Prior                                       into Magnus-based refinement degraded trajectory accuracy
The purpose of the validity operator is to penalize physically                in our experiments. ETR therefore adopts a reduced gravity–
implausible trajectories while regularizing the shared drag                   drag flight model to avoid integrating systematic errors from
coefficient. Unlike the observation and contact operators, it                 poorly constrained spin estimates. In addition, ETR models
contains no measurement terms. To this end, it combines one-                  free-flight segments delimited by court bounces and racket
sided penalties on flight samples, segment speeds, segment                    hits; collisions with the net or players require dedicated con-
starts, and hit heights with a Gaussian drag prior.                           tact models and lie outside the currently validated scope.
   For clarity, r s (t) = (rs,x (t), rs,y (t), rs,z (t))⊤ denotes the
3D position at time t in segment s. When the time argument                    B.4    Applicability Guards
is omitted, r s = (rs,x , rs,y , rs,z )⊤ denotes the position at              The purpose of the applicability guards is to require a metric
the segment start time τs .                                                   ground anchor and prevent the optimized trajectory from
   Each one-sided physical constraint in the first four blocks                deviating excessively from the raw network trajectory. To
below has the form [g(x)]+ /σ, where g(x) ≤ 0 means                           this end, a pre-fit guard checks for a retained interior bounce,
that the constraint is satisfied. For example, the flight-height              while a post-fit guard checks the median along-ray change
coordinate of ρflight uses g(x) = 0.033 m − rs,z (t) and                      introduced by optimization.


                                                                         12
   Let Eb◦ denote the retained interior bounces. When Eb◦ =                                           Pos Depth Perp Reproj
∅, the pre-fit guard returns the raw network trajectory be-                   Configuration          (m) ↓ (m) ↓ (m) ↓ (px) ↓
cause no metric ground anchor is available. If this guard                     Synthetic tennis dataset
passes, ETR performs the optimization. The resulting trajec-                  P-full (reference)    0.137      0.135   0.013   1.3
                                                      ETR
tory, evaluated at the input timestamps, is denoted p̂1:T  . To                 σpx = 1             0.172      0.170   0.012   1.3
decide whether to accept this candidate, the post-fit guard                     σpx = 8             0.131      0.126   0.016   1.7
measures its median along-ray difference from the raw net-                      σdepth = 0.15 m 0.130          0.126   0.014   1.5
work trajectory:                                                                σdepth = 1.00 m 0.178          0.176   0.013   1.4
                         ⃓                       ⃓                              σcont = 0.02 m 0.137           0.133   0.015   1.6
                                                                                σcont = 0.20 m 0.131           0.129   0.013   1.4
       ∆ray = median ⃓λi (p̂iETR ) − λi (p̂inet )⃓ ,      (B8)
                         ⃓                       ⃓
                  i∈V
                                                                              Real tennis dataset
Here λi is defined in Eq. B2, and δray is the post-fit accep-                 P-full (reference)     0.641     0.638   0.031   2.8
tance threshold. The two guards then select                                     σpx = 1              0.651     0.648   0.025   2.5
                                                                                σpx = 8              0.651     0.647   0.034   3.5
             {︃ ETR
               p̂1:T , Eb◦ ̸= ∅ and ∆ray ≤ δray ,                               σdepth = 0.15 m      0.652     0.648   0.028   2.9
     p̂1:T =     net                                     (B9)                   σdepth = 1.00 m      0.648     0.645   0.026   2.6
               p̂1:T ,  otherwise,                                              σcont = 0.02 m       0.640     0.637   0.031   3.2
                                                                                σcont = 0.20 m       0.649     0.647   0.026   2.7
with δray = 1 m in every experiment. Empirical acceptance
and fallback rates for both guards across the real and synthetic
splits are reported in Appendix C.2 (Table C3); all fallback            Table C1: Sensitivity analysis of the principal ETR residual
segments remain in the reported metrics.                                scales.

Runtime. On one thread of an AMD EPYC 7763 CPU,
the complete ETR optimization takes 2.05 s per multi-rally              1.00 m weakens the depth prior and raises synthetic Depth to
trajectory on average.                                                  0.176 m. Varying σcont from 0.02 m to 0.20 m changes Pos
                                                                        by at most 0.006 m on synthetic data and 0.008 m on real
            C     Additional Experiments                                data. Overall, the three residual scales affect different error
Sections 3.3 and 3.4 present BHNet and ETR in their fi-                 components, and no single setting consistently improves all
nal configurations and state the main design choices used               metrics across both datasets.
in our experiments. This appendix provides supporting ev-
idence through: (1) a sensitivity analysis of the principal             C.2    ETR Component Ablation, Coverage, and
ETR residual scales; (2) ETR component ablations, guard                        Uncertainty
acceptance statistics, paired bootstrap uncertainty, and down-
                                                                        Component ablation. Because the main comparison in
stream physical errors; (3) a controlled comparison of event
                                                                        Table 2 replaces the entire ETR pipeline with geometric
sources under fixed ETR; (4) BHNet training, supervision,
                                                                        ODE fitting, we further isolate three individual ETR mecha-
and temporal-detection baseline comparisons; (5) an alter-
                                                                        nisms: bounce ground anchoring, the learned along-ray depth
native along-ray depth parameterization (RayCourt); and
                                                                        prior, and the applicability guards. Starting from the full ETR
(6) comparisons with general-purpose video depth and 4D
                                                                        configuration (reported in Table 1), we disable one mecha-
tracking methods.
                                                                        nism at a time while holding the network predictions, event
   All dataset construction details, the geometric ODE fitting
                                                                        detections, and remaining ETR settings fixed. Table C2 sum-
baseline, and the implementation and training configurations
                                                                        marizes the results on both evaluation splits.
used in these experiments are documented in Appendices D–
E, F, and G, respectively.
                                                                                                       Pos Depth Perp Reproj
C.1    Sensitivity to Principal ETR Residual Scales                           Configuration           (m) ↓ (m) ↓ (m) ↓ (px) ↓
Table C1 reports a sensitivity analysis of the three principal                Synthetic tennis dataset
scales that balance image alignment, depth anchoring, and                     Full ETR (Table 1) 0.137         0.135   0.013   1.3
cross-segment continuity: σpx , the base σdepth , and σcont .                   w/o bounce anchor 0.135        0.132   0.013   1.4
Starting from P-full, the reference configuration used in all                   w/o depth prior        0.379   0.375   0.017   1.9
other ETR experiments, we perturb one scale at a time over                      w/o guards             0.134   0.131   0.013   1.4
a broad range. P-full sets σpx = 3, a base σdepth = 0.30 m                    Real tennis dataset
for the adaptive rule, and σcont = 0.06 m, while keeping the                  Full ETR (Table 1)      0.641    0.638   0.031   2.8
shared drag variable free under the prior 0.021 ± 0.005 m−1                     w/o bounce anchor     0.696    0.693   0.028   2.8
(Appendix B).                                                                   w/o depth prior       0.868    0.864   0.030   3.2
                                                                                w/o guards            0.687    0.683   0.028   2.9
   The sweep exposes the expected trade-off between im-
age agreement and depth anchoring. Reducing σpx from
3 to 1 lowers real-split Perp from 0.031 m to 0.025 m and               Table C2: Single-component ablation of ETR. Full ETR
Reproj from 2.8 to 2.5 pixels, but raises synthetic Depth               matches Table 1; each remaining row removes one mech-
from 0.135 m to 0.170 m. Increasing the base σdepth to                  anism from the refinement pipeline.


                                                                   13
   Removing the along-ray depth prior causes the largest                C.3      Controlled Comparison of Event Sources
degradation on both splits, raising Pos from 0.641 m to                          under Fixed ETR
0.868 m on real data and from 0.137 m to 0.379 m on syn-
thetic data; without a learned depth prior, the optimizer drifts        Table 3 evaluates event detection quality in isolation, whereas
along the weakly observable viewing ray. Removing the                   Table 2 varies both the event source and the refinement for-
bounce anchor or applicability guards causes slight differ-             mulation. To isolate how event quality affects final 3D recon-
ences on synthetic rallies, where raw lifting errors are already        struction, we fix the released lifting checkpoint, cached raw
small, but degrades real-data Pos to 0.696 m and 0.687 m, re-           trajectories, ETR objective, dynamics, optimization budget
spectively, confirming their value under real-world noise and           (bounce-required crops, minimum crop length 20, sequence
domain shift.                                                           length 250, max_nfev = 300), and applicability guards, and
                                                                        replace only the bounce/hit event source among: (i) geo-
Applicability guard coverage. Table C3 reports how fre-                 metric event detection from raw 3D extrema (Appendix F),
quently ETR passes both applicability guards (Appendix B.4)             (ii) BHNet predictions, and (iii) ground-truth event times-
versus falling back to the raw lifting trajectory. ETR is ac-           tamps (GT oracle). The GT oracle supplies event times only
cepted on 54/56 real segments (96.43%) and 298/300 syn-                 and never exposes 3D ground-truth positions to the opti-
thetic segments (99.33%), for an overall acceptance rate of             mizer. All variants run with zero solver failures and keep all
98.88%. On real data, one fallback is triggered by the ab-              fallback segments in the evaluation denominator. Because
sence of a retained interior bounce and one by an excessive             this controlled study uses its own frozen ablation protocol
median along-ray shift (∆ray > 1 m); on synthetic data, both            (giving synthetic BHNet Depth 0.131 m versus 0.135 m in
fallbacks occur due to lacking a usable interior bounce. All            Table 1), all paired differences are computed strictly within
segments, including fallbacks, are retained in the denomina-            this controlled comparison.
tor of every metric reported in the paper.
                                                                                               Pos Depth Perp Reproj D-P95
                  Accepted   Fallback No bounce Depth shift                   Event source    (m) ↓ (m) ↓ (m) ↓ (px) ↓ (m) ↓
   Split   Segs     (%)        (%)       (%)       (%)
                                                                              Real tennis dataset (56 segments)
   Real   56 54 (96.43) 2 (3.57)       1 (1.79)    1 (1.79)                   Geometry        0.670 0.662 0.041    4.16    1.300
   Synth 300 298 (99.33) 2 (0.67)      2 (0.67)    0 (0.00)                   BHNet (ours) 0.641 0.638 0.027       2.80    1.299
   Total   356 352 (98.88) 4 (1.12)    3 (0.84)    1 (0.28)                   GT oracle       0.626 0.623 0.026    2.74    1.277
                                                                              Synthetic tennis dataset (300 segments)
Table C3: ETR applicability-guard acceptance and fallback                     Geometry         0.134 0.131 0.014 1.46      0.325
rates. Fallback segments keep the raw lifting output and re-                  BHNet (ours) 0.134 0.131 0.013 1.45          0.325
main included in all reported metrics.                                        GT oracle        0.129 0.126 0.013 1.36      0.318

                                                                        Table C4: Controlled comparison of event sources under
Paired bootstrap uncertainty and synthetic depth trade-                 identical raw lifting outputs, ETR objective, budget, and
off. To quantify the statistical uncertainty of ETR’s real-             guards. D-P95 denotes the 95th percentile of segment-level
data gains over the raw lifting backbone, we perform 2,000              Depth error. GT oracle provides only event timestamps.
paired rally-segment bootstrap resamples over the 56 real
segments. ETR lowers real Pos by a mean of 3.40 cm (95%
CI [1.88, 4.99] cm) and real Depth by 2.82 cm (95% CI
[1.30, 4.40] cm), with both confidence intervals strictly ex-           Metric       Geom → BHNet [95% CI] BHNet → GT [95% CI]
cluding zero. These intervals characterize sampling uncer-              Real tennis dataset
tainty in the mean reduction across rally segments rather than          Pos (cm)          2.84 [0.31, 6.10]        1.49 [0.26, 2.99]
per-rally predictive intervals; the current model does not out-         Depth (cm)        2.33 [0.29, 4.81]        1.47 [0.24, 2.97]
put per-rally predictive variance. On synthetic rallies, where          Perp (cm)         1.38 [0.05, 3.50]       0.13 [−0.05, 0.34]
raw lifting Depth is already low (0.132 m), ETR balances                Reproj (px)       1.35 [0.11, 3.39]       0.06 [−0.12, 0.27]
depth anchoring against image consistency and physical con-             Synthetic tennis dataset
straints: Depth increases slightly by 3 mm (to 0.135 m), while          Pos (cm)          0.07 [−0.08, 0.23]       0.49 [0.33, 0.67]
Perp drops by 62% (0.034 to 0.013 m) and Reproj by 64%                  Depth (cm)        0.07 [−0.08, 0.22]       0.47 [0.30, 0.66]
(3.6 to 1.3 px), reducing overall Pos from 0.146 m to 0.137 m.          Perp (cm)         0.00 [−0.02, 0.03]       0.09 [0.06, 0.12]
                                                                        Reproj (px)       0.00 [−0.03, 0.03]       0.09 [0.07, 0.12]
Downstream landing and speed accuracy. Because
bounce anchoring directly constrains the 3D position at court
contact, PhysLift’s landing accuracy is substantially tighter           Table C5: Paired error reductions (positive = improvement)
than its trajectory-averaged Pos error: mean landing xy er-             and 95% CIs from 2,000 segment-level bootstrap resamples
ror is 14.6 cm on real and 6.4 cm on synthetic rallies (median          computed on unrounded errors within Table C4.
8.9 cm and 4.9 cm), and ball speed MAE is 1.61 m s−1 on real
and 0.57 m s−1 on synthetic rallies. Achieving millimeter-                Tables C4 and C5 show that on real data, replacing geo-
level precision required for automated line calling remains             metric events with BHNet under identical ETR reduces Pos
an open direction for future work.                                      by 2.84 cm, Depth by 2.33 cm, Perp by 1.38 cm, and Reproj


                                                                   14
by 1.35 px, with all four 95% CIs strictly excluding zero. Re-           improvements in event F1 and trajectory errors show that
placing BHNet with GT timestamps yields a further 1.49 cm                stronger event supervision also benefits ETR.
Pos and 1.47 cm Depth gain, while the additional Perp and
Reproj CIs cross zero. On synthetic data, geometric detection            TTE-only full-sequence supervision. In H2, TTE is ap-
is already strong on clean raw tracks (Table 3), so Geometry             plied as an auxiliary dense supervision target within a lo-
and BHNet are statistically indistinguishable (all four CIs              cal ±0.30 s neighborhood of each contact, while event de-
cross zero), whereas GT timestamps yield small but con-                  coding uses only the Gaussian heatmap peaks. To verify
sistent improvements across all four metrics. Note that GT               whether TTE alone suffices without Gaussian heatmap su-
oracle isolates only event-timing error rather than giving a             pervision, we trained a separate TTE-only head with su-
theoretical lower bound on 3D accuracy, as lifting-prior, 2D-            pervision over the full sequence. On the real split, TTE-only
tracking, dynamics, and optimization errors remain; more-                reaches only 0.676 Bounce F1 and 0.503 Hit F1, substantially
over, because real hit labels use heuristic manual refinement,           below Gaussian-only (H1: 0.947/0.862) and Gaussian+TTE
synthetic data provides the cleaner oracle reference.                    (H2: 0.977/0.892). This confirms that TTE is ineffective as a
                                                                         standalone event detector, whereas combining it with Gaus-
C.4    BHNet Optimization, Supervision, and                              sian targets supplies complementary directional temporal su-
                                                                         pervision that sharpens heatmap localization for both event
       Temporal Detection Baselines
                                                                         types.
Table C6 evaluates two BHNet design choices on the real
tennis dataset. The upper block compares three optimization              Comparison with temporal localization and change-point
schemes using event F1 and raw-network trajectory errors                 baselines. To situate BHNet relative to broader temporal
before ETR: Joint single-stage jointly optimizes the lifting             event detection methods, we compare against two supervised
network and BHNet with event gradients. Read-only joint                  temporal action localization architectures—the boundary-
trains them concurrently but blocks event gradients at the               sensitive temporal evaluation module BSN-TEM (Lin et al.
lifting features using the stop-gradient of Eq. 3. Two-stage             2018) and a point-adapted ActionFormer-point (Zhang,
(ours) first trains the lifting network and then freezes it while        Wu, and Li 2022)—as well as two classical unsupervised
training BHNet.                                                          change-point detectors, BOCPD (Adams and MacKay 2007)
   The lower block compares three supervision targets with a             and PELT (Killick, Fearnhead, and Eckley 2012). BHNet,
fixed lifting network. It reports event F1 and post-ETR trajec-          BSN-TEM, and ActionFormer-point receive the exact same
tory errors: H0 uses a one-hot heatmap, H1 replaces it with              input features and STT training split, and all methods are
a Gaussian heatmap, and H2 further adds TTE supervision.                 evaluated at the same 50 ms matching tolerance. Table C7
                                                                         summarizes the results, using the Table 3 scores for BHNet.
                     B-F1 H-F1 Pos Depth Perp Reproj
 Variant              ↑    ↑   (m) ↓ (m) ↓ (m) ↓ (px) ↓                                           Head    Real F1 ↑   Synth F1 ↑
 Training scheme (raw network, before ETR)                                   Method              params B-F1 H-F1 B-F1 H-F1
 Two-stage (ours) 0.977 0.892 0.675 0.666 0.054           5.9                BOCPD                — 0.178 0.289 0.379 0.587
 Joint single-stage 0.940 0.836 0.766 0.754 0.076         8.3                PELT                 — 0.129 0.329 0.417 0.685
 Read-only joint    0.957 0.815 0.797 0.784 0.077         8.2                ActionFormer-point 563K 0.989 0.825 0.877 0.876
 Head supervision (after ETR)                                                BSN-TEM            297K 0.978 0.871 0.989 0.975
 H0 (one-hot)       0.905 0.784 0.912 0.885 0.112         11.7               BHNet (ours)       20.8K 0.977 0.892 0.996 0.963
 H1 (+ Gaussian) 0.947 0.862 0.744 0.736 0.048             4.6
 H2 (+ TTE, ours) 0.977 0.892 0.641 0.638 0.031            2.8           Table C7: Comparison of BHNet with temporal localization
                                                                         and change-point detection baselines at 50 ms tolerance. Su-
Table C6: Ablations of BHNet optimization and supervision                pervised methods share identical inputs and STT training
on the real tennis dataset. B-F1 and H-F1 denote bounce and              data; BHNet scores match Table 3.
hit F1, respectively.
                                                                            Unsupervised change-point detectors (BOCPD and PELT)
    For the optimization scheme, Two-stage performs best on              perform poorly because they lack contact-type semantics and
every upper-block metric. B-F1 and H-F1 reach 0.977 and                  cannot reliably separate noisy 2D tracking jitter or smooth
0.892, while Pos and Reproj decrease to 0.675 m and 5.9                  ballistic curvature from true bounces and hits. Among su-
pixels. Read-only joint remains below Two-stage even though              pervised detectors, BHNet achieves the highest real Hit F1
it blocks event gradients from the lifting network. Thus, stop-          (0.892) and synthetic Bounce F1 (0.996), while remain-
gradient alone does not reproduce the benefit of separating              ing competitive on real Bounce F1 (0.977 vs. 0.989 for
the two training stages.                                                 ActionFormer-point and 0.978 for BSN-TEM) and synthetic
    For target supervision, replacing the one-hot target with            Hit F1 (0.963 vs. 0.975 for BSN-TEM). Crucially, BHNet
the Gaussian heatmap provides the larger improvement. From               achieves this accuracy with only 20.8 K head parameters,
H0 to H1, B-F1 rises from 0.905 to 0.947, H-F1 rises from                compared with 297 K for BSN-TEM (14.3×) and 563 K for
0.784 to 0.862, and Pos decreases from 0.912 m to 0.744 m.               ActionFormer-point (27.1×). We also note that BHNet dif-
Adding TTE in H2 further raises B-F1 and H-F1 to 0.977                   fers in task formulation from time-series anomaly detection:
and 0.892 and lowers Pos to 0.641 m. Overall, the aligned                bounces and racket hits are physically defined, recurring


                                                                    15
events of nominal rally play predicted with supervised class-          static, effectively blending into the background surface be-
specific labels rather than departures from normal patterns.           hind the ball. SpatialTrackerV2 struggles to track the small,
                                                                       motion-blurred ball persistently; even when supplied with
C.5     Alternative Output Parameterization:                           TrackNetV3 2D trajectories for depth back-projection, the
        Along-Ray Depth Prediction                                     recovered 3D paths fail to exhibit coherent ballistic trajec-
Given calibrated camera parameters and a 2D ball detection,            tories. These failures reflect a domain mismatch: general
the viewing ray at each frame is geometrically determined,             video depth and 4D tracking models are trained predomi-
leaving only a single scalar depth unknown. Following ray-             nantly on large-scale scenes and foreground objects rather
constrained formulations such as Where Is the Ball (Pon-               than tiny, high-speed projectiles occupying only a few pix-
glertnapakorn and Suwajanakorn 2025), we tested a depth-               els per frame, motivating our specialized lifting and event-
only lifting variant (RayCourt) that predicts a single scalar          conditioned physical refinement pipeline.
along-ray height/depth coordinate per frame and analytically              Overall, these additional experiments show that ETR’s
unprojects the 3D ball position onto the observed camera ray.          depth prior, bounce anchors, applicability guards, and BH-
Table C8 compares RayCourt with full PhysLift on the real              Net event predictions each contribute measurably on real ral-
tennis dataset.                                                        lies, that BHNet matches heavier temporal detectors with a
                                                                       fraction of the parameters, and that full 3D lifting with event-
                             Pos Depth Perp Reproj                     conditioned refinement outperforms both ray-constrained
      Parameterization      (m) ↓ (m) ↓ (m) ↓ (px) ↓                   depth prediction and off-the-shelf general-purpose 4D/depth
                                                                       models.
      RayCourt (depth-only) 1.013 0.995 0.086        9.2
      PhysLift (ours)       0.641 0.638 0.031        2.8
                                                                              D     Capture Rig and Ground-Truth
Table C8: Comparison between along-ray depth-only param-                                   Reconstruction
eterization (RayCourt) and full 3D coordinate lifting with             Section 4.2 introduces RTT and summarizes how its 3D
ETR (PhysLift) on the real tennis dataset.                             ground truth is obtained from four synchronized cameras.
                                                                       This appendix provides the corresponding details of the cap-
   Although restricting prediction to a scalar along the view-         ture rig, camera calibration, 2D ball tracking, and multi-view
ing ray reduces the output dimension from three to one and             triangulation.
guarantees exact reprojection under noiseless observations,
real 2D ball detections and camera calibrations contain noise.         Capture setup and coordinate frame. The rallies are
Treating the observed ray as a hard constraint prevents the            recorded on a full-size indoor court surrounded by a frame
temporal network from jointly denoising transverse local-              carrying one camera at each of its four corners. All four
ization errors across frames and amplifies small height or             cameras stand outside the playing area and face inward, pro-
depth residuals along long, grazing viewing rays. Predicting           viding overlapping coverage across the complete court. Ta-
unconstrained 3D coordinates preserves temporal modeling               ble D1 gives their positions in the court-fixed frame defined
flexibility in the lifting backbone, allowing ETR to explicitly        in Fig. A1. Figures D1 and D2 show the capture geometry
balance 2D reprojection against the learned depth prior and            and the four camera views, respectively.
bounce anchors.

C.6     Comparison with General-Purpose Video
        Depth and 4D Tracking Methods
To test whether general-purpose monocular video depth or
4D point-tracking foundation models can serve as 3D trajec-
tory priors for tennis balls, we evaluated three recent meth-
ods on real tennis rallies: Video Depth Anything (Chen
et al. 2025), Any4D (Karhade et al. 2025), and Spatial-
TrackerV2 (Xiao et al. 2025). For Video Depth Anything
and Any4D, we estimate dense scene depth / metric 4D ge-
ometry from the monocular video and sample the predicted
depth along the TrackNetV3 (Chen and Wang 2023) 2D ball                Figure D1: Capture-rig geometry at the measured camera
detections to back-project 3D ball coordinates. For Spatial-           positions in Table D1. The four viewing rays are used to
TrackerV2, we tested both native 3D point tracking initialized         reconstruct the ball center p̂t .
on the ball and an assisted setup that feeds TrackNetV3 2D
tracks as pixel queries for 3D depth back-projection.
   In all three cases, mean 3D position error exceeds 2 m              Hardware and calibration. The four units are Chingmu
on real tennis rallies, compared with 0.641 m for PhysLift.            R3 optical motion-capture cameras (Chingmu Vision 2026),
While Video Depth Anything and Any4D recover glob-                     hardware-synchronized to capture frames simultaneously at
ally coherent court geometry, the depth values sampled on              50 fps. The four cameras carry the same lens and calibrate to
the tiny, fast-moving tennis ball remain unstable or nearly            nearly the same intrinsics: focal lengths of 1748 to 1751


                                                                  16
                                                                                                 Position (m)
                                                                                Camera           x         y       z   Corner
                                                                                A          −19.91     −8.93     9.39     SE
                                                                                B           18.20      8.74     8.97     NW
                                                                                C          −18.92      9.11     9.91     SW
                                                                                D           18.17     −8.97     9.27     NE

                                                                       Table D1: Camera positions of the capture rig in the court-
        (a) Camera A                     (b) Camera B
                                                                       centered frame. The x, y, and z coordinates follow the court-
                                                                       length, court-width, and vertical axes, respectively; the last
                                                                       column identifies the hall corner.


                                                                       Track filtering and segmentation. We retain only frames
                                                                       with detections in all four views and a reprojection error of
                                                                       at most 5 px. Frames must also have a median 3D speed of
                                                                       at least 3 m s−1 within a five-frame window. Tracks are split
        (c) Camera C                     (d) Camera D                  at gaps longer than five frames. Segments shorter than 0.3 s
                                                                       are discarded, and each retained segment is further divided
Figure D2: Views from the four rig cameras: (a) Camera A               into non-overlapping windows of at most 3.0 s.
(SE), (b) Camera B (NW), (c) Camera C (SW), and (d) Cam-
era D (NE).
                                                                              E     STT Dataset Generation Details
                                                                       Section 4.2 introduces STT and summarizes its RTT-
pixels and a first radial distortion coefficient k1 between            calibrated simulation and dataset composition. This appendix
−0.198 and −0.164. The cameras operate at a resolution                 provides the complete trajectory-generation and dataset-
of 2048 × 1544 pixels with a horizontal field of view of               construction procedure.
approximately 60°.
2D ball tracking. The ball is detected independently in                RTT-based physical calibration. We estimate aerody-
each of the four synchronized views using TrackNetV3 (Chen             namic drag, spin, and bounce restitution from the RTT
and Wang 2023), the same detector used for the monocular               trajectories. For each free-flight span between annotated
input of Section 3.2. Because each rally contains a single ball        bounces and racket hits, nonlinear least squares jointly fits
and the cameras are synchronized, detections at the same               the initial position, initial velocity, and drag coefficient kd
frame index are treated as corresponding observations, so no           to the observed 3D positions. The fitted motion follows
cross-view matching is required.                                       v̇ = g −kd ∥v∥v and is integrated using fourth-order Runge–
                                                                       Kutta with a maximum step size of 10 ms.
Multi-view triangulation. Let ūj,t be the undistorted ho-                Across the RTT spans with drag-only RMS below 0.20 m,
mogeneous pixel observed by camera j at frame t, and let               the median is kd = 0.0212 m−1 . The lateral-spin fits yield
(Rj , tj ) map world coordinates to that camera. Its camera            approximately 68% topspin, 24% near-flat spin, and 8% back-
center, unit world-space ray direction, and viewing ray are            spin, with median and 90th-percentile angular speeds of 83
                 C j = −R⊤                                             and 196 rad s−1 . The normal restitution coefficient estimated
                         j tj ,
                                                                       from RTT court bounces is approximately 0.78. Together,
                         R⊤   −1
                          j K j ūj,t                                  these estimates define the aerodynamic, spin, and contact
                dj,t = ⃦
                       ⃦ ⊤ −1
                                     ⃦ ,                  (D1)         regimes used to configure the STT simulator.
                       ⃦Rj K j ūj,t ⃦
                                     ⃦
                                         2
                                                                       STT trajectory generation. Each STT rally is simulated
             r j,t (λ) = C j + λdj,t ,       λ ≥ 0.
                                                                       in MuJoCo on a regulation tennis court (23.77 m by 10.97 m,
 The ball center is the point with the smallest total perpen-          with a 0.914 m center net) using a 0.057 kg, 0.0335 m-radius
dicular distance to the four rays:                                     ball. The implicit integrator advances at 1 ms, the rally con-
          P⊥               ⊤                                           troller checks events every 2 ms, and position, velocity, and
           j,t = I − dj,t dj,t ,
                                                                       angular velocity are recorded at 100 fps.
                           4 ⃦
                          ∑︂    ⃦ ⊥
                                                 ⃦2       (D2)            Table E1 summarizes the physical parameters used by the
           p̂t = arg min        ⃦P j,t (p − C j )⃦ .
                                                 ⃦
                        p                             2
                                                                       STT simulator.
                            j=1                                           Table E2 summarizes the corresponding sampling distri-
We solve this linear least-squares problem independently at            butions. Here, the opening side is the court side from which
each frame using SVD. The four views remove the along-                 a rally begins, the feed is the first stroke, and returns are the
ray depth ambiguity of a single view. Across the retained              subsequent strokes.
observations, the median reprojection error is 1.95 px (Sec-              Our basic strategy is to generate each stroke toward a sam-
tion 4.2).                                                             pled virtual target q. A virtual target is a sampled point used


                                                                  17
                                                                     to initialize the outgoing velocity rather than a required ball-
                                                                     contact location. Given the current position r and sampled
                                                                     flight time τ , we initialize the outgoing velocity using the
                                                                     gravity-compensated ballistic solution
                                                                                              q−r
         Parameter                         Value                                      v0 =        + [0, 0, 21 gτ ]⊤ ,              (E1)
                                                                                               τ
                                                     −2
         Gravity gz                        −9.81 m s                 Without aerodynamic effects, this velocity would place the
         Air density ρa                    1.2 kg m−3                ball at q after τ . Notably, this equation only initializes the
         Air viscosity µa                  2 × 10−5 Pa s
         Blunt-drag coefficient            0.283
                                                                     outgoing velocity. We initialize each stroke with this veloc-
         Slender-drag coefficient          0.25                      ity, and MuJoCo then simulates the trajectory under the full
         Angular-drag coefficient          0.2                       drag–Magnus dynamics.
         Kutta-lift coefficient            1.0                          The RTT statistics guide the spin sampler. Spin is re-
         Magnus-lift coefficient           0.75                      sampled at the feed and each return using the probabilities
         Quadratic-drag coefficient kd     0.021 m−1                 and angular-speed ranges in Table E2. Importantly, topspin
         Spin-decay rate                   ≈ 15% s−1                 and backspin are defined relative to the ball’s flight direction
         Normal restitution                0.71–0.79
         Tangential friction coefficient   0.1
                                                                     rather than fixed court axes. We therefore set the nominal spin
                                                                     axis perpendicular to the outgoing horizontal direction v̂ h .
                                                                     Specifically, topspin uses [−v̂h,y , v̂h,x , 0]⊤ , backspin uses its
Table E1: Physical parameters used in STT trajectory gener-
                                                                     negative, and near-flat spin selects either direction with equal
ation.
                                                                     probability. Finally, we perturb the nominal axis direction by
                                                                     a zero-mean Gaussian angle with a standard deviation of 15°
                                                                     to introduce spin-axis variation.
                                                                     Rally construction and filtering. We model racket returns
                                                                     as instantaneous state resets rather than mesh contacts. After
                                                                     a bounce on the receiver’s side, a descending ball is returned
                                                                     when 8.5 ≤ |x| ≤ 13.5 m and 0.35 ≤ z ≤ 1.6 m, followed
                                                                     by a 10 ms cooldown.
                                                                        Each rally contains an opening feed followed by 2–4 re-
                                                                     turns. A failed return may be resampled up to 30 times, with
                                                                     at most 300 backtracks per rally; failure means a net collision,
                                                                     out-of-bounds state, wrong-side bounce, or second bounce
     Sampled quantity                  Distribution or value
                                                                     before the next return. Simulation stops at the first terminal
     Rally-opening side                0.5 per side                  event after the target number of returns or at 12 s. We retain
     Feed longitudinal coordinate      U(7, 11) m                    rallies with at least 30 frames, at least two bounces spanning
     Feed lateral coordinate           U(−4, 4) m                    both court sides, and peak height at most 7 m.
     Feed height                       U(1.0, 3.5) m
     Target longitudinal coordinate    U(7, 10.5) m                  Camera sampling and projection. For each sampled
     Target lateral coordinate         U(−4, 4) m
     Low target height                 U(0.5, 2.5) m
                                                                     rally window, we draw a broadcast-style pinhole camera
     Low-height probability            0.72                          at 2560 × 1440 resolution. Distance is 25 m to 60 m, az-
     High target height                U(2.5, 6.5) m                 imuth lies within 10° of the behind-baseline axis, and po-
     High-height probability           0.28                          lar angle is 35° to 82° from vertical (elevation 8° to 55°).
     Flight time                       U(0.35, 1.10) s               We draw fx /d ∼ U(80, 135) and fy /fx ∼ U (0.95, 1.05),
     Slow-stroke probability           0.11                          place the principal point at the image center, and aim within
     Slow-stroke target coordinate     U(1.5, 6.0) m                 15% of the court length and width from its center at height
     Slow-stroke flight time           U(1.0, 1.5) s
     Topspin probability               0.54                          U(0.2, 1.2) m. The unnormalized camera-right vector re-
     Near-flat-spin probability        0.26                          ceives vertical perturbation ϵ ∼ U(−0.1, 0.1).
     Backspin probability              0.20                             After sampling, we accept a view only when all ball and
     Topspin angular speed             U(10, 140) rad s−1            landmark points are at least 0.5 m in front of the camera,
     Near-flat angular speed           U(0, 40) rad s−1              every ball point is in frame, and the projected court spans
     Backspin angular speed            U(70, 230) rad s−1            more than 35% of the image width or 20% of its height. We
                                                                     then project the ball centers and 13 court landmarks onto the
Table E2: Sampling settings for STT feeds, returns, and spin.        camera image plane to form the 2D training inputs.
                                                                     Seeds and splits. Each candidate rally is generated with
                                                                     a unique deterministic seed. After retaining 30,000 valid
                                                                     rallies, we use a fixed rally-level split of 21,000 training,
                                                                     3,000 validation, and 6,000 test trajectories before camera or
                                                                     window sampling.


                                                                18
                             Stage 1           Stage 2                  Training data pipeline. Both training stages use the same
                             (lifting)        (BHNet)                   sampling procedure. Each sample is a random contiguous
   Initialization         random       stage-1 weights                  window of 50 to 250 rally frames containing at least one
   Trained parameters   all (1.67 M) event heads (20 804)               bounce, padded to 250 frames.
   Objective                Lpos           1
                                             L                             To improve the network’s robustness to detection noise, we
                                           2 event
   Epochs                   3000              150                       apply the following perturbations to the 2D track: Gaussian
   Optimizer                Adam            Adam                        detection jitter of 2 px, motion blur with probability 0.4,
   Peak learning rate    5.7 × 10−4        3 × 10−4                     per-frame dropout with probability 0.1, and false-positive
   Warmup (epochs)            5                2                        replacement with probability 0.02. At each bounce or racket
   Post-warmup schedule    cosine           cosine                      hit, with probability 0.5, we simulate a temporarily frozen
   Batch size per GPU         63               63                       detector by replacing some nearby 2D detections with the
   GPUs (DDP)                  4                1                       preceding detected position plus small pixel jitter.
   Effective batch size      252               63
   Gradient-norm clip        5.0              5.0                       Two-stage optimization. Training first optimizes the lift-
   EMA decay                0.999            0.999                      ing network under Lpos , then freezes it and fine-tunes BHNet.
                                                                        Table G1 gives the settings for both stages. Both use Adam
Table G1: Optimization settings for the two training stages.            with warmup followed by cosine decay, no weight decay, and
Stage 2 freezes all parameters outside BHNet and applies the            exponential moving averages of the training weights.
event loss of Eq. 8 with weight 12 .                                       For completeness, the Uplifting (Kienzle et al. 2026) and
                                                                        TT4D (Rahmanian et al. 2026) baselines evaluated in Sec-
                                                                        tion 4.4 are trained using the same configuration as PhysLift
       F     Geometric ODE Fitting Baseline                             stage 1 reported above, including the data pipeline, epoch
                                                                        budget, optimizer schedule, and hardware.
This appendix describes the geometric ODE fitting baseline
used in Table 2. It is a training-free post-processing step that        Computing infrastructure. Training and evaluation use
applies the same flight model as ETR but replaces every                 a machine with four NVIDIA A800 80 GB GPUs and an
network-predicted or guarded component with a geometric                 AMD EPYC 7763 CPU under Ubuntu 20.04. Stage 1 takes
heuristic. Events are detected directly from the raw 3D tra-            about 7 h on four GPUs; stage 2 uses one GPU. Training
jectory produced by the backbone: bounces are local minima              uses PyTorch 2.5.1 with CUDA 12.2 in fp32, with TF32
in the vertical coordinate z, and racket hits are turning points        matrix multiplication enabled. STT generation uses MuJoCo
in x. A segment-wise gravity–drag model is then fit to the              3.8.0 (Todorov, Erez, and Tassa 2012), and ETR uses SciPy
resulting free-flight segments. The baseline uses no BHNet              1.15.3. The timing in Appendix B is measured on one thread
event predictions, no ground anchors at bounces, and no ap-             of the same CPU.
plicability or acceptance guards, isolating the contribution
of each of these components in the full ETR pipeline.

   G       Implementation and Training Details
Sections 3.3 and 4.1 present the model and overall training
procedure. This appendix provides the complete configura-
tion used to train and evaluate PhysLift and the learning-
based baselines. ETR settings are given separately in Ap-
pendix B.

Network. The lifting network of Section 3.3 uses token
dimension D = 128, 12 encoder blocks, 4 attention heads,
and an MLP expansion ratio of 4 (hidden width 512). Query,
key, and value projections include biases, and dropout is
disabled. Rotary positional encoding uses frame timestamps
rather than indices, allowing the same weights to process the
100 Hz synthetic and 50 Hz real sequences. The position head
fpos and each BHNet head fq are three-layer ReLU MLPs.
Each event head has widths 128 → 64 → 32 → 2 and
10 402 parameters. The full model has 1.67 M parameters,
including 20 804 across the two event heads.
   An auxiliary spin branch adds four attention blocks and a
rotation head. Its loss is detached from the lifting features,
leaving the position path of Eq. 4 unchanged. The branch is
unused at evaluation because RTT provides no spin ground
truth (Section 4.2).


                                                                   19
