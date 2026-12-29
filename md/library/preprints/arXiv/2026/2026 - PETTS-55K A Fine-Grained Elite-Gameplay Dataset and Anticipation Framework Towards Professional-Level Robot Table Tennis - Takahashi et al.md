<!-- source: library/preprints/arXiv/2026/2026 - PETTS-55K A Fine-Grained Elite-Gameplay Dataset and Anticipation Framework Towards Professional-Level Robot Table Tennis - Takahashi et al.pdf -->
<!-- item: https://arxiv.org/abs/2612.44575 -->
<!-- authors: Naoya Takahashi, Yamen Saraiji, Yin Bi, Christian Conti, Etienne Walther, Hamdi Sahloul, Peter Dürr -->
<!-- machine conversion from the stored PDF via pdftotext, 2026-12-29; equations, tables and figures are NOT preserved - consult the PDF for those -->

# PETTS-55K: A Fine-Grained Elite-Gameplay Dataset and Anticipation Framework Towards Professional-Level Robot Table Tennis

                                         PETTS-55K: A Fine-Grained Elite-Gameplay Dataset and Anticipation
                                             Framework Towards Professional-Level Robot Table Tennis

                                         Naoya Takahashi1∗ , Yamen Saraiji2 , Yin Bi1 , Christian Conti2 , Etienne Walther1 , Hamdi Sahloul1 , Peter Dürr2
                                                                  1 Sony AI, Zürich, Switzerland, 2 Sony AI, Tokyo, Japan


                                                                                                                     Current & history of state
                                            Abstract— High-speed human-robot interaction demands                     Prediction of next shot
                                                                                                                     Camera ray

                                         perception, prediction, and action within fractions of a second.                                         GCS


                                         Robot table tennis exemplifies this challenge: with the time
arXiv:2612.44575v1 [cs.RO] 28 Dec 2026




                                         between consecutive shots often under 500 ms in professional                                                                  Side view


                                         games, anticipating the opponent’s shot before racket-ball
                                         contact is critical for pre-positioning and stroke preparation.
                                         Existing anticipation approaches rely on coarse observations
                                         such as player keypoints from low-resolution or single-camera
                                         video, and either omit ball spin or infer it from noisy trajec-                                                               Top view


                                         tories, discarding fine-grained cues such as racket orientation
                                         that expert players routinely exploit. We propose a real-time       Fig. 1. Overview of the framework. Our model predicts the opponent’s
                                         pre-shot prediction framework that leverages rich, multi-modal      future shot (red) given the fine-grained game state including ball positions,
                                         game-state representations — including racket position and          spin, 6DoF racket pose, and player pose (blue). Accurate fine-grained data
                                                                                                             is obtained by 6–15 cameras covering a large volume of the court. The spin
                                         orientation, ball position and spin, and player pose — to predict   is directly measured using three Gaze Control Systems (GCSs) [12].
                                         the post-contact ball state in 3D space and time-to-contact. To
                                         enable this, we introduce a markerless racket pose estimation
                                         pipeline based on a CNN combining keypoint detection with           resolution or single-camera video, and either omit ball spin
                                         gradient-based orientation fitting, achieving 3.2◦ orientation      or infer it from noisy trajectories. Fine-grained cues such as
                                         accuracy at 100 Hz. Our prediction framework achieves 0.94          racket orientation, which directly encodes the intended ball
                                         m/s and 4.8◦ accuracy in predicting the opponent’s shot velocity    direction and spin and is routinely exploited by expert players
                                         200 ms before racket contact with real-time inputs, and 1.40 m/s
                                                                                                             [11], are thus discarded. Since spin is a primary determinant
                                         and 5.0◦ for players unseen in training, cleanly outperforming
                                         prior approaches. We further present a large-scale table tennis     of post-contact ball behavior at the expert level, its accurate
                                         dataset of over 55, 000 shots from games of 38 professional and     measurement is also indispensable for reliable prediction.
                                         elite players, captured with 6–15 synchronized cameras and             To address these limitations, we propose a fine-grained
                                         providing 3 mm ball localization, direct spin measurements,         pre-shot prediction framework that takes as input the racket
                                         6DoF racket pose, and player pose at 100–200 fps. To our
                                         knowledge, this is the first large-scale dataset of elite and
                                                                                                             position and orientation, ball position and angular velocity,
                                         professional games with spin, 6DoF racket pose, and player          and player pose, and predicts the full post-contact ball state
                                         pose, and will be made publicly available for a broader range       together with the time-to-contact. Enabling such fine-grained
                                         of research such as physics modeling, game analysis, player         models requires a dataset capturing gameplay of elite1 or
                                         behavior modeling, and human motion modeling.                       professional players with high measurement fidelity across
                                                                I. I NTRODUCTION                             all modalities. Existing datasets either reconstruct trajectories
                                            High-speed human-robot interaction is essential for many         from monocular/stereo video — introducing large localiza-
                                         time-critical tasks, such as manufacturing or rescue robotics.      tion errors and rarely providing spin or racket orientation —
                                         Robot table tennis has long been regarded as a challenging          or achieve high accuracy only in confined lab settings with
                                         benchmark for such interaction [1]–[8], requiring a robot to        sub-expert players (Table I). We resolve this trade-off with a
                                         perceive, predict, and respond to a highly dynamic opponent         novel dataset of elite and professional matches recorded by
                                         in real time. In professional-level play, the average time          6–15 synchronized cameras covering a large court volume,
                                         between consecutive shots is approximately half a second,           providing 3 mm ball localization at 200 Hz, direct spin
                                         leaving an extremely narrow window for perception, plan-            measurements [12], [13], player pose with 17 keypoints, and
                                         ning, and execution. Relying solely on robot hardware agility       6DoF racket pose. Leveraging these data, we further propose
                                         to address the short reaction time can be very expensive,           a real-time markerless racket pose estimation method based
                                         inefficient, or unsafe. Within this constraint, anticipation —      on a CNN that operates on an unaltered racket, essential for
                                         the ability to predict the opponent’s next shot before it is        fair gameplay against the robot.
                                         executed — plays a critical role in enabling a player or robot         The contributions of this work are:
                                         to pre-position itself and prepare an appropriate return stroke.       • A real-time pre-shot prediction model that leverages
                                            Existing anticipation approaches [2], [9], [10] rely on                fine-grained game state — including racket orientation,
                                         coarse observations such as player keypoints from low-
                                                                                                                1 defined here as competitive athletes with over ten years of intensive
                                           ∗ Corresponding author: Naoya.Takahashi@sony.com                  training.

    player pose, and ball angular velocity — to outperform         online video by leveraging table keypoints of known physical
    baselines relying on coarser features. The proposed            dimensions. While this strategy enables large-scale data
    model achieves 0.94 m/s and 4.8◦ accuracy in predicting        collection from broadcast footage, it inherits the fundamental
    the opponent’s next shot velocity 200 ms prior to racket       limitations of monocular depth estimation: limited positional
    contact for seen players and 1.40 m/s and 5.0◦ for             accuracy and the unavailability of ball spin or racket ori-
    unseen players.                                                entation. TT4D [21] extends this monocular reconstruction
  • A markerless racket pose estimation pipeline combin-           paradigm [9], [14], [15] to a larger online-video corpus
    ing keypoint detection with gradient-based orientation         but shares the same accuracy limitations. Multi-camera se-
    fitting, achieving median 3.2◦ accuracy at 100 Hz with         tups with calibrated cameras can achieve much higher 3D
    8 ms latency.                                                  accuracy through triangulation. TT3D [15] provides 130
  • A large-scale dataset of over 55, 000 shots from 10,000+       ball trajectories recorded with a multi-camera system. Spin-
    rallies of professional and elite players, with fine-          DOE [13] provides direct spin measurements by detecting
    grained multimodal measurements. To our knowledge,             a dot pattern marked on the ball surface, but the data come
    it is the first such dataset with spin, 6DoF racket pose,      from a ball-throwing machine rather than real play. Schwarcz
    and player pose, and it will be made publicly available        et al. [22] describe a proprietary dataset in which only a
    to support broader research including physics modeling,        coarse three-class spin label is inferred from trajectories
    tactics learning, and human behavior modeling.                 captured by a stereo camera.
                                                                      Our dataset is the first large-scale collection of elite and
                     II. R ELATED WORK
                                                                   professional match play to provide accurate 3D ball posi-
A. Anticipation                                                    tion and spin, 6DoF racket pose, and player pose together,
   Although robot table tennis has been an active research         captured with a synchronized multi-camera system of 6–15
domain for decades, relatively little work explores anticipa-      cameras.
tion of the opponent’s shot. Wang et al. [10] use Gaussian
                                                                   C. Racket pose estimation
process regression (GPR) to map incomplete racket and ball
observations to a predicted hitting-plane intersection. This is       Accurate racket pose recognition is essential for anticipat-
extended to a partially observable Markov decision process         ing shot outcomes in table tennis [11]. Early work by Wang
that infers a human opponent’s intended target [2]. Wu and         et al. [10] employed conditional random fields to segment
Koike [16] predict the landing point of a serve before ball        and localize the racket from three overhead cameras, recov-
contact using a single RGB camera and an LSTM-based                ering coarse position and orientation at 60 Hz. Recent 6DoF
pose prediction network. Because the focus is on the serve,        pose estimation follows two paradigms. Indirect methods
the ball state prior to contact is limited to a near-vertical      detect 2D keypoints or establish 2D-3D correspondences
toss without spin, considerably simplifying the problem.           and solve the pose via PnP or Kabsch algorithms with
Rahmanian et al. [17] leverage model uncertainty to trigger        RANSAC [23], [24]; although accurate, these multi-stage
earlier robot motion, but evaluate only in simulation. LATTE-      pipelines incur latency from sequential processing. Direct
MV [9] predicts ball state and pose autoregressively with          end-to-end regression methods such as GDRNPP [25] and
a Transformer trained on monocular video reconstructions,          FoundationPose [26] achieve state-of-the-art accuracy on
showing improved return rate offline via pre-positioning the       BOP benchmarks but target static scenes and do not meet
robot end effector based on the prediction. Beyond table           real-time constraints. Single-stage keypoint detectors such as
tennis, LSTM- and Transformer-based models have been               YOLOv8-Pose [27] and EfficientPose [28] offer favorable
applied to predict shot direction in tennis [18], [19] and         speed-accuracy tradeoffs, but monocular methods cannot
stroke sequences in badminton [20], however, only in 2D            resolve the full orientation of a near-planar object like a
space and/or as discrete categorical outputs.                      racket.
   All these approaches rely on coarse game-state representa-         Building on previous work, our method combines a
tions: low frame rates (30–60 Hz), omission of key variables       lightweight TensorRT-accelerated keypoint detector based on
(spin, racket pose, player pose), or noisy 3D reconstructions,     YOLOv8-Pose with multi-view triangulation and gradient-
and outputs are often categorical in 1D or 2D space [2], [10],     based orientation fitting, achieving full 6DoF markerless
[18], [20]. Demonstrations frequently use amateur players          racket pose estimation within 8 ms end-to-end—well within
whose shots exhibit lower spin, speed, and diversity than          the latency budget required for anticipatory robot control at
professional play [2], [10], [16]. In contrast, our work targets   100 Hz.
professional-level complexity with real-time prediction of
                                                                                    III. P RE - SHOT PREDICTION
continuous 3D ball state from fine-grained ball, racket, and
player states at 100 Hz.                                              The goal of the pre-shot prediction model is to predict,
                                                                   in real time and prior to the opponent’s racket-ball contact,
B. Table Tennis Datasets                                           the post-contact ball state sprc = (xprc , v prc , ω prc ) and the
   Table I summarizes publicly available table tennis datasets     time-to-contact tC , where xprc , v prc , ω prc ∈ R3 denote the
that include 3D game-state information. LATTE-MV [9] and           ball position, velocity, and angular velocity immediately after
TTHQ [14] reconstruct 3D ball positions from monocular             racket contact.

TABLE I.     Comparison of table tennis datasets that contain 3D information of the game. (△) indicates the value is inferred from a monocular camera.

                                         Ball                                Racket              Player      Elite-level                 Sampling-rate
          Dataset                                                                                                          # Cameras                              Size
                                   Position   Spin             Position         Orientation       pose         game                          [Hz]
     LATTE-MV [9]                        (△)                        (△)                           (△)            ✓            1               30              73,222 shots
       TTHQ [14]                         (△)        (△)             (△)                                          ✓            1              25-60            ∼870 shots
      SpinDOE [13]                       ✓          ✓                                                                         2               145             200 throws
       TT3D [15]                         ✓                                                                                   >2               200              130 shots
                                                                                                                                            200 (ball)
   PETTS-55K (Ours)                      ✓          ✓               ✓                   ✓             ✓          ✓           6-15                            55, 000+ shots
                                                                                                                                       100 (racket&player)

                    𝑥ො 𝑝𝑜𝑠𝑡 𝑣ො 𝑝𝑜𝑠𝑡 𝜔
                                    ෝ 𝑝𝑜𝑠𝑡 𝑡𝐶                         Residual block

                                                                +
                                                                                                          in axis, and feed the mean of the rest (ω̄) via adaptive
                      𝑥 Head                                                                              instance norm (AdaIN) [30]. The network is exported to
                    Residual block                         ReLU, Linear
                          head
                             headÏ
                                head                          AdaIn                                       TensorRT for real-time execution. Due to the compact design,
                                                        BN, ReLU, Linear                                  the runtime latency is 0.48 ms on an NVIDIA RTX A5000,
                                          ×N                                  spin                        demonstrating high efficiency.
                    Residual block                                        Input block

                                                                c                                         B. Training
                         pooling
                                                          BN, ReLU, Conv
                                                                c
                                                                                                            During training, we randomly sample the ball sequence
                      Input block
                                                          BN, ReLU, Conv                                  of window length L at tC ∈ [0, 400] ms before the racket
                          𝑥𝑖 , 𝑟𝑖 , 𝑘𝑖
                      𝑖 = 0, … , 𝐿 − 1
                                                𝜔
                                                ഥ             Conv                                        contact and feed it to the network. A combination of MSE
                                                                                                          and L1 losses is used across the prediction heads, weighted
Fig. 2.   Network architecture of the proposed pre-shot prediction model.                                 by αi as
                                                                                                                ∑︂                         ∑︂
A. Network architecture                                                                                    L=       αj MSE(ŝprc    prc
                                                                                                                               j , sj ) +        αk ∥ŝprc  prc
                                                                                                                                                       k −sk ∥1 . (2)
                                                                                                               j∈{x,v}                       k∈{ω,tC }
   To enable real-time prediction with low latency and high
frequency, we design a compact CNN architecture as shown                                                  The target post-racket-contact ball position xprc and velocity
in Fig. 2. Specifically, the model f takes as input a sequence                                            v prc are obtained by applying an extended Kalman smoother
of ball observations b0:L−1 = (x0 , ω0 , . . . , xL−1 , ωL−1 ),                                           with a ball physics model [31] on each segment of the
racket states r0:L−1 = (p0 , ϕ0 , . . . , pL−1 , ϕL−1 ), and player                                       measured free-flight trajectory (between consecutive contacts
keypoints k0:L−1 ∈ RK×3×L with context length L and                                                       on the table or racket) to obtain physically plausible ball
predicts the post-contact states as                                                                       states including velocity.
              ŝprc , t̂C = f (b0:L−1 , r0:L−1 , k0:L−1 ),                                      (1)                          IV. PETTS-55K DATASET
                                                                                            3                We introduce the Professional and Elite Table Tennis Shots
where K denotes the number of keypoints, pi ∈ R and
ϕi ∈ Rγ denote the position and orientation of the racket                                                 55K (PETTS-55K) dataset, a large-scale collection of over
at time i, respectively. We adopt the 6D continuous rotation                                              55, 000 shots captured from games of professional and elite
representation [29], which parametrizes orientation by two                                                players on three large courts. The dataset provides accurate
orthogonal unit vectors aligned with the racket’s face normal                                             3D ball and racket positions, 6DoF racket orientation, ball
and handle axis. We observed that all these inputs provide                                                angular velocity (spin), and full-body player pose.
complementary information and contribute to improved per-
formance (Sec. VI-B.2), validating the importance of fine-                                                A. Data collection setup
grained information usage. The sequence of ball positions,                                                   Camera setup: We recorded gameplay of elite and pro-
racket states, and player keypoints are first processed by the                                            fessional players across three environments with increasing
input block consisting of 1D convolution layers of kernel                                                 court size and camera coverage, summarized in Table II. In
size 2 and skip connections, which provides direct access to                                              all setups, cameras are rigidly mounted on overhead truss
both shallow input features and deeper representations. This                                              structures surrounding the court, hardware-synchronized, and
block learns to denoise the input sequence and extract an                                                 operated at 200 Hz with global shutter and 1440×1080 pixel
implicit representation of the ball and racket dynamics. The                                              resolution; all sensors share a common hardware clock. Cam-
residual blocks take the pooled representation as input and                                               era intrinsics and extrinsics are calibrated with an AprilGrid
map it to the target post-racket-contact ball state. The residual                                         target using Kalibr, with camera, VIVE, and table frames
blocks consist of two parts: N shared blocks and heads                                                    aligned (camera-to-table via a rigid ball jig on the table cor-
dedicated to predicting position x̂prc , velocity v̂ prc , angular                                        ners). Triangulated 3D ball position achieves 1.58±0.74 mm
velocity ω̂ prc , and time until contact t̂C . Since ball spin is                                         error (mean ± std) against a center jig at net height and 3 mm
nearly constant in flight [13], we aggregate spin measured                                                mean error across the table against an AprilTag-mounted ball.
since the previous shot up to the current frame: among the                                                   Spin measurement: We use SpinDOE [13] in Setup A
last 30 valid samples, we discard those deviating from their                                              and Setup B with a marked ball, while three GCSs [12]
component-wise median by >30% in magnitude or >20◦                                                        are used in Setup C to measure the spin of an unmarked

TABLE II. Summary of the three recording setups used to collect the          a                            b
PETTS-55K dataset.

    Setup   # Games   # Players   # Cameras   Court size [m]   Spin
      A       139         6           6        5 × 8 × 2.7     [13]
      B        53         9          14        6 × 12 × 3      [13]
      C       462        27       12+3GCS      7 × 12 × 5      [12]
                                                                             c                            d

ball; magnitude/axis errors are <1%/2.4◦ and 1.2%/1.5◦ ,
respectively (verified via a ball spinner [12], [13]).
   6DoF racket pose: To obtain ground-truth racket orien-
tation for training and evaluation of the image-based racket
pose estimation method, we rigidly mount an HTC VIVE
tracker 3.0 on the end of the racket handle in Setup A and
Setup B. The tracker provides a 6DoF pose at 80–100 Hz                Fig. 3. a. Histogram of shot speed. b. Histogram of shot spin magnitude.
with sub-millimeter positional and sub-degree orientational           c. 2D histogram of shot position. Shots in x < 0 are projected to x > 0.
                                                                      Red box shows the table. d. Histogram of time duration from racket contact
static accuracy via external base station tracking [32]. A            to table contact.
rigid-body calibration procedure maps the tracker coordinate
frame to the racket face frame. This ground truth is used             rad/s). The time from the racket contact to the table bounce
to supervise our markerless estimator and as the predictor’s          ranges from 0.08 to 1.4 s, with an average of 0.39 s. These
racket input in Setup A. In Setup C games, players use                statistics illustrate that PETTS-55K indeed covers a wide
unaltered rackets for full competitive play, and only the             range of shots representative of professional games [34],
trained markerless racket pose estimator (Sec. V) is used,            [35].
evaluated against VIVE on a separate Setup C demo session
and 21 Setup B games (Sec. VI-A).                                             V. R ACKET POSE ESTIMATION FROM IMAGES
   Player pose estimation: To recover 3D player skeletal                 We propose a markerless, multi-view racket pose esti-
poses at 200 Hz, we apply multi-view 2D pose estimation               mation pipeline that recovers full 6DoF pose (position and
with triangulation. The 2D poses, formatted as 17 COCO                orientation) of the racket in real time without physical
keypoints, are extracted using the YOLO11-pose model [33].            modifications to the equipment. The pipeline comprises four
Coverage of the player’s side of the court is achieved using          stages: (1) keypoint detection using a CNN, (2) multi-view
six cameras in Setups A and B, and four cameras in Setup              triangulation for 3D position recovery, (3) gradient-based
C.                                                                    orientation fitting using reprojection error minimization, and
   Player information: We invited in total 38 elite or profes-        (4) temporal filtering for position using an Extended Kalman
sional players who have over ten years of intensive training          Filter (EKF), and for orientation using a Multiplicative
experience to play competitive games. In Setup A, six elite           Extended Kalman Filter (MEKF). For the EKF, we model the
male players played 139 games. In Setup B, eight male                 racket’s linear motion using a constant-velocity assumption:
and one female elite players played 53 games. In Setup C,                      [︃ ]︃ [︃
                                                                                 pk
                                                                                                         ]︃ [︃
                                                                                          I3×3 ∆tI3×3 pk−1
                                                                                                                    ]︃
five male and six female professional players, as well as                             =                                + wk−1 ,   (3)
                                                                                 vk       03×3     I3×3        vk−1
eight male and eight female elite players, played 462 games
against the robot that demonstrates competitive performance           where pk and vk are the 3D position and velocity vectors
against elite and professional players [8]. Note that four            at step k, ∆t is the frame delta, and wk−1 is the Gaussian
players in Setup B and C overlap. Informed consent was                process noise.
obtained from all the players.
                                                                      A. Keypoint Detection
   Annotation: Rally boundaries and ball contact events
(with the racket, table, and net) are first annotated automati-          We train a YOLOv8-Pose model to jointly detect the racket
cally by detecting abrupt changes in ball velocity. These an-         bounding box and four semantic keypoints representing two
notations are then manually verified and corrected to remove          orthogonal axes of the racket face (the endpoints of the
false positives, false negatives, and temporal misalignments.         face normal axis and the lateral axis). Each keypoint is
   Data release: The dataset will be released upon publica-           predicted with an associated confidence score. The model
tion under CC BY-NC 4.0 with format docs, loading scripts,            takes 640 × 640 pixel crops as input, obtained by cropping
and the Sec. VI-B.1 player-disjoint split.                            regions of interest (ROIs) around the player’s hand using
                                                                      real-time player pose estimates. This ROI-guided cropping
B. Data statistics                                                    reduces the search space and enables the use of a compact
  We analyze the statistics of the PETTS-55K dataset. Fig. 3          network without sacrificing detection accuracy.
shows that it contains wide ranges of shot speed, spin, and              The model is deployed using TensorRT with FP16 pre-
shot position, covering shot speeds up to 30.6 m/s, spin              cision, enabling batched inference across all camera views
magnitudes up to 978 rad/s, and shot positions up to 5.6              simultaneously. Non-maximum suppression (NMS) with an
m from the table center. The dataset contains 666 extremely           IoU threshold of 0.8 is applied to resolve duplicate detections
high-speed shots (>20 m/s) and 2,186 high-spin shots (>600            per view.

                                                                    TABLE III. Racket pose estimation accuracy (median error) evaluated
B. Multi-view Triangulation                                         against VIVE tracker ground truth. Our multi-view gradient-based fitting
                                                                    significantly outperforms monocular and SVD baselines in orientation
   Given 2D keypoint detections from N cameras (N ∈                 accuracy while maintaining real-time latency.
[6, 12]) with known intrinsic and extrinsic calibrations, we
triangulate the racket center to obtain its 3D position.                                            Position    Orientation   Latency
                                                                         Method
                                                                                                    err [mm]      err [◦ ]     [ms]
Detections with confidence below 0.7 are discarded, and
                                                                         Mono PnP (single view)       28.4          12.6         4.2
RANSAC-based outlier rejection ensures robustness against                Multi-view SVD                4.1           8.3         5.8
occasional false detections. The use of multiple viewpoints              Ours (w/o MEKF)               3.8           4.7         7.1
provides < 3 mm triangulation accuracy and eliminates the                Ours (full pipeline)          3.8           3.2         8.0
depth ambiguity inherent in monocular approaches.

C. Orientation Fitting
   Recovering the full orientation of a near-planar object from
2D projections alone is ill-conditioned from a single view.
We exploit multi-view geometry to resolve this ambiguity
through a gradient-based optimization that minimizes the
reprojection error of two 3D model axis vectors across all
observing cameras.                                                  Fig. 4. Raw per-frame racket orientation error versus time-to-contact in
   Specifically, let q ∈ SO(3) denote the racket orientation        Setup B games (mean ± std across shots).
parameterized as a unit quaternion. Given the triangulated 3D
                                                (k)                 E. Latency Analysis
position p and detected 2D keypoint axes {ai } for camera
i and axis k ∈ {1, 2}, we minimize:                                    The racket pose estimation pipeline achieves a latency of
                                                                    approximately 8 ms at 100 Hz frame rate on an NVIDIA
                   N          2
             1    ∑︂         ∑︂  (k) ⃦  (k)                         RTX A5000 GPU, decomposed as: camera image acquisition
                                ci ⃦1−âi ·πi (q·m(k) +p)⃦ (4)
                                                         ⃦
 E(q) = ∑︁              wi                                          (<3 ms), batched keypoint detection using TensorRT for
             j wj i=1        k=1
                                                                    all cameras (∼3 ms), and pose estimation: triangulation,
where m(k) are the 3D model axis endpoints (0.15 m                  orientation fitting and Kalman filtering (<2 ms). In parallel,
from the racket center), πi (·) is the normalized projection        ball position (7.5 ms), player pose (8 ms), and GCS spin (3
                      (k)                                           ms) run, followed by pre-shot prediction (0.48 ms), yielding
through camera i, âi is the observed 2D axis direction,
 (k)                                                                <9 ms end-to-end latency.
ci is the keypoint confidence weight, and wi is an adaptive
per-view weight that down-weights outlier cameras during                                       VI. R ESULTS
optimization.
                                                                      We first evaluate the quality of the racket pose estimation.
   Initialized from the previous frame, gradient descent uses
                                                                    Then, we compare the pre-shot prediction models.
1◦ finite differences, initial step 0.05 (halved on error in-
crease), random restarts after 10 rejected steps, and stops at      A. Racket pose estimation accuracy
E(q) < 1.6×10−5 or 3500 iterations. After convergence, we
                                                                       1) Setup: We evaluate our markerless racket pose esti-
resolve the 180◦ axis ambiguity inherent to planar objects by
                                                                    mator against the pre-calibrated, time-synchronized VIVE
evaluating all principal-axis flips and selecting the orientation
                                                                    tracker reference (Sec. IV-A) on two sets: (1) a separate
closest to the previous frame’s estimate, ensuring temporal
                                                                    Setup C demo session (outside Sec. IV-A games), with 9,000
consistency.
                                                                    frames of varied strokes (forehand/backhand, top/backspin)
                                                                    by one player using one tracker-mounted racket on four
D. Temporal Filtering
                                                                    racket cameras; and (2) 21 Setup B games (four players, two
   To further smooth the estimated pose and handle occa-            tracker-mounted rackets) with both VIVE and image-based
sional missed detections, we apply a Multiplicative Extended        poses. We report 3D Euclidean position error and SO(3)
Kalman Filter (MEKF) that jointly estimates the quaternion          geodesic orientation error, and compare against monocular
orientation and angular velocity. The filter uses confidence-       PnP (4 keypoints, single view) and multi-view triangulation
based adaptive measurement noise: when detection confi-             with SVD orientation fitting (without iterative refinement).
dence is low, measurement noise is increased proportionally,           2) Results: Table III compares pose accuracy on the
allowing the filter to rely more on its motion model. This          demonstration data. Our method achieves a median error
enables robust tracking even during fast swings where motion        of 3.8 mm in position and 3.2◦ in orientation, outper-
blur may degrade detection quality. Process noise covari-           forming monocular PnP (28.4 mm, 12.6◦ ) and multi-view
ances are 10−2 , 10−1 , 10−2 , 2 × 10−4 (position, velocity,        SVD (8.3◦ ). Confidence-weighted iterative fitting resolves
orientation, angular velocity); measurement covariances are         the near-planar ambiguity that limits SVD, and the MEKF
2 × 10−2 , 10−1 (position, orientation), scaled by inverse          reduces orientation jitter by 32% with <1 ms overhead. In
confidence (up to 100×). Corrections cap at 13◦ , resetting         Setup B games (Fig. 4), raw per-frame mean orientation
after 10 missed frames.                                             error stays at 4.0–5.1◦ up to 180 ms before contact (where

TABLE IV. Prediction error (mean ± std) at 200 ms before contact for seen (session-disjoint) and unseen (player-disjoint) players. Inputs: spin ω
(real-time, Sec. VI-B.1), player keypoints k, markerless racket position p and orientation ϕ. Metrics: speed |v|, direction ∠v, spin magnitude |ω|, spin axis
∠ω, and time-to-contact tc .

                           Input                          Seen players (n=2238)                                                                       Unseen players (n=269)
    Method
                       ω k p ϕ         |v| [m/s]      ∠v [◦ ]       |ω| [rad/s]    ∠ω [◦ ]                           tc [ms]       |v| [m/s]        ∠v [◦ ]       |ω| [rad/s]       ∠ω [◦ ]      tc [ms]
    Prior                             2.55 ±2.73 10.0 ±6.7 311 ±156 87.0 ±17.5 56 ±67 3.86 ±3.13 10.0 ±7.1 323 ±154 89.0 ±13.8 59 ±36
    LATTE-MV [9]           ✓          2.25 ±2.26 10.3 ±10.4  N/A       N/A      N/A   2.74 ±2.33 7.5 ±6.6    N/A       N/A      N/A
    LATTE-PETTS          ✓     1.71 ±1.93            6.7 ±6.9         N/A            N/A      N/A   2.37 ±2.09 6.4 ±5.6                                              N/A      N/A      N/A
    Ours               ✓ ✓ ✓ ✓ 0.94 ±1.18            4.8 ±3.7        88 ±85       22.7 ±28.3 24 ±20 1.40 ±1.33 5.0 ±3.9                                            100 ±76 22.7 ±28.5 26 ±20
    ⃝-
    1 player        ✓   ✓ ✓ 1.04 ±1.19               5.1 ±3.7       111 ±108 33.7 ±39.8 31 ±24 1.40 ±1.36                                          5.5 ±4.0 111 ±98 27.6 ±30.4 25 ±20
    ⃝-
    2 racket        ✓ ✓     1.39 ±1.59               6.0 ±4.3       177 ±137 76.4 ±43.3 102 ±69 1.82 ±1.70                                         5.8 ±4.3 179 ±138 66.5 ±40.9 99 ±65
    ⃝-
    3 player - ori ✓    ✓   1.37 ±1.46               5.9 ±4.3       113 ±107 39.2 ±43.8 46 ±31 1.74 ±1.52                                          5.5 ±4.3 107 ±89 28.2 ±34.4 70 ±29
    ⃝-
    4 racket - spin   ✓     1.46 ±1.42               6.1 ±4.4       184 ±145 85.6 ±56.0 46 ±32 1.66 ±1.39                                          5.8 ±4.6 200 ±129 67.3 ±56.3 42 ±33

TABLE V. Mean velocity error per setup (seen players, 200 ms before                                                                Female Elite       Male Elite       Female Pro        Male Pro




                                                                                       Speed abs. error [m/s]
contact). Racket pose uses VIVE in Setup A and our markerless pipeline                                                                         Seen players                                     Unseen
in Setups B and C.                                                                                              4

                  Setup A (n=240) Setup B (n=91) Setup C (n=2147)
 Method
                                                                                                                2
                  |v| [m/s] ∠v [◦ ] |v| [m/s] ∠v [◦ ] |v| [m/s]         ∠v [◦ ]
 Prior              3.02       14.9     3.12       12.3      2.52          9.9
 LATTE-MV [9]       2.98       13.9     2.61        7.1      2.24         10.5                                  0
                                                                                                                     FE1 FE2 FE3 FE4        ME1 ME2 ME3 ME4       FP1 FP2 FP3       MP1 MP2     FE5 ME5 FP4
                                                                                                                    (635) (75) (30) (95)   (180)(123)(332)(320)   (54) (230) (33)   (13) (27)   (86) (49) (134)
 LATTE-PETTS        2.58       13.9     2.20       11.7      1.68          6.5
 Ours               1.52        6.8     1.60        6.1      0.92          4.8         Fig. 5. Per-player speed absolute error of Ours in Setup C (200 ms before
                                                                                       contact, real-time inputs). Shot counts n are shown in parentheses. Boxes
                                                                                       denote the interquartile range (IQR) with median bars, whiskers extend to
prediction matters) and rises modestly around 120–40 ms                                1.5×IQR (fliers omitted), and white diamonds mark per-player means.
due to high swing angular velocity and motion blur; the raw
failure (no-estimate) rate is 26.9% (∼73 Hz effective rate).                           and time-to-contact prediction error |tc − t̂c |. We consider
                                                                                       three baselines:
B. Pre-shot prediction accuracy                                                           • Prior:        the        average    post-contact    ball    state
   1) Setup: We train the model for 400 epochs with a                                       (x̄prc , v̄ prc , ω̄ prc ) is used as the prediction, serving as
batch size of 64 and a learning rate of 1 × 10−4 using the                                  a lower-bound baseline.
AdamW optimizer. Loss weights are (αx , αv , αω , αtC ) =                                 • LATTE-MV [9]: We provide the pre-trained LATTE-
(0.01, 0.1, 0.0005, 0.01) with window L = 4 at 100 Hz (40                                   MV model with the same high-quality ball positions and
ms context). Missing ball positions are linearly interpolated;                              player keypoints from our multi-camera system with
racket and player poses are smoothed via per-dimension 2nd-                                 a context length of 280 ms at 30 fps as the model
order polynomial fits, causally at test time. When player                                   expects. The post-contact ball state is extracted from
keypoints are not available, we feed a learnable embedding                                  the autoregressively predicted trajectory by detecting the
to the model to indicate the absence of player pose infor-                                  change in ball flight direction.
mation. To test unseen-player generalization, all rallies of                              • LATTE-PETTS: LATTE-MV fine-tuned on PETTS-
three held-out Setup C players (pro female, elite male, elite                               55K with its original recipe to quantify our data’s
female) form the unseen-player test set; remaining players                                  benefit over monocular video (training from scratch
are split at session level (70:10:20) into train/val/seen-test                              slightly underperformed fine-tuning).
sets (7364, 1161, 2063, and 253 rallies; no session spans                                 2) Comparison of models: Table IV compares the accu-
splits). Unless noted, markerless racket pose is used for                              racy of the prediction. Our model achieves 0.94 m/s (seen)
training and testing. In Table IV, we use data from Setups                             and 1.40 m/s (unseen) speed error 200 ms before contact,
B and C because they enjoy larger courts, which allow                                  vs. 2.25/2.74 m/s for LATTE-MV [9] and 1.71/2.37 m/s
players to play more competitively. The results in Setup A                             for LATTE-PETTS, with angle errors of 4.8◦ /5.0◦ (about
with the VIVE-based racket pose are reported in Table V.                               half of Prior). Method rankings hold on unseen players.
Models train on offline full-flight spin annotations and test                          The large performance gap between LATTE-MV and the
on real-time spin estimates (Sec. III-A). In Setup C, all                              proposed method is likely due to the fact that LATTE-MV is
inputs (triangulated ball, GCS spin, markerless racket, player                         trained on data reconstructed from monocular video (MV).
pose) come from the deployed real-time perception pipeline,                            As reconstruction of 3D positions from MV is an underde-
evaluating it end to end. As evaluation metrics, we consider                           termined and highly challenging problem, the reconstruction
the velocity magnitude error |∥v prc ∥2 − ∥v̂ prc ∥2 |, velocity                       can be noisy. As a result, the model cannot rely on fine-
                                                        prc prc
angle error in the horizontal plane arccos(Sc (vx,y         , v̂x,y )),                grained details and learns to use only coarse information,
where Sc denotes cosine similarity, spin magnitude error                               which limits performance even when more accurate ball
|∥ω prc ∥2 − ∥ω̂ prc ∥2 |, spin axis error arccos(Sc (ω prc , ω̂ prc )),               and player positions are provided. Fine-tuning LATTE-MV
position error at 100 ms after the bounce ∥xb100 − x̂b100 ∥2 ,                         on PETTS-55K cuts speed error by 24% (seen) and 14%

                                  Ours    Ours − player ①   Ours − racket ②                                                         Seen players                         Unseen players

                   1.8
 Speed MAE [m/s]

                                                                                                      1.6                                                               0.55
                   1.6




                                                                                                                                                   Position error [m]
                                                                                    Speed MAE [m/s]
                                                                                                      1.4
                   1.4                                                                                                                                                  0.50

                                                                                                      1.2
                   1.2
                                                                                                                                                                        0.45
                                                                                                      1.0
                   1.0
                                                                                                                                                                        0.40
                   0.8                                                                                0.8
                                                                                                            20     40          80           160                                20           40          80      160
                         0          100           200             300         400                                Context length [ms]                                                      Context length [ms]
                                           Time to contact [ms]

                                                                                    Fig. 7. Speed MAE (shots common to all models) and position error vs.
                    Fig. 6.   Speed MAE vs. time-to-contact (mean and 95% CI).
                                                                                    context length (200 ms before contact, mean and 95% CI).

(unseen), confirming our accurate data’s benefit.                                      4) Context length: To investigate the effect of context
   Table V shows our model achieves the lowest error across                         length, we compare L ∈ {2, 4, 8, 16} (20, 40, 80, 160
all setups, including markerless Setups B and C. To see the                         ms; Fig. 7). The 40 ms context gives the lowest unseen-
effect of racket pose source, we also compared the prediction                       player speed error and on-par position error (differences
accuracy on 219 held-out Setup B shots (seen players) with                          within 95% CIs). Extending to 80 ms slightly lowers seen-
both VIVE and image-based estimates. Switching to VIVE                              player speed error (0.89 vs. 0.94 m/s) with similar position
lowers speed error only from 1.08 to 0.97 m/s and changes                           error, suggesting partial player-specific fitting. Both 20 ms
angle, spin magnitude, and bounce position errors by ≤2%,                           (insufficient history) and 160 ms (overfitting from higher
confirming robustness to the pose source.                                           dimensionality) degrade accuracy; hence we use 40 ms.
   Fig. 5 breaks down speed MAE per player in Setup C.
Across the 13 seen players, per-player MAE ranges from                              C. Real-world deployment and anticipatory control
0.55 to 1.64 m/s, and all three unseen players fall within                             We deployed the whole pipeline including player pose
this same range, confirming generalization beyond training                          estimation, racket pose estimation, and pre-shot prediction
opponents. Professional players exhibit higher errors and                           in a professional player versus robot match in Setup C (real-
wider spread than elite players, probably due to faster, more                       time inputs, Sec. IV-A, VI-B.1), streaming predictions to the
deceptive strokes and fewer training sessions per pro player,                       robot over ROS 2 alongside the existing match policy [8]
whereas male and female players show broadly comparable                             (which does not yet act on them). The video is available in
distributions within each tier.                                                     the supplemental material.
   We also conducted an ablation study to understand the                               To quantify the benefit of the prediction for robot control,
contribution of each input component by excluding some                              we follow LATTE-MV’s [9] MuJoCo evaluation using a
of the input information and training variant models. Ex-                           gantry-mounted KUKA arm and a model-independent block-
cluding player pose ⃝   1 mainly degrades spin (magnitude                           ing controller targeting the opponent’s half center (see [9]).
error 88→111 rad/s seen, 100→111 unseen) with little speed                          At 200 ms before contact, the robot pre-positions toward each
change, suggesting that the player pose provides complemen-                         model’s predicted hitting pose, shrunk toward the central
tary information to the racket pose. However, when we ex-                           pose (λ=0.5), and switches 200 ms after contact (accounting
clude the racket data ⃝,
                       2 accuracy drops more severely across                        for perception/reaction latency) to the true ball-state pose. No
all metrics, indicating that the model relies more heavily on                       anticipation waits at the central pose; Oracle pre-positions
racket pose information. To understand the importance of                            at the true pose (upper bound). We replay the Setup C test
estimating the racket orientation, we also trained a model                          shots of Table IV with the same real-time inputs; MuJoCo
that excludes racket orientation while keeping the racket                           takes over 100 ms after contact, excluding shots slower than
position ⃝.3 ⃝ 3 matches ⃝   2 in speed but lowers spin and                         5 m/s. A shot is hit upon racket contact and returned if it
timing errors, showing racket position p aids spin and timing                       first lands on the opponent’s half.
more than player pose k; comparing ⃝      1 and ⃝ 3 confirms                           In Table VI, Ours achieves the highest hit and return rates
that fine-grained racket orientation substantially improves                         for both seen (70.2%/59.8%) and unseen (57.6%/45.8%)
performance. With LATTE-MV’s inputs only (ball and player                           players—improving hit/return rates over No anticipation by
keypoints, ⃝),
             4 our model reaches 1.46/1.66 m/s; adding                              9.6/6.5 and 18.2/11.9 points, vs. at most 0.8 (seen) and 6.8
racket pose and spin cuts error by 35% and 16%.                                     (unseen) points for Ball-only (using ball position only) and
   3) Prediction time vs prediction accuracy: Fig. 6 shows                          LATTE-MV. Fine-tuning on PETTS-55K (LATTE-PETTS)
the relationship between the speed prediction error and the                         raises seen-player returns to 58.1% while leaving unseen-
time to contact. We observe a natural trend of decreasing                           player rates largely unchanged. Qualitative comparisons of
error as the prediction is made closer to the time of contact.                      representative simulated shots are included in the supple-
With racket inputs (Ours, ⃝),
                            1 error decreases until ∼100 ms                         mental video.
before contact then plateaus; without racket pose (⃝),
                                                     2 error
stalls at 200 ms and remains 0.3–0.7 m/s higher, showing                                                                       VII. C ONCLUSIONS
racket motion carries outgoing-ball cues beyond ball and                              We present a pre-shot prediction framework for anticipat-
player pose.                                                                        ing the next opponent shot in robot table tennis by leveraging

TABLE VI. Simulated robot hit and return rates [%] (prediction 200 ms
before contact; true ball state available 200 ms after).                        [11] M.-Y. Tang, C.-M. Yang, and H. J.-L. Jwo, “Expert perceptual behavior
                                                                                     under the spatiotemporal visual constraints in table tennis,” The Asian
                           Seen (n=1936)              Unseen (n=236)                 Journal of Kinesiology, vol. 23, pp. 3–10, 2021.
   Method                                                                       [12] Y. Hu et al., “Event-based gaze control system for accurate real-time
                       Hit [%]     Return [%]     Hit [%]     Return [%]             spin estimation in professional ball games,” in Proc. ECCV, 2026.
   No anticipation       60.7         53.3          39.4         33.9           [13] T. Gossard, J. Tebbe, A. Ziegler, and A. Zell, “Spindoe: A ball spin
   LATTE-MV [9]          62.8         53.6          50.8         40.7                estimation method for table tennis robot,” in Proc. IEEE/RSJ IROS,
                                                                                     2023.
   LATTE-PETTS           67.7         58.1          50.0         39.0           [14] D. Kienzle, K. Ludwig, J. Lorenz, S. Satoh, and R. Lienhart, “Uplifting
   Ours                  70.2         59.8          57.6         45.8                table tennis: A robust, real-world application for 3d trajectory and spin
   Ball-only             64.3         54.1          49.2         40.7                estimation,” in Proc. IEEE/CVF WACV, 2026.
                                                                                [15] T. Gossard, A. Ziegler, and A. Zell, “Tt3d: Table tennis 3d reconstruc-
   Oracle                89.6         72.3          89.4         64.0
                                                                                     tion,” in Proc. IEEE/CVF CVPR Workshops, 2025.
                                                                                [16] E. Wu and H. Koike, “Futurepong: Real-time table tennis trajectory
                                                                                     forecasting using pose prediction network,” in Proc. ACM CHI, 2020.
fine-grained information of ball position, spin, 6DoF racket                    [17] N. Rahmanian et al., “Role of uncertainty in anticipatory trajectory
pose, and player pose, addressing key limitations of prior ap-                       prediction for a ping-pong playing robot,” 2023, arXiv:2312.03024.
proaches that rely on coarse, noisy observations from monoc-                    [18] T. Shimizu, R. Hachiuma, H. Saito, T. Yoshikawa, and C. Lee,
                                                                                     “Prediction of future shot direction using pose and position of tennis
ular video. To this end, we introduced a real-time, markerless                       player,” in Proc. ACM MMSports Workshop, 2019, pp. 59–66.
racket pose estimation method. To enable the data-driven                        [19] T. Fernando, S. Denman, S. Sridharan, and C. Fookes, “Memory
framework for robot table tennis, we collected a large-scale                         augmented deep generative models for forecasting the next shot
                                                                                     location in tennis,” IEEE Trans. Knowl. Data Eng., vol. 32, pp. 1785–
game dataset of elite and professional players using 6–15                            1797, 2019.
cameras to obtain high-fidelity game states including ball                      [20] W.-Y. Wang, H.-H. Shuai, K.-S. Chang, and W.-C. Peng, “Shuttlenet:
position, angular velocity, racket pose, and player pose. The                        Position-aware fusion of rally progress and player styles for stroke
                                                                                     forecasting in badminton,” in Proc. AAAI, 2022.
dataset may be useful for a broad range of research topics                      [21] N. Rahmanian, D. Kienzle, T. Gossard, D. Kalaria, R. Lienhart,
including physics modeling, game analysis, player behavior                           and S. Sastry, “Tt4d: A pipeline and dataset for table tennis 4d
modeling, human motion modeling, and more. Experimental                              reconstruction from monocular videos,” 2026, arXiv:2605.01234.
                                                                                [22] S. Schwarcz et al., “SPIN: A high speed, high resolution vision
results validate that the fine-grained information significantly                     dataset for tracking and action recognition in ping pong,” 2019,
improves the prediction accuracy, outperforming the state-of-                        arXiv:1912.06640.
the-art baselines that use coarser information. The simulated                   [23] S. Peng, Y. Liu, Q. Huang, X. Zhou, and H. Bao, “PVNet: Pixel-wise
                                                                                     voting network for 6dof pose estimation,” in Proc. IEEE/CVF CVPR,
anticipatory robot control experiment further confirms that                          2019, pp. 4561–4570.
our pre-shot prediction using fine-grained observations im-                     [24] B. Tekin, S. N. Sinha, and P. Fua, “Real-time seamless single shot 6d
proves the robot’s return rate, outperforming all baselines. In                      object pose prediction,” in Proc. IEEE/CVF CVPR, 2018, pp. 292–301.
                                                                                [25] X. Liu et al., “GDRNPP: A geometry-guided and fully learning-based
addition, the proposed prediction framework was deployed                             object pose estimator,” IEEE Trans. Pattern Anal. Mach. Intell., 2025.
in real time in a real-world robot table tennis match.                          [26] B. Wen, W. Yang, J. Kautz, and S. Birchfield, “Foundationpose:
                                                                                     Unified 6d pose estimation and tracking of novel objects,” in Proc.
                                                                                     IEEE/CVF CVPR, 2024, pp. 17 868–17 879.
                                R EFERENCES                                     [27] G. Jocher, A. Chaurasia, and J. Qiu, “Ultralytics YOLOv8,” https:
                                                                                     //github.com/ultralytics/ultralytics, 2023.
 [1] J. Billingsley, “Robot ping pong,” Practical Computing, vol. 6, no. 5,     [28] Y. Bukschat and M. Vetter, “EfficientPose: An efficient, accurate and
     pp. 99–100, 1983.                                                               scalable end-to-end 6d multi object pose estimation approach,” 2020,
 [2] Z. Wang, A. Boularias, K. Mülling, B. Schölkopf, and J. Peters, “An-          arXiv:2011.04307.
     ticipatory action selection for human–robot table tennis,” in Artificial   [29] Z. Yi, B. Connelly, J. Lu, J. Yang, and H. Li, “On the continuity
     Intelligence. Elsevier, 2017.                                                   of rotation representations in neural networks,” in Proc. IEEE/CVF
 [3] D. Büchler, S. Guist, R. Calandra, V. Berenz, B. Schölkopf, and               CVPR, 2019.
     J. Peters, “Learning to play table tennis from scratch using muscular      [30] X. Huang and S. Belongie, “Arbitrary style transfer in real-time with
     robots,” IEEE Trans. Robot., vol. 38, no. 6, pp. 3850–3860, 2022.               adaptive instance normalization,” in Proc. IEEE/CVF ICCV, 2017.
 [4] J. Tebbe, L. Krauch, Y. Gao, and A. Zell, “Sample-efficient reinforce-     [31] C. Conti, B. Yang, A. Sigrist, L. Miele, Y. Saraiji, P. Dürr, and
     ment learning in robotic table tennis,” in Proc. IEEE ICRA, 2021, pp.           N. Takahashi, “Physics models for sim-to-real transfer in professional-
     4171–4178.                                                                      level robot table tennis,” 2026, arXiv:2606.28805.
 [5] D. B. D’Ambrosio et al., “Achieving human level competitive robot          [32] L. K. de Canaviri, K. Meiszl, V. Hussein, P. Abbassi, S. D. Mir-
     table tennis,” in 7th Robot Learning Workshop: Towards Robots with              raziroudsari, L. Hake, T. Potthast, F. Ratert, T. Schulten, and C. M.
     Human-Level Abilities, 2025.                                                    Friedrich, “Static and dynamic accuracy and occlusion robustness of
 [6] Z. Su et al., “HITTER: A humanoid table tennis robot via hierarchical           steamvr tracking 2.0 in multi-base station setups,” Sensors, vol. 23,
     planning and learning,” 2025, arXiv:2508.21043v1.                               no. 2, p. 725, 2023.
 [7] J. Ren et al., “Smash: Mastering scalable whole-body skills for            [33] G. Jocher and J. Qiu, “Ultralytics yolo11,” 2024. [Online]. Available:
     humanoid ping-pong with egocentric vision,” 2026, arXiv:2604.01158.             https://github.com/ultralytics/ultralytics
 [8] P. Dürr, M. E. Gheche, G. J. Maeda, N. Mukai, N. Takahashi, et al.,       [34] H.-P. Tang, M. Mizoguchi, and S. Toyoshima, “Speed and spin
     “Outplaying elite table tennis players with an autonomous robot,”               characteristics of the 40mm table tennis ball,” Table Tennis Sciences,
     Nature, vol. 652, pp. 886–891, 4 2026.                                          vol. 4, pp. 278–284, 2002.
                                                                                [35] S. Tamaki and K. Yoshida, “Spin characteristics of short and long
 [9] D. Etaat, D. Kalaria, N. Rahmanian, and S. Sastry, “Latte-mv: Learn-
                                                                                     services in elite table tennis: Insights from sex-based comparisons,”
     ing to anticipate table tennis hits from monocular videos,” in Proc.
                                                                                     Journal of Sports Analytics, vol. 11, 2025.
     IEEE/CVF CVPR, 2025.
[10] Z. Wang, C. H. Lampert, K. Mülling, B. Schölkopf, and J. Pe-
     ters, “Learning anticipation policies for robot table tennis,” in Proc.
     IEEE/RSJ IROS, 2011.

