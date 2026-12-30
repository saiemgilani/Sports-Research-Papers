<!-- source: library/preprints/arXiv/2026/2026 - A Top-Down Framework for Metric-Scale Athlete Localization from Single Broadcast Frames - Nguyen et al.pdf -->
<!-- item: https://arxiv.org/abs/2609.02705 -->
<!-- authors: Thanh-Khoi Nguyen; Hoang-Phuc Nguyen; Linh-Huynh; Minh-Triet Tran -->
<!-- machine conversion from the stored PDF via pdftotext, 2026-12-30; equations, tables and figures are NOT preserved - consult the PDF for those -->

# A Top-Down Framework for Metric-Scale Athlete Localization from Single Broadcast Frames

                                                   A Top-Down Framework for Metric-Scale Athlete
                                                      Localization from Single Broadcast Frames
                                           Thanh-Khoi Nguyena,b , Hoang-Phuc Nguyena,b , Linh-Huynha,b , and Minh-Triet Tran ∗a,b
                                                          a
                                                              University of Science, VNU-HCM, Ho Chi Minh City, Vietnam
                                                               b
                                                                 Vietnam National University, Ho Chi Minh City, Vietnam

                                                                                         ABSTRACT
                                        Accurate world-coordinate localization of athletes from single-frame broadcast footage is inherently challenging
                                        due to extreme scale disparities in ultra-high-resolution imagery. In this paper, we propose a top-down frame-
arXiv:2609.02705v1 [cs.CV] 2 Sep 2026




                                        work for metric-scale athlete localization from a single calibrated frame. Our approach centers on three key
                                        contributions. First, we propose Boundary-Aware Adaptive Tiling, a semantics-guided extension of standard
                                        sliced inference. By iteratively expanding tile boundaries based on coarse bounding-box predictions, it system-
                                        atically ensures full object containment, effectively mitigating boundary-splitting artifacts through a lightweight
                                        pipeline adaptation without architectural modifications. By substantially mitigating recall degradation under
                                        extreme scale variance, Boundary-Aware Adaptive Tiling enables us to isolate perspective distortion as the pri-
                                        mary source of residual localization error. Second, we adapt the RTMPose-X architecture into a specialized
                                        two-keypoint estimator (pelvis and ground projection), employing a reformulated Gated Attention Unit opti-
                                        mized for this geometrically coupled point pair, and then deterministically lift the 2D ground projections into
                                        world coordinates via camera-calibrated ray casting. On the public test set, our method achieves a LocSim score
                                        of 97.44 and an mAP of 0.9128, outperforming the baseline by over 21 % and establishing a robust solution
                                        for high-resolution scale variance.

                                                                                    1. INTRODUCTION
                                        Understanding the physical positions of athletes on a soccer pitch from camera imagery is a fundamental re-
                                        quirement for modern sports analytics [1, 2]. Applications such as heatmap generation, ball-possession analysis,
                                        tactical understanding, and Game State Recognition (GSR) all rely on accurate metric-scale localization of ev-
                                        ery athlete visible in a scene [2, 3]. Motivated by this need, the recently introduced Spiideo SoccerNet SynLoc
                                        dataset [1, 4, 5] formalizes the problem as a single-frame world-coordinate athlete detection and localization task.
                                        In this setting, a model receives a 4K image captured by a static, calibrated camera covering half of a soccer pitch
                                        and is required to detect all athletes while estimating the 3D world coordinates (in meters) corresponding to the
                                        orthogonal projection of each athlete’s pelvis onto the ground plane. Importantly, the evaluation metric, mAP-
                                        LocSim, is defined entirely in world space, emphasizing the importance of geometrically consistent localization
                                        rather than purely image-level representations [4].
                                            Building upon this formulation, the primary objective of our work is to develop a robust top-down framework
                                        for metric-scale athlete localization from a single calibrated broadcast frame. The proposed system is designed
                                        to detect athletes across a wide range of apparent scales and accurately estimate the 3D world coordinates (in
                                        meters) of their orthogonal projections onto the pitch plane. To ensure a standardized and challenging evaluation
                                        protocol, we adopt the Spiideo SoccerNet SynLoc dataset as the benchmark for training and assessment of the
                                        proposed approach.
                                            Two difficulties make this task non-trivial. First, detection at scale: because a single camera covers half
                                        of a full-sized pitch, athletes near the far touchline occupy only a handful of pixels even in 4K imagery. Off-
                                        the-shelf person detectors trained on standard benchmarks fail to reliably localize such small targets when
                                        the full image is downsampled to a manageable inference resolution. Second, localization under perspective
                                        distortion: mapping a 2D image observation to a metric pitch coordinate requires accurately identifying a
                                        specific anatomical landmark, the pelvis, rather than a coarse bounding-box surrogate such as the bottom-edge
                                        center, which the organizer baseline has shown to be a poor approximation of the true physical location [4].
                                        Standard multi-person pose estimators are ill-equipped for this strict geometric requirement. By dedicating

capacity to modeling full-body skeletal dependencies, they over-parameterize the task, wasting computational
resources on anatomically irrelevant joints. Consequently, they fail to exploit the camera’s geometric properties,
treating joints as independent visual targets rather than as points physically coupled by 3D projection.
    We propose a two-stage top-down pipeline that addresses each bottleneck in turn. Rather than processing the
full high-resolution frame at a reduced resolution, we first run a lightweight coarse detector to obtain approximate
object locations, then use these as semantic constraints to guide tile boundary placement. This ensures every
object is wholly enclosed within at least one crop at a consistent apparent scale, regardless of its distance from
the camera. In the second stage, we observe that the two quantities required for world-coordinate localization -
an anatomical reference point and its projection onto the ground plane - are not independent 2D targets but are
physically coupled by the camera’s perspective geometry: their relative displacement in the image encodes the
subject’s physical height under foreshortening. By strictly adapting the architecture to this physically coupled
point pair, we propose a two-keypoint formulation that implicitly captures this geometric coupling, without
auxiliary supervision or explicit camera-parameter input. Finally, the predicted 2D ground-projection keypoint
is directly lifted to world coordinates via deterministic ray casting against the per-image camera calibration.
    Extensive evaluations on the Spiideo SoccerNet SynLoc benchmark demonstrate the robustness of our ap-
proach. Our analysis reveals that our boundary-aware adaptive tiling detection strategy achieves the best
performance across all metrics, isolating pose estimation as the primary challenge for metric-scale localization.
On the private test set, this configuration further achieves a LocSim score of 97.67, significantly outperforming
the organizer baseline of 77.3. Furthermore, an ablation study in which we substitute predicted detections with
ground-truth bounding boxes shows only a ∼1.4% gap in LocSim, confirming that pose estimation, not detection,
is the primary bottleneck for further improvement.
   The main contributions of this work are as follows:

   • A Geometrically Coupled Localization framework that reformulates pose estimation into a special-
     ized two-keypoint task (pelvis and ground projection). This allows the model to implicitly internalize
     perspective distortion and camera-projection physics within a 2D attention mechanism, thereby avoiding
     the over-parameterization of full-body pose estimators.
   • Boundary-Aware Adaptive Tiling (BAAT), a novel, semantics-guided cropping strategy. By using a
     coarse detection pass to iteratively expand tile boundaries, BAAT guarantees full object containment and
     eliminates boundary-splitting artifacts common in standard regular-grid sliced inference, without requiring
     additional annotations.

                                           2. RELATED WORK
2.1 Small-Object Detection and Metric-Scale Athlete Localization
Single-frame metric-scale athlete localization in high-resolution broadcast footage is inherently challenged by
extreme scale variance and perspective distortion, as formalized by the SoccerNet SynLoc benchmark [3, 4].
Recovering these distant players is a specific instance of the broader small-object detection problem, canonically
evaluated on datasets like VisDrone [6]. While tiled inference methods such as Slicing Aided Hyper Inference
(SAHI) improve small-object recall, their regular-grid approach introduces boundary-splitting artifacts, and
existing adaptive variants often rely on geometric heuristics rather than semantic cues [7]. Although recent
methods like ESOD [8] improve computational efficiency via feature-level slicing, they do not resolve boundary
severing. Complementary to these efforts, our proposed Boundary-Aware Adaptive Tiling (BAAT) explicitly
eliminates boundary-splitting by repurposing coarse semantic detections to iteratively expand tile boundaries,
structurally guaranteeing full object containment.

2.2 Geometry-Aware Pose Estimation Architectures
Multi-person pose estimation is typically addressed via top-down or bottom-up paradigms. While bottom-
up methods offer favorable scalability, top-down approaches decouple detection and keypoint estimation, en-
abling the modular integration of specialized components for higher accuracy. Recent top-down architec-

tures, such as ViTPose [9] and the RTMPose family [10], have substantially advanced state-of-the-art per-
formance using transformer-based backbones and the SimCC one-dimensional coordinate classification represen-
tation [10,11]. However, these models are designed for full-body skeletons (e.g., 17 COCO joints), fundamentally
over-parameterizing the SynLoc task, which evaluates performance exclusively in world space and requires only
two geometrically coupled keypoints: the pelvis and its ground projection [4].
    While the SynLoc baseline adopts this reduced two-keypoint representation, its reliance on a bottom-up
formulation degrades both detection recall and projection accuracy compared to alternative paradigms. To
address this, we adopt a top-down framework integrating a state-of-the-art YOLO26 detector [12] with an
adapted RTMPose-X model [10]. By contracting the output space explicitly to the two-point formulation, our
approach enables the network’s Gated Attention Unit to focus exclusively on the physically coupled pelvis–
ground-projection pair. This strictly constrained architecture allows the model to implicitly capture perspective
foreshortening without requiring auxiliary geometric supervision.

2.3 Sports Player Localization and Camera Calibration
Localizing athletes in world coordinates requires tightly integrating visual detection with camera geometry. Prior
works have addressed this within the SoccerNet framework by developing teacher-student calibration pipelines [1],
optimizing camera parameter estimation via keypoint and field-line correspondences [13], and formalizing holistic
Game State Reconstruction (GSR) for video sequences [14]. However, these approaches predominantly rely
on temporal context or continuous tracking across frames. In contrast, our framework targets the strictly
harder single-frame setting defined by the Spiideo SoccerNet SynLoc benchmark [4]. By operating without
temporal priors, our method must rely entirely on intra-frame geometric reasoning to achieve accurate metric-
scale localization.

                                                                      3. METHOD
We formulate the task as a two-stage top-down pipeline: (1) high-resolution player detection via adaptive tiling,
(2) two-point keypoint estimation using a modified RTMPose-X model. The final 2D predictions are subsequently
projected into world coordinates via deterministic ray casting. Our pipeline is demonstrated in Figure 1
             Player Detection via Adaptive Tiling




                                                     Boundary-Aware
                                                     Adaptive Tiling (BAAT)



                                                                                            YOLO26




                         Original image                                       Tiled image            Bounding boxes




            Key-points Localization and Projection




                                                                  RTMPOSE




Figure 1. Overview of the proposed pipeline: boundary-aware tiled detection, two-keypoint pose estimation, and geometry-
based world-coordinate projection.

3.1 Stage 1: High-Resolution Player Detection via Adaptive Tiling
To eliminate boundary-splitting artifacts inherent in standard sliced inference, we propose Boundary-Aware
Adaptive Tiling (BAAT), a semantics-guided cropping strategy. First, a YOLO model processes the full 4K frame
downsampled to 1280 × 1280 pixels to generate a set of coarse bounding boxes D = {bi }N   i=1 . Simultaneously, we
initialize a standard SAHI grid W utilizing a 1280 × 1280 pixel slice size and a 0.2 spatial overlap.

    Rather than relying purely on fixed geometry, BAAT utilizes the coarse detections D to iteratively expand
the initial windows W. For a given window w = (x1 , y1 , x2 , y2 ), let B(w) ⊆ D denote the set of coarse boxes that
intersect w but are not fully contained within it. At each iteration, the window edges are expanded to enclose
these intersecting boxes alongside a safety margin of δ = 5 pixels, clamped to the image width W and height H:
                                                                                
                       x1 ← max 0, min bx1 − δ ,            y1 ← max 0, min by1 − δ ,
                                  b∈B(w)                               b∈B(w)
                                                                                                            (1)
                       x2 ← min W, max bx2 + δ ,            y2 ← min H, max by2 + δ .
                                       b∈B(w)                               b∈B(w)


    This expansion systematically ensures full object containment. The process repeats until no partially con-
tained coarse box remains, bounded by a maximum of T = 100 iterations, and converges empirically within three
to five iterations.

3.2 Stage 2: Two-Point Keypoint Estimation via Adapted RTMPose
Standard top-down pose estimators are designed for full-body skeletons (e.g., 17 COCO joints), over-parameterizing
our metric-localization task which requires only two geometrically coupled keypoints. To address this, we adapt
the RTMPose-X [10] architecture into a specialized two-point estimator by strictly contracting the output space
of its RTMCCHead from Cout = 17 to Cout = 2, targeting exactly the pelvis and its orthogonal ground projection.
   The RTMCCHead employs the SimCC one-dimensional coordinate classification [11] and a Gated Attention
Unit (GAU) [15] to refine keypoint representations. The GAU integrates a gated linear unit with self-attention,
computing the output O as:

                                             Q(X)K(Z)⊤
                                                       
                                   1     2
                              A = relu           √        , O = (U ⊙ AV )Wo
                                   n               s

where U, V , and Z are linear projections of the input X, s is the scaling dimension, and A is the attention
matrix. By contracting the output dimension to Cout = 2, the GAU sequence length n naturally contracts to
2. Consequently, A becomes a dense 2 × 2 attention matrix that exclusively models the relationship between
the pelvis and the ground-projection keypoint. Because these two points are physically coupled by perspective
geometry—their relative image displacement encodes the athlete’s height under foreshortening—this contracted
attention mechanism structurally incentivizes the network to implicitly internalize camera-projection physics
without auxiliary supervision.
   Finally, the predicted 2D ground-projection keypoint is deterministically mapped to metric world coordinates
by un-projecting the point via the provided camera calibration and intersecting the resulting ray with the pitch
plane (Z = 0).

                                             4. EXPERIMENTS
4.1 Experimental Setup
Dataset. We evaluate on the Spiideo SoccerNet SynLoc benchmark [4], comprising 4K broadcast frames of
synthetic athletes composited onto real-world backgrounds across 17 arenas. To rigorously test generalization,
the public test (9.3K images) and private challenge (11.4K images) sets feature strictly held-out arenas unseen in
the training split (42.5K images). The dataset provides image-space keypoints (pelvis and ground-projection), 3D
metric ground truths, and explicit camera calibration parameters (P = [R|t] and radial distortion polynomials)
essential for world-coordinate ray casting.
   Metric and Baseline. The primary evaluation metric is mAP-LocSim [4], which evaluates pure world-
coordinate precision. It replaces bounding-box IoU with a metric-scale localization similarity function:

                                                         − ln(0.05) · d2
                                                                        
                                      LocSim(d) = exp                                                    (2)
                                                               τ2

Table 1. Comparison between the organizer baseline and the proposed method on the public-test and challenge sets. Green
entries indicate improvements over the baseline. AP is unavailable for the challenge set.
    Set            Method                                     AP@0.50:0.95        LocSim@t=1        LocSim@t=5
    Public test    Baseline                                       0.6958              76.17             96.40
    Public test    Ours                                           0.9128              97.44             98.94
    Challenge      Baseline                                          –                77.30             96.63
    Challenge      Ours                                              –                96.67             98.98

where d is the ground-plane Euclidean distance in meters between the predicted and true athlete position, and
τ = 1m. We compare against the benchmark’s baseline, a bottom-up YOLOX-pose framework that regresses the
same two keypoints, achieving a LocSim of 76.17 on the public test set. Notably, standard 17-keypoint estimators
cannot serve as valid baselines; canonical anatomical foot joints do not reliably lie on the pitch surface (Z = 0)
during dynamic actions, rendering them geometrically incompatible with deterministic ground-plane ray casting.

4.2 Implementation Details
Detection: We fine-tune YOLO26-Large [12] on fixed SAHI 1280 × 1280 crops for 20 epochs. During inference,
BAAT initializes with a 1280 × 1280 slice size and 0.2 spatial overlap. The coarse pass employs the same detector
on the full 4K frame downsampled to 1280 × 1280, utilizing a deliberate 0.001 confidence threshold to maximize
baseline recall prior to downstream pose estimation.
    Pose Estimation: The adapted RTMPose-X [10] is initialized from Body-7 pre-trained weights. Training
utilizes the AdamW optimizer with a base learning rate of 10−4 and cosine annealing down to 5 × 10−6 over
700 epochs (converging at epoch 62) with a batch size of 128 on a single GPU. Spatial augmentations include
random horizontal flip, scaling, rotation, and CoarseDropout; Random HalfBody is explicitly excluded to prevent
degenerate pelvis targets.

4.3 Main Results
As reported in Table 1, our framework significantly outperforms the organizer baseline across all metrics on the
public test set, achieving a LocSim@t = 1 of 97.44 (+21.27) and an AP@0.50:0.95 of 0.9128 (+21.70). This
robust performance generalizes to the strictly held-out arenas of the private challenge set, attaining a LocSim of
96.67 compared to the baseline’s 77.30. These substantial gains validate our sequential pipeline design: BAAT
effectively saturates small-object detection recall across extreme scale disparities, isolating metric-scale precision
under perspective distortion as the primary remaining error source. This distortion is subsequently mitigated by
our geometrically coupled two-point pose formulation, demonstrating superior robustness over coarse bounding-
box surrogates. Qualitative comparisons (Figure 2) further confirm these capabilities, illustrating our method’s
ability to accurately recover distant athletes and cleanly resolve dense, overlapping cases where the baseline fails.


                                           5. ABLATION STUDY
Detection variants. To understand the impact of the tiling strategy and detector training domain, we evaluate
five configurations: C uses full-image training and full-image inference; B1 uses SAHI-crop training and fixed
SAHI inference; B2 uses full-image-trained weights with fixed SAHI inference; A1 uses SAHI-trained weights
with Boundary-Aware Adaptive Tiling; and A2 uses full-image-trained weights with Boundary-Aware Adaptive
Tiling. In all five variants, the same adapted RTMPose-X pose estimator and ray-casting stage are applied
downstream, so any performance differences are attributable solely to the detection stage.

5.1 Effect of Tiling Strategy on Detection
To isolate the impact of our tiling strategy and detector training domain, we evaluate five configurations (Table 2).
Full-image inference (Approach C) establishes a weak baseline for small objects (APS of 0.7668) due to resolution
collapse at 1280 × 1280. While fixed SAHI tiling (Approach B2) substantially recovers these missed instances
(APS of 0.8220), boundary-splitting artifacts impose a strict recall ceiling. Approach A1, combining a SAHI-
trained detector with Boundary-Aware Adaptive Tiling, eliminates these artifacts by construction, achieving the

                                       GT                Baseline          Ours
Figure 2. Qualitative comparison of athlete localization. Ours is more robust to scale variation and overlap, accurately
predicting pelvis and ground-projection keypoints.
best overall performance (AP@0.50:0.95 of 0.9128, ARS of 0.8916). The marginal drop in APL compared to
Approach B2 is an acceptable trade-off attributed to modest scale shifts during boundary expansion for large,
nearby athletes. Finally, the consistent performance gap between Approaches A1 and A2 confirms that detectors
must be trained on crops structurally aligned with their inference distribution. Qualitative comparisons are
provided in Figure 3.




                         GT              Baseline        Full image       SAHI            Ours
Figure 3. Qualitative detection outputs on a far-touchline crop under Approach C (full-image), B2 (fixed SAHI), and
A1 (Boundary-Aware Adaptive Tiling). Missed athletes are progressively recovered and boundary-splitting artifacts are
eliminated under A1.

5.2 Implicit Geometric Learning in the Two-Keypoint Formulation
To evaluate whether the two-keypoint formulation implicitly captures perspective geometry without receiving
camera parameters as input, we compare the model’s predicted pelvis-to-ground pixel displacement (∆p̂ =
∥p̂pelvis − p̂ground ∥2 ) against a reference geometric curve. This physically correct reference is constructed by

Table 2. Detection ablation on the public test set. Approach A1 achieves the best performance across nearly all metrics.
The exception is APL , where Approach B2 marginally leads; see text for discussion. Best values per column are highlighted.
Method                AP@0.50   AP@0.50:0.95   AP@0.75    APL      APM      APS      AR@1     AR@10    AR@100    ARL      ARM      ARS
B1                     0.9654      0.7895       0.8771    0.1808   0.8755   0.7521   0.0590   0.4451   0.8216    0.4232   0.9102   0.7664
C                      0.9764      0.8133       0.9002    0.3809   0.9033   0.7668   0.0595   0.4514   0.8382    0.5856   0.9285   0.7790
B2                     0.9792      0.8756       0.9363    0.9743   0.9581   0.8220   0.0620   0.4791   0.8897    0.9927   0.9707   0.8306
A2                     0.9787      0.8811       0.9365    0.8862   0.9444   0.8496   0.0616   0.4825   0.9035    0.9872   0.9643   0.8590
A1                     0.9895      0.9128       0.9669    0.9728   0.9652   0.8822   0.0623   0.4884   0.9286    0.9955   0.9791   0.8916

YOLOX-pose baseline    0.9543      0.6958        0.7869   0.8020   0.8065   0.6277   0.0556   0.4121    0.7420   0.9158   0.8699   0.6485

Table 3. Geometric consistency between predicted and reference displacement curves. Higher correlation and lower MAE
indicate closer alignment with true perspective geometry.
            Metric                                                                                               Value
            Curve-level MAE (px) ↓                                                                                0.333
            Correlation (pred vs. reference) ↑                                                                   0.8963

projecting 3D ground-truth annotations into image space using the provided camera calibration. Both sequences
are then summarized as distance-binned medians and directly compared (Figure 4).
    The predicted and reference curves align closely, following the same monotonic decrease expected from per-
spective foreshortening. As reported in Table 3, the predictions achieve a curve-level MAE of 0.333px and a
Pearson correlation coefficient of 0.8963 across the pitch distance range. This high consistency establishes that
restricting the model’s capacity exclusively to this physically coupled point pair provides a structural incentive
to preserve their geometric relationship in the predictions-a characteristic unlikely to emerge in full-body pose
estimators burdened with anatomically irrelevant joints. The mean signed bias of -1.214px reflects a marginal
tendency to underestimate displacement, predominantly localized to the sparsely sampled near-field range (7-
12m, MAE = 24.830px). This data-driven bias identifies a concrete direction for future improvement through
targeted data augmentation or geometry-aware loss functions.




Figure 4. Predicted pelvis-to-ground displacement closely matches the reference geometric curve across camera-to-athlete
distances (MAE 0.333px, corr. 0.8963). This confirms the two-keypoint model produces geometrically consistent outputs
without camera parameter input.

5.3 Detection Upper Bound
To disentangle the contributions of the detection and pose estimation stages, we establish an upper bound by
replacing the predicted bounding boxes from Approach A1 with ground-truth annotations, holding the RTMPose-
X estimator and ray-casting stages fixed. As reported in Table 4, this perfect-detection scenario yields a LocSim of
98.86, representing a marginal absolute gain of 1.42 points over our predicted boxes (97.44). This narrow margin
validates the effectiveness of Boundary-Aware Adaptive Tiling, confirming that the detection stage performs
near-optimally and contributes minimally to residual localization error. Consequently, further improvements
to the detection architecture or tiling strategy would yield diminishing returns. The primary bottleneck for
end-to-end metric-scale localization lies squarely in the pose estimation stage-specifically, the spatial precision
of the ground-projection keypoint under perspective distortion, occlusion, and extreme scale variance near the
far touchline.

Table 4. Detection upper-bound analysis on the public test set. Ground-truth bounding boxes replace predicted detections
while all downstream stages remain fixed, isolating the contribution of the detection stage to the final LocSim.
                        Detection Input                             LocSim        ∆ vs. Predicted
                        Predicted Boxes (Approach A1)                97.44               —
                        Ground-Truth Boxes (Upper Bound)             98.86             +1.42 ↑

                                                  6. CONCLUSION
We propose a two-stage top-down pipeline for metric-scale athlete localization from single-frame broadcast im-
agery. Boundary-Aware Adaptive Tiling eliminates boundary-splitting by adaptively expanding tiles using coarse
detections, ensuring full object containment without annotations or architectural changes. A two-keypoint
RTMPose-X formulation predicts pelvis and ground projection, enabling implicit perspective learning, with
world coordinates recovered via ray casting. The method achieves 97.44 LocSim and 0.9128 AP, outperforming
the baseline by over 21 points and generalizing to the private set.
    Future work targets efficiency and geometric modeling. The sequential pipeline incurs latency due to per-
instance pose inference, motivating batched inference, lightweight models, distillation, and hybrid designs. Incor-
porating geometry-aware supervision, such as calibration-based constraints, and leveraging monocular depth or
geometric priors may improve robustness under occlusion, foreshortening, and scale variation, enhancing physical
consistency.

                                                   REFERENCES
 [1] Cioppa, A., Giancola, S., Deliège, A., Seikavandi, M., Ghanem, B., and Van Droogenbroeck, M., “Camera calibration
     and player localization in soccernet-v2 and investigation of their representations for action spotting,” in [Proceedings
     of the IEEE/CVF Conference on Computer Vision and Pattern Recognition Workshops ], 4532–4541 (2021).
 [2] Firstauthor, F., Secondauthor, F., and Thirdauthor, F., “Deep learning-based detection of players and teams in
     soccer,” Applied Computing and Informatics (2025).
 [3] Somers, V., Cioppa, A., Giancola, S., Deliège, A., Van Droogenbroeck, M., Ghanem, B., et al., “Soccernet 2024: A
     benchmark for holistic understanding of soccer video,” arXiv preprint arXiv:2409.10587 (2024).
 [4] Ardö, H., Nilsson, M. G., Cioppa, A., Magera, F., Giancola, S., Liu, H., Ghanem, B., and Van Droogenbroeck, M.,
     “Spiideo soccernet synloc: Single frame world coordinate athlete detection and localization with synthetic data,”
     in [Proceedings of the 20th International Joint Conference on Computer Vision, Imaging and Computer Graphics
     Theory and Applications (VISAPP) ], 278–285, SciTePress (2025).
 [5] Puwal, F. and Others, F., “SPL-BEV: Soccer player localization and birds-eye-view estimation,” in [Proceedings of
     the European Conference on Computer Vision Workshops ], (2025).
 [6] Zhu, P., Wen, L., Du, D., Bian, X., Fan, H., Hu, Q., and Ling, H., “Detection and tracking meet drones challenge,”
     IEEE Transactions on Pattern Analysis and Machine Intelligence (2021).
 [7] Akyon, F. C., Altinuc, S. O., and Temizel, A., “Slicing aided hyper inference and fine-tuning for small object
     detection,” in [2022 IEEE International Conference on Image Processing (ICIP) ], 966–970, IEEE (2022).
 [8] Liu, K., Fu, Z., Jin, S., Chen, Z., Zhou, F., Jiang, R., Chen, Y., and Ye, J., “ESOD: Efficient small object detection
     on high-resolution images,” IEEE Transactions on Image Processing (2024).
 [9] Xu, Y., Zhang, J., Zhang, Q., and Tao, D., “ViTPose: Simple vision transformer baselines for human pose estimation,”
     in [Advances in Neural Information Processing Systems (NeurIPS) ], 35 (2022).
[10] Jiang, T., Lu, P., Zhang, L., Ma, N., Han, R., Lyu, C., Li, Y., and Chen, K., “Rtmpose: Real-time multi-person
     pose estimation based on MMPose,” arXiv preprint arXiv:2303.07399 (2023).
[11] Li, Y., Yang, S., Liu, P., Zhang, S., Wang, Y., Wang, Z., Yang, W., and Xia, S.-T., “Simcc: A simple coordinate
     classification perspective for human pose estimation,” in [European Conference on Computer Vision (ECCV) ], 502–
     518, Springer (2022).
[12] Sapkota, R., Cheppally, R. H., Sharda, A., and Karkee, M., “Yolo26: key architectural enhancements and performance
     benchmarking for real-time object detection,” arXiv preprint arXiv:2509.25164 (2025).
[13] Gutiérrez-Pérez, M. and Agudo, A., “PnLCalib: Sports field registration via points and lines optimization,” Computer
     Vision and Image Understanding 267, 104712 (2026).
[14] Somers, V., Joos, V., Cioppa, A., Giancola, S., Ghasemzadeh, S. A., Magera, F., Standaert, B., Mansourian, A. M.,
     Zhou, X., Kasaei, S., Ghanem, B., Alahi, A., Van Droogenbroeck, M., and De Vleeschouwer, C., “SoccerNet game
     state reconstruction: End-to-end athlete tracking and identification on a minimap,” in [Proceedings of the IEEE/CVF
     Conference on Computer Vision and Pattern Recognition Workshops (CVPRW) ], (2024).
[15] Hua, W., Dai, Z., Liu, H., and Le, Q. V., “Transformer quality in linear time,” in [Proceedings of the 39th International
     Conference on Machine Learning (ICML) ], Proceedings of Machine Learning Research 162, 9099–9117, PMLR (2022).

