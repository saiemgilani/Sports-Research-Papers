<!-- source: library/preprints/arXiv/2026/2026 - Multi-Sensor Edge Angle Detection for Performance Analysis in Ski Jumping - Simeonov et al.pdf -->
<!-- item: https://arxiv.org/abs/2608.17448 -->
<!-- authors: Ivan Simeonov; Lukas Schulthess; Hanna Mueller; Marc Nölke; Michele Magno; Luca Benini; Christoph Leitner -->
<!-- machine conversion from the stored PDF via pdftotext, 2026-12-30; equations, tables and figures are NOT preserved - consult the PDF for those -->

# Multi-Sensor Edge Angle Detection for Performance Analysis in Ski Jumping

                                                                    This work has been accepted for publication in the IEEE Sensors Journal,
                                                                                      DOI: 10.1109/JSEN.2026.3725626
                                                                 IEEE SENSORS JOURNAL, VOL. XX, NO. XX, XXXX 2026                                                      1




                                                        Multi-Sensor Edge Angle Detection for
                                                        Performance Analysis in Ski Jumping
                                                         Ivan Simeonov 1 , Lukas Schulthess 1 (Graduate Student Member, IEEE),
                                                 Hanna Mueller (Graduate Student Member, IEEE), Marc Nölke, Michele Magno (Fellow, IEEE),
                                                           Luca Benini (Fellow, IEEE), Christoph Leitner (Senior Member, IEEE)

                                            Abstract— In ski jumping, performance during the gliding
                                            phase depends on achieving an aerodynamic posture that
 arXiv:2608.17448v1 [eess.SP] 18 Aug 2026




                                            maximizes the lift-to-drag ratio. In the V-style technique,
                                            the ski edge angle is a key determinant. Reducing the
                                            edge angle flattens the skis, increases their effective sur-
                                            face area, and improves aerodynamic lift, ultimately con-
                                            tributing to longer flight distances. Ski edge angles are
                                            biomechanically constrained by the limited range of an-
                                            kle inversion. Increasing ankle inversion initially reduces
                                            the ski edge angles, thereby improving aerodynamic effi-
                                            ciency. However, inversion beyond the controllable biome-
                                            chanical range may result in unstable edge configurations
                                            and asymmetric pressure distributions, thereby degrading
                                            aerodynamic efficiency and flight stability. Current sensing
                                            solutions widely quantify these angles using multi-system
                                            approaches that combine sensor signals through geomet-
                                            ric relations. Such configurations require instrumentation
                                            on both the boot and the ski, altering mass distribution,
                                            affecting balance during flight, and increasing system com-
                                            plexity. To overcome these limitations, this work presents a
                                            wearable sensing system that measures both boot inclination and ski edge angle without modifying the ski surface.
                                            Two ultrasonic Time of Flight (ToF) sensors and an in-shoe Inertial Measurement Unit (IMU) are integrated into a single
                                            boot-mounted unit. Edge angles are estimated by combining ultrasonic distance measurements with IMU data through
                                            geometric reconstruction of the boot–ski configuration. Laboratory experiments demonstrate an angle resolution of
                                            0.4500°, a Mean Absolute Error (MAE) of 0.2640°, and a coefficient of determination exceeding 99% when compared with
                                            reference measurements, indicating strong linear agreement between the two modalities. The system achieves an end-
                                            to-end latency of 30.31 ms, enabling real-time feedback suitable for athlete training, while consuming 1.28 mW of power.
                                            With a total weight of only 18.6 g the proposed system enables unobtrusive measurement of ski edge angle and boot
                                            orientation.
                                            Index Terms— Assistive Technology, Feedback, Sports, Ultrasound, Time-of-Flight, Light-weight, Wearable




                                                                I. I NTRODUCTION window of less than 10 seconds, athletes progress through
             KI jumping is one of the most spectacular Olympic sports four distinct stages in the jump: the in-run, take-off, flight,
                                            S
             and also one of the most technically demanding disci- and landing [2]. While airborne, lift and drag forces must
       plines. To maximize performance, ski jumpers must precisely be carefully balanced to quickly achieve and sustain a stable
       control their posture and continuously and swiftly adapt to glide [3], hence maximizing jumping distance [4]. This aerial
       the demands of each phase of the jump [1]. In a brief phase is decisive, as it has the longest duration and becomes
                                                                                 increasingly critical with larger hills [5].
          1 Both authors contributed equally to the paper
                                                                                    Optimizing the body and ski posture during this phase is
          This work was supported in part by the CHIST-ERA project ”SNOW”
       (Grant 209675) and the SNSF Ambizione Grant 233457.                       therefore essential to minimize drag and maximize lift. The
          Ivan Simeonov, Lukas Schulthess, Hanna Mueller, Michele Magno, V-style technique in ski jumping, introduced in the 1980s, has
       Luca Benini and Christoph Leitner are with the Department of Informa-     been widely adopted due to its aerodynamic advantages over
       tion Technology and Electrical Engineering, ETH Zürich, 8092 Zürich,
       Switzerland; Luca Benini is also with the Department of Electrical, Elec- the previously used H-style [4]. In this technique, the ski tips
       tronic, and Information Engineering, University of Bologna, Bologna,      are spread apart to form a ”V” shape shortly after take-off.
       Italy; Marc Nölke is a certified trainer with the German Olympic Sports From a biophysical perspective, the V-style enables athletes to
       Confederation (DOSB) and a former competitive ski jumper.
          Corresponding      emails:     lukas.schulthess@pbl.ee.ethz.ch    and  adopt a more forward-leaning posture, increasing the projected
       christoph.leitner@iis.ee.ethz.ch                                          frontal surface area of the skis and body exposed to airflow.
©2026 IEEE. Personal use of this material is permitted. Permission from IEEE must be obtained for all other uses, in any current or future
 media, including reprinting/republishing this material for advertising or promotional purposes, creating new collective works, for resale or
                      redistribution to servers or lists, or reuse of any copyrighted component of this work in other works.

2                                                                                     IEEE SENSORS JOURNAL, VOL. XX, NO. XX, XXXX 2026



This maximizes aerodynamic benefits by improving the lift-to-        jumping trajectories by using deep learning-based algorithms,
drag ratio [6], allowing jumpers to maximize jumping length          including visual tracking and key-point detection to determine
while enhancing lateral stability [7].                               athletes’ motion from an uncalibrated multi-camera system.
   Equipment, particularly suits and skis, significantly impacts     Similarly, Bao et al. [19] presented a method based on monoc-
the aerial phase of ski jumping [8]. The former is a pre-            ular, high-resolution, and high-speed (500 Hz) RGB camera
determined parameter that can be favorably matched to an             recordings. They applied a HRNet with an Efficient Channel
athlete’s anthropometry within regulations of the Fédération       Attention (ECA) extension (ECA-HRNet) to estimate human
Internationale de Ski (FIS). The latter can be actively utilized     keypoints and track hip and knee angles during jumping,
and controlled by the athlete. Through fine sensorimotor             achieving an average precision of 73.4 % on the COCO2017
movements, the attitude (pitch, yaw, and roll) of the skis           test-dev set and the average precision of 86.4 % on the KDSJ
can be adjusted to the flight situation, directly influencing the    test set using the ground truth bounding boxes.
lift-to-drag ratio [6]. Several studies have investigated the ski       While vision-based systems can capture kinematic infor-
attitudes in the V-style technique with a focus on the angle-        mation, their performance is constrained by resolution and
of-attack [9], [10] (angle between the longitudinal axis of the      environmental factors. Small changes, such as variations in
body and the horizontal plane of the center of gravity), the         the ski edge angle, are hard to detect from a distance. This
ski-opening angle (two times yaw angle), and ski edge angle          is a critical limitation, since the ski edge angles strongly
[11] (roll angle). Once a stable flight position is achieved, ski    influence aerodynamics and thereby affect flight stability and
edge angles can be decisive in further increasing surface area       landing performance [20]. Moreover, their visibility can be
[8], improving the lift-to-drag ratio, and ultimately enhancing      further reduced by background interference or even completely
flight distance.                                                     disrupted by adverse weather conditions such as fog, snow, or
   A key biomechanical factor influencing the ski edge angle is      rain [21]. In addition, accurate tracking often requires specific
the limited range of ankle inversion. The maximum achievable         camera positions and viewing angles, which cannot be ensured
inversion during ski jumping is approximately 20◦ [12], which        throughout the entire jump.
constrains the athlete’s ability to achieve a fully flat ski            To overcome these limitations, an alternative approach is to
position in the V-style [13]. Ankle inversion is stabilized by the   attach sensor systems directly to the athletes or their equipment
calcaneofibular and talofibular ligaments, as well as the per-       [22]. Small wearable IMU-based platforms mounted at key
oneal muscles, which provide both static and dynamic lateral         motion points can capture kinematic data at the location of
support. While these structures limit further reduction of the       interest, providing detailed information on motions that are
ski roll angle, they are essential for maintaining control against   often visually obstructed [23]–[25]. For example, Chardonnes
aerodynamic forces. To partially overcome this biomechanical         et al. [26] used wearable, IMU-based systems to measure the
constraint, equipment-based solutions have been explored. A          orientation of the lower-body segments and skis during the
notable example is the use of curved metal bindings, which           entire jump sequence. Logar et al. [27] placed IMU-based
gained attention at the 2010 Winter Olympics, where Switzer-         data loggers on each ski in front of the bindings, the athletes’
land’s Simon Ammann achieved a significant performance               lower legs, thighs, upper arms, and the sacrum to estimate
advantage [14]. These bindings enable a reduction of the ski         the forces and moments in the ankle, knee, and hip of a ski
roll angle, allowing the skis to adopt a flatter orientation,        jumping athlete during the in-run and take-off. To optimize
thereby increasing effective surface area, improving the lift-to-    the landing phase, Bessone et al. [28] used data collected
drag ratio, and ultimately enhancing flight distance. However,       by IMUs mounted to the skis, along with wireless force
excessive ankle inversion or overly curved bindings can lead to      insoles, to analyze the correlation between ski movements
asymmetric loading of the skis, introducing unbalanced rolling       and the Ground Reaction Forces (GRF). More recently, Yu
moments that degrade flight stability and, consequently, flight      et al. [29] merged IMU and pressure insole data with 2D
distance [12], [15]. Computational Fluid Dynamics (CFD)              video recordings to investigate characteristics during phase
simulations have shown that the optimal ski orientation has          transitions. A comprehensive overview of these studies is
an angle of attack of 30◦ , a yaw angle of 20◦ , and a roll angle    given in Table I. All these approaches involve placing sensors
of 0◦ [10]. This highlights the need for precise and objective       directly on the skis, which may influence balance during
measurement of the ski edge angle to help athletes identify          flight, introduce disturbances, and conflict with FIS regulations
and maintain the optimal configuration and maximize jump             [30]. Furthermore, while additional sensor nodes can provide
distance.                                                            richer information, they also increase weight and may affect
   Traditionally, performance assessment is performed via vi-        performance.
sual inspection [16]. Jumps are recorded from the coaching              To address these limitations, this paper presents a wearable
tower and directly evaluated by trainers, who provide verbal         sensing system that integrates boot inclination and ski edge
feedback to improve the athletes’ posture and dynamics [17].         angle measurement into a single boot-mounted unit without
This approach relies heavily on the coach’s experience, since        modifying the ski surface. Two ultrasonic ToF sensors and
no objective metrics can be directly extracted.                      an in-shoe IMU are combined to estimate the ski edge angle
   To reduce subjectivity and provide quantifiable metrics,          via geometric reconstruction of the boot–ski configuration,
computer vision techniques have been introduced, enabling            eliminating the need for an additional ski-mounted sensor
more detailed analyses from video data. Dunnhofer et al.             and reducing overall system weight, which is critical in ski
[18] proposed a video-based approach for reconstructing ski          jumping.

AUTHOR et al.: PREPARATION OF PAPERS FOR IEEE TRANSACTIONS AND JOURNALS (MAY 2024)                                                                       3



                                                                 TABLE I
                     OVERVIEW OF STUDIES THAT INVESTIGATED SKI ROLL ATTITUDE ( EDGING ANGLES ) USING WEARABLE SYSTEMS .

                                                  †
    Study                   Sensor(s)           fs [Hz]     Mounting              Output                Device           Size [mm]         Weight [g]
    Chardonnes et al.
                               IMU                500     Behind binding        Ski attitude           Physilog          50 × 20 × 15        < 100
    2013 [26]

    Logar et al.
                               IMU                400     Fore of binding       Ski attitude            Custom           30 × 20 × 5         < 30
    2015 [27]

    Bessone et al.             IMU                100     Behind binding        Ski attitude      MSR Solutions        < 30 × 30 × 15        < 30
    2019 [28]              Force Insoles          100        In boot               GRF              loadsol            < 280 × 108 × 3.4     < 16

    Yu et al.                 IMU                 400     Fore of binding       Ski attitude            Xsens          < 36 × 24 × 10        < 15
    2023 [29]              Force Insole            50         In boot              GRF                 Moticon         < 290 × 105 × 4       < 15

                               IMU                100        In boot           Boot attitude            Custom          31 × 18 × 2.8         3.6
    This work
                            Ultrasound             50        On boot           Boot-ski angle           Custom          48 × 28 × 13          13.3
†
    fs denotes the sampling frequency of the sensor.

   In particular, this article makes the following contributions:
  1) Investigation of Ultrasonic and IMU Data Fusion                                               θEdge = θIM U − θU S                                 (1)
      evaluates the effectiveness of fusing ultrasonic distance                θU S is determined using ultrasonic sensors that measure two
      measurements with IMU-based boot inclination to es-                   distances, denoted as h1 and h2 . Each distance corresponds to
      timate the ski edge angle using a single boot-mounted                 the output of an ultrasonic ToF sensor that measures the range
      device.                                                               to an acoustically reflecting plane, i.e., the ski. In the proposed
  2) A Full Multi-sensor System Integration and perfor-                     setup, the sensors have a Field of View (FoV) of 45◦ , ensuring
      mance evaluation on regulation-compliant ski jumping                  that each sensor consistently returns the distance to the nearest
      equipment under laboratory conditions.                                point on the plane. From these distance measurements, the
  3) Validation Methodology combines mathematical deriva-                   perpendicular distances from the axis connecting the two
      tion, feasibility analysis, and system integration to pre-            transducers to the plane can be determined and are denoted as
      cisely assess the proposed approach.                                  d1 and d2 :
   The remainder of this article is organized as follows:
Section II introduces the mathematical model and outlines                                            h1             h2
                                                                                                d1 =       , d2 =                     (2)
the concept of using ultrasonic ToF sensors together with an                                      cos θU S        cos θU S
IMU for ski edge angle detection. Section III describes the                    The distance d3 between the two sensors is fixed, allowing
feasibility study conducted to determine the optimal lateral                the calculation of the angle θU S . Using the trigonometric
spacing between the two ultrasonic ToF sensors. Section IV                  relationships of a right triangle
details the integration of the evaluated system into the ski boot
and the laboratory evaluation setup. Section V presents and                                                  |d1 − d2 |
                                                                                                       tan θU S =                     (3)
discusses the findings from both the feasibility study and the                                                   d3
integrated system tests. Section VI analyzes the limitations of                Depending on the chosen reference orientation, the sign of
the proposed method and suggests potential solutions. Finally,              the angle can be inverted by interchanging d1 and d2 , due to
Section VII summarizes the key contributions and provides                   the symmetry of the arctan function. Substituting d1 and d2
concluding remarks.                                                         from Eq. (2) into Eq. (3) yields

                                                                                                   ( coshθ1U S − coshθ2U S )        h1 − h2
                        II. M ATHEMATICAL M ODEL                                     tan θU S =                                =
                                                                                                                  d3               d3 cos θU S
   A mathematical model is first derived to formally describe
the principle of ultrasonic edge angle detection. The model                   which simplifies to:
enables analysis of the angular resolution, providing the basis                                               h1 − h2
for subsequent feasibility and experimental evaluations.                                               sin θU S =
                                                                                                                 d3
                                                                               Therefore, the final formulation for θ, where h1 and h2 are
A. Model Derivation                                                         the actual measured distances by the ultrasonic sensor, is:
   The core principle of our method for calculating ski edge                                                           
                                                                                                               h1 − h2
angles is based on two angles: the counter-clockwise roll angle                                θU S = arcsin                            (4)
along the x-axis θIM U and the angle formed between the shoe                                                      d3
and the ski’s surface θU S (see Fig. 1). From there, the ski edge             This formulation remains valid as long as the critical angle
angle θEdge is defined as the angle between the ski’s surface               condition is not violated: θU S ≤ F oV
                                                                                                                2 .
and the plane perpendicular to the gravity vector FG , which                  The second angle needed for Eq. (1) is calculated using the
can be calculated:                                                          IMU accelerations:

4                                                                                               IEEE SENSORS JOURNAL, VOL. XX, NO. XX, XXXX 2026



                                                                               resolution of the distance measurements h1 and h2 directly
                                                                               enhances the precision of the calculated angle θU S . This
                                                                               implies that for a given θU S ̸= 0:

                                                                                                      ∆h
                                                                                         sin θU S =            =⇒         ∆h = d3 sin θU S
                                                                                                      d3
                                                                                  Thus, increasing the inter-transducer distance d3 results in a
                                                                               proportionally larger ∆h. The derivative of θU S with respect
                                                                               to ∆h is obtained as:

                                                                                                 ∂θU S                    1
                                                                                                       =            r
                                                                                                 ∂(∆h)                        
                                                                                                                                  ∆h
                                                                                                                                       2
                                                                                                               d3       1−        d3
Fig. 1.   The 2D technical diagram showcases the principle of the
edge angle acquisition θEdge . It is directly related to θU S , derived from                                               1
measured distances h1 and h2 and the inter-transducer d3 , and the                                         =        p
angle between the soles plane and the gravity vector θIM U .                                                   d3       1 − sin2 θU S
                                                                                                                    1
                                                                                                           =
                                                      !                                                        d3 cos θU S
                                           −ay                                   Inserting this derivative in the uncertainty propagation for
                  θIM U = arctan         p                              (5)
                                          a2x + a2z                            θU S yields:
  where θIM U is the counter-clockwise roll angle around the                                                     1
x-axis, as illustrated in Fig. 1.                                                                 δθU S =               δ(∆h)                 (8)
                                                                                                            d3 cos θU S
                                                                                  Therefore, a larger d3 produces a greater measurable differ-
B. Angular Resolution                                                          ence between h1 and h2 for a fixed inclination angle θU S ,
   To evaluate the feasibility of the proposed method, a the-                  while simultaneously reducing the uncertainty propagation
oretical analysis is conducted to determine the achievable                     factor d3 cos1 θU S . Fig. 2 presents the modeled uncertainty
angular resolution of θU S . The resolution of the ultrasonic                  behavior according to the derived relationship. Overall, this
subsystem depends on the minimum detectable change in                          analysis indicates that ultrasonic sensors with minimal uncer-
distance (∆hmin ) and the fixed spacing between the sensors                    tainty (i.e., higher ultrasonic frequencies) should be used and
d3 . Defining the differential height between the two measured                 their inter-sensor distance d3 should be maximized. Moreover,
distances as                                                                   the theoretical uncertainty decreases with smaller inclination
                                                                               angles θU S . With a theoretical angular uncertainty of less than
                            ∆h = h1 − h2 ,                                     0.8500◦ , the system provides sufficient resolution to capture
                                                                               the binding angle, which is typically limited to a maximum
    The expression for the edge angle can be rewritten as:
                                                                               curvature of 15◦ [12].
                                       
                                    ∆h
                    θU S = arcsin         .                (6)
                                    d3                                                            III. F EASIBILITY S TUDY
   Based on Eq. (6), the influence of the individual distance                     With the mathematical foundation established, this section
measurements on the angular resolution can be analyzed.                        investigates the practical feasibility of the proposed edge angle
Define the uncertainties of h1 and h2 as δh1 and δh2 ,                         detection method.
respectively. Since identical ultrasonic sensors are used, both
uncertainties can be assumed to be equal. Furthermore, the
                                                                               A. Testbench
two measurements are considered independent, since their
noise sources are independent. Under these assumptions, the                       The study focuses on identifying the optimal sensor con-
combined uncertainty in distance difference ∆h is given by:                    figuration and inter-sensor distance to validate the theoretical
                                                                               model under controlled laboratory conditions before integra-
                                                     √
                                                                               tion into the ski boot. For this, a simplified yet versatile exper-
                          p
              δ(∆h) =         (δh1 )2 + (δh2 )2 =        2 δh.
                                                                               imental setup shown in Fig. 3 (a) was designed. It consists of a
  Using uncertainty propagation for Eq. (6), the resulting                     3D-printed test bench with a T-shaped head featuring mounting
uncertainty in θU S is:                                                        holes for three inter-sensor distances (d3 = 60, 70, 80 mm). A
                                                                               NEMA 17 stepper motor at the base drives a 110 mm-wide
                                ∂θU S
                        δθ =          δ(∆h),                            (7)    acrylic plate representing the ski cross-section. The plate is
                                ∂(∆h)                                          directly coupled (1:1) to the motor shaft, so each microstep
  From Eq. (7) we see that δθ scales linearly with the                         maps to an identical plate rotation, making the plate’s angular
measurement uncertainty of δh. Therefore, maximizing the                       resolution equal to the motor’s. This configuration allows

AUTHOR et al.: PREPARATION OF PAPERS FOR IEEE TRANSACTIONS AND JOURNALS (MAY 2024)                                                           5



                                                                              lightweight design of only 0.1 g and a compact 8 × 8 × 8 mm
                                                                              package, enables robust integration with minimal impact on
                                                                              athlete comfort and aerodynamics. In addition, the ultrasonic
                                                                              sensors incorporate in-sensor data processing features such as
                                                                              Static Target Rejection (STR) and Reflection Rejection Range
                                                                              (RRR). The STR suppresses reflections from static objects
                                                                              within the measurement range, while the RRR rejects echoes
                                                                              originating from distances shorter than a defined threshold.
                                                                              Together, these filtering mechanisms play a crucial role in ob-
                                                                              taining representative distance readings by excluding unwanted
                                                                              reflections from static mechanical components, such as the ski
                                                                              binding. During evaluation, the ultrasonic sensors measuring
                                                                              h1 and h2 were operated over a measurement range of 15 cm,
                                                                              corresponding to the maximum binding extension. To mitigate
                                                                              reflections from the nearby binding rod, the STR and RRR
                                                                              filters were set to 4.5 cm, reflecting the expected proximity
                                                                              conditions after system integration. Both transducers were
                                                                              positioned 120 mm above a horizontally oriented reflection
                                                                              plane. At θ = 0◦ , this configuration results in equal distances
Fig. 2. Theoretical angle uncertainty for different inclination angles θU S   of d1 = d2 = 120 mm, representing the maximum separation
and variable inter-transducer distances.                                      that occurs when the binding is fully extended.
(a)                                 (b)                                       B. Data Recording and Evaluation
                                                                                 Based on the mathematical model derived in Section II,
                                                                              the testbench was used to determine the system’s maximum
                                                                              angle resolution. To conduct the experiments, a host computer
                                                                              controlled both the high-level angle adjustment and data
                                                                              acquisition over two independent subsystems communicating
                                                                              over a Universal Asynchronous Receiver-Transmitter (UART)
                                                                              interface (see Fig. 3 (b)). The ultrasonic sensors were con-
                                                                              figured and operated using a TDK InvenSense DK-CH101
                                                                              development board. The testbench itself was controlled by
                                                                              a STMicroelectronics STM32L452RE board interfaced with
                                                                              an Analog Devices TMC2208 motor driver, providing a step
                                                                              resolution of 0.1125◦ . An STMicroelectronics LSM6DSV16BX
                                                                              IMU with an internal low-pass filter was mounted on the
Fig. 3. Overview of the experimental setup: (a) Implementation of the
                                                                              underside of the plate. The IMU output served as a feedback
evaluation setup, (b) high-level block diagram of the system control used     for the stepper motor control and as ground truth for the
for the feasibility evaluation.                                               measured inclination angles.
                                                                                 A series of measurements was conducted at different incli-
                                                                              nation angles of the reflection surface, using three theoretical
systematic evaluation of different combinations of θU S and                   angular step sizes of 0.5625◦ , 0.4500◦ , and 0.3375◦ and three
inter-sensor distances d3 under controlled conditions.                        inter-sensor distances d3 of 60 mm, 70 mm, and 80 mm. These
   As ultrasonic sensors, the TDK InvenSense CH101 ToF                        angular step sizes are multiples of the minimal angular step
modules were selected for their low Root Mean Square                          of 0.1125◦ that can be achieved with the NEMA 17 and the
(RMS) range noise of 1 mm, which reduces the achievable                       TMC2208 motor driver. For each configuration, 100 samples
angular uncertainty as discussed in Eq. (8). Although optical                 were recorded from both ultrasonic sensors and the IMU. The
reflective ToF sensors were considered, their performance is                  collected data was used to calculate θU S according to Eq. (6).
highly sensitive to environmental conditions such as ambient                     To assess the relationship between θU S and θIM U , the
sunlight. For example, the ST VL53L4CD exhibits a reduction                   Pearson correlation coefficient (R2 ) and MAE were computed.
in ranging capability accuracy to ± 9 mm under elevated                       Statistical significance of the correlation was evaluated using
ambient light, which corresponds to 6.5 % error in the short-                 a two-tailed t-test with a significance level of p = 0.001. The
range mode. Moreover, optical ToF sensors generally consume                   null hypothesis (H0 ) assumes no linear relationship (R2 = 0),
significantly more power than ultrasonic alternatives, which                  whereas the alternative hypothesis (H1 ) states a significant
is critical for battery-operated systems. The ST VL6180X                      linear relationship (R2 ̸= 0). To assess the agreement between
consumes 61 mW, compared to only 34 µW for the TDK                            the two measurement methods, a Bland–Altman plot was
InvenSense CH101. Furthermore, the ability of the CH101                       generated to visualize the mean difference and the limits of
to measure short distances down to 9 cm, combined with a                      agreement between θU S and θIM U .

6                                                                                            IEEE SENSORS JOURNAL, VOL. XX, NO. XX, XXXX 2026


    (a)                             (b)
                                                                            C. Data Recording and Evaluation
                                                                               To validate and test the integrated system, the ski boot was
                                                                            mounted in the ski binding, and the ski was placed on flat
                                                                            ground and stabilized using two 5 kg weights positioned in
                                                                            front of and behind the binding. An additional 5 kg weight
                                                                            was placed inside the boot to apply down-force during the
                                                                            experiment, emulating the load of an athlete. For repeatable
                                                                            measurements, a metal cord was mounted directly onto the
                                                                            binding and connected to a pulley system driven by a stepper
                                                                            motor. A Raspberry Pi controlled the motor and enabled
                                                                            precise linear actuation, pulling the cord by a defined constant
                                                                            length to lift the boot and generate a specific and reproducible
                                                                            movement pattern.
                                                                               Signal processing and computations were performed di-
Fig. 4. Overview of the proposed system integration: (a) System inte-       rectly on the Microcontroller (MCU) using firmware imple-
gration onto the ski boot, (b) High-level block diagram of the electronic   mented with the Zephyr Real-Time Operating System (RTOS)
system.                                                                     to estimate the system’s latency and power consumption. The
                IV. S YSTEM I NTEGRATION                                    TDK CH101 sensors are sampled at 100 Hz. The firmware uses
   Based on the feasibility study results, we designed and                  each pair of distances to compute the ultrasonic angle θU S as
implemented a custom sensor node that combines ultrasonic                   defined in Eq. (6). The computed angle samples are passed
distance sensing with an inertial measurement unit (IMU) to                 through a 7-tap low-pass Finite Impulse Response (FIR) filter
enable single-device ski edge angle estimation.                             with a cutoff frequency of 6 Hz and a block size of 1 sample.
                                                                            The filter order was selected by optimizing a cost function
A. Electronic Subsystem                                                     that equally weighted Signal-to-Noise Ratio (SNR) and group
                                                                            delay for low-pass filters with 4 to 20 taps. A filter with seven
   The electronic subsystem serves as the central unit for data
                                                                            taps provided the best trade-off between noise reduction and
collection and processing. Fig. 4 (b) shows a simplified block
                                                                            latency. The cutoff frequency was set to 6 Hz based on ski
diagram of the electronics.
                                                                            jumping dynamics. Since the transition from take-off to steady
   The system uses a Nordic Semiconductor nRF5340 inte-
                                                                            flight takes about 0.7 s [31], [32], this cutoff preserves the
grated within a u-blox NORA-B100. It manages communi-
                                                                            relevant motion dynamics while attenuating higher-frequency
cation with two TDK CH101 ultrasonic ToF sensors via an
                                                                            noise from sensors, vibrations, and transient effects.
Inter Integrated Circuit (I2C) interface, which are connected
                                                                               In parallel, the TDK ICM-20948 9-axis IMU attached to
to the Printed Circuit Board (PCB) through Flexible Printed
                                                                            the ski boot sole is sampled at 100 Hz, using the same
Circuit (FPC) cables. A second I2C bus connects a TDK
                                                                            acquisition timing as the ultrasound sensors, providing one
ICM-20948 9-axis IMU positioned inside the shoe, lying flat
                                                                            sample point for each computed ultrasonic angle θU S . These
within the plane of the sole. Power management is handled
                                                                            IMU measurements are used to compute the angle θIM U
by the Nordic Semiconductor nPM1300 Power Management
                                                                            according to Eq. (5). They are subsequently filtered with the
IC (PMIC), which monitors the state of charge, controls
                                                                            same low-pass filter used for the ultrasonic sensor data. Finally,
the charging of the Renata ICP341018PM 33 mAh lithium-
                                                                            the edge angle θEdge is obtained by subtracting the two angles,
polymer battery, and generates the system-wide supply voltage
                                                                            as shown in Eq. (1). This last operation is not evaluated in
of 1.8 V. During laboratory testing, data are transmitted via
                                                                            this paper, as we use the IMU to assess the accuracy of the
USB to a host computer.
                                                                            ultrasonic sensing modality.
B. Mechanical Integration
                                                                                           V. R ESULTS AND D ISCUSSION
   Fig. 4(a) illustrates the mechanical integration of the sensors
                                                                               This section presents the results of the progressive evalu-
and electronics. Direct placement of the TDK CH101 ultra-
                                                                            ation of the proposed method. Although the primary focus
sonic sensors on the cover of the shoe was not an option,
                                                                            of this work is to evaluate the feasibility of using ultrasonic
as at higher angles, the ski boot was blocking the ultrasonic
                                                                            sensors to measure the ski edge angle, this section provides
echoes reflected from the skis. That is why the sensors were
                                                                            estimates of key parameters, including device power consump-
placed farther from the shoe, using two 1.5 cm-long 3D-
                                                                            tion and latency characteristics, based on a custom-designed
printed mounts, spaced exactly 70 mm apart. This allows for
                                                                            hardware platform.
the precise adjustment of the position on the go without
obstructing the pressure waves. On top of that, this approach
does not interfere with detaching the bindings from the shoe.               A. Feasibility Study
The electronic module is centrally mounted on the back of                      The baseline evaluation was performed using the setup
the shoe, representing a potential integration step for future              shown in Fig. 3. Three inter-sensor distances (d3 = 60 mm,
system implementation. An extension cable provides flexibility              70 mm, 80 mm) and three theoretical angular step sizes
in positioning the IMU within the shoe.                                     (0.5625◦ , 0.4500◦ , 0.3375◦ ) were tested, resulting in nine

AUTHOR et al.: PREPARATION OF PAPERS FOR IEEE TRANSACTIONS AND JOURNALS (MAY 2024)                                                                                                                                                     7



                                               d3 = 60 mm                                                             d3 = 70 mm                                                                       d3 = 80 mm
        Ultrasonic Angle [deg]   12                                                                    12                                                                              12




                                                                              Ultrasonic Angle [deg]




                                                                                                                                                              Ultrasonic Angle [deg]
                                 10                                                                    10                                                                              10

                                  8                                                                     8                                                                               8

                                  6                                                                     6                                                                               6

                                  4                                                                     4                                                                               4

                                  2                                                                     2                                                                               2

                                  0                                                                     0                                                                               0

                                       0                5          10                                         0             5              10                                                 0                5         10
                                      Accelerometer Angle [deg]                                             Accelerometer Angle [deg]                                                        Accelerometer Angle [deg]

                                                                                                                   Motor Step Size
                                                                                                            0.3375°         0.4500°             0.5625°
Fig. 5. Scatter plots comparing the accelerometer angle θIM U and the ultrasonic angle θU S obtained with the proposed approach. Results are
shown for three inter-transducer distances d3 = 60, 70, 80 mm and three motor step size resolutions (0.3375◦ in blue, 0.4500◦ in red, and 0.5625◦
in green).


                                               d3 = 60 mm                                                             d3 = 70 mm                                                                       d3 = 80 mm
                                 2                                                                      2                                                                               2
                                                                                                                                          +1.96 SD                                                                      +1.96 SD
                                                                 +1.96 SD
        Difference [deg]




                                                                                 Difference [deg]




                                                                                                                                                                     Difference [deg]
                                                                                                                                             1.36°                                                                         1.28°
                                 1                                                                      1                                                                               1
                                                                    0.95°
                                                                                                                                             Mean                                                                          Mean
                                                                    Mean
                                 0                                                                      0                                    0.15°                                      0                                  0.09°
                                                                    0.01°

                                                                 -1.96 SD
                                                                                                                                          -1.96 SD                                                                      -1.96 SD
                                 -1                                -0.93°
                                                                                                       -1                                                                               -1
                                                                                                                                            -1.06°                                                                        -1.10°

                                 -2                                                                    -2                                                                               -2
                                       0            5       10           15                                   0         5            10         15                                             0           5       10         15
                                            Mean Angle [deg]                                                      Mean Angle [deg]                                                                  Mean Angle [deg]

                                                                                                                   Motor Step Size
                                                                                                            0.3375°         0.4500°             0.5625°

Fig. 6. Bland–Altman plots comparing the accelerometer angle θIM U and the ultrasonic angle θU S obtained with the proposed approach. Results
are shown for three inter-transducer distances d3 = 60, 70, 80 mm and three motor step size resolutions (0.3375◦ in blue, 0.4500◦ in red, and
0.5625◦ in green). The horizontal axis represents the mean angle, and the vertical axis shows the difference between methods.



configurations in total. For each inter-sensor distance, all three                                                                                           TABLE III
step sizes were combined into a single correlation plot com-                                                                         M EAN A BSOLUTE E RROR (MAE) OF ANGLE RESOLUTIONS WITH
                                                                                                                                             RESPECT TO THE INTER - SENSOR DISTANCE d3 .
paring the ultrasonic estimates θU S with the reference angles
θIM U obtained from the IMU ground-truth data (Fig. 5). All                                                                                             MAE per Angular Step Size [deg]
measurements covered an angular range of 0◦ to 11◦ with 100
                                                                                                                                d3 [mm]              0.3375                                       0.4500           0.5625          Mean
samples per step. Bland–Altman plots derived from the same
data are presented in Fig. 6.                                                                                                   60                   0.319                                         0.264            0.725          0.436
                                                                                                                                70                   0.591                                         0.414            0.447          0.484
                                                                                                                                80                   0.431                                         0.385            0.522          0.446
                                TABLE II
     R2 COEFFICIENT OF ANGLE RESOLUTIONS WITH RESPECT TO THE                                                                    Mean                 0.447                                         0.354            0.565
                     INTER - SENSOR DISTANCE d3 .


                                        R2 Coefficient per Angular Step Size [deg]
d3 [mm]                                    0.3375            0.4500           0.5625                               Mean            Table II and Table III summarize the performance metrics,
60                                         0.994                 0.996        0.974                                0.988
                                                                                                                                namely the Pearson correlation coefficient (R2 ) and mean
70                                         0.990                 0.991        0.977                                0.986        absolute error (MAE). Each table column corresponds to a
80                                         0.989                 0.990        0.977                                0.985        tested step size, and each row to an inter-sensor distance. All
                                                                                                                                configurations achieved statistically significant linear correla-
Mean                                       0.991                 0.992        0.976
                                                                                                                                tions (two-tailed t-test, p < 0.001). The strongest agreement
                                                                                                                                between θU S and θIM U was observed for d3 = 60 mm and a

8                                                                                      IEEE SENSORS JOURNAL, VOL. XX, NO. XX, XXXX 2026



step size of 0.4500◦ , with R2 = 0.996 and MAE = 0.2640◦ .
   Although theoretical analysis in Section II-B suggests that
smaller d3 should increase measurement uncertainty, no con-
sistent degradation in performance was observed across the
tested distances. This results from the relatively small vari-
ations (10 mm) in d3 within the current setup, indicating
that such scale changes have a negligible effect on system
performance. Considering the angular step size, the smallest
MAE and highest correlation were obtained near 0.4500◦ . For
step sizes below 0.4500◦ , performance declined, indicating the
operational limit of the proposed sensing approach.
                                                                     Fig. 7. Comparison of θIM U and θU S time during motion cycles.
   In both the scatter and Bland–Altman plots, a slight increase
in variance is visible at higher inclination angles. This behavior
aligns with the theoretical prediction in Section II-B, where
the measurement uncertainty increases nonlinearly with θ.
At higher inclinations, the ultrasonic beam intersects the
reflective surface at oblique angles, causing the ToF sensor to
register reflections from the nearest point within its FoV. This
geometric effect leads to larger deviations in the estimated
angle. The increase in variance is particularly evident for
d3 = 70 mm and 80 mm, which can be attributed to the
finite width of the reflective surface (110 mm). At large θ,
the projected beam altitudes (h1 , h2 ) extend toward the edge
of the surface, violating the model assumption of an infinitely
wide plane. For d3 = 60 mm, this effect remains negligible as
the beams stay within the reflection boundary.
   In summary, the results confirm a strong linear relationship
                                                                     Fig. 8. Temporal comparison of θIM U and θU S with their confidence
between θU S and θIM U , with an effective angular resolution        bands of 1-σ throughout 10 simulated ski jumps, highlighting the four
near 0.4500◦ . Inter-sensor distances up to 70 mm yield compa-       phases: in-run, take-off, in-flight, and landing.
rable performance, indicating that compact sensor integration        are directly captured by the IMU. Furthermore, no significant
is feasible without notable loss in accuracy.                        hysteresis is observed, indicating that the system reliably
                                                                     detects repeated upward and downward movements.
B. System Integration                                                   A second experiment focused on replicating a complete ski-
                                                                     jumping jump, consisting of the in-run, take-off, flight, and
   In this section, the performance of the proposed method is
                                                                     landing phases, which are highlighted in different colors in
evaluated by integrating the system into a ski-jumping boot
                                                                     Fig. 8. The y-axis shows the mean and standard deviation of
and testing it under controlled laboratory conditions. A direct
                                                                     θU S and θIM U computed from 10 individual cycles. The x-
comparison with the in-shoe TDK ICM-20948 IMU, which
                                                                     axis represents the normalized jump phase, with corresponding
serves as the reference system, is performed. This enables
                                                                     images of the ski-boot position shown on the bottom of Fig. 8
the computation of the MAE, standard deviation, and latency.
                                                                     for the reader’s reference. At the end of the takeoff, the
All presented results are corrected for latency to ensure an
                                                                     IMU shows damped oscillation behavior before settling to a
objective error analysis.
                                                                     constant angle, whereas the ultrasonic system directly reaches
   The first performance test consisted of a step-response
                                                                     a constant value. Furthermore, although both start at zero
evaluation to assess the system’s angle-tracking performance.
                                                                     degrees, their estimates show an initial offset of 0.2300◦ for
The pulley executed five consecutive steps, starting at 0◦ and
                                                                     the IMU and an overshoot of 0.1500◦ in the ultrasonic angle.
increasing the angle by 0.6000◦ per step up to 3◦ . For each
                                                                     Once the motion stabilizes, they again converge to the initial
step, both the elevated and lowered positions were held for 5 s
                                                                     angle of zero degrees. In contrast, the ultrasound-based angle
and compared against the angle obtained from the IMU data.
                                                                     is derived from geometric measurements and therefore does
For this experiment, the raw IMU data were filtered in post-
                                                                     not accumulate short-term drift, resulting in consistent con-
processing using the same 7-tap low-pass filter used in the
                                                                     vergence back to zero degrees. A direct comparison between
firmware, implemented as a zero-phase filter to preserve the
                                                                     the ultrasonic system and the IMU under dynamic conditions
phase and ensure an objective latency comparison. The results
                                                                     yields a MAE of 0.2370◦ , which closely aligns with the data
of this experiment are shown in Fig. 7. From the graphs, it
                                                                     in the feasibility study in Section III.
can be seen that θU S is less sensitive to oscillations caused
by the ski boot’s rapid acceleration than θIM U . This can
be attributed to the fact that the ultrasonic sensor inherently      C. System Performance
averages over both time and the spatial extent of the acoustic          This section investigates the system performance of the
beam, effectively filtering out high-frequency vibrations that       integrated ultrasonic ski edge angle detection system. While

AUTHOR et al.: PREPARATION OF PAPERS FOR IEEE TRANSACTIONS AND JOURNALS (MAY 2024)                                                9



the primary focus of this work is to evaluate the feasibility of      One important factor to investigate is the wind speed and
the proposed method, this section provides estimates of key        the turbulent airflow around the ski boots during jumps.
parameters, such as latency and power consumption, to inform       Rapid fluctuations in air pressure and velocity can disrupt
future embedded deployments.                                       the propagation of ultrasonic waves, leading to acoustic dis-
   For this evaluation, latency denotes the delay between ac-      tortion and inaccurate distance measurements. Preliminary
quiring a sensor sample and the corresponding angle estimate       tests were conducted under controlled laboratory conditions
becoming available. It includes the time required for sensor       and did not indicate measurable disturbances in the distance
data retrieval and subsequent processing. We measured an end-      measurements. However, these conditions do not reflect the
to-end latency of 30.31 ms. The dominant contributor is the        aerodynamic environment encountered in ski jumping, where
7-tap FIR filter, which introduces a theoretical group delay       velocities can exceed 90 km/h [33]. While the underlying
of 30 ms. In comparison, sensor data retrieval requires 140 µs     physical principles suggest that the short measurement range
for the TDK CH101 and 61 µs for the TDK ICM-20948.                 may limit susceptibility to airflow disturbances, the system has
The subsequent arithmetic processing adds 140 µs and 64 µs,        not yet been experimentally validated under such conditions.
respectively.                                                      Therefore, comprehensive evaluation under realistic field con-
   The system’s power consumption was characterized using          ditions remains an important direction for future work.
the Nordic Power Profiler Kit II. Each subsystem was profiled         The different training seasons expose the system to varying
individually, including the two CH101 Ultrasound (US) sen-         environmental conditions. As ultrasonic measurements are de-
sors, the in-shoe IMU, and the MCU running at 128 MHz              pendent on humidity and temperature [34], these factors must
responsible for data acquisition and signal processing. The        be considered to ensure reliable system performance under
system power consumption was measured by emulating a               real-world conditions. The underlying physical relationships
battery at 3.7 V and recording the resulting current draw over     are well understood and can be corrected dynamically [35],
10 seconds. This measurement includes the full end-to-end          [36] using Eq. (9).
power consumption, including conversion losses caused by the
PMIC. The resulting values are summarized in Table IV.
                                                                                                       r
                                                                                                           T γR
                                                                                         vstandard =                            (9)
                                                                                                            M
                           TABLE IV
 P OWER CONSUMPTION OF THE INDIVIDUAL SUB - SYSTEMS AND THE           The temperature-dependent speed of sound described in
                  FULL SYSTEM AT 1.8 V.
                                                                   Eq. (9) depends on several constants: R is the universal gas
System                Component                   Power [µW]       constant, γ is the adiabatic index of air, M is the molar mass of
                                                                   air, and T is the absolute temperature in Kelvin. To account
2x US Transducer      CH101                       68.2 µW
                                                                   for humidity, the empirical correction from Eq. (10) can be
Accelerometer         ICM-20948                   124.5 µW
Microcontroller       nRF5340                     1.092 mW
                                                                   applied.

Full System                                       1.28 mW
                                                                    vcorrected (T, RH) = vstandard +(0.61TCelsius )+(0.012RH) (10)
   With an average power consumption of only 1.28 mW,
the system’s battery capacity can be significantly reduced,           In this expression, TCelsius denotes the temperature in
affecting the overall system weight. A lightweight lithium-        degrees Celsius, and RH represents the relative humidity in
ion cell such as the Renata ICP341018PM, which provides            percent [35], [37].
33 mAh at only 1.7 g, still offers sufficient energy to operate       Other environmental factors, such as fog, rainfall, and snow-
throughout a full training day, which typically comprises a        fall, may also affect system performance. While these effects
three-hour morning session and a three-hour afternoon session.     have not been thoroughly studied in ski jumping, related work
This results in an overall system weight of only 18.6 g.           on sonar sensors in mobile robots and autonomous vehicles
                                                                   exists [38], [39]. Given the short operating range, significant
              VI. L IMITATIONS & F UTURE W ORK                     signal degradation is unlikely but should be verified through
                                                                   field testing.
   The proposed system has been extensively tested and val-
idated under laboratory conditions; however, transitioning to
field deployment introduces new challenges. This section dis-      B. Impact on System Integration
cusses potential factors that may impact sensing performance
and the system’s mechanical and electrical stability.                 When deploying the system for real-world field testing,
                                                                   its integration must be tailored to the specific application
                                                                   conditions. In ski jumping, the system is exposed to adverse
A. Environmental Influences on Sensing                             environmental factors such as wind, water, fog, and dust.
  Ski jumping is practiced year-round, with competitions           Therefore, a waterproof design is essential. This can be
typically held in winter and training sessions conducted during    achieved by embedding the sensors and electronics into the
summer. These periods expose the system to varying environ-        ski boot, thereby improving robustness against turbulence and
mental conditions that influence the sensor’s performance.         enhancing overall measurement reliability.

10                                                                                                    IEEE SENSORS JOURNAL, VOL. XX, NO. XX, XXXX 2026



                          VII. C ONCLUSION                                        [9] A. Jung, M. Staat, and W. Mueller, “Flight style optimization in ski
                                                                                      jumping on normal, large, and ski flying hills,” Journal of Biomechanics,
   In professional ski jumping, the ski edge angle is a critical                      vol. 47, pp. 716–722, 02 2014.
performance parameter because it directly influences aerody-                     [10] L. Zhang, X. Li, X. Wang, L. Chen, and T. Zhao, “Performance and
namic lift. Prior work indicates that maintaining an edge angle                       biomechanics in the flight period of ski jumping: Influence of ski
                                                                                      attitude,” Biology, vol. 11, no. 5, p. 671, 2022.
between 0◦ and 5◦ improves the lift-to-drag ratio. However,                      [11] M. Virmavirta and J. Kivekäs, “Aerodynamics of an isolated ski jumping
precise control of the edging angle requires accurate and                             ski,” Sports Engineering, vol. 22, no. 1, p. 8, Feb. 2019.
timely feedback.                                                                 [12] M. Virmavirta and J. Kivekäs, “Aerodynamics of an isolated ski jumping
                                                                                      ski,” Sports Engineering, vol. 22, pp. 1–6, 2019.
   This work presented the theoretical analysis, system inte-                    [13] D. A. Cutter, “Nordic ski jumping aerodynamics,” in 1994 32 nd AIAA
gration, and experimental evaluation of a multi-sensor system                         Aerospace Sciences Meeting and Exhibit, 1994.
for ski edge angle estimation in ski jumping. The system                         [14] Fédération Internationale de Ski (FIS), “Official results: Winter olympic
                                                                                      games 2010,” https://www.fis-ski.com/DB/general/results.html?raceid=
integrates two ultrasonic ToF sensors and an IMU into a single                        2838&sectorcode=JP, 2025, accessed: 2025-10-24.
unit. Unlike existing approaches that rely on multiple devices,                  [15] P. Marqués-Bruna and P. Grimshaw, “Mechanics of flight in ski
including ski-mounted components, the proposed design re-                             jumping: Aerodynamic stability in roll and yaw,” Sports Technology,
                                                                                      vol. 2, no. 3-4, pp. 111–120, Jan. 2009, publisher: Routledge eprint:
duces system mass, simplifies handling, and improves overall                          https://doi.org/10.1080/19346182.2009.9648508.
integration.                                                                     [16] R. Sigrist et al., “Sonification and haptic feedback in addition to visual
   Laboratory experiments showed that the system achieved                             feedback enhances complex motor task learning,” Experimental Brain
                                                                                      Research, vol. 233, no. 3, pp. 909–925, 2015.
an angular resolution of 0.4500◦ and a MAE of 0.2640◦ . The                      [17] L. Schulthess, T. M. Ingolfsson, M. Nölke, M. Magno, L. Benini, and
coefficient of determination exceeded 99%. A comparison of                            C. Leitner, “Skilog: A smart sensor system for performance analysis
the two sensing modalities demonstrated that the ultrasonic                           and biofeedback in ski jumping,” in 2023 IEEE Biomedical Circuits
                                                                                      and Systems Conference (BioCAS), 2023, pp. 1–5.
measurements are robust against drift and bias because the                       [18] M. Dunnhofer, A. Zurini, M. Dunnhofer, and C. Micheloni, “Video-
angle is derived directly from geometric relationships. The                           based reconstruction of the trajectories performed by skiers,” 2021.
measured end-to-end system latency of 30.31 ms is compatible                     [19] W. Bao, T. Niu, N. Wang, and X. Yang, “Pose estimation and motion
with real-time feedback applications.                                                 analysis of ski jumpers based on eca-hrnet,” Scientific Reports, vol. 13,
                                                                                      04 2023.
   With a power consumption of 1.28 mW and a total system                        [20] J. Yu, Z. Liao, X. Ma, S. Qi, Z. Liang, Z. Wei, and S. Zhang, “Opti-
mass of 18.6 g, the results demonstrate the feasibility of                            misation of stable flight posture of ski jumping based on computational
integrating ultrasonic angle estimation into a ski boot in a                          fluid dynamics simulation technology,” Sports Biomechanics, 11 2023.
                                                                                 [21] C. Linnhoff, K. Hofrichter, L. Elster, P. Rosenberger, and H. Winner,
lightweight and unobtrusive form factor. The presented system                         “Measuring the influence of environmental conditions on automotive
provides a foundation for future development of ultrasonic                            lidar sensors,” Sensors, vol. 22, no. 14, 2022.
wearable solutions for ski edge angle estimation and boot                        [22] H. Brock and Y. Ohgi, “Assessing motion style errors in ski jumping
                                                                                      using inertial sensor devices,” IEEE Sensors Journal, vol. 17, no. 12,
inclination sensing in ski jumping.                                                   pp. 3794–3804, 2017.
                                                                                 [23] Z. Hua and P. Niu, “An intelligent monitoring method for multimodal
                                                                                      information of ski sports status based on cyber-physical system,” IEEE
                         ACKNOWLEDGMENT                                               Sensors Journal, vol. 25, no. 6, pp. 10 112–10 121, 2025.
  The authors would like to acknowledge SwissSki for pro-                        [24] Y. Li, L. Liu, L. Xing, J. Chai, and D. Sun, “Progress in ski jumping
                                                                                      technology based on biomechanical sport research methods,” Applied
viding the binding system used in the experimental recordings                         Sciences, vol. 14, no. 6, 2024.
with the integrated setup. The authors further thank Alexander                   [25] V. Bessone, J. Petrat, W. Seiberl, and A. Schwirtz, “Analysis of landing
Pointner for his support during the initial phase of the project                      in ski jumping by means of inertial sensors and force insoles,” Proceed-
                                                                                      ings, vol. 2, no. 6, 2018.
and for facilitating valuable contacts and exchanges.                            [26] J. Chardonnens, J. Favre, F. Cuendet, G. Gremion, and K. Aminian, “A
                                                                                      system to measure the kinematics during the entire ski jump sequence
                                                                                      using inertial sensors,” Journal of Biomechanics, vol. 46, no. 1, pp. 56–
                                R EFERENCES                                           62, 2013.
 [1] W. Müller, “Determinants of ski-jump performance and implications for      [27] G. Logar and M. Munih, “Estimation of joint forces and moments for the
     health, safety and fairness,” Sports medicine, vol. 39, pp. 85–106, 2009.        in-run and take-off in ski jumping based on measurements with wearable
 [2] W. Müller, “The Physics of Ski Jumping,” in Proceedings of European             inertial sensors,” Sensors, vol. 15, no. 5, pp. 11 258–11 276, 2015.
     School of High-Energy Physic. Geneva, Switzerland: CERN, 2005, pp.          [28] V. Bessone, J. Petrat, and A. Schwirtz, “Ski position during the flight
     269–278.                                                                         and landing preparation phases in ski jumping detected with inertial
 [3] O. Elfmark, G. Ettema, P. Jølstad, and M. Gilgien, “Kinematic De-                sensors,” Sensors, vol. 19, no. 11, 2019.
     termination of the Aerial Phase in Ski Jumping,” Sensors, vol. 22,          [29] J. Yu, X. Ma, S. Qi, Z. Liang, Z. Wei, Q. Li, W. Ni, S. Wei, and S. Zhang,
     no. 2, p. 540, Jan. 2022, number: 2 Publisher: Multidisciplinary Digital         “Key transition technology of ski jumping based on inertial motion unit,
     Publishing Institute.                                                            kinematics and dynamics,” BioMedical Engineering OnLine, vol. 22,
 [4] H. Schwameder, “Biomechanics research in ski jumping, 1991–2006,”                no. 1, p. 21, Mar 2023.
     Sports Biomechanics, vol. 7, no. 1, pp. 114–136, 2008.                      [30] FIS, “Specifications for competition equipment and commercial mark-
 [5] O. Elfmark, G. Ettema, and M. Gilgien, “Assessment of the steady glide           ings,” http://www.fis-ski.com, 2024, accessed: 2024-06.
     phase in ski jumping,” Journal of Biomechanics, vol. 139, p. 111139,        [31] F. Braghin, F. Cheli, S. Maldifassi, S. Melzi, and E. Sabbioni, Aerody-
     2022.                                                                            namics of Ski Jumping. New York, NY: Springer New York, 2016, pp.
 [6] W. Müller, “Performance factors in ski jumping,” in Sport Aerodynamics,         153–181.
     H. Nørstrud, Ed. Vienna: Springer, 2008, pp. 139–160.                       [32] J. Vodicar and B. Jost, “The factor structure of chosen kinematic
 [7] K. Seo, I. Watanabe, and M. Murakami, “Aerodynamic force data for                characteristics of take-off in ski jumping,” Journal of Human Kinetics,
     a v-style ski jumping flight,” Sports Engineering, vol. 7, pp. 31–39, 03         vol. 23, pp. 37–45, 2010.
     2004.                                                                       [33] W. Liu, F. Lu, X. Suo, and W. Tang, “Optimization of ski jumping in-run
 [8] M. Virmavirta, “Ski Jumping: Aerodynamics and Kinematics of Take-                posture using computational fluid dynamics,” Scientific Reports, vol. 15,
     Off and Flight,” in Handbook of Human Motion, B. Müller, S. I. Wolf,            no. 1, p. 25679, 2025.
     G.-P. Brueggemann, Z. Deng, A. McIntosh, F. Miller, and W. S. Selbie,       [34] P. N. Wells, “Physics of ultrasound,” in Ultrasonic exposimetry. CRC
     Eds. Cham: Springer International Publishing, 2017, pp. 1–21.                    Press, 2020, pp. 9–45.

AUTHOR et al.: PREPARATION OF PAPERS FOR IEEE TRANSACTIONS AND JOURNALS (MAY 2024)                                                                     11



[35] W.-Y. Tsai, H.-C. Chen, and T.-L. Liao, “An ultrasonic air temperature                               Marc Nölke is a certified trainer with the Ger-
     measurement system with self-correction function for humidity,” Mea-                                 man Olympic Sports Confederation (DOSB)
     surement science and technology, vol. 16, no. 2, p. 548, 2005.                                       and a former competitive ski jumper. He has
[36] G. S. Wong, “Speed of sound in standard air,” The Journal of the                                     worked as a trainer and performance special-
     Acoustical Society of America, vol. 79, no. 5, pp. 1359–1366, 1986.                                  ist for national ski jumping teams in Austria,
[37] K. G. Panda, D. Agrawal, A. Nshimiyimana, and A. Hossain, “Effects                                   Germany, Poland, Finland, and the USA. His
     of environment on accuracy of ultrasonic sensor operates in millimetre                               work combines practical high-performance train-
     range,” Perspectives in Science, vol. 8, pp. 574–576, 2016, recent Trends                            ing and rehabilitation experience with a mecha-
     in Engineering and Material Sciences.                                                                nistic analysis of biomechanics, sensor technol-
[38] B. Yamauchi, “All-weather perception for man-portable robots us-                                     ogy, and neurophysiological movement control.
     ing ultra-wideband radar,” in 2010 IEEE International Conference on                                  His professional focus is on the development of
     Robotics and Automation, 2010, pp. 3610–3615.                               test/retestable feedback and training systems for performance-oriented
[39] S. Zang, M. Ding, D. Smith, P. Tyler, T. Rakotoarivelo, and M. A.           and clinical applications.
     Kaafar, “The impact of adverse weather conditions on autonomous
     vehicles: How rain, snow, fog, and hail affect the performance of a
     self-driving car,” IEEE Vehicular Technology Magazine, vol. 14, no. 2,
     pp. 103–111, 2019.

                                                                                                         Michele Magno (Fellow, IEEE) is currently a
                                                                                                         Senior Scientist at ETH Zurich (Zurich, Switzer-
                                                                                                         land), in the Department of Information Technol-
                                                                                                         ogy and Electrical Engineering. Since 2020, he
                                                                                                         is leading the D-ITET center for project-based
                                                                                                         learning at ETH. He received his master’s and
                                                                                                         Ph.D. degrees in electronic engineering from the
                         Ivan Simeonov received a B.Sc. in biomedical                                    University of Bologna, Italy, in 2004 and 2010,
                         technology from CTU Prague in 2023. He is                                       respectively. He has been working at ETH since
                         currently pursuing a M.Sc. degree in biomedical                                 2013 and has become a visiting lecturer or pro-
                         engineering at ETH Zurich with a specialization                                 fessor at the University of Nice Sophia, Enssat
                         in bioelectronics. His current research interests       Lannion, University of Bologna, and Mid Sweden University. His current
                         include medical and biomedical device devel-            research interests include smart sensing, low-power machine learning,
                         opment, with a focus on photoplethysmography,           wireless sensor networks, wearable devices, energy harvesting, and
                         capnography, gas flow, and POC wearables.               low-power management techniques. He has authored over 280 publi-
                                                                                 cations in international journals and conferences, earning best paper
                                                                                 awards at IEEE conferences and recognition for industrial projects and
                                                                                 patents.




                                                                                                     Luca Benini (Fellow, IEEE) received the Ph.D.
                                                                                                     degree from Stanford University (Stanford,
                      Lukas Schulthess (Graduate Student Member,                                     USA). He holds the Chair of digital circuits and
                      IEEE) received the Swiss Certificate of Com-                                   systems at the ETH Zurich (Zurich, Switzer-
                      petence (EFZ) as an electronic technician in                                   land). He is a Full Professor at the University
                      2014. He received the B.Sc. and the M.Sc. de-                                  of Bologna (Bologna, Italy). His research inter-
                      grees in electronics engineering and information                               ests include energy-efficient parallel computing
                      technology from ETH Zurich (Zurich, Switzer-                                   systems, smart sensing micro-systems, and ma-
                      land), in 2020 and 2021, respectively. He is                                   chine learning hardware. He is a Fellow of the
                      currently pursuing a Ph.D. degree at ETH Zurich                                ACM and a Member of the Academia Europaea.
                      (Zurich, Switzerland). His research interests in-                              He is the recipient of the 2016 IEEE CAS Mac
                      clude ultra-low power and miniaturized self-               Van Valkenburg Award, the 2020 EDAA Achievement Award, and the
                      sustainable sensor nodes, wireless body area               2020 ACM/IEEE A. Richard Newton Award, and the 2023 IEEE CS E.J.
networks, and energy harvesting.                                                 McCluskey Award.




                                                                                                       Christoph Leitner (Senior Member, IEEE) is
                                                                                                       a Principal Investigator under the SNSF Am-
                         Hanna Mueller (Graduate Student Member,                                       bizione program at the Integrated Systems Lab-
                         IEEE) received the B.Sc. and M.Sc. and Ph.D.                                  oratory in the Department of Information Tech-
                         degrees in electrical engineering and infor-                                  nology and Electrical Engineering at ETH Zurich
                         mation technologies from ETH Zurich (Zurich,                                  (Zurich, Switzerland) since 2026, where he con-
                         Switzerland), in 2017, 2020, and 2025 respec-                                 ducted also his postdoctoral research under
                         tively. Her Ph.D. degree with the Integrated Sys-                             Prof. Luca Benini from 2023 to 2025. He re-
                         tems Laboratory focused on low-power systems,                                 ceived the Ph.D. degree in Biomedical Engineer-
                         wireless sensor networks and onboard intelli-                                 ing in 2022 and the M.Sc. degree in Mechan-
                         gence - especially for obstacle avoidance and                                 ical Engineering and Economics in 2006, both
                         localization of nano-drones.                            from Graz University of Technology (Graz, Austria). The focus of his
                                                                                 research is on human-centred sensing and cyber-physical systems,
                                                                                 with a particular emphasis on acoustics, signal processing and high-
                                                                                 frequency mixed-signal electronics for wearable and distributed sensing
                                                                                 and computing platforms.

