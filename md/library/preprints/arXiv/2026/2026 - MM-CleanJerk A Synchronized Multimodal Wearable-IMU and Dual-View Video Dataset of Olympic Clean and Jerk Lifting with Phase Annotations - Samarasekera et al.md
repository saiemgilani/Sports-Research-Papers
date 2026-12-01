<!-- source: library/preprints/arXiv/2026/2026 - MM-CleanJerk A Synchronized Multimodal Wearable-IMU and Dual-View Video Dataset of Olympic Clean and Jerk Lifting with Phase Annotations - Samarasekera et al.pdf -->
<!-- item: https://arxiv.org/abs/2611.41034 -->
<!-- authors: Thevindu Samarasekera, Janith Yapa, Praveen Rathnayaka, Roshan Godaliyadda, Parakrama Ekanayake, Chanaka Senanayake, Asela Ratnayake -->
<!-- machine conversion from the stored PDF via pdftotext, 2026-12-01; equations, tables and figures are NOT preserved - consult the PDF for those -->

# MM-CleanJerk: A Synchronized Multimodal Wearable-IMU and Dual-View Video Dataset of Olympic Clean and Jerk Lifting with Phase Annotations

                                              MM-CleanJerk: A Synchronized Multimodal Wearable-IMU
                                               and Dual-View Video Dataset of Olympic Clean and Jerk
                                                           Lifting with Phase Annotations

                                              Thevindu Samarasekera1,∗ , Janith Yapa1 , Praveen Rathnayaka2 , Roshan Godaliyadda1,2 ,
                                                                 Parakrama Ekanayake1,2 , Chanaka Senanayake3 , Asela Ratnayake4
arXiv:2611.41034v1 [eess.SP] 30 Nov 2026




                                                       1
                                                           [Multidisciplinary AI Research Centre, University of Peradeniya, Peradeniya, Sri Lanka]
                                                   2
                                                       [Department of Electrical and Electronic Engineering, Faculty of Engineering, University of
                                                                                  Peradeniya, Peradeniya, Sri Lanka]
                                              3
                                                  [Department of Manufacturing and Industrial Engineering, Faculty of Engineering, University of
                                                                              Peradeniya, Peradeniya, Sri Lanka]
                                                                                4
                                                                                    [National Hospital of Kandy, Kandy, Sri Lanka]
                                                                  ∗
                                                                      Correspondence: [Thevindu Samarasekera at thevindu.s@eng.pdn.ac.lk]

                                                                                                     Abstract

                                                       Two clean and jerk lifts can take the same time even when an athlete spends longer
                                                   recovering from the clean in one lift and stabilising the bar overhead in the other. MM-
                                                   CleanJerk captures this variation across 246 lifts performed in 54 sets by 19 athletes during
                                                   coached training in Sri Lanka. Participants ranged from novices to national competitors. We
                                                   recorded acceleration and angular velocity at 100 Hz using 26 inertial measurement units on
                                                   the limbs and spine. Front and side videos recorded at 30 frames per second were synchronised
                                                   with the sensor signals and are available for 28 sets. The median absolute residual lag after
                                                   synchronisation was 31.2 ms. Three annotators independently marked 12 events defining 11
                                                   phases in each lift. Across all events, the median standard deviation of their timestamps was
                                                   69.4 ms. The release includes individual annotations, consensus markers and barbell loads,
                                                   allowing researchers to compare phase timing across repeated lifts and evaluate methods for
                                                   detecting transitions from wearable sensors.

                                           Keywords: Olympic weightlifting, clean and jerk, sports biomechanics, inertial measurement
                                           units, synchronised video, phase annotation, temporal action segmentation


                                           Background & Summary

                                           Two clean and jerk lifts of equal duration can differ in how the athlete receives and stabilises
                                           the barbell. An athlete may spend longer with the bar at the shoulders before initiating the
                                           jerk in one lift and longer regaining balance overhead in the next. A repetition count or a single
                                           duration conceals this distinction. To compare the execution of repeated lifts, researchers need
                                           to identify the same events across repetitions and relate those events to the motion of individual
                                           body segments. We present a dataset collected during coached weightlifting sessions in Sri Lanka
                                           that links whole-body inertial recordings to video-derived phase boundaries for this purpose.
                                           Body-worn inertial measurement units (IMUs) record acceleration and angular velocity through-
                                           out a movement and can be used in the athlete’s usual training environment.1, 2 Whereas optical

                                                                                                         1
systems require a calibrated recording volume and a clear view of the athlete, a body-worn
sensor continues to record when a limb passes behind the bar or trunk.1 This makes inertial
measurements attractive for technique assessment in sport, where the practical challenge is to
relate a change in a sensor signal to a specific action by the athlete.3 The information available
depends on where the sensors are placed. An upper-arm sensor, for example, has been used to
identify and count overhead throws and serves.4 In lifting exercises, Michaud et al. used two
sensors to measure relative rotation across the lumbopelvic region during deadlifts and kettlebell
swings.5 Conforti et al. used eight IMUs to examine lower-limb and trunk kinematics during
manual handling and found that hip and trunk motion changed with load.6 Whole-body inertial
recordings have also been used as inputs to inverse dynamics models that estimate joint mo-
ments during manual handling.7 For reuse, it therefore matters whether a dataset supplies the
original measurements, the locations at which they were acquired and the external load for each
recording. A pair of sensors can address a local question such as hip-hinge execution. Examining
how the legs, trunk and arms coordinate across the clean and the jerk requires measurements at
several anatomical sites on a common time base.
Video analyses of competitive weightlifting have examined how barbell speed and the duration of
individual movement phases vary across the clean and jerk.8 Relating those observations to body-
worn measurements poses a timing problem. During the clean, the athlete raises the bar, moves
under it, receives it at the shoulders and recovers to standing. The jerk begins from this front rack
position and includes a dip, an upward drive and an overhead reception. A downward movement
of the body can therefore occur both when receiving the clean and when initiating the jerk.
The preceding bar position and the motion of adjacent segments help distinguish these events.
Frontal and sagittal views provide complementary evidence of bar position, foot placement and
recovery, while IMUs follow segment motion through the transitions. A further challenge is
deciding exactly when a moving athlete becomes stationary. In the present recordings, the
median standard deviation across annotators was 50.9 ms for the first-pull marker and 117.1 ms
for the post-lift rest marker. Retaining the individual annotations makes this difference visible
to users studying event timing.
Existing datasets address complementary aspects of the measurement problem (Table 1). CeTI-
Age-Kinematics documents repeated daily tasks with whole-body and hand measurements.9
Scherpereel et al. recorded lower-limb biomechanics across activities ranging from walking to
jumping and squatting.10 GAITEX pairs inertial and optical recordings with temporal seg-
mentations and movement-quality ratings for gait and rehabilitation exercises.11 In resistance
exercise, MM-Fit links wearable signals to video across workout sessions for exercise recognition
and repetition counting,12 while Velloso et al. investigated how wearable measurements distin-
guish differences in exercise execution.13 In sport, MultiSenseBadminton links individual strokes
to video, sensor measurements and annotations across skill levels.14 These resources provide
examples of exercise recognition, technique assessment and temporal annotation. A question
specific to Olympic weightlifting is how much time elapses between successive events in a loaded
lift and which segments move during that interval. The present collection links each event to
the corresponding video frame and inertial sample. It preserves the surrounding set so that
researchers can study how those intervals vary across consecutive lifts by the same participant.
The acquisition platform builds on our earlier work on synchronised wearable instrumentation
for knee and elbow motion.16, 17 That work examined whether the platform could resolve changes
in joint motion during controlled tests and clean and jerk lifting. Here the contribution is the
recording collection itself, including the measurements, anatomical sensor map, set-level loading
information and annotations needed to investigate questions beyond the original instrumentation
study.
The dataset comprises 246 lifts performed by 19 participants across 54 retained sets at the Uni-
versity of Peradeniya Gymnasium. Participants were recruited through the Sri Lankan national

                                                 2
Table 1: Selected movement datasets and the measurements or annotations relevant to the comparison.

Dataset or study             Recorded tasks                         Measurements or annotations
CeTI-Age-Kinematics9         30 daily tasks, 32 younger and         Inertial suits and gloves, repeated
                             older adults                           tasks and anthropometry
Scherpereel et al.10         20 non-cyclic and 11 cyclic            Lower-limb kinematics, force
                             activities, 12 participants            plates, IMUs and
                                                                    electromyography
GAITEX11                     Gait and rehabilitation exercises,     Nine IMUs, optical markers,
                             19 participants                        temporal segments and quality
                                                                    ratings
Yasar et al.15               Repeated shoulder rotations to         Inertial and physiological signals,
                             fatigue, 34 participants               load relative to voluntary strength
                                                                    and perceived exertion
MM-Fit12                     Full-body workout sessions             Consumer wearables, colour and
                                                                    depth video, and pose estimates
MultiSenseBadminton14        Forehand clear and backhand drive      Body tracking, video, stroke labels
                             strokes, 25 players                    and skill levels
This dataset                 246 clean and jerk lifts in 54 sets,   26 IMU sites, 12 phase markers per
                             19 participants                        lift, individual annotations and
                                                                    two-view video for selected sets


weightlifting team and university sports teams. Each set contains three or five consecutive lifts
by one participant. The protocol used 26 IMUs distributed across the limbs and spine, record-
ing triaxial acceleration and angular velocity at 100 Hz. Frontal and sagittal video recorded at
30 frames per second provided a visual record for annotation. The video and inertial streams
were aligned offline, and synchronised videos are included for selected sets. Three annotators
independently identified 12 phase markers for each lift. The intervals between successive markers
define 11 phases, including preparation, pulling, recovery, overhead stabilisation and return to
rest. Both consensus boundaries and individual annotations are available.
The combination of repeated lifts, known loads and anatomical sensor locations supports compar-
isons within a participant as well as evaluation on previously unseen participants. For example,
a phase-segmentation method can be tested on whether it detects the transition from front rack
rest to the jerk, and its timing error can be compared with the spread of the three human an-
notations at the same boundary. The sensor layout also allows researchers to select a smaller
set of anatomical sites and quantify how much phase information those sites retain, a question
relevant to sparse inertial motion capture.18 Documented gaps and missing channels provide
a separate opportunity to test performance under the sensor losses encountered during actual
lifting sessions.




                                                  3
Methods

Study design and participants

The study recorded athletes performing the Olympic weightlifting clean and jerk using body-
mounted inertial measurement units (IMUs). Data collection took place at the University of
Peradeniya Gymnasium. Athletes were recruited through the university weightlifting team, na-
tional weightlifting team of Sri Lanka, and other sports teams of the University of Peradeniya.
Training experience was documented using a survey which all participants had to fill.
The working definitions of this dataset and the methodology are as explained in table 2. More-
over, the definitions of the 12 phase markers are explained sequentially in figure 3

                         Table 2: Working definitions used in the dataset.

Term            Definition
Participant     An athlete who performs clean and jerk lifts for data collection.
Metadata        Participant anthropometrics and background, including age, sex, height, body mass,
                training experience and performance background.
Session         A particular day of data collection. A session may contain several sets.
Set             A collection of three or five clean and jerk lifts performed consecutively by the same
                participant.
Lift            A single clean and jerk lift.
Phases          The 11 temporal movement segments of a lift.
Phase markers   The 12 annotated time points defining the boundaries of the 11 phases, each
                represented by a timestamp and a video frame index. Each marker denotes the start of
                its phase, except end_rep, which marks the end of the final phase (end_rest) and the
                lift.



Ethics statement and consent

The Ethical Review Committee of the Faculty of Engineering, University of Peradeniya, Sri
Lanka, approved the study (approval no. ERC/FoE/2025/001). All participants provided written
informed consent to participate.
The direct participant identifiers have been removed for added privacy through de-identification
in the released version. In the videos, the faces of the participants have been blurred out.
Moreover, in the participant metadata, the names of the participants are removed.


Instrumentation and sensor placement

Each IMU recorded acceleration and angular velocity along three local sensor axes. The inertial
recordings were acquired at 100 Hz using the in-house developed wearable device and firmware
by Samarasekera et al.17 The accelerometer and gyroscope were configured to 4 × 9.81 m s−2 and
1000 deg/s ranges respectively.
Table 3 and figure 1 explain the sensor placement of IMUs throughout the body of participants.
Additionally, figure 1 also shows axis directions of sensors in each of the mounting locations.
The video footage was taken at 30 fps and 1080p resolution by placing cameras on 2 locations.
The locations were selected such that the imaginary straight lines drawn from the participant to
the cameras were perpendicular to each other (i.e. one camera capturing the front view and one

                                                 4
  Table 3: Standardised nomenclature of the 26 body-mounted IMUs grouped by anatomical region.

                                               Left                      Right
               Joint / Region         Proximal         Distal     Proximal        Distal
               Shoulder                  LSP             LSD          RSP           RSD
               Elbow                     LEP             LED          REP           RED
               Wrist                     LWP             LWD          RWP           RWD
               Hip                       LHP             LHD          RHP           RHD
               Knee                      LKP             LKD          RKP           RKD
               Ankle                     LAP             LAD          RAP           RAD
               Spine (midline)              US (upper)                 LS (lower)




Figure 1: Tri-view (anterior, left lateral, and posterior) illustration of the 26-IMU sensor placement.
The 24 bilateral limb IMUs follow the standardised {L/R}{S/E/W/H/K/A}{P/D} convention for left/right
(L/R), joint (shoulder S, elbow E, wrist W, hip H, knee K, ankle A), and proximal/distal (P/D) positions,
complemented by two spinal IMUs at the upper spine (US) and lower spine (LS).




                                                   5
camera capturing the side view) as shown in figure 2. The perpendicularity was made sure by
using a long straight edge and vertical walls close to the lifter.




Figure 2: Top-down schematic of the dual-camera weightlifting data-acquisition layout, showing the
orthogonal frontal and sagittal camera views (30 fps) centred on the lifting platform against plain back-
ground walls.



Experimental protocol

In each clean and jerk lift, the athlete lifted the barbell from the floor to the shoulders in the clean
and then from the shoulders to an overhead position in the jerk. Figure 3 shows the different
stages (phase markers) of each lift. Before the lifting bouts, a participant completed warm-
up, and then the device was worn. Afterwards the participant performed a few more warm up
exercises and practice clean and jerk lifts to see if the device is well fit and if he/she is comfortable
to use it. Finally, sensor checks were performed to see if all physical and wireless connections
were in good condition before data collection began. The acquisition setup used either a 15kg
barbell or a 20kg barbell with or without 5kg or 10kg weights on either side depending on the
set. There were certain participants who wore footwear and certain participants who did not.
This choice was based on each participant’s preference and the ability to place the wearable
device’s sensor on the foot of the participant. All data collection sessions were conducted with a
coach near by to supervise if any accidents or injuries. Loads were selected based on the athlete’s
ability to lift the load the coach’s expert advise. The starting load was 20 kg, with a reduced
load of 15 kg used when a participant was uncomfortable lifting 20 kg or when recommended by
the coach. Participants who lifted 20 kg went on to lift 30 kg and 40 kg if the participant and
the coach were both comfortable with it. Participants were instructed to stay still before the
first lift(start_rest), after the jerk phase of each lift and after bringing the bar down to the start
position upon completion each lift(end_rest). Rest and refreshments were provided between
each set of the same participant to maintain their conditioning.



                                                   6
Figure 3: Side-profile kinematic sequence of a Clean & Jerk lift illustrating the 12 standardised phase-
marker boundaries (dark charcoal, numbered 1–12) and intermediate in-phase motion poses (light grey)
across the clean (top) and jerk-and-return (bottom) stages.


Data Screening and Synchronisation

Data Screening Process

A total of 60 sets were collected and screened for inclusion in the released dataset. Sets were
excluded when an incident, such as an accidental barbell drop, led the coach to advise discon-
tinuation, or when connection issues resulted in data loss or corruption across multiple sensors.
Out of a total of 60 sets, six sets were excluded on these grounds, leaving 54 sets in the released
dataset. Furthermore, the released dataset only contains front and side videos for 28 sets. This
reduced number is either due to those participants not agreeing to release their video publicly
or due to privacy issues arising from the presence of bystanders.


Multi Model Data Synchronisation

During data acquisition, the frontal and sagittal videos were recorded independently by indepen-
dent operators. Before using videos as reference to the inertial measurements, a time synchroni-
sation of multi model data was done offline using a movement energy cross-correlation pipeline
as explained here.
The information on both videos was extracted in the form of two-dimensional pixel position of
12 body key points Vn (shoulders, elbows, wrists, hips, knees and ankles) per each frame n using
YOLOv11x-pose (yolo11x-pose.pt)19 and low confidence estimations (cj,n < 0.3j ∈ Vn ) were
masked and linearly interpolated across frames. The one-dimensional movement energy signal
for the nth frame of each video Evid [n], was constructed by summing the frame-to-frame pixel
displacements across the key points Vn . Where ∆xj,n = xj,n − xj,n−1 and ∆yj,n = yj,n − yj,n−1
denote the horizontal and vertical pixel displacements of key point j between consecutive frames.
The horizontal pixel displacements was down weighted by the factor of 0.25 to emphasise the
shared vertical motion visibility across both camera views.


                                                   7
                                       Xq
                            Evid [n] =   0.25 (∆xj,n )2 + (∆yj,n )2 ,                             (1)
                                       j∈Vn


Similarly, The one-dimensional movement energy signal for mt h sample of the inertial measure-
ments EIMU [m], was constructed by summing the gravity compensated acceleration magnitude
across all IMU sensors S. Where, as [m] = (ax,s [m], ay,s [m], az,s [m]) is the acceleration vector of
sensor s at sample m, ∥as [m]∥2 is its Euclidean magnitude, and gs = median(∥as ∥2 ) is the static
gravity baseline of sensor s estimated across the full set. To match the video frame rate, EIMU
was then resampled from 100Hz onto 30Hz.

                                               X
                                  EIMU [m] =         | ∥as [m]∥2 − gs | ,                         (2)
                                               s∈S

Finally, pairwise cross correlation was evaluated between the constructed movement-energy sig-
nals to determine the optimal time lags that maximised correlation between the frontal video,
sagittal video, and inertial measurement streams. Multi model data were then aligned to a
common timeline and trimmed to their shared time span as shown on (Fig. 4).




Figure 4: Time synchronisation of the frontal video, sagittal video, and IMU movement-energy signals
for set_0031. (a) Before synchronisation. (b) After synchronisation onto a common timeline.




                                                     8
Data Records

The complete dataset (available on Zenodo at https://doi.org/10.5281/zenodo.24676946) pre-
sented in this study is openly available on Zenodo under the CC BY 4.0 license. The dataset
contains 54 recording sets, totalling 123 files and 8.1 GB. The directory structure is illustrated in
Fig. 5. The root directory contains five CSV files providing an overall summary of the dataset,
accompanied by a README.md quick-start guide and checksums.sha256 file integrity manifest.
The complete data package for each set is archived in an HDF5 file and organized under the
/sets directory. Additionally, a selected number of synchronized reference videos are organized
under the videos/ directory.




                      Figure 5: Dataset directory structure and per-set HDF5 schema.

Summary files. Five UTF-8 CSV files in the root directory provide a complete summary and
index the data in the repository. The dataset is fully linked across tables using three primary
keys: set_id, participant_id, and sensor short_code. An overview of each summary file and
its contents is provided in Table 4.

                  Table 4: Summary of root-level CSV files in the dataset repository.

File                             Contents

data_dictionary.csv              Field definitions, data types, and physical units for whole dataset.
device_summary.csv               Mapping of each IMU short code to its anatomical location, body side, joint, and
                                 measurement specifications.
participant_summary.csv          De-identified athlete demographics, body metrics, training background.
sets_summary.csv                 Per-set recording metadata, including participant link, timestamp, barbell load, lift
                                 counts, duration.
phase_markers_summary.csv        Phase markers per lift aligned across video frames, IMU sample indices, and
                                 timestamps, with inter-annotator agreement statistics.


Set files. Each recording set is packaged as a independent HDF5 archive (<set_id>.h5) that
can be inspected with standard HDF5 viewers or loaded directly using the Python utilities
provided in the code repository. The internal group hierarchy is shown in Fig. 5, and the
corresponding array shapes, physical units, and data types are summarised in Table 5. Set


                                                         9
metadata, participant metadata and phase markers were grouped in the archive file allowing
users to analyse each set independently. All inertial measurement channels are expressed in each
individual sensor’s local right-handed (X, Y, Z) coordinate frame. Any missing or unrecorded
samples are represented as NaN, differentiating them from zero-valued data. Additionally, the
/phase_markers/annotators group preserves individual per-annotator records, allowing users
to establish their own representations of inter-annotator variability and marker uncertainty.

                   Table 5: Key fields of the per-set HDF5 files (sets/set_XXXX.h5).

Field                                                         Shape             Unit / type

/metadata (attrs)                                             –                 mixed
/participant_metadata (attrs)                                 –                 mixed
/imu_data/accel                                               (N, 26, 3)        m/s2 / float32
/imu_data/gyro                                                (N, 26, 3)        deg/s / float32
/imu_data/time_s                                              (N, )             s / float64
/imu_data/sample_idx                                          (N, )             samples / int32
/imu_data/sensor_names                                        (26, )            S4 (str)
/imu_data/axis_names                                          (3, )             S2 (str)
/phase_markers/consensus/*                                    (C, ) each        frames, samples, s
/phase_markers/annotators/*                                   (M, ) each        frames, samples, s


Video files. Time synchronised reference videos are stored in the /videos/ directory, following
the naming convention <set_id>_<front/side>.mp4. All videos are recorded in portrait ori-
entation and encoded in H.264 MP4 format at a resolution of 1080 × 1920 pixels and a frame
rate of 30 fps for maximum compatibility. To protect participant privacy, faces are blurred in all
released video files prior to publication.




                                                  10
Technical Validation

Sensor accuracy and resolution

Prior Hardware Validation. The Synchronized Multi-IMU Wearable System used in the study
has been already validated on previous instrumentation studies Adhikari et al.16 , Samarasekera
et al.,17 and establish a basis for the reliability and accuracy. Adhikari et al.16 demonstrate
the multi IMU architecture, precision timing, a real-time data logging capabilities of the system
and validate against a video-based pose estimation. Extending on that Samarasekera et al.17
demonstrate on a 2 h 12 min static rigid-body elbow hold, system’s drift rate is near zero
1.5 × 10−6 and angular resolution is 0.6442◦ .
Data Completeness. Initially a total of 60 sets were collected, 6 sets (10%) was excluded from
the dataset during screening process due to severe data incompleteness, resulting 54 released sets.
Across all 54 × 26 × 6 = 8,424 individual sensor-axis channels (26 six-axis IMUs per set), 8,094
(96.1%) was complete, 168 (2.0%) had partial gaps, and 162 (1.9%) were completely missing.


Multi Model Data Synchronisation

Time synchronisation accuracy across all 54 sets was validated using two metrics on the nor-
malised movement-energy signals. (i) Pearson correlation (r) before versus after alignment and
(ii) local residual timing lag (∆tres ) across 10s sliding windows to verify timing accuracy in
milliseconds.
In the whole dataset, these two metrics were evaluate between each video, IMU pairs and mean
person correlation increased from 0.14 ± 0.28 to 0.79 ± 0.10 before and after synchronisation
(Fig. 6a). The residual timing lag was calculated after synchronisation for 10s sliding windows
with a 5 s step (Fig. 6b). Distribution centred on 0 ms with a median absolute residual lag of
31.2 ms, a 75th percentile of 76.6 ms, and a 95th percentile of 363.5 ms. Resulting a alignment
precision which is well within acceptable region for phase-level Clean & Jerk movement analysis.




Figure 6: Multimodal synchronisation accuracy across sets. (a) Pearson correlation before and after
synchronisation. (b) Post-synchronisation residual lag distribution across 10 s windows.



Annotation Agreement

Inter-annotator reliability across the three independent raters for each set was evaluated over
all phase markers by considering the sample standard deviation (SD) across the three annotated

                                                11
timestamps per each phase marker in each lift in all the sets.
All 2,952 marker instances (100.0%) were identified by all three raters using reference videos.
Across all markers (Fig. 7), the median of inter-annotator standard deviation was 69.4 ms,
with 95% of boundaries agreeing within 200.9 ms (≈ 6 video frames) and all boundaries within
266.7 ms (8 video frames).
As shown in Table 6, agreement was highest on sharp dynamic transitions (e.g., first_pull,
second_pull, , and clean) and lowest on gradual rest transitions (e.g., post_rest and
overhead_hold), where exact onset of stillness is naturally less distinct.

Table 6: Inter-annotator agreement across all 12 standardised phase markers (n = 246 lifts per marker;
values shown as ms and equivalent 30 fps video frames).

 Phase Marker           Median SD, ms (frames)     95th pct SD, ms (frames)   Max SD, ms (frames)
 start                         69.4 (2.1)                 216.2 (6.5)               250.2 (7.5)
 setup                         83.9 (2.5)                 194.6 (5.8)               240.4 (7.2)
 first_pull                     50.9 (1.5)                170.2 (5.1)               250.2 (7.5)
 second_pull                    50.9 (1.5)                101.4 (3.0)               183.6 (5.5)
 clean                         69.4 (2.1)                 153.7 (4.6)               189.5 (5.7)
 intermediate_rest              98.1 (2.9)                214.3 (6.4)               251.7 (7.6)
 jerk_split                     66.7 (2.0)                192.4 (5.8)               236.5 (7.1)
 jerk_recovery                  83.9 (2.5)                207.0 (6.2)               250.2 (7.5)
 overhead_hold                 107.2 (3.2)                232.3 (7.0)               266.7 (8.0)
 descend                        69.4 (2.1)                183.6 (5.5)               214.3 (6.4)
 post_rest                     117.1 (3.5)                216.9 (6.5)               250.2 (7.5)
 end                            66.7 (2.0)                171.1 (5.1)               234.1 (7.0)
 Overall                       69.4 (2.1)                 200.9 (6.0)               266.7 (8.0)




Figure 7: Distribution of pooled inter-annotator standard deviations across all 2,952 phase-marker
instances.



Usage Notes

Use sets_summary.csv to select recording sets by participant or barbell load, then open the
corresponding HDF5 files using set_id. Use the average phase markers to segment the IMU
signals and the individual annotations to assess boundary uncertainty. Match available frontal
and sagittal videos to the IMU recordings by set_id and use the aligned timestamps to locate
corresponding events.
Treat NaN values as missing measurements and check channel completeness before analysis. For


                                                 12
machine-learning evaluation, keep all sets from each participant in the same split to prevent data
leakage. For analyses that depend on precise video-IMU timing, consider the residual alignment
error reported in Technical Validation.


Data Availability

Version 1 of the MM-CleanJerk dataset is available on Zenodo at https://doi.org/10.5281/zenodo.
24676946 The public release includes inertial measurements from 54 sets of clean and jerk lifts,
phase annotations for 246 lifts, and de-identified participant and set metadata. These files are
available under the Creative Commons Attribution 4.0 International licence (CC BY 4.0), which
permits reuse, adaptation, and redistribution with appropriate attribution and an indication of
any changes.


Code Availability

Python code for accessing MM-CleanJerk is available in the code/ directory of version 1 of the
dataset on Zenodo (https://doi.org/10.5281/zenodo.24676946) The module dataset_loader.py
reads the CSV summary tables and per-set HDF5 files, retrieves signals from selected IMUs, and
extracts individual lifts with a phase label for each sample. The interactive Jupyter notebook
example_usage.ipynb demonstrates these operations using a recorded set. The accompanying
requirements.txt lists the Python dependencies.


References

 [1] García-de Villa, S., Casillas-Pérez, D., Jiménez-Martín, A. & García-Domínguez, J. J. In-
     ertial sensors for human motion analysis: A comprehensive review. IEEE Transactions on
     Instrumentation and Measurement 72, 1–39 (2023).

 [2] Liang, W. et al. Extended application of inertial measurement units in biomechanics: From
     activity recognition to force estimation. Sensors 23 (2023). URL https://www.mdpi.com/
     1424-8220/23/9/4229.

 [3] Souaifi, M. et al. Artificial intelligence in sports biomechanics: A scoping review on wearable
     technology, motion analysis, and injury prevention. Bioengineering 12 (2025). URL https:
     //www.mdpi.com/2306-5354/12/8/887.

 [4] Rawashdeh, S. A., Rafeldt, D. A. & Uhl, T. L. Wearable imu for shoulder injury prevention in
     overhead sports. Sensors 16 (2016). URL https://www.mdpi.com/1424-8220/16/11/1847.

 [5] Michaud, F., Pérez Soto, M., Lugrís, U. & Cuadrado, J. Lower back injury prevention and
     sensitization of hip hinge with neutral spine using wearable sensors during lifting exercises.
     Sensors 21 (2021). URL https://www.mdpi.com/1424-8220/21/16/5487.

 [6] Conforti, I., Mileti, I., Del Prete, Z. & Palermo, E. Measuring biomechanical risk in lifting
     load tasks through wearable system and machine-learning approach. Sensors 20 (2020).
     URL https://www.mdpi.com/1424-8220/20/6/1557.

 [7] Diraneyya, M. M., Ryu, J., Abdel-Rahman, E. & Haas, C. T. Inertial motion capture-based
     whole-body inverse dynamics. Sensors 21 (2021). URL https://www.mdpi.com/1424-8220/
     21/21/7353.


                                                13
 [8] Ulareanu, M. V., Potop, V., Timnea, O. C. & Cheran, C. Biomechanical characteristics of
     movement phases of clean & jerk style in weightlifting performance. Procedia - Social and Be-
     havioral Sciences 137, 64–69 (2014). URL https://www.sciencedirect.com/science/article/
     pii/S1877042814036854. International Scientific Conference "Sports, Education, Culture -
     Interdisciplinary Approaches in Scientific Research", 2013, “Dunarea de Jos” University of
     Galati, Romania.

 [9] Pogrzeba, L. et al. A full-body IMU-based motion dataset of daily tasks by older and
     younger adults. Scientific Data 12, 531 (2025).

[10] Scherpereel, K., Molinaro, D., Inan, O., Shepherd, M. & Young, A. A human lower-limb
     biomechanics and wearable sensors dataset during cyclic and non-cyclic activities. Scientific
     Data 10, 924 (2023).

[11] Spilz, A. et al. GAITEX: Human motion dataset of impaired gait and rehabilitation exercises
     using inertial and optical sensors. Scientific Data 13, 11 (2026).

[12] Strömbäck, D., Huang, S. & Radu, V. Mm-fit: Multimodal deep learning for automatic
     exercise logging across sensing devices. Proc. ACM Interact. Mob. Wearable Ubiquitous
     Technol. 4 (2020). URL https://doi.org/10.1145/3432701.

[13] Velloso, E., Bulling, A., Gellersen, H., Ugulino, W. & Fuks, H. Qualitative activity recog-
     nition of weight lifting exercises. In Proceedings of the 4th Augmented Human International
     Conference, AH ’13, 116–123 (Association for Computing Machinery, New York, NY, USA,
     2013). URL https://doi.org/10.1145/2459236.2459256.

[14] Seong, M. et al. MultiSenseBadminton: Wearable sensor–based biomechanical dataset for
     evaluation of badminton performance. Scientific Data 11, 343 (2024).

[15] Yasar, M. N., Sica, M., O’Flynn, B., Tedesco, S. & Menolotto, M. A dataset for fatigue esti-
     mation during shoulder internal and external rotation movements using wearables. Scientific
     Data 11, 433 (2024).

[16] Adhikari, S. et al. A wearable inertial sensing platform for personalized health and motion
     monitoring. In 2026 IEEE International Research Conference on Smart Computing and
     Systems Engineering (SCSE), 1–6 (2026).

[17] Samarasekera, T. et al. A synchronized multi-IMU wearable system for tracking of joint-
     angles in sports motion analysis with reference-based validation and dynamic task character-
     ization. arXiv preprint arXiv:2607.26027 (2026). URL https://arxiv.org/abs/2607.26027.
     2607.26027.

[18] Yi, X., Pan, S. & Xu, F. Improving global motion estimation in sparse imu-based motion cap-
     ture with physics. ACM Trans. Graph. 44 (2025). URL https://doi.org/10.1145/3730822.

[19] Jocher, G. & Qiu, J. Ultralytics yolo11 (2024). URL https://github.com/ultralytics/
     ultralytics.




                                               14
