<!-- source: library/preprints/arXiv/2026/2026 - A Synchronized Multi-IMU Wearable System for Tracking of Joint-Angles in Sports Motion Analysis With Reference-Based Validation and Dynamic - Samarasekera et al.pdf -->
<!-- item: https://arxiv.org/abs/2607.26027 -->
<!-- authors: Thevindu Samarasekera; Praveen Rathnayaka; Sachintha Adhikari; Tharinda Navarathne; Mahela Pandukabhaya; Roshan Godaliyadda; Parakrama Ekanayake; Chanaka Senanayake; Vijitha Herath; Asela Ratnayake -->
<!-- machine conversion from the stored PDF via pdftotext, 2026-12-31; equations, tables and figures are NOT preserved - consult the PDF for those -->

# A Synchronized Multi-IMU Wearable System for Tracking of Joint-Angles in Sports Motion Analysis With Reference-Based Validation and Dynamic Task Characterization

                                          IEEE TRANSACTIONS ON INSTRUMENTATION AND MEASUREMENT                                                                                            1




                                                  A Synchronized Multi-IMU Wearable System for Tracking of
                                                 Joint-Angles in Sports Motion Analysis With Reference-Based
                                                                   Validation and Dynamic Task Characterization
                                                      Thevindu Samarasekera, Praveen Rathnayaka, Sachintha Adhikari, Tharinda Navarathne,
                                                Mahela Pandukabhaya, Graduate Student Member, IEEE, Roshan Godaliyadda, Senior Member, IEEE,
                                              Parakrama Ekanayake, Senior Member, IEEE, Chanaka Senanayake, Vijitha Herath, Senior Member, IEEE,
                                                                                   and Asela Ratnayake.
arXiv:2607.26027v2 [eess.SP] 7 Dec 2026




                                              Abstract—Reliable joint-angle measurement outside labora-                  accuracy, they require controlled environments, specialized
                                          tory environments is important for posture assessment and                      infrastructure, and substantial setup effort; while privacy issues
                                          technique analysis in sports and rehabilitation. Yet, wearable                 limit their scalability in real-world settings [2]. Wearable
                                          IMU systems being the most viable option in such applications
                                          remain constrained by drift, multi-sensor timing consistency,                  inertial sensors offer a low-cost and portable alternative, but
                                          practical validation, and cost-efficiency. This paper presents a               practical deployment remains challenging due to long-term
                                          synchronized, cost-efficient, modular IMU wearable platform and                drift, inter-sensor synchronization requirements, and sensitiv-
                                          an end-to-end pipeline for joint-angle estimation tailored to high-            ity to sensor placement. [3].
                                          dynamic sports motion analysis. The system combines high-rate
                                          sensing with robust local logging, a Real Time Clock (RTC)                        This work addresses these challenges by presenting a com-
                                          disciplined microsecond timestamping scheme for inter-node tim-                plete wearable instrumentation and processing framework for
                                          ing consistency, an adaptive indirect Kalman filter based (IKF)                multi-joint posture estimation in dynamic tasks. Our contribu-
                                          orientation estimator followed by relative-rotation joint-angle                tions are:
                                          extraction, high-pass drift mitigation, and range normalization.
                                          Reference-based validation was performed using a standardized                    • A cost-effective, multi-node wearable IMU platform with
                                          seated knee flexion-extension protocol, comparing the IMU-                         robust acquisition and logging for multi-joint motion
                                          derived knee trajectory against a markerless vision reference                      tracking.
                                          computed from YOLOv11. The proposed method reproduced
                                                                                                                           • An RTC-disciplined, microsecond-resolution timestamp-
                                          the expected 14-cycle structure and achieved low normalized
                                          error. Instrumentation performance was further assessed using                      ing and synchronization strategy designed for sustained
                                          a long-duration rigid-body hold (2 h 12 min), yielding near-zero                   inter-node timing consistency.
                                          drift rate (rdrift = 1.5 × 10−6 deg/min) and a practical noise-                  • A signal-processing pipeline that estimates segment ori-
                                          limited resolution of 0.6442◦ . Finally, the utility of the system                 entations using an adaptive indirect Kalman filter, com-
                                          was demonstrated on a high-dynamic clean & jerk task with five
                                                                                                                             putes joint angles from relative segment rotation, and
                                          participants (two professional and three amateur) performing five
                                          consecutive lifts per trial. The recorded elbow and knee angles                    mitigates drift using high-pass filtering.
                                          showed movement patterns associated with each stage of the                       • An experimental evaluation comprising reference-based
                                          lift, including rapid changes in joint angle. The participants also                assessment during standardized knee flexion-extension, a
                                          showed qualitative differences in the timing of these changes and                  long-duration rigid-body test for noise-based resolution
                                          in the smoothness and consistency of their joint-angle curves.
                                                                                                                             assessment and characterization of residual drift after
                                             Index Terms—Wearable IMUs, joint angle estimation, sensor                       filtering, and a weightlifting demonstration involving five
                                          fusion, adaptive indirect Kalman filter, time synchronization, drift               participants, which illustrates the system’s utility for cap-
                                          mitigation, human motion analysis, weightlifting.
                                                                                                                             turing multi-joint movement patterns, examining qualita-
                                                                                                                             tive differences between participants, and characterizing
                                                                    I. I NTRODUCTION                                         variation between repeated lifts.
                                             Reliable joint-angle measurement outside laboratory envi-                      This article extends our proceedings paper [4] while re-
                                          ronments is essential for posture assessment, technique anal-                  taining its hardware architecture. The extensions include TSF-
                                          ysis, and injury-risk related monitoring in sports and rehabili-               based synchronization with a shared host-time offset, experi-
                                          tation [1]. While optical motion-capture systems provide high                  mentally compared with the earlier round-trip method; joint-
                                             Manuscript submitted November 04, 2026.                                     angle extraction from relative rotation matrices rather than
                                             Thevindu Samarasekera, Praveen Rathnayaka, Sachintha Adhikari,              differences between segment Euler angles; and adaptive indi-
                                          Tharinda Navarathne, Mahela Pandukabhaya, Roshan Godaliyadda, Parakrama        rect Kalman filtering with explicit drift-mitigation processing.
                                          Ekanayake, and Vijitha Herath is with the Department of Electrical and
                                          Electronic Engineering, University of Peradeniya, Peradeniya, Sri Lanka. (e-   Further contributions include defined measurement conven-
                                          mail: e19344@eng.pdn.ac.lk).                                                   tions, reference-based knee-motion assessment, long-duration
                                             Chanaka Senanayake is with the Department of Manufacturing and Indus-       characterization of output variability and residual drift, and a
                                          trial Engineering, of Peradeniya, Peradeniya, Sri Lanka.
                                             Asela Ratnayake is with the National Hospital of Kandy, Kandy, Sri Lanka.   five-participant clean-and-jerk demonstration examining multi-
                                             The first three authors contributed equally to this work.                   joint measurement utility, qualitative participant differences,

IEEE TRANSACTIONS ON INSTRUMENTATION AND MEASUREMENT                                                                              2



and inter-trial variation.                                          movements, sensor placements, and populations. Moreover,
   The remainder of this paper is organized as follows: Sec-        sensor disposition and redundancy are also important design
tion II reviews related work; Section III talks about the           considerations in wearable sensing, with recent work on EMG-
measurand and performance metrics; Section IV describes             IMU multimodal systems showing how sensor configurations
the system design; Section V details the measurement model          can be optimized to reduce redundancy while preserving task-
and processing pipeline; Section VI presents reference-based        relevant information [17].
validation; Section VII explains the resolution and drift attenu-
ation performance; and Sections VIII–IX report dynamic-task         C. Fusion and Drift Mitigation
protocol and performance characterization.                             Sensor fusion in wearable motion capture typically com-
                                                                    bines gyroscope integration with accelerometer based incli-
                     II. R ELATED W ORK                             nation correction and, when available, magnetometer-based
                                                                    heading stabilization [18][19]. For IMU-only configurations,
  This section summarizes the most relevant prior work and
                                                                    robust Kalman-filter formulations and adaptive covariance tun-
existing approaches related to our study. The literature is
                                                                    ing have been investigated to improve roll and pitch estimation
grouped as Reference systems for joint-angle measurement,
                                                                    without relying on magnetometer measurements [20] [21].
Wearable IMU-based joint-angle estimation, Fusion and drift
                                                                    Adaptive attitude-estimation approaches for low-cost MEMS
mitigation, Multi-sensor synchronization and data integrity,
                                                                    IMUs have also been proposed to reduce attitude errors caused
and wearable motion capture devices for sports.
                                                                    by dynamic acceleration and magnetic disturbances, which is
                                                                    particularly relevant for wearable systems operating outside
A. Reference Systems for Joint-angle Measurement                    controlled laboratory environments [22]. For magnetometer
   Optical marker-based motion capture remains a common             free cases, kinematic constraints (e.g., approximate 2-DoF
laboratory reference for joint kinematics, but its accuracy is      joint models and range-of-motion constraints) can reduce long-
limited by soft-tissue artifact and marker placement variability,   term heading drift by exploiting anatomical coupling between
which can introduce task dependent joint-angle errors even          adjacent segments [23]. Drift mitigation can also be addressed
under controlled conditions [5]. Recent work has also for-          in downstream kinematics via constrained inverse-kinematics
malized marker-position uncertainty propagation into joint-         pipelines that can detect physiologically implausible orien-
angle uncertainty, helping quantify how “reference” errors          tations and reduce long-duration drift in joint trajectories
depend on marker configuration and affect the subsequent            [10]. Earlier work on upper-limb inertial measurement also
joint-angle calculation [6]. In parallel, validated markerless      demonstrated that drift in wrist and elbow motion estimates
video pipelines have matured into credible kinematic refer-         can be substantially reduced using Kalman filter based fusion
ence options for certain tasks, enabling lower-cost joint-angle     of accelerometer and gyroscope measurements [24].
estimation from smartphones or small camera setups with
                                                                    D. Multi-sensor Synchronization and Data Integrity
performance characterized against laboratory systems [7][8].
However, these systems typically require dedicated infras-             Accurate multi-joint kinematics and coordination analy-
tructure, careful calibration, and constrained environments,        sis require consistent timing across sensor nodes, as even
limiting their use for routine field deployment [2].                small inter-node timing offsets can distort event timing, phase
                                                                    relationships, and derived asymmetry measures, particularly
                                                                    in fast, impact-rich sports tasks [25][26]. Recent wearable
B. Wearable IMU-based Joint-angle Estimation                        research has demonstrated that high-accuracy synchronization
   In recent years, inertial measurement unit (IMU) based           can be achieved at the application layer over Bluetooth Low
wearable systems have emerged as a transformative alternative       Energy, with reported time-alignment errors ranging from sub-
to traditional optical motion capture technologies. A growing       millisecond to tens/hundreds of microseconds depending on
body of high-quality research demonstrates that IMU-based           platform and method design [27][28]. More broadly, high-
systems have evolved from experimental prototypes to reliable       precision synchronization remains an active instrumentation
motion capture solutions, particularly in applications such         problem in distributed measurement systems, with recent work
as rehabilitation monitoring, sports biomechanics, and daily        demonstrating progressive synchronization strategies capable
activity analysis [9][10]. There are a number of recent studies     of very high timing accuracy [29]. Beyond purely algorithmic
that support the claim that IMU-based wearable systems can          timestamp exchange, learning-based Bluetooth synchroniza-
produce joint-angle results that are comparable to optical          tion has been shown to correct time shifts across multiple
motion capture [11][12][13][14]. However, as noted in recent        wearable nodes and support synchronized high-rate motion
work, the lack of standardization across IMU-based wearable         capture [30][31]. These findings highlight that the advance-
systems continues to be a key limitation [15]. Another prac-        ment of inter-device synchronization techniques is critical to
tical limitation is that IMUs may shift relative to the body        unlocking the full potential of wearable IMU systems for
segment during movement, and recent work has explicitly             accurate, high-fidelity multi-joint motion analysis.
investigated detection and correction of such IMU movements
during joint-angle estimation [16]. Therefore, there is still       E. Wearable Motion Capture Devices for Sports
a need for standardized and generalizable IMU-based joint-            Sport-specific wearable motion capture must operate under
angle estimation methods that work reliably across devices,         higher dynamics than many clinical gait scenarios, with rapid

IEEE TRANSACTIONS ON INSTRUMENTATION AND MEASUREMENT                                                                               3



transitions, impacts, and large ROM that magnify sensitivity to         IV. S YSTEM OVERVIEW AND D ESIGN R ATIONALE
sensor placement, synchronization errors, and drift [2]. Recent       The system supports untethered, high-rate motion capture
concurrent validation studies of commercial inertial systems        with reliable storage and tight multi-node timing. Wi-Fi
in sport-relevant tasks (e.g., jump-landing and change-of-          enables free movement and streaming, while local logging
direction) show strong agreement for sagittal-plane waveforms       protects against wireless dropouts. A shared time base enables
but more variable agreement/error in frontal and transverse         accurate cross-sensor alignment for coordinated analysis. A
planes, reinforcing the importance of careful calibration and       summary comparing the proposed system with representative
interpretation of non-sagittal DOFs [14][32]. Similarly, sport-     commercial IMU motion-capture systems is given in Table I.
specific upper-limb validations (e.g., tennis strokes) provide
evidence on where wearable inertial kinematics is trustworthy
and where movement-specific dynamics can degrade accu-              A. Implementation of Hardware System
racy [33]. Systematic reviews in elite sports biomechanics             1) The Sensing and Central Processing Modules: The
summarize common methodological pitfalls (reference choice,         wearable is built around the Seeed Studio XIAO ESP32-S3 mi-
calibration, sensor placement and attachment, drift handling)       crocontroller (21 mm x 17.5 mm) with integrated Wi-Fi 802.11
and provide a framework for reporting validity/reliability          b/g/n. Motion sensing uses the Bosch Sensortec BMI120 6-
in ecological running assessments [34]. Collectively, these         axis IMU, whose selectable accelerometer (±2/4/8/16 g) and
findings highlight that, despite inherent challenges, wearable      gyroscope (±125 to ±2000 dps) ranges capture high-dynamic
IMU systems represent a powerful and practical tool for             athletic motions without saturation.
sport-specific motion analysis, enabling detailed kinematic            SPI provides low-latency IMU-MCU transfer, and the
assessment in dynamic, real-world environments beyond the           IMU’s 512-byte FIFO supports burst reads and batching to
constraints of laboratory-based methods.                            reduce data loss at high sampling rates.
                                                                       2) Reliable Local Data Storage and Synchronization: A
   III. M EASUREMENT O BJECTIVE AND P ERFORMANCE                    microSD card module on the SPI bus provides non-volatile
                         M ETRICS                                   local logging to preserve data during temporary Wi-Fi inter-
  This section defines the measurand produced by the pro-           ruptions. Each node uses a DS3231 RTC with a temperature-
posed wearable instrumentation, the associated coordinate/sign      compensated crystal oscillator (TCXO) to generate stable
conventions, and the performance metrics reported in the            timestamps and improve cross-node synchronization, support-
remainder of the manuscript.                                        ing data integrity and temporal consistency across sessions and
                                                                    modules.
A. Measurand Definition and Derived Posture Variables                  3) Ergonomic Design and Power Management: The device
   The primary measurand is the joint flexion/extension angle       uses a 3.7 V, 800 mAh Li-Po battery for extended operation
about the dominant hinge axis for sagittal-plane motion, es-        during active Wi-Fi streaming and recharging in approximately
timated from the relative orientation of proximal and distal        6 hours. The enclosure uses a PLA body (RF transparent for
IMU-instrumented segments. For a given joint, the proximal          wireless performance) with an aluminum backplate for rigidity
and distal segment orientations are denoted by Cp (t) and           and passive heat dissipation.
Cd (t), respectively. The relative rotation is                         4) Cost Benchmarking Against Commercial Solutions:
                                                                    Whole device setup contains 10 main modules and each sup-
                   Crel (t) = Cp (t)⊤ Cd (t),                (1)
                                                                    ports a maximum of two external IMUs to connect through its
from which a scalar hinge-angle component is extracted              built-in connector, with the total sensor count scalable from 1
(Section V-E). We report the joint-angle trajectory as θ(t),        to 30 to suit varying measurement requirements. The complete
with the final drift-mitigated, range-normalized output denoted     full-body setup costs approximately $600 USD, supposing
θfinal (t).                                                         effective cost of approximately $20 USD for a single node,
   These joint-angle time series support downstream posture         significantly undercutting commercially available alternatives
and technique variables, including ROM, stage-dependent ex-         ranging from $2,000 USD to $30,000 USD [35], [36] (a de-
trema/timing features, and steadiness metrics during quasi-         tailed cost and configuration comparison against representative
static holds.                                                       commercial IMU systems is given in Table II ), making this
                                                                    full-body IMU system a cost-effective solution. [37], [38], [9].
B. Reported Performance Metrics
   Performance is characterized at both the reference-              B. Data Management and Software System Architecture
validation level (standardized motion), long duration test on
a rigid body, and the dynamic multi-joint task level (clean &          1) Real-Time operating system (RTOS): Firmware runs on
jerk), using the following metrics.                                 FreeRTOS with priority based preemption. Sensor acquisition
     Reference-based accuracy (standardized motion): When           is prioritized to maintain consistent sampling, and SD logging
a vision-derived                                                    is prioritized over TCP transmission to preserve data dur-
               q reference is available (Section VI), we report:   ing transient link interruptions. FIFO queues decouple high-
                  1
                    PK                           2
   • RMSE:       K    k=1 θIMU (k) − θref (k) ,                     rate acquisition from slower consumer tasks, and mutexes
              1
                PK
   • MAE: K        k=1 θIMU (k) − θref (k)     ,                    prevent race conditions on shared resources. The integration
            1
               P K                          
   • Bias: K     k=1   θ IMU (k) − θ ref (k)  ,                     of the TCP protocol is stable that enables wireless data

IEEE TRANSACTIONS ON INSTRUMENTATION AND MEASUREMENT                                                                                                       4



                                                                  TABLE I
                                  S UMMARY OF FEATURE COMPARISON OF SELECTED IMU MOTION - CAPTURE SYSTEMS .


System            Sensor count         IMU          Sampling rate          Wireless (protocol;     Battery life     Notable features
                                       type                                range; latency)

Our proposed      1–30 (26 used in     6-axis       100 Hz                 Wi-Fi; 65m              More than 10 h Local microSD logging, modular,
system            study)                                                                                          reusable nodes
Xsens DOT         Modular, sold        9-axis       120 Hz record / 60     Bluetooth 5.0+; 25 m    8h               IP68; mobile/PC SDK
                  individually                      Hz stream
Xsens Awinda      17 wireless          9-axis       60 Hz                  Proprietary RF; 25 m;   12 h             Magnetic-disturbance tolerant;
                                                                           30 ms                                    dongle-based
Xsens Link        17 + 1 prop sensor   9-axis       240 Hz                 Wi-Fi; 150 m; 20 ms     4 h internal + 8 Magnetic immunity; on-body recording
                                                                                                   h hot-swap       (50 h); finger-tracking compatible
Noitom            Up to 27             9-axis       ∼100 Hz                Wireless; compact       Not specified    Compact and portable; full-body +
Perception                                          (historical)           range                                    finger tracking
Neuron 3
STT Systems       Modular, scalable    9-axis       Not exposed            Wireless; not exposed   Not specified    Body tracking and biomechanical
iSen                                                                                                                analysis; integrated software suite
Noraxon           Up to 16             9-axis       400 Hz (typical)       Proprietary wireless;   Not confirmed    Full-body 3D joint kinematics; clinical,
Ultium Motion                                                              not confirmed                            research and ergonomics use
Shimmer3 IMU Modular, 1–15+ per 9-axis              Configurable (up to Bluetooth; ∼10–20 m        Several hours    Open SDK (MATLAB, LabVIEW,
             kit                                    several hundred Hz)                            (rechargeable)   Python); raw data access




Fig. 1. Custom 26-node IMU-based full-body motion capture system: system architecture overview showing key hardware components, (schematic circuit
diagram, exploded view of the modular node enclosure, and system worn by a participant in a real-world configuration.



                           TABLE II                                              data integrity, and reliable real-time communication in multi-
    C OMMERCIAL C OST C OMPARISON OF S ELECTED IMU S YSTEMS                      sensor deployments.
                                                                                     2) High Fidelity Wireless Framework and Logging: Local
 System / Model           Manufacturer          Estimated Market Cost ($)
                                                                                 logging uses the SdFat library for fast SD access. To reduce
 Xsens DOT                Movella / Xsens                   150–295 / sensor
 MVN Awinda               Movella / Xsens                    15,000–25,000+
                                                                                 non-deterministic flash delays, we use double-buffered, sector-
 MVN Link                 Movella / Xsens                    15,000–35,000+      aligned writes so one buffer is written while the other is
 Perception Neuron 3      Noitom                                 1,499–3,999     filled, enabling continuous logging. For wireless streaming,
 iSen (STT-IWS)           STT Systems                         11,202–20,164
 Ultium Motion            Noraxon                            15,000–40,000+      TCP provides reliable, in-order delivery with error checking.
 Shimmer3 IMU             Shimmer Sensing                          482–7,925     A Batch and Timestamp Jitter Reduction Method assigns
 Our proposed system                                                  ≈ 600
                                                                                 high-resolution timestamps at acquisition, buffers samples, and
                                                                                 transmits uncoded batches; the receiver reconstructs the stream
                                                                                 using only these trusted timestamps to achieve a jitter-reduced
transfer, guaranties stable delivery of packets, and sequenced                   profile.
communication between the device and the remote server.                              3) Microsecond-Precision Time Synchronization with RTC
Overall, the architecture targets deterministic operation, high                  and Network Time Stamps: Fig. 3 illustrates the synchroniza-

IEEE TRANSACTIONS ON INSTRUMENTATION AND MEASUREMENT                                                                                            5



                                                                                  is copied directly from the reference node to every other node
                                                                                  in the group. Each node’s device time is then given by:
                                                                                                 devicetime (t) = TSF(t) + offset             (3)
                                                                                     Because every node uses the same offset value rather than
                                                                                  an independently estimated one, the round trip error contained
                                                                                  in the offset appears identically in every node’s device time.
                                                                                  When comparing the device time of any two nodes A and B:
                                                                                   devicetime,A (t) − devicetime,B (t) = TSFA (t) − TSFB (t) (4)
                                                                                     The offset term cancels out since it is common to both
Fig. 2. Dual-core firmware architecture of the ESP32-S3 microcontroller,          sides. The round trip error is therefore no longer a source of
illustrating FreeRTOS task prioritisation across Core 0 (Application and
Communications) and Core 1 (Real-Time Critical sensor acquisition), with          disagreement between nodes. What remains after cancellation
inter-task communication via queues and semaphores.                               is the disagreement between two TSF hardware counters, both
                                                                                  corrected from the same access point’s beacon signal, which is
                                        Client                    Server          small compared to network induced round trip error. This was
                                                                                  verified across synchronization trials and compared with the
                                        T1
                                                  reque
                                                       st: T                      original RTT only method (Fig. 4). With RTT alone, the per
                                                            1

                                                                       T2         trial mean absolute cross device offset varied widely between
             Tfinal = RTT + T
                            rtc
                                  RTT                                  T3         synchronization events, from 38.2 µs to 5.4 ms. With the
                     2                                                            revised method it stayed within 11.6 to 22.3 µs.
                                                             T3
                                        T4           nse: T2
                                                 respo
                                                                                     Between synchronization events, no further round trips are
                                                                                  required each node continues reading its own free-running TSF
                                                                                  counter and adding the stored offset. The DS3231 RTC and
Fig. 3. Four-timestamp synchronization protocol between the wearable IMU          the local oscillator are retained so that timing consistency is
node (client) and server (host), used to estimate network round-trip latency      maintained if WiFi is temporarily unavailable.
and correct the onboard RTC and microsecond counter for sub-millisecond
inter-node timing consistency.[4]                                                    V. M EASUREMENT M ODEL AND S IGNAL P ROCESSING
                                                                                                             P IPELINE
tion procedure. The server sends a reference time, while the                         This section describes the measurement model and the
node records local timestamps t1 and t4 and receives server                       signal-processing pipeline implemented to estimate joint-angle
timestamps t2 and t3 . These four timestamps are used to                          trajectories from synchronized IMU recordings. The pipeline
estimate round-trip delay and correct the RTC plus the internal                   converts raw 6 Degrees of Freedom (DoF) IMU streams
microsecond counter. This hybrid RTC-timestamp method                             (3-axis accelerometer and 3-axis gyroscope per sensor) into
reduces network-latency error and maintains sub-millisecond                       segment orientations using an indirect Kalman filter (IKF),
inter-node timing consistency.                                                    computes relative segment rotation at each joint, extracts a
   This round trip estimate is more accurate when the outbound                    scalar flexion/extension component, and applies drift mitiga-
and return network delays are equal. On WiFi, this assumption                     tion and range normalization to produce the final output used
sometimes does not hold. The resulting error is a fixed bias                      throughout this manuscript.
rather than random jitter, so it is not reduced by resyn-
chronizing more frequently. To fix this, the synchronization                      A. Coordinate Frames
procedure was upgraded to align nodes using the IEEE 802.11                          As can be seen in Fig. 5, we define the following coordinate
Timing Synchronization Function (TSF). The TSF counter is                         frames:
a free-running hardware value with no relation to real-world                         • Sensor (body) frame {B}: the local coordinate frame of
date/time.                                                                             each IMU (accelerometer/gyroscope axes).
   Since TSF carries no real-time information, the round trip                        • Earth frame {E}: a gravity-referenced frame used for
exchange with the host is still required. However, instead of                          attitude representation and correction.
independently correcting every node’s clock, a single reference                      • Segment frames {Sp } and {Sd }: proximal and distal
node is used to establish the correct PC time. This is done by                         segment orientations inferred from IMUs mounted on the
taking the best result out of several trials, on the reasoning that                    corresponding segments.
a shorter round trip is less affected by network congestion.
Immediately after, the reference node’s TSF value is read in                      B. IMU Measurement Equations
the same exchange, so that both readings describe the same                           Each IMU provides a 3-axis angular rate measurement
instant. The offset between the two is then computed as:                          (ωm,k ) and a 3-axis specific force measurement (am,k ). A
                                                                                  standard discrete-time measurement model is:
                         offset = PCtime − TSFref                           (2)
                                                                                                ωm,k = ωk + bk + nω,k ,                       (5)
   Here, PCtime refers to the time of the PC. The offset is not
                                                                                                am,k = C⊤
                                                                                                                                
recalculated by every node from its own round trip. Instead, it                                         k     ag + alin,k + na,k ,            (6)

IEEE TRANSACTIONS ON INSTRUMENTATION AND MEASUREMENT                                                                                                         6




Fig. 4. Cross device timing offset over 15 synchronization trials for the original RTT method and the revised RTT+TSF method. Boxes show the median and
interquartile range, whiskers extend to the most extreme trial within 1.5×IQR, and dots are individual trials. (a) Mean absolute offset (log scale), (b) offset
standard deviation, (c) offset spread.



                               z                                                 D. Fusion Approach
                   y               x
                                                                                    Segment orientation for each IMU stream is estimated using
                                                                                 an indirect Kalman filter (IKF), which propagates attitude via
                                                                                 gyroscope integration and corrects using the accelerometer-
                                                                                 derived gravity direction while estimating gyroscope bias. At
                  z
                                                                                 each sample, one IKF step outputs an updated quaternion, bias
                           y                   z      y                          estimate, and rotation matrix Ck . The IKF implementation
                                                                                 follows Pandukabhaya et. al.[39]. The state and error-state are
                       x                              x                                                           
                                                                                                                  q̂
                                                                                                           xk = k                            (7)
                                                                                                                   b̂k
                                                                                                                      
                                                                                                                  δθk
Fig. 5. Coordinate frames considered. Sensor (body frame, Earth frame, and                                x̃k =                              (8)
                                                                                                                 ∆b̂k
Segment frames (proximal and distal)
                                                                                    The continuous time state equations used are:
                                                                                                                       
                                                                                                                  q̄(t)
where ωk is the true angular rate in {B}, bk is gyroscope                                               x(t) =
                                                                                                                 b(t)
bias, ag is gravitational acceleration in {E}, alin,k is linear
acceleration in {E}, and nω,k , na,k denote measurement noise.
Here, Ck is the rotation matrix.                                                                             1
                                                                                                      ˙ =
                                                                                                     q̄(t)     (ωm − b − nr ) q̄(t)                        (9)
                                                                                                             2
                                                                                                        ḃ = nw                                          (10)
C. Assumptions                                                                      Propagation and update equations are the same as those in
                                                                                 M. Pandukabhaya et. al.[39]. Additionally, if an accelerometer
   The pipeline relies on the following assumptions:                             sample is invalid (non-finite or near-zero norm), it is replaced
   • Rigid attachment: each IMU is rigidly mounted to its                        by an initial gravity vector from the earliest valid sample to
     corresponding segment.                                                      prevent filter instability.
   • Gravity-referenced correction: Accelerometer measure-                             a) Adaptive accelerometer weighting: During rapid seg-
     ments provide a tilt reference when their specific force                    ment motion, the accelerometer measures specific force that
     is sufficiently consistent with gravity. Their contribution                 includes linear acceleration. Consequently, its measured di-
     to the IKF update is reduced through the adaptive mea-                      rection may not provide a reliable gravity reference during
     surement covariance described in Section V-D when the                       the drive and jerk phases. To reduce the influence of such
     measured magnitude departs from the calibrated gravity                      measurements, the accelerometer covariance in the IKF update
     reference.                                                                  is adjusted independently for each IMU and sample.
   • Uniform sampling: processing assumes Ts = 0.01 s                               An initial gravity-reference vector gref is estimated from the
     (100 Hz).                                                                   first 200 samples, preferentially using samples with angular

IEEE TRANSACTIONS ON INSTRUMENTATION AND MEASUREMENT                                                                                         7



speed no greater than 5◦ /s. The departure of the measured
acceleration magnitude from this reference is
                   dk = |∥am,k ∥ − ∥gref ∥| .                (11)
The excess beyond a noise-dependent deadband is
  ek = max(0, dk − d0 ),          d0 = max(0.25 m/s2 , 3σa,0 ),
                                                              (12)
                                                                     Fig. 6. Right knee angle variation extracted from IMU data using high pass
where σa,0 is the greater of the baseline accelerometer noise        + range shift method
parameter and the estimated variability of acceleration magni-
tude in the initial calibration samples. The effective accelerom-
eter standard deviation and measurement covariance are
              h          q               i
 σa,k = min 5 m/s2 , σa,0     2 + (γe )2 ,
                                      k
                                                           2
                                                 Ra,k = σa,k  I3 ,
                                                              (13)
with γ = 1 in the present experiments.
   The accelerometer innovation is weighted through the
Kalman gain,                                                         Fig. 7. Right knee angle variation extracted from IMU data using KL/SSA
                                                 −1                 method
             Kk = Pk− Hk⊤ Hk Pk− Hk⊤ + Ra,k          .        (14)
When the measured acceleration magnitude departs suffi-
                                                                          Drift mitigation: The integration of gyroscope bias
ciently from the gravity reference, increasing Ra,k reduces the
                                                                     through the IKF results in a slow drift being accumulated
influence of the accelerometer correction. Orientation is then
                                                                     overtime. To attenuate slow drift, while preserving rapid move-
propagated primarily using the gyroscope until the acceleration
                                                                     ment components, the pipeline applies a Butterworth high-
returns toward the reference range. The update is down-
                                                                     pass filter to the unwrapped flexion sequence (order 2, cutoff
weighted rather than disabled.
                                                                     fc = 0.05 Hz), producing θ̃kHP . The value of fc = 0.05 Hz
                                                                     was selected by sweeping fc from 0.01 Hz to 1 Hz to
E. Joint Angle Estimation
                                                                     find an optimal mitigation of drift. The high-pass filter was
   Joint angles are estimated using one proximal and one distal      applied in an offline post-processing manner using zero-phase
IMU per joint. For each joint and time index k:                      forward–backward filtering. The same offset removal and
      Relative rotation: At time k, segment orientation is           mapping in (17)-(18) are then applied to obtain an intermediate
represented by a rotation matrix Ck ∈ R3×3 . Ck is a proper          high-pass angle. A constant shift s then maps the waveform
rotation (orthonormal with det(Ck ) = +1). The proximal-to-          into a target physiological range (default [40◦ , 175◦ ]) without
distal relative rotation is                                          changing its shape:
                      Crel,k = C⊤
                                p,k Cd,k .                   (15)
                                                                                               θkfinal = θ̃kHP − s.                       (19)
From Crel,k , a scalar flexion component is extracted. In
the validation and case study(as shown in sections VI, VII,          In the implementation, s is chosen from the extrema-based
VIII, and IX) this component is one xyz Euler component,             lower/upper bound shifts (using their midpoint), with a fea-
converted to degrees, and multiplied by a joint-specific sign        sibility flag indicating whether a shift-only operation can
to enforce consistent flexion direction. Or else, a dimension        satisfy both bounds; if not, the midpoint shift is still applied
reduction method such as PCA can be used to obtain a                 (optionally followed by clipping). The resulting θkfinal is the
specific dominant rotation component. The resulting sequence         primary joint-angle estimate used in this manuscript.
is wrapped to (−180◦ , 180◦ ].                                             Validation using KL Transform: For diagnostic compari-
     Phase unwrapping: The wrapped sequence is unwrapped             son, a Karhunen-Loève/Singular Spectrum Analysis (KL/SSA)
to obtain a continuous flexion signal:                               detrending path is also implemented. The agreement between
                                                                     the KL/SSA result (Fig. 7) and the high-pass-based estimate
                    θ̃k = unwrap θkwrap
                                         
                                                         (16)        (Fig. 6) serves as an internal consistency check that the dom-
     Initial offset removal: An initial window of N0 samples         inant motion structure is preserved under two drift-mitigation
is used to remove a constant offset. Absorbs fixed mounting          approaches. Reference-based validation against an external
offsets and the initial pose reference; optional and used when       standard is reported separately in Section VI.
needed:
                                       N0
                                    1 X                                 VI. R EFERENCE -BASED D EVICE VALIDATION U SING
                     θkbend = θ̃k −        θ̃j             (17)
                                    N0 j=1                                          S TANDARDIZED M OTION
     Mapping to an anatomical-like angle convention: A                 This section presents the reference-based validation of the
configurable base angle maps the bend signal to an anatomical-       proposed device and signal-processing pipeline. The validation
like angle:                                                          was performed against a computer-vision-based reference in
                    θkraw = θbase − θkbend               (18)        order to assess whether the wearable system can reliably

IEEE TRANSACTIONS ON INSTRUMENTATION AND MEASUREMENT                                                                                                 8




                    Knee Flexed           Knee Extended
                                                                            Fig. 9. Vision-derived right-knee angle θCV (t) computed from YOLOv11 2D
                                                                            keypoints (hip-knee-ankle) during the standardized seated flexion–extension
Fig. 8. Device Validation through Knee Flexion and Extension. Images are    trial.
frames of video captured at an angle perpendicular to the plane of motion


capture the temporal variation and waveform structure of joint-                   Reference uncertainty considerations: The vision-derived
angle motion. The objective of this validation is therefore not             knee angle θCV is a 2D image-plane quantity and is sensitive
to establish absolute-angle accuracy, but to evaluate shape-                to out-of-plane motion, camera perspective/parallax, and key-
based agreement, including the preservation of cycle structure,             point noise, particularly near full extension. Accordingly, θCV
phase behaviour, and dominant kinematic patterns in the                     is treated as a practical reference for approximately planar
measured joint-angle trajectory.                                            motion rather than an error-free ground truth.

A. Experimental Setup and Standardized Motion Protocol
  A standardized right-knee flexion-extension protocol                      C. Quantitative Comparison Metrics
(Fig. 8) was used to validate the IMU-based wearable                              Normalization: Since the IMU and video derived knee
pipeline against a vision-derived reference. The subject,                   angles span different ranges, both trajectories were max-
seated with both feet on the floor, repeatedly extended                     normalized to [0, 1] to enable shape-based comparison.
and flexed the right leg for 14 cycles. The motion was                            Time-base alignment: The IMU and video signals are
predominantly sagittal-plane, with the camera approximately                 sampled at different rates (100 Hz vs 30 Hz). One trajectory
perpendicular to the plane of motion.                                       is resampled to the other’s time base using linear interpolation.
  Video was recorded at 30 fps, while inertial data were                    A residual temporal offset ∆t0 between θIMU and θCV is
collected from thigh (proximal) and shank (distal) IMUs at                  estimated using cross-correlation (or peak alignment) and
∆t = 0.01 s (100 Hz). The objective is to compare the wear-                 compensated prior to error computation.
able knee-angle time series with the knee angle computed from                     Error metrics: After alignment, the instantaneous error
video-based pose estimation during this controlled single-joint             is
motion.
                                                                                          e(k) = θIMU,norm (k) − θCV,norm (k),                    (21)
B. Reference Signal Extraction Using Video-Based Pose Esti-
mation                                                                      and we report RMSE, MAE and Bias as shown in section
                                                                            III-B; where K is the number of aligned samples.
   The video reference was computed using a YOLOv11 pose-
                                                                                 Check for Qualitative Agreement: Aligned trajectories
estimation model [40], which outputs 2D pixel coordinates
                                                                            are also inspected for agreement in onset/offset, number of
and confidence values for each detected keypoint per frame
                                                                            cycles, and phase. Systematic differences are interpreted in
[41]. For each frame k, the right hip, right knee, and right
                                                                            the context of reference uncertainty and measurand definition.
ankle keypoints were extracted, and frames with low keypoint
confidence were removed using a threshold τc = 0.5 applied
to all three joints.                                                        D. Validation Results and Interpretation
   The right-knee angle was then computed in the image
plane as the inter-segment angle between the thigh and shank                   All IMU results correspond to the final high-pass + range-
vectors:                                                                    shift estimate shown in Fig. 6. These results were compared
               v1 (k) = phip (k) − pknee (k)                                to the computer vision output as below.
                                                                                  Trajectory comparison (shape agreement).: Fig. 9 and
               v2 (k) = −pankle (k) − pknee (k)
                                       ⊤
                                                                   (20)    Fig. 6 show the vision-derived and IMU-derived knee-angle
                            −1 (v1 (k)) (v2 (k))                            trajectories for the 14-cycle trial. When observed side-by-side,
              θCV (k) = cos
                                ∥v1 (k)∥ ∥v2 (k)∥                           the agreement in the dominant waveform shape and cycle
where phip (k), pknee (k), and pankle (k) denote 2D pixel                   structure can be seen; indicating that the wearable pipeline
coordinates of the corresponding keypoints in frame k. Angles               captures the primary kinematic signature of the standardized
were converted to degrees. Missing frames due to confidence                 motion.
gating were filled by linear interpolation, and the resulting                     Quantitative error summary: Table III summarizes
trajectory was smoothed using a Savitzky-Golay filter (window               RMSE, MAE, and bias after normalization and time based
length 11 frames, polynomial order 3).                                      alignment.

IEEE TRANSACTIONS ON INSTRUMENTATION AND MEASUREMENT                                                                               9



                            TABLE III                                  Thus, as σ = 0.3221◦ , δθres = 0.6442◦ . In sport-specific
     S UMMARY OF VISION - REFERENCE VALIDATION METRICS FOR          validations of wearable IMU kinematics, typical joint-angle
           STANDARDIZED KNEE FLEXION – EXTENSION .
                                                                    errors are in the order of several degrees [14]. For example,
              Metric    Value           Notes                       in tennis, tolerable angle error magnitudes are around 5 − 10◦
              RMSE      0.2515   over aligned interval
                                                                    for elbow angles [45], reinforcing that our δθres is far below
              MAE       0.2231   over aligned interval              typical sports measurement errors and therefore supports de-
              Bias     -0.0386   mean(θIMU − θCV )                  tecting subtle technique-related changes.


     Sources of discrepancy (interpretation of error): Differ-      B. Long-duration Stability and Drift Accumulation
ences are expected due to (i) limitations of the vision reference      As explained in section V-E, we use a high-pass filter based
and (ii) modality-specific measurand definitions. The sources       method to address the issue of slow drift accumulation. This
for discrepancies are as follows:                                   drift mitigation provides long-duration stability for the device
   • 2D projection effects: Out-of-plane motion and perspec-        to measure joint angles continuously for a long period of
     tive/parallax can bias θCV , especially near full extension.   time, which is very important in sports-like dynamic mo-
   • Keypoint noise: Residual localization error may perturb        tion analysis. The long-duration stability was evaluated using
     extrema despite confidence gating and smoothing (Sec-          quasi-static baseline windows at the beginning and end of
     tion VI-B).                                                    the long-duration hold test described above. The initial and
   • Different measurand definitions (2D vs 3D definition):         final baselines were defined as the first and last 150 s of the
     The reference uses a 2D inter-segment angle, while the         recording, respectively.
     wearable uses a 3D relative rotation with one Euler               Let θ(t) denote the measured elbow-angle trajectory. We
     component, so axis/alignment differences can shift am-         computed the baseline means θ̄initial and θ̄final (and corre-
     plitudes.                                                      sponding standard deviations) over the initial and final win-
   • Sampling rate/alignment limits: Resampling and resid-          dows. Drift was summarized by the baseline mean shift
     ual offsets (video-frame/IMU-sample scale) can introduce                         ∆θdrift = θ̄initial − θ̄final ,          (23)
     local phase error in steep-slope regions.
     Validation conclusion: Overall, the standardized-motion        and the time-normalized drift rate
experiment showed that the pipeline captured the 14-cycle                                    ∆θdrift
knee flexion–extension pattern in the tested subject. The                           rdrift =           (deg/min),              (24)
                                                                                             T /60
comparison assessed normalized waveform agreement with a
                                                                    where T is the total recording duration in seconds.
vision-derived reference. These findings provide preliminary
                                                                       The results yielded θ̄initial = 115.702◦ and θ̄final =
evidence of motion-tracking feasibility for this controlled task,
                                                                    115.702◦ , corresponding to ∆θdrift = (1.99 × 10−4 )◦ and
but do not establish absolute-angle accuracy, performance
                                                                    rdrift = 1.5 × 10−6 deg/min. These values indicate near-
across participants, or accuracy during highly dynamic move-
                                                                    complete suppression of long-term drift over multi-hour du-
ments.
                                                                    rations, supporting the suitability of the proposed processing
 VII. I NSTRUMENTATION P ERFORMANCE OF THE D EVICE                  chain for long recordings without requiring re-zeroing.
                       AND A LGORITHM
   This section analyzes the sensing performance of the device      C. Computational Performance and Scalability
through its resolution, while also investigating drift mitigation      The computational performance of the node firmware was
effectiveness. The evaluation is carried out using a long-          evaluated using built-in timers during 30 s recordings at
duration rigid-body hold experiment; where the elbow of the         100 Hz. Tests were conducted with 1, 2, 5, and 8 nodes,
rigid body was constrained at approximately 115◦ for 2 hours        with 30 trials for each configuration. Each node recorded data
and 12 minutes.                                                     to its own SD card, following the same setup used in field
                                                                    experiments.
A. Resolution                                                          The average sensor read time was approximately 160 µs
     Noise-limited practical resolution: To quantify a practical    across all configurations, with a maximum of 318 µs. The
(noise-limited) resolution, we used the above mentioned long        average sensor read time accounted for less than 2% of the
duration hold test. Once the elbow angle was obtained, the          10 ms sampling period. The average sampling-cycle time was
standard deviation (σ) of the elbow angle for the entire 2          between 0.47 and 0.49 ms. The average CPU usage remained
hours and 12 minutes was calculated. Using that, the practical      below 5% on each core. The system maintained an average
resolution (δθres ) was calculated through equation 22.             sampling rate of 100 Hz, with no sensor read errors or lost SD
   We define the practical resolution as a 2σ noise band,           records. The maximum recorded heap usage was 235.9 KiB
                                                                    out of the available 273.8 KiB.
                       δθres ≜ 2 σpooled                     (22)
                                                                       All buffers were allocated with fixed sizes. Therefore, the
This follows the common metrological use of a k = 2 coverage        processing required for each sample depends only on the
factor, where ±2σ gives approximately 95% coverage under            number of IMUs connected to a node, and not on the total
near-normal scatter [42], [43], [44].                               number of nodes in the system. For M IMUs connected to a

IEEE TRANSACTIONS ON INSTRUMENTATION AND MEASUREMENT                                                                                                     10



                           TABLE IV
   N ODE P ERFORMANCE W ITH 1, 2, 5, AND 8 N ODES R ECORDING AT
                            100 H Z

        Metric                      1 node 2 nodes 5 nodes 8 nodes
        Sensor read, mean (µs)      160.0   160.2    160.2   160.4
        Sensor read, max (µs)        297     299      318     302
        Sampling cycle, mean (ms)   0.474   0.488    0.471   0.472
        Cycles over budget (%)       0.79    0.78     0.78    0.78
        CPU core 0, mean (%)         3.73    3.84     3.97    4.08
        CPU core 1, mean (%)         4.49    4.53     4.12    3.91
        Heap used, max (KiB)        190.4   190.4    235.9   235.9
        Lost SD records                0       0        0       0


                          TABLE V                                             Fig. 10. Stages of the clean and jerk lift used for the dynamic-task protocol:
         PARTICIPANT DEMOGRAPHICS AND EXPERTISE LEVEL                         (1) base, (2) start, (3) clean, and (4) jerk.

 Participant       Expertise          Sex       Age (yrs)    Height / Mass
 Professional 1    National-level     Male      22           170 cm / 65 kg   placement during each trial is shown in Figure 11a and 11b.
 Professional 2    National-level     Female    23           160 cm / 49 kg   Each participant completed two trials, with five consecutive
 Amateur 1         Amateur            Male      21           166 cm / 61 kg
 Amateur 2         Amateur            Male      22           174 cm / 72 kg   lifts per trial, performed at a self-selected comfortable pace.
 Amateur 3         Amateur            Male      22           178 cm / 69 kg
                                                                              C. Trial Selection for Analysis
node, the processing complexity is O(M ) per sampling cycle                      Only one trial per participant was retained for the analysis
and is independent of the total number of nodes.                              except in section IX-B. The retained trial was selected as
   Similar per node performance was observed with 1, 2, 5,                    the best of the two based on clear completion of all five
and 8 nodes, as shown in Table IV. The sensor read time                       lifts, reducing bias from incomplete motion sequences in
and CPU usage remained nearly unchanged as the number                         subsequent characterization and stage-wise comparisons.
of nodes increased. This indicates that adding more nodes
does not significantly increase the computational load on                     D. Clean and Jerk Stages
individual nodes. Since all nodes communicate with the host,                     For interpretability, each lift was segmented into four canon-
the total network traffic for commands, live streaming, and file              ical stages (Fig. 10):
downloads is expected to increase with the number of nodes.
                                                                                 1) Base: initial upright posture with the barbell held prior
  VIII. E XPERIMENTAL P ROTOCOL FOR DYNAMIC TASK -                                   to initiating the lift.
                      C LEAN AND J ERK                                           2) Start: descent and setup phase leading into the explosive
                                                                                     pull.
   This section describes the experimental protocol used to                      3) Clean: acceleration and receipt of the barbell at the
evaluate the proposed wearable joint-angle instrumentation                           shoulders (rack position).
under a highly dynamic, multi-joint movement: the clean                          4) Jerk: dip-and-drive and overhead stabilization.
and jerk (C&J). The C&J was selected because it includes
                                                                              These stages enable consistent lift alignment and stage-wise
rapid transitions across multiple posture states, large joint
                                                                              joint-angle comparison.
excursions, and high angular velocities, thereby stressing both
the sensing hardware (sampling, timing consistency) and the
signal-processing pipeline.

A. Participants
   Five participants were recruited to represent two distinct
skill levels: (i) 2 professional (national level) weightlifters and
(ii) 3 amateur level (new to weightlifting) weightlifters. The
demographic and expertise level details of each lifter is shown
in Table V.
Ethics and consent: This study was approved by the Ethical                                 (a)                                             (b)
Review Committee of the Faculty of Engineering, University                    Fig. 11. Placement of wireless wearable sensor nodes during weightlifting:
of Peradeniya, Sri Lanka (Approval No. ERC/FoE/2025/001),                     (a) front view and (b) side view.
and written informed consent was obtained from all partici-
pants.
                                                                               IX. I NSTRUMENT U TILITY THROUGH A DYNAMIC TASK -
B. Task Definition and Trial Structure                                                          C LEAN AND J ERK
  Each participant performed the clean and jerk with a 20 kg                     This section characterizes utility of the wearable device and
barbell, while the wearable recorded at 100 Hz. The sensor                    joint angle measuring pipeline through a dynamic exercise,

IEEE TRANSACTIONS ON INSTRUMENTATION AND MEASUREMENT                                                                                                                    11



                                                                                                        and the symmetric form
                                                                                                                               1
                                                                                                             DSKL (P, Q) =       [DKL (P ∥Q) + DKL (Q∥P )] .        (26)
                                        Right Elbow Angle Variation Waveform - a professional athlete                          2
                    Lift 1              Lift 2            Lift 3            Lift 4             Lift 5
                                 Jerk
                                                                                                        The simple average of Symmetric KL divergence values
            Start                                                                                       calculated between each lift of a particular athlete was then
                                                                                                        taken as KLavg .The KLavg values of each lifter was used
           Base
                                                                                                        to generate the heatmap in table VI. Lower values indicate
                             Clean

                                                                                                        greater similarity.
                                                                                                           Comparison of waveform similarity (Cross-Correlation):
                                                                                                        Cross-correlation was used to assess waveform similarity
                                                                                                        between different lifts of each athlete separately. For each
                                                                                                        node, the normalized cross-correlation (r) was computed when
Fig. 12. Variation of the right elbow angle of professional lifter segmented                            the peaks of node orientation waveform of the two lifts in
to 5 lifts and 4 stages of a lift (Base, Start, Clean and Jerk)                                         consideration aligned. The simple average of Symmetric r
                                                                                                        values calculated between each lift of a particular athlete was
                                                                                                        then taken as ravg .The ravg values of each lifter was used
which is the clean and jerk (C&J) in weightlifting. Unless                                              to generate the heatmap in figure VII. Higher values indicate
otherwise stated, all joint angles are the final high-pass +                                            greater shape similarity.
range-shift output, and results are discussed in terms of signal                                           As summarized in table VI, and table VII, the professional
shape (If needed, exact values can be recovered by scaling and                                          athletes showed considerably lower KL divergence and consis-
shifting).                                                                                              tently higher correlation coefficient values as compared to the
                                                                                                        amateur athletes. This shows that professionals had a more
A. Stage (of lift) Segmentation Enabled by Measurements                                                 consistent technique throughout the trial. Among amateur
                                                                                                        athletes too, Amateur athlete 1 had lower KL divergence and
   The C&J stage structure is visible in the measured elbow                                             higher correlation coefficient values than the other 2. These
and knee trajectories. That is to say that our device and algo-                                         information were extractable because the proposed device and
rithmic pipeline enables the differentiation of the four stages                                         algorithms was able to capture these subtle differences.
of each lift and five lifts of each trial. Each stage in Fig. 10
produces a repeatable signature: base is quasi-static, start
shows a knee-flexion trough, clean contains steep coordinated                                           C. Qualitative Comparison of Professional and Amateur Tra-
transitions, and jerk exhibits a knee dip-and-drive with an                                             jectories
elbow extension/plateau. Preserving these spike-like transients                                            Beyond stability and repeatability, the wearable measure-
is an instrumentation outcome of the wearable measurements                                              ments reveal technique-dependent differences between profes-
and processing chain, enabling stage-wise interpretation. An                                            sional and amateur lifters during the C&J (Fig. 13).
example using the right elbow is shown in Fig. 12.                                                            Explosive movement signatures: Explosive movements
                                                                                                        appear as brief, steep changes in joint angle. In the professional
                                                                                                        lifters, these changes occur mainly in the expected lift phases,
B. Inter-lift Variability
                                                                                                        with controlled movement elsewhere. The amateur lifters show
   To assess inter-lift variability of all weightlifters, 2 methods                                     less steep changes where rapid acceleration is expected and
of comparisons were done for the 5 (C&J) lifts of a trial. The                                          occasional abrupt changes in other phases, indicating less
2 methods were the comparison of probability (to compare                                                effective timing of forceful actions.
the probability distribution of joint angles between lifts) and                                               Smooth versus jerky motion: Smooth lifts produce reg-
comparison of waveform similarity (to compare the temporal                                              ular, repeatable waveforms with little high-frequency fluctu-
waveform via cross correlation). For this, the 5 lifts of a trial                                       ation, while jerky lifts show visible jitter. The professional
of a particular athlete were broken down manually after IMU                                             participant shows smoother, more repeatable elbow and knee
orientation variation in the sagittal plane was estimated. Then,                                        trajectories, while the amateur participant shows greater irreg-
the same node (IMU) signals of different lifts of the same                                              ularity and within-lift variability. By preserving these features
athlete were compared after aligning the signals by matching                                            while reducing slow drift, the system distinguishes differences
the peaks and range normalizing.                                                                        in technique directly from the measured joint-angle signals.
   Comparison of probability: Inter-lift consistency was eval-
uated by comparing empirical distributions of IMU orientation                                                                  X. C ONCLUSION
trajectories. For each node, normalized histograms were com-
puted using common binning, yielding distributions P (lift 1)                                              This paper presented a synchronized multi-IMU wearable
and Q (lift 2). Discrepancy was quantified using symmmetric                                             instrumentation platform and processing pipeline for multi-
KL divergence [46].                                                                                     joint angle measurement in standardized and high-dynamic
                                                                                                        sports movements. The system integrates a low-cost, high-
                                   X           Pi                                                       density 26-node design with robust local logging, an RTC-
                  DKL (P ∥Q) =          Pi log    ,            (25)
                                     i
                                               Qi                                                       disciplined microsecond timestamping strategy for sustained

IEEE TRANSACTIONS ON INSTRUMENTATION AND MEASUREMENT                                                                                                                                                                12



                                                                                                        TABLE VI
                                                                                  I NTER - LIFT VARIABILITY BASED ON KL DIVERGENCE

   Athlete                                                  node 1   node 2                        node 3                       node 4       node 5         node 6         node 7         node 8         Average
   Professional 1                                             0.05     0.02                          0.06                         0.19         0.02           0.02           0.11           0.10            0.07
   Professional 2                                             0.12     0.04                          0.14                         0.04         0.06           1.04           0.09           0.04            0.20
   Amateur 1                                                  0.68     0.03                          0.04                         0.16         0.08           0.04           0.04           0.08            0.14
   Amateur 2                                                  0.11     0.25                          0.07                         0.17         0.36           0.06           0.80           0.46            0.29
   Amateur 3                                                  0.10     0.40                          0.17                         0.11         0.06           0.04           0.12           0.97            0.25

                                                                                                TABLE VII
                                                                     I NTER - LIFT WAVEFORM SIMILARITY BASED ON CROSS - CORRELATION

   Athlete                                                  node 1   node 2                        node 3                       node 4       node 5         node 6         node 7         node 8         Average
   Professional 1                                             0.98     0.92                          0.98                         0.73         0.94           0.93           0.74           0.93            0.89
   Professional 2                                             0.99     0.97                          0.98                         0.98         0.96           0.76           0.96           0.98            0.95
   Amateur 1                                                  0.90     0.97                          0.99                         0.99         0.90           0.87           0.80           0.85            0.91
   Amateur 2                                                  0.95     0.95                          0.95                         0.74         0.72           0.91           0.68           0.72            0.83
   Amateur 3                                                  0.97     0.91                          0.93                         0.96         0.91           0.85           0.86           0.64            0.88


                                                                                                                                         qualitative comparison of professional and amateur joint angle
                                                                                                                                         trajectories.
    Left elbow angle of a professional and amateur athlete
                   using (non adaptive) IKF
                                                                      Left elbow angle of a professional and amateur athlete
                                                                                        using adaptive IKF
                                                                                                                                            The functionality of this device will be further generalized
                   Left Elbow Angle - Amateur Athlete                                 Left Elbow Angle - an amateur athlete              as a precise joint angle measurement system by calibration
                                                                                                                                         against higher accuracy references and incorporating other
                                                                                                                                         sports.
                  Left Elbow Angle - Professional Athlete                           Left Elbow Angle - a professional athlete               Overall, the proposed hardware + algorithm wearable sys-
                                                                                                                                         tem provides a practical, scalable, and generalizable approach
                                                                                                                                         for temporally consistent multi-joint posture estimation and
                                                                                                                                         technique analysis in real-world sports settings.


                                                                                                                                                                      R EFERENCES
Fig. 13. Expertise level discrimination. The jerky nature of an amateur athlete
can be clearly seen as compared to a professional athlete. The controlled                                                                [1] L. Wei and S. J. Wang, “Motion tracking of daily living and physical
nature of the professional athlete allows for more explosive movements when                                                                  activities in health care: Systematic review from designers’ perspective,”
necessary. These can be clearly observed from the results.The waveform                                                                       SJMIR MHealth UHealth, vol. 12, p. e46282, May 2024.
captured by the algorithm with the adaptive IKF captures more sharp changes                                                              [2] X. Suo, W. Tang, and Z. Li, “Motion capture technology in sports
in joint angle than the algorithm with the non-adaptive IKF.                                                                                 scenarios: A survey,” Sensors, vol. 24, no. 9, 2024. [Online]. Available:
                                                                                                                                             https://www.mdpi.com/1424-8220/24/9/2947
                                                                                                                                         [3] E. Preatoni, E. Bergamini, S. Fantozzi, L. I. Giraud, A. S.
                                                                                                                                             Orejel Bustos, G. Vannozzi, and V. Camomilla, “The use of
inter-node temporal consistency, an IKF-based orientation es-                                                                                wearable sensors for preventing, assessing, and informing recovery
timator, relative-rotation for joint-angle extraction, with drift                                                                            from sport-related musculoskeletal injuries: A systematic scoping
                                                                                                                                             review,” Sensors, vol. 22, no. 9, 2022. [Online]. Available: https:
mitigation through high-pass filtering, and range normaliza-                                                                                 //www.mdpi.com/1424-8220/22/9/3225
tion.                                                                                                                                    [4] S. Adhikari, P. Rathnayaka, S. Pathirana, T. D. Samarasekera, R. Go-
                                                                                                                                             daliyadda, P. Ekanayake, C. Senanayake, A. Ratnayake, and V. Herath,
   Reference-based validation used a standardized seated knee                                                                                “A wearable inertial sensing platform for personalized health and motion
flexion-extension protocol with a markerless YOLOv11 vision                                                                                  monitoring,” in 2026 IEEE International Research Conference on Smart
reference, demonstrating close agreement in cycle structure                                                                                  Computing and Systems Engineering (SCSE), vol. 9, 2026, pp. 1–6.
                                                                                                                                         [5] J. M. Buchman-Pearle and S. M. Acker, “Can anthropometry be used
over 14 repetitions after time-base alignment and max nor-                                                                                   to dictate participant-specific thigh marker placements which minimize
malization for shape comparison. Instrumentation performance                                                                                 error in hip joint center estimation?” Journal of Applied Biomechanics,
was then characterized through a long-duration rigid-body                                                                                    vol. 38, no. 4, pp. 246–254, 2022.
hold test (2 h 12 min), which demonstrated near-complete                                                                                 [6] E. S. Scheiterer, S. Heinrich, A.-M. Liphardt, and S. Leyendecker,
                                                                                                                                             “Marker position uncertainty in joint angle analysis for normal human
drift suppression (rdrift = 1.5 × 10−6 deg/min) and sub-                                                                                     gait—a new error-modelling approach,” Biomedical Signal Processing
degree practical resolution (δθres = 0.6442◦ ), supporting long-                                                                             and Control, vol. 95, p. 106474, 2024.
duration monitoring without re-zeroing. Finally, the system’s                                                                            [7] S. D. Uhlrich, A. Falisse, Ł. Kidziński, J. Muccini, M. Ko, A. S. Chaud-
                                                                                                                                             hari, J. L. Hicks, and S. L. Delp, “Opencap: Human movement dynamics
utility was demonstrated on a C&J task using a 2 professional                                                                                from smartphone videos,” PLoS computational biology, vol. 19, no. 10,
and 3 amateur athletes performing five consecutive lifts per                                                                                 p. e1011462, 2023.
trial, where the measured elbow and knee trajectories pre-                                                                               [8] A. Falisse, S. D. Uhlrich, A. S. Chaudhari, J. L. Hicks, and S. L.
                                                                                                                                             Delp, “Marker data enhancement for markerless motion capture,” IEEE
served stage-dependent signatures and fast transients enabling                                                                               Transactions on Biomedical Engineering, vol. 72, no. 6, pp. 2013–2022,
stage-wise interpretation, inter-lift variability analysis, and a                                                                            2025.

IEEE TRANSACTIONS ON INSTRUMENTATION AND MEASUREMENT                                                                                                           13



 [9] P. Slade, A. Habib, J. L. Hicks, and S. L. Delp, “An open-source and          [29] Q. Li, Y. Qi, G. Liu, C. Wang, J. Yuan, Y. Zhang, and W. Liu, “A high-
     wearable system for measuring 3d human motion in real-time,” IEEE                  precision progressive time synchronization method,” IEEE Transactions
     Transactions on Biomedical Engineering, vol. 69, no. 2, pp. 678–688,               on Instrumentation and Measurement, vol. 74, pp. 1–13, 2025.
     2021.                                                                         [30] K. K. Balasubramanian, A. Merello, G. Zini, N. C. Foster, A. Cavallo,
[10] M. Al Borno, J. O’Day, V. Ibarra, J. Dunne, A. Seth, A. Habib, C. Ong,             C. Becchio, and M. Crepaldi, “Neural network-based bluetooth synchro-
     J. Hicks, S. Uhlrich, and S. Delp, “Opensense: An open-source toolbox              nization of multiple wearable devices,” Nature Communications, vol. 14,
     for inertial-measurement-unit-based measurement of lower extremity                 no. 1, p. 4472, 2023.
     kinematics over long durations,” Journal of neuroengineering and re-          [31] N. Landra, D. Demarchi, and P. M. Ros, “Sharktooth: A scalable real-
     habilitation, vol. 19, no. 1, p. 22, 2022.                                         time algorithm for ble-based wireless body sensor networks synchro-
[11] S. Garcı́a-de Villa, A. Jiménez-Martı́n, and J. J. Garcı́a-Domı́nguez,            nization,” IEEE Internet of Things Journal, 2025.
     “Novel imu-based adaptive estimator of the center of rotation of joints       [32] D. Lloyd, “The future of in-field sports biomechanics: wearables plus
     for movement analysis,” IEEE Transactions on Instrumentation and                   modelling compute real-time in vivo tissue loading to prevent and repair
     Measurement, vol. 70, pp. 1–11, 2021.                                              musculoskeletal injuries,” Sports Biomechanics, vol. 23, no. 10, pp.
[12] X. Robert-Lachaine, G. Parent, A. Fuentes, N. Hagemeister, and R. Ais-             1284–1312, 2024.
     saoui, “Inertial motion capture validation of 3d knee kinematics at           [33] B. Pedro, S. Cabral, and A. P. Veloso, “Concurrent validity of an inertial
     various gait speed on the treadmill with a double-pose calibration,” Gait          measurement system in tennis forehand drive,” Journal of Biomechanics,
     & Posture, vol. 77, pp. 132–137, 2020.                                             vol. 121, p. 110410, 2021.
[13] S. Q. Liu, J. C. Zhang, and R. Zhu, “A wearable human motion tracking         [34] R. Mason, L. T. Pearson, G. Barry, F. Young, O. Lennon, A. Godfrey, and
     device using micro flow sensor incorporating a micro accelerometer,”               S. Stuart, “Wearables for running gait analysis: A systematic review,”
     IEEE Transactions on Biomedical Engineering, vol. 67, no. 4, pp. 940–              Sports Medicine, vol. 53, no. 1, pp. 241–268, 2023.
     948, 2019.                                                                    [35] X. Robert-Lachaine, H. Mecheri, C. Larue, and A. Plamondon, “Valida-
[14] E. M. Nijmeijer, P. Heuvelmans, R. Bolt, A. Gokeler, E. Otten, and                 tion of a low-cost inertial motion capture system for whole-body motion
     A. Benjaminse, “Concurrent validation of the xsens imu system of lower-            analysis,” Journal of Biomechanics, vol. 99, p. 109520, Jan. 2020.
     body kinematics in jump-landing and change-of-direction tasks,” Journal       [36] B. Adlou, C. Wilburn, and W. Weimar, “Motion capture technologies for
     of biomechanics, vol. 154, p. 111637, 2023.                                        athletic performance enhancement and injury risk assessment: A review
[15] A. Cereatti, R. Gurchiek, A. Mündermann, S. Fantozzi, F. Horak,                   for multi-sport organizations,” Sensors, vol. 25, no. 14, p. 4384, Jul.
     S. Delp, and K. Aminian, “Isb recommendations on the definition,                   2025.
     estimation, and reporting of joint kinematics in human motion analysis        [37] C. Z. Y. Choo, J. Y. Chow, J. Komar, T. Tunur, and K. Masani,
     applications using wearable inertial measurement technology,” Journal              “Validation of the Perception Neuron system for full-body motion
     of Biomechanics, vol. 173, p. 112225, 2024.                                        capture,” PLOS ONE, vol. 17, no. 1, p. e0262730, Jan. 2022.
[16] C. Yi, S. Rho, B. Wei, C. Yang, Z. Ding, Z. Chen, and F. Jiang,               [38] J. González-Alonso, D. Oviedo-Pastor, H. J. Aguado, F. J. Dı́az-Pernas,
     “Detecting and correcting imu movements during joint angle estimation,”            D. González-Ortega, and M. Martı́nez-Zarzuela, “Custom IMU-based
     IEEE Transactions on Instrumentation and Measurement, vol. 71, pp.                 wearable system for robust 2.4 GHz wireless human body parts orien-
     1–14, 2022.                                                                        tation tracking and 3D movement visualization on an avatar,” Sensors,
[17] P. Kang, J. Li, S. Jiang, and P. B. Shull, “Reduce system redundancy               vol. 21, no. 19, p. 6642, Oct. 2021.
     and optimize sensor disposition for emg–imu multimodal fusion hu-             [39] M. Pandukabhaya, T. Fonseka, M. Kulathunge, R. Godaliyadda,
     man–machine interfaces with xai,” IEEE Transactions on Instrumenta-                P. Ekanayake, C. Senanayake, and V. Herath, “Performance benchmark-
     tion and Measurement, vol. 72, pp. 1–9, 2023.                                      ing of psychomotor skills using wearable devices: An application in
                                                                                        sport,” IEEE Access, vol. 13, pp. 25 432–25 445, 2025.
[18] D. Laidig and T. Seel, “Vqf: Highly accurate imu orientation estimation
                                                                                   [40] J. Redmon, S. Divvala, R. Girshick, and A. Farhadi, “You only look
     with bias estimation and magnetic disturbance rejection,” Information
                                                                                        once: Unified, real-time object detection,” in 2016 IEEE Conference on
     Fusion, vol. 91, pp. 187–204, 2023.
                                                                                        Computer Vision and Pattern Recognition (CVPR), 2016, pp. 779–788.
[19] Y. Li, L. Wang, Z. Wang, X. Li, L. Xie, G. Yu, B. Shi, and S. Wei-
                                                                                   [41] Ultralytics, “YOLO11 models documentation,” Online documentation,
     dong Su, “A field calibration approach for triaxial mems gyroscopes
                                                                                        accessed: 2026-03-16. [Online]. Available: https://docs.ultralytics.com/
     based on gravity and rotation consistency,” IEEE Transactions on
                                                                                        models/yolo11/
     Instrumentation and Measurement, vol. 75, pp. 1–9, 2026.
                                                                                   [42] National Institute of Standards and Technology (NIST), “NIST
[20] B. Candan and H. E. Soken, “Robust attitude estimation using imu-only              Technical Note 1297: Section 6, Expanded Uncertainty,” National
     measurements,” IEEE Transactions on Instrumentation and Measure-                   Institute of Standards and Technology (NIST), Tech. Rep., 1994,
     ment, vol. 70, pp. 1–9, 2021.                                                      accessed: 2026-05-04. [Online]. Available: https://www.nist.gov/pml/
[21] Y. S. Suh, “Orientation estimation using a quaternion-based indirect               nist-technical-note-1297/nist-tn-1297-6-expanded-uncertainty
     kalman filter with adaptive estimation of external acceleration,” IEEE        [43] ——, “NIST Technical Note 1297: Appendix B, Coverage Factors,”
     Transactions on Instrumentation and Measurement, vol. 59, no. 12, pp.              National Institute of Standards and Technology (NIST), Tech. Rep.,
     3296–3305, 2010.                                                                   1994, accessed: 2026-05-04. [Online]. Available: https://www.nist.gov/
[22] S. Park, J. Park, and C. G. Park, “Adaptive attitude estimation for                pml/nist-technical-note-1297/nist-tn-1297-appendix-b-coverage-factors
     low-cost mems imu using ellipsoidal method,” IEEE Transactions on             [44] ——, “NIST Technical Note 1297: Guidelines for Evaluating and
     Instrumentation and Measurement, vol. 69, no. 9, pp. 7082–7091, 2020.              Expressing the Uncertainty of NIST Measurement Results,” National
[23] F. Olsson, M. Kok, T. Seel, and K. Halvorsen, “Robust plug-and-play                Institute of Standards and Technology (NIST), Tech. Rep., 1994,
     joint axis estimation using inertial sensors,” Sensors, vol. 20, no. 12, p.        accessed: 2026-05-04. [Online]. Available: https://www.nist.gov/pml/
     3534, 2020.                                                                        nist-technical-note-1297
[24] H. Zhou and H. Hu, “Reducing drifts in the inertial measurements of           [45] E. J. Ruı́z-Malagón, G. Delgado-Garcı́a, S. Castro-Infantes, M. Ritacco-
     wrist and elbow positions,” IEEE Transactions on Instrumentation and               Real, and V. M. Soto-Hermoso, “Validity and reliability of NOTCH®
     Measurement, vol. 59, no. 3, pp. 575–585, 2010.                                    inertial sensors for measuring elbow joint angle during tennis forehand
[25] R. Ohara, S. Izumi, S. Imanaka, T. Yamamura, I. Toru, and                          at different sampling frequencies,” Measurement, vol. 201, p. 111666,
     H. Kawaguchi, “Microsync: Sub-micro second accuracy wireless time                  2022.
     synchronization service,” IEEE Access, vol. 12, pp. 124 478–124 494,          [46] S. Kullback and R. A. Leibler, “On information and sufficiency,” The
     2024.                                                                              Annals of Mathematical Statistics, vol. 22, no. 1, pp. 79–86, 1951.
[26] F. Asgarian and K. Najafi, “Bluesync: Time synchronization in bluetooth            [Online]. Available: http://www.jstor.org/stable/2236703
     low energy with energy-efficient calculations,” IEEE Internet of Things
     Journal, vol. 9, no. 11, pp. 8633–8645, 2021.
[27] H. Wang, J. Li, B. E. McDonald, T. R. Farrell, X. Huang, and
     E. A. Clancy, “Comparison between two time synchronization and data
     alignment methods for multi-channel wearable biosensor systems using
     ble protocol,” Sensors, vol. 23, no. 5, p. 2465, 2023.
[28] N. Verdel, M. Mohorcic, M. Drobnic, M. Supej, and M. Depolli, “Time
     synchronization in wireless imu sensors for accurate gait analysis during
     running,” in 2023 IEEE International Workshop on Sport, Technology
     and Research (STAR). IEEE, 2023, pp. 126–129.
