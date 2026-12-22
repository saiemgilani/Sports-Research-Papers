<!-- source: library/preprints/arXiv/2026/2026 - Non-Player Track Removal Using Group-Level Spatial and Motion Features for Multi-Object Tracking in Sports Videos - Shinjo et al.pdf -->
<!-- item: https://arxiv.org/abs/2612.32863 -->
<!-- authors: Shota Shinjo, Akinori Hidaka -->
<!-- machine conversion from the stored PDF via pdftotext, 2026-12-22; equations, tables and figures are NOT preserved - consult the PDF for those -->

# Non-Player Track Removal Using Group-Level Spatial and Motion Features for Multi-Object Tracking in Sports Videos

                                         PREPRINT



                                         Non-Player Track Removal Using
                                         Group-Level Spatial and Motion Features
                                         for Multi-Object Tracking in Sports Videos
                                         Shota Shinjo1            Akinori Hidaka1,2
                                         1
                                             Graduate School of Science and Engineering, Tokyo Denki University, Saitama 350-0394, Japan
                                         2
                                             School of Science and Engineering, Tokyo Denki University, Saitama 350-0394, Japan
                                         Corresponding author Shota Shinjo 25rmu07@ms.dendai.ac.jp
arXiv:2612.32863v1 [cs.CV] 20 Dec 2026




                                         Abstract
                                         Player tracking is important for analyzing individual movements and team behavior in sports. However,
                                         tracking-by-detection systems may also track referees, spectators, and other non-players. Fine-tuning a
                                         detector for one recording environment can reduce these false positives, but domain shift may degrade
                                         performance in others. Some track filters rely on manually delineated playing areas and hand-crafted
                                         rules, complicating deployment in new settings. We propose a learning-based post-processing method
                                         that exploits individual track behavior and collective motion patterns characteristic of team sports
                                         to identify and remove non-player tracks. The Track Observation Ratio measures how often a track
                                         appears, while the In-Area Observation Ratio measures the fraction of its observations within the player
                                         activity area. We infer this area from the tracks’ spatial distribution without manual annotation. To
                                         distinguish players from others sharing this area, our Relative Motion Histogram (RM-Hist) captures
                                         each individual’s movement direction and magnitude relative to the group. Using these features, an
                                         XGBoost classifier learns which tracks to retain, replacing hand-crafted exclusion rules. The method
                                         requires no modifications to existing detectors or trackers. We evaluated the method on TeamTrack and
                                         TrackID3x3 basketball videos under four recording conditions. Using the two ratios increased mean
                                         Higher Order Tracking Accuracy (HOTA) from 44.41 for unfiltered tracking to 54.87. This configuration
                                         improved HOTA in all four cross-condition transfers without retraining the classifier on target data,
                                         raising the mean from 45.73 to 55.64. In both TrackID3x3 transfer directions, adding RM-Hist increased
                                         mean HOTA and reduced its standard deviation across four source-side training and validation splits.
                                         Keywords multi-object tracking (MOT), sports analytics, Gradient Boosting Decision Tree, TrackID3x3,
                                         TeamTrack, non-player track removal.



                                         I Introduction
                                         Deep learning-based video analysis has been used in sports to analyze player movements and
                                         match situations [1–4]. In these analyses, it is important to know where the players are at a
                                         given time and to follow each player’s movements throughout the match [5]. For example,
                                         recording player positions over time makes it possible to analyze individual movement patterns
                                         and changes in the team’s overall positioning as the match progresses [5–7].
                                            One method for obtaining player trajectories from video is multi-object tracking (MOT) [8, 9].
                                         In tracking-by-detection, a common approach to MOT, objects are detected in each video frame,
                                         and detections of the same object are associated across frames. It assigns a unique tracking ID
                                         to each object and uses the associated detections to construct its trajectory.
                                            In MOT tasks for sports videos, it can be difficult to track the same player consistently across
                                         frames when players cross paths, occlude one another, or have similar appearances [10–12]. To
                                         support the development and evaluation of tracking methods under these conditions, sports-
                                         specific public datasets such as SportsMOT [10] and TeamTrack [13] have been developed.


                                                                                                1
Non-Player Track Removal in Sports Videos                                        S. Shinjo and A. Hidaka




Figure 1. Detection results in outdoor (source domain) and indoor (target domain) basketball scenes. (a)
and (c): YOLOX pretrained on SportsMOT. (b) and (d): The same detector fine-tuned on outdoor match
videos. Red boxes indicate non-player false positives, and blue arrows indicate missed players.

These datasets provide bounding box annotations and individual IDs for the people included
as tracking targets.
   However, in MOT for sports videos, the people detected and tracked by the model may
include individuals outside the scope of the analysis [10–12]. For example, in tasks that require
detecting and tracking only the players currently taking part in the match, the inclusion of other
people in the tracking results is a problem [14]. Referees, staff, and spectators can also appear
in sports videos and may be detected and tracked [10, 15]. In particular, referees and players
on the bench may have a similar appearance to players on the court or field. Such similarities
make it difficult to correctly identify players based on appearance alone and can reduce tracking
accuracy. Therefore, these tasks require identifying non-player tracks and removing them from
the tracking results.
   One way to reduce false detections of non-players is to fine-tune the detector using annotated
match videos captured in the target environment [11, 16]. This approach is expected to achieve
high detection accuracy under filming conditions similar to those of the videos used for fine-
tuning. However, in object detection, domain shift caused by differences in data distributions
between training and inference is a common challenge [17]. In sports videos, detection accuracy
may also decrease when filming or match conditions change, such as when different venues or
uniforms are encountered.
   As an example, Fig. 1 shows the detection results of a detector pretrained on SportsMOT
before and after fine-tuning on outdoor match videos. Before fine-tuning, non-players such as
spectators and referees are incorrectly detected as players, as shown in (a). After fine-tuning,
players are correctly detected and false detections of non-players are reduced, as shown in


                                                   2
Non-Player Track Removal in Sports Videos                                    S. Shinjo and A. Hidaka


(b). This example illustrates that fine-tuning can improve detection performance within the
source domain. However, such improvements may not generalize to a different recording
environment. Fig. 1(c) shows the detection results of the detector pretrained on SportsMOT
without fine-tuning in an indoor match scene. Although many players are correctly detected,
the detector also detects non-players such as referees and spectators. However, when the
detector fine-tuned on outdoor match videos in (b) is applied to the same indoor scene, more
players are missed and non-players are still incorrectly detected, as shown in Fig. 1(d). This
may be due to domain shift caused by differences in uniforms and courts.
   These examples illustrate that although fine-tuning a detector for a specific filming environ-
ment can improve detection accuracy in that environment, its performance may degrade in
different environments. Moreover, environment-specific fine-tuning requires time and compu-
tational resources to prepare new training data and train the detector [16, 18]. Therefore, rather
than relying solely on detector fine-tuning, a method is needed to identify trajectories of players
participating in the match from the tracking results.
   An existing approach to distinguishing players from other individuals is the Track-ID baseline
algorithm [14]. This method estimates a homography using four manually specified points on
the court and applies predefined rules to exclude non-player detections and trajectories based
on their positions and continuous presence within the court. However, it is difficult to reliably
distinguish players from non-players based solely on their positions relative to the court, since
non-players, such as referees, may also move within the court. Furthermore, player trajectories
vary depending on match situations, and non-players may exhibit motion patterns similar to
those of players. Manually designed rules tend to rely on relatively simple conditions, which
may be insufficient to capture such diverse trajectory characteristics. Although more complex
decision rules combining multiple features may be necessary, manually designing such rules
and determining appropriate thresholds and feature combinations is challenging.
   To address these limitations, we propose a learning-based method for removing non-player
trajectories using gradient boosting decision trees (GBDT) [19]. GBDT can learn complex
decision rules and interactions among features that are difficult to design manually. However,
its effectiveness depends on how well the input features capture differences between player
and non-player trajectories.
   A key contribution of this study is the design of features that capture group-level characteris-
tics of team sports. In addition to features extracted from individual trajectories, we introduce
features that capture the spatial distribution and collective motion of players. First, we estimate
the player activity area from the foot positions of a set of trajectories likely to contain many
player trajectories, which we refer to as the Reference Group. We then compute the proportion
of each trajectory’s observed foot positions that fall within the estimated area, which we call the
In-Area Observation Ratio. This provides an important spatial cue for distinguishing player
trajectories from non-player trajectories without manually specifying the court location.
   We also focus on individual motion relative to group motion. During a match, players may
exhibit similar movement patterns to those of surrounding players, whereas non-players, such
as referees and spectators, may exhibit different patterns. We therefore regard the collective
motion of the Reference Group as a proxy for the group motion of players and characterize
it using the mean motion vector and mean movement magnitude of the Reference Group.
To capture similarities and differences between individual and group motion, we calculate
the agreement in movement direction and the ratio of movement magnitudes between each
trajectory and the Reference Group. These measures are summarized as Relative Motion
Statistics (RM-Stats) and Relative Motion Histogram (RM-Hist) for player and non-player
classification.
   In the proposed method, these features are fed into XGBoost [20], a gradient-boosted tree
model, to classify each trajectory obtained from tracking as either a player or a non-player
trajectory. The trajectories classified as non-players are then removed. The proposed method

                                                3
Non-Player Track Removal in Sports Videos                                     S. Shinjo and A. Hidaka


operates as an offline post-processing step after tracking is completed and therefore requires
no modifications to the detector or tracker. Furthermore, it identifies player trajectories from
the existing tracking results without requiring manual specification of the court location or
homography-based coordinate transformation.
   We evaluated the proposed method under four recording conditions using basketball videos
from TeamTrack and TrackID3x3. In within-condition evaluations, combining an individual
trajectory feature with the proposed area-based feature increased mean HOTA from 44.41 for No
Filtering to 54.87. In cross-condition transfer evaluations, the proposed method outperformed
No Filtering in all four transfer directions without retraining the trajectory classifier using data
from the target condition. The same feature combination increased mean HOTA across the four
transfer directions from 45.73 to 55.64. Furthermore, adding RM-Hist improved mean HOTA in
both transfer directions of TrackID3x3. It also reduced the sample standard deviation of HOTA
across different training and validation data splits in the source condition from 2.00 to 0.18 for
Outdoor-to-Drone transfer and from 1.18 to 0.24 for Drone-to-Outdoor transfer.
   The main contributions of this study are as follows.
 • A learning-based method for removing non-player trajectories using GBDT. The proposed
   method learns complex decision rules from multiple trajectory features without relying on
   manually designed filtering rules.
 • Automatic estimation of the player activity area from trajectory information. The proposed
   method uses the spatial distribution of foot positions to estimate the player activity area and
   incorporates this spatial information into trajectory filtering without manually specifying
   the court location.
 • Introduction of features based on individual motion relative to group motion. The
   proposed features capture the relationship between individual and group motion in terms
   of movement direction and magnitude for player and non-player classification.


II Related Work
II-A Multi-Object Tracking in Sports
Multi-object tracking (MOT) is generally used to analyze player movements in sports videos. A
common approach to MOT is tracking-by-detection [8]. In this approach, players are detected
in each frame, and their detections are associated across frames to construct trajectories.
   Representative tracking-by-detection methods include SORT [21] and DeepSORT [22]. SORT
associates detections using position predictions from a Kalman filter, while DeepSORT addition-
ally incorporates appearance features extracted using deep learning. ByteTrack [23] performs
data association using both high- and low-confidence detections. However, in sports videos,
players often move rapidly and irregularly, which can lead to inaccurate position predictions
based on linear motion models. To address this issue, Deep-EIoU [24] associates detections by
combining ExpansionIoU with deep learning-based appearance features without relying on
a Kalman filter. As a result, Deep-EIoU achieved a HOTA score of 77.2% on the SportsMOT
benchmark, outperforming ByteTrack and other tracking methods evaluated in the study.
   Although advances have been made in tracking methods for sports videos, their performance
is evaluated with respect to the tracking targets defined in each dataset.

II-B Sports Multi-Object Tracking Datasets
Quantitative evaluation of multi-object tracking (MOT) requires ground-truth (GT) annotations
that provide the location and identity of each tracking target in every frame. Representative
MOT datasets include MOTChallenge (e.g., MOT16, MOT17, and MOT20) [9], which focuses
on pedestrian tracking, and DanceTrack [25], which focuses on tracking individuals with

                                                 4
Non-Player Track Removal in Sports Videos                                    S. Shinjo and A. Hidaka


similar appearances and complex motion patterns. In the sports domain, various MOT datasets
covering different sports and filming conditions are also publicly available.
   SportsMOT [10], a representative sports MOT dataset, contains 240 video sequences covering
three sports: basketball, volleyball, and soccer. In SportsMOT, only players within the playing
area are annotated as tracking targets, while non-players, such as referees and spectators, are
excluded from the annotations. TeamTrack [13] covers three sports: soccer, basketball, and
handball, and consists of videos captured using fisheye cameras and drones. In TeamTrack,
only players and balls are annotated, and non-players, such as referees and spectators, are not
included in the GT annotations. TrackID3x3 [14] is a dataset for 3x3 basketball that consists
of indoor and outdoor videos captured using fixed cameras and drones. The six players
participating in a match are defined as tracking targets, while referees are excluded. In contrast,
SoccerNet-Tracking [11], a dataset for soccer videos, includes not only players, referees, and
balls but also medical staff and coaches who enter the pitch as tracking targets.
   As these examples illustrate, tracking targets in sports MOT datasets are defined according
to the sport and the purpose of the analysis. When only players participating in a match are
defined as tracking targets, non-players present in the video, such as referees, spectators, and
coaches, are excluded from the annotations. However, person detectors may also detect these
non-players. Consequently, tracking-by-detection methods may generate trajectories for both
players and non-players. Therefore, in evaluating MOT performance in sports, it is important to
assess not only the accuracy of person detection and association across frames but also whether
the method can distinguish between players and other individuals and correctly detect and
track only the targets defined in the dataset.

II-C Group-Level Characteristics in Team Sports
In team sports, a player’s movements can be closely related to those of both nearby and distant
players [26]. In this study, we focus on how players are distributed across the playing area and
how they move as a group.
   The spatial distribution of players can reveal where play is concentrated. In basketball
videos, Quiroga et al. [27] projected detected player positions onto the court and combined
two-dimensional Gaussian distributions centered at these positions to help locate the main
action. In ice hockey, Koshkina et al. [28] applied Gaussian kernel density estimation to player
positions across multiple frames to generate a heatmap for each team. Liu et al. [26] used both
the spatial distribution of players and the movement of regions with high player density to
associate tracklets in sports videos.
   Players also tend to move together as play unfolds. In basketball, Bourbousson et al. [29, 30]
observed that teammates and opponents often moved in the same direction at similar times,
particularly along the length of the court. They also found that the average positions of the
two teams tended to move together. In soccer, Duarte et al. [31] found that individual players
tended to move in coordination with their team. Welch et al. [32] used unit vectors to quantify
how closely players’ movement directions aligned. Modeling relationships between players has
also improved group activity recognition in volleyball videos [33] and trajectory prediction in
basketball [34].
   These findings motivate us to examine whether group-level characteristics can help distin-
guish player tracks from non-player tracks. Spectators and staff, for example, may spend little
time in the areas where players are active. Even individuals who enter these areas may differ
from players in how they move relative to the group. We use a reference group of tracks to
estimate the area in which players are active and measure how often each track is observed
within that area. We also measure how closely each track’s motion aligns with the group’s mean
motion vector and how far it moves relative to the group average.



                                                5
Non-Player Track Removal in Sports Videos                                    S. Shinjo and A. Hidaka


II-D Non-Player Track Removal in Sports
In sports videos, person detectors may detect non-players, such as referees and spectators,
even when only players are the targets of detection and tracking [10, 11]. The tracker may
therefore generate trajectories for both players and non-players. One method to retain only
player trajectories is to distinguish players from non-players based on trajectory characteristics
and remove non-player trajectories.
   Hu et al. [12] proposed Basketball-SORT, which uses predefined rules based on the number
of players and their trajectory lengths. In their method, player positions are transformed into
court coordinates using a homography. The ten longest trajectories within the court are selected
at the 100th frame, and the generation of new trajectories is subsequently prohibited.
   Yamada et al. [14] proposed TrackID3x3, a dataset for 3x3 basketball. In their baseline method,
they use predefined rules to remove non-player tracks based on the positions of individuals
relative to the court. They first manually specify reference points on the court and use a
homography to transform the positions of detected individuals into court coordinates. The
method then excludes detections located more than 3 m outside the court boundary. It also
removes trajectories that do not stay within the court for at least 10 consecutive frames or that
remain in specific regions, such as near the endline, for extended periods.
   Although these methods can remove non-player trajectories, they require users to manually
specify the court location in advance. They also rely on manually defined rules based on the
shape and location of the court. In contrast, our method uses only the trajectory information
obtained from the tracker and requires no prior information about the court location. We extract
features from the tracking results to capture differences in the positions and movements of
players and non-players in sports videos. These features are then used by XGBoost to learn
decision rules for classifying each trajectory as either a player or a non-player trajectory.


III Methodology
III-A Overview of the Proposed Method
In this study, we propose an offline post-processing method to remove non-player trajectories
from the results of multi-object tracking in sports videos. Fig. 2 illustrates the pipeline of the
proposed method. We detect player candidates in the input video using YOLOX [35]. We then
apply Deep-EIoU [24] to associate detections across frames and obtain their trajectories.
   Next, we extract features that describe the observation and motion characteristics of each
trajectory. These features capture information from individual trajectories as well as spatial
relationships and group motion. The extracted features are organized into a table, with one row
per trajectory. Using this data, XGBoost classifies each trajectory as belonging to a player or a
non-player. Finally, we retain only player trajectories by removing those classified as non-player
trajectories.

III-B Detection and Tracking
We use YOLOX trained on the SportsMOT dataset [10] as the player detector and Deep-EIoU as
the multi-object tracker to obtain trajectories from the input sports video.
   First, YOLOX detects player candidates in each frame and outputs their bounding boxes
(BBoxes) and detection confidence scores. Deep-EIoU then associates these detections across
frames and assigns a tracking ID to each individual. The resulting trajectory information
consists of frame numbers, tracking IDs, BBox coordinates, and detection confidence scores.
   These trajectories may correspond to both players and non-players, such as referees and
spectators. In the subsequent processing steps, we classify every trajectory as either a player or
a non-player trajectory.

                                                6
Non-Player Track Removal in Sports Videos                                       S. Shinjo and A. Hidaka




Figure 2. Overview of the proposed track-level classification pipeline. Features extracted from tracks
generated by YOLOX and Deep-EIoU are used by XGBoost for player/non-player classification. GT
denotes labels used only during training.

III-C Track-Level Feature Extraction
Each trajectory contains information about an individual’s positional changes, the number of
frames in which the individual is observed, and detection confidence scores. We use these
types of information to compute trajectory-level features that may help distinguish players
from non-players.
   In team sports, players share the same playing area and move in response to the movements of
surrounding players. Analyzing multiple trajectories together can therefore provide information
that cannot be obtained from individual trajectories alone, such as the spatial distribution of
the group and the motion of each trajectory relative to the group. This group-level information
may provide additional cues for distinguishing players from non-players.
   To incorporate both types of information, we compute two types of features for each trajectory.
Individual Features are computed from the trajectory alone. Group Features are computed
using a Reference Group, which consists of selected trajectories from the same video. The
following subsections describe how these features are computed.

III-C1 Individual Features
Individual Features are computed independently for each trajectory without considering its
relationships with other trajectories. Players and non-players may differ in how long they are
observed in the video, their detection confidence scores, and how far they move. We therefore
use the following four types of features, comprising a total of 13 dimensions.

Track Observation Ratio (1-dim)
Players participating in a match tend to be observed for long periods in the video, whereas
trajectories associated with non-players who appear temporarily or with false detections may
have shorter observation periods. Let Ti denote the set of frames in which trajectory i is observed,
and let T denote the total number of frames in the video sequence. The Track Observation Ratio
   (i )
f temp is defined as follows:

                                             (i )       |Ti |
                                            f temp =
                                                         T


                                                    7
Non-Player Track Removal in Sports Videos                                        S. Shinjo and A. Hidaka




Figure 3. Overview of area- and motion-based feature extraction using a Reference Group. The example
shows the 69-dimensional group feature set (E, F, and G). The reference tracks are used to estimate the
player activity region and characterize each target track’s motion relative to the group. The extracted
features are used by XGBoost for player/non-player classification.

   This feature takes values between 0 and 1, with values closer to 1 indicating that the trajectory
is observed in a larger proportion of frames in the video sequence.

Detection Confidence Statistics (3-dims)
A player detector trained on SportsMOT may produce different detection confidence scores for
                                 (i )
players and non-players. Let qt denote the confidence score of the detection associated with
                                                                                         (i )
trajectory i at frame t. The sequence of observed confidence scores is denoted by Ci = (qt )t∈Ti .
The Detection Confidence Statistics are defined as follows:
                                                     ⎡           ⎤
                                                      Q0.9 (Ci )
                                             (i )
                                            fconf = ⎣ Q0.5 (Ci )⎦
                                                    ⎢            ⎥

                                                      Std(Ci )
   Here, Q p denotes the p-quantile, and Std denotes the sample standard deviation. These three
features capture the overall tendency and variability of detection confidence scores throughout
each trajectory.

30-Frame Displacement Statistics (3-dims)
During a match, players move within the playing area, whereas non-players, such as spectators
and staff members, may remain in the same location. To capture differences in displacement over
a fixed time interval, we compute the change in position over 30 frames for each trajectory. Let
   (i ) (i )
( xt , yt ) denote the coordinates of the upper-left corner of the BBox associated with trajectory
                                            (i )
i at frame t. The 30-frame displacement dt is computed as follows:
                                      √︂
                               (i )          (i )   (i )        (i )   (i )
                              dt =         ( xt − xt−30 )2 + (yt − yt−30 )2
  If trajectory i is not observed at frame t − 30, the displacement at frame t is not computed.
We calculate the mean, standard deviation, and maximum of the resulting displacement values
and use them as three features.


                                                           8
Non-Player Track Removal in Sports Videos                                                        S. Shinjo and A. Hidaka


Frame-to-Frame Displacement Statistics (6-dims)
In addition to displacement over a fixed time interval, we use frame-to-frame changes in
position to characterize each trajectory. This allows us to capture sudden movements that may
                                                                                    (i ) (i )
be difficult to detect using displacement over a longer time interval alone. Let ( xt , yt ) denote
the coordinates of the upper-left corner of the BBox associated with trajectory i at frame t. The
displacement along each axis between consecutive frames is computed as follows:

                             (i )       (i )   (i )                (i )         (i )    (i )
                          ∆xt = | xt − xt−1 |,                   ∆yt      = | y t − y t −1 | .
   If trajectory i is not observed at frame t − 1, the displacement at frame t is not computed.
Let D x,i and Dy,i denote the resulting sequences of displacements along the x- and y-axes,
respectively. The Frame-to-Frame Displacement Statistics are defined as follows:
                                    ⎡              ⎤       ⎡              ⎤
                                     Q0.9 (D x,i )           Q0.9 (Dy,i )
                              (i )                    (i )
                            f x = ⎣ Q0.5 (D x,i )⎦ , fy = ⎣ Q0.5 (Dy,i )⎦
                                   ⎢               ⎥       ⎢              ⎥

                                     Std(D x,i )             Std(Dy,i )
   These six features capture the overall tendency and variability of frame-to-frame displace-
ments along each axis.
   For displacement-based features, if no pairs of observations satisfy the calculation conditions
or if the statistics cannot be computed, the corresponding feature values are treated as missing
values (NaN) and passed directly to the classifier.

III-C2 Group Features
The Individual Features described in the previous section represent information obtained from
each trajectory independently. In contrast, by using multiple trajectories, we can also derive
features that describe the area in which players are active and the motion of each trajectory
relative to group motion. Fig. 3 provides an overview of the process from Group Features
extraction to track-level classification.

Reference Group
Computing Group Features requires a set of trajectories that captures the spatial distribution and
motion of players. We therefore select a subset of the tracked trajectories that is likely to contain
many player trajectories and define it as the Reference Group. Using this group, we compute the
Area-based Feature based on the estimated player activity area and the Motion-based Features
that describe each trajectory’s motion relative to the group.
   First, we represent the position of each individual in each frame by the foot position, defined
as the bottom center of the BBox. Let ( x, y), w, and h denote the coordinates of the upper-left
corner, the width, and the height of the BBox, respectively. The foot position (footx , footy ) is
computed as follows:
                                                      w
                                f oot x = ⌊ x +         ⌋,        f ooty = ⌊y + h⌋
                                                      2
   Here, ⌊·⌋ denotes the floor function. The resulting foot positions are used both to construct the
Reference Group and to compute the Area-based Feature and Motion-based Features described
below.
   To reduce small fluctuations in the detected positions, we apply a moving average with a
window size of W = 5 to the foot positions of each trajectory. Let pk denote the k-th smoothed
foot position. The motion vector vk is computed as follows:

                                               vk = pk − pk − S

                                                             9
Non-Player Track Removal in Sports Videos                                      S. Shinjo and A. Hidaka




Figure 4. Example of an automatically estimated player activity region. The blue region shows the
estimated area, orange boxes indicate reference-track positions in the displayed frame, and numbers
denote track IDs.

   Here, S = 5 denotes the interval between observation points within a trajectory rather than
the difference in frame numbers. At the beginning of each trajectory, the moving average is
computed using only the available observation points. If the position S observation points
earlier is unavailable, the motion vector is set to zero. To prevent small positional fluctuations
from being interpreted as movement, motion vectors with a magnitude of 5.0 px or less are also
set to zero.
   During a match, players move within the playing area, whereas non-players, such as spec-
tators and staff members, may remain in the same location. The total displacement of each
trajectory may therefore provide a useful cue for preferentially selecting player trajectories. For
each trajectory, we compute the total displacement by summing the magnitudes of all motion
vectors over its observation period. The N trajectories with the largest total displacement
values are selected as the Reference Group. We set N to the number of players simultaneously
participating in the game: 10 for 5-on-5 basketball and 6 for 3-on-3 basketball. If the video
sequence contains fewer than N trajectories, all trajectories are selected.
   The resulting Reference Group is used to compute both the Area-based Feature and the
Motion-based Features described below. The Reference Group is constructed separately for
each video sequence. When computing features for a trajectory in the Reference Group, we
retain that trajectory in the group.

Area-based Feature (1-dim)
In team sports such as basketball and soccer, players play within the playing area, whereas
non-players, such as spectators, coaches, and staff members, are mainly located outside this
area and rarely enter it during a match. Thus, players and non-players may occupy different
regions in the video. By estimating the area in which players are active, we can define a feature
that measures how closely the positions of each trajectory match the player activity area.
   To estimate this area, we use the spatial distribution of foot positions from the trajectories in
the Reference Group. Since multiple players share the same playing area, regions covered by
multiple reference trajectories may provide useful cues for estimating the player activity area.
   First, we create a binary mask in the image coordinate system for each trajectory in the
Reference Group. On each mask, we draw an ellipse centered at each foot position to record
the area covered by the trajectory. To account for the apparent size of each individual in the
image, the size of each ellipse is determined by the BBox height h at the corresponding frame.
Specifically, the horizontal and vertical radii of each ellipse are set to αh and αh/ρ, respectively,
where α = 0.15 and ρ = 8.
   Even when multiple ellipses from the same trajectory overlap, the binary mask value remains
1. This prevents the mask value at a particular location from increasing with the number of
observations when a trajectory remains at that location for an extended period.
   Subsequently, Gaussian smoothing is applied to each binary mask, and the resulting masks
are summed to generate a heatmap. The heatmap H is computed as follows:




                                                 10
Non-Player Track Removal in Sports Videos                                                 S. Shinjo and A. Hidaka




                                       H (u) = ∑ ( Gσ ∗ Mi )(u)
                                                   i∈ R

   Here, u denotes a pixel location in the image, R denotes the set of trajectory indices in the
Reference Group, and Mi denotes the binary mask of trajectory i. In addition, Gσ denotes
a Gaussian kernel with a standard deviation of σ = 10 px, and ∗ denotes the convolution
operation. As a result, heatmap values tend to be higher at locations near which multiple
reference trajectories have passed.
   Next, we extract pixels whose heatmap values exceed a threshold of τ = 1.0. This threshold-
ing process extracts regions covered by multiple nearby reference trajectories while excluding
regions covered by only a single reference trajectory. To fill small gaps in the extracted regions,
we apply morphological closing using a 5 × 5 kernel. After closing, we construct a single convex
hull from all the outer contour points of the resulting regions and define it as the Estimated
Playing Area. Fig. 4 shows an example of the Estimated Playing Area obtained from an actual
basketball video.
   Finally, for each trajectory, we calculate the proportion of observed foot positions that fall
within the Estimated Playing Area. We call this proportion the In-Area Observation Ratio. For
trajectory j, the In-Area Observation Ratio a j is computed as follows:
                                                        (︁ ( j)
                                                ∑t∈T j 1 pt ∈ A
                                                                )︁
                                         aj =
                                                          |T j |
                                                                                           ( j)
   Here, T j denotes the set of frames in which trajectory j is observed, pt denotes its foot
position at frame t, and A denotes the Estimated Playing Area. In addition, 1(·) denotes the
indicator function, which returns 1 if the condition is satisfied and 0 otherwise. This feature
ranges from 0 to 1, and values closer to 1 indicate that most of the observed foot positions
lie within the Estimated Playing Area. If the playing area cannot be estimated, the In-Area
Observation Ratio is treated as a missing value (NaN).

Motion-based Features
In team sports, players move in response to the progression of the match and the movements
of surrounding players. For example, in basketball, multiple players often move in the same
direction across the court during transitions between offense and defense. In contrast, non-
players do not necessarily move in response to the progression of the match. Therefore, how each
individual moves relative to the group of players may provide useful cues for distinguishing
players from non-players.
   To capture such relative motion, we compare the motion of each trajectory selected for
feature extraction (hereafter, the target trajectory) with that of the Reference Group at each
frame. Specifically, we measure the directional agreement between the target trajectory’s motion
vector and the group’s mean motion vector, and compute the ratio of the target trajectory’s
movement magnitude to the group’s mean movement magnitude. We use these two measures
to construct the Motion-based Features.
   First, we use the motion vectors computed during the selection of the Reference Group to
calculate the mean motion vector and mean movement magnitude of the reference group at
each frame. Let Rt denote the set of reference trajectories observed at frame t, nt denote the
                                     (i )
number of these trajectories, and vt denote the motion vector of reference trajectory i. The
mean motion vector Vt and the mean movement magnitude st are computed as follows:

                                     1                             1         ⃦      ⃦
                                     n t i∑                        n t i∑
                                                (i )                         ⃦ (i ) ⃦
                              Vt =             vt ,         st =             ⃦ v t ⃦
                                                                                      2
                                          ∈ Rt                          ∈ Rt


                                                       11
Non-Player Track Removal in Sports Videos                                     S. Shinjo and A. Hidaka


   The mean motion vector Vt represents the overall movement tendency of the reference group.
In contrast, the mean movement magnitude st represents how much the reference group moves
regardless of individual movement directions. These two measures allow us to compare the
movement direction and magnitude of the target trajectory with those of the reference group
separately. If no reference trajectories are observed at frame t (nt = 0), both Vt and st are set to
zero.
   Next, we compare the motion of the target trajectory with that of the reference group at the
                   ( j)
same frame. Let vt denote the motion vector of target trajectory j at frame t. The agreement in
                       ( j)                                        ( j)
movement direction ct and the ratio of movement magnitudes rt between the target trajectory
and the reference group are computed as follows:
                                                              ⃦      ⃦
                                                              ⃦ ( j) ⃦
                          ( j)
                                        ( j)
                                     vt · Vt           ( j)
                                                              ⃦ vt ⃦
                                                                       2
                         ct = ⃦       ⃦            , r t    =
                               ⃦ ( j) ⃦
                               ⃦ vt ⃦ ∥ Vt ∥ 2 + ε             s t + ε
                                            2

   Here, ∥ · ∥2 denotes the Euclidean norm, and ε = 10−6 is a constant used to prevent division
by zero. The agreement in movement direction ranges from −1 to 1. Values closer to 1 indicate
that the target trajectory moves in a direction similar to that of the reference group, whereas
values closer to −1 indicate movement in the opposite direction.
                                                            ( j)
   In contrast, the ratio of movement magnitudes rt represents how much the target trajectory
moves relative to the mean movement magnitude of the reference group. A value close to 1
indicates similar movement magnitudes, while values greater than or less than 1 indicate that
the target trajectory moves more or less than the reference group on average, respectively.
   By computing these two values at each observed frame, we can represent the motion of the
target trajectory relative to the reference group as time series. Since the number of observed
frames varies across trajectories, we convert these time series into fixed-dimensional feature
vectors for trajectory-level classification. Specifically, we construct two types of features: Rela-
tive Motion Statistics (RM-Stats) based on statistical measures and Relative Motion Histogram
(RM-Hist) based on a two-dimensional histogram.

(i) Relative Motion Statistics (4-dims)
   We compute the mean and standard deviation of both the agreement in movement direction
 ( j)                                    ( j)
ct and the ratio of movement magnitudes rt over the observation period of the target trajectory.
The means indicate the motion tendencies of the target trajectory relative to the reference group,
while the standard deviations indicate the variation in these values across observed frames.
These four statistical measures form the RM-Stats.

(ii) Relative Motion Histogram (64-dims)
   The RM-Stats describes the agreement in movement direction and the ratio of movement
magnitudes separately. However, these statistical measures do not capture how the two values
are combined within each frame. To capture the joint distribution of these values, we construct
a two-dimensional histogram.
                                                ( j)        ( j)
   Specifically, we divide the ranges of ct and rt into eight bins each. We then count the
number of observed frames that fall into each bin of the 8 × 8 histogram. Table 1 shows the bin
boundaries.
   Next, we normalize the histogram by dividing the count in each bin by the total number of
observed frames of the target trajectory. The normalized histogram is then flattened into a 64-
dimensional feature vector, which we call the RM-Hist. This feature represents the proportion
of observed frames corresponding to each combination of movement direction and magnitude
relative to the reference group.


                                                       12
Non-Player Track Removal in Sports Videos                                     S. Shinjo and A. Hidaka


                    Table 1. BIN EDGES FOR RELATIVE MOTION HISTOGRAM

                       Variable                  Bin edges
                           ( j)
                          ct      −∞ −0.75 −0.5 −0.25 0 0.25 0.5 0.75 ∞
                           ( j)
                          rt      −∞ 0.25 0.5 0.75 1.0 1.5 2.0 2.5 ∞

III-D Feature-Based Track Classification
The features described in the previous section capture different types of information for distin-
guishing players from non-players. This information includes observation duration, detection
confidence, movement magnitude, spatial relationships with the playing area, and motion
relative to the reference group. However, manually designing classification rules that account
for interactions between multiple features is difficult. Therefore, we use a machine learning
classifier to learn classification rules based on multiple features.
   First, we organize the extracted features into tabular data, with each trajectory as a sample
and each feature as an input variable. We use XGBoost [20], a type of gradient boosting decision
tree (GBDT) algorithm, as the classifier. By combining multiple decision trees, XGBoost can
learn nonlinear decision rules and capture interactions between features. As described in the
previous section, some features have missing values when the conditions for their computation
are not met. XGBoost can also handle these missing values.
   To train the classifier, we use the features and the ground-truth label of each trajectory.
Players are labeled as 1 and non-players as 0. The label generation procedure and training
settings are described in Section IV.
   During inference, we input the features of each trajectory into the trained classifier to obtain
the predicted probability of the player class. Trajectories with a predicted probability of 0.5 or
higher are classified as players, and the others are classified as non-players. We then remove all
detections associated with the tracking IDs of non-player trajectories. Only trajectories classified
as players are retained in the final tracking results.
   Note that we classify all trajectories obtained from the tracking process, not just those in the
Reference Group. Therefore, the number of retained trajectories is not limited to N, which is
used to construct the Reference Group.


IV Experimental Setup
IV-A DATASET
To evaluate the effectiveness of the proposed method, we conduct experiments using basketball
videos from TeamTrack and TrackID3x3. This section describes the characteristics of the datasets,
how the video sequences are constructed, and how the data are split into training, validation,
and test sets.

IV-A1 DATASET CHARACTERISTICS
TeamTrack is a dataset covering three sports: soccer, basketball, and handball, while TrackID3x3
focuses on 3-on-3 basketball. In this study, we use basketball videos from these datasets
that contain non-players and cover four different recording conditions in terms of recording
environment and camera viewpoint. For TrackID3x3, we use the officially provided Outdoor
and Drone subsets, referred to as TrackID3x3 Outdoor and TrackID3x3 Drone, respectively. For
TeamTrack, we use basketball videos captured from a side view and refer to those recorded
indoors and outdoors as TeamTrack Indoor and TeamTrack Outdoor, respectively.
   TeamTrack Indoor consists of side-view videos recorded at an indoor basketball court using
a camera with a fisheye lens. Lens distortion was corrected during dataset construction [13]. In


                                                13
Non-Player Track Removal in Sports Videos                                    S. Shinjo and A. Hidaka


contrast, TeamTrack Outdoor consists of side-view videos captured by a drone at an outdoor
basketball court.
   TrackID3x3 Outdoor consists of videos recorded using a fixed smartphone camera installed
at an outdoor 3-on-3 basketball court on a university campus. TrackID3x3 Drone, on the other
hand, consists of videos captured by a drone from an elevated side view of an outdoor court on
a university campus. In addition, no ground-truth annotations of the playing area are provided
for this recording condition [14].
   Thus, the videos used for evaluation differ in recording environment, camera viewpoint, and
recording equipment. For all four recording conditions, we apply the proposed method without
additional camera calibration or homography-based coordinate transformation.

IV-A2 Video Sequence Construction
Table 2 shows the number of videos before and after processing and the duration of the video
sequences used in the experiments for each recording condition.
   In TeamTrack, the original game videos are divided into clips with an average duration of
approximately 30 seconds, including some as short as 1.7 seconds (50 frames). Our method
uses information such as the observation duration and total displacement of trajectories, as well
as the spatial distribution of multiple trajectories over the entire video sequence. Capturing
player activity areas and group motion tendencies requires observing player movements over
a sufficiently long period. Therefore, we join temporally continuous clips to construct longer
video sequences, allowing us to evaluate the proposed method under more realistic game
conditions.
   In TeamTrack, each clip name contains information corresponding to its start and end times.
Using this information, we join clips in chronological order when the end time of one clip
matches the start time of the next. To maintain the independence of the training, validation,
and test sets, we perform this process separately within each subset of the official data split.
Therefore, even temporally continuous clips are treated as separate video sequences if they
belong to different subsets. After checking the continuity of ground-truth IDs across clip
boundaries, we retain the original IDs without modification.
   Person detection and tracking are performed on the video sequences after the clips are joined.
Through this process, we construct four video sequences from 10 clips for TeamTrack Indoor
and eight video sequences from 50 clips for TeamTrack Outdoor.
   For TrackID3x3, we do not join video sequences. However, TrackID3x3 Drone contains short
video sequences that may not provide enough information to capture player activity areas and
group motion tendencies. Therefore, we exclude 17 sequences whose maximum frame number
in the detection results is less than 600 (corresponding to less than 20 seconds at 30 fps) and use
the remaining 34 sequences. For TrackID3x3 Outdoor, we use all 12 sequences.




                    Table 2. Summary of video sequences used in the experiments

                   Original dataset Experimental
      Condition                                  Duration range (s) Total duration (min)
                     sequences       sequences
TeamTrack Indoor         10               4         36.0–216.0               6.00
TeamTrack Outdoor        50               8         30.0–611.8              24.15
TrackID3x3 Drone         51              34         20.6–199.0              32.64
TrackID3x3 Outdoor       12              12        357.1–442.6              79.65
Total                    123             58              –                 142.44

                                                14
Non-Player Track Removal in Sports Videos                                      S. Shinjo and A. Hidaka


                             Table 3. DATASET SPLIT FOR TEAMTRACK

                           Condition Training Validation Test Total
                           Indoor        2         1      1     4
                           Outdoor       4         2      2     8

                          Table 4. GROUP ASSIGNMENT FOR TRACKID3x3

                                  Group       Outdoor     Drone
                                  A         IMG_0104–0106 1_1
                                  B         IMG_0107–0109 4-1
                                  C         IMG_0110–0112 5-1
                                  D         IMG_0113–0115 6-1

                Table 5. FOUR-FOLD EVALUATION PROTOCOL FOR TRACKID3x3

                                  Fold Training Validation Test
                                  1      C, D       B       A
                                  2      D, A       C       B
                                  3      A, B       D       C
                                  4      B, C       A       D

IV-A3 DATA SPLIT
To train the classifier, select hyperparameters, and evaluate tracking performance, we divide
each dataset into training, validation, and test sets.
   For TeamTrack, we follow the official data split provided by the dataset. Table 3 shows the
number of video sequences in each subset after joining the clips.
   In contrast, TrackID3x3 does not provide an official split into training, validation, and test
sets. Therefore, we divide the video sequences of Outdoor and Drone into four groups each
and perform a four-fold evaluation.
   For Outdoor, each group consists of three consecutive sequences in recording order, while for
Drone, the groups are formed based on recording sessions. Table 4 shows the composition of
each group. Of the four groups, two are used for training, one for validation, and the remaining
one for testing. Table 5 shows the group assignment for each fold. By changing the group
assignment across folds, each group is used once as the test set.
   For both datasets, the training set is used to train the classifier, the validation set is used to
select hyperparameters, and the test set is used only for the final performance evaluation with
the trained classifier.

IV-B Ground-Truth Label Generation
Training XGBoost requires track-level labels indicating whether each trajectory corresponds to
a player or a non-player. However, the datasets provide frame-level ground-truth bounding
boxes and individual IDs only for players, while non-players are not annotated. Therefore, we
automatically generate trajectory-level labels based on the IoU between tracked bounding boxes
and ground-truth bounding boxes of players.
   First, at each frame, we compute the Intersection over Union (IoU) between each tracked
bounding box and the ground-truth bounding boxes in the same frame. If at least one ground-
truth bounding box has an IoU of 0.3 or higher, we assign a label of 1 (player). Otherwise, we
assign a label of 0 (non-player).
   Next, we assign the most frequent label across the observed frames of each trajectory as
its ground-truth label. For example, if a trajectory is observed in 100 frames, with 80 frames

                                                 15
Non-Player Track Removal in Sports Videos                                            S. Shinjo and A. Hidaka


Table 6. Distribution of automatically generated track-level labels over all sequences (training, validation,
and test)

                      Condition          Total tracks Player Non-player
                      TeamTrack Indoor       832       385      447
                      TeamTrack Outdoor     3,459     1,102    2,357
                      TrackID3x3 Outdoor    5,639     1,689    3,950
                      TrackID3x3 Drone      2,685      913     1,772

labeled as 1 and 20 frames labeled as 0, its ground-truth label is 1. In this way, each trajectory
is assigned a single label based on its frame-level labels. Table 6 shows the distribution of the
generated labels.
   The generated labels are used to train XGBoost, evaluate trajectory-level classification perfor-
mance, and construct the GT-Derived Oracle.
   Even if a trajectory contains detections of both players and non-players due to ID switches
or other factors, a single label is assigned to the entire trajectory. Therefore, the automatically
generated labels do not necessarily reflect the correct player or non-player status at every frame.

IV-C Bounding Box Size Correction
In some video sequences of the datasets used in this study, we observed systematic differences
in width and height between tracked bounding boxes and ground-truth bounding boxes. These
differences are likely due to differences between the annotation criteria of the datasets and the
bounding box sizes produced by the detector. Such differences may reduce the IoU between
bounding boxes even when the locations of the tracked objects are approximately correct,
potentially affecting label generation and tracking performance evaluation. Therefore, we adjust
the sizes of the tracked bounding boxes without modifying the ground-truth bounding boxes.
   Bounding box size correction is performed after tracking with Deep-EIoU, without modifying
the internal processing of the detector or tracker. The corrected tracking results are used
for feature extraction, label generation as described in the previous section, and tracking
performance evaluation.
   Group Features use the bottom center of each bounding box as the foot position of a person.
We therefore scale the width and height of each bounding box while keeping its bottom center
fixed. Let ( x, y) denote the top-left coordinates of the original bounding box, w and h denote its
width and height, and sw and sh denote the scaling factors for the width and height, respectively.
The top-left coordinates ( x ′ , y′ ), width w′ , and height h′ of the corrected bounding box are
computed as follows:

                                         w′ = sw w,        h′ = sh h

                                     (1 − s w ) w
                             x′ = x +             , y ′ = y + (1 − s h ) h
                                         2
   This correction allows us to adjust the width and height of each bounding box while preserv-
ing its bottom-center position. Table 7 shows the scaling factors and the video sequences to
which the correction is applied for each recording condition.
   For TeamTrack Indoor and TeamTrack Outdoor, we apply the same scaling factors to all
video sequences within each recording condition. For TrackID3x3 Outdoor, we visually inspect
the tracked bounding boxes by overlaying them with the ground-truth bounding boxes. Based
on this inspection, we select five sequences (IMG_0110, IMG_0111, IMG_0112, IMG_0113, and
IMG_0115) that show clear differences in bounding box size and apply the same scaling factors


                                                      16
Non-Player Track Removal in Sports Videos                                       S. Shinjo and A. Hidaka


              Table 7. Bounding box size correction settings for each shooting condition

                                      Width scale Height scale Rescaled
                   Condition
                                          sw          sh       sequences
                   TeamTrack Indoor      1.40        1.05          4/4
                   TeamTrack Outdoor     1.40        1.05          8/8
                   TrackID3x3 Outdoor    1.25        1.05         5/12
                   TrackID3x3 Drone      1.00        1.00         0/34

                     Table 8. XGBOOST HYPERPARAMETER SEARCH RANGES

                               Parameter          Type      Range
                               learning_rate      float    0.01–0.3
                               n_estimators        int    400–2000
                               max_depth           int       3–10
                               min_child_weight    int       1–10
                               gamma              float      0–0.1
                               subsample          float     0.5–1.0
                               colsample_bytree   float     0.5–1.0
                               lambda (L2)        float 1e−8–1.0 (log)
                               alpha (L1)         float 1e−8–1.0 (log)

to these sequences. No bounding box size correction is applied to the remaining seven sequences
or to any of the 34 TrackID3x3 Drone sequences.
   The video sequences requiring correction and the scaling factors are determined through
visual inspection of the bounding boxes, without tuning based on evaluation metrics such as
HOTA or classification performance. The same correction settings are applied to all compared
methods.

IV-D Implementation Details
For person detection and tracking, we use YOLOX [35] and Deep-EIoU [24], as described in
Section III-B. For YOLOX and the Re-ID model used in Deep-EIoU, we use the pretrained
weights officially provided by Deep-EIoU [36] without further training on the datasets used
for evaluation. We use the same detector and tracker settings for all four recording conditions.
Detailed settings for the detector and tracker are provided in Appendix B.
   In contrast, XGBoost, which is used for trajectory-level classification, requires hyperparame-
ters such as tree depth and learning rate to be specified. We use Optuna [37], a hyperparameter
optimization framework, to select hyperparameters based on classification performance on the
validation set. Table 8 lists the nine hyperparameters and their search ranges.
   In each trial, we train the classifier on the training set using the specified hyperparameters
and compute the log loss of its predictions on the validation set. We conduct 100 trials and
select the combination of hyperparameters that minimizes the log loss on the validation set.
   Using the selected hyperparameters, we then train the final classifier on the training set
alone. The validation set is used only for hyperparameter selection and is not included in the
final training process. The test set is used only for the final performance evaluation, not for
hyperparameter selection or classifier training.
   To ensure reproducibility, we set both the random seed of the Optuna sampler and the
random_state of XGBoost to 42.




                                                  17
Non-Player Track Removal in Sports Videos                                    S. Shinjo and A. Hidaka


IV-E Evaluation Protocol
IV-E1 EVALUATION METRICS
The proposed method aims to improve player tracking performance by removing non-player
trajectories from the tracking results. Therefore, we use Higher Order Tracking Accuracy
(HOTA) [38] as the primary evaluation metric because it accounts for both detection accuracy
and association accuracy across frames.
   Although removing non-player trajectories is expected to improve detection precision, in-
correctly removing player trajectories results in missed detections. Therefore, we also evaluate
Detection Recall (DetRe) and Detection Precision (DetPr).
   We use TrackEval [39] to compute these metrics. To evaluate performance across multiple
video sequences, we use the COMBINED results, which aggregate detection and association
statistics rather than simply averaging the metric values of individual sequences. For TeamTrack,
we compute the COMBINED results on the official test set. For TrackID3x3, following the four-
fold evaluation described in Section IV-A, we take the arithmetic mean of the COMBINED
results across the four folds for each recording condition. To evaluate overall performance
across the four recording conditions, we average the results of the four conditions with equal
weight.
   For trajectory-level classification, we also compute Precision, Recall, and F1-score using the
ground-truth labels generated in Section IV-B.

IV-E2 COMPARISON METHODS
To evaluate the effect of non-player trajectory removal on tracking performance, we compare
the tracking results with and without trajectory filtering using the proposed method. We also
directly use the ground-truth labels generated in Section IV-B to remove non-player trajectories
and evaluate the resulting tracking performance as an oracle reference. This oracle represents the
tracking performance achieved when the classifier correctly classifies all trajectories according
to the generated labels. The details of each method are described below.
a) No Filtering
   No non-player trajectories are removed from the tracking results obtained by Deep-EIoU.
These results serve as the baseline for evaluating changes in tracking performance due to
trajectory filtering.
b) Proposed Method
   Using the features described in Section III, XGBoost classifies each trajectory as a player or a
non-player, and trajectories classified as non-players are removed. The feature combinations
used in the experiments are described in Section V.
c) GT-Derived Oracle
   We directly use the ground-truth labels generated in Section IV-B to remove trajectories
labeled as non-players. This allows us to evaluate tracking performance when all trajectories
are classified according to the generated labels.
   However, since the automatically generated labels are assigned at the trajectory level, they
may not accurately distinguish players from non-players at each frame when a trajectory
contains detections of both. Therefore, the oracle results do not represent a strict upper bound
on tracking performance.


V Experimental Results
In this section, we compare tracking performance using individual feature groups and their
combinations to evaluate the effectiveness of the proposed Group Features. We also compare
tracking performance with the baseline and the GT-Derived Oracle, evaluate tracking perfor-

                                                18
Non-Player Track Removal in Sports Videos                                                 S. Shinjo and A. Hidaka


   Table 9. Within-condition tracking performance using individual, group, and combined features

                                                                      HOTA by condition       Mean performance
Category   Feature ID Feature configuration                    Dim. TT-I TT-O T3-D T3-O HOTA DetRe DetPr
Individual A           Track Observation Ratio                  1   37.25 49.21 61.56 38.37   46.60   71.63   58.10
           B           Detection Confidence                     3   46.12 56.03 64.05 46.70   53.23   78.42   73.67
           C           30-Frame Displacement                    3   45.01 52.87 62.51 51.29   52.92   75.73   75.77
           D           Frame-to-Frame Displacement              6   44.67 52.50 62.81 51.18   52.79   74.81   76.36
Group      E           In-Area Observation Ratio                1   48.60 52.03 65.12 50.34   54.02   75.54   79.34
           F           Relative Motion Statistics (RM-Stats)    4   45.63 47.38 64.62 50.84   52.12   70.95   76.63
           G           Relative Motion Histogram (RM-Hist)     64   48.07 50.11 64.22 51.37   53.44   75.14   78.62
Combined A B C D       Individual Features                     13   46.25 54.65 64.28 51.21   54.10   78.79   77.21
           AE          Observation Ratios                       2   48.63 55.61 65.18 50.07   54.87   78.96   79.08
           A B C D E Individual Features + In-Area             14   49.45 54.66 65.21 51.24   55.14   78.44   80.62
TT-I: TeamTrack Indoor; TT-O: TeamTrack Outdoor; T3-D: TrackID3x3 Drone; T3-O: TrackID3x3 Outdoor. An ID
range includes all features in that range. Underlining indicates the best value within each category, and boldface
                               indicates the best value overall in each metric column.

mance when transferring the classifier across different recording conditions, and assess the
additional computational cost of the proposed method.

V-A Evaluation of Feature Configurations
V-A1 Effectiveness of the In-Area Observation Ratio
The In-Area Observation Ratio represents the proportion of observed frames in which a tra-
jectory is located within the estimated playing area. For example, consider two trajectories
observed in 800 and 20 frames, respectively, in a video sequence of 1,000 frames. If both trajec-
tories are located within the estimated playing area in all their observed frames, their In-Area
Observation Ratio values are both 1.0. In contrast, their Track Observation Ratio values are 0.8
and 0.02, respectively.
   To also account for how long each trajectory is observed relative to the entire video sequence,
we combine the Track Observation Ratio and the In-Area Observation Ratio. Hereafter, we refer
to this two-dimensional feature configuration as Observation Ratios.
   To evaluate the effectiveness of the In-Area Observation Ratio when combined with other
features, we also evaluate a feature configuration that adds the In-Area Observation Ratio to
the 13-dimensional Individual Features. Table 9 shows the HOTA for each recording condition
and the mean HOTA, DetRe, and DetPr across the four recording conditions for each feature
configuration.
   As shown in Table 9, among the seven feature groups evaluated individually, the In-Area
Observation Ratio achieved the highest mean HOTA and mean DetPr. In particular, despite
being a one-dimensional feature, it achieved a mean HOTA of 54.02, which was close to the
value of 54.10 achieved using the 13-dimensional Individual Features.
   Combining the In-Area Observation Ratio with the Track Observation Ratio (Observation
Ratios) improved the mean HOTA from 54.02 to 54.87. With only two features, Observation
Ratios outperformed the Individual Features in three of the four recording conditions. Adding
the In-Area Observation Ratio to the Individual Features also improved HOTA in all four
recording conditions, resulting in a mean HOTA of 55.14.
   These results demonstrate that the In-Area Observation Ratio is effective both when used
alone and when combined with other features.




                                                         19
Non-Player Track Removal in Sports Videos                                          S. Shinjo and A. Hidaka


             Table 10. Within-condition tracking performance of non-player track removal

                                                         HOTA by condition         Mean performance
Method                                        Dim. TT-I TT-O T3-D T3-O HOTA DetRe DetPr
No Filtering (Baseline)                         –    36.20 44.90 59.61 36.92      44.41    81.54   50.02
Observation Ratios                              2    48.63 55.61 65.18 50.07      54.87    78.96   79.08
Observation Ratios + RM-Stats                   6    49.45 54.13 65.16 51.00      54.94    77.48   80.07
Observation Ratios + RM-Hist                   66    48.64 54.98 65.18 51.31      55.03    77.62   80.34
Observation Ratios + RM-Stats + RM-Hist        70    49.50 54.09 65.18 51.24      55.00    77.84   80.24
GT-Derived Oracle                               –    49.25 56.10 65.20 51.39      55.49    80.41   80.33
    TT-I: TeamTrack Indoor; TT-O: TeamTrack Outdoor; T3-D: TrackID3x3 Drone; T3-O: TrackID3x3 Outdoor.
            Boldface indicates the best value in each metric column, excluding the GT-Derived Oracle.

V-A2 Effectiveness of Motion-based Features
The Observation Ratios configuration captures how often a trajectory is observed across the
entire video and how often its observed foot positions fall within the estimated playing area.
However, in sports videos, players move collectively in response to transitions between offense
and defense and the progression of the game. Therefore, players and non-players may differ in
how their movement directions and magnitudes relate to those of the group of players.
   To investigate whether incorporating such motion patterns in sports can further improve
tracking performance, we add Relative Motion Statistics (RM-Stats) and Relative Motion His-
togram (RM-Hist) to Observation Ratios. We evaluate three feature configurations: Observation
Ratios + RM-Stats (6 dimensions), Observation Ratios + RM-Hist (66 dimensions), and Observa-
tion Ratios + RM-Stats + RM-Hist (70 dimensions). Table 10 shows the tracking performance of
each feature configuration.
   All three feature configurations that include Motion-based Features achieved higher mean
HOTA than Observation Ratios, but the improvements ranged from only 0.07 to 0.16 points. For
individual recording conditions, Observation Ratios + RM-Stats + RM-Hist on TeamTrack Indoor
and Observation Ratios + RM-Hist on TrackID3x3 Outdoor outperformed Observation Ratios
by 0.87 and 1.24 points, respectively. In contrast, on TeamTrack Outdoor, all configurations that
include Motion-based Features showed lower HOTA than Observation Ratios.
   These results indicate that the effect of adding Motion-based Features varies across recording
conditions, and that the improvement in mean HOTA is limited when training and testing under
the same recording condition. The effectiveness of Motion-based Features when transferring
the classifier across different recording conditions is examined in Section V-C.

V-B Tracking Performance
To evaluate the effectiveness of non-player trajectory removal, we compare the tracking perfor-
mance of the proposed method with that of No Filtering and the GT-Derived Oracle shown in
Table 10.
   All four feature configurations of the proposed method achieved higher HOTA than No
Filtering under all four recording conditions. In particular, even with the two-dimensional
feature configuration Observation Ratios, the mean HOTA improved by 10.46 points, from 44.41
to 54.87.
   With Observation Ratios, the mean DetRe decreased by 2.58 points, from 81.54 to 78.96, while
the mean DetPr increased by 29.06 points, from 50.02 to 79.08. These results indicate that the
proposed method removes non-player trajectories while limiting the loss of player detections.
   The GT-Derived Oracle achieved a mean HOTA of 55.49, and the differences between this
value and those of the four feature configurations ranged from 0.46 to 0.62 points. Thus, the

                                                    20
Non-Player Track Removal in Sports Videos                                     S. Shinjo and A. Hidaka




Figure 5. Player/non-player track classification using Observation Ratios + RM-Stats + RM-Hist. Top:
Baseline tracking results using YOLOX and Deep-EIoU. Bottom: Classification results before removal.
Red boxes indicate tracks selected for removal, and black boxes indicate retained tracks.

proposed method achieved tracking performance close to that obtained by directly filtering
trajectories using labels derived from the ground-truth annotations.
   Fig. 5 shows the tracking results of Deep-EIoU (No Filtering) and those after non-player
trajectory removal using the proposed method. The red bounding boxes indicate detections
classified as non-players by the proposed method. While No Filtering includes many non-
player detections, the proposed method removes non-player trajectories while retaining player
trajectories, as illustrated in the figure.

V-C Cross-Condition Transfer
As discussed in Section I, fine-tuning a detector for a specific recording environment may reduce
its detection performance in other environments. In addition, fine-tuning the detector for each
recording environment increases the cost of preparing training data and training the model.
Similarly, if we need to retrain the trajectory classifier for each recording environment, the
proposed method becomes less practical.
    Therefore, we evaluate tracking performance when a trajectory classifier trained under one
recording condition is applied to another without retraining. We evaluate transfer in both
directions between Indoor and Outdoor for TeamTrack and between Drone and Outdoor for
TrackID3x3.
    For comparison, we use No Filtering and the feature configuration using only Individual
Features. Table 11 shows the tracking performance for each transfer direction. For example, TT-
O → TT-I indicates that XGBoost is trained on TeamTrack Outdoor and evaluated on TeamTrack
Indoor.
    For TeamTrack, we use the training and validation sets of the source condition to build the
classifier and apply it to the test set of the target condition. For TrackID3x3, we build four
classifiers using different training and validation group assignments in the source condition
and apply each classifier to all video sequences in the target condition. We compute the
COMBINED HOTA for each evaluation and report the mean HOTA across the four evaluations
for TrackID3x3. Unlike the within-condition evaluation, the cross-condition transfer evaluation
for TrackID3x3 computes the COMBINED HOTA over all target sequences rather than separately
for each test fold. Therefore, the HOTA values of No Filtering and the GT-Derived Oracle differ
between the two evaluation protocols.
    As shown in Table 11, all four feature configurations of the proposed method outperformed
No Filtering in all four transfer directions. In particular, even with the two-dimensional feature

                                                21
Non-Player Track Removal in Sports Videos                                                    S. Shinjo and A. Hidaka


                          Table 11. Tracking performance under cross-condition transfer

Method                                    Feature ID TT-O → TT-I TT-I → TT-O T3-O → T3-D T3-D → T3-O Mean
No Filtering (Baseline)                   –              36.20        44.90          64.88          36.94     45.73
Individual Features                       ABCD           45.51        12.30          64.74          50.51     43.27
Observation Ratios                        AE             48.88        56.04          68.79          48.86     55.64
Observation Ratios + RM-Stats             AEF            48.82        53.56          68.78          49.98     55.29
Observation Ratios + RM-Hist              AEG            49.18        54.12          69.69          50.01     55.75
Observation Ratios + RM-Stats + RM-Hist A E F G          46.56        54.15          69.38          50.04     55.03
GT-Derived Oracle                         –              49.25        56.10          69.84          51.44     56.66
Feature IDs follow Table 9. The arrow indicates the direction from the source condition to the target condition. All
values represent HOTA. Mean denotes the equally weighted average across the four transfer directions. GT-Derived
 Oracle removes tracks labeled as non-players based on their overlap with ground-truth player boxes. Boldface
                 indicates the best value in each metric column, excluding the GT-Derived Oracle.

           Table 12. HOTA variability in cross-condition transfer experiments on TrackID3x3

             Method                                                T3-O → T3-D T3-D → T3-O
             Observation Ratios                                     68.79 ± 2.00       48.86 ± 1.18
             Observation Ratios + RM-Stats                          68.78 ± 1.84       49.98 ± 0.31
             Observation Ratios + RM-Hist                           69.69 ± 0.18       50.01 ± 0.24
             Observation Ratios + RM-Stats + RM-Hist                69.38 ± 0.65       50.04 ± 0.21
Values show the mean and sample standard deviation of HOTA across four evaluations using different training and
          validation sets in the source condition and the same video sequences in the target condition.


configuration Observation Ratios, the mean HOTA across the four transfer directions improved
from 45.73 to 55.64.
   In contrast, when using the 13-dimensional Individual Features, the HOTA for transfer from
TeamTrack Indoor to Outdoor dropped to 12.30, well below that of No Filtering. Observation
Ratios achieved a HOTA of 56.04 in the same transfer direction. Furthermore, Observation Ratios
outperformed the Individual Features in three of the four transfer directions and improved the
mean HOTA from 43.27 to 55.64.
   These results demonstrate that the proposed method can improve tracking performance un-
der different recording conditions without retraining the trajectory classifier for each recording
environment.
   Regarding the effect of adding Motion-based Features, Observation Ratios + RM-Hist out-
performed Observation Ratios in three of the four transfer directions. In particular, HOTA
improved by 0.90 points for Outdoor-to-Drone transfer and by 1.15 points for Drone-to-Outdoor
transfer in TrackID3x3. However, for transfer from TeamTrack Indoor to Outdoor, HOTA
decreased for all configurations that include Motion-based Features.
   When transferring the classifier across different recording conditions, both mean tracking
performance and its stability across different training and validation group assignments in the
source condition are important. Table 12 shows the mean and sample standard deviation of
HOTA across the four transfer evaluations for TrackID3x3.
   For both transfer directions in TrackID3x3, all feature configurations that add RM-Stats,
RM-Hist, or both showed lower sample standard deviations of HOTA than Observation Ratios.
In particular, Observation Ratios + RM-Hist reduced the sample standard deviation from 1.18
to 0.24 for transfer from Drone to Outdoor and from 2.00 to 0.18 for transfer from Outdoor to
Drone. The mean HOTA also improved in both transfer directions.



                                                        22
Non-Player Track Removal in Sports Videos                                      S. Shinjo and A. Hidaka


   These results suggest that Motion-based Features are effective not only in improving tracking
performance but also in reducing performance variability when transferring the classifier across
different recording conditions.

V-D Computational Cost
To evaluate the additional computational cost of applying the proposed method to an existing
multi-object tracking method, we measure the processing time required for feature extraction,
inference using the trained classifier, and non-player trajectory removal.
   We use the 70-dimensional feature configuration Observation Ratios + RM-Stats + RM-Hist
for this evaluation. The experiments are conducted on a desktop PC with an AMD Ryzen 5
8600G CPU and 64 GB of RAM, using XGBoost 1.6.2 without a GPU. For each video sequence,
we perform one warm-up run followed by five measurement runs. The processing time of the
detector and tracker, metric computation, and file I/O are excluded from the measurements.
Classifier training is performed offline in advance and is also excluded; on the largest training
split (TrackID3x3 Outdoor, Fold 1), hyperparameter optimization with 100 trials and the final
model fitting took approximately 2.4 minutes, excluding feature extraction. The runtime is
measured on the official test split for TeamTrack and on all sequences (the union of the four test
folds) for TrackID3x3.
   Table 13 shows the total video duration, number of trajectories, additional processing time,
and additional processing time per minute of video for each recording condition. The processing
times for each recording condition and for all conditions combined are calculated independently
as the medians of the total processing times across five runs.
   For all 49 video sequences (115.9 minutes of video and 8,938 trajectories), the median addi-
tional processing time over the five runs was 57.1 seconds, corresponding to approximately
0.49 seconds per minute of video. Feature extraction accounted for approximately 98.0% of the
additional processing time, while XGBoost inference for all 8,938 trajectories took approximately
0.13 seconds. These results demonstrate that the proposed method can remove non-player
trajectories from existing tracking results with low additional computational cost without using
a GPU.
   However, the proposed method is an offline post-processing approach that uses trajectory
information from the entire video sequence. Therefore, this evaluation does not demonstrate
real-time performance in an online tracking setting.



            Table 13. Post-processing runtime of Observation Ratios + RM-Stats + RM-Hist

Condition          Total video length [min] Tracks Total processing time [s] Processing time [s/min]
TeamTrack Indoor              0.60            109            1.66                      2.76
TeamTrack Outdoor             3.03            505            4.43                      1.46
TrackID3x3 Drone             32.64           2,685           25.36                     0.78
TrackID3x3 Outdoor           79.65           5,639           25.31                     0.32
Overall                      115.9           8,938            57.1                     0.49

     Table 14. Track-level classification performance of Observation Ratios + RM-Stats + RM-Hist

                           Track counts               Player class       Non-player class
Condition          Total tracks Player tracks Precision Recall F1-score     F1-score      Macro-F1
TeamTrack Indoor       109             55       0.955    0.764     0.848      0.874        0.861
TeamTrack Outdoor      505            194       0.893    0.778     0.832      0.906        0.869
TrackID3x3 Drone      2,685           913       0.914    0.921     0.918      0.957        0.937
TrackID3x3 Outdoor    5,639          1,689      0.824    0.940     0.878      0.943        0.910


                                                 23
Non-Player Track Removal in Sports Videos                                   S. Shinjo and A. Hidaka


VI Conclusion
In this study, we proposed a post-processing method for removing non-player trajectories in
multi-object tracking of sports videos. The proposed method constructs the Reference Group
based on cumulative displacement and extracts two types of features: the In-Area Observation
Ratio based on the playing area estimated from the Reference Group and Motion-based Features
that describe motion relative to the reference group. Using these features, we classify all
trajectories as players or non-players and remove those classified as non-players.
   In the evaluation under four recording conditions, combining only the Track Observation
Ratio and the In-Area Observation Ratio into a two-dimensional feature vector improved the
mean HOTA from 44.41 to 54.87. In the cross-condition transfer evaluation, the proposed
method also outperformed No Filtering in all transfer directions. Furthermore, in both transfer
directions of TrackID3x3, adding Motion-based Features reduced the variability in tracking
performance across different training and validation group assignments in the source condition.
   The proposed method requires neither manual specification of the court location nor
homography-based coordinate transformation and can be applied without modifying existing
detectors or trackers. With Observation Ratios + RM-Stats + RM-Hist, the proposed method
processed 8,938 trajectories obtained from 115.9 minutes of video in 57.1 seconds using only a
CPU. These results suggest that the proposed method can improve player tracking performance
with low additional computational cost while reducing the need for model retraining for each
recording environment.
   Future work includes extending the evaluation to other sports and recording environments
and extending the proposed method to online non-player trajectory removal by updating
features incrementally.


Appendix A Track-Level Classification Performance
Table 14 shows the track-level classification performance using Observation Ratios + RM-Stats +
RM-Hist. Classification performance is evaluated using the ground-truth labels generated in
Section IV-B. Macro-F1 is the arithmetic mean of the F1-scores for the player and non-player
classes.
   These results represent classification performance at the track level and differ from tracking
performance, which considers frame-level detections and associations across frames.


Appendix B Detector and Tracker Settings
For YOLOX, the input resolution is set to 800 × 1440, the detection confidence threshold to 0.1,
and the non-maximum suppression (NMS) threshold to 0.7.
   The main settings of Deep-EIoU are as follows: track_high_thresh = 0.6, track_low_thresh
= 0.1, new_track_thresh = 0.7, track_buffer = 60, match_thresh = 0.8, aspect_ratio_thresh
= 1.6, min_box_area = 10, and nms_thres = 0.7. Re-ID is enabled using the osnet_x1_0 [40],
with proximity_thresh = 0.5 and appearance_thresh = 0.25.
   For YOLOX and the Re-ID model, we use the pretrained weights officially provided by
Deep-EIoU [36]. Neither model is fine-tuned for the main tracking performance evaluation.
However, for the qualitative comparisons in Fig. 1(b) and Fig. 1(d), we use YOLOX fine-tuned
on outdoor game videos. The same detector and tracker settings are used for all four recording
conditions.




                                               24
Non-Player Track Removal in Sports Videos                                                      S. Shinjo and A. Hidaka


Appendix C Complete Results of Feature Configurations
In addition to the feature configurations presented in Section V, we evaluated other combinations
of features. Table 15 shows the HOTA for each recording condition and the mean HOTA, DetRe,
and DetPr across the four recording conditions for all 17 feature configurations, No Filtering,
and the GT-Derived Oracle. Table 16 also shows the HOTA for each of the four cross-condition
transfer directions.




             Table 15. Complete tracking performance results across four recording conditions
                                                                                  HOTA by condition     Mean performance
Category Feature ID    Feature configuration                              Dim. TT-I TT-O T3-D T3-O HOTA DetRe DetPr
Oracle   –             GT-Derived Oracle                                    –  49.25 56.10 65.20 51.39 55.49 80.41 80.33
Baseline –             No Filtering (Baseline)                              –  36.20 44.90 59.61 36.92 44.41 81.54 50.02
Individual
         A             Track Observation Ratio                              1  37.25 49.21 61.56 38.37 46.60 71.63 58.10
         B             Detection Confidence                                 3  46.12 56.03 64.05 46.70 53.23 78.42 73.67
         C             30-Frame Displacement                                3  45.01 52.87 62.51 51.29 52.92 75.73 75.77
         D             Frame-to-Frame Displacement                          6  44.67 52.50 62.81 51.18 52.79 74.81 76.36
Group    E             In-Area Observation Ratio                            1  48.60 52.03 65.12 50.34 54.02 75.54 79.34
         F             Relative Motion Statistics                           4  45.63 47.38 64.62 50.84 52.12 70.95 76.63
         G             Relative Motion Histogram                           64 48.07 50.11 64.22 51.37 53.44 75.14 78.62
Combined A B C D       Individual Features                                 13 46.25 54.65 64.28 51.21 54.10 78.79 77.21
         ABCDE         Individual Features + In-Area                       14 49.45 54.66 65.21 51.24 55.14 78.44 80.62
         ABCDEF        Individual Features + In-Area + RM-Stats            18 49.46 54.53 65.20 51.25 55.11 78.13 80.63
         ABCDEFG       Individual Features + In-Area + RM-Stats + RM-Hist 82 49.46 54.65 65.21 51.25 55.14 78.38 80.64
         EG            In-Area + RM-Hist                                   65 48.61 51.86 65.13 50.98 54.15 76.23 79.90
         EFG           In-Area + RM-Stats + RM-Hist                        69 48.64 53.44 65.16 50.96 54.55 75.98 79.86
         AE            Observation Ratios                                   2  48.63 55.61 65.18 50.07 54.87 78.96 79.08
         AEF           Observation Ratios + RM-Stats                        6  49.45 54.13 65.16 51.00 54.94 77.48 80.07
         AEG           Observation Ratios + RM-Hist                        66 48.64 54.98 65.18 51.31 55.03 77.62 80.34
         AEFG          Observation Ratios + RM-Stats + RM-Hist             70 49.50 54.09 65.18 51.24 55.00 77.84 80.24
 Feature IDs follow Table 9. TT-I: TeamTrack Indoor; TT-O: TeamTrack Outdoor; T3-D: TrackID3x3 Drone; T3-O:
                                              TrackID3x3 Outdoor.
 In-Area: In-Area Observation Ratio; RM-Stats: Relative Motion Statistics; RM-Hist: Relative Motion Histogram.
GT-Derived Oracle removes tracks labeled as non-players based on their overlap with ground-truth player boxes.

             Table 16. Complete tracking performance results under cross-condition transfer
Category Feature ID    Feature configuration                              TT-O → TT-I TT-I → TT-O T3-O → T3-D T3-D → T3-O
Oracle   –             GT-Derived Oracle                                     49.25        56.10       69.84       51.44
Baseline –             No Filtering (Baseline)                               36.20        44.90       64.88       36.94
Individual
         A             Track Observation Ratio                               37.59        49.05       43.83       38.15
         B             Detection Confidence                                  43.12        54.78       67.14       40.52
         C             30-Frame Displacement                                 45.41        51.99       54.09       49.89
         D             Frame-to-Frame Displacement                           16.79         6.27       50.10       50.42
Group    E             In-Area Observation Ratio                             41.30        55.03       66.56       49.98
         F             Relative Motion Statistics                            38.58        53.77       68.70       50.33
         G             Relative Motion Histogram                             43.36        53.09       68.81       51.13
Combined A B C D       Individual Features                                   45.51        12.30       64.74       50.51
         ABCDE         Individual Features + In-Area                         49.46        12.03       68.14       50.17
         ABCDEF        Individual Features + In-Area + RM-Stats              47.41        47.11       67.72       50.14
         ABCDEFG       Individual Features + In-Area + RM-Stats + RM-Hist    47.41        33.16       67.81       50.14
         EG            In-Area + RM-Hist                                     41.66        54.06       68.50       50.12
         EFG           In-Area + RM-Stats + RM-Hist                          47.06        51.55       67.70       50.14
         AE            Observation Ratios                                    48.88        56.04       68.79       48.86
         AEF           Observation Ratios + RM-Stats                         48.82        53.56       68.78       49.98
         AEG           Observation Ratios + RM-Hist                          49.18        54.12       69.69       50.01
         AEFG          Observation Ratios + RM-Stats + RM-Hist               46.56        54.15       69.38       50.04
  Feature IDs and abbreviations follow Tables 9 and 15. Arrows run from source to target. All scores are HOTA.
  TrackID3x3 scores are averaged across four source-side training/validation splits with fixed target sequences.


                                                          25
Non-Player Track Removal in Sports Videos                                           S. Shinjo and A. Hidaka


ACKNOWLEDGMENT
Funding. This work was partially supported by the Research Institute for Science and Technol-
ogy of Tokyo Denki University, Japan, under Grant Q25J-01.
Image credits. The basketball frames in Figs. 1, 4, and 5 are from TeamTrack by Scott et al. [13]
(MIT license). The overlays show the results of the analyses in this study.
Use of AI tools. The authors were responsible for the conception of the study, the analysis, and
the organization of the paper. While drafting the manuscript in Japanese, their native language,
the authors used ChatGPT (OpenAI) and Claude (Anthropic) to assist in refining the section
structure and proofreading the Japanese text. These tools were subsequently used to translate
the entire manuscript into English and proofread the English text. The authors also used these
tools to generate and revise experimental code. All AI-generated or AI-revised code and text, as
well as the suggestions provided by these tools, were reviewed by the authors and revised as
necessary.


References
 [1] R. Theagarajan, F. Pala, X. Zhang, and B. Bhanu, “Soccer: Who has the ball? generating visual
     analytics and player statistics,” in Proc. IEEE/CVF Conf. Comput. Vis. Pattern Recognit. Workshops
     (CVPRW), 2018, pp. 1830–1838, doi: 10.1109/CVPRW.2018.00227.
 [2] Y. Li, L. Chen, R. He, Z. Wang, G. Wu, and L. Wang, “MultiSports: A multi-person video dataset of
     spatio-temporally localized sports actions,” in Proc. IEEE/CVF Int. Conf. Comput. Vis. (ICCV), 2021,
     pp. 13 516–13 525, doi: 10.1109/ICCV48922.2021.01328.
 [3] J. Rao, H. Wu, H. Jiang, Y. Zhang, Y. Wang, and W. Xie, “Towards universal soccer video
     understanding,” in Proc. IEEE/CVF Conf. Comput. Vis. Pattern Recognit. (CVPR), 2025, pp. 8384–8394,
     doi: 10.1109/CVPR52734.2025.00785.
 [4] Y. Yoon et al., “Analyzing basketball movements and pass relationships using realtime object
     tracking techniques based on deep learning,” IEEE Access, vol. 7, pp. 56 564–56 576, 2019, doi:
     10.1109/ACCESS.2019.2913953.
 [5] S. A. Kovalchik, “Player tracking data in sports,” Annu. Rev. Stat. Appl., vol. 10, pp. 677–697, Mar.
     2023, doi: 10.1146/annurev-statistics-033021-110117.
 [6] B. Barron, N. Sitaraman, and T. Arias, “Analyzing NBA player positions and interactions with
     density-functional fluctuation theory,” Sci. Rep., vol. 15, Jun. 2025, Art. no. 19830, doi:
     10.1038/s41598-025-04953-x.
 [7] H. Nakahara, K. Tsutsui, K. Takeda, and K. Fujii, “Action valuation of on- and off-ball soccer
     players based on multi-agent deep reinforcement learning,” IEEE Access, vol. 11, pp.
     131 237–131 244, 2023, doi: 10.1109/ACCESS.2023.3336425.
 [8] W. Luo, J. Xing, A. Milan, X. Zhang, W. Liu, and T.-K. Kim, “Multiple object tracking: A literature
     review,” Artif. Intell., vol. 293, Apr. 2021, Art. no. 103448, doi: 10.1016/j.artint.2020.103448.
 [9] P. Dendorfer et al., “MOTChallenge: A benchmark for single-camera multiple target tracking,” Int. J.
     Comput. Vis., vol. 129, no. 4, pp. 845–881, Apr. 2021, doi: 10.1007/s11263-020-01393-0.
[10] Y. Cui, C. Zeng, X. Zhao, Y. Yang, G. Wu, and L. Wang, “SportsMOT: A large multi-object tracking
     dataset in multiple sports scenes,” in Proc. IEEE/CVF Int. Conf. Comput. Vis. (ICCV), 2023, pp.
     9887–9897, doi: 10.1109/ICCV51070.2023.00910.
[11] A. Cioppa et al., “SoccerNet-Tracking: Multiple object tracking dataset and benchmark in soccer
     videos,” in Proc. IEEE/CVF Conf. Comput. Vis. and Pattern Recognit. Workshops (CVPRW), 2022, pp.
     3490–3501, doi: 10.1109/CVPRW56347.2022.00393.
[12] Q. Hu, A. Scott, C. Yeung, and K. Fujii, “Basketball-SORT: An association method for complex
     multi-object occlusion problems in basketball multi-object tracking,” Multimed. Tools Appl., vol. 83,
     no. 38, pp. 86 281–86 297, Nov. 2024, doi: 10.1007/s11042-024-20360-2.


                                                    26
Non-Player Track Removal in Sports Videos                                               S. Shinjo and A. Hidaka


[13] A. Scott et al., “TeamTrack: A dataset for multi-sport multi-object tracking in full-pitch videos,” in
     Proc. IEEE/CVF Conf. Comput. Vis. and Pattern Recognit. Workshops (CVPRW), 2024, pp. 3357–3366,
     doi: 10.1109/CVPRW63382.2024.00340.
[14] K. Yamada et al., “TrackID3x3: A dataset and algorithm for multi-player tracking with identification
     and pose estimation in 3x3 basketball full-court videos,” in Proc. 8th Int. ACM Workshop Multimedia
     Content Anal. Sports (MMSports), 2025, pp. 163–173, doi: 10.1145/3728423.3759400.
[15] A. M. Mansourian, V. Somers, C. De Vleeschouwer, and S. Kasaei, “Multi-task learning for joint
     re-identification, team affiliation, and role classification for sports visual tracking,” in Proc. 6th Int.
     Workshop Multimedia Content Anal. Sports (MMSports), 2023, pp. 103–112, doi:
     10.1145/3606038.3616172.
[16] C. A. Gadde and C. V. Jawahar, “Transductive weakly-supervised player detection using soccer
     broadcast videos,” in Proc. IEEE/CVF Winter Conf. Appl. Comput. Vis. (WACV), 2022, pp. 2141–2150,
     doi: 10.1109/WACV51458.2022.00220.
[17] Y. Chen, W. Li, C. Sakaridis, D. Dai, and L. Van Gool, “Domain adaptive Faster R-CNN for object
     detection in the wild,” in Proc. IEEE/CVF Conf. Comput. Vis. and Pattern Recognit. (CVPR), 2018, pp.
     3339–3348, doi: 10.1109/CVPR.2018.00352.
[18] R. Vandeghen, A. Cioppa, and M. Van Droogenbroeck, “Semi-supervised training to improve
     player and ball detection in soccer,” in Proc. IEEE/CVF Conf. Comput. Vis. and Pattern Recognit.
     Workshops (CVPRW), 2022, pp. 3480–3489, doi: 10.1109/CVPRW56347.2022.00392.
[19] J. H. Friedman, “Greedy function approximation: A gradient boosting machine,” Ann. Statist.,
     vol. 29, no. 5, pp. 1189–1232, Oct. 2001, doi: 10.1214/aos/1013203451.
[20] T. Chen and C. Guestrin, “XGBoost: A scalable tree boosting system,” in Proc. 22nd ACM SIGKDD
     Int. Conf. Knowl. Discovery Data Mining (KDD), 2016, pp. 785–794, doi: 10.1145/2939672.2939785.
[21] A. Bewley, Z. Ge, L. Ott, F. Ramos, and B. Upcroft, “Simple online and realtime tracking,” in Proc.
     IEEE Int. Conf. Image Process. (ICIP), 2016, pp. 3464–3468, doi: 10.1109/ICIP.2016.7533003.
[22] N. Wojke, A. Bewley, and D. Paulus, “Simple online and realtime tracking with a deep association
     metric,” in Proc. IEEE Int. Conf. Image Process. (ICIP), 2017, pp. 3645–3649, doi:
     10.1109/ICIP.2017.8296962.
[23] Y. Zhang et al., “ByteTrack: Multi-object tracking by associating every detection box,” in Proc. Eur.
     Conf. Comput. Vis. (ECCV), ser. Lecture Notes in Computer Science, vol. 13682, 2022, pp. 1–21, doi:
     10.1007/978-3-031-20047-2_1.
[24] H.-W. Huang et al., “Iterative scale-up ExpansionIoU and deep features association for multi-object
     tracking in sports,” in Proc. IEEE/CVF Winter Conf. Appl. Comput. Vis. Workshops (WACVW), 2024, pp.
     163–172, doi: 10.1109/WACVW60836.2024.00024.
[25] P. Sun et al., “DanceTrack: Multi-object tracking in uniform appearance and diverse motion,” in
     Proc. IEEE/CVF Conf. Comput. Vis. and Pattern Recognit. (CVPR), 2022, pp. 20 961–20 970, doi:
     10.1109/CVPR52688.2022.02032.
[26] J. Liu, P. Carr, R. T. Collins, and Y. Liu, “Tracking sports players with context-conditioned motion
     models,” in Proc. IEEE Conf. Comput. Vis. and Pattern Recognit. (CVPR), 2013, pp. 1830–1837, doi:
     10.1109/CVPR.2013.239.
[27] J. Quiroga, H. Carrillo, E. Maldonado, J. Ruiz, and L. M. Zapata, “As seen on TV: Automatic
     basketball video production using Gaussian-based actionness and game states recognition,” in Proc.
     IEEE/CVF Conf. Comput. Vis. Pattern Recognit. Workshops (CVPRW), 2020, pp. 3911–3920, doi:
     10.1109/CVPRW50498.2020.00455.
[28] M. Koshkina, H. Pidaparthy, and J. H. Elder, “Contrastive learning for sports video: Unsupervised
     player classification,” in Proc. IEEE/CVF Conf. Comput. Vis. Pattern Recognit. Workshops (CVPRW),
     2021, pp. 4528–4536, doi: 10.1109/CVPRW53098.2021.00510.
[29] J. Bourbousson, C. Sève, and T. McGarry, “Space–time coordination dynamics in basketball: Part 1.
     Intra- and inter-couplings among player dyads,” J. Sports Sci., vol. 28, no. 3, pp. 339–347, Feb. 2010,
     doi: 10.1080/02640410903503632.


                                                      27
Non-Player Track Removal in Sports Videos                                          S. Shinjo and A. Hidaka


[30] J. Bourbousson, C. Sève, and T. McGarry, “Space–time coordination dynamics in basketball: Part 2.
     The interaction between the two teams,” J. Sports Sci., vol. 28, no. 3, pp. 349–358, Feb. 2010, doi:
     10.1080/02640410903503640.
[31] R. Duarte, D. Araújo, V. Correia, K. Davids, P. Marques, and M. J. Richardson, “Competing together:
     Assessing the dynamics of team–team and player–team synchrony in professional association
     football,” Hum. Mov. Sci., vol. 32, no. 4, pp. 555–566, Aug. 2013, doi: 10.1016/j.humov.2013.01.011.
[32] M. Welch, T. M. Schaerf, and A. Murphy, “Collective states and their transitions in football,” PLoS
     ONE, vol. 16, no. 5, May 2021, Art. no. e0251970, doi: 10.1371/journal.pone.0251970.
[33] J. Wu, L. Wang, L. Wang, J. Guo, and G. Wu, “Learning actor relation graphs for group activity
     recognition,” in Proc. IEEE/CVF Conf. Comput. Vis. and Pattern Recognit. (CVPR), 2019, pp. 9956–9966,
     doi: 10.1109/CVPR.2019.01020.
[34] C. Xu, M. Li, Z. Ni, Y. Zhang, and S. Chen, “GroupNet: Multiscale hypergraph neural networks for
     trajectory prediction with relational reasoning,” in Proc. IEEE/CVF Conf. Comput. Vis. and Pattern
     Recognit. (CVPR), Jun. 2022, pp. 6488–6497, doi: 10.1109/CVPR52688.2022.00639.
[35] Z. Ge, S. Liu, F. Wang, Z. Li, and J. Sun, “YOLOX: Exceeding YOLO series in 2021,” 2021,
     arXiv:2107.08430.
[36] H.-W. Huang. Deep-EIoU. GitHub repository. Commit 2fc7d27. Accessed: Sep. 18, 2025. [Online].
     Available: https://github.com/hsiangwei0903/Deep-EIoU
[37] T. Akiba, S. Sano, T. Yanase, T. Ohta, and M. Koyama, “Optuna: A next-generation hyperparameter
     optimization framework,” in Proc. 25th ACM SIGKDD Int. Conf. Knowl. Discovery Data Mining
     (KDD), 2019, pp. 2623–2631, doi: 10.1145/3292500.3330701.
[38] J. Luiten et al., “HOTA: A higher order metric for evaluating multi-object tracking,” Int. J. Comput.
     Vis., vol. 129, no. 2, pp. 548–578, Feb. 2021, doi: 10.1007/s11263-020-01375-2.
[39] J. Luiten and A. Hoffhues. (2020) TrackEval. GitHub repository. Commit 12c8791. Accessed: Sep. 18,
     2025. [Online]. Available: https://github.com/JonathonLuiten/TrackEval
[40] K. Zhou, Y. Yang, A. Cavallaro, and T. Xiang, “Omni-scale feature learning for person
     re-identification,” in Proc. IEEE/CVF Int. Conf. Comput. Vis. (ICCV), 2019, pp. 3701–3711, doi:
     10.1109/ICCV.2019.00380.




                                                   28
