<!-- source: library/preprints/arXiv/2026/2026 - Birdseye Full 3D Rally Reconstruction from Monocular Badminton Video - Zhang.pdf -->
<!-- item: https://arxiv.org/abs/2612.20641 -->
<!-- authors: Ciro Zhang -->
<!-- machine conversion from the stored PDF via pdftotext, 2026-12-21; equations, tables and figures are NOT preserved - consult the PDF for those -->

# Birdseye: Full 3D Rally Reconstruction from Monocular Badminton Video

                                                   Birdseye: Full 3D Rally Reconstruction from Monocular
                                                                      Badminton Video
                                                                                                          Ciro Zhang
                                                                                                      Harvard University
                                                                                                     Cambridge, MA, USA

                                         Abstract                                                                 are not always visible in multiple views, making direct triangula-
                                         A single broadcast camera can leave the depth of players and the         tion insufficient for reconstructing a complete rally. Thus an offline
                                         shuttle ambiguous. Birdseye reconstructs badminton rallies in court      teacher combines the available observations with geometric and
                                         coordinates from 2D detections in one calibrated view. It estimates      motion constraints to jointly fit the shuttle trajectory, player bodies,
                                         player joints, racket head positions, the shuttle trajectory, and hit    rackets, and hit events across the four views producing 3D supervi-
arXiv:2612.20641v2 [cs.CV] 15 Dec 2026




                                         events. An offline teacher fits geometric and motion constraints         sion from 1,308 rallies without manual 3D annotation. A student
                                         to four synchronized views, generating training targets for 1,308        then learns from these labels to reconstruct an entire rally feed-
                                         rallies without manual 3D annotation. A 6.6M-parameter student           forward, without per-rally optimization, using only 2D detections
                                         learns from these targets and uses one view at inference.                from the broadcast view.
                                            On held-out CCTV matches, Birdseye achieves a point-to-ray
                                         error of 8.4 cm across twelve body joints and 23.2 cm for the shuttle
                                         in a second camera. The strongest corresponding baselines reach
                                         16.1 cm for players and 232 cm for the shuttle. On DroneData, fine-
                                         tuning with 2D detections from two views on five separate matches
                                         reduces shuttle error from 90.9 cm to 36.4 cm. Birdseye features
                                         achieve 81.5% stroke classification accuracy on BFMD, compared
                                         with 76.8% for RGB video input under the same classifier. On 2,330
                                         FBBench questions, zero-shot Gemini 3.8 Flash reaches 77.1% ac-
                                         curacy with Birdseye coordinates supplied as text, compared with
                                         68.7% for video and 62.8% for 2D detections.
                                            Code is available at https://github.com/CiroZhang/Birdseye-v2.        Figure 1: Birdseye reconstructs a rally in 3D (left) from 2D de-
                                                                                                                  tections (bottom right) in a single broadcast view (top right).
                                         Keywords
                                         3D reconstruction, sports analytics, badminton, knowledge distilla-         We present: (1) Birdseye, a 6.6M-parameter student that recon-
                                         tion, multi-view supervision, video question answering                   structs complete rallies from a single broadcast view, predicting
                                                                                                                  24 joints per player, rackets, and shuttle positions in every frame,
                                         1   Introduction                                                         together with hit events; (2) a multi-view teacher pipeline that
                                         Badminton analysis depends on heavily spatial information, in-           processes synchronized CCTV footage and generates 3D labels for
                                         cluding where players move and how they perform strokes. Thus,           player bodies, rackets, the shuttle, and hit events; and (3) an evalua-
                                         reconstructing this information in metric 3D could support view-         tion of Birdseye’s reconstruction through cross-view consistency on
                                         independent visualization, stroke recognition, and analysis of player    held-out matches, as well as the usefulness of its 3D representation
                                         performance and health.                                                  for stroke classification and badminton video question answering
                                            A key challenge is recovering player and shuttle motion in the        on existing benchmarks.
                                         court coordinate frame from one camera view. Since much of the
                                         available badminton footage is recorded as a single broadcast view,      2    Related Work
                                         depth cannot be directly recovered from image observations alone.            3D reconstruction from monocular sports video. TT3D [9] recon-
                                         For players, although foot positions provide a useful constraint for     structs player poses and ball trajectories from monocular table
                                         estimating their locations on the court, occlusion and pose errors       tennis footage. It calibrates the camera from the table geometry
                                         can make these estimates oftentimes unreliable. The shuttle also         to place players, locates the ball at table bounces, and estimates
                                         presents a greater challenge as it can move freely above the court,      its velocity by minimizing trajectory reprojection error. Similarly,
                                         so its image position alone does not determine its depth. Training       Volley3D [2] uses court geometry to locate players’ feet and fits ball
                                         and evaluating methods for this task is also difficult because, to our   flights between estimated hand contacts or court bounces. Birdseye
                                         knowledge, no public badminton dataset provides metric 3D player         likewise uses court geometry to calibrate the camera and place
                                         annotations.                                                             detected players. But because the shuttle is small and difficult to
                                            We address these limitations using synchronized multi-view            localize at racket contact from a single view, Birdseye fits shuttle
                                         footage. Chinese broadcaster CCTV records years of matches with          contact points only in its multi-view teacher pipeline. The student
                                         four cameras: a broadcast camera, a fixed side camera, and two           learns from those fits and directly predicts the full 3D rally state
                                         cameras that follow the players. However, players and the shuttle        from 2D detections in a single calibrated broadcast view.
                                                                                                                                     Ciro Zhang


    Human motion in world coordinates. Many existing general-purpose     and reconstructs the rally directly from 2D detections in the cali-
methods, including WHAM [20], TRAM [25], and GVHMR [18] re-              brated broadcast view.
construct bodies using the SMPL [16] model while estimating their
motion in world coordinates. TRAM additionally estimates camera          3.2    CCTV Dataset
motion using DROID-SLAM [22], while PhysCap [19] incorporates            The dataset is drawn from CCTV’s multi-angle badminton coverage,
physical constraints into monocular motion capture. Badminton            which provides four feeds of each match: the standard broadcast
broadcasts provide additional structure where the broadcast camera       TV view, a fixed side view, and two player views, each facing one
is fixed, and the known court geometry provides a reference frame        half of the court as shown in Fig. 3.
for camera calibration and player position. Thus these properties
motivate Birdseye, a compact model specialized for reconstructing
player motion in court coordinates given these assumptions.

    Shuttle detection and 3D reconstruction. TrackNet and its succes-
sors [5, 11, 21] track fast-moving projectiles in image space with
high accuracy. But lifting these detections to 3D is challenging
because a single view leaves the shuttle’s depth ambiguous. Mono-
Track [15] divides a rally into individual shots and fits a drag-based
flight model anchored at the players, while FreeTrack [26] con-
strains each flight to a vertical plane through the estimated hit
locations. But on real badminton footage, MonoTrack only reports
reprojection error in the input view, while FreeTrack evaluates
at where the shuttle lands. Birdseye instead evaluates the shuttle         Figure 3: The four views in CCTV’s multi-angle footage.
trajectory throughout the entire rally against detections from a
held-out side view, exposing depth errors that can be hidden in the
                                                                            Approximately 12 hours of raw CCTV footage were downloaded
broadcast view.
                                                                         for each of the four views. Candidate rallies are identified from
                                                                         intervals in which the court is visible in the broadcast feed, and the
   Badminton understanding. ShuttleSet [24] and BFMD [6] provide
                                                                         corresponding clips are extracted from all four synchronized views.
annotations for strokes, hits, and rally events in broadcast video,
                                                                         This yields 1,744 rally clips totaling 5.6 hours of broadcast footage.
while FineBadminton’s FBBench [10] pairs video clips with multiple-
                                                                         The dataset is split by match, with 393 rallies from held-out matches
choice questions about gameplay. Stroke classifiers such as BST [3]
                                                                         reserved for testing. Of the 1,351 training rallies, 1,308 have footage
and TemPose [12] use 2D features such as player skeletons and
                                                                         from all four views and receive teacher labels.
shuttle tracks, while general video models such as VideoMAE [23]
operate on video frames. Explicit 3D representations also support
video question answering. Thinking with Spatial Code [4] describes
                                                                         3.3    2D Detection and Camera Calibration
3D objects in text, while Kocour et al. [14] provide reconstructed       To start, all four views are processed with YOLOv8x-pose [13] to
3D object layouts alongside video frames. To assess what Birdseye’s      estimate 17 keypoints per person, YOLOv8x’s tennis-racket detector
reconstruction preserves, a lightweight classifier is trained on the     to obtain racket bounding boxes, and TrackNetV3 [5] to locate
reconstructed rally state for stroke recognition. For question an-       the shuttle. After that, a cleanup step removes isolated shuttle
swering, the rally state is represented as text and evaluated with       detections and person detections that appear outside the court,
fine-tuned Qwen models and zero-shot Gemini.                             such as spectators and officials.
                                                                             The broadcast view for any input is calibrated with BirdsCourt [27],
                                                                         which detects the court lines and fits the camera based on it. The
3 Methods                                                                broadcast cameras is assumed to stay fixed throughout a recording,
3.1 Problem Setting and Overview                                         so each is calibrated once per recording.
Given a badminton rally filmed by a single broadcast camera, Bird-           On CCTV, the side camera has nearly the same placement across
seye recovers (1) the shuttle’s 3D trajectory, (2) each player’s 24      every recordings and is calibrated by fitting court lines to the same
joint positions, (3) each racket’s head position and direction, and      court model. Each player camera has a fixed center but can pan,
(4) hit times. All spatial outputs share a coordinate frame aligned      tilt, and zoom. Because these views rarely show enough court lines
with a standard badminton doubles court. The 𝑥-axis runs across          for reliable calibration, the teacher calibrates them using player
the 6.1 m width, the 𝑦-axis along the 13.4 m length, and the 𝑧-axis      keypoints, as described in Section 3.4.
measures upward from the floor. The net lies at 𝑦 = 6.7 m, with its
top modeled at 𝑧 = 1.55 m.                                               3.4    Multi-view Teacher
   The court markings provide a reference for calibrating the fixed      3.4.1 Triangulation, Player-Camera Calibration, and VIMO Pose
camera as described in Section 3.3, but each 2D detection still leaves   Initialization. Matching joints in the broadcast and side views are
the depth along its viewing ray ambiguous. To provide depth su-          triangulated to initialize player positions and provide landmarks
pervision, an offline teacher generates training targets from four       for calibrating the close-up cameras. Each close-up camera has one
synchronized views (Fig. 2). The student learns from these targets       center o per recording. Its rotation 𝑅𝑡 and focal length 𝑓𝑡 are fitted
Birdseye: Full 3D Rally Reconstruction from Monocular Badminton Video




Figure 2: Overview of the training and inference pipeline. The multi-view teacher generates 3D supervision from synchronized
venue footage. The student uses broadcast-view detections during both training and inference.


per frame by aligning the projected joints X𝑡,𝑗 with the detected             view at 256 × 144 pixels. A shared ImageNet-pretrained ResNet-18
keypoints k𝑡,𝑗 :                                                              encodes each view, and the four feature vectors are concatenated
                                                                              per frame and passed through temporal convolutions. Two heads
                               ∑︁ (︁                            )︁            predict whether the center frame contains a hit and, if so, which
        (𝑅𝑡 , 𝑓𝑡 ) = arg min     𝜌 ∥𝜋 (𝑓 , 𝑅(X𝑡,𝑗 − o)) − k𝑡,𝑗 ∥ ,      (1)
                       𝑅,𝑓
                                                                              side hit the shuttle.
                                𝑗
                                                                                 About 2,600 initial hit labels are obtained from abrupt changes in
where 𝜋 is the pinhole projection and 𝜌 is a robust penalty.                  the motion of the triangulated shuttle. But this can miss hits when
    The close-up player views provide more detail for VIMO pose               the shuttle cannot be triangulated around contact, so the detector is
estimation [25] and YOLO racket detection, so the broadcast view              fine-tuned in rounds. In each round, a candidate becomes a training
is used only when the corresponding detection is missing from                 label for the next round if its predicted hit probability is 𝑝 ≥ 0.85,
the close-up view. To initialize the 3D poses, the teacher replaces           or if 𝑝 ≥ 0.5 and the audio corroborates the hit. The final detector
VIMO’s camera estimate with the calibrated camera and transforms              averages the predictions of the models from the last two labeling
the poses into court coordinates. The resulting pelvis-relative joints        rounds. On a held-out test set of 147 manually annotated hits, the
q𝑡,𝑗 define the articulation held fixed during the subsequent body            ensemble recovers 142 hits (97% recall).
fit. The same calibration back-projects racket detections into rays
into the court frame.
    Shuttle detections from TrackNetV3 [5] are triangulated as well           3.4.3 Physics Fit. Triangulation initializes player and shuttle posi-
from the broadcast and side views when both detect the shuttle. If            tions, but missing views can leave gaps and noisy detections can
the side view misses it, a close-up detection can be paired with the          cause frame-to-frame jitter. The teacher refines these estimates
broadcast detection. When only one view detects the shuttle, its              using the available views and physical constraints. Appendix A.1
depth is estimated as part of the physics fit described in Section 3.4.3.     gives the fitting objectives and optimization details.
                                                                                 The teacher shifts each VIMO skeleton as a whole to align its
3.4.2 Hit Detection. The detector takes eight synchronized frames             joints with YOLOv8 detections across available views, keeps planted
from each of the four views. At each time step, the side view, two            feet near the floor, and penalizes abrupt changes in pelvis velocity
player views, and broadcast view are tiled in a 2 × 2 grid, with each         to reduce jitter.
                                                                                                                                                                       Ciro Zhang


    For the shuttle, detected hits divide the rally into flights gov-        given to predictions nearer the center of a window:
erned by gravity and quadratic drag. The teacher estimates each                                             (𝑤 )
                                                                                                                                 |𝑡 − 𝑡¯𝑤 |
                                                                                           ∑︁
flight’s starting position and velocity from available detections,                            𝑤 ∋𝑡 𝑎 𝑤 (𝑡)𝑦𝑡
                                                                                      𝑦𝑡 = ∑︁                    , 𝑎 𝑤 (𝑡) = 1 −            ,                                 (4)
then predicts the shuttle’s position when it is out of view. The fit                             𝑤 ∋𝑡 𝑎 𝑤 (𝑡)                       80
also penalizes impossible evens such as going through the net tape           where 𝑡¯𝑤 is the center of window 𝑤.
or positions below the court floor.
    For rackets, the teacher models it as a rigid stick held in the          3.5.4   Outputs.
player’s hand. It fits a smooth direction track to the available racket         Bodies. For each player, the network outputs one set of bone
detections, uses the forearm as a reference during occlusion, and            lengths per window, together with a pelvis position and 12 bone
encourages the racket head to meet the fitted shuttle position at            directions per frame. The directions are predicted as offsets from the
each hit.                                                                    initial planar pose and the forward kinematics gives the skeleton:

3.5    Broadcast-only Student                                                              B𝑡,𝑏 = B𝑡,par(𝑏 ) + ℓ𝑏 û𝑡,𝑏 ,              B𝑡,pelvis = r𝑡 ,                       (5)

The final Birdseye is a 6.6M-parameter model that reconstructs the           where ℓ𝑏 and û𝑡,𝑏 are the length and unit direction of bone 𝑏. Each
players, their rackets, the shuttle trajectory, and hit events from 2D       of the 24 SMPL joints is placed on this skeleton with a learned offset
detections in a single calibrated broadcast view.                            of at most 0.3 m. Where the player joints, rohands, and rackets share
                                                                             the same skeleton.
3.5.1 Input Processing. Each 2D detection defines a ray o + 𝜆d in
court coordinates, where o is the camera center and d is the unit               Rackets. The network selects each player’s racket hand once per
viewing direction. For each player, the ray through the midpoint of          rally, using votes from the racket detections as a cue. It outputs the
the ankles intersects the floor at f𝑡 . Each joint ray is then intersected   racket direction relative to the forearm and places the racket head
with a vertical plane through f𝑡 facing the camera which gives an            0.47 m from the hand along that direction.
initial planar pose:                                                           Shuttle and hits. The network predicts the shuttle’s 3D position
                                                                             and velocity at each frame, along with a hit probability ℎ𝑡,𝑝 for
               0                                 n𝑡⊤ (f𝑡 − o)                each player 𝑝. Where hits are decoded from local maxima above a
              X𝑡,𝑗 = o + 𝜆𝑡,𝑗 d𝑡,𝑗 ,    𝜆𝑡,𝑗 =                ,        (2)
                                                    n𝑡⊤ d𝑡,𝑗                 probability of 0.5:
   where n𝑡 is the horizontal direction from the camera to the                             {︂                                                                     }︂
player.                                                                                𝐻ˆ = (𝑡, 𝑝) : ℎ𝑡,𝑝 ≥ 0.5, ℎ𝑡,𝑝 =                 ′
                                                                                                                                          max         ′
                                                                                                                                                        ℎ 𝑡 ′ ,𝑝 ′ .          (6)
                                                                                                                                       |𝑡 −𝑡 |<8, 𝑝

3.5.2 Model Tokens. Each frame contains nine tokens given to the             3.5.5 Training Objective. The training objective combines agree-
model:                                                                       ment with 2D detections, physical plausibility, and all available
                                                                             labels from the teacher:
      • Four player tokens: containing the 17 initial joint posi-
                 0 , their detection confidences, the floor intersection
        tions X𝑡,𝑗
        f𝑡 , the viewing direction, and the camera center.                                               L = Ldet + Lphys + Lteach                                            (7)
      • One shuttle token: the shuttle ray, its change over time,            The detailed loss weights are listed in Appendix A.2.
        the detection indicator, and the camera center, .
                                                                                 Agreement with detections. During training, the predicted joints
      • Four racket tokens: containing the ray through each
                                                                             J𝑡,𝑝,𝑗 , shuttle positions s𝑡 , and racket-head positions r𝑡,𝑝 are pro-
        racket box, its size, and its detection confidence.
                                                                             jected into the broadcast and side views. The detection loss com-
   The motivation for representing detections as rays in court co-           pares these projections with the corresponding 2D detections in
ordinates is to allow the same input representation to be used with          each view 𝑣 ∈ {TV, side}:
other calibrated views other then the CCTV setup, such as the                                ∑︁                      )︁ ∑︁ 𝑣 (︂                   )︂
                                                                                                𝜆𝑠𝑣 𝜌 Π 𝑣 (s𝑡 ) − d𝑡𝑣 +   𝜆𝑟 𝜌 Π 𝑣 (r𝑡,𝑝 ) − b𝑡,𝑝
                                                                                                     (︁                                       𝑣
oblique drone view in Table 1.                                                       Ldet =
                                                                                           𝑣,𝑡                                 𝑣,𝑡,𝑝
3.5.3 Model Architecture. Type-specific MLPs embed each tokens,                                  ∑︁                  (︂                         )︂                            (8)
                                                                                           +             𝜆 𝑣𝐽 𝑐𝑡,𝑝,𝑗
                                                                                                               𝑣
                                                                                                                     𝜌 Π 𝑣 (J𝑡,𝑝,𝑗 ) − k𝑡,𝑝,𝑗
                                                                                                                                        𝑣
then add the sinusoidal time encodings and pass through six pre-
                                                                                               𝑣,𝑡,𝑝,𝑗
norm transformer blocks of width 256 with eight attention heads.
For window features 𝑍 ∈ R𝑇 ×9×256 , each block applies                       Here Π 𝑣 is the projection into view 𝑣, and 𝜌 is a Huber penalty. In
                                                                             each view, d𝑡𝑣 is the shuttle detection, b𝑡,𝑝
                                                                                                                       𝑣 is the center of the racket

𝑍 ← 𝑍 +Attntime (𝑍 ),      𝑍 ← 𝑍 +Attntoken (𝑍 ), 𝑍 ← 𝑍 +FFN(𝑍 ).            box assigned to player 𝑝 and k𝑡,𝑝,𝑗
                                                                                                               𝑣   is each YOLOv8 joint detection
                                                                 (3)         with confidence 𝑐𝑡,𝑝,𝑗
                                                                                                 𝑣   .
Temporal attention operates across frames for each token, followed
by token attention operates across the nine tokens within each                  Agreement with physics. The physics loss has two parts. The first
frame.                                                                       constrains shuttle flight, while the second regularizes player and
   The network is trained on 160-frame windows and at inference, it          racket motion and applies floor penalties. Both requires no labels.
uses the same window length with a stride of 80 frames. Predictions
                                                                                                                   shuttle              body
from windows that contain frame 𝑡 are blended, with greater weight                                        Lphys = Lphys    + Lphys                                            (9)
Birdseye: Full 3D Rally Reconstruction from Monocular Badminton Video


   Between hits, the shuttle’s predicted velocity v𝑡 should change                                           teacher-labeled hit, the contact term brings the hitter’s predicted
according to gravity and air drag. So the dynamics loss penalizes                                            racket head toward the teacher’s shuttle position.
deviations from this motion and is down-weighted at predicted hits
to allow abrupt changes in velocity at racket contact.                                                           Training schedule and virtual cameras. The student is trained on
                                                                                                             a single desktop with an NVIDIA GeForce RTX 5080 GPU and an
                        ∑︁                                                                                   AMD Ryzen 9 7900X CPU. The network is first trained for 20,000
    shuttle
                                  (1 − ℎ𝑡 ) v𝑡 +1 − v𝑡 − Δ𝑡 g + adrag (v𝑡 )
                                                           (︁               )︁
   Lphys    = 𝜆dyn                                                                                           steps using the detection loss, physics losses, teacher labels for
                          𝑡
                              ∑︁                                                   ∑︁                        shuttle positions and hits, plus a weak VIMO bone-direction target
                  + 𝜆kin                   s𝑡 +1 − s𝑡 − Δ𝑡 v𝑡 + 𝜆ℎ                               ℎ𝑡   (10)   from the broadcast view. Three further stages of 4,000 steps each
                          ∑︁ [︁
                                  𝑡                                                 𝑡                        use a lower learning rate and add teacher supervision for body
                                                                                                             pose, racket direction, shuttle motion, and racket contact, along
                                               ]︁
                  + 𝜆sf               − 𝑠𝑡,𝑧 +
                              𝑡                                                                              with virtual-camera augmentation. The VIMO bone-direction target
   Here ℎ𝑡 is the predicted hit probability at frame 𝑡, and adrag is the                                     is removed in these stages.
learned drag acceleration. The second term makes the predicted                                                   The CCTV rallies share a fixed broadcast-camera setup, so virtual
velocity consistent with the change in position. The third discour-                                          cameras expose the student to a wider range of training viewpoints.
ages spurious hits, while the last penalizes shuttle positions below                                         When augmentation is active, half of the teacher-labeled rallies in
the court surface, with [𝑥] + = max(𝑥, 0).                                                                   each batch are assigned randomly placed virtual cameras. Camera
   The body loss encourages players to follow gravity during jumps,                                          azimuths range from −75◦ to 75◦ , distances from the court range
reduces jitter in the joints and rackets, and also penalizes predictions                                     from 8 to 26 m, and heights range from 2.5 to 9 m. Synthetic detec-
below the court surface.                                                                                     tions are generated by projecting the teacher labels into the virtual
                                                                                                             camera 𝑣 and adding detector-like noise:
                    ∑︁ [︂                                          )︁ ]︂
    body                         (︁          )︁       (︁
  Lphys = 𝜆sup           𝑎𝑡,𝑝 𝜙 2 ∥¥r𝑡,𝑝 − g∥ + 𝜖 𝜙 20 ∥¥r𝑡,𝑝 − g∥                                                    k̃𝑡,𝑝,𝑗 = Π 𝑣 (J𝑇𝑡,𝑝,𝑗 ) + 𝝐 𝑡,𝑝,𝑗 ,   d̃𝑡 = Π 𝑣 (s𝑇𝑡 ) + 𝝐 𝑡 .   (13)
                    𝑡,𝑝
                         ∑︁ [︂ ∑︁ [︁              ]︁   ∑︁ [︁         ]︁ ]︂                                      Synthetic detections are masked wherever the corresponding
                + 𝜆floor            𝑧 ank − 𝑧𝑡,𝑝,𝑎 + +       − 𝑧𝑡,𝑝,𝑗 +                                      real detections are missing. So the teacher targets stay in court
                                                                                                             coordinates, while the detection loss uses Π 𝑣 in place of ΠTV for
                          𝑡,𝑝         𝑎∈ankles                                               𝑗
                        ∑︁                                         ∑︁
                                                                           𝜙 5 ∥ J¥𝑡,𝑝,𝑗 ∥ .
                                      (︁            )︁                        (︁          )︁
                + 𝜆rk         𝜙 20 ∥ u¥ 𝑡,𝑝 ∥ + 𝜆eff                                                         these examples (Eq. (8)).
                        𝑡,𝑝                                        𝑡,𝑝,𝑗
                                                                  (11)                                       4     Experiments
   The support weight 𝑎𝑡,𝑝 increases when both ankles are off the
floor, encouraging the pelvis to accelerate according to gravity. The                                        Experiments use the same desktop as student training, except for
weaker term weighted by 𝜖 discourages large deviations throughout                                            the TRAM and GVHMR baselines and Qwen fine-tuning, which
the rally. The floor term penalizes ankles below 𝑧 ank and joints                                            use one NVIDIA H100 or L40S GPU per run. Gemini is evaluated
below the court surface. The last two terms reduce temporal jitter                                           through an API.
by penalizing sudden acceleration in the racket direction u𝑡,𝑝 and
                                                          √                                                  4.1    3D Rally Reconstruction
joint positions J𝑡,𝑝,𝑗 . The pseudo-Huber penalty 𝜙𝑐 (𝑥) = 𝑥 2 + 𝑐 2 −
𝑐 grows approximately linearly for large residuals, limiting the                                             Reconstructions are evaluated against detections in another view
penalty on fast swings and jumps.                                                                            withheld at inference. CCTV uses the broadcast view as input and
                                                                                                             the side view as reference (393 rallies from held-out matches) while
   Agreement with the teacher. The student uses all available teacher                                        the DroneData [7] uses the oblique and top views, respectively (288
labels. For the shuttle, the loss matches positions as well as their                                         rallies).
first and second temporal differences to supervise velocity and                                                 The error for a predicted point X𝑡 is its perpendicular distance
acceleration.                                                                                                to the reference detection’s ray, with origin o and unit direction d𝑡 :
           ∑︁ [︂                                                               )︁ ]︂
                   𝜆𝑇 𝜌 (s𝑡 − s𝑇𝑡 ) + 𝜆Δ 𝜌 (Δs𝑡 − Δs𝑇𝑡 ) + 𝜌 (Δ2 s𝑡 − Δ2 s𝑇𝑡 )                                                       𝑒𝑡 = (I − d𝑡 d𝑡⊤ )(X𝑡 − o) .
                                        (︁
Lteach =                                                                                                                                                                                (14)
            𝑡
                                                         ∑︁ (︁                          )︁                      Errors are summarized by the median within each rally and
           + 𝜆 𝐽 Lbody (J, J𝑇 ) + 𝜆𝑢                             1 − u𝑡,𝑝 · u𝑇𝑡,𝑝                            then across rallies, with 95% bootstrap intervals over rallies. Player,
                                                         𝑡,𝑝
                                                                                                             shuttle, and racket errors use YOLOv8-pose keypoints, TrackNet
           + 𝜆hit BCE(ℎ, ℎ𝑇 ) + 𝜆𝑐 Lcontact .                                                                detections, and YOLOv8 racket box centers, respectively. Player er-
                                                                   (12)                                      ror is taken over twelve body joints (shoulders, elbows, wrists, hips,
The body term matches joints in court coordinates for player place-                                          knees, and ankles), each compared with its predicted 3D joint. The
ment and relative to the pelvis for articulation. It also matches bone                                       shuttle prediction is the shuttle position, and the racket prediction
directions, bone lengths, and foot velocities. The racket term aligns                                        is a point 0.38 m from the hand along the predicted racket shaft.
the predicted and teacher unit vectors u𝑡,𝑝 and u𝑇𝑡,𝑝 , which point                                          Players and rackets are matched to their references one-to-one
from the grip to the racket head. Binary cross-entropy supervises                                            in each frame, and matches beyond 2.5 m for players and 1 m for
hit probabilities using the teacher’s framewise hit labels. At each                                          rackets are discarded. Coverage measures the fraction of reference
                                                                                                                                                  Ciro Zhang




Figure 4: Cross-view reprojection of shuttle trajectories (left) and player poses (right). The first column in each panel shows the
2D detections. The CCTV side view and the DroneData top view are held out at inference.


detections with a match and for the shuttle, it is the fraction of           Table 1: Cross-view reconstruction on CCTV and DroneData.
frames at which a method predicts a position.                                Errors are in cm (± half the 95% bootstrap interval width).
                                                                             Cov. denotes coverage. Player error is averaged over twelve
                                                                             body joints. Params and Runtime cover the reconstruction
                                                                             stage after 2D detection. Runtime is in seconds per minute
                                                                             of CCTV video.
   Baselines. TRAM [25] uses our tracked player boxes and cali-
brated focal length. GVHMR [18] runs in static-camera mode with                                      (a) Player reconstruction
the calibrated intrinsics and uses its own tracker and ViTPose key-
                                                                                                                          CCTV               DroneData
points. Both methods’ camera-frame joints X are mapped to court
coordinates for scoring using the calibrated extrinsics, 𝑅 ⊤ (X − t).        Method                 Params         Player        Cov.      Player        Cov.

   To also measure the effect of the court-floor constraint used in          GVHMR [18]             718M        150.9 ± 4.4      0.69    33.6 ± 1.4      0.99
                                                                             TRAM [25]              698M        62.7 ± 2.9       0.85    32.0 ± 0.9      0.99
our teacher’s body fit, we report TRAM with floor alignment. At              TRAM + floor-aligned   698M        16.1 ± 0.4       0.86    17.4 ± 0.3      0.99
frames with stationary 2D ankle detections in the input view, the
                                                                             Birdseye, zero-shot     6.6M        8.4 ± 0.1       0.93    15.5 ± 0.4      0.99
TRAM skeleton is translated so that its ankle midpoint lies on the           Birdseye + DroneData    6.6M        8.5 ± 0.1       0.93    14.3 ± 0.3      0.99
court where the camera sees it, with the lower ankle 12 cm above                                    (b) Shuttle reconstruction
the floor. Translations are interpolated between these frames, and
                                                                                                                          CCTV               DroneData
the pose is left unchanged.
                                                                             Method                 Runtime        Shuttle       Cov.      Shuttle       Cov.
   MonoTrack [15] and FreeTrack [26] use the same TrackNet de-
tections and calibration as Birdseye. Both use the same hit times,           MonoTrack [15]          87.3         246 ± 14       0.76     133 ± 8        0.76
                                                                             FreeTrack [26]          51.8         232 ± 16       0.77     159 ± 13       0.76
detected from the input view alone. Candidates are local maxima
                                                                             Birdseye, zero-shot      2.0        23.2 ± 1.2      1.00    90.9 ± 5.3      1.00
where the 2D shuttle track turns by more than 30◦ . A candidate is           Birdseye + DroneData     2.0        22.8 ± 1.3      1.00    36.4 ± 2.1      1.00
retained if it is within 50 pixels of a player’s racket-reach region
                                                                                                     (c) Racket reconstruction
estimated from YOLOv8-pose keypoints and no single gravity-and-
drag flight explains the track on both sides. If the first hit is detected                                          CCTV                    DroneData
late, the first track frame is used as a flight start. On DroneData,         Method                           Racket          Cov.       Racket          Cov.
segments that a single flight cannot explain are split further.              Birdseye, zero-shot             21.0 ± 0.4       0.82      25.6 ± 0.7       0.85
                                                                             Birdseye + DroneData            20.8 ± 0.3       0.82      19.0 ± 0.4       0.86


                                                                                Results. On CCTV, Birdseye achieves player, shuttle, and racket
   DroneData finetuning. Starting from the CCTV checkpoint, the              errors of 8.4, 23.2, and 21.0 cm, respectively. TRAM and GVHMR
student is finetuned for another 4,000 steps on a mix of CCTV                reach 62.7 and 150.9 cm on players with about 100 times as many
training rallies and five DroneData matches separate from the 288            parameters, and the shuttle baselines range from 232 to 246 cm
test rallies. For DroneData, the oblique view supplies the input             while taking 26 to 44 times longer to run (Table 1). Floor alignment
and the top view replaces the CCTV side view in the detection                reduces TRAM’s player error to 16.1 cm on CCTV and 17.4 cm on
loss (Eq. (8)). DroneData supervision consists of 2D detections and          DroneData, so the court floor accounts for most of the gap, but
physics losses, while the CCTV rallies retain their teacher labels.          Birdseye remains more accurate on CCTV and is comparable on
At test time, the student uses only the oblique view.                        DroneData. On DroneData, the CCTV-trained model achieves 15.5,
Birdseye: Full 3D Rally Reconstruction from Monocular Badminton Video


90.9, and 25.6 cm, with full shuttle coverage on both datasets. Fine-              rally. The multiple-choice portion of FineBadminton’s FBBench [10]
tuning on five separate DroneData matches reduces playerm shuttle                  contains 2,413 four-option questions across twelve tasks covering
and racket errors to 14.3, 36.4 and 19.0 cm. Figure 4 also shows that              counting, actions, positions, and tactical reasoning. Round count
placement and trajectory errors that are hard to see in the input                  (T2, 83 questions) is excluded because it relies on scoreboard infor-
view become apparent in the held-out views.                                        mation that Birdseye does not reconstruct. The evaluation uses the
                                                                                   remaining 2,330 questions and accuracy is scored directly from the
4.2     Stroke Classification                                                      selected option letter. The original FBBench protocol also rechecks
Stroke classification is done to tests whether Birdseye’s 3D repre-                answers with shuffled options.
sentation preserves or improves stroke cues. BFMD [6] (12 stroke
types) and FineBadminton-20K [10] (11 stroke types) are split inde-
pendently by match. For each dataset, matches are shuffled with
seed 0, and approximately one fifth are held out for testing. The
same rule is applied to the remaining matches to form the validation
set, with the rest used for training. The final training, validation,
and test sets contain 7,003, 2,053, and 1,863 labeled hits for BFMD,
and 7,736, 2,007, and 2,907 for FineBadminton-20K, respectively.
   To compare the different input representations, the same four-
layer transformer architecture (width 192) is trained separately on
RGB, 2D detections, and reconstructed 3D inputs, using 65-frame
windows centered on each hit. A small CNN encodes each 128 × 128
RGB frame, while linear layers encode the 2D and 3D inputs.
   For baseline comparisons, VideoMAE-B [23] is fine-tuned from
Kinetics-400 weights using 16 RGB frames at 224 × 224, while
the badminton-specific baselines like BST, BST-CG-AP [3], and
TemPose [12] are trained from scratch using their own methods.                     Figure 5: FBBench movement question about the top player
                                                                                   (white shirt). Gemini 3.8 Flash selects the correct answer (D)
Table 2: Stroke classification on held-out matches. Scores are                     with Birdseye coordinates supplied as text and selects A with
mean ± standard deviation across three seeds. Bold marks                           either video or 2D detections.
the highest mean per column. Params counts trainable pa-
rameters. The 2D input uses YOLOv8-pose and TrackNet.                                 Four input variants are compared within each model. Qwen2.5-
                                                                                   VL-3B, Qwen2.5-VL-7B [1], and Qwen3.5-9B [17] are fine-tuned
                                             BFMD           FineBadminton-20K      separately for each input on the same 11,000 training questions,
Model or input          Params        Acc.      Macro-F1     Acc.       Macro-F1
                                                                                   while Gemini 3.8 Flash [8] is evaluated zero-shot. None provides
                                                                                   only the question and options, while Video adds the broadcast clip.
Fine-tuned video model (RGB)
VideoMAE-B [23]          86.2M      77.9±1.1    67.2±2.3   66.5±1.1     60.4±1.7   The Qwen models receive video at 2 fps (up to 64 frames, 448 pixels
Badminton stroke classifiers (2D detections)
                                                                                   wide), and Gemini receives 16 evenly spaced frames. 2D describes
BST [3]                    1.8M      80.8±1.2   74.6±2.8   80.2±0.8     77.3±1.1   each player’s feet, head, and wrists from YOLOv8-pose, plus the
BST-CG-AP [3]              1.8M      81.3±1.3   75.2±2.1   80.6±0.4     77.2±0.9   shuttle from TrackNet, in image coordinates with one line per time
TemPose [12]               1.7M      79.4±1.4   72.7±0.9   80.4±0.6     77.6±0.4
                                                                                   step. Birdseye uses the same text layout but in court coordinates
Shared transformer, trained from scratch
RGB (CNN encoder)          3.7M     76.8±0.4    66.5±0.2   69.3±0.1     63.0±1.0
                                                                                   (cm), with each player’s pelvis, wrists, and racket head alongside
2D detections              1.8M     79.7±0.8    72.5±1.9   82.8±0.4     80.2±0.2   the shuttle’s 3D position.
VIMO (3D)                  1.9M     79.8±1.0    69.7±1.3   79.9±0.2     75.8±0.3      Both text inputs are sampled at up to 5 Hz and capped at 60
Birdseye (3D)              1.9M     81.5±0.4    74.8±0.7   82.1±0.1     80.0±0.5
                                                                                   lines, with hit times left for the model to infer. The reconstructions
                                                                                   come from the CCTV-trained student. Appendix B reports per-task
   Results. On BFMD, Birdseye reaches 81.5% accuracy and 74.8                      results and question generation, prompts, and fine-tuning settings.
macro-F1, outperforming the 2D and RGB inputs under the same
classifier. It also outperforms VideoMAE-B on both metrics with
1.9M versus 86.2M trainable classification parameters. BST-CG-AP
reaches 81.3% accuracy and achieves the highest macro-F1 at 75.2.                  Table 3: Accuracy (%) on the same 2,330 FBBench questions.
On FineBadminton-20K, Birdseye reaches 82.1% accuracy and 80.0                     All Qwen models are fine-tuned and Gemini is evaluated
macro-F1, outperforming VIMO and the published stroke classifiers.                 zero-shot.
Both scores are within one point of the 2D input, which reaches
82.8% accuracy and 80.2 macro-F1.
                                                                                   Model                 None          Video         2D          Birdseye
                                                                                   Qwen2.5-VL-3B          26.2         34.3          31.4          32.6
4.3     Video Question Answering                                                   Qwen2.5-VL-7B          26.6         31.9          39.2          55.4
Beyond stroke classification, video question answering tests whether               Qwen3.5-9B             25.3         57.7          47.6          68.5
                                                                                   Gemini 3.8 Flash       40.2         68.7          62.8          77.1
Birdseye’s reconstruction supports more complex reasoning about a
                                                                                                                                                                       Ciro Zhang


   Results. Birdseye achieves the highest overall accuracy across in-                                         Teacher supervision and virtual cameras matter most for shuttle
put settings for every model except the 3B model, which Video input                                        reconstruction and hit detection on DroneData. Removing virtual
beats Birdseye by 1.7 percentage points (Table 3). With Qwen2.5-                                           cameras alone increases shuttle error from 90.9 to 187.0 cm and
VL-7B, it reaches 55.4%, compared with 31.9% for video and 39.2%                                           reduces hit recall from 0.70 to zero. With both teacher supervision
for 2D detections. With Qwen3.5-9B, it reaches 68.5%, compared                                             and virtual cameras removed, shuttle error reaches 257.1 cm and hit
with 57.7% for video and 47.6% for 2D detections. In the zero-shot                                         recall is 0.14. On CCTV, shuttle error changes by less than 1.5 cm
comparison, Gemini 3.8 Flash reaches 77.1% with Birdseye, 68.7%                                            in either ablation.
with video, and 62.8% with 2D detections. Figure 5 illustrates a
movement question that Gemini answers correctly with Birdseye.                                             5   Limitations
   When each question is paired with the reconstruction of a differ-                                          Generalization beyond CCTV.. Virtual camera augmentation varies
ent clip, accuracy falls to 33.1% for Qwen2.5-VL-7B and 34.2% for                                          the training viewpoint, but the CCTV-trained student still has
Gemini, so the gain depends on the clip-specific content.                                                  higher shuttle error on DroneData (90.9 cm) than on held-out CCTV
                                                                                                           matches (23.2 cm). DroneData differs in camera viewpoint, venue,
4.4       Ablation                                                                                         and playing conditions, with mostly amateur play. Label-free fine-
The ablation measures how detection loss, shuttle loss, the teacher                                        tuning on five separate DroneData matches reduces the shuttle
supervision and virtual-camera augmentation affect reconstruction.                                         error to 36.4 cm, still higher than on CCTV.
All variants use the same CCTV training rallies and optimization
                                                                                                              Dependence on 2D detections. Birdseye uses temporal context,
schedule. Removing teacher supervision also removes virtual cam-
                                                                                                           but its inputs still depend on the availability and accuracy of the
eras, which are generated from teacher labels.
                                                                                                           underlying detections at the given frame. In doubles, one player can
                                                                                                           block another from the broadcast camera. And sustained occlusion
Table 4: Student ablations on CCTV and DroneData. Errors                                                   can leave the student with too little evidence to reconstruct the
are in cm (± half the 95% bootstrap interval width), and me-                                               obscured player reliably.
dian jerk is in m/s3 . H/ref is predicted hits per reference
hit. CCTV uses teacher hit detections, and DroneData uses                                                     Racket pose and evaluation. Birdseye predicts the racket head
manual hit annotations. Removing teacher supervision also                                                  position and shaft direction, leaving the rotation of the racket face
disables virtual cameras.                                                                                  about the shaft undetermined. The racket metric checks the pre-
                                                                                                           dicted center against the viewing ray through a detected box center,
                                (a) Reconstruction error                                                   providing a coarse measure of position. More generally, the held-
                                CCTV                                   DroneData
                                                                                                           out-view metrics measure cross-view consistency, with depth along
                                                                                                           the reference ray remaining ambiguous.
Student          Player         Shuttle          Racket      Player         Shuttle           Racket
Full            8.4±0.1        23.2±1.2      21.0±0.4       15.5±0.4 90.9±5.3 25.6±0.7                     6   Conclusion
No teacher      7.8±0.1        22.2±0.9      22.3±0.4       17.6±0.3 257.1±8.5 34.2±0.7
No detection    15.6±0.3       32.4±1.6      26.7±0.5       18.3±0.4 63.5±3.4 23.0±0.5                     Birdseye reconstructs full badminton rallies from one calibrated
No physics      8.5±0.1        22.5±1.2      21.4±0.5       15.8±0.5 101.7±5.9 23.3±0.4
                                                                                                           broadcast view by learning from a four-view teacher. Once 2D de-
No virt. cams   7.9±0.1        21.9±1.0 21.0±0.4 15.7±0.2 187.0±8.8 30.0±0.8                               tections are available, the 6.6M-parameter student reconstructs one
                          (b) Smoothness and hit detection                                                 minute of CCTV video in about 2 s. Its player and shuttle estimates
                                 CCTV                                      DroneData                       agree more closely with held-out views than the corresponding
                        Jerk                     Hits               Jerk                     Hits          baselines. The ablations show that virtual cameras are particularly
                                                                                                           important for shuttle reconstruction and hit detection on Drone-
Student          Shut.      Body       Rec.         H/ref    Shut.     Body       Rec.          H/ref
                                                                                                           Data, while the physics loss reduces jitter in both player and shuttle
Full             463           145        0.91      1.07      652          178        0.70          0.90
No teacher       1132          172        0.83      1.49     1278          225        0.14          0.23   trajectories. The reconstructed coordinates preserve cues for stroke
No detection     283           96         0.94      1.08      314          108        0.83          1.02   classification and improve question-answering accuracy over video
No physics       763           324        0.93      1.12     1261          374        0.79          1.02   and 2D detections for three of the four evaluated models. Extending
No virt. cams     482          155        0.91      1.04     1000          199        0.00          0.00   the approach to more venues and racket sports is a direction for
                                                                                                           future work.
    Results. Table 4 shows how the training components trade off re-
construction accuracy, smoothness, and transfer. On CCTV, whose
camera setup matches training, removing the detection loss in-
creases player, shuttle, and racket errors from 8.4, 23.2, and 21.0 cm
to 15.6, 32.4, and 26.7 cm, respectively. On DroneData, removing it
still increases player error, from 15.5 to 18.3 cm, but reduces shuttle
error from 90.9 to 63.5 cm and racket error from 25.6 to 23.0 cm.
    The physics loss has mixed effects on reconstruction error, but
consistently reduces jitter. On DroneData, removing it nearly dou-
bles shuttle jerk from 652 to 1261 m/s3 and more than doubles body
jerk from 178 to 374 m/s3 .
Birdseye: Full 3D Rally Reconstruction from Monocular Badminton Video


References                                                                                [25] Yufu Wang, Ziyun Wang, Lingjie Liu, and Kostas Daniilidis. 2024. TRAM: Global
 [1] Shuai Bai, Keqin Chen, Xuejing Liu, Jialin Wang, Wenbin Ge, Sibo Song, Kai                Trajectory and Motion of 3D Humans from in-the-wild Videos. In European
     Dang, Peng Wang, Shijie Wang, Jun Tang, et al. 2025. Qwen2.5-VL Technical                 Conference on Computer Vision (ECCV). Springer.
     Report. arXiv preprint arXiv:2502.13923 (2025).                                      [26] Kun Yu, Changlong Jiang, Haohong Kuang, Hang Xu, Jinghong Zheng, Tian Xia,
 [2] Noâm Boussouf, Adrien Maglo, Mohamed Chaouch, and Hideo Saito. 2026. Vol-                 Jun Zhang, and Yang Xiao. 2026. Robust 3D Shuttlecock Trajectory Reconstruc-
     ley3D: Unified 3D Full-Sequence Reconstruction from Monocular Broadcasts.                 tion via Environmental Geometric Invariants from Monocular Video. Machine
     arXiv preprint arXiv:2610.38358. https://arxiv.org/abs/2610.38358                         Vision and Applications 37, 6 (2026), 167. doi:10.1007/s00138-026-01929-3
 [3] Jing-Yuan Chang. 2026. BST: Badminton stroke-type transformer for skeleton-          [27] Ciro Zhang. 2026. BirdsCourt: Court-line and net-position detection for bad-
     based action recognition in racket sports. In Proceedings of the IEEE/CVF Confer-         minton images. GitHub repository, https://github.com/CiroZhang/BirdsCourt.
     ence on Computer Vision and Pattern Recognition (CVPR) Workshops. 9889–9898.
 [4] Jieneng Chen, Wenxin Ma, Ruisheng Yuan, Yunzhi Zhang, Jiajun Wu, and Alan
     Yuille. 2026. Thinking with Spatial Code for Physical-World Video Reasoning.
                                                                                          A Implementation Details
     arXiv preprint arXiv:2603.05591 (2026). https://arxiv.org/abs/2603.05591v1
 [5] Yu-Jou Chen and Yu-Shuen Wang. 2023. TrackNetV3: Enhancing ShuttleCock
                                                                                          A.1 Teacher Physics Fits
     Tracking with Augmentations and Trajectory Rectification. In Proceedings of the          Body fit. Although triangulation initializes each player’s pelvis
     5th ACM International Conference on Multimedia in Asia (MMAsia). doi:10.1145/
     3595916.3626370                                                                      trajectory r = {r𝑡 }𝑡 . The teacher optimizes this trajectory while
 [6] Ning Ding, Keisuke Fujii, and Toru Tamaki. 2026. BFMD: A full-match badminton        holding VIMO’s joint offsets q𝑡,𝑗 fixed at each frame. The court
     dense dataset for dense shot captioning. In Proceedings of the IEEE/CVF Conference   position of joint 𝑗 is r𝑡 + q𝑡,𝑗 , and its YOLOv8 detection in camera 𝑐
     on Computer Vision and Pattern Recognition Workshops (CVPRW). 9909–9918.
 [7] Ning Ding, Kazuya Takeda, Wenhui Jin, Yingjiu Bei, and Keisuke Fujii. 2023.          is k𝑐,𝑡,𝑗 . The teacher optimizes correct placement and reduces jitter
     Estimation of control area in badminton doubles with pose information from           by minimizing:
     top and back view drone videos. Multimedia Tools and Applications (2023).
     arXiv:2305.04247.                                                                                     ∑︁ r𝑡 − rVIMO 2 ∑︁ (︃ ∥Π𝑐 (r𝑡 + q𝑡,𝑗 ) − k𝑐,𝑡,𝑗 ∥ )︃
                                                                                                                      𝑡
 [8] Google DeepMind. 2026. Gemini 3.8 Flash. Accessed through OpenRouter as                 𝐸 body (r) =                       +          𝜌
     google/gemini-3.8-flash.                                                                               𝑡
                                                                                                                  𝝈 prior           𝑐,𝑡,𝑗
                                                                                                                                                       𝜎𝑐
 [9] Thomas Gossard, Andreas Ziegler, and Andreas Zell. 2025. TT3D: Table Tennis 3D
                                                                                                                                            2   ∑︁ r¥𝑡 2
                                                                                                                         𝑧𝑡,𝑓 − 𝑧 floor
                                                                                                                      (︃                 )︃
     Reconstruction. In Proceedings of the IEEE/CVF Conference on Computer Vision and                          ∑︁
     Pattern Recognition Workshops (CVPRW). doi:10.1109/CVPRW67362.2025.00581                              +                                  +          .
[10] Xusheng He, Wei Liu, Shanshan Ma, Qian Liu, Chenghao Ma, and Jianlong                                                   𝜎foot                 𝜎𝑎
                                                                                                              𝑡, 𝑓 ∈down                         𝑡
     Wu. 2025. FineBadminton: A multi-level dataset for fine-grained badminton
     video understanding. In Proceedings of the 33rd ACM International Conference on
                                                                                                                                                            (15)
     Multimedia (MM). arXiv:2508.07554.                                                   The first term regularizes the fitted pelvis toward VIMO’s estimate,
[11] Yu-Chuan Huang, I-No Liao, Ching-Hsuan Chen, Tsì-Uí İk, and Wen-Chih Peng.           with prior scales of 1 m along each horizontal axis and 2 m vertically.
     2019. TrackNet: A Deep Learning Network for Tracking High-speed and Tiny
     Objects in Sports Applications. In IEEE International Conference on Advanced
                                                                                          The second term uses available detections and a soft-ℓ1 penalty 𝜌,
     Video and Signal Based Surveillance (AVSS). 1–8.                                     with 𝜎𝑐 = 4 px for the fixed cameras and 12 px for the close-ups. The
[12] Magnus Ibh, Stella Grasshof, Dan Witzner Hansen, and Pascal Madeleine. 2023.         third term penalizes errors in planted-foot height with 𝜎foot = 3 cm.
     TemPose: A new skeleton-based transformer model designed for fine-grained
     motion recognition in badminton. In Proceedings of the IEEE/CVF Conference on        And the fourth penalizes pelvis acceleration with 𝜎𝑎 = 5 cm/frame2 ,
     Computer Vision and Pattern Recognition (CVPR) Workshops.                            where r¥𝑡 = r𝑡 +1 − 2r𝑡 + r𝑡 −1 in frame units.
[13] Glenn Jocher, Ayush Chaurasia, and Jing Qiu. 2023. Ultralytics YOLOv8. https:
     //github.com/ultralytics/ultralytics.                                                    Shuttle fit. First, the detected hits divide the rally into 𝑁 flights.
[14] Simona Kocour, Yutong Chen, Torsten Sattler, Sergey Prokudin, and Siyu Tang.
     2026. Structured 3D Scene Representations Improve VLM Spatial Reasoning.
                                                                                          Flight 𝑖 starts at time 𝑡𝑖 from contact point c𝑖 with launch velocity
     arXiv preprint arXiv:2611.38360 (2026). https://arxiv.org/abs/2611.38360             u𝑖 . Its position s and velocity v follow gravity and quadratic drag.
[15] Paul Liu and Jui-Hsien Wang. 2022. MonoTrack: Shuttle Trajectory Reconstruc-                                                                       2
     tion from Monocular Badminton Video. In Proceedings of the IEEE/CVF Conference                     s¤ = v,       v¤ = g − 𝑘 ∥v∥v,        𝑘 = ∥g∥/𝑣 ∞ ,            (16)
     on Computer Vision and Pattern Recognition Workshops (CVPRW). 3513–3522.
[16] Matthew Loper, Naureen Mahmood, Javier Romero, Gerard Pons-Moll, and                 where 𝑣 ∞ = 6.4 m/s is the terminal speed.
     Michael J. Black. 2015. SMPL: A Skinned Multi-Person Linear Model. ACM                   Let x𝑖 (𝑡) = Φ(c𝑖 , u𝑖 , 𝑡 − 𝑡𝑖 ) denote the resulting trajectory and
     Transactions on Graphics (Proc. SIGGRAPH Asia) 34, 6 (2015), 248:1–248:16.
[17] Qwen Team. 2026. Qwen3.5. https://huggingface.co/Qwen/Qwen3.5-9B.
                                                                                          𝑧𝑖 (𝑡) its height and D𝑖 contain the camera–time pairs with shuttle
[18] Zehong Shen, Huaijin Pi, Yan Xia, Zhi Cen, Sida Peng, Zechen Hu, Hujun Bao,          detections d𝑐,𝑡 in flight 𝑖. The teacher jointly optimizes all contact
     Ruizhen Hu, and Xiaowei Zhou. 2024. World-Grounded Human Motion Recovery             points and launch velocities by minimizing:
     via Gravity-View Coordinates. In SIGGRAPH Asia 2024 Conference Papers.                                        (︃                       )︃
[19] Soshi Shimada, Vladislav Golyanik, Weipeng Xu, and Christian Theobalt. 2020.                   ∑︁ ∑︁             ∥Π𝑐 (x𝑖 (𝑡)) − d𝑐,𝑡 ∥
     PhysCap: Physically Plausible Monocular 3D Motion Capture in Real Time. ACM          𝐸 shot =              𝜌
     Transactions on Graphics (Proc. SIGGRAPH Asia) 39, 6 (2020), 235:1–235:16.                                                 𝜎𝑐
                                                                                                      𝑖 (𝑐,𝑡 ) ∈ D𝑖
[20] Soyong Shin, Juyong Kim, Eni Halilaj, and Michael J. Black. 2024. WHAM: Re-
                                                                                                         −1
                                                                                                              ∥x𝑖 (𝑡𝑖+1 ) − c𝑖+1 ∥ 2 ∑︁ dist(∥c𝑖 − w𝑖 ∥, [𝑟 min, 𝑟 max ]) 2
     constructing World-grounded Humans with Accurate 3D Motion. In Proceedings                        𝑁
                                                                                                       ∑︁
     of the IEEE/CVF Conference on Computer Vision and Pattern Recognition (CVPR).                 +                    2
                                                                                                                                      +                 2
     2070–2080.                                                                                          𝑖=1
                                                                                                                      𝜎land              𝑖
                                                                                                                                                     𝜎reach
[21] Nien-En Sun, Yu-Ching Lin, Shao-Ping Chuang, Tzu-Han Hsu, Dung-Ru Yu,                              ∑︁ ∑︁ [𝑧 net − 𝑧𝑖 (𝑡)] 2 ∑︁ ∑︁ [𝑧 floor − 𝑧𝑖 (𝑡)] 2
     Ho-Yi Chung, and Tsì-Uí İk. 2020. TrackNetV2: Efficient Shuttlecock Tracking                                                   +                         +
     Network. In International Conference on Pervasive Artificial Intelligence (ICPAI).
                                                                                                     +                      2
                                                                                                                                       +              2
                                                                                                                                                                .
                                                                                                          𝑖 𝑡 ∈ N𝑖
                                                                                                                          𝜎 net            𝑖 𝑡 ∈ T𝑖
                                                                                                                                                    𝜎 floor
     IEEE, 86–91.
[22] Zachary Teed and Jia Deng. 2021. DROID-SLAM: Deep Visual SLAM for Monoc-                                                                                       (17)
     ular, Stereo, and RGB-D Cameras. In Advances in Neural Information Processing        The first term penalizes shuttle reprojection errors, with 𝜎𝑐 = 4 px
     Systems (NeurIPS), Vol. 34.
[23] Zhan Tong, Yibing Song, Jue Wang, and Limin Wang. 2022. VideoMAE: Masked             for fixed cameras and 15 px for close-ups. The second term encour-
     autoencoders are data-efficient learners for self-supervised video pre-training.     ages consecutive flights to meet at the same point at each hit, with
     In Advances in Neural Information Processing Systems.
[24] Wei-Yao Wang, Yung-Chang Huang, Tsi-Ui Ik, and Wen-Chih Peng. 2023. Shut-
                                                                                          𝜎land = 3 cm The third penalizes contacts outside the reach interval
     tleSet: A Human-Annotated Stroke-Level Singles Dataset for Badminton Tactical        [𝑟 min, 𝑟 max ] = [0.42, 0.62] m from the hitter’s fitted wrist w𝑖 . The
     Analysis. In Proceedings of the 29th ACM SIGKDD Conference on Knowledge              final two terms penalize crossings below the net at times N𝑖 and po-
     Discovery and Data Mining (KDD).
                                                                                          sitions below the floor at sampled times T𝑖 , where [𝑥] + = max(𝑥, 0).
                                                                                                                                                                          Ciro Zhang


    Racket fit. The teacher assigns the racket hand once per rally                 Results. The Birdseye input helps most on the position tasks:
based on which wrist is closest to the matched racket boxes. The                Qwen3.5-9B and Gemini 3.8 Flash both exceed 94% on moving
racket is modeled as a rigid stick with a grip 7 cm past the wrist              recognition and reach 96.0% on hitting localization. Action classi-
and a head 0.47 m from the grip along the unit direction u𝑡 . For               fication improves by 23 to 38 points over 2D detections for every
each player, robust least squares fits the direction sequence to                model. The gains are smaller elsewhere. Action prediction stays
the YOLOv8 racket boxes in the available views, with a temporal                 below 60% for all models, action localization remains weak for the
smoothness penalty. When the racket is occluded in all views, the               fine-tuned Qwen models, and Gemini scores slightly higher with
fit favors the forearm direction. At detected hits, it also encourages          video on round comment and pointer recognition.
the racket head to meet the fitted shuttle position.
                                                                                B.2        Training Question Generation
A.2      Loss Weights                                                           FBBench [10] provides a test benchmark. Training questions are
                                                                                generated from the released FineBadminton-20K annotations using
       Table 5: Weights of the student’s loss (Eqs. 8–12).                      one template per evaluated FBBench task. The associated annota-
                                                                                tion supplies the correct answer, and three distractors are sampled
      group        term                                                weight   from alternative values of the same field. For example, when the
                                                                                top player’s last hit is annotated as a net shot, the template asks
      detections   joints on keypoints (Huber, 𝛿 = 5 px)                    1
                   shuttle on broadcast detection, 𝜆𝑠                       1   “What stroke does the top player play with their last hit in the clip?”,
                   shuttle on side-camera detection, 𝜆side               0.05   with three other strokes as distractors. Table 7 lists the fields and
                   racket head on a racket box, 𝜆𝑟                        0.1
                   side-view joints and racket boxes (vs. broadcast)      0.2
                                                                                distractor sources.
                                                                                   The question-generation script uses a fixed seed and reads only
      physics      flight dynamics, 𝜆dyn                                    1
                   position–velocity consistency, 𝜆kin                     10   the released FineBadminton-20K annotations. Stroke names follow
                   hit sparsity, 𝜆ℎ                                         1   the annotations, with “kill” renamed “smash” to match FBBench.
                   shuttle and bodies above the floor, 𝜆sf , 𝜆floor        50
                   pelvis support (foot on ground), 𝜆sup                  0.5
                   racket direction smoothness, 𝜆rk                      0.01   Table 7: Training question types. Each type has 1,000 training
                   joint acceleration, 𝜆eff                               0.2   questions and 100 validation questions.
      teacher      shuttle position, 𝜆𝑇                                    10
                   shuttle first and second differences, 𝜆Δ              3000
                                                                                FBBench task             Correct option                               Distractor source
                   body, 𝜆 𝐽                                               20
                   racket direction, 𝜆𝑢                                   100   Action classification    Stroke of the last hit                       Other strokes
                   hit times (BCE, positive weight 10), 𝜆hit                5   Action prediction        Stroke of the next hit                       Other strokes
                                                                                Action grounding         Position of the only hit of a given stroke   Other hits of the clip
                   racket contact at teacher hits, 𝜆𝑐                      20   Hitting localization     Court area of the last hit                   Other areas
                                                                                Landing prediction       Court area of the next hit                   Other areas
                                                                                Moving recognition       A player’s court areas over 3–6 hits         Area sequences from other rallies
                                                                                Hitting count            Number of hits by one or both players        Counts from other questions
The large 𝜆Δ offsets the scale of frame-to-frame differences, which             Detailed hitting count   Number of hits of one stroke                 Counts from other questions
are a few centimetres.                                                          Hitting comment          Comment on the last hit                      Comments from other rallies
                                                                                Round comment            Comment on the rally                         Comments from other rallies
                                                                                Pointer recognition      Reason the point was won or lost             Reasons from other rallies
B Video Question Answering Details
B.1 Per-Task FBBench Results                                                        Clip and option construction. The templates omit serves. Win-
Table 6 reports accuracy for each FBBench task. The tasks fall into             dows start up to three hits before the last hit and end just before
four groups.                                                                    the next contact, or halfway to that contact for questions about the
                                                                                next hit. Each rally contributes at most three questions per type.
   Count. Hitting count (T1) asks how many times one or both
                                                                                Stroke, area, and count answers are balanced as far as the anno-
players hit the shuttle in the clip. Round count (T2) asks for the rally
                                                                                tations allow, and correct option letters are uniformly distributed.
number from the scoreboard and is excluded from our evaluation.
                                                                                In hit-comment distractors, “top” and “bottom” are swapped as
Detailed hitting count (T3) asks how many hits of a given stroke
                                                                                needed so that every option refers to the same player. Round count
type occur.
                                                                                is excluded because the annotations cover only selected rallies from
  Action. Action prediction (T4) asks which stroke will be played               each match.
next, action localization (T5) asks where in the clip a given stroke
                                                                                   Match split. The 20 source videos identified by the release as
occurs, and action classification (T6) asks which stroke the last hit
                                                                                contributing to FBBench are excluded. The remaining 48 matches
was.
                                                                                are checked against all 2,413 FBBench clips using player names
   Position. Moving recognition (T7) asks for the sequence of court             from readable scoreboards and image similarity. This check found
areas a player moves through, hitting localization (T8) asks for the            no overlapping matches. Two of the 48 videos are copies of the
court area of the last hit, and hitting prediction (T9) asks where the          same broadcast, so one copy is removed. The remaining 47 matches
next shot will land.                                                            are split into 42 training matches (11,000 questions, 1,190 rallies)
                                                                                and five validation matches (1,100 questions, 157 rallies).
   Cognition. Hitting comment (T10) and round comment (T11) ask
for the best description of the last hit and of the rally, and pointer             Question-only checks. A rule that selects the option text most
recognition (T12) asks why the point was won or lost.                           often correct in training scores 26.2% on the generated validation
Birdseye: Full 3D Rally Reconstruction from Monocular Badminton Video


Table 6: Multiple-choice accuracy (%) on FBBench [10] (chance 25%). Published results use all 2,413 questions. Ours exclude
round counting (T2), leaving 2,330. T1–T12 follow FBBench task order. † FineBadminton results at 2 fps. S denotes hit-centric
keyframe selection and C denotes coordinate-guided condensation. Models marked “+ S + C” were fine-tuned on about 60K QA
pairs.


                                                                    Count                    Action               Position          Cognition
model                               input                     T1        T2     T3     T4      T5      T6     T7     T8       T9   T10 T11 T12          overall
reported in FineBadminton†
Gemini 2.5 Pro             video                             34.5       39.8   26.2   26.8    35.0    22.0   27.0   31.5   22.5   49.6   45.6   62.0    36.1
Gemini 2.5 Pro + S         video                             39.5       33.7   26.9   27.2    35.5    27.0   29.0   35.0   26.5   52.4   46.8   67.2    38.6
Doubao 1.5 Pro             video                             35.5       27.7   34.6   22.0    25.0    18.0   20.0   30.5   26.0   53.2   44.8   53.2    33.6
Doubao 1.5 Pro + S         video                             35.5       36.1   36.9   22.4    28.5    19.5   24.0   34.0   22.5   52.0   48.4   57.2    35.5
GPT-4.1                    video                             23.5       14.5   30.8   30.4    27.5    30.0   20.0   15.0   24.0   44.0   39.2   51.2    30.8
GPT-4.1 + S                video                             23.0       20.5   31.5   28.0    30.5    32.0   22.0   19.5   24.5   44.8   40.0   55.2    32.4
Qwen2.5-VL-7B              video                             24.0       22.9   23.1   20.0    19.5    16.5   26.0   20.5   20.5   24.0   24.8   32.8    23.1
Qwen2.5-VL-7B + S + C      video                             35.0       28.9   27.7   36.8    22.0    43.5   28.0   27.5   49.0   68.0   56.8   56.4    42.1
VideoLLaMA3-7B             video                             21.0       12.0   15.4   6.8     22.0    12.0   15.0   10.0    6.0   18.0   22.0   16.0    14.9
VideoLLaMA3-7B + S + C video                                 26.0       28.9   19.2   34.0    27.0    40.0   20.0   34.0   48.0   66.0   52.0   54.0    39.5
fine-tuned on our 11,000 questions (ours); 2,330 questions without T2
Qwen2.5-VL-3B               none                  24.0 – 35.4 24.8                            26.0    27.5   23.5   23.0   27.5   25.2   28.8   25.6    26.2
Qwen2.5-VL-3B               video                 62.5 – 51.5 24.0                            25.0    28.0   25.5   26.0   15.5   38.8   44.0   40.0    34.3
Qwen2.5-VL-3B               2D                    53.5 – 40.0 20.0                            34.5    26.5   21.0   17.0   21.5   24.4   40.4   48.0    31.4
Qwen2.5-VL-3B               Birdseye              51.5 – 49.2 24.8                            28.0    33.0   21.0   18.5   19.0   30.0   38.0   48.4    32.6
Qwen2.5-VL-7B               none                  25.0 – 59.2 25.6                            27.0    24.5   23.5   17.5   21.5   22.0   28.4   30.0    26.6
Qwen2.5-VL-7B               video                 53.0 – 35.4 25.2                            27.5    28.0   30.5   46.0   22.0   18.0   34.8   35.2    31.9
Qwen2.5-VL-7B               2D                    72.0 – 37.7 23.2                            29.0    37.0   24.5   44.0   59.5   27.2   35.6   46.8    39.2
Qwen2.5-VL-7B               Birdseye              74.5 – 41.5 56.0                            28.0    60.0   50.5   73.5   67.5   43.2   56.0   56.0    55.4
Qwen3.5-9B                  none                  21.5 – 29.2 23.2                            26.0    29.5   25.0   24.5   19.5   28.4   25.6   26.8    25.3
Qwen3.5-9B                  video                 77.0 – 50.8 27.6                            50.5    48.5   77.5   71.5   54.0   53.2   60.4   66.8    57.7
Qwen3.5-9B                  2D                    74.5 – 50.0 26.4                            30.5    34.5   67.5   44.0   44.5   64.8   39.6   50.8    47.6
Qwen3.5-9B                  Birdseye              77.5 – 51.5 47.2                            44.5    72.5   95.5   96.0   53.5   72.4   67.6   72.4    68.5
zero-shot, no QA training; 2,330 questions without T2
Gemini 3.8 Flash             none               38.5                     –     43.1   22.9    46.0    20.1   29.6   14.5   20.0   50.0   70.7   73.5    40.2
Gemini 3.8 Flash             video (16 frames) 65.0                      –     46.2   38.0    64.5    61.5   78.0   83.5   63.5   83.6   80.4   81.6    68.7
Gemini 3.8 Flash             2D                 55.5                     –     41.5   41.6    46.5    50.0   82.0   88.5   49.5   81.2   66.8   76.4    62.8
Gemini 3.8 Flash             Birdseye           86.5                     –     59.2   44.4    70.5    74.0   94.5   96.0   71.5   92.0   76.8   80.4    77.1


questions and 28.1% on the eleven evaluated FBBench tasks, with                        variant contains the question and options alone. The question is
25% chance accuracy. In all 400 FBBench hitting-localization and                       formatted as follows:
landing-prediction questions, the correct answer determines the
                                                                                                Question: <question>
set of four options. The generated questions sample distractors
                                                                                                Options:
from alternative values of the same field. The question-only model
                                                                                                A. <option>
measures how much can be answered from the question and options                                 B. <option>
alone.                                                                                          C. <option>
                                                                                                D. <option>
  Annotation checks. An automated check confirmed that the stroke,                              Answer with the letter only.
court-area, and hit-count answers match their source annotations.
The generation script and questions will be released.                                  The fine-tuned Qwen models use this system prompt:
                                                                                                You answer multiple-choice questions about a
B.3     Prompts and Input Formatting                                                            badminton video clip from a broadcast camera.
Each input uses a system prompt followed by a user message con-                                 ’top’ is the player at the top of the screen (far
taining the clip input, question, and answer options. The None                                  side), ’bottom’ the player at the bottom (near
                                                                                                                                 Ciro Zhang


       side). Reply with the letter of the correct                           z up). One line per time step: t=seconds |
       option only.                                                          top: p=pelvis x,y lw/rw=left/right wrist x,y,z
Gemini 3.8 Flash uses the following system prompt:                           r=racket head x,y,z | bottom: same | s=shuttle
                                                                             x,y,z. ’-’ = player not seen.
       You answer multiple-choice questions about one
       badminton rally. ’top’ is the player at the top               The corresponding Birdseye line for the same frame is:
       of the broadcast picture (far side of the net),                       t=0.2 | top: p=399,1054 lw=431,1017,99 rw=365,1008,99
       ’bottom’ the player at the bottom. Reply with                         r=376,973,110 | bottom: p=286,352 lw=274,389,102
       the letter of the best option only.                                   rw=307,391,119 r=273,382,105 | s=301,471,103

   Video. The Qwen models receive video at 2 fps and 448 pixels      At this frame, the 2D shuttle detection is missing, while Birdseye
wide, with at most 64 frames evenly sampled for longer clips. Gem-   places the shuttle 1.03 m above the court on the bottom player’s
ini receives 16 evenly spaced images at 512 pixels wide. For ques-   side. Both text inputs are sampled at 5 Hz, with a lower rate for
tions about a time window within a clip, the Qwen models receive     clips that would exceed 60 lines. The model infers hit times from
that window for every input type. Gemini’s text inputs cover the     the input.
specified window, while its video frames span the full clip.
                                                                     B.4    Fine-Tuning and Inference Settings
  2D.. The text begins with this legend:                             LoRA adapters (rank 16, 𝛼 = 32, dropout 0.05) are applied to the
       2D TRACKS (image coordinates 0-1000, x to the                 attention and MLP projections of each Qwen language model. The
       right, y downwards). One line per time step:
                                                                     vision encoder is frozen. Each input variant is fine-tuned separately
       t=seconds | top: f=feet h=head lw/rw=left/right
                                                                     on the same 11,000 questions for one epoch using AdamW with
       wrist | bottom: same | s=shuttle. ’-’ = not
       detected.                                                     a learning rate of 10−4 , zero weight decay, 5% linear warm-up,
                                                                     and cosine decay. Training uses 16 questions per update, gradient
An example line is:
                                                                     clipping at norm 1, and gradient checkpointing. Each run uses
       t=0.2 | top: f=559,431 h=560,309 lw=581,342
                                                                     one NVIDIA H100 or L40S GPU. Qwen3.5-9B is run with thinking
       rw=540,351 | bottom: f=486,674 h=- lw=473,530
       rw=504,506 | s=-
                                                                     disabled.
                                                                        The loss is cross-entropy over the four option letters at the an-
  Birdseye. The text begins with this legend:                        swer position. At inference, the Qwen models select the most likely
       3D RECONSTRUCTION (court coordinates in cm: x                 letter. Gemini 3.8 Flash is queried via OpenRouter with low reason-
       across the court 0-610, y along it 0-1340 from                ing effort and an output limit of 6,000 tokens. The first option letter
       the bottom player’s baseline, net at y=670,                   in the reply is scored, and replies without one count as incorrect.
