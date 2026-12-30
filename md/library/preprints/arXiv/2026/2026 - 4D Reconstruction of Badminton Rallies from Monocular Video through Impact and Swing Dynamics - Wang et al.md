<!-- source: library/preprints/arXiv/2026/2026 - 4D Reconstruction of Badminton Rallies from Monocular Video through Impact and Swing Dynamics - Wang et al.pdf -->
<!-- item: https://arxiv.org/abs/2612.47094 -->
<!-- authors: Kaiwen Wang; Chenhao Liu; Wei Hu; Kaili Zheng; Yiming Shi; Jinchen Fu; Xiaoyu Ren; Chenyi Guo; Ji Wu -->
<!-- machine conversion from the stored PDF via pdftotext, 2026-12-30; equations, tables and figures are NOT preserved - consult the PDF for those -->

# 4D Reconstruction of Badminton Rallies from Monocular Video through Impact and Swing Dynamics

                                                4D Reconstruction of Badminton Rallies from Monocular Video
                                                            through Impact and Swing Dynamics
                                                                        Kaiwen Wang1 Chenhao Liu2 Wei Hu1 Kaili Zheng1 Yiming Shi1
                                                                                Jinchen Fu2 Xiaoyu Ren2 Chenyi Guo1,* Ji Wu1,*
                                                                  1 Department of Electronic Engineering, Tsinghua University                  2 Beijing Phybot Technology Co.



                                              Single view                        Motion capture                                   Kinematic fit                             Full dynamics
                                                                      −48 ms                 0 ms                     −48 ms            0 ms                    −48 ms            0 ms

                                                                                                                                         72.1 m/s                                    68.0 m/s
                                                                                                                                 Peak torque                               Peak torque
arXiv:2612.47094v1 [cs.CV] 29 Dec 2026




                                                                                                         11.8 m/s                  544 N·m                                   125 N·m
                                                                                                                                                    103.4 m/s                                103.4 m/s




                                             Broadcast video                    Miss / 1.43 m path                             Contact / 1.91 m path                     Contact / 2.88 m path


                                         Fig. 1. One overhead return from a single camera, shown 48 ms before impact and at contact. The racket attached to the monocular body fit misses the
                                         shuttle (dashed flight). Both optimized swings predict 103.4 m/s at exit, extrapolating beyond optical calibration. With the torque penalty, the racket center
                                         travels 2.88 rather than 1.91 m in the final 150 ms and peak elbow torque falls from 544 to 125 N m. Cyan traces the racket center before contact, fading
                                         toward earlier positions. Gray shows the follow-through. Speed labels show estimates for the racket center (cyan) and shuttle (orange) at impact.

                                         Abstract. Reconstructing sports scenes from monocular video en-                            In a broadcast, the camera can follow the shuttle across the court
                                         ables free-viewpoint replay and analysis of athletic performance. In                    yet miss the instant that sends it there. At 25 frames per second,
                                         badminton, the camera records the shuttle’s flight even when impact                     the racket may be behind the player’s head in one frame and past
                                         falls between frames. A reconstructed racket can reach the shuttle yet                  the shuttle in the next. From these images, monocular methods can
                                         move too slowly to produce the observed return. We reconstruct ral-                     recover player motion [Shin et al. 2024; Wang et al. 2026] and use
                                         lies by constraining each swing to produce the observed flight. A cal-                  player positions to estimate the shuttle’s trajectory [Lee and Park
                                         ibrated impact model links the change in shuttle velocity to the mo-                    2026; Liu and Wang 2022]. Even when the elbow, wrist and shuttle
                                         tion of the strings. Since different swings can produce the same re-                    all align with the video, forearm rotation can turn the racket face
                                         turn, we use inverse dynamics to favor those with lower peak and sus-                   with little change in the projected joint positions.
                                         tained joint torques. On EgoHumans, adding the impact constraint to
                                                                                                                                    When we attach a racket to the reconstructed hand, the strings
                                         a torque-regularized fit reduces outgoing velocity error against mul-
                                                                                                                                 can miss the shuttle entirely. In one overhead stroke, the racket
                                         tiview estimates from 10.37 m/s to 2.95 m/s. With impact enforced,
                                                                                                                                 center lies 63 cm from the cork at the estimated hit time (Fig. 1). Ad-
                                         torque regularization reduces racket center displacement error in a
                                         second view by 32.3% on fast forehands in additional professional ral-
                                                                                                                                 justing the arm to close this gap fixes where and when the strings
                                         lies. Our 4D replays let viewers follow both players and the shuttle                    meet the cork, but they can still move too slowly to produce the
                                         throughout a rally and examine individual strokes in slow motion.                       return. We measure the consequence on EgoHumans [Khirodkar
                                                                                                                                 et al. 2023] by estimating the outgoing shuttle velocity in two ways.
                                                                                                                                 With geometric contact alone, fitting the outgoing flight directly to
                                         1 Introduction                                                                          the images gives a mean error of 2.88 m/s against a multiview ref-
                                         A camera angle that makes a match easy to follow can hide the de-                       erence. Predicting the same velocity from the fitted swing and the
                                         tails of an athlete’s technique. Free-viewpoint replay lets viewers                     incoming shuttle gives an error of 10.15 m/s.
                                         change perspective to study different aspects of the same perfor-                          The outgoing flight provides evidence about the motion the cam-
                                         mance [Carranza et al. 2003; Rematas et al. 2018]. In badminton, for                    era missed. We fit successive flights together to estimate the change
                                         example, an overhead view shows how both players move across                            in shuttle velocity. This change constrains the velocity of the strings
                                         the court during a rally, while a closer view from the side reveals                     where they strike the cork. Through the fixed grip, it also constrains
                                         how the hitting arm accelerates the racket.                                             how the arm translates the wrist and rotates the hand. To model
                                                                                                                                 impacts beyond the speeds covered by optical capture, we combine
                                         *
                                          Corresponding authors: Chenyi Guo, guochy@mail.tsinghua.edu.cn, and Ji Wu,             a mechanical model of the collision with a learned correction for
                                         wuji_ee@tsinghua.edu.cn. Ji Wu is also affiliated with the College of AI, Tsinghua
                                         University, and Beijing National Research Center for Information Science and Tech-      deviations observed during calibration.
                                         nology.

        Video                  Initial reconstruction                             Joint swing optimization                               4D replay
                                     Fit all flights jointly                             Impact constraints
                                      Air drag            Velocity                                                                            Incoming

                                                           Gravity
                                                                                  +                                                           Outgoing

                              Hit                                       Contact         MLP
                                                                        physics       residual
                                                                                                      Match the outgoing flight
                                                                          Fit to 120 Hz mocap



                                    Fixed-grip initialization                             Swing dynamics

     2D cork tracks                                                      Joint torques


   Racket detections

      Body motion
                              Body estimate           Arm IK                  min 𝐸K + λτ 𝐸τ


Fig. 2. From one court view to a two-player replay. The cork track constrains the flights on either side of a hit. Inverse kinematics brings the racket to the
shuttle. The impact model then relates the motion of the strings to the outgoing flight, while joint torques guide the swing through contact. The replay
connects the two players through the fitted flights.


   Different preparations can still produce the same return. Both                  badminton [Lee and Park 2026] or hand vertices in volleyball [Bous-
optimized swings in Fig. 1 satisfy the impact constraint and predict               souf et al. 2026]. Concurrent work uses multiview supervision to
an exit speed of 103.4 m/s. Yet 48 ms earlier, one racket center is                recover players, racket heads, shuttle flights and hits in court coor-
29 cm above the shoulder and the other is 26 cm below it. The lower                dinates [Zhang 2026].
racket travels farther as it accelerates toward contact. How the arm                  Ball motion can in turn reveal how a player struck it. In table
extends along that path affects the joint torques required for the                 tennis, TT3D [Gossard et al. 2025] infers spin from ball motion, and
same angular acceleration. Smoothing angular acceleration alone                    TT4D [Rahmanian et al. 2026] estimates racket pose and velocity
overlooks this change in leverage.                                                 at impact from changes in ball velocity and spin. We propagate the
   We optimize arm and racket motion continuously through con-                     impact constraint through a fixed grip to optimize the arm through-
tact. The fitted flights constrain what the swing must achieve, while              out the swing.
inverse dynamics guides how the arm achieves it. With geomet-
ric contact alone, the optimizer can reduce joint torques simply by                   Human motion from monocular video. Monocular estimators re-
slowing the racket. Requiring the swing to produce the observed re-                cover body and hand poses [Goel et al. 2023; Kanazawa et al. 2018;
turn limits this option. The optimizer can instead adjust when the                 Loper et al. 2015; Yang et al. 2026]. Foot contact helps stabilize these
arm accelerates, how far it extends and how the joints share the                   estimates in world coordinates [Shin et al. 2024; Wang et al. 2026].
motion.                                                                            Joint positions still leave axial rotation of the hitting arm ambigu-
   The impact constraint brings predicted returns closer to multi-                 ous. HybrIK [Li et al. 2021] separates this twist from the rotation
view estimates. It also changes how torque regularization affects                  that aligns a bone with its endpoints. Rapid forearm pronation con-
the swing. On fast professional forehands, the torque penalty re-                  tributes to racket head speed in badminton [Tang et al. 1993], mak-
duces racket displacement error in a second view more under the                    ing the outgoing flight informative about arm rotation.
impact constraint than under geometric contact alone. On over-                        Shuttle flight and racket impact. The shuttle turns over after im-
head clears, arm coordination more closely resembles that of other                 pact and decelerates rapidly under drag [Cohen et al. 2015; Dar-
players performing the same stroke. We link these swings through                   bois Texier et al. 2012]. In smashes, racket inertia affects where
shared flights to replay complete rallies.                                         players strike the shuttle [Towler et al. 2023]. This location influ-
                                                                                   ences exit speed and direction [McErlain-Naylor et al. 2020]. Finite
                                                                                   element studies examine how string tension affects contact forces
                                                                                   [Yin et al. 2020]. For repeated inversion, we model how force on
2 Related Work
                                                                                   the cork translates and rotates the shuttle. As in robot table ten-
  Reconstruction of sports interactions. MonoTrack [Liu and Wang                   nis [Conti et al. 2026], a learned residual corrects the mechanical
2022] anchors shuttle flights to player positions and fits a drag                  prediction.
model. FreeTrack [Yu et al. 2026] back-projects detections onto a
vertical plane through estimated hit locations. Contact geometry                     Physics-based motion optimization. Video reconstruction uses
further constrains depth through wrist position and racket reach in                ground contact [Rempe et al. 2020; Shimada et al. 2020], inverse

                                                                              2

dynamics [Xie et al. 2021] and interaction forces [Li et al. 2019] to              Changes in image direction and racket reach propose candidate
constrain motion. Tennis controllers learned from video [Zhang                  events. We score a sequence by how well the projected cork fits
et al. 2023] and ball-conditioned motion priors [Zhang et al. 2026]             the observations, whether the players can reach the shuttle in al-
generate responses to incoming balls. In match footage, the out-                ternation, and whether flights clear the net. Extra events incur a
going flight specifies which response to reproduce. Spacetime op-               cost. Refinement adjusts event locations and times together with 𝐿.
timization provides a way to select among motions that meet this                This lets a depth correction at one hit affect both adjacent arcs. We
requirement [Fang and Pollard 2003; Witkin and Kass 1988]. For                  truncate flights at the net plane in cases of possible net contact. In
reaching movements, Uno et al. [1989] penalized changes in joint                what follows we suppress the event index.
torque. We penalize peak and sustained torque magnitudes to favor
swings that produce the same return with lower joint loads.                     4 Constraining Racket Motion at Impact
                                                                                The point on the strings that meets the cork must also produce the
3 Reconstructing Players and Shuttle Flights                                    velocity change inferred from the adjacent flights.
The flight between two players links their swings (Fig. 2). We esti-
mate both players and the shuttle in a common court frame from                  4.1   Contact Geometry and Velocity Constraints
one calibrated view. Adjacent flights share a contact time and po-              Let w(𝑡) be the wrist center and 𝐺(𝑡) the orientation of the hand. A
sition. Their velocities at that event define the shot that the hitting         constant offset o and rotation 𝑀 mount the racket to the hand. We
arm must produce.                                                               use the same grip through preparation, contact, and recovery. To
   We fit the arm over a window around each return, including                   express a contact in coordinates oriented toward the outgoing side
preparation and follow-through. The grip stays fixed as we adjust               we write
the arm and the location of contact on the strings. For playback,
we blend the windows into the two player tracks and retain the                           𝑅 = 𝐺𝑀 diag(𝑠, 1, 𝑠),       n = 𝑅 e3 ,     𝑠 ∈ {−1, 1}.   (2)
fitted flight between hits. Serves lack an incoming flight and use a            The sign 𝑠 labels the side of the strings. Relabeling the transverse
separate initialization.                                                        axis with the normal keeps the frame right handed without moving
                                                                                the racket in the hand.
3.1 Player Motion and Racket Observations                                         For a transverse and longitudinal offset a = (𝑥, 𝑦) in meters, the
We fit a player-specific SMPL body [Loper et al. 2015] to image and             point on the strings and its velocity are
body estimates from SAM 3D Body [Yang et al. 2026]. We constrain
                                                                                                c(𝑡, a) = w + 𝐺 o + 𝑅(𝑥, ℓ𝑐 + 𝑦, 0)⊤ ,             (3)
translation using foot support during stance [Shin et al. 2024; Wang
et al. 2026] and a ballistic center of mass in flight. All variants start                      u(𝑡, a) = ẇ + 𝝎𝐺 × (c − w).                        (4)
from this fit. The body provides a moving base for the hitting arm.             Here ℓ𝑐 is the distance from the grip reference to the nominal string
   A blurred shuttle centroid can trail the cork. We target the pro-            center and 𝝎𝐺 is the world angular velocity of the hand. We opti-
jected cork center at the end of exposure to match the contact ge-              mize the offset but hold it fixed when evaluating the centered dif-
ometry. On broadcast footage a local network refines TrackNetV3                 ference. This gives the velocity of the material point that strikes the
proposals [Chen and Wang 2023] using crops and relative displace-               cork and excludes any apparent motion from changing the contact
ments from the current and two preceding frames. When refine-                   location.
ment is unreliable, we retain the original proposal. Missing detec-                The return must satisfy two vector equations at time 𝑡 ,
tions stay empty.
   We use detected hoop centers and handle ends associated with                                             c(𝑡, a) + 𝑟 n(𝑡) = b,                  (5)
the holding hand where available. We require no measured racket                                     𝐹 (v− , u(𝑡, a), 𝑅(𝑡), a) = v+ .               (6)
orientation. Derivatives and flight intervals use distinct exposures
                                                                                The first equation aligns the cork center with the contact point dis-
to avoid counting duplicate frames.
                                                                                placed by 𝑟 = 13 mm, our geometric cork radius. The second tests
3.2 Reconstructing Shuttle Flights Between Hits                                 whether the racket can generate the outgoing velocity according
                                                                                to the forward impact model 𝐹 . We require a hit inside the us-
Let b𝑖 and 𝑡𝑖 denote the cork position and time of event 𝑖. Between
                                                                                able string ellipse and enforce approach and separation through
events we model the shuttle as a point with quadratic drag,
                                                                                (u − v− ) ⋅ n ≥ 0 and (v+ − u) ⋅ n ≥ 0, respectively.
                    ḃ = v,     v̇ = g − ‖v‖v/𝐿.                 (1)
                                                                                   Normal velocity at contact. Consider a known normal and fric-
Here g is gravitational acceleration. We estimate one drag length               tionless contact with normal restitution 𝑒 . The component 𝑤 = u ⋅ n
𝐿 per rally so that short, poorly observed arcs cannot trade depth              is determined by the incoming and outgoing flights,
against drag independently. The nominal shuttle parameters of Co-
hen et al. [2015] give an aerodynamic length of 4.6 m. We use this                                           (v+ + 𝑒 v− ) ⋅ n
                                                                                                        𝑤=                    .                   (7)
value as the prior mean for rallies and fix 𝐿 to it for isolated returns                                         1+𝑒
with only two partial flights. Given successive event positions and             Even in this idealized case, tangential velocity is free. Nor does 𝑤
times, we shoot from b𝑖 with an initial velocity that reaches b𝑖+1 at           tell us how the wrist and hand share the motion in Eq. (4). These
𝑡𝑖+1 . The terminal velocity of the previous arc and the initial veloc-         ambiguities motivate the contact model and the motion prior, re-
ity of the next arc give v−        +
                           𝑖 and v𝑖 .                                           spectively.

                                                                            3

  For a calibrated model we invert the normal speed numerically.                         Rackets and shuttle paths                      Contact points
A small forward error can correspond to a large speed error if the
predicted shot varies little with speed (Appendix A).

4.2 Racket–Shuttle Impact Model
At fixed velocities and orientation, the frictionless model in Eq. (7)
ignores contact location and preserves tangential velocity. We ex-
tend it in the order tested in Table 1. We calibrate 𝐹 on optical                      Normal approach speed (m/s)   5   10   15   20    25   30
recordings and freeze it for swing optimization.
   Off-center contact. Let l = 𝑅e2 point along the shaft and 𝐵 =             Fig. 3. Optical motion capture at 120 Hz. Left, racket poses at impact and
[n, l, n × l] define a normal-first racket frame. Off-center strikes         outgoing shuttle tracks for 224 strikes from one recording. The net is
in our recordings rebound less strongly. A quadratic model treats            schematic. Right, all 1,031 estimated contact points in racket coordinates,
opposite offsets equally and allows different length scales along and        with the tip up. Color shows the relative speed of the racket and shuttle
                                                                             along the string normal just before impact.
across the shaft. For q = (𝑦/𝑏𝑙 , −𝑥/𝑏𝑡 )⊤ , the restitution parameter
falls from its central value 𝑒0 ,
                  𝑒𝑐 = clip(𝑒0 − 𝜅‖q‖2 , 𝑒min , 𝑒max ).            (8)       with the same inputs and architecture must predict the entire ve-
This reduction in 𝑒𝑐 increases damping in the normal direction, so           locity within its bounded output range (Section 6.1).
less of the approach speed is recovered on rebound.
                                                                             5 Swing Reconstruction with Inverse Dynamics
   Friction and shuttle rotation. Friction opposes tangential slip at
                                                                             Many swings satisfy the same impact conditions. We optimize the
the cork. Since the force acts away from the shuttle’s center of mass,
                                                                             entire swing through contact so that joint torques can guide how
it also turns the shuttle, changing the slip during contact. Let v𝑟 be
                                                                             the arm builds up speed.
the center-of-mass velocity relative to the strings, r𝑐 the lever from
                                                                                We fix the striking side using arm geometry and palm orientation
that center to the contact, and 𝝎 the shuttle angular velocity. The
                                                                             (Appendix B). Without racket detections on EgoHumans, we use
relative cork velocity v𝑐 , force per unit mass f and angular momen-
                                                                             the side with lower inverse kinematics cost.
tum per unit mass H satisfy
                                                                                Starting from inverse kinematics, we optimize the contact offset
             v𝑐 = v𝑟 + 𝝎 × r𝑐 ,     v̇ 𝑟 = f,   Ḣ = r𝑐 × f.       (9)       and cubic rotation splines with three coordinates each at the clav-
At grazing incidence the skirt can touch the strings alongside the           icle, shoulder and elbow and two at the wrist. We transfer axial
cork. A force concentrated at the cork can then overestimate ro-             wrist twist to the forearm while preserving hand orientation. The
tation. We shorten the effective lever smoothly once the shuttle             remaining wrist coordinates describe bending perpendicular to the
geometry permits skirt contact [Kitta et al. 2010; Nakagawa et al.           forearm axis. We sample motion at 500 Hz from 240 ms before im-
2019].                                                                       pact to 180 ms after it to compute accelerations through contact.
                                                                             Image terms use the original exposures.
   Force direction and energy loss. Changing restitution alone can-
not tilt the normal force. To model deflection along the shaft, we           5.1   Impact-Constrained Kinematic Fitting
fit a tilt toward the handle that depends on approach speed 𝑠𝑛 =             Both the kinematic baseline Kin and our dynamics fit Dyn enforce
(u − v− ) ⋅ n,                                                               contact position and outgoing velocity (Eqs. 5 and 6). Let 𝑧 collect
                   n𝑐 = 𝑈 (n − 𝛼 min(𝜌, 𝑠𝑛 /𝑠0 )2 l).          (10)          the spline controls, string offset and any free body and flight vari-
Here 𝑈 normalizes a vector. The coefficient 𝛼 sets the tilt at 𝑠0 . We       ables (Appendix B). Kin minimizes
cap it above 𝜌𝑠0 to limit extrapolation. This empirical correction
changes the force direction while the geometric normal in Eq. (5)                           𝐸𝐾 (𝑧) = 𝐸obs + 𝐸hit + 𝐸joint + 𝐸motion .              (12)
stays fixed. Faster approaches compress the contact spring more              At each supported exposure, 𝐸obs anchors the projected elbow and
deeply. We let damping grow with compression [Hunt and Crossley              wrist to the initial body projections and the racket landmarks to
1975] so that energy loss can vary with impact speed even at the             available image detections. It also anchors the shoulder, elbow and
same offset. We integrate the unilateral force until separation or a         wrist positions and local rotations to the initial body fit. The posi-
time limit and return a single exit velocity 𝐹phys to the swing solver       tion anchors move with any refinement of the player’s translation.
(Appendix A).                                                                We allow twice as much wrist displacement along the viewing ray
  Learned residual. We correct the world-space prediction with a             as across it (20 vs. 10 mm), since a single image constrains depth
small network in racket coordinates,                                         less directly. A weaker anchor on the racket center lets the strings
                                                                             reach the cork.
          𝐹 = 𝐹phys + 𝐵𝑓𝜃 (standardize [𝐵⊤ v− , 𝐵⊤ u, q]) .       (11)          To preserve the direction of reach while allowing forearm twist,
Two eight-unit tanh layers and a linear readout bound the correc-            we also penalize squared differences between observed and fitted
tion for fixed weights. Beyond the recorded speed range, the physi-          unit bone directions for the upper arm and forearm. These direc-
cal model can still predict increasing exit speeds. A direct network         tions are independent of body translation.

                                                                         4

  𝐸hit favors strikes near the string center, slightly toward the tip,          6 Experiments
and discourages excessive tangential slip. With preferred offset a0 ,           We used the video collections during development. In professional
diagonal spatial scales 𝐷𝑎 and tangential projector 𝑃 = 𝐼 − nn⊤ ,               singles, we selected parameters using tracking-view scores before
we use                                                                          testing new rallies from the same matches. Paired intervals resam-
            𝐸hit = 𝜆𝑎 ‖𝐷𝑎−1 (a − a0 )‖2 + ‖𝑃(u − v− )‖2 /𝑠𝑇2 .      (13)        ple recordings for EgoHumans and clears and rallies for profes-
                                                                                sional singles.
Both preferences are soft, so a glancing hit remains possible when
needed to reproduce the outgoing flight. 𝐸joint penalizes implau-               6.1   Flight Prediction and Racket Speed Recovery
sible joint rotations, overextension, and close approaches of the
                                                                                We test whether measured racket motion predicts the outgoing
racket to the body or floor. 𝐸motion penalizes joint angular speed
                                                                                flight and, conversely, whether the flights recover normal racket
and angular acceleration throughout the swing. We keep both
                                                                                speed.
penalties and their weights fixed when adding dynamics.
                                                                                   We fit contact models to 19 optical motion capture recordings
5.2 Joint Torque Regularization                                                 provided by Dongyi (Fig. 3). Of 1,054 tracked strikes in the fitting
                                                                                pool, 1,031 are scored and 1,030 have a usable outgoing path. We re-
Shoulder rotation contributes to smash speed, and faster smashes                cover the racket state from 120 Hz rigid marker tracks and the shut-
can involve larger shoulder torques [Ramasamy et al. 2022]. Extend-             tle velocities from two short flight segments (Appendix A). Given
ing the elbow can move the racket farther from the shoulder axis,               the racket state, we measure exit speed error and mean 3D path
increasing the torque required for the same shoulder acceleration.              error. We integrate Eq. (1) with 𝐿 = 4.6 m. We average distances
A penalty on joint acceleration alone ignores this change in lever-             from frame 15 after impact to the last visible sample within each
age. To capture this distinction, we represent moving segments by               strike, then across strikes.
masses at points pℓ (𝑡). Two equal masses on each arm segment and                  We hold out one recording at a time. To test transfer to faster
on the shaft with its handle preserve the mass, center of mass and              strikes, we also train on slower approaches in other recordings
inertia of a uniform rod. We distribute the remaining racket mass               and evaluate 155 strikes from 14 recordings with normal approach
around the elliptical hoop so that turning the racket contributes               speed (u − v− ) ⋅ n ≥ 18 m/s. Fast racket tracks often have gaps,
to the arm load. For joint 𝑗 at x𝑗 , the moment of the inertial and             and the highest measured approach speed is 28.6 m/s (Appendix A).
gravitational forces on the distal points 𝒟𝑗 is                                 Both fits exceed this range for every fast forehand in the devel-
                 𝝉𝑗 (𝑡) = ∑ (pℓ − x𝑗 ) × 𝑚ℓ (p̈ ℓ − g).             (14)        opment rallies, with estimated medians of 49.1 m/s for Kin and
                         ℓ∈𝒟𝑗                                                   49.2 m/s for Dyn.

We take second differences in world coordinates, including motion                  Effects of contact mechanics on flight. Accounting for the loca-
of the base. This estimate excludes the impact impulse, which enters            tion of a strike reduces the speed error from 1.346 to 0.835 m/s on
separately in Eq. (6).                                                          held-out recordings, yet the predicted path still misses by 98.66 cm
   For each joint 𝑗 , we divide squared torque by a joint-specific scale,       on average (Table 1). Adding friction barely changes speed error
𝑞𝑗 = ‖𝝉𝑗 ‖2 /𝑇𝑗2 . This keeps the shoulder from dominating the wrist.           but reduces path error to 60.84 cm. Coupling the cork’s slip to
With ⟨⋅⟩𝑡 denoting a time average, we penalize brief peaks (first               shuttle rotation reduces it further to 25.56 cm. On faster strikes,
term) and sustained effort (second term),                                       compression-dependent damping reduces exit speed error from
                                                                                1.099 to 0.871 m/s.
                                  𝑝 1/𝑝
                    𝐸𝜏 = ∑ [⟨𝑞𝑗 ⟩𝑡        + 𝛽 ⟨𝑞𝑗 ⟩𝑡 ] .            (15)           Contribution of the learned residual. The direct and residual net-
                            𝑗
                                                                                works use the same inputs, architecture and training budget. On
The power 𝑝 > 1 emphasizes high loads, and 𝛽 weights the average                faster strikes, the physical model reduces path error from 35.32 to
load. The full solver Dyn minimizes 𝐸𝐾 + 𝜆𝜏 𝐸𝜏 . Setting 𝜆𝜏 = 0 re-             26.03 cm relative to the direct network. Learning a correction re-
covers Kin with the same initialization and constraints. We keep                duces it further to 23.69 cm. Across ten runs, the standard deviation
a common set of weights across studies and examine the trade-                   for the corrected model is 0.27 cm. The benefit depends on the type
off between motion and image agreement in Appendices C and D.                   of extrapolation. When we withhold large incidence angles instead
The timing of the racket drop and subsequent acceleration emerges               of fast approaches, the physical model alone gives more accurate
from this optimization. We use recorded arm motions only to eval-               paths (Appendix A).
uate the resulting swings.
                                                                                   Extrapolation to smash speeds. Two studies of smashes report
   Optimization and rally assembly. We solve by sequential least                mean shuttle exit speeds of 89.6 and 80.5 m/s [King et al. 2020;
squares programming with automatic differentiation for the mo-                  Towler et al. 2023]. Using representative contact conditions, the
tion cost and finite differences for the impact Jacobian. We recheck            mean absolute error across these two means is 49.36 m/s for the
both contact equations at the fitted time, which can fall between               direct network, 2.68 for physics alone and 2.10 with the residual.
playback frames. We can extend an unfinished solve or restart on                Constant restitution scores 1.24 despite its large path errors in
the same racket side. For playback we retain the high-rate trajec-              Table 1. These two averages check the scale of the prediction but
tory around contact and blend the rest of the swing into a 120 Hz               cannot establish accuracy on individual smashes or their directions
whole-rally track (Appendix G).                                                 (Appendix A).

                                                                            5

Table 1. Impact model evaluation. We report mean absolute errors for shuttle exit speed and inferred racket speed normal to the strings, and mean 3D
distance for the shuttle path. The smash column compares predicted exit speeds with two published study means, weighted equally. Rows starting with +
add one term at a time, with refitting. Compression-dependent damping completes the physical model. The recording split has 1,030 usable paths.


                                              Held-out recordings (𝑛 = 1,031)                         Faster strikes (𝑛 = 155)              Smashes
                                         Exit speed     3D path Normal speed  Exit speed     3D path Normal speed  Exit speed
Contact model                           MAE (m/s) ↓ error (cm) ↓ MAE (m/s) ↓ MAE (m/s) ↓ error (cm) ↓ MAE (m/s) ↓ MAE (m/s) ↓
Constant restitution                               1.346         101.59            0.882           2.256          93.78          1.460          1.239
+ Off-center contact                               0.835          98.66            0.544           1.178          88.20          0.758          4.143
+ Friction                                         0.846          60.84            0.548           1.174          61.08          0.756          3.647
+ Shuttle rotation                                 0.626          25.56            0.445           1.110          29.24          0.754         12.367
+ Shorter lever at grazing incidence               0.604          25.21            0.427           1.092          29.29          0.742          6.869
+ Speed-dependent normal tilt                      0.598          24.64            0.424           1.099          27.01          0.736          6.196
+ Compression-dependent damping                    0.557          24.16            0.405           0.871          26.03          0.613          2.676
Direct network                                  0.749             26.84           0.611            1.702         35.32           1.926         49.363
Physical model + residual                       0.515             20.98           0.375            0.816         23.69           0.588          2.104

Table 2. EgoHumans. We report mean norms of 3D velocity errors against multiview estimates. Wrist velocities are in world coordinates. We fit outgoing
slopes to the predicted and reference flights at the same exposures.


                               Local optimization                Velocity errors, all 67 returns               Velocity errors, 16 high contacts
                                                           Wrist velocity   Outgoing shuttle velocity      Wrist velocity   Outgoing shuttle velocity
Fit                           Impact       Torque                 (m/s) ↓                      (m/s) ↓            (m/s) ↓                     (m/s) ↓
Monocular fit (Body)              –           –                    1.120                            N/A             1.347                           N/A
Contact Only                     Off         Off                   1.141                           10.15            1.311                          11.07
Contact + Torque                 Off         On                    1.086                           10.37            1.245                          11.26
Impact-Constrained (Kin)         On          Off                   1.227                           2.87            1.424                           2.43
Ours (Dyn)                       On          On                    1.076                           2.95            1.195                           2.61


   Recovery of normal racket velocity. With measured pose, offset                  Other views supply 3D joint tracks and a two-segment shuttle
and tangential velocity, we estimate normal speed 𝑤 by minimiz-                 trajectory. To account for deceleration after impact, we fit each pre-
ing squared exit velocity error. On faster strikes, accounting for              dicted flight at the reference exposures with the same breakpoint
contact offset reduces inverse error from 1.460 to 0.758 m/s. The               and weights and compare outgoing slopes without shifting either
full physical model reaches 0.613 m/s, compared with 1.926 m/s                  clock.
for the direct network. The learned correction reduces the physical
model’s error by 0.025 m/s (95% interval [−0.019, 0.067]). Chang-                  Predicting the outgoing velocity. We predict outgoing velocity
ing the marker window shifts the corrected error from 0.588 to                  from the incoming shuttle and the fitted swing. For Contact
0.722 m/s (Appendix A).                                                         Only, this gives an error of 10.15 m/s, compared with 2.88 m/s for
                                                                                the flight fitted to the images. Torque alone leaves this gap largely
6.2 Reproducing the Observed Shot                                               unchanged. With impact enforced, both estimates coincide by con-
                                                                                struction. The errors against multiview estimates are 2.87 m/s for
We retain 67 EgoHumans returns [Khirodkar et al. 2023] with us-                 Kin and 2.95 m/s for Dyn. Compared with Contact + Torque, Dyn
able flight observations and paired estimates. The input views lack             improves prediction on 63 of 67 returns.
racket landmarks. We average layouts within returns and report
high contacts (≥ 2 m) separately (Table 2, Appendix C).                            Wrist motion. We measure 3D wrist velocity errors at 20 Hz from
   The monocular fit (Body) carries a fixed racket. Four local fits             four exposures before impact to three after. Enforcing impact in-
share the impact-informed initialization, observations, grip and                creases mean error from 1.141 to 1.227 m/s. Adding torque recovers
racket side. Each refines body depth, contact time and position,                this loss on average. It reduces error by 0.151 m/s with impact (58
and both flights.                                                               of 67 returns improve, 95% interval [0.109, 0.200]) and by 0.055 m/s
   Contact Only enforces position but leaves flight independent                 with contact alone. Both fits finish near 1.08 m/s. Table 8 breaks
of racket velocity. Kin adds the velocity constraint, approach and              down the motion relative to the elbow and shoulder.
separation inequalities, and slip cost. We add the same torque                     For high contacts, wrist error falls from 1.424 to 1.195 m/s
penalty to each, giving Contact + Torque and Dyn, respectively.                 (paired reduction 0.229 m/s, 95% interval [0.150, 0.325]). Relative

                                                                            6

Table 3. Professional singles. Errors in the tracking view (1280 × 720), averaged equally over rallies. We fixed the method before evaluating new rallies from
the same matches. Counts vary by detection availability. Displacement requires consecutive racket centers.


                                                              All available returns                                  Fast forehands
Rallies            Error ↓                                    𝑛      Kin           Dyn        𝑛    Contact Only       Contact + Torque          Kin      Dyn
Development        Center displacement (px/frame)          212       43.9          37.7       34              72.2                    62.8      66.6     46.7
                   Center position (px)                    324       85.6          81.7       47             108.7                   105.0     102.5     81.5
                   Shaft direction (∘ )                    306       28.3          27.6       46              33.7                    34.8      28.7     21.8
New                Center displacement (px/frame)          156      48.3           41.6       27              74.1                    66.7      67.2     45.5
                   Center position (px)                    220     102.1           95.7       33             102.1                   105.0      94.0     72.6
                   Shaft direction (∘ )                    214      35.9           33.6       32              46.8                    48.2      42.3     25.2

      Input          Tracking view            Kin                 Dyn                 Input          Tracking view            Kin                 Dyn




Fig. 4. Each group shows the nearest input frame and a separate tracking view, first alone and then with Kin and Dyn overlaid. Dots mark projected racket
centers and yellow rings mark detections.


to Body, the reduction is 0.152 m/s on high contacts and 0.010 on                 impact (Table 3). The difference is 10.5 px/frame (95% interval
the other 51 returns.                                                             [3.6, 17.9]).
                                                                                     At top right in Fig. 4, the wrists project only 4.4 px apart, yet
   Contact localization. Improved velocity estimates can coexist                  the steeper shaft in Dyn reduces racket center error from 82.9 to
with substantial position errors because a constant depth offset                  13.2 px.
cancels when we differentiate a trajectory. On the far half of the                   We froze the method and sampled six unused rallies per match.
court, shifting contact by 1 cm along the viewing ray changes the                 Of 42 rallies, 31 yielded reconstructions. On 27 fast forehands with
projected flight by a median of 0.044 px. Across all returns, mean                paired detections, displacement error fell from 67.2 to 45.5 px/frame
3D contact error changes from 292 mm with Contact + Torque to                     (32.3%). Torque reduced error by 21.7 px/frame with impact and 7.4
296 mm with Dyn, while the input cork residual rises from 6.42 to                 with contact alone, a difference of 14.3 ([7.0, 21.3], Appendix D.3).
9.73 px (Appendix C.4).
                                                                                     Torque and acceleration penalties. Joint acceleration and torque
6.3 Racket and Arm Motion in Professional Matches                                 can favor different paths as the arm extends. On the development
We develop the method on 30 rallies (393 returns) from seven sin-                 set, doubling the acceleration penalty in Kin reduces displacement
gles matches in CCTV coverage of the 2026 China Masters [Zhang                    error from 66.6 to 65.0 px/frame. Penalizing acceleration peaks
2026]. We fit the broadcast view and evaluate the tracking view at                gives 66.1. The torque penalty brings the error to 46.7 (Table 14).
25 Hz, averaging first within returns and then within rallies.                    Even with constant restitution, it reduces error from 67.2 to 48.0
   We define fast forehands as palm-side contacts at least 2 m high               (Table 11).
with fitted exit speed ≥ 50 m/s. Only five of 62 frame pairs on the
56 development forehands end within 40 ms of impact. We assess                       Wrist motion across views. In development, adding torque in-
preparation and acceleration over the preceding 240 ms.                           creases wrist error in the final 100 ms in the input view (1.92 to
                                                                                  2.80 px) but reduces it in the tracking view (53.54 to 52.26 px). For
   Racket motion in the tracking view. For fast forehands in de-                  271 returns we compare with a three-view fit that includes the in-
velopment, torque regularization reduces displacement error by                    put view. Wrist velocity error falls from 0.674 to 0.611 m/s relative
9.4 px/frame with contact alone and 19.9 px/frame (29.9%) with                    to the elbow and from 0.934 to 0.822 m/s relative to the shoulder.

                                                                              7

  Video          Body           Kin       Dyn          Video        Body         Kin         Dyn           Video        Body          Kin         Dyn




         High clear         302 N·m      59 N·m         Attacking clear         291 N·m     56 N·m               Smash             409 N·m       73 N·m




        Forehand lift       299 N·m      60 N·m          Backhand lift          188 N·m     23 N·m           Backhand clear        207 N·m       56 N·m


Fig. 5. Six returns with the same shot prescribed for Kin and Dyn in each example. The top row shows forehand overhead strokes. The bottom row shows
two lifts and a backhand clear. Each group pairs the nearest video frame with three reconstructions at contact. Cyan traces the racket center over the last
150 ms before contact. Faded arms and rackets show the swing 88 and 24 ms before contact. Orange traces the incoming shuttle. White rings mark the elbow,
with estimated peak elbow torque below.


Table 4. Estimated joint torques for 216 fast shots. We average peak and         Table 5. Normalized angular velocity DTW distance for 48 clears, includ-
root mean square (RMS) torque across shots. Reduction in Tables 4 and 5          ing 33 faster clears. Within each fit the three segments share a path and
is the percentage decrease from Kin to Dyn, computed from unrounded              reference strokes. Each fit selects its own matches. Improved counts clears
means.                                                                           with a lower distance under Dyn than under Kin.


                  Peak torque (N m) ↓             RMS torque (N m) ↓                                            DTW ↓
Joint           Kin     Dyn      Reduction      Kin   Dyn      Reduction         Clears     Segment           Kin      Dyn       Reduction      Improved
Shoulder       733.6    138.4         81.1%   204.9    62.1        69.7%         All        Upper arm        0.331     0.297          10.3%          46/48
Elbow          355.6     73.4         79.4%    98.9    31.2        68.4%                    Forearm          0.441     0.384          13.0%          46/48
Wrist           97.9     29.7         69.7%    27.3    11.4        58.2%                    Hand             0.490     0.430          12.1%          43/48
                                                                                            Whole arm        0.428     0.376          12.1%          48/48
                                                                                 Faster     Upper arm        0.333     0.292          12.2%          33/33
6.4 Joint Loads and Arm Coordination                                                        Forearm          0.439     0.375          14.5%          32/33
We evaluate 1,196 returns in 110 rallies from TrackNetV2 [Sun et al.                        Hand             0.496     0.432          12.7%          29/33
2020], FineBadminton [He et al. 2025] and RacketVision [Dong et al.                         Whole arm        0.430     0.373          13.2%          33/33
2026]. We fix the initial pose, grip, racket side, contact time and
position, and shuttle velocities. We score local swings before review
and assembly.
   Joint loads at fixed shot conditions. We select 216 palm-side re-
                                                                                 In the broadcasts, 56 returns fly between opposite rear thirds and
turns above the initial head joint with fitted exit speeds of at least
                                                                                 reach at least 4 m before landing or the next hit. We score the 48
50 m/s across 93 rallies. We measure peak and RMS torque over all
                                                                                 palm-side contacts above the head in the initial pose, including 33
interior swing samples using Eq. (14).
                                                                                 with estimated exit speeds of at least 50 m/s.
   At fixed outgoing velocities, the largest reductions occur at the
                                                                                    We express the world angular velocities of the upper arm, fore-
shoulder (Table 4). Figure 5 illustrates how the changes in prepara-
                                                                                 arm and hand in torso axes. The forearm can thus rotate even at
tion vary by stroke. For the smash, the racket drops farther before
                                                                                 a fixed elbow angle. We mirror left-handed strokes using the axial-
accelerating toward the shuttle. For the backhand lift, the racket
                                                                                 vector transformation and align swings at peak hand angular speed
follows a wider loop below the hand. Both fits reproduce the same
                                                                                 (Appendix F). A common root-mean-square scale normalizes all
return in each pair. We computed the three lower-row pairs sepa-
                                                                                 three vectors per stroke. Doubling all three rates leaves the pattern
rately for illustration.
                                                                                 unchanged, whereas accelerating only the hand changes it.
  Measuring arm coordination. Because the objective directly pe-                    Dynamic time warping [Sakoe and Chiba 1978] aligns the three
nalizes torque, we use an independent reference to assess arm co-                segments together within 32 ms. This preserves their relative tim-
ordination. We compare overhead clears from these rallies with                   ing. For example, the alignment cannot shift the hand alone to com-
860 clears by six MultiSenseBadminton players [Seong et al. 2024].               pensate for a late wrist action.

                                                                            8

       Normalized angular speed                           Body                      Kin                      Dyn                     MultiSense

                      Upper arm                                               Forearm                                                Hand
 1.5                                                  1.5                                                    1.5


  1                                                   1                                                      1


 0.5                                                  0.5                                                    0.5


  0                                                   0                                                      0
      -160   -120   -80   -40      0     40      80       -160   -120   -80     -40       0      40     80       -160   -120   -80    -40   0     40    80
                                                          Time from peak hand angular speed (ms)

Fig. 6. Arm rotation in 48 overhead clears. Each curve shows mean angular speed after scaling all three segments of a stroke together. Body is the initial
monocular capture. The dark line connects samples from MultiSenseBadminton clears matched jointly to Kin and Dyn. We align each stroke at peak hand
angular speed (0 ms) without time warping. Five Body peaks fall at the search boundary.


   We average over the five closest clears per player, weighting all                  shortcut, which may explain the larger benefit of torque regulariza-
six players equally. Repeating the comparison without normaliza-                      tion (Table 3). In additional rallies, fast forehands also improve in
tion also tests agreement in rotation rate.                                           position and shaft direction.
                                                                                         The racket center travels farther in the final 150 ms in Fig. 1 but
   Agreement with recorded strokes. Adding the torque penalty re-                     covers less distance in Fig. 9C. A longer path gives the racket more
duces normalized whole-arm distance on all 48 clears. The mean                        distance to gain speed, yet extending the arm can increase inertia
falls by 12.1% overall (95% interval 10.1–14.2%) and 13.2% on faster                  about the shoulder. Inverse dynamics weighs these effects through-
clears (Table 5). Mean distances for Body, Kin and Dyn are 0.472,                     out the swing under our mass and grip assumptions.
0.428 and 0.376.                                                                         What the video resolves. Different impact laws can yield simi-
   Without amplitude normalization, whole-arm distance decreases                      lar projected swings. On fast forehands in the development set,
by 6.0% (38 of 48 improve). The largest reductions occur in the fore-                 mean racket displacement error with Dyn ranges from 46.7 to
arm and hand. Upper-arm distance changes little, falling from 12.33                   48.0 px/frame across three laws (Table 11). Yet the largest pairwise
to 12.13 rad/s with improvements on only 20 returns.                                  difference in string velocity at contact has a median of 6.05 m/s
   Figure 6 shows how the arm builds up speed before the hand                         (Appendix D). Hand rotation contributes to string velocity through
reaches its peak. Aligning only at the peak leaves timing differences                 the lever arm in Eq. (4). The tracking views mainly capture prepara-
visible. Hand angular speed rises earlier with Dyn, closer to the                     tion and acceleration. Faster cameras could help distinguish racket
timing of recorded clears. The forearm accelerates later in both fits                 orientations at contact.
than in the recordings.
                                                                                         Shared flights link successive swings. Each flight constrains both
                                                                                      the swing that launched it and the time and place of the next inter-
6.5 Free-Viewpoint Rally Replay                                                       ception. A depth error at one contact can thus affect consecutive
After reviewing events, racket sides and detections, we assemble                      strokes even when the projected flight follows the images closely.
both players’ strokes into a continuous rally. In the full exchange                   A second view could help locate this shared endpoint.
in Fig. 11, a lunge on return five draws the opponent forward. The
ensuing lift gives the first player time to retreat.                                  8 Conclusion
   We blend the arm into the full-body motion at the edges of each                    A broadcast camera can miss the instant of impact and still record
window, preserving the swing near contact. We predict the outgo-                      its consequences throughout the shuttle’s flight. We use that longer
ing flight using the stored velocity of the struck point on the strings.              observation to constrain the motion of the racket between frames.
Estimating this velocity from adjacent samples at 500 Hz changes                      Requiring the swing to produce the fitted flight brings the predicted
the predicted exit velocity by 0.41 m/s at the 95th percentile.                       outgoing velocity closer to multiview estimates. Under this con-
   Blending preserves the improvement in arm coordination. For                        straint, penalizing joint torques improves agreement with a second
clears with unchanged shot conditions, mean normalized distance                       view of the racket, especially on fast forehands. The resulting replay
to recorded strokes is 0.423 for Kin, 0.374 for Dyn and 0.373 after                   lets viewers follow both players throughout a rally and examine in-
assembly (Appendix G.1).                                                              dividual swings in slow motion from new viewpoints.

7 Discussion
  How a shot constrains the backswing. With contact alone, slow-
ing the racket reduces joint loads. The impact constraint limits this

                                                                                9

References                                                                                        aerodynamic characteristics. In Proceedings of the JSME Symposium on Sports and
Noâm Boussouf, Adrien Maglo, Mohamed Chaouch, and Hideo Saito. 2026. Vol-                         Human Dynamics. Japan Society of Mechanical Engineers, Tokyo, Japan, C–28.
    ley3D: Unified 3D Full-Sequence Reconstruction from Monocular Broadcasts.                     doi:10.1299/jsmeshd.2019.c-28
    arXiv:2610.38358. doi:10.48550/arXiv.2610.38358                                            Nima Rahmanian, Daniel Kienzle, Thomas Gossard, Dvij Kalaria, Rainer Lienhart, and
Joel Carranza, Christian Theobalt, Marcus A. Magnor, and Hans-Peter Seidel. 2003.                 S. Shankar Sastry. 2026. TT4D: A Pipeline and Dataset for Table Tennis 4D Recon-
    Free-viewpoint video of human actors. ACM Transactions on Graphics 22, 3 (2003),              struction From Monocular Videos. In Proceedings of the 34th ACM International Con-
    569–577. doi:10.1145/882262.882309                                                            ference on Multimedia. ACM, New York, NY, USA, 8357–8366. doi:10.1145/3767308.
Yu-Jou Chen and Yu-Shuen Wang. 2023. TrackNetV3: Enhancing ShuttleCock Track-                     3835475
    ing with Augmentations and Trajectory Rectification. In ACM Multimedia Asia 2023.          Yuvaraj Ramasamy, Viswanath Sundar, Juliana Usman, Rizal Razman, Harley Towler,
    ACM, New York, NY, USA, 1–7. doi:10.1145/3595916.3626370                                      and Mark A. King. 2022. Relationships between Racket Arm Joint Moments and
Caroline Cohen, Baptiste Darbois Texier, David Quéré, and Christophe Clanet. 2015.                Racket Head Speed during the Badminton Jump Smash Performed by Elite Male
    The physics of badminton. New Journal of Physics 17, 6, Article 063001 (2015),                Malaysian Players. Applied Sciences 12, 2 (2022), 880. doi:10.3390/app12020880
    17 pages. doi:10.1088/1367-2630/17/6/063001                                                Konstantinos Rematas, Ira Kemelmacher-Shlizerman, Brian Curless, and Steve Seitz.
Christian Conti, Bilan Yang, Alexander Sigrist, Lorenzo Miele, Yamen Saraiji, Peter               2018. Soccer on Your Tabletop. In Proc. IEEE/CVF CVPR. 4738–4747. doi:10.1109/
    Dürr, and Naoya Takahashi. 2026. Physics Models for Sim-to-Real Transfer in                   CVPR.2018.00498
    Professional-Level Robot Table Tennis. arXiv:2606.28805. doi:10.48550/arXiv.2606.          Davis Rempe, Leonidas J. Guibas, Aaron Hertzmann, Bryan Russell, Ruben Villegas,
    28805                                                                                         and Jimei Yang. 2020. Contact and Human Dynamics from Monocular Video. In
Baptiste Darbois Texier, Caroline Cohen, David Quéré, and Christophe Clanet. 2012.                Computer Vision – ECCV 2020. Springer International Publishing, Cham, 71–87.
    Shuttlecock dynamics. Procedia Engineering 34 (2012), 176–181. doi:10.1016/j.                 doi:10.1007/978-3-030-58558-7_5
    proeng.2012.04.031                                                                         H. Sakoe and S. Chiba. 1978. Dynamic programming algorithm optimization for spo-
Linfeng Dong, Yuchen Yang, Hao Wu, Wei Wang, Yuenan Hou, Zhihang Zhong, and                       ken word recognition. IEEE Transactions on Acoustics, Speech, and Signal Processing
    Xiao Sun. 2026. RacketVision: A Multiple Racket Sports Benchmark for Unified Ball             26, 1 (1978), 43–49. doi:10.1109/tassp.1978.1163055
    and Racket Analysis. Proceedings of the AAAI Conference on Artificial Intelligence         Minwoo Seong, Gwangbin Kim, Dohyeon Yeo, Yumin Kang, Heesan Yang, Joseph
    40, 5 (2026), 3632–3640. doi:10.1609/aaai.v40i5.37362                                         DelPreto, Wojciech Matusik, Daniela Rus, and SeungJun Kim. 2024. MultiSense-
Anthony C. Fang and Nancy S. Pollard. 2003. Efficient synthesis of physically valid               Badminton: Wearable Sensor–Based Biomechanical Dataset for Evaluation of Bad-
    human motion. ACM Transactions on Graphics 22, 3 (2003), 417–426. doi:10.1145/                minton Performance. Scientific Data 11, 1, Article 343 (2024), 23 pages. doi:10.1038/
    882262.882286                                                                                 s41597-024-03144-z
Shubham Goel, Georgios Pavlakos, Jathushan Rajasegaran, Angjoo Kanazawa, and Ji-               Soshi Shimada, Vladislav Golyanik, Weipeng Xu, and Christian Theobalt. 2020.
    tendra Malik. 2023. Humans in 4D: Reconstructing and Tracking Humans with                     PhysCap: physically plausible monocular 3D motion capture in real time. ACM
    Transformers. In Proc. IEEE/CVF ICCV. IEEE, 14737–14748. doi:10.1109/iccv51070.               Transactions on Graphics 39, 6, Article 235 (2020), 16 pages. doi:10.1145/3414685.
    2023.01358                                                                                    3417877
Thomas Gossard, Andreas Ziegler, and Andreas Zell. 2025. TT3D: Table Tennis 3D                 Soyong Shin, Juyong Kim, Eni Halilaj, and Michael J. Black. 2024. WHAM: Recon-
    Reconstruction. In Proc. IEEE/CVF CVPRW. IEEE, Piscataway, NJ, USA, 5821–5831.                structing World-Grounded Humans with Accurate 3D Motion. In Proc. IEEE/CVF
    doi:10.1109/cvprw67362.2025.00581                                                             CVPR. IEEE, 2070–2080. doi:10.1109/cvpr52733.2024.00202
Xusheng He, Wei Liu, Shanshan Ma, Qian Liu, Chenghao Ma, and Jianlong Wu. 2025.                Nien-En Sun, Yu-Ching Lin, Shao-Ping Chuang, Tzu-Han Hsu, Dung-Ru Yu, Ho-Yi
    FineBadminton: A Multi-Level Dataset for Fine-Grained Badminton Video Under-                  Chung, and Tsi-Ui Ik. 2020. TrackNetV2: Efficient Shuttlecock Tracking Network.
    standing. In Proceedings of the 33rd ACM International Conference on Multimedia.              In 2020 International Conference on Pervasive Artificial Intelligence (ICPAI). IEEE, 86–
    ACM, New York, NY, USA, 12776–12783. doi:10.1145/3746027.3758218                              91. doi:10.1109/icpai51961.2020.00023
K. H. Hunt and F. R. E. Crossley. 1975. Coefficient of Restitution Interpreted as              Hai-peng Tang, Kazuyoshi Abe, and Koji Katoh. 1993. Three-dimensional cinemato-
    Damping in Vibroimpact. Journal of Applied Mechanics 42, 2 (1975), 440–445.                   graphical analysis of the badminton forehand smash: movement of the forearm and
    doi:10.1115/1.3423596                                                                         hand. Japan Journal of Physical Education, Health and Sport Sciences 38, 4 (1993),
Angjoo Kanazawa, Michael J. Black, David W. Jacobs, and Jitendra Malik. 2018. End-to-             291–298. doi:10.5432/jjpehss.kj00003391958
    End Recovery of Human Shape and Pose. In Proc. IEEE/CVF CVPR. IEEE, 7122–7131.             H. Towler, S. R. Mitchell, and M. A. King. 2023. Effects of racket moment of inertia
    doi:10.1109/cvpr.2018.00744                                                                   on racket head speed, impact location and shuttlecock speed during the badminton
Rawal Khirodkar, Aayush Bansal, Lingni Ma, Richard Newcombe, Minh Vo, and Kris                    smash. Scientific Reports 13, 1, Article 14060 (2023), 11 pages. doi:10.1038/s41598-
    Kitani. 2023. EgoHumans: An Egocentric 3D Multi-Human Benchmark. In Proc.                     023-37108-x
    IEEE/CVF ICCV. IEEE, 19750–19762. doi:10.1109/iccv51070.2023.01814                         Y. Uno, M. Kawato, and R. Suzuki. 1989. Formation and control of optimal trajectory
Mark King, Harley Towler, Romanda Dillon, and Stuart McErlain-Naylor. 2020. A                     in human multijoint arm movement. Biological Cybernetics 61, 2 (1989), 89–101.
    Correlational Analysis of Shuttlecock Speed Kinematic Determinants in the Bad-                doi:10.1007/bf00204593
    minton Jump Smash. Applied Sciences 10, 4, Article 1248 (2020), 14 pages. doi:10.          Kaiwen Wang, Kaili Zheng, Wei Hu, Yiming Shi, Chenyi Guo, and Ji Wu. 2026. Selective
    3390/app10041248                                                                              Transfer of Motion Priors for Monocular and Multi-View Human Motion Capture.
Seigo Kitta, Hiroaki Hasegawa, and Masahide Murakami. 2010. Effect of Rotation about              arXiv preprint arXiv:2612.41765 (2026). doi:10.48550/arXiv.2612.41765
    Major Axis in Flight on Shuttlecock Aerodynamics. In Proceedings of the JSME Fluids        Andrew Witkin and Michael Kass. 1988. Spacetime constraints. In Proceedings of the
    Engineering Conference. Japan Society of Mechanical Engineers, Tokyo, Japan, 95–              15th annual conference on Computer graphics and interactive techniques. ACM, New
    96. doi:10.1299/jsmefed.2010.95                                                               York, NY, USA, 159–168. doi:10.1145/54852.378507
Jihoon Lee and Unsang Park. 2026. PASS-3D: Pose-Anchored Sphere-Ray Shuttle 3D                 Kevin Xie, Tingwu Wang, Umar Iqbal, Yunrong Guo, Sanja Fidler, and Florian Shkurti.
    Reconstruction from Monocular Broadcast Badminton. In Proceedings of the British              2021. Physics-based Human Motion Estimation and Synthesis from Videos. In Proc.
    Machine Vision Conference 2026. British Machine Vision Association, Article 229,              IEEE/CVF ICCV. IEEE, 11512–11521. doi:10.1109/iccv48922.2021.01133
    17 pages. doi:10.5244/c.40.229                                                             Xitong Yang, Devansh Kukreja, Don Pinkus, Anushka Sagar, Taosha Fan, Jinhyung
Jiefeng Li, Chao Xu, Zhicun Chen, Siyuan Bian, Lixin Yang, and Cewu Lu. 2021. HybrIK:             Park, Soyong Shin, Jinkun Cao, Jiawei Liu, Nicolas Ugrinovic, Matt Feiszli, Jitendra
    A Hybrid Analytical-Neural Inverse Kinematics Solution for 3D Human Pose and                  Malik, Piotr Dollar, and Kris Kitani. 2026. SAM 3D Body: Robust Full-Body Human
    Shape Estimation. In Proc. IEEE/CVF CVPR. IEEE, Piscataway, NJ, USA, 3382–3392.               Mesh Recovery. In Proc. IEEE/CVF CVPR. IEEE, 7178–7188. doi:10.1109/cvpr54509.
    doi:10.1109/cvpr46437.2021.00339                                                              2026.00677
Zongmian Li, Jiri Sedlar, Justin Carpentier, Ivan Laptev, Nicolas Mansard, and Josef           Shih-Rong Yin, Hung-Chih Chang, and Kuangyou B. Cheng. 2020. Impact Character-
    Sivic. 2019. Estimating 3D Motion and Forces of Person-Object Interactions From               istics of a Badminton Racket with Realistic Finite Element Modeling. Proceedings
    Monocular Video. In Proc. IEEE/CVF CVPR. IEEE, 8632–8641. doi:10.1109/cvpr.2019.              49, 1 (2020), 106. doi:10.3390/proceedings2020049106
    00884                                                                                      Kun Yu, Changlong Jiang, Haohong Kuang, Hang Xu, Jinghong Zheng, Tian Xia, Jun
Paul Liu and Jui-Hsien Wang. 2022. MonoTrack: Shuttle trajectory reconstruction from              Zhang, and Yang Xiao. 2026. Robust 3D shuttlecock trajectory reconstruction via
    monocular badminton video. In Proc. IEEE/CVF CVPRW. IEEE, 3512–3521. doi:10.                  environmental geometric invariants from monocular video. Machine Vision and
    1109/cvprw56347.2022.00395                                                                    Applications 37, 6, Article 167 (2026). doi:10.1007/s00138-026-01929-3
Matthew Loper, Naureen Mahmood, Javier Romero, Gerard Pons-Moll, and Michael J.                Ciro Zhang. 2026. Birdseye: Full 3D Rally Reconstruction from Monocular Badminton
    Black. 2015. SMPL: a skinned multi-person linear model. ACM Transactions on                   Video. arXiv:2612.20641. doi:10.48550/arXiv.2612.20641
    Graphics 34, 6, Article 248 (2015), 16 pages. doi:10.1145/2816795.2818013                  Haotian Zhang, Ye Yuan, Viktor Makoviychuk, Yunrong Guo, Sanja Fidler, Xue Bin
Stuart A. McErlain-Naylor, Harley Towler, Idrees A. Afzal, Paul J. Felton, Michael J.             Peng, and Kayvon Fatahalian. 2023. Learning Physically Simulated Tennis Skills
    Hiley, and Mark A. King. 2020. Effect of racket-shuttlecock impact location on shot           from Broadcast Videos. ACM Transactions on Graphics 42, 4, Article 95 (2023),
    outcome for badminton smashes by elite players. Journal of Sports Sciences 38, 21             14 pages. doi:10.1145/3592408
    (2020), 2471–2478. doi:10.1080/02640414.2020.1792132                                       Kaiyan Zhang, Yumin Guo, Jinrui Han, and Kai Han. 2026. Learning What Re-
Kenichi Nakagawa, Hiroaki Hasegawa, Masaki Kobayashi, and Masahide Murakami.                      wards Cannot Teach: A Ball-Conditioned Motion Prior for Humanoid Racket Sports.
    2019. Effect of rotation around the major axis of a badminton shuttlecock on                  arXiv:2612.08939. doi:10.48550/arXiv.2612.08939



                                                                                          10

A Impact Calibration and Inversion                                               specific angular momentum 𝐻 = 0 and compression 𝛿 = 0. Here 𝑈
   Measurements. Of 1,054 optical strikes, we reserve 23 for axis cal-           returns a unit vector. Let 𝜃 be the angle between −𝑣 − and 𝑛. We use
ibration. One of the 1,031 remaining strikes lacks a scorable path               the skirt and cork geometry to determine the incidence angle 𝜃0 at
after the velocity fit. The median distance from the estimated con-              which the skirt can first reach the strings. For angles in degrees, the
tact point to the racket center is 45 mm and the 90th percentile                 effective lever decreases smoothly toward grazing contact,
is 85 mm. The last visible sample can precede landing. The opti-                                    𝑧 = clip((𝜃 − 𝜃0 )/(90 − 𝜃0 ), 0, 1),               (16)
cal data are separate from the MultiSenseBadminton reference li-                                                            𝛾
brary. We fit a rigid racket to three successive marker samples at                                  𝑑 = 1 − [𝑧 2 (3 − 2𝑧)] .                            (17)
120 Hz and fit shuttle flights to frames [−13, −2] and [3, 14] rela-             Let 𝐼⟂ and 𝐼∥ be the transverse and axial moments of inertia per
tive to the event anchor. Contact occurs when the incoming cork                  unit mass. The inverse inertia maps 𝐻 to angular velocity. The lever
center reaches 13 mm from the moving string plane. The window                    combines axial and surface offsets of lengths 𝑙𝑏 and 𝑙𝑁 ,
ends one frame before the event anchor or, for 315 scored strikes                                   𝜔 = 𝐼⟂−1 𝐻 + (𝐼∥−1 − 𝐼⟂−1 )𝑏(𝑏 ⊤ 𝐻 ),               (18)
with evidence that the anchor still precedes contact, at the anchor
itself. The estimate supplies both the normal speed for scoring and                                  𝑟 = 𝑑(𝑙𝑏 𝑏 − 𝑙𝑁 𝑁 ).                               (19)
the tangential input.                                                            Here 𝑁 = 𝑛̃ except when 𝑏⋅ 𝑛̃ > 0 and 𝑑 > 0, when we normalize the
   Coverage at high speed. We also examined both racket tracks in                component of 𝑛̃ perpendicular to 𝑏 . The relative contact velocity is
all 29 raw recordings without requiring a shuttle detection. For                 𝑣𝑐 = 𝑣𝑟 +𝜔×𝑟 . Set 𝛿 ̇ = −𝑣𝑐 ⋅𝑛̃ and 𝑣𝑡 = 𝑣𝑐 +𝛿 ̇𝑛̃ . With [𝑥]+ = max(0, 𝑥),
each frame 𝑖 with four consecutive valid racket positions ending                 natural frequency 𝜔0 and compression scale 𝛿∗ , the force per unit
at 𝑖, we estimated rigid-body origin speed as 60‖p𝑖 − p𝑖−2 ‖ in m/s.             mass is
                                                                                                                                      𝜂
                                                                                                                                [𝛿]
We counted windows missing at least one position in the next six                                   𝑎𝑛 = [𝜔02 [𝛿]+ + 2𝜁 𝜔0 ( 𝛿 + ) 𝛿]̇ ,                 (20)
frames.                                                                                                                           ∗       +
                                                                                                                        𝜇𝑣𝑡
       Origin speed (m/s)      Windows with gaps       Fraction                                     𝑓 = 𝑎𝑛 (𝑛̃ −                    ).               (21)
                                                                                                                   max(‖𝑣𝑡 ‖, 𝜖𝑠𝑐 )
       [4, 8)                         514 / 116,202       0.44%                  The exponent 𝜂 controls the increase in damping with compres-
       [8, 12)                         936 / 20,940       4.47%                  sion. The slip scale 𝜖𝑠𝑐 smooths the transition to sliding friction
       [12, 16)                         786 / 4,135      19.01%                  with coefficient 𝜇 . At zero tangential speed the friction contribu-
       [16, 30)                           277 / 444      62.39%                  tion is zero. We determine 𝜁 by bisection of 2𝜁 𝐴(𝜁 ) = − log 𝑒𝑐 , us-
Of 27 recordings covering both 4–8 and 12–30 m/s, 25 had more fre-               ing 𝐴(𝜁 ) = arccos(𝜁 )/√1 − 𝜁 2 below one, its limiting value one
quent gaps in the faster band. Windows overlap and include motion                at unity, and arcosh(𝜁 )/√𝜁 2 − 1 above one. We integrate 𝑣𝑟̇ = 𝑓 ,
away from contact. Origin speed differs from the relative normal                 𝐻̇ = 𝑟 ×𝑓 , 𝑏̇ = 𝜔×𝑏 and 𝛿 ̇ with an explicit midpoint step of 1/128 ms.
speed at the strings. These counts describe tracking availability, not           We normalize 𝑏 after each step. We always take the first step. We
the fraction of missed impacts.                                                  stop at the start of any later step with nonpositive unclamped nor-
   For the 155 faster strikes retained for calibration tests, all 12 out-        mal force, or after 6 ms. With 𝑠𝑐 ≤ 0 and nonzero slip, the initial
going samples per strike could be associated with a shuttle point. In            compression stays nonpositive, the physical impulse vanishes and
128 strikes the association spanned multiple marker IDs. Selection               the step returns the incoming velocity. The learned correction still
requires usable tracks on both sides of impact, so these data cannot             applies in numerical replay. The approach constraint uses the geo-
establish the shuttle dropout rate.                                              metric normal. The output 𝑣𝑟 + 𝑢 is the center-of-mass velocity in
   Notation. For the numerical model in SI units, write 𝑛̃ = 𝑛𝑐 and              world coordinates. We use this translational velocity as the initial
𝑠𝑐 = (𝑢 − 𝑣 − ) ⋅ 𝑛̃ . The damping parameter depends on the contact              slope of the cork trajectory and neglect the separate motion of the
offset through 𝑒𝑐 .                                                              cork during turnover. We integrate the impulse over finite time but
                                                                                 join the flights at a single time and position.
   Geometry. The nominal drag length 2𝑚/(𝜌air 𝐶𝐷 𝐴) is 4.58 m for
𝑚 = 5 g, 𝜌air = 1.2 kg/m3 , 𝐶𝐷 = 0.65 and 𝐴 = 28 cm2 . We fit 𝐿 in                   Physical terms in Table 1. The constant model sets 𝜅 , friction,
[3.35, 6.05] m. For string offsets in mm we enforce                              lever and tilt to zero and uses linear damping. We successively fit
                                                                                 𝜅 , enable friction, introduce the lever with 𝑑 = 1, taper it by inci-
                    (𝑥/94)2 + (𝑦/119)2 ≤ 0.992 ,
                                                                                 dence, and fit the normal tilt. The final physical row replaces the
leaving a one percent margin inside the usable ellipse. We differen-             constant damping multiplier 1 with ([𝛿]+ /𝛿∗ )𝜂 . At each step we re-
tiate the same string point at offsets of ±0.1 ms.                               fit the active parameters by bounded least squares with a smooth
   The offset scales 𝑏𝑙 , 𝑏𝑡 describe how the rebound varies across              𝐿1 loss on the three components of outgoing velocity error in the
the strings. They are independent of the ellipse used to restrict the            training recordings.
contact location.
                                                                                 A.2    Residual Calibration
A.1 Numerical Integration during Contact                                         For swing fitting we use a single residual network trained on the
Over the contact substeps we hold the string point velocity 𝑢 fixed.             calibration pool. The calibration recordings, fitted coefficients and
Initialize relative velocity 𝑣𝑟 = 𝑣 − − 𝑢 , shuttle axis 𝑏 = 𝑈 (𝑣 − ),


                                                                            11

trained weights are not distributed. Both networks use two eight-              A.4     Forward and Inverse Comparisons
unit tanh layers, a linear output and 200 AdamW steps. Doubling                In the inverse test we supply the contact location, string orientation
the width increased mean path error on faster strikes from 23.69 to            and tangential velocity. The unknown is a single scalar. For a tar-
24.38 cm across ten seeds.                                                     get perturbation Δ𝑣 , Eq. 22 gives the local bound |Δ𝑤| ≲ ‖Δ𝑣‖/‖𝐽 ‖
   We express both velocities in the contact frame. We standard-               to first order. The same velocity discrepancy may thus have differ-
ize the two velocity vectors and the scaled contact offsets using              ent implications for inversion at different speeds. We compare esti-
training-set statistics. We fit the physical parameters and train the          mates against the marker track using two measurement windows.
network within each fold. We use full training batches, learning
rate 0.009, weight decay 0.02 and a smooth absolute loss on velocity
components with squared parameter penalty 0.001. The residual                  Table 6. Normal racket speed error in m/s on the faster capture split. Both
network also penalizes the squared correction with weight 0.025.               marker windows end at the same exposure. The change of window affects
Table 1 reports mean scores from ten individual network fits per               the estimate used for comparison.
architecture. The inverse comparison averages per-strike errors
across seeds before resampling recordings 10,000 times. The resid-                                                   3 samples              4 samples
ual is rotated back to world coordinates before addition.                      Model                                MAE (m/s) ↓            MAE (m/s) ↓
A.3 Inverse Estimates and Transfer Tests                                       Constant restitution                         1.460                  1.618
                                                                               Direct network                               1.926                  1.889
For a general contact model, fix the pose, offset, incoming flight and
                                                                               Physical model                               0.613                  0.795
tangential velocity u𝑇 . Write ℎ(𝑤) = 𝐹 (v− , u𝑇 + 𝑤 n, 𝑅, a). At an
                                                                               Physical model + residual                    0.588                  0.722
interior trial speed, let 𝐽 = 𝑑ℎ/𝑑𝑤 ≠ 0 and 𝝐 = v+ − ℎ(𝑤). A local
least-squares update is
                                    𝐽 ⊤𝝐                                          Across all 19 folds the inverse error changes from 0.405 to
                              Δ𝑤 ≃ ⊤ .                             (22)        0.375 m/s with the correction. At incidence below 45∘ the means
                                    𝐽 𝐽
                                                                               are 0.332 and 0.333 m/s (766 strikes). At larger angles they are 0.616
Only the component of the prediction error along 𝐽 changes this
                                                                               and 0.498 m/s (265 strikes). These folds allow other recordings at
estimate to first order. Thus a model that predicts flight accurately
                                                                               similar angles during training. On the faster split the change be-
need not give a correspondingly accurate estimate of racket speed.
                                                                               tween measurement windows exceeds the difference between the
The full solver allows contact geometry and tangential motion to
                                                                               two physics variants. We interpret that difference with the paired
vary together.
                                                                               interval in Sec. 6.1.
   We fix the geometric normal 𝑛 and recompute the effective force
direction 𝑛𝑐 (𝑤) for each trial 𝑢 = 𝑢𝑇 + 𝑤𝑛. We minimize squared               B Swing Optimization Details
exit velocity error over 𝑤 ∈ [𝑣 − ⋅ 𝑛, 𝑣 + ⋅ 𝑛]. We search 129 uniform
samples, keep the endpoints and refine the best neighborhood with              We divide the three position equality residuals by 0.05 m and the
20 golden-section steps.                                                       three velocity equality residuals by 10 m/s for conditioning. These
   All strikes enter the scores. Doubling grid resolution changes the          are scaling constants, not allowed contact errors. The image model
estimates by less than 10−5 m/s.                                               uses the hoop center 503 mm along the shaft and a handle endpoint
                                                                               at −37 mm, measured from the grip reference. The nominal contact
   Smash speeds. We assume perpendicular incoming and normal                   origin is at 505 mm. The former point represents the visual detector
directions and central strikes at normal racket speeds of 56.3 and             target and the latter defines the origin for the string offsets.
52.0 m/s for King et al. [2020] and Towler et al. [2023], respectively,
with zero tangential velocity. For each study we average predictions             Fixed transform. For SMPL wrist rotation 𝐺 in the right arm con-
over nine incident flights before computing absolute error against             vention we use the following wrist-local mount, before orienting
the published mean. Both networks use the full capture pool. The               the face. Columns give the transverse, shaft and normal axes. We
studies informed model design but their speeds did not enter the               round here to five decimals.
loss.                                                                                         𝑜 = (−0.08918, −0.03461, 0.01324)⊤ m,
   Transfer to unfamiliar angles. We withheld approaches at inci-                                    .83081 −.52473 .18549
dence angles of at least 45∘ and excluded their recording groups                             𝑀 = (.25822 .06818 −.96368) .
from training. On 264 valid paths from 265 test strikes, mean error                                  .49303 .84853     .19214
rose from 29.47 cm for the physical model to 33.72 cm after adding             For the mirrored mount use 𝐽 𝑜 and 𝐽 𝑀𝐽 with 𝐽 = diag(−1, 1, 1).
the mean correction from three networks. The 155 faster test strikes           This keeps the basis right handed.
have normal approach speeds of 18.01 to 28.60 m/s (median 19.38).
                                                                                 Racket face selection in broadcast video. Both sides of the racket
Each of the 14 folds excludes one test recording and uses 675 to 857
                                                                               satisfy the contact checks on 1,193 of 1,196 broadcast returns. Writ-
training strikes below threshold under all three velocity estimates
                                                                               ing S for shoulder and E for elbow, we compute
used in screening.
                                                                                            𝑑 = −[𝑈 (E − S) × 𝑈 (b − w)] ⋅ 𝑈 (v+ − v− ).             (23)



                                                                          12

When both sides are feasible, we use the sign of 𝑑 with a correc-                  Image evidence. For 𝜌(𝑥) = 2(√1 + ‖𝑥‖2 − 1) and pixel residual
tion from the observed palm orientation. The correction matters                𝑒 , each elbow and wrist contributes 16[𝜌(𝑒/3) + 0.1‖𝑒/3‖2 ] relative
most when the change in shuttle velocity lies nearly in the plane              to the initial body projection. Each detected hoop center or handle
of the arm and racket. Its weight decreases with missing hand ob-              end contributes 4𝜌(𝑒/5).
servations. We retain a sole feasible side. In canonical handedness
                                                                                  Arm direction. For initial and fitted bone directions 𝑑0 , 𝑑 we use
we select the sign of 2𝑑 + (𝑘/3)ℎ, where ℎ is half the difference
                                                                               ‖𝑑 − 𝑑0 ‖2 /[2 sin(5∘ /2)]2 . We require a valid elbow for the upper
in median palm agreement between the candidate grips and body
                                                                               arm and both elbow and wrist for the forearm.
estimates. Among the nearest three exposures, 𝑘 have valid obser-
vations.                                                                         Torque weights. Dyn alone adds the torque penalty. We use
                                                                               torque scales 𝑇𝑗 = (120, 80, 15√2) N m for shoulder, elbow and
B.1 Segment Geometry                                                           wrist, power 𝑝 = 5 and mean weight 𝛽 = 3. The torque penalty
We assign 1.8, 1.1, 0.4 and 0.04 kg to the upper arm, forearm, hand            has weight 𝜆𝜏 = 200. These scales set relative effort weights. We
and shaft with handle, respectively. The two masses per segment                do not measure individual strength limits.
lie at fractions 1/2 ± 1/(2√3) along its length. The arm segments
                                                                                  Motion weights. Let 𝑄𝑗𝑖 be local rotation 𝑗 at sample 𝑖, with step
run from shoulder to elbow, elbow to wrist, and wrist to the hand
                                                                               ℎ = 2 ms and 𝑈𝑖 = 𝑄𝑖+1 𝑄𝑖⊤ (joint indices omitted). We use the
endpoint. The shaft and handle run from −37 to 375 mm along the
racket axis. For grip reference ℎ and racket axes [𝑎, 𝑙, 𝑛], the hoop          chordal rate 𝑉𝑖 = (𝑄𝑖+1 − 𝑄𝑖 )/(√2ℎ) and the skew increment 𝑊𝑖 =
samples lie at                                                                 (𝑈𝑖 − 𝑈𝑖⊤ )/(2√2ℎ). Angular acceleration is 𝐴𝑖 = (𝑊𝑖+1 − 𝑊𝑖 )/ℎ. For
                                                                               a sequence of matrices define
   ℎ + 0.503𝑙 + 0.101 cos(𝜙)𝑎 + 0.128 sin(𝜙)𝑙,    𝜙 = 2𝜋𝑘/16      (24)
                                                                                                              1/5
for 𝑘 = 0, … , 15. Each hoop mass is 0.045/16 kg. The torque about                     𝐻 (𝑋 ) = ∑ ⟨‖𝑋𝑗𝑖 ‖10
                                                                                                         𝐹 ⟩𝑖       ,   𝑀(𝑋 ) = ∑ ⟨‖𝑋𝑗𝑖 ‖2𝐹 ⟩𝑖 .
                                                                                                  𝑗                                𝑗
the shoulder includes all points. The elbow excludes upper-arm
points, and the wrist excludes upper-arm and forearm points. Since             With joint rate scales 𝑠𝑗 given below, the motion cost is
the arm masses lie on segment axes, resistance to axial rotation                           𝐸motion = 50𝐻 (𝑉 /𝑠) + 150𝑏 𝑀(0.030 s 𝐴/𝑠).
comes in part from distal masses away from those axes. This ap-
                                                                               We set 𝑏 = 4. Our stronger smoothing control uses 𝑏 = 8 without
proximation can underestimate the cost of rapid axial motion.
                                                                               the torque penalty.
B.2 Trajectory Parameterization and Regularization                                Joint motion and clearance. Relative rotations are compared with
We optimize from 240 ms before to 180 ms after impact. Let 𝐴 be the            their initialized values using 0.5‖𝑅 − 𝑅0 ‖2𝐹 /(𝜋/6)2 at the shoulder,
initial forearm orientation, 𝑊 the wrist rotation relative to the fore-        elbow and wrist. Angular rate scales are 12 rad/s at the clavicle
arm and 𝑢 the resting forearm axis. The shortest rotation 𝑆 from 𝑢             and 30 rad/s at each of the other three joints. These scales control
to 𝑊 𝑢 leaves a residual twist 𝑇 = 𝑆 ⊤ 𝑊 about 𝑢 . Replacing (𝐴, 𝑊 )           regularization strength and do not impose actuator limits. The soft
with (𝐴𝑇 , 𝑇 ⊤ 𝑊 ) preserves the hand orientation 𝐴𝑊 . We use 20               limits on forearm twist and lateral deviation are 90∘ and 15∘ . The
controls per joint and two string offsets. Write 𝑟 = |𝑡/0.02 − 𝑗| for          clearance model penalizes shortfalls from 25 mm with a 5 mm scale.
time in seconds relative to impact and 𝑗 = −11, … , 8. Each cubic ba-          Body proxies are sampled every 4 ms. In the local solver, shuttle
sis function is (4−6𝑟 2 +3𝑟 3 )/6 below one and [2−𝑟]3+ /6 otherwise.          clearance is sampled every 2 ms from 20 to 180 ms on either side of
There are no additional endpoint controls. We start with zero incre-           contact. These discrete tests leave gaps close to impact and cannot
ments. The weighted sums of three-vectors left-multiply the initial            certify continuous nonpenetration.
world rotations of clavicle, upper arm and forearm through the ex-                For the local wrist rotation with angle 𝜃 in radians, the excursion
ponential map. The two wrist increments add to the local swing                 cost sums softplus((𝜃 − 79𝜋/180 + 0.1)/0.02)2 over samples. The
vector in the plane normal to the forearm.                                     offset places the transition at about 73∘ . We assign axial twist to the
   For the fixed-shot comparison we start from the selected inverse            forearm.
kinematics trajectory and its string offset. At each iteration we ap-
                                                                                  Wrist localization. Let 𝑟 be the unit ray from the input camera
ply these rotations, sum the rotated bone vectors to recover the
                                                                               center to the initial wrist, and let 𝛿 be the fitted wrist position minus
wrist, evaluate the fixed grip and differentiate the same string point
                                                                               its initial position in meters. The wrist position penalty is
on either side of contact. We pass the scaled position and velocity
residuals as equalities to SLSQP. We bound each rotation increment                                    ‖(𝐼 − 𝑟𝑟 ⊤ )𝛿‖2 (𝑟 ⊤ 𝛿)2
                                                                                                                     +         .
coefficient by 1.5 radians in magnitude and each string increment                                         0.0102       0.0202
by eight offset scales. We use tolerance 10−6 and up to 1,000 itera-              The position prior is identical for Kin and Dyn. On EgoHumans
tions. If the solver reports failure we continue from its last iterate         a direction requires its defining landmarks to enter the image cost.
for up to 160 more iterations, reducing the relative finite difference         In broadcast footage we use valid landmarks from the body fit. The
step in the impact Jacobian from 10−5 to 10−7 .                                body fit can use exposures omitted from the local cost.
   Shoulder and elbow anchors have scales of 35 and 20 mm, the
racket center 180 mm. For the strike cost we use 𝑎0 = (0, 15) mm,
𝐷𝑎 = diag(24, 12) mm, 𝜆𝑎 = 20 and slip scale 𝑠𝑇 = 5 m/s.


                                                                          13

B.3 Variables across Evaluations                                                Table 7. EgoHumans selection starts with 220 input windows from two
                                                                                camera layouts for each of 110 returns. A return can retain one or both
Every fit varies the arm controls and two string coordinates. The op-           windows.
tional translation is a scalar along the horizontal viewing direction.
The table lists which additional variables can change after initial-
ization.                                                                        Requirement                            Removed             Remaining
Experiment               Translation       Time      Contact position           Input available                               28                   192
                                                                                Paired initial fits                           12                   180
EgoHumans                    Free          Free            Free                 Common scoring support                         8                   172
Professional singles         Free          Fixed           Fixed                Usable multiview reference                    13                   159
Fixed shots                  Fixed         Fixed           Fixed                Single-view flight checks                     64                    95
For EgoHumans we initialize the contact from the input view with
three trial times and two positions per time. The initial flight fit in-
cludes a soft wrist-to-cork distance of 0.50 m with scale 0.10 m. The           net crossing and the median reprojection error on each side of con-
swing fit uses the fixed grip and the contact equations in its place.           tact and within six frames of it. Each median must be finite and at
Both adjacent flights change with the contact. We penalize squared              most 18 px. A crossing height below 1.52 m is flagged. This proce-
contact displacement with a scale of 0.1 m. We bound time changes               dure favors shots with trackable flights. We define the comparisons
by 10 ms from the single-view estimate, and coordinate and depth                on these windows.
changes by 0.3 m each. Cork reprojection uses a logarithmic loss at
6 px. These bounds constrain changes from the initialization. They              C.2   Reference Construction
do not bound errors against other views.                                        We exclude both input cameras and the camera used for initial tim-
   For the two impact-constrained fits we evaluate the same spatial             ing from the multiview body reference. We also verified that these
and velocity equations after optimization. At each event we map                 views supplied no shuttle points for the main reference. Clock esti-
the estimated string offset into the world twice, holding the offset            mation uses samples outside a ten-frame margin around the event.
fixed and varying time by ±0.1 ms. Differentiating a moving closest             We interpolate joints to common times before robust triangulation.
point instead would include motion across the strings. Over the 216             The synchronized observation buffer spans six frames on each side.
fixed fast shots the maximum residuals across both methods were                 A local fit uses two straight flight segments meeting at the esti-
below 10−6 m and 10−5 m/s. These are numerical checks against the               mated contact time, with a half-window of 1.6 frames (80 ms). We
fitted flights.                                                                 use the outgoing slope as the reference velocity. The slope sum-
                                                                                marizes motion over the available exposures and can differ from
C Multiview Evaluation on EgoHumans                                             instantaneous exit velocity under drag.
C.1 Camera Selection and Screening                                                 The reference contact time sets the evaluation window. The arm
                                                                                comparison uses 552 adjacent intervals at 20 Hz within frames −4
We scanned 61 recordings. Sixty provided 799 event proposals. Sup-
                                                                                through +3 around the reference event. Some single-view poses
pressing proposals within one frame of a higher ranked event left
                                                                                interpolate across missing observations. For wrist position 𝑤 and
585. We retained 440 on the basis of wrist proximity (within 1 m), a
                                                                                shoulder position 𝑠 define
velocity change above 5 m/s, at least three cameras on either side of
contact, and temporal and fit support. Of these, 110 in 53 recordings                                    (𝑤𝑖+1 − 𝑠𝑖+1 ) − (𝑤𝑖 − 𝑠𝑖 )
                                                                                                   𝑣𝑖 =                              .
passed the multiview stability screen.                                                                           𝑡𝑖+1 − 𝑡𝑖
   The screen used two camera groups (1, 3, 5, 9, 11, 13, 14 and 2,             We average ‖𝑣𝑖 − 𝑣𝑖∗ ‖ over intervals, then over layouts of the same
4, 6, 8, 10, 12, 15) and a shorter half-window (1.3 vs. 1.6 frames). It         return, and finally over returns. The other velocity columns use the
required at least two cameras on each side of impact in each group,             same operation with different endpoints. For world wrist velocity
agreement within 15 cm in position and 0.25 frame in time, and                  we omit 𝑠 . The paired intervals resample entire recordings 4,000
outgoing velocity differences no greater than 10 m/s. A change in               times. All variants use the same 22 high and 73 lower windows.
speed of 10 m/s or more under the shorter window, a time at the
search boundary, or less than 0.4 frame of outgoing support also ex-              Relative joint velocities. Let v𝑆 , v𝐸 , v𝑊 denote shoulder, elbow
cluded an event. This multiview selection occurs before the compar-             and wrist velocities. The wrist motion relative to the shoulder de-
ison of monocular inputs. It limits the conclusions to events with              composes as
measurable trajectories.                                                                        v𝑊 − v𝑆 = (v𝐸 − v𝑆 ) + (v𝑊 − v𝐸 ).
   We order the available detection cameras by identifier and take              The two vector contributions can reinforce or cancel each other, so
the first and middle views (01 or 02 and 08 or 09). Each view supplies          their error magnitudes do not add. Across all 67 returns, adding the
a separate monocular input. We do not choose a view per swing by                torque penalty to Kin reduces wrist velocity error by 9.1% relative
its reconstruction error.                                                       to the elbow and 13.5% relative to the shoulder (Table 8). Elbow ve-
   We conditioned inclusion on the availability of paired prelimi-              locity error relative to the shoulder falls by 3.4% and remains above
nary fits with and without torque regularization and at least three             Body.
common velocity intervals. All methods use the same eligible win-
dows. The flight screen checks incoming and outgoing direction,


                                                                           14

                                      • High contact (≥ 2 m)   ∘ Lower contact     Below diagonal: smaller error with Dyn

             Wrist velocity error (m/s)                                                    Replayed flight velocity error (m/s)
         8                                                                            32


         6                                                                            24


Dyn      4                                                                     Dyn    16


         2                                                                             8


         0                                                                             0
             0           2              4              6                8                  0              8                 16          24              32
                                      Kin                                                                       Contact + Torque

Fig. 7. Each point represents one of the 67 EgoHumans returns. Filled markers indicate 16 contacts at or above 2 m. Open markers indicate lower contacts.
Below the diagonal, Dyn has smaller error. The left panel compares adding torque under the impact constraint. The right compares Contact + Torque and
Dyn using the same exposure times and slope estimator.

Table 8. Relative 3D velocity errors on EgoHumans. We subtract the velocity of the second joint from that of the first before computing each error. The
returns and exposures match Table 2.


                                                    All returns (𝑛 = 67)                                             High contacts (𝑛 = 16)
                                     Elbow (m/s)         Wrist (m/s)               Wrist (m/s)          Elbow (m/s)            Wrist (m/s)             Wrist (m/s)
Fit                            rel. to shoulder ↓     rel. to elbow ↓       rel. to shoulder ↓    rel. to shoulder ↓        rel. to elbow ↓     rel. to shoulder ↓
Monocular fit (Body)                        0.528               0.785                  0.928                    0.680                0.903                   1.072
Contact Only                                0.561               0.818                  1.026                    0.660                0.903                   1.107
Contact + Torque                            0.555               0.786                  0.958                    0.675                0.890                   1.084
Impact-Constrained (Kin)                    0.582              0.855                    1.089                   0.678               0.993                    1.230
Ours (Dyn)                                  0.562              0.777                    0.942                   0.667               0.881                    1.041


C.3 Shuttle and Wrist Errors                                                       Table 9. Cork localization on 67 returns. The input column averages the
                                                                                   median reprojection residual in each window. The last two columns sum-
The world wrist velocity error decreases for 58 of 67 returns with                 marize 3D distance to the multiview contact point after averaging the lay-
the torque penalty (Fig. 7). The largest remaining error is 6.25 m/s               outs of each return.
on a low return where the initial body estimate also differs from
the reference by 6.34 m/s.                                                                                     Reprojection          3D mean          3D median
   Figure 7 isolates the torque penalty for wrist velocity and the
impact constraint for outgoing velocity. Here Replay denotes the                   Method                             (px) ↓           (mm) ↓            (mm) ↓
prediction obtained by applying the impact model to the incoming                   Contact Only                             5.90              289             212
shuttle and the fitted swing. We evaluate both predicted flights at                Contact + Torque                         6.42              292             222
the same exposures.                                                                Kin                                      8.74              301             215
   On high contacts the mean position error increases from 179 mm                  Dyn                                      9.73              296             216
with Contact + Torque to 224 mm with Dyn. Within the impact-
constrained pair, the torque penalty increases the input residual
from 8.48 to 9.76 px on lower contacts and from 9.58 to 9.61 px on                 segments. Only the right-hand side of the linear fit changes. These
high contacts.                                                                     reference quantities enter evaluation only.
                                                                                      Both geometric fits show a gap between fitting and replay under
   Velocity at the time scale of the reference. The instantaneous ve-              either clock. Aligning contact times reverses the small difference
locity at separation and a slope fitted over several exposures have                between Kin and Dyn (Table 10).
different meanings under drag. For each candidate we integrate the
incoming and outgoing flights back and forward from contact with                      Additional returns. We also test wrist velocity on disjoint returns
𝐿 = 4.6 m. We evaluate the resulting positions at the reference ob-                drawn from the other 330 candidates. With a separate camera cali-
servation times. We reuse the reference viewing rays, knot time                    bration and synchronization, 32 had stable trajectories under both
and final robust weights to estimate the slopes of two joined line                 full and reduced camera sets. Of 64 possible input windows, five


                                                                              15

         Initial signed longitudinal error (cm)                                             Final 3D contact error (cm)
   120                                                                                120



    60                                                                                 80



     0                                                                                 40



   −60                                                                                  0
         0            3              6              9             12      13.4              0           3            6             9            12    13.4
                      Reference court coordinate y (m)                                                  Reference court coordinate y (m)

Fig. 8. EgoHumans contact estimates by court location. Each point is a return. The dashed line marks the net. Circles have one eligible input layout and
squares have two. Left, signed difference in the longitudinal court coordinate between the initial monocular fit and the multiview estimate. Right, Euclidean
contact position error for Dyn.


Table 10. Outgoing velocity errors in m/s on 67 returns. Both estimates in            residual from 6.42 to 9.73 px. The difference in wrist velocity er-
each column pair use the same slope estimator. The absolute clock retains             rors is −0.010 m/s overall and −0.050 m/s for high contacts. Two
timing error. Relative time aligns the two contact events before sampling.
                                                                                      windows without torque and one with torque in the geometric
                                                                                      conditions lack positive approach speed. We retain their algebraic
                            Absolute clock                Relative time               replay scores.
                              Fit        Replay             Fit    Replay                Impact law and swing selection. We repeated the local optimiza-
Method                    (m/s) ↓        (m/s) ↓        (m/s) ↓    (m/s) ↓            tion under three impact laws, each with and without the torque
Contact Only                2.88          10.15           3.09         10.68          penalty. We held the initialization and racket side from the full
Contact + Torque            2.89          10.37           3.12         10.93          model fixed across all six fits. We refined the flights on EgoHumans
Kin                         2.87           2.87           3.04          3.04          and fixed them on professional forehands. All six fits converged for
Dyn                         2.95           2.95           3.03          3.03          all 95 EgoHumans windows and 56 fast forehands from the devel-
                                                                                      opment rallies.
                                                                                         Under each law, the torque penalty reduced wrist velocity error
lacked a body estimate and two showed serves. Of the 52 win-                          on 15 of 16 high contacts. On all 67 returns it also slightly increased
dows with paired fits, 50 had common exposure support. The flight                     mean replay error (Table 11). With torque, adding the learned cor-
checks retained 22 windows covering 17 returns. Eleven of their                       rection changed mean wrist velocity error by only 0.002 m/s. On
14 recordings also contribute to the main set. The three fits Con-                    fast forehands, the corresponding change in projected racket dis-
tact Only, Kin and Dyn also converged on all 22 supplementary                         placement error was −0.37 px/frame. The learned residual reduced
windows. The supplementary set includes a return with uncertain                       optical path error but had little effect on wrist velocity error.
shuttle direction. World wrist velocity errors are 1.205, 1.354 and
1.195 m/s for Body, Kin and Dyn. Neither set provides usable input                    C.4       Contact Localization by Court Half
racket landmarks.                                                                     We examined contact locations after observing the spread in 3D
                                                                                      errors. We group the original 67 returns by the multiview contact
   Weighting and player coverage. Averaging each recording first
                                                                                      coordinate 𝑦 along the court, with the net at 6.7 m. The initial fit
gives mean world wrist velocity errors of 1.250, 1.351 and 1.185 m/s
                                                                                      assigns every return to the same half as the reference. In the 12
for Body, Kin and Dyn. The four players contribute 17, 13, 19 and 18
                                                                                      recordings with returns in both halves, 11 have larger mean errors
returns. The corresponding reductions from Kin to Dyn are 0.158,
                                                                                      for Dyn on the half with larger 𝑦 .
0.097, 0.162 and 0.171 m/s. These are within-player comparisons on
a shared set of recordings.                                                              Before swing fitting. The mean signed longitudinal difference
                                                                                      from the multiview estimate is −53 mm on the low-𝑦 half and
   Effect of the impact constraint. All four fits converged on all 95
                                                                                      +355 mm on the high-𝑦 half (Fig. 8). Mean absolute height differ-
windows. On 57 of 67 returns, adding the torque penalty reduced
                                                                                      ences are 30 and 39 mm. Of the seven largest final contact errors,
wrist velocity error more with impact than with contact alone. The
                                                                                      five have an initial longitudinal discrepancy over 1 m. In 32 of
mean additional reduction is 0.097 m/s (95% interval [0.055, 0.146]
                                                                                      95 windows the longitudinal difference exceeds the solver’s 0.3 m
from 100,000 resamples of the 40 recordings). The impact con-
                                                                                      bound. Only four Dyn solutions reach the longitudinal bound. Both
straint improves mean replay error relative to Contact + Torque
                                                                                      the initial estimate and the costs within the feasible region affect
by 7.42 m/s (95% interval 6.07–8.87) but increases mean input cork
                                                                                      the result.

                                                                                 16

Table 11. Changing the local impact equation. Each pair reports errors without and with the torque penalty. We average EgoHumans results per return and
professional results per development rally. The three professional measurements use the same tracking exposures across all six fits.


                                        EgoHumans (67 returns) ↓                                    Fast forehands (development) ↓
                                 Wrist error (m/s)      Replay error (m/s)        Center (px, 𝑛=47)      Displ. (px/frame, 𝑛=34)     Shaft (∘ , 𝑛=46)
Impact law                       Kin          Dyn       Kin           Dyn          Kin          Dyn      Kin                 Dyn     Kin          Dyn
Constant restitution            1.267         1.079     2.84             3.00     102.81         83.78   67.24              48.04    29.50       22.31
Physical model                  1.219         1.074     2.90             2.93     102.39         82.18   66.65              47.09    28.46       21.99
Physical model + residual       1.227         1.076     2.87             2.95     102.47         81.46   66.60              46.72    28.71       21.84


Table 12. Contact position error (mm) and world wrist velocity error (m/s)        windows. Across the 49 far windows, the median shift was 0.044 px
by half. Low and high 𝑦 refer to court position, independent of contact           along the ray versus 0.875 px for a horizontal step perpendicular
height.
                                                                                  to the ray. The corresponding shifts in the 46 near windows were
                                                                                  0.186 and 0.906 px. This measures local image sensitivity with no
Error ↓            Court half       Contact Only            Kin     Dyn           refit of the arm.
Contact (mm)       Low 𝑦 (29)                     163        160      161
                                                                                  C.5      Input Coverage and Reference Sensitivity
                   High 𝑦 (38)                    385        409      399
Wrist (m/s)        Low 𝑦                        1.040      1.135    0.954         Each of the seven largest errors occurs on a return with only one
                   High 𝑦                       1.218      1.298    1.169         eligible layout. When we restrict the comparison to the 28 returns
                                                                                  with two layouts, the mean Dyn errors are 164 and 338 mm across
                                                                                  the halves. Adding torque changes the per-return position error by
   To test sensitivity to depth initialization, we replaced one of two            a median absolute amount of 12 mm. Wrist velocity errors decrease
spatial seeds at each of three candidate times. We intersected the                on both halves (Table 12). Position and velocity need not track one
viewing ray with a sphere centered at the wrist, using the distance               another because differencing removes a constant spatial offset.
from the wrist to the preferred contact point a0 under the fixed grip
                                                                                     Timing and multiview support. We re-estimated camera offsets
(0.581 m). We chose the intersection closest to the neutral forearm
                                                                                  for all 67 returns, excluding the two input cameras, the timing cam-
angle, or the closest point on the ray if no intersection existed. With
                                                                                  era and camera 7, and omitting the 21 frames centered on the pro-
the same objective and solve budget, mean contact error changed
                                                                                  posed hit. The median change in the reconstructed contact point
from 296 to 285 mm across 67 returns, while replay error rose from
                                                                                  was 6.4 mm (maximum 50.1 mm). Changing the fit half-window
2.95 to 3.14 m/s. We retain the original initialization.
                                                                                  from 1.6 to 1.3 or 1.9 frames moved the point by medians of 19.5
   For an initial coordinate 𝑦0 and reference 𝑦 ∗ , every feasible solu-
                                                                                  and 12.7 mm. Reconstructing from each of two disjoint camera
tion satisfies
                                                                                  groups alone gave median changes of 40.8 and 47.7 mm relative to
                ‖b − b∗ ‖ ≥ max(0, |𝑦0 − 𝑦 ∗ | − 0.3 m).                          the pooled estimate.
The bound is positive in at least one layout for 26 returns. Aver-                   Sensitivity to the reference cameras. We compare two estimates
aging it in the same order as the contact errors gives 96 mm. This                of the same 67 contact points, first excluding the input and tim-
is a lower bound for the fixed initialization and reference, not an               ing cameras as in the evaluation, then using all available views.
estimate of the possible error reduction from relaxing the solver.                The mean 3D distance between the two references is 18.5 mm (me-
   Depth and contact time. The first flight fit, which already includes           dian 15.3 mm, maximum 55.2 mm). By the reverse triangle inequal-
a soft wrist-to-cork distance, has mean 3D errors of 156 and 427 mm               ity, this bounds the change in mean position error for a fixed set
across the halves. The joint initialization gives 150 and 419 mm. The             of predictions by 18.5 mm. The two estimates share observations,
final absolute components along the viewing ray to the reference                  calibration and a trajectory model. A calibration or trajectory bias
point average 122 and 363 mm. Comparing the predicted shuttle at                  common to both would remain undetected.
the reference contact time to the reference point changes the over-                  We applied the camera-group stability checks separately to both
all discrepancy from 296 to 259 mm. Sampling the reference trajec-                reference sets. Twenty of the 67 returns pass both checks. For these
tory at the predicted time instead gives 342 mm. These comparisons                returns Dyn has mean contact errors of 138 mm on the low-𝑦 half
depend on the slopes of different flight segments and do not yield                (six returns) and 521 mm on the high-𝑦 half (14 returns). The im-
an additive timing correction.                                                    balance persists in this small subset. This check changes the mix of
                                                                                  strokes, so the primary comparison retains all 67 returns.
  Depth sensitivity in the input view. We moved the fitted contact
point 10 mm along the viewing ray toward the reference depth,
keeping the contact time and the other ends of both flights fixed.
We solved for the new flight velocities and measured the change in
projected cork position, taking a median over frames and then over


                                                                             17

D Evaluation on Professional Matches                                                    Difference at contact            Median        95th percentile
D.1 Development Rallies and Camera Timing                                               String velocity vector (m/s)           6.05              12.41
The 30 development rallies cover seven matches and 393 returns,                         Normal approach speed (m/s)            3.67               8.57
with 15 rallies each in men’s and women’s singles. We corrected the                     Racket normal (degrees)                9.95              18.45
start or end of two clips. The broadcast camera provides the solver                     String offset (mm)                     8.73              26.63
input. The fixed side camera and two tracking cameras provide ad-                       Forearm twist (degrees)                5.27              16.78
ditional observations at 25 Hz. The tracking images contribute to                  Comparing only the physical model and its learned correction gives
evaluation and camera calibration. We did not optimize the swings                  median differences of 1.20 m/s in string velocity and 1.10∘ in normal
against their racket detections.                                                   direction. Agreement in the preparation frames does not uniquely
   We express each tracking exposure 𝑖 on the broadcast clock as                   determine the contact state.
(𝑖 − 𝛿)/25 seconds, with 𝛿 in frames. The synchronization proce-
dure matches body landmarks across views, excluding elbows and                        Approach to contact. For each of the 56 fast forehands in devel-
wrists. It searches offsets within 1.5 frames on a 0.025-frame grid                opment, we chose the tracking exposure nearest each target time
using angular alignment on faster moving landmarks. The calibra-                   within half a frame (20 ms). Missing detections were left empty.
tion procedure uses other rallies in the same match to estimate a                  Each entry gives the number of paired returns and the mean errors
common phase when available. In the two matches with only one                      for Kin and Dyn, with equal weight per rally.
rally, calibration uses landmarks other than the elbows and wrists                                           Center (px) ↓            Shaft (∘ ) ↓
from that rally. We use time-varying tracking camera orientation                          Time (ms)      𝑛       Kin Dyn         𝑛      Kin Dyn
and zoom, with no image translation to align a prediction to the
player. The side view is kept at its nominal timing. For the three-                       −80          16     103.65   53.36    14     39.11    8.62
view arm reference we fit a shared SMPL pose sequence with fixed                          −40          11      94.77   50.57     7     56.51    7.09
shape to projections of 512 surface points. We require support in                         0             7      48.52   46.87     3     20.94   20.07
both auxiliary cameras for each scored interval.                                   For the full 240 ms window, shifting the reconstruction by −10 and
                                                                                   +10 ms on the same 62 exposure pairs changed the reduction in dis-
    Racket measurements. Each tracking camera follows one player.
                                                                                   placement error from 19.9 to 17.6 and 18.8 px/frame, respectively.
In the hitter’s view we rank detections by confidence and take the
                                                                                   Only two returns have a center at all three times. Shifting the recon-
first whose handle lies within half a torso length of the hitting wrist
                                                                                   struction by either −10 or +10 ms preserved the ordering at both
and no closer to the other wrist. We average four rim landmarks for
                                                                                   earlier times but reversed the shaft ranking at contact. The two aux-
the center and require both center and handle in frame to score di-
                                                                                   iliary cameras yielded no paired 3D center within 80 ms of these
rection. Each comparison uses the same exposures across methods.
                                                                                   contacts.
    For an in-frame center detection 𝑐𝑖 and projection 𝑐𝑖̂ , define 𝑒𝑖 =
𝑐𝑖̂ − 𝑐𝑖 . Position error is ‖𝑒𝑖 ‖. Displacement error is ‖𝑒𝑖 − 𝑒𝑖−1 ‖ with        D.2 Weighting the Development Rallies
both exposures inside the 240 ms window. It includes changes in ap-
                                                                                   All four fits converged on the 56 fast forehands in development. The
parent motion due to camera motion. The shaft angle is measured
                                                                                   displacement comparison covers 34 of these returns in 16 rallies.
between directed handle-to-center vectors. A short projected shaft
                                                                                   All used the same impact-informed starting states, racket sides and
can give a large angular change from a small endpoint displace-
                                                                                   flights. The interaction in the main text subtracts the displacement
ment.
                                                                                   reduction with geometric contact from that with impact. We keep
   Coverage. Only four of the 99 returns in the fastest quartile by                all four errors paired within each rally. With equal match weights,
estimated shuttle exit speed have triangulated racket centers in the               the additional reduction in displacement error is 6.64 px/frame (95%
final 240 ms. Two yield consecutive observations, all ending at least              interval [0.68, 12.49] over all 66 ordered match resamples). Four of
82 ms before contact. Among the 56 fast forehands in the develop-                  six matches show a positive interaction.
ment set, the tracking images give 47 returns with a center, 34 with                  Two matches contribute 11 rallies each and account for 26 of the
consecutive centers and 46 with a shaft. We retain the same avail-                 34 fast forehands with displacement scores. We first average detec-
able observations across methods for each quantity.                                tions within returns, then returns within rallies. Table 3 weights
                                                                                   rallies equally. As a sensitivity check we average the rally means
   Sensitivity of the inferred impact state. For each of 56 develop-
                                                                                   within each match and weight the observed matches equally (Ta-
ment forehands we compared the three torque-regularized fits in
                                                                                   ble 13). All three measurements cover six matches. The mean dis-
Table 11. The table below gives the median and 95th percentile of
                                                                                   placement reduction relative to Kin changes from 29.9% to 17.8%.
the largest pairwise difference per return. We compare velocities
                                                                                   Fourteen of 16 rally means and five of six match means decrease.
at each fit’s own struck point. For forearm twist we take the ax-
                                                                                   Two matches contribute one return each. For the separate Kin to
ial component of the relative rotation between the two elbow-local
                                                                                   Dyn comparison, the equal-match reduction is 9.51 px/frame with
forearm frames by swing–twist decomposition.
                                                                                   interval [−4.42, 21.53] px/frame. Omitting one match at a time
                                                                                   leaves a reduction of 10.5–22.7 px/frame with equal rally weights.




                                                                              18

                                                    Dotted: Body         Dashed: Kin        Solid: Dyn    0 ms = contact
                        Height above shoulder (m)                       Racket center speed (m/s)                          Elbow torque (N m)
                    1                                              80                                              600



             A      0                                              40                                              300



                   −1                                              0                                                  0
                    −240       −120         0       120 180        −240        −120            0         120 180      −240        −120         0     120 180


                  1.5                                              80                                              600



             B      0                                              40                                              300



                 -1.5                                              0                                                  0
                    −240       −120         0       120 180        −240        −120            0         120 180      −240        −120         0     120 180


                    1                                              80                                              900



             C      0                                              40                                              450



                   −1                                              0                                                  0
                    −240       −120         0       120 180        −240        −120            0         120 180      −240        −120         0     120 180
                                      Time (ms)                                        Time (ms)                                         Time (ms)


Fig. 9. Three fixed shots at estimated exit speeds of (A) 103.4, (B) 84.3 and (C) 97.9 m/s. Dotted gray shows Body, dashed orange Kin and solid green Dyn.
The vertical line marks contact. Left, racket center height relative to the shoulder. Middle, racket center speed. Right, estimated elbow torque excluding the
impact impulse.


Table 13. Development forehands with equal match weights. The counts                         32 remaining clips, one failed a numerical consistency check. The
are the numbers of contributing rallies. Smoother doubles the acceleration                   other 31 yielded 290 returns, with 289 paired fits. All four variants
weight in Kin.
                                                                                             converged for all 38 fast forehands. Our primary comparison uses
                                                                                             49 consecutive frame pairs across 27 of these strokes in 15 rallies
Error ↓                    Rallies          Kin       Smoother               Dyn             from six matches. We averaged frame pairs within returns and re-
Position (px)                  19        105.78           104.13            85.19            turns within rallies. Paired intervals use 4,000 bootstrap resamples
Displ. (px/frame)              16         53.28            53.07            43.78            of rallies or, for equal match weights, matches.
Shaft (∘ )                     19         23.71            23.53            18.97               For fast forehands, the displacement reduction from Kin to Dyn
                                                                                             was 21.7 px/frame with equal rally weights (95% interval [7.9, 34.3])
                                                                                             and 18.5 with equal match weights ([9.8, 25.5]). Error fell in 13 of
   Outside the fast subset. Among the other 337 returns, 178 support                         15 rallies and five of six matches. The two fits had similar wrist
displacement estimates. With rally weighting, the error falls from                           errors (51.4 and 51.0 px on 37 fast forehands). Across all 156 returns
41.30 to 36.59 px/frame. The paired 95% interval for the reduction                           with consecutive racket detections, the displacement reduction was
is [1.69, 8.05]. This subset shares matches with the fast forehand                           6.7 px/frame ([1.5, 10.9]).
subset.
                                                                                             D.4 Motion and Image Constraints on Development
D.3 New Rallies from the Same Matches                                                            Rallies
We excluded 61 previously used clips and five overlapping demon-                             Table 14 compares two alternatives to the torque penalty. Smoother
strations from 532 singles clips. Within each match, we sorted the                           doubles the weight on mean squared angular acceleration in Kin.
remaining identifiers by a seeded hash and took the first six. We                            Peak keeps the original penalty and substitutes local angular accel-
fixed the list, solver and scoring protocol before evaluation. We es-                        eration for torque in both load terms, normalized by 3,000 rad/s2 .
timated tracking-camera time offsets from other rallies in the same                          We use adjacent 2 ms samples for the shoulder, elbow and wrist.
match. No clip was replaced or manually repaired.                                            We chose the scale from 330, 1,000 and 3,000 on 41 fast forehands
   Of 42 clips, one failed body scale estimation, six lacked a usable                        in 22 rallies by proximity to the mean squared acceleration of Dyn.
event sequence and three failed flight or contact checks. Of the                             Even the closest setting produced smoother motion (0.56 versus


                                                                                       19

0.79 million rad2 /s4 , summed across joints). This compares penalty                    Racket position during acceleration. Figure 4 shows four develop-
shapes without matching the resulting accelerations exactly.                         ment examples. The nearest input and tracking exposures differ by
   For comparison, attaching the racket directly to Body on the de-                  7–19 ms. At top left, Kin places the racket head above the hand
velopment observations in Table 3 gives center displacement, posi-                   while Dyn places it below. At bottom left, the racket extends farther
tion and shaft direction errors of 44.8 px/frame, 103.1 px and 44.05∘                on a low return. During the backhand at bottom right, the two wrist
across speeds and 67.9 px/frame, 102.0 px and 36.98∘ on fast fore-                   projections nearly coincide. The shaft is nearly horizontal with Kin
hands.                                                                               and points down with Dyn. Motion blur limits this comparison to
   Across speeds, Peak and Dyn give 43.65 and 37.71 px/frame (212                    a qualitative one.
returns, 29 rallies). In the eight rallies outside scale selection they
give 39.82 and 35.47 (38 returns, 95% reduction interval [0.93, 7.66]                E Swing Trajectories at Fixed Shot Conditions
from 4,000 rally resamples). Only eight fast forehands there support                 The 216 fast shots and 48 clears overlap by 33 returns. The union
displacement (45.31 versus 43.18, interval includes zero).                           contains 231 tasks. The fitted exit speeds for the fast shots range
                                                                                     from 50.2 to 122.3 m/s (median 69.4). These are model estimates of
Table 14. Tracking errors on fast development forehands. All methods use             shuttle speed. The optical split uses relative normal speed, a differ-
the same returns within each row. Peak penalizes both large and sustained            ent quantity. For each we use the same contact target and initial
angular accelerations.                                                               arm state for Kin and Dyn. The initial pose anchors remain in the
                                                                                     cost and the arm can move away from them. We compute the load
Error ↓                     𝑛        Smoother             Peak         Dyn           of both solutions with the same mass model.
Position (px)              47            100.86          101.82        81.46            Path length and elbow torque. We sum 2 ms center displacements
Displ. (px/frame)          34             64.96           66.08        46.72         over the last 150 ms. In Fig. 9A the path length increases by 0.97 m
Shaft (∘ )                 46             28.27           28.26        21.84         with the torque penalty. The elbow torque peaks earlier, and the
                                                                                     center reaches 68.0 m/s at impact compared with 72.1 m/s under
                                                                                     Kin. The speed difference is compatible with the same shot because
   Wrist position prior. We varied the wrist anchor on the 56 fast                   the string offset, racket orientation and angular velocity can differ.
forehands in development. In Table 15, 52 returns support wrist                         In B the path increases from 2.71 to 3.00 m, while the elbow peaks
measurements in the last 100 ms on exposures omitted from the lo-                    occur within 2 ms of one another. In C the path shortens from 2.87
cal image cost. The 34 development returns with displacement mea-                    to 2.56 m and the peak moves from 20 ms before impact to 12 ms
surements use the full 240 ms. These are separate measurement sets.                  after. These examples illustrate different solutions under the same
Tightening across the ray retains more freedom to adjust depth                       objective. We impose no target path length or order of peak joint
than tightening all axes. Relative to the isotropic 20 mm setting, the               speeds.
displacement change for our directional setting is +0.74 px/frame
with interval [−0.53, 2.04].                                                           Typical and extreme estimates. The medians of peak shoulder, el-
                                                                                     bow and wrist torques over 216 shots are 692, 334 and 91 N m for
Table 15. Wrist position scales in mm. Input wrist error is in pixels. Racket        Kin and 130, 69 and 28 N m for Dyn. The largest shoulder estimate
displacement error is in pixels per frame in a separate view.                        under Kin exceeds 2,000 N m. Such values arise in fitted trajectories
                                                                                     with large accelerations. The estimates include follow-through and
                                                              Racket displ.          are model dependent.
Across ray          Along ray           Wrist error
     (mm)               (mm)                 (px) ↓           (px/frame) ↓           F Comparison with Recorded Clears
          20                 20                   6.35                 45.98            Clear selection. Both flight endpoints must lie within 6.7/3 m of
          10                 10                   4.82                 49.28         their respective baselines or deeper, with an apex of at least 4 m be-
          10                 20                   4.60                 46.72         fore the next contact or landing. We exclude net truncations. Of 56
                                                                                     such trajectories, 48 are overhead palm-side shots from 24 record-
                                                                                     ings. The faster subset contains 33 of these shots from 17 recordings.
   Wrist position in two cameras. For the wrist comparison we pair                   We infer stroke type from the reconstruction and have no manual
the nearest exposures within 100 ms before contact (754 pairs, 365                   stroke labels.
returns, mean separation 8.8 ms). Adding the torque penalty in-
creases input wrist error from 1.92 to 2.80 px while tracking error                     Timing of recorded clears. We search for peak hand angular speed
changes from 53.54 to 52.26 px. For the 51 fast returns with sup-                    within 80 ms of impact for broadcast swings and within 80 ms of
port, wrist error relative to the shoulder falls from 35.99 to 30.14 px              peak wrist speed relative to the pelvis for the motion capture li-
in the tracking view. Shifting the prediction by ±10 ms changes                      brary. We sample from 160 ms before to 80 ms after that peak at
the reduction to 2.61 and 7.27 px. The three-view arm reference                      16 ms intervals. The 16 pose times give 15 angular velocity vectors
includes the input camera.                                                           per segment. Each interval is labeled by its midpoint, from −152
                                                                                     to +72 ms. Under a reflection 𝑀 , an angular velocity transforms as
                                                                                     det(𝑀)𝑀𝜔 .



                                                                                20

                                                    Open circles Initial 28            Squares Additional 20
                        Normalized distance                                                 Distance in rad/s
                 0.65                                                                  26



                 0.55                                                                  22



           Dyn 0.45                                                             Dyn    18



                 0.35                                                                  14


                                                48 / 48 below                                                         38 / 48 below
                 0.25                                                                  10
                    0.25       0.35      0.45      0.55          0.65                    10         14          18        22          26
                                         Kin                                                                    Kin


Fig. 10. Distance to recorded clears for each of 48 returns. Open circles and filled squares separate the first 28 and additional 20 returns. The diagonal marks
equal distance. The left plot normalizes all segments together within each swing. The right retains angular velocity magnitude and recomputes the matches.


   Whole-arm distance. We concatenate the three angular velocity                   the six reference players. The two groups of 28 and 20 clears come
vectors into 𝑥𝑖 at each of 𝑁 = 15 time samples. For the normalized                 from disjoint sets of 16 and eight recordings. These groups share the
comparison we divide the entire sequence by (∑𝑖 ‖𝑥𝑖 ‖2 /𝑁 )1/2 . We                same reference library. We use them to describe sensitivity to the
align clears 𝑎 and 𝑏 within two samples (32 ms), minimizing the                    choice of broadcast queries. They do not establish that the players
sum of squared vector differences with weight two for diagonal                     or matches are distinct across datasets.
steps and one otherwise. Dividing this cost by 2𝑁 and averaging
over the three segments gives 𝐶(𝑎, 𝑏). For each player 𝑝 , we select               Table 16. Whole-arm distances with the same six reference players. The
                                                                                   unscaled rows retain the magnitude of the angular velocity vectors (rad/s).
the five clears 𝒩𝑝 (𝑎) with the smallest discrepancies. The distance
for one reconstructed clear is
                                                       1/2                         DTW ↓                    Returns               Body         Kin        Dyn
                               6
                        1     1                                                    Normalized               Initial 28            0.459       0.411       0.366
                𝐷(𝑎) = [ ∑        ∑ 𝐶(𝑎, 𝑏)]                 .
                        6 𝑝=1 5 𝑏∈𝒩 (𝑎)                                                                     Additional 20         0.489       0.451       0.390
                                         𝑝
                                                                                   Unscaled (rad/s)         Initial 28            16.19       15.96       14.88
  Table 5 selects neighbors separately for each fit. To draw a com-                                         Additional 20         16.97       17.65       16.75
mon reference in Fig. 6, we match both normalized fits to each
recorded clear along one path, ranking by their mean cost. The
curves show the original timing relative to the hand peak.
                                                                                     Direction and magnitude. For angular velocities 𝑢 and 𝑣 in the
   Absolute angular velocity. Unnormalized distances for upper arm,                same coordinate frame, the squared difference is
forearm and hand change from 12.33, 17.34 and 19.36 to 12.13, 16.01                               ‖𝑢 − 𝑣‖2 = (‖𝑢‖ − ‖𝑣‖)2 + 2(‖𝑢‖‖𝑣‖ − 𝑢 ⊤ 𝑣).
and 18.07 rad/s. Giving each source recording equal weight changes
the pooled normalized means from 0.428 and 0.376 to 0.424 and                      For a diagnostic we hold the references and paths fixed across meth-
0.375 for Kin and Dyn.                                                             ods using joint matches of the two normalized trajectories. We then
                                                                                   evaluate the unscaled vectors along those paths. The 48 × 6 × 5 com-
   Sensitivity to the comparison window. Removing the first and                    parisons give 1,440 matched pairs. For the upper arm, the mean
last velocity samples and repeating the search with the same warp-                 magnitude term changes from 62.39 to 59.92 and the directional
ing band changes upper-arm improvements from 20 to 31 of 48                        term from 117.12 to 105.24 in (rad/s)2 . The latter depends on both
before normalization. The mean reduction is still small (12.67 to                  magnitudes and their relative angle. These fixed-path values differ
12.35 rad/s). After normalization 46 of 48 improve in both win-                    from the unscaled distances in Fig. 10, which allow rematching.
dows.                                                                                 In the 48 local clear fits, wrist RMSE on input exposures omitted
   Recording groups. We draw 4,000 bootstrap samples of the 24                     from the local image term changes from 2.44 to 3.39 px. The initial
source recordings. Each draw retains all clears in each sampled                    body fit can use these exposures. A mesh check detected local shoul-
recording and pairs methods on the same clears. The relative reduc-                der intersections in 28 and 34 fits, respectively, including folds near
tion 1− 𝐷̄ Dyn /𝐷̄ Kin has a 95% percentile interval of 10.1–14.2% with            the armpit. These counts concern the unedited local fits.
normalization and 4.0–8.0% without it. These intervals condition on

                                                                              21

                                                 Incoming ⟶ Contact ⟶ Outgoing         Racket center path
          Serve                             01                                02                                03




          04                                05                                06                                07




          08                                09                                10                                11




          12                                13                                14                                15




          16                                17                                18                                19




          20                                21                                22                                 End




Fig. 11. One rally from serve to net. Each contact pairs the nearest broadcast frame with a fixed court view and a front view of the hitter. On court, gold
shows the incoming flight and blue the outgoing flight. Arrows indicate flight direction. In the close-ups, faded poses trace the preceding 158 ms and cyan
follows the racket center.


                                                                            22

G Whole-rally Reconstruction                                                          -48 ms           -32 ms           -16 ms           Contact

The 110 selected clips span 45 source recordings and include 90
from TrackNetV2, 18 from FineBadminton and two from RacketVi-
sion. Eighty end at landing and 30 at the net. Review of the play-
back export included two changes to the striking side on returns,
service corrections and 12 manually supplied hoop centers in two
windows of one rally. These interventions can overlap. One clip
starts mid-rally. Counting its first stroke as a return rather than a
serve changes the local evaluation counts (110 serves, 1,196 returns)
to the playback counts (109 serves, 1,197 returns).
   Blending and timing. We blend local swings on SO(3) and retry
motions flagged for joint limits or shoulder folds on the same racket
side. The median initial solve takes 6.65 s per return, excluding per-
                                                                              Fig. 12. A limitation of the assembled motion. In this overhead return the
ception, flight fitting, retries and blending.                                racket reaches the cork, but a lateral bend is visible at the elbow 16 ms
   In a preliminary timing check we interpolated 120 Hz local joint           before impact. The lower row magnifies the elbow from a second viewpoint.
quaternions linearly in a common hemisphere and renormalized
them. Across 1,197 return windows and 24 joints, maximum angu-                   Geometry and playback. We averaged shoulder mesh intersec-
lar differences from the high-rate tracks are 0.48∘ at entry and 0.26∘        tion length over eight instants around impact. Of 1,179 returns with
at exit. One clip begins with an 86∘ change at the non-playing elbow          a selected local solution, 53 exceeded 50 mm on the first attempt,
in the 120 Hz track, before the service swing window.                         11 after retries and 11 after assembly. Five of the 18 earlier motions
                                                                              also exceeded this threshold. The final 16 cases include one of the
G.1 Swing Motion After Assembly                                               216 fast strokes and none of the 48 clears. Small intersections can
Figure 11 shows the final replay using the motion objective from              also arise from folds near the armpit.
the main text. Returns 5 and 12 show low lunges, while the over-                 Switching between tracks. At the 2,394 window boundaries we
head strokes on returns 18 and 19 trace longer arcs. We compare               compared racket center velocities from the 120 Hz full motion and
coordination before and after assembly on strokes with unchanged              the 500 Hz swing track over the same 2 ms interval inside the win-
shot conditions. Of 1,197 returns, 1,018 use the initial solution, 18         dow. The median difference was 0.10 m/s and the 95th percentile
use a same-side restart, 124 use a shoulder refit, 19 use both and 18         was 0.35 m/s. When switching tracks, the change between veloc-
retain an earlier motion.                                                     ities on adjacent 2 ms intervals reached 0.90 m/s at the 95th per-
   We reconstructed world segment rotations from the exported                 centile, compared with 0.69 m/s using the full motion alone. These
500 Hz swings and repeated the same MultiSenseBadminton com-                  differences include physical acceleration.
parison. Of the 48 clears, 36 used the initial motion, 11 used shoul-
der refits and one used a restart. One clear changed contact time                Contact after sampling. Blending gradually returns the swing to
and location. Five first returns had incoming velocity changes be-            full-body motion outside the central ±55 ms. Six short transitions
low 0.08 m/s. Restricting the comparison to the 42 unchanged tasks            retain only ±3 ms before blending begins. Across 1,179 selected fits
leaves 41 with lower normalized distance after assembly than with             the mean change over the active window was 57 mm for center po-
local Kin. The mean reduction was 0.050 (95% interval 0.038–0.062,            sition and 1.39 m/s for center velocity. At contact the maximum
resampling 22 recordings).                                                    center position change was below 0.001 mm. Across all 1,197 re-
                                                                              turns, including the 18 earlier motions, the stored contact state re-
   DTW ↓                   Local Kin    Local Dyn     Assembled               produced the target exit velocity to within 10−5 m/s. Replacing its
   Normalized (48)              0.428         0.376         0.375             velocity with a centered difference of the struck point at ±2 ms gave
   Normalized (42)              0.423         0.374         0.373             a 95th percentile exit velocity discrepancy of 0.41 m/s and a maxi-
   Unscaled (48, rad/s)         16.66         15.66         15.61             mum of 1.38 m/s. For the 216 fast strokes, including one earlier mo-
                                                                              tion, the 95th percentile was 0.83 m/s. We therefore use the stored
Compared with local Kin, 47 of 48 assembled swings have lower
                                                                              event velocity to replay impact.
normalized distance and 39 have lower unscaled distance. The hand
component increased slightly from 0.430 for local Dyn to 0.433 af-
ter assembly. The aggregate score can mask visible joint artifacts
(Fig. 12).




                                                                         23

