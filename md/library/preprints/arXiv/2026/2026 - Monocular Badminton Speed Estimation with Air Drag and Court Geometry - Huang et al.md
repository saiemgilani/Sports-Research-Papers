<!-- source: library/preprints/arXiv/2026/2026 - Monocular Badminton Speed Estimation with Air Drag and Court Geometry - Huang et al.pdf -->
<!-- item: https://arxiv.org/abs/2611.00031 -->
<!-- authors: Diwen Huang, Sarvesh Madullapalli, Ishan Pendyala, Oliver Chen, Kevin Li, William Wang -->
<!-- machine conversion from the stored PDF via pdftotext, 2026-12-27; equations, tables and figures are NOT preserved - consult the PDF for those -->

# Monocular Badminton Speed Estimation with Air Drag and Court Geometry

                                        Monocular Badminton Speed Estimation with Air
                                                  Drag and Court Geometry

                                           Diwen Huang1† , Sarvesh Madullapalli2 , Ishan Pendyala3 ,
                                                 Oliver Chen3 , Kevin Li4 , William Wang3‡
                                                   1
                                                    Independent Researcher, Vancouver, BC, Canada.
                                           2
                                               University of California, Los Angeles, Los Angeles, CA, USA.
arXiv:2611.00031v1 [cs.CV] 5 Oct 2026




                                                        3
                                                          Stanford University, Stanford, CA, USA.
                                               4
                                                 University of Southern California, Los Angeles, CA, USA.


                                        Contributing authors: diwenhuang42@gmail.com; sarveshm@ucla.edu;
                                         ishanpen@stanford.edu; ochen30@stanford.edu; kli19142@usc.edu;
                                                              wwang28@stanford.edu;
                                                                   †
                                                                     Lead author.
                                                                  ‡
                                                                    Senior author.


                                                                             Abstract
                                         A single camera cannot distinguish between a slowly moving object nearby and
                                         a rapidly moving object in the distance without additional information. For a
                                         shuttlecock, air drag provides a strong deceleration cue that can be combined
                                         with known court geometry. We fit a gravity-and-drag trajectory to smartphone
                                         video and compare a free monocular fit with a fit constrained to cross the net
                                         plane. Camera calibration uses court lines, and the trajectory is fitted to observed
                                         shuttle positions and frame timestamps by robust nonlinear least squares. We
                                         evaluated 51 badminton shots from two recording sessions, spanning drop shots,
                                         drives, half-smashes and smashes. The net-plane fit reduced the median absolute
                                         speed difference from a drag-based stereo reference from 13.3% to 8.6%. A sec-
                                         ond reference, obtained by differentiating triangulated positions without a drag
                                         model, also gave a smaller median difference for the net-plane fit. The results
                                         support combining court geometry with flight dynamics for badminton speed
                                         estimation from a single camera.

                                         Keywords: Shuttlecock aerodynamics, Smartphone video, Trajectory fitting,
                                         Terminal velocity, Stereo validation, Sports measurement




                                                                                  1

                                                     monocular camera
                                         reference camera                  247




                                                                                 speed (km/h)
                                                            launch point




                      landing                                              24



Fig. 1 Filming setup and a reconstructed session-2 trajectory, colored by instantaneous speed. One
view supplies the monocular track; the other cameras support reference measurements


1 Introduction
A single camera cannot distinguish between a slowly moving object nearby and a
rapidly moving object in the distance [14]. Known physical principles can provide scale
information that a monocular camera cannot obtain from an isolated image. When
the acceleration due to gravity is known, the visible curvature acts as a ruler [2]. This
principle has been used to measure the trajectory of a soccer ball [19] and the general
motion of projectiles [24, 29].
    A shuttlecock slows rapidly after impact, making air drag an important part of its
trajectory [5, 23]. The fractional loss rate is proportional to speed [4]. A calibrated
camera records both the image trajectory and the elapsed time, allowing the trajec-
tory to be fitted under a gravity-and-drag model. Court geometry supplies additional
spatial information [1, 10]. Our aim is to assess how these sources of information can
be used to estimate badminton speed from one camera.
    We compare a free monocular fit with a court-constrained fit that describes the
trajectory at its net crossing. A third condition fixes launch depth using stereo infor-
mation to assess the effect of launch-position uncertainty. The experiments cover 51
shots across two players, two courts and two camera pairs. The central question is how
much the court constraint improves speed estimation, and whether that improvement
persists when the reference is constructed without a drag model.
    MonoTrack fits quadratic drag to monocular badminton video using prior informa-
tion on endpoint poses [20]. TT3D fits drag, Magnus lift and rebound to monocular
table-tennis video via reprojection error [12]. A prior monocular pipeline was sepa-
rately tested against a single fixed reference velocity [17]. Here, we evaluate speed over
a range of badminton shots and separate agreement with a physics-based stereo fit
from agreement with a reference built from triangulated positions.

2 Methods
2.1 Physical model
A shuttlecock loses speed rapidly after impact. We describe its flight using gravity
and a drag force proportional to the square of its speed [3, 5]. This model follows the
motion of the shuttle as a whole, represented by its position and velocity. The drag


                                                2

                                      Single-camera video


                Shuttle image positions                      Camera calibration
                and frame timestamps                          from court lines



                   Free                       Net-plane          Oracle comparison
               Depth on first                   State at           Depth supplied
                viewing ray                   net crossing            by stereo


                                      Fit the trajectory
                           Integrate gravity and drag with fixed vT ;
                                   minimize image residuals


                                 Speed at the readout instant
                                     v̂read = ∥v(tread )∥

Fig. 2 Trajectory estimation pipeline. Free and net-plane fits use a single camera; the oracle com-
parison additionally uses stereo launch depth


force is − 12 ρair CD A∥v∥v, where ρair is air density, CD is the drag coefficient and A
is the reference area. For a shuttle of mass m, the forces balance at terminal speed:
mg = 12 ρair CD AvT  2
                       , giving the trajectory model

                                                                      g
                          ṗ = v,         v̇ = g − k∥v∥v,       k=    2 .                      (1)
                                                                     vT

Here p and v are position and velocity, g is gravitational acceleration and g = ∥g∥.
Based on the literature [3, 4], a value of vT = 6.70 m/s is adopted and used for all
drag fits. Using terminal speed groups the aerodynamic constants into a single mea-
surable parameter [8, 11]. We therefore do not need separate measurements of shuttle
mass, reference area and drag coefficient. The same value of vT is used throughout,
so differences between fitting conditions come from the information supplied to the
estimator.
    The role of drag is easiest to see in the fast part of the flight. For speed v = ∥v∥
well above vT , the drag acceleration is much larger than gravity. Neglecting gravity
for this approximation gives

           dv                                v0          v (t) − v (t + ∆t)
              ≃ −kv 2 ,         v (t) ≃             ,                       ≃ kv (t)∆t.        (2)
           dt                             1 + kv0 t             v (t)

Here v0 is the speed at the start of the interval. The last expression applies over a
short time step, with kv (t)∆t ≪ 1. It shows why drag is useful for reconstruction:


                                                    3

faster motion produces a larger fractional speed loss in the same elapsed time. Two
trajectories with different physical speeds cannot retain the same decay profile simply
by changing their distance from the camera [7, 22].
    Gravity supplies scale information through a different feature of the trajectory: its
downward curvature. Both effects are included when fitting Equation 1; the simplified
decay law is used to explain the physical cue. In our recordings, the gravity-only model
already constrains scale locally, but its estimated speeds are systematically lower than
the drag-based reference. Including drag allows the estimator to represent the rapid
slowing that occurs in real shuttle flight. The results section compares the two models
directly.

2.2 Trajectory estimation
2.2.1 From image observations to a flight trajectory
The input is a sequence of shuttle centers and their timestamps from one camera
(Fig. 2). Court lines provide the known dimensions needed to calibrate the camera
and express the reconstructed trajectory in court coordinates [10]. Given a candidate
initial position and velocity, we integrate the physical model to predict where the
shuttle will be at each observation time. Projection then maps those 3D positions back
into the image:

                  x̂i = π (p(ti ; θ )) , π (p) = dehom(KR(p − C)) ,                (3)
where K contains the camera intrinsics, R rotates world coordinates into the camera
frame and C is the camera center [14]. The operation dehom divides the first two coor-
dinates by the third. A single image point defines a viewing ray, leaving the distance
along that ray unknown. In the free monocular fit, we use the first observed shuttle
center to define this ray and write the initial position as

                            p0 = C + sd,                  θ = (s, v0 ) ∈ R4 ,                        (4)

where d is the unit viewing ray and s is the unknown depth. The fit therefore estimates
four quantities: depth and the three components of initial velocity. A change in depth
changes the physical distance represented by the observed image motion, while a
change in velocity changes both travel distance and deceleration. The optimizer adjusts
them together to match the full observed track.
   We integrate Equation 1 with fourth-order Runge–Kutta (RK4) [13] and estimate
the initial state by minimizing image residuals:

                       2
                      XX                                                     p                 
       θ̂ = arg min             ℓa (x̂ij (θ ) − xij ) ,        ℓa (r) = a2        1 + (r/a)2 − 1 .   (5)
             θ∈Θ      i   j=1


Here xi is the observed shuttle center, and the two residual components correspond to
horizontal and vertical image coordinates. The soft-L1 loss, with a = 4 pixels, reduces
the influence of large image residuals [25, 26]. The set Θ contains the geometric and



                                                     4

a Observed image positions                                                    Session 2 / event 35 / camera 3236



        1




                                                     2



                                                                                    3

                                                                                                      4




b Shuttle crops at equal time intervals                           112 x 80 pixels per crop; identical display scale




       1 0.0 ms                2 66.7 ms                 3 133.3 ms                       4 200.0 ms

Fig. 3 Observed shuttle trajectory and corresponding image crops during a half-smash. Images are
cropped to exclude players; image content was not modified.


velocity bounds. We optimize from multiple starting states and retain the solution with
the lowest objective; the bounds and starting-point checks are given in Supplement S2.
    Timing enters the integration directly. We use each frame’s presentation times-
tamp because smartphone recordings can have unequal intervals between frames.
Reported speed is v̂read = ∥v(tread ; θ̂ )∥. We specify the common readout instant for
the experiments below.

2.2.2 Tracking and flight selection
A temporal detector trained on 22,000 manually labeled frames generates trajectories
(F1 score of 0.86, median error of 1.61 pixels on held-out clips). The real-shot tracks
undergo a manual outlier-correction pass. They are split at the frame of peak anno-
tated image speed, used as an approximation to contact. Figure 3 illustrates the image
observations using a cropped sequence from one evaluated event. The free-fall tracks
described below were processed automatically. This gives a separate check of tracking
and timing for motion with a known release height.




                                               5

2.2.3 Court constraint and oracle comparison
The free fit must infer depth from the observed motion. The badminton court offers
an additional geometric constraint: a shot passing from one side to the other crosses
the plane of the net. This crossing can be used to describe the trajectory without
estimating the launch position from the player’s body or racket.
    We place the reference state at the net crossing and estimate its height, lateral
position, velocity and time:

  p(tnet ) = (6.70, y, z )T ,   v(tnet ) = (vx , vy , vz )T ,
                                                          θ net = (y, z, vx , vy , vz , tnet ).
                                                                                              (6)
Positions are in meters, with the net at court coordinate x = 6.70 m [1]. The drag
ODE is integrated forward and backward from this state and fitted using the same
image-residual objective (Equation 5).
    The crossing time is estimated together with the other state variables. Its search
is restricted to the observed interval with a 50 ms margin at either end. All 51 eval-
uated events crossed the net plane inside the observation window. The fit uses six
parameters, compared with four in the free fit, because its reference state includes the
unknown crossing time. Thus the comparison evaluates a court-informed trajectory
representation as a whole.
    Both the free and net-plane conditions use only the monocular shuttle track and
camera calibration. They differ in where the reference state is placed and how court
geometry constrains it.
    We use a third, oracle condition to examine the remaining uncertainty in launch
depth. Here the stereo trajectory supplies depth on the first viewing ray, leaving veloc-
ity to be fitted from the monocular track. This provides a useful comparison for how
much additional position information could improve the reconstruction. Unlike the
first two conditions, the oracle requires stereo information.
    Finally, we repeat each fitting condition with gravity alone. Keeping the geometry
of each condition while removing drag lets us examine how the assumed dynamics
affect the recovered speed.

2.3 Experiments
2.3.1 Recordings
Both stereo rigs used two smartphones operating at 240 fps with overlapping fields of
view. Clock correction and calibration used clapping sounds and court-line intersec-
tions, respectively. Detected court intersections were manually verified against a court
template. The shuttle position was annotated frame by frame in both views. A single
drag trajectory was then fitted jointly to both cameras at their respective timestamps.
    The pooled statistics include only events where the joint stereo fit reproduces
its manual labels in both views to below 25 pixels. Of the 76 recorded events, 51
pass this gate (25 excluded). The threshold was set before monocular validation. The
evaluated set contains 7 drives, 8 drop shots, 12 half-smashes and 24 smashes, with
monocular observation windows of 408–917 ms. Supplement S1 gives the exclusions
and acquisition details.


                                                 6

               Table 1 Recording sessions. The two sessions differed in player,
               court and camera pair. Both used a Victor Champion No. 1
               shuttle of manufacturer speed grade 78. Speed ranges are from
               the drag-based reference at the half-frame readout.

                            Recorded     Evaluated     Reference range (km/h)
                Session 1          10             10   69.7–323.7
                Session 2          66             41   59.6–264.9




2.3.2 Speed readout and reference measurements
Shuttle speed changes throughout flight, so comparisons must evaluate speed at the
same instant. We use the half-frame convention: speed is read half a frame before the
first post-contact observation in the monocular camera. This approximates contact
between frames. We also report speeds under the at-click convention, which places the
initial state at the first observation. Supplement S2 explains how this timing choice
interacts with the initial viewing ray.
    We use two reference reconstructions. The first jointly fits the physical model to
both camera views. Its extra viewpoint helps constrain depth, but it shares the drag
model, fixed vT and one camera view with the monocular estimator. To examine
the effect of those shared dynamics, we also construct a model-free reference: time-
paired observations are triangulated into 3D points [15], a polynomial is fitted to each
coordinate, and its derivative gives velocity at the same readout time. The polynomial
supplies a smooth position curve whose derivative can be evaluated at the readout
instant. Drag, gravity and vT do not enter this reconstruction. Polynomial degree is
selected from degrees 2–5 using leave-one-out position residuals [16]; the supplement
gives the selection rules and their sensitivity.
    A third camera in session 2 provides a separate check on shared observations. Paired
with the wide reference camera, it forms a stereo pair that excludes the monocular
view. The overlapping recordings provide 25 events for this comparison. Both camera
pairs use the drag model, so this check examines the effect of the observations used to
construct the reference.

2.3.3 Comparison measure
For each event, we compare the estimated speed with the reference speed at the
common readout instant. We take the absolute difference, divide by the reference speed
and report the median percentage across events. Table 2 presents both references side
by side and gives 95% bootstrap intervals from resampling events [9]. This keeps the
comparison measure the same while making the choice of reference visible.

2.3.4 Free-fall test
We also test the physical model with a simpler motion whose distance can be measured
directly: a shuttle released from rest. Tape-measured height and video timestamps
allow predicted fall time to be compared with observed fall time, without a stereo


                                              7

         Table 2 Median absolute speed difference from each reference (%). All 51
         evaluated events use the half-frame readout. Brackets are 95% event-bootstrap
         intervals from 10,000 resamples. The model-free column uses the paired
         standard-error degree rule.

                                           Drag-based stereo      Model-free stereo
          Free                                13.3 [11.0, 14.9]    21.2 [17.1, 24.8]
          Net-plane                              8.6 [7.4, 9.9]    18.4 [13.5, 26.0]
          Oracle                                 3.5 [2.1, 5.7]     10.7 [7.1, 13.4]
          Against drag-based stereo, by session
          Session 1: free / net / oracle    11.7 / 6.4 / 1.6                 n = 10
          Session 2: free / net / oracle    13.5 / 9.3 / 3.9                 n = 41



trajectory fit. According to Equation 1, a shuttle released from rest falls a distance [4]

                     2
                                                                
                    vT         gt                    vT            gh
             h(t) =    lncosh     ,           t(h) =    arcosh exp 2   .                 (7)
                     g         vT                     g            vT

Here h is downward displacement from the release point. The inverse expression pre-
dicts fall time directly from measured height. We conducted 17 free falls, captured at
120 fps, from heights of 2.16, 2.84 and 3.53 m. Automatic tracking using presentation
timestamps gave a mean absolute timing error of 2.1% at the adopted terminal veloc-
ity, whereas the drag-free model had a +16.6% timing bias. The drop test provides a
check of the adopted drag parameter and timing pipeline at low speeds.

2.4 Ethics statement
Both sessions were filmed with the informed consent of the players, who agreed to the
recording and use of the derived annotations.

3 Results
3.1 Monocular speed estimates
The net-plane constraint improved agreement with the drag-based stereo reference:
median absolute percentage difference fell from 13.3% for the free fit to 8.6% for the
net-plane fit. The improvement was present in both sessions (Table 2). The oracle
comparison gave a smaller difference, showing the benefit of additional launch-position
information.
    The model-free comparison follows the same ordering under the selected degree
rule: net-plane fitting gives a smaller median difference than the free fit, and the
oracle gives the smallest difference. The reduction for net-plane fitting is smaller in
this comparison, with overlapping bootstrap intervals. The reference therefore affects
the size of the observed benefit, even when the direction of the pooled comparison is
unchanged.


                                              8

   The model-free and drag-based references themselves differ by a median of 9.9%.
The third-camera check gives a median signed reference difference of −2.50% and
preserves the free, net-plane, oracle ordering on its 25-event subset. The two checks
complement each other by changing either the reconstruction model or the camera
observations used for the reference. Full per-event results are given in Table S3.

3.2 Effect of drag
Omitting drag increases the median difference from the drag-based reference from
13.3% to 36.7% for the free fit and from 8.6% to 35.2% for the net-plane fit. The
gravity-only free fit reads low on all 51 events. With oracle anchoring, the correspond-
ing change is smaller, from 3.5% to 7.4%. The largest changes occur when depth must
be inferred from the monocular track. When stereo information fixes launch depth,
the choice of dynamics has a smaller effect on the fitted speed. This is consistent with
the physical model: drag changes the link between observed deceleration, depth and
velocity. These ablations use the drag-based reference.

4 Discussion
The results show how court geometry and a simple flight model can be used together
for monocular badminton reconstruction. The net provides a fixed plane in court coor-
dinates, while gravity and drag describe how the shuttle moves through that plane.
Placing the reference state at the crossing gives the estimator a useful geometric con-
dition without needing a launch point derived from player pose. The improvement
against the drag-based reference appears in both recording sessions, despite their
different players and camera arrangements.
    The oracle comparison helps interpret the remaining difference. Supplying launch
depth produces the closest agreement with both reference reconstructions. This sug-
gests that better spatial information remains valuable even when the flight dynamics
are modeled. In practical use, camera calibration, a clear view of the shuttle and a
sufficiently long observed track all contribute to the information available for fitting.
The truncation and anchor-sensitivity checks in the supplement examine these factors.
    The principal validation issue is the reference speed. The drag-based stereo fit
shares the estimator’s dynamics, so agreement alone cannot establish absolute velocity
accuracy. The model-free comparison addresses this dependency, but differentiating
triangulated positions makes its speed estimate sensitive to polynomial degree, espe-
cially near the start of a track. Across the degree and readout variants, the oracle
improves on the free fit in all 14 comparisons, and the full free, net-plane, oracle
ordering holds in 10. These sensitivity results are reported in Supplement S3. An inde-
pendent speed measurement across the tested range would provide the next direct test
of accuracy.
    The present experiments use manually corrected tracks from two players and one
shuttle type. They establish the reconstruction comparison on those tracks; segmenta-
tion and performance with uncorrected detections remain to be evaluated separately.
Contact timing also deserves attention because the shuttle decelerates quickly [6]. In
the half-frame fits, the initial state is assigned an earlier time while remaining on the


                                           9

first observed ray, coupling the timing and geometric assumptions. A time-consistent
contact refit, followed by tests on additional shuttle types and recording conditions,
would extend the present evaluation.

5 Conclusions
We presented a monocular badminton speed estimator based on gravity, quadratic drag
and known court geometry. Representing the trajectory at the net crossing improved
agreement with the drag-based stereo reference in both recording sessions and gave
a smaller pooled median difference from the selected model-free reference than the
free fit. The oracle comparison identified launch depth as a useful source of further
improvement. Together, these results motivate using court geometry alongside physical
dynamics when reconstructing fast shuttle flight from one camera.
Supplementary information. The supplement cited in the text as Supplement
S1–S6 and Tables S1–S3 follows the references.

Statements and Declarations
Funding. No funding was received for conducting this study.
Competing interests. The authors have no relevant financial or non-financial
interests to disclose.
Ethics approval and consent to participate. Both sessions were filmed with the
informed consent of the players, who agreed to the recording and use of the derived
annotations.
Data availability. Trajectories, calibration and annotations are available from the
authors upon request. Raw video and audio are withheld to protect participants’
privacy.
Code availability. The code used for the analysis will be made publicly available.
Use of large language models. Large language models assisted with data-
processing scripts and manuscript editing. The research ideas are the authors’ own.
The authors are responsible for the methods, analysis, interpretation and final
manuscript.

References
 [1] Badminton World Federation (2025) BWF statutes, section 4.1: Laws of bad-
     minton. Version 5.0, in force 26 April 2025, URL https://extranet.bwf.sport/
     docs/document-system/81/1466/1470/Section%204.1%20-%20Laws%20of%
     20Badminton%20-%2026%20April%202025%20V5.0%20(2)%20.pdf, accessed 3
     October 2026

 [2] Bieler D, Günel S, Fua P, et al (2019) Gravity as a reference for estimating
     a person’s height from video. In: 2019 IEEE/CVF International Conference on


                                         10

    Computer Vision (ICCV). IEEE, pp 8568–8576, https://doi.org/10.1109/ICCV.
    2019.00866

 [3] Chan CM, Rossmann JS (2012) Badminton shuttlecock aerodynamics: synthesiz-
     ing experiment and theory. Sports Engineering 15(2):61–71. https://doi.org/10.
     1007/s12283-012-0086-7

 [4] Cohen C, Darbois-Texier B, Dupeux G, et al (2014) The aerodynamic wall. Pro-
     ceedings of the Royal Society A: Mathematical, Physical and Engineering Sciences
     470(2161):20130497. https://doi.org/10.1098/rspa.2013.0497

 [5] Cooke AJ (1999) Shuttlecock aerodynamics. Sports Engineering 2(2):85–96.
     https://doi.org/10.1046/j.1460-2687.1999.00023.x

 [6] Darbois Texier B, Cohen C, Quéré D, et al (2012) Shuttlecock dynamics. Procedia
     Engineering 34:176–181. https://doi.org/10.1016/j.proeng.2012.04.031

 [7] Dodin P, Minvielle P, Le Cadre JP (2005) Re-entry vehicle tracking observability
     and theoretical bound. In: Proceedings of the 8th International Conference on
     Information Fusion (FUSION 2005), vol 1. IEEE, Philadelphia, PA, USA, pp
     197–204, https://doi.org/10.1109/ICIF.2005.1591855

 [8] Dodin P, Minvielle P, Le Cadre JP (2007) Estimating the ballistic coefficient of a
     re-entry vehicle. IET Radar, Sonar & Navigation 1(3):173–183. https://doi.org/
     10.1049/iet-rsn:20060064

 [9] Efron B, Tibshirani RJ (1993) An Introduction to the Bootstrap. Chapman &
     Hall, New York, https://doi.org/10.1201/9780429246593

[10] Farin D, Krabbe S, de With PHN, et al (2003) Robust camera calibration for sport
     videos using court models. In: Yeung MM, Lienhart RW, Li CS (eds) Storage and
     Retrieval Methods and Applications for Multimedia 2004, Proceedings of SPIE,
     vol 5307. SPIE, pp 80–91, https://doi.org/10.1117/12.526813

[11] Farina A, Ristic B, Benvenuti D (2002) Tracking a ballistic target: comparison of
     several nonlinear filters. IEEE Transactions on Aerospace and Electronic Systems
     38(3):854–867. https://doi.org/10.1109/TAES.2002.1039404

[12] Gossard T, Ziegler A, Zell A (2025) TT3D: Table tennis 3D reconstruction. In:
     2025 IEEE/CVF Conference on Computer Vision and Pattern Recognition Work-
     shops (CVPRW). IEEE, pp 5821–5831, https://doi.org/10.1109/CVPRW67362.
     2025.00581

[13] Hairer E, Nørsett SP, Wanner G (1993) Solving Ordinary Differential Equations
     I: Nonstiff Problems, Springer Series in Computational Mathematics, vol 8, 2nd
     edn. Springer, Berlin, Heidelberg, https://doi.org/10.1007/978-3-540-78862-1




                                          11

[14] Hartley R, Zisserman A (2004) Multiple View Geometry in Computer Vision,
     2nd edn. Cambridge University Press, Cambridge, https://doi.org/10.1017/
     CBO9780511811685

[15] Hartley RI, Sturm P (1997) Triangulation. Computer Vision and Image Under-
     standing 68(2):146–157. https://doi.org/10.1006/cviu.1997.0547

[16] Hastie T, Tibshirani R, Friedman J (2009) The Elements of Statistical Learning:
     Data Mining, Inference, and Prediction, 2nd edn. Springer Series in Statistics,
     Springer, New York, https://doi.org/10.1007/978-0-387-84858-7

[17] Huang D (2025) A real-time, vision-based system for badminton smash speed
     estimation on mobile devices. arXiv preprint arXiv:250905334 https://doi.org/
     10.48550/arXiv.2509.05334

[18] Kay SM (1993) Fundamentals of Statistical Signal Processing: Estimation Theory,
     vol I. Prentice Hall, Englewood Cliffs, NJ

[19] Kim T, Seo Y, Hong KS (1998) Physics-based 3D position analysis of a soccer ball
     from monocular image sequences. In: Sixth International Conference on Computer
     Vision (ICCV). Narosa Publishing House, pp 721–726, https://doi.org/10.1109/
     ICCV.1998.710797

[20] Liu P, Wang JH (2022) MonoTrack: Shuttle trajectory reconstruction from
     monocular badminton video. In: 2022 IEEE/CVF Conference on Computer
     Vision and Pattern Recognition Workshops (CVPRW). IEEE, pp 3512–3521,
     https://doi.org/10.1109/CVPRW56347.2022.00395

[21] Meingast M, Geyer C, Sastry S (2005) Geometric models of rolling-shutter
     cameras. arXiv preprint arXiv:cs/0503076 https://doi.org/10.48550/arXiv.cs/
     0503076

[22] Nardone SC, Aidala VJ (1981) Observability criteria for bearings-only target
     motion analysis. IEEE Transactions on Aerospace and Electronic Systems AES-
     17(2):162–166. https://doi.org/10.1109/TAES.1981.309141

[23] Phomsoupha M, Laffaye G (2015) The science of badminton: game characteris-
     tics, anthropometry, physiology, visual fitness and biomechanics. Sports Medicine
     45(4):473–495. https://doi.org/10.1007/s40279-014-0287-2

[24] Ribnick E, Atev S, Papanikolopoulos NP (2009) Estimating 3D positions and
     velocities of projectiles from monocular views. IEEE Transactions on Pat-
     tern Analysis and Machine Intelligence 31(5):938–944. https://doi.org/10.1109/
     TPAMI.2008.247

[25] Triggs B, McLauchlan PF, Hartley RI, et al (2000) Bundle adjustment – a modern
     synthesis. In: Triggs B, Zisserman A, Szeliski R (eds) Vision Algorithms: Theory


                                         12

    and Practice, Lecture Notes in Computer Science, vol 1883. Springer, Berlin,
    Heidelberg, pp 298–372, https://doi.org/10.1007/3-540-44480-7 21

[26] Virtanen P, Gommers R, Oliphant TE, et al (2020) SciPy 1.0: fundamental
     algorithms for scientific computing in Python. Nature Methods 17(3):261–272.
     https://doi.org/10.1038/s41592-019-0686-2

[27] Wald A, Wolfowitz J (1940) On a test whether two samples are from the same
     population. The Annals of Mathematical Statistics 11(2):147–162. https://doi.
     org/10.1214/aoms/1177731909

[28] Winter DA (2009) Biomechanics and Motor Control of Human Movement, 4th
     edn. John Wiley & Sons, Hoboken, NJ, https://doi.org/10.1002/9780470549148

[29] Xu Y, Zhang J, Chen Y, et al (2026) PMGS: Reconstruction of projectile motion
     across large spatiotemporal spans via 3D Gaussian splatting. Proceedings of the
     AAAI Conference on Artificial Intelligence 40(14):11460–11468. https://doi.org/
     10.1609/aaai.v40i14.38128




                                        13

Supplementary material
S1 Acquisition and event selection
Session 1 used a close-up iPhone 16 Pro at 720p and a wide-angle iPhone 17 Pro at
1080p. Calibration residuals were 1.2 and 4.7 pixels, respectively. The close-up view
lost the shuttle 58–100 ms after contact; the wide view supplied the monocular track.
The session contained nine smashes and one drop shot. Seven smashes were returned
before landing, shortening the observed flight.
    Session 2 used cameras 6461 (wide-angle iPhone 17 Pro) and 3236 (iPhone 16 Pro),
with 3236 as the monocular view. Camera 7008 recorded a subset simultaneously.
Court-calibration residuals were 4–9 pixels. Both sessions used the same shuttle, a
Victor Champion No. 1 of speed grade 78. The event gate retains 10 of 10 session-1
events and 41 of 66 session-2 events. Of the 25 excluded events, 10 fail the residual
threshold in the wide view, 7 in the monocular view and 8 in both. Since selection
uses the drag-based reference’s residual, the model-free comparison is also conditional
on that selection.
    Session-1 slow-motion recordings were converted to full-speed playback and
retained variable timestamps. Session-2 timestamps were corrected to the container’s
presentation timestamps before the reported fits. The session-1 fitted clock offset was
189.5 ms, compared with 177.9 ms from the clap. Its event-to-event variation was below
0.7 ms, but the source of the difference from the clap remains unresolved. In session
2, measured clap offsets differed by about 1 ms across three simultaneous recordings.
    Formal stereo-fit uncertainty was approximately 1–2 km/h, with estimated
calibration-scale uncertainty of 2–3%. The earlier sensitivity budget gave reference
uncertainties of approximately 3% for full arcs and 9% for short arcs. These are
model-conditional estimates, not independently established bounds on true speed.

S2 Fitting constraints and timing
The free fit restricts launch depth to the portion of the first viewing ray inside a
fixed court-coordinate box and at least one meter from the camera. The box allows
roughly eight meters behind either baseline, nine meters sideways and six meters of
height. Launch velocity is bounded by v0 ∈ [−80, 130] × [−80, 80] × [−80, 60] m/s.
No evaluated half-frame fit activates these bounds. At the at-click convention, six fits
reach a velocity bound; widening it changes the pooled median difference from 18.3%
to 18.8%.
    The net-plane fit searches crossing position over y ∈ [−1.5, 8.0] m and z ∈
[−0.5, 6.0] m, crossing velocity over [−90, 90] × [−60, 60] × [−60, 40] m/s, and crossing
time over [−0.05, T + 0.05] s relative to the first observation. Eighteen starting points
cover three times, three speeds and both court directions. These restrictions, and the
six-parameter representation, differ from the free fit; the experiment does not isolate
a single geometric constraint.
    All 51 published fits were checked with 113–424 optimization starts per event and
condition. For 49 events, the fits were stable to numerical tolerance. Two events had
annotations changed after the frozen fit snapshot; using the updated annotations shifts


                                           14

the at-click free median from 18.3% to 18.8% and leaves the oracle median at 7.8%.
The manuscript retains the frozen results consistently.

Readout convention.
The reported half-frame fits place the initial position on the first observed ray while
assigning the state a time half a frame earlier. Thus changing the readout also changes
the geometric constraint; it is not simply evaluating one unchanged trajectory at
another time. The at-click convention aligns these two instants. Against the drag
reference, the at-click median differences are 18.3% for the free fit and 7.8% for the
oracle fit, compared with 13.3% and 3.5% under the half-frame convention.
    For drag-dominated motion, a time offset δ gives v (δ ) = v0 /(1 + kv0 δ ). At the
recorded speeds, a one-frame offset at 240 fps changes speed by pooled medians of
−4.5% or +5.0%. Subsampling the 240 fps annotations to lower rates also changes
which observation defines the first ray. Those tests retain the original tracking and
timestamp precision and do not validate native 30 fps recordings.

S3 Model-free reference and degree sensitivity
Time-paired observations from the two reference views are triangulated into 3D points.
A polynomial is fitted independently to each coordinate and differentiated at the
common readout instant. Drag, gravity and terminal velocity do not enter. The method
still shares calibration, observations and event selection with the drag-based reference.
     Candidate degrees 2–5 require at least d + 3 triangulated points. Each point is left
out in turn and the three coordinates are fitted to the remaining points. The omitted-
point 3D residual supplies the selection score. The initial rule selects the smallest
degree within one marginal standard error of the minimum score [16]. The paired-
SE variant uses the standard error of the paired score differences instead. The paired
variant was introduced after inspecting the initial rule’s output; it was not specified
in advance. Table S1 retains both rules and fixed-degree alternatives.

                   Table S1 Median absolute speed difference from the
                   model-free reference (%), all 51 events. Rows use the
                   half-frame convention except where indicated. The
                   paired-SE row is used in the main article.

                     Degree rule           Free    Net-plane    Oracle
                     Marginal-SE           24.0          18.9      11.8
                     Paired-SE             21.2          18.4      10.7
                     Paired-SE, at click   27.3          17.0      14.9
                     Fixed degree 2        24.6          26.8      14.0
                     Fixed degree 3        16.8          17.0       6.6
                     Fixed degree 4        14.4          10.5       5.8
                     Fixed degree 5        16.8          10.9      12.0




                                            15

    The initial rule selects degree 2 on 33 events. A runs test [27] rejects the degree-2
residual-sign sequence on 20 events, indicating temporal structure that the polynomial
has not captured. Increasing degree improves the representation of changing acceler-
ation but can make the endpoint derivative unstable. Across degrees 2–5, the median
event-level speed spread is 29.0%; it exceeds 20% on 39 of 51 events. The pooled dif-
ference between the polynomial and drag references ranges from 8.2% to 15.0% across
the tested choices. This sensitivity prevents interpreting their agreement as a bound
on shared model bias.
    Across seven degree variants and two readout conventions, the oracle result is better
than the free result in all 14 comparisons. The full free, net-plane, oracle ordering holds
in 10. The intervals in the main table summarize event resampling, not uncertainty
from degree selection, calibration or shared observations.

S4 Third-camera comparison
Camera 7008 was not used in the primary fits. Pairing it with camera 6461 produces
a reference that excludes monocular camera 3236. The overlap contains 25 events
passing the same reference gate in both pairs. Recording stopped before the fastest
smashes, so this subset does not check that speed band.
     At a common at-click instant, the held-out pair’s reference differs from the primary
reference by a median of −2.50% (95% bootstrap interval [−3.13, −1.33]). Both pairs
still use the same drag model and share camera 6461. This comparison tests sensitivity
to the monocular observations, not independence from the model.

                       Table S2 Median absolute speed difference on
                       the same 25-event overlap (%), at-click readout.
                       The oracle uses its original launch-depth anchor
                       in both columns.

                                      Primary pair     Held-out pair
                        Free                   17.8              20.1
                        Net-plane               8.9              10.4
                        Oracle                  6.4               8.6




S5 Physical and numerical checks
The free-fall experiment includes six drops at 2.16 m, six at 2.84 m and five at 3.53 m.
At the adopted terminal velocity, the mean absolute timing error is 2.1%, maximum
error 9.0% and bias +0.5%. The pooled fitted terminal velocity is 6.97 ± 1.13 m/s
(sample standard deviation; SEM 0.27 m/s). The per-height estimates decrease with
height, so the pooled SEM does not capture all possible departures from constant drag.
    In the terminal-velocity sensitivity sweep over 41 session-2 events, the net-plane
median difference from the drag reference was 21.6%, 9.3% and 5.3% at vT = 6.0,


                                              16

6.7 and 7.4 m/s, respectively. The free and oracle conditions preferred different values.
The adopted 6.70 m/s came from the literature, not this sweep. Reference agreement
under these changes cannot determine the true terminal velocity or true speed.
    Simulation covered 252 combinations of viewpoint, frame rate, noise and speed,
with 500 trials per combination. In the 148 combinations passing a predicted relative-
speed uncertainty threshold of 5%, the ratio of RMSE to the Cramér–Rao bound [18]
was 0.94–1.08. Coverage was 94.5% in this group and 93.6% in the remaining com-
binations. These results check the estimator under its assumed noise and dynamics;
they do not validate the real-data uncertainty model.
    The free-fit Fisher analysis gives a median gravity-only to drag-aware speed-
variance ratio of 1.23. Over the observed windows, gravitational deflection is already
sufficient to constrain scale locally. This supports interpreting drag’s principal
contribution here as correcting model bias rather than eliminating scale uncertainty.
    The truncation experiment fits progressively longer portions of 50 tracks, with
velocity bounds widened. Shorter windows give less stable estimates. The product
kv0 T describes the accumulated drag within a flight, but does not reliably rank error
across events. We do not use it as a universal threshold for accepting trajectories or
transferring the method to other sports.
    Early player-pose anchors [28] were worse than the free fit in session 1. Loosening
the oracle launch-depth constraint to ±0.30 m raised the pooled median difference
from 3.5% to 6.2%. Net-plane residual bias varies with crossing height and session; the
lens-distortion correction tested in session 2 did not remove it. Rolling shutter was not
corrected [21]. These checks identify geometry and timing as priorities for improving
the reconstruction.




                                           17

S6 Per-event results
Table S3 retains the original evaluated-event values. Statistics in the main article use
unrounded fits. Event identifiers follow the recording sessions; the dagger distinguishes
session-1 events.




                                           18

Table S3 Per-event speeds (km/h), half-frame convention. T is the observed monocular
window; kv0 T is the accumulated-drag parameter, not the fraction of speed lost. The oracle
relaxation allows ±0.30 m in launch depth. Session-1 events are marked †.

 Event Shot           T (ms) v/vT kv0 T          Reference Free Oracle Relaxed Net
 31      drop shot        900     2.5     3.3         60     60       56         58    58
 23      drop shot        796     2.8     3.3         68     66       63         65    66
 12†     drop shot        905     2.9     3.8         70     84       85         84    88
 30      drop shot        917     3.4     4.6         83    106       86         89   101
 1       drive            479     3.6     2.5         86     73       66         68    78
 13      drive            530     3.8     2.9         92     84       86         84    87
 5       drive            521     3.9     3.0         94    105      101        105    97
 2       drive            600     4.0     3.5         96     89       82         85    98
 9       drive            580     4.2     3.5        100    104       98        102   100
 8       drive            508     4.4     3.3        107    121      108        112   118
 7       drive            446     4.6     3.0        111    108      115        111   107
 18      drop shot        613     4.6     4.2        112    128      111        116   122
 17      drop shot        613     4.8     4.3        115    130      115        121   124
 28      drop shot        721     5.1     5.4        123    152       97        102   143
 14      drop shot        558     5.1     4.2        124    124      140        133   135
 35      half-smash       521     6.6     5.0        158    191      159        167   167
 91      smash            684     6.8     6.8        163    205      169        177   196
 36      half-smash       546     7.0     5.6        170    215      176        185   199
 37      half-smash       538     7.1     5.6        172    206      176        184   197
 47      half-smash       555     7.3     5.9        176    173      159        165   193
 64      smash            742     7.5     8.1        181    206      183        191   196
 41      half-smash       438     7.6     4.9        183    154      169        162   165
 39      half-smash       546     7.7     6.1        185    242      183        194   204
 57      half-smash       559     7.9     6.4        189    201      182        192   218
 74      smash            525     8.0     6.1        192    233      196        208   237
 43      half-smash       438     8.0     5.1        192    215      175        182   206
 49      half-smash       525     8.2     6.3        198    242      214        227   223
 52      half-smash       463     8.4     5.7        202    238      201        213   211
 67      smash            613     8.5     7.7        206    224      196        208   216
 69      smash            621     8.7     8.0        211    253      207        216   233
 87      smash            488     8.9     6.4        215    214      206        214   236
 45      half-smash       421     9.0     5.5        217    242      201        210   234
 85      smash            592     9.1     7.9        219    280      232        247   278
 90      smash            667     9.1     8.9        220    246      225        237   250
 78      smash            438     9.3     6.0        225    277      226        237   271
 83      smash            512     9.4     7.0        226    248      228        240   245
 71      smash            467     9.6     6.5        231    265      223        234   276
 84      smash            434     9.6     6.1        232    263      229        241   251
 75      smash            684     9.8     9.8        236    271      239        253   258
 58      half-smash       625     9.9     9.1        239    228      206        216   250
 73      smash            521    10.6     8.1        255    290      238        250   294
 92      smash            471    11.0     7.6        265    274      255        269   284
 7†      smash            450    12.1     8.0        293    278      291        278   328
 5†      smash            567    12.3    10.2        298    275      294        277   287
 3†      smash            408    12.6     7.5        305    371      321        337   325
 2†      smash            438    12.7     8.1        306    303      301        303   324
 1†      smash            509    12.8     9.5        309    264      285        270   294
 4†      smash            417    12.8     7.8        309    271      306        288   318
 6†      smash            567    12.9    10.7        311    303      312        303   310
 11†     smash            442    13.4     8.7        324    270      293        277   296
 10†     smash            446    13.4     8.8        324    288      318        299   297




                                            19
