<!-- source: library/preprints/arXiv/2026/2026 - VideoRun2D Demo Markerless Body Tracking for Biomechanical Analysis of Running - Gomez et al.pdf -->
<!-- item: https://arxiv.org/abs/2608.19480 -->
<!-- authors: Luis F. Gomez, Julian Fierrez, Roberto Daza, Ruben Tolosana, Aythami Morales, Gonzalo Garrido, Javier Rueda, Enrique Navarro -->
<!-- machine conversion from the stored PDF via pdftotext, 2026-12-29; equations, tables and figures are NOT preserved - consult the PDF for those -->

# VideoRun2D Demo: Markerless Body Tracking for Biomechanical Analysis of Running

                                               VideoRun2D Demo: Markerless Body Tracking
                                                  for Biomechanical Analysis of Running
                                                         Luis F. Gomez∗ , Julian Fierrez∗ , Roberto Daza∗ , Ruben Tolosana∗ , Aythami Morales∗ ,
                                                                          Gonzalo Garrido† , Javier Rueda† , Enrique Navarro†
                                                                         ∗ BiometricsAI, Universidad Autonoma de Madrid (UAM), Spain
                                                                      † Biomechanics Lab, Universidad Politecnica de Madrid (UPM), Spain

                                                                        julian.fierrez@uam.es, enrique.navarro@upm.es
arXiv:2608.19480v1 [cs.CV] 19 Aug 2026




                                            Abstract—Human pose estimation has advanced significantly            As a more accessible alternative, smartphone applications
                                         due to the development of deep learning models, increased            have also been proposed for sprint analysis. However, these
                                         data availability, and improved computing resources. These           tools generally do not provide detailed joint kinematics, which
                                         developments have led to highly accurate body tracking systems
                                         with direct applications in sports analysis and performance          limits their biomechanical utility [13]. Markerless motion
                                         evaluation. The VideoRun2D Demo performs a biomechanical             capture has emerged as another promising alternative, lever-
                                         analysis during sprints using different human pose estimators.       aging deep learning-based estimators to track motion directly
                                         The proposed framework was evaluated using human pose                from video. These systems offer a balance between cost
                                         trackers and expert manual annotations. The tested framework         and analytical capability, making them attractive for sports
                                         uses 314 sprints from 44 professional runners, focusing on two
                                         key joint angles in sprint biomechanics: 1) hip flexion/extension    applications. However, they still face challenges related to
                                         and 2) knee flexion/extension. The framework also includes a         computational cost, the need for human supervision, and
                                         post-processing module for outlier detection. The tested results     limited biomechanical accuracy [4], [14].
                                         demonstrate that the average root-mean-square errors range              In the VideoRun2D Demo, we analyze sprint mechanics
                                         from 11.46° to 5.83° for the best trackers. When integrated with
                                         the post-processing modules, these errors can be reduced to 9.87°
                                                                                                              using markerless motion capture and assess the potential of
                                         and 5.30°, respectively. The VideoRun2D Demo findings suggest        the application of deep learning-based to enhance biome-
                                         that human pose-tracking approaches can be valuable resources        chanical analysis. VideoRun2D Demo evaluates state-of-the-
                                         for the biomechanical analysis of running.                           art 2D pose estimation frameworks for sprint biomechanics,
                                                                                                              incorporating advanced signal post-processing techniques to
                                                               I. I NTRODUCTION                               improve kinematic accuracy. The main contributions of this
                                                                                                              work are as follows.
                                            Human tracking technologies have advanced rapidly, driven
                                         by advances in machine learning and sensor fusion, creating            • We present VideoRun2D Demo, a low-cost, non-invasive
                                         new opportunities for motion analysis [1]. In sports science,            alternative for the biomechanical analysis of runners,
                                         these advances enable for a more accurate evaluation of                  based on previous developments [15].
                                                                                                                • We evaluated five approaches to human pose estima-
                                         athletic performance, support injury prevention, and facilitate
                                         personalized training strategies. Tracking technologies also             tion against manually annotated ground truth to quantify
                                         provide real-time feedback, helping athletes and coaches refine          biomechanical errors across configurations.
                                                                                                                • We develop a fusion-tracking strategy that combines
                                         technique and improve performance during training.
                                                                                                                  multiple trackers to enhance spatial robustness.
                                            Sprinting plays a crucial role in numerous sports and is a
                                                                                                                • We introduce an interactive web platform as a demon-
                                         key factor in athletic performance [2]. Therefore, it is essential
                                                                                                                  strator.1 This platform introduces multiple trackers and
                                         to understand sprint mechanics to improve performance and
                                                                                                                  supports different biomechanical analyzes for sprinters.
                                         prevent injuries. Historically, movement evaluation has relied
                                         on expert visual evaluation, which is inherently subjective and         These contributions aim to enable cost-effective and acces-
                                         depends on the expertise of the evaluator [3], [4]. To overcome      sible sprint analysis pipelines, with potential impact on profes-
                                         these limitations, manual annotation was introduced to provide       sional sports performance and beyond, e.g. realistic computer
                                         objective metrics for the analysis of timing parameters and          animation [16], biometric identification and re-identification
                                         joint kinematics [5], [6].                                           [17] at a distance [18] based on gait information as a soft
                                            Technological progress has also enabled automated motion          biometric [19] complementing other traditional biometrics that
                                         analysis tools. Among these, marker-based systems provide            may not be fully discriminative in some scenarios like foren-
                                         high accuracy, but require controlled settings, specialized staff,   sics [20] and surveillance [21], [22], and e-health applications
                                         and costly equipment [4], [7], [8]. Inertial Measurement Units,      [23], [24] based on gait information [25], [26].
                                         on the contrary, present limitations such as sensor drift and
                                         questionable accuracy in joint-angle estimation [9]–[12].              1 https://videorun2d.com/

                    Fig. 1. Block diagram of the VideoRun2D system. The system has five modules that estimate joint angles.



A. Related Work                                                          nearest person in the scene. After detection, a squared crop is
   The use of markerless systems for sprint biomechanics has             used, reducing the input image from 1920×1080 to 300×300.
                                                                            2) Tracking: We evaluated five 2D human pose estimators
recently attracted increasing attention. Early attempts, e.g.,
                                                                         to track the shoulder, elbow, hand, hip, knee, and ankle
using Kinect, showed promise, but suffered limited accuracy
                                                                         joints on both sides of the body. The models evaluated are
in joint-angle estimation, particularly in low-light conditions
                                                                         ViTPose-B, ViTPose-L [36], RTMPose-M, and two versions
and certain clothing [8], [27], [28].
                                                                         of RTMPose-L [37].
   More recently, advances in pose estimation have enabled
                                                                            • ViTPose, proposed by Xu et al. in [36], uses Vision
the tracking of anatomical keypoints directly from video using
deep networks [4], [8], [9]. Although these methods perform                    Transformers (ViTs) for human pose estimation instead
well in visual tracking, their biomechanical validity remains                  of conventional convolutional backbones. In this study,
under discussion due to errors in joint-angle estimation.                      ViTPose-B and ViTPose-L correspond to the ViT-Base
   Previous studies have mainly focused on keypoint detection                  and ViT-Large variants, with 86M and 307M parameters,
accuracy or joint-angle estimation under controlled conditions.                respectively.
                                                                            • RTMPose, proposed in [37] and implemented through
In 2022, [29] and [30] evaluated 4 pose estimation mod-
els in sports activities, but only assessed keypoint detection                 OpenMMLab’s MMPose [38], is based on a hybrid CNN-
performance, reporting precisions between 70% and 80%. In                      transformer backbone. In this work, we use RTMPose-M
2024, [4] evaluated the angles of the hip, knee, and ankle                     and RTMPose-L with an input size of 256 × 192, and
joint using a multi-camera markerless setup and reported errors                RTMPose-L with an input size of 384 × 288.
below 5° relative to a marker system. Similarly, [31] found                 3) Tracking post-processing: After pose trackers, three
93% agreement between OpenPose [32] and an IMU system.                   types of error were identified in knee and ankle joints due to
   Last year, [33] compared visual tracking models to perform            occlusions and sagittal-plane ambiguities: 1) missing points,
biomechanics, including joint pose estimators and point-based            2) confusion between the left and right and 3) misallocation
tracking. Joint-based models achieved RMSEs between 11.4°                of body-points.
and 4.4°, which were reduced to 7.0° and 3.9° after post-                   To correct left-right confusion, the tracked trajectories xj (t)
processing, highlighting the importance of refinement tech-              and yj (t) are smoothed using SVR, producing x    ej (t) and yej (t).
niques for biomechanical applications.                                   The error curve is computed as em,j (t) = |mj (t) − m      e j (t)|2,
   Despite this progress, angular errors above 5° still limit            where mj (t) denotes either coordinate trajectory. Outliers are
clinical interpretability [34], [35]. Moreover, only a limited           defined as samples that satisfy em,j (t) > 3σe , where σe is
number of studies have examined whether pose estimation                  the standard deviation of the error distribution. Each outlier
models provide sufficient precision for sprint joint kinematic           is first corrected by swapping the left and right assignments;
analysis. The present study addresses this gap by systemati-             otherwise, it is replaced by the smoothed SVR estimate
cally investigating the biomechanical validity of different pose         mj (tout ) = me j (tout ).
estimation frameworks in sprint-specific scenarios.                         Figure 2 shows a tracking result before and after the
                                                                         proposed post-processing for the angle of the left knee of the
                 II. V IDEO RUN 2D: S YSTEM                              thirteen steps of a given sprinter.
                                                                            4) Biomechanical features generation: The estimated an-
  VideoRun2D performs markerless body tracking and esti-                 gles included the hip angle, defined as the angle between the
mates joint angles during a sprint (see Figure 1).                       trunk and the thigh, and the knee angle, defined as the angle
                                                                         between the thigh and the shank. For each sprint, the running
A. VideoRun2D: Modules                                                   gait cycles are time-normalized, starting at 0% (initial foot
   1) Video pre-processing: Our pre-processing module com-               strike) and finishing at 100% (next foot strike). Figure 2 shows
prises a multiple-person detector, with a primary focus on the           the evolution of the knee angle over time for 13 strides.

                                                                                                               TABLE II
                                                                                   RMSE VALUES OBTAINED BY AVERAGING THE POSE ESTIMATES ACROSS
                                                                                  TRACKERS . A BBREVIATIONS : VL = V I TP OSE -L, RM = RTMP OSE -M, RL
                                                                                      = RTMP OSE -L, AND RL∗ = RTMP OSE -L∗ (384 × 288 INPUT ).
                                                                                        B OLDFACE INDICATES THE BEST RESULT IN EACH COLUMN .

                                                                                                                Hip angle [°]   Knee angle [°]
                                                                                   Trackers                                                      Mean [°]
                                                                                                                Right   Left    Right    Left
                                                                                   VL + RM + RL + RL∗           6.77    9.23    5.24    6.31       6.89
                                                                                   VL + RM + RL                 6.75    9.24    5.28    6.37       6.91
                                                                                   VL + RM + RL∗                6.76    9.17    5.29    6.29       6.88
                                                                                   VL + RL + RL∗                6.87    9.36    5.27    6.32       6.96
                                                                                   RM + RL + RL∗                6.77    9.29    5.24    6.33       6.91
                                                                                   VL + RM                      6.73    9.18    5.39    6.39       6.92
                                                                                   VL + RL                      6.88    9.44    5.35    6.43       7.03
                                                                                   VL + RL∗                     6.91    9.36    5.37    6.32       6.99
                                                                                   RM + RL                      6.73    9.34    5.26    6.44       6.94
                                                                                   RM + RL∗                     6.75    9.27    5.27    6.33       6.90
                                                                                   RL + RL∗                     6.92    9.52    5.26    6.36       7.01



                                                                                    IV. V IDEO RUN 2D: M ULTIMODAL TRACKING RESULTS
                                                                                     We now experiment with a late-fusion strategy [39] in which
                                                                                  joint point predictions from the four best trackers are averaged
                                                                                  to produce a final joint position.
                                                                                     Table II shows the combination of trackers and shows a
                                                                                  reduction in the RMSE for the different angles proposed.
                                                                                  The combination of ViTPose-L, RTMPose-M, and RTMPose-
                                                                                  L* produces the best average performance in predicting joint
                                                                                  angles, with an RMSE of 6.88°, a decrease from the 6.99°
                                                                                  initially obtained for the RTMPose-M tracker.
Fig. 2. Graphical example of the correction of the left knee angle in all the        Specific angles, such as the right hip, do not show im-
thirteen strides from the sprinter two, both before (on the left) and after (on
the right) post-processing                                                        provement when the trackers are combined, presenting good
                                                                                  performance in a monomodal approach. On the other hand,
                           TABLE I
                                                                                  the angle of the left knee shows an improvement, decreasing
   RMSE VALUES FOR ALL EVALUATED TRACKERS (S ECTION II-A2).                       by 0.10° RMSE; the right knee shows an improvement,
     B OLDFACE INDICATES THE BEST RESULT IN EACH COLUMN .                         decreasing by 0.12° RMSE, and the angle of the left hip
                                                                                  exhibits the greatest improvement, decreasing from 9.36° to
                      Hip angle [°]        Knee angle [°]
  Tracker                                                        Mean [°]         9.17° RMSE. This new model combination improves on the
                      Right   Left         Right    Left
  ViTPose-B           7.39    9.74         7.94    6.79             7.96          previous ones in the literature. This improvement is attributed
  ViTPose-L           7.00    9.53         5.75    6.54             7.21          to the increased number of samples used, which enables a
  RTMPose-M           6.67    9.36         5.37    6.55             6.99          better generalization of the running problem from the sagittal
  RTMPose-L           6.94    9.75         5.30    6.60             7.15          plane by using more challenging scenarios and a new robust
  RTMPose-L∗          7.01    9.73         5.36    6.39             7.12          set of trackers.

                                                                                                V. V IDEO RUN 2D: D EMONSTRATOR
  III. V IDEO RUN 2D: M ONOMODAL TRACKING RESULTS
                                                                                     The main objective of this work is to promote our plat-
   Our first experiment presents the performance of the Vide-                     form, where we make VideoRun2D Demo available to users.2
oRun2D system presented in Section II. Table I presents the                       VideoRun2D Demo allows users to analyze video sprints
results obtained for the angles of the hip and knee when                          with five different trackers, including ViTPose-B, ViTPose-
we compared the trackers with the expert manual labeling,                         L [36], RTMPose-M, and two versions of RTMPose-L [37].
showing the mean RMSE values for the best angle of 5.30°                          In addition, users can generate biomechanical analyzes of
for RTMPose-L. The results indicate that the RTMPose models                       joint points and estimated angles. This platform opens new
are the most robust against errors examined in Section II-A3.                     opportunities for research in the sports community.
   Our top three models are RTMPose-L, RTMPose-L*, and                               Figure 3 shows the flow of the platform. Initially, the
RTMPose-M, achieving RMSE values of 7.15°, 7.12°, and                             user must upload a sprint video. The user can aggregate the
6.99°, respectively. RTMPose-M was the model that performed                       timestamps at which the sprinter appears. Then, the selected
the best in our experiments. These results demonstrate the                        trackers infer the video and obtain the different time signals
utility VideoRun2D Demo modules and the precision achieved
by the considered trackers to the ground truth.                                     2 https://videorun2d.com/

                                            Fig. 3. Block diagram of the VideoRun2D Demo platform operation.



                                                                                  used for the angle estimation. Finally, the joint and angle
                                                                                  signals can be shown in the right part of the platform, or
                                                                                  we can generate a CSV with all the signals selected. Figure 4
                                                                                  shows visual examples of the joint trajectories resulting.

                                                                                              VI. D ISCUSSION AND C ONCLUSION
                                                                                     This study presents VideoRun2D Demo, a framework for
                                                                                  sprint analysis, and evaluates five state-of-the-art trackers
                                                                                  by comparing their outputs against manual annotations on
                                                                                  a dataset comprising 925 running gait cycles. Comparative
                                                                                  experiments also assess the functionality of all modules in
                                                                                  enhancing joint prediction across trackers, particularly in the
                                                                                  presence of occlusions.
                                                                                     The estimated joint-angle curves (see Figure 2) are con-
                                                                                  sistent with those reported in previous studies using marker-
                                                                                  based trackers [4], [27], [40] and Inertial Measurement Units
                                                                                  (IMUs) [11], [41]. Marker-based and IMU-based systems,
                                                                                  however, require intrusive equipment and time-consuming data
                                                                                  preparation. In contrast, the approaches presented in this work
                                                                                  are non-invasive and cost-effective [4], [11].
                                                                                     VideoRun2D Demo is competitive with marker-based solu-
                                                                                  tions. However, further improvements are required for clinical
                                                                                  applications, where an acceptable error range typically lies
                                                                                  between 2° and 5° [35].
                                                                                     VideoRun2D Demo provides a low-cost and non-invasive
                                                                                  alternative for the biomechanical analysis of runners, with
                                                                                  the potential to support future developments in individualized
                                                                                  training and therapy. In addition, it may encourage broader
                                                                                  participation from the scientific community in the advance-
                                                                                  ment of biomechanical analysis tools.
                                                                                     In our future work, we will try to improve VideoRun2D by
                                                                                  exploiting: 1) new image features based on visual attention
                                                                                  [42], and 2) frontier AI models such as VLMs [43].
Fig. 4. Graphical representation of joint points and angles calculated for four
sprinters using the RTMPose model after the proposed tracking postprocess-
                                                                                     Analyzing and minimizing biases in core machine learning
ing. The orange lines and dots represent the right side of the corridor, while    processes [44] (e.g. gender and ethnicity biases [45]), detecting
the purple lines and dots represent the left side. (Color image.)                 fake/synthetic manipulation in processed image/video streams
                                                                                  [7], [46], and respecting the related ongoing regulations around
                                                                                  machine learning / AI systems [47] are also key research lines
                                                                                  for us related to VideoRun2D.

                      VII. ACKNOWLEDGMENT                                         [21] S. M. La Cava et al., “Exploring 3D face reconstruction and fusion
                                                                                       methods for face verification: A case-study in video surveillance,” in
   Support by project M2RAI (PID2024-160053OB-I00, MI-                                 European Conf. on Computer Vision Workshops, 2025, pp. 257–273.
CIU/FEDER) and Cátedra ENIA UAM-VERIDAS en IA                                     [22] S. M. La Cava et al., “Exploiting multiple representations: 3D face
                                                                                       biometrics fusion with application to surveillance,” Array, vol. 30, 2026.
Responsable (NextGenerationEU PRTR TSI-100927-2023-2).                            [23] S. Romero-Tapiador, R. Tolosana, A. Morales et al., “Personalized
Work conducted within the ELLIS Unit Madrid. G. Garrido is                             weight loss management through wearable devices and artificial intelli-
supported by Banco Santander under a doctoral grant. Thanks                            gence,” Computers in Biology and Medicine, vol. 209, p. 111676, 2026.
                                                                                  [24] W. Maetzler, S. Avey et al., “IDEA-FAST clinical study protocol:
to Alejandro Carrillo for his work processing the data.                                Identifying digital end-points of fatigue, sleep quality and daytime
                                                                                       sleepiness in N=2000,” Digital Health, vol. 12, March 2026.
                              R EFERENCES                                         [25] C. Hinchliffe et al., “Identification of fatigue and sleepiness in immune
                                                                                       and neurodegenerative disorders from measures of real-world gait vari-
 [1] R. Daza et al., “A multimodal dataset for understanding the impact                ability,” in IEEE Intl. Conf. of the Engineering in Medicine & Biology
     of mobile phones on remote online virtual education,” Scientific Data,            Society (EMBC), 2023.
     vol. 12, no. 1, p. 1332, 2025.                                               [26] C. Hinchliffe et al., “Evaluation of walking activity and gait to identify
 [2] J.-B. Morin, P. Edouard et al., “Technical ability of force application           physical and mental fatigue in neurodegenerative and immune disorders:
     as a determinant factor of sprint performance,” Medicine & Science in             preliminary insights from the IDEA-FAST feasibility study,” Journal of
     Sports & Exercise, vol. 43, no. 9, pp. 1680–1688, 2011.                           NeuroEngineering and Rehabilitation, vol. 21, p. 94, June 2024.
 [3] C. Hii et al., “Automated gait analysis based on a marker-free pose          [27] M. Ota, H. Tateuchi et al., “Verification of validity of gait analysis sys-
     estimation model,” Sensors, vol. 23, no. 14, p. 6489, 2023.                       tems during treadmill walking and running using human pose tracking
 [4] J. Yang and K. Park, “Improving gait analysis techniques with mark-               algorithm,” Gait & Posture, vol. 85, pp. 290–297, 2021.
     erless pose estimation based on smartphone location,” Bioengineering,        [28] K. Takeichi, M. Ichikawa et al., “A mobile application for running
     vol. 11, no. 2, p. 141, 2024.                                                     form analysis based on pose estimation technique,” in Proceddings IEEE
 [5] A. Bissas, G. P. Paradisis et al., “Kinematic and temporal differences            International Conference on Multimedia and Expo Workshops, 2018.
     between world-class men’s and women’s hurdling techniques,” Frontiers        [29] J.-L. Chung, L.-Y. Ong et al., “Comparative analysis of skeleton-based
     in Sports and Active Living, vol. 4, p. 873547, 2022.                             human pose estimation,” Future Internet, vol. 14, no. 12, p. 380, 2022.
 [6] B. Hanley, S. Merlino et al., “Biomechanics of world-class 800m women        [30] B. Jo and S. Kim, “Comparative analysis of OpenPose, PoseNet, and
     at the 2017 IAAF world championships,” Frontiers in Sports and Active             MoveNet models for pose estimation in mobile devices,” Traitement du
     Living, vol. 4, p. 834813, 2022.                                                  Signal, vol. 39, no. 1, p. 119, 2022.
 [7] P. Delgado-Santos, R. Tolosana et al., “M-GaitFormer: Mobile biometric       [31] S. Galasso, C. Carissimo et al., “A novel measurement procedure for
     gait verification using transformers,” Engineering Applications of Arti-          error correction in single camera gait analysis,” IEEE Access, 2024.
     ficial Intelligence, vol. 125, p. 106682, October 2023.                      [32] Z. Cao, G. Hidalgo et al., “OpenPose: Realtime multi-person 2D pose
 [8] A. Viswakumar et al., “Development of a robust, simple, and affordable            estimation using part affinity fields,” IEEE Transactions on Pattern
     human gait analysis system using bottom-up pose estimation with a                 Analysis and Machine Intelligence, vol. 43, no. 1, pp. 172–186, 2019.
     smartphone camera,” Frontiers in Physiology, vol. 12, p. 784865, 2022.       [33] L. F. Gomez et al., “Comparison of visual trackers for biomechanical
 [9] A. Acien et al., “Smartphone sensors for modeling human-computer in-              analysis of running,” in IEEE Intl. Conf. on Automatic Face and Gesture
     teraction: General outlook and research datasets for user authentication,”        Recognition (FG), 2025.
     in Proc. IEEE COMPSAC, July 2020.                                            [34] M. J. Lee, S. L. Reid et al., “Running biomechanics and lower limb
[10] B. J. Bastiaansen et al., “An inertial measurement unit based method              strength associated with prior hamstring injury,” Medicine & Science in
     to estimate hip and knee joint kinematics in team sport athletes on the           Sports & Exercise, vol. 41, no. 10, pp. 1942–1951, 2009.
     field,” Journal of Visualized Experiments, vol. 2020, no. 159, 2020.         [35] J. L. McGinley, R. Baker et al., “The reliability of three-dimensional
[11] Y.-C. Lin et al., “Validity of inertial measurement units to measure              kinematic gait measurements: a systematic review,” Gait & posture,
     lower-limb kinematics and pelvic orientation at submaximal and maxi-              vol. 29, no. 3, pp. 360–369, 2009.
     mal effort running speeds,” Sensors, vol. 23, no. 23, p. 9599, 2023.         [36] Y. Xu, J. Zhang et al., “ViTPose: Simple vision transformer baselines for
[12] M. Nazarahari, A. Khandan et al., “Foot angular kinematics measured               human pose estimation,” in Advances in Neural Information Processing
     with inertial measurement units: A reliable criterion for real-time gait          Systems, 2022.
     event detection,” Journal of Biomechanics, vol. 130, p. 110880, 2022.        [37] T. Jiang, P. Lu et al., “RTMPose: Real-time multi-person pose estimation
[13] N. Romero-Franco, P. Jiménez-Reyes et al., “Sprint performance and                based on MMPose,” arXiv preprint arXiv:2303.07399, 2023.
     mechanical outputs computed with an iPhone app: Comparison with              [38] MMPose Contributors, “OpenMMLab pose estimation toolbox and
     existing reference methods,” European Journal of Sport Science, vol. 17,          benchmark,” https://github.com/open-mmlab/mmpose, 2020.
     no. 4, pp. 386–392, 2017.                                                    [39] J. Fierrez et al., “Multiple classifiers in biometrics. Part 1: Fundamentals
[14] J. Stenum, C. Rossi et al., “Two-dimensional video-based analysis                 and review,” Information Fusion, vol. 44, November 2018.
     of human gait using pose estimation,” PLoS Computational Biology,            [40] R. Nagahara, T. Matsubayashi et al., “Kinematics of the thorax and
     vol. 17, no. 4, p. e1008935, 2021.                                                pelvis during accelerated sprinting.” Journal of Sports Medicine and
[15] G. Garrido-Lopez, L. F. Gomez, J. Fierrez et al., “VideoRun2D: Cost-              Physical Fitness, vol. 58, no. 9, pp. 1253–1263, 2017.
     effective markerless motion capture for sprint biomechanics,” in Proc.       [41] T. B. Rodrigues, D. P. Salgado et al., “Human gait assessment using
     Intl. Conf. on Pattern Recognition Workshops (ICPRw), 2024.                       a 3d marker-less multimodal motion capture system,” Multimedia Tools
[16] I. DeAndres-Tame, C. Ye et al., “Is visual realism enough? Evaluating             and Applications, vol. 79, pp. 2629–2651, 2020.
     gait biometric fidelity in generative AI human animation,” in Proc. Intl.    [42] D. DeAlcala, A. Morales, J. Fierrez, and R. Tolosana, “AttZoom:
     Conf. on Pattern Recognition (ICPR), 2026, pp. 204–219.                           Attention zoom for better visual features,” in IEEE/CVF Intl. Conf. on
[17] K. Nguyen, C. Fookes, S. Sridharan et al., “AG-VPReID 2025: Aerial-               Computer Vision Workshops (ICCVw), 2025, pp. 4834–4843.
     Ground Video-based Person Re-Identification Challenge results,” in           [43] D. DeAlcala et al., “Is my vision-language data in your AI? membership
     Proc. Intl. Joint Conf. on Biometrics (IJCB), 2025.                               inference test (MINT) Demo 2,” in IEEE COMPSAC, 2026.
[18] P. Tome, J. Fierrez, R. Vera-Rodriguez, and M. Nixon, “Soft biometrics       [44] J. Tello, M. de la Cruz, T. Ribeiro et al., “Symbolic AI (LFIT) for XAI
     and their application in person recognition at a distance,” IEEE Trans.           to handle biases,” in European Conf. on Artificial Intelligence Workshops
     on Information Forensics and Security, vol. 9, no. 3, pp. 464–475, 2014.          (ECAIw), ser. CEUR-WS, vol. 3523, October 2023.
[19] E. Gonzalez-Sosa, J. Fierrez, R. Vera-Rodriguez, and F. Alonso-              [45] I. Serna, A. Morales, and J. Fierrez, “Unraveling machine behavior by
     Fernandez, “Facial soft biometrics for recognition in the wild: Recent            multi-level bias analysis and detection: Methodology and application to
     works, annotation and cots evaluation,” IEEE Trans. on Information                computer vision,” Patten Recognition, 2027.
     Forensics and Security, vol. 13, no. 8, pp. 2001–2014, August 2018.          [46] L. Pedrouzo et al., “Leveraging avatar fingerprinting: A photorealistic
[20] P. Tome, J. Fierrez, R. Vera-Rodriguez, and D. Ramos, “Identification             talking-head public database and benchmark,” arXiv:2603.26934, 2026.
     using face regions: Application and assessment in forensic scenarios,”       [47] J. Irigoyen et al., “Overview of risk assessment and management for
     Forensic Science International, no. 233, pp. 75–83, 2013.                         intelligent systems under the AI Act and beyond,” in IEEE ICCST, 2026.

