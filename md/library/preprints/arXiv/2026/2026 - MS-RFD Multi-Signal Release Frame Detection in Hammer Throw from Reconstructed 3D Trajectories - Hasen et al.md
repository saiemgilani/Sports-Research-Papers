<!-- source: library/preprints/arXiv/2026/2026 - MS-RFD Multi-Signal Release Frame Detection in Hammer Throw from Reconstructed 3D Trajectories - Hasen et al.pdf -->
<!-- item: https://arxiv.org/abs/2609.18260 -->
<!-- authors: Ahmed Endris Hasen; Nikolaos Passalis; Tomi Vanttinen; Jenni Raitoharju -->
<!-- machine conversion from the stored PDF via pdftotext, 2026-12-30; equations, tables and figures are NOT preserved - consult the PDF for those -->

# MS-RFD: Multi-Signal Release Frame Detection in Hammer Throw from Reconstructed 3D Trajectories

                                         MS-RFD: Multi-Signal Release Frame Detection in
                                         Hammer Throw from Reconstructed 3D Trajectories
                                                             Ahmed Endris Hasen1,* , Nikolaos Passalis2 , Tomi Vänttinen3 , Jenni Raitoharju1
                                                                  1
                                                                Faculty of Information Technology, University of Jyväskylä, Jyväskylä, Finland
                                                                 2
                                                                 Faculty of Sciences, Aristotle University of Thessaloniki, Thessaloniki, Greece
                                                                   3
                                                                     Finnish Institute of High Performance Sport KIHU, Jyväskylä, Finland
                                                                                  *
                                                                                    Corresponding author: ahmed.e.hasen@jyu.fi
                                                      Email: ahmed.e.hasen@jyu.fi, passalis@csd.auth.gr, tomi.vanttinen@kihu.fi, jenni.k.raitoharju@jyu.fi


                                            Abstract—Recent advances in artificial intelligence and com-        stereo triangulation to reconstruct 3D trajectories from video
arXiv:2609.18260v1 [cs.CV] 16 Sep 2026




                                         puter vision are reshaping sports performance analysis by en-          inputs. Despite the promising results, automatic release frame
                                         abling automated detection, tracking, and performance analysis.        identification remained a limiting component of the pipeline.
                                         In hammer throw, performance is strongly determined by the
                                         kinematic conditions at release, particularly release speed, release   However, identifying the release frame is a critical step for
                                         angle, and release height. However, identifying the release instant    estimating release parameters, extracting meaningful biome-
                                         from video typically requires manual frame-by-frame inspection,        chanical insights and enabling trajectory-based distance esti-
                                         which is subjective and cumbersome in real-world training              mation from videos.
                                         scenarios. In this paper, we present a fully automatic multi-             In our previous work [9], release frame identification was
                                         signal release frame detection (MS-RFD) method for hammer
                                         throw using reconstructed 3D hammer trajectories. The proposed         mainly performed manually through frame-by-frame video
                                         method integrates four complementary kinematic signals: speed          inspection, which is cumbersome and dependent on expert
                                         dynamics, angular velocity transition, radial distance relative to     judgment. This limits scalability and introduces subjectivity
                                         the rotation center, and post-release trajectory linearity. These      into performance analysis workflows. A simple automatic
                                         signals are fused to score and verify candidate release frames.        baseline was also included, where the release frame was
                                         MS-RFD is evaluated through the throwing-distance estimation
                                         error obtained from the release parameters estimated at the            estimated from a weighted combination of speed and angular
                                         detected frame. An ablation study analyzes the contribution            velocity computed from the reconstructed 3D trajectory. Al-
                                         of each signal and compares alternative candidate selection            though this provided an initial automatic solution, the accuracy
                                         strategies. The results show that speed dynamics and radial ex-        was limited. The method relied only on two local kinematic
                                         pansion provide the strongest signals for release frame detection,     cues and did not explicitly model the broader transition
                                         while angular velocity and post-release linearity provide smaller
                                         refinements.                                                           from rotational motion to ballistic flight. These limitations
                                            Index Terms—Hammer throw, release frame detection, sports           motivate the need for a more systematic and reliable automatic
                                         biomechanics, 3D trajectory analysis.                                  release frame detection method based on the reconstructed 3D
                                                                                                                trajectories.
                                                                I. I NTRODUCTION                                   In this paper, we focus on release frame detection and
                                            Recent advances in computer vision and artificial intel-            propose a multi-signal approach operating on reconstructed 3D
                                         ligence are rapidly transforming sports performance analy-             hammer trajectories. The proposed multi-signal release frame
                                         sis [1], enabling tasks such as player and ball detection [2],         detection (MS-RFD) method integrates multiple physics-
                                         tracking and trajectory based analysis [3], and action or event        informed temporal signals, including speed dynamics, radial
                                         detection [4]. In biomechanics-driven sports, such as hammer           distance variation relative to the rotational center, angular
                                         throw, performance analysis often depends on accurate esti-            velocity transition, and post-release trajectory linearity. These
                                         mation of release parameters, including release speed, release         signals are combined within a unified scoring framework and
                                         angle, and release height [5], [6]. These parameters define the        followed by biomechanical candidate validation and final-
                                         subsequent ballistic motion and strongly influence the final           frame selection. Unlike the previous method that relies on
                                         throwing distance [7]. Previous biomechanical studies have             limited signal rules, the proposed method uses multiple com-
                                         examined release conditions and the radius of curvature during         plementary cues to better detect the transition from rotational
                                         turns as important quantities in hammer throw analysis [7], [8].       motion to ballistic flight. The main contributions of this paper
                                            Video-based analysis provides a practical way to estimate           are as follows:
                                         release parameters and predict throwing distance, particularly            • We formulate hammer throw release frame identification
                                         in training environments where direct measurement may be                     from multi-view videos as an automatic release frame
                                         difficult. In our previous work [9], we introduced a video-                  detection problem based on the reconstructed 3D trajec-
                                         based hammer throw distance estimation and trajectory anal-                  tories.
                                         ysis pipeline that combines synchronized multi-view video,                • We propose MS-RFD, a multi-signal release frame de-
                                         DLT-based camera calibration, hammer-head detection, and                     tection method that combines speed dynamics, radial

    expansion, angular velocity transition, and post-release      expansion, and post-release linearity. The method evaluates
    trajectory linearity.                                         multiple candidate frames r within the search window R.
  • We conduct an ablation study to analyze the contribution         For each signal, unnormalized score gj (r) is first computed
    of individual signals and to compare alternative candidate    from the trajectory for each candidate frame r. The final signal
    selection strategies for release frame detection.             score ϕj (r) is then obtained by normalizing the signal values
  • We evaluate the proposed method using the biomechan-          within the search window:
    ical consistency of the release parameters and throw
    distance estimation accuracy.                                                      ϕj (r) = NR (gj (r)),

                        II. M ETHOD                               where NR (·) rescales the values in R to [0, 1]. Thus, larger
                                                                  ϕj (r) values indicate stronger release evidence.
A. Overview of the Proposed Method
                                                                     1) Speed Dynamics (ϕ1 ): Velocity is computed using finite
   The proposed method builds on the 3D trajectory recon-         differences. A central-difference is used to obtain a smoother
struction pipeline introduced in [9]. Given synchronized dual-    estimate:
view video, the hammer head is detected in each camera view,                           pi+1 − pi−1             1
                                                                                 vi =               , ∆t =         .         (1)
cameras are calibrated using Direct Linear Transformation                                   2∆t               ffps
(DLT), and the 3D hammer positions are reconstructed through
stereo triangulation and the resulting trajectory is smoothed     The speed magnitude is si = ∥vi ∥. Hammer speed typically
before release analysis to reduce noise and improve temporal      increases through the turns and reaches a high value near
consistency.                                                      release [10], [11], [12]. The speed-dynamics signal therefore
                                                                  captures positive increases in smoothed hammer speed near
   Let
                                                                  release while reducing sensitivity to short-term noise and
                     T = {p1 , p2 , . . . , pn }
                                                                  fluctuations in the reconstructed trajectory. The speed signal is
denote the reconstructed 3D hammer trajectory, where pi =         defined from the positive temporal increase of the smoothed
(xi , yi , zi ) ∈ R3 represents the estimated hammer position     speed:
at frame i. The objective is to estimate the release frame                             
                                                                                           ds̃r
                                                                                                
r∗ , corresponding to the transition from rotational motion to          g1 (r) = max 0,           ,     ϕ1 (r) = NR (g1 (r)),
                                                                                            dt
ballistic flight. This release-frame detection problem can be
written generally as                                              where s̃r is the smoothed speed at candidate frame r.
                           r∗ = F (T ),                             2) Angular Transition (ϕ2 ): The transition from rotational
                                                                  to more linear motion can also be characterized through
where F is an automatic release-detection function that maps      changes in the direction of velocity. The angular change
the reconstructed trajectory to a release-frame index.            between consecutive velocity vectors is
   Fig. 1 illustrates the proposed MS-RFD framework. In this                                                 
work, F is implemented through three main stages: candi-                                          vi−1 · vi
                                                                                   θi = arccos                              (2)
date search-window selection, multi-signal release scoring,                                      ∥vi−1 ∥∥vi ∥
and candidate validation/selection. The method first selects a
candidate search window R from the final rotational phase of         During rotation, the velocity direction changes rapidly.
the trajectory. Since release is expected to occur during the     After release, the horizontal trajectory becomes more linear,
last complete rotational cycle, this window is estimated from     and directional change decreases. This signal evaluates the
the radial-distance behavior of the reconstructed trajectory      transition comparing angular behavior before and after each
and placed around the final circular-motion region. Candidate     candidate frame:
frames inside R are then evaluated using four normalized            g2 (r) = max 0, θ̄rpre − θ̄rpost ,
                                                                                                    
                                                                                                          ϕ2 (r) = NR (g2 (r)),
kinematic signals: speed dynamics, angular transition, radial
expansion, and post-release linearity. These signals are fused    where θ̄rpre and θ̄rpost denote the mean angular change before
into a multi-signal release score S(r), which is used to rank     and after r, respectively.
candidate frames within the search window as described in            3) Radial Distance Expansion (ϕ3 ): During the turns,
Section II-B. Candidate frames are then validated using biome-    the hammer follows an approximately circular path in the
chanical release-parameter constraints, and the final release     horizontal plane. The rotation center c is estimated from stable
frame is selected from the validated candidate set using one      mid-trajectory points in the horizontal xy plane using a robust
of the selection strategies described in Section II-C.            RANSAC [13] based approximation. The radial distance is
                                                                  defined as
B. Multi-Signal Release Scoring
                                                                                           ρi = ∥pxy
                                                                                                   i − c∥,                     (3)
   The release event is characterized by a transition from
circular motion to ballistic motion. To capture this, four        where pxyi   = (xi , yi ) denotes the horizontal projection. At
complementary kinematic cues are extracted from the recon-        release, the hammer departs from the circular path, resulting
structed trajectory: speed dynamics, angular transition, radial   in sustained radial expansion. The radial-expansion signal

        Fig. 1. Overview of the proposed MS-RFD framework for automatic release-frame detection from reconstructed 3D hammer trajectories.



measures positive consistent outward radial progression over              respectively. The weights were empirically selected based
a future window:                                                          on the relevance of each cue and analyzed through ablation
                                                                          experiments.
   g3 (r) = max (0, ρr+L − ρr ) ,          ϕ3 (r) = NR (g3 (r)),
                                                                          C. Candidate Selection and Validation
where L is the future window length.
                                                                             After using the multi-signal score S(r) to rank candidate
   4) Post-Release Linearity (ϕ4 ): After release, the hammer
                                                                          frames within the search window R, the frames with the
follows projectile motion, and its trajectory becomes locally
                                                                          highest release scores are retained as candidate release frames
linear over a short interval. For each candidate frame r, a line
                                                                          and are filtered using biomechanical constraints. To ensure
is fitted to a short future segment of the 3D trajectory from
                                                                          biomechanical consistency and to reduce false detections,
r to r + L, and linearity is evaluated using a coefficient of
                                                                          candidate frames are retained only if their estimated release
determination:
                            Pr+L                                          speed, release angle, and release height fall within realistic
                                   ∥qk − q̂k ∥2                           hammer throw ranges:
                 Rr2 = 1 − Pk=rr+L
                                                ,            (4)
                                              2
                               k=r ∥qk − q̄∥                                        (smin ≤ sr ≤ smax ) ∧ (αmin ≤ αr ≤ αmax )
                                                                                                                                             (6)
where k indexes the frames in the future segment, qk denotes                                                 ∧ (hmin ≤ hr ≤ hmax ),
the 3D trajectory point at frame k, q̂k is its projection
                                                                          where sr , αr , and hr denote release speed, angle, and height
onto the fitted 3D line, and q̄ is the segment mean. Higher
                                                                          at candidate frame r, respectively. The parameter bounds are
values of Rr2 indicate stronger linearity and therefore stronger
                                                                          chosen according to plausible hammer throw release condi-
consistency with post-release ballistic motion. The linearity
                                                                          tions reported in biomechanics literature [14], [15], [5]. If no
signal is defined as
                                                                          valid candidate remains, the search window is expanded and
            g4 (r) = Rr2 ,       ϕ4 (r) = NR (g4 (r)).                    the validation step is repeated. Let C ⊆ R denote the validated
                                                                          candidate-frame set. Thus, frames in C are selected based
   5) Score Fusion: The multi-signal release score for each               on the multi-signal score S(r) and satisfy the biomechanical
candidate frame is computed by combining the normalized                   plausibility constraints. The final release estimate is then
signals:                                                                  obtained from C using one of the selection strategies described
                     4              4
                    X             X                                       below.
             S(r) =    wj ϕj (r),      wj = 1,          (5)
                                                                             1) Weighted Mean Aggregation (S1): Each candidate frame
                       j=1                j=1
                                                                          r ∈ C is assigned a weight λr based on its speed proximity
where S(r) is the fused release score for candidate frame r and           to the robust candidate speed center µs :
wj is the weight for signal score ϕj (r). The fused score S(r)
                                                                                                           (sr − µs )2
                                                                                                                      
is used to rank candidate frames within the search window                                   λr = exp −                   .              (7)
R, with higher values indicating stronger release likelihood.                                                  2σs2
The weights are specified as w1 = 0.40, w2 = 0.20,                        where sr denotes the speed at candidate frame r, while µs and
w3 = 0.30, and w4 = 0.10, corresponding to speed dynamics,                σs are computed from the speeds of the validated candidates in
angular transition, radial expansion, and post-release linearity,         C. The weighted mean frame is first computed, and then final

release frame is selected as the validated candidate closest to                              TABLE I
this weighted mean:                                                  P ERFORMANCE COMPARISON ACROSS SIGNAL CONFIGURATIONS AND
                                  P                                               CANDIDATE SELECTION STRATEGIES .

                ∗                         λu u
               r = arg min r − Pu∈C            ,                        Conf.   Strategy   MAE (m)     MedAE (m)     MAPE (%)
                         r∈C          u∈C λu                            C1      S1          5.16          4.47         7.31
                                                                        C1      S2          5.19          4.45         7.34
  2) Representative      Frame    Selection     (S2): The               C1      S3          5.13          4.44         7.26
representative-frame strategy selects the candidate whose               C2      S1          5.11          4.41         7.24
speed is closest to the median candidate speed:                         C2      S2          5.13          4.44         7.27
                                                                        C2      S3          4.72          4.34         6.69
            r∗ = arg min |sr − median({si }i∈C )|            (8)        C3      S1          4.49          4.00         6.37
                    r∈C                                                 C3      S2          4.39          4.42         6.21
                                                                        C3      S3          4.73          3.75         6.70
This approach selects a physically existing frame while reduc-          C4      S1          4.37          4.06         6.19
ing sensitivity to extreme candidate values.                            C4      S2          4.38          4.42         6.20
  3) Multi-Criteria Selection (S3): The multi-criteria strategy         C4      S3          4.71          3.75         6.67
evaluates each validated candidate using release speed, release
angle, and release height. Let k ∈ {s, α, h} index these release                                   N
parameters, with ps,r = sr , pα,r = αr , and ph,r = hr . The                                 100 X dpred
                                                                                                    n − dn
                                                                                                            GT
                                                                                  MAPE =                 GT
                                                                                                               ,                (12)
multi-criteria score M (r) for candidate frame r is defined as:                               N n=1    dn

                                       (pk,r − p̃k )2
                                                     
                     X                                             where n indexes the evaluated throws, and N is the total
         M (r) =            βk exp −                    ,    (9)
                                            2σk2                   number of throws.
                 k∈{s,α,h}
                                                                      In addition, we perform a comprehensive ablation analysis
where p̃k is the median of parameter k across the validated        to assess the contribution of each signal using the following
candidates, σk is the corresponding scale estimate, and βk         signal combinations: C1 = ϕ1 , C2 = C1 + ϕ2 , C3 = C2 + ϕ3 ,
controls its relative importance. In this work, the weights        and C4 = C3 + ϕ4 . Three candidate selection strategies S1-S3
for speed, angle, and height are set to 0.50, 0.30, and 0.20,      were evaluated for each configuration. This enables a deeper
respectively. The final release frame is then selected as the      understanding of which cues are most informative for practical
validated candidate with the highest multi-criteria score:         automatic release frame detection and how they influence the
                     r∗ = arg max M (r).                           overall system performance.
                                 r∈C

       III. E XPERIMENTS AND R ESULTS A NALYSIS                    B. Overall Performance Analysis
A. Dataset and Experimental Setup                                     The quantitative results for different variants of the proposed
                                                                   MS-RFD framework are summarized in Table I. The best
   The experimental evaluation was conducted with the same
                                                                   result is obtained by the full MS-RFD configuration using
dataset used in [9], which was collected by the Finnish
                                                                   weighted aggregation (C4-S1), which achieves an MAE of
Institute of High Performance Sport (KIHU) between 2017
                                                                   4.37 m, a MedAE of 4.06 m, and a MAPE of 6.19%. The
and 2024. The recordings were captured using a dual-camera
                                                                   representative-frame based selection strategy under the same
setup (side and back views) at frame rates of 240 fps and 180
                                                                   full configuration (C4-S2) gives nearly the same performance,
fps with a resolution of 1920 × 1080. The reconstructed 3D
                                                                   with an MAE of 4.38 m and a MAPE of 6.20%. The ablation
trajectories used in this work are obtained using the pipeline
                                                                   study shows a clear improvement as additional release cues
introduced in [9].
                                                                   are introduced. The speed-only configuration C1 provides a
   The proposed release frame detection method is evaluated
                                                                   strong initial baseline, and adding angular transition informa-
through the performance and biomechanical consistency of
                                                                   tion in C2 improves the candidate ranking by incorporating
release parameters and distance estimation accuracy. Specif-
                                                                   directional-change evidence. A more substantial improvement
ically, each detected release frame is used to estimate the
                                                                   is observed, when radial expansion is introduced in C3,
release parameters, including: release speed (m/s), release
                                                                   indicating that outward motion is a particularly important cue
angle (degrees), and release height (m). These parameters
                                                                   for separating true release from continued rotation. The final
are then used to compute the predicted throw distance using
                                                                   C4 configuration adds post-release linearity as an additional
a physics-based trajectory model used in [9]. The predicted
                                                                   consistency cue. Although the gain from C3 to C4 is smaller,
distance dpred
           n    is compared against the ground-truth measured
                                                                   this cue improves the physical interpretation of the selected
distance dGT
           n   to compute the error. The evaluation metrics we
                                                                   release frame by favoring candidates followed by a locally
used are mean absolute error (MAE), median absolute error
                                                                   linear trajectory segment.
(MedAE), and mean absolute percentage error (MAPE):
                                                                      Fig. 2 illustrates the MAE comparison across the four signal
                             N
                          1 X pred                                 configurations and shows the overall reduction in error from
                MAE =          d   − dGT
                                      n ,                  (10)    the speed-only setting toward the full C4 configuration. The
                          N n=1 n
                                                                   figure also shows a comparison against the previous manual
             MedAE = median dpred GT
                                               
                             n − dn                ,       (11)    and automatic baselines from [9]. Compared with the previous

Fig. 2. Mean absolute error (MAE) comparison across the four signal
configurations and three candidate selection strategies. The bars represent the
average error for each strategy, while the vertical error bars indicate the per-
throw error variability. The dashed and dotted horizontal lines show the MAE
of the previous manual and automatic baselines, respectively.




                                                                                   Fig. 4. Reconstructed 3D hammer trajectory showing the estimated release
                                                                                   point corresponding to the detected release frame.



                                                                                   reconstructed trajectory contains a clear rotational-to-ballistic
                                                                                   transition. The largest remaining errors occur for IDs 31, 25,
                                                                                   24, 21, and 11. These throws dominate the MAE and suggest
                                                                                   that the main limitation is not the average behavior of the
                                                                                   detector, but a small number of difficult trajectories where
                                                                                   the release transition is either noisy, temporally ambiguous, or
Fig. 3. Distribution of absolute distance errors for the manual baseline,          affected by reconstruction uncertainty.
previous automatic baseline, and the three C4 selection techniques. The               The comparison against the manual baseline is also in-
boxplots show the median, interquartile range, mean, and outliers.                 formative. The proposed method does not yet match manual
                                                                                   selection, but it closes a large part of the gap between previous
automatic baseline, which obtains an MAE of 7.46 m, C4-                            automatic release detection and manual method.
S1 reduces the error by approximately 41.4%. The manual                            D. Qualitative Analysis
baseline still provides the lowest error, as expected, but the
proposed method closes a substantial part of the gap between                          Fig. 4 shows an example of a reconstructed 3D hammer
manual release frame selection and automatic detection.                            trajectory and the estimated release point corresponding to the
                                                                                   detected release frame, highlighting the transition from rota-
C. Per-Throw Error Analysis                                                        tional motion to linearity using our MS-RFD method, where
   Table II presents the detailed per-throw predictions for the                    speed, angular change, radial expansion, and future trajectory
full C4 configuration, together with the manual and automatic                      linearity are combined to identify a physically plausible release
baselines. The manual baseline achieves the lowest MAE of                          frame.
2.95 m, which is expected because it benefits from human
interpretation of the release event. Among automatic methods,                                               IV. C ONCLUSION
the proposed C4 variants substantially outperform the previous                        This paper presented MS-RFD, a multi-signal framework
automatic baseline. The automatic baseline obtains an MAE                          for automatic release-frame detection in hammer throw using
of 7.46 m, while C4-S1 and C4-S2 reduce the automatic error                        reconstructed trajectories. The method combines speed dy-
to approximately 4.38 m. Fig. 3 shows the distribution of                          namics, angular transition, radial expansion, and post-release
absolute errors for the manual baseline, previous automatic                        linearity to identify physically plausible release frames. The
baseline, and C4, highlighting that C4 reduces the error spread                    results show that explicitly modeling hammer-throw mechan-
compared with the previous automatic method.                                       ics improves automatic release detection. The ablation re-
   Several throws are estimated with high accuracy. For ex-                        sults further show that each signal contributes complementary
ample, IDs 12, 13, 22, 33, 36, and 37 achieve low errors.                          information, with the strongest performance obtained when
These cases indicate that MS-RFD is effective when the                             all cues are combined. The full C4 configuration achieved

                                                              TABLE II
   P ER - THROW COMPARISON OF PREDICTED THROWING DISTANCES AND ABSOLUTE ERRORS FOR THE M ANUAL BASELINE , PREVIOUS AUTOMATIC
                                        BASELINE , AND THE PROPOSED C4 SELECTION STRATEGIES .

                                       Manual Ref.          Automatic Ref.            C4-S1                C4-S2                C4-S3
                  ID         GT
                                      Pred. Error           Pred.   Error         Pred. Error          Pred.   Error        Pred. Error
                  11        70.26     73.22   2.96          72.38    2.12         77.10    6.84        76.70    6.44        76.70    6.44
                  12        73.51     74.49   0.98          76.79    3.28         72.85    0.66        74.52    1.01        71.39    2.12
                  13        68.25     69.87   1.62          82.22   13.97         69.14    0.89        69.89    1.64        68.93    0.68
                  21        70.19     79.66   9.47          87.89   17.70         79.27    9.08        79.75    9.56        74.53    4.34
                  22        70.68     69.51   1.17          62.08    8.60         71.43    0.75        75.10    4.42        67.22    3.46
                  23        71.03     71.34   0.31          73.21    2.18         66.97    4.06        74.27    3.24        62.21    8.82
                  24        69.89     66.18   3.71          74.64    4.75         77.19    7.30        78.08    8.19        75.97    6.08
                  25        70.36     60.12  10.24          45.62   24.74         61.57    8.79        64.17    6.19        56.05   14.31
                  26        71.07     73.30   2.23          65.83    5.24         75.67    4.60        76.25    5.18        76.01    4.94
                  27        72.76     73.09   0.33          79.63    6.87         78.94    6.18        79.64    6.88        78.33    5.57
                  31        70.07     75.09   5.02          77.72    7.65         81.17   11.10        80.78   10.71        79.70    9.63
                  32        70.17     70.37   0.20          58.48   11.69         73.50    3.33        73.67    3.50        73.74    3.57
                  33        72.56     68.49   4.07          81.06    8.50         73.61    1.05        72.19    0.37        72.19    0.37
                  34        71.32     70.05   1.27          74.29    2.97         68.63    2.69        70.06    1.26        70.06    1.26
                  35        73.82     73.43   0.39          69.48    4.34         78.16    4.34        78.80    4.98        77.57    3.75
                  36        65.28     68.70   3.42          71.16    5.88         64.83    0.45        66.12    0.84        63.66    1.62
                  37        69.36     66.68   2.68          83.22   13.86         67.09    2.27        69.26    0.10        66.19    3.17
                 MAE          –         –     2.95            –      7.46           –     4.37           –      4.38          –     4.71


the best automatic performance, reducing MAE from 7.46m                            [5] G. M. Castaldi, R. Borzuola, V. Camomilla, E. Bergamini, G. Vannozzi,
for the previous automatic baseline to 4.37 m. Although the                            and A. Macaluso, “Biomechanics of the hammer throw: narrative
                                                                                       review,” Frontiers in Sports and Active Living, vol. 4, p. 853536, 2022.
proposed method does not yet match manual release-frame                            [6] Y. Ding, W. Liu, and J. Li, “A kinematic analysis of the hammer
selection, it substantially closes the gap between previous                            throw technique in elite female athletes: a comparative study between
automatic detection and human-guided analysis. The current                             chinese and international competitors,” Frontiers in Physiology, vol. 16,
                                                                                       p. 1590350, 2025.
study has some limitations. First, MS-RFD depends on the                           [7] J. Dapena, M. Gutiérrez-Dávila, V. M. Soto, and F. J. Rojas, “Prediction
quality of the reconstructed 3D trajectory, so errors from                             of distance in hammer throwing,” Journal of Sports Sciences, vol. 21,
detection, calibration, triangulation, or smoothing can affect                         no. 1, pp. 21–28, 2003.
                                                                                   [8] K. Murofushi, S. Sakurai, K. Umegaki, and K. Kobayashi, “Development
the trajectory near release and influence the estimated release                        of a system to measure radius of curvature and speed of hammer head
parameters and predicted distance. In addition, the method                             during turns in hammer throw,” International Journal of Sport and
uses fixed fusion weights and temporal windows, which were                             Health Science, vol. 3, pp. 116–128, 2005.
                                                                                   [9] A. E. Hasen, N. Passalis, T. Vanttinen, and J. Raitoharju, “Hammer throw
kept constant across experiments rather than optimized for                             distance estimation using deep learning and physics-based modeling,”
individual athletes or recording setups. Furthermore, the eval-                        Expert Systems with Applications, p. 132022, 2026.
uation is mainly based on downstream throwing-distance error                      [10] K. Murofushi, S. Sakurai, K. Umegaki, and J. Takamatsu, “Hammer
                                                                                       acceleration due to thrower and hammer movement patterns,” Sports
rather than direct frame-level release annotations.                                    biomechanics, vol. 6, no. 3, pp. 301–314, 2007.
                                                                                  [11] M. Bandou, S. Tanabe, and A. Ito, “Relationship between hammer throw
                        ACKNOWLEDGMENT                                                 performance and hammer head velocity,” Japan J. Phys. Educ. Hlth.
                                                                                       Sport Sci, vol. 46, pp. 505–514, 2006.
  This work was part of Finland’s Ministry of Education                           [12] S. M. Brice, K. F. Ness, and D. Rosemond, “An analysis of the
and Culture’s Doctoral Education Pilot under Decision No.                              relationship between the linear hammer speed and the thrower applied
VN/3137/2024-OKM-6 (The Finnish Doctoral Program Net-                                  forces during the hammer throw for male and female throwers,” Sports
                                                                                       biomechanics, vol. 10, no. 3, pp. 174–184, 2011.
work in Artificial Intelligence, AI-DOC).                                         [13] M. A. Fischler and R. C. Bolles, “Random sample consensus: a paradigm
                                                                                       for model fitting with applications to image analysis and automated
                             R EFERENCES                                               cartography,” Communications of the ACM, vol. 24, no. 6, pp. 381–395,
[1] B. T. Naik, M. F. Hashmi, and N. D. Bokde, “A comprehensive review                 1981.
    of computer vision in sports: Open issues, future trends and research         [14] R. Pavlović, “Biomechanical analysis hammer throw: The influence of
    directions,” Applied Sciences, vol. 12, no. 9, p. 4429, 2022.                      kinematic parameters on the results of finalists world championships,”
[2] M. Burić, M. Pobar, and M. Ivašić-Kos, “Adapting yolo network for ball           American Journal of Sports Science and Medicine, vol. 8, no. 2, pp.
    and player detection,” in Proceedings of the 8th International Conference          36–46, 2020.
    on Pattern Recognition Applications and Methods, vol. 1, 2019, pp. 845–       [15] R. Isele and E. Nixdorf, “Biomechanical analysis of the hammer throw
    851.                                                                               at the 2009 iaaf world championships in athletics,” New Studies in
[3] L. Torres-Ronda, E. Beanland, S. Whitehead, A. Sweeting, and J. Clubb,             Athletics, vol. 25, no. 3/4, pp. 37–60, 2010.
    “Tracking systems in team sports: a narrative review of applications of
    the data and sport specific analysis,” Sports medicine-open, vol. 8, no. 1,
    p. 15, 2022.
[4] H. Xu, A. A. Baniya, S. Well, M. R. Bouadjenek, R. Dazeley, and
    S. Aryal, “Deep learning for sports video event detection: Tasks,
    datasets, methods, and challenges,” arXiv preprint arXiv:2505.03991,
    2025.

