<!-- source: library/preprints/arXiv/2026/2026 - Soccer4D Monocular Match Reconstruction via Specialist Perception and Vision-Language Reasoning - Wang et al.pdf -->
<!-- item: https://arxiv.org/abs/2612.42206 -->
<!-- authors: Yudian Wang, Renzhi Tian, Kaiwen Duan, Jiacheng Shao, Xinyue Huo, Pengfei Chen, Jiannan Ge, Yunning Cao, Sida He, Lingxi Xie, Honggang Qi, Qi Tian -->
<!-- machine conversion from the stored PDF via pdftotext, 2026-12-29; equations, tables and figures are NOT preserved - consult the PDF for those -->

# Soccer4D: Monocular Match Reconstruction via Specialist Perception and Vision-Language Reasoning

                                                                     Soccer4D: Monocular Match Reconstruction
                                                               via Specialist Perception and Vision-Language Reasoning

                                               Yudian Wang2,∗ , Renzhi Tian2,∗ , Kaiwen Duan1,† , Jiacheng Shao1 , Xinyue Huo1 , Pengfei Chen1 ,
                                                       Jiannan Ge1 , Yunning Cao1 , Sida He1 , Lingxi Xie1 , Honggang Qi2 , Qi Tian1
                                                                     1                                            2
                                                                         Huawei Technologies Ltd                      University of Chinese Academy of Sciences
                                                                 {wangyudian26, tianrenzhi25}@mails.ucas.ac.cn, hgqi@ucas.ac.cn,
arXiv:2612.42206v1 [cs.AI] 25 Dec 2026




                                                           {huoxinyue2, chenpengfei64, gejiannan2, hesida1, tian.qi1}@huawei.com,
                                            kaiwenduan@outlook.com, shaojiacheng2@h-partners.com, {ytcaoyunning, 198808xc}@gmail.com



                                           Single broadcast              (a) Calibration          (b) 2D detections               (c) Ball height         (d) SMPL-X meshes        (e) Fit-g reference
                                                                                                                              Per-frame estimates                                     VLM plan + (a, b)
                                                                                    K, R, t
                                                                                                 Ball                        2m                                                  2m
                                                                                                                             1m                                                  1m
                                                                                                                                                                                         Passive flight
                                                                                                                             0m                                                  0m
                                          50 fps                                                                              062        083        104                           062         083         104


                                                   VLM event planning                             Ball and player motion                                  VLM-guided 4D reconstruction
                                            Inputs    Frames and cues (a–d)                     Ball    VLM plan + (a–c) + optional (e)                    Scene   All 3D players and ball at 104
                                               Plan   Contacts and passive spans               Poses    VLM plan + (a, b, d) + ball path                  Motion   062–104 arc, trails and ghosts

                                         062            096              104                  Fused 2 m                                                                                 062               104
                                                                                              ball   1m                                                              096
                                                                                                                                                                     096 No
                                                                                                                                                                         No touch
                                                                                                                                                                            touch
                                                                                              height 0 m
                                                                                                         062           083             104
                                                                                                                                                                                                    062
                                                                                                                                                                                                    062
                                                                                              Player
                                                                                                                                                               104
                                                                                                                                                               104
                                                                                              poses                                                          Left
                                                                                                                                                             Left foot
                                                                                                                                                                  foot
                                           Release       No touch          Volley                          062         096         104
                                               One flight from 062 to 104                      0.84 s of ball and player motion                      4D reverse view at 104 (062–104 motion)

                                         Figure 1. Soccer4D on a broadcast pass (062–104). Top: From 50 fps video, we estimate (a) camera calibration, (b) 2D detections, (c) ball
                                         heights, and (d) SMPL-X meshes. Planned passive spans yield (e) Fit-g references. Bottom left: Using frames and cues (a)–(d), the VLM
                                         infers one flight from release (062) to a left-footed volley (104) despite the overlap at 096 (No touch). Bottom middle: Initial fused ball
                                         height and VLM-refined poses in the broadcast view. Bottom right: Refined ball path and player motion (062–104) in the reverse view.

                                                                         Abstract                                             calibrate the camera using pitch markings. Our percep-
                                                                                                                              tion module tracks players and the ball, estimates 3D body
                                         We present Soccer4D, a system for 4D reconstruction of                               poses, and predicts ball height. We also fit physical models
                                         soccer matches from a single broadcast view. It recov-                               to the ball’s 2D track during free flight and rolling. Each
                                         ers the ball’s 3D trajectory and each player’s position and                          fit provides a local estimate of the ball’s 3D trajectory. A
                                         body pose throughout a play. A reconstruction that closely                           vision-language model (VLM) identifies these intervals of
                                         matches the broadcast can reveal large errors in depth and                           passive motion by detecting when a player touches the ball
                                         pose from another angle. Distant players occupy few pix-                             or the ball bounces. The VLM then integrates the visual
                                         els, making their orientation and limb movements difficult                           observations and physics-based trajectory estimates with its
                                         to estimate. Even a small error in ball height can shift the                         understanding of the play to assess their reliability and infer
                                         reconstructed trajectory by several meters on the pitch. We                          interactions between players and the ball. These judgments
                                                                                                                              guide the reconstruction of the ball’s 3D trajectory and each
                                             ∗ Equal contribution.   † Project leader.                                        player’s position and pose in a common coordinate system on


                                                                                                                          1

the pitch. Finally, the VLM compares renderings of the recon-          pelvis height so the feet rest on the pitch, places the player
structed play with the original broadcast. The discrepancies           along the pelvis ray at that height, and aligns the striking leg
it identifies guide joint refinement of the ball trajectory and        with reliable 3D ball positions at known touches. Neither
player poses for synchronized replay from new viewpoints.              solver, however, knows on its own when passive motion
Project page: https://soccer4d.github.io/.                             starts or stops or which player touches the ball.
                                                                           To infer passive spans and player–ball interactions, the
                                                                       final module applies a pretrained vision-language model
1. Introduction                                                        (VLM) to the calibration and perception outputs. For each
                                                                       time window, we give the VLM visual and numerical sum-
We study how to reconstruct a soccer play in 4D from a                 maries pairing broadcast views with projected SMPL-X
single broadcast camera, accurately recovering the ball’s 3D           skeletons, ball motion and height plots, and frame-indexed
trajectory and each player’s position and body pose over time.         measurements. Using its knowledge of soccer over time, the
Representing these motions in a common pitch coordinate                VLM separates passive flights and rolls from bounces and
system synchronized with the video lets viewers watch from             touches. Around an occlusion, for example, it compares a
any viewpoint. In Fig. 1, a virtual camera across the field            nearby player’s actions with the ball’s motion and height
shows the players’ movements alongside the ball’s trajectory.          before and after the gap to judge whether a flight continues
    A typical reconstruction starts with the pitch as a fixed          or a touch occurred, along with the striking limb and coarse
spatial reference [23, 29], calibrating the camera against             contact height. It also identifies team kit palettes.
field markings to relate image measurements to field coordi-               The VLM compiles these judgments into a shared event
nates [14, 36]. Tracking establishes each player’s path across         plan that coordinates both solvers to build an initial 4D scene:
the field [33], while 3D pose estimation captures body mo-             it reviews flagged local fits before global ball optimization,
tion along it [16, 21]. The ball’s 3D trajectory is recovered          then passes depth-verified ball positions and planned touches
from its image track by predicting height over time [27] or            to the player solver. Because single-pass planning can leave
fitting a physical motion model [11].                                  errors in pose, depth order, missed balls, or player identity,
    In practice, however, broadcast footage challenges every           the VLM iteratively compares original-camera renders of
step. Even in standard views, field-marking calibration is of-         this scene against the broadcast video. From these com-
ten ill-conditioned or fails verification, while close-ups leave       parisons, it marks visible 2D joints and ball centers, along
too few markings to calibrate at all. In wide shots, players           with contacts, occlusion order, and identity or kit fixes. A
span only a few dozen pixels, obscuring body orientation               joint optimizer then refines each player’s 3D joint rotations
and limb motion. For the ball, a 2D track leaves its height            and position alongside the 3D ball path to match the video
ambiguous, and single-view height predictions remain noisy.            under silhouette and physics constraints. Finally, skinning
At shallow viewing angles, a small height error can shift the          the shared SMPL-X template with the refined rotations and
3D trajectory by several meters. Fitting a physical model              reviewed kit textures unites the players, pitch, and 3D ball
instead requires knowing when the ball flies freely, rolls, or         into a synchronized 4D scene for free-viewpoint replay.
is controlled, yet occlusions often hide these transitions.
    To address these challenges, we introduce Soccer4D, a              2. Related Work
monocular 4D reconstruction system comprising five core
modules: camera calibration, visual perception, physics-               Reconstructing a game. Early monocular work tracked
based ball trajectory estimation, kinematic player reconstruc-         players on the pitch plane and recovered 3D ball paths along
tion, and vision-language reasoning (Fig. 1). The calibration          a vertical flight plane [23]. Rematas et al. [29] learned player
module filters invalid per-frame estimates, refines parame-            depth maps from soccer video games for free-viewpoint re-
ters against visible pitch markings, and tracks background             plays, without articulated meshes or 3D ball trajectories.
features across short gaps. The perception module uses a               SoccerNet-v3 [6] enabled multi-view spatial localization
shared network to detect players and the ball, regress 3D              across broadcasts, and SoccerNet Game State Reconstruc-
SMPL-X meshes [26], and predict ball height, then tracks               tion [33] unified player tracking and identification on a 2D
players and refines ball centers into a 2D trajectory.                 tactical minimap. Beyond a minimap, an articulated 4D
    Next, a physics-based ball solver and a kinematic player           replay reveals full-body posture and which leg could have
solver reconstruct 3D motion on the pitch. Given passive               reached a pass. Recent datasets use synchronized stadium
intervals—free flight or rolling—the ball solver fits local            cameras [16] or broadcast replays [13] for 3D supervision,
physical trajectories and optimizes a full-shot 3D path com-           whereas we jointly reconstruct calibrated 3D ball paths and
bining these fits with the 2D track, predicted heights, and            clothed SMPL-X players [26] from a single continuous view.
bounce or touch heights. For players, the kinematic solver
maps predicted 3D poses to field coordinates, filters brief            Placing players on the field. Registering frames to a pitch
glitches, and smooths joint rotations. From each pose, it sets         template constrains camera pose and focal length, evolv-


                                                                   2

ing from synthetic retrieval [4] and keypoint-line registra-           event plan that sets, audits, and updates the constraints of
tion [5, 25] to differentiable line alignment in TVCalib [36]          deterministic 4D reconstruction solvers.
and point-and-line optimization in PnLCalib [14], while
SoccerMaster [42] shares soccer representations across per-            3. Method
ception tasks. We mitigate ill-conditioned broadcast esti-
mates via reprojection screening, pitch-line refinement, and           We take a continuous monocular broadcast shot of N frames
optical-flow gap bridging. For human bodies, single-image              at known frame rate f . We assume a flat 105×68 m pitch
regressors [9, 20, 26] recover camera-relative meshes, and             with the world origin at midfield, x along the touchline,
CLIFF [22] uses full-frame box location to resolve global              and z pointing up, observed by a camera that is static or
orientation. World-grounded video methods pair motion pri-             pans, tilts, and zooms on a tripod. For each frame t, Soc-
ors with SLAM or foot contacts [30, 32, 40, 44], while Field           cer4D recovers a calibrated camera πt , a 3D ball center
Converter [21] learns temporal corrections to geometric pitch          Xt = (xt , yt , zt )⊤ , and articulated 3D SMPL-X [26] player
placements. Because telephoto zooms challenge generic                  bodies placed on the pitch. Following the five-module archi-
SLAM, we smooth SMPL-X rotations on SO(3), ground                      tecture in Sec. 1, we detail camera calibration (Sec. 3.1), our
each player via pelvis-ray intersection at the articulation-           unified visual perception network (Sec. 3.2), physics-based
derived height, and refine joints at contacts.                         ball trajectory estimation (Sec. 3.3), kinematic player recon-
                                                                       struction (Sec. 3.4), and vision-language event reasoning
                                                                       with closed-loop refinement (Sec. 3.5).
Following the ball. Multi-camera rigs triangulate inde-
pendent sight lines for real-time 3D tracking [31], whereas            3.1. Camera Calibration
broadcasts provide one moving view. Monocular diameter                 As the camera follows a long pass, the ball can travel tens of
cues [3, 37] fail in wide shots where the ball spans few pixels.       meters while barely moving in the image. Pitch calibration
Neural trackers predict height from 2D tracks [27] or switch           decouples camera from player and ball motion, yielding met-
discrete modes [38], yet remain noisy at shallow viewing               ric viewing rays. PnLCalib [14] initializes per-frame intrin-
angles. Physical models regularize flight between contacts:            sics and pose from keypoint and line heatmaps. Valid fits re-
Maksai et al. [24] built physically constrained interaction            quire well-conditioned intrinsics, a plausible positive-depth
graphs for multi-view tracking, and Grad et al. [11] bench-            pose, ≥ 6 keypoints and 6 line endpoints (or ≥ 8 keypoints
marked monocular models including Fit-g from annotated                 with ≥ 3% image convex hull), and 1920 px-normalized er-
intervals. We adopt Fit-g as soft local references, infer inter-       rors ≤ 6 px median (keypoints) and ≤ 15 px 90th-percentile
vals from video, review conflicting fits, and fuse surviving           (keypoints, endpoint-to-line). On failure, we refit without
references with 2D tracks and heights in one global solve.             line refinement, lower heatmap thresholds (lines, then both)
                                                                       if needed, and leave unresolved frames as gaps.
Contacts. Contacts break monocular scale ambiguity                         With a fixed tripod, we pool valid frames into a shared
across sports: TT3D [10] exploits table-bounce physics and             camera center and align to turf lines via orientation-matched
spin in table tennis, and Volley3D [1] anchors volleyball              distance maps—first painted masks, then thinned centerlines
trajectories to reconstructed hand vertices. In wide soccer            to remove width ambiguity. Static shots fit one camera on
broadcasts, however, a distant player’s reconstructed foot can         a temporal median image, keeping radial distortion only if
itself be misplaced by over a meter. Hamzeh [15] classifies            held-out alignment improves; moving views mask players
contacts visually to interpolate 2D field paths. We instead            to refine rotation and focal length about this center. Ro-
constrain the ball using a coarse contact height along its             bust cubic splines smooth both and fill short gaps; forward–
viewing ray and pass the 3D ball back to refine the striking           backward optical flow on background features bridges longer
leg after checking visibility and depth.                               gaps, correcting drift at the next calibrated frame.

                                                                       3.2. Unified Visual Perception Network
Visual reasoning and simulation. Visual Program-
ming [12] and ViperGPT [35] delegate perception subtasks               Broadcast footage contains both tiny 6–12 px balls and dis-
from language models to modular routines, while Set-of-                tant players spanning only a few dozen pixels. We unify
Mark [43] uses indexed visual markers to ground spatial                4-class detection, 3D SMPL-X mesh regression, and causal
references. In physical and sports video understanding, prior          ball height prediction on one shared feature pyramid (Fig. 2).
work couples language to differentiable dynamics [7], builds
executable worlds for video question answering [41], or                Shared pyramid and 4-class detection. We extend
aligns soccer footage with match commentary [28]. Rather               YOLO11x [17] and its PAN-FPN neck with a stride-4 P2
than producing text alone, our VLM reasons over visual                 level (P2–P5), doubling resolution for tiny balls and dis-
sheets and frame-indexed summaries to emit a structured                tant people while preserving pretrained backbone weights.


                                                                   3

   (a)   Shared feature extraction                               (c)   3D meshes for all detected people in one pass
                                                                                                            Pose & shape                   ray-cond.
                                             P5
                                                                                                                 Spatial             Player
                                                                                                                 X-Attn             Self-Attn
                                           P4
                                                                  P2–P4
                                                                                                                           detach (θ, β)
                                         P3                                                                 Pelvis depth & offsets
                                                                                                             Focal-Free           Depth MLP
                                                                                                               X-Attn               + Zprior
                                        P2
         Frame t           YOLO11x              PAN-FPN          20 boxes          7 × 7 RoIAlign             Decoupled decoder                          20 SMPL-X meshes



   (b)   2D boxes and classes                                    (d)   Ball height with motion history
                                                                          t
                                                                                         GRU        GRU     GRU
                                                                                                                                    Residual MLP
                                                                          t − 24         t − 24     ···      t

                                                                   2D ball track               Causal GRU                                                                   ht

                                                                                                                                     Softplus (ht > 0)
                                                                                                    h
     18 players    0 goalkeepers   2 referees     Ball (top-1)
                                                                  Current frame           Camera geometry                         Feature fusion              Ball height


Figure 2. Unified visual perception network. (a,b) We show all person detections and the top-scoring ball box. (c) RoIAlign samples
shared full-frame features at the 20 person boxes. One pass predicts meshes for all 18 players and both referees. Their poses appear on a
common SMPL-X template in the same order as the feature grids. (d) A causal GRU encodes ball appearance, 2D position, and velocity over
up to 25 frames ending at t. The height head combines this history with current visual and geometric cues.


Multi-scale heads detect ball, player, goalkeeper, and ref-                        ing intrinsics and rays, it uses focal-free cross-attention and
eree with class-weighted classification, CIoU, and DFL                             detached body pose and shape so posture (e.g., crouching) re-
losses, augmented with a Normalized Wasserstein Distance                           fines depth without leaking focal cues. Following HMR, we
(NWD) [39] auxiliary loss (C = 12 px) on foreground ball                           train with 3D joint, vertex, rotation, shape, pelvis, log-depth,
anchors to counter vanishing IoU gradients.                                        and box-normalized 2D reprojection losses.

HMR-based 3D SMPL-X mesh head. Following Human                                     Causal ball height head. With the detector and mesh head
Mesh Recovery (HMR) [9, 20], we regress SMPL-X [26]                                frozen, a causal height head attaches to the FPN (Fig. 2d).
residuals around the SMPL mean (22 continuous 6D rota-                             For the top-scoring ball box, it fuses multi-scale FPN fea-
tions [46] for axial twist, 10 shape β, and pelvis transla-                        tures, local pixel crops (scale and turf shadows), ray geom-
tion) via a frozen differentiable pelvis-centered SMPL-X                           etry (ground intercept, slope, expected ground ball size),
layer. Unlike crop-based HMR, 7×7 RoIAlign (1.10× ex-                              and a 25-frame causal GRU over tracked appearance, 2D
pansion) on P2–P4 recovers all detected people in one pass                         position, and velocity. A softplus residual MLP predicts
(Fig. 2c). Under broadcast zoom, regressing depth from                             ht > 0⃦around a 0.2 m⃦prior (3-seed mean), trained with
camera intrinsics overfits to training focal lengths, yielding                     L3D = ⃦Bt (ht ) − Xgt  t 2 (Sec. 3.3) to weight shallow rays
                                                                                                            ⃦
oversized or shrunken meshes when zoom changes or is                               heavily.
approximate; we thus decouple the HMR decoder. A pose
and shape branch fuses RoI features, P5 context, box ge-                           Tracking and subpixel ball refinement. We track play-
ometry, mean parameters, and CLIFF-style [22] camera rays                          ers via gated Hungarian matching of pitch-projected box
(for global orientation) via spatial cross-attention and inter-                    bottoms. To prevent meter-scale errors from quantized or
player self-attention. A focal-invariant depth branch factors                      blurred ball boxes at shallow angles, we refine each ball
focal length fy out analytically via a pinhole prior Zprior =                      center to subpixel precision as a bright-component centroid
clip(fy Href /bh , 1.5, 250) (Href = 1.70 m) from the undis-                       after median background or local turf suppression, falling
torted box (uc , vc , bw , bh ) and predicts bounded residuals                     back under low SNR or ambiguous player overlap.
Zpelvis = Zprior exp(δ), (up , vp ) = (uc + ∆u bw , vc +
∆v bh ) (|δ| ≤ 1, |∆u|, |∆v| ≤ 0.5 via tanh). Because fy en-
                                                                                   3.3. Physics-Based Ball Trajectory Estimation
ters linearly via Zprior , it cancels on reprojection, matching                    Given camera center Ct and undistorted ray dt through
projected mesh scale to the 2D box at any zoom. Exclud-                            ball pixel ut , height h fixes a unique 3D point Bt (h) =


                                                                              4

                  Learned height   Local fit    Contact prior              Fused          Placing the player on the pitch. A fixed pelvis height
                   2
                                                     No local fit                         would make crouching players slide across the pitch. Ap-
                                                                                          plying the smoothed rotations to a shared neutral SMPL-X
                                                                    Bounce at 167
Ball height (m)




                  1.5                                                                     skeleton gives per-frame foot offsets via forward kinematics;
                   1                                                                      grounding the lower sole—or keeping body clearance dur-
                                                                                          ing dives and slides—fixes zpelvis (t). Intersecting the pelvis
                  0.5
                                                                                          pixel ray (up , vp ) with z = zpelvis (t) and smoothing (x, y)
                   0                                                                      per continuous camera segment places each player on the
                   029      062     104        137        167        193    216 231       field.
                                       Frame offset

Figure 3. Height of the fused 3D ball trajectory. The global solu-                        Initial pose refinement. Before visual review, we ap-
tion (teal) bridges frames 135–139, where no local fit is available.                      ply bounded local rotations only on VLM-flagged spans
At the bounce in frame 167, the learned height is 0.73 m. The local                       (Sec. 3.5), scaled by 1 − η (η ∈ [0, 1]). At confirmed strikes
fit and the ground contact prior both favor 0.11 m, and the fused                         with depth-verified balls (Sec. 3.3), leg IK adjusts only the
height is 0.16 m.                                                                         striking leg while fixing the pelvis and support leg and check-
                                                                                          ing foot clearance. Independently, flagged torso, facing,
                                                                                          or arm errors trigger smoothly tapered spine and arm ad-
Ct + (h − Ct,z ) dt /dt,z . At shallow broadcast angles, small                            justments without moving hips or feet; these initial poses
height errors shift pitch position by meters, and free-flight                             are then jointly refined with the ball during visual review
physics alone remains scale-ambiguous until anchored by                                   (Sec. 3.5).
a contact height such as a bounce (r = 0.11 m) or touch.
On VLM-planned passive spans (Sec. 3.5), we filter 2D                                     Rendering the replay. The refined rotations animate the
outliers and fit Fit-g flight and ground-roll models [11] as                              shared SMPL-X mesh, preserving limb twist, with kits cho-
local references, retrying failed or high-error flights with                              sen from role, median shirt color, and reviewed links or
fixed gravity and drag, adding soft fallbacks for short rapid                             kit overrides. We fuse foreground-masked frames via tem-
bounces and rejected contact-bounded flights, and auditing                                poral median into a clean grass mosaic, fill unseen areas
fit diagnostics via VLM review before global fusion.                                      synthetically, and draw markings and goals geometrically;
   We fuse local references across contacts, active play, and                             original-camera WebGL renders feed visual review (Sec. 3.5)
occlusions into an initial 3D ball trajectory X1:N (zt ≥ r)                               and synchronized free-viewpoint replay.
via sparse trust-region least squares (Fig. 3) with four soft
                                                                                          3.5. VLM Reasoning and Closed-Loop Event
terms: (i) 2D reprojection, learned heights ht , and VLM
                                                                                               Planning
missed-ball anchors; (ii) local fits weighted by reprojec-
tion error, VLM weight τ , and gravity consistency with                                   The deterministic solvers in Sec. 3.3 and Sec. 3.4 rely on
9.81 m/s2 ; (iii) event heights (tight at bounces/rolls, softer                           discrete match semantics—phase transitions, contacts, and
at touches); and (iv) piecewise smoothness toward flight                                  pose conflicts—that geometric heuristics often misclassify
gravity or zero acceleration, relaxed at contacts and segment                             under shallow broadcast angles, occlusions, and 2D ball–
boundaries and broken across camera jumps. Comparing                                      player overlaps. Rather than regressing 3D coordinates, we
against a physics-free solve flags frames diverging by ≥ 3 m                              use a pretrained VLM as a semantic planner and closed-loop
alongside rejected fits, height conflicts, and fallback interi-                           auditor that compiles a schema-validated event plan shared
ors, passing only visible, unflagged positions to initial player                          by both solvers: it provides passive spans, contact cues, and
IK (Sec. 3.4) before joint visual refinement (Sec. 3.5).                                  fit revisions for ball estimation (Sec. 3.3), plus striking limbs,
                                                                                          mesh trust η, and kit palettes for players (Sec. 3.4).

3.4. Kinematic Player Reconstruction and Template                                         Multimodal window inputs. We process shots in ∼4.5 s
      Rendering                                                                           windows (1 s overlap), pairing four visual sheets—wide
Stabilizing the pose. To prevent camera pans from rotating                                views, interaction close-ups, (ut , vt ) and ht curves, and
stationary players, we map predicted SMPL-X root orienta-                                 player crops with projected SMPL-X skeletons—with a
tions Rc (Sec. 3.2) to pitch coordinates via Rw = Rcam  ⊤
                                                           Rc .                           frame-indexed brief of camera motion, player–ball distances,
For each joint, we reject brief orientation spikes (preserving                            proposals, and gaps.
sustained dives and slides), slerp across gaps, and smooth on
SO(3), falling back to speed-driven gaits only when a track                               Event plan inference and merging. Conditioned on these
lacks usable meshes.                                                                      cues, the VLM verifies visible contact and a sustained veloc-


                                                                                      5

  (a)              Possible touch at 167                                 (b)    VLM event plan                                   schematic   (c)   Local physics check
                         158                  167              176       Reclassified:                                                        Fitted gravity (m/s²)                    5 accepted
                                                                         touch → bounce
                                                                                                                 193–216                       13.29                   193–216 (0.90 px)
                                                                               167–193                                                         11.75
                                                                                                                                                                                  Review threshold
                                                                                                                                                   10
   Vertical pos.




                                                                                                                                                    8
                     Falling                              Rising                                                                                        0        1          2          3            4
                                   Reversal at 167                        167 Bounce              193 Kick              216 Bounce                               Reprojection RMSE (px)

                               No visible foot contact                    Feedback           VLM lowers fit weight to τ = 0.45                          High fitted gravity triggers review



Figure 4. VLM event planning with physics feedback. (a) Vertical motion reverses at 167 clear of the foot. (b) The VLM reclassifies 167
as a bounce before the 193 kick (schematic). (c) Only 193–216 (Fig. 3) triggers review (0.90 px RMSE, g = 13.29 m/s2 ), setting τ = 0.45.


ity or height kink before accepting a touch: it rejects silhou-                                          4. Experiments
ette crossings (e.g., frame 096 in Fig. 1), reclassifies sharp
vertical reversals with smooth horizontal motion clear of                                                4.1. Perception Data, Training, and Inference Setup
players as bounces (Fig. 4a–b), and requires ground-contact                                              Training datasets. We combine SoccerNet-v3 [6], World-
evidence (e.g., an attached shadow) for rolls while mark-                                                Pose [16], ISSIA-Soccer/3D [8, 13], and our Dual-View
ing height conflicts as uncertain. It also marks occlusions                                              Broadcast dataset to supervise 4-class boxes, 3D SMPL-X
to bridge, offscreen arcs to drop, and centers with coarse                                               meshes, and 3D ball heights (Tab. 1). Dual-View Broadcast
heights for visible missed balls; for confirmed touches, it                                              pairs broadcast and synchronized tactical views across seven
estimates contact height from body landmarks and names the                                               matches, calibrated with PnLCalib [14] and triangulated [13]
striking player and limb, while rating pose errors, mesh trust                                           for 3D ball-height labels.
η, and kit palettes from the skeleton sheets. Across windows,
we deduplicate events (preferring interior detections), merge
                                                                                                         Unified 2D label harmonization. To harmonize partial
compatible spans, and split intervals at touches and bounces
                                                                                                         4-class annotations for training, we run three steps across all
so Fit-g runs only on qualifying passive flights and rolls
                                                                                                         datasets: (1) YOLO11x [17] detects on-pitch people (aligned
(≥ 0.36 s and 8 frames), keeping rapid bounces as priors.
                                                                                                         1-to-1 with WorldPose SMPL-X boxes); (2) the SoccerNet-
                                                                                                         v3D detector [13] labels 2D balls; and (3) SoccerMaster [42]
                                                                                                         assigns player, goalkeeper, or referee roles to Step-1 boxes.
Closed-loop physics verification. Because single-pass rea-
                                                                                                         All 2D evaluations use original benchmark annotations.
soning can still misplace transitions or conflict with 3D bal-
listics, we audit every local Fit-g fit before global fusion,
flagging spans that fail, exceed 8 px reprojection RMSE,                                                 Two-stage training. We train on 736 × 1280 inputs in
yield gravity outside (6.45, 11.75) m/s2 , or keep reliable                                              two stages so height learning never degrades detection or
heights ≥ 0.9 m for at least 0.32 s during a roll. The VLM                                               meshes. Stage 1 initializes P2–P5 YOLO11x from COCO
reviews flagged intervals once with their diagnostics and                                                weights with the mesh head and trains 40 epochs (8 GPUs,
crops, and may shift a boundary by up to three frames, relax                                             batch 128, AdamW) on single-dataset batches of WorldPose,
a disputed roll, or downweight an accepted fit via τ (e.g.,                                              SoccerNet-v3, and ISSIA (50/35/15%): 2D-only batches
τ = 0.45 on 193–216 in Fig. 4c, where g = 13.29 m/s2                                                     bypass the mesh head, while WorldPose updates all branches
despite 0.90 px RMSE). Revised spans are refitted for global                                             with geometry-preserving augmentations. Stage 2 freezes
ball optimization (Sec. 3.3), and only visible, depth-verified                                           Stage 1 and trains the causal height head with L3D on Dual-
ball positions guide leg IK (Sec. 3.4).                                                                  View Broadcast (and separately on ISSIA), merging 3 seeds.


Dataset                                              Views / Source                 Split (Train / Val / Test)             Native Labels                        Training Role
SoccerNet-v3 [6]                                     Broadcast (400 matches)        24,459 / 4,797 / 4,730                 Pitch lines, 2D boxes/roles          Stage 1 (2D det)
WorldPose [16]                                       Broadcast (89 clips)           125,280 / 13,959 / 13,141              Calib., 3D SMPL-X                    Stage 1 (2D det + 3D mesh)
ISSIA-Soccer [8, 13]                                 6 fixed 25 fps cams            7,807 / 2,602 / 5,202†                 Calib., 2D boxes, 3D ball            Stage 1 (det), Stage 2 (ISSIA)
Dual-View Broadcast (ours)                           Broadcast + tactical           626k / 158k / 146k‡                    Calib., 3D ball                      Stage 2 (broadcast height)

Table 1. Training datasets for the unified visual perception network. All four datasets receive harmonized 4-class 2D labels via our
3-step pipeline. † Camera-disjoint split (cam3,4,6 / cam5 / cam1,2), giving 2,097 / 312 / 761 25-frame 3D ball windows. ‡ In-house
7-match split (5 / 1 / 1; 860 sequences; 930k 1920×1080 frames), giving 45,461 / 8,274 / 3,708 valid 25-frame 3D ball windows.


                                                                                                   6

                                     2D Ball (AP50 /AR50 @3)       2D Person (AP50 /AR50 @100)                         Player Role (AP50 )
                                                                                                                  SNv3 [6]                      GSR [33]
                                     SNv3D [13]    GSR [33]    SNv3 [6]    WorldPose [16]     GSR [33]
Method                       FPS                                                                           Pl.      GK       Ref.      Pl.        GK       Ref.
 Zero-shot generic detectors (COCO)
YOLOv8x [18]                  83.8  22.2/44.7      29.2/48.4   87.6/94.7     94.1/97.6        89.3/93.9      –        –        –            –       –         –
YOLO11x [17]                  82.8  17.5/42.5      31.0/49.3   86.7/94.9     93.8/97.8        89.8/94.4      –        –        –            –       –         –
YOLO26x [19]                  89.6  34.8/53.4      35.1/52.7   86.0/94.9     94.3/97.9        90.3/94.5      –        –        –            –       –         –
RT-DETR-X [45]              178.4   31.2/45.1      22.7/40.7   87.8/96.0     92.0/96.5        87.5/92.4      –        –        –            –       –         –
 Soccer-specialized baselines
YOLO-SN-Ball [13]           119.2     59.2/70.5    36.5/53.6       –             –                –           –        –        –        –           –        –
YOLO-SN-Ball-Opt [13] 116.9           83.7/90.9    38.8/56.2       –             –                –           –        –        –        –           –        –
SoccerMaster [42]             36.2        –            –       78.9/87.2     93.5/97.8        92.2/94.2    79.2     46.8     73.5     94.0        84.6     89.5
 Unified single-pass perception
Soccer4D                      64.0    68.5/83.6    31.8/56.7   94.0/96.0     96.7/98.6        90.5/93.7    92.9     65.4     84.7     89.8        63.2     84.7

Table 2. Unified 2D perception comparison (%) on 2D ball detection, 2D person detection, and 3-class player role classification.
All benchmarks use original ground truth (bold: best, underlined: second); AR50 @K measures threshold-free recall at IoU ≥ 0.50 within
top-K detections (K=3 for single-ball candidates, K=100 for persons); Pl., GK, and Ref. denote player, goalkeeper, and referee. FPS is
measured on one A800 GPU (736×1280 ours, 1280 YOLO, 640 RT-DETR-X, 512 SoccerMaster).


Inference thresholds. At inference (736 × 1280), class-                    Method                                 Cov. (%)↑ MPJPE↓ PVE↓ Pelvis↓
wise NMS (IoU=0.50, max 100) filters duplicates; people                    Full test set (13,141 frames)
(conf ≥ 0.25) enter the mesh head jointly, while ball uses                 HMR 2.0 [9]                                99.3           79.2          —       3.67
conf ≥ 0.10 for recall, leaving false positives to tracking                SMPLer-X-B32 [2]                           99.3           79.9        98.2      4.05
                                                                           SAT-HMR [34]                               79.0          120.3          —       6.11
and VLM reasoning (Sec. 3.5). The height head tracks top-3                 Soccer4D                                   99.2           38.9        44.2      1.44
ball candidates (≥ 0.02) for GRU continuity, emits heights
                                                                           Stress test (top 5,000 player instances by Soccer4D PVE)
at ≥ 0.10, and lifts ht to 3D only under valid calibration                 codex (GPT 6.3 astra) alone                 96.1 179.57 211.15                  8.79
with ht ≥ 0, |dt,z | ≥ 0.01, and positive depth.                           Soccer4D                                  100.0    90.32 104.34                 1.92
                                                                           Soccer4D + codex (GPT 6.3 astra)          100.0    88.65 103.20                 1.92
4.2. Quantitative Comparisons
                                                                           Table 3. 3D player meshes on WorldPose. We report MPJPE and
2D ball detection. Tab. 2 compares Soccer4D against zero-
                                                                           PVE in mm and pelvis error in m.
shot COCO detectors [17–19, 45] and soccer baselines [13,
42] on original ground truth across SNv3D [13], unseen
GSR-2025 [33], SNv3 [6], and WorldPose [16], pairing                       Soccer4D beats SoccerMaster across all classes on
AP50 with top-3 ball recall (AR50 @3, matching Sec. 4.1).                  SNv3 (92.9/65.4/84.7% vs. 79.2/46.8/73.5%) and gener-
On SNv3D, Soccer4D (68.5%/83.6%) far surpasses zero-                       alizes well to GSR (player 89.8%, referee 84.7%); lower
shot detectors (17.5–34.8%) and raw-box YOLO-SN-Ball                       goalkeeper AP50 reflects the pseudo-labeler’s goalkeeper
(59.2%/70.5%), trailing only our single-class ball teacher                 accuracy (46.8% on SNv3) and shared 3D mesh capacity.
YOLO-SN-Ball-Opt (83.7%/90.9%) trained directly on
SNv3D while Soccer4D shares one backbone across four                       4.3. 3D Player Mesh Reconstruction
classes, 3D meshes, and ball height. On unseen GSR-2025,                   Evaluation protocol. On WorldPose [16], we match
Soccer4D ranks first overall in AR50 @3 (56.7% vs. 56.2%):                 person boxes with the Hungarian algorithm and retain pairs
prioritizing top-3 recall (P2 features, 2.5× ball weighting)               with IoU ≥ 0.30. Coverage is the fraction of 190,333 test an-
over standalone AP50 (31.8% vs. 38.8%), it delegates false-                notations matched. For matched players, we measure pelvis-
positive rejection to downstream tracking and VLM verifica-                relative mean per-joint position error (MPJPE) over 22 joints
tion (Sec. 3.5).                                                           and per-vertex error (PVE) over 10,475 SMPL-X vertices
                                                                           (mean Euclidean distances), plus camera-space pelvis er-
2D person detection and roles. For 2D persons                              ror. We omit PVE for SMPL meshes due to their different
(AP50 /AR50 @100), Soccer4D ranks first on SNv3                            topology.
(94.0%/96.0%) and WorldPose (96.7%/98.6%)—
beating SoccerMaster (78.9%/87.2%, 93.5%/97.8%)                            Results. Only Soccer4D uses WorldPose supervision
at 1.8× speed (64.0 vs. 36.2 FPS)—and second in AP50                       (Sec. 4.1). It achieves 44.2 mm PVE at 99.2% coverage
on unseen GSR (90.5% vs. 92.2%). On 3-class roles,                         on the full test set (Tab. 3). The stress test covers the 5,000


                                                                       7

                 1521            1531                      1541                       1551                        1561
Video
4D replay




             3
                                                                                                                        Reconstruction
Height (m)




                                                                                              No GT
             2                                                                                                          Ground truth
             1

             0
             0s         0.24 s                 0.64 s                   1.04 s                    1.44 s                       1.84 s    2.0 s

Figure 5. A throw-in on ISSIA-Soccer (cam1, frames 1515–1565, 25 fps). Yellow rings mark the ball in each video crop and the matching
4D replay. Trails and heights compare the reconstruction with ground truth, which is missing for frames 1548–1551.


                                               MAE (m)↓                                                All 706 labels       265 shared labels
Method                           All heights       Low      High        Method                        Covered↑ R@1 m↑ Mean↓              P90↓
Fixed 0.11 m                       0.385           0.093    1.562       Soccer4D                    551 (78.0%)    13.7%     3.195       5.840
Soccer4D                           0.217           0.128    0.574       codex (GPT 6.3 astra) alone 702 (99.4%)    86.8%     0.374       0.705
Codex (GPT 6.3 astra) alone        0.227           0.119    0.665
                                                                        Event plans from codex (GPT 6.3 astra)
                                                                        Fit-g (arcs + rolls)        271 (38.4%)   35.1%      0.349       0.849
Table 4. Ball height on Dual-View Broadcast. Mean absolute              Fusion + review             702 (99.4%)   90.1%      0.326       0.613
error (MAE) on 3,528 frames; Low ≤ 0.50 m, High > 0.50 m.
                                                                        Table 5. 3D ball position on ISSIA-Soccer. 1 m 3D recall (R@1 m;
                                                                        missing count as misses) and mean/90th-percentile errors (m).
player instances with the highest Soccer4D PVE in 1,000
high-error frames from one match. The two rows labeled
codex (GPT 6.3 astra) evaluate visual pose estimation alone             arcs and rolls between touches and bounces identified by
and refinement of Soccer4D poses. On this subset, refine-               Codex. Fusion combines these fits with Soccer4D and con-
ment lowers Soccer4D’s PVE from 104.34 to 103.20 mm.                    tact cues (Sec. 3.3). Reprojection review corrects visibility,
                                                                        centers and heights. Codex fills remaining gaps.
4.4. Ball Height Prediction
                                                                           Depth errors limit Soccer4D to 13.7% recall at 1 m
For all 3,708 labeled frames of the held-out Dual-View                  (3.195 m mean error). Fit-g averages 0.349 m but covers
Broadcast match, Codex estimates ball center height directly            only 38.4%. Fusion + review covers 702/706 labels (99.4%)
from unmarked broadcast images, without detections, tracks              and reaches 90.1% recall (251/271 Fit-g labels and 385/431
or camera parameters. Each target is shown with full frames             others) vs. 86.8% for Codex. Fusion’s mean/P90 errors
from 0.40 and 0.16 s earlier when available. We freeze all              (0.326/0.613 m) are lowest on the 265 shared labels. Fig. 5
estimates before selecting the 3,528 frames (95.15%) with               shows the ball and players after joint refinement.
valid Soccer4D predictions (Sec. 4.1). Before trajectory fit-
ting, mean absolute error (MAE) on these frames is 0.227 m              5. Conclusion
for Codex and 0.217 m for Soccer4D (Tab. 4).
                                                                        We presented Soccer4D, a monocular 4D reconstruction sys-
4.5. 3D Ball Position Estimation                                        tem coupling specialist perception and physics solvers with
We evaluate ISSIA-Soccer [8, 13] views cam1 and cam2                    vision-language reasoning to recover 3D ball paths and artic-
                                                                        ulated players. Closing the loop among semantic planning,
separately. Excluding 57 labels with cross-view inconsisten-            physics auditing, and visual refinement outperforms stan-
cies or 3D jumps leaves 706 for all methods (Tab. 5). On                dalone perception, physics, and VLM baselines. Beyond
seven detector-selected clips, Soccer4D back-projects box               tackling dense occlusions and real-time efficiency, pairing
centers at predicted heights using estimated cameras. Codex             metric 3D solvers with semantic visual reasoning offers a
alone calibrates from pitch lines and back-projects centers             general paradigm for 4D understanding of dynamic multi-
and heights interpolated between keyframes. Fit-g [11] fits             agent scenes.


                                                                    8

References                                                                      Proceedings of the IEEE/CVF Conference on Computer Vi-
                                                                                sion and Pattern Recognition (CVPR), pages 14953–14962,
 [1] Noâm Boussouf, Adrien Maglo, Mohamed Chaouch, and                         2023.
     Hideo Saito. Volley3D: Unified 3D full-sequence re-
                                                                           [13] Marc Gutiérrez-Pérez and Antonio Agudo. SoccerNet-v3D:
     construction from monocular broadcasts. arXiv preprint
                                                                                Leveraging sports broadcast replays for 3D scene understand-
     arXiv:2610.38358, 2026.
                                                                                ing. In Proceedings of the IEEE/CVF Conference on Com-
 [2] Zhongang Cai, Wanqi Yin, Ailing Zeng, Chen Wei, Qing-                      puter Vision and Pattern Recognition Workshops (CVPRW),
     ping Sun, Yanjun Wang, Hui En Pang, Haiyi Mei, Mingyuan                    pages 6024–6033, 2025.
     Zhang, Lei Zhang, Chen Change Loy, Lei Yang, and Ziwei
                                                                           [14] Marc Gutiérrez-Pérez and Antonio Agudo. PnLCalib: Sports
     Liu. SMPLer-X: Scaling up expressive human pose and shape
                                                                                field registration via points and lines optimization. Computer
     estimation. In Advances in Neural Information Processing
                                                                                Vision and Image Understanding, 267:104712, 2026.
     Systems, pages 11454–11468, 2023.
                                                                           [15] Hamed Hamzeh. AISoccerCoach: Contact-anchored ball
 [3] Jordan Calandre, Renaud Péteri, Laurent Mascarilla, and
                                                                                mapping. Project report, https : / / hamedhamzeh .
     Benoı̂t Tremblais. Extraction and analysis of 3D kinematic
                                                                                github . io / projects / contact - anchored -
     parameters of table tennis ball from a single camera. In Inter-
                                                                                soccer-ball-mapping/, n.d.
     national Conference on Pattern Recognition (ICPR), pages
     9468–9475, 2021.                                                      [16] Tianjian Jiang, Johsan Billingham, Sebastian Müksch, Juan J.
                                                                                Zarate, Nicolas Evans, Martin R. Oswald, Marc Pollefeys,
 [4] Jianhui Chen and James J. Little. Sports camera calibration
                                                                                Otmar Hilliges, Manuel Kaufmann, and Jie Song. WorldPose:
     via synthetic data. In Proceedings of the IEEE/CVF Confer-
                                                                                A World Cup dataset for global 3D human pose estimation.
     ence on Computer Vision and Pattern Recognition Workshops
                                                                                In European Conference on Computer Vision (ECCV), pages
     (CVPRW), pages 2497–2504, 2019.
                                                                                343–362, 2024.
 [5] Yen-Jui Chu, Jheng-Wei Su, Kai-Wen Hsiao, Chi-Yu Lien,
     Shu-Ho Fan, Min-Chun Hu, Ruen-Rone Lee, Chih-Yuan Yao,                [17] Glenn Jocher and Jing Qiu.               Ultralytics YOLO11.
     and Hung-Kuo Chu. Sports field registration via keypoints-                 Software, https : / / github . com / ultralytics /
     aware label condition. In Proceedings of the IEEE/CVF Con-                 ultralytics, 2024.
     ference on Computer Vision and Pattern Recognition Work-              [18] Glenn Jocher, Ayush Chaurasia, and Jing Qiu. Ultra-
     shops (CVPRW), pages 3523–3530, 2022.                                      lytics YOLOv8. Software, https://github.com/
 [6] Anthony Cioppa, Adrien Deliège, Silvio Giancola, Bernard                  ultralytics/ultralytics, 2023.
     Ghanem, and Marc Van Droogenbroeck. Scaling up Soccer-                [19] Glenn Jocher, Jing Qiu, Mengyu Liu, Shuai Lyu, Fatih Ca-
     Net with multi-view spatial localization and re-identification.            gatay Akyon, and Muhammet Esat Kalfaoglu. Ultralytics
     Scientific Data, 9(1):355, 2022.                                           YOLO26: Unified real-time end-to-end vision models. arXiv
 [7] Mingyu Ding, Zhenfang Chen, Tao Du, Ping Luo, Josh Tenen-                  preprint arXiv:2606.03748, 2026.
     baum, and Chuang Gan. Dynamic visual reasoning by learn-              [20] Angjoo Kanazawa, Michael J. Black, David W. Jacobs, and
     ing differentiable physics models from video and language.                 Jitendra Malik. End-to-end recovery of human shape and
     In Advances in Neural Information Processing Systems, pages                pose. In Proceedings of the IEEE Conference on Computer
     887–899, 2021.                                                             Vision and Pattern Recognition (CVPR), pages 7122–7131,
 [8] Tiziana D’Orazio, Marco Leo, Nicola Mosca, Paolo Spagnolo,                 2018.
     and Pier Luigi Mazzeo. A semi-automatic system for ground             [21] Simon Khan, Laurent Gajny, Jennyfer Lecompte, and
     truth generation of soccer video sequences. In Proceedings of              Sébastien Laporte. Field Converter: Geometry-initialized
     the IEEE International Conference on Advanced Video and                    temporal residual refinement for world-grounded player
     Signal Based Surveillance (AVSS), pages 559–564, 2009.                     pose estimation from soccer broadcasts. arXiv preprint
 [9] Shubham Goel, Georgios Pavlakos, Jathushan Rajasegaran,                    arXiv:2609.10498, 2026.
     Angjoo Kanazawa, and Jitendra Malik. Humans in 4D: Recon-             [22] Zhihao Li, Jianzhuang Liu, Zhensong Zhang, Songcen Xu,
     structing and tracking humans with transformers. In Proceed-               and Youliang Yan. CLIFF: Carrying location information
     ings of the IEEE/CVF International Conference on Computer                  in full frames into human pose and shape estimation. In
     Vision (ICCV), pages 14783–14794, 2023.                                    European Conference on Computer Vision (ECCV), 2022.
[10] Thomas Gossard, Andreas Ziegler, and Andreas Zell. TT3D:              [23] Yang Liu, Dawei Liang, Qingming Huang, and Wen Gao. Ex-
     Table tennis 3D reconstruction. In Proceedings of the                      tracting 3D information from broadcast soccer video. Image
     IEEE/CVF Conference on Computer Vision and Pattern                         and Vision Computing, 24(10):1146–1162, 2006.
     Recognition Workshops (CVPRW), pages 5867–5877, 2025.                 [24] Andrii Maksai, Xinchao Wang, and Pascal Fua. What play-
[11] Łukasz Grad, Krzysztof M. Czajkowski, and Aliaksandr                       ers do with the ball: A physically constrained interaction
     Varashylau. Physics-based 3D ball trajectory reconstruction                modeling. In Proceedings of the IEEE Conference on Com-
     from monocular soccer video: A multi-model benchmark.                      puter Vision and Pattern Recognition (CVPR), pages 972–981,
     In Proceedings of the IEEE/CVF Conference on Computer                      2016.
     Vision and Pattern Recognition Workshops (CVPRW), pages               [25] Xiaohan Nie, Shixing Chen, and Raffay Hamid. A robust and
     9940–9948, 2026.                                                           efficient framework for sports-field registration. In Proceed-
[12] Tanmay Gupta and Aniruddha Kembhavi. Visual program-                       ings of the IEEE/CVF Winter Conference on Applications of
     ming: Compositional visual reasoning without training. In                  Computer Vision (WACV), pages 1936–1944, 2021.


                                                                       9

[26] Georgios Pavlakos, Vasileios Choutas, Nima Ghorbani, Timo                   ings of the IEEE/CVF Conference on Computer Vision and
     Bolkart, Ahmed A. A. Osman, Dimitrios Tzionas, and                          Pattern Recognition Workshops (CVPRW), pages 3472–3480,
     Michael J. Black. Expressive body capture: 3D hands,                        2022.
     face, and body from a single image. In Proceedings of                  [38] Dmitrii Vorobev, Artem Prosvetov, and Karim Elhadji Daou.
     the IEEE/CVF Conference on Computer Vision and Pattern                      Real-time soccer ball localization with a single camera. Pat-
     Recognition (CVPR), pages 10967–10977, 2019.                                tern Recognition and Image Analysis, 36(2):354–361, 2026.
[27] Puntawat Ponglertnapakorn and Supasorn Suwajanakorn.                   [39] Jinwang Wang, Chang Xu, Wen Yang, and Lei Yu. A normal-
     Where is the ball: 3D ball trajectory estimation from 2D                    ized Gaussian Wasserstein distance for tiny object detection.
     monocular tracking. In Proceedings of the IEEE/CVF Confer-                  arXiv preprint arXiv:2110.13389, 2021.
     ence on Computer Vision and Pattern Recognition Workshops              [40] Yufu Wang, Ziyun Wang, Lingjie Liu, and Kostas Daniilidis.
     (CVPRW), pages 6168–6177, 2025.                                             TRAM: Global trajectory and motion of 3D humans from
[28] Jiayuan Rao, Haoning Wu, Chang Liu, Yanfeng Wang, and                       in-the-wild videos. In European Conference on Computer
     Weidi Xie. MatchTime: Towards automatic soccer game com-                    Vision (ECCV), pages 467–487, 2024.
     mentary generation. In Proceedings of the Conference on Em-            [41] Chen Yang, Shenxiang Zeng, Haoyang Zhao, Zhouyuan
     pirical Methods in Natural Language Processing (EMNLP),                     Xu, Youquan He, Haoyu Li, Mingyi Deng, Jiansheng Fan,
     pages 1671–1685, 2024.                                                      and Chen Wang. PhysMind: From video to executable
[29] Konstantinos Rematas, Ira Kemelmacher-Shlizerman, Brian                     worlds for training-free physical reasoning. arXiv preprint
     Curless, and Steve Seitz. Soccer on your tabletop. In Pro-                  arXiv:2608.04575, 2026.
     ceedings of the IEEE Conference on Computer Vision and                 [42] Haolin Yang, Jiayuan Rao, Haoning Wu, and Weidi Xie.
     Pattern Recognition (CVPR), pages 4738–4747, 2018.                          SoccerMaster: A vision foundation model for soccer under-
[30] Davis Rempe, Tolga Birdal, Aaron Hertzmann, Jimei Yang,                     standing. In Proceedings of the IEEE/CVF Conference on
     Srinath Sridhar, and Leonidas J. Guibas. HuMoR: 3D human                    Computer Vision and Pattern Recognition (CVPR), pages
     motion model for robust pose estimation. In Proceedings of                  21549–21560, 2026.
     the IEEE/CVF International Conference on Computer Vision               [43] Jianwei Yang, Hao Zhang, Feng Li, Xueyan Zou, Chunyuan
     (ICCV), pages 11488–11499, 2021.                                            Li, and Jianfeng Gao. Set-of-Mark prompting unleashes
[31] Jinchang Ren, Ming Xu, James Orwell, and Graeme A. Jones.                   extraordinary visual grounding in GPT-4V. arXiv preprint
     Real-time modeling of 3-D soccer ball trajectories from multi-              arXiv:2310.11441, 2023.
     ple fixed cameras. IEEE Transactions on Circuits and Systems
                                                                            [44] Vickie Ye, Georgios Pavlakos, Jitendra Malik, and Angjoo
     for Video Technology, 18(3):350–362, 2008.
                                                                                 Kanazawa. Decoupling human and camera motion from
[32] Soyong Shin, Juyong Kim, Eni Halilaj, and Michael J. Black.
                                                                                 videos in the wild. In Proceedings of the IEEE/CVF Confer-
     WHAM: Reconstructing world-grounded humans with accu-
                                                                                 ence on Computer Vision and Pattern Recognition (CVPR),
     rate 3D motion. In Proceedings of the IEEE/CVF Conference
                                                                                 pages 21222–21232, 2023.
     on Computer Vision and Pattern Recognition (CVPR), pages
                                                                            [45] Yian Zhao, Wenyu Lv, Shangliang Xu, Jinman Wei,
     2070–2080, 2024.
                                                                                 Guanzhong Wang, Qingqing Dang, Yi Liu, and Jie Chen.
[33] Vladimir Somers, Victor Joos, Anthony Cioppa, Silvio Gi-
                                                                                 DETRs beat YOLOs on real-time object detection. In Pro-
     ancola, Seyed Abolfazl Ghasemzadeh, Floriane Magera,
                                                                                 ceedings of the IEEE/CVF Conference on Computer Vision
     Baptiste Standaert, Amir M. Mansourian, Xin Zhou,
                                                                                 and Pattern Recognition (CVPR), pages 16965–16974, 2024.
     Shohreh Kasaei, Bernard Ghanem, Alexandre Alahi, Marc
                                                                            [46] Yi Zhou, Connelly Barnes, Jingwan Lu, Jimei Yang, and Hao
     Van Droogenbroeck, and Christophe De Vleeschouwer. Soc-
                                                                                 Li. On the continuity of rotation representations in neural
     cerNet game state reconstruction: End-to-end athlete track-
                                                                                 networks. In Proceedings of the IEEE/CVF Conference on
     ing and identification on a minimap. In Proceedings of
                                                                                 Computer Vision and Pattern Recognition (CVPR), pages
     the IEEE/CVF Conference on Computer Vision and Pattern
                                                                                 5745–5753, 2019.
     Recognition Workshops (CVPRW), pages 3293–3305, 2024.
[34] Chi Su, Xiaoxuan Ma, Jiajun Su, and Yizhou Wang. SAT-
     HMR: Real-time multi-person 3D mesh estimation via scale-
     adaptive tokens. In Proceedings of the IEEE/CVF Conference
     on Computer Vision and Pattern Recognition (CVPR), pages
     16796–16806, 2025.
[35] Dı́dac Surı́s, Sachit Menon, and Carl Vondrick. ViperGPT: Vi-
     sual inference via python execution for reasoning. In Proceed-
     ings of the IEEE/CVF International Conference on Computer
     Vision (ICCV), pages 11888–11898, 2023.
[36] Jonas Theiner and Ralph Ewerth. TVCalib: Camera calibra-
     tion for sports field registration in soccer. In Proceedings of
     the IEEE/CVF Winter Conference on Applications of Com-
     puter Vision (WACV), pages 1166–1175, 2023.
[37] Gabriel Van Zandycke and Christophe De Vleeschouwer. 3D
     ball localization from a single calibrated image. In Proceed-


                                                                       10

                              Soccer4D: Monocular Match Reconstruction
                        via Specialist Perception and Vision-Language Reasoning
                                          Supplementary Material
(a) World Cup Final (50 fps, no GT): initial 4D fit vs. 2-round visual review                            1,427 joints: 6.51 → 1.56 px | 11 contacts ≤0.18 m
              229 · High trap          370 · Mid. volley             750 · Cross pass                  834 · Goal shot               841 · Diving GK
Video
Initial fit
Reviewed




(b) ISSIA throw-in (Fig. 5)                                (c) Visual review sheets inspected by the VLM (World Cup Final)
              1521 Throw             1551 Strike                           Each triplet: Source crop | 22-joint skeleton | WebGL2 render
Video




                                                                   f834 striker (p41) · shot contact                f835 striker (p41) · follow-through
Initial
Reviewed




                                                                     f840 GK (p28) · dive launch                      f843 GK (p28) · full dive & ball
                                                             Left limbs        Right limbs                                 ISSIA (b): 233 joints 7.95 → 0.82 px

Figure S1. Iterative visual review improves 4D poses, kits, and contacts. (a) On the 2022 World Cup Final broadcast (50 fps, no GT),
initial 4D fits miss the raised trapping leg (229), place the ball behind the volleying player (370), under-extend the finishing leg (834), and
collapse the diving goalkeeper (841); two review rounds align all actions and pull all 11 contacts to ≤ 0.18 m (1,427 reviewed joints: median
residual drops from 6.51 to 1.56 px). (b) On the ISSIA-Soccer throw-in (Fig. 5), review raises the thrower’s hands overhead (1521) and
aligns the return kick (1551; 233 joints: 7.95 → 0.82 px). (c) Review triplets inspected by the VLM on the World Cup clip for the striker
(f834, f835) and diving goalkeeper (f840, f843). These 2D residuals measure image fitting rather than independent 3D pose accuracy.
A. Iterative Visual Review and Joint 4D Refine-                                 Four-sheet visual comparison and sparse patches. We
    ment                                                                        split the shot into 60-frame windows and run up to two
                                                                                rounds. In each window, the VLM inspects four original-
                                                                                camera sheets: (1) broadcast frames paired with We-
This supplement details our closed-loop visual review
                                                                                bGL2 renders (plus grass-edge strips to spot turf artifacts),
(Sec. A), showcases a 17.6 s broadcast play across a cam-
                                                                                (2) player crops pairing the video, projected 22-joint skele-
era cut (Sec. B), gives implementation details (Sec. C), and
                                                                                ton (yellow left, blue right), and WebGL2 render (Fig. S1c),
presents extended ablations and visuals (Sec. D).
                                                                                (3) per-frame ball crops with projected crosshairs to reject
   Single-pass planning produces a solid initial 4D scene,                      boots, chalk, or spare balls, and (4) a player grid for kit col-
yet broadcast-view renders often reveal subtle errors—such                      ors and track breaks, with optional detail frames for
as low arms on a throw-in, a kicking foot behind the ball, or                   fast actions. Rather than predicting 3D coordinates directly,
an ID swap after players cross. Soccer4D closes this loop by                    the VLM outputs a sparse JSON patch (or {} if clean) listing
comparing WebGL2 renders against the original video and                         only needed edits: visible 2D joint pixels, verified ball cen-
jointly refining all players and the ball.                                      ters, occluded/offscreen flags, contacts, front/behind depth


                                                                          11

                                        Shot 1 (frames 001–600): clearance & build-up                                   Shot 2 (frames 601–878): final pass & goal
                  040 · GK clear                 229 · High trap               518 · Flick pass                 750 · Cross pass                834 · Goal shot
Video
Orig. 4D
Free-view




             15                    14.45 m clearance                   Cut (f601)          Ball height z(t)
Height (m)




                                                                                           11 player contacts
             10                                                                            Occluded (33 f)

              5

              0
               0s                      4s                   8s                  12 s                    16 s           Top-down pitch path (cyan: Shot 1, gold: Shot 2 → goal)

Figure S2. Long-horizon 4D reconstruction across a broadcast camera cut (2022 World Cup Final, 878 frames, 17.56 s at 50 fps).
Top three rows: Five moments spanning the goalkeeper clearance (040), high trap (229), midfield flick (518), through-pass after the
frame-601 cut (750), and left-footed finish past the diving goalkeeper (834), shown as original video, pixel-aligned broadcast-view 4D
renders, and novel free-viewpoint 3D close-ups with cyan ball trails. Bottom left: Reconstructed ball height z(t) peaking at 14.45 m with 11
verified contacts (purple diamonds), 33 occlusion-estimated frames (shaded), and the frame-601 cut (red dashed). Bottom right: Top-down
105×68 m pitch map tracing Shot 1 (cyan) and Shot 2 (gold) into the net.

order, kit/ID links, and undo keys (remove).                                                      • Smoothness and gravity (Ldyn ):                  penalizes
                                                                                                    joint/orientation jitter and non-ballistic ball acceler-
Joint 4D player–ball optimization. Merged patches are                                               ation (−9.81 ez /f 2 ), breaking stencils at contacts,
always re-applied from the same initial perception out-                                             bounces, and cuts.
puts so edits remain reversible. Keeping SMPL-X bone                                              Fig. S1 shows two rounds fixing severe arm and leg errors.
lengths fixed, we optimize per-observation SO(3) rotation                                         Reviewed links reconnect occluded tracks via SO(3) inter-
residuals ∆ω k ∈ R22×3 around the native mesh (Rlock =
                                                                                                  polation with preserved foot clearance, while a ground-only
Rnative
  k     exp(∆ω k )) and pelvis shifts ∆pk ∈ R3 , jointly                                          turf mosaic fuses foreground-masked, excess-green-filtered
with 3D ball offsets ∆Xt ∈ R3 , over 260 cosine-decayed                                           frames by temporal median and Gaussian hole filling so
Adam steps minimizing four intuitive terms:                                                       geometric pitch lines and goals render without player ghosts.

                      Ljoint = Limg + Lcontact + Lreg + Ldyn .                      (S1)          B. Long-Horizon 4D Broadcast Reconstruction
• Image alignment (Limg ): pulls projected joints to VLM-                                         Beyond the short 0.8–2.0 s plays in Fig. 1 and Fig. 5, Fig. S2
  marked 2D pixels (relaxing mesh priors over ±0.16 s),                                           tests Soccer4D on an 878-frame (17.56 s, 50 fps) World Cup
  aligns the ball to reviewed/detected centers (2× weight                                         Final counter-attack featuring 40 tracked actors, a 14.45 m
  on reviewed centers, with k1 ), and adds a bidirectional                                        goalkeeper clearance, one-touch midfield passes, a hard cam-
  turf-chroma silhouette loss keeping limbs inside the player                                     era cut at frame 601, and a diving-keeper finish. Across
  mask.                                                                                           the 878 frames, 845 ball centers are directly observed (619
• Contacts and depth order (Lcontact ): pulls the striking                                        detector, 226 visual review) and 33 occluded frames are esti-
  joint to 0.145 m from the 3D ball center at confirmed                                           mated from dynamics. Flagging the frame-601 cut cleanly
  touches and enforces a 0.22 m ray margin for front/behind                                       breaks temporal smoothness while simultaneous identity
  occlusion order.                                                                                links resolve track ID swaps across the cut. Two review
• Pose, ground, and ball priors (Lreg ): regularizes ro-                                          rounds (1,427 joint landmarks) reduce median 2D joint resid-
  tations toward native/initial poses, bounds pelvis drift                                        ual from 6.51 to 1.56 px, lower silhouette cost from 12.12
  and knee twist, grounds the lowest sole, and enforces                                           to 5.26, reach 0.185 px median ball reprojection error, and
  zt ≥ 0.11 m (0.11 m at bounces).                                                                tighten all 11 ball–foot contact center distances from up to


                                                                                           12

 (a) Wide-view overview (f754–878: final cross & goal)                    (b) Event close-ups (f760 occl., f834 shot, f860 goal line)




 (c) 2D ball curves & noisy heights (K:749, K:834, B:860)                 (d) Projected SMPL-X skeletons (p28 diving GK glitch f843)




Figure S3. Multimodal VLM event planning pack on the 2022 World Cup Final (Chunk 5/5, frames 679–878). Each ∼4.5 s window
pairs a numeric brief with four compact sheets: (a) wide-view frames for team colors and pan, (b) zoomed event crops capturing the defender
occlusion (f760), left-footed finish (f834), diving keeper (f839), and goal-line bounce (f860), (c) 2D ball curves (ut , vt ) and noisy height
priors highlighting velocity kinks at K:749, K:834, and B:860, and (d) projected SMPL-X skeletons flagging the diving goalkeeper’s
initial pose collapse (p28, f843).

1.34 m down to 0.13–0.18 m. These metrics measure inter-                      Module        Key Configuration and Hyperparameters
nal video fit rather than independent 3D GT; unanchored                       Stage 1       YOLO11x+P2–P5 (57.8 M), 736×1280, BF16, 40 ep × 600
                                                                                            steps, batch 128 (8×A800), AdamW (2-ep warmup); LRs
high spans (e.g., frames 44–224) remain visibly flagged for                                 2.5×10−4 /10−3 /5×10−4 (backbone/det/mesh). Det: box
depth uncertainty.                                                                          7.5, cls 0.5 ([2.5, 1, 2, 1.8]), DFL 1.5, NWD 2.0
                                                                                            (C=12 px). Mesh: 7×7 RoIAlign (P2–P4, 1.1×), 3-layer
                                                                                            Transformer (d=512, 8 heads), Href =1.70 m, global wt 0.25
C. Additional Method and Implementation De-                                                 (w3D =50, wlogZ =wrel =15, w2D =10, wbox =8).
    tails                                                                     Stage 2       Frozen FPN + 96/384 px crops + 2-layer causal GRU (25 f,
                                                                                            hidden 128, embed 256, drop 0.2, prior 0.2 m); 65 ep (patience
C.1. Calibration and Perception Training Recipe                                             15), batch 512, AdamW 5×10−4 , L3D , 3-seed mean.
                                                                              Ball & Plan Sparse trust-region LS; Fit-g span ≥ 8 f and ≥ 0.36 s; ∼4.5 s
Chalk refinement and radial distortion gate. After                                        windows (1 s overlap); review gate: RMSE > 8 px,
screening PnLCalib [14] (Sec. 3.1), two-stage Levenberg–                                  g∈/ (6.45, 11.75) m/s2 , or roll with ht ≥ 0.9 m for
                                                                                          ≥ 0.32 s.
Marquardt aligns projected pitch lines to orientation-
                                                                              Review Fit    60-frame windows, ≤ 2 rounds, 260 Adam steps (cosine); LRs
matched chalk distance maps (Huber scale 20 px, then 4 px                                   0.042 (∆ω), 0.019 (∆p, ∆X); contact 0.145 m; depth
on thinned centerlines). On static cameras, a spatially bal-                                order 0.22 m.

anced 25% tile fold (covering center and borders) is held                 Table S1. Summary of architecture and solver hyperparame-
out before fitting; radial distortion k1 is kept only if chalk            ters.
RMSE improves by ≥ 3% on both full and held-out sets
with ≤ 0.05 px border degradation. On moving cameras,                      causal GRU. Subpixel centering subtracts the temporal me-
forward–backward Lucas–Kanade background flow bridges                      dian background (restoring luminance on chalk crossings)
uncalibrated gaps and distributes drift linearly to the next               or suppresses local turf, falling back under player overlap or
valid anchor.                                                              low SNR.

                                                                           C.2. Ball Trajectory Fusion and Kinematic Smooth-
Perception architecture and losses. Tab. S1 summarizes
                                                                                 ing
the exact configurations for Stage 1 (4-class detection +
focal-invariant SMPL-X mesh head) and Stage 2 (causal                      Adaptive Fit-g weighting and flight fallback. Fig. S5
ball height head). Adding stride-4 P2 to YOLO11x retains                   shows why single-view free flight is scale-ambiguous with-
> 93% of COCO pretrained weights while doubling resolu-                    out a contact height. In global fusion (Sec. 3.3), each ac-
tion for 6–12 px balls; the Gaussian NWD auxiliary loss [39]               cepted Fit-g arc gets adaptive noise scales from its repro-
gives smooth gradients even on non-overlapping ball boxes.                 jection quality qr = (1 + (RMSE/3)2 )−1/2 , gravity quality
                                                                           qg = (1 + |gfit − 9.81|/4.5)−1 , and VLM trust τ ∈ (0, 1]:
Stage 2 pools frozen FPN features on two crop scales (includ-
ing a 4-row vertical P3 strip capturing airborne turf shad-                                  0.08                                 0.35
ows) and fuses them with ray geometry inside a 25-frame                         σz =                        ,       σxy =                      ,        (S2)
                                                                                        max(0.20, qr qg τ )                   max(0.25, qr τ )


                                                                     13

                          Broadcast crop         Codex alone (2-rd)          Soccer4D (raw)          Soccer4D + Codex          Ground-truth SMPL-X

 Rank #3
 Bicycle kick
 (Success)
 ΔPVE: -606 mm                               614.0 mm                   822.2 mm                  216.5 mm                    Reference


 Rank #7
 Reaching lunge
 (Success)
 ΔPVE: -458 mm                               687.7 mm                   701.9 mm                  243.5 mm                    Reference


 Rank #13
 Prone on turf
 (Success)
 ΔPVE: -445 mm                               817.5 mm                   589.5 mm                  144.3 mm                    Reference


 Rank #276
 Occluded player
 (Failure)
 ΔPVE: +266 mm                               626.0 mm                   217.7 mm                  483.6 mm                    Reference

Figure S4. Qualitative 3D player meshes on the WorldPose 5,000-instance stress test. Columns compare the broadcast crop, Codex alone
(after 2 review rounds), raw Soccer4D, Soccer4D + Codex, and GT SMPL-X (pelvis-aligned orthographic view; PVE in mm). Top three
rows (successes): On extreme poses (bicycle kick, lunge, prone player), review corrects severe orientation flips in raw Soccer4D and cuts
PVE by 445–606 mm. Bottom row (failure): Heavy occlusion by a foreground defender misleads review (+266 mm PVE).

                 Camera                    Scaled flight                     Method                  Cov. (%) MPJPE PA-MPJPE              PVE    Pelvis
                                                                             All 5,000 stress-test instances (matching Tab. 3)
                                                                             Codex alone (initial)         90.4 235.16         140.19   288.66   12.82
                                           Ground contact
            Shared rays
                                                                             Codex alone (round 1)         95.9 180.46         125.46   212.53    9.23
                                                                             Codex alone (round 2)         96.1 179.57         125.43   211.15    8.79
           Pitch                                                             Soccer4D                     100.0    90.32        61.12   104.34    1.92
                                                                             Soccer4D + Codex             100.0    88.65        60.94   103.20    1.92
Figure S5. Monocular scale ambiguity in free flight. Scaling                 Common-matched 4,805 instances (identical players for all methods)
a zero-drag parabola toward the camera center (orange, 0.68×)                Codex alone (round 2)   100.0 179.57          125.43 211.15        8.79
                                                                             Soccer4D                100.0    89.79         60.79 103.61        1.82
keeps every sample on the viewing rays of the ground-anchored
                                                                             Soccer4D + Codex        100.0    87.99         60.56 102.34        1.82
flight (teal); one contact height (z = 0.11 m) breaks this ambiguity.
                                                                             Table S2. WorldPose stress-test breakdown. MPJPE, PA-MPJPE,
with tighter σz = 0.04/ max(0.35, qr τ ) on verified rolls.                  and PVE in mm; pelvis in m. On the 440 reviewed edits, mean
Learned heights use a soft Huber scale (σ = 0.90 m, or                       PVE drops from 206.35 to 193.33 mm (−13.02 mm).
0.38 m on released rolls), while ballistic smoothness targets
−9.81 ez /f 2 and breaks across contacts and camera jumps                    over ±0.20 s. Fig. S3 shows the four planning sheets in-
> 2.5◦ /frame. When Fit-g rejects a long contact-bounded                     spected by the VLM on Chunk 5 of the World Cup clip
flight (1–5 s), an 8-parameter endpoint-preserving fallback                  (Fig. S2).
(subframe delays, drag, lateral bend/skew, gravity asymme-
try) is fitted with and without heights; their max separation                D. Extended Quantitative Analysis and Visual-
(hypothesis gap m) flags depth uncertainty without fab-                          izations
ricating hard measurements. Rapid bounces (≤ 0.38 s) use a
dedicated gravity-locked micro-bounce cascade.                               D.1. WorldPose Stress Test and Broadcast Ball
                                                                                  Height
Kinematic SO(3) smoothing and VLM pack. For play-                            WorldPose 5,000-instance stress test. In Tab. 3, the stress
ers (Sec. 3.4), we reject 1–3 frame spikes against flank-                    test takes the 5,000 matched instances with highest raw
ing geodesic midpoints—preserving dives/slides longer than                   Soccer4D PVE (≥ 59.05 mm) across 1,000 hard FRA MOR
3 frames—and run 6 passes of intrinsic SO(3) binomial                        frames (no boxes, ranks, or GT shown). Tab. S2 shows
smoothing ([0.25, 0.5, 0.25]). At confirmed kicks with depth-                that: (1) two review rounds markedly improve Codex alone
verified balls, 5-DoF bounded leg IK adjusts only the striking               (288.7 → 211.1 mm PVE; cov. 90.4% → 96.1%), yet spe-
hip (±36◦ /10◦ /16◦ ), knee (±24◦ in [−0.03, 2.45] rad), and                 cialist perception remains > 2× better in PVE and 4.5×
ankle (±12◦ ), verifying sole clearance and cosine-blending                  better in depth (1.92 vs. 8.79 m); (2) the 4,805 common-


                                                                        14

(a) Multi-clip reprojection examples on ISSIA-Soccer (cam1 & cam2)                                         Soccer4D             Fit-g                 Fusion+rev       GT
 cam1 · 1533              cam1 · 1581                      cam1 · 1731                       cam2 · 1645                       cam2 · 1555                    cam2 · 1179




    High arc (z=2.75 m)         Airborne, no Fit-g            Low pass, no Fit-g               Lofted cross (3.78 m)                    Ground pass                Failure: high miss
       S4D: 8.44m                  S4D: 5.80m                   S4D: 2.89m                          S4D: 4.22m                          S4D: 3.26m                     S4D: miss
       Ours: 0.32m                Ours: 0.35m                   Ours: 0.08m                        Ours: 0.12m                          Ours: 0.05m                  Ours: 6.46m
(b) Cumulative 3D recall vs. error threshold (706 labels)                                             (c) R@1 m (%) by ball height regime
 100%                                                                                                100
                                                                                                                               87 90
                                                                                                                                                                                         79
  75%                                                                                                 75                                                                            71
                                                                   Fusion + review
                                                                   Codex alone
  50%                                                              Fusion (initial)                   50
                            1.0 m                                  Fit-g (arcs+rolls)
  25%                                                                                                 25
                                                                   Soccer4D
    0%                                                                                                  0
      0.0         0.5     1.0           1.5          2.0         2.5          3.0             3.5                       All                    Low ≤0.5m             Airborne >0.5m
                            3D Euclidean error threshold (m)                                                           (706)                      (390)                     (316)
Figure S6. ISSIA-Soccer multi-clip ball localization and error analysis. (a) Diverse cam1 and cam2 crops overlaid with projected
centers from Soccer4D (cyan), Fit-g (orange), Fusion + review (magenta), and GT (white square projected via our monocular camera).
Fusion + review recovers accurate 3D balls even without Fit-g (cam1 1581, cam2 1645), whereas cam2 1179 shows a failure on an
unanchored 5.22 m lofted ball with a missed detection (6.46 m error). (b) Cumulative 3D recall over all 706 filtered labels. (c) 1 m recall by
height regime: Fusion + review matches Codex on low balls (98.7% vs. 99.5%) and gains +8.2 pt on airborne balls (79.4% vs. 71.2%).

matched instances keep the same ranking (211.2 vs. 103.6                                                                         All labels (%, m)                   R@1 m (%)
vs. 102.3 mm); and (3) across the 440 edited instances (234                                   Method                   Cov. R@1m↑ Mean↓ P90↓ Low                                         High
improved, 206 regressed), mean PVE drops from 206.35                                          Filtered test set (706 labels; Low ≤ 0.5 m: 390, High > 0.5 m: 316)
to 193.33 mm (Fig. S4). On the full WorldPose test set,                                       Soccer4D             78.0       13.7 3.515 6.665 20.8                5.1
SMPLer-X-S32/L32/H32 (86.6/80.2/78.9 mm MPJPE) and                                            Fit-g (arcs+rolls) 38.4         35.1 0.348 0.807 49.2               17.7
                                                                                              Fusion (initial)     92.5       72.1 1.484 3.481 96.9               41.5
Multi-HMR (175.7 mm zero-shot at 1.7% cov.; 61.8 mm                                           Fusion + clip rev. 96.0         89.2 0.396 0.841 98.5               77.8
fine-tuned at 53.1% cov.) reinforce our P2–P4 design                                          Codex alone          99.4       86.8 0.648 1.311 99.5               71.2
                                                                                              Fusion + full rev. 99.4         90.1 0.501 0.948 98.7               79.4
(38.9 mm, 99.2% cov., 64 FPS), while close-up EMDB-1
favors generic Multi-HMR (72.0 mm).                                                           Unfiltered raw test set (all 763 labels, before excluding 57 GT defects)
                                                                                              Soccer4D             79.2      14.5 3.436 6.481 —                        —
                                                                                              Fit-g (arcs+rolls) 41.9        32.5 1.313 6.437 —                        —
                                                                                              Codex alone          99.1      80.3 1.128 3.987 —                        —
Dual-View Broadcast ball height. On the 3,528 paired                                          Fusion + full rev. 99.1        83.4 0.979 1.505 —                        —
frames (95.15% of 3,708 labels; 2,827 Low, 701 High;
                                                                                              Table S3. ISSIA-Soccer ablation, height split, and unfiltered
Tab. 4), Soccer4D beats Codex alone in tail error (P90 0.570                                  audit. Mean and P90 (m) use each method’s predicted frames
vs. 0.609 m; High P90 1.113 vs. 1.396 m) and < 0.5 m accu-                                    (Tab. 5 gives the 265-label common intersection).
racy (87.9% vs. 87.6%) at 64 FPS, with a 10k-clip-bootstrap
MAE gap of +0.011 m (95% CI [−0.011, +0.034] m).                                              mid-flight, and 51 frames (cam1 1792–1842) with multi-
                                                                                              meter jumps at camera-pair switches. Fusion + review still
D.2. ISSIA-Soccer Ablations and Filtering Audit                                               leads every baseline on all 763 unfiltered labels (83.4% vs.
Tab. S3 dissects our ISSIA-Soccer pipeline (Tab. 5). Raw                                      80.3% R@1 m; 1.505 vs. 3.987 m P90).
back-projection yields only 13.7% R@1 m due to ray-depth
amplification, while Fit-g is accurate (0.348 m) on just
38.4% of labels. Global fusion bridges active play (92.5%
cov., 72.1% R@1 m); clip review removes distractors (spare
balls, boots, flags) to reach 89.2% (0.396 m mean); filling
the 24 out-of-clip frames hits 99.4% cov. and 90.1% R@1 m
(88.5% cam1, 91.7% cam2), led by +8.2 pt over Codex
alone on airborne balls (Fig. S6c: 79.4% vs. 71.2%; P90
1.271 vs. 2.662 m).


Audit of the 57 excluded labels. We uniformly excluded
57 of 763 raw ISSIA-3D labels for cross-view defects: 6
frames (cam1/cam2 1598–1600) where cam2 GT froze


                                                                                        15

